# Module 13 — Completion Gate: Advanced Python Data Model and Object Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**File:** `completion-gate.md` — module root  
**Scheduled position:** 67/69 category; 18/20 module  
**Learning baseline:** Python 3.13, supported patch release; record the actual interpreter and build.  
**Status:** Proposed module-specific competency gate; approved shared/stage requirements take precedence. No learner result has been recorded.

## 1. Purpose and completion standard

This gate establishes whether you can independently design, implement, explain, test, debug and maintain objects that cooperate with the Python data model. It is not a reading checklist, a new theory lesson, an interview-only quiz, a replacement project specification, or a certification of advanced runtime engineering. It applies to the entire module, including techniques not needed in the integrated project.

Start at the [module README](README.md), complete the lessons in the recommended study sequence, build the [custom collection project](Projects/01-custom-collection-and-equality-contract.md) using its [project orientation](Projects/README.md), and attempt the [practice questions](practice-questions.md). The [module roadmap](roadmap-Advanced-Python-Data-Model-and-Object-Design.md) will give the study plan. At this document's generation point the practice bank and module roadmap are scheduled, not yet generated in this sequence. Obtain them before final sign-off.

**Module exit condition:** pass container and equality tests, defend object-design choices independently, and distinguish implementation-specific observations from portable guarantees. Demonstrate the remaining applicable module capabilities too; a correct collection alone does not demonstrate all of them.

| Outcome | Observable capability |
|---|---|
| Valid objects | Trace allocation/initialization, establish invariants and reject invalid state before publication. |
| Value and protocol contracts | Choose meaningful representation, equality, hash, ordering, indexing, iteration, membership, numeric and callable behavior; test laws and failure paths. |
| Interface design | Choose ordinary functions, composition, ABCs or protocols appropriately; maintain compatible static and runtime contracts. |
| Managed state and inheritance | Trace properties, descriptors and C3 MRO; maintain independent state and cooperative forwarding; reject unsuitable multiple inheritance. |
| Object and resource lifetime | Reason about slots, aliasing, copies, reconstruction, weak references, reachability, GC and explicit resource release. |
| Engineering judgment | Explain operation cost, measure where required, preserve test integrity, refactor safely, protect inputs and record reproducible evidence. |

### 1.1 Three distinct decisions

| Decision | Meaning | What it does not mean |
|---|---|---|
| Document review/freeze | Curriculum author/reviewer approves the teaching artifact under required governance. | The learner passed anything. |
| Project acceptance | Your independently implemented IdentifierBatch satisfies every project condition. | Every M13 competency has been demonstrated. |
| Module completion | All required competency, project, safety, independence, evidence and policy requirements are satisfied. | Completion of the stage, discipline, DSA or AI engineering qualification. |

Keep these decisions separate. Reviewer tests attached to authored lessons are instructional feasibility evidence, not evidence of your implementation. Do not mark any learner requirement passed merely because a report exists.

## 2. Admission and assessment conditions

### 2.1 Admission record

Use the full admission diagnostics in README §3, including the Computer Fundamentals memory/process distinction, M02 object semantics, M04 function contracts, M05 collections and complexity, M06 exceptions and cleanup, M08 environments/imports, M09 unit testing/debugging, M10 class design, M11 typing and M12 lazy execution and resource scopes. Mark each diagnostic verified only after producing your own result. The earlier M14 copy/weak-reference exposure is useful but not an additional compulsory prerequisite; the local concepts are taught here. Revisit the smallest owning lesson when a gap is discovered.

Use the study order **01 → 02 → 03 → 04 → 05 → 07 → 08 → 06 → 09 → 10 → 11 → 12 → 13 → 14 → project → independent assessment → gate**. In particular, descriptor sign-off depends on MRO and mixin reasoning. Document-generation order is not learning order.

### 2.2 Assessment phases

| Phase | Conditions | Evidence |
|---|---|---|
| Admission | No AI or prepared solution; predict, then run a small diagnostic. | Own prediction, result, gap/remediation record. |
| Study and guided labs | Follow lesson instructions; resources allowed; record help. | Code, outputs, explanation and modified example. |
| Independent implementation | No AI-generated implementation or copied solution during the first attempt; official documentation for APIs is allowed, record consultations. | Original source, independent test plan and execution. |
| Reasoning and tracing | First pass closed notes, no AI, no execution. Then run experiments separately. | Dated predictions, actual results, corrected explanations. |
| Debugging and defense | New input or defect selected after initial implementation; no AI during the defense. | Trace, diagnostic hypothesis, test, diff, restored results and explanation. |
| Review | AI may critique after attempt; verify every accepted change personally. | Assistance log, review findings and independent retest. |

Work in a disposable local workspace, using synthetic identifiers and bounded workloads. There is no requirement for cloud compute, GPU, paid service or external records. You may split sessions, use accessible tools and allow extra time; do not reduce correctness or independence criteria. Record the actual date, duration and conditions. A self-assessment must be marked as such; do not invent reviewer signatures or claim independent reviewer verification without a reviewer.

## 3. Mandatory gate register and decision rules

Use the following local IDs to index the existing requirements. They do not replace any of the project COL IDs or the lesson's own mastery criteria. Every row is mandatory unless expressly conditional; use stricter approved stage requirements when available.

| ID | Required evidence | Pass condition | Initial state |
|---|---|---|---|
| M13-A | Admission diagnostics and dependency record | All required prerequisites demonstrated | Pending |
| M13-L | 14 lesson mastery records, each with its original criteria | All applicable required lesson checks satisfied | Pending |
| M13-K | Independent reasoning and practice assessment | Correct fresh explanations and no unresolved critical misconceptions | Pending |
| M13-I | Independent programming and debugging tasks (§5) | All applicable test oracles and defense tasks satisfied | Pending |
| M13-P | Project acceptance §6 | All COL-01–22, rubric and deliverables satisfied | Pending |
| M13-T | Static and runtime verification §7 | Actual positive/negative checker results and runtime boundary tests | Pending |
| M13-R | Design review, refactor and defect detection §8 | Behavior preserved; unchanged tests catch defect; complete rerun | Pending |
| M13-S | Security and resource safety §9 | No unresolved critical unsafe path, leak or unbounded consumption | Pending |
| M13-E | Reproducible evidence and limitations §10 | Complete attributable actual evidence, including required measurements | Pending |
| M13-D | Independent defense §11 | Explain, trace, modify and debug a fresh variation | Pending |
| M13-G | Governance, required approved documents and progression §13 | Applicable approved standards and prerequisite/approval records verified | Blocked/unverified |

### 3.1 Status vocabulary and decision procedure

- **Pass:** actual evidence meets the stated criterion, tied to the relevant source revision. An expected result is not evidence.
- **Fail:** an executed check or reviewed behavior violates a requirement. Record the failure and stop acceptance.
- **Pending:** required work is not yet attempted or complete.
- **Blocked/unverified:** evidence, prerequisite, tool or approval is unavailable, or cannot be checked. This is not a pass.
- **Not applicable:** only for genuinely conditional or optional requirements; record the reason and governing rule. No core gate or COL criterion can be waived this way.

For each criterion record its status and evidence. First reject any unresolved critical failure (including weakened tests, unsafe deserialization or invalid key behavior). If a required check is failed, outcome is **Not passed — remediate**. If no failed check exists but any required evidence or approval is pending, blocked, or improperly marked not applicable, outcome is **Not passed — incomplete/blocked**. A pass requires all mandatory rows and their subcriteria passed, no outstanding critical issue, and approved policy satisfied. Treat invalid/unrecognized statuses and contradictory evidence as incomplete until clarified. Optional evidence cannot compensate for a failed core requirement.

The project rubric remains the existing proposed 80/100 threshold **plus** all project requirements, not a module score. Do not average lesson percentages, test counts, time spent or self-rated confidence. No additional module-wide numerical threshold is imposed here. Lesson-local thresholds remain in their owning files.

## 4. Lesson-by-lesson competency evidence

Use each linked lesson's existing mastery section as the authoritative local assessment detail. Submit all required local mastery evidence: 13.01 has C01–C08 (8 rows), 13.02 has nine named criteria, and 13.03–13.14 each have G1–G7 (84 rows). This is 101 local criteria in total, not 101 guaranteed tests. The table below describes the minimum independent competency review; it neither waives a lesson exercise/mini-application nor makes an explicitly optional activity mandatory. If a lesson's required mini-application or checker evidence is outstanding, record that gap. For each row link the underlying local mastery records, assessment answers, independent code and tests, and any required measurements.

| Lesson | Independent proof to present | Critical error to detect | Targeted revision |
|---|---|---|---|
| [13.01](SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md) | Trace normal class call, unrelated return from `__new__`, immutable subclass and failing initializer; build a validated construction variant and justify ordinary factory alternative. | Returning non-None from initializer; reinitialization or published invalid state. | Construction order and invariants; M10.02/07. |
| [13.02](SC01-Object-Construction-Representation-and-Comparison/02-dunder-methods-repr-str-eq-and-hash.md) | Provide safe repr/str examples, equal-key dictionary lookup, unequal values, raw unsupported comparison, stable hash and mutation policy. | Identity hash paired with value equality; sensitive repr; unsupported operand mishandling. | Equality/hash and representation contracts. |
| [13.03](SC01-Object-Construction-Representation-and-Comparison/03-rich-comparison-and-total-ordering.md) | Trace six comparisons and reflected dispatch; test reflexivity, antisymmetry/transitivity/totality as applicable; justify a sort key instead of arbitrary order. | Inconsistent comparison, wrong reflection or treating a partial order as total. | Ordering laws and `total_ordering` limitations. |
| [13.04](SC02-Container-Numeric-and-Callable-Protocols/04-container-protocols-getitem-len-iter-and-contains.md) | Implement a bounded sequence variation; compare valid/invalid index and slice behavior with a tuple, two interleaved iterators, truth and membership. Contrast mapping errors. | Lost duplicates, shared iterator cursor, wrong exception or membership fallback. | Container protocols; M12.01. |
| [13.05](SC02-Container-Numeric-and-Callable-Protocols/05-operator-overloading-and-numeric-protocols.md) | Implement a small unit-aware numeric variation, test compatible/unsupported operands, both reflected orders, conversion and aliasing after in-place operation. | Silent unit mixing or mutation that violates value semantics. | Numeric/reflected dispatch and mutation policy. |
| [13.07](SC02-Container-Numeric-and-Callable-Protocols/07-callable-objects-with-call.md) | Implement a configurable callable and stateful variant; compare with function/closure, verify independent instances, invalid arguments and consumer contract. | Shared call state, incorrect boundary or side effect before validation. | Call protocol, callable contracts; M11.10. |
| [13.08](SC02-Container-Numeric-and-Callable-Protocols/08-abstract-base-classes-and-collections-abc.md) | Implement a concrete collection ABC or parser variant; show incomplete ABC rejected and virtual membership not proving behavior; compare inherited traversal costs with direct traversal. | ABC registration treated as implementation or efficient by default. | ABC contracts and collection mixins. |
| [13.06](SC03-Properties-Descriptors-and-Attribute-Lookup/06-properties-and-computed-attributes.md) | Build a validated managed attribute pair, computed value and deletion policy; show failed updates preserve state; demonstrate stale-cache case and repair. | Recursive setter, partial invalid update or stale cached result. | Properties and cache invalidation. |
| [13.09](SC04-Inheritance-MRO-and-Mixins/09-mro-super-and-cooperative-inheritance.md) | Calculate C3 for a new diamond and inconsistent hierarchy before execution; verify `__mro__`; trace explicit and zero-arg `super()` and once-only forwarding. | Lexical-parent assumption, dropped keyword or duplicate initialization. | C3 merge and cooperative contracts. |
| [13.10](SC04-Inheritance-MRO-and-Mixins/10-mixins-and-multiple-inheritance-pitfalls.md) | Demonstrate host dependency, collision and shared-state failure; refactor an order-sensitive chain to explicit composition with unchanged behavior tests. | Hidden host dependency or changed policy ordering. | Mixin responsibilities and composition. |
| [13.11](SC03-Properties-Descriptors-and-Attribute-Lookup/11-descriptors-and-attribute-lookup-order.md) | Trace first class match, data/non-data precedence, class versus instance and super lookup, hooks and fallback; implement a new managed field with isolation/deletion tests. | Descriptor state shared by hosts or wrong MRO precedence. | Descriptor protocol; finish 13.09–10 before sign-off. |
| [13.12](SC05-Memory-Layout-Copying-and-Object-Lifecycle/12-slots-and-memory-layout.md) | Compare equivalent plain/slotted models, inherited dictionary and weakrefs, frozen limitations and layout conflict; reproduce the required bounded memory experiment. | Slots assumed immutable/security barrier or memory claims from shallow size alone. | Slot storage and controlled measurement. |
| [13.13](SC05-Memory-Layout-Copying-and-Object-Lifecycle/13-copying-pickling-and-object-lifecycle-hooks.md) | Draw shallow/deep graphs; test repeated aliases, cycles and memo registration; implement versioned state restoration with validation using self-generated trusted payload only. | Broken graph sharing, unsafe pickle or invalid restored state. | Copy policies, memoization and restoration. |
| [13.14](SC05-Memory-Layout-Copying-and-Object-Lifecycle/14-python-object-model-and-garbage-collection.md) | Demonstrate rooted/isolated cycles, weak observer expiration, CPython-relative observations, explicit normal/exceptional cleanup and bounded retained-allocation experiment. | Assuming `del` closes resources, strong-reference capture or universal GC timing. | Reachability, GC, weakrefs and resource ownership. |

### 4.1 Evidence ledger for each lesson

Copy this blank row pattern once for each of the 101 local criteria, preserving the owning lesson's definitions. Do not use a generic G3 meaning across lessons: G3 differs by file. Where a lesson asks for a local numerical knowledge target, satisfy it and resolve critical misconceptions. If a checker or measurement is required by that lesson, attach actual evidence; if explicitly optional, record a reason when omitted. A later exercise may supply evidence for an earlier requirement only when it tests the same contract independently and the mapping is written.

| Lesson | Local gate | Required criterion (from lesson) | Artifact / test / result | Actual status | Gap and retest |
|---|---|---|---|---|---|
| 13.__ | Owning criterion ID or name | To be transcribed | Not yet supplied | Pending | — |

The learner must supply the full ledger, not just this blank template. Count distinct lesson/gate pairs; duplicates do not replace missing rows. Keep lesson-specific mini-application acceptance IDs namespaced by lesson so identical short IDs cannot be confused.

### 4.2 Required prior competency transfer

M10–12 are not re-certified here. Demonstrate their relevant use: define a class responsibility and invariant, justify dataclass versus manual class, distinguish annotations from actual validation, use a typed interface with a compatible implementation, trace iterable versus iterator and generator suspension/closure, explain a closure/wrapper and the distinction between preserved metadata, static signature and runtime argument binding, and use deterministic context management including an exception path. Show a simple partial-acquisition cleanup example from M12 when asked. If unable, reopen the owning lesson and repeat its local diagnostic. No need to force decorators, generators or resource acquisition into IdentifierBatch when they would be unnecessary.

## 5. Independent assessment — application, prediction and repair

### 5.1 Knowledge and tracing

Attempt the linked practice bank before consulting explanations. For each topic below provide a predicted trace or answer, then a small experiment that could falsify it. Keep the original predictions even when wrong. The following prompts are assessment questions, not solved examples.

1. A class returns a string from `__new__`. When does its initializer execute? Contrast with an instance returned by a base constructor.
2. Two separately constructed equal keys are used in a dictionary. What laws must hold? What does a collision prove or not prove? How does returning `NotImplemented` affect dispatch?
3. Give one situation where total ordering would be an artificial API. Predict the result of a mixed-type ordering and a sort using an explicit key.
4. Trace an empty sequence and a nonempty one with two iterators. Predict an invalid key in a mapping versus an invalid index in a sequence.
5. Trace reflected multiplication and an in-place operation with two aliases. Which state changes, if any?
6. Compare a function, a closure and a callable instance. What can a static checker verify, and what requires a runtime test?
7. Why can a registered virtual subclass still violate a collection contract? When is inheriting `Sequence` a poor cost decision?
8. Predict the result of an invalid setter update and a repeated read of a cached computed attribute after mutation.
9. For a fresh diamond, compute C3 by hand; trace which method receives a forwarded keyword. Construct an inconsistent hierarchy on paper and explain the rejection.
10. For a mixin collision, explain which policy wins and design a composition alternative without changing intended behavior.
11. Predict a lookup when a subclass's ordinary class entry hides an inherited descriptor. Contrast instance lookup, class lookup and special-method dispatch.
12. Explain dictionary and weakref inheritance in slotted classes and why measured bytes are specific to a workload/build.
13. Draw the copied graph when two references share a child and the child refers to its parent. Explain why memo registration timing matters and how restoration differs from construction.
14. Draw a cycle reachable from a history list. What changes after removing its last strong root? Distinguish a weak reference observation from explicit resource closure and a whole-process memory result.

Pass when every prompt is answered accurately on a fresh attempt, with an appropriate counterexample or trace, and no critical misunderstanding remains. A corrected answer after seeing the result is useful learning evidence, not proof of the initial prediction; retest with changed inputs. The practice bank may add further required exercises; do not count these prompts as a substitute for it.

### 5.2 Practical independent task set

Complete the following fresh small tasks without a generated solution. They consolidate the lesson evidence rather than requiring a second large project. Existing independent work may satisfy a task when it meets all listed checks and you can implement a fresh variation during defense. Use standard-library `unittest` or the project's approved local tooling, normal mode, and explicit exceptions for boundary validation. Plan the oracle before writing implementation. Each task requires source, tests, expected/actual outcomes and a brief design decision. These prompts intentionally omit implementation and solutions.

| ID | Task and constraints | Independent observable acceptance |
|---|---|---|
| I-01 | Design an immutable `SampleKey` from a nonempty exact string of 1–16 code points and exact integer revision 0–9; exclude bool, do not coerce. Define equal keys by same concrete type and ordered field values. Use safe representation containing no payload. | A duplicate key retrieves the same dict value; changing revision differs; hash stable after rejected normal mutation; invalid strings/revisions rejected, unsupported raw equality returns `NotImplemented`. Explain construction choices. |
| I-02 | Design a bounded sequence of at most 16 exact integers in 0–100 with input isolation, duplicate preservation, repeatable iteration and tuple-returning slices (this task only, not the project). | Empty, 16 and 17 items; source mutation does not alter result; `[-1]`, `[::2]`, reversed slice, out-of-range and zero step; independent iterator progress. Compare to tuple and test an unsupported index. |
| I-03 | Design a nonnegative immutable count of requests (0–100), supporting same-unit addition and multiplication by exact nonnegative integers with result cap 100. Return `NotImplemented` for unsupported operands; decide and document overflow errors. Also design a callable acceptance policy taking exact integer score 0–100 and threshold 0–100. | Both scalar operand orders, overflow and bool misuse; original value unchanged; threshold boundary and invalid input; two independent configured callables; explain when a plain function is better. |
| I-04 | Create a bounded two-field interval with inclusive integer bounds 0–10, lower ≤ upper; use managed attributes or descriptor and an atomic pair-update method. Provide read-only derived width (upper minus lower). | Equal bounds, normal pair update, invalid order and bool input; rejected changes leave both bounds unchanged; independent instances; no recursive access; getter cannot silently mutate state. Show whether a descriptor adds value. |
| I-05 | Build a toy cooperative diamond whose successful configuration visits each participant once, with distinct required keywords and a terminal that rejects leftovers. Add two order-sensitive formatting policies and an equivalent composition for a chosen order. | Calculate MRO before execution; compare actual order; missing/extra args rejected; terminal called once (instrument actual calls); demonstrate different valid order and same chosen-order output after refactor; exception not swallowed. |
| I-06 | Create two small nodes sharing a mutable list and forming a cycle; specify and implement the chosen copy policy. Design a versioned data-only snapshot of an independent score record (0–100), validate full state before restoration. | Copied graph preserves specified aliases/cycles without sharing mutable state unintentionally; invalid version/score rejected without corrupting prior valid state. Only local trusted pickle demonstration if used; no external pickle payload. |
| I-07 | Design a non-owning registry or observer for up to 8 synthetic records; implement a context-managed local buffer owner with bounded writes (16 bytes). Demonstrate explicit closure even when its wrapper remains reachable. | Live and expired observer; duplicate/capacity handling; strong ownership explained; normal and exceptional closure; write beyond cap rejected and previous data preserved; repeated close follows documented policy. Run bounded memory evidence as specified by lessons 13.12/14. |

Do not copy a task's limits into the project: IdentifierBatch uses its own specification. For each task test at least normal, boundary, invalid and state-preservation behavior where applicable; do not count mere execution or type-checker success. Record exact exception contracts before implementation (unless prescribed above). If a task could be solved in several ways, justify the smallest suitable design and test observable behavior rather than private representation. Use a new test variant during defense (e.g. reverse slice, alternate base order or a new graph topology) with no solution assistance.

## 6. Integrated project acceptance — IdentifierBatch

Use the exact [project specification](Projects/01-custom-collection-and-equality-contract.md) §§3–13 and [README](Projects/README.md). Milestones 0–6 and the workspace deliverables remain unchanged. The class is a hashable frozen value backed by a tuple of ordered, validated identifiers; 0–1,024 items; exact str of 1–64 code points; no implicit normalization; slices return a new collection; same concrete type equality; no global ordering; stable in-process hash; explicit reinitialization guard. Do not change the requirements to pass a test. Project status must be assessed on your own source, not on the author's reviewer implementation.

### 6.1 Required acceptance IDs

The following is the existing project acceptance matrix. Use the owning specification for detailed exception behavior and exact fixtures. Add an evidence row for every ID; overlapping tests can support multiple IDs, but every requirement must have an independently justified oracle.

| ID | Input / condition | Required observable behavior | Status |
|---|---|---|---|
| COL-01 | `['A', 'B', 'A']` | length 3, list representation matches exactly, count of A = 2. | Pending |
| COL-02 | index -1 / index 3 | `'A'` / `IndexError`; also reject -4. | Pending |
| COL-03 | slice `[1:]` | new batch with `('B', 'A')`; full/empty/stepped slices and reversed slice obey tuple semantics. | Pending |
| COL-04 | mutate original list after construction | unchanged tuple, length, equality and hash. | Pending |
| COL-05 | separate batches with equal contents | reflexive, symmetric, transitive equality, equal hashes, stable hash. | Pending |
| COL-06 | different order / unrelated built-in / missing duplicate | unequal; direct unsupported `__eq__` yields `NotImplemented`. | Pending |
| COL-07 | repeat iteration, empty batch | fresh full traversal; empty false; nonempty true. | Pending |
| COL-08 | mutation attempt or invalid identifier | rejected with documented exception; initialized state and key lookup unchanged. | Pending |
| COL-09 | dictionary lookup by equal collection | succeeds; set deduplicates equivalent batches. | Pending |
| COL-10 | `isinstance(batch, Sequence)`, count/index including start/stop, reversed | standard Sequence interface and expected values; missing index raises `ValueError`. | Pending |
| COL-11 | invalid outer source, element types including subclass, empty, oversized, Boolean | exact exception categories in project specification §3.3. | Pending |
| COL-12 | empty iterator, exactly 1024 items, counting would-be-infinite iterator with a fail-safe | valid limits; overflow at the 1025th yield, no further consumption. | Pending |
| COL-13 | iterator raises custom error after first valid item | same exception propagates, no new batch returned; caller manages cleanup. | Pending |
| COL-14 | `repr`/`str` for empty, normal and escaped strings | exact expected representation and count-only text; no unsafe eval. | Pending |
| COL-15 | shallow and deep copy | same concrete type, equal tuple and hash; no imposed copy identity. | Pending |
| COL-16 | `SupportsIndex` fixture; float and string indexes; slice step 0 | integer-like access succeeds, invalid index types raise `TypeError`, zero step raises `ValueError`. | Pending |
| COL-17 | property/backing/new field write and deletion; explicit repeated init | rejection, unchanged hash, no new iterator consumed on reinit. | Pending |
| COL-18 | all four ordering operators; explicit sort by len | no global ordering (`TypeError`), key-based sorting succeeds. | Pending |
| COL-19 | independent generated small-domain oracle | all pairwise equality/hash implications and tuple-slice results match; record case counts. | Pending |
| COL-20 | generic consumer and typed API | runtime output for list, tuple and batch; positive checker passes and negative diagnostics match project specification §9. | Pending |
| COL-21 | one intentional code defect and restoration | unchanged test detects the defect; restored suite passes. | Pending |
| COL-22 | evidence, review and independent defense | reproducible submission with independent explanation of invariants, complexity and safety. | Pending |

### 6.2 Required submission and rubric

Submit the exact workspace deliverables from specification §12.1: `identifier_batch.py`, `demo.py`, `tests/test_contract.py`, `tests/test_independent.py`, `typing_checks/positive.py`, `typing_checks/negative.py`, `pyproject.toml`, workspace `README.md`, `architecture-and-decisions.md`, `learning-notes.md` and `evidence/`. Keep workspace source separate from curriculum files. Run the seven independent defense tasks in project §13, including a disposable mutable variant with the correct hash policy. Never submit that variant in place of the required project.

| Project rubric dimension (existing specification) | Weight |
|---|---:|
| Domain and construction invariants | 25 |
| Sequence interface and errors | 20 |
| Equality/hash/ordering and copying | 25 |
| Presentation, typing, security and design | 15 |
| Independent verification and evidence | 15 |
| Total | 100 |

Record scores only after observing evidence, with the assessor's rationale per dimension and the approved rubric if available. The proposed threshold is **at least 80/100 AND all COL-01–22 passed AND no unresolved critical safety/correctness failure AND sufficient independent defense**. Stricter approved stage rules override this local proposal. A missing checker, one failed COL, or missing independent test blocks acceptance regardless of the score. Optional project memory comparison does not replace required memory work in lessons 13.12 and 13.14.

## 7. Test and type verification procedure

### 7.1 Environment and commands

In your own implemented project workspace root, select the intended supported Python 3.13 patch release and activate your isolated environment using the project README. Run these commands only after the named source/tests exist. Use a normal interpreter (not `-O`); runtime dependencies are standard library. The project checker is a separate development dependency; use a compatible installed mypy or Pyright and record exact version/configuration. For the mypy route the existing project `pyproject.toml` has strict mode and Python 3.13 target. Do not install unreviewed packages merely because an AI suggests them.

```bash
python -VV
python -m pip --version
python demo.py
python -m unittest discover -s tests -p 'test_contract.py' -v
python -m unittest discover -s tests -p 'test_*.py' -v
python -m mypy --version
python -m mypy identifier_batch.py demo.py typing_checks/positive.py
python -m mypy identifier_batch.py typing_checks/negative.py
```

These are proposed learner commands, not results. Capture command, working directory, exit code, actual test names/count and results. If a suite discovers zero tests, an import error occurs, or independent tests are missing, the required check has not passed. The intentionally negative checker command must fail for the three expected misuse locations (wrong element types, slice assigned to str, invalid float index); unrelated production errors do not count. Do not execute the intentionally negative fixture as an ordinary runtime example. Use the corresponding documented Pyright commands if that checker is selected. If no checker is available, COL-20 and the required static evidence are blocked; do not treat the negative command's missing-tool error as a correct diagnostic.

### 7.2 Behavioral contract verification

| Area | Minimum oracle and failure coverage |
|---|---|
| Construction and state | Explicit preconditions, valid minimum/maximum, invalid type/value, bool where disallowed, no partial publication or state mutation on rejected updates. |
| Equality/hash | Distinct equal values, symmetry/transitivity, unrelated types, unequal order/duplicates, dictionary/set lookup, stable equality state. Do not assert unequal hashes. |
| Ordering and numeric | Appropriate order laws and fallback, unsupported operations, scalar order and in-place alias behavior; test domain units and errors. |
| Containers | Tuple or independent reference oracle for indexes/slices, empty/full, repeatability, membership and bounded source failure; no shared cursor. |
| Callable/ABC/typing | Correct signature and actual results, independent state, abstract requirements, invalid inputs; checker positive and negative cases separate. |
| Attributes/inheritance | Independent storage, first matching class entry and precedence, deletion/invalid update, explicit MRO prediction and forwarding instrumentation. |
| Copy/lifecycle | Graph identity and topology, versioned state, ownership, weak observation, deterministic cleanup, bounded experiments; no exact universal GC timing assertion. |

Use tests that would fail if the contract were violated. Include fixed known-answer cases plus generated small finite cases where appropriate, with the generator and oracle documented. Generated expectations must not call the method under test. An implementation and its test sharing the same flawed algorithm is not an independent oracle. Do not replace observable behavior with excessive mocks. Test both successful and exceptional resource closure. Where behavior is implementation-dependent, record the environment and avoid treating timing as a portable guarantee.

## 8. Design review, refactoring and defect detection

### 8.1 Review before refactoring

Inspect actual class API and invariant responsibilities; constructor arguments and return contract; exact type checks where the domain requires them; alias ownership; equality/hash and representation; container and iterator errors; reflection and `NotImplemented`; property/descriptor precedence and backing storage; inherited methods and their cost; cooperative calls; unnecessary mixins; slot/weakref compatibility; copy memo and reconstruction; cleanup. Review whether a function, tuple, dataclass, standard collection or composition would be simpler. Review tests and checker configuration along with code. Use the shared code-review checklist when approved; this is the module-specific focus list.

Write an ADR in the project workspace with context, decision, alternatives, consequences and actual verification. Explain identity versus value, tuple storage, slicing return type, no global ordering, stable hash policy, ABC versus protocol, explicit validation, operation-cost assumptions and why extra operators, descriptors, inheritance or serialization are not necessary for the project. Do not change a public contract during a refactor without a separately documented design change and re-acceptance; do not change the fixed project spec.

### 8.2 Defect injection workflow

1. Save the correct baseline revision and full test results; select a small deliberate defect in a disposable copy (no destructive scripts, untrusted payload or real secrets).
2. Predict the affected test and failure before changing the implementation. Keep the test source unchanged.
3. Run the unchanged test suite; record the actual failed test and reason. A mere syntax/import failure is not evidence that the behavior test detected the intended fault.
4. If no test detects the fault, record a coverage gap. Restore the baseline, add an independently justified regression test, demonstrate it passes on correct code and fails on the faulty variant. Preserve both versions of evidence.
5. Restore or fix the code, verify the targeted test and rerun the entire affected suite, project positive/negative checker commands where relevant and complete gate checks. Record the diff and remaining risk.

COL-21 requires at least one actual defect and detection. Honor additional lesson-specific defect requirements. Choose at least one new defect during independent defense (e.g. drop a duplicate, skip a cooperative call, cause descriptor state leakage or omit resource close) and explain why the observed failure establishes the intended contract. Keep separate evidence for baseline, mutation and restoration. A weakened assertion, skipped test or fabricated result invalidates the attempt.

## 9. Security, resource and measurement gate

| Requirement | Evidence to inspect | Blocking failure |
|---|---|---|
| Input boundary | Explicit type/value/size validation; bounded iterator with fail-safe; tests rejecting invalid input. | Unbounded materialization or partial invalid state. |
| Sensitive data | Synthetic data, safe representation, redacted logs, no tokens/secrets/private paths. | Exposure of confidential data. |
| Deserialization | Local self-generated trusted pickle only, validated versioned state, bounded external data-only format. | Loading untrusted/tampered pickle or evaluating repr. |
| Ownership | Explicit context manager/close, caller-owned input cleanup rules, normal and exceptional tests. | Resource lifecycle depends on GC/finalizer timing or unhandled leak. |
| Shared state | Independent objects, explicit owner versus observer, immutable value contract where needed. | Unintended shared mutable state or retained strong reference in non-owning design. |
| Layout/runtime claims | Interpreter/version/build, logical semantics distinguished from CPython observations. | Slots/frozen claimed as security or portable allocation/timing guarantee. |
| Memory work | Required lesson 13.12 comparable workload and raw repeats, lesson 13.14 bounded retention and weak probes, documented conditions. | Invented measurements or uncontrolled workload. |
| Tools and dependencies | Reviewed local commands, isolated environment and recorded versions. | Executing unknown code/packages or broad security-policy changes. |

For lesson 13.12 follow its actual measurement lab and independent repeat requirements: comparable payloads, plain/slotted variants with compatible features, fresh processes and raw samples. For lesson 13.14 record three fresh processes per size for at least two bounded sizes, with before/retained/released traced allocations, weak probe, GC settings and limitations. Use their specified population limits; no stress-to-failure experiment. Record bytes as bytes, not RSS or GPU usage. Explain why retained reachable records cannot be collected just because GC runs; an observed decrease in traced allocations is not proof every allocation or leak is resolved. Keep optional project memory or wall-clock comparisons optional; if performed, report equivalent conditions, repetitions, raw data and method. Restore GC settings if changed; do not rely on `__del__` or weakref callbacks for deterministic closure. Clean only known disposable files, and keep evidence.

## 10. Evidence and reproducibility

### 10.1 Required evidence package

Keep the project workspace layout from its specification; maintain lesson evidence separately. A provisional module evidence index can be stored in your own learning workspace, not added to the original curriculum tree. Use actual approved shared templates where available. The following is a local mapping rather than a recovered official template.

| Evidence ID / artifact | Contents |
|---|---|
| Admission | Diagnostic and prerequisite records with actual results. |
| Lesson ledger | All 101 local criterion decisions across 14 lessons, applicable tasks, original answers, tests and remediation, linked to source revisions. |
| Independent assessment | First-pass predictions, I-01–07 source and tests, fresh variants, defense record. |
| Project evidence | All COL-01–22, deliverables, rubric justification, acceptance report and exact checker/runtime logs. |
| Engineering review | ADR, code-review findings, unchanged baseline tests, deliberate failure, restoration and refactor diff. |
| Safety and measurements | Resource-close and failure tests, bounded input evidence, raw measured samples, method and scope. |
| Governance and decision | Approved standards/version if available, unresolved dependencies, final gate decision and progression record. |

For every run record date, interpreter implementation, exact version and build/flags, OS/platform, dependency and checker versions/configuration, source revision or SHA-256, command and redacted working directory, synthetic input/fixture size, predicted/expected value, actual output and exit code, test names/counts, limitations. Label the evidence origin (learner, assisted, reviewer, expected/theory). An author's demonstration, simulation, theoretical complexity calculation, estimated bytes and actual learner measurement are different evidence types. Never fabricate a log, count, reviewer or command result. Note that test pass counts alone are not coverage or correctness guarantees.

### 10.2 Reusable requirement and decision record (blank)

| Requirement ID | Source revision / artifact | Expected | Actual evidence / command | Status | Reviewer or self-review / limitation |
|---|---|---|---|---|---|
| M13-__ / 13.__:local criterion / COL-__ | Not supplied | From owning requirement | Not observed | Pending | Not reviewed |

Record one row for every applicable requirement, using unambiguous namespaced IDs for lesson-local and app cases. For a failing check add severity, hypothesis, owning lesson, attempted fix, unchanged test evidence and retest outcome. Keep old attempts, not just latest green output.

### 10.3 Approved shared and stage standards

Consult the nine files under `00-Shared_Standards_and_Templates/` and the stage governance in `00-Stage-1-Overview/`, as mapped in README §8.1. In particular, use approved completion-evidence, architecture decision, test-plan/edge-case, review, security and project README templates. Confirm the stage's learning plan, prerequisite map, core/specialist topic map, AI-assisted coding rules, project acceptance/evidence standard, source/version register, boundary map, completion gates and tracker. Do not reconstruct their wording from filenames. If approved documents cannot be located, preserve provisional evidence and mark M13-G blocked. The curriculum document remains a proposed gate until approval; do not invent an official exception or assume prior freezes. Record actual hours and remediation in the stage tracker when available.

### 10.4 AI-assisted code integrity

Before asking for help, attempt the task, write the predicted outcome, and save the original source. Afterwards record request, tool/model if known, affected files, accepted/rejected diff, tests and independent explanation. Read and verify every code change. Check dependencies, commands and API claims. No broad ignores, unsupported casts, arbitrary `Any`, deleted tests, mocked-out correctness or fabricated output. If a solution was seen before the independent task, label it assisted and complete a fresh equivalent task without assistance. Do not equate AI review with learner mastery or independent human approval.

## 11. Independent defense — final practical assessment

After your evidence is ready, close implementation and answer notes, work without AI and use a fresh small problem selected by the assessor (or a fresh variation chosen after completing the original attempt for self-review). The assessor should inspect actual source and logs, not just oral answers. Each defense row is mandatory; record result, follow-up question, any gap and a retest. These are separate from the seven project defense requirements, though the same session may supply both when evidence is mapped.

| ID | Demonstration | Required outcome |
|---|---|---|
| D-01 | Draw and trace a new object's construction, value/reference state and supported operations. | Correct sequence, failure path and domain invariant. |
| D-02 | Explain a fresh equal-key lookup and unsupported comparison, then add an independent edge test. | Correct hash implication, sentinel and test result. |
| D-03 | Extend a small sequence or callable with a new compatible capability without changing existing contract. | Independently implemented, all original and new tests pass. |
| D-04 | Compute a new MRO and attribute resolution trace; repair a forwarding or storage bug. | Prediction and actual result reconciled; correct class/instance responsibilities. |
| D-05 | Explain graph copy, weak observation and resource ownership on a new example. | Demonstrate correct behavior and no unsafe or timing-dependent cleanup. |
| D-06 | Explain a measurement and a cost model, reject an inappropriate optimization or pattern. | Accurate units, assumptions and environment-specific limits. |
| D-07 | Diagnose a deliberate behavioral defect without modifying existing tests; explain checker versus runtime outcomes. | Real detection, restored suite, justified design and independent explanation. |

There is no requirement to memorize implementation internals or produce exotic metaclasses. Consult documentation after the initial closed-notes trace if needed, record assistance, then repeat a fresh trace independently. A rehearsed explanation unsupported by code is insufficient; a correct program you cannot explain is also insufficient.

## 12. Learning gaps, remediation and reassessment

| Observed problem | Likely owning lesson | Required reassessment |
|---|---|---|
| Invalid object or repeated initialization | 13.01, M10.02/07 | Fresh construction trace, invalid boundary and no mutation/publication. |
| Equal key lookup or repr failure | 13.02 | New equal pairs and key tests; inspect unsupported comparison and secrets. |
| Inconsistent order, reflection or units | 13.03/05 | Fresh mixed operand and law tests; explain key alternative and aliasing. |
| Slice/iteration/membership defects | 13.04, 13.08, M12.01 | New tuple oracle, interleaved iteration and bounded failure. |
| Callable, ABC or checker errors | 13.07/08, M11 | Fresh compatible consumer, negative fixture, runtime input boundary. |
| Invalid managed state / stale cache | 13.06/11 | Test update and deletion, lookup trace, failure snapshot. |
| Incorrect forwarding or hidden dependency | 13.09/10 | New C3 calculation, count calls and refactor with original tests. |
| Incorrect layout claim | 13.12 | Equivalent feature experiment and accurate measurement interpretation. |
| Wrong shared copies / restoration | 13.13 | Fresh alias/cycle case and rejected schema without state change. |
| Unexpected retention / resource leak | 13.14, M06/M12 | Explicit owner graph, failure cleanup and bounded probe. |
| Missing evidence or unsafe AI-assisted change | M09, shared/stage rules, affected lesson | Restore unchanged tests, add independent oracle and repeat task without help. |

Reassessment is a workflow: identify the exact failed requirement, save evidence, classify knowledge gap versus implementation defect versus missing tool/governance, revisit only the owning lesson, produce a new independent example, repair and verify the targeted failure, then rerun the full affected suite and complete module gate. Retest dependent gates when the implementation, interpreter, requirements or test policy changes. Do not assume a green targeted test erases earlier failures elsewhere. If tools or approvals remain unavailable, leave the requirement blocked and preserve evidence; no numerical compensation or substitute self-certification.

## 13. Final disposition and progression

Fill this blank record after all required evidence exists. It is deliberately not pre-approved.

| Decision field | Actual record |
|---|---|
| Learner / date / assessment conditions | Not supplied |
| Admission and lesson ledger (14 lessons, 101 local rows) | Pending |
| Independent tasks I-01–07 and defense D-01–07 | Pending |
| Project COL-01–22, actual rubric and independent project defense | Pending |
| Required checker and runtime results | Pending |
| Review, safety, resource and measurement evidence | Pending |
| Applicable approved policy and prerequisite records | Unverified |
| Outstanding critical issues and optional limitations | Not assessed |
| Overall module result | Not passed — evidence incomplete |
| Learner/self-review or actual reviewer decision and date | Not recorded |
| Progression authorization under approved policy | Pending |

**Mandatory:** all core gates in §3, all applicable lesson-level requirements, project acceptance, independent implementation and defense, security, reproducibility and verified governance. **Optional:** only extensions explicitly designated optional in owning lessons/specification, such as the extra project memory benchmark and deeper runtime/implementation exercises; record the limitation. Alternate interpreter/OS exploration and wall-clock profiling are not new mandatory module requirements unless required by an owning approved policy. Required measured lesson experiments cannot be relabeled optional.

After actual acceptance, record the result and evidence in the stage progress tracker; use the category and stage prerequisite map for progression. Carry forward the ability to defend simple object contracts to reusable validation libraries, plugin-based execution, later software design and package engineering (M16/22/23), advanced runtime work (M26/27), data structures and algorithms, data processing and AI systems. Do not claim completion of those downstream modules or the whole category on the basis of this gate. DSA normally benefits from built-in containers and explicit algorithm choice, not custom dunder methods everywhere.

If any mandatory condition is missing, retain **Not passed — incomplete/blocked** or **Not passed — remediate**, as appropriate. Reading every lesson, running a copied solution, a high practice score, or successful reviewer tests cannot independently establish module mastery.
