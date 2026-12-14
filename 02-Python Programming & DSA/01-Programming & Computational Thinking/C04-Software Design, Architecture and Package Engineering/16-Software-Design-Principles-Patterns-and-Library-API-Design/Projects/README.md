# Projects — Software Design Principles, Patterns, and Library API Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**File:** `Projects/README.md`  
**Curriculum position:** Category 37/77 · Module 18/23 · Requested inventory 18/21

## 1. Start here

This folder contains the integrated engineering assignment for Module 16. You will take a small working Python task runner, understand its actual behavior, preserve that behavior while improving its design, and introduce a new trusted task without changing the core dispatcher. The project applies the sixteen preceding lessons to a single reviewable change. It is not a collection of pattern demos, a distributed job system, or a production ML platform.

| Project | Purpose | Work status |
|---|---|---|
| [01 — Refactor a Plugin-Based Task Runner](01-refactor-a-plugin-based-task-runner.md) | Modernize a local ML evaluation counting utility while maintaining its library and CLI contracts. | Guided starter supplied; target implementation, learner evidence and acceptance pending. |

Use the linked project specification as the authoritative assignment for concrete C01–C07, E01–E10, N01–N06 requirements, B01–B11 test groups and A01–A10 acceptance gates. This README is a navigation and execution guide, not an alternative contract. Read the full specification before editing any code. The curriculum contains these two project documentation files only; the scratch repository you create is separate. The README you write for your own implementation is a project deliverable, not this document.

### Learning outcomes

You should be able to establish a baseline from existing code, identify maintenance problems without inventing defects, choose justified abstractions, preserve supported public behavior, inject dependencies explicitly, isolate task computation from CLI concerns, add a trusted plugin, verify failure paths, and explain the result without an assistant. Your evidence must include an ADR, test results, actual change history, code review and an independent extension demonstration.

## 2. Entry checklist and lesson navigation

Before M0, review Module 08 (modules, imports, environments and code quality), C03 Modules 10–12 (classes, constructors, callables, protocols and lifecycle), C02 Module 06 (exceptions and chaining) and Module 09 (tests). Demonstrate that you can run a package using `python -m`, write a small callable, catch a specific exception and write positive and negative unit tests with literal independent expectations. If any diagnostic fails, revisit that prerequisite and repeat it without copying a solution. File generation is not proof of readiness.

Follow the established nonnumeric lesson sequence below. Use the second column as a remediation map when a milestone fails; it is not a requirement to implement every pattern.

| Lesson (in recommended study order) | Project application |
|---|---|
| [16.01 — Coupling, cohesion and design principles](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md) | Identify actual maintenance coupling; justify minimal separation. |
| [16.02 — Separation of concerns and dependency direction](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md) | Draw source dependencies separately from runtime calls. |
| [16.03 — Separating side effects](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/03-separating-side-effects-from-domain-logic.md) | Keep counting free of CLI output. |
| [16.04 — Layered dependency boundaries](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/04-dependency-boundaries-and-layered-design.md) | Keep the core independent of assembly and presentation. |
| [16.15 — Explicit dependency injection](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/15-dependency-injection-without-overengineering.md) | Inject an instance-local registry and test substitutes. |
| [16.05 — Pythonic pattern selection](../SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md) | Compare direct calls and a registry before choosing a pattern. |
| [16.06 — Creational patterns and shared-instance alternatives](../SC02-Design-Patterns-Plugins-and-Registries/06-creational-patterns-factory-builder-and-singleton-alternatives.md) | Assemble dependencies explicitly; avoid unnecessary factories or global instances. |
| [16.07 — Structural patterns](../SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md) | Preserve the package facade and separate CLI adaptation. |
| [16.08 — Behavioural patterns](../SC02-Design-Patterns-Plugins-and-Registries/08-behavioural-patterns-strategy-observer-and-command.md) | Use interchangeable callable strategies; justify omitting Command/Observer. |
| [16.09 — Plugins and registries](../SC02-Design-Patterns-Plugins-and-Registries/09-plugin-and-registry-patterns.md) | Enforce registration and lookup contracts; explain trust boundaries. |
| [16.14 — Anti-patterns and refactoring](../SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md) | Characterize, refactor incrementally, compare diffs and retest. |
| [16.10 — Public API design](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md) | Preserve names, signatures, results and documented errors. |
| [16.11 — Compatibility and deprecation](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/11-backward-compatibility-and-deprecation-policy.md) | Identify old consumer guarantees; no deprecation is required here. |
| [16.12 — Library error hierarchies](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/12-error-hierarchies-for-libraries.md) | Translate plugin exceptions narrowly and preserve causes. |
| [16.13 — Sans-I/O library design](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/13-sans-io-and-testable-library-design.md) | Keep computation independent of external I/O; no protocol parser required. |
| [16.16 — API contracts and ADRs](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md) | Record alternatives, decision and requirements-to-test evidence. |

## 3. Environment and safe setup

Use a fresh disposable local `task-runner-work/` directory outside the curriculum tree and any real repository. Open your terminal there. The reference runtime is CPython 3.13.x with the standard library; no runtime packages, pip installation, GPU, credentials, remote repository, network access or paid service are needed. Use Git and a text editor; use already-approved Ruff and mypy in the Module 08 development environment for quality checks (record versions/configuration and any unavailable checks). Do not install tools into the dependency-free runtime environment just to obtain a green report.

```bash
python --version
git --version
python -m venv --without-pip .venv
```

On Linux/macOS activate with `source .venv/bin/activate`; in PowerShell use `.venv\Scripts\Activate.ps1` if permitted. Alternatively, use `.venv/bin/python` or `.venv\Scripts\python.exe` directly in place of `python` throughout. Verify the interpreter:

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
```

Do not change global shell execution policy or global Git configuration. Record OS, Python patch version, tool versions, working directory and interpreter path. The commands assume a local source checkout, not an installed package. Keep `.venv`, bytecode and tool caches out of commits using the ignore file in specification §3. No `pyproject.toml`, wheel, entry-point discovery or publishing is required; those topics belong to Module 22. The intended environment is Python 3.13, not a claim of verified support for every OS or interpreter.

## 4. Obtain the baseline and reproduce it

From [the project specification](01-refactor-a-plugin-based-task-runner.md), follow §3–4 verbatim: create `.gitignore`, `taskrunner/_legacy.py`, `taskrunner/__init__.py`, `taskrunner/__main__.py`, and `tests/test_legacy_contract.py`. Keep the supplied test bytes unchanged. Work from the scratch root, not inside `taskrunner/`.

```text
task-runner-work/
├── .gitignore
├── taskrunner/
│   ├── __init__.py
│   ├── __main__.py
│   └── _legacy.py
└── tests/
    └── test_legacy_contract.py
```

Before changing production code, run the following commands separately. The unknown-task example intentionally exits nonzero.

```bash
python -B -m unittest discover -s tests -v
python -B -O -m unittest discover -s tests -v
python -B -m taskrunner count 1,5,8
python -B -m taskrunner at_least 4,5,6
python -B -m taskrunner at_least 1,5,8 8
python -B -m taskrunner missing 1
```

Expected baseline outcomes (record your own actual results): both test invocations run 20 methods successfully; the optimized parent does not automatically pass `-O` to children. `-B` inhibits writing bytecode, not reading an existing cache; use a clean scratch checkout or clean verified cache state for fault experiments. The three success commands print `3`, `2`, and `1` respectively followed by a newline, with empty stderr and status 0; the missing-task command emits `error: unknown task` followed by a newline on stderr, with empty stdout and status 2. In POSIX shells inspect `$?` immediately; in PowerShell inspect `$LASTEXITCODE` immediately. Compare streams and codes, not just visible text. A nonzero status expected by the contract is a successful negative test.

```bash
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('tests/test_legacy_contract.py').read_bytes()).hexdigest())"
```

Save the digest, exact baseline source and outputs. Follow specification §4.3 to create and inspect a local baseline commit; do not push. The hash detects changes in bytes, not completeness or authenticity. If a test fails, check copied code, selected interpreter, working directory and import origin before editing. Do not change the baseline oracle to hide the failure.

## 5. Target behavior and architecture at a glance

The public named imports `run_task` and `TaskError` must remain valid. The existing library signature retains keyword-only `threshold=5`; exact integer inputs are bounded 0–100 and tuples have at most 128 elements. Reject `bool`, malformed names, invalid values and invalid thresholds in the documented order before lookup. CLI input is an empty string or comma-separated ASCII digit tokens under the constraints in §5; arity and token parsing precede library validation. An empty batch is valid; use a subprocess argument list to preserve an empty argument if your shell changes it. Do not relax the threshold check for tasks that ignore it.

| Operation | Expected result |
|---|---|
| `run_task("count", (1,5,8))` | `3` |
| `run_task("at_least", (4,5,6))` | `2` |
| `run_task("at_least", (4,5,6), threshold=6)` | `1` |
| `run_task("count_even", (0,1,2,3))` (target only) | `2` |
| Unknown well-formed name with valid values | `UnknownTaskError` in target, still catchable as `TaskError`; old CLI status 2. |
| Plugin returns `True` or count outside `[0,len(values)]` | Target `PluginResultError`; CLI status 1 when encountered. |
| Plugin raises `Exception` | Target `PluginExecutionError`, original cause retained; CLI status 1. |

Target-only behaviors are requirements, not verified execution results. Do not register a deliberately failing default task to test CLI status 1: inject synthetic failure at the CLI boundary as required in §10. Default public `run_task` and CLI must work with the three trusted tasks. No retry, automatic rollback or deprecation is required. The old base error remains a `ValueError` subclass; supported exact messages and failure precedence are defined in §5 and §7. Public additions do not promise unchanged wildcard import behavior.

Proposed source organization (arrows denote source dependencies; runtime task invocation is separate):

```text
public package facade --> default assembly --> built-in task functions
                                |
                                v
                         registry / runner --> contracts and errors
                                |
                                +-- runtime call --> selected task
__main__ --> CLI adapter --> injected run_task or runner interface
```

The assembly chooses and wires approved implementations. The instance-local registry owns unique name-to-callable registrations and exposes sorted immutable inventory snapshots. The runner validates, selects, calls exactly once and enforces the return envelope; callable implementations own counting semantics. The CLI owns raw argument conversion, streams and exit status. Keep the runner and tasks free from CLI/assembly imports and external effects. A runner sees its own registry's later registrations between calls; concurrent mutation is not supported. The registry does not validate semantics merely by checking callable status or result shape. For a small fixed pair of tasks, a direct conditional is often simpler; here the real extension requirement justifies explicit registration. Avoid DI containers, singleton state, automatic discovery, and unnecessary layers. See §6 for the suggested scratch layout and alternatives; document your actual design rather than copying the proposed diagram as evidence.

## 6. Implementation route and stop conditions

| Milestone | Your next action | Evidence to retain before proceeding |
|---|---|---|
| M0 | Execute guided baseline (§4). | 20 unchanged tests, exact environment, digest, baseline commit. |
| M1 | Read code, trace two call paths, analyze coupling, compare alternatives and draft ADR. | As-is graphs, source-backed findings and C/E/N test plan. |
| M2 | Refactor internals, retaining the two-task conditional initially. | Protected suite passes; pure computation and outer CLI separation; reviewed diff. |
| M3 | Write independent registry and execution tests, implement explicit injection and failure policy. | E01–E05/E08 and baseline evidence, no registration effects. |
| M4 | Assemble two defaults outside core and connect library and CLI. | Real old consumer/CLI tests and injected status-1 failures; dependency diagram. |
| M5 | Add `count_even` and explicitly register it without modifying dispatch or old tasks; no AI. | Before/after diff, new semantic oracle, real CLI and library output. |
| M6 | Run full contract, differential, fault and clean-source checks; review and remediate. | Failing unchanged tests for a deliberate defect, restoration, passing rerun, reviewed ADR. |
| M7 | Demonstrate another temporary test-only task and debug a defect without AI; write your implementation README. | Independent defense, final evidence and review record. |

Complete M1, M2 design rationale, M5, the mutation experiment and final defense without AI-generated code or explanations. Where permitted, AI may assist only after you define requirements and independent tests; verify actual changes, sources, dependencies and tool requests. Never accept test deletion, excessive mocks, skipped cases or suppressed diagnostics to manufacture success. The project brief provides graduated hints, not a completed target solution. Pause implementation at the first failing acceptance condition, diagnose a small change, resolve it and rerun the protected suite; resume the milestone only with evidence.

## 7. Verification and acceptance evidence

After each milestone, rerun `python -B -m unittest discover -s tests -v`; add your independent tests in separate test modules. Run the optimized parent suite and reproduce from a clean source directory using the documented interpreter. After M5, the expected target CLI command `python -B -m taskrunner count_even 0,1,2,3` prints `2` and exits 0. Do not try it as a baseline success. Consult the B01–B11 test plan (§10), including the 1,554-call differential plan in §10.1, independent literal oracles for each strategy, invalid input before task effects, duplicate registration integrity, unknown names, invalid results, exception cause and interrupt behavior, independent registries and live lookup, import boundaries and compatibility. Preserve the original test file; record observed results, not expected values masquerading as evidence. For the fault experiment, change only a disposable copy of the implementation, show failure using unchanged tests, restore exact source and rerun. Use real CLI subprocesses with bounded timeouts; no shell execution from plugin inputs.

| Gate | Required evidence (full criteria in §16) |
|---|---|
| A01 | Protected old contract and known new-task tests pass. |
| A02 | Duplicate registration rejected without replacing original callable; missing name fails clearly. |
| A03 | Invalid input rejected in defined order before task invocation. |
| A04 | Invalid result, plugin exception with cause, no retry, interrupt and CLI status policy verified. |
| A05 | Core independent of outer layers; injected fake demonstrates testability. |
| A06 | Third default task plus independent fourth test-only task; extension diff proves unchanged dispatch. |
| A07 | Unchanged baseline digest, differential results, detected deliberate defect and restored passing tests. |
| A08 | Reviewed trusted source, no arbitrary import, no unsafe operations, all blocking findings resolved. |
| A09 | Reproducible local-source run, accurate implementation documentation and actual logs. |
| A10 | Justified ADR, diagrams, small reviewable changes and independent technical defense. |

The roadmap-based provisional grading threshold is 80/100 **and** all ten mandatory gates with no veto. Scoring: correctness 25, architecture/API 20, reproducibility 20, tests/review/debugging 15, security/supply chain 10, independent defense/documentation 10. No score compensates for missing evidence, a critical correctness/security finding, altered protected tests, unauthorized actions, unresolved data or licensing rights or inability to defend changes. Do not mark self-review as independent approval. Apply the authorized shared standards when available; use the specification's worksheets provisionally, not as replacements for the actual approved templates.

## 8. Deliverables, safety and remediation

Use specification §15 as your submission checklist. Retain the scratch source and implementation README, baseline commit and protected digest, ADR and before/after import/runtime diagrams, test plan and actual outputs, extension diff, compatibility and mutation/restoration records, clean-run instructions, review/security/provenance and AI-use records, and no-AI defense. For each evidence record capture requirement ID, revision or digest, exact environment/command, expected and observed stdout/stderr/status, disposition, reviewer and limitation. Keep evidence local and sanitized. Only submit through an authorized channel. No actual model training, service calls, package publication or production deployment is required.

Trusted plugin code executes with process permissions; neither a dictionary, type annotation, validation nor virtual environment is a security sandbox. Use only reviewed local implementations and invented inputs, no dynamic imports from user strings, eval/exec, shell commands, secrets or unknown packages. Respect input bounds (128 scores, 32-character names, 512-character raw CSV; three defaults and at most ten test registrations). These bounds do not enforce plugin runtime, memory or permissions. Keep tests bounded; no threads, external actions, live services or unreviewed code. Preserve source and evidence before removing your own disposable workspace; never delete unrelated files or expose credentials. Check approved tools' provenance and licenses; do not declare comprehensive license or security compliance.

| If you encounter… | Revisit |
|---|---|
| Wrong imports or missing package | Module 08, specification §3–4, check interpreter and scratch root. |
| Core imports outer modules or mixes I/O | Lessons 16.02–04 and 16.15 above; inspect actual graph and §6. |
| Duplicate silently replaces task | 16.09; test previous mapping and inventory unchanged. |
| Old consumer fails after refactor | 16.10–12 and 16.14; inspect C01–C07 and protected test output. |
| All tests pass despite a wrong result | 16.08, 16.14 and 16.16; strengthen independent oracle in new tests, never rewrite protected assertions. |
| Missing ADR, evidence or failed defense | 16.16 and specification §8, §15–16; remediate and retest independently. |

## 9. Completion and next curriculum documents

The curriculum project documentation and your implementation are different deliverables. A supplied starter, proposed target architecture and passing starter tests do not constitute implementation acceptance. Finish the milestones, record actual evidence for every mandatory gate and independently defend your decisions before requesting mastery review. The full project specification contains the final defense questions and gate details. The module-level `../README.md`, `../completion-gate.md` and `../practice-questions.md` are subsequent scheduled files, not currently supplied links; consult them after generation. The two original module roadmap files remain part of the original inventory even though they are outside the current requested 21-file sequence. Module 22 owns distribution and discovery; Module 23 develops deeper codebase investigation and refactoring. Reuse the reasoning and evidence practices later in the stage-level `09-plugin-based-task-execution-engine/`, without assuming that the small runner is the larger project.
