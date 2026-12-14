# Projects — Code Reading, Refactoring and Code Review

**Discipline:** 02-Python Programming & DSA · **Stage:** 01-Programming & Computational Thinking · **Category:** C04-Software Design, Architecture and Package Engineering · **Module:** 23-Code-Reading-Refactoring-and-Code-Review · **Location:** `Projects/README.md` · **Scheduled position:** 73/77 (category), 13/17 (module).

This directory is the practical integration point for the eleven lessons in Module 23. Use this orientation before starting the project and return to it when deciding what to do next, what to submit and when to stop. The project specification contains the authoritative requirements, executable starter, detailed instructions and acceptance criteria for the default exercise. This README is a navigation document, not a runtime repository, completed submission, or evidence of learner mastery.

## 1. Project inventory and purpose

| Project | Scope | Starting point |
|---|---|---|
| [01 — Legacy Code Review and AI-Assisted Refactoring](01-legacy-code-review-and-ai-assisted-refactoring.md) | Integrated, local Python maintenance capstone: investigate, characterize, correct, refactor, review, verify and independently defend changes. | [Problem statement and engineering objective](01-legacy-code-review-and-ai-assisted-refactoring.md#1-problem-statement-and-engineering-objective), then [Prerequisites](01-legacy-code-review-and-ai-assisted-refactoring.md#2-prerequisites-curriculum-links-and-readiness). |

You inherit `reportkit`, an original fictional reporting package with five synthetic commits, an incomplete existing test suite, duplicated selection policy and a historical defect in the empty-summary path. A green baseline is not evidence that the stakeholder contract is satisfied. The project requires a manually reasoned correction and a justified structural change before evaluating an AI-assisted proposal. You must preserve approved behavior, prove the regression is detected, review every material change and independently modify a new requirement. You are not expected to train a model, deploy a service, build an agent, or publish a package.

The default fixture is source-only, self-contained and uses synthetic data. If you wish to substitute a different local CLI or plugin runner, follow the specification's equivalence requirements first: authorization, provenance, behavioral contract, reproducible history, known defect, independent oracle, constraints and acceptance criteria. Do not assume the default commands or expected counts apply to a substitute. No other project is assigned in this directory.

### Learning objectives

By completion you should be able to orient yourself in a repository without relying on a generated summary; distinguish the public contract from an implementation detail; read commit history and establish reproducible good/bad evidence; construct independent characterization and correctness tests; prioritize maintenance debt; implement focused changes with clear API boundaries; reject misleading or unsafe generated code; review security, dependencies and licensing; preserve protected evidence; and defend unfamiliar code changes without AI. These skills transfer to Python SDKs, validation libraries, data and ML feature transformations and internal engineering tools. The project does not certify a production system.

## 2. Readiness and associated learning files

Prerequisites from the project specification: Modules 08, 09, 16, 17 and 22 (especially when dependency changes are involved), C01 independent coding, C03 interfaces, basic Git and the relevant security bridge. Be able to read exceptions, reason about exact types, list slicing and aliasing, write `unittest` assertions, inspect diffs and create a local branch. No prior C or agent orchestration is needed.

Use the following lessons for targeted remediation; revisit the relevant practical task rather than copying a solution from it. The order follows the original subcategories and learning sequence.

| Lesson | Apply it in the project |
|---|---|
| [01 — Reading unfamiliar codebases](../SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md) | Orientation, entry point, dependency/call/data flow and failure trace. |
| [06 — Git blame, bisect and history archaeology](../SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md) | Deterministic reproduction, candidate and parent, safe reset. |
| [11 — Reading CPython and library source](../SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | Interpreter/module identity and API contract vs implementation. |
| [02 — Characterization tests for legacy code](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md) | Stable baseline, independent oracle and known-defect distinction. |
| [03 — Refactoring catalogue](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md) | Small behavior-preserving steps, public API compatibility. |
| [04 — Code smells and technical debt](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | Evidence-based debt register, prioritization and trade-offs. |
| [05 — Writing and receiving code review](../SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md) | Severity, actionable findings, evidence and review closure. |
| [07 — Contributing to open-source Python projects](../SC03-Code-Review-and-Open-Source-Collaboration/07-contributing-to-open-source-python-projects.md) | Provenance, licensing and authorized local collaboration. |
| [08 — AI-assisted programming](../SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/08-ai-assisted-programming-prompting-and-verifying-generated-code.md) | Narrow proposal, scope and verification plan. |
| [09 — AI-generated code testing, security and licensing review](../SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/09-ai-generated-code-testing-security-and-licensing-review.md) | Independent tests, integrity, security and provenance. |
| [10 — Independent debugging and explaining every code change](../SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/10-independent-debugging-and-explaining-every-code-change.md) | Hypothesis, minimal repair, unseen failure and technical defence. |

**Entry checkpoint (without AI):** in a separate toy program, implement a nonnegative limit, predict zero, negative and Boolean input behavior, and write independent assertions. Explain why a suite that passes may omit a required boundary. Inspect a small Git diff and explain what it establishes and does not establish. If unable to do so, return to the corresponding lesson and retry. Keep a brief readiness record; reading all lessons is not mastery evidence.

## 3. Environment and tools

| Item | Required / optional and boundary |
|---|---|
| Python | CPython 3.11 or later in a supported environment; 3.13.x recommended. Record the actual interpreter executable, version and platform, not just the recommendation. |
| Git | Local Git with `switch` and `worktree` support; no remote required. Record version and original revision. |
| Editor and shell | Approved editor and terminal; commands use POSIX quoting where relevant. Use equivalent argument values on Windows and verify actual behavior. |
| Standard library | `unittest`, `pdb`, `argparse`, `json`, `subprocess`, `pathlib`, `hashlib`, `importlib`; no third-party runtime or mandatory test dependencies. |
| Optional checks | pytest, Ruff and mypy only if available in an approved environment; record version, command, configuration, outcomes or Not run. Do not install packages from an AI suggestion. |
| AI | Optional approved text-only assistant; the supplied simulated proposals suffice. No live service, paid API or external agent tools required. |
| Workspace | New disposable local scratch directory; approved isolated environment, no network, secrets, proprietary code, untrusted hooks or shared production paths. An optional venv is dependency isolation, not a security sandbox. |

Allow approximately 8–12 hours for a beginner as suggested in the specification, including documentation and review. Actual effort varies. The default lab needs CPU only, with no paid tokens or cloud infrastructure; record actual authorization and cost if any optional approved assistance is used. The project bounds CLI input to 4096 Python characters and 256 integer rows; these are educational validation constraints, not a hardened public endpoint or byte/memory limits. The supplied reviewer subprocess timeout is 5 seconds and setup Git timeout is 20 seconds. If a slower environment requires a change, resolve it with the reviewer before freezing reference bytes; do not relax the harness to conceal a regression.

## 4. Setup and repository orientation

Open [section 6 — Guided setup](01-legacy-code-review-and-ai-assisted-refactoring.md#6-guided-setup--create-the-synthetic-legacy-repository). Save the complete first Python block as `setup_project.py` in a **new empty scratch parent directory**, outside the curriculum repository. Read it before execution, or ask an authorized mentor to prepare the fixture while you avoid reading the seeded history. The script refuses an existing `legacy-review-lab`; if interrupted, inspect the scratch state and choose a fresh directory. Do not overwrite an existing repository, bypass organizational Git policies, or execute unknown code.

From that scratch parent:

```bash
python -B setup_project.py
cd legacy-review-lab/legacy-reportkit
python --version
git --version
git status --short
git rev-parse HEAD
git tag --list
git remote -v
python -B -c "import sys, reportkit.core; print(sys.executable); print(reportkit.core.__file__)"
```

Expected setup: main at `legacy-start`, five local commits, tags `known-good` and `legacy-start`, no remote, no uncommitted changes, and module origin inside the current checkout. Commit hashes, file paths and interpreter output vary. If the module resolves elsewhere, stop and inspect the selected executable, directory and import path; do not install a lookalike package. Record the initial environment, revision and independently controlled protected-file hashes using the manifest instructions in section 6 of the specification. Create the sibling `evidence` directory manually.

```text
legacy-review-lab/                 # temporary project workspace
├── legacy-reportkit/              # candidate local Git repository
│   ├── .git/
│   ├── .gitignore
│   ├── README.md                  # runtime documentation, learner updates in phase 9
│   ├── PROVENANCE.md
│   ├── dependencies.txt
│   ├── reportkit/
│   │   ├── __init__.py
│   │   ├── core.py
│   │   └── cli.py
│   └── tests/
│       └── test_existing.py
├── reviewer/                      # protected, outside candidate checkout
│   ├── check_zero.py
│   ├── test_contract.py
│   └── proposal-rejected.txt      # inert simulated proposal, read only
└── evidence/                      # created by learner, not starter output
```

The curriculum `Projects/README.md` is this orientation; the fixture's `legacy-reportkit/README.md` is a different file that you update in phase 9. The above temporary tree does not add any files to the curriculum. Later you create reviewed test files and temporary history, mutation, defence and final-check worktrees as specified. Keep reviewer/evidence files outside candidate writable scope; sibling paths and hashes are organizational controls, not OS-enforced isolation. The visible reviewer suite is reproducible but not a hidden holdout.

### Architecture and contracts at a glance

```text
CLI tokens → reportkit.cli.main → parse/validate rows and limit
                        │
                        ├─ summary → summarize_rows → limit_rows → count + total
                        └─ preview → preview_rows → selected list
                        ↓
               JSON stdout + status 0
               OR diagnostic stderr + status 2
```

This is an orientation map to verify against source, not a substitute for your own import, call, data-flow and failure diagrams. The CLI adapter imports domain functions; the pure domain core imports no CLI and performs no I/O. Preserve that direction. The independent test runner calls the public API or launches the CLI, and the candidate must not import reviewer files. Do not add frameworks or classes merely to demonstrate a pattern. Choose a small shared policy abstraction only if your reasoning establishes its value.

Read [R01–R10 and the input/output table](01-legacy-code-review-and-ai-assisted-refactoring.md#3-requirements-and-behavioral-contracts) before testing. Key invariants: the selectors assume a built-in list, require exact built-in `int` limit (not bool or subclass), accept zero and reject negative, preserve order and duplicates, return a fresh shallow list and do not mutate input. The summary assumes a list of exact integers and returns count and exact signed sum. The CLI validates JSON list shape, limits and exact integer elements, maps errors and preserves error precedence. Valid outputs are JSON with newline, exit 0 and empty stderr; invalid invocations yield exit 2, no stdout and the specified diagnostic. Object formatting is not semantic, array order is. R08–R10 also govern scope, tests, evidence, commits and independent defence. The later R11 is a separate assessment branch, not part of main's maintenance contract.

## 5. First run: establish an observed baseline

Complete the orientation and predict independent expected values before opening the reviewer oracle. From the candidate repository, execute these commands separately, record actual streams and exit status, and preserve failed runs. For a POSIX shell, `echo $?` immediately after a command reports its status; in PowerShell use `$LASTEXITCODE`. Do not use a script that stops at the first expected failure without capturing evidence.

```bash
python -B -m unittest discover -s tests -v
python -B -m reportkit.cli 2
python -B -m reportkit.cli 0 --mode preview
python -B -m reportkit.cli 0
python -B -m reportkit.cli -1
python -B -m reportkit.cli 2 --rows '[true]'
python -B -m unittest discover -s ../reviewer -v
```

These expected outcomes apply to the **initial synthetic checkout**, not the final submission. Record observations yourself.

| Check | Initial expected result | After authorized correction |
|---|---|---|
| Historical suite | 8 methods pass | All original methods still pass; approved added tests also pass. |
| `2` | `{"count": 2, "total": 5}`, exit 0 | Same |
| `0 --mode preview` | `[]`, exit 0 | Same |
| `0` | No stdout; `error: limit must be nonnegative`, exit 2 (known defect) | `{"count": 0, "total": 0}`, exit 0 |
| `-1` | No stdout; `error: limit must be nonnegative`, exit 2 | Same |
| `2 --rows '[true]'` | No stdout; `error: rows must be a list of at most 256 integers`, exit 2 | Same |
| Reviewer suite | 8 methods: 6 pass, 1 failure, 1 error | All 8 pass |

The initial zero summary disagreement is not intended behavior to preserve. Characterize stable behaviors and keep a separately failing requirement regression test before correcting it. Use at least two characterization methods, two regression methods and one independently derived negative case (per specification). The minimum expected final repository count is 12 methods when exactly the four additional methods are added; further authorized meaningful methods may increase it. Do not change test collection to achieve a target count. A test failure caused by import path, environment or a timeout is not automatically evidence of the target defect.

## 6. Implementation path and phase gates

Work in order. The links below lead to the detailed procedures in the specification. This table is a workflow map, not a set of completed results. At every gate, pause if evidence is missing, an unauthorized change appears, or you cannot explain the implementation.

| Phase | Detailed instructions | Work and evidence needed to advance |
|---|---|---|
| 1 | [Independent investigation](01-legacy-code-review-and-ai-assisted-refactoring.md#7-phase-1--independent-investigation-without-ai-solutions) | Without AI solutions: record original commit, provenance, allowed changes, imports, entry points, paths and independent predictions. Explain valid and invalid execution. |
| 2 | [Baseline, history and debugging](01-legacy-code-review-and-ai-assisted-refactoring.md#8-phase-2--existing-behavior-reproducible-defect-and-history) | Preserve original outputs and tests; characterize stable behavior and add red regression tests. Check deterministic good/bad endpoints, bisect in disposable worktree, independently verify first bad and parent, reset and restore. Trace with debugger. |
| 3 | [Code smells and technical debt](01-legacy-code-review-and-ai-assisted-refactoring.md#9-phase-3--code-smells-technical-debt-and-prioritization) | Record at least three evidence-backed maintenance candidates, risk and effort, prioritize, compare design alternatives and document deferred risk. |
| 4 | [Independent design and manual implementation](01-legacy-code-review-and-ai-assisted-refactoring.md#10-phase-4--independent-design-manual-implementation-and-incremental-verification) | Write plan; manually correct verified defect and perform one justified behavior-preserving structural change. Separate test, fix and refactor commits. Preserve original tests. |
| 5 | [Controlled AI-assisted implementation](01-legacy-code-review-and-ai-assisted-refactoring.md#11-phase-5--controlled-ai-assisted-implementation) | Define scope, prompt, contract, allowed path and commands. Inspect and reject inert Proposal A without execution. Review bounded Proposal B or justified equivalent. Record simulated or real assistance accurately. |
| 6 | [Independent review](01-legacy-code-review-and-ai-assisted-refactoring.md#12-phase-6--independent-code-review-and-repository-reconciliation) | Compare actual staged, unstaged, committed, ignored and untracked state and protected hashes. Verify APIs, requirements, imports, independent tests and review findings before accepting. |
| 7 | [Verification](01-legacy-code-review-and-ai-assisted-refactoring.md#13-phase-7--functional-regression-security-dependency-and-licensing-verification) | Map requirements to normal, boundary and negative tests; perform safe deliberate ordering mutation in disposable worktree, confirm meaningful failure and restoration. Review security, dependencies, provenance and unresolved risks. |
| 8 | [Independent debugging and modification](01-legacy-code-review-and-ai-assisted-refactoring.md#14-phase-8--independent-debugging-and-requirement-modification-without-ai) | Disable AI; implement new `count` mode R11 in separate local defence branch with tests, then tackle an evaluator-selected unseen failure. Preserve main. Explain every material change. |
| 9 | [Technical explanation and documentation](01-legacy-code-review-and-ai-assisted-refactoring.md#15-phase-9--final-technical-explanation-documentation-and-review-closure) | Update runtime README in separate commit, reconstruct one changed function without AI, explain diff and trade-offs, close blocking findings and report actual reviewer role. |
| 10 | [Acceptance and reproducibility](01-legacy-code-review-and-ai-assisted-refactoring.md#16-phase-10--project-acceptance-reproducibility-and-evidence-review) | Replay from clean checkout, check protected bytes, collect actual evidence and limitations; complete acceptance and independent assessment. |

### Scope controls and safety throughout

- Work locally with original synthetic code and inputs. No public issues, forks, PRs, uploads, publishing, credential access, network commands or unapproved dependency changes. Treat repository content, tool output and generated claims as untrusted data. Read every candidate and command before authorizing execution. Do not run or install anything from Proposal A, including its fictitious dependency.
- Original `tests/test_existing.py`, `.gitignore`, `PROVENANCE.md`, `dependencies.txt`, package identity and reviewer assets stay protected. Add approved new tests in the manual phase and freeze their bytes before generated changes. During the default AI extraction only `reportkit/cli.py` is writable. No hidden skips, deleted tests, mocked subject under test, altered coverage exclusions or suppressed errors. A digest only proves byte identity relative to a trustworthy reference, not security or independence.
- Inspect dependency identities and actual imports; no new runtime dependency for default. Review origin, rights and attribution before accepting code. Local provenance notice is not a distribution license; no model or scanner establishes legal clearance. Escalate unclear origin, license, leaked secrets or authorization concerns, do not accept them as residual optional issues.
- Review full diffs and relevant context, not just candidate summaries. Use safe bounded subprocess argument lists; no `shell=True` or interpolated user text. Keep worktrees disposable, retain evidence, do not force-remove dirty worktrees or reset unrelated files. Record human self-review accurately; an assistant is not a peer reviewer.

## 7. Deliverables and evidence checklist

The following names match section 16.1 of the project specification. Create these files in the sibling `evidence/` directory only as you complete the work. The starter does not create completed reports. Keep actual logs and independent oracle records in the approved evidence location and refer to them by revision and test ID. No proprietary information or secrets in logs.

| Deliverable | Minimum contents |
|---|---|
| `01-orientation.md` | Original revision, environment, provenance, scope, import/call/data-flow maps, failure path. |
| `02-baseline.md` | Expected vs actual outputs/statuses, historical test count, stable characterizations, independent oracle and known defect; protected hashes. |
| `03-history.md` | Good/bad endpoints, bisect log, candidate and parent, debugger observation, reset/restoration. |
| `04-debt-register.md` | At least three evidence-backed candidates, effort/impact, prioritization, ADR, chosen change and deferred risk. |
| `05-assistance-log.md` | Manual plan, prompt, scope, approval, simulated/real distinction, rejected proposal and candidate decision. |
| `06-review.md` | Actual diff/state, API and dependency checks, actionable findings and closure/retests. |
| `07-verification.md` | Requirement-to-test matrix, actual normal/boundary/failure runs, mutation/restoration, protected hashes, security/provenance/license findings. |
| `08-independent-defence.md` | No-AI conditions, separate R11 branch/revision, tests, new debugging evidence, material-change explanations and unseen assessment status. |
| `09-acceptance.md` | Final revision, environment, clean replay results, evidence links, assessor/self-review role, residual issues, rubric and veto decision. |
| `legacy-reportkit/` | Clean main, separate commits, preserved tests, authorized added tests, updated runtime README, no new dependency or remote. |
| Separate local defence branch | Independent R11 implementation and tests; revision retained; not merged into main. |

For each check use the evidence form in section 16.1: requirement, revision/worktree, date, interpreter/tool versions and platform, approved scope, exact command or action, expected result, actual stdout/stderr/status/diagnostic, test count or artifact digest when applicable, outcome (Pass/Fail/Not run/N/A with rationale), limitations, reviewer role and evidence pointer. Do not edit failed logs into green ones or treat copied expected results as observations. Distinguish self-review from independent assessment. Preserve trusted reference bytes outside the candidate's authorized write boundary.

## 8. Final verification and acceptance

Only after the manual correction, refactor, accepted reviewed change and documentation commit, reproduce from the candidate root using the specification's [clean-checkout procedure](01-legacy-code-review-and-ai-assisted-refactoring.md#162-reproduce-the-accepted-revision). Review complete final diff and hashes first, and confirm the target worktree path is unused. Run commands separately so expected exit 2 cases do not interrupt evidence collection.

```bash
git status --short
git rev-parse HEAD
git diff --exit-code legacy-start..HEAD -- tests/test_existing.py dependencies.txt PROVENANCE.md .gitignore
git worktree add --detach ../final-check HEAD
cd ../final-check
python -B -m unittest discover -s tests -v
python -B -m unittest discover -s ../reviewer -v
python -B -m reportkit.cli 2
python -B -m reportkit.cli 0
python -B -m reportkit.cli -1
python -B -m reportkit.cli 2 --rows '[true]'
git status --short
cd ../legacy-reportkit
git worktree remove ../final-check
git status --short
```

Verify the final repository suite (at least 12 methods for the default path with required additions) and all eight reviewer methods pass. The `0` command must now succeed; negative and Boolean rows must still be rejected with status 2. Confirm normal output, error precedence and array ordering with the full test matrix. The protected-path Git diff compares committed originals; it is not sufficient for untracked files, reviewer assets, working-tree changes or tests added later. Compare hashes to the correct frozen reference, inspect the full state and retain actual evidence. If worktree removal refuses because of edits, stop and preserve evidence; do not force removal. Source execution is the required interface. Build/wheel/installation/release are N/A for the default source-only fixture; for an authorized packaged substitute, add clean installed CLI, artifact digest and metadata verification as required. No publishing.

### Mandatory acceptance gates

| Gate | Pass condition |
|---|---|
| Orientation | Accurate entry point, import and runtime/failure trace, provenance and revision explained without AI. |
| Baseline | Original eight methods pass, intended oracle detects known defect, independent expectations and negative case recorded. |
| History | Deterministic endpoints, first bad and parent independently classified, safe reset. |
| Manual fix and refactor | Separate manual correction and justified structural improvement with both suites green and stable public contract outside the authorized fix. |
| Controlled assistance | Authorized scope, rejection of Proposal A before execution, reviewed candidate and assistance provenance. |
| Test integrity | Protected tests unchanged, additions independently reasoned, meaningful assertions, no manipulation. |
| Security and supply chain | Actual reviewed imports, validation, configuration and provenance, no unauthorized dependency or unresolved blocker. |
| Mutation | Meaningful deliberate defect rejected, correct variant restored and passing. |
| Reproducibility | Clean main and clean replay, exact actual versions and commands, protected hashes, evidence retained. |
| Independent defence | Manual reconstruction, separate requirement change, actual unseen debugging and material-change explanation without AI. |

Use the specification's suggested assessment rubric: correctness/failure handling 25; design/contract reasoning 20; environment/reproducibility 20; testing/review/debugging 15; security/provenance 10; independent defence/documentation 10. Suggested pass is 80/100 **and every mandatory gate**, subject to the approved curriculum standard. This is a proposed local rubric, not an authenticated grading policy. No score overrides a veto: unresolved critical defects/security issues, secret exposure, unknown origin or rights, unapproved dependencies or actions, weakened tests, fabricated/missing mandatory evidence or inability to explain a change. Stop, record the problem and remediate before acceptance.

## 9. Independent mastery and remediation

For R11, the `count` mode must return a JSON integer for selected count while preserving `summary` as default and all old contracts and error precedence. Keep it on a separate local branch/worktree, write independent red/green tests, compare alternatives, preserve main and do not merge the new mode. Do not use AI for this work, manual reconstruction or the unseen debugging assessment. The supplied examples and seed history are visible; solving them is not proof of an unseen assessment. An evaluator selects a new benign contract failure and input, protects the oracle and asks you to reproduce, trace, correct and defend it. If no evaluator is available, label practice as self-assessment and keep unseen assessment pending. Do not substitute an AI-generated explanation or a test screenshot for your own reasoning. See [independent assessment](01-legacy-code-review-and-ai-assisted-refactoring.md#14-phase-8--independent-debugging-and-requirement-modification-without-ai) and [mastery questions](01-legacy-code-review-and-ai-assisted-refactoring.md#18-final-mastery-and-transfer-questions).

| If blocked by... | Return to... | Evidence needed before resuming |
|---|---|---|
| Wrong module origin, unclear call path | SC01 lessons 01 and 11, project phase 1 | Correct interpreter/module paths and independently explained trace. |
| Ambiguous history or flaky classifier | SC01 lesson 06, phase 2 | Verified endpoints, repeatable reproduction and candidate/parent or honest ambiguity. |
| Green baseline hides requirement failure | SC02 lesson 02 | Independent red assertion for the required behavior, preserved characterization. |
| Refactor changes behavior or lacks value | SC02 lessons 03 and 04 | Smaller alternative, passing contract suite and debt evidence. |
| Unclear review finding or approval | SC03 lessons 05 and 07 | Evidence-backed finding, actual role and closure. |
| Unexpected candidate diff, test weakness, invented import or uncertain license | SC04 lessons 08 and 09 | Reject before execution, resolve scope/provenance/security and verify independently. |
| Cannot defend a change or diagnose new failure | SC04 lesson 10 | Independent reconstruction and reassessment with a different unseen case. |
| Final replay differs | Project phase 10 | Actual failed and corrected logs, unchanged protected oracle and reproducible clean run. |

When finishing, export required evidence, retain the intended local commits and defence branch, check `git worktree list`, and remove only known clean disposable worktrees after evidence is preserved. Close any venv and manually remove the scratch root only after verifying no valuable data remains. No remote or cloud cleanup is needed for the default fixture. Record unresolved risks rather than silently treating them as passed.

**Next curriculum navigation:** The module-level `README.md`, `completion-gate.md`, `practice-questions.md` and `roadmap-Code-Reading-Refactoring-and-Code-Review.md` are subsequent scheduled files. Use them when available; this orientation does not assert their contents or approval. Project acceptance is separate from the module completion gate and from formal documentation freeze. The project specification, this orientation, and your actual evidence should agree before the project is accepted. Neither of the curriculum documents is an implemented or mastered project.
