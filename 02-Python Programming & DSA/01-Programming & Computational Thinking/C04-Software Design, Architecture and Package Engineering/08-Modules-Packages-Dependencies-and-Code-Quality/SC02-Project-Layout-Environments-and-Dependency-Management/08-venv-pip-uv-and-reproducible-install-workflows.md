# Virtual Environments, pip, uv and Reproducible Installation Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC02-Project-Layout-Environments-and-Dependency-Management/`  
**File:** `08-venv-pip-uv-and-reproducible-install-workflows.md`  
**Sequence:** Category 07/77 · Module 07/19 (filename numbering is preserved)  
**Teaching baseline:** CPython 3.13, pip 25.1.1, uv 0.10.0; not assertions about latest versions.  
**Level:** Beginner → intermediate → applied engineering.  
**Suggested study:** 4–6 hours plus independent practice and mini-project.

## 1. Purpose and measurable learning objectives

Imagine that you write a Python feature-processing application. It works on your laptop but fails on a teammate's computer with `ModuleNotFoundError`. Another teammate can import the dependency but gets an incorrect prediction because a different release changed a calculation. A third teammate updates a dependency in one application and accidentally breaks another. Copying the Python source is insufficient: software runs inside an execution environment, and the environment must satisfy the application's actual requirements.

Files 04–06 established project structure, metadata, lockfiles and version selection. This lesson turns these declarations into working environments and teaches how to prove that the resulting installations work. The emphasis is **environment realization, interpreter identity, repeatable installation and independent verification**, not re-learning semantic versioning or the complete uv resolver.

By the end you should be able to independently:

1. Distinguish interpreter, base installation, environment, import path, distribution and shell.
2. Create isolated virtual environments and explain what activation does and does not do.
3. Select an environment explicitly on POSIX and Windows; demonstrate that its interpreter and package manager agree.
4. Install, inspect and remove a reviewed distribution with pip, including editable installation.
5. Distinguish a requirements declaration, constraint, installed snapshot, resolved requirements and project lock.
6. Use uv's environment and pip-compatible commands, and separately its project synchronization commands.
7. Reproduce a tested environment from reviewed inputs, including from a fresh cache and an unrelated working directory.
8. Diagnose missing imports, incorrect interpreters, missing artifacts, dependency inconsistencies and stale locks without unsafe global modifications.
9. Explain which reproducibility claims are supported by your evidence and which require additional platform, security or behavior tests.

## 2. Prerequisites, learning sequence and boundaries

| Prerequisite | Quick readiness test | Remediation |
|---|---|---|
| Computer Fundamentals: terminal, paths, processes, permissions | Navigate to a disposable folder and locate a Python executable | Revisit shell and filesystem lessons |
| C01 functions, exceptions and collections | Write and test a function returning twice a nonnegative integer | Revisit Module 04 functions |
| C02 Modules 06–07 | Explain `ValueError`, stderr, exit status and command-line arguments | Revisit validation and CLI lessons |
| [File 04](04-project-layout-and-package-structure.md) | Explain why a `src/` package needs installation to be importable from elsewhere | Repeat the wheel install example |
| [File 05](05-pyproject-lock-files-and-uv.md) | Explain manifest versus lock; locate the approved local wheelhouse | Repeat its local setup |
| [File 06](06-dependency-management-and-semantic-versioning.md) | Explain why a transitive dependency can remain after removing a direct requirement | Draw the graph and intersect constraints |

First predict the result, then run a command, compare expected and actual behavior, deliberately reproduce a controlled defect, correct it and repeat the unchanged tests. Keep notes about which interpreter, directory and artifacts were involved. Repeat independently after a day or two. No third-party test runner, API keys, GPU or remote services are required. Use the standard library's `unittest` only for lightweight verification; Module 09 owns comprehensive testing. File 13 owns groups, extras, markers and standardized lockfile semantics; Module 22 owns full build and release engineering. File 12 owns Git workflows. Do not assume you have mastered these future lessons.

## 3. What exactly is a Python environment?

### 3.1 From source to a running process

```text
Shell or IDE
    | chooses executable and arguments
    v
Python interpreter process
    | establishes prefix, import paths, configuration
    +--> Standard library and built-in modules
    +--> Environment-specific installed packages
    +--> Project code / other permitted import sources
    v
Application functions, resources and results
```

An **interpreter** is the program that executes Python code. CPython is one implementation. A **base installation** includes an interpreter, standard library and supporting files. An **environment** is the configuration and available libraries associated with a selected interpreter, together with other execution inputs in the broader operational sense. An importable package is a namespace containing modules; an installed distribution is a versioned software artifact that may provide one or more import packages. For example the distribution `c04-lab-math` supplies the import name `c04_lab_math`. Names are not interchangeable by rule; check documentation and metadata.

| Concept | Example | What it does not guarantee |
|---|---|---|
| Shell | PowerShell or Bash | Which interpreter an IDE selects |
| Executable | `/path/to/python` | All installed packages are compatible |
| Environment | `.venv/` | A security boundary |
| Import search path | `sys.path` | Every import originates in site-packages |
| Distribution metadata | `c04-lab-math 1.0.0` | All runtime behavior is correct |
| Working directory | `project/` | The package is installed |
| Manifest | `pyproject.toml` | A selected exact version set |
| Lock | `uv.lock` | Those packages are installed right now |

### 3.2 System installations versus project-specific installations

An OS or an organization may manage Python for its own tools. Changing its packages can break unrelated applications. A user-level installation can also be shared by multiple projects. Neither choice gives each project its own independent dependency set. Suppose application A needs library X 1.x and application B needs X 2.x. Two separate environments allow A and B to resolve their requirements independently, even if both use the same base interpreter version. A shared environment cannot normally hold two ordinary installed versions of the same distribution as separately usable versions under the same import name.

A virtual environment is a lightweight, project-local way to choose the package set, not another operating system. A container or VM solves different isolation problems. A venv does not restrict code from reading files or making network requests with the user's permissions. It usually shares the base Python standard library and other runtime components. The OS, CPU, native libraries, timezone, input data and external services still matter.

Avoid administrative package installation, `sudo pip`, and bypassing externally managed environment protections. If a machine policy prevents environment creation, request an authorized developer environment; do not override the policy.

### 3.3 Inspect before installing

```python
import sys
import sysconfig

print("executable:", sys.executable)
print("prefix:", sys.prefix)
print("base_prefix:", sys.base_prefix)
print("purelib:", sysconfig.get_path("purelib"))
print("venv:", sys.prefix != sys.base_prefix)
```

`sys.executable` identifies the running interpreter (normally an absolute path in a standard Python installation). `sys.prefix` identifies its environment prefix. `sys.base_prefix` points to the underlying base prefix for a conventional venv. Their inequality is the usual venv test under the teaching baseline. `purelib` describes the installation scheme for pure-Python packages; it does not enumerate every possible import location. `sys.path` is the actual search list, with dynamic and configuration-dependent entries discussed in File 02.

Do not blindly share entire environment-variable dumps or `sys.path` transcripts from employer systems. They can contain usernames, repository locations or sensitive paths. Use local lab evidence and redact sensitive fields when sharing it.

## 4. `venv`: mechanics, activation and environment identity

### 4.1 Environment creation

The standard-library module `venv` creates a directory containing a configuration file (`pyvenv.cfg`), a Python executable or link to it, activation scripts and a location for installed packages. By default CPython's `venv` bootstraps pip using `ensurepip` unless explicitly disabled. Some OS distributions require an approved venv/ensurepip component to be available. Python 3.12+ no longer includes setuptools as a core venv dependency. Do not assume every tool creates identical seed packages.

```text
POSIX (illustrative)                 Windows (illustrative)
.venv/                               .venv/
├── pyvenv.cfg                       ├── pyvenv.cfg
├── bin/                             ├── Scripts/
│   ├── python                       │   ├── python.exe
│   ├── pip                          │   ├── pip.exe
│   └── activate                     │   └── Activate.ps1
└── lib/python3.13/site-packages/     └── Lib/site-packages/
```

Exact filenames, symlinks, copies and paths vary with implementation, shell and OS. By default base site-packages are not exposed; `--system-site-packages` deliberately changes this policy and makes dependency reproducibility harder. Avoid it in the mandatory labs. The configuration contains information about the base interpreter; editing it to simulate another interpreter is not a supported upgrade procedure.

### 4.2 Activation is a shell convenience

When activated, a typical activation script prepends the environment executable directory to the shell's `PATH`, sets `VIRTUAL_ENV` and may modify the prompt. The shell now finds that interpreter and its console wrappers first, subject to shell aliases/functions and command resolution. Activation does not permanently change Python or create a container. Another terminal is a separate context. A script can select the venv's interpreter without activating anything. `VIRTUAL_ENV` is not a reliable test of whether the *running* interpreter belongs to a venv.

Use a new authorized practice directory and an already installed approved Python 3.13. Check `python --version` first (on systems using `python3` or the Windows launcher choose the equivalent approved executable). Never create a venv over a directory containing unrelated files.

POSIX (Bash-compatible shell):

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip --version
python -c 'import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)'
deactivate
.venv/bin/python -m pip --version
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip --version
python -c 'import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)'
deactivate
.\.venv\Scripts\python.exe -m pip --version
```

If activation is prohibited by execution policy, skip activation and `deactivate`; use the final explicit executable path for all commands. Do not weaken machine policies. On CMD the activation script is `activate.bat`, not the PowerShell script. In either shell the expected `venv` test inside the environment is `True`. The pip version may differ from the base pip because the venv bootstraps its own pip. Record it. The explicit invocation still targets the environment after deactivation. A prompt showing `(.venv)` is weaker evidence than `sys.executable` and `python -m pip --version`.

### 4.3 Environment lifecycle and portability

A venv is disposable derived state. Some console wrappers embed absolute interpreter paths. The base installation may be needed even if executable files are copied rather than linked. Moving or copying a venv to another path or computer is therefore not the standard reproducibility strategy. Recreate from a declaration, compatible interpreter and reviewed artifacts. Do not run a renamed comparison environment; retain only its evidence and rebuild at its final location. A virtual environment is normally excluded from version control. The manifest, selected lock/requirements, tests and setup instructions are useful version-controlled inputs. Record artifact hashes where required; do not commit giant caches or credentials.

## 5. pip: installing into the intended interpreter

pip is a Python distribution installer. It resolves requirements, selects compatible artifacts, may invoke a build backend for source packages, installs files and distribution metadata, and provides commands to inspect and uninstall distributions. It does not choose your application's architecture or verify the behavior of your model. pip is not the interpreter and does not itself provide environment isolation.

`python -m pip` invokes pip using the selected Python executable. This avoids many `pip` wrapper mismatches. It does not fix an incorrectly chosen `python` and does not protect you against a malicious local module named `pip`. Check both identity and package source first. Do not use arbitrary downloaded scripts to repair missing pip.

| Command (with selected environment Python) | Purpose | Boundary / caution |
|---|---|---|
| `python -m pip --version` | Show pip version and location | Compare with interpreter path |
| `python -m pip list` | Show installed distributions | Not a resolution or runtime check |
| `python -m pip show c04-lab-math` | Inspect installed metadata | Does not execute application's behavior |
| `python -m pip install -r requirements.txt` | Install requested set | Ordinary install does not remove every unrelated package |
| `python -m pip install -e .` | Install a local project in editable mode | Build backend may execute; use trusted sources |
| `python -m pip uninstall c04-lab-math` | Remove named distribution | Other installed distributions may still require it |
| `python -m pip check` | Report missing or incompatible declared dependencies | Does not validate code, artifact integrity or unused packages |
| `python -m pip freeze` | Produce installed-package snapshot | Not a solver result or full environment specification |

The command table is a conceptual reference, not a request to run an online installation. The mandatory labs use the offline flags and local artifacts shown later. `pip check` returns nonzero for detected dependency inconsistencies. It can succeed even when an application is absent, if the remaining distributions' declared dependencies are satisfied. An installed snapshot of an editable project may include local references, not portable exact versions. The default `freeze` output excludes selected bootstrap packages (version-dependent); `--all` includes them. Freeze does not capture the operating system, Python itself, wheel identities, CPU/GPU runtime or the model artifacts.

### 5.1 Wheel versus editable installation

A normal wheel installation places the built package contents and metadata into the target environment according to its installation scheme. A subsequent edit to the original project normally does not change those installed files. An editable installation exposes project source through backend-specific mechanisms while providing installed metadata and entry points; many Python source edits are reflected in a new process without reinstalling. Changes to dependency declarations, generated code, metadata, compiled code or entry points may require a rebuild or reinstall. Editable is not simply adding an arbitrary path to `sys.path`; implementation depends on the backend and packaging interface. Use it for development where appropriate, then test a normal artifact for release-like verification.

```text
editable environment  --> backend-provided mapping --> project source
wheel environment     --> installed package files  --> built snapshot
```

A wheel tagged pure Python can still declare an interpreter version range. Compiled wheels can depend on platform and ABI. The detailed compatibility mechanism belongs to Module 22. Never use unsupported flags to force an incompatible native wheel into an environment.

## 6. Requirements, constraints and reproducibility contracts

The previous lesson taught how to reason about eligible candidates. Here the concern is how to persist and realize a selection.

| Input | Example | Meaning |
|---|---|---|
| Direct intent | `c04-lab-math>=1,<2` | Allowed candidates, not necessarily selected version |
| Resolved requirements | `c04-lab-math==1.0.0`, `c04-lab-scale==1.0.0` | Concrete selected set for the intended environment |
| Constraint | `c04-lab-scale==1.0.0` in a constraints file | Restricts a candidate if needed; does not request installation by itself |
| Snapshot | `pip freeze` | What an environment reported at one time |
| Project lock | `uv.lock` | uv-specific resolution associated with project requirements |
| Artifact digest | SHA-256 of a wheel | Byte identity relative to trusted expected digest |

A requirements file is an input format accepted by pip; it can contain options, requirement specifiers and local references. It is not automatically a lock. A file containing exact direct versions only can leave transitive dependencies unresolved until installation. Conversely a compiled requirements file can record transitive pins and hashes. A constraints file limits versions without declaring that a package must be installed; File 06 covered conflicts. `uv pip compile` can resolve an input into a requirements file; `uv pip sync` reconciles a target environment to a selected set. These are distinct from uv project `lock` and `sync`. Choose the workflow as a team rather than silently mixing authoritative files.

### 6.1 Four layers of reproducibility

1. **Selection:** same intended versions under the same marker and compatibility conditions.
2. **Artifact identity:** same reviewed files or authenticated expected digests for each appropriate platform.
3. **Environment realization:** correct interpreter, tool versions, source policy and actual package installation; no unexplained extras.
4. **Behavior:** independent tests of the installed application with appropriate data/configuration and runtime conditions.

For ML experiments include model weights, tokenizer revision, seed policy, dataset snapshot, numerical precision and driver/runtime compatibility as appropriate. These are not pinned by a Python dependency lock. Even fixing a seed does not guarantee identical floating-point results on different hardware. Do not conflate reproducible installation with bit-for-bit reproducible builds or deterministic inference.

## 7. uv: two distinct workflows

uv can manage Python environments and dependencies. It also supports project metadata and lock-based project workflows. Install uv only through an approved route if absent; the lesson assumes the tool is available, and never downloads another interpreter. Record `uv --version` and use local `uv <command> --help` when installed behavior differs.

| Operation | pip-compatible workflow | Project workflow |
|---|---|---|
| Environment creation | `uv venv path` | Usually created automatically by `uv sync` |
| Input | Requirement strings/files | `pyproject.toml` |
| Resolution persistence | `uv pip compile` | `uv lock` produces `uv.lock` |
| Additive installation | `uv pip install` | Declare dependency through `uv add` (File 05) |
| Reconciliation | `uv pip sync requirements.txt` | `uv sync --locked` |
| Execution | Explicit environment Python or wrapper | `uv run --locked ...` |
| Dependency metadata check | `uv pip check --python ...` | Check chosen project's actual interpreter |

uv's pip-compatible subcommands are not literally pip; an environment created by `uv venv` need not contain pip. They can target an explicit interpreter with `--python`. This is useful for automation and reduces reliance on environment discovery. The project interface normally uses `.venv` relative to the project, independent of an unrelated active venv (configuration may change selection). Check for environment overrides such as `UV_PROJECT_ENVIRONMENT`, `VIRTUAL_ENV` and project/workspace discovery before any sync. Do not aim a sync at system Python or an environment shared with another project.

`uv pip install` is additive; `uv pip sync` removes unrequested distributions to realize the chosen requirements in the target (tool-managed exceptions may apply). The project `uv sync` is exact by default for selected project dependencies; `uv run` normally uses inexact syncing, so use an explicit locked sync for clean reconstruction. `--locked` refuses a missing or stale lock instead of updating it. `--frozen` uses existing lock content without checking whether the project declaration is current, so it is not interchangeable with `--locked`. Neither option prevents all side effects: an actual sync may install or remove packages in the chosen environment. Lock generation, environment syncing and command execution are separate operations, even when one command invokes multiple operations automatically.

## 8. Guided Lab A — interpreter identity and local setup

**Difficulty:** beginner. **Goal:** establish two independent environments and demonstrate package-manager alignment. **Prerequisites:** §§3–7 and File 05 local artifacts. **Inputs:** approved local interpreter and wheelhouse. **Outputs:** environment identity transcript; two distinct prefixes; observed failure and repair. **Non-functional constraints:** offline, no admin, no real data, use only disposable directories.

### 8.1 Prepare the workspace

Choose a fresh writable folder `env-lab/` outside all previous projects and their active environments. Close old activated shells or open a new one. The examples assume a terminal without custom pip/uv configuration that changes target, indexes, source selection or Python paths. If such configuration exists, use an authorized clean shell or separate lab environment; do not edit corporate configuration. In particular avoid inherited `PYTHONPATH`, `PYTHONHOME`, `UV_PROJECT_ENVIRONMENT`, `UV_PYTHON`, `UV_SYSTEM_PYTHON` and pip target/prefix overrides. Check only the relevant settings, without disclosing secrets. Verify paths before installation.

Copy the approved wheels from File 05 into the new `wheelhouse/` folder. You need exactly these three previously reviewed artifacts for the baseline:

```text
c04_lab_math-1.0.0-py3-none-any.whl
c04_lab_scale-1.0.0-py3-none-any.whl
setuptools-78.1.1-py3-none-any.whl
```

The first two contain synthetic code generated in File 05; math requires scale 1.0.0 and calls its doubling function. The third is the approved build backend wheel from that lesson, not a runtime dependency. If missing, regenerate the two synthetic wheels using File 05 and obtain the reviewed backend artifact through the authorized local source. Do not install a similarly named public package. Typosquatting uses deceptive names; dependency confusion can occur when an unintended index supplies a distribution with an internal name. Use explicit reviewed sources and verify the intended distribution identity. If no trusted backend is available, complete only the interpreter exercise and conceptual diagnosis, recording the package build/sync competency as unverified. Local artifact approval and authentic provenance must be established by your actual organization; the lesson does not grant them.

Create `outside/` as an empty sibling directory, and `app/` as described in §9. No source files belong in `outside/`. Use the following POSIX commands at `env-lab/`:

```bash
python --version
uv --version
python -m venv .venv-pip
python -m venv .venv-clean
.venv-pip/bin/python -m pip --version
.venv-clean/bin/python -m pip --version
```

PowerShell equivalent:

```powershell
python --version
uv --version
python -m venv .venv-pip
python -m venv .venv-clean
.\.venv-pip\Scripts\python.exe -m pip --version
.\.venv-clean\Scripts\python.exe -m pip --version
```

For the rest of the labs, POSIX command blocks use root-relative paths unless stated otherwise. For Windows use `\` separators and `.\<env>\Scripts\python.exe`; replace `bin/<command>` with `Scripts/<command>.exe`. `cd`, command flags and `python -m ...` are otherwise analogous. Exact Windows execution is a learner verification task, not an assumption that every shell has identical quoting semantics. Set `$env:UV_CACHE_DIR` instead of `export UV_CACHE_DIR=...` when indicated. If activation is unnecessary, prefer explicit paths.

### 8.2 Observe isolation instead of trusting the folder names

Run from root:

```bash
.venv-pip/bin/python -c 'import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)'
.venv-clean/bin/python -c 'import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)'
.venv-pip/bin/python -m pip --isolated install --no-index --find-links wheelhouse --only-binary=:all: --no-cache-dir --disable-pip-version-check c04-lab-math==1.0.0
.venv-pip/bin/python -c 'from c04_lab_math import double; print(double(7))'
.venv-clean/bin/python -c 'from c04_lab_math import double; print(double(7))'
```

Expected: both report `True` and distinct executable paths. The first import prints `14`; the second exits nonzero with `ModuleNotFoundError` for the absent synthetic module. If it succeeds unexpectedly, inspect `c04_lab_math.__file__` and `sys.path`; inherited paths or an incorrectly selected interpreter can invalidate the experiment. Stop and repair isolation before continuing. `--isolated` ignores pip environment variables and user configuration, not every global/site configuration; `--no-index` plus approved local links prevents normal index selection but does not sandbox backend code. The binary-only flag restricts this install to wheels. Disabling pip's version check avoids an unnecessary network check; disabling cache reduces dependence on previous cached files.

Now inspect both `pip list` outputs and `pip show c04-lab-math` in the first environment. Notice that installation of math also installed scale. Test `pip check` in each environment. Both can be consistent even though one cannot run the app. This is your first counterexample to the idea that dependency consistency means the program is installed.

**Independent variation:** install the same math wheel into a third disposable venv using the explicit interpreter, without activation; prove the base interpreter's packages were not intentionally modified. Do not alter the `.venv-clean` environment yet. Record expected/actual outputs, the exact missing import and the correction path. Acceptance: demonstrate distinct prefixes and a success/failure contrast. If the tools are missing, document the blocker instead of substituting fabricated outputs.

## 9. Guided Lab B — build and install a real CLI with pip

**Difficulty:** intermediate. **Goal:** establish a release-like wheel installation, compare with editable development, verify from outside the repository. **Contract:** for nonnegative integer `n` return `2*n`; negative or noninteger CLI input exits with status 2 and a diagnostic. No import-time printing, file writes or network activity in application code. **Tools:** reviewed wheelhouse, venv/pip, stdlib `unittest`; no external services. **Safety:** only build source you have inspected; bound builds to a few minutes and stop on repeated errors, never run them as administrator.

### 9.1 Create the complete fixture

```text
env-lab/
├── wheelhouse/                three approved wheels from §8
├── outside/                   empty working directory
├── .venv-pip/                 first environment
├── .venv-clean/               untouched reconstruction environment
└── app/
    ├── pyproject.toml
    ├── src/c04_env_demo/
    │   ├── __init__.py
    │   ├── core.py
    │   └── cli.py
    └── tests/test_core.py
```

File `app/pyproject.toml`:

```toml
[build-system]
requires = ["setuptools==78.1.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-env-demo"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["c04-lab-math==1.0.0"]

[project.scripts]
c04-env-demo = "c04_env_demo.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.uv]
no-index = true
find-links = ["../wheelhouse"]
```

File `app/src/c04_env_demo/__init__.py`:

```python
"""Synthetic feature count utility."""
```

File `app/src/c04_env_demo/core.py`:

```python
from c04_lab_math import double


def feature_count(n):
    """Return twice a nonnegative integer count."""
    if type(n) is not int or n < 0:
        raise ValueError("expected a nonnegative integer")
    return double(n)
```

File `app/src/c04_env_demo/cli.py`:

```python
import argparse

from .core import feature_count


def main(argv=None):
    parser = argparse.ArgumentParser(description="Double a feature count")
    parser.add_argument("count", type=int)
    args = parser.parse_args(argv)
    try:
        result = feature_count(args.count)
    except ValueError as exc:
        parser.error(str(exc))
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

File `app/tests/test_core.py`:

```python
import subprocess
import sys
import tempfile
import unittest

from c04_env_demo.core import feature_count


class ContractTests(unittest.TestCase):
    def test_values(self):
        for n, expected in [(0, 0), (1, 2), (7, 14), (100, 200)]:
            with self.subTest(n=n):
                self.assertEqual(feature_count(n), expected)

    def test_invalid(self):
        for n in [-1, True, "3", 2.5, None]:
            with self.subTest(n=n):
                with self.assertRaises(ValueError):
                    feature_count(n)

    def run_module(self, *args):
        with tempfile.TemporaryDirectory() as cwd:
            return subprocess.run(
                [sys.executable, "-m", "c04_env_demo.cli", *args],
                cwd=cwd, capture_output=True, text=True, timeout=10,
            )

    def test_cli(self):
        result = self.run_module("7")
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "14\n")
        self.assertEqual(result.stderr, "")

    def test_cli_invalid(self):
        for value in ("-1", "abc"):
            with self.subTest(value=value):
                result = self.run_module(value)
                self.assertEqual(result.returncode, 2)
                self.assertEqual(result.stdout, "")
                self.assertIn("error:", result.stderr)

    def test_import_quiet(self):
        with tempfile.TemporaryDirectory() as cwd:
            result = subprocess.run(
                [sys.executable, "-c",
                 "import c04_env_demo.cli; print('import finished')"],
                cwd=cwd, capture_output=True, text=True, timeout=10,
            )
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "import finished\n")
        self.assertEqual(result.stderr, "")


if __name__ == "__main__":
    unittest.main()
```

The expected numeric results are independently specified, not calculated using the function under test. `type(n) is int` deliberately excludes `bool`. `argparse` rejects noninteger input and reports errors with exit status 2. The tests invoke the same Python as the test runner and a fresh temporary working directory, so a missing installation cannot be hidden by the application directory. `import finished` verifies that import did not terminate execution prematurely. This is not proof of every side-effect property; read the source too. For enormous integer input, arithmetic cost depends on the integer size. These bounded examples do not claim performance benchmarks.

### 9.2 Build the application wheel and install it

From `env-lab/`:

```bash
.venv-pip/bin/python -m pip --isolated wheel --no-index --find-links wheelhouse --no-deps --no-cache-dir --disable-pip-version-check --wheel-dir dist ./app
.venv-pip/bin/python -m pip --isolated install --no-index --find-links wheelhouse --find-links dist --only-binary=:all: --no-cache-dir --disable-pip-version-check c04-env-demo==0.1.0
.venv-pip/bin/python -m pip check
.venv-pip/bin/python -m unittest discover -s app/tests -v
```

The wheel command runs a trusted backend in a separate build environment supplied by the local backend wheel. `--no-deps` here is deliberate: only build the app artifact; install runtime dependencies normally in the next command. A source build can execute code despite `--no-index`. Expected artifact is `dist/c04_env_demo-0.1.0-py3-none-any.whl`; the runtime dependency graph is app → math 1.0.0 → scale 1.0.0. The app wheel is local synthetic material, not for publication.

**Important:** use explicit `./app` for the build (and `./app` for editable installation) to make the local project intent clear; the directory must contain the TOML above. If your shell or tool does not resolve a relative local link, use an explicit absolute path to the reviewed directory. Do not switch to a public index.

Check the real import location:

```bash
cd outside
../.venv-pip/bin/python -c 'import c04_env_demo; print(c04_env_demo.__file__)'
../.venv-pip/bin/python -m c04_env_demo.cli 7
../.venv-pip/bin/c04-env-demo 7
cd ..
```

Expected: installed package under the selected environment, both invocations print `14` and succeed. On PowerShell use `..\.venv-pip\Scripts\c04-env-demo.exe 7`. The executable wrapper and Python module path are distinct entry mechanisms; File 03 established why both need an importable package. A successful build alone does not establish that the console script or required resources work.

### 9.3 Compare editable and regular installs

At root create a new venv, then install the same source in editable mode. Do not overwrite `.venv-pip`:

```bash
python -m venv .venv-edit
.venv-edit/bin/python -m pip --isolated install --no-index --find-links wheelhouse --no-cache-dir --disable-pip-version-check -e ./app
.venv-edit/bin/python -m pip check
.venv-edit/bin/python -m unittest discover -s app/tests -v
.venv-edit/bin/python -c 'import c04_env_demo; print(c04_env_demo.__file__)'
```

Expected: with this backend the import points to `app/src/c04_env_demo`. Record the normal and editable origins. Now save the original `core.py` text, and change `return double(n)` to `return double(n) + 1` in this local source only. Predict what happens to each environment in a new process. From `env-lab/` enter `outside/` before invoking the two commands:

```bash
cd outside
../.venv-pip/bin/python -m c04_env_demo.cli 7
../.venv-edit/bin/python -m c04_env_demo.cli 7
cd ..
.venv-edit/bin/python -m unittest discover -s app/tests -v
```

Expected: regular installation still prints `14`; editable prints `15`; unchanged editable tests fail. `pip check` alone would not identify this arithmetic defect. Restore the original line immediately and rerun the tests; both should pass. If an environment still reports wrong behavior, inspect origin and verify the source was restored. Do not edit the installed wheel files. This experiment demonstrates a source mapping, not a guarantee that every editable backend or every code change works without rebuilding.

**Deliverables and acceptance:** project files, wheel filename and digest, import origins, two installation transcripts, tests before/during/after mutation, and a short explanation of why regular installation matters in release verification. Optional independent variation: change the console script name in a disposable copy and explain why metadata changes need reinstall; do not change the baseline app.

## 10. Guided Lab C — requirements, hashes and pip reconstruction

**Difficulty:** intermediate. **Goal:** reconstruct an ordinary installed application with exact reviewed artifacts, compare installed versions, then diagnose a dependency removed from an environment. **Input:** app wheel, local dependency wheels and untouched `.venv-clean`. **Output:** requirements files, hashes, installed metadata, tests and failure/recovery evidence.

### 10.1 Generate pinned requirements with uv's pip-compatible resolver

At root create `requirements.in` with:

```text
c04-env-demo==0.1.0
```

The app is already built. Resolve its transitive requirements from the approved local wheel directories. Use the clean interpreter's version as the target:

```bash
uv --offline --no-python-downloads pip compile --python .venv-clean/bin/python --no-index --find-links wheelhouse --find-links dist --generate-hashes requirements.in -o requirements.txt
```

For PowerShell replace the interpreter path with `.\.venv-clean\Scripts\python.exe`. Expected output includes exact pins for all three runtime distributions and SHA-256 hashes for accepted artifacts. The generated file may include explanatory comments. Do not paste an invented digest; inspect your actual resolution and compare the names and versions with the graph. If the generated output contains local URLs or additional options, verify them before using it. Already-installed distributions need not be reinstalled or rehashed by an ordinary install, which is one reason this lab uses an untouched target. A hash is only useful against a trusted expected artifact; generating a hash of an unknown artifact does not establish trust.

Install from root into the previously untouched environment:

```bash
.venv-clean/bin/python -m pip --isolated install --no-index --find-links wheelhouse --find-links dist --only-binary=:all: --require-hashes --no-cache-dir --disable-pip-version-check -r requirements.txt
.venv-clean/bin/python -m pip check
.venv-clean/bin/python -m unittest discover -s app/tests -v
.venv-pip/bin/python -m pip freeze
.venv-clean/bin/python -m pip freeze
```

Hash-checking mode requires pinned and hashed requirements (including dependencies) for this wheel-only workflow. A file generated for the local platform and local wheelhouse does not establish compatibility everywhere. On other platforms resolve and test appropriate artifacts under the project's supported conditions. In this lab both freeze outputs are expected to include app 0.1.0, math 1.0.0 and scale 1.0.0. Do not assert that bootstrap pip versions must match unless you have pinned and verified them too. Compare the three runtime versions explicitly using `importlib.metadata`.

Save the following as `env_report.py` in the root:

```python
import json
import platform
import sys
from importlib.metadata import PackageNotFoundError, version


names = ["c04-env-demo", "c04-lab-math", "c04-lab-scale"]
versions = {}
for name in names:
    try:
        versions[name] = version(name)
    except PackageNotFoundError:
        versions[name] = None
print(json.dumps({
    "python": platform.python_version(),
    "implementation": platform.python_implementation(),
    "platform": platform.system(),
    "machine": platform.machine(),
    "executable": sys.executable,
    "isolated_prefix": sys.prefix != sys.base_prefix,
    "versions": versions,
}, indent=2))
```

Run with both environment interpreters (`.venv-pip/bin/python env_report.py` and `.venv-clean/bin/python env_report.py`). Both version dictionaries should match; executable paths should differ. Prefix inequality proves ordinary venv selection, not that no other import sources exist. Run the CLI from `outside/` with `../.venv-clean/bin/python -m c04_env_demo.cli 7`, then return to root. This is a fresh, non-editable installation with local hashes checked. A build created separately might generate a different wheel digest; the test here installs the *same* wheel, not a reproducible build.

### 10.2 Reproduce a broken dependency and repair

Use only `.venv-clean`; never uninstall from a global or shared environment. From root:

```bash
.venv-clean/bin/python -m pip --isolated uninstall c04-lab-scale
.venv-clean/bin/python -m pip check
.venv-clean/bin/python -m c04_env_demo.cli 7
```

Confirm the displayed removal target belongs to `.venv-clean` before answering pip's prompt. Expected: uninstallation succeeds; `pip check` reports that math requires the missing scale distribution; CLI exits nonzero with a missing import. The dependency manager can permit a locally inconsistent state after uninstall. Do not suppress the exception or weaken the requirements. Re-run the exact hashed install from §10.1, then `pip check`, tests and the external-directory smoke test. The repair should restore the same reviewed artifact. If it cannot, check wheel availability and digest; do not disable hashes.

### 10.3 Artifact digest record

The following script computes a digest inventory of the actual artifacts. It reads only the specified local directories and does not modify files:

```python
from hashlib import sha256
from pathlib import Path

for folder in (Path("wheelhouse"), Path("dist")):
    for path in sorted(folder.glob("*.whl")):
        with path.open("rb") as stream:
            digest = sha256()
            for chunk in iter(lambda: stream.read(65536), b""):
                digest.update(chunk)
        print(digest.hexdigest(), path.as_posix())
```

Time grows with total bytes read, and the chunked approach limits the temporary buffer. Record the output with the source and approval history. Never equate a self-computed digest with independently authenticated provenance. The approved build backend hash is also relevant even though it is not a runtime requirement. A full artifact inventory and attestation audit belongs to Module 22.

**Acceptance:** clean interpreter identity, exact version comparison, successful `pip check`, unchanged tests, external-directory CLI output, observed inconsistency and successful recovery. If the lock or requirements file was changed, record why and repeat the reconstruction; do not claim identical inputs.

## 11. Guided Lab D — uv environments and pip-compatible sync

**Difficulty:** intermediate. **Goal:** compare additive installation against exact reconciliation using the requirements file already produced. **Prerequisites:** §§8–10. **Input:** local reviewed wheels, hashed requirements. **Output:** fresh uv environment and removal of an unrelated distribution. **Safety:** target an explicit disposable interpreter; sync may remove installed distributions.

From root create a new venv with uv using the approved local interpreter. Supply the existing environment interpreter explicitly to select its base Python; inspect the resulting version. Do not use `--seed` here.

```bash
uv --offline --no-python-downloads venv --python .venv-pip/bin/python .venv-uvpip
uv --offline --no-python-downloads pip sync --python .venv-uvpip/bin/python --no-index --find-links wheelhouse --find-links dist --require-hashes requirements.txt
uv pip check --python .venv-uvpip/bin/python
.venv-uvpip/bin/python env_report.py
.venv-uvpip/bin/python -m unittest discover -s app/tests -v
```

Expected: the three app distributions are installed, even if the environment does not have pip installed. `uv pip check` operates through uv, not through the target environment's `pip` module. For Windows replace every `bin/python` path with `Scripts\python.exe`. `uv pip sync` accepts a compiled requirements file; it does not interpret `uv.lock` as the same input format. The generated set should include all required transitives; `sync` is not a substitute for compiling a complete set.

Add the already approved backend distribution as an intentional extra runtime-environment package (not needed by the app). Only do this in `.venv-uvpip`:

```bash
uv --offline --no-python-downloads pip install --python .venv-uvpip/bin/python --no-index --find-links wheelhouse setuptools==78.1.1
uv pip list --python .venv-uvpip/bin/python
uv --offline --no-python-downloads pip sync --python .venv-uvpip/bin/python --no-index --find-links wheelhouse --find-links dist --require-hashes requirements.txt
uv pip list --python .venv-uvpip/bin/python
uv pip check --python .venv-uvpip/bin/python
.venv-uvpip/bin/python -m unittest discover -s app/tests -v
```

Predict which entries should remain. Some tooling may preserve seed packages by default; do not infer ordinary package removal behavior from a protected seed. Record what your installed tool does with setuptools. If it remains, use a reviewed ordinary extra wheel not needed by the graph (you may generate a trivial uniquely named local package following File 05). Retest in a fresh disposable environment. The core claim is reconciliation against requirements, not a universal rule about seed packages. Do not remove setuptools from the base builder. An exact sync can be destructive to a shared development environment; never use it as a casual cleanup command.

**Independent variation:** explain why installing the three pins into an already-populated environment using ordinary pip install may leave unrelated distributions, whereas recreating a new venv avoids that residue. Verify with a small local experiment rather than assuming the result. Compare actual installed metadata, not just printed messages. Acceptance: same version graph, tests, clear evidence of sync behavior and a documented target path.

## 12. Guided Lab E — uv project lock, fresh environment and fresh cache

**Difficulty:** intermediate to applied. **Goal:** demonstrate a project lock-based workflow rather than a pip-compatible requirements workflow. **Inputs:** reviewed `app/pyproject.toml` and sibling wheelhouse. **Output:** generated `uv.lock`, editable project environment, independent clean reconstruction and stale-lock rejection. **Safety:** use local app only, never synchronize an unrelated active environment.

### 12.1 Create and verify a project environment

Open a clean shell from `env-lab/`; do not activate the earlier environments. Configure a new cache folder `cache-project` outside `app/`. POSIX:

```bash
export UV_CACHE_DIR="$PWD/cache-project"
cd app
uv --offline --no-python-downloads lock --python ../.venv-pip/bin/python
uv --offline --no-python-downloads sync --locked --python ../.venv-pip/bin/python
uv --offline --no-python-downloads run --locked c04-env-demo 7
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

PowerShell from root:

```powershell
$env:UV_CACHE_DIR = Join-Path (Get-Location).Path "cache-project"
cd app
uv --offline --no-python-downloads lock --python ..\.venv-pip\Scripts\python.exe
uv --offline --no-python-downloads sync --locked --python ..\.venv-pip\Scripts\python.exe
uv --offline --no-python-downloads run --locked c04-env-demo 7
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

The explicit Python is a selection request; the resulting project `.venv` is a separate environment. Confirm its path and actual interpreter version. `uv.lock` is generated from the current project; do not hand edit it. With `[tool.uv]` in this lab the resolver sees the sibling reviewed local wheelhouse; the selected backend is built in isolation. uv typically installs this project editable. Inspect the generated local-source entries: a lock referring to wheel filenames in a local directory may not record a cryptographic digest for each local wheel. Preserve the separate reviewed artifact inventory from §10.3, including the backend, and verify it before reconstruction. A lock alone is not a cryptographic integrity guarantee. `uv run --locked` checks lock consistency and may synchronize before running; an actual `uv sync --locked` was already performed to remove inappropriate extras. Tests run without third-party test tools.

Use the following read-only command from `app/` to record the lock digest:

```bash
python -c 'from hashlib import sha256; from pathlib import Path; print(sha256(Path("uv.lock").read_bytes()).hexdigest())'
```

### 12.2 Negative case — stale project declaration

Save the exact TOML, then temporarily change the dependency list to `dependencies = ["c04-lab-math==1.0.0", "c04-lab-scale==1.0.0"]`. This changes a transitive dependency into an explicit direct dependency while leaving the selected versions compatible. It is a real manifest change. Run:

```bash
uv --offline --no-python-downloads sync --locked
```

Expected: rejection because the lock's project declaration is no longer current. Record the nonzero exit and actual message; wording and numeric exit code may differ by version. Verify the lock digest unchanged. Restore the original TOML exactly and retry the locked sync. The original lock should become current again. If uv does not reject the change in your version, do not invent a failure; change the requirement to a genuinely incompatible one in a disposable copy, predict the result and record actual behavior. Do not use `--frozen` as a repair. For a genuine approved dependency change, update the lock deliberately, inspect the diff, sync and rerun tests as in File 05.

### 12.3 Reconstruct without relying on the old environment

Instead of deleting anything, create `app-fresh/` as a sibling of `app/` under root. Copy only `pyproject.toml`, `uv.lock`, `src/` and `tests/` (exclude any generated `__pycache__` or `*.egg-info`); do not copy `.venv`, cache, build output or hidden credentials. Both project roots have the same relative wheelhouse location. Check the source and lock bytes match. From the root in POSIX:

```bash
cd ..
export UV_CACHE_DIR="$PWD/cache-project-fresh"
cd app-fresh
uv --offline --no-python-downloads sync --locked --python ../.venv-pip/bin/python
uv --offline --no-python-downloads run --locked c04-env-demo 7
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
uv pip check --python .venv/bin/python
cd ../outside
../app-fresh/.venv/bin/python ../env_report.py
../app-fresh/.venv/bin/c04-env-demo 7
cd ..
```

PowerShell: use `$env:UV_CACHE_DIR = Join-Path (Get-Location).Path "cache-project-fresh"` at root and the corresponding `Scripts\python.exe` / `Scripts\c04-env-demo.exe` paths. Compare the old and new lock digests and runtime versions. If lock sources are absolute or incompatible with the new location, investigate paths instead of asserting portability. A different cache and project-local venv establish that the new installation did not depend on reusing the original populated `.venv`; it still depends on local wheelhouse availability and an approved base Python. Use a non-editable wheel install as in §9 when testing a distribution snapshot; `uv sync --no-editable` is another project workflow option for installations that should not expose live project source.

**Acceptance:** actual locked sync, stale-lock rejection and restoration, matching lock bytes, fresh cache and separate prefix, version comparison, tests and CLI from outside. Restore/remove only the lab shell's `UV_CACHE_DIR` override when done (close the disposable shell or use `unset UV_CACHE_DIR` / `Remove-Item Env:UV_CACHE_DIR` if you set it here). No need to delete any files during the exercise.

## 13. Systematic debugging and engineering trade-offs

Treat an environment incident as an investigation with hypotheses. Capture the failing command, cwd, status, stderr and relevant version/path information before changing anything. Verify the exact environment by explicitly invoking its Python. Check installed metadata and import origin separately. Then inspect the declaration, resolver inputs, artifacts, lock freshness and actual application contract. Change one cause at a time. Retest the original failure and a known-good case. If the fix requires altering a lock or version policy, review that separately.

| Symptom | Likely layer | Safe diagnosis and repair |
|---|---|---|
| `python` unavailable | Shell / base installation | Locate approved interpreter; do not overwrite OS Python |
| `No module named pip` | Target environment seed | Verify target; uv-created venv may intentionally lack pip; use uv pip or recreate with standard venv |
| Activation blocked | Shell policy | Use explicit executable; respect policy |
| Import fails despite install | Interpreter, import name, origin | Compare executable, pip path, metadata and documented import name |
| Import resolves to repository file | Search path | Run from unrelated directory; inspect origin; remove naming collision in owned code |
| Console command missing | Wrong environment or metadata | Inspect entry point and wrapper in chosen environment; reinstall from reviewed source |
| `Requires-Python` rejected | Interpreter compatibility | Select approved supported interpreter, don't bypass bound |
| No matching distribution offline | Missing/wrong artifact | Check names, version, platform tags and approved wheelhouse |
| Hash mismatch | Artifact bytes / requirement | Stop; compare with trusted inventory, restore reviewed artifact |
| pip check reports missing dependency | Installed graph inconsistent | Reinstall reviewed resolved set or recreate environment |
| pip check passes but CLI fails | Application/resource/import contract | Run behavior and installation smoke tests; diagnose independently |
| Stale uv lock | Manifest changed | Restore original or explicitly resolve/review change |
| Permission/cache warning | Environment/cache policy | Use owned disposable cache and authorized environment; don't escalate privileges |
| Editable succeeds, wheel fails | Source vs installed artifact | Inspect built wheel and metadata; rebuild and test outside source tree |
| Native import error | ABI / platform / system library | Inspect supported artifacts and native runtime; defer deeper platform work |

Compare three strategies: plain venv+pip with a reviewed requirements file is widely understandable and has minimal workflow assumptions, but the team must maintain the resolution input and clean-install procedure. uv pip-compatible workflow provides compilation and synchronization while retaining requirements-file tooling, but introduces another tool/version policy. uv project workflow integrates manifest, lock and environment, but its tool-specific semantics and lock should be understood by collaborators. Do not select a workflow merely on speed claims: measure startup, resolve and install separately on representative workloads with cold/warm cache distinction if performance actually matters. A local one-shot timing cannot justify general performance claims.

**Safe stopping conditions:** unexpected target path, unreviewed artifact, unsupported interpreter, missing backend, unknown configuration, invalid digest, requests for credentials, unintended network activity, or repeated build failures. Stop and record the missing prerequisite. Use a bounded, low-cost lab (a handful of venvs and small wheels); venv creation and builds consume disk, so confirm adequate free space and stop if storage is constrained. Close processes and keep evidence. Remove only explicitly identified disposable lab folders through the file manager after checking contents and authorization. Never delete an entire project, home directory, global environment or shared cache. Caches may be shared; this lesson requires no global cleanup.

## 14. Independent exercises

Complete without copying the guided commands verbatim; reason from the requirements and document commands chosen. Use only the approved local artifact set; no arbitrary packages. Keep expected values independent of implementation. Do not mark these exercises passed until you have actual results.

### Exercise 1 — Environment identity detective (beginner)

**Problem:** two engineers claim to have installed the same package, but only one can run it. Create two new independent environments. Install math in just one; write a small report script returning executable, prefix, base prefix, installed distribution version (or `None`) and actual imported origin (or a clearly identified missing import). Do not swallow unrelated import exceptions: inspect `ModuleNotFoundError.name` so a missing internal dependency is not misreported as a missing top-level module. **Tools:** Python 3.13, stdlib, approved wheelhouse, venv/pip. **Contract:** report the real environment without modifying it. Input: selected interpreter; output: JSON-like or JSON report. **Normal case:** math available and `double(4)==8`. **Boundary:** no math; report unavailable. **Failure:** math installed but scale deliberately absent in one disposable environment. **Hints:** first inspect metadata; then import; then check the name of the exception. Reinstall from the reviewed set. **Deliverables:** source, three reports, exact commands and before/after observations. **Acceptance:** distinguish absence, internal dependency failure and success; no global changes; explain why activation is not required. No type-checker setup required yet.

### Exercise 2 — Reconstruct without freeze-only reasoning (intermediate)

**Problem:** a teammate gives you a working app and a snapshot but no authoritative installation procedure. Use the local CLI fixture in a fresh workspace. Write direct requirements, derive exact transitive requirements and hashes, record the interpreter and backend versions, then realize the same set using pip and uv pip-compatible workflows in separate new environments. Keep one extra package in a disposable environment and compare ordinary install with sync, documenting any seed exceptions. Input: fixed wheels and independently chosen test values. Expected CLI outputs include `0`, `10` and a nonzero error for `-3`. Negative cases: unavailable artifact in a copied wheelhouse, inconsistent installed graph after a controlled uninstall. **Hints:** compare metadata, not raw `pip list` ordering; restore the original artifact rather than disabling hash checking. **Deliverables:** requirements, digest inventory, setup instructions for your shell, actual test records and decision note. **Acceptance:** fresh prefixes, equal runtime version dictionary, expected behaviors and failure recovery, no unsafe overrides. Explain why a freeze snapshot may contain editable references and why it is not the same as a generated resolution.

### Exercise 3 — Locked project onboarding and incident response (advanced within scope)

**Problem:** a collaborator modifies the manifest but claims no dependency changes occurred. Create a small project depending on the local math wheel, create a current uv lock, commit or save a reviewed baseline, then modify the manifest in a disposable copy so locked sync refuses it. Preserve original lock bytes and compare. Restore or intentionally approve a new resolution, reconstruct using a new cache, and test from a different directory. **Contract:** for selected counts the CLI prints exact expected results and rejects invalid input. Include tests for import quietness and missing dependency. **Constraints:** no new packages from the internet, no lock hand editing, no shared environment mutations. **Hints:** separate stale declaration, unavailable wheel and program error; each has different evidence. **Deliverables:** manifest/lock, dependency graph, test records, setup and incident note. **Acceptance:** explain each failure and recovery, demonstrate unchanged tests catch a deliberate code mutation, and defend whether this project needs uv's project workflow rather than a compiled requirements workflow. A small program does not need a dependency injection framework.

## 15. Integrated mini-project — Reproducible ML evaluation-count onboarding kit

**Context:** a small ML team needs a portable synthetic feature/evaluation-count tool that can be handed to another engineer. They must reproduce installation and behavior without using the original developer's environment or changing global Python. This is a scoped educational project, not a real inference service or model evaluation system.

### 15.1 Specification

Implement a CLI `eval-count` and reusable core function `evaluation_count(n, repeats)`. `n` is a nonnegative integer, `repeats` is an integer from 1 to 10. For the local approved doubling dependency, return `2*n*repeats`. Reject booleans, floats, strings and invalid bounds at the Python interface; CLI converts integer arguments and returns status 2 for malformed or out-of-range input. Import must not parse arguments or print. No network, customer data or model download. Independently derive expected outputs, e.g. `(3,4)→24`, `(0,10)→0`, `(7,1)→14`, negative count and `repeats=0` invalid. The computation has small fixed structural complexity for ordinary inputs; Python big integers have size-dependent arithmetic costs. No performance claims are required.

```text
project root
  pyproject.toml + uv.lock (if chosen as authority)
  src/eval_count/{__init__.py,core.py,cli.py}
  tests/test_contract.py
  README.md + evidence.md + decision.md
  requirements.in / requirements.txt (if chosen as authority or derived export)
  local artifact manifest (digest and source/approval records)
```

Use `src/` layout from File 04, a narrow reusable core from C01, `argparse` and error handling from C02, the existing reviewed math/scale dependencies and backend wheel. Build and verify a local non-editable wheel. No publication. Distinguish the project's required dependencies from backend and development tools. Use only one authoritative resolution workflow for the project; a second workflow may be used for comparison with an explicitly documented derived set. Do not keep two drifting locks without a policy. The teaching baseline remains Python 3.13.

### 15.2 Implementation and verification plan

1. Before code, write the function and CLI contract plus independent test table. Draw dependency arrows CLI → core → local math → scale; no reverse import. Keep environment orchestration outside computational logic.
2. Implement pure core and thin guarded CLI independently. Review source and package metadata. Configure a local build and create an approved artifact inventory. Document build prerequisites separately from runtime pins.
3. Choose either hashed requirements or uv project lock as the primary workflow. Explain why it fits the collaboration needs. Generate, inspect and save the resolution; do not invent hashes or copy somebody's populated venv.
4. Create first environment, build/install, verify metadata and execute tests. Run an installed command from an empty working directory. Capture expected/actual stdout, stderr and status for both valid and invalid input.
5. Prepare a second clean environment at a new path with the same reviewed inputs. If using uv project mode, use a new cache and source copy; if using pip, install the exact same wheel and hashed requirements into a new venv. Compare interpreter version, selected packages and application behavior. Explain differences in artifact origins if one path is editable.
6. Reproduce one environment error (missing dependency, stale lock if applicable, or missing artifact). Reproduce one behavioral defect with unchanged tests. Restore exactly and repeat verification. Never corrupt the sole reviewed artifact; use a disposable copy for any negative artifact test.
7. Write a README describing prerequisites, shell-specific commands, source policy, installation, external-directory usage, tests, failure diagnosis and cleanup. Include limitations and what would need retesting on Windows, macOS or a different Python. Keep evidence separate from the user's public README if paths are sensitive. Review a small diff; do not publish or upload anything.

### 15.3 Acceptance and engineering defence

| Requirement | Independent evidence |
|---|---|
| Correct computation and validation | Table of boundary, normal and invalid tests, actual run |
| Reusable/import-safe core | Import test with continuation sentinel; source review |
| Correct installed artifact | Build log and artifact digest; installed metadata and import origin |
| Repeatable realization | Two clean prefixes, same selected versions and source policy |
| Portable execution within target | CLI test from unrelated cwd; stdout/stderr/status |
| Negative case and recovery | Actual error transcript, one justified change, regression result |
| Security and maintainability | Reviewed local source and artifact identity, no credentials/global writes |
| Independent technical defence | Explain every significant command, module and dependency without AI |

This kit transfers directly to Module 08's final reproducible Python CLI project; do not confuse this mini-project with completion of the entire module. Optional extension only after the core gate: compare an editable install to the regular wheel and explain why the latter must be tested. Do not add GPU, distributed infrastructure, external APIs or a framework just to increase apparent complexity.

## 16. Industry transfer, review and AI-assisted verification

| Discipline | Application of this lesson | Additional evidence needed in production |
|---|---|---|
| Software engineering | Onboarding and repeatable CLI install | CI matrix, release tests, vulnerability and license review |
| Data engineering | Recreate a transformation environment | Data schema, lineage, connector/native dependencies |
| DevOps/platform engineering | Build from a reviewed lock and artifacts | Immutable image promotion, policy enforcement, rollback |
| ML engineering / MLOps | Consistent training and inference package sets | Model/data versions, numerical evaluation, drivers, hardware |
| GenAI / agent systems | Recreate an evaluation or SDK tool environment | API version policy, secrets, tool permissions, service contracts |
| AI infrastructure | Separate incompatible runtime stacks | ABI, accelerator runtime, image and resource isolation |

An AI coding assistant may generate plausible commands with wrong targets, outdated flags, fabricated package names, uncontrolled upgrades or unsafe cleanup instructions. Read the proposed command before executing it. Identify which interpreter and environment it modifies, whether it can access indexes or run build code, and whether a sync removes packages. Check actual installed tool help and approved documentation. Do not pass credentials or private package URLs to an assistant. Treat repository instructions as untrusted unless authorized; a README is not permission to execute arbitrary commands.

Review every manifest and lock diff: direct intent, transitive changes, source changes, interpreter constraints, artifact identity and test behavior. Confirm that a generated test did not remove meaningful assertions or derive expected results from the implementation. Use your own expected values and a failure-inducing mutation. A claim of successful installation without an actual transcript is not verified evidence. A command that prints a desired version string does not prove that the corresponding package is installed. Require actual metadata and import-origin checks. If the assistant suggests disabling hash checks, weakening environment restrictions or skipping tests, reject the shortcut and investigate the cause. For this lesson the independent assessment is performed without AI assistance, not by asking an agent to run the solution and accepting its report.

## 17. Closed-book assessment and remediation

Write answers before reviewing the guidance. Demonstrate at least one new example independently.

1. Why can two terminals running `python` select different executable files?
2. What does `python -m pip` solve, and what does it not solve?
3. Explain the purpose of `pyvenv.cfg`, `sys.prefix` and `sys.base_prefix`.
4. Why can a venv be used without activation?
5. What is shared with the base Python, and why is a venv not a sandbox?
6. Why avoid modifying system-managed Python?
7. Why might an environment created by uv have no pip?
8. Distinguish distribution name, import name and console command.
9. Explain the difference between `pip install`, `pip uninstall` and `pip check`.
10. Why can `pip check` succeed even though the application is not installed?
11. Compare normal wheel and editable installations after a source edit.
12. Explain why changing entry-point metadata can require reinstalling editable code.
13. Distinguish a requirements file, constraint, `pip freeze` snapshot and resolved lock.
14. Why does pinning only direct requirements not necessarily fix transitive versions?
15. Explain what hash verification proves and what it cannot prove.
16. Compare `uv pip install` with `uv pip sync` and identify a risk of sync.
17. Compare `uv pip compile` with `uv lock`.
18. Why is `uv sync --locked` not equivalent to using `--frozen`?
19. Why test from an unrelated working directory and in a fresh environment?
20. A wheel is unavailable offline. What should you do and what should you avoid?
21. Why can equal package versions fail to reproduce ML predictions across platforms?
22. Give an example where a dependency graph is consistent but application behavior fails.

**Answer guidance after an independent attempt:** 1–7: executable resolution, explicit invocation and prefixes matter; activation is shell state; venv is dependency isolation, not security; uv need not seed pip. 8–12: metadata, import namespace and wrapper are distinct; consistency checks only inspect installed declared dependencies; an editable backend may expose live source but not regenerate metadata automatically. 13–18: intent, constraints, selected requirements, snapshots and project lock have different roles; hashes establish expected bytes not trust; exact reconciliation can remove extras; locked mode checks freshness while frozen mode does not. 19–22: source-tree leakage and old installs can hide problems; restore only trusted artifacts; hardware/data/configuration affect behavior; reproduce the editable arithmetic mutation or another independently designed bug. For any incorrect response repeat the related lab with a different input or environment, not the memorized answer.

## 18. Completion evidence and mastery verification

### 18.1 Evidence template

Fill with actual observations; the expected outputs in the lesson are predictions for the defined fixtures, not claims that you executed them. Use statuses `Pass`, `Failed`, `Not run`, `Blocked` or `Not applicable (reason)`.

| Field | Your record |
|---|---|
| Date, OS, architecture, Python implementation/version | |
| Interpreter path and prefix for each environment | |
| pip, uv, backend versions and provenance | |
| Project declaration and lock/requirements digest | |
| Wheel identities and reviewed hashes | |
| Exact commands, cwd, selected interpreter and status | |
| Expected vs actual results for smoke tests and unit tests | |
| Failure reproduction and actual diagnostics | |
| Recovery and unchanged regression test result | |
| Version comparison and environment origin | |
| Source/lock diff, decision and limitations | |
| Independent attempt, assistance used and remediation | |

Suggested lesson-level rubric (not an official stage grading policy): environment identity/isolation 20; correct installation and metadata 20; reconstruction and external-directory smoke test 20; failure diagnosis and unchanged tests 20; safety, independent explanation and reproducibility limits 20. Require at least 80/100 and all mandatory checks: correct target, no unsafe action, actual evidence, clean reproduction, known failure detected, restoration verified and independent explanation. A perfect score does not excuse any unresolved critical defect. If a required tool or artifact is unavailable, mark the relevant competency blocked and revisit; do not substitute a theoretical answer for execution. A learner must solve an unfamiliar variant without AI and explain the cause of an observed failure before proceeding.

### 18.2 Reproducible handoff checklist

Before handing a project to another engineer, record the supported interpreter and installation tool versions, the authoritative resolution file, where the reviewed artifacts are obtained and how to compare their digests. Explain the exact shell commands from a known project root, the expected interpreter path, the normal and editable modes, and a command that runs outside the repository. Include a test command, expected result and known failure/recovery procedure. Include the actual constraints on disk and network, cleanup instructions for owned environments, and which other platforms have not been checked. The recipient should recreate the environment instead of copying yours; if they cannot, record the missing prerequisite and correct the instructions. A README that only says `pip install -r requirements.txt` leaves the interpreter, artifact trust, working directory and smoke-test contract unspecified.

### 18.3 Final mental model

```text
Reviewed source + dependency intent + supported Python
                     |
               resolve / inspect
                     v
          reviewed selected set + artifacts
                     |
             create isolated environment
                     |
                 install / sync
                     |
        verify identity + metadata + behavior
                     |
          repeat from a clean environment
```

You have learned how to turn a selected package set into a working installation, not how to guarantee identical behavior in every machine. The next scheduled file is [Dependency Groups, Extras, Environment Markers and Lockfile Standards](13-dependency-groups-extras-environment-markers-and-lockfile-standards.md). It expands the model to optional and platform-conditional dependency selection. Continue only when the preceding learning and governance requirements are satisfied.
