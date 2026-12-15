# Complexity and Constraint Analysis Template

**File F05 (05/15) | Shared standards and templates | Schema 1.0 — proposed**

- Discipline: `02-Python Programming & DSA/`
- Stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- Audience: a DSA beginner with foundational Python programming experience.
- Purpose: a reusable standard for deriving algorithm costs, comparing feasible alternatives, and recording evidence for a decision under explicit constraints.

## 1. Purpose, learning outcomes and curriculum boundaries

An algorithm can be correct and still be unsuitable: it may take too long, consume too much memory, or violate the input contract. Complexity analysis describes how the resources needed by an algorithm change as the size of its input changes. Constraint analysis connects this description to the actual problem and its resource budgets. The objective is not to memorize a ranking of Big-O expressions. It is to make and defend an engineering decision.

For example, checking whether a batch contains repeated IDs can be done by comparing every pair, or by recording previously seen IDs. Both can be correct. The first repeats work but needs little extra storage; the second reduces typical work but needs more memory. Which is preferable depends on the contract, data distribution, resource limits and execution environment.

### 1.1 Learning outcomes

By the end of the first pass, you should be able to:

1. Define input size, legal inputs, measurement scope and a cost model before counting operations.
2. Derive counts for a scan, independent and dependent nested loops, a doubling loop and a simple recursive function.
3. Distinguish upper, lower and tight bounds; distinguish best, worst, average, expected and amortized costs.
4. Account for temporary allocations, retained state, recursion frames, input and output separately.
5. Compare alternatives under time, memory, correctness and mutation requirements without inventing elapsed-time guarantees.
6. Fill the blank analysis record in Section 4, justify a candidate, and link proof, test and benchmark evidence.
7. Explain where assumptions fail, reproduce a small observation and revise the decision on a new task without AI assistance.

Advanced revisit outcomes include bit-sensitive models, amortized operation sequences, preprocessing/query trade-offs, and cost-versus-quality decisions for applied systems. These are introduced here at the level needed to use the template; formal lessons belong to the modules below.

### 1.2 Prerequisite and ownership map

| Curriculum owner | Reuse or revisit |
|---|---|
| Stage `01-Programming & Computational Thinking/`, modules 01, 02, 03, 04 | Contracts, loops, arithmetic, functions, state, lists, sets, dictionaries |
| Same stage, 05 Problem Solving Collections and Algorithmic Habits | Basic growth and collection selection |
| Same stage, 09 Testing and Systematic Debugging; 14 Standard Library Toolkit; 21 Profiling Memory and Runtime Performance | Test design, timers, measurement and memory tools |
| DSA `00-Stage-3-Overview/` | Discrete mathematics readiness and learning sequence |
| DSA `01-Complexity-and-Big-O/` | Formal asymptotic notation, case analysis, amortization, cost models, recursion, empirical constraints and computational limits |
| DSA 02 and 03 | Interview reasoning, correctness and Python toolkit |
| DSA 04–28 | Apply the standard to individual patterns, structures and design paradigms |
| DSA 29–32 | Apply constraints to streaming, storage/indexes, retrieval and resource scheduling |
| DSA 33–38 | Unseen problems, assessment review, role-specific practice and capstone defense |

Before starting, count the comparisons in a three-element pair scan, explain how a set differs from a list, and trace a loop changing an index. If you cannot, revise the relevant Stage 1 material. Do not require advanced graph, DP or range-query mastery for this introductory file.

### 1.3 Related shared documents

| File | Relationship to F05 |
|---|---|
| [README.md](README.md) | Shared evidence workflow and stage navigation |
| [algorithm-template-and-correctness-proof-template.md](algorithm-template-and-correctness-proof-template.md) | Defines the contract, candidate, correctness proof and termination; a cost argument does not replace it |
| [applied-algorithm-benchmark-template.md](applied-algorithm-benchmark-template.md) | Owns empirical timing, memory scope, raw observations and experimental limitations |
| [brute-force-oracle-and-differential-testing-template.md](brute-force-oracle-and-differential-testing-template.md) | Checks semantic equivalence with an independent oracle |
| `pattern-recognition-and-counterexample-template.md` | Records applicability conditions and rejected methods |
| `problem-record-and-source-attribution-template.md` | Owns the stable problem ID, contract and attempt history |
| `python-reference-implementation-and-test-template.md` | Owns executable implementation and test evidence |
| `online-assessment-review-template.md` | Owns diagnosis and permitted assessment evidence |
| `readiness-rubric-and-remediation-template.md`, `spaced-repetition-and-error-log-template.md` | Own mastery gates, errors and reassessment |

The latter documents are scheduled separately; their names identify intended owners, not a claim that their bodies are already available. The roadmap's learning order is F02 → F05 → F12 → F04 → F10 → F03 for foundational engineering practice, even though files are generated in tree order. Use this document provisionally alongside the available records and revisit it after the remaining templates are authored.

## 2. Fundamental concepts and mathematical tools

### 2.1 Input size and the cost model

The input is the data supplied to an algorithm. Its *size* is a parameter describing the amount of work-relevant information. A cost model specifies which primitive operations we count and how much each costs. Neither is automatically determined by the number of lines in the code.

| Symbol | Example meaning | Why it matters |
|---|---|---|
| n | Number of list elements or records | A scan may visit all n elements |
| m | Number of elements in a second collection | A cross-product can require n × m comparisons |
| V, E | Number of graph vertices and edges | A graph traversal can depend on both |
| b | Maximum bit length of an integer operand | Arithmetic or hashing large integers may cost more |
| k | Number of emitted results, or requested top-k (define explicitly) | Materializing k results costs resources even if discovery is cheap |
| q, u | Numbers of queries and updates | Preprocessing may be worthwhile only for repeated requests |
| r, c | Rows and columns of a rectangular matrix | Visiting all cells requires r × c visits |

Do not conflate an integer's *numeric value* with the number of bits required to represent it. For positive N, the bit length is floor(log₂ N) + 1. Counting from 1 to N costs Θ(N) iterations, which can be exponential in the bit length b (when N is near 2^b). State whether complexity is expressed in terms of N or b. Likewise, a file with n records of widely varying length may need a byte or character count in addition to n.

**Unit-cost model.** For introductory analysis, treat array index access, reference assignment, comparison and arithmetic on bounded-size values as constant-cost operations. One conventional word-RAM model assumes machine words large enough for addresses and relevant small integers, with specified word operations charged constant cost. This abstracts from instruction timing, cache behavior and the exact Python interpreter. If you count equality tests only, label that choice; an equality test count is not a total instruction count.

**Bit-sensitive model.** When values can grow, refine the model. Python integers support arbitrary precision subject to resources. Operations such as addition, equality and hashing can depend on operand length; multiplication and division may use different algorithms for different sizes. A simple representation with b-bit integers requires O(b) bits per value. For addition of two b-bit operands, a digit-by-digit model takes O(b) bit work; do not apply that bound indiscriminately to every operation or claim an exact CPython implementation cost without inspecting the relevant version. A comparison can finish sooner when lengths or leading digits differ. If an algorithm computes large sums, include the bit length of the sums, not just the initial inputs.

**Scope.** Say what begins and ends the analysis: algorithm core, validated function, whole CLI, or service request. Parsing input, building a hash table, sorting, validation, serialization, copies and emitting results can all change end-to-end complexity. Count preprocessing separately only if the caller really can reuse its result.

### 2.2 Counting elementary work

Let C(n) be the count of chosen operations on an input of size n. If the cost per operation is bounded by constants and the remaining work is of no greater order, C(n) can help bound the running time T(n). A count is an exact mathematical quantity under a defined model, not a measured number of milliseconds.

```text
for each element of a list of length n:
    process the element once
```

This executes the body n times. If `process` is constant cost and the loop has constant-cost control, the running time grows linearly. If `process` sorts another list of length m, ignoring that call would be incorrect.

For two independent loops run sequentially, one of length n and one of length m, the cost adds: Θ(n + m) under the unit-cost model. For a nested loop that visits all n × m pairs, multiply: Θ(nm). If both lengths are n, sequential scans cost Θ(n), whereas visiting every ordered pair costs Θ(n²). Dependent ranges must be summed; do not mechanically multiply loop bounds.

### 2.3 Asymptotic notation

Asymptotic notation describes growth for sufficiently large inputs. For eventually nonnegative functions f(n) and g(n), the following definitions apply.

| Notation | Meaning | Formal condition |
|---|---|---|
| O(g(n)) | Asymptotic upper bound | There exist c > 0 and n₀ such that f(n) ≤ c g(n) for every n ≥ n₀ |
| Ω(g(n)) | Asymptotic lower bound | There exist c > 0 and n₀ such that f(n) ≥ c g(n) for every n ≥ n₀ |
| Θ(g(n)) | Tight asymptotic bound | There exist positive c₁, c₂ and n₀ such that c₁g(n) ≤ f(n) ≤ c₂g(n) for every n ≥ n₀ |

For f(n) = 3n + 7 and n ≥ 1, we have 3n ≤ f(n) ≤ 10n. Thus f(n) is Θ(n), and it is also O(n²). O(n²) is a valid but less informative upper bound in this example. Ω(n) is not a synonym for best case, and O(n) is not a synonym for worst case. First decide *which cost function* you are bounding, then choose notation. A best-case function can have a tight bound; a worst-case function can have both upper and lower bounds.

Constant factors and lower-order terms are suppressed by asymptotic notation, not erased from actual execution. A Θ(n) implementation can be slower than a Θ(n²) implementation for some small inputs. Compare theoretical expressions, constants, workload and empirical observations together.

| Common growth | Example under a suitable model | Work as n doubles (large n, representative leading term) |
|---|---|---|
| Θ(1) | Read one list element | Same order |
| Θ(log n) | Repeated halving | Adds a constant number of steps |
| Θ(n) | Complete scan | About 2× |
| Θ(n log n) | Conventional balanced comparison merge sort | A little more than 2× |
| Θ(n²) | Compare every pair | About 4× |
| Θ(n³) | Three full nested loops | About 8× |
| Θ(2^n) | Enumerate all subsets, counting one visit per subset | Factor 2^n (not a constant) |
| Θ(n!) | Enumerate all permutations, counting one visit per permutation | Factor (2n)!/n! |

The enumeration examples count visits only. Copying each full subset or permutation into an output list can require additional work and storage. Logs of different fixed bases differ by a constant factor; for exact counts, the base and rounding matter.

### 2.4 Best, worst, average, expected and amortized cases

Let T(x) be the running cost on a specific valid input x. For all valid inputs of size n, the best-case cost is the minimum and the worst-case cost is the maximum (or an appropriate supremum if the domain has unbounded operand costs). For this introductory model, operand size is bounded or parameterized separately.

| Analysis type | Question answered | Required evidence |
|---|---|---|
| Best case | How cheap can a legal input of this size be? | A lower bound and a legal input attaining that order |
| Worst case | What is a valid upper bound over all legal inputs? | Upper bound; a family attaining it if claiming tightness |
| Average case | What is the average over a specified input distribution? | Distribution and expected-cost derivation |
| Expected cost | What is the expectation over explicitly identified randomness (e.g. a randomized algorithm, input distribution or hash model)? | Random variable and probability model |
| Amortized cost | How expensive is a sequence of operations in total, even if individual operations are expensive? | Sequence bound; no probability assumption needed |

For a scan searching for a target, an immediate match needs one comparison, whereas an absent target needs n. If the target is guaranteed to occur exactly once and its position is uniformly distributed, the expected comparison count is (1 + 2 + … + n)/n = (n + 1)/2. If it is frequently absent, a different distribution is necessary. The average case is not obtained by taking the mean of best and worst unless a particular distribution happens to justify it. A benchmark median over a small input family is not an average-case mathematical bound.

Hash-table operations are often described with expected or typical constant-time lookup under suitable key/hash assumptions and amortized insertion growth. A fixed deterministic implementation does not become randomized merely because we call its cost expected. State the model over which the expectation is taken, or describe a conditional typical bound rather than promising it universally. Collisions, costly hash/equality operations and resizing can make individual operations expensive.

### 2.5 Auxiliary, output and total memory

Auxiliary space means additional working storage, excluding the input and separately accounting for the returned output under the convention used here. State this convention every time. Peak memory counts simultaneously live storage, not the sum of all allocations over time. In this file, reference slots and bounded-size values are unit-cost unless stated otherwise.

```text
Existing input           n values      (not auxiliary)
Working copy             n references  (auxiliary)
Temporary state          counters      (auxiliary)
Returned list            k references  (output)
Runtime + allocator + other live data  (process overhead)
```

If a function constructs an output list directly, count it in the output column, not again in auxiliary space; count temporary extra buffers separately. If a generator yields k results, cumulative output may be large but peak retained memory depends on the generator, consumer and buffered results. If values alias existing objects, avoid double-counting their object storage. Peak process memory is not obtained simply by summing asymptotic expressions; allocator overhead, concurrent allocations, interpreter state and memory sharing matter.

Example: copying `values[:]` allocates a new list of references to the existing elements; it does not deep-copy the objects. Repeated copies can dominate work. Recursion may retain local variables and slices until frames unwind. A Python `range` stores a compact representation rather than constructing a list of all its elements; `list(range(n))` materializes n entries. Creating an output list of n values uses Θ(n) output slots even if auxiliary work is constant.

## 3. Derivation methods and constraint-driven workflow

### 3.1 Dependent loops: count pairs rather than lines of code

For every index i, compare only later indices j > i. For n = 4, the valid pairs are `(0,1)`, `(0,2)`, `(0,3)`, `(1,2)`, `(1,3)`, `(2,3)`.

| i | Number of later positions |
|---:|---:|
| 0 | 3 |
| 1 | 2 |
| 2 | 1 |
| 3 | 0 |

For any n ≥ 0, C(n) = Σ(i=0 to n−1)(n−1−i) = n(n−1)/2. To derive this, write the increasing sum 0 + 1 + … + (n−1) and the same sum reversed; their termwise sum has n terms each equal to n−1. Divide by two. For n ≥ 2, n²/4 ≤ C(n) ≤ n²/2, giving Θ(n²) comparisons. This is the full-enumeration count; an early return can reduce it. If each comparison itself costs O(b), a conservative bit-sensitive upper bound is O(n²b) under the simple comparison model.

### 3.2 Logarithmic loops: count how many times a quantity doubles

Starting at i = 1, repeatedly double i while i < n. For n = 9, the successive values are 1 → 2 → 4 → 8 → 16. Four body executions occur. After t executions, i = 2^t. The smallest t with 2^t ≥ n is ceil(log₂ n) for integer n ≥ 1; for n = 1, it is zero. Under the bounded-word model this is Θ(log n) for growing n, with Θ(1) working words. If arbitrary-precision arithmetic on i is significant, refine time and space in terms of bit length. For n = 0 this particular function's contract rejects the input, not silently evaluates log₂ 0.

Nested dependent loops can behave very differently. If the outer loop visits sizes 1, 2, 4, … less than n, and the inner loop performs exactly i operations at each size, total work is a geometric sum less than 2n, hence Θ(n) for n ≥ 2, not Θ(n log n). Count actual inner work at each outer iteration.

### 3.3 Recursion: calls and live stack depth are different quantities

A recurrence relates the cost of a problem to smaller problems. For a function that makes one call on n−1 and performs constant additional work, T(0) = Θ(1), T(n) = T(n−1) + Θ(1). Expanding n times gives Θ(n+1), usually written Θ(n) as n grows. The call chain contains n+1 simultaneous frames at its deepest point; if each frame holds constant working words, auxiliary stack space is Θ(n). Python has a recursion limit; a mathematical bound does not ensure deep recursion is executable. The lab caps recursion at 64 to keep the experiment small.

For a simple balanced binary recursion on powers of two with two calls on n/2 and constant nonrecursive work, T(n) = 2T(n/2) + Θ(1), T(1) = Θ(1). There are log₂ n levels below the root and 2n−1 total nodes, yielding Θ(n) work. If the calls execute sequentially and keep only constant frame state, peak stack depth is Θ(log n), not Θ(n). If the nonrecursive work is Θ(n) (such as merging two halves), the recurrence changes to Θ(n log n) because each level performs Θ(n) work. Temporary arrays and returned values then need separate analysis; stack depth alone is not the memory bound. Formal recurrence techniques are revisited in the owner modules.

### 3.4 Amortized analysis: a dynamic-array model

Consider an initially empty array with capacity 1. Append writes one value; if full, allocate a new array of twice the capacity and copy all existing entries. The model counts writes and copied entries, not allocator internals.

| Append number | Capacity after operation | Entries copied | New entry writes |
|---:|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 2 | 2 | 1 | 1 |
| 3 | 4 | 2 | 1 |
| 4 | 4 | 0 | 1 |
| 5 | 8 | 4 | 1 |
| 6–8 (three operations) | 8 | 0 | 3 |
| 9 | 16 | 8 | 1 |

Nine appends copy 1+2+4+8 = 15 entries and write nine, for 24 counted moves. In general, final capacity C is a power of two; for n ≥ 1, n ≤ C < 2n. Total copies are C−1, so total moves are n+C−1 < 3n. Since n writes are necessary, aggregate work is Θ(n), or Θ(1) amortized per append over this sequence. A single growing append may still take Θ(n) at size n. No random distribution was used.

This is an idealized doubling array, not a simulation of CPython's actual list growth policy. CPython uses over-allocation and can offer amortized constant-time append under the usual model; its precise growth schedule and allocation behavior are version dependent. During growth, old and new buffers may coexist, so peak auxiliary buffer usage must include both where applicable. More formal aggregate, accounting and potential methods belong to DSA 01. Later, a monotonic stack can use similar reasoning: if each item is pushed once and popped at most once, total push/pop operations over n items are O(n), assuming constant-cost stack operations (or their aggregate bound). The proof that the stack algorithm is correct is separate.

### 3.5 Output-sensitive and preprocessing-sensitive costs

A problem may require returning every matching record. If k matches must be materialized, producing them costs at least Ω(k) time and output slots in a unit-output model. A scan that inspects n records and appends each of the k results has Θ(n+k) time under constant-cost predicate and amortized append, Θ(k) output slots and O(1) auxiliary words if no extra working storage is retained. Since k ≤ n in this example, Θ(n+k) simplifies to Θ(n), but the explicit output term explains memory. For joins, k can exceed either input length; do not hide it.

For repeated immutable range-sum queries over a list of n values, a direct query on half-open bounds [l,r) reads r−l elements. Build a prefix table P with P[0]=0 and P[i+1]=P[i]+values[i]. Then P[r]−P[l] equals the sum in [l,r). For `[2,-1,4,3]`, P is `[0,2,1,5,8]`, so query [1,3) gives 5−2=3. The build costs Θ(n) time and Θ(n) retained extra words, each valid query Θ(1) time and Θ(1) per-query auxiliary words. For q queries, direct worst-case total Θ(qn) if every query spans n entries, versus Θ(n+q) for build plus queries. More precisely, direct total is Θ(q+Σ(r−l)). If q=1 and the queried region is tiny, building the table may be wasteful. Updates invalidate a simple prefix table: a single point change can require adjusting Θ(n) entries in the worst case. DSA 05 and 25 own the full range-query and update design. These bounds assume bounded-size sums; if sums grow, account for their bit length.

### 3.6 Python operation costs: use the correct implementation assumptions

The table describes useful CPython-oriented models for ordinary built-in containers, not guarantees imposed on all Python implementations. Assume valid indices, bounded-size values, usual list state, and constant-cost element operations where specified. The exact implementation version, key costs and workload must be recorded for performance-sensitive claims.

| Operation | Working time model | Memory / caveat |
|---|---|---|
| `len(a)`, `a[i]` on list | Θ(1) | Valid index; no traversal |
| `x in a` on list | O(n), Θ(n) worst case | Equality may be expensive; early hit can stop |
| `a.append(x)` | O(1) amortized | Growth can copy O(n) references on an individual operation |
| `a.insert(0,x)` / `a.pop(0)` | Θ(n) for large lists | Shift references; resizing can add work |
| `a[l:r]` for ordinary slice with s selected entries | Θ(s+1) | Θ(s) new reference slots |
| `x in seen`, `d[key]` lookup | Expected O(1) under suitable hashing | O(n) pathological probing/equality work; hash and equality cost separate |
| Set/dict insertion | Expected amortized O(1) under suitable hashing and growth assumptions | Resizing and collisions; per-operation worst case not constant |
| `list.sort()` | O(n log n) worst-case time under constant-cost comparisons | Adaptive, modifies list, may allocate O(n) temporary reference storage |
| `sorted(a)` | O(n log n) worst case for list input | New list plus sorting workspace; preserves original list |
| `bisect_left(a,x)` | O(log n) comparisons on a sorted list | Insertion point is not by itself proof of equality |
| `insort_left(a,x)` | O(n) worst-case time | Logarithmic search followed by shifting in a list |
| `deque.append`, `deque.popleft` | O(1) typical end-operation model | End access; do not assume middle indexing constant |

Python integer keys can have collisions, even without user-defined methods. In CPython's numeric hashing scheme, large positive integer multiples of the hash modulus can share a hash. This is one reason expected fast membership must not be a deterministic guarantee. If constructing such a family as n grows also increases the bit length b, keep b visible in the cost model. A quadratic number of probes/equality opportunities does not imply every comparison costs exactly one unit in the real interpreter. Never exhaust memory or generate huge integers merely to demonstrate a worst case.

### 3.7 A repeatable workflow for a defensible decision

1. **Read the contract.** Define valid data, output, equality, mutability, allowed approximations and required failure behavior. Reject candidates that cannot satisfy it, regardless of speed.
2. **Record constraints.** Note maximum/minimum sizes, multiple parameters, key lengths, ordering, duplicate distributions, number of operations and budgets. Separate explicit requirements from teaching assumptions and unknowns.
3. **Select scope and cost model.** Separate algorithm core from validation, preprocessing, I/O, concurrency and output. Name the counted operation and assumptions.
4. **Derive costs.** Count loops, calls and data-structure operations; prove upper bounds and witness families for tight bounds. Separate worst, typical, expected and amortized labels. Compute peak live auxiliary and output memory.
5. **Evaluate alternatives.** Include a simple baseline, candidates and counterexamples; tie the decision to proof and tests. If none is feasible, investigate another algorithm or discuss contract changes rather than declaring a false pass.
6. **Translate to budgets.** Substitute explicit maximum sizes into counts; estimate bytes only under documented representation assumptions. Do not use a universal operations-per-second constant for Python. A model can identify risky growth without proving a timeout.
7. **Measure appropriately.** Use F03 for representative inputs, repeated timing, separate memory observations, raw data and scope. Confirm correctness before comparing. Use total process peak or the actual judge's accounting method if a total-memory constraint is relevant.
8. **Decide and record uncertainty.** Separate observed passes, theoretical expectations and pending target validation. Record next actions and re-evaluate when requirements, code, interpreter or workload change.

### 3.8 Time-limit exceeded versus memory-limit exceeded

TLE and MLE are observed resource failures when a platform reports them, not conclusions that can be established from a complexity label alone. A timeout might arise from repeated work, slow parsing, costly comparisons, excessive I/O, blocking or runtime overhead. Memory failure may arise from copies, retained objects, recursion, output, data-structure capacity, or other process overhead. An allocation error or recursion error is not necessarily the same as a judge's MLE category. Follow the permitted feedback and actual accounting rules.

A hypothetical 1-second and 64 MiB total budget means 1,000 milliseconds and 64 × 2^20 = 67,108,864 bytes. It does not imply that you may perform some fixed number of comparisons or store exactly 67,108,864 bytes of list content. The input, runtime, other live objects, allocator and output consume part of the limit. In a service, define whether latency includes waiting, transfer and queueing, and whether memory is per request, per worker or process-wide. A median from a microbenchmark cannot certify a worst-case deadline or tail-latency target.

## 4. Reusable blank complexity and constraint analysis template

Copy the following form into a problem-specific record. Keep this master file unchanged. R = required, O = optional; write `N/A — reason` for inapplicable fields and `Pending — owner — next check` for missing evidence. Environment and code revision/hash are required when reporting execution. Use `draft`, `checked`, `blocked`, or `approved` according to actual evidence; do not invent approval. A checked record is not a guarantee of deployment readiness.

````markdown
# Complexity and Constraint Analysis — [problem ID / title]

## A. Record identity and traceability (R)
- Problem ID:
- Schema version:
- Author / date:
- Status:
- Contract reference and revision (F11/F02):
- Candidate implementation / revision or hash (F12):
- Proof / test / benchmark evidence references (F02/F04/F03):
- Reviewer or approver (O; actual only):

## B. Inputs, outputs and constraints (R)
- Legal input and output:
- Size parameters and units (n, m, V/E, b, k, q, u as applicable):
- Lower/upper limits, ordering, duplicates, value sizes:
- Mutation / side effects / invalid-input policy:
- Exactness or permitted approximation and quality target:
- Expected workload and distribution, if known:
- Constraint origin: specified / inferred / illustrative / unknown:
- Scope: core / wrapper / end-to-end; what is included/excluded:

## C. Cost model (R)
- Counted primitive(s) and unit:
- Cost per primitive / representation / interpreter assumptions:
- Probability model, if making expected/average claims:
- Amortization sequence and initial state, if applicable:
- Bit-length assumptions and arithmetic cost (R if relevant; otherwise O):
- Assumption failure and adversarial inputs:

## D. Candidate derivations (R; repeat for every relevant candidate)
- Candidate and contract compatibility:
- Pseudocode or code reference:
- Exact count, sum, recurrence or other derivation:
- Best-case time and witness:
- Worst-case time, upper bound and tightness witness if claimed:
- Average/expected/amortized bound with assumptions, or N/A reason:
- Preprocessing / query / update cost, or N/A:
- Auxiliary peak working space and why:
- Input footprint / output space / total memory accounting:
- Termination / stack depth where relevant:
- Uncertainty and limitations:
- Optional: potential function, distribution analysis, sensitivity plot:

## E. Constraint and alternative comparison (R)
| Candidate | Correct / contract-compatible? | Time (case/model) | Auxiliary | Output | Risk / limits |
|---|---|---|---|---|---|
| Baseline | | | | | |
| Candidate | | | | | |

- Maximum input substituted into count(s):
- Runtime budget and scope / unit / authority:
- Memory budget and scope / unit / authority:
- Other quality / accuracy / throughput requirements:
- Estimated representation/bytes with assumptions (if available):
- Feasibility evidence: pass / fail / pending, per budget:

## F. Empirical evidence (R; pending or N/A with reason when not needed)
- Benchmark record ID and raw data reference (F03):
- Environment / interpreter / dependencies / code revision or hash:
- Dataset family, sizes, generator, seed or deterministic description:
- Repetitions, timing statistic and units:
- Memory metric / scope / inclusion and exclusion:
- Correctness gate before comparison (F04):
- Observations and limitations:
- Target-environment evidence or pending check:

## G. Decision, verification and follow-up (R)
- Selected candidate or no feasible candidate:
- Rationale and rejected alternatives:
- Theoretical claims vs observed results vs assumptions:
- Verification method/result and evidence location:
- Remaining risks / remediation / owner / next check:
- Reanalysis triggers (contract, workload, code, runtime, budget changes):
- Independent explanation / unseen variant evidence (F13/F15):
````

The identity section connects all records; the input section prevents moving the goalposts; the model prevents treating hidden work as free; the derivation explains growth and space; the comparison translates mathematical results into constraints; the empirical section provides measured evidence without confusing it with proof; the decision records why a choice is justified and what remains unknown. For a small exercise, use short entries rather than inventing detailed benchmark requirements. For a capstone, expand the relevant fields and link raw artifacts rather than copying entire logs into every record.

## 5. Completed template — DSA-DEMO-001 duplicate detection

This is an instructor-authored worked record, not an independent learner submission. The same problem ID and contract are used in F02–F04.

### A. Identity and traceability

| Field | Completed entry |
|---|---|
| ID / title | `DSA-DEMO-001` / Exact duplicate existence |
| Schema / author / date | F05 proposed 1.0 / instructional example / 15 December 2026 |
| Status | `checked` for stated model and local educational evidence; target budget pending |
| Contract/proof | F02, duplicate-detection example |
| Correctness/test evidence | F04, original independent test lab; F05 instrumented lab in §6 |
| Benchmark | F03, §7, raw CSV and environment metadata; reused observations, not a fresh timing run |
| Independent learner evidence | Pending — learner — complete Section 9 without assistance |

### B. Inputs, outputs and constraints

Input: an exact ordinary Python list of exact integers, no concurrent mutation. Two distinct indices with equal values constitute a duplicate. Return a Boolean, preserve input contents/order, accept empty/singleton, negative and zero values, reject non-list objects, custom list subclasses and non-exact integers (including bool) at the public boundary. The core assumes valid input; the validated wrapper checks the entire list on valid calls. No sorting precondition. No returned indices or counts in the public contract. Section 6 adds diagnostic counters in separate teaching functions; those tuples are not the public result.

Let n be list length. For introductory analysis, treat values, indices and counters as bounded-size words with constant-cost comparisons/hash computation; for large integers add b, maximum bit length. A planning scenario assumes n ≤ 100,000, time ≤ 1 second and total memory ≤ 64 MiB. These are illustrative constraints, not code-enforced limits or an actual judge specification. No production distribution is supplied. Scope: core costs first, full validation separately. All candidates must preserve input and compute exact answers.

### C–D. Baseline and candidate cost derivations

**Baseline:** enumerate each pair of distinct indices i<j, stop at first match. F02 establishes correctness. On distinct inputs, exactly n(n−1)/2 comparisons occur, and no legal input can require more comparisons. A distinct list is a witness for worst-case Θ(n²) under the stated model, as long as the admissible key universe permits n distinct keys. A match at positions 0 and 1 gives best-case Θ(1) for n ≥ 2. Empty and singleton require no pair comparisons, but the function still has constant control overhead. Average-case bound is not specified because the input distribution is unknown. Auxiliary space Θ(1) working words (indices and loop state); output one Boolean. If counters or indices require multiple words under a bit model, account for them explicitly.

**Candidate:** scan values; check membership in a set of previous values; return true on a hit, otherwise insert. The F02 invariant states that all processed values are distinct and the set equals their elements if the algorithm has not returned. If the first repeat is at zero-based index t, there are t+1 membership calls and t insert calls, with peak t distinct keys. Without a repeat, there are n membership calls and n insert calls, with peak n keys. A set method call is not necessarily one hash-table probe. Under the model of expected constant-time lookups and expected amortized constant-cost insertion, all-distinct input has expected Θ(n) time. A single operation can be costly due to resizing or collisions. With pathological collisions, O(n²) probe/equality work is possible under a model counting each probe/comparison as constant; this is not a universal real-time bound for arbitrary-length integers. Do not claim a tight worst-case for a restricted key universe unless you show an admissible witness family. A match at positions 0 and 1 requires Θ(1) core work and constant peak entries. The core has O(n) auxiliary entries in general, Θ(n) for distinct input under ordinary hash table storage assumptions, and a Boolean output. Resizing may temporarily allocate extra slots, changing constants, not the stated linear upper bound for this insertion-only workload.

**Wrapper:** for every valid input, validate that it is an exact list and every element is an exact integer before calling the core. This adds Θ(n) time, Θ(1) auxiliary words and no output materialization beyond the Boolean. Even if a duplicate occurs immediately, the best-case valid-input wrapper takes Θ(n) time. An invalid input may be rejected early, which is a different contract outcome. Do not compare the wrapper's total work to the other algorithm's core alone.

**Alternative:** `sorted(values)` then scan adjacent values. Sorting groups equal integers, so adjacent checking is valid after sorting. Under bounded comparisons, sorting costs O(n log n) worst-case time on CPython, with O(n) auxiliary references (new list and sort workspace); the scan adds O(n). Sorting in place would violate the existing no-mutation requirement; even if permission changed, Python's in-place sort can allocate linear temporary storage. Neither variant guarantees constant auxiliary space. A further alternative, a bitmap for a known small bounded integer domain of size U, can offer O(n+U) initialization/scan work and O(U) flag slots (or packed bits with a suitable representation). The current contract does not establish such a domain, so that specialized candidate cannot be selected without a valid fallback or changed requirements. Approximate membership would not satisfy this exact contract by itself.

### E. Compare constraints and alternatives

| Candidate, core scope | Time (model and case) | Auxiliary peak | Output | Contract |
|---|---|---|---|---|
| Pair enumeration | Θ(n²) worst; Θ(1) best for n≥2 | Θ(1) words | Boolean | Compatible |
| Set scan | Expected Θ(n) distinct under hash assumptions; collision risk; Θ(1) best for n≥2 | O(n) entries | Boolean | Compatible |
| Copy, sort, scan | O(n log n) worst under bounded comparisons | O(n) references/workspace | Boolean | Compatible |
| In-place Python sort, scan | O(n log n) worst under bounded comparisons | Can be O(n) | Boolean | Incompatible: mutates input |
| Bounded-domain bitmap | O(n+U) under direct-address model | O(U) flags | Boolean | Requires additional domain contract |

For n = 100,000 distinct elements, pair count = 100,000 × 99,999 / 2 = **4,999,950,000**. The set makes 100,000 membership and 100,000 insertion calls, and retains at most 100,000 keys. These counts are not comparable as CPU instructions: one set operation can involve multiple probes, a hash computation and allocation. They give a strong reason to investigate the set candidate for large distinct workloads. They do not prove the candidate meets a second or 64 MiB. A hypothetical array of 100,000 8-byte reference slots would occupy 800,000 B (about 0.763 MiB) for the slots alone; actual list capacity, integer objects and hash-table entries require other accounting. Do not extrapolate the table's measured small-input memory linearly into a guaranteed memory pass.

### F. Empirical evidence: use F03, do not invent a new benchmark

The following are recorded measurements from `applied-algorithm-benchmark-template.md`, §7 (F03), CPython 3.13.5, Linux x86_64, deterministic distinct and early-duplicate input families. Each timing statistic is a median of five batch-normalized observations. Cyclic GC was disabled by `timeit` during timing; input creation was excluded. The memory measurement was separate, and measures peak traced Python allocations during the core call, excluding existing input. Raw measurements, code hash and full environment are in F03. Host load was not measured. Correctness checks preceded comparison. These are not measurements of the instrumented F05 functions.

| Input family | n | Pair median (µs) | Set median (µs) | Pair traced peak (B) | Set traced peak (B) |
|---|---:|---:|---:|---:|---:|
| Distinct | 100 | 162.183 | 4.588 | 128 | 10,504 |
| Distinct | 500 | 3,911.426 | 19.092 | 252 | 41,224 |
| Distinct | 1,000 | 15,221.013 | 39.355 | 284 | 41,224 |
| Early duplicate | 1,000 | 0.169 | 0.133 | 188 | 264 |

Doubling the distinct input from 500 to 1,000 gives approximately 3.89× measured median time for pair enumeration and 2.06× for the set scan. The ratios are consistent with the modeled growth on these families but do not prove the bounds. The peak traced set allocation at 500 and 1,000 happens to be equal due to allocation behavior; that is not evidence of constant space. The set is much faster on this measured distinct family, yet it needs more extra memory. The early-match timings are tiny and differ little in absolute terms; timer/call overhead and noise matter. No production latency, p99, RSS, process limit or target judge outcome has been established.

### G. Decision and follow-up

Carry forward the set scan provisionally for expected workloads where hashing is appropriate, exact answers are required and memory is sufficient. Retain pair enumeration as a simple reference/oracle and for tiny or severely auxiliary-space-constrained cases. Investigate alternatives if memory is insufficient or collision guarantees matter. Record the hypothetical 1-second/64 MiB target as **Pending**, not pass or fail for either candidate. Next action: benchmark the uninstrumented validated implementation on bounded representative sizes, record total process memory using the target accounting method, and verify both constraints in the target environment. Do not run the quadratic baseline at n=100,000 solely to see how long it takes. Record any imposed run limits. Reanalyze if the data distribution, integer length, mutation policy, exactness, platform or budget changes. Independent learner defense remains pending.

## 6. Practical Python laboratory — verify counts, not elapsed time

Save the following block as `complexity_lab.py` in an isolated practice workspace, then run `python complexity_lab.py`. Standard library only. The code is intended for Python 3.10+ syntax; the recorded run below is CPython 3.13.5 only. Do not measure the instrumented functions and compare their times directly with F03's uninstrumented cores: counters and returned tuples add work. The small recursive test is deliberately bounded; the dynamic-array simulation counts conceptual moves without allocating a large buffer.

The pair function increments before equality; the set function counts API calls and tracks the number of distinct stored entries. It does not measure internal probes, allocation bytes or processor instructions. The wrapper separately counts validation visits. The doubling test uses `(n-1).bit_length()` as an independent integer expression for ceil(log₂ n), avoiding floating-point rounding. Prefix queries use an independent slice-and-sum expected value on small finite domains; the prefix functions assume valid bounds and an unmodified table. No public-boundary validation is silently promised for them.

```python
from itertools import product
import platform
import unittest


def brute_count(values: list[int]) -> tuple[bool, int]:
    """Return duplicate existence and number of equality tests."""
    comparisons = 0
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            comparisons += 1
            if values[i] == values[j]:
                return True, comparisons
    return False, comparisons


def set_count(values: list[int]) -> tuple[bool, int, int, int]:
    """Return result, membership calls, add calls and peak entries."""
    seen: set[int] = set()
    checks = adds = 0
    for x in values:
        checks += 1
        if x in seen:
            return True, checks, adds, len(seen)
        seen.add(x)
        adds += 1
    return False, checks, adds, len(seen)


def checked_set_count(values: list[int]) -> tuple[bool, int, int]:
    """Return result, validated element count, and core membership calls."""
    if type(values) is not list:
        raise TypeError("expected an exact list")
    validated = 0
    for x in values:
        validated += 1
        if type(x) is not int:
            raise TypeError("expected exact integers")
    result, checks, _, _ = set_count(values)
    return result, validated, checks


def doubling_steps(n: int) -> int:
    if type(n) is not int or n < 1:
        raise ValueError("expected a positive exact integer")
    i, steps = 1, 0
    while i < n:
        i *= 2
        steps += 1
    return steps


def recursive_counts(n: int) -> tuple[int, int]:
    """For a small n, count calls and maximum active frames of this function."""
    if type(n) is not int or not 0 <= n <= 64:
        raise ValueError("expected an exact integer from 0 to 64")
    if n == 0:
        return 1, 1
    calls, depth = recursive_counts(n - 1)
    return calls + 1, depth + 1


def doubling_array_cost(n: int) -> tuple[int, int, int]:
    """Simulate capacity doubling: writes, copied entries, final capacity."""
    if type(n) is not int or n < 0:
        raise ValueError("expected a nonnegative exact integer")
    size, capacity, copies = 0, 1, 0
    for _ in range(n):
        if size == capacity:
            copies += size
            capacity *= 2
        size += 1
    return size, copies, capacity


def prefix_sums(values: list[int]) -> list[int]:
    prefix = [0]
    for x in values:
        prefix.append(prefix[-1] + x)
    return prefix


def range_sum(prefix: list[int], left: int, right: int) -> int:
    """Sum on [left, right), assuming a valid prefix table and bounds."""
    return prefix[right] - prefix[left]


class ComplexityTests(unittest.TestCase):
    def test_fixed_counts(self):
        cases = [([], False, 0, 0, 0), ([5], False, 0, 1, 1),
                 ([2, 4, 2], True, 2, 3, 2),
                 ([2, 4, 6], False, 3, 3, 3),
                 ([0, 0, 9], True, 1, 2, 1),
                 ([1, 2, 3, 3], True, 6, 4, 3)]
        for values, answer, pairs, checks, adds in cases:
            with self.subTest(values=values):
                original = values.copy()
                self.assertEqual(brute_count(values), (answer, pairs))
                self.assertEqual(set_count(values), (answer, checks, adds, adds))
                self.assertEqual(values, original)

    def test_exhaustive(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                original = values.copy()
                expected = any(items[i] == items[j] for i in range(n)
                               for j in range(i + 1, n))
                answer, pairs = brute_count(values)
                actual, checks, adds, peak = set_count(values)
                self.assertIs(answer, expected)
                self.assertIs(actual, expected)
                self.assertLessEqual(pairs, n * (n - 1) // 2)
                self.assertLessEqual(checks, n)
                self.assertEqual(checks - adds, int(expected))
                self.assertEqual(peak, adds)
                self.assertEqual(values, original)

    def test_distinct_counts(self):
        for n in (0, 1, 2, 4, 10, 100, 500, 1000):
            values = list(range(n))
            self.assertEqual(brute_count(values), (False, n * (n - 1) // 2))
            self.assertEqual(set_count(values), (False, n, n, n))
        self.assertEqual(100000 * 99999 // 2, 4999950000)

    def test_validation_scope(self):
        class ListSubclass(list):
            pass
        self.assertEqual(checked_set_count([0, 0, 8, 9]), (True, 4, 2))
        for bad in (None, (1, 2), [True, 1], [1, "1"], [[1]], ListSubclass([1])):
            with self.subTest(bad=bad):
                with self.assertRaises(TypeError):
                    checked_set_count(bad)

    def test_doubling(self):
        for n in range(1, 1025):
            self.assertEqual(doubling_steps(n), (n - 1).bit_length())

    def test_recursion(self):
        for n in range(65):
            self.assertEqual(recursive_counts(n), (n + 1, n + 1))
        with self.assertRaises(ValueError):
            recursive_counts(65)

    def test_amortized_model(self):
        for n in range(257):
            writes, copies, capacity = doubling_array_cost(n)
            self.assertEqual(writes, n)
            self.assertGreaterEqual(capacity, n)
            self.assertEqual(capacity & (capacity - 1), 0)
            self.assertEqual(copies, capacity - 1)
            if n:
                self.assertLess(copies, 2 * n)
        self.assertEqual(doubling_array_cost(9), (9, 15, 16))

    def test_prefix_queries(self):
        for n in range(5):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                prefix = prefix_sums(values)
                self.assertEqual(len(prefix), n + 1)
                for left in range(n + 1):
                    for right in range(left, n + 1):
                        self.assertEqual(range_sum(prefix, left, right), sum(values[left:right]))


if __name__ == "__main__":
    print(platform.python_implementation(), platform.python_version(), flush=True)
    print("n,pairs,membership_calls,add_calls,peak_entries", flush=True)
    for n in (4, 100, 500, 1000):
        values = list(range(n))
        _, pairs = brute_count(values)
        _, checks, adds, peak = set_count(values)
        print(f"{n},{pairs},{checks},{adds},{peak}", flush=True)
    print("early duplicate, core:", set_count([0, 0, 8, 9]), flush=True)
    print("early duplicate, wrapper:", checked_set_count([0, 0, 8, 9]), flush=True)
    print("doubling n=9:", doubling_steps(9), flush=True)
    print("recursion n=4:", recursive_counts(4), flush=True)
    print("array n=9:", doubling_array_cost(9), flush=True)
    print("prefix:", prefix_sums([2, -1, 4, 3]), flush=True)
    unittest.main(verbosity=2)
```

### 6.1 Observed execution output

The following output is from executing the complete code block in the stated interpreter (test runtime varies across machines). Code SHA-256 (UTF-8, LF, final newline): `67d96c9526f3e716e5941dd4f3e01af1228da0e8750cdcd30bb67f1c425f29bc`. The execution evidence belongs to this teaching lab, not an independent learner attempt:

```text
CPython 3.13.5
n,pairs,membership_calls,add_calls,peak_entries
4,6,4,4,4
100,4950,100,100,100
500,124750,500,500,500
1000,499500,1000,1000,1000
early duplicate, core: (True, 2, 1, 1)
early duplicate, wrapper: (True, 4, 2)
doubling n=9: 4
recursion n=4: (5, 5)
array n=9: (9, 15, 16)
prefix: [0, 2, 1, 5, 8]
test_amortized_model (__main__.ComplexityTests.test_amortized_model) ... ok
test_distinct_counts (__main__.ComplexityTests.test_distinct_counts) ... ok
test_doubling (__main__.ComplexityTests.test_doubling) ... ok
test_exhaustive (__main__.ComplexityTests.test_exhaustive) ... ok
test_fixed_counts (__main__.ComplexityTests.test_fixed_counts) ... ok
test_prefix_queries (__main__.ComplexityTests.test_prefix_queries) ... ok
test_recursion (__main__.ComplexityTests.test_recursion) ... ok
test_validation_scope (__main__.ComplexityTests.test_validation_scope) ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.036s

OK
```

### 6.2 Interpret the laboratory

- The pair counts 6, 4,950, 124,750 and 499,500 match the closed form for n=4, 100, 500 and 1,000. The test for n=100,000 checks arithmetic only, not 4.99995 billion real comparisons.
- The candidate uses n membership calls and n insert calls on distinct inputs. For `[0,0,8,9]`, the candidate returns after two checks and one insertion. The wrapper visits four elements before calling it. This makes visible why validation changes the best-case bound.
- Eight unit test methods pass, including six explicit count examples, 1,093 exhaustive duplicate inputs (lengths 0–6 over {-1,0,1}), eight distinct sizes, six invalid inputs, 1,024 doubling cases, 65 bounded recursive inputs, 257 append-sequence sizes and prefix queries for 121 lists of lengths 0–4. These groups are test observations, not counts of mutually unique inputs or proof of universal correctness.
- At n=9 the simulated array makes nine writes and fifteen copied-entry moves; capacity 16. That verifies the example in Section 3.4, not CPython's actual resize sequence. Recursion n=4 produces five calls and five active function frames in the model, excluding caller frames. The doubling loop n=9 executes four times.
- The tests constrain counts, results and nonmutation as appropriate. Correctness reasoning and mathematical derivation remain separate. Test success cannot prove asymptotic growth or guarantee wall-clock performance.

### 6.3 Troubleshooting the experiment

If a pair count is too large, check whether the inner range starts at `i+1`, not zero or i. A too-small count can result from returning after the first unequal pair. If the set counts disagree, inspect whether membership is checked before insertion. Do not count the number of elements in the set as bytes. If the prefix query is wrong, trace the initial zero and half-open interval convention; for an empty interval, P[l]−P[l] is zero. If recursion fails despite a small bound, inspect the environment and call stack; do not raise the system recursion limit to force an experiment. Use the test failure as a regression record rather than weakening the assertion to pass.

## 7. Advanced application and engineering trade-offs

Use the same analysis record as problems become richer. The examples below are models and design scenarios, not claims about a particular deployed system.

| Domain | Example and cost model | Constraint or trade-off |
|---|---|---|
| Backend engineering | Cache lookup using a hash map; record key size, capacity, eviction and expected lookup cost | Fast lookup versus memory, collisions and tail latency; a cache miss may trigger network work |
| Data engineering | Batch deduplication of n records, or repeated range aggregation | Exact set of unique keys grows with cardinality; external sorting or partitioning changes I/O and storage cost |
| ML engineering | Selecting top-k from n scores with a bounded min-heap | For 1≤k≤n, O(n log(k+1)) time and O(k) retained heap entries, plus sorting k results if ordered output is required; for tiny k, simple scans may suffice |
| AI engineering | Exact vector similarity search over n vectors of dimension d | Dot-product computation Θ(nd) scalar work under a bounded numeric model; output top-k selection adds its own costs; approximate indexes need quality metrics and build/memory costs |
| AI infrastructure | Priority scheduling with q insertions/removals and maximum queue size h | A binary heap supports O(log(h+1)) time per operation under the usual comparison model; queueing, concurrency and resource contention affect wall time |
| Graph-based workflows | Traversal with adjacency lists | O(V+E) visits when processing vertices and adjacency entries once; auxiliary visited/frontier O(V) excluding input graph; adjacency matrices change scan costs |

For approximate retrieval, compare latency at matched quality conditions (for example recall@k measured against exact top-k under a documented tie policy), and account for build time, index updates, memory and query distribution. Do not replace an exact contract with approximate behavior without authorization. For streaming, distinguish number of items processed from number retained; a fixed memory exact deduplication guarantee for unbounded distinct keys cannot be assumed without extra constraints or storage. For service workloads, algorithm work is not equal to end-to-end latency, and throughput is not simply the inverse of median per-request latency under concurrency. Use F03 for system-level experiments. These topics are revisited in DSA 17–18, 25, 29–32 and the capstone.

### 7.1 Sensitivity analysis

A useful analysis asks how a decision changes when a constraint changes. Suppose a query workload has n=10,000, q=1,000, and every query spans the full input. A direct method reads 10 million elements; building a prefix table reads 10,000 elements and each query uses a constant number of table accesses/subtractions. This is a count comparison, not a predicted time ratio. If q=1 and a query spans one element, the direct method reads one element while building the table reads 10,000. If updates are frequent, prefix rebuild/adjustment can dominate. A later range-query structure may balance updates and reads; evaluate under q and u, rather than claim preprocessing always wins. Include memory costs for the retained table.

Likewise, if the duplicate problem's memory budget tightens, a set may cease to be feasible. If no algorithm meets both exactness and resource requirements, document the conflict, evaluate alternatives with new measurements and seek explicit approval before modifying the contract. Do not secretly mutate the input or drop records.

## 8. Common mistakes, diagnosis and corrective actions

| Mistake | Why it is wrong | Correction / verification |
|---|---|---|
| Saying O(n) means worst case by definition | Bound type and case selection are independent | Specify e.g. worst-case Θ(n), expected O(n), best-case Θ(1) |
| Taking the mean of best and worst as average | No input distribution has been justified | Define distribution and expected-cost sum or record unknown |
| Treating average and amortized as interchangeable | Amortization bounds sequences without probability | Sum copying costs over n appends |
| Every nested loop is quadratic | Inner length can depend on outer index | Derive a sum; examine geometric growth |
| Every hash lookup is guaranteed O(1) | Collisions and key costs matter | State expected-model assumptions and failure risk |
| Every integer operation takes constant time | Large integers use variable-size representations | Include bit length b and operation cost |
| Counting only visible variables | Hidden copies, recursion, table storage and outputs consume memory | Draw live allocations and distinguish auxiliary/output/total |
| In-place sort must use constant auxiliary space | A mutating API does not establish constant auxiliary space | Check the sort's actual algorithm and memory model |
| Treating n recursive calls as peak n frames automatically | Many calls may run sequentially with shallow depth | Count total calls and maximum simultaneous frames separately |
| Inferring Big-O from a few timings | Finite measurements cannot establish an asymptotic bound | Derive mathematically and use measurements to test practical predictions |
| Using a fixed Python operations-per-second rule | Different operations, hardware, I/O and interpreter overhead differ | Derive counts and benchmark representative workload |
| Using traced allocation peak as RSS | Different measurement scopes | Record what was traced and measure target accounting separately |
| Timing baseline core versus validated candidate | Different work and interface scopes | Compare equivalent contracts and separately report validation |
| Choosing a fast method that violates the contract | Speed is irrelevant if result is invalid | Reject it or explicitly renegotiate requirements |

When a calculation is disputed, first agree on the input parameters and counted primitive, trace a tiny input, and derive the formula independently. If measured growth differs from expectations, inspect input families, constants, overhead, data sizes and implementation choices. Keep surprising results and explain them; do not delete samples merely to make a chart match theory.

## 9. Guided and independent practice

### 9.1 Guided exercises with checkpoints

1. Enumerate pairs for n=4. Checkpoint: six pairs, not sixteen; the pair formula counts only i<j. Explain why a duplicate at the last pair can still require full work.
2. Trace the doubling loop for n=8 and n=9. Checkpoint: three and four iterations. Explain why floor(log₂ n) would be incorrect for n=9.
3. Run the lab and compare the core and wrapper for `[0,0,8,9]`. Checkpoint: two membership calls versus four validation visits plus two membership calls. State the valid-input best-case bound of each.
4. Simulate capacity doubling for n=9. Checkpoint: nine writes, fifteen copies, capacity sixteen. Identify which append was expensive and why the average cost across this sequence is bounded without a probability model.
5. Inspect the F03 measurement table. Checkpoint: the set has the larger traced peak on distinct n=1,000, but the smaller median time. Neither has a certified 64 MiB total-memory pass.

### 9.2 Independent exercises — complete before viewing feedback

For each exercise, fill Sections B–E and G of the blank template; use Section F only when measurement is meaningful. Write your own derivation, expected results and test cases. Preserve your first attempt and label any assistance.

| Task | Required evidence |
|---|---|
| A. Analyze a loop that doubles i from 1 while i<n, but performs i constant-cost operations per iteration | Exact small-n trace, geometric sum, tight bound and working-space convention |
| B. Analyze a recursion with one call on n−1, then a variant that creates a list slice of length n−1 at each recursive step | Recurrence, peak live frame/array storage assumptions, separate time and memory; do not execute large n |
| C. Given lists of lengths n and m, compare direct all-pairs intersection-existence with building a hash set from one list and scanning the other | Contract, best/worst/expected distinctions, auxiliary entries, why hashing conditions matter; test empty and duplicates |
| D. Given immutable range queries, compare direct summation and prefix preprocessing for q=1 and q=1,000 under specified interval lengths | Total cost including build, output and memory; explain when the recommendation changes |
| E. Given n≤100,000 and a strict memory limit, propose a method for exact duplicate detection without input mutation | At least two valid alternatives; count work, state memory assumptions, mark target measurements pending, do not invent a judge pass |
| F. A candidate computes a large integer by repeatedly doubling from 1 for b steps | Explain the difference between b iterations and bit-sensitive arithmetic/space; state the representation and avoid unconditional constant-cost claims |

Advanced revisit after owner modules: derive the aggregate bound for a monotonic-stack problem (DSA 12) by charging each push and pop; compare preprocessing, query and update costs for prefix sums and a tree-based range-query structure (DSA 25); evaluate exact versus approximate retrieval at a fixed quality threshold (DSA 31). Include proof, test and benchmark records appropriate to each problem. Do not treat advanced tasks as prerequisites for this initial file.

### 9.3 Short independent knowledge check

Without notes, explain: why a tight worst-case bound is not a measured deadline; why an O(n²) upper bound on a linear algorithm is valid but weak; why output space must be reported; why a hash table may have nonconstant operation cost; how changing the cost model changes a claim; how to diagnose TLE versus MLE with authorized evidence. Then construct an example where a better growth rate is not enough to decide between two implementations.

## 10. Mastery verification and completion gate

Use a fresh beginner-level problem (not the completed example) and a changed-constraint variant. Submit the analysis record, your original attempt, proof/contract references, small verification cases and, when relevant, a bounded measurement or explicit pending status. Work independently before using AI or hints; if assistance was needed, record it and reattempt a fresh task without assistance. Do not claim mastery because the supplied code executed successfully.

| Gate | Observable acceptance criterion |
|---|---|
| Model and scope | Defines every relevant input parameter, primitive cost, assumption and inclusion/exclusion |
| Mathematical reasoning | Derives counts or recurrence, checks small cases, labels bounds/cases correctly and explains amortization separately from probability |
| Memory | Accounts for peak live auxiliary storage, input, output and relevant runtime overhead; distinguishes conceptual units from bytes |
| Constraint decision | Compares at least two candidates, rejects invalid contracts and justifies selection or infeasibility |
| Empirical integrity | Distinguishes measured results from theoretical growth and pending target evidence; never invents timing or memory passes |
| Independent transfer | Repeats the analysis for a changed constraint and defends every claim without AI or copied solution |

Pass all applicable checks for this foundational scope. A missing advanced topic is deferred to its owner, not scored as failure at entry. A wrong cost model, unresolved contract violation or invented benchmark result is a critical gap even if other work is strong. If a gate fails, record the symptom, root-cause hypothesis, targeted exercise and fresh reassessment in F13/F15. Revisit after DSA 01, then apply the record to every substantive algorithm and capstone. Keep template schemas in this shared module and actual instances with practice or project evidence. Use the stage completion standard when available for final progression; this file does not override it.

**End of File F05.**
