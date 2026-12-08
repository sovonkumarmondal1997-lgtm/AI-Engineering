# Project 09 — Plugin-Based Task Execution Engine

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`09-plugin-based-task-execution-engine/`](09-plugin-based-task-execution-engine/)  
**Level:** Integrated Python engineering — extensible architecture, interface design and controlled dispatch  
**Project type:** Local, synchronous CLI and trusted plugin library  
**Learning status:** Preview now; implement after prerequisite admission.  
**Specification revision:** 1.0 — proposed contract, subject to governance reconciliation.

## 1. Project overview

### Problem and motivation

Imagine a data engineering team maintains a small utility that performs several operations on a list of numbers. Initially, the utility has one function to calculate a total. Later, the team needs to count positive values, find a maximum and count records. A long conditional block in the command-line code works at first, but each new operation changes that central block and increases the risk of regressions. The team also needs to know exactly which operations are authorized, what input they accept and whether each execution actually succeeded.

Build a task execution engine that accepts a local, synthetic batch of named operations, validates its configuration, resolves each operation through an explicit registry of reviewed Python callables, invokes the selected implementation and returns one truthful result per admitted task. A new trusted operation can be added through its contract, implementation, registry declaration and tests without changing the execution loop or CLI dispatch logic. Failed tasks must never masquerade as successful ones. A configurable continuation policy determines whether later tasks run or are marked skipped.

A **task** is a request to perform one operation on a payload. A **plugin** is an interchangeable implementation of an operation satisfying a common interface. A **contract** states the shape and meaning of input, output and errors. A **registry** maps a stable identifier to a reviewed implementation. **Registration** deliberately adds a known implementation; **discovery** locates possible implementations and does not by itself authorize them. **Dispatch** selects and calls the implementation. **Failure containment** is the ability to handle a failure at a defined boundary without misreporting outcomes or unnecessarily stopping other work. It is not the same as isolation of memory, operating-system privileges or network access.

Use a local disposable workspace, synthetic numbers and trusted built-in functions only. No credentials, customer records, network requests, shell execution, external package publication or untrusted plugins. Importing Python code can execute that code with the process's authority. This project teaches controlled dispatch, not a sandbox, distributed scheduler or autonomous AI agent. All CLI outputs below are expected behavior after implementation, not measured application results.

## 2. Learning objectives and industry relevance

After completing the project and independently defending the implementation, you should be able to:

- Translate a variable-operation workflow into bounded tasks, explicit preconditions and observable postconditions.
- Explain the difference between a callable, a type annotation, a runtime contract, a plugin descriptor and a registry.
- Apply separation of concerns, dependency inversion and composition without introducing an unnecessary framework or metaclass.
- Build an immutable-by-public-interface registry with deterministic duplicate, unknown, disabled and version-mismatch handling.
- Separate syntactic configuration validation from per-task semantic validation; demonstrate no plugin execution after a fatal preflight error.
- Dispatch only explicitly admitted operations, validate outputs and distinguish expected domain errors, unexpected plugin errors and run-aborting failures.
- Maintain input-order results, precise counters and a deterministic continuation or stop policy.
- Write independent contract tests, registry tests, failure-containment tests, clean-install CLI tests and a targeted mutation test.
- Explain why type checks, exception catching and allowlisted dispatch are not security isolation; recognize import-time and supply-chain risks.
- Add a reviewed operation independently without editing the runner, record the architectural trade-offs and reproduce the result in a clean workspace.

| Domain | Transferable capability | Deferred depth |
|---|---|---|
| Software/backend engineering | Strategy/command dispatch, API contracts, dependency boundaries | Multi-user services, authorization systems, durable job queues |
| Data engineering | Configured transforms and deterministic batch outcomes | Distributed workers, transactional sinks, checkpointing |
| ML engineering | Replaceable preprocessing/evaluation components | Model hosting, GPU scheduling, experiment platforms |
| AI engineering | Explicit tool registry, schema admission, action-result contracts | LLM-driven tool selection, MCP, agent permissions, approvals |
| DevOps/SRE | Fail-fast policies, reproducible execution, safe diagnostics | Remote execution, process supervision, production SLOs |

Project 04 supplies the deterministic policy and outcome-accounting habit; Project 05 supplies the domain/service boundary; Project 06 supplies reusable validation and callable contracts; Projects 07–08 reinforce resource bounds and evidence integrity. Reuse the ideas rather than assume code or schemas from those specifications are available. Project 09's new emphasis is extensibility at a stable dispatch boundary. Project 10 may reuse the accepted registry design only after reviewing actual compatibility and evidence. Later agent-tool registries can reuse this pattern but must add independent authorization, data handling and isolation controls.

## 3. Prerequisites and learning sequence

The roadmap's mandatory prerequisites are **Modules 01–13, 16–18, 20, 22–23**. Module 26 is optional dynamic depth. The location of this file in Module 00 does not waive these prerequisites. Consult the stage tracker and remediate missing evidence before implementing. Concurrency is not required for this sequential engine.

| Module | Competency | Independent admission demonstration |
|---|---|---|
| 01 — Computational Thinking and Program Design | Requirements, state, trace | Trace a batch with one failure and a skipped successor. |
| 02 — Python Core Language and Data Types | Dictionaries, tuples, identity | Explain why a tuple of mutable objects would not make payloads deeply immutable. |
| 03 — Control Flow and Iteration | Branching, iteration and invariants | Hand-trace continue versus stop behavior. |
| 04 — Functions, Scope and Functional Programming | Callables, pure functions, composition | Pass two different functions to one executor and predict outputs. |
| 05 — Problem-Solving, Collections and Algorithmic Habits | Lookup, complexity and aggregation | Explain dictionary lookup versus a linear search through plugins. |
| 06 — Exceptions, Validation and Resource Management | Specific exception handling, cleanup | Distinguish a caught domain exception from an interruption. |
| 07 — Text Files, Structured Data and CLI Programs | CLI, files, exit codes | Write a small CLI with distinct stdout, stderr and exit status. |
| 08 — Modules, Packages, Dependencies and Code Quality | Imports, packaging, environments | Explain when module-level code executes; import a locally installed package. |
| 09 — Testing and Systematic Debugging | Test oracles, boundary tests | Write a test that fails for a deliberately wrong return value. |
| 10 — Object-Oriented Programming and Data Modelling | Frozen data models, composition | Create a small immutable record with scalar or tuple fields. |
| 11 — Python Typing and Interface Contracts | Callable types, protocols, structural typing | Explain why annotation presence is not runtime enforcement. |
| 12 — Iterators, Generators, Decorators and Context Managers | Callable wrappers, lifecycle | Demonstrate cleanup with a context manager and explain explicit registration. |
| 13 — Advanced Python Data Model and Object Design | Object behavior and representation | Explain how a callable object and ordinary function may share a call contract without being the same type. |
| 16 — Software Design Principles, Patterns and Library API Design | Plugins, registry, dependency inversion, ADRs | Refactor a conditional dispatcher into a registry with characterization tests. |
| 17 — Secure Python Coding | Input boundaries and safe configuration | Reject an arbitrary module path and explain import authority. |
| 18 — Production Habits for Python Programs | Reproducibility and review evidence | Record an exact environment and a safe failed command. |
| 20 — Advanced Testing and Test Architecture | Contract tests, doubles and fault injection | Inject a raising callable and show that it is invoked exactly once. |
| 22 — Packaging, Distribution and Publishing | Wheel and entry points | Build/install a local wheel, explain discovery versus loading. |
| 23 — Code Reading, Refactoring and Code Review | Regression-safe extension | Review a diff that silently changes duplicate policy and identify the regression. |
| 26 — Metaprogramming and Dynamic Python (optional) | Introspection, explicit registries and dynamic risks | Explain why a declarative identifier is safer than unrestricted import or eval. |

Important lesson anchors (original module directories):

- Module 11: `06-protocols-interfaces-and-dependency-inversion.md`, `07-structural-vs-nominal-typing-and-protocol-test-doubles.md`.
- Module 16: `09-plugin-and-registry-patterns.md`, `15-dependency-injection-without-overengineering.md`, `16-api-contracts-and-architecture-decision-records.md`; project `01-refactor-a-plugin-based-task-runner.md`.
- Module 22: `03-entry-points-and-console-scripts.md`, `04-plugin-architectures-with-entry-points.md`, `11-build-install-smoke-test-and-release-checklist.md`; project `01-build-and-install-a-local-wheel.md`.
- Module 26 (optional): `09-eval-exec-and-their-risks.md`, `11-prefer-explicit-registries-over-unnecessary-metaprogramming.md`.

Reuse Computer Fundamentals knowledge of process address spaces, OS permissions, filesystem paths, memory and terminal execution. Explain why two Python functions in one process do not have separate OS identities. Before writing code, record the above no-AI admission evidence, a manual trace of §8 and an initial dependency diagram. Reading the brief does not demonstrate mastery.

## 4. Requirements and scope

| ID | Functional requirement | Observable acceptance |
|---|---|---|
| FR01 | Validate local configuration and precedence before dispatch | Malformed TOML, missing/extra keys and invalid global settings reject the run; zero handler calls. |
| FR02 | Define versioned task, plugin and result contracts | Exact input/output validation; incompatible API version rejected. |
| FR03 | Explicit registration of reviewed built-ins | Only source-controlled declarations are registered; no arbitrary import path accepted. |
| FR04 | Deterministic registry conflict policy | Any duplicate plugin ID rejects construction; no first/last-wins overwrite. |
| FR05 | Configurable enabled subset | Unknown configured enabled ID rejects preflight; disabled known task becomes rejected, without call. |
| FR06 | List available operations | Sorted known IDs and enabled flags; no task invocation. |
| FR07 | Validate and resolve tasks | Unknown or disabled plugin and invalid payload each produce stable rejection reasons. |
| FR08 | Sequential dispatch and validated return | Exactly one call per eligible task; only validated returns become success. |
| FR09 | Classify plugin failures | Domain and ordinary unexpected exceptions produce failed results; invalid returned value is a contract failure. |
| FR10 | Apply continuation policy | Continue after eligible local failure or stop and mark remaining tasks skipped; preserve order. |
| FR11 | Reconcile and serialize outcome | Counts match admitted tasks and terminal states; fixed JSON schema and exit codes. |
| FR12 | Demonstrate extension and verification | New trusted plugin passes contract tests; runner/CLI logic unchanged; clean installation and ADR evidence. |

| ID | Non-functional requirement | Verification |
|---|---|---|
| NFR01 | Local, non-admin, no runtime network or subprocess | Source review and negative tests; no claim of enforced OS sandbox. |
| NFR02 | Reproducible deterministic built-ins and ordering | Same config, version and policy produce equivalent JSON. |
| NFR03 | Bounded admitted work and input size | Config, task, vector and registry limits enforced. |
| NFR04 | Fail closed for unknown code and incompatible contracts | Denied IDs never reach a handler; registry startup atomic. |
| NFR05 | Safe diagnostics | No raw payloads, exception strings, traceback or environment dumps in default CLI output. |
| NFR06 | Maintainability | Dependencies and ownership documented; adding a reviewed function does not edit runner branching. |
| NFR07 | Testability | Inject registry, environment, fakes and streams; isolate tests. |
| NFR08 | Installability | Build local wheel and verify import/console entry outside checkout on claimed versions. |
| NFR09 | Evidence honesty | Expected versus observed outcomes, actual tool versions, limitations and unresolved defects recorded. |

**Core scope:** integer-list operations, synchronous execution, config-defined batches, standard-library runtime, trusted explicit registry, local output. Optional metadata-only discovery exercise after core acceptance; no automatic import or installation. Non-goals: concurrency, retries, remote/API tasks, dynamic code strings, arbitrary imports, hot reload, persistent execution state, external side effects, per-task hard deadlines, real security isolation, production deployment. Do not add databases, web frameworks, cloud services or a plugin framework to solve a four-function problem.

## 5. Technology stack and environment

| Technology | Purpose |
|---|---|
| CPython 3.12 and 3.13 | Proposed compatibility baseline, not claim of newest versions |
| `dataclasses` and `typing` | Frozen records and static callable contracts |
| `collections.abc`, `types.MappingProxyType` | Callable/mapping concepts and read-only registry view |
| `tomllib` | Read TOML 1.0 configuration |
| `argparse`, `json`, `sys`, `os`, `pathlib`, `re` | CLI, output encoding, environment, path and lexical checks |
| `time.perf_counter_ns`, `statistics` | Local timing observation, if measured |
| `importlib.metadata` | Optional installed entry-point metadata inspection; not required core |
| pytest | Development-only test suite, parametrization and fault injection |
| setuptools, build, pip, venv | src-layout packaging, local wheel and installation |

Use a non-administrator account, local temporary workspace and virtual environment; no paid services, no production files, no package upload. Use Python 3.12.x or 3.13.x and record the exact patch and OS. Proposed development ranges: `pytest>=8,<9`, `setuptools>=68`, `build>=1,<2`; resolve and record actual approved versions and hashes if available. These ranges are not a lockfile or security guarantee. Prefer preapproved local wheel archives; external package retrieval requires approval. Do not change global Python or install a package named after an example without verifying provenance. A conservative starting budget is 256 MiB free disk and 512 MiB available RAM (planning guidance, not measured requirement); abort on resource pressure.

POSIX development example (commands run from the project root after files exist):

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e '.[test]'
.venv/bin/python -m pip check
.venv/bin/python -m pytest -q
.venv/bin/python -m taskengine.cli --help
```

On Windows use `py -3.12 -m venv .venv` and `.venv\Scripts\python.exe` in place of the POSIX executable. Use approved `--no-index --find-links` wheel directory or an explicitly approved index; editable install is convenient for development but not proof of wheel correctness. Record exact commands and actual statuses. A fresh wheel install is mandatory before project acceptance.

## 6. Architecture and original repository structure

### 6.1 Original structure (unchanged)

```text
09-plugin-based-task-execution-engine/
├── .env.example
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── taskengine/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── contracts.py
│       ├── plugins.py
│       ├── registry.py
│       └── runner.py
└── tests/
    ├── test_contracts.py
    ├── test_plugin_isolation.py
    ├── test_registry.py
    └── test_runner.py
```

Do not add a mandatory tracked configuration file, plugin directory, CI workflow or fixture file absent from the original tree. Local `.taskengine-lab/tasks.toml` and test fixtures are generated disposable inputs. Keep examples in README and tests. The sibling `09-plugin-based-task-execution-engine.md` is the specification, not a file inside the repository.

### 6.2 Runtime data flow

```text
Operator + synthetic TOML + environment/CLI policy
                 |
                 v
            cli.py (composition root)
                 |
         config.py: validate/preflight
                 |
                 +---- trusted declarations from plugins.py
                 |                   |
                 v                   v
           registry.py: validate all descriptors, enabled subset
                 |
                 v
          runner.py: ordered dispatch loop
                 |
           resolve --> input contract --> invoke trusted handler
                                             |
                             return/exception + output contract
                                             |
                 <---- terminal task result-+
                 |
         reconcile, serialize JSON, return status
```

`contracts.py` owns data models, callable type and shared invariants; all other domain modules may import it. It does not import CLI, registry or implementations. Static dependencies: CLI → config, plugins, registry, runner, contracts; config → contracts; plugins → contracts; registry → contracts; runner → registry, contracts. Registry receives declarations rather than importing plugins; runner receives a registry rather than constructing it. `__init__.py` has no eager registration or operational side effects. No circular dependencies. CLI is the composition root: it wires concrete dependencies together and owns final presentation. The runner is not an authorization boundary against hostile Python.

### 6.3 Component and interface contracts

Signatures below specify intended interfaces, not complete implementations. Exact data definitions follow in §7.

| File | Responsibility | Proposed interface |
|---|---|---|
| `contracts.py` | Frozen records, lexical/type guards, callable alias, stable error/result enums, invariants | `PluginHandler = Callable[[tuple[int, ...]], int]`; `valid_values(raw: object) -> tuple[int, ...] \| None`; `valid_result(value: object) -> bool`; `PluginDomainError(code)` |
| `plugins.py` | Four pure, reviewed integer-list operations and explicit descriptor tuple | `sum_values(values) -> int`, `count_positive(values) -> int`, `maximum(values) -> int`, `count(values) -> int`; `builtin_plugins() -> tuple[PluginSpec, ...]` |
| `registry.py` | Validate descriptors and enabled IDs; expose immutable-by-public-interface resolution | `build_registry(specs, enabled) -> Registry`; `Registry.resolve(plugin_id) -> PluginSpec` (raises controlled lookup error); `Registry.entries() -> tuple[PluginListing, ...]` |
| `config.py` | Bounded file reading, strict schema, canonical immutable tasks, policy precedence | `load_config(name, root, env, override=None) -> EngineConfig`; `parse_config(text, env, override=None) -> EngineConfig` |
| `runner.py` | Run prevalidated batch using injected registry; classify results and reconcile | `run_tasks(config: EngineConfig, registry: Registry) -> RunReport`; private `execute_one(task, registry) -> TaskResult` |
| `cli.py` | `list`, `run`, arguments, dependency construction, JSON, exit mapping | `main(argv: list[str] \| None = None) -> int`; injectable helper `execute(argv, *, root, env, stdout, stderr) -> int` (root is a test seam, not user CLI input) |
| `__init__.py` | Minimal regular package initialization | Package docstring; optional version constant consistent with metadata, no imports that execute tasks. |

Keep errors in `contracts.py`: `ConfigError`, `RegistryError`, `PluginLookupError`, `PluginDomainError`, `RunAborted` with safe enumerated codes, not raw exception details. Functions may have docstrings explaining exact assumptions. A type alias is useful for static tooling but does not guarantee callable behavior at runtime. `callable()` is an admission sanity check, not proof of signature or trust. Contract tests invoke reviewed handlers on known inputs; runtime checks verify the return on each invocation.

| Supporting file | Intended content and verification |
|---|---|
| `.env.example` | `TASKENGINE_CONTINUE_ON_ERROR=0`; harmless example, no automatic dotenv loading. |
| `.gitignore` | Ignore `.venv/`, `.env`, `.taskengine-lab/`, caches, `build/`, `dist/`, `*.egg-info/`; inspect tracked secrets separately. |
| `README.md` | Setup, create local synthetic config, list/run commands, expected examples, limits and recovery. |
| `acceptance-criteria.md` | FR/NFR traceability, tests, observed evidence, defects and gates before release. |
| `architecture-and-decisions.md` | Dependency map, trust boundaries, ADRs and alternative designs. |
| `learning-notes.md` | Manual traces, no-AI work, debugging history, changes and actual observations. |
| `pyproject.toml` | Build/project metadata, console entry point and test dependencies; verify wheel locally. |
| `tests/test_contracts.py` | Models, strict scalar and vector guards, known handler contract and bad returns. |
| `tests/test_registry.py` | Duplicate, unknown, disabled, version, defensive copy and sorted listing. |
| `tests/test_plugin_isolation.py` | Raising/failing handlers, no invocation of denied handlers, continuation, fatal interruption and no sandbox claim. |
| `tests/test_runner.py` | Order, counts, fail-fast, config and CLI integration, subprocess installed-package tests in controlled workspace. |

## 7. Data, plugin and result contracts

### 7.1 Versioned configuration schema

Core input is a local UTF-8 TOML document with exact top-level keys `schema_version`, `enabled_plugins`, `tasks`, optional `continue_on_error`. No other top-level or task keys. `schema_version` is exact integer `1`; booleans are not integers for this contract. `enabled_plugins` is a list of distinct canonical plugin IDs, length 0–16. Empty list explicitly enables none. `tasks` is a list of tables (0–32), each exactly `id`, `plugin`, `values`. `tasks = []` is the valid empty batch representation. No other sources supply plugin names or task payloads. `continue_on_error`, if present, is an exact TOML Boolean. Reject unknown keys rather than silently accepting typos.

Identifiers must match ASCII regex `[a-z][a-z0-9-]{0,31}` using full match; case-sensitive, no trimming, no normalization, no dot/slash/colon, no Unicode confusables. Task IDs must be unique across the whole batch. Malformed identifiers or duplicate IDs are global structural failures. A valid lexical plugin ID may be unknown or disabled; resolution is deliberately per task, not global failure. The enable-list itself must name only known registered plugins; unknown enable-list IDs are fatal preflight errors. All validation and registry construction complete before the first handler call.

Task `values` is valid only if the TOML object is a list of 0–64 items, each with `type(x) is int` and `-1_000_000 <= x <= 1_000_000`. Reject floats, bools, dates, strings, nested arrays/tables and out-of-range integers. No numeric coercion. Missing `values` is a structural failure; present but invalid `values` is a task-local rejection. Convert valid lists to tuples; convert invalid payloads to a `None` marker without retaining the invalid raw object in the task. Never expose raw untrusted dictionaries to plugins. Empty tuple is valid; semantics are operation-dependent.

### 7.2 Records and registry metadata

Use frozen dataclasses with fields containing scalars, tuples or reviewed function references. Frozen dataclasses prevent normal field assignment, not all possible mutation of referenced objects or hostile code.

| Model | Fields and invariant |
|---|---|
| `TaskRequest` | `id: str`, `plugin: str`, `values: tuple[int, ...] \| None`; constructed only through validated config or equivalent trusted factory. |
| `PluginSpec` | `id: str`, `api_version: int`, `handler: PluginHandler`, `empty_error: str \| None`; canonical ID, exact API version 1, reviewed synchronous function, empty-error declaration either `None` or `EMPTY_VALUES`. |
| `PluginListing` | `id: str`, `api_version: int`, `enabled: bool`; no callable or module path in public listing. |
| `EngineConfig` | `schema_version: int`, `enabled_plugins: tuple[str, ...]`, `continue_on_error: bool`, `tasks: tuple[TaskRequest, ...]`; global schema valid. |
| `TaskResult` | `id: str`, `plugin: str`, `status: str`, `value: int \| None`, `error_code: str \| None`; enforce status/field rules below. |
| `RunReport` | Ordered `tuple[TaskResult, ...]`, policy Boolean and summary counts; counts derived from results, not manually supplied. |

Registry initialization builds a fresh private dict from reviewed `PluginSpec` declarations, refuses duplicate IDs before publishing, checks API version, callable and empty-error declaration, then creates a `MappingProxyType` view over that private dict and a `frozenset` of enabled IDs. Never expose the backing dict. Copy caller-owned inputs; a proxy over a caller-owned mutable dict is not a snapshot. The registry has no public register/unregister method after construction. Registration here means declaring descriptors and building a fresh registry at startup. `entries()` returns a sorted tuple of listing records for all known plugins; `resolve()` returns a descriptor only when known and enabled. A handler's referenced state could still mutate; only stateless trusted functions are permitted in the core. Do not claim frozen dataclasses or proxies enforce security against code running in the same process.

### 7.3 Built-in plugin table

All four are reviewed local functions accepting an immutable integer tuple and returning an exact integer. They do not access files, environment, network, globals that mutate, random state, clocks, or subprocesses. Each must work with the validated bounds and must not print. The output guard accepts `type(value) is int` within `[-64_000_000, 64_000_000]`. This is a common envelope; independent semantic tests must also verify each operation's meaning (an in-range wrong sum is still a bug).

| Plugin ID | Function | Mathematical meaning | Empty tuple |
|---|---|---|---|
| `sum` | `sum_values` | Sum of every element, including negatives | `0` |
| `count-positive` | `count_positive` | Count of elements strictly greater than zero | `0` |
| `maximum` | `maximum` | Largest signed integer, not absolute magnitude | Raises `PluginDomainError("EMPTY_VALUES")` |
| `count` | `count` | Number of elements, including zero and negatives | `0` |

`PluginDomainError` is reserved for expected domain failures. The `maximum` descriptor declares `empty_error="EMPTY_VALUES"`; all other core descriptors declare `None`. The runner recognizes a domain exception only when the tuple is empty and the code exactly matches the descriptor’s non-null declaration. A normal return when a declared empty error was required, or any other domain exception, becomes `OUTPUT_CONTRACT`. This keeps name-specific rules outside the runner. An ordinary unexpected exception such as `RuntimeError` becomes `PLUGIN_EXCEPTION`; do not output its message, repr or traceback. Errors in the engine itself are not reclassified as plugin exceptions; the invocation try block surrounds only the handler call. Failure containment applies to ordinary cooperative, reviewed handlers, not hangs or side effects.

### 7.4 Terminal result contract

| Status | `value` | `error_code` | Meaning |
|---|---|---|---|
| `SUCCEEDED` | valid integer (including 0) | null | Eligible handler returned a validated value. |
| `REJECTED` | null | `UNKNOWN_PLUGIN`, `DISABLED_PLUGIN` or `INVALID_VALUES` | No handler was called. |
| `FAILED` | null | `EMPTY_VALUES`, `PLUGIN_EXCEPTION` or `OUTPUT_CONTRACT` | Handler called but no valid result. |
| `SKIPPED` | null | `STOP_POLICY` | Earlier task rejected or failed in stop mode; no resolution or call. |

Resolution precedence for a non-skipped task: unknown → disabled → invalid values → invoke → classify return/exception. If two issues coexist, first reason wins. No task with a rejected payload reaches a handler. If stop mode is selected, the first FAILED or REJECTED result triggers skip for all later rows, even those that would otherwise reject. `SKIPPED` is not successful, failed or rejected; it has its own count. A successfully returned zero is not false success or failure merely because it is falsy. Fatal aborts have no complete report; do not manufacture terminal statuses for unprocessed tasks.

## 8. Command contract and worked examples

### 8.1 CLI behavior

| Command | Meaning |
|---|---|
| `taskengine --help` | Help only; no configuration read or handler call. |
| `taskengine list --config tasks.toml` | Validate config and registry, print all known plugins sorted, no task invocation. |
| `taskengine run --config tasks.toml` | Execute under effective policy. |
| `taskengine run --config tasks.toml --continue-on-error` | Explicit continuation override. |
| `taskengine run --config tasks.toml --stop-on-error` | Explicit stop override. |

The two override flags are mutually exclusive and valid only with `run`. `--config` is required for list/run and accepts a simple `.toml` filename within `.taskengine-lab` under the current working directory, not an arbitrary path. Module invocation `python -m taskengine.cli ...` must also work. Use `argparse` without abbreviation and a controlled parser error handler that emits fixed usage/error codes without reflecting arbitrary argument text; configure explicit defaults (`None` for absent policy flag), validate before executing. If no subcommand, exit 2. Help is conventional text; machine-readable successful list and completed run output are single JSON documents on stdout, followed by newline. No progress lines in stdout. Stable key ordering, compact separators, `allow_nan=False`, UTF-8-compatible ASCII escaped output (`ensure_ascii=True`). Illustrations are pretty-printed for readability; tests compare parsed values and verify canonical serialized bytes separately.

| Exit | Meaning | stdout |
|---:|---|---|
| 0 | list/help success, or completed run with every task successful (including empty batch) | JSON (help is text) |
| 1 | Completed run has one or more failed/rejected/skipped tasks | Full reconciled JSON report |
| 2 | Invalid CLI, config, path admission or registry construction | No report; safe stderr diagnostic or argparse usage |
| 3 | Fatal engine, resource, handler `SystemExit` or I/O failure | No intentionally emitted complete report if failure precedes serialization; partial stdout possible on write failure |
| 130 | Keyboard interruption handled by CLI, best effort | No intentionally emitted complete report if interrupted before writing; partial stdout possible during output |

A successful list exit does not imply tasks would succeed. Consumers must check both exit status and complete valid JSON; a pipeline may lose producer status unless shell behavior is accounted for. No automatic retry, since even trusted extensions might have side effects and retry safety is not established.

### 8.2 Canonical synthetic fixture

Create `.taskengine-lab/` in a disposable project workspace, then save the following as `tasks.toml` inside it. These are fictional tasks with no external resources. The deliberately unknown/disabled and invalid-value requests are valid structural configuration; they exercise per-task failure policy.

```toml
schema_version = 1
enabled_plugins = ["sum", "count-positive", "maximum"]
continue_on_error = true

[[tasks]]
id = "t1"
plugin = "sum"
values = [2, -3, 5]

[[tasks]]
id = "t2"
plugin = "maximum"
values = []

[[tasks]]
id = "t3"
plugin = "missing"
values = [1]

[[tasks]]
id = "t4"
plugin = "count-positive"
values = [0, -4, 7, 2]

[[tasks]]
id = "t5"
plugin = "sum"
values = [true, 2]

[[tasks]]
id = "t6"
plugin = "maximum"
values = [-8, -2]

[[tasks]]
id = "t7"
plugin = "count"
values = [9, 0]

[[tasks]]
id = "t8"
plugin = "sum"
values = []
```

Expected list output (independent of task results):

```json
{
  "api_version": 1,
  "plugins": [
    {"id": "count", "api_version": 1, "enabled": false},
    {"id": "count-positive", "api_version": 1, "enabled": true},
    {"id": "maximum", "api_version": 1, "enabled": true},
    {"id": "sum", "api_version": 1, "enabled": true}
  ]
}
```

Manually derive the complete expected run report under continuation mode. `2 - 3 + 5 = 4`; two values are strictly positive in t4; `max(-8,-2) = -2`; empty sum is 0; t2 is invoked but fails. t3, t5, t7 are never invoked.

```json
{
  "schema_version": 1,
  "continue_on_error": true,
  "summary": {"total": 8, "succeeded": 4, "failed": 1, "rejected": 3, "skipped": 0},
  "results": [
    {"id": "t1", "plugin": "sum", "status": "SUCCEEDED", "value": 4, "error_code": null},
    {"id": "t2", "plugin": "maximum", "status": "FAILED", "value": null, "error_code": "EMPTY_VALUES"},
    {"id": "t3", "plugin": "missing", "status": "REJECTED", "value": null, "error_code": "UNKNOWN_PLUGIN"},
    {"id": "t4", "plugin": "count-positive", "status": "SUCCEEDED", "value": 2, "error_code": null},
    {"id": "t5", "plugin": "sum", "status": "REJECTED", "value": null, "error_code": "INVALID_VALUES"},
    {"id": "t6", "plugin": "maximum", "status": "SUCCEEDED", "value": -2, "error_code": null},
    {"id": "t7", "plugin": "count", "status": "REJECTED", "value": null, "error_code": "DISABLED_PLUGIN"},
    {"id": "t8", "plugin": "sum", "status": "SUCCEEDED", "value": 0, "error_code": null}
  ]
}
```

Expected exit 1. Exactly five handler calls in order: t1, t2, t4, t6, t8. There is no actual run result until implementation. When the stop flag is provided, t1 succeeds, t2 fails, t3–t8 all become SKIPPED with `STOP_POLICY`, `value=null`, unchanged task IDs and plugin IDs. Two calls, six skipped, exit 1. When `count` is added to the enabled subset under continuation, t7 succeeds with 2; six calls total, five succeeded, one failed, two rejected, zero skipped. Empty batch with valid registry returns zero for all summary fields, an empty results array and exit 0. A duplicate task ID anywhere rejects the entire configuration before invocation even if the duplicate follows a task that would fail.

| Scenario | Total | Success | Failed | Rejected | Skipped | Calls | Exit |
|---|---:|---:|---:|---:|---:|---:|---:|
| Canonical continuation | 8 | 4 | 1 | 3 | 0 | 5 | 1 |
| CLI stop override | 8 | 1 | 1 | 0 | 6 | 2 | 1 |
| Enable `count` | 8 | 5 | 1 | 2 | 0 | 6 | 1 |
| Empty batch | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## 9. Configuration, resource limits and admission

### 9.1 Precedence and limits

Effective policy is explicit CLI override > `TASKENGINE_CONTINUE_ON_ERROR` environment > TOML `continue_on_error` > default false. Environment accepts only exact strings `"0"` and `"1"`; unset means absent, empty/other values invalid. Validate every provided source even if overridden; invalid environment cannot be hidden by a CLI flag. Accept only exact bool/None for the programmatic override seam. Never auto-load `.env` or silently fall back after an invalid source. `list` validates environment and configuration too, but never runs tasks. Global config errors should have safe fixed diagnostic code and no raw config data.

| Resource | Proposed hard admission limit |
|---|---|
| Local configuration | 65,536 bytes; read at most limit + 1, reject oversize; strict UTF-8, no BOM |
| Task count | 32 |
| Plugin declarations / enabled IDs | 16 each |
| ID | 1–32 ASCII characters under exact grammar |
| Vector length | 64 integers |
| Integer magnitude | 1,000,000 |
| Handler return | exact int, magnitude ≤ 64,000,000 |
| Output | At most 32 result rows; serialize compact complete report, reject if encoded JSON exceeds 16,384 bytes before writing |
| Retries / external requests | 0 |

The limits bound admitted input and compliant built-ins, not CPU/memory or wall-clock consumption by arbitrary Python code. TOML can allocate intermediate objects and parse nested input; size bounds are not a proof of parser safety. Handle decoding/parse/recursion errors as config errors, MemoryError as fatal if reporting remains possible; never claim hostile-input resilience beyond the lab. Do not attempt to exhaust host memory as a test.

### 9.2 File admission procedure

The root is the fixed `.taskengine-lab` under the current authorized working directory. `--config` must match `[a-z][a-z0-9-]{0,31}\.toml` using ASCII full match; reject absolute paths, traversal, separators, dotfiles, user home aliases and Windows device paths (also explicitly reject reserved Windows base names `con`, `prn`, `aux`, `nul`, `com1`–`com9`, `lpt1`–`lpt9`). Require an existing non-symlink directory and a non-symlink regular file directly inside it; verify resolved containment; open in binary read-only mode in a context manager and read at most 65,537 bytes. Reject missing or unsafe path as exit 2; unexpected read errors after admission as exit 3. Check file type before opening, use controlled local filesystem only; checks do not eliminate TOCTOU races or hardlink aliases. Do not run against adversarial/shared directories. No writes to source inputs; no automatic directory creation by the engine. Tests create files under temporary roots and check input byte equality after execution. If a path feature cannot be safely exercised on a platform, document the limitation and use an authorized platform for the test.

### 9.3 Trust and discovery

The trust boundary is the reviewed source and installed distribution, not a config field. A string such as `os.system` is not an operation ID and must not be imported or evaluated. A valid ID such as `shell` is still unknown unless explicitly reviewed and registered; do not provide shell execution as an extension. Do not use `eval`, `exec`, arbitrary `getattr`, arbitrary `importlib.import_module`, pickle or shell commands to dispatch. Config can only narrow the enabled subset of reviewed declarations. Test with an injected spy registry/handler to demonstrate denied requests do not invoke code.

Core discovery means enumerating the explicit registry via `list`. Optional Module 26 extension: inspect installed distribution entry-point **metadata only** using `importlib.metadata.entry_points(group="taskengine.plugins")` in a disposable approved environment; metadata discovery does not call `EntryPoint.load()`. Explain package-name, distribution version, entry-point group, name, value and contract version. Compare this design with explicit registration in an ADR. If later implementing trusted dynamic loading, require a separate approved change and reviewed distribution artifact/hash, exact version, group/name/value allowlist and conflict check before load; metadata is not proof of trust, and even a reviewed `.load()` executes code. Reject ambiguous candidates; do not scan arbitrary folders, install automatically, or import unknown code. Core acceptance does not require executing external plugins. Do not change the original tree for this optional discussion.

## 10. Algorithms, state and correctness reasoning

### 10.1 Registry construction and validation

```text
require no more than 16 descriptors
new local dictionary = {}
for each trusted descriptor:
    validate exact ID grammar, API version 1, callable presence, empty-error declaration
    if ID already in dictionary: reject entire construction
    insert descriptor
validate enabled list shape, uniqueness and membership in dictionary
publish registry with read-only view of private dictionary and immutable enabled set
```

Preconditions: descriptors originate from reviewed source; limits and schema are enforced. Postconditions: exactly one descriptor per registered ID, enabled IDs subset of registry keys, no partially published registry on failure. Invariant after k accepted declarations: dictionary contains exactly k unique IDs and no conflicting declaration has been silently overwritten. Loop terminates after at most 16 declarations. Do not convert the sequence into a dict comprehension before duplicate detection or rely on arbitrary discovery order.

### 10.2 Task execution and reconciliation

```text
load and validate complete configuration
build and validate registry from trusted declarations
if list: return sorted listing without task execution
results = []
stopped = false
for task in config.tasks in input order:
    if stopped: append SKIPPED(STOP_POLICY); continue
    resolve known/enabled descriptor or append corresponding REJECTED
    if resolved and invalid values: append REJECTED(INVALID_VALUES)
    if resolved and valid values:
        invoke handler exactly once with tuple inside narrow exception boundary
        if expected domain error: append FAILED(EMPTY_VALUES)
        else if invalid domain error: append FAILED(OUTPUT_CONTRACT)
        else if ordinary exception: append FAILED(PLUGIN_EXCEPTION)
        else if normal return violates output envelope or required empty-error declaration: append FAILED(OUTPUT_CONTRACT)
        else: append SUCCEEDED(valid integer)
        fatal exceptions abort instead of appending an invented result
    if latest status is FAILED or REJECTED and policy is stop: stopped = true
reconcile all results and counts
serialize full report, enforce output bound, write, return appropriate code
```

This is control-flow pseudocode, not Python syntax. Ensure mutually exclusive branches append once; use an `execute_one` helper returning a single result or raising a fatal error. `MemoryError` must bypass ordinary `except Exception` handling; `SystemExit` from a handler must become a run-aborting error, not a success exit even if its code is 0; `KeyboardInterrupt` must propagate to the CLI interrupt boundary; do not catch arbitrary `BaseException` to continue. `RecursionError` raised by a handler is an ordinary unexpected exception in this educational design unless resource health indicates abort; fatal failures elsewhere are not task-local. CLI catches controlled errors and ordinary fatal engine errors at the outer boundary, emits fixed codes; it must not retry, return success on error or suppress interruption. No reliable recovery guarantee after process crash or out-of-memory failure.

| State | Allowed next state | Handler invoked? |
|---|---|---|
| Pending | Skipped | No |
| Pending | Rejected | No |
| Pending | Running | Yes, once |
| Running | Succeeded or Failed | Already invoked |
| Any nonterminal | Whole-run fatal abort | Possibly; no complete report |

For completed runs, after processing k admitted tasks, `len(results) == k`; order and ID match the first k inputs; every status is exactly one of the four; once stopped, all subsequent results are skipped. At completion:

`total = succeeded + failed + rejected + skipped = len(tasks)`  
`handler_calls = succeeded + failed` (for a normally completed run with ordinary handler returns/exceptions).

Proof sketch: initially all counts are zero. Each iteration adds one terminal result (unless fatal abort, which exits without a report). Its status adds one to exactly one count. The sum increases by one; induction yields conservation. Stop policy never returns to running, so no later call is possible. Termination assumes compliant handlers terminate; finite loop bounds do not make untrusted or hanging handlers terminate. No rollback of arbitrary side effects is promised. Validate counts by deriving them from terminal records and checking order and exact field invariants before serialization. Never use `assert` as the only input guard; assertions can be removed under optimized execution.

### 10.3 Small guided experiment (not the engine implementation)

Type this manually. Predict every printed line before executing; then replace a lookup with a new reviewed function and explain why the dispatcher itself need not change.

```python
from types import MappingProxyType


def total(values: tuple[int, ...]) -> int:
    return sum(values)


def positive(values: tuple[int, ...]) -> int:
    return sum(value > 0 for value in values)


source = {"sum": total, "count-positive": positive}
registry = MappingProxyType(dict(source))
source["sum"] = positive  # original dictionary is not the copied registry
print(registry["sum"]((2, -3, 5)))
print(registry["count-positive"]((0, -4, 7, 2)))
try:
    registry["missing"]
except KeyError:
    print("UNKNOWN_PLUGIN")
try:
    registry["sum"] = positive
except TypeError:
    print("READ_ONLY_VIEW")
```

Expected stdout:

```text
4
2
UNKNOWN_PLUGIN
READ_ONLY_VIEW
```

This tiny demonstration intentionally omits real validation, error mapping, config, duplicate checking and packaging. It shows copy plus read-only view, not a sandbox. In a second exercise write a local function that raises `RuntimeError("synthetic-only")`; use an ordinary `try/except` around the call, then run a different function. Explain why continuing does not undo an earlier mutation. Do not demonstrate destructive or hostile code.

## 11. Guided implementation and independent tasks

Use the project acceptance and evidence standard. Write expected behavior before implementation. Work in a disposable branch or workspace; do not rely on a generated full solution. Each milestone ends with a small commit/diff and independent explanation.

| Milestone | Activities | Exit evidence |
|---|---|---|
| M1 — Specify | Manually trace baseline and stop mode, identify trust boundary, choose contract models, draft ADRs and test oracle. | Handwritten trace, requirements matrix, prerequisite evidence. |
| M2 — Contracts and built-ins | Implement frozen models, strict type/bounds guards, stable error types and four pure functions. | Parametrized contract tests including bool and empty maximum. |
| M3 — Registry | Implement explicit descriptor list, duplicate/version checks, enabled subset and listing. | Tests for both duplicate orders, disabled lookup, input mutation and no handler call. |
| M4 — Configuration | Parse TOML, validate structural/semantic boundaries and policy precedence, enforce limits and paths. | Fixture parser tests and fatal preflight spy checks. |
| M5 — Runner | Inject registry, implement narrow invocation boundary, result accounting, stop/continue and fatal handling. | Independent expected reports, call sequence spies, error sanitization tests. |
| M6 — CLI and distribution | Connect components, deterministic JSON and statuses; package locally. | Actual CLI commands with exit status, outside-checkout wheel smoke and no import-time task. |
| M7 — Independent extension and defense | Add reviewed `count-zero` operation in a local branch; inject failure, review diff, run full suite and fresh holdout. | No runner/CLI dispatch changes; test evidence, ADR, independent technical defense. |

Guidance gradually decreases: in M1–M3 follow the contracts and small experiment; in M4–M6 write your own algorithm before asking for help; in M7 work without AI assistance. Independent extension: implement `count-zero`, counting elements exactly equal to zero with empty result 0 and no declared empty error. Test negative, zero, mixed and empty tuples. Add it to explicit declarations, enable it in a disposable config and confirm previous fixture outputs unchanged. Do not change runner/CLI dispatch, the canonical fixture or its expected results. As an optional second extension, add `minimum` declaring `EMPTY_VALUES`, using the same generic descriptor contract; verify negative and empty cases. Never use a meaningless sentinel or generic arbitrary-code extension mechanism.

## 12. Testing and independent oracle

Write tests under the four original test modules. Test names below are suggested; each row is a scenario group, not an assertion count. Parameterize boundaries. Use `tmp_path`, `monkeypatch`, call-recording fakes and narrow exception assertions. Do not import the implementation to calculate expected answers. Unit tests may use injected reviewed functions, including benign failure fakes; installed CLI integration tests invoke the real package with synthetic inputs. Do not mock the entire runner or replace validators with always-true functions. Verify actual command exit codes using `subprocess.run([...], shell=False, cwd=authorized_temp, capture_output=True, timeout=...)` in tests only; the engine itself must not spawn tasks. A test-process timeout is a test harness guard, not an engine timeout.

| ID | Test file | Scenario and required oracle |
|---|---|---|
| T01 | contracts | Canonical ID lower ASCII accepted; uppercase, empty, slash, dot, colon, newline, Unicode and 33 characters rejected. |
| T02 | contracts | Values empty list → empty tuple; 64 items accepted, 65 rejected. |
| T03 | contracts | ±1,000,000 accepted; one beyond each bound rejected. |
| T04 | contracts | Bool, float, date, string, nested list/table, null programmatic input rejected; no coercion. |
| T05 | contracts | Mutate original list after conversion; tuple unchanged. |
| T06 | contracts | `sum`: signed total, zero, empty, extreme positive/negative 64-element vectors. |
| T07 | contracts | `count-positive`: zero excluded, negatives excluded; max count 64. |
| T08 | contracts | `maximum`: all negatives, mixed, singleton, empty raises exact domain error. |
| T09 | contracts | `count`: empty zero and 64-item boundary; signs irrelevant. |
| T10 | contracts | Return envelope accepts exact int incl 0 and extrema; rejects bool, None, floats, huge int, arbitrary object. |
| T11 | contracts | Frozen records prevent normal field assignment; fields avoid mutable payloads. |
| T12 | registry | Four known descriptors, sorted listing and enabled flags exactly as §8; zero invocation. |
| T13 | registry | Duplicate ID in both input orders and identical repeated descriptor: construction fails; no overwrite. |
| T14 | registry | Invalid ID, API version 2 or `True`, noncallable handler or unknown empty-error declaration rejected. |
| T15 | registry | Enabled unknown, duplicate or excess IDs reject construction; empty enabled allowed. |
| T16 | registry | `resolve` unknown vs disabled vs enabled, stable distinction; no handler invoked by lookup. |
| T17 | registry | Modify input sequence after construction; entries unchanged; returned listing cannot mutate registry. |
| T18 | registry | 16 unique reviewed test descriptors accepted, 17 rejected; duplicate still rejected. |
| T19 | isolation | Ordinary exception from one fake, next success in continuation; no exception text leakage, each called once. |
| T20 | isolation | `maximum` empty yields FAILED/EMPTY_VALUES, never SUCCEEDED or REJECTED. |
| T21 | isolation | Unexpected domain code, domain error on nonempty max, or normal return when declared empty error required → FAILED/OUTPUT_CONTRACT. |
| T22 | isolation | Handler returns `True`, None, out-of-range int or mutable object; FAILED/OUTPUT_CONTRACT. |
| T23 | isolation | Unknown, disabled and invalid values invoke zero handlers; unknown wins when payload also invalid. |
| T24 | isolation | Stop after ordinary failure or rejection; later rows SKIPPED and not resolved. |
| T25 | isolation | Handler raises `SystemExit(0)`; abort, CLI exit 3, no complete report, later task not called. |
| T26 | isolation | Handler raises KeyboardInterrupt; CLI exit 130 best effort, no continuation or success report. |
| T27 | isolation | Synthetic `MemoryError()` injection; fatal, not FAILED/PLUGIN_EXCEPTION; no exhaustion workload. |
| T28 | isolation | Distinguish engine exception outside handler try block from plugin failure; fatal, not false partial success. |
| T29 | runner | Canonical TOML → exact eight-row report, five calls, exit 1. |
| T30 | runner | Stop override → two calls, six skipped, exact order, exit 1. |
| T31 | runner | Enabled count replay → six calls, five success, two rejected, one failed. |
| T32 | runner | Empty batch → zero counts, results empty, exit 0; all-success incl zero → exit 0. |
| T33 | runner | Config malformed TOML, invalid UTF-8, BOM, unknown/missing keys, wrong schema version → exit 2, zero calls. |
| T34 | runner | Duplicate task IDs, invalid lexical IDs, 33 tasks, wrong table/list structure → whole-run error before first call. |
| T35 | runner | Policy truth table CLI/env/TOML/default; invalid provided source rejects despite override. |
| T36 | runner | 65,536 bytes admitted if otherwise valid; 65,537 rejected before parse; safe synthetic padding. |
| T37 | runner | Missing file, symlink root/file, traversal, absolute path, device name, unsafe file type → no invocation; document platform support. |
| T38 | runner | Inject file read/write error; classify fatal, no fabricated report; check input file unchanged. |
| T39 | runner | Exact deterministic serialization, `list` no call, help no read, invalid flags exit 2; stdout/stderr separation. |
| T40 | runner | Install wheel, run real list/run outside checkout, check package origin and exit status; no accidental imports from source. |
| T41 | runner | Add independently reviewed count-zero in branch, enable and dispatch; old fixture unchanged, no runner/CLI dispatch change. |
| T42 | runner | Mutation checks: overwrite duplicate, treat bool as int, swallow exception as success, continue after stop; tests fail for each mutation and pass after restoration. |

Use actual filenames `test_plugin_isolation.py`, `test_contracts.py`, `test_registry.py`, `test_runner.py` for the abbreviated labels above. The word isolation in the existing path denotes logical failure containment tests, not an OS security boundary. Prefer specific test names and failure reasons; test `SystemExit` and interruption by injecting benign exceptions, not by killing processes or modifying OS settings.

### Independent oracle and test integrity

Record §8's table, call sequence and field-level JSON before implementation. Create a holdout of at least six fresh tasks with an independently calculated mix of unknown, disabled, valid and invalid payloads; include an exact numeric boundary and failure followed by valid task. Preserve holdout outside the implementation's write scope in the authorized evidence workspace; never encode it into runtime logic. Reconcile every terminal row and counts, not just aggregate totals. In the test suite, spy functions append task-identifying values or use distinct tuples to establish invocation order; do not rely on shared mutable state in real built-ins. Verify no call after preflight errors. For mutations work on disposable branches, capture expected failing test names and restored results; do not weaken tests, delete cases or change oracle to match behavior. Run all tests after restoration and record the actual count, exit and commit. Coverage alone does not prove correctness.

## 13. Performance, resource management, security and trade-offs

### Complexity model

Let P be the number of registered plugins, T the number of tasks, V the sum of admitted vector lengths, B the config byte length, and R the number of result rows. Here P ≤ 16, T ≤ 32, V ≤ 2,048 and B ≤ 65,536. Registration is expected O(P) for ordinary hash-table operations; listing sorted IDs is O(P log P) comparisons with bounded identifier length. Per-task dictionary lookup is expected O(1) under ordinary hashing, not an unconditional language-level worst-case guarantee. Validation scans admitted payloads; malformed input may require parser work beyond V, so do not claim parsing is O(V). Sum, count-positive and maximum scan their vector, O(n) time with O(1) extra accumulator space; count uses tuple length (constant-time for CPython tuples). These complexity statements treat bounded-width integers and IDs as constant-cost. The sequential execution pass is expected O(T + V) with these built-ins, plus config parsing, validation and serialization. Retaining admitted tuples and one result per task requires O(P + T + V) application state; parsing additionally retains a bounded input document and parser intermediates. No concurrency or queue overhead. The common return bound follows from 64 × 1,000,000 = 64,000,000; the maximum and counts are inside this envelope. These are analytical bounds for compliant built-ins, not actual measurements or guarantees for arbitrary callables.

### Small reproducible performance exercise

After correctness passes, generate deterministic batches of 1, 8 and 32 tasks with 64 integers per task; choose the same enabled `sum` plugin and vectors alternating +1 and -1. Independent oracle: each vector totals zero; each task succeeds, all counts equal the task count except failure/rejection/skip (zero). Compare a direct function baseline to the runner with identical validated payloads. Measure the dispatch loop separately from CLI startup and parsing; if timing CLI separately, label the boundary. Use `perf_counter_ns()` around the chosen work, perform two warm-ups and five measured trials for each workload; record raw elapsed durations, median and range, interpreter, OS, CPU description, commit and input hash. On very short runs, repeat a fixed number of runs per trial and divide by the repeat count; report both count and unit. Ensure every result equals the independent oracle before measuring; do not compare unlike workloads or include debug printing in only one path. No fixed speedup or latency threshold is required: correctness, reproducibility and explanation of measured overhead matter. Do not claim a faster plugin architecture merely because lookup is expected constant time. Record measurements only after running the implemented engine. If timing tools or prerequisites are unavailable, mark pending rather than invent a table of results.

### Threat model and containment boundary

| Threat or failure | Control in this lab | Residual limitation |
|---|---|---|
| Arbitrary plugin/module name | Canonical ID grammar, reviewed declarations, explicit enable-list | Installed trusted code already has process authority. |
| Duplicate/conflicting plugin | Reject entire registry before dispatch | Does not establish distribution authenticity. |
| Wrong payload/return | Strict schema, tuple copy, return guard and semantic tests | Types cannot ensure semantic correctness or benign behavior. |
| Handler raises ordinary exception | Narrow call boundary, stable error code and continuation policy | Earlier mutations or side effects are not rolled back. |
| Handler raises SystemExit/interrupt | Abort rather than falsely report success | Process crash or fatal OS signal may prevent reporting. |
| Infinite loop, resource exhaustion | Bounded admitted data, trusted terminating built-ins; supervised test process | No enforceable per-task CPU/memory/time limit in this engine. |
| Secrets in input/error | Synthetic values only, no raw exception text, no credentials | No general data-loss-prevention boundary; do not ingest real data. |
| Malicious package/import hook | Approved local dependencies, source review, clean install, no arbitrary loading | A compromised interpreter, package or environment invalidates assumptions. |
| Path race or unsafe shared workspace | Fixed disposable root, filename and file-type checks | Not robust against concurrent adversarial filesystem changes. |

An in-process exception handler is an error-management mechanism. It does not stop a plugin accessing process memory, files, network, environment or shared state. Even running code in a separate process does not automatically restrict OS privileges; a genuine untrusted execution service would need independently designed process/user isolation, filesystem and network controls, enforceable quotas, supervision, cleanup, policy evaluation and auditing. Those topics belong to later infrastructure/security work. Do not implement or claim such a boundary here. The core engine does not spawn plugins. Tests may use a supervised subprocess solely to test the CLI entry point. Do not demonstrate hostile plugin behavior on the host; use harmless synthetic raises and invalid return fakes.

### ADR prompts and operational guidance

Record at least four concise decisions: (1) explicit registration versus automatic scanning or metadata-driven loading; (2) callable plus descriptor versus inheritance-heavy framework; (3) global preflight versus task-local rejection and continuation; (4) strict output envelope and stable diagnostics versus exposing arbitrary return/exception objects. Each ADR records context, alternatives, decision, rationale, consequences, residual risk and evidence. For a future async or remote engine, create a new design with explicit deadline/cancellation semantics rather than pretending the current synchronous runner already supplies them.

On exit 2 inspect the fixed error code, validate config locally and correct the source, not the registry guard. On exit 1 inspect each terminal result and reconcile counts; fix only the erroneous inputs or reviewed implementation, rerun disposable synthetic fixtures, never silently retry tasks. On exit 3 or 130, treat the batch as incomplete and investigate safe diagnostics and actual process state; do not infer rollback or successful execution from partial output. If a plugin unexpectedly hangs, use the authorized test supervisor or terminal interrupt; do not attempt unsafe host process manipulation. Check that source/config bytes are unchanged and close handles. Cleanup only the disposable workspace you created after recording necessary redacted evidence. No public deployment, spend or real customer data is needed.

## 14. Reproducibility, deliverables and acceptance gates

### Packaging metadata and local installation

Proposed `pyproject.toml` (metadata, not a lockfile):

```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "taskengine-training"
version = "0.1.0"
description = "Local trusted plugin execution learning project"
readme = "README.md"
requires-python = ">=3.12,<3.14"
dependencies = []

[project.optional-dependencies]
test = ["pytest>=8,<9"]

[project.scripts]
taskengine = "taskengine.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

The distribution name is a local educational choice, not a claim of PyPI name availability; import name is `taskengine`. In `cli.py` use a module guard so `python -m taskengine.cli` calls `main` and exits with its status; ordinary import must not run the CLI. Avoid a `py.typed` marker or additional tracked files unless authorized; source annotations do not imply downstream PEP 561 typing support.

Build using an approved environment with `build`, setuptools and wheel installed; use `python -m build --wheel --no-isolation` only after verifying the build requirements already exist. Record the exact wheel filename and SHA-256. Create a second clean virtual environment; install the **explicit local wheel path** using `python -m pip install --no-index --no-deps <wheel-path>` (replace placeholder, do not copy literally). Run `python -m pip check`. From a separate temporary working directory, inspect `taskengine.__file__` and distribution metadata using the clean interpreter; confirm it resolves to that environment rather than checkout or editable install. Run the installed console command and module command from that directory with an authorized local `.taskengine-lab/tasks.toml` created from §8; capture stdout, stderr and actual exit status. Install pytest from approved local wheels if needed and run tests against the installed package without adding src to PYTHONPATH. Repeat on both claimed Python versions/platforms or narrow compatibility claims. No public publish or remote CI workflow is required by the original tree. Record a local reproducibility check instead.

### Deliverables

- All 18 original repository files in §6, with no mandatory new tracked leaves; each supporting document filled with actual evidence where required.
- Synthetic fixture recreated from README and independent expected outcomes; disposable local input outside tracked tree.
- Complete unit, contract, registry, containment and CLI test evidence linked to commit and environment, including mutation restoration and clean wheel evidence.
- Architectural decision records, manual traces, independent extension diff, failure diagnosis and residual-risk list.
- Timing observations with real raw trials and scope; no benchmark result invented.

| Gate | Required measurable evidence | Veto condition |
|---|---|---|
| G1 — Admission and specification | Applicable prerequisite gates, original tree, requirement IDs and manual oracle before code | Missing prerequisite evidence or undefined trust boundary |
| G2 — Contracts and registry | T01–T18 pass; duplicate conflict rejects both orders; no silent coercion; listing never invokes handler | Unknown code admitted, duplicate overwritten or incompatible descriptor accepted |
| G3 — Execution and containment | T19–T32 pass; exact baseline and stop results, denied tasks zero calls, fatal abort not success | Incorrect result, missing row, false success, continued call after stop or sandbox claim |
| G4 — Configuration, installation and CLI | T33–T40 pass; input unchanged, bounded read and no unsafe path; wheel smoke from outside checkout | Unverified clean install, unsafe path admission, incorrect exit or output contract |
| G5 — Independent extension and negative tests | T41–T42 pass; no AI extension, runner/CLI dispatch unchanged, four deliberate mutations detected and restored, unseen holdout | Tests altered to pass, unexplained generated code, unresolved critical defect |
| G6 — Reproduction and mastery | Actual commands, versions, hashes, test outputs, timing protocol, ADRs, safe recovery and technical defense | Missing evidence, unverified claims or inability to explain and repair code independently |

All applicable gates must pass, not just a percentage. Where a stage standard imposes stronger evidence or thresholds, reconcile with it before freezing. A blocked platform test requires a documented alternative authorized test, not a silent pass. Keep completion evidence separate from proposed behavior. Record task count, actual call trace, summary, exit, stdout/stderr, config hash, commit, environment, test count, duration and known limitations. A suggested evidence row is `requirement → test → expected → actual → command/commit → evidence location → status → remediation`. Use `not run` or `blocked` explicitly. Do not record actual customer data. Link to the parent shared standards (relative from this file): [`00-Shared_Standards_and_Templates/`](../../../00-Shared_Standards_and_Templates/), [`project-acceptance-and-evidence-standard.md`](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [`ai-assisted-coding-verification-rules.md`](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [`stage-completion-gates.md`](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md). Use the actual approved versions when available; this brief does not replace them.

## 15. Common mistakes and debugging guide

| Symptom or anti-pattern | Likely cause | Diagnostic and correction |
|---|---|---|
| Duplicate plugin silently replaces original | Building dict before checking duplicate | Use a two-descriptor fixture in both orders; check before insertion. |
| User config imports arbitrary Python | Dispatch uses module path, eval or getattr | Remove dynamic execution; use lexical ID + reviewed registry. |
| Valid zero result marked failure | Truthiness used as success condition | Assert exact status and output type, not `if value`. |
| Bool accepted as integer | `isinstance(x, int)` rather than exact type | Test True/False; use explicit exact-type guard for this contract. |
| Empty maximum reports 0 | Invented default/sentinel | Raise expected domain error; assert FAILED and null value. |
| All errors called invalid input | No distinction between validation and invocation | Spy invocation; classify REJECTED before call, FAILED after call. |
| Runner continues after stop | Stop state reset or branch placed too late | Trace t2 and t3; put skip check before lookup. |
| Missing tasks or wrong counts | Break instead of emitting SKIPPED or double append | Reconcile lengths and status totals, compare per-task order. |
| Engine catches all BaseException | Overbroad continuation | Propagate interrupt, map handler SystemExit to fatal, avoid fabricated success. |
| Private exception message reaches JSON | Serializing str(exc) | Fixed codes only; test sentinel not present. |
| Read-only registry changes unexpectedly | Proxy wraps caller-owned mutable dict | Copy first, keep backing dict private, test after source mutation. |
| Annotation mistaken for runtime validation | Static contract assumed enforced | Add guard and test an out-of-contract return. |
| New plugin needs runner if/elif | Dispatch logic depends on names | Put operation in descriptor and implementation, generalize contract only by approved change. |
| Imports run jobs | Work occurs at module scope | Move execution to main; test import from clean env. |
| Works in checkout, fails from wheel | Incorrect package discovery or PYTHONPATH | Inspect installed module origin and entry point outside repo. |
| Claiming sandbox because next task succeeds | Confusing exception containment with isolation | Document trust limit and residual risks; do not execute untrusted code. |

Debug in this order: capture exact failing test and expected result; minimize to a synthetic fixture; identify layer (parse, registry, resolve, input, handler, output, aggregation or serialization); inspect safe intermediate state with debugger; form one hypothesis; make the smallest fix; rerun targeted and full tests; restore any mutation; record root cause and evidence. Avoid broad exception swallowing and changing an oracle to hide a defect.

## 16. Mastery review and handoff

Answer independently before reviewing notes:

1. Draw the dependency graph and explain why runner should receive rather than construct a registry.
2. Explain the difference between registration, discovery, loading, enabling and dispatch; identify the first point at which plugin code may execute.
3. Predict the complete §8 results under continuation, stop and count-enabled modes, including exact handler-call order and exit code.
4. Give one example each of structural config failure, rejected task, failed task, skipped task and fatal run abort; explain which have complete reports.
5. Explain why frozen dataclass and `MappingProxyType` are helpful but do not restrict a hostile plugin's OS access.
6. Explain why a valid integer return can still be semantically wrong; demonstrate an independent test that catches it.
7. Derive the maximum sum bound and state assumptions behind expected O(T+V) execution; identify parser and handler limits.
8. Describe what happens when a handler raises `SystemExit(0)`, `KeyboardInterrupt`, ordinary exception or hangs; do not promise a hard timeout.
9. Demonstrate the new operation without editing dispatch, show its tests, and explain the interface compatibility implications.
10. Reproduce the installed CLI from a clean workspace, diagnose one unseen failing case, fix it and explain evidence without AI.

Use AI only after recording your own reasoning and initial attempt, and only in accordance with the stage verification rules. Review every suggested change, verify APIs and dependencies, inspect diffs, keep expected tests independent, run checks yourself and log what assistance was used. No AI during independent extension, fresh holdout, failure diagnosis and technical defense; if previously exposed to the solution, request a fresh variant and label it. Reject suggestions to import arbitrary code, disable guards, mock away errors, delete tests, loosen assertions or fabricate execution. Never share real secrets or private files with coding tools.

After all gates, update the actual progress tracker with evidence links and explicit status; project design completion alone is not learner mastery. Handoff to Project 10: preserve the accepted contract, version, test corpus, known limits and ADRs; do not copy unverified code or claim production isolation. Revisit dynamic discovery only after Module 26 admission and explicit approval. Stop after this project; proceed according to the approved learning and generation sequence.
