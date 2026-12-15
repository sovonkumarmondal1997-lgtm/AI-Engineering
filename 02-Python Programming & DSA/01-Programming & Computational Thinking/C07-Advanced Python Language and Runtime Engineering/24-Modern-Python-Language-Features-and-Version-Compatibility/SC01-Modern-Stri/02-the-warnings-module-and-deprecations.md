# 02 — The Warnings Module and Deprecations

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC01-Modern-String-Features-and-Deprecation-Awareness  
**Lesson:** 24.02 | Core

## 1. Purpose and learning contract

Imagine that an ML preprocessing package exposes `load_records(..., limit=100)`. Its maintainers want to rename `limit` to `max_records`. Immediately removing the old argument could break every pipeline that calls the existing interface. Keeping it indefinitely creates maintenance costs and confusion. A controlled deprecation makes the change discoverable, preserves the old contract during a migration interval, and gives consumers a supported replacement.

This lesson teaches how Python reports nonfatal conditions, how warning visibility is controlled, how to test warnings without hiding unrelated failures, and how to design a backward-compatible API transition. It builds on the formatted diagnostic messages from Lesson 24.01, rather than repeating string formatting. It prepares the release and compatibility decisions in 24.03–24.05 and the full migration procedure in 24.06.

After completing the lesson you should be able to:

- Distinguish a warning, exception, log record, deprecation and removal.
- Choose a warning category based on the condition and intended audience.
- Predict filter matching, precedence, repeat suppression, and the effect of `stacklevel`.
- Configure warnings in a process, shell and test runner; capture and inspect warnings independently.
- Explain version-specific behavior, including PEP 702 and Python 3.14 warning contexts.
- Introduce a deprecation without breaking valid legacy calls, then test normal, legacy, conflicting and invalid inputs.
- Investigate dependency warnings and design a narrow, expiring exception to a strict test policy only when justified.
- Produce evidence of a safe migration rather than simply making warning output disappear.

### 1.1 Prerequisites and remediation

| Curriculum owner | Required knowledge | Entry check (without AI) |
|---|---|---|
| Module 06 — exceptions, validation and resource management | Exception hierarchy, `raise`, `try/finally`, `with` | Explain why a `with` block still performs cleanup when an exception occurs. |
| Module 09 — testing and systematic debugging | pytest, failure diagnosis, negative tests | Write a test that fails if a function stops raising `ValueError` for invalid input. |
| Module 16 — public API design | Public contract, backward compatibility, deprecation policy | Name three ways changing a function can break a caller without changing its name. |
| Modules 04, 07, 12 — functions, logging, decorators and context managers | Callers, keyword arguments, diagnostic streams and wrappers | Draw a caller → wrapper → function chain and identify where an error should point. |
| Modules 08, 20, 22 — environments, CI and packaging | Interpreter selection, dependency versions, test configuration | Find the Python and pytest versions used by your terminal. |
| Lesson 24.01 — modern strings | Safe and readable diagnostic text | Explain why an f-string containing a credential is unsafe to log. |

If an entry check fails, revisit its owning lesson, implement a small example, and repeat the check. Do not infer competency from having read a prerequisite file.

### 1.2 Environment and method

Use a disposable local working directory, conventional CPython 3.13 as the baseline, and an approved current patch release for your learning installation. The main standard-library exercises do not require network access, credentials, a GPU, a database or paid services. Use a separately provisioned Python 3.14+ environment for the optional comparison of context-aware warnings. The guided pytest lab uses pytest 9.0.2 as a reproducible teaching reference; other versions require checking their own documented behavior. Install only from an approved package source in an isolated environment, following Module 08. If pytest is unavailable, do the standard-library experiments and mark pytest activities blocked, not passed.

Record the actual environment:

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine()); print('free-threaded build:', sysconfig.get_config_var('Py_GIL_DISABLED'))"
python -m pytest --version
```

Run each standalone Python block in a fresh file/process unless named files are explicitly grouped. Do not use `-O` for assertion-based exercises. Do not name your file `warnings.py`, `logging.py`, or `pytest.py`, which may shadow dependencies. Commands beginning `python` refer to the selected environment interpreter, not necessarily the OS default. When diagnosing built-in defaults, `python -I -S` isolates environment settings and skips site startup; this is a diagnostic mode, not the way to run an installed pytest suite. On Windows use an explicitly selected interpreter (for example `py -3.13` if available).

Progress through theory → predicted output → execution → controlled modification → guided lab → independent exercises → mastery review. All stated outputs are expected learning targets; record your own observations rather than treating them as test evidence.

## 2. Warning, exception and logging: the fundamental distinction

| Concept | Meaning | Example |
|---|---|---|
| Warning | A diagnostic whose disposition depends on warning policy | Old API still usable, but users should migrate |
| Exception | A raised object that interrupts the current normal control flow until handled | Invalid record limit |
| Log record | Application event sent through a logging configuration | A batch completed in 30 ms |
| Deprecation | A published transition away from an API or behavior that is still available | Legacy argument will be removed in a later release |
| Removal | The old API or behavior no longer exists or is no longer accepted | Old keyword now causes `TypeError` |
| Filter | A rule deciding what happens to a matching warning | Treat a deprecation as an exception in CI |
| Call site | Location at which code invokes an operation | User's line calling the obsolete function |

Warnings are useful when normal execution is still possible but there is a condition that deserves attention. A filter can escalate them. Warnings are not guaranteed to be nonfatal; warnings-as-errors deliberately changes control flow. A warning is not a substitute for rejecting invalid or unauthorized input. A warning promoted to an exception is still a `Warning` subclass, so a handler catching `Exception` may accidentally swallow it.

**Example E01 — warning versus exception.**

```python
import warnings


def choose_batch_size(size: int) -> int:
    if type(size) is not int or not 1 <= size <= 128:
        raise ValueError("batch size must be an integer in 1..128")
    if size > 64:
        warnings.warn("large batch may increase memory usage", UserWarning, stacklevel=2)
    return size


with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always")
    assert choose_batch_size(96) == 96
    assert len(seen) == 1
    assert seen[0].category is UserWarning
    try:
        choose_batch_size(0)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid input accepted")
    assert len(seen) == 1
print("valid but unusual input warned; invalid input rejected")
```

Trace: validation runs first; `96` satisfies the contract, so a warning is issued and the result is returned under the recording policy. Zero fails validation before the warning path. If the user chooses `error::UserWarning`, the valid-but-unusual call may now raise instead of returning. This is why warning issuance should occur before irreversible side effects when possible.

Do not write `raise DeprecationWarning(...)` for a normal deprecation notice. Although warning categories inherit from `Exception`, raising the class directly bypasses the policy decision. Use `warnings.warn()` for policy-controlled diagnostics.

### 2.1 Warning category hierarchy

The built-in category types are available without importing individual classes from `warnings`.

```text
BaseException
  Exception
    Warning
      UserWarning
      DeprecationWarning
      PendingDeprecationWarning
      FutureWarning
      RuntimeWarning
      SyntaxWarning
      ImportWarning
      UnicodeWarning
      EncodingWarning
      BytesWarning
      ResourceWarning
      ... your own Warning subclasses
```

| Category | Intended use | Normal release-build visibility (subject to configuration) |
|---|---|---|
| `UserWarning` | Ordinary application/library diagnostic; default of `warn()` | Usually visible |
| `DeprecationWarning` | Python developers migrating a code interface | Normally hidden outside `__main__` |
| `PendingDeprecationWarning` | Early notice of a planned deprecation | Normally hidden |
| `FutureWarning` | Deprecation or change aimed at application end users | Usually visible |
| `RuntimeWarning` | Suspicious behavior occurring during execution | Usually visible |
| `SyntaxWarning` | Suspicious source syntax; can occur during compilation | Usually visible; runtime filters may be too late |
| `ImportWarning` | Import-related diagnostic | Normally hidden |
| `UnicodeWarning` | Unicode-related suspicious behavior | Usually visible |
| `EncodingWarning` | Implicit/default encoding concerns in opt-in checks | Emission depends on encoding-warning configuration |
| `BytesWarning` | Potential bytes/text confusion | Relevant interpreter options such as `-b`/`-bb` enable specific checks |
| `ResourceWarning` | Resource lifecycle problem, such as an unclosed file | Normally hidden |

The three deprecation categories are distinct subclasses, not a progression of inheritance. A `DeprecationWarning` filter does not automatically match `PendingDeprecationWarning` or `FutureWarning`. Choose category by audience and contract, not just whether removal versus a behavioral change is planned. Since Python 3.7, audience is the key distinction between `DeprecationWarning` and `FutureWarning`.

**Example E02 — a custom category.**

```python
import warnings


class PipelineDeprecationWarning(DeprecationWarning):
    """Deprecated public API in this learning pipeline."""


with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always", DeprecationWarning)
    warnings.warn("use load_v2", PipelineDeprecationWarning)
    assert issubclass(seen[0].category, DeprecationWarning)
    assert seen[0].category is PipelineDeprecationWarning
    assert not issubclass(FutureWarning, DeprecationWarning)
    assert not issubclass(PendingDeprecationWarning, DeprecationWarning)
```

A custom subclass helps consumers target your package without suppressing all deprecations. Do not manufacture a new class for every message; categories should correspond to meaningful policy boundaries.

## 3. The `warnings` module and its execution model

Python's standard-library `warnings` module provides emission, filtering, display and capture. Think of it as a diagnostic routing mechanism, not a version manager.

### 3.1 `warnings.warn()`

The Python 3.13 interface is:

```text
warn(message, category=None, stacklevel=1, source=None, *, skip_file_prefixes=())
```

| Parameter | Contract and typical use |
|---|---|
| `message` | Text explaining the problem and action, or an instance of a `Warning` subclass |
| `category` | A subclass of `Warning`; defaults to `UserWarning` for a text message; ignored when `message` is already a warning instance |
| `stacklevel` | Selects the attribution frame; 1 is ordinarily the emitting frame, 2 its caller |
| `source` | Optional original destroyed resource associated with `ResourceWarning`; not a source-code string |
| `skip_file_prefixes` | Tuple of filename prefixes to skip when selecting the attributed frame (3.12+) |

Under a normal non-error disposition the call returns `None`. Under a matching `error` rule it raises the warning instance as an exception. Incorrect API arguments can also raise errors. Use a category class, not its name as a string.

A useful deprecation message identifies the obsolete surface, the replacement, and the planned timing or how to find it. Avoid real secrets, full user records, unbounded input, or dynamically generated message text that would make repeat suppression ineffective. State a removal target only when a policy actually authorizes it.

**Example E03 — warning objects and return behavior.**

```python
import warnings

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always")
    result = warnings.warn("fallback mode")
    warnings.warn(FutureWarning("default mode will change"), category=UserWarning)
    assert result is None
    assert [item.category for item in seen] == [UserWarning, FutureWarning]
    assert str(seen[1].message) == "default mode will change"
```

### 3.2 How emission works internally

```text
Python code calls warn(message, category, ...)
                |
                v
      resolve category and attributed location
                |
                v
      warning policy / first matching filter
          /          |              \
      ignore       error        display-capable action
       |             |              |
       v             v              v
     return     raise warning    check repeat history as applicable
                                     |
                                 if selected
                                     |
                          display/capture routing
                              /             \
                        formatted stderr    recorded warning object
```

This is a conceptual explanation, not an exact implementation trace. The mechanism considers the attributed module and line, not simply the module where `warn` appears. A rule can match a base class of the actual warning category. The default display uses `sys.stderr`, independent of ordinary `print()` on `stdout`. Different buffering policies mean the combined visual ordering of output streams is not a reliable execution trace.

CPython 3.13 normally exposes `warn` through its `_warnings` C accelerator; Python-level utilities in `warnings.py` manage filters, display and context managers. It uses warning registries to avoid selected repetitions. Private registry structures, filter caches and native implementation details are not portable application contracts. Do not mutate them to achieve clean tests. A fresh process provides a stronger experimental boundary than repeatedly manipulating private state in a notebook.

Module 27 will investigate frames and interpreter internals in greater depth. Here, rely on documented filter semantics and observable output.

## 4. Warning filters: matching and precedence

A filter is an ordered rule with five fields:

```text
(action, message, category, module, lineno)
```

When a warning is considered, the earliest applicable rule determines its disposition. If none applies, the default action is normally used.

| Field | In programmatic `filterwarnings()` |
|---|---|
| `action` | One of the six actions below |
| `message` | Regular expression matched at the start of message text, case-insensitive; empty matches all |
| `category` | Actual category must be the class or a subclass; default `Warning` matches all |
| `module` | Case-sensitive regex matched from the start of the attributed module name; empty matches all |
| `lineno` | Exact attributed line number, or 0 for any line |

### 4.1 Actions and repeated warnings

| Action | Observable policy | Repeat identity (conceptual) |
|---|---|---|
| `default` | Report the first occurrence at each location | Message, category, module, line |
| `always` | Report every occurrence | None |
| `module` | Report the first occurrence within a module | Message, category, module |
| `once` | Report first occurrence regardless of location | Message, category |
| `ignore` | Do not report or raise the matching warning | Not applicable |
| `error` | Raise the matching warning as an exception | Not applicable |

The table describes ordinary emission through the documented interface; low-level explicit warnings without a registry and implementation-specific registry behavior can differ. In particular, do not use `once` as a distributed deduplication service. Processes have separate state, and version-specific behavior can matter. Filters and registries are not a reliable count of underlying business events.

**Example E04 — repeat policy in a controlled module.**

```python
import warnings


def emit_twice():
    for _ in range(3):
        warnings.warn("old option", DeprecationWarning)  # same source location
    warnings.warn("old option", DeprecationWarning)      # different location


for action, expected in [("default", 2), ("always", 4), ("module", 1),
                         ("once", 1), ("ignore", 0)]:
    with warnings.catch_warnings(record=True) as seen:
        warnings.simplefilter(action, DeprecationWarning)
        emit_twice()
        assert len(seen) == expected, (action, len(seen))
        print(action, len(seen))
```

Expected counts in this single-module CPython baseline experiment are 2, 4, 1, 1, 0. The two lines in `emit_twice()` explain the `default` count. This does not prove behavior across all modules or interpreters. The loop changes policy between trials; for production compatibility evidence, run each target in a clean process as well.

### 4.2 Setting filters in code

- `warnings.simplefilter(action, category=Warning, lineno=0, append=False)` is appropriate when you do not need a message or module regex.
- `warnings.filterwarnings(action, message='', category=Warning, module='', lineno=0, append=False)` allows a narrower policy.
- Both insert at the front by default; `append=True` puts a rule after existing entries, where an earlier match can shadow it.
- `warnings.resetwarnings()` clears configured filters, including interpreter-supplied filters; it does **not** reconstruct the original startup configuration. Use a scoped context or a fresh process instead of resetting an application's policy.

**Example E05 — rule order and narrow targeting.**

```python
import warnings

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("error", DeprecationWarning)
    warnings.filterwarnings("always", message=r"^old loader$", category=DeprecationWarning)
    warnings.warn("old loader", DeprecationWarning)
    assert len(seen) == 1
    try:
        warnings.warn("old optimizer", DeprecationWarning)
    except DeprecationWarning:
        pass
    else:
        raise AssertionError("unexpected deprecation was not escalated")

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("error", DeprecationWarning)
    warnings.filterwarnings("always", message=r"^old loader$",
                            category=DeprecationWarning, append=True)
    try:
        warnings.warn("old loader", DeprecationWarning)
    except DeprecationWarning:
        pass
    else:
        raise AssertionError("earlier rule should win")
    assert len(seen) == 0
```

The first context adds an exception to a strict policy. The second appends the exception after a matching strict policy, making it ineffective. A leading `^` makes intent obvious; `$` helps bound a fixed message (for an exact full-string match including final-newline cases, consider `\Z` and a trusted escaped literal). Do not construct arbitrary regexes from untrusted user input.

**Example E06 — matching attributed module and line explicitly.** This is a controlled demonstration of the low-level API, not a recommended way to fabricate call sites.

```python
import warnings

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always", UserWarning)
    warnings.filterwarnings("ignore", message=r"^known demo$", category=UserWarning,
                            module=r"^example_vendor\.loader$", lineno=10)
    for module, line in [("example_vendor.loader", 10), ("example_vendor.loader", 11),
                         ("example_vendor.other", 10)]:
        warnings.warn_explicit("known demo", UserWarning, "synthetic_demo.py",
                               line, module=module, registry={})
    assert len(seen) == 2
    assert [w.lineno for w in seen] == [11, 10]
```

`warn_explicit()` accepts a filename, line and optional module and registry. With no registry supplied, repeated calls can be treated as new occurrences. Ordinary libraries should use `warn()` and correct attribution instead.

## 5. Defaults, startup flags and environment variables

### 5.1 Why a deprecated dependency may be silent

On a normal CPython release build without user or site configuration, Python gives special visibility to `DeprecationWarning` attributed to `__main__`; then hides other deprecations, pending deprecations, import warnings and resource warnings. Other categories generally fall through to the default disposition. A debug build has a different initial filter list (empty in the documented baseline). Interactive shells, test runners, site startup hooks and packages can add policies.

The important engineering conclusion is that a successful ordinary run without a printed warning is not evidence that the code uses no deprecated API.

**Example E07 — inspect baseline policy.**

```python
import sys
import warnings

print("startup options:", sys.warnoptions)
for action, message, category, module, lineno in warnings.filters:
    print(action, category.__name__, module, lineno)
```

This reads diagnostic state; avoid mutating the list directly. For a clean CPython standard-library observation save it as `inspect_policy.py` and run `python -I -S inspect_policy.py`. Your regular process may legitimately include other entries.

### 5.2 Run-time flags and command-line filters

The shell syntax for interpreter controls is `python -W FILTER script.py`. Put interpreter options before the script or `-m` argument.

```text
action:message:category:module:lineno
```

Blank fields are wildcards; unused trailing fields may be omitted. Use a built-in category name for portable examples. Later matching startup options take priority. Unlike the programmatic API, ordinary CPython 3.13 CLI message/module filters are literal rather than arbitrary regex; message matching is case-insensitive from the start and module names are matched exactly (test your actual version). Prefer an exact category and complete known message instead of depending on edge cases of prefix matching. In pytest configuration the message/module regex rules differ from Python interpreter `-W`; do not blindly copy filters between them.

Create the following two files in one scratch directory.

**File `legacy_warning_demo.py` (group CLI).**

```python
import warnings


def old_value():
    warnings.warn("old_value: use new_value", DeprecationWarning, stacklevel=1)
    return 7
```

**File `run_warning_demo.py` (group CLI).**

```python
from legacy_warning_demo import old_value

print(old_value())
```

Run each command in a clean shell with no externally supplied warning policy:

```bash
python -B -E -S run_warning_demo.py
python -B -E -S -W default run_warning_demo.py
python -B -E -S -W error::DeprecationWarning run_warning_demo.py
python -B -E -S -W error -W always::DeprecationWarning run_warning_demo.py
```

| Command | Expected stdout | Expected stderr / exit |
|---|---|---|
| First | `7` | No deprecation; 0 |
| Second | `7` | A deprecation; 0 |
| Third | Empty | Traceback ending in `DeprecationWarning`; nonzero |
| Fourth | `7` | A deprecation; 0, because the later category rule wins |

`-B` prevents writing new bytecode cache files; start in a fresh directory without existing caches so a rapid same-size edit cannot reuse stale bytecode. `-E` ignores Python environment variables and `-S` skips site startup; the current script directory remains importable. Do not replace these commands with `-I` for this two-file example, because isolated mode also removes the local import path. After the four trials, edit the legacy function to use `stacklevel=2` and rerun the first command. The warning should now point to the caller in `__main__` and be visible with the normal default policy. Restore the file before the next experiment.

### 5.3 `PYTHONWARNINGS`

A launcher can configure warning behavior for a Python process and ordinarily its child processes using environment variables. The following examples temporarily enable deprecations for the CLI fixture. Omit `-E` and `-I` because those ignore this environment variable.

Linux/macOS (POSIX shell):

```bash
PYTHONWARNINGS=default::DeprecationWarning python -B -S run_warning_demo.py
PYTHONWARNINGS=error::DeprecationWarning python -B -S run_warning_demo.py
```

PowerShell (preserve previous value in the current shell):

```powershell
$previous = $env:PYTHONWARNINGS
try {
    $env:PYTHONWARNINGS = 'default::DeprecationWarning'
    python -B -S run_warning_demo.py
    $env:PYTHONWARNINGS = 'error::DeprecationWarning'
    python -B -S run_warning_demo.py
} finally {
    if ($null -eq $previous) { Remove-Item Env:PYTHONWARNINGS -ErrorAction SilentlyContinue }
    else { $env:PYTHONWARNINGS = $previous }
}
```

Multiple environment filters are comma-separated. Later entries override earlier matching ones. For example, `default,error::DeprecationWarning` makes ordinary warnings visible and escalates deprecations. Explicit `-W` options take priority over earlier environment filters under ordinary CPython startup. `sys.warnoptions` exposes initial options, not a complete live policy; later calls can change active filtering. Changing the environment inside an already running interpreter is not equivalent to reinitializing that interpreter's warning filters. Configure a new process when testing startup behavior.

Related CPython tools: `-X dev` enables additional development diagnostics; `-b` requests bytes warnings and `-bb` escalates relevant bytes checks; `-X warn_default_encoding` (3.10+) requests implicit encoding warnings. Use them intentionally; do not treat them as automatic application correctness checks.

## 6. Caller attribution with `stacklevel`

A good warning points users toward code they can change. Consider a legacy wrapper that emits a warning:

```text
consumer.py: caller()       <-- stacklevel=2 points here
    legacy_api()
        warnings.warn(...)  <-- stacklevel=1 points here
```

**Example E08 — compare caller locations.**

```python
import inspect
import warnings


def old_api(level):
    warnings.warn("old_api is deprecated", DeprecationWarning, stacklevel=level)


with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always")
    old_api(1)
    caller_line = inspect.currentframe().f_lineno + 1
    old_api(2)
    assert seen[0].lineno == old_api.__code__.co_firstlineno + 1
    assert seen[1].lineno == caller_line
    assert seen[0].filename == seen[1].filename
    print("emitter line:", seen[0].lineno, "caller line:", seen[1].lineno)
```

This diagnostic uses a frame on CPython and immediately discards the reference. The exact line numbers depend on your source layout. The assertion identifies the intended relative location, not a universal filesystem path. Do not retain frames or dump their locals, which could expose data and keep objects alive.

One wrapper layer is not always the entire stack. A call chain `client → public_api → internal_helper → warn` may require `stacklevel=3` instead of 2. When wrapper depth changes, a fixed count can point to an unintended module, changing both usability and filter matching. Test actual public call paths.

### 6.1 Skipping internal package frames (Python 3.12+)

For a trusted package whose wrappers have varying depths, `skip_file_prefixes=(package_directory_prefix,)` lets `warn()` skip matching internal filenames when selecting the attribution. A nonempty tuple implies a minimum effective stack level of 2. It is a prefix match, not a filesystem authorization check; include a directory separator to avoid unintentionally matching a similarly named neighboring directory. Use actual installed source layout and test it. On earlier versions use a known stack level or a compatible adapter.

**Group ATTR — create `demo_warnpkg/__init__.py`:**

```python
from pathlib import Path
import os
import warnings

_SKIP = (str(Path(__file__).resolve().parent) + os.sep,)


def _emit():
    warnings.warn("old package API", DeprecationWarning, skip_file_prefixes=_SKIP)


def old_package_api():
    _emit()
    return 9
```

**Group ATTR — create `check_attribution.py` beside the package:**

```python
from pathlib import Path
import warnings
from demo_warnpkg import old_package_api

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always")
    assert old_package_api() == 9
    assert len(seen) == 1
    assert Path(seen[0].filename).resolve() == Path(__file__).resolve()
print("package warning points outside the package")
```

Run `python check_attribution.py` on 3.12 or later. This demonstrates the common source-file layout, not all zip-import, symlink or frozen-application layouts. The API is not available before 3.12.

## 7. Capturing warnings and converting them to errors

### 7.1 `warnings.catch_warnings()`

A context manager temporarily changes how warnings are handled and restores its managed configuration when the block exits, including when an exception escapes the block. With `record=True`, emitted warnings selected for reporting are collected instead of using ordinary display. Warnings filtered as `ignore` are not recorded; warnings escalated to exceptions do not become recorded display entries.

```text
catch_warnings(*, record=False, module=None, action=None,
               category=Warning, lineno=0, append=False)
```

`action`, `category`, `lineno` and `append` were added in 3.11. They allow an initial `simplefilter` on entry when an action is supplied. The `module` override is primarily useful to test the warnings module itself; leave it alone in application code. With `record=False`, entry returns `None`. With `record=True`, entry returns a list of records. Use a new context instance for each block.

| Record attribute | Meaning |
|---|---|
| `message` | Warning object; `str(record.message)` is the text |
| `category` | Category class |
| `filename`, `lineno` | Attributed source location |
| `line` | Source line if available; may be absent (`None`) |
| `file` | Output file object if supplied; otherwise commonly `None` |
| `source` | Original associated object if available |

Treat the attributes as the API; do not rely on private recorder internals. Capture only a bounded amount of data and discard records when finished.

**Example E09 — verify count, category, message and restoration.**

```python
import warnings

before = list(warnings.filters)
try:
    with warnings.catch_warnings(record=True, action="always") as captured:
        warnings.warn("old normalizer: use normalize_v2", DeprecationWarning)
        warnings.warn("old normalizer: use normalize_v2", DeprecationWarning)
        assert len(captured) == 2
        for item in captured:
            assert item.category is DeprecationWarning
            assert "normalize_v2" in str(item.message)
            assert item.filename and item.lineno > 0
        raise ValueError("simulated failure after recording")
except ValueError as exc:
    assert str(exc) == "simulated failure after recording"
assert warnings.filters == before
print("recorded two warnings and restored the filter configuration")
```

The assertion concerns managed filter state, not every private registry or external side effect. Repeat-suppression history can matter when repeatedly calling under `default`/`once`; explicitly choose `always` in recording tests and use fresh processes for startup comparisons. Do not delete registries as a routine testing shortcut.

**Example E10 — strict policy changes execution.**

```python
import warnings

operations = []


def old_operation():
    warnings.warn("replace old_operation", DeprecationWarning, stacklevel=2)
    operations.append("completed")
    return True


with warnings.catch_warnings():
    warnings.simplefilter("error", DeprecationWarning)
    try:
        old_operation()
    except DeprecationWarning as exc:
        assert "replace" in str(exc)
    else:
        raise AssertionError("deprecation was not escalated")
assert operations == []
```

Because the warning happens before the mutation, the operation has no side effects under a strict policy. If an API warns after writing data, warnings-as-errors may report failure after the write. Design order deliberately; do not retry blindly.

### 7.2 Concurrency and version differences

| Runtime | Scoped filter behavior |
|---|---|
| CPython 3.13 and earlier | Context managers change shared warning configuration; overlapping contexts in threads or asynchronous tasks can interfere. |
| CPython 3.14+ with `sys.flags.context_aware_warnings` false | Similar shared-state limitation. |
| CPython 3.14+ with that flag true | Warning context state uses a context variable; documented concurrent-safe `catch_warnings` behavior for threads/tasks. |

On 3.14, the context-aware flag defaults to true for free-threaded builds and false for ordinary GIL-enabled builds. The `-X context_aware_warnings` option or `PYTHON_CONTEXT_AWARE_WARNINGS` can select it. With context-aware behavior and `record=True`, the module's display hook does not need to be replaced in the same manner as the older implementation. Thread context propagation is a separate configuration (`thread_inherit_context`); new threads do not necessarily inherit a parent's active warning context. A context-aware warning filter does not make arbitrary user code, shared sinks, logging handlers or application state thread-safe.

**Example E11 — portable capability inspection.**

```python
import sys

print("context-aware warnings:", getattr(sys.flags, "context_aware_warnings", "unavailable"))
print("thread context inheritance:", getattr(sys.flags, "thread_inherit_context", "unavailable"))
```

On 3.13 both flags are absent. On an actual 3.14 interpreter compare a normal invocation with `python -X context_aware_warnings=1 context_probe.py` (save E11 as that file). Record flag values and test with the real interpreter. This optional extension is capability observation, not proof of concurrency correctness. For this lesson all recording exercises are sequential. Do not run a deliberately racy warning-filter experiment against shared services. Module 19 owns concurrency design; Module 27 owns advanced runtime instrumentation.

## 8. Display hooks, logging and engineering costs

The standard warning display uses a text formatter (`warnings.formatwarning`) and a display hook (`warnings.showwarning`). A program can route warnings into logging with `logging.captureWarnings(True)`; the normal target is the `py.warnings` logger at WARNING level. This changes routing of warnings selected for display, not their category or filter policy. A warning converted into an exception is still an exception. A normal `logging.warning` call is not automatically a Python warning.

**Example E12 — route a warning into a private synthetic log sink.** Run in a dedicated process; this example controls the global capture switch.

```python
import io
import logging
import warnings

stream = io.StringIO()
logger = logging.getLogger("py.warnings")
handler = logging.StreamHandler(stream)
logger.addHandler(handler)
old_level, old_propagate = logger.level, logger.propagate
logger.setLevel(logging.WARNING)
logger.propagate = False
try:
    logging.captureWarnings(True)
    with warnings.catch_warnings():
        warnings.simplefilter("always", UserWarning)
        warnings.warn("synthetic diagnostic", UserWarning)
    assert "synthetic diagnostic" in stream.getvalue()
    assert "UserWarning" in stream.getvalue()
finally:
    logging.captureWarnings(False)
    logger.removeHandler(handler)
    logger.setLevel(old_level)
    logger.propagate = old_propagate
    handler.close()
    stream.close()
```

Do not enable/disable process-global warning routing in library functions or individual concurrent requests. Configure application sinks once at the composition root, account for duplication and privacy, and test routing in a disposable process. Default formatted messages may include source text and paths, so warning output needs the same handling as logs. A warning displayed once cannot serve as a complete rate metric for an ML pipeline; use explicit counters and structured telemetry for that.

### 8.1 Cost model and limits

A useful high-level cost model is: form a message → attribute a source location → search applicable rules → possibly look up repeat state → possibly format and deliver a record. If there are F rules, a straightforward scan has up to F candidate checks; regex work and implementation optimizations affect actual cost. Stack attribution depends on call depth and chosen skipping behavior. Repeat registries and capture lists can retain state. Capturing N emitted records requires at least O(N) list slots plus referenced objects. Formatting messages eagerly can cost work even if a filter ignores them. Neither the public API nor this model guarantees a fixed time or allocation count.

**Example E13 — bounded measurement (not a benchmark claim).**

```python
import timeit
import warnings

N = 2_000


def trial(action):
    with warnings.catch_warnings(record=True) as seen:
        warnings.simplefilter(action, UserWarning)
        times = timeit.repeat(lambda: warnings.warn("bounded sample", UserWarning),
                              number=N, repeat=3)
        count = len(seen)
    return min(times), count


for action in ("ignore", "always"):
    elapsed, count = trial(action)
    assert count == (0 if action == "ignore" else 3 * N)
    print(action, f"best of 3 trials: {elapsed:.6f}s", "records:", count)
```

The timings vary by runtime, environment, warm-up and retained records. These two paths perform different work; they do not establish a universal speed ratio or justify hiding warnings. For reliable measurements use Module 21's benchmark methodology, identical inputs, repeatable environments and realistic sinks. Keep this experiment under 6,000 records per trial group; stop on resource problems. Avoid creating high-cardinality warnings in hot loops.

## 9. Deprecation engineering and backward compatibility

A deprecated interface is usually still usable according to its published contract. A removed interface is no longer supported in that release. An API can also be soft-deprecated: discouraged for new code, still supported and tested, without an announced removal or runtime warning. A warning count of zero does not detect documentation-only soft deprecations.

```text
supported API
   |
   +-- replacement available / change proposed
   |
   +-- optional early notice
   |
   +-- documented deprecation + migration instructions
   |     old and new interfaces coexist; test both
   |
   +-- decision gate: compatibility window, consumer impact, feedback
   |
   +-- authorized removal or behavior change in declared release
         old usage fails or follows the new contract as documented
```

### 9.1 Python upstream policy versus your library policy

PEP 387 describes Python's own backward-compatibility process for public interfaces. In general it expects notice across at least two minor releases before an incompatible change within the same major version, prefers a longer five-year interval for removal, and permits exceptional changes under the Steering Council's policy. A replacement should generally be available through the supported overlap. Soft deprecation has no scheduled removal by itself. Security and exceptional cases can alter the usual process. These are not rules imposed automatically on every package. A third-party library must define its own release, support and migration obligations; package versioning conventions are not a substitute for that contract.

Real example: the standard-library `imghdr` module was deprecated in Python 3.11 and removed in 3.13. Consumers must consult release documentation and select a supported replacement appropriate to their needs. Do not silence a warning and expect the missing module to become available after upgrading.

A public contract includes function names, accepted parameters (including positional/keyword behavior), documented return types and values, error behavior, relevant side effects and data formats. Preserving the name while changing an accepted keyword or return value can still break users. A compatibility wrapper should delegate to a single implementation when possible rather than duplicating behavior.

### 9.2 Example deprecation policy for a fictional library

| Release | Proposed behavior (illustrative, not a real project commitment) |
|---|---|
| 1.4 | Introduce `max_records`; preserve `limit`; publish migration guide and runtime warning for old keyword |
| 1.x supported releases | Maintain both supported call paths and test equivalent behavior |
| 2.0 target | Consider removal only after agreed support interval and consumer migration review |
| After removal | Document changed signature, expected failure and rollback strategy |

Release communication should state the affected symbol, old/new examples, compatibility window, release target (if approved), user action, owner and place for feedback. For instance: `limit` remains accepted in 1.x; prefer `max_records`; intended removal in 2.0 after the migration review. Do not promise a date or a major release that the maintainers have not agreed upon.

The full Python version and dependency migration process belongs to Lessons 24.03–24.06. Here we focus on the observable API warning contract.

## 10. Static deprecation signaling: PEP 702

Runtime warnings only cover executed paths. Static analysis can flag usage in code that has not run. Python 3.13 introduced `warnings.deprecated`, a decorator for marking functions, classes and overloads, so supporting type checkers can diagnose their use. A checker may need appropriate configuration or a compatible version; importing the decorator is not evidence that diagnostics are enabled.

The decorator accepts a positional message, optional `category` (default `DeprecationWarning`), and `stacklevel` (default 1, meaning the caller of the decorated object). Notice the difference from ordinary `warn` where 1 ordinarily points to the emitter. `category=None` suppresses runtime warning issuance while preserving the deprecation metadata and static intent. Do not choose that setting simply to hide a runtime problem.

**Example E14 — callable and class deprecations, Python 3.13+.**

```python
import warnings
from warnings import deprecated


@deprecated("use scale_v2")
def scale_v1(value: int) -> int:
    return value * 2


@deprecated("use NewConfig")
class OldConfig:
    pass


@deprecated("use new_name", category=None)
def old_name() -> str:
    return "demo"


with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always")
    assert scale_v1(3) == 6
    obj = OldConfig()
    class Child(OldConfig):
        pass
    assert isinstance(obj, OldConfig)
    assert old_name() == "demo"
    assert [str(w.message) for w in seen] == ["use scale_v2", "use NewConfig", "use NewConfig"]
assert scale_v1.__deprecated__ == "use scale_v2"
assert old_name.__deprecated__ == "use new_name"
```

Warnings occur on calls of deprecated functions and on instantiation/subclass creation of deprecated classes, rather than simply defining the decorated object. The class example uses ordinary construction; unusual custom class machinery needs independent tests. `__deprecated__` contains the message. A decorator on an overload can be understood by a supporting static checker; place `@deprecated` below `@overload` in source so the overload metadata is available through `typing.get_overloads()`. Individual overload declarations are not a general runtime dispatcher, so do not assume a warning will be issued whenever a deprecated overload's argument shape is used. If runtime behavior depends on arguments, implement and test explicit validation and warning logic.

For pre-3.13 compatibility, `warnings.warn()` inside a wrapper is the standard-library approach. A separately managed `typing_extensions.deprecated` backport may be appropriate if its documented versions and runtime semantics meet the application's requirements; do not silently import it without declaring and testing the dependency. Type-checking exercises and advanced decorator mechanics remain owned by Modules 11, 12 and 26.

## 11. Testing warnings: pytest and the standard library

A good warning test checks observable behavior, not the fact that a particular internal implementation called `warn`. Test both preservation of the return value and the intended diagnostic. Use explicit recording policy for expected warnings; keep other warnings visible or strict.

### 11.1 pytest controls

| Mechanism | Purpose |
|---|---|
| `pytest.warns(Category, match=...)` | Require at least one matching warning; `match` is a regex search against text |
| `pytest.deprecated_call()` | Expect a deprecation-related warning (`DeprecationWarning`, `PendingDeprecationWarning` or `FutureWarning` in the baseline pytest) |
| `recwarn` | Fixture capturing warnings throughout a test, allowing count and metadata checks |
| `pytest.raises(Category)` | Verify a warning raised as an exception under an error filter |
| `filterwarnings` config | Define warning policy for the suite |
| `@pytest.mark.filterwarnings(...)` | Target a known test-specific policy; can override suite/CLI rules |
| `-W` after `-m pytest` | pytest's own warning control |

`pytest.warns` does not mean exactly one warning. Inspect the recorded list and categories to reject extras. `pytest.deprecated_call()` is convenient when exact category is not the public contract; prefer `pytest.warns` for precise category and message. Modern pytest re-emits unmatched warnings after the `warns` context; do not rely solely on that behavior to detect unexpected warnings. Some warning capture helpers change the filter to recording mode, so a suite-wide strict rule alone is not enough to prove absence of extra diagnostics inside those helpers.

pytest normally exposes deprecations in its warning handling; explicit interpreter warning options can change that initialization. Review all levels of configuration, test marks and plugins. `--disable-warnings` hides the summary rather than fixing warnings; disabling the warning capture plugin also changes behavior. Neither establishes a warning-clean migration.

**Example E15 — isolated test idioms (save as `test_warning_idioms.py`).**

```python
import warnings
import pytest


def legacy():
    warnings.warn("legacy: use current", DeprecationWarning, stacklevel=2)
    return 5


def current():
    return 5


def test_exact_deprecation():
    with pytest.warns(DeprecationWarning, match=r"^legacy: use current$") as seen:
        assert legacy() == 5
    assert len(seen) == 1
    assert seen[0].category is DeprecationWarning


def test_any_deprecation():
    with pytest.deprecated_call():
        assert legacy() == 5


def test_record_whole_test(recwarn):
    warnings.simplefilter("always")
    legacy()
    legacy()
    assert len(recwarn) == 2
    assert all(w.category is DeprecationWarning for w in recwarn)


def test_strict_old_call():
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        with pytest.raises(DeprecationWarning, match="use current"):
            legacy()


def test_current_is_clean():
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        assert current() == 5
```

Run `python -m pytest -q -W error test_warning_idioms.py`. An explicit warning expectation can pass even under a strict suite policy. The current path should not warn; the legacy path must still warn and return its agreed value in a recording context. Tests should fail if a developer silently removes the warning, changes its category, emits extras, or breaks old results. The strict test shows the exception path deliberately.

### 11.2 Standard-library alternative

The `unittest` module also provides warning assertions. `assertWarnsRegex` expects a warning of the specified category matching a regex; the context result exposes warning metadata. This is useful when no third-party test dependency is required.

**Example E16 — save as `test_stdlib_warning.py`.**

```python
import unittest
import warnings


class WarningContractTests(unittest.TestCase):
    def test_expected_warning(self):
        with self.assertWarnsRegex(DeprecationWarning, "replace demo") as ctx:
            warnings.warn("replace demo", DeprecationWarning)
        self.assertIsInstance(ctx.warning, DeprecationWarning)
        self.assertGreater(ctx.lineno, 0)


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_stdlib_warning`. To verify exact counts or absence of extras, use `catch_warnings(record=True)` and an explicit filter, as in E09, rather than assuming `assertWarnsRegex` checks the entire warning stream.

## 12. Guided practical lab — migrate a data-loader keyword

**Difficulty:** Intermediate to advanced. **Purpose:** preserve a public contract while introducing a replacement parameter and a verifiable deprecation. **Prerequisites:** Sections 2–11, function design, exceptions, pytest and basic public API policy. **Environment:** a local disposable directory with conventional CPython 3.13 and pytest 9.0.2; no external data, network, credentials or special hardware. Use one process at a time. Allow about 60–90 minutes for independent typing, tracing and evidence collection; this is a proposed study allocation, not a required pace.

### 12.1 Problem statement and contract

The fictional package's `load_records` function reads a synthetic list of short record IDs. Previously its keyword-only `limit` argument had a default of 100. The replacement keyword is `max_records`. Keep valid old calls and the implicit default working, without warnings for the new call path. Reject a call that supplies both keywords rather than silently picking one. An explicit `None` must not be interpreted as omission. In this lab, we establish the bounded input contract before implementing the migration; do not introduce new validation into an existing production API without checking its documented behavior and characterization tests.

| Input or condition | Required result |
|---|---|
| `load_records(["a", "b"])` | New list `["a", "b"]`; no warning |
| `load_records(["a", "b"], max_records=1)` | New list `["a"]`; no warning |
| `load_records(["a", "b"], limit=1)` | New list `["a"]`; exactly one legacy warning (with recording/always policy) |
| `max_records=0` or `limit=0` | Empty list, warning only for valid explicit legacy usage |
| Both keywords supplied | `TypeError`, even if equal; no deprecation warning |
| Explicit `None`, bool, float or string limit | `TypeError`; no warning |
| Negative limit or limit greater than 1000 | `ValueError`; no warning |
| Input not an exact list of at most 1000 exact strings, each 1–64 code points | `TypeError` for wrong types, `ValueError` for bounds; no warning |
| Limit larger than record count but in range | Return all available records, never pad |
| Strict deprecation filter on a valid old call | Raise `LoaderDeprecationWarning` before return |

Input lists are synthetic, caller-owned, and not mutated during the call; do not concurrently modify them. Strings are immutable, so a shallow list slice suffices. No actual file reads occur: this is an intentionally small model of a loader boundary, not a production ingestion framework. Preserve order and duplicates. The lesson uses a maximum of 1000 records and 64 code points per ID to keep experiments bounded; these limits are teaching decisions, not universal data-engineering standards.

### 12.2 Plan before implementation

```text
records + keyword arguments
             |
             v
       reject conflicting keywords
             |
             v
       resolve missing / explicit value
             |
             v
       shared record and count validation
             |
             v
       if explicit legacy keyword -> warn at public caller
             |
             v
       shared selection -> new list
```

An omission sentinel (`object()`) distinguishes missing from `None`. Use identity comparison (`is`), never equality comparison. The old and new paths must share validation and selection logic. The warning occurs in the public wrapper after validation and before returning a result. Since the operation is pure, there are no external effects to undo if strict mode raises.

### 12.3 Baseline — characterize behavior first

In a fresh directory, save this as `loader_v1.py` (group LAB). It models the old interface. Keep it unchanged while implementing v2, and do not make a production package ship both specimens merely because the lab does.

```python
DEFAULT_LIMIT = 100
MAX_LIMIT = 1000


def validate(records, count):
    if type(records) is not list:
        raise TypeError("records must be a list")
    if len(records) > MAX_LIMIT:
        raise ValueError("too many records")
    for item in records:
        if type(item) is not str:
            raise TypeError("record IDs must be strings")
        if not 1 <= len(item) <= 64:
            raise ValueError("record ID length must be 1..64")
    if type(count) is not int:
        raise TypeError("record limit must be an integer")
    if not 0 <= count <= MAX_LIMIT:
        raise ValueError("record limit must be in 0..1000")


def load_records(records, *, limit=DEFAULT_LIMIT):
    validate(records, limit)
    return records[:limit]
```

Save the following as `test_baseline.py` (group LAB):

```python
import pytest
from loader_v1 import load_records


def test_default_and_copy():
    records = ["x"] * 101
    result = load_records(records)
    assert len(result) == 100
    assert result is not records
    assert len(records) == 101


@pytest.mark.parametrize("count, expected", [(0, []), (1, ["a"]), (1000, ["a", "b", "a"])])
def test_explicit_limit(count, expected):
    assert load_records(["a", "b", "a"], limit=count) == expected


@pytest.mark.parametrize("count, error", [(None, TypeError), (True, TypeError),
                                         (1.5, TypeError), (-1, ValueError), (1001, ValueError)])
def test_invalid_count(count, error):
    with pytest.raises(error):
        load_records(["a"], limit=count)
```

Run before creating v2:

```bash
python -B -m pytest -q -W error test_baseline.py
```

Record the exit code and complete test summary. A failed baseline means the assumed legacy contract needs investigation before migration. The independently specified expected values act as oracles; comparing v1 and v2 alone can miss a defect common to both implementations.

### 12.4 Implement the migration adapter

Save as `loader_v2.py` (group LAB). For the lab reuse the trusted baseline validation rather than copying it. In a real library, extract the shared core through a separately reviewed refactoring and ship only the required implementation modules.

```python
import warnings
from loader_v1 import DEFAULT_LIMIT, validate

_MISSING = object()


class LoaderDeprecationWarning(DeprecationWarning):
    """Developer-facing compatibility notice for the loader."""


def load_records(records, *, max_records=_MISSING, limit=_MISSING):
    if max_records is not _MISSING and limit is not _MISSING:
        raise TypeError("provide max_records or limit, not both")
    legacy = limit is not _MISSING
    if legacy:
        count = limit
    elif max_records is not _MISSING:
        count = max_records
    else:
        count = DEFAULT_LIMIT

    validate(records, count)
    if legacy:
        warnings.warn("limit is deprecated; use max_records", LoaderDeprecationWarning,
                      stacklevel=2)
    return records[:count]
```

Line-by-line reasoning:

1. Each omitted keyword receives the same unique sentinel. Explicit `None` is a different object and reaches the validation path.
2. The conflict check runs before selecting any value. Accepting both silently could hide a misconfigured client.
3. Selection distinguishes explicit legacy calls, explicit modern calls and no keyword. A valid `0` is not replaced by 100, unlike a truthiness-based fallback.
4. Shared validation enforces the same bounded contract as the baseline. The warning is not an input validation mechanism.
5. The warning category lets consumers isolate this package's deprecations. `stacklevel=2` attributes the notice to the caller.
6. Slicing constructs a new list with at most `min(count, len(records))` entries. It does not modify the input.

Time cost for the explicit validation loop grows linearly with the number of records, and slicing costs linear time/extra list storage in the number selected (for ordinary CPython lists). The diagnostic cost is additional and depends on policy. Do not use the warning to replace validation for speed. With the fixed lab bounds, neither path allocates unbounded data.

### 12.5 Test the new contract

Save as `test_migration.py` (group LAB). The tests use a context to require exactly the expected warning and a strict policy for clean or invalid paths. Do not mock `warnings.warn`: these tests must observe actual user-facing behavior.

```python
from pathlib import Path
import inspect
import warnings

import pytest
import loader_v1
from loader_v2 import LoaderDeprecationWarning, load_records


@pytest.mark.parametrize("records, count, expected", [
    (["a", "b", "a"], 0, []),
    (["a", "b", "a"], 1, ["a"]),
    (["a", "b", "a"], 1000, ["a", "b", "a"]),
    ([], 1, []),
    (["x"] * 1000, 1000, ["x"] * 1000),
])
def test_old_and_new_agree(records, count, expected):
    baseline = loader_v1.load_records(records, limit=count)
    original = records.copy()
    with pytest.warns(LoaderDeprecationWarning, match=r"^limit is deprecated; use max_records$") as seen:
        old = load_records(records, limit=count)
    assert len(seen) == 1
    assert seen[0].category is LoaderDeprecationWarning
    assert Path(seen[0].filename).resolve() == Path(__file__).resolve()
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        new = load_records(records, max_records=count)
    assert baseline == old == new == expected
    assert old is not records and new is not records
    assert records == original


def test_default_behavior_and_no_warning():
    records = ["x"] * 101
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        result = load_records(records)
    assert result == ["x"] * 100
    assert result == loader_v1.load_records(records)
    assert result is not records
    assert len(records) == 101


def test_precise_caller_and_repeated_emission():
    with warnings.catch_warnings(record=True) as seen:
        warnings.simplefilter("always")
        caller_line = inspect.currentframe().f_lineno + 1
        load_records(["a"], limit=1)
        load_records(["b"], limit=1)
    assert len(seen) == 2
    assert all(w.category is LoaderDeprecationWarning for w in seen)
    assert seen[0].lineno == caller_line
    assert seen[1].lineno == caller_line + 1
    assert Path(seen[0].filename).resolve() == Path(__file__).resolve()


@pytest.mark.parametrize("name", ["limit", "max_records"])
@pytest.mark.parametrize("value, error", [(None, TypeError), (True, TypeError),
                                         (1.5, TypeError), ("2", TypeError),
                                         (-1, ValueError), (1001, ValueError)])
def test_invalid_count_is_not_a_warning(name, value, error):
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        with pytest.raises(error):
            load_records(["a"], **{name: value})


@pytest.mark.parametrize("records, error", [("a", TypeError), ([1], TypeError),
                                           ([""], ValueError), (["x" * 65], ValueError),
                                           (["x"] * 1001, ValueError)])
def test_invalid_records(records, error):
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        with pytest.raises(error):
            load_records(records, limit=1)
        with pytest.raises(error):
            load_records(records, max_records=1)


def test_conflicting_arguments():
    with warnings.catch_warnings():
        warnings.simplefilter("error")
        with pytest.raises(TypeError, match="not both"):
            load_records(["a"], max_records=1, limit=1)
        with pytest.raises(TypeError, match="not both"):
            load_records(["a"], max_records=None, limit=1)


def test_strict_policy_exposes_legacy_call():
    with warnings.catch_warnings():
        warnings.simplefilter("error", DeprecationWarning)
        with pytest.raises(LoaderDeprecationWarning, match="use max_records"):
            load_records(["a"], limit=1)
```

Use `pytest.ini` (group LAB):

```ini
[pytest]
filterwarnings =
    error
```

Run `python -B -m pytest -q test_baseline.py test_migration.py` from the lab folder, then `python -B -m pytest -q -W error test_baseline.py test_migration.py`. Expected behavior: all tests pass under the strict policy. The intentional legacy uses are contained within explicit warning assertions; the modern and validation paths remain strict. If external plugins interfere, use a clean approved environment; pytest 9 supports `--disable-plugin-autoload` when the lab has no plugin dependencies. Do not disable a project-required plugin to conceal a failure. Investigate any import, collection or warning errors before proceeding.

### 12.6 Guided trace and independent changes

Before running, write the value of `legacy`, `count`, whether validation passes, and whether control flow reaches the slice for these five cases: omitted keywords, `limit=0`, `max_records=1`, both supplied, and `limit=None`. Then execute the cases under a recording policy and under an error policy. Explain why the result differs for the valid old call only.

Implement independently: add a boundary test accepting a 64-character identifier and a test asserting order and duplicates survive both call paths when count is smaller than input length. Add a test that one warning is emitted for a valid old call while a second, different warning is rejected by the exact-count test. Make temporary copies before negative-control edits. Start with a fresh lab directory and use the displayed `-B` commands from the beginning to avoid stale imported bytecode after rapid edits. `-B` does not stop Python from reading an existing cache; if needed remove only the lab’s own generated `__pycache__` directories after preserving evidence, never an unrelated system cache. First delete the warning call and observe the failure; restore it. Then change the old keyword to use `DEFAULT_LIMIT` even when zero is provided and observe a failing regression test; restore. Finally change `stacklevel=2` to `stacklevel=1`, confirm that the location test detects it, and restore. Rerun all tests. Never submit a modified test that hides these defects.

If an edit does not fail any test, identify the missing assertion or coverage rather than assuming the mutation is harmless. The final state must contain the original valid implementation plus your meaningful added tests.

### 12.7 Deliverables, acceptance and cleanup

Save source files and test configuration in the scratch workspace; submit a brief migration note, environment record, baseline and final test summaries, three failed negative-control summaries followed by the restored passing run, and a short explanation of the compatibility contract. Use the shared completion-evidence and test-plan templates when available. Do not store absolute personal paths or environment variable dumps in public notes.

Acceptance: baseline passes before changes; the old/default/new paths preserve specified values; conflicting and invalid arguments fail correctly; expected warning has the exact category and action-oriented message, and points at the caller; all unrelated warnings remain strict; negative controls fail and restoration passes. Independently explain why both invalid input and strict-warning behavior are tested. Resource bounds: no more than 1000 IDs per normal operation, no real service calls, no endless loops, and stop a hung local test rather than leaving it running. Keep the scratch directory separate from the curriculum and delete disposable experiments only after preserving necessary evidence.

## 13. Managing dependency-generated warnings

A dependency warning is not automatically harmless and not automatically an emergency. Treat it as engineering evidence. You may own the calling code, a direct dependency, a transitive dependency or none of the emitting implementation. The location may point to your code because a library intentionally set `stacklevel`.

### 13.1 Triage workflow

1. Reproduce in the actual failing environment, with a minimal synthetic input and visible warning configuration (`-W default` or the test runner).
2. Record category, stable message, attributed module/line, interpreter and installed distribution versions. Trace the call path to find the responsible API; a warnings-as-errors run can reveal a traceback. Avoid capturing credentials or entire frames in shared evidence.
3. Determine whether the warning is an announced deprecation, a numerical problem, a resource issue or another condition. Read the affected project's release/migration notes for the actual installed version.
4. If your call is deprecated, migrate to the replacement and compare behavior with existing regression tests. If a dependency owns the obsolete call, inspect its supported releases, upstream fix and compatibility constraints.
5. Upgrade or adjust dependencies only in an isolated environment using the documented lock or constraints; record the changed dependency graph. Do not arbitrarily downgrade or edit installed library files to silence a warning. Evaluate known security implications before temporarily pinning a version.
6. If immediate remediation is genuinely blocked, obtain owner approval for a narrow temporary exception with scope, rationale, tracking issue, review/expiry date and exit criteria. Keep an audit test that still observes the warning. Remove the exception when the upstream fix or local migration lands.
7. Re-run strict tests and actual supported environments; document unresolved cells rather than claiming universal compatibility.

A `RuntimeWarning` about an invalid numerical operation may indicate corrupt model metrics or NaNs; investigate the inputs and expected numeric domain. A `ResourceWarning` might indicate leaked handles; fix resource lifetime, not the output. Warnings can contain false positives or expected conditions, but suppression needs evidence and a documented policy.

### 13.2 Narrow temporary exception (synthetic example)

The following uses a synthetic third-party compatibility condition, not a real vendor defect. Prefer leaving a warning visible while temporarily avoiding escalation, rather than hiding it. The filter must match the actual attributed module. Here `warn_explicit` makes the synthetic source identity controlled.

**Example E17 — verified exception scope.**

```python
import warnings

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("error")
    warnings.filterwarnings("always", message=r"^old parser shim; upgrade vendor\Z",
                            category=DeprecationWarning,
                            module=r"^demo_vendor\.parser\Z")
    warnings.warn_explicit("old parser shim; upgrade vendor", DeprecationWarning,
                           "demo_vendor/parser.py", 12, module="demo_vendor.parser")
    assert len(seen) == 1
    for message, module, category in [
        ("different issue", "demo_vendor.parser", DeprecationWarning),
        ("old parser shim; upgrade vendor", "our_application", DeprecationWarning),
        ("old parser shim; upgrade vendor", "demo_vendor.parser", RuntimeWarning),
    ]:
        try:
            warnings.warn_explicit(message, category, "synthetic.py", 1, module=module)
        except category:
            pass
        else:
            raise AssertionError("temporary exception was too broad")
    assert len(seen) == 1
```

The real-world test policy can encode a narrowly scoped non-escalating filter in pytest config after `error`:

```ini
[pytest]
filterwarnings =
    error
    always:^old parser shim; upgrade vendor\Z:DeprecationWarning:^demo_vendor\.parser\Z
```

This configuration is for the synthetic module only. It uses pytest regex fields, not the literal CPython CLI interpretation. In INI, use one backslash for regex escapes; TOML string quoting has its own rules. Later matching config entries win. Test-level marks can override configuration, so review them as part of warning-policy changes. Do not copy this synthetic exception into a production suite.

Example exception register (illustrative):

| Field | Record |
|---|---|
| ID / owner | DEMO-17 / loader maintainer |
| Affected environment | Exact installed interpreter and dependency versions to be recorded |
| Exception | One category, exact stable message and attributed module |
| Temporary policy | Report, but do not escalate the known warning |
| Reason | Replacement upstream not yet available in supported dependency range |
| Review / expiry | Review in the next sprint; specify an actual date at approval |
| Exit criteria | Fix released, dependency upgraded and strict tests pass after rule removal |
| Evidence | Positive match, three negative cases and upstream issue reference |

If policy truly requires hiding an expected warning, use `ignore` with the same narrow scope only after explicit review, preserve a separate detection test, and make it time-limited. Never use `warnings.simplefilter("ignore")` in a reusable library, broadly suppress `DeprecationWarning` to achieve CI success, or delete a warning-producing test without resolving its meaning.

### 13.3 Systematic debugging checklist

| Symptom | Investigate | Verification |
|---|---|---|
| No warning appears | Wrong branch, default category rules, `stacklevel`, repeats, startup options, test marks | Fresh process, `always` or `error` for the category, exercise the actual path |
| Warning points inside helper | Incorrect stack attribution or variable wrapper depth | Compare caller and emitter lines; test each public path |
| Strict mode breaks previously valid code | Warning occurs before operation completion | Inspect traceback; migrate, don't catch all exceptions |
| Warnings not captured | Warning was filtered, raised as error, logged directly, or emitted during import/compile outside capture scope | Reproduce in clean subprocess, enable appropriate startup policy |
| Test order changes outcomes | Global filter leak, shared context or repeat registry | Use scoped contexts, sequential tests and isolated processes |
| Pytest summary absent | Summary disabled, capture plugin/config changed, or no matching warning | Read config and assert behavior independently |
| Resource warning arrives late | Finalization can occur after test scope or process shutdown | Ensure explicit cleanup; test ownership and lifecycle, not GC timing |
| Syntax warning emitted before script body | Compilation phase already occurred | Apply `-W` before compilation; test with controlled source and actual target interpreter |

Avoid catching `Warning` or `Exception` around the entire program to continue silently. Understand whether a warning is part of a recoverable API contract or an explicit CI failure. Reproduce with the smallest bounded example before changing global configuration.

## 14. Independent exercises (no supplied implementations)

Use a disposable local folder and the standard library; pytest is needed where specified. The common assumptions are CPython 3.13, synthetic data only, sequential warning contexts, no network, no external services and normal assertion-enabled execution. Use a fresh process for startup-policy comparisons. Each exercise requires a prediction, source code, actual command and result, negative test, and a short design explanation. Hints are progressive; attempt independently before reading them. No AI until your initial implementation and tests are saved.

### Exercise A — warning category and filter investigator (foundational)

**Objective:** classify, route and verify warnings without changing successful return behavior. **Problem:** build `inspect_batch(size)` accepting exact integers 1–128. Return the size; issue one custom `UserWarning` subclass for valid sizes 65–128; invalid type/range raises `TypeError`/`ValueError` respectively. Do not include user-controlled text in warnings. Write a small driver testing same-line repeats and different-line repeats, then compare `default`, `always`, `module`, `once`, `ignore` and `error` in local contexts. Restore policy on exit. Test 1, 64, 65, 128, 0, 129, `True` and `None`. Require the warning to point to the caller. The `ignore` action is an isolated demonstration only.

Hints: define a category subclass; separate type and range validation; use `catch_warnings(record=True)` for counts and a fresh process for default visibility. Use `pytest.raises` or an explicit exception check for `error`. Deliver a table of predicted and observed counts, a test of category and caller, and evidence of restoration. Acceptance: every valid result and invalid-input contract matches the specification, exact warning conditions verified, all six actions explained, no global filter leak. Stop at 20 warning calls per driver execution.

### Exercise B — multi-wrapper attribution (intermediate)

**Objective:** locate warnings correctly across varying wrapper depth. **Problem:** create a trusted local package with a direct public operation and a second public wrapper delegating to a private helper. Each returns a fixed numeric result and warns once when its legacy entry path is used. Define a stable custom category and message. Both routes should attribute warnings to their external caller. Implement a fixed `stacklevel` version, then a 3.12+ `skip_file_prefixes` version. Do not add runtime source from user input or use arbitrary paths. Test direct calls, wrapper calls, repeated calls, and an unrelated warning. Check source filenames against the test file and relative line numbers, not a hard-coded machine path.

Hints: draw stack depths; the prefix mechanism skips filenames, not package import names; include the directory separator and validate the actual observed path. Use an isolated directory with at most four small modules. Acceptance: both implementations meet their declared path contracts, normal results unchanged, no unrelated warning swallowed, documented minimum-version requirements and a note about layouts not tested. Use actual interpreters for cross-version claims; if unavailable, mark those rows unresolved.

### Exercise C — migrate a preprocessing option (advanced)

**Objective:** independently apply the compatibility-adapter pattern. **Problem:** a fictional `select_features(features, *, columns=...)` must transition to `names`. Design the precise old default contract: omission selects all input feature names in original order; explicit requested names select a subset in requested order; reject unknown names, duplicates and invalid types with documented errors. For this exercise accept exact lists of at most 100 short unique strings (1–32 code points). An explicit empty list means select none. Neither input list may be mutated. Both keywords supplied is an error. Define legacy behavior before writing the new adapter. Valid explicit old-keyword calls emit exactly one developer deprecation warning, old/default/new results remain consistent, modern calls are warning-clean, and invalid calls fail before warning. Use no real feature data.

Hints: characterize the legacy contract with independent expected values; a sentinel distinguishes omission; a small validated set supports membership checks, while a list preserves ordering. Design test fixtures independently from implementation. Use strict pytest policy, `pytest.warns`, exact count checks, and a strict new-path test. Deliver baseline and migrated tests, a proposed release note and a short ADR explaining sentinel versus `None`, both-keyword behavior and the warning category. Acceptance: all boundary tests, order and input ownership tests pass, tests detect removal of the warning and a broken empty-list path, and no broad suppression is used. Bound all loops to the declared input limit.

### Exercise D — dependency exception policy (advanced review exercise)

**Objective:** investigate a synthetic dependency warning and justify a scoped exception. Create a tiny local module `demo_vendor.parser` whose legacy entry issues a fixed `DeprecationWarning` attributed to itself. A local caller should pass with a documented temporary non-escalating exception for that specific message and module under a global `error` policy. A different category, message or module must still fail. No actual vendor installation or network is needed. Create a second version of the local module with a clean replacement, migrate the caller, remove the exception and prove strict tests pass. Keep a separate capture test for the old warning until the legacy fixture is retired.

Hints: use a narrow programmatic regex or pytest config; confirm attribution before designing the filter; distinguish scope of warning display from scope of test success. Deliver original and restored strict policy, matching and nonmatching test results, exception register with owner/expiry and a proposed removal trigger. Acceptance: negative cases cannot bypass the gate, the replacement is warning-clean, the exception is deleted after remediation, no dependency downgrade or blanket suppression. Stop if a test imports a module outside your controlled folder; diagnose the environment before retrying.

### Optional extension — compare runtime contexts

On separately available CPython 3.13 and 3.14 conventional builds, run E11 and the sequential recording examples. On 3.14 rerun the probe with the context-aware flag enabled. Explain differences from actual flag output and version documentation. No concurrency race test is required. Record build identity, flag values and any unavailable configuration. A successful capability probe does not certify thread safety of your application. Full build and platform matrices belong to 24.05.

## 15. Real-world engineering applications and trade-offs

| Area | Concrete use | Engineering decision |
|---|---|---|
| Backend services | Deprecate a library client argument used by several services | Maintain adapter and consumer regression tests until supported clients migrate |
| Data engineering | Update loader, parser or encoding APIs | Preserve schemas, row order and error semantics; inspect warnings before upgrade |
| Machine learning | Replace preprocessing or metric options | Preserve input/output contracts and numerical baselines; investigate runtime numerical warnings |
| MLOps | Update model-serving dependencies and SDKs | Run warning gates on pinned builds; stage rollout and retain rollback artifacts |
| DevOps/platform engineering | Detect deprecated tooling calls in CI | Keep strict policies scoped to verified code; track temporary exceptions |
| Generative AI/agents | Update a model client or tool integration | Preserve tool schema and behavior; never log raw credentials or private prompt data in warnings |
| AI infrastructure | Maintain runtime adapters across interpreter releases | Check feature availability, dependency wheels and actual runtime tests before migration |

Trade-offs: a compatibility wrapper reduces immediate consumer breakage but adds maintenance and testing cost. A broad warnings-as-errors policy detects issues early but can expose dependency warnings unrelated to the current change; triage and narrow approved exceptions are better than global disabling. Static deprecation metadata catches some unexecuted paths but cannot prove runtime equivalence. Runtime capture reveals executed paths only. Explicit, bounded messages support useful diagnostics and avoid excessive output. For repeated operational events, structured metrics are generally more suitable than relying on warning counts.

## 16. AI-assisted coding verification and evidence

First write a baseline and at least one negative test yourself. If using an AI assistant for a later refactoring, require a small diff, explicit explanation of changed contracts, and a list of assumptions. Independently inspect for common defects: missing warning, incorrect category or stack level, broad `ignore` filters, warning after side effects, swallowed exceptions, `None`/zero treated as omission, changed default, accidental dependency addition or test weakened to match implementation. Do not send private logs, dependency credentials or real customer records to an external tool.

Keep one independent holdout test that the assistant has not seen. For the lab, an example is a case combining maximum-length record IDs with an explicit zero limit; design your own additional case. Run actual code rather than accepting generated test transcripts. Check that collected tests still correspond to the original acceptance cases; verify that mutations fail, restore the source and rerun. Explain every accepted change without AI. A passing test after deleting the assertion or marking it skipped is not passing evidence.

Record:

| Evidence item | Your observation |
|---|---|
| Date, lesson, environment | actual values |
| Interpreter implementation, version, OS, architecture, build | actual values |
| pytest version and relevant configuration | actual values or blocked |
| Startup flags and relevant warning policy | explicit options, not full environment dump |
| Source files / revision or hash | actual identity |
| Command, exit code, test count | actual observed result |
| Category/message/call-site check | sanitized output and explanation |
| Negative-control failures and restored passing run | actual evidence |
| Optional interpreter tests | passed, failed, not run or blocked, with reason |
| Migration decision and open issues | owner, rationale, next verification step |

Only record completed activities. Documentation establishes specified behavior; local experiments establish observations for that environment; neither alone proves every version or platform. Do not fabricate missing rows. Use the stage's source/version register and completion-evidence template if available.

## 17. Knowledge assessment and mastery verification

Answer closed-notes, predict before executing, then check the explanation against your actual experiments. If a question exposes a gap, repeat the corresponding demonstration rather than memorizing an answer.

1. Why does `warnings.warn()` normally return without raising, while `raise UserWarning(...)` behaves differently?
2. A library reports no visible warnings during a CLI run. Why is this insufficient to establish that it uses no deprecated APIs?
3. Choose categories for a developer-facing API deprecation, a future behavior change addressed to application users, and a resource-lifecycle problem. Explain how default policy changes visibility.
4. Two filters match the same warning. Which wins for programmatic insertion? What changes when `append=True` is used?
5. Predict warning counts for three emissions at one line and one at another under all six actions. State what happens when the error action is not caught.
6. What is the difference between a warning's emitting location and its attributed location? Why can changing `stacklevel` change the matched module filter?
7. Why might a runtime filter inside a source file be too late for a syntax warning?
8. What does `catch_warnings(record=True)` capture? Why is an ignored warning absent from the recorded list?
9. Explain the difference between `pytest.warns`, `pytest.deprecated_call`, `recwarn` and `pytest.raises` under strict warning policy.
10. Explain why testing exact warning count, category, message and return value is stronger than checking a mocked call to `warn`.
11. What does `warnings.deprecated` add in 3.13? What does `category=None` change, and what does it not change?
12. Why should a 3.13 application avoid overlapping global warning contexts across concurrent tasks? What flag changes the model in 3.14?
13. Distinguish soft deprecation, announced deprecation and removal. Why is PEP 387 not automatically the policy of a third-party package?
14. Why is a unique omission sentinel appropriate for the loader migration? Explain how explicit zero and explicit `None` behave.
15. A vendor warning breaks strict CI. Describe the investigation and the narrowest acceptable temporary policy, including how to remove it.
16. Explain why warning counts are not reliable business event counts, and why a bounded recording experiment is not a general performance benchmark.

Self-check anchors after attempting: a warning policy controls emission versus escalation; default visibility is contextual; first applicable rule wins; explicit expected warnings require actual observation; capture is not universal auditing; static metadata is not runtime proof; compatibility includes behavior and accepted argument shapes; scoped exceptions must be traceable and expire. For exact counts and locations, use the experiments and explain the observed result rather than relying on a printed answer key.

### 17.1 Lesson completion gate

Complete each of these independently before marking the lesson mastered:

- [ ] Explain warnings versus exceptions and logging, category choice, all six actions and default visibility without notes.
- [ ] Run the controlled baseline examples, predict output, investigate discrepancies and record actual environment and status.
- [ ] Demonstrate caller attribution and explain why it affects the policy match.
- [ ] Show a strict failing legacy call and a successful explicitly expected warning test; verify unrelated warnings are not hidden.
- [ ] Implement and test the guided migration, including boundary and invalid inputs, independent holdout tests and failed negative controls followed by restoration.
- [ ] Complete independent Exercises A–D, defend your design decisions, and document any unresolved version or environment evidence.
- [ ] Explain PEP 387 versus package-specific policy, PEP 702, and 3.14 context-aware warning behavior at the documented level; execute optional comparisons only on available compatible runtimes.
- [ ] Produce a reproducible evidence record and explain the code without AI assistance.

Core behavior, security, correctness and test-integrity failures block mastery; a high conceptual score cannot compensate for them. An unavailable optional interpreter is recorded separately, not claimed as tested. Use the eventual module-level `completion-gate.md` and actual shared standards for formal completion; this lesson's checklist is not a substitute for those requirements.

## 18. Curriculum integration and next step

This lesson ends the modern strings/deprecation subcategory. You now have the foundation for detecting and communicating API evolution before planning interpreter migrations. The next scheduled topic is [Python version differences and supported release matrix](../SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md). Then investigate feature availability, runtime/library compatibility and full backward-compatible migration in Lessons 24.04–24.06. The module project [Python version migration and compatibility check](../Projects/01-python-version-migration-and-compatibility-check.md) will reuse the warning contract tests, compatibility shim and strict migration policy.

At stage level, transfer the technique to the reusable Python validation library, plugin-based task execution engine and production Python application projects. Their actual specifications and gates remain authoritative. Do not assume these projects are implemented just because their roadmap paths exist. Advanced frame internals, tracing, class/decorator design and concurrency architecture remain in their owning modules. The objective here is to independently preserve a contract, diagnose a warning, and produce trustworthy evidence of the transition.
