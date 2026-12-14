# Module 17 Projects — Secure Python Coding

> Project orientation and navigation | Python 3.13 | Category file 30/69 · module file 14/18 (scheduled inventory)

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Directory:** `Projects/`

## 1. Start here

This directory contains the integrated practical assignment for Module 17. Its purpose is to turn secure-coding knowledge into independently demonstrable engineering behavior: identify trust boundaries, restrict operations to a small approved set, validate data before sensitive operations, handle errors safely, and prove that defensive controls actually work.

| File | Purpose | When to use |
|---|---|---|
| [01-secure-file-and-command-validation-lab.md](01-secure-file-and-command-validation-lab.md) | Authoritative project brief for requirements, architecture, guided examples, milestones and acceptance | Read before coding; return to it when resolving ambiguities |
| `README.md` (this file) | Orientation, setup, navigation, progress checklist and evidence handoff | Before, during and after implementation |

The brief estimates **8–12 hours** of project work, excluding remediation. This is an instructional estimate, not a deadline or a measured duration. Work in small verified increments. The README does not supply a completed application, a production service, a completed assessment or a security certification.

The curriculum directory is not your implementation repository. Create a separate private learner workspace as described in §3. Keep both original project documentation filenames unchanged. This README's relative curriculum links assume that the files are placed at their original locations, not downloaded into one flat folder.

### Learning objectives and non-goals

By completion you should be able to explain your assets, entry points, trust assumptions, authorized actions and residual risks; implement narrow file/process adapters and bounded JSON validation; verify exact limits and no-effect rejection; preserve existing output; demonstrate SQL parameter binding and rollback; prevent sensitive diagnostic leakage; interpret security scanner evidence; and independently debug and defend your own code.

Non-goals: offensive testing, arbitrary shell execution, a general-purpose file browser or URL fetcher, real authentication or IAM, production-grade filesystem race protection, distributed retries, hard resource isolation, comprehensive CI/CD architecture, a live network service or cryptographic protocol implementation. The optional HTTP exercise is mock-only. M18 and M20 own more advanced operational and test architecture topics.

## 2. Prerequisites and lesson navigation

Before starting, verify your M06–09 exception, resource, file, package and testing skills; M11 interface-contract preview; M14 pathlib, subprocess, SQLite and HTTP basics; and relevant M15 serialization concepts. Review all twelve M17 lessons in the scheduled order below. These links are learning references, not assertions that you have passed the lessons.

| Order | Lesson | Project use |
|---:|---|---|
| 1 | [17.01 Untrusted input and injection risks](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md) | Explicit selector and type checks; distinguish validation from authorization |
| 2 | [17.08 Threat modelling small Python services](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/08-threat-modelling-small-python-services.md) | Assets, data-flow diagram, threats and residual risks |
| 3 | [17.10 Resource exhaustion and input-size limits](../SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/10-trust-boundaries-resource-exhaustion-and-input-size-limits.md) | Byte caps, early rejection, finite work |
| 4 | [17.02 Unsafe deserialization](../SC02-Unsafe-Data-Files-Commands-and-Database-Access/02-unsafe-deserialization.md) | Strict JSON, duplicate keys, no untrusted object loading |
| 5 | [17.03 Path traversal and safe file handling](../SC02-Unsafe-Data-Files-Commands-and-Database-Access/03-path-traversal-and-safe-file-handling.md) | Fixed IDs, private roots, containment, exclusive creation |
| 6 | [17.04 Shell and subprocess injection](../SC02-Unsafe-Data-Files-Commands-and-Database-Access/04-shell-and-subprocess-injection.md) | Fixed executable and arguments, controlled environment |
| 7 | [17.09 Parameterized SQL and safe local database access](../SC02-Unsafe-Data-Files-Commands-and-Database-Access/09-parameterized-sql-and-safe-local-database-access.md) | Bound values, rollback and closure |
| 8 | [17.05 Secrets, tokens and cryptography basics](../SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md) | Synthetic credentials, confidentiality and integrity distinctions |
| 9 | [17.11 Secure configuration and secret-redaction tests](../SC03-Secrets-Cryptography-and-Secure-Configuration/11-secure-configuration-and-secret-redaction-tests.md) | Safe diagnostics and sentinel tests |
| 10 | [17.06 SSRF and safe HTTP clients](../SC04-Network-Request-Security/06-ssrf-and-safe-http-clients.md) | Explain destination controls; optional mock-only exercise |
| 11 | [17.07 Static analysis with Bandit and pip-audit](../SC05-Security-Scanning-and-Dependency-Supply-Chain/07-static-analysis-with-bandit-and-pip-audit.md) | Source and dependency scan status and triage |
| 12 | [17.12 Dependency confusion, typosquatting and trusted package indexes](../SC05-Security-Scanning-and-Dependency-Supply-Chain/12-dependency-confusion-typosquatting-and-trusted-package-indexes.md) | Approved origins, pins, hashes, dependency review |

### Readiness check (independent)

- [ ] Explain why `True` is not a permitted quantity, even though `bool` subclasses `int`.
- [ ] Write a small explicit validator and tests for 0, 100, -1, 101 and wrong types; do not rely on `assert` in application validation.
- [ ] Use a temporary directory and explain why an existence check is not sufficient for exclusive file creation.
- [ ] Explain why a fixed executable and fixed argv matter in addition to `shell=False`.
- [ ] Explain why a SQL parameter is a value, not an identifier, and why authorization remains separate.
- [ ] Show a failing test, a focused correction and a restored passing run without weakening the assertion.
- [ ] Explain approved dependencies, scanner limitations and the difference between expected and observed results.

If a check is not independently demonstrable, revise the corresponding lesson before taking on the affected milestone. Prerequisite status starts **PENDING**.

## 3. Environment and setup

### 3.1 Requirements

| Requirement | Scope |
|---|---|
| Local CPython 3.13 | Linux/POSIX is the assessed baseline; record actual patch version and OS |
| Non-administrative account | Private, synthetic workspace and trusted interpreter; no root/sudo required |
| Standard library | `pathlib`, `tempfile`, `json`, `subprocess`, `sys`, `os`, `sqlite3`, `contextlib`, `logging`, `unittest.mock`, `argparse`; optional `secrets` for synthetic markers |
| pytest and Git | Reviewed test dependency, repeatable test collection and reviewable diffs |
| Bandit and pip-audit | Separate approved tooling workflow; record unavailability as BLOCKED |
| HTTPX | Optional; only `MockTransport`, no network transport |

No GPU, cloud account, paid API, server or container platform is required. Windows/macOS learners may use a supported Linux environment or document and test platform adaptations; do not assume equivalent process output or link behavior. If symbolic-link creation is unsupported, record A17-03 as blocked; do not mark it passed.

### 3.2 Create a clean workspace

Open a terminal in a new private, non-production workspace. Confirm the path and interpreter are yours. Do not use a production directory or copy a real `.env` file. The following commands assume a POSIX shell and available `python3.13`:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
```

A virtual environment isolates package installations, not filesystem access, subprocess privileges or networking. Do not commit `.venv/`. Add scratch data, caches and unreviewed reports to your ignore policy. Keep all needed project source outside `.venv`.

Use the M08 and M17.12 approved dependency workflow. **Only if** a reviewed, complete, hashed `requirements.lock` and local vetted `wheelhouse/` exist for this interpreter/platform, run the brief's installation example:

```bash
python -m pip install --no-index --find-links=wheelhouse --require-hashes -r requirements.lock
```

Do not create dummy hashes or use arbitrary URLs, editable unreviewed requirements, mixed unapproved indexes or untrusted source builds. Review requirements-file contents and effective pip configuration first; `--no-index` does not forbid every possible direct URL. Use reviewed wheels only. If dependencies or approved artifacts are unavailable, mark setup BLOCKED and request the approved artifacts. Never bypass verification just to get a green run. Record provenance and the complete dependency set, including test and scanner tooling if installed.

```bash
python -m pytest --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
```

Record interpreter path, OS, account privilege level, tool versions, lock/artifact hashes and installation exit status. For an actual clean-environment demonstration, repeat setup in a fresh private directory using the approved dependency set; do not substitute a pre-existing global environment or claim a clean install from version output alone.

### 3.3 Safe execution agreement

All examples and tests use synthetic files in a harness-owned `TemporaryDirectory` or pytest `tmp_path`, with trusted ancestors and no hostile concurrent modifications. Use an owned synthetic sibling file to test a static link leaving the root, never a sensitive file. The only approved child is the literal benign health program in the brief. No arbitrary commands, real secrets, real databases, live requests, public scanning, malicious object reconstruction, deceptive packages or unbounded workloads. No automated acquisition from application code. Advisory access is a separate authorized activity. Stop if cleanup cannot be confirmed; inspect only the known owned workspace. Do not recursively delete a user-provided path.

## 4. Know the contract before coding

The [brief §§3–4](01-secure-file-and-command-validation-lab.md#3-requirements-and-behavioral-contracts) defines the complete FR1–FR8 requirements, request shape, error codes, architecture and budgets. This quick reference is not a replacement for those definitions.

| Interface | Contract |
|---|---|
| `read daily` | Only ID `daily`, fixed `daily.json`, returns `{"quantity":7}` for the seed fixture; no write or child |
| `publish daily` | Same validated input; exclusive creation of fixed `published.json`; returns `{"published":true}`; no overwrite |
| `health` | Only approved command action; fixed trusted interpreter and literal argv, explicit environment, exact stdout `OK` plus LF and empty stderr; returns `{"status":"OK"}` |
| Request | Plain dict, exact fields, exact string selectors, no coercion; operation max 7 characters, ID max 5; capability check before protected adapters |
| Report | Strict UTF-8, no BOM, single JSON object with exactly `quantity`; exact integer 0–100, no duplicate keys or nonstandard constants |
| Budgets | 128 accepted input bytes, at most 129 bytes read for detection; output at most 17 bytes; child timeout 2 s; one fixed child, no retries |
| Results | CLI success exit 0; invalid/forbidden exit 2; operational/report-processing failure exit 1; safe reason codes on stderr, no success stdout on failure |
| Extensions | Required local SQLite exercise, at most three synthetic rows; optional mock HTTP exercise, one approved request, 128 accepted response bytes, no redirects |

`publish` is the brief's additional instructional report operation, not another executable or a new report ID. The caller's capability context is trusted host data; it cannot be provided by untrusted input. Rejected selectors must cause zero protected adapter calls. Invalid report content may require a bounded read, but cannot publish or launch a child. Safe diagnostic events are allowed effects. An I/O failure can leave uncertainty; do not claim zero physical effects if cleanup fails.

```text
untrusted request -> exact policy + capability -> fixed adapter
                                              -> bounded read + strict JSON -> result or exclusive output
                                              -> fixed child -> checked result
                             safe event fields -> diagnostic sink
```

The CLI seeds a known fixture in a fresh private workspace for each valid standalone invocation. Its output is ephemeral. Test repeated publish and existing-file preservation with the same trusted root through integration tests, not two fresh CLI runs. The core application has no runtime network traffic. A child timeout is not an absolute deadline, capture of a known small child is not a general output-memory cap, and static containment checks are not protection against hostile concurrent path replacement.

## 5. Implementation route

Use the brief's [eight milestones](01-secure-file-and-command-validation-lab.md#6-implementation-milestones--progressively-independent). Keep the project brief open while writing code. Commit one reviewed behavioral change at a time.

| Milestone | Work and exit evidence | Status |
|---:|---|---|
| 0 | Draw data flow, inventory assets, write threat register and independent oracles before implementation | Pending |
| 1 | Pure policy, typed contracts, capability checks; invalid selectors never reach adapters | Pending |
| 2 | Private-root reader, static link/containment checks, bounded read, strict JSON and quantity validation | Pending |
| 3 | Exclusive output creation, no overwrite, failed-write cleanup and stop-on-uncertain-cleanup | Pending |
| 4 | Fixed subprocess adapter, approved argv/env/cwd, check status and output, bounded wait and cleanup | Pending |
| 5 | Safe configuration and diagnostics, positive event assertion plus sentinel absence | Pending |
| 6 | Parameterized local SQLite and rollback/closure; optional offline HTTP and documented scope | Pending |
| 7 | Source and dependency review, regression, evidence pack, independent defence | Pending |

### 5.1 Guided warm-up (not the solution)

Copy the two complete code blocks from [brief §5](01-secure-file-and-command-validation-lab.md#5-guided-api-specimens-not-the-capstone-solution) into `guided_api_specimens.py` and `test_guided_api_specimens.py` in the private workspace. Predict each result first. Run only the provided trusted literals on the supported platform:

```bash
python guided_api_specimens.py
python -O guided_api_specimens.py
python -m pytest --collect-only -q test_guided_api_specimens.py
python -m pytest -q test_guided_api_specimens.py
```

Expected: four guided tests and the four demonstration messages about exclusive creation, fixed child, bound value/rollback and workspace cleanup. These are expected results for your run, not evidence that your policy or your application passes. Record actual counts and exit status. Implement the real project yourself; do not use a demonstration as the final dispatcher.

### 5.2 Learner workspace navigation

Create the proposed `securelab/` package and `tests/` layout from brief §4. The package includes `policy.py`, `contracts.py`, `files.py`, `commands.py`, `diagnostics.py`, `sql_exercise.py`, CLI `__main__.py`, and optional `http_exercise.py`. Keep the pure policy separate from I/O. Test real local collaborators where required; use spies to check zero protected calls, not mocks that replace the function being tested.

The following are **prospective links within your learner repository**, not links to already supplied curriculum files. Each target is to be created there; relative paths are written as code until those files exist. Add working links in your implementation README once created. For immediate navigation, use the brief’s [architecture and decision guidance](01-secure-file-and-command-validation-lab.md#4-proposed-architecture-and-package-design), [test-plan guidance](01-secure-file-and-command-validation-lab.md#7-test-architecture-oracles-and-acceptance) and [evidence record](01-secure-file-and-command-validation-lab.md#92-evidence-record-fill-for-every-id).

| Learner file | Use |
|---|---|
| `README.md` | Implementation setup, usage, supported platform, limits and links |
| `threat-model.md` | Data-flow diagram, T1–T10 review, risk/owner/control/test/residual risk |
| `architecture-and-decisions.md` | Decisions for fixed selectors, exclusive create and other trade-offs |
| `test-plan.md` | Requirement-to-test matrix, independent oracles and negative cases |
| `scan-triage.md` | Source/dependency inventory, scan status, findings, exceptions and corrective verification |
| `runbook.md` | Startup, safe operation, rejection, collision, cleanup and recovery |
| `completion-evidence.md` | Actual command/exit/test results and reviewer disposition for every acceptance ID |

Use the approved shared project README, test plan, architecture decision, security checklist and completion evidence templates when available. If they are unavailable, use the brief's evidence fields as provisional guidance and mark template compliance unverified. Do not represent these proposed learner files as additions to the curriculum tree.

## 6. Testing and verification route

After creating the application, run these commands from the learner project root in the approved environment:

```bash
python -m compileall -q securelab
python -m pytest --collect-only -q
python -m pytest -q tests/test_policy.py
python -m pytest -q
```

Read collection and exit statuses before claiming a result. No tests collected, unexpected skips, import/setup failure or unsafe execution must not be reported as a pass. Keep the original expected behavior independent from implementation logic. Test positive behavior, rejected inputs, boundary values, exact output, absence of later effects, and cleanup. Use a fresh database connection to check rollback. For redaction, prove an approved event is present as well as the synthetic sentinel being absent from the tested log sinks.

After implementation, run CLI smoke checks from the trusted workspace:

```bash
python -m securelab read daily
python -m securelab publish daily
python -m securelab health
python -O -m securelab read unknown
```

Expected success outputs follow §4; the final command must exit 2, with no raw selector echoed and no success result. These are not pre-executed application results. `-O` is an explicit-validation check, not a complete security test. For regression evidence, use a disposable copy and introduce a harmless boundary defect (e.g. reject exactly 128 bytes); demonstrate the relevant existing test fails for the intended reason, restore code and rerun the full suite. Record test hash/diff before and after. Do not weaken tests, change the oracle to match a defect or run the weakened copy against real resources.

If a test fails, reduce to the smallest synthetic reproduction, write expected vs actual, classify setup/contract/implementation failure, inspect the first violated boundary, correct the root cause, rerun the targeted test and full suite. Keep debugging diagnostics synthetic and sanitized. If cleanup fails, stop and block acceptance until ownership and state are verified. See brief §8 for the full runbook and troubleshooting table.

### 6.1 Scanners and supply-chain review

Run only in the owned lab, after tool availability and provenance have been approved and relevant options checked for the installed versions. These commands are from brief milestone 7; do not execute the audit if external advisory access is not authorized.

```bash
bandit --version
bandit -r securelab -f json -o bandit-report.json
python -m pip_audit --version
python -m pip_audit --strict -f json -o pip-audit-report.json
```

Bandit evaluates selected source patterns; pip-audit checks known dependency advisories. Record scan scope, errors, skipped packages, versions, retrieval date, exit codes and findings. Review findings, fix or document justified time-limited exceptions with owner, retest and rescan. An unavailable tool or inaccessible advisory service is BLOCKED, not a clean scan. A17-09 permits recording the blocker, but this does not satisfy actual scanner execution. Do not suppress findings or skip checks for a green badge. No automatic external traffic is needed by the application. Clean scans do not establish comprehensive security, dependency authenticity or absence of malicious code.

## 7. Acceptance tracker

All statuses below are **initial learner statuses**. They do not represent results from earlier guided examples. Fill in actual evidence using brief §7 and §9. Do not remove or renumber IDs.

| ID | Required verification | Evidence to record | Initial state |
|---|---|---|---|
| A17-01 | Correct valid quantity returned | Actual read and expected value, file unchanged | Pending |
| A17-02 | Unknown IDs/actions and forbidden capability rejected before sink | Spy/no-call and state evidence | Pending |
| A17-03 | Outside symlink rejected in isolated private fixture | Actual supported-link test, no unsafe read | Pending |
| A17-04 | 127/128 accepted, 129 rejected before parser | Byte count, parser spy, independent oracle | Pending |
| A17-05 | Only fixed local child executes | Actual positive child, exact args and simulated failures | Pending |
| A17-06 | Parameterized apostrophe preserved, rollback and close | Fresh-connection state and closure | Pending |
| A17-07 | Sentinel absent from reviewed logs/streams, approved event present | Real reviewed sinks and failure cases | Pending |
| A17-08 | Threat register maps controls to tests | Diagram, T1–T10, assumptions, ownership, residual risk | Pending |
| A17-09 | Scanner reports and triage or explicit blocker | `scan-triage.md`, versions, scope/status and dependency review | Pending; scan availability must be established |
| X17-01 | Exclusive output; existing data preserved; invalid input cannot publish | Exact bytes and failure assertions | Pending |
| X17-02 | Cleanup/recovery, no retry; uncertain cleanup blocks | Injected failure and owned workspace state | Pending |
| X17-03 | Optional mock HTTP exercise OR explicit not-run rationale and SSRF design explanation | Mock results or rationale and defence | Pending decision |
| X17-04 | Explicit validation under `-O` and independent regression | Exit/status, intended red and restored green, test integrity | Pending |
| X17-05 | Reproducible setup, approved sources, operational docs and independent defence | Clean-environment record, runbook and review | Pending |

Acceptance policy follows the project brief: A17-01–08 and X17-01/02/04/05 require actual learner evidence; A17-09 requires honest reporting, and required scanner execution remains blocked if unavailable; X17-03 is optional execution with mandatory scope explanation if omitted. A failure of authorization, overwrite prevention, safety, test integrity or cleanup cannot be offset by unrelated passing checks. Apply the module completion gate and approved stage standards once available.

## 8. Submission and independent mastery

Submit the implementation, tests, synthetic fixtures and learner documentation listed in §5.2. In `completion-evidence.md`, record each ID, test node or document location, fixture and independent oracle, exact command, runtime/date, expected and actual result, exit status, collected/passed/failed/skipped counts, real vs simulated scope, state/cleanup evidence, source/test version or digest, residual risk, corrective action and reviewer disposition. Keep raw evidence private and sanitized. A digest identifies bytes; it does not establish trust or approval.

Before asking AI for feedback, independently implement the milestone, write tests, investigate at least one defect and explain the changes. Never paste credentials or confidential data. Afterward, review AI suggestions against requirements and authoritative documentation, inspect diffs, run tests, and record accepted/rejected changes. Do not delete tests, loosen validation, fabricate results or acquire unapproved packages. Complete the brief's unseen-input assessment and changed-maximum exercise (75 with 74/75/76 cases) without AI on the first attempt. Be able to explain each of the 14 technical-defence questions in brief §9.3, including TOCTOU, SSRF limits, parameterization versus authorization and scanner limitations.

| State | Meaning |
|---|---|
| Pending | Work or evidence not yet supplied |
| Needs rework | Requirement or independent demonstration failed |
| Blocked | Required tool, platform, prerequisite, evidence or cleanup unavailable |
| Pass | Applicable requirement evidenced and reviewed; no implied universal security |

Project completion is not inferred from reading the brief, running the four guided tests, or receiving generated documentation. A learner must independently demonstrate the capstone and receive the applicable review disposition. Transfer verified patterns to stage projects 02 (log investigation), 06 (validation library), 07 (concurrent API collector), and 09 (plugin-based task engine). Return to the module-level `README.md`, `completion-gate.md`, `practice-questions.md` and `roadmap-Secure-Python-Coding.md` when those scheduled documents are available; these are future navigation targets, not delivered by this project index.
