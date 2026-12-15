# Online Assessment Review Template

**File F08/15 — Shared Standards and Templates**  
**Parent discipline:** `02-Python Programming & DSA/`  
**Parent stage:** `02-Data Structures & Algorithms/`  
**Module:** `00-Shared_Standards_and_Templates/`  
**Schema:** F08 v1.0 (proposed curriculum practice standard)  
**Audience:** Beginner DSA learner with foundational Python knowledge; revisit during timed practice and final interview readiness.

## 1. Purpose, scope, prerequisites and learning outcomes

An online assessment (OA) is an evaluation conducted through a digital environment. In this file, the focus is on algorithmic coding assessments, where a learner must solve problems according to defined input/output contracts, execution limits and assessment rules. A review is the structured investigation performed after an authorized attempt to determine what happened, why it happened, how to improve the solution and whether the improvement transfers to a fresh task.

Suppose you write a correct algorithm that compares every pair in a list. It passes the examples, but the evaluator reports that it took too long. The result is valuable information, not a complete diagnosis. You must establish whether the issue is growth in the number of comparisons, excessive parsing, a loop that fails to terminate, or another cause. A useful review connects the observation to a reproducible investigation and a subsequent independent attempt. It does not attempt to obtain confidential test inputs or reproduce a proprietary assessment without permission.

### 1.1 Position in the curriculum

```text
02-Python Programming & DSA/
└── 02-Data Structures & Algorithms/
    └── 00-Shared_Standards_and_Templates/
        └── online-assessment-review-template.md
```

F08 defines the reusable review record and workflow. It is not the full online-assessment teaching module, a platform emulator, a collection of employer questions, or an employer-specific scoring policy. At entry you should understand the method on simple examples. Later modules teach specific algorithms and debugging techniques.

### 1.2 Prerequisite readiness

The following numbers refer to modules in `01-Programming & Computational Thinking/`.

| Upstream owner | Reuse here | Readiness check |
|---|---|---|
| 01 Computational Thinking and Program Design | Contracts, pseudocode, invariants and traces | State the required answer for an empty list and explain a small trace. |
| 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Indexing, collections, control flow, return values | Explain the difference between returning a Boolean and printing it. |
| 05 Problem Solving Collections and Algorithmic Habits | Basic cost and collection selection | Contrast one scan and pair enumeration. |
| 06 Exceptions Validation and Resource Management | Exception causes and boundary validation | Identify why indexing beyond the end raises an exception. |
| 07 Text Files Structured Data and CLI Programs | Text parsing, standard streams, exit codes | Parse a short whitespace-separated string and format its answer. |
| 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Known-answer tests, minimal reproduction and regression | Reproduce and isolate a small failing case. |
| 14 Standard Library Toolkit; 21 Profiling Memory and Runtime Performance | Timers, seeded data, allocation measurement | Distinguish seconds from bytes; identify what a measurement includes. |
| 17 Secure Python Coding; 23 Code Reading Refactoring and Code Review; 24 Modern Python Language Features and Version Compatibility | Data handling, independent defense, version constraints | Identify sensitive artifacts and record the actual interpreter version. |

If a check fails, revise that owner topic rather than replacing it with an OA trick. Entry orientation requires no graph, greedy or dynamic-programming mastery. The earlier shared templates introduce the appropriate evidence conventions.

### 1.3 Downstream ownership

| DSA owner | Application of F08 |
|---|---|
| `00-Stage-3-Overview/` | Initial awareness, readiness and practice planning; the original Stage-3 label is preserved. |
| `01-Complexity-and-Big-O/` | Cost models, worst-case budgets, TLE versus MLE and Python overhead. |
| `02-Coding-Interview-Method-and-Correctness/` | Requirements, proof, baseline-to-optimization and systematic debugging. |
| `03-Python-Interview-Coding-Toolkit/` | Python collections, operation costs and implementation idioms. |
| Modules 04–32 | Apply the review method to each learned pattern or applied algorithm without prematurely demanding advanced knowledge. |
| `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | Recognize applicable methods under mixed and unseen constraints. |
| `34-Online-Assessments-and-Implementation-Debugging/` | Primary teaching owner of OA formats, parsing, triage, boundary failures, resource diagnosis, timed practice and integrity. |
| `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | Use F06 separately to evaluate live explanation and follow-up defense. |
| `36-Company-and-Role-Specific-Interview-Preparation/` and 37 practice bank | Select authorized relevant practice, track recurring errors and avoid assuming company requirements. |
| `38-DSA-Capstones-and-Final-Interview-Readiness/` | Link independent timed assessment, corrective work, unseen retest and final readiness evidence. |

Module 34 has four instructional groups: formats/I/O/triage; boundaries and implementation debugging; differential/adversarial/resource testing; and timed practice/integrity. Its project `01-timed-online-assessment-with-hidden-tests.md` is an appropriate later context for this record. Hidden tests in an authorized local practice project are evaluator-owned checks, not material to extract from a real platform. Follow the module's actual completion gate when available; F08 does not override it.

### 1.4 Observable learning outcomes

| ID | Competency | Required demonstration |
|---|---|---|
| O1 | Identify allowed resources, format and constraints | Complete an authorized preflight record and distinguish unknown permissions from permitted ones. |
| O2 | Allocate time and triage questions | Create a feasible schedule with a review reserve and a documented switching rule. |
| O3 | Classify failures without unsupported causal claims | Classify sample observations and propose discriminating checks. |
| O4 | Reproduce and diagnose a defect | Use an original valid input, expected result and isolated experiment. |
| O5 | Analyze resource failures and trade-offs | Derive costs and separate local work counts, timing, memory and judge results. |
| O6 | Verify a correction and retain regressions | Supply independent known answers, a regression, and additional relevant checks. |
| O7 | Complete a compliant review and reassess | Produce a traceable record and a fresh, independent timed attempt with a progression decision. |

The initial orientation introduces these competencies on a small task. At later gates, demonstrate them using unfamiliar tasks at the required level. An authored example is not a learner result.

## 2. Fundamental concepts and assessment integrity

### 2.1 Understand the assessment contract

There are two common coding formats. In a **function-only** task the harness calls the required function with arguments and checks its return value or documented side effects. The function name, signature and type of result matter. In a **standalone program** task you read the prescribed input stream and write the prescribed output. A correct core algorithm may still fail if its interface is wrong. Some tasks have custom checkers, interactive protocols, multiple valid answers or scoring rules; those formats must be read separately rather than assumed.

| Concern | Function-only | Standalone program |
|---|---|---|
| Input | Parameters provided by harness | Text or other specified input format |
| Output | Return value and documented mutation | Required output stream |
| Common error | Returning `None` after printing the answer | Correct computation but extra labels or missing lines |
| Tests | Invoke function directly and check contract | Check parsing, core logic and complete formatted output |
| Environment | Harness and allowed imports | Process startup, parsing, algorithm, output and allowed libraries |

A statement may guarantee valid input. Do not invent behavior for inputs outside that contract or impose a different validation policy on the judge. Local public-boundary validation is useful when explicitly part of the teaching contract. Extra validation, copying and parsing may alter resource usage.

### 2.2 Understand the three different budgets

- **Assessment duration:** the human-facing countdown (for example, 20 minutes). It includes reading, reasoning, coding, testing and submission as defined by the organizer.
- **Execution time limit:** how long a submitted program or function may run under the evaluator's measurement policy. It may use CPU time, elapsed time or another defined scope. It is not the assessment countdown.
- **Memory limit:** a resource allowance measured by the evaluator. It may count the whole process or another defined scope; auxiliary-space complexity alone does not specify the measured bytes.

Also check input bounds, output size, allowed attempts, library versions, supported languages, and how scoring is calculated. A score can reflect test weights, partial credit or other criteria; a fraction of passed cases is not necessarily the official score. Record the score and denominator only if visible and permitted. Do not infer a hiring threshold from a practice result.

### 2.3 What a judge result does and does not mean

A judge is a system that evaluates a submission according to configured rules. Conceptually it may build or load code, execute it with test data under limits, compare observable output and produce results. This sequence is an illustrative model, not a universal platform architecture. Evaluation can stop after a failure, aggregate multiple outcomes, or apply a specialized checker. A failure status is evidence of an observed outcome within that system; it does not necessarily reveal all other defects.

Public samples demonstrate format and selected behavior. They rarely establish correctness for every permitted input. Hidden cases are deliberately unavailable to the learner; design independent tests from the public specification rather than trying to acquire those cases. An accepted result establishes success under the tested evaluation conditions, not a mathematical proof or universal resource guarantee.

| Normalized label | Meaning | First independent check |
|---|---|---|
| Compile/syntax error (CE) | Code could not be prepared or parsed as required. Python syntax errors may be surfaced differently across platforms. | Check syntax and supported version; verify signature and imports. |
| Runtime error (RE) | Execution failed or terminated abnormally according to evaluator rules. | Reproduce on a small valid input and inspect exception and state. |
| Wrong answer (WA) | Observable result failed the check. | Compare expected and actual for an original known-answer case. |
| Time limit exceeded (TLE) | Evaluator execution allowance exceeded. | Inspect termination and growth; separate computation from input/output. |
| Memory limit exceeded (MLE) | Evaluator memory allowance exceeded. | Estimate peak live data, copies, stacks and output; measure relevant scope safely. |
| Presentation/format error | Result representation or protocol mismatched; may instead appear as WA. | Test exact required lines, separators, order or return type. |
| Output limit exceeded | Excessive output under the evaluator's configured limit. | Check output loops, debugging prints and output bound. |
| Incomplete/no submission | No completed attempt or submission confirmation; not necessarily a judge verdict. | Review human time allocation and submission status. |
| Accepted/pass | Evaluated checks passed under that configuration. | Preserve permitted outcome; review proof, cost and independent transfer. |
| Platform/judge issue | A reported infrastructure or evaluator failure, distinct from a proven code bug. | Preserve permitted error metadata and use official support. |

Always retain the permitted raw label separately from your normalized category. Do not guess whether an unseen failing case involved duplicates, overflow or another special input. A local counterexample is an original example, not the platform's hidden case. A timeout also does not establish that the output produced before termination would have been correct.

### 2.4 Permissions are part of the contract

Before starting, establish what is authorized: language, editor, notes, official documentation, internet, collaboration, AI assistance, use of local execution, test recording, copying, retention and sharing. Real assessment conditions differ. When rules are unclear, use the official organizer or support channel; do not assume permission. Obtain approved accommodations before starting when needed, and record only the functional arrangement that affects the assessment, not sensitive personal details.

For a curriculum no-assistance assessment, do not use AI, hints, answer sheets, outside solution search or another person's implementation. A permitted tool does not necessarily make an attempt independent for curriculum purposes; record both compliance and assistance separately. If a real assessment explicitly authorizes a tool, follow the organizer's exact scope; still label its use and complete a separate no-AI curriculum exercise before claiming independent competence.

Never circumvent proctoring, retrieve hidden input or expected output, access another candidate's work, or send restricted statements, invite links, credentials, proprietary code, screenshots or test logs to external tools. Do not retain restricted material merely because it appeared on screen. After the assessment, use only permitted feedback and your own original analogous exercises. If retention itself is prohibited, keep only allowed general learning notes or no record at all. Do not evade a restriction by paraphrasing content that remains confidential. A redacted local ID is preferable to a personally identifying account or invitation ID. Report technical failures through authorized channels, not improvised workarounds that violate rules.

## 3. Step-by-step assessment and review workflow

### 3.1 Before the assessment: preflight

1. Identify whether the attempt is an original local exercise, authorized practice platform task, or actual assessment. Confirm the current rules and time window.
2. Verify the allowed language/runtime, editor and dependencies. If the target Python version is not known, mark it pending; avoid version-dependent syntax until confirmed.
3. Identify the interface, time/memory budget and input sizes when disclosed. For a multiple-question assessment, distinguish per-question execution limits from the global countdown.
4. Check the authorized environment, accessibility arrangements and submission mechanics in advance. Use official support if there is a problem.
5. Establish evidence boundaries: what may be written, copied, retained or shared. Do not create recording or screenshots without permission.
6. Set time allocation and a stopping/switching rule. For practice, select tasks at a difficulty appropriate to completed modules.

### 3.2 During an authorized attempt: read, derive, implement and verify

Start with the desired output, not a memorized pattern. Identify whether the question asks for existence, count, optimum, order or a witness. Read the permitted range, duplicates, ordering, mutability and invalid-input guarantees. Check if multiple test cases are present. Write down only permitted notes.

Derive a simple baseline and estimate its costs at the upper bound. Identify unnecessary repeated work and select a candidate only when its prerequisites hold. For example, binary search requires an appropriate ordering or monotone predicate; a nonnegative-sum sliding window cannot automatically be used for arbitrary signed values. Do not force an algorithm just because the problem resembles a familiar exercise.

Implement the smallest complete correct approach that fits the known constraints. Keep names clear, preserve input when required, and check termination and index boundaries. Test smallest, normal, extreme, repeated and adversarial families **where those are valid**. If a task excludes empty lists, do not claim an empty input is an evaluator counterexample. If only one output among many is required, verify the actual output property, not arbitrary literal order.

For a 20-minute single-task practice, one proposed plan is:

| Phase | Minutes | Checkpoint |
|---|---:|---|
| Read and clarify from specification | 3 | Contract and constraints understood |
| Baseline, candidate and cost | 4 | Chosen method justified |
| Implement | 7 | Complete runnable function or program |
| Test and correct | 4 | Boundary and known-answer checks |
| Final review and submission | 2 | Format, imports, debug prints and status |
| Total | 20 | Human-facing duration, not execution allowance |

For a 60-minute three-question practice, an illustrative alternative is 5 minutes initial scan, 12/18/20 minutes for three attempts and 5 minutes final review. Adjust based on permitted navigation, question weights, partial credit, difficulty and your progress. If no justified candidate is available after the planned reasoning checkpoint, use the remaining time deliberately: reconsider a baseline if it can earn authorized partial credit, or switch only if allowed. If submission locks a question or navigation is restricted, follow those rules instead. Do not treat speed alone as competence.

### 3.3 After the assessment: separate observations from hypotheses

Use the following causal workflow.

```text
Allowed observation / verdict
    -> contract and attempt revision
    -> hypothesis (one or more possible causes)
    -> original local reproduction and expected result
    -> isolate cause under explicit conditions
    -> correct implementation or strategy
    -> retain regression + verify additional cases
    -> compare costs and resources where relevant
    -> fresh independent timed reassessment
    -> update error log and readiness record
```

A **symptom** is observed behavior, such as an exception. A **hypothesis** is a proposed explanation, such as a last-index access. A **local confirmed cause** is supported by a controlled reproduction that connects the cause to the symptom for a specific artifact and input. A **target-confirmed cause** needs evidence from the actual authorized target configuration; local confirmation alone is insufficient. A contributing factor (for example, no singleton test) can explain why a bug escaped detection without being the line that caused it.

Record competing explanations when evidence is weak. For a timeout, a large number of comparisons is plausible; a parser that blocks waiting for more tokens is another possibility. A bounded experiment can isolate one mechanism without asserting it explains a hidden evaluator result. If the real submission cannot be retained, construct a new original analogous example using general concepts only. If no evidence can be collected, mark the diagnosis pending or not assessable instead of inventing a reproduction.

### 3.4 Evidence and status rules

Use a stable OA ID and a separate problem ID. An OA may contain several problem records and each may have several immutable attempt revisions. Link F02/F04/F05/F12 rather than duplicating entire proofs, code and tests in the review. A local reproduction may have a different problem ID if the contract differs. Never silently overwrite the original failed artifact or redefine its contract to make it appear correct.

| Label | Meaning |
|---|---|
| Observed | Recorded directly from permitted feedback or local execution. |
| Simulated | Invented solely for instruction; not an actual learner or employer outcome. |
| Derived | Mathematically justified under a stated model. |
| Hypothesis | Candidate explanation not yet confirmed. |
| Confirmed locally | Reproduced on an identified local artifact and input. |
| Pending | Missing evidence; specify owner and next check. |
| N/A + reason | Field does not apply to this scope. |

Use record statuses `draft`, `checked`, `blocked`, `approved` in accordance with F01. Checked means the record was inspected; approved requires the actual applicable evidence and authority. An honest completed review may have an unresolved target cause. That does not certify the target result or justify an overall readiness pass. Where a critical local failure remains, the progression decision must reflect that failure.

For executed evidence, include environment, revision or code hash, command, expected and observed results. For hypothetical data use labels, not a fabricated commit, machine, timestamp, reviewer or score. Record any assistance and permissions. Store only allowed materials in a learner-controlled practice location such as `practice/OA-PRACTICE-01/` (optional, not a curriculum tree modification). If a needed artifact cannot legally be retained, record the restriction and use original practice evidence if allowed. Avoid publishing confidential material in version control, even a private repository if retention is prohibited.

## 4. Failure diagnosis and engineering trade-offs

### 4.1 Syntax, runtime and boundary failures

A syntax failure concerns the program's structure or compatibility with the execution environment. A runtime failure occurs when execution encounters an invalid operation or another abnormal condition. Keep them separate from wrong answers: a valid program can execute to completion and still implement the wrong specification.

Use a short valid input to isolate the failing state. Suppose a loop visits indices `0` through `n - 1` and reads `values[i + 1]`. At `i = n - 1`, the attempted index is `n`, which is outside a list of length `n`. For `[7]`, the first access to index 1 already fails. Changing the range to `range(n - 1)` prevents that access for adjacent comparisons, but does not establish that adjacent comparisons solve the original problem. Fix the algorithm and the interface contract, not only the exception.

Other common issues include division by zero, uninitialized local variables, unexpected mutation or aliasing, recursion depth, invalid state transitions, and unsupported imports. For an exception, inspect the traceback in an authorized local environment and identify the first relevant frame in your code. Recreate the smallest input that reaches it. Test the corrected behavior and preserve the regression. Do not blanket-catch exceptions and return a plausible-looking default; doing so hides the defect and changes the contract.

### 4.2 Wrong answers and hidden-case strategy

Generate tests systematically from the problem's own domain:

| Input family | What to investigate |
|---|---|
| Empty or minimum size (if legal) | Initialization, vacuous conditions, base cases |
| Singleton | Off-by-one errors and accidental self-comparison |
| All equal, duplicates separated or all distinct | Frequency assumptions, equality, early return |
| Zero, negative, positive and allowed extrema | Sentinel collisions, sign assumptions and arithmetic |
| Sorted, reversed and arbitrary order | Unsupported ordering assumptions |
| First/last possible match, no match | Search boundaries and termination |
| Multiple cases or repeated calls | Forgotten state reset and accidental global state |
| Large but safely bounded instances | Growth, copies and resource trade-offs |

Write expected results independently of the candidate. Apply F04 for a brute-force oracle, exhaustive small domains, seeded random tests, valid counterexamples and regression cases. An oracle can itself be wrong, so verify known answers separately. For tasks allowing multiple correct outputs, use a checker that validates the required properties. For floating-point answers, use the task's stated error tolerance, not arbitrary rounding. Review candidate assumptions against F02 and F10; a case that violates the input contract is not a counterexample to the algorithm under that contract.

Example: a method checking only neighbors returns false on `[2, 4, 2]`, even though indices 0 and 2 have equal values. The assumption of adjacency is not guaranteed in unsorted input. This is a valid original counterexample, not a prediction about the evaluator's hidden tests. Correct it with a valid set scan or another candidate whose conditions fit the problem. Retest both normal and boundary cases, not just the one failure.

### 4.3 Time limit exceeded (TLE)

First determine whether the algorithm must terminate. A loop with no progress on a certain branch can run indefinitely even for tiny inputs. Trace its state; for a finite scan, the unprocessed element count should decrease on each continuing iteration. For recursion, check the base case and decreasing measure. Fix a termination failure before measuring speed.

Next, derive the cost under a stated model. If a length-n list has no repeated values, pair enumeration makes:

```text
(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2 comparisons.
```

For n = 100,000 this is 4,999,950,000 pair comparisons. A set scan on all-distinct inputs instead invokes membership and insertion once per element, taking expected Theta(n) time under expected constant-time hash operations, amortized growth and bounded-size key costs. It uses O(n) extra entries. These are algorithm-model claims, not seconds. Hash collisions and large integer costs can change the actual time behavior; see F05.

| Investigation | Evidence | Candidate action |
|---|---|---|
| Nontermination | Trace with a branch that does not progress | Establish loop progress or recursive base case |
| Repeated scans | Derived operation count and controlled size changes | Use a suitable lookup, preprocessing or incremental state |
| Unnecessary sorting | Count sorting calls and check whether order is required | Remove redundant sorts or sort once if permitted |
| Excessive I/O | Compare parsing/output time with core time under the same inputs | Use a suitable input strategy and remove unnecessary output |
| Expensive copies or library calls | Inspect slicing, conversions and call scope | Avoid repeated materialization while preserving semantics |
| Environment difference | Record version, limit scope and workload | Reproduce in an authorized comparable environment when available |

Do not use a universal operations-per-second rule. Python call overhead, memory locality, integer size, hash behavior, hardware and measurement policy can affect timing. A count of 100,000 membership calls is not a count of 100,000 CPU instructions. Compare representative input families, preserve correctness, and measure using F03 when a resource decision depends on actual performance. Stop at safe local sizes; there is no educational need to run billions of comparisons or to force machine failure.

### 4.4 Memory limit exceeded (MLE)

Ask what is live simultaneously. Space complexity is a growth model, while an actual memory limit is a measured allowance. The input, result, temporary copies, recursion frames, lookup structures, interpreter, libraries and allocator behavior can contribute to the process footprint. A function can have O(1) auxiliary space and still exceed a tight whole-process cap if the input alone is too large.

For example, imagine a hypothetical teaching budget of 256 bytes for *additional element-reference slots only*. A copy of 100 references at an assumed 8 bytes per reference needs 800 bytes of slots, exceeding that model budget before object and container overhead. This is arithmetic, not a measurement of Python lists or an actual MLE. Use such paper budgets to reason safely about alternatives. Do not allocate objects until the host runs out of memory.

| Possible cause | Investigation | Trade-off to evaluate |
|---|---|---|
| Full input copies or slices | Inspect peak simultaneous copies | Reuse input only if mutation and aliasing policies permit |
| Large hash tables | Count distinct stored keys and measure allocation scope | Expected faster lookup versus memory; exact semantics required |
| Recursion | Bound maximum live call depth | Iteration may help but its explicit stack also needs space |
| Dense DP table | Count states, transitions and retained rows | Rolling storage if dependency and reconstruction requirements permit |
| Unbounded retained history | Inspect data lifecycle and references | Release unused state or use a bounded representation |
| Bulk parsing | Check text buffer, token list and converted list coexisting | Streaming or incremental parsing when format permits |
| Large output | Bound required output and its materialization | Stream valid outputs when allowed; cannot remove required results |

Python allocation tracing is useful for comparing traced allocations, but it does not measure the whole process RSS or device memory. Input allocated before tracing is excluded from that experiment. Total memory under a judge policy may require a different measurement. Keep timing and memory experiments separate when instrumentation changes performance. A measured local peak is not proof of compliance with an undisclosed judge cap. If both time and memory budgets cannot be met with known methods, mark the decision unresolved; do not silently weaken an exact result to an approximate result.

### 4.5 Format, incomplete attempts and platform issues

A correct algorithm can be wrapped incorrectly. If an original task specifies `YES` or `NO` on one line, `Answer: True` is not the specified representation. If a function must return a Boolean, printing it without returning changes the observable contract. Multiple cases may require one output per case in order; reset per-case state. A checker may tolerate some whitespace or accept multiple valid representations, so apply its actual rule rather than assuming every extra space is fatal. Remove unauthorized or extraneous debug output from the submitted interface.

An incomplete attempt may instead be a planning or environment issue. Record which checkpoint was missed, how long was spent on requirements versus implementation, whether a submission was confirmed and what feedback is visible. If internet or editor failure interrupts an assessment, use the permitted support mechanism and record only allowed metadata. Do not label a platform problem as an algorithm bug without evidence, or a missed deadline as a TLE. The corrective action for incomplete time management is often a more appropriate practice schedule, not an optimization of the algorithm itself.

### 4.6 Decide when to stop diagnosing

A review does not require chasing every theoretical cause. Prioritize a known correctness defect, then a demonstrated resource bottleneck, then optional refinements. Small exercises can use a concise review with one linked regression. High-impact, recurring or resource-sensitive tasks need a deeper packet. When a target verdict cannot be reproduced with permitted evidence, record the limitation, test the most plausible general mechanisms locally, and move to a fresh authorized task. The goal is improved transferable ability, not reverse engineering a grader.

## 5. Reusable blank online assessment review template

Copy this schema for each authorized assessment. Keep the shared file unchanged. `R` means required (use `N/A + reason` when genuinely inapplicable); `O` means optional. If a required value is not known, write `Pending + owner + next check`. A field marked required does not grant permission to retain restricted content. Redact or omit such material and record the restriction only if permitted. Repeat the per-problem section for every reviewed problem and preserve attempt revisions. Use a new attempt ID for every reassessment.

```markdown
# Online assessment review — <local OA ID>

## A. Identity and evidence policy
- R: OA ID / date or permitted date granularity:
- R: Schema version / author / record status:
- R: Scope (original local / authorized public practice / real assessment):
- R: Evidence type (observed / simulated / mixed, label each result):
- R: Organizer or authorized source reference (redacted if necessary):
- R: Rules and permission verification / unresolved rules:
- R: Allowed resources (language, editor, notes, internet, AI, collaboration):
- R: Actual assistance used / independence status:
- R: Retention, sharing and confidentiality boundaries:
- R: Integrity status (compliant / unresolved / noncompliant; evidence):
- O: Reviewer / permitted feedback / approved accommodations affecting conditions:

## B. Assessment environment and plan
- R: Assessment duration / number of tasks / navigation and submission rules:
- R: Interface type(s) / input and output requirements (allowed summary only):
- R: Allowed interpreter/libraries / actual version or pending:
- R: Execution time and memory limits / units / measurement scope:
- R: Scoring rules and visibility (or pending):
- R: Planned allocation, switching rule and review reserve:
- R: Actual time log, interruptions and submission status:
- O: Authorized score and denominator / platform feedback reference:
- O: Differences between target and local environment:

## C. Problem and attempt (repeat for each reviewed task)
- R: Local problem ID / attempt ID / date / revision:
- R: Permitted category or original task contract / constraints:
- R: Baseline and selected method / reasoning:
- R: Cost model, time and space bounds / assumptions / F05 reference:
- R: Code/test/proof references if permitted / unavailable-artifact reason:
- R: Visible result (raw wording if permitted; otherwise allowed summary):
- R: Normalized failure category / scope of failure:
- R: Known facts and explicitly unknown information:

## D. Diagnosis and local reproduction
- R: Hypothesis ID(s) / explanation / alternative causes:
- R: Original reproduction ID / contract / permitted input:
- R: Expected behavior and independent basis:
- R: Actual observed behavior or pending:
- R: Minimal counterexample / trace / reproduction method:
- R: Evidence path, code hash or commit, environment and command (for executed work):
- R: Local confirmed cause or pending / target cause status separately:
- R: Contributing factors / limits of inference:

## E. Correction and verification
- R: Change and rationale / revised attempt or artifact ID:
- R: Proof or contract check / F02 reference:
- R: Known-answer, regression and new cases / F04 and F12 evidence:
- R: Results and failures retained / execution details:
- R: Updated costs and assumptions / resource budget assessment:
- R: Benchmark reference if relevant / pending target validation:
- R: Unresolved issues / accepted limitations (do not waive critical failures):

## F. Remediation and fresh assessment
- R: Gap / linked F15 error ID / owner module:
- R: Corrective task / observable acceptance criterion:
- R: Reassessment task type, conditions, time and due date:
- R: Fresh attempt ID / assistance / result / evidence or pending:
- R: Independent competency and integrity decision:
- R: Progression decision / F13 reference / next action:
- O: Reviewer's feedback / later F06 or role-plan link:
```

### 5.1 What each section accomplishes

A establishes authority and evidence boundaries. Do not proceed with prohibited actions even if they would improve the record. B separates the human schedule from execution budgets and records the conditions necessary to interpret results. C preserves the actual attempt and visible outcome without inventing hidden feedback. D is the central diagnostic section: an explanation is credible only to the extent supported by the reproduction and evidence. E connects the fix to a proof, tests, cost and any still-unverified target budgets. F closes the learning loop: a revised known solution is not evidence of independent transfer until a fresh attempt is assessed.

Optional reviewer or feedback fields can improve consistency, but no reviewer should be invented. The review does not use F06's 24-point live interview scoring scale by default. Use the actual permitted assessment score when available and the F13 competency rubric when appropriate; they measure different things. For a partially completed or restricted assessment, mark what could not be evaluated. Never calculate a readiness percentage by counting unknown fields as passes.

### 5.2 Integration with shared files

| Companion | Application |
|---|---|
| F01 `README.md` | Shared status, IDs and evidence conventions. |
| F02 `algorithm-template-and-correctness-proof-template.md` | Contract, invariants and termination after correction. |
| F03 `applied-algorithm-benchmark-template.md` | Fair measurement and resource decision, not a universal runtime claim. |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent reference, counterexamples and regression. |
| F05 `complexity-and-constraint-analysis-template.md` | Cost assumptions, worst-case work and memory budgeting. |
| F06 `interview-mock-scorecard-template.md` | Separate live-coding evidence and follow-up defense. |
| F07 `lesson-teaching-and-practice-standard.md` | Prerequisite remediation and guided-to-independent practice. |
| F09 `original-to-redesigned-migration-register.md` | Curriculum administration only; not a normal OA attempt record. |
| F10 `pattern-recognition-and-counterexample-template.md` | Pattern conditions and rejected candidates. |
| F11 `problem-record-and-source-attribution-template.md` | Problem ID, source permissions and attempt history. |
| F12 `python-reference-implementation-and-test-template.md` | Versioned implementation and tests. |
| F13 `readiness-rubric-and-remediation-template.md` | Competency gates and progression. |
| F14 `role-specific-preparation-template.md` | Verified role relevance, not assumptions about company assessment rounds. |
| F15 `spaced-repetition-and-error-log-template.md` | Recurring errors, corrective tasks and delayed retrieval. |

At the time a shared file is not yet authored, use the relevant proposed field schema provisionally and reconcile it later. Do not claim that a future companion has already been implemented.

## 6. Completed representative review — OA-PRACTICE-01

This is the roadmap's **simulated** online-assessment scenario using the original `DSA-DEMO-001` duplicate-detection problem. The assessment, learner attempt, time allocation and reported verdict are fictional teaching data. The local diagnostic lab in Section 7 is actual executed evidence; the historical F03 benchmark is a separately measured local example. Neither is a real judge reproduction.

### A. Identity and evidence policy

| Field | Recorded value |
|---|---|
| OA ID / date | `OA-PRACTICE-01` / illustrative day 0 (no real sitting) |
| Schema / author / status | F08 v1.0 / instructional example / checked as example only |
| Scope and source | Original local task, `DSA-DEMO-001`; no employer or proprietary statement |
| Evidence classification | Simulated OA; derived operation counts; separately observed local evidence |
| Rules | Hypothetical Python-only, no AI or external assistance during the 20-minute attempt; local original notes and code may be retained for the fictional practice setting |
| Actual assistance | No actual learner participated; independence unassessed |
| Retention and sharing | Original synthetic inputs only; no credentials, screenshots, confidential material or secret cases |
| Integrity | Simulated rules established; no real compliance or reviewer attestation claimed |

### B. Assessment environment and time plan

- One function-only problem; 20 minutes. Expected Boolean result, no mutation. No multiple-case parser required for this hypothetical judge.
- Input: ordinary Python list of exact integers, length n between 0 and 100,000 inclusive; no concurrent mutation. Empty and singleton are valid; negatives, zero and arbitrary order permitted. The cost model assumes bounded-size integer comparisons/hashes; no specific integer value cap was established by the roadmap.
- Hypothetical target language Python; specific interpreter, library versions, execution-time and memory caps and measurement policy are pending. There is no real target administrator. Before an actual analogous attempt, obtain these from the authorized rules. No official score or passing threshold known.
- Planned split: 3/4/7/4/2 minutes as in Section 3 (20 total). Illustrative actual split: read 3, derive 3, code 8, test 4, submit/review 2 (20 total). This is a simulated timeline, not a stopwatch measurement.
- Local diagnostic environment: see Section 7. Target-to-local environment equivalence is not established.

### C. Attempt and permitted outcome

Attempt ID `OA-PRACTICE-01-A01` (fictional). Method: enumerate pairs of indices i and j with i < j; return True on equal values and False after exhausting pairs. The baseline is logically correct under the specified contract because it checks every possible pair unless a duplicate is already witnessed. It has worst-case Theta(n²) time and Theta(1) auxiliary state under the bounded-size model; early duplicate inputs can finish in Theta(1) core work. The simulated result is **TLE**. No actual test count, judge log, score, measured execution time or hidden test input exists. Passing samples or a correctness verdict is not assumed. The instructional baseline in Section 7 is analogous code, not recovered submission code.

### D. Diagnosis and local reproduction

Hypothesis `H01`: quadratic work for distinct or late-duplicate inputs could cause the reported timeout. Alternatives: input validation overhead, nontermination or target environment issues; input parsing is not part of this fictional function-only core, but could matter for a different interface. The code structure and finite loops of the local baseline support a mathematical growth diagnosis. They do not identify what any hypothetical platform actually executed.

For n = 100,000, the maximum pair count is 4,999,950,000. The bounded diagnostic experiment in Section 7 uses n = 100 and a teaching budget of 200 comparisons. The 100 distinct integers need 4,950 comparisons if the scan completes; the instrumented function stops before comparison 201 and returns a local `work-budget-exceeded` label. The early-repeat list with the same size returns a duplicate after one pair comparison. This isolates repeated work and early termination, not elapsed-time failure.

Previously measured evidence from F03 (algorithm cores, CPython 3.13.5, all-distinct inputs, input setup outside timing):

| n | Brute-force median µs | Set-scan median µs |
|---:|---:|---:|
| 100 | 162.183 | 4.588 |
| 500 | 3911.426 | 19.092 |
| 1,000 | 15,221.013 | 39.355 |

These rounded observations belong to F03's prior local experiment, not a new benchmark in this file. Its full raw timing, environment and measurement scope are in `applied-algorithm-benchmark-template.md`. The n=1,000 distinct workload shows about 386.76 times as much median core time (using the rounded table values) for the baseline as the candidate. It does not establish the target's actual limit or performance at n=100,000. The same benchmark's peak traced allocations for n=1,000 distinct elements were 284 B versus 41,224 B (baseline versus set scan), excluding the already allocated input. That is not total memory. CPU isolation and target conditions are not established.

Diagnosis status: quadratic scaling of the analogous baseline is derived and supported by local evidence. The actual target cause is unassessable for the simulated verdict; any future real target diagnosis must remain pending until authorized evidence exists. No hidden inputs are inferred.

### E. Correction and verification

Candidate: scan a set of previously processed values. If the current value is already present, return True; otherwise insert it. After the scan, return False. Before each continuing iteration, the earlier elements are distinct and the set contains exactly those earlier values. A positive match proves duplicate existence; a normal exit proves no match. Finite iteration ensures termination. See F02 for the full proof. Preserve the ordinary-list and exact-integer contract established in Files 02–05. Validation at a public boundary scans the valid input before calling the core, so even an early duplicate may require linear wrapper work. The lab checks both core and checked wrapper.

Local verification in Section 7 includes eight known-answer cases, exhaustive testing of 1,093 lists over a bounded three-value domain, 500 seeded random cases, two intentional defect reproductions with regressions, invalid-input checks and a separate standalone-format demonstration. The set scan requires expected Theta(n) time on distinct inputs under the stated hash and cost assumptions and O(n) auxiliary entries. Collisions can degrade time to quadratic under the model. The algorithm is preferred when its memory footprint fits the permitted constraints. A sort-and-scan alternative may be appropriate when mutation is allowed, but this task requires no mutation; a sorted copy and sorting workspace must be accounted for. No actual target budget is certified.

Local illustrative revisions: `OA-LAB-001` in Section 7 contains the original baseline, corrected candidate and diagnostic instrumentation; the executed block and test output identify its revision. Tests passing do not change the fictional OA status. Target validation: pending for a future authorized analogous assessment, owned by the learner, after the real execution limits and interpreter are known.

### F. Remediation and fresh assessment

| Gap / action ID | Corrective task | Acceptance evidence |
|---|---|---|
| `OA-ERR-001` / complexity selection | Re-derive pair count at n=4 and n=100,000; distinguish expected and worst-case hashing. Revisit DSA 01, 03 and 04. | Correct arithmetic, explicit cost assumptions and a justified candidate choice. |
| `OA-ERR-002` / boundary coverage | Derive cases from the contract, including separated repeats, singleton and all-distinct. Revisit F04 and upstream 09. | Independent expected answers, a reproduced defect and retained regression. |
| `OA-ERR-003` / transfer and pacing | In a fresh 20-minute original task, solve first-occurrence search or another independently selected unseen introductory problem; log reasoning, coding and review time. | No AI or hints, valid contract, proof at appropriate depth, tested implementation and justified costs. |
| `OA-ERR-004` / resource scope | Compare one local core measurement and an end-to-end measurement, or explain F03's scope and memory limitations. | Distinguish operation counts, elapsed time, traced memory and whole-process budget. |

These are proposed remediation actions, not observed personal weaknesses. At day 1 or after prerequisite remediation (whichever is appropriate), a fresh attempt `OA-PRACTICE-02-A01` is planned; actual date and results remain pending until a learner completes it. Link errors to F15 and the competency decision to F13. No real independent timed retest, score or readiness decision has occurred. Example review is checked; learner progression remains unassessed. A passed local regression is necessary but not sufficient for an independent OA gate.

## 7. Practical Python diagnostic laboratory

This small lab demonstrates review evidence, not a full judge implementation. Its main purpose is to show how an observed failure becomes an independently checked regression. The complete script is self-contained and uses the standard library. It deliberately includes two faulty functions for diagnosis only; never submit them as solutions. Run it after attempting your own explanation of the two defects, not during a restricted assessment.

### 7.1 Setup and execution

Save the following block as `oa_diagnostics.py` in a separate local practice directory. Use an available Python interpreter with syntax compatible with Python 3.10 or later; the executed evidence below is for CPython 3.13.5. Run `python --version` and `python oa_diagnostics.py`. If your environment uses `python3`, use that executable consistently. Do not install packages or connect to an external assessment platform. The operation-budget simulation has a maximum input length of 100 and a comparison budget of at most 4,950. The text-format example is for small trusted local strings, not a hardened untrusted-input service.

```python
from itertools import product
from random import Random
import unittest


def duplicate_brute(values: list[int]) -> bool:
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    seen: set[int] = set()
    for value in values:
        if value in seen:
            return True
        seen.add(value)
    return False


def checked_duplicate(values: list[int]) -> bool:
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected an ordinary list of exact integers")
    return duplicate_seen(values)


def faulty_adjacent(values: list[int]) -> bool:
    # Intentional defect: assumes equal values are adjacent.
    return any(values[i] == values[i + 1] for i in range(len(values) - 1))


def faulty_boundary(values: list[int]) -> bool:
    # Intentional defect: last iteration can access beyond the list.
    for i in range(len(values)):
        if values[i] == values[i + 1]:
            return True
    return False


def bounded_pair_count(values: list[int], budget: int) -> tuple[str, int]:
    """Local operation-budget proxy, NOT a wall-clock timeout or judge."""
    if len(values) > 100 or budget < 0 or budget > 4950:
        raise ValueError("outside teaching limits")
    count = 0
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if count == budget:
                return "work-budget-exceeded", count
            count += 1
            if values[i] == values[j]:
                return "duplicate", count
    return "distinct", count


def solve_text(text: str) -> str:
    """Original local format: n followed by exactly n integer tokens."""
    tokens = text.split()
    if not tokens:
        raise ValueError("missing length")
    n = int(tokens[0])
    if not 0 <= n <= 100_000 or len(tokens) != n + 1:
        raise ValueError("invalid length or token count")
    values = [int(token) for token in tokens[1:]]
    return "YES\n" if checked_duplicate(values) else "NO\n"


class DiagnosticTests(unittest.TestCase):
    def test_known_answers(self):
        cases = [([], False), ([0], False), ([2, 4, 2], True),
                 ([2, 4, 6], False), ([-1, 0, -1], True),
                 ([0, 0], True), ([3, 3, 3], True), ([1, 2, 3, 1], True)]
        for values, expected in cases:
            with self.subTest(values=values):
                before = values.copy()
                self.assertIs(duplicate_brute(values), expected)
                self.assertIs(duplicate_seen(values), expected)
                self.assertIs(checked_duplicate(values), expected)
                self.assertEqual(values, before)

    def test_exhaustive(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                self.assertIs(duplicate_seen(values), duplicate_brute(values))

    def test_randomized(self):
        rng = Random(42)
        for _ in range(500):
            radius = rng.choice((2, 50, 1000))
            values = [rng.randint(-radius, radius) for _ in range(rng.randrange(41))]
            before = values.copy()
            self.assertIs(duplicate_seen(values), duplicate_brute(values))
            self.assertEqual(values, before)

    def test_wrong_answer_reproduction_and_regression(self):
        values = [2, 4, 2]
        self.assertIs(duplicate_brute(values), True)
        self.assertIs(faulty_adjacent(values), False)
        self.assertIs(duplicate_seen(values), True)

    def test_runtime_error_reproduction_and_regression(self):
        with self.assertRaises(IndexError):
            faulty_boundary([7])
        self.assertIs(duplicate_seen([7]), False)

    def test_bounded_work_budget(self):
        self.assertEqual(bounded_pair_count(list(range(100)), 200),
                         ("work-budget-exceeded", 200))
        self.assertEqual(bounded_pair_count([0, 0] + list(range(2, 100)), 200),
                         ("duplicate", 1))
        self.assertEqual(bounded_pair_count(list(range(20)), 200), ("distinct", 190))
        self.assertEqual(bounded_pair_count(list(range(20)), 190), ("distinct", 190))
        self.assertEqual(bounded_pair_count([], 0), ("distinct", 0))
        with self.assertRaises(ValueError):
            bounded_pair_count(list(range(101)), 200)

    def test_text_format(self):
        for text, expected in [("0\n", "NO\n"), ("1\n7\n", "NO\n"),
                               ("3\n2 4 2\n", "YES\n"),
                               ("3\n-1\n0 -1\n", "YES\n"),
                               ("3 2 4 6", "NO\n")]:
            self.assertEqual(solve_text(text), expected)
        for invalid in ("", "3 1 2", "1 2 3", "-1", "1 x"):
            with self.assertRaises(ValueError):
                solve_text(invalid)

    def test_invalid_boundary(self):
        class CustomList(list):
            pass
        for bad in (None, (1, 2), [True, 1], [1, "1"], [[1]], CustomList([1])):
            with self.assertRaises(TypeError):
                checked_duplicate(bad)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 7.2 Understand the diagnostic mechanisms

| Function or method | Reason for inclusion |
|---|---|
| `duplicate_brute` | Independent index-pair reference; no dependence on candidate set membership. |
| `duplicate_seen` | Corrected candidate with the same observable Boolean and no-mutation contract. |
| `checked_duplicate` | Optional local public boundary: exact list and exact integers; rejects `bool`, subclasses and non-list input. The annotation alone does not enforce this. |
| `faulty_adjacent` | Deliberately returns false for separated equal values. |
| `faulty_boundary` | Deliberately accesses index `i + 1` without ensuring that it exists. |
| `bounded_pair_count` | Stops at a specified comparison count to demonstrate excessive work without timing out. If the last comparison uses the entire budget, the complete result is still returned. |
| `solve_text` | Illustrates a different interface: a whitespace-tokenized length followed by exactly that many integers, result `YES` or `NO` followed by a newline. It is a pure text adapter, not a complete stdin/stdout submission or a parser for an unspecified judge. |
| `DiagnosticTests` | Preserves known answers, differential checks, original defect reproductions, work-budget boundaries, output format and validation cases. |

The local text contract uses Python's `int` conversion semantics for tokens, not a separately enforced lexical grammar. It materializes tokens and values, so it is not constant auxiliary space relative to input text. Its length bound constrains accepted element count, not all possible raw text sizes. Do not pass huge or untrusted strings to the teaching lab. A standalone task may need a different parser and an explicit input/output entry point; module 34 owns those details.

### 7.3 Worked trace and expected diagnosis

For `[2, 4, 2]`, the faulty adjacent scan compares `(2, 4)` and `(4, 2)`, finds no neighboring equals and returns False. The reference sees equality at indices 0 and 2, so the expected answer is True. The corrected set scan records 2, then 4, then finds 2 already present. The disagreement is a wrong-answer mechanism. For `[7]`, the faulty boundary function attempts to access index 1; `IndexError` is expected from this deliberately faulty version. The candidate returns False. The test suite passes because its assertions expect and verify the defects and their corrections; it does not mean the faulty functions passed the original contract.

For the work-budget experiment:

| Original input | Work cap (pair comparisons) | Expected local outcome |
|---|---:|---|
| 100 distinct values | 200 | `work-budget-exceeded`, 200 |
| First two values repeated, total 100 | 200 | `duplicate`, 1 |
| 20 distinct values | 200 | `distinct`, 190 |
| 20 distinct values | 190 | `distinct`, 190 |
| Empty list | 0 | `distinct`, 0 |

A budget of 190 is sufficient for the 20-element distinct list: the next comparison does not exist, so the scan completes. The proxy does not calculate elapsed time, memory usage or judge scoring. It bounds work in a defined operation model. The function returns a diagnostic status and count rather than a Boolean, so it is not interchangeable with the actual duplicate-detection contract.

### 7.4 Executed evidence

Local evidence ID: `OA-LAB-001`. Interpreter: CPython 3.13.5; environment: `Linux-6.18.64-x86_64-with-glibc2.41`. Command: `python oa_diagnostics.py`. Script SHA-256: `6b758e60b5db5f723b9f92e41340424c23d4f1383c5a8b6fa160752486dae893`. This identifies the script in this example, not a submission or a learner attempt.

```text
test_bounded_work_budget (__main__.DiagnosticTests.test_bounded_work_budget) ... ok
test_exhaustive (__main__.DiagnosticTests.test_exhaustive) ... ok
test_invalid_boundary (__main__.DiagnosticTests.test_invalid_boundary) ... ok
test_known_answers (__main__.DiagnosticTests.test_known_answers) ... ok
test_randomized (__main__.DiagnosticTests.test_randomized) ... ok
test_runtime_error_reproduction_and_regression (__main__.DiagnosticTests.test_runtime_error_reproduction_and_regression) ... ok
test_text_format (__main__.DiagnosticTests.test_text_format) ... ok
test_wrong_answer_reproduction_and_regression (__main__.DiagnosticTests.test_wrong_answer_reproduction_and_regression) ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.009s

OK
```

The eight test methods passed in this run. The fixed examples check both algorithms and the checked wrapper against explicitly supplied answers and check the final input contents. The exhaustive loop evaluates 1 + 3 + 9 + 27 + 81 + 243 + 729 = 1,093 lists of lengths 0–6 using values -1, 0, 1. The random loop generates 500 seeded lists of length at most 40; its input is not a representation of an actual hiring workload. These case groups can overlap. The wrapper rejects six invalid cases; the text adapter has five valid and five invalid input checks. The work-budget test includes five outcome checks and one guard check. Each test method may contain multiple assertions; do not add these categories to claim a number of unique test inputs. The suite confirms the selected local regressions and the tested domain only, not universal correctness, full branch coverage, production readiness or hidden-case success. The displayed elapsed duration is the test-runner's aggregate duration, not a performance benchmark.

### 7.5 Guided investigation and troubleshooting

1. Predict the outcome of the two faulty functions on the examples before running anything. Trace the last index and the equal-value pair.
2. Execute the unchanged lab and compare the observations with your prediction. If it fails on your machine, preserve the traceback and record your interpreter version instead of editing the assertions until green.
3. Identify why checking adjacent values is insufficient for the contract. Explain why restricting input to sorted lists would be a contract change rather than a general fix.
4. Use a small distinct list and calculate its exact pair count on paper. Change only the teaching comparison cap and predict whether the proxy completes. Stay within its guards.
5. Inspect `solve_text`: explain why `3 2 4 2` is valid, `3 2 4` is malformed, and `Answer: True` would not satisfy the stated `YES`/`NO` interface. Test an additional valid line-break arrangement.
6. Create a separate original exercise and repeat the process with an independent reference. Keep the instructional example unmodified as a known starting point.

If you see `SyntaxError`, inspect the interpreter and copied code indentation. If an expected exception is not raised, check which function you are actually calling. If a test unexpectedly passes after weakening an assertion, restore the original assertion and fix the code. If the seed is recorded but reproduction differs, save the exact original failing input and version. Do not claim that a local failure equals a platform verdict. When profiling is relevant, follow F03 rather than deriving timing from the unit-test duration.

## 8. Advanced application and production-engineering relevance

### 8.1 Extend the review to later algorithm modules

The same record applies when algorithms are more complex. Extend the contract and test strategy only after the relevant prerequisite module; do not memorize these as universal patterns.

| Domain | Typical defect or constraint | Evidence to collect |
|---|---|---|
| Binary search | Boundary convention, nonmonotone predicate or nontermination | Check first/last candidates, empty domain and interval shrinkage; compare with linear reference on small valid inputs. |
| Sliding window | Unsupported assumption about signs or movement | Document the invariant and design a valid counterexample before choosing another method. |
| Linked list and tree operations | Aliasing, lost references or invalid structural state | Validate representation invariants and operation sequences, not just a single output. |
| Graph algorithms | Missing visited reset, edge assumptions, disconnected nodes | Compare against a small independently solved graph, verify path validity and graph preconditions. |
| Greedy/DP | Invalid greedy choice, state initialization, transition order or table memory | Prove choice/state adequacy, compare against bounded enumeration, and retain counterexamples. |
| Streaming and retrieval | Incorrect exactness guarantee, biased workload or metric | Compare with an exact reference where feasible and document approximation error, latency and memory under an explicit quality target. |

A timeout in a graph problem might be caused by repeated insertion rather than graph size alone. A wrong path cost may indicate an invalid assumption about weights rather than a Python indexing bug. The diagnostic method stays constant; the proof and tests become domain-specific. Module 34 covers these implementation failure families, while the corresponding algorithm modules own their full derivations.

### 8.2 Transfer to engineering work

An OA review is a simplified form of an evidence-driven engineering investigation. In production engineering, a failed service request or regression may likewise require a contract, observed symptom, a controlled reproduction, a correction, regression tests and follow-up validation. However, production systems have additional requirements such as security boundaries, monitoring, privacy, rollout and rollback, concurrency and service-level metrics that are outside F08.

| Engineering context | Example learning transfer |
|---|---|
| Software and backend engineering | A cache or request handler returns an incorrect result for repeated keys. Reproduce an original input, isolate state and preserve a regression. |
| Data engineering | A deduplication stage exceeds its memory budget on high-cardinality batches. Separate input buffering from lookup storage, compare valid alternatives and verify exact output. |
| ML engineering | A feature-processing routine fails for empty or irregular shapes. Check the documented input domain, explicit expected behavior and safe boundary handling. |
| AI and retrieval engineering | A top-k routine misses valid results. Distinguish exact and approximate contracts before choosing a reference and quality metric. |
| AI infrastructure engineering | A resource scheduler or queue has high latency at scale. Separate algorithm growth from system contention, measurement scope and workload assumptions. |
| SRE and platform engineering | A repeated failure needs a post-incident record. Separate observed facts from suspected causes, identify contributing conditions, assign corrective actions and verify their effectiveness. |

Do not treat OA success as equivalent to capability in these roles. The transferable skill is systematic reasoning and verification, not familiarity with a test platform. Engineering decisions require workload-specific evidence. A shorter implementation may be easier to review, but not faster; a faster method may retain more memory; a more extensive review may improve traceability but consume practice time. Choose review depth proportional to risk and uncertainty. Keep critical evidence, avoid unnecessary administration, and do not delete inconvenient failures.

### 8.3 Track recurring failures without misleading metrics

Across comparable independent attempts, you may track the number of submitted problems, accepted outcomes, unresolved verdicts, recurring failure categories, time spent per phase and completion of remediation. Keep denominators and conditions explicit. For example, three accepted problems out of four submitted tasks gives 75% of those submissions accepted, not a predicted interview pass rate. If one of five assigned problems was never submitted, report that separately; acceptance among submissions and completion among assignments answer different questions. If scoring weights are unknown, avoid constructing a platform-equivalent score. A repeated successful attempt at the same task is not a fresh-task result. Group comparable attempts by scope, difficulty and conditions. Use F13 to interpret competence and F15 to plan spaced revision.

## 9. Guided exercises, independent practice and troubleshooting

### 9.1 Guided classification exercises

Read each scenario and identify the observation, normalized category and next investigation. The explanations are illustrative because real platform wording and evaluation policies vary.

| Scenario | Classification and first check |
|---|---|
| The final index of a one-element list is followed by an access to index 1. | Local runtime error (`IndexError`); trace the index bounds and retain the singleton regression. |
| A neighbor-only scan misses `[2, 4, 2]`. | Wrong answer; independent pair witness shows an invalid adjacency assumption. |
| A quadratic scan finishes quickly for a small example but a platform reports timeout on another case. | Observed TLE, quadratic growth hypothesis; derive cost and perform a bounded original local experiment. |
| An extra slice retains thousands of additional references under a tight cap. | Possible memory issue; determine measured peak and cap scope; a copy alone does not establish a target MLE. |
| The specified result is `YES`, but the program emits `Answer: YES`. | Presentation mismatch under that stated contract; the actual judge may label it WA or another category. |
| The assessment countdown expires before submission. | Incomplete attempt, not automatically a code TLE; inspect checkpoint and submission history. |
| A judge reports an internal error with no code outcome. | Platform issue pending investigation; use official support and avoid assigning a code cause. |

### 9.2 Guided record-completion task

Copy the blank template into a permitted local practice record. Use the simulated case from Section 6, but fill the observation, hypothesis, local evidence and target-status fields yourself before comparing them to the worked example. Explain why the pair count is a derivation, the previous timings are measurements, and the simulated verdict is neither. Check that your proposed action has a measurable acceptance condition. Do not invent a target score or hidden failing input.

### 9.3 Independent local assessment (no solution provided)

Use an original, beginner-level problem different from the worked duplicate detector, or ask an authorized reviewer to select a fresh problem whose solution you have not seen. One exercise specification is: given an ordinary list of exact integers and an exact integer target, return the first matching index or -1 if absent, without modifying the list. The maximum length is 100,000; the target may be absent, zero or negative; the list is unsorted and may contain duplicates. A separate standalone-format variation can be designed later. If you already know the solution to this task, use a different original task; a recalled answer is not a fresh assessment.

Before starting, write a 20-minute schedule and permitted tools (no AI, no solution search, standard-library local execution). Define a hypothetical auxiliary-storage budget on paper, such as 256 bytes for extra reference slots under an explicitly stated 8-byte-slot teaching model. Do not interpret it as a whole-process limit. Derive at least two alternatives and assess them against the contract and the model. Use small original cases to reproduce a defect in a separate faulty version, then correct it and retain the regression without weakening tests. In the actual independent assessment, do not consult the example solution or the review answers while timing. After completion, record actual elapsed phases, exact local outcomes and any assistance. Verify the required result, cost reasoning and input preservation. Do not deliberately allocate memory until the machine fails or intentionally run a nonterminating process.

Complete these deliverables:

- A preflight and per-attempt record with stable IDs and evidence status.
- Your own contract, baseline, candidate, proof sketch, cost model and expected-answer tests.
- An original bounded reproduction of a failure, or an explicit statement that none was observed plus a separate labeled diagnostic exercise.
- Correction and regression evidence, resource comparison under the paper budget, and unresolved limitations.
- A new independent timed reassessment on a changed-constraint problem or an unseen task chosen by a reviewer, with a separate attempt ID. Do not merely rerun the known solution.

This file does not give an answer to the independent task. Select expected outputs and independently verify them; a reviewer may keep additional authorized checks separate until evaluation. If all permitted cases pass, still explain why they do not prove correctness for all possible inputs.

### 9.4 Advanced revisit exercises

After completing the owner modules, perform a local mixed assessment with an authorized reviewer who owns the test set and shares only permitted results. Choose one resource-sensitive task and one task with tricky boundary behavior. Apply F04 to create your own test families based on specifications, F05 to derive constraints, and F03 for fair measurement. Compare a known accepted local baseline with an optimization without changing semantics. Analyze any environmental mismatch separately. Record the review in F08 and link it to F13 and F15. Revisit in module 34's project and again in module 38's post-assessment remediation and retest.

### 9.5 Common review mistakes and corrective actions

| Mistake | Why it matters | Corrective action |
|---|---|---|
| Claiming the hidden input must be a particular case | Unverified and may confuse a hypothesis with fact | Create an original valid example and label its scope. |
| Treating timeout as proof the algorithm is otherwise correct | Termination and result may not have been fully evaluated | Independently check proof, tests and progress. |
| Submitting faster code with changed semantics | Incorrect optimization | Recheck the original contract and independent oracle. |
| Counting only visible variables for memory | Ignores retained containers, frames, copies and output | Inventory peak live data and measurement scope. |
| Using sample success as mastery | Recognition and limited test coverage do not establish transfer | Fresh independent task, additional cases and proof. |
| Repeatedly changing code without isolating a cause | Makes attribution difficult | Preserve revision, change one relevant factor and retain regression. |
| Weakening tests or suppressing exceptions to obtain green output | Hides defects | Restore independent expectations and correct the implementation. |
| Recording confidential content or unauthorized assistance | Invalidates compliance and exposes data | Respect retention rules, use original problems and repeat independently. |
| Comparing scores across incompatible formats | Misleading competency claims | Record conditions, denominators and actual scoring rules. |
| Treating every error as a personal failure | Hides actionable process and prerequisite gaps | Describe observed behavior and corrective action, not personal judgments. |

## 10. Mastery verification, completion gate and continued use

Use these checks to evaluate mastery of the **review method**, not the entire DSA stage. Each applicable check needs observable evidence. At entry, use beginner-level tasks and awareness of advanced failure categories. At later stage gates, follow the actual module assessment blueprint and required topic depth.

| Gate | Required evidence | If not met |
|---|---|---|
| G1 — Permission and scope | Correctly describe permitted resources and retention, assistance status and assessment format; no unauthorized activity. | Clarify rules or use an original local task. Do not waive an integrity violation. |
| G2 — Planning and constraints | Feasible time allocation, valid contract, distinct countdown and execution/memory limits. | Revise constraints and schedule; record unknown target limits. |
| G3 — Failure classification | Separate raw observation, normalized category, hypothesis and evidence scope. | Classify examples again and propose discriminating checks. |
| G4 — Reproduction and correction | Original bounded reproduction with independent expected result, or explicit pending diagnosis with a lawful next step; corrected local tests and regression where a defect was demonstrated. | Revisit upstream debugging and F04; fix local defects before advancing. |
| G5 — Resource reasoning | Correct operation/cost model, distinction between time and memory, and bounded evidence or pending target verification. | Revisit DSA 01/03 and F03/F05. No fabricated budget pass. |
| G6 — Independent reassessment | Fresh authorized task, recorded conditions, no unauthorized assistance, correct solution and relevant tests/proof/cost. | Complete prerequisite remediation and a fresh independent attempt. |
| G7 — Evidence and progression | Complete F08 record, preserved revisions, F13/F15 references, clear local/target statuses and next actions. | Resolve missing applicable evidence or mark blocked; no invented approval. |

A pending target verdict diagnosis is acceptable in an honest review if no authorized evidence exists, but never counts as verified target success. Local remediation and an independent reassessment are still required for the learning gate. If a task uses permitted assistance, mark that separately and require a fresh independent task before claiming independent mastery. At initial orientation, the learner can explain and practise the procedure without advanced algorithms; formal OA mastery requires G6 at the scope of the later assessment. Missing confidential evidence is not a reason to request it or to penalize a learner for respecting the rules.

### 10.1 Self-check questions

Answer without looking at the explanations, then verify with the guide.

1. What is the difference between the assessment countdown and execution time limit?
2. Why can a TLE result occur even when the algorithm has acceptable asymptotic complexity?
3. What evidence distinguishes a plausible cause from a locally confirmed cause and a target-confirmed cause?
4. Why is a wrong-answer counterexample only valid when its input satisfies the contract?
5. How can a function with constant auxiliary state still exceed a process memory budget?
6. Why is a local bounded operation experiment not a timing benchmark?
7. What must be retained in a regression test after a bug is fixed?
8. How should a learner proceed if the assessment's feedback or retention permissions are unclear?
9. Why is a passed known-task retest insufficient evidence of transfer?
10. How should a platform issue, an incomplete submission and a runtime error be recorded differently?

A satisfactory answer identifies the distinction and supplies an original example or action. For questions 2–7, apply the distinction to a fresh small program or input. For questions 8–10, describe the permitted evidence and progression decision. If you cannot do so independently, use the relevant section, then retry on another day with a new example. Link errors and revised practice to F15; use F13 for the actual competency decision rather than deriving a new score from this checklist.

### 10.2 Maintenance and evidence checklist

- Preserve the shared blank schema; make copies for actual records and revise schema versions explicitly.
- At each assessment, recheck organizer rules, permitted tools, interface, language version, scoring and limits. Do not rely on a previous company's conditions.
- Keep original and corrected attempts separate; link exact executed revisions when allowed. Mark any restricted or unavailable artifact rather than fabricating it.
- Revisit after module 34, during the mixed practice bank and in module 38. Increase problem complexity only as prerequisites and readiness permit.
- Do not equate a higher score with mastery without checking conditions and independent evidence. Close remediation only after a fresh valid demonstration.

**Completion standard:** you can independently produce a compliant OA review, justify a failure classification, establish a local cause or document an unresolved diagnosis, verify a correction with meaningful tests, reason about resource constraints, and complete an authorized fresh reassessment. The review packet should make clear what was measured, what was derived, what was simulated and what is still unknown. This is a reusable curriculum standard, not an employer scorecard or a guarantee of assessment success.
