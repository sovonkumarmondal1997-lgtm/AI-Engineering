# Module 02 Projects — Python Core Language and Data Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`

This directory is the navigation entry point for the module's independent practical project. Use it after studying the 23 technical lessons, before starting the calculator, and again when collecting evidence for the module completion gate. The project integrates input–process–output reasoning, Python types, numeric representations, expressions, conversion, formatting and verification. Collection and object-semantics skills are assessed through separate transfer activities rather than unnecessary features in the calculator.

## 1. Project index and status

| Project | Purpose | Specification status |
|---|---|---|
| [01 — Interactive Expense and Temperature Calculator](01-interactive-expense-and-temperature-calculator.md) | Independently build a bounded Python console script that adds two INR expenses exactly and performs both directions of temperature conversion. | Reviewed specification candidate; formal freeze pending resolution of prerequisites |

There is one original project brief in this directory. It is not an executable repository and does not supply a completed calculator. Learner implementation, execution evidence and acceptance have not been recorded here. Do not interpret the existence of the brief as permission to bypass prerequisite learning or the module completion gate.

```text
02-Python-Core-Language-and-Data-Types/
└── Projects/
    ├── 01-interactive-expense-and-temperature-calculator.md
    └── README.md
```

## 2. Prerequisites and readiness

Complete Module 01's computational-thinking work, including input–process–output, expressions, problem decomposition, preconditions, trace tables and expected test cases. Then complete all 23 technical lessons of Module 02 in their prescribed sequence. Use the [Module 01 overview](../../01-Computational-Thinking-and-Program-Design/README.md) and its [completion gate](../../01-Computational-Thinking-and-Program-Design/completion-gate.md) for prerequisite navigation.

| Module 02 lesson group | Readiness capability |
|---|---|
| SC01 — Interpreter, Syntax, Variables and Console I/O (01–04) | Run a script, use meaningful names, collect text and print labeled results. |
| SC02 — Numeric Types, Operators and Precision (05–08) | Select exact money representation, use true division and correct grouping, reason about float approximation and tolerances. |
| SC03 — Strings and Text Operations (09–10) | Normalize supported input text and format numeric output to two decimal places. |
| SC04 — Lists, Tuples and Sequence Operations (11–14) | Represent ordered fixtures, preserve duplicates, unpack fields and reason about shared nested values. |
| SC05 — Dictionaries, Sets and Membership (15–18) | Represent named fixture fields and detect missing required fields without destroying repeated expense observations. |
| SC06 — Type Conversion, Object Semantics and Built-ins (19–23) | Convert types deliberately, distinguish equality from identity, avoid unintended mutation, and preserve valid zero separately from missing data. |

Readiness is demonstrated by a prediction, a trace and an independently verified small example, not by time spent studying. Before coding, explain why adding two input strings is not numeric addition, why money should not be converted through `float`, why the inverse temperature formula requires grouping, and why zero is not missing. If unsure, revisit the relevant lesson and use a fresh example. The detailed lesson-to-project map and readiness diagnostic are in §§2–2.1 of the project brief.

Detailed control flow and iteration belong to Module 03; functions and scope belong to Module 04. Comprehensive exception handling is addressed later in C02's M06 (`06-Exceptions-Validation-and-Resource-Management/`). Do not require these later concepts for the minimum project.

## 3. Project contract at a glance

The project brief is the controlling specification; the following is a navigation summary, not a replacement for its full grammar, boundary policies or fixtures.

| Component | Input / responsibility | Expected behavior |
|---|---|---|
| Expense input and calculation | Two nonnegative INR amounts; each 0–999999.99 under the brief's unsigned decimal grammar | Exact sum using `Decimal` directly from text or integer paise; repeated amounts count separately. |
| Celsius to Fahrenheit | Independent Celsius reading in the supported range −273.15 to 1000 | Approximate finite float result from the stated conversion formula. |
| Fahrenheit to Celsius | Independent Fahrenheit reading in the supported range −459.67 to 1832 | Approximate finite float result from the inverse formula. |
| Console I/O | Four input lines, expense A, expense B, Celsius, Fahrenheit, in that order | One bounded session; three labeled result lines in the order total INR, Fahrenheit result, Celsius result. |
| Presentation and checks | Separate raw numeric results from display text | Two decimal places for display; exact money comparison, finite unrounded temperatures compared with `rel_tol=1e-12` and `abs_tol=1e-9`. |

Each raw input line is restricted to 32 characters before stripping. The complete lexical rules and limits are in §5 of the brief. Use synthetic test data. Do not treat a value as supported simply because a constructor accepts it.

The minimum design is sequential: collect input → convert representations → calculate each independent result → format and display → independently check evidence. One local script is sufficient. No database, web service, external dependency, class hierarchy, persistence or deployment is required.

**Failure policy:** the required baseline is valid-input-only, with explicit preconditions and documented unsupported outcomes. A guarded extension is optional and must actually reject every unsupported case before emitting successful results. Neither approach may silently replace invalid or missing values with zero. See §§3, 5 and 9 of the brief for the exact contract; do not advertise baseline behavior as robust validation.

## 4. Set up and run your own implementation

Use a local terminal and text editor with Python 3.12 as the instructional baseline. A compatible alternative interpreter is acceptable for practice if you record its actual version; it does not establish target-runtime verification. The standard library is sufficient (`decimal` and `math` as needed). No installation of external packages, accounts, administrator privilege, API keys or network access is required for the project.

Create your own scratch workspace in a directory you have permission to write to. Check that the filename is not already in use before creating or changing it. This example workspace is separate from the original curriculum tree:

```text
expense-temperature-practice/
├── calculator.py   # independently authored executable script
└── evidence.md     # design, expectations, actual runs, review and variation
```

After writing your script, open the terminal in that scratch directory. Use one available interpreter consistently. For example, if `python` is configured correctly:

```text
python --version
python calculator.py
```

On Linux/macOS, `python3` may be the available command; on Windows, `py -3.12` may select the installed 3.12 interpreter if the launcher and version are present. Check the version with the same command you will use to run the file. Do not run all command variants merely because they are listed. If Python is unavailable, record execution as blocked and complete paper design work first. The Markdown file itself is not a script to run.

### Expected first-run example (V01)

Enter these four text inputs separately, in order, when prompted:

```text
125
250
0
212
```

Expected result lines (not an actual execution transcript):

```text
Total expense (INR): 375.00
Celsius to Fahrenheit (F): 32.00
Fahrenheit to Celsius (C): 100.00
```

Record the actual prompt order, command, interpreter version, operating system and results. Inspect raw temperature values during independent verification; two-place output alone cannot prove the required accuracy. If the results differ, retain the expected values and investigate the cause instead of modifying the expectations to fit the program.

## 5. Recommended work sequence

1. Read the project brief, particularly §§2–5, and complete the readiness diagnostic. Declare the chosen monetary representation and baseline or optional guarded input policy.
2. Write requirements, input/output contract, mathematical expressions, expected values and a paper trace before implementing. Complete the brief's design worksheet (§7.2) yourself.
3. Implement and test one calculation at a time; then integrate the four prompts and three output lines. Follow the milestones in §8 without copying a complete solution.
4. Execute the supported fixtures and required boundary-policy investigations in §10. Record raw values, formatted output, expected values and outcomes separately.
5. Perform the metamorphic checks and at least two reversible fault-injection experiments from §§10–11. Restore the correct code and rerun the valid suite.
6. Complete the independent three-expense variation and the separate collection/object-semantics transfer activities (§13). Explain your decisions without AI-generated code.
7. Review the deliverables against the brief's A01–A10 acceptance checklist (§14), resolve failures, and submit evidence to the module completion gate when available.

Suggested effort: 4–6 hours including independent testing and review, as stated in the brief. This is a planning estimate, not an acceptance requirement; spend more time remediating gaps if necessary.

## 6. Tests and acceptance evidence

Use the fixture IDs and expected results in §10 of the brief rather than creating a second competing test catalog here. Manual console runs and separate independent calculation checks are sufficient at this stage; pytest, CI and an automated CLI harness are not mandatory. All calculations and code under test must be distinguishable from the independent source of expected results.

| Evidence item | Minimum required by the brief |
|---|---|
| Supported cases V01–V15 | All 15 executed and passing; record raw numerical and displayed results, including the specific V13/V14 midpoint allowances. |
| Unsupported scenarios N01–N20 | Record all 20 outcomes or explicit blockers with reasons. Baseline observations are not rejection passes; guarded extension must actually reject each case. |
| Metamorphic relations | Expense swap, zero substitution, independent temperature increments and a raw-value round trip. Derive concrete inputs and expected results before execution. |
| Fault injection and restoration | At least two reversible experiments (one monetary and one temperature defect), observed detection, restoration and valid-suite rerun. |
| Independent variation | Three expenses, both independent conversions, at least four valid tests and one documented unsupported case. |
| Concept transfer | Complete all four collection/object-semantics activities in §13.2, using your own evidence. |
| Technical defense | Answer the brief's self-defense questions, explain the implementation and demonstrate a fresh verified change. |

The raw float tolerance and V13/V14 midpoint allowance must be applied as specified, not widened to hide errors. Use exact money equality. An unsupported input accepted by a baseline constructor is a recorded limitation rather than a successful rejection. A critical wrong result or an untested critical case cannot be compensated for by high scores elsewhere.

### Evidence checklist

- [ ] Record prerequisite evidence and the readiness diagnostic; attach the completed design worksheet and predicted trace.
- [ ] Submit the independently authored `calculator.py` and short run guide (may be part of `evidence.md`).
- [ ] Record Python version, OS, actual commands, numeric representation, scope policy and known limitations.
- [ ] Record V01–V15, N01–N20, metamorphic checks and exact/raw/display comparisons; identify all pending or blocked cases honestly.
- [ ] Include fault-injection/restoration logs and corrected reruns.
- [ ] Include the three-expense variation and collection/object-semantics transfer evidence.
- [ ] Complete A01–A10 review and independent technical defense; record remaining defects and remediation.

Use the approved shared exercise, test, review and evidence templates when available. Until then, the evidence worksheet in §10.5 of the brief is a provisional local aid, not a substitute for those standards. Distinguish `not run`, `pass`, `fail`, `unsupported — baseline` and `blocked`. Keep expected results, actual observations and corrections separate. Do not invent terminal logs, mark blocked work as passed or claim module mastery based on specification review.

## 7. Safe execution and independent-learning rules

Work with synthetic, short inputs in your own scratch folder. Inspect code before running it; do not evaluate raw input as code or use `eval`, `exec`, untrusted commands or unnecessary network access. Do not use real payment records, credentials or identifying data. The calculator should not write or delete files. If a prompt waits unexpectedly, interrupt only your own run and restart safely. Use a reversible scratch copy for fault experiments and retain original evidence.

Complete your own design, initial implementation, expected results and independent variation without generated solutions. After your attempt, AI may help explain a defect or suggest additional tests if the shared learning rules permit it. Verify its claims against the actual contract and independent evidence; never allow it to remove failing tests, fabricate execution or replace the fresh independent exercise. You must be able to explain and modify your own program.

## 8. Module navigation and progression

The following links use the original curriculum directory structure. Files scheduled later may not yet be available; use the detailed brief for current project work, not an invented substitute for a future gate. Place this README in the original `Projects/` directory alongside the brief for the relative links to resolve.

| Resource | Purpose |
|---|---|
| [Module 02 README](../README.md) | Return to the module overview and complete lesson navigation. Scheduled after this project index. |
| [Module 02 completion gate](../completion-gate.md) | Submit and review module-level readiness evidence. Scheduled after the module README. |
| [Module 02 practice questions](../practice-questions.md) | Remediate gaps through explanation, trace and independent variations. Scheduled after the gate. |
| [Module 02 learning roadmap](../roadmap-Python-Core-Language-and-Data-Types.md) | Follow the intended learning sequence and exit criteria. Scheduled after practice questions. |

The project-specific A01–A10 gates in the brief are necessary evidence, not an independent certification of the module. The roadmap's module exit requires correct use of objects, types and collections without aliasing or numeric confusion, the project, an independent exercise, explanation and evidence. Reconcile the brief with the actual module completion gate once it is available. Remediate incorrect contracts, untested critical cases or inability to explain behavior in the owning lessons before proceeding. Later modules can extend this calculator with control flow, reusable functions and robust exception recovery without changing its original foundational contract.
