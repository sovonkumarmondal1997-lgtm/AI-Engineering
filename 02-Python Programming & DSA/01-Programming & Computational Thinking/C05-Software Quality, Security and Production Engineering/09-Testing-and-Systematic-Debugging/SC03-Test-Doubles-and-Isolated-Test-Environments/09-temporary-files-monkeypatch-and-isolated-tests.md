# 09 — Temporary Files, Monkeypatch and Isolated Tests

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC03-Test-Doubles-and-Isolated-Test-Environments/`  
**Scheduled position:** 09/69 category; 09/16 module (lesson number 09)  
**Baseline:** CPython 3.13; pytest 9.0.2; standard-library `pathlib`, `tempfile`, `os`, `json`. **Suggested study time:** 3–4 hours plus independent practice.

## 1. Purpose and learning outcomes

Imagine that you write two tests for a Python data transformation program. The first test enables an output-writing mode and creates `report.json`. The second expects preview mode and no output file. Both pass when run alone, but the second fails when run after the first. You have a problem with the conditions in which you are testing, not necessarily the transformation itself. The first test left state behind: perhaps an environment variable, a file, a changed working directory or a mutable object.

A test is a small experiment. Its starting conditions should be known, its operation should be meaningful, and its observations should be attributable to that operation. If an unrelated earlier experiment changes the starting conditions, it becomes difficult to trust the result. **Test isolation** is the engineering practice of controlling relevant state and preventing inappropriate influence between experiments.

File 02 introduced fixtures and teardown; File 07 introduced replacement dependencies and the namespace in which a name is looked up. Here you will control the filesystem, environment, working directory and selected Python objects while still executing actual production logic. This is the final lesson in SC03. Its output is a repeatable, local test suite that does not depend on personal configuration, external services or execution order.

After completing this lesson you should be able to:

1. Identify state that can leak between tests and explain its lifetime and ownership.
2. Create actual files and directories with `tmp_path`, distinguish their lifetime from automatic immediate deletion, and choose a suitable temporary-resource API.
3. Use `monkeypatch` to temporarily add, replace or delete attributes, environment entries and mapping entries, and to change the working directory.
4. Predict what is restored after a test, including failure, and what must be cleaned up separately.
5. Design deterministic, isolated configuration tests for defaults, overrides and failures.
6. Keep real file parsing and transformation in the test boundary while using a controlled local substitute where appropriate.
7. Diagnose an order-dependent failure, preserve the oracle, correct the state leak and rerun in multiple orders.
8. Verify file effects within a declared test boundary, demonstrate a missing-file case, and explain why a temporary directory is not a security sandbox.
9. Independently write and defend an isolated suite and assess AI-generated tests for hidden state and unsafe resource use.

Learning cycle: **contract → state inventory → controlled setup → real behavior → independent oracle → cleanup → changed order → evidence → independent defence**.

## 2. Prerequisites and readiness diagnostic

| Prior knowledge | Minimum skill | Remediation if missing |
|---|---|---|
| M02, M04 | Dictionaries, mutable references, functions, arguments | Draw two references to one list; show that append changes both views. |
| M06 | Exceptions, `with`, `finally` | Demonstrate that a file opened with `with` closes after an exception. |
| M07 | `pathlib`, text encoding, JSON, environment configuration | Read a small synthetic JSON document and distinguish missing file from malformed file. |
| M08 | Python environments, imports, terminal commands | Confirm interpreter and pytest versions; explain module versus script execution. |
| M09.01–04, 08 | Test scope, AAA, fixtures, parametrization, error contracts | Write normal, zero and rejection tests using independent expected values. |
| M09.05–07 | Minimal reproduction, dependency seams, patch locations | Explain why patching the provider may not change a directly imported name. |

Before looking at the implementation, answer these questions on paper. If you create `Path('config.json')`, is the file created immediately? If you assign `other = original` for a dictionary, is the copy independent? If the current directory changes between constructing a relative path and opening it, which directory will the open operation use? What is the difference between an absent environment key and a key containing an empty string? What happens to a file handle if a `with` block raises? If you cannot explain any answer, revisit the owning lesson. Do not proceed by simply memorizing fixture names.

Advanced pytest plugins and fixture architecture, deep concurrency isolation, runtime matrices and formal flaky-test investigation belong to M20. M17 owns filesystem trust boundaries and M18 owns production configuration precedence, safe writes and recovery. We introduce only the minimum mechanisms needed to test small local Python components today.

## 3. State, ownership and test isolation

### 3.1 What can survive a function call?

A function's local variable usually stops being accessible when that invocation finishes, but the object it referred to can remain reachable elsewhere. A file survives closing its handle. A module-level object is usually reused when the module is imported again in the same interpreter. Environment settings and the current directory belong to the process, not to a single function. The following table is a practical state inventory.

| State | Example | Scope / lifetime | Isolation strategy |
|---|---|---|---|
| Local return value | integer total | invocation / reachable references | compare result directly |
| Caller-owned mutable object | `records` list | while references exist | fresh object per test; verify unchanged |
| Module attribute | configuration loader binding | interpreter/module lifetime | explicit injection or narrowly scoped patch |
| Environment mapping | mode setting | process; child processes may inherit | set or delete selected synthetic key, restore it |
| Working directory (cwd) | relative `config.json` | process | pass absolute path; patch cwd only for legacy interface |
| File/directory | output report | filesystem, until removed | unique private test directory and explicit cleanup policy |
| Database / external service | persisted receipt | independent resource | own temporary database or controlled substitute; real integration separately |
| Time or random input | timestamp, random value | changes across invocations | explicit known input (advanced control later) |

**Fixture** means reusable test setup/teardown supplied by a runner. **Fixture data** means the actual synthetic input values. A **temporary resource** is allocated for a bounded purpose, not necessarily erased immediately. A **test seam** is an interface at which a collaborator can be supplied or replaced. A **state leak** is an unintended modification that persists beyond the owning test. An **order-dependent test** produces a different outcome when the sequence changes. A **flaky test** may alternate between outcomes without a relevant intended change; order-dependent state is one possible cause, not the only cause.

Isolation differs from determinism: a function reading a random number can be isolated from other tests yet return different numbers. A deterministic test could consistently corrupt the same file. Both matter. Isolation also differs from sandboxing: Python code in a temporary directory still has its process's operating-system permissions. A fixture cannot stop arbitrary code from opening other files or sending requests.

### 3.2 Mental model: controlled experiment

```text
Test A: known env / files / objects
    setup A -> call actual function -> compare to oracle -> restore A
                                                           |
Test B: independently known env / files / objects <---------+
    setup B -> call actual function -> compare to oracle -> restore B
```

The arrow between tests is not an input dependency. Test B establishes its own starting state. Only the surrounding baseline should be returned to the previous condition. This means you should restore an environment key to its original value if it existed, or remove it if it did not. Setting everything to a guessed default is not restoration.

Use this reasoning for each dependency: who creates it, who owns it, who can see it, which writes are permitted, how is failure handled, and which code restores or disposes of it? If the answer is unclear, the test may be difficult to reproduce. Prefer passing a path or an option into your function instead of relying on ambient settings. Use temporary modification when testing an interface that genuinely reads ambient state.

### 3.3 Isolation is not the same as mocking

A parser that reads a real temporary file is a local integration test of the parser and filesystem. A function tested with a dictionary supplied in memory can be a unit test. A local fake that records notifications removes the real notification transport from the evidence boundary. Using `tmp_path` or `monkeypatch` does not automatically classify the test as a unit test. Decide from the real behavior executed, as in File 01.

## 4. Temporary files and directories

### 4.1 Choose the correct resource

A filesystem stores files and directories independently of Python objects. A `Path` represents a path; creating `Path('x')` does not create the file. `mkdir` creates directories; `open` or `write_text` creates or writes files. Closing a handle releases access to the open resource but normally leaves the directory entry. A cleanup policy is a separate responsibility.

| API | Best use | Ownership / caveat |
|---|---|---|
| `tmp_path` | independent real filesystem per pytest case | pytest owns the directory; retained according to run policy |
| `tmp_path_factory.mktemp('name')` | expensive synthetic input shared within session | create per-test copies for mutable inputs; shared path is not inherently read-only |
| `tmpdir` / `tmpdir_factory` | older suites | legacy `py.path.local` objects; prefer `Path`-based fixtures for new work |
| `tempfile.TemporaryDirectory(dir=parent)` | deterministic scope for explicit deletion | context exit cleans the owned tree, assuming OS permits cleanup |
| `tempfile.TemporaryFile()` | stream-like temporary storage | do not assume a reusable visible filename on every OS |
| `tempfile.NamedTemporaryFile()` | a file with a name | close/reopen/deletion semantics differ across OSs; choose a temporary directory plus normal file if a second reader needs a path |
| `mkstemp` / `mkdtemp` | low-level ownership control | caller must close file descriptor where applicable and remove resources; not needed here |

`tmp_path` is a pytest fixture that returns a `pathlib.Path` specific to a test invocation. Each parametrized case receives its own function-scoped fixture. Asking for the same fixture twice through dependencies in one test generally reuses its cached value for that invocation. A different test receives a distinct directory, not an automatic copy of your files. Build the data inside it.

Pytest ordinarily retains directories from recent runs (default retention count is three, and policy can be configured); do not assume the directory disappears when the test returns. `--basetemp` explicitly chooses a base directory that pytest may clear at startup. **Never point it at your home directory, a repository root, a system temp root, or any directory containing important data.** Use a dedicated disposable child and avoid concurrent runs sharing it. If a sensitive file must be deleted immediately, do not put it into retained test artifacts in the first place; use synthetic data and a resource you explicitly own.

### 4.2 Path operations in practice

`path / 'name'` combines components. `path.write_text('hello', encoding='utf-8')` opens, writes, and closes a text file; if the file already exists it replaces its contents. `read_text` returns its decoded string. `mkdir()` normally rejects an existing directory; `mkdir(exist_ok=True)` deliberately tolerates it. `open('x', encoding='utf-8')` creates a new file exclusively and refuses an existing target. It is not a guarantee of atomic completion or durability. `iterdir()` enumerates entries without a portable ordering guarantee; compare sets or sorted names where order is not part of the contract.

Relative paths are resolved against the cwd when the filesystem operation occurs. Absolute paths are preferable for test resources. The path returned by `tmp_path` is absolute in ordinary pytest use; combine fixed relative names inside that directory. Avoid accepting arbitrary paths from untrusted input in this lab. No symlinks, shared writable folders or adversarial filesystem races are part of the assumptions. A prefix check is not proof of containment; M17 develops secure path handling.

### 4.3 Reproducible setup for all guided exercises

Create a **new empty local practice directory** outside the curriculum tree. All filenames shown in this lesson are local exercise files to enter yourself, not new curriculum entries. Use an existing approved Python 3.13 environment with pytest 9.0.2, or create one with your Module 08 dependency workflow. If a fresh installation is necessary, review the package name, dependencies and source first; use your approved index and lock workflow. Do not use administrative privileges. The following commands are a minimal environment bootstrap, not a fully locked transitive installation.

```bash
# POSIX: from the new empty practice directory
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install "pytest==9.0.2"
python --version
python -m pytest --version
python -m pip check
```

```powershell
# Windows PowerShell: from the new empty practice directory
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "pytest==9.0.2"
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
```

For the remaining commands `python` must mean that environment's interpreter (on Windows substitute `.\.venv\Scripts\python.exe` if not activated). If versions or dependency checks fail, stop and remediate using M08; do not upgrade unrelated packages globally. In a dedicated environment, avoid unintended pytest plugins or options. Run from the lab root; `python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q` is the runner used below. The option disables automatic third-party plugin loading, not all possible explicit plugin settings or Python startup behavior. Ensure `PYTEST_ADDOPTS`, `PYTEST_PLUGINS`, `PYTHONPATH` are not injecting unexpected configuration into your dedicated shell; don't print their values or dump the environment. Use a new shell or remove only known lab-specific settings. Python 3.13 and pinned pytest are the course baseline; newer tool options should not be assumed to work with older pytest.

Layout as you finish the guided activities:

```text
practice-directory/          # learner-created, not curriculum tree
  .venv/
  quantity_transform.py
  report_job.py
  settings_probe.py
  test_temporary.py
  test_monkeypatch.py
  test_report_job.py
  probe_leak.py              # explicit run only, not part of baseline
  probe_failure.py           # explicit run only, deliberately fails
```

Use at most a few dozen tiny synthetic files and at most 20 records per report. No network calls, no actual credentials or personal data. Do not run the deliberate failure probes in production or place them in a normal project test suite. Keep the exercises within your private lab. If an unexpected process hangs, interrupt it and investigate rather than increasing resource limits blindly. Remove only your own disposable practice directory after reviewing evidence and closing handles; keep the course Markdown outside it.

### 4.4 G1 — guided temporary-resource experiment (beginner)

**Objective and requirements:** use actual files, prove independent starting contents, test missing files, and observe an explicitly owned directory disappearing after both normal and exceptional exits. Prerequisites: §§2–4, `with`, basic pytest. Inputs are literal UTF-8 strings smaller than 64 bytes; no personal paths. The outputs are known strings, directory-entry sets and exceptions. This is a local integration check, not a mock filesystem. Tools/environment and layout: §4.3.

<!-- lab-file: test_temporary.py -->
```python
from pathlib import Path
from tempfile import TemporaryDirectory

import pytest


@pytest.mark.parametrize("text", ["alpha", "beta"])
def test_each_case_has_own_file(tmp_path, text):
    file = tmp_path / "sample.txt"
    assert not file.exists()
    file.write_text(text, encoding="utf-8")
    assert file.read_text(encoding="utf-8") == text
    assert {p.name for p in tmp_path.iterdir()} == {"sample.txt"}


def test_missing_file(tmp_path):
    with pytest.raises(FileNotFoundError):
        (tmp_path / "missing.txt").read_text(encoding="utf-8")
    assert list(tmp_path.iterdir()) == []


def test_explicit_cleanup(tmp_path):
    with TemporaryDirectory(dir=tmp_path) as name:
        owned = Path(name)
        (owned / "data.txt").write_text("ok", encoding="utf-8")
        assert owned.is_dir()
    assert not owned.exists()


def test_cleanup_after_exception(tmp_path):
    with pytest.raises(RuntimeError, match="controlled failure"):
        with TemporaryDirectory(dir=tmp_path) as name:
            owned = Path(name)
            (owned / "data.txt").write_text("ok", encoding="utf-8")
            raise RuntimeError("controlled failure")
    assert not owned.exists()


@pytest.fixture(scope="session")
def shared_input(tmp_path_factory):
    directory = tmp_path_factory.mktemp("shared_input")
    file = directory / "seed.txt"
    file.write_text("seed", encoding="utf-8")
    return file


@pytest.mark.parametrize("suffix", ["A", "B"])
def test_shared_input_copied_before_write(shared_input, tmp_path, suffix):
    copy = tmp_path / "copy.txt"
    copy.write_text(shared_input.read_text(encoding="utf-8") + suffix,
                    encoding="utf-8")
    assert copy.read_text(encoding="utf-8") == "seed" + suffix
    assert shared_input.read_text(encoding="utf-8") == "seed"
```

Run `python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_temporary.py`. Expected: 7 passed. Predict the count before execution: two cases for each parametrized function, three single cases. Each case writes under its own assigned path. The session-scoped input is shared only as immutable content by agreement; no code modifies it. Replacing the original seed instead of the copy would violate that agreement. If the temporary-directory cleanup fails (for example, an open handle on Windows), first close owned handles; do not suppress the error to manufacture a pass.

**Guided variation:** run only `test_cleanup_after_exception`; draw the nested `with` scopes. The inner context's exit method removes the owned directory during stack unwinding; the outer `pytest.raises` checks that the controlled exception was raised. This differs from pytest retaining its own base path. Then run the two parametrized file cases in reverse order using their collected node IDs. Expected: both pass. If pytest reports a collection error, use `--collect-only -q test_temporary.py` before changing code. Save command, counts, directory observations, and the explanation of why retained paths are not cleanup failures. Acceptance: all seven pass; missing file creates no output; both explicit cleanup checks pass; learner can explain shared input ownership and close/reopen behavior.

## 5. Monkeypatch from first principles

### 5.1 Bindings and reversible changes

Recall File 07: a name is a reference to an object. A test can temporarily replace an attribute with another object, so the code under test resolves the replacement when it executes. Monkeypatch is not a special Python syntax or a change to every reference in memory. The pytest fixture maintains information about changes it makes and undoes those changes at teardown. For an existing mapping entry it stores the prior value; for a new one it knows there was no prior entry. It also tracks selected directory and import-path changes. Restoration is limited to the operations it owns; it cannot undo arbitrary side effects produced by the patched function.

```text
before:  settings_probe.DEFAULTS['mode'] -> 'preview'
arrange: monkeypatch.setitem(..., 'mode', 'write')
act:     application looks up the mode -> 'write'
teardown: prior mapping entry -> 'preview'
```

The fixture is function scoped. Tests requesting it via different fixtures may share that same monkeypatch object during the test. Calling `.undo()` manually restores *all* changes recorded by that instance, so you might undo setup belonging to another fixture. Prefer `with monkeypatch.context() as patch:` for a narrower scope; the inner instance restores its own changes on context exit. Normal pytest teardown handles failures and exceptions, but hard process termination, OS crashes and external side effects are not covered.

### 5.2 API reference

| Operation | Meaning | Typical error / limitation |
|---|---|---|
| `monkeypatch.setattr(obj, 'name', value)` | replace existing attribute | default `raising=True` detects absent attribute; use correct lookup namespace |
| `monkeypatch.delattr(obj, 'name')` | temporarily delete attribute | default missing attribute raises `AttributeError` |
| `setattr(..., raising=False)` | permit creating new attribute | typos can create unused names; use only deliberately |
| `setitem(mapping, key, value)` | replace or add mapping entry | does not deep-copy nested contents |
| `delitem(mapping, key, raising=False)` | remove entry if present | default raises `KeyError` when absent |
| `setenv(name, value)` | assign string in process environment | use strings, synthetic names; no permanent OS configuration |
| `delenv(name, raising=False)` | remove environment key if present | default raises `KeyError` if absent |
| `chdir(path)` | set current working directory | all relative operations in process affected until restored |
| `syspath_prepend(path)` | insert import search location at front | does not unload already imported modules; advanced import manipulation not needed here |
| `context()` | create independent scoped patch manager | restores its own changes on exit |

`setenv` also accepts `prepend` to join a new string with an existing value using a separator (for example `os.pathsep` in a search-path variable). Do not modify actual PATH in this lab. Windows environment keys are case-insensitive under Python's `os.environ`; use a consistent uppercase synthetic name. A subprocess started while an environment value is patched can inherit it; restoring the parent does not change the already running child's environment. Do not use this fixture to change process state in tests running concurrently in the same interpreter. Later M19/M20 address concurrency and process isolation.

Compare `unittest.mock.patch` from File 07: both can replace a name, but monkeypatch does not create a `Mock` or call history for you. Pass a real callable, simple stub or mock as the replacement depending on the requirement. Avoid patching standard-library internals that pytest relies on (for example builtins `open`); prefer an application-owned seam. Where unavoidable, confine the patch to a small context and verify restoration. Do not disable the very logic you intend to test.

### 5.3 The shallow restoration trap

Suppose `options = {'limits': [10]}`. `monkeypatch.setitem(options, 'limits', [20])` records the old list reference and restores it later. But `options['limits'].append(30)` performed directly before any patch mutates the old list. The fixture has not recorded that mutation. Even if it restores the mapping entry, the original list contents remain changed. A shallow dictionary copy also shares nested values. Prefer a new fixture per test, immutable values or an explicitly designed deep copy when appropriate. Never assume teardown is a transaction on the whole interpreter.

## 6. G2 — guided reversible state experiment (intermediate)

**Problem:** a tiny configuration adapter reads a module dictionary and a process environment setting. Verify its live lookup, replacement, deletion and restoration, including exceptional exit. No real environment keys used by other applications; no actual network or permanent configuration. Use the §4.3 layout and environment. The application contract: `current_mode()` returns `M09_LAB_MODE` if present, otherwise `DEFAULTS['mode']`; an empty value is returned as-is in this small probe (the real report validates it later). `describe()` calls the local `label` binding. `DEFAULTS` contains only immutable strings initially.

<!-- lab-file: settings_probe.py -->
```python
import os

MODE_KEY = "M09_LAB_MODE"
DEFAULTS = {"mode": "preview"}


def current_mode():
    return os.environ.get(MODE_KEY, DEFAULTS["mode"])


def label(mode):
    return "mode=" + mode


def describe():
    return label(current_mode())
```

<!-- lab-file: test_monkeypatch.py -->
```python
import os
from pathlib import Path

import pytest

import settings_probe as probe


def test_env_value(monkeypatch):
    monkeypatch.setenv(probe.MODE_KEY, "write")
    assert probe.current_mode() == "write"


def test_env_missing(monkeypatch):
    monkeypatch.delenv(probe.MODE_KEY, raising=False)
    assert probe.current_mode() == "preview"


def test_env_empty_is_not_missing(monkeypatch):
    monkeypatch.setenv(probe.MODE_KEY, "")
    assert probe.current_mode() == ""


def test_mapping_replace_and_delete(monkeypatch):
    options = {"mode": "preview", "limit": 20}
    with monkeypatch.context() as patch:
        patch.setitem(options, "mode", "write")
        patch.setitem(options, "tag", "synthetic")
        patch.delitem(options, "limit")
        patch.delitem(options, "absent", raising=False)
        assert options == {"mode": "write", "tag": "synthetic"}
    assert options == {"mode": "preview", "limit": 20}


def test_attribute_lookup_and_restore(monkeypatch):
    monkeypatch.delenv(probe.MODE_KEY, raising=False)
    with monkeypatch.context() as patch:
        patch.setattr(probe, "label", lambda mode: "local:" + mode)
        assert probe.describe() == "local:preview"
    assert probe.describe() == "mode=preview"


def test_attribute_delete_and_create(monkeypatch):
    original = probe.label
    with monkeypatch.context() as patch:
        patch.delattr(probe, "label")
        assert not hasattr(probe, "label")
        patch.setattr(probe, "marker", "temporary", raising=False)
        assert probe.marker == "temporary"
    assert probe.label is original
    assert not hasattr(probe, "marker")


def test_wrong_attribute_is_detected(monkeypatch):
    with pytest.raises(AttributeError):
        monkeypatch.setattr(probe, "lable", lambda mode: mode)


def test_working_directory_and_restore(tmp_path, monkeypatch):
    previous = Path.cwd()
    (tmp_path / "sample.txt").write_text("local", encoding="utf-8")
    with monkeypatch.context() as patch:
        patch.chdir(tmp_path)
        assert Path.cwd() == tmp_path
        assert Path("sample.txt").read_text(encoding="utf-8") == "local"
    assert Path.cwd() == previous


def test_restores_after_context_failure(tmp_path, monkeypatch):
    key = probe.MODE_KEY
    previous_cwd = Path.cwd()
    previous = (key in os.environ, os.environ.get(key))
    with pytest.raises(RuntimeError, match="controlled failure"):
        with monkeypatch.context() as patch:
            patch.setenv(key, "write")
            patch.chdir(tmp_path)
            patch.setitem(probe.DEFAULTS, "mode", "write")
            raise RuntimeError("controlled failure")
    assert Path.cwd() == previous_cwd
    assert (key in os.environ, os.environ.get(key)) == previous
    assert probe.DEFAULTS == {"mode": "preview"}


def test_nested_context_restores_outer_patch(monkeypatch):
    monkeypatch.setenv(probe.MODE_KEY, "preview")
    with monkeypatch.context() as patch:
        patch.setenv(probe.MODE_KEY, "write")
        assert probe.current_mode() == "write"
    assert probe.current_mode() == "preview"


def test_nested_mutation_is_not_undone(monkeypatch):
    # A deliberately local specimen, not a mutation of application state.
    mapping = {"limits": [10]}
    with monkeypatch.context() as patch:
        patch.setitem(mapping, "extra", True)
        mapping["limits"].append(20)
    assert mapping == {"limits": [10, 20]}
```

Run `python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_monkeypatch.py`. Expected: 11 passed. Each test sets exactly the relevant starting condition; the missing-environment case never relies on the host lacking that key. `lambda mode: ...` is a callable stub. We patch `probe.label` because that is the name `describe` resolves. The wrong-attribute check fails if a typo is silently tolerated. The nested context restores the outer value, not the machine's default. The last test deliberately verifies the limitation on a local dictionary, not an actual state leak into a subsequent test.

Draw a table for before/during/after the `test_restores_after_context_failure` operations. The first two fields of `previous` distinguish missing from present, even when a present value is empty; no raw environment is printed. The test's expected result is the captured surrounding state (an independently observed baseline, not a call to the same configuration algorithm). The exception is intentional and narrow. Check the directory restoration and mapping equality rather than merely counting calls. For a new variation, predict the behavior if the original mode was already `write`, and repeat the missing and override tests in reverse order. Acceptance: 11 pass and the changed-order pair passes; explain why an untracked nested mutation is not reversed. If you cannot explain this, reread §5.3 before proceeding.

## 7. G3 — isolated local configuration and file integration (intermediate)

### 7.1 Problem and architecture

A data job validates a batch of integer quantities and produces a small report. In preview mode it returns the summary without a file; in write mode it creates one JSON report in a trusted job directory. The program is intentionally a small local component; it does not contact a provider or send real notifications. Earlier File 07's receipt service remains unchanged. Reuse its exact domain transformation so the new tests focus on environment and filesystem integration, not an unrelated validation algorithm.

```text
private job directory/config.json ----> config reader ----+
process environment (M09_LAB_MODE) ---> select mode ------+--> run_job(root, records)
records --------------------------------> real transform -+      |
                                                                   +--> report dict
                                                                   +--> root/report.json (write only)
```

Keep `root` explicit. `run_from_cwd` is a small legacy entry point to demonstrate the effect of relative configuration selection; it calls the same real implementation. The environment key is read at execution, not cached at import. This lets two independent tests control it. Config parsing and domain validation are real local collaborators, not mocked away.

### 7.2 Behavioral contract (lab-specific, not a universal precedence policy)

| ID | Requirement | Independent observation |
|---|---|---|
| R1 | `config.json` required, UTF-8 JSON object with exactly one field `mode` equal to `preview` or `write`; at most 4096 bytes | missing raises `FileNotFoundError`; malformed, invalid or oversized raises `ValueError` |
| R2 | Valid config always required even when env override is present; if key absent, use config; if present, validate its value and override | file preview/env write yields write; file write/env preview yields preview; empty env rejected |
| R3 | Batch must be a list with at most 20 entries; each quantity uses established 0..100 exact integer domain, no bool; input not mutated | `[{'quantity':0},{'quantity':7}]` yields count 2 and total 7; empty yields 0/0 |
| R4 | Preview creates no file; write creates one `report.json` with mode, count, total matching returned dict | inspect actual JSON and names inside directory |
| R5 | No overwrite: existing output in write mode causes `FileExistsError`; existing file stays intact | known sentinel content unchanged |
| R6 | All config and batch checks happen before output creation; a known invalid batch has no new file | observe output absence and unchanged input/config |
| R7 | `run_from_cwd(records)` selects `Path.cwd()` at call time; explicit-root API ignores cwd | two different directories have distinct configuration; sentinel stays unchanged |
| R8 | Optional caller `run_and_deliver` invokes supplied callback once with a copy after successful run, never on rejection | local recording callable sees the report; invalid batch gives no callback |

The file parser may propagate `OSError` subclasses for actual I/O failures. No retries or recovery guarantees beyond refusal of the listed invalid inputs and no overwrite of an existing output. A write error after exclusive creation may leave a partial file; safe replacement belongs to M18. Paths are trusted, absolute, learner-owned directory paths. No hostile symlinks, other writers or permission manipulation. The output names are fixed. The batch cap is for this lab; it does not limit memory already allocated by the caller. Text decoding and JSON parsing may allocate more than the raw length; the small byte limit is not a comprehensive resource-security control.

### 7.3 Independently calculate expected results

For quantities 0 and 7, count = 2; total = 0 + 7 = 7. An empty list has count 0 and sum 0. At the upper boundary 20 records each containing 100 give count 20 and total 2000. If the 21st record is present, the lab rejects the entire input before any write. The exact integer-type policy rejects `True` even though `bool` is a subclass of `int`. The environment override determines the mode, not the totals. A valid output must have the three named fields; do not accept `assert report` as an oracle. JSON key ordering is not a requirement; compare parsed objects.

## 8. Implement and execute the integrated lab

### 8.1 Reuse the core unchanged

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

### 8.2 Application implementation

<!-- lab-file: report_job.py -->
```python
import json
import os
from pathlib import Path

from quantity_transform import transform_batch

MODE_KEY = "M09_LAB_MODE"
MAX_CONFIG_BYTES = 4096
MAX_RECORDS = 20


def validate_mode(value):
    if value not in ("preview", "write"):
        raise ValueError("unsupported mode")
    return value


def load_mode(root):
    with (root / "config.json").open("rb") as handle:
        raw = handle.read(MAX_CONFIG_BYTES + 1)
    if len(raw) > MAX_CONFIG_BYTES:
        raise ValueError("config too large")
    try:
        data = json.loads(raw.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ValueError("invalid config encoding or JSON") from exc
    if not isinstance(data, dict) or set(data) != {"mode"}:
        raise ValueError("config must contain mode only")
    default = validate_mode(data["mode"])
    return validate_mode(os.environ.get(MODE_KEY, default))


def run_job(root, records):
    mode = load_mode(root)
    if not isinstance(records, list) or len(records) > MAX_RECORDS:
        raise ValueError("invalid batch size or type")
    clean = transform_batch(records)
    report = {"mode": mode, "count": len(clean),
              "total": sum(row["quantity"] for row in clean)}
    if mode == "write":
        with (root / "report.json").open("x", encoding="utf-8") as handle:
            json.dump(report, handle)
    return report


def run_from_cwd(records):
    return run_job(Path.cwd(), records)


def run_and_deliver(root, records, deliver):
    report = run_job(root, records)
    deliver(report.copy())
    return report
```

Walk through the execution for `root = tmp_path / 'job'`, file `{"mode":"preview"}`, env `write`, quantities 0 and 7. The binary read consumes no more than 4097 bytes; decode and parse after the file handle closes. The JSON object shape must match before mode selection; invalid file is never bypassed by an override. `os.environ.get` is called on every invocation. The real transformation returns new dictionaries and rejects invalid values. Only after all validation does exclusive creation happen; `json.dump` serializes the report to the text handle; context exit closes it. There is no stdout output contract. The job is single-threaded. The parser follows ordinary Python JSON decoding behavior (including last value for duplicate object keys); duplicate-key rejection is not a guarantee of this educational format. Config is synthetic, not arbitrary hostile JSON.

### 8.3 Test plan and implementation

Each test receives a fresh `job` fixture with a default preview file and an absent synthetic mode key. Tests override only the relevant setup. The fixture uses ordinary function scope; it does not delete or reset external files. A real file parser is essential to R1. R5 checks persisted contents, not a call to `open`. R6 checks the actual directory inventory and caller state. R7 compares two directories and intentionally changes cwd only via `monkeypatch`.

<!-- lab-file: test_report_job.py -->
```python
import json
from copy import deepcopy

import pytest

import report_job as job_module


def write_config(root, mode):
    (root / "config.json").write_text(
        json.dumps({"mode": mode}), encoding="utf-8")


@pytest.fixture
def job(tmp_path, monkeypatch):
    root = tmp_path / "job"
    root.mkdir()
    write_config(root, "preview")
    monkeypatch.delenv(job_module.MODE_KEY, raising=False)
    return root


def test_default_preview(job):
    records = [{"quantity": 0}, {"quantity": 7}]
    assert job_module.run_job(job, records) == {
        "mode": "preview", "count": 2, "total": 7}
    assert {p.name for p in job.iterdir()} == {"config.json"}


def test_config_write(job):
    write_config(job, "write")
    expected = {"mode": "write", "count": 2, "total": 7}
    assert job_module.run_job(job, [{"quantity": 0}, {"quantity": 7}]) == expected
    assert json.loads((job / "report.json").read_text(encoding="utf-8")) == expected
    assert {p.name for p in job.iterdir()} == {"config.json", "report.json"}


def test_env_override_to_write(job, monkeypatch):
    monkeypatch.setenv(job_module.MODE_KEY, "write")
    assert job_module.run_job(job, [{"quantity": 3}]) == {
        "mode": "write", "count": 1, "total": 3}
    assert json.loads((job / "report.json").read_text(encoding="utf-8")) == {
        "mode": "write", "count": 1, "total": 3}


def test_env_override_to_preview(job, monkeypatch):
    write_config(job, "write")
    monkeypatch.setenv(job_module.MODE_KEY, "preview")
    assert job_module.run_job(job, []) == {
        "mode": "preview", "count": 0, "total": 0}
    assert not (job / "report.json").exists()


@pytest.mark.parametrize("value", ["", "production"])
def test_invalid_env(job, monkeypatch, value):
    monkeypatch.setenv(job_module.MODE_KEY, value)
    with pytest.raises(ValueError, match="unsupported mode"):
        job_module.run_job(job, [])
    assert not (job / "report.json").exists()


def test_missing_config(job, monkeypatch):
    (job / "config.json").unlink()  # only the file created by this fixture
    monkeypatch.setenv(job_module.MODE_KEY, "write")
    with pytest.raises(FileNotFoundError):
        job_module.run_job(job, [])
    assert list(job.iterdir()) == []


@pytest.mark.parametrize("raw", [b"{", b"\xff", b"[]", b"{}",
                                 b'{"mode":"bad"}', b'{"mode":"preview","extra":1}'])
def test_invalid_config(job, raw):
    config = job / "config.json"
    config.write_bytes(raw)
    with pytest.raises(ValueError):
        job_module.run_job(job, [])
    assert config.read_bytes() == raw
    assert not (job / "report.json").exists()


def test_config_size_boundary(job):
    base = b'{"mode":"preview"}'
    config = job / "config.json"
    config.write_bytes(base + b" " * (4096 - len(base)))
    assert job_module.run_job(job, []) == {"mode": "preview", "count": 0, "total": 0}
    config.write_bytes(config.read_bytes() + b" ")
    with pytest.raises(ValueError, match="config too large"):
        job_module.run_job(job, [])
    assert not (job / "report.json").exists()


def test_invalid_file_not_bypassed_by_override(job, monkeypatch):
    write_config(job, "invalid")
    monkeypatch.setenv(job_module.MODE_KEY, "write")
    with pytest.raises(ValueError, match="unsupported mode"):
        job_module.run_job(job, [])
    assert not (job / "report.json").exists()


@pytest.mark.parametrize("records", [[{"quantity": -1}], [{"quantity": True}],
                                      [{"quantity": 101}], [{"quantity": "0"}],
                                      [{}], [{"quantity": 0}, {"quantity": None}],
                                      [None], {}, [{"quantity": 0}] * 21])
def test_invalid_batch_has_no_effect(job, records):
    write_config(job, "write")
    original = deepcopy(records)
    original_config = (job / "config.json").read_bytes()
    with pytest.raises(ValueError):
        job_module.run_job(job, records)
    assert records == original
    assert (job / "config.json").read_bytes() == original_config
    assert {p.name for p in job.iterdir()} == {"config.json"}


def test_max_batch(job):
    records = [{"quantity": 100} for _ in range(20)]
    assert job_module.run_job(job, records) == {
        "mode": "preview", "count": 20, "total": 2000}
    assert records == [{"quantity": 100}] * 20


def test_empty_write(job):
    write_config(job, "write")
    assert job_module.run_job(job, []) == {"mode": "write", "count": 0, "total": 0}
    assert json.loads((job / "report.json").read_text(encoding="utf-8")) == {
        "mode": "write", "count": 0, "total": 0}


def test_existing_report_is_not_overwritten(job):
    write_config(job, "write")
    output = job / "report.json"
    output.write_text("existing sentinel", encoding="utf-8")
    with pytest.raises(FileExistsError):
        job_module.run_job(job, [])
    assert output.read_text(encoding="utf-8") == "existing sentinel"


def test_cwd_and_explicit_root_are_distinct(job, tmp_path, monkeypatch):
    sibling = tmp_path / "other"
    sibling.mkdir()
    write_config(sibling, "write")
    sentinel = sibling / "keep.txt"
    sentinel.write_text("unchanged", encoding="utf-8")
    monkeypatch.chdir(sibling)
    assert job_module.run_job(job, []) == {"mode": "preview", "count": 0, "total": 0}
    assert not (sibling / "report.json").exists()
    assert job_module.run_from_cwd([{"quantity": 4}]) == {
        "mode": "write", "count": 1, "total": 4}
    assert json.loads((sibling / "report.json").read_text(encoding="utf-8")) == {
        "mode": "write", "count": 1, "total": 4}
    assert sentinel.read_text(encoding="utf-8") == "unchanged"
    assert {p.name for p in job.iterdir()} == {"config.json"}
    assert {p.name for p in sibling.iterdir()} == {"config.json", "report.json", "keep.txt"}
    assert {p.name for p in tmp_path.iterdir()} == {"job", "other"}


def test_local_fake_for_optional_caller(job):
    delivered = []
    result = job_module.run_and_deliver(job, [{"quantity": 9}], delivered.append)
    assert result == {"mode": "preview", "count": 1, "total": 9}
    assert delivered == [{"mode": "preview", "count": 1, "total": 9}]
    assert delivered[0] is not result
    with pytest.raises(ValueError):
        job_module.run_and_deliver(job, [{"quantity": -1}], delivered.append)
    assert delivered == [{"mode": "preview", "count": 1, "total": 9}]
    assert not (job / "report.json").exists()
```

The last case uses the list's `append` method as a local recording callable for the optional wrapper. The wrapper executes the real job before delivering a shallow copy of its scalar fields. This verifies both the returned record and the relevant interaction, including no further delivery after rejection; it does not verify actual network delivery. A callback failure after successful writing would not undo the file. No actual provider is required.

### 8.4 Run the tests and record evidence

```bash
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider --collect-only -q
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_report_job.py
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q
```

Predict **29 report tests** and **47 total cases** before running (7 + 11 + 29). Read the collection output; if counts differ, investigate rather than editing expectations. The tests use literals for expected mode, count and total. The size-boundary test uses JSON trailing spaces, not enormous files. Observe missing-file behavior and exclusive output creation. Compare both before/after input state and known directory entries. The observed filesystem evidence is limited to the declared test boundary: this code uses only fixed names below the explicit job root (or explicitly patched cwd), plus pytest's own infrastructure. The inventory checks and inspection of every write site support that conclusion for the exercised inputs; no global filesystem audit or hostile-code sandbox is implied.

Run the two configuration tests in both orders:

```bash
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_report_job.py::test_env_override_to_write test_report_job.py::test_default_preview
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_report_job.py::test_default_preview test_report_job.py::test_env_override_to_write
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_report_job.py::test_missing_config
```

Expected: 2 passed, 2 passed, 1 passed. Alternate order is evidence for those sequences, not proof that all permutations and concurrent execution are safe. For G3 acceptance, all baseline cases pass; both pair orders and missing case pass; output inventory and caller state checks succeed; you can explain why config and parsing are real, why the environment fixture is scoped, and where a partial file could remain after an I/O error.

## 9. G4 — controlled failure investigations (intermediate)

### 9.1 Reproduce an order-dependent failure before correcting it

A passing test when executed alone can hide a dependency on a previous test. To see that effect safely, use a **separate pytest invocation** and the following file, which is not named `test_*.py` and is not part of the ordinary baseline. This experiment deliberately leaks a synthetic process variable between two tests. The outer module fixture establishes a known baseline and restores the original surrounding value when the probe finishes. It is not a recommended pattern for normal tests. Do not copy it into production code.

<!-- lab-file: probe_leak.py -->
```python
import os

import pytest

import settings_probe as probe


@pytest.fixture(scope="module", autouse=True)
def controlled_start():
    with pytest.MonkeyPatch.context() as guard:
        guard.setenv(probe.MODE_KEY, "preview")
        yield


def test_change_mode():
    os.environ[probe.MODE_KEY] = "write"  # intentional defect
    assert probe.current_mode() == "write"


def test_expect_preview():
    assert probe.current_mode() == "preview"
```

Run these exact sequences separately. Do not add `-x` because the experiment needs subsequent observations.

```bash
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q probe_leak.py::test_expect_preview
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q probe_leak.py::test_change_mode probe_leak.py::test_expect_preview
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q probe_leak.py::test_expect_preview probe_leak.py::test_change_mode
```

Expected: 1 passed; then 1 passed and 1 failed at the comparison between `write` and `preview`; then 2 passed. The failed test is a symptom. Hypothesis: the first test changes environment state directly and never restores it before the second test starts. Test this hypothesis by changing only `test_change_mode` to the following function, keeping the other test and all expected results unchanged.

```python
def test_change_mode(monkeypatch):
    monkeypatch.setenv(probe.MODE_KEY, "write")
    assert probe.current_mode() == "write"
```

The inner function-scoped fixture restores the module fixture's value `preview` before the following test. Rerun both explicit pair orders; both should pass. The module guard later restores the value that existed before this probe started. Neither test should rely on a module guard for ordinary config tests: the real suite instead arranges each relevant condition itself. The guard here is only to make the leak demonstrable without altering the surrounding environment. Save both red and green evidence; restore the deliberately faulty probe if you want to reproduce it later, or remove that probe from your disposable lab. It must not be collected as part of the normal test suite.

### 9.2 Verify ordinary fixture teardown after a failing test

A context test with `pytest.raises` proves context exit on an exception, but not what the runner does when an entire test fails. The next probe verifies normal fixture finalization after an actual assertion failure. The observer and failing test are deliberately ordered to inspect restoration across that boundary; never use this dependency as a regular behavioral test pattern.

<!-- lab-file: probe_failure.py -->
```python
import os
from pathlib import Path

import pytest

import settings_probe as probe


@pytest.fixture(scope="module")
def surrounding_state():
    with pytest.MonkeyPatch.context() as guard:
        guard.setenv(probe.MODE_KEY, "preview")
        yield Path.cwd()


def test_intentional_failure(surrounding_state, tmp_path, monkeypatch):
    monkeypatch.setenv(probe.MODE_KEY, "write")
    monkeypatch.chdir(tmp_path)
    monkeypatch.setitem(probe.DEFAULTS, "mode", "write")
    monkeypatch.setattr(probe, "label", lambda mode: "patched:" + mode)
    assert probe.describe() == "patched:write"
    assert False, "intentional teardown probe"


def test_observe_restoration(surrounding_state):
    assert os.environ[probe.MODE_KEY] == "preview"
    assert Path.cwd() == surrounding_state
    assert probe.DEFAULTS == {"mode": "preview"}
    assert probe.describe() == "mode=preview"
```

```bash
python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q probe_failure.py::test_intentional_failure probe_failure.py::test_observe_restoration
```

Expected: 1 failed at the sentinel assertion and 1 passed. Confirm that the first failure is not a setup error. The observer must pass after that precise failure; if the observer fails, record the mismatched state. The nonzero exit status is intentional; do not use `|| true` to mask it. The observer is an experiment about the test runner, not an excuse to accept failing production tests. The probe changes no actual user configuration. If a process is forcibly terminated, pytest cannot guarantee its finalizers will execute; the OS disposes of the process state, but files or external effects may survive.

### 9.3 Challenge the integrated suite

Make one change at a time in a disposable copy of `report_job.py`. Keep tests unchanged. Run the specified target, inspect the exact failure, then restore the original code before trying the next change. All variants are bounded to synthetic inputs and private paths. If an experiment fails for an unexpected reason, investigate before treating it as evidence.

| ID | Change (one variant only) | Test expected to catch it | Intended observation |
|---|---|---|---|
| P1 | in `load_mode`, replace final return with `return default` | `test_env_override_to_write` | actual preview, expected write |
| P2 | in `run_job`, replace output mode `"x"` with `"w"` | `test_existing_report_is_not_overwritten` | expected `FileExistsError` absent; private sentinel overwritten |
| P3 | in `run_job`, replace `mode = load_mode(root)` with `mode = load_mode(Path.cwd())` | `test_cwd_and_explicit_root_are_distinct` | actual write, expected preview; only sibling is written |
| P4 | in `run_from_cwd`, replace body with `return run_job(Path.cwd().parent / "job", records)` | `test_cwd_and_explicit_root_are_distinct` | actual preview, expected write; both paths inside private test fixture |

For example, invoke `python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q test_report_job.py::test_existing_report_is_not_overwritten` only for P2. Do not test P3 or P4 by invoking the mutated code with arbitrary cwd or outside the named test case. These variants are small counterexamples to claims that a suite verifies configuration precedence, path selection or no-overwrite behavior. They are not a formal mutation score. After all four variants, restore and rerun the baseline suite. Record both code differences and original test counts; do not modify an oracle to get green.

### 9.4 Resource cleanup when fixture setup itself fails

A yield fixture normally executes its post-yield body during teardown. If setup raises *before* yield, statements after yield do not execute. Already-established fixtures can still be finalized. Prefer ownership-scoped contexts around acquisition so they cover the setup as well as the test. Here is an additional executable demonstration, independent of the baseline. Save as `probe_setup.py` only if doing this exercise (it is a local exercise file, not a curriculum entry).

<!-- lab-file: probe_setup.py -->
```python
from pathlib import Path
from tempfile import TemporaryDirectory

import pytest


@pytest.fixture
def owned_setup(tmp_path):
    with TemporaryDirectory(dir=tmp_path) as name:
        directory = Path(name)
        (directory / "seed.txt").write_text("tiny", encoding="utf-8")
        raise RuntimeError("setup stopped before yield")
        yield directory  # unreachable in this intentionally failing example


def test_setup_error(owned_setup):
    pytest.fail("test body must not run")


def test_owned_setup_cleanup(tmp_path):
    # Use a direct context to verify the same acquisition and failure pattern.
    with pytest.raises(RuntimeError, match="setup stopped before yield"):
        with TemporaryDirectory(dir=tmp_path) as name:
            owned = Path(name)
            (owned / "seed.txt").write_text("tiny", encoding="utf-8")
            raise RuntimeError("setup stopped before yield")
    assert list(tmp_path.iterdir()) == []
```

Run `python -m pytest --disable-plugin-autoload -o addopts='' -p no:cacheprovider -q probe_setup.py`. Expected 1 passed, 1 error. The second test demonstrates the context's cleanup pattern; it is not a direct observation of the first fixture's directory. For direct observation use `--basetemp` with a new dedicated disposable child path (e.g. `--basetemp=.scratch-setup-probe` created only for this exercise), then inspect the retained `test_setup_error...` directory after the run: the owned subdirectory should be absent. Remove only that dedicated scratch directory after inspection. Never point the option at the practice root. A setup error is not a failed assertion in the application; distinguish these in evidence. In normal code avoid intentionally unreachable yield; this specimen exists solely to demonstrate the exceptional path. If a fixture needs several independent resources, scope each acquisition or use separate fixtures so one failing acquisition does not leak earlier ones.

## 10. Engineering reasoning, limitations and troubleshooting

### 10.1 Choosing the boundary

| Situation | Preferred first design | Trade-off |
|---|---|---|
| Pure data rule | fresh Python values; no monkeypatch | fastest, no evidence of file parsing |
| File format or encoding | real small temporary file | actual local I/O, slightly more setup |
| Optional environment override | set and delete the one synthetic key | exercises real lookup, affects process until restore |
| Legacy relative-path entry point | `chdir` scoped to temporary path | verifies legacy behavior; explicit path API simpler |
| Local config read repeatedly | pass validated settings or read at call time when dynamic behavior required | avoid accidental import-time caching; intentional startup snapshot is a different contract |
| External notification | inject recording callable or controlled failure | no real network evidence; add an approved integration elsewhere |
| Destructive/hostile/untrusted code | separate restricted execution environment | fixtures alone are not security controls |

A test can pass because its fixture repairs a bad dependency inadvertently. Example: a fixture pre-creates the output file that the application is supposed to create. Check initial absence and final contents. A mock can make missing file tests meaningless if it returns the same valid dictionary no matter what file path was requested. Keep real file I/O for the filesystem contract and use a stub only for a separately justified boundary. An explicit path is a smaller dependency than changing the cwd of a whole process.

### 10.2 Complexity, resource and cost reasoning

For a config of B bytes and a valid batch of N simple records, reading/decoding/parsing the flat config takes work proportional to B, and transforming and summing take work proportional to N under the small fixed-field assumptions of the lab. The transformed list requires O(N) extra storage; input and parser working memory add O(B) for these simple objects. With the lab caps, B ≤ 4096 and N ≤ 20 for accepted inputs. The extra byte read detects an oversized file. The output contains three scalar fields, so it remains small for these bounded inputs. This is analytical reasoning, not an empirical speed or memory benchmark. It does not characterize hostile deeply nested JSON, arbitrary subclasses or expensive external operations.

Creating a separate directory per case costs metadata operations and extra storage but buys simpler ownership and diagnosis. Sharing a read-only synthetic seed can reduce setup costs if generation is expensive; copying it costs bytes and time proportional to the fixture size. For tiny inputs, favor independent data over optimizing fixture generation prematurely. The default retention of a few runs can consume disk if tests create large files. Choose small fixtures, monitor the size of artifacts and use dedicated scratch space. Parallel workers add independent process and directory ownership concerns; don't use shared mutable session fixtures as a shortcut. No paid service or GPU is needed here.

### 10.3 Troubleshooting guide

| Symptom | Investigate | Corrective action |
|---|---|---|
| `fixture 'tmp_path' not found` | interpreter, pytest collection, fixture spelling | run `python -m pytest --version`; check collected test and fixture name |
| `ScopeMismatch` | session fixture requesting function fixture | use `tmp_path_factory` for session data or make dependent fixture function scoped |
| `FileNotFoundError` despite setup | absolute path, cwd, setup order, filename | inspect safe relative names and test root; fix path rather than search personal directories |
| Test only passes on your machine | inherited environment, project config, installed plugins | establish missing/present cases explicitly; run with approved versions in clean dedicated environment |
| Attribute patch appears ignored | consumer binding, cached value, import-time evaluation | patch lookup namespace or inject dependency; test live behavior, not object identity alone |
| `KeyError` from `delenv` or `delitem` | key already missing | use `raising=False` only when absence is legitimate |
| Permission / cleanup error | open file handle, cwd still inside folder, permissions | close handles, restore cwd, remove only owned files; never suppress a real error |
| Temporary directory still exists | pytest retention vs owned cleanup | inspect retention settings; use explicit `TemporaryDirectory` for bounded lifetime |
| One test passes alone but not after another | process-global state, shared fixtures, external store | reduce to ordered pair; compare before/after, repair ownership and run both orders |
| Wrong exit result | collection error, no tests, failed assertion, teardown error | inspect output and exit status; do not relabel failure as pass |

When debugging, begin with a precise failing test ID and its expected value. Record the environment version and only the synthetic key's presence/value, not the whole environment. Reproduce the smallest pair or single case. Identify which state owner changed what, form a hypothesis, change one line and rerun. The symptom may be a missing file; the cause may be a leaked cwd. Fix the cause rather than catching `FileNotFoundError` indiscriminately. Run the relevant tests plus the normal suite after restoring source. If a teardown assertion fails, preserve it as evidence instead of disabling teardown.

### 10.4 Safety and residual risks

Use only private directories, fixed names and synthetic data. No arbitrary deletion, no modification of real user settings, no environment dump, no real secrets, no external calls, no symlink experiments. Do not set `HOME`, `PATH`, credential keys or system configuration in this beginner lab. Do not patch `open`, global import mechanisms or pytest internals across an entire suite. Prefer real standard library operations and narrow application-level patches. Filesystem isolation here is a design convention supported by path-specific tests and code review; it does not contain malicious code. OS permission, namespace and network isolation are separate engineering mechanisms. Do not infer crash durability or safe concurrent writes from successful exclusive creation. A hard kill can leave files behind. For a real production system use a separately approved resource boundary, operational cleanup policy and security review (M17–18, DevOps and SRE disciplines).

## 11. Real-world applications and AI-assisted verification

| Discipline | Example | Evidence boundary and remaining work |
|---|---|---|
| Software engineering | library loads a TOML configuration | real local file parsing, missing and invalid config; compatibility across OSs later |
| Backend engineering | service reads startup options | controlled env values, defaults and rejection; real service startup integration separately |
| Data engineering | CSV or JSON batch transformation | temporary dataset, output inventory, no overwrite, malformed input rejection |
| DevOps/SRE | configuration preflight checks | predictable isolated tests; hosted pipeline and real permissions remain separate |
| ML engineering | feature pipeline writes a local feature report | real preprocessor, fixed synthetic values, no shared cache pollution; model accuracy separate |
| MLOps | artifact loader consumes a local manifest | verify schema and file paths using synthetic assets; artifact integrity and deployment tests later |
| Generative AI | agent tool reads local settings | fake provider or tool callback, exact state transitions; prompt behavior and safety evaluations later |
| AI infrastructure | job config chooses model-cache location | private test cache, no actual GPU or service call; concurrency and quota controls later |

When using AI-generated code, first write the contract and oracle yourself. Ask the AI to identify state sources only after your independent attempt. Reject code that writes to fixed absolute paths, modifies real environment variables, deletes arbitrary directories, patches the system under test or relies on test order. Read every proposed `setattr` target and confirm where the application looks up that name. Check that tests compare actual outputs and state rather than just mock calls. Review changes to fixture scope, `skip`, `xfail`, expected values, test collection and cleanup. Preserve a failing regression and the unchanged oracle. A reported green run is not evidence unless you run it in your own environment and inspect the collected tests. Keep a separate holdout test not supplied to the code generator; explain each change without AI. Never paste real config, tokens or environment dumps into an AI system.

## 12. Independent practice — no complete solutions provided

Complete these after the guided tasks. Use a new disposable learner-created directory for each task, Python 3.13 and pinned pytest, the runner from §4.3, synthetic files only. These are educational specifications, not extra curriculum files. Write an oracle before implementation, then implement independently, run, challenge with one controlled defect, restore, rerun in both orders where relevant. Keep a record of actual output and exit codes. If you need help, start with the first hint and proceed one at a time. No AI during initial implementation or assessment. Do not expand the interfaces into an external service. None of the following tasks requires a GPU, cloud account, privileged operations or network requests.

### I1 — Independent note loader (beginner)

**Purpose:** practice `tmp_path`, real text I/O, boundary cases and resource ownership. **Prerequisites:** G1, M07 text encoding, File 08 exceptions. **Layout:** `notes.py`, `test_notes.py` in your own temporary practice root. Implement `load_note(root)` returning the UTF-8 contents of the fixed file `note.txt` with leading/trailing whitespace removed. Trusted root, regular file, no symlinks. Maximum raw input 64 bytes; reject oversized or invalid UTF-8 with `ValueError`, missing file with `FileNotFoundError`; no writes. Empty or whitespace-only contents return `""`. Use explicit encoding and close on all paths. Test only small synthetic files.

| Input | Expected |
|---|---|
| `b" hello \n"` | `"hello"` |
| zero bytes | `""` |
| 64 ASCII `a` bytes | 64-character string |
| 65 ASCII `a` bytes | `ValueError` |
| `b"\xff"` | `ValueError` |
| absent file | `FileNotFoundError` |

**Implementation guidance:** define the path seam; decide how to bound the read; distinguish decode error from missing-file error; create independent test cases and compare original file bytes after calls. **Hints:** (1) a path isn't a file; (2) reading limit+1 detects a larger input; (3) catch only the decode exception you intend to translate. **Failure drill:** introduce a defect that returns an empty string on missing file; demonstrate the specific test rejects it and restore. **Acceptance:** six specified cases pass independently and as a suite, no new files inside root, unchanged original bytes, same observations in reversed order for normal/missing cases; submit test inventory, commands and a short resource-lifetime explanation. No solution supplied.

### I2 — Reversible configuration map (intermediate)

**Purpose:** practice environment, dictionary and attribute patches with meaningful behavior; avoid global mutation leakage. **Prerequisites:** G2 and File 07. **Layout:** `preferences.py`, `test_preferences.py`, optional explicitly selected `probe_preferences.py` in an isolated root. Implement `get_limit()` using module-level `DEFAULTS = {"limit": "5"}`, an environment key `M09_INDEPENDENT_LIMIT`, and a module-local parsing function `parse_limit(raw)`; permitted raw strings are exactly `"0"` through `"9"`. Return an integer. Env overrides dictionary when present; missing key uses dictionary; if both absent, raise `ValueError`; empty, malformed, out-of-range values raise `ValueError`. Do not modify the actual global mapping inside the application. Do not change other env keys.

**Examples:** absent key/default `"5"` → 5; env `"0"` → 0; dictionary patched to `"7"` with env absent → 7; env `""`, `"10"`, `" 5"` → rejection; missing dictionary key with env absent → rejection. Env `"2"` with missing dictionary key → 2. Test a patch of `parse_limit` with a local callable that records raw value and delegates to a saved real function; confirm actual value and call argument. Use a nested context to test restoration, and test a deliberately raised exception inside the context. Test both deletion and replacement of mapping keys. **Hints:** (1) avoid eager default lookup when key may be absent; (2) membership distinguishes missing from empty; (3) patch the name that is used, and store the original callable before patching. **Failure drill:** in an isolated probe deliberately leak a synthetic env value across two calls, then correct with a scoped patch. **Acceptance:** all stated cases, actual parser outcome, restoration to original presence/value, no untracked global mutation, explicit pair order evidence, no personal environment data. Record why using a function argument could simplify the design. No full solution supplied.

### I3 — Shared fixture contamination investigation (intermediate)

**Purpose:** learn mutable-state ownership and isolation across fixtures. **Prerequisites:** G1–G4, basic lists/dicts. **Layout:** `test_state.py` and `probe_state.py` (explicit run only) in a disposable root. Given synthetic template `{"rows": [{"quantity": 0}]}`, write a function `append_record(batch, quantity)` that returns a new nested structure preserving the original. Contract: quantity exact int 0..100, invalid raises `ValueError`; valid input appends one row in the returned data, never changes original even if the result is subsequently mutated. Demonstrate an intentionally shared mutable fixture with a mutation leak in the probe; reproduce with two selected node IDs in both orders. Correct the ordinary suite by owning fresh input per case and ensuring the implementation meets the non-aliasing contract. A shallow top-level copy is insufficient for nested rows.

**Examples:** append 8 → returned rows 0,8; original still only 0. Mutate returned first row to 9 → original still 0. Invalid `True`, -1 or 101 → error and original unchanged. **Hints:** (1) draw a graph of list/dict references; (2) distinguish leaking fixture from function mutation; (3) change one cause at a time and test separately. **Constraints:** max ten rows, no external state, no large recursive objects. **Acceptance:** demonstrate the expected leak without permanently contaminating the baseline, provide red/green output, test nested ownership and invalid values, both pair orders pass in corrected suite. Submit diagrams, minimal diff, tests and explanation of why monkeypatch alone cannot reverse the nested mutation.

### P1 — Independent Feature Report Workspace (integrated mini-project)

**Purpose:** combine isolated configuration, temporary resources, real local file testing and controlled callback failure to prepare for the module capstone. **Prerequisites:** Files 01–09 studied so far, especially G3/G4 and File 07. **Suggested layout:** learner-created `feature_report.py`, `test_feature_report.py`, optional `probe_feature.py`, notes within the disposable lab; these are not additions to the roadmap. **Timebox:** 60–120 minutes initially, then remediate. Do not reuse the guided implementation unchanged; implement from the new contract.

**Contract:** `build_report(root, rows, deliver)` reads a required UTF-8 `settings.json` with exactly `{"minimum": 2}` (minimum may be any exact integer 0..10); size ≤1024 bytes. Environment key `M09_FEATURE_MINIMUM` optionally overrides with canonical decimal strings `"0"` to `"10"`; invalid or empty overrides rejected; invalid file still rejected even with a valid override. Rows are a list of ≤10 dictionaries each containing `score` as an exact int 0..10 (additional record fields ignored). Preserve caller data. Return `{"accepted": count, "total": sum}` of scores ≥ minimum; equality included. Create a new `features.json` in root after validation, never overwrite existing output. Call the supplied local callback once with a copy of the report after successful file write; no callback on validation or file-creation failure. If callback raises a controlled `RuntimeError`, propagate it and leave the already created output intact; do not retry. Missing settings propagates `FileNotFoundError`; invalid config/rows `ValueError`; existing output `FileExistsError`. No atomicity or crash recovery guarantees. Trusted absolute private root; no symlinks; no real data or external delivery.

| Input | Independently calculated expected behavior |
|---|---|
| min 2; scores 0,2,5 | accepted 2, total 7; one report and one local callback |
| min 10; scores 9,10 | accepted 1, total 10 |
| min 0; empty rows | accepted 0, total 0 |
| min 2, env `"5"`; scores 2,5 | accepted 1, total 5 |
| invalid last score `True` | reject entire batch, no file/callback, unchanged input |
| existing output `sentinel` | refuse overwrite, original remains, no callback |
| callback raises after successful write | error propagates; file contains correct report; no second attempt |

**Implementation sequence:** design test plan and state inventory, implement parser and pure selection, wire exclusive write and injection seam, test real local files and a local recorder, introduce a deliberate boundary defect, verify a failing test and restore, run all cases with two orders and a changed starting environment. **Graduated hints:** use fixed path components, distinguish missing env vs empty, validate entire batch before effects, copy the scalar report for the callback, use a fresh fixture for each case. Avoid giving tests a callback that performs network I/O; use a callable raising a controlled error.

**Acceptance IDs:** A1 all normal and boundary cases including 10 accepted, 11 rejected; A2 wrong-type and malformed data rejected (including non-dict and bool score), missing settings and invalid override detected, exact file-size boundary 1024/1025 tested; A3 invalid batch and missing config produce no new output/callback; A4 existing file preserved; A5 failure after successful file creation documented and observed; A6 scoped environment, cwd (if a wrapper is added), file inventory and unchanged caller state verified; A7 both selected pair orders pass and one deliberate defect fails for intended reason before restoration; A8 fresh synthetic directory per test, no writes outside declared root by reviewed write sites and observed local inventory, resource cleanup policy; A9 independent explanation of each assertion and one unseen requirement change (e.g. maximum batch changes to 8). Test results, not merely a screenshot of a green run, are required.

**Deliverables:** your independent implementation, tests, environment/version record, contract and risk-based test plan, expected versus actual observations, failing and restored transcript, source/test diff, resource-ownership map and explanation of limitations. Do not submit real credentials or personal files. No implementation or complete tests supplied for this project. If an OS or dependency prevents verification, mark the affected acceptance item blocked and record the remediation; do not fake it.

## 13. Knowledge assessment — answer independently before consulting the lesson

1. Define test isolation and explain how it differs from determinism and security sandboxing.
2. A test creates `Path('data.json')` and changes cwd before writing. Where does the file go and why?
3. Explain why `tmp_path` returning a directory per test does not mean immediate deletion after each test.
4. When would you choose `tmp_path_factory` instead of `tmp_path`? What must not be shared?
5. Compare `TemporaryDirectory`, `TemporaryFile` and `NamedTemporaryFile` for testing a parser that needs a pathname.
6. Why must `--basetemp` never target an important directory?
7. Explain what `setenv` and `delenv(..., raising=False)` establish and what is restored when an original key was absent or present.
8. Compare `setattr` and `setitem`; describe the risk of `raising=False` with an attribute typo.
9. A module directly imports a function from another module. Which name do you patch, and why?
10. Explain why restoring a mapping entry cannot generally undo arbitrary mutations of the object it refers to.
11. Why is modifying cwd or environment in concurrent threads risky even if pytest eventually undoes changes?
12. Explain how a context manager around fixture acquisition protects resources when setup fails before yield.
13. Given a test that passes alone and fails after another, describe a minimal evidence-based investigation and what two order runs do and do not establish.
14. Why does a real temporary file test give evidence that a stubbed parser cannot give? What remains unverified?
15. Given an AI-generated suite that writes to `report.json` in the repository root and patches out the loader, explain which claims are unsupported and how you would repair the test boundaries.

For each response, use an example or counterexample rather than definitions alone. For 7, 10, 12 and 13 draw a before/during/after state sequence. No answer key is provided here because these are independent assessments.

## 14. Mastery verification and evidence documentation

### 14.1 Evidence packet (learner to complete)

Use the approved shared completion, exercise, test-plan and safety templates when available; otherwise the following local record provides the minimum evidence for this lesson, not a replacement for stage governance.

| Field | Learner record |
|---|---|
| Environment | OS, interpreter, Python version, pytest version, approved dependency source/lock, relevant non-secret config |
| Lab scope | private workspace, allowed file names, synthetic input, resource bounds |
| Test inventory | test IDs, requirement IDs, test level, expected values and reason for oracle |
| Before/after state | synthetic key presence, safe cwd labels, directory names, fixture ownership |
| Execution | exact command, timestamp, exit status, collected/passed/failed/error counts, relevant sanitized diagnostic |
| Negative control | original test, changed line, intended failure, actual failure, restoration and full rerun |
| Resource cleanup | handle lifetime, temporary context cleanup, pytest retention and final disposal |
| Independent work | I1–I3 and P1 deliverables, unseen variation and explanation |
| Limitations | unexecuted platforms, untested failure modes, residual risks, next remediation |

Separate expected outputs from observed ones. Save concise text logs rather than screenshots alone. Do not include entire environment dumps, personal path details or secrets. If you accidentally collect sensitive information, don't share it; follow your organization's incident and credential handling policy. A passing test run is evidence for the exercised conditions only. A deliberate failure should be labeled as such. Test counts should not include probes in the baseline total. Record file versions or hashes before and after changing a deliberate defect if possible; this establishes that tests were not weakened, not that the code is universally correct.

### 14.2 Proposed lesson gate

- [ ] I can identify every relevant state source in G3 and state who owns its restoration.
- [ ] G1 and G2 pass; I can explain actual vs retained temporary resources, context cleanup and shallow restoration.
- [ ] G3 baseline passes, both explicit pair orders and missing-file case pass, real file effects match the contract.
- [ ] G4 leak and teardown probes have the expected results, and deliberate application defects are detected; original source and tests restored.
- [ ] I completed I1–I3 and P1 independently, preserved test oracles and can explain all important code changes without AI.
- [ ] I answered at least 12/15 assessment questions with sound reasoning, including questions 3, 6, 7, 10, 11, 12, 13 and 15 correctly; incorrect answers have a recorded remediation and fresh attempt.
- [ ] I can solve one new isolation problem, e.g. changing a config fallback and proving no state leak, without copying a prior solution.
- [ ] I have recorded actual outputs, limitations and cleanup; no unauthorized operations or undisclosed state changes occurred.

This proposed lesson gate is subordinate to the module completion gate and the approved stage standards. If a required critical check fails, mark NEEDS REWORK; if the environment or an approved template prevents verification, mark BLOCKED. Do not claim mastery from reading the lesson or copying the demonstrations. Repeat the relevant concept, implement a changed case independently, verify and update evidence. Formal assessment of the learner is separate from author verification of the teaching examples.

## 15. Summary and subsequent learning progression

- Isolation is control of relevant state and ownership, not a universal sandbox.
- Real temporary files support meaningful local integration tests. `tmp_path` supplies separate directories; retention is distinct from explicit cleanup.
- `monkeypatch` restores tracked changes under ordinary teardown. Direct mutations, external writes and hard termination require separate reasoning.
- Use explicit dependency injection first when suitable. Patch a real lookup boundary when ambient configuration is part of the contract.
- Exercise missing, present, empty, invalid and exceptional conditions without depending on inherited settings or test order.
- Verify actual file contents and inventory, not only a call count. Use a controlled local fake for external behavior, not a real service.
- Reproduce failures, inspect their causes, change one thing and rerun. Keep all original oracles and document residual risks.

SC03 is complete in topic coverage when this lesson and File 07 have been studied and their mastery checks passed. The next scheduled topic is `10-regression-test-first-bug-fixing-and-basic-ci-checks.md` in `SC04-Regression-First-Fixing-and-CI-Checks/`. It connects the failing-test evidence, focused correction, restored suite and independent verification into a repeatable engineering workflow. Do not advance merely because the files exist; close outstanding prerequisite and review requirements first.
