# Module 00 — Stage 1 Overview

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`

## 1. Module overview and learning objectives

This module establishes the learning, prerequisite, engineering-verification and completion framework for the entire Programming & Computational Thinking stage. It is the starting point for planning and a reference to revisit throughout later technical modules. It is not an advanced Python course in itself, and reading it does not establish mastery or admission to the stage-level projects.

By the end of the initial overview, be able to:

- Locate the correct lesson, project brief, implementation repository and governing evidence document.
- Distinguish foundational, professional and conditional specialist competencies; identify prerequisite gaps without changing the original curriculum tree.
- Plan a study cycle involving explanation, prediction, guided work, independent variation, testing and review.
- Define expected outcomes before implementation; explain the difference between an expected result and observed execution evidence.
- Explain when each stage-level project becomes feasible, and why some projects require later categories.
- Record an honest readiness decision, unresolved gaps, remediation and the next eligible task.

The ten stage-level project briefs are located here for early planning; their technical implementation belongs after their respective prerequisite lessons. The directory order is a file inventory, not a mandatory chronological learning order. Review the actual approved planning and verification documents before applying their policies. Links below point to the original curriculum paths, including paths designated for future or not-yet-assembled files. A missing link target must be obtained or placed before relying on its contents; it does not authorize inventing its policy.

## 2. Parent curriculum and boundaries

Stage 1 develops independent Python programming and practical software engineering. C01 establishes problem specification, core types, control flow, functions and collection processing; later categories develop engineering mechanisms and specialist depth. The following category mapping preserves the parent tree; module numbers are stage-wide and do not imply that every number must be studied in strict numerical order.

| Stage 1 category | Modules | Contribution |
|---|---|---|
| C01 — Programming and Computational Thinking Foundations | 00–05 | Planning, computation, data representation, control, functions and collection reasoning. |
| C02 — Practical Python and Data Processing | 06, 07, 14, 15, 25 | Exceptions, validation, resource management, files and CLI, standard library, binary/text and visualization/notebooks. |
| C03 — Object-Oriented and Advanced Python Programming | 10–13 | Domain models, typing and interfaces, lazy iteration, decorators and advanced object design. |
| C04 — Software Design, Architecture and Package Engineering | 08, 16, 22, 23 | Modules/dependencies, design principles, packages and code review. |
| C05 — Software Quality, Security and Production Engineering | 09, 17, 18, 20 | Testing/debugging, secure coding, production habits and test architecture. |
| C06 — Concurrency, Parallelism and Performance Engineering | 19, 21 | Appropriate concurrency models and measured runtime/memory behavior. |
| C07 — Advanced Python Language and Runtime Engineering | 24, 26, 27 | Version compatibility, dynamic Python and runtime implementation depth. |

Use the approved core/specialist map to determine mandatory and conditional coverage; this overview does not reclassify modules. A lesson may preview a mechanism before its owning module and revisit it when prerequisites are met.

**Boundary with later DSA:** The parent discipline tree names the next stage `02-Data Structures & Algorithms/`, while its first category contains `00-Stage-3-Overview/`. Preserve both original labels. This is a naming discrepancy in the supplied roadmap, not evidence of a separate third stage. Do not infer or create another stage. Formal algorithm design, interview pattern practice, graph and optimization algorithms, and advanced data structures belong to the DSA roadmap. C01 introduces collection choice, growth reasoning and correctness only to the depth needed for Python programs. Later backend, data, ML and AI engineering disciplines own production-scale system design and deployment. Consult the boundary map for approved reconciliation.

## 3. Prerequisite knowledge and learning environment

### Entry diagnostic

Before technical lessons, check whether you can create a folder, edit and save a plain text file, navigate to the correct working directory, run a simple Python script or REPL expression, read a basic error message and perform elementary arithmetic. If not, return to the relevant Computer Fundamentals or terminal lesson. The overview can be read and planning records prepared without advanced coding; do not require Git, OOP, packaging or concurrency mastery at entry.

| Capability | Small readiness demonstration | If not yet demonstrated |
|---|---|---|
| Files and paths | Create a disposable folder and identify the absolute and relative locations of a text file. | Practice filesystem and terminal fundamentals. |
| Arithmetic | Calculate a total and explain each operation in order. | Review basic arithmetic; do not confuse paise and rupees. |
| Interpreter | In a local interpreter, predict and evaluate `125 + 250`; explain the result 375. | Follow interpreter setup and Module 02 guidance with a mentor. |
| Error reading | Identify a file name and line number in a simple error message without deleting evidence. | Revisit terminal literacy; deepen debugging in Module 09. |
| Learning evidence | Record expected versus actual outcome for one small task and what remains uncertain. | Practice with the evidence standard before claiming a pass. |

### Tools and environments

Start with a text editor, terminal, Python interpreter and a disposable local workspace. The roadmap uses Python 3.12 as a conservative example baseline, not the newest-version claim or proof of installed compatibility. The companion briefs propose 3.12, with P06–P10 proposing a 3.12/3.13 matrix; follow each brief and the approved version register. Record actual OS, interpreter implementation/version, executable, dependencies and tool versions. Do not assume one platform's shell command applies to every other platform.

Use version control, isolated virtual environments, pip, pytest, package build tooling, type checking and CI when their owning modules and projects introduce them. A virtual environment isolates packages but does not sandbox code. Install the specified verified dependencies in that environment; do not install random packages to fix an import error. From Python 3.12, setuptools is not installed by default as a core venv dependency. Use each project's documented setup and verify the actual import location. P07 proposes HTTPX; most briefs use the standard library at runtime. Exact dependencies, build versions and commands belong to the individual brief and approved source register, not this navigation document.

No GPU, cloud account, paid API, live customer data or remote publication is required to begin. Keep generated data synthetic, credentials out of files and logs, and experiments in authorized local directories. Do not execute destructive commands, untrusted plugins, network requests or expensive workloads before understanding the scope. Use the stated resource limits, cleanup and recovery procedure from the relevant brief.

## 4. Complete original module project tree

This is the original branch as supplied by the parent discipline tree; ancestor prefixes are retained to preserve exact indentation and names. It describes the intended repository, not a claim that the files already exist or are implemented.

```text
│   │   ├── 00-Stage-1-Overview/
│   │   │   ├── SC01-Learning-Planning-Prerequisites-and-Progress/
│   │   │   │   ├── core-vs-specialist-topic-map.md
│   │   │   │   ├── learning-plan.md
│   │   │   │   ├── prerequisite-and-learning-sequence.md
│   │   │   │   ├── progress-tracker.md
│   │   │   │   └── stage-2-and-stage-3-boundary-map.md
│   │   │   ├── SC02-Engineering-Verification-Sources-and-Completion/
│   │   │   │   ├── ai-assisted-coding-verification-rules.md
│   │   │   │   ├── project-acceptance-and-evidence-standard.md
│   │   │   │   ├── source-and-version-register.md
│   │   │   │   └── stage-completion-gates.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-personal-expense-ledger-cli/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── ledger/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── ledger.py
│   │   │   │   │   │       ├── storage.py
│   │   │   │   │   │       └── validation.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_ledger.py
│   │   │   │   │       └── test_storage.py
│   │   │   │   ├── 01-personal-expense-ledger-cli.md
│   │   │   │   ├── 02-log-investigation-and-reliability-cli/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── loginspect/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── filters.py
│   │   │   │   │   │       ├── parser.py
│   │   │   │   │   │       └── report.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_parser.py
│   │   │   │   │       └── test_report.py
│   │   │   │   ├── 02-log-investigation-and-reliability-cli.md
│   │   │   │   ├── 03-data-quality-and-transformation-pipeline/
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── config.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── orders.csv
│   │   │   │   │   ├── data-contract.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── dqpipe/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── pipeline.py
│   │   │   │   │   │       └── rules.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_pipeline.py
│   │   │   │   │       └── test_rules.py
│   │   │   │   ├── 03-data-quality-and-transformation-pipeline.md
│   │   │   │   ├── 04-rule-based-risk-review-engine/
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── config/
│   │   │   │   │   │   └── rules.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── transactions.csv
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── riskreview/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── engine.py
│   │   │   │   │   │       ├── io.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       └── rules.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── golden/
│   │   │   │   │       │   └── decisions.jsonl
│   │   │   │   │       ├── test_engine.py
│   │   │   │   │       └── test_io_cli.py
│   │   │   │   ├── 04-rule-based-risk-review-engine.md
│   │   │   │   ├── 05-inventory-management-system/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── inventory/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       ├── repository.py
│   │   │   │   │   │       ├── service.py
│   │   │   │   │   │       └── validation.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_models.py
│   │   │   │   │       ├── test_repository.py
│   │   │   │   │       └── test_service.py
│   │   │   │   ├── 05-inventory-management-system.md
│   │   │   │   ├── 06-reusable-python-validation-library/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .github/
│   │   │   │   │   │   └── workflows/
│   │   │   │   │   │       └── ci.yml
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── validationkit/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── contracts.py
│   │   │   │   │   │       ├── decorators.py
│   │   │   │   │   │       ├── errors.py
│   │   │   │   │   │       └── validators.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_contracts.py
│   │   │   │   │       ├── test_errors.py
│   │   │   │   │       ├── test_packaging.py
│   │   │   │   │       └── test_validators.py
│   │   │   │   ├── 06-reusable-python-validation-library.md
│   │   │   │   ├── 07-concurrent-api-data-collector/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── collector/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── async_runner.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── client.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── process_runner.py
│   │   │   │   │   │       ├── retry.py
│   │   │   │   │   │       └── thread_runner.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── fixtures/
│   │   │   │   │       │   └── README.md
│   │   │   │   │       ├── test_client.py
│   │   │   │   │       ├── test_concurrency.py
│   │   │   │   │       ├── test_retry.py
│   │   │   │   │       └── test_timeout_and_cancellation.py
│   │   │   │   ├── 07-concurrent-api-data-collector.md
│   │   │   │   ├── 08-streaming-log-processing-toolkit/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── streamlogs/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── aggregate.py
│   │   │   │   │   │       ├── benchmark.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── parser.py
│   │   │   │   │   │       └── stream.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_aggregate.py
│   │   │   │   │       ├── test_memory_regression.py
│   │   │   │   │       ├── test_parser.py
│   │   │   │   │       └── test_stream.py
│   │   │   │   ├── 08-streaming-log-processing-toolkit.md
│   │   │   │   ├── 09-plugin-based-task-execution-engine/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── taskengine/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── contracts.py
│   │   │   │   │   │       ├── plugins.py
│   │   │   │   │   │       ├── registry.py
│   │   │   │   │   │       └── runner.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_contracts.py
│   │   │   │   │       ├── test_plugin_isolation.py
│   │   │   │   │       ├── test_registry.py
│   │   │   │   │       └── test_runner.py
│   │   │   │   ├── 09-plugin-based-task-execution-engine.md
│   │   │   │   ├── 10-production-python-application/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .github/
│   │   │   │   │   │   └── workflows/
│   │   │   │   │   │       └── ci.yml
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── benchmark-report.md
│   │   │   │   │   ├── config.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── release-checklist.md
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── security-review.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── prodapp/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── errors.py
│   │   │   │   │   │       ├── logging_setup.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       ├── service.py
│   │   │   │   │   │       └── storage.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_failure_recovery.py
│   │   │   │   │       ├── test_integration.py
│   │   │   │   │       ├── test_security.py
│   │   │   │   │       └── test_unit.py
│   │   │   │   ├── 10-production-python-application.md
│   │   │   │   └── README.md
│   │   │   └── README.md
```

| Original leaf grouping | Files |
|---|---:|
| SC01 planning and progress | 5 |
| SC02 verification and completion | 4 |
| Ten project implementation repositories (including repository documents) | 185 |
| Ten project companion specifications | 10 |
| Projects README | 1 |
| Module root README | 1 |
| **Module total** | **206** |

The C01 category contains 309 original leaves. Module 00 accounts for 206; Modules 01–05 account for the remaining 103. Directories and separate QA reports are not counted as curriculum leaves. Inventory positions are not grades or completion percentages.

## 5. Subcategory and governance-file navigation

Use SC01 to plan learning and SC02 to govern verification, source identity and acceptance. Both apply throughout the stage; neither is a substitute for the technical lessons.

### SC01 — Learning Planning, Prerequisites and Progress

| Original file | Intended purpose |
|---|---|
| [core-vs-specialist-topic-map.md](SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md) | Distinguish mandatory foundations, professional engineering and conditional specialist depth; record why a topic is needed, without downgrading required core topics. |
| [learning-plan.md](SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) | Sequence theory, guided work, independent practice, project milestones, revision and review; select the next eligible task. |
| [prerequisite-and-learning-sequence.md](SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) | Identify upstream knowledge, cross-category dependencies, readiness evidence and remediation before advancing. |
| [progress-tracker.md](SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) | Record actual lesson, practice, project, assessment and evidence status separately from document-generation progress. |
| [stage-2-and-stage-3-boundary-map.md](SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md) | Clarify current-stage scope, later topic ownership and the unresolved stage-label discrepancy; avoid invented stages. |

### SC02 — Engineering Verification, Sources and Completion

| Original file | Intended purpose |
|---|---|
| [ai-assisted-coding-verification-rules.md](SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) | Define permitted assistance, protected independent tasks, generated-code review, dependency/security verification and test integrity. |
| [project-acceptance-and-evidence-standard.md](SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) | Map requirements to independent expected outcomes, tests, environment, review and acceptance evidence. |
| [source-and-version-register.md](SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md) | Record authoritative sources, claim/version scope, toolchain, platform, verification date and known limitations. |
| [stage-completion-gates.md](SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) | Define stage-level entry, exit, evidence, mandatory blockers, review and remediation; do not infer completion from reading. |

### Shared standards and templates

These are the parent-stage standards. Obtain the actual approved versions before claiming conformity; their names alone do not establish their contents. They are not additional Module 00 leaves.

| Shared file | Intended use |
|---|---|
| [README.md](../../00-Shared_Standards_and_Templates/README.md) | Locate approved shared standards. |
| [lesson-template.md](../../00-Shared_Standards_and_Templates/lesson-template.md) | Structure explanations, examples and independent practice. |
| [coding-exercise-template.md](../../00-Shared_Standards_and_Templates/coding-exercise-template.md) | Specify exercises and observable requirements. |
| [test-plan-and-edge-case-template.md](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Record independent oracles and negative cases. |
| [code-review-checklist.md](../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Review correctness, readability and changes. |
| [security-and-data-handling-checklist.md](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Review authorization, data, secrets, dependencies and safety. |
| [project-readme-template.md](../../00-Shared_Standards_and_Templates/project-readme-template.md) | Document actual setup, usage, tests and limitations. |
| [architecture-decision-record-template.md](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Record consequential decisions, alternatives and trade-offs. |
| [completion-evidence-template.md](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Tie mastery and acceptance decisions to observed evidence. |

### Projects and module index

- [Projects/README.md](Projects/README.md) — centralized project admission map, ten brief links, repository inventory, implementation workflow, acceptance and evidence guidance. Use it to select an eligible project rather than repeating the full specification here.
- `README.md` (this file) — module entry point, original tree, learning sequence, per-file responsibilities, project preview and stage progression. It is distinct from the Projects index and each implementation repository README.

## 6. Recommended learning sequence and theoretical requirements

1. Orient yourself with this README. Run the entry diagnostic and record any gaps.
2. Review the SC01 core/specialist map, learning plan, prerequisite guide and boundary map. Start the progress tracker with actual status, not assumed completion.
3. Review SC02 AI-assisted coding rules, evidence standard, source/version register and stage completion gates. Read shared templates before applying them. Preview the ten project briefs and note unfamiliar concepts without attempting advanced implementations.
4. Study Module 01 first; use pseudocode and manual traces before requiring executable Python. Work through Modules 02–05 in dependency order. Complete module-specific practice and gates; revisit concepts at their owning lessons.
5. Move into C02–C07 by prerequisites, not category numbering alone: prioritize 06 exceptions, 07 files/CLI, 08 modules/packages and 09 testing after C01; then use 10–13 OOP/typing/iterators/data model, 14–15 standard library/text, and 16–23 design/security/production/concurrency/testing/profiling/packaging/review as project requirements justify. Cover 24–27 according to the actual core/specialist policy and relevant requirements. Do not bypass required core work.
6. Implement each admitted project and complete its individual gates. Revisit SC01/SC02 and update evidence after every meaningful learning checkpoint.
7. Attempt the integrated capstone only after applicable stage core prerequisites. Complete the actual stage gate before handoff to the next curriculum; reconcile the stage-label issue rather than assuming an extra stage.

### C01 technical modules after this overview

| Module | Entry requirement | Theoretical and practical outcome | Module project anchor |
|---|---|---|---|
| [01-Computational-Thinking-and-Program-Design](../01-Computational-Thinking-and-Program-Design/README.md) | Overview and arithmetic | Explain algorithms, input/process/output, decomposition, state, contracts, correctness and termination; trace on paper. | Trace and test a small business-rule algorithm. |
| [02-Python-Core-Language-and-Data-Types](../02-Python-Core-Language-and-Data-Types/README.md) | M01 | Represent values, numeric precision, strings, lists, tuples, dictionaries, sets, references and conversion; predict object behavior. | Interactive expense and temperature calculator. |
| [03-Control-Flow-and-Iteration](../03-Control-Flow-and-Iteration/README.md) | M02 | Predict branches, iteration, predicates and loop correctness; use pattern matching and assignment expressions at taught depth. | Transaction classifier and summary. |
| [04-Functions-Scope-and-Functional-Programming](../04-Functions-Scope-and-Functional-Programming/README.md) | M03 | Design function contracts, arguments, scope, closures, pure functions, composition and tests. | Reusable business-rule function library. |
| [05-Problem-Solving-Collections-and-Algorithmic-Habits](../05-Problem-Solving-Collections-and-Algorithmic-Habits/README.md) | M04 | Choose collections for search, grouping, deduplication, sorting, recursion and parsing; justify basic cost assumptions. | Group and deduplicate order records. |

The category roadmap offers a planning estimate of 88–139 hours for Modules 00–05, including local module exercises but excluding the ten stage-level builds. This is not a deadline, promise of competence or gate. Adjust according to observed gaps, independent practice and review.

For each theoretical lesson, explain what the mechanism is, why it matters, how it behaves, when it is appropriate and the important trade-offs. Predict before execution; connect the mechanism to a concrete input, trace and expected outcome. Do not memorize API names without understanding their contracts. If a concept belongs to a later owner module, record the dependency and revisit it rather than introducing unsupported advanced depth here.

## 7. Practical coding and independent learning requirements

### Initial overview activities (not advanced projects)

| Activity | Independent deliverable | Verification |
|---|---|---|
| Plan a learning cycle | Select one M01 lesson, identify prerequisites and schedule a guided and independent variation. | Explain why the chosen task is eligible. |
| Predict a result | For two fictional amounts of 125 and 250 minor units, write the expected total (375) before execution; identify the unit. | Compare actual result only if executed; distinguish unexecuted from failed. |
| Map a project dependency | Explain why inventory management requires M10 and why API concurrency requires M19. | Locate the corresponding brief; list one gap and a remediation plan. |
| Review evidence | Create one requirement/expected/observed/status record using the approved template. | Record an absent or failing result honestly rather than inventing a pass. |
| Defend AI-assisted work | Explain which activity was independent, what help was used, and how an incorrect result would be detected. | Complete one unseen variant without AI. |

For technical modules use the progression: theory → guided example → predict and trace → execute → independently modify or implement → test normal, boundary, invalid and failure cases where relevant → explain and review. Begin with simple local exercises and gradually add software-engineering constraints. Write expected results before executing an implementation. Keep failed attempts and corrections visible. Tests must detect errors; a test that passes incorrect behavior is not evidence of correctness. Do not use the implementation's output as the only test oracle. Use the module's actual practice and completion files rather than replacing them with this guide.

Use AI for permitted explanations, hints and reviewed changes only. Independently solve the designated assessment tasks, verify generated code and dependency names, inspect diffs, preserve meaningful assertions, and challenge failure paths. Reject unsupported success claims or changes that delete tests, weaken assertions or fabricate evidence. Never provide agents with secrets or unapproved access. Be able to explain and modify the code without AI.

## 8. Stage-level practical projects and admission

The project specifications define the actual proposed scope and contracts, while the same-name folders are designated implementation repositories. Each brief has six project-specific acceptance gates. Preview now, build later. Earlier projects teach reusable capabilities but are not mandatory runtime dependencies of later projects unless explicitly specified. Admission includes both lesson knowledge and independent demonstrations, not simply a checked-off file list.

| Project | Companion specification | Original repository files | Brief ordinal (category / module) |
|---|---|---:|---:|
| P01 — Personal Expense Ledger CLI | [01-personal-expense-ledger-cli.md](Projects/01-personal-expense-ledger-cli.md) | 16 | 026/309 · 026/206 |
| P02 — Log Investigation and Reliability CLI | [02-log-investigation-and-reliability-cli.md](Projects/02-log-investigation-and-reliability-cli.md) | 16 | 043/309 · 043/206 |
| P03 — Data Quality and Transformation Pipeline | [03-data-quality-and-transformation-pipeline.md](Projects/03-data-quality-and-transformation-pipeline.md) | 18 | 062/309 · 062/206 |
| P04 — Rule-Based Risk Review Engine | [04-rule-based-risk-review-engine.md](Projects/04-rule-based-risk-review-engine.md) | 17 | 080/309 · 080/206 |
| P05 — Inventory Management System | [05-inventory-management-system.md](Projects/05-inventory-management-system.md) | 18 | 099/309 · 099/206 |
| P06 — Reusable Python Validation Library | [06-reusable-python-validation-library.md](Projects/06-reusable-python-validation-library.md) | 17 | 117/309 · 117/206 |
| P07 — Concurrent API Data Collector | [07-concurrent-api-data-collector.md](Projects/07-concurrent-api-data-collector.md) | 20 | 138/309 · 138/206 |
| P08 — Streaming Log Processing Toolkit | [08-streaming-log-processing-toolkit.md](Projects/08-streaming-log-processing-toolkit.md) | 18 | 157/309 · 157/206 |
| P09 — Plugin-Based Task Execution Engine | [09-plugin-based-task-execution-engine.md](Projects/09-plugin-based-task-execution-engine.md) | 18 | 176/309 · 176/206 |
| P10 — Production Python Application | [10-production-python-application.md](Projects/10-production-python-application.md) | 27 | 204/309 · 204/206 |

### Admission and expected acceptance anchors

| Project | Required modules / special conditions | Expected minimum acceptance anchor |
|---|---|---|
| P01 | 01–09; revisit 17–18 for hardening | 125 + 250 = 375 paise; fresh process reloads both expenses; invalid input or failed write preserves existing data. |
| P02 | 01–09, 14, 17–18; regex basics from 05 | Two ERROR and one INFO yield ERROR count 2; malformed records follow documented policy; input unchanged. |
| P03 | 01–09, 14, 17–18 | Five rows: 3 accepted, 2 rejected; accepted total 28,197 paise; same input/config gives equivalent results. |
| P04 | 01–11, 16–18, 20; pure rules 04, grouping 05 | 12 rows: 8 evaluated, 4 rejected; 2 ROUTINE, 5 REVIEW, 1 URGENT_REVIEW; exact threshold and policy replay agree with oracle. |
| P05 | 01–11, 16–18, 20; OOP 10 essential | Stock 5 − 2 = 3; selling 4 is rejected with no change; restart preserves 3. |
| P06 | 01–13, 16–17, 20, 22–23; CI concepts from 18 | Valid inputs accepted; invalid inputs raise declared errors; decorator preserves call behavior; clean wheel import and actual CI evidence. |
| P07 | 01–09, 11–12, 14, 17–21; 19 mandatory | Six jobs: 3 successful, 3 failed, 11 attempts at default budget; permanent failures stop; results reconcile and owned resources close. |
| P08 | 01–09, 12, 14–15, 17–18, 20–21; generators and profiling required | 12 records: 9 accepted, 3 rejected; eager and streaming summaries agree; tracked counts plus overflow equal accepted count. |
| P09 | 01–13, 16–18, 20, 22–23; 26 optional | Eight tasks in continue mode: 4 succeeded, 1 failed, 3 rejected, 0 skipped; duplicate/unknown plugins rejected; extension without dispatch changes. |
| P10 | All applicable Stage 1 core; specialist topics only as justified; stage gate after C02–C07 | 11 requests: 5 applied, 2 replayed, 4 rejected; 3 items and 5 committed operations; clean install, recovery, benchmark and release evidence. |

These are condensed navigation anchors taken from the Projects index, not a replacement for the briefs or observations from completed runs. Follow the entire project contract and all applicable gates. In particular: P04 is a synthetic review-routing simulator, not a financial approval system; P07 uses offline mock or authorized loopback transport and separates HTTP from CPU comparisons; P08 must measure allocation honestly; P09 runs trusted code and is not a sandbox; P10 is a local production-style capstone, not a certified production service.

Read the Projects index for its standard seven-step workflow (define, predict, design, build, challenge, reproduce, defend and accept). Apply project-specific requirements for packaging, CI, cleanup, safety, benchmark methodology and recovery. Keep the core exercise bounded; do not introduce cloud services, large models or distributed infrastructure merely to increase complexity.

## 9. Individual implementation-file responsibilities

The following per-project navigation tables cover every original implementation repository leaf (185 in total). Paths are relative to the named implementation repository below `Projects/`. They are intended responsibilities drawn from the category roadmap, not inspected code or a completed repository. The companion brief owns precise interfaces, fixtures, constraints, dependencies and tests. Use that brief for details; do not infer extra requirements from a filename or treat a general role summary as an alternative contract. The nine governance files, ten companion briefs, Projects index and this README are described in Sections 5 and 8.

### P01 — `01-personal-expense-ledger-cli/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `data/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/ledger/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/ledger/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/ledger/ledger.py` | Implement ledger operations and exact monetary totals. |
| `src/ledger/storage.py` | Implement persistence and reload with defined schema and failure behavior. |
| `src/ledger/validation.py` | Validate inputs at boundaries and reject invalid values with actionable errors. |
| `tests/test_cli.py` | Invoke CLI with controlled arguments; check stdout/stderr and exit status on success and invalid input. |
| `tests/test_ledger.py` | Check exact totals, empty ledger and duplicate/invalid policy. |
| `tests/test_storage.py` | Use temporary files; test round trip, malformed data and failure preserving prior data. |

### P02 — `02-log-investigation-and-reliability-cli/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `data/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/loginspect/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/loginspect/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/loginspect/filters.py` | Implement composable predicates for log selection. |
| `src/loginspect/parser.py` | Convert record text to structured fields. |
| `src/loginspect/report.py` | Aggregate and format deterministic summaries. |
| `tests/test_cli.py` | Invoke CLI with controlled arguments; check stdout/stderr and exit status on success and invalid input. |
| `tests/test_parser.py` | Exercise valid, empty, malformed and unusual text; expected parse/rejection derived from contract. |
| `tests/test_report.py` | Compare counts and output ordering against hand-derived summary. |

### P03 — `03-data-quality-and-transformation-pipeline/`

| Original relative file | Intended responsibility |
|---|---|
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `config.toml` | Store nonsecret configuration defaults and document schema. |
| `data/orders.csv` | Provide synthetic order fixture with valid, malformed and conflicting duplicate examples. |
| `data-contract.md` | Define fields, types, units, null/missing policy, keys, duplicate and invalid-record handling. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `runbook.md` | Record startup, input/config checks, known failure signs, diagnosis, safe retry/recovery and cleanup. |
| `src/dqpipe/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/dqpipe/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/dqpipe/config.py` | Parse and validate configuration. |
| `src/dqpipe/pipeline.py` | Orchestrate reading, rule application, transformation and reconciliation. |
| `src/dqpipe/rules.py` | Implement explicit deterministic rules with well-defined inputs and reason codes where appropriate. |
| `tests/test_cli.py` | Invoke CLI with controlled arguments; check stdout/stderr and exit status on success and invalid input. |
| `tests/test_pipeline.py` | Reconcile accepted/rejected totals; test repeated input and partial failure policy. |
| `tests/test_rules.py` | Table-drive below/at/above thresholds and invalid inputs. |

### P04 — `04-rule-based-risk-review-engine/`

| Original relative file | Intended responsibility |
|---|---|
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `config/rules.toml` | Represent versioned synthetic rule thresholds and precedence. |
| `data/transactions.csv` | Provide synthetic transactions including threshold, malformed and unknown cases. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `runbook.md` | Record startup, input/config checks, known failure signs, diagnosis, safe retry/recovery and cleanup. |
| `src/riskreview/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/riskreview/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/riskreview/engine.py` | Evaluate configured rules in defined order and produce reproducible decisions with reasons. |
| `src/riskreview/io.py` | Handle input/output translation and malformed data separately from domain rules. |
| `src/riskreview/models.py` | Represent domain records and invariants. |
| `src/riskreview/rules.py` | Implement explicit deterministic rules with well-defined inputs and reason codes where appropriate. |
| `tests/golden/decisions.jsonl` | Store independently authored golden decision fixtures, one JSON object per line; compare reason codes and outcomes; changes require policy justification. |
| `tests/test_engine.py` | Compare against independently authored golden decisions; exercise precedence and unknown data. |
| `tests/test_io_cli.py` | Exercise end-to-end file IO and CLI error contract with disposable fixtures. |

### P05 — `05-inventory-management-system/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `data/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/inventory/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/inventory/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/inventory/models.py` | Represent domain records and invariants. |
| `src/inventory/repository.py` | Provide an interface to retrieve and persist domain records. |
| `src/inventory/service.py` | Coordinate domain operations across repositories and validation. |
| `src/inventory/validation.py` | Validate inputs at boundaries and reject invalid values with actionable errors. |
| `tests/test_cli.py` | Invoke CLI with controlled arguments; check stdout/stderr and exit status on success and invalid input. |
| `tests/test_models.py` | Check valid and invalid model state and invariants. |
| `tests/test_repository.py` | Verify create/read/update policy and failure using isolated storage. |
| `tests/test_service.py` | Verify business operations and invalid transitions; assert unchanged state after rejection. |

### P06 — `06-reusable-python-validation-library/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.github/workflows/ci.yml` | Configure a CI workflow for chosen Python version, dependency installation and test execution. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/validationkit/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/validationkit/contracts.py` | Define input/output and error contracts for validators or plugins. |
| `src/validationkit/decorators.py` | Wrap callables for reusable behavior without breaking their intended contract. |
| `src/validationkit/errors.py` | Define meaningful error types and mapping policy. |
| `src/validationkit/validators.py` | Implement small reusable validation operations with explicit return or exception semantics. |
| `tests/test_contracts.py` | Exercise accepted and rejected contract shapes, error behavior and incompatible plugin/validator. |
| `tests/test_errors.py` | Assert error type and safe message; check propagation rather than swallowing. |
| `tests/test_packaging.py` | Build/install locally in a clean environment and verify import outside source root; check declared supported version. |
| `tests/test_validators.py` | Parametrize valid and invalid inputs, boundary values and documented exception behavior. |

### P07 — `07-concurrent-api-data-collector/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/collector/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/collector/async_runner.py` | Coordinate bounded coroutine tasks and cancellation/cleanup. |
| `src/collector/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/collector/client.py` | Isolate API request/response handling, explicit timeout and error classification. |
| `src/collector/config.py` | Parse and validate configuration. |
| `src/collector/process_runner.py` | Use process execution for suitable CPU-bound work. |
| `src/collector/retry.py` | Implement bounded retry for explicitly retryable conditions with deadline and backoff. |
| `src/collector/thread_runner.py` | Use bounded thread pool for appropriate blocking IO. |
| `tests/fixtures/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration; do not include secrets or customer data. |
| `tests/test_client.py` | Use deterministic fake responses; check parsing and timeout/error classification. |
| `tests/test_concurrency.py` | Check bounded work, result accounting and safe cleanup using controlled synchronization, not arbitrary sleeps. |
| `tests/test_retry.py` | Check retry budget, nonretryable errors and eventual success using a controllable clock/fake. |
| `tests/test_timeout_and_cancellation.py` | Simulate slow tasks; verify timeout/cancel behavior and cleanup without abandoned async work. |

### P08 — `08-streaming-log-processing-toolkit/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `data/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/streamlogs/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/streamlogs/aggregate.py` | Maintain incremental summaries and explicit limits for high-cardinality keys. |
| `src/streamlogs/benchmark.py` | Generate repeatable workloads and measure baseline versus streaming on equivalent data. |
| `src/streamlogs/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/streamlogs/parser.py` | Convert record text to structured fields. |
| `src/streamlogs/stream.py` | Yield records incrementally and close resources on completion/failure. |
| `tests/test_aggregate.py` | Compare incremental output against hand-derived aggregate, including empty and duplicate records. |
| `tests/test_memory_regression.py` | Compare equivalent workloads at multiple sizes; report allocation metric, baseline and justified tolerance rather than universal memory guarantee. |
| `tests/test_parser.py` | Exercise valid, empty, malformed and unusual text; expected parse/rejection derived from contract. |
| `tests/test_stream.py` | Check lazy iteration, malformed inputs and resource cleanup. |

### P09 — `09-plugin-based-task-execution-engine/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `src/taskengine/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/taskengine/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/taskengine/config.py` | Parse and validate configuration. |
| `src/taskengine/contracts.py` | Define input/output and error contracts for validators or plugins. |
| `src/taskengine/plugins.py` | Provide reviewed built-in plugin implementations; optional metadata-only discovery is not execution authorization. |
| `src/taskengine/registry.py` | Map allowlisted identifiers to callables/contracts with explicit duplicate/unknown handling. |
| `src/taskengine/runner.py` | Invoke validated tasks and record success/failure. |
| `tests/test_contracts.py` | Exercise accepted and rejected contract shapes, error behavior and incompatible plugin/validator. |
| `tests/test_plugin_isolation.py` | Check task failure containment and denied unknown plugins; distinguish exception containment from true security isolation. |
| `tests/test_registry.py` | Check duplicate IDs, unknown lookup and allowlist policy. |
| `tests/test_runner.py` | Exercise success, failure and result accounting; verify no false success. |

### P10 — `10-production-python-application/`

| Original relative file | Intended responsibility |
|---|---|
| `.env.example` | Document variable names and harmless placeholders, not credentials. |
| `.github/workflows/ci.yml` | Configure a CI workflow for chosen Python version, dependency installation and test execution. |
| `.gitignore` | Exclude local environments, caches and sensitive generated files. |
| `README.md` | Describe problem, scope, prerequisites, reproducible setup, sample input/output, run/test commands and limitations. |
| `acceptance-criteria.md` | Write requirement IDs, normal and failure cases, expected results and pass criteria before implementation. |
| `architecture-and-decisions.md` | Describe components, data flow and important trade-offs, including alternatives and consequences. |
| `benchmark-report.md` | Record workload, environment, versions, input size, repeated measurements, variability and baseline. |
| `config.toml` | Store nonsecret configuration defaults and document schema. |
| `data/README.md` | Document synthetic fixture schema, generation method, expected cases, rights and safe regeneration. |
| `learning-notes.md` | Record conceptual discoveries, mistakes, fixes, independent work and next learning gaps. |
| `pyproject.toml` | Define package/build metadata and relevant tool configuration according to selected backend. |
| `release-checklist.md` | Check clean installation, documented commands, tests, security and recovery evidence. |
| `runbook.md` | Record startup, input/config checks, known failure signs, diagnosis, safe retry/recovery and cleanup. |
| `security-review.md` | Record trust boundaries, data classification, validation, secret handling, dependency risks, negative tests and residual risks. |
| `src/prodapp/__init__.py` | Mark the regular package and keep initialization minimal. |
| `src/prodapp/cli.py` | Translate command-line arguments to domain operations, format output and map errors to documented exit status. |
| `src/prodapp/config.py` | Parse and validate configuration. |
| `src/prodapp/errors.py` | Define meaningful error types and mapping policy. |
| `src/prodapp/logging_setup.py` | Configure levels and safe structured context. |
| `src/prodapp/models.py` | Represent domain records and invariants. |
| `src/prodapp/service.py` | Coordinate domain operations across repositories and validation. |
| `src/prodapp/storage.py` | Own SQLite persistence, schema validation, transaction boundaries, replay records and backup/recovery mechanisms under the brief. |
| `tests/test_cli.py` | Invoke CLI with controlled arguments; check stdout/stderr and exit status on success and invalid input. |
| `tests/test_failure_recovery.py` | Inject safe storage/operation failure; verify recovery and preserved/reconciled state. |
| `tests/test_integration.py` | Run components together using isolated data; compare end-to-end expected state and outputs. |
| `tests/test_security.py` | Test invalid inputs, safe path policy where relevant, no secret leakage in logs, and fail-closed behavior. |
| `tests/test_unit.py` | Exercise pure business rules, contracts and edge cases in isolation. |

## 10. Assessment, evidence and completion requirements

### Module 00 readiness review

The initial overview review is a planning readiness check, not a claim of completing Stage 1. The roadmap does not provide a formally approved numeric score for this README; the following observable checks summarize its intended outcome, without adding a competing rubric. Apply the approved stage and project acceptance documents when available.

| Review dimension | Observable evidence |
|---|---|
| Navigation | Locate both governance subcategories, the Projects index, a companion brief and the correct technical module. |
| Prerequisite reasoning | Explain why project preview is allowed now but independent advanced implementation is deferred; identify one gap and its owner. |
| Learning plan | Record next eligible lesson, planned guided/independent work, review checkpoint and evidence location. |
| Evidence literacy | Distinguish expected output, actual output, a test result, implementation status and a review decision. |
| Safe and independent work | Explain synthetic-data, authorized execution and AI rules; complete one independent variation. |
| Boundaries | Explain Stage 1's role and the unresolved DSA stage-label discrepancy without inventing scope. |

If evidence is missing, record the unresolved check and remediate it. A missing document is a governance dependency, not a learner failure. Do not treat this table as proof that actual governance rules or prerequisite evidence have been verified.

### Stage-level assessment

Consult the stage-completion-gates document, the approved progress tracker, every applicable core module gate and each required project gate. Required evidence includes conceptual explanation, independent implementation and debugging, test integrity, documented decisions, safe resource handling, reproducible commands, review and measured performance where required. Check critical requirements individually; aggregate scores or time spent cannot compensate for unresolved mandatory failures, missing evidence or fabricated results. The ten briefs together describe 60 project-specific gates, but counting them does not establish that any gate passed. Complete the stage's required module-level projects and assessments too. Verify the exact approved threshold and specialist choices from governing documents rather than assuming a new policy.

### Separate status dimensions

| Status dimension | What it means | What it does not mean |
|---|---|---|
| Document generation | A requested file has been drafted and delivered. | Approved, frozen, implemented or mastered. |
| Document approval/freeze | Applicable mandatory reviews are complete and the authorized decision is recorded. | Actual project execution succeeded. |
| Prerequisite readiness | Demonstrated knowledge and independent skills meet admission. | Entire project implemented. |
| Implementation | Actual repository changes and executable behavior exist. | Correct, tested or accepted. |
| Verification | Specific observed evidence tied to source and environment meets stated criteria. | All other untested criteria pass. |
| Mastery and acceptance | Independent defense plus all applicable gates and authorized review. | Automatic from file count, reading or AI-generated output. |

Use the existing progress tracker, evidence standard and repository learning notes; do not create a parallel tracking system. For each assessment record source snapshot/commit, requirement/test ID, input/configuration, independent expectation, exact command, environment/version, observed result, limitations, AI assistance, independent evidence, reviewer decision and next action. For benchmarks also record equivalent workload, units, raw repetitions, baseline, threshold and measurement limits. Do not present a specification example, isolated mechanism probe, hypothetical workload or missing CI run as completed application evidence.

## 11. Handoff and ongoing use

After the overview readiness checks, select Module 01 from Section 6, subject to actual prerequisites and approval. Do not begin any later module merely because the README was generated. Revisit Module 00 whenever a project is admitted, requirements change, a version is upgraded, a test fails or a completion decision is requested.

Module 01 develops the problem contracts and paper traces that Module 02 translates into Python; Modules 03–05 deepen control, functions and collections. Later Stage 1 categories extend these skills into reliable file/data processing, OOP, interfaces, packages, testing, security, concurrency and profiling. The final stage-level capstone consolidates applicable core work. The actual stage-completion and boundary documents govern progression to the DSA stage and subsequent engineering disciplines. Retain the original names and scope.

For navigation, return to the [parent Stage 1 README](../../README.md) or [Projects index](Projects/README.md). Use the approved learning plan to identify the next task, and record actual evidence before updating the progress tracker. A completed navigation document does not establish completion of the stage or its repository implementations.
