# Threat Modelling Small Python Services

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C05-Software Quality, Security and Production Engineering  
> **Module:** 17-Secure-Python-Coding  
> **Subcategory:** SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation  
> **Lesson:** 17.08 · design position 02/18 in module · 18/69 in category (prompt schedule)  
> **Baseline:** Python 3.13, standard library, pytest for verification  
> **Suggested effort:** 3–5 hours, including guided and independent work; revisit after the later security lessons.

## 1. Purpose, prerequisites and learning outcomes

In lesson 17.01, you learned to prevent untrusted data from becoming an unauthorized instruction. In this lesson, you learn to decide **where security controls belong and which failure cases they must address before writing the implementation**. A threat model is a structured, revisable representation of what needs protection, how a system operates, what could go wrong, what safeguards are required and what uncertainty remains. It connects software architecture to security requirements and verification evidence. It is not merely a diagram or a list of common attacks.

Consider two developers writing a report service. The first validates a report identifier and declares the service secure. The second asks who is permitted to read the report, whether another user can select the identifier, who controls the report directory, where errors are recorded, what happens if a file is large, and which tests prove the assumptions. Both know Python, but the second is applying security engineering. Threat modelling develops that reasoning habit.

### 1.1 What you must be able to do

- Identify assets, actors, entry points, dependencies, sensitive data and security objectives.
- Draw a data-flow diagram (DFD) with processes, stores, flows and explicit trust boundaries.
- Explain a plausible threat scenario in terms of an actor, precondition, weakness, affected asset and consequence.
- Apply STRIDE as a structured brainstorming aid; recognize its limitations.
- Prioritize risks using reasoned likelihood and impact estimates, not arbitrary confidence or a tool-generated score.
- Translate threats into measurable requirements, choose mitigations and assign an owner and verification method.
- Implement and test selected safeguards in a local Python service; show rejection before a sensitive sink and no unintended state change.
- Document residual risk, review the model after a design change and defend an unseen variation independently.

### 1.2 Prerequisite checkpoint and two-pass learning

| Prior curriculum | Required capability | Readiness diagnostic |
|---|---|---|
| M06, M07 | Exceptions, validation, files, CSV and CLI | Reject an invalid record with an explicit exception; describe how a CSV field enters Python. |
| M09 | Positive and negative tests, fixtures, AAA and failure diagnosis | Write a test asserting a callback is not invoked after rejection. |
| M16 (relevant concepts) | Domain logic versus side effects, dependency boundaries | Identify which function should decide access and which should read a file. |
| 17.01 | Trust, source, sink, authorization, allowlisting | Explain why a valid identifier is not a permission. |
| M14–15 previews | File/process/network/serialization interfaces | Identify an operation that crosses from Python into an OS or another interpreter. |

The category roadmap lists 17.01–07 as prerequisites for full threat-modelling mastery, but explicitly allows an introduction earlier. The scheduled order puts this lesson after 17.01 and before the remaining controls. Therefore use two passes: now learn the process and complete the local lab with familiar Python; after 17.02–07 and other M17 lessons, revisit the register with deeper file, command, database, network and secret-handling knowledge. Do not treat later lessons as already mastered. If a diagnostic fails, revise that prerequisite before the associated lab activity.

**Study method:** understand terminology → draw the design → enumerate threats → prioritize → specify safeguards → predict tests → implement → observe → revise → independently defend a changed design.

**Scope:** application-level design for small Python components. No live exploitation, real credentials, network probing, enterprise IAM architecture, compliance certification or production deployment. The lab is not an authentication system or a sandbox for hostile Python code.

## 2. From a business requirement to a security requirement

A functional requirement states what an application should do. A security requirement constrains who may do it, what data may be accessed, and under what conditions. A non-functional requirement might bound resource consumption or require traceability. These are complementary.

Example: an analyst needs a row count for an approved dataset. The service must not interpret the analyst's chosen dataset identifier as a path, must check the analyst's entitlement to the selected dataset and must not read an unapproved file. These conditions are part of correctness, not optional enhancements added after the feature works.

### 2.1 Core vocabulary

| Term | Meaning | Local report service example |
|---|---|---|
| Asset | Something of value that requires protection | Report content, operation permissions, availability, audit evidence |
| Actor | Person or system interacting with or influencing the design | Analyst, maintainer, upstream producer, compromised account |
| Threat source | Origin of potential harmful activity or event | Mistaken operator, malicious caller, faulty dependency |
| Threat | A potentially harmful event or action | Unauthorized report disclosure |
| Vulnerability | A weakness that may enable harm | Checking the operation but not the selected dataset entitlement |
| Attack surface | Interfaces and mechanisms through which the system may be influenced | Request fields, file contents, identity adapter, dependency installation |
| Entry point | Specific point at which input or a request arrives | CLI parser, request handler, importer |
| Trust assumption | A condition relied on by the design | Only the service maintainer may modify fixture files |
| Trust boundary | Interface between domains with different trust or authority assumptions | Caller → service; service → restricted storage |
| Sink | Operation that consumes data with meaningful interpretation or effect | File read, database operation, subprocess, HTTP request |
| Control | Measure intended to prevent, detect or reduce harm | Resource-specific authorization, audit record, size limit |
| Impact | Consequence if the scenario occurs | Disclosure of another customer's data |
| Likelihood | Contextual estimate of whether the harmful scenario may occur | High for an exposed interface with an absent check |
| Risk | Potential adverse consequence considered with likelihood, impact and uncertainty | Unauthorized disclosure given the current design |
| Residual risk | Risk remaining after a chosen treatment | A compromised trusted administrator may still read reports |

An asset can exist without being confidential. A public catalogue may require strong integrity and availability. Conversely, even a read-only service can expose highly sensitive information.

### 2.2 The CIA triad and additional objectives

- **Confidentiality:** information is disclosed only to authorized entities. A count may itself disclose a sensitive fact, even when no raw rows are returned.
- **Integrity:** information and actions remain accurate and protected against unauthorized modification. A manipulated input quantity could corrupt a business decision.
- **Availability:** authorized users can access a service when required. A costly request can interfere with legitimate processing even if it contains no injection.
- **Authenticity:** a claimed identity or origin has appropriate evidence. Authentication establishes identity with a defined level of assurance; it does not grant all permissions.
- **Accountability:** actions can be attributed and investigated with suitable evidence. A local list of events is not independently trustworthy proof of who acted.

Distinguish the threat from the vulnerability. “An analyst obtains another report” describes an event. “No resource-level permission check” describes a weakness. “Confidential report count is exposed” describes an impact. “Check the authenticated principal's permitted resource and operation before reading” describes a control. “An authorized user may disclose the count after receiving it” is one possible residual risk.

### 2.3 Why model before coding?

A test that verifies only successful processing can leave the most important constraint untested. A threat model supplies missing requirements. It also makes architectural decisions explicit: removing a shell dependency can reduce a category of risk more effectively than adding more string filters. Starting early reduces rework; maintaining the model during development catches changes to interfaces, privileges and data assumptions.

Threat modelling differs from a vulnerability scan (selected patterns or known issues), a code review (implementation inspection), a penetration test (authorized empirical security assessment), and a risk acceptance decision (an accountable owner decides whether remaining risk is tolerable). These activities complement each other. A model can identify a design weakness without running software, but cannot by itself establish that the implemented safeguard works.

## 3. A repeatable engineering process

Use four iterative phases: describe the design; identify and prioritize harmful scenarios; decide requirements and treatments; review the implementation and remaining risk. Begin with the smallest meaningful scope rather than drawing the entire organization.

```text
Business requirement + data classification + assumptions
                       |
                       v
               Model the current design
                       |
                       v
            Enumerate plausible threat scenarios
                       |
                       v
             Prioritize and choose treatments
                       |
                       v
            Requirements -> code -> tests/evidence
                       |
                       v
           Review remaining risk and assumptions
                       |
                       +---- design change? ----> update model
```

### 3.1 Define scope and ownership

Write a one-paragraph scope, including what you deliberately exclude. Identify the business owner (knows acceptable consequences), application engineer (knows data flows), storage or operations owner (knows runtime permissions), and reviewer (challenges assumptions and evidence). A solo learner may play these roles sequentially, but must not claim independent organizational approval.

For the worked case, the service reads two synthetic CSV reports and returns a count or sum. Only a trusted adapter supplies the principal. The service never changes the files, never accepts raw paths or command strings, and never uses a network connection. File identity, permissions and resource limits are explicit. An external command and external upload integration will be considered as future design alternatives, not implemented.

### 3.2 Inventory assets and classify their sensitivity

| Asset ID | Asset | Importance | Owner / custodian |
|---|---|---|---|
| A1 | Report rows and derived statistics | Confidentiality and integrity; private count is sensitive | Data owner |
| A2 | Principal-to-resource and operation policy | Integrity; wrong policy grants access | Service maintainer |
| A3 | Report directory and identifier map | Integrity, confidentiality | Storage owner |
| A4 | CPU, memory, local disk and execution time | Availability | Runtime owner |
| A5 | Security event records | Integrity, confidentiality, accountability | Service operator |
| A6 | Source, interpreter and installed dependencies | Integrity and availability | Package/release owner |

Use synthetic sensitivity classifications even in training. Do not put actual secrets in a threat-model document; architecture and vulnerability details may themselves be sensitive in a real organization.

### 3.3 Identify actors and capabilities

| Actor | Legitimate capability | Relevant limitations or concerns |
|---|---|---|
| Analyst | Count and sum the `public` report | May supply arbitrary request values; no entitlement to `private` |
| Auditor | Count `private` and `public` | No sum permission; authentication alone cannot authorize it |
| Trusted adapter | Establish principal before invoking service | Assumed correct; implementation not included |
| Report producer | Supplies report content through a controlled ingestion process | Data can still be malformed or excessive |
| Maintainer | Controls file map, application and dependency versions | Powerful; compromise exceeds normal caller assumptions |
| Runtime owner | Controls OS access and isolation | Must keep report root from untrusted writers |

A compromised analyst account does not need a different code interface; it can misuse the same legitimate interface. An accidental malformed file is also a threat to availability or integrity even without malicious intent. Do not assign motives as facts; describe plausible objectives (read restricted data, corrupt decisions, conceal actions, deny service).

## 4. Data-flow diagrams and trust boundaries

### 4.1 Notation and drawing procedure

A DFD answers where data comes from, where it goes, and what transforms or stores it. Unlike a control-flow chart, it need not show every `if` branch or loop. Use a companion sequence diagram if ordering matters to the security decision.

| Symbol in this lesson | Meaning |
|---|---|
| `[E1: Caller]` | External entity or actor |
| `(P1: Validate)` | Process that receives or transforms data |
| `[[D1: Reports]]` | Data store, whether disk, database or memory |
| `-- F1: request -->` | Directed data flow labelled with its content |
| `| B1 |` | Trust boundary marker; label the changed trust assumption |

Steps: draw external actors first; add the system processes; add stores and dependencies; trace both request and response; label data crossing each boundary; add error, administrative and background paths; then review with someone who knows the actual implementation. A boundary is a change in assumptions or authority, not necessarily a machine or network hop. Two components on one host can have different privileges; two processes running under the same account may have no enforced isolation at all. A diagram is not itself an enforcement mechanism.

### 4.2 Worked DFD: local report-and-operation service

```text
[E1: caller] -- F1: operation + dataset ID -- | B1 | --> (P1: validate request)
[E2: trusted adapter] -- F2: established principal --------> (P2: authorize)
(P1) -- F3: validated request -----------------------------> (P2)
(P2) -- F4: permitted dataset ID --> (P3: select trusted path / read bounded bytes)
(P3) -- F5: fixed path / read -- | B2 | --> [[D1: synthetic reports]]
[[D1]] -- F6: untrusted CSV content -- | B2 | --> (P3)
(P3) -- F7: parsed, validated amounts --> (P4: pure count/sum)
(P4) -- F8: integer result via handler -- | B1 | --> [E1]
(P1/P2/P3/P4 via handler) -- F9: fixed outcome event --> [[D2: local event sink]]
[E3: maintainer] -- F10a: reviewed fixtures -- | B3 | --> [[D1]]
[E3: maintainer] -- F10b: reviewed policy -- | B3 | --> [[D3: access policy / file map]]
[[D3]] -- F11: policy / file map --> (P2/P3)
```

B1 is the caller/service authority boundary. The caller may supply data but may not supply its own trusted identity. B2 is the application/storage boundary: the service relies on a controlled root but does not trust the content for parsing. B3 is the maintenance boundary; policy and fixture changes require authorized maintenance access. D3 is trusted configuration embedded in the local Python source, not a separate policy server. D2 is a separate data destination whose readers and retention need controls in a real service; the lab keeps it in memory. F2 is a privileged interface: if a future web adapter derives it from an arbitrary request field, B1 is broken even with perfect input validation.

The file read and return flows are separate because a fixed path does not guarantee well-formed content, and authorized file access does not justify disclosure to every caller. The result contains only an integer, which is still subject to authorization. The lab does not treat D1 as an independently isolated OS security domain: it assumes a privately controlled directory and ordinary file permissions, which the exercise does not implement as a new sandbox.

### 4.3 Future boundaries: file, process, network and credentials

If the program later imports data from an approved remote source or uses a fixed external executable, extend the model explicitly:

```text
PROPOSED DESIGN ONLY (not exercised)
[E4: reviewed credential source] -- credential --> (P5: importer)
(P5) -- approved destination / request -- | B4: network | --> [E5: remote provider]
[E5] -- response bytes -- | B4 | --> (P5) --> (bounded schema gate) --> [[D1]]
(P4 or new adapter) -- fixed executable + permitted argv -- | B5: process | --> [E6: child]
[E6] -- bounded output + status -- | B5 | --> (result validator)
```

Credentials must not be passed into caller-controlled command arguments or recorded in logs. B4 would need destination policy, authorization, TLS, response limits, and egress restrictions; B5 would need fixed executable and arguments, time/output limits and least privilege. File placement must not let a remote producer choose arbitrary destination paths. No network, credential or subprocess protection is claimed by the current implementation. The current pure Python operation eliminates the child-process requirement rather than attempting to secure an unnecessary shell. Lesson 17.04 will cover subprocess design; 17.06 will cover HTTP boundaries; 17.05/11 cover secrets; 17.03 covers file resolution and race risks.

### 4.4 Trace an allowed and denied request

```text
Caller          Handler             Authorization       Reader        Operation
  | request       |                       |                 |             |
  |-------------->| validate              |                 |             |
  |               |---------------------->| check both      |             |
  |               |<----------------------| permitted       |             |
  |               |---------------------------------------->| read        |
  |               |<----------------------------------------| amounts     |
  |               |------------------------------------------------------>| sum/count
  |               |<------------------------------------------------------| integer
  |<--------------| record outcome; return integer                         |

If validation or authorization fails: record a fixed rejection event and raise;
Reader and Operation are not invoked. No successful result is returned.
```

A successful audit callback is required by this lab before a result is returned. If it fails, the handler propagates the callback exception; on a rejection path that exception may supersede the original business error (which remains as exception context). Reading may already have occurred on an authorized path; no rollback of a read is possible, and this is not an atomic durable audit transaction. Such nuance is important when translating a diagram into requirements.

## 5. Threat identification with STRIDE

STRIDE is a mnemonic for six categories of security threats. Apply it to each relevant entity, flow, process, store and boundary. It is a guide for asking questions, not a guarantee of completeness. More than one category may apply to a scenario; classify by the security property you are investigating rather than duplicating risks solely to fill a table.

| Category | Property threatened | Question for the design | Example in this case |
|---|---|---|---|
| S — Spoofing | Authenticity | Can a caller be treated as a different principal? | Identity adapter accepts an unverified identity claim |
| T — Tampering | Integrity | Can data or policy change without authorization? | A producer changes quantity values or a writable file map is altered |
| R — Repudiation | Accountability | Can a disputed action be investigated reliably? | Outcome records are missing or can be modified |
| I — Information disclosure | Confidentiality | Can protected data reach the wrong party? | Analyst receives the private count or raw rows appear in diagnostics |
| D — Denial of service | Availability | Can ordinary processing consume excessive resources or fail repeatedly? | Large report contents overwhelm a parser or repeated reads monopolize a worker |
| E — Elevation of privilege | Authorization | Can a caller gain a capability it should not have? | Auditor obtains a sum despite count-only permission |

Repudiation concerns evidence about an action, not merely a person denying it. Logging is helpful only if event integrity, identity, retention and access are appropriate to the environment. A log line by itself is not non-repudiation. Spoofing focuses on identity, elevation on privileges; a spoofed identity may also enable elevation. Data validation can address malformed content but cannot distinguish all falsified business values from correct ones.

### 5.1 Write a useful threat statement

Use a consistent format:

```text
ID / affected asset / flow or component
Actor and capability:
Precondition or design weakness:
Harmful event and business consequence:
Existing controls and assumptions:
Proposed requirement and owner:
Verification method / residual risk:
```

Weak statement: “SQL injection risk.” Better statement for a future database adapter: “A caller influences a query value at the service-to-database boundary. If the adapter mixes values into SQL grammar, the query may access data outside the intended selection. Require bound values, fixed query structure and independent authorization; verify using a synthetic local database and literal punctuation.” No exploit payload or real database is necessary.

### 5.2 Build a threat register from the diagram

The following is a design-time register, not a list of verified vulnerabilities in the final lab. Scores refer to the hypothetical design **before** the proposed controls. The implementation is then checked against selected requirements.

| ID | STRIDE / asset / flow | Scenario and assumed weakness | Proposed requirement / treatment | Owner | Evidence plan | Residual risk or dependency |
|---|---|---|---|---|---|---|
| T1 | S / A2 / F2 | Caller can assert trusted identity if adapter copies caller claims | R1: keep identity out of request; trusted authentication adapter; mitigate | Identity/service owner | V1: reject extra identity field; real adapter review pending | Compromised identity provider or stolen identity; no real authentication in lab |
| T2 | I / A1 / F4, F8 | Valid dataset ID used by caller without entitlement | R2: resource-level permission before read; mitigate | Service owner | V2: forbidden resource, no reader call | Authorized insider redistribution; OS access bypass |
| T3 | E / A2 / F3–F4 | Permitted dataset does not imply permitted operation | R2: enforce exact principal–dataset–operation tuple; mitigate | Service owner | V3: auditor sum rejected, analyst sum succeeds | Incorrect policy configuration |
| T4 | T/I / A3 / F5 | Caller-controlled path reaches filesystem or untrusted writer changes target | R3: fixed identifier-to-path map, protected root; mitigate | Storage/service owner | V4: unknown identifiers rejected before file access; inspect fixed map | Race or symlink replacement if root assumption fails; M17.03 follow-up |
| T5 | T / A1 / F6–F7 | Malformed fields or invalid ranges corrupt aggregation | R4: exact schema, bounded count, value grammar and range; mitigate | Data/service owner | V5: malformed rows rejected; no successful result | Plausible but false source values; provenance not verified |
| T6 | D / A4 / F6 | Unbounded content read or parsing degrades availability | R5: read at most limit+1 bytes; reject overflow, cap records; mitigate | Runtime/service owner | V6: exact limit and limit+1, record limit | No wall-clock/aggregate quota; slow storage and repeated valid requests |
| T7 | R / A5 / F9 | Missing or unreliable event prevents investigation | R6: fixed outcome event before response; durable controlled audit in future; mitigate | Operator | V7: event on success/rejection; callback failure propagates | Volatile events, no trusted identity attribution or tamper resistance |
| T8 | I / A1 / F9 | Raw report content or sensitive exception included in event | R6: only fixed outcome and operation-independent labels; mitigate | Operator | V8: synthetic marker absent in event and normalized known parser errors | Other logs/tracebacks, memory and transport outside tested sinks |
| T9 | E/T / A3,A6 / future B5 | Arbitrary command construction creates extra interpretation boundary | R7: eliminate external command; use local Python aggregation; avoid | Service owner | V9: code inspection, fixed dispatch; unknown operation rejected | Future child process reintroduces risk; installed runtime trusted |
| T10 | T / A6 / maintenance | Untrusted dependency or maintainer changes code or fixtures | R8: reviewed sources, pinned approved environment, restricted writes; mitigate | Release owner | V10: provenance and permissions review; not executed as a control test | Compromised approved artifact or host; M17.07/12 |
| T11 | I / A1 / future B4 | Unrestricted importer sends data or credentials to unintended target | R9: keep network feature out of current scope; future destination policy and egress review; avoid now | Integration owner | V11: no networking code in current lab; future design review | Risk returns when integration added |

The register includes deliberate gaps. A model that records an unimplemented control as effective is worse than an incomplete model that identifies the work still needed. Owners above are illustrative engineering roles, not actual approvals.

## 6. Risk prioritization: make a decision rather than chase a score

Likelihood depends on exposure, actor capabilities, preconditions, existing control evidence and uncertainty. Impact depends on asset sensitivity, number of affected users, reversibility, integrity of decisions and availability requirements. A local one-user script and a multi-tenant payment service need different models. No universal risk formula is required.

For this exercise, use a simple **ordinal** scale: likelihood L=1 (unlikely under stated conditions), 2 (plausible), 3 (readily possible given exposed input and missing control); impact I=1 (minor/recoverable), 2 (material), 3 (severe for the stated business scenario). Unknown values require investigation, not a default low score.

```text
Illustrative prioritization score = L × I
1–2: low; 3–4: moderate; 6–9: high
```

| L \ I | 1 | 2 | 3 |
|---|---:|---:|---:|
| 1 | 1 | 2 | 3 |
| 2 | 2 | 4 | 6 |
| 3 | 3 | 6 | 9 |

This is a teaching heuristic, not a probability, monetary expected loss or official industry risk standard. For ordinal values, multiplication simply creates a sorting convention. Equal scores can represent different decisions. Escalate severe consequences even where likelihood is uncertain. Include evidence quality and explicit assumptions alongside the score.

| ID | Before-control L,I → score | Rationale | After-control estimate / disposition |
|---|---|---|---|
| T1 | 2,3 → 6 | Adapter may incorrectly accept claim; serious identity confusion | Not reassessed: adapter unimplemented; block real deployment |
| T2 | 3,3 → 9 | Caller can select known private dataset; disclosure severe | 1,3 → 3 conditional on correct policy, verified lab check and trusted principal |
| T3 | 3,2 → 6 | Caller can select operation; business rule bypass | 1,2 → 2 conditional on policy correctness |
| T4 | 2,3 → 6 | File-selection interface could escape scope | 1,3 → 3 conditional on protected root; OS assurance pending |
| T5 | 3,2 → 6 | Producer may send malformed data | 2,2 → 4; bounded validation does not establish truth |
| T6 | 3,2 → 6 | Unbounded input readily possible in initial design | 2,2 → 4; per-request byte/row controls but no aggregate budget |
| T7 | 2,2 → 4 | Evidence absent or mutable | Not reassessed for production; local event is volatile |
| T8 | 2,3 → 6 | Debugging may expose report data | 1,3 → 3 for tested event path only; other sinks unknown |
| T9 | 2,3 → 6 | Hypothetical external command interpreter | Feature removed; scenario not applicable to current dispatch |
| T10 | 1,3 → 3 | Assumes controlled package/source access, high consequence if false | Unverified; investigate provenance and runtime assumptions |
| T11 | 2,3 → 6 | Hypothetical external integration | Feature excluded; reopen when proposed |

**Worked reasoning:** T2 scores 3 × 3 = 9 because the original interface allowed arbitrary dataset selection and disclosure is severe. Once exact resource permission is enforced, a wrong result should require another failure (e.g., incorrect trusted identity or policy). An illustrative lower likelihood of 1 yields 3; impact is unchanged because disclosure remains harmful. A passing test does not statistically estimate probability. The estimate must be challenged by a reviewer and revised if assumptions change. T10 can deserve urgent investigation despite a lower score because its assumptions are unverified and the impact is severe.

Treatment choices: avoid by removing a capability (T9), mitigate by introducing a safeguard (T2), transfer selected responsibility or financial consequence through a defined agreement (does not make the underlying vulnerability disappear), or accept remaining risk through an accountable decision with rationale, review date and expiry. Never mark accepted simply because an engineer could not implement the fix. For the lab, every remaining production risk is an explicit limitation, not a risk acceptance sign-off.

## 7. Convert the model into architecture and testable contracts

A threat register is useful only if it drives changes. Translate the entries into verifiable statements. Separate request validation, authorization, input reading, parsing, pure computation and event recording. Narrow the interface so that it cannot express arbitrary paths or code. Least privilege concerns both what the caller may request and what the service process can do; the lab implements the first and assumes the OS restrictions for the second.

| Requirement | Contract and acceptance oracle |
|---|---|
| R1 | Request is exactly a dict with `dataset` and `operation`; exact string values only. An identity field in a request is rejected. `principal` comes from a simulated trusted adapter; unknown principals denied. |
| R2 | Allow only (`analyst`,`public`,`count`), (`analyst`,`public`,`sum`), (`auditor`,`public`,`count`), (`auditor`,`private`,`count`). All other combinations rejected before reader invocation. |
| R3 | Map dataset IDs to `public.csv` or `private.csv` under a caller-inaccessible, privately owned lab root. No arbitrary paths. No hostile-directory or symlink-race guarantee. |
| R4 | UTF-8 CSV with exact header `amount`, 0–8 data rows; each single-column row contains 1–3 ASCII digits representing integer 0–100. No trimming, no coercion of missing fields. Blank or wrong-width row rejected. |
| R5 | File limit 128 bytes inclusive. Read at most 129 bytes once from a blocking regular fixture file. Reject too many rows or bytes. No network, decompression, deadline or aggregate quota in lab. |
| R6 | Return an integer only after emitting `ok`; expected failure emits one fixed outcome (`invalid_request`, `denied`, `invalid_report`, `storage_error`) and raises. No raw values in these event strings. Event callback failure propagates; no durable delivery guarantee. |
| R7 | Only fixed Python count/sum dispatch; no shell, subprocess, `eval` or dynamic imports driven by request. |
| R8/R9 | Maintain trusted runtime/files and no network feature; external controls remain design assumptions and future reviews. |

**Preconditions:** the trusted adapter supplies identity independently from raw data; reader and event callback are internal dependencies; root contains only newly created regular synthetic files and is not writable by an untrusted party. Do not pass untrusted Python objects, code or callbacks into this interface. A Python function argument is not an unforgeable trust token. The public entry point is `handle`, not its helpers.

**Postconditions and invariants:** valid, permitted requests compute exactly the selected statistic; all validation/access failures occur before reading; malformed file data never reaches aggregation; rejected requests do not modify reports; no input is executed as a command; event strings contain no raw request or report content. The event list is an intended side effect, so “no side effects” would be inaccurate—there must be no *unauthorized* read or write on rejection. Operational failures after an authorized read do not promise the read never occurred.

## 8. Guided lab — a model-driven local Python service

**Overview:** build the service in Section 7, prove selected requirements and map them to the threat register. Difficulty: beginner/intermediate, with advanced reasoning about assumptions. Associated lesson: 17.08. Use M06 exceptions, M07 CSV, M09 pytest and 17.01 validation. This is a service function with a local driver, not an HTTP server or a general-purpose command runner. No new permanent curriculum directories are required.

### 8.1 Setup and safety

Use a fresh disposable working directory that you own; create only `threat_lab.py` and `test_threat_lab.py` below. The driver creates an OS-provided temporary directory and removes it on normal exit or ordinary exceptions. Tests use pytest temporary fixture directories; pytest may retain them according to its retention settings, so never use confidential data. Do not run elevated, point the reader at real files, introduce symlinks or special files, execute shell strings, start services, or generate large data. Stop if any path or dependency is not the one you intended.

Use an existing approved Python 3.13 virtual environment. If pytest is not available, follow M08 approved dependency installation and record exact version and provenance before running. Do not install a similarly named package or bypass index policy. Without pytest, do the paper design and driver; automated verification remains incomplete. Activation instructions vary by OS; use the interpreter in your selected environment. These commands only inspect environment or run the locally authored files:

```text
python --version
python -m pip --version
python -m pytest --version
python threat_lab.py
python -m pytest --collect-only -q test_threat_lab.py
python -m pytest -q test_threat_lab.py
```

The whole lab uses less than a few KiB of synthetic data per test, with no paid dependencies, GPUs or external calls. Typical runs are short; if any run hangs or unexpectedly accesses other resources, interrupt it and inspect the setup. Byte and row limits are not process-wide memory or time limits. Do not test resource exhaustion using actual large inputs.

### 8.2 Implementation (`threat_lab.py`)

```python
import csv
import io
import re
from dataclasses import dataclass
from pathlib import Path
from tempfile import TemporaryDirectory
from collections.abc import Callable

MAX_BYTES = 128
MAX_ROWS = 8
FILES = {"public": "public.csv", "private": "private.csv"}
OPERATIONS = {"count", "sum"}
PERMISSIONS = frozenset({
    ("analyst", "public", "count"),
    ("analyst", "public", "sum"),
    ("auditor", "public", "count"),
    ("auditor", "private", "count"),
})

class InputError(ValueError):
    pass

class AccessDenied(PermissionError):
    pass

class ReportError(ValueError):
    pass

@dataclass(frozen=True)
class Request:
    dataset: str
    operation: str


def validate(raw: object) -> Request:
    if type(raw) is not dict or len(raw) != 2:
        raise InputError("invalid request shape")
    if set(raw) != {"dataset", "operation"}:
        raise InputError("invalid request fields")
    dataset, operation = raw["dataset"], raw["operation"]
    if type(dataset) is not str or type(operation) is not str:
        raise InputError("invalid request type")
    if len(dataset) > 7 or len(operation) > 5:
        raise InputError("invalid request length")
    if dataset not in FILES or operation not in OPERATIONS:
        raise InputError("unsupported selection")
    return Request(dataset, operation)


def authorize(principal: object, request: Request) -> None:
    if type(principal) is not str or len(principal) > 7:
        raise AccessDenied("access denied")
    if (principal, request.dataset, request.operation) not in PERMISSIONS:
        raise AccessDenied("access denied")


def read_report(root: Path, dataset: str) -> bytes:
    # Internal adapter: root and its regular files are controlled fixtures.
    # The request cannot choose root, filename or open mode.
    with (root / FILES[dataset]).open("rb") as stream:
        data = stream.read(MAX_BYTES + 1)
    if len(data) > MAX_BYTES:
        raise ReportError("report too large")
    return data


def parse_report(data: bytes) -> list[int]:
    if type(data) is not bytes or len(data) > MAX_BYTES:
        raise ReportError("invalid report bytes")
    try:
        text = data.decode("utf-8", errors="strict")
        reader = csv.reader(io.StringIO(text, newline=""), strict=True)
        if next(reader, None) != ["amount"]:
            raise ReportError("invalid report header")
        amounts = []
        for row in reader:
            if len(amounts) >= MAX_ROWS:
                raise ReportError("too many rows")
            if len(row) != 1 or re.fullmatch(r"[0-9]{1,3}", row[0]) is None:
                raise ReportError("invalid report row")
            value = int(row[0])
            if not 0 <= value <= 100:
                raise ReportError("invalid amount")
            amounts.append(value)
        return amounts
    except (UnicodeDecodeError, csv.Error):
        # The ordinary rendered error does not include raw report text.
        # Exception context still exists; do not expose internal exceptions.
        raise ReportError("invalid report encoding or CSV") from None


def aggregate(operation: str, amounts: list[int]) -> int:
    if operation == "count":
        return len(amounts)
    if operation == "sum":
        return sum(amounts)
    raise InputError("unsupported selection")


def handle(raw: object, principal: object,
           read: Callable[[str], bytes], emit: Callable[[str], None]) -> int:
    # Separate business failures from event-delivery failures.
    try:
        request = validate(raw)
        authorize(principal, request)
        amounts = parse_report(read(request.dataset))
        result = aggregate(request.operation, amounts)
    except InputError:
        emit("invalid_request")
        raise
    except AccessDenied:
        emit("denied")
        raise
    except ReportError:
        emit("invalid_report")
        raise
    except OSError:
        emit("storage_error")
        raise
    emit("ok")
    return result


def main() -> None:
    with TemporaryDirectory(prefix="threat-lab-") as directory:
        root = Path(directory)
        (root / "public.csv").write_bytes(b"amount\n0\n7\n100\n")
        (root / "private.csv").write_bytes(b"amount\n42\n")
        events: list[str] = []
        def read(dataset: str) -> bytes:
            return read_report(root, dataset)
        print(handle({"dataset": "public", "operation": "sum"},
                     "analyst", read, events.append))
        try:
            handle({"dataset": "private", "operation": "count"},
                   "analyst", read, events.append)
        except AccessDenied:
            print("request denied")
        print(events)


if __name__ == "__main__":
    main()
```

### 8.3 Read and trace the code

The dataclass packages validated data and prevents ordinary reassignment; it does not prove authenticity and can be constructed by other Python code. `Callable[[str], bytes]` describes the reader interface; the type annotation does not enforce security. The handler injects trusted dependencies to separate policy from I/O, making it possible to observe whether a rejected request touched the reader. The `type(...) is ...` checks intentionally limit the accepted input domain to ordinary parsed built-in objects. Request length checks precede lookup; arbitrary text is never repaired into a supported choice. The permission table requires the complete triple; checking only the role or operation would be insufficient.

The internal reader selects a file from a server-owned map and opens it read-only in binary mode. The context manager closes the handle even when the operation raises under ordinary exception unwinding. Reading one extra byte distinguishes a full-size accepted file from an oversized file without loading the whole file. This relies on a regular blocking file and a controlled root. Do not generalize this exact reader to sockets, pipes or hostile directories. `parse_report` repeats the byte limit at its own input boundary so an alternative internal adapter cannot accidentally bypass it. UTF-8 decoding and CSV parsing can fail separately. Strict mode does not replace schema validation or guarantee acceptance of only a single canonical CSV grammar; the field rules govern the accepted business content. Quoted valid numbers are accepted as CSV data; leading zeros are allowed by the stated grammar. Missing header, empty field, blank row, extra column, non-ASCII digits, negative and out-of-range values are rejected.

`re.fullmatch` requires the entire field to satisfy the numeric pattern. The bound of 1–3 ASCII digits is an application policy; `int` is called only after that rule. The amount 0 is valid, unlike `if not value` logic. `MAX_ROWS` is checked before appending the next row. The parser only returns a list after all rows pass, preventing partially validated records from reaching aggregation. The pure aggregation does not read files, mutate data or spawn external commands. For the given fixture, the sum is 0 + 7 + 100 = 107 and the count is 3. A header-only file is a valid zero-row report by design.

Expected driver output (predict before running):

```text
107
request denied
['ok', 'denied']
```

The denied request has a syntactically valid ID and operation, but no entitlement. It stops in `authorize`, not in the validator. An `AccessDenied` inherits from `PermissionError`, which is an `OSError`; handling it before the broader storage exception is important. The handler records a fixed outcome and re-raises the original expected error. A caller-facing adapter must map failures to safe public messages and avoid exposing exception objects or tracebacks; the lab driver only prints a fixed denial. The handler does not guarantee that unexpected programming errors, event callback failures or process termination are recorded. An event callback exception is not turned into a fake success. A real audit design needs trustworthy attribution, access restrictions, bounded retention and delivery/failure policy.

### 8.4 Complexity and resource reasoning

Let n be admitted file bytes (n ≤ 128) and r be data rows (r ≤ 8). For this bounded grammar, decoding/parsing is approximately O(n) work and O(n + r) auxiliary storage, excluding interpreter and library overhead. Counting a Python list uses its stored length (constant time in CPython); summing visits r values (O(r), with small bounded integer values here). The sum is at most 8 × 100 = 800. A Python object's memory footprint is not equal to the raw file size; CSV strings and integers allocate additional objects. The maximum single read is 129 bytes, not an overall memory cap. If a future program admits m simultaneous requests, per-request limits alone do not bound aggregate CPU or memory without a concurrency/queue policy. Lesson 17.10 explores such limits; do not benchmark or stress-test here.

### 8.5 Verification (`test_threat_lab.py`)

Design your own expected results before reading the tests. The matrix includes unit-level contract tests and integration tests with real temporary file fixtures; the no-call spy observes the actual service path, not a mock of the validator or policy. The suite is not a network, operating-system permissions or authentication test.

```python
import pytest
import threat_lab
from threat_lab import (
    AccessDenied, InputError, ReportError, handle, parse_report, read_report,
)


@pytest.fixture
def reports(tmp_path):
    (tmp_path / "public.csv").write_bytes(b"amount\n0\n7\n100\n")
    (tmp_path / "private.csv").write_bytes(b"amount\n42\n")
    return tmp_path


def snapshot(root):
    return {p.name: p.read_bytes() for p in sorted(root.iterdir())}


@pytest.mark.parametrize("dataset,operation,principal,want", [
    ("public", "count", "analyst", 3),
    ("public", "sum", "analyst", 107),
    ("public", "count", "auditor", 3),
    ("private", "count", "auditor", 1),
])
def test_allowed(reports, dataset, operation, principal, want):
    before = snapshot(reports)
    calls, events = [], []
    def reader(selected):
        calls.append(selected)
        return read_report(reports, selected)
    result = handle({"dataset": dataset, "operation": operation},
                    principal, reader, events.append)
    assert result == want
    assert calls == [dataset]
    assert events == ["ok"]
    assert snapshot(reports) == before


@pytest.mark.parametrize("raw", [
    None, [], {}, {"dataset": "public"},
    {"dataset": "public", "operation": "count", "principal": "auditor"},
    {"dataset": [], "operation": "count"},
    {"dataset": "public", "operation": True},
    {"dataset": "other", "operation": "count"},
    {"dataset": "a/b", "operation": "count"},
    {"dataset": "public", "operation": "other"},
    {"dataset": "public", "operation": "COUNT"},
    {"dataset": "publicxX", "operation": "count"},
])
def test_invalid_before_read(reports, raw):
    before = snapshot(reports)
    calls, events = [], []
    def reader(selected):
        calls.append(selected)
        return read_report(reports, selected)
    with pytest.raises(InputError):
        handle(raw, "analyst", reader, events.append)
    assert calls == []
    assert events == ["invalid_request"]
    assert snapshot(reports) == before


@pytest.mark.parametrize("dataset,operation,principal", [
    ("private", "count", "analyst"),
    ("private", "sum", "analyst"),
    ("public", "sum", "auditor"),
    ("private", "sum", "auditor"),
    ("public", "count", "unknown"),
    ("public", "count", None),
    ("public", "count", []),
    ("public", "count", "analystx"),
])
def test_denied_before_read(reports, dataset, operation, principal):
    before = snapshot(reports)
    calls, events = [], []
    def reader(selected):
        calls.append(selected)
        return read_report(reports, selected)
    with pytest.raises(AccessDenied):
        handle({"dataset": dataset, "operation": operation},
               principal, reader, events.append)
    assert calls == []
    assert events == ["denied"]
    assert snapshot(reports) == before


@pytest.mark.parametrize("raw,want", [
    (b"amount\n", []),
    (b"amount\n0\n100\n", [0, 100]),
    (b"amount\n001\n", [1]),
    (b"amount\n0\n" + b"1\n" * 7, [0] + [1] * 7),
    (b'amount\n"7"\n', [7]),
])
def test_valid_report(raw, want):
    assert parse_report(raw) == want


@pytest.mark.parametrize("raw", [
    b"", b"wrong\n1\n", b"amount\n\n", b"amount\n1,2\n",
    b"amount\n-1\n", b"amount\n101\n", b"amount\n1000\n",
    b"amount\n 7\n", b"amount\n\xff\n", b'amount\n"7\n',
    b"amount\n" + b"1\n" * 9,
    "amount\n７\n".encode("utf-8"),
    b"x" * 129,
])
def test_invalid_report(raw):
    with pytest.raises(ReportError):
        parse_report(raw)


@pytest.mark.parametrize("size", [127, 128, 129])
def test_reader_byte_limit(reports, size):
    path = reports / "public.csv"
    path.write_bytes(b"x" * size)
    # Test the reader separately: these are byte fixtures, not valid CSV.
    if size <= 128:
        assert read_report(reports, "public") == b"x" * size
    else:
        with pytest.raises(ReportError, match="report too large"):
            read_report(reports, "public")
    assert path.read_bytes() == b"x" * size


def test_bad_report_event_and_no_write(reports):
    marker = "SYNTHETIC_PRIVATE_MARKER"
    (reports / "public.csv").write_bytes(f"amount\n{marker}\n".encode())
    before = snapshot(reports)
    events = []
    with pytest.raises(ReportError) as error:
        handle({"dataset": "public", "operation": "sum"}, "analyst",
               lambda selected: read_report(reports, selected), events.append)
    assert events == ["invalid_report"]
    assert marker not in str(error.value)
    assert marker not in repr(events)
    assert snapshot(reports) == before


def test_missing_file_operational_error(reports):
    # Remove only a fixture file created for this test.
    (reports / "public.csv").unlink()
    events = []
    with pytest.raises(FileNotFoundError):
        handle({"dataset": "public", "operation": "count"}, "analyst",
               lambda selected: read_report(reports, selected), events.append)
    assert events == ["storage_error"]
    assert snapshot(reports) == {"private.csv": b"amount\n42\n"}


def test_callback_failure_not_success(reports):
    events, calls = [], []
    def reader(selected):
        calls.append(selected)
        return read_report(reports, selected)
    def unavailable(event):
        events.append(event)
        raise RuntimeError("event sink unavailable")
    before = snapshot(reports)
    with pytest.raises(RuntimeError, match="event sink unavailable"):
        handle({"dataset": "public", "operation": "count"}, "analyst",
               reader, unavailable)
    assert events == ["ok"]  # attempt, not a delivered audit record
    assert calls == ["public"]
    assert snapshot(reports) == before


@pytest.mark.parametrize("bad_data", [b"x" * 129, "amount\n7\n", b"amount\n101\n"])
def test_bad_adapter_data_never_reaches_aggregation(monkeypatch, bad_data):
    # Observe calls without replacing actual aggregation behavior.
    original = threat_lab.aggregate
    calls, events = [], []
    def observed(operation, amounts):
        calls.append(operation)
        return original(operation, amounts)
    monkeypatch.setattr(threat_lab, "aggregate", observed)
    with pytest.raises(ReportError):
        handle({"dataset": "public", "operation": "sum"}, "analyst",
               lambda selected: bad_data, events.append)
    assert calls == []
    assert events == ["invalid_report"]


def test_denied_with_unavailable_event_sink(reports):
    calls, events = [], []
    before = snapshot(reports)
    def reader(selected):
        calls.append(selected)
        return read_report(reports, selected)
    def unavailable(event):
        events.append(event)
        raise RuntimeError("event sink unavailable")
    with pytest.raises(RuntimeError, match="event sink unavailable") as error:
        handle({"dataset": "private", "operation": "count"}, "analyst",
               reader, unavailable)
    assert isinstance(error.value.__context__, AccessDenied)
    assert calls == []
    assert events == ["denied"]
    assert snapshot(reports) == before
```

### 8.6 Test plan and failure analysis

| Evidence ID | Expected verification | Limits |
|---|---|---|
| V1 | Extra identity claim rejected; unknown principal rejected | Does not authenticate a real principal |
| V2/V3 | Unauthorized pairs rejected, zero reader calls; all four allowed triples succeed | Does not establish the correctness of a future policy |
| V4 | Unknown dataset/path-like literal rejected before read; real fixture path selection | Does not exercise symlink races or OS ACLs |
| V5 | Positive, empty-data, range, row count, malformed CSV/encoding/width cases; bad adapter data never invokes aggregation | Does not prove all possible CSV behavior or source truth |
| V6 | 127, 128, 129 bytes; 8 and 9 rows; inspect read bound | No runtime deadline, load or concurrency measurements |
| V7/V8 | Fixed outcome, marker absent, missing-file and callback failures on allowed and denied requests | No durable audit, other log sinks or public transport |
| V9 | Fixed dispatch, reject unknown operations | Source review, not universal security proof |
| V10/V11 | Review trusted package/root and absence of network code | Operational controls not executed |

The `snapshot` helper reads both known fixture files for independent state comparison. Those reads are part of test setup and assertions, not part of the service's request path. They do not negate the service's zero-reader-call invariant. The tests compare file bytes and names, not every OS metadata change (e.g. access timestamps). A test passes only if the operation, result or exception, event and relevant state match the independently specified oracle. For byte-limit tests use meaningless small bytes on purpose: the reader's size contract differs from the CSV parser's semantic contract.

### 8.7 Negative control and troubleshooting

After the baseline passes, make a disposable copy of the lab files. In that copy only, simulate an accidental authorization regression by granting the analyst permission for the private count in the policy table. Do not perform this experiment against any real service. Run the existing denied-case tests unchanged and expect the relevant case to fail because the request returns normally instead of raising. Restore the original policy, rerun the full suite, inspect the diff and remove the copy. This checks that at least one test detects a concrete policy defect; it is not comprehensive mutation testing. Never change the expected result to make the defect pass.

| Symptom | Investigation and corrective action |
|---|---|
| Unexpected `InputError` on allowed case | Check request shape, exact operation and string length; compare with R1. Do not broaden policy to fix an invalid fixture. |
| Unauthorized case returns a number | Trace the complete permission tuple and ensure check occurs before reader; preserve regression test. |
| Denial becomes `storage_error` | Inspect exception ordering: `AccessDenied` is also an `OSError`. |
| Header-only report rejected | Compare with contract allowing zero rows; distinguish empty file from header-only file. |
| Test passes with no collected cases | Inspect `--collect-only`, file names and exit status; zero tests is not evidence of correctness. |
| Missing file | Recreate only the disposable synthetic fixture, verify directory; do not catch all errors and return zero. |
| Event callback fails | Keep failure distinct from successful response; real service needs delivery policy, do not silently ignore it. |
| Unexpected long execution | Interrupt; check fixture path and that it is a regular file, verify bounded read and environment. |

Evidence to record: Python/interpreter/OS and pytest versions, fixture bytes, commands, collected and executed cases, actual driver output, failing negative-control result, restored passing result, diff, and unverified assumptions. A passing suite does not demonstrate authentication, durable audit, filesystem isolation or production availability. Cleanup: close editors and processes, remove only your own disposable lab directories and any retained pytest fixture copies you created, preserve sanitized evidence. Never delete a directory you cannot identify with certainty.

## 9. Design trade-offs, residual risk and review maintenance

| Decision | Benefit | Cost / limitation | Alternative or follow-up |
|---|---|---|---|
| Fixed dataset IDs | Narrow interface, easier policy and tests | New datasets require explicit map and permission updates | Trusted catalogue with reviewed ownership policy |
| Exact permission triples | Easy to reason about for a tiny service | Large policy sets become harder to maintain | Reviewed policy abstraction and centralized enforcement in later architecture |
| Pure count/sum rather than shell | Eliminates child execution dependency | Less flexible for complex external processing | Fixed reviewed adapter only if needed, M17.04 |
| Small byte/row caps | Limits local per-request work and makes tests cheap | Rejects otherwise useful large reports | Streaming, quotas, deadlines and controlled worker resources, M17.10 |
| Fixed event strings | Minimizes accidental leakage in tested event path | Limited forensic attribution and timing information | Safe structured audit metadata, protected sink, M17.11/M18 |
| Deny unknown requests | Prevents accidental new capability | Clients must handle errors and upgrades | Versioned interface with explicit permissions, M16 |

Defense in depth means multiple controls address different failure modes. Validation does not replace authorization; authorization does not secure a filesystem root; a protected root does not make content trustworthy; bounded input does not establish provenance; audit does not prevent disclosure. Avoid adding a redundant mechanism merely to claim layers. Each layer needs a purpose, an owner and verification.

### 9.1 Maintain the model as a living engineering artifact

Record scope/version, date, assumptions and their owners, DFD, asset/actor inventory, register, requirements, evidence links, open issues, treatment decisions, reviewer and next review trigger. A model may be a Markdown file or an approved issue system; no specialized tool is required. Real organizations should restrict access to sensitive details, manage revisions and review changes with relevant owners. For this lesson, use a local note in the exercise workspace, not a new permanent curriculum document.

Example change request: “Add a remote importer to refresh the public dataset every hour.” Before coding, update the actor and dependency list, add B4 and credential flow, revisit T4/T5/T6/T8/T10/T11, identify new assumptions about provider identity, approved destinations, response size, file replacement and credential storage. Assign controls and evidence, such as mocked transport rejecting unsupported destination before network, malformed response no publication, and synthetic secret absent from logs. These are proposed tests, not executed here. A real change may add retry/idempotency and recovery requirements; defer detailed mechanisms to M18. Do not enable an arbitrary URL or live request as a shortcut.

Review triggers: new user roles or data types; changed authorization or deployment configuration; new dependency, filesystem destination, subprocess or API; modified credentials/logging; increased load; incident or discovered flaw; stale evidence; scheduled review date. If an assumption fails, reopen affected entries even when code has not changed. Remove old controls only after updating the model and verifying the replacement.

### 9.2 Risk disposition template (learner record)

```text
Model revision / scoped system / date:
Change or assumption under review:
Threat ID and affected assets/flows:
Likelihood, impact, rationale, confidence:
Treatment decision and reason:
Owner and due date:
Security requirement and verification method:
Evidence status: proposed / observed / failed / blocked:
Residual risk and assumptions:
Approval status / reviewer / expiry / next review trigger:
```

A proposed safeguard, implemented code, executed test and accepted risk are four separate states. If the identity adapter remains absent, do not mark T1 closed for real deployment because the request validator rejected an extra field. If a control is untested, mark its evidence pending or blocked. If a residual risk exceeds the agreed tolerance, redesign or escalate; do not lower a score just to obtain approval.

## 10. Transfer to production engineering and AI systems

| Domain | Example asset or trust boundary | Useful threat-model decision |
|---|---|---|
| Backend/software engineering | User account → service → database | Separate authenticated identity, record entitlement and parameter binding. |
| Data engineering | External producer → ingestion → warehouse | Bound input, verify schema and provenance, prevent unauthorized writes; valid data can still be false. |
| DevOps/SRE/platform | Build runner → artifact store → runtime | Restrict build credentials and deployment rights, review dependency and artifact provenance; plan failure limits. |
| ML/MLOps | Training dataset/model artifact → training or serving runtime | Treat external artifacts as untrusted, review loader format, integrity and source; tests alone cannot establish model safety. |
| Generative AI | Retrieved document/model response → application tool | Distinguish instruction and data, validate tool arguments and authorize independently of model text. |
| Agentic AI | Agent planner → privileged execution adapter | Allowlist operations, limit permissions and budgets, require appropriate approval for irreversible actions. |
| AI infrastructure | Tenant request → shared compute worker | Identify tenant isolation, resource budgets, model artifacts, telemetry and credential boundaries. |

For example, an agent may propose a perfectly valid `sum` request for `private`. Syntax validation and a persuasive model response do not establish that the invoking identity may use that operation. Use external policy enforcement like the lab's handler, then add model-specific safeguards later. This lesson provides the reasoning pattern, not the full threat model of an LLM, distributed service or cloud platform.

Stage-level transfer: the rule-based risk review engine needs integrity of rules and input; the reusable validation library needs explicit boundary contracts; concurrent API collector needs destination and credential assumptions; plugin execution engine needs controlled operation selection; production Python application needs a maintained risk register, safe configuration and evidence. Reuse the model, not the entire lab implementation, for these projects.

## 11. Independent practice — do not read a solution before attempting

Use the same disposable Python environment and synthetic-only safety rules. For every exercise record requirements first, then threat statements and expected test results independently of the implementation. No new permanent folders or production services. All code, diagrams and notes are learner-created; no independent solutions are supplied here.

### Exercise A — Review a design before writing code (foundational)

**Objective and prerequisites:** apply Sections 2–6 to a local CSV summary tool; no coding dependency beyond M07. **Scenario:** a tool takes a dataset identifier and operation, reads from a trusted folder, returns a count, and stores a local outcome event. Two teams have different dataset entitlements. **Requirements:** draw external actors, processes, stores, request/result/error flows and at least two trust boundaries; inventory at least four assets; identify five distinct plausible threats; rank with rationale; assign each control, owner, test and residual risk. Do not assume a directory name establishes authority. **Input/output:** a written model, no external input; example allowed behavior is team A reading its own approved count, denied behavior is team A requesting team B's count. **Guidance:** first list legitimate use cases; then challenge each assumption; apply STRIDE as prompts. **Hints:** identify a valid-but-unauthorized request and a storage-related assumption. **Verification:** peer or self-review that every risk references an asset and flow; every selected control has an observable requirement. **Failure/recovery:** correct missing flows or contradictory policies before proceeding; no system changes. **Acceptance:** at least five non-duplicate risks, reasoned priorities, exact expected behavior for at least three rejection cases, documented limitations. Explain why a diagram alone is not a safeguard.

### Exercise B — Change the service policy (intermediate)

**Objective:** maintain model/code/test traceability without AI. **Prerequisite:** completed guided lab. **Problem:** add a `reviewer` principal allowed to count `private` but not `public`, and never sum; existing permissions unchanged. **Functional contract:** use exact principal–dataset–operation triples. Reject unknown identities and extra fields as before; preserve report contents and fixed events. **Non-functional:** no new dependency, network, arbitrary path or command; existing caps. **Structure:** copy the two lab files into a new disposable location. **Examples:** reviewer/private/count → 1; reviewer/public/count → AccessDenied; reviewer/private/sum → AccessDenied. **Guidance:** update actor inventory, T1–T3, R2, affected tests; write new tests before policy change. **Hints:** consider all four dataset-operation combinations, and check no read on denial. **Tests:** positive, forbidden pair, unknown identity, existing regression suite, state and event invariants. **Debugging:** capture a failing test before implementing; identify whether failure arises from policy or shape/length validation; make the smallest correction. **Verification:** use the commands in 8.1; preserve existing tests, inspect source diff; restore baseline by discarding only the exercise copy. **Acceptance:** all listed outcomes and fourth combination correct, all prior tests green, updated register and owner, explain remaining adapter and OS limitations. Do not change resource caps or add broad privileges merely to get green tests.

### Exercise C — Add a proposed dependency boundary (advanced within scope)

**Objective:** evolve an architectural model before implementing an integration. **Prerequisites:** Section 4.3 and Exercise A; M14 HTTP preview helpful. **Problem:** a future service receives a CSV from an approved remote provider, then publishes it to a fixed dataset location. **Output:** revised DFD, at least six distinct risk entries (or justified revisions), requirements and negative test specifications; optional pure local stub design, no live network. **Functional requirements:** fixed source identifier, strict allowed destination, validated bytes before publication, fixed target ID, safe failure without overwriting prior good data, no exposed credentials. **Constraints:** no real URL fetch, real token, OS command, production file, network scan, or unbounded input; mock or paper-only. **Examples:** supported provider with valid data → candidate publication; unknown provider → zero transport calls; malformed content → previous synthetic state preserved. **Guidance:** mark credential, network, file, trust and maintenance boundaries; assign actual controls to later lessons where needed. **Hints:** redirects, provenance and repeated updates change assumptions; application string validation alone is insufficient for network policy. **Verification:** independently determine normal/invalid/failure cases, explicit cleanup and recovery policy, test oracle and evidence status; do not claim mocked requests prove DNS/TLS or production egress enforcement. **Acceptance:** every new flow labelled; risk register contains owner, control, test, residual risk; identify at least three deployment-blocking unknowns and explain review triggers. No implementation of real authentication, HTTP fetching or durable storage is required here.

### Exercise D — Independent reviewer defence (intermediate/advanced)

Ask a reviewer (or choose an unseen variant after a delay) to change a requirement without showing code. Example variants: header-only reports become forbidden; a separate auditor role loses public access; an operational failure must be reported differently. First update the relevant risk and acceptance oracle, then implement in a disposable copy, run selected and full tests, and demonstrate that a harmless accidental policy defect is detected. Use only synthetic data and existing tool versions. Deliver the before/after model excerpt, failing and passing test results, source diff and explanation of residual risk. Acceptance is based on changed contract plus preserved unchanged requirements—not on matching a predefined solution.

## 12. Knowledge assessment and mastery verification

Answer without notes before checking this lesson. Include mechanisms, assumptions and counterexamples rather than definitions only.

1. Distinguish an asset, threat, vulnerability, control and residual risk using one local service example.
2. Why does a valid dataset identifier not prove entitlement? Which boundary enforces this?
3. Draw a flow showing a file producer, parser, operation, output and audit sink. Label trust changes.
4. Explain all six STRIDE categories and why they can overlap.
5. Describe the difference between spoofing and elevation of privilege in the worked case.
6. Why can a read-only service cause information disclosure or denial of service?
7. What assumptions are needed for a fixed file map to be a reasonable control? What if an untrusted party can modify the directory?
8. Given L=2 and I=3, calculate the illustrative score. Explain why it is not a probability and why severe low-likelihood risks may still require escalation.
9. Explain how the 129-byte read supports a 128-byte limit, and which resource risks remain.
10. Why is an event string not sufficient to prove non-repudiation? What additional evidence is needed?
11. Why does the no-call test need the actual validator and authorization logic? What does a state snapshot fail to observe?
12. What does the event callback failure test establish, and what does it not establish?
13. Describe a case where removing a feature is a stronger treatment than adding a validator.
14. Which tests and model entries change when a remote importer is proposed?
15. Why does an LLM's confident tool request still need authorization outside the model?
16. Explain when a threat should remain open despite a passing test.

### 12.1 AI-assisted coding verification

First draw your own DFD and threat register. Write the acceptance oracles by hand. Only then ask an AI coding assistant to review the model or suggest an improvement. Verify whether its proposed changes alter permissions, broaden input, introduce a package or network operation, remove tests, mock the code under test, weaken an exception assertion, or claim complete security. Never provide secrets, actual vulnerabilities of systems you do not own or confidential architecture. Do not run generated commands blindly. Compare diff to original requirements; execute the existing suite and independent tests. Keep an unseen test chosen before reading generated implementation. Explain why each change works and what still fails if an assumption changes. Complete Exercise B or D without AI and defend it. Do not use AI-generated scores as authoritative risk estimates.

### 12.2 Completion evidence checklist

| Gate | Measurable evidence | Status to record |
|---|---|---|
| G1 conceptual | Explain terms, CIA, STRIDE and all boundary markers with your own example | Not attempted / needs rework / demonstrated |
| G2 model | DFD + asset/actor inventory + ≥5 distinct risk entries with scenario, control, owner, test, residual risk | Same |
| G3 reasoning | Prioritize with transparent scale, assumptions and treatment rationale; challenge at least one assumption | Same |
| G4 implementation | Run driver and automated suite; preserve results and report unsupported environment if blocked | Same |
| G5 negative control | Show intended regression detection, unchanged tests and restored baseline | Same |
| G6 independent work | Exercise B or D without AI; new tests, model update, explanation and diff | Same |
| G7 residual risks | List unverified identity, OS, audit and availability assumptions; do not claim deployment-ready | Same |
| G8 model maintenance | Explain how future importer changes boundaries and tests; identify owner and review trigger | Same |

Suggested lesson-level mastery rule: demonstrate every applicable gate and correct any misconception affecting safety or authority. This is a learning check, not a module-level approval or production release authorization. Record environment, date, fixture identity, commands, results, limitations, independent explanation and reviewer if available. If a prerequisite or tool is unavailable, record blocked rather than passing. Revisit the relevant prerequisite and retest. Return to this model after M17 controls to complete the deeper pass.

## 13. Curriculum connection and next lesson

Previous: [01-untrusted-input-and-injection-risks.md](01-untrusted-input-and-injection-risks.md). This lesson extends individual input controls into a design-level model and test traceability.

Next: [10-trust-boundaries-resource-exhaustion-and-input-size-limits.md](10-trust-boundaries-resource-exhaustion-and-input-size-limits.md). Expand T6 into explicit byte, row, depth, output and processing budgets, preserving the distinction between application checks and stronger runtime isolation. Later lessons implement additional controls: unsafe deserialization (17.02), filesystem security (17.03), subprocess security (17.04), database access (17.09), secrets and configuration (17.05/11), network requests (17.06), scanning and supply chain (17.07/12). Revisit the model as those safeguards are understood. The module project combines these skills in the secure file and command validation lab; do not mistake this smaller threat-modelling exercise for that completed project.
