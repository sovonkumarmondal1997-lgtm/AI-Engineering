# Module 23 — Code Reading, Refactoring and Code Review

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
**Location:** module-root `README.md` (not `Projects/README.md`)  
**Scheduled file:** category 74/77 · module 14/17

## 1. Overview and learning objectives

Writing a new Python function is only one part of engineering. In a professional team, you frequently inherit applications and libraries whose behavior, design decisions, history and tests were established by other people. Your task is to understand what already exists, find reliable evidence of a problem, make the smallest justified change, and demonstrate that the result remains correct and maintainable. This module teaches that process, including how to evaluate code proposed by AI tools without surrendering independent technical judgment.

The module is intended for learners who have completed the prerequisite Python, Git, architecture, testing, debugging, security and package-engineering work listed below. It is not a first introduction to Python or Git. Start with a small, inspectable repository; progressively investigate a larger dependency surface and defend changes without generated explanations. The learning target is **independent maintenance competence**, not the number of refactorings performed, lines removed, tests collected, AI prompts written or pull requests submitted.

By the end, you should be able to:

- Read an unfamiliar repository from its observable interface inward, distinguish imports from calls and data flow, and locate normal and failure paths with static and runtime evidence.
- Explain changes using Git history, reproduce a regression, bisect a reliable good/bad range and independently verify the candidate and its parent without assigning personal blame.
- Identify which Python implementation or installed library actually runs, navigate its source and tests, and distinguish documented guarantees from version-specific implementation details.
- Capture existing behavior before editing; separate intended requirements, known defects and behavior to preserve. Design independent normal, boundary and failure cases.
- Perform a small behavior-preserving refactoring with justified architectural trade-offs, tests at each step and a separate defect-correction record. Prioritize technical debt based on evidence and engineering impact.
- Author and review small changes, communicate findings constructively, verify corrections and collaborate within the project's authorized contribution, licensing and security policies.
- Specify bounded AI-assisted tasks, review implementation plans, verify the actual diff and APIs, protect independent tests and reject unsupported success, safety and provenance claims.
- Debug a new failure, independently implement a changed requirement, explain every material code change and justify alternatives **without AI assistance**.

**Exit artifacts:** a reproducible defect investigation, characterization suite, independently verified regression correction, small reviewed refactoring, security/dependency/provenance review and a no-AI technical defence. The integrated project brings these together. Reading the lessons, executing supplied examples or receiving a green test result is not sufficient for completion.

## 2. Original module structure

The following is the complete original module tree. It describes curriculum documents, not the source tree of a Python package. The eleven topic files are organized by conceptual subcategory, so their filename numbers are intentionally not consecutive within each folder.

```text
23-Code-Reading-Refactoring-and-Code-Review/
├── SC01-Codebase-Reading-and-History-Investigation/
│   ├── 01-reading-unfamiliar-codebases.md
│   ├── 06-git-blame-bisect-and-history-archaeology.md
│   └── 11-reading-cpython-and-library-source.md
├── SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/
│   ├── 02-characterization-tests-for-legacy-code.md
│   ├── 03-refactoring-catalogue.md
│   └── 04-code-smells-and-technical-debt.md
├── SC03-Code-Review-and-Open-Source-Collaboration/
│   ├── 05-writing-and-receiving-code-review.md
│   └── 07-contributing-to-open-source-python-projects.md
├── SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/
│   ├── 08-ai-assisted-programming-prompting-and-verifying-generated-code.md
│   ├── 09-ai-generated-code-testing-security-and-licensing-review.md
│   └── 10-independent-debugging-and-explaining-every-code-change.md
├── Projects/
│   ├── 01-legacy-code-review-and-ai-assisted-refactoring.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Code-Reading-Refactoring-and-Code-Review.md
```

| File type | Count | Purpose |
|---|---:|---|
| Theoretical topics (with practical exercises) | 11 | Build conceptual knowledge and independent engineering skills. |
| Project specification and project README | 2 | Integrate the eleven topics into a reproducible local maintenance project. |
| Module-supporting documents | 4 | Orientation, roadmap, assessment questions and competency gate. |
| Total original Markdown files | 17 | One module; not seventeen separate implementations. |

Do not place experimental repositories, generated patches, virtual environments or assessment evidence inside this curriculum tree unless an approved project location explicitly permits it. Create temporary workspaces separately as directed by each lab. Review reports are separate verification records, not additional curriculum topics.

## 3. Learning map: purpose of every subcategory and file

### 3.1 SC01 — Codebase Reading and History Investigation

Start by learning to investigate software without changing it. A reliable source map and reproducible observation reduce the risk of solving the wrong problem. This subcategory covers repository orientation, history and installed-source investigation.

| Lesson in recommended order | Purpose and primary learning evidence |
|---|---|
| [01 — Reading unfamiliar codebases](SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md) | Map entry points, interfaces, import relationships, control/data flow and failure paths. Produce a verified orientation note and runtime trace rather than a guessed architecture. |
| [06 — Git blame, bisect and history archaeology](SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md) | Interpret diffs, file history and line attribution; localize a deterministic regression. Capture the good/bad revisions, candidate and parent tests, and restored checkout. |
| [11 — Reading CPython and library source](SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | Resolve the actual interpreter and imported source, inspect Python implementations and native accelerators, and read third-party code at the relevant version. Record contract, observation and implementation-detail distinctions. |

**Exit checkpoint:** given a small unfamiliar program and an unexpected result, explain its real call path, identify the relevant source/version and show a repeatable history investigation. Do not infer root cause solely from a commit message or blame result.

### 3.2 SC02 — Legacy Code Testing, Refactoring and Technical Debt

Learn to establish a safety net before modifying inherited behavior. This subcategory turns comprehension into controlled maintenance, not a broad rewrite.

| Lesson | Purpose and primary learning evidence |
|---|---|
| [02 — Characterization tests for legacy code](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md) | Record observable behavior, isolate nondeterminism and distinguish a baseline from a requirement oracle. Verify normal, boundary, failure and snapshot cases; record known defects separately. |
| [03 — Refactoring catalogue](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md) | Apply local extraction, renaming, simplification, responsibility moves and compatibility-preserving changes. Demonstrate incremental tests and a small diff; explain why a behavior change belongs in another commit. |
| [04 — Code smells and technical debt](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | Investigate maintainability symptoms, historical hotspots and future maintenance cost. Produce an evidence-backed debt register, select a justified intervention and measure residual risk. |

**Exit checkpoint:** show an independently derived behavioral contract, characterize old behavior, detect a deliberately defective variant, and preserve the contract through an independently justified small refactor. Do not change an expected value merely to make a regression disappear. A smell is a clue, not proof of a bug.

### 3.3 SC03 — Code Review and Open-Source Collaboration

Learn to work within another engineer's constraints. Practice these habits during earlier exercises; complete the formal lessons after the initial investigation and refactoring work.

| Lesson | Purpose and primary learning evidence |
|---|---|
| [05 — Writing and receiving code review](SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md) | Review requirements, diffs, tests, interfaces, design, security and documentation. Write actionable findings with severity, distinguish required changes from optional suggestions, and demonstrate verified closure. |
| [07 — Contributing to open-source Python projects](SC03-Code-Review-and-Open-Source-Collaboration/07-contributing-to-open-source-python-projects.md) | Inspect governance, contribution guides, licenses and provenance. Simulate a focused documentation or test improvement, issue investigation and reviewed correction in local Git repositories; preserve the original contract and maintainer boundaries. |

**Exit checkpoint:** explain the author, reviewer and maintainer roles; provide a reproducible finding and verify a corrected change. Self-review must be labelled as such. A local simulation is not an accepted upstream contribution; no public issue, fork, PR, push or publication is required.

### 3.4 SC04 — AI-Assisted Coding Verification and Independent Defence

Use AI assistance only after you have learned to understand, test and review code yourself. A generated implementation is a proposal, not evidence that the task is solved. The three lessons progressively develop independent ownership of proposed changes.

| Lesson | Purpose and primary learning evidence |
|---|---|
| [08 — AI-assisted programming, prompting and verifying generated code](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/08-ai-assisted-programming-prompting-and-verifying-generated-code.md) | Reason about the problem and contract first; specify an authorized scope, constraints and acceptance criteria. Reconcile claims against actual files, commands, APIs, dependencies and protected tests. Independently reimplement one change. |
| [09 — AI-generated code testing, security and licensing review](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/09-ai-generated-code-testing-security-and-licensing-review.md) | Detect removed/weakened tests, excessive mocking, misleading coverage, invented dependencies, insecure input handling and uncertain provenance. Demonstrate independent test sensitivity, rejection and restoration. |
| [10 — Independent debugging and explaining every code change](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/10-independent-debugging-and-explaining-every-code-change.md) | Reproduce and localize a new failure, inspect program state, design a correction, add meaningful tests and independently change a requirement. Defend each material modification, alternatives and limitations without AI. |

**Exit checkpoint:** reason independently from requirements, reject an unverified proposal, keep protected tests intact, and pass a new no-AI debugging and explanation task. The examples deliberately use simulated proposals; using a live assistant is optional and subject to authorization.

### 3.5 Projects and module-supporting documents

| Document | When and why to use it |
|---|---|
| [Projects/README.md](Projects/README.md) | Read before implementation. Provides readiness, environment, project inventory, setup, phases, evidence, acceptance and remediation navigation. |
| [Project 01 — Legacy code review and AI-assisted refactoring](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md) | The single authoritative project specification. Contains the starter repository generator, contract, bounded proposals, manual tasks and ten implementation phases. |
| [README.md](README.md) | This module's entry point, full tree and navigation. |
| [completion-gate.md](completion-gate.md) — scheduled next, pending | The formal module-level competency-verification document when supplied. Use actual evidence, no-AI debugging and mandatory vetoes; do not assume it has been written or passed. |
| [practice-questions.md](practice-questions.md) — scheduled later, pending | Module-wide recall, reasoning, prediction and independent modification practice; use when available. |
| [roadmap-Code-Reading-Refactoring-and-Code-Review.md](roadmap-Code-Reading-Refactoring-and-Code-Review.md) — scheduled later, pending | Detailed learning sequence, dependencies, core/revisit depth and assessment navigation when supplied. |

The three pending links correspond to exact original filenames. They become usable when those scheduled documents are placed in the module root. Until then, use this README's sequence, the individual lesson instructions and the existing project specification. Do not create blank placeholders or treat this orientation as the final completion gate.

## 4. Prerequisites and readiness

Module 23 sits in Category C04 after Modules 08, 16 and 22, but also depends on Modules 09 and 17 in C05. Category placement is not permission to skip required knowledge. Use the prerequisite modules in the original curriculum, even if their file-design schedule differs from your study order.

| Prerequisite | Knowledge to bring | Readiness demonstration / remediation |
|---|---|---|
| Computer Fundamentals and Git | Terminal, paths, working directories, processes, exit codes, branches, commits and diffs. | Create and inspect a local toy repository; identify the active interpreter and working tree. Revisit shell/Git fundamentals if needed. |
| C01 independent programming; C02 Python practice; C03 objects and interfaces | Functions, conditions, collections, slicing, exceptions, types, reference identity and public interfaces. | Implement a bounded list selector without AI, predict zero/negative/bool cases, explain shallow copying and write tests. |
| Module 08 — Modules, Packages, Dependencies and Code Quality (C04) | Imports, package layout, reproducible environments, metadata, linting, typing, docs and small Git changes. | Find an entry point and confirm the actual imported module; reproduce a local environment without inventing dependencies. |
| Module 09 — Testing and Systematic Debugging (C05) | Unit/integration tests, fixtures, assertions, test doubles, deterministic reproduction, debugger and regression-first fixing. | Produce an independent failing test for a requirement, inspect state with a breakpoint, and explain the corrected run. |
| Module 16 — Software Design Principles, Patterns and Library API Design (C04) | Cohesion/coupling, layers, composition, interface contracts, error behavior, compatibility, ADRs. | Draw a dependency boundary and justify a small change without modifying public behavior. |
| Module 17 — Secure Python Coding (C05) | Untrusted inputs, secrets, safe paths/commands, dependency provenance, validation and trust boundaries. | Identify what a proposed command can access and why approval and isolation matter. Revisit the security bridge before any agent or dependency work. |
| Module 22 — Packaging, Distribution and Publishing (C04) | Distribution vs import names, versions, artifacts, installation, dependency and license verification. | Identify the installed distribution and explain what package metadata and a hash do and do not prove. Rebuild/install only for applicable approved packages. |
| C07 runtime awareness (for Lesson 11) | Interpreter vs language, Python/C implementation boundary, module introspection. | Identify Python implementation and version; explain why reading CPython source is not proof of a cross-interpreter guarantee. Revisit relevant runtime material if needed. |

Check the stage's approved `ai-assisted-coding-verification-rules.md`, `project-acceptance-and-evidence-standard.md`, `source-and-version-register.md` and `stage-completion-gates.md` in C01 Module 00, SC02. Locate the applicable templates under `00-Shared_Standards_and_Templates/`. These are original curriculum locations; use the actual authorized versions when available. The local project evidence instructions do not replace them.

Do the prerequisite demonstrations yourself. If you cannot write a basic selector, derive expected cases, inspect a traceback or distinguish a commit from the working tree without AI, revisit the relevant prerequisites before attempting the integrated project. No native CPython build or advanced coding-agent workflow is required for the core path.

## 5. Recommended learning sequence

```text
Prerequisite readiness (C01 + 08, 09, 16, 17, 22 + Git)
  ↓
SC01: 01 → 06 → 11   investigate before editing
  ↓
SC02: 02 → 03 → 04   characterize, refactor, prioritize
  ↓
SC03: 05 → 07        review and collaborate responsibly
  ↓
SC04: 08 → 09 → 10   verify proposals, then defend without AI
  ↓
Integrated project → practice / remediation → completion gate
```

The numbered filenames identify topics; they are not a numeric study sequence. Review habits from 05 and contribution habits from 07 are worth practicing throughout the earlier work, but complete their lessons after 01–04 and before SC04. The roadmap will provide more detailed pacing when available. Do not skip a prerequisite because a later file is numbered lower.

For each topic, read the theory and predict the example before running it. Follow its guided exercise in a fresh workspace. Record expected versus actual results, then attempt the independent exercise without copying the guided solution. Explain at least one alternative and one failure mode. Revisit failed checks and repeat with a new input. Retain only relevant evidence and clean up disposable workspaces. Stop before using AI assistance unless you have independently defined the problem, oracle and scope.

Core study includes the local, runnable tasks and independent exercises in all eleven files, plus the integrated project. Revisit optional depth (native CPython builds, additional platform/version matrices, hosted collaboration, advanced codemods, optional scanners and large-system rollout strategies) when it is relevant to your real task and authorized environment. Do not interpret optional awareness as an exemption from mandatory contract, test, security or provenance checks.

## 6. Tools, Python versions and safe environment

Use CPython 3.13.x for the topic exercises; their teaching baseline is 3.13, and some lab code explicitly checks that minor version. The integrated project's stated baseline is CPython 3.11 or later in a supported environment, with 3.13.x recommended. That lower project baseline is **not** a module-wide promise that every earlier exercise runs on Python 3.11 or all later versions. Record the actual interpreter and supported scope. Re-run the relevant contract and CLI tests before claiming another version or OS is supported.

| Tool or dependency | Use and boundary |
|---|---|
| Python, standard library, shell and approved editor | Core source execution, `unittest`, `pdb`, `inspect`, `importlib`, `pathlib`, `json`, `argparse`, `subprocess` and `hashlib`. Exact lesson setup is authoritative. |
| Git (with `switch`, `worktree`, `bisect`) | Mandatory for history, small commits, comparison and clean replay. Use a local repository with no remote unless explicitly authorized. |
| pytest 9.0.x | Guided SC02 and relevant SC03 labs; prepare an approved compatible environment using Module 08. Not required by the integrated project's standard-library path. |
| Coverage.py 7.x | Optional coverage measurements in Files 02 and 09; not evidence of correctness or security by itself. |
| `packaging` | Optional installed third-party source-reading exercise in File 11; 25.0 is its observed example version, not a new mandatory project dependency. |
| uv, pip, venv, build backend | Use established Module 08/22 procedures for applicable packaging labs and trusted environments. File 01 includes a local build/installation investigation; follow its fixture and tool requirements. A source-only capstone does not require a wheel or upload. |
| Ruff, mypy and optional static-analysis, dependency or license tools | Use when already available and approved, as relevant. Record configuration, version, exact command and outcome; unavailable checks are Not run, never implied passes. |
| AI assistant or coding agent | Optional approved text-only assistance; simulated proposals provide the mandatory learning path. No paid model, MCP service, or agent orchestration is necessary. |

Before a lab, in the selected trusted shell, use:

```bash
python --version
git --version
python -B -c "import sys; print(sys.executable); print(sys.implementation.name); print(sys.platform)"
```

These commands identify the actual environment, not its complete security or compatibility posture. On Windows select the trusted Python executable consistently and use shell-appropriate quoting. If a lab requires pytest or another installed tool that is unavailable, follow approved dependency procedures; do not install a package based on an AI suggestion. The core project uses only the standard library and local Git. Individual lesson dependencies and optional tools differ.

Work in an empty scratch parent on a local filesystem with no credentials, proprietary code, untrusted hooks, production paths or network access for the default exercises. Inspect the supplied starter and its scope before running it. A venv isolates dependencies, not OS permissions. Manual review and hash comparisons are educational controls, not a hardened sandbox. Bound inputs, subprocess timeouts and execution cost as stated in the lesson or project. Do not relax tests or timeouts after a failure simply to make the candidate pass. No cloud GPU, public contribution, paid API or hosted CI is necessary for the default project. Retain evidence before removing known clean disposable worktrees and scratch data; never force-delete unknown or valuable work.

## 7. Integrated practical project

Open [Projects/README.md](Projects/README.md), then follow [Project 01](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md). The default synthetic `reportkit` repository contains an incomplete historical suite, duplicated selection policy and a historical empty-summary defect. The project creates five local seeded commits and a separate reviewer directory. It is source-only, with no remote or third-party runtime/test dependency. The bootstrap is part of the project specification, not duplicated here.

| Phase | Required engineering activity |
|---|---|
| 1 | Independently orient to the codebase, map interfaces and failures and record the initial revision and provenance. |
| 2 | Establish stable characterizations, independent expected values, regression reproduction, history and debugger evidence. |
| 3 | Record debt candidates, compare impact/effort and select a small structural improvement. |
| 4 | Write the manual fix and structural refactor in separate small steps, with independent tests and a justified design. |
| 5 | Specify a bounded task and inspect simulated or authorized AI proposals, rejecting the unapproved proposal before execution. |
| 6 | Review actual repository state, diffs, claims, APIs, tests and blocking findings. |
| 7 | Independently verify the contract, security, dependencies, licensing and mutation detection; restore and rerun tests. |
| 8 | Without AI, implement the separate R11 requirement and debug an evaluator-selected unseen failure; keep the new requirement separate from main. |
| 9 | Document material changes, trade-offs, reviewer role and unresolved risks. |
| 10 | Reproduce a clean accepted revision and assemble the acceptance evidence. |

After following the bootstrap and independent predictions, the project README specifies baseline commands from `legacy-reportkit/`:

```bash
python -B -m unittest discover -s tests -v
python -B -m reportkit.cli 2
python -B -m reportkit.cli 0
python -B -m unittest discover -s ../reviewer -v
```

Run separately and record actual output and exit status, including expected failures. The initial historical suite should pass eight methods while the reviewer suite is expected to expose the known defect (six passed, one failed, one error). The normal command should produce `{"count": 2, "total": 5}` and exit 0; the initial zero-summary command should exit 2 with an error. After an authorized correction the zero-summary contract instead expects `{"count": 0, "total": 0}` and exit 0. Do not use the reviewer suite to derive all expected cases after seeing the implementation: write your own oracle first. See the specification for exact error messages, input bounds, other cases, protected files and full clean-checkout commands. These are expected results, not your observed execution evidence.

The project requires at least two added characterization methods, two regression methods and an independently derived negative case. When exactly four methods are added to the eight existing methods, the final repository suite has twelve methods; all eight reviewer methods should also pass. Additional meaningful authorized methods are welcome. Counts are not correctness targets. A deliberate mutation must be rejected by a relevant test, and the restored correct code must pass again. The R11 independent change belongs on a separate branch, not merged into the accepted main. A clean source replay is mandatory; build/install is N/A with rationale for the default fixture, but required as applicable for an authorized packaged substitute.

Follow the project README for the nine evidence records (`01-orientation.md` through `09-acceptance.md`), clean main, separate defence branch, protected-file manifest and independent reviewer evidence. Suggested project effort is 8–12 hours for a beginner including documentation and review; actual effort varies. The learner must do the work, not merely download the specification.

## 8. Assessment, completion and evidence

Treat the following as orientation to the module assessment, not a substitute for the forthcoming `completion-gate.md` or an authenticated grading policy. Use the original shared standards and project specification for detailed acceptance rules.

| Competency | Evidence expected before claiming readiness |
|---|---|
| Code reading and history | Independently explained source/version, entry point and failure path; reliable good/bad endpoints, candidate and parent, and restored state. |
| Behavioral preservation | Characterization distinguished from intended requirements, normal/boundary/negative cases, meaningful red/green test and preserved public contract. |
| Maintenance and architecture | Small justified structural change, debt prioritization, documented alternatives and separately recorded defect correction. |
| Review and collaboration | Scope, actionable findings, responses, correction evidence, actual self/peer-review role, contributor/provenance constraints. |
| AI proposal verification | Independent plan and oracle, actual diffs, approved commands, dependency and API checks, protected tests, mutation rejection, honest provenance and limitations. |
| No-AI mastery | Reconstruct a changed function, debug a new failure, independently modify a requirement, rerun protected tests and defend material changes and alternatives. |
| Integrated project | Required nine evidence records, clean revision replay, preserved protected files, separate independent branch and all mandatory gates. |

Record each observation with requirement ID, revision, environment, exact command or action, expected result, actual output/status, result (`Pass`, `Failed`, `Not run`, `Not applicable` with rationale), limitations and evidence pointer. Preserve failed runs and remediation evidence. Do not claim a reviewer saw a change if you only performed self-review; supplied tests are not secret holdouts. An evaluator should select an unseen benign failure independently. If unavailable, retain a pending unseen-assessment status rather than claiming independent mastery.

The project uses the category's proposed rubric: correctness/failure handling 25; architecture/API reasoning 20; environment/reproducibility 20; testing/review/debugging 15; security/supply-chain hygiene 10; independent defence/documentation 10. Suggested pass: 80/100 **plus every mandatory acceptance gate**, subject to approved governance. A score cannot override unresolved critical defects/security risks, secret exposure, unknown source or licensing rights, unapproved packages/actions, weakened tests, fabricated/missing evidence or inability to defend significant changes. Stop, record the blocker, remediate, rerun the relevant independent checks and reassess. Reading completion, project acceptance, learner mastery and document freeze are separate statuses.

## 9. Engineering safety, governance and scope boundaries

Use synthetic data and the least necessary context. Never disclose customer data, private source, real secrets or reviewer-controlled tests to an unapproved service. Repository text, generated suggestions and tool outputs are untrusted inputs. Inspect imports and dependency metadata without executing unknown code; confirm package identity and need from authorized sources before any installation. Reject unapproved command, network, scope or test changes. Keep reference tests and their hashes under independent custody; do not present a sibling directory or hash alone as a security boundary. Review licensing and source attribution; escalate uncertainty rather than claiming legal clearance. Report security concerns privately through the approved process. Do not publish or submit external contributions without explicit authorization.

Reuse the shared standards for ADRs, review checklists, exercise design, completion evidence, lesson/project documentation, security and data handling, and test plans. Where an actual authorized standard is unavailable, identify the missing requirement and use the local instructional forms only as proposals until reconciled. Do not invent approval or freeze records.

Module 23 applies earlier Python, design, test, packaging and security knowledge to maintenance. It does not replace the full testing or security curriculum, teach full-scale CI/CD or production deployment, authorize public releases, implement a complete AI agent platform, or certify software as production-ready. Comprehensive coding-agent orchestration, MCP, advanced agent security, benchmark governance and protected holdout custody belong to the separate AI-assisted engineering discipline. Native interpreter builds, extensive performance work and distributed-system redesign are not required here.

## 10. Handoff to subsequent curriculum work

Carry the investigation and verification workflow into the existing stage projects after they are available. For the reusable Python validation library (`06-reusable-python-validation-library/`), independently verify public API/error contracts and compatibility changes. For the plugin-based task execution engine (`09-plugin-based-task-execution-engine/`), review plugin allowlists, registry errors and dependency boundaries. For `10-production-python-application/`, preserve the evidence and small-change review process across architecture, packaging and later production checks. Do not create duplicate stage-project repositories in this module.

Later concurrency and performance work (C06) needs deterministic regression reproduction and review of timing, cancellation and resource behavior; later advanced runtime work (C07) uses version-specific source investigation. C05 quality/security and production-engineering work extends the testing and trust-boundary practices already required here. Data Engineering can reuse characterization of transformations, schema/error behavior and reviewed pipeline changes. ML and AI Engineering can reuse independent metric/feature contracts, framework-source investigation, training/serving parity, protected evaluations and evidence-backed model-serving changes. These are transfer opportunities, not claims that this module teaches those complete specializations.

**Start studying:** if prerequisites are satisfied, open Lesson 01 in SC01 (linked in section 3.1). If you already have reliable evidence for that lesson, proceed to 06 and then 11. Return to this README whenever choosing the next topic, project phase or remediation path. The three remaining module-supporting files will provide the detailed gate, question set and roadmap when supplied.
