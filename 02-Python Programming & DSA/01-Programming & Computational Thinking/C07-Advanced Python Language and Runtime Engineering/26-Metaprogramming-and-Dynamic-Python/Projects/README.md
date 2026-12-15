# Projects — Module 26: Metaprogramming and Dynamic Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Location:** `Projects/README.md`  
**Classification:** Project navigation, implementation and verification guide  
**Scheduled position:** Category 24/44 · Module 13/16

> This is the curriculum project navigator, not the README of a completed application. Read the project specification, implement the system yourself, and produce your own evidence before claiming any acceptance criterion. The specification is the detailed contract; this guide organizes the work without replacing it.

## 1. Start here

| Project | Purpose | Expected effort | Learner status |
|---|---|---|---|
| [01 — Explicit Registry and Declarative API Lab](01-explicit-registry-and-declarative-api-lab.md) | Build and defend a small, controlled data-transform executor | 8–12 hours of implementation and verification; allow more time for prerequisite remediation | Pending — not assessed |

This is the only integrated project in this folder. The exercise develops the ability to choose the **simplest mechanism that meets an engineering requirement**, rather than using metaclasses, dynamically generated classes or code execution merely because Python supports them. A configurable data-processing system should allow a caller to select approved operations without supplying executable code.

Use the [project specification](01-explicit-registry-and-declarative-api-lab.md) for the complete requirements, interface contracts, test matrix, architecture decision record (ADR), independent extension and defense questions. The source curriculum's category roadmap, `C07-Advanced Python Language and Runtime Engineering.md`, §5.2, defines the original project contract and M26-A1–A8. Consult that supplied roadmap alongside the specification; its storage location is not fixed inside this module, so no guessed relative link is provided.

**Navigation:** [Module README](../README.md) · [Module completion gate](../completion-gate.md) · [Practice questions](../practice-questions.md). These are original scheduled paths; if a supporting file has not yet been delivered, record it as pending rather than treating the link as proof that the document exists. Do not create substitute curriculum files.

### Learning objectives

By the end of the project you should be able to:

- Translate a bounded declarative job into a typed representation and explicit execution contract.
- Implement isolated registration, reject duplicate keys, validate call shape and inject a stable read-only registry snapshot.
- Separate parsing, validation, selection, invocation and output verification; demonstrate rejection without handler invocation.
- Compare explicit registration with decorator, subclass-hook, factory and metaclass alternatives under a shared behavioral requirement.
- Test normal, malformed, boundary, failure and isolation cases using independent expected results.
- Explain the trust model, resource limits, dependency ownership and limitations of introspection and type annotations.
- Independently extend the approved operation vocabulary, detect an intentional defect using unchanged tests, and defend the design without AI assistance.

## 2. Readiness and lesson navigation

Complete the numbered lessons in their original order. Use the following map to revisit specific prerequisites during implementation; it does not replace the lessons.

| Lesson | Practical dependency |
|---|---|
| [26.01 — Introspection](../SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) | Trusted callable inspection and signature binding |
| [26.02 — Dynamic attributes](../SC01-Introspection-and-Dynamic-Attributes/02-getattr-setattr-and-dynamic-attribute-access.md) | Why external names must not select arbitrary attributes |
| [26.03 — Parametrized and class-based decorators](../SC02-Decorators-Class-Factories-and-Registries/03-parametrized-and-class-based-decorators.md) | Declaration-time registration alternative and callable contract |
| [26.04 — Class decorators and factories](../SC02-Decorators-Class-Factories-and-Registries/04-class-decorators-and-class-factories.md) | Factory/class alternatives and lifetime |
| [26.05 — Subclass hooks and registries](../SC02-Decorators-Class-Factories-and-Registries/05-init-subclass-and-subclass-registries.md) | Automatic registration, ownership and import effects |
| [26.06 — Dynamic class creation](../SC03-Dynamic-Class-Creation-and-Metaclasses/06-type-and-dynamic-class-creation.md) | Evaluate whether generated types solve a real need |
| [26.07 — Metaclasses](../SC03-Dynamic-Class-Creation-and-Metaclasses/07-metaclasses.md) | Class-creation policy comparison; do not make it a baseline dependency |
| [26.08 — AST and code generation](../SC04-AST-Code-Generation-and-Safe-Declarative-Design/08-ast-and-code-generation-basics.md) | Distinguish parsing from execution; no AST interpreter required |
| [26.09 — Dynamic execution security](../SC04-AST-Code-Generation-and-Safe-Declarative-Design/09-eval-exec-and-their-risks.md) | Reject executable input and use validated structured data |
| [26.10 — Declarative APIs and mini-DSLs](../SC04-AST-Code-Generation-and-Safe-Declarative-Design/10-designing-declarative-apis-and-mini-dsls.md) | Define syntax, semantics and restricted dispatch |
| [26.11 — Explicit registries](../SC04-AST-Code-Generation-and-Safe-Declarative-Design/11-prefer-explicit-registries-over-unnecessary-metaprogramming.md) | Composition root, snapshots, comparison and DI |

Earlier knowledge required by the project specification and roadmap: Module 09 (testing); Modules 10–11 (objects and interfaces); Module 13 (attribute semantics, descriptors and MRO); Module 16 (plugin/registry architecture and API contracts); Module 17 (secure input validation); Module 23 (review). Use Module 24 for compatibility evidence, Modules 15/20 for dependency management as appropriate, and Module 19 for reasoning about future concurrency changes. The baseline does not require concurrency. Follow the readiness diagnostics in the specification §2.

Before coding, independently explain or demonstrate these five checks in `evidence/readiness.md`: callable selection without invocation of other functions; `signature(...).bind(0)` and its limits; isolated mapping versus live proxy; exact integer versus Boolean; one positive and one rejection test with a call-recording spy. Also complete the specification's lifecycle trace and parse/validate/authorize/dispatch distinction. If any check fails, revisit the corresponding lesson before moving on. Do not mark a prerequisite passed just because the material exists.

## 3. Contract at a glance

The specification §4 and §7 are authoritative for the detailed interfaces and errors. Keep the original §5.2 roadmap domain unchanged:

| Boundary | Baseline requirement |
|---|---|
| Transport | Exact `bytes`, at most 256 bytes inclusive; strict UTF-8 JSON, no BOM |
| Shape | One object, exactly `op` and `value`; reject duplicate decoded keys, extra or missing fields and trailing data |
| Identifier | Exact string, ASCII Python identifier, 1–32 characters; no trimming or case-folding |
| Value | Exact `int`, −100 to 100 inclusive; no Boolean, float, string coercion or nonfinite constants |
| Published operations | `double`, `square` only, until an approved independent extension |
| Result | Exact `int`, −10,000 to 10,000 inclusive; verify mathematical correctness separately |
| Registry | Developer-controlled startup; invalid/duplicate registration changes nothing; independent read-only snapshot |
| Execution | One synchronous trusted handler per accepted job; no fallback, retry or partial result |
| Failure | Unknown name is a clear `ValueError` (or subclass); controlled request, registration and execution errors as specified |

A valid identifier is not necessarily an available operation. A syntactically valid unknown name may be normalized into a `Job`, then must fail at lookup with zero handler calls. Only the approved published snapshot selects the handler. The specification's more detailed error codes, exact types and chosen BOM policy apply; do not invent new public behavior in this navigator.

### Synthetic examples (expected outcomes, not test results)

| UTF-8 request body | Expected outcome |
|---|---|
| `{"op":"double","value":3}` | `6` |
| `{"op":"square","value":-3}` | `9` |
| `{"op":"square","value":-100}` | `10000` |
| `{"op":"double","value":100}` | `200` |
| `{"op":"double","value":true}` | Request error, zero calls |
| `{"op":"double","value":101}` | Request error, zero calls |
| `{"op":"double","op":"square","value":3}` | Duplicate-field error, zero calls |
| `{"op":"triple","value":3}` | Unknown operation, zero calls |

Keep the lab separate from Lesson 26.10's versioned multi-step DSL and Lesson 26.11's model-evaluation metric runner. Neither changes the baseline. Multi-step execution, external plugins, network endpoints and concurrent registry mutation are out of scope. No ML framework, GPU, cloud service or paid API is required.

## 4. Environment and workspace setup

### 4.1 Required environment

| Component | Requirement |
|---|---|
| Interpreter | Maintained CPython 3.13, conventional build; record the exact patch and build |
| OS | Your local Linux, macOS or Windows installation; verify actual results on that OS |
| Application dependencies | Standard library: `dataclasses`, `inspect`, `json`, `types.MappingProxyType`, `typing` as needed |
| Test dependency | Compatible pytest release, resolved and recorded in your approved development lock/requirements file |
| Tools | Local terminal, text editor, optional version control and optional static checker already studied |
| Data | Synthetic UTF-8 JSON requests only |

Other Python versions, operating systems and interpreter builds are optional compatibility targets, not automatically supported. Do not downgrade a maintained interpreter simply to match an example patch. No dependency is required solely to implement the two arithmetic operations. A virtual environment separates dependencies; it is not a security sandbox.

### 4.2 Create an implementation workspace

Open a terminal in a directory you own, outside the curriculum tree. For a new project only, create a separate workspace. If it already exists, inspect it and reuse it rather than overwriting source or environments. The first commands use the locally selected Python; on Windows, `py -3.13` may be available instead of `python`.

```bash
mkdir explicit-registry-lab
cd explicit-registry-lab
python --version
python -m venv .venv
```

Verify the version before creating the environment. Choose **one** activation command appropriate to your shell:

```bash
source .venv/bin/activate
```

```powershell
.venv\Scripts\Activate.ps1
```

If activation is unavailable or restricted, do not change machine-wide security policy. Run the environment interpreter directly instead: `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows. Substitute that interpreter for `python` in subsequent commands. Check that the interpreter and pip belong to the intended environment.

```bash
python --version
python -m pip --version
python -m pip install pytest
python -m pytest --version
python -m pip check
```

Install pytest only from your approved package source or use reviewed offline artifacts. The install command is a bootstrap, **not** a lock. Record the exact resolved packages in `requirements-dev.txt` or your approved lock format using the established dependency workflow. In a fresh environment with that reviewed requirements file, reproduce with `python -m pip install -r requirements-dev.txt` (or your lock tool's documented equivalent). If packages are unavailable, record provisioning as blocked; do not install unrelated packages or substitute successful compilation for pytest. No network access is required once dependencies are provisioned.

Record a small sanitized fingerprint; save its output in `evidence/environment.md` once that directory exists. This diagnostic is standalone, not a project solution.

```python
import platform
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version

try:
    pytest_version = version("pytest")
except PackageNotFoundError:
    pytest_version = "not installed"

print({
    "implementation": sys.implementation.name,
    "python": platform.python_version(),
    "os": platform.system(),
    "architecture": platform.machine(),
    "debug_build": sysconfig.get_config_var("Py_DEBUG"),
    "free_threaded_build": sysconfig.get_config_var("Py_GIL_DISABLED"),
    "pytest": pytest_version,
})
```

These build flags describe the installed build when available; an absent flag is not an independent test of runtime behavior. Do not dump the full environment, package-index URLs, credentials or private paths into shared evidence.

### 4.3 Workspace map

Use the proposed workspace in specification §6.2, outside the curriculum directory. Its key roles are summarized here. Create implementation and test files yourself; none is supplied by this README.

```text
explicit-registry-lab/
├── transform_lab/      # domain, errors, parser, registry, handlers, executor, composition
├── tests/              # domain, parser, registry, handler, executor, integration, alternatives
├── experiments/        # isolated registration comparisons (not imported by default path)
├── evidence/           # readiness, environment, expected results, tests, review, mutation, extension
├── requirements-dev.txt
├── architecture-and-decisions.md
└── README.md           # your own application README, distinct from this curriculum navigator
```

If you choose equivalent file or interface names, document the mapping in your application README. Keep relative paths and commands consistent. Do not commit `.venv`, caches, credentials or private payloads. The proposed workspace is not an amendment to the curriculum tree.

## 5. Architecture and implementation route

```text
Trusted startup:
  known handlers -> composition root -> registry builder -> copied read-only snapshot
                                                              |
Untrusted request:                                            v
  raw bytes -> parse/validate -> normalized Job -> executor(snapshot)
                                                    | exact lookup
                                                    v
                                              approved handler
                                                    |
                                                    v
                                              result validation -> int or controlled error
```

Maintain a dependency direction from the composition root into the runner, not from the request into the builder. `MappingProxyType` alone is a live read-only view; copy the builder mapping before publication. Membership stability is not deep immutability or thread safety. Inspect only trusted callables; signature binding checks call shape, not types, purity, actual results or whether metadata is truthful. Direct construction of a typed dataclass is not automatically validation; enforce its invariants or revalidate at the public execution boundary. A frozen record is not a security boundary against hostile in-process code.

| Milestone (specification §8) | Work | Evidence before advancing |
|---|---|---|
| 1 — Requirements | Write grammar, trust model, errors and independent expected outputs | `readiness.md`, `expected-results.md`, initial ADR |
| 2 — Pure handlers and registry | Implement formulas, validated registration and independent snapshots | Handler and registry tests; no overwrite on duplicate |
| 3 — Parser and Job | Bound bytes before parsing; reject duplicate keys and nonfinite numbers, validate shape and exact types | Parser tests including 256/257 bytes and invalid UTF-8 |
| 4 — Executor and composition | Inject approved snapshot; verify direct Job invariants, exact lookup, one call and result contract | Unit and bytes-to-result integration tests |
| 5 — Comparison | Isolated decorator and subclass variants with same behavior tests; minimal factory/metaclass experiment or accurate labelled trace | Comparison notes, observed behavior and ADR |
| 6 — Review and extension | Check security and limitations; no-AI extension and controlled duplicate or boundary defect | Regression, failure/restoration and defense evidence |

For the baseline choose explicit registration unless a specific unmet requirement justifies a more complex mechanism. Compare registration timing, ownership, hidden control flow, failure paths, test isolation and typing. Do not run alternative registration experiments on the production registry. The application must not scan installed modules or subclasses to recover missing registration. See specification §§10–13 for comparison, review and mutation details.

## 6. Run and test the project

Commands below are for **after** the corresponding implementation exists. Start in the implementation root (not `Projects/`) with the intended environment. If any path or API differs, update your own application README; a missing module is a blocked setup step, not a passing test.

### 6.1 Small smoke check

Using the proposed interfaces in specification §7, run this as a temporary local script in the workspace root or paste into the activated Python interpreter. It assumes `build_registry()` returns the published mapping, and `run(raw, handlers)` accepts it. Adapt only the import/API mapping if you deliberately chose equivalent names. The expected results are provided to guide the smoke check, not to replace your own independent oracle.

```python
from transform_lab.composition import build_registry
from transform_lab.executor import run

handlers = build_registry()
assert run(b'{"op":"double","value":3}', handlers) == 6
assert run(b'{"op":"square","value":-3}', handlers) == 9
print("smoke checks passed")
```

Use ordinary Python execution, without `-O`, so assertions are not removed. This smoke check does not prove rejected requests avoid dispatch, nor does it establish isolation, correct error codes or complete behavior. It is intentionally dependent on your implementation; it is not standalone starter code.

### 6.2 Required verification commands

Run each command separately and inspect its exit code before proceeding. Use the proposed directories only after creating the appropriate source/test/experiment files.

```bash
python -m compileall -q transform_lab tests experiments
python -m pytest --collect-only -q
python -W error -m pytest -q
python -m pip check
```

Compilation checks syntax/compilation of trusted local files; it does not execute the application or establish safety. Collection imports test modules, so run only reviewed local tests. A collection count is not a test pass. The actual run must contain the relevant cases and no unexplained skip, xfail or deselection of mandatory tests. Investigate warnings rather than suppressing them. `pip check` checks installed dependency relationships, not package provenance or the application's correctness.

To capture output without a shell pipeline hiding the test process's exit status, use one of the following alternatives. The evidence directory must exist first. These commands write or replace the named output file, so preserve prior baseline/mutation logs under distinct names if necessary.

```bash
# Bash or compatible shell
python -W error -m pytest -q > evidence/test-results.txt 2>&1
status=$?
printf '\npytest exit status: %s\n' "$status" >> evidence/test-results.txt
```

```powershell
# Windows PowerShell
python -W error -m pytest -q *> evidence/test-results.txt
$status = $LASTEXITCODE
Add-Content evidence/test-results.txt "pytest exit status: $status"
```

Read the log and check the recorded status before continuing. A nonzero status needs investigation; no tests collected is not success. Also record collection output, the exact commands, interpreter/build fingerprint and dependency record. A passing rerun must not erase evidence of the preceding failure.

If an unrelated installed pytest plugin causes a warning or collection error, reproduce in an isolated environment and record the cause. When **no external plugins are required**, an optional diagnostic run on POSIX is `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -W error -m pytest -q`; in PowerShell set `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = '1'` in a disposable shell for that run. This disables automatic loading of third-party plugins, not warnings or built-in pytest test collection. Do not disable a required plugin or silently change the suite. Compare collected cases and restore normal environment settings afterwards.

### 6.3 Verification map

Use the full test matrix in specification §9; this abbreviated map is a navigation checklist, not a replacement test suite.

| Test family | Minimum observation |
|---|---|
| Parser/domain | Exact shape/type, duplicate and escaped duplicate fields, nonfinite values, invalid encoding, 256/257 bytes, identifier lengths, both input bounds |
| Registry | Invalid and duplicate registrations preserve membership; wrong arity rejected without calling; separate owners and prior snapshots remain independent |
| Handler | Both formulas, positive/negative/zero and bounds; expected values independently calculated |
| Executor | Unknown/unpublished/invalid jobs invoke no handler; valid selects one; failing handler attempted once; invalid result type/range rejected; no fallback |
| Integration | Raw bytes to correct result or documented controlled error; direct public Job boundary also covered |
| Architecture alternatives | Shared behavior tests for executable variants; limitations honestly labeled |
| Extension/mutation | New trusted operation independently added; old snapshot unchanged; one deliberate duplicate or boundary defect causes unchanged tests to fail, then restored baseline passes |

The full input domain contains 201 integers for each of two operations, or 402 operation/value pairs. Exhaustive value checks are inexpensive and useful here, but do not replace malformed-request, failure, resource and security tests. The required tests and counts come from your own implementation; this guide does not prescribe a total case count or assign a result.

## 7. Practical safety, resources and compatibility

- Treat requests as data. No `eval`, `exec`, dynamic imports, arbitrary attribute access, user-supplied callables or AST-based execution. A rejected name never triggers discovery or a fallback handler.
- Keep registration limited to approved startup code. Registry membership is an allowlist, not identity authentication. The local lab assumes an authorized caller; real deployments require separate identity, permission and isolation controls.
- Bound the byte length **before** decoding/parsing. Test the limit with small synthetic fixtures, not large attack payloads. The cap and trusted pure handlers reduce risk; they are not comprehensive resource isolation or proof of safety for arbitrary parsers/plugins.
- Reject raw error details in public responses. Use stable error categories, synthetic markers and sanitized evidence. Do not catch `BaseException` indiscriminately; interrupts should propagate. No network, external I/O, background jobs or production data in baseline handlers.
- Run only developer-authored local code in a disposable practice environment. A temporary directory or virtual environment is not a sandbox. Do not import or run code merely because a submitted operation name refers to it.
- No concurrency, retries, multi-step rollback or external side effects in the baseline. If a future requirement changes, reassess synchronization, idempotency, timeout, memory and authorization rather than adding them silently.
- Use bounded test/optional benchmark workloads, report actual samples and context, and stop if resource consumption is unexpected. No performance target or production-readiness claim follows from this small local lab.

Fill a compatibility matrix in `evidence/compatibility.md`:

| Target | Required? | Actual patch/build, dependencies, OS, command and result |
|---|---|---|
| Local conventional CPython 3.13 | Yes | Pending — record actual execution |
| Another CPython 3.13 platform/patch | Optional | Not run until tested |
| Other Python versions or implementations | Optional | Not run; no support claim |
| Free-threaded/debug build | Outside baseline | Not run unless intentionally investigated |

Do not infer compatibility from documentation alone or copy another person's test output. Recreate the reviewed dependency environment for the final run; if offline dependencies, platform or tooling are unavailable, record the precise blocker and affected checks.

## 8. Deliverables and evidence map

Keep the curriculum navigator unchanged; submit your own implementation workspace. The following paths are relative to that workspace, not this curriculum folder. They are proposed output locations from the specification, not links to existing evidence.

| Deliverable | Required content |
|---|---|
| `transform_lab/`, `tests/`, `experiments/` | Your reviewed implementation, real tests and isolated alternative experiments (or labelled design traces where allowed) |
| Application `README.md` | Exact schema, environment, setup/run commands, expected examples, errors, extension method, known limitations |
| `architecture-and-decisions.md` | Component/trust diagram, comparison, ADR and rejected alternatives |
| `requirements-dev.txt` or approved lock | Exact resolved development dependencies; reproduction steps and trusted provenance |
| `evidence/readiness.md` | Independent prerequisite checks and remediation |
| `evidence/environment.md`, `evidence/compatibility.md` | Actual interpreter, build, OS, dependency and test matrix |
| `evidence/expected-results.md` | Independent arithmetic oracle and edge-case rationale |
| `evidence/test-results.txt` | Actual run and collection output, exit codes, skip/fail explanations |
| `evidence/mutation-evidence.md` | Baseline, intentional defect, unchanged test failure, restoration and rerun |
| `evidence/review.md` | Security/quality review, corrections, limitations, acceptance matrix and defense notes (or link to separate defense notes) |
| `evidence/independent-extension.md` | No-AI extension, contract, diff, old-snapshot behavior and regression results |

Record actual evidence, not example numbers. Use revision IDs or content hashes only if measured; keep a reproducible baseline. Do not expose secrets or private paths in shared evidence. Preserve both failure and passing logs; do not weaken, delete or mock away the behavior being assessed.

## 9. Acceptance gate and independent mastery

All eight roadmap acceptance criteria are mandatory. The detailed mappings and test IDs are in specification §14. Mark each row using your own evidence after implementation; the starting state is **Pending**. Do not count partial, skipped, blocked or unverified criteria as passed.

| ID | Acceptance condition | Evidence to consult | Learner status |
|---|---|---|---|
| M26-A1 | Only exact permitted shape and bounded values accepted; invalid UTF-8, duplicate fields and Booleans rejected | Parser and integration tests | Pending |
| M26-A2 | Duplicate names fail without replacing previous handler; unknown names do not dispatch | Registry, executor and spy tests | Pending |
| M26-A3 | Signature-shape check and result contract enforced; limitations of introspection documented | Wrong arity/return tests and explanation | Pending |
| M26-A4 | Registry instances and snapshots independent; snapshot cannot be mutated via mapping | Isolation and read-only tests | Pending |
| M26-A5 | Both trusted operations produce expected values, including bounds and failure cases | Independent expected values, unit and integration fixtures | Pending |
| M26-A6 | No untrusted code execution/import/attribute lookup; cap and trusted handler policy documented | Security review and rejection tests | Pending |
| M26-A7 | Compare subclass-hook/decorator/metaclass alternatives; justify simplicity with ADR | Side-by-side notes, shared behavior checks and ADR | Pending |
| M26-A8 | Independent extension and deliberate duplicate or boundary defect detected | No-AI change, unchanged-test failing/passing evidence | Pending |

Specification §14.1 proposes an additional 100-point rubric with a mastery threshold of at least 85/100 **and** all eight gates passed. That suggested score cannot override a failed mandatory gate. The module completion gate will assess broader knowledge separately.

For independent mastery, first implement the core solution without copying the lesson examples as a finished application. AI assistance during learning or review must be documented; do not delegate the no-AI extension, controlled defect detection or final defense. If using AI to review a draft, inspect every change, verify packages, run original tests and independently explain every public interface. Preserve test integrity. Use the sixteen defense questions in specification §16; explain the full request lifecycle, duplicate policy, unknown-name rejection, snapshot lifetime, signature limitations, architecture decision and unresolved security/compatibility boundaries. Demonstrate the selected failure and restored baseline without AI.

### Final learner checklist

- [ ] Read the detailed brief and complete prerequisite diagnostics.
- [ ] Implement the original single-operation contract and verify it in the primary local environment.
- [ ] Run the required test commands and preserve complete evidence.
- [ ] Compare alternative designs and document why the chosen one satisfies actual requirements.
- [ ] Complete security review, independent extension and deliberate defect/restoration experiment.
- [ ] Attach evidence for M26-A1 through M26-A8; resolve all mandatory failures.
- [ ] Recreate the reviewed environment and ask another learner/reviewer to follow the application README with synthetic inputs; document actual results or blockers.
- [ ] Defend the design and implementation independently.

A second learner should be able to follow your application README from a clean workspace, identify the intended interpreter, install reviewed dependencies, run the smoke and test commands and locate the evidence without relying on your memory. If no independent reviewer or dependency source is available, record that verification as blocked; a self-run is not an independent reproduction.

## 10. Troubleshooting and next steps

| Symptom | Investigate first |
|---|---|
| `ModuleNotFoundError` | Workspace root, selected interpreter, actual package/file names; do not install a random package named after your local module |
| pytest missing or plugin warnings | Approved dependency provisioning, virtual environment and collection; isolate unrelated plugins without weakening tests |
| Missing operation | Composition root, exact identifier and published snapshot; do not search all installed modules |
| Old snapshot changes | Whether the proxy wraps the builder directly instead of a copy |
| Invalid request executes a handler | Input/lookup order, direct Job revalidation and spy evidence; stop and fix before acceptance |
| Result within range but wrong | Independent formula oracle and correct operation selection |
| Tests collect but do not establish behavior | Assertions, error categories, call counts, skips and mutation evidence |
| Compatibility row cannot run | Record actual blocker and target; do not copy a passing result from another environment |

For full debugging guidance return to the specification §12. For further theory use the lesson links in §2. Once the project is independently implemented and reviewed, record your acceptance matrix and proceed to the [module completion gate](../completion-gate.md) when available. Use [practice questions](../practice-questions.md) to address remaining conceptual gaps. Do not proceed to the next module on the strength of this README alone.

**Status:** project navigation supplied; implementation, tests, independent reproduction and learner mastery are not yet established. Update your own evidence and application README, not this curriculum navigator, to track actual completion.
