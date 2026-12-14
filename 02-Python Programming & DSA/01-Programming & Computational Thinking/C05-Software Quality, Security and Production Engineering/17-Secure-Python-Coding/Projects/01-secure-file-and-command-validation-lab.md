# Secure File and Command Validation Lab

**Module 17 integrated practical project — specification and learner implementation guide**

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C05-Software Quality, Security and Production Engineering/` |
| Module | `17-Secure-Python-Coding/` |
| Directory | `Projects/` |
| File | `01-secure-file-and-command-validation-lab.md` |
| Scheduled position | Category 29/69; module 13/18 |
| Python baseline | CPython 3.13 |

This is the capstone specification, not a completed application. You must implement and verify the project independently. The guided specimens are deliberately small and demonstrate individual API contracts, not a complete secure application. All acceptance results below are **expected outcomes** until supported by your own evidence. No learner mastery is assumed.

## 1. Project overview, problem and objectives

Imagine a local operations team that needs to inspect a daily quantity report and run a harmless health check. A naive implementation might allow the user to enter a filesystem path, a shell command or a serialized object. That flexibility gives the caller unnecessary influence over files, processes and sensitive information. Your task is to design a narrow interface where untrusted data never becomes an arbitrary resource selector or executable instruction.

The result is a local, single-user, synthetic report utility. A report is identified only by `daily`, which maps to a fixed `daily.json` inside a privately owned temporary directory. A command action is identified only by `health`, which maps to one fixed benign child process. The utility validates JSON quantity, handles failures safely and produces evidence that rejected requests cannot reach protected operations. A second report operation creates a fixed output file exclusively to practise safe creation. Separate local SQLite and optional offline HTTP exercises extend the same reasoning to database and network boundaries without unnecessarily turning the core into a web service.

### 1.1 Learning outcomes

After completion you should be able to:

- Translate a business requirement into an explicit input contract, resource budget, failure contract and negative test plan.
- Identify protected assets, attack surfaces, entry points, trust boundaries, relevant misuse and residual risks.
- Separate resource identifiers from actual paths, command arguments and query syntax.
- Reject unsupported requests before invoking adapters; validate contents before allowing dependent side effects.
- Implement bounded reads, exact data shape/type/range validation, static symlink rejection, exclusive output creation and cleanup under stated assumptions.
- Execute a fixed child with a fixed interpreter, arguments, environment, working directory and timeout; distinguish a bounded-by-construction trusted child from a general subprocess sandbox.
- Verify literal SQL values, rollback and connection closure; explain fixed-destination HTTP design and its residual risks.
- Prevent synthetic secrets from reaching diagnostic sinks and distinguish authentication from authorization.
- Interpret security scan findings and tool failures; record package provenance and avoid false assurance.
- Produce independently defensible evidence, explain trade-offs, debug an unseen failure and modify the application without AI.

### 1.2 Industry relevance and boundaries

| Domain | Transferable design pattern | What this lab does not establish |
|---|---|---|
| Software/backend engineering | Narrow interfaces, adapter isolation, fail-closed validation | Remote identity or web framework security |
| Data engineering | Bounded ingestion and reject-before-write behavior | Distributed transactions or large-file processing |
| DevOps/SRE | Fixed operational actions, safe diagnostics and failure evidence | Privileged production runbooks or service SLOs |
| ML/MLOps | Approved artifact identifiers, schema checks, provenance review | Safe arbitrary model loading or model quality |
| Generative AI/agent engineering | Treat model tool arguments as untrusted, allowlisted tools | Comprehensive prompt-injection defense or agent sandboxing |
| AI infrastructure | Resource caps, least privilege and repeatable verification | Cluster isolation, GPU admission or production capacity |

### 1.3 Prerequisites and readiness diagnostic

Use M06 exceptions and resource cleanup, M07 JSON, files and CLI, M08 environments and dependencies, M09 test design and systematic debugging, M11 interface preview, M14 pathlib/subprocess/SQLite/HTTP/security utilities, relevant M15 serialization/text concepts and M16 dependency boundaries. Complete all 12 M17 lessons before attempting final acceptance. The M17.12 dependency policy applies even though the category roadmap's recommended sequence did not list it. Reading is not mastery.

| Lesson | Reuse in this project |
|---|---|
| 17.01 untrusted input | Exact allowlists; data and instructions separated |
| 17.08 threat modelling | Threat register, assumptions and control traceability |
| 17.10 resource exhaustion | 128-byte boundary, bounded reads, finite child |
| 17.02 deserialization | JSON only, duplicate keys and exact shape |
| 17.03 paths | Private root, containment, static symlinks, exclusive creation |
| 17.04 subprocess | Fixed executable and argv, safe environment, timeout |
| 17.09 SQL | Parameters, transactions, cleanup |
| 17.05 secrets | Synthetic credential sentinel; established secrets APIs |
| 17.11 config/redaction | Startup validation, public diagnostic fields only |
| 17.06 SSRF | Fixed destination, optional MockTransport exercise |
| 17.07 scanners | Actual results versus blockers; finding triage |
| 17.12 package origins | Reviewed dependencies, hashes, no mixed unapproved indexes |

Before starting, independently write a small function that rejects `True` as an integer, explain why a path prefix is not containment, construct an ordinary parameterized SQLite query, and describe what a mock cannot prove. Create a `tmp_path` test that closes a handle and checks the fixture state. Explain why `assert` is not runtime validation. If unable to complete a task, revise its owning lesson; do not rely on AI to fill the gap. Estimated project time: 8–12 hours excluding remediation and tool acquisition; this is an instructional planning estimate, not a mandated duration.

## 2. Environment, scope and safety contract

### 2.1 Required setup

Use a non-administrative account, local CPython 3.13, a private temporary working directory for fixtures and child execution, Git and pytest. Standard library: `pathlib`, `tempfile`, `json`, `subprocess`, `sys`, `os`, `sqlite3`, `contextlib`, `logging`, `secrets` (optional ephemeral test-marker generation), `unittest.mock`, `argparse`. Bandit and pip-audit belong to a separately approved scanning exercise; HTTPX is optional for the mock network extension. No server, GPU, paid service, cloud account, Docker or real secrets are required.

The project assumes Linux/POSIX for the assessed filesystem/process path; Windows/macOS users can use a supported local Linux environment or document platform-specific adaptations and test them rather than assuming equivalence. A symlink unsupported by the environment is a blocked acceptance item, not proof of safe behavior. No root privileges, broad permissions, arbitrary child commands, shell interpolation, destructive commands, public endpoints, external scanning, malicious serialized objects or deceptive packages. Do not load actual credentials. Do not use a real home directory, sensitive files or production databases even as negative fixtures. Use private temporary directories controlled by the test account; create a sibling synthetic file for containment tests.

Create a workspace dedicated to this project, not inside a production repo. Setup commands (POSIX, run in your newly created lab workspace):

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
```

Install pytest and optional tooling only from a reviewed, approved dependency set using M08/M17.12 procedures. If your approved complete hashed wheelhouse is available, an example install command is `python -m pip install --no-index --find-links=wheelhouse --require-hashes -r requirements.lock`; `requirements.lock` must exist and include all required transitive pins and hashes for the target. Do not invent hashes or bypass the source policy. Do not acquire dependencies automatically from within the application. Record tool versions (`python -m pytest --version`, `python -c "import sqlite3; print(sqlite3.sqlite_version)"`; scanner versions when installed) and the OS, interpreter path, privileges and approved artifact provenance. If setup fails, record BLOCKED and stop the affected workflow.

### 2.2 Scope and trust assumptions

- The root is created by the harness via `TemporaryDirectory` or `tmp_path`; it and its ancestors are trusted, not writable by an adversary. No attacker-controlled concurrent mutation, mounts, hard links or replacement of the trusted interpreter or source code. These assumptions are mandatory for the simple resolve/check/open approach; it is not suitable for hostile shared directories.
- Report bytes, user selectors, input errors and model-generated strings are untrusted. Even a locally stored report is not automatically trustworthy.
- An operator context is supplied by the trusted host application; it is not a user-supplied role or authentication credential. For this lab, the CLI is invoked by the single local operator with a fixed capability set. Test the dispatcher with a reduced capability set separately. Never claim that the application authenticates real people.
- No runtime network access. The optional HTTP exercise must exclusively use a mock transport; no DNS resolution, remote TLS handshake or real requests. Package acquisition and advisory retrieval are separate approved tooling activities, not application execution.
- No arbitrary output filenames, arbitrary SQL identifiers, arbitrary executable names, arbitrary child arguments, arbitrary environment configuration or arbitrary URLs. Untrusted input cannot change resource budgets.
- Single synchronous request per invocation. No multitenancy, concurrency, recursive directory traversal, automatic retry, live fuzzing or persistent operational service. The core lab is not a production security boundary or sandbox.

## 3. Requirements and behavioral contracts

### 3.1 Functional requirements

| ID | Requirement | Expected result |
|---|---|---|
| FR1 | `read daily` | Return the validated integer quantity from `daily.json`. No writes, no child. |
| FR2 | `health` | Run one fixed trusted benign child; return `OK` only on successful exact output. No report reads or writes. |
| FR3 | `publish daily` | Read and validate the report, then create `published.json` exclusively in the same root. Existing file is never overwritten. |
| FR4 | Unsupported operation, report ID, command action or capability | Typed rejection; do not open a file, run a process or create output for rejected selectors. |
| FR5 | Invalid report contents or I/O failure | Typed rejection; no publish, no child; close opened resources. |
| FR6 | Local SQLite exercise | Parameterized literal lookup and write, atomic batch rollback on a constraint failure, close connection. Separate from FR1–FR5. |
| FR7 | Optional offline HTTP exercise | Approved report ID maps to fixed mock request; rejected destinations and redirects never trigger another request. |
| FR8 | Diagnostics | Safe fixed events and reason codes; no raw request, raw report, exception payload or secret. |

The roadmap reserves `health` as the only **command action**. `read` and `publish` are report operations, not shell commands. `publish` is an additional instructional requirement to fulfil the prompt's safe output-file and overwrite-prevention requirements; it does not expand the accepted report IDs or child actions.

### 3.2 Input and output

Public service interface (design signature, implement it yourself): `dispatch(request: object, *, capabilities: frozenset[str], adapters: Adapters) -> Result`. `Adapters` is a learner-defined fixed collection of dependencies; no need for a framework. `Result` may be an immutable dataclass or simple typed record. The request must be a plain `dict` (not an arbitrary custom mapping), with exact field sets. The only supported shapes are:

| Request | Result |
|---|---|
| `{"operation": "read", "report_id": "daily"}` | `{"quantity": 7}` for fixture quantity 7 |
| `{"operation": "publish", "report_id": "daily"}` | `{"published": true}` after exclusive creation |
| `{"operation": "health"}` | `{"status": "OK"}` |

Do not expose `capabilities`, `adapters`, root, filenames, command args or timeouts through input. Validate operation and ID as exact `str` with length bounded (operation max 7, ID max 5) before set or dict membership; reject empty, mixed case, leading/trailing whitespace, non-string, extra/missing fields and unknown values without coercion. Exact allowlists intentionally reject similar spellings rather than normalizing an identifier into a permitted one. A request containing an extra `path` or `command` field fails. Check allowed capability after the complete selector validation, before calling adapters. Use the fixed set `read`, `publish`, `health` for operator, and `read` for a reduced-capability test context. In this private lab capability checks are a testable application policy, not OS authentication.

CLI design: `python -m securelab read daily`, `python -m securelab publish daily`, `python -m securelab health`. No other flags are necessary except `--help`. For reproducibility the CLI harness creates a private workspace and seeds the known synthetic fixture for each standalone invocation; it is deliberately ephemeral. Integration tests use one explicit trusted fixture root to exercise repeated `publish` and check state before cleanup. Do not accept a root via CLI or arbitrary environment. The library adapter is the primary interface for exercising invalid report fixtures; the CLI validates selector arguments independently. Reject all invalid argument shapes before workspace creation (except diagnostic output). CLI errors must not echo unknown tokens. A custom `argparse` error handler or small exact argv parser is acceptable. Output canonical JSON plus one newline to stdout on success; errors return no stdout result and one safe reason code on stderr. Exit status 0 success, 2 invalid input/forbidden, 1 operational or report-processing failure. `--help` returns 0 without workspace creation; do not use a parser error path that prints raw input. These exit codes are local conventions.

### 3.3 Report file and byte contract

The trusted root contains a regular `daily.json`. Only this path is selected by fixed mapping; output slot is `published.json`. Data is UTF-8 without BOM, strictly decoded. At most 128 **bytes**, not characters, read with a bounded read of at most 129 bytes from a regular local file. If a custom stream is substituted, handle short reads until EOF or cap+1; do not assume a single read proves EOF. Reject before JSON parsing if oversized. JSON root must be exactly one object, with exactly one key `quantity`; reject duplicate keys (including escape-equivalent keys), unknown keys, missing keys, nonstandard constants (`NaN`, `Infinity`) and malformed JSON. Quantity must have exact Python type `int`, with 0 <= quantity <= 100. Reject `bool`, floats (even `1.0`), strings and null. The 128-byte cap limits input size but is not a generic parser CPU/depth or allocation guarantee. Do not load pickle, marshal, shelve, object hooks that reconstruct arbitrary objects, or user-selected formats. A duplicate-detection `object_pairs_hook` may create plain dictionaries only; a `parse_constant` handler can reject nonstandard constants. Normalize exceptions to safe reason codes.

Examples (literal fixtures, not exploit payloads): `{"quantity":0}`, `{"quantity":100}`, `{"quantity":7}` accepted; `{"quantity":true}`, `{"quantity":-1}`, `{"quantity":101}`, `{"quantity":"7"}`, `{"quantity":1,"quantity":2}`, `[]`, `{}` rejected. A deterministic exact-size fixture is the ASCII bytes `b'{"quantity":7}'` plus trailing ASCII spaces. Base length 14; 113 spaces produces 127 bytes, 114 produces 128, 115 produces 129. JSON allows trailing whitespace; ensure the boundary test checks length independently. For `publish`, write compact ASCII JSON `{"quantity":7}\n` (15 bytes for 7; at most 17 for 100). Use the validated integer, not the raw original bytes. Do not silently repair malformed inputs.

### 3.4 Error, authorization and state contract

Use a small custom exception `LabError` carrying a fixed code from an enum or equivalent trusted constants. Never embed raw input, full paths, subprocess stderr or exception representations. At the dispatcher boundary translate expected domain errors into safe CLI status as specified; catch unexpected `Exception` at the CLI boundary only, return a generic `INTERNAL_ERROR`, and preserve developer diagnostics in a controlled synthetic debugging environment rather than dumping raw tracebacks. Do not swallow `KeyboardInterrupt` or `SystemExit` as ordinary success.

| Code | Meaning | Required state |
|---|---|---|
| `INVALID_REQUEST` | Selector shape/value/length invalid | No adapter, no workspace on malformed CLI request |
| `FORBIDDEN` | Missing capability | No protected adapter |
| `UNSAFE_PATH` | Root/target validation failed | No content read or output creation |
| `FILE_ERROR` | Missing file, permission or read failure | No output or child; handle closed if opened |
| `TOO_LARGE` | Report exceeds limit | No parser, output or child |
| `INVALID_REPORT` | Decoding, JSON or quantity contract failed | No output or child |
| `OUTPUT_EXISTS` | Exclusive creation refused | Original output unchanged |
| `WRITE_ERROR` | Write or close failed | Remove only the new output owned by this invocation, if safe |
| `CLEANUP_ERROR` | Cleanup after failed write could not be confirmed | Mark workspace unusable, stop, no automatic retry |
| `PROCESS_ERROR` | Spawn, exit status or output contract invalid | No success result, cleanup handled |
| `PROCESS_TIMEOUT` | Child exceeded configured wait | No success result; confirm direct child cleanup or block |
| `INTERNAL_ERROR` | Unexpected failure | No success result; document uncertainty; avoid raw diagnostics |

Precondition: caller supplies trusted adapters/configuration; no user-controlled object methods at the boundary (only plain JSON-like data types). Postcondition on valid read: quantity returned is the integer from the approved file, file unchanged. On valid publish: exactly one newly created fixed file contains canonical data. On valid health: exactly one fixed child ran and produced expected bytes. Rejection invariants: invalid selectors have zero protected adapter invocations; malformed file data may necessarily have been read, but cannot produce later side effects. Diagnostic events are explicitly permitted non-sensitive effects. No claim that a process or write failure leaves zero physical effects; cleanup may fail, and such uncertainty blocks acceptance. Do not report `OUTPUT_EXISTS` as success even if existing bytes match.

### 3.5 Non-functional and resource requirements

| Resource | Lab budget and rationale |
|---|---|
| Report read | 128 input bytes plus one detection byte; no whole-file allocation |
| Publish output | Maximum 17 bytes, at most one exclusive output per workspace |
| Child | One fixed interpreter and literal program, 2-second subprocess timeout, no retries or grandchildren expected |
| Child output | Exact stdout `b'OK\n'` on POSIX and empty stderr; capture only trusted bounded-by-construction code; no general arbitrary-child buffer guarantee |
| Logs | One outcome event per request, plus at most one cleanup-failure event, constant event fields; no input as metric label |
| SQLite extension | At most 3 synthetic rows and one bounded transaction, fixed statements |
| HTTP extension | One mock request, at most 128 accepted response bytes; no redirect following |
| Test fixtures | Small, owned temporary files, no large or malicious workloads |

For regular binary files, reading up to 129 bytes is O(min(n,129)) time/space for the read itself, excluding filesystem latency, decoding and parser object allocations. JSON validation uses constant-size schema after parsing; scanning input is proportional to bytes for ordinary small data, not a universal parser bound. The fixed subprocess incurs startup overhead; a native Python implementation is preferable when no child is needed. A timeout is not an overall hard wall-clock guarantee (process creation and cleanup can take additional time). Memory, throughput and performance are not benchmarked; record actual durations only if measured. No CPU/memory isolation, rate limiting or crash durability claims. Target local execution with ordinary development hardware and no API fees. If the child cannot reliably finish within the stated two seconds in your environment, record a blocker and propose a documented change rather than weakening tests silently.

## 4. Proposed architecture and package design

```text
Untrusted argv / JSON-like request
         |
         v [boundary 1: shape, type, exact selector, capability]
   policy / dispatcher (pure checks; no I/O)
         |
         +---- read/publish ----> files adapter
         |                          | [boundary 2: trusted root, fixed paths]
         |                          v bounded binary read
         |                          | [boundary 3: strict decode + JSON + schema]
         |                          v quantity -> read result OR exclusive output
         |
         +---- health ----------> commands adapter
                                    | [boundary 4: fixed executable, argv, env]
                                    v trusted local child -> checked output
         |
         v [boundary 5: allowed event fields only]
   safe result / typed error / diagnostic sink

Separate extensions: fixed SQL + bound values -> local SQLite
                     approved ID -> MockTransport only -> bounded response
```

Proposed learner-created workspace (not additional entries in the original curriculum tree; do not rename the scheduled files):

```text
secure-file-command-lab/
  pyproject.toml              # declare Python and reviewed test/tool dependencies
  .gitignore                 # .venv, caches, scratch data, unreviewed reports
  securelab/
    __init__.py
    __main__.py              # CLI, trusted temporary workspace lifecycle
    policy.py                # request validation, capability check, dispatch
    contracts.py             # typed errors and results
    files.py                 # private root and safe read/create
    commands.py              # fixed child and result verification
    diagnostics.py           # allowlisted event schema, no raw exception payloads
    sql_exercise.py          # separate local DB exercise
    http_exercise.py         # optional mock-only exercise
  tests/
    test_policy.py
    test_files.py
    test_commands.py
    test_diagnostics.py
    test_sql_exercise.py
    test_cli.py
    test_http_exercise.py    # optional
  README.md                  # implementation usage, not the curriculum Projects/README.md
  threat-model.md
  test-plan.md
  architecture-and-decisions.md
  scan-triage.md
  runbook.md
  completion-evidence.md
```

Dependency direction: CLI owns composition and cleanup; policy owns validation and routes to narrow adapters; contracts have no side effects; file/process adapters know nothing about CLI or logging of user data. Use ordinary injected callables or a simple dataclass; no DI framework, inheritance hierarchy or unnecessary generic plugin mechanism. Inject root and fixed adapter dependencies only from trusted setup. Avoid exposing a generic `run(command)` API. No production config file needed. Prefer explicit validated startup settings; optional synthetic sentinel may be injected by tests into a trusted configuration object. A redaction filter is defense in depth, not the primary control. Do not serialize the whole config or environment. In a real service, credentials require a protected source, rotation and revocation; this lab uses none.

### 4.1 Threat register starting point

Complete and refine this proposed register before coding. Qualitative likelihood assumes the stated private root and local caller; impact applies to the lab and analogous production systems, not a universal score. Own each control and assign a test. Any assumption change requires re-review.

| Threat | Asset / misuse | Likelihood / impact | Proposed control | Evidence / residual risk |
|---|---|---|---|---|
| T1 invalid selector | Files/processes; arbitrary resource name | High / high | Exact fields, types, allowlists and trusted capability check | A17-02; no real authentication |
| T2 static link | Private directory; selected file points outside | Medium / high | Fixed paths, trusted root, lstat/link check, resolved containment, regular-file check | A17-03; TOCTOU, hard links, hostile mounts excluded |
| T3 oversized or malformed data | Memory, correctness | High / medium | 129-byte read, strict UTF-8/JSON and integer schema | A17-01/04; no generic CPU sandbox |
| T4 unsafe execution | Process authority; command or environment influence | Medium / high | Fixed absolute trusted interpreter, literal argv, no shell, minimal env, timeout | A17-05; compromised executable not handled |
| T5 unsafe output | Existing data, partial file | Medium / high | Exclusive create, owned-output cleanup, explicit failure | X17-01; not crash-durable |
| T6 SQL instruction confusion | Database integrity and confidentiality | Medium / high | Parameters, fixed SQL, transactions and connection close | A17-06; not tenant authorization |
| T7 diagnostic disclosure | Synthetic credential and raw data | Medium / high | Allowlisted events, safe exception mapping, tests across sinks | A17-07; external crash reporting not covered |
| T8 misleading scan/dependency evidence | Software integrity | Medium / high | Approved origins, pinned dependencies, separate scanner status and triage | A17-09; scanners incomplete, freshness depends on advisory source |
| T9 unauthorized fetch | Network authority | Not active in core / high in extension | No core network; optional fixed mock destination | X17-03; actual DNS/TLS/egress not exercised |
| T10 cleanup failure | Workspace consistency | Low / medium | Context managers, no retries, stop and record unresolved cleanup | X17-02; power failure cannot be tested by ordinary exceptions |

Security review: mark each threat as mitigated for tested cases, accepted by an authorized reviewer with rationale, blocked, or outside scope with assumptions. Do not mark all risks resolved because the code uses safe APIs. Explain STRIDE where helpful (e.g. tampering with report, information disclosure through diagnostics, elevation of privilege by unauthorized actions, denial of service by oversized data); do not force categories into every row.

## 5. Guided API specimens (not the capstone solution)

Save this complete demonstration as `guided_api_specimens.py` in your private learner workspace. It uses only trusted literals and a temporary directory, no command from input. First predict the output. Then run `python guided_api_specimens.py`. Inspect each line and explain how its API behavior differs from the project boundary contract. Do not copy the demonstration as the final dispatcher: it deliberately omits policy, parsing, production error mapping and security enforcement. POSIX CPython baseline; skip/block rather than run on unsupported platforms. The checks use explicit failures so the demonstration remains meaningful with `-O`.

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
import sqlite3
import subprocess
import sys
import os


def require(condition: bool, message: str) -> None:
    if not condition:
        raise RuntimeError(message)


def main() -> None:
    if os.name != "posix" or sys.version_info[:2] != (3, 13):
        raise RuntimeError("unsupported lab runtime")
    with TemporaryDirectory(prefix="secure-lab-specimens-") as directory:
        root = Path(directory).resolve(strict=True)
        output = root / "published.json"
        with output.open("xb") as handle:
            handle.write(b'{"quantity":7}\n')
        try:
            with output.open("xb"):
                raise RuntimeError("exclusive create unexpectedly succeeded")
        except FileExistsError:
            pass
        with output.open("rb") as handle:
            require(handle.read(129) == b'{"quantity":7}\n', "changed output")
        print("exclusive creation: OK")

        interpreter = Path(sys.executable).resolve(strict=True)
        child = subprocess.run(
            [str(interpreter), "-I", "-S", "-c", "print('OK')"],
            shell=False,
            cwd=root,
            env={},
            stdin=subprocess.DEVNULL,
            capture_output=True,
            timeout=2,
            check=True,
        )
        require(child.stdout == b"OK\n" and child.stderr == b"", "child output")
        print("fixed child: OK")

        label = "O'Brien"
        db_path = root / "lab.sqlite3"
        with closing(sqlite3.connect(db_path, autocommit=False)) as conn:
            with conn:
                conn.execute("CREATE TABLE records (id INTEGER PRIMARY KEY, label TEXT NOT NULL)")
                conn.execute("INSERT INTO records VALUES (?, ?)", (1, label))
            try:
                with conn:
                    conn.execute("INSERT INTO records VALUES (?, ?)", (2, "temporary"))
                    conn.execute("INSERT INTO records VALUES (?, ?)", (1, "duplicate"))
            except sqlite3.IntegrityError:
                pass
            else:
                raise RuntimeError("constraint failure not observed")
        with closing(sqlite3.connect(db_path, autocommit=False)) as conn:
            rows = conn.execute("SELECT id, label FROM records WHERE label = ?", (label,)).fetchall()
            count = conn.execute("SELECT COUNT(*) FROM records").fetchone()
            require(rows == [(1, "O'Brien")] and count == (1,), "DB invariant failed")
        print("bound value and rollback: OK")
    require(not root.exists(), "workspace not removed")
    print("workspace cleanup: OK")


if __name__ == "__main__":
    main()
```

Expected output (not an assertion about your run):

```text
exclusive creation: OK
fixed child: OK
bound value and rollback: OK
workspace cleanup: OK
```

Walkthrough: `xb` creates a binary file exclusively and raises if the file already exists; it does not promise atomic visibility of complete content or durability. `read(129)` limits bytes read from the trusted regular file. The child executable is resolved from the trusted interpreter, not a request; `-I` isolates Python from user-site/environment settings and `-S` disables automatic site import. Neither is a sandbox. `env={}` removes inherited environment on this POSIX lab path; `cwd` is fixed to the private workspace, `stdin` is closed to input, and `shell=False` avoids shell interpretation. `capture_output` buffers output; it is safe here only under the fixed trusted child's tiny output assumption. `timeout` causes `run` to kill/wait for the direct child after a timeout, but not guarantee a hard total deadline or terminate arbitrary descendant trees. `check=True` reports nonzero return; the output comparison checks the exact contract. The database code uses `autocommit=False` (Python 3.12+) and transaction contexts for commit/rollback; `closing` is separate because the connection context does not close the connection. The fresh connection verifies persistent state rather than only the failing connection's uncommitted view. No SQL value is interpolated. Finally, the temporary directory context cleans up owned synthetic resources; failure must be surfaced, not silently ignored.

### 5.1 Guided test design specimen

Save as `test_guided_api_specimens.py` and run independently. It establishes fixture boundaries and a known oracle, not the implementation of the capstone. You must write the security tests for your own policy and adapters.

```python
import json
import pytest


@pytest.mark.parametrize("size", [127, 128, 129])
def test_size_fixture(size):
    base = b'{"quantity":7}'
    payload = base + b" " * (size - len(base))
    assert len(payload) == size
    assert json.loads(payload.decode("utf-8")) == {"quantity": 7}


def test_exclusive_creation_keeps_original(tmp_path):
    destination = tmp_path / "published.json"
    destination.write_bytes(b"original")
    with pytest.raises(FileExistsError):
        with destination.open("xb"):
            pass
    assert destination.read_bytes() == b"original"
```

The 129-byte fixture is valid JSON; rejection is a resource policy, not a JSON syntax problem. `pytest.raises` encloses only the operation that should fail. The oracle is independently fixed. The fixture does not prove your application calls `open` in exclusive mode: the next milestone must test the actual adapter. Run `python -m pytest --collect-only -q test_guided_api_specimens.py`, then `python -m pytest -q test_guided_api_specimens.py`. Expected four collected and four passing on the stated environment. No assertion in this test is a replacement for explicit runtime input validation.

## 6. Implementation milestones — progressively independent

### Milestone 0 — design first

1. Create a private branch/workspace and record environment, assumptions and allowed activities. Do not create real secrets. Record the project scope and decide how dependencies will be approved.
2. Before code, draw your own data-flow diagram, enumerate assets and revise the threat register. Identify whether each rejected input must prevent the first sink or a later sink. Write the A17 and X17 acceptance matrix in your own test plan.
3. Decide the error representation and interface, note why the caller cannot provide an executable/root/capabilities. Write an architecture decision record for fixed identifiers versus arbitrary paths.
4. Execute the guided specimens, compare actual output, then close them. Commit requirements and tests first. If the examples fail, debug with synthetic values and do not continue to an unsafe workaround.

Deliverable: architecture diagram, threat register, input contract, expected test outcomes and actual specimen command logs. Review before moving to implementation.

### Milestone 1 — pure policy and testable boundaries (guided tasks)

- Implement `contracts.py` and `policy.py` without file/process imports at first. Validate plain dictionary and exact keys, exact string types/length, exact selector combinations, then capability. Dispatch via a fixed internal mapping or explicit branch; never use dynamic `getattr` or `eval` on untrusted strings. Separate policy from I/O using injected callables with an explicit narrow interface.
- Write table-driven tests for accepted selectors, unknown operation, wrong ID, missing/extra fields, unhashable non-string, incorrect case/whitespace, incorrect capability. Use a spy or a function that raises if invoked to prove protected adapters are not invoked. Test expected errors and state, not just return truthiness.
- Add one allowed positive dispatch case per adapter; verify exact invocation and returned value. A mocked dispatch test establishes routing but not real resource behavior. Test the actual adapters next.
- Implement CLI argument validation before workspace creation. Test correct argc, unsupported args and help. Do not echo arguments or automatically coerce strings into paths.

Checkpoint: explain why `{'operation': 'health', 'report_id': 'daily'}` must fail and why `capabilities` is not an untrusted request field. Record red/green tests with unchanged expected assertions.

### Milestone 2 — bounded report reader (guided design, independent code)

Implement `files.py` using the trusted root supplied at startup. Verify it exists, is a directory and is not an untrusted/symlink root under your stated setup. Construct fixed target from `root / 'daily.json'`; reject a static symbolic link before following it, resolve strictly and require containment with `relative_to` (handle `ValueError`). A simple string prefix check is wrong. Check regular file type before opening to avoid a directory, pipe or device; in this private fixture, paths do not change concurrently. Reject missing or wrong resource types with fixed codes. Do not read sibling files or create missing input. Open with `with`, read at most 129 bytes; reject oversized before decode/parser. For a normal blocking regular file a bounded read suffices, but for a generic stream use a bounded loop with early EOF handling. Use strict decoding, plain JSON parser with duplicate and constant rejection, then exact object/type/range validation. Ensure validation is explicit under optimization mode.

Write tests with real temporary files: valid zero and 100, malformed JSON, duplicate keys, wrong type including booleans, 127/128/129-byte fixtures, wrong target type, missing file, sibling synthetic symlink, no raw bytes in exceptions. Spy on parser for oversize; spy on output creation for invalid content. Record bytes or digests before/after. Do not create FIFO/device test fixtures: model these by checking wrong types with controlled fakes and document scope. No real sensitive file is needed for a containment test.

Checkpoint: a reviewer changes a fixture while keeping its ID `daily`; your code must reject bad contents even if the ID was validated. Explain why static symlink checks and containment do not eliminate TOCTOU races, and how a production design could use stronger descriptor-relative, no-follow APIs under platform-specific review.

### Milestone 3 — exclusive output and recovery (independent)

Only publish after complete report validation. Output path fixed to `published.json`; no user filename. Reject a static symlink, directory or existing path (exclusive open is the final overwrite safeguard; precheck alone is insufficient). Create using binary exclusive mode `xb`, track whether creation actually succeeded, write canonical output, close and verify return result. Do not delete or replace existing files. If writing or closing fails, remove only the file created by this invocation, under the trusted-root/no-concurrent-mutation assumption. If cleanup fails, surface `CLEANUP_ERROR`, mark fixture unsafe, no retry. On a close error, do not assume the write succeeded. Treat missing source, denied capability and malformed contents as failures before output creation. Preserve input bytes.

Independent task: simulate a write failure after partial content with a small injected writer or controlled test wrapper, verify new partial output removed; simulate cleanup failure without modifying real permissions globally; verify status and no second attempt. Test that an existing output remains byte-for-byte unchanged, even when content matches. Do not claim crash atomicity or durability; an exclusive creation can expose partial bytes to another reader, and crash recovery is deferred to M18. The lab assumes no concurrent readers/writers.

### Milestone 4 — fixed subprocess adapter (independent)

Implement `commands.py` to expose only `health`, with fixed absolute trusted interpreter resolved during startup, literal argv as in the specimen, shell disabled, fixed workspace, stdin `DEVNULL`, empty environment on supported POSIX, 2-second timeout, capture bytes, and check return code and exact output. If startup interpreter cannot be resolved to an approved regular executable, fail closed before processing. Do not allow callers to change code, command, flags, environment, cwd or timeout. Use `subprocess.run` only for this fixed trusted child; explain why arbitrary stdout buffering would be unsafe. A native health check is preferable generally, but this controlled child teaches the boundary. Catch expected `TimeoutExpired`, `CalledProcessError`, `OSError` and normalize to fixed codes. Never log the exception object because it may contain command or output. Check the actual child return contract; no fallback or retry.

Test with a spy for exact argv, shell, env, cwd, stdin, timeout and output policy. Use a real benign child for positive integration. Simulate timeout, nonzero exit, start error and unexpected output with a fake runner; never substitute arbitrary malicious commands. The real positive execution and simulated failures are separate evidence. Optionally test actual timeout with a trusted fixed sleep-only local child in a separate test harness (not an accepted action) if the environment permits, with a short explicit budget and direct-child cleanup; otherwise mark real timeout unverified. No child process trees or live external targets.

Checkpoint: write a paragraph explaining the difference between shell injection and argument injection. Why would a valid-looking string still be unsafe if passed into a tool that interprets options? Why is `shell=False` necessary for this design but insufficient by itself?

### Milestone 5 — safe diagnostics and configuration (independent)

Define approved event names `operation_ok`, `operation_rejected`, `operation_failed`, `cleanup_failed`; fields: event name, safe operation label (`read`, `publish`, `health` or `unknown`), fixed code where applicable. No raw request, raw report, path, environment, command output, SQLite parameters, token, exception object or traceback. Do not interpolate untrusted strings in logs or use full config `repr`. Use fixed literals or sanitized public enums and an allowlisted projection; an optional filter may reject unrecognized fields, but it is not a complete confidentiality guarantee. Separate stdout result, stderr safe error and logging sink. Avoid duplicate event amplification. An application log failure is an operational limitation: never claim evidence was written when it was not; do not retry automatically. Include safe diagnostics for expected and unexpected failures.

Test using a fixed synthetic sentinel such as `LAB_ONLY_SENTINEL_42`, inserted in test config or rejected input and simulated exceptions. Verify absence from captured `caplog`, stdout/stderr and a real temporary file log handler; verify approved event presence so that disabling logging cannot pass the test. For CLI failure tests capture actual subprocess stdout/stderr (run trusted local test module only). Test with a sentinel containing newline/punctuation to ensure it does not forge a second log entry. Use safe assertion messages that do not reproduce secret values. Do not use real secrets; if a real credential is ever exposed, stop, notify its owner and follow rotation/revocation procedures, not just log deletion.

### Milestone 6 — SQLite and optional HTTP boundary exercises

**Required SQLite exercise:** create a new synthetic DB inside `tmp_path`; implement fixed schema and fixed parameterized insert/lookup as in the API specimen, but write your own functions. Use plain validated `str` labels (1–40 code points), exact positive integer IDs in a small range and at most three rows. Treat an apostrophe as legitimate data: `O'Brien` must round-trip without being stripped or interpolated. No dynamic table or column inputs. If you need sorting, use an internal fixed allowlist, not parameters for identifiers. Use `autocommit=False` and connection context for commit/rollback; close using `closing` or finally. Force a duplicate primary key within a two-insert transaction, confirm the original row and count via a new connection. Test rejected input before connection invocation, closure on both success/failure and no partial batch. Database path is trusted and fixed, not user input. Use a private temporary DB; OS file permissions and application-level authorization are separate from binding. No external database.

**Optional HTTP exercise:** if reviewed HTTPX is available, create `MockTransport` with a handler that records each request. Map only `daily` to a literal reserved example origin/path inside the mock (`https://reports.example.invalid/daily`); no real network. Configure `follow_redirects=False`, `trust_env=False`, explicit timeouts and TLS verification for the intended design; in the mock these settings do not perform TLS or real timeouts. Reject any unknown ID before transport, require 200 status, reject redirects without following, reject unsupported content encoding and cap accepted response bytes (128; account for streamed chunks and missing Content-Length). Always close response/client. If HTTPX unavailable, record optional extension not run and independently draw the policy/test design; never substitute a real network request. Explain DNS rebinding, destination changes, proxy/TLS and egress controls conceptually. A mock verifies request policy, not actual network enforcement. No cloud metadata, internal services or public endpoints.

### Milestone 7 — security verification, dependency review and evidence

Review source with M17.07/M17.12 knowledge. Record direct and transitive packages, version, approved origin, integrity/provenance evidence and tool versions. Standard-library-only core does not remove test-tool dependency risk. No deceptive packages, extra unapproved index, arbitrary sdist build or untrusted wheel. Re-run tests after any reviewed upgrade. If scanner tools are approved and available, from the owned workspace:

```bash
bandit --version
bandit -r securelab -f json -o bandit-report.json
python -m pip_audit --version
python -m pip_audit --strict -f json -o pip-audit-report.json
```

Check options against installed pinned versions and record commands, exit codes, report scope, errors, skips and advisory retrieval date. The audit targets the approved environment; run it separately only when external advisory access and dependency operations are authorized. Do not install missing tools from unapproved sources, scan unowned code or suppress findings to pass. If tool acquisition/advisory access fails, record BLOCKED in `scan-triage.md`; do not manufacture a clean result. Bandit flags source patterns; pip-audit identifies known dependency advisories, neither proves code safety, package provenance or absence of malicious code. For each finding record affected component, applicability, severity/confidence where available, correction or authorized time-limited exception, owner, expiry and re-verification. A source scan parse failure, skipped package or tool error is incomplete evidence, even with zero findings. A17-09 requires scan status or an explicit blocker; recording the blocker satisfies reporting only, not actual scanning or release approval.

Local quality checks: compile owned source, collect tests, run focused tests then whole suite; optionally use approved ruff/type checker configured through M08. Document actual command status, no artificially green gate. A simple CI proposal may run the same commands in a clean approved environment and fail on nonzero status, not ignore failures. Hosted CI is not required for this local lab; do not claim it executed. Use small commits, review diffs, verify no real tokens or sensitive files in Git and do not commit private data. Scanner reports may contain paths or code snippets; inspect and sanitize before sharing while retaining originals privately when safe.

## 7. Test architecture, oracles and acceptance

### 7.1 Tests by boundary

Use unit tests for policy, schema validation and error mapping; integration tests for actual temporary filesystem, real trusted child, SQLite transactions and diagnostic handlers; CLI tests for wiring, exit status and stream separation. Use doubles only for controlled failure paths or to observe non-invocation. Test the real protected adapter in positive cases; don't mock the behavior being evaluated. Use `tmp_path` per case, independent test inputs and `monkeypatch` only for scoped state changes. Avoid global environment changes, use process-specific `env` and local dependency injection. Each test follows Arrange–Act–Assert and checks an independent oracle, not the implementation's own computed expected value. Check exact exception code (and type when relevant), and no side effect or unchanged bytes. Test counts must come from actual collection, not a target number; no minimum count substitutes for acceptance coverage.

| Test group | Inputs / injected conditions | Expected observation |
|---|---|---|
| P01 | valid `read`, `publish`, `health` | one exact correct adapter call; correct result |
| P02 | unsupported ID, operation, wrong types, extra fields, absent fields, invalid lengths | `INVALID_REQUEST`; zero protected calls |
| P03 | valid `health`/`publish` with read-only capabilities | `FORBIDDEN`; zero protected calls |
| F01 | 0, 7, 100 in real regular file | exact quantities; input unchanged |
| F02 | -1, 101, true, float, string, null, missing, extra, duplicates, invalid UTF-8, malformed, nonstandard constant | `INVALID_REPORT`; no output |
| F03 | 127, 128, 129 bytes syntactically valid | accept first two; reject last before parser |
| F04 | missing, directory target, static sibling symlink | safe error; no output; sibling unchanged; unsupported symlink blocked |
| F05 | valid publish followed by repeated publish | first output exact canonical bytes; second `OUTPUT_EXISTS`; no overwrite |
| F06 | existing output, static output link | safe rejection; existing/sibling content unchanged |
| F07 | simulated read/write/close/cleanup failures | typed error, handle closure and owned-state cleanup or explicit blocker |
| C01 | real approved fixed child | exact output, zero stderr, success |
| C02 | fake runner records kwargs | exact fixed path/argv/env/cwd/timeout/check/stdin/capture; no user data in argv |
| C03 | simulated timeout, nonzero, OS error, unexpected output | safe typed error, no retries, no success; don't assert real timeout from fake |
| D01 | normal, rejected, expected failure, unexpected failure | approved outcome event present, no sentinel or raw input in all reviewed sinks |
| D02 | multiline synthetic input | no forged event, no raw input in output or error |
| S01 | apostrophe label, invalid ID/label | exact literal match; invalid rejects before DB |
| S02 | duplicate key after first write in transaction | entire batch rolled back; new connection confirms original state |
| S03 | success/failure connection handles | explicitly closed, no unintended files |
| CLI01 | valid and invalid argv, help, operational failure | 0/2/1 statuses per contract; stdout/stderr separation; no workspace for bad args |
| H01 optional | allowed mock ID, unknown ID, redirect, oversized/midstream failure | exact request count, no extra network call, close resources |
| SC01 | scan results/errors/skips or acquisition blocker | honest scope, triage and evidence status |

For actual path tests use a parent temporary directory containing `root` and a sibling `outside.json` with harmless bytes. Ensure no real outside resource. To verify no unauthorized open, use controlled spy at the actual content-read boundary in addition to unchanged sibling bytes (a read might not change a file). Static link rejection and no content read do not establish race safety. For cleanup tests record the original directory inventory, byte digests, file-handle closure and final inventory. Never assert a mock call alone proves a physical cleanup happened.

### 7.2 Original roadmap acceptance IDs (preserved)

Mark each as NOT RUN, PASS (actual evidence), NEEDS REWORK, BLOCKED, or N/A only when an explicitly optional extension is out of scope. No critical core item can be waived by a numeric score. A17-09 can record tool blocker but scanner execution remains blocked. Reviewer independently signs off before module completion.

| ID | Acceptance requirement and expected proof | Minimum test groups / artifact |
|---|---|---|
| A17-01 | Valid synthetic `daily` report returns correct quantity; zero, 7 and 100 retained | F01, P01, actual read |
| A17-02 | Unknown ID/action and unauthorized request rejected before protected sink; spy proves no process | P02, P03, CLI01, no workspace for malformed CLI |
| A17-03 | Outside symlink rejected in private fixture; outside bytes unchanged and content reader not reached | F04, evidence of supported symlinks |
| A17-04 | 128-byte valid fixture accepted, 129 rejected before parser; 127 accepted | F03, parser spy and exact-size independent fixture |
| A17-05 | Only fixed local process; fixed policy verified; actual positive plus simulated failure results | C01–C03 |
| A17-06 | Parameterized apostrophe literal round-trip; transaction rollback; connection closure | S01–S03, fresh connection state |
| A17-07 | Synthetic sentinel absent from reviewed logs and streams; approved events present | D01–D02, CLI01, real file sink |
| A17-08 | Threat register maps controls to tests, assumptions, ownership and residual risk | revised diagram, T1–T10, test plan, independent defence |
| A17-09 | Actual scanner reports and triage if run, or explicit execution blocker; no fabricated results | SC01, `scan-triage.md`, dependency review |

Additional prompt-derived acceptance criteria (author-designed, not replacements):

| ID | Acceptance requirement | Proof |
|---|---|---|
| X17-01 | Fixed output exclusively created, existing data preserved, malformed input cannot publish | F02/F05/F06, canonical byte comparison |
| X17-02 | Safe cleanup/recovery after write failure; unresolved cleanup blocked; no retry | F07, workspace state and injected failure evidence |
| X17-03 | Optional HTTP exercise or explicit not-run rationale; fixed destination and response policy explained | H01 or documented optional scope, SSRF defence explanation |
| X17-04 | Explicit validation remains in `python -O`; independent regression catches defect | run a targeted runtime invocation under `-O`, red/green proof |
| X17-05 | Reproducible setup, approved dependency sources and safe operational documentation | evidence packet, reviewed runbook, independent defence |

### 7.3 Execution plan and regression verification

From the learner project root, after implementing the package:

```bash
python -m compileall -q securelab
python -m pytest --collect-only -q
python -m pytest -q tests/test_policy.py
python -m pytest -q
```

Check command exit status and actual collected names; pytest no-tests-collected is not a pass. Run a focused invalid-request demonstration via the public CLI under `python -O -m securelab read unknown`; expected exit 2, no raw argument echoed, no success output. Do not rely on a shell `|| true` fallback. Record both failed and successful command evidence. For the controlled regression choose a disposable copy of the project and change only a harmless validation rule (for example, incorrectly reject exactly 128 bytes). Run the corresponding existing test and verify it fails for the expected behavior, not import/fixture failure. Restore the source and rerun full suite. Capture source/test hashes or Git diff before/after; do not weaken tests. Never use a deliberately weakened implementation outside the isolated lab or exercise it on real resources.

Debugging procedure: reproduce with smallest fixture, state expected and observed, locate first violated contract, inspect sanitized stack/local values in `pdb` or debugger, change one assumption or line, rerun targeted case and full suite. Use `python -m pytest -q -x` for a first failing test; inspect traceback in synthetic-only environment. If tests fail because of incorrect setup or dependency, classify separately from a security defect. Document exact reproduction and why fix is correct. Save independent test results with no raw secrets. A passing suite is evidence for exercised inputs, not security certification.

## 8. Failure handling, troubleshooting and operational runbook

| Symptom | Investigate | Corrective approach / verification |
|---|---|---|
| Valid zero rejected | truthiness versus exact type/range | test zero independently, explicit range check |
| `True` accepted | bool subclass of int | exact type policy; regression for true/false |
| Exact byte limit rejected | comparison or fixture byte count | calculate payload bytes; 127/128/129 oracle |
| Unknown selector reaches adapter | validation order or permissive default | pure policy first; spy verifies zero calls |
| Static link accepted | check after resolve or lexical comparison | check link before resolve; private sibling fixture; document TOCTOU |
| Existing output changed | ordinary write or precheck race | exclusive mode, original digest and unchanged content |
| Cleanup error swallowed | broad catch or incorrect ownership | track creation, explicit failure code, stop, inspect private fixture |
| Health works only with inherited env | hidden dependency or executable selection | fixed trusted interpreter, explicit env and supported platform |
| Child timeout fake passes but actual slow | fake doesn't exercise runtime | record simulation scope; run only approved bounded child test if needed |
| SQL lookup fails for apostrophe | manual quoting/string formatting | bind values and test exact match |
| Rollback test passes but data persisted | same connection oracle or commit boundary | fresh connection; independent count and row assertions |
| Logs empty and sentinel test passes | capture disabled or wrong handler | assert approved event exists; test actual handler |
| Scanner missing/parse error | tool availability, config or scope | record blocked; never report clean |

Runbook to implement: (1) confirm isolated workspace, supported runtime, reviewed dependencies, non-admin account and no external network in app; (2) activate environment and run tests; (3) execute valid CLI operations with synthetic data only; (4) inspect safe status and private output inventory; (5) on invalid input fix the caller or fixture, not validation; on operational error stop and inspect safe logs; on output collision preserve existing file, never automatically delete; on cleanup failure mark workspace quarantined, review ownership before cleaning; (6) verify no child still running where applicable and close DB/file/handlers; (7) leave the temporary workspace lifecycle to its owner, remove only the known synthetic root, record unresolved cleanup as blocked; (8) review diffs and evidence before considering a repeat run. Never use recursive deletion on a user-supplied path. Repeated `read` and `health` have no intended durable output, but repeated diagnostics are effects. `publish` is intentionally not retry-success/idempotent in its response; a second call rejects. No automatic retries, distributed idempotency, graceful shutdown guarantee or crash recovery in this project; M18 owns those. Context cleanup does not guarantee behavior under abrupt process termination or power loss. Document limitations in runbook and README.

## 9. Deliverables, independent defence and completion evidence

### 9.1 Submission checklist

- Learner implementation and tests in a private reviewed repository; exact original scheduled project brief remains unchanged. All test fixtures synthetic. Optional HTTP code only if chosen. No completed learner solution is supplied here.
- Project implementation README with supported platform, setup, dependency approvals, command examples, contracts, limitations and evidence links. The curriculum `Projects/README.md` is a separately scheduled file, not generated as part of this specification.
- Revised threat model and data-flow diagram, architecture decision record for fixed selectors and exclusive create, security checklist, test plan and traceability matrix, scanner triage with actual status, operational runbook, completion evidence and independent defence notes. Apply approved templates if available; if not, keep fields below and mark template compliance unverified rather than inventing an approved template.
- Record Git commit/diff, Python/OS/SQLite/pytest/tool versions, dependency origins and hashes, commands and exit codes, actual collection counts, failure and restored results, fixture sizes/digests, scope of real versus mock tests, rejected request/no-effect proof, cleanup status, remaining risks, reviewer and date. Save sanitized excerpts. Record where raw evidence is held privately and how it was verified; don't claim a digest is a signature.

### 9.2 Evidence record (fill for every ID)

| Field | Learner entry |
|---|---|
| Acceptance ID, requirement | |
| Test node ID or document location | |
| Fixture and independent oracle | |
| Command / runtime / date | |
| Expected and actual result | |
| Exit status, collected/passed/failed/skipped | |
| Real or simulated; checked effects | |
| Source/test version or digest | |
| Residual risk and corrective action | |
| Disposition / reviewer | |

### 9.3 Independent assessment (no solution supplied)

Complete without AI during the first attempt. The reviewer supplies unseen benign synthetic test inputs (an unknown ID, malformed JSON, a sentinel not used in existing tests, and an existing-output case). For each, explain what should happen before running it, write the test independently, run, inspect failure if any and correct without weakening the oracle. Then choose a changed requirement: adjust quantity maximum to 75 while keeping the file byte limit and fixed operation/ID policies unchanged. Update contract and tests first (74/75/76, wrong type, no output on failure); implement change, prove existing relevant protections still hold, then revert or document reviewed policy revision. Do not quietly modify original curriculum. Reviewer supplies an additional unknown case, not a disclosed list of exact payloads.

Answer verbally or in writing, with concrete code references:

1. What assets need protection and who controls each input? Draw all trust boundaries and identify the first protected sink for each operation.
2. Why is an approved ID insufficient for trusting file contents? Why do type, length, format and semantic validation differ?
3. Why does `bool` require special handling in Python? Why is explicit rejection needed under optimization?
4. Explain 128 vs 129 bytes, parser budget and the distinction between bytes and characters.
5. Explain static symlink rejection, containment, hard-link/TOCTOU residual risk and the trusted directory assumption.
6. Why is exclusive creation needed even after an existence check? What happens after a partial write or cleanup failure?
7. Why is `shell=False` insufficient for arbitrary executables or arguments? What does the fixed child policy establish and not establish?
8. Explain timeout vs deadline and output limits; which failure paths were simulated?
9. Show bound SQL values and fresh-connection rollback evidence. Why does parameterization not grant authorization?
10. Explain why secrets should be omitted at source rather than only regex-redacted. How did you verify every exercised sink and avoid a vacuous test?
11. Explain SSRF even if HTTP extension not implemented. What would a real production destination policy still need?
12. Explain source versus dependency scanning, scan completeness, package origin versus hash, and why clean reports are insufficient.
13. Identify the most important residual risk and a concrete mitigation if root assumptions change.
14. Defend why each test level was selected; show a red/green defect and explain how you preserved test integrity.

AI-assisted workflow: after independent attempt, you may ask AI for a review or explanation of synthetic code. Never submit credentials or real data. Treat AI-generated code/tests/tool arguments as untrusted; review every diff, verify documentation, check test collection and oracles. Reject suggestions to bypass validation, use arbitrary shell strings, delete tests, suppress findings, mock the unit under test or install unapproved packages. Record prompt purpose, changes accepted/rejected and independent proof. Demonstrate at least one debugging and changed-requirement exercise with AI off. Do not claim that reviewing generated code replaces independent implementation.

### 9.4 Mastery and acceptance gate

Core gate: all required A17-01–08 and X17-01/02/04/05 verified by learner with actual evidence; A17-09 scanner status or explicit blocker documented; actual required scanner verification remains unresolved if blocked, and cannot be marked passed as a scanner result. X17-03 optional exercise or explicit reason and independent SSRF design explanation. All safety violations, unresolved cleanup, missing critical tests or unknown assumptions require remediation or BLOCKED status. No scoring average can compensate for a critical authorization or overwrite failure. A learner who can run the tests but cannot explain the policy and modify/debug independently has not demonstrated mastery. Reviewer examines requirements, source diff, threat register, test integrity, commands and actual results. Record formal disposition only after review; existing shared standards and module completion gate take precedence when available. This specification is a learning design, not an approved production release.

### 9.5 Curriculum transfer and next work

Apply these patterns to `02-log-investigation-and-reliability-cli` (safe log input and diagnostic fields), `06-reusable-python-validation-library` (pure contracts and negative tests), `07-concurrent-api-data-collector` (fixed destination and bounded requests; concurrency later), and `09-plugin-based-task-execution-engine` (explicit trusted registry and independent verification; plugins are executable code). M18 adds validated operational configuration, safe replacement, idempotency, bounded retries and recovery; M20 adds test effectiveness, matrices, property testing and CI quality gates. Do not expand this capstone into those curricula. Next scheduled curriculum file is `Projects/README.md`; await its design separately. Use the original module topic filenames and stage templates from the roadmap as navigation, not an invented new tree.
