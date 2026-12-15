# Module 26 — Metaprogramming and Dynamic Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Location:** Module root — `README.md`  
**Classification:** Module orientation, learning sequence and engineering guidance  
**Scheduled position:** Category 25/44 · Module 14/16  
**Teaching baseline:** CPython 3.13, conventional interpreter build

> Begin here. Follow the numbered lessons in order, then implement the project independently and demonstrate the completion criteria. The objective is not to make as much code dynamic as possible. It is to recognize when dynamic behavior meets a real requirement, constrain that behavior, and demonstrate correctness with evidence. Reading these files does not establish competence.

**Quick navigation:** [Project guide](Projects/README.md) · [Project specification](Projects/01-explicit-registry-and-declarative-api-lab.md) · [Practice questions](practice-questions.md) · [Completion gate](completion-gate.md).

## 1. Module purpose and outcomes

Python allows software to examine objects, choose behavior at runtime, wrap callables, construct classes and manipulate syntax trees. These capabilities are useful in framework integration, plugin systems, model-evaluation pipelines, migrations and debugging. They can also hide control flow, complicate testing and create security risks. This module teaches maintainable dynamic design as a deliberate engineering choice, building from inspection and ordinary functions to controlled class customization and declarative dispatch.

A useful motivating example is a feature-processing component that receives an operation name and a bounded integer. If the only approved operations are doubling and squaring, an explicit mapping of names to trusted functions satisfies the variability requirement. A metaclass or dynamic execution engine adds no necessary capability. If the application has only one fixed operation, even the mapping may be unnecessary. Choose mechanisms by requirements, not by how sophisticated they appear.

By the end, independently demonstrate that you can:

1. Inspect trusted objects, signatures and namespaces; explain what introspection cannot guarantee.
2. Read and modify known attributes safely, including descriptor precedence and failure propagation.
3. Implement configured decorators that preserve behavior, metadata and relevant callable contracts; explain state and concurrency considerations.
4. Distinguish class decorators, factories, subclass hooks, dynamic type creation and metaclasses; trace class versus instance construction and diagnose conflicts.
5. Inspect and transform a controlled AST, account for source locations, and distinguish parsing, compilation and execution.
6. Explain why executing untrusted Python or treating a restricted namespace as a sandbox is unsafe.
7. Design a bounded declarative operation contract, explicit validation and deterministic execution using a developer-controlled registry.
8. Test duplicates, rejected inputs, incorrect outputs, independent registry ownership and failure behavior, and independently detect a deliberately introduced defect.
9. Defend a design decision using observable behavior, reproducible evidence, type/interface constraints, security boundaries and lifecycle trade-offs.

### 1.1 Curriculum ownership

This is Stage 1 language and runtime engineering, not an algorithms course or an interpreter construction course. Module 24 establishes modern Python and version/compatibility awareness. Module 26 uses those foundations to reason about controlled dynamic Python. Module 27 investigates CPython compilation, bytecode, frames, import machinery, memory, GIL and instrumentation. Module 25's notebook workflow is not a hard dependency; fresh scripts are preferred here because hidden notebook state can distort evidence. Earlier modules own general OOP, typing, patterns, security, packaging and testing. Do not relearn those entire modules inside this one: remediate specific gaps when needed.

## 2. Original module structure and navigation

The following is the complete original module tree. Place the downloaded files in these directories, not all in one flat folder. The eleven numbered lessons are one ordered sequence, not four separate courses.

```text
26-Metaprogramming-and-Dynamic-Python/
├── SC01-Introspection-and-Dynamic-Attributes/
│   ├── 01-introspection-with-inspect-and-dir.md
│   └── 02-getattr-setattr-and-dynamic-attribute-access.md
├── SC02-Decorators-Class-Factories-and-Registries/
│   ├── 03-parametrized-and-class-based-decorators.md
│   ├── 04-class-decorators-and-class-factories.md
│   └── 05-init-subclass-and-subclass-registries.md
├── SC03-Dynamic-Class-Creation-and-Metaclasses/
│   ├── 06-type-and-dynamic-class-creation.md
│   └── 07-metaclasses.md
├── SC04-AST-Code-Generation-and-Safe-Declarative-Design/
│   ├── 08-ast-and-code-generation-basics.md
│   ├── 09-eval-exec-and-their-risks.md
│   ├── 10-designing-declarative-apis-and-mini-dsls.md
│   └── 11-prefer-explicit-registries-over-unnecessary-metaprogramming.md
├── Projects/
│   ├── 01-explicit-registry-and-declarative-api-lab.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Metaprogramming-and-Dynamic-Python.md
```

The original inventory includes 17 Markdown files. The selected 16-file production sequence covers 11 lessons, two project documents and three root support documents; the original `roadmap-Metaprogramming-and-Dynamic-Python.md` is retained in the tree but is not a scheduled file in that sequence. Use the supplied category roadmap's Module 26 section and project section as the detailed planning source. Do not invent or rename the unscheduled roadmap. A link denotes the intended path, not evidence that its body is available. The completion gate and practice questions are scheduled after this guide.

### 2.1 Purpose of each subcategory

| Subcategory | Purpose | Learning dependency |
|---|---|---|
| SC01 — Introspection and Dynamic Attributes | Observe object structure and control dynamic attribute access without exposing arbitrary state. | Objects, annotations, descriptors |
| SC02 — Decorators, Class Factories and Registries | Configure wrappers and examine when class-level or automatic registration is warranted. | SC01, closures, inheritance |
| SC03 — Dynamic Class Creation and Metaclasses | Understand class construction, hooks, metaclass selection and simpler alternatives. | SC02, MRO, descriptors |
| SC04 — AST, Code Generation and Safe Declarative Design | Inspect trusted source, avoid untrusted execution, and map bounded declarations to explicit operations. | SC01–SC03, secure validation |
| Projects | Apply all four subcategories to one independent controlled data-transform executor. | 26.01–26.11 and project readiness |

### 2.2 Individual lesson map — study in this order

| Lesson | Depth | Prerequisites | Practical outcome |
|---|---|---|---|
| [26.01 — Introspection with inspect and dir](SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) | Core | 10 classes; 11 callable types; 13 attributes/descriptors | Inspect a trusted callable; distinguish argument shape from behavior and static from dynamic lookup. |
| [26.02 — Dynamic attribute access](SC01-Introspection-and-Dynamic-Attributes/02-getattr-setattr-and-dynamic-attribute-access.md) | Core | 10 instances; 13 descriptors and precedence; 26.01 | Enforce a known configuration field and test rejected names/values without unwanted mutation. |
| [26.03 — Parametrized and class-based decorators](SC02-Decorators-Class-Factories-and-Registries/03-parametrized-and-class-based-decorators.md) | Core | 04 closures; 11 ParamSpec; 12 decorators/wraps | Compare wrapper styles, argument forwarding, metadata, method binding, state and async behavior. |
| [26.04 — Class decorators and class factories](SC02-Decorators-Class-Factories-and-Registries/04-class-decorators-and-class-factories.md) | Specialist extension | 10 classes/alternative constructors; 26.03 | Compare a generated validator type against a configured instance; explain identity and replacement. |
| [26.05 — Subclass hooks and registries](SC02-Decorators-Class-Factories-and-Registries/05-init-subclass-and-subclass-registries.md) | Specialist extension | 10 inheritance; 13 cooperative super; 16 plugin patterns | Trace cooperative subclass hooks; test duplicate keys and compare explicit publication. |
| [26.06 — Dynamic class creation](SC03-Dynamic-Class-Creation-and-Metaclasses/06-type-and-dynamic-class-creation.md) | Specialist | 13 construction/MRO; 26.04–05 | Create a trusted type with type or types.new_class; compare with a dataclass and check descriptors. |
| [26.07 — Metaclasses](SC03-Dynamic-Class-Creation-and-Metaclasses/07-metaclasses.md) | Specialist | 26.04–06; 13 descriptors/MRO | Trace namespace preparation, class and instance construction; diagnose conflicts; justify simpler policy. |
| [26.08 — AST and code generation](SC04-AST-Code-Generation-and-Safe-Declarative-Design/08-ast-and-code-generation-basics.md) | Specialist | 02 expressions; 03 syntax; 26.01 | Build a report-only migration checker; transform a fixed expression and compile without executing it. |
| [26.09 — Dynamic execution risks](SC04-AST-Code-Generation-and-Safe-Declarative-Design/09-eval-exec-and-their-risks.md) | Core security | 17 secure coding; 26.08; 06 resource limits | Distinguish eval/exec from parsing; reject invalid declarative requests without invoking a handler. |
| [26.10 — Declarative APIs and mini-DSLs](SC04-AST-Code-Generation-and-Safe-Declarative-Design/10-designing-declarative-apis-and-mini-dsls.md) | Core; DSL design extension | 16 API contracts; 17 validation; 26.09 | Specify bounded syntax and semantics; validate a whole plan, permissions and results. |
| [26.11 — Explicit registries over unnecessary metaprogramming](SC04-AST-Code-Generation-and-Safe-Declarative-Design/11-prefer-explicit-registries-over-unnecessary-metaprogramming.md) | Core | 16 plugin design; 26.05–10; 23 review | Compare registration mechanisms; inject a stable snapshot in a metric runner; defend an ADR. |

Core lessons are essential for reliable dynamic design. Specialist lessons are required at their intended understanding, comparison and experimental depth, not as a requirement to deploy custom metaclasses or generated classes in production. The core security lesson is non-negotiable. No one should skip AST or metaclass understanding merely because the final implementation uses an ordinary registry.

### 2.3 Project and supporting documents

| File | Purpose | Availability / usage |
|---|---|---|
| [Projects/01-explicit-registry-and-declarative-api-lab.md](Projects/01-explicit-registry-and-declarative-api-lab.md) | Full requirements, independent implementation milestones, test matrix, design comparison, ADR and acceptance gates | Read after lesson 26.11; implement outside the curriculum tree |
| [Projects/README.md](Projects/README.md) | Project entry, environment setup, navigation, evidence capture and troubleshooting | Use alongside specification; not a second project |
| `README.md` (this file) | Orientation, sequence, prerequisites, scope and module-wide study workflow | Read first and revisit at milestones |
| [completion-gate.md](completion-gate.md) | Evidence-based conceptual and practical competency verification | Scheduled next; apply once available |
| [practice-questions.md](practice-questions.md) | Independent theory, output prediction, coding, debugging and design assessment | Scheduled after gate; attempt without solutions first |
| [roadmap-Metaprogramming-and-Dynamic-Python.md](roadmap-Metaprogramming-and-Dynamic-Python.md) | Original designated module roadmap; sequence, dependencies and evidence | Original inventory path; standalone body not supplied in this delivery; use the supplied category roadmap §4.2 and §5.2 |

## 3. Readiness: prerequisites and remediation

Before starting the numbered sequence, test the following skills. Earlier module numbers refer to the supplied discipline tree. Use the owning module to remediate specific gaps, then repeat the task without AI. Do not infer readiness from having downloaded a lesson. This module assumes basic Python programming, not previous professional framework development.

| Earlier knowledge | Why it matters here | Independent readiness evidence |
|---|---|---|
| 02–06 expressions, syntax, functions, collections, scopes and exceptions | Names, closures, ASTs and bounded validation | Write a small typed transform and reject wrong type/bounds; explain closure capture. |
| 06–08 file handling, encoding, imports and environments | Local scripts, JSON and reproducible execution | Decode a tiny UTF-8 input, handle an invalid case, select a known interpreter and distinguish module from distribution. |
| 09 testing; 20 advanced testing as needed | Meaningful negative tests and reproducibility | Predict a result, write a failing regression test, repair the bug, rerun unchanged tests. |
| 10–13 classes, typing, decorators and data model | Callable shape, descriptor precedence, MRO and class construction | Trace method binding and `super()`, write a wrapper with keyword forwarding, explain type annotations versus runtime checks. |
| 16 software design and plugin/API contracts | Composition root, interfaces, registry and error contract | Create two explicit mappings with no shared mutable state; explain how a consumer receives the dependency. |
| 17 secure coding | Distinguish data from executable code and reject untrusted fields | Design an allowlisted operation and test a rejected input with zero execution. |
| 23 review and refactoring | Compare implementation complexity with real requirements | Identify an unnecessary abstraction and justify a simpler tested replacement. |
| 24 modern features and compatibility | Avoid false compatibility claims | Record interpreter/version/build and distinguish documented behavior from measured observations. |
| 19 concurrency; 21 measurement (as needed for specific experiments) | Shared decorator state, locking and bounded timing | Explain threads versus processes and why one timing result does not prove a universal performance advantage. |

The category roadmap's entry diagnostics also cover computer/OS fundamentals and resource limits. Revisit them before interpreting memory or runtime measurements; no kernel engineering is required here. Module 08 environment and import foundations and Module 09 testing are required for the project. Modules 15/22 dependency and release procedures are reusable as applicable; Module 18 idempotency is relevant if future handlers introduce side effects. Do not add concurrency, network services or packaging machinery to the baseline project just to demonstrate these topics.

Record a dated readiness note with check, evidence path, result (`Pass`, `Needs practice` or `Blocked`), and remediation. Keep learner readiness separate from curriculum-generation status. If an essential check fails, return to its prerequisite before attempting the dependent lesson.

## 4. Recommended study sequence and workload

The category roadmap proposes **24–38 hours including the project** (excluding remediation and environment acquisition). Its sequence estimates are 5–8 hours for 26.01–03, 6–10 for 26.04–07, 7–11 for 26.08–11, and 6–9 for the project. These are planning estimates, not fixed mastery requirements.

The expanded individual lesson files propose longer study times. Their sum is **38–58 hours** for the eleven lessons, plus **8–12 hours** for the integrated project, i.e. **46–70 hours** before any additional independent practice, remediation, environment setup and assessment time explicitly excluded from individual estimates. These estimates are not reconciled into a new curriculum policy. Use the roadmap's compact estimate for orientation and the expanded estimate for scheduling the supplied detailed materials. Your pace is determined by mastery and evidence, not the clock.

| Study block | Roadmap estimate | Expanded lesson estimates | Evidence to collect before advancing |
|---|---:|---:|---|
| 26.01–03 | 5–8 h | 9–13 h | Callable shape report, controlled attribute update, decorator tests and explanation of forwarding. |
| 26.04–07 | 6–10 h | 13–21 h | Class identity/factory comparison, cooperative hook order, class creation and metaclass trace. |
| 26.08–11 | 7–11 h | 16–24 h | AST checker and transformations; no-eval dispatch, declarative validation, explicit registry comparison. |
| Integrated project | 6–9 h | 8–12 h | All eight acceptance criteria, actual logs, ADR, independent extension and defense. |
| Total | 24–38 h | 46–70 h | Completion gate plus practice evidence; allow extra time as needed. |

For every lesson, follow the same progressive study loop:

```text
Prerequisite check -> read theory and trace mechanism -> predict example output
    -> type and run controlled examples -> explain what actually happened
    -> guided exercise -> independent exercises -> tests and negative cases
    -> diagnose one failure -> re-run unchanged tests -> review and evidence
    -> answer knowledge checks without AI -> advance only after lesson gate
```

Use the lesson's own mastery conditions, not a newly invented global mark. Where an answer guide is included, attempt the questions before revealing it. A correct prediction is not an execution log; a green test suite is not evidence of conceptual understanding. For specialist topics, explain why the mechanism exists, reproduce the controlled example, identify a simpler alternative, and defend the trade-off. Do not use the advanced feature in the integrated project unless the isolated comparison experiment specifically calls for it.

## 5. Required computing environment and dependencies

| Component | Requirement and scope |
|---|---|
| Python | Maintained CPython 3.13 patch, conventional GIL-enabled build. Record exact patch; do not downgrade a maintained interpreter to match an example. |
| Hardware | Ordinary local CPU-based workstation or laptop able to run small Python scripts and tests. No GPU/TPU, accelerator drivers, native extension toolchain or paid cloud service required. No empirically established minimum RAM or CPU performance target. |
| OS | Linux, macOS or Windows are intended development targets; actual compatibility must be demonstrated on the chosen OS. |
| Tools | Local terminal, editor, disposable directory, optional Git; standard library testing for lessons and pytest for the project. |
| Python environment | A separate virtual environment for project dependencies; no machine-wide installs. Environment isolation is not a security sandbox. |
| Data | Fixed synthetic examples, short local source strings and small JSON requests. No production objects, credentials, private data or external API access required. |
| Optional tools | Static checker from prior typing module, if approved and available. Type annotations are not a runtime validation mechanism. |

### 5.1 Standard library map

| Learning area | Modules / interfaces used |
|---|---|
| Introspection and attributes | `inspect`, `types`, `builtins`, `operator` as needed; `dir`, `vars`, `getattr`, `setattr`, `hasattr`, `delattr` |
| Decorators and callable contracts | `functools`, `typing`, `inspect`, `time`, `threading`, `asyncio` |
| Classes and lifecycle | `types`, `dataclasses`, `abc`, `inspect`, `importlib`, `pickle` for trusted demonstrations only |
| AST and dynamic execution | `ast`, `tokenize`, `compile`, `dis` for compile-only observation; `eval`/`exec` only in fixed trusted demonstrations |
| Declarative design and explicit registration | `json`, `dataclasses`, `types.MappingProxyType`, `typing`, `inspect`, `math` as needed |
| Verification | `unittest`, `unittest.mock`, `tempfile`, `subprocess`, `timeit`, `sys`, `sysconfig`, `platform`, `importlib.metadata` |
| Project | Python standard library and a compatible, recorded pytest development dependency; follow [project setup](Projects/README.md#4-environment-and-workspace-setup). |

This is a navigation map, not a required package-install list. Standard library modules ship with the selected Python runtime; do not install packages with similar names from package indexes. Use only approved and verified third-party packages. Test with the actual resolved dependency set and record it.

### 5.2 Local setup and diagnostic

Select the interpreter explicitly. On Windows, `py -3.13` may be available; on POSIX `python3` may be the command. Use the appropriate command consistently. In a fresh directory you own, check:

```bash
python --version
python -m venv .venv
```

For POSIX shells, activate with `source .venv/bin/activate`. In PowerShell use `.venv\Scripts\Activate.ps1` when permitted. If activation is unavailable, use `.venv/bin/python` or `.venv\Scripts\python.exe` directly; do not alter machine-wide security policy. Check the version again. For the project, follow the dedicated guide for approved pytest installation and dependency checks, and retain your exact resolved environment. If dependency provisioning is unavailable, record it as blocked. Numbered lessons use the standard library and can be studied without installing pytest.

Save the following diagnostic in a scratch directory and run it with the selected interpreter. It reports only selected environment metadata, not full environment variables or paths.

```python
import platform
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version

try:
    test_tool = version("pytest")
except PackageNotFoundError:
    test_tool = "not installed"

print({
    "implementation": sys.implementation.name,
    "version": platform.python_version(),
    "os": platform.system(),
    "architecture": platform.machine(),
    "debug_build": sysconfig.get_config_var("Py_DEBUG"),
    "free_threaded_build": sysconfig.get_config_var("Py_GIL_DISABLED"),
    "pytest": test_tool,
})
```

A missing build flag is not proof of absence of a capability on every interpreter. A build configuration value is not a direct measurement of enabled runtime behavior. Compare the fingerprint to the target and record differences. The available lesson authoring checks used local conventional CPython 3.13.5 on Linux x86-64; they do not establish equivalent behavior elsewhere.

### 5.3 Compatibility evidence policy

| Target | Scope / evidence expectation |
|---|---|
| CPython 3.13 conventional Linux | Local authoring examples have been executed on 3.13.5; rerun on your exact environment. |
| Other maintained 3.13 patches | Intended series, no blanket assertion that all exact outputs match; run tests and record patch. |
| Windows or macOS | Intended development environments; no local authoring execution claim. Record actual shell, OS and results. |
| Python 3.12, 3.14 or other minor series | Optional comparative experiment only; check syntax and APIs before use. Do not infer compatibility from successful parsing on 3.13. |
| PyPy, free-threaded or debug builds | Separate optional investigations; no mandatory alternate interpreter installation here. Module 27 owns detailed interpreter/build investigation. |

Use fresh processes where indicated. Do not run learning assertions under `-O`. Run warnings-as-errors when validating your controlled examples and examine warnings instead of globally suppressing them. Distinguish compilation success, runtime success, behavioral tests and security assessment. Record version-specific AST changes and implementation-dependent output instead of forcing identical representations across versions.

## 6. Theory-to-practice engineering requirements

The numbered files are the detailed learning materials. The following map helps you know which evidence matters, without repeating their examples.

| Topic | What to explain independently | What to demonstrate and test |
|---|---|---|
| Introspection | Identity vs type; metadata vs actual call behavior; descriptors may execute on access | Trusted callable report, signature binding, static lookup, expected failures |
| Dynamic access | Instance/class lookup, hooks, missing attribute vs internal failure, bounded name selection | Accepted update and no mutation on rejected value or name |
| Decorators | Definition versus call time; wrapper signature and metadata versus semantic correctness | Forward arguments once, preserve exceptions, distinguish sync/async, test shared state |
| Class factories and hooks | Class objects, identity, replacement, cooperative `super`, registration timing | Compare configured instance with generated type; duplicate rejection, isolated registry |
| Dynamic class construction | Namespace, bases, MRO, hook ordering and class metadata | Inspect a generated type; compare class statement and dynamic construction; observe conflicts |
| Metaclasses | Class construction versus instance construction, metaclass compatibility and namespace preparation | Trace hooks and verify policy behavior; compare simpler hook/registry alternative |
| AST | Node types, traversal, source locations; parse vs compile vs run | Report-only checker, controlled transformation, inspect generated source, negative tests |
| Dynamic execution | Code execution vs data decoding; restricted namespaces are not security isolation | Fixed trusted examples only, then validated structured dispatch with no untrusted code |
| Declarative API | Grammar, semantic policy, permissions, normalization, execution and failure contract | Bounded plan and output checks; reject invalid declarations before invocation |
| Explicit registries | Ownership, snapshot semantics, duplication policy, lifecycle, dependency injection | Compare explicit, decorator, subclass and metaclass designs under one contract; test isolated state |

### 6.1 Make predictions testable

For each exercise, write expected behavior first. Include positive, boundary, malformed, wrong-type, duplicate, unknown-operation, failure and state-isolation cases as applicable. Test exact results or exception category, call count and state, rather than merely testing that the script exits successfully. Introspection such as signature binding demonstrates reported argument shape, not correct semantics or safe execution. Do not use introspection to establish trust in unknown plugins.

Maintain the lesson-specific evidence filenames where specified. For an ordinary standalone example run `python -W error example.py` after saving the trusted block as `example.py`. Where a lesson provides `unittest`, run its documented entry point. Do not concatenate standalone examples into one script if the lesson expects independent processes. Retain the actual command, expected outcome, output and failure correction. Timing demonstrations are local, bounded measurements: do not present an observed speedup as a general property of metaclasses or registry architecture.

## 7. Integrated project — controlled declarative data-transform executor

Start with [Projects/README.md](Projects/README.md), then implement [the complete project specification](Projects/01-explicit-registry-and-declarative-api-lab.md). The supplied category roadmap §5.2 defines the original domain and M26-A1–A8. The specification is the detailed implementation and error contract. Do not copy the metric runner from 26.11 or the multi-step DSL from 26.10 as a replacement for the original project.

| Baseline boundary | Required contract |
|---|---|
| Transport | Exact bytes, at most 256 bytes, strict UTF-8 JSON; project specification rejects BOM |
| Shape | One object with exactly `op` and `value`; reject duplicate fields, nonfinite tokens and malformed input |
| Identifier | ASCII identifier, 1–32 characters; no arbitrary attribute lookup or import path |
| Value | Exact integer in [-100, 100], including both endpoints; reject Boolean and coercion |
| Operations | Trusted `double` and `square` only until approved independent extension |
| Output | Exact integer in [-10000, 10000]; verify both output contract and mathematical correctness |
| Registration | Explicit startup composition, duplicates fail without replacement; independent read-only snapshot |
| Execution | Single synchronous side-effect-free operation; selected handler once, zero calls on rejection; unknown operation clear `ValueError` or subclass |

```text
Trusted startup: known functions -> explicit registration -> copied read-only mapping
                                                            |
Request: bounded bytes -> parser -> validated Job -> lookup + execute -> result check
                                                            |
                                                    controlled error
```

A read-only proxy over a mutable mapping can still reflect changes to that mapping; make an independent copy before publishing. A copied mapping does not deeply freeze functions, captured state or handler objects. Publication is startup-only for this project; no concurrent mutation is required. The executor receives trusted dependencies, never a request-specified callable or import path. Keep invalid-input error messages actionable without echoing sensitive input. A well-validated schema is not an isolation boundary for hostile code.

The implementation sequence has six milestones: requirements and trust model; pure handlers and registry; parser and normalized `Job`; executor and composition; architecture comparison and ADR; security review and independent extension. Follow the detailed milestone outputs and test matrix in the specification. Keep the implementation in a separate workspace. Use the project's approved dependency setup and run its tests from the implementation root using `python -W error -m pytest -q`. Do not run this command in the curriculum documentation folder expecting it to execute nonexistent learner code.

### 7.1 Project acceptance summary

| ID | Mandatory condition | Evidence to produce |
|---|---|---|
| M26-A1 | Exact bounded schema; reject invalid UTF-8, duplicates, Boolean values | Negative parser tests |
| M26-A2 | Duplicate names cannot replace original handler; unknown names never dispatch | Registry and executor tests |
| M26-A3 | Signature shape and result contract enforced; limitations documented | Wrong arity/return tests |
| M26-A4 | Independent registries and snapshots; read-only published mapping | Isolation tests |
| M26-A5 | Both operations correct at normal and boundary values and failures | Unit and integration fixtures |
| M26-A6 | No untrusted execution/import/attribute lookup; cap and trusted handler policy | Security review and tests |
| M26-A7 | Compare hook/decorator/metaclass alternatives and justify simpler design | Comparative evidence and ADR |
| M26-A8 | Independent extension and deliberate duplicate or boundary defect caught | No-AI change and failing/passing unchanged test logs |

All eight must be demonstrated by the learner. Internal authoring validation or sample output does not count. A score cannot compensate for a failed mandatory criterion. Do not submit a complete AI-produced solution as your independent implementation.

## 8. Security, resource management and architecture boundaries

Treat external configurations, model outputs, user strings and source obtained from outside the trusted exercise as data. They must not control code execution, imports, unrestricted attribute names, class names, callables or shell commands. Use the lesson's fixed developer-written `eval`/`exec` demonstrations only in a disposable local process. Never replace constants with submitted text. Do not test sandbox escapes or run malicious samples. `ast.literal_eval` and structured JSON parsing have resource limits; parse bounded inputs, then validate exact schema and semantic constraints. AST allowlists, empty globals or virtual environments are not comprehensive sandboxes. Do not deserialize untrusted pickle data.

Inspect trusted objects only, recognizing that attributes, descriptors, wrappers and callable introspection may have side effects or expose information. Do not log full instance dictionaries, process environments, credentials or raw user input. Use synthetic requests, sanitized error categories and small local fixtures. Do not attach debuggers to unrelated processes or execute unreviewed code. Review imports and dependency provenance before running any generated program or test suite. Tests can execute code during collection as well as during test execution.

Manage time, memory and state: keep AST examples small; bound source size and traversal, without claiming post-parse checks bound parser allocations; keep registries and snapshots scoped; avoid unbounded generated classes or strong-reference caches; do not introduce recursive workflow execution, automatic retries or concurrent registry mutation into the baseline. Keep benchmark loops bounded and report workload, samples and environment. Close local files and restore temporary state. If a task requires unavailable infrastructure, stop and document the limitation rather than inventing a result.

### 8.1 Choosing the mechanism

| Requirement | Default mechanism | When to consider something else |
|---|---|---|
| Fixed known operation | Direct call | Need actual runtime choice among approved operations |
| Runtime selection | Explicit mapping / registry with injected dependencies | Framework contract genuinely demands declaration-time registration |
| Cross-cutting behavior | Function composition or configured decorator | Stateful callable object if the lifecycle requires it |
| Configured record or validator | Ordinary class/dataclass with instance configuration | Different type identity or class-level interface is genuinely required |
| Subclass policy | Ordinary inheritance or `__init_subclass__` | Need namespace preparation or other class-construction capability not expressible with simpler hooks |
| Source analysis | AST visitor, report-only | Controlled transformation if migration requirements and review justify it |
| User-supplied declarative request | Bounded data schema and explicit dispatch | More elaborate DSL only with real requirements, bounded grammar and documented permissions/failure behavior |

A metaclass is a tool for construction policy, not a proof of good architecture. Test alternatives using the same behavior, compare hidden state, discovery, error paths, dependency ownership, typing, debugging, resource costs and maintenance. Record an architecture decision with context, options, chosen design, consequences and trigger for reconsideration.

## 9. Assessment, evidence and completion

Follow each lesson's entry diagnostic, guided exercise, independent coding tasks, knowledge check and mastery criteria. Attempt [practice questions](practice-questions.md) independently once available; apply [completion-gate.md](completion-gate.md) after the project. These are separate scheduled assessment documents; this guide does not replace or pre-answer them.

| Evidence bundle | Minimum purpose |
|---|---|
| Lesson practice | Predictions, original scripts, actual outputs, negative tests and an explanation for each lesson |
| Environment | Exact runtime/build, OS, dependency versions and reproducible commands; separate tested vs untested cells |
| Project | Own implementation, meaningful tests, all M26-A1–A8 and documented assumptions/limitations |
| Architecture | Comparative experiment and ADR explaining why uncontrolled dynamic execution is excluded |
| Independent defense | Explain a failure, repair it without AI, preserve original test expectations and rerun evidence |
| Security/compatibility review | Trust boundaries, no arbitrary execution, authorized local activities, resource limits, known blockers |

The category roadmap requires all numbered lessons and every mandatory project criterion, actual logs and known limitations. A high score cannot override a security, correctness or compatibility blocker. Use the project specification's supplementary rubric only as formative feedback, not as a replacement for its eight gates. Do not mark a missing assessment, untested mandatory platform or missing prerequisite as passed. If a required check cannot run, mark it blocked and record the next action. Optional experiments may be labeled unrun with scope explicitly stated. Learner status begins pending; no completion is awarded by this README.

### 9.1 Suggested progress record

Maintain a record in the existing progress tracker or your practice workspace, not as new mandatory curriculum files. For each of the eleven lessons record date, readiness, code evidence, independent exercise evidence, assessment outcome, limitations and remediation. Then record project milestones and eight acceptance conditions individually. Use `Pending`, `In progress`, `Pass`, `Needs remediation`, `Blocked`, or `Not applicable` with reasons. Keep generated material, authoring validation, learner work and formal completion distinct. A downloaded file is a resource, not a completed lesson.

### 9.2 AI-assisted coding boundaries

Use AI as a reviewer or explainer after making your own attempt. Predict behavior, implement core logic, design expected results, and solve independent assessment tasks without AI. For assisted changes, read the full diff, verify imports and dependencies, check that tests were not deleted, skipped or weakened, and rerun them with independent cases. Do not accept a generated claim of success without actual evidence. For the required deliberate defect experiment, change only the intended implementation, keep the test source unchanged, observe a relevant failure, restore the correct code, and observe a pass. Explain the mechanism in your own words, without AI assistance. This module assesses your engineering judgment, not the ability of a coding assistant to produce code.

## 10. Troubleshooting and recovery

| Symptom | First investigation | Appropriate recovery |
|---|---|---|
| Missing attribute or unexpected `AttributeError` | Is it absent or did a property/hook fail internally? | Inspect trusted object safely; test exact failure; avoid indiscriminate fallback. |
| Wrapper reports correct signature but behaves incorrectly | Check actual argument forwarding and invocation count | Add regression tests with positional/keyword arguments and exceptions. |
| Registry missing or duplicates an operation | Examine construction and publication order, import effects, mapping ownership | Explicit startup assembly; reject duplicates; inject independent snapshot. |
| Metaclass conflict | Inspect bases' metaclasses and MRO requirements | Prefer composition or ordinary hook if possible; do not blindly combine metaclasses. |
| AST parses but compile fails | Check mode, context and locations | Reproduce a fixed small example; validate the generated tree without executing user code. |
| Invalid JSON or unexpected execution | Check byte limit, schema, exact types, operation allowlist and call counts | Reject before invocation; no fallback to eval or dynamic import. |
| Test passes only in notebook or full suite | Check hidden state, globals, imports and environment | Fresh process, independent registry, focused test followed by full suite. |
| Python or pytest unavailable | Verify selected interpreter and approved artifacts | Record blocked dependency; use local standard-library lessons; do not fake project tests. |
| Different output across versions | Identify documented vs implementation-specific behavior | Preserve both actual outputs with versions; avoid assuming compatibility. |

## 11. Downstream relationships and scope boundaries

After meeting the module gate, Module 27 builds on ASTs, compilation, introspection and disciplined evidence to investigate CPython bytecode, frames, imports, allocators, GIL/subinterpreters and monitoring. It additionally requires Modules 08, 09, 13, 19, 21, 24 and computer/OS fundamentals. A passed registry project alone does not satisfy those entry diagnostics. Do not introduce interpreter internals or JIT experiments prematurely here.

Stage 2 (Data Structures & Algorithms) uses the same habits of stable contracts, bounded work, repeatable tests and explicit complexity analysis; its algorithmic patterns and capstones remain separate. In software engineering, the module supports plugin architectures and testable services. Data engineering uses bounded transform specifications and migration analysis. ML engineering uses explicit feature processors, model-evaluation metrics and inference adapters; MLOps uses version-aware runtime validation and deployment contracts. AI engineering applies validated tool selection and trusted execution boundaries. These are transfer examples, not a claim that this module alone establishes production competence in these disciplines. Distributed systems, GPU kernels, large-scale serving, authorization infrastructure, compiler development and production sandboxing require their own curricula and evidence.

## 12. Start and handoff

Begin with [26.01 — Introspection](SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) after completing readiness checks. Work through the eleven lessons, then use the project navigator and specification. Finish the independent practice and completion gate when both are available. Advance to Module 27 only after the required learner evidence and its prerequisite checks are satisfied.
