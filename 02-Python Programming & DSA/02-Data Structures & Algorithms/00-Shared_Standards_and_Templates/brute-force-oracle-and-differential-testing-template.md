# Brute-Force Oracle and Differential Testing Template

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Parent stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `brute-force-oracle-and-differential-testing-template.md` — F04 (04/15) |
| Audience | DSA beginners who have studied the preceding Python programming stage |
| Learning level | Beginner → independent verification → advanced engineering application |
| Edition | v1.0 review candidate |

## 1. Purpose, scope and learning outcomes

An optimized algorithm often performs less obvious work than a direct solution. This makes it harder to decide whether its result is correct. A brute-force oracle is a deliberately simple reference computation used to determine expected results for manageable inputs. Differential testing compares independently implemented computations on equivalent inputs and investigates disagreements. Together, these practices help detect defects in algorithms that appear correct on familiar examples but fail on unexpected inputs.

For example, suppose you implement a fast algorithm to detect duplicate identifiers in a batch. You test `[1, 1]` and `[1, 2]`, and both pass. Is that enough? What about `[2, 4, 2]`, a list of zeroes, an empty list, or repeated negative numbers? Instead of manually calculating thousands of answers, you can build a small, direct reference, generate valid inputs, compare outcomes, and retain a reproducible record when a difference appears.

The goal is **not** to replace correctness proofs, to deploy slow reference algorithms indiscriminately, or to make testing produce a guarantee it cannot support. The goal is to make verification independent, systematic, reproducible and appropriately bounded. This file owns the oracle and differential-test evidence record. F02 owns the design and proof record; F03 owns performance measurement; F05 owns detailed cost reasoning; F12 owns the general Python implementation and test record. Link those artifacts instead of duplicating them.

### 1.1 Observable learning outcomes

After initial study, you should independently be able to:

1. Explain the difference between a test oracle, brute-force baseline, optimized candidate, comparator and test generator.
2. Derive a direct reference from a contract without copying the candidate's logic, and check the reference against manually established expected results.
3. Choose deterministic boundary cases, exhaust a small domain and generate diverse seeded inputs.
4. Compare complete observable behavior, including output type, mutation and applicable exception behavior.
5. Save a failing input, reproduce the failure, reduce it, identify the cause, fix it and preserve a regression test.
6. Introduce a deliberate defect in an isolated practice implementation and demonstrate that unchanged tests detect it.
7. Explain the limits of test agreement, finite coverage, randomized testing and mutation experiments.

At later revisits, adapt the method to multiple valid outputs, stateful data structures, numerical tolerances and approximate retrieval. These advanced applications are previews, not entry-level prerequisites.

### 1.2 Prerequisites and curriculum ownership

| Owner | Skill reused or developed | Readiness check |
|---|---|---|
| Stage 1, 01 Computational Thinking and Program Design | Contracts, traces and assumptions | State the valid inputs and outputs of a simple search. |
| Stage 1, 02–04 Python Core Language, Control Flow and Functions | Lists, equality, loops, functions, copying | Explain why two variables can refer to the same list. |
| Stage 1, 06 Exceptions Validation and Resource Management | Invalid inputs and explicit exceptions | Distinguish a contract violation from a wrong answer on valid input. |
| Stage 1, 09 Testing and Systematic Debugging | Known answers, minimal reproduction and regression | Write one normal and one boundary test with independent expected values. |
| Stage 1, 14 Standard Library Toolkit; 20 Advanced Testing and Test Architecture | Random generators, properties, isolation | Explain a seed and why an assertion must check the result. |
| DSA 01 Complexity and Big-O; 02 interview/correctness; 03 Python toolkit | Cost bounds, proof and DSA test harnesses | Initially compare one scan with all-pairs enumeration; revisit formal treatment at its owner. |
| DSA 04 onward | Apply the record to new algorithms | Build a reference appropriate to each contract. |

The module's shared standards are used throughout the stage. The initial orientation needs only basic loops, lists and tests; full mastery of graph algorithms, DP, advanced testing libraries or performance tooling is not required. The recommended foundational practice sequence is F02 → F05 → F12 → F04 → F10 → F03, even though these files are authored in original project-tree order. Use the simple cost model and self-contained lab below while other templates are being developed.

If you cannot predict a simple nested loop, revisit Stage 1 control flow before writing the oracle. If you cannot explain why a known answer is correct, revisit contracts before adding random tests. If you can execute tests but cannot diagnose an intentional failure, revisit systematic debugging. Do not confuse completion of this authored guide with demonstrated learner competence.

## 2. Fundamental concepts

### 2.1 The contract is the starting point

A contract specifies what inputs are permitted and what outputs or observable effects are required. It also identifies whether input mutation, exceptions, output ordering and ties are allowed. Tests cannot decide correctness without knowing which behavior is intended.

Consider a function that returns whether two distinct positions in an ordinary list of integers contain the same value. It must return a Boolean and leave the list unchanged. Empty lists are valid and return `False`. Under this contract, `True` and the integer `1` are not interchangeable return values, even though Python considers them equal with `==`. The result's type is part of the specification.

If another function instead returns the first duplicate's index, its output contract is different. Testing it against a Boolean detector is not meaningful until the comparison rule reflects the new specification. A reference must answer the same question as the candidate.

### 2.2 Oracle, brute force, candidate and comparator

| Term | Meaning | Duplicate-detection example |
|---|---|---|
| Test oracle | A procedure or information used to judge whether observed behavior is acceptable | A manually known Boolean or a justified reference calculation |
| Brute force | A direct method that examines the relevant possibilities rather than relying on an optimization | Compare all pairs of distinct indices until finding equality |
| Reference implementation | Executable computation chosen as a baseline for expected behavior | `duplicate_brute` |
| Candidate | Implementation under evaluation | `duplicate_seen` |
| Comparator | Rule used to decide whether outcomes agree under the contract | Exact Boolean identity and unchanged input |
| Test generator | Procedure that creates valid or intentionally invalid cases | Cartesian products, fixed cases, local seeded generator |
| Counterexample | A valid input demonstrating that a universal behavioral claim is false | `[2, 4, 2]` for an unsorted adjacent-only scan |
| Regression test | A persistent check that guards against recurrence of a previously identified defect | Require `True` on `[0, 0]` after a zero-handling fix |

A brute-force reference is one kind of oracle, not the definition of an oracle. A manually known answer, an exact mathematical formula, a specification checker or a trusted small simulation can also be useful. An oracle is not infallible; it may misunderstand the contract, implement the wrong enumeration or use incorrect numerical assumptions.

An ordinary known-answer test asks whether an observed result equals a particular expected value. A differential test obtains one or more observations from different computations on the same conceptual input. A property test checks a necessary behavioral rule across inputs. A metamorphic test compares related executions, such as reversing a list and expecting duplicate existence to stay unchanged. These methods complement rather than replace one another.

### 2.3 Why direct enumeration helps

For the duplicate predicate, define a witness as a pair of indices `i < j` with equal values. A direct algorithm loops over all such pairs. Every successful comparison proves a valid witness exists; if no equality is found, every possible pair was considered. The reference is easier to inspect because its control flow follows the definition closely.

For `[2, 4, 2]`:

| Pair | Values | Equal? | Consequence |
|---|---|---|---|
| (0, 1) | 2, 4 | No | Continue |
| (0, 2) | 2, 2 | Yes | Return `True` |
| (1, 2) | 4, 2 | Not reached | Early return is permitted |

For `[2, 4, 6]`, all three pairs differ, so return `False`. For an empty or singleton list, there are no distinct-index pairs, so return `False` without performing a comparison.

The candidate instead tracks values already encountered. When the current value is already in the set, an earlier position has the same value. This is a different computational strategy from enumerating index pairs. Independently deriving the reference reduces the risk that an off-by-one error, invalid optimization or state update bug is duplicated in both algorithms.

Independence is a design goal, not a statistical guarantee. The reference and candidate may still share a misunderstanding of the contract, a language bug, shared helper or environmental failure. Establish known answers without consulting either function, and reason about the oracle itself.

### 2.4 Proof, testing and measurement answer different questions

| Method | Question answered | Important limitation |
|---|---|---|
| Correctness proof (F02) | Why should the algorithm satisfy the contract for every permitted input under the stated model? | The actual code and model must match the proof. |
| Known-answer testing | Does the implementation meet independently determined outcomes on chosen inputs? | Only observed cases are checked. |
| Differential testing | Do implementations agree under the comparator on tested inputs? | Agreement may hide common defects; disagreement needs diagnosis. |
| Exhaustive bounded testing | Does the implementation agree on every input in a precisely defined finite test domain? | The domain may be much smaller than the contract. |
| Benchmarking (F03) | What resources were observed for a given workload and environment? | Performance is not evidence of semantic correctness. |

A failed valid case can refute an implementation's universal correctness claim. Passing thousands of tests cannot by itself establish correctness over an unbounded input domain. Exhaustive testing can cover a truly finite specification domain if every admissible input and relevant state is actually checked with a sound oracle; the small teaching domain in this file is not the full specification. A proof establishes a mathematical implication under its assumptions; it does not automatically establish that a particular implementation or runtime environment is flawless.

## 3. Step-by-step verification workflow

```text
F11: problem ID + source + contract
                 |
      F02: direct reference and candidate design
                 |
       known-answer checks on BOTH methods
                 |
   fixed / exhaustive / seeded / adversarial inputs
                 |
         independent equivalent input copies
                 |
        +--------+---------+
        |                  |
      oracle            candidate
        |                  |
        +------ comparator+
                 |
           agree? ---- no ----> save exact mismatch
              |                 reproduce and reduce
             yes                diagnose against contract
              |                 fix and retain regression
              +<--------------- rerun unchanged suite
              |
     evidence + limitations + F15 error/review record
```

### 3.1 Step 1 — Freeze the comparison contract for the test

Use one stable problem ID. Write the input domain, output type, mutation policy, ordering/tie rules and valid exception behavior. Identify which interface is being tested: an internal algorithm core assuming valid inputs or a checked public boundary. Do not compare an unchecked core on an invalid input and then treat its accidental behavior as the contract.

For a pure list operation, observable effects include the returned value and the final input contents. For a mutating operation, the final state is part of the result; compare it to the required postcondition. For a stateful queue, the sequence of returned values and state after each action are observable. For a nondeterministic algorithm, exact output equality may be inappropriate; later sections discuss acceptance rules. If the requirement changes, update the contract and expected outcomes transparently, rather than weakening checks to make failing code appear to pass.

### 3.2 Step 2 — Derive and validate the oracle

1. Restate the problem as directly as possible. For duplicates, ask whether a valid witness pair exists.
2. Identify all permitted possibilities and enumerate them without skipping a valid candidate.
3. Explain why every reported result is allowed and why all necessary cases are considered. Include termination.
4. Select small manually checked cases before running the reference. Include both positive and negative results.
5. Avoid relying on the candidate, its output or its optimization-specific helpers to generate expected answers.
6. Keep the reference small and inspectable. Review it again whenever the specification changes.

For optimization problems, enumerate feasible solutions and compute their objective; for example, enumerate small subsets and choose the best feasible score. The enumeration must include the empty subset if allowed, handle ties according to the contract, and never compare infeasible solutions as though they were valid. Do not enumerate arbitrary unbounded combinations: choose a safe domain based on the complexity of the reference.

### 3.3 Step 3 — Define the comparator before testing

For this Boolean task, compare exact type and value. In Python a Boolean is a singleton, so `assertIs(actual, expected)` is appropriate once the expected value is known to be `True` or `False`. `assertEqual(1, True)` alone would accept an integer incorrectly. Check each implementation's input separately against the original snapshot.

For sorted output, order may be a requirement; comparing sets could silently ignore missing duplicates or incorrect order. For an unordered collection of results with duplicate multiplicities, compare multisets rather than sets. When several distinct optimal answers are valid, validate feasibility and objective value rather than insisting on the reference's witness. Compare exception classes and required post-failure state, not incidental error message wording unless specified.

Do not apply normalization that erases a defect. Sorting both outputs is correct only when order has no semantic meaning. Converting lists to sets is correct only when multiplicity also has no meaning. For nested mutable objects, a shallow list copy does not isolate shared inner objects. Construct separate equivalent fixtures or use an appropriate deep copy if the data contract supports it. A deep copy can itself be inappropriate for resources, handles or identity-sensitive objects; use contract-aware fixture construction.

### 3.4 Step 4 — Build complementary test layers

**Layer A: deterministic known answers.** Start with cases you can verify by hand: empty, singleton, no match, adjacent match, separated match, negative values, repeated zero, late match, all equal. Test extremes only when within the allowed domain. Invalid inputs belong to the checked boundary. Record an explicit expected result, not an answer generated by the candidate.

**Layer B: exhaustive small domain.** Select a finite alphabet and maximum length. If the alphabet has three values `{-1, 0, 1}`, there are `3^n` lists of length `n`: each position independently admits three choices. The empty list is the single length-zero list. Test all lengths 0 through 6:

| Length | Number of lists |
|---:|---:|
| 0 | 1 |
| 1 | 3 |
| 2 | 9 |
| 3 | 27 |
| 4 | 81 |
| 5 | 243 |
| 6 | 729 |
| Total | 1,093 |

The geometric sum is `(3^7 - 1) / (3 - 1) = 1093`. This is exhaustive within the specified alphabet and length bound, not all Python integers or all list lengths. The alphabet exercises zero, signed values and repeated values naturally. It cannot exercise every large-integer behavior, collision pattern or longer input distribution. At length 12 alone, the same alphabet produces 531,441 lists, showing why finite-domain size needs deliberate control.

`itertools.product` generates tuples of combinations; `list(items)` creates the ordinary list needed by the contract. Iterate rather than storing all generated cases at once. The input list and the reference's working state still require memory.

**Layer C: seeded generated cases.** Use a local `Random(42)` instance so other modules' use of global randomness does not change your generator state. Vary length and value range: a small range often produces many duplicates; a wide range tends to produce more distinct values. The lab uses 500 trials, lengths 0–40 and three possible radii. These distributions are teaching choices, not a representative sample of every production workload. Preserve the generator, seed, trial number, runtime version and actual input. A seed alone is insufficient across changes in the generator, interpreter or execution order.

**Layer D: targeted adversarial inputs.** A randomly chosen case is not guaranteed to exercise suspected failure paths. Deliberately create all-distinct values, all-equal values, early and late duplicates, large integers, and collision-heavy data where relevant. For CPython integers, multiples of `sys.hash_info.modulus` provide a useful collision example under the numeric hash rules. Equal hashes do not mean equal integers; a candidate that stores hashes instead of values can be wrong. The chosen cases are deliberately small; the purpose is checking semantics, not overwhelming the system.

**Layer E: properties and metamorphic relations.** A property is a statement that must hold under a contract. The duplicate predicate is invariant under any permutation of values because equality between two distinct positions is preserved. Reversal is one such permutation. Adding the same integer constant to every value preserves equality and inequality for exact integers. These relations can detect order dependence or special-value handling mistakes. They are not complete: a function returning `False` on every input satisfies both invariance relations. Add anchored known answers such as `duplicate([0, 0]) is True` to prevent that particular false confidence. If inputs were bounded machine integers with overflow, the shift relation would need a different analysis; do not generalize it blindly.

**Layer F: regression and negative control.** Preserve exact failing inputs as tests with independently justified results. Then deliberately introduce a defect in a separate practice candidate and verify the existing tests fail. Restore the correct candidate and rerun the same suite. This checks sensitivity to a selected fault, not all faults. Do not change the oracle, assertions or test data to manufacture a successful negative control.

### 3.5 Step 5 — Bound execution cost

An oracle may be intentionally slow. On a length-`n` all-distinct list, pair enumeration performs `n(n-1)/2` comparisons, or 3,160 when `n=80`. Under bounded-size comparison and indexing assumptions its worst-case work is Θ(n²), with constant auxiliary index state. The set scan uses up to `n` stored values; under expected constant-time hashing/membership and amortized growth its all-distinct expected work is Θ(n), but pathological collisions may cause quadratic work. Arbitrary-precision integer comparison and hashing also depend on operand size. F05 develops cost models in depth.

For the exhaustive layer the total worst-case number of pair comparisons is `sum(3^n * n(n-1)/2 for n=0..6) = 13,941`; many actual cases return earlier. For 500 random trials of length at most 40, a loose upper bound is 500 × 780 = 390,000 comparisons. This is a work bound for the oracle, not an elapsed-time guarantee or a bound on the whole harness. Copying lists and generating inputs add work. The example deliberately avoids reference execution on very large inputs.

For later large workloads, use exact references on tractable subsets, independently established large known answers or mathematically justified invariants. Label the scope clearly. A subset check cannot certify a global top-k result unless the comparison contract and sampling design justify that claim. Use time and memory budgets, isolated processes and recorded timeout outcomes for risky or untrusted implementations. The local lab has bounded iteration and synthetic data; it is not a general sandbox for arbitrary code.

### 3.6 Step 6 — Investigate disagreement and reduce the input

A mismatch is a signal, not an automatic conviction of the optimized implementation. Ask: did both functions receive the same conceptual input? Did one mutate a shared fixture? Are both using the same contract? Is the comparator correct? Is the oracle correct? Is a difference caused by nondeterminism, floating point, invalid input or environment? Reproduce the case using independent copies before deciding.

Record the actual input, observed expected/reference and actual outcomes (including exceptions if applicable), seed and trial, code revision, interpreter and command. Record the initial cause as a hypothesis until you can support it by a trace or another check. Capture the full failing input before reducing it.

Reduction means simplifying an input while preserving the relevant failure. Try deleting one element at a time; retain the deletion only when the new input still satisfies the contract and reproduces the same mismatch. Repeat until no single deletion works. This greedy reduction is not a universal minimum finder; it may stop at a locally irreducible input. More sophisticated shrinkers can try smaller values, structured changes and different deletion orders. A smaller input with a different exception is not necessarily a valid reproduction of the original defect.

Once the cause is understood, change the implementation, not the expected answer unless the specification itself was demonstrably wrong. Store the reduced case and original case when they exercise useful distinct conditions. Run the new regression test and the entire suite. Link the error and next practice task to F15. Avoid relying solely on a test that happens to pass after the fix; verify that the test could detect the earlier failure.

## 4. Reusable blank differential-testing record

Copy the following form into your own practice evidence workspace. Keep this master template unchanged. R means required; O means optional. For an inapplicable field use `N/A — reason`; for unknown evidence use `Pending — owner — next check`. Executed claims require runtime/environment and a code revision or hash. For a failed test, preserve the real observation rather than replacing it with an anticipated result. A record may remain `draft`, `checked`, `blocked` or `approved` according to available evidence; approval requires an authorized review and is not implied by a passing suite.

```markdown
# Oracle and Differential Testing Record — [title]

## A. Identity and contract (R)
- Problem ID / schema version:
- Author / date / record status:
- Problem record and contract reference (F11):
- Valid input domain, bounds and assumptions:
- Required output type, semantics, order and ties:
- Mutation/state and exception policy:
- Core vs public boundary under test:
- Design/proof reference (F02):

## B. Oracle and candidate (R)
- Oracle algorithm and artifact/revision:
- Why the oracle follows the specification:
- Completeness of enumeration / termination:
- Independent known-answer checks on oracle:
- Candidate algorithm and artifact/revision:
- Shared dependencies/assumptions and independence risks:
- Reference cost model and bounded execution budget:

## C. Comparison rule (R)
- Input isolation / fixture strategy:
- Comparator and allowed normalization (with rationale):
- Type, ordering, multiplicity, mutation and exception checks:
- Numeric tolerance / approximate acceptance rule (if applicable):
- Nondeterminism/state/environment controls (if applicable):

## D. Test plan and case evidence (R)
| Case ID / layer | Exact input or generator reference | Independent expected output or relation | Actual / status | Evidence |
|---|---|---|---|---|
| Fixed | | | | |
| Boundary | | | | |
| Adversarial | | | | |
| Invalid (boundary only) | | | | |
- Exhaustive domain, enumeration and expected count:
- Random generator, seed, distribution, trial count and input limits:
- Property/metamorphic relation and justification (O):
- Stateful operation sequences and model (O):
- Additional large-input validation (O):
- Uncovered cases or exclusions:

## E. Reproduction and defect triage (R; N/A if none)
- Failure ID / observed symptom / exact original input:
- Seed / trial / generator revision (if applicable):
- Oracle result / candidate result / exception or state evidence:
- Runtime / dependencies / platform / code hash / command:
- Reproduced? Evidence:
- Reduced input, method and preserved failure signature (O):
- Hypothesized cause / verified root cause and supporting trace:
- Corrective code change / revision:
- Regression test ID / expected answer and independent rationale:
- Error-log reference (F15):

## F. Execution and review (R)
- Test artifacts and code revision/hash:
- Runtime / environment / dependency versions:
- Reproduction command and actual exit status:
- Fixed, exhaustive, randomized, adversarial and invalid checks:
- Raw log or embedded execution evidence:
- Negative-control defect and observed sensitivity (O):
- Restored candidate and complete suite re-run:
- Remaining uncertainty / limits of evidence:
- Reviewer (O) / verification method / decision / next action:
- Links to F05 cost, F12 implementation/tests, F13 readiness:
- F03 benchmark reference if performance is decision-relevant (O):
```

### 4.1 How to use the record effectively

A and B establish that both programs answer the same question and that expected values are independently justified. C defines what agreement means before any outcome is seen. D captures the breadth of verification, including domain and generator, rather than a bare count. E turns a mismatch into a reproducible engineering issue. F records what actually happened and limits the conclusion.

For small practice problems, keep the form concise and link code and logs rather than copy long outputs into every record. For a high-risk change, retain input corpus versions, environment configuration, independent reviewer findings and an approved regression history. Do not put confidential assessment data or real customer information into a test corpus. Use authorized synthetic inputs and redact sensitive logs. For an AI-assisted implementation, label the assistance, inspect the changes, run unchanged independent tests, and reimplement or defend the solution without AI before claiming independent mastery. Do not allow an agent to delete failing cases, change tolerances without justification, or substitute mocks for the algorithm under test.

## 5. Completed record — DSA-DEMO-001

This is an authored, executed teaching example, not an independently completed learner submission. Its input and output contract is the same as F02 and F03; the six invalid cases include the custom list subclass rejected by F02's explicit boundary.

### A. Identity and contract

- Problem ID: `DSA-DEMO-001`; schema: F04 v1.0; date: 15 December 2026.
- Author: instructional demonstration; record status: `checked` for the local test scope, not formally approved.
- Source: original shared-standards teaching problem, not a third-party assessment item. F11 practice record to be linked when authored.
- Input: finite ordinary Python list of exact integers (not `bool`, not custom list subclasses), stable throughout the operation. Negative values and zero are permitted; no sortedness required.
- Output: exact Boolean, `True` if there exist `0 <= i < j < n` with equal values, else `False`. Input remains unchanged. No indices, count, or tie rule required.
- Internal cores assume valid input. The public wrapper rejects input outside the exact-list/exact-int contract with `TypeError`. No maximum length is asserted by the core; the lab separately limits generated input lengths.
- Design/proof: `algorithm-template-and-correctness-proof-template.md` (F02), `DSA-DEMO-001`.

### B. Oracle and candidate

The oracle `duplicate_brute` loops over every valid index pair and returns on the first match. Every positive result has a witness and every negative result follows exhaustion. Finite loops terminate. The candidate `duplicate_seen` stores all previously encountered values until a repeat occurs; its invariant is explained in F02. Neither uses the other to compute the answer. Shared assumptions include Python integer equality, ordinary list behavior and the contract itself. Pair enumeration is limited to small test inputs. Complexity is modeled in §3.5 rather than inferred from test runtime.

### C. Comparison and isolation

Both implementations receive distinct shallow copies of the original list. This is sufficient because the list's members are immutable exact integers. Require exact Boolean results and equal final list contents. `assertIs` checks the known Boolean singleton rather than allowing numeric equivalence. Known answers also exercise the checked boundary. Invalid-input tests assert `TypeError` on that boundary only. The task is deterministic; no tolerance or output normalization is needed. Final-state checking does not prove the absence of transient mutation; the implementation and proof are also reviewed for that requirement.

### D. Test plan and completed coverage

| Fixed ID | Input | Independently expected | Reason |
|---|---|---|---|
| K01 | `[]` | `False` | No positions |
| K02 | `[0]` | `False` | One position |
| K03 | `[2,4,2]` | `True` | Positions 0 and 2 |
| K04 | `[2,4,6]` | `False` | All unequal |
| K05 | `[-1,0,-1]` | `True` | Positions 0 and 2 |
| K06 | `[0,0]` | `True` | Positions 0 and 1 |
| K07 | `[3,3,3]` | `True` | At least one equal pair |
| K08 | `[1,2,3,1]` | `True` | Positions 0 and 3 |

Each known-answer case checks the oracle, candidate and wrapper independently, with separate copies. All eight passed on the restored candidate. Invalid cases: `None`, `(1, 2)`, `[True, 1]`, `[1, '1']`, `[[1]]`, and an ordinary subclass instance `CustomList([1])`; all six were correctly rejected by the checked boundary.

| Layer | Defined coverage | Restored run |
|---|---|---|
| Exhaustive | Alphabet `(-1, 0, 1)`, lengths 0–6, 1,093 lists | Passed |
| Seeded | `Random(42)`, 500 lists, lengths 0–40, radii 2/50/1000 | Passed |
| Adversarial | Seven lists: distinct, all zero, early/late repeat, large integers, distinct colliding hashes, colliding hashes with duplicate | Passed |
| Metamorphic | Five base lists, reversal and integer shift by 11, one anchored duplicate check | Passed |
| Regression | Original `[9,0,4,0,8]` and reduced `[0,0]` | Passed |

These case groups may overlap. Seven test methods is the runner count; it is not the number of distinct test inputs. The negative-control run intentionally stops at the first failing assertion in several test methods, so its executed generated-case count need not equal the successful run's count. No coverage percentage over the full input domain is claimed.

### E. Defect and regression record

- Failure ID: `DSA-DEMO-001-ZERO-MUTANT` (intentionally planted in a separate candidate, not discovered in a production system).
- Initial input: `[9, 0, 4, 0, 8]`; reference `True`, faulty candidate `False`.
- Reduced input: `[0, 0]`; reference `True`, faulty candidate `False`.
- Cause: the mutant uses `if x != 0 and x in seen:`. The additional nonzero guard incorrectly suppresses detection when the repeated value is zero. Zero is valid and must not be excluded.
- Trace: at index 1 of `[0, 0]`, `seen` contains zero but the guard `x != 0` is false; no return occurs and the function eventually returns `False`.
- Repair: restore the candidate that checks `if x in seen:` without a zero exclusion. Both original and reduced cases must yield `True`. The regression method checks both.
- Reduction method: single-element deletion with an unchanged mismatch predicate. Starting with the five-element input, delete 9, then 4, then 8. The result is deletion-irreducible. In this contract, no empty or singleton list can contain a duplicate, so `[0, 0]` also has minimum possible length for this particular defect.
- The lab predefines the regression test so the same complete suite can be run before, during and after fault injection. In an actual newly discovered bug, first save the observation, add the regression against the faulty revision and then repair it.
- F15 learning action: test special values explicitly, inspect added guards for unstated preconditions, and independently solve a different duplicate/frequency variant. Learner reattempt pending.

### F. Execution and decision

The executable script and observed output appear in §6. Seven test methods passed on the original and restored candidate. The deliberate mutant produced seven failure reports across six methods (the known-answer method reported two failing subtests). The invalid-boundary method still passed. The restored candidate then passed the unchanged full suite again. This verifies sensitivity to the planted zero-handling defect; it does not demonstrate detection of every conceivable bug. No benchmark is needed for this correctness record; use F03 for resource comparison. Cross-interpreter behavior, external deployment, optional property-testing packages and actual learner mastery are not established by this local example.

## 6. Practical Python lab — independent oracle, fault injection and regression

### 6.1 Setup and execution

Use an isolated practice directory. Save the following entire Python block as `dsa_differential_lab.py`. The lab uses only Python's standard library; no external package installation, network or private data is required. It uses modern type-annotation syntax (Python 3.9+ syntax for built-in generic types); the demonstrated runtime is CPython 3.13.5. Compatibility beyond the executed environment is not claimed.

Run `python --version` and then `python dsa_differential_lab.py` (use your environment's Python command if different). Record the runtime and revision. The test runner returns nonzero on failure. Run the optional fault experiment with `python dsa_differential_lab.py --mutant`; a failure is the intended outcome. Do not add an automatic ignore-failure command to a normal CI pipeline. Next run `python dsa_differential_lab.py --reduce` to see the counterexample reduction. Finally run `python dsa_differential_lab.py` again; this uses the original candidate because each invocation is a separate process. The mutant is an explicitly selected demonstration, not an alteration to the default implementation.

```python
from itertools import product
from random import Random
import sys
import unittest


def duplicate_brute(values: list[int]) -> bool:
    """Independent reference: examine every pair of distinct positions."""
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    """Candidate: maintain the set of previously processed values."""
    seen: set[int] = set()
    for x in values:
        if x in seen:
            return True
        seen.add(x)
    return False


def mutant_skip_zero(values: list[int]) -> bool:
    """Deliberately incorrect candidate; use only in the negative control."""
    seen: set[int] = set()
    for x in values:
        if x != 0 and x in seen:
            return True
        seen.add(x)
    return False


# Replace only the candidate, not the oracle, comparator or tests.
CANDIDATE = duplicate_seen


def checked_duplicate(values: list[int]) -> bool:
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected an ordinary list of exact integers")
    return CANDIDATE(values)


def mismatch_for_zero_mutant(values: list[int]) -> bool:
    return mutant_skip_zero(values.copy()) is not duplicate_brute(values.copy())


def reduce_by_deletion(values: list[int]) -> list[int]:
    """Reduce a known mismatch while preserving the valid-list contract."""
    current = values.copy()
    if not mismatch_for_zero_mutant(current):
        raise ValueError("starting input must reproduce the mismatch")
    while True:
        for i in range(len(current)):
            smaller = current[:i] + current[i + 1:]
            if mismatch_for_zero_mutant(smaller):
                current = smaller
                break
        else:
            return current


class DifferentialTests(unittest.TestCase):
    def compare(self, values, context):
        reference_data = values.copy()
        candidate_data = values.copy()
        expected = duplicate_brute(reference_data)
        actual = CANDIDATE(candidate_data)
        message = (f"{context}; input={values!r}; "
                   f"expected={expected!r}; actual={actual!r}")
        self.assertIs(type(expected), bool, message)
        self.assertIs(type(actual), bool, message)
        self.assertIs(actual, expected, message)
        self.assertEqual(reference_data, values, message)
        self.assertEqual(candidate_data, values, message)

    def test_known_answers(self):
        cases = [([], False), ([0], False), ([2, 4, 2], True),
                 ([2, 4, 6], False), ([-1, 0, -1], True),
                 ([0, 0], True), ([3, 3, 3], True),
                 ([1, 2, 3, 1], True)]
        for values, expected in cases:
            for fn in (duplicate_brute, CANDIDATE, checked_duplicate):
                with self.subTest(values=values, function=fn.__name__):
                    data = values.copy()
                    self.assertIs(fn(data), expected)
                    self.assertEqual(data, values)

    def test_invalid_boundary(self):
        class CustomList(list):
            pass
        for bad in [None, (1, 2), [True, 1], [1, "1"], [[1]], CustomList([1])]:
            with self.subTest(value=bad):
                with self.assertRaises(TypeError):
                    checked_duplicate(bad)

    def test_exhaustive_small_domain(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                self.compare(list(items), f"exhaustive n={n}")

    def test_seeded_cases(self):
        rng = Random(42)
        for trial in range(500):
            n = rng.randrange(41)
            radius = rng.choice([2, 50, 1000])
            values = [rng.randint(-radius, radius) for _ in range(n)]
            self.compare(values, f"seed=42 trial={trial} radius={radius}")

    def test_adversarial_cases(self):
        modulus = sys.hash_info.modulus
        cases = [list(range(80)), [0] * 80,
                 [7, 7] + list(range(8, 86)), list(range(79)) + [0],
                 [-(2**100), 2**100, -(2**100)],
                 [i * modulus for i in range(40)],
                 [i * modulus for i in range(40)] + [0]]
        for i, values in enumerate(cases):
            self.compare(values, f"adversarial case={i}")

    def test_metamorphic_properties(self):
        # Both transformations preserve the original duplicate predicate.
        for values in [[], [0], [5, -1, 0, 5], [5, -1, 0], [0, 0]]:
            original = CANDIDATE(values.copy())
            self.assertIs(type(original), bool)
            self.assertIs(CANDIDATE(values[::-1]), original, values)
            self.assertIs(CANDIDATE([x + 11 for x in values]), original, values)
        # Unlike pure equivalence properties, this is an anchored guarantee.
        self.assertIs(CANDIDATE([0, 0]), True)

    def test_regression_zero_duplicate(self):
        for values in ([9, 0, 4, 0, 8], [0, 0]):
            data = list(values)
            self.assertIs(CANDIDATE(data), True, values)
            self.assertEqual(data, list(values))


if __name__ == "__main__":
    if sys.argv[1:] == ["--reduce"]:
        initial = [9, 0, 4, 0, 8]
        reduced = reduce_by_deletion(initial)
        print(f"initial={initial!r}")
        print(f"reduced={reduced!r}")
        print(f"oracle={duplicate_brute(reduced)!r}")
        print(f"mutant={mutant_skip_zero(reduced)!r}")
        print(f"fixed={duplicate_seen(reduced)!r}")
    else:
        if sys.argv[1:] == ["--mutant"]:
            CANDIDATE = mutant_skip_zero
            sys.argv.pop()
        unittest.main(verbosity=2)
```

### 6.2 Read and explain the code

| Part | Responsibility |
|---|---|
| `duplicate_brute` | Nested loops follow the mathematical witness definition. `j` starts at `i + 1` so a value never matches itself. |
| `duplicate_seen` | Maintains the set of earlier values, checks membership before insertion and returns only after an actual duplicate. |
| `mutant_skip_zero` | Deliberately incorrect candidate; isolates one wrong assumption for the negative control. |
| `CANDIDATE` | Test injection seam; normal runs select the correct function. The oracle and expectations never depend on it. |
| `checked_duplicate` | Enforces the exact-list/exact-int boundary before delegating. Type annotations alone do not enforce it. |
| `compare` | Creates isolated copies, evaluates both methods, checks exact Boolean types and identity, checks final input contents, and supplies case context on assertion failure. |
| `test_known_answers` | Verifies both computations and the public wrapper against independently known values. `subTest` distinguishes failing inputs/functions. |
| `test_exhaustive_small_domain` | Enumerates every list in the stated finite domain. |
| `test_seeded_cases` | Generates varied lengths and value ranges with a local seeded generator; includes the trial and exact input in comparison failure messages. |
| `test_adversarial_cases` | Targets deliberate input families that ordinary generation may miss. |
| `test_metamorphic_properties` | Checks reversal and additive-shift invariance, plus an anchored truth. |
| `test_regression_zero_duplicate` | Guards both original and reduced failing inputs. |
| `reduce_by_deletion` | Tries smaller lists until no one-element deletion preserves the mismatch. Each successful deletion decreases length, so the process terminates. |

`unittest` methods beginning with `test_` are discovered by its runner. The helper `compare` is not itself a test method. Test-runner assertions remain ordinary method calls; do not replace actual public validation with an `assert` statement that can be disabled by optimization. `CustomList` intentionally violates the exact type contract, and the invalid calls are intentionally outside the annotation's expected input type. Static type checking of these deliberately invalid test calls is not asserted.

The comparator logs full values for this bounded, synthetic task. For a candidate that raises unexpectedly, the runner records an error and traceback rather than a Boolean mismatch; retain the test input as well. In a production harness, explicitly wrap each invocation with outcome capture (value or exception, type, relevant state and exact input), bound execution, and distinguish infrastructure errors from algorithm differences. The example is deliberately small and not a general arbitrary-code runner.

### 6.3 Actual local execution

Environment: `CPython 3.13.5`, `Linux-6.18.64-x86_64-with-glibc2.41`. Standard library only. Script SHA-256: `1ca16ffd3eb78d6aea2834b97c1a39bd2d4feb44584f95bb18efb0808ecb5a4c`. These are observations of one local environment, not an SLA or a cross-platform guarantee. Commands are listed in §6.1.

Normal run (exit 0):

```text
test_adversarial_cases (__main__.DifferentialTests.test_adversarial_cases) ... ok
test_exhaustive_small_domain (__main__.DifferentialTests.test_exhaustive_small_domain) ... ok
test_invalid_boundary (__main__.DifferentialTests.test_invalid_boundary) ... ok
test_known_answers (__main__.DifferentialTests.test_known_answers) ... ok
test_metamorphic_properties (__main__.DifferentialTests.test_metamorphic_properties) ... ok
test_regression_zero_duplicate (__main__.DifferentialTests.test_regression_zero_duplicate) ... ok
test_seeded_cases (__main__.DifferentialTests.test_seeded_cases) ... ok

----------------------------------------------------------------------
Ran 7 tests in 0.012s

OK
```

Negative-control run (exit 1, expected). Summary of observed failure records:

```text
FAIL: test_adversarial_cases (__main__.DifferentialTests.test_adversarial_cases)
FAIL: test_exhaustive_small_domain (__main__.DifferentialTests.test_exhaustive_small_domain)
FAIL: test_known_answers (__main__.DifferentialTests.test_known_answers) (values=[0, 0], function='mutant_skip_zero')
FAIL: test_known_answers (__main__.DifferentialTests.test_known_answers) (values=[0, 0], function='checked_duplicate')
FAIL: test_metamorphic_properties (__main__.DifferentialTests.test_metamorphic_properties)
FAIL: test_regression_zero_duplicate (__main__.DifferentialTests.test_regression_zero_duplicate)
FAIL: test_seeded_cases (__main__.DifferentialTests.test_seeded_cases)
Ran 7 tests in 0.007s
FAILED (failures=7)
```

One seeded mismatch was found at zero-based trial 190, radius 50:

```text
seed=42 trial=190 radius=50
input=[45, -40, 24, -38, 14, -33, 31, 0, -41, 25, 22, -43,
       5, 34, -34, -20, -13, -17, -10, 0, 39, 44, -9]
expected=True; actual=False
```

The exhaustive and adversarial layers also detected the deliberate defect. The seeded failure is an observation, not a guarantee that a different seed or generator would find the same case. The shorter known-answer case already detects it; different layers are useful for different faults.

Reduction command (exit 0):

```text
initial=[9, 0, 4, 0, 8]
reduced=[0, 0]
oracle=True
mutant=False
fixed=True
```

Restored normal run (exit 0):

```text
test_adversarial_cases (__main__.DifferentialTests.test_adversarial_cases) ... ok
test_exhaustive_small_domain (__main__.DifferentialTests.test_exhaustive_small_domain) ... ok
test_invalid_boundary (__main__.DifferentialTests.test_invalid_boundary) ... ok
test_known_answers (__main__.DifferentialTests.test_known_answers) ... ok
test_metamorphic_properties (__main__.DifferentialTests.test_metamorphic_properties) ... ok
test_regression_zero_duplicate (__main__.DifferentialTests.test_regression_zero_duplicate) ... ok
test_seeded_cases (__main__.DifferentialTests.test_seeded_cases) ... ok

----------------------------------------------------------------------
Ran 7 tests in 0.014s

OK
```

The observed result demonstrates an end-to-end test workflow: correct implementation, intentionally incorrect alternative, unchanged tests exposing the alternative, reduced counterexample, retained regression and restoration. No performance comparison should be derived from these suite durations. They include test generation, copying, assertions and the test runner.

## 7. Advanced revisit — different outputs, data structures and numerical systems

These topics extend the same record after their owner modules. Initially, understand why the comparison rules must change; do not attempt advanced implementation before the prerequisite lessons.

### 7.1 Multiple valid outputs: feasibility and objective

Suppose a directed acyclic graph has vertices A, B and C and edges A→C and B→C. A topological order lists every vertex once with each source before its destination. Both `[A, B, C]` and `[B, A, C]` are valid. Comparing these literal lists would report a false failure; simply comparing vertex sets would also incorrectly accept `[C, A, B]`.

A contract-aware validator must verify the exact vertex collection with no missing, repeated or extra vertices, and the order of every directed edge. For cyclic inputs, the contract might require a cycle report or a designated exception; do not apply an ordering validator alone. If the problem additionally requires the lexicographically smallest order, then not all topological orders are interchangeable. That requirement must be checked separately. Revisit in DSA 18 and 24.

For a minimum-cost solution with several optimal witnesses, first validate candidate feasibility independently. Then compare its recomputed cost with the exact reference optimum on small instances. A candidate that reports the correct cost but returns an infeasible witness still fails. This approach is useful in greedy, DP and graph optimization, after the owner modules 20, 21, 23 and 24.

### 7.2 Stateful differential tests

A data structure exposes operations over evolving state. Testing each method on a newly created object may miss bugs that arise from previous actions. Maintain a reference model and a separate candidate, execute the same sequence of valid operations, compare return values and the contract-defined state after each action.

Example model for a stack: a list whose last item is the top. The actual stack might use linked nodes. Establish the underflow contract first: for this example `pop` on an empty stack raises `IndexError` and leaves state unchanged.

| Step | Operation | Expected return | Reference contents, bottom to top |
|---:|---|---|---|
| 1 | push(4) | `None` | `[4]` |
| 2 | push(9) | `None` | `[4,9]` |
| 3 | pop() | `9` | `[4]` |
| 4 | push(2) | `None` | `[4,2]` |
| 5 | pop() | `2` | `[4]` |
| 6 | pop() | `4` | `[]` |
| 7 | pop() | `IndexError` | `[]` |

Generate sequences covering empty/full states, alternating updates and queries, repeated values and deliberate invalid-operation cases with specified exceptions. Preserve the complete failing sequence and reset both structures between independent trials. Reduction must preserve operation legality or the intended exception contract. Inspect public observable state and representation invariants through appropriate verification hooks; do not demand identical private representation. Later apply to queues, heaps, caches and range-query structures (DSA 11, 12, 17 and 25).

### 7.3 Numerical tolerances and approximate algorithms

Floating-point calculations may produce slightly different representations of mathematically equivalent values because of rounding and evaluation order. Define a tolerance from the problem's numerical requirements, not from the output observed after failure. A common scalar closeness rule is `abs(a-b) <= max(rel_tol * max(abs(a), abs(b)), abs_tol)` for finite values. A positive absolute tolerance is often important near zero. Define handling of NaN, infinities, shape, dtype and signed zero when meaningful. Numerical closeness is not necessarily transitive. Do not use a loose tolerance to hide large systematic errors, discrete index mistakes or failed physical constraints. Exact integer duplicate detection needs no tolerance.

For approximate nearest-neighbor search, an exact small-data reference can compute every distance and rank results under a specified metric and tie policy. An approximate candidate is not expected to always return the same neighbor list. If `k=4`, the exact reference's top-four IDs are `{A,B,C,D}` and the candidate returns `{A,C,D,E}`, the overlap is three and recall@4 is 3/4 = 0.75 under this defined distinct-ID convention. Use comparable datasets, distance semantics, k, preprocessing and tie handling; measure quality and resource use together (F03). One query's recall is not an estimate of a deployment-wide guarantee. Specify aggregation across queries, workload, acceptable recall and latency before interpreting results. Revisit DSA 29–31; statistical guarantees and specialized retrieval metrics are taught there.

### 7.4 Property-based testing and shrinking tools

A strategy-based property-testing library such as Hypothesis can generate inputs and simplify many failing examples automatically. The beginner lab needs no installation. At a later revisit, define a list-of-integers strategy with explicit length and value bounds suitable for your reference; write a property comparing independently derived outcomes, and preserve explicit regression examples. Generated examples are not necessarily uniformly random; do not infer a statistical confidence interval from their count. Shrinking seeks simpler failing inputs under the library's rules; it need not guarantee a global mathematical minimum. Stateful testing can generate sequences of actions with preconditions and invariants. Pin the library version, record settings and actual failing input, and avoid deadlines or health-check suppression without understanding the reason.

This is a conceptual preview, not an executed Hypothesis example. Stage 1 module 20 owns general property-testing tooling. The DSA owner modules and integrated capstones apply it to algorithm-specific contracts. The standard-library lab already teaches the core reasoning without extra dependencies.

### 7.5 Mutation and negative controls

A mutant is a modified program containing a deliberate behavioral change, such as using a wrong loop boundary or dropping a comparison. A test suite detects (often called kills) that mutant when it fails for an appropriate reason. A surviving mutant could reveal a weak test, or it could be equivalent under the contract. A crashing mutant may be detected, but it does not necessarily test the semantic behavior you intended. A single planted defect is a negative-control experiment, not a systematic mutation score. Full mutation testing requires a defined set of changes, handling of equivalent mutants, consistent execution and an appropriate reporting denominator. General mutation tooling belongs to Stage 1 module 20. Use this method to evaluate test sensitivity, not to optimize a score by creating artificial or trivial failures.

## 8. Engineering applications and trade-offs

| Context | Reference approach | Candidate and comparison considerations |
|---|---|---|
| Backend deduplication | Pairwise equality on small synthetic batches | Hash-based detector; exact identifier semantics, input immutability and missing-value policy |
| Data Engineering / ETL | Direct grouped counts or simple SQL over a controlled fixture | Optimized streaming or parallel transform; null handling, ordering, multiplicity, precision, time zones and duplicate semantics must match |
| Storage and indexing | Direct scan on a small snapshot | Index lookup; compare result sets or multisets as specified and use the same transaction/snapshot semantics |
| Algorithmic query systems | Direct sum on a specified slice | Prefix-sum or tree-based query; define inclusive/exclusive boundaries, updates and numeric types |
| ML / AI retrieval | Exact distance computation on small, fixed vectors | Approximate index; recall and feasibility with fixed metric, tie policy and workload |
| Agent scheduling / infrastructure | Simple small-job scheduler simulation or enumerate feasible schedules | Optimized queue/scheduling algorithm; validate resource capacity, dependencies and objective, not arbitrary tie ordering |

A slower implementation can be valuable as a test dependency rather than a production dependency. Keep expensive checks out of latency-sensitive serving paths unless there is a deliberate, bounded shadow-validation design. A production shadow run can reveal discrepancies on authorized sampled traffic but adds cost and risks privacy leaks; use approved data handling, compare only side-effect-free or isolated computations, and define rollback and alerting rules. Do not execute the same write or external action twice to compare outcomes. These are engineering application examples, not claims about universal company practices.

The main trade-off is time and complexity spent on a second implementation versus the defects it may uncover. A simple, stable oracle has long-term value when the optimized implementation changes frequently. If the reference itself is complex or expensive, reduce the domain, establish independent known cases, validate invariants and use a more tractable specification checker. If only approximate answers are possible, define acceptance criteria rather than pretending exact equality is the correct test. Testing and proof remain complementary.

## 9. Common mistakes and troubleshooting

| Symptom / mistake | Diagnosis | Correction and verification |
|---|---|---|
| All methods agree on a wrong known answer | Shared contract error or common helper defect | Inspect the specification and manually establish independent expected values. Correct affected implementations and retain the known case. |
| Expected values generated by the candidate | Circular oracle; the test checks the program against itself | Derive independent enumeration or a mathematical result. |
| Empty or singleton fails | Off-by-one, accidental self-comparison, incorrect default | Trace index bounds; assert independent expected answers. |
| Separated duplicates missed | Adjacent-only method applied to unsorted data | Try `[2,4,2]`; reject the assumption or choose a valid algorithm. |
| Test succeeds after both functions mutate the same list | Shared mutable fixture | Create separate copies and verify state against the original contract. |
| `1` passes as `True` | Equality comparator too permissive | Check exact return type and Boolean identity. |
| Different valid graph orders reported as failures | Literal comparator inappropriate | Check permutation and edge constraints; enforce tie rules only if required. |
| Random failure cannot be replayed | Missing input, seed, generator version or execution context | Save exact input and command, then reduce. Never rely on the seed alone. |
| Tests take too long | Domain or reference cost grew combinatorially | Bound enumeration and trial lengths, retain targeted large checks, use documented timeouts if needed. |
| Reducer gives a different failure | It preserved any error rather than the relevant mismatch | Use a precise failure signature and preserve input preconditions. |
| Mutant passes | Weak suite, equivalent change or candidate selection error | Confirm which function ran, choose a meaningful valid counterexample and strengthen independent assertions. |
| Failure disappears after a test change | Assertion weakened or expected output copied | Restore the prior test, review diffs and independently reverify the contract. |
| All tests pass but deployment still fails | Workload/state/implementation assumptions differ | Capture a permitted minimal reproduction, expand the contract tests and benchmark separately. |

A test pass without a traceable contract, execution command and result is not sufficient evidence. Keep failures visible until corrected; do not silently discard hard cases. Treat a timeout as an observed timeout and investigate; do not report a wrong-answer defect if the output was never obtained. Keep evaluation independent of the implementation being evaluated.

## 10. Practical exercises and mastery verification

### 10.1 Guided exercise — derive expected outputs before running

1. Write the exact duplicate-existence contract in your own words.
2. On paper enumerate the pairs for `[4, 1, 4]`. Predict the oracle and candidate result and explain why. Then trace `seen` before and after each continuing step.
3. Compute how many lists there are over `{0,1}` of lengths 0–3. Write the combinations for lengths 0 and 1 by hand; verify the total using the geometric series. Check your calculation: `1 + 2 + 4 + 8 = 15`.
4. Run the standard-library lab. Explain the difference between seven methods and 1,093 exhaustive cases. Identify which methods use fixed expected values and which use the reference.
5. Run the mutant and reduction commands. Find the first mismatch in the logs, reproduce it using the original input, trace the faulty zero guard, and explain why `[0,0]` is a sufficient regression case. Restore the original candidate and rerun the whole suite.
6. In a copy of your own practice record, fill sections A–F and attach or link the actual output. Do not claim that the demonstration's logs are your own execution evidence.

### 10.2 Independent exercise A — first-occurrence search

New original contract: given an ordinary list of exact integers and an exact integer target, return the smallest index whose value equals the target, or `-1` if absent; do not mutate the list. Implement a direct reference by deriving the valid matching-index set and its minimum (handle the empty set). Then design an independent candidate, fixed expected answers, a bounded exhaustive domain and seeded inputs. Include repeated targets, absent targets and position zero. Record a defect that returns the last matching index instead of the first, or another meaningful independently chosen fault. Verify it against your oracle, reduce the failure and preserve a regression. Do not copy the duplicate-existence detector unchanged. No solution is supplied here; derive and defend your own implementation before using assistance.

### 10.3 Independent exercise B — change the contract and comparator

Create a function that returns a value appearing at least three times, or `None` when no such value exists. Decide whether any witness is valid or whether a specific tie rule is required. If any witness is valid, compare feasibility/existence against an independently derived reference rather than insisting on identical returned values. Check the witness's frequency directly. State the exact integer and `None` output rules (do not confuse `0` with absence). Generate bounded cases and demonstrate a defect that incorrectly accepts a value appearing twice. Preserve the record and explain why the earlier Boolean comparator is insufficient.

### 10.4 Later revisit exercises

| Owner | Task | Required evidence |
|---|---|---|
| DSA 05 prefix/suffix | Compare range sums against a direct loop with explicit half-open bounds | Empty ranges, endpoints, negatives, updates if in contract |
| DSA 10 sorting | Compare sorting candidates on small arrays | Sortedness and multiset equality; stability if required |
| DSA 12 stack/queue | Compare operation sequences against a simple list model | State and return values at each operation, underflow regression |
| DSA 18 graphs | Validate small topological-order results | Different valid orders accepted; invalid edge order rejected; cycle behavior |
| DSA 21/23 DP | Enumerate feasible solutions for small instances | Exact optimum and feasible witness, explicit bounds |
| DSA 29–32 applied DSA | Compare exact vs approximate retrieval or streaming outputs | Error or recall targets, exact small references and separate performance measurement |
| DSA 34/38 assessments and capstones | Investigate an original, authorized failing task | Reproduction, correction, independent defense and honest evidence limits |

Use the module owner to learn each algorithm before implementing its reference. During an actual interview or online assessment follow its rules; do not obtain unauthorized hidden tests, reproduce confidential problem statements or use prohibited assistance. For later practice, create an original analogous task if you cannot retain the real assessment content.

### 10.5 Completion gate

The following is the initial F04 readiness gate, not an assessment of all DSA topics. Mark each item complete only when you can provide your own evidence.

- [ ] I can explain what an oracle is and why brute force is not automatically correct.
- [ ] I can independently derive a direct reference from a stated contract and justify its enumeration and termination.
- [ ] I can establish known expected results without consulting either implementation.
- [ ] I can isolate inputs, choose a comparator and check mutation/type/exception policy as applicable.
- [ ] I can enumerate a bounded domain and justify its exact case count; I can create a seeded, diverse generator and capture a failing input.
- [ ] I can demonstrate an actual test failure using a meaningful planted defect, reproduce it, reduce it, preserve regression tests and rerun the unchanged suite with the corrected implementation.
- [ ] I can explain the limits of test agreement, bounded enumeration, randomized inputs and negative controls, and relate them to proof and benchmark evidence.
- [ ] I can complete the blank record and solve a fresh beginner task without AI or solution notes, including its test oracle and a changed-condition variant.

The pass criterion is evidence for each applicable initial obligation, with no unresolved critical correctness or test-integrity failure. If you cannot derive the reference, revisit problem decomposition and proof (Stage 1 module 01 and F02). If you cannot choose a comparator, restate the contract and expected outcomes. If you cannot reproduce or reduce a failure, revisit Stage 1 module 09 and practise on a shorter list. If you cannot bound the domain or explain cost, revisit F05 and DSA 01. Record the gap, corrective task and fresh reassessment in F13/F15. Advanced graph, numerical, stateful and retrieval checks are deferred to their owners. Do not mark them failed merely because they have not yet been taught.

### 10.6 Final self-review questions

- Why does a test that compares an algorithm with itself fail to provide independent evidence?
- What is the difference between 1,093 exhaustive inputs and exhaustive testing of the complete problem contract?
- Why might two different correct outputs require a validator instead of equality?
- Why is `[0,0]` a regression case but a seed alone not a sufficient failure record?
- What is the difference between an observed mismatch and a verified root cause?
- Can a constant-false function satisfy both reversal and shift invariance? What additional checks expose it?
- Why do tests with large all-distinct inputs need a bounded oracle budget?
- How would you show that a test suite still detects an actual bug after AI-assisted refactoring?

Answer these independently, then use the completed example to identify gaps. Revisit this record whenever an optimization changes the algorithm, whenever the contract changes, at module completion gates and during the integrated capstone. A reliable verification workflow makes failures useful evidence rather than something to hide.
