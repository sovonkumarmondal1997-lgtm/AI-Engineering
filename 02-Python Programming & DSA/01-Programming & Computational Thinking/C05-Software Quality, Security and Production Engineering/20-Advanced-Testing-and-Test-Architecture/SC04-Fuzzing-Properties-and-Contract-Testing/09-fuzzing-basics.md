# 09 — Fuzzing Basics

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC04-Fuzzing-Properties-and-Contract-Testing/`  
**Lesson:** 20.09 | **Category position:** 60/69 | **Module position:** 08/17  
**Level:** Intermediate Python verification, from first principles to a bounded defensive fuzz campaign.  
**Teaching baseline:** CPython 3.13, pytest 9.0.2; Linux for the supervised practical work.  
**Suggested effort:** 5–8 hours including independent work, plus remediation if needed.

## 1. Purpose, prerequisites and learning outcomes

Imagine a batch program that accepts short quantity records from a file. The developer tests valid examples such as `Q:12` and `Q:0`. A missing value or a non-ASCII byte may instead cause an unexpected exception, a silently incorrect result, or excessive processing. The possible inputs are much larger than the handful we can write manually. Fuzz testing helps us systematically explore that space using automatically generated variations.

A professional engineer does not simply send random input to everything. The engineer chooses an authorized target, defines what correct behavior means, limits the work, records failures in a reproducible form, and uses the findings to improve both the software and the permanent regression suite. The goal here is robustness and correctness of owned local Python functions, not discovering or exploiting vulnerabilities in other systems.

This is the first lesson of SC04. M20.01 introduced coverage; M20.02 tested the ability of tests to detect selected source changes; M20.03–05 established trustworthy and isolated test suites; M20.06 introduced process verification and timeouts; M20.07 introduced local random generators and reproducibility. Here we vary *data* fed to a stable program. The next lesson, M20.10, teaches formal properties and Hypothesis. M20.11 owns contract-test architecture and deterministic fixture management. M17 owns trust boundaries; comprehensive native-code fuzzing and security-testing infrastructure belong to subsequent specialized disciplines.

### 1.1 Readiness diagnostic

| Prior knowledge | Required skill | Check before starting |
|---|---|---|
| M04, M06 | Functions, contracts, exceptions | Explain why a documented rejection differs from a programming exception. |
| M09.03/.04/.08/.09 | Independent test oracle, boundary cases, exception contracts, isolation | Write an acceptance test and a narrow rejection test; identify a wrong result that does not raise. |
| M14, M15 | Byte sequences, encodings, parsing, local randomness | Explain why `b"12"` is two bytes and why byte `0xff` is not an ASCII digit. |
| M17.10 | Resource budgets and input validation | Explain why limiting the number of inputs does not limit the cost of a single input. |
| M20.01/.02 | Execution coverage vs test effectiveness | Explain the difference between a data mutation and a code mutation. |
| M20.06/.07 | Child processes, exit codes, seeded randomness | Explain what a process timeout does and why a seed alone may not reproduce a case after a version change. |

If necessary, revisit the matching lesson before implementing the lab. The short bytes and process bridges below establish the minimum required knowledge; no advanced C, assembly, operating-system instrumentation or native fuzzer is required. Learner prerequisite status must be established by demonstration, not inferred from the schedule.

### 1.2 Outcomes

After this lesson you should be able to explain fuzzing and its limitations; define valid, malformed and unexpected inputs from a written contract; implement bounded random, structured and mutation-based generation; distinguish those techniques from feedback-guided fuzzing; construct an independent acceptance/rejection/value oracle; distinguish normal rejection from an exception, incorrect output, resource error, abnormal child exit or timeout; save exact failure bytes and replay them; perform bounded failure reduction and create a durable regression; design a campaign with explicit size, iteration, memory and duration limits; and defend remaining risks without relying on an AI-generated explanation.

**Learning sequence:** Read §§2–4 and predict the contract table. Work through the parser and generator (§§5–6), run the supervised campaigns (§7), investigate and reduce a failure (§8), test the harness itself (§9), then complete independent exercises and mastery gates (§§14–16). Predict before executing; compare actual with expected; record disagreements instead of editing expectations to make them pass.

## 2. First principles: fuzz testing and robustness

### 2.1 What are we testing?

A **target** is the specific software interface under verification: in this lesson, a pure Python function consuming a short byte sequence. An **input space** is the set of values that could be supplied at that interface. A **test case** combines one input, the conditions under which it is executed, and the expected behavior. A **fuzzer** automates the production and execution of many cases. A **harness** is the adapter that feeds them to a target and checks or records outcomes. A **campaign** is one defined run with a target, generation policy, seed, oracle and budget. A **finding** is evidence of unexpected behavior requiring investigation, not automatically a security vulnerability.

Robustness means handling the inputs and operating conditions described by the contract appropriately, including invalid input. Rejecting malformed data promptly and explicitly is often correct behavior. Accepting everything to avoid exceptions is not robustness. Neither is catching every exception and continuing without knowing whether the program is still correct.

For example, a parser might promise that it returns a nonnegative integer for a well-formed quantity and raises `Rejected` for malformed bytes. A rejection with that specific exception can satisfy the contract. An accidental `IndexError` for the same bytes is a failure. Returning zero for an invalid record is also a failure, even if no exception is raised. A test suite that merely verifies that the process stays alive would miss the third case.

### 2.2 Why not enumerate all inputs?

A byte has 256 possible values. For a fixed length of `n` bytes, the total number of distinct sequences is `256**n`. If all lengths from zero through `n` are allowed, there are `1 + 256 + 256**2 + ... + 256**n` sequences. For length two there are 65,536 two-byte strings, and 65,793 strings of length at most two. At length 32 alone there are `2**256` distinct strings. Exhaustive testing is infeasible even before considering program state, environment, time and dependencies.

Suppose a hypothetical generator samples uniformly and independently from all two-byte strings. The probability of selecting one particular string on a draw is `1/65536`. The probability of missing it on all 100 draws is `(1 - 1/65536)**100`, about 99.85%. That calculation does not apply to our structured or mutation generators: their distributions are different, cases can repeat, and corpus items are deliberately selected. The purpose of this mathematics is to show why targeted input generation matters, not to attach a probability of correctness to passing tests.

### 2.3 Where fuzzing fits

| Technique | What varies? | What decides failure? | Appropriate use |
|---|---|---|---|
| Example-based testing | Manually selected inputs | Specific expected output/error | Known boundaries and regressions |
| Random fuzzing | Algorithmically sampled data | Robustness and/or semantic oracle | Discover unanticipated malformed inputs |
| Structured fuzzing | Data constructed around grammar or domain | Validity, value, invariants | Reach parsing logic that rejects arbitrary bytes early |
| Mutation-based input fuzzing | Bytes or fields of existing examples | Same target contract | Explore nearby variations of known inputs |
| Coverage-guided fuzzing | Inputs chosen/retained using execution feedback | Oracle plus feedback for exploration | Reach new code behavior more efficiently |
| Mutation testing (M20.02) | Program implementation | Whether existing tests detect modified behavior | Assess test effectiveness against selected defects |
| Property-based testing (M20.10) | Generated values | Explicit properties across inputs | Systematic invariant-oriented tests and framework-driven reduction |

These methods overlap; property-based generation can be part of a fuzzing workflow, and a fuzzer can use properties as its oracle. The distinctions are about emphasis and mechanism, not mutually exclusive product categories. Fuzzing does not replace example tests, threat modeling, static analysis, review, performance measurement or integration tests.

## 3. Input generation and corpus design

### 3.1 Bytes, formats and boundaries

A `bytes` object is an immutable sequence of integers in 0–255. Indexing gives an integer; slicing gives another `bytes` object. `b"Q:"` is the ASCII byte pair 81 and 58. `b"Q:1"[2:]` is `b"1"`. `b"\xff"` is one byte, not four printable characters. `raw.hex()` represents each byte by two hexadecimal digits; `bytes.fromhex()` recovers the original sequence. For example, `513a` is `b"Q:"`. Hex is an encoding, not encryption or redaction. Only synthetic non-sensitive bytes may appear in lab evidence.

Malformed inputs violate syntax (wrong header, missing digits, invalid character); well-formed but invalid values violate semantics (a quantity of 101). Unexpected inputs may be valid but unusual (leading zeros). A robust test plan covers all three. Do not assume Unicode digits, whitespace, signs or newlines are valid just because a general integer converter accepts them. The application contract determines which representations are permitted.

### 3.2 Random generation

A local `random.Random(seed)` stores a separate pseudorandom state. In Python 3.13, `rng.randbytes(n)` produces `n` bytes. `rng.randrange(33)` chooses a length between zero and 32 inclusive. For 100 iterations we can generate variable-size sequences with no live input and no global random state. This is the roadmap's basic generator, implemented lazily in §6 rather than storing every case.

Random generation may be useful for raw data validation but inefficient when a valid input must have specific framing. For a uniform byte generator of length at least two, the chance that its first two bytes equal `Q:` is 1/65,536. Most cases will never reach the deeper numeric checks. Increase useful diversity by changing the generation policy, not by immediately raising the resource budget. PRNGs are appropriate for synthetic reproducible tests, not credentials. Algorithms used by convenience methods can change across Python versions; persist the actual bytes as well as the seed and version.

### 3.3 Structured generation

Build inputs using knowledge of the format. For this record, combine a fixed prefix with valid decimal values, out-of-range numbers, short arbitrary byte suffixes, or a deliberately wrong prefix. These categories explore both positive and negative behavior. A generator must not only generate valid values or it will miss the rejection contract. Conversely, generating only invalid bytes makes acceptance behavior almost invisible.

The structured generator in the lab uses five equally selected *generation categories*; it does not sample uniformly over all unique records. Some categories overlap and may generate duplicates. This is expected. Each campaign records counts of cases, not distinct inputs or statistically independent trials.

### 3.4 Corpus and mutation-based generation

A **seed corpus** is a small collection of representative input examples. The word seed here means a starting example, not the numeric PRNG seed. Keep both valid and invalid inputs when both behaviors matter. Select examples covering meaningful format features and boundaries. Save their provenance, specification version and sensitivity classification. In this lab eight literal byte strings are enough for a readable teaching corpus.

A mutation changes a corpus input, for example by inserting, deleting or replacing one byte. The result may be valid or malformed; the same oracle applies. At the maximum size, do not insert another byte. For empty data, avoid invalid indexing. A useful mutation can remove a required field or disturb its boundary. Repeatedly mutating a single example gives poor diversity; varied starting examples help. The lab chooses one original corpus item for each mutation; it never executes the bytes as instructions, and it does not grow the corpus automatically.

### 3.5 Coverage-guided fuzzing awareness

A feedback-guided engine records selected execution features from each test case, such as code edges or instrumented branches. Cases that exercise previously unseen features may be retained for future mutations. This changes where the engine spends its budget. Conceptually:

```text
reviewed initial corpus --> select case --> generate variation --> target + oracle
          ^                                                       |
          |              new execution features?                  |
          +------------------ retain interesting inputs <---------+
                                           |
                                failure -> evidence and triage
```

LLVM libFuzzer and Python tooling such as Atheris illustrate the feedback-guided approach; the latter is used by Python integrations in OSS-Fuzz. They are awareness topics only: do not install or run native fuzzing tools for this lesson. Our fixed corpus and seeded generator do not observe execution features or adapt generation. Measuring line or branch coverage after a run is not the same as feedback-guided fuzzing. A novel path is not necessarily an error, and reaching every measured branch cannot prove correct behavior. Treat coverage as exploration information, not the oracle.

## 4. Oracle design, failure classification and safety

### 4.1 Test oracle and classification

An **oracle** determines whether observed behavior matches the expected contract. A weak crash-only oracle notices exceptions or abnormal process exits. A stronger semantic oracle checks acceptance, rejection and the returned value. A differential oracle compares another independently implemented model; the model itself may be wrong, so review it and use hand-derived examples too. An invariant states a rule that remains true across allowed operations (e.g., all accepted quantities are in [0,100]); a range invariant alone would miss returning zero for every valid input. Use precise expectations where possible.

| Observation | Classification in our lab | Action |
|---|---|---|
| Valid bytes return exact integer | Accepted | Count as expected behavior |
| Invalid bytes raise `Rejected` | Rejected | Count as expected behavior |
| Valid bytes raise `Rejected` | False rejection | Stop, preserve input |
| Invalid bytes return any value | False acceptance | Stop, preserve input |
| Valid bytes return wrong value/type | Wrong result | Stop, preserve input |
| Other ordinary exception | Unexpected exception | Stop, preserve input and class |
| Target raises `MemoryError` | Resource error | Stop, do not minimize by retrying allocations |
| Child ends without successful result | Child failure | Investigate exit status; not automatically a target crash |
| Watchdog expires | Timeout | Stop, investigate setup versus target hang |
| Invalid worker report | Protocol error | Treat as incomplete evidence, never clean |

Python exception handling must be narrow in meaning. `Rejected` is a subclass of `ValueError`; catching the entire `ValueError` family as expected rejection would hide an accidental `int(b"")` error. The harness deliberately catches other ordinary exceptions *as findings*, not as successful rejections. `BaseException` also includes process-control exceptions such as `KeyboardInterrupt` and `SystemExit`; do not suppress them. A child process can terminate before an exception or report is produced. Parent verification must detect that case separately. Test infrastructure errors cannot be interpreted as product success.

### 4.2 Safety and workload budget

**Authorization:** only run these files in a private, local learning workspace against the supplied synthetic parser. No URLs, network calls, real documents, model weights, credentials, production systems, external commands derived from inputs, third-party services, or unreviewed target code. Do not use this harness as a general sandbox or fuzz arbitrary installed libraries. No intentional resource exhaustion, large allocation, actual native crash or infinite-loop experiment is necessary. The watchdog demonstration uses a finite local sleep only; resource failure is simulated by raising `MemoryError` without allocating memory.

| Boundary | Lab policy | Why |
|---|---|---|
| Generator size | 0–32 bytes | Small, bounded cases |
| Target record size | 3–5 bytes for valid records | Reject before numeric conversion |
| Corpus | 8 literal items | Reviewed, predictable data |
| Generated iterations | 100 per generation mode, at most 300 | Finite campaign |
| Initial evaluations | At most 308 | Includes corpus |
| Failure reduction | At most 64 additional target calls, one finding only | Prevent runaway minimization |
| CPU limit | Worker at most 2 CPU seconds | Bound computation after limit installation |
| Memory limit | Worker at most 128 MiB of virtual address space | OS-enforced address-space bound, not RSS measurement |
| Core dumps | Size zero in worker | Avoid unnecessary crash files |
| Wall timeout | Supervisor requests 5 seconds | Bound waiting for a direct child; not absolute startup/teardown guarantee |
| Processes | One direct worker, no descendants | Predictable cleanup |
| Output | One small JSON report from the trusted worker | Bounded by design; protocol check after capture is not a hard pipe cap |
| Parent/test invocation | Optional outer OS job timeout and memory limit for the whole local test run; recommended 60 s and 256 MiB per process | Defense in depth, no unrestricted workload |

A limit on size does not guarantee a bound on CPU, memory or recursion for arbitrary algorithms; a limit on iterations does not interrupt a hanging case. The worker installs Linux process resource limits before loading the lab target. The supervisor starts a fixed Python script with no shell, a minimal environment, a private temporary working directory and a timeout. These controls do not isolate all filesystem/network access, cannot contain malicious code, do not enforce aggregate limits across a process tree and do not apply to interpreter startup before the worker's limit setup. A proper sandbox is separate advanced work. Stop if any required limit cannot be established. The supplied supervisor refuses non-Linux systems. On Windows/macOS use a separately authorized Linux VM or existing WSL environment with suitable limits; do not remove safeguards to make a test run.

### 4.3 Architecture

```text
Parent: fixed supervisor --> bounded direct child --> fixed local target
                                |                        |
                         corpus/generator          observed result
                                |                        |
                                +---- independent oracle-+
                                         |
                         clean summary OR first finding + bytes
                                         |
                       optional bounded deletion reduction
                                         |
                 JSON + process status --> replay --> regression test
```

Separate the generator, oracle, target and supervisor. A fault in any one can produce misleading results; testing the harness with known incorrect targets is a form of negative control. Avoid patching out the behavior you intend to exercise.

## 5. Guided laboratory A — define and implement the parser

**Difficulty:** introductory/intermediate. **Objective:** specify behavior independently before writing implementation. **Tools:** Python 3.13 and pytest; standard library for the parser and harness. **Workspace:** create a new private directory `quantity-fuzz-lab/` with the following files. They are local learner artifacts, not additions to the curriculum tree.

```text
quantity-fuzz-lab/
├── quantity.py
├── fuzz_lab.py
├── worker.py
├── supervise.py
└── tests/
    └── test_lab.py
```

Use a virtual environment per M08. If pytest is not already installed, use an approved package source and the teaching version (`python -m pip install pytest==9.0.2`) after reviewing the dependency set; record installed versions and lock them using your approved workflow. No additional fuzzing framework is needed. Avoid downloading packages during campaign execution. Check `python --version`, `python -m pytest --version`, and `python -m pip check`; do not interpret an environment with unresolved dependency conflicts as a clean installation. Use `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` on Linux for this lab. This prevents third-party automatic entry-point loading but does not make the environment a sandbox.

### 5.1 Contract — write this table before reading the implementation

Input must be exactly a `bytes` object (other types produce `TypeError`, a programmer misuse contract separate from the byte generator). The bytes must start with the case-sensitive two-byte prefix `Q:` and contain one to three ASCII decimal digits, with no additional bytes. Values 0–100 inclusive are accepted; leading zeros are permitted within the length constraint. Every malformed or out-of-range byte input raises `Rejected`; an accepted input returns a built-in `int`, never `bool`, float or string. The function is pure: no files, global changes, network, subprocesses or logging. There is no requirement to accept alternate textual representations.

| Input | Expected | Reason |
|---|---|---|
| `b"Q:0"` | `0` | Lower boundary |
| `b"Q:100"` | `100` | Upper boundary |
| `b"Q:007"` | `7` | Allowed leading zeros |
| `b"Q:101"` | `Rejected` | Outside range |
| `b"Q:"` | `Rejected` | Missing quantity |
| `b"Q:0000"` | `Rejected` | Four digits even though numeric value is zero |
| `b"Q:+1"` | `Rejected` | No signs |
| `b"Q: 1"` | `Rejected` | No spaces |
| `b"Q:1\n"` | `Rejected` | Extra newline |
| `b"Q:\xff"` | `Rejected` | Not ASCII decimal |
| `b"X:1"` | `Rejected` | Wrong prefix |
| `"Q:1"` | `TypeError` | Not bytes |

### 5.2 Implementation file: `quantity.py`

```python
"""Toy quantity record parser; no I/O, external services, or side effects."""


class Rejected(ValueError):
    """Documented rejection of malformed quantity records."""


def parse_quantity(raw: bytes) -> int:
    if type(raw) is not bytes:
        raise TypeError("expected bytes")
    if len(raw) > 5 or not raw.startswith(b"Q:"):
        raise Rejected("invalid framing")
    digits = raw[2:]
    if not digits or any(not 48 <= byte <= 57 for byte in digits):
        raise Rejected("expected ASCII digits")
    value = int(digits)
    if value > 100:
        raise Rejected("quantity out of range")
    return value
```

### 5.3 Walkthrough and independent prediction

Check input type and framing before interpreting the numeric suffix. The length comparison short-circuits the header check when length exceeds five. Slicing `raw[2:]` is safe for a short immutable byte string. `not digits` catches an empty suffix. The `any(...)` expression checks whether any byte lies outside the ASCII decimal range 48–57. After these checks, `int(digits)` converts a valid ASCII decimal representation. The final comparison rejects values above 100. Explicit exceptions enforce the contract even under optimized Python execution; do not replace runtime validation with `assert`.

Trace three cases by hand: for `Q:100`, framing passes, three digits pass, `int` returns 100 and `100 > 100` is false. For `Q:101`, the final branch raises. For `Q:`, `not digits` is true and conversion is never reached. A check of only `any(...)` would be false for an empty iterable. This is the central defect in the negative-control copy introduced below.

A parser that checks the maximum length before slicing avoids doing work proportional to a huge supplied byte object in this function, although allocation and transport of that object would already have happened upstream. Within the lab the input was capped before generation and is already in memory. Do not claim this function protects an external file reader from unbounded allocation. For general input length `n`, validation and slicing may cost O(n) time and O(n) copied bytes; here the numeric suffix is at most three bytes, so work is bounded by a small constant after framing. Space and duration of Python interpreter startup are separate costs.

**Acceptance:** the handwritten table matches implementation; normal, boundary, malformed and wrong-type tests must be included. Keep the original code intact for the fixed campaign. If a predicted outcome is wrong, review the contract first rather than changing it to accommodate code.

## 6. Guided laboratory B — implement bounded generation and semantic oracle

**Difficulty:** intermediate. **Objective:** feed varied data to the parser and distinguish meaningful failures. **Inputs:** an approved variant name, mode and integer seed; no paths or remote targets. **Outputs:** a small dictionary with status, number of initial cases executed, per-phase counts and first finding (if any). **Constraints:** use §4.2 budgets; no unbounded case loops, no blanket successful exception handling.

### 6.1 Design before coding

The oracle uses a regular expression independent of the parser's explicit byte loop. `re.fullmatch(rb"Q:([0-9]{1,3})", raw)` requires the entire byte string to match; `group(1)` extracts the digits. The oracle returns `None` for invalid inputs; zero is valid, so it must not be tested using `if not want`. Numeric conversion is shared with the implementation as a trusted Python primitive, so the two are not fully independent at the library level. Hand-derived expectations in §5.1 and exact value/type assertions help prevent common-mode mistakes.

An `Issue` value is an immutable pair of kind and detail. Equality compares those fields, which is useful for reduction but does not guarantee identical root cause. The harness stops at the first finding. It records the input in hex and the 1-based index across phases, not the exception's arbitrary message. The generator yields rather than allocating a potentially growing campaign list. Its corpus is immutable, and each phase creates its own `Random(seed)` stream. This lets you compare one generation phase inside and outside mixed mode on a pinned environment.

### 6.2 Implementation file: `fuzz_lab.py`

```python
"""Bounded generation, an independent oracle, replay, and reduction."""
from collections.abc import Callable, Iterator
from dataclasses import asdict, dataclass
import random
import re

from quantity import Rejected, parse_quantity

MAX_BYTES = 32
CASES_PER_MODE = 100
MAX_REDUCTION_CALLS = 64
MAX_SEED = 2**32 - 1
CORPUS = (b"Q:0", b"Q:100", b"Q:101", b"Q:007", b"X:1", b"Q:x", b"", b"Q:1234")
MODES = ("random", "structured", "mutation")
Target = Callable[[bytes], int]


@dataclass(frozen=True)
class Issue:
    kind: str
    detail: str


def expected(raw: bytes) -> int | None:
    # Independent specification: grammar plus numeric range.
    match = re.fullmatch(rb"Q:([0-9]{1,3})", raw)
    if match is None:
        return None
    value = int(match.group(1))
    return value if 0 <= value <= 100 else None


def check_case(target: Target, raw: bytes) -> tuple[str, Issue | None]:
    if type(raw) is not bytes or len(raw) > MAX_BYTES:
        raise ValueError("harness input outside budget")
    want = expected(raw)
    try:
        actual = target(raw)
    except Rejected:
        if want is None:
            return "rejected", None
        return "finding", Issue("false_rejection", "valid_record")
    except MemoryError:
        return "finding", Issue("resource_error", "MemoryError")
    except Exception as exc:
        # The exception is recorded as a finding, NOT a successful rejection.
        return "finding", Issue("unexpected_exception", type(exc).__name__)
    if want is None:
        return "finding", Issue("false_acceptance", "invalid_record")
    if type(actual) is not int or actual != want:
        return "finding", Issue("wrong_result", "value_or_type")
    return "accepted", None


def mutate_input(rng: random.Random, raw: bytes) -> bytes:
    op = rng.randrange(3)
    if op == 0 and len(raw) < MAX_BYTES:
        i = rng.randrange(len(raw) + 1)
        return raw[:i] + rng.randbytes(1) + raw[i:]
    if not raw:
        return rng.randbytes(1)
    i = rng.randrange(len(raw))
    if op == 1:
        return raw[:i] + raw[i + 1:]
    return raw[:i] + rng.randbytes(1) + raw[i + 1:]


def structured(rng: random.Random) -> bytes:
    choice = rng.randrange(5)
    if choice == 0:
        return b"Q:" + str(rng.randrange(101)).encode("ascii")
    if choice == 1:
        return b"Q:" + str(rng.randrange(101, 1000)).encode("ascii")
    if choice == 2:
        return b"Q:" + rng.randbytes(rng.randrange(0, 4))
    if choice == 3:
        return rng.choice((b"Q:", b"Q: 1", b"Q:+1", b"Q:0000", b"Q:099"))
    return b"X:" + str(rng.randrange(101)).encode("ascii")


def cases(seed: int, mode: str) -> Iterator[tuple[str, bytes]]:
    if type(seed) is not int or not 0 <= seed <= MAX_SEED:
        raise ValueError("seed outside budget")
    if mode not in (*MODES, "mixed"):
        raise ValueError("unknown generation mode")
    for raw in CORPUS:
        yield "corpus", raw
    selected = MODES if mode == "mixed" else (mode,)
    for label in selected:
        # Each phase has an independent, reproducible PRNG stream.
        rng = random.Random(seed)
        for _ in range(CASES_PER_MODE):
            if label == "random":
                raw = rng.randbytes(rng.randrange(MAX_BYTES + 1))
            elif label == "structured":
                raw = structured(rng)
            else:
                raw = mutate_input(rng, rng.choice(CORPUS))
            yield label, raw


def minimize(target: Target, raw: bytes, issue: Issue) -> tuple[bytes, int, bool, bool]:
    """Delete one byte at a time; preserve observed issue category/detail."""
    if len(raw) > MAX_BYTES:
        raise ValueError("reduction input outside budget")
    if issue.kind == "resource_error":
        return raw, 0, False, False
    attempts = 0
    while attempts < MAX_REDUCTION_CALLS:
        changed = False
        for i in range(len(raw)):
            if attempts == MAX_REDUCTION_CALLS:
                return raw, attempts, False, False
            candidate = raw[:i] + raw[i + 1:]
            attempts += 1
            _, observed = check_case(target, candidate)
            if observed is not None and observed.kind == "resource_error":
                # Stop rather than continuing after a resource failure.
                return raw, attempts, False, True
            if observed == issue:
                raw = candidate
                changed = True
                break
        if not changed:
            return raw, attempts, True, False
    return raw, attempts, False, False


def campaign(target: Target, seed: int, mode: str) -> dict:
    counts: dict[str, dict[str, int]] = {}
    executed = 0
    for phase, raw in cases(seed, mode):
        tally = counts.setdefault(phase, {"accepted": 0, "rejected": 0, "finding": 0})
        outcome, issue = check_case(target, raw)
        tally[outcome] += 1
        executed += 1
        if issue is not None:
            reduced, attempts, fixed_point, reduction_resource_error = minimize(target, raw, issue)
            return {
                "status": "finding", "seed": seed, "mode": mode,
                "executed": executed, "counts": counts,
                "finding": {"phase": phase, "index": executed, "hex": raw.hex(),
                            "issue": asdict(issue), "reduced_hex": reduced.hex(),
                            "reduction_calls": attempts, "deletion_fixed_point": fixed_point,
                            "reduction_resource_error": reduction_resource_error},
            }
    return {"status": "clean", "seed": seed, "mode": mode,
            "executed": executed, "counts": counts, "finding": None}


def replay(target: Target, raw: bytes) -> dict:
    outcome, issue = check_case(target, raw)
    return {"status": "finding" if issue else "clean", "hex": raw.hex(),
            "outcome": outcome, "issue": asdict(issue) if issue else None}


def empty_bug(raw: bytes) -> int:
    # A deliberately defective COPY of the parser: no explicit empty check.
    if type(raw) is not bytes:
        raise TypeError("expected bytes")
    if len(raw) > 5 or not raw.startswith(b"Q:"):
        raise Rejected("invalid framing")
    digits = raw[2:]
    if any(not 48 <= byte <= 57 for byte in digits):
        raise Rejected("expected ASCII digits")
    value = int(digits)
    if value > 100:
        raise Rejected("quantity out of range")
    return value


def boundary_bug(raw: bytes) -> int:
    value = parse_quantity(raw)
    if value == 100:
        raise Rejected("incorrect upper boundary")
    return value


TARGETS = {"fixed": parse_quantity, "empty-bug": empty_bug, "boundary-bug": boundary_bug}
```

### 6.3 Execution trace and engineering choices

`cases` validates the mode and seed when iteration begins (a generator function does not execute its body on creation). It yields the eight corpus entries first. For each requested phase, it produces exactly 100 additional records if the campaign continues. The random phase chooses length then bytes. The structured phase makes data from five categories. The mutation phase selects a corpus entry and inserts, deletes or replaces a byte. If a full-length case cannot be extended, replacement is used instead. Duplicates are legal and are counted as separate attempts. A replay bypasses generation and evaluates one exact input.

`check_case` first checks the harness's size and type policy, then computes the independent expected result. The `try` block encloses only the target invocation. This avoids inadvertently treating an oracle exception as the application's documented rejection. Exact integer type checking prevents `True == 1` or `1.0 == 1` from silently satisfying the value contract. Unexpected ordinary exceptions are recorded as findings, and the campaign stops. A `MemoryError` is classified separately because repeating the allocation is not an appropriate minimization strategy. A `MemoryError` in the harness itself or abnormal process death may prevent a report; the parent must reject incomplete execution.

The `empty_bug` is a deliberately defective, isolated copy of the parser: it lacks `not digits`. `boundary_bug` deliberately rejects a correct result of 100. They are not recommended production implementations. They demonstrate that the harness can identify both a crash-like Python exception and a semantic error without an unexpected exception. The target mapping is a fixed allowlist of local callables, never dynamically loaded from user input.

The reduction helper returns `(reduced_bytes, additional_calls, deletion_fixed_point, resource_error_during_reduction)`. If an attempted reduction unexpectedly raises `MemoryError`, it stops and preserves the prior case while reporting that secondary resource issue. It does not repeatedly exercise a resource failure. A cap reached before a full pass is not a fixed point. We will analyze reduction in §8.

**Acceptance:** prove reproducibility on the same environment by comparing case sequences; check the generation limits; verify global random state unchanged; show the oracle identifies accepted, rejected and deliberately wrong observations. The supplied tests in §9 are the guide. Before copying them, write at least two tests yourself from the contract. No external generator is required.

## 7. Guided laboratory C — execute inside a bounded process

**Difficulty:** intermediate/advanced. **Objective:** make a real failure visible at the process boundary, enforce resource controls, and avoid leaking child processes. **Prerequisite bridge:** M20.06 introduced separate address spaces, `subprocess.run`, `CompletedProcess`, return codes and timeout handling. A Python exception is observable in a running process; a crashed or killed child may produce no JSON at all. The parent must verify the child's status and protocol separately.

### 7.1 Worker resource controls

Linux exposes per-process resource limits through the standard-library `resource` module. The soft limit is the active threshold and the hard limit bounds changes. In our disposable child both are lowered to the same cap, without increasing any existing limit. `RLIMIT_AS` constrains virtual address space, not measured physical memory; allocation may fail or the process may terminate. `RLIMIT_CPU` measures CPU time, not elapsed wall time; a sleeping process consumes little CPU time. `RLIMIT_CORE` is set to zero. Do not attempt to exceed these limits in a stress test. Read back the limits from the worker's report. If the platform or environment cannot establish them, fail closed.

### 7.2 Implementation file: `worker.py`

```python
"""Private Linux-only campaign child; run through supervise.py."""
import argparse
import json
from pathlib import Path
import sys


def apply_limits() -> dict[str, int]:
    if sys.platform != "linux":
        raise RuntimeError("Linux resource controls required")
    import resource

    def lower(which: int, desired: int) -> int:
        soft, hard = resource.getrlimit(which)
        cap = min([desired] + [n for n in (soft, hard) if n != resource.RLIM_INFINITY])
        resource.setrlimit(which, (cap, cap))
        return resource.getrlimit(which)[0]

    return {"address_space_bytes": lower(resource.RLIMIT_AS, 128 * 1024**2),
            "cpu_seconds": lower(resource.RLIMIT_CPU, 2),
            "core_bytes": lower(resource.RLIMIT_CORE, 0)}


def main() -> int:
    limits = apply_limits()  # before importing or invoking the toy target
    # -I excludes the script directory; restore only our trusted lab path.
    sys.path.insert(0, str(Path(__file__).resolve().parent))
    from fuzz_lab import MAX_BYTES, MAX_SEED, TARGETS, campaign, replay

    parser = argparse.ArgumentParser(allow_abbrev=False)
    parser.add_argument("--variant", choices=tuple(TARGETS), default="fixed")
    parser.add_argument("--seed", type=int, default=123)
    parser.add_argument("--mode", choices=("random", "structured", "mutation", "mixed"), default="mixed")
    parser.add_argument("--replay", metavar="HEX")
    args = parser.parse_args()
    if not 0 <= args.seed <= MAX_SEED:
        parser.error("seed outside budget")
    if args.replay is not None:
        if len(args.replay) > 2 * MAX_BYTES or any(c not in "0123456789abcdefABCDEF" for c in args.replay):
            parser.error("invalid or oversized hex")
        if len(args.replay) % 2:
            parser.error("hex length must be even")
        result = replay(TARGETS[args.variant], bytes.fromhex(args.replay))
    else:
        result = campaign(TARGETS[args.variant], args.seed, args.mode)
    result.update(variant=args.variant, limits=limits, python=sys.version.split()[0])
    print(json.dumps(result, sort_keys=True))
    return 0  # successful protocol delivery; supervisor interprets result.status


if __name__ == "__main__":
    raise SystemExit(main())
```

The worker is private: always invoke through the supervisor, which supplies the wall timeout. It applies limits before target imports. Isolated mode `-I` excludes the script directory and user-controlled Python environment settings; the worker explicitly restores only its own trusted directory so local imports work. `-S` skips automatic site initialization (the child uses only the standard library), reducing unrelated startup imports and resource pressure. `-B` avoids bytecode writes. The argument parser disallows abbreviations, restricts modes and variant names, validates a numeric seed in [0, 2³²−1], and validates replay hex length and characters before decoding. An empty replay is represented by an empty quoted string, not omitted. A 32-byte input requires 64 hex characters. Rejection of bad runner arguments is a harness usage failure, not a parser finding.

### 7.3 Implementation file: `supervise.py`

```python
"""Fixed local worker, bounded wall time, no shell or external target."""
import json
from pathlib import Path
import subprocess
import sys
import tempfile

WALL_SECONDS = 5
WORKER = Path(__file__).resolve().with_name("worker.py")


def run_child(argv: list[str], timeout: float) -> tuple[int, dict]:
    # Internal helper for trusted, fixed commands only; not a public shell API.
    with tempfile.TemporaryDirectory(prefix="quantity-fuzz-") as work:
        try:
            result = subprocess.run(argv, cwd=work, env={"LC_ALL": "C"},
                                    stdin=subprocess.DEVNULL, capture_output=True,
                                    shell=False, timeout=timeout, check=False)
        except subprocess.TimeoutExpired:
            return 2, {"status": "timeout", "detail": "direct child killed and waited"}
        except OSError as exc:
            return 2, {"status": "launch_error", "detail": type(exc).__name__}
    if result.returncode != 0:
        return 2, {"status": "child_failure", "returncode": result.returncode}
    # This is a protocol check, not a hard output-memory cap. Worker is trusted
    # and emits a single small JSON object; never use this with noisy targets.
    if len(result.stdout) > 8192 or result.stderr:
        return 2, {"status": "protocol_error"}
    try:
        report = json.loads(result.stdout)
    except (ValueError, UnicodeError):
        return 2, {"status": "protocol_error"}
    if not isinstance(report, dict) or report.get("status") not in ("clean", "finding"):
        return 2, {"status": "protocol_error"}
    return (1 if report["status"] == "finding" else 0), report


def main() -> int:
    if sys.platform != "linux":
        print(json.dumps({"status": "unsupported_platform"}))
        return 2
    code, report = run_child([sys.executable, "-I", "-S", "-B", str(WORKER), *sys.argv[1:]], WALL_SECONDS)
    print(json.dumps(report, sort_keys=True))
    return code


if __name__ == "__main__":
    raise SystemExit(main())
```

### 7.4 Why this supervisor is deliberately small

`sys.executable` identifies the current interpreter; the worker path is derived from the trusted local file. The child receives an argv list rather than shell text. No input bytes become an executable name or Python code. `stdin=DEVNULL` prevents an unintended read from the terminal. The environment is replaced by a minimal mapping and `cwd` is a temporary directory. The target is pure and does not start descendants. `subprocess.run` kills and waits for its direct child on timeout; process creation itself may take longer than the requested timeout on some systems. If you later use `Popen.communicate` instead, a timeout does not automatically terminate the child; design cleanup separately. Do not substitute arbitrary child commands, network programs or unknown dependencies.

The worker uses exit zero to indicate successful report delivery. The supervisor maps a valid finding report to exit 1, clean report to exit 0, and setup/timeout/child/protocol failure to exit 2. This is our application convention, not the operating system's universal standard. A child nonzero exit may be an argument error, missing dependency, resource enforcement, signal or crash. On POSIX a negative subprocess return code indicates signal termination, but it does not by itself identify the underlying defect. Do not label every exit 2 a vulnerability. A timeout is likewise an incomplete campaign, not proof of a parser hang. The lab captures small output from trusted code; it intentionally does not include arbitrary stderr in the public report. For an unexplained child failure, a reviewer may inspect bounded stderr in the private synthetic workspace using the same fixed interpreter, worker, temporary directory, minimal environment and timeout. Never expose that diagnostic on real inputs; keep the failure disposition until understood. Post-capture size checking is not an allocation bound for unknown child programs. Process control is not a security sandbox.

### 7.5 Run campaigns and inspect evidence

Run from the workspace root in a Linux terminal. Start with the fixed variant. These commands execute only the five local files above and their trusted interpreter:

```bash
python supervise.py --variant fixed --mode random --seed 123
python supervise.py --variant fixed --mode structured --seed 123
python supervise.py --variant fixed --mode mutation --seed 123
python supervise.py --variant fixed --mode mixed --seed 123
```

After each command inspect the JSON and then capture the process status (`echo $?` immediately after execution in Bash). A single-mode campaign includes eight corpus entries and 100 generated cases; mixed mode includes the corpus once and 300 generated cases. Expected: all four return zero, with counts adding to 108 or 308, no finding. If a resource setup or process failure occurs, stop and record it; do not treat it as a pass. An example of the expected mixed report's essential fields is:

```json
{"status": "clean", "variant": "fixed", "mode": "mixed", "seed": 123, "executed": 308, "finding": null}
```

The real report includes per-phase counts, Python version and observed resource limits. The following is a worked example of counts for CPython 3.13.5 and seed 123; your recorded result is the authoritative observation on your own environment:

| Phase | Accepted | Rejected | Findings | Total |
|---|---:|---:|---:|---:|
| Corpus | 3 | 5 | 0 | 8 |
| Random | 0 | 100 | 0 | 100 |
| Structured | 28 | 72 | 0 | 100 |
| Mutation | 5 | 95 | 0 | 100 |
| Mixed total | 36 | 272 | 0 | 308 |

The mixed campaign's accepted fraction is `36 / 308 ≈ 11.69%`; the rejected fraction is `272 / 308 ≈ 88.31%`. The random phase exercised no accepted records in this example; the structured phase explored acceptance more often. This is a description of these cases, not a measured percentage of the entire input space, unique coverage, security assurance, or a general probability that one generation strategy is superior. Both passing and rejected results here satisfy the oracle. There were zero findings in a finite sample, not zero possible defects.

### 7.6 Resource arithmetic and cost

The maximum target invocations in a single campaign including reduction are `8 + 3 × 100 + 64 = 372`. At 32 bytes per input, at most 11,904 bytes of raw input lengths are presented over those invocations (not necessarily distinct inputs, and not all retained in memory). The upper bound is not process memory; interpreter objects, regex structures, Python stack, PRNG state and output also consume memory. `128 × 1024² = 134,217,728` bytes is the maximum worker address-space setting requested; the effective limit may be lower. Time is bounded by the watchdog and the CPU limit, not by those byte calculations. If all cases are cheap, the approximate campaign cost is O(K × C(n)), where K is number of cases and C(n) includes generator, oracle and target costs. The reducer additionally evaluates at most R cases (R=64). Holding only the current input and small tallies avoids O(Kn) storage of all generated cases; a production corpus manager is different.

**Acceptance:** capture expected counts and actual exit status, read back limits, verify the worker reports the requested variant and seed, and explain why the program could be incorrect despite zero findings. No output is evidence of failure, not success. If a command times out, investigate environment load and limit setup without silently widening or disabling the budget.

## 8. Guided laboratory D — reproduce, minimize, fix and preserve a failure

### 8.1 Generate a reproducible failure

Execute the defective copy, not the production implementation:

```bash
python supervise.py --variant empty-bug --mode mixed --seed 123
```

Expected supervisor exit status: 1. On the teaching runtime the corpus and random phase satisfy the oracle, then the structured phase reaches a missing quantity. The finding is an `unexpected_exception` with detail `ValueError`, hex `513a`, at global case 115. A first finding stops execution; counts do not represent a completed 308-case campaign. Do not change the seed just to hide the finding. Replay exactly:

```bash
python supervise.py --variant empty-bug --replay 513a
python supervise.py --variant fixed --replay 513a
python supervise.py --variant boundary-bug --mode mixed --seed 123
python supervise.py --variant boundary-bug --replay 513a313030
```

The first command should return exit 1 with an unexpected exception. The second should return exit 0 with outcome `rejected`. The third finds the upper boundary in the seed corpus at case two; the fourth confirms the false rejection on `b"Q:100"`. This second failure is not a crash: an overly broad crash-only oracle that accepted all documented rejections would miss it. The independent oracle expects integer 100, so the observed `Rejected` is a finding.

### 8.2 Root cause and minimal reproduction

The correct parser checks that the suffix is nonempty before using `int`. In the defective copy, `any(not ... for byte in b"")` returns false because there is no element satisfying the expression. Execution reaches `int(b"")`, which raises ordinary `ValueError`. The documented `Rejected` subclass was never raised. This is a contract violation, even if the calling application catches `ValueError` broadly. Correct the missing check rather than relaxing the oracle or adding `except ValueError: return 0`.

Failure minimization removes irrelevant data while preserving the selected observable failure. It is useful because a small reproducer makes debugging, code review and permanent regression tests easier. The supplied reducer tries one-byte deletion at each position, checks the same oracle and retains a candidate only when the issue kind and detail match. After a successful deletion, it restarts from the beginning. It stops at a deletion fixed point (no single deletion preserves that signature in one full pass), at its call cap, or when a resource issue is observed. A fixed point is not a proof of shortest possible failing input; a multiple-byte transformation or different ordering may reduce further. Two exceptions of the same type can have distinct causes. Always verify the reduced case still reproduces the actual investigated defect.

For the missing-value case `b"Q:"`, deleting either byte breaks the header and causes a normal rejection. No deletion preserves the unexpected exception. It is already a fixed point under the implemented rule. For a separate harmless simulated target in `test_reduction`, the marker `!` produces a `RuntimeError`. Starting with `b"abc!xyz"`, the reducer retains `b"!"`. That is a useful illustration of removing unrelated context, not a real product or security finding. Do not minimize resource errors by repeatedly trying memory exhaustion, native crashes, or uncontrolled hangs.

### 8.3 Regression-first corrective workflow

1. Record target identity (variant and revision), contract version, seed, phase, index and exact hex. Write the expected behavior independently: `b"Q:"` must raise `Rejected`.
2. Demonstrate the failure on the defective copy. Check the exception class and the relevant control flow. Use a debugger only in this bounded local target if necessary; inspect synthetic data only.
3. Write a permanent example-based regression (the `test_reject` parameter `b"Q:"` in §9). In a disposable copy of `quantity.py`, remove only `not digits or` from the condition and run the matching regression test. It must fail because of `ValueError`, not because of a syntax or import error. Restore the original file after the experiment. Do not modify the expected exception.
4. Re-run the exact replay with `fixed`, then run the full fixed mixed campaign and all tests. Check counts and exit status. Preserve both red and green evidence. A green test without the red negative control is weaker evidence of sensitivity.
5. Independently defend the fix: why is the missing-value condition necessary, why does the boundary still accept 100, and which inputs were not exercised?

For process failures where the worker cannot produce a JSON report, this batch harness does not durably save the last input. Do not invent the triggering case from a timeout. Preserve the campaign seed/configuration and exit information, and investigate bounded replays of specific known inputs under the same supervisor. A real production fuzz runner needs bounded per-case checkpoints or a supervisor that owns the exact candidate before starting a case. This is outside our core batch implementation; the distinction is important. A resource/hang observation is not guaranteed to reproduce across machines or load conditions.

**Acceptance:** both selected defects detected with the expected classifications; exact replay of original and reduced bytes; corrected behavior for the fixed implementation; preserved regression and independent explanation. Stop after the defined findings rather than repeatedly running the campaign until it happens to pass.

## 9. Guided laboratory E — verify the harness itself

**Difficulty:** intermediate/advanced. **Objective:** test parsing, generator limits, oracle sensitivity, reduction, process limits, argument validation and watchdog. Tests of the harness are as important as tests of the target. The runner's deliberate finite timeout probe tests the control path, not a production hang. `raise MemoryError` is a safe simulated failure, not an actual memory allocation or enforcement test.

### 9.1 Implementation file: `tests/test_lab.py`

```python
import json
from pathlib import Path
import random
import subprocess
import sys

import pytest

import fuzz_lab

from fuzz_lab import (CORPUS, MAX_BYTES, MAX_REDUCTION_CALLS, Issue, boundary_bug,
                      campaign, cases, check_case, empty_bug, expected, minimize,
                      mutate_input, replay)
from quantity import Rejected, parse_quantity
from supervise import run_child

ROOT = Path(__file__).resolve().parents[1]


@pytest.mark.parametrize("raw,want", [(b"Q:0", 0), (b"Q:1", 1), (b"Q:99", 99),
                                      (b"Q:100", 100), (b"Q:007", 7), (b"Q:000", 0)])
def test_valid(raw, want):
    actual = parse_quantity(raw)
    assert type(actual) is int and actual == want
    assert expected(raw) == want


@pytest.mark.parametrize("raw", [b"", b"Q:", b"Q:101", b"Q:999", b"Q:0000", b"Q:+1",
                                 b"Q:-1", b"Q: 1", b"Q:1\n", b"Q:\xff", b"X:1", b"q:1",
                                 b"Q:1\x00", b"Q:" + b"1" * 30])
def test_reject(raw):
    with pytest.raises(Rejected):
        parse_quantity(raw)
    assert expected(raw) is None


@pytest.mark.parametrize("raw", ["Q:1", bytearray(b"Q:1"), None])
def test_programmer_type_error(raw):
    with pytest.raises(TypeError):
        parse_quantity(raw)


def test_harness_limit():
    with pytest.raises(ValueError, match="budget"):
        check_case(parse_quantity, b"x" * (MAX_BYTES + 1))


@pytest.mark.parametrize("mode,total", [("random", 108), ("structured", 108),
                                       ("mutation", 108), ("mixed", 308)])
def test_cases(mode, total):
    first = list(cases(123, mode))
    assert first == list(cases(123, mode))
    assert len(first) == total
    assert first[:len(CORPUS)] == [("corpus", raw) for raw in CORPUS]
    assert all(type(raw) is bytes and len(raw) <= MAX_BYTES for _, raw in first)
    assert first != list(cases(124, mode))


@pytest.mark.parametrize("seed,mode", [(-1, "mixed"), (2**32, "mixed"), (True, "mixed"), (123, "other")])
def test_invalid_generator_options(seed, mode):
    with pytest.raises(ValueError):
        list(cases(seed, mode))


@pytest.mark.parametrize("raw", [b"", b"Q:1", b"x" * 32])
def test_mutator_bounds(raw):
    rng = random.Random(42)
    for _ in range(100):
        assert len(mutate_input(rng, raw)) <= MAX_BYTES


def test_no_global_rng_pollution():
    before = random.getstate()
    list(cases(123, "mixed"))
    assert random.getstate() == before


def test_ordinary_rejection_not_failure():
    assert check_case(parse_quantity, b"Q:") == ("rejected", None)


def test_unexpected_exception():
    assert check_case(empty_bug, b"Q:") == ("finding", Issue("unexpected_exception", "ValueError"))


def test_false_rejection():
    assert check_case(boundary_bug, b"Q:100")[1] == Issue("false_rejection", "valid_record")


def test_false_acceptance():
    assert check_case(lambda _: 0, b"X:1")[1] == Issue("false_acceptance", "invalid_record")


@pytest.mark.parametrize("result", [True, 2, 1.0])
def test_wrong_value_or_type(result):
    assert check_case(lambda _: result, b"Q:1")[1] == Issue("wrong_result", "value_or_type")


def test_resource_error():
    def simulate(_):
        raise MemoryError  # no actual large allocation
    issue = check_case(simulate, b"Q:1")[1]
    assert issue == Issue("resource_error", "MemoryError")
    assert minimize(simulate, b"Q:1", issue) == (b"Q:1", 0, False, False)


def test_reduction():
    def specimen(raw):
        if b"!" in raw:
            raise RuntimeError("synthetic marker")
        return parse_quantity(raw)
    raw = b"abc!xyz"
    issue = check_case(specimen, raw)[1]
    reduced, calls, fixed, resource_error = minimize(specimen, raw, issue)
    assert reduced == b"!" and fixed and not resource_error
    assert 0 < calls <= MAX_REDUCTION_CALLS
    assert check_case(specimen, reduced)[1] == issue


def test_reduction_budget(monkeypatch):
    def specimen(_):
        raise RuntimeError("synthetic")
    monkeypatch.setattr(fuzz_lab, "MAX_REDUCTION_CALLS", 1)
    raw = b"abc"
    issue = check_case(specimen, raw)[1]
    assert minimize(specimen, raw, issue) == (b"bc", 1, False, False)


def test_reduction_resource_failure():
    def specimen(raw):
        if len(raw) == 1:
            raise MemoryError  # simulation only
        raise RuntimeError("synthetic")
    raw = b"ab"
    issue = check_case(specimen, raw)[1]
    assert minimize(specimen, raw, issue) == (raw, 1, False, True)


def test_campaign_accounting():
    report = campaign(parse_quantity, 123, "mixed")
    assert report["status"] == "clean" and report["executed"] == 308
    assert sum(sum(group.values()) for group in report["counts"].values()) == 308
    assert report["finding"] is None


def test_campaign_stops_and_replays():
    report = campaign(empty_bug, 123, "mixed")
    assert report["status"] == "finding" and report["executed"] < 308
    finding = report["finding"]
    raw = bytes.fromhex(finding["hex"])
    assert raw == b"Q:"
    assert replay(empty_bug, raw)["status"] == "finding"
    assert replay(parse_quantity, raw)["outcome"] == "rejected"


def invoke(*args):
    proc = subprocess.run([sys.executable, str(ROOT / "supervise.py"), *args],
                          capture_output=True, timeout=10, check=False)
    return proc.returncode, json.loads(proc.stdout)


@pytest.mark.skipif(sys.platform != "linux", reason="Linux resource limits required")
def test_supervised_campaign():
    code, report = invoke()
    assert code == 0 and report["executed"] == 308
    assert 0 < report["limits"]["address_space_bytes"] <= 128 * 1024**2
    assert 0 < report["limits"]["cpu_seconds"] <= 2
    assert report["limits"]["core_bytes"] == 0


@pytest.mark.skipif(sys.platform != "linux", reason="Linux resource limits required")
@pytest.mark.parametrize("variant,code,outcome", [("empty-bug", 1, "finding"), ("fixed", 0, "rejected")])
def test_supervised_replay(variant, code, outcome):
    actual, report = invoke("--variant", variant, "--replay", "513a")
    assert actual == code and report["outcome"] == outcome


@pytest.mark.skipif(sys.platform != "linux", reason="Linux resource limits required")
@pytest.mark.parametrize("args", [("--replay", "aa" * 33), ("--replay", "z"), ("--replay", "a"),
                                  ("--seed", "-1"), ("--variant", "unapproved")])
def test_supervised_invalid_arguments(args):
    code, report = invoke(*args)
    assert code == 2 and report["status"] == "child_failure"


@pytest.mark.skipif(sys.platform != "linux", reason="Linux-only supervisor lab")
def test_watchdog():
    code, report = run_child([sys.executable, "-I", "-c", "import time; time.sleep(0.5)"], 0.1)
    assert code == 2 and report["status"] == "timeout"


@pytest.mark.skipif(sys.platform != "linux", reason="Linux-only supervisor lab")
def test_abnormal_child_exit():
    code, report = run_child([sys.executable, "-I", "-c", "raise SystemExit(7)"], 2)
    assert code == 2 and report == {"status": "child_failure", "returncode": 7}


@pytest.mark.skipif(sys.platform != "linux", reason="Linux-only supervisor lab")
def test_invalid_protocol():
    code, report = run_child([sys.executable, "-I", "-c", "print('not json')"], 2)
    assert code == 2 and report["status"] == "protocol_error"
```

### 9.2 Execute and interpret

Use an existing approved Linux environment with a bounded job. The subprocess campaign itself enforces the 128 MiB, 2 CPU second and 5-second direct-child budget; the pytest suite also includes tiny fixed-size in-process unit checks. If your local environment supports the following Bash limits, run the whole suite in a disposable subshell with a per-process virtual-memory cap and a job timeout (check the `ulimit` commands succeed before running):

```bash
(
  ulimit -v 262144 && ulimit -t 30 && ulimit -c 0 &&
  PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 timeout 60s python -m pytest -q
)
```

Here the Bash virtual memory limit is in KiB, 262,144 KiB = 256 MiB. `timeout` is the GNU/Linux utility, not Python's subprocess timeout. A restricted VM/job supervisor may supply equivalent limits. If the outer command is unavailable, rejected, or stops the suite, record a blocker and use an approved bounded job environment rather than disabling the worker limits or repeatedly retrying. The Python tests have finite input counts and fixed local commands; the job limit does not prove cleanup of arbitrary descendant processes. Do not use unbounded loops or stress workloads in this lab. A suite may be slower on a loaded system; record the environment and exact failed phase before considering a reviewed adjustment.

For inspection and static syntax verification in your workspace:

```bash
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest --collect-only -q
python -m compileall -q quantity.py fuzz_lab.py worker.py supervise.py tests
```

Run linting and type checking with the existing approved M08 configuration if available. Compilation is not a substitute for either. The test examples use straightforward functions and assertions, with ordinary test helper annotations omitted in places for readability. All required tests must be collected and passed for Linux; a platform-dependent skip is not proof of resource enforcement. A no-tests-collected result cannot satisfy the gate. The expected full suite is 60 collected cases with no skips on Linux when the job runs successfully. Treat the test runner's exit status and actual results as evidence; preserve the raw output.

### 9.3 Test inventory and independence

| Group | Purpose |
|---|---|
| Valid and rejected input table | Independent values, including zero, 100, leading zeros, empty data and invalid bytes |
| Wrong-type input and harness size | Distinguish programmer error from bytes contract and generation budget |
| Case generation | Replay identical sequences, count phases, check byte limits and isolated random state |
| Oracle negative controls | Wrong type/value, false acceptance, false rejection, unexpected exception, simulated resource failure |
| Reduction | Preserve signature, enforce cap, stop on secondary resource error |
| Campaign | Accounting and exact replay after finding |
| Process | Real worker limits and status, replay, invalid options, direct watchdog, nonzero child exit, malformed protocol |

The watchdog helper deliberately uses `time.sleep(0.5)` with a 0.1-second wait. This is not synchronization of concurrent tests (M20.07); it is a finite delay for demonstrating the timeout classification. A slow interpreter startup could also trigger the bound, so the result alone does not prove the sleep began. Nonzero exit 7 is a synthetic abnormal completion, not a segmentation fault. The invalid protocol probe produces a fixed non-JSON string. Do not extend these tests to actual exhaustion, unsafe native crashes or unreviewed commands.

**Review task:** explain why `test_resource_error` verifies classification and no reduction calls, while `test_supervised_campaign` verifies that OS limits were configured. Neither measures real peak memory or demonstrates all possible enforcement outcomes. These different evidence types must stay separate.

## 10. Failure investigation, corpus maintenance and reproducibility

A useful engineering workflow distinguishes finding, diagnosis and correction. A finding is an observation; diagnosis identifies cause; correction repairs behavior and preserves a regression. Do not conflate them. Use this procedure for a local deterministic parser:

| Step | Evidence to record | Decision |
|---|---|---|
| Establish scope | Target file/revision, interface, contract, local authorization | Run only if approved and bounded |
| Check setup | Python, pytest, OS, dependency state, resource settings | Block if required controls absent |
| Start campaign | Seed, generation mode, corpus revision, budgets | Reproducible plan |
| Observe outcome | Exact exit status, JSON, actual count, issue | Clean within scope, finding, or incomplete |
| Confirm failure | Exact input bytes, independent expected result | Product fault, oracle fault or harness fault |
| Minimize | Original and reduced inputs, signature, call count | Preserve original; prove reduced case still fails |
| Fix | Small reviewed implementation diff, regression test | No weakened assertions |
| Re-verify | Exact replay, example tests, fresh bounded campaign | Record residual risk |

Save small synthetic examples in a version-controlled test-data directory of the learner workspace. Do not save real raw inputs or credentials. Use a consistent filename or stable identifier; keep original and minimized forms separate. A corpus may include cases for exploration and cases that previously failed. A regression must remain a named assertion even if a corpus sampling policy changes. Keep useful malformed cases as well as valid samples, and remove duplicates only when they do not carry distinct evidence. Treat corpus data as data, never import or execute it. If you must transfer production defect knowledge, create a synthetic reproduction and obtain appropriate data handling approval; never upload the original confidential input to a model or public issue tracker.

**Example evidence record** (copy into your own local notes and fill actual observations, not this illustrative text):

```text
Target/revision: quantity parser / <commit>
Contract revision: Q: grammar v1
Python/pytest/OS: <actual>
Seed/mode: 123 / mixed
Corpus revision: <commit or digest>
Size/iteration/reduction limits: 32 / 308 initial / 64 additional
Worker CPU/AS/wall: <actual report and supervisor setting>
Exit status and phase counts: <actual>
Original hex / reduced hex: <actual, synthetic only>
Expected / observed: <independent contract and actual issue>
Reproduction command and status: <actual>
Regression test ID, red result, fix diff, green result: <actual>
Untested behavior, reviewer, disposition: <actual>
```

Seed and version help replay the sequence, but exact bytes are the strongest input evidence. Global state, changed corpus order, random implementation changes, hidden time, scheduling and side effects may invalidate sequence replay. A pure parser simplifies reproducibility; stateful protocols would also need the event sequence and initial state. Do not claim a seed controls concurrency schedules. See M20.05 and .07 for the prerequisite reasoning. A deterministic failure that disappears after a fix is stronger evidence than repeatedly trying random inputs until a campaign happens to be green.

## 11. Engineering trade-offs and troubleshooting

### 11.1 Common failure modes

| Symptom | Likely question | Appropriate response |
|---|---|---|
| All cases rejected | Are we reaching valid and deeper logic? | Inspect generated samples and phase counts; add structured categories and reviewed corpus |
| Many ordinary rejections reported as errors | Is the documented rejection handled correctly? | Review specific exception contract and oracle, not broad suppression |
| No findings on known bad copy | Is the oracle weak or target bypassed? | Replay known counterexample; verify variant, exact value/type and test inventory |
| Different input for same seed | Same runtime, corpus, phase and RNG calls? | Record environment; replay saved bytes |
| Wrong expected value | Did oracle mirror implementation or misunderstand requirement? | Hand-compute result and independently review oracle |
| Timeout / nonzero worker | Setup, resource cap, launch, or target behavior? | Inspect status, isolate specific safe replay; keep incomplete disposition |
| Reduction returns unchanged bytes | Is it already a fixed point or cap reached? | Read reducer flags and verify signature |
| `MemoryError` finding | Simulated or real allocation failure? | Stop; no repeat stress; inspect limits and small-input logic |
| No worker JSON | Did the child finish successfully? | Reject result; do not mark clean; inspect trusted local setup |
| Unsupported platform | Is Linux resource support available? | Use approved bounded Linux environment; do not bypass |

### 11.2 Cost and depth

Fuzz campaigns are a search problem. More cases can increase exploration but cost CPU, memory and CI time; more structured cases improve meaningful execution but may miss unknown format variations. A corpus introduces maintenance and data governance overhead. Independent models increase verification strength but also require maintenance and can share mistaken assumptions. Stop-on-first-finding simplifies investigation but can leave later cases unexecuted; after a fix, run the same campaign again. An advanced runner might deduplicate and report multiple findings, but needs robust classification, storage and quotas. The lab intentionally avoids continuous workers, unbounded corpora and parallel fuzzing.

Coverage and finding counts measure different aspects. High coverage with a weak oracle may produce false confidence. A low finding count may mean a robust target, an ineffective generator, incorrect target invocation, or a weak oracle. A high count may reflect duplicates or an oracle fault. Track executed cases, accepted/rejected counts, abnormal process outcomes, unique reviewed defects, reproducible regressions and coverage if independently measured. Never represent counts alone as a security or correctness score. Do not calculate defect-discovery probability from these correlated and deliberately structured cases.

### 11.3 Production boundary

Fuzz the smallest owned deterministic component first. It is faster, easier to isolate and easier to define an oracle for. A later integration test verifies wiring, data transport, real file or process behavior. Advanced resource and security verification requires separate authorization, environment isolation, dependency review, instrumentation and an approved workload plan. Do not extend this introductory example to live systems. A parser that passes all selected inputs is not certified secure. Runtime versions, encodings, native libraries, concurrency and environment differences introduce additional risks. The lab's Linux-specific limit configuration is not a portable memory-management standard.

## 12. Security, privacy and verification integrity

Treat all generated inputs as untrusted *data* from the parser's point of view, even when the test engineer owns the bytes. Treat the harness source, oracle, supervisor, dependencies and corpus as separate trust decisions. `shell=False` does not make arbitrary executables safe, and a temporary directory does not prevent access to other files. This lab is safe by scope: a pure local target, fixed executable, explicit allowlist, small bounded records, no external access and no descendants. A production-grade isolation architecture is not implemented here.

If AI generates a harness, inspect every call and data boundary before execution. Reject code that downloads samples from untrusted sources, runs external services, dynamically imports unknown targets, stores confidential data, changes global system settings or disables limits. Detect the common false-green patterns: `except Exception: pass`, using the parser under test as its own oracle, deleting boundary tests, skipping failing variants, reducing sample counts without disclosure, marking nonzero exit as clean, changing expected output to match a defect, or reporting a partial campaign as complete. Require red/green controls and preserve the diff. Independently review the input generator and test assertions; a convincing code explanation is not proof of execution.

If a legitimate investigation encounters sensitive data, stop and follow the applicable incident/data-handling procedure; do not paste data into AI, logs, public issue trackers or shared corpora. In this lab only tiny synthetic hex values are retained. Do not use real resource exhaustion as a verification technique. A security finding requires separate risk evaluation; a parser exception may be a correctness issue, and a crash does not establish exploitability. Maintain a clear authorization boundary and use defensively designed tests.

## 13. Industry applications and transfer

| Discipline | Owned local component | Example oracle and limit |
|---|---|---|
| Software/backend engineering | Request DTO parser or local format decoder | Reject invalid shape; preserve accepted fields; cap bytes |
| Data engineering | CSV field conversion, record schema gate | Zero preserved; invalid field rejected without unintended state; bound record count |
| DevOps/SRE | Configuration or log parser | Clear validation error; valid settings unchanged; no external command execution |
| ML engineering/MLOps | Feature input validator or artifact metadata reader | Correct shapes and ranges, reject missing values; synthetic features only |
| Generative AI/agent engineering | Local structured tool-argument validator | Only approved operation and types; invalid input cannot reach side effect; no live tool call |
| AI infrastructure | Local job metadata or resource-request parser | Bounded resource request; exact unit conversion and rejection of invalid request |

In ML systems, generated data used for parser testing is not a substitute for representative model-evaluation datasets. A semantic oracle for an LLM response can be difficult to define because outputs may legitimately vary. This lesson applies to deterministic surrounding software (serialization, schema, validation, routing, adapters) and does not establish model accuracy, fairness, prompt safety or agent reliability. Later disciplines own model evaluation, red-teaming governance, distributed infrastructure and production operational tests.

Stage-level transfer: the data-quality-and-transformation pipeline benefits from malformed-record checks; the rule-based-risk-review engine benefits from exact accepted/rejected contracts; the reusable validation library benefits from permanent regression cases; the production Python application benefits from local bounded campaigns in its test suite. Transfer the technique and evidence discipline, not a claim that those projects have already been implemented or accepted.

## 14. Independent programming exercises

Complete these in new learner-owned files within a private local workspace. For every exercise use only standard-library data generation and the approved pytest environment. Apply the same size, iteration, CPU, memory and wall-time budgets as §4.2 (smaller is acceptable when justified). Adapt the fixed local worker and oracle to the named toy component; do not create a dynamic target loader. Keep the supervisor, validated inputs, explicit resource read-back and no-descendant restriction. Run under a bounded Linux job. Do not run fuzzing if the OS limit setup is unavailable. For each submission include a contract, architecture notes, source files, test inventory, commands and observed results, one known-failure negative control, original/reduced evidence if relevant, correction and limitations. No complete solutions are given; use hints only after an independent attempt. Static checks follow the approved M08 configuration where available; record unavailable checks honestly.

### Exercise 1 — Bounded status-code parser (introductory/intermediate)

**Purpose:** independently derive grammar and boundary oracles. **Prerequisites:** §§2–6, pytest exception tests. **Files:** `status_parser.py`, `status_fuzz.py`, fixed local worker/supervisor and `tests/test_status.py`. **Problem:** accept only `b"S:"` followed by exactly three ASCII digits representing an integer from 200 through 299 inclusive. Return an exact built-in integer; malformed or out-of-range bytes raise a dedicated `RejectedStatus` exception. Other types are a programmer `TypeError`. No effects, I/O or external operations.

Representative independent examples: `b"S:200"` → 200; `b"S:299"` → 299; `b"S:199"`, `b"S:300"`, `b"S:20"`, `b"S:200\n"`, and `b"S:\xff00"` → rejection. Establish your oracle before implementing. Design a corpus containing both limits and invalid cases, then generate 100 random and 100 structured inputs with at most 32 bytes. Keep a fixed seed, record actual counts and assert exact result type. In a disposable copy introduce one off-by-one defect; show detection, restore, and replay. **Hints:** (1) define grammar separately from numeric range; (2) use full matching or explicit byte predicates; (3) do not test expected rejection by catching every `ValueError`. **Acceptance:** all listed examples, one wrong-type example, at least one known semantic defect detected, resource configuration read back, complete bounded campaign with no findings on fixed code; explain why a rejection is a pass. Cleanup disposable copies and preserve synthetic evidence. No solution borrowing during first attempt.

### Exercise 2 — Small field-list decoder (intermediate)

**Purpose:** design mutation-based generation and a meaningful semantic oracle for multi-field input. **Files:** `fields.py`, `fields_fuzz.py`, fixed worker/supervisor, `tests/test_fields.py`. **Contract:** input bytes contain one or two fields separated by a single comma. Each field is one or two ASCII digits, numeric range 0–20; return a tuple of exact integers in input order. Allow leading zeros. Reject empty fields, extra separators, signs, non-ASCII bytes, invalid ranges and more than two fields using a dedicated exception. Other types raise `TypeError`. Examples: `b"0,20"` → `(0,20)`; `b"02"` → `(2,)`; `b"20,0"` → `(20,0)`; `b"1,"`, `b"1,,2"`, `b"1,2,3"`, `b"21"` → rejection. Validate length before parsing; no allocation above small bounds.

**Tasks:** write an independent grammar/value model, choose a varied corpus (at most eight records), implement bounded insertion/deletion/replacement and structured generation; retain order in the oracle. Check exact tuple type and exact integer element types. Introduce an intentionally reversed-output copy, then a copy that silently ignores empty fields; verify both against the oracle. Save one finding as a named regression and show corrected behavior. **Hints:** (1) separators can create empty fields; (2) a sorted comparison would hide a required order; (3) keep duplicates if they are allowed by the contract. **Acceptance:** positive/boundary/invalid tests include repeated values and order; both deliberate defects detected; max case count, size and resource controls verified; all fixed cases clean in your bounded campaign; no change to independent expected results. Discuss time/space cost and generator bias. Restore originals and remove temporary files.

### Exercise 3 — Failure reduction and diagnostic accounting (intermediate/advanced)

**Purpose:** distinguish the original finding from reduced evidence and incomplete execution. **Files:** `reduce_cases.py`, `tests/test_reduce_cases.py`, fixed bounded worker/supervisor if you run the reducer as a campaign. **Problem:** write a toy pure byte function with a deliberate *simulated* `RuntimeError` when it sees the literal marker `!`; other bytes return their length. Use a model that expects the length for all inputs. Starting from `b"abc!xyz"`, implement a bounded reduction that preserves the unexpected-exception signature, never exceeds 64 additional calls, and records whether it reached a fixed point or the cap. Do not actually exhaust memory or cause a native crash.

**Tasks:** test an already minimal case, a reducible case, cap exhaustion (temporarily set a smaller test cap in a scoped fixture), and a simulated secondary resource exception; stop and record the latter. Save original and reduced bytes, confirm exact replay and explain why matching exception type is insufficient to establish common root cause. Write a separate test where expected result is wrong but no exception occurs. **Hints:** (1) only accept a candidate preserving the finding; (2) distinguish initial calls from reduction calls; (3) do not assume greedy minimization is globally minimal. **Acceptance:** expected reduced form `b"!"` for the given deterministic toy; original case preserved; counts accurate; secondary resource issue reported; zero attempts when initial finding is a resource error; independent red/green evidence. Cleanup and do not retry resource failures.

### Exercise 4 — Verification integrity and project-ready harness (advanced within this lesson)

**Purpose:** assess a generated or manually written fuzz harness rather than trusting its output. **Files:** a disposable copy of the quantity lab, `review-notes.md`, `test-integrity.md` (learner workspace only). **Problem:** a colleague claims a random campaign is clean after catching all exceptions and ignoring nonzero process statuses. Establish how that claim could be false. Do not use unsafe commands or real services.

**Tasks:** independently write a short threat/assumption model for the test system; introduce a disposable weak oracle that accepts every `ValueError` rejection and show it fails to distinguish the missing-value defect. Restore the strong oracle. Design a separate negative control for a wrong result (e.g., a valid `Q:1` returning `True`). Demonstrate how missing worker output or nonzero exit is classified using the safe fixed probes in §9. Write a test inventory and a CI-style local gate: expected number of cases, process status, presence of a valid result, no hidden skips, and explicit failure on incomplete campaign. Preserve all originals. **Hints:** (1) the exit status and finding report answer distinct questions; (2) exact type matters; (3) an unknown error is not successful rejection. **Acceptance:** evidence that each weak claim is rejected by a stronger independent check, no deleted or weakened regression, recorded resource limits and residual risks, and a clear explanation without AI. Do not implement a hosted CI pipeline here; M20.12 owns comprehensive gates.

## 15. Module project and AI-assisted coding transfer

The module project `../Projects/01-regression-property-and-failure-test-suite.md` will combine regression tests, property checks, bounded failure scenarios and test evidence. Use this lesson to supply a small input-boundary component and a defensive campaign. The downstream project specification remains the authority; the following is a transfer activity, not a replacement project brief.

Choose one pure parser/validator in an owned learner project. Define its independent contract and input limits. Select a tiny reviewed corpus. Implement at least two generation strategies and a value/exception oracle. Record a seed and exact input evidence. Demonstrate a deliberate local defect and permanent regression, then a fixed bounded campaign. Explain why malformed input rejection, semantic correctness and abnormal process completion require separate observations. Do not count a fuzz campaign as a property-based Hypothesis suite; that is next. Do not claim project completion from this lesson alone.

For AI-assisted implementation: first draft the contract, examples and budget without AI. Implement a minimal generator and oracle yourself. If AI proposes changes, inspect the diff for bypassed guards, dropped cases, hidden global RNG state and changed failure expectations. Verify collection and process outcomes independently. Run the negative controls using a disposable copy. Ask AI to critique after the independent attempt, not to replace it. Finally, change one rule (e.g., allowed upper quantity bound) and modify code and tests independently; defend why each change follows from the revised contract. Never ask an AI to operate on unauthorized targets or provide it confidential corpora.

## 16. Knowledge assessment and mastery verification

Answer without reading the code first. Then implement the independent variation and demonstrate evidence. The questions are deliberately distinct from merely recalling commands.

1. What is fuzz testing, and why is a parser a useful introductory target?
2. Define input space, harness, corpus, finding and campaign in your own words.
3. How many byte strings have length at most two? Derive the result.
4. Why is arbitrary random generation inefficient for a required two-byte prefix?
5. Distinguish syntax rejection, semantic rejection and unexpected behavior using `Q:` examples.
6. Explain why `int(b"")` is not the documented rejection in this contract.
7. How could a crash-only oracle miss an incorrect accepted value?
8. Why is `type(actual) is int` stronger than value equality alone for the quantity contract?
9. Why is a corpus seed different from a PRNG seed?
10. Explain the difference between mutation-based input generation and mutation testing.
11. Describe how feedback-guided generation differs from measuring coverage after a run.
12. Why must you preserve the exact failure bytes even when the seed is known?
13. What does a deletion fixed point establish, and what does it not establish?
14. Calculate the maximum initial target evaluations and additional reduction calls.
15. Why do both CPU and wall-time limits matter? Distinguish virtual address space and measured RSS.
16. Why can a child nonzero exit not automatically be classified as a security vulnerability?
17. What should happen when the worker cannot return a report or a memory failure is observed?
18. What independent negative controls detect a weak oracle or incomplete campaign?
19. Why do the mixed campaign's counts not estimate the probability of correctness?
20. Design a small authorized local validation campaign for an ML data boundary, including oracle, budget, replay and residual risks.

### 16.1 Answer checks (consult after attempting)

1–2: explain automatic varied input exploration with an explicit contract, separate adapter, corpus and campaign budget. 3: `1+256+65536=65793`. 4: a random prefix match is rare under the stated distribution; structured generation reaches deeper logic. 5–6: header/grammar vs quantity range; accidental base `ValueError` violates the dedicated rejection contract. 7–8: wrong result may not crash; bool/float can compare equal to int. 9–11: initial examples vs numeric RNG state; data changes vs source changes; instrumentation feedback affects generation. 12–13: runtime and generator changes can change sequence; one-byte deletion fixed point is local and signature matching is imperfect. 14: 308 initial and at most 64 extra. 15: sleeping is not CPU-intensive; virtual address space is not RSS. 16–17: distinguish setup, signal, exit and protocol failure; stop and investigate, never mark incomplete green. 18: known exception defect, semantic defect, unexpected child/protocol failure. 19: finite biased correlated sample, no exhaustive correctness guarantee. 20: assess independence, scope, budget and reproducibility rather than a memorized product name.

### 16.2 Mastery gates (proposed lesson criteria)

| Gate | Required evidence |
|---|---|
| G1 — Fundamentals | Explain taxonomy and input-space calculation without notes |
| G2 — Contract/oracle | Hand-derived table; valid, boundary, invalid and wrong-result tests; explain expected exceptions |
| G3 — Generation | Implement bounded random, structured and mutation generation; demonstrate local seed replay and limits |
| G4 — Resource controls | Show Linux worker limits, direct-child timeout classification, no uncontrolled target; distinguish scope limitations |
| G5 — Finding and correction | Both provided defects detected; exact replay; regression red/green and preserved diff |
| G6 — Reduction | Demonstrate smaller synthetic reproducer, cap and resource-error handling; distinguish local vs global minimum |
| G7 — Independent work | Complete exercises 1–4 or approved equivalent; solve a changed contract without AI and defend each assertion |
| G8 — Evidence and review | Accurate inventory/counts/status, commands, versions, synthetic corpus, limitations, remediation decision |

Critical gates G2–G6 and G8 cannot be replaced by a high quiz score. Do not mark a gate passed merely by reading or copying code. If any required check fails or is unavailable, record `NEEDS REWORK` or `BLOCKED`; remediate the matching prerequisite and perform a fresh independent attempt. Mastery requires actual learner evidence and review, not author-side sample results.

## 17. Summary and subsequent progression

Fuzzing automatically explores data inputs, but its value depends on the target, generation distribution, oracle, reproducibility and resource boundaries. Normal rejection is correct when the contract says so. Unexpected exceptions, false acceptance, false rejection, wrong values and incomplete process executions are separate findings or verification failures. The right response is to preserve exact evidence, reproduce, minimize where safe, repair the root cause and retain a meaningful regression. A finite clean campaign and even high coverage do not prove the absence of defects.

The core implementation used only owned synthetic Python code, a static corpus, bounded input generation, an independent semantic oracle, a replay/reduction mechanism and a Linux process supervisor. Feedback-guided tooling was introduced conceptually and remains deferred. The subsequent lesson is `10-property-based-testing-with-hypothesis-and-invariants.md` in the same subcategory. It develops property design, framework-driven generation, shrinking and reproducible invariants; do not skip the present mastery check before moving on.
