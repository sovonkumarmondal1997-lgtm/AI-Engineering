# Module 17 — Secure Python Coding: Completion Gate

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 17-Secure-Python-Coding  
**Baseline:** Python 3.13  
**Policy:** proposed module-level competency verification; approved stage governance and shared templates take precedence.

## 1. Purpose and decision boundary

This gate evaluates whether you can independently design, implement, test, debug and defend a small Python application that prevents untrusted inputs from reaching sensitive operations without appropriate controls. It measures demonstrated competence, not lesson attendance, file generation, copied code, a score or the absence of scanner findings.

Start with the [module README](README.md), follow the [project index](Projects/README.md) and use the [project specification](Projects/01-secure-file-and-command-validation-lab.md) as the authoritative local application contract. The [practice questions](practice-questions.md) and [sequencing roadmap](roadmap-Secure-Python-Coding.md) are scheduled supporting files; if unavailable, mark their availability pending and use the existing lesson assessments for preparation, not as a waiver of any approved requirement. Do not rewrite a lesson or project acceptance requirement to make this gate easier.

### 1.1 Learning outcomes

By completion you can independently:

- Identify assets, actors, input sources, authority boundaries, sensitive sinks, credible misuse and residual risks; explain the difference between validation, authorization and interpretation control.
- Design exact typed contracts, reject malformed or oversized inputs before expensive work, choose data-only formats and demonstrate that rejection does not cause unsafe effects.
- Use fixed file selectors, private roots, containment, exclusive creation and safe cleanup; explain the remaining link, race and durability risks.
- Prefer native APIs and restrict unavoidable subprocesses to a fixed benign operation, trusted executable and fixed argv with bounded waits; explain platform and resource limitations.
- Bind SQL values, allowlist identifiers, preserve authorization independently of SQL safety, manage transactions and close resources.
- Select established cryptographic mechanisms for their purposes, manage synthetic credential lifecycle and protect diagnostics; validate configuration before side effects.
- Design a fixed-destination HTTP policy, verify it offline and explain why real DNS, TLS, redirects, proxies and egress need additional controls.
- Interpret source and dependency scanner evidence, review package identity, origin, integrity and provenance, and recognize incomplete evidence.
- Build independent test oracles, isolate fixtures, reproduce defects, preserve regression tests, collect honest evidence, and defend changes without AI.

### 1.2 Scope and non-goals

The gate covers local application-level defensive engineering. It does not certify production security, penetration-testing competence, enterprise IAM, distributed transactions, cloud egress or cryptographic protocol design. M18 owns deeper production configuration precedence, idempotent jobs, retries, shutdown and runbooks; M20 owns advanced test architecture, coverage/mutation tooling, property-based testing, runtime matrices and advanced CI. Reuse foundational concepts where relevant without turning this gate into a second course.

## 2. Entry conditions and assessment setup

Complete the readiness diagnostic in the module README and record evidence for M06–09, M11 interface preview, M14 pathlib/subprocess/SQLite/network utilities and M15 serialization as needed; M16 interface boundaries support the project. Earlier programming fundamentals are assumed but never inferred from generated files. Missing prerequisites are BLOCKED; an unsuccessful diagnostic is NEEDS REWORK with a targeted revision plan.

### 2.1 Environment and safety agreement (mandatory)

- Use an approved Python 3.13 environment, unprivileged account, owned temporary workspace, synthetic data and fictional credentials only. Record OS, interpreter path/version, filesystem, SQLite version, pytest and all actually used library/tool versions.
- Review dependency approval, exact versions, transitive packages, authorized indexes or wheelhouse and hashes before installation. Use the setup in the module/project README. Never bypass certificate validation or use unapproved packages to clear a blocker.
- No arbitrary paths, executable selection, URLs, public endpoints, real credentials, unsafe object loading, production databases, deceptive package publication or exploit execution. Optional HTTP work is offline with MockTransport; mandatory HTTP lesson work is also offline. External advisory access for pip-audit is separately authorized and limited to approved dependency scope.
- Cap input, output and runtime according to each lesson and the project. No privilege escalation, unbounded fuzzing, uncontrolled concurrency, external scans or destructive cleanup. Use only workspace files you created. Stop if unexpected network access, leakage, scope expansion or unresolved cleanup occurs.
- Record setup commands, outcomes and restrictions. A virtual environment is dependency isolation, not a security sandbox. Do not claim a clean setup based on an already populated environment alone.

### 2.2 Assessment phases

| Phase | Required activity | Evidence / decision |
|---|---|---|
| 0 — readiness | Verify prerequisites, environment and authorization; plan work | readiness record and approved scope |
| 1 — lesson mastery | Complete all twelve lessons' actual mastery requirements, including independent exercises and regressions | L17 checklist and links to learner evidence |
| 2 — capstone | Independently implement the specified local application and extensions | A17/X17 acceptance records, code and tests |
| 3 — unseen assessment | Predict, implement tests, investigate defects and modify a requirement without AI | reviewer-selected synthetic cases and red/green evidence |
| 4 — defence | Explain mechanisms, code, tests and residual risks without relying on generated explanations | reviewer notes and observed competence |
| 5 — evidence review | Verify versions, scope, actual results, traceability and test integrity | reviewer disposition and remediation list |

Suggested scheduling (not time-based pass criteria): perform phases 1–2 during normal study; reserve a separate focused session of 90–150 minutes for unseen testing, change exercise and defence, with more time if necessary. Until evidence is actually reviewed, status is PENDING. Do not rush a security control to fit a timebox.

### 2.3 Assessment independence

Guided work is allowed during preparation. For independent first attempts, close AI coding tools, disable completion agents and do not look up complete solutions. Use approved API reference documentation if the reviewer permits it, and record what you consulted. For the defence, explain the code without notes or AI; the reviewer may ask you to locate and change it. If AI is used later for review, record accepted and rejected suggestions, inspect the diff and repeat the relevant assessment independently. Never upload private evidence or credentials to AI services. The reviewer retains a small set of unseen benign fixtures and expected outcomes until the assessment. There is no requirement to reveal chain-of-thought; explain your technical decisions and observable evidence.

## 3. Decision rules and status model

Use the following vocabulary per requirement and for the overall result. Evidence must correspond to the submitted source revision. A pass on a guided specimen or author-run test cannot be transferred to the learner.

| Status | Meaning | Next action |
|---|---|---|
| PENDING | Not yet attempted, evidence not submitted or review not performed | complete work or review |
| NEEDS REWORK | A requirement failed, an explanation was incorrect, evidence contradicted the claim or integrity/safety failed | stop unsafe work, reproduce, correct and reassess |
| BLOCKED | Required dependency/tool/platform capability, prerequisite or approval is unavailable, preventing verification | record blocker, owner, safe alternative if authorized and recheck |
| PASS | Applicable requirement actually demonstrated and reviewed, with limitations accurately stated | retain evidence for exact revision |
| N/A | Explicitly optional requirement not selected or condition genuinely inapplicable, with reviewed rationale | record scope; never waive a critical requirement |

A failed required check is not converted into BLOCKED just because repair is inconvenient. A skipped test is not PASS. Where both blockers and failures exist, retain all individual statuses; use NEEDS REWORK as overall disposition if a known unresolved failure exists, otherwise BLOCKED if any required evidence cannot be obtained, otherwise PENDING if evidence/review is outstanding, otherwise PASS. This is a proposed reporting convention, not a substitute for approved governance. An unsafe action stops the affected assessment immediately and requires documented review before resuming; an unresolved unsafe result prevents PASS regardless of any other results. No overall N/A for the module.

**Hard gates:** all applicable lesson mastery checks; A17-01–08; A17-09 reporting and actual required scanner mastery; X17-01/02/04/05; X17-03 optional-scope decision plus mandatory conceptual SSRF defence; independent change and regression; reproducibility; reviewed evidence; authorization and safety. No numeric average offsets any failure. A project optional extension does not waive the corresponding mandatory lesson. Formal curriculum freeze is a separate process; even a learner PASS does not freeze these files or certify production security.

## 4. Lesson-level competency and evidence matrix

Use the exact linked lesson's mastery section in full. This matrix is a minimum summary and traceability aid, not a shortened replacement for its exercise count, required tests, rubric or evidence requirements. Submit the lesson-specific packet with each row. For every row, describe the mechanism, show the learner's code and tests, independently explain failure evidence and limitations. Initial status of every row is PENDING. Follow the README’s twelve-lesson sequence: the roadmap’s shorter list omits 17.12, but the explicit schedule includes it. Introduce 17.08 early and revisit its full threat model after learning the later controls. No structural change is authorized.

| ID and lesson | Conceptual defence | Practical and verification evidence / revision focus |
|---|---|---|
| L17-01 [Untrusted input and injection risks](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md) | Sources, grammar vs data, authority vs validation, sink-specific control | Trace an unseen input; run guided checks and guard-removal regression; complete independent A/B/C, no-call/no-state-change and legitimate punctuation; revisit first boundary if rejected inputs reach sinks. |
| L17-08 [Threat modelling small Python services](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/08-threat-modelling-small-python-services.md) | Assets, actors, data flow, trust boundaries, prioritization, control/test linkage and assumptions | Submit diagrams, threat register, test mapping, guided and independent work per lesson; revise model after later controls; defend one changed assumption and residual risk. |
| L17-10 [Trust boundaries and resource exhaustion](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/10-trust-boundaries-resource-exhaustion-and-input-size-limits.md) | Byte vs character budgets, bounds before parse, bounded processing vs hard isolation | Demonstrate exact limits and limit+1, short reads, malformed input, no parser invocation on oversized data; complete required independent work and regression; record bounds and remaining CPU/memory assumptions. |
| L17-02 [Unsafe deserialization](SC02-Unsafe-Data-Files-Commands-and-Database-Access/02-unsafe-deserialization.md) | Reconstruction behavior, data-only parsing vs unsafe object loading | Strict JSON schema, unsupported format rejected before loader, duplicate/malformed/wrong type/size tests, subsequent valid request, independent A/B and C or D defence as lesson requires; no unsafe loads. |
| L17-03 [Path traversal and safe file handling](SC02-Unsafe-Data-Files-Commands-and-Database-Access/03-path-traversal-and-safe-file-handling.md) | Fixed selection, containment, links, permissions and TOCTOU | Private fixture and real static outside-link rejection, no content access, exclusive creation/no overwrite, bounded reads, partial-write cleanup and recovery; complete required A–D work; blocked if link test cannot be verified. |
| L17-04 [Shell and subprocess injection](SC02-Unsafe-Data-Files-Commands-and-Database-Access/04-shell-and-subprocess-injection.md) | Shell grammar vs argv, target option interpretation, environment/cwd, least privilege | Exact trusted interpreter and argv, no child for rejected action, actual fixed child, simulated failure/timeout/cleanup evidence and independent exercises; distinguish child timeout from hard deadline. |
| L17-09 [Parameterized SQL and safe local database access](SC02-Unsafe-Data-Files-Commands-and-Database-Access/09-parameterized-sql-and-safe-local-database-access.md) | Value binding vs identifiers, row authority, transaction vs connection lifecycle | Real temporary SQLite, punctuation preserved, unknown sort rejected, owner isolation and rollback/closure verified from actual state, independent exercises; parameterization alone does not authorize a row. |
| L17-05 [Secrets, tokens and cryptography basics](SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md) | Entropy, hashing, MAC, encryption, signatures, password hashing, rotation/revocation | Use lesson-approved libraries on synthetic data, verify actual primitive and credential-lifecycle behavior, independent tasks and failure tests; no custom crypto, no real token or timing-security claim. |
| L17-11 [Secure configuration and secret-redaction tests](SC03-Secrets-Cryptography-and-Secure-Configuration/11-secure-configuration-and-secret-redaction-tests.md) | Fail-closed startup, public projection, omitted secrets, limitations of redaction | Invalid config before adapter, validated env snapshot, safe repr/errors/stream/file diagnostic checks; approved event present and sentinel absent; exercise independent variants, real CLI where lesson requires. |
| L17-06 [SSRF and safe HTTP clients](SC04-Network-Request-Security/06-ssrf-and-safe-http-clients.md) | Destination authorization, DNS changes, IP policy, redirects, proxies, TLS, timeouts and bounded response | Actual offline MockTransport tests with fixed destinations, rejected calls zero, no redirect follow, size boundaries and response closure, simulated failures and independent tasks. Explain no live network guarantee. |
| L17-07 [Static analysis with Bandit and pip-audit](SC05-Security-Scanning-and-Dependency-Supply-Chain/07-static-analysis-with-bandit-and-pip-audit.md) | SAST/AST vs SCA/advisory matching, severity/confidence, exclusions, unknown vulnerabilities | Source remediation and offline evidence-gate tests, independent exercises, **both actual tools** on approved scope with versions, reports and triage; synthetic results never substitute; missing tools/advisories BLOCKED. |
| L17-12 [Dependency confusion, typosquatting and trusted package indexes](SC05-Security-Scanning-and-Dependency-Supply-Chain/12-dependency-confusion-typosquatting-and-trusted-package-indexes.md) | Name normalization, origin policy, resolver differences, integrity vs provenance, update review | Fictional manifest tests, actual local benign-wheel pip dry-run correct and incorrect hashes, independent A–D work and changed dependency requirement; no deceptive publication or live multi-index experiment. |

**Lesson record (repeat for all twelve):** lesson ID and revision; completed mastery checklist item IDs or quotations; independent exercise locations; source and test versions; exact commands and actual outcomes; specific regression evidence; mechanisms explained; safety scope and remaining assumptions; reviewer/date/status; corrective action and next assessment. If a lesson lists a rubric or stricter requirement, preserve it. Do not combine all test counts into a single score; a combined count would obscure overlap and missing cases.

## 5. Integrated project gate

Implement the project yourself. The full specification, interface contracts, fixture definitions, milestones and test plan remain in the project brief. The core accepts only the approved `daily` ID mapped to `daily.json`, input at most 128 bytes, JSON quantity exactly integer 0–100 (not bool), fixed `health` process, approved capability selection and fixed output using exclusive creation. No arbitrary destination, path, executable or user-generated command. The brief's `publish` operation is a specified addition; no overwrite and no output on invalid input. Do not change these baseline contracts except in a separately reviewed change exercise.

### 5.1 Acceptance tracker (all original IDs retained)

| ID | Mandatory evidence and independent oracle | Initial state |
|---|---|---|
| A17-01 | Actual valid report read; quantity 0, 7, 100 exactly returned; correct type and no unintended write | PENDING |
| A17-02 | Unknown ID/action or unauthorized operation rejected before protected file/process sink; spy proves zero calls; malformed CLI creates no workspace | PENDING |
| A17-03 | Private fixture static symlink points to owned sibling/outside synthetic file; reject before content reader, outside bytes unchanged; platform inability is BLOCKED, not silently skipped | PENDING |
| A17-04 | Valid 127/128 byte fixtures accepted, 129 rejected before parser; verify lengths independently, not via application oracle | PENDING |
| A17-05 | Real fixed benign child, exact trusted argv, shell disabled, controlled environment/cwd, two-second timeout policy; simulated failure/timeout with honest scope, cleanup | PENDING |
| A17-06 | Real local SQLite bound apostrophe literal, rollback after controlled failure, state verified with fresh connection, connection closure; separate authority reasoning | PENDING |
| A17-07 | Synthetic sentinel absent in reviewed streams/log file and approved event present; negative cases and exception handling; no raw payload | PENDING |
| A17-08 | Revised data flow and threat register with assets, boundaries, assumptions, controls, test IDs, residual risks, owner and review; defend changed assumption | PENDING |
| A17-09 | Actual scan reports and triage, or explicit blocker; reporting and execution are separate dispositions; required lesson scanner mastery not waived | PENDING |
| X17-01 | Exclusive fixed output; preserve existing bytes, reject malformed input without publish; actual filesystem evidence | PENDING |
| X17-02 | Inject safe write failure, prove partial owned output cleanup and state; unresolved cleanup stops/blocks; no blind retry; subsequent valid request | PENDING |
| X17-03 | Optional project HTTP MockTransport exercise or reviewed not-run rationale; mandatory SSRF defence and L17-06 still required | PENDING (optional implementation) |
| X17-04 | Explicit input checks in targeted runtime invocation with `python -O`; meaningful independent regression fails before fix and passes after | PENDING |
| X17-05 | Reproducible setup from clean approved environment, dependency origins, safe runbook, commands, independent defence | PENDING |

For X17-03 record N/A only for the optional implementation; retain separate PASS/PENDING/NEEDS REWORK/BLOCKED for the required SSRF reasoning and lesson evidence. For A17-09 record `reporting status` and `Bandit execution status` and `pip-audit execution status` separately. An accurately recorded blocker can satisfy reporting but cannot make the execution or module gate PASS. Report all unresolved findings, including review owner, expiry and authorized scope of exceptions; no unapproved suppression or silently accepted vulnerability.

### 5.2 Required test architecture and correctness proof

Use pure policy unit tests, isolated local integration tests (real temporary files, database, fixed child, log sinks), CLI tests and focused adapter contract tests. Choose a test double only for the external boundary or a hard-to-trigger failure; do not replace the validator or the effect being claimed. Fixture setup/teardown must isolate state using temporary directories and scoped patching, restore environment and close connections/streams. Keep test IDs stable and record any added/deleted tests and reasons. Use parametrization for boundary and invalid cases with independently derived expected values. Tests arrange, act and assert; verify exception type/code and no effects, not just that an error occurred.

| Verification dimension | Required observable checks |
|---|---|
| Normal | authorized request yields exact expected result; legitimate apostrophe/Unicode as appropriate; fixed child and valid file, approved log event |
| Boundary | 0/100 quantities, -1/101 invalid, bool invalid; independent byte counts; 127/128/129; exact response limits in HTTP lesson |
| Invalid and unauthorized | unknown selector, unauthorized capability, wrong fields/type, malformed data, unsupported format; no protected sink invocation, no output or state mutation |
| Failure | injected read/write/start/timeout/transaction/log failure where contract specifies; expected safe error, no disclosure, closure or documented cleanup blocker |
| Recovery | inspect actual state via fresh reader/connection; subsequent valid request; no overwrite; no implicit retry of an effectful operation |
| Invariants | rejected request implies zero unauthorized effects; valid result respects schema/range; existing output remains unchanged; no sentinel in exercised sinks and non-vacuous event test |
| Contracts | public behavior, adapter inputs/outputs and exception mapping; fixed argv exactness, bound SQL, allowed log fields; caller-supplied authority never silently trusted |

Do not equate `assert` in application validation with test assertions: optimized Python can remove assertions, so exercise explicit rejection under `-O` with a direct program invocation, not a blanket optimized pytest run. A controlled mutation is a test-effectiveness check, not a comprehensive mutation-analysis score. Coverage if already available can point to missing branches; never change exclusions or delete tests to raise a number. A skip, xfail, xpass, collection error or absent test needs explanation; a critical behavior without evidence remains unresolved. Passing test counts are observations about the executed cases, not the percentage of security achieved.

## 6. Required independent assessment (reviewer-controlled)

### 6.1 Unseen scenarios

Reviewer selects harmless synthetic variants within the approved contract; exact cases and expected answers are not published before the attempt. Include an unseen invalid ID, malformed JSON, new synthetic sentinel and existing-output case, plus at least one additional reviewer-selected benign variant. No exploit strings against real systems. Each case requires: identify boundary; predict typed outcome and exact protected effects; write independent test; run and inspect state; explain actual vs expected; correct if necessary and rerun. Reviewer checks the expected values were not generated from the implementation. A no-call spy must also have a positive control demonstrating it observes the real adapter call; a sentinel test must verify the sink was exercised. Do not lower expectations after observing a failure.

### 6.2 Changed requirement exercise (from project brief)

In a disposable branch of your own project, change the maximum quantity from 100 to 75, preserving the byte limit, selectors and authorization. Write the revised contract and independent 74/75/76, wrong-type and no-output-on-failure tests first. Show the old implementation fails the new requirement for the expected reason. Then implement a minimal change, rerun the focused and full relevant tests, explain whether downstream invariants changed, and revert the branch or document the reviewed revision separately. The original baseline acceptance remains evaluated against 0–100; do not overwrite the curriculum or silently revise acceptance criteria. Record before/after source and test revisions, actual commands, state observations and reviewer disposition. No solution is supplied.

### 6.3 Defect reproduction and regression

Select a real observed defect or a bounded instructor-selected deliberate defect in a disposable copy. Do not run weakened controls on any non-synthetic target. Record symptom, minimal reproduction, exact fixture, expected result, actual result, stack trace or safe exception code, first incorrect boundary, root-cause hypothesis and evidence. Use M09 debugging tools where useful: inspect call stack and values without disclosing secrets, set a breakpoint in the isolated function or adapter, distinguish root cause from downstream error. Create/retain a meaningful test that fails for the intended reason. Repair only the cause, show targeted red-to-green, restore any deliberate mutation, rerun complete affected suites and verify test integrity against revision or digest. Record skipped cases and cleanup. If failure was caused by environment/configuration, classify it separately and reproduce under the approved setup; do not claim code remediation from an environment fix. Reviewer checks that no safety checks, assertions, fixtures or test discovery rules were weakened.

### 6.4 Oral or written technical defence (mandatory)

Use the fourteen prompts in project brief §9.3 and lesson mastery requirements. Reviewer can choose follow-up questions to verify understanding; all core competencies must be evidenced. At minimum explain:

1. Draw the asset and data-flow diagram and identify authority, input boundaries, first sensitive sink and control placement; demonstrate why allowlisting is not authentication.
2. Distinguish length, type, format, range, schema and semantic validation; why is bool special; why reject before parse; why is unsafe object reconstruction different from data-only parsing?
3. Explain static containment vs hostile directory races, symlinks/hard links, TOCTOU, exclusive creation, partial-write cleanup and why no crash-durability guarantee follows.
4. Defend fixed executable/argv, environment/cwd and bounded execution, why shell=False is insufficient with arbitrary arguments and why output capture is not a hard memory bound.
5. Show parameter binding vs dynamic identifiers, transaction rollback vs connection closing and separate row authorization; defend the fresh-state oracle.
6. Compare token generation, password hashing, ordinary hashing, HMAC, encryption and signatures; explain rotation/revocation and why synthetic secrets and safe logging are necessary.
7. Explain fail-closed configuration, omission at source, safe exception mapping, and why a passing sentinel check does not prove all diagnostic channels safe.
8. Explain SSRF, fixed-destination policy and no-follow redirects; describe remaining DNS/rebinding, TLS, proxies and network egress limitations without attempting live probes.
9. Explain SAST versus SCA, incomplete report signals and tool scope, origin policy vs version pins vs digests vs authenticated provenance, and safe dependency updates.
10. Explain test choice, fixture and adapter isolation, a concrete red/green regression, the independently derived expected value, skipped checks, and residual risk with an actionable mitigation.

Evaluate each response on mechanism correctness, concrete evidence, assumption awareness and ability to revise independently. Incorrect critical reasoning requires revision and an unseen variant. Definitions alone are insufficient; no numerical score is required and no weighted average can compensate for a failed hard gate.

## 7. Security, production and advanced verification boundaries

The generic completion-gate requirements span several modules. The following competency decisions preserve Module 17 scope rather than silently adding new advanced modules or waiving relevant fundamentals.

| Competency | Required at this gate | Optional / deferred scope |
|---|---|---|
| Production configuration | Validate required values/types/ranges before work, secure defaults, public config projection and safe startup errors | M18 owns complete precedence and broader configuration operations |
| Logging/observability | Allowlisted event fields, severity appropriate to result, safe exit/error contracts from project, synthetic sentinel across exercised sinks, record observed limitations | Metrics, correlation architecture, distributed tracing in later work |
| Idempotency/recovery | Explain repeated read/health vs repeated publish (exclusive creation rejects existing target); demonstrate unchanged state, rollback, cleanup and no blind retry | Full idempotent batch job, atomic replacement vs durability, backoff/jitter, graceful shutdown M18; no exactly-once claim |
| Resource management | Bounds, owned directory, closure, fixed child timeout, no unbounded loops or network, actual cleanup evidence | OS hard limits, process-tree sandboxing, concurrency, profiling/benchmarking later |
| Test architecture | Unit/integration/CLI, fixture isolation, scoped mock/spy, independent contract and invariant cases | Advanced pytest plugins/hooks, snapshot/golden-file management and sophisticated test architectures M20 |
| Coverage and mutation | Inspect missing critical cases; one controlled defect with intended failure and restored run; if measuring coverage, report scope/exclusions, distinguish line vs branch and no security guarantee | Optional actual coverage tool report if approved; full mutation tool and mutation score M20; no arbitrary percentage cutoff |
| Property/invariant verification | State rejection/no-effect, range and preservation invariants, demonstrate representative deterministic cases | Hypothesis, shrinking and bounded generated-input campaigns M20; no requirement to fuzz |
| Contract testing | Interface and exception contracts, exact arguments, effects and adapter ownership | Consumer-provider contract frameworks later |
| Runtime compatibility | Record actual OS/interpreter/tool versions and supported capability; run on Python 3.13, distinguish unsupported platforms and skipped cases | Additional runtime matrices, tox/Nox only if approved, no universal compatibility claim |
| CI and triage | Explain proposed fail-closed local/CI gate: collect tests, run required suite, inspect status/report, evaluate scanner completeness and stop on failure; record actual commands and statuses | Hosted CI workflow and advanced matrices M20, optional actual CI if authorized; configuration is not execution |
| Dependency upgrade | Review approved origin, pins, transitive closure, known advisories, test regression and rollback plan | Actual package update/install beyond approved exercise, registry infrastructure and full provenance verification later |

Optional evidence cannot replace any required lesson or project check. If a reviewer adds an advanced requirement under approved stage governance, record that policy source explicitly and verify it before claiming PASS.

## 8. Reproducibility, evidence and reviewer workflow

### 8.1 Local run procedure

Follow the approved setup in the linked README and project specification. In an owned workspace with approved dependencies already installed, collect and execute the learner's actual tests:

```bash
python --version
python -m pip --version
python -m pytest --version
python -m pytest --collect-only -q
python -m pytest -q
```

These commands are proposed learner actions, not observed learner results. Execute from the project directory using the activated approved interpreter. Record the actual exit status for each command using the appropriate shell, plus collection and outcome counts; pytest exit code 5 (no tests collected) is not a passing suite. Record error/skip/xfail/xpass counts, warnings and reason for any collection mismatch. Keep raw evidence private; use sanitized excerpts in the submission. Run targeted regression by reviewed node ID and then the full affected suite. Execute `-O` checks according to the actual learner interface in the project, not with made-up node names. Use the project brief's separately approved scanner instructions; record actual tool versions, configuration, scope, timestamps, status, report omissions and reviewed disposition. Do not attempt installation from unapproved sources or run audit commands that would resolve untrusted dependencies. No actual command output is supplied as learner evidence.

### 8.2 Evidence packet checklist (all mandatory unless stated)

- Learner identifier (non-sensitive), reviewer, assessment date, source revision, test revision, lesson mastery packet links and prerequisites.
- Environment/approval record, exact interpreter/OS/SQLite/pytest versions, installed dependency origins/hashes and clean setup log. Tool acquisition/advisory limitations, optional scope decisions.
- Data-flow diagram, threat register, architecture decision record, security checklist, control-to-test matrix, reviewed contract and implementation README.
- Test plan with normal, boundary, invalid, unauthorized, exception, recovery and invariant cases; exact commands, observed exit status, collection/pass/fail/error/skip/xfail/xpass counts, independent expected values and actual results.
- Positive and negative effect evidence, fixture byte lengths/digests, real versus simulated scope, child/connection/stream cleanup, preserved outside/existing file state, sanitized safe log excerpt and non-vacuous sentinel test.
- Reproduction and regression packet with source/test diff, intended failure, restoration and full rerun; changed-requirement branch and final baseline verification.
- Bandit and pip-audit evidence with scope, versions, omissions, triage, reviewed fixes/exceptions or explicit blockers; dependency-origin and local hash experiment record.
- Operational runbook: setup, normal invocation, safe errors, failure diagnosis, stop conditions, cleanup and restoration; known limitations, untested environments, unresolved risks with responsible owner.
- Unseen assessment and defence notes, AI usage declaration/diff review, reviewer decisions, remediation and re-evaluation history.

Use existing approved test-plan, security checklist, architecture decision, project README and completion evidence templates when available. The following local forms are proposed fallback records, not approved shared templates. Do not fabricate results to fill blank cells; do not include credentials, private filesystem paths or sensitive logs in shared evidence. A digest helps identify a revision, not prove authenticity.

### 8.3 Record for each gate or acceptance item (copy for every required item)

| Field | Learner / reviewer entry |
|---|---|
| ID / requirement / contract revision | |
| Lesson or project test ID / document link | |
| Source and test revision or digest | |
| Date, environment, approved tool version | |
| Fixture and independently derived oracle | |
| Exact command or documented observed review activity | |
| Expected / observed outcome (separate) | |
| Exit status, collected/pass/fail/error/skip/xfail/xpass | |
| Actual vs mock/simulated; effects checked | |
| Scope/permissions, cleanup and residual risk | |
| Status and reason / reviewer / date | PENDING |
| Remediation owner / next check | |

### 8.4 Final decision record (blank initial state)

| Gate | Evidence reference | Status |
|---|---|---|
| G17-01 prerequisites and safety | | PENDING |
| G17-02 all 12 lesson mastery packets | | PENDING |
| G17-03 A17-01–08 project acceptance | | PENDING |
| G17-04 A17-09 reporting and actual required scanner mastery | | PENDING |
| G17-05 X17-01/02/04/05 and X17-03 scope/defence | | PENDING |
| G17-06 independent unseen tests and change exercise | | PENDING |
| G17-07 debugging, regression, test integrity and independent defence | | PENDING |
| G17-08 reproducibility, cleanup, reviewed evidence, unresolved risk disposition | | PENDING |

**Overall learner status:** PENDING — no learner execution evidence submitted or assessed in this document.  
**Reviewer and date:** unassigned / unrecorded.  
**Evidence revision:** unrecorded.  
**Formal curriculum freeze:** separate decision; not inferred.  
**Progression authorization:** pending approved review.

## 9. Remediation, reassessment and progression

### 9.1 Targeted revision routes

| Observed gap | Return to | Reassessment |
|---|---|---|
| Unknown input reaches sensitive sink or authorization reasoning fails | L17-01/08/10, project policy | unseen invalid selector, positive control and actual no-effect evidence |
| Parser accepts malformed/wrong type/oversized input | L17-10/02 | independent exact-byte and schema boundaries, parser spy, subsequent valid request |
| File escapes trusted root, overwrites or leaves unexplained partial state | L17-03, X17-01/02 | safe isolated symlink fixture, existing bytes, injected failure and cleanup; stop if unsafe |
| Unsafe command selection or child failure | L17-04 | exact argv and no-call checks, bounded actual fixed child, safe simulated failure |
| SQL punctuation, row policy or rollback incorrect | L17-09 | actual temporary DB, separate authorized rows and fresh-state oracle |
| Credential mechanism, configuration or diagnostic leakage | L17-05/11 | synthetic-only primitive, startup and fresh sentinel tests across actual sinks |
| Destination policy or response contract unclear | L17-06 | fixed mock destination, rejected request no transport, bounded stream/closure and defence |
| Scanner incomplete or package origin/integrity unverified | L17-07/12 | authorized real scans or retain blocker; local benign artifact hash experiment and independent review |
| Regression weak, evidence inconsistent, or cannot explain code | M09, relevant lesson and §§6–8 | reproduce, preserve oracle, new independent variant and complete affected suite |

### 9.2 Reassessment procedure

1. Record the precise failed or blocked ID, observed result, required result, scope and owner. Stop any unsafe activity and protect evidence; if real secret exposure occurs despite the scope, follow authorized incident handling, revoke/rotate through the proper owner, do not reproduce exposure.
2. Diagnose whether the cause is conceptual, implementation, test oracle, environment, approval or evidence integrity. Revisit the mapped lesson and relevant prerequisite, not every module indiscriminately.
3. Write an independent regression or update the environment/approval record. A test oracle changes only for a documented reviewed requirement change, not to hide a defect.
4. Correct the root cause in the owned workspace. Rerun the targeted case, all affected critical checks and full relevant suite. Reverify state, cleanup, test discovery, scanner scope and dependency evidence where affected.
5. Reviewer selects a new unseen benign variant and requires independent explanation. Append original and reassessed outcomes with revisions; do not erase failures or treat a blocker as a pass. Update residual risks and next actions.
6. If environment capability is unavailable, keep BLOCKED until equivalent evidence is actually demonstrated under an authorized reviewed environment and approved governance permits it. No inferred results. A reviewer records final disposition.

### 9.3 Completion and progression decision

Only record module PASS after all mandatory rows, all lesson-specific requirements, independent evidence and actual scanner mastery are reviewed, optional scope decisions are documented, no unsafe unresolved effects or unapproved exceptions remain, and approved governance permits progression. A successful guided run, course attendance, generated documentation, green limited suite, a coverage target or clean scan alone cannot satisfy this decision. A reviewer must verify the evidence, not merely the learner's claim. Review remaining risks in the stated local scope; mitigation and assumptions are part of the assessment, not a promise of zero risk.

On PASS, transfer the reviewed threat model, validation/diagnostic policies, bounded-failure assumptions and regression evidence to M18 — Production Habits for Python Programs; do not start the next module solely because this file exists. For PENDING, BLOCKED or NEEDS REWORK, follow the remediation route, obtain the necessary approval and repeat affected checks. Further learning may be arranged by the authorized curriculum owner, but it does not change the recorded status. Formal freeze and project acceptance remain distinct from module learner mastery.
