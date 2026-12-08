# Project README Template — Learning Guide and Reusable Documentation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 candidate  
**Audience:** Beginner Python learners through advanced, production-oriented Python project authors.

## 1. Purpose and learning outcomes

A project README is the first practical guide to a repository: it tells a new reader what the software does, why it exists, what it does not do, how to obtain a usable environment, how to run it, how to verify it and what to do when something goes wrong. A repository is the directory containing a project's source code, configuration, tests and documentation, often tracked using Git. The conventional root document is `README.md`. A README should serve both a user trying the application and an engineer maintaining or reviewing it. Write for someone who has not seen your editor, terminal history or conversation with a coding assistant.

This shared file is the reusable guide and template; it is not a project implementation or a replacement for the folder's [central README](README.md). Instantiate the template inside each project's existing README. Keep the original curriculum file names. The project brief and acceptance criteria govern what must be built; the README explains how to use and verify it. If the project has separate decision records, data contracts, runbooks or benchmark reports, link them instead of copying their full content. A README is also not proof that a project works: an independently reproducible run and evidence for the particular version are necessary.

After studying and applying this file, you should be able to:

- Explain a project's problem, audience, objectives, scope and relevant engineering constraints without claiming features that do not exist.
- Describe the software's components, interfaces and data flow at a level appropriate to its size.
- Write safe, exact, ordered setup and usage instructions that identify the working directory, interpreter, dependencies, configuration, expected outputs and failure behavior.
- Distinguish a dependency declaration from a resolved environment and a successful source run from a successfully installed package.
- Connect requirements to tests, actual execution evidence, review findings and the governing acceptance gate.
- Reproduce an installation or local run from a fresh environment, diagnose a documentation defect, correct it and retest without relying on hidden configuration.
- Explain project limitations, risk, data rights, resource needs and decisions honestly; demonstrate independent engineering competency rather than simply copying a README or code.

## 2. Foundations, prerequisites and progression

### 2.1 The document's responsibilities

| Concept | Meaning and practical importance |
|---|---|
| README | Entry point to the project. Describe the intended use, supported behavior and first successful run; keep navigation easy. |
| Project brief | The learning problem and scope supplied by the curriculum. Use it to establish objectives and non-goals. |
| Functional requirement | Behavior that the system must exhibit, such as rejecting an invalid amount. |
| Non-functional requirement | A quality or constraint, such as a maximum input size, response time or memory budget, specified with conditions and evidence. |
| Input/output contract | Accepted input types, units, formats, ranges and error behavior; output types, format and side effects. A caller needs this before using the code. |
| Architecture | The organization of components and their relationships. A directory tree shows location, not necessarily runtime interactions. |
| ADR | An architecture decision record explaining significant choices and trade-offs. Link the [ADR template](architecture-decision-record-template.md); don't restate every decision. |
| Dependency | A library, runtime or tool needed to develop, build, test or run the project. Keep these purposes separate. |
| Reproducibility | Ability to repeat a defined procedure under documented conditions and obtain the required outcome. Identical outputs may be inappropriate for timing or nondeterministic systems; specify tolerances. |
| Acceptance criterion | An observable condition required for acceptance. Passing a demonstration is not the same as satisfying the complete set of requirements. |
| Evidence | Attributable observations, such as commands, outputs and test results for a source revision and environment, not an unsupported statement. |
| Runbook | Operational instructions for diagnosing failures, recovery and safe shutdown. Include a link when one exists and is relevant. |

The README should answer questions in the order a new reader needs them. Put purpose, safety and quick start near the beginning; move detailed references, advanced settings and contribution guidance later. Avoid badges or claims that refer to unrelated or unverified runs. A screenshot can demonstrate appearance, but it cannot replace an executable command or a test of correctness.

### 2.2 Prerequisite-aware use

| Learning level | Needed knowledge | Apply the README at this depth |
|---|---|---|
| Beginner | File navigation, terminal, Markdown basics, variables, expressions and basic control flow for the chosen project. | Describe one script, its input/output and constraints; give a command and at least one normal and one relevant edge/failure check. Use the compact template. |
| Developing | Functions, modules, imports, error handling, file I/O, Git, virtual environments and introductory testing as taught. | Add configuration, dependencies, repository structure, reproducible setup, automated tests and traceability. |
| Intermediate | Interfaces, object design, type contracts, package structure, tests and security practices. | Document public API, architecture boundaries, data rights, operational limitations and significant decisions. |
| Advanced | Relevant packaging, profiling, concurrency, reliability, runtime and production engineering lessons. | Verify an installed artifact in a fresh environment, documented compatibility, bounded workloads, measured performance, release and recovery instructions when applicable. |

Do not require Git, a build backend, virtual environments or a test framework for a paper exercise or the first arithmetic script before those concepts have been taught. Introduce these as the relevant modules are reached. Module 08 supplies environment/package fundamentals, module 09 testing fundamentals, module 18 production-oriented operational documentation, module 20 advanced verification, module 21 profiling and module 22 packaging depth. Consult the stage prerequisite map before introducing advanced concepts. The stage tree is thematic rather than a universal execution sequence.

### 2.3 Activation and ownership rules

The following are proposed shared documentation conventions within this curriculum. The actual module/project requirements and stage governance policies take precedence. **Core** means include the information in every applicable project, at suitable depth. **Conditional** means include it when the project has that feature, risk or governing requirement. **Optional** means a helpful enhancement, unless the applicable policy requires it. A justified `N/A` is different from `Not run` or `Blocked`. A required but unavailable verification is not optional. Never interpret a blank field as a pass.

| Information | Activation |
|---|---|
| Problem, scope, objectives, prerequisites, basic requirements, setup, usage, inputs/outputs, expected behavior, limitations, tests or manual checks, safety, evidence and contact/ownership | Core (small projects may combine these). |
| Dependency resolution, build metadata, CLI options, public API, configuration, architecture diagram, ADR, fixture provenance, operational recovery, performance measurements | Conditional on the implementation, project risks and applicable acceptance criteria. |
| External services, deployment, authentication, concurrent operations, CI, release artifacts, contribution process, license publication | Conditional; never introduce them merely to fill a template. |
| Additional explanatory images, badges backed by actual evidence, demo recordings | Optional. |

Use the [coding exercise template](coding-exercise-template.md) to define small implementation tasks, the [lesson template](lesson-template.md) for learning content, the [code review checklist](code-review-checklist.md) for changes, the [security and data handling checklist](security-and-data-handling-checklist.md) for safety checks, the [test plan](test-plan-and-edge-case-template.md) for detailed verification and the [completion evidence template](completion-evidence-template.md) for observed evidence. Keep assessment decisions in the relevant module gate and stage governance; the README is not a new gate. Future shared files may not yet be present in your local curriculum copy; use their roadmap-defined purpose until the approved file is available.

## 3. How to design, maintain and verify a project README

### 3.1 Start with the problem and a runnable path

1. Read the brief, acceptance criteria and prerequisite map. Identify the intended reader (learner, CLI user, library developer, reviewer or operator). State the problem before naming the technology.
2. Identify required behavior, inputs, outputs, units, data sources, error paths, non-goals and explicit assumptions. Give requirements scoped IDs such as `R-01` in the acceptance record. Link IDs rather than maintaining competing requirement definitions in the README.
3. Inspect the actual repository. Map entry points (where execution begins), domain logic, data/storage interfaces, configuration, tests and evidence files. Record significant alternatives using an ADR when needed. Do not draw fictitious components or show directories that are merely planned as if present.
4. Write a minimal successful use case with synthetic data and an independently determined expected result. Specify the project root, shell, command, prerequisites and output. Add an intentional invalid input example. Use the real command rather than copying a tutorial command that assumes a package name or entry point your project does not have.
5. Add setup, tests, quality checks, safe limits, limitations and troubleshooting. Run the documented steps in a new environment and correct discrepancies. Review both the instructions and the code that they invoke.
6. Link the observed evidence to the exact revision or content identifier and environment. Record tests collected and executed, failures, skips, unverified platforms and unresolved findings. Distinguish author's local reproduction from an independent peer's verification.
7. Keep the README in the same change as a changed public command, behavior, dependency or configuration. Re-run affected checks. Review relative links and examples before marking the project complete.

For a small script, steps 1–5 can fit in a page. For an advanced package, the setup, validation and recovery documentation may be separate records. If documentation describes a future feature, label it `Planned` and keep it out of the current quick start.

### 3.2 Runtime, environment and dependency setup

A Python interpreter executes Python code. An environment contains the interpreter and installed packages available to it. A virtual environment created with `venv` normally separates project packages from those installed globally; it is **not** a security sandbox and does not prevent file or network access. Recreate a virtual environment instead of copying it between machines. Interpreter selection, operating system, architecture, environment variables and native libraries can all affect behavior.

Use the stage-approved supported Python release and record the exact tested patch version, OS, architecture and shell. Distinguish `requires-python` (declared compatibility) from tested versions. A library can declare a range of versions while testing a smaller matrix; disclose the gap. Use `python --version` and `python -c "import sys; print(sys.executable)"` to inspect the selected interpreter. On Windows use `py` only if the launcher exists, or the verified interpreter path. On systems with `python3` but not `python`, use that verified command when creating the environment. Commands below show patterns to adapt, not instructions that every project must execute.

**POSIX shell pattern (after environment fundamentals):**

```bash
python -m venv .venv
.venv/bin/python --version
```

**Windows PowerShell pattern (only if the launcher is available):**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe --version
```

Explicitly invoking the environment's interpreter avoids depending on shell activation. The directory `.venv/` is generated local state; exclude it from version control. When package installation is needed, use the environment interpreter with `-m pip`, not an ambiguous standalone `pip` command. Do not instruct learners to disable OS security policies, install globally with administrator privileges or paste unknown installation scripts. Explain how to obtain an approved Python installation if it is absent.

`pyproject.toml` can contain build backend selection, project metadata, required Python versions, dependency ranges and tool settings. It does not by itself lock every dependency or guarantee repeatable builds. For applications, use the project's approved resolved requirements or lock mechanism with a recorded target environment. For libraries, publish compatible dependency requirements and maintain a resolved development/test environment. Distinguish runtime, build and test requirements. Include native prerequisites only where actually needed. A list of installed versions is useful evidence but not a guarantee that installation from that list will work on another OS or that packages are safe. For stronger repeatability, use approved artifacts and hashes where appropriate; do not treat hashes as proof of trustworthy code.

For the roadmap's validation library, the illustrative editable-install pattern after package metadata and approved test dependencies exist is `.venv/bin/python -m pip install -e .` followed by installation of the approved test dependencies and the project's test command. Editable installation lets development changes be reflected from the source tree subject to backend behavior. It is not proof that a built wheel contains all required files. A wheel is an installable Python distribution archive; verify it separately in an environment without the development source on the import path. In module 22 use the build procedure specified for that project, record build tool versions and artifact identity, and install/test the built artifact from outside the source directory. No package publication is required for learning.

Before installing anything, check the distribution name, version, source, license and trust boundary against the project-approved dependency record. Build systems and installed packages can execute code. Use an authorized isolated workspace, avoid secrets, and do not allow unexpected network access or spend. Use a local approved package cache/wheelhouse (a directory of distribution files) when reproducing offline. Install instructions should say when downloads are required. Pinning and scanning reduce specific risks but do not establish that a package is trustworthy. Never install an unknown dependency suggested by AI without verification.

### 3.3 Configuration, inputs and safe usage

Configuration is information that changes runtime behavior without changing source. Example: `APP_MODE=demo` is a non-secret setting. An environment variable is a named string inherited by a process from its environment. Document the exact variable name, required/optional status, default, allowed values, precedence and failure behavior. Python can read variables via `os.environ` or `os.getenv`; a `.env` file is not automatically loaded by these APIs. If a project uses a loader, name its dependency and exact loading behavior. Example shell syntax for a **non-secret** value is `export APP_MODE=demo` (POSIX) or `$env:APP_MODE = 'demo'` (PowerShell). These examples do not configure the worked library, which needs no variables. Validate config at startup; reject missing or invalid required settings instead of silently falling back to unsafe values. Prefer safe local defaults, not production endpoints.

Never include actual credentials, access tokens, customer data or confidential paths. An `.env.example` may document placeholder names only; exclude actual secret files and avoid exposing values in logs, commands, screenshots and test artifacts. Environment variables are not a secure vault: they may be inherited by child processes or exposed in diagnostics. Use approved secret injection or a secret store where needed and do not print secret values. If a secret is exposed, stop, notify the owner, revoke or rotate it and follow the authorized incident procedure; deleting a README line does not revoke a credential. Data fixtures should be synthetic or explicitly authorized, with purpose, source, rights, retention and cleanup documented. Avoid printing sensitive input in errors.

Define the input type and units precisely. If a CLI reads a file, document format, encoding, path policy, size limits and whether the program can overwrite existing files. A library may instead receive Python values and return an object or raise a documented exception. For streaming work, identify ordering, record boundaries, backpressure and cleanup behavior. For concurrent work, document timeouts, concurrency bounds, cancellation and partial failure. For network labs, use local mocks by default and require explicit authorization for live requests. Include a safe way to stop the program and clean up only the resources it created. Do not provide unbounded deletion or destructive commands as routine troubleshooting.

### 3.4 Tests, troubleshooting, architecture and evidence

Use examples of normal input, boundary input, invalid input and relevant failures; select cases from the requirements rather than deriving all expected values from the implementation. In early exercises manual tracing is acceptable if the applicable gate permits it. Once automated testing is introduced, record the exact command from the documented working directory, tool and environment, number of tests collected/executed, failures and skips. A command with exit code zero can still produce incorrect outputs or execute an inadequate suite; inspect the results. Never remove meaningful tests to make a README's success claim true. A coverage figure indicates executed code, not proof of correctness. Test an error path and rerun the original checks after remediation.

Document the intended architecture with a small diagram or prose. Example: `CLI arguments → validation → application logic → result or error`. Show actual boundaries and ownership. If a library has no CLI, do not invent one. Use an ADR for a consequential decision such as storage format, concurrency model or a public API change; link it. Discuss consequences, not just named patterns. Document time and space costs where meaningful, for example a stream processor may avoid retaining all records but still accumulate output or buffers. Measured claims need workload, baseline, platform, method, repeats, units and limitations. Do not use estimated timings as observations. For advanced work link the benchmark and runbook; keep operational ownership, failure diagnosis, safe recovery and release evidence discoverable.

Troubleshooting should identify symptoms, likely causes, a safe diagnostic, a correction and how to verify recovery. An import failure could be a wrong interpreter, a package that was never installed, or a wrong import name. Inspect the environment first rather than indiscriminately reinstalling packages. If test discovery finds no tests, check directory, naming and command before proceeding. If an input causes a failure, reproduce using the smallest safe fixture; retain failing evidence and retest after the fix. A README that only documents the happy path is not sufficient for a project with relevant failure requirements.

Use [completion evidence](completion-evidence-template.md) to link objective, requirement, test, source, environment, actual observation and gate. Identify unresolved issues and review status. `Pass`, `Fail`, `Blocked`, `Not run` and justified `N/A` describe checks; a project may be implemented yet not accepted. If AI helps write the README or code, verify every command, import, claim and test; disclose assistance in the evidence, preserve independent tests, and independently explain and modify the implementation. A generated README or test log is not automatically an observed run. Never claim learner mastery, customer adoption, production readiness, deployment, cross-platform support or external approval merely from a local exercise.

## 4. Copyable project README templates

Copy the contents of one outer fenced block into the project's existing `README.md` (not the enclosing fence). Replace placeholders, remove author prompts and adapt links to the real repository. The compact and comprehensive profiles are alternatives, not two required files. Use the comprehensive profile when the project's dependencies and risks warrant it; combine headings for a beginner project. In both profiles follow the actual acceptance requirements and keep all applicable core information. Placeholder commands are not executable instructions until replaced and verified.

### 4.1 Compact README — single script or small local program

````markdown
# [Project name]

**Status:** [Planned / implemented but unverified / locally verified within stated scope / accepted under named gate]

## Problem, objectives and scope
[Who needs this? What does the program do, and what does it deliberately not do?]
[Curriculum module/topic and learning objectives; prerequisite skills.]
[Required behavior and constraints; reference requirement IDs or state them here if this is the canonical small-project record.]

## Requirements and setup
[Actual tested Python version, OS and shell; other versions not verified unless tested.]
[Project location, dependency requirements or "standard library only", working directory and preparation steps.]
[Safe data/configuration, no real secrets; identify any required settings and allowed values.]

## How to run
[Replace with verified command using the appropriate interpreter.]
```text
[command]
```
[Input format, allowed values and units; output and side effects.]
Expected output (illustrative until executed):
```text
[expected output]
```
[Invalid or boundary example and expected failure behavior.]

## Structure and design
[Actual files and their responsibilities; short data flow. Link significant decisions if any.]

## Test and verify
[Expected normal, boundary and relevant invalid-input results, test command or approved manual procedure.]
[Actual observed result, environment, date/source identifier and evidence reference, or Not run.]
[Applicable review/safety/acceptance requirements; unresolved checks and remediation.]

## Troubleshooting, safety and limitations
[Common symptom, safe diagnostic, correction and recheck.]
[Data source/rights, privacy, resource bounds, cleanup if needed.]
[Unsupported features/platforms, known issues, no unverified claims.]

## Deliverables and learning completion
[Source, test/evidence and other required project deliverables.]
[Independent explanation/variation, completion gate and status; distinguish project work from learner mastery.]
[Owner/help; license, attribution or publication restrictions if relevant.]
````

### 4.2 Comprehensive README — modular application, library or production-oriented project

````markdown
# [Project name]

[One-sentence description and target users.]

**Project version/revision:** [identifier]  
**Status:** [scope-specific status; not a production or mastery claim]  
**Owner:** [maintainer/contact or self-maintained learning project]

## 1. Problem, context and learning objectives (core)
- Real-world engineering problem and intended users:
- Project objectives and supported features:
- Non-goals and assumptions:
- Discipline / stage / category / module / related lessons:
- Prerequisite knowledge and required practical skills:
- Learning outcomes (observable):

## 2. Requirements, constraints and acceptance (core)
[Link existing acceptance-criteria.md if present; do not invent it.]
| ID | Required behavior or quality attribute | Conditions / limits | Verification reference |
|---|---|---|---|
| [R-xx] | [functional or measurable non-functional criterion] | [units, boundary, workload, assumptions] | [test/check ID or Not run] |
[State environment, data, authorization, cost and operational constraints.]
[Scope of completion and excluded features; acceptance owner and governing gate.]

## 3. Technology stack and compatibility (core; depth conditional)
| Component | Declared requirement | Actually tested version/platform | Purpose |
|---|---|---|---|
| Python | [supported range] | [exact version, OS, architecture] | Runtime |
| [Dependency/tool] | [approved spec] | [resolved version] | [runtime/build/test] |
[Link dependency declarations and resolved environment record. If no third-party dependencies, say so.]
[Identify native services, hardware/resource needs, untested environments, download or spend requirements.]

## 4. Installation and environment setup (core)
[Start from the project root or explicitly defined location; obtain the approved revision/artifact.]
[Prerequisite commands and checks. Separate shell-specific instructions.]
```bash
[actual verified setup commands; avoid secrets and unsafe global installation]
```
[Explain environment activation or explicit interpreter, dependency source and version selection.]
[For a package: development install vs built artifact install; supported build procedure, artifact identifier and fresh environment verification.]
[For a simple script: no install needed if correct; do not force packaging.]
[Expected setup observation and recovery if a prerequisite fails.]

## 5. Configuration and safety preflight (core; configuration detail conditional)
| Setting | Required? | Default / allowed values | Secret? | Loading and invalid behavior |
|---|---|---|---|---|
| [NAME] | [yes/no] | [non-secret placeholder] | [yes/no] | [source, precedence, validation] |
[Document .env.example only if present; explain loader if used. Never include actual credentials.]
[Local sandbox, synthetic/authorized data, file/network permissions, resource budgets, prohibited actions.]
[No configuration required? Say so and document safe default behavior.]

## 6. Quick start, interfaces and examples (core)
[Choose a small safe representative workload and identify its provenance.]
[Specify cwd, interpreter/entry point and command.]
```bash
[verified run command]
```
Expected result (not a run log):
```text
[exact output or output contract / tolerance]
```
[Link actual observed evidence; state exit status/error behavior, side effects and cleanup.]
| Input / option / API | Type / format / units | Range or constraint | Output / failure behavior |
|---|---|---|---|
| [field/argument/function] | [type] | [valid cases] | [result, error, effects] |
[Include normal, boundary and relevant invalid input. CLI: exit codes/stdout/stderr; library: return values and exceptions; data program: schema and output destinations.]

## 7. Architecture and repository structure (core; complexity conditional)
[Describe actual data/control flow and trust boundaries. Optional diagram when it clarifies the design.]
```text
[actual repository tree — identify generated or planned files as such]
```
| Component/path | Responsibility | Inputs/outputs and dependencies |
|---|---|---|
| [path] | [purpose] | [contract] |
[Link architecture-and-decisions.md, ADRs and data-contract.md if present and applicable.]
[Summarize key design trade-offs, not a duplicate full decision record.]

## 8. Testing, engineering quality and verification (core)
[Prerequisite test tooling and actual commands from the intended working directory.]
```bash
[verified test command]
```
[Expected discovery scope, normal/boundary/negative/failure cases and regression requirements.]
[Link test plan, review and evidence; actual run identifier, revision, environment, counts/failures/skips/status or Not run.]
[Relevant linting, type checks, CI or build checks if required and configured. No fabricated pass badges.]
[Independent expected results and AI-assisted code verification, if applicable.]

## 9. Troubleshooting, operations and recovery (core at basic level; runbook conditional)
| Symptom | Likely cause | Safe diagnostic and remedy | Recovery check |
|---|---|---|---|
| [error] | [cause] | [bounded action] | [observable outcome] |
[Shutdown, cancellation, cleanup, retries, partial failure, backups/restore and rollback where relevant.]
[Link actual runbook/release checklist; state which recovery drills were executed.]

## 10. Security, data handling and resource limits (core; depth proportional)
[Data provenance, permission/license, sensitive-data handling, retention, cleanup, secret injection/redaction.]
[Untrusted input and file/network boundaries; dependency provenance; security review and unresolved risks.]
[CPU/memory/storage/network/time bounds; known workload assumptions.]
[Performance claims: link benchmark conditions, baseline, measurements, uncertainty and limitations if applicable.]
[No live data, paid services or external actions without explicit approval.]

## 11. Known limitations, deliverables and acceptance evidence (core)
[Unimplemented features, unsupported input/platforms and residual risks; blocked/not-run checks.]
| Deliverable | Location | Verification / evidence status |
|---|---|---|
| [source/test/document/artifact] | [relative path] | [actual status] |
[Link governing acceptance criteria, completion evidence and project review; disclose self-review vs peer review.]
[State completion status for implementation, verification and independent mastery separately.]

## 12. Learning, maintenance, license and contribution (core; publishing conditional)
[What the learner should explain, implement, test, debug and modify unaided; independent variation and evidence.]
[Open learning gaps, reassessment and next action; progress record link.]
[Maintainer/help, documentation update and retest policy.]
[Actual license and attribution/data rights; if not chosen, do not imply permission to redistribute.]
[Contribution process only where applicable; local review and testing expectations.]
````

### 4.3 Field quality and proportionate documentation

A good quick start is specific enough that a second person can run it without consulting the author. Use actual relative paths and commands, not machine-specific absolute paths. Include OS differences only when supported or clearly labeled unverified. Use a table for configuration if there are several settings, and one sentence when there are none. Do not add a fake `LICENSE`, `runbook.md` or `requirements.txt` link. If such a document is required but unavailable, report that blocker. Keep implementation detail in the code and decision rationale in ADRs, not in enormous README tutorials. A README should communicate a stable interface; when the interface changes, update examples and tests in the same change.

## 5. Worked example — local validation library

This example is a deliberately small teaching slice inspired by the roadmap's `06-reusable-python-validation-library/` project. It does not implement that complete project, its decorators, CI, or its approved acceptance criteria. Use a new disposable directory named `validation-demo` outside the curriculum tree. No external dataset, API or secrets are needed. The following setup and tests are for this illustrative repository only. After module 08 and introductory tests in module 09, follow the source files and run; build/install verification is the module 22 extension. The implementation is supplied for guided practice, not the independent task in section 7.

### 5.1 Example source files (create these in the disposable directory)

`src/validation_demo/__init__.py`:

```python
__version__ = "0.1.0"


def require_quantity(value: object) -> int:
    """Return an integer quantity in the inclusive range 1 through 100."""
    if type(value) is not int:
        raise TypeError("quantity must be an integer")
    if not 1 <= value <= 100:
        raise ValueError("quantity must be between 1 and 100")
    return value
```

The contract deliberately accepts only the built-in `int`, excluding `bool` and integer subclasses. Python's `bool` is a subclass of `int`, so `isinstance(True, int)` would not satisfy this specific contract. This is a design choice, not a rule that all Python libraries must use exact type checks. The range is inclusive at both ends. Do not coerce strings or floats silently. The function has no I/O or mutable shared state.

`pyproject.toml` (packaging extension; use this exact configuration for the example):

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "validation-demo"
version = "0.1.0"
description = "Synthetic quantity validation learning example"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
```

`tests/test_validation.py`:

```python
import unittest

from validation_demo import require_quantity


class QuantityTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(require_quantity(42), 42)

    def test_boundaries(self):
        self.assertEqual(require_quantity(1), 1)
        self.assertEqual(require_quantity(100), 100)

    def test_out_of_range(self):
        for value in (0, -1, 101):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    require_quantity(value)

    def test_wrong_type(self):
        for value in (True, False, 1.0, "1", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    require_quantity(value)
```

For beginners, manually predict the outputs for 1, 42, 100, 0, 101, `True` and `"1"` before running. Trace the first condition: it rejects non-integers before attempting the range comparison. For an integer, the second condition rejects anything outside the inclusive range. If neither guard raises, the original integer is returned. Later, the automated suite checks these independently specified cases using standard-library `unittest`. It contains four test methods; subtests are multiple observations within a method, not separate discovered methods. The project name `validation-demo` (distribution metadata) and import name `validation_demo` (Python module) need not be identical strings.

### 5.2 Completed sample README (copy the outer block contents into the demo's README.md)

This is a populated example of the comprehensive profile at a small scope. Expected outputs are specified in advance. The verification state refers only to the author-side synthetic example, not to your own execution or the real curriculum project. Run the commands yourself and create your own completion record.

````markdown
# Validation Demo

A local library that checks synthetic inventory quantities before an application accepts them. Version 0.1.0; learning demonstration only. No network, persistence or external services.

## 1. Problem, context and objectives

An inventory application must not accept malformed or out-of-range quantities. This library returns a valid built-in integer unchanged or raises a documented exception. It does not manage stock, enforce authorization, or process actual inventory. Learning context: functions, exceptions, modules, introductory testing, and later packaging. Prerequisites: Python expressions, conditionals, functions and terminal navigation; imports and test framework for automated checks; package engineering for the build extension.

## 2. Requirements and constraints

| ID | Required behavior | Test |
|---|---|---|
| VD-R01 | Built-in integers 1 through 100 inclusive return unchanged. | test_normal, test_boundaries |
| VD-R02 | Built-in integers outside that range raise ValueError. | test_out_of_range |
| VD-R03 | Other types, including bool, raise TypeError. | test_wrong_type |
| VD-R04 | The installed wheel exposes the same public function and version. | clean environment import and regression suite (packaging extension) |

Quality constraints: no external runtime dependency; deterministic behavior for the defined inputs; no I/O in the validation function. No latency or throughput claim. IDs are scoped to this demonstration; they are not official curriculum project IDs.

## 3. Technology and compatibility

Python 3.13 declared (>=3.13,<3.14). Author-side tested with CPython 3.13.5 on Linux. Other OSes, architectures and Python patches are not verified. Standard library only at runtime and for tests. Build extension: approved setuptools 82.0.1; pip 25.1.1 used by the author. A wheel is built using a prepared build environment, not downloaded from a public project index. No extra test packages needed.

## 4. Source setup and local run

Open a terminal in the root of the newly created `validation-demo` directory (containing `pyproject.toml`, `src/` and `tests/`). Use the verified Python 3.13 interpreter; the following is a POSIX-shell example. If Python is named differently on your system, substitute its verified executable for `python` in the environment creation command.

```bash
python --version
python -m venv .venv
.venv/bin/python --version
PYTHONPATH=src .venv/bin/python -c "from validation_demo import require_quantity; print(require_quantity(42))"
```

Expected output of the last command:

```text
42
```

This source-only run deliberately supplies the local `src` import path for one process; it does not install the package. Do not set a global PYTHONPATH. The environment needs no third-party installs. If you use Windows PowerShell, the equivalent pattern is shown below for reference but was not tested by the author; use a fresh shell and replace `py` if the launcher is not installed.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
$env:PYTHONPATH = 'src'
try {
    .\.venv\Scripts\python.exe -c "from validation_demo import require_quantity; print(require_quantity(42))"
} finally {
    Remove-Item Env:PYTHONPATH
}
```

If PYTHONPATH is already set, use a disposable shell instead of modifying an existing setup; exit that shell afterward. The PowerShell example clears the variable set by this demonstration only; it assumes no pre-existing PYTHONPATH in that shell.

## 5. Configuration and safety

No environment variables are required by the library, no .env loader and no credentials. The source-only invocation uses a temporary import path as described above. Only synthetic numeric values; no external data, database or paid services. Create environments in this disposable workspace, not a system installation. Exclude generated .venv, .verify-venv, dist, build and cache artifacts from version control. Inspect commands before execution.

## 6. Interfaces and examples

`require_quantity(value)` returns the same built-in int if 1 <= value <= 100. Invalid integer range raises ValueError; wrong type raises TypeError. No stdout, files or side effects are produced by the function itself. The example caller prints the returned value. An unhandled exception in that caller would cause a failed process; a real application should handle the documented exceptions as appropriate.

| Input | Expected return or error |
|---|---|
| 42 | 42 |
| 1 | 1 |
| 100 | 100 |
| 0 or 101 | ValueError |
| True, 1.0, "1" or None | TypeError |

Try a safe invalid call from the project root:

```bash
PYTHONPATH=src .venv/bin/python -c "from validation_demo import require_quantity; require_quantity(0)"
```

Expected: nonzero exit status and ValueError with message `quantity must be between 1 and 100`. Traceback paths depend on the environment. This failure is intentional; do not suppress it or claim it is a successful normal run.

## 7. Architecture and repository structure

```text
validation-demo/
├── README.md
├── pyproject.toml
├── src/
│   └── validation_demo/
│       └── __init__.py
└── tests/
    └── test_validation.py
```

Caller -> require_quantity -> type guard -> range guard -> value or exception. The module owns the public function and version; tests own independent expected values. pyproject.toml describes the distribution and build backend. The design rejects invalid inputs rather than silently converting them; it trades convenience for a narrow explicit contract. No separate ADR is required for this tiny demonstration; a public API change in a real library may warrant one. Generated environment/build folders are intentionally not source entries.

## 8. Tests and verification

From the project root, after the source setup:

```bash
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -v
```

Expect four discovered methods, all passing, with no skipped tests. Review the reported test count and result, not just exit status. The source test validates behavior but does not prove the wheel is correctly packaged.

### Packaging extension — build and verify an installed artifact (after module 22)

Use a separate, trusted build environment with CPython 3.13, pip 25.1.1 and the approved setuptools 82.0.1 already installed. Obtain these tools from a trusted source under the project dependency policy; an offline environment must have the approved distributions available. The command `python` in the following build step must refer to that prepared build environment, not the runtime .venv above. Inspect the tools first:

```bash
python -m pip --version
python -c "from importlib.metadata import version; print(version('setuptools'))"
python -m pip wheel --no-deps --no-build-isolation --no-index --wheel-dir dist .
```

`--no-build-isolation` means you are responsible for the prepared build dependencies; `--no-index` avoids consulting package indexes for this local procedure, and `--no-deps` omits runtime dependency resolution (none are needed). Run only trusted local build code. For this metadata, expect `dist/validation_demo-0.1.0-py3-none-any.whl`. Record its SHA-256 and the build tool versions. The wheel's compatibility tag does not override the declared Python requirement. Do not assume repeated builds are byte-identical.

Create a fresh verification environment and install the specific artifact, not the source directory. Run these commands from the project root in a fresh POSIX shell without PYTHONPATH set. Use the same verified Python 3.13 interpreter. No network or extra runtime dependencies are required for these steps.

```bash
python -m venv .verify-venv
.verify-venv/bin/python -m pip install --no-index --no-deps dist/validation_demo-0.1.0-py3-none-any.whl
.verify-venv/bin/python -m pip check
```

Then from the root move into the tests directory to avoid relying on the repository root or src path for imports. `-I` runs Python in isolated mode, ignoring PYTHONPATH and user site-packages and excluding the current directory from the default module search path; unittest discovery explicitly uses the test directory. It is not an OS sandbox.

```bash
cd tests
../.verify-venv/bin/python -I -c "import validation_demo; print(validation_demo.__version__); print(validation_demo.__file__); print(validation_demo.require_quantity(42))"
../.verify-venv/bin/python -I -m unittest discover -s . -v
cd ..
```

Expected version 0.1.0, module path inside .verify-venv's installed site-packages (not src), result 42, four passing test methods, and no dependency conflicts. Compare the actual import origin and test results; do not assert that a successful import alone proves all behavior. No publication or deployment is needed.

Author-side example status: source and wheel runs verified in one Linux/CPython 3.13.5 environment; no claim of Windows support, peer approval or learner mastery. Record your own commands, actual results, version and artifact identity using the completion evidence template. If any check is not run, mark it accordingly.

## 9. Troubleshooting and recovery

| Symptom | Diagnostic and remedy | Verify |
|---|---|---|
| ModuleNotFoundError | Check interpreter and cwd. Source run needs the one-command PYTHONPATH=src; wheel run needs the installed wheel. | Import origin and sample output match the intended mode. |
| ValueError | Check whether a supplied int is outside 1..100; do not change the range just to pass a test. | Retry valid and invalid cases. |
| TypeError | Check built-in type, not just printed representation; do not silently coerce. | Test True and an actual int separately. |
| Zero tests discovered | Check tests directory, filename and invocation. | Four expected methods run. |
| Build tool/version unavailable | Stop and obtain the authorized build environment. Do not install arbitrary replacements. | Build and artifact installation checks pass. |

No service recovery, persistence, or rollback needed for this pure function. Delete only your own disposable demo environments after preserving sanitized evidence; use normal file management tools. There are no cloud resources to tear down.

## 10. Security, data and resources

The sample validates type and bounds for one narrow domain; it is not a general security validator. No external data, credentials, network, or paid resources. Use synthetic inputs. Source validation uses a constant number of comparisons for the defined bounded accepted domain; no performance benchmark has been conducted. Runtime memory and timing claims outside this domain remain unverified. Build tools are a separate trust boundary. No formal security audit is claimed.

## 11. Deliverables, limitations and acceptance

Deliverables: README, source module, metadata, four test methods; wheel and install verification for the packaging extension. Acceptance for the demo: VD-R01–R03 verified by source tests, VD-R04 by the installed-wheel checks when the extension is attempted; record actual source/artifact identity, failures and review status. This is not the full validation-library project, does not support coercion or arbitrary numeric types, and has no decorator, CI or integration with a real inventory system. No independent peer sign-off. Learner acceptance remains Not run until independently demonstrated under applicable curriculum rules.

## 12. Learning and maintenance

Explain the two guards, predict boundary and wrong-type outcomes, describe source vs installed import origin, and modify a new rule independently without weakening the tests. Record the actual exercise and verification separately. Update this README and tests together if the public interface changes. Maintainer: learner for the local copy. Sample is for curriculum practice; no separate public license or contribution policy has been selected. Do not imply broader redistribution rights without checking applicable permissions.
````

### 5.3 Guided practice: reproduce and diagnose

Create the three source files exactly as shown and instantiate the sample README in a disposable folder. Follow its source quick start, compare the output with the contract, and execute the intentional failure. Explain why an invalid input is an expected negative test, not a defect in the validator. Run the test suite and record what actually ran. After packaging prerequisites, use a prepared build environment and perform the isolated wheel installation. Verify the imported file resides under the verification environment, not `src/`. If the environment lacks the approved build tooling, mark the packaging extension Blocked; do not substitute an arbitrary install. The sample documentation is verified only in the stated environment; you must reproduce it yourself. Record your own evidence, not the author's results.

A useful documentation failure drill: in the disposable source workspace, run the same import command without the temporary `PYTHONPATH=src` using the uninstalled `.venv`. It should fail to import in a clean environment without an independently installed package. Confirm the interpreter and path before correcting the command. Then follow the documented source quick start again. If your observed behavior differs, investigate existing installations or environment settings; do not fabricate the expected failure. Do not modify the original project or the protected tests. For the installed-wheel path, the absence of source-path configuration is intentional and should not be 'fixed' by adding `src`.

## 6. Application throughout the Python curriculum

Use [the stage shared folder index](README.md) and the stage overview's `SC01-Learning-Planning-Prerequisites-and-Progress/` and `SC02-Engineering-Verification-Sources-and-Completion/` policies for actual sequencing, source records and gates. The following mapping indicates intended applications inferred from the original tree and supplied roadmap; not every module requires a standalone application README.

| Original Stage 1 category | README emphasis |
|---|---|
| `C01-Programming and Computational Thinking Foundations/` | Input/output, simple commands, predicted results, trace and independent problem solving. |
| `C02-Practical Python and Data Processing/` | File paths, formats, configuration, synthetic fixtures, CLI commands, error handling, safe I/O. |
| `C03-Object-Oriented and Advanced Python Programming/` | Object contracts, interfaces, invariants, component responsibilities and import examples. |
| `C04-Software Design, Architecture and Package Engineering/` | Architecture boundaries, ADRs, dependency metadata, installed artifact verification. |
| `C05-Software Quality, Security and Production Engineering/` | Tests, review, secure configuration, evidence, runbooks, release and recovery limitations. |
| `C06-Concurrency, Parallelism and Performance Engineering/` | Workload, parallelism limits, cancellation, timeouts, reproducible profiling and cleanup. |
| `C07-Advanced Python Language and Runtime Engineering/` | Runtime/version-specific semantics, resource behavior and explicit compatibility constraints. |

All ten stage projects live under `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/Projects/`. Use their existing README and supporting records, not new entries in the shared standards folder. The focus below is a suggested application, subject to the actual brief and acceptance criteria.

| Original repository | What its README should make reproducible |
|---|---|
| `01-personal-expense-ledger-cli/` | Local setup, exact amount units, synthetic transactions, CLI commands, storage and malformed-input tests; link `architecture-and-decisions.md`. |
| `02-log-investigation-and-reliability-cli/` | Synthetic logs, formats and filters, output examples, malformed lines, redaction and troubleshooting. |
| `03-data-quality-and-transformation-pipeline/` | Source/target schema, `data-contract.md`, `config.toml`, repeat-run behavior, invalid data, `runbook.md`. |
| `04-rule-based-risk-review-engine/` | Rule configuration, precedence, threshold boundaries, golden fixtures and failure handling; no claim of real regulatory or financial model validation. |
| `05-inventory-management-system/` | Entity and repository boundaries, input constraints, persistence behavior, state changes, rollback or recovery only if implemented. |
| `06-reusable-python-validation-library/` | `pyproject.toml`, public imports, documented exceptions, source and installed-package tests, CI evidence if actually run. |
| `07-concurrent-api-data-collector/` | Local mock setup, timeouts, retries and cancellation, bounded concurrency, partial failures and cleanup; live requests only with permission. |
| `08-streaming-log-processing-toolkit/` | Synthetic log generation/format, input-size assumptions, iterator behavior, bounded memory, comparable benchmark conditions and failure cases. |
| `09-plugin-based-task-execution-engine/` | Trusted plugin registration, configuration, rejected/unknown plugin behavior, version compatibility and execution boundaries. |
| `10-production-python-application/` | Actual entry points, test/benchmark evidence, `runbook.md`, `release-checklist.md`, `security-review.md`, recovery drill and residual limitations. |

The same documentation discipline transfers to data engineering (data contracts and repeatable transformations), backend engineering (API contracts and error codes), DevOps (installation, rollout and recovery), ML/MLOps (dataset/model versions, evaluation and reproducibility), AI infrastructure (hardware, capacity and measured resource/cost constraints) and AI engineering (provider versions, configuration, evaluation and trust boundaries). Later roadmaps own the specialist detail. Do not add model serving, cloud infrastructure or distributed systems to a simple Python project merely to demonstrate breadth.

## 7. Independent practice, review and mastery

### 7.1 Independent task (no complete solution)

Create a separate small library or CLI that classifies a synthetic job's priority using an input integer from 1 through 10 inclusive. Define a rule that assigns `NORMAL` to 1–6 and `URGENT` to 7–10; reject values outside the range and non-integers (including booleans). Decide and document the exact interface and failure contract (return/exception for a library or stdout/stderr and exit status for a CLI). For a CLI, arguments arrive as text: define the permitted decimal text grammar, parse it explicitly, reject malformed text, and test the domain function separately for wrong Python types such as bool. Do not conflate an accepted textual command argument with acceptance of arbitrary Python strings by the domain function. Write the project README before implementation, including the actual required project files, prerequisites, input/output, scope, synthetic fixture and expected checks. For example, expected classifications at 1, 6, 7 and 10 are fixed by the specification; 0, 11 and wrong types must be rejected under your declared failure contract. Do not borrow the worked library as a complete implementation. Design your own implementation and tests, then follow your README in a fresh environment. The solution is intentionally not supplied.

Next, change the boundary to 8 in a new revision (only after updating the stated requirement); identify affected documentation, tests and code. Predict what should happen to 7 and 8. Retain the prior version and its observed evidence; re-run unchanged checks and new cases. Explain the design and change without AI assistance. A peer may attempt your README, or you may self-reproduce it from a clean copy and disclose that no peer was available. Do not claim independent peer verification based on your own rerun. If AI assisted your initial work, disclose it and independently implement or modify the changed rule and explain each relevant line.

### 7.2 Mastery questions and acceptance self-check

- Why is a README different from a project brief, ADR, test plan and runbook? When should it link rather than copy them?
- What is the difference between `requires-python`, an installed interpreter version and verified compatibility? Why is a virtual environment not a security boundary?
- What can an editable install verify, and what does it fail to verify about a built wheel? How can import origin expose a misleading source-tree test?
- Why is a dependency declaration not necessarily a resolved environment? Why is installing a package suggested by AI without verification unsafe?
- If a documented command runs but collects zero tests, what evidence is missing? How would you diagnose it?
- How do you prevent accidental disclosure of credentials and sensitive fixtures through README examples, configuration or logs?
- What evidence is needed before saying a performance improvement is real, or a recovery procedure works?

Use the following proposed diagnostic for this shared guide; the governing module/project gates override it. For each applicable check record Pass, Fail, Not run, Blocked or justified N/A, and link evidence. A required failure or missing evidence prevents completion; additional optional polish cannot compensate.

| Mastery check | Observable evidence |
|---|---|
| Scope and contracts | Reader can identify problem, non-goals, requirements, valid/invalid inputs and expected outputs. |
| Setup | Fresh environment instructions reproduce the documented behavior without hidden editor state. |
| Negative path | At least one relevant failure and correction are observed and documented; regression cases retained. |
| Testing | Intended cases actually execute; counts and actual outcomes match evidence; no unsupported claims. |
| Safety and quality | Appropriate review and security checks, synthetic/authorized data, bounded resources, no exposed credentials. |
| Architecture and maintenance | Component responsibilities, significant decisions and changed interfaces are understandable; real links resolve. |
| Independent competency | Learner explains and implements a new variation without AI or copied solution; actual evidence recorded. |
| Acceptance and limitations | Applicable gate, missing checks, review ownership, environment constraints and learning gaps remain explicit. |

If a check fails, identify the defect or gap, correct the affected instructions/code/skill, retain the initial observation, repeat the relevant tests and update the completion evidence. Do not approve the project based on the README's appearance. Revisit the README after the next project and after packaging, security and operations lessons. A document that another person can use safely is a practical engineering achievement, not just a writing exercise.

## 8. Common mistakes and maintenance

| Mistake | Better practice |
|---|---|
| Starting with tool names rather than a problem | State who needs the system, what it does and measurable behavior. |
| Copying commands that do not match the repo | Execute them from the specified directory in a clean environment; fix the instructions. |
| Claiming support on all Python versions/OSes | Distinguish declared compatibility from tested configurations; record limitations. |
| Installing packages globally or assuming `venv` is a sandbox | Select a verified environment and separate OS-level safety controls. |
| Treating `pyproject.toml` as a lockfile | Record the relevant resolved environment/artifact and build procedure. |
| Testing an installed package with source imports shadowing it | Use an isolated fresh install and verify the actual import origin. |
| Hardcoding credentials or printing configuration wholesale | Use placeholders, appropriate secret handling, sanitized errors and evidence. |
| Linking fictional files or describing planned features as implemented | Inspect the repository; label planned items and missing required records. |
| Claiming production readiness based on a local demo | Describe actual scope, tested behavior, limitations and the applicable acceptance status. |
| Maintaining an outdated quick start | Review documentation in each interface/configuration change and rerun affected commands. |
| Copying a guided README as proof of mastery | Independently write and verify a README for a different problem; explain changes. |

Maintain the shared template's version independently from instantiated project READMEs. Use actual project version or content identifiers for evidence. If a required stage policy or template changes, record what changed, identify affected documents and repeat applicable checks; do not silently modify frozen curriculum files. Prioritize correctness and safe reproducibility over decorative formatting. The best README is the smallest one that allows the intended reader to understand, run, verify and maintain the software within its actual scope.
