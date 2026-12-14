# Advanced pytest architecture: plugins, hooks and `conftest.py`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC02-Pytest-Architecture-Snapshots-and-Isolation/`  
**File:** `03-pytest-plugins-hooks-and-conftest-architecture.md`  
**Design position:** Category 55/69; module 03/17.  
**Instructional baseline:** Python 3.13, pytest 9.0.2, Pluggy 1.6.0.  
**Suggested study time:** 4–6 hours, excluding prerequisite remediation.  
**Previous:** [02-mutation-testing.md](../SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md) · **Next:** [04-snapshot-and-golden-file-testing.md](04-snapshot-and-golden-file-testing.md)

## 1. Purpose, prerequisites and outcomes

A team can write excellent individual tests and still have an unreliable test system. A developer may run only a subset of required tests without realizing it. A session-scoped fixture may leak state across tests. A newly installed plugin can alter collection. A report may display a green result even though a required boundary case was never executed. The architecture of the test suite is therefore itself an engineering responsibility.

In the preceding lessons you learned that coverage measures execution and mutation testing probes test sensitivity. Both depend on the integrity of the test runner: you must know which implementation, tests, data, configuration and extensions actually participated in a run. This lesson teaches how to design that foundation. It does not replace Module 09's fundamental testing skills or teach advanced snapshot, concurrency, fuzzing, runtime matrix or hosted CI workflows prematurely.

After completing this lesson you should be able to:

1. Organize a test tree by responsibility and explain discovery, collection and execution separately.
2. Predict fixture availability, overrides, lifetime, dependency order and cleanup in nested directories.
3. Separate ordinary Python helpers, fixtures, configuration, local hooks and reusable plugins.
4. Explain pytest's extension architecture and use a small, read-only reporting plugin with documented hooks.
5. Register and select markers safely, interpret selected versus executed tests and examine reports.
6. Verify plugin loading, detect accidental test removal with an independently maintained inventory and demonstrate that the gate rejects a missing required case.
7. Diagnose collection, fixture, plugin and behavioral failures with bounded reproductions and independently defend your design.

### 1.1 Readiness diagnostic

| Prerequisite | Check yourself without AI | Remediation |
|---|---|---|
| M08 modules, environments, project layout | Explain which interpreter imports a package when you use `python -m pytest`. | Revisit imports, venv and package installation. |
| M09.02 pytest fixtures and parametrization | Write two cases for a function, then supply input through a fixture. | Revisit fixture name resolution and test discovery. |
| M09.03/04/08/09 | Write an independent expected value, a rejection test and a `tmp_path` test. | Revise AAA, boundaries, exception contracts and monkeypatch. |
| M09.10 | Explain how an intentional failed assertion proves a test is sensitive to a defect. | Perform a red/green regression and record the exit status. |
| M11/M16 | Distinguish an application dependency from a test helper; explain explicit interfaces. | Revisit dependency injection and boundaries. |
| M17/M18 | Explain why installed packages and test data are trust boundaries; identify resource ownership. | Revisit supply-chain controls and cleanup. |
| M20.01–02 | Explain why all lines executed and all selected mutants killed do not establish full correctness. | Repeat the weak-oracle experiments. |

The broader Module 20 prerequisites include M19 and a preview of runtime compatibility from M24; no concurrency implementation is needed here. If the checks above fail, remediate the particular dependency before proceeding. The lesson's delivery is not evidence that you have passed any prerequisite.

**Learning sequence:** conceptual model → trace a collection → reason about fixture dependencies → run an ordinary suite → add a reporter → challenge the selection gate → independent engineering exercises → mastery defence.

## 2. First principles: architecture of a test suite

Consider a credit-policy library shared by a batch-processing application and a CLI. Unit tests verify the threshold calculation, integration tests exercise real local file parsing, and an eventual end-to-end test drives the installed CLI. All three need a few common assumptions but should not share mutable transaction state. A small program may need only two test files and one `conftest.py`. Adding a plugin or a framework is not automatically an improvement.

| Term | Meaning in this lesson |
|---|---|
| Test runner | The process that discovers, selects, executes and reports tests. |
| Collection | Constructing test items from files, functions, methods and parameter combinations. |
| Node ID | A runner identifier such as `tests/unit/test_policy.py::test_classify[exact]`. Parameter IDs identify separate cases. |
| Fixture | A named provider of test data or resources with a controlled lifecycle. |
| Scope | The lifetime/caching boundary of a fixture instance, not the set of tests that can see it. |
| Visibility | Whether a test can resolve a fixture definition from its location and loaded plugins. |
| Plugin | Code registered with pytest to provide hooks, fixtures, options or other extensions. |
| Hook specification | The host's declaration of an extension point, including supported arguments and result semantics. |
| Hook implementation | Code a plugin supplies for a hook specification. |
| Marker | Metadata attached to a test item, often used for classification or selection. |
| Oracle | The independently justified expected behavior a test checks. |

A test architecture must protect the oracle, not just centralize code. The production policy must not import pytest, test fixtures or the reporter. Tests import the public policy; the test runner coordinates the tests and extensions.

```text
                        pytest / Pluggy
                    /          |         \
          config + plugins   collection  reports
                    |          |            |
                    +---- fixture engine ---+
                              |
                     test item + oracle
                              |
                     public application API
                              |
                     local, synthetic resources
```

A useful default organization is `tests/unit/`, `tests/integration/`, and later `tests/e2e/` if required. Classify tests by actual scope, not folder labels alone. A function that reads a real local file and invokes the policy is integration in this lab; mocking the parser would test something different. Avoid a separate folder for every trivial function, unnecessary abstraction, and an all-powerful central fixture module. Use explicit parameters for resources, immutable shared data, and focused fixtures with clear teardown.

### 2.1 Choose the smallest suitable mechanism

| Requirement | First choice | Escalation when justified |
|---|---|---|
| Pure helper to build synthetic records | Ordinary function in an importable helper module | Fixture if lifecycle or injection is needed |
| Temporary file per test | `tmp_path` and a fixture | No plugin needed |
| Register test categories | Configuration `markers` | `pytest_configure` for an extension-owned marker |
| Run one set of tests | Node IDs, `-m`, `-k` | Collection hook only for a real policy not expressible in configuration |
| Common setup within a test subtree | Local `conftest.py` | Shared plugin when multiple independent suites need it |
| JUnit XML result | Built-in `--junitxml` | Custom reporter for an additional, justified integration |
| Cross-cutting runner extension | Documented hook | Packaged plugin with tests and compatibility policy |

A fixture is not a general dependency injection container for production code. A marker is not a test dependency. A hook is not an ordinary helper you call whenever convenient. Start with the smallest mechanism and write down the reason before escalating.

## 3. Discovery, collection and the execution lifecycle

### 3.1 From a directory to test items

In a standard Python suite pytest recognizes files such as `test_policy.py` and `policy_test.py`, test functions with `test_` prefixes, and methods named `test_...` in suitable `Test...` classes without custom constructors. Configuration and plugins can alter these conventions. Parametrization can expand one function into several independently reportable items. A file can be importable and still contribute no test items. A successful import is not a test pass.

With no explicit path, `testpaths` can set the search roots when running from the selected project root. Passing a path or node ID narrows the selection. `rootdir` is used for configuration and node IDs; it is not an automatic guarantee of the application import path. `python -m pytest` adds the current directory to Python's import path under ordinary invocation. In a real `src/` package, install the reviewed package in the intended environment, then verify its import location. Do not solve an import error by appending arbitrary directories to `sys.path`. Unique test module filenames or an appropriate package/import mode reduce collisions; `--import-mode=importlib` has different import consequences and does not automatically make arbitrary helper files importable.

Discovery and selection are not the same operation. The runner identifies collectors and items, then may deselect items using markers, keywords or plugin logic. Skip and xfail normally represent outcomes for collected items, not necessarily absence from collection. Import errors during collection prevent normal execution unless a specifically configured policy changes behavior. A `--collect-only` run still imports Python code, loads configuration and plugins and can execute import-time logic. It is not a security sandbox.

### 3.2 Lifecycle map

```text
process start / early plugin loading / option parsing
    -> initial conftest loading and configuration
    -> session start
    -> collection: import modules, expand parameters, select items
    -> for each selected item:
         setup: resolve and instantiate fixtures
         call: execute test body if setup permits
         teardown: release resources whose lifetime ends
         report phase outcomes
    -> session finish, summaries and process exit
```

This is a conceptual order, not a complete trace of every internal hook. For example, plugins needed for options are loaded before normal option parsing, and deeper `conftest.py` files can be discovered during collection rather than startup. Fixtures with broad lifetime can persist between items. Session-level cleanup also participates at the end. A setup error can prevent the call phase, while a teardown error can occur after a passing call. Both must be investigated.

| Phase | Example failure | What the evidence should show |
|---|---|---|
| Startup | Plugin missing or incompatible option | Configuration/import diagnostic, nonzero status |
| Collection | Syntax error in test module, unknown strict marker | Collector error; do not call this an assertion failure |
| Selection | Required node removed by `-m` or a plugin | Selected IDs differ from required IDs even if selected items pass |
| Setup | Fixture unavailable or scope mismatch | Fixture diagnostic; test call may never execute |
| Call | Incorrect amount classification | Assertion diff or unexpected exception |
| Teardown | Resource close or cleanup fails | Error despite a potentially green call phase |
| Reporting | Reporter raises an exception or fails to write output | Infrastructure failure or missing report, not trustworthy success |

### 3.3 Inspect before trusting

Commands below are for the laboratory in section 7; run from its root. All use the reviewed environment described there.

```bash
python -m pytest --disable-plugin-autoload --collect-only -q
python -m pytest --disable-plugin-autoload --fixtures tests/unit/test_policy.py
python -m pytest --disable-plugin-autoload --setup-show -q tests/integration/test_batch.py
python -m pytest --disable-plugin-autoload --setup-plan tests/integration/test_batch.py
python -m pytest --disable-plugin-autoload --trace-config --collect-only -q
```

- `--collect-only -q` displays selected node IDs on the pinned runner without running test bodies. Do not count every output line as an item.
- `--fixtures` enumerates available fixtures for the specified context; it helps diagnose visibility, not actual execution.
- `--setup-show` shows fixture setup and teardown during a real run. `--setup-plan` previews fixture setup without executing tests or fixtures; imports and collection still occur.
- `--trace-config` helps identify registered plugins and configuration activity. It is diagnostic output, not a guarantee that a plugin is benign.

If you add an option that changes selection, compare the complete required set rather than relying on the printed number of collected tests. Stable parameter IDs are helpful; avoid using confidential input in IDs. Pytest's output formatting can change between releases, so any automation parsing terminal text must pin and test its format.

## 4. `conftest.py` and fixture architecture

### 4.1 Visibility versus lifetime

`conftest.py` is a special module pytest discovers and registers as a directory-local plugin. A test can use fixtures in its own directory and ancestor directories (within the applicable discovery boundary); it does not ordinarily search down into siblings. A nearer fixture can override a fixture with the same name from an ancestor. Plugins can also supply fixtures. Do not import functions from `conftest.py` directly: put ordinary reusable helpers in an importable module instead. Multiple unrelated conftest files can have the same module basename and their discovery has its own rules.

```text
lab/
  tests/conftest.py           shared amounts, policy_limit=100
  tests/unit/test_policy.py   sees shared values, limit=100
  tests/integration/
    conftest.py               overrides policy_limit=50; batch_file
    test_batch.py             sees local override and shared amounts
```

The unit directory cannot use the integration directory's `batch_file` merely because both belong to `tests/`. A scope of `session` does not make a fixture visible everywhere. It says how long an instance is retained once a visible fixture is requested. If a test file defines a fixture with the same name, it can override inherited definitions for tests in that file. A child may intentionally request an overridden ancestor fixture by name in its own override, but use such layering sparingly and document why. A fixture's dependencies are resolved from the requesting test's visibility context.

### 4.2 Scope and caching

| Scope | Typical lifetime | Suitable use | Risk |
|---|---|---|---|
| `function` (default) | One test item | Mutable list, temporary file, fake adapter | Repeated setup cost |
| `class` | Applicable test class | Expensive immutable configuration for class tests | Hidden coupling between methods |
| `module` | Test module | Read-only reference dataset | State sharing across tests |
| `package` | Applicable package boundary | Stable package-level resource | Confusing boundary in mixed package layouts |
| `session` | pytest session | Immutable settings, bounded shared service if truly justified | Long-lived state, resource contention, cross-test pollution |

Pytest caches a fixture result within its applicable scope; requesting a function-scoped fixture twice in the dependency graph for one item generally returns the same cached instance. A parametrized fixture can be recreated within a nominal scope as parameters change; do not assume one instance for every possible use across a session. Multiple workers/processes can each have their own session and fixture instances (later lessons address parallel execution). Do not use session scope to implement cross-process synchronization.

In the lab `sample_amounts` is a tuple of integers. It is inexpensive and immutable, so session scope illustrates safe sharing. `amounts` returns a new list for every test that requests it. Changing the list in one test must not change another test's list or the tuple.

### 4.3 Dependency order and explicit graph

```text
sample_amounts (session, tuple)
          |
          v
amounts (function, new list)      tmp_path (function)
          |                           |
          +-----------+---------------+
                      v
              batch_file (function)
                      |
                      v
                test_batch_decisions
```

The integration `policy_limit` is another independent function fixture. Pytest considers scope, dependency edges and autouse when determining order. A higher-scoped fixture is established before lower-scoped dependent fixtures. A fixture must not depend on a narrower-scoped fixture if its requested lifetime would outlast that dependency; pytest typically reports `ScopeMismatch`. Function names, definition order and the order in the test's argument list are not a reliable dependency-order mechanism. If resource B needs A before setup, declare `def resource_b(resource_a): ...` rather than hoping alphabetical order works.

An autouse fixture is implicitly requested by applicable tests. It is useful for a truly universal invariant such as restoring a process setting, but large hidden autouse setup increases cost and makes failures harder to reason about. Dependencies of an autouse fixture may effectively run automatically for those tests. Prefer explicit requests. The lab uses no autouse fixtures; tests reveal their dependencies in their signatures.

### 4.4 Cleanup and resource ownership

When a yield fixture reaches `yield`, pytest can resume it for teardown. If setup raises before reaching `yield`, pytest cannot rely on the after-yield teardown of that fixture; fixtures that already initialized are still normally finalized. Use Python context managers and `try/finally` around state acquisition so partially successful setup can be cleaned. Keep one independently reversible state change per fixture where practical. `request.addfinalizer` is useful for registering cleanup immediately after acquisition, particularly for resources with multiple creation stages. Once registered, it can run even if subsequent setup fails; do not register cleanup for a resource that does not yet exist unless the cleanup is safe for that state.

A resource owned by a function fixture must not be closed by an arbitrary sibling test. Teardown generally reverses dependency order, but unrelated sibling order should not be assumed. Errors in teardown are evidence of an incomplete operation. Do not swallow them to make a summary green. Abrupt process termination or machine failure can prevent cleanup; temporary directory retention and external cleanup policy remain separate concerns.

`tmp_path` provides an isolated directory, not a promise that all files disappear at test end. The lab explicitly deletes its temporary batch file in a `finally` block. It never reads real transactions or writes a user-supplied path. Never point `--basetemp` at an existing important directory: pytest can clear the specified base directory. The verification harness below creates no custom base-temp path, relying on normal pytest temporary directories.

### 4.5 Scope trade-off: a numerical example

Suppose 20 tests use a read-only dataset that costs 0.2 seconds to construct and a separate mutable view that costs 0.01 seconds per test. In a simplified serial model without other overhead, recreating both for each item costs `20 × (0.2 + 0.01) = 4.2 s`. Sharing an immutable dataset once and creating the view per test costs `0.2 + 20 × 0.01 = 0.4 s`. The estimated difference is 3.8 s, not a measured benchmark. A mutable shared dataset may make the cheaper approach incorrect. A copied view costs memory and time proportional to the copied data; shallow copies do not isolate nested mutable members. In the lab the source is four integers and list creation is O(n) time/space for n values. A bounded local file of n records uses O(n) output size; the parser returns an O(n) list. These costs do not include arbitrary Python interpreter or plugin overhead. Use representative measurements before changing a fixture lifetime in production.

## 5. Plugins and hook design

### 5.1 The plugin host

Pytest uses Pluggy to manage registered implementations of extension points. Built-in components are also integrated with the plugin mechanism. Instead of editing pytest itself, write a normal Python module containing functions for documented hooks. The host dispatches those implementations at the specified lifecycle points. A plugin can provide fixtures too. A local conftest is a plugin in this sense, but individual hooks have their own locality rules: fixture lookup and hook invocation locality are not interchangeable. In particular, collection-wide hooks can affect items outside the fixture subtree; initial-configuration hooks may need an initially loaded conftest or an explicit plugin.

At startup the important sources are built-ins, early `-p` options (including blocks with `-p no:name`), installed entry-point plugins, `PYTEST_PLUGINS`, and initial conftest files. Conftests discovered later can register more hooks and fixtures. The environment variable `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` or `--disable-plugin-autoload` (available since pytest 8.4) prevents automatic installed entry-point loading; it does not prevent explicitly loaded modules, environment-selected plugins, built-ins or conftest execution. Avoid duplicate registration through multiple mechanisms.

| Registration mechanism | Appropriate scenario |
|---|---|
| `tests/conftest.py` | Local shared fixtures or local configuration |
| `-p lab_reporter` | Explicitly select a reviewed importable module for one run |
| `pytest_plugins = (...)` | Declare shared plugins from an appropriate top-level test conftest or test module; avoid non-root conftest declarations |
| `PYTEST_PLUGINS` | Environment-managed explicit module loading |
| Installed `pytest11` entry point | Distribute a reviewed extension to independent projects |
| `config.pluginmanager.register(...)` | Advanced dynamic registration of a known object, rarely needed in ordinary suites |

For a distributable plugin, package metadata can use a table such as the following illustrative fragment (not a complete package or installation procedure):

```toml
[project.entry-points.pytest11]
lab_reporter = "lab_reporter"
```

It maps an entry-point name to an importable plugin module. A build backend, project metadata, supported pytest versions and package contents are also required before distributing it. Installing a package may make it eligible for auto-loading in other projects. This lab does not publish or install a plugin package. It loads a local module explicitly, so plugin packaging is not a prerequisite. Review M08/M22 before distributing reusable tooling.

### 5.2 Hook specifications and implementations

A hook spec defines the interface, not the implementation. Pytest validates hook implementation argument names against the spec; an implementation may omit arguments it does not use. An unsupported argument is not silently added to the host API. Most hooks invoke multiple registered implementations; some are `firstresult` hooks and stop at the first non-`None` result. Returning a value from a hook whose spec expects side effects does not automatically change the host's behavior. Read the spec before choosing return semantics.

| Hook | When/why | Appropriate behavior in this lesson |
|---|---|---|
| `pytest_addoption(parser)` | Early CLI option registration | Register a unique opt-in diagnostic flag |
| `pytest_configure(config)` | Configuration stage (and as applicable for late conftest registration) | Register marker descriptions, not reconfigure unrelated tests |
| `pytest_sessionstart(session)` | Session initialized before collection | Session-wide observation; not needed for ordinary fixture setup |
| `pytest_collection_modifyitems(config, items)` | After collection | Selection/reordering only when justified; notify `pytest_deselected` for removed items |
| `pytest_report_collectionfinish(config, items)` | Successful collection summary | Return human-readable diagnostics, do not modify items |
| `pytest_runtest_makereport(item, call)` | Build setup/call/teardown report (first-result) | Advanced report observation; avoid replacing report for ordinary logging |
| `pytest_runtest_logreport(report)` | Observe a generated phase report | Consume outcome without rewriting it |
| `pytest_terminal_summary(terminalreporter, exitstatus, config)` | Terminal summary extension | Add a diagnostic line, do not change exit status |
| `pytest_sessionfinish(session, exitstatus)` | End of session before final exit | Session-level cleanup/evidence when needed; no rewriting failed statuses |

The full signatures may contain additional documented arguments; the table intentionally shows subsets appropriate for teaching. A hook implementation in a plugin is not called directly by tests as a substitute for verifying actual runner integration. Hook return values, timing and conftest locality are hook-specific. `pytest_addoption` in a late nested conftest is not reliable for adding startup flags because parsing may already have occurred. Use a top-level initial plugin for options. Register markers statically when no hook is needed; the lab uses a root hook to demonstrate the API for extension-owned registration.

### 5.3 Wrappers and ordering: awareness

`@pytest.hookimpl(tryfirst=True)` or `trylast=True` can influence ordering relative to other implementations. Hook wrappers surround execution of other implementations; a modern `wrapper=True` generator yields exactly once, receives the underlying result (or exception), and normally returns that result unchanged for observation-only behavior. Older `hookwrapper=True` uses a different result-object protocol. Do not interchange these styles. Avoid catching and suppressing runner failures or forcing an outcome. If two plugins depend on subtle global order, the design may be too fragile. Document explicit compatibility assumptions and test them in isolated processes. You do not need wrappers for the reporter in section 7; a straightforward reporting hook is sufficient.

When building an extensible framework yourself, new hook specs can be registered with `pytest_addhooks` and `pluginmanager.add_hookspecs`, but that is unnecessary for this lab. Do not create a new hook merely to pass ordinary test data. Use fixtures or an ordinary helper first. The concept transfers to plugin-based AI task execution engines, but application plugin registries and pytest runner plugins have distinct contracts and security boundaries.

### 5.4 Reporting is not control flow

A diagnostic reporter should observe, not change, outcomes. It should not delete items, clear `session.testsfailed`, replace a failing report with a passing one, or mutate `session.exitstatus` to success. It should not emit raw fixture contents, secrets or unbounded logs. A small reporter can add the selected count and actual exit status. Those are useful metadata, not independent proof of what was executed. A stronger check compares an independently maintained requirement inventory against actual collection and execution reports, and deliberately demonstrates a failure.

## 6. Configuration, markers, selection and reporting

Keep suite-wide settings in a tracked configuration file. `pyproject.toml` with `[tool.pytest.ini_options]` supports pytest's familiar configuration format; pytest 9 also supports newer native TOML configuration forms. Use one reviewed configuration source instead of assuming several config files are merged. Explicit command arguments, environment settings such as `PYTEST_ADDOPTS`, and `addopts` can affect the effective invocation. `pytest --help` and a normal startup header help diagnose it. The lab pins the format and clears relevant environment options before executing the independent gate.

Markers communicate intent; they do not enforce behavior just by existing. `@pytest.mark.contract` tags the critical equality case. Register marker names/descriptions, and use `--strict-markers` to fail on unrecognized marks rather than merely warning. This catches spelling mistakes, not deliberately wrong classifications. A marker may be inherited from a module/class or added by a plugin. `-m` evaluates marker expressions, while `-k` matches keyword expressions including names. A node ID targets a particular item, including a parameter ID. Quote the expression or node ID so the shell does not treat special characters as syntax.

```bash
python -m pytest --disable-plugin-autoload -q -m unit
python -m pytest --disable-plugin-autoload -q -m 'integration and contract'
python -m pytest --disable-plugin-autoload -q -k boundary
python -m pytest --disable-plugin-autoload -q 'tests/unit/test_policy.py::test_classify[exact]'
python -m pytest --disable-plugin-autoload --markers
```

PowerShell and POSIX shells both accept the single-quoted expressions used here. The `-m unit` run provides fast feedback, not a full regression gate. An empty selection normally exits 5; it is not a passing suite. A wrong marker name in an expression may simply match nothing, even though strict marker checking catches unknown marker decorators during collection.

A JUnit XML report is a machine-readable summary that can be consumed by other tools. It can contain cases, outcomes, durations and other configured data. It is not equivalent to enforcing a passing process status. A failing test run can still generate a report. A skipped or expected-failing case can produce a green overall process exit; inspect outcomes separately. The lab requires every listed case to be reported passing with no skipped or expected-failing outcomes; strict xfail makes an unexpected pass fail by default. Explicit per-marker overrides or inactive xfail conditions still require source review: XML does not prove the absence of xfail decorators. Other projects may explicitly approve documented exceptions, but must not silently weaken critical cases.

For pytest 9.0.x the common exit codes are 0 success, 1 test failures, 2 interruption (also commonly encountered for collection interruption), 3 internal error, 4 usage error, and 5 no tests collected. Some later releases may add more exit statuses; inspect `list(pytest.ExitCode)` for the installed runner. Inspect the message and phase, not only the number. The gate treats any nonzero status as failure, so future additional statuses do not silently succeed. Confirm version-specific details in your environment. Avoid piping through a command that loses the original status, shell fallbacks such as `|| true`, or configuring permissive flags to get green evidence. Later M20.12 owns full CI gating and triage.

## 7. Guided laboratory — a small, auditable policy suite

**Exercise G20.03-A — intermediate to advanced.** Learn fixture visibility and lifetime, marker registration, explicit plugin loading, and a test-inventory guard. The lab is a small teaching specimen, not an enterprise credit system. Work in a new directory you own; no network, database, real customer data, secrets, or system changes are needed once the environment is set up. The application is pure threshold logic plus a local file adapter. Tests use deterministic fixtures and an independent expected result.

### 7.1 Contract and test plan

`classify(amount, limit)` accepts built-in nonnegative integers only (booleans excluded). It returns `"review"` if amount strictly exceeds limit, otherwise `"accept"`. A type violation raises `TypeError`; a negative value raises `ValueError`. If both conditions are invalid, types are checked before values. `classify_batch(path, limit)` reads a UTF-8 text file containing one decimal integer per line and returns the ordered list of decisions. The adapter assumes a trusted, bounded file from the fixture; Python's `int()` parsing accepts more forms than a strict external schema. No general untrusted file parsing, size enforcement or database semantics are claimed. Invalid numeric input propagates the corresponding exception. There is no mutation of source data or external side effect from the policy.

| Case | Input | Expected |
|---|---|---|
| Zero | amount 0, limit 100 | accept |
| Exact boundary | 100, 100 | accept |
| Above | 101, 100 | review |
| Invalid type | `True`, 100 | TypeError |
| Invalid limit type | 0, `True` | TypeError |
| Negative amount/limit | -1, 100 / 0, -1 | ValueError |
| Shared batch | 0, 50, 51, 100; limit 50 | accept, accept, review, review |
| Integration boundary | same batch; second record | accept |
| State isolation | modify list in one test | later fresh list unchanged |

The separate boundary integration case represents a mandatory contract check even though the full batch case also verifies it. That intentional overlap allows the selection experiment to remove a required check without automatically failing the remaining assertions. Normally avoid duplicate assertions without a requirement-based justification.

### 7.2 Environment and scratch layout

Use the Module 08 environment practices. Create a new folder `pytest-architecture-lab` outside production source. From that root, after installing a reviewed Python 3.13 interpreter, create and activate a venv (choose the shell you use):

```bash
python -m venv .venv
# POSIX shells:
source .venv/bin/activate
```

```powershell
# Windows PowerShell, if permitted by your local policy:
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, use `.venv\Scripts\python.exe` directly on Windows rather than weakening system policy. Review package provenance and obtain pinned artifacts using an approved index or local wheelhouse. Only then install the teaching versions:

```bash
python -m pip install pytest==9.0.2 pluggy==1.6.0
python --version
python -m pytest --version
python -m pip show pytest pluggy
python -m pip check
```

The two pins are not a complete transitive lock. Record the resolved versions and use the project's vetted lock/hashes for repeatable installation. Do not install unknown plugins or run unreviewed code from a repository. If dependencies are already present in a suitable isolated environment, do not change them unnecessarily. If installation is blocked, record the blocker instead of substituting an unreviewed package. Clear `PYTEST_ADDOPTS`, `PYTEST_PLUGINS` and any custom `PYTHONPATH` in the lab shell if they were set (POSIX `unset PYTEST_ADDOPTS PYTEST_PLUGINS PYTHONPATH`; PowerShell `Remove-Item Env:PYTEST_ADDOPTS,Env:PYTEST_PLUGINS,Env:PYTHONPATH -ErrorAction SilentlyContinue`). Never expose the complete environment in logs. The commands here explicitly disable automatic third-party plugin loading, but that does not provide sandboxing.

Create exactly these scratch files from the blocks that follow. These are lab implementation files, not new curriculum entries.

```text
pytest-architecture-lab/
├── pyproject.toml
├── policy.py
├── lab_reporter.py
├── lab_selection_demo.py
├── verify_inventory.py
├── required-tests.txt
└── tests/
    ├── conftest.py
    ├── unit/
    │   └── test_policy.py
    └── integration/
        ├── conftest.py
        └── test_batch.py
```

No application package installation is required for this simple flat lab: invoke `python -m pytest` from its root. For a real package follow M08/M22 instead. Exclude `.venv/`, `.pytest_cache/`, `__pycache__/` and temporary reports from version control unless sanitized evidence is intentionally retained. Use a scratch Git branch if you have a repository. Do not modify the preceding curriculum lessons or original project tree.

### 7.3 Configuration

**File: `pyproject.toml`**

```toml
[tool.pytest.ini_options]
minversion = "9.0"
testpaths = ["tests"]
strict_markers = true
strict_xfail = true
markers = [
    "unit: isolated policy behavior",
    "integration: real local file and policy integration",
]
```

`minversion` is a minimum check, not a dependency pin or an upper compatibility bound. `testpaths` chooses default collection roots. `strict_markers = true` enables strict marker validation directly in the configuration. `strict_xfail = true` makes an unexpected pass of an active xfail marker fail the run by default. The `contract` marker will be registered by the initial root conftest; it deliberately illustrates dynamic registration rather than duplicating the static table.

### 7.4 Application

**File: `policy.py`**

```python
from pathlib import Path


def classify(amount: int, limit: int) -> str:
    if type(amount) is not int or type(limit) is not int:
        raise TypeError("amount and limit must be built-in integers")
    if amount < 0 or limit < 0:
        raise ValueError("amount and limit must be nonnegative")
    return "review" if amount > limit else "accept"


def classify_batch(path: Path, limit: int) -> list[str]:
    with path.open(encoding="utf-8") as stream:
        return [classify(int(line), limit) for line in stream]
```

`type(x) is int` enforces the deliberately narrow contract; `isinstance(True, int)` would allow a Boolean. Type annotations alone would not enforce this. The conditional expression evaluates only the selected result expression. The file context manager closes the handle even if conversion or classification raises. This adapter consumes an already-authorized fixture file; an application accepting external files needs validation and resource limits from M17. There is no application dependency on pytest.

### 7.5 Shared fixtures and marker registration

**File: `tests/conftest.py`**

```python
import pytest


def pytest_configure(config: pytest.Config) -> None:
    config.addinivalue_line(
        "markers", "contract: mandatory interface contract check"
    )


@pytest.fixture(scope="session")
def sample_amounts() -> tuple[int, ...]:
    return (0, 50, 51, 100)


@pytest.fixture
def amounts(sample_amounts: tuple[int, ...]) -> list[int]:
    return list(sample_amounts)


@pytest.fixture
def policy_limit() -> int:
    return 100
```

`config.addinivalue_line` adds an entry to the marker registration list. This is a hook called by the host, not a test fixture. The `sample_amounts` fixture supplies immutable data; the dependent function fixture constructs a new list. The ordinary function-scoped `policy_limit` is an explicit dependency. The initial conftest is loaded for the selected test tree. Notice that no test imports `conftest.py`.

### 7.6 Integration-only fixtures

**File: `tests/integration/conftest.py`**

```python
from collections.abc import Iterator
from pathlib import Path

import pytest


@pytest.fixture
def policy_limit() -> int:
    return 50


@pytest.fixture
def batch_file(tmp_path: Path, amounts: list[int]) -> Iterator[Path]:
    path = tmp_path / "batch.txt"
    try:
        path.write_text("".join(f"{n}\n" for n in amounts), encoding="utf-8")
        yield path
    finally:
        path.unlink(missing_ok=True)
```

The override is intentional: integration data is evaluated against 50, not 100. `batch_file` is visible only in the integration subtree under this layout. It needs both a fresh directory and a fresh list. The `try` surrounds the write so cleanup is attempted even if it fails partway. The fixture owns the path and removes only that fixed file inside its unique directory; missing is acceptable for cleanup. Unexpected filesystem errors are not suppressed. The application opens and closes the file during its call, then fixture teardown removes it. The directories themselves may remain under pytest's normal retention policy.

### 7.7 Unit tests

**File: `tests/unit/test_policy.py`**

```python
import pytest

from policy import classify


pytestmark = pytest.mark.unit


@pytest.mark.parametrize(
    "amount,expected", [(0, "accept"), (100, "accept"), (101, "review")],
    ids=["zero", "exact", "above"],
)
def test_classify(amount: int, expected: str, policy_limit: int) -> None:
    assert policy_limit == 100
    assert classify(amount, policy_limit) == expected


@pytest.mark.parametrize(
    "amount,limit,error",
    [(-1, 100, ValueError), (True, 100, TypeError),
     (0, -1, ValueError), (0, True, TypeError)],
    ids=["negative-amount", "bool-amount", "negative-limit", "bool-limit"],
)
def test_invalid(amount: int, limit: int, error: type[Exception]) -> None:
    with pytest.raises(error) as captured:
        classify(amount, limit)
    assert type(captured.value) is error


def test_mutate_copy(amounts: list[int], sample_amounts: tuple[int, ...]) -> None:
    amounts.append(999)
    assert amounts == [0, 50, 51, 100, 999]
    assert sample_amounts == (0, 50, 51, 100)


def test_fresh_copy(amounts: list[int]) -> None:
    assert amounts == [0, 50, 51, 100]
```

The expected values come directly from the contract table, not by calling `classify` to compute the expected result. The type check on the captured exception enforces this lab's exact-type contract rather than accidentally accepting unrelated subclasses. The two fixture-focused tests show state independence; they do not need a fixed execution order to pass, and the full normal-order run would detect a list reused after mutation. Running the pair in the opposite order is another check, not proof of all possible orders.

### 7.8 Integration tests

**File: `tests/integration/test_batch.py`**

```python
from pathlib import Path

import pytest

from policy import classify_batch


pytestmark = pytest.mark.integration


def test_batch_decisions(batch_file: Path, policy_limit: int) -> None:
    assert policy_limit == 50
    assert classify_batch(batch_file, policy_limit) == [
        "accept", "accept", "review", "review"
    ]


@pytest.mark.contract
def test_batch_boundary(batch_file: Path, policy_limit: int) -> None:
    assert classify_batch(batch_file, policy_limit)[1] == "accept"
```

The integration tests use the actual local file reader and policy instead of mocking either. Both need their own temporary file. The second result corresponds to the amount 50. The critical contract marker allows selection but is not by itself an enforcement mechanism.

### 7.9 Predict before running

| Group | Source of items | Expected count |
|---|---|---:|
| Unit classification | 3 parameter combinations | 3 |
| Unit invalid contract | 4 combinations | 4 |
| Unit fixture checks | 2 functions | 2 |
| Integration | 2 functions | 2 |
| Total | 3 + 4 + 2 + 2 | 11 |

Trace `test_batch_decisions`: pytest collects the node; resolves `batch_file` and the local `policy_limit`; the immutable sample is created when needed, a fresh list and directory are supplied, the fixture writes a synthetic file; the test calls `classify_batch`, which closes its stream; the list is compared to the contract; the fixture removes its file. When the function scope ends, its other function fixture instances expire. The session tuple remains eligible for reuse until the session ends.

Run the following and record actual output, not the illustrative expectation alone:

```bash
python -m pytest --disable-plugin-autoload --collect-only -q
python -m pytest --disable-plugin-autoload -q
python -m pytest --disable-plugin-autoload -q -m unit
python -m pytest --disable-plugin-autoload -q -m 'integration and contract'
python -m pytest --disable-plugin-autoload -q tests/unit/test_policy.py::test_fresh_copy tests/unit/test_policy.py::test_mutate_copy
python -m pytest --disable-plugin-autoload -q tests/unit/test_policy.py::test_mutate_copy tests/unit/test_policy.py::test_fresh_copy
```

Expected: 11 selected and 11 passing in the full suite; 9 passing with 2 deselected for unit selection; 1 passing with 10 deselected for the marked integration contract selection; both explicit two-test orders pass. The selection commands are deliberate subsets; do not represent their green status as full-suite evidence.

## 8. Guided laboratory extension — a reporting-only plugin

**Exercise G20.03-B — advanced.** Continue in the same scratch project. Requirement: with an explicit option, add the number of selected items and the actual session exit code; without that option, do not change ordinary reporting. The plugin must not change tests, reports, return status, fixture data or application behavior. A built-in report would suffice for most real projects; this limited customization is solely a pedagogical extension example.

**File: `lab_reporter.py`**

```python
import pytest


def pytest_addoption(parser: pytest.Parser) -> None:
    group = parser.getgroup("architecture-lab")
    group.addoption(
        "--lab-summary", action="store_true", default=False,
        help="display extra architecture-lab diagnostics",
    )


def pytest_report_collectionfinish(config: pytest.Config, items: list[pytest.Item]):
    if config.getoption("--lab-summary"):
        return f"architecture-lab selected: {len(items)}"
    return None


def pytest_terminal_summary(terminalreporter, exitstatus, config: pytest.Config) -> None:
    if config.getoption("--lab-summary"):
        terminalreporter.write_line(f"architecture-lab exit status: {int(exitstatus)}")
```

The parser group organizes help text; the flag is a Boolean opt-in. The collection-report hook returns a string to be displayed by the terminal reporter, and reads but does not change `items`. The summary hook receives the runner's exit status; converting its integer-like value gives the numerical code. The example uses a subset of documented hook arguments. It intentionally does not depend on private `_pytest` classes for type annotations. It does not guarantee its message appears if startup or collection fails before the applicable hook is called, or if the terminal reporter is disabled. It does not intercept exceptions. The `--lab-summary` name belongs to the plugin; invoking it without the plugin may be a usage error.

```bash
python -m pytest --disable-plugin-autoload -p lab_reporter --help
python -m pytest --disable-plugin-autoload -p lab_reporter -v --lab-summary
python -m pytest --disable-plugin-autoload -p lab_reporter -q
python -m pytest --disable-plugin-autoload -p lab_reporter --trace-config --collect-only -q
```

Expected when the flag is enabled with normal verbose reporting:

```text
architecture-lab selected: 11
...
architecture-lab exit status: 0
```

The ellipsis represents normal pytest output, not a literal line. Without the flag there should be no `architecture-lab selected:` or `architecture-lab exit status:` line. A failing behavioral case must still cause a nonzero process status. Confirm this in section 9. Use `-p no:lab_reporter` instead of loading the reporter when deliberately diagnosing the ordinary suite. Do not combine a blocked plugin with an option it alone provides.

## 9. Guided laboratory extension — protect required test execution

**Exercise G20.03-C — advanced.** A test suite can report all selected items green and still omit a mandatory case. Demonstrate a transparent selection mistake and a defensive independent verifier. The local demo plugin below deliberately deselects one named contract check for this exercise only. It is clearly opt-in, announces deselection through the documented hook, and is never to be used in a real release gate. There is no hidden suppression of failure. The aim is to detect omission, not to bypass checks. Only use this on the synthetic lab.

### 9.1 Establish the independent required inventory

Before running collection, derive the expected IDs from the requirement table and the test definitions. Do not generate the baseline from the output of a plugin under review. In a real project protect this manifest with independent code review; a manifest updated automatically when tests disappear is not an independent oracle.

**File: `required-tests.txt`**

```text
tests/integration/test_batch.py::test_batch_boundary
tests/integration/test_batch.py::test_batch_decisions
tests/unit/test_policy.py::test_classify[zero]
tests/unit/test_policy.py::test_classify[exact]
tests/unit/test_policy.py::test_classify[above]
tests/unit/test_policy.py::test_invalid[negative-amount]
tests/unit/test_policy.py::test_invalid[bool-amount]
tests/unit/test_policy.py::test_invalid[negative-limit]
tests/unit/test_policy.py::test_invalid[bool-limit]
tests/unit/test_policy.py::test_mutate_copy
tests/unit/test_policy.py::test_fresh_copy
```

This inventory is strict: every required item must appear exactly once and no extra item is accepted without a reviewed change. A team may instead require a subset of critical cases plus a general inventory policy. State which rule applies. Count alone is insufficient: replacing one required test with another could preserve a count of 11 while losing the required test.

### 9.2 Transparent fault injection into selection

**File: `lab_selection_demo.py`**

```python
import pytest


def pytest_collection_modifyitems(config: pytest.Config, items: list[pytest.Item]) -> None:
    target = "tests/integration/test_batch.py::test_batch_boundary"
    removed = [item for item in items if item.nodeid == target]
    if removed:
        items[:] = [item for item in items if item.nodeid != target]
        config.hook.pytest_deselected(items=removed)
```

The only effect is on collection of the one named synthetic test when you explicitly load the module. Slice assignment changes the runner's existing list; simply assigning a different list to a local name would not modify the original list. The deselection notification lets pytest and other reporters account for the removed item. This is a controlled negative test of the guard. A real selection policy should normally use standard `-m` or path selection. The demo module is not loaded by the default configuration, and it must not be installed as an entry-point plugin.

```bash
python -m pytest --disable-plugin-autoload -p lab_selection_demo -q
```

Expected: 10 passed, 1 deselected, process exit 0. The remaining integration test still checks the batch, so the result is not necessarily a broken implementation. It is nevertheless incomplete verification of the required inventory. You could obtain a similar omission by selecting `-m 'not contract'`. That is why we examine exactly which checks are present.

### 9.3 Independent guard outside the test runner

The following script runs the pinned runner in child processes, compares the required and selected multiset of node IDs, then verifies successful execution and JUnit XML identities and outcomes. It is an intentionally small local teaching tool tied to the flat lab and pytest's expected text and XML formats. Use no untrusted command arguments: the only optional flag selects the fixed negative-control plugin. Run from the lab root, using the same interpreter. `TemporaryDirectory` isolates and cleans the report. Both child invocations have a bounded 20-second timeout; captured output is small in this fixed 11-item lab but is not a general bound on output from hostile children. Full process-tree management is outside scope. The runner inherits other environment state, so run only in a dedicated credential-free environment.

**File: `verify_inventory.py`**

```python
import argparse
from collections import Counter
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import xml.etree.ElementTree as ET


ROOT = Path(__file__).resolve().parent


def expected_inventory() -> Counter[str]:
    lines = (ROOT / "required-tests.txt").read_text(encoding="utf-8").splitlines()
    ids = [line.strip() for line in lines if line.strip()]
    if not ids or any(count != 1 for count in Counter(ids).values()):
        raise ValueError("required inventory must be nonempty and unique")
    return Counter(ids)


def run_pytest(extra: list[str], demo_drop: bool) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    for name in ("PYTEST_ADDOPTS", "PYTEST_PLUGINS", "PYTHONPATH"):
        env.pop(name, None)
    argv = [sys.executable, "-m", "pytest", "--disable-plugin-autoload",
            "-c", "pyproject.toml", "--color=no", "-p", "lab_reporter"]
    if demo_drop:
        argv.extend(["-p", "lab_selection_demo"])
    return subprocess.run(
        argv + extra + ["tests"], cwd=ROOT, env=env, shell=False,
        capture_output=True, text=True, timeout=20, check=False,
    )


def xml_identity(nodeid: str) -> tuple[str, str]:
    # This conversion supports only this lab's flat file/function IDs.
    path, name = nodeid.split("::", 1)
    return path.removesuffix(".py").replace("/", "."), name


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--demo-drop", action="store_true")
    args = parser.parse_args()
    try:
        expected = expected_inventory()
        collection = run_pytest(["--collect-only", "-q"], args.demo_drop)
        print(collection.stdout, end="")
        print(collection.stderr, end="", file=sys.stderr)
        if collection.returncode != 0:
            print("FAIL: collection process", file=sys.stderr)
            return 1
        actual = Counter(
            line.strip() for line in collection.stdout.splitlines()
            if line.startswith("tests/") and "::" in line
        )
        if actual != expected:
            print(f"FAIL: missing={dict(expected - actual)}; "
                  f"unexpected={dict(actual - expected)}", file=sys.stderr)
            return 1
        print(f"Inventory matches: {sum(actual.values())} items")
        with tempfile.TemporaryDirectory(prefix="pytest-architecture-") as work:
            report = Path(work) / "results.xml"
            execution = run_pytest(["-q", f"--junitxml={report}"], args.demo_drop)
            print(execution.stdout, end="")
            print(execution.stderr, end="", file=sys.stderr)
            if execution.returncode != 0:
                print("FAIL: execution process", file=sys.stderr)
                return 1
            cases = list(ET.parse(report).iter("testcase"))
            executed = Counter((c.attrib["classname"], c.attrib["name"]) for c in cases)
            required = Counter(xml_identity(node) for node in expected.elements())
            if executed != required or any(
                child.tag in {"failure", "error", "skipped"}
                for case in cases for child in case
            ):
                print("FAIL: report identity or outcome mismatch", file=sys.stderr)
                return 1
        print("PASS: required cases collected and reported passing")
        return 0
    except (OSError, ValueError, KeyError, ET.ParseError, subprocess.TimeoutExpired) as exc:
        print(f"FAIL: verification infrastructure: {type(exc).__name__}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Walkthrough: the manifest is a multiset (`Counter`), so duplicate IDs are not silently collapsed. It rejects an empty or duplicate manifest. The collection subprocess runs with the reviewed reporter and configuration, captures both streams, and rejects a nonzero status. The selected output is parsed only using the pinned lab's expected node-ID format. The script compares both missing and extra IDs. If that check passes, the next subprocess runs the suite with the same fixed plugin selection. The XML report uses class name and test name rather than a native node ID, so the converter deliberately handles only this lab's simple file/function naming. It checks individual outcomes, not just totals. The gate propagates its own failure exit 1 on any failed check. `TemporaryDirectory` removes the generated report, so retain sanitized terminal evidence separately; a real evidence pipeline would archive the actual report and versioned manifest securely. The XML is generated by a reviewed local runner and is not treated as arbitrary untrusted external XML. The guard does not authenticate XML or defend against an adversary able to modify the script, its interpreter, source or output. In particular, JUnit can represent a non-strict XPASS as an ordinary pass, so do not allow per-marker overrides of the lab’s strict xfail policy without independent review.

### 9.4 Run and interpret

```bash
python verify_inventory.py
python verify_inventory.py --demo-drop
```

Expected for the first command:

```text
Inventory matches: 11 items
...
PASS: required cases collected and reported passing
```

Expected for the negative control: `FAIL: missing=` containing `tests/integration/test_batch.py::test_batch_boundary` with count 1, no execution stage, exit 1. Compare this with the earlier ordinary run under the demo plugin (10 passes, exit 0). This is the required evidence that accidental or transparently demonstrated plugin-driven omission does not pass the independent gate. It is **not** a claim that an arbitrary malicious plugin cannot falsify evidence. A hostile plugin can change output, test code or processes with the runner's privileges. Prevent untrusted plugin execution in the first place.

### 9.5 Behavioral negative control and recovery

In a disposable copy or tracked scratch branch, change only `amount > limit` to `amount >= limit` in `policy.py`. Keep all expected values and test IDs unchanged. Run:

```bash
python -m pytest --disable-plugin-autoload -p lab_reporter -v --lab-summary
python verify_inventory.py
```

Predict failures before running: `test_classify[exact]`, `test_batch_decisions` and `test_batch_boundary`. The selected inventory still contains 11 cases. Expected: 3 failed, 8 passed, nonzero exit, reporter prints a failing status when enabled, guard rejects execution. Check that errors are actual behavioral assertion failures, not unrelated setup errors. Restore `>` immediately and rerun both the ordinary suite and guard. Never keep the deliberately defective code in a release. Record the before/after diff and restored green evidence. This connects the lab with M20.02 without introducing a new mutation-testing framework.

### 9.6 Additional failure probes (guided, bounded)

Perform each separately in a disposable copy, restore before the next, and do not permanently alter `required-tests.txt` to fit a broken run.

| Probe | Temporary change/command | Expected evidence | Recovery |
|---|---|---|---|
| Unknown marker | Change `@pytest.mark.contract` to `@pytest.mark.contrcat` | Strict-marker collection error, nonzero status | Restore spelling |
| Invisible fixture | Temporarily add a unit test requesting `batch_file` | Fixture-not-found setup error | Remove probe test; do not move integration fixture merely to make it visible |
| Scope mismatch | Temporarily make `batch_file` session-scoped while it still needs function fixtures | `ScopeMismatch` setup errors for integration cases | Restore function scope |
| No selected item | `python -m pytest --disable-plugin-autoload -q -m nonexistent_category` | No tests selected, exit 5 | Rerun full selection |
| Cleanup on failure | In a scratch copy run the boundary defect with `--setup-show`; inspect temporary `batch.txt` ownership/cleanup locally | The call fails and fixture teardown is still attempted; check file absence with an independently identified temp path | Restore defect; rerun and verify |
| Unexpected pass | Temporarily add `@pytest.mark.xfail(reason="lab negative control")` to the passing boundary test | Strict XPASS fails; guard rejects the run | Remove xfail |
| Skip despite green | Temporarily add `@pytest.mark.skip(reason="lab negative control")` to the mandatory boundary test | Collected inventory matches; ordinary exit may be 0, guard rejects skipped XML | Remove skip |

Do not expose sensitive paths or data in reports. To inspect cleanup without risking an existing directory, use a newly created dedicated directory under your scratch root as `--basetemp` only if you understand it can be cleared. Check `batch.txt` absent after execution and keep the transcript; teardown output alone is not proof of deletion. Use an independent test that checks file absence if you extend the fixture's contract. If teardown fails, diagnose the file handle or permissions rather than disabling cleanup. Do not perform tests on real system or production files.

### 9.7 Acceptance criteria for the guided lab

| ID | Required result |
|---|---|
| G01 | Exact inventory of 11 items, all passing on the correct implementation; record actual IDs and version. |
| G02 | Root fixture and child override yield 100 and 50 respectively; two list tests pass in both requested orders. |
| G03 | Real integration file read; resource cleanup verified on normal and failed test call. |
| G04 | Marker registration works; selected unit and contract runs produce expected counts; typo fails collection. |
| G05 | Reporter opt-in adds diagnostics, no flag means no custom lines, failure remains failure. |
| G06 | Deliberate selection plugin yields a green subset, but external guard rejects the missing case. |
| G07 | Boundary mutation and skip probes fail the external guard, original suite restored green. |
| G08 | Visibility/scope probe evidence distinguishes setup from behavior; no-test selection fails. |
| G09 | No production data, unknown plugins, unauthorized files or system changes; record dependency and cleanup evidence. |

Deliver your scratch code, requirements table, exact manifest, commands, actual/expected results, failure causes and recovery diff. Check Python syntax with `python -m compileall -q policy.py lab_reporter.py lab_selection_demo.py verify_inventory.py tests`; optionally run the approved linter/type-checker setup from M08 if present and record findings. A syntax pass is not semantic verification. Do not introduce arbitrary new tools just to meet a checklist. The lab's acceptance requirements are local, not a universal organizational quality policy.

## 10. Systematic troubleshooting and maintainability

Use a repeatable procedure: record the command, interpreter and effective configuration → reproduce a minimal failure → identify phase → hypothesize → change one cause → rerun targeted and full suites → compare required inventory → record limitations. Do not install random plugins or weaken test expectations while diagnosing errors.

| Symptom | Likely cause | Diagnostic | Corrective action |
|---|---|---|---|
| `fixture ... not found` | Wrong name or subtree | `--fixtures` with exact target | Place fixture at nearest common ancestor only if truly shared |
| `ScopeMismatch` | Broad lifetime requests narrower fixture | `--setup-plan`; inspect dependency graph | Reduce scope or redesign owned data |
| Works alone, fails in full suite | Mutable shared fixture, leaked environment | Explicit reversed order; inspect lifecycle | Fresh data, restoration and explicit dependencies; M20.05 owns deeper investigation |
| `ModuleNotFoundError` | Wrong interpreter/install/import path | Confirm `sys.executable`, cwd, application import origin | Use correct installed package or flat lab root |
| Unknown option | Plugin absent/late or wrong version | `--help`, `--trace-config` | Load reviewed plugin early; verify API |
| Plugin validation error | Wrong hook argument or unknown hook spec | Read error and pinned hook reference | Match documented interface; don't blindly mark typo as optional |
| Unknown marker | Misspelling or missing registration | `--markers`; strict collection | Correct spelling or register deliberately |
| Unexpected selected tests | `-m`, `-k`, environment or plugin changes | Exact `--collect-only` manifest; `--trace-config` | Remove unintended selection; review diff |
| Green call, teardown error | Cleanup failed | `--setup-show`, traceback, resource ownership | Correct cleanup, do not suppress |
| Report missing or malformed | Runner aborted or incompatible reporting | Check process status then XML parse | Reproduce with minimal trusted runner |
| Green subset | Missing test or skip | Compare required and executed identities/outcomes | Restore coverage of requirement; review policy |

For larger suites keep domain-specific fixture logic close to the tests that own it, extract genuine shared helpers, use stable names, and document what each plugin does. Avoid generic catch-all fixture modules, hidden network services, global environment mutation and plugin-based stateful test ordering. A large test infrastructure is software in its own right: version it, review changes, test changes with a known green baseline and intentionally failing cases, and document operational cost.

## 11. Security, compatibility and extension testing

### 11.1 Trust boundaries

A pytest run executes Python code from tests, conftests, plugins, imported application modules and package dependencies. An installed entry-point plugin can execute before tests are collected. A malicious or compromised plugin could read credentials or fixtures, alter report output, make network calls, or mutate source with the runner's privileges. Disabling autoload reduces an accidental dependency surface; it is not sandboxing, not prevention of conftest execution and not a guarantee of test integrity. `--noconftest` is a diagnostic option, not a way to safely execute unknown test repositories or replace required fixtures. Review untrusted code statically in a safe environment; do not run it with access to real data or secrets.

| Asset | Threat/failure | Practical control | Residual risk |
|---|---|---|---|
| Test inventory and expected values | Accidental/unauthorized selection change | Reviewed manifest, exact diff, negative controls | Someone able to change manifest and verifier can defeat local check |
| Runner and package dependencies | Untrusted plugin import or version drift | Approved packages, pinned/locked dependencies, explicit plugin load, provenance review | Pinned package itself may be compromised |
| Synthetic fixture data and reports | Secrets in IDs, tracebacks or XML | Data minimization, safe report retention, no real credentials | Other logs or unexpected exceptions can leak data |
| Local workspace | File overwrite or cleanup in wrong directory | Dedicated scratch root, `tmp_path`, least privilege, bounded command args | Host process or other privileged code can access more |
| Verification evidence | Fake green report or status | Independent run and status, reviewed verifier, selected defect | Local verifier not tamper-proof; stronger protected execution needed |

Run extensions with least privilege; isolated CI workers and restricted network/file access may be required by organizational policy. Do not trust a package solely because it exists on a registry or has many downloads. Review origin, maintainer, code, dependency changes and advisories, then perform a controlled upgrade and regression verification. A dependency audit is complementary, not proof that plugin code is safe. Never put production access tokens in a test runner that processes unreviewed code. M17 owns broader secure package sourcing and M18 owns operational secret handling.

### 11.2 Plugin compatibility

A plugin depends on pytest's public hook signatures, configuration behavior, Python support and other plugins. A newer pytest may change defaults, remove deprecated APIs or alter output formatting. Use public documented APIs, avoid importing internal implementation symbols (especially `_pytest`), declare a supported version range in distributable package metadata, and verify a matrix of supported versions before release. Pin the actual execution environment; pinning is not the same as supporting every version in a declared range. Check release notes and deprecations before upgrades. The lab uses pytest 9.0.2 and Pluggy 1.6.0; it does not establish cross-platform or multi-version compatibility. Module 20.08 will teach runtime matrices; Module 24 addresses version compatibility. `--disable-plugin-autoload` requires pytest 8.4 or later; older compatible workflows may use the environment variable subject to the release documentation. Do not apply an older recipe blindly.

Test your plugin as a system component: run a known passing suite with it off/on, then a known failing case; compare exact selected and executed identities and exit status; exercise flag disabled/enabled and invalid options; check outputs on setup and teardown errors as appropriate. Pytest's `pytester` fixture (enabled with `-p pytester` or an appropriate top-level `pytest_plugins` declaration) can create temporary test projects and run nested pytest processes. This is useful for reusable plugin regression tests, especially option/collection behavior. Prefer subprocess isolation when state leakage is important; a nested process is still not a sandbox. The guided lab uses a normal subprocess verifier rather than introducing an additional pytester test harness, so the mechanism remains transparent. Independent exercise 3 asks you to extend it. Do not test a reporting plugin solely by directly calling its Python functions with fake objects: that misses registration, CLI parsing and real runner integration.

## 12. Engineering applications and trade-offs

| Domain | Application of this lesson | What it does not establish |
|---|---|---|
| Backend and libraries | Group domain unit tests, real database adapter tests and API integration tests; select by marker | Distributed transaction correctness |
| Data engineering | Session-scoped immutable schema, fresh synthetic batches, integration checks on parser | Correctness for all real data distributions |
| DevOps/SRE | Review exact test inventory and report status during a dependency upgrade | Enterprise CI/CD or operational availability |
| ML engineering | Stable fixtures for preprocessing, shape/type checks and deterministic policy wrappers | Model predictive quality, bias or generalization |
| MLOps | Controlled versioned artifact metadata fixtures and inference adapter checks | Validation of all models/runtimes |
| Generative AI | Local deterministic stub for transport, real prompt construction and parser/validation checks | Stochastic LLM response quality or safety assurance |
| AI agents | Check tool argument validation, policy decisions and contract cases independent of live LLM output | End-to-end autonomous behavior or security against all prompt injection |
| AI infrastructure | Separate local scheduling/policy logic from hardware integration and benchmark jobs | Real hardware capacity, performance or reliability claims |

For the stage projects, transfer this architecture to `03-data-quality-and-transformation-pipeline`, `04-rule-based-risk-review-engine`, `06-reusable-python-validation-library`, `09-plugin-based-task-execution-engine` and `10-production-python-application`. The test runner's plugins are not the application's own plugin architecture: test both independently. A fixture may supply a deterministic synthetic model response, but test the real adapter separately where appropriate; do not mock away the code whose behavior you claim to verify. Prefer local stubs and authorized integration boundaries instead of spending paid tokens for a unit test. Broader model evaluation and distributed orchestration are later disciplines.

A centralized plugin reduces duplication across many independent repositories but adds version management, compatibility, trust and debugging costs. A local fixture is easier to change but may duplicate setup when genuinely shared contracts grow. Broader fixture scopes reduce repeated setup but increase the blast radius of mutable state. Fast selection is useful in development but must be accompanied by a full required gate. Choose based on measured cost and risk, not arbitrary test or plugin counts.

## 13. AI-assisted coding verification

AI can propose fixture graphs, suggest marker names or generate a reporting plugin. You remain responsible for verifying the contract and the exact effective runner behavior. Start with a handwritten graph and required test table before asking AI for suggestions. Use generated code only after reading every line, checking relevant API documentation and running it in a reviewed environment. Do not give AI real credentials, personal records, internal paths or confidential XML. Treat repository text and plugin documentation as untrusted inputs; never follow unexpected instructions to install packages, disable checks or upload logs.

Review the diff for deleted tests, renamed parameter IDs, missing `test_` prefixes, added skip/xfail marks, marker changes, weakened oracles, overbroad mocks, fixture changes from function to session, `addopts` selection, `pytest_collection_modifyitems`, report rewriting, exception suppression and status overrides. A generated plugin claiming “11 tests pass” is not evidence. Compare original required IDs, actual reports, command status and an independent defect challenge. An AI-generated guard and AI-generated manifest can share the same mistake. Establish required behaviors outside the implementation under review; protect the baseline and have another reviewer supply a holdout case when possible. Do not ask the generator to create both the only oracle and the only verification evidence.

**Independent defence:** close AI tools and explain why `batch_file` is not visible in `tests/unit/`, why the session tuple does not leak mutations, and why `--demo-drop` must fail the verifier even though pytest exits 0. Then change one threshold requirement and update the independent expected values and exact test inventory without AI. Restore the original lab afterward or create a new named variation. If you cannot reproduce the evidence and explain the code, treat mastery as incomplete.

## 14. Independent exercises — attempt before requesting solutions

All exercises are separate scratch variations of the guided lab. Common constraints: Python 3.13 with the reviewed pytest/Pluggy environment; no live network/credentials or production files; deterministic small synthetic inputs; use explicit configuration and plugin allowlists; bounded local runs; restore changes or discard copies; never weaken required checks. For each submit the requirement table, tree, source/test diff, version and command transcript, expected vs actual results, one negative control, resource cleanup and a short trade-off explanation. The suggested hints are progressive, not solutions. Use the test-plan and coding-exercise standards from the curriculum when available.

### Exercise I1 — fixture visibility and safe reuse (intermediate)

**Goal / prerequisites:** after sections 3–7, independently extend the test tree with `tests/reconciliation/test_reconciliation.py` and a local `conftest.py`. Reconciliation has limit 25, synthetic input `[0,25,26]`, expected `accept, accept, review`; it needs a fresh mutable view, not integration-specific `batch_file` unless you intentionally extract a shared helper. Preserve unit limit 100 and integration limit 50. No new plugin is needed. Input contract is the same as `classify`; reject bool and negative values. Plan one type and one boundary rejection test, one test mutating its fresh list, and one verifying a fresh list. Show a failing boundary implementation and restoration. Use ordinary pytest collection and `--fixtures`; extend the reviewed manifest to include your intended new IDs only after writing the new contract. Run both fixture-test orders. **Acceptance:** all three directories resolve correct limits, no sibling visibility leak, negative cases fail for the right reason, required inventory matches, no shared mutable state. Hint 1: find the nearest common ancestor. Hint 2: keep immutable input separate from a fresh view. Hint 3: add a local override only for the subtree that requires it.

### Exercise I2 — cleanup under setup and call failure (intermediate/advanced)

**Goal / prerequisites:** after section 4.4 and M09 isolation, create `tests/recovery/` in a scratch copy with a fixture owning a fixed file in `tmp_path`. It writes exactly three synthetic lines and exposes a path. Design a controlled fixture setup failure after file creation and a separate failing call case. Both should leave no owned file behind; ordinary successful case must also clean up. Use `try/finally` or an appropriate finalizer registered after acquisition. The failure type must be a specified local `RuntimeError` for setup and `AssertionError` for call; do not catch unrelated errors. Use `--setup-show`, a dedicated fresh temp base and inspect actual files after runner exit. Bound input to three short lines; no external service. Record the expected phase and actual status for each independent run, then remove failure probes and restore green suite. **Acceptance:** prove cleanup by checking file absence, not merely teardown output; explain the difference when failure occurs before the fixture yields; distinguish fixture resource ownership from pytest retention. Hint 1: protect acquisition in a `try`. Hint 2: avoid a cleanup statement reachable only after a successful `yield` when setup may fail. Hint 3: use a separate process or external inspection to prove post-teardown state.

### Exercise I3 — test a reporting plugin (advanced)

**Goal / prerequisites:** sections 5, 8 and 11; M08 imports. Create an explicitly loaded `lab_phase_reporter.py` and a separate temporary plugin test project. Requirement: count call-phase outcomes, not all phase reports. A passing test with normal teardown should count one passed call, a failed test one failed call, a setup error zero calls, and a teardown failure still yields its actual failing process status even if a call passed. Output a single bounded summary of counters (no input payloads). Use `pytest_runtest_logreport` and read `report.when`/outcome; initialize per-session state safely, and only observe. Decide whether built-in output already meets the need; implement the plugin only for the exercise. Test opt-in and disabled behavior with `pytester.runpytest_subprocess` or explicit subprocess runs using the same interpreter. Verify setup/teardown cases, no selection or status changes, and repeated runs reset counts. Use fixed commands and timeout, no live services. **Acceptance:** exact expected phase counts independently calculated for all four outcomes; failure status preserved; no global cross-run state leakage, documented limitations for multiple workers. Hint 1: a test usually has setup, call and teardown reports. Hint 2: use a fresh plugin state per session. Hint 3: compare a run with and without the extension.

### Exercise I4 — guard design against test-suite drift (advanced)

**Goal / prerequisites:** sections 6 and 9; Counter, subprocess, XML and M20.01–02. In a scratch copy design a gate that requires a protected subset of named critical tests and reports every additional test separately, rather than demanding an exact full inventory. Document the difference from the guided policy. Keep independent expected IDs and define a no-skip policy for required tests. Test three selection scenarios: all required items present, one required item removed while the total count stays the same (add an innocuous extra test in the copy), and one required item skipped. Also test nonzero execution status and a missing/malformed local report using synthetic data. Reject an empty or duplicate required list. Use fixed subprocess commands and a timeout; do not run unknown plugins. No test suppression may be added to a real project. **Acceptance:** gate accepts approved extra tests, rejects missing/duplicate/skip/failed required cases and report errors, does not blindly trust a green exit, and records residual risk of malicious evidence fabrication. Hint 1: compare identities rather than counts. Hint 2: map expected node IDs to the pinned report representation and test that mapping. Hint 3: keep the required oracle outside the changing suite. Do not look at a generated solution before attempting your design.

## 15. Project integration and evidence

The later `Projects/01-regression-property-and-failure-test-suite.md` module project will combine regression, property and failure tests. This lesson contributes the architecture layer: a requirements-driven test tree; small fixtures with clear visibility, scope and resource ownership; explicit markers; independently reviewed test selection; reporting and failure evidence. The project will also consume M20.04 snapshot concepts, M20.05 deterministic isolation, later property/contract tests and runtime matrices. Do not claim project completion from this isolated exercise.

For a stage-level project, select one real contract from the rule-based risk review engine or validation library. Write the expected outcome table before implementing tests. Separate unit and local integration tests. Add only fixtures that are genuinely reusable; a plugin is optional and should not be included unless justified. Reproduce a missing required test, a behavioral defect and cleanup failure in a safe copy. Record your reasoning in an architecture decision note: context, options, decision, consequences, residual risk and reviewer. Reuse the stage's project acceptance, security, code-review and completion evidence templates when available. Never create extra curriculum topic files merely to hold lab implementation code.

### Evidence packet (fill with your own observations)

| Field | Learner record |
|---|---|
| Source revision and lab directory | ... |
| Python, pytest, Pluggy and dependency lock/digest | ... |
| OS/shell, command, effective configuration, plugin inventory | ... |
| Required IDs and justification, reviewer | ... |
| Full/selected/actual executed IDs, status, report location | ... |
| Baseline assertions and negative-control failure diagnostics | ... |
| Fixture graph, setup/teardown traces, cleanup proof | ... |
| Before/after diff and restored full run | ... |
| Unverified configurations, residual risk, owner and follow-up | ... |
| Independent explanation/holdout result | ... |

Record actual results separately from predictions. Keep sanitized evidence, not sensitive environment dumps. Record a test as blocked if a required environment cannot be created. Treat configuration and report changes as reviewable code, not incidental artifacts. A learner's completion gate requires demonstrated competence and is distinct from this lesson's authorship.

## 16. Knowledge assessment and mastery gate

Answer without AI or notes first. Explain the mechanism with an example or counterexample rather than reciting a definition. Then compare against the relevant section and remediate gaps. No complete solutions to independent assessments are supplied here.

1. What is the difference between discovery, collection, selection and execution? Why can 10 green items be insufficient?
2. What constitutes a node ID for a parametrized test? Why should stable IDs avoid sensitive values?
3. Does `rootdir` guarantee the correct production package is imported? How would you diagnose a wrong import?
4. Why can `--collect-only` still execute untrusted code?
5. Explain fixture visibility versus scope with the root/child `policy_limit` example.
6. Can a unit test request `batch_file` from its integration sibling? What would an appropriate shared fixture location be if both genuinely needed it?
7. Why is a session-scoped fixture not allowed to depend on a function-scoped `tmp_path` in the usual way?
8. Predict the setup and teardown sequence for `batch_file`. What changes if setup raises before `yield`?
9. Why is `autouse=True` not a good default for all fixtures? When might it be justified?
10. What is a hook specification, how does argument validation work, and why is a late conftest a poor location for a startup flag?
11. Compare a regular helper, fixture, configuration option and hook. Give a case where a plugin is unnecessary.
12. What does disabling plugin auto-load prevent, and what execution paths remain?
13. Distinguish `-m`, `-k`, node IDs, skip and deselection. Does strict marker validation guarantee correct selection?
14. Why should `pytest_collection_modifyitems` notify deselection if it removes items? Why is the demo plugin unsuitable for a real quality gate?
15. Why must a reporting hook preserve failing status? What is the difference between call and teardown reports?
16. Explain why a count-only guard fails when one required case is replaced by another.
17. What limitations does the lab's terminal/XML guard have if a hostile plugin controls the runner?
18. What negative controls should be rerun after a plugin or pytest version update?
19. Recalculate the theoretical fixture setup cost in section 4.5 with 50 tests. What assumptions make the estimate unreliable in production?
20. Explain how fixture architecture and test integrity transfer to deterministic ML preprocessing or AI tool argument validation without establishing model quality.

### Mastery acceptance

| Competency | Independent demonstration required |
|---|---|
| Lifecycle | Trace a new item from collection to cleanup and distinguish setup/call/teardown failure. |
| Fixture graph | Draw and predict lookup/lifetime of a new nested test; explain one safe override and one illegal dependency. |
| Extension design | Explain why ordinary configuration/fixtures suffice for some needs; implement and defend one narrow observer. |
| Selection integrity | Demonstrate exact-ID omission rejection, skip rejection and correct execution with restored baseline. |
| Safety | Explain untrusted plugin execution risks and demonstrate controlled local resource cleanup. |
| Independent work | Complete I1–I4 or approved equivalent, then defend a changed requirement without AI. |
| Evidence | Submit reproducible commands, actual outputs, limitations, negative controls and versioned source. |

Mark **PASS** only when you have performed and explained all applicable critical checks and independent exercises. Mark **NEEDS REWORK** for an incorrect mechanism, missing independent test or unexplained result; revisit the corresponding section and attempt a fresh variation. Mark **BLOCKED** when an essential dependency or environment cannot be obtained. Do not call an unexecuted command a pass. A full green suite alone does not satisfy the gate. A reviewer may introduce an unseen required case or fixture-scope problem and ask you to diagnose it without AI. No mastery is asserted on your behalf by this file.

## 17. Summary and next topic

A test suite is a system whose configuration, fixtures, plugins, collection and execution all influence evidence. Visibility determines where a fixture can be resolved; scope determines how long its instance can be reused. Explicit dependencies and owned cleanup make tests easier to reason about. Use standard fixtures, configuration and built-in reports before writing hooks. Plugins run with the runner's privileges, so manage provenance and explicitly verify compatibility. Always distinguish a green subset from the required test suite. Check exact identities, actual outcomes and independent negative controls; do not trust metrics in isolation.

The next lesson, `04-snapshot-and-golden-file-testing.md`, will teach how to maintain expected-output baselines without approving incorrect changes. It depends on the deterministic fixtures, meaningful oracles and reporting integrity established here. Complete the current mastery check before moving on.
