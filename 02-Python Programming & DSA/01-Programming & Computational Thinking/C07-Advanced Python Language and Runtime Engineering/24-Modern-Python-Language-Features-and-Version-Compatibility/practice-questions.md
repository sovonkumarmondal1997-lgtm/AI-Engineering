# Module 24 — Practice Questions: Modern Python Language Features and Version Compatibility

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `24-Modern-Python-Language-Features-and-Version-Compatibility/`  
**File:** `practice-questions.md` (module root)  
**Schedule:** Category 11/44; module 11/11.  
**Assessment:** 72 independent questions and practical problems; beginner, intermediate and advanced within the module scope.  
**Initial status:** Not assessed.

> This is an assessment bank, not an answer sheet. Attempt questions independently. A correct prediction without a mechanism or a green test without a defensible oracle is incomplete evidence. The module's approved governance, lesson-specific requirements and [completion gate](completion-gate.md) govern progression; this bank does not replace them.

## 1. Assessment instructions

Read the [module README](README.md), complete the six numbered lessons and their own exercises, then attempt the questions before final project defence. Work through each topic's foundation, reasoning and implementation levels; use the final integrated problems to connect topics. The assessment targets application of the lessons, not memorization of their example outputs.

| Phase | Conditions | Required record |
|---|---|---|
| First attempt | Closed notes, no AI; no code execution for predictions until written | Answer, predicted output or failure, reason, confidence |
| Practical verification | Independently design solution and oracle first; official documentation and local help allowed afterwards | Code, exact commands, actual output, test inventory and runtime identity |
| Feedback | Obtain answer guide or reviewer feedback only after original attempt | Difference between expected and observed; explanation of error |
| Reattempt | No AI; change values, cases or environment rather than copy solution | New independent response and fresh evidence |
| Final defence | Explain and modify own code without AI | Reviewer-observed failure, fix and restored result |

Every question has a stable ID. For conceptual questions, give precise definitions and one concrete example or counterexample. For output questions, predict before running; include exception type, warning category/count, stdout or return values as applicable, not machine-specific paths or traceback wording. For coding questions, write tests before implementation where possible, specify edge cases and explain complexity and resource bounds. For scenarios, give a decision, reasoning, evidence still required and a safe fallback. Do not run untrusted source or install arbitrary packages to answer a question. All supplied names and data are synthetic unless explicitly referring to a standard-library API or specification.

Use a disposable directory and isolated environment, no external credentials, no production data, and no global warning-policy changes. Do not compile intentional modern-syntax failures alongside required tests. Use actual CPython 3.13 for the baseline, 3.14 for required modern template exercises, and actual 3.15 only for the evaluation tasks. Check runtime identity before running. A document-based prediction is not an execution result. Mark a required exercise BLOCKED if the appropriate environment is unavailable. Do not install an obsolete interpreter solely to demonstrate old syntax; use an authorized isolated environment, or retain the prediction as documented-only. For Windows and other required project rows, use the project policy and actual environments; no simulated row can qualify.

### Question map and navigation

| IDs | Topic and primary preparation | Competency |
|---|---|---|
| Q01–Q12 | [24.01 — Modern strings](SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) | K01, K02 |
| Q13–Q22 | [24.02 — Warnings](SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) | K03, K04 |
| Q23–Q32 | [24.03 — Releases](SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md) | K05, K06 |
| Q33–Q42 | [24.04 — Feature and syntax checks](SC02-Version-Feature-and-Runtime-Compatibility/04-feature-availability-and-version-specific-syntax-checks.md) | K07, K08 |
| Q43–Q52 | [24.05 — Runtime/library matrix](SC02-Version-Feature-and-Runtime-Compatibility/05-supported-runtime-and-library-compatibility-matrix.md) | K09, K10 |
| Q53–Q64 | [24.06 — Migration](SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md) | K11, K12 |
| Q65–Q72 | [Integrated project](Projects/01-python-version-migration-and-compatibility-check.md) and [project guide](Projects/README.md) | K01–K14, especially K13–K14 |

Beginner means explain or predict a focused mechanism. Intermediate means combine mechanisms and verify. Advanced means independently design, debug or defend engineering trade-offs. Later questions depend on earlier knowledge, not on undocumented knowledge from Modules 26 or 27.

## 2. SC01 — Modern String Features and Deprecation Awareness

### 2.1 Modern string construction (24.01)

#### Beginner — terminology and focused predictions

**Q01 — Four representations (K01).** Compare ordinary `str`, f-strings, `string.Template` and t-string literals. For each, state when the input values become available, the resulting object, how rendering takes place and one suitable use case. Explain why a t-string does not produce a `str`. Which of the four can represent evaluated values and structural metadata for a separate renderer? Do not conflate the two meanings of template.

**Q02 — Formatting protocol and braces (K01).** Predict each printed line independently on CPython 3.13. Explain width versus precision, alignment, sign, padding, brace escaping, debug syntax and the difference between representation and formatting. The fourth expression uses nested fields.

```python
score = 0.875
width = 8
places = 1
print(f"{{{9:04d}}}")
print(f"{score:+.2f}")
print(f"{score=:.1%}")
print(repr(f"{score:{width}.{places}%}"))
print(f"{'é'!a}")
```

**Q03 — Runtime pattern substitution (K01).** Predict the output or exception of each independent call, including the `$$` escape. Identify the missing placeholder. Explain whether a partially substituted result is a validation success and whether the input is evaluated as Python source.

```python
from string import Template
pattern = Template("run=$run; cost=$$${cost}; $owner")
print(pattern.safe_substitute(run="R7", cost=4))
# Run the next call separately after predicting it:
print(pattern.substitute(run="R7", cost=4))
```

**Q04 — Ordering and repeated evaluation (K01).** Predict the list and string at the end. Explain why duplicate textual expressions cannot automatically be assumed to share a single result. Rewrite the surrounding calling code (not the function) to obtain a single sampled value for two fields, and explain the semantic change.

```python
history = []
def read(label):
    history.append(label)
    return len(history)
text = f"{read('a')}:{read('b')}:{read('a')}"
print(text, history)
```

#### Intermediate — mechanism and representation

**Q05 — Conversion dispatch (K01).** Predict all three results, including what receives the format specification. Identify which methods are invoked. Explain why user-defined formatting is a potential execution and resource boundary rather than an inherently safe string operation.

```python
class Sample:
    def __repr__(self):
        return "R"
    def __str__(self):
        return "S"
    def __format__(self, spec):
        return "F[" + spec + "]"
obj = Sample()
print(f"{obj:>4}")
print(repr(f"{obj!r:>4}"))
print(repr(f"{obj!s:>4}"))
```

**Q06 — F-string grammar and AST (K01, K02).** Explain the grammar change associated with PEP 701 and its version boundary. For `f'{row["score"]:.2f}'`, draw the AST nodes for the formatted value and format specification; verify using `ast.dump` on your interpreter. Compare with the source string `f"{row["score"]:.2f}"` (same outer/inner quote characters). Predict acceptance in actual 3.11 and 3.13, then test only available authorized interpreters. Separate grammar approximation from execution and do not infer evaluation from AST construction.

**Q07 — Inspect a structured template (K02, actual 3.14+ required).** In a separate file on CPython 3.14, predict the type, `strings`, `values`, interpolation expressions, conversion and format specification, and the kinds of items yielded by iteration. Then inspect those properties. Explain which values have already been evaluated, which rendering decisions remain, and why a template is not a sandbox.

```python
name = "<tag>"
score = 0.625
item = t"{name!r}{score:.1%}"
```

Do not place the literal in a file required to compile on 3.13. Do not execute `eval` on any interpolation expression. Report missing 3.14 as a blocked practical exercise, not a pass based on documentation.

**Q08 — Reference versus snapshot (K02, actual 3.14+ required).** Predict the contents of `item.values` before and after the append and rebinding below. Explain the difference between immutable template structure, mutable referenced objects, and rendering performed later. Create a second experiment with an immutable integer and contrast the evidence.

```python
values = [1, 2]
item = t"items={values}"
values.append(3)
values = [9]
```

#### Advanced — independent implementation and verification

**Q09 — Bounded report formatter (K01).** Implement `format_report(label, processed, total, digits)` for a plain-text diagnostic line `label: processed/total (rate%)`. Require `label` to be a nonempty ASCII string of at most 32 characters using only letters, digits, `_` or `-`; require exact integers (not booleans), `0 <= processed <= total <= 100000`, `total > 0`, and `0 <= digits <= 3`. Raise `TypeError` for wrong argument types, `ValueError` for out-of-contract values. Use the specified number of fractional digits; no field evaluation from supplied text. Write exact-output tests for zero, full, fractional progress, each permitted precision, and a label containing newline or braces. Include negative and Boolean cases. Explain rounding and why display text is not a numerical record. Record output-length and time complexity with bounded input.

**Q10 — Destination-specific safety (K02, actual 3.14+ renderer).** Design a restricted HTML text-node renderer for t-strings. Accept only exact string interpolation values of length at most 256; reject nonempty format specs and all conversions; cap interpolation count at 16 and total static text length at 1024. Static template fragments must originate in reviewed trusted source; dynamic values must be escaped in text context. Specify rejection type and order, enforce all checks before rendering, and test `<`, `>`, `&`, quotes, empty segments, unsupported fields and oversized input. Explain why this is not a general HTML sanitizer or suitable for attributes, scripts or URLs. Separately demonstrate local `sqlite3` parameter binding for a value containing an apostrophe and SQL metacharacters, using a temporary in-memory database and a fixed query. Do not run an attack against any external system.

**Q11 — Equivalent-output performance experiment (K01, K02).** Compare an f-string and `str.format` producing exactly the same output for a fixed 100-record synthetic report; optionally add a t-string plus its actual renderer on 3.14. Assert equality outside timing, exclude logging and I/O, use bounded repeats (e.g. five batches of 100 calls), and report all timings and medians with interpreter identity. Explain why comparing template construction against fully rendered text is invalid. State what extra workload and data are needed before selecting a method on performance grounds. No universal speed claim is required.

**Q12 — Rendering design review (K01, K02).** An AI-generated patch changes a report formatter from f-strings to `eval` of user-supplied patterns, arguing that the template expressions are merely text. Review the boundary without executing the patch. Identify trust, side effects, output-context and allocation concerns; specify a safer bounded interface for a non-programmer-supplied pattern. Propose three holdout cases and explain how to defend the design independently. State what remains outside your renderer's contract.

### 2.2 Warnings and deprecations (24.02)

#### Beginner

**Q13 — Warnings, errors and logging (K03).** Distinguish `warnings.warn`, raising an exception and diagnostic logging. Classify an obsolete developer API, a future change addressed to end users, a resource-lifecycle problem, a possible syntax issue and an ordinary informational event. Explain `DeprecationWarning`, `PendingDeprecationWarning`, `FutureWarning`, `ResourceWarning`, `SyntaxWarning` and `UserWarning`, including audience and default visibility. Why is a quiet CLI not proof that deprecated calls are absent?

**Q14 — Filter precedence (K03).** Predict the recorded count and category names. Then reverse the insertion order, predict again, and repeat with `append=True` on the second `simplefilter` call. Each experiment must use a fresh context and the same emission sequence. Explain which rule matches the subclass and the role of ordered filters.

```python
import warnings
with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always", Warning)
    warnings.simplefilter("ignore", DeprecationWarning)
    warnings.warn("old", DeprecationWarning)
    warnings.warn("careful", UserWarning)
print([entry.category.__name__ for entry in seen])
```

**Q15 — Repeat suppression and escalation (K03).** In a fresh process for each action, predict the number of observed records with `default`, `always`, `module`, `once`, `ignore` and `error`. Three warnings come from the same line and one from another line, all with the same category and message in the same module. For `error` predict where execution stops if uncaught. Explain why business events must not be counted from default warning output.

```python
import warnings
with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("default", UserWarning)  # replace per experiment
    for _ in range(3):
        warnings.warn("sample", UserWarning)
    warnings.warn("sample", UserWarning)
print(len(seen))
```

#### Intermediate

**Q16 — Caller attribution (K03, K04).** Put the function below in `api.py`; create a separate `consumer.py` that captures warnings, calls it and records the warning's filename and line. Predict the attribution for `stacklevel=1` and `stacklevel=2`. Add one more wrapper and explain why fixed stack depth may become fragile. Compare an attributed module filter and an emitting module filter. Explain package-frame skipping on 3.12+ and verify only supported behavior.

```python
import warnings
def old():
    warnings.warn("old entry point", DeprecationWarning, stacklevel=1)
    return 7
```

**Q17 — Warning tests under strict policy (K03, K04).** How can an intentional deprecation test pass under warnings-as-errors? Write a pytest test for Q16 that verifies result, exact category, message, count and caller. Run with `-W error` or `-W error::DeprecationWarning`; separately verify the uncaptured legacy call raises. Include an unrelated warning negative control, so an overly broad capture or filter cannot silently pass. Compare `pytest.warns`, `deprecated_call`, `recwarn`, `pytest.raises` and `unittest.assertWarns`; distinguish matching at least one warning from exact inventory verification.

**Q18 — Startup configuration and restoration (K03).** Design three subprocess tests using `-W default`, `-W error::DeprecationWarning` and `PYTHONWARNINGS=always::DeprecationWarning` (one policy per process). Compare their effects for a warning attributed to an imported module, and contrast the usual release-build defaults for warnings attributed to `__main__`. State how programmatic filters can override startup choices; explain why a runtime filter may be too late for a compile-time warning. Demonstrate that a scoped capture restores its preceding filter policy. Do not modify shell startup files.

**Q19 — Static versus runtime deprecation (K04).** Explain the roles of PEP 387 and PEP 702, including which policy is CPython's own. On 3.13, inspect `warnings.deprecated` with a small decorated function, both with default category and `category=None`; record the marker and behavior under capture. If a type checker is available, identify its exact configuration and observe its diagnostic, otherwise label static verification unperformed. Compare runtime warning behavior and static tooling without claiming identical enforcement.

#### Advanced

**Q20 — Backward-compatible keyword migration (K04).** Design `read_rows(rows, *, limit=...)` with a deprecated `max_rows` alias, preserving existing explicit zero and `None` semantics. Contract: rows is an exact list of at most 100 exact integers (Boolean elements invalid); default returns first 10, `None` means all, integer in [0,100] means at most that many, Boolean is invalid. Both names supplied is `TypeError` even if equal; only the legacy name triggers exactly one `DeprecationWarning` attributed to the external caller before value validation. Wrong value type is `TypeError`, out-of-range is `ValueError`. Reject a non-list or wrong element type with `TypeError` and too many rows with `ValueError`. Specify and test validation order for multiple simultaneous defects: reject conflicting arguments first, then warn for a legacy-only call before validating values; choose and document the relative order of rows and limit validation. Validate before slicing, return a new list, never mutate input. Use a unique omission sentinel to distinguish omitted from explicit `None`. Test all paths, strict filter behavior, unchanged shared tests and a missing-warning mutation. Explain a documented removal plan without assuming a universal deprecation period.

**Q21 — Dependency warning triage (K03, K04).** A strict test suite starts failing after a transitive dependency upgrade. Design an investigation: inventory versions, exact attributed warning and trigger, reproduce in isolation, consult vendor policy, decide upgrade, code change, temporary narrow filter or release hold. If a temporary filter is justified, define exact category, message/module, owner, expiry and tests proving unrelated warnings still fail. Compare 3.13 shared warning context behavior with 3.14 context-aware configuration; describe how to inspect `sys.flags.context_aware_warnings` where available and avoid overlapping unsafe global contexts. Do not assert concurrency success without observing the actual build/flag.

**Q22 — Warning contract audit (K04, K14).** An AI-generated test replaces a real legacy call with a mock, suppresses all deprecations and reports 100% coverage. Identify exactly which behaviors are no longer tested. Design a real-call test plus a deliberate bad caller-attribution mutation and a restoration check. Explain how to review collection counts and distinguish warning overhead from the cost of the caller's workload; bound your measurement rather than accumulating unbounded warning records.

## 3. SC02 — Version, Feature and Runtime Compatibility

### 3.1 Release differences and support policy (24.03)

#### Beginner

**Q23 — Version components (K05).** Define major, minor, micro, release level and serial; distinguish a pre-release from a final release. Predict comparisons between strings `"3.9"`, `"3.13"` and integer tuples `(3, 9)`, `(3, 13)`. Explain why converting version identifiers to decimal numbers is unsound. Compare full version identity with minor-series eligibility.

**Q24 — Upstream lifecycle (K05).** Distinguish development, pre-release, bug-fix maintenance, security-only maintenance and end of life. Explain why a security-only release can remain upstream supported but no longer receive routine bug fixes. Using the official Python Developer's Guide after your first answer, produce a dated table for 3.10–3.16 including planned/actual EOL and separate the lifecycle phase from any package support policy. If a source has changed since the lesson snapshot, preserve both dates; do not silently update historical observations.

**Q25 — Interpreter identity (K05).** Inspect `sys.version`, `sys.version_info`, `sys.implementation.name`, `sys.executable`, platform, architecture, pointer width, `sysconfig.get_config_var("Py_GIL_DISABLED")` and venv prefixes. Explain which report Python language version, implementation or build. Compare two available executables; if only one exists, report the limitation. Same minor and patch do not necessarily mean same build. Redact personal path segments from shareable evidence, not the identity fields needed to reproduce the experiment.

#### Intermediate

**Q26 — Structured version tests (K05, K06).** A proposed policy allows final CPython 3.13 and 3.14, evaluates final 3.15, excludes other implementations and disallows pre-releases for required rows. Classify these hypothetical records: CPython 3.13.5 final, CPython 3.14.0rc1, CPython 3.15.0 final, PyPy claiming Python 3.13 compatibility, CPython 3.12.12 final. For each, distinguish eligibility from execution status. Explain the difference between `sys.version_info` and a distribution version parsed by a PEP 440-aware tool.

**Q27 — Version-feature evidence table (K05, K06).** Investigate PEP 701 f-string grammar, PEP 695 type parameters, removal of stdlib `distutils`, PEP 702 runtime decorator, PEP 750 templates and PEP 686 UTF-8 mode. For each identify kind of change, first affected version, a smallest safe probe, and documentation versus actual results. Test only supported local probes. When an import called `distutils` succeeds, investigate its origin rather than declaring the removed stdlib module restored. Explain which findings affect parser compatibility and which affect dependencies or behavior.

**Q28 — Support-window calculation (K06).** Hypothetical application must maintain two supported minor releases for the next 24 months from a declared decision date. From your dated Q24 table, calculate remaining planned support months for candidates, explicitly noting partial-month approximation. Recommend a minimum series, an evaluation series and review date based on upstream support and dependency risk. Explain why future dates are planning assumptions, not guaranteed support. Do not change the actual Module 24 project policy.

**Q29 — Coverage denominators (K06).** A team has these required candidate rows: Linux 3.13 VERIFIED, Linux 3.14 BLOCKED, Windows 3.13 FAILED, Windows 3.14 VERIFIED. Evaluation Linux 3.15 passes 20 tests; Windows 3.15 was not attempted. Compute required candidate coverage; give the release decision and distinguish a failed row from a missing row. A repeated Linux test run and 100 more passing tests are offered as extra coverage. Explain whether they change the numerator and why.

#### Advanced

**Q30 — Independent eligibility classifier (K06).** Write a pure function that accepts implementation name, major/minor/micro integer components and release-level string. Use the hypothetical policy from Q26. Reject invalid types (including Boolean version components) and negative versions; accept only recognized release levels `alpha`, `beta`, `candidate`, `final`. Return one of `required-series-eligible`, `evaluation-series-eligible`, `excluded`, never `verified`. Define strict input validation and test all classes, boundaries, pre-release and implementation cases. Add a negative control promoting 3.15 to required. Explain why fixture records are not actual runtime observations.

**Q31 — Policy ADR (K06).** A service depends on one pure-Python library and one native library; upstream Python 3.14 is eligible, but the native dependency has not been qualified. Draft an architectural decision record with retained source, target, evaluation and excluded configurations, minimum supported and maximum actually tested versions, owners, review date, acceptance gates, and release/hold rationale. Include an explicit missing-evidence register and decision if the native backend is required versus optional. No unverified library-release claims; treat any version records you invent as synthetic.

**Q32 — Diagnose an unsupported claim (K05, K06, K14).** A report calls Python 3.14 fully supported because a synthetic `version_info` test passed on 3.13. Another report calls it incompatible because no interpreter was available. Identify both logical errors. Produce a corrected evidence table, commands for actual interpreter identity and next checks, and an independent reviewer response. Explain how a newer patch, implementation or architecture affects the scope of previously collected evidence.

### 3.2 Feature availability and syntax checks (24.04)

#### Beginner

**Q33 — Guarded modern syntax (K07).** Can a version check inside a module prevent an old parser rejecting new syntax? Predict what happens on CPython 3.13 and 3.14 for the standalone source below, before running it. Write the expected phase, not just success/failure. Use a separate scratch file and an actual interpreter; never include it in common-source discovery.

```python
import sys
if sys.version_info >= (3, 14):
    item = t"value={5}"
else:
    item = "value=5"
print(type(item).__name__)
```

**Q34 — Five compatibility layers (K07, K08).** Classify these independent failures: unrecognized syntax; context-invalid `return` outside a function; missing optional module; available callable rejecting an argument introduced later; successful calls returning changed results. Draw source → parse → compile → import/execute → contract tests and identify where each can be detected. Why cannot any single stage certify later stages?

**Q35 — AST versus code object (K07).** Predict whether parsing and compiling each independent source string succeeds. Use `ast.parse` and `compile(..., "exec")` separately; do not execute any compiled code. Explain the context difference and report actual exception types. Compare with `ast.parse(feature_version=(3, 11))` for the Q06 same-quote f-string; why is this only best-effort historical grammar?

```python
sources = ["return 4", "x = 3 + 2", "if True print(4)"]
```

#### Intermediate

**Q36 — Capability versus version detection (K08).** When should a wrapper use a version guard, `hasattr`, a documented import path, an inspected signature, or a direct capability test? Compare availability, signature support and semantics using `itertools.batched` and its `strict` parameter. Design a local probe for an incomplete final batch; record actual native behavior and distinguish CPython 3.12 vs 3.13 documented behavior from executed results. Do not use broad `except Exception` to downgrade a failed operation.

**Q37 — Optional import failure (K08).** In a disposable directory create `local_adapter.py` containing only `import missing_local_vendor_24` and ensure neither name is installed elsewhere. Predict `find_spec("local_adapter")` and then `import local_adapter`. Compare with importing a genuinely absent `missing_optional_adapter_24`. Capture the `ModuleNotFoundError.name` attribute. Explain how a narrow fallback should distinguish a missing optional top-level package from a broken installed dependency. Discovery of a dotted name can load a parent; discuss why discovery is not universally side-effect-free.

**Q38 — File/tree compile gates (K07).** Prepare `common/` with a valid module and one deliberately invalid specimen, then move the latter to an isolated scratch directory after recording the failure. Compare exit status of `python -m py_compile` and `python -m compileall -q` on explicit paths and on the corrected tree. Record stderr and compiled source inventory. Do not confuse `.pyc` presence with successful import, and do not compile your entire machine or unrelated environments.

#### Advanced

**Q39 — Native/fallback behavior (K08).** Implement a narrow batching adapter for a finite iterable, size exact integer 1–32, Boolean `strict`. It returns an iterator of tuples. Empty input yields no groups; an incomplete final tuple is returned if strict is false and raises `ValueError` on iteration if strict is true. Define eager argument validation before returning the iterator; ensure one-shot input is consumed only once. Select a native path only if the documented API supports the contract, otherwise use your own fallback. Test both paths, input exhaustion, exact and incomplete batches, invalid sizes and wrong types. Explain memory O(size), work proportional to consumed elements, and why a simulated fallback does not verify an older interpreter. Use at most 100 input items in tests.

**Q40 — Isolated modern adapter (K07, K08).** Create a small package with common `render_score(label, score)` implemented without 3.14-only syntax and a separate optional modern adapter using a t-string. The contract is `label: xx.x%` with label matching Q09, finite numeric score in [0,1] (reject Boolean), one fractional digit. Both paths must produce identical plain text for the same valid inputs and raise documented errors for invalid inputs; define exact accepted types. Exclude modern source and modern-only tests from the 3.13 distribution/collection. Prove common-source compilation on actual 3.13, actual modern adapter on 3.14 and negative compile result if accidentally moved into common tree. Test zero, one, midpoint, invalid label, NaN, infinity and Boolean. Explain packaging/collection boundaries and rollback. Missing actual 3.14 blocks the modern exercise.

**Q41 — Compatibility CI design (K07, K08).** Draft a matrix for actual 3.13 and 3.14 interpreters on Linux and Windows. Include identity, common compilation, installed import, nonzero required tests, warning policy, artifact provenance and separate modern tests on 3.14; make missing required interpreter fail or block rather than skip green. State what a CI configuration review can establish without executing it. Explain how to isolate optional demonstration code from source and test collection and ensure skips are justified.

**Q42 — Diagnose a misleading test suite (K07, K08, K14).** An agent replaces real runtime tests with AST grammar probes, excludes the failing optional-import test and adds `except ImportError: return default`. Construct a small local reproduction for the transitive import bug; inspect the test collection and propose corrected assertions and one held-out negative test. Explain which earlier successes remain valid and which compatibility claim must be withdrawn.

### 3.3 Runtime and library compatibility matrix (24.05)

#### Beginner

**Q43 — Metadata versus support (K09).** What is the difference between `Requires-Python` and observed support? Distinguish interpreter version, distribution version, imported module version, `Requires-Dist`, requirements, constraints, lockfile, marker and extra. Give an example of why importability does not prove distribution consistency or supported application behavior. Explain why `pip check` passing does not establish an application contract.

**Q44 — Version constraints (K09).** Using PEP 440 semantics, classify versions `1.9`, `2.0`, `2.4.1`, `2.5`, `3.0`, `2.4rc1` against `>=2,<2.5`. Explain pre-release handling and compare with `~=2.4.0`, `==2.4.*` and `==2.4.1`. Use a known installed `packaging` version to verify; explicitly record pre-release options rather than rely on resolver candidate selection. Do not install packages for this question.

**Q45 — Wheel vocabulary (K10).** Interpret the last three tag components of hypothetical files `demo-1.0-py3-none-any.whl`, `demo-1.0-cp313-cp313-win_amd64.whl`, `demo-1.0-cp313-abi3-manylinux_2_28_x86_64.whl` and `demo-1.0-cp313-cp313t-manylinux_2_28_x86_64.whl`. Explain interpreter, ABI, OS, architecture and glibc floor; discuss why manylinux and musllinux are distinct. State what pure wheel eligibility says and does not say. The filenames are illustrative; no artifact is asserted to exist.

#### Intermediate

**Q46 — Resolver graph (K09).** Synthetic `reporter 1.0` needs `rules>=1,<2`; `dashboard 2.0` needs `rules>=2,<3`. Available rules releases are 1.5 and 2.1. Show the dependency graph and explain whether a single installed rules version can satisfy it. Evaluate separating environments, changing a top-level release, or changing an authorized contract. Explain why forcibly installing with `--no-deps` is not a resolution. Provide an offline resolver negative control using the already-built local educational artifacts from 24.05 or a new owned fixture, not public package downloads.

**Q47 — Markers and optional extras (K09).** Predict marker truth for hypothetical Linux/Windows Python 3.13/3.14 rows under `python_version < '3.14' and sys_platform == 'linux'` and `sys_platform == 'win32'`. Explain that extra selection is a dependency declaration, not automatic backend enablement. Verify marker evaluation with explicitly supplied synthetic environment records and compare one actual environment record. State why a lock created for a single platform may not cover a different one.

**Q48 — Hash and provenance (K09).** Design a repeatable install plan with exact approved application and transitive dependency versions, wheel tags, hash verification, an isolated environment, offline artifact source and no uncontrolled build from sdist. Explain the different roles of requirements, constraints, hashes and signed provenance or trusted source. In a disposable copy, change one expected hash and observe rejection; restore it and rerun. Do not weaken integrity policy to install a failing artifact. Explain why a matching hash alone does not establish trust in the original artifact.

**Q49 — Interpreter build and ABI inspection (K10).** On your actual environment, record runtime identity and several supported tags from `packaging.tags.sys_tags()` (or installed pip's supported-tag diagnostic). Determine which hypothetical Q45 tags are listed or compatible according to the tool. Explain how `Py_GIL_DISABLED` and runtime GIL state differ, including optional-build scope and native extension effects. Do not claim free-threaded parity from a conventional run; if optional build absent, classify as unverified or excluded by declared policy. Explain why ABI compatibility, import and numerical parity are separate gates.

#### Advanced

**Q50 — Matrix evidence classifier (K09, K10).** Define a record containing row ID, policy (required/evaluation/excluded), exact interpreter and artifact identity, and outcomes for resolution, installation, dependency check, compilation, import, behavior and review. Design an independent classifier with the status definitions of the completion gate. A known gate failure takes precedence over a missing subsequent check; any unresolved applicable check prevents VERIFIED; only explicit exclusions yield OUT OF SCOPE. Reject invalid/missing identifiers or invalid status values rather than silently promoting. Test wrong hash, missing interpreter, passing tests with failed dependency check, all gates passing, and an excluded row. State how you represent inapplicable optional gates without masking required ones. Do not use a claimed `passed` Boolean as a substitute for raw evidence.

**Q51 — Backend parity experiment (K09, K10).** Implement a bounded normalization or clipping backend of your choice with pure Python and, if already available, a native NumPy implementation; use the 24.05 synthetic contract or explicitly document a separate small contract. Define exact input domain, output type and invalid-case behavior before implementation. Compare empty, boundary, random seeded cases, rejected Boolean and oversized input, and check import origin/version and dependency consistency. If NumPy is unavailable, preserve the pure result and label native evidence blocked; never silently fall back when explicitly requested. Compare end-to-end performance including conversion overhead and avoid asserting numerical parity beyond the tested domain.

**Q52 — Native release incident (K09, K10, K14).** A Linux CPython 3.13 service resolves a package set and runs pure tests; the required native backend imports on one machine but `pip check` reports an unrelated installed dependency conflict. A Windows target has no approved wheel. Build a release matrix and distinguish scoped parity, failed environment consistency and missing artifact. Propose an investigation of installed metadata, source origin, tag eligibility, optional policy, and rollback. Explain why dropping native tests or renaming a wheel cannot establish compatibility. State what evidence is necessary before approval.

## 4. SC03 — Migration and Backward Compatibility Testing (24.06)

#### Beginner

**Q53 — Baseline before changes (K11).** Explain characterization versus regression tests, public API, behavioral contract and authorized change. List what a team must inventory before moving from 3.13 to 3.14: source revision, interpreter, dependencies, inputs, signatures, exceptions, CLI, data and warnings. Why should tests, fixtures and artifact identity be preserved before implementation changes? Explain how a characterization test can capture an existing bug without making that bug a permanent requirement.

**Q54 — Deprecation-driven time migration (K11).** Predict whether these two expressions return equal strings on 3.13, and whether their datetime objects are equal, using a fresh process with `-W always::DeprecationWarning`. Record result and warning category/location separately. Explain naive versus aware UTC, the deprecation version and why preserving serialized `Z` is a separate consumer contract. For a fixed epoch 0, determine the exact expected output of each expression before execution.

```python
from datetime import datetime, UTC
old = datetime.utcfromtimestamp(0)
new = datetime.fromtimestamp(0, UTC)
print(old.isoformat() + "Z")
print(new.isoformat().replace("+00:00", "Z"))
print(old == new)
```

**Q55 — Serialization and contract surfaces (K11).** A library returns `{"total": 5, "timestamp": "1970-01-01T00:00:00Z"}`. Identify the differences between JSON logical equality, exact key order, whitespace, newline, bytes and UTF-8 encoding. A consumer also relies on exit code and stderr on invalid input; explain which tests must be subprocess tests rather than only calls to internal functions. Define when exact textual equality is required, when logical equality suffices, and how to document an authorized change. Discuss why deserializing untrusted pickle is not an appropriate migration strategy.

#### Intermediate

**Q56 — Independent test oracles (K11).** A function `net(values)` is supposed to sum a list of exact integers, at most 20, each in [-100,100], return an integer, raise `TypeError` for wrong types and `ValueError` for exceeded bounds, and leave input unchanged. Write characterization tests against a hypothetical baseline and independent expected values for empty, negative, cancellation, boundary and invalid cases. State validation order for inputs with multiple defects before testing those cases. Then add a proposed candidate alias; design unchanged shared tests and candidate-specific tests. Do not use the candidate itself to generate expected outputs.

**Q57 — Controlled migration diagnosis (K11, K12).** Source revision A passes on Python 3.13 with dependency version 1; revision B fails on Python 3.14 with version 2. Identify why this is a confounded comparison. Design a small experiment matrix that changes only one axis at a time (revision, runtime, dependency) where metadata permits. For impossible combinations, document incompatibility or missing artifacts, not forced installation. Specify how baseline fixtures and warnings are used to isolate the cause and how to avoid unrelated refactoring.

**Q58 — Unicode regression on Python 3.15 (K11).** How do you investigate an unexpected Unicode regression in 3.15? A file contains the bytes `b'caf\xc3\xa9'`, and one reader uses the default encoding. Predict decoding with explicit UTF-8 and explicit Latin-1, record the logical text and byte round trip, then investigate locale, UTF-8 mode, environment and file-opening options. Explain the version-specific default change associated with PEP 686 and why explicit encoding is the stable contract. Use actual 3.15 only if available; label all other reasoning documented or local baseline evidence. Do not mutate system locale or environment permanently.

**Q59 — Test automation plan (K12).** Design a tox or Nox configuration and a CI job matrix for the migration, using the required baseline and candidate rows from the integrated project. State which command installs exact artifacts and which commands compile, test and record identity and status. Distinguish isolated environment provisioning, test discovery and actual interpreter availability. Ensure failure isn't masked by `continue-on-error`, skipped missing interpreters or warning suppression. Evaluation-only jobs may fail without blocking solely because of their policy, but any discovered required-contract defect must be triaged. If tools unavailable, retain configuration review as documented-only.

**Q60 — Performance calculation (K12).** Hypothetical equivalent-output microbenchmark has baseline per-call medians of 5.0, 5.2, 4.8, 5.0 microseconds across four processes; candidate medians are 5.6, 5.7, 5.5, 5.8. Calculate each median of medians and relative percentage change `(candidate - baseline)/baseline × 100`. A proposed investigation threshold is more than 10% slowdown; determine whether to investigate. Discuss measurement variability, overhead, warmup, comparable build and workload, repeated processes, and why threshold crossing is not itself proof of a production regression. Propose a bounded follow-up test and record disposition; these numbers are synthetic, not measured results.

#### Advanced

**Q61 — Backward-compatible API migration (K11).** Implement an independent small migration of the Q56 application from `net(values)` to `total_delta(values)`. Keep the legacy signature, results, errors and input non-mutation, except add one explicitly documented `DeprecationWarning` per call attributed to the external caller under an always filter, before validation. Preserve shared tests byte-for-byte. Use an immutable baseline commit or digests, strict modern path, expected legacy capture, boundary/invalid test cases and two independent holdouts. Deliberately remove the warning in a disposable copy and show the appropriate test fails, then restore. Explain why the warning-as-error path is an authorized observable difference. This is a separate practice task, not the integrated project's implementation.

**Q62 — Release and rollback design (K12).** For a pure-Python packaged application with archived baseline and candidate wheels, design a release checklist: approved artifact provenance, dependency locks, strict warning tests, compatibility matrix, documentation/changelog, consumer migration notice, performance disposition, rollout signal and stop criteria, and recovery owner. Rehearse rollback in a fresh disposable environment from original hash-pinned artifacts; verify `pip check`, imports, installed versions and original consumer contract. Explain why reverting source alone does not restore installed dependencies or data. If a data change is irreversible, outline a safe recovery rehearsal on a synthetic copy; never change live data.

**Q63 — Missing target runtime (K12, K14).** A target interpreter is missing. What do you record? Provide a complete example blocked-row record (synthetic ID, desired patch/build/platform, missing prerequisite, checks that cannot run, existing source evidence, owner, closure action and decision). Compare BLOCKED, FAILED, UNVERIFIED, VERIFIED and OUT OF SCOPE, and explain why an AST probe, mock or successful source run cannot qualify the missing row. Show how the decision changes if a required gate fails instead of being unavailable.

**Q64 — Migration audit (K11, K12, K14).** A patch modifies the original tests to accept changed timestamps, hides dependency warnings, performs a version bump and declares a release after a single successful Linux run. Write a reviewer report distinguishing intended changes from accidental behavior, test integrity, missing required evidence, resource risks and release readiness. Design two new holdout cases independent of the patch; specify one controlled regression experiment and exact restoration steps. Explain what can be retained as valid scoped evidence and what cannot be accepted.

## 5. Integrated engineering problems and independent defence

These are advanced scenario-based assessment tasks. Work on a separate owned scratch project or your own integrated project submission as explicitly indicated. They supplement, not replace, the eight project milestones and mandatory acceptance criteria. Do not use any author-side verification report as learner evidence. The project contract in File 07 takes precedence over invented extensions.

**Q65 — Review the support policy (K05, K06, K09, K10, K13).** For the actual project, reproduce its two required baseline rows B-L and B-W, four required candidate rows C-L13, C-L14, C-W13 and C-W14, two evaluation rows E-L15 and E-W15, and explicit exclusion N. Build a blank evidence matrix with exact patch/build, architecture, OS, revision, artifact and lock hashes, installation, metadata, compilation, import, behavior, review and status fields. Explain why candidate 0.2.0 with rules 2.0.0 and baseline 0.1.0 with rules 1.0.0 require separate evidence. In a hypothetical case with one baseline row and three candidate rows verified, calculate both required coverage percentages. Defend the release decision and closure actions. Do not change the policy to avoid a missing environment. Supports M24-A1, A5, A7.

**Q66 — Consumer contract and warning negative controls (K03, K04, K11, K13).** Use your own project and FR1–FR10. Before inspecting the candidate, write independent expected results for `legacy_total` and `total`, including negative values, empty list, boundary, Boolean rejection and oversize. Verify external attribution, exact warning `legacy_total is deprecated; use total(values)` and behavior under strict error versus expected-warning capture. Add at least two holdouts not copied from guided examples. Introduce a wrong total and a wrong caller or missing warning in separate disposable copies; verify actual imported source/artifact, intended assertion failure and restoration. Preserve all original shared tests and fixture hashes. Supports M24-A1, A2, A3, A8.

**Q67 — Version-aware reporting architecture (K01, K02, K07, K08, K13).** Design an optional template-based reporting demonstration, independent of the required project public API. Decide what belongs in common source, optional 3.14 source and modern-only tests. Define equal-output contract against the ordinary rendering path, test escaped output or plain-text constraints as appropriate, and explain the different destinations. Demonstrate actual common compile and an intentional bad-location syntax rejection, then actual 3.14 rendering when available. The project-only t-string demonstration is optional; the required 24.01 and 24.04 practical tasks remain mandatory. Do not add optional modern syntax to required wheels or make it a condition for project CLI success. Supports M24-A4; optional demonstration does not waive K02/K08.

**Q68 — Dependency upgrade and clean artifacts (K09, K10, K12, K13).** In your actual project, use the starter local dependency versions from File 07. Explain the API and metadata differences and design a clean artifact build/install sequence with exact versions, no index access during qualification and hash-pinned locks. Show installed module origin, vendor API smoke, dependency consistency and required tests. Conduct separate wrong-version, wrong-hash and missing-wheel rejections in a disposable environment or non-installing resolver plan; capture actual diagnostics and intended failure causes. Explain why neither forcing an installation nor editing metadata is an acceptable fix. Compare the result to the synthetic dependency graph from Q46. Supports M24-A5.

**Q69 — CLI and data fixture defence (K11, K13, K14).** Use File 07's original JSON contract: bounded UTF-8 input, exact fields, integer bounds, timestamp range and UTC representation, no duplicate keys, correct argument count, error paths and exit codes. Design a small test table before candidate execution with normal, empty, malformed, duplicate-key, non-ASCII filename, byte-boundary and invalid epoch cases. Verify both stdout/stderr and exit status on actual required platforms, preserving fixture bytes and expected logical lines. Explain why a unit test of aggregation alone cannot establish this contract. Demonstrate one independently selected CLI regression and correction without AI. Supports M24-A6, A8.

**Q70 — Performance, recovery and release decision (K12, K13, K14).** On your installed baseline and candidate, design bounded comparable measurements following File 07's methodology and proposed investigation threshold; record identity, input size, per-process samples, aggregation, noise and disposition. Rehearse rollback from approved baseline wheels/lock on each promised platform and verify original contracts. Fill out the evidence matrix, ADR, changelog, warning migration notice and release or HOLD decision; include all unresolved risks. Explain why release requires required rows and gate review, even with no observed regression. Supports M24-A7.

**Q71 — AI-assisted coding integrity challenge (K14).** A coding agent claims: all tests pass, runtime 3.14 is supported, an unwanted failing test was redundant, all warnings are suppressed for clarity, and a local package is safe because it has a valid hash. In an owned scratch repository, investigate these claims without AI using diff review, test inventory, actual runtime identity, artifact provenance, warning-negative control and a held-out test. Do not run any untrusted agent command; inspect and authorize each command. State how to detect test deletion, excessive mocking, ignored skips, unsafe package names or fake evidence. Document one verified defect, correction and restored test run; if nothing fails, deliberately seed a harmless controlled defect. Explain what would prevent approval. Supports M24-A8 and all evidence-integrity gates.

**Q72 — Independent technical defence and handoff (K01–K14).** Without AI or copied solutions, prepare a short reviewer presentation that traces a source file through parser, compilation, import and contract tests; explains a template renderer boundary, a deprecated consumer call, an artifact resolution decision and a missing runtime row; and makes one small reviewer-selected code change or diagnoses a previously unseen local failure. State expected behavior before executing, record actual evidence, correct and restore, and defend trade-offs. Use the six defence tasks and proposed rubric from `completion-gate.md` §8–9. List gaps to remediate and which knowledge is required before Module 26 (dynamic design) and Module 27 (interpreter/runtime behavior). Do not claim competence in those later modules. Supports M24-A8.

## 6. Feedback, assessment and reattempt procedure

No complete solution, predicted output key, test implementation or migrated project solution is embedded in this bank. The roadmap's answer-guide concepts inform question design but are withheld until an independent attempt. Request feedback for specific question IDs after submitting your own response and observations. Use lesson checkpoint keys only after recording your first answer; an answer remembered from a guided example must be tested on a fresh variant.

| Evidence field | Blank record (copy per question) |
|---|---|
| ID / competency | — |
| First independent answer and confidence | — |
| Prediction and oracle (if applicable) | — |
| Actual environment and exact command | — |
| Actual result, warnings, exceptions or log reference | — |
| Difference, root cause and correction | — |
| Reattempt with changed input or unseen case | — |
| Reviewer feedback and disposition | — |
| Remaining blocker and closure evidence | — |

Use `NOT ATTEMPTED`, `ATTEMPTED`, `NEEDS REMEDIATION`, `BLOCKED` or `REVIEWED` as local question-tracking labels only. `REVIEWED` requires a correct explanation or working implementation plus review of the required evidence; it does not mean a project runtime row is VERIFIED. Apply the separate learner/module status vocabulary in the completion gate for the final decision. Record both original and corrected responses; never delete evidence of an initial failure.

### Quality of responses

| Question type | Reviewer checks |
|---|---|
| Concept | Correct terminology, mechanism, limitation and relevant counterexample |
| Prediction | Written prediction before execution, correct phase and explanation, actual evidence or explicit blocker |
| Implementation | Independent contract/oracle, normal/boundary/invalid coverage, correctness, resource bounds and safe behavior |
| Debugging | Actual failure for intended reason, smallest controlled reproduction, correction and rerun |
| Architecture | Requirements, justified trade-offs, scoped support policy, risks, reproducibility and acceptance gates |
| Defence | No-AI explanation and unseen change/failure, independent review and preserved evidence |

This question bank introduces no new percentage pass mark. Complete the applicable questions and correct errors; the existing lesson-specific formative thresholds remain separate. Apply the proposed six-dimensional module rubric (at least 15/18, no dimension below 2) and every mandatory non-compensable requirement from the completion gate. No aggregate score can compensate for failed security, correctness, test integrity, or missing required interpreter or platform evidence. If a question is blocked by a mandatory unavailable environment, record it and pursue remediation; optional evaluation or extension work is reported separately. Do not equate a solved written scenario with actual runtime qualification.

### Remediation routing

| Gap | Review and independent reattempt |
|---|---|
| Q01–Q12 | 24.01 sections 3–12; change values and renderer constraints, repeat actual 3.14 checks where required |
| Q13–Q22 | 24.02 sections 2–11; change category, filter order and caller depth; re-run strict and negative tests |
| Q23–Q32 | 24.03 sections 2–10; refresh dated release snapshot and use new synthetic version records |
| Q33–Q42 | 24.04 sections 2–11; isolate another unsupported syntax specimen or missing transitive dependency |
| Q43–Q52 | 24.05 sections 2–9; use new marker records, version constraints, hypothetical tags and local negative controls |
| Q53–Q64 | 24.06 sections 2–13; freeze baseline, use new fixtures and repeat controlled failure/recovery |
| Q65–Q72 | File 07 acceptance gates and completion gate; reviewer selects unseen cases, requalify affected rows |

## 7. Completion checklist and progression

- [ ] I have attempted every applicable question independently and saved the original answers and predictions.
- [ ] I have verified practical behavior on actual required environments; every unavailable mandatory check is explicitly blocked, not recorded as passed.
- [ ] I have reviewed all incorrect or incomplete explanations and independently reattempted them with changed inputs.
- [ ] My tests preserve original contracts, include negative controls and holdouts, and do not hide failures or warnings.
- [ ] I have completed the six lesson-level assessments and exercises separately; this bank is not a replacement for them.
- [ ] I have completed the integrated project, its acceptance gates, evidence matrix and independent technical defence, or recorded the unresolved prerequisites.
- [ ] I have attached my evidence and review outcome to `completion-gate.md` and applied its decision rules.

Return to the [module README](README.md) for navigation and remediation. Formal module progression requires accepted learner evidence and applicable approved curriculum governance. The generation of all scheduled documents does not mean that the learner has passed or that the module is frozen. Do not move into the next module on the strength of reading or an unverified project release alone.
