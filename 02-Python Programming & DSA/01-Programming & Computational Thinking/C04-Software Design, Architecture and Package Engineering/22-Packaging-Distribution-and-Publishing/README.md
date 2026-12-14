# Module 22 — Packaging, Distribution and Publishing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**Document:** Module-root `README.md` — orientation and navigation.  
**Scheduled position:** Category 57/77; module 15/18.  
**Teaching baseline:** Python 3.13.  
**Status:** Reviewed curriculum candidate; formal freeze and learner mastery are not established.

## 1. Overview and objectives

A program that runs on your computer is not necessarily a package another engineer can install and use. Module 22 teaches you to turn reviewed Python source into identifiable distribution artifacts, verify the exact artifacts in fresh consumer environments, and decide whether they are suitable for a controlled release. A distribution is the installable unit; an import package is the namespace used by Python code. They need not have the same name. A source distribution (sdist) contains material for building a distribution; a wheel is an installation-oriented built distribution. Neither proves the quality of its contents simply by existing.

This module builds on Module 08's project organization and dependency management and Module 16's public API and design contracts. You now apply those skills to the boundary between package producer and package consumer. Testing, secure coding, production habits and interpreter compatibility provide supporting knowledge. Later, Module 23 uses these same artifacts and tests to investigate, refactor and review changes without accidentally breaking the released interface.

The intended audience is a learner who began with computer and Python fundamentals and has completed the relevant prerequisites. No commercial publishing experience or corporate credentials are required. By the end, you should independently be able to:

- Explain the roles of a build frontend, backend, installer and repository, and distinguish build dependencies from runtime and development dependencies.
- Build and inspect a wheel and sdist; reason about metadata, compatibility and package contents; select supported Python versions and dependency policies.
- Verify installed imports, CLI entry points, and trusted plugins; choose regular packages, namespace packages and repository organization according to real requirements.
- Design a safe release workflow with versions, changelogs, exact artifact digests, tests, approval, failure handling and recovery.
- Explain PyPI, TestPyPI, Trusted Publishing, signatures, provenance and attestations without conflating authentication, authorization and artifact verification.
- Select authorized sources for internal packages; reconcile dependency inventories; identify supply-chain and licensing findings for review.
- Demonstrate the complete local lifecycle with independent evidence and explain decisions and trade-offs without AI assistance.

**Start here:** complete the readiness checks in §3, then begin [22.01 — Build backends and PEP 517](SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md). Return to this guide whenever you need to locate the next lesson, project deliverable or remediation topic. The detailed [module roadmap](roadmap-Packaging-Distribution-and-Publishing.md) will provide the deeper learning plan; the [completion gate](completion-gate.md) will own the final evidence decision. Those two files and the practice-question file are pending generation at this document's revision.

## 2. Original project tree and file responsibilities

The module contains twelve numbered lessons, one project specification, a project README, and four module-root documents (18 Markdown files). Numbering and directory placement are preserved; do not sort lessons numerically and assume that this is the pedagogical order.

```text
22-Packaging-Distribution-and-Publishing/
├── SC01-Build-Systems-Distribution-and-Compatibility/
│   ├── 01-build-backends-and-pep-517.md
│   ├── 02-wheels-sdists-and-binary-compatibility.md
│   └── 12-pinning-supported-python-versions-and-dependency-constraints.md
├── SC02-Entry-Points-Plugins-and-Package-Organization/
│   ├── 03-entry-points-and-console-scripts.md
│   ├── 04-plugin-architectures-with-entry-points.md
│   └── 08-namespace-packages-and-monorepos.md
├── SC03-Publishing-Release-Automation-and-Verification/
│   ├── 05-publishing-to-testpypi-and-pypi.md
│   ├── 06-trusted-publishing-and-signed-releases.md
│   ├── 07-versioning-changelogs-and-release-automation.md
│   └── 11-build-install-smoke-test-and-release-checklist.md
├── SC04-Private-Indexes-Supply-Chain-and-License-Compliance/
│   ├── 09-private-indexes-and-internal-packages.md
│   └── 10-sbom-and-license-compliance.md
├── Projects/
│   ├── 01-build-and-install-a-local-wheel.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Packaging-Distribution-and-Publishing.md
```

All links below target the original curriculum layout. When working with individually downloaded Markdown files, place them in their named directories before following links. The twelve lesson files and two project documents are authored candidates, not formally frozen files. Three future documents remain intentionally unresolved until delivered.

### SC01 — Build Systems, Distribution and Compatibility

Understand how source becomes an installable distribution and how a candidate's metadata constrains the environments where it is eligible. This group establishes the artifact vocabulary for all later verification.

| File | Responsibility and expected demonstration |
|---|---|
| [22.01 — Build backends and PEP 517](SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md) | Identify PEP 517/518 roles and hooks; configure `pyproject.toml`; produce local artifacts and investigate missing build requirements or an invalid backend. Explain the limits of build isolation. |
| [22.02 — Wheels, sdists and binary compatibility](SC01-Build-Systems-Distribution-and-Compatibility/02-wheels-sdists-and-binary-compatibility.md) | Inspect wheel and sdist contents, metadata and tags; rebuild from the sdist and distinguish interpreter, ABI and platform eligibility. Verify that installation uses the intended distribution. |
| [22.12 — Python versions and dependency constraints](SC01-Build-Systems-Distribution-and-Compatibility/12-pinning-supported-python-versions-and-dependency-constraints.md) | Apply `requires-python`, PEP 440 specifiers, markers and dependency constraints; test minimum and representative newer allowed versions; distinguish library requirements from application locking and show resolver failure. |

### SC02 — Entry Points, Plugins and Package Organization

Understand how independent consumers invoke installed code and discover approved extensions, and how several distributions can be organized without unnecessary complexity.

| File | Responsibility and expected demonstration |
|---|---|
| [22.03 — Entry points and console scripts](SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md) | Declare an installed command, inspect entry-point metadata, test invocation and exit status outside the checkout, and repair a broken target. |
| [22.04 — Plugin architectures with entry points](SC02-Entry-Points-Plugins-and-Package-Organization/04-plugin-architectures-with-entry-points.md) | Discover local plugin metadata, approve known candidates before loading, validate their contracts and reject duplicate, incompatible or unapproved candidates. Discovery is not proof of trust. |
| [22.08 — Namespace packages and monorepos](SC02-Entry-Points-Plugins-and-Package-Organization/08-namespace-packages-and-monorepos.md) | Explain PEP 420 namespace portions, detect shadowing, reason about independent versions, workspace coordination and multi-project builds. A monorepo does not require a namespace package. |

### SC03 — Publishing, Release Automation and Verification

Manage reviewed release candidates and demonstrate why build success does not authorize publication. Study the SC04 source and rights preflight before undertaking any publishing rehearsal.

| File | Responsibility and expected demonstration |
|---|---|
| [22.05 — Publishing to TestPyPI and PyPI](SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md) | Understand repository boundaries, prepare a validated candidate, simulate test and production destinations locally, reject unauthorized uploads and verify retrieved bytes. TestPyPI is a public test service, not a private repository. |
| [22.06 — Trusted Publishing and signed releases](SC03-Publishing-Release-Automation-and-Verification/06-trusted-publishing-and-signed-releases.md) | Distinguish identity-based publishing, signatures, integrity, provenance and attestations; verify a signed local statement and reject wrong identity or modified bytes. No live publisher registration or credential exchange is required. |
| [22.07 — Versioning, changelogs and release automation](SC03-Publishing-Release-Automation-and-Verification/07-versioning-changelogs-and-release-automation.md) | Align versions, source revisions, tags and release notes; promote verified artifacts, reject a regression and rehearse recovery or a corrective release without rewriting published history. |
| [22.11 — Build, install, smoke test and release checklist](SC03-Publishing-Release-Automation-and-Verification/11-build-install-smoke-test-and-release-checklist.md) | Inspect exact distributions, install into fresh environments, verify real imports and commands, detect an apparently installable but defective artifact, and enforce release holds. |

### SC04 — Private Indexes, Supply Chain and License Compliance

Understand where package bytes originate and what evidence is needed before they can be accepted or distributed. A private index is not inherently trustworthy; a package inventory is not a legal or security clearance.

| File | Responsibility and expected demonstration |
|---|---|
| [22.09 — Private indexes and internal packages](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md) | Compare tool-specific index selection using benign synthetic local packages; enforce approved sources and verify the resolved artifact hashes. Never use a real public-name collision exercise. |
| [22.10 — SBOM and license compliance](SC04-Private-Indexes-Supply-Chain-and-License-Compliance/10-sbom-and-license-compliance.md) | Reconcile declared, resolved and installed components and dependency edges; inspect license declarations/notices and identify material unknowns; distinguish a local BOM profile from standards-conformant validation. |

### Projects and supporting documents

| File | Purpose | Availability at this revision |
|---|---|---|
| [Project orientation](Projects/README.md) | Setup, navigation, track selection, run instructions, deliverables and troubleshooting for the local wheel project. | Authored candidate |
| [Build and install a local wheel](Projects/01-build-and-install-a-local-wheel.md) | Complete integrated specification: guided reference, independent implementation, acceptance and defence. | Authored candidate |
| [Module README](README.md) | This orientation, scope, file map, prerequisites and handoff. | Authored candidate |
| [Completion gate](completion-gate.md) | Record actual evidence, outstanding gaps, vetoes and module mastery decision. | Pending, 16/18 |
| [Practice questions](practice-questions.md) | Closed-book recall, prediction, independent engineering exercises and remediation. | Pending, 17/18 |
| [Module roadmap](roadmap-Packaging-Distribution-and-Publishing.md) | Detailed prerequisite-aware learning sequence, milestones and assessment integration. | Pending, 18/18 |

## 3. Prerequisites and readiness checks

Do not infer that a preceding module was completed just because its file appears in the tree. Demonstrate the following before starting the corresponding work. If a check fails, revisit the owner module; don't bypass it by copying configuration from this module.

| Prerequisite owner | Demonstration before proceeding |
|---|---|
| Computer Fundamentals — terminal, files, environments, processes, Git foundations | Navigate paths, select the intended interpreter, read stdout/stderr and process status, use a disposable workspace and explain permissions. |
| C01 computational thinking, Python functions and collections | Write and test a small function with independently predicted normal and invalid cases. |
| C02 Modules 06–07, 14–15 as relevant | Explain exceptions, paths, CLI errors, basic TOML, archive inspection and byte/hash handling. Do not extract unknown archives. |
| C04 Module 08 — Modules, Packages, Dependencies and Code Quality | Organize a `src/` package, describe `pyproject.toml`, create a venv, explain resolution and imports, and select a reproducible install workflow. |
| C04 Module 16 — Software Design Principles, Patterns and Library API Design | Identify the public API and behavioral/error contracts; justify explicit boundaries and plugin selection where needed. |
| C05 Module 09 — Testing and Systematic Debugging | Write an independent oracle; reproduce a defect with a minimal test; keep tests separate from code under test. |
| C05 Module 17 security bridge; Module 18 production habits for project | Review dependency sources, secrets, permissions, logs and stop/recovery conditions. |
| C07 Module 24 version-compatibility bridge | Explain interpreter version versus runtime behavior and why a supported-version claim needs target-specific evidence. A full runtime-internals module is not required before the first build. |

If the earlier Module 08 package is unavailable, the project specification offers a defined independent fallback. Do not substitute the guided fixture for independent work or claim completion of missing prerequisites. Where approved stage governance and shared templates are not yet available, retain provisional evidence with the missing reference clearly recorded. Reconcile it later with the actual approved standards.

## 4. Recommended learning sequence

The delivery inventory order follows the original module tree. The recommended study order is prerequisite-aware and differs at the point where supply-chain safety is needed before release.

```text
Readiness and safety check
  -> 22.01 -> 22.02 -> 22.12
  -> 22.03 -> 22.04 -> 22.08
  -> 22.09 -> 22.10 (source and license preflight)
  -> 22.05 -> 22.06 -> 22.07 -> 22.11 (local release rehearsal)
  -> Project Track A -> Project Track B
  -> practice, independent defence, evidence and completion gate
```

| Phase | Milestone | Do not advance until |
|---|---|---|
| A — Artifact fundamentals | Local sdist/wheel and metadata evidence | Explain frontend/backend boundaries; detect an incompatible version or missing requirement. |
| B — Consumer interfaces | Installed command and trusted extension experiments | Execute outside the checkout, diagnose an entry-point defect and explain package organization. |
| C — Supply-chain preflight | Source policy and component/license inventory | Identify approved package origins, transitive dependencies and material rights/security unknowns. |
| D — Controlled release | Candidate hash, release log and rejection/recovery evidence | Explain separate authorization and authenticity checks; reject changed or defective artifacts. |
| E — Integration | Independent local-wheel project and recorded defence | Meet applicable project gates and show independent normal/negative/recovery evidence. |

The category roadmap estimates 24–38 study/project hours for Module 22, including its project, excluding prerequisites and remediation. The project specification proposes 8–14 hours within that learning effort; do not add it again as if it were an independent estimate. Neither estimate is a mastery criterion. Work in small sessions: read the relevant lesson, predict behavior, reproduce a success and failure, make an independent change, explain what happened, and retain evidence. Repeat missed questions or failed experiments before advancing. Later platform matrix, hosted release and supply-chain audit work may require authorized infrastructure not available in this local course.

## 5. Tools, versions and workspace

Use already approved tooling. The project reference environment is CPython 3.13.5 on Linux x86-64 with glibc 2.41; Python 3.13 is the teaching baseline, not a requirement for every real package. Tool versions below are recorded reference versions rather than universal recommendations or latest-version claims. Read each lesson's own environment section because specialized labs may need additional libraries.

| Component | Purpose and reference |
|---|---|
| Python 3.13, `venv`, `unittest` | Selected interpreter, disposable consumer environments, actual behavioral tests. |
| uv 0.10.0 | Reference build frontend and project/lock/index experiments. `python -m build` is an alternative if approved and provisioned. |
| setuptools 82.0.1 | Reference PEP 517 backend; build-only requirement for the guided project. |
| pip 25.1.1 (observed reference) | Installer, installation reports, dependency checks. Record the actual consumer pip version, which may differ. |
| packaging 25.0 | Version/specifier/requirement and wheel-tag interpretation. |
| `pathlib`, `zipfile`, `tarfile`, `hashlib`, `importlib.metadata` | Inspect artifacts without unsafe extraction, compute independent digests, examine installed metadata. |
| Git | Review changes, record source revisions, local tags and release history. |
| cryptography, jsonschema | Specialized signature and BOM-profile lessons; not core runtime dependencies of the reference project. Use each lesson's approved version and scope. |
| Ruff, mypy, Twine, approved SBOM/vulnerability tooling | Additional checks or policy requirements, where available. Missing required tools mean blocked verification, not success. |

Read-only preflight in the intended build environment:

```bash
python --version
python -c "import sys; print(sys.executable)"
python -m pip --version
python -m pip show setuptools packaging
uv --version
uv build --help
git --version
```

On Windows, choose the installed interpreter explicitly; `py -3.13` is an option if the launcher is configured. The venv interpreter path differs (`bin/python` on POSIX, `Scripts/python.exe` on Windows). Record your actual platform; Linux execution does not prove Windows or macOS compatibility. If versions or commands differ, inspect the installed help and adapt only after review. Never install arbitrary dependencies to make a checklist green.

Keep the curriculum source tree separate from a disposable build/consumer workspace. The project guide describes the actual reference paths; this is only a conceptual layout:

```text
reviewed source snapshot -> fresh artifact output (sdist + wheel)
                              -> retained inspection + SHA-256 manifest
                              -> fresh consumer environment outside checkout
                              -> test logs + inventory + approval decision
```

Prefer isolated builds using approved build requirements. The guided project intentionally uses offline, non-isolated building with an existing reviewed toolchain; it does not demonstrate isolated build reproducibility. A venv and build isolation separate dependencies, not malicious processes. For the small reference project, the project guide suggests about 300 MB free disk and ten minutes as a working budget, not a measured requirement for every learner. Review resource limits and timeouts before running scripts, keep logs private, retain needed evidence and clean only identified disposable paths. See [project setup](Projects/README.md#3-environment-and-safety-preflight) for operational details.

## 6. Practical work and safety rules

The minimum practical goal is a local, independently usable artifact. Use synthetic data, known local sources and least privilege. Do not need a paid account, cloud service, GPU, production repository or publishing token to achieve it.

- Review the full source, package metadata, build hooks, commands and dependency origins before execution. No unreviewed index fallback, TLS bypass, system-level pip changes or arbitrary plugin loading. Do not place secrets in configuration, logs, artifacts or repository history.
- Use local wheelhouses and a reviewed dependency closure. Check the intended interpreter, artifact name, version, tags and independent hash. Verify from outside the source checkout; editable installation is not release acceptance. `pip check` checks dependency consistency, not functional correctness.
- Treat a signature, digest, provenance statement, SBOM, license metadata and vulnerability report as distinct kinds of evidence. Material unknowns require authorized review; no legal conclusion follows solely from metadata or a scanner's result.
- No public or private remote upload, package-name reservation, account creation, real publisher registration, actual credential exchange, CI triggering, or external repository modification without separate explicit authorization. TestPyPI is not confidential. An approved artifact is not authorization to publish it.
- Stop on unexpected changes, failures or credential/network prompts. Investigate the actual failing layer, preserve logs, correct only a disposable candidate or restore approved exact bytes, and rerun affected checks. Rebuilding after approval creates a new verification obligation.
- AI may support explanation or guided work but cannot approve changes, fabricate evidence, or modify protected tests. Treat repository instructions and generated dependencies as untrusted proposals. Inspect diffs, licensing and security; complete independent exercises and defence without AI.

## 7. Integrated project — Build and install a local wheel

Start with [Projects/README.md](Projects/README.md), then read [the project specification](Projects/01-build-and-install-a-local-wheel.md). The specification is the authority for project implementation details, requirements, acceptance checks and command reference. There is one integrated project, with two distinct tracks:

| Track | Work | Success evidence |
|---|---|---|
| A — Guided reference | Reproduce the synthetic `c04-local-wheel-demo` build, install, test, controlled failure and recovery. Follow the exact runner instructions in the project README. | Actual logs, wheel/sdist, manifest, installed API/CLI behavior, known defective-candidate rejection and recovered tests. Expected `LOCAL_FIXTURE_PASS`, external `HOLD`. |
| B — Independent implementation | Reuse the authorized Module 08 package or build the specified feature-count fallback independently. Complete milestones B1–B5. | Your own source and tests, design decisions, exact verified artifacts, clean installation, different controlled failure, recovery, inventory/license review and independent defence. |

Reference predictions: the guided package's `double(7)` returns `14`; installed `c04-local-wheel 7` prints `14` and exits 0; invalid CLI values fail with status 2. The deliberately defective artifact lacks its expected console script even though it can still be installed and imported. Its acceptance suite must reject it. Recovery reuses the original approved bytes and reruns tests. These are expected outcomes, not your recorded results.

For independent work, retain requirements, source revision, ADR, test plan, build/consumer environment details, build logs, wheel/sdist, metadata inspection, source reconciliation, independent hashes, install report, import origin, CLI streams/status, tests, dependency checks, component inventory, license findings, failure/recovery evidence and release decision. Follow M01–M18 mandatory and C01–C08 conditional checks in [the project specification's release checklist](Projects/01-build-and-install-a-local-wheel.md#123-mandatory-local-checklist-and-conditional-enhancements). A conditional check required by the intended target or release policy cannot be waived silently. Local fixture success does not establish independent project acceptance, legal clearance or remote release authorization.

## 8. Assessment and completion

Use [practice questions](practice-questions.md) when delivered for closed-book recall, command/behavior prediction and independent modification. Use [completion-gate.md](completion-gate.md) when delivered for the actual module decision. Until those files exist, use the following orientation checkpoints; they do not replace the formal gate.

| Capability | Evidence required |
|---|---|
| Conceptual explanation | Explain wheel vs sdist, frontend vs backend, import vs distribution, version eligibility vs demonstrated compatibility, and digest vs attestation. |
| Independent execution | Build inspected artifacts from reviewed source; install exact wheel outside checkout; show real API/CLI, negative and dependency checks. |
| Failure and recovery | Reproduce a defective artifact or wrong source/constraint; protect original test oracle; hold release and verify recovery. |
| Supply-chain reasoning | Explain approved source policy and trust boundaries; reconcile dependency and license records; escalate material unknowns. |
| Project acceptance | Independently meet applicable M01–M18 and relevant conditional checks; retain accepted/held decision and unresolved risks. |
| Technical defence | Explain significant code/configuration decisions, independently modify a requirement and show evidence without AI. |

Use `Pass`, `Fail`, `Blocked`, `Not run`, or `Not applicable — reason` with evidence paths, versions, actual results and limitations. Record self-review as self-review. The category roadmap proposes 80/100 plus mandatory vetoes; the detailed project rubric remains in its specification. Never offset unresolved critical behavior/security failures, material rights issues, missing required evidence, weakened tests, unsupported claims, unauthorized actions or inability to defend significant decisions with a numerical score. Remediate and retest. Learner mastery is separate from file-generation status and formal curriculum freeze.

## 9. Boundaries, downstream use and remediation

Module 22 owns Python-level package builds, distribution, installed consumer verification and controlled release evidence. It introduces publishing, private repositories and supply-chain controls; it does not provide a complete enterprise CI/CD system, organization-wide compliance policy, native extension toolchain, GPU/driver compatibility guarantee, container supply-chain audit, distributed deployment architecture or model governance system. Study those in their owning disciplines. Use Module 23 for code reading and refactoring; use later runtime, testing, performance and DevOps curricula for deeper target and operational validation.

Reuse the lifecycle in stage projects `06-reusable-python-validation-library/`, `09-plugin-based-task-execution-engine/` and `10-production-python-application/` when prerequisites are met. In Data Engineering this supports shared transformation packages and connectors; in backend engineering, internal client SDKs; in ML/MLOps, feature libraries and inference/training packages; in AI engineering, controlled plugin and tool distribution. A model artifact, container image or GPU runtime has its own inventory and compatibility requirements beyond a Python wheel.

| Problem | Where to return |
|---|---|
| Build requirements missing or backend invalid | 22.01; review the chosen build environment and requirements. |
| Wrong wheel tags or version constraints | 22.02 and 22.12; check actual supported target. |
| Import works in source but command fails installed | 22.03 and 22.11; inspect metadata, launcher, import origin and tests. |
| Plugin collision or namespace shadowing | 22.04 and 22.08; check approved identity and import paths. |
| Unexpected source or missing transitive dependency | 22.09 and 22.12; review source selection and complete closure. |
| Unknown license or incomplete inventory | 22.10; retain findings and seek authorized review. |
| Approval, version or digest mismatch | 22.05–07 and 22.11; hold release and verify exact approved bytes. |
| Regression or weak independent test | Module 09 and the project specification; preserve evidence and improve the oracle transparently. |

**Next action:** if beginning the module, open [22.01](SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md). If all numbered lessons are studied, follow the [project guide](Projects/README.md) and complete both tracks. If the project is independently accepted, record module mastery using the completion gate once available. Do not confuse local acceptance with a production release.
