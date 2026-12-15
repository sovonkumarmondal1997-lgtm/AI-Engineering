# 19.10 — Exception Groups and `except*`

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C06-Concurrency, Parallelism and Performance Engineering  
> **Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
> **Subcategory:** SC04-Asyncio-Coroutines-and-Structured-Concurrency  
> **Scheduled position:** 12/37 category; 12/21 module  
> **Runtime baseline:** CPython 3.13, standard library only.  
> **Estimated study time:** 4–6 hours, excluding prerequisite repair and optional cross-version verification.

## 1. Purpose and learning outcomes

Imagine a document ingestion service that requests metadata, validates records and retrieves storage objects concurrently. One child reports an invalid schema; a second operation fails while releasing its resources. The request owner needs both failures to understand what went wrong. Raising only the first error could hide an important cleanup defect. Conversely, returning an array of error strings could falsely suggest that every scheduled operation reached a terminal business outcome.

This file completes SC04 by teaching the representation and selective handling of multiple exceptions. The preceding file introduced TaskGroup as an ownership boundary. Here the boundary's error output becomes the subject of study. This is a Python language and reliability lesson, not another implementation of thread pools, queues, HTTP retries or performance profilers.

By the end, you should independently be able to:

- Distinguish one failure, chained failures, a group of failures and typed partial results.
- Construct and inspect `ExceptionGroup` and `BaseExceptionGroup` and explain their inheritance and constructor constraints.
- Trace nested matching, split a group without discarding context, explain the difference between immediate children and leaves, and account for repeated leaf occurrences.
- Use `except*` to handle selected types while unexpected errors propagate; distinguish handler failure, bare re-raise and unmatched errors.
- Read a grouped traceback, including causes, notes and nested branches, without exposing secrets.
- Explain why the number of errors in a TaskGroup is not necessarily the number of failed or scheduled jobs.
- Distinguish retry candidates from invalid data and unexpected faults; implement an explicit finite partial-result policy without suppressing cancellation.
- Test error types, multiplicity, hierarchy, ownership and diagnostic metadata using deterministic fixtures and independent expected results.

Study in this order: §§2–6 foundations and prediction; §7 environment; §§8–10 guided labs; §11 test and mutate; §§12–13 troubleshooting and engineering decisions; §§14–15 independent practice and assessment. Do not skip the independent work merely because the supplied tests pass.

## 2. Prerequisites and readiness

| Dependency | Required ability |
|---|---|
| C02 exception hierarchy | Explain `raise`, `try/except/else/finally`, exception subclass matching, cause/context and bare re-raise. |
| 19.07 and 19.08 | Explain coroutine execution, awaiting, event-loop ownership and nonblocking coordination. |
| 19.09 | Use a TaskGroup, propagate cancellation, distinguish fail-fast from partial results and use a finite timeout. |
| 19.05 | Understand why event-controlled tests are more reliable than assumed scheduling. |
| Stage-level testing skills | Run a Python script and unittest, read a traceback, write an independent expected result. |

Readiness check: without executing code, explain what `except ValueError` does when a `TypeError` is raised, why `finally` executes during unwinding, and why an ordinary child failure cancels unfinished TaskGroup siblings. Explain why `CancelledError` is normally re-raised. Write a small ordinary exception example if necessary; review the prerequisite instead of guessing. You need no native toolchain, network access or third-party package for this lesson.

## 3. From a single error to an exception tree

### 3.1 What multiple failures mean

An exception is a Python object representing abnormal control flow. Raising it stops ordinary execution at that point and looks for a matching handler as the stack unwinds. A `raise` statement has one exception object as its payload. That object can contain a tree of exceptions. PEP 654 introduced group objects and starred exception handlers in Python 3.11 so several errors could be communicated through a single propagation boundary without losing their identity.

An exception group is not a concurrency primitive. You can construct one synchronously, for example after validating three independent fields and collecting all validation failures. Concurrent libraries can construct one when multiple children actually fail. A group does not schedule tasks, retry jobs, roll back a transaction, prove completion or guarantee that failures were simultaneous.

Distinguish the following representations:

| Representation | Meaning | Example |
|---|---|---|
| Single exception | One raised object | Invalid record |
| Cause or context chain | Relationships between errors | A parsing error translated into a domain error |
| Exception group | Several errors represented in a nested container | Validation failure and storage failure |
| Typed outcome | A deliberately classified business result | Missing record, retry candidate, successful value |
| Cancellation | Request to terminate cooperative work | Client disconnect or sibling failure |

A cause chain and a group can coexist. A nested branch may carry a cause, and a leaf may have its own traceback, notes and causal links. A diagnostic walker must decide which graph it traverses. Walking the structural children of a group is not equivalent to walking every cause or context.

### 3.2 Group hierarchy

```text
BaseException
├── BaseExceptionGroup
│   └── ExceptionGroup (also inherits Exception)
├── Exception
│   ├── ValueError
│   ├── OSError
│   ├── TypeError
│   └── ...
├── asyncio.CancelledError
├── KeyboardInterrupt
└── SystemExit
```

The diagram depicts relationships, not the complete method resolution order. `ExceptionGroup` inherits both `BaseExceptionGroup` and `Exception`. The constructor `ExceptionGroup(message, excs)` accepts a nonempty sequence of exceptions derived from `Exception`; a base-only exception such as `asyncio.CancelledError` cannot be included. `BaseExceptionGroup(message, excs)` allows base exceptions too. When you construct the built-in `BaseExceptionGroup` with only ordinary exceptions, Python chooses an `ExceptionGroup`. A base group containing cancellation or another base-only error is not caught by `except Exception`.

| API | Contract | Common trap |
|---|---|---|
| `ExceptionGroup(message, excs)` | Nonempty ordinary exception sequence and string message | Passing cancellation or an empty list |
| `BaseExceptionGroup(message, excs)` | May contain base exceptions; automatic choice for all-ordinary input | Assuming result must have exact base-group type |
| `.message` | Read-only group message | Parsing `str(group)` for job identity |
| `.exceptions` | Read-only tuple of immediate children | Treating children as all leaves |
| `.subgroup(condition)` | Matching tree or `None` | Forgetting that predicates also examine group nodes |
| `.split(condition)` | Pair `(matching, remaining)`, either possibly `None` | Ignoring remainder |
| `.derive(excs)` | Construct same-message replacement; subclasses may override | Losing custom group type or metadata |
| `.add_note(text)` | Append a string diagnostic note | Putting credentials or raw customer data in notes |

The tuple prevents direct replacement of a child via indexing. The leaf objects themselves are not immutable. Do not infer isolation, deep copying, or thread safety from this structure. Group construction does not actually raise the children. A constructed but never raised leaf may lack its own traceback; its group's traceback records the actual raise site of the group. When actual task exceptions are aggregated, they retain diagnostic frames from their execution.

### 3.3 Nested structure and logical accounting

```text
pipeline (root: 2 immediate children)
├── validate (2 children)
│   ├── ValueError: bad input
│   └── TypeError: bad schema
└── storage (2 children)
    ├── OSError: disk
    └── ValueError: bad index
```

There are three group nodes and four leaf occurrences, not two failures just because `len(root.exceptions) == 2`. A recursive traversal visits group nodes and then their immediate children. A leaf is a non-group exception in this structural tree. The grouping messages carry stage-level context; a flat list of leaf types cannot substitute for the original tree. Identical messages may correspond to distinct errors, and the same exception object can occur multiple times. Counting by `set` loses multiplicity.

Let L(G) denote the multiset of structural leaf occurrences of G. For one successful split into matching M and remainder R, define L(None) as empty. Then L(G) = L(M) + L(R), where plus means multiset addition. In the example, selecting `ValueError` produces two matches and two residual leaves: 4 = 2 + 2. Both stage branches remain in each result if they contain a matching leaf. This invariant applies to partitioning the original group, not to a handler that raises additional errors or converts results.

For a finite acyclic tree with N node occurrences and height H, a full depth-first walk visits O(N) nodes, with O(H) recursion stack excluding output. A materialized list of all leaves adds O(L) references; a multiset of signatures adds O(U) distinct keys plus the storage for formatted strings. These are algorithmic estimates, not measured CPython allocations. Deep or broad trees may be expensive to walk or render. The guided helper is intentionally recursive for a small trusted fixture; do not use it unbounded on arbitrary input. Python recursion limits, formatting costs and exception subclasses with expensive `__str__` matter in a real service.

## 4. Ordinary `except` versus `except*`

### 4.1 Match the object or its contents

Ordinary `except` matches the raised object by its exception class hierarchy. If a group containing a ValueError is raised, `except ValueError` does not match that group. `except ExceptionGroup as error` catches the whole ordinary group, as does `except Exception` for an ordinary group; `except BaseExceptionGroup` can catch both group kinds. An ordinary try selects the first matching clause. This is useful for an outer error boundary that records the complete tree and re-raises it unchanged.

With `except* ValueError as matched`, Python examines the contained exceptions, recursively dividing a group into matching and nonmatching subtrees. Each matching handler executes at most once for that clause, with the subgroup rather than once per leaf. A second handler receives only the unmatched remainder of the original group. Matching uses exception class inheritance, so a specific subclass should normally precede its broader superclass. For example, `except* FileNotFoundError` before `except* OSError` separates missing files from other operating-system failures. It does not establish that either category is safe to retry.

A matching ordinary non-group error is temporarily wrapped as a group with an empty message, so the handler can use the same subgroup interface. An unmatched non-group exception still propagates as the original kind of exception. This is not a mechanism for converting all exceptions into groups everywhere.

### 4.2 Execution algorithm

```text
raise original tree
    |
    v
split by first except* type --> nonempty match: run handler once
    |
    v (original unmatched remainder)
split by next except* type  --> nonempty match: run handler once
    |
    v
merge residual original members + re-raised + newly raised errors
    |
    v
propagate if anything remains; otherwise continue after try
```

For the simple `jobs` group containing `ValueError('bad input')` and `OSError('disk')`, the first starred clause handles the value error, the second handles the OS error. If you remove the OS handler, the OS error remains inside an exception group and propagates to a surrounding boundary. Handling the validation error is not evidence that the storage operation succeeded.

For the nested pipeline example, the first clause handles a tree containing `validate -> ValueError` and `storage -> ValueError`; the remaining tree includes `validate -> TypeError` and `storage -> OSError`. A later handler for OSError would consume the storage branch of that remainder. The final TypeError must still propagate unless an appropriate handler deliberately deals with it.

### 4.3 Syntax restrictions and deliberate nesting

- Do not combine `except` and `except*` clauses on the same `try`. Nest two separate try statements when a whole-group boundary must surround selective handling.
- A starred clause must specify an exception type or tuple of types. A bare `except*:` is invalid.
- Group classes (or their subclasses) cannot be starred match types; attempting `except* ExceptionGroup` raises `TypeError` at runtime when matching is attempted. Use ordinary `except ExceptionGroup` for container matching.
- Control flow cannot return from the starred clause or break/continue out of it. Store a local outcome and return after the try statement only if no failure still propagates. A loop entirely inside a handler can use its own local loop control; do not confuse this with escaping the clause.
- Parenthesize a tuple of match types on the 3.13 baseline: `except* (ValueError, TypeError) as group:`. Python 3.14 permits omission of the parentheses only when no `as` binding is used; the portable form remains valid.
- An `else` block is the no-exception path of the try suite, not an indicator that handled business errors became successes. `finally` is still for cleanup; a return or fresh error in a cleanup block can change what propagates. Avoid returning from finally.

In §9 you will compile invalid strings as data rather than placing invalid syntax into an executable lesson module. `compile()` is not a sandbox for untrusted programs; these are authored, fixed fixtures and are not executed.

## 5. Partitioning, metadata and handler behaviour

### 5.1 Choosing between selection, splitting and starred handlers

Use `subgroup(ValueError)` to inspect the selected tree without altering the original. Use `split(ValueError)` when you must consider both portions. Both preserve existing nesting except empty branches. Use `except* ValueError` when handling occurs at an exception propagation boundary and you want the runtime to propagate unhandled members. A callable condition for subgroup/split receives both group nodes and individual exceptions. If a predicate returns true for a group node, the entire subtree is selected, including leaves that would not individually match the predicate. To select by a property of leaves, explicitly exclude `BaseExceptionGroup` nodes in the predicate unless selecting a complete branch is intentional.

For example, `lambda e: isinstance(e, Exception)` matches the ordinary root, not just ordinary leaves. `lambda e: isinstance(e, ValueError)` selects only ValueError leaves in the sample. A class object passed as a condition is interpreted as a type match, not as a predicate instance. On 3.13 a callable instance such as `ValueSelector()` is supported; for older versions prefer type/tuple or ordinary function predicate. `None` is an absent subtree, not an empty exception group. Do not try to construct a group with an empty sequence to represent success.

The grouping API retains diagnostic attributes on derived trees: message, traceback, cause, context and notes. It preserves exception references for the included leaves; it does not clone their state. A custom subclass that needs its type preserved through split should implement `derive()`. If you add constructor fields, consider the inherited constructor's `__new__` contract and preserve your fields explicitly in `derive`; this lesson's simple `TaggedGroup` has no extra constructor fields. Do not rely on root-object identity across operations. A matching subgroup bound in an `except*` clause is a temporary view-like object for handling; adding an attribute to that wrapper is not a reliable way to modify the original tree. Add safe context at the original error boundary instead. The variable bound with `as` is cleared on clause exit, so store a reference separately if necessary for a short-lived diagnostic test.

### 5.2 What happens if a handler fails?

There are three conceptually different cases:

| Case | Effect |
|---|---|
| Handler finishes normally | Matching leaves are handled at this boundary; unmatched members remain. |
| Bare `raise` in handler | The matched portion is re-raised; other clauses can still handle the original remainder. |
| New exception in handler | That new failure is not fed through later starred clauses of the same try; it propagates with other outstanding failures. |

Consider an original tree containing ValueError, OSError and TypeError. A ValueError handler attempts a diagnostic operation that raises `ReportError` from the matched subgroup. A later OSError handler still handles the original OSError. A later `except* ReportError` does not catch the newly raised report error at that same boundary. The remaining TypeError and ReportError propagate together, while the ReportError's cause points to the matched ValueError group. The original ValueError is now context for the reporting failure, not an additional unhandled structural leaf.

A bare re-raise is not equivalent to raising the bound group explicitly. The latter can introduce new traceback information and be treated differently when reconstructing the propagating tree. Avoid `raise group` when the intention is simply to continue propagation unchanged. The runtime distinguishes original residual subtrees from newly raised exceptions and reconstructs the outgoing error representation. Do not depend on a particular outer wrapper count or ordering after handlers raise new exceptions. Test the types, multiplicity, required structural branches and context relevant to your contract.

### 5.3 Diagnostic traceback interpretation

The outer group traceback points to the aggregation/raise boundary. Each numbered branch represents an immediate member; an inner group introduces another level of numbering. Leaf tracebacks (if present) identify the code path raising each member. Cause/context sections link related failures, and notes add context such as a synthetic job identifier. Read from the outer group to each relevant branch and then inspect the leaf's causal chain. A root message like `unhandled errors in a TaskGroup` does not diagnose the underlying problem.

Use `traceback.TracebackException.from_exception(error, capture_locals=False, max_group_width=8, max_group_depth=6)` for the trusted laboratory. The width and depth settings limit rendering, not the actual number of errors or captured memory. Display truncation means omitted diagnostic output, not successful jobs. Avoid capturing locals in production; raw exception messages, paths, source lines, notes and chained errors may still contain sensitive data. Store allowlisted structured fields for operational logs (safe request ID, job ID, stage, approved error code); restrict detailed traces by access and retention policy. Never log tokens, prompt contents, connection strings or raw records by default. Holding exception objects can retain stack frames and their local object graph, so use short-lived diagnostics and bounded structured summaries rather than unbounded exception caches. Module 21 owns empirical memory analysis.

## 6. TaskGroup aggregation and partial failure

### 6.1 Relationship to structured concurrency

The TaskGroup owner waits for registered tasks before leaving the group. An ordinary non-cancellation child failure causes unfinished siblings to receive cancellation requests. After the registered tasks finish, the owner receives an ExceptionGroup or BaseExceptionGroup as appropriate when non-cancellation errors occurred. A non-cancellation body failure can also be included. A child raising `KeyboardInterrupt` or `SystemExit` has special propagation: the group still tears down siblings, then re-raises the original base exception instead of grouping it in the normal way. We do not execute these process-affecting cases in the lab.

A nested TaskGroup can appear as a nested group node in the outer scope's errors. If two children actually raise before cancellation completes, both errors may be included. If a child raises a separate error in cleanup, that too can be an observed failure. If a sibling is cancelled before it reaches its planned raise statement, that planned exception never occurred and cannot be present. Do not infer that two error leaves imply two scheduled tasks: one task can raise a preconstructed nested group. A timeout or external cancellation is not simply a retriable data error. Cancellation is a control-flow event; do not catch it as an ordinary failure and resume success.

```text
owner starts two registered tasks
  A: acquire simulated resource -> wait
  B: wait for A-ready signal -> raises ValueError
  owner scope requests cancellation of A
  A: finally releases resource -> raises OSError (audit failure fixture)
  both tasks terminal -> owner receives group with two observed errors
```

The alternative lab makes A's cleanup succeed. A was going to raise TypeError only after a gate; cancellation occurs while it waits, so the final group contains only B's ValueError. These two cases are deterministic because entry is acknowledged before B raises, not because we predict arbitrary event-loop timing. In production scheduling order is not contractual. Avoid asserting error list order for independent tasks; use multisets and separately assert the required nesting and terminal states.

### 6.2 Classify at the boundary that has enough information

Do not blindly catch `except* Exception` and continue. An error class is only one input to the policy. A retry candidate must be verified against operation idempotency, attempt budget, overall deadline, downstream health and whether the original side effect may have succeeded. A domain validation error generally requires corrected input, not retries. Unexpected programming failures should propagate, with job context, to an owning boundary. Cancellation must remain distinct from all these cases.

| Classification | Example in the lab | Engineering response |
|---|---|---|
| Expected transient condition | `TransientSourceError` | Explicit retry candidate; no automatic retry performed |
| Expected invalid data | `InvalidRecord` | Explicit invalid outcome; do not claim successful processing |
| Unexpected defect | `RuntimeError` | Add safe job ID, re-raise, let owner abort |
| Cancellation | `asyncio.CancelledError` | Cleanup and propagate; not a normal result |
| Cleanup failure | `OSError` in controlled fixture | Preserve both primary and cleanup failures; investigate resource state |

Two alternative product contracts:

- Required-all operation: every child must succeed to return a complete response. Do not convert domain errors into success; TaskGroup propagates failure and cancels outstanding children. Completed side effects may still exist; structured concurrency is not rollback.
- Independent best-effort operation: expected domain failures can be converted within each child to typed outcomes. Unexpected faults still abort the scope. If the group exits normally, retrieve every task result in input order. A cancelled child does not have a normal result: `task.result()` raises cancellation if it ended cancelled. Returning only successes would destroy the batch accounting invariant.

For a successful return in the lab's partial mode, A = S + T + I, where A is admitted jobs, S successful, T retry candidates and I invalid. For the sample: 3 = 1 + 1 + 1. For an aborted operation, this equation is not a complete job ledger. A full ledger would include failed, cancelled/not-started, unknown-side-effect or abandoned outcomes as appropriate. Do not derive job counts from exception-leaf counts. The current finite function propagates an abort rather than returning an incomplete success response. Full bounded streaming accounting is deferred to SC05.

## 7. Controlled practice environment

Use a local disposable folder containing exactly the four scripts below, with CPython 3.13 recommended. The demonstrations need ordinary filesystem access for the scripts, no external network, no credentials, no external services and no extra packages. Run from a terminal rather than a notebook with an already-running event loop. Minimum suggested lab resources: one available CPU and 128 MiB free application memory as a planning allowance, not a measured requirement. The examples are small and use at most eight direct application jobs per batch. The fixed exception tree has four leaves, two levels of group nodes. Never pass untrusted tree predicates or arbitrarily large data to the lab helpers. No real customer records or service calls. Use a disposable process, with an outer time limit of 20 seconds per script. The async examples contain two-second cooperative safety scopes; these are not hard process termination limits.

On Linux with GNU coreutils:

```bash
mkdir -p lesson-19-10
cd lesson-19-10
python --version
python -c "import sys,sysconfig,platform; print(sys.version, platform.platform(), sysconfig.get_config_var('Py_GIL_DISABLED'), getattr(sys, '_is_gil_enabled', lambda: 'unknown')())"
python -m py_compile groups.py handlers.py fanout.py test_lesson.py
for script in groups handlers fanout test_lesson; do
  timeout -k 2s 20s python -X dev "$script.py" || break
done
```

The `timeout` command is not Python and is not universally installed. On other platforms use a local process supervisor with equivalent deadline and termination escalation or run each script manually in a disposable terminal and stop it if it stalls. Do not use these commands on an ongoing production process. Record exit codes, actual stdout/stderr and environment. Do not install or download arbitrary packages to run the lab. Use a fresh Python process for each demonstration and check that the process exits. The unit tests additionally check for unfinished tasks before the test runner's own cleanup.

## 8. Guided laboratory A — Construct, select and inspect a nested group

**Purpose:** Understand the roadmap's two-handler example and inspect matched and residual subtrees. Difficulty: beginner–intermediate. Prerequisites: §§2–5; ordinary exception handling and recursion basics. Input: fixed synthetic trees and one safe context note. Output: deterministic signatures, nested branch names, partition counts, metadata checks and formatted traceback. Contract: preserve all leaves including unexpected errors; do not actually touch a disk to manufacture an OSError. No worker scheduling is needed because syntax and tree semantics can be demonstrated synchronously. Baseline is the original four-leaf tree; verification is structural, not a speed benchmark.

**Save as `groups.py`.**

```python
"""Finite exception-tree examples; no external resources."""
from collections import Counter
import traceback


def leaves(error):
    """Walk structural children only; do not traverse cause/context links."""
    if isinstance(error, BaseExceptionGroup):
        for child in error.exceptions:
            yield from leaves(child)
    else:
        yield error


def signature(error):
    return Counter((type(e).__name__, str(e)) for e in leaves(error))


def sample():
    return ExceptionGroup('pipeline', [
        ExceptionGroup('validate', [ValueError('bad input'), TypeError('bad schema')]),
        ExceptionGroup('storage', [OSError('disk'), ValueError('bad index')]),
    ])


def basic():
    handled = []
    try:
        raise ExceptionGroup('jobs', [ValueError('bad input'), OSError('disk')])
    except* ValueError as group:
        handled.append(('value', signature(group)))
    except* OSError as group:
        handled.append(('os', signature(group)))
    return handled


def residual():
    handled = None
    try:
        try:
            raise sample()
        except* ValueError as group:
            handled = group
    except ExceptionGroup as remaining:
        return handled, remaining
    raise AssertionError('missing residual')


def annotated():
    try:
        try:
            raise ValueError('synthetic input')
        except ValueError as cause:
            error = sample()
            error.add_note('request=demo-17')
            raise error from cause
    except ExceptionGroup as group:
        return group


def trace_text(group):
    # Synthetic inputs only. capture_locals=False is not a redaction mechanism.
    return ''.join(traceback.TracebackException.from_exception(
        group, capture_locals=False, max_group_width=8, max_group_depth=6
    ).format())


def main():
    print('basic:', basic())
    handled, remaining = residual()
    print('handled:', signature(handled))
    print('unmatched:', signature(remaining))
    print('matched branches:', [g.message for g in handled.exceptions])
    original = annotated()
    match, rest = original.split(ValueError)
    print('split counts:', len(list(leaves(match))), len(list(leaves(rest))))
    print('metadata:', match.__traceback__ is original.__traceback__,
          match.__cause__ is original.__cause__, match.__notes__)
    print('traceback:\n' + trace_text(original))


if __name__ == '__main__':
    main()
```

Walkthrough:

1. `leaves()` performs a depth-first walk on `.exceptions`; it does not follow traceback or causal links. `signature()` counts occurrences of type/message pairs for trusted fixtures. It is not a production redaction or globally unique job identifier.
2. `basic()` executes both starred clauses. The tuple stored for each handler represents the matching subtree's leaf multiset. Predict both counts before running it.
3. `residual()` intentionally omits the TypeError and OSError handlers. The outer ordinary handler captures the residual group for inspection. That outer catch is a laboratory observer, not a recommendation to suppress errors in production.
4. `annotated()` raises a real group from a real synthetic cause, giving the group traceback and cause. `split()` returns matching and residual groups. Compare metadata and branch messages to the original.
5. `trace_text()` formats the bounded trusted tree. Compare the two outer branches and identify the original cause before the group traceback.

Expected semantic output (Counter display order is not an error policy):

```text
basic: value=one ValueError, os=one OSError
handled: ValueError bad input, ValueError bad index
unmatched: TypeError bad schema, OSError disk
matched branches: ['validate', 'storage']
split counts: 2 2
metadata: True True ['request=demo-17']
```

The trace additionally contains the original synthetic ValueError cause, the root `pipeline`, both child group messages and four leaf occurrences. On your machine filenames and line numbers will vary. Do not compare the entire formatted string byte-for-byte. Verify invariant 4 = 2 + 2 and confirm the original still contains four leaves.

Guided change: remove the second handler from `basic` in a disposable copy and catch the residual group outside the inner try. First predict which error propagates, then assert its type and message. Add a second ValueError with the same message and verify that your multiset counts two rather than one. Hint 1: `Counter` instead of `set`; hint 2: keep `None` as the absent-tree sentinel. Restore the original module before running the supplied tests. Failure path: if you see a whole group caught by the wrong clause, inspect whether you wrote `except` instead of `except*`. Acceptance: both original branches remain represented, residual error propagates and tests cover absent and duplicate matches. Evidence: copy of source, execution command, output, own drawn tree before/after split, explanation of one failure, and no-AI change/retest. Stop if execution stalls or input is no longer the bounded fixture.

## 9. Guided laboratory B — Handler semantics, type hierarchy and syntax restrictions

**Purpose:** Trace a handler-induced failure and verify the exact language restrictions. Difficulty: intermediate. Requires lab A and ordinary cause chaining. Input: several small authored groups, an inert cancellation object, and six fixed syntax strings. Output: matched handler labels, remaining leaf multiset, base-group types, rejected syntax names and custom derived type. The test-only invalid code is compiled but never executed. No interrupt, real shutdown or service failure is induced. Expected rejected syntax is version-dependent for the final fixture.

**Save as `handlers.py`.**

```python
"""Handler restrictions, hierarchy and propagation exercises."""
import asyncio
from groups import signature, leaves, sample


class ReportError(Exception):
    pass


class TaggedGroup(ExceptionGroup):
    def derive(self, excs):
        return TaggedGroup(self.message, excs)


class ValueSelector:
    def __call__(self, error):
        return isinstance(error, ValueError)


def new_failure():
    seen = []
    try:
        try:
            raise ExceptionGroup('batch', [ValueError('v'), OSError('o'), TypeError('t')])
        except* ValueError as matched:
            seen.append('value')
            raise ReportError('report failed') from matched
        except* OSError:
            seen.append('os')
        except* ReportError:
            seen.append('incorrectly caught new error')
    except ExceptionGroup as remaining:
        return seen, remaining
    raise AssertionError('missing residual')


def reraised():
    try:
        try:
            raise sample()
        except* ValueError:
            raise
        except* OSError:
            pass
    except ExceptionGroup as remaining:
        return remaining
    raise AssertionError('missing residual')


def naked():
    try:
        raise ValueError('single')
    except* ValueError as group:
        return_after = group
    return return_after


def ordinary():
    try:
        raise sample()
    except ValueError:
        return 'wrong'
    except ExceptionGroup as group:
        return group


def base_partition():
    # Construct cancellation as data; do not interrupt the interpreter.
    group = BaseExceptionGroup('mixed', [ValueError('v'), asyncio.CancelledError('c')])
    matched, remaining = group.split(Exception)
    return group, matched, remaining


INVALID = {
    'mixed clauses': 'try:\n pass\nexcept ValueError:\n pass\nexcept* TypeError:\n pass',
    'bare star': 'try:\n pass\nexcept*:\n pass',
    'return': 'def f():\n try:\n  pass\n except* ValueError:\n  return',
    'break': 'while True:\n try:\n  pass\n except* ValueError:\n  break',
    'continue': 'while True:\n try:\n  pass\n except* ValueError:\n  continue',
    '3.14 syntax': 'try:\n pass\nexcept* ValueError, TypeError:\n pass',
}


def invalid_syntax():
    rejected = []
    for name, source in INVALID.items():
        # The final fixture is intentionally version-specific to 3.13.
        try:
            compile(source, '<fixture>', 'exec')
        except SyntaxError:
            rejected.append(name)
    return rejected


def invalid_match():
    try:
        try:
            raise sample()
        except* ExceptionGroup:
            pass
    except TypeError:
        return True
    return False


def main():
    seen, remainder = new_failure()
    print('handler order:', seen)
    print('new and unmatched:', signature(remainder))
    print('bare re-raise:', signature(reraised()))
    print('naked:', type(naked()).__name__, repr(naked().message))
    print('ordinary:', type(ordinary()).__name__)
    print('base partition:', [type(g).__name__ for g in base_partition()])
    print('invalid syntax:', invalid_syntax())
    print('invalid match:', invalid_match())
    print('derived:', type(TaggedGroup('tag', [ValueError()]).subgroup(ValueError)).__name__)
    print('callable:', signature(sample().subgroup(ValueSelector())))


if __name__ == '__main__':
    main()
```

Walkthrough:

- `new_failure()` intentionally raises `ReportError` inside the ValueError handler. The OSError clause still runs, but the later ReportError clause does not. The outer group includes the new ReportError and unmatched TypeError. Inspect the ReportError cause to find the original matched ValueError. Do not flatten its cause into the count of propagated structural leaves.
- `reraised()` bare-raises the ValueError subtree, handles OSError and leaves TypeError unmatched. The outgoing leaf multiset contains three occurrences.
- `naked()` stores the wrapper before leaving the starred handler; it returns only after the clause completes. `ordinary()` catches the entire pipeline group, not a leaf.
- `base_partition()` constructs a cancellation object as inert data. It does not send a cancellation request. Splitting by Exception separates the normal error from cancellation and can change the type of the resulting group. Do not raise KeyboardInterrupt or SystemExit just to test this.
- `invalid_syntax()` compiles only fixed authored strings. Five restrictions apply on 3.13 and 3.14; the unparenthesized tuple fixture is rejected in 3.13 but allowed in 3.14. `invalid_match()` distinguishes syntax validation from a runtime invalid-match TypeError.
- `TaggedGroup.derive()` preserves the subclass for a new subset. `ValueSelector` is a callable instance supported by the 3.13 condition interface.

Expected 3.13 result:

```text
handler order: ['value', 'os']
new and unmatched: ReportError report failed + TypeError t
bare re-raise: two ValueErrors + one TypeError
naked: ExceptionGroup ''
ordinary: ExceptionGroup
base partition: ['BaseExceptionGroup', 'ExceptionGroup', 'BaseExceptionGroup']
invalid syntax: ['mixed clauses', 'bare star', 'return', 'break', 'continue', '3.14 syntax']
invalid match: True
derived: TaggedGroup
callable: two ValueErrors
```

Trace why a handler failure is not caught by its following peer handler. In a separate copy swap the order of broad Exception and narrow ValueError clauses, count which labels execute, and explain why the first match consumes the leaves. Then write a fixed invalid source string for an escaping `continue` and test it without executing it. Hints: write a new try with two starred clauses; use an outer ordinary `except ExceptionGroup` if you need to inspect the propagated tree. For a callable predicate, test a full group match and a leaf-only condition separately. Acceptance: verify all syntax outcomes on the baseline, compare the version-specific case to your actual version, and prove the new error cause retains the matched subtree. Record actual outputs and restore originals. No timing measurements are needed.

## 10. Guided laboratory C — Structured fan-out and error policy

**Purpose:** Reproduce actual grouped TaskGroup errors, distinguish observed failures from planned errors, and implement a finite partial-result contract. Difficulty: intermediate–advanced foundations. Prerequisites: 19.09, asyncio.Event, immutable tuples, dataclasses and labs A/B. Workload: CPU-light synthetic operations using cooperative waits, no network. Owner schedules a maximum of eight tasks per valid batch; IDs unique integers from 0–100; mode is an allowlisted string; input is a bounded immutable tuple of immutable pairs. The two-task diagnostic fixtures and the single nested group have separate limits. These are per-invocation limits, not global concurrency or rate limits.

Functional contract: in strict mode every operation must complete normally to return a tuple; known domain errors propagate as grouped failures with a safe ID note. In partial mode only two explicit domain errors become typed non-success outcomes. Unexpected ordinary errors receive a note and are re-raised; cancellation is not caught by the ordinary error clauses. Results are collected in input order after group exit. Invalid inputs fail before creating child tasks. Nonfunctional requirements: no secrets, no real side effects, no orphan application tasks, cooperative timeout plus external watchdog, bounded output retention and clear error categories. No automatic retries or performance claims. Event loop owns its objects and there is no cross-thread use.

**Save as `fanout.py`.**

```python
"""Deterministic finite TaskGroup failure and explicit outcome accounting."""
import asyncio
from dataclasses import dataclass
from groups import leaves, signature


class TransientSourceError(Exception):
    pass


class InvalidRecord(Exception):
    pass


@dataclass(frozen=True)
class Outcome:
    job: int
    status: str
    value: int | None = None


async def aggregate():
    """A failure and a cleanup failure are both real, not hypothetical."""
    started = asyncio.Event()
    cleaned = []
    tasks = []

    async def resource_owner():
        try:
            started.set()
            await asyncio.Event().wait()
        finally:
            cleaned.append('resource released')
            # Controlled second failure after releasing the synthetic resource.
            raise OSError('cleanup audit failed')

    async def failing():
        await started.wait()
        raise ValueError('primary failure')

    caught = None
    try:
        async with asyncio.timeout(2):
            async with asyncio.TaskGroup() as group:
                tasks.append(group.create_task(resource_owner()))
                tasks.append(group.create_task(failing()))
    except ExceptionGroup as error:
        caught = error
    if caught is None:
        raise AssertionError('expected error group')
    return caught, tuple(cleaned), all(t.done() for t in tasks)


async def fail_fast():
    """A planned error in another child never occurs after cancellation."""
    ready = asyncio.Event()
    cleaned = []

    async def later():
        try:
            ready.set()
            await asyncio.Event().wait()
            raise TypeError('never reached')
        finally:
            cleaned.append('later')

    async def first():
        await ready.wait()
        raise ValueError('first')

    caught = None
    try:
        async with asyncio.timeout(2):
            async with asyncio.TaskGroup() as group:
                peer = group.create_task(later())
                group.create_task(first())
    except ExceptionGroup as error:
        caught = error
    if caught is None:
        raise AssertionError('expected failure')
    return caught, tuple(cleaned), peer.cancelled()


async def nested():
    async def broken():
        raise InvalidRecord('source A')

    async def inner():
        async with asyncio.TaskGroup() as group:
            group.create_task(broken())

    caught = None
    try:
        async with asyncio.timeout(2):
            async with asyncio.TaskGroup() as outer:
                outer.create_task(inner())
    except ExceptionGroup as error:
        caught = error
    if caught is None:
        raise AssertionError('expected nested failure')
    return caught


async def fetch(job, mode):
    await asyncio.sleep(0)
    if mode == 'transient':
        raise TransientSourceError('source unavailable')
    if mode == 'invalid':
        raise InvalidRecord('invalid schema')
    if mode == 'bug':
        raise RuntimeError('unexpected programming error')
    return job * job


async def run_batch(spec, *, partial=False):
    """Finite tuple of (unique int ID, mode); maximum eight jobs.

    Expected errors are typed outcomes only in partial mode. Other errors
    and cancellation propagate; no successful batch is fabricated.
    """
    if type(spec) is not tuple or len(spec) > 8 or type(partial) is not bool:
        raise ValueError('bounded tuple and boolean policy required')
    ids = set()
    for item in spec:
        if type(item) is not tuple or len(item) != 2:
            raise ValueError('expected pair')
        job, mode = item
        if (type(job) is not int or not 0 <= job <= 100 or job in ids
                or type(mode) is not str or mode not in ('ok', 'transient', 'invalid', 'bug')):
            raise ValueError('invalid job')
        ids.add(job)

    async def one(job, mode):
        try:
            return Outcome(job, 'ok', await fetch(job, mode))
        except (TransientSourceError, InvalidRecord) as error:
            if not partial:
                error.add_note(f'job={job}')
                raise
            status = 'retry_candidate' if isinstance(error, TransientSourceError) else 'invalid'
            return Outcome(job, status)
        except Exception as error:
            error.add_note(f'job={job}')
            raise

    async with asyncio.timeout(2):
        async with asyncio.TaskGroup() as group:
            tasks = [group.create_task(one(job, mode), name=f'job-{job}') for job, mode in spec]
    return tuple(task.result() for task in tasks)


async def main():
    group, cleaned, done = await aggregate()
    print('aggregate:', signature(group), cleaned, done)
    group, cleaned, cancelled = await fail_fast()
    print('fail-fast:', signature(group), cleaned, cancelled)
    group = await nested()
    print('nested:', isinstance(group.exceptions[0], ExceptionGroup), signature(group))
    print('partial:', await run_batch(((3, 'ok'), (2, 'transient'), (1, 'invalid')), partial=True))
    try:
        await run_batch(((2, 'transient'),), partial=False)
    except* TransientSourceError as group:
        print('strict:', signature(group), next(leaves(group)).__notes__)


if __name__ == '__main__':
    asyncio.run(main())
```

Execution walkthrough:

1. `aggregate()` starts a resource owner and a failure task. The `started` event is set immediately before waiting in the resource owner; the failing task cannot raise until the event is set. The group's cancellation causes `finally` to run. The synthetic resource release is recorded and a new OSError intentionally simulates failure in a subsequent cleanup audit. This fixture deliberately replaces the pending cancellation of that child with a new failure to teach diagnostics; do not copy this behavior into production cleanup. The raised error's context may retain cancellation. The owner catches the entire group only to inspect it in this laboratory.
2. `fail_fast()` changes the fixture: the planned TypeError after the never-set event is never reached. The cleanup marker is observed and the peer task is cancelled. No fake TypeError should appear in the group.
3. `nested()` starts an inner TaskGroup within an outer child. The inner error propagates through the inner scope, then becomes a nested child of the outer group's error representation.
4. `run_batch()` validates its complete finite input before admission, then schedules children inside an outer two-second timeout. The `one()` adapter maps only known domain errors in partial mode. Its `except Exception` adds safe context and re-raises; it is not an error-swallowing blanket handler. This catches other ordinary groups as single objects if fetch is later replaced, not per-leaf classifications. Do not generalize the adapter to arbitrary nested groups without a policy. `CancelledError` is outside this catch. Input tuple elements are validated before suspension and not subsequently mutated.
5. TaskGroup joins all children before the parent retrieves results. No partial success tuple is returned if an unexpected exception escapes; the function does not guarantee rollback of completed operations. The direct result tuple is ordered by task submission rather than completion. A successful partial return explicitly includes non-success statuses. The eight-job cap limits the application-owned task count and result entries; it does not bound arbitrary external dependencies. A streaming design should use the next lesson's queue and sink architecture instead of increasing this cap indefinitely.

Expected observations (independent failure ordering is deliberately not asserted):

| Scenario | Expected structural errors/outcomes | Cleanup |
|---|---|---|
| Primary + cleanup failure | ValueError and OSError, one occurrence each | Synthetic release recorded, both tasks done |
| Fail-fast before planned error | ValueError only, no TypeError | Peer cancelled and cleanup recorded |
| Nested failure | Outer group contains inner group with InvalidRecord | Structured scope joined |
| Partial run 3,2,1 | `(3,ok,9)`, `(2,retry_candidate,None)`, `(1,invalid,None)` | Group exits normally |
| Strict transient run | Group with TransientSourceError and `job=2` note | No success tuple |
| Unexpected defect in partial mode | RuntimeError group with safe job ID | Scope aborts |

Draw the two event traces and predict the outcome before execution. Modify only the disposable failure fixture so cleanup succeeds in the first case; assert that the audit error disappears while the primary error remains. For an additional test, replace the transient mode with `bug` in the sample and verify that it does not silently become a retry candidate. Hints: use an ordinary group catch only in a test or logging boundary that re-raises; use `except*` only for a selective handler whose contract justifies consuming those leaves; do not catch BaseException for routine application failure. Acceptance: two observed failure cases match exact type/multiplicity, nested branch remains visible, partial mode preserves input order and unexpected faults propagate. Capture source, command, actual output, terminal-state evidence, and a short explanation of why a cancelled job's planned exception is absent.

## 11. Automated verification and test integrity

Save the following complete standard-library test module as `test_lesson.py`. It uses independent expected values and multiset comparisons rather than copying output produced by the functions under test. `IsolatedAsyncioTestCase` creates a test loop; `asyncTearDown` checks for unfinished other tasks before framework cleanup. This is an owned-loop check in a controlled fixture, not proof that the process has no leaked descriptors, threads or completed-but-unobserved exceptions. TaskGroup joins the registered tasks and the tests retrieve expected exceptions. The cancellation test substitutes a local controlled coroutine using `patch` and verifies explicit entered and cleaned signals; the other tests execute real lesson logic without mocking group behavior. A substitute dependency is not evidence about an actual production service.

```python
import asyncio
import sys
import unittest
from unittest.mock import patch
from groups import annotated, basic, leaves, residual, sample, signature, trace_text
from handlers import (ReportError, TaggedGroup, ValueSelector, base_partition,
                      invalid_match, invalid_syntax, naked, new_failure, ordinary, reraised)
from fanout import (InvalidRecord, Outcome, TransientSourceError, aggregate, fail_fast,
                    nested, run_batch)


class GroupTests(unittest.TestCase):
    def test_basic(self):
        self.assertEqual([(name, dict(sig)) for name, sig in basic()], [
            ('value', {('ValueError', 'bad input'): 1}), ('os', {('OSError', 'disk'): 1})])

    def test_residual(self):
        match, rest = residual()
        self.assertEqual(signature(match), {('ValueError', 'bad input'): 1, ('ValueError', 'bad index'): 1})
        self.assertEqual(signature(rest), {('TypeError', 'bad schema'): 1, ('OSError', 'disk'): 1})
        self.assertEqual([g.message for g in rest.exceptions], ['validate', 'storage'])

    def test_partition(self):
        group = sample()
        a, b = group.split(ValueError)
        self.assertEqual(signature(a) + signature(b), signature(group))
        self.assertEqual(len(group.exceptions), 2)
        self.assertEqual(len(list(leaves(group))), 4)
        self.assertIs(next(leaves(a)), next(leaves(group)))
        self.assertIsNone(group.subgroup(KeyError))
        self.assertIsNone(group.split(Exception)[1])

    def test_predicate_group_nodes(self):
        group = sample()
        self.assertEqual(signature(group.subgroup(lambda e: isinstance(e, Exception))), signature(group))
        chosen = group.subgroup(lambda e: isinstance(e, BaseExceptionGroup) and e.message == 'storage')
        self.assertEqual(signature(chosen), {('OSError', 'disk'): 1, ('ValueError', 'bad index'): 1})
        self.assertEqual(signature(group.subgroup(ValueSelector())), signature(group.subgroup(ValueError)))

    def test_multiplicity_and_first_match(self):
        seen = []
        try:
            raise ExceptionGroup('duplicates', [ValueError('x'), ValueError('x'), TypeError('y')])
        except* ValueError as group:
            seen.append(signature(group))
        except* Exception as group:
            seen.append(signature(group))
        self.assertEqual(seen, [{('ValueError', 'x'): 2}, {('TypeError', 'y'): 1}])

    def test_unmatched_naked(self):
        with self.assertRaises(TypeError):
            try:
                raise TypeError('unmatched')
            except* ValueError:
                self.fail('unexpected match')

    def test_metadata(self):
        original = annotated()
        a, b = original.split(ValueError)
        for group in (a, b):
            self.assertIs(group.__traceback__, original.__traceback__)
            self.assertIs(group.__cause__, original.__cause__)
            self.assertIs(group.__context__, original.__context__)
            self.assertEqual(group.__notes__, ['request=demo-17'])
        text = trace_text(original)
        for part in ('synthetic input', 'request=demo-17', 'validate', 'storage', 'bad schema', 'disk'):
            self.assertIn(part, text)

    def test_constructor_errors(self):
        for args in (('empty', []), ('wrong', [3]), (3, [ValueError()]), ('base', [asyncio.CancelledError()])):
            with self.subTest(args=args), self.assertRaises((TypeError, ValueError)):
                ExceptionGroup(*args)
        self.assertIs(type(BaseExceptionGroup('normal', [ValueError()])), ExceptionGroup)

    def test_base(self):
        root, match, rest = base_partition()
        self.assertIs(type(root), BaseExceptionGroup)
        self.assertIs(type(match), ExceptionGroup)
        self.assertIs(type(rest), BaseExceptionGroup)
        self.assertIsInstance(next(leaves(rest)), asyncio.CancelledError)
        self.assertNotIsInstance(root, Exception)

    def test_new_failure(self):
        seen, rest = new_failure()
        self.assertEqual(seen, ['value', 'os'])
        self.assertEqual(signature(rest), {('ReportError', 'report failed'): 1, ('TypeError', 't'): 1})
        report = next(e for e in leaves(rest) if isinstance(e, ReportError))
        self.assertEqual(signature(report.__cause__), {('ValueError', 'v'): 1})

    def test_reraise(self):
        self.assertEqual(signature(reraised()), {('ValueError', 'bad input'): 1,
                         ('TypeError', 'bad schema'): 1, ('ValueError', 'bad index'): 1})

    def test_naked_and_ordinary(self):
        self.assertEqual(naked().message, '')
        self.assertEqual(signature(naked()), {('ValueError', 'single'): 1})
        self.assertEqual(signature(ordinary()), signature(sample()))

    def test_syntax(self):
        expected = ['mixed clauses', 'bare star', 'return', 'break', 'continue']
        if sys.version_info < (3, 14):
            expected.append('3.14 syntax')
        self.assertEqual(invalid_syntax(), expected)
        self.assertTrue(invalid_match())

    def test_derive(self):
        root = TaggedGroup('tag', [ValueError('v'), TypeError('t')])
        root.add_note('safe context')
        match = root.subgroup(ValueError)
        self.assertIs(type(match), TaggedGroup)
        self.assertEqual(match.__notes__, ['safe context'])


class AsyncTests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        current = asyncio.current_task()
        self.assertFalse([t for t in asyncio.all_tasks() if t is not current and not t.done()])

    async def test_aggregate(self):
        group, cleaned, done = await aggregate()
        self.assertEqual(signature(group), {('ValueError', 'primary failure'): 1, ('OSError', 'cleanup audit failed'): 1})
        self.assertEqual(cleaned, ('resource released',))
        self.assertTrue(done)

    async def test_fail_fast(self):
        group, cleaned, cancelled = await fail_fast()
        self.assertEqual(signature(group), {('ValueError', 'first'): 1})
        self.assertEqual(cleaned, ('later',))
        self.assertTrue(cancelled)

    async def test_nested(self):
        group = await nested()
        self.assertIsInstance(group.exceptions[0], ExceptionGroup)
        self.assertEqual(signature(group), {('InvalidRecord', 'source A'): 1})

    async def test_sizes(self):
        for size in (0, 1, 3, 8):
            with self.subTest(size=size):
                spec = tuple((i, 'ok') for i in reversed(range(size)))
                self.assertEqual(await run_batch(spec), tuple(Outcome(i, 'ok', i*i) for i, _ in spec))

    async def test_partial(self):
        self.assertEqual(await run_batch(((3, 'ok'), (2, 'transient'), (1, 'invalid')), partial=True),
                         (Outcome(3, 'ok', 9), Outcome(2, 'retry_candidate'), Outcome(1, 'invalid')))

    async def test_unexpected(self):
        with self.assertRaises(ExceptionGroup) as caught:
            await run_batch(((1, 'bug'), (2, 'transient')), partial=True)
        self.assertEqual(signature(caught.exception), {('RuntimeError', 'unexpected programming error'): 1})
        self.assertEqual(next(leaves(caught.exception)).__notes__, ['job=1'])

    async def test_strict(self):
        with self.assertRaises(ExceptionGroup) as caught:
            await run_batch(((2, 'transient'),))
        self.assertEqual(signature(caught.exception), {('TransientSourceError', 'source unavailable'): 1})
        self.assertEqual(next(leaves(caught.exception)).__notes__, ['job=2'])

    async def test_invalid(self):
        for spec, partial in (([], False), (((0, 'ok'),)*9, False), (((1,),), False),
                              (((True, 'ok'),), False), (((101, 'ok'),), False),
                              (((1, 'bad'),), False), (((1, 'ok'), (1, 'ok')), False), ((), 1)):
            with self.subTest(spec=spec, partial=partial), self.assertRaises(ValueError):
                await run_batch(spec, partial=partial)

    async def test_external_cancel(self):
        started = asyncio.Event()
        cleaned = asyncio.Event()
        async def waiting(job, mode):
            try:
                started.set()
                await asyncio.Event().wait()
            finally:
                cleaned.set()
        with patch('fanout.fetch', waiting):
            async with asyncio.TaskGroup() as owner:
                task = owner.create_task(run_batch(((1, 'ok'),), partial=True))
                async with asyncio.timeout(1):
                    await started.wait()
                task.cancel()
                with self.assertRaises(asyncio.CancelledError):
                    await task
        self.assertTrue(cleaned.is_set())
        self.assertTrue(task.cancelled())


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run `python -m unittest -v test_lesson` or `python -X dev test_lesson.py` under the outer watchdog. On the baseline, expect 23 methods. Subtests cover four valid batch sizes and eight invalid batch inputs plus four invalid group constructions. Invalid syntax is compiled, not executed. The expected result is all methods passing. For a group with repeated signatures, comparing Counters retains counts while avoiding scheduling-order assumptions. Structural checks are separate because a Counter cannot detect lost group boundaries. Metadata checks inspect known cause, context, traceback and notes; the formatting check tests stable semantic tokens, not version-dependent indentation or file paths.

Test integrity drill: copy all four files into a new disposable directory. Change only the return in `run_batch` from `tasks` to `reversed(tasks)`. Do not edit the tests. The original tests should fail for the multi-item size and partial cases. Restore the original source or discard the disposable directory; rerun the unchanged original suite. Record both exit codes and the failing assertions. This is a negative control, not a new feature. If the mutation passes, investigate the oracle before accepting the implementation. Never count expected mutant failure as original implementation failure or remove tests to get a green result.

For a second independent negative control, in a fresh copy deliberately discard the unmatched subtree inside the residual observer and prove `test_residual` rejects the result. Restore the copy afterwards. Do not alter production code, test expectations or test runner configuration to conceal failure. Record a diff and the command/output. Extra independent controls are learner tasks; they are not prerequisites to running the reference suite.

## 12. Troubleshooting and operational diagnostics

| Symptom | Likely explanation | Diagnostic step | Corrective action |
|---|---|---|---|
| `except ValueError` did not catch a ValueError in a group | Ordinary handler sees the group type | Inspect `type(error)` and tree | Use a selective `except*` or explicit whole-group policy |
| `SyntaxError` on starred handler | Mixed clauses, bare star, escape control flow or version syntax | Compile the minimal fixture, inspect Python version | Separate nested tries; use portable tuple syntax |
| `TypeError` during matching | Group class used as starred match target | Check handler type | Use ordinary group catch or leaf types |
| `subgroup` returns everything | Predicate matched the root node | Test predicate on root and leaf | Exclude group nodes or select subtree deliberately |
| Unexpected exception disappears | Broad catch or forgotten rest | Assert full multiset before/after selection | Re-raise residual; use explicit typed outcomes only |
| Cleanup error obscures primary error | Handler/cleanup changed propagation | Read cause/context and outer branches | Preserve causal link, design resource-specific cleanup policy |
| Error list order changes | Independent task scheduling | Compare multisets, not index order | Assert job identity and required tree paths |
| Fewer leaves than scheduled jobs | Siblings cancelled before failure, or success | Inspect task terminal state and admitted job ledger | Do not invent errors; distinguish cancelled/unknown |
| Group has more leaves than tasks | One child can raise nested group or cleanup can fail | Inspect structural path and notes | Count jobs separately |
| Huge trace or unexpected memory retention | Stored exceptions retain frames; rendering truncation | Check bounded retention and trace settings | Store safe summaries; profile separately in Module 21 |
| Missing task results after group failure | Scope aborted; success collection never reached | Inspect group and termination evidence | Propagate abort; don't fabricate complete output |

Runbook for an async fan-out incident: identify the request owner, deadline and operation policy; inspect the outer group and full relevant branch context; distinguish cancellation from ordinary errors; compare actual terminal task/job states against admissions; determine whether side effects are confirmed or unknown; classify expected versus unexpected failures; record allowlisted diagnostics; decide whether to fail the request, return explicit partial results or retry eligible work within a budget; add a deterministic regression test. Do not retry an entire fan-out indiscriminately, as successful siblings may already have performed side effects. If the task owner is missing, correct ownership before trying to improve error logging.

## 13. Engineering applications, compatibility and trade-offs

### 13.1 Version matrix

| Feature | Python 3.10 and earlier | 3.11–3.12 | 3.13 baseline | 3.14 comparison |
|---|---|---|---|---|
| Built-in exception groups and `except*` syntax | Not available | Available | Available | Available |
| TaskGroup and timeout context | Not available | Available | Available | Available |
| Type/tuple or function subgroup condition | Not built in | Supported | Supported | Supported |
| General callable non-type condition | Not built in | Limited earlier interface | Supported | Supported |
| Parenthesized multiple starred match types | Not applicable | Required | Required | Supported |
| Unparenthesized multiple types without `as` | Not applicable | Not accepted | Not accepted | Supported |
| Improved simultaneous internal/external TaskGroup cancellation handling | Not applicable | Earlier behavior | Improved | Includes 3.13 improvements |

PEP 654 is the foundation of this lesson; PEP 758 explains the optional-parentheses grammar change in 3.14. A backport library may provide classes on older interpreters, but cannot make their parser accept `except*` syntax. Supporting older Python requires a separate compatible implementation and tests. The reference code uses 3.13 semantics, including the callable instance predicate. The 3.14 column is a compatibility guide, not a runtime test. Use parentheses for shared source. Python implementation, version, build and actual GIL status are separate; none of these exception semantics depend on assuming the GIL protects application state. Async objects stay confined to their owning loop even on a free-threaded build. Cross-platform runs should capture actual versions, loop implementation and outcomes. Do not assert identical traceback text across systems. Run the same tests on each supported target before claiming compatibility.

### 13.2 Applying the lesson in real systems

| Context | Example | Design decision |
|---|---|---|
| Backend service | Profile, entitlement and preference retrieval | Required sources fail-fast; optional sources have typed degraded outcomes |
| Data engineering | Parallel parsing of finite partitions | Preserve partition identity, reject invalid rows under explicit policy, abort unknown schema defects |
| ML/MLOps | Concurrent evaluation of a few validation jobs | Distinguish model-quality failure from evaluator failure; do not report missing evaluation as passing |
| GenAI/RAG | Retrieval from multiple sources | Mark unavailable sources, enforce answer-quality policy before allowing partial context |
| Agent engineering | Several independent tool invocations | Preserve actual tool outcomes; cancellation of waiter may not stop external side effect |
| SRE/AI infrastructure | Concurrent health checks and cleanup | Distinguish transport, configuration and teardown errors; record safe codes and own the retry budget |

Fail-fast avoids unnecessary work when the result requires every dependency, but it may reduce the diagnostic coverage of independently planned tasks. Best-effort can improve availability for optional work, but introduces explicit business policy, quality risks and more outcome types. An aggregated group retains context better than one arbitrary error; its diagnostics can consume memory and expose sensitive information if stored or rendered without limits. A simple sequential function may be preferable when independent fan-out brings no value. Never add concurrency just to use exception groups. Choose based on dependency semantics, resource limits and the owner's ability to guarantee cleanup. A group is an error representation, not a scheduler or a replacement for telemetry.

No performance optimization is proposed or measured in this lesson. The relevant resource arguments are bounded direct task creation, bounded fixed fixtures and complexity of traversal. Benchmarking/profiling, HTTP retry implementation, rate limiting and general streaming pipelines belong to subsequent files. If you later compare error-reporting designs, keep equivalent workloads, same error tree and output policy, separate formatting time from operation time, and retain raw repeated samples; do not treat this lesson's unittest runtime as a benchmark.

## 14. Independent practical exercises

Use the same local baseline and safety rules in §7 for all exercises. Each task is independent: create a separate folder, do not change the reference tests or pretend a supplied example is your solution. Record source and exact execution/test commands, version/build, OS, workload limits, expected/actual outputs, failing case, correction and no-AI retest. No paid service or external network. Restrict synthetic groups to at most eight leaves and depth four unless a specific task requires smaller limits; restrict direct application tasks to four and use a two-second cooperative timeout plus 20-second process watchdog. Avoid any actual process interrupt, uncontrolled hang or external side effect. Test cleanup at the application boundary before runner teardown. Performance objectives here are resource bounds and correctness, not measured speedups. Where timing is used, it is a safety budget, not a benchmark.

### Exercise 1 — Multi-stage validation errors (beginner–intermediate)

Purpose: design a nested error representation with exact leaf accounting. Prerequisites: §§3–5. Problem: validate synthetic integer IDs and a synthetic schema field in two stages. Input: up to four immutable records; output: a valid-record collection or nested group with stage labels. Distinguish domain validation errors from a deliberately injected unexpected TypeError. Functional requirements: construct only nonempty groups, preserve cause and safe stage/job identifiers, selectively handle exactly the known domain type, propagate unmatched errors. No async needed. Sketch `input -> validators -> stage groups -> boundary`. Test normal no-error, empty input, repeated error messages, one nested branch, invalid type and unexpected leaf. Hint 1: collect errors in each stage; hint 2: use `split` and verify the remainder; hint 3: use a Counter and independently check branch paths. Acceptance: no empty group, exact duplicate counts, unexpected leaf still visible, original tree unchanged by selection. Deliver a small test module and independently add a third invalid field without AI.

### Exercise 2 — Selective recovery and reporting failure (intermediate)

Purpose: implement a typed selective handler, not a broad error suppressor. Prerequisites: §§4–5 and lab B. Input: a bounded group with a transient domain error, validation error and unexpected error; output: safe diagnostic records for handled types and propagated residual. Use two starred handlers; inject a reporting error in one handler and preserve the cause while allowing the other original match to run. Never actually retry an external operation. Normal case: one known error; boundary: no match; invalid case: starred group-class match compiled/executed only in a controlled fixture; failure case: new report error plus unexpected residual. Sketch `original -> partition -> typed handler -> residual/new error`. Hints: inspect `__cause__`; don't route new handler errors through subsequent peer clauses. Acceptance: later original handler executes, new error and residual propagate, cause contains the original matched branch, no secret data. Deliver tests with independent expected leaf multisets and trace-path assertions. Modify one handler to bare re-raise without AI and predict the outgoing tree before running.

### Exercise 3 — Optional versus required source fan-out (intermediate–advanced)

Purpose: practice structured concurrency and explicit partial-result policy. Prerequisites: 19.09 and lab C. Input: immutable tuple of at most four `(id, mode)` values, including missing, transient and unexpected cases; output: ordered typed outcomes only on normal scope exit, otherwise propagated failure. Design one required-all policy and one independent best-effort policy. Every admitted child is owned by a TaskGroup. Use event gates to ensure a child has entered before injecting a peer failure. Test empty, one, four, duplicate ID, malformed input, expected transient, unexpected defect, external cancellation and cleanup. Track started and cleaned job IDs; compare them after abort. Do not claim not-started jobs were cleaned. Use no actual remote services or retry loops. Diagram owner -> group -> children -> outcomes. Hints: handle known domain errors at child boundary, not in an unqualified outer catch; retrieve task results after group exit; preserve cancellation. Acceptance: input order and accounting in partial mode, no success tuple in strict/unknown error case, no unfinished owned tasks, invalid inputs rejected before scheduling. Deliver tests and an architecture note explaining why leaf count is not a job count. Introduce a deliberate order bug in a disposable copy and prove tests reject it.

### Exercise 4 — Nested group diagnostics and test oracle (advanced foundations)

Purpose: design a diagnostic view without erasing the source tree. Prerequisites: §5 and lab A. Input: fixed trusted nested group (at most eight leaf occurrences, depth four), with duplicate messages and a causal chain; output: safe structured summaries containing stage path, stable synthetic ID and allowlisted code, not raw messages. Preserve original exception references only for the short-lived test. Include a deliberate full-group predicate and a leaf-only predicate and explain their difference. Test empty selection, all selection, duplicate occurrences, nested path preservation, missing context, and a deliberately truncated formatted trace. No production logger, no secret strings or arbitrary untrusted object execution. Use `TracebackException` for trusted trace exercise and a separate summary for operational logging. Hints: test group nodes explicitly; represent branch paths as tuples; keep multiplicity rather than flattening to set. Acceptance: original structure retained, no raw messages in operational summary, all expected path/ID/code entries present, omitted display branches not counted as success. Deliver a README paragraph on complexity and retention; test a mutant that drops one branch, with unchanged tests. Retest one change independently without AI.

## 15. Assessment, evidence and mastery

### Knowledge assessment (answer before consulting hints)

1. Why can a group be useful even for sequential validation?
2. How does a cause chain differ from a nested exception group?
3. Explain the multiple inheritance of ExceptionGroup and what the two constructors accept.
4. Why is a constructed-but-never-raised leaf's traceback possibly absent?
5. How many immediate children and leaves are in the pipeline example?
6. Why does `except ValueError` not catch a group containing a ValueError?
7. How many times does one starred clause execute for two matching leaves?
8. What happens to unmatched leaves when the final starred clause finishes?
9. Why does a predicate that matches the root select all of its descendants?
10. What are the forbidden starred-handler match types and control-flow forms?
11. What is the difference between bare re-raise and a new exception raised in a handler?
12. Why can a TaskGroup have fewer or more error leaves than scheduled jobs?
13. When is an error only a retry candidate rather than safe to retry?
14. Why is cancelling an async owner not a rollback of external side effects?
15. Why must error counts be independent of trace display truncation and task error order?

Self-check after writing your answers: the key ideas are representation versus scheduling, cause versus structural child, ordinary/base exception boundary, actual raise site, 2/4, object matching versus member matching, once per nonempty subgroup, residual propagation, full subtree selection, group-class/bare/mixed/escaping syntax restrictions, original versus new propagation, observed not hypothetical failures, idempotency and budget, external state ownership, and multiset/tree invariants. If you cannot explain the reasons and show an example without reading the scripts, repeat the associated section.

### Evidence template

```text
Lesson: 19.10 | exercise: ... | revision: ...
Python version / implementation / build / runtime GIL state:
OS, hardware/available CPU, memory limit if known, event loop:
Dependency versions: standard library, no external service
Source path/hash or revision, exact run/test commands:
Fixture tree, task limit, timeout and stopping condition:
Predicted types, multiplicity, group shape and job outcomes:
Actual stdout/stderr, exit code, assertion evidence:
Observed cleanup and unresolved resource or side-effect status:
Negative control: defect, unchanged test, failure, restoration:
Independent no-AI modification and explanation:
Known limitations, untested variants and follow-up:
```

Do not invent outputs or claim an environment that you have not used. Record failed tests as evidence; do not delete them. If using an AI assistant during initial learning, inspect its error policy and independently trace the exact tree. Confirm it has not changed tests, weakened assertions, hidden failures with `return_exceptions`, inserted broad catch-and-return, introduced arbitrary external requests, or faked verification. Review the diff and run independently designed failure fixtures. At assessment time use no AI for one implementation change, one debugging problem and the oral/written explanation. If you need help, mark the assessment assisted and repeat independently later.

Suggested local mastery gate (not a replacement for the module completion gate): at least 12 correct and explained answers out of 15; all critical concepts (hierarchy, unmatched propagation, handler failures, cancellation and job-accounting) correct; all 23 reference tests pass in your environment; all four independent exercises satisfy their acceptance criteria with actual evidence; at least one effective negative control per chosen implementation; no unexpected failure suppressed, no fabricated result and no unfinished owned task. Document unverified target versions rather than claiming support. Any critical failure requires remediation and retest. A reference suite passing does not certify your own mastery.

## 16. Summary and curriculum handoff

An exception group preserves multiple observed errors and their structural relationships. Ordinary `except` matches the raised group object; `except*` handles matching subsets and lets unmatched errors propagate. Split and subgroup preserve context, but predicates can select an entire branch. Handler failures have their own propagation path. A TaskGroup's reported leaves are observed errors, not a universal job ledger. Correct engineering requires explicit ownership, safe diagnostics, typed outcomes, independent testing and cancellation integrity.

This completes the learning scope of SC04. The next scheduled lesson is `../SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md` (13/37 category, 13/21 module). It addresses bounded async worker pools and backpressure rather than eager finite fan-out. Proceed only after the applicable curriculum approval and prerequisite/mastery requirements are satisfied. No new queue, HTTP client or profiler is implemented here.
