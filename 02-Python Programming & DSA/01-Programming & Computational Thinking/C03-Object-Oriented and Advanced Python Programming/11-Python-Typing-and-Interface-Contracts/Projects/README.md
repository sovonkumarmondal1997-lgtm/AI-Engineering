# Module 11 — Practical Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Directory:** `Projects/`  
**File:** `README.md`  
**Scheduled design position:** C03 31/69 · M11 13/17

## 1. Start here

This directory is the practical integration entry point for Module 11. You will build a small, local Python validation component that receives uncertain data, establishes an explicit runtime contract, and exposes predictable typed values to application code. You will then prove the static contract and the runtime behavior separately.

A type annotation describes a type relationship; it does not enforce the validity of an external record. A checker may accept `qty: int` while a particular value is negative or Boolean. A `Protocol` establishes a static interface, not proof of correct implementation behavior. The project brings these distinctions together in a single independently implemented component.

### Project index

| Project | Difficulty and workload | Primary specification | Intended outcome |
|---|---|---|---|
| P01 — Typed Validation Contracts | Intermediate Python; 6–9 hours including tests and review, excluding remediation and wrapper revisit | [01-typed-validation-contracts.md](01-typed-validation-contracts.md) | Strict record parser, typed models, pluggable validators, generic batch helper, optional lookup, separate static/runtime evidence |

There is one project in the original directory. Save this README beside `01-typed-validation-contracts.md` in the original `Projects/` folder so its relative links resolve when the module is assembled. This README provides navigation, setup, execution and submission guidance. The project brief is the authoritative local specification for functional rules, scaffolding, independent exercises, acceptance matrices and defense questions. Read it before implementing anything. A README, a proposed design, or a generated implementation is not evidence of your completion.

```text
Projects/
├── 01-typed-validation-contracts.md
└── README.md
```

The learner-created Python workspace is separate from this curriculum directory. Do not add the generated Python source, virtual environment or test logs to this original Markdown tree.

## 2. Learning objectives and project scope

After implementation, you should be able to demonstrate the following with your own source and evidence:

| Capability | Practical demonstration |
|---|---|
| Typed boundary | Accept `object` and narrow it before constructing a fresh `StockRow` |
| Domain modelling | Build a frozen `StockRecord` with explicit scalar invariants |
| Behavioral contracts | Reject invalid input deterministically, preserve input and propagate documented exceptions |
| Structural typing | Inject two compatible validators into the same consumer without changing it |
| Generics | Preserve the return type of a validation callback through a bounded collection helper |
| Optional results | Correctly distinguish absent lookup from a record containing zero quantity |
| Static verification | Explain actual positive and intended-negative checker results and repair an underlying diagnostic |
| Runtime verification | Independently test normal, invalid, boundary, interaction and failure cases; detect controlled defects |
| Independent engineering | Defend the implementation, modify a small behavior without AI, and document reproducible evidence |

The domain is synthetic inventory data, not a live inventory system. The core accepts already-decoded Python objects. No database, web server, API credentials, remote model provider, paid service, schema-validation package, packaging workflow or deployment is required. More advanced middleware and the `ParamSpec` instrumentation stretch are not required to begin the core project; the wrapper acceptance case TYP-07 is revisited after M12.05.

## 3. Prerequisites and lesson navigation

Before starting, complete the admission tasks in [project brief §2](01-typed-validation-contracts.md). A missing capability is a reason to revisit its owning lesson, not to copy an implementation. Record the outcome of each admission check in your project notes.

Earlier knowledge: M06 explicit validation and exceptions; M08 environment isolation; M09 automated tests; M10 composition and dataclasses. M04 closures and a decorator preview support the later wrapper revisit. Core work does not require completion of advanced decorators.

The category roadmap's recommended **study order** is reproduced below. It is not the file-generation sequence: the prompt scheduled M11.10 before M11.08–09 for authoring, while the roadmap recommends studying M11.10 after them. All eleven lessons belong to the project prerequisites.

| Order | Lesson | Project application |
|---:|---|---|
| 1 | [M11.01 — Annotations, optional, union and collection types](../SC01-Type-Annotations-Aliases-and-Generics/01-annotations-optional-union-and-collection-types.md) | `object` input, `int` quantity, nullable lookup |
| 2 | [M11.02 — Type aliases and generics with TypeVar](../SC01-Type-Annotations-Aliases-and-Generics/02-type-aliases-and-generics-with-typevar.md) | Error aliases, batch output type relationship |
| 3 | [M11.04 — Advanced typing essentials](../SC01-Type-Annotations-Aliases-and-Generics/04-advanced-typing-essentials.md) | Explicit contracts and limits of annotations |
| 4 | [M11.05 — Modern generics and TypedDict](../SC01-Type-Annotations-Aliases-and-Generics/05-modern-generics-typeddict-and-type-parameter-syntax.md) | Required dictionary keys; legacy syntax is sufficient for the core |
| 5 | [M11.03 — Narrowing, overloads and Literal](../SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/03-type-narrowing-overloads-and-literal-types.md) | Narrowing and fixed error vocabulary; overloads are not required |
| 6 | [M11.11 — Variance, Annotated, TypeGuard and TypeIs](../SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/11-type-variance-annotated-typeguard-and-typeis.md) | Callback compatibility and unsound predicate counterexample |
| 7 | [M11.06 — Protocols, interfaces and dependency inversion](../SC03-Protocols-Interfaces-and-Callable-Contracts/06-protocols-interfaces-and-dependency-inversion.md) | `Validator`, independent consumer and injection |
| 8 | [M11.07 — Structural vs nominal typing and test doubles](../SC03-Protocols-Interfaces-and-Callable-Contracts/07-structural-vs-nominal-typing-and-protocol-test-doubles.md) | Scenario fake and shared consumer contract |
| 9 | [M11.08 — Type-checker diagnostics, Any, object and cast](../SC04-Type-Checker-Diagnostics-and-Runtime-Validation/08-type-checker-diagnostics-any-object-and-cast.md) | Strict checker, isolated diagnostic fixtures, no type escapes |
| 10 | [M11.09 — Runtime validation vs static type checking](../SC04-Type-Checker-Diagnostics-and-Runtime-Validation/09-runtime-validation-vs-static-type-checking.md) | Explicit boundary checks and independent runtime tests |
| 11 | [M11.10 — ParamSpec and callable interfaces](../SC03-Protocols-Interfaces-and-Callable-Contracts/10-param-spec-and-typing-callable-interfaces.md) | `Callable[[object], T]` for core batch helper; parameter-preserving wrapper orientation |

Self-check before admission: can you explain why `True` and `0` require different runtime treatment, why a typed dictionary is not a schema validator, and how to use one consumer with two injected collaborators? Can you write a failing test, then isolate a checker-negative file without including it in the passing suite? If not, revisit the corresponding lesson before attempting the full project.

## 4. Architecture at a glance

```text
         already-decoded raw object
                     |
                     v
                parse_row
             /             \
     ValidationError      StockRow (fresh dictionary)
                              |
                              v
                          StockRecord (frozen scalar fields)

         LocalValidator       FakeValidator (tests)
                 :                 :
                 +.................+
                         :
                         v
                   Validator Protocol
                         ^
                         |
                  receive(validator, raw)

        validate_many(items, parse) -> tuple[T, ...]
        find_record(records, sku) -> StockRecord | None
```

Dotted lines express structural conformance; they do not represent inheritance, execution order or automatic runtime checks. `LocalValidator` actually validates input. The fake supplies controlled success and error scenarios and is not a general input sanitizer. The consumer accepts a collaborator and delegates exactly once; it does not choose the concrete validator.

| Component | Responsibility |
|---|---|
| `errors.py` | Fixed field/code vocabulary and `ValidationError` |
| `models.py` | Frozen `StockRecord` and scalar invariant checks |
| `contracts.py` | `StockRow`, aliases and `Validator` protocol |
| `validators.py` | Parser, local validator and generic batch helper |
| `consumer.py` | Protocol-based delegation and first-match optional lookup |
| `demo.py` | Composition root and synthetic smoke run |
| `tests/`, `typing_cases/` | Independent runtime tests and isolated static fixtures |

Use the component boundaries in [project brief §§3–4](01-typed-validation-contracts.md). Keep the parser separate from storage and conversion. Do not introduce an unnecessary class hierarchy, dependency-injection framework or external schema library.

## 5. Workspace and tools

### 5.1 Requirements

| Item | Requirement |
|---|---|
| Interpreter | Supported patch release in Python 3.13 series; record actual executable and version |
| Operating system | Local Windows, Linux or macOS environment with ordinary user permissions |
| Editor and terminal | Any local editor and shell capable of running Python |
| Standard library | `typing`, `dataclasses`, `collections.abc`, `unittest`; `venv` for isolation |
| Static checker | `mypy==1.15.0` teaching pin, or one authorized compatible checker (e.g. Pyright) with recorded configuration and diagnostic differences |
| Third-party runtime dependencies | None |
| Internet | Only if needed for approved checker installation; not required to run the completed core runtime project |

The pin is a reproducibility choice, not a claim of the newest or most secure release. Do not use a deprecated interpreter solely to match an example. Actual compatibility with other interpreter/checker combinations needs its own verification. A virtual environment isolates Python dependencies, not arbitrary code execution.

### 5.2 Create a disposable local workspace

Choose an empty, writable directory named `typed-validation-lab` outside the curriculum tree. Open your terminal in that directory. Record its actual local path (redact personal account details in shared evidence). Never overwrite an existing project or use administrator privileges for this lab.

```bash
python --version
python -m venv .venv
```

If your system uses `python3` or `py -3.13` to select the intended base interpreter, use that executable for environment creation. Verify that it is Python 3.13 before continuing.

Activate the environment using one applicable command:

```bash
source .venv/bin/activate
```

The preceding command is for POSIX-compatible shells. For Windows PowerShell, use the following only if local execution policy permits:

```powershell
.\.venv\Scripts\Activate.ps1
```

If activation is not available, do not weaken execution policy. Substitute `.venv/bin/python` on POSIX or `.\.venv\Scripts\python.exe` in PowerShell for `python` in the remaining instructions.

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
python -m pip --version
python -m pip install "mypy==1.15.0"
python -m mypy --version
```

Install only through an authorized package source or approved wheel cache. If installation fails, preserve the actual error. You may continue local runtime implementation; the static acceptance requirements stay blocked. Do not install an unrelated package that happens to have a similar name. Do not bypass network restrictions or change system Python.

### 5.3 Implementation workspace layout

Create the following files as you reach the corresponding checkpoint. These are **your implementation outputs**, not hidden assets required to understand the curriculum. `FakeValidator` is implemented by you in the contract-test workspace; the brief supplies partial scaffolding and seed tests rather than a full solution.

```text
typed-validation-lab/
├── errors.py
├── models.py
├── contracts.py
├── validators.py
├── consumer.py
├── demo.py
├── mypy.ini
├── tests/
│   ├── test_contracts.py
│   ├── test_parser.py
│   ├── test_batch.py
│   └── test_runtime_only.py
├── typing_cases/
│   ├── positive.py
│   ├── negative_fields.py
│   ├── negative_signature.py
│   ├── negative_calls.py
│   ├── negative_attributes.py
│   └── false_predicate.py
└── evidence/
    ├── environment.txt
    ├── decisions.md
    ├── static-positive.txt
    ├── static-negative.txt
    ├── runtime-tests.txt
    ├── defect-checks.md
    └── acceptance.md
```

The virtual environment and caches are disposable and omitted from the tree above. The optional `stretch/` directory is created only for the later revisit. Keep source, tests, fixtures, configuration and evidence distinct. Evidence logs and runtime-generated outputs belong in the local workspace, not the curriculum source tree. Do not commit the virtual environment, caches, credentials or real records.

## 6. Synthetic inputs and expected behavior

Read [project brief §3](01-typed-validation-contracts.md) for the exact requirements and error precedence. These examples are acceptance predictions, not observed run results. The input is an exact built-in dictionary with exactly `sku` and `qty`, both required. Keys must be exact strings. `sku` is a nonempty exact string; `qty` is an exact nonnegative integer. Do not trim, coerce, normalize or substitute defaults. In particular, nonempty whitespace strings are accepted by this specific contract. There is no quantity upper bound in the core rule.

| Input | Expected output or error |
|---|---|
| `{'sku': 'A', 'qty': 2}` | `StockRecord(sku='A', qty=2)` and fresh row |
| `{'sku': 'Ω', 'qty': 0}` | Valid record; zero retained |
| `{'sku': ' A ', 'qty': 0}` | Spaces and zero retained |
| `{}` | `sku:missing_key` |
| `{'sku': 'A'}` | `qty:missing_key` |
| `{'qty': '2', 'extra': 1}` | `record:extra_key` (before missing SKU) |
| `{1: 2}` | `record:extra_key` |
| `['A', 2]` | `record:not_dict` |
| `{'sku': '', 'qty': -1}` | `sku:invalid_sku` |
| `{'sku': 'A', 'qty': True}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': '2'}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': -1}` | `qty:invalid_qty` |

Use synthetic literals from the brief and create independent variations, including subclasses and malformed containers. Assert the input remains unchanged on success and failure. The generic batch helper accepts tuples of 0–100 items, rejects 101 before callback invocation, stops at the first failure and returns no partial result. Callbacks must be pure for the core contract (test spies may record local calls). No rollback is promised. Lookup returns the first matching record by identity or `None`; repeated SKUs are permitted. These are local project-specific requirements, not universal production validation policies.

## 7. Implementation workflow

Use the detailed guided checkpoints G01–G05 in the project brief; replace intentional TODO bodies yourself. Do not use the README to skip the independent tasks.

| Phase | Activity | Exit evidence |
|---|---|---|
| 1. Design and admission | Write the data, error and ownership contracts before coding | Admission checks and design notes |
| 2. G01–G03 | Define exceptions/model, typed dictionary/protocol, implement parser and batch contract | Valid and invalid cases with independent expectations |
| 3. G04–G05 | Implement consumer, lookup and composition-root demonstration | Inject local and fake collaborators; trace smoke run |
| 4. I01–I03 | Complete independent parser, callable, test-double and diagnostic tasks | Annotated implementation and test cases; no TODO bodies |
| 5. Verify | Run static positive/negative fixtures, runtime suites and controlled defects | Actual results linked to requirement IDs |
| 6. Review and defend | Restore baseline, review safety and architecture, complete independent modification | Evidence package and mastery defense |

The workload estimate in §1 belongs to the project brief; this README adds no separate time quota. If you are blocked, remediate the smallest failed capability before progressing. Do not change requirements or delete failing tests to match a convenient implementation.

## 8. Run and verify the completed core

Run the commands from the local `typed-validation-lab/` root using your selected Python environment. These commands assume you have created the files in §5.3 and implemented the brief. Missing files or incomplete starter methods are not successful execution. Do not execute the checker-negative files as ordinary Python scripts.

### 8.1 Smoke run

```bash
python demo.py
```

For the sample in G05, compare the actual output to the brief's expected output:

```text
{'sku': 'A', 'qty': 2}
StockRecord(sku='A', qty=2)
1 2
0
True
True False
qty:invalid_qty
```

Explain the fresh dictionary identity, valid zero quantity, missing lookup and exception before proceeding. The smoke run is a small behavior check, not full acceptance.

### 8.2 Runtime suites

```bash
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
```

Both runs must execute the required scenarios. `-O` can remove ordinary Python `assert` statements; external validation must remain explicit. The unittest assertion methods still run. Verify that tests were discovered; a zero-test or unintended-skipped run is not sufficient. Map actual test names (including subtests) to R01–R18 in the brief. Test the real local parser and fake consumer behavior, direct domain invariants, ownership, deterministic errors, failure propagation, callable order, bounds and lookup. Do not equate a method count with scenario coverage.

### 8.3 Positive static gate

Create `mypy.ini` as specified in the brief:

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
warn_unused_ignores = True
```

```bash
python -m mypy --config-file mypy.ini errors.py models.py contracts.py validators.py consumer.py demo.py typing_cases/positive.py tests/test_contracts.py tests/test_parser.py tests/test_batch.py
```

Expect successful checking of the explicit passing file set, including `assert_type` expectations in the positive fixture. The intentional runtime-only invalid constructor fixture is excluded from the positive checker target, but remains in both runtime test runs. Include all additional ordinary implementation and positive test files you create in the static gate; do not exclude an ordinary file to hide errors. Record the exact tool version, configuration and actual target list. `strict` is a checker-specific bundle of options, not a guarantee against all unsound typing. If using authorized Pyright instead, configure strict checking for Python 3.13 and equivalent passing/negative target isolation; record the actual equivalent commands rather than mixing checker results.

### 8.4 Intentional negative static cases

Run each file separately and record the intended file/line and diagnostic, not just a nonzero exit status. A missing import, command failure or syntax error is not evidence of the intended type incompatibility.

```bash
python -m mypy --config-file mypy.ini typing_cases/negative_fields.py
python -m mypy --config-file mypy.ini typing_cases/negative_signature.py
python -m mypy --config-file mypy.ini typing_cases/negative_calls.py
python -m mypy --config-file mypy.ini typing_cases/negative_attributes.py
```

| Fixture | Expected error sites |
|---|---|
| `negative_fields.py` | N01–N03: wrong quantity type, missing key, extra key |
| `negative_signature.py` | N04–N05: narrow validator parameter and wrong return |
| `negative_calls.py` | N06–N07: incompatible callback and invalid lookup argument |
| `negative_attributes.py` | N08: attribute access on possibly absent result |

Use actual diagnostics to explain root causes. Repair a separate copy of a negative case and demonstrate it passes; keep the original negative fixture intact. Do not replace meaningful annotations with `Any`, unjustified `cast()` calls, or broad ignores. Record the native exit status immediately after each invocation: `echo $?` in POSIX-compatible shells or `$LASTEXITCODE` in PowerShell. Preserve output and version even when a command fails.

### 8.5 Semantic-negative predicate

The false `TypeGuard` fixture is deliberately separate from the checker-negative files. It can be statically accepted and still make an unsafe claim about actual data.

```bash
python -m mypy --config-file mypy.ini typing_cases/false_predicate.py
python -m typing_cases.false_predicate
```

A checker may accept this declaration; do not manufacture a diagnostic expectation. The supplied safe demonstration should show a missing key and a wrong value type disproving the guard. Keep the false predicate out of production logic and passing fixture imports. Record the actual static result and the actual runtime counterexamples separately.

### 8.6 Controlled defect checks

Follow M01–M06 in [project brief §10](01-typed-validation-contracts.md): incorrect integer acceptance, aliasing raw dictionaries, skipped unknown-key checks, wrong collaborator use, swallowed errors and batch order/limit violations. Introduce one defect at a time in a disposable copy, predict a failing test, record the observed failure, restore the source, and rerun the complete baseline (including the optimized run required by EXT-03). Never weaken tests to make incorrect code pass. If a defect survives, add an independent test based on the existing contract and preserve the initial finding. No controlled defect belongs in the submitted implementation.

## 9. Acceptance requirements

The original roadmap acceptance IDs and the project brief's five extended core IDs are preserved here for navigation. The detailed mapping and verification conditions in §13 of the project brief govern the work; this table does not add or waive requirements. Every status begins unverified by the learner.

| ID | Required result and evidence |
|---|---|
| TYP-01 | Valid typed row and model; unchanged input; R01–R02/R08 and positive static evidence |
| TYP-02 | Reject missing/extra keys and non-dict inputs, including precedence; R03–R05/R07/R18 and N02–N03 |
| TYP-03 | Reject Boolean, string and negative quantities without coercion; R06/direct invariants and N01 |
| TYP-04 | Diagnose incompatible validator signatures at N04–N05; repaired copy passes |
| TYP-05 | Same consumer contract for local validator and configured fake; R09–R10 and static structural compatibility |
| TYP-06 | Annotation alone cannot enforce runtime validity; R12–R13 and separate semantic-negative evidence |
| TYP-07 | Preserve correct wrapper calls and reject incompatible calls statically; **deferred until after M12.05**, with separate runtime and static evidence |
| TYP-08 | Known validation error handled or propagated according to contract (here propagation); R09/R11 and exception identity |
| EXT-01 | Generic callback relationship; R14–R16, positive type evidence and N06 |
| EXT-02 | Optional lookup and narrowing; R17, positive fixture and N07–N08 |
| EXT-03 | M01–M06 detected; restored baseline and optimized runtime suite pass |
| EXT-04 | Real checker output/config, no unjustified cast/Any/suppression, root-cause repair |
| EXT-05 | Document architecture, ownership, precedence, constraints, safety, actual evidence and independent defense |

**Core readiness:** all seven non-wrapper TYP IDs and all five EXT IDs require actual evidence. **Full original acceptance:** TYP-07 is not waived, not passed and not a core admission prerequisite. Record it as deferred until the designated revisit. If the governing module gate requires all eight original IDs, full sign-off remains pending until that evidence is supplied. Do not treat missing checker output as a pass, and do not average away critical failures. Runtime success cannot replace a static gate or vice versa.

## 10. Evidence and submission

Submit annotated source and tests, the exact checker configuration, isolated static fixtures, actual execution logs, a short architecture/contract description and independent defense notes. Use the evidence directory from §5.3. Keep your actual local workspace path and revision recorded (and sanitize shared copies); the curricular path in the header is not the code execution path.

| Evidence file | Required contents |
|---|---|
| `environment.txt` | OS, Python executable/version, checker/version, dependency versions, actual workspace, date and invocation |
| `decisions.md` | Contract policies, dependency direction, ownership, error precedence, complexity and limitations |
| `static-positive.txt` | Actual passing target list, config, output and exit status |
| `static-negative.txt` | N01–N08 diagnostic mapping, command/exit status, repaired case and separate semantic-negative checker/runtime results |
| `runtime-tests.txt` | Actual normal and optimized logs, R01–R18 mapping, failures and reruns |
| `defect-checks.md` | M01–M06 changes, predictions, failures, restoration and retests |
| `acceptance.md` | All TYP and EXT rows, statuses and evidence references, blocked/deferred items and remediation |
| Defense notes | Own explanation, independent modification and AI-use disclosure if applicable; attach to decisions or acceptance notes |

Suggested entry format for `acceptance.md` (placeholders, not measured results):

| ID | Expected | Actual | Evidence reference | Status | Next action |
|---|---|---|---|---|---|
| TYP-01 | Valid row/model, unchanged raw input | Not yet run | Pending | Pending | Implement and test |
| TYP-04 | Intended signature errors | Not yet run | Pending | Pending | Run N04–N05 |
| TYP-07 | Wrapper correct calls and bad-call diagnostic | Not yet attempted | After M12.05 | Deferred | Complete revisit |

Use the shared standards when the approved versions are available: `project-readme-template.md` for orientation, `test-plan-and-edge-case-template.md` for scenario mapping, `completion-evidence-template.md` for actual evidence, `code-review-checklist.md` for review, `architecture-decision-record-template.md` for significant decisions and `security-and-data-handling-checklist.md` for safe execution. These are the roadmap's recommended applications; consult the stage's shared standards for current exact requirements. Do not infer approval from these names or duplicate a stage-wide policy here.

### Fresh-workspace handoff check

Before submission, verify that another learner can reproduce the project from the submitted source, configuration and fixtures alone. In a new disposable local directory, reconstruct the workspace without copying `.venv` or caches, recreate the environment, and follow §8. Check the target paths, expected cases, actual runner results and any blocked dependency setup. Use only authorized dependency sources. Do not depend on hidden local files, credentials, environment-specific hard-coded paths, network calls or private fixtures. If another learner has not actually performed the check, describe your own fresh-workspace run as a self-check, not independent human review.

## 11. Practical safety and engineering limitations

- Use only synthetic records and ordinary user permissions. Do not paste real inventories, account identifiers, raw unexpected values, credentials or unrestricted traces into evidence. Report fixed error field/code, not arbitrary input content.
- Preserve the brief's exact-type rules and ownership assumptions. Do not execute input using `eval`, `exec`, dynamic imports or unsafe deserialization. Treat validator callbacks as trusted code, not a sandbox.
- Keep the 100-record batch limit and two-key shape policy; reject oversized inputs before relevant work. These limit selected operations, not total upstream memory, string sizes, arbitrary callback cost or CPU use. Do not construct huge inputs to test exhaustion.
- Assume no concurrent input mutation. Frozen dataclasses restrict ordinary assignment; neither frozen models nor protocols are security or authorization boundaries. The project is not a transaction manager; stopping early does not roll back callback side effects.
- No paid APIs or cloud resources are needed. Clean up only inspected generated files/caches in your disposable workspace, deactivate an activated environment with `deactivate`, and retain the source and evidence intentionally. Do not use recursive deletion on an unspecified path or remove the curriculum documents.

No production-readiness, deployment, comprehensive security or performance certification is implied. The project validates already-decoded data and excludes transport, persistence, authorization, concurrency, schema evolution, packaging and production monitoring. Packaging and publication belong to M22.

## 12. Independent mastery and next steps

Complete the brief's §14 defense and independent modification challenge without AI assistance first. Explain one actual diagnostic, one false narrowing claim, one identity/ownership distinction, one collaborator interaction failure and one reason the static and runtime gates cannot substitute for each other. Demonstrate a new case with an independently chosen expected value. Do not submit an AI-generated explanation as proof of your reasoning; if AI assisted implementation or debugging, record what changed, review and test it, and reproduce the relevant mechanism yourself.

For module-level navigation, see [Module README](../README.md), [completion gate](../completion-gate.md), [practice questions](../practice-questions.md) and [module roadmap](../roadmap-Python-Typing-and-Interface-Contracts.md). These are the original scheduled paths. During curriculum authoring, a later support file may not yet exist or be approved; do not infer that it is complete from the link. Follow the project brief now and apply the approved completion gate once available. This file does not establish module completion or authorize skipping the gate.

Reuse the completed and verified validation contract as a conceptual building block for the stage's `06-reusable-python-validation-library/` and typed risk-review inputs. Re-evaluate domain policy and rerun tests for the new use case; do not blindly copy inventory assumptions. Return to the typed wrapper after M12.05 and record TYP-07 evidence. Do not move on merely because the project README or project brief has been authored.
