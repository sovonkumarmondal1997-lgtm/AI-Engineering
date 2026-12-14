# READMEs, Runbooks, and Release Basics

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC04-Performance-Dependencies-and-Release-Operations  
**File:** 08-readmes-runbooks-and-release-basics.md  
**Baseline:** CPython 3.13; foundation to intermediate

## 1. Purpose and learning outcomes

A Python program is not operationally usable merely because its author can run it. A second engineer must be able to identify the correct release, reproduce its environment, validate configuration, recognize successful execution, stop safely, diagnose a failure and recover without inventing procedures. Operational documentation is the interface between an implementation and the people responsible for operating it. A release is a specific set of software artifacts, dependency selections, compatible runtime and configuration expectations, together with approval and verification evidence. A version label alone is insufficient.

This lesson connects the earlier Module 18 lessons into an operational workflow. It is about maintaining and operating a small existing Python application, not building a deployment platform. By the end you should independently be able to:

- Write an actionable development README, user guide, operational runbook, release notes and release checklist, distinguishing their audiences and responsibilities.
- Define a startup, dry-run, completion, interruption and recovery contract with observable outcomes and explicit stop conditions.
- Identify the artifact, runtime, dependency lock and configuration schema used by a release; verify its integrity and behavior separately.
- Perform a clean local rehearsal, reject a faulty candidate and demonstrate safe recovery using preserved approved artifacts and unchanged input.
- Translate an exit status into an evidence-based diagnostic path rather than blindly rerunning a failed job.
- Document limitations, ownership, escalation, maintenance triggers and verification evidence without exposing sensitive information.
- Ask another person to reproduce the procedure from documentation alone, then improve the documentation from their observations.

The later project integrates transactional deduplication and derived report publication; this lesson's deliberately small report generator isolates the documentation and release-management problem. Full incident command, CI/CD deployment automation, package publication, distributed rollback, service orchestration, and enterprise change governance belong to later disciplines and Module 22.

## 2. Prerequisites and study method

Use Module 08's Git, README, environment and dependency-lock knowledge; Module 09's regression tests; Module 17's safe dependency and secret-handling controls; Module 18 Files 01/03/12 for validated startup and exit codes, 02/10 for logs and metrics, 04/05 for idempotency and safe writes, 09/11 for bounded retries and shutdown, and 06/07 for measurement and controlled upgrades. No cloud account, real service, network request or production data is needed. You should be able to run `python --version`, explain what a virtual environment isolates, read a JSON object, use a shell's working directory, and interpret a pytest failure.

Readiness check (answer before coding):

1. If a program returns exit 1 after publishing a report, does that prove the report is absent? No: a later failure may occur after publication. Inspect the state.
2. If an artifact's checksum matches, does it prove the program produces correct totals? No: it verifies bytes against an expected digest, not business correctness.
3. If a database transaction committed but output export failed, should you delete the database to start over? No: reconcile durable committed state, preserve it, and regenerate the derived output.
4. Can a shutdown handler guarantee cleanup after forced termination? No.
5. Is a dependency version pin enough to establish that a dependency is trustworthy? No.

If any answer is unclear, revisit the owning lesson before continuing. First study document boundaries and operational contracts; then create the temporary lab exactly as directed; execute the README and runbook; review the evidence; complete the independent exercises; finally defend the recovery decision without assistance. Do not treat copying commands as mastery.

## 3. Operational documentation from first principles

### 3.1 Audiences and boundaries

Documentation is a versioned description of a system's intended use and operation. Its value is measured by whether the intended reader can reach a correct and safe outcome, not by its length. A procedure is a sequence of actions with prerequisites, expected observations and decision points. A contract defines what must be true before and after an operation. An operator is a person authorized to run or recover a workload. Ownership means a named role accountable for maintaining the procedure and responding when its assumptions fail.

| Document | Reader and primary question | Required contents | Not its job |
|---|---|---|---|
| Development README | Contributor: how do I set up and verify this repository? | Purpose, supported runtime, environment, dependency source, build/test commands, sample run, links, maintainers | Full architecture history or every incident response |
| User guide | User: how do I invoke it and interpret results? | Inputs, examples, options, output schema, status codes, limitations, safe use | Internal release credentials or approval procedures |
| Operational runbook | Authorized operator: what do I do for a known operation or symptom? | Preconditions, access, exact steps, checks, branch decisions, recovery, escalation, ownership | Unbounded exploration or speculative fixes |
| Release checklist | Release owner/reviewer: is this specific candidate eligible? | Artifact identity, compatibility gates, tests, risk assessment, rollback rehearsal, approval and evidence | A substitute for the actual evidence |
| Release notes | Users/operators: what changed, what action is needed? | Release version, changes, compatibility impact, known issues, upgrade/rollback implications | A dump of every commit or confidential defect details |
| Architecture decision record (ADR) | Maintainer: why was a design selected? | Context, options, decision, consequences, revisit condition | Step-by-step incident recovery |
| Test plan | Tester: what behavior is verified and how? | Requirements, oracles, test cases, expected results, risks and evidence | Operational permission to deploy |

A README can contain a short usage example and point to the full user guide. The user guide can link to the runbook's authorized recovery procedures. Do not copy the same compatibility table into five documents without an update mechanism; one canonical contract and links reduce drift. A runbook can contain a troubleshooting decision tree, but an unfamiliar symptom may require investigation rather than a known procedure. Some teams distinguish a routine runbook from an investigative playbook. This lesson focuses on known operations and defined branches.

### 3.2 Documentation is part of the interface

Imagine a batch job that used to accept `--input` and now requires `--config`. Updating code without updating the instructions breaks a human consumer just as changing a public function signature can break a code consumer. A documentation change deserves review and tests appropriate to its risk. Examples should be executable on synthetic data; never copy real secrets, customer identifiers, infrastructure addresses or access tokens into the repository. Mark illustrative values clearly. An instruction such as "run the script" is ambiguous: what directory, interpreter, release, input and expected result? A safer instruction establishes all of them.

Example of weak guidance: "If the job fails, restart it." Improved guidance: "If exit 2 occurs, stop. Confirm the current release and inspect the allowed configuration keys. Correct the input in an authorized private workspace. Run the dry-run; expect exit 0 and the expected preview digest. If it fails again, escalate. Only then publish and verify the resulting artifact." The improvement is not just more words: it identifies a condition, limits actions, supplies an oracle and defines a stopping point.

### 3.3 Documentation layers and operational flow

```text
Repository and reviewed source
       |  Development README -> setup and regression tests
       v
Identified release artifact + runtime + dependency selection
       |  Release checklist -> eligibility gates and approval
       v
Compatible configuration + authorized synthetic/production scope
       |  User guide -> valid invocation and output interpretation
       v
Startup -> validate -> perform bounded work -> publish -> verify
       |  Runbook -> routine operations, failure branches, escalation
       v
Evidence (exit status, result, digest, logs, decision)
       |  Release notes + maintenance updates -> next operator
```

A useful procedure contains **entry conditions, actions, observable checkpoints, failure branches, a completion condition and an accountable owner**. A checklist entry should have evidence rather than a check mark alone. Example: "Regression: pass, run identifier R17, interpreter version, test report location" is more useful than "Tests OK". When evidence is absent, mark pending or not applicable with reason. An unknown risk is not automatically accepted.

## 4. Setup, configuration and usage contracts

### 4.1 Reproducible setup

Document the operating systems actually tested, supported Python versions, dependency sources, lockfile identity, exact working directory, required filesystem access, environment activation procedure, synthetic example and test command. A virtual environment isolates installed Python distributions, not operating-system dependencies or filesystem permissions. An exact Python version and dependency lock are necessary inputs to reproducing an environment, but do not prove all execution conditions are equivalent. For real releases retain platform-specific artifacts and provenance where relevant. For this lab runtime code is standard-library-only; pytest is a test dependency. Use an already approved Python 3.13 environment containing pytest or an approved isolated test environment. No external package installation is required here. Check actual versions, do not claim a different interpreter was verified.

### 4.2 Configuration contract

Document source, allowed keys, types, bounds, defaults, precedence, required versus optional, whether a change requires restart, and sensitive-value handling. Keep examples free of real values. The lab uses one fixed local JSON file; it deliberately has no environment-variable override, secrets or defaults. Earlier lessons own richer precedence. The configuration is read before any output file is touched. Invalid input must produce exit 2 and preserve existing output. Unknown and duplicate keys are rejected; integer values must be exact integers, not Booleans or floats; 1–100 quantities each in 0–1000; UTF-8 file at most 4096 bytes. An empty or missing file is invalid. Each invocation reloads configuration, so no daemon restart is required.

| Input | Meaning | Valid example | Invalid example |
|---|---|---|---|
| `quantities` | List of nonnegative integer counts | `[2,3,5]` | `[-1]`, `[true]`, `[]` |
| `--version` | Print code release identity and exit | `--version` | Not a verification of artifact integrity |
| `--dry-run` | Compute result digest without publishing | `--dry-run` | Not a production health guarantee |
| No option | Validate and replace derived report | valid config | invalid config must not write |

### 4.3 Output and status contract

For the fixture, count is 3 and total is 2 + 3 + 5 = 10. The canonical bytes are `{"count":3,"total":10}` followed by LF, encoded UTF-8. `stdout` contains a JSON operational record with release, status and SHA-256 digest; `stderr` contains fixed diagnostic identifiers. Exit 0 is successful completion of that invocation, 2 is validation or command-line usage error, 1 is an operational failure or handled interruption. These are application conventions, not universal meanings. A usage error from argparse may print usage and arguments; never pass secrets or sensitive values on the command line. An unhandled runtime or forced OS termination may produce other statuses. Inspect the actual process outcome rather than assuming every failure follows the handled-error contract.

A successful preview does not exercise the filesystem publication step. A successful version command does not exercise configuration or computation. A successful publish should be followed by an independent content or digest check appropriate to the business contract. A file existing is not proof it was produced in the current invocation. A stale report may be present after validation failure. Downstream users must respect the terminal outcome and verification evidence, not consume stale data simply because a path exists.

## 5. Runbooks: startup, routine operation, shutdown and recovery

### 5.1 Structure of a safe procedure

A runbook starts with scope and assumptions, owner and reviewer, version applicability, required permissions and environment, expected duration or time limit, required inputs and backup/preservation prerequisites, procedure, expected observations, decision branches, success criteria, evidence and escalation. Distinguish routine startup from troubleshooting. The runbook must not grant permissions; only an authorized operator executes it. If the selected release or input is unknown, stop before making changes. A command that is safe in an isolated lab may be destructive in a real workspace. Use explicit paths, no wildcard deletions, no blind `sudo`, no copying untrusted commands into a shell. Explain what each write does.

### 5.2 Startup and routine operation

1. Confirm correct interpreter, versioned artifact and expected digest from a trusted release record. Confirm workspace, access, storage, input bounds and data classification.
2. Validate configuration through a non-publishing preview. Check the process exit status immediately and inspect the result. For known synthetic input compare against independently calculated expected content.
3. Execute only the approved artifact in the intended directory. Wait for the process to complete. Capture safe operational evidence and verify the actual output. Do not classify success from a log message alone.
4. If the operation is incomplete, stop new work. Determine which effects may already have occurred. Escalate if identity, integrity, persistent state or ownership cannot be verified.

A one-shot CLI has no listener or persistent service to start/stop. Its startup begins when invoked, its normal shutdown occurs when it returns, and its health is inferred from specific checks. A server health probe is a distinct mechanism and is outside this lab. For a batch job, document the admission boundary and interruption behavior. For a persistent service, later orchestration lessons will add readiness probes and externally enforced shutdown deadlines.

### 5.3 Interruption and uncertain outcome

In this lab, `KeyboardInterrupt` is handled at the command boundary; file staging uses a context manager and a `finally` cleanup. The operating system can still terminate the process without executing cleanup; a signal arriving after replacement can leave a complete new report with nonzero status. The operator must not infer absence or corruption from exit 1. Inspect the actual report, verify it against the known expected bytes, record whether it is old or new, and regenerate from the original valid configuration only after the state is understood. If the report is the only derived effect, regeneration does not create duplicate business records. Do not apply this reasoning to payments, external API effects or database writes without idempotency and reconciliation. The earlier lessons established those boundaries.

A graceful shutdown budget is a documented bound on permitted cooperative work and cleanup. A blocking I/O operation may exceed the requested time, and the shell or OS may impose a different limit. The lab's smoke controller gives each child process a five-second timeout; this is not a hard guarantee of total run duration or power-loss recovery. If a command remains running beyond the approved operational window, do not start another writer. Escalate and use the platform's authorized termination procedure. Record termination status and inspect state before restart. Forced kill and power failure are not tested here.

### 5.4 Troubleshooting and escalation matrix

| Symptom | First evidence | Safe next step | Stop/escalate when |
|---|---|---|---|
| Interpreter wrong | `python --version` | Select approved environment | No supported environment available |
| Artifact digest mismatch | Expected vs actual digest | Quarantine candidate; use preserved approved artifact only after approval | Any unexpected byte change; do not regenerate expected hash to silence check |
| Exit 2 | Fixed error and allowed key contract | Restore known valid synthetic config, dry-run | Still invalid or unknown schema |
| Exit 1 / interrupted | Status, output state, temporary file presence | Confirm no active process, inspect report and workspace | Unknown ownership, unsafe path, ambiguous persistent effects |
| Exit 0 but wrong total | Independent expected result | Reject candidate, preserve evidence | Always block release on critical correctness defect |
| Preview succeeds, publish fails | Report type/access/storage, exit status | Correct known safe local condition and rerun only after reconciliation | Unknown filesystem failure or uncertain write outcome |
| Smoke timeout | Captured timeout and child status | Stop procedure; check process and resource state | No proven safe restart |

Escalation is a controlled handoff, not an automatic retry. Provide release ID, environment, command without secrets, time with timezone, expected/observed status and outputs, sanitized error identifiers, known effects, attempts made and unresolved questions. The lab owner is the learner; a peer reviewer or instructor is the escalation role. In a real application assign actual responsible roles and approved contact channels. Do not invent a live on-call contact or run unauthorized recovery. A failed escalation is still a blocker, not permission to proceed.

## 6. Release preparation, verification and rollback

### 6.1 Release identity versus approval

A commit identifies a source revision, a tag labels a revision, a version string identifies an intended release, an artifact is the bytes that will execute, a dependency lock records resolved dependencies, and a release record connects these to an environment and compatible configuration. These identifiers are related but not interchangeable. A commit can be rebuilt into different artifacts if build inputs change; a tag can be moved unless protected; a version string can be duplicated incorrectly. Retain an immutable or protected record of the exact approved artifact, including digest and provenance, tested runtime, dependency lock digest, configuration schema, relevant migrations, tests and known limitations. The lab uses two versioned script copies rather than packaged wheels or deployment automation. Its runtime dependency set contains no third-party distributions; no fake lockfile is needed. Record this explicitly and separately record pytest as test tooling. Real dependency selection builds on File 07.

A digest is a fixed-length result of hashing bytes. SHA-256 returns 256 bits = 32 bytes = 64 hexadecimal digits (each digit encodes four bits). A digest of an artifact can be compared to an expected digest obtained through a trusted channel. A mismatch means the bytes do not match. A match does not by itself authenticate an author, prove a secure build, rule out malware or prove correctness. If an attacker can change both the artifact and its expected digest, this check alone is insufficient. In the lab the local preparation script produces a fixture manifest before the trial; it is trusted only because the learner owns the private workspace. It is not a signature, independent attestation or real release approval. Preserve the expected record during verification. Never "fix" an integrity mismatch by computing a new expected hash without an authorized review of the changed artifact.

### 6.2 Gates and evidence

| Gate | Evidence | Failure consequence |
|---|---|---|
| Identity | Artifact/version/runtime recorded; digest matches trusted record | Stop, reject changed artifact |
| Compatibility | Dependency declarations, runtime, config schema and migration assessment | Stop until supported or mitigated |
| Functional | Unchanged regression/contract tests plus smoke on exact artifact | Reject correctness regression |
| Security | Provenance, reviewed diff, applicable scans/advisories, safe config | Reject or obtain explicit authorized risk decision; critical gates cannot be waived casually |
| Operational | Startup, usage, runbook and recovery rehearsal | Block if operator cannot safely reproduce procedure |
| Rollback | Preserved prior artifact + compatible data/config + actual rehearsal | Block if reversal is unknown; choose tested forward repair if needed |
| Approval | Named owner/reviewer, evidence links, explicit disposition | Pending is not approved |

A smoke test is a small end-to-end check that essential behavior works for a specific artifact in a selected environment. It is not a substitute for a full regression suite. A regression test asserts existing required behavior; a contract test checks an interface's promised behavior. An integrity gate can succeed for a buggy candidate. A release gate should use independent expected results. A test that computes expected output by calling the same buggy implementation has a circular oracle. A fresh smoke workspace avoids mistaking a stale output for a newly published artifact.

### 6.3 Release notes and change classification

A release note should state release identifier, what changed, why it matters, compatibility impacts, required operator actions, known limitations, and recovery considerations. A candidate may intentionally be rejected; never publish release notes that claim it is approved. Versions often follow semantic versioning, but not every project promises those semantics; read the actual compatibility policy and release notes. Even a patch can introduce a defect. A version comparison alone cannot establish safety. For example, a new output field may be additive for a permissive reader and breaking for a strict consumer. Identify that consumer and test it. A data migration may make old code unable to read new data, even if the old binary is preserved.

### 6.4 Rollback and recovery

Rollback is controlled restoration of a previously approved compatible release. It may involve selecting an old artifact, restoring compatible configuration or reversing a change under a validated procedure. Recovery means returning to a verified acceptable business state. Rollback is only one possible recovery method. If a database has already changed schema or an external irreversible effect occurred, reverting code alone is not enough. A forward repair or a reconciled restoration may be safer. Never blindly restore an old database backup that discards committed work. Preserve the previous artifact, dependency lock and config schema before making the change; document migration and state compatibility; rehearse rollback in a non-production environment; define triggers, stop conditions, approval and independent verification after reversal.

For this lab the input remains unchanged, the report is derived and no database/external side effect exists. Re-selecting the original script and regenerating the report is a valid rollback rehearsal under these assumptions. The candidate trial is isolated; it is never promoted to a production environment. The lab has no release pointer or deployment system; selecting a versioned path is the simulated selection operation. Recovery is proven by exact output, not by saying "rollback completed". The next project adds a durable database boundary, where the same simplistic restoration would be unsafe.

### 6.5 Quantitative verification without invented metrics

If a checklist has 8 mandatory gates and 7 pass while the rollback gate is pending, completion of recorded passing checks is 7/8 = 87.5%, but the release decision is BLOCKED. Risk gates are conjunctive, not an average. If a candidate reports 20 instead of the expected 10, absolute error = |20 - 10| = 10; relative error = 10/10 = 100%. Exit 0 and a correct self-reported digest of the incorrect report do not reduce that error. A five-second timeout per child for three subprocesses does not imply a five-second overall deadline; even 3 x 5 = 15 seconds excludes preparation, process creation and surrounding work. Record measured elapsed duration if performance is a release requirement, using File 06's method. Do not infer a release's performance improvement from this correctness lab.

## 7. Guided implementation — documented local report release rehearsal

### 7.1 Objective, requirements and environment

Difficulty: foundation to intermediate. Create a private, disposable directory outside the curriculum tree. This lab includes three temporary Python scripts and in-lesson document specimens. They are not additional curriculum files. Use CPython 3.13 and approved pytest for regression verification. No network, production data, real secrets, database or external service. Run one process at a time, as the directory owner, without elevated privileges. Do not operate on a shared or adversarial directory. The small input bound limits memory and processing. `release_lab.py` assumes its own authored artifacts and expected manifest are trusted, local and small. It does not protect against an attacker changing paths between validation and use.

Create the three files from the following complete blocks in the same fresh directory. Save as UTF-8 text. `release_lab.py prepare` will create the subordinate tree and refuse to overwrite an existing rehearsal. Use a different fresh directory to repeat the lab from scratch. Do not run these commands in an existing business workspace.

```text
release-lesson-work/             # temporary, learner-created
  report_cli.py                  # baseline application
  release_lab.py                 # prepare, verify and smoke
  test_release.py                # regression and release gate tests
  release-lab/                   # generated once by prepare
    expected-digests.json
    releases/1.0.0/report_cli.py
    releases/1.1.0/report_cli.py
    operator/config.json
    smoke-1.0.0/config.json
    smoke-1.1.0/config.json
```

The release lab creates two copies of the application, with the second deliberately changed to double the total. Both copies have expected digests. Only version 1.0.0 meets the independent business contract. The simulation models a new candidate's digest record, not a signed authorization. Do not download arbitrary releases or execute unknown artifacts.

### 7.2 Baseline application — `report_cli.py`


```python
"""Offline derived-report example; execute only in a private lab directory."""
import argparse
import hashlib
import json
import os
from pathlib import Path
import stat
import sys
import tempfile

VERSION = "1.0.0"
MULTIPLIER = 1
MAX_BYTES = 4096


class ConfigError(ValueError):
    pass


def read_config(path: Path) -> dict:
    try:
        if not stat.S_ISREG(path.lstat().st_mode):
            raise ConfigError("invalid_config")
        with path.open("rb") as stream:
            data = stream.read(MAX_BYTES + 1)
        if len(data) > MAX_BYTES:
            raise ConfigError("invalid_config")
        def unique(pairs):
            result = {}
            for key, value in pairs:
                if key in result:
                    raise ConfigError("invalid_config")
                result[key] = value
            return result
        config = json.loads(data.decode("utf-8"), object_pairs_hook=unique)
    except (UnicodeError, ValueError, RecursionError) as exc:
        raise ConfigError("invalid_config") from exc
    except FileNotFoundError as exc:
        raise ConfigError("invalid_config") from exc
    if (type(config) is not dict or set(config) != {"quantities"}
            or type(config["quantities"]) is not list):
        raise ConfigError("invalid_config")
    values = config["quantities"]
    if not 1 <= len(values) <= 100 or any(
        type(v) is not int or not 0 <= v <= 1000 for v in values
    ):
        raise ConfigError("invalid_config")
    return config


def render(config: dict) -> bytes:
    quantities = config["quantities"]
    return (json.dumps({"count": len(quantities), "total": sum(quantities) * MULTIPLIER},
                       sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")


def publish(data: bytes, destination: Path) -> None:
    if destination.is_symlink() or (destination.exists() and not destination.is_file()):
        raise OSError("unsafe_destination")
    name = None
    try:
        with tempfile.NamedTemporaryFile(mode="wb", dir=destination.parent,
                                         prefix=".report-", delete=False) as stream:
            name = Path(stream.name)
            if stream.write(data) != len(data):
                raise OSError("short_write")
            stream.flush()
            os.fsync(stream.fileno())
        os.replace(name, destination)
        name = None
    finally:
        if name is not None:
            name.unlink(missing_ok=True)


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(prog="report_cli")
    parser.add_argument("--version", action="version", version=VERSION)
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args(argv)
    try:
        data = render(read_config(Path("config.json")))
        if not args.dry_run:
            publish(data, Path("report.json"))
        result = {"release": VERSION, "status": "preview" if args.dry_run else "published",
                  "sha256": hashlib.sha256(data).hexdigest()}
        print(json.dumps(result, sort_keys=True), flush=True)
        return 0
    except ConfigError:
        print("validation_error: invalid_config", file=sys.stderr)
        return 2
    except OSError:
        print("operational_error: inspect_state", file=sys.stderr)
        return 1
    except KeyboardInterrupt:
        print("interrupted: inspect_state", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

#### Walkthrough and contracts

`argparse` processes CLI options before configuration reading. Its version action exits successfully without touching configuration. `read_config` uses `lstat` to reject a symlink or nonregular file and reads at most one byte beyond the documented limit. Reading in binary mode makes the byte bound unambiguous. It then decodes UTF-8, parses JSON and rejects duplicate keys via the parser hook. The exact `type(v) is int` condition rejects Boolean values, which are otherwise instances of Python's integer type. `render` is a pure transformation; it sorts output keys and selects stable separators and a newline to define exact bytes. The correct total is the sum of quantities. Its work scales linearly with the number of quantities, bounded at 100, and memory includes parsed input and encoded output. The application is not a general JSON-processing service.

`publish` creates a uniquely named temporary file in the destination directory, writes all bytes, flushes Python buffers, synchronizes the file, closes it and uses `os.replace` to replace the destination. On a caught failure before successful replacement the `finally` block attempts cleanup. A cleanup failure can mask an earlier failure; the lab reports a generic operational error and requires inspection. File synchronization is not directory synchronization; crash durability of the directory entry, hostile concurrent writers and network filesystems are not guaranteed. Do not remove those caveats from the runbook. The trusted private single-writer assumption is part of the contract. A named destination is fixed, reducing the risk of arbitrary path selection. There is still a check/use race outside the assumed workspace. No database transaction or external effect is involved.

`main` calculates a digest from the complete rendered bytes; preview reports it without publication. On a successful publish it emits the status record. The digest is self-reported evidence: the operator must verify actual bytes independently. Output may have been published even if printing the final status fails. The fixed handled error identifiers avoid embedding raw input or exception text in logs. `raise SystemExit(main())` passes the status to the calling process. Explicit conditionals, rather than `assert`, enforce application validation even in optimized Python execution. Tests use assertions, because test assertions are meant to evaluate requirements.

### 7.3 Release rehearsal controller — `release_lab.py`


```python
"""Local release rehearsal; no downloads, deployments or external services."""
import argparse
import hashlib
import json
from pathlib import Path
import subprocess
import sys

ROOT = Path(__file__).resolve().parent
LAB = ROOT / "release-lab"
VERSIONS = ("1.0.0", "1.1.0")
FIXTURE = b'{"quantities":[2,3,5]}\n'
EXPECTED = b'{"count":3,"total":10}\n'


class GateError(RuntimeError):
    pass


def sha(data):
    return hashlib.sha256(data).hexdigest()


def prepare():
    source = (ROOT / "report_cli.py").read_text(encoding="utf-8")
    if source.count('VERSION = "1.0.0"') != 1 or source.count("MULTIPLIER = 1") != 1:
        raise GateError("unexpected baseline source")
    LAB.mkdir(mode=0o700)  # refuse to overwrite previous evidence
    manifest = {}
    for version in VERSIONS:
        folder = LAB / "releases" / version
        folder.mkdir(parents=True)
        artifact = source if version == "1.0.0" else source.replace(
            'VERSION = "1.0.0"', 'VERSION = "1.1.0"').replace("MULTIPLIER = 1", "MULTIPLIER = 2")
        # Candidate defect is intentional: same units contract, doubled total.
        data = artifact.encode("utf-8")
        (folder / "report_cli.py").write_bytes(data)
        manifest[version] = sha(data)
    (LAB / "expected-digests.json").write_text(json.dumps(manifest, indent=2) + "\n", encoding="utf-8")
    for name in ("operator", "smoke-1.0.0", "smoke-1.1.0"):
        folder = LAB / name
        folder.mkdir()
        (folder / "config.json").write_bytes(FIXTURE)
    print("prepared; candidate is deliberately defective")


def verify(version):
    if version not in VERSIONS:
        raise GateError("unknown release")
    path = LAB / "releases" / version / "report_cli.py"
    manifest = json.loads((LAB / "expected-digests.json").read_text(encoding="utf-8"))
    if path.is_symlink() or not path.is_file() or sha(path.read_bytes()) != manifest[version]:
        raise GateError("artifact digest mismatch")
    return path


def invoke(version, workspace, *args):
    path = verify(version)
    return subprocess.run([sys.executable, str(path), *args], cwd=workspace,
                          capture_output=True, text=True, timeout=5, check=False)


def smoke(version):
    folder = LAB / ("smoke-" + version)
    # Never operate on real data; fixture and oracle are independent of implementation.
    if (folder / "config.json").read_bytes() != FIXTURE:
        raise GateError("smoke fixture changed")
    identity = invoke(version, folder, "--version")
    if identity.returncode != 0 or identity.stdout.strip() != version:
        raise GateError("version mismatch")
    report = folder / "report.json"
    # A fresh run must publish, not merely leave an old passing report behind.
    # Removing this one derived synthetic file is safe only in this private smoke folder.
    if report.is_symlink() or (report.exists() and not report.is_file()):
        raise GateError("unexpected smoke output type")
    report.unlink(missing_ok=True)
    preview = invoke(version, folder, "--dry-run")
    if preview.returncode != 0 or report.exists():
        raise GateError("preview failed or wrote output")
    result = invoke(version, folder)
    if result.returncode != 0 or not report.is_file():
        raise GateError("publication failed")
    if report.read_bytes() != EXPECTED:
        raise GateError("business contract mismatch")
    for completed, status in ((preview, "preview"), (result, "published")):
        if json.loads(completed.stdout) != {"release": version, "status": status,
                                            "sha256": sha(EXPECTED)} or completed.stderr:
            raise GateError("operational result mismatch")
    print(f"smoke passed: {version} {sha(EXPECTED)}")


def main():
    parser = argparse.ArgumentParser()
    sub = parser.add_subparsers(dest="command", required=True)
    sub.add_parser("prepare")
    for name in ("verify", "smoke"):
        sub.add_parser(name).add_argument("version", choices=VERSIONS)
    args = parser.parse_args()
    try:
        if args.command == "prepare":
            prepare()
        elif args.command == "verify":
            verify(args.version)
            print(f"digest matched: {args.version}")
        else:
            smoke(args.version)
        return 0
    except (GateError, OSError, ValueError, KeyError, subprocess.SubprocessError) as exc:
        # GateError messages are fixed; do not echo arbitrary exception text.
        print(str(exc) if isinstance(exc, GateError) else "lab operation failed", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

`prepare` creates the workspace and synthetic manifests only once. The candidate's intended defect is introduced by a specific controlled source substitution; never use string replacement as a general release-building system. `verify` restricts release selection to two known version strings and compares the source bytes to the preserved local expected digest. In a real delivery pipeline obtain this expected record through an independently authorized channel. `invoke` uses the current interpreter, an argument list, a controlled working directory and a timeout. It avoids invoking a shell. The captured stdout and stderr are small for these authored scripts; it is not a generic sandbox for unknown code or unbounded child output.

`smoke` checks the fixture has not changed, validates artifact and version, removes only the previous synthetic derived report in the dedicated private smoke directory, checks that preview produces no report, invokes publication and verifies exact bytes. Both the preview digest and published digest must agree with the independent oracle, and successful runs must not emit error text. A candidate that changes the computation but truthfully hashes its own wrong bytes still fails. The code rejects the artifact on any unexpected gate error. A failure does not automatically trigger rollback; an operator must choose a safe procedure with evidence.

### 7.4 Automated tests — `test_release.py`


```python
import json
from pathlib import Path
import shutil
import subprocess
import sys
import pytest
import report_cli

ROOT = Path(__file__).resolve().parent
EXPECTED = b'{"count":3,"total":10}\n'


def cli(folder, *args):
    return subprocess.run([sys.executable, str(ROOT / "report_cli.py"), *args],
                          cwd=folder, capture_output=True, text=True, timeout=5)


@pytest.fixture
def workspace(tmp_path):
    (tmp_path / "config.json").write_bytes(b'{"quantities":[2,3,5]}\n')
    return tmp_path


def test_version_without_config(tmp_path):
    result = cli(tmp_path, "--version")
    assert (result.returncode, result.stdout.strip()) == (0, "1.0.0")
    assert not list(tmp_path.iterdir())


def test_preview(workspace):
    result = cli(workspace, "--dry-run")
    assert result.returncode == 0 and json.loads(result.stdout)["status"] == "preview"
    assert not (workspace / "report.json").exists()


def test_publish_and_repeat(workspace):
    for _ in range(2):
        result = cli(workspace)
        assert result.returncode == 0 and not result.stderr
        assert (workspace / "report.json").read_bytes() == EXPECTED
        import hashlib
        assert json.loads(result.stdout) == {"status": "published", "release": "1.0.0",
                                             "sha256": hashlib.sha256(EXPECTED).hexdigest()}
    assert not list(workspace.glob(".report-*"))


@pytest.mark.parametrize("raw", [b"{}", b"[]", b'{"quantities":[]}', b'{"quantities":[true]}',
    b'{"quantities":[-1]}', b'{"quantities":[1001]}', b'{"quantities":[1.0]}',
    b'{"quantities":["1"]}', b'{"quantities":[1],"extra":1}',
    b'{"quantities":[1],"quantities":[2]}', b"{", b"\xff", b" " * 4097,
    b'{"quantities":[' + b','.join([b'1'] * 101) + b']}', b"[" * 2000])
def test_invalid_preserves_old_report(workspace, raw):
    (workspace / "report.json").write_bytes(b"old")
    (workspace / "config.json").write_bytes(raw)
    result = cli(workspace)
    assert result.returncode == 2 and not result.stdout
    assert result.stderr == "validation_error: invalid_config\n"
    assert (workspace / "report.json").read_bytes() == b"old"


def test_boundary(workspace):
    (workspace / "config.json").write_text(json.dumps({"quantities": [1000] * 99 + [0]}))
    assert cli(workspace).returncode == 0
    assert json.loads((workspace / "report.json").read_bytes()) == {"count": 100, "total": 99000}


def test_missing_config(tmp_path):
    assert cli(tmp_path).returncode == 2
    assert not (tmp_path / "report.json").exists()


def test_directory_destination(workspace):
    (workspace / "report.json").mkdir()
    assert cli(workspace).returncode == 1
    assert (workspace / "report.json").is_dir()


def test_replace_failure(workspace, monkeypatch):
    target = workspace / "report.json"
    target.write_bytes(b"old")
    def fail(*args):
        raise OSError("synthetic failure")
    monkeypatch.setattr(report_cli.os, "replace", fail)
    with pytest.raises(OSError):
        report_cli.publish(EXPECTED, target)
    assert target.read_bytes() == b"old" and not list(workspace.glob(".report-*"))


def test_symlink_destination(workspace):
    other = workspace / "other"
    other.write_bytes(b"unchanged")
    try:
        (workspace / "report.json").symlink_to(other)
    except (OSError, NotImplementedError):
        pytest.skip("symlink creation unavailable")
    assert cli(workspace).returncode == 1 and other.read_bytes() == b"unchanged"


def test_release_rehearsal(tmp_path):
    for name in ("report_cli.py", "release_lab.py"):
        shutil.copyfile(ROOT / name, tmp_path / name)
    def lab(*args):
        return subprocess.run([sys.executable, str(tmp_path / "release_lab.py"), *args],
                              capture_output=True, text=True, timeout=15)
    assert lab("prepare").returncode == 0
    assert lab("prepare").returncode == 1
    assert lab("verify", "1.1.0").returncode == 0
    assert lab("smoke", "1.0.0").returncode == 0
    rejected = lab("smoke", "1.1.0")
    assert rejected.returncode == 1 and rejected.stderr == "business contract mismatch\n"
    assert lab("smoke", "1.0.0").returncode == 0
    artifact = tmp_path / "release-lab/releases/1.1.0/report_cli.py"
    with artifact.open("ab") as stream:
        stream.write(b"\n# changed\n")
    assert lab("verify", "1.1.0").stderr == "artifact digest mismatch\n"
```

The tests create isolated workspaces using pytest's `tmp_path`, invoke a subprocess with the test interpreter, check process status and exact output, and use `monkeypatch` to inject a pre-replacement failure. A parametrized test expands into independent invalid-input cases. The release rehearsal copies the scripts into a fresh temporary directory, rejects a repeated preparation, verifies the intentionally defective candidate's integrity, proves the candidate's smoke test fails for the specific business-contract reason, rehearses baseline selection, then alters the candidate bytes and checks integrity rejection. No test needs a real service or external package download. On platforms that do not permit symlink creation, the symlink test explicitly skips; report that skip, never present it as a pass.

## 8. Documentation specimens — copy into the temporary lab if useful

These are concrete, lesson-specific specimens rather than the approved shared curriculum templates. They demonstrate what a reader needs. In an actual project use the authorized shared templates and ownership policy. All commands below assume the scripts above have already been created in a fresh private directory. Execute one line at a time. In Bash read status with `echo $?` immediately after a command; in PowerShell use `$LASTEXITCODE` immediately after a native Python invocation. The exact observed digest of the fixed fixture is `bab69473ec5a0258ee3f0bcde5c9e599312c3158db29e0922ea464d38d747e0f`. File bytes include a single LF. Do not type angle-bracket placeholders as commands. Do not run the deliberately faulty candidate in the operator workspace.

### 8.1 Development README specimen

> **Local report release rehearsal — README**
>
> Purpose: demonstrate a bounded report generator and the separation of integrity, correctness and recovery gates. Version 1.0.0 is the teaching baseline; 1.1.0 is an intentionally rejected candidate. Neither is production-approved.
>
> Requirements: CPython 3.13, approved pytest for tests, writable private local workspace, no concurrent writer. Runtime dependencies: Python standard library only. Python 3.13.5/Linux is the tested baseline; other environments require verification. No credentials or external services.
>
> Setup: from the directory containing the three scripts, run `python --version` and `python -m pytest --version`. Stop if the approved interpreter or test dependency is unavailable. Use an approved isolated environment; this lab does not download packages. If working from a fresh copy, run the commands below. `prepare` refuses a second run in the same directory; keep previous evidence and use a new directory for a fresh rehearsal.
>
> Development checks: run `python -m pytest -q`; expect 24 collected cases with no unexpected failures (a platform-dependent symlink skip must be recorded). Then prepare and smoke the baseline. Do not promote the candidate. Review the user guide, operator runbook and release checklist in this lesson before making state changes. The learner maintains the lab; a peer reviewer checks the evidence and documentation.

```bash
python --version
python -m pytest --version
python -m pytest -q
python release_lab.py prepare
python release_lab.py verify 1.0.0
python release_lab.py smoke 1.0.0
```

Expected baseline smoke message begins `smoke passed: 1.0.0` and contains the fixture digest above. Each step must exit 0. If any step fails, stop; do not continue to the next line. The tests create temporary workspaces separate from `release-lab/`. For a clean environment rehearsal, an optional standard-library virtual environment can be created using `python -m venv .venv` in a fresh workspace; the runtime scripts need no additional install. Use `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows. Tests require pytest from an approved source; the runtime-only environment does not automatically contain it. Record which interpreter actually executed each step.

### 8.2 User guide specimen

> **Local report CLI — user guide (1.0.0)**
>
> Use only bounded synthetic quantities. The program reads `config.json` from its current directory and produces `report.json` in the same directory when invoked without options. It does not consume command-line paths, make network requests or update a database. The `--version` option prints version; `--dry-run` computes expected output digest without publishing. Each command is a single foreground invocation. Only use the verified baseline artifact; do not execute the faulty candidate for real work.
>
> Configuration: the object has precisely the key `quantities`; 1–100 exact integers, each 0–1000; valid UTF-8, at most 4096 bytes. No default or secret. Example: `{"quantities":[2,3,5]}`. Expected business report: `{"count":3,"total":10}` and LF. `stdout` is the operational JSON record; `stderr` carries fixed diagnostic identifiers for handled errors. Exit 0 is success, 2 invalid configuration or usage, 1 operational failure or handled interruption. Other termination statuses are possible. A previous report can exist after a failed invocation; verify before using it.
>
> Limitations: one writer, trusted local workspace, no crash-durability guarantee for the directory entry, no live health endpoint. Do not put private data in this lab. Recovery belongs to the runbook; if the result differs from the expected contract stop and contact the lab owner/reviewer.

From the root of the prepared lab, enter the operator directory, then execute:

```bash
cd release-lab/operator
python ../releases/1.0.0/report_cli.py --version
python ../releases/1.0.0/report_cli.py --dry-run
python ../releases/1.0.0/report_cli.py
python -c "from pathlib import Path; print(Path('report.json').read_text(encoding='utf-8'), end='')"
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('report.json').read_bytes()).hexdigest())"
```

Expected status records (spacing may be as below):

```json
{"release": "1.0.0", "sha256": "bab69473ec5a0258ee3f0bcde5c9e599312c3158db29e0922ea464d38d747e0f", "status": "preview"}
```

The next invocation reports `published` instead of `preview`; the actual file and its independently calculated digest must agree. On a fresh operator workspace preview must not create `report.json`. On repeat preview it must preserve any existing report. `cd ../..` returns to the lab root. Check the working directory before every command sequence. Never assume the shell retained the previous directory if a new terminal was opened.

### 8.3 Operational runbook specimen

**Runbook ID:** RB-REPORT-01. **Scope:** local private synthetic report CLI 1.0.0, fixed fixture; no external side effects. **Owner:** learner acting as local operator; peer reviewer/instructor handles escalation. **Change control:** update with each change to CLI, version, config schema, recovery or expected output. **Permissions:** normal local user; no network or elevated access. **Operational window:** one foreground command at a time; smoke child timeout five seconds; if a manual command becomes unresponsive, stop admitting work and inspect; do not start another writer. **Entry conditions:** correct working directory, known artifact digest, approved Python, valid fixture or authorized recovery case. Preserve existing files before inspection. **Evidence:** exact command, interpreter, release, exit status, actual safe output, expected output, observed state, decision.

**Procedure RB-01 — normal startup and completion.** From lab root verify `python release_lab.py verify 1.0.0`; expect exit 0. Execute the user guide steps. Verify count 3, total 10, actual digest, release 1.0.0 and no unexpected temporary residue. Normal exit terminates the application; there is no background server. If a gate fails, stop and follow the relevant procedure. Do not interpret a stale report as current success.

**Procedure RB-02 — invalid configuration.** This is a controlled failure rehearsal in `release-lab/operator`, not a real incident. First complete RB-01 and record the report digest. Open `config.json` in a text editor and replace its entire content with `{"quantities":[-1]}`. Invoke `python ../releases/1.0.0/report_cli.py`. Expect exit 2, diagnostic `validation_error: invalid_config`, no success stdout. Independently read and hash the report; it must still equal the previously recorded output. The correct recovery is not to delete the report or disable validation. Restore the exact valid fixture `{"quantities":[2,3,5]}` (optional trailing LF; use the original LF for fixture reproducibility). Run preview, verify exit 0 and expected digest; then run the baseline and verify the actual file and digest. If validation remains unsuccessful, stop and escalate; record the discrepancy. Do not use a retry loop for this deterministic permanent configuration error.

**Procedure RB-03 — operational error/interruption.** Stop additional invocations; confirm no writer remains active. Check `report.json` is a regular owned file, not a symlink; check for `.report-*` residue in the private directory. A handled interrupt can occur before or after replacement. Compare the actual file to the previous and expected output. If unknown or inconsistent, preserve evidence and escalate. If the directory or input violates the contract, correct the specific authorized local condition. Only if the baseline identity, input and ownership are established, regenerate the derived report by running RB-01. Do not remove arbitrary temporary files; an orphan may be evidence or owned by another process. If cleanup is required, identify and confirm its ownership and absence of an active writer with reviewer approval. Forced termination or storage failure is outside the verified guarantees. Stop rather than inventing a procedure.

**Procedure RB-04 — failed candidate and rollback rehearsal.** From the lab root verify both versioned artifacts, then run `python release_lab.py smoke 1.1.0`. Expected result: exit 1 and `business contract mismatch`. The candidate's digest matches, but its report is wrong. Preserve this observation and mark candidate rejected. No deployment or promotion occurs. To demonstrate the reversal of the derived output in the isolated candidate smoke workspace only, first verify the baseline again with `python release_lab.py verify 1.0.0`, then:

```bash
cd release-lab/smoke-1.1.0
python -c "from pathlib import Path; print(Path('report.json').read_text(encoding='utf-8'), end='')"
python ../releases/1.0.0/report_cli.py --dry-run
python ../releases/1.0.0/report_cli.py
python -c "from pathlib import Path; print(Path('report.json').read_text(encoding='utf-8'), end='')"
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('report.json').read_bytes()).hexdigest())"
cd ../..
python release_lab.py smoke 1.0.0
```

Before re-selection, candidate output should be `{"count":3,"total":20}`; afterward it must be `{"count":3,"total":10}` with the expected baseline digest. The final baseline smoke must pass. This rehearses restoration of a derived local report, not switching live traffic or reverting database schema. If the candidate did not reach the specified failure state (e.g. timeout or missing file), stop rather than treating the wrong error as expected. If baseline identity or compatibility is uncertain, do not run it. Escalate with both release identifiers, both integrity observations, candidate symptom and recovery result. Keep candidate evidence and do not rerun candidate smoke in the same folder after recovery unless intentionally beginning a new isolated trial.

### 8.4 Release notes specimen

| Field | Baseline 1.0.0 | Candidate 1.1.0 |
|---|---|---|
| Status | Teaching baseline; local verification only | Rejected teaching candidate; not approved |
| Change | Initial bounded report contract | Deliberate regression doubles the total |
| Compatibility | JSON config and canonical report schema | Same schema; incorrect semantic behavior |
| Operator action | Verify artifact, run baseline checks | Do not promote; preserve failure evidence |
| Recovery | Re-select preserved baseline if authorized and compatible | Recompute derived report from unchanged valid input |
| Limitations | Local single-owner workspace; no production readiness claim | Intentional critical business correctness defect |

A real release note should describe user-facing changes in neutral language, compatibility, migration steps and known issues; do not hide defects behind vague "improvements". A rejected candidate is recorded internally as rejected, not marketed as a successful release.

### 8.5 Release checklist specimen

Complete with actual evidence, never pre-check success. Candidate 1.1.0 must remain blocked even if artifact integrity is valid.

| Gate | Expected evidence | Status to record |
|---|---|---|
| Scope/owner | Private synthetic workspace, authorized operator/reviewer | Pending |
| Release identity | Version and expected artifact digest | Pending |
| Runtime and dependencies | Actual interpreter, runtime stdlib only, test dependency version | Pending |
| Config compatibility | Allowed keys, bounds, expected fixture, no migration | Pending |
| Regression | Actual pytest result and skips | Pending |
| Exact artifact smoke | Version, preview/no output, exact publish bytes and digest | Pending |
| Safety and recovery | Invalid config preserves report; candidate rejection and baseline regeneration | Pending |
| Security/risk | Provenance assumption, trusted directory, untested risks | Pending |
| Documentation review | Independent reader follows README/runbook; no unauthorized actions | Pending |
| Approval | Reviewer decision; failed critical gate blocks selection | Pending |

For a real release include relevant dependency lock and advisory checks, runtime matrix, signed or protected artifact records, storage/migration compatibility, deployment and rollback evidence, known risk owner and explicit change approval. These are contextual requirements, not features secretly implemented by this lab. Do not mark independent review complete if only the author ran the instructions. Record the candidate's failing gate separately from the baseline's passing gate.

## 9. Test design, execution tracing and verification

### 9.1 Requirements to test mapping

| ID | Requirement | Independent oracle / evidence |
|---|---|---|
| DOC-01 | Setup commands and working directory reproduce a run | Actual version, command output, second reader |
| DOC-02 | Correct version identity without configuration access | Exact stdout and empty workspace |
| DOC-03 | Preview is nonpublishing | No report on fresh workspace, expected digest |
| DOC-04 | Publish exact correct report; repeat safe for derived output | Literal expected bytes, repeated subprocess results |
| DOC-05 | Invalid input has no new publication | Exit 2, fixed diagnostic, old bytes unchanged |
| DOC-06 | Valid boundaries accepted | 100 items; 99 x 1000 + 0 = 99000 |
| DOC-07 | Operational failure preserves prior state when before replace | Inject replacement exception; old bytes, no residue |
| DOC-08 | Nonregular output and symlink rejected | Exit 1; existing directory or target unchanged |
| DOC-09 | Baseline and candidate differentiated | Both digest checks match; candidate fails exact business oracle |
| DOC-10 | Expected digest not silently rewritten | Tampered candidate rejected |
| DOC-11 | Recovery uses known baseline and unchanged input | Candidate report 20 → baseline report 10, matching digest |
| DOC-12 | No accidental overwrite of earlier rehearsal | Repeat prepare rejected |

`test_invalid_preserves_old_report` covers missing/unknown/duplicate keys, malformed data, invalid encoding, excessive bytes, count bounds, invalid types and deeply nested malformed input. A parser error's precise text is not part of the contract. A missing configuration is separately verified. The test framework runs cases independently and reports failures; do not remove a failing test just to make the release checklist green. The smoke oracle is deliberately a literal independent expected report, not the candidate's `render` function. Tests can still miss other defects; a peer should devise an unseen fixture and independent expectation. A skipped symlink test is an unmet platform check, not an error-free security certification.

### 9.2 Reproducibility and failure investigation

Run `python -m pytest -q` at the lab root. For targeted investigation run `python -m pytest -q -k invalid` or `python -m pytest -q -k release_rehearsal`. If the result is unexpected, inspect the first assertion and captured process data; verify working directory and interpreter, then reproduce in a fresh temporary workspace with the smallest relevant input. Compare actual bytes, not just displayed formatting. For example, CRLF versus LF changes a SHA-256 digest, even if text looks equivalent. Keep fixture encoding and line ending contract explicit. The independent digest command reads bytes to avoid text newline translation. `python -m py_compile report_cli.py release_lab.py test_release.py` checks syntax only, not correctness. Run static analysis with approved tools if available and record actual tool/version and results; do not install arbitrary tools or invent scan results. `python -O` removes application assertions, so validation must use real checks. As a guided variation, run the valid baseline under `python -O` and confirm the business output remains correct.

A failure investigation starts with evidence, not modifications: reproduce; identify whether setup, identity, config, business computation, publication or result delivery failed; formulate a hypothesis; test the smallest controlled change; rerun the regression and smoke gates; update documentation if the procedure was misleading. If the candidate intentionally produces 20, the correct fix is in business computation or a reviewed new release, not changing the expected total to 20. The lab explicitly rejects that candidate. Record exact error reason; generic nonzero status alone would not show the intended negative control worked.

### 9.3 Guided manual acceptance trace

1. Fresh preparation: confirm only the two versioned artifacts exist and expected-digests record is preserved. Both integrity checks succeed. This does not mean both releases are eligible.
2. Baseline smoke: version 1.0.0; preview creates no report; publish returns exit 0; actual bytes equal oracle. Record success.
3. Routine operator run: verify digest and exact report. Repeat with same config; result remains equivalent (no database mutation).
4. Invalid input: change only synthetic config; verify exit 2 and previous report unchanged. Restore config, preview then publish. Verify result.
5. Candidate smoke: candidate's digest check succeeds; computation returns 20; smoke exits 1 with fixed business-contract mismatch. Record rejected status.
6. Recovery: re-select baseline in the isolated candidate trial, compare resulting bytes and digest; run baseline smoke again. Record restored contract, not a claim of production rollback.
7. Peer rehearsal: hand the README, user guide, runbook and checklist to another learner. Do not explain omitted steps. Have them note time, ambiguous commands, deviations and actual results. Review their feedback and repeat corrected instructions. If no peer is available, perform a documentation-only self-rehearsal in a fresh directory and mark independent peer verification pending. Do not fabricate reviewer approval.

## 10. Operational risks, ownership and documentation maintenance

### 10.1 Trust boundaries and residual risk

Assets: correct report, input configuration, known artifact, expected digest record, test oracle, evidence and operator permissions. Trust boundary: authored code and a private local directory under one authorized learner's control. Untrusted configuration content is validated; unknown artifact code is never executed. The local digest record is not cryptographically authenticated and cannot defeat a malicious owner of the workspace. A path check is not race-free against adversarial replacement. No secrets or personal data are required; fixed diagnostic identifiers reduce accidental data exposure. Avoid sharing raw logs or environment dumps. If real sensitive data appears accidentally, restrict access and follow the organization's authorized incident and credential-handling procedures rather than copying it into evidence.

| Risk | Control in lesson | Residual limitation |
|---|---|---|
| Wrong executable | Known version and expected digest | Both artifact and manifest could be altered by an adversary |
| Wrong computation | Independent exact-output tests and smoke | Finite test cases, not universal correctness proof |
| Unsafe rerun | Derived local report and preserved input | External effects need separate reconciliation |
| Partial output | Same-directory staging, file fsync, replace | No guaranteed power-loss durability or multi-writer isolation |
| Bad config | Bounded read and strict keys/types | No general config schema engine or hostile directory defense |
| Stale smoke success | Fresh dedicated smoke output | Assumes private directory and no active competing writer |
| Long execution | Small input, subprocess timeout | Not an end-to-end hard real-time guarantee |
| Documentation drift | Version and review triggers | Requires an actual owner and periodic rehearsal |

### 10.2 Ownership and responsibility

In a team, a developer implements a change and updates documentation; a maintainer reviews implementation and compatibility; an operator executes the authorized runbook; a release owner decides approval; a security or data owner reviews relevant risks. Small teams may combine roles but should still record responsibilities and obtain independent review when risk warrants it. A reviewer cannot approve evidence they have not seen. A procedure should state who can authorize rollback and who resolves unknown state. Do not confuse a developer's ability to run a command with permission to operate production systems. A lab role is not a real company contact.

### 10.3 Maintenance workflow

Keep documentation under version control alongside the contract it describes. Review documentation changes in the same change request as interface, configuration, dependency, recovery and output changes. Track the last verified release and environment, owner, reviewer and next review trigger. Trigger review when a CLI flag or config key changes, dependency/runtime support changes, a release is prepared, a runbook is used, an incident exposes a gap, or ownership changes. Replace obsolete instructions deliberately; retain old release-specific procedures where rollback requires them. Do not silently rewrite previous evidence. A stable link to canonical requirements reduces duplication. A team can automate smoke or documentation examples in CI, with actual command statuses and artifacts; implementation of production deployment pipelines remains later scope.

### 10.4 Engineering trade-offs and industry transfer

Detailed runbooks help novices but can become brittle when every environmental detail is duplicated. Parameterized instructions are maintainable if each variable has an explicit source and valid range. Automation can reduce transcription errors but should not automate a poorly understood or destructive procedure; first verify a safe manual path. A small, repeatable release reduces the number of changes to investigate but does not eliminate compatibility risk. A rollback plan costs time and storage; preserving the previous known-good artifact often reduces recovery uncertainty. Security checks and business tests are complementary; neither can substitute for the other. In data engineering, document input partitions, schema, checkpoints and safe replay; in MLOps, record model artifact identity, tokenizer, feature schema, evaluation and model/config compatibility; in generative AI, include prompt/template versions, retrieval index version, model endpoint policy, cost constraints and safety tests; in agent engineering, identify tool permissions, external effect reconciliation and stop conditions; in infrastructure, record runtime environment, resource requirements and operational verification. These are transfer examples, not new implementations in this lesson. No model deployment, infrastructure automation or production incident framework is introduced here.

## 11. Independent practical exercises

Complete these without AI assistance for the initial design, implementation, testing and debugging. The hints indicate a direction, not a complete solution. All exercises inherit the following common safety and evidence requirements: CPython 3.13, approved pytest where needed, a new private learner-owned directory for each exercise, synthetic data only, no live deployments, no credentials, no package download without approval, no elevated privilege and no concurrent writers. Keep original fixtures and evidence; do not overwrite the guided lab or preceding curriculum files. Use relative paths within the new directory, bounds on data, explicit status checks and separate expected/actual values. Compile Python scripts, run relevant tests, run approved static analysis if available and report unexecuted checks. Record commands, environment, test IDs, outcomes, failure reasoning, resource cleanup, limitations and a short independent defense. Do not create extra permanent curriculum entries; the suggested files below are temporary learner-created artifacts. Each exercise requires the learner to define requirements and expected outcomes before coding or editing documentation.

### Exercise A — Reproducible development README and user guide

**Difficulty:** beginner. **Objective:** turn an implicit setup into a reproducible, safe documented interface. **Prerequisites:** Sections 3–4, CLI usage, pytest and virtual environments. **Problem:** a developer supplies only the baseline script and says "run the job". A new contributor must reproduce the correct result without verbal help. **Temporary structure:** baseline script, `README.md`, `user-guide.md`, synthetic `config.json`, evidence log. Use the standard library and an approved interpreter; do not change the baseline contract.

Requirements: specify purpose, prerequisites, environment, dependencies, working directory, exact commands, valid config and bounds, expected report and digest, status codes, nonpublishing preview, repeat-run behavior, safe cleanup and responsible owner. Include a troubleshooting link or section. Use a new input `[0,7,7]`; expected count 3 and total 14, with canonical bytes and independently calculated digest. Explain why setup and user instructions have different audiences. Include a failure example with `[false]`; exit 2 and existing report unchanged. Do not invent a supported OS. A README should not silently install software, expose secrets or assume a particular home directory. Record actual interpreter and verification commands.

Steps: write requirements first; derive the expected report separately; draft instructions; execute from a fresh working directory; ask another learner to follow them without author assistance; revise ambiguous steps. If no peer is available, perform a fresh self-rehearsal and record the limitation. Use a missing configuration as another negative case; verify no output on a fresh directory. Check a repeated valid run and a preview with an existing report. Hint 1: separate setup prerequisites from invocation options. Hint 2: bytes and display text are different oracles. Hint 3: document both the working directory and command path. Do not copy the guided sample as the final solution without adapting it to the new fixture.

Deliverables: two documents, exact fixture, test plan covering normal/boundary/invalid/failure, execution log, peer feedback or pending status, revised instructions. Acceptance: another reader can identify the interpreter and workspace, produce 14, independently verify bytes, explain exit 2 and recover without deleting an old report; no unsupported claims. Defense: explain which instruction prevented each observed mistake and how you would maintain documentation after a flag change.

### Exercise B — Recovery runbook with bounded failure branches

**Difficulty:** intermediate. **Objective:** convert an operational failure into a controlled diagnosis and recovery procedure. **Prerequisites:** Sections 5, 7–9 and earlier safe-file-write lesson. **Problem:** preview succeeds but publication fails because a directory exists at `report.json` in a fresh private workspace. A previous instruction says to delete it and retry, without inspecting ownership. Design a safer procedure. **Temporary structure:** baseline script, synthetic config, private workspace, `runbook.md`, tests and evidence log. No real files or directories outside the exercise scope.

Functional requirements: establish operator identity and scope, verify artifact and config, capture preview and publish statuses, classify operational error, preserve the unexpected directory, inspect its ownership and contents without following unknown links, obtain reviewer decision before moving any owned fixture, select a fresh authorized workspace if safe, regenerate the report, and verify exact output. Include explicit stop conditions for unknown ownership, nonempty directory, active writer, invalid configuration, artifact mismatch and unexpected failure. If no reviewer is available, choose a fresh separate workspace only for the synthetic demonstration; do not alter the ambiguous directory. Do not prescribe recursive deletion, privilege escalation or blind retries. Use `[1,9]` (count 2, total 10) and an invalid variation. Explain why `--dry-run` cannot verify write permissions.

Test cases: valid report, directory destination (exit 1), invalid config (exit 2), unexpected output state after a simulated interruption, and successful authorized recovery; add a symlink scenario only if supported. Use monkeypatch to simulate failure before replacement where applicable, independently verify old state, and record exact expected/observed status. Limit each scenario to one attempt until a known cause is resolved. Use a bounded timeout in subprocess tests. Never signal an unrelated process. Hints: distinguish diagnosis from corrective action; consider old/new/unknown publication state; a valid derived report is recoverable from validated input, unlike a committed external effect.

Deliverables: runbook with entry conditions, ordered commands, checks, decision branches, escalation packet, recovery verification and review history; tests; actual evidence. Acceptance: unexpected directory untouched, failure classified correctly, correct report verified only in authorized workspace, no escalation bypass, stop conditions demonstrated. Defense: explain why an exit 1 cannot establish whether an output was already published and why the recovery plan would change for an irreversible effect.

### Exercise C — Release evidence and compatibility gate

**Difficulty:** intermediate. **Objective:** verify a new candidate without confusing artifact integrity with compatibility. **Prerequisites:** Sections 6–9, File 07 and regression testing. **Problem:** design an intentional candidate that changes the output field `total` to `sum` while preserving calculation. A downstream consumer requires exactly `count` and `total`. **Temporary structure:** two versioned script copies, expected-digest record, separate smoke workspaces, test file, release-notes specimen, checklist and evidence. Keep baseline unchanged. Use `[4,6]` and a separate boundary input. The expected strict report has count 2 and total 10, no extra fields. A candidate may have a valid digest while violating this schema.

Requirements: document release ID, expected artifact bytes/digest, runtime/dependency requirements, compatibility policy and intended change; build a candidate in a separate directory; design a strict independent schema and business oracle before execution; verify digest and version; check fresh preview/no output and exact publication; demonstrate the candidate's specific contract failure; reject candidate; preserve baseline; rehearse baseline selection and verify the correct report from unchanged input. Add a deliberate post-manifest artifact change to show integrity rejection before execution. Do not compute a new expected digest to hide that mismatch. No deployment system or third-party downloads. Treat candidate code as your own synthetic artifact only. Restrict release selection to known IDs; record timeout and stop conditions.

Cases: baseline success, candidate digest match but schema failure, tampered candidate digest failure, unsupported release identifier, missing or invalid input, replay in the derived-output model and rollback verification. Test the exact expected failure reason; do not accept any arbitrary nonzero status as proof. Hints: version and digest are separate fields; strict consumers can break on additive fields too; a test oracle must not be generated by the candidate's renderer.

Deliverables: release notes for both versions, artifact record, release checklist, tests, gate outcomes, recovery evidence, risk/limitation note. Acceptance: baseline passes independent oracle, candidate blocked for intended reason, altered bytes rejected, no candidate promoted, baseline recovery verified, no unreported skips. Defense: describe how a real dependency lock, migration and authenticated provenance would change this packet and why a correct hash cannot grant release approval.

### Exercise D — Independent operator rehearsal and documentation drift repair

**Difficulty:** intermediate to advanced within scope. **Objective:** investigate a mismatch between docs and code, restore a correct workflow, and demonstrate independent operation. **Prerequisites:** all Sections 1–10. **Problem:** an old README instructs `--preview` while the baseline implements `--dry-run`; an outdated runbook says exit 2 is transient and to retry automatically. A version record omits the expected artifact digest. Repair the documentation rather than weakening the application. **Temporary structure:** copy of baseline and tests, intentionally stale docs, corrected README/user guide/runbook/release checklist, test plan, evidence and review record. Use a new fixture of your choice within contract; independently calculate expected bytes and digest before execution. Keep initial stale documents for comparison.

Requirements: inventory mismatches, reproduce the bad option without publishing, inspect actual help/contract, explain error status, correct instructions and expected output, add integrity verification from a known preserved artifact record, document non-retryable validation and escalation, verify the repaired procedure from a clean directory. A peer must try it without author help if available. Do not simply change the program to match erroneous docs unless proposing a separately reviewed compatibility change. No real secrets, no deployment, no automatic retries. Bound subprocess tests; preserve original evidence; document any platform difference.

Cases: stale flag fails, fixed preview succeeds, invalid config preserves prior output, missing artifact record blocks release, valid baseline operation succeeds, reviewer encounters ambiguous working directory and correction is verified. Write independent tests for contract and documentation command behavior; run compiler and approved tooling. Hints: distinguish intended contract from outdated description; a docs-only fix can still need regression tests; report actual peer availability honestly.

Deliverables: discrepancy matrix, before/after documents, test/command results, maintenance triggers, peer feedback or pending status, final evidence and decision. Acceptance: all identified mismatches corrected, no weakened validation, safe reproducible operation, critical gates explicitly blocked when evidence absent. Defense: explain your root cause and distinguish an instruction defect from an application defect. Describe who owns updating each document when a later release changes schema.

## 12. Mini-project — documented release and recovery packet for a bounded local utility

This independent mini-project is a preparation exercise for the scheduled Module 18 capstone, not its implementation or replacement. Choose a small existing local pure transformation (for example a count and total, bounded inventory summary, or synthetic evaluation-score summary) with a derived report and no durable business mutation. Define an explicit input and output contract different from the guided fixture. Use at most 100 small synthetic records, a private workspace, Python 3.13 standard library, approved pytest, and no network. Difficulty: intermediate. You are responsible for designing the application boundaries and documentation. Do not use AI to generate the initial solution or tests. No complete solution is supplied.

**Problem and functional requirements:** a different operator must be able to set up the utility, identify a release, validate input, preview without mutation, run and independently verify output, classify errors, safely stop and recover, and reject a faulty candidate. Preserve a baseline artifact and an independently recorded expected digest, document runtime and dependencies, and write a release note with real compatibility assessment. A deliberate candidate defect must be detected by unchanged contract tests. Demonstrate safe rollback or a documented stop/forward-repair decision if reversal is not valid. Never simulate approval by editing a failing test. A derived report can be regenerated from valid input; do not introduce a database or external API effect here. Use earlier file-writing patterns for safe publication and clear status codes; do not claim full crash durability.

**Suggested temporary artifacts:** source script, tests, configuration example, development README, user guide, runbook, release notes, release checklist, version/artifact record, test plan, evidence log. These are learner-created within a separate practice workspace, not original tree additions. Establish preconditions, postconditions, error semantics and ownership before implementation. Specify exact environment, commands, file locations, expected output and independent digest. Include one normal, one boundary, one invalid, one prepublication failure, one interrupted/uncertain-outcome reasoning scenario, one wrong-artifact scenario and one rejected-candidate scenario. Implement only what you can verify. Use a deterministic test double for the prepublication failure; do not force-kill unrelated processes. Separate observed results from simulated outcomes and untested risks. If a procedure fails in the local rehearsal, correct it, rerun and preserve the prior failure record.

**Implementation milestones:**

1. Write contract and scope; identify operator, reviewer and authorization boundary; choose synthetic fixture and calculate oracle independently.
2. Build or adapt small utility and tests; verify preview and publish behavior; record statuses and safe diagnostics.
3. Write README and user guide; use them to reproduce a run from a fresh directory; record actual environment and dependencies.
4. Write runbook including startup, normal completion, invalid config, operational error, interruption, recovery and escalation; test each applicable branch safely.
5. Preserve versioned baseline and expected artifact identity; create a deliberately faulty candidate in an isolated directory; verify identity and run unchanged contract tests; reject it for the precise reason.
6. Rehearse recovery using baseline and unchanged input; verify actual output; document rollback assumptions and untested risks.
7. Ask an independent learner to execute the documents without author assistance; capture ambiguous steps and revise. If unavailable, record pending independent review rather than claiming success.

**Acceptance and evidence:**

| Gate | Measurable acceptance |
|---|---|
| MP-01 | Exact expected output derived independently; bounded input and explicit status contract |
| MP-02 | Valid preview does not publish; valid run produces exact verified bytes |
| MP-03 | Invalid configuration returns defined non-success and does not replace prior report |
| MP-04 | Controlled publication failure preserves defined state; cleanup and limitations recorded |
| MP-05 | Artifact mismatch blocks execution; verified candidate defect rejected by unchanged oracle |
| MP-06 | Preserved baseline regenerates correct derived result under stated compatibility assumptions |
| MP-07 | Documentation contains executable commands, expected results, stop/escalation and owner |
| MP-08 | Actual environment, test output, compatibility checks, limitations, and approval decision recorded |
| MP-09 | Independent operator rehearsal succeeds or pending review is transparently recorded; unresolved critical documentation issue blocks completion |

**Review and defense:** submit all temporary artifacts, a requirement-to-test matrix, actual command transcript, risk register, release decision and changes from peer feedback. Record resource cleanup (only owned temporary files after evidence retention), tooling and versions; run approved static-analysis tools if available; identify untested platforms. Explain why a valid digest does not prove correctness, what state survives interruption and when rollback is unsafe. Demonstrate one unseen valid fixture and one failure scenario without AI. Suggested local rubric (instructional, not official curriculum approval): correctness 25, documentation 25, safe recovery 25, release evidence 15, independent defense 10. Aim for 80/100 and all safety/correctness critical gates; no score compensates for falsified evidence, an unsafe action, or a wrongly approved candidate. Independent reviewer and formal governance may impose additional requirements.

## 13. Knowledge assessment — answer first, then compare reasoning

| Question | Answer guidance |
|---|---|
| 1. Why is a README an operational interface? | It enables another reader to reproduce setup and verification; incorrect instructions break use. |
| 2. How do a development README and user guide differ? | Contributor setup/testing vs consumer invocation and output contracts. |
| 3. How is a runbook different from an ADR? | The runbook prescribes tested procedures; an ADR records design rationale and consequences. |
| 4. What must be documented before startup? | Authorized scope, environment, artifact identity, config, access, checks and owner. |
| 5. Does `--version` prove the actual artifact is approved? | No; verify exact bytes and approval evidence separately. |
| 6. Why do dependencies matter for releases? | Executable behavior and compatibility can change with the resolved graph. |
| 7. How many hex digits represent a SHA-256 digest? | 256/4 = 64. The digest is not authentication by itself. |
| 8. Why can a digest match for a bad candidate? | It checks correspondence to expected bytes, not semantic correctness. |
| 9. Why must a smoke oracle be independent? | A buggy renderer can reproduce the same wrong expected value otherwise. |
| 10. What does exit 2 mean in the lab? | Validation/usage error; correct the cause rather than blindly retry. |
| 11. Can exit 1 prove no output was written? | No; publication may precede failure. Inspect actual state. |
| 12. Can a successful preview prove publication works? | No; it does not exercise the write boundary. |
| 13. Why is stale output dangerous? | It may belong to a previous run despite the current failure. |
| 14. What is the expected result of `[2,3,5]`? | Count 3, total 10, canonical JSON and LF. Candidate 20 is a 100% relative error. |
| 15. Why preserve baseline artifacts and dependency evidence? | To identify and rehearse a known compatible reversal; rebuilding may differ. |
| 16. When is reverting code insufficient? | Incompatible migrated data or irreversible external effects require reconciliation or forward repair. |
| 17. What is a release checklist gate? | A mandatory evidence requirement whose failure blocks approval, not a score alone. |
| 18. What must escalation include? | Safe identity, commands, expected/actual evidence, effects, actions, uncertainty and responsible role. |
| 19. What triggers documentation maintenance? | Changes to contract, runtime/deps, recovery, ownership or operational findings. |
| 20. What is unverified when the author alone follows the runbook? | Independent reader usability; record peer verification as pending. |

Practice orally: explain how you would recover if the process died after replacement but before final status; how a strict downstream schema affects release approval; and how to handle a missing trusted digest record. Use the concepts, not memorized sentences. Do not change output or state until you can explain why the action is safe.

## 14. AI-assisted coding and documentation verification

An assistant can generate plausible commands, but may invent options, supported versions, dependency locks, output examples, checksums, test successes or rollback guarantees. Treat every suggested action as untrusted until reviewed. Read every proposed change; check exact flags against the actual program, inspect paths and working directories, identify state-changing commands, compare expected values to an independent calculation, and reject destructive steps or unauthorized installations. Never provide real credentials or private logs to an assistant. Do not allow an agent to execute unreviewed release or recovery operations, modify the expected digest record to hide a mismatch, or delete failing tests. Ask it to distinguish actual tool results from hypotheses; reproduce results locally. Compare the changed code and changed tests against the original contract. Keep holdout fixtures that the agent has not seen; do not let it change their oracle. Run the procedure yourself without AI and defend why each step is required.

A useful review drill: ask an assistant to draft a README for your completed independent utility, inspect all commands without executing them, flag unsupported assumptions, then manually run the corrected procedure. Record each correction and the reason. Ask another reader to repeat without access to the conversation. If an agent claims a release passed, require actual status, test counts, output artifacts and exact environment; a verbal assertion is insufficient. Use this as review assistance only after independent design and testing, not as a substitute for engineering competence.

## 15. Completion evidence and mastery gate

Create your own evidence record using approved shared standards when available. A suggested record for this lesson is below; fill actual values, not the example expectations. Preserve version, command, safe fixture, expected/observed status, independent report digest, test results/skips, failure/rollback observations, environment and unresolved checks. Mark each row passed, failed, pending or not applicable with justification. No claim of mastery from reading alone.

| Evidence item | Required record |
|---|---|
| Environment | Python implementation/version, OS, test tools, dependency sources/lock applicability |
| Documentation | README, user guide, runbook, release notes/checklist and version applicability |
| Release identity | Baseline/candidate artifact digest from protected expected record and observed verification |
| Setup/run | Actual commands, statuses, exact output and independent digest |
| Failure | Invalid input preservation, operational error investigation, candidate rejection reason |
| Recovery | Compatibility assumptions, safe baseline selection, before/after state and verification |
| Automated checks | Test count, failures/skips, regression and holdout results; unexecuted tooling |
| Peer review | Reviewer role, ambiguous steps, corrections, rerun; pending if unavailable |
| Safety and limits | Authorized synthetic scope, unknown state stop conditions, residual risks |
| Independent defense | Demonstrate new fixture and recovery reasoning without AI |
| Disposition | Candidate approval/rejection, unresolved gates, learner and reviewer decision |

Completion requires all applicable critical requirements: safe scope, correct behavior, truthful evidence, explicit release identity and reliable recovery decisions. The guided lab's rejected candidate is an expected outcome, not a reason to mark the entire lesson failed. If a baseline gate unexpectedly fails, investigate and correct before declaring practical completion. You must independently write and execute documentation for at least one new utility, handle a failure from the runbook, reject an invalid release and explain limits. Peer rehearsal is a separate evidence requirement; obtain it before claiming independent operator verification. Use actual stage governance and instructor review for formal mastery decisions.

## 16. Key takeaways and downstream dependencies

Operational documentation is a tested contract between a system and its users, maintainers and operators. A release identifies the actual artifact and compatible environment, not only a source label. Integrity, correctness, compatibility, operational verification and approval are different gates. A runbook should identify safe entry conditions, precise actions, observable checks, stop/escalation conditions and accountable ownership. An interrupted operation may already have effects, so inspect state before retry. Rollback is safe only under stated compatibility and state assumptions; verify recovery independently. Maintain docs when code, config, dependencies, risk or responsibility changes. Record failures and unverified checks honestly.

The next scheduled item is `Projects/01-idempotent-batch-job-with-runbook.md`. It integrates validated startup, logging, transactional idempotency, safe file writes, bounded retry/shutdown, measurement, dependency maintenance and operational documentation. This lesson does not implement that project or establish its completion. Later modules own package distribution, enterprise release engineering, deployment automation, advanced test architecture and distributed operations. Complete the independent evidence and obtain applicable review before advancing.
