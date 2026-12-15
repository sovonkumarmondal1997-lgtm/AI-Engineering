# Source Register — Data Structures & Algorithms

**Parent discipline:** `02-Python Programming & DSA/`  
**Parent stage / target module:** `02-Data Structures & Algorithms/`  
**Document:** 08/09 — technical source, claim and verification register  
**Register revision:** 0.9.1 — reviewed working edition, not frozen  
**Original roadmap research date (reported):** 2026-12-13  
**Current verification session:** 2026-12-15  
**Primary language:** Python; local execution environment recorded in Section 7.

## 1. Purpose, ownership and how to use this register

This file is the single stage-level place for research citations, technical source links, evidence status, verification limitations and correction records. The other instructional files intentionally omit external research citations. The register is not a second textbook, a list of claims that have all passed review, or a certificate of learner proficiency. A reference that explains a concept is not by itself evidence that every implementation, bound, proof or variant in the curriculum is correct.

Use the original curriculum names and IDs. In the seven previously generated documents, the local pattern IDs PT-01–PT-46, role IDs R01–R15, and pass-level identifiers are instructional navigation identifiers. They are not external standards. Module-level source assignments are a routing aid; the exact claim and variant determine the final source selection. No original path is renamed.

### 1.1 Document relationships


| Document | Register responsibility |
| --- | --- |
| [README.md](README.md) | Entry concepts, prerequisites, Python semantics |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | Track and depth policy; distinguish design decisions from established facts |
| [curriculum-map.md](curriculum-map.md) | Authoritative paths, lesson ownership, source routing |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | Pattern recognition, proof, costs and representative implementations |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Prerequisite DAG and order; internal learning policy |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Practice research, measurement, test and provenance rules |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Engineering use cases, product documentation, interview scope |
| [stage-completion-standard.md](stage-completion-standard.md) | Acceptance criteria and evidence references; document 09 is not yet authored in this sequence |


`source-register.md` itself owns technical attribution. Individual problem attribution remains in Module 37's `problem-id-registry-and-source-manifest.md` and the relevant problem record; a technical source register cannot replace a problem license or author attribution. The `00-Shared_Standards_and_Templates/` files define proposed record locations. Use them once their actual bodies are available.

### 1.2 Source authority and evidence types

| Evidence type | Meaning | What it cannot establish |
|---|---|---|
| TREE | Exact path in the supplied discipline tree | That the lesson exists as a completed body or is correct |
| DESIGN | Expert-proposed scope, sequencing, role priority, metric or threshold | External endorsement or validated hiring standard |
| DOC | Specific official documentation passage inspected | Behavior in every release or a theorem about all implementations |
| INDEX | Course outline, contents page or book companion reviewed | Full chapter/proof inspection |
| ABSTRACT | Paper summary or bibliographic record inspected | Full paper, assumptions and experimental reproduction |
| EXCERPT | Specific retrievable passage or search excerpt inspected | Full document inspection |
| EXEC | Observed local code run with recorded inputs/output or test suite | Proof for all inputs, production throughput or learner success |
| DERIVED | Reasoned result under explicit mathematical assumptions | Independent external validation unless also cross-checked |
| PENDING | Insufficient, missing or inaccessible evidence | Any freeze approval |

Status applies to an individual source, claim or code artifact, never automatically to every linked file. `SUPPORTED-SCOPE` means the identified limited assertion is supported by the passages inspected; `PARTIAL` means at least one relevant item is supported but some independent or variant-specific evidence is missing; `CANDIDATE` means a reference is routed but its precise passage has not been audited; `DESIGN` is not a research verification status. A source may be authoritative yet irrelevant to a specific claim. Two pages from the same book or project are not independent sources. Prefer official language documentation for Python guarantees, pinned implementation source for CPython internals, textbooks/university notes for proofs, original papers for algorithms and error guarantees, and official project documents for real-world APIs. Compare different independent institutions where feasible.

## 2. Input provenance and current file versions

The following SHA-256 values identify the actual mounted UTF-8 files read in this session. The recovered roadmap is an aggregate working edition; its Appendix D records five historical inputs. Those historical inputs are not separately mounted here (except the supplied discipline tree by name); do not treat their recorded hashes as freshly verified. A file hash confirms identity, not truth. The seven authored documents are available and were inspected for scope, links and executable Python blocks; historical raw web retrieval logs and some earlier auxiliary test drivers are not available as independent files.


| Filename | Bytes | SHA-256 | Role |
| --- | --- | --- | --- |
| `02-Data-Structures-and-Algorithms-Recovered.md` | 346053 | `4b9b8153e1a94c246637953599f277aadfb27153e14bb5fb9d9d18164b53e0b7` | Primary roadmap |
| `Python_Programming_&_DSA.md` | 149301 | `b0addc737f2918d1fce201edc8c2451f01f7fcdbf1875a2e38e1e106b47a4947` | Authoritative inventory |
| `File-generation-prompt.txt` | 14787 | `0b8c1bc1936408c16a505bcc9f90b33081f028a95cca8806f123ffaffdd19e3c` | Authoring requirements |
| `README.md` | 39490 | `367940fba646a7f04f93ead34a8fe5975862bdb290d873bf33dc842116dc0c1c` | Generated instructional document |
| `core-advanced-and-specialist-boundaries.md` | 46052 | `7c00f2aafd79bbe6dbc4b6899d96e162b904cf0e48201bd47bb4cba34ce26ea9` | Generated instructional document |
| `curriculum-map.md` | 260674 | `34c7dc6e7911d5f6e00a3f4328f23d67cab8a9a0574a7c9035db0c68dc41ed6d` | Generated instructional document |
| `interview-pattern-taxonomy.md` | 68871 | `33a82c795d06be9d7e1d94a83183db27c2ce9e60d5e893ea63714ca5350ca78a` | Generated instructional document |
| `learning-sequence-and-prerequisite-map.md` | 103278 | `5d34706eaa99827c1f37904a5daac3faaefd1064a585d02c74ebe6e90d375c97` | Generated instructional document |
| `practice-bank-and-progress-tracker.md` | 105569 | `36b6b7542a930cc2018b4536cae7c12bcdfde7f4c5f6156b2f4a82cdbd7fccb9` | Generated instructional document |
| `role-wise-dsa-application-map.md` | 102975 | `124dd4184a967a9c7249c550a50e40268a5a8d918224679d38b4f69edf57cc44` | Generated instructional document |


The roadmap states 8 categories, 39 modules, 163 SC directories, 554 SC files, 72 named project briefs, 960 stage files and 266 directories including the root; the stage-level authoring sequence contains nine documents. These are curriculum inventory counts, not learning completion. The authoritative discipline tree supplies names; classification and source routes come from the recovered roadmap. The 600 problem slots and D0–D4 scale are design data, not published norms.

## 3. Original source groups S1–S25 — preserved catalogue

The original source identities and historical inspection labels below are reproduced from the roadmap (Section 8.1). These are historical statements, not a claim of new access to every URL. Section 3.2 adds the actual reinspection status from this session. Source group identifiers are stable; append new IDs rather than reassigning them.


| ID | Original source and scope | Historical inspection status / version |
|---|---|---|
| S1 | [MIT 6.006 Introduction to Algorithms syllabus](https://www.ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/) and [lecture index](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/) — foundational structures, sorting, graphs, DP and practice | Index, Spring 2020 |
| S2 | [MIT 6.1200J Mathematics for Computer Science](https://ocw.mit.edu/courses/6-1200j-mathematics-for-computer-science-spring-2024/) — discrete math, proofs, recurrence, probability | Index, Spring 2024 |
| S3 | [MIT 6.046J Design and Analysis of Algorithms lecture index](https://ocw.mit.edu/courses/6-046j-design-and-analysis-of-algorithms-spring-2015/pages/lecture-notes/) — advanced paradigms, interval scheduling, geometric and optimization topics | Index, Spring 2015 |
| S4 | [Python built-in types, 3.13](https://docs.python.org/3.13/library/stdtypes.html) — sequence, integer, mapping semantics; [CPython listobject implementation](https://github.com/python/cpython/blob/main/Objects/listobject.c) — implementation reference | Docs and source listing, 3.13 branch / moving main; source tag not fully audited |
| S5 | [Python collections, 3.13](https://docs.python.org/3.13/library/collections.html) — deque/Counter/defaultdict | Docs, 3.13 |
| S6 | [Python bisect, 3.13](https://docs.python.org/3.13/library/bisect.html) — insertion-point API and insertion cost | Docs, 3.13 |
| S7 | [Python heapq, 3.13](https://docs.python.org/3.13/library/heapq.html) — min-heap invariant and queue operations | Docs, 3.13 |
| S8 | [Python Sorting Techniques](https://docs.python.org/3/howto/sorting.html) — stable sort/key and in-place vs new list; [functools](https://docs.python.org/3.13/library/functools.html), [itertools](https://docs.python.org/3.13/library/itertools.html) — memoization and iterators | Docs, sorting current branch, other two 3.13 |
| S9 | [Python timeit](https://docs.python.org/3/library/timeit.html), [sys, 3.13](https://docs.python.org/3.13/library/sys.html) — measurement, recursion and memory caveats | Docs, current branch and 3.13 |
| S10 | [Princeton Algorithms, 4th ed. companion](https://algs4.cs.princeton.edu/home/) and [Open Data Structures, Pat Morin](https://opendatastructures.org/) — structures, trees, sorting, graphs, string algorithms and B-trees | Index/overview, Princeton 4th edition and ODS online |
| S11 | [Algorithms for Competitive Programming](https://cp-algorithms.com/) — specialist algorithms, range/graph/number theory, contest implementations | Index, secondary community resource; validate against formal sources before relying on proofs or C++→Python translation |
| S12 | [Princeton string algorithms index](https://algs4.cs.princeton.edu/home/) and [CP-algorithms](https://cp-algorithms.com/) — string matching and tries | Index; exact suffix/Aho-Corasick variant sources pending |
| S13 | [Bloom (1970), bibliographic record](https://dblp.org/rec/journals/cacm/Bloom70.html), [DOI 10.1145/362686.362692](https://doi.org/10.1145/362686.362692) — approximate membership origins | Bibliography/abstract via search; full paper not independently audited |
| S14 | [Cormode & Muthukrishnan, Count-Min Sketch (2005), Oxford](https://www.cs.ox.ac.uk/publications/publication17146-abstract.html); [Flajolet et al., HyperLogLog](https://dmtcs.episciences.org/articles/3545) — frequency/cardinality sketch origins | Abstract/bibliographic records; exact error formulas and variants to check at lesson depth |
| S15 | [PostgreSQL index types](https://www.postgresql.org/docs/current/indexes-types.html) — real index selection context | Docs, current branch retrieved; pin deployment version |
| S16 | [RocksDB overview](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview) — storage engine context | Docs/wiki, moving page |
| S17 | [Apache Arrow Columnar Format](https://arrow.apache.org/docs/format/Columnar.html) — representation and format | Docs, format 1.5 shown on retrieved page |
| S18 | [Microsoft technical interviewing](https://careers.microsoft.com/v2/global/en/hiring-tips/technical-interviewing.html), [Amazon software development interview topics](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-topics) — official software interview context | Public guidance retrieved; no employer-specific schedule inferred |
| S19 | [Faiss indexes](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes), [index selection](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index) — flat/HNSW/IVF/PQ trade-offs | Docs/wiki, moving pages; benchmark chosen version |
| S20 | [Manning, Raghavan & Schütze, Introduction to Information Retrieval](https://www-nlp.stanford.edu/IR-book/) — term vocabulary/postings/ranking | Index, book companion |
| S21 | [Malkov & Yashunin, HNSW](https://arxiv.org/abs/1603.09320) — approximate graph search | Abstract (preprint 2016), exact paper parameters not fully checked |
| S22 | [Airflow DAG concepts, 3.0.0](https://airflow.apache.org/docs/apache-airflow/3.0.0/core-concepts/dags.html), [task concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html) — dependencies | Documentation/search excerpts; not a complete Airflow tutorial |
| S23 | [Google OR-Tools bin packing](https://developers.google.com/optimization/pack/bin_packing), [optimization overview](https://developers.google.com/optimization/introduction) — allocation model | Docs/search excerpts; heuristic optimality not inferred |
| S24 | [Kwon et al., PagedAttention (2023)](https://arxiv.org/abs/2309.06180), [vLLM engineering blog](https://vllm-project.github.io/2023/06/20/vllm.html) — serving memory management | Abstract and project blog excerpts; no throughput numbers reused |
| S25 | [RFC 2697](https://www.rfc-editor.org/info/rfc2697/) — token-bucket-related traffic marking reference | RFC record; exact traffic-marking semantics differ from a simple application limiter |


### 3.2 Current reinspection ledger

All current checks below refer to 2026-12-15. A retrieved index, abstract or excerpt is not a full text audit. Where a group contains several URLs, the status refers only to the explicitly named item. URLs in the inherited catalogue are retained even if the current check failed or redirected. Python 3.13 branch pages were served at differing patch-level snapshots (3.13.12–3.13.18); do not assume those snapshots exactly match the local 3.13.5 runtime.


| ID | Actually inspected item | Inspection type | Limit or evidence |
| --- | --- | --- | --- |
| S1 | MIT 6.006 syllabus and lecture index | INDEX | Syllabus and lectures 1–19 route foundational algorithms; no full lecture PDF audit. |
| S2 | MIT 6.1200J course and readings index | INDEX | Spring 2024; contradiction/induction and asymptotics reading sections identified. |
| S3 | MIT 6.046J 2015 lecture index | INDEX | Interval scheduling, amortization, flow; no theorem-by-theorem inspection. |
| S4 | Python 3.13 built-in types | DOC | Types and mutation semantics; original CPython main source link not re-opened; tag audit pending. |
| S5 | Python 3.13 collections | DOC | Container roles, deque and Counter; implementation-specific constants not established. |
| S6 | Python 3.13 bisect; Performance Notes | DOC | Insertion-point semantics and linear insertion cost directly inspected. |
| S7 | Python 3.13 heapq; heap invariant and heapify | DOC | Min heap and linear heap construction directly inspected. |
| S8 | Python 3.13 sorting HOWTO | DOC | In-place vs new list and stability section identified; functools/itertools historical links not re-opened. |
| S9 | Python 3.13 timeit; supplemental S26 tracemalloc | DOC | Small-code timing and allocation scope; inherited sys link not re-opened. |
| S10 | Princeton cheatsheet; Open Data Structures pseudocode contents | EXCERPT / INDEX | Princeton graph and sorting summary; ODS chapters routed, not fully inspected. |
| S11 | CP-Algorithms main index; S30–S36 specific articles | INDEX / EXCERPT | Secondary community material; proof independence and Python adaptation required. |
| S12 | Princeton cheatsheet strings sections; S34 prefix function | INDEX / EXCERPT | Trie, substring and suffix topics routed; full original variants pending. |
| S13 | DBLP Bloom 1970 entry | ABSTRACT / bibliography | Identity checked; original DOI full article not audited. |
| S14 | Oxford and DMTCS direct opens unavailable; S37 alternative records | EXCERPT / PENDING | Count-Min publisher record and HLL conference index found; no full proof audit. |
| S15 | PostgreSQL current index types §11.2 | DOC | Retrieved page identifies v19; pin target deployment version. |
| S16 | RocksDB overview, redirected to meta/rocksdb wiki | DOC | Compaction and stall passages checked; moving wiki, no commit audit. |
| S17 | Arrow Columnar Format | DOC | Format 1.5 in docs labeled v26.0.1; no implementation performance measured. |
| S18 | Microsoft Technical interviews; Amazon SDE search excerpt and recruiter guidance | DOC / EXCERPT | Inherited Amazon direct open unavailable; alternate S38 record supports limited software-role context. |
| S19 | Faiss indexes wiki, table and IVFPQ subsection | DOC | Flat exact vs HNSW and IVF/PQ; inherited selection guideline not reopened; no Faiss benchmark. |
| S20 | Stanford IR book companion | INDEX | 2008 book metadata and online resources; chapters not audited. |
| S21 | arXiv HNSW abstract 1603.09320 | ABSTRACT | Submitted 2016-03-30; v4 2018-08-14; no full proof or benchmark audit. |
| S22 | Airflow DAG 3.0.0 concepts | DOC | Task ordering and workflow definition; separate tasks page not reopened. |
| S23 | Google OR-Tools bin packing | DOC | MIP objective and capacity constraints; overview not re-opened. |
| S24 | arXiv PagedAttention abstract 2309.06180 | ABSTRACT | 2023-09-12; KV-cache management motivation; no benchmark reproduction; blog not reopened. |
| S25 | RFC 2697 full HTML landing and abstract | DOC / EXCERPT | Informational traffic marker, two burst parameters; not a specification for the toy application limiter. |


## 4. Supplemental sources — current verification session

These supplemental IDs are new to this register; they retain the original S1–S25 numbering. An access date is the date this tool returned the record, not necessarily the publisher's last-modified date. No claim is made that these sources were the exact pages used in earlier generation turns unless documented in those files. Directly inspected passages and accessible alternate records are recorded below; the independent second-source requirement remains claim-specific.


| ID | Reference | Type / version | Inspected scope | Use and limit |
| --- | --- | --- | --- | --- |
| S26 | [Python graphlib](https://docs.python.org/3.13/library/graphlib.html); [tracemalloc](https://docs.python.org/3.13/library/tracemalloc.html) | Official docs, 3.13 branch | TopologicalSorter contract; tracked Python allocation blocks | M18, sequence map, M34/37/38; not total RSS or proof of pedagogy |
| S27 | [Dunlosky et al. (2013), Improving Students’ Learning With Effective Learning Techniques](https://doi.org/10.1177/1529100612453266); [publisher page](https://journals.sagepub.com/doi/10.1177/1529100612453266) | Research review, 2013; recommendation passage | Practice testing and distributed practice rated highly; interleaving moderate | M37; no evidence for exact DSA day schedule or mastery threshold |
| S28 | [Roediger & Karpicke (2006), Test-enhanced learning](https://pubmed.ncbi.nlm.nih.gov/16507066/) | Research article abstract, PMID 16507066 | Delayed free recall after prior testing vs restudy | M37; studied prose materials, not DSA hiring outcomes |
| S29 | [Apache DataSketches Frequent Items Overview](https://datasketches.apache.org/docs/Frequency/FrequentItemsOverview.html) | Project docs, search excerpt | Approximate frequencies and implementation-specific bounds | M29; not Count-Min proof or general sketch error formula |
| S30 | [CP-Algorithms Binary Search](https://cp-algorithms.com/num_methods/binary_search.html) | Secondary reference; monotone predicate passage | Monotone Boolean partition; integer boundary reasoning | M08; continuous root search is a separate contract |
| S31 | [CP-Algorithms BFS](https://cp-algorithms.com/graph/breadth-first-search.html) | Secondary reference; applications passage | Unit-edge shortest paths and 0/1 deque variant | M18/24; directed reverse-distance arguments need direction checks |
| S32 | [CP-Algorithms DSU](https://cp-algorithms.com/data_structures/disjoint_set_union.html) | Secondary reference; Time complexity | Amortized inverse Ackermann with rank/size plus compression | M18/24; rollback and deletion require distinct algorithms |
| S33 | [CP-Algorithms Knapsack](https://cp-algorithms.com/dynamic_programming/knapsack.html) | Secondary reference; 0-1 transition passage | Descending capacity update reads prior-item states | M21/23; weights, capacity and numeric-value domain must be specified |
| S34 | [CP-Algorithms Prefix function / KMP](https://cp-algorithms.com/string/prefix-function.html) | Secondary reference; definition and efficient algorithm heading | Longest proper prefix that is also suffix | M26; full KMP complexity and empty-pattern contract audit pending |
| S35 | [CP-Algorithms Fenwick Tree](https://cp-algorithms.com/data_structures/fenwick.html) | Secondary reference; operations passage | Logarithmic additive updates and range queries; linear storage | M25; algebra-specific conditions and indexing required |
| S36 | [CP-Algorithms Dijkstra](https://cp-algorithms.com/graph/dijkstra.html) | Secondary reference; page retrieved, no detailed variant passage audited | Route to Dijkstra proof and implementation | M18/24; lazy heap variant and negative weights separate checks |
| S37 | [Cormode & Muthukrishnan (2005), publisher record](https://www.sciencedirect.com/science/article/pii/S0196677403001913); [DIMACS technical report abstract](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/2003/2003-20.html); [HLL conference index](https://dmtcs.episciences.org/volume/view/id/253) | Bibliographic/abstract search excerpts, 2005 and 2007 | Identity of original sketch papers; HLL estimate context | M29; do not treat HLL standard error as hard bound or interchangeable with CMS |
| S38 | [Amazon SDE interview topics, alternate official URL](https://amazon.jobs/content/en-gb/how-we-hire/interview-prep/software-development-topics); [Amazon recruiter tips](https://www.aboutamazon.com/news/workplace/amazon-job-interview-software-development-engineer-recruiter-tips) | Official employer search excerpts | Software engineer preparation topics | M36; role, geography and process may differ |
| S39 | [Kubernetes scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) | Official docs, moving version | Node filtering and scoring section | M32; feasibility is not global bin packing optimality |
| S40 | [Prometheus histograms and summaries](https://prometheus.io/docs/practices/histograms/) | Official docs, moving version | Quantile error and aggregation caveats | M29/32; do not average instance p95 values |
| S41 | [Hugging Face Transformers generation strategies](https://huggingface.co/docs/transformers/generation_strategies) | Official docs, moving version | Beam search retains and prunes candidates | M31; no global-optimality promise; pin generation config |


### 4.1 Further primary-source acquisition queue

The following remain candidates, not fresh verification records. Retrieve the relevant chapter or paper before using a theorem, bound or reproduction claim: CLRS, *Introduction to Algorithms*, 4th edition; Skiena, *The Algorithm Design Manual*; Kleinberg and Tardos, *Algorithm Design*; Fenwick's original binary indexed tree paper; original KMP and Aho–Corasick papers; Tarjan's union-find analysis; MinHash, reservoir sampling, LSH, BM25, reciprocal rank fusion and MCTS papers. Also obtain variant-specific sources for advanced DP optimization (monotone decisions, quadrangle inequality), persistent structures, suffix structures, A* termination and reopening, graph cuts, flow and matching, external-memory I/O models, tokenizer algorithms and signed bit complexity. Do not record speculative page numbers. Cite the version actually read, with independently inspected corroboration.

## 5. Complete module-to-source routing map

The reference groups below preserve every original module mapping. Supplemental IDs are suggested targeted sources from Section 4, not changes in prerequisites or depth. `curriculum-map.md` is the owner of the full 554-file classification and paths. Each module must still have an atomic-claim ledger when its lessons are authored. The final column identifies the next verification obligation, not a passed assessment.


| Module | Exact directory | Track | Original source groups | Supplemental | Verification obligation |
| --- | --- | --- | --- | --- | --- |
| 00 | `00-Stage-3-Overview/` | G | S1 S3 S18 | — | Diagnostic and governance are proposed; check actual gate |
| 01 | `01-Complexity-and-Big-O/` | C | S1 S2 S3 S4 S9 | S26 | Cost model, tight bounds, amortization, bit and output costs |
| 02 | `02-Coding-Interview-Method-and-Correctness/` | C | S1 S2 S3 S18 | — | Proof obligation per technique, not keyword recognition |
| 03 | `03-Python-Interview-Coding-Toolkit/` | C | S4 S5 S6 S7 S8 S9 | S26 | Version-specific API and runtime guarantees |
| 04 | `04-Arrays-Strings-and-Hashing/` | C | S1 S10 S4 | — | Hash assumptions, mutation, stability, majority promise |
| 05 | `05-Prefix-Suffix-and-Cumulative-Patterns/` | C | S1 S11 S2 | — | Range convention, signed prefix and zero-length exclusion |
| 06 | `06-Two-Pointers-and-Fast-Slow-Patterns/` | C | S1 S10 S11 | — | Sortedness, pointer progress and cycle identity |
| 07 | `07-Sliding-Window-and-Contiguous-Range-Patterns/` | C | S1 S11 | — | Monotonicity, negative-value counterexamples |
| 08 | `08-Binary-Search-and-Monotone-Feasibility/` | C | S1 S6 S11 | S30 | First-true invariant, precision and boundary rules |
| 09 | `09-Recursion-and-Divide-and-Conquer/` | C | S1 S2 S3 S9 | — | Recurrence assumptions and stack costs |
| 10 | `10-Sorting-Selection-and-Partitioning/` | C | S1 S8 S10 | — | Pivot distribution, stable keys and comparison model |
| 11 | `11-Linked-Lists-and-Pointer-Manipulation/` | C | S10 S11 | — | Identity, cycles, sentinel and structural restoration |
| 12 | `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | C | S5 S10 S11 | S31 | Deque/stack invariants, tie policy and amortization |
| 13 | `13-Matrices-Grids-and-Simulation/` | C | S1 S4 S11 | — | Row aliasing, shape, update synchrony and sparse formats |
| 14 | `14-Intervals-Sweep-Line-and-Ordered-Collections/` | C | S3 S6 S11 | — | Endpoint semantics, event ties and ordered insertion |
| 15 | `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | C | S1 S10 | — | Height/width bounds and duplicate policy |
| 16 | `16-Tries-Prefix-Trees-and-Compressed-Tries/` | A | S10 S11 S12 | — | Alphabet/representation, deletion and compression |
| 17 | `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | C | S1 S7 S10 | — | Heap cost, stale entries and cache eviction invariants |
| 18 | `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | C | S1 S10 S11 | S26 S31 S32 S36 | Adjacency representation, edge weights, DSU amortization |
| 19 | `19-Backtracking-and-Combinatorial-Search/` | C | S2 S3 S11 | — | Exhaustive legal choices and output-size bound |
| 20 | `20-Greedy-Algorithms-and-Optimization/` | C | S3 S10 S11 | — | Exchange argument; weighted counterexamples |
| 21 | `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | C | S1 S3 S11 | S33 | State sufficiency, order and numeric capacity |
| 22 | `22-Bit-Manipulation-and-Bitwise-Algorithms/` | A | S4 S11 S2 | — | Python signed-width and integer bit cost |
| 23 | `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | A | S3 S11 | S33 | Optimization preconditions, transition complexity |
| 24 | `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | A | S3 S10 S11 | S31 S32 S36 | Variant-specific graph proofs, weights, flow/cut |
| 25 | `25-Range-Query-Data-Structures/` | A | S10 S11 | S35 | Associativity/identity, lazy composition, query model |
| 26 | `26-String-Algorithms-and-Text-Search/` | A | S10 S11 S12 | S34 | Alphabet, matching contract, collisions and suffix variants |
| 27 | `27-Math-Number-Theory-Combinatorics-and-Geometry/` | A | S2 S3 S11 | — | Integer arithmetic cost, degeneracy and numeric precision |
| 28 | `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | A | S3 S11 | — | Hybrid reduction and approximation guarantees |
| 29 | `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | S | S10 S13 S14 | S29 S37 S40 | Sketch variant, error model, merge compatibility |
| 30 | `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | S | S10 S15 S16 S17 | S37 | Block I/O model, index selection and output multiplicity |
| 31 | `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | S | S19 S20 S21 | S41 | Metric/normalization, ANN tuning and decoding limits |
| 32 | `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | S | S22 S23 S24 S25 | S26 S39 S40 | Capacity, fairness, monotonic clock and idempotency |
| 33 | `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | G | S1 S3 S18 | — | Untagged transfer and invalid pattern detection |
| 34 | `34-Online-Assessments-and-Implementation-Debugging/` | G | S4 S9 S18 | S26 | Permissions, reproducible debugging and fresh tests |
| 35 | `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | G | S18 | S38 | Communication and independent follow-up variation |
| 36 | `36-Company-and-Role-Specific-Interview-Preparation/` | G | S18 | S38 | Current official role/level guidance, no generalized rounds |
| 37 | `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | G | S1 S18 | S27 S28 | Provenance, retrieval practice and denominator policy |
| 38 | `38-DSA-Capstones-and-Final-Interview-Readiness/` | G | S1 S3 S9 S18 | S26 S27 S28 | Actual assessment/project bodies and independent evidence |


### 5.1 Pattern-family source triage (PT-01–PT-46)

The pattern taxonomy contains composite rows. This index preserves their exact titles and owner module IDs. The source columns route to potentially relevant passages, not blanket approval of all statements within a family. `EXEC` in this table means the reference laboratory exercises at least one member, not every listed variant. For the specific externally inspected claims see Section 6. Remaining variants are pending even if a representative example passed.


| Pattern | Exact family / owner | Source route | Outstanding proof or scope check | Representative evidence |
| --- | --- | --- | --- | --- |
| PT-01 | Linear scan, frequency, hash lookup (04) | S4 S5 S10 | Hash distribution and key cost; expected vs adversarial; scan vs full frequency | EXEC |
| PT-02 | In-place compaction/partition (04,06,10) | S1 S10 | Stable compaction vs unstable partition; mutation and write bounds | CANDIDATE |
| PT-03 | Index placement/marking (04) | S1 S11 | Value-domain guard and duplicate termination | CANDIDATE |
| PT-04 | Majority voting / Kadane (04) | S1 S3 S11 | Strict-majority promise and nonempty Kadane initialization | CANDIDATE |
| PT-05 | Prefix/suffix, difference (05,13,25) | S1 S11 S35 | Half-open sum; zero/product cases; dynamic update distinction | EXEC |
| PT-06 | Prefix+hash/remainder/XOR (05,28) | S1 S2 S11 | Prior-prefix count, signed values and no empty range | EXEC |
| PT-07 | Two pointers (06) | S1 S10 S11 | Sorted pair elimination and merge output cost | CANDIDATE |
| PT-08 | Fast/slow (06,11) | S10 S11 | Functional successor, identity and cycle proof | CANDIDATE |
| PT-09 | Fixed / variable window (07) | S1 S11 | Monotone validity and counterexample with signed sums | CANDIDATE |
| PT-10 | At-most to exactly (07) | S1 S11 | Nested integer-threshold sets, exact-count subtraction | CANDIDATE |
| PT-11 | Binary search / answer search (08) | S6 S30 | Insertion boundary, monotone predicate, log of domain size | EXEC |
| PT-12 | Merge, quicksort, selection (10) | S1 S8 S10 | Pivot distribution, stability, comparison bound and scratch | CANDIDATE |
| PT-13 | Counting/radix/bucket (10) | S1 S10 | Bounded key range and digit/bucket distribution | CANDIDATE |
| PT-14 | Matrix/grid and simulation (13,18) | S4 S11 S31 | Row aliasing and synchronous update, grid degree | CANDIDATE |
| PT-15 | Interval merge/sweep/compression (14) | S3 S6 S11 | Interval endpoint rules and event tie ordering | CANDIDATE |
| PT-16 | Linked transformations (11) | S10 S11 | Identity and lost-link prevention | CANDIDATE |
| PT-17 | Stack / parsing (12) | S5 S10 | Grammar and unmatched prefix invariant | CANDIDATE |
| PT-18 | Monotonic stack/deque (12,28) | S5 S11 | Expiry, ties and amortized candidate removal | EXEC |
| PT-19 | Tree DFS/BFS/BST (15) | S1 S10 | Height versus width, BST duplicate and balance conditions | CANDIDATE |
| PT-20 | Trie / compressed trie (16) | S10 S12 | Alphabet and representation cost | CANDIDATE |
| PT-21 | Heap / top-k / k-way / median (17) | S7 S10 | Heap invariant, k=0, stream/output and tie policies | EXEC |
| PT-22 | Composite cache / timestamp map (17,28,32) | S5 S7 S10 | Hash+list eviction and stale priority memory; thread safety | CANDIDATE |
| PT-23 | BFS / multi-source / 0-1 BFS (18,24) | S10 S31 | Unit edges; distinguish 0-1 BFS from standard BFS | EXEC |
| PT-24 | DFS / topo / SCC / cuts (18,24) | S10 S26 S11 | Directed vs undirected cycle/cut rules; topological order | EXEC |
| PT-25 | DSU (18,24) | S10 S32 | Rank/size and path compression; deletion not native | PARTIAL |
| PT-26 | Weighted shortest paths (18,24) | S1 S10 S36 | Nonnegative weights; lazy heap cost vs indexed heap | PARTIAL |
| PT-27 | A*, bidirectional search (24) | S3 S11 | A* heuristic admissibility, consistency, reopen and stop rule | CANDIDATE |
| PT-28 | MST / flow / matching (24) | S3 S10 | MST vs flow objective; exact variant-specific complexity | PARTIAL |
| PT-29 | Balanced tree / LCA / Euler tour (24,25) | S10 S11 | Balance, static tree preprocessing and dynamic invalidation | CANDIDATE |
| PT-30 | Recursion / divide and conquer (09,10) | S1 S2 S3 | Decreasing subproblem size, recurrence assumptions | CANDIDATE |
| PT-31 | Backtracking / constraint search (19) | S2 S3 | Output-sensitive enumeration and sound prune | CANDIDATE |
| PT-32 | Greedy / exchange (20) | S3 S10 | Exchange proof and weighted objective counterexample | CANDIDATE |
| PT-33 | DP / memoization / tabulation (21,23) | S1 S3 S33 | State meaning, transition order, pseudo-polynomial cost | EXEC |
| PT-34 | Advanced DP / game / digit / bitmask (23,28) | S3 S11 | Optimization assumptions and subset state cost | CANDIDATE |
| PT-35 | Bitset/XOR/submask (22) | S2 S4 S11 | Fixed-width vs arbitrary precision; mask enumeration | CANDIDATE |
| PT-36 | Fenwick/segment/sparse table (25) | S35 S10 S11 | Additive Fenwick invariant, sparse-table idempotence and lazy composition | EXEC |
| PT-37 | Offline/Mo/meet-in-middle (25,28) | S11 | Offline reordering, add/remove cost and meet-in-middle combine | CANDIDATE |
| PT-38 | Exact string matching / KMP / Z (26) | S12 S34 | Prefix fallback, exact-match output and empty pattern | PARTIAL |
| PT-39 | Rolling hash / automaton / suffix (26) | S10 S12 S11 | Collision verification, automata and suffix construction cost | CANDIDATE |
| PT-40 | Number theory / geometry (27) | S2 S3 S11 | Euclid remainder steps, bit complexity, geometric degeneracy | CANDIDATE |
| PT-41 | Randomized/approximation/branch-bound (28) | S3 S11 | Proof of approximation ratio and valid pruning bound | CANDIDATE |
| PT-42 | Sketches / filters / streaming (29) | S13 S14 S29 S37 | Error model, merge and false-positive policy | PARTIAL |
| PT-43 | External sorting / indexes / joins (30) | S10 S15 S16 S17 | External I/O and joins, spill/compaction, output cardinality | EXEC |
| PT-44 | Similarity / ANN / sparse retrieval (31) | S19 S20 S21 | Exact metric, tie policy, ANN recall/latency vs relevance | EXEC |
| PT-45 | Beam / top-p / tokenization (31) | S41 S19 | Beam pruning, top-p sampling and tokenizer version | PARTIAL |
| PT-46 | DAG scheduling / queues / token bucket / cache (32) | S22 S23 S24 S25 S26 S39 | Dependency, rate, capacity and fairness invariants | EXEC |


## 6. Claim-level verification ledger

### 6.1 How to record a claim

Use an immutable `CLAIM-<owner-module>-<serial>` ID for each atomic assertion; keep a revision when the assertion changes. Record the exact file and heading/line range or commit, variant, input domain, output contract, cost model, source IDs and exact passages, source versions and access dates, mathematical derivation or proof obligations, code hash and tests, inspection status, outstanding conflicts, reviewer and next action. A claim that combines several variants should be split. This ledger contains a representative first set of stage-document claims. It is not the complete ledger for the 554 SC files. The sources described as candidates in Section 5 must be acquired and inspected before final lesson-level signoff.

For all current web records in the following table the inspection date is 2026-12-15; versions are those recorded in Sections 3–4. Exact internal document headings identify the current mounted revisions in Section 2. Mathematical statements use unit-cost primitives only where explicitly stated. The final column says what evidence remains. `PARTIAL` is not a pass. `SUPPORTED-SCOPE` applies only to the narrow claim and stated domain, not adjacent generalizations.


| Claim ID | Current document location | Narrow claim | Domain / model | Sources and inspected sections | Evidence and remaining work | Status |
| --- | --- | --- | --- | --- | --- | --- |
| CLAIM-03-001 | README §2; taxonomy PT-01 | Hash-indexed membership can avoid rescanning; typical lookup is expected, not guaranteed constant | Hashable bounded keys; expected hashing model, not a worst-case promise | S4 mapping semantics; S10 hash table summary; S1 lecture 4 index | EXEC README example; formal hash model and pinned CPython implementation still to audit | PARTIAL |
| CLAIM-03-002 | curriculum map M03; taxonomy PT-11 | Bisection returns insertion boundaries, not proof of membership | Sorted comparable keys; equality check needed for membership | S6 bisect_left / Searching Sorted Lists; S30 monotone partition | Taxonomy execution covers lower-bound variants; source corroboration for boundary model | SUPPORTED-SCOPE |
| CLAIM-03-003 | curriculum map M03; taxonomy PT-11 | List insertion may dominate logarithmic bisection | Array-like Python list; worst-case shifted suffix | S6 Performance Notes; S10 ODS array-based lists contents (candidate) | S6 directly documents O(n) insort; independent exact chapter pending | PARTIAL |
| CLAIM-03-004 | curriculum map M03; taxonomy PT-21 | heapq uses a min heap and heapify is linear | Python 3.13 API; ordinary comparable items | S7 heap invariant / heapify; S10 priority-queue summary | Heap examples execute; distinguish heapify from repeated push; second source for exact heapify analysis pending | PARTIAL |
| CLAIM-03-005 | curriculum map M03 and M10 | list.sort mutates whereas sorted returns a new list | Python documented behavior | S8 Sorting Basics; S4 mutable sequence semantics | Both Python pages are one authority; independent language text not obtained | PARTIAL |
| CLAIM-03-006 | curriculum map M03; taxonomy PT-17/18 | deque supports efficient end operations, unlike front removal from list | End operations; not arbitrary deque access | S5 container summary; S10 stacks/queues and array-based lists contents | Need exact secondary passage and cost model for all operations | PARTIAL |
| CLAIM-01-001 | README §5; taxonomy §6 | O upper bound, Ω lower bound and Θ both; 3n+5 is Θ(n) | n >= 1, nonnegative functions | S2 reading list §14.7, S10 analysis index (candidates) | DERIVED: 3n <= 3n+5 <= 8n; primary theorem sections not fully inspected | PARTIAL |
| CLAIM-01-002 | taxonomy §6 | Triangular iteration count is n(n-1)/2; repeated doubling from 1 to at least n is ceil(log2 n) | Integer n >= 1; loop with inner indices 0..i-1 | S2 asymptotics/induction routing | DERIVED by arithmetic series and powers of two; second exact reference pending | PARTIAL |
| CLAIM-05-001 | taxonomy PT-05/06; tracker §9 | Half-open range sum is P[r]-P[l]; count prior prefix frequencies before inserting current prefix | Additive integer sums; 0 <= l <= r <= n; nonempty counting | S1/S11 source routing; S35 additive range model | DERIVED telescoping sum and earlier-prefix bijection; EXEC signed-subarray tests; exact independent prefix reference pending | PARTIAL |
| CLAIM-07-001 | taxonomy PT-09; practice tracker | A conventional shrink-on-excess sum window can fail with negative values | Signed integer array; ordinary positive-sum invariant no longer valid | S11 candidate; taxonomy counterexample | DERIVED [4,-3,2] target 3; generalized signed-window theorem not claimed | PARTIAL |
| CLAIM-08-001 | taxonomy PT-11; curriculum M08 | Binary search can locate the boundary of a monotone Boolean predicate | Finite ordered integer domain, consistent predicate, correct sentinel/empty-case policy | S6 insertion point; S30 arbitrary monotone predicate subsection | Two-source conceptual cross-check; taxonomy code executes sorted lower-bound variant, not every feasibility function | SUPPORTED-SCOPE |
| CLAIM-18-001 | taxonomy PT-23; curriculum M18 | BFS yields shortest number-of-edge distances on an unweighted graph | Adjacency lists; unit edges; standard visited-on-discovery | S31 Applications of BFS; S10 Princeton graph algorithm summary | EXEC BFS sample and reference tests; distinguish reachable subgraph cost and 0-1 extension | SUPPORTED-SCOPE |
| CLAIM-18-002 | sequence §5/11; role map §7 | A complete topological order exists exactly for a DAG | Finite directed graph; predecessor mapping must be interpreted consistently | S26 TopologicalSorter contract; S10 directed graph summary | EXEC sequence and role code; local prerequisite graph consistency is separate from learning effectiveness | SUPPORTED-SCOPE |
| CLAIM-18-003 | taxonomy PT-25 | DSU with path compression and rank/size achieves inverse-Ackermann amortized operation bound | Standard incremental union-find; no arbitrary deletions | S32 Time complexity; S10 union-find routing | Full independent formal proof and exact variant audit pending | PARTIAL |
| CLAIM-18-004 | taxonomy PT-26 | Standard Dijkstra requires nonnegative edges | Finite graph and nonnegative weights; distinguish heap implementation | S10 graph summary, nonnegative Dijkstra row; S1 lecture 13 index; S36 candidate | Negative edge counterexample; exact lazy-heap bound and proof require variant-specific inspection | PARTIAL |
| CLAIM-20-001 | taxonomy PT-32 | Earliest-finish unweighted interval selection is not a general weighted optimum rule | Maximize count of compatible intervals, not total weight | S3 interval scheduling index; S10 sorting applications candidate | Exchange proof and weighted counterexample must be audited at lesson depth | PARTIAL |
| CLAIM-21-001 | taxonomy PT-33; §7 | Descending capacities in a 1-D 0/1 knapsack update prevent reuse of an item | Nonnegative integer capacity; positive integer weights; each item chosen at most once | S33 decreasing-order transition; S1 dynamic-programming index | EXEC taxonomy oracle comparison; independent precise derivation reference pending | PARTIAL |
| CLAIM-25-001 | taxonomy PT-36; §7 | Additive Fenwick tree supports logarithmic point updates and prefix queries using linear storage | Standard additive variant, bounded values, valid indexes | S35 operations passage; S10 range-tree routing candidate | EXEC taxonomy Fenwick range example and checks; independent theorem citation pending | PARTIAL |
| CLAIM-26-001 | taxonomy PT-38 | Prefix function records longest proper prefix also suffix | Nonempty processed prefix, conventional zero initial entry | S34 Prefix function definition; S10 substring search index | Exact KMP variant, output cost, empty pattern and independent proof still pending | PARTIAL |
| CLAIM-29-001 | role map; taxonomy PT-42 | Approximate frequency sketches must specify error and memory model | Specific stream, sketch and parameterization | S29 frequent-items docs; S14/S37 sketch paper records | No interchangeable CMS/HLL bounds; full theorem and empirical evaluation pending | PARTIAL |
| CLAIM-30-001 | role map §7; taxonomy PT-43 | Hash join preserves duplicate multiplicities if each bucket retains every matching row | Teaching inner join on hashable comparable keys; no SQL NULL semantics; output z | S15 indexes context; S10 hashing index (not join theorem) | DERIVED expected O(n+m+z) excluding key-size and validation costs under expected constant hashes; EXEC 1600 comparisons; database join source pending | PARTIAL |
| CLAIM-30-002 | role map R04; taxonomy PT-43 | PostgreSQL supports distinct index types for different predicates | PostgreSQL v19 documentation, no latency SLA | S15 §11.2; S10 B-tree context | DOC supports product statement; independent product-specific source not needed for identity but theorem comparison pending | PARTIAL |
| CLAIM-30-003 | taxonomy PT-43; role map R03/R04 | RocksDB compaction affects storage organization and can contribute to stalls | Configured RocksDB workload; no universal performance magnitude | S16 compaction/Avoiding Stalls; S10 external-memory index | No production measurements or write-amplification formula verified | PARTIAL |
| CLAIM-30-004 | curriculum M30; role map | Arrow is a columnar in-memory format | Format 1.5, not every columnar system | S17 introductory format definition; S10 external-memory context | Not a benchmark of cache locality or zero-copy under all conditions | PARTIAL |
| CLAIM-31-001 | role map §7; taxonomy PT-44 | Exact dense L2 or inner-product search is distinct from approximate HNSW | Metric, ties, dimension and normalization fixed; finite vectors | S19 Faiss index table; S21 HNSW abstract | Two independent source types support exact vs approximate distinction; no ANN implementation or throughput validation | SUPPORTED-SCOPE |
| CLAIM-31-002 | role map §7 | Exact-neighbor recall@k = overlap/k under a reference set of k distinct IDs | k positive and exactly k reference IDs; consistent tie policy | S19 exact vs ANN context; S20 IR book candidate | DERIVED ratio; EXEC exact retrieval compares heap vs sort; ANN recall benchmark not executed; relevance differs | PARTIAL |
| CLAIM-31-003 | taxonomy PT-45; role map R09/R11 | Beam search retains several candidates and prunes others | Specific generation configuration; no global optimum guarantee | S41 Beam search subsection; S19 selection analogy only | Independent decoding source and top-p/tokenizer variants pending | PARTIAL |
| CLAIM-32-001 | role map §7; taxonomy PT-46 | Workflow ordering can use dependencies; resource scheduling also needs feasibility | Airflow 3.0.0 DAG/task relations; Kubernetes scheduler context | S22 DAG attributes; S39 filtering/scoring; S26 mathematical topological sort | DOC and EXEC DAG code; runtime failure, retry and resource allocation not solved by ordering alone | SUPPORTED-SCOPE |
| CLAIM-32-002 | role map R07/R13/R15 | Bin packing minimizes number of capacity-limited bins in its classical formulation | Each item assigned once; fixed capacities and sizes | S23 problem summary and constraints; S3 optimization index candidate | No heuristic optimality proof; second exact source pending | PARTIAL |
| CLAIM-32-003 | role map §7 | A simple application token bucket admits work within capacity and refill budget | Nonnegative cost; elapsed monotonic time; bounded initial capacity; no concurrent races | S25 RFC traffic marker context only; toy algorithm contract differs | DERIVED balance invariant; EXEC bucket and meter checks; production concurrency and distributed correctness pending | PARTIAL |
| CLAIM-32-004 | role map R13; §7 | PagedAttention targets KV-cache memory waste in LLM serving | Published method context, not toy scheduler or every inference workload | S24 arXiv abstract; S39 scheduling context not independent evidence for paper | No throughput numbers reproduced; full paper and implementation audit pending | PARTIAL |
| CLAIM-37-001 | practice tracker §5 | Retrieval practice and distributed practice can improve retention | Educational studies and review contexts; no guaranteed individual outcome | S27 recommendation passage; S28 delayed recall abstract | Different studies support general practice principle; exact 1/3/7/14/30-day plan is DESIGN | SUPPORTED-SCOPE |
| CLAIM-37-002 | practice tracker §9 | timeit measures small code snippets; tracemalloc traces Python allocation blocks rather than total process memory | Python 3.13 docs; setup, repetitions and measurement scope specified | S9 timeit introduction; S26 tracemalloc introduction | Two tools are separate APIs; no memory benchmark or process RSS measured | PARTIAL |
| CLAIM-36-001 | role map §8 | Microsoft and Amazon public technical guidance includes problem-solving or coding preparation | Official software-oriented context; actual role and level vary | S18 Microsoft Engineering lifecycle; S38 Amazon recruiter tips and SDE search excerpt | No inference of identical DSA rounds, difficulty or required counts for 15 roles | SUPPORTED-SCOPE |
| CLAIM-32-005 | role map §9 | Averaging precomputed instance p95 values does not generally yield pooled p95 | Different instance distributions; histogram aggregation requires compatible buckets | S40 quantile aggregation example; S2 probability routing | DOC supports warning; toy scheduler has no measured tail-latency result | PARTIAL |


### 6.2 Internal policies and source-independent accounting

The following items are internal decisions or verified inventory relationships. Do not seek external authority to certify a custom threshold or label; verify alignment with user requirements instead.


| Record | Internal policy | Evidence / resolution |
| --- | --- | --- |
| DESIGN-01 | C/A/S/G, D0–D4 | Roadmap §2 and prior boundaries file; retain exact lesson-level overrides. |
| DESIGN-02 | 249 owner-based core entries | 252 C-classified SC entries minus three Module 25 revisits already owned by Module 05; this is a proposed denominator, not number of distinct algorithms. |
| DESIGN-03 | 600 bank slots, 150 easy/350 medium/100 hard | Roadmap inventory; slots are capacity, not solved or unique problems. |
| DESIGN-04 | Seven milestones and 49 pass-level nodes | Learning sequence file extends roadmap; DAG feasibility does not establish pedagogical optimality. |
| DESIGN-05 | 80/100 gate with critical floors | Roadmap §9 internal pass proposal, not psychometric validation or employer cutoff; apply stricter original gate if actual body says so. |
| DESIGN-06 | Day 1/3/7/14/30 retention schedule | Suggested cadence; S27/S28 motivate spaced retrieval in general only. |
| DESIGN-07 | R01–R15 role priorities, 7 pathways | Curriculum recommendations, not frequency of hiring requirements; verify role-specific job evidence separately. |
| DESIGN-08 | Independent/no-AI evidence, H0–H3/HX labels | Practice policy, not universal interview rules; log actual permissions and assistance. |


## 7. Reproducible local execution evidence — current session

### 7.1 Scope and method

All fenced Python blocks from the seven existing authored Markdown files were located. Nine blocks were found across five files; two governance/map files contain no fenced Python. The blocks were executed in temporary directories without modifying any existing curriculum document. For the taxonomy, block 1 was written as `dsa_examples.py` so block 2 could import it as authored. Each block was run in its own Python process, with a 30-second per-block timeout; exit status and stdout/stderr were captured. No external model API, GPU, database, package installation or network workload was required for these local examples. The runtime version and platform are observed below. The code hash is SHA-256 of the extracted UTF-8 source including the trailing newline, not the entire Markdown file hash.


Runtime: `3.13.5 (main, Jul 15 2026, 20:25:40) [GCC 14.2.0]`  
Platform: `Linux-6.18.64-x86_64-with-glibc2.41`  
Session date: 2026-12-15. All nine processes returned exit code 0 and empty stderr. A definition-only block can exit successfully without exercising its functions; the subsequent taxonomy test block supplies test evidence.


| Execution ID | Markdown file / Python block | SHA-256 of block | Exit | Observed stdout |
| --- | --- | --- | --- | --- |
| EXEC-01 | `README.md` / 1 | `2b0379a85c57544cf55c2c60f9d054b07de782b5b7aec3f6c0ccf5c3868dc22e` | 0 | [True, False, True] |
| EXEC-02 | `interview-pattern-taxonomy.md` / 1 | `30e48fdfbc9fa5b05f6f933c2ffb6adf1dff4e4781bc168fc20d2647198bb689` | 0 | (empty; definitions imported by block 2) |
| EXEC-03 | `interview-pattern-taxonomy.md` / 2 | `9a42eda148dfda59713ca6d5da01ecf6258b8d6a6853d4bf14b29dd050df38e0` | 0 | CPython 3.13.5 Linux x86_64; Successful assertions: 236869; Examples: True 1 3 [3, 3, 5] {'a': 0, 'b': 1, 'c': 1, 'd': 2} 7 [9, 9, 7]; Fenwick: 7 |
| EXEC-04 | `learning-sequence-and-prerequisite-map.md` / 1 | `95ae3403e2a2792d6a23f1172518c4a48211e1f7c02fc203f2bf74383e3313f2` | 0 | 10-basic -> 06 -> 11 -> 17-heap -> 10-return |
| EXEC-05 | `practice-bank-and-progress-tracker.md` / 1 | `7f0d33de564afa4500b230928ea916ef4d0357db01d2471caba62d594f4c56b5` | 0 | known, exhaustive, randomized: (5, 4004, 200) |
| EXEC-06 | `practice-bank-and-progress-tracker.md` / 2 | `1b5b466c8cb296b07e9b6e1ae59470fed88742f75cb1673d73fa29290616652c` | 0 | Synthetic core, independence and retention checks passed. |
| EXEC-07 | `role-wise-dsa-application-map.md` / 1 | `632d249420080672c58357c5c7ac1efba64184229583f4b647fdf6404b12cab7` | 0 | join examples passed; differential cases: 1600 |
| EXEC-08 | `role-wise-dsa-application-map.md` / 2 | `d95fdd95318bea158e4babdb4d3d88148157f7df0fc0a7c415b955a0b51d06d7` | 0 | retrieval examples passed; differential cases: 32805 |
| EXEC-09 | `role-wise-dsa-application-map.md` / 3 | `347b22296e76ab5a2366ceafad5c6d65c117afd9185ef4b1572df0e196e3613d` | 0 | DAG cases: 1024 ; bucket and meter checks passed |


### 7.2 Reproduction procedure

The following is a reproduction command for the local register audit. Run from the directory containing the seven authored Markdown files, not from an arbitrary untrusted download. Review the code before executing; do not run unknown code with secrets or production credentials available. The blocks are local teaching examples. This command is not a benchmark. Use ordinary Python (not `python -O`) so assertions remain enabled. The separate process isolation below is not a security sandbox.

```python
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import hashlib

files = [
    "README.md",
    "core-advanced-and-specialist-boundaries.md",
    "curriculum-map.md",
    "interview-pattern-taxonomy.md",
    "learning-sequence-and-prerequisite-map.md",
    "practice-bank-and-progress-tracker.md",
    "role-wise-dsa-application-map.md",
]
for name in files:
    content = Path(name).read_text(encoding="utf-8")
    blocks = re.findall(r"^```python\s*\n(.*?)^```\s*$", content, re.M | re.S)
    with tempfile.TemporaryDirectory() as directory:
        for index, block in enumerate(blocks, 1):
            filename = (
                "dsa_examples.py"
                if name == "interview-pattern-taxonomy.md" and index == 1
                else f"block{index}.py"
            )
            path = Path(directory) / filename
            path.write_text(block, encoding="utf-8")
            result = subprocess.run(
                [sys.executable, filename], cwd=directory,
                capture_output=True, text=True, timeout=30,
            )
            print(name, index, hashlib.sha256(block.encode()).hexdigest())
            print(result.returncode, result.stdout, result.stderr)
            result.check_returncode()
```

### 7.3 Interpreting the rerun and earlier reported checks

The current run reproduced the taxonomy's 236,869 assertions, the signed-subarray test output (5 known, 4,004 exhaustive, 200 randomized cases), and the role laboratories' 1,600 join, 32,805 retrieval and 1,024 DAG cases. The README printed the expected membership results and ran its embedded assertions. The sequence example returned the small topological ordering and exercised its embedded invalid-graph tests. The tracker metric example printed its synthetic pass message. Counts are not additive measures of unique problems or distinct assertions across all files. Earlier conversation reports of 14,641 README input pairs, 1,024 separate dependency validation graphs, 1,024 metric combinations and 9 invalid-record checks refer to earlier external test drivers not separately available in the mounted documents; this session does not claim to have reproduced those counts. No learner mastery, hidden assessment outcome, empirical ANN recall, benchmark throughput or hiring result was measured.

A future execution record must include: exact command, runtime/interpreter build, operating system and architecture, code and input hashes, seed where applicable, workload dimensions, output, exit status, test count definition, raw repeated timings if measured, and remaining failure modes. Preserve failures in the change log; do not replace them with fabricated successes. Re-run tests after modifying code or dependencies. Differential testing may share a defect with the oracle, so also use invariant checks and known examples. A test suite refutes incorrectness on tested cases but is not a general correctness proof.

## 8. Cross-document evidence and verification boundaries

The seven earlier authored files were re-opened in this session; this table routes each to the most relevant current source groups. The prior user-facing messages named research institutions and some web citations, but do not provide a complete, reproducible historical claim ledger. The present register records fresh retrievals and actual code reruns only, without inventing the missing historical records. Earlier reported counts are kept distinct from new observations.


| File | Current source routing | Current inspection / execution scope | Remaining gap |
| --- | --- | --- | --- |
| [README.md](README.md) | S1 S2 S4 S5 S6 S7 S9 S10 | Section headings and embedded membership code inspected; EXEC-01 | Full prerequisite diagnostic not administered; no independent proof audit of every technical definition. |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | S1 S3 S10 S11 S13–S25 | Scope and classification guidance inspected; no fenced Python | Classifications are roadmap design; specialist variant proofs and original gates pending. |
| [curriculum-map.md](curriculum-map.md) | S1–S25, module matrix in Section 5 | Inventory/map and ownership reviewed; no fenced Python | Referenced lesson bodies and actual project acceptance criteria not present. |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | S1–S12 S19–S26 S30–S36 S41 | All 46 family headings routed; EXEC-02/03 | Composite family variants beyond representative code are pending. |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | S1 S2 S10 S19 S26 S30 S31 | Pass order context and embedded dependency code; EXEC-04 | Auxiliary earlier graph-validation driver not recovered; pedagogical validity not proven by DAG. |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | S1 S9 S10 S18 S26 S27 S28 | Practice policy and two labs; EXEC-05/06 | 600 actual questions and holdout files absent; no learner records. |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | S15–S25 S29 S37–S41 | 15 role mappings and three Python labs; EXEC-07–09 | No real Faiss, database, Airflow, GPU or concurrent workload benchmark; employer-specific criteria unverified. |


## 9. Mandatory claim-verification workflow

1. Identify the exact lesson, assertion and its owner. Do not quote an index as a proof. Classify as mathematical fact, API behavior, implementation-specific behavior, empirical result, employer guidance or curriculum design.
2. Retrieve primary evidence and an independent second reference with the relevant passage. For original papers, record authors, publication venue, year and DOI/identifier; for textbooks, edition/chapter/section; for software, version/tag/commit and exact docs section. For source code, record an immutable revision and file/function; do not infer language-level guarantees from moving CPython main.
3. Write the input/output domain, algorithm variant, invariants and termination argument. Re-derive mathematical bounds, state unit-cost assumptions and separate preprocessing, output, stack, auxiliary and total memory. Compare expected, amortized and worst-case with the correct model. Validate counterexamples.
4. Extract or write minimal Python code. Use independent oracles, deterministic edge cases and seeded generated cases; log command, version and results. Test errors defined by the contract. Pin dependencies if required. For specialist models, distinguish exact correctness, probabilistic guarantees, quality metrics and empirical performance.
5. Check the original tree and roadmap. Do not replace named lesson content with a source index, impose a new prerequisite on core, or duplicate a downstream discipline. Mark design and example results as such.
6. Resolve conflicts explicitly. A difference in algorithm variant, cost model, key width, hardware, library version, graph representation, problem domain or definition may explain an apparent contradiction. If unresolved, record `PENDING` and block freeze of that claim. Correct only with a traceable revision and rerun.
7. Record a limited status and reviewer. For a verified technical claim, attach the inspected passages, derivation/test evidence where applicable, limitations and the decision. Include sources only in this register and problem-specific attribution where required; do not paste long copyrighted passages into lessons. Before approval ensure no essential claim is pending.
8. Revalidate moving sources when using them: new Python patch/minor release, library or format change, updated paper, employer role change, or change of benchmark workload. Preserve historical records and supersede rather than erase them.

### 9.1 Record templates (unfilled)

**Atomic claim record**

| Field | Value |
|---|---|
| Claim ID / revision / owner | — |
| Exact lesson path / heading / file hash | — |
| Claim and classification | — |
| Domain, algorithm variant, cost model | — |
| Primary reference / exact section / version / date | — |
| Independent secondary reference / exact section / version / date | — |
| Proof, derivation, counterexample | — |
| Code hash, environment, test record | — |
| Status, conflict, limitations | — |
| Reviewer, review date, next action | — |

**Source acquisition record**

| Source ID | Title, publisher, authors | Stable URL or DOI | Version / publication date | Access date | Inspected section | Type / evidence | License or access restriction | Limits |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — |

**Correction and re-review record**

| Change ID | Claim and affected paths | Previous assertion / issue | Cause | Revised assertion | Source and test evidence | Reviewer / date | Remaining blockers |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — |

**Employer evidence record (Module 36):** employer, official role title, requisition or guidance URL, role level, country, team, publication and access dates, quoted scope in own words, recruiter-confirmed tools/rounds, unknowns, expiry/recheck date. Do not infer hidden questions, acceptance rates, actual interview schedules or personal readiness from a general source. Public practice questions remain separate from proprietary questions and holdout tests.

## 10. Conflict register and open verification blockers

The following issues are either resolved at a limited documentation level or remain open. No instructional file was silently altered in this turn. Any material future correction belongs to the affected file and its own re-review.


| Issue | Evidence or distinction | Disposition / next action |
| --- | --- | --- |
| V-01 Python patch snapshots | 3.13 branch docs served different patch releases; runtime 3.13.5 | Do not call branch docs exact runtime source; pin tag for implementation-level assertions. |
| V-02 Insertion vs lookup | S6 documents linear insort despite logarithmic search | Keep separate; independent exact array operation proof pending. |
| V-03 Hashing vs worst case | Expected hash model differs from guaranteed worst-case | State bounded-key and distribution assumptions; check actual implementation before strong claims. |
| V-04 Heap and graph variants | Indexed priority queues and lazy heap duplicates have different space and log factors | Avoid transferring one textbook cost to another implementation; audit variant. |
| V-05 Ranges and integer signs | Negative values break ordinary monotone sum-window rule; Fenwick algebra matters | Counterexamples and operation-specific proof required; no general range-aggregate promise. |
| V-06 Approximate statistics | Bloom, CMS, HLL and DataSketches frequent-items are not interchangeable | Original S14 links failed direct retrieval; alternate records S37, full proof pending. |
| V-07 ANN evaluation | Exact-neighbor recall differs from relevance and generation quality | No real ANN benchmark run; retrieve metric documentation and measure held-out workloads. |
| V-08 Token bucket terminology | RFC2697 is a traffic marker, not application rate-limiter specification | Toy invariant verified in local example only; distributed/concurrent implementation pending. |
| V-09 Employer evidence | Original Amazon URL direct retrieval failed; official alternatives returned | Use S38 and actual recruiter-confirmed scope; no extrapolation to all roles. |
| V-10 Pedagogical cadence | Retrieval/distributed practice evidence does not establish precise intervals or 80-point gate | Keep policy explicitly DESIGN; adjust through real learner evidence. |
| V-11 Historical research and tests | Raw prior search logs and some auxiliary test drivers unavailable | Preserve original reported research status; rerun embedded examples only; do not invent historical sources. |
| V-12 Original lesson/project/template/assessment bodies | Only trees, aggregate roadmap and seven stage documents supplied | Acquire actual bodies; reconcile scope and stricter gates; verify each atomic claim and code. |
| V-13 Specialist proof depth | Some records are indexes, search excerpts and abstracts only | Acquire exact papers/sections and independent proof; execute representative and adversarial variants. |
| V-14 No production measurements | No real storage/retrieval/scheduling workload or quality benchmark executed | Use versioned implementations, workload, baseline and raw measurements in owning module. |
| V-15 Previous authoring decisions | Core roster, PT/R identifiers, graph passes, mastery thresholds are proposed | Retain consistent naming; user review and acceptance needed for freeze. |


## 11. Register review and handoff

Before approving a new instructional file:

- [ ] Exact source and independent corroboration for every applicable major claim are inspected and recorded.
- [ ] Source version, section and access date match the actual inspected evidence.
- [ ] All proofs, assumptions, complexity and numerical examples are checked; code is executed where applicable.
- [ ] No missing source, ambiguous variant or critical error remains hidden behind a general course link.
- [ ] Research citations live in the register, not instructional prose; practice problems have separate provenance and permission records.
- [ ] Proposed learning standards are distinguished from established technical facts and hiring requirements.
- [ ] Original path, ownership and classifications are preserved; actual stricter completion criteria are reconciled when available.
- [ ] Corrections and failed attempts are retained; re-review and test evidence is linked.
- [ ] Unselected electives and unresolved claims remain explicitly deferred or pending; no invented benchmark or learner result.

**Current decision:** reviewed working source register, not frozen. The original 25 groups and all 39 module mappings are preserved, 16 supplementary groups have been recorded, 46 taxonomy families are routed, and the included code examples from prior files were rerun. The claim-level ledger is representative rather than exhaustive; several source variants are only partially inspected. This file cannot certify all lesson-level claims without the actual lesson bodies and missing verification. The ninth document, [stage-completion-standard.md](stage-completion-standard.md), will define formal learner gates when authored; the existence of this register does not authorize stage completion. Do not interpret 8/9 authoring progress as mastery or unconditional curriculum approval.
