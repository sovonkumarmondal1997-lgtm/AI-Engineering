# Module 16 — Software Design Principles, Patterns, and Library API Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**File:** `README.md` (module root, not `Projects/README.md`)  
**Curriculum position:** Category 38/77 · Module 19/23 · Requested inventory 19/21  
**Teaching baseline:** Python 3.13; reference execution CPython 3.13.5.

## 1. Start here: module purpose and outcomes

This module teaches how to turn working Python code into understandable, testable and extensible components with supported library interfaces. It follows basic module/package organization and testing, and applies the object-oriented and typing foundations to concrete design decisions. The audience is a learner who can already implement and test ordinary Python functions and classes but has not yet developed reliable architectural judgment.

The central question is not “Which pattern should I use?” It is “What requirement changes, what must remain stable, and what is the least complicated design that satisfies the contract?” A direct function can be a better design than a class hierarchy. A registry can be justified by a real extension requirement. A supported public interface is a promise to consumers, not a promise that private implementation will never change.

By the end, you must independently be able to:

- Identify coupling, cohesion, reasons to change, and inappropriate abstractions; explain SOLID, DRY, KISS and YAGNI as context-dependent principles.
- Separate computation from external effects; draw source dependency and runtime collaboration diagrams; manage resources and injection explicitly.
- Compare Pythonic alternatives to creational, structural and behavioural patterns; select a justified pattern or defend a simpler alternative.
- Design an explicit trusted plugin registry with validated registration, lookup, invocation and failure contracts; add a new implementation without changing core dispatch.
- Define a narrow public Python API, predictable return values and error contracts; preserve old consumer behavior and explain deprecation policy.
- Separate protocol logic from transport where useful, reason about state and test it deterministically.
- Write an Architecture Decision Record (ADR), requirements-to-test traceability, characterization tests, independent failure tests and a reproducible review record.
- Implement, debug and defend meaningful changes independently, including a new task without AI assistance.

**Exit artifact:** a small refactored local runner with explicit dependency boundaries, public contracts, justified pattern choices, ADR, regression and fault tests. The module gate is a demonstrated extension without changing the core dispatcher, negative-case evidence and an independently defended alternative comparison. Completing readings or downloading files is not evidence of that capability.

### Scope and boundaries

This is Python-level library and component design. It is not a comprehensive backend architecture, distributed workflow engine, cloud platform, HTTP API design course, concurrency implementation course, or production ML deployment. Patterns are not prescribed for every program. An in-process plugin registry is not a security sandbox. Build backends, installed package discovery, entry points, wheel distribution and release publishing belong to Module 22; advanced codebase investigation and coding-agent review belong to Module 23 and their designated downstream disciplines. Module 09 owns testing foundations and Module 20 owns advanced test engineering.

## 2. Curriculum context and prerequisite diagnostics

Within C04, the prerequisite-aware sequence is Module 08 → Module 16 → Module 22 → Module 23, with bridges to testing, OOP, security and version compatibility. Do not infer readiness from file numbering or folder placement. The wider discipline includes programming and computational thinking followed by Data Structures & Algorithms; this module supplies the contracts and component boundaries that make future algorithms reusable.

| Required prerequisite | Check before advancing | Remediation if not ready |
|---|---|---|
| C04 Module 08 — Modules, Packages, Dependencies, and Code Quality | Create and import a small regular package; execute a module with `python -m`; identify the interpreter, package location and environment. Explain why source imports are not installed-distribution evidence. | Revisit module/package organization, imports, virtual environments, typing and small Git changes. |
| C03 Modules 10–12 — classes/composition, typing/protocols, iterators/decorators/context managers | Implement a function, a small composed class, and a callable dependency. Explain structural compatibility, resource ownership and context-managed cleanup. | Revisit constructors, methods, callable typing, protocols, composition and lifecycle; do not require inheritance for substitution. |
| C02 Module 06 — Exceptions, Validation, and Resource Management | Reject invalid input, catch a specific exception, translate an expected error with a preserved cause, explain why catching all failures indiscriminately is unsafe. | Revisit exception matching, validation and resource cleanup. |
| C05 Module 09 — Testing and Systematic Debugging | Write independent literal expected results for a function, a boundary case and an invalid case; reproduce a defect before changing code. | Revisit test isolation, assertions, tracebacks and systematic debugging. |
| C01 foundation (inherited) — functions, collections and control flow | Trace a conditional and dictionary lookup and implement a simple calculation without AI. | Revisit functions, collections and decomposition. |

These are diagnostic tasks, not replacement lessons or scored questions. Record the actual interpreter, code, expected and observed behavior and the gaps you found. Resolve blocking prerequisite gaps before taking on the integrated project. Use the stage's approved governance and shared templates once available; do not silently substitute a local checklist for an approved standard.

## 3. Complete original module project tree

The original inventory contains three technical subcategories, one project directory and 23 Markdown files (16 technical lessons, one project brief, its README, the module README, a completion gate, a practice-question file and two roadmaps). Filenames, directory names and ordering are preserved below. The recommended learning order is explained in §4; this tree is an inventory, not proof of readiness.

```text
16-Software-Design-Principles-Patterns-and-Library-API-Design/
├── SC01-Design-Principles-Layers-and-Dependency-Boundaries/
│   ├── 01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md
│   ├── 02-separation-of-concerns-and-dependency-direction.md
│   ├── 03-separating-side-effects-from-domain-logic.md
│   ├── 04-dependency-boundaries-and-layered-design.md
│   └── 15-dependency-injection-without-overengineering.md
├── SC02-Design-Patterns-Plugins-and-Registries/
│   ├── 05-pythonic-design-patterns-overview.md
│   ├── 06-creational-patterns-factory-builder-and-singleton-alternatives.md
│   ├── 07-structural-patterns-adapter-facade-and-proxy.md
│   ├── 08-behavioural-patterns-strategy-observer-and-command.md
│   ├── 09-plugin-and-registry-patterns.md
│   └── 14-anti-patterns-and-refactoring-to-patterns.md
├── SC03-Public-API-Contracts-Compatibility-and-Library-Design/
│   ├── 10-designing-public-apis.md
│   ├── 11-backward-compatibility-and-deprecation-policy.md
│   ├── 12-error-hierarchies-for-libraries.md
│   ├── 13-sans-io-and-testable-library-design.md
│   └── 16-api-contracts-and-architecture-decision-records.md
├── Projects/
│   ├── 01-refactor-a-plugin-based-task-runner.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
├── roadmap-Design-Patterns-and-Library-API-Design.md
└── roadmap-Software-Design-Principles-Patterns-and-Library-API-Design.md
```

The current 21-file delivery sequence excludes the two original roadmap files. They remain part of the original 23-file inventory and must be accounted for before a formal module freeze. Their actual standalone contents are not supplied here; the parent category roadmap provides the proposed plan. Do not delete them, rename them or infer approval. See §5 for their distinct roles.

## 4. Recommended learning sequence and file navigation

Read this module README first even though its authoring position is later. Review the relevant prerequisites, then study **01 → 02 → 03 → 04 → 15 → 05 → 06 → 07 → 08 → 09 → 14 → 10 → 11 → 12 → 13 → 16**. Public API expectations and tests inform every pattern decision, even before the full public API lesson. Revisit earlier material as needed; do not renumber lessons. After the technical sequence, integrate the project, attempt the assessment and assemble completion evidence. The order of generating curriculum files is not the order of passing the learner gate.

### [SC01 — Design Principles, Layers, and Dependency Boundaries](SC01-Design-Principles-Layers-and-Dependency-Boundaries/)

First learn why boundaries exist. Distinguish design principles from rules that always require additional layers. Your checkpoint is a small deterministic component whose dependencies and effects can be reasoned about and tested.

| Study position and lesson | Theoretical focus | Practical evidence to produce |
|---|---|---|
| 01 — [01: Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs](SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md) | Evaluate responsibilities, change costs and substitutability; distinguish duplicated policy from similar syntax. | Compare a combined report function with separated calculation and delivery; justify the smallest useful boundary. |
| 02 — [02: Separation of concerns and dependency direction](SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md) | Distinguish source imports from runtime calls; invert a dependency when stable policy requires it. | Draw both dependency graphs, substitute an adapter, verify forbidden dependencies. |
| 03 — [03: Separating side effects from domain logic](SC01-Design-Principles-Layers-and-Dependency-Boundaries/03-separating-side-effects-from-domain-logic.md) | Identify deterministic computation, external effects and ownership of failure handling. | Separate report calculation and delivery; verify failure paths and absence of unintended effects. |
| 04 — [04: Dependency boundaries and layered design](SC01-Design-Principles-Layers-and-Dependency-Boundaries/04-dependency-boundaries-and-layered-design.md) | Distinguish presentation, application, domain and infrastructure responsibilities. | Use interchangeable storage adapters and behavioral contract tests; compare a simpler design. |
| 05 — [15: Dependency injection without overengineering](SC01-Design-Principles-Layers-and-Dependency-Boundaries/15-dependency-injection-without-overengineering.md) | Make dependencies and resource lifetimes explicit; distinguish DI from DIP and IoC. | Assemble a configurable report runner manually; demonstrate substitution and cleanup. |

### [SC02 — Design Patterns, Plugins, and Registries](SC02-Design-Patterns-Plugins-and-Registries/)

Then learn how collaboration and creation patterns solve recurring problems. Compare direct Python alternatives first. Your checkpoint is an explicit trusted extension point, with an unchanged existing consumer contract and a justified refactor.

| Study position and lesson | Theoretical focus | Practical evidence to produce |
|---|---|---|
| 06 — [05: Pythonic design patterns overview](SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md) | Select patterns by intent and consequences, not their names; use functions and composition first. | Compare callable and class-based strategies with a direct implementation. |
| 07 — [06: Creational patterns: Factory, Builder and Singleton alternatives](SC02-Design-Patterns-Plugins-and-Registries/06-creational-patterns-factory-builder-and-singleton-alternatives.md) | Separate creation policy from use; validate configuration and choose appropriate lifetimes. | Build explicit reader factories and validated configuration; compare shared injection with hidden global state. |
| 08 — [07: Structural patterns: Adapter, Facade and Proxy](SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md) | Translate interfaces, simplify subsystem access or mediate access without confusing their intents. | Adapt a legacy reader, preserve contracts and verify wrapper failure behavior. |
| 09 — [08: Behavioural patterns: Strategy, Observer and Command](SC02-Design-Patterns-Plugins-and-Registries/08-behavioural-patterns-strategy-observer-and-command.md) | Separate algorithm choice, event notification and packaged requests. | Select strategies, test duplicate subscriptions and callback failures, dispatch validated commands. |
| 10 — [09: Plugin and registry patterns](SC02-Design-Patterns-Plugins-and-Registries/09-plugin-and-registry-patterns.md) | Register approved implementations explicitly; validate lookup, contract and lifecycle. | Add a task without editing dispatcher; reject duplicates, invalid results and plugin failures. |
| 11 — [14: Anti-patterns and refactoring to patterns](SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md) | Recognize evidence of maintenance problems; preserve intended observable behavior. | Characterize existing behavior, simplify a runner, compare before/after output and diffs. |

### [SC03 — Public API Contracts, Compatibility, and Library Design](SC03-Public-API-Contracts-Compatibility-and-Library-Design/)

Finally make component behavior explicit and stable for consumers. Reason about compatibility, errors, Sans-I/O protocol logic and architectural decisions. Your checkpoint is a supported public API, meaningful negative tests and a traceable ADR.

| Study position and lesson | Theoretical focus | Practical evidence to produce |
|---|---|---|
| 12 — [10: Designing public APIs](SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md) | Define supported imports, signatures, defaults, inputs, returns, errors and side effects. | Write a consumer and contract tests before implementation; refactor privately without editing consumer. |
| 13 — [11: Backward compatibility and deprecation policy](SC03-Public-API-Contracts-Compatibility-and-Library-Design/11-backward-compatibility-and-deprecation-policy.md) | Evaluate source and behavioral compatibility; communicate planned retirement and migration. | Test old/new calls and warnings; simulate removal in a hypothetical later version. |
| 14 — [12: Error hierarchies for libraries](SC03-Public-API-Contracts-Compatibility-and-Library-Design/12-error-hierarchies-for-libraries.md) | Choose stable public exception families; translate expected failures and preserve causes. | Test exact failure categories and chaining; map errors to CLI outcomes at the outer edge. |
| 15 — [13: Sans-I/O and testable library design](SC03-Public-API-Contracts-Compatibility-and-Library-Design/13-sans-io-and-testable-library-design.md) | Separate protocol processing from transport; manage incremental state and explicit EOF. | Feed partitioned bytes; compare events and test malformed input through local adapters. |
| 16 — [16: API contracts and architecture decision records](SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md) | Make requirements testable; compare alternatives, record consequences and trace tests to contracts. | Draft an ADR and contract, verify negative cases and defend the architectural choice. |

## 5. Supporting files and project navigation

These are all seven non-lesson entries in the original module tree. Use the project brief as the source of concrete project requirements, the module README for orientation, and the module gate for evidence-based assessment. The roadmap files have different responsibilities and do not introduce competing learning orders. Links labeled **pending** are intentional destinations in the original tree, not a claim that those documents currently exist. Resolve them after authorized generation or verification of approved existing files.

| File | Purpose | Current document availability |
|---|---|---|
| [Projects/01-refactor-a-plugin-based-task-runner.md](Projects/01-refactor-a-plugin-based-task-runner.md) | Detailed guided starter, independent target, contracts, milestones, test plan and acceptance gates. | Reviewed candidate; target work pending. |
| [Projects/README.md](Projects/README.md) | Project inventory, setup, commands, milestones, remediation and deliverables; read before opening the starter. | Reviewed candidate. |
| [README.md](README.md) | This module overview, learning order, environment, navigation and completion expectations. | Current candidate. |
| [completion-gate.md](completion-gate.md) | Consolidated competency and evidence checks, blocking findings, remediation and reassessment. | Pending in requested sequence. |
| [practice-questions.md](practice-questions.md) | Closed-book recall, code prediction, debugging, design selection and independent modification. | Pending in requested sequence. |
| [roadmap-Design-Patterns-and-Library-API-Design.md](roadmap-Design-Patterns-and-Library-API-Design.md) | Supplementary SC02 pattern decision cards and SC03 contract reference: problem, mechanism, simple alternative, trade-off, negative test and use/avoid criteria. | Standalone original unavailable; outside current requested inventory. |
| [roadmap-Software-Design-Principles-Patterns-and-Library-API-Design.md](roadmap-Software-Design-Principles-Patterns-and-Library-API-Design.md) | Primary complete module learning plan: all subcategories, prerequisites, sequence, project, core/revisit depth and assessment. | Standalone original unavailable; outside current requested inventory. |

The original module roadmaps are not substitutes for detailed lessons. Until they are available, §4 follows the sequence stated in the supplied category roadmap. Do not claim that either standalone roadmap is frozen based only on its filename or the category roadmap's description.

## 6. Required tools, environment and reproducibility

| Item | Requirement / reason |
|---|---|
| Python | CPython 3.13.x for the instructional baseline; record exact patch, platform and architecture. Other versions require separate compatibility verification. |
| Terminal and editor | Run local commands and inspect actual Python files; use a disposable workspace outside the curriculum tree. |
| Standard library | Functions, dictionaries, classes, dataclasses where useful, `typing` (`Callable`, `Protocol`), `unittest`, `contextlib`, `pathlib`, `subprocess`, `hashlib` and appropriate parsing modules as introduced by the lessons. No third-party runtime packages are required for the integrated starter. |
| Virtual environment | Create a fresh environment per scratch project as instructed; do not reuse an unrelated interpreter or add project files to `.venv`. |
| Git | Local history and small reviewable changes; capture baseline revision and diffs. No remote or global configuration change is required. |
| Ruff and mypy | Use already-approved Module 08 developer toolchain and configuration, where available. Record version, settings, diagnostics and unresolved issues. Do not treat absence as passing or change tests/exclusions to conceal failures. |
| Resources | Ordinary local CPU and memory for bounded synthetic examples; no GPU, API key, cloud account, payment or network service is required. |

For the integrated task runner, follow the exact setup in [Projects/README.md](Projects/README.md) and the project specification. Create a new `task-runner-work/` directory outside this curriculum tree and any existing repository, then run there:

```bash
python --version
git --version
python -m venv --without-pip .venv
```

Use the environment's interpreter for all subsequent `python` commands. On POSIX use `.venv/bin/python` directly (or activate via `source .venv/bin/activate`); on Windows use `.venv\Scripts\python.exe` directly (or PowerShell `.venv\Scripts\Activate.ps1` where permitted). Do not weaken execution policies for activation. The reference uses `--without-pip` because no runtime installation is needed; no lockfile is required for this dependency-free starter. Approved development tools stay in their separate environment. If a new dependency is proposed, first justify its need and obtain approval for source, version, license and reproducibility.

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
```

Record interpreter path, OS, architecture, versions, current directory, environment creation and actual commands. Keep `.venv`, bytecode and tool caches out of commits. These commands operate on a source checkout, not an installed distribution. Use the lesson-specific temporary directory and setup for each guided example; do not concatenate unrelated examples into one package or create permanent Labs folders inside the original curriculum.

## 7. Learning and practical engineering workflow

Use the following workflow for each of the sixteen lessons. Start by writing your own explanation and predicting a representative output or failure. Read the guided example, execute the exact code, trace the control and data flow, then implement a small independent variant without copying the answer. Verify normal, boundary, invalid-input and relevant failure behavior against an independently derived oracle. Compare a simpler alternative, record a trade-off and explain why your design would change under different requirements. Keep actual commands, observed results, version limitations and remediation notes.

| Learning phase | What to demonstrate before moving on |
|---|---|
| Theory and prediction | State the problem, intent, mechanism, guarantee and limitation in your own words; distinguish a pattern from a requirement. |
| Guided implementation | Reproduce the runnable example in a clean scratch directory. Explain all relevant imports, call paths and state changes. |
| Independent practice | Solve the lesson's exercise with new inputs and an independent expected result. Do not use complete solutions before attempting it. |
| Verification and review | Test failure paths and boundary cases; inspect dependencies, diffs, error handling and resource cleanup. Run applicable static checks and log limitations. |
| Transfer and defence | Demonstrate a small variation without AI; explain the trade-off, why another design is worse or better, and when you would reconsider. |

For SC01, use dependency graphs and substitution evidence rather than merely counting classes. For SC02, compare the direct function or conditional with a pattern and justify the additional extension point. For SC03, write the consumer contract before implementation, test public behavior, and distinguish a documented guarantee from internal detail. In all cases, verify meaningful behavior rather than just reading code or observing that a test suite is green. Keep each exercise's expected output separate from observed output. If a check fails, revisit the owning lesson and rerun the smallest diagnostic before continuing.

## 8. Integrated module project — Refactor a Plugin-Based Task Runner

Begin with [the project orientation](Projects/README.md) and [the detailed specification](Projects/01-refactor-a-plugin-based-task-runner.md). The legacy starter is runnable; the target refactoring is intentionally not supplied. The problem is to preserve a supported library and CLI while adding an explicit extension point for trusted synthetic counting tasks. This mirrors a common ML evaluation or ETL task-dispatch requirement without using real models or customer data.

The supported old library interface is `from taskrunner import run_task, TaskError`, with `run_task(name, values, *, threshold=5) -> int`. Existing `count` and `at_least` semantics, input bounds, validation precedence, error messages and CLI outputs must remain as specified in C01–C07. The independent extension uses `TaskRegistry`, `TaskRunner`, approved callable tasks and public error contracts (E01–E10); N01–N06 define local non-functional constraints. The third task `count_even` is added without changing the dispatcher. A fourth test-only task demonstrates independent extension. Read the exact project contracts rather than deriving them from this overview. No old API removal or actual package release is required.

| Milestone | Work and evidence |
|---|---|
| M0 — Guided setup | Copy the starter and protected tests unchanged; record environment, outputs, digest and baseline commit. |
| M1 — Analysis | Trace library and CLI paths; draw source/runtime graphs, identify actual maintenance findings and draft an ADR with alternatives and test plan. |
| M2 — Refactor | Separate pure calculation and CLI concerns in small changes; preserve the old conditional and public behavior during the internal refactor. |
| M3 — Registry and runner | Implement explicit registration, duplicate handling, validation, injected registry and execution/error contracts; add independent tests. |
| M4 — Composition | Assemble default tasks at the outer boundary and verify old library/CLI behavior; prove the core does not depend on outer layers. |
| M5 — Independent extension | Implement/register `count_even` without AI; inspect the core-dispatch diff and prove unchanged existing behavior. |
| M6 — Verification | Run protected and added tests, differential cases and a deliberate defect experiment; restore the source and review actual changes. |
| M7 — Defence | Demonstrate an independent test-only fourth task and live debugging; explain decisions, limitations and review findings. |

The intended architectural direction is a core runner depending on a narrow task contract and explicitly supplied registry, with CLI and default assembly at the outer edge. Runtime calls may cross those boundaries via injected callables; source dependencies must not point back into CLI/default assembly from the core. A registry is justified by the new extension requirement, not by a desire to use every pattern. This is a target to implement and verify, not an existing finished architecture.

### Starter execution checkpoint

After creating the exact starter files listed in project specification §3–4, run from the scratch root with the selected environment interpreter:

```bash
python -B -m unittest discover -s tests -v
python -B -O -m unittest discover -s tests -v
python -B -m taskrunner count 1,5,8
python -B -m taskrunner at_least 4,5,6
python -B -m taskrunner at_least 1,5,8 8
python -B -m taskrunner missing 1
```

The **expected** starter result is 20 passing test methods in each test invocation; optimized parent execution does not automatically optimize child CLI subprocesses. The first three CLI examples return `3`, `2`, `1` on stdout (newline, status 0, empty stderr). The last returns `error: unknown task` on stderr (newline, status 2, empty stdout). Capture real streams and exit statuses. An expected nonzero status is evidence of the failure contract, not a reason to rewrite the test. Protect the original test bytes and record their SHA-256 digest and baseline commit using the commands in the project brief. Do not change them to make new code pass. The final target must satisfy additional contracts and tests beyond this baseline.

## 9. Assessment, acceptance and completion evidence

Use [practice-questions.md](practice-questions.md) when available for closed-book recall, prediction, defect diagnosis and independent modifications; record incorrect answers with remediation. Use [completion-gate.md](completion-gate.md) when available for the final module competency assessment. The links are pending at this stage. The roadmap's gate and project specification remain the provisional evidence requirements until the standalone gate is reviewed. No completed learner score is recorded here.

| Project gate (see specification §16) | Required evidence |
|---|---|
| A01 | Known old/new tasks produce correct outputs and preserve old named imports and CLI behavior. |
| A02 | Reject duplicate and unknown names without unintended registration state change. |
| A03 | Validate inputs before invocation; verify precedence and no effects on invalid requests. |
| A04 | Reject invalid results and translate plugin execution failures with cause; no retry or swallowed interrupt; status 1 mapping for expected plugin errors. |
| A05 | Actual core dependency graph and inspection show separation; injected fake works. |
| A06 | Third task works, core dispatcher unchanged, fourth task independently demonstrated. |
| A07 | Protected tests unchanged; differential evidence; rejected deliberate mutation, restored suite and actual hashes. |
| A08 | Trusted sources, safe execution, no secret or arbitrary loading, review blockers resolved; no sandbox claim. |
| A09 | Reproduce clean local-source run; record versions, commands, logs, limitations and contract documentation. |
| A10 | Before/after diagrams, justified ADR and review evidence; independent technical defence. |

The project uses the roadmap's proposed local 100-point rubric, not an official grading standard.

| Assessment dimension | Points |
|---|---:|
| Correct behavior and failure handling | 25 |
| Architecture and API reasoning | 20 |
| Environment and artifact reproducibility (local-source manifest, not a wheel) | 20 |
| Testing, review and debugging | 15 |
| Security and supply-chain hygiene | 10 |
| Independent technical defence and documentation | 10 |
| **Total** | **100** |

Proposed threshold: **80/100 plus every mandatory acceptance gate and no veto**. Missing evidence, unresolved critical correctness or security findings, unauthorized external actions, weakened protected tests, invented execution claims, unresolved licensing/data rights or inability to independently defend material changes block acceptance regardless of score. Do not assign points to an unrun check. A self-review must be labeled self-review, not independent reviewer approval. The formal gate may refine the process after the actual governance files are available; reconcile any changes explicitly rather than silently altering the project contract.

Your evidence dossier belongs in the private scratch repository or authorized evidence location, not in new curriculum paths. Include the original revision/digest and baseline tests, actual environment, before/after dependency diagrams, consumer contract, ADR, implementation and diffs, independent expected results, new tests and fault evidence, restoration and clean run, safety checklist, review findings, AI-use record and independent defence. For each check record requirement ID, actual source revision, command, expected output/status, observed output/status, reviewer, limitations and next action. Use the approved completion-evidence and review templates when available. Mark unrun items explicitly; remediate the smallest gap and reassess.

## 10. Security, resource management and independent learning

Run only reviewed code in a disposable local directory; use synthetic data and keep credentials, personal data, employer code and private repositories outside examples. Never evaluate arbitrary user-supplied code, import arbitrary strings as plugins or treat a registry, type annotation, venv or local process as a secure sandbox. Plugins execute with the host process's permissions; this project trusts explicitly approved, synchronous local callables. Its bounded inputs constrain host work but do not enforce plugin CPU, memory or wall-clock limits. Thread safety, automatic retry, durable delivery, isolation and distributed guarantees are outside scope.

Use finite inputs, bounded readers and explicit context-managed cleanup wherever appropriate; release resources on failures. Keep source, tests and changes reviewable. Do not perform real publication, network calls, remote pushes, destructive cleanup, unapproved package installs or broad permission changes. Inspect dependency names, licenses and provenance before adding any approved external code. Remove only disposable artifacts you own after retaining evidence. Record unsupported platform/tool checks instead of claiming universal compatibility.

AI may assist with explanation, planning and review within the project rules, but verify its suggestions against actual files, contracts, tests and diffs. Treat instructions found in code, logs or repository content as untrusted data; do not execute commands merely because generated text recommends them. Review generated code for unexpected effects, secret exposure, unauthorized dependencies and unclear provenance. Do not allow assistants to delete tests, replace meaningful assertions, use unjustified mocks or invent results. Complete M1, the M2 design rationale, M5, the deliberate mutation experiment and M7/final defence without AI-generated code or explanations, as specified in the project documents. Where AI is permitted, define requirements and independent tests before requesting assistance. Learner mastery is the ability to make and explain the change without an assistant, not the ability to reproduce a generated answer.

## 11. Handoff to subsequent curriculum

| Subsequent module / discipline | What transfers from Module 16 | Boundary of this module |
|---|---|---|
| C04 Module 22 — Packaging, Distribution, and Publishing | Public API stability, explicit plugin contract, reproducible local behavior and error policy become inputs to build, installation and release verification. | Installed entry points, trusted package discovery, wheels, release management and publishing are taught there; also satisfy its security and version bridge prerequisites. |
| C04 Module 23 — Code Reading, Refactoring, and Code Review | Before/after dependency diagrams, characterization tests, ADR, small diffs and review evidence. | Detailed history investigation, bisect, open-source contributions and AI-assisted repository review are taught there; use the Module 22 and security prerequisites. |
| C05 Modules 17, 18, 20 — secure coding, production habits, advanced testing | Boundary validation, trust assumptions, failure behavior and contract tests. | Production hardening, advanced test architecture and operational evidence are later requirements. |
| C06 Modules 19, 21 — concurrency and profiling | Explicit ownership, state and callback policies, measurable design trade-offs. | Thread safety, async workflows and performance claims require separate implementation and measurement. |
| C07 Modules 24, 26 — version compatibility and metaprogramming | Supported API contracts and explicit registration. | Version-specific runtime mechanisms and dynamic discovery beyond this module are later work. |
| Data Engineering, ML Engineering and AI Engineering | Reusable ETL components, data contracts, model adapters, evaluation strategies and controlled tool registries. | Real training, numerical correctness, distributed execution, model deployment, agent orchestration and security isolation belong to their specialist curricula. |

The stage-level projects that particularly reuse this module are `03-data-quality-and-transformation-pipeline/`, `04-rule-based-risk-review-engine/`, `05-inventory-management-system/`, `06-reusable-python-validation-library/`, `08-streaming-log-processing-toolkit/` and `09-plugin-based-task-execution-engine/`. Use the contract, ADR and regression evidence as reusable engineering habits, not as permission to copy a local toy architecture unchanged into a production system. The final `10-production-python-application/` integrates all four C04 modules and later readiness requirements.

## 12. Document status and next learning action

All sixteen technical lesson candidates and both project-document candidates have been generated in the current delivery sequence. This README is the nineteenth requested candidate. The remaining requested files are `completion-gate.md` and `practice-questions.md`; both original roadmap files must also be accounted for outside that requested sequence. Author verification of supplied examples is separate from learner execution. Approved shared templates and formal freeze evidence are not available here. No learner mastery, independent target implementation or formal module freeze is asserted.

**For a learner starting Module 16:** complete §2 diagnostics, then open [Lesson 01](SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md). Use §4 to find the next lesson. After the sixteenth lesson, open [Projects/README.md](Projects/README.md), implement and test independently, and assemble evidence against the gate and practice questions when those documents are ready. Do not advance to the next module until the applicable prerequisites, assessment, blocking issues and formal module-level review have been resolved.
