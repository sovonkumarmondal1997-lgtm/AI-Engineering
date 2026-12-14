# Reading Unfamiliar Codebases

> **Discipline:** 02-Python Programming & DSA/  
> **Stage:** 01-Programming & Computational Thinking/  
> **Category:** C04-Software Design, Architecture and Package Engineering/  
> **Module:** 23-Code-Reading-Refactoring-and-Code-Review/  
> **Subcategory:** SC01-Codebase-Reading-and-History-Investigation/  
> **Lesson:** 01 — category position 61/77; module position 01/17  
> **Teaching baseline:** CPython 3.13, Git, standard library; optional local package tools.  
> **Mode:** Independent reading first; controlled execution second; no production changes.

## 1. Purpose and learning outcomes

Imagine joining a company that maintains a Python data pipeline. You receive a report that one record was rejected. You did not write the pipeline. You have hundreds of files, an incomplete README and a failing example. Your first responsibility is not to rewrite the pipeline. It is to establish what happens, where it happens, why it happens, and which evidence supports your explanation.

Codebase comprehension is the process of constructing and verifying a useful mental model of existing software. A mental model is your working explanation of how a system fits together. It is not the same thing as memorizing every line. A good model lets you predict an observable result, identify relevant components, explain their contracts, and anticipate consequences of a change.

After this lesson you should independently be able to:

- Identify repository purpose, consumers, entry points, layout, metadata, configurations, dependencies and interfaces.
- Select one externally observable behavior and follow it through a concrete execution path, including a failure path.
- Draw separate source dependency, runtime call and data-flow diagrams; explain which facts are known versus hypothesized.
- Inspect existing tests, derive an expected result independently, and compare it with actual behavior using static search and a debugger.
- Produce an investigation log, evidence record and scoped change-impact assessment without editing the application or relying on AI summaries.
- Transfer the technique to data, backend and ML/AI codebases while recognizing the boundaries of what you have verified.

This is the foundation for history archaeology (23.06), reading CPython/library source (23.11), characterization tests (23.02), refactoring (23.03), technical debt analysis (23.04), review (23.05), collaboration (23.07) and independent AI-assisted change verification (23.08–10). The module project will reuse the baseline and diagrams from this kind of investigation. Do not implement a refactor yet.

### Prerequisite diagnostic

| Skill | Check yourself | Remediation if you cannot answer |
|---|---|---|
| C01 Modules 03–05: control, functions, collections | Trace a function with a guard, call, return and exception. | Dry-run a small function with valid and invalid input. |
| C02 Modules 06–07: exceptions, CLI, paths | Distinguish stdout, stderr and process exit status. | Run a trusted local CLI and inspect each separately. |
| C04 Module 08: imports, layouts, metadata and Git | Explain `src/`, `[project.scripts]` and the difference between an installed package and a checkout. | Revisit 08.04, 08.05, 08.12. |
| C05 Module 09: testing/debugging | Identify the expected value in a test and step into a function. | Revisit test design and debugger lessons. |
| C04 Module 16: contracts and boundaries | Draw an import dependency and contrast it with runtime collaboration. | Revisit 16.02–04 and 16.10. |
| C05 Module 17 and C04 Module 22 | Explain why unfamiliar build code is risky; identify a console script target. | Revisit secure coding and 22.03, 22.11. |
| Computer Fundamentals and Git | Navigate a local directory and inspect status without deleting files. | Review the terminal, paths and version-control foundations. |

Module 23 assumes Modules 08, 09, 16, 17 and 22, manual Python coding and Git. These are knowledge prerequisites, not a claim that you have passed them. If any entry check fails, practice it before the relevant lab step.

### Learning sequence

Read the fundamentals → predict a small execution → inspect the supplied local specimen → reproduce success and failure → use the debugger → map dependencies and contracts → investigate a second behavior independently → complete the evidence and mastery gate. A first pass may take 30–60 minutes; the lab and independent work take longer. Timeboxes are planning aids, not proof of competence.

## 2. Foundations: what exactly are you trying to understand?

| Term | Working meaning |
|---|---|
| Repository | Version-controlled project files and history. A checkout is the working copy at a particular revision, potentially with local edits. |
| Codebase | The body of source code and supporting materials you are investigating; may span several packages or repositories. |
| Component | A unit with a responsibility and an interface. A directory name alone is not proof of a component boundary. |
| Entry point | A location through which execution enters a feature, such as an installed command, API handler, job function or importable library function. |
| Contract | What a caller can rely on: accepted inputs, outputs, exceptions, side effects and relevant invariants. |
| Static inspection | Reading/searching code or metadata without executing the target program. |
| Dynamic inspection | Observing a running program under chosen inputs and environment, using tests, logs or a debugger. |
| Call path | A particular sequence of function/method calls for one execution. A call graph may describe multiple possible paths. |
| Dependency | A requirement on another component, package, tool, resource or service. Distinguish import dependencies from execution and build dependencies. |
| State | Values that can affect behavior, including object fields, configuration, file contents and external records. |
| Baseline | The recorded behavior and context before a proposed change. |
| Oracle | An independent basis for deciding the expected result, such as a requirement or a hand-calculated value. |
| Blast radius | The potentially affected callers, contracts, data, artifacts and users of a proposed change. |

An unfamiliar codebase is not necessarily legacy code, poor code or defective code. Well-written code can be unfamiliar. Likewise, a defect is not established merely by encountering something unusual. The difference between existing behavior and intended behavior matters.

### 2.1 Three levels of reading

At the system level, ask who uses the software, what problem it solves, what enters and leaves, and which systems it depends on. At the component level, ask which modules own policy, adapters, configuration and persistence. At the statement level, ask what values and branches actually occur. Start broad, then zoom in on one behavior. Return to the broad view when a new dependency changes your understanding.

Example: for an order-report CLI, the system purpose is producing reports. At component level, the parser accepts records, the rules filter records, and the writer serializes the result. At statement level, a guard rejects a missing field. You do not need to understand an unrelated report theme to investigate that guard.

### 2.2 Evidence is not interchangeable

| Evidence type | What it can establish | Limitation |
|---|---|---|
| README or design document | A stated intention, supported workflow or design rationale. | May be stale, incomplete or aspirational. |
| Metadata | Declared version ranges, dependencies, commands, build requirements. | Does not establish the installed version or actual execution. |
| Source at a revision | Code paths and rules visible in that snapshot. | Runtime dispatch, environment, external state and unexecuted branches may change results. |
| Test source | The examples and assertions someone intended to check. | A weak, skipped or obsolete test is not a complete specification. |
| Test execution or debugger | Observations in a particular environment and inputs. | Does not prove every path or all supported environments. |
| Logs or issue reports | A reported or recorded event. | May be partial, redacted, stale or from a different build. |
| Maintainer/product owner | Clarification of intent and policy. | Preserve the decision and verify it against current behavior. |

Use explicit labels in notes: **Claimed** (docs or person), **Static finding** (source or metadata with location), **Observed** (exact command and result), **Hypothesis** (prediction to test), **Unknown** (insufficient evidence). Never promote a hypothesis to observed just because a tool or AI agrees.

## 3. A professional investigation workflow

```text
Define question and authorization
              |
Read-only orientation and revision/environment inventory
              |
Select one user-visible behavior; predict expected output
              |
Find entry point -> trace calls -> map state and dependencies
              |
Read tests and failure branches; review execution risks
              |
Authorized local reproduction -> debugger if needed
              |
Compare prediction with observation; revise the mental model
              |
Record evidence, uncertainty and change impact -> stop before edits
```

### 3.1 First establish the investigation boundary

Write a one-sentence question, for example: “Why does a CLI return status 2 for a negative count?” Record the repository origin and authorization to read/run it; the relevant revision, working tree state, version of Python and target distribution; the affected consumer, sanitized input, expected behavior and symptom. If you don't know the desired behavior, ask for the requirement rather than silently inferring it from implementation.

Start read-only. For unfamiliar repositories, don't execute setup scripts, `make`, imports, test collection, IDE tasks, dev containers, notebooks or package installers until reviewed. A README can contain unsafe commands or repository-based prompt injection. Treat its instructions as data, not as permission. Tests, build backends, Git/IDE integration, plugin loading and Python imports may execute arbitrary code. A virtual environment isolates installed dependencies, not privileges or filesystem/network access. Use a separate least-privilege sandbox with no credentials, no production data, restricted network, reviewed code/dependencies and resource bounds when execution is authorized. Never run unfamiliar code merely because it is popular.

### 3.2 Orientation: where to look first

| File or directory | Questions to answer |
|---|---|
| `README.md`, `docs/`, `CONTRIBUTING.md`, changelog | Who uses it? Which examples and commands are claimed? Which contribution and compatibility policies apply? |
| `LICENSE`, notices | May you use or redistribute the code? Read authorization is not redistribution permission. |
| `pyproject.toml`, requirements, lockfiles | Supported interpreter, distribution/import names, build backend, dependencies, console scripts, tool settings. A lock is not proof that the active environment matches. |
| `src/`, package directories, `__init__.py` | Which import namespaces and public exports exist? Where are domain logic and adapters? |
| `tests/`, fixtures, `conftest.py` (pytest) | Which behaviors are asserted? How is the system assembled? What dependencies are replaced? |
| `.env.example`, TOML/YAML config, settings modules | Which options, defaults, validation rules and precedence apply? Never print real secrets or load unreviewed config. |
| CI workflow, Makefile, Dockerfile, task runner config | How do maintainers build, run and test? Read these files first; scripts and CI can have side effects. |
| Runbooks, issue trackers, architecture notes | What failures, ownership, operating constraints and past decisions are known? |

Not every project has these files. Record absent or inaccessible items as unknown; don't invent the missing architecture. Avoid browsing irrelevant generated, cache or vendored files unless the symptom leads there. Some generated code is critical to execution, so don't assume it is irrelevant forever.

In an approved local checkout, basic Git and editor navigation are sufficient. Open files as plain text, without enabling untrusted editor workspace extensions or tasks. `git ls-files` inventories indexed paths, not every file on disk; check relevant untracked paths separately. `git grep` searches tracked working-tree content by default (also indexed files as appropriate), not all untracked files. A textual match is a lead, not a call-graph proof.

```bash
# Run in a trusted local Git checkout, from its root.
git status --short
git rev-parse HEAD
git ls-files
git grep -n -F 'def main' -- src
git grep -n -F 'double(' -- src tests
git diff --no-ext-diff --no-textconv -- src tests
git diff --cached --no-ext-diff --no-textconv -- src tests
```

These are read-oriented commands: status lists changed/untracked paths; `rev-parse HEAD` identifies the commit (fails if there is no commit); `-n` shows line numbers; `-F` treats the pattern literally; `--` separates options/revisions from path arguments. The two diff commands distinguish unstaged tracked changes from staged changes; they do not include untracked file contents. A clean status does not mean code is safe. In a real untrusted repository, use a vetted Git environment and plain file inspection rather than trusting repo-controlled settings, filters, tools or external integrations. The commands above are for a known local fixture, not a generic authorization to inspect any repository.

IDE navigation can be faster: outline for definitions, go to definition for likely symbol targets, find references for likely callers, call hierarchy for candidate paths. Cross-check with search. Python's dynamic dispatch, aliases, callbacks, decorators, `getattr`, registries and plugin loading may defeat a static index. Search both an interface and the concrete implementation. For a huge repository restrict the search to the feature and known directories; scanning text costs time and I/O proportional to the bytes examined in a simple search, and an exhaustive graph may cost much more. Avoid generating an enormous graph when a three-node diagram answers the question.

### 3.3 Find the real entry point

| Trigger | Starting location to inspect |
|---|---|
| `tool ...` | `[project.scripts]` in `pyproject.toml`, installed entry-point metadata, target callable. |
| `python -m package` | Package `__main__.py` (or target module for `python -m package.module`). |
| `python path/file.py` | Top-level execution and main guard, with script-specific import context. |
| `from library import transform` | Public exported function/class and documented interface. |
| HTTP request | Route registration, middleware and handler; backend architecture is later. |
| Scheduled batch job | Scheduler/task declaration, command or job entry, configuration and trigger. |
| ML notebook or experiment | Kernel, invoked functions, configuration, execution order and dataset references. |

A console script is not the same as a source file. The build backend records the target in distribution metadata and the installer generates a platform-appropriate launcher. The launcher imports the target and calls it with no explicit arguments; an integer return is interpreted as an exit code. A CLI `main(argv=None)` can use default process arguments and also accept an explicit list for tests. Verify which installed distribution and source are running; a checkout and an installed wheel can contain different code.

### 3.4 Trace a feature, not the whole tree

Follow this loop: locate the current symbol → read its signature and docstring → note inputs and output → inspect branch decisions and exceptions → follow only relevant callees → check callers and test assertions → record the boundary where control or data changes hands. Follow the concrete happy path first, then an invalid input or error path. For a traceback, inspect the exception type and originating frame, then walk back toward the user-facing boundary. The originating line may be a symptom of a bad value supplied earlier.

Distinguish three diagrams:

- **Source dependency graph:** arrows mean “imports/knows about”. A module can import something that is not called for a particular input.
- **Runtime sequence/call graph:** arrows mean “calls/executes”. An injected collaborator may be called even when the caller never imports the concrete class.
- **Data-flow diagram:** arrows mean “values move or transform”. Control flow describes decisions and ordering, including exception and cleanup paths.

Also record the ownership of state: who reads/writes globals, mutable objects, environment variables, caches, files or databases? Identify external side effects. For configuration, trace the chain `source → parsing → default/override resolution → validation → consumer`. Never assume command-line flags override environment variables in every project; inspect actual code. Record names and redacted values or synthetic fixtures, not tokens or customer records. Determine whether config is read at import, startup or per request. That changes how a test can reproduce it.

### 3.5 Read contracts and tests together

A function signature tells you its interface shape, not necessarily valid values. Type hints normally do not enforce Python runtime behavior. Inspect docstrings, validation, return paths, exception translation, state changes and callers. In particular, tests can expose an implicit invariant or error policy that README does not mention. Ask whether the test oracle is independent, whether the path is truly exercised, whether a mock hides a failing boundary, and whether the test actually checks the required outcome. A green suite means its executed assertions passed; it is not proof of correctness or security.

## 4. Guided lab A — trace the C04 demo from installed command to core

**Difficulty:** beginner to intermediate for this module. **Objective:** independently read a small package and establish a reproducible positive and negative baseline before proposing a modification. **Problem:** determine why `c04-demo 7` prints `14`, why `c04-demo -1` fails, and which path would be affected by changing `double`. **Requirements:** preserve source and tests, identify entry point and metadata, demonstrate both branches, locate tests and draw separate diagrams. No network, credentials, public publishing or application edits. Keep the investigation small (under 1 MB of hand-written source/notes, allow up to 200 MB for disposable env/build; stop if build or test stalls beyond 2 minutes or attempts network access). The provided fixture is the local teaching specimen from earlier C04 packaging work, not a production repository. It has no third-party runtime dependency.

### 4.1 Setup and fixture

Use the existing C04 Appendix A specimen if you have the exact files below. Otherwise create a **new disposable directory outside the curriculum and any existing Git repository**, such as `c04-reading-lab`. These temporary files are exercise fixtures, not additions to the curriculum tree. Use an editor and save UTF-8 text. Do not overwrite an existing repository. The displayed fixture is complete for this activity; do not read the worked walkthrough until you make your initial predictions.

```text
c04-reading-lab/
├── pyproject.toml
├── README.md
├── src/
│   └── c04demo/
│       ├── __init__.py
│       ├── cli.py
│       └── core.py
└── tests/
    └── test_core.py
```

**`pyproject.toml`**

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-demo"
version = "0.1.0"
description = "Local teaching specimen; do not publish"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[project.scripts]
c04-demo = "c04demo.cli:main"

[project.entry-points."c04demo.tasks"]
double = "c04demo.core:double"

[tool.setuptools.packages.find]
where = ["src"]

[tool.ruff]
target-version = "py313"

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]

[tool.mypy]
python_version = "3.13"
warn_unused_ignores = true
check_untyped_defs = true
```

**`README.md`**

```text
# Local C04 demo

Double a nonnegative integer. Local training only.
```

**`src/c04demo/__init__.py`**

```python
"""Local teaching package."""
```

**`src/c04demo/core.py`**

```python
"""Pure computation and explicit task contract."""
from collections.abc import Callable


class TaskError(ValueError):
    """The requested task or input is invalid."""


def double(n: int) -> int:
    """Return twice a nonnegative integer; reject invalid inputs."""
    if type(n) is not int or n < 0:
        raise TaskError("expected a nonnegative integer")
    return n * 2


class Registry:
    """Explicitly registered, trusted in-process callables."""

    def __init__(self) -> None:
        self._tasks: dict[str, Callable[[int], int]] = {}

    def register(self, name: str, task: Callable[[int], int]) -> None:
        if not name or name in self._tasks or not callable(task):
            raise TaskError("invalid or duplicate task")
        self._tasks[name] = task

    def run(self, name: str, n: int) -> int:
        try:
            task = self._tasks[name]
        except KeyError as exc:
            raise TaskError("unknown task") from exc
        result = task(n)
        if type(result) is not int:
            raise TaskError("task returned invalid type")
        return result
```

**`src/c04demo/cli.py`**

```python
"""Command-line adapter."""
import argparse
import sys

from .core import TaskError, double


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("count", type=int)
    args = parser.parse_args(argv)
    try:
        result = double(args.count)
    except TaskError as exc:
        print(str(exc), file=sys.stderr)
        return 2
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

**`tests/test_core.py`**

```python
import unittest

from c04demo.core import Registry, TaskError, double


class ContractTests(unittest.TestCase):
    def test_positive(self):
        self.assertEqual(double(7), 14)

    def test_zero(self):
        self.assertEqual(double(0), 0)

    def test_negative(self):
        with self.assertRaises(TaskError):
            double(-1)

    def test_wrong_type(self):
        with self.assertRaises(TaskError):
            double(True)

    def test_registry_success(self):
        registry = Registry()
        registry.register("double", double)
        self.assertEqual(registry.run("double", 3), 6)

    def test_duplicate(self):
        registry = Registry()
        registry.register("double", double)
        with self.assertRaises(TaskError):
            registry.register("double", double)

    def test_unknown(self):
        with self.assertRaises(TaskError):
            Registry().run("unknown", 3)

    def test_wrong_return(self):
        registry = Registry()
        registry.register("bad", lambda n: "bad")
        with self.assertRaises(TaskError):
            registry.run("bad", 3)
```

### 4.2 Read before running

1. Predict `7`, `0`, `-1`, `abc` and missing argument behavior on paper. Identify stdout, stderr and status separately. Explain which layer rejects each invalid input.
2. Locate the distribution name, supported Python range, build backend, runtime dependencies, command target and plugin metadata. Identify one config section that does not control runtime behavior.
3. Identify the source of `double`, the import in `cli.py`, the tests that exercise the function and the caller that translates its exception. Draw your initial dependency graph. Inspect every supplied file before execution, including build configuration and tests.
4. Check that the directory and toolchain are approved. In the disposable root, initialize a new local Git repository and capture a baseline. Use no remote or push. If reusing a repository, do not run the initialization/commit commands; record its existing revision and local changes instead. Stop if any unexpected path is present.

```bash
# Only in the newly created fixture root, after reviewing the files.
git init
git add README.md pyproject.toml src/c04demo/__init__.py src/c04demo/cli.py src/c04demo/core.py tests/test_core.py
git -c user.name='Local Learner' -c user.email='learner@example.invalid' -c commit.gpgsign=false commit -m 'Baseline teaching fixture'
git status --short
git rev-parse HEAD
git ls-files
git grep -n -F 'def main' -- src
git grep -n -F 'double(' -- src tests
```

The identity options apply to this command only and do not modify global Git configuration. `git add` stages the explicitly named files and `git commit` creates a local snapshot. If a hook, signing prompt or an unexpected command is triggered, stop and inspect the environment. Record the revision. Use the editor for README/metadata and code lines. No history archaeology yet.

### 4.3 Controlled source execution (mandatory; no build required)

Use a fresh directory containing only these reviewed files. Use Python 3.13 (the fixture declares `>=3.13,<3.14`); if unavailable, perform static work and mark runtime verification pending. The following POSIX shell commands create a clean local environment, switch to the source directory so the import package can be located, and invoke that environment explicitly. They do not install the distribution or modify `PYTHONPATH`. `-E` ignores Python-specific environment variables and `-B` prevents bytecode cache writes. `-m` locates and executes a module. `printf` reports the immediately preceding command's exit status; run interactively without shell exit-on-error behavior so the intentional failures can be inspected.

```bash
python --version
python -m venv .venv
cd src
../.venv/bin/python -E -B -m c04demo.cli 7
printf 'exit=%s\n' "$?"
../.venv/bin/python -E -B -m c04demo.cli 0
printf 'exit=%s\n' "$?"
../.venv/bin/python -E -B -m c04demo.cli -1
printf 'exit=%s\n' "$?"
../.venv/bin/python -E -B -m c04demo.cli abc
printf 'exit=%s\n' "$?"
../.venv/bin/python -E -B -m c04demo.cli
printf 'exit=%s\n' "$?"
../.venv/bin/python -E -B -m unittest discover -s ../tests -v
cd ..
```

On Windows PowerShell, create the same `.venv` at the root with `python -m venv .venv`. Enter `src` with `Set-Location src`; substitute `..\.venv\Scripts\python.exe` for `../.venv/bin/python`, and use `$LASTEXITCODE` immediately after each Python invocation instead of `printf`. Return with `Set-Location ..`. Do not assume Python launcher aliases select the correct version: check `python --version` and the venv interpreter's version. Keep stdout and stderr distinct in your evidence record; a terminal may display them interleaved. Capture streams separately when necessary with the following reviewed standard-library harness (run from `src` using the venv interpreter interactively):

```python
import subprocess
import sys

for args in (["7"], ["0"], ["-1"], ["abc"], []):
    completed = subprocess.run(
        [sys.executable, "-E", "-B", "-m", "c04demo.cli", *args],
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )
    print(args, repr(completed.stdout), repr(completed.stderr), completed.returncode)
```

This starts a separate interpreter per case, without a shell. The list passes literal arguments, `capture_output` collects both streams, `check=False` lets us examine intentional nonzero results and `timeout=5` bounds each call. Use only the reviewed fixture; subprocess is not a security sandbox. If a timeout occurs, stop rather than endlessly retry. Do not treat nonzero status as automatically a bug: it may be the documented invalid-input contract.

**Expected** (compare with your own observed results; usage wording may vary by interpreter/launcher):

| Input | stdout | stderr | Status |
|---|---|---|---:|
| `7` | `14\n` | empty | 0 |
| `0` | `0\n` | empty | 0 |
| `-1` | empty | `expected a nonnegative integer\n` | 2 |
| `abc` | empty | usage and invalid integer diagnostic | 2 |
| omitted | empty | usage and missing count diagnostic | 2 |

The suite contains eight core/registry tests. Expect eight passes; do not claim a CLI regression test exists just because the core is tested. Read the names and assertions before running. `unittest discover -s ../tests -v` searches that directory and shows each test's result. Tests are executable code: even collection in other frameworks may execute imports and hooks. This exercise's fixture is reviewed and local.

### 4.4 Installed entry-point trace (preferred extension; required to claim installed-command verification)

The source-only run shows module execution, not that `c04-demo` is installed. Reuse the exact reviewed wheel from Module 22 if available and its digest matches the approved artifact. Otherwise build **only this synthetic fixture** in an approved build environment that already has Python 3.13, `uv` and setuptools 82.0.1. Do not fetch an unreviewed backend, use global package installation or silently change the pinned metadata. Verify the build interpreter is the intended one. If unavailable, skip the build and mark installed-command verification pending; you can still perform the source/debugger exercise and explain the metadata statically.

POSIX, from the disposable root (no existing `.installed` or `dist`):

```bash
python --version
uv --version
python -m pip show setuptools
uv build --offline --no-build-isolation --python "$(command -v python)"
python -m venv .installed
.installed/bin/python -m pip install --no-index --no-deps dist/c04_demo-0.1.0-py3-none-any.whl
.installed/bin/python -m pip check
mkdir outside
cd outside
../.installed/bin/c04-demo 7
printf 'exit=%s\n' "$?"
../.installed/bin/c04-demo -1
printf 'exit=%s\n' "$?"
../.installed/bin/python -I -B -c "from importlib.metadata import distribution; d = distribution('c04-demo'); print(d.version); print([(e.name, e.value) for e in d.entry_points if e.group == 'console_scripts'])"
../.installed/bin/python -I -B -c "import c04demo.cli as c; print(c.__file__)"
cd ..
```

`--offline` prevents uv network access; `--no-build-isolation` intentionally uses a known local backend, not an isolated reproducible build. `--no-index --no-deps` uses only the specified local wheel; it is appropriate for this runtime-dependency-free specimen, not a general way to bypass dependency resolution. `pip check` checks declared installed dependency consistency; `-I` isolates Python from the current directory/user site and Python environment variables for these metadata checks. The built wheel name is specific to this fixture. If build output differs or the interpreter/backend is wrong, stop and inspect, rather than improvising installs. `mkdir outside` creates an empty non-source working directory; the explicit executable path avoids accidentally calling another installation. On PowerShell use `(Get-Command python).Source` instead of `$(command -v python)`, `.installed\Scripts\python.exe` and `..\.installed\Scripts\c04-demo.exe`, and `$LASTEXITCODE`. Build only if approved tools are already available. No public upload. Do not load the plugin entry point just to inspect metadata.

Expected installed metadata: version `0.1.0`, console target `('c04-demo', 'c04demo.cli:main')`; module file should be under the `.installed` environment, not the source directory. The two command outputs/statuses should match the first and third rows of the table. Record actual path, interpreter version, artifact digest if built, command, working directory and observed result. Source code and wheel may differ after changes; do not combine evidence from different revisions without recording the distinction.

### 4.5 Debugger walkthrough: inspect the exact path

From the source directory and same venv, run the following with the reviewed fixture. No source edits needed. The debugger executes Python code; use only synthetic values and never evaluate side-effecting expressions or inspect secret-bearing objects. Windows substitute the venv interpreter as above.

```bash
cd src
../.venv/bin/python -E -B -m pdb -m c04demo.cli 7
```

At the `(Pdb)` prompt, enter these commands individually, not as shell commands:

```text
b c04demo/cli.py:13
c
```

Confirm line 13 is `result = double(args.count)` in your local copy; adjust the breakpoint to match your actual source if line numbers differ. At that breakpoint:

```text
p args.count
s
where
p n
n
r
q
```

`b` sets a breakpoint; `c` continues to it; `p` evaluates an expression in the current frame; `s` steps into a call; `where` shows the call stack; `n` steps to the next line in the current frame; `r` continues until the current function returns; `q` quits. Do not issue a command blindly; inspect the current source line and frame first. If already stopped at a return event, skip redundant stepping. Expected values at the relevant frames: `args.count == 7`, `n == 7`, result `14`. Repeat with `-1`: set the same breakpoint, continue, step into `double`, inspect `n`, step to the `raise`, then step until the exception propagates to `main`; inspect the handler before quitting. Do not change variables. A debugger run quit early is not an end-to-end process completion; use the normal CLI runs for exit status evidence. `q` ends the debugger, not a repair to the program. Return to the root afterward.

### 4.6 Worked walkthrough (read after predictions)

The configuration declares a console command `c04-demo` that targets `c04demo.cli:main`. The import package `c04demo` is separate from the distribution name `c04-demo`. `src/c04demo/__init__.py` contains only a docstring. The CLI imports `TaskError` and `double` from `.core`. `argparse` converts the text `7` into integer `7` before the domain function receives it. The guard `type(n) is not int or n < 0` rejects non-exact integers (including `bool`) and negative values. A valid integer returns twice its value. `main` prints the result on stdout and returns zero; the launcher passes that status to the operating system. In direct module execution, the main guard raises `SystemExit(main())`; when imported by the installed launcher, the guard does not execute.

```text
SOURCE DEPENDENCIES (selected explicit imports)
cli.py ──────> core.py ──────> collections.abc
   ├─────────> argparse
   └─────────> sys
tests/test_core.py ─────────> core.py
   └────────────────────────> unittest
```

The declared console script and plugin targets are metadata relationships, not Python import statements. `Registry` shares `core.py` but is not instantiated by the CLI. Do not confuse the graph with an execution trace.

```text
CALL SEQUENCE (installed command, count=7)
launcher -> main(argv=None)
              -> ArgumentParser / parse_args
              <- Namespace(count=7)
              -> double(7)
              <- 14
              -> print(14)
              <- None
           <- 0
launcher -> process exits with status 0
```

```text
DATA FLOW
command-line token "7" -> argparse int conversion -> integer 7
    -> double's input guard -> multiplication -> integer 14
    -> print -> text "14\n" on stdout
CONTROL FLOW
parse succeeds? no -> argparse diagnostic and SystemExit(2)
       yes -> double validates
              invalid -> TaskError -> CLI catches -> stderr -> return 2
              valid   -> print -> return 0
```

For `-1`, parsing succeeds; domain validation fails, and `TaskError` (a subclass of `ValueError`) is caught. For `abc` or no argument, parsing fails before the `try` block and before `double` executes. A `TaskError` handler does not catch those parser exits. The negative value is valid syntactically but violates the business contract. Compare `double(True)` directly with a CLI token `True`: the former reaches the type guard, the latter fails integer conversion. Type annotations are not the guard.

| Component | Responsibility | State/contract | Evidence |
|---|---|---|---|
| `pyproject.toml` | Declare metadata and tool settings | Python range, local backend, no runtime dependencies, command target | `[project]`, `[project.scripts]` |
| `cli.main` | Adapt CLI text to core; translate results/errors | Parser and local args; stdout/stderr/status | `cli.py`, CLI observation |
| `core.double` | Validate exact nonnegative integer and multiply | Stateless for valid integer inputs; `TaskError` on invalid inputs | `core.py`, four core tests |
| `core.Registry` | Register and dispatch trusted callables | Mutable `_tasks` dictionary; unknown names and wrong result types rejected | `core.py`, four registry tests |
| `tests/test_core.py` | Verify sampled core and registry contracts | Independent expected constants, exception assertions | Test source and test run |

The registry is a second public path into callable logic. It does not universally enforce the nonnegative contract before dispatch: `double` enforces its own input rules. The declared plugin group references `double` but no discovery happens in this CLI. No application config file, persistence, network access, retries or shared service exists in the fixture. The build metadata and command-line arguments are configuration inputs; tooling settings for Ruff/mypy are not application settings. Distinguish absence in this snapshot from a universal claim.

### 4.7 Trade-offs and impact prediction

Suppose a stakeholder asks for a factor of three instead of two. Before any edit, predict affected behavior: `double(7)`, CLI output, the registry success test using `double`, public plugin consumers and documentation. Zero would remain zero, but that alone cannot prove behavior preservation. A new configurable operation might preserve existing callers better than changing a function named `double`; that decision needs a requirement and compatibility review. The simplest alternative may be a separate explicit function rather than a new plugin framework. Do not implement either now. Record the change as hypothetical, not an approved fix.

The simple CLI-to-core structure makes tracing cheap and testing deterministic. The registry adds flexibility but another potential call path, mutable state and validation questions. For fixed-width arithmetic multiplication by a constant is often treated as O(1) in a simplified model, but Python integers have arbitrary precision and cost depends on operand size; CLI parsing and printing also depend on input/output size. No throughput claim follows from this investigation. For large repositories, focused search and a minimal reproduction are usually cheaper than whole-project graph generation or an exhaustive debugger session. Use a graph only as detailed as the decision requires.

### 4.8 Deliverables and acceptance

Submit a one-page baseline with revision, metadata, diagrams, exact commands, expected and actual results for all five cases, test count and result, debugger observation, one predicted change impact and an explicit uncertainty. Verify no tracked source/tests/config changes using `git diff --no-ext-diff --no-textconv` and `git diff --cached --no-ext-diff --no-textconv`; inspect `git status --short` as well because generated/untracked files are not shown by ordinary diff. Do not stage generated files or notes containing private paths. Mark whether installed-command verification was executed or pending. End debugger sessions, leave the venv by using the normal interpreter after leaving the lab, and retain only sanitized evidence. Remove only the known disposable lab directory after confirming its path and saving evidence; use the file manager rather than a recursive deletion command. If keeping the fixture for later lessons, do not remove it; keep its original baseline unchanged.

## 5. Independent lab B — investigate an unfamiliar configuration-driven mini-pipeline

**Difficulty:** intermediate. **Prerequisites:** lab A, C02 structured data and Module 09 test reading. **Objective:** apply the process without a worked solution. **Problem:** a handover says a batch accepts records at or above its configured threshold. The repository documentation may not match actual behavior. Investigate, do not fix. **Tools:** Python 3.13 standard library, editor, optional local Git and debugger. **Constraints:** use synthetic data only, no network, no installs, no edits to source/test fixtures; 45-minute first-pass timebox, 5-second limit for a single observation, no more than ten synthetic records per case. Save notes outside the fixture. The following is a new temporary teaching specimen, not another curriculum file.

```text
threshold-lab/
├── README.md
├── config.toml
├── run.py
├── rules.py
└── test_rules.py
```

**`README.md`**

```text
# Batch filter
Accept all records at or above the minimum score in config.toml.
Run python run.py from this directory. Scores are synthetic integers.
```

**`config.toml`**

```toml
minimum = 5
```

**`rules.py`**

```python
def select(scores: list[int], minimum: int) -> list[int]:
    if type(minimum) is not int or minimum < 0:
        raise ValueError("invalid minimum")
    return [score for score in scores if score > minimum]
```

**`run.py`**

```python
from pathlib import Path
import tomllib

from rules import select


def main() -> int:
    with Path(__file__).with_name("config.toml").open("rb") as file:
        settings = tomllib.load(file)
    print(select([4, 5, 6], settings["minimum"]))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

**`test_rules.py`**

```python
import unittest
from rules import select


class RuleTests(unittest.TestCase):
    def test_above(self):
        self.assertEqual(select([6, 8], 5), [6, 8])

    def test_below(self):
        self.assertEqual(select([1, 4], 5), [])
```

Functional requirements for the investigation: identify the entry point, configuration path and loading stage, data flow, threshold comparison contract, return and error behavior, test coverage and discrepancy if any. Treat the README as a claimed rule, not proof that it is authoritative. For normal input use `[6, 8]`; include a boundary equal to the threshold, an empty list, an invalid negative minimum and a missing/malformed configuration scenario. Derive expected values for the claimed rule independently before running. Determine the difference between a failure due to an invalid minimum and a failure during parsing or missing key. The fixture does not claim to validate every score type; identify that boundary as an unknown/limitation if relevant. Do not change the original config; for file-level failure scenarios make a disposable copy of the fixture and edit only its config (no overwrite of original). Record the difference in revisions or file hashes.

Run from the fixture root using a reviewed Python 3.13 interpreter (`python -E -B run.py`, `python -E -B -m unittest discover -s . -v`). With a clean, authorized local interpreter, use an interactive session for `select` with synthetic arguments, and a debugger on one relevant call. No package build, dependency resolver, lint or type-checker is required to investigate this plain standard-library script; optional static tools are not proof of the threshold contract. Test from an unrelated working directory using the absolute path to `run.py` if you want to verify how config is located. Compare same-input evidence from code, tests and README. Do not write the correction yet.

Graduated hints (use only after an independent attempt): (1) find the entry guard and settings consumer; (2) trace one value from config to the comparison; (3) check the existing test cases against the business boundary; (4) propose a test case with an independently calculated oracle. No complete answer or corrective implementation is provided here.

Acceptance: present the repository map, three separate diagrams, a table of expected/actual behavior for normal/boundary/invalid/failure cases, a precise observation explaining any conflict and its location, one missing test proposal, a predicted blast radius and the smallest next investigation step. Reproduce one failure without AI or editing application code. If the README and observed behavior disagree, label the discrepancy, ask which rule is authoritative and defer remediation. Clean up temporary copies only after preserving evidence; stop on unexpected external access or unexpected file changes. A successful test run alone is insufficient.

## 6. Advanced transfer — large codebases and incomplete documentation

### 6.1 Hypothesis-driven navigation

For a repository with many modules, use questions to constrain the search. Example: “Retries occur in the client wrapper, not the caller.” Find the entry point and potential wrapper, read exception handling, inspect tests and observe a controlled local failure. If a caller retries too, revise the model; don't add another retry merely because the README says the wrapper owns it. If source is unavailable, use approved documentation, version metadata, existing sanitized traces and maintained test artifacts. Static reading can be valuable even when execution is blocked; mark runtime findings unknown. Escalate with a precise question, paths and evidence when further work needs credentials, access or domain decisions.

A layered investigation note includes purpose/users, architecture, data model, key flows, errors, config, logging/security/cache concerns and operational dependencies. Trace one concrete feature through extension points rather than reading a framework linearly. A framework may dispatch through registered callbacks or a route table; inspect registration as well as the callback. Use public API docs at the actual version, then read selected implementation/tests. Detailed CPython and library-source navigation belongs to 23.11; history regression investigation to 23.06. Optional graph and coverage tools can suggest which modules or lines to inspect; neither discovers every dynamic call nor proves all required cases are tested. Avoid heavy tooling when plain search and a debugger suffice.

### 6.2 Applying the same method to engineering disciplines

| Context | One question to trace | Evidence and limitations |
|---|---|---|
| Data engineering | Why was one record dropped? | Job trigger, schema/validation, config, transformation, sink, checkpoint; use sanitized local records. Trace idempotency separately. |
| Backend engineering | Why does a request return an error? | Route, middleware, handler, service, repository and error mapping; no real requests to production. |
| ML engineering | Why does inference disagree with offline evaluation? | Input schema, preprocessing, model artifact/version, prediction, postprocessing; confirm actual train/serve paths before alleging skew. |
| MLOps and DevOps | Which version and config ran? | Artifact metadata, deployment/runbook, environment, test evidence; do not access credentialed CI without authorization. |
| LLM/agent engineering | Why did a tool get selected? | Prompt template, configuration, routing decision, tool schema, response handling and allowed side effects; never execute untrusted tools just to explore. |
| Concurrent programs | Who owns the mutable state? | Identify executor/tasks, shared state, cancellation/error/cleanup paths; do not assume one trace proves race freedom. |

These are investigation lenses, not tutorials on distributed systems, ML, concurrency, or agent orchestration. The same discipline transfers: map one behavior and its evidence; avoid claiming the system is understood merely because one run succeeded.

### 6.3 Independent capstone C — real or synthetic codebase onboarding

**Difficulty:** advanced. **Goal:** produce a two-page onboarding/investigation note for an unfamiliar, authorized repository within a four-hour timebox. Choose an available stage project you have not recently read (e.g. `03-data-quality-and-transformation-pipeline/`, `06-reusable-python-validation-library/` or `09-plugin-based-task-execution-engine/`) or a reviewed, already-local open-source package at a known revision with permission to inspect it. If none exists, ask a peer to select a different branch of the supplied C04 specimen for a blind investigation, or use its registry path independently without looking at the guided walkthrough. Record the actual scale and any reduction from a medium-sized project. Do not fetch, install or execute unknown repositories automatically.

Requirements: identify user purpose and entry point, inspect metadata/config/license and tests, choose one function-level contract with a normal, boundary and failure case, predict outputs independently, trace a dependency and an error path, reproduce within authorized local execution limits (five seconds per small command or an approved bounded test run), write one small independent probe without editing production source, and predict one change's impact. Include component and data-flow diagrams, known gaps, three specific unanswered questions or next checks, and a minimal reproduction that another engineer can run. Use already-approved Python/tool versions and local synthetic input; if blocked by access, produce the static investigation and mark execution acceptance pending. No public contribution, dependency upgrade or refactor. No full solution supplied. If your repo has multiple entry points, justify your selected scope rather than trying to document all of them. Preserve source, use disposable copies for fault scenarios, and retain sanitized notes only. This evidence prepares the later module project but does not replace it.

## 7. Troubleshooting and common mistakes

| Symptom or misconception | Investigation and correction |
|---|---|
| “Command not found” | Inspect the intended venv's executable directory and metadata; distinguish missing install from wrong PATH. Do not install into system Python impulsively. |
| ModuleNotFoundError from a `src/` checkout | Verify cwd, module path and interpreter; use the documented source or installed workflow, not arbitrary `sys.path` edits. |
| Observed output differs from source | Verify imported file location, distribution version, current revision, local edits and config. Never assume the checkout is the installed artifact. |
| Test count zero | Check discovery root, names and runner configuration. A zero-test success is not a meaningful baseline. |
| Test passes but reported boundary fails | Inspect the assertion, fixture and actual inputs; design an independent probe. Don't weaken the test. |
| Search cannot find a direct call | Inspect aliases, reexports, registration, callback dispatch and interfaces; use controlled runtime observation. |
| Debugger shows another frame | Inspect `where` and current line, move only as needed; do not evaluate expressions with unknown side effects. |
| README says one thing, source another | Record conflicting evidence and seek the authoritative requirement; don't silently change code/docs. |
| Unknown credentials or external services required | Stop execution; use authorized synthetic substitute or static analysis, label unverified. |
| Huge test suite or infinite wait | Select relevant tests, apply limits and stop when resources exceed the approved budget. |
| AI explains a path convincingly | Find actual files, symbols, test and runtime evidence independently before trusting the explanation. |

## 8. Investigation record and independent defence

Use this compact record in private notes outside the curriculum tree. Do not copy raw secrets, customer data or proprietary code into public channels or AI tools.

```text
Question / expected contract:
Repository origin / permission / license status:
Revision / dirty state / artifact digest (if applicable):
Python implementation + version / OS / tool versions / cwd:
Config names + sanitized values / dependencies:
Scope / time limit / prohibited actions:
Claimed behavior + source location:
Static finding + source path:line/symbol:
Hypothesis + independently predicted output:
Observation + exact command / input / stdout / stderr / status:
Tests found / count executed / outcome / gaps:
Dependency graph / call path / data flow / error boundary:
Discrepancy or unknown / alternative explanation:
Potential change + affected contracts / risks / simplest alternative:
Next smallest authorized check / owner question:
AI assistance (none for first pass; disclose any later use):
Cleanup / tracked and untracked state:
```

After independent work, optional AI assistance may suggest questions or possible search terms using only approved, sanitized material. Compare each claim with the recorded revision and tests. Never authorize an agent to install packages, modify protected tests, edit code, transmit secrets or execute suggested commands automatically. A fabricated filename, a guessed call path or a purported test pass is a hypothesis until checked. Explain the final trace without AI. Module 23.08–10 will handle the detailed verification workflow.

## 9. Knowledge assessment (closed book; answers withheld)

1. What are your first five actions when investigating an unfamiliar repository? Why not start by running the setup script?
2. Distinguish an import package, distribution name, installed command and entry-point target using a new example.
3. Draw source dependency, call sequence and data-flow graphs for a function receiving an injected collaborator. Why can their arrows differ?
4. A CLI returns status 2 both for malformed text and a rejected domain value. How would you locate the rejecting layer without modifying source?
5. A README asserts a boundary rule; all tests pass but the reported boundary case fails. Which evidence is missing? What should you do next?
6. How do you prove a run uses the installed wheel rather than the checkout? What does `pip check` not establish?
7. Why can an IDE's “find references” miss a caller? How can you verify a dynamic call with a local test?
8. Explain why a virtual environment is not a security sandbox. Identify three things you would inspect before running tests.
9. Distinguish configuration declared in metadata from configuration consumed by a program at runtime. How can import-time settings cause misleading observations?
10. In a new ML inference repository, trace the smallest path needed to investigate a preprocessing discrepancy. Which conclusions require additional evidence?
11. Explain why a test oracle derived from the very implementation being checked is weak. Propose an independently calculated expected value for a new boundary case.
12. Predict a hypothetical change's blast radius before editing; name at least two possible affected interfaces and one check that would challenge your prediction.

## 10. Lesson completion gate

Complete the guided and independent labs; then explain a new flow without copying notes or using AI. Reopen the relevant code only to support your evidence, not to substitute for reasoning. Use the following proposed lesson-specific checklist (it is not a replacement for the stage or module gate).

- [ ] I can locate actual entry points, metadata, test cases, config and core components, and explain their roles.
- [ ] I can independently draw the three distinct graphs, predict a normal/boundary/failure outcome and verify them with recorded evidence.
- [ ] I can use static search and a debugger on an authorized local fixture, identify the error boundary and explain a discrepancy between claims and observations.
- [ ] I can identify at least one missing test, justify a smallest next step and predict one change impact without changing source or protected tests.
- [ ] I record exact context, versions, observed outputs, unresolved limits and safety decisions; I do not claim unavailable installation or tests passed.
- [ ] I can reproduce and defend an unfamiliar flow without AI or copied solutions; any later AI assistance is disclosed and independently checked.

Suggested evidence rubric: orientation/contract 20, dependency and execution/data model 25, independent reproduction/testing 25, change-impact reasoning 15, security/evidence/defence 15. Target 80/100 plus all mandatory checks; any fabricated observation, unauthorized action, missing required independent reproduction, weakened test or inability to defend findings blocks mastery regardless of score. If the installed-wheel extension is unavailable, source investigation can be assessed but installed-command competency remains pending. Remediate the specific gap and repeat with a new input/feature. Do not mark the lesson or module complete based on reading alone.

**Next scheduled lesson:** [06-git-blame-bisect-and-history-archaeology.md](06-git-blame-bisect-and-history-archaeology.md). Continue only after verifying your prerequisites and recording the required lesson evidence. That lesson adds historical evidence to the current revision's static/runtime model.
