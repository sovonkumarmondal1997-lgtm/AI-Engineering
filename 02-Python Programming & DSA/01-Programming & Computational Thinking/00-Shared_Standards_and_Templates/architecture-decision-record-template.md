# Architecture Decision Record (ADR) — Learning Guide and Reusable Template

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — reviewed working candidate

## 1. Purpose and learning outcomes

An architecture decision record (ADR) is a concise document that preserves one consequential engineering decision, the circumstances that motivated it, the alternatives considered, the reasoning behind the choice and the resulting consequences. It helps you and future maintainers understand why the software is designed as it is, especially after the original context has changed.

Architecture is the organization of a system's important components, interfaces, dependencies, data and interactions, together with decisions that materially influence its quality and ability to change. Even a small Python program has design decisions. Not every implementation detail is architectural, however. An ADR is not a substitute for requirements, a design diagram, source code, a test report or a project README.

After learning and applying this file, you should be able to independently identify a consequential decision, define the problem and its constraints, compare plausible alternatives, defend a choice, specify observable validation criteria, communicate disadvantages and identify when the decision needs reconsideration. You should also be able to distinguish approval of a design from proof that it has been implemented correctly.

Start with the [shared README](README.md). The fields and lifecycle below are the proposed working conventions for this stage, not a universal industry standard. Apply the actual stage governance and module acceptance requirements when available; stricter requirements take precedence.

## 2. Fundamental concepts

| Concept | Meaning | Expense-ledger illustration |
|---|---|---|
| Problem | The gap that a design must address | Monetary amounts must be represented consistently. |
| Functional requirement | What the program must do | Add two expenses and report the total. |
| Quality attribute | How well or under what conditions it must work | Preserve exact two-decimal amounts for addition. |
| Constraint | A boundary the solution must respect | One currency; no network service. |
| Assumption | Something believed to be true but needing confirmation | Future requirements will remain limited to whole minor units. |
| Decision driver | A factor that materially influences selection | Exact arithmetic and simple validation. |
| Alternative | A plausible way to address the problem | Integer minor units or decimal arithmetic. |
| Trade-off | A benefit obtained at the cost of another property | Simpler arithmetic but explicit conversion at boundaries. |
| Consequence | An expected or observed effect of a choice | Stored values use minor units; old data may need conversion. |
| Risk | An uncertain event or condition that could cause harm | A later caller mixes major and minor units. |
| Mitigation | An action that reduces a risk or its impact | Explicit names, validation and round-trip tests. |
| Evidence | An observable basis for a claim | Test result linked to an exact revision and environment. |

A requirement is not a decision. “The program shall return exact totals for permitted inputs” describes required behavior; “we will store amounts as integer minor units” is a design choice. A non-functional requirement should be measurable wherever practical: replace “fast” with a defined workload, metric, limit and measurement method. A constraint must not be mistaken for an assumption. If a requirement is uncertain, mark it as such and identify who can confirm it.

## 3. When to create an ADR

Ask whether a choice affects multiple components, a public contract, stored data, significant dependencies, security boundaries, failure behavior, resource usage, compatibility, or future changes. Consider the cost of reversing it and whether future maintainers will need its rationale. If the answer is yes, an ADR is useful. When none of these apply, a normal code comment or commit message may suffice.

| Choice | ADR? | Reason |
|---|---|---|
| Rename a local variable for clarity | Normally no | Small, reversible, local change. |
| Choose `>=` to meet an explicit inclusive requirement | Normally no | Correctness fix, not a design alternative. |
| Decide whether a CLI persists records as CSV or SQLite | Yes, when consequential | Durability, querying, schema and migration implications. |
| Choose a public function's error contract | Usually yes if shared or difficult to change | Callers rely on the contract. |
| Adopt an external package for a core feature | Usually yes | Dependency, licensing, maintenance and supply-chain consequences. |
| Replace sequential processing with bounded concurrency | Yes when material | Resource, ordering, error and cancellation semantics. |

For an initial exercise with a meaningful choice, a few sentences are enough. For a project with persistent data, interfaces or operational risk, use the fuller template. Avoid inventing alternatives merely to fill the document. If there is no viable alternative, explain the constraint that eliminates the others. If the current design already exists, include keeping it as an option unless infeasible.

## 4. Prerequisites and progressive learning

| Level | Prerequisites | Practice |
|---|---|---|
| Beginner (modules 01–07) | Basic file navigation, Markdown, input/output reasoning; Python syntax as taught | On paper, compare two input or data formats. Write a short decision with one disadvantage and one check. |
| Intermediate (08, 10–16) | Functions, modules, basic testing, packages, data representations or classes as applicable | Compare two interface or dependency choices. Implement a small prototype after learning the relevant tools. |
| Advanced (18–27) | Relevant testing, concurrency, performance, packaging and runtime modules | Compare options with controlled measurements, failure tests, compatibility checks and recovery planning. |

Do not require advanced tools before their lessons. A prototype is a limited experiment used to learn about a choice, not necessarily production code. Before running it, predict expected outcomes and define safe boundaries. Use only synthetic or authorized data in a local workspace. No paid service or external account is required for this guide.

## 5. Decision-making workflow

```text
Identify a consequential problem
    -> establish requirements and constraints
    -> separate known facts from assumptions
    -> identify decision drivers and feasible options
    -> compare options against the same requirements
    -> investigate important uncertainties with safe experiments
    -> propose a choice and its consequences
    -> review and record decision status
    -> implement and independently verify
    -> monitor revisit triggers; supersede if necessary
```

### 5.1 Establish the problem before selecting a tool

Describe the affected component, users, behavior, known failure modes and the reason a decision is necessary now. Link the relevant exercise specification, project acceptance criteria or issue. Avoid describing the problem as “we need library X”; identify the need that X might satisfy. Assign stable requirement IDs so that options and later verification can refer to the same contract.

### 5.2 Evaluate alternatives fairly

First eliminate options that violate hard requirements. Then compare feasible options against common drivers such as correctness, change cost and resource bounds. For example, an option that fails an exact-arithmetic requirement cannot win merely because it is convenient. Include the existing design where meaningful. Identify unknowns rather than inventing scores. If you use weights, choose them before comparing, define the scale, retain the underlying observations and test whether reasonable changes alter the choice. Weighted scores do not override mandatory safety or correctness constraints.

| Quality dimension | Questions to ask when relevant |
|---|---|
| Correctness | Does it satisfy the contract and preserve invariants, meaning properties that must remain true? |
| Reliability | What happens on invalid input, interruption, partial failure or exhausted resources? Can the system recover? |
| Security and privacy | What is trusted? Who can read or write data? Are inputs, dependencies and credentials handled safely? |
| Maintainability | Can a future developer understand, test and change it? What complexity is introduced? |
| Performance | What workload, metric, environment and limit matter? Is there a measured baseline? |
| Scalability | What changes as data, requests or concurrency increase? Where are resource bounds? |
| Compatibility | Which versions, callers, persisted formats or platforms are affected? |
| Cost | What time, compute, storage, dependency, support or migration costs result? |

A qualitative comparison is sufficient for many beginner projects. At advanced levels, use comparable workloads, record units and conditions, and state uncertainty. Do not claim a faster option without measurement. Avoid adding architecture merely because it is fashionable.

### 5.3 Choose, communicate and review

Write the decision as a precise commitment: “We will use X for Y under Z constraints.” Explain why it satisfies the drivers and why the rejected alternatives are less appropriate in this context. Include both advantages and disadvantages, not only the arguments supporting your preference. Record risks, mitigations and their owners; do not accept a mandatory safety violation as an ordinary trade-off. Ask a reviewer to challenge the strongest alternative and the assumptions most likely to fail. In solo work, label the review as self-review rather than independent approval.

### 5.4 Validate and implement

Define an experiment or test for each decisive requirement. A test oracle is the independent rule or expected result used to judge actual behavior. Write expected outcomes before running the chosen implementation. Link the [test plan](test-plan-and-edge-case-template.md), [code review checklist](code-review-checklist.md), [security checklist](security-and-data-handling-checklist.md) and [completion evidence](completion-evidence-template.md) where applicable. Define affected interfaces and data, implementation tasks, migration and recovery steps when relevant. Approval of the design is separate from implementation status and verification results.

For new code, implement the smallest coherent change. Verify normal, boundary, invalid and relevant failure cases, including a regression check when changing existing behavior. For migrations, preserve a recoverable copy and verify data reconciliation before retiring the old representation. Where rollback is unsafe or impossible, design a tested forward-recovery plan before the change. Never run destructive or external actions without authorization.

### 5.5 Maintain decision history

| Decision status | Meaning |
|---|---|
| Proposed | Choice is suggested; review or validation may remain. |
| Accepted | Authorized decision maker has agreed to the design; implementation may be incomplete. |
| Rejected | Proposed choice was not adopted; retain the reasoning if useful. |
| Superseded | A later accepted ADR replaces it; link both records. |
| Deprecated | Optional status when a still-existing design is being phased out; identify successor or retirement plan. |

Use separate implementation and verification states: for example, `Not started`, `In progress`, `Implemented` and `Not run`, `Pass`, `Fail`, `Blocked` or justified `N/A`. A decision can be accepted while its tests are not run. If verification exposes a contradiction, stop affected acceptance, record the defect and reconsider the decision rather than relabeling failed evidence. Update status and successor links without silently changing the historical reasoning; substantive changed decisions get a new record. Corrections should be documented and controlled. Version-control history becomes useful once Git is introduced.

## 6. Reusable ADR template

Copy the applicable fields into the existing project `architecture-and-decisions.md`. Keep a separate heading and stable ID for each significant decision; do not rename the original curriculum files or create an extra required directory. Replace bracketed prompts with project-specific content. Use `N/A — reason` for genuinely inapplicable fields, and `Unknown — owner/next step` for unresolved information. For a proposed ADR, planned checks may be marked `Not run`; never fill actual evidence fields with predictions.

### 6.1 Lightweight record (beginner)

Use this compact form when the risk and consequences are limited. Expand to the full form when additional risks, affected interfaces, migration or measurement require it.

```markdown
# ADR-[ID]: [one specific decision]
- Status / date / owner: [proposed; date; owner]
- Context, requirement and constraint: [problem; requirement ID; boundary]
- Options: [A; B; current design if applicable]
- Decision and reason: [choice; driver; rejected option reason]
- Consequences: [one benefit; one disadvantage or risk and mitigation]
- Validation: [independent expected outcome; actual result/evidence or Not run]
- Revisit trigger / related decisions: [condition; link or justified N/A]
```

### 6.2 Full record (intermediate and advanced)

The following copyable form is the proposed stage template. **Core** fields apply to significant decisions; **conditional** fields apply when a relevant risk, dependency, migration, performance claim or operational concern exists. Remove only irrelevant detail, not the reasoning or evidence requirements.

```markdown
# ADR-[ID]: [imperative decision title]

## 1. Identification and lifecycle (core)
- Status: Proposed
- Created / decision date / last status update: [dates or pending]
- Owner / decision maker / reviewer: [roles; self-review if solo]
- Scope / affected components: [paths and boundaries]
- Implementation state: Not started
- Verification state: Not run
- Revision or change reference: [identifier or pending]
- Related ADRs / supersedes / superseded by: [IDs and links or N/A]

## 2. Context and problem (core)
[Current design, problem, impact, why now, non-goals.]
[Link exercise, acceptance criteria, issue or other functional documentation.]

## 3. Requirements, constraints and assumptions (core)
| ID | Type (functional / quality / constraint) | Requirement and acceptance criterion | Source |
|---|---|---|---|
| R-01 | [type] | [observable requirement] | [link or agreed source] |

| Assumption ID | Assumption | Impact if false | Confirmation / owner |
|---|---|---|---|
| AS-01 | [assumption] | [impact] | [status and next step] |

## 4. Decision drivers (core)
[Hard requirements, ranked preferences, evidence gaps and why priorities matter.]

## 5. Alternatives and evaluation (core)
| Option | Hard requirement fit | Benefits | Drawbacks / risk | Evidence / unknowns |
|---|---|---|---|---|
| A | [fit] | [benefits] | [drawbacks] | [link or planned check] |
| B | [fit] | [benefits] | [drawbacks] | [link or planned check] |
| Existing design | [fit or N/A] | [benefits] | [drawbacks] | [evidence] |

## 6. Decision and justification (core)
We will [choice] for [scope] under [constraints].
[Explain decisive drivers, rejected alternatives, and residual uncertainty.]

## 7. Consequences and quality attributes (core)
- Positive consequences: [expected benefits]
- Negative consequences: [costs and limitations]
- Trade-offs: [what is gained and what is sacrificed]
- Security/privacy, reliability, maintainability, performance, scalability,
  compatibility and cost: [impact per relevant dimension or justified N/A]

## 8. Risks and mitigations (core; depth proportional to risk)
| Risk ID | Cause / impact | Mitigation | Owner | Residual risk / status |
|---|---|---|---|---|
| RK-01 | [risk] | [action] | [owner] | [remaining risk and disposition] |

## 9. Implementation and transition (core; migration conditional)
- Affected files, data, interfaces and dependencies: [paths and changes]
- Work sequence / owner: [tasks]
- Compatibility, migration, rollback or forward recovery: [plan or N/A]
- Resource budget / permission boundaries: [limits or N/A with reason]
- Documentation and test updates: [links or planned work]

## 10. Validation and verification (core)
| Check ID | Requirement ID | Method / fixture | Independent expected result | Actual result / status | Evidence |
|---|---|---|---|---|---|
| V-01 | R-01 | [method] | [expected] | Not run | [pending] |

- Environment / runtime / dependency versions / revision: [observed or pending]
- Regression and failure checks: [scope, results or Not run]
- Acceptance decision: [pending / pass / fail / blocked; reason]
- Residual limitations: [unknowns and non-claims]

## 11. Reconsideration and related decisions (core)
| Trigger | How detected / threshold | Owner / next action |
|---|---|---|
| TR-01 | [observable change] | [owner; review] |
- Decision dependencies / conflicts: [IDs, implications or N/A]
- Successor or superseded records: [links or N/A]

## 12. Supporting documentation and review (core)
- Requirements and design documentation: [links]
- Test plan, actual evidence and code review: [links or pending]
- Security/dependency review: [links or justified N/A]
- Assistance disclosure: [none / scope / independent verification]
- Review date, reviewer, findings and dispositions: [actual or pending]
- Change history: [date, change, reason, affected checks]
```

### 6.3 Field-quality rules

| Field | Acceptable content | Common error |
|---|---|---|
| ID/title | Stable identifier, one actionable choice | “Architecture stuff” or several unrelated choices |
| Context | Specific problem, affected scope, why now | Tool name presented as a requirement |
| Requirements | Observable behavior or quality target with a source | Unmeasurable claims of being secure or scalable |
| Alternatives | Plausible options assessed consistently | Artificial alternatives designed to lose |
| Rationale | Explanation tied to drivers and evidence | “Best practice” with no context |
| Consequences | Both benefits and drawbacks, with uncertainty | Hiding maintenance or migration cost |
| Validation | Expected vs actual results; exact revision/environment when run | Claiming a planned or AI-reported test passed |
| Revisit | Observable change and owner/action | “Review later” with no trigger |

## 7. Completed worked example — personal expense ledger

The example illustrates the roadmap's choice of monetary representation for `01-personal-expense-ledger-cli/`. The project tree names `architecture-and-decisions.md`, `src/ledger/validation.py`, `src/ledger/ledger.py`, `src/ledger/storage.py` and the tests; it does not prescribe this monetary representation. The following is a fictional, scoped decision, not an existing project requirement or an actual implemented ledger. All example requirement IDs and limits are illustrative.

### ADR-001: Represent fixed two-decimal expense amounts as integer minor units

**Status:** Proposed (illustrative self-review). **Owner:** learner acting as project maintainer. **Decision date:** pending project approval. **Affected components:** validation, ledger arithmetic, storage and CLI output. **Implementation:** not started in the learner repository. **Verification:** learner checks not run. **Related ADRs:** none in this example. **Revision:** example only.

**Context.** A local expense ledger should store and add small non-negative monetary amounts without losing fractions of the agreed minor unit. The program is a teaching project, not a banking or tax-calculation system. No existing data format has been deployed in this scenario. The representation affects validation, storage, arithmetic and display; therefore it warrants a record.

| ID | Requirement / constraint | Acceptance criterion |
|---|---|---|
| R-01 | Input is a string with one to six ASCII whole-number digits and exactly two fractional digits separated by a dot | `10.10`, `0.20`, `999999.99` accepted; other syntax and out-of-domain values rejected with a clear error. |
| R-02 | Add accepted amounts without rounding error | `1010 + 20` yields `1030` minor units; empty total is zero. |
| R-03 | Display sums with exactly two fractional digits | `1030` displays as `10.30`; zero as `0.00`. |
| R-04 | Invalid input must not change stored state | A rejected amount leaves prior records unchanged. |
| C-01 | Single currency with exactly two fractional digits; no refunds, interest, tax or exchange calculations | No implicit currency conversion or fractional-minor-unit operations. |
| C-02 | Local, synthetic data; standard library sufficient; bounded input | No network, credentials or third-party package needed for this decision. |

**Assumptions.** AS-01: the currency scale remains fixed at two digits. If false, revise the representation contract. AS-02: persistent storage and downstream consumers can preserve the integer values; verify their numeric range and schema in the actual project. AS-03: individual input limits are sufficient for the exercise; a cumulative total may exceed one input's limit, so storage/display limits for totals must be defined independently.

**Drivers.** Exact permitted additions and rejection of malformed input are hard requirements. Simplicity and avoiding unnecessary dependencies are preferences. No throughput target exists yet, so no performance ranking is asserted.

| Option | Hard requirements | Advantages | Disadvantages |
|---|---|---|---|
| A — Python `int` in minor units | Fits with strict parsing and boundary conversion | Exact integer addition; simple fixed-scale storage and arithmetic | Must encode scale explicitly, parse and format correctly; validate bounds at external storage interfaces. |
| B — `Decimal` constructed from strings | Fits with defined precision, rounding and validation | Direct decimal representation, useful for broader decimal arithmetic | Context precision and rounding require deliberate control; input format, non-finite values and serialization still require checks. |
| C — binary `float` as stored money | Not suitable for the specified exact-representation contract without additional conversion strategy | Familiar, convenient for approximate numeric tasks | Many decimal fractions are not exactly representable; approximate equality and rounding are not the exact minor-unit contract. |
| Keep existing design | N/A | No implementation exists yet | No incumbent format to preserve. |

**Proposed decision.** Use Python integers for amounts in the agreed minor unit. Parse the permitted input text without first converting to binary float. Store `1010` for `10.10` and `20` for `0.20`; sum those integers. Convert to display strings at the output boundary. Choose this because exact fixed-scale addition and simplicity dominate this narrow use case. `Decimal` remains a credible option for a broader arithmetic contract; it is not inherently inferior. Reject binary float for this particular representation, not for all numerical engineering.

```text
User amount text -> validate grammar and bound -> convert to integer minor units
    -> ledger/storage (amount_minor) -> exact integer sum -> display as decimal text
Invalid text -> clear error, no append
```

**Consequences and quality attributes.** Positive: exact integer arithmetic for permitted inputs and explicit scale. Negative: parsing and formatting become deliberate boundary operations, and callers must understand the unit. Reliability depends on validation and safe writes, not the numeric type alone. Maintainability improves with names such as `amount_minor`; compatibility depends on the persisted schema and supported numeric range. Use synthetic data and prevent sensitive ledger contents from leaking through logs. No speed or scalability improvement is claimed. Standard library use removes a third-party dependency for this operation, not all project costs.

| Risk | Mitigation and ownership | Residual limitation |
|---|---|---|
| RK-01: mix major and minor units | Maintainer names units explicitly, documents schema and checks round trips. | Callers can still violate the contract; integration tests needed. |
| RK-02: silently round excess precision | Reject input outside the defined grammar before conversion. | Other input forms need separate requirements if supported later. |
| RK-03: external storage cannot preserve totals | Verify target representation range and reject incompatible changes. | No external storage tested here. |
| RK-04: invalid input modifies file | Validate before appending; test unchanged state and relevant write failures. | Numeric representation alone cannot prevent partial file writes. |

**Implementation plan.** After learning strings, functions, exceptions and file I/O, place input validation in `validation.py`, sum accepted integer amounts in `ledger.py`, document units in the storage contract and format output at the CLI boundary. Update project README and acceptance criteria. Test validation, arithmetic and persistence separately; use temporary synthetic fixtures and verify a rejected write leaves existing state unchanged. Migration is not applicable to this fictional new design; an existing ledger would require a backup, explicit source format, validated conversion, reconciliation and recovery plan.

### 7.1 Guided, local arithmetic experiment

Before writing or running the following demonstration, calculate the expected totals by hand. The code demonstrates representation and arithmetic only; it is not the ledger implementation or a complete parser. `Decimal` is a standard-library type. A decimal value constructed from a float retains the float's existing approximation; constructing from the original text avoids that conversion. Decimal arithmetic still obeys its context precision and rounding rules.

```python
from decimal import Decimal, localcontext

amounts_minor = [1010, 20]
total_minor = sum(amounts_minor)
whole, fraction = divmod(total_minor, 100)
print(f"{whole}.{fraction:02d}")

with localcontext() as ctx:
    ctx.prec = 28
    print(Decimal("10.10") + Decimal("0.20"))

print(0.1 + 0.2 == 0.3)
```

Expected output on the usual binary-floating-point Python implementation:

```text
10.30
10.30
False
```

`divmod` returns quotient and remainder for the non-negative integer total. Formatting the remainder with `02d` pads it to two digits. The example deliberately uses only non-negative totals, so this display expression is not a general signed-currency formatter. Before interpreting the experiment, record the runtime version and compare actual output with the expectation. A successful arithmetic experiment establishes neither parsing correctness nor safe persistence.

### 7.2 Planned verification and acceptance

| Check | Requirement | Independent expected result | Learner status |
|---|---|---|---|
| V-01 | R-01 | `10.10` -> 1010; `0.20` -> 20; `999999.99` -> 99999999 | Not run |
| V-02 | R-01 | Reject `1.001`, `-1.00`, `1e2`, `1`, empty text, surrounding spaces, non-ASCII digits and `1000000.00` | Not run |
| V-03 | R-02 | 1010 + 20 = 1030; empty sum = 0; 99999999 + 1 = 100000000 | Not run |
| V-04 | R-03 | 1030 -> `10.30`; 0 -> `0.00`; 1 -> `0.01` | Not run |
| V-05 | R-04 | Invalid append leaves earlier synthetic fixture exactly unchanged | Not run |
| V-06 | R-01, R-03 | Each accepted canonical input round-trips to the same numeric value, with a canonical display (leading zeros may be removed) | Not run |
| V-07 | C-01, C-02 | No unauthorized external calls, real financial records or new third-party dependency in this experiment | Not run |

Record actual output, evidence paths, runtime, revision, failure and retest results when implementing the real project. Review the proposed decision independently where possible. Acceptance remains pending until requirements, relevant tests, review and stage policies are satisfied.

**Revisit triggers.** A new currency scale, negative/refund support, fractional calculations or currency conversion requires review. A storage/interface range mismatch or a failed arithmetic/round-trip/reconciliation test requires immediate investigation. An explicit new latency or throughput requirement triggers a controlled baseline and comparison, not an automatic switch. The maintainer records a new ADR if the original choice changes and links it to ADR-001.

**Supporting documentation.** In the actual ledger repository, connect the ADR to `acceptance-criteria.md`, `README.md`, validation/storage code, tests and the completion evidence record. These are intended destinations in the project tree, not claims that files have been created or executed. Assistance disclosure and review are pending for the learner's own implementation.

## 8. Practical application throughout the stage

| Stage-level project (original name) | Example significant decision |
|---|---|
| `01-personal-expense-ledger-cli/` | Monetary representation or persistence contract. |
| `02-log-investigation-and-reliability-cli/` | Handling malformed logs and timestamp normalization. |
| `03-data-quality-and-transformation-pipeline/` | Validation versus quarantine of invalid records; output commit boundary. |
| `04-rule-based-risk-review-engine/` | Rule precedence, versioning and deterministic decision explanations. |
| `05-inventory-management-system/` | Repository interface and consistency of stock updates. |
| `06-reusable-python-validation-library/` | Public API contract, exception types and dependency strategy. |
| `07-concurrent-api-data-collector/` | Sequential versus bounded concurrent collection, if applicable. |
| `08-streaming-log-processing-toolkit/` | Eager versus streaming parsing, if applicable. |
| `09-plugin-based-task-execution-engine/` | Explicit registration versus dynamic discovery, if applicable. |
| `10-production-python-application/` | Integration boundaries, configuration, recovery or release compatibility. |

The example decisions are suggested applications, not prescribed implementations. Use the exact project name and path from the curriculum tree when storing your own record. The shared ADR process carries into data engineering (schema and replay), backend engineering (API and consistency), DevOps (release and recovery), ML/MLOps (model versioning, evaluation and rollout), and AI infrastructure or agent engineering (resource budgets, provider boundaries and authorization). Those disciplines teach their own specialized methods; this file does not replace them.

## 9. Independent practice and mastery verification

1. Beginner: select a consequential input or storage choice for a small local program; compare two real options on paper and write the compact record. Explain one disadvantage without reading your notes.
2. Intermediate: choose a public validation contract or data representation for a previously studied project. Write requirements and independent expected results first, create a small prototype and link actual tests. Ask a reviewer to challenge your most important assumption; if solo, label self-review.
3. Advanced: after studying concurrency or performance, design an experiment comparing a baseline and one alternative under the same synthetic workload and correctness checks. Specify resource bounds, failure behavior, measurements and recovery steps. Do not declare a performance improvement until measured.
4. Independent variation: revise the ledger scenario to permit refunds or to use a currency with a different minor-unit scale. Without AI-generated solutions, identify which requirements, interfaces, validation and evidence would change. Write a successor proposal rather than rewriting the historical choice. Do not implement it until prerequisites permit.

When AI is allowed, it may help brainstorm options or critique a draft after you have attempted the reasoning. Never submit private data or secrets, trust invented APIs or test results, or outsource independent checks. Record the assistance, verify actual behavior yourself and explain or modify the design without assistance. Follow the governing AI-use policy when it becomes available.

### Acceptance self-check

For each applicable item, record `Pass`, `Fail`, `Blocked`, `Not run` or justified `N/A` and link evidence. These are diagnostic checks, not a replacement for the module or stage gate.

- [ ] I can explain why this choice merits an ADR and why a trivial change does not.
- [ ] The record identifies one significant decision, context, constraints, requirements and assumptions.
- [ ] I compared reasonable alternatives against common drivers and did not hide a hard requirement violation.
- [ ] I can defend the choice and state its disadvantages, risks, mitigations and residual limitations.
- [ ] Expected checks were written independently; actual results and environment are linked or honestly pending.
- [ ] Security, reliability, compatibility, resource and cost implications are addressed proportionately.
- [ ] I can identify a concrete revisit trigger and explain how to preserve history.
- [ ] I can implement or adapt the decision independently when prerequisites are met, and verify the variation.
- [ ] Review status, implementation status and learner completion are not conflated.

If you cannot explain a rejected alternative, find evidence for a decisive claim, or meet the relevant acceptance contract, revise the record and re-run affected checks. A downloaded or completed ADR alone does not prove engineering mastery.

## 10. Common mistakes and ongoing maintenance

| Mistake | Corrective action |
|---|---|
| Writing the ADR after implementation to justify a preferred tool | Document the real context, alternatives and chronology; do not fabricate prior reasoning. |
| Treating an accepted ADR as a successful release | Track implementation and verification separately. |
| Assuming more complexity means better architecture | Prefer the simplest option meeting the real constraints. |
| Claiming performance, security or scalability without evidence | State a testable claim, measure appropriately and record limitations. |
| Hiding bad consequences or weakening tests | Retain negative findings, fix defects and run independent regression checks. |
| Making every ADR a long design specification | Keep one decision focused; link detailed documents where needed. |
| Overwriting an accepted decision when requirements change | Create a successor, link records and preserve historical context. |
| Copying a template without replacing placeholders | Check all core fields and justify inapplicability; unknowns need owners and follow-up. |

Use the [coding exercise template](coding-exercise-template.md) for problem contracts, the [project README template](project-readme-template.md) for setup and user-facing documentation, and the shared verification artifacts for tests, review, safety and completion evidence. The ADR connects these artifacts by preserving the reason for significant design choices. Keep it proportionate, current and honest.
