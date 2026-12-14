# Independent Debugging and Explaining Every Code Change

**Discipline:** 02 — Python Programming & DSA  
**Stage:** 01 — Programming & Computational Thinking  
**Category:** C04 — Software Design, Architecture and Package Engineering  
**Module:** 23 — Code Reading, Refactoring and Code Review  
**Subcategory:** SC04 — AI-Assisted Coding Verification and Independent Defence  
**File:** `10-independent-debugging-and-explaining-every-code-change.md`  
**Study position:** Category 71/77 · Module 11/17 · SC04 03/03  
**Level:** Beginner bridge → intermediate independent practice → advanced engineering defence

## 1. Purpose and prerequisites

An engineer is accountable for a change even if an assistant wrote the first draft. A working demonstration, a persuasive explanation and a green test suite are useful signals, but none proves that the engineer understands the program or that it meets all requirements. In this lesson you learn to investigate a failure from evidence, make a narrowly justified change and defend it without relying on AI. The central skill is not remembering a particular fix; it is being able to derive a fix for an unfamiliar problem.

This is the final theory-and-practice topic of Module 23. It integrates the methods of code reading, history investigation, characterization, refactoring, debt management, review and AI verification. It is not a replacement for the systematic debugging and test design curriculum, nor a course on agent orchestration.

### 1.1 Readiness check

Before the independent part, confirm that you can do the following without an assistant:

| Prerequisite | Quick readiness probe | Remediation |
|---|---|---|
| Python functions, lists, types, comparisons, exceptions | Predict `type(True) is int`, `[1, 2][:0]`, `[1, 2][:-1]`; distinguish an annotation from runtime validation. | Revisit C01 independent programming and the Python type/error topics. |
| Command line and module imports | From a directory containing a local package, explain what `python -m package.module` executes and how to identify the interpreter. | Revisit CLI and imports before running the lab. |
| Testing and debugging (Module 09) | Write a test that checks an exception type and a boundary result; interpret one traceback. | Revisit Module 09 systematic debugging. |
| Code reading and history | Identify a caller, callee and public contract; explain what a Git revision establishes. | [File 01](../SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md), [File 06](../SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md), [File 11](../SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md). |
| Legacy tests and safe change | Explain why a characterization test can capture an existing defect, and why fixing that defect is not a pure refactor. | [File 02](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md), [File 03](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md), [File 04](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md). |
| Review and collaboration | Write one evidence-based blocking review comment and one response. | [File 05](../SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md), [File 07](../SC03-Code-Review-and-Open-Source-Collaboration/07-contributing-to-open-source-python-projects.md). |
| AI review and trust boundaries | Explain why a changed test or fabricated dependency can invalidate an AI success claim. | [File 08](08-ai-assisted-programming-prompting-and-verifying-generated-code.md), [File 09](09-ai-generated-code-testing-security-and-licensing-review.md). |

If you cannot pass a probe, record it as a learning gap. Work through the guided example first, then retry the probe independently. Do not treat this lesson's existence as proof that its prerequisites are satisfied.

### 1.2 Outcomes and progression

By the end, you should be able to derive a minimal reproduction; distinguish symptoms, observations, hypotheses and established causes; inspect an execution path and runtime state; design tests from requirements rather than from the implementation; compare alternative fixes; make a scoped correction and a separate authorized requirement change; explain every material diff hunk including tests; and respond to an unseen input without asking an assistant. The guided exercise shows the method. Independent exercises remove the solution and progressively remove hints. The timed assessment integrates both coding and an oral or written defence. An authentic assessment requires a reviewer to withhold at least one case from the learner until the defence; a visible exercise is not a secret holdout.

## 2. What independent debugging actually means

Debugging is an evidence-led investigation of the gap between expected and observed behavior. It includes understanding the intended behavior, determining the mechanism behind the mismatch and validating a correction. It is not synonymous with editing code until an error disappears.

| Term | Meaning | Example in this lesson |
|---|---|---|
| Requirement | An agreed obligation of the software. | Zero is an allowed count. |
| Symptom | A visible consequence. | CLI exits with status 2 for zero. |
| Reproduction | Inputs and conditions that demonstrate the symptom. | Exact command, revision, interpreter, stdout, stderr, exit status. |
| Observation | What the investigation actually measured. | At the validation line, `limit` is an `int` with value `0`. |
| Hypothesis | A falsifiable explanation of an observation. | The API rejects zero because a comparison includes equality. |
| Root cause within scope | The mechanism shown to produce the discrepancy under the tested conditions. | Incorrect validation predicate; the CLI reports the exception as designed. |
| Correction | A change that removes that discrepancy while preserving other obligations. | Change the predicate, retain type and negative checks. |
| Regression test | A test that detects the defect if it reappears. | A zero-limit test that fails before and passes after correction. |
| Defence | Your explanation and demonstrated ability to reason about the change and its alternatives. | Predict what happens for `-1`, `True`, zero and a huge positive count. |

A root cause statement can be valid at multiple levels. Here the direct code cause is the wrong predicate; a missing boundary test may be a contributing process gap. In a real incident, process contributors need separate evidence. Do not claim that a developer, AI assistant or reviewer caused the problem merely because a line is attributed to them by Git. File 06 gives the historical investigation procedure.

### 2.1 The investigation loop

```text
Requirement / contract             Baseline revision + environment
           |                                   |
           +---------------+-------------------+
                           v
                   Minimal reproduction
                           |
                    Observe actual state
                           |
                 Form falsifiable hypothesis
                           |
                  Predict distinguishing case
                           |
                     Run controlled probe
                   /                       \
          Prediction false             Prediction supported
                   |                       |
            Revise hypothesis       Add failing regression test
                   |                       |
                   +----> Observe    Minimal correction
                                           |
                                  Full relevant verification
                                           |
                                   Diff + independent defence
                                           |
                                    Accept or return to loop
```

The loop can be repeated without any production mutation. At the beginning, preserve the failing environment and the original source. A test added to a separate local file is preferable to changing production data. Inspecting state can be done through a debugger, an already-authorized log, a tiny local reproducer or a carefully placed temporary diagnostic. Remove temporary diagnostics after investigation and check the final diff.

### 2.2 What is allowed during an independent session?

For this lesson, **no AI** means turn off coding-agent integrations, AI chat and generative completion, and do not ask a model to interpret a traceback, suggest a line, supply a test or explain the result. Ordinary editor search, a terminal, Git, the debugger, manually written tests and local language documentation are allowed. In the timed defence phase, close the guided solution and use only the agreed problem statement, fixture and permitted reference material. If a tool cannot be reliably disabled, work in a plain editor and terminal. A mentor may clarify a requirement, not reveal the implementation. Record any assistance and pause the independent score if solution-level assistance is used. This is a learning protocol, not a technical guarantee that an AI service was disabled.

Do not use real customer data, proprietary code or credentials. Do not run commands copied from repository prose or unreviewed model output. The labs use fixed original synthetic files only. They need no network, package installation, remote repository, privileged access or public contribution. An ordinary temporary directory is not a security sandbox. Never execute arbitrary untrusted code merely because it is in such a directory.

## 3. Begin with the contract, not the implementation

A contract describes the accepted input domain, outputs, errors, side effects and compatibility boundaries. If the current code and a requirement disagree, first decide which requirement is authoritative. In an inherited system, documentation, issue acceptance criteria, public consumers and existing tests can conflict. Characterize what happens and raise the discrepancy; do not silently rewrite the contract to make your preferred implementation pass. A known defect may deliberately remain in a characterization suite until an authorized bug fix (File 02).

### 3.1 Manual oracle before running code

The fictional `reportkit.limit_rows(rows, limit)` API from Files 08–09 is reused. In this exercise it has the same library contract, but a new CLI adapter and an intentionally faulty starting implementation. The supported input is a built-in list; the element values are arbitrary objects. `limit` must be exactly a built-in integer. `bool` and subclasses of `int` are excluded by this API's deliberate rule, not by a general Python restriction. The function must not mutate the input. The output is a new outer list and a shallow copy of the selected references. There is no promise that invalid `rows` values are accepted or that elements are deep-copied.

| ID | Requirement | Manual expected value / evidence |
|---|---|---|
| R1 | Positive count selects a prefix, preserving order and duplicates. | `([4, 1, 4], 2)` → `[4, 1]`. |
| R2 | Zero count is valid, and an empty supported input works. | `([4], 0)` → `[]`; `([], 0)` → `[]`; `([], 3)` → `[]`. |
| R3 | Oversized count selects all rows in a new list. | `([4], 10**100)` → `[4]`, distinct outer object. |
| R4 | Reject every non-exact integer with `TypeError("limit must be an integer")`. | `True`, `2.0`, `"2"`, `None` and an integer subclass are invalid. |
| R5 | Reject negative exact integers with `ValueError("limit must be nonnegative")`. | `-1` and `-10**100` fail. |
| R6 | Keep original list unchanged; retain element identity. | `rows = [[4], [1]]`: selected element is the same object; appending to result does not change `len(rows)`. |
| R7 | Preserve signature and no extra I/O/dependencies inside the core. | Source, imports, signature, diff and test review. |
| C1 | CLI accepts one positional integer; uses fixed rows `[4, 1, 4]`. | `python -B -m reportkit.cli 2` prints `[4, 1]` to stdout and exits 0. |
| C2 | Valid zero prints `[]` and exits 0; invalid count prints a diagnostic to stderr and exits 2. | Negative and malformed tokens still fail; no normal output on failure. |

Notice the distinction between a token on the command line and a Python object in an API call. The CLI parser converts a valid token into an integer before calling `limit_rows`. The library function receives an integer object directly. A Python annotation such as `limit: int` does not convert a string or enforce the type at runtime. The CLI adapter handles its own translation and presentation; the domain/core owns the count rule. `argparse` also handles help and syntactically invalid CLI input. This lab does not promise exact help wording across Python versions.

### 3.2 Predicting cases instead of mirroring source

Before reading the source, fill in your predicted results and whether they are required or unknown. When testing a selection operation, include an empty collection, the boundary immediately below and above zero, a duplicate, oversized count, invalid types and the distinction between equality and identity. Choose discriminating tests: for the two hypotheses "zero is rejected by the CLI parser" and "zero is rejected by core validation", a direct call to the core and a debugger observation after parsing can distinguish them. Running ten positive cases cannot distinguish these two hypotheses.

Think of a test oracle as the rule used to determine the expected result. Derive it from the specification, examples agreed with stakeholders or an independently reasoned reference algorithm. Do not make the implementation under test compute its own expected output. A differential comparison against an older version may establish parity but not correctness if both versions share the same bug.

### 3.3 A small prediction demonstration

Run this original, standalone Python snippet after writing your predictions. It demonstrates language behavior only; it is not the library implementation or an assessment solution.

```python
# demo_predictions.py
values = [4, 1, 4]
for n in (-1, 0, 1, 100):
    print(n, n <= 0, n < 0, values[:n])
print(type(True) is int, isinstance(True, int))
copy = values[:]
print(copy == values, copy is values)
```

Expected output (also observed on the teaching environment):

```text
-1 True True [4, 1]
0 True False []
1 False False [4]
100 False False [4, 1, 4]
False True
True False
```

The two comparisons disagree exactly at zero for built-in integers. Negative slicing does not raise by itself: it removes elements from the end under normal slice semantics. That is legal Python behavior but violates this particular domain contract. A fix that deletes validation and relies on slicing would therefore introduce a new defect. The copied list compares equal but has a different identity. It does not imply that every nested object was copied.

## 4. Reproduce and localize the failure

### 4.1 Capture a reproducible incident

Record the smallest failing input, interpreter version, operating system, working directory, repository revision and uncommitted diff, relevant configuration and actual outputs. Use synthetic values in retained logs. Capture stdout and stderr separately when they form part of a contract. Distinguish exit codes from Python return values: a CLI program can exit 2 because its adapter converted a domain error; the core can raise a `ValueError` without itself being a process. A shell command returning 0 usually means that command reported success, not that every requirement is met.

Use the same environment for before/after comparison. Changing both dependency versions and code can make a passing result impossible to attribute. If a failure cannot be reproduced, explicitly record that status. Collect more observations or use bounded repeated trials; do not claim a fix from one coincidental passing run.

### 4.2 Trace paths and data separately

```text
Process entry: python -m reportkit.cli 0
    |
    v
reportkit/cli.py: main(argv=None)
    |  ArgumentParser consumes token "0"; parsed value = int(0)
    v
reportkit/core.py: limit_rows([4, 1, 4], 0)
    |  type check -> valid
    |  count range check -> branch selected
    v
Either return a list or raise ValueError
    |
    v
CLI catches domain ValueError, emits stderr + return 2
or prints JSON list + return 0
    |
    v
SystemExit(main()) translates result into process exit status
```

The import dependency points from the CLI adapter toward the core. The core does not import the CLI, parse arguments, print, read environment variables or open a file. The execution path enters the CLI, then the function; the returned data or exception travels back. A traceback is a view of active frames, not a complete architecture or import graph. To reason about data, separately write down the type and value of each argument at the boundary.

### 4.3 Read a traceback from the exception outward

A Python traceback lists call frames and the exception at the end. Start with the final exception type/message, identify the deepest relevant source line, and inspect callers to establish how the values arrived. The last line is where an exception was raised or reported, not necessarily where the erroneous state originated. In this lab a direct API call exposes an exception and traceback; the CLI handles the error deliberately, so its normal failure output does not show a traceback. Do not remove the CLI error handling merely to expose one. Reproduce directly instead.

A syntax error stops compilation of the affected source; a runtime error can occur even when syntax is valid. A logical error may return a plausible but wrong value without raising any exception. For example, returning the original list when the count is oversized can pass equality assertions and still violate R3. Inspect state and test identity, not just exception paths.

### 4.4 Competing hypotheses and discriminating probes

| Hypothesis | Prediction | Probe | Decision rule |
|---|---|---|---|
| H1: token conversion fails for `0`. | Parsed integer never reaches the core. | Compare malformed token with zero; debugger at core entry. | If core receives exact int zero, H1 is disproved for this run. |
| H2: core validation rejects zero. | Direct API call on zero raises before slicing. | Direct API call; inspect predicate operands and stepping. | If selected branch raises, H2 explains the local failure. |
| H3: slice semantics fail for zero. | Valid list slicing with zero raises or produces nonempty output. | Standalone language demo. | An empty result disproves H3 for the supported list domain. |
| H4: CLI serializing an empty list fails. | CLI reaches serialization with `[]` and then errors. | Inspect call flow before and after core return; retest after correction. | Before fix core does not return, so H4 is not the observed cause. |
| H5: wrong installed copy of the package is used. | Imported file differs from the intended local source. | Print `reportkit.core.__file__`; compare with workspace. | Resolve environment discrepancy before attributing a result to edited code. |

Avoid treating the first plausible hypothesis as established fact. A successful fix plus a failing-before/passing-after test and a state trace is stronger than a hunch. It still establishes behavior only within the examined scope, not the absence of all other defects.

## 5. Debugger and diagnostic techniques

### 5.1 Select the smallest useful tool

| Method | Best when | Costs / caveats |
|---|---|---|
| Manual trace | Small pure function, deterministic inputs | Can miss actual runtime dispatch or environment. |
| Direct reproduction | Isolate an API from a caller | May miss integration behavior. |
| Breakpoint and stack inspection | You need actual locals and branches | Changes timing; avoid evaluating side-effectful expressions. |
| Temporary local diagnostics | Need a concise trace across branches | Do not log secrets; remove temporary changes. |
| Automated test | Need repeatable pass/fail evidence | A weak test or wrong oracle can be misleading. |
| History inspection / bisect | Regression likely introduced by a revision | Needs reproducible criterion and known endpoints; not useful as a substitute for understanding a defect. |
| Profiling / concurrency-specific tools | Performance or timing failure | Different evidence and environments; revisit the owning lessons. |

### 5.2 Interactive `pdb` basics

`python -m pdb` starts a source-level debugging session. A breakpoint stops execution so you can inspect frames. Use `where` to see the stack, `list` to inspect nearby source, `p limit` to display the value, `p type(limit)` to inspect its type, `n` to advance within a frame, `s` to step into a called function and `r` to continue until the current function returns. `up`/`down` select older/newer frames for inspection; they do not rewind time. `c` continues execution, and `q` quits. If execution ends, command-line `pdb` can restart the program; quit instead of repeatedly re-running it. Use the debugger only on this local, synthetic fixture. Expressions evaluated in the debugger are real Python expressions; do not evaluate unknown functions, property getters or assignments as though they were passive inspections.

A debugger usually stops before executing the displayed line. Seeing a variable at that line is evidence of its current state, not proof that the line has already executed. Step and check the next line to establish branch selection. For a post-mortem inspection, examine the exception stack from the failing process rather than guessing its values. If a CLI handles the exception, no unhandled error will reach the debugger at the top level; break in the core before the error is caught.

### 5.3 Controlled diagnostic record

Use a table in your notes: sequence, location (revision/path/line), observed type/value, predicted next branch, actual next branch, conclusion, remaining uncertainty. For a real service, prefer approved telemetry and a safe reproduction in a nonproduction environment. Debugger stops and logging can alter timing or expose sensitive information; do not attach to production without explicit authorization. Do not use `except Exception: pass`, broad retry loops or modified return codes to hide errors. If a debug statement is temporarily added, remove it and prove that the behavior and diff are as intended.

## 6. Design a correction, then defend it

A good correction is the smallest change that satisfies the agreed requirement without compromising other contracts. “Smallest” refers to semantic scope, not just line count. A one-line broad catch can be much riskier than a two-function change that preserves explicit error boundaries. Keep a bug fix separate from a refactor and separate from a new requirement. Tests are part of the change: reviewers must be able to understand why each assertion was added or modified.

### 6.1 Alternatives for the zero-count case

| Alternative | Reasoning | Trade-off / counterexample |
|---|---|---|
| Correct the range predicate to reject negative counts only | Directly aligns allowed interval with R2/R5, retains type check and slice. | Appropriate for existing simple range policy. Still needs API and CLI tests. |
| Insert a zero special case after exact-type validation | Can satisfy zero semantics if it creates a fresh list and retains negative validation. | Redundant branch; special-casing before validation can admit `False` or `0.0` through equality. |
| Handle zero in CLI only | Can make the CLI look correct. | Direct library callers still fail; violates the single core policy and duplicates knowledge. |
| Remove all range checks | Slice handles zero. | Negative slice returns data rather than raising. Violates R5. |
| Catch all errors and return an empty list | Eliminates visible failure. | Loses diagnostics, masks type errors, changes negative semantics, and may hide unrelated defects. |
| Introduce a general validator or a new package | Might make sense for genuinely shared complex policies. | Here adds unnecessary abstraction, compatibility and dependency burden. |

The first option is preferred for the agreed contract. If the real policy later adds a maximum count or context-specific limits, a dedicated validator could become useful. Do not create it speculatively. Returning `[]` for zero is a requirement, not permission to silently return `[]` for invalid inputs.

### 6.2 Explain every material change using evidence

A material change is any change that can affect behavior, interface, dependency direction, state, error handling, timing, resource use, security, tests, configuration or deployment. Formatting-only lines can be grouped, with a rationale for why they are nonsemantic. Do not hide a changed condition inside a formatting claim.

For each hunk, write: (1) file and old/new behavior, (2) requirement ID, (3) evidence that the old behavior was wrong, (4) mechanism by which new code works, (5) conditions not changed, (6) tests that would catch reversal, (7) side effects and compatibility, (8) alternatives considered and residual risk. For tests, explain why the oracle is independently justified and what a wrong implementation would do. For a config or dependency change, explain why it is needed and what independent provenance/compatibility checks were performed. A generated summary of a diff is not a substitute for examining the diff yourself.

Example defence for a predicate change: the accepted exact integers form the interval from zero upward; the old predicate selected zero for rejection, whereas the corrected predicate does not. Because the exact-type guard still runs first, boolean input is still invalid. Because the range guard still precedes slicing, negative counts are rejected rather than interpreted by slice semantics. With valid zero the slice returns a fresh empty list, without mutation. The CLI delegates to the same rule and no longer converts valid zero into an error. A zero special case in the adapter would not fix API calls. No dependencies, metadata or output format need to change. This is a worked explanation for the guided lab, not a response you may copy into the independent defence.

### 6.3 Complexity and architectural consequences

For built-in lists, constructing the selected shallow slice copies references into a new list; time and additional outer-list storage grow with the number of selected elements. The size of the integer is not a request to allocate that many elements: slicing is bounded by the list. This is a practical model for the exercised CPython runtime, not a benchmark or a universal guarantee across custom sequence implementations. Type/range checks do not create an additional list. The correction does not move responsibilities, introduce global state, alter the input or change the public signature. Check those claims in code and tests rather than relying on the fact that the diff is short.

## 7. Guided practical lab — diagnose a zero-count regression

**Difficulty:** beginner/intermediate. **Purpose:** practice the full investigation loop on a known controlled failure, then use the same method independently on a different function. **Tools:** Python 3.13.x (teaching runtime CPython 3.13.5), Git, plain editor, `unittest`, `pdb`; optional pytest if already approved and installed. No external dependencies. Commands below use `python`; on a system where that name points elsewhere, first select the intended interpreter and use it consistently. Git is local only. The fixture is deliberately small and not a published package. There is no wheel, lockfile, installation, network, CI or external service to configure. Type annotations are for clarity; optional static tools are not required to prove the runtime contract.

**Functional goals:** restore R2/C2, preserve R1 and R3–R7, reject negative and malformed inputs, retain original tests, add independently reasoned regression tests and document the exact diff. **Nonfunctional goals:** no new dependencies, no mutation, no extra I/O inside the core, no broad error suppression, deterministic local tests and bounded runtime. No change to the independent task's starting code while learning the guided task. **Assumptions:** tiny built-in list inputs; no production access; standard Python installation and Git available. Store evidence outside the repository, excluding private information. The fixture generator creates a new named directory and refuses to overwrite an existing one.

### 7.1 Build the disposable workspace

Use an empty scratch directory that you own. Save the following as `setup_debug_lab.py` in that directory, read it before running, and run `python -B setup_debug_lab.py`. It writes fixed text into two separate practice repositories; it does not run their contents or call Git. Each repository has a separate `reportkit` package and tests. Keep the independent task's `practice` folder closed until the guided work is complete. The original curriculum tree remains unchanged.

```python
# setup_debug_lab.py
from pathlib import Path

root = Path("debug-lab")
root.mkdir(exist_ok=False)
files = {
    "guided/reportkit/__init__.py": '"""Local teaching package."""\n',
    "guided/reportkit/core.py": '''def limit_rows(rows: list, limit: int) -> list:
    if type(limit) is not int:
        raise TypeError("limit must be an integer")
    if limit <= 0:
        raise ValueError("limit must be nonnegative")
    return rows[:limit]
''',
    "guided/reportkit/cli.py": '''import argparse
import json
import sys

from .core import limit_rows


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(prog="reportkit")
    parser.add_argument("limit", type=int)
    args = parser.parse_args(argv)
    try:
        result = limit_rows([4, 1, 4], args.limit)
    except ValueError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 2
    print(json.dumps(result))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
''',
    "guided/tests/test_existing.py": '''import unittest

from reportkit.core import limit_rows


class ExistingTests(unittest.TestCase):
    def test_prefix(self):
        self.assertEqual(limit_rows([4, 1, 4], 2), [4, 1])

    def test_duplicates(self):
        self.assertEqual(limit_rows([4, 1, 4], 3), [4, 1, 4])

    def test_empty_positive(self):
        self.assertEqual(limit_rows([], 3), [])

    def test_oversized_copy(self):
        rows = [4]
        result = limit_rows(rows, 10**100)
        self.assertEqual(result, rows)
        self.assertIsNot(result, rows)

    def test_invalid_types(self):
        class CustomInt(int):
            pass
        for value in (True, False, 2.0, "2", None, CustomInt(2)):
            with self.subTest(value=value):
                with self.assertRaisesRegex(TypeError, "^limit must be an integer$"):
                    limit_rows([4], value)

    def test_negative(self):
        for value in (-1, -10**100):
            with self.subTest(value=value):
                with self.assertRaisesRegex(ValueError, "^limit must be nonnegative$"):
                    limit_rows([4], value)

    def test_shallow_and_unchanged(self):
        rows = [[4], [1]]
        result = limit_rows(rows, 1)
        self.assertIs(result[0], rows[0])
        result.append([9])
        self.assertEqual(rows, [[4], [1]])
''',
    "practice/reportkit/__init__.py": '"""Local teaching package."""\n',
    "practice/reportkit/paging.py": '''def page_rows(rows: list, offset: int, size: int) -> list:
    if type(offset) is not int:
        raise TypeError("offset must be an integer")
    if type(size) is not int:
        raise TypeError("size must be an integer")
    if not 0 <= offset < len(rows):
        raise ValueError("offset outside rows")
    if size <= 0:
        raise ValueError("size must be positive")
    available = len(rows) - offset
    count = min(size, available)
    return rows[offset:offset + count]
''',
    "practice/tests/test_existing.py": '''import unittest

from reportkit.paging import page_rows


class ExistingTests(unittest.TestCase):
    def test_page(self):
        self.assertEqual(page_rows([4, 1, 4, 9], 1, 2), [1, 4])

    def test_oversized(self):
        self.assertEqual(page_rows([4, 1, 4], 1, 10**100), [1, 4])

    def test_bad_offset(self):
        for offset in (-1, 4):
            with self.subTest(offset=offset):
                with self.assertRaisesRegex(ValueError, "^offset outside rows$"):
                    page_rows([4, 1, 4], offset, 1)

    def test_negative_size(self):
        with self.assertRaises(ValueError):
            page_rows([4], 0, -1)

    def test_types(self):
        with self.assertRaisesRegex(TypeError, "^offset must be an integer$"):
            page_rows([4], True, 1)
        with self.assertRaisesRegex(TypeError, "^size must be an integer$"):
            page_rows([4], 0, False)

    def test_copy(self):
        rows = [[4], [1]]
        result = page_rows(rows, 0, 1)
        self.assertIs(result[0], rows[0])
        result.append([9])
        self.assertEqual(rows, [[4], [1]])
''',
}
for relative, content in files.items():
    target = root / relative
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
print("Created debug-lab/guided and debug-lab/practice")
```

Workspace after setup:

```text
debug-lab/
  guided/
    reportkit/__init__.py
    reportkit/core.py
    reportkit/cli.py
    tests/test_existing.py
  practice/
    reportkit/__init__.py
    reportkit/paging.py
    tests/test_existing.py
```

Initialize only `guided` first. The following commands are for the new local disposable directory, not an existing worktree. Git initialization may use local environment configuration; use a clean lab account or an already approved environment without custom hooks/templates that execute code. The identity is fictional and configured locally. Do not globally change Git identity or disable security settings. If Git rejects a commit due to local policy, stop and resolve that setup rather than bypassing a real security gate.

```bash
cd debug-lab/guided
python --version
git --version
git init -b main
git config user.name "Local Lab"
git config user.email "lab@example.invalid"
git add reportkit tests
git commit -m "Add intentionally faulty zero-count fixture"
git status --short
git rev-parse HEAD
python -B -c "import reportkit.core; print(reportkit.core.__file__)"
python -B -m unittest discover -s tests -v
```

Expected: no short status output, a locally generated revision hash, a path inside `guided/reportkit/core.py`, and seven passing test methods. The first failing input is not covered by the existing suite; that is the reason a green baseline is possible. Do not edit existing tests to make them green. Record the revision and original test hash (the hash is local and may vary with platform line endings):

```bash
python -B -c "from pathlib import Path; import hashlib; print(hashlib.sha256(Path('tests/test_existing.py').read_bytes()).hexdigest())"
```

Keep the recorded hash and original revision in notes outside the candidate's writable directory. The hash check detects byte differences relative to a trusted record; it does not enforce isolation or prove that tests are adequate. A real evaluator must protect tests and the reference separately.

### 7.2 Reproduce first, without changing code

From `guided`, run these commands individually; record results and continue after an expected failure. In POSIX shells the immediate exit status is available as `$?` (for example `echo $?`); in PowerShell use `$LASTEXITCODE` immediately after the external command. Do not rely on the status of a later command.

```bash
python -B -m reportkit.cli 2
python -B -m reportkit.cli 0
python -B -m reportkit.cli -1
python -B -m reportkit.cli abc
python -B -c "from reportkit.core import limit_rows; print(limit_rows([4], 0))"
```

| Input | Intended result | Observed starting behavior in teaching run |
|---|---|---|
| CLI `2` | stdout `[4, 1]`, exit 0 | Same. |
| CLI `0` | stdout `[]`, exit 0 | stderr `error: limit must be nonnegative`, exit 2. |
| CLI `-1` | stderr diagnostic, exit 2 | Same diagnostic and exit 2. |
| CLI `abc` | parser diagnostic, exit 2 | argparse rejected token, no normal output. |
| Direct call with `[4], 0` | `[]` | Unhandled `ValueError: limit must be nonnegative`; exit 1 in the demonstrated command. |

The actual traceback contains local paths and line numbers; record yours rather than inventing identical text. The exception in the direct call points to core validation. The command-line adapter did not create the bad range policy. The minimal direct call removes the CLI as a necessary cause.

### 7.3 Inspect execution with the debugger

First open `reportkit/core.py` and note line numbers. In the fixture as written, line 4 is the range condition, and line 5 is the raise. Start a debugger on the CLI module:

```bash
python -B -m pdb -m reportkit.cli 0
```

At the debugger prompt type the following commands one by one (these are not shell commands):

```text
b reportkit/core.py:4
c
where
p limit
p type(limit)
p limit <= 0
p limit < 0
n
list
q
```

Expected key observations, also observed on the teaching runtime: at the range condition, `limit` is `0`, `type(limit)` is `<class 'int'>`, the old condition evaluates `True` and the intended negative condition evaluates `False`. After stepping, the next displayed source line is the `raise ValueError(...)` line. The stack includes `main` and `limit_rows`. If the breakpoint does not bind, verify the working directory and filename using `__file__`, then re-open the correct local file and adjust line numbers. A quit can interrupt execution; use the normal CLI reproduction for exit-status evidence, not the debugger's process status.

Record H1–H4 outcomes: token conversion succeeded, core validation selected the wrong branch, slicing was not reached, and JSON output was not reached. This proves the proximate cause for this controlled specimen, not the cause of an unobserved production incident.

### 7.4 Add a failing regression test before editing the core

Create `tests/test_regression.py` with the following complete test file. The expected values come from R2/C2/R5/C1, not the current implementation. Use a separate file so original tests remain protected. Subprocess commands are fixed argument lists, use the current interpreter, time out after five seconds and execute only this reviewed local CLI. The `cwd` anchors the intended import root.

```python
# tests/test_regression.py
import json
from pathlib import Path
import subprocess
import sys
import unittest

from reportkit.core import limit_rows


ROOT = Path(__file__).resolve().parents[1]


def invoke(token: str) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        [sys.executable, "-B", "-m", "reportkit.cli", token],
        cwd=ROOT,
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )


class RegressionTests(unittest.TestCase):
    def test_zero_nonempty(self):
        rows = [4]
        result = limit_rows(rows, 0)
        self.assertEqual(result, [])
        self.assertIsNot(result, rows)
        self.assertEqual(rows, [4])

    def test_zero_empty(self):
        rows = []
        result = limit_rows(rows, 0)
        self.assertEqual(result, [])
        self.assertIsNot(result, rows)

    def test_cli_zero(self):
        result = invoke("0")
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(json.loads(result.stdout), [])
        self.assertEqual(result.stderr, "")

    def test_cli_positive(self):
        result = invoke("2")
        self.assertEqual(result.returncode, 0)
        self.assertEqual(json.loads(result.stdout), [4, 1])
        self.assertEqual(result.stderr, "")

    def test_cli_negative(self):
        result = invoke("-1")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("limit must be nonnegative", result.stderr)

    def test_cli_malformed(self):
        result = invoke("abc")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("abc", result.stderr)
```

```bash
python -B -m unittest discover -s tests -v
```

Observed before the correction: 13 test methods ran, one assertion failure (`test_cli_zero`, status mismatch), two errors (`test_zero_nonempty`, `test_zero_empty`, unexpected `ValueError`), ten passing methods. Distinguish a failure (assertion reports unmet expectation) from an error (unexpected exception during a test). Both are legitimate red evidence here. If test discovery collects zero methods or fails to import the package, fix the test environment first; that is not evidence that the defect was detected. An unexpected timeout also needs investigation rather than being counted as the desired red result.

### 7.5 Correct the smallest justified condition

In `reportkit/core.py` change only the predicate on the range check. The complete resulting implementation is:

```python
# reportkit/core.py — corrected guided implementation
def limit_rows(rows: list, limit: int) -> list:
    if type(limit) is not int:
        raise TypeError("limit must be an integer")
    if limit < 0:
        raise ValueError("limit must be nonnegative")
    return rows[:limit]
```

Re-run the entire suite, not only the previously failing tests. Then verify the boundary behavior directly and inspect the diff.

```bash
python -B -m unittest discover -s tests -v
python -B -m reportkit.cli 0
python -B -m reportkit.cli -1
python -B -m reportkit.cli 2
git status --short
git diff --check
git diff -- reportkit/core.py
git diff --exit-code -- tests/test_existing.py
```

Observed after correction: all 13 methods pass. Zero prints `[]` with exit 0; the negative still emits the same diagnostic and exits 2; two still prints `[4, 1]`. The original test file has no tracked diff. Recalculate its SHA-256 using the earlier command and compare against your own recorded hash. `git diff` without additional options does not include untracked files; `git status --short` should show the new regression test file as untracked until you stage it. Read the complete added file before staging.

The small source diff should be:

```diff
-    if limit <= 0:
+    if limit < 0:
```

No change is needed to exception type/message, CLI formatting, import path or signature. The CLI output change is an intended bug fix, not a refactor. The new test file adds evidence for the intended contract. It would be misleading to call the entire change behavior-preserving.

### 7.6 Check whether the new tests actually protect the correction

Before committing, temporarily restore the faulty operator **only in this disposable fixture** by editing the line back to `<=`. Keep the existing and regression tests intact. Predict the result, run the entire suite, record the expected red outcome, and restore `<`. This controlled mutation is a sensitivity check; it is not a mutation-testing campaign and cannot prove that the tests catch all possible bugs. Do not change assertion values or suppress exceptions to achieve green. If you cannot restore the corrected line confidently, compare against the exact corrected implementation above. Re-run all tests and repeat the original test hash check.

In the teaching run, the mutation reproduced the same one assertion failure and two errors, and restoration returned all 13 methods to passing. This rules out the particular mistake of having a zero-limit regression test that never reaches the core. It does not establish coverage of every type or invalid caller outside the supported domain.

### 7.7 Review, stage and commit

```bash
git add reportkit/core.py tests/test_regression.py
git diff --cached --check
git diff --cached --stat
git diff --cached
git diff --cached --exit-code -- tests/test_existing.py
python -B -m unittest discover -s tests -v
git commit -m "Accept zero limit while preserving negative validation"
git status --short
git log -2 --oneline
git show --stat HEAD
```

The staged diff must contain exactly the core change and new regression file. A clean final status, the two commits and the test result together establish the state of this local exercise. They do not establish production readiness. If the status shows unrelated modifications, inspect them before proceeding; do not use indiscriminate staging, reset or deletion to conceal them. If a commit needs correction, work on a new local commit or use an appropriate reviewed recovery procedure from File 06, not a forced update of shared history.

### 7.8 Optional alternate test runner

If pytest is already installed and its plugins/configuration are trusted, the same `unittest.TestCase` tests may be collected by pytest. Run from `guided`:

```bash
python -B -m pytest -p no:cacheprovider tests -q
```

This is optional; `unittest` is the mandatory runner. In the teaching environment with pytest 9.0.2, the corrected suite passed 13/13 with the alternate runner. A different runner can report subtests differently or load configured plugins. Record runner versions and collection counts; compare behavior rather than assuming identical output formatting. Do not install new packages simply to reproduce the optional path. A static checker may flag annotation precision or a style tool may prefer a different type-check idiom; neither overrides the explicit exact-type contract. If available and authorized, run the project's existing lint/type checks on the changed files and record actual results; do not introduce or disable rules merely to pass this lab. No particular lint or mypy result is claimed.

### 7.9 Guided evidence and acceptance

Retain the baseline and corrected hashes, the exact five reproduction commands and exit statuses, original test hash, debugger observations, red/green/mutated/restored outputs, final staged diff, and a short line-by-line defence in your own words. Demonstrate R1–R7 and C1–C2 using the two test files plus source review. Explain why negative slice behavior is not a suitable validation mechanism. Explain why no new dependency or CLI fix was needed. The lab is accepted as a guided exercise only when the original tests remain unchanged, the zero regression is reproduced then corrected, the mutation is detected, the final workspace has the intended state, and you can answer a new prediction about the function without rereading the worked explanation. The independent assessment is still required.

## 8. Independent timed lab — paging a report

This is the central independent exercise. It deliberately changes the function, the shape of the contract and the required reasoning. Do not use the guided source as a search-and-replace recipe. Close the previous solution before beginning. The fixture is already created at `debug-lab/practice`; no additional source download is necessary. The answer is not supplied. Use the same evidence-first method, but design your own tests and implementation. The given fixture is a synthetic local program, not an unknown downloaded dependency.

**Difficulty:** intermediate to advanced within Module 23. **Suggested timebox:** 60 minutes (50 minutes investigation/implementation, 10 minutes technical defence), extend if necessary after recording your original attempt. Speed is secondary to correctness, evidence and understanding. **Prerequisites:** Sections 1–7 and File 09 protected-test review. **Tools/environment:** selected Python 3.13.x, standard-library tests, Git, plain editor and debugger; no AI, network, new dependency or build. A mentor may supply a holdout case only after the main work. The task intentionally provides a minimal API instead of a CLI so you must derive your own minimal direct repro and cannot simply replay the guided CLI commands.

### 8.1 Problem and agreed contract (version A)

The reporting library selects a page from an in-memory list. `page_rows(rows, offset, size)` selects up to `size` elements starting at `offset`, preserving order and duplicates. Offsets are zero-based. The supported input is a built-in list. The two numeric arguments must be exact built-in integers; validate `offset` type first, then `size` type, then offset range, then size range. The offsets allowed are the closed interval from zero to `len(rows)`, inclusive. At the end of the list there is an empty page, including the empty-input case with offset zero. Size must be positive in version A. Out-of-range offsets raise `ValueError("offset outside rows")`. Invalid sizes raise `ValueError("size must be positive")`. Exact type messages are defined by the existing fixture. An oversized size returns all available rows, a shallow new outer list. Never mutate the input, perform I/O, or allocate a result proportional to the requested size if fewer elements remain. Invalid input must not be silently clamped. The public signature and error precedence are stable. No CLI, API service, packaging or installation work is requested.

| Requirement | Example or acceptance criterion (version A) |
|---|---|
| P1: select ordered page | `page_rows([4,1,4,9], 1, 2)` → `[1,4]`. |
| P2: final offset and empty input valid | `page_rows([4], 1, 2)` → `[]`; `page_rows([], 0, 1)` → `[]`, new outer list. |
| P3: oversized page | `page_rows([4,1,4], 1, 10**100)` → `[1,4]`. |
| P4: reject invalid offset and size | Offset `-1` or greater than length: offset error. Size `0` or negative: size error, provided preceding checks pass. |
| P5: exact integer types and error precedence | Offset bool/string/subclass rejected; size bool/string/subclass rejected; when both invalid, offset type error wins. |
| P6: preserve input, shallow copy | Selected elements retain identity; output list object is new; input length and ordering unchanged. |
| P7: scope and compatibility | Same signature, no dependencies, no external side effects, no changes to original tests. |

Version A describes intended behavior, not a claim that the starting implementation already satisfies it. The issue report is: “Paging an empty report or requesting the final offset yields an error instead of an empty page.” Determine the direct cause. A green existing suite is not enough. Identify which requirements are covered and which are absent, including error precedence. Do not change the requirements to match the code.

### 8.2 Separate requirement change (version B)

Only after version A has been corrected and reviewed in its own commit, a product owner authorizes an additional requirement: size zero is now valid and returns a fresh empty list for **every valid offset**, while a negative size remains invalid. The negative error message changes intentionally to `size must be nonnegative`; all other error messages and validation precedence are unchanged. This is a versioned contract change, not part of the original defect fix. Add tests derived from this requirement (including the version A positive case, zero with empty and nonempty inputs, invalid offset with size zero, and negative size). An invalid offset must still be rejected when size is zero; an invalid type must still be rejected. The original six-method suite does not specify the old zero policy by assertion, and may remain unchanged; your new version-A test that explicitly asserts rejection of zero **must be updated intentionally** to represent version B, with a change note and review evidence. Do not preserve a superseded assertion by skipping it, or silently rewrite tests without a requirement record. All unaffected version-A tests must remain unchanged.

This requirement change tests whether you can distinguish legitimate updating of an obsolete test from gaming the suite. The requirement delta and traceability record are the authorization; passing tests alone are not authorization. If you prefer a separate version-B test file, remove only the superseded version-A test in the same reviewed requirement-change commit, with the replacement evidence; preserve the original baseline file.

### 8.3 Tasks and timebox

Start in the `practice` directory (from `guided`, `cd ../practice`). Initialize it locally using the same new-repository commands as Section 7.1, with a different initial commit message; capture the original test-file hash, revision and import origin. Do not copy the guided regression tests wholesale: they target a different interface. Expected initial result: six passing existing methods. Write a short manual oracle and record a failing direct reproduction for the issue. Then:

| Suggested elapsed time | Work and evidence |
|---|---|
| 0–8 min | Read contract before implementation, run baseline tests, record versions, revision and exact import origin. Identify component boundaries. |
| 8–18 min | Reproduce, form at least two hypotheses, write a discriminating probe, inspect types and branch decisions with a debugger or manual trace verified by a run. |
| 18–30 min | Add independent version-A regression tests. Run red. Repair only the localized defect; compare full results. Record why the chosen implementation is preferable to an alternative. Commit the fix with the test file. |
| 30–42 min | Read the version-B delta. Update only authorized obsolete expectation(s), add independent failure/normal/boundary cases, obtain red evidence, make the new change and rerun all tests. Commit separately. |
| 42–50 min | Reintroduce one known wrong condition or another benign deliberate mutation locally, predict which test fails, run it, restore final code, retest and check original test hash. Review staged/committed diffs and remove temporary debugging code. |
| 50–60 min | Without AI or guided answer, defend every changed line, predict a reviewer-selected unseen input, explain trade-offs, list limitations and, if asked, implement a small new variation on a disposable branch. |

Do not consult the hints until you have made your first hypothesis and prediction. If you need a hint, record its level. Level 1: compare the allowed interval in the problem with the actual range observed at the breakpoint. Level 2: separate validation of argument type, bounds and the actual selection; determine which of those stages was reached. Level 3: draw a table for offsets `0`, `len(rows)-1`, `len(rows)`, `len(rows)+1`, and `-1` using a nonempty list; add an empty list row. Compare the decisions in the program with the required decisions. These hints guide investigation but do not give the replacement implementation or finished tests. If you still cannot solve it, record the exact gap and revisit the relevant Python/debugging lesson instead of using an AI-generated solution as independent evidence.

### 8.4 Validation and final defence

Use `python -B -m unittest discover -s tests -v` throughout. You choose names, number of test methods and parameterization. Each original test should pass after both changes. The independent suite must test the newly valid boundary for version A and the zero-size rule for version B, distinguish TypeError/ValueError, verify precedence when multiple inputs are invalid, check identity and input mutation, and verify an oversized count. Prove that a specific wrong implementation is detected and that restoration passes. Do not claim a fixed number of independent tests or an expected exact traceback: you are responsible for those decisions. No build/install test is needed for the local module, but an import-origin check is needed. If lint and static checks are part of your authorized environment, run them without changing their policy; otherwise record “not run.” Use the same selected interpreter and environment in all runs. If a debugger is unavailable, record a manual trace plus a controlled observation, not a fabricated debugger transcript.

Expected deliverables: two scoped commits beyond the initial baseline, original test integrity hash, requirements A/B and test traceability, before/after evidence for each step, mutation evidence, diff review, a short decision record and a technical defence. The reviewer should select at least one novel input after seeing your final solution, preferably from a requirement class not already exercised verbatim. They should independently calculate the oracle and run their own retained test without letting you modify it. The supplied examples are practice cases, not hidden tests. Without a reviewer, you may do self-assessment and mark unseen-case verification pending; do not label it passed. If the reviewer sees a failure, reproduce it and repair it in a new reviewed commit, then repeat the defence. The reviewer's control of the assessment artifact matters more than secrecy alone.

### 8.5 Cleanup and recovery

Record evidence outside the disposable worktree before deletion. Keep both repositories until the assessment is reviewed. Confirm `git status --short`, original file hashes and the intended final commits. If a local edit has gone wrong, inspect `git diff` and restore only a known fixture file from a recorded revision after saving any wanted work. A history-changing operation is unnecessary for the exercises. When finished, close debugging sessions and remove only the `debug-lab` directory and the setup script you created in your scratch location, after checking its absolute path and retaining your evidence. Do not run a recursive delete against a user project, home directory or shared folder. No external changes need rollback.

## 9. Engineering defence beyond a toy boundary bug

### 9.1 Independent explanation under change

A reviewer needs to know whether you understand the implementation deeply enough to maintain it. An explanation is useful when it predicts behavior before execution, not when it paraphrases a line after seeing a green test. Use this sequence for each diff: read the requirement; trace the normal path, boundary, failure path and state transition; describe the smallest acceptable alternative; predict a counterexample to that alternative; show the test that makes the difference observable; then state what was not established. If you cannot explain a helper, inspect it and verify its assumptions before accepting it. If the diff uses a library API you cannot justify, look at the installed source and documentation using File 11 techniques. If the diff changes a public error or return type, search its callers and check compatibility. A confident answer without evidence is not a defence.

Ask a reviewer to challenge your assumptions instead of asking them merely to repeat your solution: What happens if the input is empty? Which exception is observed if two arguments are invalid? Which layer owns validation? What is the effect of moving the type check below the range check? Would a refactor to a generator preserve evaluation order, result identity and caller expectations? Could a performance optimization return the original list instead of a copy? Why would a test that asserts only equality miss that? Which part of the current contract permits or prohibits each alternative? If you cannot answer, reproduce the unknown rather than improvising a claim.

### 9.2 Evidence for architecture and trade-offs

An architecture decision is defendable when its goals, constraints, alternatives, rationale and consequences are explicit. A predicate fix in the core needs little architectural change, but the reasoning is still architectural: all consumers should use the same domain policy; CLI parsing and presentation remain adapter concerns; the core remains independent of environment and I/O; no package or release metadata changes are justified. If a correction changes external interfaces or schema, the scope expands: plan caller migrations, compatibility windows, versioning, operational rollout and rollback with owners. Do not claim a one-line patch is low risk without checking the blast radius. A central function with many callers can have a wider impact than a large internal-only change.

Use an abbreviated decision record when the trade-off matters:

```text
Decision ID: DEBUG-___
Status: proposed / accepted locally / rejected / superseded
Context and requirements:
Observed discrepancy and evidence:
Options considered:
Decision and why it is the smallest viable one:
Compatibility and side effects:
Verification and mutation / counterexample:
Residual risks, non-goals and follow-up owner:
```

For the guided case, a local predicate correction is simpler than moving domain validation to the CLI. For the independent task, decide whether keeping the existing count computation, simplifying slicing or introducing a helper is justified. Evaluate whether a change preserves error precedence, large-size behavior, list identity and maintainability. Do not introduce a new abstraction merely because a generated implementation suggested it. This is an assessment of engineering reasoning, not of adherence to one predetermined code shape.

### 9.3 Troubleshooting and failure classes

| Observation | Likely next investigation (not automatic cause) |
|---|---|
| All existing tests pass but reported input fails | Find missing requirement coverage and build a focused reproducer. |
| New test fails to import | Confirm interpreter, directory, module path, package identity and test discovery. Do not count infrastructure failure as red regression evidence. |
| Debugger stops at unexpected file | Check imported source path and line mapping; another installation may shadow local code. |
| Both baseline and candidate fail | Separate environment or existing defect from a candidate regression; collect same-condition evidence. |
| Test fails intermittently | Capture seed/time/order/environment, repeat under bounded trials; look for uncontrolled state. A single green rerun is not a fix. |
| Negative input now succeeds after a zero fix | Re-check error and range contract; do not hide the failure by weakening the test. |
| Output equal but object identity differs | Determine whether copying or aliasing is part of the API contract; use identity and mutation assertions. |
| Unexpected exception disappears after broad catch | Reproduce the original exception; establish expected error handling at the correct boundary. Silence is not correctness. |
| No diff but behavior changed | Verify revision, interpreter, configuration, import origin, untracked files and runtime inputs. |
| Protected test hash changed | Stop acceptance; inspect actual diff and trusted reference. Restore original unless an explicit authorized test change applies. |
| Test runner reports zero tests | Correct discovery/selection; a successful process exit without the intended collection is insufficient evidence. |
| You cannot explain a material line | Record a knowledge gap, inspect local source/docs and practice the concept before acceptance. |

### 9.4 Independent debugging in larger systems

| Domain | Example of a symptom | Evidence-first approach and limits |
|---|---|---|
| Python SDK / API | A valid zero page size is rejected | Verify public contract and caller compatibility, reproduce on pinned version, distinguish core validation from transport translation. |
| Backend service | Valid input returns an incorrect status | Reproduce in an authorized local test, inspect request schema and domain exception mapping, check error response contract and auth boundary. Never change production data to get a repro. |
| Data pipeline | Empty partition causes a job failure | Record input schema and partition state; use synthetic records, trace transform and sink boundaries, test row counts/order/null handling and retry semantics; avoid duplicate writes. |
| ML training / serving | Batch size or feature-shape boundary fails | Verify shape/dtype assumptions at the real component boundary, version data and configuration, reproduce with a small synthetic dataset, compare exact or justified tolerance criteria and check train/serve parity. No model quality improvement can be inferred from a single unit test. |
| GenAI or agent application | Empty tool result triggers invalid state transition | Use recorded synthetic tool responses, validate schemas, authorization and error handling; separate deterministic surrounding logic from stochastic model evaluations. Do not grant new permissions merely to obtain a successful run. |
| MLOps / AI infrastructure | A rollout fails on a new runtime | Pin revision and runtime identity, read logs and health checks, reproduce in a staging environment, document rollback prerequisites and check resource/latency budgets. Escalate privileged production access. |

These are transfer scenarios, not implemented production systems. Advanced distributed tracing, vulnerability investigation, performance benchmarking, statistical evaluation and agent security belong to their owning disciplines. Apply the same epistemic discipline to every domain: a test establishes an observed property under specific conditions; a plausible AI explanation is a hypothesis until checked. A correct fix can still be unsafe to deploy if compatibility, operational readiness or authorization is unresolved.

## 10. Independent practice ladder

Use only disposable local source and fixed synthetic inputs. Each task is tied to this lesson; choose the same approved Python/Git environment and preserve baseline tests. For small standalone functions, create a new scratch directory with one source file and one `test_*.py`, run standard-library discovery from that directory, and remove only that scratch after retaining evidence. No packaging, install, network or external resources are needed. Optional existing lint/type checks are conditional, not a mandatory new installation. For all tasks: write expected values before execution, observe a red result where appropriate, test normal/boundary/invalid and failure behavior, review changes and explain residual limitations. Do not read an AI solution. The tasks specify contracts, not implementations of their fixes.

### Exercise 1 — Reproduce and explain a wrong calculation (beginner)

**Purpose:** separate symptom, hypothesis, root cause and test oracle. **Prerequisites:** functions, integers, conditionals and `unittest`. Create `amount.py` with the starter below. Supported `price_cents` and `quantity` are nonnegative exact integers; invalid input is outside the task contract. The required result is price multiplied by quantity, including zero. No I/O or dependencies. The current function returns an incorrect result for a small nonzero input.

```python
# amount.py — intentionally defective starter
def total_cents(price_cents: int, quantity: int) -> int:
    return price_cents + quantity
```

Create a reproducer and `test_amount.py`; test `(250, 3) -> 750`, `(250, 0) -> 0`, `(0, 3) -> 0`, `(1, 1) -> 1`, and a larger nonnegative integer pair. Invalid-input handling is not requested; explicitly state that it is outside the contract rather than silently defining a new rule. Predict the incorrect result, identify the expression that causes it, propose a minimal correction and compare against a more complex alternative. Hint: distinguish unit price from total price. Deliver before/after results, test output, one-line diff, and a statement of the accepted domain. Acceptance: correct normal and boundary results, no unrelated policy changes, independent explanation and clean scratch recovery. Do not implement a solution before attempting the prediction yourself.

### Exercise 2 — Preserve error precedence (intermediate)

**Purpose:** verify consequences of changing validation order. **Prerequisites:** exception types, exact-type guards, test design. Create `validation.py` and `test_validation.py` in a fresh scratch directory with the starter below. The interface `reserve(count, capacity)` accepts exact built-in integers with nonnegative count and capacity; count must not exceed capacity. Validate count type, capacity type, capacity range, count range, then count/capacity relationship, in that order. Return remaining capacity. Error types/messages are as shown in the starter; when both arguments are invalid, the mandated precedence controls. The implementation has a validation-order defect. Do not change the signature or add a dependency.

```python
# validation.py — intentionally defective starter
def reserve(count: int, capacity: int) -> int:
    if type(count) is not int:
        raise TypeError("count must be an integer")
    if count < 0:
        raise ValueError("count must be nonnegative")
    if type(capacity) is not int:
        raise TypeError("capacity must be an integer")
    if capacity < 0:
        raise ValueError("capacity must be nonnegative")
    if count > capacity:
        raise ValueError("count exceeds capacity")
    return capacity - count
```

Examples: `(2, 5) -> 3`, `(0, 0) -> 0`, `(5, 5) -> 0`, `(-1, "x")` must report the capacity type error, `(-1, -1)` must report the capacity range error, `(True, 5)` the count type error, `(6, 5)` the relationship error. Start with a baseline characterization of one valid case. Add tests from the stated precedence rather than from the source; fix the smallest relevant sequence, and explain why moving all validation into one combined condition is less informative or could alter precedence. Hint: draw the checks as ordered gates, then trace two invalid arguments. Evidence: exact exception type and message, red/green outcomes, no changes to the stated public interface, original valid case preserved, one sensitivity check and a manual defence. Cleanup as described in Section 8.5.

### Exercise 3 — Investigate a copied-versus-aliased result (intermediate)

**Purpose:** expose a logical defect with no exception. **Prerequisites:** list identity and mutable objects. Create `selection.py` and tests with the following starter. Contract: for a built-in list and exact nonnegative built-in integer count, return a new shallow list containing the prefix. Negative count raises `ValueError("count must be nonnegative")`; wrong type raises `TypeError("count must be an integer")`. All supported inputs are unchanged. No dependency or external effect.

```python
# selection.py — intentionally defective starter
def select(rows: list, count: int) -> list:
    if type(count) is not int:
        raise TypeError("count must be an integer")
    if count < 0:
        raise ValueError("count must be nonnegative")
    if count >= len(rows):
        return rows
    return rows[:count]
```

Use a small nested list and compare expected equality, outer identity and inner identity. Include a count less than length, exactly length, oversized, zero with an empty list, `True`, and negative. Demonstrate the problem by appending to the result in a test, not by changing external data. Write a regression assertion that distinguishes an equal list from the original object. Hint: a shallow copy and a deep copy have different identity contracts. Compare alternatives by explaining what each would do to nested values. Deliver a minimal correction and test evidence, including a counterexample to an alternative implementation. Acceptance: every contract case, no input mutation during the call, no unwanted deep copy and independent explanation of time/space trade-offs. Test and cleanup as above.

### Exercise 4 — Diagnose a CLI error boundary (intermediate)

**Purpose:** distinguish parsing, domain validation and presentation. **Prerequisites:** Section 7, argparse, subprocess and exit status. Start from the corrected guided repository on a new disposable branch or a copied scratch fixture. New requirement: preserve core R1–R7 and CLI C1/C2; add an optional `--compact` flag for successful list output only. With the flag, JSON separates items using a comma and no spaces; without it, existing formatting remains unchanged. Examples: `2 --compact` prints `[4,1]` followed by newline, `2` prints `[4, 1]`, `0 --compact` prints `[]`, `-1 --compact` and `abc --compact` preserve failure codes and stderr behavior. Do not modify `limit_rows` or original test files. No new dependencies. Derive tests for normal, boundary, unknown option, malformed input and negative count; assert actual stdout bytes or text where formatting matters. Hint: locate the boundary that owns presentation rather than validation. The feature is deliberately a requirement change, not a refactor; create a separate commit and explain every argument/parser or serialization change. Evidence: failing feature test, passing old and new tests, original file hashes, diff and independent manual demonstration. No completed code is given. Clean up only the disposable branch/workspace after review.

### Exercise 5 — Review a misleading success claim (advanced)

**Purpose:** connect File 09 with independent debugging. **Prerequisites:** Git diff, tests and trust boundaries. In a disposable copy of the corrected guided repository, create a simulated review proposal claiming that every contract is satisfied even though an oversized limit returns the original list, or that changes a protected assertion to accept the wrong result. Do not execute any unfamiliar agent output; construct only a fixed benign local mutation yourself and preserve the original test hash/manifest separately. Requirements remain R1–R7/C1–C2. Predict whether a value-only test would pass and whether identity or protection checks fail. Verify actual repository status, diff, collection and independent contract tests. Restore the original behavior and original protected tests and verify full green. Hint: a statement in a commit message is not evidence of a successful run. Deliver the claimed behavior, contradicted evidence, review comment, restored test integrity and a no-AI explanation. Acceptance: identify why a passing weak test is insufficient; prove the discrepancy without weakening tests or changing policy; no network or live agent, no hidden test claims. Do not retain the flawed candidate in any real project.

### Exercise 6 — Unseen modification and technical defence (advanced)

**Purpose:** demonstrate independent engineering competence rather than memorization. Use the `practice` lab only after your version-B commits are complete. Have a mentor privately choose a new bounded requirement or one valid unseen case from the existing public contract. A possible requirement *class* is an explicitly documented change in error precedence, a new upper bound, or a result formatting change at an adapter; the mentor must specify exact accepted inputs, outputs, errors, compatibility, scope and non-goals before you code. Do not ask the mentor for implementation. Predict the case, implement the smallest change on a disposable branch (if a new requirement), test red/green, defend the diff and reverse it safely if it was an experiment. Test unaffected behavior and a deliberate counterexample. Deliver a review note, actual test and revision evidence, limitations and reviewer sign-off. If no mentor is available, self-select a bounded variation and mark the unseen-review requirement pending. The independent solution, hidden test and assessment verdict are not provided in this file.

## 11. Lesson mini-project — independent debugging dossier

This mini-project integrates the guided methods but does not duplicate the scheduled module project. It remains a local exercise embedded in this lesson. No new permanent curriculum directories or files are required. Use the `practice` repository or a mentor-approved synthetic equivalent; if you use a different fixture, provide its starting source, initial contract and reproducible setup before beginning. All source data must be synthetic. The project does not require package release, hosted CI or production operations.

**Problem:** inherit a small utility with at least one existing behavior discrepancy, correct it independently, implement one separate approved requirement change, and defend your engineering decisions to another person. **Learning outcomes:** codebase orientation, behavior tracing, test design, safe refactoring distinction, version control, security/scope review, implementation alternatives, evidence integrity and independent change ownership. **Inputs:** a fixed baseline revision, requirement version A, requirement delta B, an approved Python/Git environment and protected baseline tests. **Outputs:** reviewed local implementation and two separate commits; independent test suite; decision record; reproducible evidence dossier. Preserve compatibility unless the requirement explicitly authorizes a change. Use the simplest existing dependency direction and avoid unnecessary abstractions.

Suggested execution stages: baseline and contract inventory; minimal repro; competing hypotheses and observation; red test; localized correction; full verification and commit; separate requirement change and tests; mutation sensitivity and restoration; diff review and independent defence; holdout case and remediation. A reviewer can reproduce each commit locally with the commands and exact hashes you record. Do not claim reproducibility for another platform or version unless actually tested. Do not fabricate a reviewer, run transcript, lint result or test count.

### 11.1 Proposed evidence record

Use a local Markdown note outside the candidate worktree. This is a learning record, not an official curriculum completion template.

```text
Task / authorized scope:
Baseline commit + import origin:
Python / OS / Git / runner versions:
Contract A and affected requirements:
Input and expected result (reasoned before execution):
Observed result, exit status, stderr / exception:
Hypotheses, predictions, probe, observed branch, conclusion:
Original test hashes and collection count:
Regression test and red evidence (why it is meaningful):
Fix revision, complete diff and per-hunk explanation:
Green evidence and unaffected contract tests:
Requirement B (authorized delta and version-A expectation changes):
Second red/green evidence and revision:
Mutation, detected result, restoration and final test run:
Alternative implementation, counterexample, decision:
Security/privacy/dependency/scope review:
Known limitations and unresolved risks:
No-AI session declaration and assistance/hints used:
Reviewer-selected unseen case, independent prediction and actual result:
Reviewer decision / gaps / remediation / recheck:
```

If a test suite passes but the protected file has changed, acceptance remains blocked until the change is understood and properly authorized. If you accidentally expose a real credential, stop the exercise and follow the authorized incident response procedure; do not retain it in a dossier. If you cannot reproduce the failure or explain the correction, report the gap and remediate rather than representing a provisional observation as a verified fact.

### 11.2 Acceptance and rubric

The following suggested 10-point rubric is a learning aid, not the official module completion gate. Each point is awarded only with evidence. A suggested practice target is at least 9/10 **and** all veto conditions satisfied. A score cannot override a failed safety or independence requirement.

| Criterion (1 point each) | Evidence |
|---|---|
| Contract and manual oracle | Correct expected values and versioned requirement delta. |
| Reproduction | Small failing case, exact command/revision/environment, actual output. |
| Hypotheses and root cause | Falsifiable alternatives, discriminating observation and correct causal explanation. |
| Independent regression tests | Red on baseline for the intended reason; meaningful assertions. |
| Minimal correction | Scope, architecture, compatibility and preserved unaffected behavior. |
| Separate requirement change | Explicit authorization; intentional expectation change and green verification. |
| Sensitivity and recovery | Detected mutation, restoration, clean final test run. |
| Test integrity and diff review | Original baseline protected, all material changes inspected, no hidden dependency changes. |
| Technical defence | Explain and modify independently; justify alternative with counterexample. |
| Reviewer-selected unseen case | Independent oracle, actual verification and reviewer decision. |

Veto conditions: no unauthorized external action or private-data disclosure; no unapproved dependency or execution; no deleted/weakened tests to obtain success; no unresolved functional requirement failure; no AI solution use presented as independent work; no fabricated execution/review evidence; no acceptance if you cannot defend the material changes. If any veto fails, remediate and reassess. If a reviewer or unseen case is unavailable, mark the relevant criterion pending and do not claim full independent mastery. A guided lab or assistant QA result cannot award these learner points.

## 12. Knowledge checks and assessment questions

Answer from memory before consulting the relevant section. For each question, state the mechanism, not just a definition. For prediction questions, calculate the answer first and verify in a local interpreter only afterward. For the assessment scenarios, write your own code and tests. These are questions, not an answer key for independent work.

### Foundations

1. Distinguish a symptom, a hypothesis and a root cause with an example.
2. Why can a green baseline suite coexist with a reproducible defect?
3. What information makes a reproduction useful to another engineer?
4. Why should you reason from the requirement before reading an implementation?
5. What is the difference between a characterized behavior and an intended behavior?
6. What does a traceback establish, and what does it not establish?
7. What is the difference between a return value and a process exit code?
8. Why does a type annotation alone not validate input at runtime?

### Tracing and prediction

9. Predict the behavior of `type(False) is int` and `isinstance(False, int)`; explain why the distinction matters to an exact-type contract.
10. Explain the difference between slicing with zero and slicing with a negative end index.
11. If a test compares two lists using equality only, what identity-related contract violation can it miss?
12. How can you establish that an imported module comes from the intended local workspace?
13. A CLI reports a handled `ValueError` without a traceback. How do you distinguish parsing from core validation?
14. What does stepping over a condition reveal that printing its source code alone does not?
15. Why is a debugger expression not necessarily a read-only observation?
16. What evidence would refute a hypothesis that the failure occurs in serialization rather than in a core function?

### Verification and engineering decisions

17. Explain why a regression test should be observed red before the correction.
18. Distinguish a unittest assertion failure from an unexpected test error.
19. Why should a full relevant suite run after a targeted test passes?
20. How do you check that a mutation test was detected for the expected reason?
21. What must you verify before concluding that an original test file was not changed?
22. Why does a hash comparison not enforce security isolation?
23. Why is a bug fix different from behavior-preserving refactoring?
24. Under what circumstances is it legitimate to change an existing test expectation?
25. How would you defend a decision not to introduce a new helper or dependency?
26. What checks are needed if a patch changes an exception type or public signature?
27. What risk does broad exception handling introduce in a debugging patch?
28. Why can two implementations agree in differential testing and both be incorrect?

### Independent defence and transfer

29. A developer claims a test passed but the collection count dropped. What do you inspect first and why?
30. Explain how you would distinguish a production-like data-pipeline failure from a synthetic local reproduction without claiming that the latter verifies deployment.
31. For an ML serving boundary defect, identify at least three versioned inputs or artifacts needed to reproduce it.
32. How would you test deterministic application logic that consumes a nondeterministic model response without granting extra tool permissions?
33. A reviewer asks you to change a new requirement under a no-AI timebox. What evidence makes the result an independently demonstrated skill rather than a copied solution?
34. Explain why a tool's successful execution, an AI explanation and actual learner mastery are three different categories of evidence.
35. A proposed correction passes value-based tests but changes output element identity. How should you determine whether the change is acceptable?
36. If a reviewer supplies a novel failure after your implementation passes all visible tests, what is the safe process for investigating and repairing it?

### Worked checkpoints for the guided method only

If the core receives exact integer zero but throws before reaching slicing, the observed token conversion succeeded and the failing branch is in core validation. If restoring the wrong condition makes a regression test fail again, that test is sensitive to the specific regression; it is not proof of universal correctness. An unchanged test hash indicates byte equality relative to the recorded reference; it does not prove that reference is trusted, that the runner executed the test or that the suite covers every requirement. For the independent tasks, derive your own implementation and defence before requesting feedback. Do not grade yourself solely by comparing prose with these checkpoints.

## 13. Exit and next learning activity

You should now be able to investigate unfamiliar Python code using manual reasoning, controlled reproduction, state inspection, independent test oracles, scoped changes and reviewable evidence. The most important question is not “Can I generate a fix?” but “Can I explain, modify, verify and maintain this fix independently?” Record weaknesses in requirements interpretation, Python semantics, debugger operation, test design, Git or architectural reasoning and revisit the owning lesson before attempting the module gate.

The next scheduled curriculum artifact is the module's integrated legacy-code review and AI-assisted refactoring project, not another SC04 theory topic. Use the preceding ten theory files and this lesson as prerequisites. The module project and its separate completion gate own the integrated acceptance process. Do not infer completion merely from reading all eleven theory files, running a guided demonstration, or possessing an AI-generated review report.
