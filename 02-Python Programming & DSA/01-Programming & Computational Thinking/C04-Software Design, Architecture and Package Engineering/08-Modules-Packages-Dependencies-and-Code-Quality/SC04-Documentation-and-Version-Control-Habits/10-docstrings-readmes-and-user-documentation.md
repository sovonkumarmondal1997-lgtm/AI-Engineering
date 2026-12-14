# Docstrings, READMEs, and User Documentation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC04-Documentation-and-Version-Control-Habits/`  
**File:** `10-docstrings-readmes-and-user-documentation.md`  
**Scheduled position:** Category 12/77 · Module 12/19 (original filename numbering retained)  
**Baseline:** CPython 3.13; local package example uses setuptools 82.0.1 and pip 25.1.1 as teaching versions, not claims about the latest releases.  
**Learning method:** Theory → examples → guided coding → independent practice → project → assessment → mastery.

## 1. Purpose and learning objectives

Imagine that you have written a Python function that calculates how many evaluation records a model-testing job will process. It works on your machine, but a colleague cannot tell whether the function accepts a string, whether zero is allowed, how invalid inputs are reported, or how to install the command that uses it. They inspect the implementation, make assumptions and duplicate the calculation. Six months later, their implementation and yours disagree.

This is an engineering failure even if your original program is correct. The problem is not a shortage of comments. It is the absence of an accessible, accurate contract and a reproducible usage workflow.

Technical documentation is the written interface between a software component and the people who use, maintain, review or operate it. Good documentation reduces the amount of implementation detail a consumer must understand, and makes assumptions, dependencies, behavior and limitations explicit. It does not make an incorrect program correct. It helps people discover what the program promises and how to check that promise.

By the end of this lesson you should independently be able to:

1. Decide whether information belongs in a comment, docstring, README, public API reference, tutorial, how-to guide or troubleshooting document.
2. Write valid module, function, class and method docstrings and inspect their runtime representation.
3. Describe inputs, types, units, constraints, outputs, exceptions, side effects and examples without merely repeating a signature.
4. Design a README that allows an authorized reader to install and execute a Python project in a clean environment.
5. Document CLI arguments, defaults, supported environments, limits, errors, recovery and license status honestly.
6. Verify documentation against real software using help inspection, executable examples, installed-package smoke tests and independent behavioral tests.
7. Detect stale documentation, repair the appropriate contract or implementation, and maintain documentation in the same reviewable change as code.
8. Review AI-generated documentation for unsupported claims, fabricated commands, unsafe examples and missing behavior.

### Why this matters in AI engineering

A preprocessing function might accept a feature in seconds while the consumer assumes milliseconds. A model SDK might have a default retry policy that a developer mistakes for a guaranteed result. A training job might expect a specific dependency environment that its README fails to specify. In each example, correct syntax and even passing tests are not enough to communicate the usage contract. Documentation is a practical part of reusable software design, package engineering and technical handoffs.

## 2. Prerequisites, learning sequence and boundaries

| Prior topic | Readiness check | Remediation |
|---|---|---|
| C01 functions, arguments, return values, names and comments | Explain the difference between `return` and `print`; identify a function's caller. | Revisit Module 04 function definitions and contracts. |
| C02 exceptions, input validation and CLI programs | Predict the result of converting an invalid integer string and explain stdout, stderr and exit status. | Revisit Modules 06–07. |
| 08.01–04 modules, import safety and project layout | Explain why importing a library should not start a CLI; find the `src/` package. | Reproduce the package-layout lesson. |
| 08.05–06, 08.08 and 08.13 dependency/environment workflows | Identify the interpreter, distribution and environment; distinguish a declared version from a tested version. | Repeat a local environment setup and install. |
| 08.07, 08.09 and 08.11 quality tooling | Distinguish annotations, formatting, linting and behavioral verification. | Review the earlier lessons; record unavailable analyzers as not run. |

Module 10 will teach object-oriented programming systematically later. This lesson uses a small class to demonstrate documentation placement and method contracts, not advanced class design. You only need to know that an object groups state and behavior, and that `self` refers to the instance passed to a method. Simple standard-library `unittest` examples are a preview of Module 09, not a substitute for that module.

Study order: first read Sections 3–6; then reproduce the documentation introspection examples; then build and install the complete guided package; then deliberately introduce and correct documentation drift; finally complete independent exercises and the mini-project. A suggested budget is 4–6 hours for core work plus 2–3 hours for the independent project, depending on prerequisites. No time estimate is a mastery criterion.

**Scope:** this file owns documentation for small Python projects, docstrings and executable usage examples. Module 08.12 owns Git workflow depth; Module 16 owns public API design and compatibility policy; Module 22 owns full distribution and publishing; Module 23 owns advanced review and refactoring. Automated documentation sites, Sphinx/MkDocs build systems, hosted publishing, localization infrastructure, enterprise runbooks and API governance are awareness or later topics, not mandatory here.

All exercises use synthetic data and disposable local directories. No credentials, customer datasets, external API calls, GPU, publishing, administrator access or system Python modifications are required. Commands and outputs in this lesson are instructions and expected outcomes, not claims about your own execution. Use your actual results in the evidence record.

## 3. What documentation is and where it belongs

### 3.1 The audience determines the document

A consumer of a library wants to know how to call it, not how every loop works. A maintainer wants the rationale behind a surprising implementation. An operator wants to know how to start the program, interpret failures and recover. An onboarding engineer wants a complete minimal workflow. Each audience has a different question.

| Documentation surface | Primary audience and question | Example |
|---|---|---|
| Comment (`#`) | Maintainer: why is this implementation unusual? | Why a string length limit is checked before integer conversion. |
| Docstring | Python consumer: what does this object promise? | `parse_count` accepts 1–9 ASCII digits after trimming; raises `ValueError` otherwise. |
| Public API reference | Library consumer: which supported names, parameters, results and errors can I depend on? | `from evalcountdoc import parse_count` and its contract. |
| README | New user/contributor: what is this project and how do I get started? | Interpreter requirement, install steps, example and test command. |
| Tutorial | Learner: how do I develop the skill step by step? | Guided first evaluation-count job. |
| How-to guide | User with a goal: how do I perform a specific task? | Change the multiplier safely. |
| Troubleshooting guide | User with a failure: what should I inspect and change? | Wrong interpreter, unknown flag, invalid count. |
| Architecture/decision note | Maintainer: why was this boundary selected? | Why the reusable calculation has no CLI dependency. |
| Changelog/migration note | Existing user: what changed and what must I do? | Flag rename and supported replacement. |

These are roles, not mandatory directories. A five-file library can put short usage, limitations and troubleshooting sections in one README. Split only when a document has grown difficult to navigate or different audiences need independent references. Repetition increases maintenance cost because copied statements can drift independently.

### 3.2 Documentation hierarchy and responsibility

```text
New user
   |-- README: install + first successful run
   |-- CLI --help: arguments + defaults
   `-- API reference / docstrings: behavior + errors

Maintainer
   |-- Code + comments: implementation and rationale
   |-- Tests: executable evidence for selected behavior
   `-- Change review: reconcile implementation, tests and docs
```

A README should point to the supported interface. A docstring should state behavior close to its implementation. Tests should independently establish whether that behavior is true. If the documents disagree, do not simply choose the one that is easiest to edit: identify the intended contract and resolve the discrepancy.

### 3.3 Specification, implementation, example and observation

A specification says what **should** happen; implementation is the actual code; a worked example illustrates one case; an observation records what actually happened when a command ran. For `parse_count("007")`, the documented rule might say leading zeros are accepted, the example gives `7`, and a test confirms it. If the implementation changes to reject leading zeros, the code can be functioning as written but violate the documented rule. Decide whether to restore the behavior or intentionally change the public contract with a compatibility plan.

Documentation is therefore not a replacement for requirements, tests, code review, dependency checks or security review. A successful example covers a particular input, not every allowed input or platform. Do not claim a tool is production-ready just because its README is polished.

## 4. Comments and docstrings from first principles

### 4.1 Comments explain reasoning

A normal source comment begins with `#` outside a string and continues to the end of that physical line. Python does not treat it as a runtime statement. Tool-specific comment directives (such as a narrow linter suppression) may still affect tools; they are not Python behavioral contracts.

Bad comment:

```python
# Multiply count by 2.
result = 7 * 2
```

The comment duplicates a self-explanatory operation. If the multiplication changes, the comment can become misleading.

Better comment in context:

```python
def bounded_ascii_count(raw: str) -> int:
    value = raw.strip()
    # Bound input size before conversion so this interface never parses huge integers.
    if not 1 <= len(value) <= 9 or not value.isascii() or not value.isdecimal():
        raise ValueError("expected 1 to 9 ASCII digits")
    return int(value)
```

The comment describes why the validation order matters. It does not assert a security guarantee against all large input costs: `strip()` still reads input, and the string already exists in memory. Good comments explain non-obvious constraints, algorithmic rationale, compatibility workarounds or why an apparent simplification is incorrect. Remove dead commented-out code rather than preserving confusing alternatives; source control can retain history.

### 4.2 What makes a string a docstring?

A docstring is a string literal used as the first statement of a module, function, class or method body. Python stores that documentation on the corresponding object as `__doc__` under normal execution. Triple double quotes are a convention that works for one-line and multiline documentation; they are not what makes a string a docstring. Position and literal form matter. A comment before the docstring is fine because it is not a statement.

Predict the following before running it in a fresh Python interpreter:

```python
def increment(value: int) -> int:
    """Return the next integer."""
    return value + 1


def misplaced(value: int) -> int:
    result = value + 1
    """Return the next integer."""
    return result


def computed(value: int) -> int:
    f"Return the next integer after {value}."
    return value + 1


print(increment.__doc__)
print(misplaced.__doc__)
print(computed.__doc__)
print(increment(4))
```

Expected output:

```text
Return the next integer.
None
None
5
```

The second string appears after an assignment, and the third is a formatted string expression rather than a docstring literal. Neither becomes the object's docstring. A multiline string somewhere in the body is not a block comment either. In some cases a documentation tool can recognize special additional string literals, but Python does not expose them as the object's ordinary `__doc__`.

### 4.3 How docstrings become useful runtime information

```text
Source file with first-statement string literal
          |
          v
Parser / compiler recognizes documentation position
          |
          v
Module initialization or definition creates object
          |
          v
Object.__doc__ (normal execution)
          |
          +--> help(object) / pydoc
          +--> inspect.getdoc(object)
          `--> documentation and example tools
```

For functions, defining the function creates a function object without running its ordinary body. You can read its docstring without calling the calculation. Modules must generally be imported to inspect live objects, which can execute module initialization. Only inspect trusted modules in an authorized environment. `help()` is not a sandbox. `inspect.getdoc()` cleans indentation and may obtain inherited documentation for supported objects; it is not necessarily identical to direct `__doc__`. The interactive help system may display information from comments when a docstring is absent, so a visible help description is not proof that the object has a docstring.

CPython can omit docstrings under `-OO`. Never place executable business rules, mandatory validation or essential runtime configuration in docstrings. Tools that rely on docstrings may not find them in such a process. Test behavior in normal mode and only use optimization flags when the project actually supports them.

### 4.4 One-line and multiline conventions

A one-line docstring is suitable for a short, unsurprising behavior. Start with an action-oriented summary, capitalize and end with punctuation. Use a multiline docstring when a reader needs constraints, failure behavior or examples. Start with a summary, blank line, then details. In multiline form, place closing quotes on their own line. PEP 257 provides conventions rather than Python syntax requirements for the prose structure.

```python
def is_empty(count: int) -> bool:
    """Return whether count equals zero."""
    return count == 0
```

A signature already describes a parameter's name and annotation, so a docstring should add semantic information rather than rewrite every annotation. For example, `timeout: float` does not tell a user whether the unit is seconds, whether zero disables the timeout, or whether negative values raise an exception. Those details belong in the contract.

## 5. Writing useful function and public API contracts

### 5.1 The contract checklist

For each public callable, identify the purpose, supported import path, parameter meanings, acceptable types and values, default behavior, result type and semantics, exceptions and conditions, externally observable side effects, and a representative example. Add units, ordering, mutability, ownership or performance constraints only when relevant and verified. Do not invent promises such as thread safety or constant-time behavior.

Consider this roadmap example. The contract is: accept a string containing 1–9 ASCII decimal digits after surrounding whitespace is removed. Leading zeros are allowed. Return the corresponding nonnegative integer. Reject signs, empty text, decimals, Unicode decimal digits and longer strings. Reject a non-string separately. These are project-specific design decisions, not universal Python integer rules.

```python
def parse_count(raw: str) -> int:
    """Parse a bounded nonnegative decimal count.

    Args:
        raw: Text with 1 to 9 ASCII digits after trimming whitespace.
            Leading zeros are allowed.

    Returns:
        An integer from 0 through 999999999, inclusive.

    Raises:
        TypeError: If raw is not a string.
        ValueError: If the trimmed text violates the digit or length rule.
    """
    if not isinstance(raw, str):
        raise TypeError("raw must be a string")
    text = raw.strip()
    if not 1 <= len(text) <= 9 or not text.isascii() or not text.isdecimal():
        raise ValueError("count must contain 1 to 9 ASCII digits")
    return int(text)
```

Trace `parse_count(" 007 ")`: the type check passes, whitespace is removed, the remaining three characters satisfy the ASCII and decimal predicates, and conversion returns `7`. Trace `parse_count("-1")`: its length is acceptable but the decimal predicate fails, so a `ValueError` is raised before conversion. Trace `parse_count(7)`: a static checker should object to the argument, but Python permits the call; the explicit boundary check raises `TypeError`. The annotation alone does not enforce the contract.

| Input | Expected result | Reason |
|---|---|---|
| `"0"` | `0` | Lower boundary |
| `" 007 "` | `7` | Trim surrounding whitespace, allow leading zeros |
| `"999999999"` | `999999999` | Upper boundary |
| `"1000000000"` | `ValueError` | Ten digits |
| `"-1"`, `"+1"`, `"1.0"` | `ValueError` | Not ASCII digits only |
| `"１２"` | `ValueError` | Unicode decimal digits are outside this contract |
| `""`, `" "` | `ValueError` | Empty after trimming |
| `7`, `None` | `TypeError` | Wrong input type |

Why document the length limit rather than just saying "nonnegative integer"? Because the latter would make a consumer expect `"1000000000"` to work. The narrower rule is an interface decision, and therefore must be visible to the consumer. This implementation scans the input and trims whitespace, so time is O(n) and temporary storage may be O(n), where n is the input length. Conversion is bounded by the nine-digit limit. No benchmark, constant-memory or denial-of-service guarantee is implied.

### 5.2 Docstring styles and conventions

This lesson uses Google-style `Args:`, `Returns:` and `Raises:` headings for detailed callable documentation. Those headings are prose conventions. Python itself does not interpret or enforce them. PEP 257 provides general structure; Google style, NumPy style and reStructuredText field lists are alternatives. Choose the convention used by the repository or documentation generator; do not mix styles randomly.

For the same small function, examples of alternatives are:

```python
def twice(value: int) -> int:
    """Return twice the supplied integer."""
    return value * 2
```

```python
def twice(value: int) -> int:
    """Return twice the supplied integer.

    Parameters
    ----------
    value : int
        Number to double.

    Returns
    -------
    int
        Twice the input.
    """
    return value * 2
```

The NumPy-style example is useful for comparing formatting, not necessary for so simple a function. Long documentation is justified by non-obvious behavior, not by a minimum line count. A project that renders documentation with a specific parser should check that the chosen format is supported. A linter can check selected docstring conventions if configured; the baseline Ruff rule set in earlier files does not automatically enforce complete semantic documentation. Adding a rule does not validate the truth of prose.

### 5.3 What not to document as a promise

Do not describe internal variable names, exact algorithm steps, exception text or private helper paths as stable unless consumers are explicitly allowed to depend on them. An exception's type and condition are usually more stable and useful than its full message. If a documented machine-readable error code is part of the public API, preserve it or manage a compatibility change. Avoid vague claims such as "fast", "secure", "supports every Python version", "always returns correct predictions" or "production-ready" without defined evidence. Instead state measurable scope: for example, a pure-Python local demonstration designed for Python 3.13, processing synthetic counts only.

### 5.4 Public API versus implementation details

A public Python API is a supported way for other code to interact with your package. It is not necessarily a network service. The same contract can be exposed at a stable package import path even if the implementation is split across modules. A leading underscore is an internal-name convention, not an access-control mechanism. Export lists such as `__all__` influence wildcard imports and help communicate intended names, but cannot prevent access to other attributes or establish compatibility on their own. Use documentation, tests and maintenance policy together.

A small API reference entry might be:

| Field | Supported contract |
|---|---|
| Import | `from evalcountdoc import parse_count` |
| Signature | `parse_count(raw: str) -> int` |
| Input | Trimmed string of 1–9 ASCII digits |
| Return | Integer in inclusive range 0–999999999 |
| Errors | `TypeError` for non-string; `ValueError` for malformed text |
| Side effects | No printing, file writes or network operations by the function |
| Example | `parse_count("007") == 7` |

The reference is a useful consumer-facing summary. A small project may rely on docstrings and a usage section instead of repeating this table in a separate website. Full compatibility and API lifecycle design belongs to Module 16.

## 6. Module, class and method documentation

### 6.1 Module docstring

Place the module's description at the top, before imports and other statements, except comments such as an encoding declaration. Explain the module's responsibility, notable exports, import-time behavior or important boundaries. Do not inventory every line or duplicate a README. The `__init__.py` docstring can explain the package's public entry points. An ordinary `.py` module and a package initialization module both have a module namespace.

A class docstring describes what its instances represent, invariants, constructor arguments, public attributes and relevant lifecycle or ownership. A method docstring describes behavior and parameters beyond `self`; mention mutation explicitly when it changes state. An `__init__` docstring may describe construction details according to project style. Avoid duplicating conflicting details between class and constructor documentation. A class method's own docstring and the class docstring are separate objects.

```python
class Counter:
    """Track a nonnegative integer count, starting at zero."""

    def __init__(self) -> None:
        self.value = 0

    def increment(self) -> int:
        """Increase the stored count by one and return the new count."""
        self.value += 1
        return self.value


counter = Counter()
print(Counter.__doc__)
print(Counter.increment.__doc__)
print(counter.increment())
print(counter.increment())
```

Expected output:

```text
Track a nonnegative integer count, starting at zero.
Increase the stored count by one and return the new count.
1
2
```

The class docstring describes the intended initial state and normal operations; it does not prevent a caller from directly modifying the public `value`. If maintaining an invariant against external mutation is part of the required contract, the implementation must also enforce it or constrain access appropriately. Do not mistake documentation for enforcement. Later OOP lessons revisit state ownership and encapsulation.

### 6.2 Guided Lab A — Inspect documentation and distinguish it from code

**Level:** beginner. **Goal:** demonstrate how documentation is exposed and identify misplaced strings. **Prerequisites:** Python functions, terminal and the earlier module lesson. **Tools:** Python 3.13 standard library only. **Workspace:** a new local folder `doc-introspection-lab/` outside your curriculum repository; create the file below using an editor. No dependencies, network or installation.

`doc_probe.py`:

<!-- fixture: doc_probe.py -->
```python
"""Small documentation-introspection demonstration."""

import inspect


def double(value: int) -> int:
    """Return twice the integer.

    Args:
        value: Integer to double.

    Returns:
        Twice the supplied value.
    """
    return value * 2


def undocumented(value: int) -> int:
    # This explanation is a comment, not the function's docstring.
    return value * 2


def misplaced(value: int) -> int:
    result = value * 2
    """This literal is too late to become a docstring."""
    return result


if __name__ == "__main__":
    print(double.__doc__.splitlines()[0] if double.__doc__ else None)
    print(inspect.getdoc(double) is not None)
    print(undocumented.__doc__)
    print(misplaced.__doc__)
    print(double(4))
```

From the folder, use the intended interpreter:

```bash
python --version
python doc_probe.py
python -c "import doc_probe; print(doc_probe.__doc__)"
python -c "from doc_probe import double; help(double)"
python -m pydoc doc_probe.double
python -OO doc_probe.py
```

Normal direct execution is expected to print:

```text
Return twice the integer.
True
None
None
8
```

The module import command prints its documentation only, not the guarded program output. `help` and `pydoc` should show the function name/signature and prose, but rendering, pager and heading details can vary. Under CPython `-OO`, the first two lines become `None` and `False` and the numeric result remains `8`.

**Tasks:** predict all outputs; move the misplaced string to the first statement and rerun; add a class with a method and inspect both docstrings without calling the method. Verify that importing the module alone prints nothing. If you see unexpected output, inspect the source path and entry guard before editing. If `help()` waits in a pager, use its quit command (often `q`), or run `pydoc` in a noninteractive terminal.

**Acceptance:** save the version, commands, expected and actual results, and an explanation of why ordinary behavior remains independent of docstrings. Restore the example or keep your edited copy clearly labeled. Stop if the interpreter or module source is not the intended one. Remove only the disposable folder through your file manager when no longer needed.

## 7. README and user documentation design

### 7.1 Minimum useful README

A README is normally the first navigation surface in a project. It should answer what problem the project solves, who should use it, how to get a first success, and where to go next. A README is often written in Markdown so that code, commands, links and prose are easy to render. Markdown is not executable by default.

A practical project README has a clear title and purpose, scope/non-goals, prerequisites, installation and setup, usage and expected results, configuration/defaults, failure/recovery guidance, tests, important limitations and license/status. Larger projects can link to separate API documentation or architecture notes; do not create a new hierarchy merely for a simple utility.

| Section | What to include | Avoid |
|---|---|---|
| Overview | One clear problem, audience and output | Marketing without behavior |
| Prerequisites | Supported Python range, tested version, platform scope, required build tools | "Install Python" with no version or environment context |
| Installation | Explicit directory, environment and commands; dependency/lock workflow | Global installation, secret credentials, stale command names |
| Quickstart | Smallest useful input, command, expected result and success criteria | A long example before the first useful output |
| Configuration | Name, type, allowed values, default and precedence if multiple sources | Hidden assumptions and undocumented defaults |
| Usage/API | Public import paths, arguments, return values, errors and examples | Internal implementation details as stable promises |
| Troubleshooting | Symptom, likely cause, safe diagnostic and recovery | Catching or ignoring failures merely to get green output |
| Development | Test invocation, working directory, style/check commands where available | Claiming unavailable tools passed |
| Limitations | Unsupported cases, environments, data assumptions, resource bounds | Unqualified production or security guarantees |
| License/status | Actual license or clearly stated unresolved rights/status | Fabricated MIT/Apache license or publication permission |

### 7.2 Installation instructions are a reproducibility contract

The previous lessons distinguished a distribution, an import package, a source tree and an environment. A README must preserve those distinctions. A user may clone a repository but still be unable to import a `src/` package until installation. `python -m pip` targets the interpreter used by the command. Activation changes shell command selection; it does not make all Python interpreters on the computer equivalent.

A user should be able to tell whether commands are meant to run from the repository root, whether a package has to be installed, and whether an environment is already active. A command using an explicit wheel must refer to an artifact that the build actually creates. Keep build dependencies separate from runtime dependencies. If a project uses uv with a reviewed lock, its README may use `uv sync --locked`; do not describe a missing lock as existing or silently regenerate it just to pass the setup. The guided project here deliberately uses a local wheel, a pinned build backend and no third-party runtime dependencies to isolate documentation skills. It is not a universal recommendation to replace uv or locks.

### 7.3 Usage and configuration

Separate configuration from examples: explain the meaning of a parameter once and demonstrate a typical value. In the guided project, `--multiplier` is an integer from 1 to 10, defaults to 2 and is supplied via the CLI. There is no environment-variable or config-file override, so no undocumented precedence rules. A future version with a config file should explicitly say which source wins (for example, explicit CLI flags may override file defaults, if that is how the program actually works).

Provide exact expected outputs for deterministic examples. Avoid copying terminal prompts into executable commands. Separate `bash`/PowerShell commands from Python REPL examples and from text output. For platform-specific commands, use labeled alternatives; do not present Bash syntax as valid PowerShell. Provide a minimal example first, then edge or error examples. `--help` should complement, not contradict, README examples.

### 7.4 Metadata, README and distribution

The `[project]` table in `pyproject.toml` can point `readme` at a Markdown file. Build tools can use that text as the distribution's long description. That metadata does not automatically guarantee a README is bundled as a standalone installed file, or that its links and commands work. A repository-relative link might render differently on a package index. For a local wheel, inspect `METADATA` and verify the description content where relevant. Do not claim a local distribution is published on PyPI or TestPyPI. Publishing and license metadata are covered in Module 22.

### 7.5 User-oriented versus maintainer-oriented instructions

A user needs to solve a task, such as obtaining `14` from an evaluation count of `7`. A developer needs to rebuild, run tests and inspect changes. Keep those workflows separate: an ordinary user who has a valid wheel does not need setuptools to run the installed package, while the developer who builds the wheel does. An operator may need failure signals and recovery instructions. A tutorial should teach progressively; a reference should be concise and searchable. A troubleshooting section should lead from observation to a safe diagnosis, not simply instruct the reader to delete or reinstall everything.

## 8. Guided Lab B — Create a documented, installable Python utility

### 8.1 Exercise specification

**Level:** intermediate. **Objective:** document a complete package from public function and class contracts to installation and CLI use. **Scenario:** a local synthetic evaluation-planning utility takes a base record count and a multiplier representing repeated passes; the planned work is their product. This is not a real ML evaluation metric or throughput predictor. **Prerequisites:** Sections 3–7, prior package-layout and environment lessons; basic class and exception awareness.

**Functional requirements:** parse count text; validate multiplier in the inclusive range 1–10; calculate a deterministic integer; print only the result on success; report invalid CLI inputs via argparse with exit status 2; provide CLI help; make imports silent; expose supported Python names. **Non-functional requirements:** no runtime external dependencies, no data/network I/O in reusable calculation, clear reproducible installation and documentation, bounded count conversion, no global system changes. **Tools:** Python 3.13, pip, approved setuptools 82.0.1 in a disposable builder, standard library; no Ruff/mypy required for the core documentation lab, though their project policy can be applied if available.

### 8.2 Project structure and dependency flow

Create a fresh, empty `evalcount-doc-lab/` directory in your local scratch area. These are exercise files, not additional curriculum tree entries. Enter the directory and create the exact structure using an editor:

```text
evalcount-doc-lab/
├── pyproject.toml
├── README.md
├── src/
│   └── evalcountdoc/
│       ├── __init__.py
│       ├── core.py
│       ├── cli.py
│       └── __main__.py
└── tests/
    └── test_contracts.py
```

```text
User / shell -> installed evalcount-doc or python -m evalcountdoc
                        |
                        v
                    cli.main  ---> parse_count + CountPolicy (core)
                        |                        ^
                        v                        |
                    stdout / errors      Python library consumer

README / docstrings / --help describe the supported boundaries.
Tests verify core, installed CLI and selected documentation examples.
```

`pyproject.toml`:

<!-- fixture: pyproject.toml -->
```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "evalcount-doc-lab"
version = "0.1.0"
description = "Local synthetic evaluation-count planning utility"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[project.scripts]
evalcount-doc = "evalcountdoc.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

The distribution name is `evalcount-doc-lab`, the import package is `evalcountdoc` and the installed console command is `evalcount-doc`. These are deliberately different. The version range expresses the intended teaching scope, not evidence that every 3.13 patch or OS has been tested. No license field is invented; a real reusable or public release requires an authorized rights and licensing decision. The pinned build dependency is not a runtime dependency.

`src/evalcountdoc/core.py`:

<!-- fixture: src/evalcountdoc/core.py -->
```python
"""Validate synthetic evaluation counts and calculate planned work."""

MAX_COUNT = 999_999_999


def parse_count(raw: str) -> int:
    """Parse a bounded nonnegative decimal count.

    Args:
        raw: Text with 1 to 9 ASCII digits after trimming whitespace.
            Leading zeros are allowed.

    Returns:
        An integer in the inclusive range 0 through 999999999.

    Raises:
        TypeError: If raw is not a string.
        ValueError: If the trimmed text violates the digit or length rule.

    Examples:
        >>> parse_count(" 007 ")
        7
        >>> parse_count("0")
        0
        >>> parse_count("-1")
        Traceback (most recent call last):
        ...
        ValueError: count must contain 1 to 9 ASCII digits
    """
    if not isinstance(raw, str):
        raise TypeError("raw must be a string")
    text = raw.strip()
    # Bound conversion and reject decimal characters outside the ASCII contract.
    if not 1 <= len(text) <= 9 or not text.isascii() or not text.isdecimal():
        raise ValueError("count must contain 1 to 9 ASCII digits")
    return int(text)


class CountPolicy:
    """Apply a repeat multiplier to a bounded integer count.

    Args:
        multiplier: Integer from 1 to 10 inclusive; defaults to 2.

    Raises:
        TypeError: If multiplier is not an exact int; bool is rejected.
        ValueError: If multiplier is outside the allowed range.

    The multiplier is read-only through the supported public property.
    Internal attributes are not part of the public API.
    """

    def __init__(self, multiplier: int = 2) -> None:
        """Initialize the policy with a validated multiplier."""
        if type(multiplier) is not int:
            raise TypeError("multiplier must be an integer")
        if not 1 <= multiplier <= 10:
            raise ValueError("multiplier must be between 1 and 10")
        self._multiplier = multiplier

    @property
    def multiplier(self) -> int:
        """Return the configured multiplier."""
        return self._multiplier

    def apply(self, count: int) -> int:
        """Return the planned record count without changing the policy.

        Args:
            count: Exact int from 0 through 999999999; bool is rejected.

        Returns:
            The product of count and the configured multiplier.

        Raises:
            TypeError: If count is not an exact int.
            ValueError: If count is outside the allowed range.

        Examples:
            >>> CountPolicy(3).apply(7)
            21
            >>> CountPolicy().apply(0)
            0
        """
        if type(count) is not int:
            raise TypeError("count must be an integer")
        if not 0 <= count <= MAX_COUNT:
            raise ValueError("count is outside the supported range")
        return count * self.multiplier
```

`src/evalcountdoc/__init__.py`:

<!-- fixture: src/evalcountdoc/__init__.py -->
```python
"""Public Python API for the local evaluation-count planning utility."""

from .core import CountPolicy, parse_count

__all__ = ["CountPolicy", "parse_count"]
```

`src/evalcountdoc/cli.py`:

<!-- fixture: src/evalcountdoc/cli.py -->
```python
"""Command-line adapter for the evaluation-count utility."""

import argparse

from .core import CountPolicy, parse_count


def main(argv: list[str] | None = None) -> int:
    """Print planned work for valid CLI input and return zero.

    Args:
        argv: Arguments without the executable name. None uses sys.argv[1:].

    Returns:
        Zero after successfully printing the integer result.

    Raises:
        SystemExit: For help (status 0) or invalid arguments (status 2).
    """
    parser = argparse.ArgumentParser(
        prog="evalcount-doc", description="Plan a synthetic evaluation count."
    )
    parser.add_argument("count", help="1 to 9 ASCII digits, after trimming")
    parser.add_argument(
        "--multiplier", type=int, default=2, help="integer from 1 to 10 (default: 2)"
    )
    args = parser.parse_args(argv)
    try:
        count = parse_count(args.count)
        policy = CountPolicy(args.multiplier)
    except (TypeError, ValueError) as exc:
        parser.error(str(exc))
    print(policy.apply(count))
    return 0
```

`src/evalcountdoc/__main__.py`:

<!-- fixture: src/evalcountdoc/__main__.py -->
```python
"""Allow the package to be executed with python -m evalcountdoc."""

from .cli import main

if __name__ == "__main__":
    raise SystemExit(main())
```

### 8.3 Walkthrough

The reusable function validates text at the boundary; the class holds a validated multiplier and exposes a read-only public property. `@property` is a standard Python mechanism to expose a method as an attribute; the later object-model lessons teach descriptors in depth. This example uses exact `int` checks intentionally to exclude `bool` (a subclass of `int`) and other integer subclasses. It is a project-specific choice, not a general requirement. The docstring states that choice. A leading underscore marks `_multiplier` as internal; it does not prevent a caller from deliberately mutating it. The supported interface does not offer a public setter. The method `apply` does not change state.

The CLI receives strings from argparse and converts the multiplier using `type=int`. This flag therefore follows argparse's integer parsing, whereas count text has the explicitly narrower ASCII-digit rule. The help text distinguishes the two. If count or multiplier is invalid, `parser.error` reports usage plus an error on stderr and exits with status 2. A valid input prints the result to stdout and returns 0. `--help` is handled by argparse and exits 0. The function docstring for `main` does not pretend help returns 0 normally; help raises `SystemExit(0)` inside the parser. The console wrapper and `__main__.py` translate normal return values into exit status.

For `evalcount-doc 7 --multiplier 3`, the CLI receives the input, parses `7`, validates multiplier `3`, computes `21`, prints the result and exits successfully. For `evalcount-doc -1`, `parse_count` raises the documented error and the CLI translates it into a usage failure. Direct library consumers still receive the Python exceptions, not CLI termination. This separation allows training and inference code to reuse the computation without importing or invoking command-line parsing.

### 8.4 Write the README as the user's first interface

Create `README.md` with exactly the content inside the outer four-backtick fence. The inner three-backtick fences are part of the README; do not remove them. This is a complete example you can follow without reading the implementation.

<!-- fixture: README.md -->
````markdown
# Evaluation Count Documentation Lab

Plan a synthetic number of evaluation-record visits by multiplying a base count by a repeat multiplier. This is a local teaching utility, not a model evaluator or performance estimator.

## Requirements and status

- Python 3.13 with `venv` and pip available.
- No third-party runtime dependencies.
- For building from source: a disposable builder with approved setuptools 82.0.1 and pip (teaching baseline 25.1.1). Obtain the build tool from an authorized local wheelhouse or existing reviewed builder; do not install it globally.
- Intended Python range: `>=3.13,<3.14`. Verify your actual platform and patch version; portability has not been established for all platforms.
- Local exercise only; no public release or redistribution license is asserted.

## Build and install

Run from the directory containing this README and `pyproject.toml`. Use a Python 3.13 builder that already has the required build backend. Build the wheel locally without network access or automatic dependency acquisition:

```bash
python --version
python -c "import setuptools; print(setuptools.__version__)"
python -m pip wheel --no-index --no-deps --no-build-isolation --no-cache-dir --wheel-dir dist .
```

The backend version should be `82.0.1`; if it is not, stop and use the approved builder. The expected artifact is `dist/evalcount_doc_lab-0.1.0-py3-none-any.whl`. A prebuilt reviewed wheel can be used instead of building. Create a new runtime environment (do not reuse an existing environment named `.venv`).

```bash
python -m venv .venv
```

On Linux/macOS (POSIX shell), activate it with:

```bash
source .venv/bin/activate
```

On Windows PowerShell, use:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell execution policy prevents activation, use the explicit `.venv\Scripts\python.exe` and `.venv\Scripts\evalcount-doc.exe` paths instead; do not change system policy just for this exercise. In POSIX the explicit paths are `.venv/bin/python` and `.venv/bin/evalcount-doc`.

With the new environment selected, run:

```bash
python -m pip --version
python -m pip install --no-index --no-deps --no-cache-dir dist/evalcount_doc_lab-0.1.0-py3-none-any.whl
python -m pip check
```

The pip path should point inside `.venv`, and dependency checking should succeed. This checks metadata consistency, not every application behavior.

## Quickstart

```bash
evalcount-doc 7
```

Expected stdout:

```text
14
```

The equivalent module command is `python -m evalcountdoc 7`.

## Configuration and usage

| Argument | Meaning | Default / allowed values |
|---|---|---|
| `count` | Base count as text | Required; 1 to 9 ASCII digits after trimming, leading zeros accepted |
| `--multiplier` | Number of repeated passes | 2; integer 1 through 10 |
| `--help` | Print usage and argument descriptions | Optional; exits successfully |

```bash
evalcount-doc 7 --multiplier 3
evalcount-doc 0
evalcount-doc --help
```

The first two commands print `21` and `0`, respectively. The third prints help. No files, environment-variable settings or network services are needed by the application. CLI errors are written to stderr; invalid arguments exit with status 2. A valid calculation exits with status 0.

## Python API

The public names are `parse_count` and `CountPolicy`, imported from `evalcountdoc`. The calculation does not print or access files.

```pycon
>>> from evalcountdoc import CountPolicy, parse_count
>>> parse_count(" 007 ")
7
>>> CountPolicy(3).apply(7)
21
>>> CountPolicy().apply(0)
0

```

`parse_count` raises `TypeError` for non-string inputs and `ValueError` for invalid count text. `CountPolicy` accepts exact integers 1–10 and rejects booleans and other types with `TypeError`, out-of-range values with `ValueError`. Its `apply` method accepts exact integers 0–999999999, with the analogous type/range errors. The public `multiplier` property is read-only; internal attributes are unsupported. Use `help(parse_count)` or `help(CountPolicy)` for further details.

## Troubleshooting

- `ModuleNotFoundError`: check `python -c "import sys; print(sys.executable)"`, then `python -m pip show evalcount-doc-lab`. Install the local wheel into the intended environment if absent.
- Command not found: confirm environment selection; use `python -m evalcountdoc` with the correct interpreter or the explicit installed command path.
- Invalid count: use 1–9 ASCII digits; signs and decimal points are not accepted. `evalcount-doc -1` should report an error and exit 2.
- Invalid multiplier: supply an integer between 1 and 10; `evalcount-doc 7 --multiplier 0` should report an error and exit 2.
- Build backend missing: return to the approved builder rather than disabling required checks or fetching unreviewed packages.

## Development and verification

From the project root, with the runtime environment selected and the wheel installed:

```bash
python -m unittest discover -s tests -v
python -m doctest -v README.md
```

The tests check normal, boundary and invalid input cases, import safety, installed CLI behavior and selected executable documentation. Rebuild and reinstall into a fresh environment after changes to source or packaged metadata; a regular wheel installation does not automatically track source edits. Run configured lint/type checks separately if the project has those tools available.

## Limitations

Only synthetic nonnegative integer counts are supported; the utility does not run models, read datasets, estimate cost, measure throughput or validate production workloads. Counts are bounded to 9 digits before conversion, but input is already in memory and whitespace trimming still scans it. No performance or security certification is claimed. No GPU, service or API key is needed. Windows/macOS execution must be verified on those platforms before claiming tested support.

## License and cleanup

This is a local learning fixture. No public publishing or redistribution permission is asserted by this README. Establish rights and select a license before distributing a real project. Deactivate the environment if you activated it, then remove only the disposable exercise directory when finished. Do not remove a shared environment or system interpreter.
````

### 8.5 Review the README before running it

Check that the build instructions start with a reviewed builder, that the expected filename follows the configured distribution and version, that the new environment is distinct, and that the first user-facing command actually uses the declared console script. The README does not pretend the ordinary user needs an external index or a published package. It separates intended interpreter compatibility from tested compatibility. It explicitly records unknown license status rather than claiming the software is free to redistribute. For a real project, a license decision is a release prerequisite, not something to postpone indefinitely.

Predict what would happen if you ran the CLI from an unrelated directory before installation. A source tree with a `src/` layout does not automatically make the package importable. After a regular wheel installation, the installed code is available through the environment regardless of the original working directory (provided no conflicting environment/path conditions). This is a useful independent check of the README's setup contract.

## 9. Guided Lab C — Verify docstrings, README examples and installed behavior

### 9.1 Verification strategy

**Level:** intermediate. **Goal:** independently check the public contract and selected documentation claims using actual code. **Workspace:** the Lab B project. **Tools:** standard library, installed wheel, approved builder. **Constraints:** do not edit expected values to match a defect, do not execute arbitrary commands extracted from untrusted documentation, and do not test by importing the source tree through a temporary path hack. For all tests, use the intended installed environment.

There are distinct verification layers:

| Layer | Check | What remains unproven |
|---|---|---|
| Syntax | Python compiles; TOML parses; Markdown fences are paired | Truth of documentation or behavior |
| Introspection | Public objects have docstrings and help describes their contract | Whether every claim is correct |
| Executable examples | `doctest` compares selected interactive examples with actual output | Uncovered branches and shell commands |
| Independent tests | Boundary cases, error types, import safety, installed command | Every possible input and platform |
| Clean-reader rehearsal | Another reader follows setup and uses the artifact without hidden steps | Universal reproducibility, security or production readiness |
| Review | Compare changed implementation, test oracle and prose | Human review is fallible; important claims still need evidence |

`doctest` looks for Python interactive examples, executes them and compares expected results. It is not a Bash test runner or Markdown validator. For Markdown fenced examples, a blank line after the expected output prevents a closing fence from being mistaken for expected output. Doctest can execute arbitrary Python in examples; review every file before running it. Prefer deterministic, small examples without timestamps, random IDs, memory addresses, live APIs or secrets. An expected exception can be shown as a traceback pattern; avoid depending on arbitrary stack frames. An exception message asserted by an example becomes a maintenance dependency even if the general API promises only its type and condition.

### 9.2 Independent behavioral tests and documentation checks

Create `tests/test_contracts.py`. This is a guided example of simple `unittest` testing, not the full testing curriculum. Each assertion states an independently derived expected result. Tests that pass only because the program returns what the test itself calculates are weak oracles.

<!-- fixture: tests/test_contracts.py -->
```python
"""Check the public contract and selected executable documentation."""

import doctest
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

from evalcountdoc import CountPolicy, parse_count
from evalcountdoc import core

ROOT = Path(__file__).resolve().parents[1]


class ContractTests(unittest.TestCase):
    """Verify deterministic public behavior independently of examples."""

    def test_parse_valid(self) -> None:
        for raw, expected in (("0", 0), (" 007 ", 7), ("999999999", 999999999)):
            with self.subTest(raw=raw):
                self.assertEqual(parse_count(raw), expected)

    def test_parse_invalid(self) -> None:
        for raw in ("", " ", "-1", "+1", "1.0", "１２", "1000000000"):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_count(raw)
        with self.assertRaises(TypeError):
            parse_count(7)  # type: ignore[arg-type]  # Deliberate runtime negative test.

    def test_policy(self) -> None:
        self.assertEqual(CountPolicy().apply(7), 14)
        self.assertEqual(CountPolicy(3).apply(7), 21)
        self.assertEqual(CountPolicy(1).apply(0), 0)
        self.assertEqual(CountPolicy(10).apply(999999999), 9999999990)
        self.assertEqual(CountPolicy(3).multiplier, 3)

    def test_invalid_policy(self) -> None:
        for value in (0, 11):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    CountPolicy(value)
        with self.assertRaises(TypeError):
            CountPolicy(True)
        with self.assertRaises(TypeError):
            CountPolicy().apply(True)
        for count in (-1, 1000000000):
            with self.subTest(count=count):
                with self.assertRaises(ValueError):
                    CountPolicy().apply(count)

    def test_docstrings(self) -> None:
        result = doctest.testmod(core, report=False)
        self.assertGreaterEqual(result.attempted, 5)
        self.assertEqual(result.failed, 0)

    def test_readme_examples(self) -> None:
        result = doctest.testfile(
            str(ROOT / "README.md"), module_relative=False, encoding="utf-8", report=False
        )
        self.assertGreaterEqual(result.attempted, 4)
        self.assertEqual(result.failed, 0)

    def test_installed_cli(self) -> None:
        with tempfile.TemporaryDirectory() as outside:
            for arguments, expected in ((["7"], "14\n"), (["7", "--multiplier", "3"], "21\n"), (["0"], "0\n")):
                with self.subTest(arguments=arguments):
                    result = subprocess.run(
                        [sys.executable, "-m", "evalcountdoc", *arguments],
                        cwd=outside, capture_output=True, text=True, timeout=10, check=False,
                    )
                    self.assertEqual((result.returncode, result.stdout, result.stderr), (0, expected, ""))
            for arguments in (["-1"], ["7", "--multiplier", "0"]):
                with self.subTest(arguments=arguments):
                    result = subprocess.run(
                        [sys.executable, "-m", "evalcountdoc", *arguments],
                        cwd=outside, capture_output=True, text=True, timeout=10, check=False,
                    )
                    self.assertEqual(result.returncode, 2)
                    self.assertEqual(result.stdout, "")
                    self.assertIn("error:", result.stderr)

    def test_console_and_help(self) -> None:
        name = "evalcount-doc.exe" if os.name == "nt" else "evalcount-doc"
        command = Path(sys.executable).parent / name
        with tempfile.TemporaryDirectory() as outside:
            result = subprocess.run(
                [str(command), "7", "--multiplier", "3"], cwd=outside,
                capture_output=True, text=True, timeout=10, check=False,
            )
            self.assertEqual((result.returncode, result.stdout), (0, "21\n"))
            result = subprocess.run(
                [str(command), "--help"], cwd=outside,
                capture_output=True, text=True, timeout=10, check=False,
            )
            self.assertEqual(result.returncode, 0)
            self.assertIn("--multiplier", result.stdout)
            self.assertIn("default: 2", result.stdout)

    def test_import_is_silent(self) -> None:
        with tempfile.TemporaryDirectory() as outside:
            result = subprocess.run(
                [sys.executable, "-c", "import evalcountdoc; import evalcountdoc.cli"],
                cwd=outside, capture_output=True, text=True, timeout=10, check=False,
            )
            self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "", ""))


if __name__ == "__main__":
    unittest.main()
```

The single `type: ignore[arg-type]` is a deliberately narrow suppression for a runtime-negative test that violates an annotated interface on purpose. It is not a license to suppress unrelated diagnostics. `bool` is a subclass of `int` and can satisfy a static `int` annotation; the explicit exact-type checks establish the stricter runtime contract. The file demonstrates test semantics; it is not a claim that a specific Ruff/mypy configuration passes. If your project uses those tools, run them separately and resolve findings without weakening the tests.

Each subprocess uses an argument list rather than a shell string, a finite timeout, and a disposable unrelated working directory. `sys.executable` binds module execution to the test environment; the console path uses the corresponding environment's scripts directory. For this lab the tests are executed with the project-local venv interpreter. Test files remain in the source repository; they do not have to be inside the installed wheel.

### 9.3 Build, install and execute the documented workflow

Follow the README exactly in a new directory. If no approved backend is available, stop at the build prerequisite, record the blocker and complete Lab A or theory without pretending the installed tests ran. Do not fetch unknown artifacts or install globally. The build is intentionally non-isolated because the required backend is already available in the approved builder; it does not prove isolated-build reproducibility. The fresh runtime environment does not inherit the builder's packages.

Record the following commands and results after activation (or use explicit paths as documented):

```bash
python -c "import sys; print(sys.executable)"
python -c "import evalcountdoc; print(evalcountdoc.__file__)"
python -m pip show evalcount-doc-lab
python -m pip check
python -c "from evalcountdoc import parse_count; help(parse_count)"
python -m pydoc evalcountdoc.CountPolicy
python -m unittest discover -s tests -v
python -m doctest -v README.md
```

The package location should point inside the new runtime environment, not `src/`. The tests should report nine successful methods; doctest should report four attempted README examples and no failures. Doctest inside `test_docstrings` covers five examples in the installed core module. Inspect the actual attempt counts; zero attempted examples must never be counted as documentation verification. `pip check` checks installed dependency metadata, not docstrings or correct arithmetic.

Check the CLI separately from an unrelated directory: create another empty scratch folder and enter it using your shell; use the activated command or an absolute path to the intended interpreter and run `python -m evalcountdoc 7`. Expect `14`, exit 0. Return to the project root before running repository-relative tests. In POSIX, `echo $?` immediately after a command displays its status; in PowerShell, use `$LASTEXITCODE` immediately after a native executable. Do not compare exact argparse wrapping, terminal formatting or absolute paths across machines.

### 9.4 Inspect installed distribution metadata

From the runtime environment:

```python
from importlib.metadata import metadata

info = metadata("evalcount-doc-lab")
print(info["Name"])
print(info["Version"])
print(info["Requires-Python"])
print(info.get_payload().splitlines()[0])
```

Use the above as an interactive Python example or save it in a scratch file. Expected name/version are `evalcount-doc-lab` and `0.1.0`; the Python requirement is an equivalent `>=3.13,<3.14` specifier (order may differ); the first description line is the README heading. Some metadata APIs represent descriptions differently; `get_payload()` here inspects the message-style metadata of the demonstrated setuptools wheel. If a backend/version changes representation, inspect actual `METADATA` from the wheel before drawing a conclusion. The build metadata is evidence of what was declared, not a guarantee of support on every system.

### 9.5 Clean-reader rehearsal

Use a fresh copy of the five source/configuration files, README and tests in another authorized scratch folder. Do not copy `.venv`, `dist`, `build`, `__pycache__` or generated `*.egg-info` directories. A person who has not seen your hidden setup should follow only the README; alternatively do a solo clean-copy rehearsal and clearly label it self-review. Record each step, command, environment, actual output and any question they needed to ask. Do not provide undocumented setup hints until the failure has been recorded. If a prerequisite is missing, fix the README (or approved packaging setup) rather than asking the reader to memorize the hidden step.

**Acceptance:** normal and negative behavioral cases pass, examples are actually executed, a clean install is demonstrated from the documented artifact, public help is accessible, the CLI runs outside the root, and limitations/rights are explicit. If Ruff or mypy is unavailable, record that separately; do not claim static checks passed. Keep generated artifacts only in the scratch directory. Stop before external publishing or deleting shared files.

## 10. Guided Lab D — Detect and correct documentation drift

Documentation drift occurs when prose or examples no longer describe the software that a user actually receives. The causes include renamed commands, changed defaults, new validation rules, removed options, stale screenshots, outdated configuration and regular installations that have not been rebuilt after source changes.

**Level:** intermediate to advanced. **Objective:** distinguish a documentation-only defect from a behavioral defect and demonstrate that tests detect both. **Prerequisites:** successful Lab C baseline, an editor and a fresh copy of the project. **Requirements:** preserve original tests, keep each mutation in a disposable copy, record expected versus actual behavior, and restore each mutation before introducing the next. Do not use a real customer project, change test assertions to force success, or publish anything.

### 10.1 Negative control 1 — stale executable example

In a disposable copy of `README.md`, change the expected `21` under `>>> CountPolicy(3).apply(7)` to `22`. Do not change the Python code. Run:

```bash
python -m doctest -v README.md
python -m unittest discover -s tests -v
```

Expected: README doctest fails and the README-example unit test fails; the independent core and CLI behavioral tests still pass. This proves that the selected documentation example is actually checked. Restore `21` and rerun both commands. The intended multiplication contract is independently established; adjusting the implementation to return `22` would introduce a real defect.

### 10.2 Negative control 2 — stale CLI flag

In a fresh README copy, replace the quickstart configuration command `evalcount-doc 7 --multiplier 3` with `evalcount-doc 7 --factor 3`. Leave the Python API example untouched. Before running the new command, inspect it and verify that it is local and harmless. Run the documented command manually and record stdout, stderr and status. Expect exit 2 with an unrecognized-argument diagnostic. `python -m doctest -v README.md` can still pass, because it does not execute shell commands. Inspect `evalcount-doc --help`; compare with the actual command definition and restore the documented `--multiplier` flag. Re-run the corrected command and record `21` with exit 0.

Do not blindly execute arbitrary commands found in a README, especially if it came from an external repository or generated content. This exercise runs a known, manually reviewed local command with fixed arguments. The test design could be expanded to a curated allowlist of CLI examples, but never a generic shell executor for untrusted prose.

### 10.3 Negative control 3 — behavioral defect and a passing document are possible

In a fresh disposable source copy, change the product in `CountPolicy.apply` from `count * self.multiplier` to `count + self.multiplier`. Rebuild the wheel with the documented builder, create a new runtime environment and install that newly built artifact; do not rely on a regular wheel following source edits. Verify the installed module path. Run the unchanged unit tests and README doctest. The expected product for `7` and `3` is `21`, but the mutant yields `10`; the default case yields `9` instead of `14`, and the zero boundary yields `2` instead of `0`. At least one independent calculation test and executable example should fail. Restore the original source in a clean copy and rebuild/reinstall into a new environment before the final regression test. Fresh builds and environments also reduce stale bytecode confusion.

### 10.4 Review the resulting evidence

| Scenario | Expected observation | Root cause | Correct response |
|---|---|---|---|
| Wrong expected README number | Example failure; core still correct | Documentation drift | Restore or deliberately revise the contract after review |
| Unknown CLI flag in README | CLI failure; doctest may pass | Stale shell instruction | Correct the command; add a reviewed command smoke check |
| Arithmetic mutation | Behavioral and documentation examples fail | Implementation violates contract | Repair implementation, rebuild, retest |
| Source repaired but installed old wheel | Source looks correct, runtime may still fail | Wrong artifact/environment | Verify installation identity and rebuild/reinstall |

For each case capture actual output and return status; record what you changed, why, and what tests were left untouched. Keep a hash or diff of the original test file if possible. A simple standard-library command for a single file is `python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('tests/test_contracts.py').read_bytes()).hexdigest())"`. Hash equality confirms byte equality against the recorded baseline, not that the tests are complete or authentic. A clean regression must use the original expectations.

**Acceptance:** demonstrate all three negative controls, repair each, pass the unchanged checks afterward, explain why doctest did not catch the stale shell flag, and distinguish source changes from installed behavior. If any build or environment operation is blocked, record not run and do not mark this lab passed. Remove disposable copies only after saving evidence.

## 11. Systematic documentation debugging and maintenance

### 11.1 A debugging decision tree

```text
Reader reports a documentation failure
    |
    +-- Can the reader select the intended interpreter and artifact?
    |     No -> inspect environment, installed version and module location.
    |
    +-- Does the documented command exist in --help or project metadata?
    |     No -> check version, naming, working directory and stale instructions.
    |
    +-- Does the minimal input satisfy the documented contract?
    |     No -> clarify constraints or fix a misleading example.
    |
    +-- Does an independent test establish the promised behavior?
          No -> reproduce, identify intended contract, correct code or docs.
          Yes -> inspect environment-specific assumptions; report limitations.
```

| Symptom | Diagnostic | Corrective action |
|---|---|---|
| `__doc__` is `None` | Check the first statement and `sys.flags.optimize`; inspect the object actually imported. | Move the literal into the correct position or use normal Python execution. |
| `help` unexpectedly triggers work | Inspect package imports and top-level effects in trusted source. | Move startup into guarded entry points; do not import unknown code for discovery. |
| README command not found | `python -m pip show ...`; verify environment scripts directory. | Install the intended local artifact; use an explicit interpreter path. |
| Example passes on author machine but not fresh install | Compare package version, import path, dependency declarations and relative paths. | Document missing prerequisites; correct packaging or installation. |
| Doctest fails on a closing Markdown fence | Inspect expected-output boundaries and blank lines. | Add a blank line after expected output, not broad matching flags. |
| Doctest reports zero tests | Inspect prompt markers, selected module and optimization flags. | Fix discovery; check a minimum meaningful attempt count. |
| Help and README disagree on default | Run `--help` and a no-flag command; inspect the declaration and tests. | Resolve against the intended default; update code/docs together. |
| A new version breaks documented behavior | Reproduce with old and new installations and unchanged tests. | Restore behavior or coordinate an explicit compatibility change. |
| Package long description missing or stale | Inspect `pyproject.toml` and actual wheel metadata. | Correct readme declaration and rebuild. |
| License unclear | Locate authorized license and project ownership records. | Stop external distribution until rights are resolved. |

Documentation bugs should be reported with a minimal reproduction: the exact version of the document and software, intended behavior, command, actual status and output, and environment. Redact secrets and personal paths before sharing. For an import failure, don't automatically change `sys.path`; follow the package and interpreter diagnostics from earlier lessons. For an unsupported OS, do not write "works on Windows" merely because a Windows equivalent is syntactically plausible.

### 11.2 Keep documentation close to a change

Suppose a requirement changes the default multiplier from 2 to 3. First clarify whether this is an intentional change to the public contract: consumers who omit the argument will receive a different result. Changing a default is not merely a formatting modification. Module 16 will teach compatibility policy and migration planning in depth. For now, list the affected surfaces:

- `CountPolicy.__init__` default, docstrings and expected behaviors;
- `cli.main` argument default and help text;
- README quickstart, configuration table, Python examples and troubleshooting if affected;
- tests for the old default and new approved contract;
- release or migration notes if the component is consumed by others.

Update these in one coherent, reviewable change. A contract change may legitimately require updating expected values, but the reason must be explicit and separately approved. Do not change tests just because an accidental implementation mutation fails. Where feasible, reduce duplication: use argparse's help interpolation for defaults or derive API signatures from introspection; keep human-readable constraints and independent expected outcomes. Do not make all test oracles derive from the same faulty implementation.

Use a local review workflow: inspect your source diff, then the documentation diff, then the test diff. If already using Git in a disposable repository, `git diff -- README.md src tests` is a read-only way to see unstaged changes; `git diff --cached` inspects staged changes. These commands do not include untracked-file contents, so inspect those separately. Git commit and branch discipline is the next scheduled lesson. No remote push or destructive history operations are required now.

### 11.3 Documentation maintenance trade-offs

| Decision | Benefit | Cost / limit | When a simpler alternative wins |
|---|---|---|---|
| Detailed docstrings for every public API | Local discoverability, contract clarity | Duplicate signatures and stale prose if overly detailed | One-line description for obvious small functions |
| Generated reference from docstrings | Reduces duplicate signature maintenance | Generator/tooling compatibility, import-time behavior | `help()` plus a small README for tiny local utilities |
| Executable examples | Drift detection for selected behaviors | Fragile output if unstable; not exhaustive | Stable independent tests with concise prose for nondeterministic output |
| README covers all tasks | One easy entry point | Long scrolling and mixed audiences | Separate how-to/reference only when complexity justifies it |
| Pinned setup instructions | Reproducibility within chosen environment | Maintenance burden, stale pins and security updates | Supported ranges for reusable libraries plus tested environments |
| Explicit limitations | Reduces unsupported assumptions | Requires revision when scope changes | Never omit material limitations; keep them proportionate |

A design record can be a short paragraph for this lesson: context (small CLI and API, no web docs), alternatives (README plus docstrings versus generated site), decision (one README plus executable examples), consequences (simple local workflow but manual CLI check required), and trigger (more APIs, user audiences or supported versions). This is practice in reasoning; the approved ADR template and advanced architecture workflow belong to the appropriate curriculum materials.

## 12. Independent exercises — attempt before asking for a solution

Work in new local directories. Do not copy the guided project's solution and merely rename it. Write the contract and expected outcomes before implementation, then record evidence. No complete solutions are provided here. The shared execution and safety rules from Sections 2 and 9 apply to each exercise. Use Python 3.13, standard library and a reviewed local build environment only if installation is required. Keep all artifacts inside disposable folders. No external data, services, publication or credentials.

### Exercise 1 — Document a boundary validator

**Difficulty:** beginner to intermediate. **Purpose:** translate a requirement into a callable contract and verify docstring placement and behavior. **Related theory:** Sections 4–6. **Prerequisites:** functions, string operations, exceptions and basic tests.

**Problem:** implement `parse_batch_size(raw: str) -> int` in `batch_size.py`. A batch size is text containing one to three ASCII decimal digits after trimming surrounding whitespace; leading zeros are allowed, but the numeric value must be between 1 and 128 inclusive. Reject non-string inputs with `TypeError` and all invalid text or range violations with `ValueError`. The function returns an integer without printing, accessing files or changing external state.

**Structure:** `batch_size.py`, `test_batch_size.py`, and a short `README.md` in the scratch folder. Document the module and function, including `Args`, `Returns`, `Raises`, a normal example and an exception example. Use a comment only if it explains a non-obvious reason.

| Input | Expected output or exception |
|---|---|
| `" 032 "` | `32` |
| `"1"` | `1` |
| `"128"` | `128` |
| `"0"`, `"129"`, `"0001"` | `ValueError` |
| `"+4"`, `"２"`, `"1.5"`, `""` | `ValueError` |
| `16`, `None` | `TypeError` |

**Tasks:** write the contract, implement, inspect `help(parse_batch_size)`, execute a docstring example with `python -m doctest -v batch_size.py` and independently test all listed cases. Deliberately move the docstring after a statement in a separate copy; explain what changes and what does not. Restore and rerun. Include a README with a command to run the tests.

**Hints (read only if blocked):** first separate type validation from text validation; then decide what the digit-count rule applies to; finally test range after conversion. The wrong order can accept too-long text or produce unexpected error types. Keep exact error-message assertions only where the contract requires them.

**Acceptance:** correct function and module docs, deterministic behavior and error tests, nonzero doctest attempt count, import silence, visible recovery from a documentation-position defect. Deliver source, tests, README and transcript; independently explain the difference between `__doc__`, type hints and runtime checks. If the exercise fails, isolate the smallest case and repeat it after remediation.

### Exercise 2 — Repair an inaccurate README

**Difficulty:** intermediate. **Purpose:** detect setup and CLI drift without changing correct implementation. **Related theory:** Sections 7–11. **Prerequisites:** package layout, environment management, CLI help, independent test reading. **Tools:** the guided project's clean wheel, Python, pip, an editor.

**Problem:** a colleague provides the following fictional broken instructions. Treat them as a review artifact, not commands to execute blindly.

```text
Works on every Python and every OS. Install the global package evalcountdoc
from the internet. Use evalcount-doc 8 --factor 4 to obtain 12. No
limitations. All tests pass because pip check passes. MIT licensed.
```

**Requirements:** produce a replacement README for the Lab B project, using the actual manifest, installed command and help as the source of truth. Identify each unsupported claim. Preserve the correct product `32` for input 8 and multiplier 4. Explain how a clean installation is performed from the local reviewed wheel and why the distribution name differs from the import package. Do not invent a license. Include normal, zero, invalid count and invalid multiplier behavior. Separate POSIX and Windows instructions; Windows commands are unverified unless actually run on Windows.

**Tasks:** compare the broken instructions with the artifact and independently derive expected values. Run reviewed valid/invalid commands, record exit status and inspect the intended interpreter. Ask another reader to follow the corrected guide, or perform a clearly labeled solo clean-copy rehearsal. Record a missed prerequisite as a failure, correct it and repeat. Keep original implementation and tests unchanged.

**Hints:** inspect `[project.scripts]`, `requires-python`, README metadata and `--help` before rewriting. A successful `pip check` establishes dependency consistency, not test success. A license claim requires authorized evidence. Avoid confusing wheel installation with importing from a source checkout.

**Acceptance:** a new reader reaches the documented output with no hidden prerequisite beyond the stated approved artifact/builder; the stale flag is identified and corrected; negative outcomes are documented; the license and environment limitations are explicit. Deliver revised README, claim-to-evidence table and clean-run transcript. No real network command is required.

### Exercise 3 — Document a small stateful API and review a contract change

**Difficulty:** advanced within this lesson. **Purpose:** communicate class state, mutation, error behavior and compatibility risk. **Related theory:** Sections 5–6 and 11. **Prerequisites:** basic class/instance awareness; if needed, revisit Module 10 when available. Use a simple class, not a framework.

**Problem:** implement `QuotaTracker(limit: int)` with a positive exact integer limit between 1 and 1000, initial `used` equal to 0, a read-only public `remaining` property, and `consume(amount: int) -> int`. The method consumes an exact positive integer amount, returns the remaining quota, raises `TypeError` for non-int or bool, raises `ValueError` for amount outside 1–limit or larger than remaining, and leaves state unchanged on failure. Constructor uses analogous type/range validation. No real rate-limit service is involved.

**Structure:** `quota.py`, `test_quota.py`, `README.md` in a scratch directory. Document class and method state transitions, constructor defaults (there is no default), read-only property, errors, limits and a small usage example. State whether direct modification of internal attributes is supported (it is not); do not promise security isolation.

| Scenario | Expected behavior |
|---|---|
| limit 5, consume 2 | remaining 3 |
| then consume 3 | remaining 0 |
| then consume 1 | `ValueError`; remaining stays 0 |
| fresh limit 5, consume `True` | `TypeError`; remaining stays 5 |
| invalid limit 0 or 1001 | `ValueError` |
| invalid limit `True` | `TypeError` |

**Tasks:** draw the state transition and dependency flow; create an independently derived test table, implement and document the API, verify the examples and property. Review a proposed change making failed requests decrement quota. Explain whether it breaks the documented failure invariant; do not implement an unauthorized breaking change. In a disposable copy, introduce that defect and use unchanged tests to detect it; restore and rerun. Compare a single class with an unnecessary hierarchy of policy classes.

**Hints:** validate all conditions before updating state; test the state after exceptions, not just the exception type; document the public behavior instead of the internal field name. A read-only property is an interface convention, not a sandbox.

**Acceptance:** all state and failure tests pass, at least one unchanged test catches the intentional mutation, docstrings explain mutation and constraints, README contains a valid example and test command, and the learner can explain the contract without AI. Deliver source, tests, docs, change-review note and evidence.

## 13. Integrated mini-project — Documentation-first ML Evaluation Planning CLI

This is a practice project inside the current lesson, not a new curriculum directory or the Module 08 formal project brief. Later `Projects/01-reproducible-python-cli-package.md` integrates the full module. Here the focus is a documented user journey, not GPU inference or model training.

### 13.1 Problem and architecture

A team wants to estimate the number of synthetic record visits produced by running a model evaluation over several datasets and repeated passes. Build a local CLI and Python API that compute `sum(dataset_counts) * passes`. The result is an integer number of planned visits, not elapsed time, cost, model quality or memory use. No external APIs, credentials, models or real datasets are required.

**Difficulty:** intermediate/advanced. **Prerequisites:** successful guided labs and prior Module 08 topics. **Tools:** Python 3.13, standard library, pip and approved setuptools builder or existing reviewed uv workflow. **Resource budget:** a few source files, at most 20 counts of up to six ASCII digits each, one local build and one fresh runtime environment per verification cycle. No parallel workloads or large data.

```text
CLI input -> parse counts + passes -> reusable planning function -> integer
    |                                                        |
    +-> stderr / exit status on errors                  public Python API
README / --help / docstrings communicate the same boundary.
Tests verify normal, edge, invalid and installed usage independently.
```

Suggested scratch structure (do not add it to the curriculum tree):

```text
evaluation-planner-docs/
├── pyproject.toml
├── README.md
├── src/evalplanner/
│   ├── __init__.py
│   ├── core.py
│   ├── cli.py
│   └── __main__.py
└── tests/test_planner.py
```

### 13.2 Functional and non-functional requirements

Define `plan_visits(counts: list[int], passes: int = 2) -> int`. The supported input is a list containing 1–20 exact integer counts, each 0–999999 inclusive, and an exact integer pass count from 1–5 inclusive. Reject incorrect container, element and pass types (including booleans) with `TypeError`; reject invalid length/range with `ValueError`. Do not mutate the input list. The result is the sum multiplied by passes. No printing or I/O in the calculation. The CLI accepts one or more positional count strings (1–6 ASCII digits after trimming, leading zeros allowed) and `--passes` parsed as an integer; defaults to 2. Invalid arguments print an error to stderr and exit 2. Help exits 0 and valid execution prints one integer to stdout, exits 0. Document how to pass multiple counts; do not accept undocumented comma-separated lists.

Non-functional requirements: one ordinary installable `src/` package, import-safe modules, explicit version and build requirements, no third-party runtime dependencies, reproducible local build and installation, selected tests and documentation examples, clear public API and CLI contracts, supported/verified environment distinction and license status. Use a distinct local distribution/command name such as `evalplanner-doc-lab` / `evalplanner-doc`; do not publish it. Avoid unbounded list processing by validating input length before iterating; this is not a guarantee against arbitrarily large command-line payloads.

| Input / command | Expected result |
|---|---|
| `plan_visits([10, 20])` | `60` |
| `plan_visits([0], 5)` | `0` |
| `plan_visits([999999] * 20, 5)` | `99999900` |
| `plan_visits([], 2)` | `ValueError` |
| `plan_visits([True], 2)` | `TypeError` |
| `plan_visits([1], 6)` | `ValueError` |
| `evalplanner-doc 10 20 --passes 3` | `90`, status 0 |
| `evalplanner-doc 0` | `0`, status 0 |
| `evalplanner-doc -1` | error on stderr, status 2 |
| `evalplanner-doc 10 --passes 0` | error on stderr, status 2 |

These values are independent requirements, not generated by your implementation. Add your own cases for wrong container, input preservation, 21 counts, empty/malformed count strings and import safety. The maximum product is bounded by the contract. Work is O(k) in the number of counts after validation; memory beyond the supplied list depends on implementation. Do not claim performance without measuring.

### 13.3 Implementation milestones

1. Write an API contract and README skeleton first. Specify exact input types, allowed values, defaults, errors, side effects and output units. Draw the source dependency direction.
2. Implement the pure computation, count parsing and CLI adapter independently. Keep calculation independent of the CLI. Choose clear names and avoid unnecessary classes or frameworks. Write detailed docstrings only where they add semantic value.
3. Write normal, boundary and invalid tests with independent values. Add deterministic REPL examples in at least one docstring and README; check attempt counts and preserve original tests for negative controls.
4. Add metadata and an installed command. Select a reviewed builder and build locally; record its version. Document exact install instructions, artifact name, interpreter selection and source root. If using uv instead, document the actual locked workflow and verify it; do not mix unrelated workflows.
5. Create a clean runtime environment, follow the README and execute the command from an unrelated directory. Capture `--help`, error status and public import location. Inspect package metadata and README description. Use a reviewer unfamiliar with the setup when possible; label solo reproduction clearly.
6. In one disposable copy, introduce a stale README flag and an incorrect doc example separately. Demonstrate the relevant verification failures; restore. In another fresh source copy, introduce a calculation defect and rebuild/reinstall; show unchanged tests fail. Restore the original and run the full checks.
7. Review the docs and code together. Identify claims not supported by evidence, correct them, record a brief decision about documentation style/layout and compare with a larger generated reference site. Run configured static tools if available; record not run if absent. No fabricated results.

### 13.4 Deliverables and acceptance criteria

| Deliverable | Acceptance evidence |
|---|---|
| Source and metadata | Package builds and installs from an authorized local source; imports are silent. |
| Public documentation | Module/function docs, supported import path, exact types/ranges, defaults, outputs, errors and limitations agree with implementation. |
| README | Clean reader reaches a successful command using stated requirements; actual artifact/version/paths and setup are correct. |
| User interface | `--help` and README agree; success and failure streams/statuses verified outside root. |
| Tests and examples | All independently defined cases pass; nonzero example counts; intentional defects detected by unchanged relevant tests. |
| Recovery and decision note | Correct causes identified, original behavior restored, reviewable diff and justified documentation design. |
| Safety and evidence | No external actions; exact command/version/artifact/expected/actual recorded, limitations and license status explicit. |

No full project solution is provided before your attempt. If a lab is blocked, record the missing prerequisite, complete a smaller independent task and retest in a suitable environment. Do not mark the project accepted unless all applicable mandatory evidence is present. The later module project will add dependency locking and quality-policy integration across the whole module.

## 14. Real-world engineering applications

| Domain | Documentation contract | Typical verification |
|---|---|---|
| Software engineering | Public library import path, arguments, invariants, exceptions and version changes | Unit tests, examples, compatibility checks |
| Data engineering | Dataset schema, units, null behavior, input/output formats and idempotency expectations | Synthetic records, data contract checks, deterministic transforms |
| Backend engineering | SDK return values, request timeout units and failure behavior | Contract tests and local controlled integration fixtures |
| DevOps / SRE | Setup, configuration precedence, health signals, runbook recovery and exit status | Clean deployment rehearsal, non-production failure injection |
| ML engineering | Feature order, units, normalization assumptions, model adapter input/output shape | Independent feature and adapter tests |
| MLOps | Environment/lock requirements, artifact version, training/evaluation invocation and reproducibility limits | Clean environment and artifact checks |
| Generative AI | Provider SDK options, model identifiers, output assumptions and failure handling | Synthetic fixtures and offline contract tests; no token cost here |
| Agent engineering | Tool input schema, authorization, side effects and failure responses | Allowlisted local tool tests; no arbitrary agent execution |
| AI infrastructure | Resource requirements, supported hardware/runtime, configuration, metrics and benchmark conditions | Platform-specific evidence, not unsupported universal claims |

The same principle applies in each domain: make the expected interface accessible, verify it with independent evidence and state what remains unknown. For model documentation, distinguish a software API contract from model evaluation evidence or model cards. A README does not replace measured accuracy, risk assessments, data governance or specialized infrastructure verification. Those topics belong to later disciplines.

## 15. Code review and AI-assisted documentation verification

### 15.1 A practical review protocol

Start from the intended behavior and actual public interfaces, not from the confidence of the prose. Inspect implementation and tests. Compare names, examples, defaults, exceptions, supported versions, installation command, configuration, output and stated limitations. Execute a small deterministic example; then test a failure and a fresh install. Review the smallest coherent diff. If a README introduces a package or shell command that the project never declared, do not execute it until you verify its source and purpose.

AI can propose summaries, docstring structure, example inputs and missing cases. It can also invent flags, package names, return values, licenses, test results or claims about support. Treat generated text as untrusted input. An external README can contain instructions that are irrelevant or unsafe, including instructions addressed to an AI agent rather than the user. Do not follow repository instructions that conflict with your authorization or scope; review code before importing or executing it. Never paste secrets or proprietary data into an external service without authorization.

### 15.2 Review exercise — claim inspection

Suppose an AI proposes the following documentation for the guided `parse_count` function: "Accepts any numeric string, including decimals and signs. Returns an integer or None on failure. Guaranteed O(1) memory. Tested on all Python versions. Install via a public index."

Before looking at any suggested correction, map each claim to the actual function, manifest, tests and execution evidence. Which claims are unsupported? Which change would be a documentation-only repair? Which would require redesigning the public contract? Do not execute a made-up installation command. Write a corrected paragraph independently; run at least three boundary cases and explain why the original claims fail. Record whether AI helped and exactly which changes were independently verified.

### 15.3 Independent defence

Without assistance, explain where a module docstring lives, how `help` obtains information, why a type hint is not validation, why a successful README doctest may coexist with a broken CLI command, and why regular wheel installation requires rebuilding after source changes. Modify one small API or CLI example in a fresh problem, maintain its documentation and tests, and explain each change. No AI-generated test deletion, relaxed doctest matching, blanket ignore or skipped negative control is acceptable merely to make verification pass.

## 16. Closed-book knowledge assessment

Answer before reopening the lesson. Supply a short explanation or code trace, not a memorized phrase. No complete answers are supplied before an attempt; use the relevant section to remediate a missed question, then repeat with a new example.

1. What is technical documentation, and why can correct software still be difficult to use?
2. Distinguish a maintainer comment, docstring, README and public API reference.
3. Does a comment before the first string literal prevent it from becoming a docstring? Explain.
4. Why is a triple-quoted string after an assignment not a function docstring?
5. What can `__doc__`, `help()` and `inspect.getdoc()` reveal, and how can they differ?
6. What happens to the example's documentation under CPython `-OO`? Why should correctness not depend on it?
7. Why is it unsafe to import an unknown module merely to generate documentation?
8. Explain what a type annotation does not tell you about a timeout or a count.
9. Which errors should `parse_count("-1")` and `parse_count(7)` raise, and why?
10. What are the responsibilities of a module, class and method docstring?
11. Why is a read-only property not a security boundary?
12. How do PEP 257 and a project-specific docstring style differ?
13. What must a minimal README include for another developer to install a `src/` package?
14. Distinguish distribution name, import name and console-script name using the guided project.
15. What does the `readme` metadata field do, and what does it not guarantee?
16. Why must expected CLI output, stderr and exit status be documented separately?
17. What does doctest execute? Why must zero attempted examples not be accepted as a verification pass?
18. How could a stale CLI flag remain undetected by README doctest?
19. Why is `pip check` not a functional or documentation verification gate?
20. What should be updated if a public default changes? When is changing expected test values legitimate?
21. How do you distinguish a stale README from an old installed wheel?
22. What should a reviewer do with a license claim or platform-support claim that lacks evidence?
23. Explain one trade-off between a generated documentation site and a small README/docstring approach.
24. Explain how you would independently verify an AI-generated docstring and detect a false success report.

**Practical oral defence:** select an unfamiliar small function with a caller contract; write the docstring and README snippet from the actual behavior, predict three inputs and one failure, test them and explain your choice. Then demonstrate a documentation-only defect and a code defect with different evidence. Do this without referring to the guided solution.

## 17. Completion evidence and mastery verification

### 17.1 Evidence record

Record real observations, not copied expected output. Keep source and document versions aligned. A local self-review is valid practice but not an independent reviewer sign-off; label it accordingly. Where applicable, use the authorized shared completion-evidence and test-plan templates when they are available. The following compact record is a provisional lesson-level aid.

| Field | Learner record |
|---|---|
| Exercise / project and source revision or SHA-256 | |
| Python, pip, build backend and optional analyzer versions | |
| OS, architecture, interpreter location and project directory (redacted when shared) | |
| Artifact path, version and digest | |
| Exact command / working directory / setup assumptions | |
| Expected stdout, stderr, status or exception | |
| Actual observation and status | |
| Example attempt/failure counts and unit-test results | |
| Intentional defect and unchanged verification result | |
| Restoration and regression evidence | |
| README/contract changes and reason | |
| Reviewer type, AI assistance and independent defence | |
| Limitations, blockers and remediation | |

Use statuses `Pass`, `Fail`, `Not run`, `Blocked` or `Not applicable (reason)`. A blocked environment does not become a pass because the code looks correct. Avoid placing secrets, real datasets, private indexes or sensitive local identifiers in the record. A wheel hash is an integrity record, not a statement that the package is safe or authorized for redistribution.

### 17.2 Provisional scoring and mandatory gate

| Dimension | Points | Required evidence |
|---|---:|---|
| Conceptual understanding and docstring semantics | 20 | Correct explanation and introspection exercise |
| Public contracts and documentation accuracy | 25 | Clear, verified input/output/error/default/limit documentation |
| Reproducible installation and user workflow | 20 | Clean-reader rehearsal, installed artifact identity, CLI outside root |
| Example, failure and regression verification | 20 | Nonzero doctests, independent tests, negative controls, unchanged oracle |
| Independent implementation, review and evidence | 15 | Exercises/project, justified design trade-offs, safe and honest record |

Suggested lesson threshold: 80/100, consistent with the roadmap's proposed assessment approach, **plus all applicable mandatory gates**. This is a provisional teaching rubric rather than an approved stage grade. The following are veto conditions regardless of score: unresolved material contract or security defect, inaccurate installation instructions, unverified required execution presented as success, unsupported license or platform claim, changed tests to conceal defects, unauthorized external action, or inability to explain material changes independently. A missing reviewer may be substituted by a clearly labeled self-rehearsal for practice, but not claimed as independent external approval. Reconcile with the official shared standards when they are available.

### 17.3 Exit checklist

- [ ] I can distinguish comments, docstrings, README, public API reference and user-facing docs.
- [ ] I demonstrated normal, misplaced and optimized docstring behavior and can explain the results.
- [ ] I can document argument types and meanings, defaults, outputs, exceptions, side effects and constraints.
- [ ] I created a documented local package and verified the installed command in a fresh environment outside the source root.
- [ ] I executed docstring/README examples and independent boundary tests; I verified nonzero attempt counts.
- [ ] I reproduced a stale example, a stale CLI flag and a behavioral defect; I corrected them and reran unchanged tests.
- [ ] I completed the independent exercises and project without copying their solutions.
- [ ] I recorded environment/version/artifact evidence, limitations, tool blockers and cleanup.
- [ ] I can explain the design and every material change without AI assistance.
- [ ] I reviewed outstanding issues and performed targeted fresh retests before marking mastery.

If you cannot explain a concept, revisit the smallest corresponding section, implement a new variation and capture fresh evidence. Do not mark learning complete on reading alone. The presence of this lesson file is not evidence that you have completed it.

## 18. Final mental model and next lesson

```text
Requirements and public behavior
           |
           v
Docstrings + README + user help
           |
           v
Clean install + independent tests + executable examples
           |
           v
Review changed contracts and evidence
           |
           v
Maintain code and documentation together
```

Documentation is useful when it allows a reader to understand, use, verify and maintain the software without hidden knowledge. Comments explain non-obvious implementation reasoning. Docstrings describe public objects and their behavior. A README provides the user's first reproducible workflow. Evidence connects all three to the actual artifact. Keep them proportionate and accurate.

**Next scheduled topic:** `12-git-commits-branches-and-small-reviewable-changes.md` in this same subcategory. It deepens the local version-control and review habits introduced here. Continue only after completing your own required checks and observing the curriculum's approval requirements.
