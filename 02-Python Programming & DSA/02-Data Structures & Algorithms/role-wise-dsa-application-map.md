# Role-wise DSA Application Map

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** `role-wise-dsa-application-map.md` — 07 of 09  
**Audience:** Beginner in DSA with preceding Python-stage exposure  
**Status:** Reviewed working edition; not frozen

## 1. Purpose and operating boundaries

This guide answers four questions: Which DSA knowledge do I need for a chosen engineering role? Why does that knowledge matter in actual workloads? Which advanced or specialist techniques should I study after the core? How can I demonstrate competence through independent coding, measured projects and a role-specific technical defense?

The 15 role names, module identifiers, recommended depths and emphasis in Section 3 come from the stage roadmap. The role profiles, examples, exercises, project selections, measurement plans and proposed decision rules that follow are instructional extensions, not hiring statistics, verified job requirements or evidence of your personal performance. They do not alter the project tree or topic classifications. A role may include several distinct jobs in industry; team responsibilities, seniority and company practices determine the actual depth needed.

**DSA is a component of engineering, not the complete discipline.** A correct Python heap implementation is not a production scheduler. An exact nearest-neighbor function is not a reliable RAG system. An algorithmic workload simulation is not a benchmark of a real GPU. Learn the algorithm, establish its contract and limitations, then apply it inside the owning downstream discipline.

| Companion | Responsibility |
|---|---|
| [README.md](README.md) | Entry diagnostic, mathematics and operating workflow |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | Mandatory core, elective scope and learning depth |
| [curriculum-map.md](curriculum-map.md) | Exact module, SC, lesson and project inventory |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | Pattern recognition, proof, cost and counterexamples |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Prerequisite-aware order and partial passes |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Independent practice, holdouts, retention and evidence |
| [source-register.md](source-register.md) | Technical source and version verification |
| [stage-completion-standard.md](stage-completion-standard.md) | Formal gates and readiness decisions |

Some companion paths are planned for later authoring. Relative links are repository navigation, not assertions that the referenced file bodies have been inspected. Keep original completion contracts if supplied and reconcile any stricter requirements before signoff.

## 2. How to use the role map

### 2.1 Track and depth are separate dimensions

| Track | Meaning | Depth target |
|---|---|---|
| C | Core algorithmic foundations | Normally D3, independently demonstrated |
| A | Advanced elective techniques | D2–D3, according to selection |
| S | Specialist engineering applications | D1 awareness if selected for awareness; D3/D4 for applied mastery |
| G | Governance, assessment and integration | Independent workflow and evidence |

D0: not studied. D1: explain concept, inputs and limitations. D2: implement with references and tests. D3: derive independently, prove correctness, test, explain cost and transfer. D4: compare alternatives in a realistic workload and defend the engineering decision with reproducible evidence. D4 extends rather than substitutes for D3. Mark unselected topics deferred, never mastered. A role's D2–3 priority does not lower the general core D3 gate if seeking the full core credential. The 249 primary core entries in the tracker are a proposed accounting roster, not a role-specific hiring bar; three M25 core revisits are owned by M05.

### 2.2 A practical learning workflow

```text
Stage 1 diagnostic --> core DSA and governance gates
                           |
                           +--> role selection --> verify actual workload/assessment
                                                        |
                                   prerequisite closure + depth targets
                                                        |
                            guided -> independent -> tested -> transfer -> retention
                                                        |
                              role project -> benchmark -> technical defense
                                                        |
                           evidence-based gap review and downstream handoff
```

1. Choose a primary role and, if useful, a secondary role. Begin the M36 dossier at entry but do not attempt its final gate before prerequisites.
2. Complete the general core route, including core bitwise topics in M22; use the role map to prioritize practice within it, not to skip required topics. M16 basic prefix-search awareness is recommended, not mandatory for general core, and M25 core revisits are not new mandatory owner entries.
3. Select advanced/specialist topics only when a workload or verified target assessment needs them. Use the learning sequence to expand their prerequisites, including mathematical refreshes and relevant owner lessons. A module number in a role profile is a family pointer, not a requirement to master every S-coded lesson.
4. Work through a simple contract, a baseline, an optimized alternative, proof, code and tests before benchmarking. Preserve assistance records. A guided solution is not independent evidence.
5. Build a project using an existing brief and submit reproducible results. Complete independent changed-constraint tasks and retention checks. Track coding, applied DSA and domain-specific knowledge separately.
6. Recheck your target role's actual requirements before applications. Use M38 for a final applied defense and M34/M35 for formal timed coding and live coding readiness as applicable.

### 2.3 Interview readiness versus engineering readiness

| Dimension | Coding assessment | Applied engineering project |
|---|---|---|
| Goal | Correct solution under stated constraints and tool rules | Useful component with explicit workload and resource trade-offs |
| Evidence | Independent reasoning, code, tests, complexity, follow-up | Baseline comparison, correctness, quality/cost measurements, reproducibility |
| Implementation | Small scratch algorithm or permitted standard library | Prefer tested libraries when appropriate; justify scratch teaching code |
| Scope | Specific problem and time limit | Inputs, failure contracts, updates, resource bounds and integration limitations |
| Evaluation | Rubric and hidden cases | Workload distribution, failure cases and measured alternatives |

Public software-development interview guidance from major employers discusses algorithmic problem-solving and data structures, but there is no universal sequence of DSA, machine coding, ML and system design rounds for every role. Do not infer an exact process, difficulty distribution or question count. A project pass does not predict an offer; a timed DSA pass does not establish production readiness.

## 3. Roadmap role-priority matrix

The following table retains the roadmap's stated priorities. Ranges such as 01–15 refer to module IDs. Apply the actual lesson classifications and dependency map; advanced variants inside a core module remain elective. The shared core is not waived by a narrower role focus.

| Role | Core focus / recommended interview preparation | Advanced or specialist depth and practical use | Engineering example and trade-offs |
|---|---|---|---|
| Software Engineering | D3: 01–15, 17–21; mixed coding 33–35 | D2–3: 16,22,24–28 as applicable | Build a search/filter API or dependency resolver; use `dict`, `set`, queue; choose expected lookup vs deterministic ordered operations; tests and maintainability over cleverness. |
| Backend Engineering | D3: hashing, search, heaps, intervals, graph, composite cache (04,08,14,17,18) | D3: 29,30,32 as applicable | LRU cache, time-based lookup, rate limiting; compare bounded eviction, hit rate, latency and memory; single-process correctness is not concurrency safety. |
| Distributed Systems Engineering | D3: graph, queues, heaps, sorting, hashing, intervals (04,10,12,14,17,18) | D3–4: 24,29,30,32 | Hash-ring routing, partition/merge, dependency ordering; measure skew, remapping, network/shuffle cost; replication and consensus studied separately. |
| Data Engineering | D3: sequence, prefix/hash, sort, heap, DAG (04,05,10,17,18) | D3–4: 25,29,30; 31 sparse awareness | Compare hash join vs sort-merge join, external sort and distinct sketches; include duplicate multiplicity, memory/I/O, exact vs approximate. |
| DevOps Engineering | D2–3: maps, queues, intervals, graphs (04,12,14,17,18) | D2–3: 29,32 | Parse events, order deployment dependencies, aggregate metering; prioritize readable tools and reliability over arbitrary interview-hard algorithms. |
| Site Reliability Engineering | D3: windows, heaps, maps, graphs (04,05,07,12,17,18) | D3–4: 29,32 | Rolling alerts, heavy hitters, bounded work queue; p95/p99 delay, cardinality error and event-time handling; not a full monitoring stack. |
| Platform Engineering | D3: DAG, scheduling, maps, caching, intervals (14,17,18,20) | D3–4: 29,30,32 | Dependency scheduler and resource placement; fairness, capacity, priority starvation and failure recovery; validate invariants and bounded load. |
| Machine Learning Engineering | D3: arrays, hashing, selection, graph, DP (04,10,13,17,18,21) | D3–4: 29,31; 30 for pipelines, 32 for serving | Top-k prediction/retrieval, data dedup, sparse representation; assess memory, vector dimension, throughput and correctness; model evaluation separate. |
| Deep Learning Engineering | D3: matrix, heap, graph, recursion, DP (09,13,17,18,21) | D3: 22,31,32 as workload requires | Graph execution ordering, beam candidates, sparse data layout, batching; distinguish Python simulation from GPU kernel/vectorized computation. |
| MLOps and ML Platform Engineering | D3: hashing, sort/merge, DAG, heaps, cache (04,10,17,18) | D3–4: 29,30,32; 31 if serving retrieval | Track dependencies, metering and inference queues; optimize memory budget and tail latency, retries/idempotency beyond basic DAG. |
| Generative AI and LLM Engineering | D3: string, hash, top-k, graph, DP (04,17,18,21); core interview set | D3–4: 26,29,31,32 | Retrieve/rerank documents, beam/sampling, cache repeated requests with safe key; recall, latency, cost, quality, tokenizer/model version and access boundary. |
| AI Agent and Agentic AI Engineering | D3: graph, queue, search, backtracking, greedy, DP (12,17–21) | D3–4: 24,28,31,32 | Workflow graph and bounded state machine, dependency-aware scheduler, planning search; termination, budgets, fairness and human approval beyond DSA. |
| AI Infrastructure Engineering | D3: heaps, queues, intervals, graphs, greedy (12,14,17,18,20) | D3–4: 29,30,31,32 | Batching and cache/memory scheduling; analyze throughput, request wait, fragmentation and resource use; numerical/GPU systems and networking are separate. |
| Full-Stack AI Engineering | D3: collection operations, maps, search, intervals, queue, graph (04,07,08,12,14,17,18) | D2–3: 26,31,32 | Pagination/search, bounded background jobs, retrieval top-k; avoid costly copying and stale cache; front-end/rendering and service contracts are separate. |
| AI Solution Engineering and Architecture | D3 core reasoning and cost comparison, 33–38; coding depth depends on actual role | D3–4 selected 29–32, 24,25 | Choose exact vs ANN, storage or cache policy, schedule under budget; defend architecture with measured quality/cost, privacy/reliability and maintenance constraints; no universal mandatory specialist interview. |

## 4. Individual role learning profiles

The identifiers R01–R15 below are local navigation labels in this document (not repository paths, employer levels or new role classifications; do not reuse them to identify roles in other discipline-specific catalogs). Each profile separates the roadmap's focus from proposed applied practice. Projects link to exact planned filenames in the existing tree; check their actual acceptance criteria before starting. Cost models assume bounded-size keys and constant-cost primitive operations unless otherwise stated. Output size, preprocessing, data storage, I/O and numerical precision must be accounted for separately when relevant.

### 4.1 R01 — Software Engineering

**Engineering responsibility:** Build correct, maintainable code for changing functional requirements.

**Roadmap priorities:** D3: 01–15, 17–21; mixed coding 33–35. Elective emphasis: D2–3: 16,22,24–28 as applicable.

**What to learn and why:** Search and filtering; dependency ordering; stable sort; nested data traversal. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** A feature manager has a directed graph of dependencies. Detect a cycle before enabling features; order valid dependencies with an indegree queue.

**Mechanism and complexity:** A queue-based topological ordering visits each vertex and edge once, O(V+E) time with adjacency lists and constant-cost vertex lookup and O(V) additional working storage beyond the graph. Hash membership is expected constant per operation under suitable assumptions.

**When not to use it / trade-offs:** When the result must be lexicographically smallest, use a priority queue; this changes ready-selection cost. A cycle is not a valid partial deployment order.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M04: [02-array-and-string-problem-toolkit.md](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/04-Arrays-Strings-and-Hashing/Projects/02-array-and-string-problem-toolkit.md)
- M18: [01-dependency-resolver.md](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/Projects/01-dependency-resolver.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Given records with duplicated IDs, return stable unique records. Then return the first occurrence per category under a changed ordering contract. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Explain why a node is ready and why not processing every vertex indicates a cycle; verify each edge order and test disconnected nodes. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** API design, database semantics, service reliability, concurrency and full system design.

### 4.2 R02 — Backend Engineering

**Engineering responsibility:** Support lookup, request admission and predictable resource usage in services.

**Roadmap priorities:** D3: hashing, search, heaps, intervals, graph, composite cache (04,08,14,17,18). Elective emphasis: D3: 29,30,32 as applicable.

**What to learn and why:** Hash maps, ordered queries, LRU, heaps, interval accounting and rate limits. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** For a local cache of capacity two, put A, put B, get A, put C. Evict B, not A. Maintain one list entry per map key.

**Mechanism and complexity:** A hash map plus doubly linked recency list gives expected O(1) get/put and O(capacity) state for fixed-size keys and values; eviction removes exactly one key when full.

**When not to use it / trade-offs:** TTL and recency are different policies. Time-based queries require ordered timestamps; a local cache is not a coherent distributed cache.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M17: [03-implement-an-lru-cache.md](C03-Abstract%20and%20Advanced%20Data%20Structures/17-Heaps-Priority-Queues-and-Data-Structure-Design/Projects/03-implement-an-lru-cache.md)
- M32: [02-rate-limiter-and-llm-request-queue.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/02-rate-limiter-and-llm-request-queue.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Design get/put, then add capacity zero and repeated updates. Follow-up: expire entries by timestamp. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Use an independent list-based recency model; compare eviction order and hit/miss results after each trace event; track memory and hit rate on identical traces. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Authentication, authorization, persistence, distributed invalidation, races, APIs and deployment.

### 4.3 R03 — Distributed Systems Engineering

**Engineering responsibility:** Route work and data across changing collections of nodes.

**Roadmap priorities:** D3: graph, queues, heaps, sorting, hashing, intervals (04,10,12,14,17,18). Elective emphasis: D3–4: 24,29,30,32.

**What to learn and why:** Consistent hashing, partitioning, sorted merge, topology and dependency graphs. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Hash keys onto a sorted ring of node positions; choose the first position at or after the key hash, wrapping at the end. Compare the keys that move when a node joins.

**Mechanism and complexity:** With p sorted ring positions, binary search lookup costs O(log p) comparisons after hashing; building by sorting costs O(p log p). Include hashing and output cost.

**When not to use it / trade-offs:** Virtual nodes may improve balance but consume space; no guaranteed balance for every input. A ring assigns ownership, not replicas, consistency or successful failover.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M29: [03-consistent-hash-ring-simulator.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/29-Probabilistic-Streaming-and-Advanced-Data-Structures/Projects/03-consistent-hash-ring-simulator.md)
- M30: [02-external-sort-for-large-files.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/Projects/02-external-sort-for-large-files.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Route keys deterministically with wraparound, then measure remapping after adding one node. Follow-up: remove a node with skewed key distribution. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Verify routing against linear successor scan; report per-node key counts and fraction of keys remapped using a fixed dataset and stable hash. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Consensus, replication, network partitions, durability, rebalancing protocol and recovery.

### 4.4 R04 — Data Engineering

**Engineering responsibility:** Transform, join, aggregate and index data under memory and I/O budgets.

**Roadmap priorities:** D3: sequence, prefix/hash, sort, heap, DAG (04,05,10,17,18). Elective emphasis: D3–4: 25,29,30; 31 sparse awareness.

**What to learn and why:** Hash and merge joins, prefix aggregates, external sort, sketches, sparse storage awareness. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Join left events with right lookup rows on key. Duplicate keys on both sides must produce all matching row pairs. Use the nested-loop implementation as a small-input oracle.

**Mechanism and complexity:** Expected O(n+m+z) for in-memory hash inner join on bounded keys, with O(m) build-side additional references and z result pairs; nested loop O(1+n+nm+z) under constant-cost comparison.

**When not to use it / trade-offs:** Skew may exceed memory; merge join may benefit from pre-sorted inputs, but sorting and duplicate groups have costs. SQL NULL and outer-join semantics need separate contracts.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M30: [03-join-algorithm-comparison.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/Projects/03-join-algorithm-comparison.md)
- M30: [02-external-sort-for-large-files.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/Projects/02-external-sort-for-large-files.md)
- M29: [02-streaming-analytics-sketch-library.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/29-Probabilistic-Streaming-and-Advanced-Data-Structures/Projects/02-streaming-analytics-sketch-library.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Join two small tables with duplicates, then implement a count-only variant under a fixed memory budget. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Check output multiset, multiplicities and unmatched rows per contract; compare memory and I/O separately; report skew and output size. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Database execution plans, schema evolution, transactional guarantees, data governance, distributed shuffle and orchestration.

### 4.5 R05 — DevOps Engineering

**Engineering responsibility:** Automate operational changes with clear dependencies and bounded work.

**Roadmap priorities:** D2–3: maps, queues, intervals, graphs (04,12,14,17,18). Elective emphasis: D2–3: 29,32.

**What to learn and why:** Maps and queues, intervals, DAG ordering, event aggregation, lightweight rate control. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Build a deployment dependency plan where application release depends on configuration and database migration. A dry-run must reject a cycle rather than hang.

**Mechanism and complexity:** Adjacency-list topological sort O(V+E); parsing and validation of configuration add separate input-size costs.

**When not to use it / trade-offs:** A valid ordering does not guarantee that external commands succeeded. Prefer understandable standard-library algorithms over unnecessarily complex contest methods.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M18: [01-dependency-resolver.md](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/Projects/01-dependency-resolver.md)
- M07: [01-log-window-analyzer.md](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/07-Sliding-Window-and-Contiguous-Range-Patterns/Projects/01-log-window-analyzer.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Produce a deployment order, then detect a newly added circular requirement. Follow-up: report tasks blocked by a failed predecessor. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Verify every dependency precedes its consumer; test isolated tasks, missing references, cycles and deterministic tie policy. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** CI/CD systems, infrastructure as code, secrets, rollback, permissions and real deployment safety.

### 4.6 R06 — Site Reliability Engineering

**Engineering responsibility:** Analyze streams and protect systems against overload and delayed work.

**Roadmap priorities:** D3: windows, heaps, maps, graphs (04,05,07,12,17,18). Elective emphasis: D3–4: 29,32.

**What to learn and why:** Sliding windows, monotonic deque, priority queues, heavy hitters and quantile sketches. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** A time-ordered stream of latency samples supports rolling maximum alerts and a bounded count window. Remove expired events before reporting.

**Mechanism and complexity:** Monotonic deque yields O(n) total work and O(k) storage for count-window maximum of width k, because each index enters and leaves at most once. Time windows need an event-count bound for fixed memory.

**When not to use it / trade-offs:** Out-of-order events need event-time policy; exact quantiles are not maxima. Never average service percentiles to obtain a global percentile.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M07: [01-log-window-analyzer.md](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/07-Sliding-Window-and-Contiguous-Range-Patterns/Projects/01-log-window-analyzer.md)
- M29: [02-streaming-analytics-sketch-library.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/29-Probabilistic-Streaming-and-Advanced-Data-Structures/Projects/02-streaming-analytics-sketch-library.md)
- M32: [03-bounded-agent-scheduler-and-fairness-test.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/03-bounded-agent-scheduler-and-fairness-test.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Calculate max latency in every k-event window; follow-up: handle timestamp ties, gaps and out-of-order records. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Compare against exhaustive window scans; measure false alerts, memory and query latency on the same stream; state quantile convention. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Observability stack, SLOs, incident response, distributed clocks, alert routing and capacity planning.

### 4.7 R07 — Platform Engineering

**Engineering responsibility:** Offer reusable scheduling, resource admission and shared service capabilities.

**Roadmap priorities:** D3: DAG, scheduling, maps, caching, intervals (14,17,18,20). Elective emphasis: D3–4: 29,30,32.

**What to learn and why:** DAGs, heaps, caches, interval resource counting, allocation heuristics. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Schedule tasks only after predecessors finish; if two slots are available, do not dispatch a third task. Compare FIFO to priority, then add a fairness constraint.

**Mechanism and complexity:** Each task enters a static ready queue once in a simple successful DAG model, O(V+E) for FIFO or O(V+E+V log(V+1)) for heap selection; real retries add operations.

**When not to use it / trade-offs:** Priority can starve tasks. Bin packing and scheduling have different objectives; a greedy heuristic is not generally globally optimal.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M24: [02-dependency-analysis-and-critical-path-tool.md](C04-Graph%20Algorithms%20and%20Network%20Optimization/24-Advanced-Graph-Algorithms-and-Tree-Structures/Projects/02-dependency-analysis-and-critical-path-tool.md)
- M32: [03-bounded-agent-scheduler-and-fairness-test.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/03-bounded-agent-scheduler-and-fairness-test.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Given dependencies and durations, report eligible tasks and completion order under two slots. Follow-up: add capacity weights and deadlines. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Prove dependencies and slot limits at every event; compare makespan, queue delay and starvation on identical synthetic workloads. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Cluster scheduling APIs, multi-tenant isolation, state persistence, controller reconciliation and policy enforcement.

### 4.8 R08 — Machine Learning Engineering

**Engineering responsibility:** Prepare and retrieve data efficiently for training or prediction workloads.

**Roadmap priorities:** D3: arrays, hashing, selection, graph, DP (04,10,13,17,18,21). Elective emphasis: D3–4: 29,31; 30 for pipelines, 32 for serving.

**What to learn and why:** Array/matrix traversal, hashing, top-k, graphs, dynamic programming, sparse layouts. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** For a query vector, score every candidate exactly and return k smallest squared L2 distances with deterministic ID ties. Use this as ground truth before evaluating ANN.

**Mechanism and complexity:** Scoring N d-dimensional vectors costs O(Nd) arithmetic; bounded heap selection adds O(N log(k+1)) comparisons for k>=1 and O(k) heap storage, excluding data and result.

**When not to use it / trade-offs:** Approximate retrieval can lose neighbors; exact neighbor overlap is not task relevance. Model training, objective functions and numerical optimization are separate.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M17: [01-top-k-streaming-tracker.md](C03-Abstract%20and%20Advanced%20Data%20Structures/17-Heaps-Priority-Queues-and-Data-Structure-Design/Projects/01-top-k-streaming-tracker.md)
- M31: [01-mini-vector-search-engine.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/01-mini-vector-search-engine.md)
- M31: [02-retrieval-quality-vs-cost-benchmark.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/02-retrieval-quality-vs-cost-benchmark.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Implement exact top-k over synthetic integer embeddings; follow-up: compare normalized cosine ranking, including zero-vector policy. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Compare to full-sort ground truth, test tie order and k>N policy, record recall and build/query cost for a selected ANN configuration. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** ML mathematics, feature pipelines, leakage, statistical evaluation, model training and inference deployment.

### 4.9 R09 — Deep Learning Engineering

**Engineering responsibility:** Reason about tensor layouts, execution dependencies and decoding candidates.

**Roadmap priorities:** D3: matrix, heap, graph, recursion, DP (09,13,17,18,21). Elective emphasis: D3: 22,31,32 as workload requires.

**What to learn and why:** Matrices, sparse representations, graph order, recursion/DP, heaps and beam search. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Represent a small forward computation as an acyclic graph and compute nodes in dependency order. Compare dense matrix storage with a sparse representation for a mostly-zero matrix.

**Mechanism and complexity:** Topological planning O(V+E) excludes tensor operations. Sparse storage depends on nonzero count and index metadata; dense matrix operations depend on shapes and arithmetic.

**When not to use it / trade-offs:** A sparse tensor is not automatically faster on a GPU; beam search can discard a globally better future sequence; tensor execution and autograd are not just topological sorting.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M13: [01-matrix-and-grid-simulation-toolkit.md](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/13-Matrices-Grids-and-Simulation/Projects/01-matrix-and-grid-simulation-toolkit.md)
- M18: [01-dependency-resolver.md](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/Projects/01-dependency-resolver.md)
- M31: [02-retrieval-quality-vs-cost-benchmark.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/02-retrieval-quality-vs-cost-benchmark.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Find a valid computation order, then compare outputs under an alternate valid order of pure operations. Follow-up: memory cap for intermediate results. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Test ordering and output equality; estimate intermediate lifetimes and actual storage; compare candidate expansion budgets without claiming model quality. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Calculus, autograd, tensor kernels, GPU execution, distributed training, optimization and numerical stability.

### 4.10 R10 — MLOps and ML Platform Engineering

**Engineering responsibility:** Track ML pipeline dependencies, data versions, inference workloads and resource budgets.

**Roadmap priorities:** D3: hashing, sort/merge, DAG, heaps, cache (04,10,17,18). Elective emphasis: D3–4: 29,30,32; 31 if serving retrieval.

**What to learn and why:** DAGs, sorted merge, map/index lookup, queues, cache, streaming metrics. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** A pipeline has validate -> train -> evaluate -> register; a failed validation must prevent downstream execution under an all-success policy. Queue inference work separately from training tasks.

**Mechanism and complexity:** Topological readiness processing O(V+E) for one successful static run. Retries, scheduling decisions and model execution require separate cost terms.

**When not to use it / trade-offs:** Retries must not double-count usage or duplicate side effects; dedup with bounded state needs an expiry contract; an algorithmic pipeline simulation is not durable orchestration.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M18: [01-dependency-resolver.md](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/Projects/01-dependency-resolver.md)
- M32: [02-rate-limiter-and-llm-request-queue.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/02-rate-limiter-and-llm-request-queue.md)
- M30: [03-join-algorithm-comparison.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/Projects/03-join-algorithm-comparison.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Detect blocked downstream tasks; follow-up: process duplicate completion events idempotently. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Replay events, verify no illegal readiness, compare latency and backlog on identical traces; show model version in cache/metering identity. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Model registry, CI/CD/CT, monitoring, drift, artifact storage, idempotency, reliability and deployment operations.

### 4.11 R11 — Generative AI and LLM Engineering

**Engineering responsibility:** Retrieve, rank and select model inputs or outputs within quality, memory and latency budgets.

**Roadmap priorities:** D3: string, hash, top-k, graph, DP (04,17,18,21); core interview set. Elective emphasis: D3–4: 26,29,31,32.

**What to learn and why:** Text search, inverted indexes, top-k, similarity, hybrid ranking, tokenization, beam and top-p selection. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** For RAG, generate exact neighbors from a fixed embedding set, compare an ANN configuration, then evaluate document relevance separately. For decoding, track beam candidates rather than all possible sequences.

**Mechanism and complexity:** Exact scoring O(Nd), heap top-k O(N log(k+1)); postings intersection can be linear in sorted-list lengths. Beam expansion cost depends on beam width, vocabulary, model forward passes and selection; no universal quality bound.

**When not to use it / trade-offs:** Vector recall is not answer correctness. Cache keys must respect tenant access, model/tokenizer version, inputs and relevant configuration; unsafe reuse may leak data.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M26: [01-substring-search-engine-benchmark.md](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/26-String-Algorithms-and-Text-Search/Projects/01-substring-search-engine-benchmark.md)
- M31: [02-retrieval-quality-vs-cost-benchmark.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/02-retrieval-quality-vs-cost-benchmark.md)
- M32: [02-rate-limiter-and-llm-request-queue.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/02-rate-limiter-and-llm-request-queue.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Implement deterministic top-k and a postings-list intersection; follow-up: rank tied candidates and apply a document filter before selection. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Use held-out queries, exact oracle and separate relevance labels; record recall, latency, memory, token budget and quality without assuming savings. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Prompting, embeddings training, RAG evaluation, LLM serving, security, prompt injection, privacy, grounding and model adaptation.

### 4.12 R12 — AI Agent and Agentic AI Engineering

**Engineering responsibility:** Plan bounded workflows and choose tasks whose prerequisites are satisfied.

**Roadmap priorities:** D3: graph, queue, search, backtracking, greedy, DP (12,17–21). Elective emphasis: D3–4: 24,28,31,32.

**What to learn and why:** Graph traversal, queues, backtracking, greedy/DP, planning search, scheduler and metering. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Tasks A -> B,C and B,C -> D. D cannot be ready until both B and C satisfy the success contract; enforce slot and request-cost budgets.

**Mechanism and complexity:** FIFO DAG traversal O(V+E) in an acyclic static plan with adjacency lists and expected constant-cost hash operations; state-space search can be exponential, so explicitly bound expansions and depth.

**When not to use it / trade-offs:** Agent loops and dynamic replanning may not be DAGs; use explicit termination, bounded retries and human approval where required. A scheduler does not prove tool action safety.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M32: [01-agent-task-dag-scheduler.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/01-agent-task-dag-scheduler.md)
- M32: [03-bounded-agent-scheduler-and-fairness-test.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/03-bounded-agent-scheduler-and-fairness-test.md)
- M19: [01-backtracking-puzzle-solver.md](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/19-Backtracking-and-Combinatorial-Search/Projects/01-backtracking-puzzle-solver.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Schedule a small DAG; follow-up: a failed task blocks children and a duplicate completion event must be ignored. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Use event-trace assertions for readiness, capacity, failure propagation and bounded queue; compare FIFO and priority on identical task costs. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Agent tool permissions, state persistence, cancellation, orchestration, evaluations, human-in-the-loop and security.

### 4.13 R13 — AI Infrastructure Engineering

**Engineering responsibility:** Allocate finite compute, memory and request capacity across inference or training tasks.

**Roadmap priorities:** D3: heaps, queues, intervals, graphs, greedy (12,14,17,18,20). Elective emphasis: D3–4: 29,30,31,32.

**What to learn and why:** Heaps, queues, intervals, graph order, packing heuristics, sketches, caches and resource constraints. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Model requests with token-cost estimates and memory footprints; admit requests only when capacity and budget permit. Compare batching policies using synthetic arrival times.

**Mechanism and complexity:** Heap insert/remove-root O(log(q+2)) for q pending jobs before the operation; token-bucket refill arithmetic is constant per event in a fixed-width model; model execution, batching and memory transfers are separate costs.

**When not to use it / trade-offs:** Batching may raise queue delay; fragmentation, variable sequence lengths and memory hierarchy affect performance. A simulator cannot establish GPU throughput.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M32: [02-rate-limiter-and-llm-request-queue.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/02-rate-limiter-and-llm-request-queue.md)
- M32: [03-bounded-agent-scheduler-and-fairness-test.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/03-bounded-agent-scheduler-and-fairness-test.md)
- M30: [02-external-sort-for-large-files.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/Projects/02-external-sort-for-large-files.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Implement bounded admission with a monotonic simulated clock; follow-up: add large requests and starvation checks. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Compare identical traces, measure accepted/rejected count, queue wait, throughput and peak modeled allocation; report simulation assumptions. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** GPU architecture, CUDA kernels, networking, memory allocator internals, distributed training/inference and operational reliability.

### 4.14 R14 — Full-Stack AI Engineering

**Engineering responsibility:** Deliver responsive applications with correct search, pagination and background tasks.

**Roadmap priorities:** D3: collection operations, maps, search, intervals, queue, graph (04,07,08,12,14,17,18). Elective emphasis: D2–3: 26,31,32.

**What to learn and why:** Collections, hashing, search, windowing, intervals, queue, dependency graph and retrieval top-k. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** Display stable paginated search results ordered by score then unique ID. Do not duplicate or lose entries within one immutable snapshot. A bounded queue schedules document indexing.

**Mechanism and complexity:** For an already sorted random-access array, locating a cursor via binary search costs O(log n), then returning k items O(k); copying, sorting, filtering and network costs are separate.

**When not to use it / trade-offs:** Live inserts/deletes can invalidate offset pagination; snapshot/cursor contracts matter. Large per-request copying and unbounded queues hurt resource usage.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M08: [01-search-and-window-pattern-library.md](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/08-Binary-Search-and-Monotone-Feasibility/Projects/01-search-and-window-pattern-library.md)
- M16: [01-autocomplete-with-a-trie.md](C03-Abstract%20and%20Advanced%20Data%20Structures/16-Tries-Prefix-Trees-and-Compressed-Tries/Projects/01-autocomplete-with-a-trie.md)
- M31: [01-mini-vector-search-engine.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/01-mini-vector-search-engine.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Implement stable cursor-style pagination on an immutable ordered list; follow-up: define behavior for concurrent changes. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Compare complete page traversal with the reference sorted list; test equal scores, empty pages and stale cursors. Verify no lost or duplicate IDs within the snapshot. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** Frontend rendering, accessibility, web API contracts, authorization, browser/network costs, transactional snapshots and deployment.

### 4.15 R15 — AI Solution Engineering and Architecture

**Engineering responsibility:** Choose, evaluate and defend algorithmic components within a larger AI solution.

**Roadmap priorities:** D3 core reasoning and cost comparison, 33–38; coding depth depends on actual role. Elective emphasis: D3–4 selected 29–32, 24,25.

**What to learn and why:** Core cost models and invariants; selected ranges, graph, streaming, storage, retrieval and scheduling. Study the contracts and cost models in M01–03, then the relevant owner modules in prerequisite order. Apply the interview taxonomy to identify the structure, not simply the surface vocabulary.

**Worked workload:** A retrieval service has strict quality and memory budgets. Compare exact scan with an ANN candidate on the same corpus; reject an index if it cannot meet the agreed recall or resource constraints.

**Mechanism and complexity:** Express separate build, update, query and output costs; evaluate exact scoring O(Nd) as a baseline, not a prediction of end-to-end latency.

**When not to use it / trade-offs:** The lowest asymptotic time is not always the lowest total cost. Security, governance, reliability and maintenance may dominate selection; no single algorithm solves architecture.

**Learning sequence:** Complete the role-relevant core operations first, write a small baseline and compare a more efficient representation. Only after demonstrating independent correctness, select the applicable electives and their prerequisites. For D4 work, define input distribution, scale, budget and success metrics before measuring; use the same workload and environment for alternatives.

**Existing project options:**

- M31: [02-retrieval-quality-vs-cost-benchmark.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/Projects/02-retrieval-quality-vs-cost-benchmark.md)
- M32: [03-bounded-agent-scheduler-and-fairness-test.md](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/Projects/03-bounded-agent-scheduler-and-fairness-test.md)
- M38: [03-applied-dsa-capstone-and-role-specific-technical-defense.md](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/38-DSA-Capstones-and-Final-Interview-Readiness/Projects/03-applied-dsa-capstone-and-role-specific-technical-defense.md)

These are choices for a role-aligned portfolio, not a requirement to complete every listed project. Apply the selected project's actual contract and M38 technical defense.

**Independent coding and follow-up (proposed):** Given a latency and memory constraint, compare two viable approaches and defend a baseline; follow-up: tighten quality or update-frequency constraints. Use M33–35 and the practice tracker to log the unassisted attempt; keep the follow-up unseen until the baseline attempt ends.

**Mastery evidence:** Write an architecture decision record with assumptions, evidence, alternatives, measured results, risk and rollback criteria; do not claim production readiness from toy workloads. Include input/output contract, baseline, proof, source code, tests, resource analysis, assistance record and delayed fresh retest. For a selected D4 project also record actual benchmark repetitions and a comparison with a credible alternative.

**Outside DSA / downstream ownership:** End-to-end architecture, domain requirements, security, privacy, cost modeling, governance and service-level reliability.

## 5. Reverse application index: from algorithm to engineering workload

Use this index when you have an engineering problem but do not yet know which module owns the algorithm. It is a selective workload map, not a new taxonomy or an assertion of hiring prevalence. Follow all prerequisite paths before claiming mastery. R-numbers refer to Section 4.

| Workload or decision | Candidate technique and owner modules | Example role priorities | Failure condition / measure |
|---|---|---|---|
| Repeated lookup, frequency and exact dedup | Hash map/set, M04; M29 approximation only with suitable semantics | R01, R02, R04, R08, R10 | Hash assumptions, memory, duplicates; exact dedup must not discard solely on Bloom positive |
| Running totals and historical ranges | Prefix sums M05; dynamic ranges M25 | R04, R06, R13, R15 | Update frequency, range boundary, auxiliary storage |
| Sorted filtering, pagination and selection | M06, M08, M10, M17 | R01, R08, R14 | Stable ties, sortedness, cursor contract and output size |
| Bounded window and monotone extrema | M07, M12, M29 | R05, R06, R10, R13 | Expiry, late events, cardinality and memory cap |
| Recursive hierarchy or search | M09, M11, M15, M19 | R01, R09, R12 | Depth, identity, termination, sound pruning |
| Text prefixes and exact matching | M16, M26 | R11, R14 | Prefix versus substring, alphabet, normalization, update policy |
| Resource intervals and ready queues | M14, M17, M20, M32 | R02, R07, R10, R12, R13 | Capacity, ties, starvation, end-before-start for half-open ranges |
| Dependencies and connectivity | M18, M24 | R03, R05, R07, R09, R10, R12 | Cycles, direction, negative weights, failure propagation |
| Repeated subproblems and constrained optimum | M21, M23, M28 | R01, R08, R09, R12, R15 | Sufficient state, valid recurrence, pseudo-polynomial cost |
| Bitmap/sparse representation and counting | M13, M22, M27, M29, M31 | R04, R08, R09, R13 | Index overhead, fixed domain, large integer costs, numerical precision |
| Approximate streaming analytics and routing | M29 | R03, R04, R06, R07, R10, R13 | False positives, skew, merge compatibility, accuracy-memory trade-off |
| Large-file sorting, storage indexes and joins | M30 | R03, R04, R07, R10, R15 | I/O, skew, duplicates, write amplification, durability boundary |
| Exact and approximate retrieval | M31; M16/M26 for text | R08, R11, R12, R14, R15 | Metric mismatch, recall, quality, latency and index footprint |
| Agent and inference resource controls | M32 | R02, R06, R07, R10–R13, R15 | Deadline misses, bounded queue, budget, authorization and concurrency boundary |

For every row, first ask: is the requirement exact or approximate, static or dynamic, offline or online, batch or stream, one answer or many? Then choose the representation, derive a baseline, prove the invariant and measure. For example, a heap is appropriate for repeated extremum extraction, but sorting can be simpler for a complete fixed ordering. Binary search is not a valid shortcut on an arbitrary unordered sequence. No role should memorize a pattern without its preconditions.

## 6. Selecting a role-aligned learning pathway

The roadmap's suggested AI pathway after core is M16, M22, M24 (DAG/shortest paths), M26 (text search), M27 (probability/vector refresh), followed by M29 (bounded streaming), M31 (retrieval) and M32 (scheduling and resource algorithms). Include M30 for data/storage work; M23/M25/M28 when needed. Respect partial passes and actual prerequisites rather than taking this as a strict numeric order. For instance, M31 needs relevant M16, M24, M26 and M29 skills; M29 itself needs M22 and M27 preparation. M30 needs selected M25 skills. M32 needs M29 as well as core graph, greedy and DP skills. Do not require M31 mastery solely to start M32: that is a suggested AI pathway ordering, not a hard dependency. Core M22 lessons are already required before the core gate; its remaining advanced variants may be selected later.

| Pathway (proposed) | Start after core with | Applied destination | Choose only when needed |
|---|---|---|---|
| General software/backend | M16, selected M22, M24/M25/M26 | M17 cache project; M29/M30/M32 for backend workloads | M23, M27, M28 and specialist structures if justified |
| Distributed/data engineering | Relevant M22/M27, M24/M25 | M29, M30; M32 for resource workflows | M31 if retrieval/sparse data work needs it |
| DevOps/SRE/platform | Selected M22/M27, M24 | M29, M32; M30 for storage/platform responsibility | M25, M31 depending on query/retrieval workloads |
| ML/deep learning | Selected M16/M22/M24/M26/M27 | M29, M31; M30 pipelines or M32 serving as applicable | M23/M25/M28 when workload requires them |
| MLOps/AI infrastructure | Relevant M22/M24/M25/M27 | M29, M30, M32; M31 for retrieval services | Advanced model-specific variants only when selected |
| GenAI/agentic AI/full-stack AI | M16/M22/M24/M26/M27 | M29, M31, M32 | M23/M25/M28 or M30 when useful |
| AI solution architecture | Select owner prerequisites for the decision | Compare selected M29–32 alternatives and defend one M38 applied capstone | No blanket requirement to master every specialist algorithm |

### 6.1 Role selection exercise

Suppose your target is a service that retrieves documents for a model under a strict latency and memory budget. Choose R11 as the primary role and R13 as a secondary focus. Start with M04/M17/M18 and the rest of the core, then select text and similarity search, relevant probability/graph/streaming prerequisites and scheduling. Define one exact baseline, a candidate approximate index, and a bounded queue experiment. This does not require all advanced DP variants unless your actual workload needs them. If the service also stores large changing datasets, add M30 and its prerequisites. Record that decision rather than changing the curriculum classification.

If your target changes, retain valid evidence for overlapping techniques and reassess the depth required. Do not double-count the same M17 mastery entry because it applies to three roles. A role-priority gap is a missing piece of evidence, not a claim that the learner cannot perform the job.

## 7. Applied mini-scenarios and Python laboratories

The following three labs expand the roadmap's original Data Engineering, ML/RAG retrieval and Agent/AI infrastructure scenarios. They are original bounded teaching examples; full specialist implementations belong to their owner modules. Execute locally using a recorded Python 3 version. No third-party dependencies, live APIs, production data or GPU are required. Copy each Python block into its own file and run it normally (not with `-O`, which disables assert statements). Tests establish behavior on finite cases, not a proof of correctness for every input. All lab data is synthetic.

### 7.1 Data Engineering: duplicate-preserving inner join (M30)

**Contract:** Both inputs are finite sequences of `(integer_key, string_value)` records. Return all `(key, left_value, right_value)` triples for matching keys, preserving left row order and right match order. Duplicate records count separately. This is a deliberately restricted inner join: no NULL, outer join, SQL type coercion, mutation, or memory spill. The result is materialized.

For left `[(1, "a"), (1, "b"), (2, "c")]` and right `[(1, "x"), (1, "y"), (3, "z")]`, key 1 contributes 2 × 2 = 4 pairs; other keys contribute zero. A dictionary that stores only one right value per key loses matches. Instead, use buckets of values. The invariant after building the hash index is that each bucket contains exactly the right-side records with that key, in input order. Each left record probes its corresponding bucket once, producing every and only matching pair. Both passes are finite. With n left rows, m right rows and z output rows, expected O(n+m+z) time and O(m) auxiliary storage for the hash index under bounded-key expected hashing assumptions; returning z rows adds O(z) output storage. The nested-loop baseline uses O(1+n+nm+z) time and O(1) additional working storage (excluding the result), assuming constant-cost comparisons. Sort-merge can be useful with sorted inputs or external-memory plans, but sorting, duplicate group handling and I/O add costs.

```python
from itertools import product


def nested_join(left, right):
    return [(lk, lv, rv) for lk, lv in left for rk, rv in right if lk == rk]


def hash_join(left, right):
    buckets = {}
    for key, value in right:
        buckets.setdefault(key, []).append(value)
    result = []
    for key, value in left:
        for match in buckets.get(key, ()):
            result.append((key, value, match))
    return result


left = [(1, "a"), (1, "b"), (2, "c")]
right = [(1, "x"), (1, "y"), (3, "z")]
expected = [(1, "a", "x"), (1, "a", "y"), (1, "b", "x"), (1, "b", "y")]
assert hash_join(left, right) == expected
assert hash_join([], right) == []
assert hash_join(left, []) == []
assert hash_join(left, right) == nested_join(left, right)
rows = [(0, "a"), (0, "b"), (1, "a")]
small_tables = [list(t) for n in range(4) for t in product(rows, repeat=n)]
checks = 0
for a in small_tables:
    for b in small_tables:
        before = (a[:], b[:])
        assert hash_join(a, b) == nested_join(a, b)
        assert (a, b) == before
        checks += 1
print("join examples passed; differential cases:", checks)
```

**Guided practice:** Draw the buckets, enumerate the four output pairs, then explain why `buckets[key] = value` is incorrect with duplicates. **Independent extension:** Return only the join count without materializing pairs; then implement sort-merge and check duplicate groups. Compare both algorithms using identical synthetic distributions (uniform, skewed, no matches, many-to-many). Measure input size, output cardinality, elapsed time, peak memory and, for external algorithms, bytes read/written. Do not equate Python allocations with database buffer or process memory.

### 7.2 ML / RAG retrieval: exact top-k ground truth (M31)

A vector is an ordered list of numeric coordinates. For two d-dimensional vectors x and y, squared L2 distance is the sum of `(x_i - y_i)^2` over coordinates. Squaring preserves nonnegative distance ordering relative to Euclidean distance (square root), so ranking by squared L2 avoids an unnecessary square root. Cosine and inner product are different contracts; specify normalization and reject or handle zero norms before cosine. This lab uses finite integer coordinates and squared L2 only, with unique integer document IDs. Rank by `(distance, document_id)` in ascending order. Return `min(k, N)` IDs for nonnegative integer k, including zero. Empty input is allowed; vector dimensions must agree and be nonzero. Integer arithmetic is exact in Python; the arithmetic-operation complexity assumes bounded bit widths. Input is a finite list of `(id, vector)` pairs with sequence-valued vectors; the example assumes that structural shape and validates IDs, coordinate types, dimensions and k.

For q=(0,0), documents 10=(1,0), 20=(0,2), 30=(-1,0), squared distances are 1,4,1. The exact top 2 IDs are [10,30], with the lower ID first for tied distance. The baseline computes all scores and sorts. The optimized function uses a bounded heap with negated score and ID so the root is the worst retained candidate. After processing any prefix, the heap contains the best min(k, prefix length) keys. A new key replaces the worst only if strictly better, so the invariant holds by induction; sorting the retained results produces the specified output order. For N documents and dimension d, scoring uses O(Nd) arithmetic operations, and validation additionally scans O((N+1)d) coordinates with expected O(N) hash operations. Full sorting adds O(N log(N+1)) comparisons and O(N) working scores; the heap adds O(N log(k'+1)) comparisons plus O(k' log(k'+1)) final sorting for k'=min(k,N) >=1. The heap uses O(k') selection storage; this lab also validates unique IDs with O(N) extra set storage. Production callers with prevalidated data can separate validation from the selection benchmark. If k=0, validation still runs but no scoring is needed.

```python
from heapq import heappush, heapreplace
from itertools import product


def validate(query, docs, k):
    if type(k) is not int or k < 0 or not query:
        raise ValueError("nonnegative integer k and nonempty query required")
    if any(type(x) is not int for x in query):
        raise ValueError("integer query coordinates required")
    seen = set()
    for doc_id, vector in docs:
        if type(doc_id) is not int or doc_id in seen:
            raise ValueError("unique integer IDs required")
        if len(vector) != len(query) or any(type(x) is not int for x in vector):
            raise ValueError("matching integer vector dimensions required")
        seen.add(doc_id)


def squared_l2(query, vector):
    return sum((a - b) ** 2 for a, b in zip(query, vector))


def exact_sort(query, docs, k):
    validate(query, docs, k)
    if k == 0:
        return []
    return [doc_id for _, doc_id in sorted(
        (squared_l2(query, v), doc_id) for doc_id, v in docs
    )[:k]]


def exact_heap(query, docs, k):
    validate(query, docs, k)
    if k == 0:
        return []
    heap = []
    for doc_id, vector in docs:
        candidate = (-squared_l2(query, vector), -doc_id)
        if len(heap) < k:
            heappush(heap, candidate)
        elif candidate > heap[0]:
            heapreplace(heap, candidate)
    return [doc_id for _, doc_id in sorted((-d, -i) for d, i in heap)]


def neighbor_recall(exact_ids, candidate_ids):
    if not exact_ids or len(set(exact_ids)) != len(exact_ids):
        raise ValueError("nonempty unique exact IDs required")
    if len(set(candidate_ids)) != len(candidate_ids) or len(candidate_ids) > len(exact_ids):
        raise ValueError("unique candidate IDs, no more than reference size")
    return len(set(exact_ids) & set(candidate_ids)) / len(exact_ids)


q = (0, 0)
docs = [(10, (1, 0)), (20, (0, 2)), (30, (-1, 0))]
assert exact_heap(q, docs, 2) == [10, 30]
assert neighbor_recall([10, 30], [10, 20]) == 0.5
assert neighbor_recall([10, 30], []) == 0.0
vectors = list(product(range(-1, 2), repeat=2))
checks = 0
for query in vectors:
    for sample in product(vectors, repeat=3):
        records = list(zip([5, -2, 1], sample))
        for k in range(5):
            assert exact_heap(query, records, k) == exact_sort(query, records, k)
            checks += 1
for invalid in [[(1, (2,))], [(1, q), (1, q)]]:
    try:
        exact_heap(q, invalid, 1)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid input accepted")
assert exact_heap(q, [], 4) == []
print("retrieval examples passed; differential cases:", checks)
```

**Guided practice:** Compute the squared distances by hand, then trace the heap for k=1 and k=2. **Independent extension:** Compare a selected ANN index to the exact reference. For k<=N and k>0, define recall@k as the size of the intersection of the unique returned IDs and exact k IDs divided by k. If k>N, either cap k consistently and report the effective k or reject the query; k=0 has no meaningful recall denominator. Pin metric, normalization, tie treatment, filters, corpus snapshot and index version. HNSW uses a navigable graph, IVF uses a coarse partition, and PQ compresses vectors; they solve related but different parts of index design and may be combined. No universal recall or latency guarantee follows from these names.

Evaluate fixed held-out queries separately from tuning data. Report exact-neighbor recall, p50/p95 query latency using a stated quantile convention, build time, memory, update behavior and index parameters. If using RAG, assess document relevance and generated-answer quality separately. Keep authorization filters and data access policies outside the toy code; an unauthorized result is a failure regardless of recall. Do not fabricate ANN results: run the actual selected library/project before reporting them.

### 7.3 Agent / AI infrastructure: DAG readiness, bounded admission and usage metering (M32)

A DAG represents finite tasks and predecessor constraints, not all possible agent behaviors. Here `dependencies[task]` lists predecessor IDs. The static readiness planner uses Kahn's algorithm: initialize the number of unmet predecessors for each task, enqueue nodes with zero, pop each ready task, then decrement its successors. If the result contains fewer nodes than the graph, a cycle exists under the all-dependencies model. Every enqueued task has no remaining predecessor in the unprocessed graph; each decrement corresponds to exactly one edge. This proves the order and termination for a finite DAG. The returned order is a plan, not an executed schedule. A real simulation should decrement on successful completion rather than on dispatch.

For A -> B,C and B,C -> D, the initial ready set is A. Once A finishes, B and C can become ready. With two slots they may run together; D waits for both to finish successfully. FIFO ready selection uses O(V+E) processing time under expected constant-cost hash operations and O(V+E) additional storage when converting predecessor lists to successor lists and indegrees. With an already built adjacency list, additional traversal workspace is O(V). A heap variant adds a logarithmic term per ready insertion/extraction. Cycles, missing dependencies and duplicate predecessor edges are rejected explicitly below. Task IDs are hashable strings, dependencies are finite lists. The token bucket in this example accepts nonnegative integer time ticks, integer capacity and refill rate, and positive integer request costs. It is an admission simulation, not a precise network traffic marker, real API billing system or thread-safe limiter. Start full; refill up to capacity based on elapsed ticks, reject backward time; accepted requests consume tokens and rejected ones consume none. Usage metering is independent and deduplicates exact event IDs (a conflicting repeated amount is rejected).

For B=10, r=2 tokens per tick: accept cost 7 at t=0 (3 remain), reject cost 4 at t=0, then at t=2 refill 4 to 7 and accept cost 6 (1 remains). Over elapsed time t since start, accepted total is at most B+r*t, with discarded refill at capacity potentially lowering that bound. This follows by conservation of tokens, each consumed unit having been present initially or added by refill. Arithmetic cost O(1) in a bounded-word model, O(1) bucket state; metering expected O(1) per event with bounded-key hashing and O(unique events) storage. Metering needs an explicit retention/persistence policy to remain bounded in a real system.

```python
from collections import deque
from itertools import combinations


def dependency_order(dependencies):
    successors = {task: [] for task in dependencies}
    indegree = {}
    for task, parents in dependencies.items():
        if len(set(parents)) != len(parents):
            raise ValueError("duplicate predecessor")
        indegree[task] = len(parents)
        for parent in parents:
            if parent not in successors:
                raise ValueError("unknown predecessor")
            successors[parent].append(task)
    ready = deque(task for task in dependencies if indegree[task] == 0)
    result = []
    while ready:
        task = ready.popleft()
        result.append(task)
        for child in successors[task]:
            indegree[child] -= 1
            if indegree[child] == 0:
                ready.append(child)
    if len(result) != len(dependencies):
        raise ValueError("cycle")
    return result


class TokenBucket:
    def __init__(self, capacity, rate):
        if any(type(x) is not int or x < 0 for x in (capacity, rate)):
            raise ValueError("nonnegative integers required")
        self.capacity = self.tokens = capacity
        self.rate = rate
        self.last = 0

    def admit(self, tick, cost):
        if type(tick) is not int or tick < self.last or type(cost) is not int or cost <= 0:
            raise ValueError("monotone integer ticks and positive cost required")
        self.tokens = min(self.capacity, self.tokens + (tick - self.last) * self.rate)
        self.last = tick
        if cost > self.tokens:
            return False
        self.tokens -= cost
        return True


class UsageMeter:
    def __init__(self):
        self.events = {}
        self.total = 0

    def record(self, event_id, amount):
        if type(amount) is not int or amount < 0:
            raise ValueError("nonnegative integer usage required")
        if event_id in self.events:
            if self.events[event_id] != amount:
                raise ValueError("conflicting event")
            return False
        self.events[event_id] = amount
        self.total += amount
        return True


deps = {"A": [], "B": ["A"], "C": ["A"], "D": ["B", "C"]}
assert dependency_order(deps) == ["A", "B", "C", "D"]
checks = 0
nodes = list(range(5))
edges = list(combinations(nodes, 2))
for mask in range(1 << len(edges)):
    graph = {str(v): [] for v in nodes}
    for bit, (a, b) in enumerate(edges):
        if mask & (1 << bit):
            graph[str(b)].append(str(a))
    order = dependency_order(graph)
    pos = {v: i for i, v in enumerate(order)}
    assert len(order) == len(graph) and set(order) == set(graph)
    assert all(pos[p] < pos[t] for t, parents in graph.items() for p in parents)
    checks += 1
for bad in ({"A": ["A"]}, {"A": ["B"]}, {"A": [], "B": ["A", "A"]},
            {"A": ["B"], "B": ["A"]}):
    try:
        dependency_order(bad)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid graph accepted")
bucket = TokenBucket(10, 2)
assert bucket.admit(0, 7)
assert not bucket.admit(0, 4)
assert bucket.admit(2, 6) and bucket.tokens == 1
meter = UsageMeter()
assert meter.record("event-1", 7)
assert not meter.record("event-1", 7)
assert meter.total == 7
try:
    meter.record("event-1", 8)
except ValueError:
    pass
else:
    raise AssertionError("conflicting duplicate accepted")
accepted = 0
bucket = TokenBucket(8, 3)
for tick in range(20):
    for cost in (1, 3, 5):
        if bucket.admit(tick, cost):
            accepted += cost
        assert 0 <= bucket.tokens <= 8
        assert accepted <= 8 + 3 * tick
try:
    bucket.admit(0, 1)
except ValueError:
    pass
else:
    raise AssertionError("backward clock accepted")
print("DAG cases:", checks, "; bucket and meter checks passed")
```

**Guided practice:** Trace remaining predecessor counts; explain why finishing only B cannot release D. Distinguish planning, admission, execution and accounting. The `UsageMeter` is a separate exact ledger and must record actual usage events, not assume admission cost equals billed usage. **Independent extension:** Implement a discrete-event simulation with bounded active slots and ready queue. Explicitly choose queue-full policy (reject, wait with backpressure, or bounded retry) and failure propagation; ignore duplicate completion events without decrementing twice. Define task priorities, tie-breaker, aging if chosen and a termination rule. Compare FIFO and priority on identical synthetic workloads. Verify ready-set legality, slot capacity, queue bounds, failure handling and no starvation under the stated finite workload; record deadline misses, p50/p95 wait, throughput, cache hits, modeled usage and peak state. Report what remains untested. Paged KV-cache memory management in real model serving is an example of algorithmic resource management; this lab does not implement it or establish its throughput, memory or cost performance.

## 8. Interview preparation and role-specific dossier

### 8.1 Assessment formats must be separated

| Format | What to practice | What it does not establish |
|---|---|---|
| Online coding assessment (M34) | Independent timed implementation, input/output harness, hidden cases and complexity | Exact employer cutoff or round sequence |
| Live coding interview (M35) | Clarifications, baseline, proof, code, tests and changed constraints | Full job performance |
| Practical/machine coding | Small maintainable component, interfaces, validation, tests and changes | Distributed system reliability |
| System design | Workload assumptions, components, trade-offs, scaling and reliability | DSA code mastery by itself |
| ML/AI technical assessment | Domain-specific model/data/evaluation reasoning and appropriate coding | Universal algorithm or framework requirements |
| Applied technical defense (M38) | Reproduce role project and explain algorithmic decisions and limits | Production certification |

The roadmap includes big tech/product companies, GCC/global enterprise, private bank/fintech/risk engineering, Big Four/consulting/IT services, and startup/practical engineering preparation in M36. These are research categories, not fixed interview templates. Ask a recruiter or official contact for current role, level, location, assessment types, coding language/version, allowed libraries/docs/AI, time limits, evaluation criteria and accommodations. Do not infer that every company in a category asks the same questions. Never label original practice exercises as actual company questions without verified permission and dated evidence.

### 8.2 Dossier template (copy into the existing M36 project workflow)

| Field | Learner entry |
|---|---|
| Target role and actual job title | Not assessed |
| Employer, team, location, level | To verify |
| Official job description and date | Record in evidence ledger / source register |
| Official interview instructions and date | To verify |
| Recruiter-confirmed process and permitted tools | To verify |
| Coding focus and independently evidenced strengths | Not assessed |
| Target advanced/specialist modules and prerequisite closure | Not selected |
| Role project and acceptance evidence | Not assessed |
| Domain/system-design/ML gaps | Not assessed |
| Candidate anecdotes and confidence limitations | Separate from official facts |
| Fresh mock, score and remediation date | Not assessed |

Store source URLs, verification dates and exact evidence in the designated source/evidence records, not as unsourced claims in this guide. Recheck employer guidance when applying. Use only authorized materials; do not leak holdout questions or use prohibited AI assistance. If an employer allows AI tools, record exact permissions and verify every output; retain no-AI practice for independent core mastery.

### 8.3 Calibrate difficulty and seniority without inventing a universal hiring bar

For an entry-level exercise, prioritize a correct baseline, simple optimization, independent tests and communication. For an experienced-role exercise, add a resource constraint, changing requirements, an unfamiliar codebase or a measured trade-off. For senior/architecture-focused practice, require a defended component selection, failure boundaries, quality/cost evidence and discussion of integration. These are proposed training variants, not claims that employers use these levels. Keep the core D3 credential separate from role-selected coding depth. Do not assume seniority eliminates coding or that specialist roles require hard contest algorithms. Use the verified target requirements to choose a mock.

## 9. Measurement, projects and role-readiness evidence

### 9.1 Project lifecycle

1. Select an existing project brief from Section 4 and the curriculum map. Verify prerequisites and actual contract. If a referenced file is absent, mark its status as planned, not completed.
2. Define workload and exact output contract, including tie, invalid-input, update and failure policies. Agree on resource budgets and metrics before choosing an algorithm.
3. Establish a simple baseline and independent correctness oracle. Derive optimized representation and proof. Use standard library or validated third-party tools where appropriate; pin versions and distinguish library behavior from theoretical claims.
4. Implement incrementally, test edge and adversarial cases, and compare results before timing. Use synthetic data or permitted sanitized fixtures. Log seeds, environment, input distributions and test commands.
5. Measure on identical datasets and separate build, update, query, output, data loading and copy costs. Run repeated trials, report raw values and a stated aggregation method. Report memory metric and limitations; do not extrapolate local results to production.
6. Complete a fresh changed-constraint task without unauthorized assistance. Explain why the original invariant holds or fails and choose an alternative. Record failed checks and schedule fresh retest and retention.
7. Submit the project evidence and perform the M38 applied technical defense. Name remaining downstream risks and which disciplines own them.

### 9.2 Workload metrics and guardrails

| Metric | Definition / method | Guardrail |
|---|---|---|
| Correctness | Result equality or invariant satisfaction on valid cases; independent oracle | Finite tests cannot prove universal correctness |
| Latency | Time per operation or request, stated p50/p95/p99 convention | Separate queue wait, compute and I/O where applicable |
| Throughput | Completed work units / measured elapsed time | Include offered load and rejected/failed work; avoid comparing unlike units |
| Peak memory | Peak defined storage or observed memory metric | Python allocation tracing is not process RSS or GPU usage |
| Remap fraction | Changed owner keys / original test keys for same dataset | Empty denominator undefined; report skew as well |
| Join output | Count all valid row pairs | Duplicate multiplicity and output materialization costs matter |
| Recall@k | Unique reference IDs retrieved / reference size (nonzero) | Consistent ties, filters, effective k, corpus snapshot and metric |
| False-positive rate | False positives / known negative queries | Nonzero denominator, representative queries; Bloom positives are not exact membership |
| Queue/resource safety | No capacity, dependency or budget invariant violation | Count dropped, blocked and rejected tasks rather than hiding them |
| Fairness | Per-class waits, service share, starvation cases under specified policy | No universal fairness metric; define workload and objective |
| Cache hit rate | Hits / eligible lookups with documented cache policy | Include stale/unauthorized result checks, cold/warm distinction |
| Cost | Actual permitted measured usage × applicable rates, or explicit modeled cost | Distinguish estimated token budgets, actual provider accounting and currency; no fabricated savings |

A zero denominator means not applicable/not measured, not 100%. Record raw counts with percentages and distinguish measurement uncertainty. Compare alternatives on the same workload and constraints. When workload assumptions change, rerun rather than reuse a stale result.

### 9.3 Role-specific readiness and progress record

| Evidence dimension | Required record |
|---|---|
| General core | Tracker roster version, owner entries mastered, blocked and remaining |
| Selected A/S scope | Topic IDs, owner dependencies, target depth and achieved evidence |
| Independent coding | Fresh task IDs, score, assistance, tests, proof and complexity |
| Applied project | Brief, commit/hash, test outputs, comparison results and defense |
| Retention | Scheduled and passed fresh delayed checks, missed/failed reviews |
| Employer-specific readiness | Dated verified requirements and independent target mock |
| Downstream gaps | Domain, architecture, security, reliability and implementation limitations |

Use the formal stage gate policy for advancement. The roadmap's proposed 80/100 gate requires correctness, implementation and testing minimums, an independent unseen variant and no critical error; a high aggregate cannot compensate for a failed critical invariant. The detailed rubric belongs to `stage-completion-standard.md`. Do not compute a single unqualified job-readiness percentage by averaging unrelated dimensions. Core coverage uses the roster denominator; elective coverage uses a separately declared target list; governance and interview readiness use actual gates. If no learner data is supplied, status remains `not assessed`.

### 9.4 Capstone handoff and remediation

For any failed criterion, identify the owner lesson, reproduce a minimal counterexample, correct the misconception, implement from a blank editor, add regression coverage, then solve a new independent variant and schedule retention. A blocked specialist branch need not prevent unrelated core work. Record missing references as source blockers rather than blaming the learner. Submit the M38 toolkit, fresh assessment and one role-aligned applied-core or specialist project under the relevant route. Do not claim actual employer readiness without evidence for the actual role and assessment.

## 10. Module navigation for role preparation

The module identifiers below are preserved exactly from the stage tree. This index is for navigation, not a separate learning sequence.

| Module | Owner directory |
|---|---|
| M00 | [00-Stage-3-Overview/](C01-Algorithmic%20Foundations%20and%20Problem-Solving/00-Stage-3-Overview/README.md) |
| M01 | [01-Complexity-and-Big-O/](C01-Algorithmic%20Foundations%20and%20Problem-Solving/01-Complexity-and-Big-O/README.md) |
| M02 | [02-Coding-Interview-Method-and-Correctness/](C01-Algorithmic%20Foundations%20and%20Problem-Solving/02-Coding-Interview-Method-and-Correctness/README.md) |
| M03 | [03-Python-Interview-Coding-Toolkit/](C01-Algorithmic%20Foundations%20and%20Problem-Solving/03-Python-Interview-Coding-Toolkit/README.md) |
| M04 | [04-Arrays-Strings-and-Hashing/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/04-Arrays-Strings-and-Hashing/README.md) |
| M05 | [05-Prefix-Suffix-and-Cumulative-Patterns/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/05-Prefix-Suffix-and-Cumulative-Patterns/README.md) |
| M06 | [06-Two-Pointers-and-Fast-Slow-Patterns/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/06-Two-Pointers-and-Fast-Slow-Patterns/README.md) |
| M07 | [07-Sliding-Window-and-Contiguous-Range-Patterns/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/07-Sliding-Window-and-Contiguous-Range-Patterns/README.md) |
| M08 | [08-Binary-Search-and-Monotone-Feasibility/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/08-Binary-Search-and-Monotone-Feasibility/README.md) |
| M09 | [09-Recursion-and-Divide-and-Conquer/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/09-Recursion-and-Divide-and-Conquer/README.md) |
| M10 | [10-Sorting-Selection-and-Partitioning/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/10-Sorting-Selection-and-Partitioning/README.md) |
| M11 | [11-Linked-Lists-and-Pointer-Manipulation/](C03-Abstract%20and%20Advanced%20Data%20Structures/11-Linked-Lists-and-Pointer-Manipulation/README.md) |
| M12 | [12-Stacks-Queues-Deques-and-Monotonic-Structures/](C03-Abstract%20and%20Advanced%20Data%20Structures/12-Stacks-Queues-Deques-and-Monotonic-Structures/README.md) |
| M13 | [13-Matrices-Grids-and-Simulation/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/13-Matrices-Grids-and-Simulation/README.md) |
| M14 | [14-Intervals-Sweep-Line-and-Ordered-Collections/](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/14-Intervals-Sweep-Line-and-Ordered-Collections/README.md) |
| M15 | [15-Trees-Binary-Search-Trees-and-Traversal-Patterns/](C03-Abstract%20and%20Advanced%20Data%20Structures/15-Trees-Binary-Search-Trees-and-Traversal-Patterns/README.md) |
| M16 | [16-Tries-Prefix-Trees-and-Compressed-Tries/](C03-Abstract%20and%20Advanced%20Data%20Structures/16-Tries-Prefix-Trees-and-Compressed-Tries/README.md) |
| M17 | [17-Heaps-Priority-Queues-and-Data-Structure-Design/](C03-Abstract%20and%20Advanced%20Data%20Structures/17-Heaps-Priority-Queues-and-Data-Structure-Design/README.md) |
| M18 | [18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/README.md) |
| M19 | [19-Backtracking-and-Combinatorial-Search/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/19-Backtracking-and-Combinatorial-Search/README.md) |
| M20 | [20-Greedy-Algorithms-and-Optimization/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/20-Greedy-Algorithms-and-Optimization/README.md) |
| M21 | [21-Dynamic-Programming-Foundations-and-Core-Patterns/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/21-Dynamic-Programming-Foundations-and-Core-Patterns/README.md) |
| M22 | [22-Bit-Manipulation-and-Bitwise-Algorithms/](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/22-Bit-Manipulation-and-Bitwise-Algorithms/README.md) |
| M23 | [23-Advanced-Dynamic-Programming-and-State-Space-Optimization/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/23-Advanced-Dynamic-Programming-and-State-Space-Optimization/README.md) |
| M24 | [24-Advanced-Graph-Algorithms-and-Tree-Structures/](C04-Graph%20Algorithms%20and%20Network%20Optimization/24-Advanced-Graph-Algorithms-and-Tree-Structures/README.md) |
| M25 | [25-Range-Query-Data-Structures/](C03-Abstract%20and%20Advanced%20Data%20Structures/25-Range-Query-Data-Structures/README.md) |
| M26 | [26-String-Algorithms-and-Text-Search/](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/26-String-Algorithms-and-Text-Search/README.md) |
| M27 | [27-Math-Number-Theory-Combinatorics-and-Geometry/](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/27-Math-Number-Theory-Combinatorics-and-Geometry/README.md) |
| M28 | [28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/README.md) |
| M29 | [29-Probabilistic-Streaming-and-Advanced-Data-Structures/](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/29-Probabilistic-Streaming-and-Advanced-Data-Structures/README.md) |
| M30 | [30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/README.md) |
| M31 | [31-Similarity-Search-Retrieval-and-AI-Algorithms/](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/README.md) |
| M32 | [32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/README.md) |
| M33 | [33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/README.md) |
| M34 | [34-Online-Assessments-and-Implementation-Debugging/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/34-Online-Assessments-and-Implementation-Debugging/README.md) |
| M35 | [35-Live-Coding-Interviews-and-Follow-Up-Variations/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/35-Live-Coding-Interviews-and-Follow-Up-Variations/README.md) |
| M36 | [36-Company-and-Role-Specific-Interview-Preparation/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/36-Company-and-Role-Specific-Interview-Preparation/README.md) |
| M37 | [37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/README.md) |
| M38 | [38-DSA-Capstones-and-Final-Interview-Readiness/](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/38-DSA-Capstones-and-Final-Interview-Readiness/README.md) |

## 11. Final operational checklist

- [ ] I have identified a primary role and optionally a secondary role without assuming a particular employer's interview process.
- [ ] I have verified my upstream skills and know the core learning route and the topic-level classification exceptions.
- [ ] I can describe the role's engineering workloads, applicable DSA patterns, failure conditions and downstream limits.
- [ ] I have selected role-relevant advanced or specialist topics, declared target depths and closed their prerequisites.
- [ ] I have independently implemented and tested representative core techniques, including changed constraints and retention checks.
- [ ] I have selected an existing project, agreed on its contract, compared a baseline and optimized alternative, and recorded actual evidence.
- [ ] I can explain the difference between algorithmic bounds, measured local performance and production system behavior.
- [ ] I have a dated role dossier, verified permitted tools, fresh coding assessments and a remediation plan where needed.
- [ ] I can defend project trade-offs, reject an invalid algorithmic assumption, and distinguish DSA from domain expertise and production architecture.
- [ ] My core, advanced, specialist, governance, interview and applied-readiness statuses are separately recorded without fabricated completion claims.

**Next:** use `source-register.md` for technical verification and `stage-completion-standard.md` for formal advancement. This guide is an applied curriculum map, not a standalone DSA or system design course. All actual learner completion and employer-specific readiness remain to be assessed.
