# Module 13 Projects — Custom Collection and Equality Contract

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Curriculum location:** `Projects/README.md`  
**Scheduled position:** 65/69 (category), 16/20 (module)  
**Baseline:** Python 3.13; local, synchronous, standard-library runtime  
**Project status:** Specification available; independent implementation, verification and acceptance pending.

## 1. Start here

This folder is the practical integration point for Module 13. It contains the project specification and this orientation document, not a completed implementation repository.

| Project | What you will build | Planning estimate |
|---|---|---|
| [01 — Custom Collection and Equality Contract](01-custom-collection-and-equality-contract.md) | A bounded, validated, tuple-backed `IdentifierBatch` collection with sequence behavior and coherent equality/hash contracts. | 10–16 hours, including implementation, tests, documentation and independent defense; allow more time for remediation. |

Read the specification before coding. Its §§3–5 define the authoritative project requirements, input and output contracts, invariants and errors; §§7–9 explain implementation and verification; §§12–13 define submission and acceptance. This README provides navigation and a working sequence, not a second or weaker contract. If you encounter an ambiguity, document it and resolve it against the specification and governing curriculum standards before changing requirements or tests.

### Why build this project?

An offline evaluation pipeline may select the same synthetic record several times in a specific order. A list can be changed by its owner, a set would discard repeats, and a tuple alone does not enforce a domain-specific validation policy. Design a small collection that takes a snapshot of its input, retains meaningful ordering and duplicates, interoperates with ordinary sequence consumers, and can safely serve as a value key in a local dictionary under its supported interface.

The transferable skill is deciding what behavior an object should promise, implementing only the relevant protocols, and proving those promises with independent tests. The project does not execute an AI model or implement a production inference cache. Such a cache would require additional identity dimensions, including model version and execution configuration.

## 2. Learning objectives and boundaries

After independently implementing and accepting the project, you should be able to:

- Translate a small application requirement into observable interfaces, invariants and explicit failure behavior.
- Construct a validated snapshot without publishing partially initialized state or retaining a caller-owned mutable list.
- Implement `Sequence[str]` behavior, including repeatable traversal, indexing, slicing, membership and inherited operations.
- Explain representation, exact-type equality, hashability, `NotImplemented`, copying and explicit sorting policies.
- Separate static type compatibility from runtime domain validation; independently verify both.
- Justify the cost of a custom collection against built-in alternatives, demonstrate a detected defect, and defend the design without AI assistance.

The required design is hashable and immutable by its normal supported interface. It is not a sandbox, a security boundary against arbitrary Python code, or a persistent/distributed key format. Do not add numeric overloads, custom descriptors, multiple inheritance, a metaclass, pickle hooks, background jobs, a service or a database merely to exercise every lesson. Optional memory measurement is a separate comparison, not a mandatory performance target.

## 3. Prerequisites and lesson navigation

Complete the admission diagnostics in specification §2 before starting. A generated lesson is not evidence of your mastery. If you cannot do a diagnostic independently, study the owning lesson and repeat a small exercise before attempting the project.

### Earlier curriculum

| Knowledge | Readiness check |
|---|---|
| Computer Fundamentals; M02 core language | Explain references, aliasing, immutable strings and tuple snapshots. |
| M04 functions; M05 collections | Count repeated items without discarding them; explain the cost. |
| M06 exceptions and resource management | Raise appropriate exceptions for invalid input and distinguish object lifetime from resource ownership. |
| M08 modules and environments; M09 tests | Create a local environment, run a test and investigate a failing assertion. |
| M10 object design and dataclasses | Explain why a frozen container of mutable values does not guarantee stable hashing. |
| M11 typing and interfaces | Annotate a `Sequence[str]` consumer and explain runtime validation separately. |
| M12 iterators and context managers | Demonstrate independent iterators and explain caller-owned cleanup. |

### Module 13 lessons

Read the lessons in the prerequisite-aware study order below. The file-generation order differed for some lessons; the paths and numbers are unchanged. In particular, study MRO before the detailed descriptor lookup lesson.

| Lesson | Role in this project |
|---|---|
| [13.01 — Construction](../SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md) | Validate before publishing state; distinguish construction and initialization. |
| [13.02 — Representation, equality and hashing](../SC01-Object-Construction-Representation-and-Comparison/02-dunder-methods-repr-str-eq-and-hash.md) | Define the value contract and dictionary-key behavior. |
| [13.03 — Rich comparison](../SC01-Object-Construction-Representation-and-Comparison/03-rich-comparison-and-total-ordering.md) | Choose explicit sorting keys rather than global object ordering. |
| [13.04 — Container protocols](../SC02-Container-Numeric-and-Callable-Protocols/04-container-protocols-getitem-len-iter-and-contains.md) | Implement indexing, slices, length, traversal and membership. |
| [13.05 — Numeric protocols](../SC02-Container-Numeric-and-Callable-Protocols/05-operator-overloading-and-numeric-protocols.md) | Explain why arithmetic is outside this domain. |
| [13.07 — Callable objects](../SC02-Container-Numeric-and-Callable-Protocols/07-callable-objects-with-call.md) | Understand explicit sorting policies; an ordinary key function suffices. |
| [13.08 — ABCs](../SC02-Container-Numeric-and-Callable-Protocols/08-abstract-base-classes-and-collections-abc.md) | Use `Sequence` and test its behavioral contract, not just membership. |
| [13.06 — Properties](../SC03-Properties-Descriptors-and-Attribute-Lookup/06-properties-and-computed-attributes.md) | Expose a read-only `ids` property; distinguish it from complete immutability. |
| [13.09 — MRO and cooperative inheritance](../SC04-Inheritance-MRO-and-Mixins/09-mro-super-and-cooperative-inheritance.md) | Explain ordinary inheritance and method resolution. |
| [13.10 — Mixins](../SC04-Inheritance-MRO-and-Mixins/10-mixins-and-multiple-inheritance-pitfalls.md) | Justify keeping inheritance simple; use existing Sequence methods. |
| [13.11 — Descriptors](../SC03-Properties-Descriptors-and-Attribute-Lookup/11-descriptors-and-attribute-lookup-order.md) | Reason about managed fields and lookup without implementing a custom descriptor. |
| [13.12 — Slots](../SC05-Memory-Layout-Copying-and-Object-Lifecycle/12-slots-and-memory-layout.md) | Optional measured comparison with equivalent object populations. |
| [13.13 — Copying and pickling](../SC05-Memory-Layout-Copying-and-Object-Lifecycle/13-copying-pickling-and-object-lifecycle-hooks.md) | Verify value-preserving copies; exclude persistence and unsafe deserialization. |
| [13.14 — Garbage collection](../SC05-Memory-Layout-Copying-and-Object-Lifecycle/14-python-object-model-and-garbage-collection.md) | Explain ownership, lifetime and explicit cleanup. |

The project principally assesses construction, container and equality/hash contracts, not a requirement to implement all 14 mechanisms. The other lessons contribute design judgment, safety and independent explanation.

## 4. Environment and workspace

Use a supported Python 3.13 patch release on a local computer and record the actual implementation, version and OS. Use a text editor, terminal and optional Git repository. Runtime dependencies are the Python standard library (`dataclasses`, `collections.abc`, `typing`, `copy`, `unittest`); `tracemalloc` is optional for a measured comparison. A compatible mypy or Pyright release is required for static verification and is a separate development dependency. Record the exact installed version. There is no requirement for cloud compute, GPU, API key, external data or paid service.

The curriculum folder should remain documentation-only:

```text
Projects/
├── 01-custom-collection-and-equality-contract.md
└── README.md
```

Create a separate user-owned working directory outside the curriculum source tree. The following is the proposed submission workspace from specification §6; you create the files yourself. The two READMEs have different purposes: this one orients you, and the workspace README explains how to run your actual implementation.

```text
custom-collection-workspace/
├── identifier_batch.py
├── demo.py
├── tests/
│   ├── test_contract.py
│   └── test_independent.py
├── typing_checks/
│   ├── positive.py
│   └── negative.py
├── pyproject.toml
├── README.md
├── architecture-and-decisions.md
├── learning-notes.md
└── evidence/
    ├── environment.txt
    ├── test-results.txt
    ├── typing-results.txt
    ├── defect-verification.md
    └── completion-evidence.md
```

Use your terminal to create and enter that workspace (choose a fresh directory; do not overwrite an existing project). The commands below are from its root, using the Python 3.13 interpreter selected for the project. Check the version before creating the environment.

```bash
python --version
python -m venv .venv
```

Activate it using the command for your shell:

```bash
# Linux/macOS (bash or zsh)
source .venv/bin/activate
```

```powershell
# Windows PowerShell, where permitted by local policy
.\.venv\Scripts\Activate.ps1
```

If activation is unavailable, use `.venv/bin/python` on Linux/macOS or `.venv\Scripts\python.exe` on Windows in place of `python` in the remaining commands. Do not weaken execution policy or request administrator rights. Check the selected interpreter again with `python --version`. The runtime suite needs no package installation. For the checker, follow the approved dependency workflow from Module 08 and use a reviewed compatible release; record the version rather than installing an arbitrary package suggested by generated code. If it is unavailable, runtime work may proceed, but static verification and project acceptance remain pending.

Record the actual workspace path (redact personal path components in shared evidence), interpreter details and dependency versions in `evidence/environment.txt`. Create a local `.gitignore` if using Git; exclude `.venv/`, `__pycache__/`, `.mypy_cache/` and disposable artifacts. Keep the intentional evidence files and reviewed source in the submission. None of these workspace files are new mandatory entries in the official curriculum tree.

## 5. Contract at a glance and synthetic fixtures

The input is an iterable of identifier strings and the output is a valid `IdentifierBatch` value or a documented exception. The chosen design uses a frozen dataclass with a single tuple-backed state and an explicit hash based on that tuple. Read specification §§3–5 before implementing. The collection owns its tuple snapshot, not the caller's iterable or resources. The following diagram is a design, not running software.

```text
Trusted synthetic iterable
          │
          ▼
Incremental validation → local temporary state → immutable tuple snapshot
                                                        │
                                                        ▼
                                                 IdentifierBatch
                                          ┌─────────────┼─────────────┐
                                          ▼             ▼             ▼
                                      Sequence       eq/hash       repr/str
                                          └─────────────┼─────────────┘
                                                        ▼
                                             Local caller and tests
```

| Rule | Design commitment |
|---|---|
| Input limit | 0–1,024 items, exact `str` elements of 1–64 Python characters (code points). Preserve whitespace, case and Unicode without normalization or coercion. |
| Source validation | Reject bare text, bytes, bytearray and noniterable sources; reject invalid element types, including `bool` and `str` subclasses. |
| Overflow | Fail on item 1,025 before validating that extra item, without requesting item 1,026. Propagate source iteration errors; do not truncate silently. |
| Sequence | Preserve order and duplicates, allow empty batches, use tuple index/slice semantics, return a fresh `IdentifierBatch` wrapper for every slice. |
| State | Read-only `ids`, no normal mutation or repeated explicit initialization. Do not consume the new source on reinitialization. |
| Equality and hash | Same concrete type and ordered tuple; unsupported direct equality returns `NotImplemented`; hash equals `hash(ids)` within the current process. |
| Representation and copying | `repr` includes the tuple representation for synthetic inputs, `str` shows count only, shallow/deep copy preserve type, value and hash (identity unspecified). |
| Ordering | No global rich ordering; sort with an explicit key. |

Use these fixed synthetic values to predict behavior before execution. They are expected results, not observed results for your implementation. All exact failure rules and additional cases are in specification §3.3 and §8.

| Input or action | Expected result |
|---|---|
| Construct from `['A', 'B', 'A']` | length 3; encounter order and both `A` occurrences preserved. |
| Index `-1`; index `3` | `'A'`; `IndexError`. |
| Slice `[1:]` | new `IdentifierBatch` with `('B', 'A')`. |
| `str` of the three-item batch | `IdentifierBatch[3]`. |
| Empty iterable | valid empty batch, false in a Boolean context. |
| `[' a ', 'é', 'e\u0301']` | three exact strings, no trimming or normalization. |
| Bare `'AB'` or `[True]` | `TypeError`. |
| `['']` or `['A' * 65]` | `ValueError`. |
| Exactly 1,024 valid identifiers / 1,025th item | accepted / `ValueError`, no 1,026th request. |
| Mutate source list after construction | stored tuple and hash stay unchanged. |
| Compare two separately constructed equal batches | equal hashes; equal-key dictionary lookup succeeds. |
| Direct repeated `__init__` on a valid batch | `RuntimeError`; original key remains valid. |

No fixture downloads are needed. Do not substitute real dataset identifiers or logs, even if the code will run locally.

## 6. Recommended implementation workflow

Use the seven milestones in specification §7; each is a checkpoint, not a claim that work is already complete.

| Milestone | Action | Evidence to record before proceeding |
|---|---|---|
| 0 — Specify | Draw object references, decide invariants and failure rules, compare tuple/list/set. | One-page design note and predicted boundary results. |
| 1 — Construct | Write validation and snapshot construction yourself, including reentry guard and read-only state. | Empty, invalid, source-mutation and bounded-consumption checks. |
| 2 — Sequence | Run the smaller guided Sequence example; independently build the required interface. | Index/slice/iteration/membership results and inherited methods. |
| 3 — Value contract | Implement equality and tuple hash, test different order and duplicates. | Sentinel, equivalence, key lookup and mutation rejection. |
| 4 — Copy/presentation | Verify copy behavior and exact representation; do not impose copy identity. | Copy, escaping and count-only output results. |
| 5 — Consumer | Implement main-guarded `demo.py`, a typed consumer, local dictionary and key-based sort. | Actual demo output and predicted results. |
| 6 — Verify/refactor | Complete independent tests, checker fixtures, review and one defect/restoration exercise. | Baseline, failing test, restored suite, ADR and independent defense. |

The guided example and starter tests in the specification are teaching material. The complete domain class, demonstration and independent tests are your own implementation tasks. A design choice that adds no benefit should be rejected and documented rather than implemented for pattern count.

## 7. Running and verifying your implementation

These commands assume you have created the named source and test files and are in the workspace root. Do not count an empty discovered suite or an import failure as a successful behavioral check. `unittest` can report success when no tests are discovered; inspect the discovered test count.

1. Copy the guided tests from specification §8.3 into `tests/test_contract.py`, keeping their expected values intact. Run the guided suite first. It has ten test methods; each may contain additional assertions or subtests.

```bash
python -m unittest discover -s tests -p 'test_contract.py' -v
```

2. Independently implement the tests in §8.4, including bounded iteration, tuple slice oracles, equality and key behavior, errors and state preservation. Then run all tests and the demonstration:

```bash
python -m unittest discover -s tests -p 'test_*.py' -v
python demo.py
```

3. For static verification, copy the positive and negative fixtures and configure the checker as in §9. For mypy, use the following from the workspace root:

```bash
python -m mypy --version
python -m mypy identifier_batch.py demo.py typing_checks/positive.py
python -m mypy identifier_batch.py typing_checks/negative.py
```

The positive command should succeed; the negative command should reject the three intentional misuse locations (incompatible elements, incompatible assignment from a slice and unsupported index type). Inspect actual locations and reasons, not a particular diagnostic wording or exact message count. Do not execute the negative file as a demonstration. If using Pyright instead, configure strict checking targeting Python 3.13 as in §9 and document the equivalent separate commands. The runtime unit tests intentionally exercise invalid inputs; do not remove them to make a positive checker run pass.

4. In a disposable copy or local branch, introduce at least one intentional contract defect as required by COL-21. Run the original test expectations, identify a relevant behavioral failure, restore the correct code and rerun the whole suite. Record the changed lines, test name, failure and restored result. A syntax error or modified/deleted test is not adequate evidence.

5. Record the actual test counts, commands, exit statuses, expected/observed outputs and unresolved failures. Use fixed outputs and built-in tuple behavior as independent oracles. In the bounded exercise described in §8.4 there are 31 tuples, 180 slices per tuple (5,580 comparisons), and 961 pairwise equality cases. These are planned case counts, not completed checks or proofs over all inputs.

## 8. Acceptance checklist and evidence map

All 22 IDs are mandatory for the selected design; the detailed acceptance conditions in specification §8 remain authoritative. COL-01–09 originate from the category roadmap. COL-10–22 are project-specific elaborations. Each row is pending until supported by evidence from your own implementation.

| Acceptance ID | Check to perform | Where to start / evidence |
|---|---|---|
| COL-01 | Preserve order and duplicates. | Guided order test. |
| COL-02 | Negative and out-of-range indexes. | Guided index errors. |
| COL-03 | New batch slices with tuple semantics. | Guided slice test + independent oracle. |
| COL-04 | Source mutation leaves value unchanged. | Snapshot test and hash comparison. |
| COL-05 | Equality laws, equal hashes and stable hash. | Guided equivalence + independent triples. |
| COL-06 | Unequal order/duplicates, unsupported equality sentinel. | Guided unequal/sentinel + independent cases. |
| COL-07 | Repeatable traversal and empty truth value. | Guided independent iterator/empty test. |
| COL-08 | Reject mutation and invalid identifiers without corrupting state. | Guided invalid/mutation tests + boundary tests. |
| COL-09 | Equal-key dictionary lookup and set deduplication. | Guided snapshot/equivalence tests. |
| COL-10 | Sequence ABC and count/index/reversed behavior. | Guided and independent interface tests. |
| COL-11 | Invalid outer sources, element type/length errors. | Guided invalid cases + complete §3.3 checks. |
| COL-12 | Empty, maximum and bounded overflow. | Independent counting generator with fail-safe. |
| COL-13 | Propagate source exception; caller owns cleanup. | Independent raising generator; explicit cleanup. |
| COL-14 | Exact safe representation and count-only string. | Independent output tests with escaped synthetic strings. |
| COL-15 | Copy/deepcopy preserve type, value and hash. | Guided copy + independent aliasing checks. |
| COL-16 | Integer-like indexing, invalid index and zero slice step. | Independent index/slice exceptions. |
| COL-17 | Reject field/new-attribute mutation, deletion and reentry before consuming input. | Guided reentry + independent state/consumption tests. |
| COL-18 | No global ordering; explicit key sort works. | Independent comparison tests + demo. |
| COL-19 | Generated bounded oracle for equality and slicing. | Independent 31-tuple domain; record actual counts. |
| COL-20 | Generic consumer and static interface checks. | Demo plus separate positive/negative checker output. |
| COL-21 | Detect and restore deliberate defect. | `evidence/defect-verification.md`. |
| COL-22 | Reproducible documentation, review and defense. | ADR, learning notes and completion evidence. |

A passing guided suite alone does not satisfy every row. Write independent tests for uncovered requirements. The proposed local rubric in specification §13 uses a threshold of 80/100 **and** requires all COL-01–22, no unresolved critical correctness/safety defect and sufficient independent defense. Apply stricter approved curriculum requirements where available. A missing checker run blocks COL-20 and project acceptance; do not replace it with a successful runtime test. Optional benchmarks cannot compensate for missing acceptance evidence.

## 9. Safety, resource management and known limitations

- Use only small, synthetic inputs and trusted local Python iterables. Do not evaluate `repr`, load untrusted pickle data, download code from inputs or write real identifiers to evidence. The count-only string representation is not an access-control mechanism.
- Test bounded consumption using a fail-safe counting iterator, not an unguarded infinite generator. Reject invalid inputs explicitly, not with assertions that disappear under optimization.
- Do not acquire files, sockets or other resources in the collection. Close generators or resources you own explicitly; neither a failed constructor nor garbage collection guarantees cleanup of caller-owned resources.
- Do not change system settings, use administrator access, or access external systems. Keep private paths, credentials and personal data out of commits, screenshots and logs.
- Treat immutability as a supported-interface contract, not protection against low-level mutation by arbitrary code. Do not persist Python hash values as durable identities. A hash collision is allowed.
- State cost assumptions in your ADR. Tuple indexing, traversal, copying and string comparison have different costs; do not claim an optimization is faster or smaller without relevant measurements. A slots experiment is optional, compares equivalent workloads and must state interpreter/version, inputs, measurement method and limitations.
- Core scope is single-process, synchronous, in-memory Python. Thread safety, persistence, cross-interpreter compatibility, production security and performance SLAs are not certified by this exercise.

## 10. Submission and independent mastery

| Deliverable | Completion requirement |
|---|---|
| `identifier_batch.py`, `demo.py` | Your independently implemented collection and deterministic consumer. |
| `tests/test_contract.py`, `tests/test_independent.py` | Guided and independently designed tests with original expectations preserved. |
| `typing_checks/positive.py`, `typing_checks/negative.py`, `pyproject.toml` | Recorded static target and separate positive/negative checks. |
| Workspace `README.md` | Actual run/test steps, requirements, accepted contract, limitations and evidence location. |
| `architecture-and-decisions.md` | ADR: choices, alternatives, equality/hash, slicing, copy policy, complexity and verification. |
| `learning-notes.md` | Predictions, failures, repairs, reasoning and assistance received. |
| `evidence/environment.txt`, `test-results.txt`, `typing-results.txt` | Actual environment and reproducible commands/results. |
| `evidence/defect-verification.md`, `completion-evidence.md` | Original failing test, restored suite, COL evidence, independent defense and remaining gaps. |

Use the approved shared project README, ADR, code-review, test-plan, security and completion-evidence standards when available. Do not claim they have been satisfied without the actual documents and evidence. The specification provides local evidence fields if the shared templates have not yet been supplied; those fields do not override official policy.

In `completion-evidence.md`, create one row for every COL ID: source/test location, expected outcome, actual outcome, command/evidence path, status and residual risk. Include the source revision or hash, actual environment, any checker settings, and enough synthetic inputs to reproduce the result. Keep the files in your workspace's `evidence/` directory rather than modifying the curriculum documents.

Close the solution before completing the seven independent defense tasks in specification §13. Draw the object graph, trace the special methods, defend equality and hash stability, distinguish copying from slicing and freezing from security, reason about an unhashable mutable variant, and write a fresh test and defect demonstration. Explain why the small tuple-backed design is sufficient.

AI assistance is permitted only as a reviewed aid, not a substitute for your own design, implementation and independent defense. Record prompts/tasks, changes, relevant diffs, tests and your explanation of correctness. Never accept a change that removes tests, suppresses legitimate diagnostics, hard-codes expected results or exposes private data. If you cannot explain and modify the implementation independently, return to the appropriate lesson.

## 11. Completion and downstream handoff

Current project state: documentation is available, but learner implementation, actual checker/test evidence, independent defense and acceptance must be supplied. Do not mark the project complete merely because you have read this file or because reviewer feasibility evidence exists. Resolve governance and freeze requirements separately; file-generation progress is not a mastery score.

After satisfying the project gate in specification §13, use the module-level `completion-gate.md` when available to demonstrate the wider Module 13 competencies, including concepts not directly implemented here. The module-level README, practice questions and roadmap are separate curriculum documents. They are not replaced by this project guide.

Transfer the reasoning to `06-reusable-python-validation-library/`, `09-plugin-based-task-execution-engine/`, and DSA sequence, heap and tree interfaces. Each downstream project has separate requirements; this project does not complete them. Prefer standard collections unless a custom domain contract solves a real problem.
