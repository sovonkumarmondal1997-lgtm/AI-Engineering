# Module 26 — Completion Gate: Metaprogramming and Dynamic Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Location:** Module root — `completion-gate.md`  
**Scheduled position:** Category 26/44 · Module 15/16  
**Classification:** Evidence-based competency and progression assessment  
**Teaching baseline:** CPython 3.13; record the actual patch, implementation, build and platform.

> This gate measures your ability to explain, implement, test, debug and defend maintainable dynamic Python independently. Reading the material, copying a working example, or accepting an AI-generated test report is not evidence of mastery. All learner outcomes in this document begin as **Pending**.

Navigation: [Module README](README.md) · [Project guide](Projects/README.md) · [Project specification](Projects/01-explicit-registry-and-declarative-api-lab.md) · [Practice questions](practice-questions.md).

## 1. Purpose, scope and decision model

The central question is whether you can meet a real extension requirement with the simplest correct design, while recognizing and constraining the risks of dynamic behavior. For a fixed operation, an ordinary function may suffice; a registry is justified when callers need to select a known operation at runtime. More complex mechanisms are legitimate only when they provide a required capability that simpler mechanisms cannot reasonably supply. You must understand specialist techniques even if you decide not to use them in the project.

This is a Module 26 learning gate, not a stage certification, security accreditation, or production deployment approval. The category roadmap's proposed assessment rubric is a learning aid until the approved shared standards are available. The original stage gates and approved standards take precedence; missing mandatory governance cannot be silently waived. Keep the standalone module roadmap in the original inventory; it is not part of the selected 16-file generation schedule.

### 1.1 Gate structure

```text
Prerequisite evidence + lesson mastery records
                     |
                     v
Closed-notes knowledge + independent practical demonstrations
                     |
                     v
Project acceptance M26-A1 through M26-A8
                     |
                     v
Security / correctness / compatibility review
                     |
                     v
Independent repair + defense + practice assessment
                     |
                     v
Evidence review + provisional scoring + governance check
                     |
          +----------+----------+
          |                     |
   mandatory gap exists      all required evidence accepted
          |                     |
   remediate / reassess      module readiness decision
```

No average score compensates for a failed mandatory condition. A mandatory test that cannot run is **Blocked**, not Passed. If an actual failure is known as well as a blocker, retain both findings; do not hide the failure by marking the entire record blocked.

| Status | Meaning |
|---|---|
| Pending | Required evidence not yet submitted or assessed. |
| Pass | All stated acceptance conditions for this item are supported by reviewed evidence. |
| Fail | Evidence demonstrates a defect, incorrect explanation or unmet acceptance condition. |
| Blocked | Required evidence cannot be obtained or reviewed because a named prerequisite, tool, environment, or governance artifact is unavailable. |
| N/A | Only for a genuinely optional or out-of-scope item; record justification and reviewer acceptance. Not permitted for a mandatory item. |

Separate authoring status, learner status and progression authorization. A generated file may be a reviewed candidate even when neither its governance freeze nor the learner's mastery is established. Do not use the module's 15/16 generation count as an assessment score.

## 2. Prerequisite and environment entry gate

Before assessment, verify the required earlier modules named in the module README and individual lesson prerequisites. Do not assume that previous attendance or a recorded completion percentage establishes those competencies. Remediate only the relevant gap.

| ID | Independent entry check | Evidence / success criterion | Status |
|---|---|---|---|
| R01 | Functions, scopes, closures, arguments and exceptions (Modules 02–06) | Implement a small function with keyword-only arguments, a closure and precise error handling; explain scope and output. | Pending |
| R02 | OOP, inheritance, MRO, descriptors and object model (especially Modules 10–13) | Trace a property, bound method and cooperative `super()` in a small fixture; predict and reproduce results. | Pending |
| R03 | Typing and interface contracts (Module 11) | Describe a callable interface and distinguish static annotation, signature binding and runtime validation; show one negative case. | Pending |
| R04 | Testing and verification (Modules 09, 20, 23) | Write independent positive and negative tests, demonstrate failure on a controlled defect, restore and rerun. | Pending |
| R05 | API/plugin design and secure coding (Modules 16–17) | Draw a trust boundary and a composition root; reject invalid data before choosing a handler. | Pending |
| R06 | Resource management, concurrency and compatibility foundations (Modules 06, 19, 24 as applicable) | Explain bounded workloads, why a read-only registry is not thread safety, and how to record supported runtime evidence. | Pending |
| R07 | Environment and approved tools | Record exact interpreter, build, OS, dependency versions, installation source, commands and exit results. Project pytest available in intended environment; reproduce a small UTF-8 decode error and distinguish an import name from a distribution (Modules 06–08). | Pending |

Use the [setup instructions](Projects/README.md) for the project. A local CPU-only environment is sufficient; no GPU, cloud service, account token or paid API is necessary. Use an isolated workspace and virtual environment. Run only synthetic fixtures, with the exact interpreter selected for that environment. Avoid changing global dependencies to make a test pass.

Run this small diagnostic as an ordinary script before assessing anything else. It deliberately avoids dumping environment variables, usernames, command-line arguments or private file paths.

```python
import platform
import sys
import sysconfig

print("implementation:", platform.python_implementation())
print("version:", platform.python_version())
print("platform:", platform.system(), platform.machine())
print("Py_DEBUG:", sysconfig.get_config_var("Py_DEBUG"))
print("Py_GIL_DISABLED:", sysconfig.get_config_var("Py_GIL_DISABLED"))
print("optimized:", sys.flags.optimize)
print("baseline_series:", sys.version_info[:2] == (3, 13))
```

The output is a fingerprint, not a compatibility test. `None` in a build field means the value is not reported by that configuration; do not interpret it as proof of a specific runtime mode. Use a normal non-optimized interpreter for assertion-based teaching demonstrations. Record differences rather than rewriting expected outputs after the fact.

| Target | Requirement | Actual evidence (fill in) |
|---|---|---|
| Selected conventional CPython 3.13 local target | Mandatory full core and project verification | Pending |
| Additional environments advertised in your own support policy or required by approved governance | Mandatory for each such support claim | Pending / specify targets |
| Other patches, Windows/macOS, alternative implementations, debug or free-threaded builds not required or advertised | Optional exploration; no unsupported compatibility claims | Not run / specify if attempted |
| Static type checker | Follow lesson and approved governance requirements; if optional, report not run; if mandatory and unavailable, block affected gate | Pending |

A clean environment's dependency check and successful test collection are separate from test execution. A successful run on one machine is not proof of another platform. If an essential dependency is unavailable, record its identity, attempted authorized setup, actual error and remediation plan. Do not substitute an unrelated environment's test logs.

## 3. Assessment conditions and independent work

Use four stages, with breaks as needed. The sequence is mandatory for evidence integrity, but the timing is a planning suggestion, not a speed test.

| Stage | Conditions | Required output |
|---|---|---|
| S1 — Conceptual | Closed notes, no AI, no running examples before predictions. | Written predictions, explanations and uncertainties for §4, §5 and practice questions. |
| S2 — Practical | Implement independently in a fresh scratch workspace, then consult official API documentation as needed; no AI completion or copied solutions. | Source, own tests, commands, expected vs actual evidence, corrections. |
| S3 — Project | Build and verify according to project brief; separate guided review from independent tasks. | M26-A1–A8 records, test output, design comparison, ADR, security and compatibility evidence. |
| S4 — Defense and repair | Reviewer-selected new fixture or controlled defect; no AI or answer guide until the attempt is saved. | Failing evidence, diagnosis, minimal repair, passing regression, defense and reassessment decision. |

A solo learner can preserve timestamped or version-controlled attempts and use a separately prepared defect or changed requirement after fixing a baseline. A mentor's independent review strengthens evidence; if the approved governance specifically requires a second reviewer and none is available, record the resulting blocker. Do not represent self-assessment as external verification. Accommodations such as extended time or a written rather than spoken defense do not remove the need for independent reasoning.

The final `practice-questions.md` is a separate scheduled assessment resource. Complete its applicable questions after the numbered lessons and before declaring the module complete. Its answer guide is for feedback after an independent attempt. If unavailable, the associated assessment is Blocked; the other tasks may still be attempted. Do not use this gate as a substitute question bank.

## 4. Numbered lesson evidence ledger

Open each original lesson. Its exercises, required demonstrations, negative cases, independent changes and proposed mastery threshold remain applicable; the condensed row below is a navigation aid, not a replacement for its local criteria. Record the exact evidence file or commit, original lesson gate reference, initial result and reassessment if required. For lessons with a numerical threshold, retain their stated threshold and any mandatory questions; for lessons without one, apply their stated completion conditions. Approved standards override proposed thresholds when available. Do not average lesson scores to waive an individual gap.

| Lesson | Required independent evidence focus | Evidence reference | Status |
|---|---|---|---|
| [26.01 — introspection with inspect and dir](SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) | Static versus dynamic inspection; signatures and binding; side-effect and missing-attribute cases; five exercises and original mastery gate. | — | Pending |
| [26.02 — getattr setattr and dynamic attribute access](SC01-Introspection-and-Dynamic-Attributes/02-getattr-setattr-and-dynamic-attribute-access.md) | Controlled attribute mutation, resolution precedence, hooks and rejected names; negative tests and unchanged state. | — | Pending |
| [26.03 — parametrized and class based decorators](SC02-Decorators-Class-Factories-and-Registries/03-parametrized-and-class-based-decorators.md) | Parametrized and callable-class decorators, forwarding, wraps/signature, async and shared state; correct cancellation and concurrency boundaries. | — | Pending |
| [26.04 — class decorators and class factories](SC02-Decorators-Class-Factories-and-Registries/04-class-decorators-and-class-factories.md) | Class decorators/factories, class identity, descriptor timing, configured-instance alternative and serialization limitations. | — | Pending |
| [26.05 — init subclass and subclass registries](SC02-Decorators-Class-Factories-and-Registries/05-init-subclass-and-subclass-registries.md) | Cooperative subclass hook, duplicate policy, independent registries and import-time failure; explicit alternative. | — | Pending |
| [26.06 — type and dynamic class creation](SC03-Dynamic-Class-Creation-and-Metaclasses/06-type-and-dynamic-class-creation.md) | Dynamic class construction with type and types.new_class, namespace and MRO, descriptor hooks, ordinary class comparison. | — | Pending |
| [26.07 — metaclasses](SC03-Dynamic-Class-Creation-and-Metaclasses/07-metaclasses.md) | Metaclass selection and lifecycle, classcell forwarding, conflict diagnosis, ABC awareness and simpler policy alternative. | — | Pending |
| [26.08 — ast and code generation basics](SC04-AST-Code-Generation-and-Safe-Declarative-Design/08-ast-and-code-generation-basics.md) | AST node inspection, visitors/transformers, locations, compile-only checks, report-only migration analysis and resource limitations. | — | Pending |
| [26.09 — eval exec and their risks](SC04-AST-Code-Generation-and-Safe-Declarative-Design/09-eval-exec-and-their-risks.md) | Trusted eval/exec observations, namespace semantics, unsafe input rejection and bounded structured dispatch. | — | Pending |
| [26.10 — designing declarative apis and mini dsls](SC04-AST-Code-Generation-and-Safe-Declarative-Design/10-designing-declarative-apis-and-mini-dsls.md) | Declarative grammar, validation, whole-plan permissions, deterministic ordering and result/error contracts. | — | Pending |
| [26.11 — prefer explicit registries over unnecessary metaprogramming](SC04-AST-Code-Generation-and-Safe-Declarative-Design/11-prefer-explicit-registries-over-unnecessary-metaprogramming.md) | Explicit registration, immutable membership snapshot, injection, selected metric handler, negative cases and ADR. | — | Pending |

Minimum ledger completeness: 11 individually accepted lesson records, not merely 11 downloaded files. Reproduce required guided labs on your own environment, implement independent exercises and preserve actual logs. A reference implementation's passing tests are not your tests. Keep local lesson thresholds separate from the project rubric and module rubric.

## 5. Mandatory competency assessment matrix

The following seventeen tasks map to the module's required competencies. They are deliberately small, synthetic prompts rather than completed solutions. Prepare expected results on paper, implement your own fixture, run it, and explain actual outcomes. You may reuse independently authored lesson evidence when it demonstrably meets the same criterion; otherwise create a new variation. For each task, the reviewer checks the theoretical explanation, practical artifact and negative behavior. All rows are mandatory at their stated depth; a specialist topic does not require production use of that feature.

| ID / topic | Explain independently | Practical task and measurable acceptance | Status |
|---|---|---|---|
| C01 — Introspection and reflection | Difference between inspection and execution; reported signature versus behavior. | Design a fixture with a property that increments a local counter. Report static and dynamic inspection results, demonstrate argument binding for valid and invalid calls, verify counter changes and explain limitations. | Pending |
| C02 — Dynamic attributes | Meaning of getattr/setattr/hasattr/delattr; explicit name policy. | Implement a bounded `batch_size` update for 1–64, exact int only; reject unknown/private names and `True`; assert unchanged state on rejection. | Pending |
| C03 — Attribute resolution | Descriptor precedence, instance/class lookup, hooks and recursion. | Predict a data descriptor, non-data descriptor and instance shadowing case; trace all three plus missing attribute and property-internal AttributeError. Repair one recursive hook in a disposable fixture. | Pending |
| C04 — Advanced decorators | Configuration/application/call timing; wraps, signatures, typing and state. | Implement a parametrized decorator and callable-class alternative; verify positional/keyword forwarding, one call, exception propagation, bound method behavior, metadata; demonstrate async completion/cancellation and synchronized state using lesson tests. | Pending |
| C05 — Class decorators/factories | Constructed class versus replacement; factory identity and configuration. | Create two bounded validators using a trusted factory and one configurable class; test boundaries, identity, class metadata collision, late descriptor initialization; justify simpler alternative and state serialization limits. | Pending |
| C06 — Subclass hooks/registration | Cooperative keywords and initialization order; automatic registration side effects. | Implement two cooperative hooks and independent registry roots; reject duplicate without replacement; reproduce a partial import or post-hook decorator failure safely; compare explicit startup. | Pending |
| C07 — Dynamic class creation | type's one/three argument forms, namespace, base resolution and MRO. | Construct a small trusted class, compare with static class and types.new_class; verify method binding, separate identities, descriptor hook and invalid base/MRO case. | Pending |
| C08 — Metaclasses | Selection, prepare/new/init/call; descriptor/subclass order; classcell; ABC conflicts. | Trace a tiny metaclass with a local event list, predict class and instance events; reproduce conflict and repair in a compatible hierarchy; enforce a declaration, compare with subclass hook or explicit validation. No custom metaclass required in production path. | Pending |
| C09 — AST inspection/transformation | Syntax structure versus source formatting; visitor versus transformer. | Report nested calls in a fixed trusted source; verify locations (including a Unicode line), transform a designated literal only; test malformed input, nested traversal and untouched nodes. | Pending |
| C10 — Controlled code generation | Parsing, node construction, generation, compilation and execution are distinct. | Build/modify a fixed small AST, repair missing locations and compile in correct mode without executing untrusted code; compare generated structure with expected AST; reject malformed input and document version/format limitations. | Pending |
| C11 — Dynamic-execution security | eval versus exec; namespace and code-injection risks; literal_eval resource caution. | Run only fixed developer-authored examples, then demonstrate rejection of nonconforming structured requests; no execution of submitted code. Explain why empty builtins and AST filters do not constitute a sandbox. | Pending |
| C12 — Safe declarative API | Parse, structural and semantic validation, authorization, dispatch, result checks. | Design an exact input contract and stable failure categories; test wrong types, unknown keys, permissions and selected handler invocation count. No arbitrary imports, names or callables from input. | Pending |
| C13 — Mini-DSL | Grammar, deterministic semantics, versioning, resource and rollback limits. | Use a tiny bounded sequence in a separate lesson workspace; validate every step before execution, reject unknown version/operation and unauthorized step, test order and intermediate failure; explain lack of transactional rollback. | Pending |
| C14 — Explicit registry | Ownership, duplicate rejection, signature validation, injection, snapshots. | Implement two trusted callables and independent builders; assert no overwrite, unknown name no call, snapshot membership unchanged after builder update, mapping writes fail; test wrong arity/result. | Pending |
| C15 — Architectural judgment | Trade-offs among ordinary functions, factories, decorators, hooks, metaclasses. | Compare same contract with at least explicit, decorator and subclass designs; describe metaclass option; provide ADR with requirements, lifecycle, debugging, typing and security costs, reconsideration trigger. | Pending |
| C16 — Independent project | Original domain and trust contract; integration of components. | Submit separately authored single-operation project with all M26-A1–A8 and complete evidence; no substitute from lesson DSL/metric runner. | Pending |
| C17 — Maintainability and security | Hidden control flow, provenance, resource caps, test integrity and limitations. | Conduct source/diff review, identify and fix a controlled defect, verify negative tests and no unauthorized calls, document rejected alternative, runtime matrix and residual risks. | Pending |

### 5.1 Cross-cutting success rules

For each demonstration, verify observable results, error categories, state changes and call counts where relevant. Do not simply print output and declare success. Use exact expected values calculated independently, meaningful assertions, isolated instances and fresh processes when import-time state matters. For class and descriptor experiments, use local synthetic classes only; never introspect a real service or invoke unknown properties. For AST and execution experiments, use fixed small code supplied by the developer; never test hostile sandbox escape techniques. Measure resource behavior only on bounded synthetic data. Neither a type annotation nor introspection certifies safe handler semantics.

Retain original requirements and tests when comparing designs. If a mechanism produces a different behavior (for example registration before a failed decorator), report the mismatch rather than weakening the shared contract. Metaclasses, AST generation and automatic registration are specialist understanding tasks, not requirements to insert those mechanisms into the project executor.

## 6. Integrated project acceptance (all mandatory)

Use the [project specification](Projects/01-explicit-registry-and-declarative-api-lab.md) as the authoritative local contract and the [project guide](Projects/README.md) for implementation milestones. The project is one synchronous, side-effect-free operation per request. Input is at most 256 bytes of UTF-8 JSON, exactly fields `op` and `value`; reject duplicates, nonfinite numbers, unexpected keys, invalid UTF-8, booleans and other invalid types. Names are ASCII identifiers up to 32 characters. Exact integer input is in [-100, 100]; trusted `double` and `square` return exact integers in [-10000, 10000]. Unknown operations raise clear ValueError (or a documented subclass). Register explicitly; reject duplicates, publish independent read-only mapping, inject it into the executor. No arbitrary dynamic code, imports, attribute resolution or user-supplied callable registration. The lesson's multi-step DSL and metric runner are not alternative project specifications.

| ID | Original acceptance condition | Minimum evidence and measurable review | Status |
|---|---|---|---|
| M26-A1 | Only exact permitted shape and bounded values accepted; invalid UTF-8/duplicate fields/booleans rejected. | Parser negatives, 256/257-byte boundary, exact key set, unsupported numeric tokens, ±100 valid and ±101 invalid; invalid requests make zero handler calls. | Pending |
| M26-A2 | Duplicate names fail without replacing previous handler; unknown names do not dispatch. | Capture membership and handler identity before/after duplicate attempt; spy shows zero calls for unknown identifier. | Pending |
| M26-A3 | Signature-shape check and result contract enforced; document what cannot be proven by introspection. | Reject incompatible arity; wrong result type including bool and out-of-range integer rejected; explain that binding cannot prove correctness, trust or absence of side effects. | Pending |
| M26-A4 | Registry instances and snapshots independent; read-only snapshot cannot be changed via mapping. | Two independent builders; publish, register later, verify old snapshot unchanged, mapping assignment fails; distinguish live proxy and deep immutability. | Pending |
| M26-A5 | Both trusted operations produce expected values, including bounds and failure cases. | Unit and raw-bytes integration tests, independent arithmetic oracle for positive/negative/zero/boundary cases, selected handler exactly once, explicit failure tests. | Pending |
| M26-A6 | No untrusted code execution/import/attribute lookup; input size cap and trusted handler policy documented. | Source review plus parser/dispatch negatives, no execution fallback, sanitized errors, resource cap checked before decode; document no sandbox claim. | Pending |
| M26-A7 | Compare class hook/decorator/metaclass alternatives, justify simplicity with ADR. | Side-by-side notes and shared tests for executable alternatives; metaclass comparison (executable example optional per brief); explicit choice and reconsideration trigger. | Pending |
| M26-A8 | Independent extension and deliberate duplicate or boundary defect detected. | No-AI new trusted operation and tests, unchanged-test failing result on deliberate defect, correct source restored and full suite rerun; original contract remains valid. | Pending |

All eight conditions are conjunctive. The project brief's suggested 85/100 rubric is project-specific, not a substitute for these eight gates. Apply that proposed learning threshold as described in the brief and record the original rubric separately. Never import the validation specimen's test count as a required learner count; use the project's named test cases and contract coverage. Exhaustive testing of the 402 valid operation/value combinations (201 integers × two operations) is a useful optional supplement to the required fixtures, not a substitute for negative tests or proof of arbitrary handler behavior.

### 6.1 Evidence collection protocol

1. Save source and test baseline identifiers, exact environment, dependency provenance and expected-result table. Keep the baseline under version control or use hashes and a separately saved copy.
2. Run compilation, collection, unit and integration tests from the project workspace using its configured interpreter. Retain actual stdout, stderr, exit codes, test names/counts, skips and warnings. If a command fails, keep that output before repairing anything.
3. Review negative tests for actual target behavior: selected trusted handler called once, no handler calls on rejected request, no prior mapping replaced, expected failure category, no sensitive payload leakage.
4. Compare executable architecture alternatives on equivalent requirements and record an ADR; do not use automatic registration in the default execution path.
5. Perform the independent extension and deliberate-defect exercise below; restore the correct implementation and rerun all required tests.

From the project workspace after creating the required source files and installing the approved pytest dependency in the selected environment, example commands are:

```bash
python --version
python -m pip check
python -m compileall -q transform_lab tests
python -m pytest --collect-only -q
python -W error -m pytest -q
```

Run commands one at a time and record each exit code immediately (Bash `$?`; PowerShell `$LASTEXITCODE` for native commands). A pip dependency conflict or unavailable pytest must be resolved or reported; a zero collection count, skipped mandatory case or expected failure cannot count as a pass. Diagnose warnings rather than blanket suppress them. An unrelated plugin may be isolated if documented and irrelevant to the suite, but do not disable a plugin required by the tests. Use the project README's shell-specific log capture instructions. These commands do not create your implementation.

## 7. Security, compatibility and correctness vetoes

The following review is mandatory even if every test passes. Review actual source and configuration, not just descriptions.

| ID | Required check | Reject or block when | Status |
|---|---|---|---|
| V01 | Trusted composition boundary | Input selects arbitrary code/import/attribute/callable, or handler provenance is not verified. | Pending |
| V02 | Validation and resource bounds | Size checked too late, schema/type/range bypass, unbounded execution, missing required negative evidence. | Pending |
| V03 | Lookup and authorization | Unknown names execute code, duplicate overwrite, unsupported permissions treated as allowed; lab caller permissions documented. | Pending |
| V04 | Output and failure contract | Result invalid, hidden exception or retry/fallback violates single-call behavior; sensitive data exposed in errors. | Pending |
| V05 | Lifecycle and ownership | Global hidden mutable registry, stale/unstable membership contrary to contract; snapshots incorrectly advertised as deep freeze or thread safety. | Pending |
| V06 | Test and evidence integrity | Deleted/weakened test, mock bypass, guessed log, undisclosed AI, mandatory skip or unexplained failure. | Pending |
| V07 | Compatibility and reproducibility | Mandatory target not run, dependency unverified, no actual commands/results; unsupported platform declared supported. | Pending |
| V08 | Safe execution and privacy | Unauthorized resources or third-party systems accessed, secrets recorded, unsafe execution/sandbox claim; no bounded synthetic workspace. | Pending |

A veto means no progression until resolved and reassessed. A limitation on an optional environment may be accepted as documented awareness, not fabricated execution. Never classify a required security, correctness, or compatibility check as optional solely to pass. The project is not a sandbox, production authorization service, or proof of thread safety. A trusted codebase may still have bugs; explicit registration is an architectural control, not universal isolation.

## 8. Independent repair, defense and AI-use verification

### 8.1 Controlled defect exercise

Use a copy or temporary branch of your local project, not a deployed service. Establish a correct baseline. Ask a reviewer to introduce a single benign defect in the duplicate or boundary check, or independently choose one after recording the baseline. Predict which contract must fail without looking at a fix. Run the unchanged suite; record the failing test and exit code. If no test detects the defect, the test suite is insufficient: add an independent regression test based on the written requirement and demonstrate that it fails on the defective version and passes on the correct version. Keep the original tests intact. Then diagnose the minimal cause without AI, restore or repair the implementation, rerun the complete suite and explain why other requirements remain valid. A syntax error or unrelated crash is not a successful detection of the targeted behavioral defect.

| Record | Required evidence (complete yourself) |
|---|---|
| Baseline | Source/test identifiers, original passing output and exact command |
| Defect | Isolated changed line(s), targeted contract and predicted failing behavior |
| Detection | Unchanged test identifiers, actual failure and nonzero exit; if missed, independent added regression with rationale |
| Diagnosis | Root cause and affected boundary/state/call count, written before AI review |
| Repair | Minimal diff, restored code, unchanged original tests and full rerun |
| Defense | Explain why the observed failure proves detection of the intended defect and what remains untested |

### 8.2 Independent defense prompts

Answer in your own words and refer to code and actual evidence. A reviewer may change a requirement or fixture after seeing your baseline. These prompts are a defense checklist, not the separate comprehensive practice-question collection.

- Trace a single project request from byte boundary to result; identify precisely where rejected input stops and show a spy test.
- Show a duplicate attempt and snapshot-isolation result; explain the difference between a read-only view and stable membership.
- Explain why signature binding cannot establish handler correctness and show a negative result test.
- Trace the class-creation and instance-creation events in your own fixture; show why a simpler design is chosen for this project.
- Explain a controlled AST transformation, compilation without execution, and why AST allowlists do not imply safety.
- Defend the chosen contract, resource caps, no dynamic execution, permission assumptions, error behavior and compatibility limits.
- Explain the independently introduced extension, failure diagnosis, changed lines, regression and a test limitation.
- Identify one change that might justify a different architecture, and how you would verify it without adding uncontrolled dynamic behavior.

Pass when each answer is consistent with the actual source and observations, includes the requested evidence, and no unresolved core misconception remains. If a reviewer identifies a contradiction, reproduce or correct it independently before reassessment. Written defense is acceptable when it demonstrates the same competence.

### 8.3 AI-assisted coding verification

AI may be used after the initial independent attempt for clarification, alternate test categories, documentation or code review, within the lesson/project rules. It is not allowed during the closed-notes prediction, independent implementation or extension, controlled repair and defense. Do not conceal AI use or copy an answer into the independent record. If an independent stage was assisted, invalidate that attempt and repeat with a fresh equivalent task without AI.

For AI-assisted changes, keep the original baseline; examine every diff, dependency and command; verify that no arbitrary execution, hidden registration, weakened assertion, deleted test, substituted mock, broad exception swallowing or fabricated output entered the code. Independently write at least one holdout test for a changed contract and verify it locally. Save accepted and rejected suggestions and your reasons. Explain each important line and reproduce the behavior without the tool. Never upload credentials, private datasets or unrelated repository content. A log may be concise; record enough to distinguish independently authored work from assisted review. If no AI was used, record that explicitly. Do not claim that a self-report alone proves independence; use the independent change and defense.

## 9. Required evidence package

Use approved stage templates where available. The following index supplements, rather than replaces, those requirements. Keep it with the existing practical workspace and progress tracker; these are learner evidence records, not new original curriculum paths. File names shown in the project brief remain unchanged. Redact secrets and private paths before sharing logs, while preserving enough context to reproduce the behavior. Mark redactions explicitly, retain original local evidence securely and never alter test outcomes.

| Evidence record | Required contents | Linked gate |
|---|---|---|
| Readiness and environment | R01–R07, actual version/build/OS, dependency identity/version and target matrix | §2, V07 |
| Lesson ledger | Eleven entries with lesson mastery references, actual results, independent exercises and local thresholds | §4 |
| Concept and practical matrix | C01–C17 predictions, source/test IDs, logs and explanations | §5 |
| Project source and tests | Actual source tree, configuration, test fixtures, expected values, baseline identifiers | M26-A1–A8 |
| Project result logs | Commands, actual stdout/stderr, exit codes, counts/skips, failures and final rerun | M26-A1–A6 |
| Architecture-and-decisions | Alternatives, comparison results, chosen design, trade-offs, revisit trigger | M26-A7, C15 |
| Security and compatibility review | V01–V08, limitations, mandatory vs optional targets and blockers | §7 |
| Independent extension/defect evidence | Baseline, mutation diff, unchanged tests, failed/passed outputs, restoration and no-AI diagnosis | M26-A8, §8 |
| Practice and defense | Initial independent answers, corrections, reattempts, defense and reviewer observations | §§3,8 |
| AI use and source/version record | Scope of assistance; source release, PEP/tag where relevant, access date and runtime observations, known limits | §§8,9 |
| Completion and remediation record | Individual gate statuses, score, unresolved issues, reviewer and next decision | §§10–12 |

For each observation label **Expected**, **Observed**, **Documented**, **Inferred**, or **Not verified**, as appropriate. A source/version register documents language/API claims and implementation-specific observations; an official reference is not proof of an actual test run. Include exact environment and commands, source version/commit/hash, timestamp and relevant output. Distinguish a CPython-specific observation from a Python-language guarantee. Never cite another student's log as your own. Where evidence conflicts with an expectation, investigate and retain both before revising the expectation.

## 10. Provisional scoring and non-compensatory decision

The category roadmap proposes six dimensions, each scored 0–3, with at least 15/18, no dimension below 2 and no unresolved critical security/correctness issue. The table below adapts those dimensions to this module's scope; Module 24 migration and Module 27 interpreter-internal or instrumentation tasks are not newly imposed here. The category-wide rubric and actual stage requirements remain separate. Use the module rubric as a provisional learning tool until approved governance is confirmed. Apply all lesson and project thresholds in their own contexts; never average unlike rubrics.

| Score | Anchor |
|---|---|
| 0 | No usable evidence or unable to explain. |
| 1 | Can reproduce a guided example but not independently implement/justify the normal case. |
| 2 | Independently implements the normal case and explains the mechanism; relevant mandatory edge and safety evidence is evaluated separately. |
| 3 | Also handles edge cases, verifies claims independently, and justifies trade-offs with reproducible evidence. |

| Dimension | Module-specific evidence | Score 0–3 |
|---|---|---|
| D1 — Language and version reasoning | C01–C08, actual syntax/API/runtime observations, distinguish guarantees and unsupported configurations | — |
| D2 — Dynamic design and maintainability | C04–C08, C14–C15, M26-A2/A4/A7, explicit alternative and ADR | — |
| D3 — Security and correctness | C02–C03, C11–C14, M26-A1–A6, all veto reviews | — |
| D4 — Runtime comprehension | Trace class vs instance and parse/compile/execute; C07–C10 and C11 namespace behavior | — |
| D5 — Tool use and lifecycle | Inspect/static lookup/signature checks, registry and AST lifecycle, actual logs and bounded resources | — |
| D6 — Evidence and independent defense | C16–C17, M26-A8, practice, repair, defense, compatibility and AI verification | — |
| **Total** | **Suggested readiness threshold ≥15/18; each ≥2** | — /18 |

Do not score missing evidence as a pass; use zero only when scoring an assessed absence, and retain Pending/Blocked status in the actual gate record. A score is only calculated when all six scores are present. Use the proposed numerical target for provisional readiness, not as an independently approved stage requirement. Example: six scores of 3 total 18/18, but a missing mandatory negative parser test still blocks progression. A total of 15 with one score of 1 (for example 1, 2, 3, 3, 3, 3) is insufficient because the per-dimension minimum is not met. These arithmetic examples are not learner results.

### 10.1 Decision checklist (all mandatory unless explicitly stated)

- [ ] R01–R07 prerequisite and environment checks Pass.
- [ ] All 11 original lesson mastery records Pass, including applicable local thresholds and mandatory questions.
- [ ] C01–C17 theoretical and practical competence Pass at the specified depth.
- [ ] All eight project acceptance criteria M26-A1–A8 Pass; project-specific proposed rubric recorded.
- [ ] V01–V08 security/correctness/compatibility and evidence integrity review Pass; no unresolved mandatory blocker.
- [ ] Practice questions completed, corrected and independently reattempted; applicable assessment conditions satisfied.
- [ ] Independent extension, controlled defect repair and defense Pass with actual evidence.
- [ ] Evidence index complete, including AI-use record and actual target support matrix.
- [ ] Provisional module rubric recorded and meets suggested threshold, or approved replacement applied and documented.
- [ ] Approved shared/stage governance and prerequisite requirements checked; any mandatory approvals obtained.

Optional: additional runtime/build/platform experiments not required for support, extended performance measurement, independent extra operation beyond the required extension, or optional metaclass implementation in the architecture comparison. Optional work does not substitute for mandatory conceptual understanding, testing, review or a supported-target claim. Document Not run/N/A with reason. Do not require expensive hardware or external infrastructure for the baseline.

## 11. Learning gaps, targeted revision and reassessment

For every Fail, Pending or Blocked item, record the exact gate ID, evidence, gap classification, root cause (or uncertainty), next action, owner, dependency, and reassessment condition. Do not prescribe repeating the entire module unless evidence establishes a broad prerequisite failure.

| Gap pattern | Targeted revision | Reassessment evidence |
|---|---|---|
| Misleading introspection or missing attribute behavior | 26.01–02, descriptors and hooks in Module 13 | New property/lookup fixture; predicted vs actual behavior; safe mutation and rejection tests |
| Lost args, metadata, exception, async or shared-state contract | 26.03 and relevant concurrency/typing prerequisites | Independently repair wrapper; forwarding, cancellation and state tests on fresh variation |
| Class identity or hook ordering confusion | 26.04–07; MRO/descriptor prerequisite | Trace new class event sequence, solve a compatible inheritance case, explain simpler alternative |
| AST traversal, missing locations or parse/compile confusion | 26.08 | New fixed synthetic source, nested visitor and transformation checks; compile-only validation |
| Unsafe dynamic execution or schema/permission bypass | 26.09–10, Module 17 | Paper threat model; safe replacement, negative requests and zero dispatch before acceptance |
| Duplicate replacement, live proxy or hidden global state | 26.05, 26.11 and project registry milestone | Two instances, duplicate identity and independent snapshot tests, ADR update |
| Weak tests, copied solution or unverifiable evidence | Testing/review prerequisites and §§6–9 | New independent task, unchanged-test mutation, full regression, honest evidence log |
| Unavailable runtime/dependency/governance | Module 24 compatibility, module README and shared standards | Obtain required tool or document approved scope change; rerun exact required checks and retain actual results |

Reassessment procedure: preserve the failed attempt; study only affected concepts; implement a new variation independently; write predicted results and test before consulting an answer; rerun failed tests and full affected regression suite; update evidence and reviewer decision. Rerun dependent gates when a shared component or contract changes. For a mandatory blocker, identify what would unblock it; until evidence is obtained, do not mark Pass. A changed support policy requires explicit authorization and must not erase known failures. If repeated failures persist, return to the relevant earlier prerequisite and seek review rather than lower the threshold.

## 12. Completion record and progression

Complete this record only after actual assessment. A learning candidate may be technically ready while official progression remains blocked by governance or missing mandatory evidence. Record unresolved failures even if another dependency is also blocked.

| Field | Learner / reviewer entry |
|---|---|
| Learner identifier (minimal, local) | — |
| Date, reviewer or self-review label | — |
| Source revision and test revision | — |
| Actual interpreter/build/OS and supported targets | — |
| Prerequisite checks accepted | — /7 |
| Numbered lesson records accepted | — /11 |
| Competencies accepted | — /17 |
| Project acceptance | — /8 |
| Veto review | — /8 |
| Project-specific proposed score / approved alternative | — /100 or specified policy |
| Module provisional score / approved alternative | — /18 or specified policy |
| Practice, independent repair and defense | Pending |
| Outstanding Fail/Pending/Blocked items with evidence links | — |
| Approved stage/shared governance availability | Pending |
| Optional work and unverified configurations | — |
| Technical learner readiness | Pending |
| Official progression authorization | Pending |
| Next action and review date | — |

Decision rules: if any mandatory assessment fails, learner readiness is not accepted (Fail; also list blockers). If no known failure exists but mandatory evidence cannot be obtained, mark Blocked. If required evidence is simply not yet submitted, mark Pending. If all technical conditions are accepted and provisional or approved scoring conditions satisfied, record technical readiness Pass, while separately recording any unresolved official governance requirement. Only record module completion and progression when all applicable mandatory evidence, prerequisites and approved governance have been satisfied; never mark learner completion based on author-generated material. If the official standard is unavailable, official progression remains Blocked until it can be checked.

When accepted, update the original Stage 1 progress tracker with evidence references, actual support policy and remediation status. Continue to `27-CPython-Internals-and-Runtime-Behaviour/` only after Module 26 and Module 27 prerequisite requirements are met. The next module will investigate compilation, bytecode, interpreter internals and runtime instrumentation; those are not required production implementations in this module. Whole-stage progression additionally requires the original stage gates and projects. The next scheduled content file in this module is [practice-questions.md](practice-questions.md); it is a separate authoring task, not permission to mark the learner complete.

**Initial learner decision: Pending — no assessment evidence has been submitted.**
