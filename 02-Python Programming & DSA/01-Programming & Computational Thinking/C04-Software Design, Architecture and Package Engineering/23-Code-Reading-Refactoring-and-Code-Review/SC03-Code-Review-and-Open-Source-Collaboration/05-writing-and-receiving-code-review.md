# Writing and Receiving Code Review

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
**Subcategory:** `SC03-Code-Review-and-Open-Source-Collaboration/`  
**File:** `05-writing-and-receiving-code-review.md`  
**Scheduled position:** C04 67/77 · Module 23 07/17 · SC03 01/02  
**Teaching baseline:** Python 3.13, Git, pytest; all required practical work is local.

## 1. Purpose, prerequisites and learning plan

You have learned to investigate unfamiliar repositories, reconstruct changes through history, read dependency source, establish characterization tests, refactor in small steps, and rank technical debt. Code review turns those individual skills into a collaborative engineering control. Instead of asking whether the code looks good, you learn to determine whether a particular proposed change should be integrated into a shared system, under stated requirements and risks. You also learn to make your own changes understandable and to respond to legitimate criticism without losing sight of the engineering objective.

A working function is only one part of a deliverable. Its callers, failure behavior, security boundaries, tests, documentation, dependencies and operational assumptions may change too. A review is an opportunity to investigate these effects before the change is accepted. It is not a substitute for testing or a guarantee of correct software. Even a careful reviewer can miss a defect.

### Prerequisite check

| Previous knowledge | Demonstrate before starting |
|---|---|
| Module 08.12: Git commits, branches and small changes | Explain the working tree, index, commit, and difference between staged and unstaged changes. |
| Module 09: testing and debugging | Write a test with a known expected value; reproduce a failing test and explain its traceback. |
| Module 16: architecture, contracts and compatibility | Identify the caller of a public function, its expected input, output and errors, and any forbidden dependency. |
| Module 17: secure programming | Identify sensitive data and explain why input validation and authorization are different. |
| Module 22: packaging and dependencies | Distinguish a declared dependency, a resolved version and an installed distribution. |
| [23.01 — Codebase reading](../SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md), [23.06 — History](../SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md), [23.11 — Source reading](../SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | Trace one feature and its tests; use a revision identifier when describing a behavior. |
| [23.02 — Characterization](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md), [23.03 — Refactoring](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md), [23.04 — Debt](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | Explain the difference between observed behavior, intended behavior and a smell; preserve existing tests during a refactor. |

If you cannot perform one of these checks, return to the relevant lesson and do a small manual exercise before attempting the advanced lab. No experience as a team reviewer is assumed.

### Learning outcomes

By the end, you should be able to prepare a focused change with reproducible evidence, inspect a pinned diff and reconstruct its intent, identify concrete functional and non-functional risks, review the tests independently, classify comments by severity and requested action, receive and resolve comments professionally, reproduce a defect, verify a corrective revision, and defend a merge recommendation without AI. You will write a local PR description, review findings, replies, closure records and a team review policy. The next lesson, File 07, applies these skills to open-source governance; Files 08–10 cover deeper AI-assisted verification. Full CI/CD, advanced threat modeling, concurrency analysis, production performance benchmarking and model evaluation remain with their owning curriculum areas.

Suggested progression: 45 minutes for foundations, 75 minutes for review methodology, 90 minutes for the guided repository, 90–150 minutes for independent review and author practice, and a separate four-hour mini-project. These are planning suggestions, not deadlines or evidence of mastery.

## 2. Foundations: what is being reviewed?

### 2.1 Terminology

| Term | Meaning |
|---|---|
| Change set | The set of proposed modifications relative to an agreed baseline. It can contain multiple commits. |
| Diff / patch | Representation of additions, removals and context; a patch may be applied to suitable source. A diff does not show every consequence of a change. |
| Base / head | The target revision or branch and the revision containing the proposal. Pin commit IDs when reproducing a review. |
| Pull request (PR) / merge request (MR) | Hosting-platform collaboration object that connects branches, discussion, commits, checks and a merge decision. It is not a Git commit. |
| Author | Engineer accountable for understanding the proposed change and its evidence, including code produced with assistance. |
| Reviewer | Engineer assessing the proposal in context and communicating actionable findings. A reviewer need not be the author of the eventual solution. |
| Maintainer / code owner | Person or team responsible for a component and its governance. Specific authority depends on repository policy. |
| Approval | A reasoned review judgment for a particular revision within a reviewer's scope. It does not prove correctness or grant deployment authority. |
| Required check | Automated or policy condition configured as part of integration. It may run against a head or generated merge revision; inspect the actual subject of the check. |
| Blocking finding | An unresolved concern that must be addressed, or explicitly handled by the authorized policy owner, before acceptance. |
| Regression | Existing supported behavior that no longer works as required after a change. |
| Blast radius | Users, components, data and operations potentially affected by a change or failure. |
| Review thread | Discussion attached to code or a general change. Resolving a thread is a workflow action, not evidence that the defect has disappeared. |

Git stores commits, trees and references. A hosting service adds review threads, access rules, check statuses and approval records. A team can review a patch locally without GitHub or GitLab; it cannot simulate genuine independent approval merely by writing the word approved in a local file.

### 2.2 Why review is useful

A reviewer has a different perspective from the author. They may know an overlooked caller, operational limitation or business rule. They can check whether the test actually discriminates correct from incorrect behavior, whether a design matches the rest of the package, and whether a new dependency creates unnecessary maintenance. Review distributes knowledge so the ability to modify a component is not held by one person. It also teaches engineering conventions in the context of real changes.

Review has a cost: time, context switching, delayed integration and the risk of subjective arguments. The goal is not to maximize comment count, nor to make every file conform to one's favorite style. It is to obtain sufficient confidence for a decision proportional to the risks. Automate repetitive formatting and linting, but keep humans responsible for intent, contracts and decisions. A simple, focused change with a clear test may be reviewable quickly. A three-line authorization change can require specialist review; a much larger mechanical rename may be easy to understand but still require caller and configuration checks.

### 2.3 Distinguish engineering controls

| Control | Question it answers | It does not prove |
|---|---|---|
| Formatter | Is layout consistent with its rules? | Correct behavior |
| Linter | Do selected static rules detect issues? | Absence of all defects |
| Type checker | Do the analyzed expressions satisfy its model of types? | Runtime validity, permissions or business correctness |
| Automated tests | Do executed scenarios meet their assertions? | Unexecuted scenarios or valid assertions |
| Security scanner | Are selected detectable patterns or known issues reported? | Security in all contexts |
| Human review | Is the proposal reasonable and sufficiently supported for its intended risk? | Mathematical proof or successful rollout |
| Release gate | Are applicable authorization and integration conditions met? | That every future environment behaves identically |

For example, both `count >= 0` and `count > 0` are syntactically valid and type-correct for an integer. A linter will not know the domain allows an empty report. A test for count 7 may pass both versions. A reviewer who checks the requirement and chooses count 0 can establish the regression.

### 2.4 The review lifecycle

```text
Requirement / incident / ADR / approved debt item
             |
             v
Author: inspect baseline -> write change and tests -> self-review
             |
             v
Proposal: pinned revisions + why + evidence + risks + non-goals
             |
             v
Reviewer: context -> tests -> design -> implementation -> failure paths
             |
             +----> Request clarification / specialist / split if necessary
             |
             +----> Findings -> author replies -> focused correction
             |                                     |
             |                         retest + review latest revision
             |                                     |
             +<------------------------------------+
             |
             v
Review disposition (approve, comment, request changes, pending)
             |
             v
Authorized merge gate -> release controls -> operational verification
```

The arrows are decisions, not automatic transitions. If the author pushes another commit, the reviewed object has changed. The reviewer must check the delta and relevant interactions; project settings may invalidate prior approvals. Passing required checks may allow a merge under some rules but does not justify bypassing an unresolved serious risk. Integration into a branch is separate from deploying to customers. Follow applicable rules for each.

## 3. As the author: prepare a reviewable change

### 3.1 Begin with the requirement

Before editing, state the current behavior, intended behavior, scope and non-goals. For a bug fix, describe a reproducible counterexample. For a refactor, document what must stay unchanged. For a new feature, specify who uses it and how to verify acceptance. Read history and documentation when a rule looks surprising; don't change a working contract merely because it appears unnecessary.

For the purchase-report example from File 04, the negative-purchase requirement discrepancy `REQ-NEG-01` is a separate known defect. The shared row-validation refactor must not silently repair it or remove the existing expected-failure record. A reviewer should insist on scope separation, not on hiding the defect. If an independent issue makes the change unsafe to merge, follow the escalation policy instead of treating pre-existence as permission.

### 3.2 Prepare evidence first

Record the baseline revision, test command, interpreter and package versions, result and any expected failures. For requirements tests use expected values derived from the requirements, not copied from the proposed implementation. If a test is expected to expose a bug, reproduce it at the correct revision and confirm it fails for the intended reason. For a refactor, protect reviewed characterization fixtures and compare public return values, exceptions, ordering, side effects, and any supported non-functional behavior. If a test or snapshot changes, explain what new requirement justifies it, who approved it and how the old behavior is protected where applicable.

Review your own diff before asking someone else. Exclude debugging prints, accidental files, credentials, unrelated formatting and temporary outputs. Inspect untracked files separately: an ordinary `git diff` will not show them. Stage explicitly and inspect the staged diff. Keep the proposal focused: one coherent intent may need code, tests and docs in the same change. Splitting into small PRs is useful only if each intermediate state builds, preserves relevant contracts, and can be understood. A 200–400 line target and a 30–60 minute review session can be useful *local planning heuristics*, not standards or optimal universal thresholds. Generated files, security sensitivity and logical coupling matter more than raw size.

### 3.3 A good PR description (example)

```text
Title: Keep empty purchase reports valid while clarifying count validation
Context: REPORT-COUNT-01 permits any nonnegative plain integer, including 0.
Why: The consumer uses zero to represent a valid empty CSV report.
Scope: Count validation only; no changes to row validation or discounts.
Non-goal: REQ-NEG-01 remains a separate tracked defect.
Compatibility: Same public function, input types, ValueError contract and return.
Evidence: Base/head IDs; baseline and candidate test results; zero boundary test;
          invalid input cases; protected characterization test diff.
Risk: Changing the comparison may reject empty reports. No new dependencies.
Rollout: Local library change; no production operation in this exercise.
Rollback: Revert the scoped change if integration is found to violate the contract,
          subject to normal review; no external state migration involved.
Open questions: None after count policy confirmation.
```

This is a model description, not a record of a submitted PR. The lab will generate real revision IDs and command results. A screenshot may help a visual change, but it is not evidence for a library's error contract. Include only sanitized, reproducible evidence and link private artifacts only for authorized readers.

## 4. As the reviewer: use a systematic investigation

### 4.1 Pass 1 — orientation and risk

Read the requirement, author description, issue/ADR if present, and relevant context. Verify what exactly is proposed and which revision you are assessing. Check the change size, dependencies, affected entry points, consumers and data paths. If the description says refactor but a condition, public type, return order or default changes, mark it for investigation. Ask for a narrower change or missing acceptance criteria if you cannot establish the intent. An assumption is a question until supported; do not invent an organizational requirement.

Draw a small map for a change to a shared reporting helper:

```text
CSV report consumer ---> report() ---> parse_amount() ---> integer
preview consumer -----> preview_row() ----^
CLI / report API -----> count validation ---> count or ValueError
```

The helper may have two source callers and additional downstream consumers. A reviewer who examines only the call site in the diff may miss the second one. A search can locate obvious imports and calls but may miss dynamically selected plugins, aliases or strings in configuration. Follow the public contract and search the relevant repository; document unknown external users. Inspect the dependency graph independently of the runtime call graph, as you learned in Module 16.

### 4.2 Pass 2 — tests before the implementation details

Read the changed and existing tests. Ask whether a normal case is accompanied by relevant boundaries, invalid input, exception propagation and failure after partial work. Identify the oracle: a requirement, a reviewed snapshot, a known calculation, or a reference implementation. A test that calculates its expected value with the same function under test is circular. A mock that bypasses the component being changed may produce a false sense of confidence. A skipped test, an xfail, a changed assertion or an empty test selection must be reported as such.

Consider three assertions for a function that should accept 0:

```python
# Illustrative assertions, not a complete test file.
# A passing case that fails to discriminate between > and >=:
assert 7 >= 0 and 7 > 0
# A discriminating boundary test of the two candidate conditions:
assert (0 >= 0) is True
assert (0 > 0) is False
```

The last two establish a language-level difference, not application correctness. An actual requirement test must call the application function and check its outcome; a condition can be unreachable or overridden by a caller. In the lab, the public validator is called with zero. When testing an error contract, assert the intended exception type and, where it is a public promise, message or error code. Do not assert incidental traceback line numbers. Include error recovery and persistent effects if they matter.

### 4.3 Pass 3 — design, code and callers

Understand the changed code in surrounding context. Start at the public interface; inspect data and control flow, conditions, loops, state changes, dependencies and exception paths. Use the static checklist in Section 6; examine both the changed lines and the consequences outside the diff. Distinguish the implementation's present behavior from documented guarantees. A changed private helper can alter a public API. A renamed internal function can break an entry point configured by string. A changed exception can make callers retry an operation that should fail permanently.

Use a worked reasoning chain:

1. Requirement: the caller must accept zero because it represents a valid empty report.
2. Change: a branch condition changes from inclusive to exclusive.
3. Mechanism: the zero value now takes the error branch.
4. Impact: a downstream CLI may mark a successful empty batch as failed; here the demonstrated impact is a rejected validator call, while downstream impact must be checked.
5. Verification: reproduce using the same interpreter and the candidate head; compare baseline; add a requirement-backed boundary test.
6. Recommendation: restore inclusive behavior; confirm positive and invalid inputs still behave as required.

The key is to derive each step rather than guess it from a variable name.

### 4.4 Pass 4 — verify evidence and conclude

Reproduce a representative success, a boundary and a failure in a trusted, authorized, isolated environment. Verify the source being imported, commands, test selection, result status and revision. Test what the risk warrants: an integration test for a storage contract, an installed-artifact test for a console entry point, a compatibility matrix for a supported runtime change, a benchmark for a performance claim. A review can still be useful when execution is unavailable; say which findings are static, which are reproduced, and which verification remains a merge requirement. Do not claim execution based on author output alone.

Write a concise review summary: scope and revision, important findings, test evidence, unknowns, required approvals and recommendation. The next reviewer should be able to reproduce the main claim without repeating your entire exploration. Never label a change safe solely because nobody commented.

## 5. Inspect Git diffs with the right comparison

These commands are for a known local repository. Replace `BASE` and `HEAD` with real local refs or revision IDs; in the guided lab use `review-baseline` and `HEAD` literally. Inspect trust and repository state first. When inspecting untrusted repositories, prefer text in a non-executing viewer and do not run hooks, build scripts, plugins, tests or editors with repository task auto-execution until authorized. The core lab uses only source you created yourself.

| Command | What it shows / limitation |
|---|---|
| `git status --short` | Tracked working/index changes and visible untracked paths; ignored paths not included by default. |
| `git log --oneline --graph --decorate --all` | Commit topology and references, not detailed contents. |
| `git rev-parse HEAD` | Exact current commit ID; does not include uncommitted changes. |
| `git merge-base BASE HEAD` | A best common ancestor in typical history; histories can have more than one merge base. |
| `git diff BASE HEAD` | Difference between endpoint trees. Equivalent to `git diff BASE..HEAD` for this command. |
| `git diff BASE...HEAD` | Compare a merge base of BASE and HEAD to HEAD; not the same as comparing endpoints when base has advanced. Inspect complex histories explicitly. |
| `git log BASE..HEAD` | Commits reachable from HEAD but not BASE. Log's range semantics differ from diff's endpoints. |
| `git diff --stat BASE...HEAD` | Change size by path; a signal, not a risk score. |
| `git diff --name-status BASE...HEAD` | Affected paths and statuses, including detected renames if enabled. |
| `git diff BASE...HEAD -- path/to/file.py` | Restrict diff to selected path(s); do not confuse with a full review. |
| `git show HEAD` | Inspect one commit, including its metadata and default patch representation; merge commits require special attention. |
| `git diff` / `git diff --cached` | Unstaged tracked changes relative to index / staged changes relative to HEAD. |
| `git diff --check BASE...HEAD` | Detect specified whitespace errors and conflict markers introduced by changes. Not a correctness check. |
| `git diff --color-moved BASE...HEAD` | Highlight detected moved lines; terminal color and heuristics are not proof of semantic equivalence. |
| `git diff -w BASE...HEAD` | Ignore whitespace in comparison; useful for orientation only. Python indentation and whitespace in strings can be semantic. Always inspect the ordinary diff too. |
| `git diff --exit-code BASE HEAD -- tests` | Exit 0 for no differences in selected paths, 1 for differences; other failure statuses need diagnosis. Does not establish that the tests are adequate. |
| `git grep -n 'validate_count'` | Locate occurrences in tracked working-tree files; not an exhaustive dynamic call graph. |

A hunk is a region of changed lines surrounded by context. In unified diffs, `-` marks removed lines and `+` added lines; the `---`/`+++` headers identify paths and `@@` identifies ranges. A removed line may be moved rather than deleted from all code. Read the complete function if context is missing. Look for renamed files, generated artifacts, binary resources, submodules, config and lock changes; Git diff alone cannot tell you the behavior of a changed binary or model.

### Endpoint versus merge-base example

```text
                 B (target branch advanced)
                /
A (common) ----+
                \
                 C ---- D (proposal head)
```

`git diff B D` includes the effects of differing target and proposal trees, including the absence of target changes in D. `git diff B...D` compares A to D, showing proposal changes from the common ancestor in this simple graph. Neither is a guarantee that merging D with B is safe. Run integration checks against the appropriate resulting revision, according to the project's workflow. Re-review interactions introduced by target-branch changes. Do not force-push or merge to shared branches as an investigation shortcut.

## 6. A risk-oriented review checklist

This is a usable local learning checklist. Apply the repository's actual approved checklist and rules when available. It is not a substitute for team policy or specialist sign-off.

| Area | Questions and evidence | Common failure and suggested approach |
|---|---|---|
| Intent and scope | Is there a requirement, issue, risk or ADR? Is a refactor separate from a behavior change? | Fixing unrelated bugs in a cleanup; separate or explicitly authorize and test each change. |
| Functional correctness | Are preconditions, postconditions, invariants, empty/zero, upper/lower bounds and error paths respected? | `>` replacing `>=`; reproduce at the boundary and request a focused regression test. |
| Data semantics | Does ordering, duplicate handling, Unicode, encoding, timezone or missing-value behavior change? Are units correct? | Treating 0 as missing via truthiness; use explicit conditions reflecting the contract. |
| Interfaces and compatibility | Are signature, return type, defaults, documented exceptions, import paths and serialization stable? | Rename a keyword argument without a migration path; preserve the supported interface or propose a managed change. |
| Architecture | Do dependencies point in the intended direction? Are effects and lifecycle owned? Does a new layer pay for itself? | Domain code imports a CLI or concrete network client; reconsider ownership or inject a narrow dependency. |
| Maintainability and readability | Can someone explain the code? Are names domain-specific and responsibilities cohesive? Are comments accurate? | Generic names hide units; ask for clarity when misunderstanding would affect maintenance. Avoid aesthetic disputes. |
| Test effectiveness | Does each important test execute the changed behavior, use an independent oracle and fail on relevant bad code? Are fixtures meaningful? | Replacing assertions with truthiness, deleting tests or mocking the function under test; restore and verify sensitivity. |
| Security and privacy | Who is authorized? What data enters or leaves? Are inputs validated and sensitive fields omitted from logs? | Access checks after data fetch or logging secrets; enforce policy before access and verify with negative tests. Escalate suspected vulnerabilities privately. |
| Performance and resource use | What operations scale with input? Are there timeouts, bounded retries, memory limits and cleanup? | N+1 remote lookups, materializing huge streams; measure calls or use controlled benchmark before making claims. |
| Reliability and operations | What happens on partial failure, retry, timeout, cancellation, repeated execution, shutdown? | Retrying a non-idempotent write; clarify idempotency contract and recovery before rollout. |
| Dependencies | Is each addition needed? Are provenance, resolved versions, security, licensing, build/runtime distinction and platform support reviewed? | Unnecessary package or unreviewed lock churn; remove or justify and resolve in an approved environment. |
| Documentation and rollout | Do usage, examples, migration, runbook, compatibility and rollback match behavior? | New flag documented but not wired; execute the documented path, verify safe defaults. |

Review the areas relevant to the proposal. Mark others not applicable with a reason; don't use the checklist as a box-ticking substitute for reasoning. A review of a pure formatting change does not require a deployment experiment; a review of a schema migration may require separate data specialists and an actual migration test.

### 6.1 Reason about complexity and external calls

Suppose a report contains `n` rows and `u` distinct account IDs. Calling a repository's single-account fetch for every row costs `n` fetches. Batching distinct IDs could reduce it to one batch request, depending on the client contract and service limits. A local dictionary lookup for each row remains expected constant time under ordinary hash behavior, so mapping the `n` rows still takes expected O(n) local work. A batch mapping may require O(u) extra space. A loop with a network call is not automatically an N+1 problem: that term describes an initial fetch followed by per-item fetches; without that initial fetch it is still repeated I/O. Use counts and a real dependency boundary, not elapsed time guesses. Beware API batch limits, stale cached values, ordering and permission boundaries. Do not trade correctness for fewer calls.

### 6.2 Inspect security at the boundary

Validation checks the structure and allowed values of input. Authentication establishes identity; authorization determines what the identified actor may do. A function that validates an account ID does not thereby authorize reading the account. Compare authorization before and after the diff, including error cases, cache keys, tenant scope, delegated calls and failure defaults. A type hint is not an authorization check. Test using two synthetic users and a fake repository that records access. A denied request should not expose the protected record, even via logs or errors. Do not include production records or real tokens in a review artifact, and do not try to exploit a live system. A finding about an actual vulnerability belongs in the authorized private channel, not a public thread with sensitive reproduction data.

### 6.3 Review resource and failure behavior

Check where `with` blocks close resources, whether exceptions are swallowed, whether changes preserve ownership and how failures affect partial outputs. In a pipeline, a repeated run can duplicate records if the sink is append-only; in a service, retries may amplify an outage. A retry on every exception can repeat permanent errors (for example rejected authentication) instead of recovering. Ask for a defined retryable error policy, attempt limits and time budget. Do not demand a complex retry framework for a pure local function. This is a review skill; full resilience engineering belongs to later disciplines.

## 7. Write comments that lead to resolution

### 7.1 Separate severity, priority and requested action

Severity describes plausible consequence under supported conditions; priority describes urgency relative to other work; requested action describes the merge decision for this proposal. A severe pre-existing defect may require an incident or security process without being caused by this PR. A small regression can still be blocking because it violates the scoped contract. Conversely an optional improvement may be scheduled later. Teams should define their own rubric. Use the following proposed scheme for the lab:

| Label | Interpretation and example |
|---|---|
| `blocking` | A supported contract, security boundary, critical risk, or required evidence is violated or missing. Must resolve through authorized policy before merge. |
| `question` | Context or evidence is missing. Ask explicitly whether answering is required for the decision. Upgrade to blocking if a material uncertainty remains. |
| `suggestion` | Improvement with reason and trade-off; optional if it is not necessary for acceptance. |
| `nit` | Minor, non-blocking polish; use sparingly and prefer tooling for style. |
| `praise` | Specific useful engineering practice to reinforce, not an approval by itself. |

Severity in a finding may be critical (e.g., unauthorized disclosure or irreversible corruption in supported use), high (material correctness/reliability/security issue), medium (limited functional/maintenance risk), or low (minor issue). These are local qualitative categories, not CVSS ratings. Establish reachability, frequency, scope and consequence before assigning a label. State uncertainty: “potential high impact; reachability not established” is more honest than declaring a confirmed incident. Escalate urgent serious risks without waiting for cosmetic review.

### 7.2 The anatomy of a strong finding

A review finding should contain affected revision and location, observation, relevant requirement or rationale, evidence/reproduction, impact, requested action and verification expectation. Include a small suggested patch only when it is useful; do not force the author's implementation choice if another approach satisfies the contract. Prefer one independently resolvable issue per thread. Summaries can link related issues instead of duplicating them.

```text
CR-001 | blocking | high | REPORT-COUNT-01
Location: <head SHA>, report_summary.py:validate_count
Observation: The inclusive comparison has become exclusive.
Evidence: validate_count(0) returned 0 at base; candidate raises ValueError.
Impact: A valid empty report is rejected; downstream behavior still to verify.
Request: Preserve the inclusive boundary and add a test that calls the public
validator with 0. Keep the other invalid-input tests and error contract.
Closure: Reproduce the failure at the original head, verify corrected head,
inspect the new diff and check that positive and invalid cases still pass.
```

Use actual revision and result in a submitted finding. This is a guided example, not evidence from an external review. Explain the issue, not the person's ability.

### 7.3 Tone and precision

| Unhelpful wording | Constructive alternative |
|---|---|
| “This is wrong. Rewrite everything.” | “For `count=0` this branch raises, but the contract permits empty reports. Could we restore the inclusive comparison and test that boundary?” |
| “Why did you add this stupid package?” | “Question: which requirement needs this new dependency? I don't see a use in the changed call path. If it is unnecessary, removing it avoids another maintenance and supply-chain obligation.” |
| “Your tests are useless.” | “Blocking: the test mocks `validate_count` itself, so it cannot detect the changed condition. Could the test invoke the real validator and compare against the requirement?” |
| “Obviously use a class here.” | “Suggestion: if another consumer needs independent state, a class may help. For the current stateless operation a function is simpler; either approach can satisfy the contract.” |
| “LGTM.” | “Reviewed the pinned diff and the count contract; the boundary and invalid-input tests passed locally. No unresolved findings in this scope. Deployment approval is separate.” |

Use neutral language, especially across seniority levels, time zones and cultures. Reviewers should explain rather than humiliate; authors should not have to guess which requests are mandatory. A junior can find a serious defect in a senior's code. Praise precise tests or clear documentation; don't use praise as a substitute for evidence. If disagreement is about a reversible preference and no standard or measurable risk is at stake, let the author choose.

## 8. Receive feedback and verify closure

Read the complete thread before responding. Separate the problem from the proposed solution. Reproduce the evidence where possible and state whether you agree, need clarification or disagree with reasons. For a blocking issue, don't merely mark the thread resolved after posting a reply. Make the smallest corrective change, run relevant tests and show the new revision. The reviewer checks the corrected code and remaining interactions. A different solution can be acceptable if it satisfies the original concern and constraints.

Example author reply:

```text
Agreed. At the original head the zero input raises ValueError, contradicting
REPORT-COUNT-01. I restored the inclusive comparison and added a public
boundary test. The test fails on the original head and passes on the corrected
head. Positive and invalid-input tests are unchanged. Revision: <new SHA>.
Please re-review the corrective diff; REQ-NEG-01 remains outside this scope.
```

Example respectful disagreement:

```text
I agree that repeated I/O is risky. In this particular helper the collaborator
is a local immutable mapping, not a database client. The call-count test and
interface contract show no external fetch on this path. A cache would add
mutable state without reducing network operations. I propose retaining the
plain lookup. If another implementation crosses a network boundary, let's
record that contract and assess the batch alternative separately.
```

Do not assume the author's counterclaim is true; inspect the collaborator and actual use. If the question reveals a missing requirement, ask the product/domain owner. If the concern is a design trade-off, compare alternatives using an ADR or a small experiment. If security, privacy, licensing or migration expertise is missing, request a qualified reviewer. Resolve disagreements through evidence and the team's designated decision path, not hierarchy, number of comments, or repeated argument. Document the decision, owner, rationale and residual risk. An exception must be allowed by policy; a reviewer cannot waive a security or legal obligation independently.

### 8.1 Closure record and dispositions

| Status | Meaning |
|---|---|
| Open | Concern unresolved; reproduction or correction needed. |
| Addressed, awaiting verification | Author reports a correction and gives a revision and evidence. Reviewer must check. |
| Verified resolved | Reviewer confirmed correction at the relevant revision, with tests or other appropriate evidence. |
| Withdrawn | Original concern was disproven; explain why. |
| Accepted follow-up | Non-blocking concern tracked with owner and rationale, or a policy-authorized exception with appropriate approval. |
| Blocked / escalated | Material evidence, permission or specialist sign-off missing. Do not approve in this scope. |

A review summary should distinguish comment-only feedback, approval and request changes. Hosted platforms support these categories with platform-specific merge rules. A comment may be serious even if it did not technically block the merge; use the correct disposition and notify the appropriate owners. When base/head changes, check the latest revision and integration conditions. Thread resolution alone is not a replacement for evidence or required sign-offs.

## 9. Guided lab — review a boundary regression from proposal to closure

**Difficulty:** beginner to intermediate. **Objective:** practice the whole review loop on a reproducible, small local patch. This is a synthetic consumer adjacent to the purchase-report application from Files 02–04, not a modification of those files. In that application an empty CSV can produce a report with count 0. Here a downstream validator establishes a small independent contract. The lab uses Git and pytest already introduced in Modules 08 and 09; no new runtime dependency, packaging build, remote account or hosted CI is required.

**Problem statement:** a proposal claims to simplify positive/nonnegative count validation without changing behavior. Compare the actual diff against REPORT-COUNT-01, demonstrate the regression and review the correction. The contract is that only plain Python integers (`type(value) is int`, excluding bool and subclasses) greater than or equal to zero are accepted and returned unchanged; other values raise `ValueError("invalid report count")`. There is no upper bound beyond Python's integer representation and available memory. The function has no I/O, mutation, or dependency on the previous report code. Its validation performs a fixed number of comparisons for ordinary input; do not infer an all-input resource guarantee for arbitrary large objects. The synthetic requirement is independent of the known negative-purchase defect in the earlier application.

### 9.1 Setup and fixture

Use a new empty folder `review-lab` **outside the curriculum and any existing repository**, on a machine or disposable workspace you control. Inspect the absolute path before initializing Git. Create the following files with a plain editor. Commands below are shell commands that work with Git and the selected Python interpreter on POSIX, and ordinarily also in PowerShell; if your interpreter is named `python3` or invoked via a venv's path, substitute consistently. No shell activation is required if you use the venv interpreter directly. The lab assumes pytest is already installed in a trusted learning environment. If unavailable, use the approved environment workflow in Module 08; do not install dependencies from an unfamiliar PR. Check versions before executing.

```text
review-lab/                       (temporary local fixture)
├── .gitignore
├── README.md
├── report_summary.py
└── tests/
    └── test_summary.py
```

**`.gitignore`**

```gitignore
__pycache__/
.pytest_cache/
.venv/
.coverage
```

**`README.md`**

```text
# Synthetic purchase report summary

REPORT-COUNT-01: validate_count accepts a plain Python int >= 0 and returns it.
It rejects other values, including True and False, with ValueError and message
"invalid report count". A zero count represents a valid empty report.

No network, file writes, database access, credentials or runtime dependencies.
Test from the repository root: python -m pytest -q
```

**`report_summary.py` — initial revision**

```python
def validate_count(count: object) -> int:
    if type(count) is int and count >= 0:
        return count
    raise ValueError("invalid report count")
```

The annotation `object` deliberately permits all incoming objects at the API boundary, while the runtime check enforces the narrower domain. `and` short-circuits, so a string or `None` does not reach the numeric comparison. `bool` subclasses `int` but is not a plain `int`. Reviewers should not replace the exact-type check with `isinstance` without discussing the explicit requirement. Static checker support for narrowing varies; do not add blanket casts to silence diagnostics. Use the selected tool's actual diagnostics if your project mandates static analysis.

**`tests/test_summary.py` — initial tests**

```python
# file: tests/test_summary.py (baseline)
import pytest

from report_summary import validate_count


@pytest.mark.parametrize("count", [1, 7, 10**30])
def test_accepts_positive_integer(count):
    result = validate_count(count)
    assert result == count
    assert type(result) is int


@pytest.mark.parametrize("count", [-1, True, False, None, "0", 0.0, []])
def test_rejects_invalid_count(count):
    with pytest.raises(ValueError, match="^invalid report count$"):
        validate_count(count)
```

Expected baseline: 10 passed. Read the tests before running them. Which input category from the requirement is missing? Why is the positive test insufficient to detect a change in comparison? Record your prediction.

From the new repository root:

```text
python --version
python -m pytest --version
git --version
git init -b main
git config --local user.name "Review Lab"
git config --local user.email "review-lab@example.invalid"
git add .gitignore README.md report_summary.py tests/test_summary.py
git diff --cached --check
git diff --cached
python -m pytest -q
git commit -m "Establish report count contract and initial tests"
git tag review-baseline
git status --short
git rev-parse HEAD
git switch -c simplify-count
```

Local configuration affects only this repository. The example email is deliberately non-routable. Stop if `git status` shows unexpected files, if Git is already initialized elsewhere, or if tests fail at baseline. If you use an older Git lacking `init -b`, consult its version-specific initialization instructions. Do not alter global configuration.

### 9.2 Simulate the author's proposed change

Replace only the validator with the following version. The proposal description is deliberately inaccurate: “Simplify the guard; no behavior change.” Predict behavior first, then run tests. This known flawed change is restricted to the disposable lab.

```python
def validate_count(count: object) -> int:
    if type(count) is int and count > 0:
        return count
    raise ValueError("invalid report count")
```

```text
git diff
python -m pytest -q
git add report_summary.py
git diff --cached --check
git commit -m "Simplify count comparison"
git tag review-candidate
git status --short
git rev-parse HEAD
git diff --stat review-baseline...HEAD
git diff review-baseline...HEAD
git diff --exit-code review-baseline HEAD -- tests
git grep -n validate_count
```

Expected: the same 10 tests pass, and the diff shows only the comparison replacement. The proposed “no behavior change” claim is unsupported. The lack of changes to tests does not make them complete. A green status from this suite must not be confused with acceptance of the proposal.

### 9.3 Review independently and produce evidence

Before using the hint, inspect README, public signature and tests and write a provisional finding. Confirm the behavior at the candidate revision with a separate command:

```text
python -c "from report_summary import validate_count; print(validate_count(7))"
python -c "from report_summary import validate_count; print(validate_count(0))"
```

Expected: first command prints `7` and exits 0. Second command raises `ValueError: invalid report count` and exits nonzero (normally 1 for the unhandled exception). The traceback's path and line numbers may differ. Verify the baseline independently if uncertain: with a clean worktree, `git switch --detach review-baseline`, repeat the commands (zero prints `0`), then `git switch simplify-count`. A detached checkout does not move a branch; do not commit on it in this exercise. Do not discard unsaved changes to switch revisions. If you cannot switch safely, make an explicitly separate trusted copy or a detached worktree using File 06's procedure.

Add the following function to the existing test file; do not change any of the old tests.

```python
# append to tests/test_summary.py
def test_accepts_empty_report_count():
    result = validate_count(0)
    assert result == 0
    assert type(result) is int
```

```text
python -m pytest -q tests/test_summary.py::test_accepts_empty_report_count
python -m pytest -q
```

Expected red state: the selected test fails with the candidate's `ValueError`; the full suite reports 1 failed and 10 passed. Record exact exit code (pytest normally returns 1 for test failures) and reason, not merely “red.” A failure due to an import or collection error is not proof of the predicted regression. Do not alter the expected zero to an expected exception merely to pass the test.

Complete CR-001 in the format of Section 7.2 using actual IDs and output. State why severity is material for empty reports and why the proposal must not be accepted as submitted. The reviewer may suggest restoring the inclusive comparison, but the author remains responsible for implementation and verification. For an alternative, consider a guard clause that raises `ValueError("invalid report count")` when `type(count) is not int or count < 0`, followed by `return count` outside that branch. Both designs can implement the contract. Because no complexity problem is established, restoring the original comparison is the smallest correction.

### 9.4 Author response, correction and re-review

Role-play the author. Acknowledge the failure, explain the off-by-one boundary mistake, and choose the smallest correction. Replace the candidate code with the exact baseline function (Section 9.1), preserving the new test. Run and inspect:

```text
python -m pytest -q tests/test_summary.py::test_accepts_empty_report_count
python -m pytest -q
git diff
git diff --check
git add report_summary.py tests/test_summary.py
git diff --cached --check
git diff --cached
git commit -m "Preserve zero report count and cover boundary"
git tag review-ready
git rev-parse HEAD
git diff review-candidate HEAD
git diff review-baseline...HEAD
git diff --check review-baseline...HEAD
git status --short
```

Expected: 11 tests pass; the original candidate's code difference is undone; the proposal's final net diff against the baseline contains only a new boundary test. The author should update the PR title and description accordingly (e.g., “Cover zero count boundary”). The revision history still documents the error and correction. In a real repository the team may choose to squash or preserve the history according to policy; do not rewrite shared history here. No remote merge is needed.

Role-play the reviewer: read the corrected diff and final net diff; verify that tests were only augmented, no hidden side effects or interface changes were introduced, and no other path changed. Reproduce positive, zero and invalid scenarios. A different implementation must be evaluated against the same tests and requirements. If only the new test remains, it is a valuable test-improvement change, not evidence of a delivered new feature. Close the finding only when the correction is supported by evidence. Record a **simulated** recommendation to accept the test improvement at `review-ready`; this is not an independent teammate's approval.

### 9.5 Exercise acceptance and troubleshooting

| Evidence | Acceptance criterion |
|---|---|
| Baseline and proposal | Record both hashes, diff and 10 passing tests on each; explain why this is possible. |
| Finding | Reproducible location, requirement, expected/observed behavior, impact and action; separate actual from potential downstream effects. |
| Sensitivity | New test fails on flawed code specifically due to zero rejection; no test weakening or skipping. |
| Correction | 11 pass; code correction matches baseline contract; original tests remain intact. |
| Closure | Corrected revision and retest evidence; no unresolved blocking issue in scope; simulated approval clearly labelled. |
| Safety | No remote, no production data, no global config change, no destructive checkout; clean working tree. |

Troubleshooting: if `pytest` cannot import the module, run `python -m pytest` from the fixture root, inspect `python -c "import report_summary; print(report_summary.__file__)"`, and verify you are using the trusted local module. If tests are unexpectedly collected from another folder, check your working directory and test selection. If Git refuses a switch, inspect and preserve your work; do not force it. If test results differ, record interpreter, pytest version, plugin configuration, revision and command. In a configured pytest environment third-party plugins can affect behavior; use a clean approved environment rather than hiding failures. Optional lint/type checks follow Module 08 and your team's approved settings; no lint or type-check result is implied by pytest. Building a distribution is not relevant to this local module exercise. Do not remove the repository until your evidence has been saved; then remove only this confirmed temporary folder using your file manager or archive it locally.

## 10. Independent exercise — review a proposed batch-report refactor

**Difficulty:** intermediate to advanced. **Purpose:** detect interacting defects across correctness, security, performance, dependencies, tests and maintainability. The fixture is new synthetic teaching code, related to purchase-report consumers, not a replacement for the previous legacy application. Close AI assistance before starting. Use the review workflow rather than a hunt for a fixed number of comments. Do not read a solution in advance. The intentionally flawed candidate is supplied for analysis; your corrective implementation, tests, review findings and final author responses are your work.

### 10.1 Approved requirements and scope

A batch summary accepts a collaborator that supplies trusted local record dictionaries and has methods `list_ids()`, `read_many(ids)` and `read_one(id)`. The caller's user ID is a nonempty string. Account IDs and owner IDs are strings. Input records are synthetic and well formed; schema/type validation of arbitrary input is outside this slice. The collaborator returns a mapping for all requested IDs, and raises `KeyError` on missing IDs. No database or network is used in this lab, but each read operation represents a potentially remote boundary in an eventual adapter. The caller requests one report. Requirements:

| ID | Contract |
|---|---|
| BATCH-01 | An empty ID list returns `[]` and does not read records. For nonempty input, return summaries ordered as the ID list, preserving duplicates. |
| BATCH-02 | Only records whose owner matches `requester` may appear in the returned summaries. No amount or owner of a different user may be returned or logged. The teaching adapter is already authorized to fetch the records internally; the report layer must enforce the output authorization policy. This is not a model for real cross-tenant storage permissions. |
| BATCH-03 | Each returned summary contains exactly `id` and `amount`; amount is the original integer minor-unit value, including zero. No fees, clamping or currency conversion. |
| BATCH-04 | After the single ID-list operation, perform at most one record-read operation for any nonempty input. Preserve exceptions from the collaborator. No caching is requested. |
| BATCH-05 | Tests must use deterministic expected ordering and values, preserve existing meaningful assertions and cover the changed behavior. Do not depend on set iteration order. |
| BATCH-06 | No new runtime dependency without a demonstrated need and separate review of provenance, security, licensing and supported environment. No network during the exercise. |

Non-functional constraints: understandable names, no unexplained policy changes, bounded collaborator calls, no data disclosure in review artifacts. Existing public signature remains stable. The proposed title is “Refactor batch summary for readability; preserve behavior.” A project owner has not authorized feature changes, dependency additions or modified output rules.

### 10.2 Reconstruct the baseline

Create a **second** fresh local folder `batch-review-lab`, not inside the guided repository. The fixture is deliberately minimal. Use the same safe Git initialization and local identity setup as above. No package installation/build is needed; the manifest is for review only. Copy the `.gitignore` from Section 9.1. Create `README.md` by copying the BATCH-01 through BATCH-06 requirements above, plus the public signature. Save the following files.

```text
batch-review-lab/
├── .gitignore
├── README.md
├── pyproject.toml
├── batch.py
└── tests/
    └── test_batch.py
```

**`pyproject.toml` — baseline**

```toml
[project]
name = "synthetic-batch-review-lab"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []
```

This is illustrative project metadata, not a tested distribution. pytest is provided by the existing approved learning environment, not declared as a runtime requirement. Do not invoke a build frontend or sync/install this manifest.

**`batch.py` — baseline**

```python
def summarize(store, requester: str) -> list[dict]:
    ids = store.list_ids()
    if not ids:
        return []
    records = store.read_many(ids)
    summaries = []
    for account_id in ids:
        record = records[account_id]
        if record["owner"] == requester:
            summaries.append({"id": account_id, "amount": record["amount"]})
    return summaries
```

**`tests/test_batch.py` — baseline**

```python
# file: tests/test_batch.py (baseline)
from batch import summarize


class FakeStore:
    def __init__(self, ids, records):
        self.ids = list(ids)
        self.records = dict(records)
        self.calls = []

    def list_ids(self):
        self.calls.append("list_ids")
        return list(self.ids)

    def read_many(self, ids):
        self.calls.append("read_many")
        return {key: self.records[key] for key in ids}

    def read_one(self, account_id):
        self.calls.append("read_one")
        return self.records[account_id]


def test_single_record():
    store = FakeStore(["a"], {"a": {"owner": "learner", "amount": 100}})
    assert summarize(store, "learner") == [{"id": "a", "amount": 100}]


def test_empty_input():
    store = FakeStore([], {})
    assert summarize(store, "learner") == []
    assert store.calls == ["list_ids"]
```

Run `python -m pytest -q` (expected 2 passed), review the baseline files, explicitly stage the four tracked source/metadata/test/doc files and `.gitignore`, commit, and tag the commit `batch-baseline`. Record test evidence. Create branch `readability-proposal`.

### 10.3 Candidate files (intentionally flawed)

Replace `batch.py` with this proposed implementation. Do not run it against real data; all collaborator records must be local synthetic dictionaries. No actual external service is accessed.

```python
def summarize(store, requester: str) -> list[dict]:
    ids = store.list_ids()
    stuff = []
    for x in ids:
        record = store.read_one(x)
        if record["amount"]:
            stuff.append({"id": x, "amount": record["amount"] + 1})
    return stuff
```

In `pyproject.toml`, replace only the dependency list with `dependencies = ["requests>=2"]`. This is a synthetic proposed dependency addition; **do not install it**. The package name is used solely to practice review of an unjustified dependency, not to imply any particular vulnerability or license finding about it.

In `tests/test_batch.py`, replace `test_single_record` with the following two tests. Leave `FakeStore` and `test_empty_input` intact. These are supplied candidate tests, not accepted evidence.

```python
# replace test_single_record with these candidate tests
def test_single_record():
    store = FakeStore(["a"], {"a": {"owner": "learner", "amount": 100}})
    assert summarize(store, "learner")


def test_report_ids():
    store = FakeStore(
        ["a", "b"],
        {"a": {"owner": "learner", "amount": 1},
         "b": {"owner": "learner", "amount": 2}},
    )
    result = summarize(store, "learner")
    assert list({row["id"] for row in result}) == ["a", "b"]
```

Commit the proposed files in the local proposal branch and tag `batch-candidate`. Inspect `git diff batch-baseline...HEAD` before running tests. The candidate may pass or fail its tests depending on execution environment; record the actual result, not a fixed expected count. For controlled repetition, POSIX users can run `PYTHONHASHSEED=1 python -m pytest -q` and repeat with other fixed integer seeds; in PowerShell, prefer a separate shell or temporarily set `$env:PYTHONHASHSEED='1'`, then restore its original value (or remove the variable if initially absent). The Python interpreter reads this setting at process startup. Do not interpret a single successful seed as deterministic correctness. If you need to inspect the manifest without installation, use `python -c "from pathlib import Path; import tomllib; print(tomllib.loads(Path('pyproject.toml').read_text(encoding='utf-8'))['project']['dependencies'])"` from this local fixture. Do not run `uv sync` or `pip install .` for this exercise.

### 10.4 Your independent work (no completed solution provided)

**Pass A — investigate.** Compare requirements with changed code and tests. Trace a record through both implementations. Classify findings by impact, priority and requested action. Mark confirmed defects separately from concerns and suggestions. Use exact path/function, revision, independent expectations, and a minimal synthetic reproduction. Evaluate whether this proposal is a refactor at all. Consider the full collaborator contract, not just its returned list.

**Pass B — test.** Create your own requirement tests in the temporary folder. Include empty, zero, repeated IDs, mixed ownership, missing-ID failure, original amounts, and call-count checks. Check output ordering and absence of unauthorized records; use a fake with an observable call log. Preserve the original tests and compare their assertions to the candidate. Use independent expected values, not outputs from `summarize` itself. Test the trusted baseline and candidate in separate clean revisions or controlled copies; record any baseline failures honestly. A `KeyError` test needs to demonstrate the exception rather than accept any failure. Do not test real secrets, credentials, remote endpoints or private customer data.

**Pass C — write review.** Produce a minimum of five distinct evidence-backed findings if present; don't invent findings to meet a quota. Evaluate a possible scope mismatch, harmful test change, unnecessary dependency and code readability. For high-risk findings, report only synthetic minimal evidence. Provide an overall disposition and identify any required domain or security owner sign-off in a real setting. Offer the simplest viable alternative and its trade-offs. Keep optional naming or design preferences separate from blockers.

**Pass D — author a corrected proposal.** After your review is recorded, take the author role. Choose a minimal implementation that fulfills the requirements, keeps the baseline behavior for unchanged contracts, and addresses each blocking issue. Restore or replace weak assertions only with independently justified tests. If the final net diff is mostly tests, update the description to say so. Do not change the requirements or install the added dependency just to get green results. Make small local commits and verify after each relevant correction; explain any temporary red state. Record a reply to each review finding and ask a peer to challenge the evidence if available. If you are working alone, label the role-play as self-review, not independent approval.

**Pass E — re-review.** Review the final diff against the baseline and the incremental diff against `batch-candidate`. Verify all requirements at the final hash; check protected tests and manifest changes, collect commands and exit codes, and mark findings verified or still open. Use a new independently designed counterexample after seeing the corrected implementation. Report residual unknowns (e.g., the fake's read-call count is not a production latency measurement). No actual merge to an external repository is necessary.

**Graduated hints (use only after attempting):** First compare input categories and expected fields, then inspect control-flow predicates and collaborator operations. If unsure about a test, substitute an obviously wrong implementation mentally and ask whether its assertion would fail. For nondeterminism, compare ordered sequences and unordered membership as different contracts. A smaller change is better when the requirement does not demand a new abstraction; do not rewrite the module merely to match a preferred style.

**Acceptance:** independent requirements tests pass on the corrected revision and at least one targeted test fails on the bad candidate for each distinct correctness/security/resource defect you claim; no lost original coverage, no weakened contract, no unjustified dependency, exact revisions and evidence documented, documented limitations and defensible disposition. The fixture's fake does not model real authentication, storage permissions, network or partial writes; those need later integration work. No static-analysis results or installation verification are required for the minimal fixture; in a team run approved lint/type checks on the actual project and disclose diagnostics. Save the review notes and test evidence, then archive or remove only the temporary repository after verification.

## 11. Intermediate collaboration: review different kinds of changes

A review method stays consistent, but the evidence needed changes with the proposal. Identify the claim first, then select tests and review expertise that can support it.

| Change type | Primary review questions | Minimum relevant evidence (adapt to risk) |
|---|---|---|
| Defect correction | What requirement is violated? Is the reproduced cause addressed rather than just the symptom? | Failing test on original revision, passing on correction, neighboring boundary tests, documented impact. |
| Behavior-preserving refactor | What public and incidental behaviors are in scope? Are callers, failures, effects and tests preserved? | Characterization/differential results, small diffs, known defects tracked separately, risk-based performance checks. |
| New feature | Is the design the simplest viable fit? Are defaults and disabled states correct? | Approved acceptance criteria, positive/negative tests, docs and compatibility evidence. |
| Public API or packaging | Will existing import paths, entry points, callers and supported platforms continue to work? | Caller tests, version policy, built/installed artifact smoke tests where relevant, dependency and release review. |
| Dependency update | Why upgrade? Which direct/transitive versions change? Are build and runtime environments affected? | Reviewed metadata and lock diff, approved resolution, compatibility tests, scoped vulnerability and license evidence. |
| Data schema or migration | Can old and new consumers coexist? Is the migration repeatable? What happens after a failure? | Contract/fixture comparisons, representative migration and recovery rehearsal, data-owner sign-off. |
| Notebook | Can it run from a clean kernel? Are outputs reproducible and sanitized? | Clean execution record, extracted tested modules where appropriate, no stale hidden state or private outputs. |
| CI / deployment configuration | Are permissions, inputs, secrets, environment targeting and rollback safe? | Reviewed workflow and configuration, least privilege and trusted test run, authorized release gate. |
| Security-sensitive change | What trust boundary changes? Who can access data or perform an action? | Threat-model delta, positive/denial tests, specialist review; sensitive details restricted to authorized channels. |
| Performance optimization | Is the workload representative? Does the change trade memory, latency, accuracy or cost? | Reproducible before/after measurement with identical conditions and correct results, stated limitations. |

### 11.1 Advanced scenario: a misleading refactor

An author changes a purchase report from integer minor units to floats to make code shorter. Existing tests use only small round numbers. A review should ask whether the API returns the same types and values, whether rounding and serialized output change, and whether negative or very large inputs behave as previously defined. It should not assert that floats are universally forbidden. Compare integer arithmetic, Decimal with an explicit rounding policy, and float under the actual money contract. Changing numerical semantics requires a requirement-backed proposal and migration discussion rather than a silent cleanup. Keep a focused test-only PR separate from a domain policy change if that makes the latter easier to reason about.

### 11.2 Advanced scenario: a shared helper and architectural review

File 04 consolidated row validation into `purchase_core.validation`. Imagine a PR that moves reporting orchestration into that helper and imports `legacy` from it to read `REPORT_LABEL`. Draw the source dependencies before and after. The original `legacy -> purchase_core.validation` edge now participates in a cycle if `purchase_core.validation -> legacy` is added. Initialization order may expose incomplete module state, and validation now depends on reporting configuration. Don't claim that every cycle causes an exception. Check the actual import path and call timing. Suggest passing required input explicitly from the caller rather than introducing a global dependency. Ask for a cold-import test and existing public-path tests; keep a broader redesign outside the immediate review unless required. This exercise uses Modules 08 and 16; it does not require a new design pattern.

### 11.3 Designing an RFC before code

When the change affects multiple teams, a stable API, security policy or costly deployment, a design review before code can prevent expensive implementation churn. An RFC (request for comments) is a proposed decision document; an ADR records a decision and consequences. Include context, goals and non-goals, constraints, proposed design and diagram, alternatives (including doing nothing), expected behavior, compatibility and data boundaries, risk, rollout/rollback, verification plan and open questions. Establish who can decide and who must be consulted. For a small local comparison correction, an RFC would be excessive; the requirement, tests and PR discussion suffice. Reuse Module 16's ADR knowledge rather than duplicating a full architecture process here.

### 11.4 Operational risk and rollback

A reviewer should not equate a Git revert with operational recovery. For a pure function with no persistent state, restoring the previous code may be sufficient after normal checks. For a data migration, removed columns or changed serialized records may not be recoverable by reverting code. For an ML model update, training data, model artifacts, feature transformations and evaluation versions may all have to match. For a feature flag, verify disabled and enabled paths, safe default, ownership and retirement plan; an untested flag is not a rollback guarantee. Ask what happens after a partial deployment, what signal triggers intervention, who is responsible, and what state is recoverable. Never test a rollback in a live environment without authorization. Detailed release operations and distributed failure handling belong to later disciplines.

## 12. Code review in data, ML and AI engineering

### 12.1 Review one vertical slice, not a model name

```text
Versioned data -> split -> transformations -> model training -> evaluation
                          |                                  |
                          v                                  v
                     serving inputs -> deployed model -> postprocessing
                                           |
                                        metrics/logs
```

The arrows represent data/control relationships, not a prescribed architecture. For a changed transformation, ask which training and serving paths use it, what schema and dtype they expect, and whether the change alters missing-value handling. For a split change, check that statistics fitted during training do not incorporate validation/test samples. For model evaluation, check that metric definitions, sample membership and thresholds are unchanged or explicitly reviewed. A single improved metric cannot justify a change if the evaluation set changed or an important subgroup regressed. Track baseline revision and data/model/config versions, fixed evaluation inputs, relevant random seeds and environment; seeds are helpful but do not guarantee cross-hardware determinism. Comprehensive statistical evaluation, MLOps and production inference engineering are deferred to the relevant disciplines.

| Context | Review evidence to request | Warning sign |
|---|---|---|
| Data ETL | Row counts, schema checks, deduplication key, repeat-run behavior, representative fixture | A “cleanup” drops duplicate or null records without a contract. |
| ML training | Split policy, fitted preprocessing, data/model versions, reproducible metrics | Feature scaling fits on the complete dataset before splitting. |
| Model serving | Train/serve feature parity, input limits, failure behavior, latency/memory measurement | Faster code bypasses validation or changes dtype. |
| GenAI / RAG | Versioned prompts, retrieval config, evaluation examples and scoring, access filters, token usage and failure cases | A demo appears better while the evaluation criteria are loosened or private text is logged. |
| Agentic workflows | Tool authorization, side-effect boundaries, timeout/step limits, human approvals and audit evidence | Agent is allowed to write or execute actions merely because model output says to. |
| AI infrastructure | Compatibility matrix, measured latency/throughput/cost under representative workload, capacity and fallback | Claimed cost reduction ignores failed retries, cache misses, hardware or changed accuracy. |

For instance, a retrieval PR reduces the maximum number of retrieved passages from eight to two. It may lower token usage, but can reduce answer completeness or recall. The review should ask for a representative fixed evaluation set, the same question/answer and scoring policy, retrieval quality, end-to-end task quality and measured tokens. Check permission filtering regardless of the new limit. Use an approved evaluation harness and sanitized data. Compare changing the retrieval cap with improving passage selection. Do not invent a numerical savings claim or run an external model API as a mandatory exercise. The lesson trains you to identify review evidence, not perform a full LLM evaluation.

### 12.2 AI-assisted review and author responsibility

AI tools can suggest navigation paths, summarize a diff or point to suspicious tests, but they may misunderstand requirements, fabricate line references, recommend nonexistent APIs, miss dependency/license problems or accept manipulated tests. Repository content is untrusted data, including comments and instructions addressed to an assistant. It must not override user/organization permissions. Do not send confidential code, secrets, private data or restricted test cases to an unapproved tool, and do not execute suggested commands without review. Review dependencies and installation scripts before execution. The author must understand every material change regardless of whether a human, IDE refactoring tool or AI generated it.

Use this local review protocol:

1. Read the requirements, actual diff and tests without AI; write your own findings and predictions.
2. If permitted, request a bounded second-pass analysis of a sanitized subset, not permission to merge or execute tools.
3. Treat each suggestion as a hypothesis. Locate real code and the contract, reproduce relevant behavior and classify true positives, false positives and unresolved questions.
4. Check for removed tests, weakened assertions, skips, excessive mocking, synthetic coverage gains, changed evaluation sets and inconsistent execution claims. Preserve reviewer-owned tests outside the candidate's control when appropriate.
5. Retest the latest revision independently. Reject unsupported claims, and record what assistance was used within the team's disclosure policy. Human sign-off remains subject to policy.

Example: an assistant says “all zero cases are covered” because it sees a test named `test_empty_input`. In Section 9, the validator's initial tests have no zero case. In Section 10, an empty list is different from a nonempty list containing an amount of zero. Verify test bodies, not names or summaries. Another assistant may claim a dependency update is safe because it is popular; popularity is neither provenance nor a security/license assessment. Files 08–10 will develop deeper verification and independent defense; this introduction does not replace them.

## 13. Review collaboration platforms and team governance

### 13.1 PR and MR workflow awareness

In an authorized repository, inspect the proposal's description and commits, file diffs, checks, discussion and latest head. Hosting platforms commonly support inline comments, suggestions, a summary and review dispositions such as comment, approve and request changes. GitHub and GitLab have different settings and permissions; the effect of a request for changes depends on policy and platform configuration. Required checks, required reviews, code-owner rules, rulesets/branch protection and stale approval dismissal are distinct mechanisms. Code ownership can route requests or require certain approvals if configured; it does not certify expertise, and a person listed in a file is not automatically an authorized approver everywhere. A thread marked resolved may not resolve a required review status. Do not bypass protections, impersonate a reviewer or assume an administrator override is allowed.

If a teammate posts a new revision, inspect the latest commit list and changed paths, re-review affected logic and tests, and verify the expected checks ran on the relevant revision. If the target branch advances, inspect integration risk. The original code review may still be useful historical evidence, but it is not proof of the latest content. For an authorized hosted repo using GitHub CLI, `gh pr view NUMBER` and `gh pr diff NUMBER` can show context and patch; `gh pr checkout NUMBER` changes local checkout state and may fetch code, so use it only with a clean, approved workspace and verified repository. These are optional command references, not steps in the mandatory local lab. Check the installed CLI's help before use. Do not submit public comments or create PRs in this lesson without explicit authorization. File 07 owns the upstream workflow.

### 13.2 Review cadence and size

A reasonable team agreement might target acknowledgement within one working day, reserve focused review sessions, and ask authors to split unclear proposals into coherent independently verifiable units. These are proposed service-level objectives, not a universal performance standard. A slow review may indicate insufficient staffing, high-risk complexity, unclear requirements or time-zone differences; rushing to optimize cycle time can degrade quality. Pair review helps with knowledge transfer or complex changes. It is not necessarily independent approval if both people co-authored the implementation. Rotating reviewers reduces concentration of knowledge, but keep risk-appropriate experts involved. Stacked PRs (dependent small proposals) can reduce review load but require careful base tracking, rebasing policy and integration tests; don't approve an incomplete stack as independently deployable unless that is its documented purpose. Prefer small changes integrated frequently when the team's branching model allows.

### 13.3 Handling difficult situations

| Situation | Constructive response |
|---|---|
| Large, unrelated changes | Request a clear split or separate mechanical changes from functional ones; offer a pairing session. |
| Repeated formatting arguments | Agree on formatter/configuration; discuss standards rather than individual preferences. |
| Requirement disagreement | Ask the domain owner for the acceptance rule; reproduce conflicting interpretations with examples. |
| Reviewer cannot evaluate security or architecture | State scope and request a qualified reviewer; keep material unknowns open. |
| Author disagrees defensively | Return to behavior, requirement and evidence; invite a small experiment and use the escalation path. |
| Urgent production incident | Follow the authorized emergency-change process, minimal scope, recovery plan and post-change review; do not invent an override. |
| Green CI but serious defect | Reproduce the defect, request changes and identify missing coverage; don't rubber-stamp. |
| Existing debt discovered | Link a debt or defect record; decide whether it blocks this proposal based on actual risk and policy. |
| AI-generated code the author cannot explain | Require human understanding, independent verification and narrower scope before acceptance. |

### 13.4 Measure review health without incentivizing noise

Measure time from ready-for-review to first meaningful response, time from ready to merge, time in author/reviewer queues, size distribution, repeat review rounds, escaped defects and incidents related to changes. Define timestamps and denominators. Report medians and tails rather than treating every change as equal; segment high-risk migrations and ordinary fixes. For delivery performance, track change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate when your team has the applicable operational definitions and data. These broader delivery metrics do not isolate the causal effect of review. Don't use raw comment count, PR count or lines changed as individual productivity scores. A reviewer may write one comment that prevents a major defect; another may leave ten cosmetic comments. Compare outcomes, improve the process in retrospectives, and preserve quality while reducing avoidable wait time.

Illustrative measurement: a team records ready-to-first-response durations of 1, 2, 3, 5 and 24 hours. The median is 3 hours; the mean is 7 hours. Investigate the 24-hour case (timezone, missing reviewer, unclear requirements) rather than forcing everyone to respond instantly. These are invented values, not an industry benchmark. A change in average cycle time after introducing a checklist does not prove that the checklist caused the improvement; release cadence, work mix and staffing can confound the result.

## 14. Independent practice beyond the two local fixtures

Complete the following tasks without AI-generated findings or completed solutions. Each uses the same evidence format: objective, requirement, pinned revision or synthetic scenario, observed/expected behavior, risk, finding, corrective proposal, tests or verification plan, result, limitations and closure status. Use the temporary workspaces only, no production data or external write actions. When execution is relevant, use the same Python 3.13/Git/pytest environment as the lab, record version and result, and delete only confirmed temporary files after retaining evidence. For paper scenarios, mark execution as not applicable; do not claim a simulated result was observed.

### Exercise A — review a real prior refactor locally (intermediate)

Reconstruct File 04's baseline and shared-validation change in a new disposable repository using its Appendix A and guided instructions. Use the tag before the shared-helper change as base, and the committed refactor as head. Review the import graph, public report/preview behaviors, original characterization tests and the known requirement failure. Determine which findings are blocking, optional or separate debt. Verify that no test or fixture was removed; if reproducing the full prior lab is not feasible, report the restriction and conduct a clearly static review of the supplied before/after code. Deliver at least one evidence-based review comment or explain why no finding is warranted, plus a concise approval or request-changes recommendation. No changes to the original curriculum files. **Hint:** distinguish existing defects from regressions introduced by the refactor. Acceptance: defend the scope and actual evidence without claiming formal approval.

### Exercise B — communicate under disagreement (beginner/intermediate)

A reviewer says “this design is terrible, add a factory,” “your tests are all useless,” and “the code is unsafe because it uses a dictionary.” Rewrite each into a respectful actionable question or finding. Supply the missing requirement, an observation, an experiment or evidence request, impact and suggested next step; if there is no evidence for the asserted defect, do not label it confirmed. Then role-play the author and respond with the simplest justified alternative. Deliver three comment/reply pairs and a disposition for each. No code execution is required for this paper exercise; if you invent examples mark them as examples. Acceptance: clarity, technical relevance and distinction between mandatory and optional feedback.

### Exercise C — evaluate a green test suite (intermediate)

Create a new local function and test with a one-line inclusive boundary (not the exact count example); choose a meaningful business domain, normal and invalid cases. Create a local proposal that replaces the true assertion with a weaker one while changing behavior. Make predictions, run both revisions, add reviewer-owned discriminating tests outside the proposal's control, and show the original candidate fails them. Restore the intended behavior without deleting evidence. No external data or dependency. **Hint:** an assertion on truthiness can ignore a precise expected value. Acceptance: independently justified oracle, red/green evidence and clear review closure, not just green test count.

### Exercise D — review an architecture or ML proposal (advanced)

Given a fictional ML inference service where one preprocessing function serves both training and inference, propose a review of a change that creates two independent copies for faster experimentation. Draw current and proposed dependencies and data flow. Define what would need to remain equal, select input edge cases, identify possible schema/feature skew and comparison evidence. Consider why separate code may be justified and which tests would detect drift. Write a scoped RFC-style risk note, then a review summary with explicit unknowns and required reviewers. No model training or external APIs are needed. Acceptance: justified alternatives and verification plan, no fabricated benchmark results or universal claim that duplication is always wrong.

### Exercise E — three read-only public PR reviews (advanced, optional network)

If you have authorized read access, choose three small public Python proposals in projects with clear contribution and licensing rules: one bug fix, one refactor and one test/docs change. Inspect the title, issue context, pinned base/head, changed files and visible checks without executing untrusted code. Write private notes before reading maintainers' discussion; then compare your findings with the actual comments. A merged PR or absence of comments does not prove correctness. Do not publish, comment, contact maintainers, clone or execute unknown code solely for this exercise. If network or suitable access is unavailable, use three local historical diffs (including the guided fixture and previous lesson) and note that comparison with real maintainers is pending. Acceptance: three independently reasoned reviews, correct revision references, uncertainty labels and reflection on misses; no copied review text or private data. The actual upstream submission workflow is deferred to File 07.

## 15. Lesson mini-project — establish a review workflow for a small Python team

**Purpose:** integrate the local practice into a reusable engineering workflow, not create a new permanent curriculum directory. The later module project will use these artifacts to review and defend a larger legacy-code refactor. Work in a temporary repository or authorized private practice environment. A real teammate is preferable; if unavailable, simulate two roles and document that independence has not been established. Suggested time-box: four hours plus optional peer review. Use the guided and independent fixtures as source examples and select one additional small behavior-preserving change from File 04 or your own synthetic project. No public publication or live production changes are required.

### Requirements and architecture of the workflow

- Define an owner/author, reviewer, and specialist escalation path; define which evidence and checks are needed for each kind of change. Do not invent approvals or access rights.
- Document how changes are proposed, how reviewers select the base/head, how findings are recorded and resolved, and how retesting and latest-revision approval are enforced. Decide what qualifies as blocking and how an allowed exception is recorded.
- Define small-change guidance, acknowledgement target and review workload management appropriate for a small team; distinguish reversible preferences from material risks.
- Include safe handling of external dependencies, confidential code, secrets, synthetic test data, AI assistance and review artifacts; require no unauthorized execution or external disclosure.
- Preserve original tests and verify a negative control before acceptance. Include reproducibility (versions, commands, hashes and exit results), risk, compatibility and evidence limitations in the description. Review the test additions as code.

```text
Author evidence -> proposal -> reviewer findings -> corrective commit
       |                                                |
       v                                                v
Independent requirement oracle                  retest + re-review
       |                                                |
       +---------------> decision record <-------------+
```

### Deliverables to create only in the temporary workspace

| Artifact | Required content |
|---|---|
| `CONTRIBUTING.md` review section | Scope, size guidance, responsibilities, labels, acknowledgement targets, required checks and owner escalation, AI/data rules, completion policy. |
| Local PR description template | What/why, issue/requirement, non-goals, hashes, test evidence, compatibility, dependencies, risks, rollout/rollback if applicable, open questions. |
| One-page feedback guide | Examples of blocking, question, optional and praise, how to respond respectfully, evidence-based disagreement and escalation. |
| Review record | At least one full review cycle of a focused change: original diff, findings, author responses, corrective diff, test results and final disposition. |
| Retrospective | What was missed in the first pass, what the tests caught, what the human review caught, time spent and one process improvement. |

**Implementation stages:** (1) draft policy and templates independently; (2) prepare a focused change and self-review; (3) exchange patch with a peer or conduct a role-separated local simulation; (4) record all concerns and retest corrections; (5) review the latest revision and protected tests; (6) decide acceptance or block with rationale; (7) write retrospective and save sanitized evidence. A peer should challenge at least one assumption with a new input that the author did not choose. If no peer is available, leave independent validation pending and do a later closed-book counterexample task with a mentor. No external hosting is required. Build/installation checks only apply if your chosen change actually modifies distribution behavior; do not invent build results. Use existing approved lint/type checks if available and record actual diagnostics rather than adjusting rules just to pass.

### Project acceptance criteria

Requirements and evidence are traceable, including at least one actual failing-to-passing test for a defect or a deliberate negative control for a refactor; no test weakening or unrelated scope changes; actionable findings with evidence and appropriate tone; author response and verified closure for every blocking issue; pending material risks explicitly block simulated approval; review policy includes authorization and latest-revision rules. Demonstrate the complete flow without copying the guided review verbatim. Explain trade-offs: independent reviewers versus cost, small patches versus integration dependencies, automation versus human judgment. If a peer review is unavailable or any mandatory evidence is missing, state which condition remains pending; never turn self-review into a claimed independent sign-off. Archive the local evidence and remove only the disposable workspace when it is safe.

## 16. Assessment and mastery verification

### 16.1 Recall and applied questions

Attempt closed-book first, then consult the lesson. No complete solutions are supplied for these assessment questions.

1. What does a human code review establish, and what does it not establish?
2. Distinguish the responsibilities of an author, reviewer and authorized maintainer.
3. Why is approval not the same as passing CI or authorization to deploy?
4. Explain how a PR differs from a Git commit and a local patch.
5. Draw a history with an advanced base and explain the difference between `git diff BASE HEAD` and `git diff BASE...HEAD`.
6. What is the difference between a test's oracle and the implementation being tested?
7. Why might `count >= 0` and `count > 0` both pass the initial test suite?
8. What evidence distinguishes a confirmed regression from an unverified concern?
9. Why can `git diff -w` hide a meaningful change in Python?
10. How can a refactor change public behavior without changing a public signature?
11. Name four ways a change can weaken tests while retaining a green check.
12. Distinguish severity, priority and requested action; give a case where they differ.
13. Write a finding with a revision, path, evidence, impact and requested verification.
14. When is it appropriate to request a specialist reviewer?
15. Distinguish authentication, authorization and input validation in a review.
16. How would you review a repeated-I/O performance claim without a real database?
17. What additional evidence does a migration require beyond a Git revert?
18. When should the scope of a dependency update include a lockfile or compatibility review?
19. Explain why a review resolution marker can be misleading after a new commit.
20. How should a reviewer respond to a respectful but evidence-backed disagreement?
21. Why is a fixed-seed test insufficient to prove determinism under every environment?
22. What review evidence matters for a model preprocessing change?
23. How would you review an AI-generated statement that “all tests pass”?
24. Why do review comment counts make a poor individual productivity metric?
25. How would you decide whether to approve a change that reveals a serious pre-existing defect?

### 16.2 Practical mastery gate (proposed lesson rubric)

Score each criterion 0 (not demonstrated), 1 (partial, requires guidance), or 2 (independent, reproducible evidence). This is a suggested local rubric until the approved curriculum gate is available. Maximum 20; aim for at least 18 with no mandatory veto. A score does not waive a requirement.

| Criterion | Evidence for full credit |
|---|---|
| Intent and scope | Independently locate acceptance rule and correctly identify behavior change versus refactor. |
| Revision integrity | Pin correct base/head, compare net and incremental diffs, inspect untracked files and latest head. |
| Correctness | Reproduce a normal, boundary and invalid/failure case; explain mechanism. |
| Test quality | Show reviewer-owned test detects flawed behavior, preserve existing tests, report expected failures. |
| Security and dependencies | Trace a synthetic access boundary, review new dependency need and limitations; no unsafe execution. |
| Architecture and trade-offs | Trace caller/dependency effects, justify simplest viable option and compare an alternative. |
| Comment quality | Concrete concern, location, evidence, impact, appropriate label and action. |
| Author response | Address a disagreement with evidence, make focused correction, communicate honestly. |
| Closure | Retest latest revision, mark residual concerns appropriately, defend recommendation. |
| Independence and evidence | Explain every material change without AI; save reproducible versions, commands, results and limitations. |

**Mandatory vetoes:** unresolved material correctness/security issue presented as approved; fabricated test results or independent approval; test deletion/weakening to hide a failure; unsafe external execution/disclosure; inability to defend a material change independently. Remediate and retest rather than lowering the threshold. A learner who has only read the worked example has not passed the gate. Review the independent lab with a mentor or peer if available, and revisit after one or two days with a different small change. Keep formal stage and module completion separate from this lesson's local practice.

### 16.3 Evidence log for your own work

```text
Investigation / PR identifier:
Requirement and non-goals:
Environment (OS, Python, Git, pytest, optional tools):
Base SHA / original head SHA / corrected head SHA:
Commands, inputs, exit codes, actual results:
Finding IDs, severity, priority, requested action, evidence:
Author reply and corrective revision for each finding:
Tests protected / added / changed (why):
Re-review evidence, residual risks, unresolved questions:
Review disposition and scope (simulation or independent reviewer):
AI assistance disclosure (if applicable under policy):
My independent explanation and next remediation:
```

## 17. Key takeaways and curriculum continuation

Code review is a risk-based collaborative assessment of a change, not a popularity contest or a proof by green check marks. Good authors clarify requirements, prepare focused diffs, disclose limitations and supply test evidence. Good reviewers understand the actual contract, test failure paths, examine architecture and effects, communicate concrete concerns and verify corrective revisions. Approval is a decision about evidence and scope, subject to the project's governance. Practice these habits on local changes until you can defend them independently. Do not advance on the basis of reading alone; complete the independent investigation, author response and closure evidence first.

Next topic: `07-contributing-to-open-source-python-projects.md` (same subcategory). It applies review skills within contributor and maintainer governance. Public submission remains outside this lesson's required scope. The module's later AI-verification topics build upon the human-led review and evidence habits established here.
