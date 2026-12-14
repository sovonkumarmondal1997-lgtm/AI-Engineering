# Module 17 — Secure Python Coding: Practice Questions

> Retrieval practice, defensive code review and independent engineering assessment · Python 3.13 · Category file 33/69 · Module file 17/18

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`

## 1. How to use this assessment

This is a practice bank, not a new theory lesson, a solved capstone, or a certificate of competence. Work through the [module README](README.md), then use the corresponding lesson's actual mastery requirements. The [completion gate](completion-gate.md) remains the decision authority within the proposed module governance; this bank supports, but does not replace, its required work. No exercise outcome is recorded as passed in this file.

**Entry readiness:** M06–09 resource management, configuration, packaging, testing and debugging; M14 local files, subprocess, SQLite and HTTP basics; M15 serialization; M11 interface knowledge where relevant. Readiness and approved environment must be verified, not inferred. Use Python 3.13, a private local workspace, pytest and only the dependencies approved for the linked lessons. For optional packages (HTTPX, Argon2-cffi, cryptography, python-dotenv), reuse the relevant lesson's approved environment and version record. Do not install a package just because a question names it. If a required dependency or scanner is missing, record BLOCKED and revisit the relevant lesson's setup.

### Learning workflow

1. **Closed-book retrieval:** answer the roadmap questions and Foundation questions in writing without notes or AI. Give an example or counterexample for each. Define terms in your own words, identify the mechanism, and explain what it does not guarantee.
2. **Applied reasoning:** draw boundaries and predict results before opening a terminal. State exact expected values, calls, effects, errors and cleanup independently of the implementation.
3. **Advanced review:** defend assumptions, compare alternatives and identify residual risk. Read the relevant lesson only after committing an answer; correct inaccurate reasoning in a separate revision, without erasing the initial attempt.
4. **Code reading:** predict the output or behavior for the bounded specimens in §4, then run only those exact benign snippets in the isolated environment. Record actual output and explain discrepancies. Do not execute hypothetical unsafe alternatives.
5. **Independent engineering:** implement §5 tasks yourself. First write requirements and tests, then code. Reproduce a safe defect, repair the root cause, rerun the focused and relevant full suites. Complete the original lesson exercises and the capstone separately.
6. **Spaced review:** revisit missed questions after about one day and again after about one week (suggested intervals, not mandatory timing); use a fresh synthetic example. Ask the reviewer for unseen variants after finishing the public bank. Do not use AI or look at the solutions during independent assessment. Keep hints, outside references and AI-generated assistance in a separate assistance log.

### Safety and scope (mandatory)

- All data, names, credentials and artifacts are synthetic. Work only in privately owned temporary directories and in-memory or temporary SQLite. Use non-root execution, no real credentials, no production data, no arbitrary user-selected path, URL, executable or command. Do not read other users' files or inspect the real environment for secrets.
- No live HTTP, DNS probes, public fuzzing, offensive payloads, untrusted object reconstruction, deceptive packages or publication. HTTP exercises use `httpx.MockTransport` only, with fictional `.invalid` hostnames and explicit transport; a real network client is outside the lab. Package comparisons are fictional; only a locally built, reviewed benign wheel may be used for the linked lesson's offline pip dry-run. No new packages need to be acquired specifically for this practice file. Approved dependencies already required by the lessons must be available for corresponding work.
- A fixed harmless Python child may run only as specified by the lesson/brief, with trusted absolute executable, fixed arguments, controlled working directory/environment, timeout and known bounded output. Never substitute arbitrary commands. Do not run destructive or privileged actions. Use simulated failures instead of stressing actual resources.
- Treat reports and configuration as untrusted inputs; never record raw tokens or unsafe payloads in test logs, tracebacks, screenshots or AI chats. Synthetic sentinel assertions should use safe failure messages. Record what was inspected and what was not.
- M18 owns full production startup precedence, metrics, retries/backoff/jitter, idempotent batch design and shutdown. M20 owns coverage/mutation metrics, property-based testing frameworks, fuzz tooling, advanced pytest architecture, concurrency testing, snapshots, runtime matrices and advanced CI. Here use only prerequisite test methods, simple invariants, bounded recovery and local security evidence. No new mastery requirement for those later modules.

### Self-review rubric (not a compensatory score)

For each response, mark **PENDING**, **PASS**, **NEEDS REWORK**, or **BLOCKED** according to the completion gate. N/A applies only to genuinely inapplicable or explicitly optional work with reviewed justification. Evaluate four dimensions: mechanism correctness, concrete observable evidence or example, assumptions and limitations, and independent explanation. A correct definition with no mechanism or example needs rework; a plausible answer that would permit unauthorized effects is a critical failure. Evidence must come from the learner, not the author's checks. Do not average away a failed mandatory control, an unexecuted required scan or an unsafe activity. Keep all critical findings and tool blockers visible.

Suggested use: spread the bank across revision sessions rather than rushing it in one sitting. The original module workload estimate is 24–38 hours including the project; additional revision and remediation may take longer. These practice exercises are supplemental rather than a replacement for the capstone or an extra project requirement.

## 2. Original roadmap retrieval questions

These six prompts are preserved verbatim. Answer each independently, including an example or counterexample. Link your answer to the specified lesson after your first attempt.

1. **R01 (17.09).** Why is validation not sufficient to prevent SQL injection?
2. **R02 (17.02).** Why is pickle unsuitable for untrusted inputs?
3. **R03 (17.03).** Why is resolve-then-open not race-proof?
4. **R04 (17.06).** How does SSRF differ from ordinary validation?
5. **R05 (17.07).** How do Bandit and pip-audit differ?
6. **R06 (17.05, 17.11).** How should a leaked token be handled?

For each: identify the protected asset, the relevant mechanism and a remaining limitation; explain how you would verify a control without executing unsafe behavior. Correct wrong answers and repeat them after a delay.

## 3. Lesson-by-lesson question bank

Order follows the explicit scheduled sequence, including 17.12 before the project. The source roadmap's shorter recommended sequence omits 17.12; no lesson is removed or renamed. Use the early threat-model questions before implementing controls, then revisit the advanced threat-model questions afterwards. Every group contains three foundation, three applied and two advanced questions. Answer all in writing before consulting references; no complete answers are included.
### 3.1 Lesson 17.01 — Untrusted input and injection risks

[Review the source lesson after attempting](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/01-untrusted-input-and-injection-risks.md).

**Foundation**

- **Q01-01.** What makes data untrusted? Compare CLI arguments, file content, environment settings and an authenticated caller. Give a counterexample to “internal means trusted.”
- **Q01-02.** Distinguish validation, normalization, sanitization, authentication and authorization. Which checks belong at a boundary and which at a specific sink?
- **Q01-03.** Explain the difference between data and instructions in SQL, shell and object loading. Why does escaping depend on context?
**Applied**

- **Q01-04.** A report accepts a selector, a quantity and a caller capability. Write a contract with exact type, size, format, range and semantic constraints. Separate the authority decision from input shape.
- **Q01-05.** A request uses the legitimate label `O'Neil`. Design tests proving punctuation is preserved as data and that an unknown operation causes no protected effect. What would a positive spy control show?
- **Q01-06.** An application uses `assert` to check an operation ID. Explain the optimized-mode risk. Design a safe direct-program regression without running the entire pytest suite in optimized mode.
**Advanced**

- **Q01-07.** An AI-generated dispatcher invokes its adapter before checking the capability. Draw the first incorrect boundary, propose a minimal regression and identify what to inspect besides the error result.
- **Q01-08.** Compare a single generic sanitizer with narrow sink-specific APIs. Which design is easier to review and why? Discuss one residual risk when every syntactically valid request is still authorized incorrectly.

### 3.2 Lesson 17.08 — Threat modelling small Python services

[Review the source lesson after attempting](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/08-threat-modelling-small-python-services.md).

**Foundation**

- **Q08-01.** Define asset, actor, entry point, trust boundary, threat, vulnerability, control and residual risk using a fictional report worker.
- **Q08-02.** What does STRIDE stand for? For each category, give a harmless example in a local report tool; distinguish a threat statement from a security requirement.
- **Q08-03.** Explain how likelihood and impact inform a review priority. Why is a qualitative rating neither an observed probability nor a security guarantee?
**Applied**

- **Q08-04.** Draw a data-flow diagram from caller through policy, parser, file/process adapter and logs. Mark stores, flows, identities and the first privileged effect.
- **Q08-05.** Create three threat statements using actor, precondition, action class, asset and impact. Map each to a control and a test with a concrete oracle.
- **Q08-06.** Given a private root assumption, a two-second child policy and a synthetic credential, identify who owns each assumption and how evidence could become stale.
**Advanced**

- **Q08-07.** A reviewer changes the trusted-directory assumption to allow another process to write to it. Explain which earlier claims no longer follow, what must be blocked, and what additional design review is required. Do not simulate a race.
- **Q08-08.** After learning all controls, revise your early threat register: prioritize authorization, unsafe effects and disclosure. Defend one accepted residual risk, owner, expiry/review trigger and remaining evidence gap.

### 3.3 Lesson 17.10 — Trust boundaries, resource exhaustion and input size limits

[Review the source lesson after attempting](SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/10-trust-boundaries-resource-exhaustion-and-input-size-limits.md).

**Foundation**

- **Q10-01.** Distinguish bytes, Unicode code points, decoded structures and memory consumed by a parser. Give a non-ASCII counterexample to counting characters as bytes.
- **Q10-02.** Why should a length limit precede decoding and parsing? Compare an application-level bound with OS-level resource isolation.
- **Q10-03.** Define CPU, memory, storage and duration budgets. Why does a byte limit alone not prove a strict upper bound for all of these?
**Applied**

- **Q10-04.** For the 128-byte project limit, design exact 127, 128 and 129-byte valid-shaped fixtures independently of the function under test. Include an empty and malformed case.
- **Q10-05.** A stream can return fewer bytes than requested before EOF. Design a bounded fake stream and test for premature acceptance. Specify what the parser spy should observe on oversized input.
- **Q10-06.** An adapter receives a false or absent length declaration. Which check still needs to enforce the actual byte count? Design a failure and a subsequent valid request.
**Advanced**

- **Q10-07.** Compare reading all bytes then checking size with a bounded reader. Derive maximum retained input bytes for an accumulator that stops upon reading byte 129; distinguish the theoretical input budget from process memory.
- **Q10-08.** How would you limit concurrent or repeated requests in a future real service? Identify what this local test cannot measure, and what must be deferred to infrastructure or later modules.

### 3.4 Lesson 17.02 — Unsafe deserialization

[Review the source lesson after attempting](SC02-Unsafe-Data-Files-Commands-and-Database-Access/02-unsafe-deserialization.md).

**Foundation**

- **Q02-01.** What is serialization versus deserialization? Explain data-only decoding versus object reconstruction and when interpretation occurs.
- **Q02-02.** Why is an extension or MIME type not proof that serialized content is safe? What can an integrity check establish and what can it not?
- **Q02-03.** What does a strict JSON contract need beyond successful parsing? Discuss duplicates, exact types, extra keys and encoding.
**Applied**

- **Q02-04.** Design admission tests for unsupported format names that prove the loader is never invoked. Use strings only; never call pickle.loads or create an unsafe serialized object.
- **Q02-05.** A JSON quantity contract accepts an integer 0–100. Explain how to test bool, numeric strings, floating-point values, null, duplicate keys and legitimate whitespace.
- **Q02-06.** Design safe error mapping for invalid UTF-8, malformed JSON and oversized data. What must be absent from diagnostics, and what positive event proves a sink was exercised?
**Advanced**

- **Q02-07.** A trusted team offers a serialized model artifact. What admission evidence, format choice, provenance and isolation assumptions would you require before deciding whether it can be processed? Do not open it.
- **Q02-08.** An AI review suggests “parse first, then validate” for all formats. Explain why this can be a category error, and why data-only parsing still needs resource bounds.

### 3.5 Lesson 17.03 — Path traversal and safe file handling

[Review the source lesson after attempting](SC02-Unsafe-Data-Files-Commands-and-Database-Access/03-path-traversal-and-safe-file-handling.md).

**Foundation**

- **Q03-01.** Distinguish a report identifier, path string, absolute path, resolved path and filesystem object. Which should be caller-controlled in this lab?
- **Q03-02.** What does containment mean? Explain why a textual prefix comparison differs from checking path components.
- **Q03-03.** Explain symbolic links, regular files, exclusive creation and TOCTOU. Which of these concerns does a private stable root reduce?
**Applied**

- **Q03-04.** Design a static outside-link test using only an owned temporary root and a synthetic sibling file. State how you will verify outside content was neither read nor modified; record BLOCKED if the OS disallows links.
- **Q03-05.** An existing report output contains known bytes. Specify an exclusive-create regression that proves no overwrite and compares exact original bytes.
- **Q03-06.** Simulate a write error after creation using a scoped test double. What may be cleaned up, what must never be deleted and when should further effects stop?
**Advanced**

- **Q03-07.** Defend resolve-and-containment under the private-root assumption, then explain the race that remains in a hostile writable directory. No race execution or real sensitive path is needed.
- **Q03-08.** Compare fixed mapping, arbitrary relative path validation and descriptor-based designs at a conceptual level. State the portability and review trade-offs and why this module does not certify the latter.

### 3.6 Lesson 17.04 — Shell and subprocess injection

[Review the source lesson after attempting](SC02-Unsafe-Data-Files-Commands-and-Database-Access/04-shell-and-subprocess-injection.md).

**Foundation**

- **Q04-01.** Distinguish shell command text, executable, argv, working directory and environment. Which layer interprets each?
- **Q04-02.** Why can argument interpretation remain a risk even without a shell? Explain the role of a fixed operation mapping.
- **Q04-03.** Compare a native Python calculation with launching a child. What costs and trust assumptions change?
**Applied**

- **Q04-04.** For the approved health action, specify the exact interpreter, fixed argv, environment, cwd, timeout and output contract from the project brief. Reject an unknown action before any child call.
- **Q04-05.** Write a test plan for nonzero return code, simulated timeout and process-start failure. Which assertions distinguish those errors from successful output?
- **Q04-06.** Design a spy and a real benign-child integration test. What must be verified by each, and why does the spy alone not demonstrate the actual process behavior?
**Advanced**

- **Q04-07.** Explain capture buffering, per-child timeout, descendant processes, least privilege and platform-specific batch file handling. Why is a two-second timeout not comprehensive resource containment?
- **Q04-08.** An AI suggestion adds a configurable executable and free-form arguments. Review the revised trust boundary and propose a narrower interface while preserving the approved health behavior. Do not run the unsafe variant.

### 3.7 Lesson 17.09 — Parameterized SQL and safe local database access

[Review the source lesson after attempting](SC02-Unsafe-Data-Files-Commands-and-Database-Access/09-parameterized-sql-and-safe-local-database-access.md).

**Foundation**

- **Q09-01.** What is a DB-API placeholder? Explain SQL grammar versus bound data, with a legitimate apostrophe example.
- **Q09-02.** Why can placeholders represent values but not arbitrary table or column identifiers? Describe an identifier allowlist.
- **Q09-03.** Distinguish connection lifecycle, transaction commit, rollback and authorization. Does the connection context manager close the connection?
**Applied**

- **Q09-04.** Create a test plan using temporary SQLite with two synthetic owners. Verify exact row selection, legitimate punctuation, and rejection of unauthorized reads/writes independently of injection prevention.
- **Q09-05.** For three approved sorting choices, specify how to test the fixed query selection and zero database connection for unknown options.
- **Q09-06.** Force a controlled transaction failure after one write. State what to query from a fresh connection and how to establish connection closure rather than assuming it.
**Advanced**

- **Q09-07.** Compare parameterized queries without owner filtering with parameterized owner-scoped queries. Which protection differs? What evidence should a controlled regression capture?
- **Q09-08.** Discuss short transactions, restrictive filesystem permissions, read-only access and bounded result sizes. Which claims would need further verification with concurrency or crash durability?

### 3.8 Lesson 17.05 — Secrets, tokens and cryptography basics

[Review the source lesson after attempting](SC03-Secrets-Cryptography-and-Secure-Configuration/05-secrets-tokens-and-cryptography-basics.md).

**Foundation**

- **Q05-01.** Compare encoding, ordinary hashing, HMAC, encryption and digital signatures. For each, identify the security goal and key assumptions.
- **Q05-02.** Why use a cryptographically secure random generator for bearer tokens rather than the ordinary simulation generator? Explain entropy without claiming a measured security strength.
- **Q05-03.** Compare a fast digest with a dedicated password-hashing function. Explain salt, pepper and work factors and why secrets must not be logged.
**Applied**

- **Q05-04.** For a checksum, stored password, bearer token, confidential record and authenticated message, choose an established utility or library mechanism. Defend why the other mechanisms do not automatically meet each goal.
- **Q05-05.** Design deterministic lifecycle tests using fixed dummy credentials and a controlled clock: valid token, exact expiry, wrong subject, revoked token and rotation failure.
- **Q05-06.** Explain what constant-time comparison attempts to reduce and why using it does not implement complete authentication. Identify remaining authority, expiry and storage concerns.
**Advanced**

- **Q05-07.** A shared secret is suspected leaked. Outline authorized revocation/rotation, replacement distribution, investigation and evidence-preservation responsibilities. Use no real credential or live account action.
- **Q05-08.** Defend authenticated encryption and digital signatures in a fictional record workflow. State key lifecycle, trust and library constraints; do not design new cryptographic algorithms or claim timing resistance.

### 3.9 Lesson 17.11 — Secure configuration and secret-redaction tests

[Review the source lesson after attempting](SC03-Secrets-Cryptography-and-Secure-Configuration/11-secure-configuration-and-secret-redaction-tests.md).

**Foundation**

- **Q11-01.** What is runtime configuration? Distinguish safe public settings from secret values and explain why environment variables are not a complete secret manager.
- **Q11-02.** Explain the difference between `.env` and `.env.example`, explicit loading and validation. Why is configuration not automatically trusted?
- **Q11-03.** Compare field omission, allowlisted events, redaction filters and exception mapping. Where can sensitive data still appear?
**Applied**

- **Q11-04.** Given an approved mode, timeout and synthetic credential contract from the lesson, plan startup tests that reject invalid configuration before any adapter is invoked.
- **Q11-05.** Design a test checking both a known allowed event and absence of a fixed sentinel in stdout, stderr, log files and exception surfaces. How can a test pass vacuously?
- **Q11-06.** An environment setting changes after a validated snapshot is created. Explain expected lifecycle behavior, test isolation using monkeypatch, and what an explicit refresh policy would need.
**Advanced**

- **Q11-07.** An AI-written diagnostic formatter serializes the complete configuration object. Review repr, public projection, handler filters and unexpected exceptions. Propose a regression without printing the sentinel on failure.
- **Q11-08.** Explain why a passing redaction test for two handlers does not prove crash reports, third-party instrumentation or child environments are safe. Design an incident-review record and residual-risk statement.

### 3.10 Lesson 17.06 — SSRF and safe HTTP clients

[Review the source lesson after attempting](SC04-Network-Request-Security/06-ssrf-and-safe-http-clients.md).

**Foundation**

- **Q06-01.** What is SSRF in terms of server-side authority and destination selection? Contrast it with normal input shape validation.
- **Q06-02.** Distinguish URL parsing, hostname identity, resolved address, TLS identity and network egress policy. Why is a syntactically valid URL not authorization?
- **Q06-03.** Explain automatic redirects, inherited proxy settings, TLS verification and connect/read/write/pool timeouts. Which are distinct controls?
**Applied**

- **Q06-04.** Use a fictional fixed destination mapping and MockTransport to design an exact method/host/path assertion and a rejected selector that never invokes the transport.
- **Q06-05.** Design a redirect response to a second fictional `.invalid` origin; prove that only the initial mock call occurs and the response is closed. Never perform live requests.
- **Q06-06.** Plan tests for missing/incorrect length, unexpected encoding, size at limit and limit+1, simulated midstream error and cleanup. Which oracle measures bytes rather than characters?
**Advanced**

- **Q06-07.** Explain conceptually how DNS changes between validation and connection can undermine a dynamic-destination policy. State why mock transport results do not prove real DNS, proxy, TLS or egress enforcement.
- **Q06-08.** Compare fixed destination policy with a production arbitrary-URL fetcher. Discuss total deadlines, decompression, concurrency and transport-level memory limits; which risks require specialist infrastructure review?

### 3.11 Lesson 17.07 — Static analysis with Bandit and pip-audit

[Review the source lesson after attempting](SC05-Security-Scanning-and-Dependency-Supply-Chain/07-static-analysis-with-bandit-and-pip-audit.md).

**Foundation**

- **Q07-01.** Compare source static analysis (SAST) and software composition analysis (SCA). Explain the inputs, mechanisms and limitations of Bandit and pip-audit.
- **Q07-02.** Distinguish severity, confidence, applicability, reachability and exploitability. Why does a high-confidence finding not independently prove an exploit?
- **Q07-03.** Explain false positives, false negatives and incomplete scans. Why do advisory freshness, skipped packages and scope matter?
**Applied**

- **Q07-04.** A fictional source report contains a finding plus a parser error. Specify an evidence-gate disposition and the artifacts needed before reporting completion.
- **Q07-05.** A synthetic dependency report lists one unresolved package and no known advisories for the others. What is actually supported? How should you distinguish a missing package from a clean finding list?
- **Q07-06.** Design a remediation workflow: preserve report, reproduce requirement, correct code/dependency, rerun tests and scanner, record unresolved findings and time-limited exceptions with owner and expiry.
**Advanced**

- **Q07-07.** Actual approved scanner execution is blocked because tools/advisory access are unavailable. Explain what A17-09 reporting can satisfy and what L17-07 mastery still cannot satisfy.
- **Q07-08.** Review a proposed CI rule that passes on any zero exit code, ignores missing reports and accepts blanket suppressions. Design a fail-closed local evidence policy; distinguish a configured workflow from an executed one.

### 3.12 Lesson 17.12 — Dependency confusion, typosquatting and trusted package indexes

[Review the source lesson after attempting](SC05-Security-Scanning-and-Dependency-Supply-Chain/12-dependency-confusion-typosquatting-and-trusted-package-indexes.md).

**Foundation**

- **Q12-01.** Define package identity, name normalization, dependency confusion and typosquatting. Explain why a similar-looking name is not necessarily the intended identity.
- **Q12-02.** Compare direct and transitive dependencies, version pins and lockfiles. What information is still needed for an authorized origin decision?
- **Q12-03.** Distinguish digest integrity, publisher identity, authenticated provenance and known-vulnerability review. Which guarantee does a matching SHA-256 digest not provide?
**Applied**

- **Q12-04.** On paper only, compare fictional internal and public indexes with same normalized name but different compatible versions. Explain pip multi-location candidate selection versus uv default first-index, including its assumptions.
- **Q12-05.** Design a manifest review that rejects a missing, duplicate, unapproved-origin or changed-digest record before installation. What should an artifact-reader spy observe for invalid metadata?
- **Q12-06.** Explain how the linked lesson’s offline benign-wheel dry-run verifies correct and incorrect hashes. What does dry-run not establish? Do not acquire or install a package for this question.
**Advanced**

- **Q12-07.** Plan a reviewed upgrade with changed direct and transitive requirements. Include compatibility tests, hashes, origin evidence, advisory review, rollback and explicit blocker status.
- **Q12-08.** An AI coding agent suggests a package name not in the approved dependency set. Explain the independent verification steps before any resolution or installation. Compare trusted index labels with authenticated provenance.

## 4. Code reading, predict-the-output and debugging specimens

Eight independent snippets. Each is a complete small Python program using only standard-library APIs and bounded synthetic values. Save one at a time in your private workspace as `specimen_CNN.py`; predict exact output in your notebook, run `python specimen_CNN.py` and compare. The purpose is to reason about a small behavior, not to treat snippets as security implementations. No code block implements the entire capstone. Do not convert discussion of rejected alternatives into executable unsafe examples. For every snippet, explain what is actually shown and one claim it does not support. If an unexpected exception occurs, retain the exact sanitized traceback and make a minimal reproduction before changing anything.

### C01 — Exact type and validation order (17.01, 17.02)

```python
values = [True, 0, 100, 101, "7"]
for value in values:
    print(type(value).__name__, isinstance(value, int),
          type(value) is int and 0 <= value <= 100)
```

Predict each line. Why are the two predicates not equivalent? Design an independent test matrix covering every listed value plus a negative integer; state the protected adapter call count for invalid inputs.

### C02 — Bytes versus characters (17.10)

```python
text = "é" * 64
print(len(text), len(text.encode("utf-8")))
print(len((text + "a").encode("utf-8")))
```

Predict the three numbers. For a byte budget of 128, explain how to test the exact limit without conflating the text-only exercise with a valid JSON fixture. Design a parser-spy check for a 129-byte request; do not allocate large data.

### C03 — Duplicate JSON keys (17.02)

```python
import json

raw = '{"quantity": 2, "quantity": 7}'
print(json.loads(raw)["quantity"])
print(json.loads('{"quantity": true}')["quantity"] is True)
```

Predict both lines using the ordinary decoder defaults. Does a successful decode establish the strict project schema? Explain how you would independently verify duplicate-key rejection using a data-only parser. No unsafe object loader should be used.

### C04 — Path-component relationships (17.03)

```python
from pathlib import PurePosixPath

root = PurePosixPath("/synthetic/reports")
for candidate in (PurePosixPath("/synthetic/reports/daily.json"),
                  PurePosixPath("/synthetic/reports-old/daily.json")):
    print(str(candidate).startswith(str(root)),
          candidate.is_relative_to(root))
```

No filesystem access occurs. Predict both lines. Compare textual prefixes with component relationships; explain why lexical comparison alone is not resolved filesystem containment. Design a real static-link test separately in an owned temporary fixture, never these illustrative paths.

### C05 — Exclusive creation and safe state oracle (17.03)

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    output = Path(directory) / "sample.txt"
    with output.open("xb") as handle:
        handle.write(b"first")
    try:
        with output.open("xb") as handle:
            handle.write(b"second")
    except FileExistsError:
        print("existing")
    print(output.read_bytes())
```

Predict both lines. What does this demonstrate about overwrite prevention and what does it not establish about atomic visibility, races or crash durability? Design an additional simulated write-failure test that distinguishes owned partial output from previously existing output.

### C06 — Bound SQL and rollback (17.09)

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:", autocommit=False)) as connection:
    connection.execute("CREATE TABLE records (label TEXT)")
    connection.execute("INSERT INTO records VALUES (?)", ("O'Neil",))
    connection.commit()
    try:
        with connection:
            connection.execute("INSERT INTO records VALUES (?)", ("extra",))
            raise ValueError("synthetic failure")
    except ValueError:
        pass
    print(connection.execute("SELECT label FROM records ORDER BY label").fetchall())
```

Predict the exact list of tuples. Explain the two context managers and the deliberate exception. What evidence is missing for a persistent on-disk database, row authorization and identifier policy? Design a fresh-connection oracle for the capstone separately.

### C07 — Cryptographic comparison and safe configuration projection (17.05, 17.11)

```python
from dataclasses import dataclass, field
from secrets import compare_digest

@dataclass(repr=True)
class Settings:
    mode: str
    token: str = field(repr=False)

settings = Settings("lab", "SYNTHETIC_ONLY")
print(compare_digest(settings.token, "SYNTHETIC_ONLY"))
print(compare_digest(settings.token, "SYNTHETIC_OTHER"))
print(repr(settings))
```

Predict all lines. Only fixed dummy values are used; no random bearer token is printed. Explain the distinction between omitting a dataclass repr field and protecting all serializers, handlers and exception messages. Propose a non-vacuous sentinel regression with safe assertion failure text.

### C08 — Package-name normalization (17.12)

```python
import re

names = ["Lab_Demo", "lab.demo", "LAB--DEMO", "labdemo"]
for name in names:
    print(re.sub(r"[-_.]+", "-", name).lower())
```

Predict each normalized name. These are fictional strings, not install targets. What does normalization establish? Why must the approved name, origin, version and artifact digest still be checked? This simple expression is not a complete name-validation or package-resolution function.

### Debugging bridge

After each specimen, write one additional test design (inputs, independently predicted expected outcome, test level, failure message and cleanup). If your prediction was wrong, identify the first false assumption, explain the relevant Python behavior, and repeat with one small synthetic variant. Use an isolated breakpoint or inspect the stack only when useful; avoid dumping entire locals or configuration. Specimen outputs are intentionally not supplied as an answer key.

## 5. Independent practical engineering exercises

The following six exercises increase independence; implement them in separate learner-created files under a private `practice17/` workspace, not in the curriculum. They are additional retrieval/transfer tasks, not changes to the original project requirements. Every exercise uses this shared structure: Python 3.13, approved existing pytest, standard library unless explicitly specified, no administrator privileges, no network. Use `tmp_path` for owned files, `monkeypatch` or injected spies at dependency lookup sites, bounded fixtures, context managers and safe errors. Do not mock the actual effect you claim to have verified. Use unit tests for pure contracts, real local integration for actual state, and CLI tests only where there is an entry point. Keep independent oracles outside the implementation. Use Arrange–Act–Assert and independent parametrized cases.

Suggested learner workspace (not curriculum entries):

```text
practice17/
  p01_policy.py
  p02_files.py
  p03_process.py
  p04_database.py
  p05_diagnostics.py
  p06_evidence.py
  tests/
  evidence/
```

Before each task: state the contract, assets, assumptions, threat boundaries, tool versions and explicit allowed scope. During work: use the linked lesson's typed-error convention or define a documented equivalent for this practice task; never return raw input in an error. After work: run collection then the selected tests, preserve actual output and test revision, restore any deliberately defective copy, rerun affected tests and verify cleanup. If dependencies are unavailable, record BLOCKED rather than replacing real evidence with a mock or weakening a test.

Commands from the learner workspace, after creating your test files (do not run in an unrelated repository):

```bash
python --version
python -m pytest --collect-only -q tests
python -m pytest -q tests
```

An optional focused command is `python -m pytest -q tests/test_p01_policy.py` after that file exists. No collected tests, a failing test, or an unexplained skip is not a pass. Use `python -O` only on a small direct application invocation verifying explicit checks, not as a substitute for test execution. Actual scanners may be run only on approved scope using the linked 17.07 procedure; do not acquire or install new dependencies here. An unrun scanner in this supplemental bank does not waive lesson mastery.

### P01 — Bounded policy and data-only parsing (guided decomposition; intermediate)

**Lessons:** 17.01, 17.08, 17.10, 17.02. **Goal:** prove authority, admission bounds and strict schema before the protected effect. **Prerequisites/tools:** pure functions, JSON, pytest, byte fixtures, spies. Implement `admit(operation, capability, raw, effect)` in `p01_policy.py` with tests in `tests/test_p01_policy.py`. This is a practice-specific contract: only `read` with an already established trusted `reader` capability is allowed; the test harness supplies the authority, never an untrusted request field. Only `bytes` up to 128 bytes, strict UTF-8 JSON object, exactly one `quantity` field, no duplicates or nonstandard JSON constants, exact `int` 0–100. A valid request invokes the injected effect exactly once with the quantity and returns the effect's integer result; use identity effect for tests. Invalid or unauthorized input produces a typed rejection (document stable codes), no protected call or state change. Do not use `assert` for runtime admission. No files, network or subprocess are needed here.

**Representative cases and test oracle:** approved `b'{"quantity": 7}'` → effect receives 7 once, result 7. Quantity 0/100 accepted; -1/101, true, null, float, numeric string, duplicate/extra/missing keys, malformed JSON, invalid UTF-8 and unsupported selector rejected. Generate 127/128/129-byte fixtures by adding JSON whitespace to a fixed valid document; independently count the bytes before invocation. For 129 bytes, prove no parser call; for invalid data, prove no effect call. Include an authorized positive control that reaches the same spy. Inject a synthetic effect failure; map to a safe documented error without retry, then run a valid request and confirm no shared state leaked.

**Implementation guidance / graduated hints:** first draw caller → admission → parser → validator → effect; if stuck, separate pure validation from the effect; only after an independent attempt, inspect the linked strict-parser lesson for duplicate-key handling. Implement yourself. Write the failing boundary test before code. For debugging, inspect the first rejected stage and compare expected/actual call counts; reproduce one defect in a disposable copy and show the targeted test detects it. Do not change the contract to make tests pass.

**Acceptance/evidence:** include a threat-to-test map, exact fixture lengths, stable typed outcomes, non-vacuous no-effect proof, error and recovery tests, explicit optimized-mode rejection, actual run log and limitations. Explain why bounded admission does not provide complete CPU/memory isolation or authentication. Clean up the workspace's generated artifacts and restore patches; no external side effects. Mastery: independently explain the guard order and a reviewer-chosen invalid fixture.

### P02 — Private report filesystem and overwrite prevention (intermediate)

**Lessons:** 17.03, 17.10 and 17.02. **Goal:** demonstrate actual file-state protection. **Prerequisites/tools:** pathlib, temporary directories, bounded reads, pytest. Implement `read_report(root, report_id)` and `publish_report(root, report_id, quantity)` in `p02_files.py`, tests in `tests/test_p02_files.py`. A trusted test fixture creates and owns a stable private root; caller may only choose `daily`, mapped to `daily.json` for reading. Read at most 128 bytes plus one sentinel byte; validate exact strict JSON quantity 0–100. For publishing in this standalone practice exercise, use the fixed output `published.json` inside root, matching the capstone filename. Require exact integer quantity, exclusive creation, deterministic UTF-8 JSON containing only that quantity; choose and document canonical bytes before testing. Return quantity on read and a documented safe success result on publish. Unknown ID, invalid root assumptions, outside/static link, nonregular object, malformed data, oversize or existing output cause a stable typed rejection; do not return path content. Cleanup only output created by the current failed operation. Stop further effects if safe cleanup cannot be established.

**Cases:** real valid 7, boundary sizes 127/128/129, unknown ID no content-reader call, missing file, directory instead of regular file, static outside-link to a synthetic sibling (outside bytes unchanged, spy proves no content read), existing output with known bytes, injected partial write failure and a subsequent valid call. Check a positive reader and writer control. Verify no outside state changed, original output unchanged, only owned partial output removed, and handles closed. Do not create races, touch actual system paths or bypass permissions. If the OS cannot create symlinks, record the required test BLOCKED.

**Hints and debugging:** design fixed names first; then separate containment/metadata policy from actual bounded content read. If stuck, compare `resolve` and lexical component methods in C04, then consult the lesson. Use a scoped writer fake for the controlled failure and a real filesystem for the ordinary exclusive-create claim. Investigate a false-positive overwrite test by comparing actual bytes and file existence, not just a return code.

**Acceptance/evidence:** source/tests, fixture ownership and permission assumptions, real state checks, typed error matrix, regression and restoration logs, cleanup record. Explain why containment checks are not race-proof and exclusive creation is not crash durability. No retry on failed effect without reviewed safety. Keep resource usage tiny. Mastery: reviewer changes a harmless fixture and you explain expected effects without AI.

### P03 — Fixed child adapter and failure classification (intermediate)

**Lessons:** 17.04, 17.01. **Goal:** distinguish policy correctness from subprocess behavior. **Prerequisites/tools:** subprocess, sys, pathlib, pytest, scoped mocks. Implement `run_health(action, runner, *, cwd)` in `p03_process.py` and tests in `tests/test_p03_process.py`; trusted caller supplies the private cwd and runner, never request input. Only `health` selects the exact benign child specified in the project brief; copy its fixed trusted absolute interpreter, fixed Python code/argv, `shell=False`, minimal explicit environment and two-second timeout policy. The child produces only the documented fixed small success marker. Verify return code and exact output before mapping to a safe result. No arbitrary executable, path, shell or user argument. Reject other operations before invoking the runner. Define typed start, timeout, nonzero, output-contract errors with no raw child output logged.

**Cases:** invalid action zero calls; valid action exactly one call with independently written expected argv/kwargs; real fixed child positive test; scoped fake runner returns nonzero, malformed output or raises `TimeoutExpired` / `OSError`; no blind retry, safe failure then valid request. Check cleanup of owned cwd and that environment test uses only synthetic markers, not real environment secrets. Do not intentionally spawn a slow or unbounded process. Separate simulated timeout from real timeout enforcement.

**Hints and debugging:** first make a table action → fixed args → expected result; compare spy call arguments and actual child integration; inspect a discrepancy before changing a mock. If stuck, read the earlier subprocess lesson after recording an attempt. Use standard subprocess API; native Python is preferable for calculations that do not require a child. Keep known output small; `capture_output` is not a universal memory cap, timeout is not whole-process-tree containment.

**Acceptance/evidence:** exact argv/flags, no-call proof plus positive control, actual fixed child run, simulated error classification, state and cleanup record, scope/OS limitations. Defend why no shell does not guarantee safety for arbitrary argument/executable selection. Do not claim Windows batch behavior or hard deadline from Linux tests.

### P04 — Owner-scoped temporary SQLite store (intermediate/advanced)

**Lessons:** 17.09, 17.01. **Goal:** verify value binding, row authority and persistent rollback. **Prerequisites/tools:** sqlite3, contextlib, pytest. In `p04_database.py` implement `list_labels(owner, sort_key)` and `add_batch(owner, labels)` for a temporary database initialized by your trusted fixture; tests in `tests/test_p04_database.py`. Owner is established by trusted harness, not caller text. Permit two fixed sorting choices `label` and `id`, mapped to fixed SQL fragments; bind all values. Return at most 5 rows, exact list of labels; batch accepts at most 3 nonempty strings of at most 32 UTF-8 bytes, preserves legitimate punctuation. Document stable typed errors for unknown sort, invalid batch and transaction failure. Use short transactions and explicit connection closure, no SQL from caller. The practice limits are distinct from the lesson implementation and do not change it.

**Cases:** two owners with distinct rows; apostrophe and Unicode; sort choices, row cap, unknown sort before connection; empty/over-limit batch and invalid label; inject failure after first insert using a controlled local constraint or scoped adapter double, then query from a fresh real connection for unchanged persistent state. Verify both owners unchanged; valid subsequent batch and closure. Document fixture schema, independent expected ordering (choose distinct labels), and why a rollback test must not mock the transaction being claimed. No real DB or malicious query text.

**Hints and debugging:** first define fixture rows and independent expected result table, then design owner predicate and parameter-binding boundary. If stuck, inspect the lesson's `closing` and transaction discussion. For a regression, choose a harmless defect in disposable source that returns wrong owner-scoped synthetic rows, reproduce via test, restore/fix and rerun. Treat incorrect owner access as a critical failure even when SQL is parameterized.

**Acceptance/evidence:** schema and temporary root record, bound punctuation, exact owner separation/limits, rollback state via fresh connection, closure, test integrity and safe error logs. Defend query binding versus identifier selection and transaction versus connection lifetime. No concurrency/crash-durability claim or production authorization.

### P05 — Fail-closed configuration and non-vacuous diagnostics (advanced)

**Lessons:** 17.05, 17.11. **Goal:** show that invalid configuration prevents work and diagnostics do not expose a dummy credential. **Tools:** dataclasses, logging, pytest capsys/caplog, scoped environment patching, private file sink. In `p05_diagnostics.py` implement `load_settings(mapping)` and `start(settings, adapter, logger)`; tests in `tests/test_p05_diagnostics.py`. For this practice task, require mode `lab`, integer timeout from one of the decimal strings `1` through `5`, and a fixed synthetic token fixture matching your documented nonempty 16–128 ASCII-character contract; do not access real env or use the token for real authentication. Reject missing, extra or invalid values before adapter call; produce a validated snapshot. Test the startup flow by calling load_settings before start; if loading rejects, start must not execute. Expose only mode and timeout in public representation; log only allowlisted event names and safe fields. Adapter is a fake with known outcomes. Timeout is a validated setting here, not real network enforcement. Document safe startup and adapter error codes; no exception raw text.

**Cases:** valid startup approved event and one adapter call; invalid settings zero calls; type/format/range/length boundaries; mutate fixture mapping after snapshot, test independence; inject expected and unexpected synthetic errors containing a dummy sentinel, exercise stdout/stderr, two stream handlers and actual temporary file sink. Assert event present and sentinel absent in every claimed sink with a fixed failure message. Avoid pytest introspection leaking sentinel on failure. Use fixture restoration and close/remove only owned handlers; subsequent valid startup independent. Test repr and public projection separately; no real credentials or external service.

**Guidance:** independently draw secret source → validated setting → adapter and safe public projection → sinks; decide what should never flow to each sink. Only if blocked, revisit the lesson's separation of safe events and secret fields. Diagnose a vacuous test by checking handler invocation and approved event before trusting absence. Reproduce a benign diagnostic regression with a fixed dummy value and do not print its raw content; restore before full tests.

**Acceptance/evidence:** scope/versions, invalid startup no effects, positive adapter and event control, safe error mapping, actual sink checks and cleanup, change/regression log, rotation/revocation plan on paper. Explain residual crash-report and third-party sink risks, and why omission is preferable to blanket regex replacement. No real token lifecycle operations or cryptographic claims.

### P06 — Offline destination policy and dependency evidence review (advanced integration)

**Lessons:** 17.06, 17.07, 17.12, 17.08. **Goal:** independently integrate two separate external-boundary contracts, not a full client or resolver. **Tools:** approved HTTPX MockTransport, pytest, JSON and hashlib for local synthetic artifacts if needed. In `p06_evidence.py`, implement (a) `fetch_summary(operation, client)` with a trusted fixture-created client that uses only MockTransport; arbitrary external clients are outside the contract and (b) `review_inventory(records, read_artifact)` as a pure admission/evidence review with an injected local reader. Tests in `tests/test_p06_evidence.py`. Only `summary` maps to fixed fictional `https://reports.invalid/summary`, method GET, no redirects, no inherited environment, TLS verification not disabled, explicit phase timeout policy. Accept only 200, Content-Type `text/plain` (UTF-8 body; allow absent charset or explicit UTF-8), identity/no compression, nonempty body at most 64 bytes for this practice task; enforce actual bytes while reading even if length missing. Close responses on failure; no retry. Invalid selector zero transport calls. Manifest: exactly two fictional normalized identities `lab-alpha` and `lab-beta`, versions `1.0` each, approved origin labels `internal`/`public` respectively, SHA-256 expected digests from reviewer-controlled benign local byte fixtures (not computed from the implementation under test). Reject malformed/duplicate/missing/unapproved entries before artifact read; reject missing/modified artifact after validation. Origin labels are synthetic assertions, not authenticated provenance. Do not resolve, download, install or publish packages.

**Cases:** exact GET/host/path, unknown selector, redirect to a second `.invalid` origin with no second call, 63/64/65 bytes, misleading or absent length, empty/invalid UTF-8, unsupported encoding, simulated transport failure and midstream closure; positive control and no actual network. For inventory: normalize equivalent names, duplicate, unexpected name, wrong version/origin, missing/malformed digest, changed bytes, positive reader call; zero reads on metadata rejection. Add a paper triage of an incomplete Bandit report and a skipped pip-audit package: decision, missing evidence, owner and review deadline. No fabricated scanner results. If HTTPX missing, mark HTTP task blocked; manifest work may still be independently attempted.

**Guidance:** independently draft the component contracts and test plan before code. Hint 1: keep transport injection separate from admission; hint 2: keep all metadata checks before artifact access; consult linked lessons only after recording initial attempt. Compare actual effect counts and close state, not only returned errors. Use bounded fake chunks/records and owned temporary files, clean up all streams and directories. Review what a MockTransport test cannot verify and what a digest does not authenticate.

**Acceptance/evidence:** independently written policy table, real offline mock calls only, report/manifest fixture oracle, error and cleanup evidence, threat register and scanner-blocker record, full relevant regression logs. Explain why these tests do not certify SSRF prevention, actual scanner execution, package resolution or provenance. Mastery: defend a changed destination-policy assumption and an unapproved manifest entry without relying on AI or performing network operations.

## 6. Integrated capstone revision and reviewer defence

Use [the project index](Projects/README.md) and [project brief](Projects/01-secure-file-and-command-validation-lab.md). The following is a practice and evidence crosswalk, not a completed acceptance tracker. The original capstone contracts remain `daily` → `daily.json`, max 128 bytes, exact integer 0–100, fixed `health` process with two-second timeout, exclusive publish. The practice-specific limits in §5 do not modify those requirements.

| Original acceptance ID | Review question / observable evidence to produce | Practice links |
|---|---|---|
| A17-01 | Can you show the correct quantity and exact type from an actual valid report with no unintended write? | P01, P02 |
| A17-02 | Where is the first protected effect? Show rejected ID/action and unauthorized request call counts, with a positive control. | P01–P03 |
| A17-03 | Show a static outside link in a private fixture rejected before reading; preserve owned sibling bytes. | P02 |
| A17-04 | Independently establish valid-shaped 127/128/129-byte fixtures and parser call behavior. | P01, P02 |
| A17-05 | Show actual fixed child, exact argv and policy; distinguish simulated failure from real execution. | P03 |
| A17-06 | Demonstrate apostrophe binding, rollback from fresh connection and explicit closure. | P04 |
| A17-07 | Show permitted event present and synthetic sentinel absent in reviewed sinks and failure paths. | P05 |
| A17-08 | Map assets, threats, controls, residual risks and test IDs; defend a changed assumption. | Q08 group, P01–P06 |
| A17-09 | Record actual scanner status and findings/triage or explicit blocker. Required L17-07 scanner execution cannot be waived by reporting. | Q07 group, P06 |
| X17-01 | Verify exclusive creation, preservation of existing bytes and no output on invalid data. | P02 |
| X17-02 | Show owned partial-write cleanup, safe stop if unresolved, recovery without blind retry. | P02 |
| X17-03 | Optional project HTTP implementation or reviewed N/A rationale; mandatory L17-06 offline evidence and SSRF defence remain. | P06 |
| X17-04 | Show explicit runtime checks under `-O`, and a meaningful independent regression with actual red/green evidence. | P01, P04 |
| X17-05 | Demonstrate approved clean setup, dependency evidence, runbook, independent defence and reproducibility. | All |

### 6.1 Changed requirement (mandatory in completion gate)

In a disposable branch of **your own capstone**, revise the maximum from 100 to 75. Keep the original 128-byte limit, selectors, authority checks, fixed child and output policy. Before editing the implementation, write independent 74/75/76, wrong-type and no-output-on-failure tests. Predict which baseline behavior fails the new requirement and why. Run and record that failure, implement the minimal correction, rerun the relevant focused and full suites, and explain downstream invariant changes. Restore the original baseline or retain the reviewed change only in its separate branch. Record revisions/digests, actual commands, output and reviewer disposition. No complete implementation or expected answer key is provided.

### 6.2 Unseen assessment and engineering defence

The reviewer selects new harmless cases independently of the public bank: at least a new invalid ID, malformed JSON, new dummy sentinel, existing-output case and one additional benign variant as specified by the gate. Do not publish their exact inputs or solutions here. Demonstrate predicted outcome, actual state, appropriate test level, defect correction and recovery. Do not use AI, notes or copied tests as a substitute for independent work during the assessment. All fourteen original project defence prompts and every lesson mastery requirement still apply.

Additional synthesis prompts (answer aloud or in writing, with real evidence from your own work):

- **D01.** Draw a data flow from untrusted caller to privileged effect. How would the same boundary apply to an AI document-processing service selecting a report by ID? Which parts of that system are outside M17?
- **D02.** Explain how you distinguish a failed authorization check, malformed data, a dependency failure and an incomplete test run. What observable evidence would change your diagnosis?
- **D03.** Review an AI-generated change that deletes a negative test, mocks the entire validator and reports “all tests pass.” Identify test-integrity failures and write a review request requiring independently derived oracles, a positive control and unchanged assertions.
- **D04.** Contrast test counts with actual security evidence. If 49 local tests passed but scanners never ran, what can be reported? What stays blocked and why?
- **D05.** Design a minimal local verification and foundational CI gate: collection, execution, actual scan dispositions, safe sanitized artifacts, failure triage. Distinguish proposed configuration from actual hosted execution. No hosted CI run is required by this question.
- **D06.** Defend your chosen trust assumptions, security controls and remaining risks; identify a concrete mitigation owner and review trigger. Explain the trade-off between narrower interfaces and feature flexibility, and where further platform/security review is needed.

## 7. Evidence, correction and independent mastery

Use the [completion gate](completion-gate.md) for the complete status model. This blank practice record is an author-proposed fallback, not a replacement for approved shared templates. Copy per question or exercise, and per assessed revision. Keep source and test revisions, expected values, exact commands, observed results and evidence references. Do not fill with imagined passes.

| Field | Learner record |
|---|---|
| Question/exercise ID and lesson | Pending |
| Attempt date / revision / assistance used | Pending |
| Mechanism, example/counterexample and assumptions | Pending |
| Independent expected output/effects/errors | Pending |
| Actual observation (if executable) and command | Not run |
| Test level, oracle, fixture, positive control and cleanup | Pending |
| Root cause, corrective action and focused/full rerun | Pending |
| Tool versions, OS, authorization and limitations | Pending |
| Status, reviewer, review date and next action | PENDING |

**Remediation:** categorize gaps as conceptual, Python semantics, boundary/authority, test design, tooling/environment, or evidence integrity. Return to the relevant numbered lesson, write a corrected explanation and test with a different benign fixture, then repeat retrieval after a delay. If an actual safety control failed, stop related effects and repair in an isolated copy; do not progress while the mandatory control or evidence is unresolved. Preserve original and revised attempts; never remove tests or lower expectations to obtain a green result. A scanner or tool blocker must be resolved through approved setup, or remain explicitly blocked.

**Exit:** all twelve lesson-level mastery requirements, the complete capstone acceptance criteria, changed requirement, unseen cases, no-AI defence and reviewed evidence packet must be addressed according to the gate. This practice bank is not an alternative to those requirements, and no numerical average substitutes for them. The final module roadmap (`roadmap-Secure-Python-Coding.md`) is the next scheduled document, not yet supplied at this point in the file sequence. Continue only with approved progression and explicit instruction.
