# Module 02 — Completion Gate: Python Core Language and Data Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Purpose:** Evidence-based exit assessment, not a time-based checklist.

## 1. Exit competency and assessment contract

**Intended exit:** Use objects, types and collections without aliasing or numeric confusion.

Demonstrate that you can design and execute a bounded Python program, choose appropriate types and collection representations, predict values and references, distinguish exact arithmetic from approximation, preserve missing-value semantics, and verify behavior independently. Explain *why* your choices satisfy a stated contract. Reading 23 lessons, copying code, running guided examples, generating files, or passing a single familiar example does not demonstrate mastery.

This gate is a module-level learner assessment. The [module README](README.md) owns navigation, the [module roadmap](roadmap-Python-Core-Language-and-Data-Types.md) owns the study sequence, and the [calculator brief](Projects/01-interactive-expense-and-temperature-calculator.md) owns the project's detailed interface, fixtures and A01–A10 requirements. The [project index](Projects/README.md) owns project navigation and setup. The [practice questions](practice-questions.md) are preparation and remediation material, not an answer key for the independent exit challenge. If a linked resource is unavailable, record the dependency and obtain it before relying on it; do not invent its contents.

The category roadmap proposes correctness 40%, independent reasoning 25%, testing 20%, readability/safety 15%, with a suggested pass at 80/100 **and** all critical cases passed. This gate operationalizes that proposal; it is not an institutional or enterprise certification. Until the applicable shared standards and approval are confirmed, treat the score as a provisional learning measure. Neither a learner's score nor this document's existence constitutes formal curriculum approval or artifact freeze.

### Objectives assessed

- Execute a script and use the REPL; interpret syntax diagnostics, meaningful identifiers, assignment and console I/O.
- Select `int`, `float`, `complex`, `bool`, `Decimal` or `Fraction` appropriately and reason about operator precedence, rounding, exactness and tolerance.
- Index, slice, normalize, split, join and format strings without conflating presentation with stored values.
- Select lists, tuples, dictionaries and sets according to ordering, duplicates, lookup, membership and ownership requirements.
- Predict aliasing, shallow/deep copying, nested mutation, rebinding, identity, equality and hashing; avoid depending on implementation-specific caching.
- Convert representations deliberately; select the seven taught built-ins; preserve the distinction among absence, `None`, empty, zero, `False` and malformed input.
- Independently derive requirements, implement, test, debug, modify and defend a bounded program with reproducible evidence.

## 2. Entry conditions and assessment environment

| ID | Required entry evidence |
|---|---|
| P01 | [Module 01 overview](../01-Computational-Thinking-and-Program-Design/README.md) and [Module 01 completion gate](../01-Computational-Thinking-and-Program-Design/completion-gate.md): prerequisite evidence for IPO, expressions, requirements, traces and expected results. |
| P02 | All 23 M02 lesson attempts and required normal/boundary/negative evidence available; unresolved gaps are explicitly recorded. A completed reading checkbox is insufficient. |
| P03 | Calculator readiness diagnostic, design worksheet, declared monetary representation and supported-input policy prepared according to its brief. |
| P04 | Authorized scratch workspace, working interpreter, Python version and OS recorded. Instructional baseline is Python 3.12; note any other version and verify relevant differences before accepting compatibility evidence. |
| P05 | Applicable shared exercise/test/review/evidence standards and assessment conditions identified; if unavailable, record a procedural blocker rather than asserting formal approval. |

Use your own locally installed interpreter and the standard library. A terminal, text editor and paper or Markdown evidence are sufficient. Verify the interpreter with `python --version` (or the same configured equivalent used to run your script) and run the actual independently authored file. The original curriculum Markdown is not executable. No pytest, internet connection, cloud service, database, OOP architecture, CI pipeline or third-party library is required for the baseline. Use only synthetic short inputs and authorized files. Do not execute raw input as code, use `eval`/`exec` for parsing, expose secrets or real expense records, or delete original evidence. Interrupt only your own process if input waits unexpectedly. Work on a separate copy when introducing a deliberate defect.

### Assessment conditions

**Preparation:** lessons, guided examples and practice questions may be consulted. Record what help was used. During initial prediction, design and independent coding, do not consult completed solutions or request generated implementations. The evaluator selects fresh inputs/variants at the assessment session; do not rehearse the same answer as if it were unseen. For the closed-reference mechanism and trace sample and the fresh independent challenge, no AI, copied solutions, external answers or guided code. Standard interpreter execution is permitted only after recording predictions; ordinary local documentation may be consulted for syntax during independent implementation if the evaluator records that choice (not during closed-reference explanation or trace). A second attempt after remediation must use a fresh variant as well as unchanged regression tests. After genuine independent attempts, hints or review may be used during remediation in accordance with shared rules; verify any AI suggestion yourself.

Allow reasonable time and accessibility accommodations without reducing competency requirements. Suggested session structure: a short closed-reference mechanism/trace sample, a separately prepared project evidence review, and an independent change/defense session. Time spent is not scored; if a session ends early, record the unattempted evidence as pending. A self-review is useful but not a substitute for any required independent reviewer or approval. Do not invent a reviewer, signoff, execution log or date.

## 3. Competency and evidence matrix — all 23 lessons

Maintain one record per lesson (L01–L23) in the evidence ledger. The examples below describe assessment prompts, not answers. Use a new input for the exit sample rather than reproducing a worked example. A single task may support multiple records only if each distinct competency is explicitly explained and evidenced. For each applicable row, include a prediction or trace, actual observation, a normal and boundary/negative case, and an independent changed assumption. When a mechanism is not runnable by itself, use a paper trace or short REPL investigation with an explicit justification. Refer to the module README for the exact lesson links.

| Evidence | Owning lesson | Required explanation / independently demonstrated behavior | Critical error to investigate |
|---|---|---|---|
| L01 | 01 — Python files, interpreter, REPL and indentation | Run a tiny script and a REPL expression; identify indentation/statement boundaries and record the execution command. | Cannot reproduce a script run or confuses REPL output with script output. |
| L02 | 02 — Comments, naming, keywords and reading syntax errors | Diagnose a fresh syntax error, select legal names and explain what an intent-focused comment should describe. | Treats a syntax diagnostic as a successful execution or edits blindly. |
| L03 | 03 — Variables, basic types and `None` | Trace several rebindings; identify types and values, including explicit `None`. | Assumes assignment always copies an object or `None` is zero. |
| L04 | 04 — Input, print and console formatting | Collect a text token, convert when appropriate, display units and distinguish formatted text from the numerical value. | Concatenates money text or omits required units. |
| L05 | 05 — Integer, float, complex, bool and numeric representations | Explain type choice for count, approximate measurement, complex value and Boolean state; check invalid operations where applicable. | Uses a Boolean as a numeric quantity without a stated domain policy. |
| L06 | 06 — Operators and precedence | Predict an expression with mixed operators, parentheses and negative values; explain grouping and a counterexample. | Incorrect operator grouping or unintended floor division. |
| L07 | 07 — Floating-point precision, rounding and `isclose` | Explain binary approximation; compare raw results with a declared tolerance and presentation separately, including a near-zero case. | Rounds intermediate values to conceal an inaccurate calculation. |
| L08 | 08 — Decimal, fractions and choosing numeric types | Justify exact integer-minor-unit or Decimal-from-text arithmetic versus float; illustrate a rational representation. | Introduces binary float into required exact money arithmetic. |
| L09 | 09 — Strings, indexing, slicing and formatting | Predict text indexing, slicing, length and formatting; use an empty or short boundary input and explain immutability. | Confuses a displayed result with the numeric object or uses invalid indexing without explanation. |
| L10 | 10 — String methods, split, join, strip and search | Choose appropriate text operations; compare empty, whitespace and delimiter cases; explain information lost by normalization. | Silently changes an identifier or drops meaningful fields. |
| L11 | 11 — Lists, mutation, copying and aliasing | Trace aliases and separate lists; show a mutation and a non-mutating alternative while preserving order and duplicates. | Mutates an input unexpectedly or assumes `b = a` creates a copy. |
| L12 | 12 — List methods, nested lists and shallow/deep copy basics | Trace method return values and nested ownership; verify an independently owned mutable branch. | Treats shallow copy as recursive isolation or assigns a mutator's `None` result as the list. |
| L13 | 13 — Tuples and unpacking | Represent a fixed-position record and unpack it; predict mismatch behavior and nested mutable contents. | Treats position as irrelevant or assumes tuple contents are recursively immutable. |
| L14 | 14 — Tuple methods, starred unpacking and swap | Use count/index and starred unpacking where appropriate; predict a swap and a boundary case. | Assumes missing tuple members can be unpacked without a contract. |
| L15 | 15 — Dictionaries and lookups | Create, query, insert, update and remove a mapping entry; justify key validity and distinguish missing key from stored value. | Uses an unhashable key or confuses mapping keys and values. |
| L16 | 16 — Dictionary methods, iteration, get, update and missing keys | Predict lookup defaults, overwrite behavior and dynamic views; select safe mutation/iteration strategy. | Assumes `get()` inserts a default or changes the key set during iteration unsafely. |
| L17 | 17 — Sets and unique values | Deduplicate a collection only when multiplicity is irrelevant; test membership, mutation, empty-set syntax and ordering assumptions. | Drops repeated monetary amounts or relies on a set's iteration order. |
| L18 | 18 — Set operations, frozenset and membership | Predict union, overlap, directional difference, symmetric difference and relationships; justify an immutable membership key. | Reverses missing-field difference or confuses equality with a subset relation. |
| L19 | 19 — Type conversion and truthiness | Predict successful and failed conversions, choose a strict textual Boolean policy and preserve valid zero. | Assumes `bool('False')` parses the text as false. |
| L20 | 20 — Mutability and immutability | Draw a reference trace for aliased mutable objects and immutable values; rewrite an in-place change as a value-producing operation. | Assumes a new name or an immutable outer container guarantees deep independence. |
| L21 | 21 — Object identity, is, equality and hashability | Compare separate equal lists and aliases, use `is None`, explain equal-hash contract and an unhashable nested tuple; distinguish business identity. | Uses `is` to compare ordinary values or treats hashes as unique persistent business IDs. |
| L22 | 22 — Built-ins len, sum, min, max, abs, round and type | Select each built-in for an appropriate operation; explain empty and incompatible inputs, type inspection, tie/rounding and signed error. | Hides missing values with an unjustified default or equates a rounded display with raw accuracy. |
| L23 | 23 — None, sentinels and missing vs empty values | Distinguish absence, null, false, zero, blank and empty collections; demonstrate a sentinel lookup and explicit default policy. | Treats all falsy values as missing or serializes a private sentinel as data. |

Do not require robust exception recovery, general loop algorithms, function architecture or custom hashing implementations merely to assess these lessons. They belong to later modules; a paper prediction or isolated expected-failure observation is enough where the owning lesson uses a preview.

## 4. Assessment sequence and mandatory work packages

| Package | Assessment method | Required evidence |
|---|---|---|
| W01 — Coverage review | Inspect every L01–L23 record and prerequisite P01–P05. | Traceable artifacts, gaps, version/OS and actual attempt status. |
| W02 — Mechanism explanation | Reviewer selects at least one fresh question from each of the six subcategories; include numeric precision, aliasing, equality/hashability and missing vs falsy distinctions across the sample. | Own-word explanation, suitable example, limitation/counterexample and independently justified choice. Expand sample if any doubt remains. |
| W03 — Execution prediction | At least one fresh trace per subcategory, with expected output or error before execution; include an expression, a text boundary, nested reference state, missing-key/default and a numeric representation comparison. | Written state/type/reference trace, observed behavior, discrepancy explanation and corrected prediction if needed. |
| W04 — Project | Independently execute and review calculator against A01–A10. | Full project artifacts, fixture ledger, fault experiments, independent three-expense variation, collection/object semantics investigations and defense. See §5. |
| W05 — Independent module challenge | One fresh task selected under §6, different from the calculator's three-expense variation. | Contract, trace, independently authored script or REPL program, own test cases, actual results, changed assumption and explanation. |
| W06 — Test and debug | Compare independent oracles, diagnose at least one fresh failed prediction or injected defect in the module challenge; retain project fault evidence. | First divergence, cause, correction, unchanged tests and regression results. Do not deliberately run unsafe code. |
| W07 — Technical defense | Explain project and challenge without AI, and demonstrate a fresh small change selected by the reviewer. | Explanation, actual changed artifact and regression evidence; reviewer record or clearly marked provisional self-review. |

The sampling minima above are proposed operational assessment rules. They supplement, not replace, the evidence for all 23 lessons. Project acceptance and independent module challenge are distinct: passing either one alone cannot demonstrate all module competencies. Guided labs may be reused as preparation but cannot count as W05.

## 5. Mandatory project acceptance (controlling brief preserved)

Read [the complete calculator specification](Projects/01-interactive-expense-and-temperature-calculator.md) §§5, 10–14 before review. Submit the learner's own `calculator.py`, run guide, design worksheet, predicted trace, test results, defect/restoration evidence, independent variation and transfer evidence. Do not supply a finished program in this gate.

| Gate | Verify against the project brief |
|---|---|
| A01 | Interpreter version/OS and actual script execution. |
| A02 | Four labeled input prompts, two INR amounts and two independent temperature inputs in order; three correct labeled result lines in one bounded session. |
| A03 | Exact money arithmetic using Decimal from text or integer paise; repeated amounts and valid zeros preserved. |
| A04 | Correct Celsius-to-Fahrenheit and Fahrenheit-to-Celsius formulas, finite raw results, tolerance and separate display checks. |
| A05 | Declared grammar, range, units, baseline/guarded input policy; all 20 unsupported cases observed or explicitly blocked with reasons. No unsupported outcome counted as a successful rejection by default. |
| A06 | All 15 supported cases actually executed and passing; expected values fixed independently before execution; mandatory metamorphic checks recorded. |
| A07 | At least two reversible fault experiments (one monetary and one temperature), detection, correction/restoration and full valid-suite rerun. |
| A08 | Readability, limited dependencies, safe execution, synthetic data, honest validation claims. |
| A09 | Independently implement three expenses with at least four valid tests (including identical amounts, zeros, upper bound) and one documented unsupported case; all four §13.2 concept-transfer investigations. |
| A10 | Explain types, precision, both formulas, grouping, zero/missing distinction, display vs raw values and limitations without generated explanation. |

### Project test evidence checkpoints

- V01–V15: **15/15 required pass**. For V01, `125 + 250 = 375` INR; `0 °C → 32 °F`; `212 °F → 100 °C`. Verify all fixture-specific values against the brief, not only these anchors.
- Monetary comparison is exact; check each finite unrounded temperature with `rel_tol=1e-12, abs_tol=1e-9` as specified, then compare display. For V13/V14 only, the permitted midpoint display alternatives are those in §10.2 of the brief (31.77/31.78 and 32.22/32.23 respectively), consistent with the observed raw float and tolerance. Preserve the brief's temperature signed-zero display allowance; do not broaden tolerances or permitted outputs to fit a defect.
- N01–N20: record all 20 actual outcomes or explicit blockers with reasons. Baseline valid-input scope is allowed. For example, malformed text may fail conversion or be accepted by a constructor outside the declared contract; document the unsupported behavior rather than claiming rejection. For a voluntarily implemented guarded policy, actual rejection is required for all its specified cases. Missing mandatory execution evidence remains a blocker unless resolved under the applicable shared standards. An unsupported scenario is not a passing supported-input fixture.
- Metamorphic evidence: expense swap, zero substitution, independent temperature increments and raw temperature round trip; calculate independent expected outcomes before execution and follow the brief's §10.4.
- Faults: preserve original expected results and code version; detect one money and one temperature defect at minimum; restore correct implementation and rerun V01–V15.
- Transfer: V05 tuple and unpacking; dictionary absent/None/zero-text states; required/supplied field sets without deduplicating expenses; nested-copy alias trace (§13.2). Do not force collections into the sequential baseline merely to check a box.

All A01–A10 must be satisfied for project acceptance in this gate. An incomplete required fixture, unsupported input claimed as validated, or incorrect core calculation is not compensated by the score. The brief remains the source of truth for all specific syntax, domain and expected-output details. No robust conversion-error recovery is mandatory for the baseline until C02 M06 (`06-Exceptions-Validation-and-Resource-Management/`).

## 6. Independent module challenge (no solution supplied)

The evaluator selects one challenge family and a fresh small synthetic data set not used in guided examples, earlier practice, or the project. Record the requirements before the learner starts; supply the data, not code, expected answers or implementation steps. Keep the evaluator's independently derived expectations separate until the attempt is submitted. The learner must also derive their own expected results before execution. The families below are specifications and are not a solved exercise bank.

| Family | Task contract to instantiate | Required independent behavior |
|---|---|---|
| F01 — Bounded usage receipt | Three fixed nonnegative INR expense text tokens (at most two decimal places and within the brief's per-amount bounds), a short label and an optional separately stored note. Return exact total, count and distinct category names from a supplied three-item category collection. Retain duplicates in expenses. Preserve absent note, `None` and empty text as distinct states. | Text conversion and formatting, exact money, list/tuple ordering and multiplicity, set uniqueness for categories only, dictionary presence and sentinel/identity reasoning. |
| F02 — Measurement comparison | Two finite bounded float observations and a target (reviewer supplies bounds and tolerance before coding), a fixed-position record and a small mapping of optional metadata. Return the two signed errors, their absolute magnitudes and mean absolute error; distinguish absent metadata from `None` and legitimate zero. Produce an independent metadata candidate without mutating the original nested list. | Float/tolerance, precedence, built-ins, unpacking, dictionary lookup, aliasing and copying. |
| F03 — Configuration snapshot comparison | Two small dictionaries with string keys and simple bounded scalar values plus a required-field set and one nested list of labels. Report missing required keys and changed key membership, inspect one optional field under a declared absent/null/zero policy, and build a separate snapshot with an independent list. | Set difference and symmetric difference, key validity, defaults, type conversion if text is supplied, equality vs identity and ownership. |

Each selected variant must have a clear input/output contract, fixed small collections, explicit valid domain and independent changed assumption. A sequential script, REPL sequence or isolated expressions with trace evidence are acceptable. Do not require arbitrary-size loops, advanced error handling, functions or classes before their owning module. Where selection or absent-data branching is needed, use minimal already-previewed conditional logic or an explicit paper trace of both branches combined with executable operations; do not assess later control-flow mastery here. For a paper-only part, record its scope and separately execute the core operations. Core executable behavior is mandatory.

### Minimum challenge evidence

1. Write input/process/output, valid-input assumptions, types, representation, units, missing-value policy, ownership boundary and output contract; explain an alternative you rejected.
2. Predict a normal case, a boundary case, a negative or explicitly unsupported case, and a counterexample to a tempting wrong approach. Use independent expected values, not output copied from the program.
3. Implement the selected challenge from your own design. Run at least three supported cases (normal, boundary, another meaningful supported case), plus one documented negative/unsupported investigation. Actual observed output and raw values where needed must be recorded. If an unsupported run is unsafe or impossible, document why and resolve mandatory evidence with the reviewer; do not fabricate a pass.
4. Change one requirement (e.g., new optional-field policy, repeated category, modified threshold, or changed ownership constraint) chosen after the first attempt. Write the new expectation first and rerun a fresh case and affected regression cases. Do not simply rename variables.
5. Demonstrate a fresh debugging case, explain first divergence, preserve the original expected result, correct it and rerun. Discuss representation/ownership choice and one practical limitation without referring to generated answers.

The challenge is not the module practice-question bank. The reviewer may choose another equivalent task after documenting the same competency requirements. A learner studying alone may perform a provisional attempt using unfamiliar input chosen in advance; mark the absence of an independent selector/reviewer honestly. No independent evidence is claimed merely because a task has been described.

## 7. Correctness, testing, debugging and evidence integrity

Use a table-driven ledger even when tests are manual. Calculate exact monetary expectations by an independent representation, temperature expectations by the mathematical formula at adequate precision, and collection/reference expectations by paper trace. Never derive expected results by running the implementation under test. Avoid checking only formatted text. Record output order only when the contract specifies it; compare sets by membership/equality, not printed order. Record expected exception type or unsupported scope when relevant. If a prediction is wrong, keep the original, explain the reason and record a revised independently justified expectation; do not silently rewrite a test after observing a bug.

For every failed case, identify the earliest incorrect state, trace variables, types, references and expression grouping, then change the smallest responsible part. Save the original or use a reversible scratch copy. Compare old and new observations and run the unchanged relevant tests plus a fresh case. If the expectation itself was erroneous, record a separate contract/expectation correction approved by the reviewer, including rationale and previous value; this is not a license to alter an oracle to fit faulty code.

### Technical defense prompts (reviewer selects fresh inputs)

Explain why your monetary representation is exact in the bounded contract; how a wrong scale/offset or floor division affects temperature; why zero and empty are not necessarily missing; when to use equality rather than identity; why repeated values matter for sums but not category membership; what mutating a nested object does to aliases; how `get()` defaults behave; how hashability limits keys; and what a failing test actually demonstrates. For a new small change selected at review, state the affected contract, predict its behavior, edit the code without AI and verify the impacted cases. A memorized explanation without working independent modification is insufficient.

## 8. Scoring rubric and hard gates

The following four dimensions and 80-point threshold reproduce the **proposed** category rubric. The per-criterion allocation is a module-specific operational design. Score each criterion once, using evidence references. Assign full points only when all described behaviors are verified; assign half points when a genuine correct partial demonstration exists but a noncritical aspect is incomplete (or the partial work is correct while required work is still incomplete); assign zero when an assessed criterion has no supporting evidence or an incorrect demonstration. Leave genuinely unassessed or blocked criteria pending until assessed. Keep half-point precision; do not round up to reach 80. Points are a diagnostic measure, not permission to skip mandatory evidence. Do not count optional extensions as bonus points.

| ID | Dimension | Max points | Full-credit evidence |
|---|---|---:|---|
| C1 | Correctness | 12 | V01–V15 exact money, both raw conversions, display and I/O contract. |
| C2 | Correctness | 8 | Correct conversion, numeric representation, expression and string behavior across lesson/sample evidence. |
| C3 | Correctness | 10 | Correct collections, identity, equality, hashing, mutation/ownership and missing-value behavior. |
| C4 | Correctness | 10 | Independent challenge and project variation satisfy the stated contracts and changed assumption. |
| R1 | Independent reasoning | 10 | Own-word mechanism explanations and limitations across all six subcategories. |
| R2 | Independent reasoning | 8 | Predicted traces, IPO, type/reference reasoning and independently derived expectations. |
| R3 | Independent reasoning | 7 | Independent implementation, fresh modification and defensible trade-offs without generated answers. |
| T1 | Testing | 8 | Complete project fixture ledger, unsupported policy evidence and metamorphic checks. |
| T2 | Testing | 6 | Lesson and challenge normal/boundary/negative evidence, independent expected results and reproducible run. |
| T3 | Testing | 6 | Required fault detection/restoration, diagnosis, unchanged reruns and regression tests. |
| S1 | Readability/safety | 5 | Meaningful names, appropriate types, simple scope and clear units/contracts. |
| S2 | Readability/safety | 5 | Authorized safe execution, bounded synthetic data, no unnecessary dependencies or dangerous parsing. |
| S3 | Readability/safety | 5 | Honest traceable evidence, documented limitations, AI-use disclosure and version/command record. |
| **Total** | | **100** | Correctness 40; independent reasoning 25; testing 20; readability/safety 15. |

### Non-compensable critical conditions

Mark each `PASS`, `FAIL`, `BLOCKED` or `NOT RUN`. A `PASS` needs actual evidence and a justified reviewer decision. An unresolved noncritical weakness may receive partial score, but an unmet mandatory requirement cannot be treated as optional. The following hard conditions must all pass regardless of score:

| ID | Required condition |
|---|---|
| H01 | Entry evidence P01–P04 and mandatory L01–L23 coverage and W01–W07 evidence are verified; no untested critical case or required competency evidence gap. P05 procedural approval is evaluated separately for formal progression. |
| H02 | All project A01–A10 accepted under the brief; 15/15 valid fixtures pass and unsupported policy honestly assessed. |
| H03 | Core numerical representation, precision and contract behavior are correct; no incorrect money/temperature result or other unresolved essential behavior. |
| H04 | Critical object/collection semantics are correct: ownership, equality/identity, hashable keys, duplicates, zero vs absence; no unresolved data-loss or unintended mutation defect. |
| H05 | Independent module challenge, variation, fresh change and explanation are genuinely demonstrated; no dependence on generated solution or inability to defend core behavior. |
| H06 | Critical tests actually run, independent oracles preserved, mandatory fault detection/restoration and regression evidence present. |
| H07 | Safety, privacy and evidence integrity verified; no fabricated evidence, hidden failures, unauthorized execution or unresolved unsafe practice. |

### Decision procedure

Determine learner status in this order (not an implementation assignment):

1. If any hard condition is `FAIL`, or a demonstrated score is below 80, record `REMEDIATE`. Also record any blockers; failure is not hidden by a simultaneous blocker.
2. Otherwise, if any hard condition is `BLOCKED` or `NOT RUN`, a mandatory assessment item is unresolved, or the score is not yet established, record `BLOCKED / PENDING` and identify the missing evidence.
3. Otherwise, if all hard conditions are `PASS`, all mandatory items are verified, and the score is at least 80, record `MEETS PROPOSED COMPETENCY GATE`.
4. Formal progression requires P05, applicable approval, available shared standards, prerequisite signoff and the independent reviewer/acceptance process where required. If absent, record `PROVISIONAL — FORMAL PROGRESSION BLOCKED` even when competency evidence meets the proposed rule. A formal document freeze is a separate process; do not report either status as the other. Never assign approval automatically from the point total.

For example, 100 points with H03 failed requires remediation, 80 points with all mandatory evidence verified can meet the proposed competency gate, and 79.5 points with all hard conditions passed is below threshold. With unassessed criteria, a provisional subtotal is not an established score; mark it pending rather than treating missing rows as a completed score of zero. A known failed hard condition remains a failure even before the score is established. No learner score is prefilled here.

### Mandatory versus optional

Mandatory competency evidence: P01–P04, all L records, W packages, all A and H conditions, the assessment score, remediation of unresolved critical issues and the final decision/evidence record. P05 is mandatory for formal progression, even when the proposed competency gate is met. Optional: additional exercises, automated test harness, pytest parametrization, extra input validation beyond the baseline, additional profiling, more complex CLI structure, or additional readings. Optional work cannot replace or add bonus credit to mandatory evidence. If you claim a guarded input policy or other optional behavior as part of the submitted contract, verify that claim; an unverified extension is not accepted as correct.

## 9. Evidence and assessment record (complete independently)

Use the applicable approved shared templates when available. This minimal ledger is a local organizational aid, not a replacement for those templates. Keep evidence in the learner scratch workspace, not as additional files in the original curriculum inventory.

| Field | Learner/reviewer entry |
|---|---|
| Learner / reviewer / assessment mode | |
| Assessment date / attempt ID / applicable standards version | |
| Interpreter / OS / execution command / artifact version | |
| Prerequisite evidence P01–P05 | |
| Declared project policy and exact-money representation | |
| Challenge family / selected data / changed assumption | |
| Independent and AI-assisted attempt declaration | |
| Evidence location and unresolved limitations | |

### Requirement, execution and trace ledger

| ID / owning lesson or gate | Input and precondition | Expected result (before run) | Observed result / exception / trace | Artifact and command | Status | Explanation / correction / rerun |
|---|---|---|---|---|---|---|
| | | | | | | |

Keep original attempts and a fresh evidence record for each reassessment. Use `PASS`, `FAIL`, `NOT RUN`, `BLOCKED`, `UNSUPPORTED — BASELINE` where appropriate to the *test record* (not as a hard-gate pass). Never treat a blocked required valid test as an acceptable unsupported input.

### Score and decision ledger

| Criterion | Max | Awarded | Evidence IDs and rationale |
|---|---:|---:|---|
| C1 | 12 | | |
| C2 | 8 | | |
| C3 | 10 | | |
| C4 | 10 | | |
| R1 | 10 | | |
| R2 | 8 | | |
| R3 | 7 | | |
| T1 | 8 | | |
| T2 | 6 | | |
| T3 | 6 | | |
| S1 | 5 | | |
| S2 | 5 | | |
| S3 | 5 | | |
| Total | 100 | | |

| Hard gate | Status | Evidence / blocker |
|---|---|---|
| H01 | NOT RUN | |
| H02 | NOT RUN | |
| H03 | NOT RUN | |
| H04 | NOT RUN | |
| H05 | NOT RUN | |
| H06 | NOT RUN | |
| H07 | NOT RUN | |

**Learner competency status:** NOT ASSESSED.  
**Formal progression status:** NOT APPROVED / PENDING APPLICABLE SIGNOFF.  
**Document approval/freeze:** tracked separately under the curriculum review process.  
**Remaining gaps, next reassessment and reviewer decision:** ____________________

## 10. Targeted remediation and reassessment

Do not repeat the entire module indiscriminately. Locate the owning lesson, diagnose the cause and produce new independent evidence. Use the following map for common failures; the IDs refer to §3.

| Observed deficiency | Owning lessons | Targeted remediation and new evidence |
|---|---|---|
| Script/REPL, naming, syntax or text input confusion | L01–L04 | Reproduce the smallest failure, explain the diagnostic and run a fresh script with predicted output. |
| Wrong money type, rounding, grouping or tolerance | L05–L08, L19, L22 | Derive expected arithmetic independently, compare representations, test a fresh fractional or boundary case and rerun all affected project fixtures. |
| Wrong text normalization or formatting | L09–L10, L04 | Compare a fresh text boundary, justify normalization, check raw value versus presentation. |
| Accidental mutation, aliasing or wrong ordered record | L11–L14, L20 | Draw a before/after reference trace, implement an isolated change, prove preservation/independence and verify a fresh nested case. |
| Lookup defaults, ordering, uniqueness or set membership | L15–L18 | Trace key presence and values, construct a counterexample with duplicates or a missing field, check membership and equality rather than print order. |
| Conversion or truthiness mistakes; missing values overwritten | L19, L23 | Explicitly separate absent/null/zero/false/empty, choose a suitable policy, rerun a fresh boundary/negative case and the affected challenge/project check. |
| Incorrect identity/equality/hashability or reliance on caching | L21, L17–L18 | Compare equal separate objects, aliases and valid/invalid keys using independently derived expectations; avoid identity tests for ordinary values. |
| Inappropriate built-in or missing empty-case policy | L22, L19, L23 | Define empty/mixed-input contract, select appropriate operation and reproduce with new values. |
| Weak tests, hidden failures or inability to explain | M01 IPO and requirements; relevant L01–L23; brief §§10–14 | Return to requirements and independent expectations, reproduce failures, correct or escalate integrity issue, implement a new independent change and defend it. |

### Reassessment cycle

1. Record failed requirement, evidence, owning lesson, reproduction input and expected/observed values. Keep any integrity/safety incident visible.
2. Explain root cause; study the specific owning lesson. Guided hints or AI-assisted remediation may follow a genuine attempt under the shared rules, but cannot substitute for the reassessment.
3. Practice a new variant independently; predeclare expected results and relevant boundary checks. If a task itself is wrong, obtain a justified requirement correction separately.
4. Correct the affected code or explanation, rerun unchanged tests, run the fresh variant and all affected regression cases. For calculator corrections rerun the valid suite as required by the brief; rerun affected unsupported/guarded and metamorphic checks too.
5. Repeat the no-AI defense or fresh coding task if independence or explanation was deficient. Record the new attempt, updated scores and hard-gate statuses. Preserve previous evidence and report remaining blockers rather than averaging incompatible attempts.
6. Update the progress tracker only after the applicable reviewer accepts the new evidence. If still unsuccessful, continue targeted remediation. A learner who cannot run an interpreter remains competency-blocked rather than passing on paper alone. Missing required standards block formal progression even if competency evidence is otherwise adequate.

| Gap ID | Owning lesson | Reproduction / cause | Revision task | Original tests / fresh variant / result | Reassessment and reviewer status |
|---|---|---|---|---|---|
| | | | | | |

## 11. Exit and progression

A learner meets the proposed competency gate only after the complete decision procedure in §8. Formal progression also requires applicable approval and signoff. Project acceptance is necessary, not sufficient. Do not count drafted or reviewed curriculum files as completed learning. When approved, proceed to [Module 03 — Control Flow and Iteration](../03-Control-Flow-and-Iteration/README.md), using M02 values, operators, truthiness and collection state as its prerequisites. Revisit function architecture in M04, collection algorithmic habits in M05 and comprehensive exception handling in its later owning module. No production AI engineering readiness is claimed at this foundational gate.

Retain original and corrected evidence for later assessments. If mastery is not demonstrated, use the owning lesson and [practice questions](practice-questions.md) for targeted revision; consult the detailed [module roadmap](roadmap-Python-Core-Language-and-Data-Types.md) when available. Do not advance solely because the sequential file inventory is complete.
