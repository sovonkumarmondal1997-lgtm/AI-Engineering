# Problem Record and Source Attribution Template

**File F11 | Shared DSA standards | Schema v1.0 — review candidate**

- Parent discipline: `02-Python Programming & DSA/`
- Parent stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- File: `problem-record-and-source-attribution-template.md`
- Audience: beginner in DSA with Stage 1 programming foundations; revisit through advanced projects and interview preparation.
- Application: from the first practice problem, throughout modules 00–38, especially module 37 and the stage source register.

## 1. Purpose, scope, prerequisites and learning outcomes

A problem record is a durable account of what you tried to solve, where the problem came from, what constraints it imposed, what you attempted, what you learned, and what evidence supports your results. Source attribution identifies the origin of material and gives appropriate credit. Together they make learning traceable: you can return to a task weeks later and distinguish your own reasoning from hints, external solutions, generated code, and documented observations.

Imagine solving 100 coding problems but retaining only a folder of final solutions. You cannot tell which you solved without assistance, which were repeated, which assumptions caused failures, or whether a particular accepted submission used the same code as the file you now have. A problem record solves this information problem. It does not automatically make an algorithm correct, a source trustworthy, a reuse authorized, or a learner competent.

This file is a documentation and learning protocol, not an algorithm lesson. Python implementation, correctness proof, complexity analysis, differential testing, benchmarking, mock interviews, online-assessment review and readiness scoring belong to their respective companion files. Here you learn how to connect those artifacts to a single problem and distinguish their evidentiary meanings. You do not need to implement a separate tracking application to use this standard.

### 1.1 Where this file fits

The file number F11 is the original tree position, not the required order of study. During the initial orientation, use F01 → F07 → F11 → F15 → F13. Begin a problem record before attempting any solution. Revisit it as you learn F02, F05, F12, F04, F10 and F03. F06, F08 and F14 attach assessment and role evidence where appropriate. F09 tracks curriculum changes, not the history of solving an individual problem.

| Upstream knowledge from `01-Programming & Computational Thinking/` | What to reuse here | Entry readiness check |
|---|---|---|
| 00 Stage-1 Overview, source-and-version register and AI-verification rules | Sources, version identification and honest evidence | Explain why a source link alone cannot verify a test result. |
| 01 Computational Thinking and Program Design | Problem decomposition, contracts and dry runs | Write a short contract for a list search. |
| 08 Modules, Packages, Dependencies and Code Quality | Version control and reproducible environment | Identify the saved file or revision that was actually run. |
| 09 Testing and Systematic Debugging | Expected versus actual output and regression cases | Distinguish a test expectation from a measured observation. |
| 17 Secure Python Coding | Information boundaries and safe data handling | Identify credentials and private information that must not enter a record. |
| 23 Code Reading, Refactoring and Code Review | Attribution and independent defense of assisted changes | Explain one change in an assisted solution without relying on its author. |
| Stage 1 shared standards | Lesson, test-plan and completion-evidence templates | Link an existing record rather than copy it. |

No advanced DSA proof, Git automation, copyright specialization or benchmark tooling is required at entry. If a prerequisite check fails, keep the first record small and revise the named upstream skill before making claims that depend on it.

### 1.2 Observable learning objectives

| ID | You should be able to | Evidence of achievement |
|---|---|---|
| LO1 | Explain problem identity, provenance, attribution and reuse permission | Classify the fields of a sample record and distinguish the four concepts. |
| LO2 | Create a stable problem record with appropriate source metadata and access restrictions | Complete identity and source sections for an original and an authorized public task. |
| LO3 | Record an accurate, independently stated contract, constraints, difficulty basis, prerequisites and tags | Review a contract against its permitted authoritative source and resolve or flag ambiguity. |
| LO4 | Preserve attempts and disclose assistance, mistakes and revisions | Produce an attempt history that distinguishes independent, assisted and worked attempts. |
| LO5 | Link correctness, cost, implementation, testing and other applicable evidence to the right revision | Audit an evidence packet and identify a stale or missing reference. |
| LO6 | Apply data hygiene, licensing and assessment-integrity rules | Make defensible store/share decisions for public, restricted and unknown-permission examples. |
| LO7 | Turn a record into a targeted learning and reassessment plan | Document a gap, a corrective task and a fresh independent reattempt with honest status. |

### 1.3 What belongs outside this file

Do not repeat full proofs or copy entire test logs into every record. Use the record as an index and summary; preserve the substantive evidence in the owning file or practice artifact. Do not redefine the stage-wide completion rubric, the legal terms of a third-party platform, or the difficulty taxonomy of module 37. Do not infer current interview rounds from practice problems. Source metadata is not a replacement for the terms governing an actual assessment.

## 2. Fundamental concepts: identity, provenance and evidence

### 2.1 A record is different from a solution

The task asks a question. The contract specifies what a valid answer must do. The solution describes how to produce it. The implementation expresses that design in code. The evidence supports claims about the design or implementation. The problem record connects all five while retaining learning history.

| Concept | Meaning | Small example |
|---|---|---|
| Problem ID | Stable local key for one defined task | `DSA-DEMO-001` |
| Source ID | Key issued by a source, if any | A platform's task number; N/A for an original task |
| Contract version | Identifies the problem semantics being solved | v1: return a Boolean, not an index |
| Attempt ID | Identifies one solving session or distinct submission | `DSA-DEMO-001-A01` |
| Artifact revision | Identifies particular code, proof or test contents | Saved revision or commit plus path |
| Evidence | Observation or reasoning supporting a particular claim | A test log produced by executing a stated script |
| Provenance | The origin and transformation history of an artifact or claim | Who derived it, what source was used, what changed |
| Attribution | Crediting and locating the relevant source | Title, creator if known, source location and applicable notice |
| Permission | Authorization or other valid basis for a particular use | Terms allowing practice, or a license allowing defined reuse |

A local ID does not need to contain a website name or pattern. If you later discover a better pattern, the ID should remain stable. A platform ID is not unique across all platforms; identify the namespace as well. A task title may change or be reused for a different contract. Do not rely on the title alone as a unique key.

Use immutable attempt identifiers, even if an attempt ends early. A failed attempt is important information, not an error in the register. Distinguish an attempt's identifier from a code revision: several code revisions can occur in a single session, and a later session may revisit earlier code. Preserve that relationship without manufacturing dates or intermediate revisions.

### 2.2 When is a problem a new problem?

A new filename is not necessarily a new problem. Two websites can present the same mathematical task; different tasks can also share a similar name. Decide identity by inspecting the actual contract, constraints and provenance, not matching keywords or code snippets. If equivalent, keep one canonical local ID and reference the other source as an alias when authorized. If equivalence is uncertain, keep records separate with a candidate relation until reviewed.

| Change | Appropriate record treatment |
|---|---|
| Correct a typo in your explanation | Same ID and contract; increment the record revision. |
| Refactor without changing behavior | Same ID and contract; new implementation revision. |
| Replace pair enumeration with set scan | Same problem; new approach and implementation evidence. |
| Return first repeated-value index instead of duplicate existence | New linked variant ID, or explicitly separate contract version; re-derive proof/tests. |
| Require exact streaming answers under a fixed memory cap | Changed constraint problem; create separate version/variant and reassess feasibility. |
| Source page revises an input bound | Save permitted old metadata; record source change and revalidate the affected contract and budget. |

For learning statistics, treat a materially changed contract as a variant, not as another independent solution to the original task. Record the parent relationship. A reread of the original answer is not a fresh problem.

### 2.3 Provenance as a chain of responsibility

```text
Permitted source or original task specification
        |
        v
Problem ID + contract version
        |
        v
Attempt ID + assistance and exposure history
        |
        v
Candidate design -> implementation revision
        |                    |
        v                    v
Proof and cost reasoning    Test/benchmark execution
        |                    |
        +---------+----------+
                  v
           Scoped evidence claims
                  |
                  v
        Error log and next independent review
```

Think of each arrow as a relationship you can explain. A source can inform an idea without providing code. A code change may rely on a hint. A test result is tied to the exact artifact tested. A later record can summarize an earlier run without claiming a new execution.

If a path moves, update the reference and preserve its previous identity where needed; do not erase the underlying evidence history. If an artifact is unavailable, mark the missing reference instead of treating its claim as confirmed.

### 2.4 Evidence categories and uncertainty

| Evidence category | What it establishes | What it does not establish |
|---|---|---|
| Source-stated | The cited source reports a fact or requirement | That the fact is universally true or applies to a different version |
| Derived | A stated argument under a cost model or contract | That an unrelated implementation satisfies it |
| Locally executed | The named revision produced a recorded result in the named environment | All-input correctness, cross-platform behavior or a production SLA |
| Platform-reported | The platform displayed a verdict for a named submission, if available | Which hidden inputs were used or the exact cause of a failure |
| Simulated / planned | An illustrative workflow, hypothesis or intended future check | That the described event occurred |
| Learner-observed | A real attempt, error, explanation or reattempt with conditions | General competence beyond the assessed scope |
| Unknown / pending | An evidence gap is recognized | Any positive or negative result about the missing claim |

Do not substitute one category for another. For example, if a code-generation assistant writes a test and prints expected output without execution, that output is planned, not measured. A mathematical proof and a local test are complementary. A successful demonstration authored for teaching is not a successful independent learner attempt.

### 2.5 Record status and field conventions

Use the shared evidence conventions from F01 and the module roadmap. Mark required fields R and optional fields O. A required field must be addressed, not necessarily populated with a known value. Write `N/A — reason` where genuinely inapplicable. Write `Pending — owner/next check` if the information is needed but missing. Record `Unknown` together with why and a next check where a check is possible. Never invent information to avoid an empty cell.

| Record status | Use it when | Example |
|---|---|---|
| `draft` | A problem or attempt record is being prepared | Contract written; tests not run. |
| `checked` | Stated checks have actually been carried out within a named scope | Local test output linked to matching code. |
| `blocked` | An applicable gate cannot be resolved with current evidence | Required sharing permission unavailable. |
| `approved` | An authorized reviewer or owner has recorded the specific approval | Publication approval for a defined artifact, not a global claim. |

Approval to publish is different from acceptance of an algorithm and different from a readiness gate. Record scope explicitly; a checked practice record may contain pending advanced work. The statuses here apply to a record's review, not to the migration register's mapping classifications or a judge's verdicts. Do not mark your work approved merely because you are satisfied with it.

## 3. Source attribution, permissions and responsible learning

### 3.1 Separate source discovery from permission to use

A task may be accessible on a public website, available after login, distributed by an instructor, or included in an employer assessment. Access means you can reach the material under certain conditions. It does not by itself establish what you may save, adapt, publish or send to a third party. Attribution gives credit and supports traceability; it is not a substitute for permission. A license can provide permission subject to conditions. An institution or assessment may impose additional rules. Legal exceptions and contractual obligations depend on context and jurisdiction; use a conservative record policy and obtain qualified guidance for uncertain publication decisions.

Before storing source content, ask what action you are considering: reading, practising locally, quoting, copying code, adapting a statement, redistributing tests, publishing solutions, or uploading to an AI service. Different actions can have different authorization. Check the actual license and terms for the specific material, not merely the website footer or a license badge in a neighboring repository.

| Source type | Appropriate default for this curriculum | Avoid |
|---|---|---|
| Original instructional problem | Identify its curriculum origin and version; write your own record | Fabricated platform ID or external author |
| Public practice problem | Link the official task, keep permitted minimal metadata, write a concise own contract for authorized learning | Assuming public availability permits reposting the full statement or test bank |
| Openly licensed teaching material | Record exact license, version, scope, creator and required notices; identify adaptations | Reusing content outside the license's conditions |
| Public code repository | Verify file-level or repository license and third-party notices for the particular code | Treating public visibility or forkability as unrestricted permission |
| Private course / internal organization | Store only permitted material in its authorized environment | Moving licensed or confidential content to a public repo or AI service |
| Active or past hiring assessment | Follow actual assessment rules and confidentiality obligations; retain only explicitly permitted information | Reconstructing restricted questions, saving hidden tests, sharing invitations or candidate data |
| Missing or unclear source rights | Link permitted metadata or omit the material; mark the affected reuse pending | Inventing a license, author or consent |

If the source permits solving but not republication, keep an authorized private solution record without copying the statement. If even private retention is prohibited, use only permitted high-level learning notes or an independently created unrelated practice example. Do not treat paraphrasing as a universal workaround for confidentiality or rights restrictions.

### 3.2 What a good attribution contains

For a source record, collect the title, creator or publisher if known, original location or stable source identifier, source version/date if known, date accessed, and the permission/notice applicable to the exact material. For licensed educational works, a useful attribution mnemonic is TASL: title, author, source, license. Preserve other notices and indicate modifications when the actual terms require them. TASL is a useful starting point, not a universal legal formula for all code licenses. Code may have distinct obligations such as retaining copyright notices or a license text in distributed copies.

Record provenance for each component separately when necessary:

| Component | Typical source information |
|---|---|
| Task statement | Official title, platform/task ID, publisher, URL or authorized internal locator, version/access date, restrictions |
| Algorithm idea | Lesson, paper, textbook or hint that influenced the approach; relevant section; how it was used |
| Implementation | Original authored revision, adapted code source, exact borrowed region, license/notice and modifications |
| Test oracle and cases | Independently derived specification, generated inputs, licensed fixtures or permitted public examples, generator revision and seed |
| Benchmark workload | Input origin, generator or dataset version, permissions, environment and scope |
| AI assistance | Tool/session reference if permitted, when and how assistance affected reasoning or artifacts, independent verification |

An author can be unknown even if a publisher is known. A publication date can be unknown even if access date is known. A source revision may be unversioned. Do not fill one field with the other. Prefer the original source rather than an unofficial repost; if using a secondary source, note what it contributed and how the original was identified, if possible.

### 3.3 Distinguish four kinds of work

- **Original independent attempt:** you derive and implement the approach under the declared allowed conditions, without prohibited help or prior solution exposure for the assessed task. Background knowledge from prior lessons is expected. Attribute a specific external idea if it actually influenced the approach; do not claim to have invented a standard algorithm.
- **Adapted idea or explanation:** you use an external explanation, hint or design to build your own implementation. Record the dependency and assistance. Rewriting code from memory after seeing a solution is not the same evidence as independently discovering the solution.
- **Copied or adapted code:** you reuse specific implementation material. Identify the relevant code and origin; verify permission and preserve required notices. A license-compliant reuse can still be inappropriate for an independent assessment.
- **Generated or collaboratively assisted work:** an AI tool, mentor or peer contributes to the reasoning, code or tests. Disclose the role, scope and timing. Verify independently. Do not assume that generated material has no third-party rights or that the tool's output establishes license compatibility.

These classifications concern different dimensions. A record can be both adapted and AI-assisted; a copied snippet may be licensed but still disqualify a no-assistance assessment. An independent code implementation may have a source-derived task specification. Track task source, idea source, code source and attempt conditions independently.

### 3.4 Attribution, plagiarism and assessment integrity

Plagiarism involves misrepresenting another contribution as one's own in a context requiring acknowledgment. Permission addresses whether a use is authorized. Assessment integrity addresses whether the learner followed the rules and demonstrated the required individual skill. The questions overlap but are not identical. Even properly credited code might be impermissible in a closed-book assessment. Even original reasoning should be recorded honestly if the task itself came from a source.

During an authorized practice exercise, label assistance when you receive it. During a real assessment, do not seek help that its rules disallow; do not upload the question, tests, screenshots or prompt to any external service without authorization. After the assessment, keep only permitted review details. F08 owns the detailed online-assessment review. This record may link to that restricted review, not reproduce it.

### 3.5 Data hygiene and sharing decisions

A good record is useful without revealing secrets. Use synthetic inputs for examples. Do not store API keys, passwords, tokens, personal identifiers, candidate URLs containing session tokens, private logs, protected datasets or hidden assessment cases. Prefer a permitted neutral ID to a candidate name. Keep private evidence in an access-controlled location, and use references in a shared index only if those references themselves are permitted to disclose. A hash of a sensitive or low-entropy value is not guaranteed to anonymize it. Avoid publishing a hash or a path if it could identify protected material.

Before sharing a practice record, review the full content, attachments, linked artifacts and revision history. Redacting a current file may not remove a secret from earlier commits. If a credential is exposed, follow the relevant incident process, including revocation or rotation where appropriate. Do not preserve prohibited material merely because the record is intended to be append-only; preserve a permitted audit note instead and follow retention/deletion obligations. Store minimal information required for the learning purpose.

### 3.6 Handling a missing, changed or conflicting source

If a source disappears, retain only already-permitted metadata, the last known access date and the failure observation. Do not replace its URL with an unrelated page or guess the original statement. Record a next action: seek an authorized archive, versioned copy or source-owner clarification. If the old terms cannot be established, suspend any reuse that depends on them. If an updated task changes constraints, preserve the old contract version and make a separate revision for new work. Do not retroactively apply today's constraints to an old submission.

If the platform and a tutorial disagree, privilege the version of the authoritative specification that actually governs the task. The tutorial may discuss a variant. Record the discrepancy and resolve it before implementing, or state your narrower local assumptions and label the task as a variant. A source's correctness claims can still be independently evaluated.

## 4. Step-by-step record workflow

Use this process throughout the stage. Steps may overlap during a real problem-solving session; preserve what happened rather than pretending that every attempt was linear. At entry, keep records concise. When working on a capstone or a performance-sensitive algorithm, increase detail according to the risk and the claims being made.

### Step 1 — Register the task before you solve it

Create a stable local ID, a short title and a record revision. Check the practice-bank index for an equivalent task before allocating a new ID. Record the original source, access date and any restrictions. Assign the source-specific task ID only when known. Keep the source identifier and local identifier distinct.

For an original task, use a local source locator rather than a fictitious website. For a public problem, use its official URL or stable identifier. For a confidential assessment, register only permitted metadata or omit the individual task record if retention is not authorized. If the source cannot be established, mark it pending rather than claiming the task as original.

### Step 2 — Capture the contract and difficulty basis

Read the authorized specification, then write a concise functional contract in your own words, only if permitted. State input type, shape and range; legal empty or invalid inputs; result semantics; side effects and mutation policy; ordering or tie requirements; exact versus approximate answers; relevant time and memory constraints. Record which limits are actually stated by the source and which are your own planning assumptions.

For a standard input/output assessment, include the permitted format and distinguish the judge's valid-input assumptions from your own public API boundary. Do not add validation requirements to a judge task unless the contract requires them. If the source does not specify a detail that matters, mark the ambiguity and use an explicitly labeled local variant if needed.

Record difficulty with its basis: platform label, curriculum category, or local estimate. A source section titled introductory is not necessarily a standardized easy rating. Your perception of difficulty may change; record it at the attempt level without rewriting the original source label. Record prerequisites and topic tags. Before solving an untagged mixed task, keep the pattern tags hidden or pending so they do not reveal the solution. After the attempt, assign a primary pattern reflecting the selected reasoning and secondary tags for relevant structures or techniques. Do not mistake a tag for a proof of applicability.

### Step 3 — Open an attempt before requesting help

Assign an attempt ID and date, record the allowed resources, prior exposure to the task or its variants, time conditions and the initial interpretation. Save a short unaided approach before viewing hints or a solution. If stuck, record the precise obstacle. It may be a missing prerequisite, a misunderstood constraint, a reasoning error or an implementation problem.

Use the following attempt labels as a curriculum convention; record their scope and any change during the attempt.

| Attempt label | When it applies | What it may demonstrate |
|---|---|---|
| `independent-unseen` | No prior solution exposure to the task, no disallowed assistance during the assessment | Fresh derivation and implementation within the assessed scope, if verified |
| `independent-recall` | No assistance during the reattempt, but previous exposure to this task | Retention and reconstruction, not unseen discovery |
| `assisted` | A hint, explanation, solution, debugging suggestion, generated code or other substantive help influenced the attempt | Learning and verified assisted work; not an independent solve |
| `worked-demonstration` | A mentor or instructional resource demonstrates a solution | Understanding of the example if later explained; no independent attempt by itself |
| `not-assessed` | No actual attempt or insufficient information about conditions | No independent performance claim |

Record permitted tools separately. For example, use of permitted interpreter documentation in an open-resource exercise is different from asking a model to choose a pattern. For a strict no-AI assessment, follow the actual conditions; no label can make prohibited assistance acceptable. When assistance begins, do not reset the attempt to independent after completing the remaining code alone. Preserve a pre-assistance artifact if available, and create a separate independent reattempt later.

### Step 4 — Derive and preserve candidate designs

Document the direct baseline and its limitations. Use F10 to record candidate patterns, assumptions and counterexamples; F02 for pseudocode and correctness; F05 for cost analysis and constraints. Record a rejection reason for an unsuitable candidate rather than deleting it from history. A rejected candidate is not necessarily code that you personally executed. Mark the distinction.

When changing the contract, record a new version or variant and reassess previous evidence. When changing only the algorithm, retain the task ID and create a new design/implementation revision. This prevents results for an earlier solution from being silently attached to a later one.

### Step 5 — Implement, verify and attach evidence

Use F12 for Python implementation and test execution. Use F04 to compare against an independently derived oracle where feasible. Store the command, interpreter/environment, exact tested revision or code hash, test plan and output in the execution artifact. For randomized cases, preserve seed, generator revision and exact failing input when permitted; a seed alone may not reproduce behavior across versions.

Use F03 when measurement influences a decision. Record metric, units, workload, repetitions, measurement scope and limitations. A benchmark of the algorithm core does not measure an input-validation wrapper, an online judge submission or end-to-end service. If a metric is not measured, state it; never convert a mathematical complexity claim to an invented wall-clock value.

Keep expected values separate from actual outcomes. A code change may invalidate earlier evidence even if the old log still says OK. Mark affected evidence stale until the changed revision is rechecked. A link to an instructional file establishes the location of its demonstration, not that you executed it yourself.

### Step 6 — Record the outcome, error and corrective action

Write a short outcome that a reviewer can verify. Examples: `local fixed cases passed on revision r2`; `platform reported WA on submission identifier X, cause unknown`; `incomplete after 20 minutes`; `proof reviewed under bounded integer model`; `target memory not measured`. Avoid bare labels such as solved, optimized, accepted or mastered without specifying scope and evidence.

Use F15 to document error category, observed symptom, suspected or verified cause, regression or transfer task and next review. If no error is observed, state that rather than inventing one; identify the next learning challenge. Link F13 for readiness evidence when applicable. A repeated solution after assistance is a useful retention exercise, but a fresh variant is needed for stronger evidence of independent transfer.

### Step 7 — Review and index the record

Check the record's ID, source/permission, contract, attempt chronology, evidence links, execution metadata and claims. Confirm that every applicable claim is traceable to its own source or artifact. Record the next review date or event and its status. Add the problem to the stage practice index. Maintain a version history of the record and preserve failed attempts subject to privacy and retention requirements. Keep templates themselves unchanged when filling learner instances.

### 4.1 Use the right companion file

All F IDs below refer to the 15 exact names in this module. The files listed as future generation targets are schema destinations, not a claim that their bodies or a learner instance already exist. A problem record should contain a summary and references, not copies of each template.

| ID | Exact file | Relationship to F11 |
|---|---|---|
| F01 | `README.md` | Module navigation and shared conventions |
| F02 | `algorithm-template-and-correctness-proof-template.md` | Contract, design, proof and termination evidence |
| F03 | `applied-algorithm-benchmark-template.md` | Measurements, raw observations and decisions when relevant |
| F04 | `brute-force-oracle-and-differential-testing-template.md` | Independent test evidence, failures and regressions |
| F05 | `complexity-and-constraint-analysis-template.md` | Cost derivations, feasibility and model assumptions |
| F06 | `interview-mock-scorecard-template.md` | Permitted mock attempt evidence, not actual employer requirements |
| F07 | `lesson-teaching-and-practice-standard.md` | Guided-to-independent learning conditions |
| F08 | `online-assessment-review-template.md` | Permitted assessment outcomes and post-assessment diagnosis |
| F09 | `original-to-redesigned-migration-register.md` | Curriculum path history, distinct from problem attempt history |
| F10 | `pattern-recognition-and-counterexample-template.md` | Candidate selection and counterexamples |
| F11 | `problem-record-and-source-attribution-template.md` | Canonical problem identity, source, attempts and evidence index |
| F12 | `python-reference-implementation-and-test-template.md` | Executable implementation record and test details |
| F13 | `readiness-rubric-and-remediation-template.md` | Assessed competence and progression decision |
| F14 | `role-specific-preparation-template.md` | Role-related practice goals, when relevant |
| F15 | `spaced-repetition-and-error-log-template.md` | Error history, review scheduling and reattempt evidence |

A suggested workspace, outside the prescribed curriculum tree, is shown below. These are illustrative local practice paths, not new required curriculum files. For a short problem, one record and one tested source file can be sufficient. For larger work, separate the artifacts. Do not create empty evidence files and then count them as completed records.

```text
practice/DSA-DEMO-001/
    problem-record.md
    attempts/
        A01-notes.md
        A02-notes.md
    design-and-proof.md
    complexity.md
    solution.py
    tests/
    evidence/
        test-run-01.txt
        benchmark-run-01.txt
    error-and-review.md
```

The stage-level `source-register.md` indexes shared sources and permissions; do not reproduce every source description in every task. The stage-level `practice-bank-and-progress-tracker.md` indexes problems, attempts and progress; do not store restricted evidence in a shared index. Module 37 owns the detailed taxonomy, mixed practice, holdouts and problem-source licensing lessons. Link your evidence IDs from each module's `completion-gate.md` or `Projects/` record where applicable. The stage's completion rules, once available, govern overall acceptance; F11 does not create a substitute completion standard.

## 5. Reusable blank problem-record and source-attribution template

Copy the following blank template into a practice record. Keep this standard unchanged. `R` indicates a required field or section; `O` indicates optional material. A required conditional field must either have a value, an N/A reason or a pending status with an owner and next check. Source reuse and executed evidence requirements apply to every relevant component, not only to the problem statement. Add rows as needed. Use a permitted private locator rather than an external URL if the source is private.

```markdown
# Problem record — [problem title]

## A. Identity and scope (R)
- Problem ID:
- Record ID / revision:
- Schema version: F11 v1.0
- Author / record date / last updated:
- Status (`draft`, `checked`, `blocked`, `approved`) and scope:
- Contract version and locator:
- Module / lesson / project owner:
- Difficulty label and basis (source label or local rubric):
- Topic tags / primary and secondary pattern tags (pending or hidden if unattempted):
- Prerequisite knowledge:
- Related variants / aliases (O; indicate verified or candidate):

## B. Source, provenance and permission (R; one entry per material source)
- Source record ID:
- Material/component and relationship to problem (task, idea, code, test, data, other):
- Source type (original instructional, public, private, licensed, generated, other):
- Original title / author or publisher (if known):
- Source task ID and namespace (if applicable):
- Official URL or authorized local/internal locator:
- Source version / publication or revision date (if known):
- Date accessed:
- How used (reference, adapted idea, copied snippet, generated content, other):
- License / terms / other permission basis and evidence locator:
- Permitted actions (read/practice, retain, adapt, redistribute, upload to tools):
- Required attribution, notices and modifications, if applicable:
- Restrictions, access classification and redaction requirements:
- Unresolved rights/source questions and next check:

## C. Own problem contract and constraints (R; only permitted detail)
- Problem objective (short own description or authorized reference):
- Input type, shape, size, range and assumptions:
- Valid/invalid boundary cases and validation responsibility:
- Required output, exactness, ordering, tie rule and side effects:
- Mutation / state / concurrency assumptions:
- Interface or judge I/O requirements, if applicable:
- Actual source-stated time and memory limits, or N/A:
- Local planning assumptions / hypothetical limits (separate from actual limits):
- Independently reasoned examples and expected outcomes:
- Open ambiguities, resolution and contract changes:

## D. Attempt history (R; repeat entry per actual attempt)
- Attempt ID and date (start/end or duration if recorded):
- Conditions (timed/untimed, permitted resources, environment if relevant):
- Prior exposure (task, related variants, editorial, pattern hint):
- Attempt label and scope:
- Initial approach and pre-assistance notes/artifact:
- Baseline and candidates / rejected assumptions:
- Assistance timeline (who/tool, kind, when, affected artifact, allowed?):
- Revision(s) attempted and evidence locator:
- Observed outcome, error or reason incomplete:
- Correction / learning notes and follow-up:
- Independent reattempt required? Status and next action:

## E. Current solution and decision (R)
- Selected approach / candidate revision / implementation path:
- Why applicable under this contract:
- Baseline and alternatives (link F10; optional detailed alternatives):
- Correctness proof and termination reference (F02):
- Complexity model, time and space summary/reference (F05):
- Implementation and test reference (F12):
- Independent oracle and regressions (F04), or justified N/A/pending:
- Benchmark reference (F03), or justified N/A/pending:
- Known limitations and unresolved requirements:

## F. Verification and evidence index (R; repeat rows as needed)
| Evidence ID | Claim / scope | Category | Artifact path or section | Revision / environment / command as applicable | Result / date / status |
|---|---|---|---|---|---|
| [ID] | [claim] | [derived/source-stated/executed/etc.] | [locator] | [metadata] | [result] |

- Verification method and outcome:
- For execution: interpreter/runtime, relevant OS/dependencies, actual code commit or hash, command, log, seed/input revision as applicable (required):
- Evidence of mutation/output/constraint checks, as required by the contract:
- Observed versus expected results and their limits:
- Permitted assessment/submission reference, if applicable:
- Reviewer / approval scope and evidence (O; required for an approval claim):
- Stale or missing artifacts, owner and next check:

## G. Learning, error log and review (R)
- What I learned / could explain independently:
- Observed errors, cause or pending hypothesis (F15 link):
- Corrective exercise / regression / transfer task:
- Next review date or milestone and rationale:
- Independent recall and unseen transfer plan/result:
- Readiness and remediation reference (F13), or pending:
- Mock/OA/role links if relevant (F06/F08/F14; O):

## H. Record review and permitted sharing (R)
- Source and permission checks / unresolved restrictions:
- Assistance and provenance checked:
- Claims matched to exact evidence revisions:
- Confidentiality / secret / personal data / artifact history reviewed:
- Allowed sharing scope and pending approvals:
- Record update history (date, author, changes, evidence):
- Decision and remaining actions:
```

### 5.1 How to fill the sections without duplicating work

| Section | Why required | Good evidence of completion |
|---|---|---|
| A | Establish a stable key, owner and learning scope | A unique ID and a precise contract locator with difficulty basis |
| B | Establish origin and authorized use | Source metadata, permission scope, attribution and restrictions for each borrowed component |
| C | Prevent solving a different problem | A contract that preserves input/output semantics, assumptions and limits |
| D | Preserve learning history rather than final-answer bias | Real attempts and labels; no fabricated dates, submissions or hints |
| E | Connect the engineering choice to reasoning | Selected candidate and linked proof/cost/tests under the same contract |
| F | Make factual claims inspectable | Each claim has a scoped result and matching artifact revision |
| G | Convert errors and evidence into learning actions | Corrective task, review trigger and independent reassessment status |
| H | Prevent unapproved publication and overclaiming | Review result and remaining actions within a permitted sharing scope |

At the first encounter, A–C and a new attempt in D are sufficient to begin. Mark E–H fields pending rather than delaying practice until advanced proofs and benchmark techniques have been learned. After the attempt, fill applicable outcomes. A blank benchmark does not block a tiny non-performance exercise if you explicitly justify N/A; missing proof or tests for a claimed verified algorithm does require follow-up. Do not assign `checked` to the entire record if your actual check was limited to one section without recording that scope.

### 5.2 A compact variant for short practice

For a small exercise, use a compact record with the same information requirements. The following is a shortened *view*, not a replacement for the full schema when additional evidence is needed:

```text
ID / title / schema / contract version / author / date / record status:
Source / creator or publisher / locator / access/version / permission:
Own contract / constraints / difficulty basis / prerequisites / tags:
Attempt ID / date / prior exposure / conditions / assistance / approach:
Outcome / implementation revision / proof / cost / test evidence:
Execution metadata if executed / verification method / limitations:
Learning error or N/A / correction / next review / independent status:
Sharing scope / pending actions / record revision:
```

Link reusable source records and test files rather than repeating them. Do not use compactness to remove source restrictions, assistance history, or the execution identity behind a claim.

## 6. Completed representative record — DSA-DEMO-001

This example connects the actual authored teaching records from the roadmap and F02–F10. It illustrates how to document a coherent evidence packet without claiming that the learner performed any of the demonstrations. The references are to existing documents and their sections. Separate learner workspace files are not asserted to exist. Previously recorded executions are summarized; they are not new runs by the author of this record.

### A. Identity and scope

| Field | Completed value |
|---|---|
| Local problem ID | `DSA-DEMO-001` |
| Title | Duplicate existence |
| Record ID / revision | `DSA-DEMO-001-F11` / r1 |
| Schema / author / date | F11 v1.0 / instructional record / 15 December 2026 |
| Record status | `checked` — source and evidence index for the authored demonstration; learner assessment pending |
| Contract version | v1, the ordinary exact-list/exact-int contract in F02 §5B, restated below |
| Owner | Shared standards orientation; revisit DSA 04 for arrays and hashing |
| Difficulty | Introductory, curriculum label; no external platform rating |
| Primary pattern | Hashing of previously processed values |
| Secondary tags | Arrays/list scanning, brute-force oracle, early return, invariants, testing |
| Prerequisites | Python list indexing and iteration, exact integers, set membership, Boolean results, function contracts and simple tests |
| Related variants | First repeated index and frequency-threshold existence, proposed transfer tasks only; no learner attempts recorded |

### B. Source, provenance and permission

| Field | Completed value |
|---|---|
| Source ID | `DSA-DEMO-001-S01` (local) |
| Source type and component | Original instructional example; task specification |
| Original source title and locator | `00-Shared_Standards_and_Templates.md`, §5.1, integrated practical workbook |
| Creator / publisher | Curriculum instructional material; no separate named third-party author or publisher established |
| Source version / access date | v1.0 review candidate, 13 December 2026; reviewed for this record on 15 December 2026 |
| External URL or platform task ID | N/A — original local teaching task |
| How used | Restated local contract, extended exact type boundary in F02; instructional demonstration |
| Permission basis and scope | Supplied for this curriculum development and learning workflow; no external problem statement reproduced |
| License | No separate public redistribution license established; do not infer one from the original instructional classification |
| Permitted sharing | Use within the supplied learning context; public redistribution terms not assessed |
| Required notices | No third-party notice identified for this original task; any future external reuse must respect its applicable terms |
| Pending action | Learner to record actual provenance of any later borrowed ideas, snippets or generated artifacts; review permissions before public sharing |

Additional component provenance:

| Local source ID | Component | Origin and use | Restrictions / evidence |
|---|---|---|---|
| `DSA-DEMO-001-S02` | Design and implementation | F02 §5–6: pair enumeration, set scan and checked public boundary, instructional code | Do not label as learner-authored. No third-party code snippet identified in supplied example. |
| `DSA-DEMO-001-S03` | Oracle and test inputs | F04 §5–6: independent pair enumeration; original fixed and locally generated synthetic tests | No hidden judge tests or private dataset. Generator and seed documented in F04. |
| `DSA-DEMO-001-S04` | Benchmark workload | F03 §5–7: locally generated distinct and early-duplicate lists | No dataset license claimed; original synthetic workload. |
| `DSA-DEMO-001-S05` | Pattern comparison | F10 §5–6: instructional candidate and counterexample demonstrations | Keep invalid-pattern demonstration separate from selected algorithm. |

These are locators for the problem's actual curriculum artifacts, not an external research bibliography. The problem was presented as original instructional material; this does not imply that the standard set-based algorithm was invented for this lesson or that every downstream redistribution is authorized. No external submission, platform verdict or external license is asserted.

### C. Own contract and constraints

Given a finite ordinary Python list of exact integers, return the Boolean `True` if any two different positions contain equal values; otherwise return `False`. Input order and contents must not change, and no concurrent mutation is assumed. Formally, the result is true exactly when there exist indices `i` and `j` with `0 <= i < j < n` and equal values, where `n` is the list length.

- Empty and singleton lists have no duplicate pair and return `False`. Zero and negative integers are valid. No sortedness or positivity guarantee exists.
- The valid-input core assumes exact built-in list and integer types. The checked public boundary raises `TypeError` for non-list objects, custom list subclasses, and non-exact-integer elements, including Boolean values.
- No index, count, ordering of returned values or witness is requested; tie rule N/A. Output is exact, not probabilistic.
- No actual online judge time limit, memory limit or input-size cap is supplied. F05 uses hypothetical planning limits of `n <= 100,000`, 1 second and 64 MiB. They are not an observed judge configuration or an enforced cap in the core implementation.
- Introductory cost model: bounded-size integer comparisons/hashes and ordinary list indexing; expected hash-table behavior must be qualified. Arbitrary-size Python integers require separate bit-cost consideration.
- No unresolved semantic ambiguity within the defined teaching contract. Production budgets and target environments remain unverified.

| Independent expected example | Reason | Expected result |
|---|---|---|
| `[]` | No pair exists | `False` |
| `[0]` | Only one index | `False` |
| `[2,4,2]` | Equal values at positions 0 and 2 | `True` |
| `[2,4,6]` | All values distinct | `False` |
| `[-1,0,-1]` | Negative values allowed | `True` |
| `[0,0]` | Zero is a valid repeated value | `True` |
| `[True,1]` | Not exact integer elements; checked public boundary only | `TypeError` |

These examples state expected contract outcomes; the separate test record establishes actual execution results.

### D. Attempt and approach history

The instructional materials document the sequence below. The local entry IDs are assigned for traceability in this sample, not historical platform submission identifiers. Separate session start/end times, a learner's initial approach, hints received by the learner, and actual independent attempts were not supplied. The date is the teaching record date where documented, not invented individual solving timestamps.

| Entry | Conditions / label | Approach or event | Evidence and outcome |
|---|---|---|---|
| `DSA-DEMO-001-D01` | Worked demonstration, 15 Dec 2026 | Pair enumeration as direct baseline | F02 §5C–D; finite correct enumeration under contract |
| `DSA-DEMO-001-D02` | Worked demonstration, 15 Dec 2026 | Set scan as improved candidate | F02 §5–6; correctness reasoning and local execution evidence |
| `DSA-DEMO-001-D03` | Authored verification demonstration, 15 Dec 2026 | Deliberate zero-skipping mutant | F04 §5E and §6; reproduced mismatches and reduced counterexample |
| `DSA-DEMO-001-D04` | Authored restoration demonstration, 15 Dec 2026 | Restore original set scan, retain regression | F04 §6; seven test methods passed on restored version |
| `DSA-DEMO-001-D05` | Worked benchmark demonstration, 15 Dec 2026 | Compare direct and set cores | F03 §7; measured timing and allocation trade-off |

The initial and improved designs are a pedagogical sequence. The mutation experiment is an intentional defect, not evidence of an actual learner mistake. The table is not intended as a time-ordered log of every authoring operation across files. These records were developed as assisted instructional materials; no independent learner attempt is evidenced. Learner conditions, duration and assistance history are `Pending — learner: open a new attempt record before independent practice`. No real interview, assessment score, platform submission ID or reviewer approval exists in this example.

### E. Current solution and engineering decision

The baseline checks every distinct index pair until it finds equality or exhausts the pairs. The candidate retains the set of already processed values and checks membership before insertion. If the current value was seen earlier, two distinct positions hold equal values. If the scan finishes without a match, the processed prefix is the whole list and is distinct. F02 contains the full proof, including initialization, preservation, early return, normal exit and termination. Use F10 for alternative selection, including why adjacent-only scanning fails on arbitrary-order input and why sorting a copy may work but changes resource costs.

Under bounded-size integer operations, brute-force enumeration requires `n(n−1)/2` comparisons on all-distinct inputs, worst-case Θ(n²) time and Θ(1) auxiliary working words. The set scan requires at most n membership and n insertion calls; for distinct inputs its expected time is Θ(n) assuming expected constant-time membership and amortized insertion, with O(n) auxiliary entries. Pathological collisions can produce quadratic work under the stated model. Both cores can finish in constant work for an immediate match; the validating wrapper has a linear pass over valid input. F05 gives the full cost assumptions and comparison. Do not interpret expected linear time as guaranteed worst-case linear wall-clock time.

Select the set scan provisionally for the teaching workload when memory is sufficient. Retain pair enumeration for an independent small-input reference and cases where its cost is acceptable. Do not claim a production decision. The hypothetical 100,000-element budget still needs target-environment validation. F12 is the intended future owner of the implementation record; until authored and instantiated, existing F02/F04 code and tests are the concrete implementation locators.

### F. Evidence index and verification scope

The following evidence IDs identify existing instructional material. The local execution metadata are taken from the cited companion sections, not from a new execution in this record. Each script is a distinct artifact; its digest identifies the embedded Python source, not the entire Markdown file or a later learner solution.

| Evidence ID | Claim / category | Artifact locator | Scoped result |
|---|---|---|---|
| `EV-DEMO-01` | Contract and proof / derived | F02 §5B–D | Pair baseline and set invariant justified for v1 contract; no mechanized proof claimed. |
| `EV-DEMO-02` | Cost / derived | F05 §5 | Pair count, time/space cases, hashing assumptions and hypothetical limits stated. |
| `EV-DEMO-03` | Implementation checks / locally executed, recorded in F02 | F02 §6.3 | Five test methods passed on restored source. |
| `EV-DEMO-04` | Independent tests / locally executed, recorded in F04 | F04 §5D, §6 | Seven methods passed, including 1,093 exhaustive lists, 500 seeded cases, eight known-answer and six invalid cases. |
| `EV-DEMO-05` | Fault detection / locally executed, recorded in F04 | F04 §5E, §6 | Deliberate mutant produced seven failure reports across six test methods; `[9,0,4,0,8]` reduced to `[0,0]`; restored suite passed. |
| `EV-DEMO-06` | Benchmark / locally executed, recorded in F03 | F03 §7 | Twelve workload/algorithm combinations, five batches each, separate traced peak per combination. |
| `EV-DEMO-07` | Pattern rejection / derived and demonstrated in F10 | F10 §5–6 | Adjacent-only scan rejected on `[2,4,2]` under unrestricted input order. |
| `EV-DEMO-08` | Independent learner performance / pending | F13 and F15 future learner instances | No assessed learner result available. |

For execution identity, use the following actual script locators and digests, which can also be compared with the embedded source. The commands are those documented in the respective files. These records describe standard-library-only labs, executed in CPython 3.13.5 on Linux. See the owning files for full setup and output.

| Evidence | Script and documented command | SHA-256 of embedded script |
|---|---|---|
| EV-DEMO-03 | F02 §6, `python proof_demo.py` | `a3d85c2c9a123d312db082388427214176857400cbdf6265c5a351a796219c2e` |
| EV-DEMO-04/05 | F04 §6, `python dsa_differential_lab.py`, then `python dsa_differential_lab.py --mutant`, `python dsa_differential_lab.py --reduce`, then the default command again | `1ca16ffd3eb78d6aea2834b97c1a39bd2d4feb44584f95bb18efb0808ecb5a4c` |
| EV-DEMO-06 | F03 §6, `python dsa_benchmark.py` | `6686d09de41456a908c1aabe11f8e6dbb954cf69ea5eefbd4b79d5834ce429eb` |
| EV-DEMO-07 | F10 §6, `python pattern_lab.py` | `95bfbf7b39047879cafe534dc218aa5c3ad6063894bac1969cf68af3be2acb95` |

The digest in the F04 row identifies the laboratory containing the correct and intentionally faulty modes. A command or mode change can change the execution result without changing the source digest; therefore the mode and log also matter. F02/F04/F10 use seed 42 for their seeded duplicate checks; F03 workloads are deterministic and do not require a random seed. Input-domain and test-group counts may overlap; do not add them to claim distinct case coverage. The observed output and no-mutation checks apply to the tested revisions and cases, not arbitrary future code.

Benchmark observation excerpt (F03 §7.1, rounded to three decimals): for 1,000 distinct values the pair baseline median was 15,221.013 µs and the set scan median was 39.355 µs. The separately measured peaks of traced Python allocations were 284 B and 41,224 B respectively. These are algorithm-core observations from one local run, excluding input construction and public validation. Traced allocation is not total process memory. No production latency, throughput or memory certification is implied. Refer to F03 for raw observations, measurement methodology and limitations; no new benchmark was performed to populate this summary.

No platform verdict or submission record exists. Actual independent learner mastery, external review and cross-version execution are pending or outside the stated scope. The evidence packet is checked as an instructional record, not formally approved for deployment or assessed as an independent solve.

### G. Learning, error log and next review

Instructional learning notes: preserve the distinction between two positions and two values; do not assume duplicate values are adjacent; test zero explicitly; state hash-table and integer-operation assumptions; separate the valid-input core from the validating wrapper. The deliberate F04 defect is a useful regression example, not an observed learner error. Link `DSA-DEMO-001-ZERO-MUTANT` in F04 to an F15 record when the learner completes a relevant exercise; leave the learner's actual error status unassessed until then.

Next review milestone: after initial shared-standards orientation, independently restate the task, derive a baseline and a candidate, write tests and explain the costs without AI or the worked answer. Because the learner has now been exposed to the demonstration, the original task can measure independent recall but is not unseen. For transfer, obtain a fresh unexposed task with a related but different contract, such as a frequency condition or return-value change if that exact variant has not been seen. If a variant has already been previewed, choose another fresh task. Use F13 for readiness scoring and F15 for the review schedule. Actual dates, results and learner error causes are pending, not prefilled.

### H. Record review and permitted sharing

The source is the original curriculum example, no third-party problem statement or hidden tests are included, and the data are synthetic. The source version and exact script identifiers are recorded; prior execution claims are scoped to their owning records. No learner completion, real mock interview, third-party license or external reviewer approval is claimed. The record is for the current learning context. Public sharing permissions for the underlying curriculum remain unassessed. Record revision r1, 15 December 2026: consolidated the existing authored demonstration and marked the learner attempt and F12/F13/F15 instance links pending. Next action: create an actual learner-owned record and update it from independent evidence, not from these sample outcomes.

## 7. Practical record-building and auditing workbook

This workbook uses original or clearly labeled practice metadata. Its goal is to practise record design, not to provide another full Python implementation. Use the existing F02–F05 labs for executable code. Do not count reading the completed example as an independent solve.

### 7.1 Guided activity — build the minimum record

Open a blank copy of §5 and create a local record for `DSA-DEMO-001`. Fill A–C from the worked example. In D create your own attempt ID, such as `DSA-DEMO-001-A01`, only when you actually begin. Record that the worked example is known, and label your later unaided reconstruction `independent-recall` if it satisfies those conditions. If you request a hint, retain the attempt and change its label to `assisted` with the timeline. Do not copy the demonstration's outcomes into your attempt.

Next, locate the original test evidence in F04. Answer these questions in your own record: Which source defined the task? Which script was tested? Which test was a deliberate fault? Does the evidence establish your code is correct? What new evidence will you need? The last question should result in an action, not a claim. After you actually run your own implementation, attach the output, exact revision and environment, then compare the results with independently reasoned expectations.

### 7.2 Guided activity — public source metadata without copying a problem

The following is an example of how a public task can be registered before solving. It is a representative source reference for this template, not a research citation for the lesson. The problem statement and solution are intentionally not reproduced.

| Field | Example value |
|---|---|
| Local ID | `DSA-SOURCE-EXAMPLE-01` — illustrative record only |
| Source title / publisher | Missing Number / CSES Problem Set |
| Source task ID / locator | CSES 1083 / https://cses.fi/problemset/task/1083 |
| Individual author / version | Not established; page may be updated |
| Date accessed | 15 December 2026 |
| Source difficulty basis | Listed under Introductory Problems; no numerical difficulty inferred |
| Source permission | Public task listing; no redistribution license established here |
| Use in this example | Link and minimal identifying metadata only; no statement, test data or solution copied |
| Next action | Read applicable terms and official task, confirm permitted practice, write a concise own contract in a permitted workspace and solve independently |
| Attempt / results | Not assessed; no submission or solved status claimed |

This registration is intentionally incomplete. In a real record, the next step is to obtain and document the contract and constraints from the actual authorized source, not to guess them from its title. If the learner has seen this problem's solution already, choose a different task for an unseen assessment. If the applicable terms do not permit the intended use, choose an authorized alternative. The source metadata does not confer permission to distribute a solution or the problem statement.

### 7.3 Guided activity — repair a flawed record

Consider the following entirely synthetic record fragment. No real platform or learner is represented.

```text
Problem: Sorting Challenge
Source: Internet
Difficulty: Hard
Attempt: solved by myself
Evidence: Passed all tests, O(n), 100% mastery
Code: solution.py (latest)
Review: none
Notes: read editorial first, copied a helper from a public repository,
       then changed the code after running tests.
```

Identify at least seven defects before reading the following analysis. The source lacks identity, version and permissions. Hard has no basis. The contract and constraints are missing. Editorial and copied-helper exposure contradict independent unseen work. The helper's license is unknown. Passed all tests has no command, scope or revision; the code was changed after testing. O(n) lacks a model and derivation. Mastery is an unsupported claim. No actual attempt date, corrective action or next review is provided.

A repaired record may state `draft`, `assisted`, `source pending`, `helper reuse blocked pending permission`, `earlier test outcome reported but log and revision not established`, `current revision unverified` and `mastery not assessed`. This is more useful than a polished but inaccurate record. Recover the original authorized source or create an unrelated original task; replace unlicensed helper material with independently written code only when appropriate; then run authorized independent verification and schedule a new task. Do not invent the missing details while repairing the fragment.

### 7.4 Guided activity — maintain a synthetic attempt history

Imagine a permitted original task about finding a value in a list. The events below are invented for training; the dates and results are not real performance observations.

| Attempt | Exposure and conditions | Observation | Appropriate follow-up |
|---|---|---|---|
| TRAIN-A01 | Unseen and unaided | Incomplete; returns too early in a nonmatching case | Keep the failed attempt, minimize the case, revise loop control |
| TRAIN-A02 | Receives a mentor hint | Completes code, tests not run | Assisted; run tests and preserve scope |
| TRAIN-A03 | Later, known task, no aid | Reconstructs solution, verified locally in the simulated story | Independent recall, not an unseen solve |
| TRAIN-A04 | Fresh changed contract, no aid | Not attempted | Pending; obtain new evidence |

Do not promote TRAIN-A02 to independent because the learner typed the code. Do not promote TRAIN-A03 to unseen because the learner did not use notes. Do not count TRAIN-A04 as a pass because it has been scheduled. Use separate attempt and artifact revisions. In a real record the simulated observations must be replaced by actual logs.

### 7.5 Guided activity — audit evidence without executing someone else's code

Start from EV-DEMO-04 and EV-DEMO-06 in §6. Locate their owning Markdown sections and identify the contract, source digest, command, observed output, and measurement/test scope. Compare the claim in the problem record with the underlying evidence. The recorded test count refers to methods, not all distinct inputs. The benchmark measures a particular core, not a full service. A digest matching an artifact confirms byte identity with that recorded digest, not correctness, trustworthiness, authorship or approval. A digest alone does not tell you what was executed; also inspect the command and recorded mode. If a revision differs, preserve the old link and mark the current revision's evidence stale or pending.

## 8. Advanced applications and engineering trade-offs

### 8.1 Practice-bank indexing and aggregation

At module 37, use the canonical local ID to avoid double-counting equivalent tasks from multiple sources. A practice-bank slot is a planned opportunity, not a completed solve. An attempt may be independent, assisted, incomplete or repeated. A single problem can produce many attempts. Do not use number of attempts as number of distinct tasks. Separate the count of registered tasks, attempted distinct tasks, locally verified tasks, independently verified fresh tasks and delayed recall/transfer results. Define each denominator before reporting a coverage percentage.

For example, a synthetic bank contains 8 registered tasks; 5 distinct tasks were attempted across 9 attempts; 3 have verified independent unseen solves. The independent unseen verified fraction of registered tasks is 3/8 = 37.5%; of attempted distinct tasks it is 3/5 = 60%. Neither is an estimate of interview success probability or of overall DSA mastery. The distinction is useful for planning but the actual gate belongs to F13 and the stage standard. Do not aggregate partially verified tasks as verified merely to improve the metric.

For mixed untagged sets, protect solution hints, primary pattern tags, editorials and holdout tests from premature exposure. If you see an answer or hint for a held-out task, record that exposure and replace the task for unseen measurement. Retain the contaminated task for recall or guided practice if permitted. Module 37 owns the detailed holdout and question-bank methodology; F11 records the evidence and provenance needed by it.

### 8.2 Applied engineering and capstone traceability

| Engineering context | Example problem record scope | Evidence to link |
|---|---|---|
| Software or backend engineering | Cache eviction policy under a bounded capacity and operation contract | Representation invariant, operation sequence oracle and latency evidence if relevant |
| Data engineering | Exact deduplication of event IDs versus approximate stream counting | Input source and permitted synthetic dataset, exact reference, memory and error bounds |
| ML engineering | Top-k selection from a finite score vector | Tie policy, score type/NaN policy, exact oracle, runtime and memory scope |
| AI engineering | Retrieval candidate selection with a quality threshold | Data/model/index versions, exact reference, recall definition and measured latency |
| Agentic AI and infrastructure | Dependency-aware task scheduling under resource constraints | Graph/priority contract, permitted workload, correctness/feasibility evidence and measured cost |
| Research or experimentation | Comparing two algorithmic approaches under controlled conditions | Source of idea and implementation, environment, workload version, raw observations, limitations |

The examples describe potential applications, not verified results or employer requirements. Link dataset and model licenses separately from algorithm implementation permissions. Keep test data access restricted where required. Do not silently weaken an exact-output contract into an approximate one to meet a resource target. If a capstone claim depends on third-party code, record the specific components and their applicable obligations; a repository-level license label may not cover every vendored asset. The detailed engineering techniques are taught in their downstream owner modules.

### 8.3 When traceability is worth the extra effort

For a small introductory exercise, a short Markdown record may take only a few lines and link a simple test. For a complicated algorithm with several candidates or a capstone that others must review, detailed provenance, explicit versioning and reproducible execution are more valuable. Under strict privacy constraints, the right record is often smaller and access-controlled, not larger. Keep information necessary to make the decision reproducible and remove redundant copied content.

| Approach | Benefit | Trade-off |
|---|---|---|
| Minimal free-text note | Fast to write, low cognitive overhead | Easy to omit permissions, exact revision or assistance |
| Structured Markdown template | Consistent, readable, easy to review and version | Requires discipline; over-filling can slow trivial practice |
| Central source register with links | Avoids repeating source metadata across many tasks | Requires reliable references and updates when permissions change |
| Detailed artifact manifest | Stronger reproducibility and change tracking | More maintenance, may reveal sensitive metadata if shared carelessly |

Use the smallest record that satisfies the shared evidence contract and the risk of the claim. Do not build a database or automation layer merely to complete this module. If later scaling motivates automation, ensure it never overwrites failed attempts, silently resolves unknown licenses, or calculates mastery from an incomplete status field.

## 9. Common mistakes, troubleshooting and independent practice

### 9.1 Common mistakes and corrective actions

| Mistake | Why it is a problem | Corrective action |
|---|---|---|
| Use a platform title as the only identifier | Titles can collide or change | Assign a local ID and separate source namespace/ID. |
| Label every public repository open source | Public visibility does not establish reuse rights | Inspect applicable license and restrictions; mark permission pending. |
| Copy a question because it is credited | Attribution is not authorization | Link permitted metadata; omit unauthorized content. |
| Paraphrase a confidential assessment | Confidentiality may cover substance, not merely wording | Retain only permitted high-level observations; use unrelated original practice. |
| Write an external author or date from memory | Provenance becomes unreliable | Record unknown and a concrete source check. |
| Change a contract without rechecking tests | Old proof and outcomes may apply to different semantics | Version the contract or create a variant; rederive and retest. |
| Overwrite a failed attempt | Removes evidence of actual learning gaps | Preserve permitted history and append the corrected attempt. |
| Hide AI or editorial help | Invalidates claims of independent skill | Record scope and timing; schedule a fresh no-assistance attempt. |
| Trust a generated test log | Expected text may not be executed evidence | Run the actual code, save outputs and compare revisions. |
| Count an accepted platform result as universal proof | Judge scope is limited and hidden cases are unknown | Record the verdict only; retain independent reasoning and tests. |
| Use a benchmark from another revision | Performance and semantics may have changed | Recheck the matching revision or label the result historical. |
| Treat a source hash as authorization | Byte identity says nothing about rights | Record the actual permission basis separately. |
| Expose secrets in a record or commit | Private evidence can leak through history and links | Restrict sharing; redact safely; follow incident and retention policies. |
| Declare mastery from a copied worked answer | Recognition is not independent transfer | Use fresh tasks and F13/F15 evidence. |

### 9.2 Independent exercises — complete before consulting any solution

**Exercise I01 — Authorized public task record.** Choose a public practice task whose intended use is permitted and whose solution you have not seen. Create the full record before solving. Link the official source, state the source difficulty basis, write a concise own contract with accurate bounds in the permitted workspace, and preserve your initial attempt. After coding, record verified results and any assistance. Do not copy an editorial or restricted statement. If permissions are unclear, change to an authorized original task and explain the reason. Acceptance: every substantive claim is traceable, no invented platform verdict, no unauthorized redistribution.

**Exercise I02 — Original task and changed contract.** Create a small original problem about finding a particular value in a list. Define a second version that changes a required output or tie rule. Use linked IDs and explain which proof, tests and cost claims can be reused and which must be rederived. Solve both independently where possible. Acceptance: the changed semantics are visible and no previous pass is silently carried forward.

**Exercise I03 — Source and license audit.** Find an authorized external educational resource and a separate code resource. For each, record creator/publisher, exact version where available, the material used, actual license or permission status, and the intended action. Compare whether reading, adaptation and publication are permitted. Do not reproduce unknown-license code. Acceptance: attribution and reuse decisions are treated separately and any required notice is identified; unresolved questions have next actions.

**Exercise I04 — Assisted attempt and recovery.** In a permitted practice setting, save an initial unaided attempt; only then obtain a limited hint if genuinely needed. Record the hint's scope and its effect on reasoning, code and tests. Verify the changed artifact and schedule a later independent recall plus a fresh unseen task. If no assistance was needed, use a clearly labeled synthetic scenario to practise the disclosure fields instead of inventing a real hint. Acceptance: no assisted work is counted as independent, and actual reassessment status is honest.

**Exercise I05 — Evidence consistency audit.** Inspect a permitted existing problem packet, either your own or the F02–F05 instructional record. Identify at least three distinct evidence categories, and locate the contract, proof, exact implementation and actual output. Simulate a code revision in a separate copy and identify which evidence would become stale. Do not change the original. Acceptance: demonstrate why a historical test result cannot automatically verify the changed revision.

**Exercise I06 — Advanced revisit.** After learning the appropriate downstream algorithms, register a retrieval or resource-scheduling task with a documented workload and quality or correctness target. Link candidate selection, proof or explicit probabilistic guarantee, costs, independently derived reference and benchmark. Preserve data permissions and resource scope. Acceptance: exact and approximate results are not conflated, and the claim matches the evaluated environment. This is not an initial orientation blocker.

## 10. Mastery verification, remediation and progression

Mastery here means you can create and audit a trustworthy problem record without being told what to fill in. It does not require an advanced proof or benchmark at entry. Use the following seven checks. Every applicable check must have evidence; mark unassessed items pending rather than passing them automatically. Actual learner readiness scoring and remediation records belong to F13. The requirements below are proposed file-specific checks consistent with the shared module gate.

| Gate | Objective | Required observable evidence | Remediation if not met |
|---|---|---|---|
| G1 | LO1 | Explain ID, provenance, attribution, permission and evidence distinctions with a new example | Revisit §2–3; classify a source, attempt and artifact. |
| G2 | LO2 | Create a unique local record for an original and an authorized public task; record relevant source metadata | Recheck actual source and permissions; replace unknown fields with pending checks. |
| G3 | LO3 | Write an accurate own contract, source versus hypothetical constraints, difficulty basis and prerequisites | Re-read permitted specification; test boundary examples and resolve ambiguities. |
| G4 | LO4 | Preserve actual initial and later attempts with date/conditions, exposure and assistance labels | Reconstruct only verifiable history; perform a new attempt with notes from the start. |
| G5 | LO5 | Trace the current implementation, proof, costs and applicable tests to their exact evidence; explain limitations | Locate missing artifact or reverify current revision; use F02/F04/F05/F12 as appropriate. |
| G6 | LO6 | Demonstrate appropriate permissions and privacy decisions, with no unauthorized material in the packet | Remove or restrict material appropriately; resolve permission or choose an authorized task. |
| G7 | LO7 | Link actual learning evidence, an identified gap or next challenge, review date/milestone and a fresh independent reassessment | Use F15 and F13; select an unexposed task and collect independent evidence. |

At entry, complete G1–G6 for a small task at the depth already learned, and plan and subsequently document the G7 reassessment at the appropriate review milestone. Do not claim full mastery of this file until applicable independent evidence is collected. A simple correctness explanation and basic tests can satisfy the initial proof/test depth; advanced benchmarks are only required when relevant. If the supporting templates are not yet authored or a prerequisite is not yet learned, mark those dependencies pending and revisit rather than invent evidence. At later module gates, increase proof, cost and verification depth according to the owner's objectives. At the capstone, verify all applicable source, revision, independence and permission requirements.

Critical failures cannot be waived by a numerical score: unsupported independent-solve claims, fabricated execution results, unauthorized material, and mismatched evidence supporting a claimed verified solution must be corrected before that claim is accepted. A pending advanced task is not a failed beginner prerequisite, but a missing source permission can block the affected reuse regardless of algorithm quality.

### 10.1 Final self-review questions

1. Why is the problem ID different from the platform task ID and the attempt ID?
2. If you saw a solution yesterday and reconstructed it without help today, what kind of evidence did you produce?
3. If a public repository has no identifiable license, what can and cannot be inferred about reuse?
4. If two programs agree on 1,093 finite-domain inputs, what exactly can you claim?
5. When must an implementation revision invalidate a previous test or benchmark claim?
6. Why should a copied, licensed helper still be disclosed in an independent coding assessment?
7. What should happen when a previously authorized source disappears or changes its terms?
8. How can you avoid counting a practice-bank slot, a repeated attempt and a fresh independent solve as the same achievement?

Answer without looking at the worked record. Where your answer is uncertain, revisit the owning section and record the gap. Progress to harder practice only when the applicable evidence gates are satisfied; revisit this record at each module gate and during module 37/38 integration. This standard supports independent learning, responsible attribution and reproducible engineering decisions — it does not substitute for them.
