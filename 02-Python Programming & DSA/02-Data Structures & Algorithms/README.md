# 02-Data Structures & Algorithms

**Parent discipline:** `02-Python Programming & DSA/`  
**Preceding stage:** `01-Programming & Computational Thinking/`  
**Document:** Stage-level entry point and learning guide  
**File sequence:** 01 of 09  
**Audience:** Learners who have studied the preceding Python programming stage and are beginning formal DSA  
**Implementation language:** Python

> **Start here.** This stage teaches you to design, implement, verify and evaluate algorithms independently. It is not a collection of code templates to memorize. Use the entry diagnostic to establish readiness, then follow the prerequisite-aware learning sequence and record evidence of mastery.

## 1. Purpose and place in the curriculum

Programming teaches you to express a solution as executable instructions. Data Structures and Algorithms (DSA) teaches you to choose a representation for information, construct a correct solution and reason about the resources it consumes as the problem grows.

For example, a log-processing program may need to check whether thousands of user identifiers have already appeared. A program that scans every earlier identifier for every query can be correct but inefficient. A different representation can avoid much of that repeated work, at the expense of building and storing an index. DSA gives you the tools to make that decision deliberately.

The stage connects the programming foundation to more advanced software, data, systems and AI engineering work. Its scope includes fundamental data structures, algorithmic reasoning, advanced techniques, specialist applications, interview preparation and integrated capstones. It does not replace the separate disciplines that teach distributed consistency, databases, security, system design, ML mathematics, model training, deployment or production orchestration.

### 1.1 Fundamental vocabulary

| Concept | Meaning | Example |
|---|---|---|
| Data structure | Organization and representation of data that supports particular operations | A list of events, a set of known identifiers, or a tree of dependencies |
| Abstract data type (ADT) | A specification of values, operations and their observable behavior, independent of a particular implementation | A stack supports last-in, first-out removal; a Python list or linked nodes can implement it |
| Algorithm | A finite, specified procedure that produces the required result for valid inputs | Search a sequence for a target |
| Contract | The permitted inputs, required outputs, assumptions and side effects | Search returns a Boolean and does not mutate the sequence |
| Invariant | A property maintained at specified points during execution | All previously inspected elements failed to match the target |
| Complexity | How resource requirements scale with input size under a stated cost model | A full sequential scan takes linear time when comparisons have constant cost |
| Benchmark | A controlled measurement on a concrete implementation and workload | Compare repeated queries against a list and an indexed set |

These concepts interact: the contract defines correctness; representation and algorithm determine the work; the proof establishes why the method works; complexity predicts scaling; tests and measurements examine the concrete implementation. Module 01 teaches formal complexity, Module 02 teaches correctness and Module 03 develops the Python toolkit.

### 1.2 What you should be able to do

After completing the core route, you should be able to independently:

1. Translate a problem into precise inputs, outputs, constraints and assumptions.
2. Choose appropriate data representations and identify their operation costs.
3. Derive a correct baseline before attempting optimization.
4. Identify bottlenecks and select an algorithmic pattern based on constraints, not keywords alone.
5. Explain correctness and termination using suitable reasoning (invariants, induction, exchange arguments or state-based proofs).
6. Implement readable Python solutions without dependence on copied templates or AI-generated answers.
7. Analyze time, auxiliary space and output space under explicit assumptions, distinguishing worst-case, expected and amortized costs where relevant.
8. Design boundary, adversarial and regression tests; compare optimized solutions with independent reference solutions.
9. Measure performance reproducibly and explain the difference between a theoretical bound and observed runtime.
10. Defend engineering trade-offs and solve unfamiliar variations independently.

The advanced route develops deeper state-space, graph, tree, range-query, mathematical and text-search techniques. Selected specialist routes extend these skills to streaming, indexing, retrieval, scheduling and resource optimization. You will learn to compare alternatives under realistic constraints without assuming that a teaching implementation is a production system.

## 2. A first example: choosing a representation

**Problem.** Given a list of previously recorded integer user IDs and a list of query IDs, return one Boolean for each query, in query order, stating whether it occurs in the recorded list. Duplicates are allowed; empty inputs are valid. Do not modify either input. Assume small, ordinary integer IDs for the introductory cost analysis.

```text
Recorded IDs:  [17, 42, 17, 9]
Query IDs:     [42, 8, 17]

Baseline:      scan the recorded list separately for each query
Alternative:   build a set of recorded IDs once, then query the set

Result:        [True, False, True]
```

A set stores distinct hashable values and supports membership testing. Here, the multiplicity and order of recorded IDs are not needed to answer membership queries. The order of the *queries*, however, must still be preserved.

### 2.1 Python implementation and basic checks

Save the following self-contained example as `membership_demo.py` in a local practice workspace, not as an additional curriculum file.

```python
def membership_scan(recorded: list[int], queries: list[int]) -> list[bool]:
    return [query in recorded for query in queries]


def membership_indexed(recorded: list[int], queries: list[int]) -> list[bool]:
    known = set(recorded)
    return [query in known for query in queries]


if __name__ == "__main__":
    recorded = [17, 42, 17, 9]
    queries = [42, 8, 17]
    expected = [True, False, True]

    assert membership_scan(recorded, queries) == expected
    assert membership_indexed(recorded, queries) == expected
    assert membership_indexed([], [1]) == [False]
    assert membership_indexed([1], []) == []
    assert membership_indexed([2, 2], [2, 2, 3]) == [True, True, False]
    assert recorded == [17, 42, 17, 9]
    assert queries == [42, 8, 17]
    print(membership_indexed(recorded, queries))
```

Run `python membership_demo.py` (with the virtual environment selected and without optimization flags that disable assertions). The expected printed result is `[True, False, True]`. These checks are a starting point, not a complete test suite. Use `unittest` or an equivalent framework for assessed projects.

### 2.2 Reasoning about correctness and cost

For any query ID, list membership is true exactly when the recorded list contains an equal ID. Constructing the set retains every distinct recorded ID. Therefore, membership in the set gives the same Boolean result for each query. Both implementations iterate through the query list in its original order and produce one result per item. Neither modifies the input lists.

Let `n` be the number of recorded IDs, `q` the number of queries and `u` the number of distinct recorded IDs (`u <= n`). Assume constant-cost equality and hashing for this small-integer model, and typical well-distributed hashing with amortized resizing for the indexed approach.

| Approach | Time | Auxiliary space (excluding result) | Output space |
|---|---|---|---|
| Repeated list scan | Worst-case Theta(q(n + 1) + 1); each absent query scans all n entries | O(1) | Theta(q) entries |
| Build and query a set | Expected Theta(n + q + 1) under the stated assumptions | O(u + 1) | Theta(q) entries |

For positive `n` and `q`, the familiar simplified bounds are O(nq) and expected O(n + q). The set is not guaranteed to provide constant-time membership under every collision pattern. Its memory overhead and construction cost also matter. A single query, a tiny input or a tight memory budget may favor scanning; many membership queries on the same data may favor indexing. If counts are required, a frequency dictionary is a better representation than a plain set. If the input changes, the index must be updated or rebuilt. For an unbounded stream, storing every distinct ID may eventually exceed memory; bounded-memory alternatives belong to later specialist study.

**Guided practice:** trace both methods by hand for `[4, 4, 7]` and `[7, 5, 4]`. Count the comparisons performed by the sequential search. Explain why dropping duplicate recorded IDs does not change the result.

**Independent practice:** implement both approaches from a blank editor. Add empty, all-equal, negative-ID, duplicate-query and absent-target tests. Then change the contract so each query returns the number of occurrences, and explain why the original set solution no longer suffices. Use a simple scan as an oracle (a reference implementation against which outputs can be compared).

**Verification:** compare the implementations on generated small inputs; record any disagreement and its minimal counterexample. Later, after Module 01, measure construction and query costs separately across increasing sizes and report the environment and workload. Do not claim a speedup without measurement.

This example illustrates the stage methodology. Full hashing internals, collision strategies and formal cost analysis belong to Modules 01, 03 and 04.

## 3. Stage structure and learning boundaries

The stage is organized into eight categories and 39 numbered modules (00–38). The category order is the repository layout; it is not necessarily the order in which you should study. The module IDs are identifiers, not an obligation to learn strictly in numeric order.

| Category (exact directory name) | Module IDs in this category | Learning purpose |
|---|---|---|
| `C01-Algorithmic Foundations and Problem-Solving/` | 00–03 | Readiness, complexity, correctness and Python tools |
| `C02-Sequence, Search, Sorting and Range Patterns/` | 04–08, 10, 13, 14 | Sequence representations, search, sorting, windows, cumulative ranges, grids and intervals |
| `C03-Abstract and Advanced Data Structures/` | 11, 12, 15–17, 25 | Linked structures, stacks, queues, trees, heaps, tries and range structures |
| `C04-Graph Algorithms and Network Optimization/` | 18, 24 | Graph representation, connectivity, paths and advanced graph methods |
| `C05-Algorithm Design Paradigms and Optimization/` | 09, 19–21, 23, 28 | Recursion, combinatorial search, greedy, DP and hybrid methods |
| `C06-Specialized Mathematical, Bitwise and String Algorithms/` | 22, 26, 27 | Bit operations, string search, mathematical and geometric techniques |
| `C07-Applied DSA for Data, Systems and AI Engineering/` | 29–32 | Streaming, large-scale data, retrieval and AI resource algorithms |
| `C08-Interview Preparation, Practice and Integrated Capstones/` | 33–38 | Pattern transfer, assessments, role-specific preparation, retention and capstones |

### 3.1 Choose a route, not a shortcut

| Track | How to approach it |
|---|---|
| C — Core | Required general DSA foundations; independently derive, implement, justify and transfer required techniques (D3). |
| A — Advanced | Study after prerequisites; select deeper algorithms as appropriate, typically D2–D3, with designated specialist variants treated according to their depth policy. |
| S — Specialist | Gain awareness (D1) of unselected topics where relevant; selected techniques require D3/D4 evidence appropriate to the project or role. |
| G — Governance/integration | Use learning controls, practice records, assessments and capstones to demonstrate competency. |

The general core consists of C-coded lessons in Modules 01–15 and 17–21, together with the C-coded bitwise basics in Module 22. Static/difference range skills are owned by Module 05 and revisited in Module 25. Basic prefix-search awareness from Module 16 is recommended, not a universal core requirement. Module-level track labels do not override individual lesson classifications. Modules 00 and 33–38 provide governance and integration. Modules 29–32 are applied specialist modules.

D0 means not studied; D1 means you can explain the concept, contract and limitation; D2 means you can implement and test it with appropriate references; D3 means independent derivation, proof, testing and transfer; D4 means workload-based evaluation and technical defense of alternatives. Use [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) for the detailed rules. A core pass does not certify every advanced or specialist topic. Mark unselected electives as deferred, or as awareness-complete if the required awareness evidence exists.

### 3.2 Engineering applications

The following are illustrations of how DSA skills transfer, not employer-specific interview requirements.

| Area | Example of a DSA decision | What must be learned elsewhere |
|---|---|---|
| Software/backend engineering | Select a map, queue, ordered collection or cache representation | API design, persistence, concurrency and security |
| Data engineering | Compare hashing, sorting and merging; choose a streaming representation | Storage engines, distributed processing and data governance |
| DevOps, SRE and platform engineering | Model job dependencies as a graph and prioritize ready work | Operational reliability, distributed orchestration and monitoring |
| ML and deep learning engineering | Organize sparse inputs, rank candidates, reason about computation graphs | Numerical methods, training, accelerators and model evaluation |
| Generative AI, agents and AI infrastructure | Choose retrieval indexes, bounded queues and resource scheduling policies | Retrieval relevance, model behavior, serving infrastructure, safety and cost accounting |
| AI solution architecture | Compare exact and approximate approaches against workload requirements | End-to-end architecture, privacy, service objectives and business requirements |

An interview solution typically emphasizes a bounded problem, reasoning, code and tests. A production solution additionally has to meet real workloads, operational constraints and failure policies. Passing a coding exercise does not prove production readiness. Use [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) to select electives and suitable project evidence.

## 4. The nine stage-level documents

Use these documents as the stable learning control plane. The order below is the document-authoring order; actual study follows the learning sequence in Section 6.

| No. | Document | When and why to use it |
|---:|---|---|
| 01 | `README.md` (this file) | Begin here; establish the purpose, readiness, environment and workflow |
| 02 | [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | Choose the required learning depth and elective boundaries |
| 03 | [curriculum-map.md](curriculum-map.md) | Locate every category, module, subcategory, topic and project |
| 04 | [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | Recognize candidate patterns and invalidate inappropriate ones |
| 05 | [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Decide what to study next and when a prerequisite is satisfied |
| 06 | [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Record practice, assistance, failures, review dates and mastery evidence |
| 07 | [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Select role-specific depth, applications and preparation |
| 08 | [source-register.md](source-register.md) | Check source provenance, assumptions, versions and verification status |
| 09 | [stage-completion-standard.md](stage-completion-standard.md) | Determine whether evidence is sufficient for advancement and stage completion |

These are curriculum-relative links. During incremental authoring, some target documents may not exist yet. Their planned paths are preserved; missing files are pending, not evidence of completed learning.

Use [00-Stage-3-Overview/](C01-Algorithmic%20Foundations%20and%20Problem-Solving/00-Stage-3-Overview/) as the local stage overview and entry project. Its existing name is intentionally preserved. It mirrors the stage policies and should link to them rather than creating competing rules. `Stage-3` in that directory name is not treated as proof of an additional local stage.

Use [00-Shared_Standards_and_Templates/](00-Shared_Standards_and_Templates/) for the proof, complexity, implementation, test, oracle, benchmark, problem record, interview, review and remediation templates. The preceding Python stage's engineering hygiene standards continue to apply.

Within each module:

1. Read the module `README.md` and identify its entry requirements and completion gate.
2. Study the `SC.../` subcategory files in dependency order, consulting the pattern and prerequisite map where provided.
3. Use `practice-questions.md` for guided, independent and mixed practice.
4. Open `Projects/README.md` and the relevant project briefs before implementing assessed work.
5. Apply `completion-gate.md` and record the evidence, gaps and remediation.

`PROMPT-*.md` files guide lesson authors. They are not proof of technical truth, evidence of learner competency or substitute lesson content.

## 5. Entry readiness: reuse the preceding Python stage

The preceding stage is assumed to have been studied, but mastery must be demonstrated. Do not repeat the whole stage automatically; revisit the specific skill that blocks progress. Module IDs in this section refer to the preceding Python stage, not the DSA modules.

| Upstream category and module IDs | Knowledge to reuse | Readiness check and remediation |
|---|---|---|
| C01 — Programming and Computational Thinking Foundations (00–05) | Problem decomposition, state, contracts, control flow, functions, recursion and collections | Count frequencies, filter/group without mutation, implement recursive sum and explain loop progress. Revisit 01–05 for gaps. |
| C02 — Practical Python and Data Processing (06, 07, 14, 15, 25) | Validation, structured input/output, standard library, streaming, text/bytes | Parse small synthetic CSV/JSONL, handle invalid records, use `deque`, `Counter`, `heapq` and `bisect`; distinguish bytes from text. Revisit 06, 07, 14 or 15. Notebooks are optional for plotting benchmarks. |
| C03 — Object-Oriented and Advanced Python Programming (10–13) | Node objects, identity, equality, interfaces, iterators and aliasing | Create and traverse nodes, specify equality vs identity, annotate a function and stream records lazily. Revisit 10–13 as needed. |
| C04 — Software Design, Architecture and Package Engineering (08, 16, 22, 23) | Modules, testable APIs, environment and code review | Refactor a script into testable functions, execute from a clean environment, review a small unfamiliar change. Publishing is not required. |
| C05 — Software Quality, Security and Production Engineering (09, 17, 18, 20) | Tests, debugging, resource limits and reproducibility | Write a test that fails for a deliberately incorrect algorithm; diagnose using a trace. Use synthetic data, never secrets or production records. |
| C06 — Concurrency, Parallelism and Performance Engineering (19, 21) | Profiling and measurement, concurrency boundaries | Measure a serial function and explain CPU-bound vs I/O-bound work. Parallelism is not required for entry-level serial DSA. |
| C07 — Advanced Python Language and Runtime Engineering (24, 26, 27) | Version compatibility, references, recursion and memory awareness | Record the runtime; explain a list copy and recursion behavior, and distinguish a Python list from an abstract array. Metaprogramming is not an entry gate. |

Earlier integrated projects can supply evidence of these skills if actually completed. You are not required to recreate every Python-stage project to begin DSA.

### 5.1 Independent entry diagnostic

Use a blank editor and your local Python environment. First attempt without AI, autocomplete that generates solutions, notes, solutions or hints; the first pass is untimed. Consult documentation only after recording your initial attempt. Mark any subsequent assisted attempt separately.

| ID | Task | Satisfactory evidence |
|---:|---|---|
| 1 | Implement `frequency(xs)` for a list of integers | Correct counts for empty, duplicate and negative values; input unchanged |
| 2 | Reverse a list in place using two indices, without `reverse`, reversed slicing or `reversed` | Correct for empty, odd and even lengths; same list object, clear progress |
| 3 | Define a `Node` and traverse a three-node chain | Visit each node in order and terminate at `None`; explain references |
| 4 | Compute the sum of a list recursively using an index | Correct empty base case, progressing index and explanation of stack termination |
| 5 | Parse a small synthetic record format, e.g. JSONL with integer ID fields; reject invalid records | State rejection policy; test malformed, empty and duplicate inputs; no silent loss |
| 6 | Estimate growth for one n-step loop, two independent n-step nested loops and repeated halving to 1 | Explain linear, quadratic and logarithmic growth using positive input sizes and stated loop bounds |
| 7 | Trace aliasing in `a = [1]; b = a; b.append(2)` | Predict both lists' contents and explain shared identity; contrast with a copy |
| 8 | Write a precondition and prove a simple loop invariant for counting target occurrences | Explain initialization, maintenance, termination and why the result is correct |
| 9 | Read a binary-search contract and check its sortedness prerequisite | Show why `[3, 1, 2]` cannot be assumed valid for standard sorted-array binary search |
| 10 | Refute a universal claim, e.g. all positive integers are even | Provide a valid counterexample and explain why one suffices |

**Proposed entry gate:** at least 8 of 10 satisfactory, including mandatory tasks 1, 2, 5, 6 and 8, with no unresolved conceptual blocker affecting the intended next work. The threshold is a curriculum policy, not a hiring or academic certification benchmark.

If a mandatory task fails, remediate it and retest using a fresh variant before passing entry. For weak node or recursion skills, initial sequence practice can proceed once other entry requirements are satisfied, but block dependent recursion/tree lessons until those skills are remediated. Basic proof reasoning is expected; advanced proof methods will be taught in Module 02.

For each task, record the result, failing example, type of assistance (if any), remediation owner and independent retest result. Do not award yourself a pass simply because you read or understood a worked solution.

### 5.2 Discrete mathematics bridge

Mathematics helps you justify an algorithm, count its work, identify invalid assumptions and understand how the solution scales. Refresh missing fundamentals before and alongside Modules 01, 02, 09, 22 and 27. This is a bridge, not a replacement for the complete mathematics discipline.

| Foundation | Worked checkpoint | Independent readiness exercise |
|---|---|---|
| Logic, quantifiers, implication and negation | The negation of “every element is positive” is “at least one element is nonpositive.” | Negate “every input is even”; distinguish necessary and sufficient conditions. |
| Sets, maps, relations and functions | For A = {1, 2}, B = {2, 3}, union is {1, 2, 3} and intersection is {2}. | Draw a relation on three elements and explain why a frequency map assigns counts to keys. |
| Integer algebra, floors, logarithms and powers | Repeatedly halving 32 gives 16, 8, 4, 2, 1: five steps, or log base 2 of 32. | Count halving steps for 64 and explain rounding for non-powers of two. |
| Summations, growth and induction | 1 + ... + n = n(n + 1)/2; base n = 1 and adding n + 1 establishes the induction step. | Count the operations in loops where the inner loop executes i times for i = 1 through n. |
| Contradiction and invariants | A counterexample disproves a universal statement; an invariant is established before a loop, preserved by each iteration and combined with termination to prove the result. | Prove a simple scan counts correctly; give a counterexample to a false greedy rule. |
| Recurrence relations | T(n) = 2T(n/2) + n with constant base cost: for powers of two, each non-leaf level costs n and there are log base 2 of n such levels, giving Theta(n log n) as n grows. | Draw the recursion tree and distinguish total work from depth. |
| Counting, permutations and combinations | Choose 2 distinct elements from 4 in 6 unordered ways; n distinct elements have 2^n subsets. | Enumerate subsets of three distinct items; distinguish number of results from cost per result. |
| Discrete probability and expectation | A fair six-sided die has expectation (1 + 2 + 3 + 4 + 5 + 6)/6 = 3.5. | Explain why an expected number of hash collisions requires assumptions about the hash distribution. |
| Modular arithmetic and bits | 17 modulo 5 is 2; equal remainders imply the difference is divisible by 5. The integer 13 is 1101 in binary. | Check 7 and 12 modulo 5; represent a small subset with a bitmask and state the intended bit width for signed operations. |
| Graph basics | A → B, A → C, B → D, C → D is a directed acyclic graph; A, B, C, D is one valid dependency order. | Find another order and distinguish paths, cycles, connectivity and edge weights. |
| Vectors and geometry (later) | (1, 2) dot (3, 4) = 11; squared Euclidean distance is (1 − 3)^2 + (2 − 4)^2 = 8. The 2D cross-product determinant is 1×4 − 2×3 = −2. | Check dimensions, explain zero-norm handling for cosine similarity and identify numeric-precision concerns before Modules 27 and 31. |

Learn each foundation by writing its definition, solving the small example manually, explaining the result, then attempting the independent exercise. If you cannot explain why the calculation or proof works, revisit that concept before the dependent lesson. Probability, geometry and vector metrics can be refreshed just in time for selected advanced and specialist work; do not delay foundational sequence learning to complete all later mathematics.

## 6. How to study the stage

### 6.1 Prerequisite-aware milestones

This overview is a navigation aid, not a substitute for the detailed dependency rules in [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md).

| Milestone | Recommended progression |
|---|---|
| P0 — Foundation | Entry diagnostic, Module 00, math bridge, then 01–03 |
| P1 — Linear data | 04, 05, basic 08, 09, basic 10 and basic 12, as prerequisites permit |
| P2 — Sequences and structures | 06, 07, 13; 11 after 06/09; 15 after 09/11/12; heap basics in 17; return to 10 for heapsort and 07 for deque applications; 14 and remaining core 08 work |
| P3 — Graph and paradigm core | 18, 19, 20, 21; finish required portions of 12 and 17; respect their prerequisites |
| P4 — Advanced foundations | Selected 16, 22–28; cover the required core bitwise basics in 22 even if deferring advanced work; complete owner prerequisites before hybrid topics |
| P5 — Applied specialist | 29, then selected 30, 31 and/or 32 with prerequisite-specific preparation |
| P6 — Integration | 33–36, 37 ongoing from initial sequence practice, 38 after relevant gates and selected electives |

Recursion (09) comes before recursive trees and merge sort; basic stacks/queues (12) support traversal; basic heaps (17) support heapsort and Dijkstra. Some modules therefore need multiple passes. An early preview is not mastery of its owner lesson. Begin the Module 00 toolkit incrementally; do not require the finished capstone at entry.

### 6.2 The learning cycle

```text
Stage 1 evidence → entry diagnostic → remediate gaps → stage map + route
      ↓
Contract → baseline → theory + worked example → proof → Python implementation
      ↓
Tests → optimization → complexity + measurement → independent unseen variation
      ↓
Module gate → spaced review → integrated projects → stage gate / role extension
```

For each technical lesson:

1. **Understand the theory:** state what the concept is, why it matters, its prerequisites, operation contracts and failure conditions.
2. **Work through an example:** draw or trace the representation and state. Predict the next step before seeing it.
3. **Derive a baseline:** produce a correct simple solution; explain the bottleneck. Identify the assumption that permits an optimization and the proof needed to justify it.
4. **Implement:** write a small Python function or structure and define mutation, return values, invalid-input and termination policies. Use appropriate standard-library tools when the lesson permits them.
5. **Test and optimize:** compare to an independent reference, run boundaries and adversarial cases, fix failures with regression tests, and recheck correctness after optimization.
6. **Analyze:** define input dimensions, time, auxiliary space, output cost, preprocessing and relevant case/amortized assumptions; measure only when applicable.
7. **Practice independently:** solve a fresh variant without tags, hints or AI. Explain why a tempting alternative fails when its assumptions do not hold.
8. **Verify mastery:** apply the module gate, record evidence, and complete a delayed check. Failed dependent skills require remediation before advancement.

A practical weekly rhythm is four learning/practice sessions, one review session, one independent mixed assessment and one rest/buffer day. Adjust the pace to performance and available time. The curriculum does not mandate a fixed completion duration.

### 6.3 Practice, projects and engineering evidence

Use Module 37 as the practice bank owner and log attempts starting with the first exercises. Learn a pattern with guided practice, reproduce it without help, attempt an untagged variation, record your errors and revisit at increasing intervals. Suggested reviews occur 1, 3, 7, 14 and 30 days after independent success; return earlier on failure. Repeated solutions count as review, not additional independent successes.

A project begins with a contract and synthetic fixtures. Derive a baseline, implement in small increments, test against a separate oracle where possible, document correctness and cost, and measure the same workload for competing implementations. Preserve the commands, test results, random seeds, code revision and raw measurements. If you did not measure a property, record it as unmeasured.

The Module 00 algorithm toolkit grows into the Module 38 integrated toolkit. Module 38 also assesses independent problem-solving and applied technical defense. Selected applied projects should evaluate the relevant quality, latency, memory or resource trade-off and explicitly identify remaining production gaps. A project brief, generated code or passing sample tests alone does not establish successful completion.

## 7. Local learning environment and safe practice

### 7.1 Prepare a reproducible workspace

Reuse your existing Git repository and editor. Keep practice code and generated evidence in an appropriate local workspace; the curriculum's existing Markdown filenames and directories should remain unchanged. You do not need a GPU, paid API, external service or cloud deployment for the general DSA route.

The roadmap uses CPython 3.13.5 on Linux x86_64 as its representative example environment. It is not a permanent mandatory interpreter version. Record your actual implementation, version and platform; check feature availability if a coding platform uses a different runtime.

From the chosen practice workspace (create a virtual environment only if you do not already have a suitable one):

```bash
python --version
python -m venv .venv
```

On Linux/macOS, activate with `source .venv/bin/activate`. On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1` if your local execution policy permits it. On Windows, if `python` is not available but the Python launcher is, use `py -3` for environment creation. Activation is optional: use the virtual environment's executable directly (`.venv/bin/python` or `.\.venv\Scripts\python.exe`) if needed. Do not weaken security policy merely to activate a virtual environment.

With the intended Python selected:

```bash
python --version
python -c "import platform, sys; print(sys.version); print(platform.python_implementation()); print(platform.platform()); print(platform.machine())"
python -m unittest discover -s tests -v
```

The test command assumes you have created a `tests/` directory containing discoverable `test_*.py` files. Check that the intended tests actually run; zero discovered tests is not evidence of correctness. Do not commit `.venv/`, secrets, private datasets or machine-specific credentials.

### 7.2 Choose tools according to purpose

| Tool | Purpose and boundary |
|---|---|
| Python built-ins (`list`, `dict`, `set`, `tuple`) | Default teaching and practical containers; distinguish their semantics and operation costs |
| `collections`, `heapq`, `bisect`, `itertools`, `functools`, `math` | Standard tools introduced or refreshed in Module 03; use according to version and contract |
| `unittest` (or optional `pytest`) | Automated correctness and regression checks |
| `timeit`, profiling and memory tools | Controlled measurement; separate setup from timed work and distinguish traced allocations from total process memory |
| Git and a local editor | Reproducible history, code review and independent coding |
| Optional Hypothesis, NumPy, SciPy or Faiss | Use only after the relevant lesson, when needed; document and pin versions. Do not substitute library calls for required scratch implementations. |

Use the standard library first. The stage does not require unnecessary frameworks or packages. For optional dependencies, verify their source and intended use, and keep the environment reproducible.

### 7.3 Independence, resource safety and AI assistance

- Use small synthetic fixtures; bound input sizes for exponential search, recursion, memory-heavy tests and benchmarks. Avoid changing global recursion limits simply to hide a depth problem.
- Do not use sensitive data, production credentials or live API calls for practice. Do not run unreviewed shell commands or install unverified packages suggested by an assistant.
- Disable AI-generated solution assistance during independent tasks, holdouts and assessments. Follow the permitted tools policy of the actual assessment.
- During guided learning, use AI only within the allowed scope. Review generated code and changes, verify technical claims, compare behavior with a trusted oracle and explain every important line independently.
- Reject deleted or weakened tests, changed requirements, fabricated timing data, hidden assistance and invented source references. A plausible explanation or green test result is not sufficient evidence of a correct algorithm.
- Keep learning evidence locally unless you choose to share it. Reuse the preceding stage's security and verification practices.

## 8. Advancement and completion

Read [stage-completion-standard.md](stage-completion-standard.md) before an assessed module or stage gate. The roadmap's internal proposed module rubric totals 100 points across contract, algorithm choice, correctness, Python implementation, complexity, testing and independent transfer. Its proposed pass threshold is at least 80/100, with correctness at least 16/20, testing and implementation each at least 12/15, an independent unseen variant pass and no critical error. A delayed check at day 7 or later is required for retained mastery. These are learning-policy thresholds, not externally validated interview benchmarks.

Follow the stricter applicable original completion gate once its actual contents are inspected. An invalid output for a valid input, nontermination, unsupported correctness reasoning, infeasible resource use arising from knowingly invalid analysis, hidden assistance or fabricated evidence cannot be compensated for by a high numerical score. Awareness-only topics have depth-appropriate checks.

At stage level, the intended gates are entry readiness (E0), foundations (E1), sequences and structures (E2), graph/paradigm core including core bits (E3), selected depth (E4), integrated toolkit (E5), independent assessment (E6), applied technical defense (E7) and retention/handoff (E8). The interview-ready route includes the relevant governance gates in Modules 00 and 33–38. For a purely engineering core route, independent assessment and project defense still apply; formal live interview readiness is a separate tested outcome.

If you fail a gate, isolate the misconception, create a minimal failing example, return to the owning topic, implement from a blank editor, add a regression test, solve a fresh unassisted variation and rerun the gate. Record both failure and improvement. Block dependent work, but allow genuinely independent learning to continue. If the blocker is missing source verification rather than a learner failure, record it as such.

A completion statement must identify the core result, selected advanced and specialist results, deferred topics, role-specific readiness, evidence locations and remaining gaps. It must never imply mastery of every listed topic merely because the roadmap exists.

## 9. Before you begin

- [ ] Read this guide and the available stage-level control documents.
- [ ] Prepare and record the local Python environment.
- [ ] Attempt all ten entry diagnostic tasks independently and remediate the required gaps.
- [ ] Refresh the mathematics required for the first learning milestone.
- [ ] Choose the general core route and record any planned role-specific electives.
- [ ] Establish the source, practice and mastery records using the shared standards when available.
- [ ] Open `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/README.md` and begin the local overview and incremental toolkit after entry requirements are met.

**Curriculum status:** This guide follows the reviewed working roadmap, whose classifications and gate proposals are not yet frozen. The supplied project tree establishes intended paths, not the contents or completion of every referenced lesson, template, assessment and project. Where those bodies are unavailable, detailed acceptance requirements and cross-document consistency remain subject to inspection. No learner assessment is represented as completed here. Keep the roadmap's unresolved source and artifact verification requirements open until the relevant files and evidence have been checked.

**Next stage-level document in the authoring sequence:** [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md).
