# Role-Specific Preparation Template

**File F14 — Shared DSA role-targeting and preparation standard**

- Parent discipline: `02-Python Programming & DSA/`
- Parent stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- Filename: `role-specific-preparation-template.md`
- Schema version: 1.0 (proposed curriculum standard)
- Audience: beginner who has studied the preceding programming stage; progressively reused through interview preparation and capstones.
- Initial use: role awareness in DSA overview 00; full use in 36 after the relevant foundations, then 38.

## 1. Purpose, scope, prerequisites and learning outcomes

### 1.1 Why this file exists

Data Structures and Algorithms (DSA) gives engineers tools to represent information, reason about computation, and select solutions under constraints. Different engineering responsibilities emphasize different combinations of those tools. A data engineer processing event streams may need frequency counting, ordering and bounded memory; an AI engineer retrieving relevant documents may need similarity search and top-k selection; a backend engineer may need a cache with a carefully specified eviction policy. All still need to understand contracts, correctness, testing and costs.

A **role-specific preparation plan** translates an engineering target into a set of learning priorities, practical tasks, assessment conditions and evidence. A **role dossier** is the evolving record of that plan. It answers five questions: What does the target actually require? Which curriculum modules help? What can I already demonstrate? What should I practise next? What evidence would justify a readiness decision?

This file is a navigation, planning and evidence standard, not a job-search service, complete technical interview course, certification, job guarantee or universal list of hiring rounds. The six role labels are broad families, not mutually exclusive standardized occupations. A title does not determine the actual work or hiring process. Use the job description and recruiter instructions for a specific vacancy when available. DSA mastery alone does not establish overall job readiness.

### 1.2 Prerequisites and curriculum boundaries

| Owner | What to reuse | Quick check |
|---|---|---|
| Stage 1: 01 Computational Thinking and Program Design | Problem decomposition, preconditions, postconditions and traces | Restate a search contract without assuming an order. |
| Stage 1: 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Collection semantics, loops and functions | Write and test a small independent function. |
| Stage 1: 05 Problem Solving Collections and Algorithmic Habits | Elementary complexity and collection choice | Compare scanning a list with enumerating all pairs. |
| Stage 1: 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Test design, independent expected values and regression | Reproduce a small boundary error. |
| Stage 1: 08 Modules Packages Dependencies and Code Quality; 23 Code Reading Refactoring and Code Review | Reproducible evidence and independent defense | Record a revision and actual test result. |
| DSA 00–03 | Discrete mathematics readiness, cost models, correctness and Python interview toolkit | Explain a simple invariant, cost and test plan. |

At initial orientation you need only identify role families and know where to revisit topics. Do not require approximate nearest-neighbor search, advanced graph optimization or resource scheduling as entry prerequisites. Stage 1 completion is an instructional assumption, not an assessed fact. The core/advanced/specialist boundaries and the governing stage completion standard determine full obligations; a role plan supplements them and does not waive a core gate. File titles establish topic ownership, not that their full lesson bodies or assessments have already been completed.

### 1.3 Observable learning objectives

| ID | After studying this file, independently demonstrate that you can… | Evidence |
|---|---|---|
| LO1 | Identify a role, level and scope; distinguish role responsibilities from an interview specification. | Target identity and explicit unknowns. |
| LO2 | Collect authorized sources and separate documented facts from interpretation. | Dated source records and claim classifications. |
| LO3 | Map documented or clearly hypothetical responsibilities to relevant curriculum modules. | Traceable competency-to-module matrix with prerequisites. |
| LO4 | Identify baseline competence and prioritize gaps without inventing scores. | Evidence-linked priority decisions and deferred items. |
| LO5 | Design authorized role-relevant practice with correctness and cost criteria. | Project briefs and fresh coding tasks with measurable acceptance rules. |
| LO6 | Use readiness, interview and reassessment standards without conflating them. | Independent assessment plan, evidence status and remediation. |
| LO7 | Compare distinct role descriptions, update a dossier and defend its limitations. | Versioned comparison and justified change log. |

### 1.4 Companion files

| File | Contribution |
|---|---|
| F01 `README.md` | Stage-wide orientation and evidence rules. |
| F02 `algorithm-template-and-correctness-proof-template.md` | Correctness and termination of practice algorithms. |
| F03 `applied-algorithm-benchmark-template.md` | Comparable timing, memory and quality evidence. |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent references and regression cases. |
| F05 `complexity-and-constraint-analysis-template.md` | Work and resource budgets. |
| F06 `interview-mock-scorecard-template.md` | Observable interview performance; separate scoring instrument. |
| F07 `lesson-teaching-and-practice-standard.md` | Progressive teaching and independent practice. |
| F08 `online-assessment-review-template.md` | Authorized OA conditions, diagnosis and reassessment. |
| F09 `original-to-redesigned-migration-register.md` | Administrative mapping, not learner or employer evidence. |
| F10 `pattern-recognition-and-counterexample-template.md` | Applicability and alternatives under changed constraints. |
| F11 `problem-record-and-source-attribution-template.md` | Problem identity, permission, assistance and evidence history. |
| F12 `python-reference-implementation-and-test-template.md` | Code, tests, versions and execution evidence. |
| F13 `readiness-rubric-and-remediation-template.md` | Competency assessment and non-compensatory gates. |
| F14 `role-specific-preparation-template.md` | Role objectives, mapping, prioritization and plan. |
| F15 `spaced-repetition-and-error-log-template.md` | Error correction and delayed independent retrieval; planned companion until authored. |

## 2. Fundamental concepts: roles, evidence and relevance

### 2.1 A role is a responsibility, not a topic list

A role family describes a recurring type of work. A job description (JD) is a particular employer's description of a vacancy. A competency is a demonstrable capability, for example implementing a correct bounded priority queue, explaining its operation costs and testing its behavior on ties. An interview format specifies how a candidate will be evaluated for a specific process. These are related but different.

Consider a hypothetical JD asking for a service that retrieves relevant records quickly. The documented responsibility is retrieval performance. It is reasonable to propose study of indexing and top-k selection, but the JD does not by itself specify a heap-based interview problem, a particular vector database, an interview duration or a cutoff. A recruiter may later confirm a coding exercise, or the interview may instead involve system design and discussion of prior work. Preserve those distinctions.

| Concept | Example | What it cannot prove |
|---|---|---|
| Role family | AI Engineer | Which company, team, seniority or hiring process applies. |
| Documented responsibility | A posting describes improving search relevance. | Which algorithm must be implemented during an interview. |
| Documented qualification | A posting requires a particular language. | That every role in the family requires that language. |
| Recommended competency | Implement and compare exact top-k methods. | That a recruiter has asked this question. |
| Observed learner evidence | An independent solution, proof and test log. | Performance on all future tasks. |
| Hiring outcome | Offer or rejection in a specific process. | A universal assessment threshold or permanent competence. |

### 2.2 Types of evidence and claim labels

Every substantive row should identify the kind of claim it makes. Do not use a single undifferentiated column named “required skills.”

| Label | Meaning | Example |
|---|---|---|
| `documented` | Supported by an identified source for the exact scope and version. | A public posting states a responsibility. |
| `confirmed-for-process` | Authorized recruiter instructions or candidate materials confirm the condition for the named application. | A specific upcoming assessment permits Python. |
| `inferred` | Reasoned connection between documented work and a skill; not directly stated. | Index maintenance suggests studying update/query trade-offs. |
| `recommended` | Curriculum or mentor choice to build useful capability. | Use an independent reference for a retrieval project. |
| `hypothetical` | Synthetic practice scenario, not a real employer claim. | A teaching target of recall@10 ≥ 0.90. |
| `unknown` | Missing, unclear, stale or conflicting evidence. | Number of technical rounds is not confirmed. |

A certification description is evidence of that certification's scope, not an employer JD. A public interview guide is evidence of the examples and advice it actually states, not confirmation that a particular applicant will receive every listed round. An official job page is stronger evidence of its own requirements than a repost, but it may be revised, cached or removed. An anonymous experience report may suggest a question for a recruiter; it does not establish an official process. Do not collect leaked question banks or confidential assessments.

When a source conflicts with a more specific confirmed instruction, verify dates and scope. Do not silently discard older records; mark them superseded or disputed and link the newer evidence. A direct source that does not mention a topic means “not stated in this source,” not “never evaluated.” If a source is inaccessible, record that fact and do not convert a search preview into a fully reviewed JD.

### 2.3 Source record and permissions

For each public JD or authorized instruction capture the issuer, exact title, requisition ID if present, level and location only as stated, posting or revision date (unknown if absent), access date, URL or restricted evidence locator, source type, applicability, and whether the material can be stored or shared. Record selected requirements in your own words, and brief exact wording only when necessary and permitted. Keep confidential recruiter communications private and do not share personal contact details. Attribution does not grant redistribution rights. Use F11's provenance and sharing conventions.

A role target may be generic at first. In that case leave employer, location, level, JD and interview specifics unknown or not selected. It is legitimate to plan from hypothetical responsibilities, provided the plan is labeled as a recommendation rather than as a sourced hiring requirement. A public example used to learn the method is not an application on your behalf.

### 2.4 Coverage, competency and readiness

Distinguish three questions:

1. **Curriculum topic coverage:** does a relevant module or verified lesson address the competency? A matching filename is an inventory pointer, not a content audit.
2. **Learner competency:** can the learner demonstrate the skill independently under the stated conditions? A test result authored by a mentor is not a learner result.
3. **Role fit:** does the whole profile meet the actual employer's requirements, including experience, non-DSA skills, and process constraints? This needs a much broader assessment.

Do not divide “modules seen” by total modules and call the result job readiness. Even with a complete competency list, a percentage would require a declared scope, denominator, weights and verified measurements; it would still describe that rubric rather than hiring probability. An unknown baseline is not a zero score or a demonstrated gap. A known failure, missing assessment and genuinely out-of-scope competency require different responses.

## 3. Evidence-driven role-preparation workflow

### 3.1 Step-by-step method

```text
Select a role / level / team (if known)
    -> Capture authorized, versioned source evidence
    -> Extract responsibilities and qualifications
    -> Separate hiring instructions and unknowns
    -> Translate responsibilities into candidate competencies
    -> Map competencies to owner modules and prerequisites
    -> Assess current skills independently
    -> Prioritize gaps and schedule authorized practice
    -> Implement, prove, test and measure where applicable
    -> Reassess fresh tasks and review the target version
```

**Step 1 — Define the target.** Start with one role family, a candidate level (or unspecified), a work focus and a preparation horizon. Narrow only when evidence or an explicit learner choice supports it. A generic AI Engineer plan might focus on retrieval and workflow execution. A specific AI Engineer job may focus on evaluation, UI integration or fine-tuning instead. Revisit the target before allocating specialist study time.

**Step 2 — Collect and classify.** Prefer the employer's vacancy page and relevant official interview instructions. Save a minimal permitted source record rather than scraping complete question banks. Record the original date separately from retrieval date. Where the source is an old cached page, do not claim the vacancy is still open. Note whether qualifications are required, preferred, illustrative or unspecified; do not upgrade preferred skills to mandatory ones.

**Step 3 — Extract work requirements.** Give each distinct responsibility an ID. Keep interview claims in a separate table. For example `REQ-01` might concern maintaining a low-latency retrieval service; `INT-01` might be unknown pending confirmation. Break compound responsibilities into independently testable skills without claiming the employer specified your decomposition.

**Step 4 — Translate into DSA competencies.** For each responsibility ask what objects are represented, which operations are frequent, which output contract is promised, what resource/quality constraints matter, what input characteristics hold and which correctness condition must be maintained. Then select candidate data structures and owner modules. A connection can be one-to-many: indexing may involve sorted arrays, trees, hashing, external memory, and approximate retrieval depending on workload. Do not force a one-to-one keyword match.

**Step 5 — Validate the baseline.** Use F13 to test an original unseen main task and a changed-constraint task where appropriate. Preserve actual attempts and assistance in F11. Record `unassessed` when nothing has been attempted. If a required module is not yet studied, mark the prerequisite pending. Do not diagnose a specific weakness from absence of evidence alone.

**Step 6 — Prioritize.** Core learning comes first. Distinguish verified weakness from a need to gather evidence. Order remaining work by importance, evidence confidence, prerequisites, gap severity and practical cost. The same learner may have different priorities for two different target roles. A high-priority task does not become an employer requirement because the plan assigns it a priority.

**Step 7 — Design the practice.** Convert each competency into a contract, expected results, correctness obligations, constraints and acceptance tests. Use the owner module for full theory. Make one task guided and another unseen; hide its solution and pattern tag until the independent attempt finishes. Use a role-relevant project and a deliberately changed requirement, rather than an exact replay of the worked solution.

**Step 8 — Gather and review.** Attach proof (F02), cost (F05), implementation/tests (F12), independent checks (F04), benchmarks when relevant (F03), mock (F06), OA review (F08), and readiness/remediation (F13). Record current status and next review date. Update when the target posting, level, location, technology, assessment rules or learner evidence changes.

### 3.2 From responsibilities to evidence

| Hypothetical responsibility | DSA problem abstraction | Candidate competency | Observable evidence |
|---|---|---|---|
| Remove duplicate events | Equality on event keys; exact vs window-bounded scope | Hash set, time/window contract | Independent oracle and eviction-boundary cases. |
| Return highest scoring documents | Top-k over scored candidates | Selection or bounded heap | Exact sorted reference, tie handling, cost derivation. |
| Respect job prerequisites | Directed dependency graph | Topological ordering and cycle handling | Valid ordering, cycle rejection and independent validator. |
| Schedule work within a memory cap | Feasible placement and priority | Queue, greedy heuristic, resource invariant | Event trace, budget checks and starvation analysis. |
| Optimize a lookup-heavy service | Query/update workload | Index selection | Comparison on same data, update/query costs and limitations. |

A real system may require more than this abstraction. A dependency resolver does not solve network failures; a heap does not manage distributed concurrency; exact nearest-neighbor matching does not establish human relevance. Explicitly mark the abstraction boundary.

### 3.3 Priority rules (proposed curriculum method)

Use three operational priority labels instead of unsupported numerical precision.

| Priority | Meaning | Typical action |
|---|---|---|
| P1 — next | Foundational prerequisite, verified essential gap or urgent evidence-gathering for a key requirement. | Schedule a diagnostic or corrective exercise now; define a gate. |
| P2 — planned | Important role-relevant skill whose prerequisites are satisfied or scheduled. | Practise after P1 and record dependencies. |
| P3 — deferred | Specialist extension or weakly supported inference; not a current core blocker. | Record trigger for revisiting; do not delete from curriculum. |

Importance may be essential, relevant, or extension **within the declared scope**. Evidence confidence may be direct, indirect, hypothetical or unknown. Baseline may be demonstrated, gap observed, unassessed, or deferred by prerequisite. These dimensions must remain separate. If a core prerequisite is unassessed, assign P1 diagnostic, not “failed.” If a specialist item has uncertain hiring relevance, collect evidence or defer it. If a source explicitly requires C++ while your DSA portfolio is Python, record a separate language gap or unknown rather than declaring the requirement satisfied by Python knowledge.

Example: a retrieval-focused generic AI Engineer plan includes complexity, top-k, graphs and similarity search. At entry, all advanced baseline states are unassessed. P1 is the foundational diagnostic. P2 is top-k after the heap prerequisite and graphs after core graph teaching. Similarity search becomes P2 when metric prerequisites and exact reference are ready; advanced ANN remains deferred until then. These are learning recommendations, not proof that the learner has failed any of them.

## 4. Six role families and DSA curriculum mapping

### 4.1 Shared foundation and exact roadmap emphasis

Everyone begins with DSA 00 readiness and 01–04 foundations, then completes the core patterns and gates prescribed by the stage. The following six mappings reproduce the roadmap's proposed emphasis. They are not universal hiring requirements, rankings, relative interview frequencies or exhaustive lists. The order is the original role order; numerical ranges are inclusive DSA module IDs, not a study sequence.

| Role family | Proposed DSA emphasis | Target practice evidence |
|---|---|---|
| Software Engineer | 04–08, 10–12, 15, 17–21; contracts and complexity | General unseen problem portfolio, data structure implementation. |
| Backend Engineer | 14, 17, 18, 25, 29–30; caches, queues, indexes | Cache and scheduling workloads, dependency resolver. |
| Data Engineer | 04–05, 10, 17–18, 25, 29–30; deduplication, streaming, joins/index intuition | Streaming or range-query comparisons, exact vs approximate counts. |
| Machine Learning Engineer | 04–05, 10, 13, 17, 22, 29–31; top-k, sparse layouts, retrieval | Exact top-k reference, sparse data and memory analysis. |
| AI Engineer | 16–18, 26, 29–32; retrieval, dependency/agent workflows | Retrieval quality and scheduling benchmark with correctness/quality constraints. |
| AI Infrastructure Engineer | 12, 14, 17–18, 24, 29–32; resource allocation, scheduling, indexing | Priority queue and resource-budget lab, tail latency and memory evidence. |

For any role, apply 33–38 as appropriate to the governing interview, practice and capstone requirements. Additional modules may be selected for a particular JD, but never quietly replace the roadmap's core obligations. Full coverage of a specialist module depends on track rules and prerequisites. The six role subsections below explain these recommendations rather than claim additional required topics from hiring evidence.

### 4.2 Software Engineer

A software engineer develops software components and systems; actual responsibilities vary from libraries to applications. General algorithmic fluency supports implementation choices, reasoning about correctness and debugging unfamiliar code. Common abstractions include sequences of records, mappings, nested structures, search spaces and dependency graphs.

| Skill cluster | Why the roadmap emphasizes it | Evidence task |
|---|---|---|
| 04–08 | Lookup, repeated ranges, movement invariants and ordered feasibility. | Independently select a pattern for an untagged sequence problem; reject an invalid one. |
| 10–12 | Ordering and selection, pointer manipulation, stack/queue behavior. | Implement a structure and test operation sequences, including empty transitions. |
| 15, 17–18 | Hierarchical and prioritized state, dependencies and reachability. | Traverse a tree; justify heap operations; validate a graph result. |
| 19–21 | Exploring choices, proving local decisions, modeling repeated subproblems. | Compare search, greedy and DP candidates on an original constrained problem. |

Suggested exact project pointers: module 04 `01-build-a-hash-map-from-scratch.md` and module 21 `03-dp-recurrence-derivation-and-brute-force-validation.md`. Start with the former only when representation invariants and collision behavior have been taught. The latter requires recurrence and state sufficiency. An unseen variation could change from finding existence to returning a witness with a specified tie rule. Acceptance includes correctness, independent reference or known answers, complexity and explanation of rejected approaches.

Trade-offs: a structure that is convenient for a small local problem may not satisfy production scale. A faster asymptotic algorithm can add implementation complexity and defect risk. Do not neglect API design, requirements, code quality, security, CI and system design; those are broader engineering disciplines. Python is the curriculum implementation language, not a promise every software interview accepts it.

### 4.3 Backend Engineer

Backend engineering concerns service behavior, state, data access and interactions between components. DSA helps choose data structures for request processing, caches, event queues, scheduling and lookups. The roadmap's emphasis on intervals, heaps, graphs, range queries, streaming and storage is a useful starting point for services handling variable workloads.

| Skill cluster | Example engineering question | Evidence task |
|---|---|---|
| 14 | Which reservations overlap under a defined boundary convention? | Interval conflict detector with touching endpoints and zero-duration policy. |
| 17 | Which item is next to evict or execute? | Cache or priority queue with a simple reference model. |
| 18 | Are prerequisites satisfiable? | Dependency order and cycle detection. |
| 25 | How do query and update frequencies affect a range data structure? | Compare a direct range scan with an indexed method under a fixed workload. |
| 29–30 | How do probabilistic summaries, indexes and large-data operations trade resources? | Measure query/update costs and quantify approximation errors. |

Suggested exact project pointers: module 17 `03-implement-an-lru-cache.md` and module 18 `01-dependency-resolver.md`. For the cache, specify capacity zero, missing-key behavior, update and access recency, and whether returned values are mutable. Compare operation sequences with an independently written simple model. Average-case hash access and linked-list operations can support expected constant-time operations under assumptions; do not promise this for every runtime or concurrent implementation. For the dependency resolver, define edge direction, cycles, duplicate edges, disconnected components and how multiple valid outputs are checked.

Beyond DSA: HTTP, databases, consistency, authentication, concurrency, distributed failure recovery, observability and load testing are separate skills. A local cache implementation is not proof of a distributed caching service, a production eviction policy, or a backend interview pass.

### 4.4 Data Engineer

Data engineers commonly work on ingestion, transformation, storage and reliable data processing. Relevant algorithmic abstractions include grouping records, identifying duplicates, joining keys, sorting beyond available memory, scheduling dependencies and answering aggregate queries. Choose methods using input distribution, data volume and required exactness.

| Skill cluster | Example engineering question | Evidence task |
|---|---|---|
| 04–05 | How can a batch aggregate or deduplicate records? | Exact key-based grouping, prefix query oracle and boundary tests. |
| 10, 17 | How can sorted runs be merged or a stream's largest values retained? | Compare sorting and top-k with fixed tie semantics. |
| 18, 25 | How can a dependency plan or repeated range query be verified? | Cycle detection or query/update workload with an independent oracle. |
| 29–30 | How can bounded memory handle large or streaming data? | Exact vs approximate counts, external sorting or join comparison. |

Suggested exact project pointers: module 29 `02-streaming-analytics-sketch-library.md` and module 30 `03-join-algorithm-comparison.md`. An exact counting baseline can use a dictionary that grows with distinct keys. If an approximate sketch is introduced, specify its error contract, test on known distributions, and do not equate approximate with incorrect when the agreed output is probabilistic. For joins, define duplicates and many-to-many cardinality, output order, null/missing behavior and output size. A join can materialize a large result even when its matching algorithm is efficient. Measure the appropriate scope, including I/O when relevant.

Beyond DSA: SQL, schema modeling, ETL orchestration, distributed compute, governance, data quality and warehouse architecture require their own discipline. Local synthetic data cannot establish scale or exactly-once processing guarantees in a distributed pipeline. Avoid using real customer data for practice.

### 4.5 Machine Learning Engineer

Machine learning engineering includes building, evaluating, deploying and improving ML systems; exact responsibilities differ by team. DSA can support data preparation, efficient feature operations, ranking and retrieval, sparse representations and resource-aware implementation. It complements rather than replaces statistics, linear algebra, modeling and evaluation.

| Skill cluster | Example engineering question | Evidence task |
|---|---|---|
| 04–05, 10 | How do we group observations or select ordered candidates? | Exact aggregation and selection with explicit tie behavior. |
| 13, 22 | How do representation and numerical assumptions affect data processing? | Small matrix/sparse exercise; define integer representation for bit operations. |
| 17 | How do we retain k best scores without fully sorting? | Heap selection versus full sort; compare complexity and output. |
| 29–31 | How can a large dataset or retrieval workload trade accuracy for resource cost? | Benchmark exact and approximate alternatives with a fixed quality target. |

Suggested exact project pointers: module 17 `01-top-k-streaming-tracker.md` and module 31 `02-retrieval-quality-vs-cost-benchmark.md`. Sparse-layout practice should account for nonzero values, index storage, dimension and access pattern, not assume every sparse representation wins. In retrieval, distinguish similarity computation, exact top-k selection, index construction, query time and quality evaluation; do not assume the cost of one equals the others.

Beyond DSA: train/test methodology, feature engineering, model training, deep learning, deployment, monitoring, MLOps and numerical optimization are owned by other curricula. An exact top-k lab does not demonstrate model quality, inference performance on a GPU, or a candidate's ML research capability. Inference, speech and recommendation roles may need substantially different additional skills even within the same role family.

### 4.6 AI Engineer

AI engineering can involve building reliable applications around models, retrieval, tool use, evaluation and agent workflows. Some positions involve training; others are predominantly software engineering. The roadmap's DSA emphasis assumes retrieval and dependency-driven workflow examples, not every AI position.

| Skill cluster | Example engineering question | Evidence task |
|---|---|---|
| 16–18 | How can prefixes be searched, ranked results maintained and task dependencies checked? | Trie exercise, exact top-k selection and dependency graph. |
| 26 | How can a text pattern be matched under explicitly defined text units? | Compare a direct text matcher with a later owner algorithm. |
| 29–30 | How can approximate summaries, indexes and data operations support retrieval? | Compare workloads and record exact/approximate limitations. |
| 31 | How do index choices trade neighbor quality, query latency and memory? | Exact reference and recall–latency–memory experiment. |
| 32 | How can permitted tasks be scheduled under budgets and dependencies? | DAG scheduler with constraint, termination and fairness checks. |

Suggested exact project pointers: module 31 `01-mini-vector-search-engine.md` and module 32 `01-agent-task-dag-scheduler.md`. A retrieval task is not the entire retrieval-augmented generation pipeline. A DAG means a directed acyclic graph; not every agent workflow is acyclic. A DAG scheduler is valid for the chosen finite dependency model; retry loops and dynamic tool calls require additional bounded execution and explicit state policies. A topological order does not by itself optimize latency, cost or execution resources.

Beyond DSA: LLM integration, prompt/data security, grounding, model evaluation, permissions, orchestration reliability, tool execution, and end-to-end serving belong to AI engineering and system architecture. Do not let a retrieval benchmark stand in for an end-to-end answer-quality or security evaluation.

### 4.7 AI Infrastructure Engineer

AI infrastructure engineering concerns the systems that provide computation, storage, networking, orchestration and reliability for AI workloads. Algorithms appear in queueing, placement decisions, capacity management, caching and scheduling. The roadmap's emphasis focuses on the algorithmic subproblems rather than the full infrastructure stack.

| Skill cluster | Example engineering question | Evidence task |
|---|---|---|
| 12, 14, 17 | How can jobs wait, compete and reserve time or resources? | Bounded queue, interval simulation and priority rule tests. |
| 18, 24 | How do dependencies, paths and topology influence execution? | Validate a graph model and compare feasible paths or orderings. |
| 29–30 | How do streaming metrics and indexes behave with scale? | Measure exact and approximate metrics, query/update costs. |
| 31–32 | How do retrieval and serving-related algorithms interact with scheduling/resource budgets? | Resource-constrained schedule and quality/cost benchmark. |

Suggested exact project pointers: module 17 `01-top-k-streaming-tracker.md` (or the queue toolkit in module 12 as a prerequisite exercise) and module 32 `03-bounded-agent-scheduler-and-fairness-test.md`. For an infrastructure-specific variation, define finite jobs with arrival time, resource demand, duration and priority. Do not allocate above available capacity. Specify tie rules, waiting policy, rejection behavior and how a long-waiting job is treated. A priority queue organizes choices but does not guarantee fairness. Feasible placement and policy scoring are separate obligations. A heuristic is not automatically globally optimal; prove any claimed optimality or compare against an exhaustive reference on small instances.

Beyond DSA: operating systems, Linux, GPUs, networking, parallel/distributed systems, Kubernetes, profiling, SRE, ML serving and cost modeling require separate hands-on study. A Python simulator is not a cluster, accelerator or actual production latency test.

### 4.8 Study-order and owner index

The module numbers refer to the DSA stage, not programming-stage modules with identical numbers. Use the following index for role mapping; grouping does not mean numeric order is always the prerequisite order.

| ID | Exact module directory name |
|---|---|
| 00 | `00-Stage-3-Overview/` |
| 01 | `01-Complexity-and-Big-O/` |
| 02 | `02-Coding-Interview-Method-and-Correctness/` |
| 03 | `03-Python-Interview-Coding-Toolkit/` |
| 04 | `04-Arrays-Strings-and-Hashing/` |
| 05 | `05-Prefix-Suffix-and-Cumulative-Patterns/` |
| 06 | `06-Two-Pointers-and-Fast-Slow-Patterns/` |
| 07 | `07-Sliding-Window-and-Contiguous-Range-Patterns/` |
| 08 | `08-Binary-Search-and-Monotone-Feasibility/` |
| 09 | `09-Recursion-and-Divide-and-Conquer/` |
| 10 | `10-Sorting-Selection-and-Partitioning/` |
| 11 | `11-Linked-Lists-and-Pointer-Manipulation/` |
| 12 | `12-Stacks-Queues-Deques-and-Monotonic-Structures/` |
| 13 | `13-Matrices-Grids-and-Simulation/` |
| 14 | `14-Intervals-Sweep-Line-and-Ordered-Collections/` |
| 15 | `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` |
| 16 | `16-Tries-Prefix-Trees-and-Compressed-Tries/` |
| 17 | `17-Heaps-Priority-Queues-and-Data-Structure-Design/` |
| 18 | `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` |
| 19 | `19-Backtracking-and-Combinatorial-Search/` |
| 20 | `20-Greedy-Algorithms-and-Optimization/` |
| 21 | `21-Dynamic-Programming-Foundations-and-Core-Patterns/` |
| 22 | `22-Bit-Manipulation-and-Bitwise-Algorithms/` |
| 23 | `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` |
| 24 | `24-Advanced-Graph-Algorithms-and-Tree-Structures/` |
| 25 | `25-Range-Query-Data-Structures/` |
| 26 | `26-String-Algorithms-and-Text-Search/` |
| 27 | `27-Math-Number-Theory-Combinatorics-and-Geometry/` |
| 28 | `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` |
| 29 | `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` |
| 30 | `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` |
| 31 | `31-Similarity-Search-Retrieval-and-AI-Algorithms/` |
| 32 | `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` |
| 33 | `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` |
| 34 | `34-Online-Assessments-and-Implementation-Debugging/` |
| 35 | `35-Live-Coding-Interviews-and-Follow-Up-Variations/` |
| 36 | `36-Company-and-Role-Specific-Interview-Preparation/` |
| 37 | `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` |
| 38 | `38-DSA-Capstones-and-Final-Interview-Readiness/` |

The authoritative prerequisite map and each owner's completion gate take precedence over an illustrative role plan. Within this standard, a useful initial progression is 00 → 01 → 02 → 03 → 04; learn other core structures and algorithms as scheduled. Learn heap concepts (17) before bounded-heap top-k, core graphs (18) before dependency scheduling, and the appropriate mathematical prerequisites before similarity metrics (31). Revisit applied modules 29–32 only when relevant foundations are ready. Use module 33 for untagged pattern selection, 34 for authorized online assessment practice, 35 for live interviews and follow-ups, 36 for role-specific planning, 37 for continuing practice and 38 for the final capstone. The index does not prescribe that a specialist item be completed before a core item merely because its ID is smaller.

## 5. Reusable blank role-specific preparation template

### 5.1 Record conventions

Copy the template into your own practice record. Do not overwrite the curriculum standard. Use a stable role-plan ID, schema version and target version. Link existing problem records and evidence instead of duplicating lengthy code or private sources. Required fields are marked R; optional fields O. For a required field that does not apply, use `N/A — reason`; for an applicable missing item use `Pending — owner — next check`. Explicitly state `unknown` when the source does not establish a fact. Maintain `draft`, `checked`, `blocked` or `approved` status only at the applicable scope and with evidence. A checked dossier is not an approved learner progression or employer decision.

If execution evidence is attached, record the actual environment and code revision/commit or hash. Keep dates, approvals and observed outcomes honest. When an interviewer or reviewer is absent, do not invent a name or sign-off. Private recruiter records can be referenced by a minimal authorized locator rather than copied. Fields describing employer requirements must remain distinct from fields describing learning recommendations.

### 5.2 Comprehensive blank template

Copy everything inside this block. Extend tables as necessary; placeholders are not completed evidence.

````markdown
# Role preparation dossier — [ROLE-PLAN-ID]

## A. Identity, scope and version
- R Plan ID:
- R Schema version:
- R Author and creation/update dates:
- R Plan revision and supersedes (if applicable):
- R Target role family and exact title (if selected):
- R Target level, employer/team, location and requisition ID (unknown if not established):
- R Target scope / preparation horizon:
- R Stage and applicable owner gate references:
- R Current plan status and reason:
- O Reviewer / approval evidence:

## B. Documented source register

| Source ID | Type / issuer / exact title | Posting or revision date | Access date | URL or authorized locator | Applicability / freshness | Storage and sharing permission |
|---|---|---|---|---|---|---|
| SRC-01 | | | | | | |

- R Source access limitations, missing fields and conflicting/superseded records:
- R Employer-specific requirements status (documented, generic target, unknown):
- O Authorized recruiter correspondence locator (restricted):

## C. Requirements and interview conditions (separate tables)

| Requirement ID | Documented responsibility or qualification in own words | Required / preferred / unspecified | Source ID and relevant section | Date / version | Unknowns |
|---|---|---|---|---|---|
| REQ-01 | | | | | |

| Interview condition ID | Condition (round, language, time, format, tools, assistance, etc.) | Confirmed / public-general / unknown | Source ID and scope | Date / version | Next verification action |
|---|---|---|---|---|---|
| INT-01 | | | | | |

- R Non-DSA requirements and owner discipline:
- R Questions for recruiter, where applicable:
- R Authorization / confidentiality constraints:

## D. Competency mapping and baseline

| Skill ID | Linked requirement or hypothetical goal | Competency / task | Claim label (inferred / recommended / documented, etc.) | DSA owner and prerequisites | Importance | Evidence confidence | Baseline / evidence ID | Gap or evidence need | Priority |
|---|---|---|---|---|---|---|---|---|---|
| SK-01 | | | | | | | | | |

- R Baseline assessment conditions and permitted assistance:
- R F13 record / actual scores or unassessed:
- R Known limitations and missing evidence:
- R Core requirements protected and specialist deferrals (with revisit trigger):

## E. Authorized practice and project plan

| Task ID | Skill IDs | Task / owner project pointer | Prerequisite | Guided / independent / reassessment | Contract and acceptance evidence | Time allocation or milestone | Status / next action |
|---|---|---|---|---|---|---|---|
| TASK-01 | | | | | | | |

- R Fresh main task and changed-constraint assessment scope:
- R Assessment integrity / allowed tools / AI rules:
- R Benchmark workloads, quality and resource budgets if relevant:
- R Planned review dates or milestone triggers:
- O Additional permitted public preparation material:

## F. Evidence index, readiness and remediation

| Evidence ID | Skill/task IDs | Artifact path / revision / digest if executed | Verification method and observed result | Environment if executed | Assistance classification | Status / limitation |
|---|---|---|---|---|---|---|
| E-01 | | | | | | |

- R F06 mock ID and results (or pending / not applicable with reason):
- R F08 OA review ID and results (or pending / not applicable with reason):
- R F13 assessment, critical gates and owner gate decision:
- R F15 error/review links (or pending):
- R Corrective tasks, acceptance criteria and fresh reassessment:
- R DSA preparation status and what it does NOT establish:
- R Separate non-DSA / role-fit limitations:

## G. Maintenance and decision history

| Revision / date | Trigger | Changed source or evidence | Change / rationale | Owner / reviewer | Next check |
|---|---|---|---|---|---|
| | | | | | |

- R Next update date or explicit milestone:
- R Recheck source freshness and applicable interview instructions:
- R Progression decision / limitations / blockers:
- O Approved review evidence (if any):
````

### 5.3 How to complete each section

| Section | Purpose and completion guidance |
|---|---|
| A | Establish exactly which target and version the dossier describes. Do not label an unselected job as confirmed. |
| B | Establish provenance, date and permission for claims. An inaccessible or outdated source remains limited. |
| C | Preserve responsibilities separately from assessment instructions. Record unknown rounds or tools explicitly. |
| D | Convert the target into skills and identify owner modules. Assess before diagnosing a gap. |
| E | Define practice that produces evidence: tasks, constraints, evaluation methods and milestone. Include changed constraints. |
| F | Link actual code, proof, tests, measures and learner outcomes. Pending tasks are not successful results. |
| G | Preserve revisions, document reasons and revisit decisions when targets or evidence change. |

A complete plan does not require completed learner assessments at the planning stage. It requires explicit status and an actionable route to collect missing evidence. A readiness decision does require those assessments. In an orientation-only dossier, a planned specialist exercise is acceptable and must remain planned. During module 36 and capstone work, complete the applicable evidence gates before making a readiness claim.

### 5.4 Compact role-awareness record

For a short orientation exercise, use this abbreviated record instead of the comprehensive form; expand later. It is not sufficient for a full employer-specific readiness dossier.

```text
Role-plan ID / version / date:
Generic role or exact sourced target:
Source ID / date / locator (unknown if not supplied):
Documented responsibility, or hypothetical goal clearly labeled:
Proposed DSA module(s) and prerequisites:
Baseline and evidence (unassessed if none):
Priority and reason:
One practice task + acceptance criteria:
Non-DSA skill or interview condition still unknown:
Next review / evidence needed:
```

## 6. Completed representative template — generic AI Engineer

### 6.1 Scope and evidence status

This is the roadmap's completed **planning example**, not a real application, a real mock interview or a report of learner performance. The target is generic AI Engineer with a retrieval and dependency-workflow emphasis. No employer, level, location or posting was selected for this example. All responsibilities below are hypothetical planning goals; all DSA choices are recommendations. The public comparison exercise in section 7 is separate and does not alter this generic target.

| Field | Completed entry |
|---|---|
| ID | `ROLE-DEMO-001` |
| Schema / record revision | 1.0 / 1 |
| Author / date | Curriculum demonstration, 15 December 2026 |
| Target | AI Engineer — generic, retrieval and agent-dependency emphasis |
| Level / employer / team / location / requisition | Not selected; employer-specific facts unknown. |
| Scope | DSA preparation only; initial awareness followed by relevant core and applied modules. |
| Status | `draft` plan with explicit pending learner assessment. |
| Owner | DSA overview 00, role dossier project in 36, governing gates and capstone 38. |
| Source | Supplied `00-Shared_Standards_and_Templates.md`, F14; roadmap review candidate dated 13 December 2026. This is a curriculum proposal, not a JD. |
| Posting date / URL | N/A — no employer posting selected. |
| Interview instructions | Unknown; no rounds, allowed language, thresholds or timing confirmed. |
| Review | No independent human approval or learner performance claimed. |

### 6.2 Requirements and unknowns

| Goal ID | Hypothetical work goal | Status |
|---|---|---|
| GOAL-01 | Retrieve top-ranked items with a defined scoring and tie rule. | Hypothetical learning objective. |
| GOAL-02 | Compare exact and approximate similarity search under stated quality/resource constraints. | Hypothetical learning objective. |
| GOAL-03 | Validate finite task dependencies and reject cycles when a DAG is required. | Hypothetical learning objective. |
| GOAL-04 | Schedule tasks under a budget without violating dependency or capacity constraints. | Hypothetical extension after core graphs and heaps. |

No job-specific required or preferred qualifications are documented. No claim is made about company interview rounds. Before converting this dossier to a named target, obtain the current authorized JD, record its actual responsibilities and language requirements, and confirm the assessment format with the employer. Public technical interview guidance may help prepare communication, coding and testing, but general examples cannot confirm an AI Engineer round.

### 6.3 Competency and priority matrix

| Skill ID | Linked goal | Proposed DSA competency and owner | Baseline | Evidence needed | Priority and reason |
|---|---|---|---|---|---|
| SK-01 | All goals | 00–04 foundations: contract, Python toolkit, correctness, complexity, tests and hashing. | Unassessed | Fresh basic task plus changed constraint, F13. | P1 diagnostic; dependency of later tasks. |
| SK-02 | GOAL-01 | 17 exact top-k using selection/heap; 10 sorting and selection where needed. | Unassessed | Sorted reference, tie handling, cost derivation. | P2 after foundations and heap teaching. |
| SK-03 | GOAL-03 | 18 dependency resolver and cycle reasoning. | Unassessed | Valid order or specified cycle response; graph tests. | P2 after core graph teaching. |
| SK-04 | GOAL-02 | 31 similarity metrics and exact search; 17 for selection; relevant mathematical readiness. | Unassessed | Exact reference on fixed synthetic data, metric contract. | P2 after prerequisites; no ANN before exact baseline. |
| SK-05 | GOAL-02 | 31 approximate index comparison; supporting 29–30 concepts as relevant. | Unassessed | Quality, latency and memory evidence under same workload. | P3 until exact baseline and track requirements established. |
| SK-06 | GOAL-04 | 32 bounded DAG scheduling and resource rules; 17–18 prerequisites. | Unassessed | Capacity/dependency traces, cycle and fairness tests. | P3 until graph and priority skills established. |

Each mapping is a recommendation based on the roadmap and defined goals, not a documented hiring requirement. Evidence confidence for employer applicability is hypothetical for SK-01–SK-06; the owner pointers are grounded in the curriculum inventory. Foundations are essential for the curriculum, SK-02–SK-04 are relevant to this selected focus, and SK-05–SK-06 are later extensions within this illustrative plan. Other recommended AI topics (16, 26, 29–30) remain in the general role map and may be applied after their prerequisites; this example focuses on 17, 18 and 31, with a later 32 extension. It does not delete or waive core requirements or redefine specialist tracks.

### 6.4 Planned practice, milestones and acceptance

| Task ID | Work and exact curriculum project pointer where applicable | Acceptance evidence | Milestone / current status |
|---|---|---|---|
| T01 | Independent foundation diagnostic, based on an unseen small collection problem. | Contract, baseline, proof, cost and tests; independent variant. | At overview and after relevant owner lessons; pending. |
| T02 | 17 `01-top-k-streaming-tracker.md` with a stated tie rule and bounded memory variant. | Exact sorted reference, correct k boundaries, independent cost and mutation checks. | After 10/17 prerequisites as applicable; pending. |
| T03 | 18 `01-dependency-resolver.md`. | Independent order validator, disconnected cases, cycle detection and changed edge constraints. | After graph owner; pending. |
| T04 | 31 `01-mini-vector-search-engine.md`. | Correct exact nearest-neighbor answers on fixed synthetic vectors; metric/tie rules and proof. | After 17 and similarity-metric readiness; pending. |
| T05 | 31 `02-retrieval-quality-vs-cost-benchmark.md`. | Exact baseline, fair workload, raw recall/latency/memory results and uncertainty; no claims before measurements. | After T04 and ANN owner; pending. |
| T06 | 32 `01-agent-task-dag-scheduler.md` and later bounded scheduling variation. | Dependency/resource invariants, bounded simulation, independent reference for small cases. | After graph/heap and relevant applied lessons; pending. |
| T07 | 36 `01-role-specific-interview-preparation-dossier.md`, plus 35 live mock and 34 authorized OA where relevant. | Actual F06/F08 observations; fresh unseen coding and follow-up, F13 remediation. | Later owner milestone; pending. |

The planning targets below are examples to make acceptance measurable. They are not employer thresholds or production service-level objectives. For exact search, require exact top-k IDs under a deterministic tie rule on all predeclared fixed cases and a bounded independent oracle suite. For a later approximate benchmark, predeclare a quality threshold (for example mean recall@10 ≥ 0.90) and a latency/memory budget **before** running the experiment. The actual numerical resource budget is pending target hardware, workload and constraints. Do not invent an achieved recall, latency or memory pass. For the independent coding assessment, use a fresh problem related to the selected competency and a variant that changes the constraint (for example a one-pass stream rather than a materialized list). The task author should withhold solutions and pattern labels; seeing the worked example here is not an unseen attempt.

### 6.5 Proposed verification packet

| Evidence ID | Artifact planned | Method | Status |
|---|---|---|---|
| E01 | F11 problem/attempt records for T01–T07 | Source, contract and assistance traceability | Pending learner attempts. |
| E02 | F02/F05 proof and cost records for T02–T04 | Independent explanation and boundary reasoning | Pending learner attempts. |
| E03 | F12 code/tests and F04 independent checks | Reproduce exact expected answers; retain failures and regression | Pending execution and code revision. |
| E04 | F03 benchmark for T05 | Fixed dataset, query set, environment, raw samples, quality and resource budgets | Pending actual experiment. |
| E05 | Scheduling trace and independent validator for T06 | Check completion, dependencies, capacity and fairness policy | Pending execution. |
| E06 | F06 mock, F08 if OA applies, F13 gate and fresh reassessment | Observed performance under declared rules | Unassessed; no score. |
| E07 | F15 review and error links | Delayed independent recall and changed-constraint practice | Pending; F15 planned companion. |

The example uses a separate practice workspace selected by the learner; the evidence IDs are intended links, not claims that artifacts have been created. Interpreter, commit, raw outputs and reviewer are pending until actual execution/review. The author has not performed the proposed learner tasks. No readiness percentage can be computed from the plan.

### 6.6 Readiness and maintenance decision

- Baseline: `unassessed`; no F13 dimensions scored, no numerical denominator asserted.
- Independence: assessment conditions will require no AI or solution assistance for independent tasks; any guided attempts will be labeled accordingly.
- DSA readiness: pending core and applicable owner gates, fresh main/changed-constraint tasks, and role-relevant project evidence. A generic project does not verify company-specific fit.
- Non-DSA: LLM application design, evaluation, data/model governance, security, distributed serving and system design require separate evidence in their owner disciplines.
- Update trigger: review after T01 and each completed owner milestone; before any named application, verify current posting and recruiter conditions. Example calendar review: 22 December 2026, or earlier if target changes. This is a proposed checkpoint, not an appointment or completed event.
- Revision history: revision 1 created as a curriculum example on 15 December 2026; no employer evidence, approval or learner result exists. Future versions must preserve prior records and document the change reason.

## 7. Practical role-preparation workbook

### 7.1 Guided source comparison using public role metadata

This subsection demonstrates the source fields required in the role dossier. It is not a bibliography, a hiring-market survey, or a recommendation to apply. Only a small subset of public role metadata and paraphrased requirements is recorded. The page versions were inspected through publicly retrieved web content on 15 December 2026; retrieval date is not publication date. The retrieved pages may be cached. Neither posting's publication date nor current acceptance of applications was independently established; re-open the live employer page and confirm before applying. No interview format or question set is inferred from them.

| Source ID | Source type, title and scope | Posting / revision date | Access date | Public URL |
|---|---|---|---|---|
| JD-A | OpenAI careers — Data Engineer; Applied AI Engineering, San Francisco | Unknown | 15 Dec 2026 | https://openai.com/careers/data-engineer-san-francisco/ |
| JD-B | OpenAI careers — Software Engineer, API Agents; Core Product & Platform, API, San Francisco | Unknown | 15 Dec 2026 | https://openai.com/careers/software-engineer-api-agents-san-francisco/ |

Storage/sharing policy for this learning example: retain only these public links, minimal metadata and own-word summaries; no full statement reproduction or redistribution permission implied. Requisition IDs are not established in the retrieved page text. The API Agents posting describes an experienced engineering role; do not convert it into an entry-level specification. The following rows are deliberately partial extracts, not complete qualification audits.

| Requirement ID and source | Documented responsibility (paraphrased) | Inferred or recommended DSA exercise | Other skills to assess separately | Interview condition |
|---|---|---|---|---|
| A1 — JD-A, responsibilities | Build warehouse ingestion and maintain shared datasets. | 04, 29–30: deduplication, grouping and join comparison. | Data modeling and warehouse pipelines. | Unknown. |
| A2 — JD-A, responsibilities | Make ingestion and processing resilient. | 18: dependency graph and bounded local failure simulation. | Distributed reliability, orchestration, recovery semantics. | Unknown. |
| B1 — JD-B, role description | Develop backend components for agent context and tool-driven workflows. | 17–18, 31–32: ranking, dependencies and bounded scheduling. | Backend architecture, tool integration and permissions. | Unknown. |
| B2 — JD-B, responsibilities | Improve dependable execution and resource efficiency. | 12, 17, 32: queue simulation and resource-policy tests. | Operational reliability, observability and cost evaluation. | Unknown. |

The documented facts belong to these two source versions only. The right-hand DSA mapping is an interpretation. Neither posting directly requires the listed module IDs, a particular DSA round, Python as the sole language, or the curriculum's 19/24 rubric. Both descriptions contain responsibilities outside this file's scope; no role-fit conclusion follows from completing DSA tasks. A public page saying a role uses search does not establish whether the candidate will need to code HNSW in an interview.

Compare the two targets: both may benefit from graph dependencies and bounded resource reasoning. The data-engineering plan would emphasize data movement, joins, aggregation and exactness. The agent-backend plan would emphasize scheduling, state, queues and retrieval. For a named application, read all relevant qualifications, including level/experience, before making a priority decision; a learner might be unassessed for every one of these. Do not mark a gap merely because a role is experienced. Actual fit is outside this exercise.

### 7.2 Worked role-relevant retrieval example (paper demonstration)

This example shows how a task produces evidence for the role plan; full similarity metrics and retrieval algorithms belong to module 31. Assume scores have already been computed by an agreed scoring function; larger is better. Four distinct IDs have integer scores. Return exactly the first k IDs in descending score order with ascending ID as a tie-break; k = 3.

| Item ID | Score |
|---|---:|
| A | 8 |
| B | 4 |
| C | 8 |
| D | 1 |

Exact sorted reference: `[A, C, B]`. A and C tie, so A precedes C. An illustrative approximate result is `[A, C, D]`. Both have three distinct IDs, but the latter misses B. Define neighbor recall@k as the size of the intersection with the reference top-k ID set divided by k, for unique returned IDs and a reference containing k items (k > 0). Here recall@3 = 2/3 ≈ 0.6667. This measures set overlap, not order quality or human relevance. If a candidate returns duplicates or invalid IDs, reject or flag that result under the specified evaluation contract before treating the metric as valid. For k larger than the eligible dataset, explicitly choose a denominator and result-length policy rather than silently divide by k.

Now consider three synthetic queries with exact reference sets of length 10 and intersection sizes 10, 9 and 8. Their recall@10 values are 1.0, 0.9 and 0.8; the equally weighted mean is 0.9. With an illustrative mean-recall target of at least 0.90 this arithmetic example meets the mean target, but it does not meet a separate per-query minimum of 0.90 for every query. Averages can hide poor tail cases. A quality pass alone does not satisfy a latency budget. No index, model or production system was executed to produce these example values.

For a future implementation, define n vectors, d dimensions and 1 ≤ k ≤ n. An exact scan that computes a dense dot-product score for each vector takes Θ(nd) arithmetic operations under a unit-cost numerical model; sorting all n scores adds O(n log n) comparison work and may require Θ(n) stored scores. A bounded min-heap of k retained candidates can instead consider each of the n candidates once, using O(n log(k+1)) total heap work as an upper bound (the exact number of heap comparisons depends on the order), O(k) heap entries and an additional O(k log(k+1)) final ordering cost. Tie handling must use the same total order as the reference. These bounds exclude the pre-existing vector data, index construction, numerical bit/precision costs, output and I/O unless explicitly included. For real cosine or L2 ranking, state normalization, precision, invalid values and ties; do not compare unlike metrics.

**Role evidence:** this one calculation demonstrates a quality measure and a reference contract, not implementation skill. A learner should later derive the algorithm, implement independently, compare the reference against known cases, run the benchmark and record raw results with F03. If an approximate index returns different neighbors, investigate quality under the agreed contract; do not require exact equality for an explicitly approximate method. Real relevance judgments, answer quality, safety and end-to-end latency are additional evaluation layers.

### 7.3 Worked dependency and resource example (paper demonstration)

Assume four finite tasks. A and B are independent, C requires A and B, D requires C. Directed edges point from prerequisite to dependent. A and B each require 2 units of a renewable resource; C requires 3 and D requires 1. Each takes one discrete time slot, and total capacity is 3 units per slot. No preemption, no failures and no concurrent task may exceed total capacity. Task IDs break ties alphabetically. The example is a planning model, not a real cluster.

| Slot | Selected tasks | Resource use | Why valid |
|---|---|---:|---|
| 1 | A | 2/3 | No prerequisite; B would exceed capacity if combined. |
| 2 | B | 2/3 | No prerequisite; C must wait until B completes. |
| 3 | C | 3/3 | A and B completed. |
| 4 | D | 1/3 | C completed. |

The order is valid, uses at most 3 units each slot, and completes all four tasks. A/B cannot share a slot and C must wait for both, D waits for C, so four slots are necessary under this particular model. This proves optimality for this tiny case, not for general multi-resource scheduling. Increasing capacity to 4 permits A and B in the first slot, C in the second and D in the third. Introduce an edge D → A and the dependency graph has a cycle; no topological order exists. The scheduler must reject that invalid DAG or use another explicitly specified workflow model, never silently run a task before its prerequisite.

A simple practice acceptance criterion is to verify each task is scheduled once, predecessor completion precedes the dependent start, concurrent resource use is within capacity and the specified tie rule is applied. For an infeasible individual task, define a bounded rejection or waiting policy before implementation. For fairness, introduce arrivals and a measurable waiting policy in the owner module; static finite examples alone cannot show starvation freedom. The comparison between the 3-unit and 4-unit cases illustrates how constraints change a solution. This does not claim actual GPU speedup or scheduling optimality in production.

### 7.4 Engineering benchmark and trade-off planning

Translate quality goals into decision rules instead of choosing the fastest method blindly. The following numbers are synthetic planning examples, not measured outcomes.

| Candidate | Quality condition | Resource condition | Decision under stated gates |
|---|---|---|---|
| A | Meets exact output contract | Exceeds hard memory cap | Not acceptable for this workload. |
| B | Meets agreed approximate quality threshold | Meets measured budgets (hypothetical) | Candidate only if approximate results are permitted. |
| C | Below agreed quality threshold | Lower measured latency (hypothetical) | Reject despite speed. |
| D | Quality evidence missing | Resource evidence missing | Pending; no basis to select as verified. |

In real practice record the exact definition of latency (per query, batch, or end-to-end), workload distribution, concurrency, warm-up, hardware, software version, repeated samples, scope of memory measurement, and data generation. Do not call batch mean timings p99 latency. If k, data distribution, query mix or index settings change, re-evaluate the decision. For an infrastructure plan, explicitly measure throughput and tail latency under representative load only after system prerequisites; local Python microbenchmarks cannot certify production resource budgets.

## 8. Advanced role-specific preparation and engineering boundaries

### 8.1 Interview preparation without inventing a hiring process

A technical hiring process can include coding, discussion of prior projects, design, domain knowledge, debugging, or other activities. The exact combination depends on the target, level, team and employer. Separate these forms conceptually:

| Format | Possible evidence | Relevant curriculum support | Boundary |
|---|---|---|---|
| Algorithmic live coding | Contract, algorithm, implementation, proof, cost and tests | 02, 33, 35 and F06 | Actual duration and tools must be confirmed. |
| Online assessment | Correct output under judge and timing constraints | 34 and F08 | No hidden-test extraction or prohibited assistance. |
| Practical machine coding | Working component, interfaces, tests, code quality | Programming stage; DSA components | Not solely a DSA round; confirm scope. |
| System design | Architecture, scale, failure modes and trade-offs | DSA building blocks; separate system-design discipline | A graph/heap solution is not a full architecture. |
| Domain technical discussion | ML/AI/data/systems expertise and engineering judgment | Applied DSA modules plus domain disciplines | Do not substitute DSA for domain competence. |
| Project review | Reproducible artifacts and independent defense | Owner projects and 38 | A tutorial or AI-generated repo alone is not independent evidence. |

For a real application, ask the recruiter (where appropriate) which stages are expected, what each evaluates, language/runtime and tooling, time limits, whether execution is permitted, allowed reference material, AI policy, format, evaluation scope, and accommodations. Record answers with date and permission status; do not present sample questions from confidential processes as practice-bank content. Public guides may be used for general preparation only. If rules are unknown, do not assume that AI assistance is permitted; confirm before using it in an actual assessment.

### 8.2 Level, organization and specialization

Level changes the depth and breadth of evidence, not the mathematical correctness of an algorithm. A beginner can show a well-defined contract, clear implementation, direct reference and cost explanation. An experienced engineer may also need to defend alternative architectures, workload assumptions, trade-offs, maintainability and failure modes. These are reasonable training variations, not a universal junior/senior hiring rubric. Follow the actual JD for experience and language requirements. Do not extrapolate requirements for a product company to every global capability center, bank, consulting firm or startup. Module 36 owns the fuller employer and seniority analysis.

For a generic ML or AI role, narrow further when evidence supports it. An inference-oriented ML engineer might benefit from resource and top-k reasoning, while a retrieval-oriented AI engineer might emphasize exact/approximate search and ranking; a platform-oriented role may emphasize storage and scheduling. The six role families overlap. If preparing for two targets, share the foundation packet and maintain separate requirement IDs, non-DSA gaps, and specialist plans. Do not duplicate the same artifact or count it twice toward a fabricated combined coverage percentage.

### 8.3 Maintain a defensible portfolio

A useful role-oriented project packet answers what was built, which requirement or learning goal it addresses, what contract was chosen, why the algorithm works, how cost was analyzed, what alternatives were rejected, what actually ran, and what remains unverified. Attach a revision identifier and environment for executed claims. Include independently derived expected results, regression tests, raw measurements for performance claims and clear limitations. Use a minimal sanitized dataset; no credentials, private client records or confidential interview materials. A README can summarize the evidence and link the details, but it cannot replace them.

During an authorized review, independently explain every important change, reproduce a failure, modify a constraint without consulting a solution, and defend the new code. If AI assistance was used during learning, label it, inspect generated changes and tests, and complete a fresh no-AI assessment before claiming independent mastery. Never remove tests or narrow the input contract just to make results look good. A role dossier is stronger when it admits unresolved uncertainty than when it promises a perfect fit.

### 8.4 Reconcile the plan with actual evidence

A target can change when a posting is revised, a recruiter clarifies the format, a learner fails a prerequisite, or a benchmark invalidates a candidate. Preserve the prior snapshot and append a change record. For example, if a new source specifically mentions native C++ and the learner only has Python practice evidence, the correct action is to record the documented language requirement and unassessed C++ competence, then route it to the relevant learning path. Do not rewrite the Python DSA curriculum to imply C++ has been mastered. If a new instruction says no coding round is planned, record that for the specific process while still retaining the core DSA learning gates.

The best amount of documentation depends on the decision risk. For orientation, one page of goals and sources may suffice. For a specialized application, preserve full evidence and unknowns. Avoid repeatedly collecting identical facts or planning every topic before starting a basic exercise. Prioritize a small number of verified gaps and update based on observed progress.

## 9. Common mistakes, troubleshooting and independent practice

### 9.1 Common failure modes and corrective actions

| Mistake | Why it fails | Corrective action |
|---|---|---|
| Assuming every AI/ML job has a DSA round | Job responsibilities do not establish assessment format. | Record unknown and verify process-specific instructions. |
| Mapping topics by keywords alone | Similar words can imply different contracts or systems. | Identify objects, operations, constraints and evidence tasks. |
| Specializing before core readiness | Later techniques depend on foundations. | Assess prerequisites and sequence specialist work after them. |
| Calling a matching filename full coverage | Inventory is not a lesson-content audit. | Check actual owner content and assessment before claiming coverage. |
| Treating unassessed skills as zero | Lack of evidence is not observed failure. | Mark unassessed and schedule a diagnostic. |
| Computing job-fit percent from completed lessons | Denominator and competency evidence are missing. | Report scoped observed capabilities and unknowns. |
| Copying an old interview experience as official | Time, level and applicability may differ. | Prefer current primary sources and keep anecdote as unconfirmed. |
| Treating an exact top-k lab as a complete RAG system | Retrieval overlap is not answer quality or security. | Define boundaries and assess other layers separately. |
| Comparing approximate methods on different workloads | Quality/cost trade-off cannot be fairly interpreted. | Freeze metric, query set, constraints and measurement scope. |
| Calling a queue automatically fair | Priority alone does not prevent starvation. | Specify policy and test waiting/arrival scenarios. |
| Claiming AI-generated code as independent | Evidence does not demonstrate the learner's capability. | Label assistance and perform a fresh independent attempt. |
| Discarding old plan revisions | Loses provenance and reason for changed priorities. | Preserve previous source/evidence IDs and a revision history. |

### 9.2 Guided activities (with learning checks)

**G1 — Map a generic role to two projects.** Choose the roadmap's Backend Engineer family. Inspect module 17 cache and module 18 dependency project pointers. Write two hypothetical responsibilities, one competency for each, and a measurable task acceptance criterion. A reasonable answer links cache behavior to an independently checked sequence of get/put operations, and dependency processing to a verified order and cycle response. Neither establishes an actual employer requirement.

**G2 — Classify the evidence.** For JD-A and JD-B in section 7, distinguish documented work, inferred DSA exercise, recommended practice and unknown interview condition. Explain why a source's access date is not a publication date. Check that both job and role mapping claims have the appropriate labels. Use the documented and inferred columns as a model, not as a substitute for reading a new source.

**G3 — Calculate a quality metric.** Reproduce section 7.2's recall values by hand and explain why the mean and per-query gates differ. Explain why a missing runtime measurement prevents a resource pass. Do not interpret the numbers as observed learner or production results.

**G4 — Trace a resource schedule.** Reconstruct section 7.3 with capacities 3 and 4. Explain why the original schedule needs four slots and why adding a cycle invalidates the DAG contract. Identify which properties an independent validator would check. No code is required for this orientation activity.

**G5 — Audit a plan.** Take the completed generic role dossier and find three pending evidence items, one non-DSA limitation and one deferred specialist item. Explain why the plan may be structurally complete while learner readiness remains unassessed. Then complete the compact record for another generic role.

### 9.3 Independent exercises (solutions intentionally withheld)

**I1 — Sourced role comparison.** Obtain two distinct authorized current public job descriptions relevant to your learning goals. Record exact titles, source dates and access dates, links, level and location if stated, permitted retention and any missing fields. Extract at least two responsibilities per role. For each, separate the documented requirement from your inferred DSA competency. Record interview conditions only where confirmed. Compare shared and differing preparation priorities; no hiring probability or job-coverage percentage. If a page is inaccessible, substitute a genuinely accessible source and log the reason, or mark this exercise pending.

**I2 — Two-project evidence map.** Select one role family and two existing curriculum project pointers. Verify actual owner filenames. Create acceptance contracts, prerequisite order, independent expected values or validation method, and intended evidence IDs. Explicitly distinguish what the projects cannot establish. Do not claim completion before performing them.

**I3 — Unseen role-relevant coding task.** Ask an authorized reviewer (or use an unexposed, permitted public practice task) to choose a new problem consistent with a studied owner. Record the problem and assistance rules before viewing any solution. Independently clarify, derive, implement, justify and test it, then explain the cost model. Record F02/F04/F05/F11/F12 evidence. At orientation, choose a basic collection problem rather than advanced retrieval. At module 36, choose a problem matched to actual documented or explicitly recommended skills.

**I4 — Changed-constraint follow-up.** After I3, obtain a fresh variant that changes one material constraint (streaming input, memory cap, output tie rule, update frequency or dependency validity). Independently identify which assumptions break, select a valid approach, prove it at appropriate depth and run new tests. Do not see a worked solution before attempting. Record whether this is unseen or assisted and use F13 for reassessment.

**I5 — Applied evidence benchmark (after prerequisites).** Select an owner-approved retrieval or data-processing project. State exact vs approximate contract, fixed workload and predeclared quality/resource budgets. Compare candidates with an independent reference and produce a reproducible F03 packet. Include limitations and explain whether a measured result supports the proposed use. If target hardware is unavailable, restrict conclusions to the local experiment. Do not intentionally exhaust machine resources.

**I6 — Update and defend a role plan.** Simulate an explicit new requirement or obtain an authorized revised JD. Preserve your prior version, identify affected evidence and non-DSA gaps, and update priorities. Complete a fresh independent mock under declared rules with an available reviewer or permitted self-record. Apply F06 for interview performance and F13 for competency separately; remediate any observed gaps. A self-review without sufficient observable evidence is not a verified external assessment.

## 10. Mastery verification, progression and continued use

### 10.1 File-level assessment gates

The initial orientation gate checks whether you know how to use the template, not whether you already know advanced graphs, nearest-neighbor search or resource scheduling. For the following seven gates, use `pass`, `fail`, `pending` or justified deferred scope. An orientation pass does not authorize skipping owner lessons. Full use in module 36 and 38 requires applicable real practice evidence.

| Gate | Objective | Evidence required |
|---|---|---|
| G-LO1 | Define target and scope | A correct generic or sourced target; separate role and interview claims. |
| G-LO2 | Source integrity | Dated source/permission records, explicit unknowns, no unsupported company claims. |
| G-LO3 | Curriculum alignment | Correct module mapping and prerequisites; distinguish inventory pointer from content audit. |
| G-LO4 | Baseline and priorities | Evidence-linked gaps or unassessed status; core protected; rationale for priority. |
| G-LO5 | Practical evidence design | Two role-relevant project pointers or suitable basic tasks, explicit contracts and acceptance checks. |
| G-LO6 | Independent assessment and remediation | Appropriate F06/F08/F13 plan at orientation; actual fresh attempts and evidence at later full-use gates. |
| G-LO7 | Transfer and maintenance | Compare two distinct descriptions, revise plan with traceability, explain limitations and reassessment triggers. |

For initial orientation, use G1–G5 and a simplified independent comparison/record. It is sufficient to demonstrate how the standard works with beginner-level tasks and mark advanced performance explicitly deferred. The shared module's six orientation checks in F01/F13 still apply, including independent basic problem solving and attribution; missing historical migration evidence is an administrative limitation, not a learner defect. For later role-specific completion, complete I1–I6 where applicable under the actual owner standard. If a real JD or allowed assessment cannot be obtained, mark the relevant named-target gate pending and continue generic skill practice without claiming a confirmed hiring process.

### 10.2 Using the shared readiness rubric correctly

F13 defines eight competency dimensions: problem contract, approach, independent implementation, correctness, complexity, testing/debugging, unseen transfer and evidence documentation. Its proposed full-module target is at least 19/24 with each dimension at least 2 and all applicable critical gates (C1 correctness, C2 testing, C3 independence/integrity, C4 evidence/scope, C5 fresh transfer) satisfied, plus the governing owner requirements. Only use this full numerical rule for a complete eight-dimension assessment. For a declared partial assessment, use the actually assessed denominator and do not scale to 24; with no assessed dimensions report no score. Known failures cannot be hidden by high totals or pending items. A role-specific portfolio cannot waive these conditions.

F06's mock-interview scorecard is a different instrument, even though it also uses eight 0–3 dimensions and a proposed 19/24 threshold. It measures interview behaviors and time management, not the same competencies as F13. Do not sum, average or substitute scores between the two. The threshold is a proposed learning rule, not a universal hiring cutoff. A real employer's decision is separate.

For a known gap, record the symptom and verified or suspected cause, a targeted task, measurable success criterion and an independent new reassessment. For unassessed competence, schedule a diagnostic first. For specialist content that is not yet due, record deferral and prerequisite. Link F15 for delayed retrieval and error history; a repeated known solution is independent recall, not automatically unseen transfer.

### 10.3 Final role-preparation checklist

- [ ] Target identity and level are clear or explicitly unknown.
- [ ] Documented responsibilities, qualifications and confirmed interview instructions are traceable to dated, authorized records.
- [ ] Every inferred or recommended DSA skill is labeled; no company-wide interview claims are invented.
- [ ] Core learning obligations and prerequisites remain protected; specialist priorities are justified.
- [ ] Independent baseline evidence exists or is explicitly unassessed; no learner score is fabricated.
- [ ] Practice tasks have precise contracts, independent expected results and measurable constraints.
- [ ] Project and benchmark evidence is linked, versioned and qualified; planned results are not described as measured.
- [ ] Independent main and changed-constraint tasks, remediation and delayed review are planned or actually verified at the appropriate gate.
- [ ] Assessment rules, assistance disclosure and sharing permissions are respected.
- [ ] Non-DSA obligations and unverified role-fit conditions are separately recorded.
- [ ] Dossier revisions, next review and governing completion decisions are explicit.

A role plan is ready for use when its scope, sources, priorities and evidence collection method are coherent. A learner is ready within a specified DSA scope only when the applicable observed performance and governing gates support that conclusion. Neither a completed template nor a collection of project filenames is an employer endorsement. Revisit this record in DSA 00, 36 and 38 and whenever role or learning evidence changes. Use module 37 and F15 for ongoing practice and retention. Continue to the next curriculum file only as directed.

**End of File F14.**
