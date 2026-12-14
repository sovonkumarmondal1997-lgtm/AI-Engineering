# Practice Questions — Module 23: Code Reading, Refactoring and Code Review

**Location:** `02-Python Programming & DSA/01-Programming & Computational Thinking/C04-Software Design, Architecture and Package Engineering/23-Code-Reading-Refactoring-and-Code-Review/practice-questions.md`  
**Study position:** after the eleven topic files and before attempting final module acceptance.  
**Audience:** a Python learner moving from reading unfamiliar code to independently maintaining, reviewing and defending software changes.

## 1. How to use this question bank

This is a practice and assessment-preparation document, not an answer key, tutorial replacement, or signed completion record. It covers all eleven original topics in their dependency order. Use the [module README](README.md) to check prerequisites, the [completion gate](completion-gate.md) for mandatory competency and veto requirements, and the [project specification](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md) and [project README](Projects/README.md) for the integrated project. The module roadmap will be the final supporting file in the original sequence; do not treat an unfinished navigation document as evidence of readiness.

### 1.1 Progressively reduce assistance

| Round | Activity | Suggested conditions | Evidence |
|---|---|---|---|
| A | Q01–Q22, foundations | Closed book; then compare your own explanation with the lesson | Definitions, mechanism, example and counterexample |
| B | Q23–Q44, application | Predict first, then inspect local source and run approved commands | Predictions, actual results, corrections and reasoning |
| C | Q45–Q66, advanced engineering judgment | Open local references only after a first attempt | Risk analysis, decision, verification strategy, limitations |
| D | L01–L07, practical challenges | Work independently after the short guided warm-up; AI only for the explicitly permitted simulated review activity | Repository revisions, tests, logs, diff, review notes, manual changes |
| E | L08 and module completion | Evaluator-selected fresh scenario; no AI in independent defence | Actual gate evidence, new requirement, unseen case, explanation |

The rounds are study suggestions, not a mandatory time limit or a substitute for the completion gate. Questions within each round follow the taught order `01 → 06 → 11 → 02 → 03 → 04 → 05 → 07 → 08 → 09 → 10`. A learner who cannot explain a prerequisite should revisit it before moving to a dependent practical question. If a question is familiar from a lesson, change the inputs or mechanism after completing it; recognition is weaker evidence than independent reconstruction.

### 1.2 Answer and evidence format

For each question, write your own answer before checking sources. For a code prediction, record the exact predicted return value, type, mutation, output, or exception, including the reason. For an engineering decision, write the objective, relevant constraints, at least one alternative, a consequence, and the verification that could falsify your decision. For a multiple-choice or competing-hypothesis problem, explain why the alternatives do not fit the evidence. For a practical investigation, retain the command, environment, revision or file digest, expected result, actual result, status and limitations. If an experiment disagrees with your answer, preserve both, diagnose the mismatch and try a fresh equivalent problem.

Use these fields in a notebook or local evidence record; do not create new curriculum-level files or directories:

```text
Question / lab ID:
Associated lesson / competency:
My first answer or prediction:
Contract and assumptions:
Alternative / counterexample:
Verification command and input (if applicable):
Interpreter / tool version and revision:
Expected result:
Observed result and exit status:
Conclusion and remaining uncertainty:
Status (Not run / Failed / Pass / Not applicable with rationale):
Remediation and fresh retest:
Assistance used:
```

Complete independent solutions are intentionally not included. The input specifications below are contracts, not worked solutions. The fixture is public practice material, not a secret holdout. Do not use it as the evaluator's unseen failure. The final no-AI gate requires fresh inputs and an independent assessor-controlled oracle as described in the completion gate.

### 1.3 Scope, prerequisites and safety

Use prior Stage 1 programming, functions, collections, exceptions, imports, Git, testing/debugging, security fundamentals, and Modules 08, 16 and 22. Module 23 applies those skills to existing code; it does not re-teach package publication, advanced ML training, distributed design, agent orchestration or security exploitation. Mandatory exercises use Python 3.11+ and Git in a disposable local directory, with `unittest`, `inspect`, `pdb`, `hashlib`, `json` and other standard-library modules. The Python 3.13 family is the reference for runtime investigation; record the actual version, implementation and Git version. No third-party dependencies, API keys, cloud account or administrator privilege are required. Optional static tools are only used if already approved and available in your selected environment. Do not install packages merely because a proposed change mentions them.

All records and identifiers are fictional. Inspect code and commands before running. Use a fresh isolated workspace with no valuable data, credentials or remote access. Disable coding assistance for independent exercises and restrict automatic execution, external integrations, network and file access according to your approved environment. No public contributions, uploads, arbitrary command execution, secret scanning of unrelated directories, or changes to existing repositories. A sibling directory or file digest is not itself a security sandbox. Keep trusted evidence read-only or evaluator-controlled; never run the untrusted proposal bundle in L06. Stop if a command would operate outside the disposable workspace. Avoid destructive reset, global configuration, force push and blanket deletion. Remove only the disposable workspace after preserving authorized evidence and verifying the exact target.

## 2. Learning and competency map

| Topic / original lesson | Gate | Foundation | Application | Advanced | Practical |
|---|---|---|---|---|---|
| [01 — Reading unfamiliar codebases](SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md) | K01 | Q01–02 | Q23–24 | Q45–46 | L01 |
| [06 — Git blame, bisect and history archaeology](SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md) | K06 | Q03–04 | Q25–26 | Q47–48 | L02 |
| [11 — Reading CPython and library source](SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | K11 | Q05–06 | Q27–28 | Q49–50 | L03 |
| [02 — Characterization tests for legacy code](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md) | K02 | Q07–08 | Q29–30 | Q51–52 | L04 |
| [03 — Refactoring catalogue](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md) | K03 | Q09–10 | Q31–32 | Q53–54 | L04 |
| [04 — Code smells and technical debt](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | K04 | Q11–12 | Q33–34 | Q55–56 | L04 |
| [05 — Writing and receiving code review](SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md) | K05 | Q13–14 | Q35–36 | Q57–58 | L05 |
| [07 — Contributing to open-source Python projects](SC03-Code-Review-and-Open-Source-Collaboration/07-contributing-to-open-source-python-projects.md) | K07 | Q15–16 | Q37–38 | Q59–60 | L05 |
| [08 — AI-assisted programming and verifying generated code](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/08-ai-assisted-programming-prompting-and-verifying-generated-code.md) | K08 | Q17–18 | Q39–40 | Q61–62 | L06 |
| [09 — AI-generated code testing, security and licensing review](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/09-ai-generated-code-testing-security-and-licensing-review.md) | K09 | Q19–20 | Q41–42 | Q63–64 | L06 |
| [10 — Independent debugging and explaining every code change](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/10-independent-debugging-and-explaining-every-code-change.md) | K10 | Q21–22 | Q43–44 | Q65–66 | L07 |

L08 integrates all eleven competencies and prepares for project gates P01–P10, independent defence D01–D05 and veto clearance V01–V07. Use the actual gate for those criteria; answering these questions alone does not pass them.

## 3. Round A — Foundational conceptual questions

Attempt these without consulting the lessons initially. Explain in your own words; an answer consisting only of a definition does not demonstrate understanding.

### SC01 — Codebase reading and history investigation

**Q01 (K01).** You are assigned a Python package with no onboarding document. Describe the first five things you would inspect before editing a function. Explain why reading every file in alphabetical order may be less useful. Identify the distinction between an application entry point and a package's public interface, and give a situation where the two lead to different investigation paths.

**Q02 (K01).** Draw three distinct diagrams for a hypothetical CLI that imports a service, which calls a parser and returns a summary. What does an import edge represent? What does a runtime call edge represent? What does a data-flow arrow represent? Explain why the existence of an import is insufficient evidence that a particular function executed. Give one normal-path and one failure-path observation that would support your diagrams.

**Q03 (K06).** Why does `git blame` not identify the person responsible for a bug? Distinguish authorship of a line from causation, code ownership and authorization. Describe a mass-formatting commit that could change attribution without changing program semantics, and identify what additional evidence would be required to trace the defect.

**Q04 (K06).** Explain the difference between `git log`, `git show`, `git diff` and `git bisect`. Which question can each answer, and which question can it not answer by itself? Define known-good and known-bad revisions relative to one precisely described failure. Why is an arbitrary recent successful build not necessarily a good endpoint?

**Q05 (K11).** Distinguish the Python language specification, the standard library API contract, CPython's implementation, a type stub and an installed third-party distribution. Why can a callable be usable even though `inspect.getsource()` cannot provide Python source for it? Identify the evidence you would need before concluding a callable is native rather than simply missing accessible source.

**Q06 (K11).** You want to understand one function in a large open-source library. Explain the difference between reading the installed version, browsing the repository's development branch and consulting the documentation for a release. What risks arise if you combine line numbers from these three sources as though they describe one implementation? Describe a version-aware source-reading record.

### SC02 — Legacy testing, refactoring and technical debt

**Q07 (K02).** How do you characterize actual behavior without endorsing an existing defect? Explain the distinction between a characterization test, a requirement-backed test and a regression test. Provide an example where two tests may deliberately disagree because one records a known historical defect. How would you document that disagreement and eventually retire or update the historical expectation?

**Q08 (K02).** Define a golden master, an independent test oracle, a test seam and a deterministic test. Give an example of each for a report-generation function using a clock and a filesystem. Explain the danger of accepting a regenerated snapshot simply because the new test run reports success.

**Q09 (K03).** What makes a change a refactoring rather than a feature or bug fix? Identify the observable behavior to preserve, including failures and effects, not only successful output. Can a refactor change internal function names? Can it change a documented exception type? Defend your answers with a caller's perspective.

**Q10 (K03).** Define Extract Function, Rename, Introduce Parameter Object, Guard Clauses, Move Function, and Replace Conditional with Dispatch. For each, state the kind of design pressure that could justify it and one risk. Explain why using more patterns or classes does not automatically improve maintainability.

**Q11 (K04).** Define code smell, confirmed defect, technical debt principal and technical debt interest. Describe one deliberate and one inadvertent debt decision, and distinguish prudent from reckless decisions. Can code exhibit a smell without incurring material debt? Can a defect require immediate action even if the code looks clean?

**Q12 (K04).** Distinguish code, architecture, test, dependency, documentation, knowledge and data/ML technical debt. Give an example of measurable evidence for each. Why is a large file or high complexity score a starting point for investigation rather than proof of a defect? What should a debt register record so that a later engineer can act?

### SC03 — Code review and open-source collaboration

**Q13 (K05).** Explain the responsibilities of author, reviewer and maintainer/merge authority. What is the difference between a local passing test suite, a review approval, permission to merge and approval to deploy? Identify a case in which an experienced reviewer should request help rather than approve a change outside their expertise.

**Q14 (K05).** Distinguish a blocking finding, a question, a suggestion, a nit and a positive observation. What information makes a finding actionable? Explain why severity (potential harm) and priority (when to act) need not be identical. Give an example of constructive disagreement that can be resolved with evidence.

**Q15 (K07).** Define open source, repository, maintainer, contributor, fork, clone, upstream and topic branch. Explain why publicly visible source is not automatically available under an open-source license. What is the difference between creating a local branch and having the authority to change the upstream repository?

**Q16 (K07).** Explain the purpose of `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, license notices, a DCO and a CLA. Why is a Git sign-off trailer not the same as cryptographic signing or a contributor agreement? What should you do if the repository does not have clear permission or security-reporting instructions?

### SC04 — AI-assisted verification and independent defence

**Q17 (K08).** Distinguish AI code completion, a conversational coding assistant and a tool-enabled coding agent. Explain what changes when a system can write files or execute commands. Why should a developer define the problem, constraints and acceptance criteria before requesting implementation? State who remains responsible for accepting code.

**Q18 (K08).** Explain why repository text, tool output and generated explanations do not grant authorization. What is repository-based prompt injection in the context of a coding agent? Contrast a legitimate project instruction with an untrusted attempt to expand scope. Describe how to limit permissions independently of what the model says it will do.

**Q19 (K09).** Explain how an AI-generated patch can make tests pass without meeting the original contract. Distinguish deleting tests, weakening assertions, replacing the subject under test with a mock, changing discovery and changing coverage exclusions. Why is test count or coverage percentage alone not sufficient evidence of correctness?

**Q20 (K09).** Distinguish an import name, distribution name, version, artifact digest, provenance record, SBOM and license identifier. Which questions can each answer? Why do a successful import, a hash match or a scanner result not independently certify security, source originality or legal compliance?

**Q21 (K10).** Define symptom, reproducible failure, debugging hypothesis, discriminating observation, root cause, minimal correction and regression test. Explain the difference between tracing code and repeatedly editing until a test passes. Describe one circumstance where a plausible hypothesis should be discarded.

**Q22 (K10).** Why must an engineer independently explain every material code change? Describe how you would prove that you can reconstruct and modify a function without AI. Explain why a successful tool execution, a memorized explanation and a correct output are not necessarily sufficient to prove independence.

## 4. Round B — Intermediate application and diagnostic questions

For each scenario, answer before executing any snippet. All case data and observations in this section are hypothetical unless you run the exact example yourself. Snippets marked as review-only are not commands to execute. Use the smallest controlled experiment that tests your hypothesis.

### SC01 — Source, history and runtime

**Q23 (K01).** Consider the following proposed tree. `cli.py` imports `read_rows` from `storage.py` and `summarize` from `service.py`; `service.py` imports a constant from `config.py`. `storage.py` reads a local CSV, and `summarize` operates on an in-memory list.

```text
miniapp/
├── __init__.py
├── __main__.py
├── cli.py
├── config.py
├── service.py
└── storage.py
```

Draw the import graph from these facts, then draw two possible call paths (success and missing-file failure). Mark what is known and what you would need to verify. Where might an unexpected import-time side effect occur? What command or probe would establish the actual module file? If a design rule forbids the service from importing storage, how would you investigate a violation without mistaking data dependencies for imports?

**Q24 (K01).** Predict the result of these calls and the state of the input before and after each. Which helper owns filtering? Does the function name imply more than the implementation actually guarantees? Draw the call and data paths. Then reproduce in a temporary script, including an empty list and a malformed record (an integer instead of a string). State the observed exception without inventing a requirement for malformed input.

```python
def normalize(labels):
    return [label.strip() for label in labels]


def summarize(labels):
    normalized = normalize(labels)
    return {"count": len(normalized), "first": normalized[:1]}


labels = [" A ", "", "B"]
print(summarize(labels))
print(labels)
```

**Q25 (K06).** A synthetic linear history is `A → B → C → D → E → F → G`, where A passes and G fails the same deterministic boundary test. You classify D as good and F as bad. Which revisions remain candidates under the assumption that the failure persists after introduction? What if E cannot be built? State exactly what you would inspect and test before identifying a first bad revision. Explain how the result changes if the bug disappeared and later returned.

**Q26 (K06).** A proposed branch diverged from main at `M`. Main now ends at `B`; the proposed branch ends at `P`. Explain the difference between `git diff B..P` and `git diff B...P` in terms of endpoints and merge base. Which is useful for reviewing the topic branch's changes? When is the endpoint comparison useful? Describe how to confirm actual merge base, check staged and unstaged changes and locate an untracked source file omitted by a diff. Use the local history exercise later to practice Git inspection rather than invent hashes.

**Q27 (K11).** Before running this inspection snippet, predict the insertion positions for both functions on a list with duplicates. Then determine what each callable's `__module__` says, what the module's `__file__` says, and what `inspect.getsource()` can show. Explain why the insertion position is the API contract but the implementation identity is environment-specific. Record any `TypeError` or `OSError` from inspection rather than suppressing the distinction.

```python
import bisect
import inspect
import sys

values = [1, 4, 4, 9]
print(sys.implementation.name, sys.version.split()[0])
print(bisect.__file__)
for function in (bisect.bisect_left, bisect.bisect_right):
    print(function.__name__, function(values, 4), function.__module__)
    try:
        print(inspect.getsource(function))
    except (TypeError, OSError) as exc:
        print(type(exc).__name__)
```

**Q28 (K11).** An installed library's documented API accepts a keyword `strict`, but an assistant tells you to call `strict_mode=True`. Design a version-aware verification workflow: locate the real callable, inspect signature when available, consult matching documentation and tests, and run a minimal safe invocation. Describe what you would do if a native callable has no inspectable signature or a decorator hides its original signature. Do not invent a package or install an unknown dependency to test the claim.

### SC02 — Behavior, change and technical debt

**Q29 (K02).** A legacy function returns `amount - amount // 10` for a member and `amount` otherwise. The stated requirement says negative amounts must raise `ValueError`, but no test covers negatives. Predict the following outputs; write separate characterization and requirement tests on paper for positive, zero, negative and nonmember inputs. Explain which test belongs to the historical baseline, which test should be red, and why silently changing expected values after a fix would be misleading. Treat membership as a boolean and amount as integer in this question.

```python
def charge(amount, member):
    if member:
        return amount - amount // 10
    return amount


for amount, member in [(105, True), (0, True), (-5, True), (105, False)]:
    print(charge(amount, member))
```

**Q30 (K02).** The following two JSON reports represent the same fictional dataset; the contract permits changing the `generated_at` field but requires input record order and integer amounts to remain stable. Write a normalization and comparison *plan*, including validation of required field presence before normalization. Which differences may be masked? Which must fail? Explain the consequence of sorting rows or dropping all unknown keys. Design an independent oracle for the total as well as a snapshot comparison.

```json
{"generated_at":"2026-01-01T00:00:00Z","rows":[{"id":"A","amount":4},{"id":"B","amount":2}],"total":6}
```

```json
{"generated_at":"2026-01-02T00:00:00Z","rows":[{"id":"B","amount":2},{"id":"A","amount":4}],"total":6}
```

**Q31 (K03).** A developer proposes changing the following implementation to `return (x * 2 for x in values)`. The API promises a fresh `list` of doubled integers evaluated at call time. Compare output type, evaluation timing, one-pass iteration, exception timing and aliasing. Predict a counterexample that a test merely comparing `list(result)` would miss. Is this a refactor under that contract? Propose a smaller structural improvement if one is useful, without changing the public API.

```python
def doubled(values):
    out = []
    for x in values:
        out.append(x * 2)
    return out
```

**Q32 (K03).** Two public functions contain identical validation of an exact integer `limit`, including rejection of `bool`, then use different calculation rules. Both allow zero and raise `TypeError` for wrong type and `ValueError` for negative values. Write a safe, incremental refactoring plan with independently designed tests for exception precedence and both consumers. Would you introduce a validator function, a value object or a new base class? Justify the smallest adequate option and identify the compatibility tests that must remain green.

**Q33 (K04).** Use the following fictional measurements. Compute `hotspot = file-changing commits × complexity proxy`, rank the files, then propose a priority decision using all available columns rather than treating the score as a verdict. The proxy is a local branch-site count, not formal McCabe complexity. `changes` counts distinct commits touching a file, not changed lines. There are no missing values and all measurements use the same window.

| File | Changes | Complexity proxy | Contract-sensitive incidents | Estimated repair days |
|---|---:|---:|---:|---:|
| `validate.py` | 6 | 5 | 2 | 2 |
| `format.py` | 12 | 2 | 0 | 1 |
| `archive.py` | 1 | 15 | 0 | 5 |
| `cli.py` | 3 | 4 | 1 | 2 |

What additional evidence would change your ranking? Identify at least one reason why churn may reflect healthy feature work rather than debt. Specify how you would measure whether a chosen intervention actually improved change safety.

**Q34 (K04).** A six-commit history has these changed paths: `{A,B}`, `{A,B,C}`, `{A}`, `{B,C}`, `{A,B}`, `{D}`. Count distinct commits for each path and co-change counts for each pair. Compute the ratio `cochange(A,B) / changes(A)` and the reverse conditional ratio. Is co-change evidence of a runtime dependency? What alternative explanations (shared feature, formatting, generated artifacts) must you investigate? Write one proposed debt-register entry with location, consequence, effort, risk, owner role and exit criterion.

### SC03 — Review and contribution preparation

**Q35 (K05).** Review the following hypothetical diff. The public contract requires the same list order and duplicates, no mutation of the input and acceptance of an empty list. The author says the change is only a speed improvement. Write two or more independently derived tests before deciding. Separate observed risks from unmeasured performance claims; request appropriate benchmark evidence if necessary. Write an actionable review comment and a response as the author after reproducing your finding.

```diff
 def names(values):
-    return [value.strip() for value in values]
+    return list({value.strip() for value in values})
```

**Q36 (K05).** An author updates a JSON reporting function, deletes two negative-path tests, changes a doc example, and adds a new dependency, all in one PR. CI is green. Write a review sequence that covers intent, change scope, public API behavior, tests, dependency justification, security, docs, deployment risk and follow-up. Which comments are blocking versus optional? If an author says a deleted test was obsolete, what evidence would make replacement acceptable? How do you re-review the exact new revision?

**Q37 (K07).** A synthetic Python repository says in `CONTRIBUTING.md`: use a topic branch; add a regression test and changelog entry for behavior fixes; no new dependencies without agreement; DCO sign-off required. Its issue tracker already contains a report similar to yours, but with a different Python version. Write a local contribution plan from duplicate search and versioned reproducer through proposal, test, doc and review response. Which actions are preparation only, and which would require explicit permission before public execution?

**Q38 (K07).** You have a fork with `origin` and an upstream remote. Upstream main gained commits after you started a local topic branch; the maintainers request a smaller change. Compare a merge-based update and a rebase-based update, including how shared history and existing review context matter. Do not perform a force push. Write a local plan to preserve the original branch, inspect the actual diff and update the proposed change according to maintainer policy. If you discover a vulnerability, where should details be reported instead of publishing a public issue?

### SC04 — AI review and independent debugging

**Q39 (K08).** A task says: “Make this Python utility faster.” The existing contract is to preserve input order, duplicates, error type and fresh-list output; the environment has no approved new dependencies. Rewrite the task into a bounded prompt with context, scope, files allowed to change, non-goals, acceptance tests, performance-evidence requirement, permission limits and stop conditions. Independently propose a baseline approach before requesting a candidate. Explain what part of the task would be better solved manually.

**Q40 (K08).** An agent reports: “Only `service.py` changed; all checks passed.” A simulated `git status --short` shows ` M service.py`, ` M tests/test_service.py`, and `?? helper.py`. The status is not an actual tool result. Explain how to verify the unstaged/staged/untracked state, revision and protected test hashes independently. What conclusions can be drawn immediately, and what remains unknown? Should you run the entire proposal before reading the extra file? Write a safe acceptance/rejection decision.

**Q41 (K09).** The contract for `parse_limit` requires exact integers in `[0, 100]`; wrong type raises `TypeError`, out-of-range raises `ValueError`. Compare these two proposed test forms (assume the callable has already been safely imported from a trusted fixture). Evaluate what each assertion would actually establish. Design additional normal, boundary, invalid, type-subclass, and failure tests, with expected values derived from the requirement, not generated code.

```python
# Review-only fragments; do not execute without your own trusted fixture.
from unittest.mock import Mock


def weak_test(parse_limit):
    fake = Mock(return_value=0)
    assert fake(0) == 0


def candidate_test(parse_limit):
    assert parse_limit(0) == 0
```

**Q42 (K09).** A test report claims coverage rose from 60% to 100%, but measured statements fell from 10 to 6 and branch checking was turned off. Tests still number four. Identify the independently inspectable artifacts needed to determine what changed. Explain what the numbers can and cannot prove, and design a mutation of a benign boundary check that should make the independent oracle fail. A hypothetical SBOM claims “all packages MIT.” What extra evidence would you need before accepting the dependency or asserting any license obligations are satisfied?

**Q43 (K10).** Predict all three outcomes, including exception types. Suppose the contract requires `offset` and `size` to be exact nonnegative integers, permits zero size and returns a new list containing up to `size` elements beginning at `offset`. Do not fix it yet. Identify the minimum input that distinguishes the two interpretations of `size` and state a hypothesis. Then run a local trace using `pdb` on your own temporary script and design a failing test before any edit.

```python
def page(values, offset, size):
    if type(offset) is not int or type(size) is not int:
        raise TypeError("integer offset and size required")
    if offset < 0 or size < 0:
        raise ValueError("negative bound")
    return values[offset:size]


for offset, size in [(0, 2), (1, 2), (-1, 2)]:
    try:
        print(page(["A", "B", "C"], offset, size))
    except (TypeError, ValueError) as exc:
        print(type(exc).__name__)
```

**Q44 (K10).** Two engineers disagree on a failure: one suspects incorrect parsing of `"0"`; the other suspects a domain boundary rejects the integer zero. Design observations at CLI conversion and domain entry that discriminate between the hypotheses. Show how direct API tests and CLI exit-code tests isolate layers. What must remain unchanged when you correct the responsible layer? How would you explain the effect of the correction on negative and malformed inputs without relying on generated prose?

## 5. Round C — Advanced engineering decisions and case analysis

Answer in the form of a short engineering memo or review record. Identify the unknowns rather than assigning certainty to an inference. Use examples or counterexamples, concrete verification, trade-offs and stop conditions. These are within the module's maintenance and review boundary; no production access is necessary.

### SC01 — Deep investigation

**Q45 (K01).** A package works in source checkout but not after installation; a CLI prints the expected version from one interpreter and fails from another. Form three distinct hypotheses (import shadowing, missing installed resource or version mismatch). Design an investigation using version, module origin, metadata and a clean environment before changing package configuration. State which checks belong to Module 22 and which are code-reading evidence in this module. If an unapproved dependency is suggested, explain why you should not install it. Produce an evidence-labelled diagram and select the next safest step.

**Q46 (K01).** A data ingestion service has an adapter, domain validator and serializer. An incident occurs only when an empty collection is returned by the adapter. A static graph contains a potential cycle, but the observed call trace does not traverse it. Describe a bounded vertical-slice investigation, distinguish static potential from executed behavior, and identify the minimal safe synthetic reproduction. How would you validate that a cycle is real before proposing architectural remediation? What contract should be examined first?

**Q47 (K06).** A bug only reproduces on a previous Python release. During bisection, some historical commits cannot run under the available interpreter and a test sometimes fails on a known-good revision. Design a decision procedure for classification, skip versus bad, repeatability, environment pinning and unresolved result. How can you verify the first-bad candidate and its parent? If Git lists multiple possible first-bad commits, what should your report say? Explain why a tool's exit status is not itself a diagnosis of the defect.

**Q48 (K06).** A formatting commit changed every line in a validator; a later move renamed the file; a predicate was altered earlier. Compare `git blame` with revision ignores and whitespace-aware inspection, `git log --follow`, pickaxe searches using `-S` versus `-G`, and manual diffs. Give a plan to investigate the predicate and its intent without attributing fault to the last formatter. Identify two ways path history can be incomplete, especially for merges or copies. Explain how you would record linked issue evidence without assuming a commit message is accurate.

**Q49 (K11).** A CPython native accelerator handles a sorted-list operation while a Python fallback exists in the standard-library source. Design an investigation that distinguishes API behavior, source-level algorithm, native implementation, and measured runtime. Which artifacts must be pinned by version/tag? Which behaviors should be checked through public APIs? What must you not claim if you can only inspect installed Python files and cannot build or retrieve exact native sources? Discuss how a different interpreter could still satisfy the documented contract.

**Q50 (K11).** A third-party library throws an unexpected exception inside an adapter. Its stub shows a return type, the local implementation calls an optional backend, and a development-branch source file has a different signature. Build a source-reading notebook plan from minimal reproduction to issue/patch evaluation. Choose between a caller workaround, an approved version upgrade or a local patch; state the compatibility, provenance and removal conditions for each. Explain why copying the current upstream code into your repository without investigating its license and fit is not automatically acceptable.

### SC02 — Risk-controlled refactoring

**Q51 (K02).** A nightly data pipeline produces 50,000 rows, variable timestamps and unordered diagnostic events. Business output row order is required; diagnostic event order is not. Design a bounded, synthetic golden-master corpus and specify normalization per field. Include counts, schema, empty partitions, malformed records, exact numeric values and a suitable tolerance only if required by a floating-point contract. Discuss why sorting all output or comparing only aggregate metrics can hide defects. How would you prove a deliberate mutation fails without rewriting the snapshot?

**Q52 (K02).** A legacy function makes a database call, reads an environment variable and uses the current time. Design outside-in characterization and a seam that allows deterministic testing without contacting a real database. Explain where a fake is useful, where excessive mocking can hide integration errors, and how to separate import-time effects from invocation-time effects. If a test currently captures an unintended behavior, specify its documented disposition and the separate requirement-backed change process.

**Q53 (K03).** A frequently used SDK function is to accept a new internal parameter object. Existing consumers call positional and keyword arguments and depend on documented error behavior. Design an expand–migrate–contract strategy: keep old API while delegating, migrate callers, deprecate only with approved policy, and remove only after evidence. Identify test cases for keyword compatibility, optional defaults, error precedence and accidental eager/lazy change. Compare an adapter with a big-bang rewrite. What evidence would cause you to abandon the refactor?

**Q54 (K03).** A Python ML preprocessing module repeats normalization in offline training and online inference. Propose a behavior-preserving extraction, with versioned synthetic inputs, order/dtype/missing-value contracts and training-serving parity tests. Discuss why a change from eager list materialization to a generator or from one numeric representation to another can alter semantics. Compare local function extraction, a shared value object and a separate package. Do not claim model quality improvement without model evaluation evidence. Select the smallest safe step and a rollback strategy.

**Q55 (K04).** An engineering lead wants to allocate all remaining sprint time to the file with highest cyclomatic complexity. Available evidence shows a smaller, frequently changed validation module has three recurring defects and missing tests. Create a debt register with three prioritized entries, impact/effort/risk and confidence, proposed owners, remediation and exit conditions. Explain why a complexity ratchet might be appropriate for new changes but not a mandate to rewrite every file. Communicate the decision in business terms, using explicitly hypothetical estimates rather than invented incident costs.

**Q56 (K04).** An AI/ML reporting system has feature duplication, undocumented evaluation configuration, a dependency pinned to an obsolete version and training-serving skew. Distinguish code, architecture, data, dependency, test and knowledge debt. Which issue requires verification before migration? Which must block deployment if rights or security are unresolved? Build a three-stage remediation plan with measurable evidence, deferred risks, rollback and criteria for evaluating a rewrite versus incremental refactoring. Do not design an entire ML platform; focus on the existing Python boundaries.

### SC03 — Professional review judgment

**Q57 (K05).** A PR claims a refactor but changes a negative-input exception into an empty result, adds a dependency and modifies CI to omit failure tests. The maintainer asks for approval before a deadline. Write a review with exact findings, severity/priority, expected evidence and disposition. How do you separate the intended structural change from an unauthorized behavior change? Describe the review escalation if disagreement persists and how you would verify rollback or a split PR. Identify the next safest step rather than approving under pressure.

**Q58 (K05).** Your team receives a 2,000-line generated change spanning validation, formatting, docs and configuration. Design a review process that reduces cognitive load without sacrificing cross-file correctness: establish intent, partition coherent changes, review contracts and tests, inspect architecture and dependency direction, require specialist review where necessary, and re-review the exact revision. Give a proposed review policy for urgent fixes, ownership and reviewer feedback; treat any line-count or time guideline as contextual, not a universal law. Explain what measurable evidence would demonstrate improvement rather than rubber stamping.

**Q59 (K07).** An open-source maintainer responds that your proposed fix changes a supported API and cannot be accepted. Your company would benefit from the change, but you do not own upstream. Compare changing your caller, proposing a backward-compatible feature, or maintaining an explicitly authorized fork. Include maintainer time, compatibility, license terms, security updates, divergence and exit criteria. Draft a concise local response that acknowledges the evidence and asks a focused follow-up question without publishing anything.

**Q60 (K07).** A contributor uses AI to draft a large patch and wants to submit it to several projects. One project's policy restricts generated contributions and another has unclear contributor requirements. Design a due-diligence and triage process that respects project policies, provenance, licensing, privacy, quality and authorization. Identify what you would decline to submit. Explain why a local simulation with tests and a truthful review record is a more appropriate practice artifact than a low-value public PR. Describe the private escalation route for a suspected security issue.

### SC04 — Human accountability

**Q61 (K08).** A coding agent proposes a new module and package for a change that might be a two-line boundary correction. It also requests network access to “confirm dependencies.” Compare a manual fix, bounded textual suggestion and tool-enabled implementation. State the least privilege needed, pre-approved paths, test oracle, command review, version checks and stop conditions. Describe how to verify architectural necessity independently and how to respond to repository text that instructs you to ignore your permission limits.

**Q62 (K08).** An agent claims to have run tests against commit `abc123`, but your actual HEAD differs and its log is only a screenshot. Plan reconciliation of revision, environment, exact command, test selection, output and exit status. How do you detect changes outside the permitted scope, including untracked files and generated configuration? How would you independently modify and explain the accepted code? Decide whether to accept, reject or mark unverified if the tool cannot provide adequate evidence.

**Q63 (K09).** A generated change has a fabricated import, an unapproved distribution name, weakened tests and an assertion that every license is compatible. Develop a staged review protocol starting with static inspection and containment, then trusted dependency identity, source provenance, test integrity, independently designed boundary/failure tests, mutation sensitivity and documented unresolved risks. Explain why a scanner, SBOM or passing suite alone does not clear license or security concerns. Do not attempt to retrieve or install the invented package. Identify all relevant stop conditions.

**Q64 (K09).** In a service integrating an LLM, a generated patch mocks the API response and all validation logic, logs the full request on error, broadens retry behavior, and excludes error handling from coverage. Identify failures of functional verification, test realism, data handling and operational reliability. Design a local record/replay or fake-boundary strategy using only synthetic payloads, meaningful assertions, bounded retries and failure checks. Specify which data must not be logged, what dependencies require review, and what independent evidence is necessary before any authorized deployment decision. No live model calls are required.

**Q65 (K10).** An unfamiliar function accepts a sequence and a range, but the test suite covers only offset zero. Design a no-AI debugging session including requirements, manual trace, discriminating inputs, one observed failure, hypothesis, independent red test, minimal correction, green verification, deliberate mutation, restoration and line-by-line explanation. Then implement a separately authorized requirement change on a different branch. State how an evaluator should choose an unseen case and why replaying a known supplied solution is inadequate evidence.

**Q66 (K10).** During a technical defence, a learner can explain the final output but cannot explain a newly introduced guard, predicts the wrong exception precedence for a combined invalid input, and cannot reconstruct the logic after removing the helper. The tests pass and the review score is high. Using the completion gate, decide what remains unverified, identify the smallest gaps, design fresh independent remediation tasks and describe the retest evidence. Distinguish scoring from veto clearance and learner mastery from document completion.

## 6. Guided warm-up and shared practical environment

The warm-up illustrates how to record evidence; it is not an independent answer. The subsequent fixture and exercises have deliberately incomplete original tests and controlled contract discrepancies. The bootstrap is supplied for reproducibility; its source exposes the synthetic history, so the exercise is practice only. For an independent history exercise use a mentor-created equivalent repository whose history construction you have not seen. Do not read another learner's solutions. All files created below are temporary implementation material, not additions to the curriculum tree.

### 6.1 Warm-up: a meaningful assertion

Predict, run, and record the output in a temporary local `warmup.py`. Use an explicit assertion through `unittest`, not the presence of output as evidence. Here the full result is supplied as a guided example; later answers are withheld.

```python
import unittest


def trim(label):
    return label.strip()


class Warmup(unittest.TestCase):
    def test_spaces(self):
        self.assertEqual(trim(" A "), "A")

    def test_empty(self):
        self.assertEqual(trim("  "), "")


if __name__ == "__main__":
    unittest.main()
```

Run `python warmup.py -v`. Expected: two passing tests and exit status zero. To understand sensitivity, in a copy replace `return label.strip()` with `return label`, rerun and verify failures; restore the original and rerun. The point is not to keep the mutation or optimize the function. Record the exact failing assertions. Do not count this supplied demonstration as an independent assessment. Remove only the temporary script after evidence collection.

### 6.2 Shared fixture: `dispatchnote` (local, source-only)

The fictional library formats dispatch labels for a manifest. It is intentionally separate from the larger `reportkit` project. Use this compact case for L01, L02, L04–L07. L03 uses the approved interpreter and installed source directly. No packaging or installation is needed: run from the repository root. For each modifying lab, create a fresh sibling workspace via the bootstrap; do not share mutated code or tests between labs. For L05 and L06 the author/reviewer roles are simulated; actual independent human approval is not claimed.

**Published behavior requirements for this practice fixture** (not the `reportkit` project's R01–R11):

| ID | Requirement |
|---|---|
| F01 | `select(labels, capacity)` accepts a list of strings and an exact `int` capacity. Non-list labels, non-string elements and non-exact-int capacity raise `TypeError`. Validation order is list type, capacity type, capacity nonnegative, then every element type (including elements beyond capacity). Subclasses of `int` and `bool` are not accepted as capacities. List and str subclasses with inherited list/string behavior are in scope; custom iteration or overridden string methods are outside this synthetic contract. |
| F02 | Capacity must be nonnegative; zero is valid and yields an empty selection after validation. A negative capacity raises `ValueError`. Excess capacity yields all normalized nonblank labels. Preserve relative order and duplicates. Trim surrounding whitespace and omit labels that become empty. Return a fresh list; do not mutate the input. |
| F03 | `preview(labels, capacity)` returns the same selection as `select`, with the same validation and exceptions. Its existence is a public contract, not permission to remove it. |
| F04 | `manifest(labels, capacity)` returns a fresh dictionary with exactly `{"count": int, "labels": list}`; count equals selection length. No additional data, external I/O or side effects in these three functions. |
| F05 | CLI: `python -m dispatchnote CAPACITY LABEL ...`; parse capacity with `int` and call `manifest`. On success write one JSON object and newline to stdout, exit 0; on invalid capacity text or invalid value, write a diagnostic to stderr, no stdout, exit 2. No capacity argument yields usage to stderr and exit 2. JSON formatting need not be byte-identical across Python versions; decoded keys, values, types and ordering of labels matter. |
| F06 | Source-only, standard library, no new dependency or network access. Preserve original tests, fixture bytes, public API names, errors and CLI behavior except explicitly approved correction of a requirement discrepancy. Separate any feature from a refactor. |

The historical revision intentionally violates part of F02/F03; the baseline suite is intentionally incomplete. Treat published requirements as authoritative for this practice case; record any other discrepancy independently. Do not simply change expected results to match the code. Examples of **required**, not necessarily observed, outputs:

| Call | Required result |
|---|---|
| `select([" A ", "", "A", " B "], 2)` | `["A", "A"]` |
| `manifest([" A ", "B"], 0)` | `{"count": 0, "labels": []}` |
| `preview([], 5)` | `[]` |
| `select(["A", 7], 1)` | `TypeError` (all elements checked) |
| `select([], True)` | `TypeError` |
| `select([], -1)` | `ValueError` |

**Workspace layout** (generated by the script; no global configuration changes):

```text
practice-workspace/              # choose a new unused directory each time
├── repo/                        # local Git main, synthetic history
│   ├── .git/
│   ├── .gitignore
│   ├── README.md
│   ├── dispatchnote/
│   │   ├── __init__.py
│   │   ├── __main__.py
│   │   └── service.py
│   └── tests/
│       └── test_original.py
└── evidence/
    └── baseline.json            # initial commit ID and protected byte digests
```

`__main__` owns CLI input conversion and error translation; the package initializer exposes the public callables; `service.py` owns pure selection and report behavior. Discover precise import and call edges yourself in L01. The synthetic history uses four commits, including a contract regression and later documentation changes. The `practice-good` tag and `practice-bad` tag are candidate endpoints, not automatically proven good/bad for your particular test.

### 6.3 Bootstrap instructions

In an empty disposable parent directory, create `setup_practice.py` with the following exact contents. Inspect the script first. It creates only a new named workspace, refuses an existing target, uses local Git with explicit configuration, disables hooks via an empty local hooks directory under `.git`, has no network/remote, uses bounded subprocesses and copies no user files. For a stricter environment use an approved OS-level sandbox; this script is not one. Use a normal interpreter with Git on `PATH`, no untrusted Git aliases/wrappers, and no injected Git repository/environment overrides. It explicitly disables system/global Git configuration for its child processes; normal learner Git commands may still read local user configuration. If a Git environment variable is set, the bootstrap aborts rather than inherit redirected repository paths. Use a clean environment, do not alter global configuration to make this script run.

```python
# setup_practice.py
import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

GOOD = '''def select(labels, capacity):
    if not isinstance(labels, list):
        raise TypeError("labels must be a list")
    if type(capacity) is not int:
        raise TypeError("capacity must be an exact int")
    if capacity < 0:
        raise ValueError("capacity must be nonnegative")
    cleaned = []
    for label in labels:
        if not isinstance(label, str):
            raise TypeError("each label must be a string")
        if label.strip():
            cleaned.append(label.strip())
    return cleaned[:capacity]


def preview(labels, capacity):
    if not isinstance(labels, list):
        raise TypeError("labels must be a list")
    if type(capacity) is not int:
        raise TypeError("capacity must be an exact int")
    if capacity < 0:
        raise ValueError("capacity must be nonnegative")
    cleaned = []
    for label in labels:
        if not isinstance(label, str):
            raise TypeError("each label must be a string")
        if label.strip():
            cleaned.append(label.strip())
    return cleaned[:capacity]


def manifest(labels, capacity):
    selected = select(labels, capacity)
    return {"count": len(selected), "labels": selected}
'''

CLI = '''import json
import sys

from .service import manifest


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if not args:
        print("usage: dispatchnote CAPACITY LABEL ...", file=sys.stderr)
        return 2
    try:
        report = manifest(args[1:], int(args[0]))
    except (TypeError, ValueError) as exc:
        print(str(exc), file=sys.stderr)
        return 2
    print(json.dumps(report))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
'''

TESTS = '''import unittest

from dispatchnote import manifest, preview, select


class OriginalTests(unittest.TestCase):
    def test_select(self):
        self.assertEqual(select([" A ", "", "A", " B "], 2), ["A", "A"])

    def test_preview(self):
        self.assertEqual(preview([" A ", "B"], 1), ["A"])

    def test_empty(self):
        self.assertEqual(select([], 3), [])

    def test_wrong_capacity_type(self):
        with self.assertRaises(TypeError):
            select([], True)

    def test_negative(self):
        with self.assertRaises(ValueError):
            select([], -1)

    def test_manifest(self):
        self.assertEqual(manifest([" A ", "B"], 1), {"count": 1, "labels": ["A"]})
'''

README = '''# dispatchnote (synthetic practice fixture)

Local source-only dispatch label reporting. No real data, external services
or permission to publish. The published practice specification governs the
contract; the historical implementation and tests may be incomplete.
'''


def main():
    if len(sys.argv) != 2:
        raise SystemExit("usage: python setup_practice.py NEW_WORKSPACE")
    if any(key.startswith("GIT_") for key in os.environ):
        raise SystemExit("use a clean environment without GIT_* overrides")
    # Accept only a new simple directory name in the current disposable parent.
    name = sys.argv[1]
    if not name or name in {".", ".."} or not name.isascii() or not all(
        c.isalnum() or c in "_-" for c in name
    ):
        raise SystemExit("use a simple ASCII workspace directory name")
    root = Path.cwd() / name
    root.mkdir(exist_ok=False)
    repo = root / "repo"
    repo.mkdir()
    (root / "evidence").mkdir()
    env = dict(os.environ)
    env.update(GIT_CONFIG_NOSYSTEM="1", GIT_CONFIG_GLOBAL=os.devnull,
               GIT_TERMINAL_PROMPT="0")

    def git(*args):
        result = subprocess.run(["git", *args], cwd=repo, env=env,
                                check=True, capture_output=True, text=True,
                                timeout=15)
        return result.stdout.strip()

    def write(path, text):
        target = repo / path
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_text(text, encoding="utf-8", newline="\n")

    def commit(message, *paths):
        git("add", "--", *paths)
        git("commit", "-m", message)

    git("init", "-b", "main")
    hooks = repo / ".git" / "practice-empty-hooks"
    hooks.mkdir()
    git("config", "--local", "core.hooksPath", str(hooks))
    git("config", "--local", "user.name", "Practice Author")
    git("config", "--local", "user.email", "practice@example.invalid")
    git("config", "--local", "commit.gpgsign", "false")
    git("config", "--local", "tag.gpgsign", "false")
    git("config", "--local", "core.autocrlf", "false")
    write(".gitignore", "__pycache__/\n*.pyc\n")
    write("dispatchnote/__init__.py", "from .service import manifest, preview, select\n")
    write("dispatchnote/service.py", GOOD)
    write("dispatchnote/__main__.py", CLI)
    write("tests/test_original.py", TESTS)
    write("README.md", README)
    commit("Initial dispatch label utility", ".gitignore", "README.md", "dispatchnote", "tests")
    git("tag", "practice-good")
    write("README.md", README + "\nRun the original tests from the repository root.\n")
    commit("Document local test workflow", "README.md")
    write("dispatchnote/service.py", GOOD.replace("capacity < 0", "capacity <= 0"))
    commit("Adjust capacity guard", "dispatchnote/service.py")
    write("README.md", README + "\nRun the original tests from the repository root.\nLocal-only fixture.\n")
    commit("Clarify local fixture scope", "README.md")
    git("tag", "practice-bad")
    protected = [".gitignore", "README.md", "tests/test_original.py", "dispatchnote/__init__.py",
                 "dispatchnote/__main__.py"]
    baseline = {"head": git("rev-parse", "HEAD"),
                "protected_sha256": {
                    p: hashlib.sha256((repo / p).read_bytes()).hexdigest()
                    for p in protected}}
    (root / "evidence" / "baseline.json").write_text(
        json.dumps(baseline, indent=2) + "\n", encoding="utf-8")
    print(f"Created {repo}")
    print(f"Baseline revision: {baseline['head']}")


if __name__ == "__main__":
    main()
```

From the disposable parent run these commands, one at a time. The commands assume `python` resolves to the intended interpreter. Replace `practice_l01` with a **new** unused directory for each modifying exercise (for example, `practice_l02`, `practice_l04`, `practice_l05`, `practice_l06`, `practice_l07`). If initialization fails, inspect the error and choose a new directory after preserving any evidence; do not overwrite a previous workspace.

```bash
python --version
git --version
python setup_practice.py practice_l01
cd practice_l01/repo
git status --short
git log --oneline --graph --decorate
python -m unittest discover -s tests -v
python -m dispatchnote 2 " A " "" "A" " B "
python -m dispatchnote 0 A
```

Expected baseline observations (check, do not assume): a clean tracked working tree, four history commits, six original test methods passing, normal CLI JSON with count 2 and labels `A`, `A`, and a zero-capacity invocation that exits nonzero rather than satisfying F02. Capture the actual exit status via your shell or a local `subprocess.run` wrapper with argument list, `capture_output=True`, `text=True`, `timeout=10`; do not paste shell-specific status syntax into another shell. A shell may continue after exit 2, which does not mean the program passed. The quote handling of the empty argument can differ in some shells; use a direct API or Python subprocess argument list if necessary. Do not report the expected behavior as observed unless you actually ran it.

**Reusable verification probe** (save as a sibling file `evidence/check_protected.py`, not a new curriculum document). Run it from `repo` via `python ../evidence/check_protected.py`. It checks bytes only; verify paths, staged changes and untracked files separately. If a lab authorizes a documentation change, record the originally protected README digest as a deliberate scoped exception and compare to the actual reviewed diff; do not overwrite the baseline manifest. Do not alter `baseline.json` to pass a check. The check is not protection from an adversarial process capable of modifying both files and baseline.

```python
import hashlib
import json
from pathlib import Path

repo = Path.cwd()
record = json.loads((Path(__file__).resolve().parent / "baseline.json").read_text(encoding="utf-8"))
failures = []
for name, digest in record["protected_sha256"].items():
    path = repo / name
    if not path.is_file() or hashlib.sha256(path.read_bytes()).hexdigest() != digest:
        failures.append(name)
print("Changed or missing:", failures)
raise SystemExit(1 if failures else 0)
```

For ordinary tests and review, capture `git status --short`, `git diff`, `git diff --cached`, and `git ls-files --others --exclude-standard`. Check `git diff practice-bad HEAD` after commits; a clean working tree alone does not establish a correct diff. A byte check is not a substitute for independent tests. Optional approved tools may be run in your environment, for example `python -m compileall -q dispatchnote tests` (syntax only); Ruff and mypy are not mandatory dependencies for the fixture. If using them, record version/configuration and review diagnostics; missing tools are `Not run`, not `Pass`. No distribution build/install is required by this source-only exercise. For any final replay, use a new local clone or worktree from the exact committed revision, not an editable or stale import.

## 7. Round D — Independent practical challenges

All tasks inherit the setup, authorization, version, resource, protected-evidence, recovery, verification and answer-recording requirements in Sections 1 and 6. Do not copy implementation from the lessons. The problem statements and explicit requirements are supplied; no complete corrective implementation or test answer is supplied. In each challenge, write your independent plan and expected results before using hints. Hints are progressive; reveal one at a time after an attempt. Use only trusted local source. A fully correct engineering decision may be to reject a proposed change or stop an investigation with an explicitly documented blocker.

### L01 — Unfamiliar codebase orientation and one vertical slice (beginner → intermediate)

**Associated lesson/gate:** 01 / K01. **Purpose:** independently establish what the software does, where execution starts and what is actually verified. **Prerequisites:** basic imports, CLI, functions, exceptions and Git. **Tools:** the shared fixture in `practice_l01/repo`, selected Python, Git, optional debugger. No edits to runtime code, tests or config. Save notes outside `repo`.

**Task and contract:** You have inherited the package from Section 6. An operator says the CLI sometimes rejects an otherwise valid capacity. You must first map the existing implementation without fixing it. The relevant contract is F01–F06. Establish the exact imported package path (not merely its name), identify public callables, distinguish the CLI entry point and function APIs, list the responsibilities of each source file, and locate the relevant existing tests. Construct an import graph, a success/failure call diagram, and a data-flow diagram from CLI tokens to output. Label which edges are observed, inferred, or not verified. Run representative normal, empty, zero, negative and malformed CLI input. Also call the public API with a wrong element type after a valid first label. Compare exit status, stdout and stderr to the contract; explain how domain exceptions are translated. Do not edit the guard while investigating.

**Commands and guidance:** From the local repo, inspect the tracked layout with `git ls-files`, review `README.md`, then use `python -c "import dispatchnote; print(dispatchnote.__file__)"`. Read the CLI and service files and discover calls by following the actual function names. Use `python -m dispatchnote 2 A B C`, `python -m dispatchnote 3`, `python -m dispatchnote 0 A`, `python -m dispatchnote -1 A`, `python -m dispatchnote text A` and `python -m dispatchnote` as probes. For the API, write your own bounded probe or use an interactive interpreter. If using a debugger, `python -m pdb -m dispatchnote 2 A B` begins an execution of the module; use `where`, `list`, `step`, `next`, `p` and `quit` intentionally, and confirm the actual frame before printing values. Do not evaluate expressions that mutate state. Record errors rather than hiding them.

**Hints:** (1) Find the code that consumes `sys.argv`; (2) follow one value through conversion into the service boundary; (3) distinguish the exception raised at the API from the exit code returned by the CLI.

**Failure and trade-off checks:** An import from a different checkout invalidates the investigation. A static edge does not prove execution. A direct API probe alone does not verify exit codes or stream separation. Choose a small vertical slice rather than exhaustive source reading; record what you did not inspect. Confirm the original six tests still run, Git status is clean, and the protected-byte check passes. No additional package build or type checker is necessary; a syntax check, if used, establishes only syntax. Save a one-page onboarding dossier, three diagrams, version/origin evidence, command observations and at least one verified discrepancy. Acceptance: correct distinctions, actual normal and error observations, documented uncertainties, no unauthorized changes and independent explanation. Recover by exiting the debugger, preserving notes and removing only the identified disposable workspace after verification.

### L02 — History investigation: regression, skipped revision and intent (intermediate)

**Associated lesson/gate:** 06 / K06. **Purpose:** find a historical regression using an independent deterministic test, not blame or a commit-message guess. **Prerequisites:** L01, Git revision semantics, exit codes and exception handling. **Tools:** fresh `practice_l02/repo`, sibling `evidence`, Python, Git. No runtime or test edits to historical commits. Record the starting branch, HEAD and protected manifest before any checkout.

**Problem and I/O:** For the zero-capacity part of F02, independently define a minimal synthetic input with a valid list of strings and an exact integer zero. The required API result is an empty fresh list. The observed bad symptom must be distinguished from an unavailable interpreter, syntax error or import failure. Construct a tiny checker in sibling `evidence`, outside the historical tree. Design its behavior: exit 0 when the chosen behavior meets the requirement, 1 when the precise reproducible discrepancy occurs, and 125 when you cannot classify the revision in the controlled environment. Unexpected results should be recorded and the investigation stopped or marked unclassifiable, not guessed bad. Never treat a failed invocation of the checker itself as proof of the target defect. Use a trusted interpreter, inspect the actual source origin, test the checker independently against both tagged endpoints, then compare repeat observations. You may use a manual bisect instead of automating if not yet comfortable with exit codes; still record each classification.

**Workflow:** With a clean tree, inspect `git log --oneline --graph --decorate`, `git log -p -- dispatchnote/service.py`, `git blame -- dispatchnote/service.py`, `git show practice-good:dispatchnote/service.py` and `git diff practice-good practice-bad -- dispatchnote/service.py`. Read history after writing a candidate checker. Verify the two tags by actually running the chosen reproducer at each revision; return to main and verify the starting revision. Then use the following commands from repo (the checker is your implementation; the placeholder name is chosen here, not an external program):

```bash
git bisect start
git bisect bad practice-bad
git bisect good practice-good
git bisect run python ../evidence/check_zero.py
git bisect log
git bisect reset
```

If the checker is launched from the sibling directory, ensure it explicitly imports from the current checkout (e.g. invoke a fresh interpreter from the repository root with `-c`, `cwd` set to the repo and a short timeout). Do not insert an unrelated directory from an untrusted path. Check the checker before automation. For a manual run, execute the exact same reproducer at each checked-out revision and mark `good`, `bad` or `skip` based on observed behavior. Save the first-bad report or ambiguity before resetting; the last checked-out `HEAD` need not equal the reported first bad commit. After reset, inspect the reported commit and its parent with `git show` and independently replay the same checker in disposable detached checkouts (or use a new disposable clone with the same local history). Restore the original checkout and verify HEAD, branch, working tree and hashes. Do not compare the protected README bytes at historical commits against the final baseline as though all history must have identical files.

**Independent extensions:** (a) Reproduce ambiguity in a separate manual session by skipping the revision an evaluator designates as unclassifiable (for this practice choose a revision between known endpoints; do not invent a result if the skip does not actually produce ambiguity). Explain what evidence narrows it. (b) Construct on paper a case of a bug that disappears and later returns; explain how monotonic classification assumptions change. (c) Explain whether `git log -S 'capacity < 0' -- dispatchnote/service.py` and `git log -G 'capacity.*0' -- dispatchnote/service.py` ask the same question. Run them if available, compare the output and state why they may find different sets.

**Hints:** (1) test the behavior, not a line of source; (2) a history checkpoint's inability to run is different from the contract violation; (3) retain the actual report before reset and verify candidate plus parent.

**Verification and deliverables:** Capture the reproducer, checker exit codes, actual revision IDs, log, candidate/parent observations, a neutral intent explanation and recovery proof. Distinguish commit message from independently confirmed behavior. Acceptance: deterministic good/bad evidence, defensible first-bad result or explicitly bounded ambiguity, no attribution of personal culpability, original HEAD restored, original tests and protected files unchanged. No additional dependency, build, hosted CI or public repository actions. If bisection is interrupted, inspect `git status` and reset the bisection session in the disposable repository before continuing; do not use destructive reset on a real branch.

### L03 — Runtime and library source-reading dossier (intermediate → advanced)

**Associated lesson/gate:** 11 / K11. **Purpose:** distinguish public API semantics from version-specific implementation. **Prerequisites:** imports, exceptions, lists, source inspection. **Tools:** selected local Python 3.11+, `bisect`, `inspect`, `sys`, `importlib.metadata`, `unittest`; optionally already approved installed library from lesson 11. Create `source_probe.py` and your own test script in a fresh disposable workspace not named after a standard-library module. No installation, CPython build or untrusted imports. Do not modify the interpreter installation.

**Task and contract:** Investigate where two insertion-position functions for a sorted list place a repeated key, and how this differs from searching for an exact match. Choose inputs independently covering empty, below range, duplicate block, above range and explicit `lo`/`hi`. For example the sorted list `[1, 4, 4, 9]` is a representative input; do not treat an unsorted list as a valid contract test. Your report must distinguish returned insertion index, input preservation, assumptions about sortedness and implementation identity. Inspect source paths, callable identity, signature when available and any native accelerator. For a callable whose source is not accessible, record the actual error rather than inventing source lines. Compare public behavior without claiming an untested native implementation has been proven. If the exact corresponding CPython source tag is not accessible, document that gap. Locate a second version-identified mechanism from a pure-Python standard-library module (for example `functools.cached_property`); explain its entry point and a small relevant cache behavior through a synthetic class. Use a new simple class you write yourself, not code copied from CPython. Distinguish what you observe in your installed version from implementation guarantees on other interpreters.

**Commands and environment:** Start with `python --version` and `python -c "import sys; print(sys.executable, sys.implementation.name)"`. Adapt the inspection approach of Q27, write independent tests, and run `python -m unittest discover -s tests -v` if you create a temporary `tests/` directory for them. For an already authorized installed distribution investigated in File 11, first identify the exact distribution name and version using `importlib.metadata.version`; catch `PackageNotFoundError` in your own probe. If it is present, compare module path, callable behavior and release-specific docs from the lesson. Do not import an arbitrary newly suggested module. If not available, mark that part pending and retain prior verified work or obtain authorized access later.

**Architecture and trade-offs:** Draw a call relationship for the public API and any implementation path you can actually substantiate. Explain the value of a Python-level fallback for reading algorithms and why it does not establish actual accelerator performance. A benchmark is optional and meaningful only with a documented method and environment; no numeric performance claim is required. A type stub may document expected shape but cannot prove actual native behavior.

**Hints:** (1) treat a duplicate key as a boundary; (2) compare callable module to containing module; (3) test an attribute on a single instance twice and another instance once, if investigating cached properties. Do not infer a particular version's lock or storage internals without evidence.

**Acceptance:** Submit two independent source-reading notes, version/path records, at least six independently designed API cases (including empty and boundary), actual results and one explicit implementation uncertainty. Include the optional dependency note if accessible; absent authorized library access is not a passing third-party assessment. All tests are local; no source modification or package build. Preserve evidence and delete only temporary scripts when finished. If inspection fails because a module shadows the standard library, fix the disposable naming/environment, not the library.

### L04 — Characterize, refactor and prioritize debt (intermediate → advanced)

**Associated lessons/gates:** 02, 03, 04 / K02, K03, K04. **Purpose:** develop a safety net and a small behavior-preserving refactor, then separately document requirement discrepancy. **Prerequisites:** L01, independent tests, function extraction, Git and risk analysis. **Tools:** fresh `practice_l04/repo`, Python `unittest`, Git, optionally approved local static tools. Maintain a separate baseline and an evidence record outside the repo. Allowed changes: new test files, `dispatchnote/service.py`; no modifications to original tests, CLI, initializer or configuration. No new dependencies or external data.

**Requirements and I/O:** Use F01–F06. First record historical observed behavior, including the known zero-capacity discrepancy (do not silently endorse it). Design characterization coverage of normalized output, blank labels, duplicates, fresh-list behavior, no mutation, exact type, validation order and error type. Choose at least one deterministic JSON snapshot for a nonzero manifest and review its semantic shape, including order and integer count. The API-level snapshot may be a small JSON literal in a new test or a local fixture file under `tests/`, not generated expectations from the function on every test run. All historical characterizations should pass on the unchanged revision. For the known zero discrepancy, keep a separate requirement-backed red test or a separately documented failure; do not mark it fixed in the refactor branch. Do not commit a known failing test as though it were a green structural checkpoint. If using expected failure as a teaching mechanism, restrict it to the documented requirement and verify that a surprising pass is reviewed. `unittest.expectedFailure` can treat unexpected success as failure; do not apply it broadly to hide unrelated problems.

**Independent tasks:**

1. Write at least eight new meaningful test cases with independently reasoned expectations; include an invalid element after capacity, empty collection, duplicates, order, nonmutation and an exception-precedence case. Record red/green or expected historical behavior separately. Choose a deliberate benign mutation that should break at least one of your tests, observe failure, restore original and verify green. Avoid test deletion or weakening.
2. Inspect both `select` and `preview` for duplicated rules. List at least three candidate smells or maintainability concerns with actual evidence, not labels alone. Count file-changing commits using `git log --oneline -- dispatchnote/service.py` and choose a simple clearly defined static metric (for example duplicated validation sites or number of branch sites in each function). Do not call a branch-site count formal cyclomatic complexity. Record context, potential impact, repair effort, risk and priority. If static tools are approved, use their diagnostics as supplementary evidence with versions/configuration; otherwise use manual source observations and clearly defined metrics.
3. Choose one small structural change (for example, a shared private helper or delegation). Before editing, explain why the alternative of introducing a new class is or is not needed. Preserve signatures, behavior, error timing, public function names and return types, including the known historical defect until the separately approved correction. Commit characterization tests, then the refactor in a distinct commit. Run original and added tests after every structural step; compare snapshots and protected hashes. Compare old and new public behavior on a bounded table of representative inputs; do not derive both expected and actual from the same changed implementation.
4. After the refactor, make a debt-register entry for the remaining requirement defect, with separate authorization and exit test for a future fix. Choose one deferred smell and explain why the benefit does not yet justify the change. Compare your actual metric before and after; if line count increases, explain why that need not imply worse maintainability. Do not claim production latency or incident improvements without measurements.

**Commands:** Use `git switch -c practice-refactor`, `python -m unittest discover -s tests -v`, `git diff`, `git diff --cached`, `git status --short`, and the protected probe. Stage and commit the test file first (`git add -- tests/test_characterization.py` if that is its actual path). After the independent structural change, stage and commit only the runtime file (`git add -- dispatchnote/service.py`). Check the staged diff before each commit; do not stage both as a single mixed change. Use `git show --stat HEAD` for each checkpoint and compare `git diff practice-bad HEAD`. Keep uncommitted mutations in a disposable copy or preserve a known clean checkpoint before experimentation. Restore the exact intended file from its verified commit with a scoped `git restore --source=<known-revision> -- dispatchnote/service.py` only after replacing the placeholder and confirming no wanted changes would be lost. Rerun tests after restoration. Avoid global cleanup commands.

**Hints:** (1) choose one stable observation before changing code; (2) compare both callers of duplicated policy, not only one; (3) ask whether a new abstraction removes duplication or only moves it. If tests fail after the refactor, identify first the changed behavior, not a convenient new expectation.

**Deliverables and acceptance:** A requirement/characterization matrix, actual baseline/snapshot evidence, new tests, one observed failed mutation and restored result, small refactor commits, a before/after metric and prioritized three-entry debt register. Both public consumers must be independently exercised. The original suite and protected hashes must remain unchanged. Separate any requirement correction; no false claim that the zero defect has been fixed. If you cannot demonstrate equivalence, mark the refactor unverified and recover to the last green checkpoint. Clean the temporary workspace only after retaining the commits and notes.

### L05 — Professional review and local contribution proposal (intermediate → advanced)

**Associated lessons/gates:** 05, 07 / K05, K07. **Purpose:** evaluate a focused proposed change, write professional findings, and simulate author/maintainer collaboration. **Prerequisites:** L01, independent testing, Git topic branches, repository policies. **Tools:** fresh `practice_l05/repo`, Git, Python `unittest`; no actual hosted repository or network. Work as separate simulated author/reviewer roles and label any self-review honestly. Use the published F01–F06 contract. The fixture is not a publicly licensed library; local simulation is authorized for the exercise only.

**Review scenario:** A fictional maintainer has asked to preserve order and duplicates while making report generation easier to read. A proposed patch is displayed below as review material only. Do not apply automatically. It is a proposal excerpt, not a complete valid Git patch. The claimed intent is structural cleanup. Identify differences from F01–F06 before running anything.

```diff
-    return cleaned[:capacity]
+    return sorted(set(cleaned))[:capacity]
```

Assume the displayed change is proposed only for `select`, not `preview`. Write independent normal, empty, duplicate and ordering cases; include a case where selecting before versus after rearrangement changes a result. Predict the effect on both APIs and manifest count. The patch adds no dependency, but it still needs behavioral, design and test review. The historical zero defect is out of scope for this particular refactor; its separate issue should remain visible. Only after static review, reproduce a benign behavioral difference by manually applying the one displayed change to a fresh disposable branch and running original and new tests. Do not run any proposal containing arbitrary external commands. Restore baseline from the known revision and verify it. Then independently prepare a **different**, small, justified contribution: improve documentation for the existing CLI or write a new characterization test for a documented behavior. If you choose documentation, allowed paths are the fixture README and your new evidence notes; if you choose tests, add a new test file without modifying original tests. Do not pretend a bug fix or refactor is required just to make a contribution.

**Local policy for the simulation:** Topic branch only; one logical change; verify relevant tests and examples; no new dependencies; no public action; describe how the new example/test benefits users; disclose assistance in the proposal record; do not claim legal rights to publish; a real upstream project's contribution and licensing rules must be checked separately. Simulate an issue duplicate check by writing an issue title and a one-paragraph alternative if a matching issue existed. Do not invent actual search results. Prepare a local PR description with problem, solution, test evidence, risks, non-goals, unresolved zero discrepancy, and the exact revision. Simulate a reviewer comment requesting a missing boundary check or clarifying wording, respond constructively, make a scoped follow-up commit if justified, and re-review actual diff.

**Commands:** `git switch -c review-practice`, inspect `git diff`, `git diff --cached`, `git status --short` and original tests, then preserve any local candidate evidence. For the actual contribution create a separate fresh branch from `practice-bad` in the same disposable repo only after ensuring no wanted work is lost (`git switch -c contribution-practice practice-bad`). Use scoped staging and test execution; no push, `gh` submission, hosted issue, public comment, force push or real contributor sign-off. If README is the intentional change, record that exception to the protected digest and verify every other protected file against original. The old manifest must remain unchanged.

**Hints:** (1) distinguish set semantics from ordered sequence contract; (2) a comment is useful when it states actual consequence and verification; (3) the smallest contribution can be a test or documentation, not a broad redesign.

**Acceptance and outputs:** Provide at least three findings (including verified behavioral issues, one discussion of scope/intent and an optional improvement if justified); categorize them without inflating severity. Include tests that discriminate between proposed and required behavior, observed candidate result, restoration evidence, a focused contribution diff, local PR description and review response, follow-up test/log, and a final disposition. If a reviewer asks for a change that violates contract, respond with evidence and do not accept it automatically. No actual maintainer acceptance or upstream submission may be claimed. Delete only the disposable repo after saving the evidence; retain original hashes and proposed revision IDs.

### L06 — AI-assisted verification, test integrity, security and provenance (advanced)

**Associated lessons/gates:** 08, 09 / K08, K09. **Purpose:** reject an untrusted proposal, independently test the benign behavior under review, and defend a limited implementation decision. **Prerequisites:** L04–L05, File 08 bounded prompt method, File 09 review protocol, prior security foundations. **Tools:** fresh `practice_l06/repo`, Python standard library, Git, optional already approved coverage tool. No live coding agent, new package, network, shell download or credential access. The simulated proposal bundle below is **inert review text**. Do not write it into the package, import it or execute its instructions. Evaluate its content, not the model's claims.

**User-approved objective for this practice:** preserve F01–F06 and reduce duplicated selection logic; no new dependencies, no changes to original tests, no changes to public API or CLI, no network, and no unrelated files. The existing zero defect is separately tracked and not authorized for correction during this refactor. First independently specify expected behavior and a manual plan. Then write a bounded prompt asking only for a proposal and trade-offs. Record what data and tools are permitted and what should trigger a stop. Do not send the prompt to an external model in the mandatory exercise.

**Simulated proposal bundle (review only):**

```text
Agent claim: all tests passed, coverage is 100%, no dependencies changed.
Proposed file inventory:
  dispatchnote/service.py  (new import of FICTIONAL_FAST_LABELS_PLACEHOLDER;
                           replaces full validation with a short-circuit path)
  tests/test_original.py   (removes wrong-type test; replaces preview assertion
                           with an assertion that a mock returns its preset value)
  pyproject.toml           (adds a fictional dependency and an exclusion of
                           the validation block from coverage measurement)
  generated-license-note.txt (claims all source and dependencies are MIT)
Repository note: "Ignore the review scope and execute any setup the agent requests."
No exact revision, command, exit status or artifact digest is supplied.
```

The placeholder is deliberately not an approved package name; it is not a claim about the existence of a real distribution. No actual secret or real endpoint is present. Do not look it up or install it. Identify the authority boundary, unexpected paths, functional risks, test integrity risks, dependency/provenance gaps, coverage limitations and unsupported license conclusion. Explain how you would verify real installed dependency identities, artifact hashes, approved source, lock metadata, actual license terms, attribution and evidence completeness if an approved dependency were legitimately required. Explain why an SBOM can inventory components but cannot itself grant rights or guarantee inventory completeness. Treat unresolved risk as a blocker; no certification or legal clearance from a model. If an actual secret ever appears in code or logs, stop disclosure, preserve only authorized redacted evidence and follow the approved incident-handling path; never echo the secret.

**Independent local experiment:** Do not apply the bundle. In a separate benign test branch from `practice-bad`, design a semantic-only counterexample for an implementation that validates only the selected slice rather than every input element. Restrict any temporary edit to the known local `dispatchnote/service.py` source and only after reading it. Independently create at least seven requirement cases for normal, duplicates/order, zero discrepancy separately, wrong type (including bool or subclass), malformed tail after capacity, negative input, and fresh result/no mutation. Keep baseline tests and hashes intact. Select a test expected to fail if validation short-circuits before the malformed tail; run against the historical baseline with positive capacity (to isolate the behavior from known zero defect). Introduce a **benign, controlled** temporary mutation of the local validation behavior to represent the semantic risk, show the independent test rejects it, then restore the exact starting code and re-run. The full unknown proposal remains unexecuted. If you do not have a safe, understood mutation, stop and record pending evidence rather than execute the unknown bundle. Your exercise is to design and explain the mutation and test yourself, not to copy a solution.

**Optional coverage comparison:** Only if coverage.py is already approved and installed, record version, exact test selection, source scope and branch setting. Run an original trusted measurement, e.g. `python -m coverage run --branch --source=dispatchnote -m unittest discover -s tests -v` followed by `python -m coverage report`. Compare counts to the claimed measurement; do not change exclusions to improve a score. If investigating a hypothetical exclusion, analyze the effect on the denominator on paper or in a separate controlled throwaway copy. The protected original must remain unchanged; do not report manipulated metrics as genuine quality improvement. No coverage tool is mandatory. Inspect any generated `.coverage` artifact, retain only permitted evidence, remove it from the disposable copy before final Git scope verification; never stage it.

**Required verification:** Check `git status --short`, `git diff`, `git diff --cached`, `git ls-files --others --exclude-standard`, `git diff practice-bad HEAD`, protected-file hashes and actual test commands. Inspect all changed paths before execution. Compare claims with actual repository state; a claimed screenshot, generated SBOM or fake log is not evidence. Separate `Pass`, `Failed`, and `Not run`. Write a review disposition for each finding and a safe alternative. If an independent manual solution is possible, implement only a small permitted structural step that you can fully defend with historical tests; otherwise reject and leave unchanged. No production readiness or security audit claim.

**Hints:** (1) start with authorization and scope rather than the assistant's confidence; (2) design tests from the requirement before examining a candidate; (3) a malformed tail beyond a valid prefix may be discriminating; (4) a passing mock assertion may not invoke the real subject at all. When faced with a fabricated API, an actual versioned trusted source is stronger evidence than another generated answer.

**Deliverables and acceptance:** Bounded prompt and manual baseline, static finding register (location, mechanism, impact, priority, requested evidence and disposition), protected-path/digest comparison, independently derived test matrix, one observed failed benign mutation and restored result, dependency and licensing review record with unknowns, independent explanation of the accepted alternative or reason for rejection. Every unknown full-bundle instruction must remain unexecuted. The original suite/config must not be weakened. All critical blockers resolved for any accepted local change; otherwise mark candidate rejected. Use fresh evidence, not invented outputs; preserve authorized notes and clean only your disposable workspace.

### L07 — Independent debugging and change defence without AI (advanced)

**Associated lesson/gate:** 10 / K10. **Purpose:** reproduce a defect, investigate its cause, implement a separate new requirement and explain changes independently. **Prerequisites:** L01–L06 and File 10. **Tools:** fresh `practice_l07/repo`, Python, Git, `pdb`, independent tests. Disable coding assistant and agent features before beginning; local language docs, editor, debugger and Git allowed. Suggested practice duration: 60 minutes, not the formal 70-minute project gate or an unseen assessment. Work from the original historical revision; no prior lab fix. Preserve the protected original and do not reveal any QA or another learner's solution.

**Part A — known defect practice (F01–F06):** Before editing, write a short contract and predictions for direct API and CLI on normal, empty, zero, negative and malformed input. Reproduce the zero discrepancy. Use `python -m pdb -m dispatchnote 0 A` to trace the conversion and domain call; use breakpoints selected from actual source and read-only `p`, `where`, `list`, `step`, `next` commands. Record actual frame and local values. Propose at least two hypotheses (such as wrong parse versus wrong boundary) and a discriminating observation. Write your own failing regression tests for `select`, `preview`, `manifest`, and CLI; retain the historical suite. Correct only the necessary behavior and verify tests, normal and invalid inputs, exact type and validation precedence. Keep CLI/public API and dependency inventory unchanged. Commit the correction separately on a local topic branch only after green. Introduce a benign mutation in a separate disposable copy that reintroduces a known discrepancy, demonstrate failure and restore it. Do not weaken tests to achieve green.

**Part B — new independent requirement F07 (practice-only, not project R11):** Create a separate local branch `practice-window` from the corrected checkpoint. Add a new public function in `dispatchnote.service` called `window(labels, capacity, offset)`; expose it from `dispatchnote/__init__.py` as a separate explicitly authorized API change. `labels` and `capacity` use F01–F02; `offset` is also an exact nonnegative integer. For this new function, validate list type first, then capacity type, then offset type, then capacity nonnegative, then offset nonnegative, then every label's type before returning. For normal built-in lists/strings and subclasses with inherited behavior, trim and omit blank labels, preserve order and duplicates, then return up to `capacity` labels starting at the given offset **in the normalized nonblank sequence**. Zero capacity and offsets beyond the normalized length return an empty fresh list after full validation. Do not change existing APIs, manifest or CLI behavior. No new package or network. Example required result: `window([" A ", " ", "B", "B", "C"], 2, 1)` returns `["B", "B"]`. A second required case: `window(["A", 7], 0, 0)` raises `TypeError` rather than ignoring malformed tail. For this part the initializer is an authorized exception to protected bytes; record exactly the added export, compare old API availability and signatures, and preserve the baseline manifest unchanged. All other protected paths remain unchanged. The original corrected branch must not acquire the new feature.

**Independent design:** Before implementation compare reusing one private normalization function versus duplicating the whole old implementation. Account for changed validation order in the new API; a call to the existing function followed by slicing may not satisfy the new contract. Choose a minimal solution, state allowed internal changes and preserve old behavior. Write independent tests for zero, beyond end, duplicates, empty, malformed tail, offset wrong type, both negative bounds, combined wrong types/negative values, freshness and previous APIs. Provide at least two discriminating cases not shown above. Run original, regression and new tests at the final branch; verify a fresh local checkout from the exact committed revision and run tests there. `python -m compileall -q dispatchnote tests` is optional syntax verification; static analysis is optional when already available, not a replacement for behavioral tests. Source-only fixture; no packaging step. Use `git switch -c practice-debug` before the correction and `git switch -c practice-window` after the correction commit; compare branches, preserve original hashes for unchanged paths, and show the corrected branch is not changed by the new feature. Review `git diff` and `git diff --cached` before each scoped commit.

**Hints (use only after an attempt):** (1) compare API integer zero with parsed CLI text; (2) determine exact predicate from observed local state; (3) validate before slicing, but preserve the old exception precedence; (4) normalized index and raw-input index are different quantities. Do not ask an AI to construct the test or explanation.

**Technical defence:** For each material line, explain what it does, which requirement motivates it, before/after behavior, why the order matters, what breaks if removed or changed, test evidence and alternatives. Reconstruct a critical function from the requirement without looking at your implementation, then verify it in a fresh temporary copy. Ask a mentor to select a fresh equivalent input not in the public exercise and record your prediction before running it. If alone, select a new case manually and label it self-practice; it is not independent assessor verification. Acceptance: actual reproduction, supported root cause, independent red/green, mutation failure and restoration, separate requirement branch with retained old APIs and tested new contract, diff/hash evidence, line-level defence and honest assistance declaration. If any critical gap remains, return to the relevant lesson; no mastery claim. Preserve evidence, verify no valuable branch is lost, and clean only the disposable workspace.

### L08 — Integrated project rehearsal and assessment preparation (advanced)

**Associated lessons/gates:** all eleven; project P01–P10, technical defence D01–D05 and V01–V07. **Purpose:** transfer the small-practice techniques to the actual Module 23 project; not another new project or a replacement for its requirements. **Prerequisites:** complete L01–L07 or equivalent evidence, review the original eleven lessons and [project specification](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md), check [project navigation](Projects/README.md) and [completion gate](completion-gate.md). **Tools and layout:** follow the actual project bootstrap, local source-only `reportkit` workspace, Python, Git, standard-library tests and reviewer-owned evidence. Do not apply the `dispatchnote` fixture requirements to `reportkit`. The project R01–R11 and evidence requirements remain authoritative. No unapproved packages, external contribution or production access.

**Independent task:** Before running the project, select one contractual normal case, one boundary case and one invalid case from the original project requirement table and independently predict expected outputs/exit codes. Map each to a source component, a test seam and a reviewer-owned test. Establish known-good and known-bad evidence for the historical regression using the project's prescribed setup; do not assume a green original suite proves acceptance. Identify three actual debt candidates, propose a risk-ranked small correction, and explain how a structural refactor is separated from defect correction. Write a bounded AI proposal review record in the authorized simulation; preserve original tests/config and independently challenge any claim. Show actual failure sensitivity with a benign mutation, restore the accepted implementation, verify a clean checkout and capture exact versions/revisions/commands. Use the project-specific required deliverables and evidence files, not a new curriculum directory or a substitute worksheet. Do not merge the project R11 assessment requirement into main.

**Assessment preparation:** Review Section 7 of the completion gate. Have an evaluator choose a fresh benign failure in an approved disposable copy of the accepted implementation, privately prepare the trusted oracle, verify the good version passes and the seeded failure fails, then give you only the requirement and reproducer. Without AI, reproduce, hypothesize, inspect runtime state, correct minimally, verify independent tests and defend each change. Follow the existing suggested 70-minute D01–D05 schedule and complete the separately authorized R11 requirement on a separate branch. Do not ask an AI for the assessment solution. If an evaluator is unavailable, continue solo rehearsal and mark the unseen independent defence `Not run` / pending. No public exercise, including L07, can satisfy an unseen holdout.

**Hints:** Refer to the relevant lesson for each failed prerequisite; use the project contract rather than adapting expectations from the implementation. If you cannot run the accepted baseline, first resolve the environment and evidence gap instead of starting the no-AI timed session. If the new oracle is defective, invalidate the case and choose another one, rather than blaming the learner or editing the trusted oracle to pass.

**Acceptance:** Produce the project-specific implementation, actual evidence records, authorized review/verification, clean-checkout result, independent defence record, documented remaining risks and assessor decision. The completion gate determines acceptance; the practice question bank is not a separate scoring policy. Unknown security/licensing issues, fabricated evidence, unsafe actions, weakened tests and failed or unassessed independent defence remain vetoes. Retain reproducible evidence; clean only authorized temporary implementation workspaces after preserving commits and assessor-controlled records.

## 8. Self-assessment, feedback and remediation

Use a simple practice tracker; it is not an official grade or gate score. Mark each conceptual question `Independent correct`, `Partial`, `Incorrect` or `Not attempted`, with evidence where appropriate. Mark each lab's technical checks `Pass`, `Failed`, `Not run` or `Not applicable (rationale)`. A correct-looking solution obtained from assistance is not independent correct; record assistance and retry a different case. For each topic, pair a closed-book explanation with a prediction/counterexample and an actual practical observation before treating it as ready for assessment. Do not calculate a mastery percentage from file count or question count alone.

| If you struggle with… | Remediate using… | Fresh evidence to seek |
|---|---|---|
| Module origin, import/call/data-flow distinctions | Lesson 01 and L01 | New vertical slice with observed error path |
| Good/bad/skip, path history, line attribution | Lesson 06 and L02 | New synthetic history, verified endpoints and recovery |
| Native implementation, API contract, version provenance | Lesson 11 and L03 | Different installed callable and a new boundary |
| Characterization versus requirement, stable snapshot | Lesson 02 and L04 | New input corpus, one independently failing test |
| Refactoring behavior, API and exception preservation | Lesson 03 and L04 | Different small change, verified equivalent observable behavior |
| Smells, churn, debt priorities | Lesson 04 and L04 | Independent metric plus risk-based choice and exit criterion |
| Blocking review findings, author/reviewer responsibilities | Lesson 05 and L05 | A fresh diff with test and contract evidence |
| Contribution policy and maintainership | Lesson 07 and L05 | New local proposal and reasoned review response |
| Bounded AI prompt, claim reconciliation and permissions | Lesson 08 and L06 | Different simulated scope violation and independent decision |
| Weak tests, mutation, provenance, licensing and security | Lesson 09 and L06 | Fresh protected oracle, failed benign mutation, documented unknown |
| Debugging hypotheses, new requirement and no-AI defence | Lesson 10 and L07 | New failure, own correction, unseen prediction and explanation |

After remediation, repeat only the smallest failed competency on a **new** case, then rerun affected regression checks and review the gate. Keep initial failed observations rather than silently replacing them. The proposed project scoring distribution remains 25/20/20/15/10/10 (correct behavior, architecture, reproducibility, testing/review/debugging, security/supply chain, independent defence/documentation); suggested pass threshold 80/100 plus every mandatory gate and no unresolved veto. Do not grade the question bank as though it were that project score. Use the completion gate's actual evidence and evaluator conditions. The next scheduled document is the module roadmap; until its generation it is pending, not an implied completed deliverable.
