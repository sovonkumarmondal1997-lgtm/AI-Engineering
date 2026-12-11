# Module 06 — Completion Gate: Exceptions, Validation, and Resource Management

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** `06-Exceptions-Validation-and-Resource-Management/`  
**File:** `completion-gate.md` · Module root · 12/88 category · 12/14 module  
**Baseline:** CPython 3.13; standard library; local CPU and authorized scratch directory.

## 1. Purpose, authority and decision rule

This is the module's evidence-based competency gate, not another theory lesson, a solved project, or a certificate of production readiness. Use the [module README](README.md) for entry diagnostics and study order, the eight linked lessons for detailed contracts, and the [project specification](Projects/01-validated-input-and-resource-cleanup-lab.md) and [project README](Projects/README.md) for practical acceptance. The category roadmap supplies the exit requirements. Any subsequently supplied approved stage policy takes precedence; do not silently replace a stricter requirement. This gate implements the authorized category roadmap and generation prompt as the current curriculum baseline. The original shared evidence, test and code review template bodies are unavailable; use the explicit evidence fields here provisionally under that authorization and reconcile them with the approved templates if supplied.

**Exit outcome:** independently build explicit input contracts and recovery rules, diagnose failures, preserve meaningful causes and demonstrate cleanup under successful and exceptional execution. Transfer these skills into Module 07's file-processing and CLI work.

All mandatory requirements in this document and all applicable frozen lesson/project gates must pass with observed evidence. A critical failure, missing mandatory evidence or unassessed competency blocks progression; no score, elapsed time, number of green tests or author-side review can compensate. Optional extensions are not required unless a learner claims their support. A learner's completion is not inferred from the existence or freeze of curriculum files. At issue, all learner results are unassessed.

## 2. Entry readiness and assessment conditions

Before assessment, complete the six entry diagnostics in the module README: types and Boolean expressions; branches and loops; pure functions; strings and collections; problem formulation; local execution. Use C01 modules 02–05 and Computer Fundamentals terminal knowledge to remediate gaps. No later course is a prerequisite: minimal file APIs and exception subclass syntax are already introduced in this module. Complete the eight lesson mastery checks in learning order (01, 02, 03, 04, 06, 05, 07, 08). Then complete the independent lab. The roadmap's 20–30 hours including the 4–6 hour lab is a planning estimate only.

| Condition | Required practice |
|---|---|
| Environment | CPython 3.13 baseline; terminal and editor; no external packages required. Record actual interpreter, version, OS, working directory and command flags. Document alternate executable name (`python3` or `py -3.13`) if needed. |
| Assessment independence | First attempt the retrieval questions, predictions, code and test design without AI or complete solutions. Documentation may be consulted during implementation; the final teach-back, unseen variation and independent debugging are performed without AI. |
| Permitted support | After recording an independent attempt, request focused hints or feedback; disclose assistance and verify any edits. Do not substitute AI-generated explanations, results or complete tests for independent evidence. |
| Evidence boundary | Use only synthetic, bounded fixtures and a learner-owned scratch workspace; redact personal paths, payloads and credentials. Never modify frozen curriculum documents to record progress. |
| Review conditions | A reviewer may inspect code, tests, actual results, diffs and fresh variations. Self-review can establish observed evidence but must be labelled self-review, not independent human approval. A reviewer not available is a disclosed limitation, not invented sign-off. |
| Attempts | No speed-based pass. Record a first result before correction, remediate and reassess affected gates. Preserve the original test contract. |

## 3. Competency map — lesson-level evidence

For each row, submit the lesson's own entry checks, independent example(s), guided results, negative test, explanation of mechanism, all independent exercises and mastery record. The evidence column specifies a minimum module-level observation; it does not replace more detailed lesson requirements. Where a lesson proposes a recall threshold, apply that lesson's guidance and remediate gaps; all critical checks remain non-compensable. Use a fresh variation when demonstrating mastery rather than just repeating a supplied output.

| ID / lesson in dependency order | Required theoretical understanding | Independent practical evidence and negative observation |
|---|---|---|
| L01 — [Exceptions, validation and useful errors](SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md) | Type vs value errors, conversion and domain rules, validation before use, caller owns policy. | Own pure quantity parser and validator; exact 0 and 1000 accepted; wrong types, empty, nonnumeric, negative, oversized and 1001 rejected under declared contract. Zero is not a failure sentinel. Guided tests, both mutations and restored suite per lesson. |
| L02 — [Syntax, runtime and logic errors and tracebacks](SC01-Error-Taxonomy-and-Exception-Handling/02-syntax-runtime-and-logic-errors-and-tracebacks.md) | Parsing vs execution vs incorrect behavior; frames, cause, symptom and root cause. Logic defects may or may not raise exceptions. | Three minimal failures (syntax defect in separate script, runtime exception, logic defect), traceback/caller interpretation, independently calculated expected value, corrected smallest cause and regression test. Complete guided average lab (19 cases) and both mutation checks. |
| L03 — [Try, except, else, finally and raise](SC01-Error-Taxonomy-and-Exception-Handling/03-try-except-else-finally-and-raise.md) | Narrow protected region, handler selection, success-only else, re-raise, cleanup on ordinary exit; failures in handler/else/finally. | Predict and trace normal and exceptional paths, inject an unexpected failure outside the parser handler, verify propagation and actual StringIO closure; guided 22 cases, both mutations and restored pass. |
| L04 — [Exception hierarchy, specific catches and cleanup](SC01-Error-Taxonomy-and-Exception-Handling/04-exception-hierarchy-specific-catches-and-cleanup.md) | Inheritance, specific before broader, Exception vs BaseException, ownership and partial acquisition. | Demonstrate real missing file, simulated permission denial, control exception propagation, and closure of first resource if later acquisition fails; distinguish actual and simulated failures. Verify borrower stays open until owner closes; guided suite and both mutations. |
| L06 — [Exception chaining, notes and custom hierarchies](SC01-Error-Taxonomy-and-Exception-Handling/06-exception-chaining-notes-and-custom-hierarchies.md) | Domain hierarchy, implicit context vs explicit cause, `from None` display suppression, safe notes and re-raising. | Translate a conversion error; verify `__cause__` identity/type, context retained when display suppressed, safe record-number note order and unexpected failure propagation. Guided 19 methods in normal/optimized mode and both mutations; no raw marker in outward error. |
| L05 — [With statement, resource lifetime and file-handle cleanup](SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md) | Acquisition, ownership, borrowing, ordinary exit, cleanup failure, closing vs durability. | Retain actual temporary-file handles and observe `.closed` before safety cleanup after success and failure; demonstrate second acquisition failure, no invented handle on failed acquisition, and no false success if cleanup fails. Guided suite and both mutations. |
| L07 — [Validation at boundaries and fail-fast vs recovery](SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) | Trust boundaries; syntactic/semantic checks; text conversion vs structured exact type; fatal vs recoverable, bounded retry and idempotency awareness. | Validate configuration before processing; reject Boolean and numeric-string quantities at structured boundary; strict/quarantine accounting, exact rejection budget, no complete report on abort, unexpected error propagation, safe simulated retry. Guided suite and both mutations. |
| L08 — [Assertions are not untrusted-input validation](SC03-Boundary-Validation-and-Recovery-Policy/08-assertions-are-not-untrusted-input-validation.md) | `assert`, `__debug__`, optional internal invariant vs mandatory contract, side effects and optimization. | Compare assertion-based and explicit range checks in normal/optimized execution, independently enforce required validation and cleanup, show framework tests still detect errors under optimization. Guided suite and both mutations; record mode claims accurately. |

### Required library/API competence

Demonstrate these through the rows above and project, not memorized signatures alone. Explain what each call owns or returns and what failure means.

| Mechanism | Evidence of competent use |
|---|---|
| `int`, `type`, `len`, string operations and simple collections | Correct declared type, grammar, length and range checks; expected conversion exceptions; exact report keys, ordered accepted/rejected records and independently computed totals. |
| `try`, `except`, `else`, `finally`, `raise`; built-in exception classes | Trace branch selection, preserve unexpected errors, select specific catches and do not accidentally catch unrelated source errors as record errors. |
| Custom exception subclasses, `__cause__`, `__context__`, `add_note` | Stable public category and safe position note; preserved internal cause when defined, without fabricating one for direct range rejection. |
| `open` or `Path.open`, `with`, `read(size)`, `.closed`, `tempfile.TemporaryDirectory` | Authorized temporary fixtures, UTF-8, bounded reading, ownership and closure observed on actual acquired handles; explain why a character cap is not a disk-byte or total memory cap. |
| `unittest` methods (`assertEqual`, `assertRaises`, `assertIs`, `assertTrue`), test fixtures, optional `subTest` | Tests compare exact outcomes, type, identity and state; cleanup test-owned leaks even on failure; preserve useful tests under `-O`. |

Do not require advanced context-manager implementation, formal OOP design, general CSV/JSON parsing, production logging, networking, database transactions or later frameworks. Test doubles are permitted for controlled failure injection; they do not replace actual-file cleanup evidence.

## 4. Mandatory module exit checks

Record each ID with evidence references and a decision. These checks operationalize the category roadmap; use the project contract's exact error codes and report fields wherever testing the project. Checks overlap the project gates on purpose; reuse a genuine artifact rather than counting it as multiple distinct executions.

| ID | Check and pass condition | Evidence to inspect |
|---|---|---|
| G01 | Entry readiness and all eight lesson gates: independent examples, explained mechanisms, observed negative tests, lesson assessments and exercises completed. | Six diagnostics; L01–L08 evidence index in dependency order; outstanding gaps closed. |
| G02 | Classify, reproduce and diagnose syntax, runtime and logic defects; repair and demonstrate regression protection. | Separate malformed scratch script, trace with relevant caller/frame, wrong output and independent oracle; before/after result. |
| G03 | Pure parser accepts text `'0'` and `'1000'` as exact integers; rejects `'-1'`, `'1001'`, `''`, `'abc'`, and wrong types; no silent fallback or Boolean coercion. | T01–T06; boundary/negative observations; exact class/code and cause where applicable; type check independent of value equality. |
| G04 | Correct clause semantics and specific handlers; explicit cause for translated conversion/source errors, safe notes; unexpected errors propagate unchanged where contract requires. | L03/L04/L06 traces; T03, T10, T17–T18, T23–T26 as applicable; injected identity and safe diagnostic evidence. |
| G05 | Missing file is explicitly classified and not treated as empty; malformed UTF-8 fails as source error; invalid config opens nothing. | Real missing and malformed fixture tests; T16–T20 and T26; distinguish simulation from actual acquisition. |
| G06 | Actual acquired handle closes after success and exceptional exit; strict rejection, budget abort and injected failure do not leak; cleanup failure does not become false success. | L04/L05; T21–T23, T25. Retain handle references and record state before test-owned safety cleanup; identity of injected error. |
| G07 | Correct processing and recovery: strict abort vs quarantine continuation, correct counts/reasons/quantity total and exact budget behavior, no complete report for aborted batch. | T09–T16, T27; independent expected report, count reconciliation, fatal-source and invalid-config checks. |
| G08 | Required external validation, security decisions and side effects remain active under optimization; original meaningful tests detect both deliberately introduced defects, restored suite passes. | Normal and `-O` transcripts; optional `-OO` claim only if tested; L08, T28 and mutation diffs/results. |
| G09 | Bounded and safe local execution: no secret leaks, no external I/O beyond authorized scratch scope, no uncontrolled resource use; reproducible environment and unchanged input. | T24 plus safety inspection, limits, redacted transcript, clean run, fixture and command records. |
| G10 | Complete project acceptance: M1–M7, T01–T28 and A1–A9 satisfied without weakening their contracts. | Project deliverables, scenario-to-test map, acceptance record and reproduction evidence. |
| G11 | Independent conceptual retrieval and practical defence: predict, implement, modify, debug and justify new cases without AI; all critical misunderstandings remediated. | Lesson teach-backs; practice-bank attempt when available; independent defence record in §7. |
| G12 | Evidence integrity and progression: no fabricated, skipped or unresolved mandatory observations; all affected checks re-reviewed after repairs. | Complete evidence manifest, status decision, gaps/remediation record and sign-off basis. |

**Critical fail examples:** accepting invalid required data under optimization; returning a successful empty result for a missing/unreadable source; swallowing an unexpected failure; missing required cause or category; false record/accounting success; leaked owned handles; publishing sensitive raw diagnostics; uncontrolled I/O; weakening tests; fabricated evidence; inability to independently explain and correct required behavior. Any failed mandatory check blocks the gate, including those not listed here.

## 5. Integrated project acceptance

The [project specification](Projects/01-validated-input-and-resource-cleanup-lab.md) is the authority for the complete fixture grammar, error codes, limits, required observations and deliverables. Keep its M1–M7 milestones, T01–T28 minimum scenario matrix and A1–A9 gates intact. Do not invent a second project, require an external framework, or copy the author-side feasibility prototype. The table below is an evidence routing index, not a replacement contract.

| Project gate | Evidence required at module review | Status |
|---|---|---|
| A1 — contract | T01–T08: exact parser/record contract including grammar, type, length, range, precedence and note. | Not assessed |
| A2 — source | T14–T20 and T26: framing, limits, configuration before open and actual missing/encoding failure. | Not assessed |
| A3 — correctness | T09–T13, T27: entire report equality, budget, reconciliation, no report on abort. | Not assessed |
| A4 — resource lifetime | T21–T23, T25: actual retained handle closure and injected exception identity. | Not assessed |
| A5 — error contract | Stable class/code, explicit cause when required, safe note, unexpected error propagation. | Not assessed |
| A6 — required validation | Same required rejection in normal and optimized mode; no essential assertion-based checks or side effects. | Not assessed |
| A7 — test integrity | T01–T28 all observed, both mutations detected, unchanged suite passes after restoration. | Not assessed |
| A8 — safety and reproducibility | T24, bounded synthetic scratch work, clean rerun, observed evidence and limitations. | Not assessed |
| A9 — independent engineering | Explain, modify and debug without AI; unseen variation and decision rationale. | Not assessed |

Submit learner-owned `lab.py`, `demo.py`, `test_lab.py`, `notes.md` or documented equivalents, synthetic fixture generation and actual results. The specification's guided cleanup probe is preparation only. A passed probe, author feasibility test report or copied implementation does not establish learner acceptance. Ensure no live external system, real customer data, arbitrary callbacks from untrusted users, or OS permission modifications are used. A failed acquisition has no acquired handle to close; never report an imaginary closure.

## 6. Verification procedure and reproducibility

1. In the authorized scratch directory, inspect the exact environment and source/test revision. Record the interpreter executable locally (redact personal paths in shared evidence), version, OS and command flags. If Python is missing or differs from the baseline, record the actual environment and resolve compatibility before passing.
2. Derive expected cases from the written contract before running code. Map every T01–T28 scenario to a test or documented observation; related cases may share one method but no required case may be skipped. Count methods, subcases, processes and skips separately. The same fixture and test suite must be used across execution modes.
3. Run the project commands below after creating your own implementation and test module. These are prospective commands for the learner, not claimed results.

```text
python -E --version
python -E -c "import sys; print(sys.flags.optimize, __debug__)"
python -E -O -c "import sys; print(sys.flags.optimize, __debug__)"
python -E -m unittest -v test_lab
python -E -O -m unittest -v test_lab
```

Expected mode observations: `0 True` then `1 False` from the two `-c` commands. `-E` ignores Python-specific environment variables. If you claim `-OO` support, also run:

```text
python -E -OO -c "import sys; print(sys.flags.optimize, __debug__)"
python -E -OO -m unittest -v test_lab
```

Expected mode observation: `2 False`. `-OO` also omits docstrings; this optional project mode does not waive any mandatory lesson-specific mode check. Use the equivalent module name if your documented test file differs. In a POSIX shell inspect `$?` immediately after the process; in PowerShell inspect `$LASTEXITCODE`. Do not interpret zero exit status alone as test completeness. Inspect discovered tests, actual per-case checks, errors, failures and skips; an unobserved required case blocks acceptance.

4. Verify actual resource ownership separately. Retain the real file handle through the observation, inspect open state during reading and `.closed` after normal and failure paths, before test-owned cleanup. Distinguish real temporary-file operations from synthetic permission, read and interruption failures. Check original injected exception identity where required. Closing after a test assertion is safety cleanup, not proof the production code closed it. Do not deliberately break permissions, fill a disk or force process termination.
5. In disposable copies, introduce the two specified defects separately: required range validation replaced by an assertion or bypassed; and managed acquisition replaced by an unmanaged handle left open during injected failure. Keep test expectations unchanged. For each mutation record the diff, exact test, execution mode, observed non-passing result and reason; an unrelated import/syntax failure is not successful mutation detection. For the handle defect, retain and close the actual leaked handle in test-owned cleanup. Restore the original implementation, compare bytes or diff, then rerun the complete normal and optimized suites (and optional mode if claimed). Do not leave mutant code in your submission.
6. Reproduce from a clean scratch workspace with documented source and fixture creation steps. Record actual stdout/stderr summaries and exit statuses, environment and limitations. No secrets or raw diagnostic payloads in shared logs. Test errors, skips, failures and blocked execution must be honestly labelled. Record before/after evidence and rerun affected gates after changes.

## 7. Independent assessment and engineering defence

The upcoming `practice-questions.md` is the scheduled retrieval and practice bank (13/88, 13/14); it is not yet supplied at this gate's issue. Attempt its applicable questions independently before consulting answer cues once available. Revisit weak concepts after a day and a week as the roadmap recommends. This gate does not invent the future question bank or its score. Before final module progression, complete the bank and close any gaps it reveals. Until available, mark that part of G11 blocked; the curriculum author may still freeze this gate document independently.

Use the following assessment tasks to establish transferable competence, not to replace the project or provide its solution. For each, first write a prediction or contract, independently implement or trace the requested change, run relevant positive and negative tests, and explain the observed result. Keep the original project contract intact: variations are separate scratch tasks or new input fixtures. No complete solutions or expected implementation code are provided here.

| Defence task | What the learner must independently demonstrate | Acceptance observation |
|---|---|---|
| D01 — trace diagnosis | Reproduce a small nested runtime error, a separate syntax defect and a plausible wrong total. Identify the underlying fault and smallest correction. | Correct classification, frame interpretation, independent oracle, regression case; cannot merely recite traceback text. |
| D02 — contract variation | In a separate pure function, specify an integer domain with a different finite bound; predict valid boundary, wrong type, empty and nonnumeric cases according to its declared interface. | Explicit checks and documented error categories; original project remains unchanged; observed normal/optimized rejection. |
| D03 — failure routing | Trace `try`/`except`/`else`/`finally` for a new failure raised in a success branch, and explain why a broad handler is unsafe. | Accurate execution prediction, unexpected failure reaches responsible caller, cleanup evidence. |
| D04 — diagnostic translation | Translate a conversion failure into a domain exception, preserve cause, add a safe note, explain context suppression. | Identity/type and note inspection, no confidential synthetic marker in outward representation. |
| D05 — resource ownership | Acquire a real file, inject a failure after a read, and demonstrate actual closure; explain failed acquisition and borrowed resource boundaries. | Retained actual handle closes before test-owned cleanup; original failure reaches observer; real and synthetic evidence distinguished. |
| D06 — recovery and reconciliation | Use a fresh bounded synthetic project fixture with two invalid reasons and duplicate valid IDs. Predict every report field before running; compare strict and quarantine at exact and exceeded budget. | Entire report matches independent expectation; duplicate policy follows specification; no partial report on abort. |
| D07 — optimization and test integrity | Explain why replacing a mandatory check with `assert` can break validation and why framework test methods remain useful. Demonstrate defect detection and restoration. | Both mandatory modes tested; required validation remains active after restore, tests unchanged. |
| D08 — engineering decision | Explain source vs record failure, caller-owned policy, bounded work, cleanup failure, redaction and later transfer into Module 07. Modify or debug a fresh case selected after first submission. | Clear rationale tied to contract, actual test and correction; independently defend limitations without AI. |

Assessment criteria: correct explanation, accurate prediction, independently written/modified code where required, meaningful negative evidence and regression verification, safe execution, and ability to justify trade-offs. All required tasks must be demonstrated correctly after remediation; no aggregate grade substitutes for a failed critical criterion. A reviewer can choose a new synthetic input within the existing contract to reduce memorization. If independently reviewing your own work, prepare a fresh case after the initial attempt and clearly label the limits of self-assessment. Where human review is available, record reviewer identity/role only with permission.

## 8. Required evidence and review record

Maintain an evidence manifest outside the canonical curriculum tree. One artifact can support more than one gate, but identify the actual case, method and run rather than multiplying the counts. Templates below are blank learner records. Do not fill them from author-side feasibility outputs or expected examples.

| Evidence bundle | Contents |
|---|---|
| E01 — environment and prerequisites | Date, interpreter/version, OS, mode flags, local workspace, dependencies, six entry diagnostics and remediation. |
| E02 — lesson portfolio | Eight lesson records, independently written examples/exercises, predictions/observations, negative tests, conceptual explanations and each lesson gate. |
| E03 — project implementation | Source revision, learner source/demo/test/notes, fixture generation, public contract, milestones and architecture/ownership rationale. |
| E04 — verification | T01–T28 map, exact command, mode, discovered count, case counts, results, exit status, actual reports and failure classification. |
| E05 — resource and safety evidence | Actual retained-handle observations (before test-owned cleanup), safe exception category/cause/identity evidence, real vs injected label, bounds and redacted results. |
| E06 — test integrity and changes | Both mutation diffs, failed relevant tests, restoration evidence, full-suite reruns, original defect and regression evidence. |
| E07 — independent reasoning | D01–D08 results, practice-bank attempts and gap corrections, new fixture, no-AI modification/debugging, AI assistance disclosure. |
| E08 — final review | A1–A9 and G01–G12 statuses, evidence references, unresolved limitations, assessment date, reviewer/self-review basis, decision and handoff. |

### Per-observation evidence template

| Field | Learner record |
|---|---|
| ID / linked gate / lesson / scenario | |
| Date, code/test revision, environment and mode | |
| Synthetic input, configuration and expected behavior | |
| Exact command and test name | |
| Actual output/result/category/state and exit status | |
| Test method count / nested cases / skips (if applicable) | |
| Actual file state before test-owned cleanup (if applicable) | |
| Evidence location (redacted transcript or artifact) | |
| Decision, defect, limitation and remediation | |
| AI assistance (none, or exact role and independent verification) | |

### Gate tracker (fill after evidence review)

| Gate | Status | Evidence references | Gap / next action |
|---|---|---|---|
| G01 | not started | | |
| G02 | not started | | |
| G03 | not started | | |
| G04 | not started | | |
| G05 | not started | | |
| G06 | not started | | |
| G07 | not started | | |
| G08 | not started | | |
| G09 | not started | | |
| G10 | not started | | |
| G11 | not started | | |
| G12 | not started | | |

Use roadmap status vocabulary: `not started` (no attempt), `in progress` (assessment or remediation underway), `blocked` (failed or unavailable mandatory requirement prevents progression), `passed with observed evidence` (all requirements for that row actually verified). `Not assessed` elsewhere describes the initial state, not a pass. Record skipped optional work separately. A failed test is an observed failure; do not relabel it as a successful result. If required evidence cannot be reproduced, reopen the affected gate. The final decision is only passed when every mandatory row and every applicable underlying requirement is satisfied.

## 9. Gap identification, targeted revision and reassessment

| Observed gap | Return to | Required reassessment |
|---|---|---|
| Cannot trace branch/loop or write pure function | C01 modules 02–05 and README entry diagnostics | Solve a fresh small problem; explain contract and predict negative case. |
| Invalid value accepted or wrong type coerced | L01, L07, L08 | Reproduce exact bad input, repair explicit checks, rerun boundary and both mode tests. |
| Logic error unnoticed or traceback misunderstood | L02 | Minimal reproducer, independent expected result, root-cause explanation and regression. |
| Wrong handler, swallowed unexpected error or false success in cleanup | L03, L04 | Trace control flow, narrow handler, inject new unexpected failure and verify cleanup. |
| Lost cause, unsafe notes or incorrect custom hierarchy | L06 | Test cause/context, note, specific matching and safe outward representation. |
| Handle leaked, acquisition/ownership confused | L04, L05 | Observe real handle before test cleanup; success, failure and partial acquisition; rerun regression. |
| Incorrect recovery policy, budget or totals | L07 and project M3–M4 | Independent complete report oracle, exact budget and next rejection, invalid config before open. |
| Tests ineffective under optimization or changed to hide failure | L08 and project M6 | Restore unchanged meaningful tests, repeat mutations and normal/optimized full suite. |
| Unsafe data, excessive resources or fabricated evidence | README safety and project A8; all affected lessons | Stop unsafe work; remove sensitive evidence from shared copies, reproduce safely, document correction honestly and re-review affected gates. |
| Cannot implement, modify or defend independently | Applicable lesson and project M7/A9 | Fresh no-AI attempt, explain each change, run new negative and regression cases. |

For every blocked or failed condition: (1) preserve the original safe evidence; (2) isolate the smallest reproducer and prerequisite gap; (3) predict a targeted correction before editing; (4) repair the responsible code or reasoning, not the test oracle to match a defect; (5) run the failed case, neighboring cases and the affected complete regression suite in required modes; (6) repeat independent explanation with a fresh fixture; (7) update the evidence manifest and re-review every affected gate. If remediation changes a shared behavior, reopen all dependent acceptance checks. Do not advance with an unresolved critical issue. Review again after a day and a week; retention practice is not an excuse to claim an unobserved result.

## 10. Completion decision and progression

**Mandatory:** all eight lesson checks and their independent work, entry prerequisites, project M1–M7/T01–T28/A1–A9, module G01–G12, observed positive/negative/resource/mutation evidence, mandatory normal and optimized mode tests, independent defence, safety, reproducibility and evidence review. The practice bank is required once supplied for the final gate decision. Never average critical failures into an overall score.

**Optional:** extra valid quantity sweeps, additional bounded edge cases, `-OO` for the project if support is not claimed, alternate OS/interpreter runs, independent human peer review where available, or additional simulated failure scenarios. These supplement, not replace, mandatory results. If claiming compatibility or a specific test outcome, provide actual evidence. No paid service, production deployment, advanced framework or external I/O is needed.

| Final assessment field | Learner record at issue |
|---|---|
| All mandatory G01–G12 passed with observed evidence | Not assessed |
| All project A1–A9 passed with observed evidence | Not assessed |
| Mandatory lesson and practice evidence complete | Not assessed |
| Unresolved critical findings | Not assessed — do not enter zero without review |
| Review basis and limitations | |
| Learner decision | not started |
| Date / next action | |

When all mandatory checks pass, record `passed with observed evidence`, retain the evidence manifest and proceed according to the authorized parent curriculum. If any remains failed or unavailable, mark `blocked`, complete the remediation loop and reassess. Module 07 — Text Files, Structured Data and CLI Programs will build on this module's validation, explicit error contracts, safe file ownership and failure propagation. Broader context-manager design, testing architecture and production security belong to their later curriculum owners.

**Separate author-side status:** this document is an assessment specification. The module-wide documentation freeze remains pending `practice-questions.md` and `roadmap-Exceptions-Validation-and-Resource-Management.md` and their comprehensive consistency review. These pending files are listed without active links until generated. The next scheduled authoring file is `practice-questions.md` (13/88 category, 13/14 module). Neither author-side freeze nor the existence of the lab grants learner acceptance or stage certification.
