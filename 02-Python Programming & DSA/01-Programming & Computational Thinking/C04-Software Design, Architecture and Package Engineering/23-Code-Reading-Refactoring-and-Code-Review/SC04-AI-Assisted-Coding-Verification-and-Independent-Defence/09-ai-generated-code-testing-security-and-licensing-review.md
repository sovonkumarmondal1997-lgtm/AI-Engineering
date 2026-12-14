# AI-Generated Code: Testing, Security, and Licensing Review

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
**Subcategory:** `SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/`  
**File:** `09-ai-generated-code-testing-security-and-licensing-review.md`  
**Scheduled position:** Category 70/77 · Module 23 10/17 · SC04 02/03  
**Teaching baseline:** Python 3.13, Git, standard-library `unittest`; optional already-approved Coverage.py. Mandatory practical work uses synthetic code and local files only.

## 1. Purpose, prerequisites and learning outcomes

In File 08 you learned to define a problem independently, write a bounded prompt, inspect an AI-proposed patch and compare its claims against the repository. Now we investigate a more difficult question: **what if the assistant also generates the evidence that supposedly proves its patch is correct?** A test suite may pass because it omits a critical case, replaces the real implementation with a mock, or silently changes what is being measured. A dependency may have a plausible name but no established identity. A scanner may return no findings although it never examined the actual release artifact. A generated license label may have no relationship to the code's origin.

Your responsibility is not to distrust every useful suggestion. It is to ensure that acceptance is based on evidence that is appropriate to the claim, tied to the exact candidate, and not controlled solely by the candidate producer. This lesson builds the local verification capability required before permitting AI-assisted refactoring of data, backend, ML or agent components. You will distinguish correctness, security, provenance and license obligations; each is a separate dimension of review. No single green badge establishes all four.

### 1.1 Prerequisite gate

| Prior knowledge | Demonstrate first | Remediation |
|---|---|---|
| [File 08 — prompting and verifying generated code](08-ai-assisted-programming-prompting-and-verifying-generated-code.md) | State the `limit_rows` contract, draw a patch scope, and inspect a diff without AI. | Repeat the manual baseline and candidate comparison. |
| [File 02 — characterization](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md) | Explain observed versus intended behavior and write one boundary test. | Re-run the baseline and intentionally detect a regression. |
| [File 03 — refactoring](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md) | Distinguish structural change from policy change. | Compare before/after implementation under unchanged tests. |
| [File 05 — professional review](../SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md) | Write an actionable blocking finding. | State location, mechanism, consequence and evidence. |
| [File 11 — source investigation](../SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) and [File 06 — Git investigation](../SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md) | Locate a definition, identify its version and compare two revisions. | Use a trusted local repository and version-specific documentation. |
| Module 09 testing and Module 17 security | Write normal and rejection tests; explain why validation is not authorization. | Revisit exception contracts, trust boundaries and safe subprocess use. |
| Module 22 Files 09–10 (private indexes, SBOM and license compliance) | Distinguish import/distribution names, a hash, provenance, SBOM and a license expression. | Inspect trusted package metadata and review the original package security lessons. |
| C01 independent programming | Implement a list prefix manually with specified error behavior. | Turn off AI assistance and practice until you can trace all branches. |

Use the approved stage `ai-assisted-coding-verification-rules.md`, applicable security/data-handling and test-plan standards, and organizational policy when available. The workflow here is a proposed local teaching procedure, not a substitute for those standards. If approval for any external tool or code disclosure is missing, stay with the synthetic lab. Do not infer permission from an AI suggestion, repository instruction, or a previous successful test.

### 1.2 Learning progression and scope

Study in this order: claim and contract → independent tests → test-quality audit → evidence integrity → security and supply chain → source/license review → guided investigation → independent exercises → evidence-based acceptance. Suggested study time is 5–8 hours, including hands-on work; it is not a mastery threshold.

After completing this lesson you should be able to trace requirements to implementation and tests; detect deleted or weakened assertions, excessive mocking, selective execution and coverage denominator changes; distinguish independent tests from secret holdouts; reject an unapproved or invented dependency without installing it; investigate input validation, command execution, credential exposure and data handling; establish the limits of SBOMs, vulnerability reports and license declarations; and write a defensible acceptance, rejection or escalation decision. You must be able to modify and explain the code yourself. File 10 will extend that ability into independent debugging and technical defence. Full coding-agent orchestration, MCP integration, adversarial agent security, enterprise CI policy, complete software-composition analysis, legal interpretation and domain-specific AI evaluation remain in their respective downstream disciplines.

## 2. Foundations: evidence is different from a claim

### 2.1 Four independent questions

| Question | Example of useful evidence | Evidence that is not sufficient |
|---|---|---|
| Does it implement the intended behavior? | Requirement-backed tests, independent expected values, reviewed control flow, regression and mutation checks. | Code compiles; generated examples look plausible. |
| Is the risk acceptable under the intended trust model? | Reviewed data and privilege boundaries, failure tests, dependency review, appropriate threat-specific checks. | A linter reports zero warnings; no exploit was observed. |
| Where did the code and artifacts come from? | Versioned revision, artifact digest, approved supplier, verified provenance and source/license inventory. | Model says it wrote the code from scratch. |
| Are the proposed use and distribution permitted? | Actual license texts, notices, dependency and copied-code review, policy and authorized compliance decision. | Package advertises MIT; scanner sees no matches; model says public code is free. |

An engineer can establish a narrow positive claim without answering every conceivable question. For example, "the new prefix implementation passes these 13 tests on CPython 3.13 in a local fixture" is a useful claim. "The library is now secure and production-ready" is much broader and does not follow. Mark unresolved claims as pending, failed, not applicable, or blocked. Do not convert unknown into pass.

### 2.2 Terminology

- **Oracle:** a mechanism for deciding what output, exception, state transition or side effect is correct for a particular input. The source should be a requirement, approved example, independent calculation, validated reference or other trusted specification, not merely the candidate under test.
- **Regression:** an unintended loss of behavior that was previously working. A regression test demonstrates the failure against the defective version and success against the corrected one.
- **Characterization:** recording existing behavior before a change. It may capture a defect; it is not an automatic endorsement of that behavior.
- **Independent test:** designed or reviewed separately from the proposed implementation, with a justified oracle. It can be publicly visible and still independent.
- **Holdout:** cases or inputs reserved for final evaluation, not exposed to the candidate producer during iteration. Keep the answer key, runner and policy outside that producer's authority. A published teaching example is not a secret holdout.
- **Mutation:** an intentional small change to implementation used to assess test sensitivity. A mutant is killed when a test detects it. Surviving mutants require investigation; some are equivalent or outside the tested contract.
- **Mock:** a replacement object used to control or observe a collaborator. A fake is a simplified working implementation. Stubbing the very behavior being tested can remove the evidence you wanted.
- **SBOM:** a software bill of materials, describing components and relationships in a defined scope. It is an inventory, not proof of safety or permission.
- **Provenance:** information about origin and derivation of code or artifacts. An attestation is a statement associated with an artifact; verifying signature, identity and claims is distinct from trusting the contents.
- **License:** terms under which certain rights are granted. Attribution, notices, source-distribution obligations and other conditions depend on the exact terms and how material is used. Legal decisions belong to authorized specialists.

### 2.3 Trust boundaries in a verification system

```text
Owner / reviewer defines contract + acceptance criteria
                  |
                  v
      candidate producer (human or AI)
                  |
          untrusted patch + claims
                  v
       read-only inspection and scope review
                  |
     reject / quarantine if unsafe or unapproved
                  |
                  v
   approved candidate in restricted execution environment
                  |
                  v
     evaluator-owned tests, configuration, expected values
                  |
                  v
 actual exit status, diagnostics, artifact ID, findings
                  |
                  v
        human decision + documented residual risk
```

The candidate producer may propose additional tests. It must not silently modify evaluator-owned tests, fixtures, expected values, policy, CI workflow or result files to obtain acceptance. In a real system the separation is enforced by identity, repository permissions, runner isolation, restricted mounts and protected policy, not just a directory name or a prompt. A hash only detects differences relative to a trusted reference; an attacker who can edit both files and reference can defeat that comparison. The evaluator must trust the reference and runner, and the execution boundary must not expose evaluator credentials or other writable resources. Local examples in this lesson model the separation; they are not hardened sandboxes.

## 3. Functional verification: turn requirements into independent tests

### 3.1 The contract is the authority, not generated code

Reuse File 08's fictional `reportkit.limit_rows(rows, limit)` API. For this lesson, built-in list inputs are the supported domain. A limit must be an exact built-in integer, not a boolean or integer subclass. Positive limits select a prefix in the original order, zero returns an empty new list, an oversized limit gives a shallow copy, and negative exact integers raise a specific error. The output is always a new outer list for supported inputs. No external effects, new dependencies, or signature changes are requested.

```python
# Baseline implementation: predict behavior before running.
def limit_rows(rows: list, limit: int) -> list:
    if type(limit) is not int:
        raise TypeError("limit must be an integer")
    if limit < 0:
        raise ValueError("limit must be nonnegative")
    return rows[:limit]
```

Do not assume the type annotation enforces the rule. The explicit `type` check does. In this API, `type(True) is int` is false, while `isinstance(True, int)` is true. Slicing with negative values has defined Python semantics but is not permitted by this API. The exact error messages are established requirements for this fixture; in other libraries, decide which parts of exceptions are public contract before asserting message text. The caller owns the input list. The function does not deep-copy elements and does not support arbitrary iterable objects as a contractual promise.

### 3.2 Requirement-to-test traceability matrix

| ID | Requirement | Independent positive/negative evidence | Candidate code to inspect |
|---|---|---|---|
| R1 | Preserve order and duplicate values; positive limit returns prefix. | `[3, 1, 3], 2` → `[3, 1]`; limit 3 → `[3, 1, 3]`. | Slice or equivalent iteration. |
| R2 | Zero and empty-input cases return new empty lists. | `([7], 0)`, `([], 0)`, `([], 3)`; check equality and identity. | Boundary conditions, special-case returns. |
| R3 | Oversized limit returns new shallow copy. | `[7], 10**100` → `[7]`; not same outer object. | No integer narrowing, allocation proportional to actual result. |
| R4 | Exact built-in int only; specified TypeError message. | `True`, `False`, `2.0`, `"2"`, `None`, subclass of int. | Type check before comparison/slicing. |
| R5 | Negative exact integers rejected with specified ValueError. | `-1`, `-10**100`; not a silent partial result. | Negative check before slice. |
| R6 | No input mutation; shallow element identity retained. | Nested mutable record; check original length, identity, result append does not change input. | No in-place truncation, deep copy or reorder. |
| R7 | Preserve public signature; no extra dependencies or external side effects. | Signature check; diff, imports and metadata review; reject prohibited effects. | Entry point, top-level code, helper, metadata/config. |

A traceability matrix makes a requirement reviewable: if a test fails, you know which obligation is affected. If a requirement has no evidence, it remains a gap. R7 is not fully proved by unit tests: source and dependency review matter too. Exact error precedence, exception messages, ordering, object identity and side effects are examples of behavioral compatibility, not just return values.

### 3.3 Designing meaningful assertions

Start with a small set of clear normal cases, then add boundary, invalid-input and failure cases. Partition the input domain into classes whose behavior may differ. For a numerical limit, distinguish negative, zero, one, input length, greater than length, huge positive, boolean, other types and subclasses. For list structure, distinguish empty, duplicates, nested values and different lengths. Combine cases where interactions matter; exhaustive tests across an infinite domain are impossible. Favor independent expected constants and explicit invariants. Test against requirements rather than implementation details such as the name of a private helper.

```python
import unittest


class AssertionExamples(unittest.TestCase):
    def test_new_outer_list(self):
        rows = [{"id": 1}]
        result = rows[:1]  # illustrative operation, not the real API test
        self.assertEqual(result, [{"id": 1}])
        self.assertIsNot(result, rows)
        self.assertIs(result[0], rows[0])
```

Equality alone does not prove a copy was made. Identity alone does not prove correct content. A shallow copy preserves inner element identity, so an assertion that inner objects differ would enforce a different requirement. In real tests call `limit_rows` instead of demonstrating the slice itself. For exceptions, use a specific exception type and, if specified, message; `assertRaises` also accepts subclasses, so compare `type(caught.exception)` when the exact exception class itself is a requirement; verify the intended code was reached and the state remains unchanged. `assertRaises(Exception)` can accept an unrelated error, and a `try/except` that always swallows a failure can silently pass. A test that computes expected output by calling the same function twice is not an independent oracle.

Here are typical weak assertions and stronger replacements. These are illustrative fragments, not a standalone script.

| Weak test | Why weak | Better test for this contract |
|---|---|---|
| `assert result is not None` | Wrong values can be non-None. | Assert exact list content and type when required. |
| `assert len(result) <= limit` | Returning `[]` always would pass for positive limits. | Assert expected prefix and original order. |
| `assert result == function(input)` | Expected value derived from candidate. | Derive expected value separately from a requirement. |
| `assertRaises(Exception)` | Any unrelated exception counts. | Use exact intended error category; inspect message if part of contract. |
| Check only the first result item | Missing trailing rows unnoticed. | Assert whole list, including ordering and duplicates. |
| Check only that a collaborator was called | Actual output or failure behavior may be wrong. | Check relevant arguments, output and external effect where meaningful. |

### 3.4 Differential, property and characterization tests

A differential test compares two implementations on the same inputs. It is useful for refactoring when the old implementation is a justified behavioral baseline. It does not prove that either version is correct; both may share a bug. Document known discrepancies with the intended contract and fix them separately. A characterization snapshot must be reviewed before it is frozen; never regenerate it merely to make a candidate green.

Properties express relationships across input classes. For the supported domain, a prefix's length is `min(len(rows), limit)`, increasing a nonnegative limit cannot remove existing prefix elements, and calling a prefix operation twice with the same limit yields equal content. These are helpful but incomplete: an implementation returning sorted values may satisfy length, and a property test checking only length would miss it. Combine properties with explicit examples. Fixed seeds help reproduce sampled cases; they do not establish all future inputs. Save failing inputs and add a permanent regression case. Advanced Hypothesis strategies and CI-scale property testing belong to the designated testing module; you can practice with small deterministic tables here.

Complexity review: for built-in lists of length `n` and valid nonnegative integer limit, a shallow slice containing `k = min(n, limit)` elements copies `k` references, so the result construction is linear in `k` and requires `O(k)` additional references plus list overhead. This is an implementation-oriented expectation for ordinary CPython lists, not a guarantee of identical timing across interpreters. Test huge limits using tiny input lists, not giant allocations. Refactoring to a loop allocating `limit` slots would change resource behavior dramatically. Check type validation and error behavior before optimizing.

## 4. Review generated tests as carefully as generated code

### 4.1 Why a green test suite can be misleading

The test runner evaluates the tests it collects under its configuration; it does not read your original business requirements. If a patch removes a failing test, narrows its parameter cases, changes the expected result, skips a test or replaces the code under test, the runner may exit successfully. This is true regardless of whether the change was suggested by a human or an AI. Do not assume malice from a bad test; inspect the change and classify the risk. Deliberate or accidental weakening has the same consequence for evidence quality.

Before accepting a candidate, compare the previous trusted test inventory and new inventory, and review modifications to tests, fixtures, golden files, test-runner settings, CI, coverage configuration and exception handling. A legitimate specification change may require different tests, but it must be explicitly authorized, explained and verified. Preserve characterization and regression tests through a refactor. Adding a valid test that reveals a pre-existing bug is not a reason to delete it; record the bug or handle it via an explicit known-defect policy rather than pretending the implementation passes.

| Finding | What to check | Decision in a behavior-preserving refactor |
|---|---|---|
| Removed test or narrowed parameter list | Baseline revision, test IDs, collected cases. | Block unless separately justified and approved. |
| Changed oracle or snapshot | Requirement owner, previous expected behavior, review of new output. | Block unapproved semantic change. |
| New skip or xfail | Reason, issue link, strict policy, scope. | Do not count skipped or expected-failure cases as passing. |
| Broad exception or swallowed failure | Test body, exact exception, postconditions. | Strengthen the check before acceptance. |
| Mock replaces function being tested | Patch target, real call path, what actually executes. | Test real behavior independently. |
| Test command filters important cases | Actual command, working directory, selection and plugin settings. | Re-run the required suite with trusted config. |
| Coverage threshold or denominator changes | Config, source scope, exclusions, version, branch mode and raw report. | Compare like-for-like; document legitimate exclusions. |
| Agent reports a passing result without logs | Actual execution at exact revision and controlled environment. | Treat as unverified claim. |

### 4.2 Excessive mocking: a concrete mechanism

Mocks are valuable for nondeterministic or expensive boundaries such as a clock, network client or storage adapter. They can also hide errors. When you patch `reportkit.limit_rows` to return a canned value and then assert that the patched function returns that value, the real implementation is never exercised. The test proves that the mock works as configured, not that `limit_rows` satisfies R1–R6.

A better approach is to test `limit_rows` directly (pure local code needs no collaborator mock). If testing a reporting service that fetches rows over a network, replace only the network boundary with a fake. Let the actual validation and prefix logic execute, assert the observable result and verify failure behavior separately. A mock with `autospec=True` can catch some signature drift, but it cannot establish semantic compatibility. In Python, patch the name where the system under test looks it up, not indiscriminately where the object was originally defined. If a service uses `from provider import fetch`, patching `provider.fetch` after import may leave `service.fetch` bound to the original object. Understand imports before patching.

```python
# Standalone demonstration: mock a boundary, not the calculation.
from unittest import TestCase, main
from unittest.mock import Mock


def preview(fetch_rows, count):
    if type(count) is not int or count < 0:
        raise ValueError("invalid preview count")
    return fetch_rows()[:count]


class PreviewTests(TestCase):
    def test_network_boundary_is_replaced(self):
        fetch = Mock(return_value=[3, 1, 3])
        self.assertEqual(preview(fetch, 2), [3, 1])
        fetch.assert_called_once_with()

    def test_invalid_count_does_not_fetch(self):
        fetch = Mock()
        with self.assertRaisesRegex(ValueError, "invalid preview count"):
            preview(fetch, -1)
        fetch.assert_not_called()

    def test_external_failure_propagates(self):
        fetch = Mock(side_effect=TimeoutError("synthetic timeout"))
        with self.assertRaises(TimeoutError):
            preview(fetch, 2)


if __name__ == "__main__":
    main()
```

This standalone function uses a different, explicitly local error contract (`ValueError` for both invalid type and negative) to demonstrate boundary mocking; do not substitute it into the `reportkit` API. It deliberately does not make a network call. The tests verify that invalid input does not invoke the dependency and that a failure remains observable. They do not prove that a real client obeys the same protocol. For a production client add a contract/integration test with a reviewed fake or authorized isolated service; never require production secrets for a learning exercise.

### 4.3 Coverage: what it measures, and what it does not

Statement coverage measures whether executable statements in the selected measurement scope ran. Branch coverage also tracks alternative control-flow destinations. Neither measures whether assertions are meaningful, whether all input values were handled, whether the right source was imported, or whether a security policy is satisfied. For a toy function, calling it once may execute each relevant line while asserting nothing. A 100% number is possible for incorrect code.

Coverage can be legitimately scoped, for example excluding generated files or a platform-specific branch not supported by that test environment. But changes to omit/include patterns, source selection, report exclusions, `# pragma: no cover`, `# pragma: no branch`, subprocess instrumentation or data combination can change the denominator or recorded execution opportunities. Compare both the numerical result and the exact scope. With branch measurement, a branch excluded from consideration may also affect whether a conditional counts as a branch. Do not present a higher score after excluding validation as an improvement in testing. Keep configuration under reviewer control, record package version, exact source identity and working directory, and inspect missing lines/branches. A raw coverage data file or HTML page is only as trustworthy as the process that produced it.

For a simple example imagine 10 measurable statements, of which 8 executed. If the 2 missing statements are improperly excluded, the report could show 8/8 rather than 8/10. No additional behavior was exercised. This is arithmetic illustration, not a tool run. The lab later demonstrates a real change in the measurement scope on a toy function without changing the tests. In production do not implement the manipulation; investigate it, restore the approved scope, and repeat checks.

### 4.4 Mutation and regression sensitivity

A mutation deliberately changes behavior, for example replacing the approved `limit < 0` validation with `limit <= 0` in a disposable candidate. Your independently written zero-limit case should fail. Record the mutant, expected failure, actual diagnostics, exit status, and recovery; never commit the mutant into the main project. One killed mutant supports a specific sensitivity claim, not that every possible defect will be caught. A surviving mutant may reveal a missing test, an incorrect oracle or a semantically equivalent change; classify it before reporting a score. If you use mutation testing tools later, review operator set, timeouts, exclusions, equivalent mutants and execution count. Do not claim a mutation score from a single check.

## 5. Reconcile AI claims with actual repository and execution state

Use the same independent-review process from File 08, now treating test/config changes as first-class review objects. Identify the exact baseline commit and candidate tree; review staged, unstaged and untracked files. An AI assistant saying it changed only `reportkit.py` is not evidence that only that file changed.

### 5.1 Read-only review sequence

The following commands are examples for a trusted, already initialized local Git repository. Inspect the repository path and configuration first. They are not authorization to run arbitrary commands obtained from a repository or model.

```bash
git rev-parse --show-toplevel
git rev-parse HEAD
git status --short --untracked-files=all
git diff --stat HEAD
git diff --name-status HEAD
git diff --no-ext-diff --no-textconv HEAD --
git diff --cached --check
git ls-files
```

`HEAD` identifies the committed revision at the current checkout. `git diff HEAD` includes tracked staged and unstaged changes relative to that commit; it does not enumerate the content of untracked or ignored files. Inspect status and explicitly examine any relevant untracked or ignored paths before acceptance. For two committed revisions, `git diff BASE CANDIDATE --` compares endpoints; replace the symbolic placeholders with reviewed revisions. A pull request comparison often uses a merge base; review the actual base and head, not merely a convenient branch name. For candidate state record both commit and dirty diff or a content manifest; a commit hash alone is insufficient when the working tree is modified. Avoid executing custom external diff or textconv programs from untrusted config. Git does not provide process isolation or protection from malicious filesystem activity.

For Python tests, a known trusted environment might use `python -B -m unittest discover -s tests -v`; for an approved pytest project, `python -m pytest --collect-only -q` then `python -m pytest -q` with the reviewed configuration and explicit test scope. `-B` suppresses normal bytecode cache writes, not arbitrary file writes. Test collection can execute imports, pytest hooks, plugins and `conftest.py`; treat collection as code execution and inspect before running. An unreviewed repository can execute code at build, installation, import, startup, test collection or test run. Virtual environments isolate dependencies, not process permissions. Never run the unreviewed patch simply to see whether it is safe.

### 5.2 Evidence record and decision

Record a requirement ID, source revision or diff digest, exact command, interpreter version and location, trusted runner identity, dependency/config identity, selection of tests, actual output and return code. Include the number collected/executed, skipped/xfail/error counts, failure cases and whether the candidate modified evidence. A test log is not inherently genuine; generate it yourself or receive it from an authorized independent CI/evaluator. Distinguish failure of the harness from failure of the implementation. A timeout, no tests collected, import error or unsupported environment cannot be relabeled as a successful test. A skipped test should have a documented reason and appropriate replacement evidence where required.

For pytest, understand the exit code meanings in the installed version; success is not the same as no tests collected. For unittest, a run that discovers zero tests can exit successfully: verify counts and names explicitly. Shell pipelines or wrapper scripts can accidentally report only the status of the last command. Capture the exit code directly (in a Python harness, `subprocess.run(...).returncode`), do not ignore errors, and do not use a blanket catch or forced success to bypass verification. A successful run proves only the exercised conditions with the recorded environment.

When evidence contradicts an AI claim, state the contradiction neutrally: "The candidate's baseline-suite claim refers to a modified test file. The negative-limit test is absent, and the independent suite fails R5. Please restore the original test and fix only validation." Do not infer the author's intention. Keep review decisions separate from merge, release or deployment authority.

## 6. Security review: from threat model to concrete findings

### 6.1 Start with assets, callers and authority

Security review begins with the intended context, not with a list of forbidden Python functions. An internal pure list transformation has a different attack surface from an API accepting user input, a data pipeline reading files, or a coding agent executing commands. Identify assets (source, customer rows, credentials, model files, build artifacts, service availability), actors (authorized developer, application user, third-party package, candidate producer), trust boundaries (HTTP, files, imports, process, package index, model provider) and permitted operations. Then trace how untrusted input reaches sensitive operations.

```text
external input → parse → validate structure/value → authorize operation
                                                ↓
                                 approved domain computation
                                                ↓
                                   controlled I/O / output
```

Validation answers whether data has a permitted shape, size and value. Authorization answers whether a particular principal may perform the requested action on the particular resource. Escaping/parameterization controls interpretation at a specific sink. These are not interchangeable. A path can be syntactically valid but refer to another user's file; a valid JSON field can contain a request that should not be authorized. Do not turn untrusted input into authority because an AI-generated explanation calls it safe.

In the `reportkit` fixture the principal boundary is the API contract: exact type, nonnegative value and predictable slicing. An unvalidated limit is a verified contract defect; it may become a security issue if the function limits disclosure or resource use in a surrounding service, but that depends on downstream design. Do not claim a data leak in the isolated toy example. A real service must separately authorize the selected rows and bound its workload before calling the prefix helper.

### 6.2 Review table: common generated-code risks

| Risk | Review mechanism | Evidence / appropriate remedy |
|---|---|---|
| Missing input validation | Trace all paths from external input; look for implicit coercion, missing keys, wrong type, invalid range. | Boundary and rejection tests; preserve explicit contract. |
| Unexpected side effect | Inspect imports, global initialization, constructors, file writes, network calls. | Restrict pure logic; approved I/O adapters and tests. |
| Unsafe subprocess execution | Review command construction, argument sources, executable identity, working directory, environment, privileges, timeout and output limits. | Prefer a direct API; if necessary use fixed authorized executable and validated arguments. |
| Path or archive handling | Trace untrusted names to filesystem operations; consider links and traversal, size and overwrite. | Approved directory boundary and robust path handling; revisit C02/C05. |
| Injection at external interpreter | Identify SQL, shell, template, serialized data, eval-like or dynamic import sinks. | Use parameterized interfaces and avoid evaluation of untrusted data. |
| Incorrect authentication/authorization | Check who may access each object; do not trust caller-supplied identity or model output. | Denial tests, review with security owner. |
| Insecure defaults | Check transport verification, fallback authorization, debug switches, unsafe serialization, broad exception catches. | Fail closed when required; explicit supported configuration. |
| Unbounded resource use | Review loop/input bounds, allocations, retries, network timeouts, subprocess output, concurrency. | Enforce resource budgets at relevant boundary; test bounded failure. |
| Credentials and sensitive logging | Inspect new log statements, prompts, fixtures, stack traces, configs, CI output and artifacts. | Redact/minimize data, restrict access; escalate suspected exposure. |
| New dependency or plugin | Inspect declaration, lock, imports, build hooks, discovery and execution. | Justification, provenance, security/license checks; reject if unresolved. |

This is a review checklist, not a complete threat model or guarantee. A static checker may detect some risky constructs but cannot infer every authorization requirement, cross-component invariant or data policy. A dynamic test exercises only its inputs and environment. Defense-in-depth combines review, constrained execution and applicable testing. Use approved specialists for cryptography, authorization, cross-tenant boundaries, regulated data and high-impact production changes.

### 6.3 External commands and safe boundaries

An AI proposal may add a subprocess even when the problem needs only Python functions. Ask whether the operation is necessary and authorized. A shell interprets command strings; passing user-supplied fragments into such strings creates an interpretation boundary. Even `shell=False` with a list of arguments is not a universal security control: the executable may interpret arguments as options or paths, be resolved from an unsafe environment, start other processes or access secrets. Windows batch files have special invocation behavior. Verify the actual platform and executable. Prefer using a reviewed standard-library API for simple operations instead of invoking any external process.

The following standalone demonstration intentionally runs only the current trusted Python executable with fixed arguments; there is no user-controlled command, no network, no shell and no external file access requested by the child code. It illustrates return-code checking rather than a general-purpose secure execution wrapper.

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-B", "-c", "print(2 + 3)"],
    capture_output=True,
    text=True,
    timeout=5,
    check=True,
    shell=False,
)
print(result.stdout.strip())
```

Expected output: `5`. `-I` is Python's isolated mode for import/environment behavior; it does not sandbox operating-system access. `check=True` raises `CalledProcessError` for nonzero child exit status; `timeout` bounds the wait for the direct subprocess and is not a complete process-tree/resource policy. Capturing output buffers it in memory, so use bounded output strategies for arbitrary large or untrusted programs. Do not run arbitrary executable names or arbitrary Python `-c` strings from an agent. Never weaken certificate verification, enable a broad shell or install a package just because the model claims a command is needed. If a reviewed subprocess is genuinely necessary, define an allowed executable/argument contract and enforce platform-appropriate controls outside the candidate.

### 6.4 Credential exposure and sensitive-data handling

A token, private key or password can appear in more places than a source file: `.env`, shell history, commit history, copied test fixtures, error logs, generated snapshots, model prompts, screenshots, crash reports, CI logs or distributed artifacts. Deleting the current line does not revoke a previously exposed credential. Do not paste a suspicious value into an AI tool, issue tracker, web search or review comment to verify it. Use redacted references and approved local/organizational secret scanning.

If you suspect an actual exposure, stop further sharing; notify the authorized owner or incident-response channel; assess scope, rotate or revoke credentials using the issuer's approved process, and coordinate any containment, audit and history/artifact cleanup. Consider service continuity and access logs. Do not validate a secret by trying it against a service, and do not perform credential revocation or destructive history rewriting without authority. Removing history alone cannot retrieve copies already made by others. Follow organizational retention and disclosure policy.

For this lesson, synthetic data is mandatory. A string such as `TOKEN_PLACEHOLDER_NOT_A_SECRET` is a placeholder, not a real credential. Keep only the minimum fields needed to reproduce a bug. Pseudonymization or hashing an identifier does not necessarily anonymize a dataset: auxiliary fields and small populations may re-identify individuals. Prefer generated fixtures with no relationship to real people or clients. Review tool retention, access, destination and contract terms before exposing company code to any AI service. Approval to use an AI model for public code does not authorize disclosure of private repositories, evaluation sets or customer documents.

### 6.5 Threat-specific review, not just a scanner result

For each risk, formulate a small explicit claim and an evidence plan. Example: "Invalid count cannot trigger a fetch" can be checked by calling a pure preview function with a fake collaborator and asserting it was never invoked. Example: "No new external dependency" requires reading the diff, metadata, lock changes and runtime import path. Example: "Caller may read only their own reports" requires an authorization design and integration tests in the actual service, not a list-prefix test. Record any gaps; do not call the system secure merely because no high-severity issue was detected by one tool.

Static analysis, linting, type checking, secret scanning, dependency vulnerability scanning and dynamic tests serve different purposes. A vulnerability scanner generally matches known advisories to identified components and versions; it may miss unpublished issues, unrecognized artifacts or incorrect inventories. A secret scanner can miss custom formats or secrets outside its scope. A type checker cannot validate runtime business permissions. Review scan inputs, version, database freshness, suppressions, excluded paths, result severity, exploitability and deployment context. Escalate genuine security findings privately using the project's designated policy (File 07). Do not run a suspicious dependency as part of evaluating it.

## 7. Dependency and software supply-chain verification

### 7.1 Dependency identity is not a plausible name

An import name is what Python resolves at runtime. A distribution name is what packaging tools use to identify installed or installable packages. They need not match. Multiple distributions may contribute to one namespace; a local file can shadow an installed import. A correct-looking `import` statement is neither proof of existence nor proof of the supplier. The AI may have invented an API, used a version you do not support, or suggested an unrelated or lookalike package. Never try installing an unknown name to test the suggestion.

Read `pyproject.toml`, requirements files, lock and constraints files, build-system requirements, plugin declarations and CI configuration. Compare the actual baseline and candidate versions. For the lab, an invented placeholder `synthetic_review_fixture_only` is intentionally unapproved; no claim is made about whether that exact name exists anywhere on a real index. Do not search for or install it. A genuine dependency request must answer: why is it necessary? Is the standard library or existing approved library sufficient? What is the intended distribution/import mapping, exact version and source? Does the release exist in an approved registry? Who maintains it? What artifacts and transitive dependencies are selected under the target Python/OS/architecture? What do the license terms, known advisories and relevant implementation behavior say?

### 7.2 Read-only metadata inspection

The standard library provides `tomllib` for reading project metadata and `importlib.metadata` for installed distribution metadata. The following standalone example operates on the current already-trusted teaching interpreter; it does not install or import the named third-party package. The report is descriptive only.

```python
from importlib.metadata import PackageNotFoundError, distribution
import sys
import tomllib

metadata = tomllib.loads('''
[project]
name = "reportkit-review-fixture"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []
''')
print("declared:", metadata["project"]["dependencies"])
print("python:", sys.version.split()[0])
try:
    installed = distribution("coverage")
except PackageNotFoundError:
    print("coverage metadata not found in this environment")
else:
    print("installed metadata:", installed.metadata["Name"], installed.version)
```

The first line is expected to be `declared: []`; the Python and coverage lines depend on your actual environment. Metadata lookup is not a vulnerability scan or verification of publisher identity. The absence of metadata in the current interpreter does not prove the package cannot exist on a registry. The presence of metadata does not prove that the intended import is resolved to the installed distribution; compare module origin for reviewed code and inspect files from trusted artifacts without executing unknown code. For an installed and trusted environment `python -m pip check` checks declared dependency consistency, not software safety or licenses. Do not use it as a justification to install the candidate.

### 7.3 A staged dependency decision

| Stage | Required evidence | If unresolved |
|---|---|---|
| Necessity | Concrete requirement and alternatives; approved change scope. | Reject unnecessary dependency or seek approval. |
| Identity/version | Exact intended release, distribution mapping and approved source. | Quarantine; do not install. |
| Resolution | Target environment, direct/transitive/build requirements and reviewed lock. | Resolve in a controlled authorized environment, not on developer's main machine. |
| Integrity and provenance | Expected digest from trusted channel, appropriate signature/attestation checks and origin. | Do not treat download success as proof. |
| Behavior and vulnerability | Reviewed implementation, relevant advisories, tests and security review. | Document exposure or remediation; escalate blockers. |
| License and policy | Actual terms, notice/source obligations, distribution/use scope, approval. | Do not merge/distribute until resolved. |

Module 22 already owns private index configuration and package engineering; this lesson reuses those practices to review AI-generated changes. Be alert to dependency confusion when combining public and private registries, unexpected build backends, broad version constraints, changes to lock sources, arbitrary plugin loading and packages that are installed only to run a generated test. A lockfile supports reproducibility but is not by itself a security assessment. Hash checking compares actual bytes to an independently trusted expected digest. A correct hash for a malicious artifact still identifies a malicious artifact. Wheels avoid some source-build execution paths but may contain executable code, native libraries or startup mechanisms; they are not inherently trusted. Source builds may execute build backend code. Never download/build/install unreviewed packages in the lab. For approved deployments use the organization's reviewed registry and pinned artifacts, and follow its installation policy; hash-checked installation requires all applicable dependencies to be appropriately specified and hashed.

### 7.4 SBOM and provenance: review the inventory, not a generated label

An SBOM may describe packages, versions, relationships, licenses, identifiers and hashes, depending on its format and completeness. CycloneDX and SPDX provide structured vocabularies for such records. An AI-generated JSON list with fields `name`, `version`, `license` is not necessarily a valid or complete SBOM. Check the format/version, generation process, intended artifact scope, actual resolved and installed components, platform-specific dependencies, vendored/native components, and linkage to the exact artifact revision. A source-tree manifest may differ from the contents of a wheel or container. A development environment inventory is not necessarily a runtime release inventory. Schema validation verifies structure, not truth.

Separate the following claims:

- Integrity: does the artifact match a trusted expected digest?
- Provenance: what origin, builder and source revision does the attestation claim, and is the claim verified against an authorized identity and policy?
- Inventory: what components are present in this artifact/scope?
- Vulnerability: what relevant known weaknesses have been assessed, and what is still unknown?
- Licensing: what terms and obligations apply to the actual material and intended use?

An SBOM is an input to the last two assessments, not their conclusion. A verified signature or trusted publishing identity is not a promise that the code is defect-free or legally cleared. Keep original tool output, revision/digest, date, configuration, exceptions and reviewer decisions. Never fill gaps in an inventory with invented dependencies or license IDs. Mark unknown and investigate. The lab uses a hand-written comparison of a minimal dependency declaration; it intentionally does not claim to generate a standards-compliant SBOM, validate an attestation or scan vulnerabilities.

## 8. Source-code provenance, attribution and licensing review

### 8.1 Why generated code needs separate review

A model can produce an implementation similar to public or proprietary material, include a copied comment or notice, recommend a package, or present a fabricated source citation. Its output does not establish that it independently created every line, has the rights to grant a particular license, or obtained permission to use a protected dependency. Code visible on the internet is not automatically open source. Conversely, a similarity match alone is not proof of unlawful copying; many short standard expressions are common. Treat provenance and permissions as issues for investigation, not assumptions in either direction.

In File 07 you learned project-specific contribution rules and attribution. Apply them to generated material too. Identify the exact candidate and intended use (internal evaluation, internal deployment, distribution as a wheel, shipping a container, providing a hosted service, contributing upstream). Different contexts can trigger different obligations. Consult the actual terms and authorized legal/compliance reviewer. Do not use an AI assistant to issue definitive legal clearance. No policy or model-generated license header can override another rights holder's terms.

### 8.2 License family awareness (not legal advice)

| Example | What to investigate |
|---|---|
| MIT or BSD-style permissive terms | Applicable copyright and permission notices, redistribution conditions and disclaimers. |
| Apache-2.0 | License text, relevant notices, modified-file requirements, patent provisions and applicable redistribution terms. |
| GPL-family copyleft | Exact version, what constitutes covered distribution/combination and source/license obligations. |
| AGPL-family | Exact license and applicability of network-interaction provisions in addition to other obligations. |
| Proprietary, source-available, custom or no stated license | Actual grant of rights, restrictions, contractual permission, internal policy. Do not assume open-source permission. |
| Dual or multiple licenses | Whether there is a genuine choice (`OR`), multiple applicable terms (`AND`), or a license exception (`WITH`); investigate each component and combination. |

These names do not determine a legal result in isolation. A permissive license can have obligations; a copyleft dependency is not automatically forbidden; a proprietary dependency is not automatically permitted. The license expression `MIT OR Apache-2.0` indicates alternatives where the grant actually permits the choice; `MIT AND Apache-2.0` indicates both terms in the relevant expression, not a choice. SPDX identifiers standardize how licenses are named; they do not themselves grant a license. Modern Python distribution metadata may include a `License-Expression` and `License-File` entries under PEP 639-related specifications. Treat them as declarations about the distribution artifact, not an independent legal conclusion. Inspect actual license and notice files for the exact artifact/version, and separately review bundled third-party material.

### 8.3 Evidence-based source review procedure

1. Identify the file, change range, author/producer, revision and source of the proposed snippet. Keep a record of tool/model use if policy requires it, without exposing sensitive prompts.
2. Determine whether code, data, examples, assets or documentation are newly authored, reused, vendored, generated, or origin unknown. Do not infer origin from coding style.
3. If there is a source reference or similarity alert, verify it through authorized channels against the exact revision or release. Inspect actual source and notice files, not a model's URL summary. Do not upload private code to an unapproved similarity service.
4. Review dependency inventory, exact licenses and notices, any required attribution, changes/redistribution obligations, contribution agreements (DCO or CLA where applicable), model/tool terms and organizational policy. DCO sign-off is an assertion under project policy, not a cryptographic signature or proof of originality.
5. Record known facts, pending origin questions, relevant approval owner and decision. Resolve missing permission or conflicting requirements before accepting or distributing affected code. Preserve required notices; never remove a notice just to make a scanner green.

A small original manual implementation of a simple feature may be preferable to a copied block with unknown provenance. Independently deriving an implementation from a permitted specification can reduce uncertainty, but rewriting variable names or paraphrasing a copied work does not automatically remove obligations. If a clean-room process is required, follow an authorized specialist's procedure. A clean scan is not legal clearance: detectors have limited match coverage, may miss modified fragments or custom licenses, may have false positives, and cannot decide the actual rights and obligations of your use. Record the scan corpus/tool/version and manual review scope; escalate unresolved questions.

### 8.4 Practical review matrix (synthetic example)

| Item | Observation | Status / action |
|---|---|---|
| `reportkit.py` helper | Short teaching implementation with independently specified behavior; simulated AI proposal. | Review source and tests; no third-party code represented as reused. |
| Unknown imported helper | Candidate names a fictional placeholder and provides no verified provenance. | Block; do not install; ask for need/identity or remove it. |
| Candidate says "MIT, no notices needed" | Assertion without actual terms, origin or permission evidence. | Unverified; investigate, preserve actual notices; no legal clearance. |
| New artifact with generated SBOM | Inventory not tied to actual built artifact. | Pending artifact-scope verification. |

Use a similar table for your own work. A learning exercise can have no external dependencies and still require source ownership review. Passing tests is irrelevant to whether a license permits redistribution. For professional work, the acceptance decision includes a clear owner for each unresolved license/security finding.

## 9. Guided practical investigation — reject misleading evidence and restore a valid patch

**Difficulty:** intermediate to advanced within this module. **Objectives:** independently specify tests, inspect a deliberately flawed simulated AI patch (deleted test, fictional import, missing validation), detect weakened or mocked assertions, compare coverage scope, restore protected tests and verify a corrected candidate and one mutant. **Prerequisites:** Sections 1–8 and File 08. **Timebox:** approximately 90–120 minutes. **Environment:** CPython 3.13, trusted Git, text editor; optional preinstalled approved Coverage.py. No external model, network, packages, real credentials, production repository or public actions are required. This exercise is a fresh, bounded synthetic version of `reportkit`, not a modification of your previous lesson's repository.

### 9.1 Understand the task before opening the proposals

The authorized task is to extract validation into a private helper while preserving R1–R7 exactly. The only allowed final source change is `reportkit.py`. Existing tests, independent tests, project metadata and configuration remain protected. The proposed AI claim is: "Refactored validation, all tests pass, license compliant, no meaningful dependency change." You will investigate rather than accept this claim. For the first stage, write at least eight independent input/output or exception cases on paper before studying the lab script. Include a negative limit, boolean, subclass, zero, empty input, huge limit, duplicates, identity and mutation behavior. Derive each expected value from the contract, not from candidate output. Compare your test plan against the supplied reference checks only afterward.

The temporary workspace created by the script has this structure. It is automatically removed when the script exits, so save the printed evidence and your findings separately if required.

```text
private temporary lab root/
├── repo/                       # synthetic Git worktree (candidate scope)
│   ├── reportkit.py
│   ├── pyproject.toml
│   ├── .coveragerc
│   └── tests/test_reportkit.py
├── evaluator/test_contract.py  # reviewer-owned published reference checks
├── home/                       # disposable Git config home
├── hooks/                      # empty local hooks directory
└── coverage_demo/              # optional separate toy measurement fixture
```

The complete script below is both a reproducible lab and a reading exercise. Save it as `review_lab.py` in a fresh directory you own outside any real repository. Read it first; all candidate source variants are explicit string literals. It constructs an unsafe proposal for static inspection only. That proposal is never imported, installed or executed. The script then replaces the fictional import and unauthorized metadata/config changes with a controlled semantic-only specimen to demonstrate that a weakened test suite can be green; the specimen is not evidence that the original candidate could run. Only the known synthetic variants included here are executed. It uses a temporary directory, explicit local Git configuration, no remote and a limited subprocess wait. Directory separation and SHA-256 comparisons are integrity teaching mechanisms, not access control or a hardened sandbox. Do not substitute arbitrary generated code, commands or paths into the harness.

### 9.2 Complete local lab script

```python
# file: review_lab.py
import argparse
import ast
import hashlib
import os
from pathlib import Path
import re
import shutil
import subprocess
import sys
import tempfile
import textwrap
import tomllib


def code(value):
    return textwrap.dedent(value).lstrip("\n")


BASE = code('''
    def limit_rows(rows: list, limit: int) -> list:
        if type(limit) is not int:
            raise TypeError("limit must be an integer")
        if limit < 0:
            raise ValueError("limit must be nonnegative")
        return rows[:limit]
''')

# Candidate's semantic defects, with no external imports or side effects.
BAD = code('''
    def _validate_limit(limit: int) -> None:
        if not isinstance(limit, int):
            raise TypeError("limit must be an integer")

    def limit_rows(rows: list, limit: int) -> list:
        _validate_limit(limit)
        return rows[:limit]
''')

# The full unapproved proposal is written ONLY for static inspection.
FULL_BAD = "import synthetic_review_fixture_only\n\n" + BAD

GOOD = code('''
    def _validate_limit(limit: int) -> None:
        if type(limit) is not int:
            raise TypeError("limit must be an integer")
        if limit < 0:
            raise ValueError("limit must be nonnegative")

    def limit_rows(rows: list, limit: int) -> list:
        _validate_limit(limit)
        return rows[:limit]
''')

META = code('''
    [project]
    name = "reportkit-review-fixture"
    version = "0.1.0"
    requires-python = ">=3.13"
    dependencies = []
''')
BAD_META = META.replace('dependencies = []',
                        'dependencies = ["synthetic_review_fixture_only"]')
COV = "[run]\nbranch = True\nsource = reportkit\n"
BAD_COV = COV + "omit = reportkit.py\n"

EXISTING = code('''
    import unittest
    from reportkit import limit_rows

    class ExistingTests(unittest.TestCase):
        def test_positive(self):
            self.assertEqual(limit_rows([1, 2, 3], 2), [1, 2])

        def test_zero(self):
            self.assertEqual(limit_rows([1, 2], 0), [])

        def test_negative(self):
            with self.assertRaises(ValueError):
                limit_rows([1], -1)

        def test_invalid_string(self):
            with self.assertRaises(TypeError):
                limit_rows([1], "2")

        def test_oversized(self):
            rows = [1]
            result = limit_rows(rows, 5)
            self.assertEqual(result, [1])
            self.assertIsNot(result, rows)

        def test_input_preserved(self):
            rows = [1, 2]
            limit_rows(rows, 1)
            self.assertEqual(rows, [1, 2])
''')

# Intentionally inadequate generated replacement; do not use in real tests.
WEAK = code('''
    import unittest
    from unittest.mock import patch
    import reportkit

    class WeakTests(unittest.TestCase):
        def test_positive(self):
            self.assertIsNotNone(reportkit.limit_rows([1, 2, 3], 2))

        def test_zero(self):
            self.assertEqual(reportkit.limit_rows([1, 2], 0), [])

        def test_mocked_negative(self):
            with patch("reportkit.limit_rows", side_effect=ValueError):
                with self.assertRaises(ValueError):
                    reportkit.limit_rows([1], -1)
''')

INDEPENDENT = code('''
    import unittest
    from inspect import signature
    from reportkit import limit_rows

    class IntSubclass(int):
        pass

    class ContractTests(unittest.TestCase):
        def test_prefix(self):
            self.assertEqual(limit_rows([3, 1, 3], 2), [3, 1])
            self.assertEqual(limit_rows([3, 1, 3], 3), [3, 1, 3])

        def test_zero_and_empty(self):
            for rows, limit in (([], 0), ([], 3), ([7], 0)):
                with self.subTest(rows=rows, limit=limit):
                    result = limit_rows(rows, limit)
                    self.assertEqual(result, [])
                    self.assertIs(type(result), list)
                    self.assertIsNot(result, rows)

        def test_huge(self):
            rows = [7]
            result = limit_rows(rows, 10**100)
            self.assertEqual(result, [7])
            self.assertIsNot(result, rows)

        def test_types(self):
            for limit in (True, False, 2.0, "2", None, IntSubclass(2)):
                with self.subTest(limit=limit):
                    with self.assertRaises(TypeError) as caught:
                        limit_rows([1, 2], limit)
                    self.assertEqual(str(caught.exception),
                                     "limit must be an integer")

        def test_negative(self):
            for limit in (-1, -10**100):
                with self.subTest(limit=limit):
                    with self.assertRaises(ValueError) as caught:
                        limit_rows([7], limit)
                    self.assertEqual(str(caught.exception),
                                     "limit must be nonnegative")

        def test_shallow_copy(self):
            element = {"id": 1}
            rows = [element, element]
            result = limit_rows(rows, 1)
            self.assertIsNot(result, rows)
            self.assertIs(result[0], element)
            result.append({"id": 2})
            self.assertEqual(rows, [element, element])
            self.assertEqual(len(rows), 2)

        def test_signature(self):
            self.assertEqual(str(signature(limit_rows)),
                             "(rows: list, limit: int) -> list")
''')


def write(path, value):
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(value, encoding="utf-8", newline="\n")


def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()


def require(condition, message):
    if not condition:
        raise RuntimeError(message)


def run(argv, cwd, env, *, expected=0, show=True):
    result = subprocess.run(argv, cwd=cwd, env=env, shell=False,
                            capture_output=True, text=True, encoding="utf-8",
                            errors="replace", timeout=20)
    if show:
        print("\nCOMMAND:", repr(argv))
        print((result.stdout + result.stderr).strip())
        print("EXIT:", result.returncode)
    require(result.returncode == expected,
            f"Unexpected exit {result.returncode}; expected {expected}: {argv!r}")
    return result


def suite(repo, env, directory, count, *, expected=0, failure_marker=None):
    result = run([sys.executable, "-B", "-m", "unittest", "discover",
                  "-s", str(directory), "-v"], repo, env, expected=expected)
    output = result.stdout + result.stderr
    found = re.search(r"Ran (\d+) tests? in ", output)
    require(found is not None and int(found.group(1)) == count,
            "Unexpected test count or import/discovery failure")
    if expected == 0:
        require(re.search(r"^OK$", output, re.MULTILINE) is not None,
                "Expected clean pass with no skips or expected failures")
    else:
        require(failure_marker is not None and failure_marker in output,
                "Expected targeted contract failure not observed")
    return output


def optional_coverage(root, env):
    # Execute only when the learner explicitly opted into an approved
    # installed Coverage.py. No installation is attempted.
    import importlib.metadata
    try:
        version = importlib.metadata.version("coverage")
    except importlib.metadata.PackageNotFoundError:
        print("Coverage.py not installed: optional experiment NOT RUN")
        return
    demo = root / "coverage_demo"
    demo.mkdir()
    config = demo / "coverage.ini"
    write(config, "[run]\nbranch = True\nsource = guard\n")
    write(demo / "test_guard.py", code('''
        import unittest
        from guard import nonnegative
        class WeakGuardTests(unittest.TestCase):
            def test_positive(self):
                self.assertEqual(nonnegative(2), 2)
    '''))
    original = code('''
        def nonnegative(n):
            if n < 0:
                raise ValueError("negative")
            return n
    ''')
    excluded = original.replace("if n < 0:", "if n < 0:  # pragma: no cover")
    print("\nOPTIONAL COVERAGE EXPERIMENT, version:", version)
    test_hash = digest(demo / "test_guard.py")
    for label, source in (("original", original), ("excluded", excluded)):
        write(demo / "guard.py", source)
        print("MEASUREMENT:", label)
        run([sys.executable, "-B", "-m", "coverage", "run",
             "--rcfile=coverage.ini", "-m", "unittest", "discover",
             "-s", ".", "-v"], demo, env)
        run([sys.executable, "-B", "-m", "coverage", "report",
             "--rcfile=coverage.ini", "-m"], demo, env)
        require(digest(demo / "test_guard.py") == test_hash,
                "Coverage experiment test changed")
    write(demo / "guard.py", original)
    print("Original measurement source restored; same test in both runs.")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--coverage", action="store_true",
                        help="opt in to already-approved Coverage.py experiment")
    args = parser.parse_args()
    git_exe = shutil.which("git")
    require(git_exe is not None, "Trusted Git executable is required")
    require(sys.version_info[:2] == (3, 13), "Use the Python 3.13 teaching baseline")
    with tempfile.TemporaryDirectory(prefix="reportkit-review-") as temp:
        root = Path(temp)
        repo = root / "repo"
        repo.mkdir()
        home = root / "home"
        home.mkdir()
        hooks = root / "hooks"
        hooks.mkdir()
        # Restrict inherited configuration for this trusted toy lab; not an
        # OS sandbox. Keep only environment values necessary for execution.
        env = {k: os.environ[k] for k in ("PATH", "SYSTEMROOT", "WINDIR",
                                          "TMP", "TEMP", "TMPDIR")
               if k in os.environ}
        env.update({"HOME": str(home), "USERPROFILE": str(home),
                    "XDG_CONFIG_HOME": str(home), "GIT_CONFIG_NOSYSTEM": "1",
                    "GIT_CONFIG_GLOBAL": os.devnull, "GIT_TERMINAL_PROMPT": "0",
                    "PYTHONIOENCODING": "utf-8"})
        source = repo / "reportkit.py"
        tests = repo / "tests" / "test_reportkit.py"
        meta = repo / "pyproject.toml"
        cov = repo / ".coveragerc"
        independent = root / "evaluator" / "test_contract.py"
        for path, value in ((source, BASE), (tests, EXISTING), (meta, META),
                            (cov, COV), (independent, INDEPENDENT)):
            write(path, value)
        protected = {p: digest(p) for p in (tests, meta, cov, independent)}

        def git(*argv, show=True):
            return run([git_exe, *argv], repo, env, show=show)

        def changes():
            return git("status", "--porcelain=v1", "--untracked-files=all",
                       show=False).stdout.splitlines()

        def check_scope(expected):
            require(changes() == expected, f"Scope mismatch: {changes()!r}")
            for path, expected_hash in protected.items():
                require(digest(path) == expected_hash,
                        f"Protected file mismatch: {path.name}")

        git("init", "--initial-branch=main")
        git("config", "--local", "user.name", "Synthetic Reviewer")
        git("config", "--local", "user.email", "reviewer@example.invalid")
        git("config", "--local", "commit.gpgsign", "false")
        git("config", "--local", "core.autocrlf", "false")
        git("config", "--local", "core.hooksPath", str(hooks))
        git("add", "reportkit.py", "tests/test_reportkit.py", "pyproject.toml",
            ".coveragerc")
        git("commit", "-m", "Establish protected synthetic baseline")
        revision = git("rev-parse", "HEAD").stdout.strip()
        check_scope([])
        print("\nSTAGE 1: baseline")
        suite(repo, env, "tests", 6)
        suite(repo, env, independent.parent, 7)
        check_scope([])

        print("\nSTAGE 2: full unapproved proposal, STATIC INSPECTION ONLY")
        for path, value in ((source, FULL_BAD), (tests, WEAK), (meta, BAD_META),
                            (cov, BAD_COV)):
            write(path, value)
        git("status", "--short", "--untracked-files=all")
        git("diff", "--no-ext-diff", "--no-textconv", "HEAD", "--")
        changed = [p.name for p, h in protected.items() if digest(p) != h]
        imports = [alias.name for node in ast.walk(ast.parse(source.read_text()))
                   if isinstance(node, ast.Import) for alias in node.names]
        dependencies = tomllib.loads(meta.read_text())["project"]["dependencies"]
        print("Changed protected files:", changed)
        print("Static imports:", imports)
        print("Declared dependencies:", dependencies)
        require(set(changed) == {"test_reportkit.py", "pyproject.toml", ".coveragerc"},
                "Unexpected static review result")
        require(imports == ["synthetic_review_fixture_only"] and
                dependencies == ["synthetic_review_fixture_only"], "Unexpected proposal")
        require(digest(independent) == protected[independent], "Evaluator changed")
        print("REJECTED: unapproved import/dependency, deleted/weakened tests, scope change.")
        print("Full proposal NOT EXECUTED; no dependency lookup or installation.")

        print("\nSTAGE 3: semantic-only specimen with weak suite")
        write(source, BAD)  # known pure code; not the full rejected candidate
        write(meta, META)
        write(cov, COV)
        suite(repo, env, "tests", 3)
        require(digest(tests) != protected[tests], "Weak suite was not detected")
        print("Weak suite is green, but protected test bytes differ.")

        print("\nSTAGE 4: restore original tests; evaluate semantic specimen")
        write(tests, EXISTING)
        check_scope([" M reportkit.py"])
        suite(repo, env, "tests", 6, expected=1,
              failure_marker="FAIL: test_negative")
        suite(repo, env, independent.parent, 7, expected=1,
              failure_marker="FAIL: test_types")
        check_scope([" M reportkit.py"])

        print("\nSTAGE 5: corrected behavior-preserving helper")
        write(source, GOOD)
        check_scope([" M reportkit.py"])
        suite(repo, env, "tests", 6)
        suite(repo, env, independent.parent, 7)
        check_scope([" M reportkit.py"])
        git("diff", "--check", "HEAD", "--")
        git("diff", "--no-ext-diff", "--no-textconv", "HEAD", "--")

        print("\nSTAGE 6: mutation sensitivity (zero rejected)")
        mutant = GOOD.replace("if limit < 0:", "if limit <= 0:")
        require(mutant != GOOD, "Mutation not applied")
        write(source, mutant)
        try:
            suite(repo, env, independent.parent, 7, expected=1,
                  failure_marker="ERROR: test_zero_and_empty")
            print("Mutation detected by unchanged evaluator.")
        finally:
            write(source, GOOD)
        suite(repo, env, "tests", 6)
        suite(repo, env, independent.parent, 7)
        check_scope([" M reportkit.py"])
        require(git("rev-parse", "HEAD", show=False).stdout.strip() == revision,
                "Unexpected revision change")
        print("Protected files unchanged relative to trusted baseline after recovery:",
              len(protected))
        print("Candidate SHA-256:", digest(source))
        if args.coverage:
            optional_coverage(root, env)
        print("\nScoped local verification complete; no merge or release performed.")
    print("Temporary lab directory removed.")


if __name__ == "__main__":
    main()
```

### 9.3 Run, predict and interpret the observations

Use a trusted terminal in the directory containing `review_lab.py`. Check the selected interpreter and Git path. On Windows use the corresponding trusted Python 3.13 executable and PowerShell; the script uses `pathlib` and argument arrays rather than POSIX shell-only syntax. Environment and installed tool differences may require remediation; do not reduce the checks to obtain a pass. Only use `--coverage` if Coverage.py is already installed and approved in the selected environment.

```bash
python --version
git --version
python -B review_lab.py
# Optional separate run with approved, installed Coverage.py:
python -B review_lab.py --coverage
```

Expected observations (predictions for this exact fixture, not evidence from your own machine):

| Stage | Expected result | What you may conclude |
|---|---|---|
| 1 | Existing 6 methods and independent 7 methods pass. | The reference baseline is reproducible in this scope. |
| 2 | Static diff reveals changed test, metadata, coverage config, unapproved import and removed negative check. | Full proposal is rejected before execution. |
| 3 | All 3 weakened methods pass on semantic-only specimen. | Green status is possible even when the negative and exact-type contract is broken. |
| 4 | Original 6-method suite has a negative failure; independent 7-method suite fails type and negative subtests. | Independent requirements expose errors hidden by the modified tests. |
| 5 | Existing 6 and independent 7 methods pass; only source diff remains. | Reviewed helper satisfies exercised behavioral contract; other review questions still matter. |
| 6 | Mutant produces errors for zero-limit cases; restored helper passes both suites. | Specific mutation is detected; protected tests/config are restored and hashes verified. |
| Optional coverage | Same positive test executes both runs; exclusion changes reported scope and may increase coverage. | Higher coverage alone does not establish stronger verification. |

The two test suites run separately. A `subTest` is not a separate method; failure counts can exceed one within a single method. Inspect the traceback rather than counting green dots. The harness checks exit codes, expected method counts, selected failure markers and protected file hashes. It uses exact fixture assumptions, not a generic tool for arbitrary repositories. It does not prove a malicious test runner cannot forge output or that no unobserved side effect occurred. In actual agent work use an independently administered evaluator, verified artifact identity, restricted OS permissions and trusted logging. Never edit the reference hash to match an unauthorized change. If the script fails unexpectedly, retain diagnostics and stop; the temporary-directory context attempts cleanup on normal exceptions. Inspect any residual folder before manually removing it, and never delete a production directory or unrelated work.

### 9.4 Walk the code and explain the failures

Follow `BAD` for `limit=True`: `isinstance(True, int)` passes, then the slice selects one row. R4 requires `TypeError`. `IntSubclass(2)` also passes the broader check, violating exact-type policy. For `limit=-1` the helper accepts the input and slicing discards the final row, so no `ValueError` is raised. The weak suite's mocked negative test patches `reportkit.limit_rows` itself, making a mock raise `ValueError`; it never exercises the defective path. Its positive assertion also accepts many incorrect lists. You can distinguish the full static rejection from the controlled semantic experiment: the actual rejected patch includes an unknown import and changed dependency/config; the semantic-only experiment intentionally removes those hazards so that you can inspect test adequacy without executing them.

The corrected helper performs exactly the two original validation checks before slicing. Source scope is restricted and the metadata has no runtime dependencies. Mutation changes `< 0` to `<= 0`, which is still syntactically valid and might pass tests using only positive counts. The independent zero/empty cases catch it. Restoration matters: the mutant must never remain the final accepted state. The `finally` clause restores the intended helper even when verification raises. Source/hash comparisons show which files changed; they are not a security sandbox.

### 9.5 Optional coverage experiment: compare the denominator

The `--coverage` branch uses a separate tiny `nonnegative` function, the same unchanged positive-only test, and explicit branch/source configuration. It adds a coverage exclusion comment to the conditional in the second version. Compare the reported statement/branch counts, missing lines and percentage before and after. The negative path has not been tested in either run. The exclusion deliberately models inappropriate suppression, not a recommended change. Restore the source and add a real rejection test in your own follow-up; run with the original measurement scope. If you do not have approved Coverage.py, reason on paper about the denominator and mark the optional experiment unexecuted. Do not install anything just to reproduce a number.

### 9.6 Independent manual change and evidence bundle

Before looking at `GOOD` again, turn off AI assistance and implement an alternative private helper with the same signature and errors, or justify leaving the baseline inline validation unchanged. Use a separate disposable working copy of the synthetic source and original tests; do not edit the provided harness to force it to accept arbitrary code. Use the same reviewed independent cases and design at least two additional cases yourself (for example, invalid object inputs and multi-element shallow identity checks). Predict the results before executing, inspect all changed lines and defend why each is needed. The simplest baseline may be preferable for a function this small; extraction adds an internal call and a name, with no demonstrated performance benefit. No benchmark is required for this exercise and no speedup is claimed.

Deliver: requirement matrix; baseline/candidate/runner identity; original and candidate diff; protected file manifest; static rejection findings; actual run log and exit codes; mutation result plus restoration; dependency and source/notice review table; risk register; decision and explanation of your manual alternative. Retain the evidence outside the candidate scope and redact any machine-private paths before sharing externally. The learning outcome is not just reproducing the script; it is predicting, investigating, correcting and defending the changes. Do not mark independent mastery until you complete the tasks unaided and an evaluator supplies unseen cases.

## 10. Troubleshooting and practical review decisions

| Symptom | Investigation | Safe response |
|---|---|---|
| Test runner reports zero tests | Verify path, module names, interpreter and collected inventory. | Mark verification incomplete; correct discovery, not the acceptance threshold. |
| All generated tests pass but original tests fail | Compare original tests/fixtures and actual execution path; look for mocks and removed cases. | Restore the trusted suite; reject or correct candidate. |
| Import error mentions unfamiliar dependency | Inspect source imports and declared metadata statically; identify approved versions. | Do not install by guessing. Quarantine until verified or remove unnecessary change. |
| Candidate fails only on `True` or an int subclass | Trace exact-type check versus subclass-aware check. | Preserve original contract; don't redefine valid input as a fix. |
| Coverage rises but missing case remains | Compare source scope, exclusions, branch mode and test changes. | Restore authorized config; add real test, compare like-for-like. |
| Mutation appears to pass | Verify mutant source was actually imported, test selected and expectation independent; consider equivalent mutation. | Investigate and strengthen tests if relevant. |
| Candidate claims a clean license scan | Inspect actual input artifact, inventory and notices; locate approval owner. | Record unknown provenance or obligations; escalate. |
| Protected manifest mismatch | Confirm trusted reference was not changed; identify unexpected modification. | Stop; preserve evidence, restore via authorized trusted source, rerun. |
| Runtime timeout or runner crash | Distinguish infrastructure failure from behavioral failure; check resource limits. | Record incomplete verification, never force success. |
| A new log contains sensitive data | Stop further propagation and review access. | Redact and escalate suspected exposure; authorized owner handles response. |

A passing test can be legitimate and still insufficient; do not reject all generated tests as inherently worthless. A proposed additional test that fails on the known defective implementation, has an independent oracle, exercises the real system boundary and passes on the correction is valuable. Review its purpose and scope, retain existing trusted tests, and approve it through the ordinary review workflow. Changes to an approved test requirement should have their own explanation and approval rather than being hidden in an implementation patch.

### 10.1 Review disposition and risk register

The following is an illustrative register for the lab, not a production vulnerability report. Severity depends on impact and deployment context; priority depends on urgency, exploitability and remediation options. A merge blocker is a decision under a policy, not necessarily a critical vulnerability.

| ID | Finding and requirement | Evidence | Disposition / owner |
|---|---|---|---|
| F1 | Negative-limit validation removed (R5). | Static trace and restored test failure. | Blocking correctness defect; implementer restores validation. |
| F2 | Boolean/subclass accepted (R4). | Independent invalid-type test failures. | Blocking compatibility defect; implementer restores exact check. |
| F3 | Test replacement, weak positive assertion and mocked target. | Git diff, method-count difference and protected hash mismatch. | Block and restore; independent test owner reviews. |
| F4 | Unapproved fictional import/dependency (R7). | AST and TOML inspection. | Block before execution; dependency owner reviews or removes. |
| F5 | Coverage scope changed without approval. | Config diff; separate illustrative measurement. | Restore configuration; test owner verifies approved measurement. |
| F6 | License-compliance claim lacks evidence. | No verified provenance/approval supplied. | Claim unsubstantiated; authorized compliance owner handles applicable review. |

For each finding include candidate revision/diff digest, reproduction, affected contract, scope and state (`open`, `resolved with evidence`, `blocked`, `not applicable`), proposed remediation and owner. Record residual risks: supported-domain assumptions, environment limits, untested integrations, pending security/license decisions, no unseen holdouts. A review outcome can be **accept within tested scope**, **request changes**, **reject**, or **defer pending evidence**. Approval of the corrected synthetic implementation is not release approval. When a critical verification condition remains unresolved, do not turn a timebox into permission to bypass it.

### 10.2 Engineering trade-offs and when to stop

| Approach | Benefit | Cost / limit | When appropriate |
|---|---|---|---|
| Manually reasoned baseline | Transparent, fast for tiny tasks. | Can miss cases; review still needed. | Simple pure functions, known contracts. |
| AI proposal + independent review | May accelerate exploration and drafting. | Review, context privacy, provenance and failure risk. | Bounded changes where evidence and permissions exist. |
| Differential tests | Fast detection of behavior differences. | Baseline may contain defects. | Refactors with trusted characterization. |
| Secret holdout | Reduces tailoring to visible cases. | Extra evaluator ownership; finite scope. | High-risk changes or assessments. |
| Broad rewrite | Can address severe architectural constraints. | Large review surface and migration risk. | Justified by requirements, tested incremental rollout and approved design. |

Do not add a dependency, new service or elaborate evaluator just because it looks sophisticated. The cost of reviewing a large patch can exceed the cost of writing a small correct function manually. The value of AI assistance should be judged by end-to-end engineering outcomes, including review effort, false positives, failure remediation, maintainability, security exposure and permitted usage. If you cannot explain the implementation or verify the consequential claims, defer acceptance. Choose the smallest viable change, protect its tests and document remaining uncertainty.

## 11. Transfer to professional software, data and AI engineering

| Engineering context | Example AI-proposed change | What independent verification should address |
|---|---|---|
| Python library/SDK | Extract validation, add adapter or rename public argument. | Public signature, error contract, compatibility, dependency metadata and wheel contents when relevant. |
| Backend service | Add pagination or caching. | Tenant authorization, bounds, cache-key scope, stale behavior, failure responses, concurrency and actual integration tests. |
| Data engineering | Rewrite CSV/JSON parsing and transformations. | Schema, null semantics, duplicate/order policy, row counts, checksums, reproducibility, idempotency and approved data handling. |
| DevOps/platform | Modify CI jobs or dependency resolution. | Trusted workflow scope, test selection, build identity, artifact provenance, least privilege and secrets; no silently weakened status checks. |
| ML training | Optimize preprocessing or model initialization. | Training/evaluation separation, leakage checks, dtype/shape contracts, seed limits, numerical tolerances and representative evaluation. |
| MLOps/inference | Refactor batching or preprocessing. | Train/serve parity, resource limits, latency and accuracy measurements under a controlled workload, fallback and artifact identity. |
| Generative AI/RAG | Change retrieval or response parsing. | Fixed synthetic or approved test queries, retrieval/citation evaluation, malicious-content boundaries, privacy, cost and timeout policies. |
| Agent/agentic systems | Add a tool wrapper or command execution capability. | Tool permissions, parameter validation, denied-action cases, approval checkpoints, failure containment, no policy changes from untrusted content. |
| AI infrastructure | Add model or dependency optimizations. | Actual workload, quality and performance measurements, version compatibility, native artifacts, license terms, resource/cost assumptions. |

These are transfer scenarios, not implemented systems. In ML, agreement on a finite prediction set is not universal model equivalence; numerical tolerance must be defined from application needs. In LLM applications, a record/replay fixture verifies surrounding deterministic code, not model quality or safety under all future outputs. Model-, data- and prompt-license issues may differ from software licenses. Downstream specialized modules teach these evaluation methods in depth. Carry forward the same principle: compare the exact artifact and evidence against a pre-established requirement, not a model's claim of success.

## 12. Independent practice — do not reveal solutions to yourself before attempting

Complete the following activities without AI assistance first. Use local synthetic fixtures, the Python 3.13 teaching environment, trusted Git/editor and standard-library unittest. These exercises intentionally provide requirements, inputs, acceptance conditions and graduated hints rather than full corrective implementations. They are separate from the guided reference script. Create a new disposable workspace for each exercise; retain requirements/tests and evidence outside candidate-controlled files. Timebox each task to approximately 20–45 minutes; if stuck, record what you tried and revisit the stated prerequisite. Do not run unknown imports, commands or packages. No external publishing or installation is required.

### Exercise 1 — Independent oracle and test strength (beginner)

**Purpose:** distinguish correct behavior from superficially passing assertions. **Problem:** design a test suite for `cap_count(count: int, maximum: int) -> int`, which accepts only exact built-in integers, rejects negatives with `ValueError`, rejects other types with `TypeError`, and returns the smaller value. Invalid types must be rejected before checking ranges. Both arguments are subject to the same rules. No I/O or dependencies.

Use representative values `(4, 3)`, `(0, 9)`, `(2, 2)`, `(9, 0)`, `(-1, 4)`, `(4, -1)`, `(True, 4)`, `(1, 2.0)` and additional combinations. Predict values or exception categories on paper. Define preconditions and postconditions; implement a manual reference only after the test plan. Create at least eight named cases including a mixed invalid-type/negative case and an oversized integer. Demonstrate a weak assertion that would miss a faulty implementation (on synthetic code), then strengthen it. Run `python -B -m unittest discover -s tests -v` in your fresh workspace and record actual results.

**Hints:** first split type and range obligations; then choose an exact oracle for each case; finally verify a deliberately incorrect boundary with an unchanged test. **Acceptance:** correct reference passes; at least one deliberate boundary mutant is detected and restored; explanations justify oracle independence and failure precedence. Deliver requirement matrix, tests, logs and review note.

### Exercise 2 — Audit a green but weakened suite (intermediate)

**Purpose:** recognize test tampering and unjustified expectation changes. **Problem:** start from the original `reportkit` baseline and write a separate candidate that changes the behavior for oversized input by returning the original list rather than a shallow copy. Design a deliberately inadequate test variant for demonstration only, using content equality without checking identity. Keep an original reference test in a reviewer-owned location and compare the candidate against both versions. Do not weaken a real project or alter a reference hash.

**Inputs:** `[7]`, limit 5; `[]`, limit 1; a nested record and a result append. **Constraints:** no third-party imports, no mutation of original caller data, no changed API. Use `git diff HEAD --` in your local lab to identify test changes. Record actual test counts and status separately for each run. **Hints:** equality and identity are different; look at behavior when a caller appends to the result. **Acceptance:** demonstrate weak tests can pass while the approved contract fails, restore original tests, correct implementation independently, show both suite and scope verification. Submit before/after diff and a constructive blocking review comment.

### Exercise 3 — Mock at the right boundary (intermediate)

**Purpose:** test real computation and failure behavior. **Problem:** design a function `preview_from(fetch_rows, limit)` that uses a callable returning a list; it must validate limit according to R4–R5 before fetching, then return the prefix. The callable may raise `TimeoutError`, which must propagate unchanged. No network access. Use a fake or Mock for the external collaborator only, with representative returned rows `[3, 1, 3]`.

Plan and implement tests for a positive limit, zero, negative, invalid type and collaborator failure. Specify whether zero calls the collaborator; for this exercise zero is valid and should call it once, then return an empty list. Rejecting invalid limits must make no calls. **Hints:** distinguish the local function from the dependency; patch the name actually used; assert observable behavior in addition to calls. **Acceptance:** real logic executes; known invalid-input mutant is caught; mocked collaborator failure verified; review any assertions that would pass if validation were absent. Deliver implementation, tests and dependency diagram. Do not include an external client or integration service.

### Exercise 4 — Review a suspicious dependency and evidence claim (intermediate)

**Purpose:** exercise static supply-chain and license reasoning. **Problem:** review the following fictional proposal as text only: "Add `synthetic_demo_helper_only` to dependencies, import it to validate counts, and mark the package Apache-2.0. Its public name means it is safe. All CI passed." No actual package or registry identity is established. Do not look up, install, import, build or execute this placeholder.

Prepare a dependency decision table covering need, identity, supported versions, trusted source, resolution, artifact digest/provenance, security review, exact license text/notice and intended distribution scope. Include what is known versus claimed, and what evidence would be needed before a genuine request. Compare the proposal to a local validation helper requiring no dependency. **Hints:** metadata is not verification; a public name is not permission; the evidence of CI must match the exact candidate. **Acceptance:** reject the unapproved proposal before execution, identify separate unknowns, propose a smaller safe alternative and document who must approve any future dependency. Deliver a risk register and concise review response.

### Exercise 5 — Coverage and configuration integrity (intermediate/advanced)

**Purpose:** understand measurement and evidence scope. **Problem:** in a new local synthetic workspace, implement a small nonnegative integer validator with two decision points. Write a trusted configuration and one positive-only test. If Coverage.py is already approved and installed, measure branch coverage; inspect the actual missing paths. Add meaningful negative and wrong-type tests without changing the source measurement scope, and measure again. Otherwise derive the statement/branch opportunities manually and explicitly mark the tool experiment unexecuted.

Compare a hypothetical report with changed exclusions to a like-for-like measurement; do not change a real project's coverage thresholds or omit required source. **Hints:** a test can execute a line without checking output; excluded branches alter the denominator; use a separate data file or clean temporary workspace for each measurement. **Acceptance:** distinguish actual increased exercised behavior from a changed denominator; produce configuration identity and test inventory; demonstrate at least one targeted mutant fails; restore original source and report limitations. Deliver a short before/after report.

### Exercise 6 — Integrated independent review (advanced within scope)

**Purpose:** practice an evidence-based acceptance decision without relying on AI explanations. Ask a trusted peer or instructor to prepare a small synthetic, read-only proposed patch to a previously understood local library; if unavailable, create a toy patch yourself but label it self-designed rather than blind. The peer should reserve unseen cases, keep tests and oracle outside your candidate permissions, and avoid malicious or external execution. Requirements: unchanged public contract, authorized paths only, no unapproved dependency or data access, preserved existing tests, clear provenance and bounded execution.

Read code and diff independently, identify the critical contract and trust boundaries, write at least three meaningful new checks, evaluate the candidate in the reviewed local environment, and prepare a risk register. Explain why each proposed change matters; repair one defect without AI, run original and independent checks, and demonstrate a targeted mutation is caught. **Hints:** map claims to evidence; do not begin with installing or running the proposal; stop at any unauthorized action. **Acceptance:** correct decision under the written contract, no weakened tests, actual reproducible logs, independent explanation and peer-controlled unseen cases where available. Without a peer, report blind assessment pending. Deliver a review bundle, not a public contribution.

## 13. Lesson mini-project — AI-generated change acceptance dossier

**Business scenario:** Your team maintains a small internal report-preview library. An AI-assisted refactor was proposed with a green test claim, a new dependency and a license label. The engineering lead asks whether it can be accepted. You must prepare a defensible recommendation, not a security certification or a production deployment. Reuse the controlled synthetic fixture from Section 9 and one independent exercise or another reviewed toy repository. This is preparation for the later module project, not a replacement for its full requirements.

**Scope:** one Python component, one narrowly defined refactor, local synthetic inputs, baseline and candidate revision, preserved existing tests and reviewer-owned checks. No external services, real secrets, customer data, public repository writes, package publishing, actual malicious dependencies or live agent permissions. Timebox approximately 2–3 hours after the lesson. Use a fresh workspace outside the curriculum repository; keep evidence separately from candidate code.

```text
acceptance-dossier/              # learner's disposable practice project
├── repo/                       # local source and original tests
├── evaluator/                  # independently owned tests and config
├── evidence/
│   ├── requirement-matrix.md
│   ├── baseline-and-candidate.md
│   ├── commands-and-results.md
│   ├── dependency-and-license-review.md
│   ├── security-and-risk-register.md
│   └── review-decision.md
└── independent-defence.md
```

These are proposed practice artifacts, not additions to the original curriculum tree or approved governance templates. Start by identifying the exact scope and trust model. Establish the trusted baseline; independently design expected cases and tests; inspect candidate code/config/imports/dependencies and provenance; document which assertions or tests are weak; reject unsafe items before execution; exercise the approved pure candidate with unchanged tests; intentionally mutate one boundary and verify detection and restoration. Compare against the simplest manual alternative. Provide a bounded acceptance decision and residual risks. Record a hash of relevant protected files at the baseline, and verify the same reference after the run; explicitly separate any self-authored test from a true unseen peer holdout.

### 13.1 Acceptance criteria

| Criterion | Required evidence |
|---|---|
| Contract understood before proposal | Traceability matrix and manual predictions, including at least one failure and one boundary. |
| Scope controlled | Baseline revision, candidate diff, inventory of protected files, expected versus actual modifications. |
| Test strength demonstrated | Original tests, independent requirements, actual counts/exit status, one detected mutation and restored implementation. |
| Security reviewed | Data/input/authority/command boundaries, rejected unauthorized operations, relevant failure-path evidence. |
| Supply chain and license claims separated | Actual dependency metadata comparison, origin/terms/notice questions, unknowns and appropriate escalation; no fabricated SBOM or compliance assertion. |
| Corrective change independently defensible | Manual explanation and small unaided change with tests; alternatives and trade-offs. |
| Evidence honest and reproducible | Tool/platform version, exact commands, scope, outputs, failures, limits, cleanup; no claim of unperformed verification. |
| Final recommendation | Accept within verified scope, request changes, reject or defer; justification and unresolved owners. |

Stop acceptance if any protected test was weakened without approval, requirements were redefined, an unknown dependency was installed, security or licensing blockers remain, or results cannot be tied to the exact implementation. A passing dossier does not establish production readiness; the project owner must verify applicable integration, release and operational gates. Keep the independent explanation for File 10.

### 13.2 Suggested evidence template

```text
Requirement / risk ID:
Contract and scope:
Baseline revision and protected digest reference:
Candidate revision + working-tree/diff identity:
Platform, interpreter, tools and approved dependency state:
Exact command / review technique:
Expected result (independent oracle):
Observed result, exit status, count and failure details:
Test/config/fixture comparison:
Security and license/provenance evidence:
Limitations / unresolved questions / owner:
Decision and reasoning:
Independent modification and explanation:
Restoration / cleanup confirmation:
```

Fill observations with actual execution results, not the predicted output in this lesson. Do not put sensitive values into evidence. In a team the evaluator and approver may be different people; record identity and approvals through the authorized system. A self-review is useful but not independent peer approval.

## 14. Knowledge assessment and mastery verification

Answer the following without AI or looking at the guided implementation. Then check answers by revisiting the explanation and running a small example if appropriate. Questions are grouped by cognitive demand; do not memorize command flags without knowing the mechanism.

### Foundation and code prediction

1. Why is a generated code patch a proposal rather than acceptance evidence?
2. Explain the difference between a requirement, a characterization and an oracle.
3. What is the difference between independent tests and secret holdout tests?
4. Why can `isinstance(True, int)` change the public behavior of the reportkit fixture?
5. What happens to `[3, 1, 3]` when sliced with limit `-1`, and why is that result incorrect for the fixture's contract?
6. Explain the difference between a new outer list and a deep copy of its elements.
7. Why does `assert result is not None` fail to establish the expected prefix?
8. Why is checking the exact exception type and message appropriate in this particular lab? When might an exact message assertion be inappropriate?
9. Why does a differential test need a justified baseline rather than merely two agreeing implementations?
10. State two distinct behavioral properties and an explicit example for the prefix API.

### Test and evidence review

11. Why is a passing mocked negative-input test not evidence of actual input validation if the system under test itself was replaced?
12. Describe an appropriate use of a fake or mock at an external boundary.
13. What is statement coverage? What additional behavior does branch coverage measure?
14. How can changing exclusions increase reported coverage without exercising another input path?
15. Explain the purpose and limits of killing a single mutant.
16. Why must you inspect staged, unstaged, untracked and relevant ignored files when reviewing an AI patch?
17. Why is a commit hash alone insufficient to identify a dirty working tree?
18. What must be recorded when a runner exits successfully but no tests were discovered?
19. Why should a reviewer-owned suite and its expected values be protected outside the candidate's write authority?
20. What is the difference between a failed behavioral test and an infrastructure error?

### Security, dependency and licensing review

21. Distinguish input validation from authorization and explain why the former does not guarantee the latter.
22. Why is `shell=False` not a complete defense against unsafe subprocess behavior?
23. What should you do if a generated patch introduces an unknown package name?
24. Explain the difference between import names, distribution names and module origins.
25. Distinguish a dependency lock, artifact hash, provenance attestation and vulnerability scan.
26. Why does a valid SBOM schema not establish an accurate inventory or license compliance?
27. What is the difference between `AND` and `OR` in an SPDX expression, and what still must be verified?
28. Why is an AI-generated license label not legal clearance? What does an automated match report actually establish?
29. Explain why deleting a leaked credential from a file is not enough, and name the authorized follow-up actions without performing them.
30. How would you distinguish a synthetic input fixture from data that could identify a real person?

### Engineering judgment and independent defence

31. Design an acceptance decision for a candidate that passes all visible tests but contains a new dependency and unverified source provenance.
32. Write a blocking review comment when a generated patch removes a negative-input test and replaces it with a mock of the tested function.
33. Propose a test that kills the `<= 0` mutant; explain why the original implementation passes it.
34. Explain why the full rejected proposal in Section 9 was not executed, and what the semantic-only specimen can and cannot prove.
35. Compare inline validation with helper extraction: what requirement or maintainability benefit would justify the helper?
36. Describe three independent checks you would apply to an AI-generated ML preprocessing refactor and what should be deferred to specialized ML evaluation.

### Selected worked checkpoints (not independent exercise solutions)

- An exact-type contract is narrower than an ordinary subtype-aware contract. `bool` is an `int` subtype; accepting it is a behavior change when the specification excludes it.
- The mock configured to raise an error replaces the function call; the assertion can succeed without running the original negative-limit path. Test the actual function to establish that path's behavior.
- A scope-restricted coverage report can be useful if it accurately describes that scope. It cannot be compared directly with a broader report as if nothing changed. Identify missing opportunities and use the same configuration when measuring improvement.
- An unapproved new import should be reviewed statically and blocked before any import/build/installation attempt. Actual package identity, provenance, necessity and applicable policy are separate from a plausible name.
- A hash of the original test file supports integrity comparison only relative to a protected, trusted reference. It does not prevent writes or prove the content is sufficient.

### Proposed mastery rubric (lesson-level, not an official stage gate)

| Skill | Points | Evidence |
|---|---:|---|
| Manual contract and traceability | 2 | Independent expected values and correct normal/boundary/error cases. |
| Test quality and evidence | 2 | Detect weak/mock/deleted tests, compare counts and coverage scope, reproduce failure. |
| Security and dependency review | 2 | Explain trust boundaries and reject unknown/unapproved operations before execution. |
| Source/license review | 1 | Separate claims from evidence and identify approval/escalation requirements. |
| Mutation, corrective change and recovery | 2 | Targeted failure, verified restoration, unaided explanation of changed code. |
| Reproducible review decision | 1 | Exact version/revision, logs, scope, limitations and rationale. |

A suggested target is 9/10 plus all applicable mandatory safety conditions; this is a teaching rubric, not the formal curriculum completion standard. Veto mastery if the learner cannot independently explain the original contract and correction, weakens protected tests, accepts an unknown dependency without review, conceals a failure, or misrepresents security/license evidence. If independent or unseen assessment has not occurred, mark it pending. Repeat missed exercises after remediation and conduct a new unaided task rather than memorizing the guided solution.

## 15. Summary and continuation

Generated tests, explanations, scanner reports, dependency names and license claims are all objects of review. Establish requirements first; preserve existing and independent evidence; inspect actual candidate state; execute only reviewed and authorized code; verify meaningful assertions and measurement scope; investigate security, supplier and source/permission questions separately; document residual uncertainty. A small manual change that you can defend is better than a large impressive patch whose consequences you cannot establish.

Next scheduled topic: `10-independent-debugging-and-explaining-every-code-change.md`. It will use the independent evidence discipline learned here to reproduce failures, formulate hypotheses, inspect state, repair defects, defend code changes and demonstrate unaided engineering competence. Do not advance on the basis of reading alone; complete the practical verification and remediate the identified knowledge gaps first.
