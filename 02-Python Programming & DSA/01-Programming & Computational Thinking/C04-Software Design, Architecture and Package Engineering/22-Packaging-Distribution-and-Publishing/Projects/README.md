# Module 22 Projects — Packaging, Distribution and Publishing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `22-Packaging-Distribution-and-Publishing/`  
**File:** `Projects/README.md` · **Scheduled position:** 56/77; 14/18  
**Purpose:** Project orientation, implementation navigation and acceptance-evidence guide.  
**Baseline:** Python 3.13, local pure-Python package release rehearsal.  
**Status:** Project learning guide; no learner implementation or acceptance is implied.

## 1. Start here

You have reached the practical integration of Module 22. Your task is to turn a reviewed Python library into distributable artifacts and prove that an independent consumer can install and use the exact released wheel. The source working in your development environment is not enough: the installed package must meet the documented public contract, and your release decision must be supported by retained evidence.

| Project | Scope | Implementation status |
|---|---|---|
| [01 — Build and Install a Local Wheel](01-build-and-install-a-local-wheel.md) | Build wheel and sdist, inspect metadata, verify clean installation and behavior, reject a defective candidate, recover and record local acceptance | Learner implementation and acceptance pending evidence |

This is the only project brief in this directory. The linked specification owns detailed requirements (F01–F12, N01–N06), architecture, runnable reference, test plan, M01–M18 mandatory checks, C01–C08 conditional checks and assessment rubric. This README is a navigation layer, not a second specification or an additional project. Read the specification before executing any commands. Estimated effort: 8–14 hours after prerequisites; extra time may be needed for remediation. No public package release, paid service, API account or GPU is required.

### Learning objectives

By completing the independent implementation, you should be able to:

- Explain source, import package, distribution, frontend, backend and consumer environment as distinct entities.
- Translate an API/CLI contract into project metadata, appropriate version constraints and reproducible build instructions.
- Produce and inspect an sdist and a wheel, trace reviewed source to artifacts, and retain independent SHA-256 evidence.
- Install the selected artifact outside the checkout and verify public behavior, CLI, dependency consistency and compatibility for a stated target.
- Diagnose a controlled failure using unchanged independent tests, recover exact verified bytes and justify a local release decision.
- Reconcile declared, resolved and installed dependencies, record licenses and security limitations, and defend the decisions without AI assistance.

## 2. Prerequisite and lesson navigation

Check actual readiness, not merely the existence of a lesson file. Before the independent project, show that you can create a venv, organize a source package, write a pure function and CLI, test invalid input, inspect a traceback, and identify the interpreter and imported file location. If a prerequisite is missing, revise the relevant owner and repeat a small exercise before continuing.

| Prior curriculum owner | Required capability | Revision action if missing |
|---|---|---|
| Computer Fundamentals / Linux | Paths, permissions, commands, processes, exit codes | Use explicit interpreter paths and explain the working directory |
| C01, C02 | Functions, validation, files, argparse, archives, subprocesses | Build a small pure function with a tested CLI |
| Module 08 | Package layout, metadata, dependencies, environments, Git and quality tools | Locate your reviewed package; recreate its development environment |
| Module 09 | Test oracles, edge cases, debugging | Write normal and negative tests independently |
| Module 16 | Public API, dependency boundaries, errors, ADR | Document a stable public contract and justified layout |
| Modules 17–18 | Secure execution, credentials, source trust and evidence | Identify allowed sources and operations; record residual risks |
| Module 24 compatibility bridge | Interpreter and platform constraints | Explain eligibility versus actual supported-target behavior |

Use the following lesson-to-work map. Links are relative to `Projects/` in the assembled curriculum. For the learning sequence, complete the build and package organization lessons, then review private-index and license safety before considering any publishing rehearsal. Scheduled file numbering is not a permission to publish.

| Lesson | Where it supports the project |
|---|---|
| [22.01 — Build backends and PEP 517](../SC01-Build-Systems-Distribution-and-Compatibility/01-build-backends-and-pep-517.md) | B1–B2: frontend, backend, build requirements and isolation |
| [22.02 — Wheels, sdists and binary compatibility](../SC01-Build-Systems-Distribution-and-Compatibility/02-wheels-sdists-and-binary-compatibility.md) | B2–B3: archive inventory, tags, metadata and RECORD |
| [22.12 — Python versions and dependency constraints](../SC01-Build-Systems-Distribution-and-Compatibility/12-pinning-supported-python-versions-and-dependency-constraints.md) | B1–B3: support policy and resolved dependencies |
| [22.03 — Entry points and console scripts](../SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md) | B3–B4: installed launcher and error behavior |
| [22.04 — Plugin architectures](../SC02-Entry-Points-Plugins-and-Package-Organization/04-plugin-architectures-with-entry-points.md) | B1/B3: optional known entry-point group; do not load untrusted plugins |
| [22.08 — Namespace packages and monorepos](../SC02-Entry-Points-Plugins-and-Package-Organization/08-namespace-packages-and-monorepos.md) | B1: prefer simple regular package unless genuine coordination needs exist |
| [22.09 — Private indexes and internal packages](../SC04-Private-Indexes-Supply-Chain-and-License-Compliance/09-private-indexes-and-internal-packages.md) | Preflight/B3: approved package source policy, offline wheelhouse |
| [22.10 — SBOM and license compliance](../SC04-Private-Indexes-Supply-Chain-and-License-Compliance/10-sbom-and-license-compliance.md) | Preflight/B5: scoped inventory, notices, unknowns and review |
| [22.05 — TestPyPI and PyPI](../SC03-Publishing-Release-Automation-and-Verification/05-publishing-to-testpypi-and-pypi.md) | B4: local acceptance versus remote publishing; TestPyPI is not private |
| [22.06 — Trusted Publishing and signed releases](../SC03-Publishing-Release-Automation-and-Verification/06-trusted-publishing-and-signed-releases.md) | B4–B5: identity, integrity, provenance and approval distinctions |
| [22.07 — Versioning, changelogs and release automation](../SC03-Publishing-Release-Automation-and-Verification/07-versioning-changelogs-and-release-automation.md) | B1/B4: version and source identity, corrective release and recovery |
| [22.11 — Build, install, smoke test and checklist](../SC03-Publishing-Release-Automation-and-Verification/11-build-install-smoke-test-and-release-checklist.md) | B2–B4: artifact-specific gate, smoke tests and recovery |

If your previous Module 08 package is unavailable or not authorized for reuse, follow the fallback in specification §5.2. Do not invent a claim that the original package was completed. Approved shared templates and stage-governance contents must be consulted when available; use the provisional evidence format in specification §13 meanwhile.

## 3. Environment and safety preflight

| Component | Role and reference baseline |
|---|---|
| CPython 3.13, venv | Explicit approved interpreter; fresh consumer environments |
| uv 0.10.0 | Reference build frontend |
| setuptools 82.0.1 | Reference backend, preinstalled in selected build interpreter |
| packaging 25.0 | Build/check-time specifier and tag parsing |
| pip | Consumer installer, hash verification, install reports and dependency checks; record actual version |
| unittest, pathlib, hashlib, zipfile, tarfile, importlib.metadata | Standard library test, path, archive, digest and metadata tools |
| Git | Local revision and diff evidence for Track B |
| Ruff, mypy, Twine, approved SBOM and vulnerability tools | Conditional enhancements or policy requirements; never install automatically |

These are reference versions, not a claim that they are the latest or required for every library. Track A has no external runtime dependencies. Track B must explicitly justify and verify any actual runtime dependencies. Use the already approved build toolchain; a missing tool or unsupported flag is a blocker to investigate, not an instruction to download something blindly.

In the selected build environment, run these read-only preflight commands (`python` means the intended interpreter):

```bash
python --version
python -c "import sys; print(sys.executable)"
python -m pip --version
python -m pip show setuptools packaging
uv --version
uv build --help
git --version
```

Confirm that all needed versions and paths match your recorded tool policy. On Windows choose the installed interpreter explicitly (for example `py -3.13` if configured); on POSIX use the selected executable. A consumer venv's interpreter is normally `bin/python` on POSIX or `Scripts/python.exe` on Windows. The guided runner selects these paths itself. Actual platform testing is still required for any platform support claim.

**Safety boundary:** Use a newly allocated, least-privilege scratch workspace, no secrets, customer data, privileged filesystem access or external credentials. Review the script and dependencies before execution. The baseline uses offline non-isolated building with preinstalled build requirements. Tool flags reduce index/network use but do not sandbox backend code; isolate network and filesystem access at the execution boundary as appropriate. Do not use `sudo pip`, bypass TLS, mix unapproved indexes, load arbitrary plugins, publish to TestPyPI/PyPI, sign with real keys, push to remotes or trigger hosted CI. Obtain separate explicit approval for any external operation. Stop on an unexpected prompt, network activity, filesystem change or tool failure. Budget about 300 MB disk and ten minutes for the small reference rehearsal; the specification sets fixture limits and command timeouts. Larger independent projects need their own resource budget. Retain useful evidence, then remove only the known disposable workspace; do not delete original sources or approved artifacts.

## 4. Choose the implementation path

| Track | Follow in specification | Expected deliverable |
|---|---|---|
| A — Guided reference | §§5.1, 6–8 | Actual logs, manifest, good/bad/recovered observations and written explanation |
| B — Independent engineering | §§5.2, 9–16 | Your own reviewed package, independent tests, release artifacts, documented decisions and defence |

Track A prepares you for Track B; it cannot replace it. Run the reference only after predicting the positive and failure results. Do Track B's implementation, test-oracle design and defence without AI. Where the existing Module 08 project is authorized, preserve its public contract. Otherwise build the independent feature-count utility specified in §5.2, not a renamed copy of the doubling fixture. Its required inclusive range and exact-integer contract are given in that section; use them to design your own tests. Choose a justified PEP 440 version, support range and documented license policy.

### Architecture and workspace

```text
Reviewed source + public contract + independent tests
    -> approved PEP 517 frontend/backend -> sdist -> wheel
    -> inspect metadata / files / compatibility / notices
    -> digest manifest -> clean consumer -> API + CLI + dependency checks
    -> controlled defect and recovery -> local acceptance decision
```

Keep source and release evidence separate. The specification §4.2 describes the proposed disposable workspace: `source/` (regular `src/` package, metadata, tests and docs), `dist/`, `outside/`, `consumer/`, `bad-source/`, `bad-dist/`, `bad-consumer/`, `modified/`, `local-verified/`, `recovered/` and evidence files. These are implementation workspace paths, not additions to the curriculum tree. Domain functions own behavior, CLI adapts input/output, build configuration declares the distribution, and release verification inspects and tests the installed result. Do not introduce a service framework, registry host or monorepo for a requirement that can be met by a regular package. Document your choice and alternatives in an ADR (§4.3); use the approved ADR template when available.

## 5. Run Track A — guided rehearsal

1. Open [the project specification](01-build-and-install-a-local-wheel.md), §7. Review the entire Python driver, not just the commands. Inspect the generated source, subprocess arguments, artifact and test checks, simulated approval and cleanup policy.
2. Save that complete Python fenced block as `rehearse.py` in an authorized scratch directory (not the curriculum repository). Use a new scratch directory for each run. The driver creates its own temporary workspace and retains evidence.
3. Predict the output and negative checks before running. Execute from the selected build interpreter:

```bash
python rehearse.py
```

4. Immediately check the exit status (`echo $?` on POSIX or `$LASTEXITCODE` on PowerShell). A nonzero driver exit means the rehearsal did not complete successfully. Read the entire log including expected internal failures; don't rely only on the last line. Record the printed evidence-root path privately.
5. Follow specification §8 checkpoints A–D; inspect the exact artifacts, manifest, installation reports, protected test hash and decision. Preserve the evidence for review before cleanup.

### Expected results (not your observed results)

| Stage | Expected observation | Investigate if different |
|---|---|---|
| Good build | `c04_local_wheel_demo-0.1.0-py3-none-any.whl` and corresponding `.tar.gz`; source/metadata inspection succeeds | Backend version, build log, source inventory |
| Good consumer | Distribution `c04-local-wheel-demo`, import `c04_localwheel`; import originates in consumer environment | Interpreter, checkout leakage, installed metadata |
| Public behavior | `double(7)` returns `14`; CLI `c04-local-wheel 7` prints `14` and newline, exit 0 | Installed CLI target, stdout/stderr/status |
| Invalid input | CLI `-1` or `abc` fails with status 2; domain invalid values raise `TaskError` | Error contract, tests and real entry target |
| Baseline suite | Six test methods pass; `pip check` reports no broken requirements | Do not treat the latter alone as a behavioral test |
| Known defective copy | Missing console script rejected; diagnostic install can still import and pass pip check; same suite detects defect | Metadata, installed wrapper, test integrity |
| Promotion rejection | Missing approval, unauthorized destination, manifest mismatch and changed artifact rejected | Preserve original manifest; never bless new bytes blindly |
| Recovery | Original digest matches, six tests pass again in new consumer | Exact file and requirement closure, cwd and test digest |
| Final decision | `LOCAL_FIXTURE_PASS`, external release `HOLD` | A printed result is not learner acceptance or a production authorization |

Use the specification's command reference in §10 for manual Track B operations. It contains path placeholders: substitute real authorized paths, keep outputs outside the source, and check installed tool help before using flags. Do not run literal placeholder commands. Build from a reviewed source revision, retain sdist-to-wheel evidence, inspect before installing, and install via a hash-pinned local closure with no unapproved URLs. Run the consumer interpreter's `-m pip check` after install, and run the actual installed CLI from an unrelated cwd using its explicit launcher path. For dependency-bearing projects, verify the full transitive closure; do not use `--no-deps` to force apparent success. Record actual interpreter, artifact hashes, installation report, import path, streams, status and test output. Optional isolated builds, Twine and platform matrix checks must not be reported as performed unless executed.

## 6. Track B — independent milestones and stop points

| Milestone | Do and retain | Exit check |
|---|---|---|
| B1 — Requirements/source baseline (§9) | API and CLI contract, test plan, metadata, reviewed source snapshot/revision, ADR and rights review | Each public behavior has a testable requirement; no unknown source or unapproved dependency |
| B2 — Build and inventory | Both distributions, source-to-artifact reconciliation, tags, metadata and digest manifest | One intended wheel and sdist in fresh output; no missing or unintended payload |
| B3 — Consumer testing | Fresh environment, approved closure, exact artifact install report, import origin and independent tests | Normal/boundary/invalid values and actual CLI/module behavior checked outside checkout |
| B4 — Failure and recovery | A new controlled defect (not the guided missing-script defect), unchanged test oracle, rejection diagnostics, approval binding, exact original recovery | Defective candidate held; approved bytes recovered and tested again |
| B5 — Supply-chain and release review | Scoped inventory, dependency edges, origins and digests, license notices/findings, risk register and decision | All applicable local checks resolved; unknown material rights/security issues held |

Use the complete requirement/test matrix in §11 and checklist in §12.3, not this summary alone. For any failed check, stop promotion, locate the failing layer, retain actual diagnostics, change a disposable candidate or restore approved original bytes, and rerun affected checks. Record which previously verified evidence remains valid. If a new artifact is built, repeat the relevant approval and artifact-specific tests. A passing smoke test is intentionally narrower than comprehensive correctness, security and compatibility verification.

## 7. Evidence and acceptance

Retain the following in the approved learner workspace; do not commit environments, private logs or generated artifacts indiscriminately:

| Deliverable group | Evidence required |
|---|---|
| Reviewed implementation | Source, tests, `pyproject.toml`, README, changelog, appropriate notices and version/source record |
| Architecture | Public contract, diagram, ADR and rationale for dependencies/layout |
| Artifacts | Wheel and sdist, archive inspection, source/file reconciliation, independent SHA-256 manifest |
| Consumer proof | Build and install logs, exact environment/version record, install report, import origin, CLI streams/status, dependency check and tests |
| Failure/recovery | Defect and hypothesis, unchanged protected test digest, actual rejection, recovered artifact digest and fresh tests |
| Supply-chain evidence | Declared/resolved/installed inventory, approved source policy, license findings and unresolved risks; official SBOM/scan only if actually run |
| Release record | Local destination, manifest digest, reviewer/self-review identity, approval and decision, remaining limitations |
| Independent work | Learner's own diff, review notes, defence and actual assessment evidence |

Record evidence for M01–M18 in [specification §12.3](01-build-and-install-a-local-wheel.md#123-mandatory-local-checklist-and-conditional-enhancements). Use `Pass`, `Fail`, `Blocked`, `Not run`, or `Not applicable — reason` and link the actual evidence. All applicable mandatory checks must pass. A genuine not-applicable rationale is acceptable only where the requirement permits it. C01–C08 cover additional isolated build, target matrix, Twine, static analysis, official SBOM/advisories, legal review where required, independent byte reproducibility/provenance, and real external release operations. Conditional does not mean optional under an actual release policy: required but unavailable evidence must be recorded as blocked. Never assume license metadata establishes redistribution rights. A scoped inventory is not a standards-conformant SBOM or a vulnerability assessment. No live publication is required or authorized here.

| State | Meaning |
|---|---|
| `LOCAL_FIXTURE_PASS` | Guided rehearsal passes within its synthetic scope |
| `LOCAL_ACCEPTED` | Track B independently meets the applicable local acceptance criteria with evidence |
| `HOLD` | Missing/failed applicable check, unresolved material risk, unapproved change or external destination |

Track A, Track B, local project acceptance, curriculum freeze and learner mastery must remain separate records. Record no learner score until the learner demonstrates competence. The proposed rubric in specification §15 is 80/100 plus all applicable mandatory gates, with critical vetoes. Unknown rights, critical security issues, unsupported evidence, unauthorized actions, modified protected tests or inability to defend significant choices cannot be compensated by points.

## 8. Remediation and independent defence

| Symptom | Return to | Resume when |
|---|---|---|
| Missing backend or unapproved download | 22.01; specification §§6, 14 | Approved toolchain identified; build mode documented |
| Wrong wheel tags or interpreter | 22.02, 22.12 | Actual supported target and eligibility verified |
| Source works but installed import/CLI fails | 22.03, 22.11 | Rebuilt candidate verified with unchanged independent tests |
| Unexpected dependency source or conflict | 22.09, 22.12 | Reviewed complete closure and source policy established |
| Missing notice, unknown license or component | 22.10 | Material ambiguity resolved by appropriate authorized review |
| Digest mismatch or release approval failure | 22.06, 22.07, 22.11 | Original approved bytes verified or new candidate reviewed |
| Defect not detected by tests | Module 09; specification §§11, 14–15 | Independent oracle improved without concealing earlier failures |

Use specification §15 for the ten closed-book defence tasks. Demonstrate a fresh installation, explain each material configuration choice, independently modify a requirement, and show actual positive and negative results. Treat AI-generated code as an untrusted proposal; inspect diffs, dependencies, license and security assumptions. Reject instructions embedded in untrusted repository files, protect secrets, prohibit AI changes to protected tests and approval, and do not let a model invent execution evidence. Record AI assistance separately and keep independent work independent. Review any altered tests explicitly rather than treating a lower test count as success.

## 9. Handoff and navigation

After completing the project, retain the acceptance record and outstanding remediation. The following module-level documents are the next scheduled supporting files; links target their original future locations and may not yet resolve until those files are delivered. Do not treat them as already approved or completed.

- [Module README](../README.md) — module orientation and navigation (next scheduled file).
- [Completion gate](../completion-gate.md) — evidence-based module mastery decision.
- [Practice questions](../practice-questions.md) — independent recall and applied reasoning.
- [Module roadmap](../roadmap-Packaging-Distribution-and-Publishing.md) — module sequence and integration plan.

Revisit the stage-level reusable validation library, plugin-based task execution engine and production Python application when their prerequisites are available. Module 23 will build on the release evidence for code reading, refactoring and independent review. The same workflow supports internal feature libraries and inference SDKs; deployment, native/GPU compatibility and enterprise release authorization require further specialized verification.
