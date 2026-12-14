# 10 — Property-Based Testing with Hypothesis and Invariants

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC04-Fuzzing-Properties-and-Contract-Testing/`  
**Lesson:** 20.10 | **Category position:** 61/69 | **Module position:** 09/17  
**Level:** Intermediate Python quality engineering, from first principles to generated state traces.  
**Teaching baseline:** CPython 3.13, pytest 9.0.2, Hypothesis 6.165.2 (proposed reproducible teaching pin, not a claim of latest release).  
**Suggested effort:** 5–8 hours plus independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose a data-ingestion function replaces negative quantities with zero and preserves every other quantity. Your test for `[-5, 3]` passes. Does that establish the rule for an empty list, repeated zeroes, twenty elements, or the exact upper boundary? No. Instead of manually selecting every input, write down the rule that must remain true and have a test engine construct inputs to challenge it. This approach is property-based testing (PBT).

The goal is not to replace human reasoning with random input generation. The engineer supplies a correct specification, independent oracle, useful input domain, and bounded execution environment. The engine supplies exploration and, for Hypothesis, counterexample simplification. A useful failure becomes a permanent regression. This lesson applies these ideas to owned, synthetic, local Python functions, not production services or live AI endpoints.

### 1.1 Curriculum placement and readiness

| Prerequisite | Minimum readiness check | If not ready |
|---|---|---|
| M01.06/.09/.10; M04 | Define a precondition, postcondition and invariant for a pure function | Revisit contracts and loop reasoning |
| M09.02–04/.08/.09 | Write parametrized tests, narrow exception assertions and independent expected results | Repeat the boundary and fixture exercises |
| M08 | Create isolated environment, run pytest and record dependency versions | Review package setup |
| M14/M15 | Explain seeded randomness and two-byte encodings | Review `random`, bytes and integer conversions |
| M17.10; M18.04 | Explain resource limits and distinguish idempotency from determinism | Review safety and repeatable operations |
| M20.01/.02 | Explain why coverage and selected mutation kills do not establish correctness | Revisit test-effectiveness demonstrations |
| M20.03–07 | Explain fixture lifetime, deterministic output, test isolation and replay | Review earlier practical labs |
| M20.09 | Distinguish expected rejection from unexpected failure; reproduce exact input | Repeat the local parser exercise |

M20.11 owns shared contract-test architectures and deterministic fixture datasets. M20.08/.12 own comprehensive environment matrices and CI failure gates. Stage 2 DSA owns formal proofs and deeper algorithmic correctness. Advanced state-machine modelling, native coverage-guided fuzzing, distributed-system histories and ML evaluation frameworks are not mandatory here. Do not assume that a learner has passed preceding gates merely because files exist.

### 1.2 Learning objectives

After completing this lesson independently, you should be able to:

- Explain example-based, randomized, property-based and coverage-guided testing and their complementary roles.
- Derive postconditions, algebraic/metamorphic properties, round trips, idempotence and state invariants from written contracts.
- Select built-in Hypothesis strategies, combine them, constrain valid and invalid input domains, and construct dependent values with `@st.composite`.
- Use `@given`, `@example`, settings, test selection and reproducibility tools appropriately; interpret generated counterexamples and shrinking.
- Build a bounded suite with strong oracles, normal and failure checks, and fresh state for each generated input.
- Detect false confidence from tautologies, weak round trips, constant-valued functions, vacuous filters and shared state.
- Save exact failures, add durable regressions, restore corrected implementations, and defend remaining risk and reproducibility limitations.

**Learning path:** read §§2–4; derive properties before seeing the implementation; build the lab in §§5–8; deliberately reproduce selected defects in §9; investigate settings and operational limitations in §§10–12; apply the skills independently in §§13–16. Do not advance until you can explain the tests and their limits without AI.

## 2. First principles: requirements, properties and counterexamples

### 2.1 Vocabulary and mental model

A **requirement** states behavior that stakeholders or an interface specification demand. A **contract** makes the accepted domain, results, failures and side effects explicit. A **property** is an assertion about the behavior across a class of inputs or histories. A **test oracle** determines whether an observed result satisfies that assertion. A **strategy** describes a domain from which Hypothesis can construct examples. A **counterexample** is an input or history for which the claimed property does not hold. **Shrinking** simplifies a discovered failing example while retaining a failure, to make diagnosis easier. A **regression test** preserves a known required behavior or previously discovered counterexample.

An **invariant** is a condition that must hold at specified points throughout a computation or state transition. In a sequential capacity manager, `0 <= remaining <= limit` must hold after construction and each completed operation. A postcondition can instead describe a specific operation's effect: a successful reservation decreases remaining capacity by the requested number. An invariant need not hold at every intermediate machine instruction; define the observation boundary. Concurrency adds additional constraints on observable intermediate states and ordering; a sequential trace cannot establish thread safety.

For a function `f` on a domain `D`, a typical statement is:

```text
For every x in D:
    P(x, f(x)) is true.
```

A single observed counterexample refutes this statement if the oracle and domain are correct. A finite set of successful observations generally cannot prove it for all inputs. The proof obligation, test evidence, and validity of the specification are separate questions.

### 2.2 Comparison with earlier testing approaches

| Approach | Example selection | Main question | Example in this lesson |
|---|---|---|---|
| Example-based | Engineer chooses values | Does this specific case work? | `normalize([-100, 0, 100]) == [0, 0, 100]` |
| Ordinary randomized | Custom RNG and loop | What happens for sampled values? | Seeded integer lists with assertions |
| Property-based | Strategies and a property-testing engine | Can generated examples falsify a requirement? | Per-position preservation and idempotence |
| Coverage-guided fuzzing | Execution feedback influences input exploration | Can additional paths or failures be reached? | Conceptual comparison with M20.09; no native fuzzer here |
| Mutation testing | Deliberately change the implementation | Can the tests detect selected defects? | Incorrect normalization and byte order (§9) |
| Finite enumeration | Visit every element of a precisely defined finite domain | Does this property hold throughout that restricted set? | All 85 lists of length 0–3 over four integers |

These categories overlap: a random loop can check a property, and a fuzzer can use semantic assertions. Hypothesis is not merely uniform random sampling, and PBT is not defined by code-coverage guidance. Hypothesis's usual generated-test workflow aims to find and simplify counterexamples; do not claim that its generation automatically measures branch coverage or constitutes exhaustive verification. Retain conventional tests for known business outcomes and failures; use coverage to identify unexecuted code; use mutation experiments to evaluate assertion strength.

### 2.3 Why generated examples matter

A list of length 20 containing values from -100 to 100 has `201**20` possibilities. Even a million observations cannot exhaust that domain. Constraining input sizes makes each case cheap, not necessarily the complete domain small. An idealized uniformly random draw of one of 201 integers has probability `1/201` of choosing any specified integer. After 80 independent draws the chance of missing that integer is `(200/201)**80`, approximately 67.1%. This calculation is only for the stated sampling model; Hypothesis does not promise that distribution, independence or exactly 80 executions. A critical boundary should be explicitly tested rather than assigned a speculative detection probability.

A property may cover combinations that would be tedious to list manually. An action sequence can reveal a history-dependent defect that a single reserve or release call misses. Generated invalid values expose mismatches between type annotations and actual runtime validation. A short minimized counterexample may reduce hundreds of irrelevant details to a single quantity. These benefits depend on test design; the tool cannot decide what your business contract ought to be.

## 3. Engineering a meaningful property

### 3.1 Start with an independently justified specification

Before implementing or consulting generated code, write a table of allowed inputs, expected outputs, invalid cases and side effects. For this lesson, the quantity contract is:

| ID | Requirement |
|---|---|
| Q1 | Accept an ordinary Python list of at most 20 ordinary integers, each from -100 to 100 inclusive. Exclude `bool`, floats and integer subclasses in this deliberately strict toy API. |
| Q2 | Return a new list, same length and order. Replace each negative quantity with 0 and preserve each nonnegative value exactly, including 100. |
| Q3 | Never mutate the input; normalization may be applied twice without changing the resulting values. |
| Q4 | Total equals the sum of strictly positive input quantities; empty total is integer 0. A permutation or partition of valid values preserves the total under the specified algebraic relation. |
| Q5 | Reject invalid list shape, length, type or value with `ValueError`. No external side effect. |

A design decision: in a real ingestion pipeline negative quantities might represent refunds and must not be normalized to zero. This is a synthetic contract, not a recommendation for accounting or business semantics.

For `xs = [-4, 0, 7, 7]`, the correct normalized value is `[0, 0, 7, 7]` and total 14. The input stays `[-4, 0, 7, 7]`. Work this out independently. A test that calculates `expected = normalize(xs)` and then compares `normalize(xs)` to `expected` only checks agreement with itself; it can hide defects in both computations.

### 3.2 Property families and their limitations

| Family | Requirement-derived relationship | Why it is not sufficient by itself |
|---|---|---|
| Range / type | Every normalized value is an integer in [0,100] | All zeros also satisfy the range |
| Shape | Output length equals input length | Wrong values may preserve length |
| Preservation | Nonnegative positions unchanged; negatives become zero | Does not alone guarantee input not mutated or a fresh output |
| Idempotence | `f(f(x)) == f(x)` | Constant functions can satisfy it |
| Permutation invariance | `total(xs) == total(reversed(xs))` | A constant total of 0 satisfies it |
| Partition additivity | `total(xs) == total(xs[:k]) + total(xs[k:])` | Constant zero also satisfies it; define legal slices |
| Round trip | `decode(encode(n)) == n` | Encoder and decoder can share the same incorrect protocol |
| State conservation | Remaining slots + outstanding slots = limit | A rejected reservation that should succeed can still conserve capacity |
| Rejection | Invalid input raises the documented error | Broad exceptions may mask unrelated bugs |

**Metamorphic testing** applies a known transformation to an input and checks a relation between outputs. For example, reversing a list changes order but not its nonnegative sum. Do not demand commutativity of normalization itself: `[1, 2]` and `[2, 1]` must produce different ordered lists. Do not demand that every operation is idempotent: reserving one slot twice normally consumes two slots. If a production API supports idempotency keys, that is a separate state and identity contract (M18.04).

For valid lists `a` and `b` whose concatenation fits the 20-element limit, `total(a+b)=total(a)+total(b)` follows because each value contributes independently. In the lab we partition one already valid list, which guarantees both sublists and their concatenation satisfy the length constraint. The integer model has exact arithmetic; floating-point reduction order may change rounding. A floating-point contract needs an independently justified tolerance, explicit NaN/infinity rules and a bound on accumulated error, not automatic use of exact equality or an arbitrary tolerance.

### 3.3 Independent oracles and false positives

An independent reference can be a hand-calculated example, published wire specification, simpler model or well-understood alternative implementation. It need not use an entirely different programming language. It must not rely on the same unjustified behavioral assumption. The implementation uses `max(0,x)`; the oracle uses a per-position branch justified by Q2, plus exact type and length checks. Both rely on Python's integer comparison semantics. A defect in that shared assumption could remain undetected. For the binary codec, the specification requires exactly two unsigned big-endian bytes for 0–100. The independent expected representation is `bytes((0,n))` because the high byte is zero throughout the domain. A shared endian bug cannot satisfy this oracle for any positive accepted value.

When a property fails, investigate both the implementation and the property. A test demanding that sorting preserves the original order of unequal values would fail on correct sorting software; the oracle is wrong. A test applying an out-of-contract value to a valid-only property confuses domain selection and validation. Conversely, an implementation rejecting a valid value must not be excused by changing the strategy to exclude it.

### 3.4 State transition example

| Operation | Precondition | Effect | Rejection |
|---|---|---|---|
| Construct | limit exact int 0–10 | remaining = limit | `ValueError` for invalid limit |
| Reserve | count exact int 1–10 | if enough remaining, subtract count and return `True` | return `False` unchanged if insufficient |
| Release | count exact int 1–10 | if enough outstanding, add count and return `True` | return `False` unchanged if over-release |
| Invalid request | invalid count | no change | `ValueError` |

For limit 2: reserve 2 succeeds (remaining 0); reserve 1 fails (0); release 2 succeeds (2); release 1 fails (2). Track outstanding tokens in a separate test model rather than querying a private implementation variable and repeating its arithmetic. The conservation invariant follows at every completed transition. Validate return status as well as state: otherwise a system that rejects all operations could pass conservation. Build a new system and model per test example, including generated examples.

## 4. Hypothesis: execution model, strategies and settings

### 4.1 From decorator to failing input

```text
pytest collection -> @given wrapper -> strategy-generated values
                                      |
                                      v
                                 property body
                                  /        \
                              pass          fail
                               |            |
                       continue search    simplify/replay
                               |            |
                               +---- report + durable regression
```

`@given` wraps the test, arranging generated arguments before invoking its body multiple times. Keyword strategy arguments make the mapping explicit. pytest counts the wrapped function as a test item (unless additionally parametrized); internal examples are not each reported as distinct pytest items. The engine represents generated choices internally and can simplify those choices to produce smaller examples; it is not a guarantee of the globally smallest counterexample under every possible ordering. A failing explicit `@example` is replayed directly rather than shrunk. A health check or inconsistent failure needs its own diagnosis. Never build logic that depends on the sequence or number of generated calls.

### 4.2 Strategy vocabulary

The following expressions are strategy objects, not generated data. Use them with `@given` or draw them from a composite strategy; `.example()` is useful only for interactive exploration, not as a testing pattern.

| Strategy expression | Domain / bound | Example use |
|---|---|---|
| `st.integers(-100, 100)` | integers in inclusive interval | quantities |
| `st.booleans()` | True/False | flags, invalid integer inputs |
| `st.none()` | None | missing value |
| `st.sampled_from(('reserve','release'))` | one listed value | actions |
| `st.just('Q')` | fixed value | protocol marker |
| `st.text(alphabet='abc012', max_size=8)` | bounded strings | identifiers |
| `st.binary(max_size=4)` | bounded bytes | decoder inputs |
| `st.lists(st.integers(0,100), max_size=20)` | variable-length integer list | batches |
| `st.tuples(st.integers(0,10), st.booleans())` | fixed arity tuple | parameters |
| `st.dictionaries(st.text(alphabet='ab', min_size=1, max_size=3), st.integers(0,10), max_size=4)` | bounded key/value dictionary | metadata |
| `st.fixed_dictionaries({'qty': st.integers(0,100)})` | dictionary with specified keys | record schema |
| `st.one_of(st.none(), st.integers(0,10))` | union | optional values |
| `st.floats(min_value=-10, max_value=10, allow_nan=False, allow_infinity=False)` | finite bounded floats | numerical tests with separately defined tolerance |
| `st.integers(1, 10).map(lambda n: 2*n)` | even integers 2–20 | constructive constraint |

Do not use arbitrary `st.just(mutable_object)` for state that is modified by the test; it does not promise a new deep copy per draw. Build new objects or copy when appropriate. `st.builds` can construct objects from strategies, but the constructor may execute and must be local, bounded and safe. Avoid unbounded recursive data, huge strings, real accounts, private data, and actual outbound operations. A strategy's domain is distinct from its distribution: absence of a particular generated value in one run does not establish that it is impossible.

### 4.3 Preconditions and dependent generation

If `0 <= cut <= len(xs)`, choosing `cut` independently and discarding invalid values wastes exploration. In §8, `@st.composite` draws a bounded list, then draws the cut using that list's actual length. The decorated function becomes a strategy factory; call `split_cases()` to obtain a strategy, and `draw(...)` to obtain a value within its definition. The test receives a valid pair. Similarly, generate `limit` first, then `count` between 1 and that limit.

`.filter(predicate)` constrains a strategy by rejecting unsuitable values. `assume(condition)` rejects a generated test case; it is not a correctness assertion. They are useful for constraints that cannot conveniently be generated constructively. An example: for a reciprocal of a nonzero integer, `st.integers(-10,10).filter(lambda n: n != 0)` is reasonable; for a rare match in two independent large inputs, design a constructive generator instead. If a valid requirement says the system must accept a case, use an assertion to verify that; do not `assume` the implementation accepted it. Never use `assume` to discard a failing output or suppress a health check merely to make the suite green.

Test invalid partitions explicitly with separate strategies. Valid-only domains can verify arithmetic but cannot establish robust rejection behavior. For the decoder, arbitrary bytes will mostly be invalid; pair this with a structured valid-value codec strategy and explicit boundary examples.

### 4.4 Control and reproducibility settings

| Setting / tool | Purpose | Limitation |
|---|---|---|
| `settings(max_examples=80)` | Target generation budget | Not an exact invocation or wall-time limit; replay, discards, shrinking and small domains change counts |
| `deadline=200` | Flag slow test bodies using a millisecond deadline | Not a preemptive timeout or memory cap; timing can vary |
| `derandomize=True` | Stable generation under the same test, Python and Hypothesis version | Not a guarantee across code/version/environment changes |
| `database=None` | Disable persisted examples in the repeatable teaching profile | Loses useful automatic replay across runs |
| `@example(...)` | Permanent explicit input | Runs even when generation misses the input; does not shrink |
| `@seed(n)` | Repeat a chosen generation seed | May override derandomization; not a substitute for exact failure input |
| `@reproduce_failure(version, blob)` | Replay a diagnostic example when emitted by the tool | Opaque, version-sensitive and temporary |
| `print_blob=True` | Request reproduction information in failure output where applicable | Store only synthetic inputs and safe evidence |
| `phases` | Control explicit/reuse/generate/shrink etc. | Disabling important phases changes evidence; don't silently omit them |
| `stateful_step_count` | Limit steps in rule-based stateful testing | Separate from `max_examples`; still not a hard resource limit |

The main lab uses a deterministic, database-free profile. For exploratory local work, a separate profile can use `derandomize=False` and the normal local example database. It is useful for rapid replay, not a permanent regression register: test changes or version upgrades can invalidate its entries. Store reviewed exact counterexamples as conventional tests or explicit `@example`s. Record version, test identity, full input (synthetic only), settings and command. Do not commit a private `.hypothesis` database; manage its location, access and retention as test evidence. Detailed rules may vary by release, so consult documentation matching the pinned package and verify runtime behavior before accepting results.

## 5. Guided laboratory A — implement the synthetic domain

### 5.1 Workspace and environment

Use a new private directory `pbt-lab`, not an existing production checkout. The four files below are a complete miniature application and test suite; their names are local exercise artifacts, not changes to the curriculum tree. No external services, real credentials or package publishing are required.

```text
pbt-lab/
├── domain.py
├── checks.py
└── tests/
    ├── test_examples.py
    └── test_properties.py
```

Create a virtual environment using a reviewed Python 3.13 interpreter. In Bash:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install pytest==9.0.2 hypothesis==6.165.2
python --version
python -m pytest --version
python -c "import hypothesis; print(hypothesis.__version__)"
python -m pip check
```

In PowerShell (where the Python launcher is installed):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pytest==9.0.2 hypothesis==6.165.2
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -c "import hypothesis; print(hypothesis.__version__)"
.\.venv\Scripts\python.exe -m pip check
```

Use the explicit environment interpreter in all subsequent commands if not activated. These installation instructions require approved package sources and a compatible dependency set. The pins are not a complete transitive lockfile; record and review resolved versions and hashes under the course's package policy. Do not continue after a failed dependency check without investigation. Do not install into system Python, disable TLS checks, invent a replacement package, or bypass an organization's package policy. Use a clean environment and only approved pytest plugins. The Hypothesis pytest integration normally registers when the package is installed; `python -m pytest --trace-config` helps inspect active plugins (M20.03). No custom plugin is needed. See §7.3 for the fallback if Hypothesis cannot be obtained.

### 5.2 Implement the contracts before writing the properties

**File: `domain.py`**

```python
"""Bounded, synthetic quantity and capacity rules."""

MAX_ITEMS = 20
MAX_QUANTITY = 100


def normalize(values: list[int]) -> list[int]:
    if type(values) is not list or len(values) > MAX_ITEMS:
        raise ValueError("invalid list")
    if any(type(x) is not int or not -100 <= x <= 100 for x in values):
        raise ValueError("invalid quantity")
    return [max(0, x) for x in values]


def total(values: list[int]) -> int:
    return sum(normalize(values))


def encode_count(value: int) -> bytes:
    if type(value) is not int or not 0 <= value <= 100:
        raise ValueError("invalid count")
    return value.to_bytes(2, "big")


def decode_count(raw: bytes) -> int:
    if type(raw) is not bytes or len(raw) != 2:
        raise ValueError("invalid encoding")
    value = int.from_bytes(raw, "big")
    if value > MAX_QUANTITY:
        raise ValueError("invalid count")
    return value


class Capacity:
    """Sequential, in-memory model; not thread safe."""

    def __init__(self, limit: int):
        if type(limit) is not int or not 0 <= limit <= 10:
            raise ValueError("invalid capacity")
        self._limit = limit
        self._remaining = limit

    @property
    def remaining(self) -> int:
        return self._remaining

    def reserve(self, count: int) -> bool:
        self._validate(count)
        if count > self._remaining:
            return False
        self._remaining -= count
        return True

    def release(self, count: int) -> bool:
        self._validate(count)
        if count > self._limit - self._remaining:
            return False
        self._remaining += count
        return True

    @staticmethod
    def _validate(count: int) -> None:
        if type(count) is not int or not 1 <= count <= 10:
            raise ValueError("invalid request")
```

### 5.3 Walk through the implementation

1. The list/type and length checks execute before iterating the bounded values. Short-circuit evaluation prevents `len` being called on a wrong outer type. The per-element test rejects `bool` even though `bool` subclasses `int` in Python. The choice of exact types is a contract, not a universal API requirement. The annotations do not validate at runtime.
2. Normalization constructs a new list and uses `max(0,x)` per position. `total` calls the normalized sequence and uses integer `sum`. No global mutable state or I/O exists. With the length bound 20, maximum total is 2,000; no floating-point error is involved.
3. `encode_count(100)` creates `b'\x00\x64'` because decimal 100 is hexadecimal 64. `decode_count(b'\x01\x00')` first obtains integer 256, then rejects the out-of-range value. A two-byte length check alone cannot guarantee valid data. The input type is strictly `bytes`, not a mutable bytearray.
4. The capacity constructor establishes the invariant. `reserve` validates the count, then checks available capacity before mutating state. `release` checks outstanding reservations (`limit - remaining`) before restoring slots. Failure returns `False` without mutation for valid-but-infeasible requests; invalid requests raise `ValueError`. The class is intentionally sequential. The private `_remaining` is not the test contract; the public property is.

**Resource analysis:** for a valid list of length `n`, normalization uses O(n) time and O(n) additional output memory, and the total has the same asymptotic bounds. Validation and mapping each traverse the list. Byte encoding/decoding is O(1) in this two-byte domain. Each valid state operation is O(1) for bounded integers; the class stores constant state. Python integer costs depend on bit length in general, but our domain fixes it. These are algorithmic estimates, not measured benchmark results. Validation of a too-long list rejects before iterating its elements, but the caller may already have allocated that list; this is not a general memory-allocation defense at an external ingestion boundary.

**Predict before running:** write down outputs for `[]`, `[-1,0,100]`, `[True]`, `encode_count(1)`, `decode_count(b'\x00\x65')`, and the four-operation capacity trace in §3.4. Explain why no resource or network fixture is required.

## 6. Guided laboratory B — write the independent oracles

### 6.1 Share behavior checks, not generated results

Use ordinary test helper functions so both conventional and generated tests can exercise the same assertions. Keep helper code in the test context; assertions are verification, not runtime validation. Do not run with `python -O` or `PYTHONOPTIMIZE` enabled: assertions in an imported helper may be stripped (pytest's assertion rewriting does not automatically protect every non-test module).

**File: `checks.py`**

```python
"""Independent checks shared by finite and generated tests."""
import pytest

from domain import Capacity, decode_count, encode_count, normalize, total


def check_normalize(xs: list[int]) -> None:
    before = xs.copy()
    result = normalize(xs)
    assert type(result) is list and result is not xs
    assert len(result) == len(before)
    assert all(type(x) is int and 0 <= x <= 100 for x in result)
    for source, actual in zip(before, result, strict=True):
        if source < 0:
            assert actual == 0
        else:
            assert actual == source
    assert xs == before
    saved = result.copy()
    assert normalize(result) == saved
    assert result == saved
    assert xs == before


def check_total(xs: list[int]) -> None:
    before = xs.copy()
    expected = sum(x for x in before if x > 0)
    actual = total(xs)
    reversed_total = total(xs[::-1])
    assert type(actual) is int and actual == expected
    assert type(reversed_total) is int and reversed_total == expected
    assert xs == before


def check_split(xs: list[int], cut: int) -> None:
    assert 0 <= cut <= len(xs)
    assert total(xs) == total(xs[:cut]) + total(xs[cut:])


def check_codec(value: int) -> None:
    raw = encode_count(value)
    assert type(raw) is bytes
    assert raw == bytes((0, value))  # specification: unsigned big-endian, 0..100
    decoded = decode_count(bytes((0, value)))
    assert type(decoded) is int and decoded == value
    assert decode_count(raw) == value
    assert encode_count(decoded) == raw


def check_trace(limit: int, actions: list[tuple[str, int]]) -> None:
    system = Capacity(limit)
    outstanding: list[None] = []  # one token per reserved slot; independent model
    assert type(system.remaining) is int and system.remaining == limit
    for action, count in actions:
        before = system.remaining
        if action == "reserve":
            allowed = len(outstanding) + count <= limit
            actual = system.reserve(count)
            if allowed:
                outstanding.extend([None] * count)
        elif action == "release":
            allowed = count <= len(outstanding)
            actual = system.release(count)
            if allowed:
                del outstanding[-count:]
        else:
            raise ValueError("unknown action in test")
        assert actual is allowed
        assert type(system.remaining) is int
        assert 0 <= system.remaining <= limit
        assert system.remaining + len(outstanding) == limit
        if not allowed:
            assert system.remaining == before


def check_decode_contract(raw: bytes) -> None:
    if len(raw) == 2 and raw[0] == 0 and raw[1] <= 100:
        result = decode_count(raw)
        assert type(result) is int and result == raw[1]
    else:
        with pytest.raises(ValueError):
            decode_count(raw)


def check_bad_element(value: object) -> None:
    xs = [0, value, 100]
    before = xs.copy()
    with pytest.raises(ValueError):
        normalize(xs)
    with pytest.raises(ValueError):
        total(xs)
    assert xs == before


def check_reserve_release(limit: int, count: int) -> None:
    cap = Capacity(limit)
    assert cap.reserve(count) is True
    assert cap.remaining == limit - count
    assert cap.release(count) is True
    assert cap.remaining == limit
```

### 6.2 Walkthrough of the check design

- `check_normalize` saves a pre-call copy. Comparing the exact output elements against the saved source is the essential semantic check. `zip(..., strict=True)` pairs corresponding positions and refuses mismatched lengths; the earlier length assertion gives an immediate diagnostic. The check also verifies distinct output identity and nonmutation. Copying the first result before re-normalizing prevents an in-place mutation from satisfying equality simply by comparing a mutated object to itself.
- `check_total` computes expected output from strictly positive input elements, not from the implementation's `normalize`. Capturing the actual return once avoids checking type on one call and value on another. Reverse order is a second related input. `check_split` tests the partition law; it is intentionally weaker than an independent expected-value test and is used alongside it.
- `check_codec` derives the exact two-byte representation from the stated specification. It tests both directions using independently constructed inputs as well as the round trip. The direct check catches the shared byte-order error even if the encoder and decoder agree. `check_decode_contract` determines whether arbitrary bytes should be accepted using their two individual byte values. Do not derive that decision from calling `decode_count` itself.
- `check_bad_element` chooses an invalid value within an otherwise valid list. It checks precise expected error type family and input preservation. If the contract needs exact exception class rather than subclasses, inspect `pytest.raises`'s exception info and assert `type(exc.value) is ValueError`. The helpers use `pytest.raises(ValueError)` with a narrow operation inside each context.
- `check_trace` maintains a token list for outstanding reservations; it is a reference representation distinct from remaining-capacity arithmetic. `actual is allowed` requires the correct boolean result, not just truthiness. For every operation the public state must satisfy both range and conservation. For rejected operations the public state must remain unchanged. This only proves the checked observations for the given trace, not absence of other hidden effects. `check_reserve_release` independently checks a valid inverse operation; the capacity must not be released twice if only one reservation occurred.

### 6.3 Dry-run a state trace

For initial limit 3, process `[("reserve",2),("release",1),("reserve",3),("release",2)]`:

| Step | Model outstanding | Expected status | Expected remaining | Reason |
|---|---:|---|---:|---|
| Initial | 0 | — | 3 | All slots available |
| Reserve 2 | 2 | True | 1 | Sufficient capacity |
| Release 1 | 1 | True | 2 | One token restored |
| Reserve 3 | 1 | False | 2 | Would exceed capacity |
| Release 2 | 1 | False | 2 | Only one token outstanding |

After every step, outstanding + remaining = 3. Verify that rejected operations preserve the previous state. A failure may occur only after a specific history; check after each operation, not merely the final state, because a later operation could undo an earlier defect. The model is initialized inside the helper, so each generated trace starts from a clean state.

### 6.4 Why helper assertions are not a complete proof

The oracle and implementation share Python's basic comparison and integer operations. The token model intentionally abstracts away identity of reservations. A real scheduler may require a unique reservation ID, owner, expiration and authorization. Then conservation would not prevent releasing someone else's reservation. The current contract has only counts. Do not infer tenant isolation, concurrency safety, persistence or exactly-once behavior from these tests.

## 7. Guided laboratory C — example tests and restricted finite exploration

### 7.1 Implement the baseline suite

Start with explicit cases that have clear expected results. Then enumerate a restricted finite domain. This is useful even when the external property-testing library is unavailable. It is a separate verification method and must be labeled as such.

**File: `tests/test_examples.py`**

```python
from itertools import product

import pytest

from checks import (check_bad_element, check_codec, check_decode_contract,
                    check_normalize, check_reserve_release, check_split,
                    check_total, check_trace)
from domain import Capacity, decode_count, encode_count, normalize, total


@pytest.mark.parametrize("xs, expected", [([], []), ([-100, 0, 100], [0, 0, 100]), ([1], [1]), ([100] * 20, [100] * 20)])
def test_normalize_examples(xs, expected):
    assert normalize(xs) == expected
    check_normalize(xs)
    check_total(xs)


@pytest.mark.parametrize("xs", [(1,), [True], [1.0], [-101], [101], [0] * 21, None])
def test_invalid_quantity(xs):
    with pytest.raises(ValueError):
        normalize(xs)
    with pytest.raises(ValueError):
        total(xs)


@pytest.mark.parametrize("value", [-1, 101, True, 1.0, None])
def test_invalid_encode(value):
    with pytest.raises(ValueError):
        encode_count(value)


@pytest.mark.parametrize("raw", [b"", b"\x01", b"\x00\x65", b"\x01\x00", b"\x00\x00\x00", bytearray(b"\x00\x01")])
def test_invalid_decode(raw):
    with pytest.raises(ValueError):
        decode_count(raw)


@pytest.mark.parametrize("limit", [-1, 11, True, 1.0])
def test_invalid_capacity(limit):
    with pytest.raises(ValueError):
        Capacity(limit)


@pytest.mark.parametrize("count", [0, -1, 11, True, 1.0])
def test_invalid_request_preserves_state(count):
    cap = Capacity(2)
    assert cap.reserve(1) is True
    with pytest.raises(ValueError):
        cap.reserve(count)
    with pytest.raises(ValueError):
        cap.release(count)
    assert cap.remaining == 1


def test_full_capacity_and_rejected_release():
    check_trace(2, [("reserve", 2), ("reserve", 1), ("release", 2), ("release", 1)])


def test_finite_quantity_domain():
    alphabet = (-1, 0, 1, 100)
    for length in range(4):
        for items in product(alphabet, repeat=length):
            xs = list(items)
            check_normalize(xs)
            check_total(xs)
            for cut in range(length + 1):
                check_split(xs, cut)


def test_finite_codec_domain():
    for value in range(101):
        check_codec(value)


def test_finite_trace_domain():
    alphabet = [(action, count) for action in ("reserve", "release") for count in (1, 2)]
    for limit in range(3):
        for length in range(4):
            for actions in product(alphabet, repeat=length):
                check_trace(limit, list(actions))


def test_finite_decode_domain():
    for first, second in product((0, 1, 255), (0, 1, 99, 100, 101, 255)):
        check_decode_contract(bytes((first, second)))
    for raw in (b"", b"x", b"xyz", b"abcd"):
        check_decode_contract(raw)


def test_finite_bad_elements():
    for value in (True, False, None, -200, -101, 101, 200, "", "7"):
        check_bad_element(value)


def test_finite_reserve_release():
    for limit in range(1, 11):
        for count in range(1, limit + 1):
            check_reserve_release(limit, count)


def test_regression_positive_quantity_preserved():
    assert normalize([1]) == [1]


def test_regression_external_wire_format():
    assert encode_count(1) == b"\x00\x01"
    assert decode_count(b"\x00\x01") == 1


def test_regression_release_without_reservation():
    cap = Capacity(0)
    assert cap.release(1) is False
    assert cap.remaining == 0
```

### 7.2 Derive the finite-domain counts

| Test loop | Domain | Number of complete input cases when the loop finishes |
|---|---|---:|
| Quantity lists | lengths 0–3; each position one of -1, 0, 1, 100 | 1 + 4 + 16 + 64 = 85 |
| Partition cuts | every cut 0–length for each of those lists | 1 + 8 + 48 + 256 = 313 |
| Codec values | integer 0 through 100 | 101 |
| Capacity traces | initial 0,1,2; length 0–3; four possible actions | 3 × 85 = 255 |
| Arbitrary byte contracts | 3 first-byte choices × 6 second-byte choices, plus 4 wrong lengths | 22 |
| Invalid list elements | nine selected values | 9 |
| Feasible reserve/release pairs | limit 1–10; count 1–limit | 1+2+...+10 = 55 |

The quantity loop executes the two helper checks for each of 85 lists, then 313 split checks. The numbers in the table are domain counts, not pytest item counts or total function calls. For example, a trace can contain several operations. The total possible traces in the finite loop are 255, including three empty traces. The transition count is `3*(4 + 2*16 + 3*64) = 684`. A failing assertion exits that test loop early, so a failed run does not establish that every case was visited. Code may be run more than once during experiments.

The entire example file has 41 pytest items: 31 parametrized examples across the first six tests, one explicit capacity trace, six finite enumeration tests, and three named regressions retained after the defect experiments. This does not mean 41 unique domain values. The codec loop covers every valid integer count, but not every invalid object or bytes value. The list loop does not cover arbitrary valid lists up to length 20; Hypothesis broadens the explored domain. The trace loop covers only short sequences and small limits/counts; no concurrent schedules are represented.

### 7.3 Run and interpret the baseline

Run from the lab root with the chosen interpreter:

```bash
python -m pytest --collect-only -q tests/test_examples.py
python -m pytest -q tests/test_examples.py
```

Expected on the correct implementation: 41 collected and 41 passing items. Compare actual output and exit code; do not assert success if the environment cannot collect tests. To isolate a problem, use the exact node ID, e.g. `python -m pytest -q tests/test_examples.py::test_finite_codec_domain`.

If Hypothesis cannot be installed, run only this explicitly named file and record a **finite-domain fallback**. Do not call it a Hypothesis run. The full suite must still report a missing dependency rather than silently skip generated tests. Do not use `pytest.importorskip` to hide a required tool. Until the generated suite, counterexample and replay exercises are actually run, the Hypothesis-specific mastery checks remain incomplete. This fallback is useful evidence for the property bodies, not the integration with the generator or shrinking engine.

## 8. Guided laboratory D — construct the generated suite with Hypothesis

### 8.1 Implementation

**File: `tests/test_properties.py`**

```python
"""Requires Hypothesis. Missing dependency must fail collection."""
from hypothesis import example, given, settings, strategies as st

from checks import (check_bad_element, check_codec, check_decode_contract,
                    check_normalize, check_reserve_release, check_split,
                    check_total, check_trace)

bounded = settings(max_examples=80, deadline=200, derandomize=True, database=None)
quantities = st.lists(st.integers(-100, 100), max_size=20)


@bounded
@given(xs=quantities)
@example(xs=[-100, 0, 100])
@example(xs=[100] * 20)
def test_normalization_properties(xs):
    check_normalize(xs)


@bounded
@given(xs=quantities)
def test_total_properties(xs):
    check_total(xs)


@st.composite
def split_cases(draw):
    xs = draw(quantities)
    cut = draw(st.integers(0, len(xs)))
    return xs, cut


@bounded
@given(case=split_cases())
def test_partition_additivity(case):
    xs, cut = case
    check_split(xs, cut)


@bounded
@given(value=st.integers(0, 100))
@example(value=100)
def test_codec_properties(value):
    check_codec(value)


@bounded
@given(raw=st.binary(max_size=4))
def test_decode_contract(raw):
    check_decode_contract(raw)


invalid_quantity = st.one_of(st.booleans(), st.none(), st.integers(-200, -101), st.integers(101, 200), st.text(max_size=5))


@bounded
@given(value=invalid_quantity)
def test_bad_element_rejected(value):
    check_bad_element(value)


operations = st.lists(st.tuples(st.sampled_from(("reserve", "release")), st.integers(1, 10)), max_size=20)


@bounded
@given(limit=st.integers(0, 10), actions=operations)
@example(limit=1, actions=[("reserve", 1), ("reserve", 1), ("release", 1)])
def test_capacity_trace(limit, actions):
    check_trace(limit, actions)


@st.composite
def allowed_reservation(draw):
    limit = draw(st.integers(1, 10))
    count = draw(st.integers(1, limit))
    return limit, count


@bounded
@given(case=allowed_reservation())
def test_reserve_then_release(case):
    limit, count = case
    check_reserve_release(limit, count)
```

### 8.2 Step-by-step interpretation

The object named `bounded` is a `settings` instance used as a decorator. `quantities` is a strategy for bounded lists of bounded integers. `@given(xs=quantities)` supplies the test argument; `@example` supplies mandatory hand-selected edge cases. The body calls exactly the same independently justified checks that you already ran in the finite suite. This separates input exploration from the correctness oracle and allows verification without duplicating expected behavior.

The `split_cases` composite strategy chooses a list, then a legal cut. Because the second strategy uses the length of the first drawn value, the generated pair is valid by construction. There is no rejection loop. When the list is empty, only cut zero is legal. Hypothesis may simplify both choices when a counterexample is found. The `allowed_reservation` composite similarly chooses a positive limit then a feasible reservation count. A zero limit is deliberately excluded from that valid inverse-operation property, but it remains included in the separate trace strategy, and invalid request cases are verified separately.

`test_decode_contract` combines all byte lengths up to four with an independent acceptance rule. Most possible values are rejected. The valid-value codec property and explicit upper boundary ensure positive behavior is checked even if the arbitrary byte generator happens to find few valid byte strings. `invalid_quantity` is a union of invalid types and out-of-range numbers. `test_bad_element_rejected` verifies rejection without polluting the other tests. Test names describe requirements rather than framework internals.

The trace generator produces at most 20 operations; each operation is either reserve or release with count 1–10. Each example constructs its own capacity manager and reference model. It includes valid-but-infeasible operations, which are valuable tests. Do not restrict every trace to only successful operations: you would miss the rejection behavior. The explicit trace makes the repeated reserve failure at limit one a permanent edge case. This is **sequence-based stateful verification**, not concurrent testing and not an implementation of Hypothesis's `RuleBasedStateMachine` API. For deeper dynamic transitions, Hypothesis provides rules, preconditions, bundles and invariants in its stateful module. Understand the simpler sequence model first; no such advanced API is required for this lesson.

### 8.3 Run the generated suite

```bash
python -m pytest --collect-only -q tests/test_properties.py
python -m pytest -q tests/test_properties.py
python -m pytest -q --hypothesis-show-statistics tests/test_properties.py
python -m pytest -q
```

The statistics option depends on the registered Hypothesis pytest integration. If the option is not recognized, inspect plugin registration and version; do not interpret that command as a test result. Expected for the correct implementation in a compatible environment: eight generated test items and 49 total items (41 + 8). These are expected counts, not evidence of actual generated execution. A generated item's outcome summarizes many internal examples. Use statistics to distinguish valid/invalid examples where reported, not to claim complete coverage. The maximum number of generated examples is not the exact number of assertions, runs or unique inputs.

**Required learner experiment:** with the package installed, run a single item and inspect the statistics. Record the test ID, interpreter and Hypothesis version, configuration, collected items, actual exit status and counts. Repeat the same test in the same controlled environment and compare outcomes. Explain any different timing without assuming test input changes. If installation or execution is blocked, preserve the error and do not fabricate counterexamples or statistics.

### 8.4 Resource and fixture policy

Every generated object is small: list length at most 20, integers within a documented small range, binary strings at most four bytes, invalid strings at most five characters, and trace length at most 20. No test touches an external service, performs a real transaction, sleeps, creates threads, or accesses personal files. Test helpers use fresh local state. `max_examples=80` is a search setting; `deadline=200` is a diagnostic, not a guarantee against hangs. Run the whole suite under an external bounded job as described in §11.2 if required by the environment.

Function-scoped pytest fixtures are created for a pytest item, not automatically for each Hypothesis-generated example. Sharing a mutable list, open file or database in such a fixture can contaminate subsequent draws and shrinking. Hypothesis can warn or fail on some fixture usage. Prefer creating the resource inside the generated test body using a context manager or a fresh factory; use explicit cleanup. Immutable session configuration can be shared if it really is immutable. Avoid blanket health-check suppression. For expensive integration resources, reduce the property scope or create a well-defined isolated reset operation with evidence; consider example-based integration tests instead of thousands of resource allocations.

## 9. Guided laboratory E — failure shrinking, reproduction and correction

### 9.1 Distinguish observed counterexample from a hypothetical shrunk example

Perform these experiments only on a disposable copy of the lab, never on the approved source tree. Start with the 41 example items green and, where Hypothesis is installed, also the generated suite green. Save the original `domain.py`, for example in a Git commit or a separate private copy. Keep the checks unchanged. Introduce one deliberate source defect at a time. Run the exact targeted test, inspect why it fails, restore the source and rerun. A nonzero exit caused by a missing dependency is not evidence of a defect being detected.

**Experiment A — weak normalization property.** Replace only the final return of `normalize` with `return [0 for x in values]`. Predict: all output values are legal, length is unchanged and applying normalization again yields the same list. But positive values are lost. On `[1]` the correct result is `[1]`, while the mutant returns `[0]`. The finite loop will detect the first such failing list in its declared enumeration order. The generated suite may find and simplify a counterexample, but do not promise that the final failing input is `[1]`; record what the engine actually reports.

```bash
python -m pytest -q tests/test_examples.py::test_finite_quantity_domain
python -m pytest -q tests/test_properties.py::test_normalization_properties
```

In a disposable Python REPL with the defective code, the following weak check is expected to succeed:

```python
from domain import normalize
xs = [1]
ys = normalize(xs)
assert len(ys) == len(xs)
assert all(0 <= y <= 100 for y in ys)
assert normalize(ys) == ys
```

This is an intentional negative control, not a replacement test suite. Explain why each predicate is true despite violating Q2. Restore the correct implementation and keep the strong preservation assertion. To ensure a generated shrinking demonstration, add a temporary *separate* test with `@given(xs=quantities)` and the same `check_normalize(xs)` body but no `@example`. Use `@settings(max_examples=80, deadline=200, database=None, derandomize=True)` and import the existing `quantities` strategy if placed in the same file. With the defective implementation, the existing explicit examples may fail immediately without generated shrinking; the separate test lets generation search for its own example. After the experiment remove only the temporary demonstration test (not the required checks), then restore source. If the engine does not discover a generated failure, report that honestly and use a narrower independently justified strategy of nonempty positive lists for this demonstration. The production property must still cover negatives and zero.

**Experiment B — two wrong components agree.** Change both `"big"` strings in `encode_count` and `decode_count` to `"little"`. The two-byte protocol now encodes 1 as `0100` rather than `0001`. The round trip still yields 1. Run:

```bash
python -m pytest -q tests/test_examples.py::test_finite_codec_domain
python -m pytest -q tests/test_properties.py::test_codec_properties
```

The independent wire oracle should reject the encoder on any positive value. A separately specified decoder input also exposes the shared error. Restore both byte-order strings. This is why protocol tests need stable external examples, not only self-consistency.

**Experiment C — invalid state transition.** In `Capacity.release`, replace `if count > self._limit - self._remaining:` with `if False:`; do not change anything else. The initial limit-zero state has no outstanding reservation. Release 1 must return False and leave zero; the defective method returns True and makes remaining 1. Run:

```bash
python -m pytest -q tests/test_examples.py::test_finite_trace_domain
python -m pytest -q tests/test_properties.py::test_capacity_trace
```

The reference model rejects the operation and the exact return status fails before the later range assertion. A generated history may be different, but every failing trace must be checked against the same contract. Restore the original release guard. Do not fix this by removing invalid actions from the generator: rejection is part of the required behavior.

### 9.2 How shrinking works and what it does not guarantee

Imagine a failing generated list `[-8, 0, 24, 6]` against the zero-normalizer defect. A simplification can remove irrelevant elements or reduce integer values. `[]` would not fail; a list containing one positive value still fails. One possible simplified example is `[1]`. This is an illustrative reduction path, not a claim about actual internal search order or a measured run. The engine works on its generation choices and preserves failure while trying simpler candidates; dependent strategies may need to redraw values together. Sometimes a smaller input changes the error class or uncovers a second failure; read the resulting traceback, do not assume all failures have one root cause.

A minimal failing example under one search order is not necessarily globally minimal. A failing explicit example is not automatically shrunk. A flaky property may not reproduce the failure at all, causing diagnostic errors. Fix nondeterminism instead of turning off replay. A large counterexample may be necessary for a size-dependent bug; a shrinker cannot make an actual necessary length smaller without losing the failure.

### 9.3 Durable replay workflow

1. Record the exact synthetic value or action sequence from the failing report, the test ID, failure type and violated contract ID, version, configuration and source revision. Preserve the original report before modifying the implementation.
2. Replay the input as an ordinary explicit regression. For the zero-normalizer, `assert normalize([1]) == [1]` is a concrete behavioral requirement. For the endian defect, `assert encode_count(1) == b'\x00\x01'`. For the state defect, construct `Capacity(0)` and assert `release(1) is False` and `remaining == 0`. Confirm each fails against its corresponding defect for the intended reason. The final example file contains all three named regressions from these experiments, even though the finite checks also cover these cases. For a newly discovered case, retain a separately identifiable regression.
3. If the generated report emitted a `@reproduce_failure` decorator, use the exact version/blob in a private diagnostic copy with `@given` and matching strategies; do not invent a blob. If a seed was emitted, record it and optionally use `@seed` for diagnostic reruns, recognizing version and strategy dependence. Prefer explicit input for long-term correctness. Do not commit a seed alone as a regression.
4. Make the focused correction, rerun the exact regression, then the finite and generated suites. Review the diff and test inventory. No skipped, deselected or weakened required test may silently count as passing.
5. Record limitations: a corrected known counterexample and successful sampled exploration are not a proof of universal behavior.

### 9.4 Evidence available for this laboratory

The verified finite enumeration produced the following actual counterexamples in disposable copies. The weak-oracle experiments were also executed. Actual Hypothesis execution and shrink output were not available in the authoring environment; these must be obtained by the learner in a suitable environment.

| Defect | First failing finite input | Weak check result | Strong check result |
|---|---|---|---|
| All-zero normalization | `[1]` | Range, length and idempotency passed | Preservation failed |
| Both byte orders changed | `1` | Round trip passed; encoded hex `0100` | Exact wire bytes failed |
| Release guard removed | limit 0; `[('release',1)]` | Not exercised | Model status assertion failed |

The corrected finite suite passed all 41 items after the experiments. This establishes sensitivity to these selected modifications only. It is not automated mutation-tool execution or evidence of generated search or shrinking. The expected generated commands in this section must still be run.

## 10. Reproducible test architecture and troubleshooting

### 10.1 Test independence and oracle separation

Structure a project into domain rules, I/O adapters, examples, generated tests and separate integration checks. Keep bounded generation code close to the domain contract; when multiple tests share a strategy, centralize only if it clarifies the contract. A generic catch-all strategy with all Python objects often wastes exploration and obscures the domain. Avoid importing private implementation functions just to compute expected results. Test through stable public boundaries, then supplement with narrow unit tests as needed. M20.03 owns plugin and fixture extension; a custom plugin is rarely necessary here.

For a data pipeline, generate synthetic rows, validate a pure transformation, compare counts and independently calculated totals, then test actual file or database adapters separately with small fixed fixtures. A property test that opens a network connection for every input may be expensive, flaky and unsafe. Dependency injection lets you replace the external operation with a bounded fake while retaining tests of actual integration semantics at the appropriate boundary. A fake's behavior must itself be checked; it does not establish compatibility with real services.

### 10.2 Diagnostic decision table

| Observation | Likely investigation | Appropriate response |
|---|---|---|
| No tests collected | Filename, path, imports, test naming and configuration | Inspect `--collect-only`, resolve error; don't call absence green |
| `ModuleNotFoundError: hypothesis` | Wrong interpreter or missing dependency | Record package and interpreter; use explicit finite fallback, then provision reviewed dependency |
| Unexpected test parameter treated as fixture | Missing/wrong `@given` keyword or decorator | Check strategy mapping and function signature; inspect collection |
| Invalid argument to strategy | Contradictory bounds or bad combination | Fix strategy domain; do not change the business contract |
| Too many rejected examples | Excessive `assume`/filter use | Generate satisfying structure directly with composite or mapped strategy |
| Function-scoped fixture health check | Shared fixture across generated calls | Create/clean resource per example; do not blanket-suppress |
| Deadline exceeded | Slow test or machine contention | Reproduce, measure, reduce scope or set a justified deadline; keep outer timeout |
| Inconsistent/flaky replay | Time, global state, external dependency or unseeded behavior | Isolate inputs, dependencies and state, rerun exact case |
| Simple counterexample with surprising result | Wrong contract, bug or weak assumption | Hand-compute expected result and inspect implementation; correct root cause |
| Generated suite passes but a mutant survives | Oracle too weak or domain missed defect | Add independently justified property or explicit example; don't count survival as correctness |
| Large shrunk example | Complex required shape or dependent strategy | Identify essential failure condition, preserve exact case and simplify carefully |
| Reproduction blob fails after upgrade | Version/strategy incompatibility | Replay explicit value; retain old version only in authorized reproduction environment |
| Tests pass locally but fail in CI | Runtime, plugin, dependencies, configuration or resource differences | Compare lock, versions and actual reports; use matrix (M20.08) |

Use the M09 evidence-driven workflow: reproduce, formulate a hypothesis, inspect the smallest relevant case, alter one variable, verify against the original failure and document residual risks. Do not retry until the desired result appears. Capture standard output and failure reports only in approved locations; data values in error messages may need redaction before sharing.

### 10.3 Reproducibility profiles and CI policy

A deterministic profile is useful for repeatable pull-request checks. The example database is intentionally disabled in the lab. A longer exploratory job can use a separate explicitly documented non-deterministic profile and database, then promote discovered inputs to reviewed regressions. Do not equate a repeated deterministic profile with fresh exploration. The exact generated inputs can change after a Hypothesis release, Python version, test source or strategy update. A reproducible environment should record source revision, tool versions, transitive lock, test settings, random seed if relevant, actual counterexample and exact command.

When choosing a profile, define what counts as a required check. For example, require all fixed regressions and the bounded generated suite on each pull request; run expanded exploration periodically, with a separate time budget and visible failures. Do not enforce `max_examples` as a promise of exactly that number of executions. A pytest count of eight generated tests says nothing by itself about domain coverage. A test suite with all property tests skipped has not met this requirement. CI gating and reports belong to M20.12; this lesson introduces evidence and policy, not a hosted CI pipeline.

## 11. Engineering trade-offs, resources and residual risk

### 11.1 Cost model

If there are P properties and each uses an approximate budget E of generated examples, a rough planning model is P × E × cost per example plus generation, replay, shrinking and setup overhead. The eight lab properties with budget 80 have a nominal 640-example generation budget, not a guaranteed number of calls. A capacity trace of length t has O(t) time under the bounded capacity model; the reference list stores at most 10 outstanding tokens. With unbounded capacities, extending a token list would cost space proportional to the number of outstanding tokens, not constant. An assertion on the final state alone may be cheaper but misses transient contract failures; checking each transition is worthwhile for small traces. The list normalization check uses copies and two normalizations, each linear in length. The split relation adds slices of total size n. The finite enumeration has exponential growth in max length and alphabet size; it is intentionally tiny.

Increasing `max_examples` can discover more cases but increases compute costs and does not repair a weak oracle. Shrinking may consume additional calls after a failure. Use bounded strategies first, focus high-risk properties and avoid slow or non-deterministic I/O per draw. Benchmark separately from correctness testing; do not claim performance gains without measurements. Use M21 for profiling depth.

### 11.2 Safety and operational resource controls

The lab uses only small, known local Python functions. Domain caps and test search settings are defense-in-depth, not a security sandbox. If running the full suite in Linux and GNU Coreutils `timeout` is installed, use a private local test job with an outer duration bound, for example:

```bash
timeout --kill-after=5s 60s python -m pytest -q
```

This is an illustrative environment-specific supervisor command, not verified descendant-tree containment or a strict aggregate memory limit. Inspect nonzero status and timeout diagnostics; an interrupted run does not pass. For a stronger CPU, memory, disk, output and process-count cap, use an approved OS/container/job supervisor with configured limits and no network or credentials as appropriate. Avoid unbounded subprocess output; use a bounded local log or job system. Windows/macOS do not necessarily provide GNU `timeout`; use a supported supervisor rather than assuming command compatibility. M20.06 discusses direct-child limitations. No resource-exhaustion payloads are needed. The 60-second wall and 5-second grace are teaching policy suggestions, not universal defaults. Do not run against unknown or unauthorized targets.

A deadline measures the duration of a completed test invocation; it does not forcibly interrupt a stuck program. A max example count is not a CPU or memory limit. Bound the size of generated inputs, loop iterations and state trace lengths independently; use process/job limits for a hang or memory pressure. For large or adversarial programs, use stronger approved isolation and specialist review. No such production containment is implemented by this lab.

### 11.3 Security, privacy and test artifacts

Generated test data should be synthetic; do not sample real customer records, API keys, user messages, proprietary model training data or credentials. Failure tracebacks, Hypothesis databases, diagnostic blobs, JUnit reports and logs may store actual inputs or derived values. Sanitize before sharing, enforce access controls and retention, and do not upload opaque artifacts if their contents are sensitive. Avoid unreviewed plugins; a plugin executes Python inside the test process and can change collection or results. Keep dependency sources and transitive packages approved. Do not turn off validation or TLS to obtain a tool. A property suite verifies selected contracts, not complete cybersecurity or production readiness.

### 11.4 Common mistakes and corrections

- **Mirroring production:** `assert f(x) == f(x)` checks almost nothing useful. Use a contract-derived independent oracle.
- **Only weak properties:** a constant zero can satisfy range, idempotence, commutativity and partition additivity. Add direct expected results and preservation checks.
- **Two wrong functions agree:** test exact format as well as round trips.
- **Vacuous test:** a property checking only nonempty lists but using an assumption that rejects almost all inputs may pass with insufficient useful data or trigger a health check. Generate nonempty lists when required and test empty separately.
- **Overconstrained inputs:** excluding maximum count because the implementation fails there hides a defect. Keep a reviewed boundary and explicit regression.
- **Invalid equality:** bool is an int subclass, and `True == 1`; check exact types if required. NaN is not equal to itself, and floating-point sums have rounding effects.
- **Mutating examples:** mutation affects later assertions and shrinking; copy before calling and check state. Avoid state outside the test body.
- **Using deadline as a kill switch:** supervise the complete job separately.
- **Confusing repeated tests with proofs:** describe the domain, scope, oracle and limitations. Only the explicitly enumerated restricted domains are exhausted by the finite suite.
- **Suppressing useful diagnostics:** a health check, XFAIL, skip or timeout needs an explanation; keep required test execution visible.

## 12. Real-world engineering applications

| Discipline | Example property | Independent reference and boundary |
|---|---|---|
| Software/backend | Pagination results preserve unique items and prescribed ordering under a stable dataset | Reference list and explicit last-page cases; concurrent database changes require separate contract |
| Data engineering | Partitioned integer aggregation equals aggregation of the combined valid records | Hand-calculated fixtures and independent reference reducer; nullable values, rounding and schema evolution explicit |
| DevOps / SRE | Config parsing and canonical formatting preserve meaning; retries stay within declared attempt budget | Known config contract and fake clock; real orchestration integration separate |
| ML engineering | Feature preprocessing preserves row count and label alignment; finite outputs where specified | Independent row IDs, expected feature schema and numerical tolerances; no claim of model quality from passing shapes |
| MLOps | Artifact metadata round trip follows published schema; registry changes preserve version/identity rules | Independently reviewed manifests and deterministic local fixtures; no real registry writes per generated example |
| GenAI / LLM engineering | Request budget never exceeds policy; required response schema rejects malformed outputs | Synthetic local payload and trusted token-count reference when available; not a test of actual model factuality |
| AI agents | Tool-argument validation rejects unknown action; failed reservation does not produce side effects | Fake tool boundary and separate authorization oracle; no real tools or irreversible actions |
| AI infrastructure | A scheduler's sequential reservations conserve configured capacity | Model of outstanding slots and explicit rejection history; concurrency and multi-tenant isolation need their own tests |

Avoid requiring an inherently probabilistic model to return byte-identical natural-language text across calls. Verify deterministic parts of the system (schema, policy, accounting, transformations) with these methods; stochastic model quality needs separately defined evaluations and statistical evidence. Do not assume an invariant on generated samples proves a model is safe, fair, truthful or secure. Choose properties from product requirements and risk analysis, not because they are easy to implement.

## 13. Independent practical programming exercises

Work without AI for the first implementation, test and diagnosis attempt. Derive requirements and expected outcomes before coding. Record each failed attempt honestly. Use a separate authorized synthetic workspace. The following exercises specify contracts but intentionally do not supply completed implementations.

### Exercise 1 — stable deduplication (foundation)

Implement `unique_ids(ids)` for ordinary lists of at most 20 exact integers from 0 to 10. Return a new list preserving the first occurrence of each ID and original relative order, with no input mutation. Reject invalid data with ValueError. Derive uniqueness, membership preservation, first-occurrence order, idempotence and length bounds. A function returning an empty list satisfies uniqueness and idempotence; demonstrate a negative control and catch it. Use example cases `[2,1,2,0] -> [2,1,0]`, empty, singleton and duplicates. Add a bounded generated list strategy and a separate invalid-type strategy. Use a simple independent oracle (e.g. identify indexes of first occurrences using the original list). Acceptance: exact expected example, original input preserved, order and membership verified, selected dropped-item mutant detected, exact counterexample recorded, full suite restored green.

### Exercise 2 — two-field protocol (intermediate)

Define `encode_pair(a,b)` and `decode_pair(raw)` for two exact integer fields 0–15 each, encoded as two bytes in field order, one byte per field. Invalid type, value or length raises ValueError. Derive field ordering, exact bytes, round trip in both directions and rejection. Construct a composite or tuple strategy, include repeated equal and unequal fields and boundary 15. Independently enumerate all 16² valid pairs. Introduce a reversible swap in both functions and show that round trip can pass while exact bytes fail. Acceptance: 256 valid-pair checks in restricted enumeration, invalid cases checked, exact example replay, generated run evidence and explicit note of untested invalid domain. Do not use untrusted serialized objects.

### Exercise 3 — bounded batch aggregation (intermediate/advanced)

Implement `merge_counts(records)` where records are ordinary tuples `(id,count)` with IDs 0–5 and counts 0–100; at most 20 records. Define whether missing IDs are omitted (for this exercise: omitted) and require count totals per ID, preserving valid zero-valued entries. Input immutable or unchanged, reject invalid records atomically. Write properties for permutation invariance, total conservation, per-key independent totals and partition merging. Build a composite strategy that generates a list and valid partition. A dictionary equality alone may miss type issues or extra keys, so check exact keys and value types. Example `[(1,0),(2,3),(2,4)] -> {1:0,2:7}`. Acceptance: explicit zero and duplicate tests, generated checks, selected wrong-key or dropped-zero defect detected, no test weakened; document O(n) expected aggregation with hash-based lookup assumptions. No external storage.

### Exercise 4 — sequential reservation history (advanced within scope)

Extend a separate capacity manager with opaque synthetic integer reservation IDs 0–9. Define reserve semantics: an unused ID with valid positive count and sufficient capacity is accepted; duplicate IDs are rejected without state changes. Release by ID succeeds once and restores exactly the original count; unknown ID rejected. Invalid input raises ValueError. At most ten live reservations and 20 actions. Maintain independent reference dictionary of outstanding counts; check conservation, key uniqueness, exact status and no-change rejection after every action. Generate traces with a bounded list of operation tuples; optionally use composite to bias towards existing IDs without excluding unknown IDs. Include duplicate reserve, duplicate release, exact capacity and zero-limit examples. Acceptance: model agreement throughout trace, evidence of a selected duplicate-accounting defect, shrunk input if actually observed, durable regression, cleanup and explanation of why this does not test concurrency or tenant authorization. Advanced rule-based state machines may be explored after completing the mandatory sequence-based version.

## 14. Project integration and evidence documentation

The Module 20 project `01-regression-property-and-failure-test-suite.md` should reuse the property design workflow, not necessarily this exact toy implementation. Choose one pure deterministic component with a written domain contract and at least one failure path. Combine examples, generated properties and deterministic failure tests. Map evidence to acceptance IDs, distinguish genuine rejections from unexpected exceptions, and retain exact regressions for discovered failures. M20.11 will extend this to shared implementation contracts and deterministic fixture data. Do not preempt those file-specific requirements.

Stage-level transfer: the reusable validation library benefits from shape/type/range properties; the data-quality pipeline from conservation and normalization properties; the risk-review engine from exact threshold and deterministic decisions; the concurrent API collector from sequential accounting models plus separate concurrent tests; the production Python application from independently checked state transitions and failure recovery. Use the existing shared standards where available. The following is a lesson-specific evidence worksheet, not an assertion that the official template has been approved or reproduced.

| Evidence field | Learner record |
|---|---|
| Requirement ID and statement | |
| Valid and invalid input domain; excluded cases and rationale | |
| Oracle rationale independent of implementation | |
| Source revision and tool/interpreter/dependency versions | |
| Strategy, settings, seed/database policy, resource limits | |
| Expected command and actual command, exit status, collection | |
| Example test results; generated results separately | |
| Exact failure input, failure signature, minimized input if observed | |
| Red regression evidence, focused diff, green reruns | |
| Observed negative controls and their limits | |
| Security and privacy review of saved artifacts | |
| Untested domains, compatibility gaps, remediation owner and status | |

Keep synthetic inputs and reports in a private workspace; avoid copying entire environments or secrets into evidence. A digest or source revision helps identify exact artifacts but does not prove quality. Mark missing tool execution as blocked. Distinguish evidence generated by the author from your own independent mastery evidence.

## 15. AI-assisted coding verification

An AI assistant can suggest strategies and properties, but it may derive the oracle from the same incorrect code, overfilter examples, omit boundary values, suppress health checks, fake outputs, or present a green test run that never collected the generated tests. Do not accept such changes on trust.

Independent review procedure:

1. Write the contract and hand-computed examples before requesting suggestions.
2. Read every generated test and articulate which defect it can detect. Challenge a purported invariant with a constant function and a plausible correlated bug.
3. Confirm the input domain covers expected valid, invalid, empty, duplicate and boundary cases. Review `assume`, `.filter`, skip/XFAIL marks and test selection. Do not accept any removal of negative cases without a justified contract change.
4. Check exact test inventory, installed dependency versions, real outputs and status. A missing Hypothesis import must not count as generated verification. Do not let an AI rewrite expected values to match unexpected implementation results.
5. Run one selected defect in a separate copy and confirm the intended assertion fails. Restore source and rerun. Preserve the original test identity and assertions.
6. Solve a changed requirement without AI: adjust the upper bound to 50 in a *separate* variant, revise independent wire spec and tests, predict consequences, and justify each change. Then request AI review only after your own attempt; accept corrections based on evidence, not confidence.

Do not provide actual customer data or secrets to AI. Treat AI-generated dependency names and commands as untrusted until verified. Never fabricate a Hypothesis shrinking report from an illustrative example. A test assistant cannot replace responsibility for the correctness of your oracle.

## 16. Knowledge assessment and mastery verification

### 16.1 Answer independently before checking the reasoning key

1. What is a property, and how does it differ from an example test?
2. Why does one valid counterexample disprove a property claim but many passing cases generally not prove it?
3. Distinguish property-based testing from coverage-guided fuzzing and mutation testing.
4. What is the difference between an invariant and a postcondition? Give a capacity example.
5. Explain why idempotence alone is insufficient for normalization.
6. Give a counterexample to using only `decode(encode(x)) == x` as a protocol test.
7. What is the exact domain and expected output for `normalize([-100,0,100])`?
8. Why check exact integer type instead of relying on equality with 1?
9. What does `@given(xs=st.lists(st.integers(0,100),max_size=20))` supply? Does it promise uniform sampling?
10. Explain how a composite strategy ensures a valid split index without excessive filtering.
11. How do `assume`, `.filter`, and `assert` differ?
12. Why is an explicit `@example` useful even when strategies can generate that input?
13. What does shrinking attempt, and why should you not promise a globally minimal failure?
14. What can invalidate stored example-database entries or seed-based replay? What is the durable alternative?
15. Why is `max_examples=80` not a strict execution-count cap?
16. Why is `deadline=200` not a hard hang timeout?
17. How can a function-scoped fixture cause state contamination in a generated test?
18. Derive the 85 finite list inputs and 255 trace inputs in this lab.
19. If a sequential conservation test passes, what concurrency and authorization questions remain?
20. A report says 41 example/finite tests passed but Hypothesis could not import. What claims are justified and what mastery requirement is still open?

### 16.2 Reasoning key (use after attempting)

1. Example selects one specific case; property states a rule for a domain and can be challenged by many examples. 2. A valid counterexample refutes a universal statement; sampling leaves cases unseen unless the full relevant domain is exhausted or a proof is supplied. 3. PBT uses properties and generated examples; coverage-guided fuzzing uses execution feedback to explore inputs; mutation testing changes implementation to challenge test effectiveness. 4. A postcondition describes an operation's result; an invariant holds at defined observation points, e.g. remaining plus outstanding equals limit. 5. Returning all zeros is idempotent but violates positive-value preservation. 6. Both encoder and decoder use little-endian although protocol requires big-endian; round trip passes but external bytes differ. 7. Exact integer list up to length 20 with each element -100..100; result `[0,0,100]`, fresh and no mutation. 8. `True == 1` even though the types differ. 9. A generated list argument with bounded values and size; no uniformity guarantee. 10. Draw list first, then integer 0..length inclusive. 11. `assume` discards a test case; `.filter` rejects candidates within a strategy; `assert` checks correctness and fails on violation. 12. A known risk is exercised regardless of generated choices; explicit examples don't shrink. 13. Simplify a discovered failure under the engine's search; no global-minimality proof. 14. Source, strategy, interpreter, tool version and database format can change; retain actual values and regression assertions. 15. Discards, replay, shrinking, explicit inputs and finite domains affect actual calls. 16. It diagnoses slow executions but cannot preempt a hang; use outer supervision. 17. Fixture lifetime is per pytest item, not per generated draw; build/reset within each example. 18. Sum `4**k` for k=0..3 = 85; multiply by three initial limits = 255. 19. Concurrent interleavings, atomicity, identities, authorization, duplicate processing and hidden effects are untested. 20. Finite evidence supports the specified domains and selected regressions; actual Hypothesis generation, shrinking, integration and replay remain blocked.

### 16.3 Mastery gates

| Gate | Required independent evidence | Remediation if not met |
|---|---|---|
| G1 — concepts | Explain property, oracle, invariant, fuzzing distinction and limitations; at least 16/20 correct assessment answers with all safety/validity misconceptions corrected | Revisit §§2–4 and explain counterexamples |
| G2 — specification | Write a new contract and independent oracle before implementation | Redesign from requirements; avoid copying implementation |
| G3 — example and finite tests | Run baseline, derive counts, show actual collection and successful results | Revisit §§5–7 and fix reproducibility |
| G4 — Hypothesis integration | Install reviewed dependency, collect eight generated items, run them successfully and record statistics/settings | Mark BLOCKED if tool unavailable; do not substitute finite results |
| G5 — discovery and shrinking | Reproduce a generated (not explicit-only) failure, capture actual reported example, explain whether simplification occurred | Use narrower justified strategy, preserve real evidence; no fabricated output |
| G6 — durable regression | Replay exact input; demonstrate intended red assertion then focused correction and full green rerun | Diagnose root cause and check test integrity |
| G7 — independent project | Complete exercises 1–4 with meaningful oracles and evidence, explain resource and privacy constraints | Practice changed requirement and review with mentor |
| G8 — independent defence | Explain each property, test boundary, observed failure and residual risk without AI; independently adapt a new requirement | Redo a no-AI variation and fresh review |

The 16/20 threshold and exercises are lesson-specific learning recommendations, not an official shared-policy substitute. G4 and G5 cannot be passed solely with finite enumeration. No gate is passed by reading the file or copying code. Record PASS, NEEDS REWORK or BLOCKED with actual evidence. The lesson author cannot assert learner completion.

## 17. Summary and subsequent progression

Property-based testing is an evidence-driven way to challenge requirement-derived properties with generated inputs. Hypothesis supplies strategies, generated examples and failure simplification, but it cannot decide what correct behavior means. Strong tests combine independent semantic expectations, structural properties, boundary examples, rejection checks and state invariants. Finite enumeration can exhaust a small declared domain; it is distinct from actual Hypothesis execution. A round trip can conceal correlated errors and idempotence can conceal constant functions. Do not confuse successful samples with proof, a configured deadline with a hard timeout, or a passing sequential trace with thread safety. Preserve exact counterexamples and meaningful regressions, isolate state, bound workload and keep missing verification visible.

**Next lesson:** `11-contract-tests-and-deterministic-fixture-data.md` — apply written requirements to multiple implementations and stable shared fixture data. Carry forward the contract/oracle separation and replay evidence. Do not advance learner status until the mandatory generated testing and independent exercises have been verified.
