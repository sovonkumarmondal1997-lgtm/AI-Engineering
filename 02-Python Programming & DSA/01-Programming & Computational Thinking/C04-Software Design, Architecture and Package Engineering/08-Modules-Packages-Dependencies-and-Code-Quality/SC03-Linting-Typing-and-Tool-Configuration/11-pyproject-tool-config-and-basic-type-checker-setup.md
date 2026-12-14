# pyproject Tool Configuration and Basic Type-Checker Setup

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC03-Linting-Typing-and-Tool-Configuration/`  
**File:** `11-pyproject-tool-config-and-basic-type-checker-setup.md`  
**Scheduled position:** Category 11/77 · Module 11/19 (original filename numbering retained)  
**Baseline:** Python 3.13; uv 0.10.0, Ruff 0.15.0 and mypy 1.19.1 are the selected teaching versions, not claims about the latest releases.  
**Learning mode:** Theory → worked example → guided experiments → independent exercises → integrated project → assessment → mastery.

## 1. Purpose and measurable learning objectives

In the preceding lessons, you learned to create a package, declare and resolve dependencies, establish an isolated environment, lint and format Python code, and describe contracts with type annotations. You can now write code that works on your computer. The next engineering problem is making it possible for another developer to apply the same quality policy to the same project without guessing which commands and settings you used.

Consider two developers maintaining a model-evaluation utility. One runs a linter on `src/`, another runs it on the whole repository. One checks Python 3.13 compatibility, the other assumes Python 3.10. One checks untyped function bodies; the other does not. Their programs may be identical, yet they report different quality results. A centralized configuration file makes the intended policy explicit. A controlled environment and standard commands make it reproducible. Neither replaces tests of the program's intended behavior.

This lesson completes the foundational code-quality subcategory. It is not a second lesson on Python type theory or on individual Ruff rules. Instead, it integrates the existing tools into a maintainable project-level workflow that later testing, packaging, refactoring and CI/CD work can reuse.

After completing the lesson, independently demonstrate that you can:

1. Separate standardized metadata, build requirements, development dependencies and tool-specific settings within `pyproject.toml`.
2. Explain how Ruff and mypy find, parse and interpret configuration, including differences in precedence and file selection.
3. Configure both tools for a deliberate Python version and project layout, without confusing analysis targets with the actual interpreter.
4. Select code to check, including tests and explicitly justified exceptions for generated artifacts.
5. Interpret a lint violation, a formatting difference, a static interface mismatch and a configuration failure as distinct problems.
6. Introduce stricter type-checking policies incrementally and verify the scope of a per-module override.
7. Run the checks from a consistent, locked environment; demonstrate that missing tools, broken configuration and incorrect behavior are not accepted as success.
8. Review configuration changes, document their consequences and defend the quality policy without assistance.

## 2. Prerequisites, learning sequence and boundaries

| Required knowledge | Readiness check | Remediation if missing |
|---|---|---|
| Functions, arguments, return values, exceptions and basic classes (C01, C02) | Explain `def double(n: int) -> int` and the difference between a return and a print. | Revisit function contracts, validation and exception handling. |
| Module imports and `src/` layout (08.01–04) | Locate the import package in a small installed project. | Reproduce an import from outside its repository. |
| TOML, dependency requirements, locks and environment selection (08.05, .06, .08, .13) | Explain why changing a manifest can invalidate a lock; locate the interpreter. | Revisit the relevant locked installation lab. |
| Ruff (08.07) | Distinguish an unused import from a behavioral bug. | Run a minimal linter and formatter experiment in an approved environment. |
| Basic typing and mypy (08.09) | Predict the runtime behavior of `double("2")` if the function only multiplies by two. | Revisit annotations, static diagnostics and boundary validation. |

The roadmap places Module 08 before the deeper Module 11 typing and Module 09 testing lessons. You need only the introductory typing and simple `unittest` techniques presented here; you are not expected to have mastered protocols, variance, complex test fixtures or advanced CI systems. Use those subsequent modules to deepen the same project later.

Study in four sessions: first read Sections 3–6 and predict the settings; second reproduce the clean project and quality checks; third introduce the controlled failures and compare configuration policies; fourth implement the independent tasks and verify mastery. Allow approximately 4–6 hours for the core learning and extra time for the project and remediation. This is a planning estimate, not a gate.

**Scope boundary:** advanced Ruff plugins and preview rules, Pyright-specific policies, advanced mypy plugins, custom type stubs, complex monorepo configuration, CI provider syntax, security scanning and release matrices belong in their designated lessons. The lesson uses mypy because the roadmap and preceding typing lesson selected it; there is no requirement to install two checkers for one policy.

If the required tools are unavailable, complete theory, configuration inspection and runtime labs first. Record the static checks as **not run**, arrange an authorized environment that can execute the specified versions, and complete those checks before declaring mastery. All command outputs below are expected patterns or exercises to observe, not records of your execution.

## 3. The configuration problem from first principles

### 3.1 Policy, implementation and evidence

A **policy** describes the conditions we intend to enforce. A **configuration** expresses some of that policy in a format a tool understands. A **tool implementation** interprets the file and performs the checks. **Evidence** is an observation that a specific command really applied the intended policy to the intended inputs. The words are related, but not interchangeable.

For example, a project may require that every public computational function has an explicit input and return type. The configuration may enable `disallow_untyped_defs` for its import package. Mypy analyzes the selected modules and may report an unannotated definition. You still need to inspect which modules were checked and whether the annotation actually describes the behavior. A type hint saying `int` is not input validation.

```text
Version-controlled project files
       |
       +-- pyproject.toml ---> metadata / dependencies ---> installer / resolver
       |                 |
       |                 +-- Ruff policy ---> source discovery ---> lint / format results
       |                 |
       |                 +-- mypy policy ---> module discovery ---> type results
       |
       +-- uv.lock ----------> resolved dependency environment
       |
       +-- Python source + tests -------------------------------> runtime results
                              |
                              v
                   Review outputs, scope, versions, exit status
```

The five quality layers remain independent: formatter, linter, static type checker, tests, and manual review. A shared configuration reduces avoidable variation, but it cannot turn a superficial rule into a complete correctness specification.

### 3.2 What centralization gives you — and what it cannot give you

| Practice | Benefit | Limitation |
|---|---|---|
| One repository-root `pyproject.toml` | Review metadata and shared policy in one change. | Each tool still has its own grammar and discovery rules. |
| One supported analysis target | Consistent language assumptions for the project. | Does not install or select that interpreter. |
| Versioned dependency group plus lockfile | Recreate the intended tool environment. | OS, platform, cache, index and interpreter differences remain. |
| Explicit source selection | Makes the intended scope inspectable. | Imported code can be analyzed beyond the initial selection. |
| Read-only verification commands | Avoid automatically rewriting files during acceptance. | A green command can still have checked no relevant source. |
| Recorded tests and negative controls | Demonstrates the gate actually detects known defects. | Does not prove the absence of all bugs. |

Centralization does not require a universal configuration system. Very small scripts can use command-line flags while exploring a policy. A maintained package benefits from putting stable choices under version control. A monorepo with independently supported products may legitimately require several configurations. Start with the least complex policy that covers the actual code and failure risks.

### 3.3 Three different versions to keep straight

- **Runtime interpreter version:** obtained from `python --version` and `sys.executable`; governs actual execution.
- **Supported Python requirement:** `requires-python` in project metadata; declares which interpreter versions the distribution intends to support and allows installers to make compatibility decisions.
- **Analysis target:** `target-version` for Ruff and `python_version` for mypy; controls their language and compatibility assumptions. The tools themselves also have versions and supported host environments.

A developer can run a checker under Python 3.13 while analyzing source for Python 3.12. Conversely, declaring Python 3.13 support does not prove that the source runs there. If a project supports several versions, choose a minimum analysis target appropriate to its source policy, and separately execute tests in each supported runtime environment. Platform-specific branches may require additional analysis. Do not claim a matrix was tested because one target flag was changed.

## 4. `pyproject.toml`: one syntax, multiple schemas

### 4.1 Tables, keys, values and ownership

TOML is a text format for structured configuration. A table organizes key-value pairs; a dotted table path creates nested structure. Strings are quoted, booleans are lowercase and arrays use brackets. A double-bracket table creates an entry in an array of tables. The spelling of a field is part of the consumer's schema, not a general Python convention.

| Table | Responsible consumer | Example purpose |
|---|---|---|
| `[build-system]` | Build frontend and backend protocol | Declare setuptools and the build backend. |
| `[project]` | Packaging metadata | Distribution name, version, Python requirement and runtime dependencies. |
| `[dependency-groups]` | Compatible development tools | Pin quality tooling for development without adding runtime requirements. |
| `[tool.setuptools.packages.find]` | setuptools | Discover packages under `src/`. |
| `[tool.ruff]` | Ruff | File discovery and general settings. |
| `[tool.ruff.lint]`, `[tool.ruff.format]` | Ruff | Lint and format policies. |
| `[tool.mypy]` | mypy | Static checking and discovery policies. |
| `[[tool.mypy.overrides]]` | mypy | One module-specific policy entry. |

A TOML parser does not know which tools are installed, whether their schema accepts particular keys, or whether a configured scope contains production code. It can only establish syntax and produce data. For a real configuration, use three separate checks: TOML parsing, tool acceptance, and a behavioral probe that demonstrates the policy takes effect.

### 4.2 The complete baseline configuration

Use this file in the disposable project constructed in Section 7. The name `c04-policy-demo` is a local teaching distribution; it is not a package to find or publish on a public index. The import name is `c04demo`. The application needs no third-party runtime library. The build backend and development tools are pinned for the exercise. The selected project Python range is intentionally limited to the teaching minor version; support for all patch releases is a declared goal, not a tested fact.

**File: `pyproject.toml`**

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-policy-demo"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = []

[dependency-groups]
dev = ["ruff==0.15.0", "mypy==1.19.1"]

[tool.setuptools.packages.find]
where = ["src"]

[tool.ruff]
target-version = "py313"
line-length = 88
src = ["src"]
include = ["*.py", "*.pyi"]
extend-exclude = ["generated", "build", "dist"]
force-exclude = true
fix = false
unsafe-fixes = false

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F", "I"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"

[tool.mypy]
python_version = "3.13"
files = ["src", "tests", "quality_gate.py"]
mypy_path = "$MYPY_CONFIG_FILE_DIR/src"
exclude = ['(^|/)(generated|build|dist)(/|$)']
check_untyped_defs = true
warn_unused_ignores = true
warn_return_any = true
warn_unused_configs = true
ignore_missing_imports = false

[[tool.mypy.overrides]]
module = "c04demo.*"
disallow_untyped_defs = true
```

Use this full file rather than appending another `[tool.ruff]` or `[tool.mypy]` table to one that already exists. In a real project, merge settings into the existing tables and review the diff. A duplicate table can make the entire manifest unparsable.

### 4.3 Parse the file safely

Run the following from the project root after saving the manifest. It uses Python's standard library, requires no checker and does not execute the Python modules described by the file.

```python
# Execute in a fresh Python REPL from the project root.
import tomllib
from pathlib import Path

with Path("pyproject.toml").open("rb") as handle:
    config = tomllib.load(handle)

print(config["project"]["requires-python"])
print(config["tool"]["ruff"]["target-version"])
print(config["tool"]["mypy"]["python_version"])
print(config["tool"]["mypy"]["overrides"][0]["module"])
```

Expected output:

```text
>=3.13,<3.14
py313
3.13
c04demo.*
```

Interpret the nested dictionary: `config["tool"]["mypy"]` contains the global policy, while `overrides` is a list. The target is a string, not a floating-point number. Python `3.13` is a version identifier; comparing it as a decimal number is inappropriate.

The `rb` mode is required by `tomllib.load`. If the parser raises `TOMLDecodeError`, fix the syntax before attempting tool-specific checks. Restrict parsing to a small trusted local file. A parsed dictionary is not a schema validator and must not be used as proof that a tool recognizes every field.

## 5. Ruff configuration: discovery, formatting and linting

### 5.1 Read the baseline as a policy

| Setting (within the Ruff tables) | Meaning | Why selected here |
|---|---|---|
| `target-version = "py313"` | Target Python language version. | Align the source policy with Python 3.13. |
| `line-length = 88` | Desired line width used by formatting and relevant lint rules. | Consistent readable code; not a guarantee every line is ≤88 characters. |
| `src = ["src"]` | Roots used in identifying first-party modules, notably for import categorization. | The import package lives under `src/`. This is not a runtime import path or the list of files to lint. |
| `include = ["*.py", "*.pyi"]` | File patterns eligible for recursive discovery. | Narrow this exercise to Python source and stubs; notebooks and Markdown are not silently promised coverage. |
| `extend-exclude = [...]` | Add exclusions without replacing the standard exclusions. | Omit generated fixture and build outputs, not application source or tests. |
| `force-exclude = true` | Respect configured exclusions even for explicitly supplied paths. | Consistent exclusion behavior for direct-file and recursive checks. |
| `fix = false` | No automatic lint repair by default. | Acceptance checks must not repair the submission while judging it. |
| `unsafe-fixes = false` | Do not automatically permit potentially behavior-changing fixes. | Changes need independent review. |
| `lint.select = [...]` | Establish the rule set. | Roadmap baseline E4, E7, E9 and F, plus import organization I from File 07. |
| `format.quote-style`, `format.indent-style` | Formatting preferences. | Double quotes and spaces chosen for consistency. |

Rule prefixes select families of checks, not all possible correctness requirements. F401 detects an unused import; I rules organize imports. `E501` is not selected by this baseline merely because `line-length` is set. Ruff's formatter and linter are separate operations. A formatting check does not automatically run the linter or vice versa.

`include` replaces the relevant default selection; `extend-include` adds patterns instead. `exclude` replaces the configured exclusion list; `extend-exclude` extends it. Ruff uses glob-style patterns, not the regex syntax used by mypy's `exclude`. The presence of a path in an exclusion must be justified. A generated file that actually executes in production needs its own review and verification strategy; the lab's excluded file is a non-executed synthetic fixture only.

### 5.2 Which configuration actually applies?

Ruff can discover `pyproject.toml` with a `[tool.ruff]` section, `ruff.toml` or `.ruff.toml`. For each analyzed source file, it normally chooses the nearest relevant configuration along the directory hierarchy. In the same directory, `.ruff.toml` takes priority over `ruff.toml`, which takes priority over `pyproject.toml`. It does not implicitly merge parent and child policy. A child can explicitly extend a base policy via `extend` if that is an intentional design. If no project configuration applies, user-level or built-in defaults may be used.

```text
project/pyproject.toml             root policy
project/src/c04demo/core.py        normally root policy
project/tests/ruff.toml            nearer policy, if present
project/tests/test_core.py         normally nearer tests policy
```

A command-line configuration path makes Ruff use that explicit file; path-based settings in that mode are interpreted relative to the current working directory. Command-line setting overrides can change the configuration; for example `--select F401` narrows the effective rule set to that rule. This is useful for diagnosis but is not equivalent to the project gate. Prefer a repository-root working directory and explicit configuration path for acceptance commands. `ruff.toml` uses the equivalent unprefixed tables (`[lint]`, `[format]`) rather than `[tool.ruff.lint]`.

### 5.3 Inspect, don't guess

In the activated development environment, use:

```bash
python -m ruff --version
python -m ruff check . --config pyproject.toml --show-files
python -m ruff check src/c04demo/core.py --config pyproject.toml --show-settings
python -m ruff check . --config pyproject.toml --no-fix
python -m ruff format --check . --config pyproject.toml
```

`--show-files` reports the discovered targets; look for both application and tests. `--show-settings` displays effective settings for a given Python file. It does not certify all files in a project. `--no-fix` explicitly keeps the lint check read-only for the source. `format --check` reports whether files need formatting without writing them back. Tool caches can still be created; read-only here refers to source/configuration changes, not the absence of all filesystem writes.

Expected results for a clean, correctly configured project: all intended files appear; no selected lint violation remains; the formatting check reports no required reformatting. Diagnostic phrasing and counts may vary by version. Ruff lint conventionally returns 0 for no remaining findings, 1 for findings, and 2 for a configuration/usage/internal failure. The formatter's check mode returns nonzero for formatting differences or errors. Never interpret every nonzero result as a simple lint violation; read the message.

If running `python -m ruff` is not supported in the installed packaging environment, use the Ruff executable in that same environment and verify its identity. Do not switch silently to an arbitrary executable from the global PATH.

## 6. Mypy configuration: module discovery, diagnostics and strictness

### 6.1 How a checker uses the policy

Mypy analyzes source without normally executing the application's main function. Conceptually it parses syntax, maps files to module names, follows relevant imports and type information, builds an understanding of declarations and inferred types, and checks operations against those types. Plugins may execute code as part of tooling; do not enable untrusted plugins. A simplified flow is sufficient for now:

```text
Configured initial paths + module search roots + installed type information
                                |
                                v
                     Parse and resolve names/imports
                                |
                                v
                       Apply global / module policy
                                |
                                v
                    Infer and check type relationships
                                |
                                v
                       Diagnostics + process status
```

The initial source list and the set of imported modules are not identical. A module excluded during recursive discovery can still be encountered as an import. Mypy analyzes a program's type relationships, not merely individual independent text files. A linter's file glob should not be assumed to work as a mypy module pattern.

### 6.2 Read the baseline settings

| Setting | Meaning and rationale |
|---|---|
| `python_version = "3.13"` | Select Python 3.13 as the type-checking target, independently of the host interpreter. |
| `files = [...]` | Initial source paths when no targets are supplied on the command line. Include tests and gate code so that their interfaces are not exempt by accident. |
| `mypy_path = "$MYPY_CONFIG_FILE_DIR/src"` | Additional search root for mypy. The special variable anchors the path to the selected configuration's directory instead of the caller's working directory. It does not modify Python runtime `sys.path`. |
| `exclude = [...]` | Regular expression used when recursively discovering paths. This pattern excludes generated and build directories; the path separator is `/` for the regex. |
| `check_untyped_defs = true` | Analyze bodies of otherwise unannotated functions; unknown inputs can still have `Any`-like behavior. |
| `warn_unused_ignores = true` | Identify obsolete `# type: ignore` comments; remove a suppression when the issue is resolved. |
| `warn_return_any = true` | Detect an `Any` return leaking from a function with a more specific declared return type. |
| `warn_unused_configs = true` | Diagnose override sections that do not match processed modules; use `--no-incremental` for this investigation. |
| `ignore_missing_imports = false` | Do not hide unresolved imports across the project. |
| `module = "c04demo.*"` in an override | Match the import package and its submodules by module name, not a file glob. |
| `disallow_untyped_defs = true` in an override | Require fully annotated definitions in the selected application package. This tightens the policy without weakening other code. |

The config contains no global disabling of import, return-type, argument-type or optional-value checks. It intentionally leaves some stricter optional checks for later lessons. Increasing coverage is preferable to blindly turning on every option or disabling diagnostics just to obtain a green report.

**Regex versus glob:** the mypy pattern `'(^|/)(generated|build|dist)(/|$)'` uses alternatives and component boundaries. It matches `generated/a.py` and `src/generated/a.py`, but not `src/regenerated/a.py`. Single-quoted TOML strings are useful for literal regular expressions with backslashes; double-quoted strings require proper escaping. Check both the syntax and the intended match set.

### 6.3 Discovery and precedence: different from Ruff

Mypy selects one configuration file, normally starting from its working directory and searching upward as documented for the installed version, with user-level fallbacks when applicable. The standard local candidates include `mypy.ini`, `.mypy.ini`, `pyproject.toml` containing `[tool.mypy]`, and `setup.cfg` containing `[mypy]`. In the same directory, `mypy.ini` wins over `pyproject.toml`. Do not rely on implicit merging. An explicit `--config-file pyproject.toml` selects the intended file.

A second concept is precedence *within the selected policy*. From higher to lower, inline configuration, exact module overrides, unstructured wildcard overrides (order-dependent), structured wildcard overrides (more-specific wins), command-line options, and top-level options can affect the effective setting. Not every setting is permitted per module; `python_version`, `files`, `mypy_path` and `exclude` are global. Treat `[[tool.mypy.overrides]]` as an array of tables and use fully qualified import names. Avoid ambiguous overlapping overrides; they increase review cost.

For repeatable checks:

```bash
python -m mypy --version
python -m mypy --config-file pyproject.toml --no-incremental
python -m mypy --config-file pyproject.toml src/c04demo
python -m mypy --config-file pyproject.toml --no-incremental -v src/c04demo
```

The first checking command uses the configured `files`. The second checking command explicitly narrows initial targets to `src/c04demo`; imported modules may still be analyzed. The verbose invocation is for diagnosis: inspect configuration identity, source-to-module mapping and relevant search paths; output details depend on the version. It can expose local paths, so redact before sharing.

A command-line path naming an excluded file explicitly can bypass mypy's discovery exclusion. The exclusion is not a security mechanism or a reliable way to suppress an imported module. Do not use global `ignore_missing_imports = true` to repair missing dependencies: identify the correct interpreter, install reviewed dependencies or stubs, or correct the package's public contract.

### 6.4 Basic strictness is a decision, not a score

| Approach | When useful | Cost or risk |
|---|---|---|
| Default mypy behavior | Initial discovery of a previously untyped project. | Untyped areas may not receive meaningful checking. |
| `check_untyped_defs` with selected warnings | Start a maintainable migration without requiring every function annotation at once. | Type information remains incomplete where unknown inputs propagate. |
| Stronger per-module policy | Enforce contracts for new or critical components without blocking all unrelated legacy work. | Review and maintain override scope and module naming. |
| `--strict` | Explore a more comprehensive preset for a well-typed module. | Preset composition changes between tool releases and may require additional work. |

`--strict` is a collection of checks rather than an alternative Python type system. Inspect `python -m mypy --help` for the exact installed release; use the baseline's explicit flags so the intended policy is visible. A successful exploratory strict run is not required to complete the guided lab. Do not set `strict_optional = false` or enable `Any`-based escape hatches to make errors disappear. Correct the behavior or contract, or document a narrow justified exception with evidence and a removal condition.

## 7. Guided Lab A — Assemble a reproducible quality-policy project

**Difficulty:** beginner → intermediate. **Purpose:** construct a project where tool configuration, runtime installation and functional verification can be inspected independently. **Prerequisites:** Sections 3–6 and Module 08's packaging lessons. **Input:** synthetic event counts as integers or CLI arguments. **Output:** the number of events after doubling; nonnegative counts only. **Constraints:** no real datasets, external APIs, credentials, GPU or privileged access; use a new disposable folder, not the curriculum repository.

### 7.1 Directory structure and contracts

Create `policy-lab/` somewhere you own. Within it create the following files (the manifest is exactly Section 4.2). This is a temporary exercise tree, not an addition to the curriculum tree.

```text
policy-lab/
├── pyproject.toml
├── quality_gate.py                 (created in Section 11)
├── src/
│   └── c04demo/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
├── tests/
│   ├── __init__.py
│   └── test_core.py
└── generated/
    └── probe.py                    (temporary, deliberately defective)
```

Create both `__init__.py` files empty. The latter makes the test package name explicit and helps avoid duplicate top-level module names. Do not place files named `typing.py`, `unittest.py`, `mypy.py` or `ruff.py` in the project. The package is a regular import package; no namespace-package mechanism is needed.

The reusable core must accept nonnegative integers, reject booleans and other values at its boundary, return the doubled integer, and perform no I/O. The CLI is responsible for parsing command-line input, printing the result and representing invalid input as a nonzero exit. The core does not import the CLI.

**File: `src/c04demo/core.py`**

```python
# file: src/c04demo/core.py

def require_count(value: object) -> int:
    if isinstance(value, bool) or not isinstance(value, int) or value < 0:
        raise ValueError("count must be a nonnegative integer")
    return value


def double_count(count: int) -> int:
    return require_count(count) * 2
```

**File: `src/c04demo/cli.py`**

```python
# file: src/c04demo/cli.py
import argparse

from c04demo.core import double_count, require_count


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Double a count.")
    parser.add_argument("count", type=int)
    args = parser.parse_args(argv)
    count: object = args.count
    try:
        result = double_count(require_count(count))
    except ValueError as exc:
        parser.error(str(exc))
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`argparse` converts valid numeric text to an integer. The core still validates its public argument, because it can also be used by callers other than the CLI. The direct call to the validator (rather than a helper that only forwards the argument) keeps the dependency visible. The additional explicit validation of the dynamic CLI value makes its transition from `object` to `int` visible to the checker. A second inexpensive validation in the core is a deliberate choice for this boundary demonstration. If the cost matters in a measured high-volume workload, revisit internal/public interfaces and remove only truly redundant checks after establishing tests.

**File: `tests/test_core.py`**

```python
# file: tests/test_core.py
import subprocess
import sys
import unittest

from c04demo.core import double_count, require_count


class CountTests(unittest.TestCase):
    def test_known_values(self) -> None:
        for count, expected in [(0, 0), (1, 2), (7, 14), (12, 24)]:
            with self.subTest(count=count):
                self.assertEqual(double_count(count), expected)

    def test_bad_boundary_values(self) -> None:
        bad_values: list[object] = [-1, True, False, "2", 2.0, None]
        for value in bad_values:
            with self.subTest(value=value), self.assertRaises(ValueError):
                require_count(value)

    def test_public_function_rejects_negative(self) -> None:
        with self.assertRaises(ValueError):
            double_count(-1)

    def test_cli_success(self) -> None:
        run = subprocess.run(
            [sys.executable, "-m", "c04demo.cli", "7"],
            capture_output=True,
            text=True,
            timeout=15,
        )
        self.assertEqual(run.returncode, 0)
        self.assertEqual(run.stdout, "14\n")
        self.assertEqual(run.stderr, "")

    def test_cli_failure(self) -> None:
        for raw in ["-1", "oops"]:
            with self.subTest(raw=raw):
                run = subprocess.run(
                    [sys.executable, "-m", "c04demo.cli", raw],
                    capture_output=True,
                    text=True,
                    timeout=15,
                )
                self.assertNotEqual(run.returncode, 0)
                self.assertEqual(run.stdout, "")
                self.assertIn("error:", run.stderr)

    def test_import_is_quiet(self) -> None:
        run = subprocess.run(
            [sys.executable, "-c", "import c04demo.cli; print('imported')"],
            capture_output=True,
            text=True,
            timeout=15,
        )
        self.assertEqual(run.returncode, 0)
        self.assertEqual(run.stdout, "imported\n")
        self.assertEqual(run.stderr, "")


if __name__ == "__main__":
    unittest.main()
```

The tests deliberately calculate expected values independently as literals, not with the same formula as the implementation. A success signal after importing is required so a silent early exit cannot masquerade as import safety. `timeout=15` limits each small subprocess; no command uses a shell to interpret user-supplied text. A higher timeout may be needed on a slow machine, but record the change rather than weakening the expected functional results.

**File: `generated/probe.py`** (only for file selection experiments; never import or run it):

```python
# file: generated/probe.py
import math

bad_count: int = "not a count"
```

This file is valid Python syntax but deliberately contains an unused import and incompatible assignment. It is a synthetic stand-in for out-of-scope generated material, not production code. We will verify that scope selection is intentional instead of assuming exclusions work.

### 7.2 Establish the development environment

Before running checks, create `quality_gate.py` from Section 11 (the manifest's mypy `files` includes it). In a new shell in the root of `policy-lab`, use the known Python 3.13 interpreter. The preferred workflow reuses the uv project method taught in Files 05, 08 and 13. Obtain uv and package artifacts through approved sources. The commands may download dependencies; use an authorized network or a reviewed local cache/index. No credentials belong in the manifest.

```bash
uv --version
python --version
uv python find 3.13
uv lock --python 3.13 --no-python-downloads
uv lock --check
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-sync --no-python-downloads python -c "import sys; print(sys.executable); print(sys.version)"
uv run --locked --no-sync --no-python-downloads python -m ruff --version
uv run --locked --no-sync --no-python-downloads python -m mypy --version
```

`uv lock` resolves declared dependencies (including the dev group). `uv sync --locked` verifies consistency and synchronizes the environment; the default `dev` group is included unless group policy overrides it. `--no-python-downloads` prevents uv from fetching an additional interpreter; stop if an approved Python 3.13 interpreter is missing. `uv run --locked --no-sync` is used only after the explicit sync in this workflow; it runs against the existing environment without synchronizing packages. Do not assume it validates installed contents simply because it accepts the lock. For the gate invocation below we instead use `uv run --locked`, which can synchronize the environment as needed. Record any network access and lock changes. Review the lock and the dependency origins before accepting them.

Activation is optional. For POSIX shells use `source .venv/bin/activate`; for PowerShell use `.venv\Scripts\Activate.ps1` if permitted by local policy. If activation is restricted, use the full interpreter path (`.venv/bin/python` on POSIX, `.venv\Scripts\python.exe` on Windows) or the uv commands. Never bypass an organization's shell security policy just to activate a virtual environment. With an active environment, `python` in the rest of this lesson refers to its interpreter.

Alternative pip workflow, only in a **separate copy** of the lab so two managers are not altering the same environment:

```bash
python -m venv .venv
# Activate the environment using the appropriate command above.
python -m pip install -e .
python -m pip install --group dev
python -m pip check
```

The pip dependency-group command requires a compatible pip version (the teaching version is 25.1.1). This installs the declared versions but does not by itself lock all transitive dependencies. For a reproducible pip workflow, reuse the reviewed pinned and hashed requirements method from File 08. Do not claim equivalent environment reproduction merely because two direct tool versions match.

### 7.3 Establish a baseline of actual behavior

With the installed project available in the intended environment, run:

```bash
python -c "import sys, c04demo; print(sys.executable); print(c04demo.__file__)"
python -m c04demo.cli 7
python -m c04demo.cli -1
python -m c04demo.cli oops
python -m unittest discover -s tests -t . -v
```

Expected: the package location is the intended editable source (or the installed copy if using a regular wheel); `7` prints `14` and exits successfully; invalid inputs exit nonzero with a diagnostic; all six test methods pass. For POSIX, read `$?` immediately after a command with `echo $?`; in PowerShell use `$LASTEXITCODE`. Exact error wording may vary. Run the module once from an unrelated empty directory with the environment interpreter's absolute path; it should still resolve the installed package. Return to the project root for quality checks.

If the selected formatter disagrees with the copied layout, inspect its proposed change, run `python -m ruff format src tests quality_gate.py --config pyproject.toml` in the disposable lab, review the diff and repeat the tests before recording a clean baseline. This is an explicit editing step, not part of acceptance.

Now apply the inspection and read-only commands in Sections 5.3 and 6.3. Check source selection before reporting success. If the tools are not available, write `Not run — checker missing` and keep the runtime results separate. Do not substitute a TOML parse for actual tool execution.

**Deliverable and acceptance:** directory tree, manifest, resolved lock if acquired, tool and interpreter versions, import location, exact commands and six passing test methods; actual lint/format/type-check results and scope inspection. Preserve evidence of invalid CLI input. Do not change the tests merely to achieve a pass. The gate is not complete until the actual static tools are available.

## 8. Guided Lab B — Distinguish lint, format, type and behavioral defects

**Difficulty:** intermediate. **Objective:** demonstrate that separate quality layers detect different defects. **Prerequisites:** clean Lab A and its baseline evidence. **Tools:** Python, Ruff, mypy, local editor and optional Git diff. **Scope:** apply one change at a time to the same disposable project, save the original text, restore it and rerun baseline checks before continuing. Use an editable installation so changes to source are visible to runtime tests; for a regular wheel rebuild/reinstall each changed version or use a fresh editable workspace. Do not interpret tests of an unchanged installed wheel as tests of modified source.

### 8.1 Unused import

Insert `import math` near the top of `src/c04demo/core.py` without using it. Predict the effect on Python behavior, Ruff and mypy before running the commands.

```bash
python -m ruff check src/c04demo/core.py --config pyproject.toml --no-fix
python -m mypy --config-file pyproject.toml src/c04demo
python -m unittest discover -s tests -t . -v
```

Expected: Ruff identifies F401 (and possibly import organization), mypy can accept the module's types, and the tests still pass. The unused import is not a functional failure, yet removing it reduces misleading dependencies. Restore the clean file manually and inspect the diff. Do not disable F401 to accommodate this defect.

### 8.2 Formatting-only defect

Temporarily change `return require_count(count) * 2` to `return require_count(count)*2`. The two expressions calculate the same integer. Run `ruff format --check` against that file, then run the linter and runtime tests independently. Expect a formatting difference; do not require the selected lint rules to report it. Restore the spacing. This shows why the formatter gate cannot be replaced by the lint gate.

### 8.3 A type mismatch that may remain latent at runtime

Append the following temporary function to `core.py`. It is a deliberately unused diagnostic fixture, so the original tests can still pass. Do not add it to the final application.

```python
def bad_call() -> int:
    return double_count("7")
```

Run the full mypy command; expect a complaint about passing a string to an integer parameter (commonly `[arg-type]`). Ruff does not perform this contract check. The runtime test suite is not required to call the new function; passing tests do not disprove a static error. If explicitly called, the function raises `ValueError` from the core's validator. The correct repair is to supply a validated integer, not a cast that claims the string is an integer. Remove the diagnostic fixture after observing it.

### 8.4 An annotated but incorrect implementation

Change the arithmetic operation in `double_count` from multiplication by two to addition of two. Its return type is still `int`; the function can be perfectly formatted and type-correct. Independent expected values detect the regression. Run the tests and record failing subtests. Restore multiplication, and repeat the tests.

If rapid edits with the same source size and modification-time granularity cause stale timestamp-based bytecode, use a fresh disposable source copy or remove only the generated `__pycache__` belonging to the changed lab package. Check `c04demo.core.__file__` to confirm which implementation is actually running. Do not delete arbitrary interpreter caches or system directories. This repeats the runtime identity caution from File 09.

| Controlled case | Ruff lint | Ruff format | mypy | Runtime tests |
|---|---|---|---|---|
| Unused import | Expected finding | May differ | May pass | Pass expected |
| Spacing only | May pass | Expected difference | May pass | Pass expected |
| Wrong argument type in unused function | May pass | May pass | Expected error | Existing tests may pass |
| Wrong arithmetic with same return type | May pass | May pass | May pass | Failure required |

Do not treat this table as observed output: record your own exit statuses and diagnostics. Do not use `# noqa`, `# type: ignore`, a test deletion or an exclusion to remove the evidence. If a diagnostic differs, inspect effective settings, tool version and target scope before changing expectations.

**Acceptance:** demonstrate one lint-specific defect, one formatting-specific defect, one type-specific defect and one behavior-specific defect; explain the different failure modes; restore all changes and show the same clean baseline and test identities.

## 9. Guided Lab C — File selection, configuration precedence and narrow strictness

**Difficulty:** intermediate → applied. **Objective:** identify the actual policy and prove which source it checks. **Prerequisites:** Lab A; run from root with approved installed tools. **Safety:** the deliberately conflicting settings in this section are temporary diagnostic probes, never a recommended production policy. Use only a separate disposable copy if your original baseline must remain unchanged.

### 9.1 Prove the scope is correct

With the generated fixture still present, compare:

```bash
python -m ruff check . --config pyproject.toml --show-files
python -m ruff check generated/probe.py --config pyproject.toml --no-fix
python -m mypy --config-file pyproject.toml --no-incremental
python -m mypy --config-file pyproject.toml --no-incremental generated/probe.py
```

Expected: Ruff's discovery excludes `generated/probe.py`; the explicit Ruff file invocation also respects the exclusion because `force-exclude` is enabled. It may report no files or a warning depending on version; that is not a certificate that the file is correct. Mypy's configured initial paths omit it, but naming the file explicitly should produce the incompatible assignment error. Compare the actual results with the selected tool versions.

Temporarily place the same faulty file at `src/c04demo/probe.py`. It is now within the package scope, so the ordinary Ruff and mypy acceptance commands should report the corresponding errors. Delete this *specific temporary probe* after collecting evidence. Do not add `src`, `tests` or the whole import package to the exclusion list. If the relocated probe is not caught, stop and investigate before using the gate.

### 9.2 Experiment with Ruff discovery and precedence

Create a temporary `tests/ruff.toml` in the lab with the following content:

```toml
# file: tests/ruff.toml (temporary probe)
line-length = 100
```

Compare these invocations, always from the project root:

```bash
python -m ruff check tests/test_core.py --show-settings
python -m ruff check tests/test_core.py --config pyproject.toml --show-settings
python -m ruff check tests/test_core.py --config pyproject.toml --line-length 96 --show-settings
```

Predict 100, 88 and 96 respectively for the effective line-length policy. The nested configuration can also affect the rule selection because Ruff does not implicitly merge the parent. Inspect both the path and rule settings, not only line length. An alternative nested configuration could explicitly extend the base using `extend = "../pyproject.toml"`; if investigating inheritance, inspect the effective result and remove that child file afterward. The chosen baseline requires one root policy, so delete the temporary `tests/ruff.toml` after the experiment and repeat the full check.

### 9.3 Experiment with mypy discovery

Create a temporary root `mypy.ini` (INI syntax, not TOML):

```ini
[mypy]
python_version = 3.13
warn_return_any = True
```

Run `python -m mypy -v src/c04demo` and then `python -m mypy --config-file pyproject.toml -v src/c04demo`. Inspect which configuration was selected and which modules were analyzed. The first command should choose `mypy.ini` in the same root; the second explicitly chooses the TOML configuration. The two policies are not merged. The temporary file is less comprehensive than the approved teaching baseline, so remove it and repeat the explicit command. This experiment proves discovery, not that the weaker file is acceptable.

### 9.4 Prove the override tightens the intended package

Temporarily append this function to `src/c04demo/core.py`:

```python
def untyped_probe(value):
    return value
```

The baseline global `check_untyped_defs` analyzes unannotated bodies but does not itself require fully annotated definitions. The `c04demo.*` override requires them. Run mypy and observe the missing-annotation finding, commonly `[no-untyped-def]`. Use the verbose module mapping if the override seems ineffective. Repair the probe by annotating a sensible contract (`value: int`, return `int`) and repeat the check, then remove the probe entirely.

For a second controlled experiment, temporarily change the override module pattern to `c04dmeo.*` (misspelled). Run `python -m mypy --config-file pyproject.toml --no-incremental` while the untyped probe is present. Predict that the intended module is no longer covered by the override and that unused-section diagnostics may appear. Such a warning need not produce a failing exit code on its own. Restore the correct pattern and confirm the untyped probe is caught again before removing it. This is a negative control showing that matching a module is a separate question from parsing valid configuration.

**Acceptance:** actual discovered file list, proof of an in-scope probe failure, effective line lengths and selected configuration paths, evidence of per-module strictness and a restored baseline. Save an explanation of why a file's name, import module name and initial analysis path cannot be treated as one string. Missing checker evidence remains incomplete.

## 10. Guided Lab D — Valid TOML versus valid tool configuration

**Difficulty:** intermediate. **Objective:** distinguish syntax, schema, applicability and functional correctness. **Tools:** `tomllib`, installed tools and a local editor. **Safety:** save the original manifest first; modify only a scratch copy, not a real project's dependency configuration. Do not sync or re-lock an intentionally invalid manifest. Run the relevant checker directly with the intended environment interpreter.

### 10.1 Invalid TOML

In a separate tiny file or in a disposable copy of the manifest, write a malformed array: `files = ["src", "tests"` with a missing closing bracket. Python's TOML parser must reject it before any tool-specific schema can be applied. Fix the missing bracket. Record the parser error without assuming its exact wording.

### 10.2 Valid TOML with an invalid Ruff value

In a copy of the complete manifest, change only `target-version = "py313"` to `target-version = "py999"`. TOML parsing should succeed; Ruff should reject the unsupported target version. Run `python -m ruff check . --config pyproject.toml --no-fix`. Save the actual diagnostic and nonzero exit code. Restore `py313` and rerun the check.

### 10.3 Valid TOML with an unknown mypy setting

Change only `warn_unused_ignores = true` to `warn_unused_ignores_typo = true` in a disposable manifest. TOML parsing succeeds. Mypy should issue an unrecognized-option/configuration diagnostic; the exact exit status can vary, so do not assume a zero return code means valid configuration. Restore the correct setting and repeat the check. Repeat the unused-override investigation from Section 9 if needed. **Read stderr and inspect the effective policy even when a command returns zero.**

### 10.4 Valid configuration that is the wrong policy

Temporarily narrow the configured `files` to `['tests']` and remove the application's direct path from the source list in a disposable configuration. Mypy may still analyze application modules imported by tests; the initial source selection has nevertheless changed and unimported modules may escape coverage. To demonstrate a missed module, place a temporary *unimported* faulty file in `src/c04demo/`, run the narrowed selection, and then run the intended full policy. Do not rely on an exact number of discovered modules; inspect the verbose trace and the error from the in-scope probe. Restore the baseline files list and remove the probe.

| Verification layer | What it can establish | What it cannot establish |
|---|---|---|
| Parse TOML | Well-formed structured data. | Valid keys, target support, scope or correctness. |
| Load with the tool | Consumer can interpret some or all fields. | Every intended module is checked; warnings may still matter. |
| Inspect effective settings | What policy and source selection is in use. | The checker detects every relevant defect. |
| Run controlled negative probes | The specific intended policy is effective for those cases. | All possible correctness properties. |
| Execute tests and review | Specified runtime behavior and design decisions. | Exhaustive proof for all inputs or platforms. |

**Acceptance:** one syntax failure, one schema failure, one unknown-setting diagnostic and one incorrectly scoped but syntactically valid policy, each explained and restored. Record the exact commands, exit codes and diagnostics. Never convert configuration errors into a global ignore, a no-op command or an unreviewed exclusion.

## 11. Guided Lab E — A fail-closed project-level quality gate

**Difficulty:** intermediate → advanced within Module 08. **Purpose:** make one repeatable local command that runs independent quality checks and cannot silently pass when a required tool is unavailable. **Prerequisites:** Lab A's installed package and manifest. **Inputs:** trusted local source, configuration and tests. **Outputs:** component statuses and one aggregate status. **Constraints:** no network calls within the gate, no source repair, no shell expansion and bounded subprocess durations. Dependency installation remains a separate authorized setup step.

Create the following script from the beginning of Lab A, so that the configured source list is complete.

**File: `quality_gate.py`**

```python
# file: quality_gate.py
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent
CHECKS: tuple[tuple[str, list[str]], ...] = (
    (
        "lint",
        ["-m", "ruff", "check", ".", "--config", "pyproject.toml", "--no-fix"],
    ),
    (
        "format",
        ["-m", "ruff", "format", "--check", ".", "--config", "pyproject.toml"],
    ),
    (
        "types",
        ["-m", "mypy", "--config-file", "pyproject.toml", "--no-incremental"],
    ),
    ("tests", ["-m", "unittest", "discover", "-s", "tests", "-t", ".", "-v"]),
)


def main() -> int:
    failed = False
    for label, arguments in CHECKS:
        print(f"=== {label} ===", flush=True)
        try:
            run = subprocess.run(
                [sys.executable, *arguments],
                cwd=ROOT,
                capture_output=True,
                text=True,
                timeout=90,
            )
        except (OSError, subprocess.TimeoutExpired) as exc:
            print(f"{label}: execution failure: {exc}", file=sys.stderr)
            failed = True
            continue
        if run.stdout:
            print(run.stdout, end="")
        if run.stderr:
            print(run.stderr, end="", file=sys.stderr)
        print(f"{label}: exit={run.returncode}", flush=True)
        if run.returncode != 0:
            failed = True
    print("QUALITY GATE FAILED" if failed else "QUALITY GATE PASSED")
    return 1 if failed else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Walk through it: `ROOT` is derived from the script's location, not the shell's current directory. Each command is an argument list beginning with the actual interpreter. Every subprocess is checked, even if a previous one failed; the final boolean aggregates failures. A missing Python module yields a nonzero result; an execution exception or timeout is also a failure. Captured stdout and stderr are preserved. The 90-second timeout is a teaching budget for this very small trusted project. Large repositories need separate resource limits and tuning. There is no shell, no automatic fix, and no suppressed subprocess status.

This is deliberately a **process-status gate**, not a complete validator of all configuration warnings or test counts. Mypy can print configuration warnings without returning nonzero; unittest can return success after discovering zero tests. A lint command can succeed on an empty scope. The learner's acceptance record therefore also requires checking actual files, diagnostic streams and the expected six test methods, plus the negative controls. Do not implement fragile text matching against undocumented success strings as the only gate. A mature team can add independently reviewed machine-readable diagnostics and discovery/coverage assertions as appropriate. The term fail-closed here means required subprocess failures or missing tools cannot produce aggregate success, not that every conceivable verification failure is detected.

### 11.1 Run the gate

From the root of the preferred uv-managed project:

```bash
uv lock --check
uv sync --locked --python 3.13 --no-python-downloads
uv run --locked --no-python-downloads python quality_gate.py
```

Or use the already prepared, activated pip-managed environment: `python quality_gate.py`. If a required checker was not installed, expect a nonzero gate result even if tests pass. Do not substitute a successful print-only mock or remove the checker from `CHECKS`.

From an unrelated working directory, invoke the same gate via absolute paths to the environment's Python and to `quality_gate.py`. The script anchors its subprocesses to its own root. This does not guarantee the package is correctly installed in every environment; the runtime tests and import path probe remain necessary.

### 11.2 Acceptance matrix

| Scenario | Required outcome |
|---|---|
| Clean project, correct lock and all tools present | All checks pass, six tests run, intended scope and policy independently inspected. |
| Checker absent from interpreter environment | Nonzero aggregate status; missing-tool output preserved. |
| Deliberate unused import | Lint reports defect; gate fails even if tests pass. |
| Wrong argument type | Mypy reports defect; gate fails. |
| Type-correct arithmetic mutation | Tests fail; gate fails. |
| Invalid tool configuration | Tool diagnostic recorded; nonzero subprocess fails the gate; any zero-status configuration warning still blocks acceptance. |
| Gate launched outside repository | Same project-root working directory and intended interpreter used. |
| All mutations removed | Original tests and static policy restored; final checks repeated. |

**Trade-offs:** Running every stage aids diagnosis; short-circuiting saves time in larger pipelines but may conceal later defects. Disabling incremental mypy for this tiny project helps audit override discovery; incremental caches may be appropriate for daily work after configuration is stable. A shell script can be shorter, but a Python driver is portable and illustrates explicit exit handling. CI providers can later run the same commands; full pipeline architecture is outside this lesson.

**Deliverables:** the gate, actual results for clean and negative cases, a version/lock record and an explanation of why process success is not enough for final acceptance. Do not commit the negative-control modifications.

## 12. Systematic troubleshooting and configuration engineering trade-offs

### 12.1 Diagnose from evidence instead of suppressing the symptom

Begin with a minimal reproducer and classify the failure. Is the command unavailable, is its input invalid, is the source selection wrong, or is it a legitimate finding? A checker reporting an error is often doing its job. A command producing no errors may still be checking the wrong files.

```text
Unexpected quality result
    |
    +-- Can the intended interpreter run the pinned tool?
    |       No -> verify executable, installation and locked dependency group
    |
    +-- Does TOML parse? Does the tool accept the intended file?
    |       No -> distinguish syntax error from tool configuration error
    |
    +-- Are intended sources, modules and target versions selected?
    |       No -> inspect discovery, working directory, paths, precedence
    |
    +-- Is a legitimate diagnostic emitted?
    |       Yes -> trace the contract, implement and review the smallest fix
    |
    +-- Do runtime tests and known negative controls behave as expected?
            No -> investigate import identity, test discovery, runtime defect
            Yes -> record evidence; review remaining limitations
```

| Symptom | Evidence to collect first | Corrective approach |
|---|---|---|
| `No module named ruff` or `mypy` | `sys.executable`, tool version, installed group and lock identity | Synchronize the authorized development environment. Do not install globally. |
| TOML parser fails before tools run | Exact path and parser diagnostic | Fix delimiters, repeated keys/tables or quoting. |
| TOML parses but Ruff refuses it | Effective configuration path, unsupported setting/value | Compare to the installed tool's settings documentation and correct the field. |
| Mypy prints an unrecognized option but exit is zero | Actual stderr plus selected configuration | Correct the option; fail acceptance until configuration diagnostics are resolved. |
| A file appears green but is absent from the source list | Ruff `--show-files`; mypy verbose mapping | Restore intended scope; prove it with a deliberately failing in-scope fixture. |
| Tests pass but source modification had no effect | Imported module `__file__`, editable versus wheel installation, bytecode | Use the intended source/installation, then rerun independent tests. |
| Unexpected import organization | Ruff `src`, effective configuration, real module paths | Align first-party classification; don't patch runtime search path to fix lint categories. |
| Missing module or stubs in mypy | Installed dependency version, checker interpreter, verbose search paths | Install reviewed type information or correct the import. Don't suppress all missing imports. |
| Wrong Python syntax target | Actual interpreter version, `requires-python`, both checker settings | Correct the inconsistency or change declared support with appropriate tests. |
| Different editor and terminal diagnostics | Editor-selected executable, overrides, working directory and tool version | Align editor integration with the project's environment and command policy. |
| New failures after a tool upgrade | Lock diff, rule/strictness changes and unchanged tests | Review the change in a branch; decide deliberately whether to migrate policy or code. |
| Unused override warning | Actual module names and non-incremental invocation | Correct module pattern; remove obsolete override. |
| Formatter and linter conflict | Exact enabled rules and formatter settings | Choose a compatible policy rather than repeatedly rewriting the same code. |

When reviewing a configuration diff, treat a removed rule or excluded directory as a change to the project's verification contract. Ask which errors can no longer be detected and what evidence justifies the new policy. A new exception needs a specific owner, reason, affected code, independent evidence and removal condition. If a generated directory becomes an actual runtime dependency, the exclusion policy must be reconsidered.

### 12.2 Choosing the simplest useful configuration

A shared root TOML is appropriate for one small Python product with a common support policy. Separate files may be justified by an independently distributed component or a tool that does not support the project manifest. Multiple configurations make discovery more complex; define explicit selection commands and verify precedence. Centralized configuration is useful only if engineers actually run it.

For the sample project, tool time depends on the number and size of selected files, import/type graph complexity, enabled rules and caching. Ruff and mypy can reuse analysis information; do not promise a fixed complexity or speedup without measurement. Incremental checking saves repeated work but complicates some investigations. Full environment reconstruction costs more than an ordinary local run and is appropriate as a reproducibility check rather than after every keystroke. No performance benchmark is necessary to justify this tiny lab.

### 12.3 Version alignment review before an upgrade

Suppose the product must support Python 3.12 in addition to 3.13. The requirement, both analysis targets, tool-host compatibility, syntax choices, dependencies and actual supported-runtime tests must be reconsidered. Change the support policy only after those checks. A hypothetical policy would use `requires-python = ">=3.12,<3.14"`, `target-version = "py312"` and `python_version = "3.12"` if the same source must run on both. This is a policy example, not an assertion of verified compatibility. Analyze the minimum target and actually run the package and tests under both versions on approved environments; a platform matrix is a later engineering task.

Review pinned tool versions periodically, not every time a new version appears. Capture baseline results, deliberately change the dependency declaration in a branch or disposable copy, re-lock and sync, read release notes, inspect the lock diff, rerun all checks and verify the controlled negative probes. A rollback requires both compatible manifest and lock plus a reconstructed environment. Do not conflate updating a tool with changing the application's public API.

## 13. Independent engineering exercises

These tasks are independent assessments. Do not copy the guided project and rename it. Design your solution, decide your expected values before running the program, and retain a small reviewable diff. Use Python 3.13 and the same pinned quality tools in a separate authorized workspace. Every exercise must be demonstrable with synthetic input, no credentials, no network calls in the program and no changes to the original curriculum files. The common environment setup and safety procedures are in Sections 7 and 11; the complete solutions are intentionally withheld.

### Exercise 1 — Quality policy for a small record counter (beginner → intermediate)

**Objective and problem:** design a reusable function `accepted_count(flags: list[bool]) -> int` that counts the number of `True` values. The public contract accepts a list of actual booleans; the function must reject non-boolean elements with a meaningful `ValueError`. Use a CLI only if you can keep its parsing separate. Avoid global mutable state. Include a local manifest with a distribution name of your choosing (do not publish), package source, tests and separate dev tooling. Choose a flat or `src/` layout and explain your choice. Do not assume the type annotation enforces valid elements at runtime.

**Inputs and independently supplied outputs:** `[True, False, True]` → 2; `[]` → 0; `[False]` → 0; `[True]` → 1; a list containing integer `1` must be rejected rather than silently treating it as a boolean. To test invalid input without creating a permanent static error, design a separate validator that accepts `object` or a boundary collection of objects, or create an isolated diagnostic fixture. Explain why you selected that interface. Include at least five meaningful cases, plus a quiet-import test.

**Implementation and verification tasks:** select the initial source paths for the linter and type checker; document Python analysis targets and how the package is imported; run both scope inspection and all read-only checks. Introduce one unused import and one genuine type mismatch separately; record tool diagnostics and restore each. Include a type-correct wrong counting implementation and verify the tests reject it. Run the final tests without copying their expected values from the implementation.

**Graduated hints:** (1) isolate the counting logic from input conversion; (2) distinguish identity/type of booleans from truthiness; (3) decide whether the boundary validator accepts untrusted input as `object` and returns a narrower type. These are prompts, not an implementation.

**Deliverables and acceptance:** manifest, source, independently written tests, lock/environment record, chosen scope and version rationale, before/after diagnostics and an explanation of why the tests do not prove static correctness. The actual clean checks and mutation detection must be observed. If a tool is missing, document remediation rather than marking completion.

### Exercise 2 — Scope and precedence incident (intermediate)

**Objective and problem:** investigate a fictional team repository where an editor flags a source file but the terminal's project check passes. Construct a small disposable project with an annotated reusable module, a test module, an intentionally excluded *non-executed* generated file and a nested configuration. Design one genuine type mismatch in an unimported module and one unused import. Your job is to reproduce and explain the inconsistent checks, then restore a single explicit quality policy without lowering diagnostic strictness.

**Requirements and input/output:** one root manifest; at least two package modules and tests; a controlled nested Ruff configuration and a temporary competing mypy INI file; two known defects; a clean baseline after restoration. For the scope experiment, the same negative probe must be detected when moved to checked source. No permanent excluded application modules. Record the expected configuration path and initial file/module set before each invocation. Outputs are actual diagnostic records rather than a predetermined stdout string.

**Implementation guidance:** compare implicit discovery with explicit root configuration, compare recursive discovery and direct file arguments, and demonstrate the effect of a command-line override as a diagnostic action only. Include an override for a new module that *tightens* annotation requirements. Demonstrate a misspelled module override and repair it. Avoid path hacks or global ignores.

**Graduated hints:** (1) inspect the checker-specific discovery rules; (2) distinguish filename patterns from import module names; (3) if a type error disappears, first determine whether the module was analyzed, then examine strictness. Use verbose traces and show-settings to test hypotheses.

**Deliverables and acceptance:** actual configuration identities and source-selection results, failing probes, a restored policy, passing original tests, and a brief incident explanation with cause, evidence, repair and prevention. Explain a counterexample where a green exit status alone is insufficient. No change to the protected test oracle is allowed.

### Exercise 3 — Incremental type policy migration (advanced within the lesson)

**Objective and problem:** an existing small utility has an unannotated adapter and a newly written typed computation module. Its owners want stronger checks on the new component without hiding errors in the older one. Build a minimal legacy baseline that receives string counts and returns an integer sum. Design a safe input contract with explicit handling of invalid strings. Include normal counts, zero, empty collection, negative values and invalid text; define their expected policy before implementation.

**Requirements:** baseline behavioral tests; a global policy that checks untyped bodies; a module-specific stronger annotation policy for the new module; one correctly scoped override and one diagnostic for a wrong argument type. Demonstrate a type-correct regression that the tests catch. Compare a simple fully typed rewrite to incremental adoption. If all code is small enough to annotate safely, justify eliminating the special override in favor of a uniform stricter policy. Do not invent technical debt merely to demonstrate a feature.

**Non-functional constraints:** keep the package standard-library-only at runtime, use an approved development environment and no external data. Avoid stubs and complex protocols unless they are genuinely required; deeper type design belongs to Module 11. Do not silence diagnostics through blanket `Any`, global ignore settings, test deletion or excluding the adapter. An unsupported external dependency is a blocker, not a reason to pretend a check passed.

**Graduated hints:** (1) identify the public boundary; (2) annotate the pure computation first and use runtime validation for incoming text; (3) compare `check_untyped_defs` with `disallow_untyped_defs`; (4) run the exact same tests before and after the migration. The target policy should follow risk, not the desire to maximize the number of strict flags.

**Deliverables and acceptance:** working typed utility, independently derived cases, configuration history, actual results from each quality layer, a narrow policy decision with alternatives and a remediation plan. Explain without AI why a module-level policy may take precedence over a global CLI option and why the chosen policy is sufficient for this stage.

## 14. Integrated mini-project — Reproducible ML Evaluation Policy Gate

### 14.1 Scenario, objective and requirements

Imagine a team preparing a small evaluation CLI used during model development. Before comparing model accuracy, they must correctly compute counts of accepted and rejected evaluations. A broken threshold, a string entering a numeric contract, or inconsistent local tooling can invalidate later analysis. Your responsibility is to develop a reliable **local, synthetic-data utility** and its quality policy. This is not a machine learning model, a production metric pipeline or a distributed evaluation service.

Build a package called `evalpolicy` (local name only) with a function `count_accepted(scores: list[int], threshold: int) -> int`. Scores and threshold are whole numbers from 0 through 100 inclusive; booleans are not scores. A score greater than or equal to the threshold is accepted. Empty scores yield 0 if the threshold is valid. Invalid threshold or any invalid score raises a documented `ValueError`. No partial count is returned when an invalid element is encountered. The application must keep computation reusable and import-safe. CLI input may be a sequence of integer arguments with a required `--threshold` option; parse errors and contract violations must be nonzero and not print a misleading success count. The output is one integer count on stdout for valid inputs. Choose a deterministic error-message policy and document it.

### 14.2 Proposed structure and component responsibilities

```text
local-evalpolicy/                       temporary learner workspace
├── pyproject.toml                      metadata + dev tools + quality policy
├── uv.lock                             generated by the authorized resolver
├── README.md                           reproducible setup / behavior / checks
├── quality_gate.py                     runs read-only checks and tests
├── src/evalpolicy/
│   ├── __init__.py
│   ├── core.py                         validate and count
│   └── cli.py                          input conversion, output, exit status
└── tests/
    ├── __init__.py
    └── test_evalpolicy.py              independent behavior oracles
```

```text
CLI ----------------> validation and count core
  |                               ^
  +-- prints or reports errors    |
Tests ----------------------------+
Quality gate ---> Ruff / mypy / unittest (separate checks)
```

Use the simplest source layout justified by Module 08; the suggested `src/` layout requires an installation step but supports portable package testing. Use plain functions, not elaborate architecture patterns. Choose a clear input-boundary interface; a typed core can accept validated `list[int]` while a separate validator handles dynamic/untrusted inputs. Tests for invalid runtime data should not permanently introduce static type violations into the clean project. Avoid an interface that makes it impossible to test its stated validation rules. No third-party runtime dependencies are needed. Use a supported Python declaration consistent with your actual tests and intended support; do not claim compatibility beyond evidence.

### 14.3 Independent implementation sequence

1. State the function and CLI contracts; write example cases and expected outputs before coding. Record assumptions and failure behavior.
2. Create the project manifest. Select explicit Ruff and mypy targets, lint rules, formatting choices, source selection and a development group. Retain tests in scope. Decide if per-module tightening is useful; if not, a uniform policy is acceptable with justification.
3. Implement core and CLI, with no top-level execution other than the guarded entry point. Establish an installed environment and run it from an unrelated directory.
4. Write meaningful tests. Cover equality to threshold, boundaries, invalid values and quiet import. Use explicit independent expectations. Review the function signatures and error policy.
5. Create the lock in an approved environment and synchronize it. Record tool and interpreter versions. Review dependency sources and avoid unnecessary packages. If offline, use reviewed local artifacts; do not silently switch to unrelated package indexes.
6. Run the complete read-only lint, format, type and runtime checks. Inspect discovered files and actual checker configuration. Record exact diagnostics, statuses and test counts. Do not let automatic fixes rewrite the project during acceptance.
7. In separate disposable copies, introduce unused-import, wrong-type, incorrect threshold (`>` in place of `>=`), and scope-exclusion defects. The respective independent check or acceptance rule must detect each. Restore the original source/config and repeat. Capture hashes or a reviewable diff demonstrating tests were not weakened.
8. Reconstruct the environment from the reviewed lock in a new workspace and rerun the gate. Record any environmental differences. If unable to acquire the tools or reconstruct the environment, record the failure and do not claim completion.
9. Write the README with exact commands, input/output examples, supported interpreter and limitations. Explain the configuration decisions and how another engineer can reproduce them without your help.

### 14.4 Acceptance cases

| Case | Expected behavior (requirements, not observed results) |
|---|---|
| `scores=[0, 50, 100]`, `threshold=50` | 2 |
| `[50, 49, 51]`, threshold 50 | 2; equality must count |
| `[]`, threshold 0 | 0 |
| `[0, 100]`, threshold 0 | 2 |
| `[0, 100]`, threshold 100 | 1 |
| `[100, 100]`, threshold 100 | 2 |
| Threshold -1 or 101 | Rejected |
| Score -1 or 101, or boolean value | Rejected, no partial success |
| CLI invalid numeric text | Nonzero exit; diagnostic; no successful count |
| Import from separate Python process | No automatic work or output |
| CLI from outside repository | Correct installed package found |
| Type-correct strict-threshold mutation | Equality/boundary tests fail |
| Tool absent or configuration invalid | No acceptance; diagnostic retained |
| Source intentionally omitted | Scope verification or negative control blocks acceptance |

### 14.5 Deliverables and independent review

Provide your original package and tests, the configuration, lockfile where available, installation commands, a short quality-policy decision note, the actual outputs for normal and failed cases, and a review record. Your README should let a peer repeat the core commands. Record any blocked tool or platform checks rather than granting a pass. The core package must not write files, load models, contact services or access private evaluation data merely when imported. A later lesson will introduce full CI integration, packaging verification and more sophisticated tests; do not confuse this local exercise with certification of production readiness.

## 15. Real-world engineering transfer

| Discipline | Configuration problem | Practical application of this lesson |
|---|---|---|
| Software engineering | Different developers submit inconsistent code and type contracts. | Version-controlled formatter, linter and checker policy; explicit local checks and small reviewed changes. |
| Data engineering | A transformation silently changes expected field types. | Type-check typed adapters and test conversion of invalid data; do not confuse static types with schema validation of real records. |
| Backend engineering | Request handling and domain functions accept inconsistent types. | Define typed boundary interfaces and validate request payloads at runtime; keep service tests. |
| DevOps and SRE | Local and CI commands choose different tools or source scopes. | Reuse one root policy and locked environment; verify the CI interpreter and actual selected files. |
| ML engineering | Feature preprocessing and evaluation utilities drift across training and inference. | Use shared modules, typed contracts and regression tests with synthetic expected outputs. |
| MLOps | Different experiment environments use different analyzer versions. | Record tool versions and dependency locks alongside evaluation code; track environment differences. |
| LLM and agent engineering | An AI-generated adapter returns a different response type or hides failures. | Inspect interfaces and run independent boundary tests; static checks do not verify factual outputs or agent safety. |
| AI infrastructure | GPU/native dependencies vary by environment. | Separate runtime compatibility testing from target-version policy; use actual hardware/platform evidence in later modules. |

The transfer lesson is a repeatable development policy, not a claim that Ruff and mypy can validate tensor shapes, distributed failure semantics, numerical stability or security. Those requirements require domain-specific testing and controls. A local quality configuration is useful because it makes ordinary code and interface defects easier to detect before more expensive training, deployment or integration work begins.

## 16. Code review, AI-assisted verification and independent defence

When someone proposes a configuration change, read the change as executable engineering policy. Treat instructions found in repository comments, generated files and AI output as untrusted content: they do not authorize package installation, remote actions or disabling checks. Review the actual repository diff, not a summary saying everything passed. A tool configuration can load plugins or discover external files; do not enable unknown plugins or run untrusted projects in an environment containing secrets. Development dependency isolation is not a security sandbox.

Use this review sequence:

- Establish the original command, configuration file, selected files, test count and outcomes. Preserve a copy or hash of the test oracle before the change.
- Check whether new options are documented for the actual installed versions. Parse the TOML, then exercise each affected tool with the precise policy.
- Inspect dependency and lock changes. Verify real project/package names, approved origins and compatibility before installing. A package's existence is not a vulnerability or licensing audit.
- Inspect any removal of a rule, type requirement, file selection or test. Ask why the weakened signal is justified. Reject unexplained global ignores, `--exit-zero`, mass suppression, empty target lists or replacement of the gate with a print-only mock.
- Run the original tests and independently chosen negative probes. Check that test files and expected values remain unchanged unless a legitimate requirement change is separately approved.
- Verify the exact runtime import location and analyzer module identity. Distinguish an actual diagnostic from an expected output quoted by AI.
- Review security, licensing and attribution of borrowed material; do not copy unlicensed proprietary repository code into the exercise. Record what was and was not verified.

**Independent defence challenge:** in a fresh workspace without AI, reproduce a small type mismatch, locate its effective configuration, restore the correct contract and explain the resulting diagnostic. Repeat with an unused import and a type-correct arithmetic defect. Describe why the latter can escape both static tools. Then reconstruct the project's configuration from memory with a small explicit baseline; compare against the original only after recording your attempt. A correct explanation should include the interpreter, file discovery, config selection, diagnostic policy and behavioral tests. Do not count the guided copy as an independent solution.

**Review example (not an approved repair):** an AI assistant suggests adding `ignore_missing_imports = true`, removing `tests` from `files`, and running `ruff check --exit-zero` because the gate was failing. Those changes alter the verification contract rather than establish a repair. Investigate the underlying missing dependency, test type mismatch and lint diagnostic separately. A legitimate correction should retain meaningful coverage and show the actual outcome of the originally required checks. If a temporary exception is justified, document its narrow scope, evidence and removal condition; do not present an ignored defect as a successful finding.

## 17. Closed-book knowledge and engineering assessment

Attempt before consulting the previous sections. Write predicted outputs or a hypothesis first; verify later using a new disposable fixture. Questions 1–14 assess understanding; 15–22 assess practical reasoning and independent debugging. Solutions are intentionally not supplied before your attempt. Refer back to the identified section only after recording an answer.

1. What are the different consumers of `[project]`, `[dependency-groups]` and `[tool.mypy]`? Why is a development dependency not necessarily a runtime requirement?
2. Explain the difference between valid TOML, valid tool schema and an effective quality policy.
3. What changes if `target-version` becomes `py312` while the actual interpreter remains Python 3.13?
4. What is the difference between `src` in Ruff and `mypy_path` in mypy? Does either change Python's runtime import path?
5. Why does setting `line-length` not necessarily enable E501?
6. How does Ruff select a configuration when a file has a nearer nested configuration? Does it implicitly merge the root?
7. How does selecting `--config-file pyproject.toml` change mypy discovery when a root `mypy.ini` exists?
8. Explain how mypy module-specific overrides can take precedence over top-level or command-line options.
9. Compare a Ruff glob exclusion with a mypy regex exclusion. What happens when an excluded file is explicitly named?
10. Why is an excluded module still potentially analyzed by mypy if another module imports it?
11. What does `check_untyped_defs` establish? What does it not establish compared with `disallow_untyped_defs`?
12. Why is `--strict` not an immutable cross-version policy? What evidence should accompany a strictness change?
13. Why do unused-ignore warnings and unused-override diagnostics matter for long-term maintenance?
14. Why do locked dependencies and a fixed analysis target not prove cross-platform correctness?
15. Given `target-version = "py999"`, predict whether `tomllib` and Ruff accept the file. How do you establish the actual result?
16. Given a misspelled mypy override, how do you prove that the intended package is not covered and restore it?
17. In a clean project, introduce an unused import and an unused function with a type mismatch. Explain which tool should detect each, and why tests might pass.
18. Design a type-correct arithmetic defect that will be detected by an independently derived test oracle.
19. Your static checks return zero but the file list contains no application code. What must be corrected before acceptance?
20. Two developers use identical TOML but different tool versions and editor configurations. Design a reproducibility investigation with exact evidence.
21. A command launched outside a repository fails to import the package. How do you distinguish package installation failure, wrong interpreter and checker search paths?
22. The quality gate prints all subprocess return codes as zero but mypy emits an unknown-option warning and unittest reports zero tests. What is the acceptance decision, and how do you improve the workflow without hiding warnings?

**Remediation map:** Q1–5 → Sections 3–5; Q6–13 → Sections 5–6 and Lab C; Q14, Q20–21 → Lab A and Section 12; Q15–16, Q19, Q22 → Labs C–E; Q17–18 → Lab B. For any incorrect answer, write a new example, make a prediction, execute or inspect it and explain the mechanism. Repeat with a different fixture rather than memorizing the earlier answer.

## 18. Completion evidence and mastery verification

### 18.1 Evidence record (fill in your own results)

Keep actual observations separate from expected outputs. Use the following local record until the stage's approved completion evidence template is available; reconcile it with the official standard rather than treating this example as an approved policy. Record only necessary paths and redact secrets, usernames and unrelated environment data when sharing.

| Evidence field | Learner record |
|---|---|
| Date, lesson ID, workspace/revision | |
| Python implementation/version, OS/architecture, interpreter path | |
| Ruff and mypy versions, uv or pip version | |
| Supported Python policy and actually tested runtime(s) | |
| Manifest identity, lock identity, approved artifact source | |
| Exact command, working directory and selected environment | |
| Discovered Ruff files and effective settings | |
| Mypy selected config, source-to-module trace, diagnostics | |
| Expected versus actual results, stdout/stderr and exit status | |
| Test methods/subtests and independently derived cases | |
| Negative-control defect, observed finding and restoration | |
| Test file hashes/diff before and after | |
| Configuration change rationale and alternatives | |
| Reconstructed environment results | |
| Outstanding blockers, assumptions and remediation | |
| Independent technical defence (assistance disclosed) | |

For each required activity use `Pass`, `Failed`, `Not run`, or `Not applicable (reason)`. Do not treat `Not run` as a pass. A successful baseline does not replace the negative control, and a negative control does not establish that the restored baseline is clean. Save both.

### 18.2 Proposed lesson-level mastery gate

| Dimension | Points | Required evidence |
|---|---:|---|
| Concepts and config ownership | 20 | Explain syntax/schema/policy, metadata and interpreter/target differences without notes. |
| Configuration and scope | 20 | Actual Ruff/mypy discovery and precedence results, matching package override. |
| Reproducible environment | 15 | Recorded versions and reviewed lock, successful clean reconstruction. |
| Runtime correctness and diagnostic controls | 25 | Independent tests, lint/type/format/behavior failures detected, original baseline restored. |
| Independent engineering and review | 20 | Original exercise/project, justified configuration choices, safe review and defence. |
| Total | 100 | |

A proposed threshold is 80/100, with mandatory vetoes: no pass if tools required by the lesson were not actually executed, application or tests were omitted from the intended quality scope, tests were weakened, any required negative control was undetected, a critical bug/security issue is unresolved, evidence was invented or the learner cannot explain significant changes independently. This is a lesson-level teaching rubric, not a replacement for the stage's authorized completion gate.

Before moving on, be able to reconstruct the manifest, explain each relevant key, run a repeatable quality gate from the intended environment, prove what was checked, demonstrate failures and restoration, and defend why simpler alternatives might be preferable. If actual Ruff or mypy execution is blocked, finish the available tasks and plan an authorized rerun. Do not mark the subcategory mastered.

### 18.3 Cleanup and handoff

Preserve only the intended final lab/project source, manifest, lock and redacted evidence. Remove temporary negative-control files and competing configurations by exact name from the disposable workspace. Verify the intended config and test identity before deleting unneeded caches or environments. Avoid deleting system Python, shared dependency caches or other developers' files. Do not publish the teaching distribution or push the practice repository without authorization.

This lesson completes SC03's planned content. The next scheduled file is [10-docstrings-readmes-and-user-documentation.md](../SC04-Documentation-and-Version-Control-Habits/10-docstrings-readmes-and-user-documentation.md). It will teach how to communicate contracts and reproduce the workflows you have now configured. The subsequent module project will integrate environment, installation, quality and documentation into a reproducible CLI package. Later Module 11 expands type-system depth, Module 09 expands verification, Module 22 covers distribution and Module 23 applies code review and safe refactoring.

**Final mental model:** the manifest expresses intent; the environment determines which tools execute; effective configuration determines what is checked; diagnostics and negative controls reveal whether the intended checks actually operate; runtime tests and review establish additional evidence. Each layer has a distinct job. Professional engineering is being able to explain and reproduce all of them, not merely producing a green terminal.
