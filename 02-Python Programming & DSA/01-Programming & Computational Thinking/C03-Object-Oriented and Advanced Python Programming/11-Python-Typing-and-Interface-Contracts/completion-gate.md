# Module 11 — Completion Gate: Python Typing and Interface Contracts

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Original file:** `completion-gate.md` (module root)  
**Scheduled authoring position:** 33/69 category; 15/17 module  
**Purpose:** Evidence-based competency verification, not a new lesson, project solution, score sheet based on reading progress, or replacement for approved stage governance.

## 1. What completion means

The module establishes the ability to express meaningful type relationships, implement sound data boundaries, design substitutable interfaces and preserve callable contracts. Its exit condition is that **positive checker fixtures pass, intended negative diagnostics occur, and runtime boundary tests independently pass. No blanket ignores.** The gate also requires the project acceptance evidence, independent coding, testing, debugging, review and explanation described in this document.

A static checker reasons about declared and inferred types. The runtime executes Python code. A validator examines actual data against a domain policy. Behavioral tests check observable obligations, including failure behavior and collaborator use. These are related but different kinds of evidence. For example, a validly annotated `int` field may contain a negative value; a checker-compatible validator may fail to reject that value. Do not use the success of one mechanism as proof that the others work.

```text
                   Independent evidence
             /          |           |          \
      Static positive  Static      Runtime     Engineering
      compatibility   negatives    behavior    review/defense
             \          |           |          /
                      Core gate
                           |
                   Separate obligation
                    TYP-07 after M12.05
                           |
            Full acceptance + authorized sign-off
```

**Core readiness** refers to the non-deferred mandatory competencies and acceptance requirements. **Full original project acceptance** additionally requires TYP-07, the typed wrapper revisit after M12.05. The stage's approved policies govern progression and sign-off; this proposed local framework does not grant an exception to them. Document readiness separately from completion rather than declaring every requirement satisfied merely to advance the schedule.

### 1.1 Required module learning objectives

At the end of the core assessment, independently demonstrate that you can:

1. Annotate functions, classes and collections, reason about nullable values and unions, and distinguish static annotations from runtime enforcement.
2. Define reusable aliases and meaningful generic relationships, including functions and classes, bounds and constraints; select appropriate syntax for the target Python version.
3. Use advanced typing constructs for their intended purpose without treating them as runtime security or invariant enforcement.
4. Design structured dictionary contracts, explain required versus optional keys, and convert untrusted data to a validated typed value by explicit checks.
5. Refine types using control flow, literal discriminants, overloads and sound predicates; reason about mutable aliasing and variance.
6. Define narrow interfaces, select structural or nominal typing appropriately, inject a collaborator, and demonstrate substitutability with both real and fake implementations.
7. Preserve meaningful callable parameter and result relationships using `Callable`, callback protocols, `ParamSpec` and appropriate `Concatenate` awareness; distinguish static signatures from execution and metadata.
8. Interpret actual checker diagnostics, repair root causes, manage type stubs responsibly, and avoid unjustified `Any`, casts and suppressions.
9. Build, test, debug, review and independently modify a typed validation component with reproducible evidence and clear limitations.

These objectives concern Module 11, not mastery of all Python, production certification or advanced software architecture.

### 1.2 Four separate records

| Record | What establishes it | What does not establish it |
|---|---|---|
| Curriculum authorship | The required Markdown artifact exists and has been reviewed | Reading the artifact or running its examples |
| Curriculum freeze | All applicable review requirements and authorized approval are satisfied | A learner's successful program |
| Learner implementation | The learner has produced and can explain the actual source and tests | A private author-side reference implementation |
| Learner competency and acceptance | All applicable gate evidence, project criteria and independent assessment are reviewed | Number of files read, hours studied, a checker screenshot, copied code or a percentage score |

Record the state of each separately. A review report for a curriculum artifact is not a learner evidence package. Never copy an author's observed outputs and present them as your own run.

## 2. Admission, learning materials and prerequisites

Use the [module README](README.md) for learning navigation, [project README](Projects/README.md) for the workspace and [Typed Validation Contracts project](Projects/01-typed-validation-contracts.md) for the authoritative local implementation and acceptance details. Use the [practice questions](practice-questions.md) for preparation, and the [module roadmap](roadmap-Python-Typing-and-Interface-Contracts.md) for learning progression. If a scheduled file is not yet available, record it as pending rather than invent its contents. Do not confuse a missing resource with completed assessment.

The category roadmap identifies M10 class design, M04 functions, M06 errors, M08 environment and M09 tests, with a brief closure/decorator preview. The project also requires all M11 lessons. Earlier learning should be verified under its own gate; this document is not a replacement assessment for other modules.

| Prerequisite | Admission demonstration (without generated solution) | If unsuccessful |
|---|---|---|
| Functions, collections and closures (M04 and relevant foundations) | Write an annotated function using a dictionary or tuple, explain parameter passing and a captured local value | Revisit the owning function/collection lesson and rerun a small example |
| Exceptions and validation (M06) | Reject one bad input explicitly, trace propagation and explain the difference between invalid data and an unexpected bug | Repair an error-handling exercise before resuming |
| Environment (M08) | Identify the selected interpreter and dependency environment; create a disposable workspace and execute a local module | Fix environment selection; do not change system Python |
| Tests (M09) | Write a meaningful `unittest` test with an independent expected value and an invalid-input case; observe a failure before repair | Repeat the test design and debugging exercise |
| Object modelling (M10) | Define a small class with a construction invariant and demonstrate composition, state ownership and normal mutation behavior | Revisit M10 composition, class invariants and dataclass lessons |
| Callable wrapper preview | Explain a higher-order function, closure and forwarding of positional/keyword arguments; predict one synchronous wrapper call | Revisit functions and the designated M11.10 preview; full decorators remain in M12 |

The prerequisite statuses are initially **pending** until evidenced. Missing prerequisites that prevent valid assessment are **blocked**, not assumed passed. If a prerequisite is genuinely not relevant to an optional exercise, state why; required M11 competencies cannot be waived this way.

### 2.1 Recommended assessment preparation order

The category roadmap's study order is `01 → 02 → 04 → 05 → 03 → 11 → 06 → 07 → 08 → 09 → 10`. The generation prompt authors M11.10 before M11.08–09. This is a difference in file design order, not a change to study prerequisites. Study and practice using the roadmap's order, then complete the integrated project. Revisit wrapper implementation after M12.05 for TYP-07. The proposed overall roadmap workload for Module 11 is 24–38 hours including lab; individual lesson estimates and gate time are planning aids, not acceptance evidence. For this final evidence consolidation, reserve approximately 2–4 hours in addition to any unfinished project or remediation work; no time limit substitutes for correctness.

## 3. Required theoretical knowledge and practical lesson competencies

The following L01–L11 identifiers are **local gate mapping IDs**, using the original lesson number. They are not new curriculum files or replacements for lesson-level evidence. Produce a short independent explanation and a small verified artifact for each row. Use the detailed lesson's exercises, but add at least one non-copied example, counterexample or changed input. Where static checking is essential, submit actual checker evidence in addition to runtime results. A syntax-only check does not satisfy a static requirement.

| Gate ID / owning lesson | Explain independently | Required practical demonstration and evidence |
|---|---|---|
| L01 — [Annotations, Optional, Union and Collection Types](SC01-Type-Annotations-Aliases-and-Generics/01-annotations-optional-union-and-collection-types.md) | Dynamic versus gradual typing; annotations; nullable vs omittable parameters; element types; `None` vs falsy values | Annotate a function with a nullable parameter and a nested collection contract; show a passing call, incompatible call and explicit `None` handling that preserves a valid zero; compare checker and execution evidence. |
| L02 — [Type Aliases and Generics with TypeVar](SC01-Type-Annotations-Aliases-and-Generics/02-type-aliases-and-generics-with-typevar.md) | Alias vs distinct type; relation between inputs and outputs; inference, bounds, constraints and empty-input policy | Implement a type-preserving collection helper and small generic class; demonstrate two concrete type arguments, a violated constraint or bound in a separate fixture, and a tested empty-input contract. Explain why a generic is justified. |
| L04 — [Advanced Typing Essentials](SC01-Type-Annotations-Aliases-and-Generics/04-advanced-typing-essentials.md) | `NewType`, `Self`, `Final`, `ClassVar`, `TypeAlias`, `Never`, `NoReturn`, `assert_never`, forward/recursive references, annotation evaluation and `TYPE_CHECKING`; `TypeVarTuple` awareness | Distinguish identifier domains statically, preserve a fluent subclass return, show class-wide versus instance state, and check an exhaustive branch. Explain one runtime limitation and one version/evaluation hazard. Demonstrate a rejected misuse without treating `Final` or `NewType` as runtime enforcement. |
| L05 — [Modern Generics, TypedDict and Type Parameter Syntax](SC01-Type-Annotations-Aliases-and-Generics/05-modern-generics-typeddict-and-type-parameter-syntax.md) | Modern type aliases and parameter scope; legacy equivalents; `total`, `Required`, `NotRequired`, missing vs null; parser compatibility | Translate a small generic function or class into Python 3.12+ syntax, check both forms and compare behavior. Define a `TypedDict` with required and non-required fields; show missing required key and wrong field type in isolated fixtures; show ordinary dictionary behavior separately. |
| L03 — [Type Narrowing, Overloads and Literal Types](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/03-type-narrowing-overloads-and-literal-types.md) | Conditional refinement, `isinstance`, `None`, literal discriminants, tagged unions, overload ordering and single runtime implementation | Build a two-mode API with distinct return contracts and an independently designed tagged result. Verify both inferred return types and invalid-call diagnostics, runtime rejection of unsupported mode, and correct value/type pairing for valid modes. |
| L11 — [Type Variance, Annotated, TypeGuard and TypeIs](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/11-type-variance-annotated-typeguard-and-typeis.md) | Invariance, covariance, contravariance, callable variance, inferred variance, metadata, predicate contracts and alias mutation | Compare an invariant list assignment with a covariant read-only interface. Demonstrate both branch refinements of `TypeIs` and positive narrowing by `TypeGuard`, plus a mutable-alias or false-predicate counterexample. Test predicate true/false cases independently. Explain why `Annotated` metadata needs an interpreting tool. |
| L06 — [Protocols, Interfaces and Dependency Inversion](SC03-Protocols-Interfaces-and-Callable-Contracts/06-protocols-interfaces-and-dependency-inversion.md) | Interface versus implementation; method/attribute compatibility; narrow read/write surface; dependency direction | Design a small protocol and two compatible implementations without changing the consumer. Verify a mismatched signature with the checker, and document success/failure behavior and ownership separately from types. |
| L07 — [Structural vs Nominal Typing and Protocol Test Doubles](SC03-Protocols-Interfaces-and-Callable-Contracts/07-structural-vs-nominal-typing-and-protocol-test-doubles.md) | Nominal vs structural compatibility; ABCs; stub/fake/spy roles; limitations of runtime protocol checks | Run a shared behavior contract on real local adapter and unrelated fake, including a failure case. Demonstrate a runtime protocol check that cannot establish full signature correctness. Explain why fake-only tests are insufficient. |
| L08 — [Type Checker Diagnostics, Any, Object and Cast](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/08-type-checker-diagnostics-any-object-and-cast.md) | Inference, error codes and configuration; assignment/argument/return/attribute/union errors; stubs; `Any` vs `object`; cast | Reproduce genuine diagnostics and repair their root causes while preserving the original negative fixtures. Compare unchecked `Any` interactions to `object` requiring refinement. Demonstrate cast identity at runtime. Inspect one stub boundary and record why the stub contract is trustworthy or needs validation. |
| L09 — [Runtime Validation vs Static Type Checking](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/09-runtime-validation-vs-static-type-checking.md) | Shape, type, value and cross-field contracts; coercion/normalization policy; invariant and side-effect boundaries | Validate a nested synthetic input, reject malformed and wrong-type fields, and demonstrate no side effects before valid admission. Compare a checker-compatible invalid value with a real runtime rejection; test normal and optimized execution without depending on external-validation asserts. |
| L10 — [ParamSpec and Typing Callable Interfaces](SC03-Protocols-Interfaces-and-Callable-Contracts/10-param-spec-and-typing-callable-interfaces.md) | `Callable`, callback protocol, `ParamSpec`, `Concatenate`, return `TypeVar`, forwarding and `wraps` limitations | Independently write a small synchronous parameter-preserving wrapper or adapter using the lesson's concepts; exercise positional-only and keyword-only relationships, valid/invalid static calls and one runtime failure. This is **lesson-level callable competence**, not the integrated TYP-07 wrapper acceptance, which is revisited later. |

### 3.1 Theory defense expectations

For each row, explain what the typing mechanism expresses, what information the checker obtains, what actually happens at runtime, a relevant trade-off and a case in which the mechanism is insufficient. Use a hand-written example and a counterexample rather than reciting a definition. For any type relation, state direction of substitutability and whether mutation is possible. For a predicate, state what both truth values mean and verify the test's actual coverage. For an interface, distinguish member signatures from postconditions and exception policy.

The review must cover all eleven rows. A strong project implementation does not automatically demonstrate every advanced typing construct; a concept-only answer does not establish programming ability. Awareness-level mechanisms such as `TypeVarTuple`, modern migration choices and `Concatenate` beyond the basic adapter are assessed at the intended introductory depth. Advanced special methods, descriptors, C3 MRO and garbage-collection internals belong to M13, and iterator/generator lifecycle, decorator stacking and resource-management internals belong to M12. They are not extra mandatory implementation tasks in this module. Basic class design, frozen models, composition, exception handling and callable forwarding are relevant here and remain assessed.

## 4. Independent assessment conditions and protocol

The gate is assessed in a disposable local workspace, using only synthetic inputs. The learner first attempts the reasoning and implementation without AI assistance, code generation, copied solutions or access to complete reference answers. An approved reviewer can select variants or ask follow-up questions; an independent learner can use a self-recorded first attempt and later independent peer/mentor review. Self-assessment may document evidence, but must not misrepresent the absence of an authorized sign-off.

### 4.1 Assessment phases

| Phase | Conditions | Required evidence |
|---|---|---|
| A — Reasoning and prediction | Closed notes for the first attempt; no code execution or AI until predictions are recorded | L01–L11 short explanations, predicted types and outputs, at least one limitation per row |
| B — Independent coding | Build new examples or modifications without generated code; consult official docs only after initial design | Source, design decisions, tests with independent expected outcomes and version history/dated snapshots |
| C — Verification | Tools allowed; actual checker, runtime tests and debugger/traceback permitted | Commands, exit statuses, diagnostic mapping, expected/actual tests and error cases |
| D — Engineering review | Review your own code and any earlier AI-assisted components; preserve all failed evidence | Review findings, justified changes, before/after tests and defect detection |
| E — Defense and transfer | Explain source without AI; perform a new small change selected after baseline is recorded | Independent change, new tests, passing baseline, explanation of trade-offs and limits |

Keep complete answers and implementation solutions separate until the attempt is complete. If you used AI while studying, disclose the affected code, prompts or generated suggestions at a useful granularity, and your independent verification. Do not rely on a generated explanation as the evidence of your own competence. If the first attempt depended on an answer or the test oracle came from the implementation, repeat with a new variant; do not quietly change the assessment conditions.

### 4.2 Independent transfer exercises (assessment prompts, not solutions)

Complete these three short challenges in a separate assessment workspace after the original project baseline is recorded. They do not modify the original project contract or acceptance IDs. These are proposed assessment designs, not new files in the curriculum tree.

**A01 — Typed optional lookup under a changed requirement.** Given a tuple of already validated synthetic records and a typed predicate, design a reusable function that returns the first matching value or absence. Select a concrete or generic contract and justify it. Decide and document the behavior for an empty tuple, multiple matches, a predicate returning false for a zero-valued field and an exception raised by a predicate. Write independent positive and intended-negative checker fixtures, and runtime tests that distinguish order, `None` and zero. Demonstrate a meaningful generic relationship with at least two types. Do not rewrite the original project's `find_record` semantics.

**A02 — Sound narrowing and boundary review.** A colleague proposes treating a container as a valid structured record after checking only its container type. Design an independent small two-field synthetic contract, one field with an allowed zero value and one nonempty string. Create a deliberately insufficient predicate as an isolated counterexample and show actual misleading runtime behavior. Replace the unsafe boundary with an independently implemented validated output; demonstrate required field checking, boolean policy, ownership and safe failure. Explain which refinements are static claims versus runtime facts. A checker-accepted predicate alone does not pass this exercise.

**A03 — Interface substitution and callable preservation.** Design a local consumer that accepts an interchangeable provider through a narrow protocol and applies a callable transformation. Decide parameter kinds and output type relationship. Implement a simple real local provider and independently constructed fake; test success, one specified failure, call count and absence of unintended second calls. Produce a wrong-signature fixture and a repaired copy. For the callable portion, show an appropriate typed adapter and two different return types; verify a wrong argument and explain how metadata and actual forwarding differ. Stay within synchronous, local code; do not require the deferred integrated wrapper implementation.

All three challenges require a written contract, predicted cases, independent source, actual positive checker run, separately executed intended-negative case, behavioral tests and a defense. Review evidence by requirement, not by test count. The reviewer may vary inputs, ordering, callback failures or fixture types without changing the stated contract. Record the chosen variant and independent expected values. If a previously supplied lesson solution happens to match the task, use a different synthetic domain or input variant; copying that solution does not demonstrate transfer.

## 5. Integrated project correctness and behavioral acceptance

The [project brief](Projects/01-typed-validation-contracts.md) is the detailed contract owner. Do not alter its semantics while attempting the gate. This section consolidates acceptance, not a replacement implementation.

The core raw boundary accepts an `object`. The parser requires an exact built-in dictionary with exactly the required string keys `sku` and `qty`; the SKU is an exact nonempty string (including nonempty whitespace strings), and the quantity is an exact nonnegative integer, excluding bool and integer subclasses. The returned `StockRow` must be a fresh dictionary; `StockRecord` is a frozen dataclass containing the validated scalar values and checking its own construction invariants. No coercion, stripping, normalization, arbitrary new upper quantity bound, or implicit default is part of the project. Error messages use the brief's fixed field/code vocabulary, not raw data. Preserve its deterministic shape/field precedence and normal exception identity.

The `Validator` protocol has one operation, `validate(raw: object) -> StockRecord`; the consumer delegates exactly once to the injected implementation. The real parser and independently built fake must satisfy the applicable shared consumer contract. A fake is not a substitute for exercising the actual parser. The generic batch helper preserves callback output type and order, handles zero through 100 tuple items, rejects 101 before callback execution, and propagates the first ordinary failure without processing later items or returning a partial result. This is not a transaction; callbacks are trusted and assumed pure except local testing state. The optional lookup returns the first exact SKU match or `None`, preserving object identity; duplicate SKUs in the tuple are allowed. These requirements are tested, not inferred from annotations.

### 5.1 Original TYP acceptance criteria (all retained)

Every applicable row needs actual evidence references. Detailed R/N case definitions and test instructions are in the project brief §§8–9 and 13. The status column describes the initial state of an assessment record, not a result for the learner.

| ID | Required acceptance result | Evidence mapping | Initial status |
|---|---|---|---|
| TYP-01 | Valid typed value, unchanged raw input, fresh dictionary and valid internal model | R01–R02/R08; positive row/model type evidence | Pending |
| TYP-02 | Explicit rejection of missing key, extra key and non-dictionary; exact key policy and precedence | R03–R05/R07/R18; N02–N03 | Pending |
| TYP-03 | Reject `True`, `'2'`, `-1` without coercion; exact type and invariant policy | R06/R08; N01 | Pending |
| TYP-04 | Actual checker diagnostic for incorrect validator signature; repaired fixture passes | N04–N05 and separate repair log | Pending |
| TYP-05 | Same consumer contract tests pass for correct real and fake; actual injected collaborator used | R09–R10; positive protocol evidence | Pending |
| TYP-06 | No runtime-enforcement assumption from annotations; parser rejects invalid value; false narrowing counterexamples understood | R12–R13; actual semantic counterexample evidence | Pending |
| TYP-07 | Valid typed wrapper calls preserve results; incompatible calls rejected by checker; runtime behavior verified | Separate positive/negative and runtime wrapper fixtures after M12.05 | **Deferred** |
| TYP-08 | Validator raises known error and consumer propagates according to contract; original exception preserved | R09/R11 | Pending |

TYP-07 is the roadmap's stretch revisit after M12.05 and is still one of the original eight IDs. It is neither a failed core case nor a completed case. The core project requires the seven non-deferred TYP rows; full acceptance requires all eight. See §11 for the progression distinction. TYP-07 cannot be satisfied by a successful batch helper, the M11.10 exercise or `inspect.signature` alone.

### 5.2 Existing extended requirements (all retained)

These were defined in the integrated project specification to establish meaningful integration evidence, not as replacements for the original roadmap IDs. Their scope and status are unchanged.

| ID | Required acceptance result | Evidence mapping | Initial status |
|---|---|---|---|
| EXT-01 | Generic collection helper preserves two output types and an independent scalar callback; ordered result and batch contract | R14–R16; positive `assert_type`; N06 | Pending |
| EXT-02 | Optional lookup behaves correctly and is narrowed before use | R17; positive fixture; N07–N08 | Pending |
| EXT-03 | Each of six controlled defects detected; restored normal and optimized runtime tests pass | M01–M06 and full baseline/restoration logs | Pending |
| EXT-04 | Actual checker version/configuration, meaningful diagnostic repair, no unjustified casts, explicit `Any` or broad suppressions in the corrected implementation | Passing target, isolated negative logs, repair and code review | Pending |
| EXT-05 | Architecture, error precedence, constraints, ownership, safety limitations, actual evidence and independent defense | Decisions, test/acceptance evidence, assessment and defense notes | Pending |

### 5.3 Required runtime scenario coverage

Use the full project scenario matrix; the following coverage index makes omissions visible. Record a mapping from every ID to actual test methods/subtests, test results and source revision. A single method may cover multiple cases with independently specified subtests; a test count is not an acceptance count.

| ID | Required scenario |
|---|---|
| R01 | Valid A/2; exact expected values, model equality, fresh dictionary, unchanged raw input |
| R02 | Zero, Unicode SKU, whitespace-preserved/nonempty whitespace SKU and large nonnegative integer |
| R03 | Empty/missing fields and missing-key precedence |
| R04 | Unsupported key, non-string key, too many keys and extra-key precedence |
| R05 | Non-dict, arbitrary mapping and dict subclass rejection |
| R06 | Both booleans, string, float, `None`, negative and int subclass |
| R07 | Empty/non-string SKU, str/key subclasses and SKU-before-qty precedence |
| R08 | Direct model invariants, normal frozen assignment rejection and no raw alias |
| R09 | Shared real/fake consumer success and known failure |
| R10 | Exactly one injected call; original input/output object identity |
| R11 | Known and unexpected ordinary exceptions retain original identity |
| R12 | Statically compatible negative quantity rejected at runtime |
| R13 | False predicate: empty dictionary and incorrect field type counterexamples |
| R14 | Typed rows/models and independent scalar callback; ordered tuple outputs |
| R15 | Empty batch, exactly 100, and 101 rejected before callbacks |
| R16 | Middle failure stops subsequent callbacks; original exception propagates |
| R17 | First match including duplicate SKU, absent/empty lookup, zero preserved |
| R18 | Safe errors omit raw values; invalid inputs unchanged |

Do not invent a higher or lower numeric limit, reject permitted whitespace, use truthiness as the missing-value test, or let the fake silently return a default when the contract requires an exception. If the implementation intentionally uses a new domain policy in a transfer exercise, keep its scope and tests separate from the baseline.

## 6. Static type-checking gate — actual execution required

Use a supported Python 3.13 patch release in a dedicated local environment. The project uses standard-library runtime code and one authorized checker. `mypy==1.15.0` is the existing teaching pin, not a claim of latest or most secure release. Follow the [project README](Projects/README.md) for environment setup and package verification. If another compatible mypy or Pyright version is authorized, record its exact version, configuration, target version, command and relevant diagnostic differences. One checker is sufficient; do not switch checker settings to conceal a defect. A missing installation, failed import, missing config or tool crash is a **blocked** static gate, not evidence of an intended type error.

### 6.1 Reproducible environment and configuration

From the learner-created `typed-validation-lab/` workspace root, after completing its source and activating the intended environment (or explicitly invoking its interpreter):

```bash
python --version
python -m pip --version
python -m mypy --version
```

Use the project `mypy.ini` unchanged unless you document a legitimate version-specific adaptation and have it reviewed:

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
warn_unused_ignores = True
```

Strict mode's precise options depend on the installed checker release. Review effective settings, per-module overrides and import/stub behavior. Do not globally ignore missing imports or error codes. Record the actual checker version and complete config in the evidence. Modern `type` and type-parameter grammar need Python 3.12+, `TypeIs` is in standard `typing` from 3.13; backports can supply specific APIs but do not enable new syntax in older interpreters. Do not extrapolate current interpreter behavior to every Python version. Core compatibility means the declared target is tested; alternate interpreter/platform testing is conditional on a declared target, not required just to accumulate platforms.

### 6.2 Positive static verification (S01)

Run the exact positive file set from the existing project brief:

```bash
python -m mypy --config-file mypy.ini errors.py models.py contracts.py validators.py consumer.py demo.py typing_cases/positive.py tests/test_contracts.py tests/test_parser.py tests/test_batch.py
```

Expected: successful checker exit and no unexpected diagnostics on the declared passing set. Confirm the files actually exist, are imported as intended, and are not empty replacements. Keep `tests/test_runtime_only.py` out of this passing set because it deliberately executes some statically incompatible inputs. Do not import negative fixtures into passing files. The normal runtime suite must still include all required runtime cases. The positive type assertions must test the meaningful relationships (row/model, generic callbacks, protocol and nullable lookup), not just compile syntactically. Record actual diagnostics or successful output and exit status, and the file set checked. Use `assert_type` or checker-specific `reveal_type` in suitable fixtures to demonstrate inferred types; runtime `assert_type` does not verify them. Runtime `reveal_type` output, where available, is not a substitute for a checker's inferred-type output.

### 6.3 Intentional negative verification (S02)

Run each fixture separately, keeping the original deliberate errors intact:

```bash
python -m mypy --config-file mypy.ini typing_cases/negative_fields.py
python -m mypy --config-file mypy.ini typing_cases/negative_signature.py
python -m mypy --config-file mypy.ini typing_cases/negative_calls.py
python -m mypy --config-file mypy.ini typing_cases/negative_attributes.py
```

| Diagnostic ID | Intended incompatibility (expected category, not actual tool output) |
|---|---|
| N01 | Wrong typed-dictionary item type (string quantity) |
| N02 | Missing required `qty` key |
| N03 | Extra typed-dictionary key |
| N04 | Validator accepting only `str` rather than the required general `object` boundary |
| N05 | Wrong validator return type |
| N06 | Callback accepting only `int` rather than arbitrary `object` |
| N07 | Lookup SKU argument has incompatible type |
| N08 | Attribute access on a union that may contain `None` |

For each diagnostic, record actual file, line, diagnostic code (if provided), message, checker exit status, and why it corresponds to the intended mismatch. One nonzero exit does not prove all expected errors occurred. An unrelated missing dependency or syntax error cannot stand in for any N ID. Additional unexpected diagnostics must be explained and resolved without weakening checking. Record exit status immediately after each native command (`echo $?` in a POSIX shell, `$LASTEXITCODE` in PowerShell) before another command overwrites it. If you use Pyright, execute equivalent isolated targets and record its actual diagnostic categories instead of inventing mypy-specific codes.

### 6.4 Semantic-negative and repair verification (S03–S04)

The false predicate fixture is a **runtime semantic counterexample**, not a guaranteed static error. Run it separately as specified in the brief:

```bash
python -m mypy --config-file mypy.ini typing_cases/false_predicate.py
python -m typing_cases.false_predicate
```

Record the actual static result; a checker may accept a predicate annotation that makes an unsound promise. Confirm both intended runtime counterexamples (missing key and wrong item type) and explain what they disprove. Do not claim a diagnostic must occur if the checker accepts the declaration; do not use the false guard in the passing parser.

For S04, preserve an original negative fixture, create a separate repair copy, predict the underlying cause, repair the actual type relation or implementation, and run the repaired copy with unchanged checking policy. Show both the original intended diagnostic and the repaired successful result. At least one diagnostic repair must be independent rather than copied from a lesson. The reviewer may ask you to diagnose an additional unfamiliar mismatch. Record any targeted suppression encountered in a dependency, its exact code, justification, scope and review condition; suppressions are not permitted to conceal any required project error, and the corrected core project must meet EXT-04. No blanket ignores, fake stubs or casts of raw objects to manufacture a pass.

## 7. Runtime correctness, testing and debugging gate

### 7.1 Runtime execution (R-GATE)

After implementing the project and all runtime test scenarios, execute from the project workspace root:

```bash
python demo.py
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
```

The demo is a smoke check only. Both full runtime test runs must pass, including the deliberately statically incompatible runtime-only fixture. A zero-test run is not a pass. Review discovered methods and subtests against R01–R18, not simply a runner's `OK`. Record actual expected/observed outputs, failures, exit codes and the command context. The optimized run checks that external input validation is not implemented with removable `assert` statements. Normal `unittest` assertion methods remain callable under optimization. A pass proves only the tested behavior; it is not a proof of complete correctness for arbitrary objects.

Check program correctness on valid, invalid, boundary and failure inputs; require precise exception type, field/code, relevant identity, order, original state and collaborator interactions, not merely that an exception occurred. Expected values must be derived from the written contract, not computed using the same implementation under test. Verify direct construction as well as factory/parser use; confirm frozen model state under ordinary assignment without claiming Python reflection is a sandbox. Test the real local implementation as well as the fake. A broad catch that returns a success value is a defect, not a substitute for explicit error policy.

### 7.2 Controlled defect experiments (M01–M06)

For each, work on a disposable copy or version-controlled branch, change only one behavior, predict a specific failure, run tests and record actual failing test names/assertions. Restore the exact original source and rerun the full normal and optimized applicable suite. No deliberate defect belongs in the final submission. If the experiment survives, the test suite is insufficient for that case; preserve that observation, strengthen the test for a contract reason, repeat the defect experiment and restore again. Do not alter the original policy or remove tests to manufacture success.

| ID | Defect to introduce separately | Evidence of detection required |
|---|---|---|
| M01 | Accept int subclasses/booleans through a broad `isinstance` quantity check | Exact-type rejection failure |
| M02 | Return raw dictionary or mutate it | Ownership or unchanged-input failure |
| M03 | Omit extra-key rejection | Extra-key or precedence failure |
| M04 | Bypass injected collaborator or call twice | Interaction/identity failure even if business value matches |
| M05 | Suppress `ValidationError` and return default valid model | Known-failure contract violation |
| M06 | Process after earlier callback failure or check size after callbacks | Batch order, short-circuit or pre-admission resource test failure |

Record source revision or checksum for baseline, each isolated change and restoration. Keep evidence of both failures and successful restored runs. Detection of six selected defects demonstrates test sensitivity for those regressions, not comprehensive mutation coverage or a certification of security.

### 7.3 Systematic debugging and design review

For an observed unexpected failure, reproduce a minimal case, record input and expected result, inspect actual traceback or diagnostic, identify the violated contract, state a falsifiable hypothesis, change the smallest responsible code region, then run the focused failing test and full suite. If a checker reports a union error, verify the narrowing branch; if a protocol mismatch appears, inspect both parameter acceptance and return type; if a runtime failure survives static checking, revisit the data/domain contract. Do not fix a symptom by widening a type to `Any`, suppressing errors, changing expected values, swallowing exceptions, or replacing an implementation with a fake. When a bug is in a test, explain the incorrect oracle and demonstrate why the written contract supports the correction.

Complete one behavior-preserving refactor (e.g., removing duplicated validation while preserving error precedence and invariants) and one separately scoped new behavior in the project brief's independent modification challenge. Show before/after evidence and unchanged mandatory tests. The refactor must improve a documented responsibility or readability problem; if no appropriate refactor is needed in the project, use a small independent assessment example rather than introduce arbitrary complexity. No edit to a frozen curriculum source is required.

## 8. Engineering review, safety and resource requirements

The project models a local synthetic record validator, not a complete production service. Verify the following review criteria against actual code and tests. A design claim needs a demonstration or an honest limitation. Mark each as pending until reviewed.

| ID | Required engineering review | Evidence |
|---|---|---|
| E01 — Data/model responsibility | Raw `object`, explicit boundary checks, fresh typed dictionary, frozen scalar model with direct construction invariants; no cast-based validation | Source references and R01–R08/R12/R18 |
| E02 — Interface quality | Narrow meaningful protocol, separate consumer, appropriate structural compatibility, real/fake substitutability and justified composition | Dependency diagram, source and R09–R11; N04–N05 |
| E03 — Type-contract quality | Readable types, meaningful generics, nullable result narrowing, appropriate callback variance; no unjustified type escapes | Positive/negative checker results, source review and L02/L03/L11/L10 evidence |
| E04 — Failure and ownership | Exact field/code, deterministic precedence, no raw mutation, no extra callback, correct exception identity and documented side-effect limits | Contract table, ownership tests, R10–R11/R14–R18 |
| E05 — Test quality | Independent expected values, real paths tested, normal/boundary/failure cases, all six defects detected, no weakened tests | Scenario mapping, test source, baseline and controlled defect logs |
| E06 — Security and privacy | Synthetic inputs; no secrets, real identifiers or raw values in shared error/log evidence; no execution of input as code | Code and sanitized evidence inspection |
| E07 — Resource and cost control | 100-record batch cap before callbacks; bounded fixtures and test execution, no external paid service, no claims of total memory safety | R15/R16, declared limits and scope rationale |
| E08 — Reproducibility and review | Exact source, environment, checker config, target files, inputs, commands, outputs, statuses and limitations; another learner can reproduce | Evidence package and clean-workspace rerun |

Use the earlier shared code-review, security/data-handling, test-plan and architecture-decision templates when the approved versions are available. Do not manufacture their content. The module's local safety constraints include least-privilege execution, disposable files, approved dependency sources, local synthetic data and no `eval`, `exec`, untrusted deserialization or dynamic execution of incoming data. Keep negative demonstrations separate and bounded; do not run unknown code or contact external model APIs. A virtual environment isolates dependencies, not arbitrary malicious code. Do not log secrets or expose tracebacks containing real inputs. A fixed batch count does not bound all possible string sizes, integer sizes or arbitrary callback costs. Document these limitations rather than adding new parser requirements behind the learner's back. Clean up only the temporary artifacts you created after retaining required evidence; do not delete unrelated directories, tests or logs to achieve a pass.

## 9. Required evidence package and reproducibility

Use the project's existing learner-created `evidence/` location. These are project outputs, not additions to the original 17-file curriculum tree. Store the exact completed source and test/fixture files and config with the evidence. A passing status without a traceable result remains unverified.

| Existing evidence file | Required contents |
|---|---|
| `environment.txt` | Date/time, OS, interpreter path/version, checker/version, target Python, dependency versions, actual working directory and commands; redact personal paths in shared copies without losing reproducibility |
| `decisions.md` | Contract and dependency diagram, rationale for exact types/ownership/errors, generic and optional policies, scope, complexity assumptions, reviewed refactor and limitations |
| `static-positive.txt` | Actual positive invocation(s), file targets, checker configuration/version, output and exit status, inferred-type evidence and repaired copy |
| `static-negative.txt` | Actual N01–N08 diagnostics mapped to intended sites; original/repaired outputs, semantic counterexample separately labeled, any extra diagnostics and disposition |
| `runtime-tests.txt` | Actual demo, full normal and optimized runs, R01–R18 mapping to test cases, expected/observed values, exit status and independent assessment tests |
| `defect-checks.md` | M01–M06 predictions, isolated changes, actual failures, any surviving mutation, justified correction, restoration and full rerun evidence |
| `acceptance.md` | All TYP/EXT, L, independent-assessment, engineering and gate statuses with evidence links and reviewer disposition; deferred TYP-07; learning gaps, remediation and sign-off record |

Include independent defense notes and AI-assistance disclosure in `acceptance.md` or a linked local record. Use the approved stage `completion-evidence-template.md` and project acceptance policy once available; the table is a local proposed mapping, not their exact approved format. Consult the actual stage shared standards, progress tracker, source/version register and AI-assisted verification rules as referenced in [README.md](README.md). If a required approval/template is unavailable, note that governance blocker rather than silently creating a substitute standard.

### 9.1 Evidence record template

For each requirement, retain the expected behavior and the actual observation separately. The following is a blank record, not completed evidence. Repeat the row for every applicable criterion.

| Requirement ID | Source/test revision | Expected | Actual | Command and exit status | Evidence reference | Status | Remediation/reviewer |
|---|---|---|---|---|---|---|---|
| (fill) | (fill) | (fill before running) | Not yet observed | Not yet executed | Pending | Pending | (fill) |

Record a status change only after the evidence is examined. For an intended-negative case, success means the intended diagnostic or regression detection actually occurred, not that the program failed somehow. For a semantic counterexample, success means the unsafe claim was exposed and the learner can explain it. Separate raw evidence, interpretation and decision. Preserve failed runs and original negative fixtures. Keep timestamps and revision identifiers sufficient to tell which version a result applies to.

### 9.2 Clean-workspace handoff

Reconstruct a fresh authorized workspace from submitted source/config/test files, recreate the declared environment using trusted dependencies, and run the same explicit positive target, isolated negative fixtures and normal/optimized runtime tests. Review the actual discovered cases. Record any configuration or platform assumptions and compare results to the original evidence. Do not use caches, undeclared modules, hidden fixtures or external secrets as dependencies. A missing checker, missing file or incompatible environment must be repaired or recorded as blocked; the handoff cannot pass on an earlier screenshot. This is a reproducibility check, not a requirement to use containers, CI infrastructure, a remote server or a paid service.

## 10. Assessment and mastery decision matrix

The following proposed gate groups organize the existing requirements. They are conjunctive: all required groups must pass, not an average or a number of points. No pass mark, score or elapsed hours can offset a critical failure. The reviewer may require a new independent variant if the evidence is insufficient or appears copied.

| Gate ID | Mandatory core condition | Evidence reference |
|---|---|---|
| G01 — Admission and theory | Applicable prerequisites evidenced; L01–L11 independent understanding and practical artifacts reviewed | §2–3, lesson records |
| G02 — Independent programming | A01–A03 and independent project modification completed without answer assistance; meaningful test design | §4, project §14, source/history and defense |
| G03 — Positive static contracts | Actual S01 passing run, inferred relationships verified, complete target and no unsafe type escapes | §6.2, static-positive evidence |
| G04 — Negative static and semantic verification | Actual N01–N08 intended diagnostics, S03 counterexamples and S04 repair with unchanged checker policy | §6.3–6.4, static-negative and runtime evidence |
| G05 — Runtime and behavioral correctness | All R01–R18 scenarios, normal and optimized full suite, real/fake behavior, ownership, errors and batch/lookup policy | §5.3, §7.1, runtime evidence |
| G06 — Integration acceptance | TYP-01–06 and TYP-08, EXT-01–05 all passed; no omitted required evidence | §5, acceptance record |
| G07 — Debugging and test integrity | M01–M06 detected, restored full suites pass, meaningful defect explanation and behavior-preserving refactor | §7.2–7.3, defect evidence |
| G08 — Engineering, safety and reproduction | E01–E08 reviewed, no unsafe boundary or secret leakage, actual fresh-workspace evidence | §8–9, review records |
| G09 — Independent defense and evidence integrity | Learner can explain and modify source, distinguish evidence types, identify gaps, disclose AI use, and reproduce results; all mandatory records traceable | §4, §9 and defense notes |

G01–G09 are all required for core readiness. TYP-07 is a separately tracked deferred obligation, not an optional score or a group counted as passed. The gate records whether core competencies are established; it cannot authorize document freeze or progression outside approved policy.

### 10.1 Status vocabulary and blockers

| Status | Meaning |
|---|---|
| Pending | Required work has not yet been attempted or assessed |
| Pass | Actual applicable evidence reviewed and satisfies stated condition |
| Fail | Actual evidence demonstrates a mismatch, insufficient competence or violated contract |
| Blocked | Missing prerequisite, checker, source, approval or required evidence prevents a valid determination |
| Deferred | Explicitly scheduled later requirement (TYP-07 until M12.05); not passed or waived |
| Not applicable | Only a genuinely out-of-scope/conditional item, with documented justification and reviewer agreement; never for a mandatory core group |

Do not classify a mandatory criterion as not applicable because it is difficult, its test fails or a required tool is unavailable. A missing result is pending/blocked rather than a demonstrated pass. In particular, any critical failing test, unsafe input path, unresolved incorrect type/behavior contract, missing mandatory evidence, unverifiable independent work, or fabricated results prevents a core-ready decision. If a required critical check is failed or blocked, report it explicitly and fix the cause rather than averaging it away. Where both observed failure and missing evidence exist, retain both findings; a single summary label cannot erase a known failure.

### 10.2 Illustrative decision examples (not actual learner results)

| Situation | Correct disposition |
|---|---|
| All runtime tests pass; checker unavailable | Core blocked; continue runtime practice only, arrange actual checker evidence |
| Positive check passes; one required negative emits no intended error | Core not passed; investigate typing contract/configuration/fixture |
| Static positives and negatives pass; parser accepts forbidden boolean | Core fail; repair runtime boundary and rerun all applicable checks |
| Fake passes but real parser has no contract run | Core pending/blocked because required behavioral evidence is missing |
| All core groups pass; TYP-07 deferred | Record core readiness; full acceptance pending; no automatic authorization to progress |
| All core groups pass and TYP-07 later passes, but required approval absent | Technical evidence may be complete; formal sign-off blocked |

These examples explain the gate logic; they do not claim any assessment has been performed. A passing required gate requires actual evidence on the reviewed revision.

## 11. Completion, deferred obligation and progression

### 11.1 Mandatory versus optional work

All G01–G09, required lesson competencies, project core acceptance IDs, runtime scenarios, intentional negatives, defect experiments and documented evidence are mandatory for this proposed core gate. Optional enhancements (Pydantic comparison beyond the lesson awareness, advanced variadic generics, additional checker, migration of the whole project to modern syntax, performance benchmarking, CI or additional platforms) are not required unless the declared target or approved governing standard requires them. Do not use an optional extension to compensate for missing core evidence. Use the standard-library project first. No implementation of advanced generator lifecycle, context-manager stacks, descriptor machinery or MRO calculation is required here; those mechanisms retain their own downstream gates.

### 11.2 Deferred TYP-07 revisit

After M12.05, complete the original project's typed wrapper requirement in its separate stretch workspace. Reopen the existing brief §11 and M11.10; apply the actual decorator lesson. Preserve the full parameter relationship and return type, verify valid calls and intended negative checker diagnostics, independently test argument forwarding, one-call behavior, observer failure policy and original exception propagation, and distinguish runtime binding from introspection/metadata. Record actual source, positive and negative checker logs and runtime tests. Do not label the earlier lesson-level evidence as TYP-07 acceptance. Re-run the applicable core gate on the reviewed baseline when integrating or modifying core code, and confirm no regression. Update the acceptance record for TYP-07 only after reviewed evidence is available.

### 11.3 Progression decision

Record one of the following descriptive outcomes, retaining each individual row's status:

- **Core not ready:** one or more mandatory core requirements pending, failed or blocked. Identify the smallest remediation targets; no competency-completion claim.
- **Core ready; TYP-07 deferred:** every G01–G09 and core TYP/EXT item verified, but the specified revisit is not complete. Full original project acceptance remains pending. The approved stage/module policy or authorized reviewer must determine how the M12.05 revisit is reached; this local status is not a waiver or automatic permission to advance.
- **All technical acceptance evidence ready for sign-off:** core evidence verified and TYP-07 evidence verified on the relevant revisions. Review all remaining governance requirements and obtain the required sign-off; do not claim formal completion before approval.
- **Module completion verified:** all mandatory evidence and applicable approved governance requirements satisfied, authorized sign-off recorded. Any later source change affecting a contract requires appropriate re-verification.

The curriculum itself may remain unfrozen even when a learner has passed an assessment; the author-side freeze and learner-side completion decisions remain distinct. If approved policy is unavailable, maintain a truthful provisional evidence record and escalate the governance blocker. Do not create a circular prerequisite waiver merely because the stretch depends on a later lesson.

## 12. Learning-gap identification, remediation and reassessment

Review each failure by underlying competency, not by counting errors. Revisit the smallest failed lesson or prerequisite, repeat a small independent exercise, repair the actual implementation and rerun the complete applicable gate. Do not repeatedly study already verified unrelated topics to hide a specific gap.

| Observed gap | Targeted revision | Required reassessment evidence |
|---|---|---|
| Confusing annotation with runtime enforcement, `None` with falsiness, or cast with conversion | L01, L08, L09 | New typed boundary example, actual checker result and independent runtime counterexample |
| Incorrect generic relationship, bounds or mutable variance | L02, L05, L11 | New two-type generic fixture, incompatible type case, soundness explanation and runtime behavior |
| Literal/overload result mismatch or unsound predicate | L03, L11 | Both branches/return types checked; wrong call or false predicate exposed; repaired tests |
| Wrong model state, aliasing or invalid construction | M10 invariants and L05/L09 | Direct constructor and parser cases, ownership and exact-type tests |
| Incompatible provider or fake passes while real path fails | L06, L07 | Correct signature diagnostic, shared real/fake tests, original exception and interaction checks |
| Lost callable arguments, return type or exception behavior | L10 and wrapper preview; M12.05 for TYP-07 | New callable fixture, forwarding and failure tests, actual checker evidence; keep revisit separate |
| Checker missing, wrong interpreter, unexplained diagnostic or broad suppression | M08, L08 | Actual environment/config fixed, original intended-negative diagnostics, passing repair and complete positive check |
| Weak test suite, missed boundary, surviving mutation | M09, project §§9–10 | Independent oracle, targeted failure, stronger test, restored full suite and repeated mutation |
| Inability to explain or modify code without AI | The specific lesson and project §14 | New no-AI attempt, source explanation, independent change and new tests |
| Missing/sanitization/traceability issues in evidence | Project §13, applicable shared standards | Reconstructed actual runs, revised evidence and review; never fabricate historical results |

### 12.1 Reassessment procedure

1. Record requirement IDs, the actual failure or missing evidence, source revision and suspected cause. Preserve the original evidence and tests.
2. Select the smallest relevant lesson and an independent exercise with a different fixture. Explain what was misunderstood or missing.
3. Predict the repair and expected behavior before editing; make a small justified change. Record code and config diffs or equivalent snapshots.
4. Reproduce the original failure (where safe) and verify the focused repaired case. Run the intended negative in isolation; do not turn a required negative into a passing case by editing it.
5. Rerun the complete applicable gate on the reviewed revision: positives, intended negatives, runtime normal and optimized suite, semantic counterexamples, controlled defects with restoration, applicable lesson evidence, independent change and reproducibility. Retain prior valid non-code evidence only where the revision does not invalidate it, with an explicit reviewer explanation. Repeat defense of affected requirements.
6. Update individual statuses and evidence references. If any critical condition remains unresolved, keep the gate open and record the next remediation. An authorized reviewer must confirm required sign-off under applicable stage policies.

### 12.2 Final evidence and decision record (blank until assessed)

| Item | Record |
|---|---|
| Learner/source revision and evidence package | Pending |
| Prerequisite evidence and eleven lesson rows | Pending |
| Independent assessments A01–A03 and defense | Pending |
| G01–G09 statuses and evidence references | Pending |
| TYP-01–06 and TYP-08 / EXT-01–05 | Pending |
| TYP-07 | Deferred until after M12.05; actual evidence pending |
| Blocking issues and remediation | Pending review |
| Reassessment date/revision/result | Pending |
| Applicable governance/template version | Pending verification |
| Core readiness | Not established |
| Full original project acceptance | Not established |
| Authorized reviewer/date/sign-off | Pending |
| Module completion / progression decision | Not established |

Retain the record in the project evidence package and update the approved stage progress tracker only to reflect what is actually demonstrated. The next learning activity depends on that decision and the documented M12.05 revisit. Never report an authored file, example output, successful type check or guided exercise as proof of mastery by itself.
