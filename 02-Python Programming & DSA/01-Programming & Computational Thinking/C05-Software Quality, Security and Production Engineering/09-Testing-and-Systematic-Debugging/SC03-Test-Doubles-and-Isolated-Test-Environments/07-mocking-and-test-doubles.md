# 07 — Mocking and Test Doubles

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC03-Test-Doubles-and-Isolated-Test-Environments/`  
**Scheduled position:** 08/69 category; 08/16 module (lesson number 07)  
**Baseline:** CPython 3.13; pytest 9.0.2; standard-library `unittest.mock` and `sqlite3`. **Suggested study time:** 3–4 hours plus independent practice; adjust after the readiness diagnostic.

## 1. Purpose and learning outcomes

Imagine a data-ingestion program that receives a record, validates its quantity, stores it and sends a confirmation. To check whether the program behaves correctly when storage times out, you could wait for a real database failure. That would be expensive, unpredictable and potentially unsafe. Instead, you can supply a controlled replacement that raises `TimeoutError` at precisely the point you want to investigate. The application code still executes its actual decision-making logic. The replacement supplies the condition needed to examine that logic.

That is the essence of a **test double**. It is not a mechanism for making incorrect software pass a test. It lets you control the circumstances under which real behavior is exercised. Replacing the dependency is a design choice; every replacement removes some real behavior from the test's evidence boundary.

This lesson starts SC03. Files 01–04 and 08 established meaningful oracles, test levels, pytest, AAA, boundary cases and exception contracts. Files 05–06 showed how to isolate a failure through inspection and minimal reproduction. You will now deliberately control dependencies to make otherwise difficult cases repeatable, and then reconnect the real dependency to detect gaps left by the substitute.

After completing the lesson, you should be able to:

1. Identify the system under test, its dependencies, its behavior and the boundaries of an isolated test.
2. Distinguish dummy objects, stubs, fakes, spies and mocks by their role in a test, not by their Python class name.
3. Use `Mock`, `MagicMock` at awareness level, `return_value`, `side_effect`, call assertions and call history correctly.
4. Explain how `patch()` replaces a binding temporarily and select the namespace in which the tested code actually resolves a name.
5. Use `spec`, `spec_set`, `create_autospec()` and `autospec=True` to detect selected interface mistakes, and explain what they cannot verify.
6. Pass simple callable or object dependencies explicitly instead of patching global names when this improves design.
7. Verify outcomes, state, errors and required interactions without over-specifying incidental implementation details.
8. Demonstrate a simulated timeout, an invalid-input rejection with no side effects, and a real local SQLite integration check that detects behavior a fake misses.
9. Independently review and repair ineffective or excessive mocking, including AI-generated tests.

Learning cycle: **requirement → dependency map → independent oracle → choose smallest adequate real or substitute dependency → execute real subject → inspect evidence → challenge the test → reconnect real boundary → independent defence**.

## 2. Prerequisites and readiness diagnostic

| Knowledge | Minimum requirement | Remediation |
|---|---|---|
| M01, M04 | Function parameters, return values, names, mutable objects and pure functions | Draw bindings for two references to one list; pass a function as an argument. |
| M06 | Narrow exceptions, propagation, context managers | Write a function that raises `ValueError`, and use `pytest.raises` around only that call. |
| M07, M08 | Imports, isolated environment, test commands | Revise `from module import name` vs `import module`; verify interpreter. |
| M09 01–04, 08 | Test levels, AAA, fixtures, independent expected values, boundary and exception checks | Write normal/zero/invalid cases for a pure transform. |
| M09 05–06 | Inspect calls, separate symptom from cause, minimal reproduction | Reproduce a wrong return before modifying a function. |
| M14 SQLite (preview only) | Understand table, insert, select, commit and close | Read the short SQLite bridge in §7; comprehensive database study belongs to M14. |

You do not need inheritance, abstract base classes, `Protocol`, dependency-injection containers, network services or advanced decorators. The few classes below have `__init__` and ordinary methods only; if new to these, think of an object as a group of named functions with its own data. A callable is simply something you can invoke with parentheses. M10 and M11 develop these mechanisms in detail; M16 owns architecture and formal dependency direction. M17–18 own security, retries and recovery; M20 owns advanced contract suites, concurrency and plugin architecture.

**Entry diagnostic (no AI):** Predict `f(0)` if `def f(q): return q + 1`. Write an independent expected value. Explain why `assert f(0)` cannot distinguish 1 from 2. Explain the difference between an argument and a dependency. Predict whether a function that raises `TimeoutError` executes the following line. Draw the reference binding for `from provider import send`. If any explanation is uncertain, revise the corresponding prerequisite before the lab. Do not solve a missing prerequisite by mocking the thing you do not understand.

## 3. Foundations — controlling a dependency without replacing the subject

### 3.1 Vocabulary and mental model

| Term | Meaning |
|---|---|
| System under test (SUT) | The function, component or system whose behavior the test intends to establish. |
| Collaborator / dependency | Something the SUT uses to perform work: another callable, object, database, filesystem, clock or remote client. |
| Test double | A substitute used for a production collaborator under test conditions. |
| Seam | A point at which a collaborator can be supplied or replaced without rewriting the behavior being tested. |
| Dependency injection | Supplying a dependency from outside the component, e.g. as a function argument. No framework is required. |
| State verification | Inspecting observable results or state after an operation. |
| Interaction verification | Checking communication across a boundary: which calls occurred and with which arguments. |
| Interface | The usable attributes, callable signatures and documented behavior of a collaborator. |
| Contract | Promises about inputs, outputs, effects and failures, not merely a function signature. |
| Fidelity | How closely the substitute matches relevant behavior of the actual dependency. |
| Isolation | Deliberately controlling dependencies and mutable state so a test exercises a known scenario. Not a security sandbox. |

```text
Real path                       Isolated test path
caller                          test (arrange known conditions)
  |                                      |
  v                                      v
application logic <---contract---> actual application logic (same SUT)
  |                                      |
  v                                      v
real storage / sender             controlled storage / sender substitute
  |                                      |
  v                                      v
real effect                       simulated state / recorded call / exception
                                         |
                                         v
                                  test compares to oracle
```

A dependency may be internal to your own application, not only an external vendor. Conversely, a pure helper you can run cheaply is often best left real. A test boundary is chosen according to the requirement. If testing arithmetic, keep the arithmetic real. If testing handling of a database timeout, simulate the storage failure but keep the caller's decision logic real. If testing SQL persistence, execute real SQL on a private disposable database. None of these choices makes the other tests unnecessary.

### 3.2 Why use doubles?

A dependency might be expensive, time-dependent, difficult to configure, destructive, or unavailable. A double can offer deterministic input, rare failure simulation, faster local feedback and safe avoidance of network or paid services. A double can also expose communication that would otherwise be difficult to observe. But each one introduces a second implementation or assumption. If an API changes its accepted fields, a stub may continue returning yesterday's response. If a real adapter stores the wrong quantity, a mock still records the expected call. If a fake ignores unique constraints, a test cannot establish that duplicate writes are handled by the real storage engine.

Example: you want to verify that a valid record with quantity zero is stored as zero and that exactly one notification is attempted after a successful save. Use a real `transform_quantity` function and a fresh repository substitute. Check both the returned receipt and the data stored in the fake. For storage correctness, also use the actual SQLite adapter and inspect persisted state through a separate connection. For an external notification provider, the lab only verifies the local call contract; it does not claim a remote delivery.

### 3.3 Choose the evidence boundary from requirements

| Requirement | Smallest useful check | What remains unverified |
|---|---|---|
| Quantity zero is valid | Real pure function and literal expected result | Data-source decoding, storage, delivery |
| Caller passes zero to storage and returns its receipt | Real caller, controlled repository | Actual SQL persistence |
| Caller suppresses notification on storage failure | Repository configured to raise; sender spy/mock | Actual storage availability |
| Saved quantity survives connection closure | Real SQLite adapter, new connection | Network database and concurrent workloads |
| A complete CLI uses the right dependencies | Real local program entry point | Any external provider not exercised |

Do not decide test levels based on whether the test uses `Mock` or pytest. A test with several real components may be a unit/component test in one architecture and an integration test in another. State the actual scope and dependency choices. Isolation is useful even for integration tests: a temporary database is real storage behavior with a controlled environment.

## 4. The five test-double roles

Terminology varies across teams. We use the following distinctions consistently throughout this lesson. A single object may serve different roles in different tests; the Python class `Mock` can be used as a stub or a spy as well as for interaction verification.

| Role | Main purpose | Example | Main limitation |
|---|---|---|---|
| Dummy | Fill an argument that is not used on the selected path | Placeholder passed to a function that exits early | Cannot exercise dependency behavior |
| Stub | Supply selected responses or failures | `lambda key: 7` | May return implausible responses if contract is not checked |
| Fake | Provide a simplified working implementation | In-memory repository with a list of saved rows | May omit transactions, constraints, durability |
| Spy | Record actual invocations for inspection, possibly while delegating | Recording callable | Recorded history is not proof of downstream success |
| Mock | Verify specified communication as part of the test oracle | Check sender was invoked once with expected receipt | Can couple tests to implementation details |

### 4.1 A small common example

Create the following file in the private lab workspace described in §6. The tests make each role visible without involving a real service.

<!-- lab-file: test_roles.py -->
```python
from unittest.mock import Mock


def process(quantity, lookup, sender):
    if type(quantity) is not int or not 0 <= quantity <= 100:
        raise ValueError("invalid quantity")
    if quantity == 0:
        return 0
    rate = lookup("standard")
    total = quantity * rate
    sender(total)
    return total


def test_dummy_unused_on_zero():
    assert process(0, object(), object()) == 0


def test_stub_supplies_rate():
    def lookup(_key):
        return 7

    assert process(3, lookup, lambda _total: None) == 21


def test_fake_has_behavior():
    rates = {"standard": 7, "other": 9}
    assert process(3, rates.__getitem__, lambda _total: None) == 21
    assert rates["other"] == 9


def test_spy_records_notification():
    calls = []

    def recording_sender(total):
        calls.append(total)

    assert process(3, lambda _key: 7, recording_sender) == 21
    assert calls == [21]


def test_mock_verifies_required_interaction():
    sender = Mock(return_value=None)
    actual = process(3, lambda _key: 7, sender)
    assert actual == 21
    sender.assert_called_once_with(21)
```

This introductory example defines its own separate pricing-like contract (not the quantity-storage contract used later). Zero requires no calls and returns zero. For a nonzero quantity, the result is quantity multiplied by the supplied rate; sender is called once with the result. The literal oracle `21` comes from `3 × 7`, not a second call to `process`. The dummy would cause a `TypeError` if the program tried calling it; that is a useful accidental-use signal. In the fake case the dictionary lookup genuinely supports multiple keys and raises for missing keys; it is a tiny local substitute for a rate lookup. It does not reproduce a remote service. The spy records data in a list, and the mock's built-in assertion expresses the required interaction. The no-op sender in stub/fake tests is another stub-like collaborator; those tests are not claiming to verify notification. 

**Trace the mock case:** `process(3, ..., sender)` validates, invokes the supplied lookup with `'standard'`, receives 7, computes 21, calls `sender(21)` and returns 21. The test compares the result and then checks the mock's call history. If the application returned 999 after sending 21, the interaction assertion would still pass; the outcome assertion would fail. If the correct value were returned but the sender were never called, the outcome check would pass but the required interaction would fail. Both aspects matter for this contract.

### 4.2 State vs interaction; when a call count is a real requirement

Suppose a function calls `strip()` twice instead of once on a short string. If the returned value is identical and no effect is externally observable, testing the exact count usually adds brittleness. By contrast, if sending the same notification twice incurs cost or duplicates a user-facing event, the number of attempted sends is relevant. Check `assert_called_once_with` in the latter case, not every internal method invocation. Even that assertion only establishes one local invocation for the tested call, not global exactly-once delivery across crashes or retries.

A fake is often more readable when a test needs to inspect final state. A spy can observe a real local operation if wrapping it is safe. A stub makes a rare response easy to simulate. A mock can enforce a boundary interaction. Prefer a fresh real object when it is small, deterministic and safe; an unnecessary double increases maintenance burden without buying isolation you need.

## 5. `unittest.mock` from first principles

### 5.1 What happens when a mock is invoked?

`unittest.mock` is part of Python's standard library; no third-party `mock` package is needed. `pytest` can run ordinary tests that import its APIs. A `Mock` instance stores configurable attributes and call records. When invoked it records its arguments; configured behavior then determines the result or exception. A permissive mock may create child mocks on attribute access and return another mock when called. This behavior is convenient for configuring nested dependencies but dangerous if it hides missing attributes or unexpected return types.

`MagicMock` provides implementations of many special-method hooks, such as `__len__` and context manager methods. Use it when genuinely necessary to represent those protocols, not by default. A `MagicMock` is normally truthy even though its default length is zero; this is not a realistic model of all real objects. Set concrete return values rather than relying on default truthiness. For this lesson ordinary `Mock` is enough for callable storage and notification, and `MagicMock` is only demonstrated for awareness.

### 5.2 Main API reference

| API | Meaning and use |
|---|---|
| `Mock(return_value=value)` | Every normal call returns the configured object; mutable return values may be reused. |
| `mock.method.return_value = value` | Configure a child method's result. |
| `Mock(side_effect=ExceptionType)` or instance | Raise that exception on invocation. |
| `Mock(side_effect=[a, b])` | Consume successive items; exception entries are raised; exhaustion raises `StopIteration` for ordinary mocks. |
| `Mock(side_effect=callable)` | Call that function with the invocation arguments and use its result, unless it returns `DEFAULT`. |
| `mock.side_effect = None` | Remove the configured side effect. |
| `mock.called`, `mock.call_count` | Was it called; how many times? |
| `mock.call_args`, `mock.call_args_list` | Most recent call (or `None` before any call); list of direct calls. |
| `mock.mock_calls` | Calls including relevant child/method and return-value interactions. |
| `assert_called_with(...)` | Most recent call matches; may have been called earlier too. |
| `assert_called_once_with(...)` | Exactly one direct call, with specified arguments. |
| `assert_any_call(...)` | At least one matching call in history. |
| `assert_has_calls([...], any_order=False)` | Specified sequence must occur in `mock_calls`; default allows extra calls before/after. `any_order=True` allows order to vary. |
| `assert_not_called()` | Zero direct calls. |
| `reset_mock()` | Reset call bookkeeping (including child mocks); configured return values and side effects normally remain. Prefer a new mock per test. |
| `Mock(wraps=callable)` | Delegate to real callable unless higher-priority configured behavior supplies a result. Use only harmless real behavior. |

Do not write `assert sender.assert_called_once_with(21)`: the assertion method already raises on mismatch and returns `None` on success. `assert None` would fail even though the call was correct. `called` alone does not tell you arguments or multiplicity.

### 5.3 Guided API exercises (G1, beginner to intermediate)

**Objective:** predict a mock's result, exception and history; distinguish configured assumptions from actual application behavior. **Prerequisites:** §§2–4, exceptions and pytest. **Inputs:** fixed synthetic numbers and labels. **Output:** passing tests and written predictions. **Constraints:** no real I/O, new mock in every test, no large data or repeated unbounded invocation. **Tools:** CPython 3.13, pytest 9.0.2, `unittest.mock`. Create `test_mock_api.py` in the local lab root; no installation beyond pytest.

<!-- lab-file: test_mock_api.py -->
```python
from unittest.mock import DEFAULT, MagicMock, Mock, call, create_autospec

import pytest


def test_return_value_and_call_history():
    lookup = Mock(return_value=8)
    assert lookup("a") == 8
    assert lookup("b") == 8
    assert lookup.call_count == 2
    assert lookup.call_args == call("b")
    assert lookup.call_args_list == [call("a"), call("b")]
    lookup.assert_called_with("b")
    lookup.assert_any_call("a")
    lookup.assert_has_calls([call("a"), call("b")])


def test_side_effect_raises_and_records_call():
    storage = Mock(side_effect=TimeoutError("synthetic timeout"))
    with pytest.raises(TimeoutError, match="synthetic timeout"):
        storage(0)
    storage.assert_called_once_with(0)


def test_side_effect_sequence_is_finite():
    reader = Mock(side_effect=[2, TimeoutError("synthetic"), 4])
    assert reader() == 2
    with pytest.raises(TimeoutError):
        reader()
    assert reader() == 4
    with pytest.raises(StopIteration):
        reader()
    assert reader.call_count == 4


def test_side_effect_callable_and_default():
    def choose(key):
        if key == "special":
            return 3
        return DEFAULT

    reader = Mock(return_value=7, side_effect=choose)
    assert reader("special") == 3
    assert reader("ordinary") == 7
    reader.side_effect = None
    assert reader("special") == 7


def test_wrapped_real_function():
    def double(value):
        return value * 2

    spy = Mock(wraps=double)
    assert spy(4) == 8
    spy.assert_called_once_with(4)


def test_reset_history_not_configuration():
    reader = Mock(return_value=4)
    assert reader() == 4
    reader.reset_mock()
    reader.assert_not_called()
    assert reader() == 4


def test_permissive_mock_and_magic_defaults():
    reader = Mock()
    assert isinstance(reader.typo(), Mock)
    magic = MagicMock()
    assert bool(magic) is True
    assert len(magic) == 0


def test_mutable_arguments_are_not_snapshots():
    sender = Mock(return_value=None)
    payload = {"quantity": 0}
    sender(payload)
    payload["quantity"] = 99
    assert sender.call_args == call({"quantity": 99})


def send_receipt(receipt, *, channel):
    return f"{channel}:{receipt}"


def test_spec_limits_attribute_lookup():
    sender = Mock(spec=send_receipt)
    with pytest.raises(AttributeError):
        _ = sender.misspelled_attribute
    sender.extra = 1  # ordinary spec does not forbid arbitrary assignment
    assert sender.extra == 1


def test_spec_set_limits_assignment():
    sender = Mock(spec_set=send_receipt)
    with pytest.raises(AttributeError):
        sender.extra = 1


def test_autospec_enforces_signature_not_return_contract():
    sender = create_autospec(send_receipt, return_value=123)
    with pytest.raises(TypeError):
        sender(7, "lab")  # channel is keyword-only
    sender.assert_not_called()
    assert sender(7, channel="lab") == 123  # real function returns text
    sender.assert_called_once_with(7, channel="lab")
```

**Execution:** after setup (§6), run `python -m pytest -q test_roles.py test_mock_api.py`. Expected: 16 collected and passing tests. The `pytest.raises` blocks are successful tests of failure behavior, not 16 successful real external operations. Predict the result of each before executing. For the iterable sequence the third call still returns 4 after the second raises; the fourth call exhausts it. An ordinary mock records calls even when its configured side effect raises. Signature rejection by an autospecced callable happens before forwarding the invalid call to the underlying mock; the test checks that distinction.

**Execution model in more detail:** for ordinary mocks, if `side_effect` is not `None` it takes priority; a returned `DEFAULT` permits fallback to an explicitly configured `return_value`, then wrapped behavior if appropriate. If no concrete behavior is supplied, a default return mock may be created. Reading a mock's attributes can itself create objects; a flexible mock does not guarantee a collaborator actually supports those names. In a wrapped spy, leave `return_value` unconfigured if you want to observe real behavior. `side_effect` functions may also record or mutate data; use such behavior only when the contract calls for it.

**Call history and mutability:** a call record holds references to arguments, not independent deep copies. The dictionary in the last history example is changed after the call, so its recorded representation also changes. If the required evidence concerns the value at send time, use an immutable payload or record a small explicit copy inside a spy when the call occurs. A shallow copy is insufficient for nested mutable data. Avoid recording secrets or copying huge payloads just to assert a call.

**Practice variations:** predict what happens if `side_effect` is a list of two items and three calls occur. Then try it in a separate test. Change only the expected latest argument in the first test to an incorrect label and observe its failure; restore the original. Write a new test distinguishing `assert_called_with` and `assert_called_once_with` for two calls with equal arguments. Hint: same last call does not imply only one call. Save the actual test results and explain why a mock returning 8 does not demonstrate that a real rate provider returns 8.

**Acceptance G1:** baseline 16 tests pass; you can explain each of the five roles, predict iterable exhaustion, reproduce a deliberately incorrect call assertion, and explain why the `123` return from an autospec is not a valid substitute for the real string contract. If failing, inspect actual `call_args_list`, not just `.called`; restore the correct oracle and rerun. All activities are local and have negligible resource demands at the stated scale.

### 5.4 `spec`, `spec_set` and autospec: structural versus semantic compatibility

A `spec` tells a mock which attributes to expose. `spec_set` restricts both getting and assigning unsupported attributes. A callable spec can also normalize some argument comparisons in call assertions, but plain `Mock(spec=...)` is not equivalent to signature enforcement at invocation. `create_autospec()` attempts to model callable signatures; with a class and `instance=True` it models an instance and its visible methods, while `spec_set=True` restricts attribute assignment. `patch(..., autospec=True)` constructs a replacement from the original target.

For example, `create_autospec(send_receipt, return_value=123)` will catch an omitted keyword-only parameter, but happily returns an integer instead of a string. It will not validate type annotations, accepted values, SQL semantics, side effects, authentication, timeout guarantees or actual service availability. A mock may not discover attributes created only inside `__init__` when speccing a class; inspect a safe representative instance or use a small explicit callable interface where appropriate. Introspection may access attributes/descriptors; do not blindly autospec objects with side-effectful properties. Built-in callables or unusual wrappers may have limited inspectable signatures. This lesson uses simple Python-defined functions and methods.

## 6. Environment, patching and Python name resolution

### 6.1 Safe environment and directory layout

Create an empty private learning workspace outside the official curriculum tree, for example `mocking-lab`. These are learner-created temporary practical files, not new curriculum entries. Work under your ordinary user permissions and never reuse a production database, a company workspace, credentials or an API key. All Python examples are local, synchronous and intentionally bounded. No paid API, external network call, database server, GPU or special IDE is required. The only third-party dependency is pytest. Use the existing approved M08 environment if it matches the baseline; otherwise create an isolated venv using your installed Python 3.13.

```bash
# POSIX shell, inside your new empty lab directory
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install "pytest==9.0.2"
python --version
python -m pytest --version
python -m pip check
```

```powershell
# Windows PowerShell, inside your new empty lab directory
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "pytest==9.0.2"
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
```

On Windows, use `.\.venv\Scripts\python.exe` in place of `python` in subsequent commands if the environment is not activated. On POSIX use `python` after activation. If your launcher differs, select the actual interpreter path and verify it. Installation downloads packages and can execute package installation logic; use the trusted package source or vetted wheelhouse from M08, check the exact package name, review the dependency set, avoid elevated permissions, and do not install if network or organizational policy forbids it. The direct version pin is not a complete transitive lock or a security audit. Preserve the approved lock when available; record `python -m pip freeze` locally and `python -m pip check` output (do not share private URLs or credentials). Do not force an installation over a conflict. Standard-library modules `sqlite3` and `unittest.mock` should already be available; check them with:

```bash
python -c "import sqlite3, unittest.mock; print(sqlite3.sqlite_version)"
```

If unavailable, use a supported Python distribution with SQLite enabled, or complete G1/G2 first and mark the real integration portion blocked. Do not replace SQLite with a fake and report integration success. Stop any command that hangs unexpectedly; the lab suite should be small and finite. No timeout-enforcement plugin is required; a manual interrupt stops unexpected local execution. When running in an automated harness, use an external process deadline appropriate to your environment. Never point `--basetemp` at a directory containing files you need: pytest may remove its contents. Prefer default unique temp paths or a dedicated disposable child of a private lab directory. Review cleanup manually; do not recursively delete arbitrary paths.

```text
mocking-lab/                  # local practice only
  test_roles.py
  test_mock_api.py
  provider.py
  consumer.py
  module_consumer.py
  test_patching.py
  quantity_transform.py
  receipt_service.py
  repository.py
  test_receipt_unit.py
  test_receipt_integration.py
```

Use a plain editor to create each named file exactly once. Run commands from the lab root so imports resolve to your lab modules. Avoid naming files `mock.py`, `unittest.py`, `sqlite3.py` or `pytest.py`, which can shadow dependencies. The `tmp_path` fixture is used later solely for a disposable local database. Detailed fixture isolation and environment monkeypatching belong to File 09.

### 6.2 How `patch` replaces a name

Python imports bind names. If `consumer.py` executes `from provider import fetch_rate`, its own module namespace gets a binding to the function object present at that moment. Reassigning `provider.fetch_rate` later does not automatically reassign `consumer.fetch_rate`. If the consumer instead executes `import provider`, then the expression `provider.fetch_rate` retrieves an attribute from the module object at call time. The correct patch target follows the lookup performed by the SUT.

```text
Before patch (from-import):
provider.fetch_rate ──┐
                     ├──> original function object
consumer.fetch_rate ──┘

Patch provider.fetch_rate only (consumer already imported):
provider.fetch_rate ─────> replacement mock
consumer.fetch_rate ─────> original function object

Patch consumer.fetch_rate:
consumer.fetch_rate ─────> replacement mock (during with block)
consumer.fetch_rate ─────> original binding (after block)
```

A patch is temporary assignment and restoration, not a global rewrite of all references. `patch("consumer.fetch_rate", ...)` resolves a dotted target when the patch is activated. Context manager form keeps the scope obvious; decorator form applies to the decorated call. `patch.object(obj, "name", ...)` acts on an already identified object. On ordinary exit or exception the context manager restores the target. A patch does not reverse real effects performed while it was active, stop another thread from observing it, or modify default parameter values and closure references captured earlier. Avoid globally patching builtins or other shared internals; prefer injection. Do not use `create=True` to conceal a typo in a target; normally an absent attribute is a useful error.

### 6.3 Guided patching lab (G2, intermediate)

**Purpose:** reproduce a wrong-namespace mistake, inspect the recorded calls and demonstrate restoration after a failure. **Inputs:** quantity 3 and known rates 5 or 7. **Oracle:** 3 × 5 = 15, 3 × 7 = 21. **Preconditions:** G1 passes; these modules are toy local functions, not wrappers of any real service. **Constraint:** no network, bounded single calls, no shared patch spanning tests. **Outputs:** independent predictions, seven tests and restoration evidence.

<!-- lab-file: provider.py -->
```python
def fetch_rate(name):
    if name != "standard":
        raise ValueError("unknown rate")
    return 5
```

<!-- lab-file: consumer.py -->
```python
from provider import fetch_rate


def total(quantity):
    return quantity * fetch_rate("standard")
```

<!-- lab-file: module_consumer.py -->
```python
import provider


def total(quantity):
    return quantity * provider.fetch_rate("standard")
```

<!-- lab-file: test_patching.py -->
```python
from unittest.mock import patch

import pytest

import consumer
import module_consumer
import provider


def test_wrong_namespace_is_a_real_call():
    # All three modules above are already imported.
    with patch("provider.fetch_rate", return_value=7) as lookup:
        actual = consumer.total(3)
        assert actual == 15
        lookup.assert_not_called()


def test_correct_from_import_target():
    original = consumer.fetch_rate
    with patch("consumer.fetch_rate", return_value=7, autospec=True) as lookup:
        assert consumer.total(3) == 21
        lookup.assert_called_once_with("standard")
    assert consumer.fetch_rate is original
    assert consumer.total(3) == 15


def test_module_attribute_lookup():
    with patch("provider.fetch_rate", return_value=7) as lookup:
        assert module_consumer.total(3) == 21
        lookup.assert_called_once_with("standard")


def test_patch_object_and_restoration_on_exception():
    original = provider.fetch_rate
    with pytest.raises(RuntimeError, match="controlled"):
        with patch.object(provider, "fetch_rate", return_value=7):
            assert module_consumer.total(3) == 21
            raise RuntimeError("controlled")
    assert provider.fetch_rate is original
    assert module_consumer.total(3) == 15


@patch("consumer.fetch_rate", autospec=True, return_value=7)
def test_decorator_supplies_replacement(lookup):
    assert consumer.total(3) == 21
    lookup.assert_called_once_with("standard")


def test_missing_attribute_is_not_silently_created():
    with pytest.raises(AttributeError):
        with patch("consumer.fetch_raet", return_value=7):
            pass


def test_autospec_on_patched_function():
    with patch("consumer.fetch_rate", autospec=True) as lookup:
        with pytest.raises(TypeError):
            consumer.fetch_rate()
        lookup.assert_not_called()
```

Run `python -m pytest -q test_patching.py`; expected seven passes. Test 1 is a positive demonstration of the wrong-patching phenomenon, not a recommendation: the actual real function is harmless. In a remote adapter, an incorrect patch could trigger a real paid request or state-changing operation. Never use a live collaborator to see whether a patch works. Verify the patch call and intended result with a harmless local specimen first.

**Dry run of the correct target:** on entering the context manager, the module `consumer` has its `fetch_rate` attribute replaced by an autospecced function-like mock. `consumer.total` evaluates that attribute via its global namespace, calls the replacement with `"standard"`, receives 7 and computes 21. The test verifies both behavior and interaction. When the block exits, the original binding is restored; the subsequent invocation returns 15. The patch object is not the database or function itself globally. The direct-import and module-import contrast depends on both modules having been imported before activation; importing a consumer for the first time under an active provider patch could capture the replacement into its own namespace.

**Decorator awareness:** when stacking `@patch` decorators, replacements are supplied to the function from the innermost/bottom decorator outward. Keep stacks small; context managers make lifetimes clearer. Manual `start()`/`stop()` patchers require reliable cleanup even if setup fails, so use `with` or a decorator here. The same shared namespace can be read by other calls during a patch; this lab is synchronous. Concurrent mocking requires additional care deferred to M19–20.

**Investigate and repair:** temporarily change `test_correct_from_import_target` to patch `provider.fetch_rate` while retaining its original expected 21 and required call. Predict which assertion fails, run only that test, inspect its actual 15, and restore the correct namespace. Do not change the oracle to 15; that would stop testing the intended substituted scenario. Check `consumer.fetch_rate is provider.fetch_rate` before patch, during the wrong patch and after it. The object identity check is diagnostic, not a general application requirement. If you get `ModuleNotFoundError`, check the working directory and filenames. If you get a `TypeError` under autospec, compare the invocation signature with the real definition. If a patch seems to work but has no calls, suspect a wrong binding, a branch bypass or a captured default.

**Acceptance G2:** seven baseline cases pass; reproduce the wrong patch failure with the independent oracle unchanged, then restore it; explain the two import forms and prove restoration after the deliberately raised exception. Keep evidence of the failure reason and green rerun. No external effects are possible in these named toy modules.

## 7. Guided engineering lab — dependency injection and real integration

### 7.1 Problem and contract (G3, intermediate)

Build a local quantity receipt service. The real domain transformation from File 06 must remain unchanged: a record is a dictionary containing an exact integer `quantity` between 0 and 100 inclusive, excluding booleans; the returned dictionary is new. Store the validated quantity through an injected repository and notify through an injected callable. This new service is deliberately narrower than the earlier batch-intake CLI; it operates on one record at a time. It is not a full delivery or financial transaction system.

| ID | Requirement and independent expected behavior |
|---|---|
| R1 | `{ "quantity": 0 }` is accepted. Given an empty repository, save exactly zero and return `{"id": 1, "quantity": 0}`. |
| R2 | Valid 100 is accepted; input remains unchanged; notify once with a separate dictionary containing the receipt. |
| R3 | Missing quantity, `None`, `True`, text, -1, 101 and non-dictionary records raise `ValueError` before any storage or notification attempt. |
| R4 | Repository exposes `save(quantity)` and returns a positive integer ID; if `save` raises a synthetic `TimeoutError` before persisting, propagate it and do not notify. No automatic retries. |
| R5 | After successful storage, call `notify(receipt)` once; if it raises, propagate its exception. The completed storage operation is not rolled back. No retry or exactly-once guarantee. |
| R6 | A real SQLite adapter saves the exact integer and returns its generated ID; after closing and reopening the database, the row is visible. |
| R7 | Notification-side mutation of the receipt dictionary must not modify the returned receipt. Only immutable integer fields are present. |

The repository contract assumes a trusted, compatible implementation; this service does not validate arbitrary repository IDs or prove that a returned ID corresponds to persistence. A real timeout can occur after a write has committed, so R4 only models a known pre-write failure. Never infer absence of a real write from a timeout alone. A separate exercise will investigate partial failure; comprehensive idempotency and recovery belong to M18.

### 7.2 Architecture and design decision

```text
                     record (synthetic)
                            |
                            v
                 store_quantity(record, repository, notify)
                            |
                            v
                 real transform_quantity (pure)
                     | valid       | invalid
                     v             +--> ValueError; no calls
              repository.save(quantity)
                | success          | failure
                v                  +--> propagate; no notify
           receipt = {id, quantity}
                |
                v
           notify(receipt.copy())
                | success          | failure
                v                  +--> propagate; prior save remains
            return receipt

repository implementations: in-memory fake OR real local SQLite adapter
notification implementation: local mock, recording callable or harmless no-op
```

The function receives dependencies instead of creating an actual connection or sender internally. This separates domain policy from external mechanisms. It also lets a caller supply a real dependency without requiring a patch. A small explicit callable or object interface is usually sufficient for Python services of this size. The outer application is responsible for constructing the repository and choosing its authorized resources. Do not inject a different implementation of the essential domain transformation merely to avoid testing it.

### 7.3 Reuse the established core

Copy this file unchanged from File 06 (or enter it as shown). It deliberately accepts only integer quantities; text decoding was a separate adapter responsibility in File 06.

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

### 7.4 Application implementation

<!-- lab-file: receipt_service.py -->
```python
from quantity_transform import transform_quantity


def store_quantity(record, repository, notify):
    normalized = transform_quantity(record)
    quantity = normalized["quantity"]
    receipt_id = repository.save(quantity)
    receipt = {"id": receipt_id, "quantity": quantity}
    notify(receipt.copy())
    return receipt
```

The application never chooses a database filename or network address. It passes a validated integer to the repository and passes a shallow copy of the receipt to the sender. Copying is sufficient for these two immutable integer fields, not a general deep-isolation strategy. Note that a failure after save is not atomic across storage and notification. A real solution might use an outbox and idempotent delivery, but do not add those mechanisms to this lab.

### 7.5 Implement two repository choices

<!-- lab-file: repository.py -->
```python
class MemoryRepository:
    def __init__(self):
        self.rows = []

    def save(self, quantity):
        receipt_id = len(self.rows) + 1
        self.rows.append((receipt_id, quantity))
        return receipt_id


class SQLiteRepository:
    def __init__(self, connection):
        self.connection = connection
        with self.connection:
            self.connection.execute(
                "CREATE TABLE IF NOT EXISTS receipts ("
                "id INTEGER PRIMARY KEY, quantity INTEGER NOT NULL "
                "CHECK(quantity BETWEEN 0 AND 100))"
            )

    def save(self, quantity):
        with self.connection:
            cursor = self.connection.execute(
                "INSERT INTO receipts(quantity) VALUES (?)", (quantity,)
            )
            receipt_id = cursor.lastrowid
        return receipt_id
```

A class is used as a small container for related data and functions. `self` denotes the current instance. `MemoryRepository()` creates a fresh list per instance. It implements the save operation using memory only. A new row receives an incrementing ID as long as the list is not modified externally; in this lab no deletion or concurrent access is allowed. A fake is not the same as an in-memory SQLite database. The latter executes the real SQLite engine; the list fake does not.

**SQLite bridge:** a table is a collection of rows with defined columns. `INSERT` writes a row; `SELECT` retrieves rows. `INTEGER PRIMARY KEY` in this schema allows SQLite to supply a row ID when none is specified. The `?` placeholder binds the quantity as data rather than constructing SQL text from it. `(quantity,)` is a one-element tuple. The connection is supplied by the test fixture and configured with `autocommit=False` (Python 3.12+). The `with connection:` blocks handle commit on normal exit and rollback on exception as appropriate; they do not close the connection. The fixture uses `contextlib.closing` to close it after use. The SQL check and non-null rule help constrain storage, but SQLite's typing rules differ from Python's exact integer rule; the real domain validation is still required. No production database access is authorized, no network or credentials are needed. M14 owns deeper SQL and transactions; M17 owns secure database access.

### 7.6 Hand-calculate a test plan before coding

| Case | Input / dependency setup | Expected outcome | Test boundary |
|---|---|---|---|
| U1 | 0, empty fake | Receipt id 1; fake row `(1, 0)` | Actual transform and service, fake storage |
| U2 | 100, mock save returns 8 | Receipt id 8, qty 100; one save and one notify | Actual transform and service, mock collaborators |
| U3 | Invalid values from R3 | `ValueError`; no calls | Actual validation |
| U4 | valid 0, save raises timeout | timeout propagates; sender not called | Actual caller failure path |
| U5 | valid 7, notify raises | exception propagates; fake contains `(1, 7)` | Actual caller partial-success path |
| U6 | valid 0, sender mutates dictionary | returned quantity stays 0; persisted state stays 0 | Actual caller ownership policy |
| U7 | valid 0 and 100, same fake | IDs 1, 2; two separate records | Fake semantics and caller |
| I1 | 0 and 100, new database | returned receipts and rows match; visible after reopen | Real local storage integration |
| I2 | invalid -1 | no rows written or notify calls | Real local storage integration |
| I3 | notification raises after save | committed row remains after reopen | Real local transaction behavior |

The expected outcomes are calculated from R1–R7. Tests do not derive the desired quantity by calling the production transformer again. Independent assertions must detect incorrect transformations rather than agreeing with them.

## 8. Implement and execute the meaningful suite

### 8.1 Unit/component tests with controlled collaborators

<!-- lab-file: test_receipt_unit.py -->
```python
from unittest.mock import Mock, create_autospec

import pytest

from receipt_service import store_quantity
from repository import MemoryRepository


def test_zero_is_stored_in_fake():
    repo = MemoryRepository()
    notify = Mock(return_value=None)
    actual = store_quantity({"quantity": 0}, repo, notify)
    assert actual == {"id": 1, "quantity": 0}
    assert repo.rows == [(1, 0)]
    notify.assert_called_once_with({"id": 1, "quantity": 0})


def test_maximum_with_autospecced_repository():
    repo = create_autospec(MemoryRepository, instance=True, spec_set=True)
    repo.save.return_value = 8
    notify = Mock(return_value=None)
    record = {"quantity": 100}
    result = store_quantity(record, repo, notify)
    assert result == {"id": 8, "quantity": 100}
    assert record == {"quantity": 100}
    repo.save.assert_called_once_with(100)
    notify.assert_called_once_with({"id": 8, "quantity": 100})


@pytest.mark.parametrize("record", [
    {}, {"quantity": None}, {"quantity": True}, {"quantity": "0"},
    {"quantity": -1}, {"quantity": 101}, [],
])
def test_rejection_has_no_dependency_calls(record):
    repo = create_autospec(MemoryRepository, instance=True, spec_set=True)
    notify = Mock(return_value=None)
    with pytest.raises(ValueError):
        store_quantity(record, repo, notify)
    repo.save.assert_not_called()
    notify.assert_not_called()


def test_timeout_is_propagated_without_notification():
    repo = create_autospec(MemoryRepository, instance=True, spec_set=True)
    repo.save.side_effect = TimeoutError("synthetic pre-write timeout")
    notify = Mock(return_value=None)
    with pytest.raises(TimeoutError, match="synthetic pre-write timeout"):
        store_quantity({"quantity": 0}, repo, notify)
    repo.save.assert_called_once_with(0)
    notify.assert_not_called()


def test_notification_failure_after_save():
    repo = MemoryRepository()
    notify = Mock(side_effect=RuntimeError("synthetic delivery failure"))
    with pytest.raises(RuntimeError, match="synthetic delivery failure"):
        store_quantity({"quantity": 7}, repo, notify)
    assert repo.rows == [(1, 7)]
    notify.assert_called_once_with({"id": 1, "quantity": 7})


def test_mutating_sender_cannot_change_returned_receipt():
    repo = MemoryRepository()

    def notify(receipt):
        receipt["quantity"] = 99

    result = store_quantity({"quantity": 0}, repo, notify)
    assert result == {"id": 1, "quantity": 0}
    assert repo.rows == [(1, 0)]


def test_two_saves_have_distinct_receipts():
    repo = MemoryRepository()
    calls = []
    first = store_quantity({"quantity": 0}, repo, calls.append)
    second = store_quantity({"quantity": 100}, repo, calls.append)
    assert first == {"id": 1, "quantity": 0}
    assert second == {"id": 2, "quantity": 100}
    assert repo.rows == [(1, 0), (2, 100)]
    assert calls == [first, second]


def test_fake_instances_do_not_share_state():
    a = MemoryRepository()
    b = MemoryRepository()
    assert a.save(3) == 1
    assert b.rows == []
    assert b.save(0) == 1
    assert a.rows == [(1, 3)]
    assert b.rows == [(1, 0)]
```

Run `python -m pytest -q test_receipt_unit.py`. Expected: 14 tests pass (seven distinct invalid-input cases plus seven other cases). Predict which dependency is invoked for each path. For U4, the mock records one `save(0)` attempt then raises. Since the application has no catch or retry loop, execution stops before constructing the receipt or calling `notify`. The mock is not proof that an actual database timeout occurred. U5 exercises a different path: the fake has already updated its state when notification raises. U6 checks the meaningful ownership rule, not an arbitrary object identity.

### 8.2 Real integration tests — do not mock the storage engine

<!-- lab-file: test_receipt_integration.py -->
```python
import sqlite3
from contextlib import closing
from unittest.mock import Mock

import pytest

from receipt_service import store_quantity
from repository import SQLiteRepository


@pytest.fixture
def database(tmp_path):
    return tmp_path / "receipts.sqlite3"


def read_rows(database):
    with closing(sqlite3.connect(database, autocommit=False)) as connection:
        return connection.execute(
            "SELECT id, quantity FROM receipts ORDER BY id"
        ).fetchall()


def test_real_storage_persists_exact_quantities(database):
    calls = []
    with closing(sqlite3.connect(database, autocommit=False)) as connection:
        repo = SQLiteRepository(connection)
        first = store_quantity({"quantity": 0}, repo, calls.append)
        second = store_quantity({"quantity": 100}, repo, calls.append)
    assert first == {"id": 1, "quantity": 0}
    assert second == {"id": 2, "quantity": 100}
    assert calls == [first, second]
    assert read_rows(database) == [(1, 0), (2, 100)]


def test_real_storage_is_unchanged_after_invalid_input(database):
    notify = Mock(return_value=None)
    with closing(sqlite3.connect(database, autocommit=False)) as connection:
        repo = SQLiteRepository(connection)
        with pytest.raises(ValueError):
            store_quantity({"quantity": -1}, repo, notify)
    assert read_rows(database) == []
    notify.assert_not_called()


def test_real_commit_remains_when_sender_raises(database):
    notify = Mock(side_effect=RuntimeError("synthetic delivery failure"))
    with closing(sqlite3.connect(database, autocommit=False)) as connection:
        repo = SQLiteRepository(connection)
        with pytest.raises(RuntimeError, match="synthetic delivery failure"):
            store_quantity({"quantity": 7}, repo, notify)
    assert read_rows(database) == [(1, 7)]
    notify.assert_called_once_with({"id": 1, "quantity": 7})
```

`tmp_path` supplies a distinct temporary directory per test. The `database` fixture returns a filename inside it, not a live database connection. The named test opens the connection, constructs the adapter and closes the connection explicitly via `closing`; `read_rows()` opens a fresh connection and closes it too. This verifies persistence across connection lifetime, rather than reading only uncommitted state from the same connection. It does not prove crash durability or reproduce a remote database. `pytest` may retain its temporary directories for debugging; use only synthetic data, and clean the disposable workspace after recording evidence. File 09 will teach temp paths, cleanup and environment restoration in depth.

Run `python -m pytest -q test_receipt_integration.py`; expected 3 tests pass. Notice that the actual SQL collaborator remains in the test while notification is controlled. This is an integration test of the storage boundary, not an E2E test of actual message delivery. The first case checks the concrete quantity values after reopening, which a mock call check could never establish. The third case verifies the documented partial-success contract; it is not a demonstration of automatic recovery or a recommendation to retry.

### 8.3 Baseline and evidence

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q test_receipt_integration.py test_receipt_unit.py test_patching.py test_mock_api.py test_roles.py
```

Expected baseline inventory: 5 role tests, 11 API tests, 7 patch tests, 14 unit/component tests, 3 integration tests = **40 tests**. Compare collected node IDs with the named files; no skipping, test deletion or loosened assertions. The alternate order checks these specific sequences only; it is not proof of all possible orders. If other tests are discovered, inspect the directory before trusting counts. Do not run on an unknown repository or unreviewed test plugins. To reproduce a minimal runner with third-party plugin autoload disabled, set `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` in a dedicated lab shell (POSIX: `export PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`; PowerShell: `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = "1"`) and run `python -m pytest -q -p no:cacheprovider --basetemp .pytest-lab-temp`. Ensure `.pytest-lab-temp` is a disposable child of your new lab root and contains no needed files; pytest can replace it. Do not use this as a way to bypass required project plugins. Check that `PYTEST_ADDOPTS`, `PYTEST_PLUGINS` and `PYTHONPATH` are not injecting unrelated configuration; use a dedicated clean shell rather than modifying your normal system-wide environment. Close the lab shell afterward. The built-in fixtures used here do not require third-party plugins.

### 8.4 Why this test design is stronger than an all-mock test

The `repo.save.assert_called_once_with(100)` assertion establishes a call contract. `assert result == ...` establishes the returned value. Neither alone establishes that SQLite wrote the quantity or that the result is persisted. Conversely, the integration test does not prove the rare timeout path unless that failure is specifically introduced. Use both scopes. If the real adapter changes, update the substitute only after validating the intended contract with an independent expected value. Do not revise the fake merely to agree with the changed implementation.

## 9. Controlled defect experiments and evidence-based correction

Perform these one at a time in the disposable workspace. Save copies of the original files or use a local Git branch from M08. Record the expected failure before each change; restore the baseline after each experiment. Never modify the official lesson source, previous lesson or personal database. All variants use tiny fixed inputs, run only local tests, and are deliberately wrong. Keep the original test expectations unchanged except for the explicitly identified temporary weak-test demonstrations. Do not retain the weakened tests as acceptance evidence.

### 9.1 P1 — wrong namespace: expected controlled failure

Change only `patch("consumer.fetch_rate", ...` in `test_correct_from_import_target` to `patch("provider.fetch_rate", ...`. Run the specific node:

```bash
python -m pytest -q test_patching.py::test_correct_from_import_target
```

Expected: one failure because `consumer.total(3)` returns 15 instead of 21; the original function was used. Hypothesis: lookup occurs in `consumer` rather than `provider`. Verify using the already passing direct-import and module-import demonstrations. Restore the correct target and rerun. This is a defect in the test setup, not in the business calculation. The correct oracle is still 21 for the stubbed scenario.

### 9.2 P2 — real adapter drift hidden by substitutes

In a disposable copy of `repository.py`, change the SQL parameter `(quantity,)` to `(max(0, quantity - 1),)`. Keep the method signature and returned ID unchanged. This simulates a real adapter that stores a subtly incorrect quantity without violating its database range constraint. The fake and mock still implement the original save behavior.

```bash
python -m pytest -q test_receipt_unit.py
python -m pytest -q test_receipt_integration.py
```

Expected: all 14 unit/component tests still pass; the persistence integration test fails because the second saved quantity is 99 rather than 100; the partial-success integration test fails because 7 becomes 6. Rejection still passes. A failure at the persisted-state assertion (not a constraint violation) distinguishes the hypothesized data defect. Restore the parameter to `(quantity,)`. The result illustrates semantic drift even when the signature remains compatible. Do not change expected 100 to 99 or teach the fake to store 99.

### 9.3 P3 — essential behavior replaced by mock (false assurance)

Create a separate temporary `test_weak_demo.py` (not part of the 40-test baseline):

<!-- lab-file: test_weak_demo.py -->
```python
from unittest.mock import Mock, patch

from receipt_service import store_quantity
from repository import MemoryRepository


def test_only_interaction_weak():
    repo = MemoryRepository()
    notify = Mock(return_value=None)
    store_quantity({"quantity": 0}, repo, notify)
    notify.assert_called_once_with({"id": 1, "quantity": 0})


def test_overmocked_transform_weak():
    repo = MemoryRepository()
    notify = Mock(return_value=None)
    with patch("receipt_service.transform_quantity", return_value={"quantity": 0}):
        actual = store_quantity({"quantity": 0}, repo, notify)
    assert actual == {"id": 1, "quantity": 0}
```

These are intentionally incomplete tests; they illustrate weaknesses, not recommendations. Run the file explicitly before introducing each variant. In `receipt_service.py`, temporarily change only `return receipt` to `return {"id": receipt_id, "quantity": 99}`. The interaction-only weak test still passes even though its result is wrong. The strong `test_zero_is_stored_in_fake` fails. Restore the service. Next, in `quantity_transform.py`, change only `if not 0 <= quantity <= 100:` to `if not 1 <= quantity <= 100:`. The overmocked transform test still passes even though the real domain rejects zero. The strong test fails with `ValueError`. Restore the real transform. In this situation replacing a pure helper removes essential behavior for the stated requirement. A narrowly scoped orchestration test could legitimately replace such a helper for a different requirement, provided separate real tests establish the helper's contract; the problem is misrepresenting that scope as end-to-end correctness.

```bash
python -m pytest -q test_weak_demo.py::test_only_interaction_weak
python -m pytest -q test_weak_demo.py::test_overmocked_transform_weak
python -m pytest -q test_receipt_unit.py::test_zero_is_stored_in_fake
```

Use the relevant weak/strong pair for each variant. After restoration, move the temporary weak-demo file out of the lab root or delete only that exact learner-created file after saving the evidence. It is not part of the accepted suite.

### 9.4 P4 — suppressed timeout and unintended notification

In a fresh copy of the service, replace `receipt_id = repository.save(quantity)` with:

```python
try:
    receipt_id = repository.save(quantity)
except TimeoutError:
    receipt_id = 1
```

This invented fallback reports a successful receipt even though storage raised. Run `python -m pytest -q test_receipt_unit.py::test_timeout_is_propagated_without_notification`. Expected: the test fails because `TimeoutError` was not raised to the caller. A subsequent investigation can confirm the unintended sender call by inspecting its history in a separate diagnostic test. Restore the original line. The timeout was a substitute condition, but the faulty error-handling decision was real application code.

### 9.5 P5 — call count versus result

Add a second identical `notify(receipt.copy())` call immediately after the first. Run `python -m pytest -q test_receipt_unit.py::test_zero_is_stored_in_fake`. Expected: correct result and fake row, followed by a failing one-call assertion. Remove the extra call. This shows why an interaction check can be essential when the count is a stated requirement. It does not imply that every private helper call needs to be counted.

### 9.6 P6 — mutable ownership regression

Change `notify(receipt.copy())` to `notify(receipt)` and run `python -m pytest -q test_receipt_unit.py::test_mutating_sender_cannot_change_returned_receipt`. Expected: the returned quantity becomes 99 instead of 0 and the outcome assertion detects it. Restore the copy. If the payload later contains lists or dictionaries, revisit the copy contract rather than assuming the shallow copy still isolates all state.

### 9.7 Completion evidence for G3

After all variants are restored, rerun the five baseline test files in both specified orders. Record the actual test count, return codes, expected vs actual failures and minimal changes. If using Git, compare the source and test diff with the baseline; verify that no relevant assertion was deleted or weakened. In particular, P2 must show the fake/mocked suite green and real integration red for the same variant, and P3 must show a deliberately weak test green and strong test red. These are selected negative controls, not a formal mutation score or proof that all defects are detectable. If an experiment fails in setup instead of at the intended contract, investigate before counting it as useful evidence.

## 10. Engineering reasoning, troubleshooting and trade-offs

### 10.1 Selection heuristic

Start with the requirement and ask whether the real dependency is cheap, repeatable and authorized. If yes, keep it. If no, choose the simplest replacement that makes the required condition controllable. Prefer a stub for a fixed response, a fake for meaningful state, a spy for observation, and a mock for important communication. If you cannot observe the intended behavior through the current seam, improve the interface rather than building a complicated chain of mocks. Add real integration evidence for meaningful boundary behavior. Consider the risk of a missed failure rather than enforcing a fixed proportion of mocked tests.

| Symptom | Investigation | Correction |
|---|---|---|
| Expected mock not called | Is the patched name where the SUT looks it up? Did the branch execute? | Reproduce using a harmless dependency; patch correct binding or inject. |
| `AttributeError` from a spec | Compare real interface and mock attribute | Correct spelling or interface; do not disable spec just to pass. |
| `TypeError` from autospec | Inspect required positional or keyword-only arguments | Correct caller; distinguish signature mismatch from semantic error. |
| Mock object appears in actual result | Missing concrete `return_value` | Supply independently justified concrete data. |
| `StopIteration` | Count consumed side-effect entries | Check contract; supply only intended sequence, not an infinite fallback. |
| Test passes in isolation but fails with suite | Shared fake, mock or patch leaked; state coupling | Fresh fixture per test; scope patch with context manager; rerun order. |
| All mocks green but integration fails | Substitute assumptions drifted; real adapter bug | Inspect actual persisted rows and contract; do not modify oracle to match bug. |
| `sqlite3.OperationalError` / lock | Check unique temporary path and connection cleanup | Never switch to personal DB; close connections, investigate real cause. |
| Strong test fails with unexpected exception | Verify test setup and actual traceback | Use a narrow exception assertion; do not catch broad Exception just to pass. |

### 10.2 Cost and resource reasoning

For the lab's bounded dictionary of two integer fields, validation and receipt construction take constant-sized work under the stated model; Python's dictionary access is normally average O(1). The in-memory fake appends one tuple per save, typically amortized O(1) append and O(n) stored rows after n saves. A call-recording mock similarly retains histories whose memory grows with calls and retained argument objects; comparisons and assertion histories may inspect multiple entries. It is not automatically O(1) in total suite cost. Actual SQLite writes include storage-engine, transaction and filesystem costs; do not equate them with list appends or infer a measured speedup. The lab stores at most two rows per case, uses no sleeps, only one simulated timeout per test, and avoids arbitrary large input. Real latency depends on hardware, database state and configuration.

For a hypothetical sequential test suite, 200 tests at 2 ms each plus 20 integration checks at 40 ms each yields 200 × 2 + 20 × 40 = 1,200 ms before setup/teardown and runner overhead. These are illustrative numbers, not measured benchmarks. Reducing every integration test to a 2 ms mock would reduce this hypothetical runtime but remove real storage evidence. Optimize only after measuring the actual cost and analyzing the lost signal. Profiling belongs to M18 and M21.

### 10.3 Safety and residual risk

- The lab uses only reviewed local code and synthetic records; doubles are not security isolation. A wrong patch can cause actual I/O if a real dependency is reachable. Never configure live endpoints or credentials for this lab.
- Keep paths within a private disposable workspace and use a fresh database per test. Parameter binding and explicit closure protect the exercised SQL path and resource lifetime but do not establish production authorization or filesystem security.
- Do not autospec untrusted objects or inspect arbitrary side-effectful descriptors; inspect harmless local interfaces. Never execute unknown AI-generated code or package-install commands without review.
- Mock call history can retain sensitive values and large objects. Use tiny synthetic payloads, avoid exporting raw call arguments, and do not paste private logs to an AI service. Delete only learner-created disposable files when finished; temporary directory deletion is not secure erasure.
- A simulated failure establishes behavior under the specified assumption. It cannot prove network availability, remote authentication, real API compatibility, latency, concurrent execution, transaction durability or recovery after a crash. Keep these residual risks explicit.

## 11. Applications across engineering disciplines

| Domain | Controlled dependency and useful test | Required complementary evidence |
|---|---|---|
| Software/backend | Repository timeout and notification invocation | Local real persistence and actual API contract |
| Data engineering | Stub a source response; test schema validation and reject path | Real CSV/JSON parsing and database write/read using synthetic fixtures |
| DevOps/SRE | Simulate bounded failure of a local deployment adapter | Authorized staging smoke test and actual operational logs |
| ML engineering | Inject a fixed predictor for orchestration tests; keep preprocessing real | Real local model inference and feature-schema checks; model quality evaluation is separate |
| MLOps | Fake artifact registry to test selection/rejection policy | Verified artifact provenance, real local serialization and environment compatibility |
| Generative AI | Stub LLM response or timeout, test structured output and error handling | Real authorized provider contract checks and independent model-output quality evaluation |
| Agent engineering | Mock a harmless tool interface and verify rejected tool arguments cause no call | Actual local tool integration, permissions and policy enforcement |
| AI infrastructure | Simulate a quota or allocation response to test scheduling decisions | Real controlled runtime, resource and performance observations |

A fake predictor that always returns `positive` cannot establish classifier accuracy. A mock LLM returning valid JSON cannot establish schema adherence of the provider. A mock billing API returning a price cannot establish actual token cost. The useful test scope is your handling of a known response. The distinction is essential for production AI engineering: model evaluation, data quality, service integration and safety are separate evidence layers.

**AI-assisted coding review:** before accepting generated tests, identify the SUT and every replaced collaborator. Ask whether the expected outcome was calculated independently; inspect any `patch` target and any broadened exceptions. Run the actual domain function and real local integration checks. Deliberately introduce a small incorrect return or duplicate interaction and demonstrate that the relevant test fails. Do not let the assistant delete tests, replace validation with mocks, reset call history before assertions, or invent successful CI results. Reimplement one test and explain the entire call sequence without AI. Read every diff, including dependency changes. A generated fake is another implementation to review, not a trusted source of requirements.

## 12. Independent exercises and mini-project

Do these without AI-generated solutions. Read each contract, write a test plan and hand-computed outputs, then implement. Hints are graduated, not complete solutions. Use the same Python/pytest environment and a fresh private subdirectory per exercise. Keep tasks tiny and synchronous; no real clients, tokens, network services or production databases. Run `python -m pytest --collect-only -q` and `python -m pytest -q` from each exercise root. Optional M08 lint/type checks may be used if already installed and configured; do not install additional packages just for these tasks. Record exact actual results, versions and changes. Stop if a dependency attempts unauthorized I/O or the process hangs; restore the known-good local state and investigate. Clean only exercise-owned paths after saving sanitized evidence.

### I1 — Controlled threshold lookup (beginner)

**Prerequisites:** functions, boundary checks, G1. **Purpose:** select a stub and a spy based on requirements. Implement `classify(score, lookup, report)` in `classifier.py`, tests in `test_classifier.py`. Accept exact integer scores in [0,100], excluding booleans. Lookup is called with `"review"` and returns a trusted integer threshold in [0,100]; return `"review"` when score is at least that threshold, otherwise `"accept"`. Report receives the returned label once for valid input. Invalid score raises `ValueError` before lookup or report. If lookup raises `TimeoutError`, propagate and do not report. No retry. Assume the lookup honors its valid-return contract; do not add unsupported type coercion.

| Input | Stub threshold | Expected |
|---|---:|---|
| 49 | 50 | accept |
| 50 | 50 | review |
| 0 | 0 | review |
| 100 | 100 | review |
| -1, 101, True, `"50"` | unused | ValueError, no calls |

**Tasks:** test boundary cases with real classification logic; use a callable stub for threshold and a spy or mock for reporting; simulate timeout. Introduce one disposable comparison defect and show the exact boundary case detects it. **Hints:** validate before dependency lookup; use literal expected labels; count only externally required calls. **Acceptance:** all listed scenarios exercised, one failure-before-fix and restored green, no shared state, explanation of why a stub threshold does not establish real provider behavior. Deliver code, test plan and red/green transcript. No full solution supplied.

### I2 — Patch a harmless legacy dependency (intermediate)

**Prerequisites:** imports and G2. **Purpose:** independently identify the lookup namespace. Create `rate_source.py` with a local `get_rate()` returning 4, and `billing.py` with a `from rate_source import get_rate` binding and a `cost(units)` function. Valid exact integer units 0–10; cost is units × rate; invalid input raises `ValueError` before lookup. Expected `cost(3)` is 12 normally and 18 with a stub rate of 6. Add `module_billing.py` using `import rate_source` with equivalent behavior. All collaborators are harmless local functions. No external effects or paid calls.

**Tasks:** demonstrate wrong-target behavior for already-imported modules; repair the patch using correct namespace; show that patch restores even if code raises; use autospec to detect an extra positional argument. Implement a separate refactored interface `cost_with_rate(units, get_rate)` using injection rather than patch, and verify equivalent observable behavior. Include zero, maximum and invalid inputs. **Hints:** imports bind names; `patch` temporarily changes an attribute; separate test setup failure from app defect. **Acceptance:** real 12, stubbed 18, restoration to 12, invalid no-call proof, at least one negative control with unchanged expected output. Deliver two short diagrams, tests and explanation of why injection may be preferable for new code.

### I3 — State verification versus interaction (intermediate)

**Prerequisites:** G3, dictionary/list ownership and exception contracts. **Purpose:** expose a collaborator whose signature matches but behavior differs. Build `counter_service.py` and `test_counter.py`. Define `record_count(value, repository)` accepting an exact integer 0–10; call `repository.save(value)` once and return its receipt identifier; invalid input raises `ValueError` before save. Implement a fresh list-backed fake and a small real local adapter using a temporary SQLite database (use G3's connection-ownership technique but write your own table and queries). Test save 0 and 10; query actual state after closing/reopening; test invalid -1 and a synthetic timeout.

**Tasks:** inject a disposable storage defect that writes 9 for input 10 but returns the correct ID. Prove an interaction-only test is insufficient; a state check must catch the defect. Restore original implementation. **Hints:** keep the fake honest; select independent literal expected rows; do not copy SQL logic into the test oracle. **Acceptance:** real and fake normal cases verified, rejection leaves state unchanged, timeout propagates, fake/mocked check green and real state check red under defect, restored suite green. Deliver evidence, resource cleanup record and a short residual-risk assessment.

### P1 — Feature Intake Delivery Boundary (independent integrated project)

**Context:** ML feature pipelines receive small records, normalize them, persist them and publish a local notification. You will practice designing boundaries, not train a model or build a distributed queue. **Prerequisites:** all preceding M09 lessons and G1–G3. **Technology:** Python 3.13, pytest 9.0.2, `unittest.mock`, SQLite, Git optional. **Suggested workspace:** `feature-intake-lab/` containing `feature.py`, `service.py`, `repository.py`, `test_unit.py`, `test_integration.py` and learner notes. These are local practice files, not curriculum additions. No complete implementation is supplied.

**Contract:** `submit(record, repository, publish)` accepts a dictionary containing `count`, an exact integer 0–50. Reject non-dictionary records and missing, negative, oversized, Boolean and text count values with `ValueError` before any dependency call. Extra keys may be ignored; input must not mutate. A valid result has `{"id": <positive integer>, "count": <original int>, "band": "low" or "high"}` with `low` for counts below 25, `high` for 25 or above. Repository `save(count, band)` returns a positive integer ID and stores both fields; local `publish(receipt)` must be called once after successful save. Give a separate dictionary to the publisher. On a known pre-save timeout, propagate and never publish. On publisher failure after successful save, propagate and preserve the row. No automatic retry, actual publication, remote I/O or rollback across the two effects. Design a real local repository with parameterized SQL and explicit connection cleanup. Use no more than ten records per test.

| Example count | Expected band | First receipt ID on fresh repository |
|---:|---|---:|
| 0 | low | 1 |
| 24 | low | 1 |
| 25 | high | 1 |
| 50 | high | 1 |
| 51 | rejected | no ID or row |

**Implementation sequence:** (1) draw dependency map, list assumptions and independent outputs; (2) implement pure classifier and its normal/boundary/rejection tests; (3) design explicit injection seam; (4) implement a fake and exercise caller behavior; (5) add autospecced repository mock to simulate timeout and check publisher absence; (6) implement real SQLite adapter and verify persisted fields after reopen; (7) test publisher failure and mutation of the supplied receipt; (8) deliberately introduce a real storage mismatch, compare isolated and integration evidence, restore; (9) rerun suite in another file order; (10) write a short decision record explaining which dependencies remain real and why.

**Acceptance:** A1 all listed normal/boundary values and at least five invalid variants covered with independent oracles; A2 invalid values produce neither storage nor publish calls; A3 one valid publication with correct payload and no mutation of caller data; A4 timeout and post-save failure differentiated; A5 real temporary SQLite checks demonstrate stored count and band; A6 one wrong-adapter variant detected by integration, one wrong-domain variant detected by a non-mocked test, and one duplicate publication detected; A7 restore original sources and tests, no unexplained skips, all baseline tests pass; A8 reproduce on the same recorded environment and explain a new case without AI; A9 no real credentials, network, unsafe writes, or test-state leaks in the exercised sequences. Deliver architecture sketch, contract, test plan, source, command transcript, red/green diff, dependency inventory, limitations and cleanup note. If SQLite is unavailable, record A5/A6 as blocked rather than replacing them with a mock. A clean test suite does not imply a deployable feature platform.

## 13. Knowledge assessment — answer without the lesson or AI

1. What exactly is the SUT and how does it differ from its collaborators?
2. Why might a real pure function be preferable to a test double?
3. Explain the five double roles with one original example each.
4. Can one `Mock` instance act as a stub and a spy? Under what circumstances?
5. What happens to call history if a mock raises a configured exception?
6. Distinguish `assert_called_with`, `assert_called_once_with` and `assert_any_call`.
7. Why can `assert mock.assert_called_once_with(...)` fail when the call was correct?
8. Explain `spec`, `spec_set` and autospec, including one limitation of each.
9. What happens when a finite iterable `side_effect` runs out?
10. Why does patching the definition module sometimes fail to affect a direct-import consumer?
11. What does restoration of a patch guarantee, and what does it not undo?
12. Why can a real storage defect survive an entirely mocked unit suite?
13. How would you check that a rejected record has no external side effects?
14. Explain the difference between a simulated pre-write timeout and a real ambiguous storage timeout. Should the caller automatically retry?
15. Given a service that calls a model, saves its result and sends a message, which tests would keep each collaborator real and which would substitute it? Justify using requirements, cost and residual risks.

For each answer, give a mechanism and a counterexample or limitation. Do not memorize the names alone. If unsure about an API, first predict behavior, then verify with a small local experiment and revise your explanation.

## 14. Mastery verification and evidence documentation

### 14.1 Evidence packet

| Field | Learner record |
|---|---|
| Environment | Python interpreter/version, pytest version, SQLite runtime, OS, dependency check result |
| Scope | SUT, actual dependencies, doubles, assumptions and synthetic data policy |
| Test plan | Requirement ID, input, independent oracle, test level and residual risk |
| Baseline | Exact command, collected IDs/count, exit status and actual output |
| Negative controls | Variant, hypothesis, expected failure, actual result, failure location |
| Restoration | Minimal diff, restored test results, order comparison |
| Integration | Actual persisted rows and connection cleanup evidence |
| Independent practice | I1–I3 and P1 deliverables, explanation and unseen variation |
| Limitations | Unverified environment, failure mode, contract or external integration |
| Disposition | PASS / NEEDS REWORK / BLOCKED; date and reviewer if available |

Expected results in this lesson are not your actual execution results. Record both separately. If a command is not run, label NOT RUN; if setup is unavailable, label BLOCKED. A red test is meaningful only when it fails for the intended reason. Do not change the expected output to match an implementation error. Avoid screenshots with credentials or private paths; preserve sanitized text and the relevant source diff.

### 14.2 Proposed lesson mastery gate

- Explain all five roles and pick the right one for at least six unseen cases; justify scope rather than memorize labels.
- Demonstrate G1 and G2, including wrong namespace and restoration after exception; explain structural versus semantic compatibility.
- Pass the 40-test guided baseline in the recorded environment; demonstrate P2 and P3 with actual red/green comparisons and restore the original suite. All other guided negative controls should match expectations or be investigated and documented.
- Complete I1–I3 and P1 acceptance requirements; independently implement a changed threshold or repository field with no AI assistance.
- Answer at least 12 of 15 assessment questions correctly and remediate all missed answers; critical questions on wrong patch targets, overmocking, failure contracts and real integration cannot be waived by a numeric score.
- Explain an unseen failure using test setup, call history and a minimal reproduction; do not modify or delete meaningful assertions to obtain green.

This is a proposed learning threshold, not an official certification or a claim of mastery. If any critical requirement is missing, revisit the relevant section and rerun. A learner who can use the syntax but cannot explain the actual test boundary has not yet mastered this lesson. Do not advance solely on a green run.

## 15. Summary and subsequent learning progression

A double controls a collaborator to make a real behavior testable. It cannot prove the behavior it replaces. Use an ordinary callable, small fake or mock deliberately. Configure concrete results and exceptions. A spec or autospec reduces some interface errors but cannot guarantee behavior. Patch the name that is looked up, use a narrow lifetime, and prefer explicit injection where feasible. Assert externally meaningful results and state plus required interactions. Use real local integration checks to catch adapter drift, and verify intentional defects without weakening tests.

This lesson completes the first SC03 topic. Next scheduled lesson: `09-temporary-files-monkeypatch-and-isolated-tests.md`, which expands temporary resource ownership, environment modifications, restoration and test independence. Later File 10 joins these skills to regression-first fixes and basic CI. M17 develops security; M18 expands retries, idempotency and partial-failure recovery; M20 develops contract and advanced test architecture. The module project will combine these skills on a faulty data transform. Do not treat this guided service as that project's solution.
