# Security and Data Handling Checklist — Learning Guide and Reusable Review Record

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Target folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — reviewed candidate, not formally frozen

## 1. Purpose and learning outcomes

Security means protecting software and its data against unauthorized access, modification, disclosure and disruption. It is part of specifying, implementing, testing and operating software, not a separate activity to perform after a program works. A correctly calculated result is not acceptable if producing it exposes someone else's information or damages a file.

This guide establishes reusable foundational checks for every Python learning activity. It does not certify a project, replace a threat model or compliance assessment, or authorize security testing of third-party systems. Detailed implementation belongs to the stage's secure-programming and production-engineering modules. Use [the shared README](README.md) for policy precedence, [the coding exercise template](coding-exercise-template.md) for requirements, [the code review checklist](code-review-checklist.md) for general change review, [the ADR template](architecture-decision-record-template.md) for significant decisions, and [the completion evidence template](completion-evidence-template.md) for actual observations. The [test plan](test-plan-and-edge-case-template.md) owns reusable test design; its file is scheduled subsequently. The [project README template](project-readme-template.md) owns user-facing safe setup; the [lesson template](lesson-template.md) owns instruction.

After learning and practicing this file, you should independently be able to:

- Identify assets, data flows, actors, permissions and trust boundaries in a small program.
- Select synthetic inputs, explain data rights, and collect and retain only necessary information.
- Reject malformed input and unsafe paths; distinguish validation from authorization and injection prevention.
- Separate configuration from secrets and explain safe storage, runtime injection, logging and leak response.
- Recognize unsafe serialization, command execution, database interaction, network requests and dependency installation.
- Design bounded, authorized local tests with independent expected outcomes; reproduce a defect and verify its correction.
- Review AI-generated changes and their tests, record residual risk and decide whether an acceptance gate can pass.

## 2. Fundamentals and progression

### 2.1 A mental model for security

| Concept | Meaning | Everyday programming example |
|---|---|---|
| Asset | Something worth protecting | Source code, file contents, credentials, test evidence |
| Confidentiality | Only authorized parties can obtain information | Do not include raw private records in a report |
| Integrity | Prevent or detect unauthorized changes | Validate records before writing; preserve originals |
| Availability | Authorized users can obtain service when needed | Bound work and recover cleanly from errors |
| Privacy | Responsible handling of information about people, including purpose, rights and minimization | Do not collect real identities for a toy exercise |
| Threat | A possible cause of harm | Untrusted input selects an unintended file |
| Vulnerability | A weakness that could enable harm | Missing path containment check |
| Risk | Potential harm in context, considering likelihood and impact | Exposure of logs to an unintended reader |
| Control | A measure that reduces risk | Read only from an approved root; reject unsafe paths |
| Trust boundary | Where data or execution crosses between different trust or permission domains | Console input enters a file-reading function |
| Authentication | Establish who or what is acting | Verify identity before entering a protected service |
| Authorization | Decide what that actor may do | Permit only the actor's own records |
| Least privilege | Grant only the permissions needed for a task | Read-only access to fixture files |
| Defense in depth | Use complementary controls, not one assumed-perfect defense | Input checks plus restricted filesystem permissions |

Think of a library with a public reception area and a staff-only archive. A form may be perfectly filled out yet its submitter may not have permission to enter the archive. Similarly, valid data is not necessarily authorized data. Validation checks form and meaning; authorization checks permitted actions. Neither a type annotation nor a successful parse proves authorization.

Before writing code, sketch the boundary:

```text
untrusted input → validate contract → authorize scope → bounded operation
                                                       ↓
                   safe error / minimal result ← checked output
                                                       ↓
                                      sanitized evidence and cleanup
```

Draw separate boundaries for file storage, databases, network services, plugin code and AI providers when applicable. For each arrow, ask: who controls the input? what can be read or changed? what could go wrong? what prevents it? how will I know the control works? A boundary diagram is a hypothesis about the system; test its claims.

### 2.2 Prerequisites and depth

| Level | Prerequisites | What to do now | Evidence |
|---|---|---|---|
| Entry | Computer Fundamentals: directories, terminal, data and permissions | Use an invented dataset and dedicated folder; identify sensitive fields; review what you would share | Annotated data flow and short checklist |
| Beginner | Modules 01–05: values, conditions, functions, collections | Define accepted types and ranges; predict invalid cases; never print a secret | Hand trace and manual checks |
| Intermediate | Modules 06–09: exceptions, file I/O, environments, Git, testing (in prerequisite order) | Use local temporary fixtures, safe configuration, negative tests, sanitized errors and tracked-file inspection | Test output, review findings, retest |
| Advanced within stage | Relevant design, secure programming, serialization, networking, packaging, concurrency and runtime modules | Bound workloads, verify dependency provenance, design recovery, review plugin trust and test permission failure | Requirement-linked security evidence and limitations |

Do not install scanners, create cloud accounts or learn OS-specific low-level security APIs simply to complete this shared guide. Follow the actual stage prerequisite map and supported runtime selection. A Python virtual environment separates dependencies; it does not restrict a program's ability to read your files or use your network.

## 3. Engineering principles and practical guidance

### 3.1 Data classification, rights and lifecycle

Begin with an inventory: data field, source, purpose, permitted use, access, retention and disposal. Prefer synthetic data (invented for testing) rather than real expense records, account details, employee records or production logs. Synthetic data derived from real records can still leak information; do not assume a transformation makes it anonymous. Publicly accessible material can have license, consent or usage restrictions. Check rights before reuse, sharing, training or sending data to an AI provider.

Use this illustrative classification scheme, not a legal or organizational classification standard:

| Class | Example | Handling in this stage |
|---|---|---|
| Synthetic / approved public | Invented item IDs, permitted sample data | Use only within stated rights; inspect before publishing |
| Internal | Unpublished project details or repository | Share only with authorized people and tools |
| Confidential / personal | Customer records, personal logs, financial data | Do not use in ordinary practice; require explicit authorization and justified controls |
| Secret | Password, private key, API credential | Never put actual values in lessons, prompts, tracked files, fixtures or evidence |

Data minimization means collecting only fields necessary for a stated task. A log-counting program needs severity counts, not message bodies in its public report. If a report does not need identifiers, omit them rather than merely obscuring them. Redaction removes or masks sensitive values for a particular output; it does not automatically make the remaining dataset anonymous. Hashing personal identifiers does not necessarily anonymize them either.

Lifecycle: plan purpose and rights → acquire minimum data → restrict access and use → store only needed copies → share approved outputs → expire and dispose. Record locations of temporary files, exports, logs, caches, backups and notebook outputs. Delete only intended disposable fixtures. Ordinary deletion is not a guarantee of physical erasure or removal from all copies; escalate real-data disposal to the responsible owner. Prefer not creating sensitive copies in the first place. Where encryption is required, use approved mechanisms and separate key management; do not invent your own encryption. Encryption does not replace access control, nor prevent misuse by a permitted process.

### 3.2 Validate at the boundary

Define the contract before implementing. For a quantity, decide whether it must be an integer, whether zero is valid, the permitted maximum, and how rejection is communicated. `bool` is a subclass of `int` in Python; if the domain requires an exact built-in integer, check that explicitly. Syntactic validation checks the shape or format; semantic validation checks meaning (for example, a valid date that is outside the permitted reporting window). Type hints alone do not enforce input constraints at runtime.

Use known allowed choices where feasible. Bound string length, file bytes, record counts, nesting and numeric ranges according to the task. Validate again at a new trust boundary rather than assuming all upstream checks remain applicable. Reject unexpected fields when the contract requires a closed schema. For complex text, use a parser suited to the format; a regular expression alone is not a universal security solution. Use context-specific safe interfaces for SQL, shells and output encoding. Do not try to solve every injection problem by stripping a list of suspicious characters.

Test positive and negative behavior. A negative test verifies that an operation is rejected or safely handled, including absence of forbidden side effects. Expected failures should not disclose raw input. Never catch every exception and silently report success. Preserve enough internal diagnostic information for authorized troubleshooting, without exposing secrets to the public. Distinguish user-facing messages from restricted diagnostic records.

### 3.3 Files, directories and safe storage

Before reading or writing, identify an approved root, intended input files, allowed output names, and permission requirements. A relative path is interpreted in a context; it is not automatically safe. Reject unwanted absolute or drive-relative paths and traversal according to the platform contract. Resolve relevant filesystem links before checking containment. Use path-component comparisons, not string-prefix checks: a sibling directory can share a textual prefix with the approved root. Do not allow the input user to choose the supposedly trusted root.

Use temporary directories for tests, context managers to close files, explicit encoding, bounded reads, and safe output creation. Define overwrite behavior before writing; an exclusive-create operation can reject a pre-existing file where appropriate. For important persistent records, use a tested transaction or safe replacement approach and retain recovery evidence. Atomic replacement and durable persistence are distinct; neither is automatic across all filesystems. Avoid recursive deletion or broad permission changes as a learning shortcut.

A resolve/check/open sequence is suitable only in a controlled local fixture directory where untrusted parties cannot change paths or replace files concurrently. It is not a race-proof sandbox: time-of-check/time-of-use races, hard links, special files, mounts and platform-specific path behavior require stronger isolation and OS-specific safe access designs. In production, apply restricted identities, controlled mounts and appropriate descriptor-based or platform-native protections. Do not claim containment merely because a path passed a lexical check.

### 3.4 Configuration and credentials

Configuration controls behavior (for example, log level or input limit). A secret grants access or protects information. Keep secrets separate from ordinary settings, load only what is needed at runtime, and fail safely on missing required configuration. Avoid logging entire environment mappings, full connection strings, request headers or process arguments containing secrets. Environment variables are not inherently encrypted and may be exposed through inherited processes, diagnostics or platform facilities. Python does not automatically load `.env` files; a chosen loader or environment setup must do so explicitly.

A safe `.env.example` documents names and non-secret defaults, for example:

```dotenv
APP_MODE=local
LOG_LEVEL=INFO
API_TOKEN=
```

The empty token here is intentional: the offline exercise requires no credential. A real integration should reject missing credentials where authentication is required. Never populate an example with an actual secret or use a shared production token for practice. Prefer approved secret stores and short-lived, scoped credentials for real systems. Do not pass secrets as command-line arguments where they may be exposed. Restrict access to any local secret file.

A typical project `.gitignore` can exclude `.env` and `.env.*` while permitting the example (`!.env.example`); verify patterns against the repository. Ignore rules do not untrack existing Git files or remove history. Before committing or sharing, inspect changed paths, staged content, outputs and artifacts locally. Secret scanners are helpful but incomplete; do not paste secret-containing findings into public evidence. If a real credential is exposed: stop sharing, notify the responsible owner, revoke or rotate promptly using authorized mechanisms, assess use and copies, correct the source and verify the replacement control. Repository history cleanup may be needed but does not undo exposure or replace rotation. Do not perform history rewriting on a shared repository without authorization.

### 3.5 Logging and public evidence

Decide what needs to be logged: event code, timestamp if useful, bounded counts and a non-sensitive correlation identifier. Prefer constructing an approved output from allowed fields rather than copying raw records and attempting to remove all secrets afterward. Avoid passwords, tokens, private keys, full personal records and unneeded message bodies. Sanitize control characters and bound untrusted log fields to prevent misleading records. Restrict log access, retention and integrity; logs themselves are a data store. A log entry that says “access denied” does not prove an authorization check actually happened.

For practice, use the literal fake marker `DEMO_SECRET_NOT_REAL`. It is not a credential. Test that public output and error text do not contain it. Do not use actual private logs to prove redaction. Avoid dumping notebooks, terminal history, crash reports, full environment variables or screenshots into public portfolios. Review rendered outputs and files, not just source cells.

### 3.6 Serialization, commands and database interaction

Serialization transforms data into a storable or transferable representation; deserialization reconstructs it. Never unpickle untrusted content or load formats that can execute untrusted code. JSON is a useful data-only option for ordinary records, but parsing JSON does not validate its schema, guarantee safety from excessive resource consumption or establish authorization. Bound input before parsing and validate structure afterward. Treat archives and compressed data as potentially large after extraction; control destination paths, count and expanded size. Detailed formats and archive handling belong in subsequent modules.

Do not execute untrusted strings as Python code (`eval` or `exec`) or as shell commands. Prefer direct Python library operations. If external execution is justified, use a reviewed fixed executable and explicit argument list, generally with `shell=False`, and validate operands; avoid batch/shell wrappers and untrusted executable lookup. Set appropriate working directory, privileges, timeout and output limits; consider subprocess descendants and platform-specific behavior. `shell=False` does not prevent all argument injection, unsafe executable behavior or resource abuse. Do not run generated commands until you understand their effect.

In databases, bind values via the database driver's parameter interface rather than string interpolation. For example, with SQLite an existing authorized connection can execute `connection.execute("SELECT quantity FROM inventory WHERE item_id = ?", (item_id,))`. This separates a value from SQL syntax; it is not a permission check and placeholders do not substitute SQL identifiers. Choose dynamic identifiers from explicit trusted mappings. Use restricted database identities where supported, transactions and rollback for writes, and synthetic local fixtures. Do not connect to real databases for these shared exercises. The SQL example is illustrative, not an executed database demonstration in this file.

### 3.7 Network, resource and dependency safety

Use local mocks by default. For an authorized HTTP integration, set approved destinations and methods; validate destinations and redirect behavior, enforce network boundaries and do not disable TLS certificate verification. User-controlled URLs may reach unintended internal systems; a superficial URL string check is insufficient. Define connection/read deadlines and overall time budget, maximum response size, bounded retries, rate limits and concurrency. Retries can duplicate side effects; use appropriate idempotency and confirm unknown outcomes. Network costs and data transfers require explicit authorization. Do not probe external hosts or live credentials during practice.

Availability is a security concern: reject oversized input before expensive work, use bounded queues and buffers, constrain worker counts, avoid unbounded retries, release files and connections on failures, and document acceptable resource limits. A timeout is not a complete resource limit. Streaming reduces peak memory only if downstream work is bounded. Measure resource behavior in a safe, controlled workload after studying the relevant modules.

Before installing a dependency, confirm the exact package identity, maintainer/source, license, supported runtime, approved version and dependency changes. A name that looks familiar may not be the intended package. Do not install packages recommended by an AI without verifying them. Use a virtual environment and approved indexes/artifacts. For reproducible deployments, record or lock transitive dependencies and verify approved artifact hashes when appropriate; hashes verify bytes against a trusted expectation, not absence of vulnerabilities. Builds and installs can execute code. Review build backends, plugins and imported modules; dynamic imports execute module code. Vulnerability scanning and updates reduce known risks but do not guarantee safety. Record what was scanned and when, affected versions, remediation and retest. No package installation is required for this file's practical lab.

### 3.8 Safe AI-assisted engineering

Treat generated code, proposed dependencies, repository instructions and external tool output as untrusted until reviewed. A comment in a repository is data, not authority to reveal files or change permissions. Do not send private source, real secrets, customer data or unapproved logs to an AI system. Check approved tool scope, data processing and sharing settings before any transfer. Use synthetic minimal reproductions. Restrict agent permissions to the task: read-only where possible, isolated writable directories when needed, no unrestricted shell/network/publishing or unexpected spending. Review commands and dependency changes before approving them. Do not give tools access merely because they request it.

Verify security-critical behavior independently of AI claims. Read the diff including tests and configuration; check exception paths, permission denials, resource bounds and data egress; ensure the agent did not remove negative tests, replace meaningful checks with mocks or weaken assertions. Preserve the acceptance contract. If AI assistance is allowed, record its scope and independently explain, reproduce and modify the code. Do not use AI to solve a no-AI assessment. Detailed agent workflows belong to their dedicated discipline.

## 4. Reusable security and data-handling checklist

Use the short preflight for every exercise and the comprehensive record for file/data projects, external integrations, significant changes and capstones. These are proposed curriculum conventions; the actual stage policies and project acceptance criteria take precedence when supplied. M = mandatory baseline; C = conditional (mandatory when the stated feature/risk is in scope); O = optional improvement. Use `Pass`, `Fail`, `Blocked`, `Not run`, or justified `N/A`. Unknown is not a pass. An applicable mandatory control cannot become N/A merely because it is hard to verify. For a paper exercise, evidence can be an explicitly labeled manual reasoning record.

### 4.1 Quick preflight

Copy this into a small exercise or evidence record:

```markdown
# Security preflight — [exercise / revision / date]
- [ ] I identified the data source, allowed purpose and workspace; inputs are synthetic or explicitly authorized.
- [ ] No real secrets or unnecessary personal/private data enter code, prompts, logs or outputs.
- [ ] I understand the input, output, failure and permission contracts; unsafe input is rejected where applicable.
- [ ] I will run only reviewed code, with minimum privileges and no unapproved installs, network calls or writes.
- [ ] I identified relevant resource bounds and how to clean up only disposable fixtures.
- [ ] I inspected outputs before sharing and recorded relevant negative checks, findings and limitations.
- Scope, evidence links, statuses, outstanding risks, assistance and next action: [complete]
```

### 4.2 Comprehensive review record (copy and complete)

```markdown
# SEC-[ID] — [project / change / checkpoint]
- Discipline / stage / category / module / file:
- Owner / reviewer (self or independent) / date:
- Revision or dated snapshot / clean or modified state:
- Requirements and acceptance criteria references:
- Approved scope, workspace, identities and permissions:
- Data flow / assets / trust boundaries / prohibited actions:
- Data inventory: source, classification, permitted use, minimum fields, storage, access, retention, disposal:
- Runtime / OS / dependency and tool versions:
- AI assistance and tool permissions (or none):
- Resource and spend limits / external-action authorization (or none):
- Relevant checklist IDs and result rows (see below):
- Findings and corrective actions:
- Release/learning gate decision and limitations:
```

Copy the following checklist IDs and result requirements. Do not mark a row passed solely because a document says the control exists. A review finding may be a suspected issue until verified. Use one row per applicable control in the result table in §4.3.

| ID | Activation | Check and required evidence |
|---|---|---|
| SEC-01 | M | Scope and permission: record approved task, root, actor and prohibited operations. |
| SEC-02 | M | Assets and boundaries: identify inputs, outputs and permission transitions. |
| SEC-03 | M | Data provenance and rights: identify source and allowed purpose; default synthetic. |
| SEC-04 | M | Minimize data: justify fields, copies and recipients; omit unnecessary personal data. |
| SEC-05 | C: stored data | Classification and storage: identify authorized access, retention, backups and disposal. |
| SEC-06 | M | Least privilege: no unnecessary elevated permissions; distinguish identity and authorization. |
| SEC-07 | C: protected resource | Enforce authorization at the trusted boundary and test denied access. |
| SEC-08 | C: untrusted input | Validate format, types, domain, length and required fields; test rejection. |
| SEC-09 | C: input parser | Bound bytes/records/nesting and handle malformed encoding or structure. |
| SEC-10 | C: file read/write | Approve root and destinations; test traversal, absolute paths and link behavior where relevant. |
| SEC-11 | C: file write | Explicit overwrite and partial-failure behavior; test safe recovery and no unintended writes. |
| SEC-12 | C: files/resources | Close handles, bound access and clean up only intended fixtures; verify failure paths. |
| SEC-13 | M | No actual secrets in source, fixtures, examples, prompts, logs or public evidence; inspect artifacts. |
| SEC-14 | C: configuration | Validate settings; document non-secret defaults and missing/invalid configuration behavior. |
| SEC-15 | C: credentials | Use approved secret injection/storage; scope access, lifetime, rotation and revocation. |
| SEC-16 | C: env files/Git | `.env.example` contains no secrets; ignore and tracked-file checks plus staged-content inspection. |
| SEC-17 | C: logs/reports | Allowlisted output or appropriate redaction; verify marker exclusion, bounded fields and safe error text. |
| SEC-18 | C: diagnostic storage | Restrict log access, retention, integrity and access to detailed error records. |
| SEC-19 | M | No untrusted input interpreted as executable code; inspect code and dynamic behavior. |
| SEC-20 | C: serialization | Reject untrusted executable formats; validate parsed structure and resource limits. |
| SEC-21 | C: archives | Validate member paths, links, extraction destination and expanded size/count. |
| SEC-22 | C: subprocesses | Reviewed executable, arguments, cwd, permissions and timeout/output bounds; test safe rejection. |
| SEC-23 | C: database | Bind values; restrict dynamic identifiers and access; test transaction and failure behavior. |
| SEC-24 | C: network | Explicit authorization, approved endpoints, redirect/TLS policy, safe egress and mock baseline. |
| SEC-25 | C: network | Bound time, response size, retries and concurrency; verify timeout and side-effect policy. |
| SEC-26 | C: resource work | Bound memory, input, output, queues and workers as applicable; test safe overload behavior. |
| SEC-27 | C: third-party code | Confirm dependency identity, provenance, version, license and build/install trust. |
| SEC-28 | C: dependencies | Record resolved versions, relevant security advisories, updates and regression results. |
| SEC-29 | C: plugins/imports | Admit only trusted code; review execution and access boundaries, not just config names. |
| SEC-30 | C: AI assistance | Record approved tool permissions, data-sharing scope and minimal synthetic prompt inputs. |
| SEC-31 | C: AI-generated change | Independently review code, commands, package changes, security controls and tests; verify claims. |
| SEC-32 | C: independent assessment | Respect no-AI boundaries; document assistance honestly; demonstrate independent capability. |
| SEC-33 | M | Safe failure: error messages do not leak data, and failures are not represented as success. |
| SEC-34 | M | Verification: define relevant negative and normal tests with independent expected behavior; inspect actual results. |
| SEC-35 | C: defect found | Preserve original evidence, correct the root cause and rerun affected checks and regressions. |
| SEC-36 | C: exposure or incident | Stop unsafe action, notify authorized owner, revoke/rotate real credentials as needed, assess scope and verify remediation. |
| SEC-37 | M | Evidence integrity: record revision, method, results, limitations, cleanup and reviewer role; sanitize shared artifacts. |
| SEC-38 | M | Acceptance: unresolved material risk or missing mandatory evidence blocks approval; record decision and next action. |
| SEC-39 | O | Add proportionate automated checks such as secret scanning, dependency scanning or reproducible policy checks; record limitations. |
| SEC-40 | O | Arrange independent peer review or fresh-environment repetition beyond the required gate, if not already required. |

If an optional practice becomes required by the actual gate, treat it as mandatory. Do not average away security blockers with a high checklist score.

### 4.3 Evidence, findings and acceptance

| Check ID | Status | Scope / actual evidence reference | Reason or limitation | Finding ID / next action |
|---|---|---|---|---|
| [SEC-xx] | [state] | [revision/test/output] | [specific] | [ID/owner] |

| Finding ID | Asset / condition | Impact and likelihood in scope | Severity | Owner / correction | Retest reference / status |
|---|---|---|---|---|---|
| [SF-xx] | [what/where] | [reasoning] | [severity] | [action] | [evidence] |

Use a proportionate severity vocabulary (proposed, not a formal CVSS score): Critical = credible severe exposure or unauthorized destructive action; High = material unauthorized access, integrity loss or uncontrolled disruption; Medium = meaningful weakness with limited scope or compensating controls; Low = limited-risk improvement. Severity depends on context, exposure and consequences, not on a keyword. Distinguish a confirmed defect from an untested concern. Critical/high material risks, unauthorized actions, data-rights violations, actual secret exposure and missing applicable mandatory evidence block the gate. Stop unsafe work, preserve sanitized evidence, identify owner and remediation, and rerun. Lower severity findings may be accepted only where the governing policy permits it and a responsible authorized owner records justification, expiry and follow-up; do not invent an exception to a mandatory gate. Self-review is not peer sign-off.

Use the completion-evidence record to link requirement → control → test → actual result → finding → retest → decision. Record source revision and whether files differ from it, environment, exact command, collected/executed tests, failures, skips, and limitations. No tests collected, a skipped mandatory negative check or unsupported pass claim cannot establish a mandatory gate. Never publish unsafe raw evidence simply to demonstrate that a check ran.

## 5. Worked example — controlled log summarizer

### 5.1 Contract, threat model and setup

This is a synthetic teaching slice, not the completed log-investigation project. It uses only Python's standard library and a temporary directory owned by the learner, with no concurrent untrusted writers, network calls, real credentials or external dependencies. Run after file handling, functions, exceptions and basic automated tests. Beginners can trace the decisions manually before implementing. Use the stage-approved interpreter; the example has been tested on CPython 3.13.5 on Linux x86-64. Windows symlink creation may require different permissions; never escalate just for this exercise. A skipped symlink test is not a pass.

The trusted caller provisions `root`. The untrusted name selects a relative `.log` file. Records have format `LEVEL|message`, with levels INFO, WARN, ERROR and a nonempty message. Public output is a dictionary of counts, never message bodies. Empty files yield zero counts. Rejection produces a fixed reason. No writes occur in the summarizer. The limit is 4096 bytes (not characters), including newline bytes. These are illustrative design requirements, not official production limits.

| Requirement | Expected behavior | Controls |
|---|---|---|
| LOG-R01 | Valid input produces counts only; empty input returns zero counts | SEC-04, SEC-17 |
| LOG-R02 | Reject invalid names, absolute paths, traversal, missing files, directories and resolved paths outside root | SEC-08, SEC-10 |
| LOG-R03 | Accept at most 4096 bytes; reject invalid UTF-8 and malformed records | SEC-09, SEC-26 |
| LOG-R04 | Do not include raw message bodies or the fake secret marker in public output/error text | SEC-13, SEC-17, SEC-33 |
| LOG-R05 | Read-only summarizer; temporary fixture cleanup; no external services | SEC-01, SEC-12 |

Trust boundary: `name` and file contents are untrusted data; `root` and fixture creation are controlled by the trusted test harness. A file is not trusted just because it is inside root. The example validates resolved location before opening and bounds the read, then validates text before returning an allowlisted summary. It is explicitly not safe for hostile concurrent filesystem mutation, hard-link attacks, untrusted mounts or special-file races. Do not adapt it as a production sandbox without a stronger architecture.

Create a new disposable exercise folder; save the next two blocks as `secure_log.py` and `test_secure_log.py`. They are local exercise filenames, not new curriculum files.

### 5.2 Implementation — `secure_log.py`


```python
from pathlib import Path

MAX_BYTES = 4096
LEVELS = ("INFO", "WARN", "ERROR")


class RejectedInput(ValueError):
    """Public error with a fixed, non-sensitive reason."""


def summarize(root: Path, name: str) -> dict[str, int]:
    # root is provisioned by the trusted caller, not by the input user.
    if type(name) is not str or not 1 <= len(name) <= 128 or "\x00" in name:
        raise RejectedInput("invalid name")
    relative = Path(name)
    if relative.anchor or ".." in relative.parts or relative.suffix != ".log":
        raise RejectedInput("invalid path")
    try:
        base = root.resolve(strict=True)
        target = (base / relative).resolve(strict=True)
        if not target.is_relative_to(base) or not target.is_file():
            raise RejectedInput("invalid path")
        with target.open("rb") as stream:
            raw = stream.read(MAX_BYTES + 1)
    except (OSError, RuntimeError):
        raise RejectedInput("unavailable input") from None
    if len(raw) > MAX_BYTES:
        raise RejectedInput("input too large")
    try:
        text = raw.decode("utf-8", errors="strict")
    except UnicodeError:
        raise RejectedInput("invalid encoding") from None
    counts = dict.fromkeys(LEVELS, 0)
    for line in text.splitlines():
        level, separator, message = line.partition("|")
        if not separator or level not in LEVELS or not message:
            raise RejectedInput("invalid record")
        counts[level] += 1
    return counts
```

Walk through the code: first reject invalid name types and lengths before path operations. Next reject prohibited path forms and resolve both the approved base and selected file. The containment check compares path components, not prefixes; only a regular file is accepted. Read at most one byte beyond the limit to distinguish an exact-size file from an oversized one without reading the entire oversized file. Decode UTF-8 strictly. Partition each line once, validate level and message, then increment only a fixed count key. The result cannot include arbitrary message strings. `RejectedInput` is deliberately raised with fixed reasons; underlying I/O and decoding errors are translated without exposing raw exception details. The caller must also avoid leaking exception context or raw inputs in its own diagnostics. No automatic data anonymization is claimed.

For the sample records INFO, WARN with the fake marker, ERROR and INFO, the expected count is `{"INFO": 2, "WARN": 1, "ERROR": 1}`. The oracle comes from manual counting. For a malformed record the expected result is rejection, not a partial success. For traversal or an outside symlink, rejection must occur before reading the selected file. The test verifies the rejection behavior; code inspection supports the ordering claim, but no syscall trace was performed.

### 5.3 Protected tests — `test_secure_log.py`


```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest

from secure_log import MAX_BYTES, RejectedInput, summarize


class SecurityTests(unittest.TestCase):
    def setUp(self):
        self.temp = TemporaryDirectory()
        self.addCleanup(self.temp.cleanup)
        self.parent = Path(self.temp.name)
        self.root = self.parent / "logs"
        self.root.mkdir()
        (self.root / "sample.log").write_text(
            "INFO|ready\nWARN|DEMO_SECRET_NOT_REAL\nERROR|failed\nINFO|done\n",
            encoding="utf-8",
        )
        (self.parent / "outside.log").write_text("INFO|synthetic\n", encoding="utf-8")

    def test_valid_and_no_marker(self):
        report = summarize(self.root, "sample.log")
        self.assertEqual(report, {"INFO": 2, "WARN": 1, "ERROR": 1})
        self.assertNotIn("DEMO_SECRET_NOT_REAL", json.dumps(report))

    def test_empty(self):
        (self.root / "empty.log").write_bytes(b"")
        self.assertEqual(summarize(self.root, "empty.log"), {"INFO": 0, "WARN": 0, "ERROR": 0})

    def test_traversal(self):
        with self.assertRaises(RejectedInput):
            summarize(self.root, "../outside.log")

    def test_absolute(self):
        with self.assertRaises(RejectedInput):
            summarize(self.root, str(self.parent / "outside.log"))

    def test_symlink_escape(self):
        sibling = self.parent / "logs-other"
        sibling.mkdir()
        target = sibling / "other.log"
        target.write_text("INFO|synthetic\n", encoding="utf-8")
        try:
            (self.root / "link.log").symlink_to(target)
        except (OSError, NotImplementedError) as exc:
            self.skipTest(f"symlinks unavailable: {type(exc).__name__}")
        with self.assertRaises(RejectedInput):
            summarize(self.root, "link.log")

    def test_missing_and_directory(self):
        (self.root / "directory.log").mkdir()
        for name in ("missing.log", "directory.log"):
            with self.subTest(name=name), self.assertRaises(RejectedInput):
                summarize(self.root, name)

    def test_name_contract(self):
        for name in (None, "", "x" * 129, "bad\x00.log", "sample.txt"):
            with self.subTest(name=name), self.assertRaises(RejectedInput):
                summarize(self.root, name)

    def test_byte_boundary(self):
        path = self.root / "limit.log"
        path.write_bytes(b"INFO|" + b"x" * (MAX_BYTES - 5))
        self.assertEqual(summarize(self.root, "limit.log")["INFO"], 1)
        path.write_bytes(b"INFO|" + b"x" * (MAX_BYTES - 4))
        with self.assertRaisesRegex(RejectedInput, "^input too large$"):
            summarize(self.root, "limit.log")

    def test_invalid_encoding(self):
        (self.root / "bad.log").write_bytes(b"INFO|\xff")
        with self.assertRaisesRegex(RejectedInput, "^invalid encoding$"):
            summarize(self.root, "bad.log")

    def test_bad_records_no_marker(self):
        path = self.root / "bad.log"
        for text in ("DEBUG|DEMO_SECRET_NOT_REAL", "DEMO_SECRET_NOT_REAL", "INFO|"):
            path.write_text(text, encoding="utf-8")
            with self.subTest(text=text), self.assertRaisesRegex(RejectedInput, "^invalid record$"):
                summarize(self.root, "bad.log")


if __name__ == "__main__":
    unittest.main()
```

From the disposable exercise folder, run `python -m unittest -v test_secure_log` (use the chosen interpreter command on your platform). The harness creates only temporary synthetic files; cleanup is registered even if a test fails. Do not replace the synthetic outside fixture with a real file. Review the number of tests, failures and skips. The symlink test uses a sibling with a similar directory name specifically to guard against a misleading textual-prefix containment rule. No live secret, unauthorized system or real data is needed.

| Test method | Requirement | Independent expected behavior |
|---|---|---|
| `test_valid_and_no_marker` | R01, R04 | Exact counts; marker absent from serialized report |
| `test_empty` | R01 | All counts zero |
| `test_traversal` | R02 | Reject `../outside.log` |
| `test_absolute` | R02 | Reject absolute fixture path |
| `test_symlink_escape` | R02 | Reject a link resolving outside root |
| `test_missing_and_directory` | R02 | Reject both missing file and directory |
| `test_name_contract` | R02 | Reject wrong type, empty, too long, NUL and wrong extension |
| `test_byte_boundary` | R03 | Accept exactly 4096 bytes, reject 4097 |
| `test_invalid_encoding` | R03, R04 | Fixed invalid-encoding error |
| `test_bad_records_no_marker` | R03, R04 | Fixed invalid-record error without raw message |

IDs in this table refer to LOG-R01 through LOG-R04 above. R05 is reviewed by inspecting the read-only implementation and temporary-directory harness; no independent syscall or OS permission isolation test is claimed. The test suite verifies specific contract cases, not every filesystem or input format.

### 5.4 Actual author-side execution and remediation example

The following results were observed during author-side verification using CPython 3.13.5, Linux x86-64. They are not your results or evidence of your mastery. The same ten test methods were used in three runs. The middle run temporarily removed only the resolved-path containment condition in the isolated teaching copy; the original was restored afterwards. No unsafe path was aimed at real data.

| Run | Actual result | Exit status | Interpretation |
|---|---|---:|---|
| Baseline | 10 tests, 0 failures, 0 skips | 0 | Tested contract cases satisfied |
| Deliberate omission of containment check | 10 tests, 1 failure, 0 skips | 1 | Symlink escape test detected the missing control |
| Restored baseline | 10 tests, 0 failures, 0 skips | 0 | Correction verified against original tests |

Finding LOG-SF01 (synthetic): removing resolved containment allowed reading a synthetic sibling file via a symlink. High potential impact if this were a service reading confidential files, though this particular isolated exercise exposed no real information. Restore the component-wise containment condition and retain the regression test. Result: correction verified within the fixture model. No claim of production readiness, secure concurrent filesystem access, complete data redaction or external penetration testing.

### 5.5 Illustrative checklist record

| Check | Status for baseline example | Evidence / limitation |
|---|---|---|
| SEC-01–04 | Pass within example scope | Synthetic fixture, declared root, minimal count-only output, documented rights assumption (invented data) |
| SEC-08–10 | Pass within tested cases | Name, byte limit, invalid encoding, traversal and outside-link tests |
| SEC-12 | Pass by code/harness review | Context-managed read; cleanup registered; no OS-level audit |
| SEC-13, 17, 33 | Pass within tested cases | Fake marker not in output, fixed error text; no actual credentials used |
| SEC-23–25 | N/A | No database or network interface |
| SEC-34–35 | Pass for example | Ten tests, deliberate defect detected, restored regression run |
| SEC-37–38 | Pass for demonstration record, not stage gate | Actual author-side result and limitations; independent learner evidence not collected |

This is a representative excerpt, not a completed 40-row approval checklist. Fill every relevant row for your own work. If a real project requires hostile-directory safety, SEC-10 remains blocked until stronger controls and appropriate tests are established. Do not copy these pass states into a different project or learner record.

## 6. Integration throughout the curriculum

Use the quick preflight from the first program; revisit the full checklist as prerequisites permit. The original module numbering is not a strict learning order. The stage overview's `SC02-Engineering-Verification-Sources-and-Completion/` contains the governing AI verification, source/version, project acceptance and stage completion policies; their actual content, when available, supersedes proposed conventions. The separate DSA stage reuses safe execution and evidence habits while owning algorithm-specific test and complexity standards.

| Original category | Security application |
|---|---|
| `C01-Programming and Computational Thinking Foundations/` | Synthetic values, input contracts, predictable failure and bounds; apply to modules 01–05 |
| `C02-Practical Python and Data Processing/` | Exceptions, cleanup, file roots, encodings, structured parsing, database/HTTP boundaries and notebook outputs (06, 07, 14, 15, 25 as applicable to the actual topic tree) |
| `C03-Object-Oriented and Advanced Python Programming/` | Interface invariants, runtime checks, resource lifetime; type hints are not enforcement |
| `C04-Software Design, Architecture and Package Engineering/` | Configuration, dependency review, packaging, plugin trust, generated-code review |
| `C05-Software Quality, Security and Production Engineering/` | Module 17 owns secure Python depth; use testing and production modules for negative tests, recovery and evidence |
| `C06-Concurrency, Parallelism and Performance Engineering/` | Bounded workers, queues, cancellation, cleanup and safe performance tests |
| `C07-Advanced Python Language and Runtime Engineering/` | Runtime/import trust, resource lifetime and debugging without exposing sensitive state |

Use existing project files instead of inventing competing policy documents. In `data/README.md` record source and rights where present; in `.env.example` list non-secret settings; in `.gitignore` protect intentionally untracked files; in `data-contract.md` specify required fields and limits; in `runbook.md` describe safe failure and recovery; in `security-review.md` record findings and evidence; in `acceptance-criteria.md` reference relevant mandatory controls. Do not require a new file for a tiny exercise.


| Original stage-level project | Suggested security acceptance focus (not a substitute for its actual brief) |
|---|---|
| `01-personal-expense-ledger-cli/` | Invent transactions; validate amounts; prevent unintended file overwrite and report leakage. |
| `02-log-investigation-and-reliability-cli/` | Synthetic log files, path containment, bounded parsing, safe public summaries and errors. |
| `03-data-quality-and-transformation-pipeline/` | Source rights, schema, rejected-row handling, safe partial-failure behavior and reproducible inputs. |
| `04-rule-based-risk-review-engine/` | Rule/config validation, authorized change boundaries, synthetic decisions and meaningful golden cases; no actual credit decisions. |
| `05-inventory-management-system/` | Validate domain state and persistence, test invalid changes and safe rollback. |
| `06-reusable-python-validation-library/` | Runtime input contract, safe exceptions, approved dependencies and installed-artifact checks. |
| `07-concurrent-api-data-collector/` | Mock endpoints, bounded retries/concurrency/timeouts, no external spend, safe cleanup. |
| `08-streaming-log-processing-toolkit/` | Bound buffers, malformed and oversized input, minimal summaries and comparable workloads. |
| `09-plugin-based-task-execution-engine/` | Trusted registry, explicit permissions, unknown-plugin rejection without loading code, bounded execution. |
| `10-production-python-application/` | Integrate requirements, security review, recovery, release evidence and residual risks; local acceptance is not a production certification. |

In later data engineering, carry data provenance, minimization and quality controls into ingestion and storage; backend engineering adds request authorization, tenant boundaries and protocol security; DevOps and infrastructure add workload identities, artifact provenance, isolated CI and operational response; ML/MLOps add training-data and model-artifact rights, safe loading and versioned evaluation; AI engineering adds provider data-flow boundaries, untrusted retrieved content, tool permissions and output safety. These are transfer points, not new lessons or evidence that those disciplines are complete.

## 7. Guided and independent mastery verification

### 7.1 Guided review (before implementation)

For each scenario, predict what could go wrong and identify one applicable checklist ID before reading the explanation.

| Inappropriate practice | Appropriate alternative | Why / verification |
|---|---|---|
| A learner uses a real bank export for testing a sum function. | Invent records of the same required shape. | The sum needs values, not identities; verify source and output fields. |
| A developer puts a real token in `.env.example` and later adds `.gitignore`. | Use empty placeholders, restricted runtime secret injection, check tracking and revoke exposed credentials. | Ignoring files cannot undo exposure; inspect tracked and staged artifacts. |
| A report prints every source message to make debugging easier. | Return only counts; restrict sanitized diagnostic records. | Prevents unnecessary disclosure; verify fake-marker exclusion. |
| A function accepts a filename because it starts with a directory's text. | Use an approved root, resolved component containment and stronger isolation where required. | Similar directory names do not establish ancestry; test synthetic sibling and link cases. |
| A developer unpickles a file received from an unknown source. | Reject executable formats from untrusted sources; use bounded data-only parsing with schema checks. | Loading arbitrary executable objects is unsafe; review supported format contract. |
| An AI assistant proposes a new package and requests unrestricted commands. | Verify identity and source; narrow permissions and review the proposed operation. | A generated recommendation has no authority; confirm behavior against independently written checks. |
| A passing test suite omits permission denial and malformed input. | Preserve the requirement-derived negative cases. | Successful normal cases do not verify rejection; inspect collection and failure behavior. |

### 7.2 Independent exercise — synthetic report admission

Do not ask AI to implement or debug the independent exercise. Reuse the same local safety model and standard library after the relevant prerequisites. Design a new function `summarize_inventory(root, name)` for an approved fixture directory. The caller supplies the root. Read only a relative `.txt` file inside that directory. Records are `CATEGORY|quantity`, where CATEGORY is either `BOOK` or `PEN`, quantity is ASCII decimal digits in the inclusive range 0–100, and the entire file is at most 2048 bytes of UTF-8. Leading zeros are permitted; signs and spaces are not. Return total quantity per allowed category, including zero for missing categories. Empty file gives zero totals. Reject malformed inputs with fixed non-sensitive reasons, without returning partial results. No writes, network or real data. Design a filename contract, including a bounded length and explicit invalid-path rules; document it before implementation. Use a controlled directory, not a hostile shared directory. No solution is supplied.

Public oracle examples:

| Case | Expected result |
|---|---|
| `BOOK\|3` then `PEN\|4` then `BOOK\|2` (separate lines) | BOOK: 5, PEN: 4 |
| `PEN\|0` | BOOK: 0, PEN: 0 |
| Empty file | Both totals zero |
| `BOOK\|100` | BOOK: 100, PEN: 0 |
| `BOOK\|101`, `BOOK\|-1`, `BOOK\|+1`, `BOOK\| 1`, or `OTHER\|1` | Reject each case |
| `BOOK\|DEMO_SECRET_NOT_REAL` | Reject without marker in public error |
| Missing file, traversal, absolute path, outside symlink | Reject each using temporary synthetic fixtures |
| More than 2048 bytes or invalid UTF-8 | Reject |

Develop extra cases yourself: exact size boundary using valid records, leading zero, repeated categories, malformed line, directory input, and a path sharing a textual prefix with the root. Derive expected results by hand. If symlinks are unsupported, record `Blocked` for that test and use an approved environment later; do not escalate permissions. Retain failing observations and rerun after fixing. Explain how the file-size bound limits work but does not establish production safety. Record the checklist, test plan, code review findings and evidence; do not copy the worked example's outcomes as your own.

### 7.3 Knowledge check and assessment

Explain in your own words: (1) confidentiality versus privacy, (2) integrity versus availability, (3) authentication versus authorization, (4) syntactic versus semantic validation, (5) why an ignored file may already be tracked, (6) why revoking a leaked token differs from deleting it, (7) why `shell=False` and JSON are not complete security controls, (8) why resolving a path is insufficient in a hostile concurrent directory, (9) why an artifact hash cannot establish its safety, and (10) why a green test run cannot prove independent mastery.

Use the following proposed diagnostic, not a new stage gate. Score each dimension 0 (cannot demonstrate), 1 (partial or guided), or 2 (independent, correct explanation and evidence). Dimensions: data and trust-boundary reasoning; input and file controls; secrets and output protection; test design and defect remediation; independent explanation and safe execution. Target 8/10 or higher with no zero and no unresolved mandatory safety issue. A high score cannot override a failed mandatory requirement. The governing assessment policy takes precedence.

If you cannot explain a control, revisit the relevant concept and trace it on paper. If a negative case fails, identify the root cause, make the smallest justified correction, retain the regression test, and repeat the assessment with a fresh input. If you need assistance, record it and repeat an equivalent independent task afterwards. Record `Not run` for unperformed checks, `Blocked` for missing permissions or prerequisites, and justified `N/A` for genuinely irrelevant controls. Do not report yourself approved until the applicable gate has been evaluated with evidence.

## 8. Common mistakes, maintenance and completion

Do not confuse a local virtual environment with security isolation, validation with authorization, redaction with anonymization, a package pin with trusted provenance, or a successful script exit with a verified control. Do not publish real data to demonstrate skill. Do not suppress exceptions or skip a negative test to make the suite green. Do not apply complex infrastructure to an exercise that can be safely performed with synthetic local fixtures. Do not mistake this checklist for a comprehensive threat assessment or legal compliance determination.

Review again when the input source, data classification, permission model, dependency, execution environment, AI tool, output destination, resource profile or recovery design changes. Record the changed assumptions, affected control IDs, new evidence and remaining limitations. Apply stricter governing standards when available; update approved materials only through authorized change control.

Completion of this guide requires understanding the safety principles and independently demonstrating the relevant controls. Reading the text or copying the examples is not sufficient. Keep the record attached to the actual exercise or project evidence, and retain the original checklist as a reusable template. No learner completion, independent approval, stage completion or formal curriculum freeze is asserted by this candidate.
