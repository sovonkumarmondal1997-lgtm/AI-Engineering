# Module 18 — Production Habits for Python Programs: Practice Questions

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** `18-Production-Habits-for-Python-Programs/`  
**Location:** Module root / `practice-questions.md`  
**Scheduled position:** 51/69 category; 17/18 module (supplied generation schedule)  
**Baseline:** CPython 3.13; record actual patch, OS and tool versions.  

## 1. Purpose and method

Use this bank after studying the twelve lessons. The objective is retrieval, prediction, test design, debugging, security review and engineering transfer, not recognition of familiar answers. Begin at [module README](README.md); work in the prerequisite-safe sequence used there and in the [completion gate](completion-gate.md). The original category roadmap lists 01 → 12 → 03, while File 12 requires File 03; the practical question order follows 01 → 03 → 12 without changing the inventory. For integrated cases use the [project brief](Projects/01-idempotent-batch-job-with-runbook.md) and [project orientation](Projects/README.md). The [module roadmap](roadmap-Production-Habits-for-Python-Programs.md) is the next scheduled document; consult it once available.

The bank contains 84 lesson questions (seven per lesson), 12 integrated cases and four independent practical challenges. The six original roadmap retrieval prompts appear in their relevant groups. Difficulty tags: F (foundational), I (intermediate applied), A (advanced within this module, not specialist coverage). Each group progresses through these levels. I01–I12 then mix topics; P01–P04 are independent coding and operational tasks with no full solutions. All data and timing examples are synthetic unless explicitly identified as a local observation. Expected results are not learner execution results.

**Study routine:** Write answers before reading Part IV. For every answer supply mechanism, rationale, one example or counterexample, failure/limitation and evidence that could verify it. For a numerical problem show units, formula and intermediate values. For a test design name the contract, setup, independent oracle, positive/negative assertions, cleanup and expected failure reason. For an operational problem describe initial state, admitted work, committed state, visible output, status, recovery and escalation. Do not treat a matching answer as proof of practical mastery.

1. Attempt F questions from memory, then I questions with personal notes if needed; write your own examples.
2. Attempt A questions and integrated cases before consulting solution guidance. For code-reading predict stdout/stderr/exit first, then run the specimen in an isolated interpreter.
3. Compare with Part IV only after recording your attempt. Correct misconceptions with the associated lesson and repeat after a delay (e.g., one or several days; not a mandatory schedule).
4. Complete the independent practical challenges and explain the implementation and tests aloud, without AI; retain the first attempt. Follow the completion gate for actual assessment, including unseen reviewer tasks and the independent operator.

No real credentials, customer data, external service targets, arbitrary packages, production databases, administrator privileges or destructive actions. Use a new private temporary workspace, synthetic data, bounded test inputs, subprocess timeouts and only owned resources. Never send signals to unrelated processes, delete database sidecars, or use a real outage as an exercise. If a required tool or environment is unavailable, record BLOCKED. Advanced coverage/mutation architecture, fuzzing/property-based frameworks, snapshot infrastructure and CI orchestration belong to M20; advanced profiling M21; asynchronous cancellation M19. This bank includes foundational test selection, a simple coverage interpretation and negative controls where useful, not a replacement for those modules.

## 2. Part I — Lesson retrieval and applied reasoning

Use the linked lesson for remediation, not as a source to copy before attempting the question. For each question keep a written attempt with ID, evidence/trace and a self-review status (NOT RUN, NEEDS REWORK, or READY FOR REVIEW). The status is provisional and does not waive any lesson mastery check.

### L18-01 — [Configuration and environment files](SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md)

**Q01.01 [F]** — What is configuration, and why distinguish it from application logic and mutable business state? Give an example and counterexample.

**Q01.02 [F]** — Compare built-in defaults, TOML, environment variables and a development-only `.env` file. Which are typed at parse time, and which normally require conversion?

**Q01.03 [I]** — A setting accepts integers 1–1000. Test absent, empty, `0`, `1`, `1000`, `1001`, `true`, `1.5` and an overlong string. Which tests distinguish parsing from domain validation?

**Q01.04 [I]** — A developer prints `os.environ` during startup failure to diagnose a missing variable. Identify the asset, trust boundary, exposure route and an alternative diagnosis.

**Q01.05 [I]** — How would you test a loader that must not change `os.environ`, using pytest without leaking state to another test?

**Q01.06 [A]** — A developer uses a permissive dotenv file with interpolation and places an API token in the file. What risks exist, and what policy did File 01 teach?

**Q01.07 [A]** — Design a bounded configuration reader's failure tests: a directory instead of a file, invalid UTF-8, file over 8 KiB, unknown keys and a symlink. Explain why a pre-check is not a universal security boundary.

### L18-03 — [Validation errors and exit codes](SC01-Configuration-Validation-and-Startup/03-validation-errors-and-exit-codes.md)

**Q03.01 [F]** — Distinguish invalid input, operational failure and an unexpected programming defect. Why is a successful process exit not equivalent to business correctness?

**Q03.02 [F]** — What are stdout, stderr and process exit status? Where should a machine-readable result and a safe error diagnostic go?

**Q03.03 [I]** — Predict the output and exit status of specimen C03 below. Why is returning an integer from main alone insufficient?

**Q03.04 [I]** — Why is `assert quantity > 0` unsuitable as the only input validation? Design a regression that would reveal the defect.

**Q03.05 [I]** — Write a test plan for validation of the last record in a manifest. What should happen if earlier records are valid but the last record is malformed?

**Q03.06 [A]** — A broad `except Exception: return 2` handles parser failures, permission errors and accidental TypeError. Explain how this harms recovery and propose a narrower mapping.

**Q03.07 [A]** — A subprocess reports return code 0 and JSON status `failed`. How should its caller respond? Design a bounded caller test.

**Specimen C03 — predict first, run second.** Save only this complete block to a new temporary `specimen.py` and execute with `python specimen.py` in a separate process. It is a small illustrative probe, not a production implementation or a project solution.

```python
def main():
    print("validated")
    return 2

if __name__ == "__main__":
    main()
```

### L18-12 — [Configuration precedence and validated startup](SC01-Configuration-Validation-and-Startup/12-configuration-precedence-and-validated-startup.md)

**Q12.01 [F]** — What precedence should settings use? Explain how a team chooses a policy rather than assuming a universal order.

**Q12.02 [F]** — Distinguish source parsing, merge, final cross-field validation and resource initialization. Why keep an immutable typed snapshot?

**Q12.03 [I]** — Given the project default max_attempts=3, TOML=4, environment=2 and explicit CLI=5, calculate the effective setting with all sources, without CLI, and without file or env. What if environment is empty even with CLI=5?

**Q12.04 [I]** — Final settings base_delay_ms=70, cap_delay_ms=50, attempt_timeout_ms=120, retry_deadline_ms=100. Each is individually in range. Explain the result and how to test it.

**Q12.05 [I]** — Predict specimen C12. Which programming idiom can incorrectly discard a valid shutdown budget of zero?

**Q12.06 [A]** — A preflight dependency check opens a database before validating CLI overrides. Design an order-sensitive test that detects premature initialization even if cleanup later deletes the DB.

**Q12.07 [A]** — A team wants live config updates during a transaction. Explain why this changes the lesson's startup contract and identify issues that require later architecture work.

**Specimen C12 — predict first, run second.** Save only this complete block to a new temporary `specimen.py` and execute with `python specimen.py` in a separate process. It is a small illustrative probe, not a production implementation or a project solution.

```python
budget = 0
print(budget or 2000, 2000 if budget is None else budget)
```

### L18-02 — [Safe and useful logging](SC02-Logging-Observability-and-Metrics/02-safe-and-useful-logging.md)

**Q02.01 [F]** — Explain DEBUG, INFO, WARNING and ERROR with a receipt-processing example. What makes a log actionable?

**Q02.02 [F]** — Describe the route from a named Python logger through LogRecord, filters, handlers and formatter. What can cause duplicate lines?

**Q02.03 [I]** — Predict specimen C02. Why does an ancestor logger at ERROR not by itself stop a propagated INFO record?

**Q02.04 [I]** — A user-supplied field contains a newline and fake ERROR text. Design a test for log injection without using real secrets.

**Q02.05 [I]** — Compare `logger.exception` with `logger.error` in an exception handler. When can a traceback be unsafe?

**Q02.06 [A]** — A handler's stream raises OSError on flush after a receipt commits. What are the business and telemetry consequences? Design a negative test.

**Q02.07 [A]** — One input can cause 50,000 rejected-record messages. Propose a bounded logging policy that remains useful and testable.

**Specimen C02 — predict first, run second.** Save only this complete block to a new temporary `specimen.py` and execute with `python specimen.py` in a separate process. It is a small illustrative probe, not a production implementation or a project solution.

```python
import logging
import sys
root = logging.getLogger()
root.handlers.clear()  # isolated specimen process only
root.setLevel(logging.ERROR)
handler = logging.StreamHandler(sys.stdout)
handler.setLevel(logging.INFO)
handler.setFormatter(logging.Formatter("%(levelname)s:%(message)s"))
root.addHandler(handler)
child = logging.getLogger("practice.child")
child.setLevel(logging.INFO)
child.info("ready")
```

### L18-10 — [Structured logs, correlation IDs and basic metrics](SC02-Logging-Observability-and-Metrics/10-structured-logs-correlation-ids-and-basic-metrics.md)

**Q10.01 [F]** — Distinguish logs, metrics and traces. Why are structured fields useful?

**Q10.02 [F]** — What is a correlation ID not suitable for? Contrast a logical job key and a run ID.

**Q10.03 [I]** — Given planned=8, committed_new=3, replayed=2, failed_unit=1, aborted_unit=0, unknown_unit=1, find unstarted. Why keep unknown separate?

**Q10.04 [I]** — For histogram observations 0.01, 0.02, 0.08, 0.2 seconds with cumulative buckets <=0.02, <=0.1, <=0.5, +Inf, calculate counts, total and mean.

**Q10.05 [I]** — A batch accepts 80 records, rejects 20 and runs for 2 seconds. Calculate processed throughput, accepted throughput and rejection ratio. What is undefined for zero denominator?

**Q10.06 [A]** — A developer stores run_id as a histogram label. Explain cardinality and design a bounded alternative.

**Q10.07 [A]** — How would you verify a structured terminal event despite context leakage, invalid numeric fields or missing diagnostics?

### L18-04 — [Idempotency and repeatable jobs](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md)

**Q04.01 [F]** — What makes a job idempotent? Distinguish it from determinism, duplicate suppression and exactly-once execution.

**Q04.02 [F]** — What is the role of a stable operation key and versioned payload fingerprint? Why not dedupe on fingerprint alone?

**Q04.03 [I]** — Apply receipt-001 quantity 7, replay it, then apply receipt-003 quantity 7, then attempt receipt-001 quantity 8. Predict effects and quantities.

**Q04.04 [I]** — In a transaction, insert a marker, then an effect, then inject failure before commit. What should a new connection see? What changes if failure occurs after commit?

**Q04.05 [I]** — Predict specimen C04. Why is a sqlite3 connection context manager not sufficient as a universal connection-close strategy?

**Q04.06 [A]** — A persisted marker exists with no effect row. Should rerun automatically add the missing effect? Develop a safe triage plan.

**Q04.07 [A]** — Two local writers race to insert the same key. Why is check-then-insert outside a transaction insufficient? What guarantee does the integrated project actually claim?

**Specimen C04 — predict first, run second.** Save only this complete block to a new temporary `specimen.py` and execute with `python specimen.py` in a separate process. It is a small illustrative probe, not a production implementation or a project solution.

```python
import sqlite3
from contextlib import closing
with closing(sqlite3.connect(":memory:", autocommit=True)) as conn:
    conn.execute("CREATE TABLE effects (quantity INTEGER)")
    conn.execute("BEGIN IMMEDIATE")
    conn.execute("INSERT INTO effects VALUES (?)", (7,))
    conn.execute("ROLLBACK")
    print(conn.execute("SELECT count(*) FROM effects").fetchone()[0])
```

### L18-05 — [Safe file writes](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/05-safe-file-writes.md)

**Q05.01 [F]** — Why are atomic visibility and crash durability different? Give an example.

**Q05.02 [F]** — Why avoid direct `open(path, 'w')` for a critical derived report? Describe the safe sequence.

**Q05.03 [I]** — Old report is H2. Stage new H3, then inject a known failure before `os.replace`. What is expected? What if replacement reports an ambiguous outcome?

**Q05.04 [I]** — Predict specimen C05 and explain why this test cannot prove durability.

**Q05.05 [I]** — Design a fault-injection test for short write and flush failure. Which operation must remain real in an integration test?

**Q05.06 [A]** — Two processes read old report and each publish a complete new report. Explain lost updates and metadata/security issues of replace.

**Q05.07 [A]** — A process is killed while staging a temporary file; next start finds `.report-x.tmp` and SQLite sidecars. What is the safe approach?

**Specimen C05 — predict first, run second.** Save only this complete block to a new temporary `specimen.py` and execute with `python specimen.py` in a separate process. It is a small illustrative probe, not a production implementation or a project solution.

```python
import os
from pathlib import Path
from tempfile import TemporaryDirectory
with TemporaryDirectory() as directory:
    target = Path(directory) / "report.txt"
    stage = Path(directory) / "stage.txt"
    target.write_text("old", encoding="utf-8")
    stage.write_text("new", encoding="utf-8")
    os.replace(stage, target)
    print(target.read_text(encoding="utf-8"))
    print(stage.exists())
```

### L18-09 — [Bounded retries, timeouts, backoff and jitter](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/09-bounded-retries-timeouts-backoff-and-jitter.md)

**Q09.01 [F]** — When is retry safe? Give transient, permanent and ambiguous failure examples.

**Q09.02 [F]** — Differentiate connection timeout, read timeout, operation allowance and total deadline. Why does a synchronous wrapper not enforce a hard deadline?

**Q09.03 [I]** — Calculate fixed 25 ms delays and capped exponential upper bounds for five attempts, base 20 ms and cap 70 ms. How many sleeps at most?

**Q09.04 [I]** — Deadline 110 ms, attempt timeout 80 ms. First fails at 65 ms; jitter delay 15 ms. Compute second allowance and decision if success returns at t=110 ms.

**Q09.05 [I]** — HTTP server asks Retry-After 3 seconds; local jitter proposes 0.4s and remaining budget is 2s. What should an applicable HTTP policy do?

**Q09.06 [A]** — Three layers each permit three attempts. What is worst-case downstream attempt count if every call reaches the bottom and fails? How to reduce it?

**Q09.07 [A]** — A test uses real sleep and random jitter, asserts exactly 0.2 seconds and passes only sometimes. Redesign using test doubles and a negative control.

### L18-11 — [Graceful shutdown and recovery from partial failure](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/11-graceful-shutdown-and-recovery-from-partial-failure.md)

**Q11.01 [F]** — What can forced termination bypass? Compare normal exit, handled interruption and OS-level abrupt termination.

**Q11.02 [F]** — What should a Python signal handler do in this module? Explain main-thread behavior and resource ownership.

**Q11.03 [I]** — Stop first observed at t=400 ms, budget 200 ms; second signal t=510. Compute deadline and decision at t=600 before commit.

**Q11.04 [I]** — First receipt committed, stop between units, no prior report. Predict DB and report after stop, `recover-report`, then restart initial batch.

**Q11.05 [I]** — A `KeyboardInterrupt` arrives after marker insert but before commit. Design a controlled exception test and distinguish it from OS signal tests.

**Q11.06 [A]** — A shutdown handler logs, commits and closes a global DB handle while the main loop may be inside a transaction. Explain why this is unsafe and design a better boundary.

**Q11.07 [A]** — After abrupt termination a checkpoint claims two units but only one effect exists. What should recovery do?

### L18-06 — [Profiling and measuring before optimizing](SC04-Performance-Dependencies-and-Release-Operations/06-profiling-and-measuring-before-optimizing.md)

**Q06.01 [F]** — Distinguish duration measurement, benchmarking and profiling. What question does each answer?

**Q06.02 [F]** — Compare `perf_counter`, `process_time` and wall-clock UTC. What can a large gap between elapsed and CPU time suggest?

**Q06.03 [I]** — Illustrative baseline samples (ms): 12,10,14,11,13; candidate: 8,9,7,10,6. Calculate medians, speedup and percent reduction.

**Q06.04 [I]** — A 400-record operation takes 0.2s. Find throughput. A candidate takes 0.1s but drops 10 records. Is it a valid benchmark win?

**Q06.05 [I]** — Explain `ncalls`, `tottime` and `cumtime` in cProfile/pstats. Why can cumulative times overlap?

**Q06.06 [A]** — List-based first-occurrence dedupe is replaced by set membership while preserving order. Why can identical-record workloads regress?

**Q06.07 [A]** — Design a reproducible comparison using timeit and cProfile. What about warm-up, GC and memory?

### L18-07 — [Dependency upgrades and supply-chain awareness](SC04-Performance-Dependencies-and-Release-Operations/07-dependency-upgrades-and-supply-chain-awareness.md)

**Q07.01 [F]** — Define direct dependency, transitive dependency, version constraint, pin and lockfile. Why is an upgrade more than changing one line?

**Q07.02 [F]** — Distinguish artifact hash, provenance, `pip check`, known vulnerability assessment and contract tests.

**Q07.03 [I]** — Baseline A=1.0 requires B>=1,<2; candidate A=1.1 requires B>=2,<3; app pins B==1.5. Can candidate resolve? What is the review path?

**Q07.04 [I]** — Candidate installs and pip check exits 0, but app contract tests fail because a transitive package changes return type. What should the release decision be?

**Q07.05 [I]** — A scanner reports zero known vulnerabilities. List limitations and a test/evidence plan for a synthetic offline environment.

**Q07.06 [A]** — An urgent advisory recommends upgrade but new version requires a schema migration. Define rollback trigger and decision criteria.

**Q07.07 [A]** — An AI-generated change adds an unfamiliar package and broadens a lockfile to allow latest versions. Review it as a supply-chain risk.

### L18-08 — [READMEs, runbooks and release basics](SC04-Performance-Dependencies-and-Release-Operations/08-readmes-runbooks-and-release-basics.md)

**Q08.01 [F]** — Differentiate development README, user guide, operational runbook, release notes and checklist.

**Q08.02 [F]** — What makes an operational instruction actionable rather than descriptive? Give an example.

**Q08.03 [I]** — A candidate has correct SHA-256 but returns incorrect total 20 instead of 10. What does integrity verification establish, and what is the release decision?

**Q08.04 [I]** — An invalid configuration causes exit 2. Runbook says delete DB and retry. Identify the hazard and replace it with decision steps.

**Q08.05 [I]** — A report is stale but DB verified. What evidence should independent operator record before and after recovery?

**Q08.06 [A]** — Release rollback replaces code but database schema has changed. Explain why old code restoration may not restore service correctness.

**Q08.07 [A]** — A CI job runs lint, pytest and pip check; tests skip all recovery scenarios. Can you approve release? Design a foundational quality gate.

## 3. Part II — Integrated engineering cases

Use the exact receipt project contract, including `job_markers`, `receipt_effects`, fixed report schema and project-specific statuses 0/1/2/3. Where H0/H1/H2/H3 appear they mean the canonical report identities defined in the project, not actual observed files. Write a table of expected states before testing. The cases are practice, not new acceptance IDs or a second project specification. Some are novel combinations of existing rules.

Traceability: A18-01 (I01/I09); A18-02 (I02); A18-03 (I02); A18-04 (I03); A18-05 (I04); A18-06 (I03/I04/I07); A18-07 (I05); A18-08 (I06/I07/I08/I09); A18-09 (I10/P04 and the actual independent operator rehearsal). I11/I12 support evidence review across the gates. Refer to the completion gate for the full acceptance procedure.

**I01 [SC01; A18-01]** — The project is run on a fresh workspace with 99 valid receipts followed by a Boolean quantity on the last one. An operator supplies `--max-attempts 3` but `BATCH_MAX_ATTEMPTS` is empty. Which failures matter and what state is allowed? Design two separate tests so one failure cannot mask the other.

**I02 [SC03; A18-02/03]** — Initial fixture creates 001=7 and 002=5. Then a valid manifest contains 003=7 followed by 001=8 followed by 004=2. Predict exit, exact keys, total and report. Explain why an all-or-nothing manifest assumption is wrong.

**I03 [SC03; A18-04/06]** — On fresh initial batch, inject after effect insert for second receipt but before commit. Predict state and exit, then rerun same valid manifest. Which oracle proves rollback rather than just an exception?

**I04 [SC03; A18-05/06]** — Start H2, extension replays 001 and commits 003. Known no-effect replace failure. Predict report bytes, DB, exit, cleanup and recovery. Would reapplying only the new receipt with a different key be correct?

**I05 [SC03; A18-07]** — Project preflight policy: 3 attempts, timeout 80 ms, deadline 150 ms, base 20 ms, cap 50 ms. First fails at t=55, jitter 12; second fails after 45 ms, jitter 30. Compute timeline and third allowance. What if third returns at t=150?

**I06 [SC02; A18-08]** — Four planned units: first replay, second commits after two transient attempts and then success, third fails permanently, fourth unstarted. Assume first preflight one attempt and third one; compute counts, retries and publication state.

**I07 [SC03; A18-06/08]** — After first unit commit, stop observed before next admission. Compare report-only recovery vs finishing the initial manifest. What should the recovery metric partition report?

**I08 [SC01/02/03; A18-08]** — Both initial units commit, report replaces successfully, stdout flush fails. Predict business state, return status and consumer interpretation. Which specific fault injection reveals a dangerous replay loop?

**I09 [SC01/02/03; A18-01/08]** — Threat-model a private workspace with untrusted manifest and log consumer. Consider SQL injection, duplicate JSON keys, oversized input, symlink and secret sentinel. Identify controls and residual risk.

**I10 [SC04; A18-09]** — A release reviewer sees 60 tests collected, 56 passed, 4 skipped (including recovery) and an unexecuted security scanner. CI is green and score 90/100. Decide completion disposition.

**I11 [SC04; A18-09]** — A benchmark report claims 4x speedup but includes no raw samples, candidate silently changes order and profile timings are compared with unprofiled baseline. How would you audit and reproduce?

**I12 [All SC; A18-01–09]** — An AI proposes replacing all DB writes with mocks in acceptance tests, catches BaseException as retryable, removes three failure tests and changes expected H2 to match new report. How do you respond and defend an independent correction?

## 4. Part III — Independent coding and engineering challenges (no complete solutions)

These are additional bounded practice variants, not a rewrite of the receipt project. Preserve its original requirements and separate practice code from the assessed baseline. You must design the solution and test oracles independently. The final unseen transfer task is selected by the reviewer; these public challenges are not holdouts.

### Shared execution and evidence contract (applies to P01–P04)

**Prerequisites/tools:** Read the linked lessons, understand exceptions, context managers, pytest fixtures and the relevant project contract. Use CPython 3.13, the approved isolated environment and pytest only if installed from approved artifacts. No new curriculum files are introduced: create disposable learner-owned `practice-pNN/` with `specimen.py`, `test_specimen.py` and `evidence.md` only when needed. For project-derived work make a reviewed disposable branch/copy and keep its original tests and fixtures. Use fixed local paths, no network, no real secrets. Each test uses `tmp_path` for mutable state and `monkeypatch` only at the controlled seam. Write expected behavior before implementing. Run `python -m pytest --collect-only -q` and `python -m pytest -q -ra` from the owned test directory; use `python -O specimen.py` for explicit-validation probes where appropriate. Record actual collected, passed, failed, errors and skips, not invented counts. If static analysis is available and approved, record tool and results; otherwise label NOT RUN. Retain exact interpreter, platform, tool versions, revision, fixture data and command statuses. Never claim cross-platform support without actual runs.

**Progressive procedure:** Decompose into pure contract and side-effect adapters, define an independent oracle, implement, run one positive trace, add boundary/invalid/fault cases, reproduce a deliberately introduced defect in a disposable copy, restore and rerun full tests. Document resource ownership, cleanup, recovery and remaining risk. Consult only graduated hints after your initial attempt. Use exceptions for invalid input, not assert-only checks; preserve original fault and safe public diagnostic. A failing test must fail for the intended reason, not a missing import. Never suppress a failure or remove a test to obtain a green result. Deliver source/tests, before/after evidence, failure reproduction, minimal patch, full regression and your own explanation. Stop if workspace ownership or tool availability cannot be verified.

### P01 — Startup and safe diagnostics adapter

**Level:** Intermediate; L18-01/03/12/02/10; A18-01/08 transfer. **Purpose:** implement a small independent settings resolver and safe structured diagnostic for a synthetic preview utility. No business processing. Input mapping `limit` accepts integer 1–50; default 10, optional typed TOML value, text environment value `PREVIEW_LIMIT`, explicit CLI `--limit` with ASCII decimal format (no leading zeros, signs or whitespace). Every supplied layer must be valid; unknown TOML/PREVIEW_ keys rejected. Missing uses lower layer, empty invalid. Optional `log_level` fixed INFO or WARNING, default INFO (TOML only). TOML <=4096 bytes, private regular file, no symlinks, unknown types or keys. Output valid snapshot `{"limit":15,"source":"cli","log_level":"INFO"}` for default 10, file 12, env 14, CLI 15. Invalid empty env even with CLI 15: exit 2, no resource-admission callback; operational read failure for present config is treated as invalid under this exercise policy. Output one JSON result on success, fixed safe reason to stderr on failure. Diagnostic contains event, severity and generated run ID, never raw data or environment. Do not copy a full loader from the lesson.

**Interface and constraints:** Design `resolve(file_values, env, cli)` -> immutable typed result/provenance, plus a bounded file adapter and `main` exit mapping. Inject an admission spy rather than actually opening a DB. Explicitly reject Boolean in typed layer. Input mapping has bounded known keys; test overlong text before conversion. `DEMO_SECRET_SENTINEL` unrelated to PREVIEW_ is ignored. Do not dump config to logs. No production credential, no implicit dotenv. Use CLI as explicit only; missing flag must preserve lower source.

**Activities and tests:** Create table of precedence combinations, equality bounds 1/50 and invalid 0/51, absent/empty, malformed TOML, duplicate TOML keys, wrong type, unknown field, unreadable file (inject exception rather than changing real permissions), shadowed invalid input, overlong file and sentinel. Run actual subprocess normal/optimized for invalid input. Verify one successful callback and none on failure, parsed output and status, real intended diagnostic and sentinel absence. Seed defect `value or default` or remove validation of a shadowed layer; retain failing regression then repair. Cleanup owned temp config and test artifacts; rerun corrected valid case. Do not claim the trusted workspace policy protects against hostile races.

**Hints (in order):** 1. Distinguish absent from supplied invalid before conversion. 2. Separate source parser from final result. 3. Add admission spy and actual stream assertions at CLI boundary. **Acceptance:** all enumerated outcomes, no callback on invalid input, exact provenance, stable exit/status, no sentinel, bounded input and no mutation of injected mapping. Explain why a clean parse does not guarantee valid configuration. No full implementation is provided.

### P02 — Transactional effects and recoverable derived report

**Level:** Intermediate/advanced; L18-04/05/11; A18-02–06 transfer. **Purpose:** implement a minimal separate SQLite practice ledger for synthetic credits with per-unit marker/effect transaction, stable key and derived report. Use single owner, private workspace, SQLite explicit SQL transactions with `autocommit=True`, foreign keys enabled/verified per connection, parameterized values. Key `credit-a` amount 4; `credit-b` amount 6; valid keys fixed allowlist a/b/c (`credit-c` new key), integer amount 1–20, Boolean invalid. Store at most three effects, versioned canonical payload fingerprint using `credit-v1:<amount>`, compare actual amount too. New commits both rows, same key/same amount no-op, changed amount conflict. Return statuses 0 success, 2 invalid/conflict, 1 operational failure; stop extension optional in this practice, not in original project. Derived UTF-8 report exact sorted JSON keys, compact separators and LF, object `{"count":2,"total":10}` after first two; after adding `credit-c` amount 4 expected `{"count":3,"total":14}` plus LF. Limit report to 128 bytes, render before staging; safe same-directory publication, fsync/close/replace, owned temp cleanup. Known no-effect pre-replace failure preserves previous bytes. Unknown outcome requires inspection. Report-only recovery requires verified existing DB and zero writes to receipt state. Input limit three units; stop at first failure.

**Interface/design:** Separate apply(key,amount), render(snapshot), publish(bytes), recover(); define exception contracts and CLI or callable boundary with status documented. No full repository required. Design schema constraints, unique pairs, verified stored amount/digest and persistent consistency. No in-memory-only dedupe. Use bounded finite lock wait; no retry of writes. A fail seam after marker/after effect must be inside transaction; pre-replace fault outside committed DB. Create only fixed paths in trusted directory and close handles even on test errors.

**Independent verification:** fresh valid commit, replay in reopened connection, distinct keys same amount, conflicting amount, invalid Boolean and bounds, pre-commit failures after each insertion, old report preservation on known replace failure, exact report-only recovery and repeat, no new effects on recovery, invalid stored pair rejected (synthetic fixture only), real DB/file operation not fully mocked. Compare independent SQL row sets and bytes (including LF), statuses and owned temp inventory. Use narrow fault injection and `tmp_path`; test stale report separately from missing DB. Seed a defect by moving marker outside transaction or bypassing conflict check in disposable copy, reproduce specific row mismatch/incorrect acceptance, restore. Do not delete DB or SQLite sidecars to recover. For unexpected state preserve evidence and escalate. **Hints:** 1. Treat DB as authority. 2. Write the state table before code. 3. Distinguish transaction scope from publication boundary. **Acceptance:** each specified case independently checked; exact totals and rows, rollback of failed unit, old report unchanged on known failure and safe recovery without duplicate effects. Explain why atomic replace is not a distributed transaction and does not establish power-loss durability.

### P03 — Deterministic retry and cooperative stop controller

**Level:** Advanced within local scope; L18-09/11/10; A18-07/08 transfer. **Purpose:** build a pure controller around a harmless simulated read-only preflight, not a network client. Policy: attempts 1–4 including first, attempt allowance 1–100 ms, overall deadline 1–300 ms, base 10 ms, cap 40 ms, attempt allowance <= deadline. All integer values, reject bool, no unbounded retry. Transient exception is the only retryable type; permanent error stops. Use injected monotonic millisecond clock/sleep/jitter/stop predicate, convert units only if needed at API boundary. Compute upper bound `min(cap, base * 2**(failed_attempt-1))`; select fixed injected sample within interval. At deadline or later, late success fails. No final sleep; no delay >= remaining; stop before next work and after return/wait. Preserve last cause; cancellation non-success. Metrics: actual attempts and waits, terminal reason; no sensitive fields. No hard interrupt guarantee.

**Inputs/output:** Script operation results (transient after 25 ms; success after 15 ms) with first jitter 5 ms, deadline 80 ms, allowance 40 ms: calls start 0 and 30; completion 45 ms; two attempts, one wait; expected result success. For exact boundary, first fails 25 and waits 5, second takes 50 (ignores allowance) → elapsed 80 and fail. Interface `execute(operation, policy, clock, sleeper, jitter, stopped)` returns result or documented failure with sanitized reason at caller; require valid injected samples and nondecreasing clock. A stop during wait disallows next call. Use fake time, no actual sleeps or signals required. Bounded parent subprocess timeout if invoking CLI.

**Tests and debugging:** transient-success, permanent first, exhaustion, invalid policy endpoints and bool, zero delay, capped bounds, decreasing remaining allowance, delay exactly remaining, exact late return, oversleep, cancellation before first/during wait/after call, invalid jitter/clock, last cause, no attempts after stop. Assert call list and time allowance independently, not controller-generated trace alone; test cleanup via fake adapter's owned context. Seed off-by-one final wait or accept result at deadline; ensure targeted test fails then restore. **Hints:** 1. Compute deadline once. 2. Check before and after every blocking boundary. 3. Derive remaining time independently and do not retry cancellation. **Acceptance:** actual deterministic traces match expected schedule and no unbounded path; no real network, no unsafe replay. Explain why an uncooperative operation can still overrun.

### P04 — Correctness-preserving optimization and release/runbook review

**Level:** Advanced local integrated transfer; L18-06/07/08 plus all SC; A18-09 preparation. **Purpose:** independently implement two pure first-occurrence transformations and prepare a versioned release/recovery packet for one. Input list of integers 0–999, max 2000 records, reject bool, invalid range and excessive input; output list with original first occurrence order, no mutation. Example `[3,1,3,2,1]` -> `[3,1,2]`, empty -> `[]`. Choose list membership baseline and candidate preserving order; compare using independent expected values, not sorting or candidate-derived oracle. No runtime dependency. Dependency review uses fictional A/B version graph from Q07.03; no arbitrary installation. Record resolved hypothetical graph vs actual tools and version identity separately. Build a small owned workspace with two candidate source copies, exact artifact hashes and an independent smoke test. Do not present unsigned manifest as authenticated provenance.

**Measurement and verification:** representative bounded unique-ish (e.g. range(1000)), mixed (deterministic repeated modulo pattern), identical, empty and boundary 2000; repeated unprofiled perf_counter or timeit samples, warm both, alternate order, record raw samples and median/range, speedup and reduction; profile one representative input with `python -m cProfile -s cumulative specimen.py` separately after writing a bounded entry point. No fixed speedup criterion. Explain memory complexity theoretically, not advanced profiling. Test order, invalid types/ranges/length, input unchanged, compare independent expected values and actual output for each workload. Seed sorted-output defect and demonstrate regression before restore. Document test collection; if 18 of 24 statements covered, compute 75% and explain why not sufficient (no actual coverage tool required for this arithmetic). A modified file should fail expected digest; a valid-hash wrong output should fail smoke. Do not weaken tests or benchmarks to achieve faster result.

**Runbook and deliverables:** write setup, exact CLI or callable invocation, expected output/status, artifact identity, release decision, risks, recovery/rollback trigger and evidence record. Preserve baseline and rehearse restoring baseline artifact in a fresh owned workspace with independent result check; if persistent data schema exists, do not claim rollback without compatibility evidence. Ask independent peer to follow instructions if available; otherwise mark independent operator NOT RUN. Record actual tool versions, dependency approval/audit status (NOT RUN if unavailable), timing limitations and no production claim. **Hints:** 1. Test equal semantics before timing. 2. Separate profile from benchmark. 3. Integrity check is only one gate. **Acceptance:** correct output for all fixtures, repeated raw evidence with no fabricated gain, candidate rejection on deliberate defect, reproducible documentation and verified restoration of baseline result. Explain adopt/defer/reject decision with trade-offs. This rehearsal does not replace A18-09 for the actual receipt project.

## 5. Part IV — Answer guidance (open after independent attempt)

Stop here if you have not attempted Parts I and II. Guidance is conceptual and expected-state reasoning, not a complete coding solution. For practical challenges use the contracts, graduated hints and acceptance checks; implementation and test code remain yours. A different answer is acceptable if it follows the same explicit contract, is technically correct, states its limits and is supported by independent evidence. Do not compare an actual test result with a generated expectation without checking the initial state and revision.

### Answers — L18-01

**Q01.01:** Configuration selects behavior without rewriting the program, such as a log level or input limit. Code implements the behavior; a committed receipt is state, not configuration. Externalizing a secret into a file does not itself make it safe. Verify that changing a permitted setting changes only its documented behavior.

**Q01.02:** TOML has typed values; OS environment values are strings. Defaults may already be typed. A dotenv parser returns text or missing values according to its contract; it is not a secret store. Parse and validate each source; do not let a loader silently mutate process-global environment.

**Q01.03:** Absence may use a declared default; empty is supplied invalid data under this contract. The two endpoints pass; 0 and 1001 fail the range. Boolean/fractional text must not pass integer validation. Bound text length before conversion. Include the supplied wrong TOML Boolean separately because Python bool is an int subclass. Assert a stable error reason and no side effects.

**Q01.04:** Credentials and unrelated process settings are assets. The diagnostic crosses from process memory to log readers and sinks. Log a fixed setting name and reason, not values or complete mappings. Test with a synthetic sentinel, verify a real diagnostic occurred, and confirm absence across stdout/stderr and exception rendering.

**Q01.05:** Use injected mappings for most tests; for integration use monkeypatch.setenv/delenv and a copied before/after mapping in the controlled test. Use tmp_path for files. Assert exact returned settings and source identities, not only that nothing raised; verify environment restored after fixture teardown. No actual secret or global env clearing.

**Q01.06:** Interpolation can import unexpected values; untracked parser permissiveness can hide mistakes. File 01 uses explicit development-only dotenv input, no interpolation, allowlisted keys and environment-only APP_TOKEN. Reject token keys in dotenv rather than simply redacting them. This is a chosen lab policy; production secret retrieval belongs to approved infrastructure.

**Q01.07:** Assert no successful load and no mutable resource acquisition for unsupported inputs; decide allowed symlink policy explicitly and use a private trusted directory. Read at most limit+1 before parsing. A check followed by open can race in a hostile directory; exclusive workspace ownership limits the model rather than solving all races.

### Answers — L18-03

**Q03.01:** Invalid input violates the documented contract; operational failure prevents correct execution despite valid request; a defect is incorrect implementation. The lesson's CLI maps success to 0, operational failure to 1 and invalid input to 2. A process can exit 0 with wrong results; verify an independent business oracle.

**Q03.02:** Use stdout for the result contract, stderr for operational diagnostics, exit status for machine-level outcome. Avoid mixing debug output into result JSON. A caller checks all three and handles missing or invalid output; exit codes are application-specific beyond common conventions.

**Q03.03:** The script prints `validated` followed by LF to stdout, no stderr, and exits 0 because the returned integer is ignored. `raise SystemExit(main())` would propagate 2. Subprocess tests should assert both streams and the actual return code, not just a function return.

**Q03.04:** Assertions can be removed with optimized execution. Use explicit validation and a documented exception. Run the same invalid fixture under normal Python and `python -O`, checking actual rejection and unchanged persistent state; a test for an import failure would not establish this.

**Q03.05:** Under the project contract entire manifest validation precedes business effects. Use fresh and previously populated fixtures; reject exit 2, no new DB or report in fresh case, no changes to existing row sets/report bytes otherwise. A mock of store opening may support but not replace actual filesystem/DB checks.

**Q03.06:** It confuses invalid requests with infrastructure and defects. Catch expected parsing/domain exceptions at appropriate boundaries, map known storage failures to operational status, retain internal causes safely; unexpected defects should not become normal validation outcomes. Add controlled fault tests for each class and no false success.

**Q03.07:** Treat contradictory status as a contract failure, preserve evidence, avoid automatic replay of ambiguous effects and inspect state. Use sys.executable, argument list, shell=False, explicit cwd/env, timeout, and actual stdout/stderr. Distinguish parent timeout from child return code and avoid leaking private environment.

### Answers — L18-12

**Q12.01:** The project specifies defaults < TOML < injected environment < explicit CLI. Document why operator overrides win and how provenance is shown. File 01 additionally has an explicitly enabled local dotenv layer, not implicit project behavior. Other applications may choose different policies; tests must follow their contracts.

**Q12.02:** Parse supplied data and reject invalid representations, merge valid layers according to precedence, check final relationships, then use validated settings for dependency checks and resources. A frozen snapshot prevents accidental reassignment of fields (not deep immutability of arbitrary nested objects). No side effect should depend on partially validated settings.

**Q12.03:** Results 5 CLI, 2 environment, 3 default respectively. Empty supplied env is invalid even if shadowed, per project policy. Record source and effective value without raw environment data. Contrast this with an application that explicitly validates only the winning layer; do not mix the policies.

**Q12.04:** Two cross-field invariants fail: base <= cap and attempt timeout <= deadline. Exit 2 before mutable work; no attempt to repair values silently. Parametrize each failure independently and a combined failure, plus equality boundaries that pass. Verify resource acquisition was not attempted.

**Q12.05:** The output is `2000 0` because zero is falsey and `or` uses the default. The second expression distinguishes None from supplied zero. This does not validate the value; explicit validation still must follow. Test zero, absent, and invalid empty separately.

**Q12.06:** Inject a spy at the resource seam to record calls, feed invalid final configuration and assert no call. Also test real persistent paths and rows to verify absence/unchanged state; deletion can mask attempted writes so both forms of evidence matter. A successful valid case establishes spy is effective.

**Q12.07:** A unit might observe inconsistent retry, logging and resource settings mid-flight. Keep an immutable versioned snapshot for the invocation in current scope. Live reload would need atomic publication of validated snapshots, explicit in-flight behavior, authorization, observability and concurrency semantics; defer comprehensive concurrent design.

### Answers — L18-02

**Q02.01:** Debug supports diagnosis, info routine progress, warning recoverable abnormal conditions, error failure requiring attention. Record stable event, severity, safe context and what happened; avoid raw inputs. A retry warning is not necessarily a failed job; a routine replay is not an error.

**Q02.02:** Origin logger's effective level decides creation; originating logger filters may reject; records route to handlers, with handler levels/filters and formatting. Propagation sends records to ancestor handlers, not reapplying ancestor logger levels/filters. A child handler plus ancestor handler may emit twice; configure at app boundary.

**Q02.03:** It prints `INFO:ready` once. Child effective level is INFO; the root handler accepts INFO. Propagation passes to ancestor handlers without rechecking ancestor logger level. This assumes the exact isolated logger setup in the specimen. Set handler threshold or appropriate propagation policy to enforce sink policy.

**Q02.04:** Use synthetic text with newline, control characters and an obvious sentinel. Assert structured parsing or safe escaping and one intended event per line; assert the fixed event/severity is authentic from app policy, no fabricated second event, and no sentinel if the field is prohibited. Parameterized formatting alone does not sanitize newlines.

**Q02.05:** `exception` normally adds exception traceback information; `error` normally does not unless exc_info is enabled. Tracebacks may contain paths, exception strings or sensitive data; public diagnostics should use fixed reasons and restricted fields. In trusted synthetic debugging, detailed traces can help; do not claim formatter redaction covers every sink.

**Q02.06:** Diagnostic delivery can fail without undoing the commit. Do not rerun the business unit to obtain logs. Define best-effort behavior and preserve status where possible; inject failing write/flush only in an owned stream, verify committed rows independently and absence of duplicate effects; record unverified telemetry.

**Q02.07:** Bound input and diagnostic volume, emit first N fixed reasons plus aggregate counts, maintain accurate metrics and terminal summary, define severity and maximum line length. Test boundary N-1/N/N+1 and sink failure. Log suppression must not hide business failure or falsely claim every event was delivered.

### Answers — L18-10

**Q10.01:** Logs explain individual events; metrics aggregate operational measurements; traces connect work across spans. A fixed JSON schema enables parsing and filtering. A correlation ID links records but does not create distributed spans; metrics do not independently prove business correctness.

**Q10.02:** A run ID associates events for one execution; it is not authorization, a secret, an idempotency key or a metric label with bounded cardinality. Stable job keys survive retry/restart. Run IDs should change across invocations; do not use one to replace durable intent identity.

**Q10.03:** unstarted=8−3−2−1−0−1=1. Unknown is a genuinely unobserved outcome, not a failed or committed assertion. Reconcile independently; mislabeling it can cause incorrect retries or counts. Assert nonnegative partition and actual persisted state.

**Q10.04:** Counts 2,3,4,4; count 4; sum 0.31 seconds; mean 0.0775 seconds. Boundary 0.02 belongs to <=0.02; noncumulative buckets would instead be 2,1,1,0. State the format and avoid exact percentile claims from these coarse buckets.

**Q10.05:** Processed 50 records/s, accepted 40 records/s, rejection ratio 20/100=20%. Zero duration or zero attempted records makes the respective rate/ratio undefined; choose documented null or absence, not invented zero. Distinguish attempted from successful throughput.

**Q10.06:** Each new run creates a label value, multiplying series and storage. Use a small fixed operation/outcome domain for aggregated metrics, keep unique IDs in logs; inspect emitted metric schema and many synthetic run IDs, assert series keys remain bounded. Retain privacy controls for logs.

**Q10.07:** Use nested context binding/reset with token and finally; test a later run gets its own ID. Require UTC timestamp, fixed enum, finite nonnegative duration and non-Boolean integer counters. Parse JSON strictly, assert positive terminal event and no secret, reconcile independent DB state. Inject sink failure and document delivery limits.

### Answers — L18-04

**Q04.01:** Reapplying the same logical intent does not create an additional business effect under the stated contract. Deterministic code can still increment state twice; duplicate suppression needs durable identity and correct boundaries. Multiple executions can happen even with one effect; no distributed exactly-once guarantee follows.

**Q04.02:** Key represents intent; fingerprint detects payload mismatch for that key, not authority or authenticity. Two distinct purchases/receipts can have identical payloads. Compare actual quantity as well as digest. Never create a new key simply to bypass a conflict.

**Q04.03:** First creates one effect 7, replay adds none, distinct key adds 7, conflict adds none and is rejected. Final keys 001/003, count 2, total 14. Key and quantity both matter. For project conflict status is 2; verify exact rows rather than totals alone.

**Q04.04:** Before commit successful rollback leaves neither row for the unit; previously committed units unchanged. After commit both should be present under local contract, even if reporting fails. An unknown commit outcome requires fresh verified inspection rather than assuming rollback. Assert paired row sets, not only counts.

**Q04.05:** It prints `0`. Explicit SQL rollback removes insertion with autocommit=True; conn.commit()/rollback() methods have no effect in that mode. Transaction contexts govern commit/rollback under their mode, not handle closure. Use explicit close or closing context and verify cleanup separately.

**Q04.06:** No under this contract: state is inconsistent. Stop, preserve evidence, check schema, foreign keys, exact rows and digest using authorized read-only inspection. Do not guess intent, delete rows or recreate DB. Escalate for a reviewed repair procedure; tests deliberately construct corrupt fixture only.

**Q04.07:** Both can observe absence; uniqueness and atomic transaction with appropriate locking are needed. On contention classify failure and do not blindly retry DB writes. Project requires one owner at a time; lesson discusses controlled local contention but no general concurrent-writer guarantee. Test supported scope and document limits.

### Answers — L18-05

**Q05.01:** Atomic visibility concerns whether readers see complete old or new name content. Durability concerns whether committed data survives a crash/power loss. Replace can succeed yet directory metadata may not be durable; file flush/sync and platform support matter. Do not claim hardware guarantees from a successful local test.

**Q05.02:** Opening with w truncates before full content is available. Render and validate bytes, secure same-directory temp, write/check length, flush, fsync, close, replace, optionally synchronize directory when supported and required. Own temp cleanup on known pre-replace failure. This is not a DB transaction.

**Q05.03:** Known no-effect failure preserves exact H2 and removes only owned temp; committed DB may contain H3. Ambiguous outcome means inspect destination and DB; cannot assert H2 or delete destination blindly. Record failure and recover or escalate under verified state.

**Q05.04:** It prints `new` and `False`: replace moved staged name to target. This is a controlled same-directory local visibility example, not fsync, power failure, metadata preservation, or concurrent isolation. Test actual bytes and failure behavior separately.

**Q05.05:** Inject writer fault narrowly; assert prior output bytes unchanged, owned temp cleaned, safe error and no replace attempt. For successful publication use real filesystem replace, not a mock that only records calls. Use tmp_path, capture before/after directory inventory and check file handle closure.

**Q05.06:** Atomic name replacement does not merge updates or lock writers. Last publisher can overwrite prior logical update; old file permissions/ownership may differ from new temp. Restrict project to trusted single owner, check target type and symlink policy, document metadata assumptions. Do not infer adversarial race protection.

**Q05.07:** Establish exclusive ownership, verify DB state, inspect only known lab-owned orphan staging files and apply approved cleanup. Never delete SQLite sidecars or all temp files indiscriminately. Regenerate derived report from verified state and record orphan/unknown outcome; no cleanup after forced termination is assured.

### Answers — L18-09

**Q09.01:** Retry only classified transient failure with safe replay semantics, bounded attempts/time and remaining budget. Validation/auth errors are normally permanent for same request. Timeout after remote write is ambiguous; reconcile or use supported idempotency rather than repeat blindly. Project retries only preflight, never entire transaction.

**Q09.02:** Connection covers establishment, read timeout generally applies to waiting for data per library contract, operation allowance bounds one call if honored, deadline spans attempts and waits. A blocking operation ignoring allowance can overrun; check late return, document cooperative limits and bound external test harness.

**Q09.03:** Four waits at most; fixed 25+25+25+25=100 ms. Backoff bounds 20,40,70,70 total 200 ms; full jitter chooses in [0,bound] for each. No sleep after final failure. Theoretical bound excludes operation time and deadline truncation.

**Q09.04:** Next start 80 ms, remaining 30 ms, allowance 30 ms. At exact deadline return is rejected under project contract. If selected delay >=45 ms after first failure, do not sleep/attempt. Use fake clock and separate expected timeline.

**Q09.05:** Respect the server minimum where policy honors Retry-After; cannot wait 3s within 2s, so stop/defer rather than retry early. Numeric seconds/date need validation and date conversion uses wall clock; measure deadline with monotonic clock. The integrated offline project does not use HTTP or this header.

**Q09.06:** 3×3×3=27 bottom calls for one top-level request. Restrict retry ownership, apply bounded budget and classify safe failures; instrument calls and waits, ensure permanent error not amplified. This is a simplified worst-case model, not actual fleet measurements.

**Q09.07:** Inject monotonic clock, sleeper advancing fake time, fixed jitter and scripted operation. Verify attempt count, timeout allowances, exact schedule, deadline, cancellation before/after wait, permanent error and exhaustion; mutate boundary or final sleep in disposable copy, ensure intended test fails. Real latency tests separate and tolerance-based.

### Answers — L18-11

**Q11.01:** Forced kill or power loss can bypass Python finally, context cleanup, atexit, log delivery and pending file flush. Graceful stop is cooperative and reaches safe boundaries; durable committed state and reconciliation protect recovery, not finalizers alone. Platform signal support differs.

**Q11.02:** Python signal handlers run in main thread of main interpreter at later execution points; registration is restricted. Request stop with simple flag, no blocking I/O/locks/SQL. Main control flow checks flag and owns cleanup; restore handlers in finally when possible. Do not assume Windows behavior matches POSIX.

**Q11.03:** Deadline 600 ms; repeated signal does not extend it. At expiry before commit roll back active unit, no new work and return 3 if handled under project. A blocking call can exceed deadline; do not claim forced interruption.

**Q11.04:** After stop: 1 marker/effect, total 7, no report, exit 3. Recovery only: H1 with same state, exit 0. Rerun manifest: replay first, commit second, H2 total 12, exit 0. Recovery of derived report is not completion of all input.

**Q11.05:** Inject KeyboardInterrupt at a safe test seam; rollback active transaction, close resource, preserve earlier commits, no report published from incomplete run, status 3 when handled. Test in disposable fixtures; actual supported signals only isolated child with bounded wait/cleanup and reviewer authorization, never target unrelated processes.

**Q11.06:** Handler may interrupt inconsistent state, reenter locks or use handle owned elsewhere. Handler requests stop; main loop stops admitting work, checks remaining budget before commit, rolls back or completes bounded work, releases resources then reports. Test flag at each boundary and restoration, no new work after observed stop.

**Q11.07:** Reject inconsistent state; checkpoint and effect must be committed together. Inspect verified persistent row sets and schema, preserve evidence and escalate. Never skip work based solely on index file or reset DB to make test green; use real atomic marker/effect transaction and controlled failure tests.

### Answers — L18-06

**Q06.01:** A duration is elapsed time for one execution; benchmark compares representative equivalent workloads under controlled repeated conditions; profile shows execution distribution/call costs to locate bottlenecks. Profiling adds overhead and is not the unprofiled comparison. State objective and correctness guardrail first.

**Q06.02:** perf_counter is monotonic elapsed duration including waiting; process_time is process CPU time excluding sleep; UTC is event timestamp not reliable elapsed clock. Gap suggests waiting, I/O or scheduling but does not identify cause alone. Use profile or controlled investigation; concurrent work changes interpretation.

**Q06.03:** Medians 12 and 8 ms. Speedup 12/8=1.5x; reduction (12−8)/12=33.33%; not 50% duration reduction. Ranges 10–14 and 6–10. Numbers are supplied hypothetical data, not measured hardware performance; retain raw samples and environment.

**Q06.04:** Baseline 2000 records/s. Candidate appears faster but violates equal output contract; reject until correct. Use independent expected output order, content and counts; compare same bounded workload and actual timed scope, not just rate.

**Q06.05:** ncalls counts calls (recursive notation may show total/primitive); tottime excludes time in subcalls; cumtime includes subcalls. Summing cumulative times double-counts nested calls. Sort cumulative for call paths, internal time for expensive function bodies. Verify with a bounded specimen, don't read them as CPU counters.

**Q06.06:** List membership scans unique prefix, worst-case quadratic for many unique records; identical records have tiny prefix, so hashing/extra structures can cost more. Candidate expected average linear with extra O(unique) set storage, not guaranteed all inputs. Measure several shapes; preserve output order with independent oracle. Do not claim universal improvement.

**Q06.07:** Record runtime, machine, workload generator and seed, warm both, alternate/repeat, retain raw samples and variation. timeit callable or CLI for micro-work; default timeit disables GC unless explicitly reenabled, document choice. Profile separately. State theoretical memory costs and defer measured advanced profiling to M21; do not claim measured memory from complexity.

### Answers — L18-07

**Q07.01:** Direct requested by app; transitive required by dependencies. Constraint bounds allowed versions; pin selects exact version; a lock captures reviewed resolution/artifact information as supported by tooling. A direct change can force transitive changes and new executable code; inspect entire diff.

**Q07.02:** Hash matches expected bytes, not origin/trust. Provenance establishes artifact origin/evidence. pip check tests installed metadata constraints. Audit checks known advisories, not all malicious behavior. Contract tests verify app behavior under selected inputs. None replaces the other.

**Q07.03:** No intersection between B==1.5 and >=2,<3. Do not force install with --no-deps to hide incompatibility. Review requirement/notes and supported versions, resolve approved candidate in isolated env, inspect changes and test. Preserve baseline and decide defer, repair or alternative.

**Q07.04:** Reject candidate, investigate changelog/API and specific failing behavior, preserve unchanged oracle. Repair or select compatible versions then rerun all regression and audit gates in clean env. A metadata-compatible graph is not sufficient evidence for release.

**Q07.05:** Database freshness, supported ecosystem/version accuracy, unknown vulnerabilities, malicious maintainer or compromised artifact, and reachability limitations. Record tool/version/data source and scan exit/status; distinguish NOT RUN offline from zero findings. Use approved artifacts, hashes and provenance, test actual compatibility. No arbitrary package install.

**Q07.06:** Assess affected version, exposure, exploitability, mitigation and urgency; review compatibility and migration forward/backward strategy, backups and independent recovery tests. Preserve last approved artifacts; if schema incompatible, blind rollback unsafe. Escalate and apply approved containment until verified. Advisory scenario hypothetical, not actual finding.

**Q07.07:** Verify necessity, official identity, maintainer/source and approved registry, license/security, transitive diff, hashes, dependency constraint and reproducibility. Reject invented or unapproved package and unreviewed broad upgrades. Review test changes; install only approved artifacts in fresh isolated environment, no automatic merge.

### Answers — L18-08

**Q08.01:** README gives reproducible setup/navigation, user guide explains usage/contract, runbook gives safe operational diagnosis/recovery, notes describe changes/compatibility, checklist enumerates gates and approvals. Keep commands versioned and verify from clean workspace; one document may link others without duplicating drift.

**Q08.02:** Specify preconditions/authorization, command, expected stdout/stderr/status and persistent state, decision branches, stop/escalation, rollback criteria and evidence. 'Restart if broken' lacks diagnosis and may duplicate effects. A reviewer should reproduce without author improvising state.

**Q08.03:** Expected bytes match manifest; it doesn't establish correct arithmetic or authenticated origin. Reject candidate for failed independent smoke test, preserve baseline, fix and rerun all applicable gates. Verify exact business oracle and artifact identity for same revision.

**Q08.04:** Validation failure should not mutate state; deleting DB loses committed receipts. Inspect fixed safe reason, correct approved config, verify existing rows/report unchanged, rerun only under valid state. If unexpected mutation/integrity failure, stop and escalate, preserve evidence. No destructive recovery.

**Q08.05:** Workspace and artifact identity, authorization, expected state, exact command, exit and streams, read-only row sets and quantities, report bytes/hash, repeat recovery no new effects, remaining unprocessed inputs, stop/escalation decision. A self-rehearsal is not independent operator acceptance.

**Q08.06:** Data and code version compatibility must be verified; old app may misinterpret or corrupt new schema. Review migration/recovery strategy and backups; restore only approved compatible state or escalate. Local derived-file recovery is not database migration rollback.

**Q08.07:** No. Require expected test collection and relevant executed gates, reject mandatory skips/xfails, verify artifacts and independent runbook as required, record raw outcomes. Separate static checks, metadata check, security audit and functional evidence. CI configuration is later coverage; design a gate matrix here, not full platform automation.

### Answers — integrated reasoning

**I01:** Both inputs are invalid by separate contracts; do not depend on which is detected first. Test valid manifest+empty env and valid settings+bad last receipt independently, each exit 2 and fresh DB/report absent. Repeat against existing H2 and exact row sets unchanged. Assert safe stable diagnostic, no preflight or mutable acquisition.

**I02:** Exit 2 on conflict; 003 commits first, 001/002 unchanged, 004 unstarted. Marker/effect keys 001,002,003, sum 19, old H2 unchanged and stale. Transaction boundary is per receipt, not entire manifest. No silent overwrite or new key for conflict.

**I03:** S07: exit 1, 001 only in both tables, sum 7, no report. S08: exit 0, 001 replay, 002 new, paired exact keys and sum 12 H2. Fresh read-only inspection of markers and effects and digest plus trace of fault point; exception alone does not prove rollback.

**I04:** S09: DB 3/3 total 19, exit 1, H2 byte-identical, owned temp removed if cleanup succeeds. S10 recovery export H3, exit 0, no mutations. S11 repeat H3 identical. New key would represent new intent and duplicate business quantity, not recovery.

**I05:** First allowance 80, start second 67, allowance min(80,83)=80. Second failure t=112, remaining 38, jitter 30 valid (upper 40). Third start 142, allowance 8. At 150 reject late success, no effect, exit 1, three calls/two waits. Real operation may overrun; arithmetic assumes cooperating fake clock.

**I06:** planned=4,replayed=1,committed_new=1,failed_unit=1,aborted_unit=0,unknown_unit=0,unstarted=1; preflight_attempts=1+3+1=5, retry_waits=2, report_published=0, exit 1. Compare DB delta of exactly one, not internal counter-derived oracle. Validate terminal log and run ID, no raw inputs.

**I07:** S12 exit 3, 1/1 total 7, absent report; S20 recovery exit 0, H1, planned=0, all unit/attempt/wait counters zero, report_published=1. Remaining receipt unprocessed; S13 full restart after stopped state replays 001, applies 002, H2 total 12. Recovery mode alone doesn't admit remaining units.

**I08:** S19 exit 1 where possible, 2/2 sum 12, H2 published, summary untrusted/incomplete; report_published=1 if known, committed_new=2, failed_unit=0. Fault only on output stream flush; inspect DB and report independently, prove no extra calls/effects. Do not use failure as proof of rollback.

**I09:** Parameterized SQL and strict ASCII key allowlist; reject duplicate keys at every level, bounded 16 KiB manifest read and 100 rows; fixed owned paths/type checks and no arbitrary file cleanup; fixed safe fields no sentinel; test real valid event plus absence, exact no mutation. Trusted single-owner directory is an assumption, not proof against hostile races. No real network or secrets.

**I10:** Missing mandatory evidence means BLOCKED unless a known critical failure requires NEEDS REWORK. Green CI and numerical score cannot compensate. Review actual collection/selection and skips, run mandatory recovery and independent operator; report scanner NOT RUN, address policy and scope, repeat review. No formal PASS absent governance.

**I11:** Reject claim: correctness and comparability absent. Define independent ordered oracle, measure same workloads after warm-up repeated/alternated unprofiled runs; separately profile, record actual environment, raw samples, variability and memory reasoning. No promised improvement; retain regression and consider maintainability.

**I12:** Reject changes: mock replaces critical primitive, broad retry includes interruption and unsafe effects, test deletion weakens coverage, output oracle circular. Preserve independent attempt and holdouts; reproduce first divergence in disposable code, restore real integration/negative tests and exact oracle, review diff, rerun full regression, record evidence. Never run agent-suggested destructive cleanup or arbitrary installs.

## 6. Part V — Review, correction and transfer

For each response score yourself provisionally 0 (incorrect or unsupported), 1 (partially correct mechanism but missing example, limitation or evidence), 2 (correct mechanism, reasoning, limitation and independently verifiable example). This is a retrieval diagnostic only, not the completion gate's 100-mark rubric. The 96 written questions have a maximum diagnostic score of 192. Track by lesson rather than allowing high scores to mask gaps in recovery or security. A question on a mandatory safety or consistency mechanism must be corrected even if the total is high. Do not assign credit for reading the answer.

| Attempt | ID / lesson | Own answer / oracle | Observed execution or NOT RUN | Misconception / remediation | Retest date / status |
|---|---|---|---|---|---|
| 1 | Pending | Pending | NOT RUN | Pending | Pending |

Use [completion-gate.md](completion-gate.md) for all twelve original mastery records, all nine mandatory A18 gates, twenty project state scenarios, five independent assessment tasks, evidence and governance. This question bank does not alter their requirements. Preserve original project tests and exact canonical fixtures; never edit an expected result to hide an observed mismatch. Correct a failed answer by revisiting its lesson, reproducing the behavior safely and explaining the first incorrect assumption. Schedule delayed retrieval after correction. For practical work retain negative control, patch, full regression and limitations. For independent defence choose a different input and explain every changed branch and test without AI. Optional AI review only after recording original attempt and within the gate's allowed process; verify every claim, permission, dependency and changed assertion independently.

**Progression:** Complete the twelve lessons and independent project, conduct the actual acceptance and runbook rehearsal, then obtain the approved completion review. A correct written answer, illustrative code output, a green test suite or a provisional score is not proof of mastery. Record NOT RUN, BLOCKED or NEEDS REWORK when applicable. Use the module roadmap after it is available; do not advance to subsequent modules merely because these questions were generated.
