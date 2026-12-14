# Module 17 — Secure Python Coding

> Module entry point · Python 3.13 · Category file 31/69 · Module file 15/18 (scheduled inventory)

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`

## 1. Start here

Secure coding means designing software so that untrusted data cannot select unauthorized operations or reach sensitive resources without appropriate controls. The objective of this module is to identify application-level trust boundaries, implement defensive controls and independently demonstrate their effectiveness and limitations. It builds on the programming, resource management, design and testing foundations of the preceding modules. It prepares you for reliable application startup, secure logging, repeatable jobs and advanced verification in later modules.

**First action:** complete the readiness check in §3, then open [17.01 — Untrusted input and injection risks](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md). Follow §4 rather than sorting the lesson numbers. Once the lessons are mastered, start the [project index](Projects/README.md), then read the [project specification](Projects/01-secure-file-and-command-validation-lab.md). Use the module assessment and completion gate once those scheduled files are available.

The category roadmap estimates **24–38 hours for the module, including the project**. The project brief separately estimates 8–12 hours within that total, excluding remediation. These are planning estimates, not measured durations or deadlines. Do not advance merely because the allotted time has expired. Use a private learner workspace separate from this curriculum directory.

### Objectives and non-goals

By the end, you should independently be able to:

- Draw the data flow, identify assets and trust assumptions, and turn risks into verifiable security requirements.
- Validate untrusted inputs explicitly, enforce size and semantic constraints, and separate data from instructions at sensitive sinks.
- Design narrow file, subprocess and SQLite interfaces; verify rejection, rollback, no overwrite and resource cleanup.
- Choose appropriate established cryptographic mechanisms, protect synthetic credentials and prevent sensitive diagnostic disclosure.
- Explain SSRF and destination controls; verify them with offline mock transports, without issuing live requests.
- Review source security and dependency evidence, recognize supply-chain risks and explain what scanners, hashes and origin policies do not prove.
- Implement, debug, test, document and independently defend the integrated lab, including limitations and residual risks.

This module owns Python-level defensive coding, not offensive security, penetration testing, enterprise IAM, a general-purpose shell/file/URL interface, distributed security architecture, custom cryptography or complete production assurance. M18 owns broader operational reliability; M20 owns advanced test architecture. A green test suite or clean scanner output does not certify a system as secure.

## 2. Complete original module tree

```text
17-Secure-Python-Coding/
├── SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/
│   ├── 01-untrusted-input-and-injection-risks.md
│   ├── 08-threat-modelling-small-python-services.md
│   └── 10-trust-boundaries-resource-exhaustion-and-input-size-limits.md
├── SC02-Unsafe-Data-Files-Commands-and-Database-Access/
│   ├── 02-unsafe-deserialization.md
│   ├── 03-path-traversal-and-safe-file-handling.md
│   ├── 04-shell-and-subprocess-injection.md
│   └── 09-parameterized-sql-and-safe-local-database-access.md
├── SC03-Secrets-Cryptography-and-Secure-Configuration/
│   ├── 05-secrets-tokens-and-cryptography-basics.md
│   └── 11-secure-configuration-and-secret-redaction-tests.md
├── SC04-Network-Request-Security/
│   └── 06-ssrf-and-safe-http-clients.md
├── SC05-Security-Scanning-and-Dependency-Supply-Chain/
│   ├── 07-static-analysis-with-bandit-and-pip-audit.md
│   └── 12-dependency-confusion-typosquatting-and-trusted-package-indexes.md
├── Projects/
│   ├── 01-secure-file-and-command-validation-lab.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Secure-Python-Coding.md
```

The original names and hierarchy are preserved. The 18 scheduled files comprise twelve topic lessons, two project documents and four root documents. Review reports are separate evidence, not additional curriculum entries. Relative navigation assumes files are saved in the original locations; the flat downloaded filenames must be placed into their corresponding folders by the learner. The final three root documents are scheduled, not yet delivered.

### 2.1 Subcategory responsibilities

| Subcategory | Responsibility and exit evidence |
|---|---|
| [SC01 — Threat Modelling, Trust Boundaries and Input Validation](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/) | Identify untrusted data and protected sinks; produce a threat model and bounded contracts before implementing controls. |
| [SC02 — Unsafe Data, Files, Commands and Database Access](SC02-Unsafe-Data-Files-Commands-and-Database-Access/) | Prevent unsafe loading, unauthorized file/process selection and SQL grammar injection; prove no protected effect on invalid requests. |
| [SC03 — Secrets, Cryptography and Secure Configuration](SC03-Secrets-Cryptography-and-Secure-Configuration/) | Choose established security primitives; protect configuration, credentials and diagnostics across failure paths. |
| [SC04 — Network Request Security](SC04-Network-Request-Security/) | Verify fixed destination policy and resource bounds using mock HTTP; explain residual network risks. |
| [SC05 — Security Scanning and Dependency Supply Chain](SC05-Security-Scanning-and-Dependency-Supply-Chain/) | Review source findings, known dependency advisories, artifact integrity and authorized origins; document limitations. |
| [Projects](Projects/) | Integrate controls in an independently implemented local application with evidence. |

## 3. Prerequisites and entry readiness

The category roadmap requires M09, M06–07, M08, relevant M14 utilities and M15 serialization, with M11 interface knowledge helpful. M16 boundary design is a useful bridge. M01–05 and the preceding Computer Fundamentals discipline underpin these skills; prior completion is not inferred from file generation.

| Prior module / knowledge | Required ability | Revision action if blocked |
|---|---|---|
| M01–05 programming foundations | Read conditions, types, functions, collections and invariants | Implement a small pure function and independently calculate its expected output. |
| M06 exceptions and resources | Explicit validation, specific exceptions, `with` and cleanup | Demonstrate rejection and closure; explain why application checks must not rely on `assert`. |
| M07 files, data and CLI | Text/bytes, JSON, paths, stdout/stderr and environment input | Parse a synthetic record in a temporary directory, distinguishing missing and malformed fields. |
| M08 packages and dependencies | Isolated environments, approved dependency installation, Git and reproducibility | Recreate an environment using reviewed dependencies; explain lockfile and artifact checks. |
| M09 testing/debugging | pytest, boundary/negative tests, regression-first repair, isolated fixtures | Write a failing test for a known local bug, fix it and rerun without weakening assertions. |
| M11 typing and contracts (helpful) | Explain runtime validation versus annotations; separate interface from implementation | Sketch an adapter interface and identify a test double. |
| M14 standard library | pathlib, subprocess, SQLite, cryptographic utilities and HTTP basics | Explain path resolution, fixed argv, connection closure and HTTP request/response flow. |
| M15 bytes and serialization | Distinguish UTF-8 bytes, JSON data and executable reconstruction | Explain why untrusted object loading is unsafe and byte limits differ from character limits. |
| M16 design principles (helpful) | Separate side effects and policy | Draw a policy-to-adapter dependency direction. |

### 3.1 Independent readiness diagnostic

- [ ] Implement a quantity validator accepting exact integers 0 through 100; reject `True`, missing input, -1 and 101. Determine expected results before implementation.
- [ ] Explain which input is trusted for a CLI, a file and a model-produced tool request, and who may influence each.
- [ ] Demonstrate temporary-directory cleanup in a normal and failing path.
- [ ] Explain a failing pytest test, its root cause and a focused regression-first fix.
- [ ] Explain why a parameterized SQL value does not authorize access, and why `shell=False` alone is not a complete process policy.
- [ ] Identify an approved interpreter and dependency source; distinguish a documented command from a command you actually executed.

Start with pending readiness. If any required item is missing, revisit the appropriate prerequisite and record your independent result. Do not treat this checklist as a substitute for the formal stage or module gate.

## 4. Recommended learning sequence and file-by-file navigation

The category roadmap's original sequence is `01 → 08 → 10 → 02 → 03 → 04 → 09 → 05 → 11 → 06 → 07`. It omits 17.12 despite listing that lesson and requiring all M17 material for the project. The explicit generation schedule includes 17.12 after 17.07; this index uses that complete sequence for study without renumbering or changing the original tree. This is an instructional sequencing clarification, not a formal change to curriculum policy. The roadmap also gives 17.08 a broad prerequisite of 17.01–07 with permission for an early introduction; read its initial threat model early, then revisit it after the individual controls. Do not claim mastery of controls before studying them.

| Study order | Lesson | What to learn | Evidence to produce |
|---:|---|---|---|
| 1 | [17.01 Untrusted input and injection risks](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md) | Classify input sources and distinguish validation, authorization, parameter binding and context-specific encoding. | Trace a selector to its sink; show valid literal punctuation is preserved and rejected selectors have no protected effect. |
| 2 | [17.08 Threat modelling small Python services](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/08-threat-modelling-small-python-services.md) | Identify assets, actors, data flows, trust boundaries, misuse, controls and residual risks. | Produce a threat register with owners and test references; defend risk prioritization. |
| 3 | [17.10 Trust boundaries, resource exhaustion and input-size limits](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/10-trust-boundaries-resource-exhaustion-and-input-size-limits.md) | Bound input, record counts, processing, output and cleanup; distinguish cooperative budgets from hard isolation. | Test exact limit, limit+1, short reads and rejection before downstream parsing. |
| 4 | [17.02 Unsafe deserialization](SC02-Unsafe-Data-Files-Commands-and-Database-Access/02-unsafe-deserialization.md) | Choose data-only formats for untrusted data; reject executable object formats and validate schema and size. | Prove unsupported formats never reach an unsafe loader; test malformed and invalid JSON. |
| 5 | [17.03 Path traversal and safe file handling](SC02-Unsafe-Data-Files-Commands-and-Database-Access/03-path-traversal-and-safe-file-handling.md) | Use fixed IDs, trusted roots, containment, safe creation and recognize link/race limitations. | Verify unknown ID and static outside-link rejection, exclusive creation and cleanup. |
| 6 | [17.04 Shell and subprocess injection](SC02-Unsafe-Data-Files-Commands-and-Database-Access/04-shell-and-subprocess-injection.md) | Separate instructions from data, prefer native APIs, restrict executable and argv, environment and duration. | Show zero child invocations for rejection and verify the fixed benign child and its failure handling. |
| 7 | [17.09 Parameterized SQL and safe local database access](SC02-Unsafe-Data-Files-Commands-and-Database-Access/09-parameterized-sql-and-safe-local-database-access.md) | Bind data values, allowlist dynamic identifiers, enforce authorization and manage transactions and connection closure. | Preserve an apostrophe as data; demonstrate rollback and verify state via a fresh connection. |
| 8 | [17.05 Secrets, tokens and cryptography basics](SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md) | Distinguish secure randomness, hashing, MACs, password hashing, encryption, signatures and credential lifecycle. | Use synthetic inputs with established libraries; explain the choice of primitive and rotation/revocation limitations. |
| 9 | [17.11 Secure configuration and secret-redaction tests](SC03-Secrets-Cryptography-and-Secure-Configuration/11-secure-configuration-and-secret-redaction-tests.md) | Validate configuration and restrict diagnostic fields; protect secrets across representations and failure paths. | Verify safe fields are emitted and a synthetic sentinel is absent from tested sinks. |
| 10 | [17.06 SSRF and safe HTTP clients](SC04-Network-Request-Security/06-ssrf-and-safe-http-clients.md) | Restrict destination selection, redirects, response sizes and timeouts; explain DNS, TLS and egress limitations. | Use mock transport only; prove rejected operations never invoke it and redirects are not followed. |
| 11 | [17.07 Static analysis with Bandit and pip-audit](SC05-Security-Scanning-and-Dependency-Supply-Chain/07-static-analysis-with-bandit-and-pip-audit.md) | Distinguish source patterns from known dependency advisories; triage findings, suppressions and incomplete evidence. | Record actual scan results or explicit blockers; never present synthetic reports as real scans. |
| 12 | [17.12 Dependency confusion, typosquatting and trusted package indexes](SC05-Security-Scanning-and-Dependency-Supply-Chain/12-dependency-confusion-typosquatting-and-trusted-package-indexes.md) | Review names, approved origins, resolution policy, pins, hashes, transitive dependencies and provenance. | Review a fictional manifest and verify integrity using harmless local artifacts; distinguish hash checks from trust. |

### 4.1 Supporting files and project navigation

| Scheduled module position | File | Purpose | Content status |
|---:|---|---|---|
| 13/18 | [01-secure-file-and-command-validation-lab.md](Projects/01-secure-file-and-command-validation-lab.md) | Integrated independent project brief; contracts, threat model, milestones and acceptance tests | Generated candidate |
| 14/18 | [Projects/README.md](Projects/README.md) | Practical orientation, setup, evidence and acceptance tracker | Generated candidate |
| 15/18 | `README.md` (this file) | Central entry point and cross-file navigation | Current candidate |
| 16/18 | [completion-gate.md](completion-gate.md) | Formal module completion conditions, evidence and remediation | Scheduled; not yet available |
| 17/18 | [practice-questions.md](practice-questions.md) | Retrieval practice, applied reasoning and independent assessment | Scheduled; not yet available |
| 18/18 | [roadmap-Secure-Python-Coding.md](roadmap-Secure-Python-Coding.md) | Detailed sequencing and study plan | Scheduled; not yet available |

All twelve lesson files have been generated as reviewed candidates; their formal freeze and learner mastery are not established. Do not confuse file-generation order with the order in which you use assessment material. Read practice questions after relevant lessons and use the completion gate to review the finished evidence packet. Links marked scheduled will not resolve until their documents are delivered.

## 5. Computing environment and tools

Use a private, non-production Linux/POSIX learner workspace under an ordinary user account. The instructional baseline is Python 3.13; the category roadmap records CPython 3.13.5 as its observed runtime, not a universal patch-version requirement. Record your actual interpreter, OS and installed dependency versions. Some filesystem and process labs have POSIX-specific assumptions; Windows/macOS support must be tested or explicitly marked blocked. A venv is dependency isolation, not an OS security sandbox.

| Tool or library | Purpose / scope |
|---|---|
| Python standard library (`pathlib`, `tempfile`, `json`, `subprocess`, `sqlite3`, `secrets`, `hashlib`, `hmac`, `logging`, `unittest.mock`, `urllib.parse`, `ipaddress`) | Core mechanisms and controlled local demonstrations |
| pytest | Boundary, failure, regression and isolation verification; inspect collection and actual outcomes |
| Git and existing M08 quality tooling | Small diffs, review, reproducibility; use approved configuration |
| Cryptography and argon2-cffi | 17.05 established-library demonstrations, with approved versions only |
| python-dotenv | 17.11 controlled configuration demonstration, no real secrets |
| HTTPX | 17.06 mock-only network exercise; optional capstone HTTP extension |
| Bandit and pip-audit | 17.07 source and dependency analysis; actual execution separately authorized and evidence required |
| pip / uv | 17.12 package resolution and approved origin review; use version-specific documented workflows |

The individual lessons specify their exact example environments. Do not combine all packages into one unreviewed environment. No paid API, cloud account, GPU, public service or production database is required. Dependency acquisition and advisory lookups are separate approved activities, not behavior of lab applications.

### 5.1 Setup and evidence

In a new private workspace with Python 3.13 installed, run these POSIX commands. On Windows the virtual environment layout differs; prefer the supported lab environment or document adaptations.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
```

Install dependencies only after reviewing the complete pinned dependency inventory, provenance, applicable hashes and approved source. Where a vetted local wheelhouse and complete reviewed hashed requirements file are available, the project index documents the installation workflow. Do not invent hashes, install deceptive packages, mix unapproved indexes or treat a hash as evidence of package safety. If the approved dependency set is unavailable, mark the affected setup blocked. See [project setup](Projects/README.md#3-environment-and-setup), [17.12](SC05-Security-Scanning-and-Dependency-Supply-Chain/12-dependency-confusion-typosquatting-and-trusted-package-indexes.md) and the relevant lesson's version notes.

From the root of your learner implementation, once pytest is installed and test files exist:

```bash
python -m pytest --version
python -m pytest --collect-only -q
python -m pytest -q
```

Record command, exit status, collection count, actual passed/failed/skipped results, interpreter and dependency versions. An empty collection, a skipped critical check or a mocked-out control is not proof. Scanner commands are in 17.07; inspect actual errors, scope and dependency advisory coverage instead of reporting only a clean exit. The earlier scanner lesson reported acquisition blockers; do not infer that those tools are now available. Verify your own environment.

Setup references: [Python 3.13 venv](https://docs.python.org/3.13/library/venv.html), [pytest invocation](https://docs.pytest.org/en/stable/how-to/usage.html), [pip secure installs](https://pip.pypa.io/en/stable/topics/secure-installs/). For security mechanisms use the source registers of the linked lessons.

## 6. Learning and engineering workflow

For each lesson, follow this cycle:

1. Read its purpose, prerequisites and contract; predict behavior and identify a sensitive sink before coding.
2. Work through the guided demonstration in a disposable synthetic workspace; record expected and actual outcomes separately.
3. Reimplement the core idea without copying the solution. Write tests from the stated contract, not from the implementation's branches.
4. Test valid, exact-boundary, invalid, unauthorized and failure cases where applicable. Check observable state and resource closure, not just an exception string. For rejected selectors, check protected adapters were not invoked.
5. Diagnose a failure using a minimal reproduction and a hypothesis; add a regression, make a focused correction and rerun the relevant and full suites. Keep the original test expectations intact.
6. Record the threat model or updated control-to-test mapping, actual evidence, limits and residual risks. Revisit the initial threat model when a new sink or assumption is introduced.
7. Solve the independent exercise and explain the mechanism and trade-off without AI on the first attempt. Use AI afterward for review; inspect all changes and validate claims independently.

A useful evidence row contains requirement ID, input class, expected outcome, actual result, test/command, environment, relevant state or cleanup, source/test revision, limitations and disposition. Never copy a reference result into your own observed column. Record not-run and blocked checks explicitly. Work in small increments; avoid speculative architectural layers and unnecessary dependencies.

### 6.1 Authorization, safety and resource management

- Use harness-owned temporary directories, synthetic records, synthetic sentinel credentials, in-memory or disposable SQLite and mock HTTP. Do not touch personal files, real credentials, production resources, public systems or unauthorized targets.
- Prefer narrow allowlists and fixed adapters. Validate before sensitive effects; apply context-specific protections at sinks. Authorization is distinct from validation. Do not build a universal sanitizer.
- Use only the fixed benign child described by the lesson/project; no arbitrary user-selected command or executable. Restrict duration and output. A timeout does not universally guarantee process-tree termination.
- Bound bytes, records, processing and output; avoid heavy workloads. Reject executable object formats for untrusted data. Use established cryptographic libraries and synthetic data only.
- Close resources using appropriate context managers or explicit cleanup. Check known temporary paths only; never recursively remove a path taken from untrusted input. Record cleanup failures and stop further unsafe effects.
- Do not assume path resolution is race-proof, SQL binding replaces authorization, mock HTTP proves network enforcement, or redaction tests cover every sink. No live network probing or deceptive package publication.
- Use narrowly scoped safe diagnostics. Never place real credentials or private data in logs, test output, Git, evidence or AI prompts. If a real secret is exposed, follow the authorized rotation/revocation procedure rather than testing it.

## 7. Integrated practical project

Start [Projects/README.md](Projects/README.md) after the twelve topics. The [Secure File and Command Validation Lab](Projects/01-secure-file-and-command-validation-lab.md) is the authoritative detailed implementation contract. It requires you to build the application independently; guided specimens do not constitute the capstone.

Core scope: accept the fixed `daily` report ID and read only its mapped `daily.json` in a trusted temporary root; allow a strict JSON integer quantity 0–100, with a 128-byte input limit; support the brief's `publish` report operation with exclusive output creation; permit only the fixed benign `health` child process, with the brief's two-second timeout. Use capability checks and safe errors. The required local SQLite extension verifies parameter binding and rollback; the HTTP extension is optional and mock-only. The exact request, output, error, resource and environment contracts remain in the brief and project index, not redefined here.

Follow milestones 0–7 in the project index: design/threat model, policy, bounded parser, safe files, safe child, secure diagnostics, database/optional HTTP, and scanner/evidence/independent defence. Preserve all nine original A17 acceptance IDs and five supplementary X17 IDs. Use the [acceptance tracker](Projects/README.md#7-acceptance-tracker) and the specification's full test plan. A scanner blocker may be documented for A17-09 but does not mean a required scan was performed or that formal module completion is passed.

Expected learner deliverables include implementation and automated tests, synthetic fixtures, setup and dependency evidence, data-flow diagram, threat register, test plan and control-to-test matrix, architecture decisions, safe logs, scanner reports or blockers, cleanup/recovery evidence, runbook and independent defence. These are learner-created workspace artifacts, not additions to the original curriculum tree. Use the approved shared templates when available; do not infer approval from an illustrative template name.

## 8. Assessment, completion and remediation

Use [practice-questions.md](practice-questions.md) (scheduled) for retrieval and written reasoning, and [completion-gate.md](completion-gate.md) (scheduled) for the formal review. Until these documents and applicable stage standards are available, the following is a readiness summary, not a substitute for the approved gate.

| Requirement | Evidence expected | Initial learner status |
|---|---|---|
| Twelve lesson mastery checks | Independent implementations, test logs, mechanism and limitation explanations | Pending |
| Threat model and boundary reasoning | Data flows, assets, threats, controls, test IDs and residual risks | Pending |
| Integrated lab | All applicable project requirements with original A17 and supplementary X17 evidence | Pending |
| Security and resource safety | No unauthorized exercise; tested rejection and cleanup; scanner status honestly recorded | Pending |
| Independent assessment | Unseen synthetic ID, malformed JSON and sentinel cases; changed-requirement exercise and verbal defence | Pending |
| Reviewed evidence packet | Versions, test counts, failures/skips, source revisions, limitations and reviewer disposition | Pending |

Use **PENDING** for unsupplied evidence, **NEEDS REWORK** for a failed requirement, **BLOCKED** when a required tool, prerequisite or approval is missing, and **PASS** only for evidenced, reviewed applicable requirements. Never mark an unexecuted check passed. Optional work may be out of scope only if documented as such; this cannot waive mandatory controls. The actual gate and approved stage governance take precedence when available.

If a check fails, return to the specific lesson, reproduce the failure, correct the root cause, rerun the targeted and full tests, and update evidence without weakening the acceptance oracle. For unsafe execution or cleanup failure, stop the affected activity and document the blocker. Do not advance to M18 on the basis of a generated file or a green guided specimen alone. Learner completion and formal curriculum freeze are separate review decisions.

## 9. Downstream curriculum relationships

| Next context | What transfers from M17 | Boundary |
|---|---|---|
| [M18 — Production Habits for Python Programs](../18-Production-Habits-for-Python-Programs/) | Validated configuration, safe logging, bounded failure behavior, least privilege and safe writes | M18 owns broader startup, idempotency, retries, recovery and runbooks. |
| [M20 — Advanced Testing and Test Architecture](../20-Advanced-Testing-and-Test-Architecture/) | Security contracts, rejection tests, independent oracles, isolation and regression evidence | Advanced coverage, mutation, property tests, runtime matrices and CI are M20 topics. |
| M19 concurrency and M21 profiling | Resource limits, safety assumptions and reproducible tests | Concurrent filesystem races and hard resource isolation are not solved by this module. |
| M22 packaging and M23 code review | Approved origins, dependency review and AI-generated code verification | Packaging/publishing and broader AI-assisted review workflows belong to those modules. |
| Stage project 02 — log investigation; 06 — validation library; 07 — concurrent API collector; 09 — plugin-based task engine | Safe diagnostics, reusable contracts, fixed destination policy and restricted operation registries | Reapply controls to each new threat model; do not assume automatic transfer of assurance. |
| Later Data, DevOps/SRE, ML/MLOps, AI and agent engineering | Untrusted data ingestion, model/artifact provenance, safe tool arguments, credentials, dependency and service boundaries | Cloud IAM, distributed resource controls, model evaluation and enterprise security require later study. |

Before moving on, independently explain why input validation cannot substitute for authorization or parameterization; why untrusted model-produced arguments remain untrusted; why scanner evidence is limited; and why observed test results only support the exercised cases. Keep the threat register and evidence as reusable engineering artifacts.
