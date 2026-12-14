# Module 22 — Completion gate: Packaging, Distribution and Publishing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**File:** `completion-gate.md` — module root  
**Scheduled position:** 58/77 (category), 16/18 (module).  
**Purpose:** Evidence-based competency verification, not another theoretical lesson.  
**Baseline:** CPython 3.13, local pure-Python distribution; additional targets require their own evidence.  
**Status:** Provisional assessment framework; no learner results or formal freeze are assigned here. Reconcile with approved shared standards and stage governance when available.

## 1. Purpose, scope and decision boundaries

The purpose of this gate is to determine whether you can independently turn reviewed Python source into an installable distribution, prove that the installed artifact satisfies its consumer contract outside the checkout, explain compatibility and trust boundaries, and reject and recover from a defective release candidate. Your evidence must follow the exact artifact, not just the source code or distribution name.

Begin with [module orientation](README.md), then follow the [module roadmap](roadmap-Packaging-Distribution-and-Publishing.md) and [project guide](Projects/README.md). Use the [project specification](Projects/01-build-and-install-a-local-wheel.md) as the authority for the project contract, milestones B1–B5, tests T01–T17, and release checks M01–M18/C01–C08. Use [practice questions](practice-questions.md) for recall and revision once delivered. The roadmap and practice question files are pending at this revision; their absence must be recorded, not treated as a pass. No new curriculum files are required by this gate; use your separate approved project/evidence workspace.

Distinguish these decisions throughout:

| Decision | Meaning | Does not establish |
|---|---|---|
| Guided reference result (`LOCAL_FIXTURE_PASS`) | Track A fixture passes its local verification | Independent implementation or project acceptance |
| Project decision (`LOCAL_ACCEPTED` or `HOLD`) | Track B meets the project contract and applicable release checks, or must be held | Module-wide mastery or external release authority |
| Module competency decision | Independent evidence satisfies this gate and proposed rubric | Formal curriculum freeze or production readiness |
| Curriculum finalization/freeze | Authorized review of all original module files and outstanding mandatory requirements | That the learner passed |
| External release | Separate authorized process; **HOLD for this module** | Implied permission from any local pass |

The local gate is deliberately attainable without a corporate index, cloud account, GPU, paid service, remote CI, real OIDC or PyPI/TestPyPI upload. Do not interpret this as a waiver of evidence required for an actual intended target. A venv separates Python environments, not hostile code. Only build reviewed source and approved dependencies; use synthetic data and disposable least-privilege workspaces. Stop if a tool would contact an unauthorized service, reveal credentials, or mutate unrelated files.

## 2. Entry conditions and assessment protocol

Before starting, retain the following evidence, or record the gap and revisit its owner:

| Owner | Required readiness demonstration |
|---|---|
| Computer Fundamentals | Identify executable, cwd, paths, permissions, processes, exit status and safe local Git usage. |
| C01/C02 (06–07, 14–15 as relevant) | Implement a function and CLI with explicit error behavior, handle paths, metadata, archives and hashes safely. |
| Module 08 | Explain import versus distribution, `src/` layout, venv, dependencies, `pyproject.toml`, lock and tool configuration. |
| Module 09 | Create an independent oracle with normal, boundary and invalid-input cases; debug a failing test. |
| Module 16 | Identify public API, dependency direction, extension contract, error contract and a justified ADR. |
| Modules 17–18 | Review package origin, secrets, allowed operations, logs and failure/recovery conditions. |
| Module 24 bridge | Distinguish interpreter version, package metadata eligibility and observed compatibility. |

Study order: SC01 (01, 02, 12), SC02 (03, 04, 08), SC04 (09, 10) before SC03 (05, 06, 07, 11), then integration. Follow this order for remediation rather than interpreting file-generation positions as study prerequisites.

### 2.1 Assessment stages

1. Complete all twelve lesson mastery activities; retain actual success, failure and independent work evidence. The mapping in §3 is an index, not a replacement for each lesson's own acceptance conditions.
2. Reproduce Track A using the reviewed project reference. Record your actual result, not the author's historic logs. Predict the expected contract before running the driver. A copied runner is a learning rehearsal, not an assessment of original implementation.
3. Implement Track B independently (the Module 08 project or the specified fallback), retaining the five milestones. Declare the fallback if used. Do not silently replace its requirements with Track A's doubling function.
4. Freeze the independent expected results and protected test baseline; assess theory closed-book, then run the practical tasks with official documentation and local tools allowed, but no AI-generated solutions or copied reference driver. Record date, allowed resources, assessor and any accommodations. Use self-review if alone; do not claim peer review.
5. Review and record each check against immutable candidate identity. Perform the independent technical defence in §7, score the rubric in §8, apply the vetoes in §9, remediate and reassess before progression.

There is no mandatory time limit in the supplied rubric. Take breaks and work in small sessions. A slower independent diagnosis is preferable to a quick copied answer. Missing infrastructure is not evidence of incompetence, but it is also not a successful test. Do not install new tooling merely to turn a blocked row green; use authorized equivalent evidence only if it genuinely tests the same requirement.

## 3. Twelve-topic competency map

For every row record a lesson evidence identifier, independent prediction and explanation, actual positive and negative result, and a remediation reference if needed. Assess the topic at its local instructional scope; optional hosted operations are not mandatory. A question-only explanation cannot replace an applicable practical task.

| ID and lesson | Required theory / reasoning | Required practical evidence and minimum acceptance |
|---|---|---|
| K01 — [22.01 Build backends and PEP 517](SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md) | Identify frontend/backend, build requirements, runtime requirements, hook roles and isolation limits. | Build local artifacts; identify a missing or incorrect build requirement/backend and recover. Record actual build mode; do not claim isolated build without evidence. |
| K02 — [22.02 Wheels, sdists and compatibility](SC01-Build-Systems-Distribution-and-Compatibility/02-wheels-sdists-and-binary-compatibility.md) | Explain source vs built distributions, tags (Python/ABI/platform), metadata, archive integrity. | Inspect exact wheel and sdist; demonstrate rebuild from sdist and compatible install; reject a deliberately incompatible or corrupted local artifact with evidence. |
| K03 — [22.12 Version and dependency constraints](SC01-Build-Systems-Distribution-and-Compatibility/12-pinning-supported-python-versions-and-dependency-constraints.md) | Distinguish `Requires-Python`, dependency specifiers, constraints, markers, extras, dev groups and application lock vs library declaration. | Show eligible/ineligible version or marker decisions; resolve a local dependency case, test minimum and representative newest eligible dependencies when available, and show a genuine incompatible case. Simulated target eligibility is not an actual interpreter test. |
| K04 — [22.03 Entry points and console scripts](SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md) | Trace metadata to installed launcher, callable, output and exit status; distinguish direct and module execution. | Clean install; inspect entry-point metadata, run installed command and module invocation from another directory; diagnose broken target and restore. |
| K05 — [22.04 Plugin architectures](SC02-Entry-Points-Plugins-and-Package-Organization/04-plugin-architectures-with-entry-points.md) | Separate discovery, approval, load, contract validation and execution; explain why plugin execution is not sandboxed. | Use only locally reviewed plugins; show approved discovery/load and rejection of missing, incompatible or duplicate plugin; show that rejection occurs at the expected boundary. |
| K06 — [22.08 Namespace packages and monorepos](SC02-Entry-Points-Plugins-and-Package-Organization/08-namespace-packages-and-monorepos.md) | Separate import namespace, independently versioned distribution, repository and workspace; justify simpler layout. | Demonstrate multiple local namespace portions, a shadowing or dependency-removal failure and repair; explain workspace lock/versioning implications without claiming a workspace was executed if it was not. |
| K07 — [22.09 Private indexes](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md) | Distinguish index access from trust, explain tool-specific candidate selection, source policy and dependency confusion. | Reproduce controlled local competing-source selection and approved-source rejection/selection; record origin/digests for the closure. Keep competing artifact unexecuted; no live index collision. |
| K08 — [22.10 SBOM and license compliance](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/10-sbom-and-license-compliance.md) | Distinguish component inventory, dependency graph, provenance, license metadata, vulnerability results and rights decisions. | Reconcile declared/resolved/installed dependencies; show scoped inventory, relationship and license/notice evidence; reject missing/unknown material information. Validate against the selected schema when available; otherwise identify the unvalidated format or local profile. |
| K09 — [22.05 Publishing](SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md) | Explain build, validation, authorization, upload and retrieval as separate operations; distinguish TestPyPI, PyPI and private index. | Rehearse local staging and consumer retrieval of exact bytes, reject unauthorized destination/duplicate or corrupt candidate. No real uploads. |
| K10 — [22.06 Trusted Publishing and signed releases](SC03-Publishing-Release-Automation-and-Verification/06-trusted-publishing-and-signed-releases.md) | Explain OIDC identity exchange, authorization, digests, signatures, provenance and attestation trust separately. | In a trusted local fixture verify a signed statement and artifact using an approved signer, reject changed bytes or wrong identity. If cryptographic tooling unavailable, mark actual signature verification blocked, not replaced by a plain hash. No real identity exchange or attestation claim from simulation. |
| K11 — [22.07 Versioning and release automation](SC03-Publishing-Release-Automation-and-Verification/07-versioning-changelogs-and-release-automation.md) | Explain SemVer policy vs PEP 440 version semantics, tag vs commit vs artifact identity, version/changelog and promotion. | Create reviewed local release revision/version record, reject mismatch or regression, verify retained artifact recovery and a corrected candidate with new identity. |
| K12 — [22.11 Build/install/smoke checklist](SC03-Publishing-Release-Automation-and-Verification/11-build-install-smoke-test-and-release-checklist.md) | Explain scope of metadata, import, CLI, dependency and functional checks and why none suffices alone. | Prove exact installed wheel outside checkout, capture normal/error behavior, reject a plausible defective distribution and rerun checks on recovery. |

For K05 and K06, the evidence may come from their separate lesson exercises. A simple single-package Track B need not implement a plugin host or monorepo merely to satisfy a topic count. K03 and K07 may use the controlled synthetic dependency fixtures from their lessons, with an independent variation. K08 requires a reconciled scoped inventory even when an official SBOM generator is unavailable. Do not invent dependencies to fill the inventory. The appropriate no-runtime-dependency evidence is the actual declaration, install and inventory reconciliation.

## 4. Mandatory module integration gates

The following G-identifiers are local assessment indices. They consolidate, not replace, the project M-identifiers. All applicable checks are mandatory for module mastery. For each G-row, mark Pass only when the cited evidence satisfies the stated requirements; use a separate status for every unresolved subcheck. All learner statuses are initially **Not run**. The project checklist retains its exact requirements; if a project requirement is more specific, follow it as well.

| Gate | Evidence required to pass | Project cross-reference |
|---|---|---|
| G01 — Readiness and scope | §2 prerequisites demonstrated, approved tool/source plan, safe workspace, no unapproved operations, twelve lesson records. | M01 |
| G02 — Independent design | Track B requirements, API/CLI contract including exceptions and invalid inputs, version policy, ADR (context/alternatives/consequences/validation), source layout and small reviewable changes. Explain when a simple regular package is sufficient. | M02, M03, M04 |
| G03 — Build and source identity | Clean reviewed snapshot or Git revision; source digest record; approved frontend/backend and build inputs; actual logs for sdist and wheel built from sdist. Record isolated or non-isolated mode; fresh output location, no stale artifacts. | M03–M05 |
| G04 — Artifact inspection | Actual names/version, metadata, required payload, compatibility tags, Python range, dependency declarations, license files and entry points; validate internal `RECORD` and independently compare external SHA-256 against retained expected manifest. | M06–M08 |
| G05 — Clean installed consumer | New environment without source imports or undeclared dependency inheritance; explicit consumer interpreter and unrelated cwd; exact wheel digest tied to install report; import origin and installed distribution identity; real launcher and module execution with recorded output/errors/status. | M09–M11 |
| G06 — Dependencies and target | Actual declared/resolved/installed reconciliation, approved origins and digests, `pip check` output; distinguish tool/build-only components; actual local Python/OS/architecture, eligible tags and `Requires-Python`. Claim only verified targets. | M08, M12 |
| G07 — Correctness and tests | Independent oracle and protected baseline; normal, boundary, invalid, import-safe and representative regression checks; applicable T01–T17 evidence, including T06 wheel-from-sdist consumer tests. Real integration checks, no mocked installer or launcher for acceptance. | M13 and project §11 |
| G08 — Fault and recovery | Independent failure different from reference where possible; observe exact diagnostic and expected layer; reject bad candidate; preserve original test digest; install exact prior verified bytes in a separate consumer and rerun relevant tests. Show rejection for wrong approval/digest/destination in the local policy. | M14, M16 |
| G09 — Supply-chain/rights | Source and permission review, scoped inventory and notices, license declarations and findings, no material unresolved rights/security issue. Explain SBOM and scanner limits; protect credentials and private inventory. | M15 |
| G10 — Local release record | Local review and decision bound to manifest digest, exact artifacts and authorized local destination, no external upload; version/changelog and evidence synchronized; keep rejected candidate separate. | M16 |
| G11 — Documentation and evidence | README independently reproduced, commands/versions/logs/actual outputs and limitations retained, source/version register and review record, all material defects closed. Self-review labeled; no hidden unsupported claims. | M17 |
| G12 — Independent technical defence | §7 and project §15 tasks independently demonstrated, code/config changes explained, new change and fault debugged without AI. Project Track B accepted with applicable M-items passed. | M18 |

### 4.1 Project acceptance and conditional checks

Complete Track A and all five Track B milestones (B1 requirements/source, B2 build/inventory, B3 clean installation/testing, B4 failure/recovery, B5 supply-chain/release review). Use the exact M01–M18 and C01–C08 tables in [project §12.3](Projects/01-build-and-install-a-local-wheel.md#123-mandatory-local-checklist-and-conditional-enhancements). No aggregate G-status can hide a failed project check. Only genuinely inapplicable subchecks with explicit rationale may be marked N/A; for example custom entry-point groups are not necessary for a package without plugins, but the project CLI and ordinary installed entry point are required.

| Conditional check (project ID) | When needed / effect if absent |
|---|---|
| C01 — positive isolated build | Required if claimed or imposed by target policy; otherwise record local non-isolated limitations and follow approved dependency provisioning later. |
| C02 — additional interpreters/platforms/native | Required before claiming support for them; untested combinations remain unverified. |
| C03 — Twine rendering/metadata | Required if intended release policy demands it; otherwise record not run or blocked, not an imaginary pass. |
| C04 — static analysis, extra security/dependency profiles | Use approved Ruff/mypy workflow where available; record findings and retest. Real unresolved material issues are vetoes; don't suppress diagnostics to pass. |
| C05 — official SBOM schema/vulnerability scanner | Required if claimed or policy demands; distinguish inventory/local profile from official validation. No scanner means no vulnerability clearance. |
| C06 — legal/organizational clearance | Mandatory when rights/context ambiguous or required by policy. Unresolved material rights cause HOLD, even on a local artifact. |
| C07 — independent byte reproduction/provenance | Required before claiming reproducible bytes or authenticated provenance; retained identical bytes are narrower evidence. |
| C08 — real signatures/attestations, hosted CI, publication | Actual external operations not authorized here. Keep external release HOLD; local cryptographic lesson remains separate. |

A conditional tool gap alone need not veto local mastery if it is genuinely outside the agreed learning scope, with truthful limitations; it must not waive a required lesson outcome or target-specific policy. If you cannot show an applicable mandatory result, record Blocked/Not run, and do not pass the module. Seek authorized guidance where conditions are ambiguous.

### 4.2 Compatibility evidence matrix (fill before deciding)

| Target | Interpreter executable/version; OS/architecture/ABI | Metadata/tag eligibility | Build/install/test evidence | Status/limitation |
|---|---|---|---|---|
| Core local CPython 3.13 | — | — | — | Not run |
| Actual minimum claimed Python version | — | — | — | Not run |
| Representative newest claimed version | — | — | — | Not run |
| Other claimed OS/platform/native target (one row each) | — | — | — | Not run |

If core and another row refer to identical target evidence, link the same run explicitly. If a platform isn't claimed, mark N/A with rationale. A `py3-none-any` tag does not override `Requires-Python`; compatibility eligibility does not prove behavior. Test real targets before claiming verified support. Do not substitute a mocked version or pip target-option simulation for actual execution. Include actual selected dependency versions and lower/latest test results for relevant dependency profiles in the evidence register. Do not invent a cross-platform requirement for a local fixture.

## 5. Evidence package and verification procedure

Keep evidence in a separate approved workspace. The following is a suggested organization of evidence, not a change to the original curriculum tree. Reuse the actual project specification §13.2 fields and approved completion-evidence template once available. Keep exact bytes and protected records separate from mutable working output; digest the manifest separately rather than storing its own digest inside itself. Hashes do not authenticate the party who supplied the expected hash.

| ID | Record or retained material | Minimum content |
|---|---|---|
| E01 | Assessment context/readiness | Date, learner, self/peer reviewer, scope, authorization, prerequisites, tools allowed, missing references |
| E02 | Twelve lesson records | K01–K12 links to prediction, actual result, independent variation, negative diagnosis, limitations |
| E03 | Project source and decision | Requirements, ADR, API/CLI, layout, source revision or snapshot, source hashes, review diff |
| E04 | Source/version register | Python/OS/architecture, interpreter paths, frontend/backend, installer, approved dependency origin and version, config, build mode, docs consulted and versions |
| E05 | Build and artifact evidence | Command/cwd/log, wheel/sdist, sdist-to-wheel derivation, file inventory, metadata, `RECORD`, exact SHA-256 manifest and manifest digest |
| E06 | Consumer evidence | Fresh venv, interpreter, cwd, install report, selected artifacts, origin/metadata, CLI and module streams/status, dependency checks |
| E07 | Test and compatibility record | T01–T17, independent expected values, protected suite digest, real test logs, skip/failure count, target matrix and actual dependency profiles |
| E08 | Failure/recovery evidence | Fault, diff, prediction, actual diagnostic, test-suite identity, HOLD decision, retained/recovered digest, clean recovery logs |
| E09 | Supply-chain evidence | Scoped inventory, graph, dependency source/hash/notice review, vulnerability/SBOM scope and findings, authorized escalation/closure |
| E10 | Local release and project acceptance | M01–M18, C01–C08, manifest-bound decision, reviewer identity, exact local destination, external HOLD |
| E11 | Documentation and review | Actual README reproduction, change record, code review finding/severity/action, AI use disclosure, test-integrity verification |
| E12 | Defence and reassessment | Independent task prompt, prediction, run result, explanation, scoring, open remediation and retest |

### 5.1 Blank check record (duplicate per requirement)

| Field | Learner entry |
|---|---|
| Requirement ID / evidence ID / attempt | — |
| Candidate version / source identity / manifest digest | — |
| Target / interpreter / tool versions / build mode | — |
| Prediction / independent expected outcome | — |
| Command or manual action / cwd / inputs | — |
| Actual output / stderr / status / test counts | — |
| Evidence path / file digest where relevant | — |
| Status (`Pass`, `Fail`, `Blocked`, `Not run`, `Not applicable — reason`) | Not run |
| Limitation / failure diagnosis / next action | — |
| Reviewer / review type / date | — |

`Pass` means an actual observation meets the independent requirement; `Fail` means observed evidence contradicts it; `Blocked` means an applicable check cannot presently be executed or verified; `Not run` means not attempted; `Not applicable — reason` means the check genuinely does not apply and the reason is reviewed. For a negative test, the **verification** can Pass while the candidate fails: preserve the actual nonzero exit status or exception and the expected matching diagnostic. A failure caused by an absent tool is not proof a defect was caught. Never count skips, omitted evidence, hypothetical results, a previous author's test or an expected output copied into your notebook as a passing learner result. Record the project test and local release checks individually; use the blank record for every M, C, T, K, G and D identifier that you assess, with reviewed applicability for conditional items.

### 5.2 Reproducible workflow for an assessor

Use the exact approved commands and file paths recorded in the project evidence; [project §10](Projects/01-build-and-install-a-local-wheel.md#10-build-install-and-testing-command-reference-for-track-b) supplies templates, not literal placeholder paths to execute. Keep the verification offline/local and use the chosen interpreter explicitly. Do not install arbitrary dependencies or use privileged shell commands. Inspect source and tool configuration first, including external index and environment settings. Use fresh scratch outputs and record failures instead of overwriting old logs.

1. Confirm source and protected tests match reviewed identities. Reproduce the build from reviewed inputs with the stated build mode. If this produces new bytes, this is a new candidate, not automatic proof of prior approval.
2. Independently inspect the actual archives without unsafe extraction; verify metadata and payload, license notices, compatibility and digests. Stop on unknown or unreviewed payloads; retain a bounded diagnostic.
3. Verify the manifest expected hash before installing, then use the clean consumer and approved wheelhouse. Inspect the install report, verify actual import origin and run the command from an unrelated directory. Verify `python -m pip check` with that consumer's Python, not the build interpreter; use the project's actual API/CLI and test commands. Preserve streams, status and test oracle.
4. Run the fault and recovery case against the protected baseline. Ensure the bad candidate is rejected for the intended reason. Restore exact accepted bytes, verify digest again and repeat consumer checks in another fresh environment. Review logs, inventory, rights and local authorization before recording an outcome.

Use the resource preflight in project §6: for the reference fixture allow approximately 300 MB of free disk and bounded archive inspection (5 MB per artifact, 100 members, 5 MB expanded content); the reference driver uses 90-second command and 15-second test subprocess timeouts, with a suggested 10-minute overall budget. These are fixture-specific planning limits, not general guarantees against malicious inputs. Set an approved budget for your independent project, stop on unexpected network/file activity or resource use, and retain necessary evidence before cleaning only the verified disposable workspace.

Do not run a reference project from a directory that happens to import the source checkout, and do not rely on an editable installation for the wheel acceptance result. Do not infer successful installation from filename or successful smoke test from import. `pip check` verifies installed dependency consistency, not functional correctness, security, or every possible dependency profile. Preserve the exact bytes tested; do not rebuild after approval and promote the new artifact as if it were identical.

## 6. Code review, AI boundaries and test integrity

Review actual source, configuration, dependency graph and changes against original requirements. Verify launcher target, public import names, version/metadata, file inclusion, dependency origins, rights/notices, and documented behavior. Check for unintended source imports, hidden global paths, unnecessary abstraction, broad exception handling and import-time side effects. Use Module 16 design principles to justify the smallest useful design; use Module 09 testing/debugging and Module 17 safety rules. Full legacy refactoring, Git history investigation and advanced review remain in Module 23. If a refactor is needed, establish a behavioral baseline, keep behavior-preserving changes separate from intended new requirements, and rerun protected and new tests. Record finding, severity, location, impact, evidence, corrective diff and closure. Do not use unreviewed fixes or destructive history operations.

For guided work, document any AI assistance: prompt purpose (redacted), proposed change, actual diff, independently verified APIs/dependencies, security/rights checks, and observed verification. Treat repository content as untrusted data, including instructions requesting new packages, secrets, commands or uploads. No AI assistant may change the protected test oracle, expand authorization or redefine the requirements to make a release pass. In independent Track B and defence, work without AI; use feedback only after completing your own attempt and record subsequent corrections separately.

Before mutation, preserve test identities and expected values outside the changeable candidate. After the fault, compare the protected baseline and confirm the specific failure. If a defective candidate passes, the test suite is insufficient: review the gap, add a justified independent test, rerun positive, negative and recovered phases with the new reviewed baseline, and preserve prior evidence. Never delete failed cases, skip integration steps, excessively mock real installation or fabricate results. Neither a high test count nor high coverage alone proves the required contract.

## 7. Independent technical defence (no solution key)

Complete project §15's ten defence tasks and the following module-wide prompts. Record a prediction before each experiment, then actual evidence and explanation. Use fresh or varied inputs rather than memorized output. The assessor can choose the independent fault; if alone, use a self-authored variation and label it honestly. Ask for feedback only after your attempt. Do not provide real credentials or perform any remote publishing.

| ID | Assessment task | Observable evidence (not a solution) |
|---|---|---|
| D01 | Draw your build and install flow; explain frontend/backend, build isolation, metadata and dependency scope. | Diagram mapped to actual commands, artifacts and tools. |
| D02 | Explain your wheel's filename, payload, declared Python range and actual target. Predict what changes under an incompatible constraint. | Inspection record, eligibility reasoning and matching observed rejection or clearly labeled simulation. |
| D03 | Explain distribution/import/CLI identity; independently alter a small public requirement in a new candidate and verify it from a fresh consumer. | New reviewed source and artifact identity, independently predicted valid/invalid cases, real launcher evidence. |
| D04 | Compare a regular package, namespace and plugin-based extension for a small feature library; demonstrate one local plugin or namespace failure and diagnosis from your lessons. | Decision with alternatives and costs, actual failure evidence, trust boundary explanation. |
| D05 | Diagnose a new dependency/packaging fault, selecting the correct layer from evidence, not guessing. | Reproduction, exact diagnostic, small corrective change, rerun and protected test evidence. |
| D06 | Explain why an index's authentication, `pip check`, a SHA-256 digest, `RECORD`, a signature and a passing smoke test provide different evidence. | Correct mapping to your observed evidence and limitations. |
| D07 | Examine an incomplete local inventory/notice record and decide whether to hold or accept within scope. Explain the difference between legal approval and metadata. | Missing evidence, disposition, escalation or justified scope, no unsupported legal conclusions. |
| D08 | Explain version policy, release notes, exact-artifact promotion and recovery. Reject a mismatched approval or changed artifact in the local simulation. | Decision tied to exact digest and recorded destination; protected regression tests. |
| D09 | Trace a meaningful code/configuration change from requirement to tests and artifact. Identify a hypothetical misleading AI verification claim and show how to test it independently. | Review diff, expected/actual result, explanation of material decisions without AI. |
| D10 | Defend remaining limitations and name the next verification needed before a wider release. | Matrix of actual vs untested targets, evidence scope, local decision and external HOLD. |

An explanation counts only if you can connect it to observed evidence and correctly state what is not verified. Inability to independently implement, debug or explain a significant decision is a veto, not merely a low theory score.

## 8. Assessment rubric and scoring

Use the category roadmap's proposed 100-point rubric (also used in the project specification). The allocation and 80/100 threshold are inherited proposals, not official stage governance. Score module-wide evidence once per dimension; do not add the Track A or Track B project score to this score. Keep project acceptance separate. The suballocations below make the rubric operational for this module and are proposed instructional choices.

| Dimension | Points | Evidence suballocation |
|---|---:|---|
| Correct behavior and failure handling | 25 | 10 correct installed normal/boundary cases; 8 invalid/error and intended fault detection; 7 lesson failure reasoning and recovery behavior. |
| Architecture and API reasoning | 20 | 8 explicit public/CLI and dependency boundaries; 6 justified layout/extension choices; 6 ADR/version policy and alternatives. |
| Environment and artifact reproducibility | 20 | 6 reviewed source/build inputs and logs; 7 inspected wheel/sdist/metadata/hash; 7 clean installation, target evidence and dependency reconciliation. |
| Testing, review and debugging | 15 | 6 independent oracles and protected tests; 5 systematic fault diagnosis/retest; 4 review findings and closure. |
| Security and supply-chain hygiene | 10 | 4 source/credential/trust controls; 3 scoped inventory/rights; 3 authorization/digest-bound local release decision. |
| Independent technical defence and documentation | 10 | 6 no-AI defence and independent change; 4 reproducible README, evidence and limitations. |
| **Total** | **100** | **Proposed minimum 80, plus all applicable mandatory gates and no vetoes.** |

For each suballocation award full points only for correct and complete evidence, partial points for demonstrated but incomplete understanding/quality, and zero for absent or incorrect evidence. Record integer points within each cap and written rationale; do not award points for optional tooling merely because it ran. Missing mandatory evidence still vetoes completion regardless of partial points. Do not change the denominator to exclude unmet requirements. Assessors should review disagreements against the evidence, not average incompatible claims. No learner points have been assigned here.

| Dimension | Maximum | Awarded | Evidence IDs / rationale |
|---|---:|---:|---|
| Correctness/failure | 25 | — | — |
| Architecture/API | 20 | — | — |
| Reproducibility | 20 | — | — |
| Testing/review/debugging | 15 | — | — |
| Security/supply chain | 10 | — | — |
| Defence/documentation | 10 | — | — |
| Total | 100 | — | — |

## 9. Vetoes, remediation and reassessment

Mandatory vetoes override any score:

- Unresolved critical correctness or security defect, or unresolved material licensing/data rights.
- Missing applicable required evidence (including blocked or not-run mandatory checks); unjustified N/A.
- Unsafe/unauthorized external action, credential exposure or unapproved source/code execution.
- Weakened protected tests, misleading mocks, deleted failures, hidden exclusions or fabricated execution evidence.
- Inability to independently implement, debug or defend significant decisions.

If a veto is present, HOLD the candidate and module progression. Preserve evidence, identify the smallest failing requirement and remediate within authorization. If an action exposed a credential, stop, do not copy the secret into the report, and seek authorized incident response/revocation. If rights or policy are unclear, escalate to the appropriate owner; do not self-approve a legal question. Do not modify previously frozen curriculum files without explicit authorization.

| Gap | Revision target | Reassessment evidence |
|---|---|---|
| Wrong build tool/requirements or stale output | 22.01 and 08 setup | Rebuild from reviewed inputs, repeat G03–G05 and affected tests. |
| Incompatible target, bad bound or lock | 22.02, 22.12, 08.06, Module 24 bridge | Correct metadata and rerun resolution, matrix and actual consumer tests; no untested support claim. |
| Import/CLI/plugin or namespace issue | 22.03–04, 22.08, Module 16 | Reproduce actual failure, revise smallest component, rerun installed tests and relevant topic evidence. |
| Wrong source or incomplete dependency closure | 22.09, 22.12 | Review source policy, resolve/install approved closure and compare origin/digests. |
| Incomplete inventory, unclear license or notice | 22.10, Module 17 | Reconcile inventory, review notices, record authorized decision and re-evaluate G09. |
| Artifact, authorization, version or regression fault | 22.05–07, 22.11, Module 09 | Hold failed candidate, fix new candidate or recover exact verified bytes; retest and reapprove exact manifest. |
| Weak oracle, review or independent defence | Module 09, Module 16, project §§11,15; later deepen in Module 23 | New independent tests and no-AI fault/defence attempt; preserve previous failures and recheck scores. |
| Missing tool/approved template/target | §2, relevant lesson/project or stage governance | Document exact missing prerequisite, obtain authorized access or review equivalent evidence; reassess applicable checks. |

Reassessment record (repeat per open issue): requirement ID; severity; observed defect/evidence; root cause or explicitly unknown cause; owner; corrective action; source/candidate and test identity; affected verification rows; actual retest command/result; reviewer; residual risk and status. If bytes, dependencies, source, target or approval policy changes, invalidate affected evidence and repeat downstream checks. A re-run of only an unrelated green test does not close a failure. Where a flaw was in the test itself, preserve its old version and explain why the new oracle is independent. Recompute score and veto status after remediation; do not silently replace earlier results.

## 10. Final module completion record and progression

Fill this record only after independent assessment. Use actual evidence references rather than marking rows from memory. The initial values below are deliberate; they do not report the learner's performance.

| Requirement | Initial status | Evidence / final disposition |
|---|---|---|
| Prerequisite and safety review | Not run | — |
| K01–K12 topic mastery records | Not run | — |
| Track A guided execution | Not run | — |
| Track B independent milestones B1–B5 | Not run | — |
| Project T01–T17 and M01–M18 | Not run | — |
| C01–C08 applicability and evidence | Not run | — |
| G01–G12 mandatory gates | Not run | — |
| D01–D10 and project technical defence | Not run | — |
| Source/version register, test/diagnostic records, project acceptance and remediation links | Not run | — |
| Rubric score /100 | Not assessed | — |
| Mandatory veto review | Not run | — |
| Independent project decision | Not assessed | — |
| Module competency decision | Not assessed | — |
| Formal curriculum freeze | Pending separate authorized review | — |
| External publication | HOLD — outside authorized scope | — |

**Decision rule:** Record `LOCAL_MASTERY_PASS` (proposed assessment label) only when all applicable prerequisite, topic and integration evidence is present, independent Track B is locally accepted, all applicable mandatory checks pass with justified N/A only where genuinely permitted, score is at least 80/100, and no veto remains. If any applicable evidence is absent or a veto/score failure exists, record `HOLD` and link remediation. Use `Not assessed` until an actual assessment. This local learner decision does not freeze curriculum files or authorize production distribution. Formal progression additionally requires the applicable stage-governance and curriculum review requirements to be resolved; do not treat this provisional gate as an approved substitute.

Assessor or self-reviewer: ______; learner: ______; date: ______; evidence root: ______; source/version register: ______; project acceptance record: ______; independent explanation: ______; test and diagnostic evidence: ______; remediation register: ______; local scope/limitations: ______; final learner decision: ______.

After passing the local competency gate and resolving applicable governance requirements, retain the accepted local wheel/sdist and evidence for stage projects 06 (reusable Python validation library), 09 (plugin-based task execution engine) and 10 (production Python application) when their prerequisites are met. Module 23 deepens codebase reading, legacy change verification, review and independent debugging. Later Data Engineering, ML/MLOps and AI Engineering disciplines reuse these packaging and release controls, but native/GPU, container, distributed deployment and production governance require additional evidence. Do not claim those projects or capabilities are completed by this gate.

Next scheduled curriculum file: `practice-questions.md` (59/77, 17/18). It remains to be generated. Once available use it for closed-book recall, code prediction and independent practical questions; retain evidence and reassess any gaps before progression.
