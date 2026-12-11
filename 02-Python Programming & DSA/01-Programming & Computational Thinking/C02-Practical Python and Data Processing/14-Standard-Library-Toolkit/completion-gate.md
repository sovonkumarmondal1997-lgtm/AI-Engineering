# Module 14 — Standard Library Toolkit: Completion Gate

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Location:** Module root · `completion-gate.md`  
**Curriculum position:** 56/88 · Module 24/26  
**Reference environment:** Python 3.13 (CPython 3.13.5 teaching verification baseline)  
**Assessment status:** Not started; no learner evidence entered.

## 1. Purpose, authority and completion decision

This document determines whether you can **independently select and correctly use Python library utilities under explicit engineering contracts**, not whether you have read the lessons. It covers all twenty technical lessons in seven subcategories and the integrated Standard Library File and Time Toolkit project. Complete it after studying the [module README](README.md), working through the [module roadmap](roadmap-Standard-Library-Toolkit.md), and implementing the [project specification](Projects/01-standard-library-file-and-time-toolkit.md). Use the [project README](Projects/README.md) for setup and the [practice questions](practice-questions.md) for retrieval and transfer. The remaining supporting documents are scheduled curriculum entries; navigation assumes they have been delivered and organized in the original tree.

**Authority:** This is the module-specific proposed competency framework. Applicable approved stage completion, project acceptance, independent-learning and shared evidence policies take precedence. Use the approved `lesson-template.md`, `coding-exercise-template.md`, `test-plan-and-edge-case-template.md`, `code-review-checklist.md`, `security-and-data-handling-checklist.md`, `architecture-decision-record-template.md`, `project-readme-template.md` and `completion-evidence-template.md` when available. The fields below are local recording guidance, not replacement stage policies. Where requirements conflict or an approved prerequisite cannot be established, record the issue and obtain resolution before formal progression; do not decide silently that the stricter requirement is optional.

Three decisions must remain separate:

| Decision | What is being judged | Evidence needed |
|---|---|---|
| Curriculum document review/freeze | Quality and approval of instructional material | Review records and applicable approvals; not a learner assessment |
| Project acceptance | Whether the learner's application and separate sublabs meet their contracts | Project G01–G10, tests and E01–E12 |
| Learner module completion | Whether the learner can apply and explain every required competency safely and independently | All lesson and module checks, accepted project, independent defense, actual evidence and resolved blockers |

A completed reading list, copied program, instructor's test transcript, AI-generated explanation, completed template, or passing project alone is insufficient. A person who can produce a correct file manifest may still lack a correct model of cache invalidation, transactions, or network failure. No high score compensates for an unsafe operation, absent critical evidence, broken contract, fabricated result or unremediated mandatory failure.

## 2. Learning outcomes and scope boundaries

By the end of Module 14, you must be able to independently:

| Outcome ID | Observable capability | Main assessment |
|---|---|---|
| O01 | Normalize offset-aware event timestamps and select appropriate duration clocks; distinguish calendar time, elapsed time, numerical accuracy and descriptive statistics. | SC01; project timestamps and timing |
| O02 | Choose collections, bounded caches, search/priority utilities, lazy iterators and readable transformations based on correctness and measured needs. | SC02; project aggregation and design rationale |
| O03 | Inspect, organize and copy authorized files; use temporary resources, trusted archives and fixed child processes with bounded workloads and portable path reasoning. | SC03; project and copy/archive/process sublabs |
| O04 | Perform parameterized database operations and enforce logical transaction atomicity independently of connection and cursor lifetime. | SC04; database sublab |
| O05 | Distinguish hashing, authentication, randomness and identifiers; parse and validate typed configuration with explicit precedence. | SC05; project integrity and configuration |
| O06 | Explain TCP byte-stream framing and use bounded synchronous HTTP clients with explicit timeout, response-validation, retry and closure policies. | SC06; actual loopback lesson exercises and project mock sublab |
| O07 | Control shared object state, weak ownership, context-local bindings and exception-safe acquisition/release of multiple resources. | SC07; project resource sublab |
| O08 | Design, implement, test, debug and explain a complete bounded local manifest CLI and independently verify its results and failure states. | Project G01–G10 and module defense |
| O09 | Produce honest, reproducible, security-conscious evidence, including independent expected values, meaningful negative cases and measured resource trade-offs. | All lesson records, project E01–E12, module exit record |

Scope is practical Python usage, not comprehensive SQL engineering, advanced DSA, adversarial archive extraction, production cryptographic protocol design, distributed systems, concurrent HTTP architecture, or advanced profiling. Those remain with their designated later modules/disciplines. A correct implementation may deliberately avoid an unnecessary library; demonstrate that library in its own lesson instead of forcing it into the project.

## 3. Readiness and assessment conditions

### 3.1 Prerequisite diagnostic

Perform these small diagnostics in your own scratch workspace before the corresponding assessment. Record `ready`, `needs remediation`, or `blocked` with actual evidence. Use the module README's readiness diagnostic and the prerequisite declarations of each lesson; the following table consolidates rather than replaces them.

| Dependency | Independent readiness demonstration | Repair route if unsuccessful |
|---|---|---|
| Computer Fundamentals; C01 numeric values, strings, collections, loops, functions and complexity intuition | Trace a loop over three records; explain value versus reference, sorted input and units; write a small reusable function and run it in the intended interpreter. | Revisit applicable foundations, then repeat with fresh data. |
| Module 06 — validation, exceptions and resource lifetime | Reject invalid external input with an explicit exception; trace normal and exceptional `with`/`finally` execution; demonstrate actual cleanup. | Revisit boundary validation, assertions, exception hierarchy and 06.05. |
| Module 07 — file/encoding, structured records, CLI and environment | Read a small binary fixture in positive chunks; validate decoded JSON, keep data output separate from diagnostics, explain configuration precedence. | Revisit 07.05, file/path and structured-data lessons, 07.07 and 07.09. |
| Module 08 bridge — imports and environment | Identify exact interpreter and installed dependency versions; import a module from your learner workspace; explain why a different environment may fail. | Repair interpreter selection, import paths or isolated dependency setup. |
| Module 09 bridge — testing and debugging | Write a test that fails for a known incorrect condition; fix the code, retain the test and verify the regression. | Revisit debugging and test independence; inspect discovered test counts. |
| Modules 10 and 12 (and relevant object-lifetime material) | Draw an alias graph; explain a generator's exhaustion and context exit; demonstrate a separate copy and an exception-safe cleanup scope. | Revisit object references, iterator/context manager material; use narrow previews before deeper branches. |
| Basic SQL and networking awareness | Explain row/key/transaction, IP/port/client/server, bytes and HTTP status versus application data. | Use the introductions in 14.11 and 14.15 or the appropriate prerequisite; advanced SQL/network courses are not needed for the core project. |

If a dependency is blocked, you may study independent topics but do not claim the dependent competency passed. The module's formal exit requires all mandatory prerequisite gaps to be resolved under the applicable rules.

### 3.2 Environment, allowed resources and evidence classes

- Use an authorized private local workspace, synthetic fixtures, disposable databases, and fixed local subprocesses. Do not write into the canonical curriculum tree or run an assessment against useful data, public endpoints, unknown executables or unknown archives.
- Record Python implementation/version, OS, interpreter path (redacted if shared), dependency versions, SQLite version, timezone-data source/capability, link support and local networking capability. The third-party HTTP lesson uses HTTPX 0.28.1 as its executable baseline and Requests 2.32.5 for comparison; record actual versions. The core project requires no external package.
- Use ordinary execution and optimized execution where the lesson/project requires it. Do not rely on production `assert` statements for validation. Running Python with `-O` can remove assertions; test methods using `unittest` assertion APIs still execute.
- Distinguish **observed** (an actual operation on the stated environment), **simulated** (controlled replacement of a failure or transport), **illustrative** (worked examples or proposed data), and **not run**. Mark a simulation as such even when the simulation itself was executed. A real cleanup test using an injected read failure may establish actual handle closure under that simulated fault, but not prove that the OS naturally produces the fault.
- A capability that is unavailable must be recorded. A mock can meet a requirement specifically defined as a mock or policy test. It cannot establish a native behavior that the requirement demands. A pure Windows path parsed on Linux is not Windows filesystem execution. Never run unsafe operations to eliminate a blocker.
- Conduct all independent exercises, first attempts, unseen variations and teach-back without AI-generated solutions, copied code or answer cues. During permitted guided review, documentation and debugging phases, disclose assistance and retain changes. Follow approved stage AI rules if stricter.

### 3.3 Assessment sequence

1. Diagnostic and prerequisite remediation.
2. For every lesson, complete applicable guided work and its independent exercises, mini-project and knowledge assessment. Predict before execution; capture actual results and one observed negative case at minimum.
3. Consolidate each lesson's evidence in the matrix below; use fresh small inputs to demonstrate transfer, not only supplied outputs.
4. Implement the full core project and complete I01–I04, C01 and S01–S05 independently; run its acceptance suite and assemble evidence.
5. Attempt the practice bank and fresh independent defense. Do not consult solutions during assessment. Where an answer needs code, demonstrate and test it.
6. Review safety, resource use, source integrity, reproducibility and unresolved findings; repair and reassess.
7. Record the decision. Only a satisfied gate under applicable governance permits progression. Time spent studying or file-generation percentages are not pass criteria.

The original roadmap estimates 40–60 hours including project; the module README documents a discrepancy with combined lesson estimates of 86–127 hours, with differing inclusions. Neither estimate is a deadline or an assessment threshold. Preserve the issue for roadmap reconciliation; study at the pace required for actual evidence.

## 4. Technical competency matrix — all twenty lessons

Use the lesson's own final mastery checklist and any local knowledge threshold. The following IDs provide module-level traceability and minimum observable checks, not substitutes for the lesson's full independent activities. A row is satisfied only when **all** of its required evidence is present, including explanation, code or equivalent practical demonstration, negative/boundary verification and the lesson's remaining required work. Record the first independent attempt, expected result, actual result, evidence location and remediation. For new input tasks, calculate the expected values yourself before execution. The positive/negative cases below specify what to establish; they are not implementation solutions.

### SC01 — Time, numeric and statistical utilities (O01)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L01 · [datetime](SC01-Time-Numeric-and-Statistical-Utilities/01-datetime-timezones-and-timestamps.md) | `date`, `datetime`, `timedelta`, aware/naive, `timezone.utc`, offsets, ISO text, epoch units, `ZoneInfo`, folds/gaps and timezone source | Normalize at least three offset-bearing events, including equivalent instants and a UTC-day crossing; compare hand calculations, canonical order and timestamp precision; demonstrate repeated/missing wall times with a known zone fixture; record zone availability. | Reject a naive or invalid timestamp instead of guessing the local zone; demonstrate policy for ambiguous/nonexistent local time. Explain conversion vs replacing timezone information. |
| L02 · [math, Decimal and Fraction](SC01-Time-Numeric-and-Statistical-Utilities/04-math-decimal-fractions-and-numerical-utilities.md) | Approximate floats, `isfinite`, `isclose`, `fsum`, `sqrt`, decimal contexts and quantization, exact rational arithmetic; representation and cost trade-offs | Choose and defend representations for a decimal amount, approximate reading and exact ratio; compute independent exact expected results, two rounding modes and context restoration. | Reject nonfinite/domain-invalid input and zero denominator; test exact rounding ties and near-zero tolerance; never use approximate equality for an exact invariant. |
| L03 · [time and elapsed measurement](SC01-Time-Numeric-and-Statistical-Utilities/05-time-monotonic-perf-counter-and-duration-measurement.md) | Wall-clock timestamps, monotonic deadlines, performance counters, CPU clocks and units; clock resolution vs accuracy | Record repeated measurements for a fixed workload with units and setup; implement and trace bounded polling with a simulated clock. | Test zero budget, exact deadline and a late result; simulate a wall-clock step without changing the OS clock. Explain why an elapsed clock cannot provide a calendar date. |
| L04 · [random and statistics](SC01-Time-Numeric-and-Statistical-Utilities/13-random-and-statistics.md) | Local generator state and seeding, replacement policies, mean/median, population vs sample variance and dispersion, outlier sensitivity | Build repeatable synthetic data; calculate independent sample/population values, report median and mean before/after an outlier, test selected sample cardinality and duplicate policy. | Empty or insufficient samples and invalid/nonfinite data follow explicit policy; no stochastic pass/fail based on lucky draws. Explain why `random` is not a security generator. |

**Section exit:** All four rows satisfied and correct distinctions between event time, elapsed time, exact numerical constraints and statistics. Remediate unit/representation mistakes before project timestamp and reporting work.

### SC02 — Collections, iteration and functional utilities (O02)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L05 · [Counter, defaultdict and deque](SC02-Collections-Iteration-and-Functional-Utilities/02-counter-defaultdict-and-deque.md) | Counting/signed counts, factory invocation, missing lookup, reference identity, deque ends and `maxlen` | Count frequencies, group records with separate buckets, and retain bounded history; verify using plain loops and containers; distinguish lifetime totals from recent window. | Check `.get()` versus indexing, fresh mutable buckets, empty deque and eviction (including zero capacity awareness); show rejected data cannot consume a valid history slot under the chosen contract. |
| L06 · [functools cache and partial](SC02-Collections-Iteration-and-Functional-Utilities/03-functools-cache-and-partial.md) | Hashable cache keys, purity, `cache`, bounded `lru_cache`, `cache_info`, `cache_clear`, `partial`, stale state and result ownership | Implement a bounded pure calculation, trace hits/misses/evictions, bind a rounding option, change configuration and justify key inclusion or invalidation. | Invalid arguments must not create invalid cache state; reproduce a stale-result or shared-mutable-result defect in a disposable example; fix and verify. Bound entries but do not claim a byte or TTL guarantee. |
| L07 · [bisect and heapq](SC02-Collections-Iteration-and-Functional-Utilities/06-bisect-heapq-and-sorted-collection-utilities.md) | Sorted invariant, left/right insertion points, `insort`, min-heap root, priority tie-breaker, top-k and version-specific max-heap API | Insert around duplicates, verify sorted state; pop equal-priority jobs in specified order or implement bounded top-k and compare stable-sort reference. | Test empty input, equal keys, exact interval endpoints and k boundaries. Explain why binary search does not make list insertion logarithmic and a heap is not a sorted list. |
| L08 · [itertools and iteration recipes](SC02-Collections-Iteration-and-Functional-Utilities/07-itertools-and-iteration-recipes.md) | Single-use iterators, `chain`, `islice`, `count`, `repeat`, `cycle`, filtering, `zip_longest`, `batched`, adjacent `groupby`, `accumulate`, combinations/product, `tee` buffering | Compose finite sources, bound a potentially infinite source before materialization, compute running totals and batches, group adjacent records and contrast global aggregation. Use a counting source to observe pulls. | Test empty/exhausted sources, partial and strict batches, repeated nonadjacent keys, source exceptions and raw-input cap before filtering. Explain retained memory and combinatorial output budgets. |
| L09 · [operator and functional composition](SC02-Collections-Iteration-and-Functional-Utilities/08-operator-and-functional-composition.md) | Operator equivalents, item/attribute/method extraction, stable key sorting, named functions, lambda, explicit composition and `reduce` initializer | Normalize and rank fresh records with explicit validation and side-effect-free keys; compare independently ordered outputs, demonstrate no source mutation and explain each transformation. | Missing key/attribute or invalid type follows error policy; check equal-key arrival order, exact thresholds and empty reduction without initializer; avoid mutation disguised as a key function. |

**Section exit:** All five rows satisfied. Defend choice of collection and algorithm in terms of access pattern, ordering, cardinality, ownership, limits and readability. An API demonstration that simply happens to produce the desired output on one list is not adequate evidence of invariant preservation.

### SC03 — Filesystem, archives, processes and portability (O03)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L10 · [shutil, tempfile, zipfile and tarfile](SC03-Filesystem-Archives-Processes-and-Portability/09-shutil-tempfile-zipfile-and-tarfile.md) | Copy/move semantics, metadata limitations, private temporary resources, archive vs compression, member validation and TAR filter policy | Copy and compare exact bytes in a fresh directory; create small trusted ZIP and TAR fixtures; inspect manifest and restore only allowed contents; verify workspace cleanup. | Reject wrong/duplicate member names, wrong types or sizes and mismatched content under the lab contract; check cleanup on a failed operation. Never extract unknown archives; filters alone are not security guarantees. |
| L11 · [subprocess and external commands](SC03-Filesystem-Archives-Processes-and-Portability/10-subprocess-and-running-external-commands-safely.md) | `run`, argument vectors, stdin/out/err, `CompletedProcess`, check/status, timeouts, `Popen`/communication, fixed executable and operation allowlist | Run trusted local Python children with expected status/output; classify nonzero exit, launch failure and timeout; demonstrate cleanup for the direct child. | Reject unknown operation or invalid input before launch; observe actual nonzero status and actual bounded timeout. Explain argument injection, why `shell=False` is not authorization, capture bounds and descendant-process limitation. |
| L12 · [pathlib/os portability](SC03-Filesystem-Archives-Processes-and-Portability/17-pathlib-os-and-platform-portability-review.md) | Native vs pure paths, CWD, `stat`/`lstat`, symlinks/junctions, capability and case differences, same-directory staging and replacement | Compare Windows and POSIX lexical paths, inspect native metadata, run the same script from two working directories with explicit paths and compare outputs. | Reject disallowed names/links and output collision per the chosen contract; simulate replacement failure and verify cleanup/preservation. Label native and simulated behavior separately; no hostile filesystem claim. |

**Section exit:** All three rows satisfied. Evidence must show actual resource closure or cleanup and preservation of prior source/output contents, not only correct returned metadata. Avoid hardcoded system paths, unmanaged children, public data and destructive test operations.

### SC04 — Database access and transaction lifecycle (O04)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L13 · [SQLite embedded database](SC04-Database-Access-and-Transaction-Lifecycle/11-sqlite3-embedded-database.md) | Embedded storage, schema, constraints, parameter binding, CRUD, cursors, row counts, ordering and persistence | Create memory and temporary file databases; insert, select, update/delete using bound parameters, compute reference outputs in Python, reopen file to inspect committed rows. | Reject duplicate/invalid input; test missing row and quoted text handled as data. Do not use interpolated untrusted SQL or unintended unbounded queries. |
| L14 · [database transactions and cleanup](SC04-Database-Access-and-Transaction-Lifecycle/20-database-connections-transactions-commit-rollback-and-resource-cleanup.md) | `autocommit=False`, `in_transaction`, commit vs rollback, statement failure vs logical unit, connection context vs explicit close, commit failure and ownership | Demonstrate a multi-row atomic operation and audit record; inspect committed state from a fresh connection; reproduce genuine deferred-constraint commit failure, rollback and successful recovery. Show explicit connection and cursor cleanup. | Fail after partial work and at commit, verify all affected persisted rows. Detect a hidden helper commit or improper exception swallowing; explain locking and why rollback does not undo external effects. |

**Section exit:** Both rows satisfied. A raised SQL exception alone does not prove rollback. Show the persisted state, transaction policy, original failure and separately observed closure. The project database sublab is necessary but does not substitute for the more complete lesson-level commit-failure evidence.

### SC05 — Security, identifiers and configuration (O05)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L15 · [hashlib, hmac, secrets and uuid](SC05-Security-Identifiers-and-Configuration/12-hashlib-hmac-secrets-and-uuid.md) | Hash vs HMAC vs encryption; `sha256`, incremental update, `compare_digest`, secure tokens, UUID versions/variants, key scope and replay | Compare known-byte digest to independent value; authenticate bounded synthetic bytes and metadata using disposable key; verify a published HMAC fixture; validate UUID and demonstrate secure-token format without publishing credentials. | Reject same-length tamper, wrong key and altered authenticated identifier/metadata. Explain why UUID does not grant access, hash is not authenticity, and HMAC alone does not stop replay. |
| L16 · [tomllib and configparser](SC05-Security-Identifiers-and-Configuration/14-tomllib-and-configparser.md) | TOML native types and read-only parser, INI strings/getters/defaults/interpolation, explicit precedence, validation and provenance | Parse both formats, derive an immutable snapshot with documented defaults/file/env/CLI precedence and provenance, test final cross-field rule. | Reject malformed overridden layers, unknown keys, Boolean-as-int, invalid interpolation policy, duplicate/malformed documents and out-of-range values; verify exact boundaries and no secret exposure. |

**Section exit:** Both rows satisfied. Never confuse a successful checksum with authorization or a successful parser with safe settings. Record actual key-handling and disclosure restrictions, not cryptographic certification.

### SC06 — Networking and HTTP clients (O06)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L17 · [urllib, sockets and HTTP server](SC06-Networking-and-HTTP-Clients/15-urllib-sockets-and-http-server-basics.md) | TCP stream vs message framing, bounded `recv`, `sendall`, loopback server, URL parts, HTTP status/headers/body, urllib errors, socket timeout vs job deadline | Perform bounded TCP frame exchange and real local HTTP request in lesson-owned fixtures; validate URL policy, status, bytes and JSON; inspect socket, response and server closure. | Test truncated frame, actual operation timeout, bad status/body/headers and denied redirect; reject unsafe destinations and late results. Keep mock failures distinct from observed loopback behavior. |
| L18 · [practical HTTP clients](SC06-Networking-and-HTTP-Clients/19-practical-http-clients-with-requests-or-httpx.md) | HTTPX/Requests choice, client lifecycle and pooling, connect/read/write/pool timeouts, bounded streaming, retry eligibility and elapsed budget | Use a reusable synchronous client with real loopback connection reuse and verified read timeout, compare documented Requests behavior, test deterministic retry policy through mock transport. | Exercise valid 200, 404, invalid JSON, timeout and oversized response; ensure non-retryable errors and writes are not blindly retried, enforce attempt/deadline limits, and verify response/client closure. |

**Section exit:** Both rows satisfied. The integrated project S03 specifically requires mock HTTP failure testing; that does not waive actual loopback exercises required by the technical lessons. If local networking is unavailable, record a lesson blocker and arrange an authorized environment. Never use public traffic as a substitute. Actual TLS handshakes, HTTP/2, asynchronous cancellation and distributed retries are not required by this module's core assessment. No claim of hard total deadline enforcement from per-operation timeout or cooperative checks.

### SC07 — Object copying, context and resource composition (O07)

| ID / exact lesson | Required conceptual and API knowledge | Independent practical evidence | Required failure or boundary evidence |
|---|---|---|---|
| L19 · [weakref, contextvars and copy](SC07-Object-Copying-Context-and-Resource-Composition/16-weakref-contextvars-and-copy.md) | Strong vs weak ownership, reference lifetime, shallow/deep copy, memoized graph copying, `ContextVar`/tokens, mutable context values | Draw and test a shared/cyclic graph; demonstrate independent nested data, non-owning registry with explicit strong owner and missing lookup; restore context in nested scope and after error; complete the lesson task-isolation preview. | Show aliasing defect and repair; detect absent binding or failed context restoration; do not require exact GC timing or use weak references for deterministic resource cleanup. |
| L20 · [contextlib and cleanup recipes](SC07-Object-Copying-Context-and-Resource-Composition/18-contextlib-resource-composition-and-cleanup-recipes.md) | Context protocol, generator `contextmanager`, `closing`, `nullcontext`, narrow `suppress`, `ExitStack`, `enter_context`, `callback`, `pop_all`, exception chain | Acquire multiple actual files, verify reverse release on success and body failure, transfer ownership with `pop_all()` and identify the responsible stack; compose connection and transaction scopes correctly. | Fail the second actual file acquisition and inspect first handle closure; test cleanup failure propagation using a safe seam, no unexpected suppression or premature cleanup. |

**Section exit:** Both rows satisfied. Identity and actual closure evidence are required in addition to value equality. Explain what happens if acquisition fails before a resource enters a stack, or if a mutable value is shared across contexts. Do not substitute finalizers or garbage collection for explicit cleanup.

## 5. Cross-cutting quality gates (non-compensatory)

These checks apply to every relevant lesson and the project. They consolidate the module's existing rules; IDs are local for evidence tracking. All are mandatory wherever applicable. A critical check that is blocked, failed, unexplained or supported only by an inappropriate simulation prevents a module pass. Record why a check is inapplicable to a specific lesson rather than leaving the entire module check blank.

| ID | Mandatory verification | Evidence of a pass | Examples of unacceptable evidence or behavior |
|---|---|---|---|
| X01 — contracts and correctness | Validate data types, ranges, schema, units, ordering and outputs; independently derive expected values. | Normal, empty, boundary and invalid cases; exact invariants; source unchanged. | Hardcoded output, silent truncation, incorrect rounding, naive time fallback. |
| X02 — failure and recovery | Classify boundary, I/O, transport, SQL, configuration and internal errors using appropriate exceptions and explicit policies. | Actual failure reproduced; caller receives correct diagnostic/status; state inspected. | Blanket swallowing, successful partial report when contract forbids it, silent failed commit. |
| X03 — resource ownership | Bound raw input, output, collection cardinality, caches, file handles, processes, retries and elapsed budgets as applicable. | Actual closure or cleanup inspection; partial acquisition and failure trace; cost explanation. | Unbounded materialization, hidden retries, leaked handle, uncontrolled network or process. |
| X04 — security and privacy | Authorized paths, trusted archive fixtures and executable, parameter binding, explicit destination policy and secret protection. | Code review plus scoped negative tests; redacted records; no unintended file/output modification. | Arbitrary shell command or endpoint, exposed secret, unknown archive extraction, unsafe SQL, path escape. |
| X05 — test effectiveness | Independent oracle, positive/negative/boundary/failure coverage, real interface where specified, unchanged meaningful tests detect defects. | Expected vs observed, test counts and failures, restored mutation and regression; normal and optimized runs where required. | Zero discovered tests, deleted assertions, mock of function under test, expected derived from candidate, counting skipped tests as pass. |
| X06 — reproducibility and measurement | Version, fixture, environment, revision and command recorded; identical deterministic outputs; performance claims scoped. | Re-run from clean authorized workspace, exact artifact comparison, measured units and workload. | Invented benchmark, claimed cross-platform run from lexical model, comparing unequal workloads as speedup. |
| X07 — independent mastery | Explain mechanisms, implement new case and debug unaided; show reasoned library choice. | Independent initial attempt, trace, fresh boundary case, code diff and oral/written defense. | Pasted implementation or reading alone, undisclosed AI help, inability to explain branch or ownership. |
| X08 — evidence integrity and review | Trace requirements to artifacts and unresolved issues; appropriate shared templates and review ownership. | Sanitized logs, revision identity, evidence classes, remedial reruns and honest self-review label. | Fabricated output, inferred peer approval, hiding a blocker or claiming formal freeze. |

### Review procedure

Review in this order: input and output contracts → invariants and oracle → validation and error paths → ownership and safety → resource and performance assumptions → maintainability → test and documentation evidence. Review at least one actual defect from your own implementation; explain its cause and correction rather than merely describing a theoretical failure. Use the shared code-review, security and test-plan checklists as applicable. Do not substitute this summary for approved governance.

## 6. Integrated project acceptance — preserve the exact project contract

The [project brief](Projects/01-standard-library-file-and-time-toolkit.md) is the source of the complete implementation requirements, output schema, CLI, constraints and expected results. This section is an acceptance index, not a new implementation design or a second set of limits. Execute the actual learner application after writing it; keep the canonical Markdown files unchanged. The core project is standard-library-only. Other module APIs are verified through focused sublabs and individual lessons, not by forcing them into the core application.

### 6.1 Required outputs and independent invariants

- Reproduce the fixed two-file baseline in project §8, including exact relative names, byte counts, independent SHA-256 digests, offset-aware timestamps normalized to UTC, day/extension counts and the deterministic manifest serialization (including final newline). Independently calculate expected digest/UTC results; do not generate the oracle from the candidate.
- Prove a changed byte changes the expected digest without relying on changed length. Confirm original source bytes and earlier run output remain unchanged. Repeat in a fresh run and from another working directory using absolute authorized workspace paths; compare deterministic manifest bytes (duration belongs outside the manifest).
- Exercise the project's raw-entry, byte, control-file, chunk and serialized-output limits, including exact boundary, plus-one and extra empty-file cases. No successful truncated digest, accidental overwrite or partial successful manifest.
- Check the exact configuration precedence, field validation and error-status contract in project §§5–6. In particular, distinguish successful publication followed by reporting failure from failure before publication; do not claim that an already-published file was rolled back.
- Perform the required copy and separate sublabs; keep their own output and failure evidence. In the database case reopen and verify committed state after failure; in the subprocess case inspect actual status and timeout; in the archive case list metadata only; in the resource case inspect actual closure and release order.

### 6.2 Project acceptance register (G01–G10)

All ten criteria are mandatory under the project brief. A row is not passed just because its test IDs appear in a test file.

| Project gate | Required condition (brief §16) | Evidence IDs / cases | Initial status |
|---|---|---|---|
| G01 | Diagnostic readiness, environment and scope | E01/E02 | not started |
| G02 | Exact baseline, two independent digests, UTC rollover and arithmetic invariants | T01–T05, E04/E05 | not started |
| G03 | All raw-entry, actual-byte, control-file and output boundaries | T06–T09, T21, T28 | not started |
| G04 | Missing/unreadable/disallowed/link, timestamp/config and changed-file failures; no successful partial report | T10–T22, E06/E08 | not started |
| G05 | No unapproved overwrite, source/prior bytes preserved, staging cleanup and residual failure reporting | T02, T23–T25, T30, E05/E08 | not started |
| G06 | CLI statuses, safe diagnostics, different CWDs and deterministic formatting | T26–T27, E07/E12 | not started |
| G07 | Both test modes; independent model at least 12 configurations; at least 4 detected defects, original restored | T29, I01/I02, E07/E11 | not started |
| G08 | At least 3 actual elapsed measurements; resource bounds and limitations explained | E09 | not started |
| G09 | Copy exercise and all five sublabs, rollback/status/closure evidence | C01, D01–D03, P01–P03, H01–H02, A01–A02, R01–R03, E10 | not started |
| G10 | Independent change I04, unaided debugging and teach-back, documentation and limitations | E02/E11/E12 | not started |

G02 and G05 can use evidence from the same run but check different outcomes. Test IDs are requirements traceability, not actual unittest method counts; a test method can include subtests and multiple checks. Conversely a single test method that discovers no real cases does not satisfy multiple IDs automatically. Use the full matrix in project §12, including T30's post-publication failure. T13/T14 native link capability, T11 permission injection and T25 cleanup failure must be recorded precisely as defined by the brief. Resolve platform-blocked critical native checks; do not promote simulated results to native observations.

### 6.3 Required independent implementation tasks

| Task | Evidence required |
|---|---|
| I01 | At least 12 independently generated small configurations; expected counts and hashes derived separately; accepted/rejected outcomes and limitations recorded. |
| I02 | Recording-stream evidence of bounded reads, exact limits and +1, extra empty/nonempty file, actual handle closure, injected read and metadata-change failure. |
| I03 | C01 copy exercise on both known files; compare bytes/digests, alter only the copy, show source unchanged, record metadata limitations. |
| I04 | Unaided experimental change defined in project §10 (lowerable `--max-output-bytes`, no new TOML/environment behavior); exact encoded byte length and one-byte-below tests, baseline contract preserved and review diff. |

Keep all thirty core case identifiers T01–T30 and fourteen focused case identifiers C01/D01–D03/P01–P03/H01–H02/A01–A02/R01–R03 in the test-plan record. All applicable required cases must satisfy the exact specification, not simply the following summary.

| Sublab | Case IDs | Key observed result |
|---|---|---|
| S01 — SQLite rollback and close | D01, D02, D03 | Successful state persisted at count 5, failed unit leaves count 5 and no new audit row; closed connection fails when used; temporary area cleaned. |
| S02 — fixed subprocess | P01, P02, P03 | Known output/status 0, status 7 treated as failure, actual timeout classified; trusted direct child and no descendants in fixture. |
| S03 — mock HTTP | H01, H02 | Valid response value 2 versus 503/transport/representation failure; supplied timeout and bounded reads checked; mock body closed. |
| S04 — trusted ZIP listing | A01, A02 | Correct sorted metadata and declared total; member cap/duplicate metadata rejected, no extraction. |
| S05 — ExitStack | R01, R02, R03 | Actual reverse closure B then A, first file closed after second acquisition fails, body failure propagates and no report. |
| Copy exercise (I03) | C01 | Exact bytes and digests, independent changed copy, source preserved, handles closed. |

### 6.4 Evidence package E01–E12

| ID | Required artifact (see brief §15 for full content) |
|---|---|
| E01 | Environment and readiness record |
| E02 | Design decision note and alternatives/ownership/limits |
| E03 | Working implementation, independently explainable |
| E04 | Synthetic fixture and independent expected reference |
| E05 | Baseline/repeat manifests and preservation comparisons |
| E06 | Configuration provenance and validation verification |
| E07 | Test source and normal/optimized transcripts including failures/skips |
| E08 | Resource and failure evidence, including output residue where appropriate |
| E09 | Actual duration measurements and resource notes |
| E10 | Five sublab evidence records plus copy exercise |
| E11 | Independent tasks, AI-assistance record, mutation results and defense |
| E12 | Learner implementation operational README |

A missing artifact or mandatory check must be remedied. These are separate evidence requirements, not a request to create twelve new curriculum files. Store them in the authorized learner work repository, using approved shared templates. Source code and actual observed test evidence are necessary; a favorable summary alone is insufficient.

## 7. Independent assessment and verification protocol

### 7.1 Knowledge and transfer

Attempt each lesson's existing knowledge assessment and the project §16.1's twenty-two teach-back questions without answer cues. Use [practice-questions.md](practice-questions.md) after it has been delivered; its question bank will not replace this gate. Record actual scores and missed question IDs. Apply each lesson's proposed local threshold as written unless an approved rule supersedes it. Different lesson thresholds reflect local instructional design and are not interchangeable. Remediate all critical misconceptions even when the local numerical threshold is met.

For a fresh module-level defense, choose an unseen, small authorized synthetic scenario (for example, change filenames, event offsets, grouping cardinality, or policy boundary in a separate scratch implementation). Do not use the supplied baseline as the only assessment. Obtain or independently construct expected outputs before coding. The assessor can be a human reviewer; if unavailable, use documented self-review and disclose that limitation. In both cases perform the independent work unaided. The following defense prompts cover the full module; they are assessment conditions, not a replacement question bank or new product features.

| Defense ID | Demonstrate or explain without help | Required observable outcome |
|---|---|---|
| V01 | A new timestamp across a day boundary and an elapsed-budget case | Manual prediction agrees with UTC conversion; deadline boundary and clock choice correct. |
| V02 | Choose numeric model, sample statistic and local seed policy | Correct exact/approximate comparison and sample/population rationale; negative case. |
| V03 | Count, group, order, cache and process a new short sequence | Pick appropriate utilities, explain rejected alternatives, verify an eviction or consumption boundary. |
| V04 | Inspect an authorized file and safely perform one bounded external or archive operation | Correct path/metadata reasoning, no unapproved write, actual cleanup and explanation of trust limits. |
| V05 | Trace a failed multi-statement database operation | Correct expected state, real persisted-state check and separate closure. |
| V06 | Identify what integrity/authenticity/ID/configuration guarantee | Tamper or malformed setting rejected; no secret exposure; scope of guarantees explained. |
| V07 | Trace a local client failure including retries and cleanup | Correct transport/status/schema classification, explicit limits, no unauthorized request; explain timeout vs deadline. |
| V08 | Repair a fresh aliasing or scope-cleanup defect | Predict actual identity/binding state, use appropriate cleanup and retain a regression test. |
| V09 | Defend the integrated application's chosen interfaces and one meaningful change | Implement or modify a small requirement, independently test it, explain its impact on contract and resources; preserve existing behavior. |

Evidence may be reused across V01–V09 and lesson/project checks only if it genuinely demonstrates each claim. Record which evidence is fresh; do not count instructor output as your own. A fresh variation need not be a new large project. It must be sufficiently different to test transfer, with a clear contract and independent expectations.

### 7.2 Test execution and debugging

After writing your implementation and test modules in the learner repository, use the selected interpreter:

```bash
python -m unittest discover -v
python -O -m unittest discover -v
```

Before running, predict which test modules and expected outcomes should be discovered. Inspect actual discovered counts, failures, errors, skips, expected failures and exit status. Both runs must satisfy their mandatory cases; an unexpected skip, missing discovery or zero tests does not pass. Record separate per-lesson and project runs as applicable. If test methods use subtests, record distinct input cases separately from method count. Never infer number of tested cases from a green summary alone. Do not compare timing claims between normal and optimized modes unless the workload and setup are controlled.

For an incorrect result, reduce to a small fixture, trace expected vs actual state, isolate the failing boundary, inspect relevant API behavior, repair the code, and preserve the original failure as a regression test. Run the failed case first and the relevant full suite afterward in both required modes. For faults whose native occurrence is difficult or unsafe to reproduce, use a narrow controlled seam with explicit evidence class; observe actual side effects where feasible. Do not change a production system clock, fill a disk, tamper with permissions outside the scratch environment, contact arbitrary hosts, or run mutated destructive behavior on useful data.

**Mutation verification:** Follow the existing lesson criteria and the project §12.3 minimum of four detected independent defects. Mutate only a disposable copy of your code in a private test fixture. Keep tests unchanged during the mutation. Record the exact code change, which meaningful assertion/exception mismatch detected it, original restoration and rerun results. A syntax error or missing import is not proof that a boundary assertion is effective. If a defect survives, improve the test on the original implementation, then rerun that mutant with the improved test; do not simply report it detected. Count only completed, meaningful cases. Never mutate or weaken trusted libraries or useful data.

### 7.3 Evidence and AI integrity review

Keep independent first attempts separate from guided, documentation-assisted and AI-assisted work. Record any permitted assistance (what it changed, why and how you checked it). Before claiming mastery, inspect all retained changes, predict expected behavior and use a fresh unaided case. Verify that generated code has not removed validation, test cases, cleanup, limits or real-interface verification. Do not publish prompts with real keys or private data. If a solution was already seen, select a genuinely new variation instead of labeling the copied answer independent.

A learner's recorded self-review is acceptable as **self-review**, not as peer approval. If approved governance requires external evaluation, record the actual reviewer or a blocker. Actual local execution by the learner is needed even if an instructor has previously verified identical examples. Tests reduce uncertainty; they do not certify every platform or production workload.

## 8. Evidence recording, scoring and mandatory/optional classification

### 8.1 Evidence record (fill after actual execution)

Use one record per requirement or logically related evidence group. Link from the tracker to this record, and from this record to the source, fixture, test and result. Reuse the same evidence identifier where a genuine demonstration covers multiple requirements. Keep evidence in the learner-owned repository. Use the actual approved completion-evidence template when available.

| Field | Learner entry |
|---|---|
| Evidence ID; lesson/project requirement, test and gate IDs | — |
| Date; learner; reviewer and review type | — |
| Source revision and clean/modified state; changed files if applicable | — |
| Python implementation/version, OS, dependency versions, fixture identity | — |
| Prerequisite/capability status and assumptions | — |
| Evidence class (observed / simulated / illustrative / not run) | — |
| Independent prediction, expected output/exception/state and oracle method | — |
| Exact command, test name, setup and execution conditions | — |
| Actual output, exit status and state after execution | — |
| Test counts, failed/error/skipped cases, measured values/units if applicable | — |
| Source/input preservation, cleanup and safety findings | — |
| Independent first attempt, assistance record, review and mutation evidence | — |
| Artifact location, limitations and outstanding requirements | — |
| Remediation, retest evidence and planned revisit date | — |
| Status | not started |

Illustrative example of a *record design*, not a learner result: a resource-lifetime test has requirement L20/X03; predicted state is that a first file closes after the second open raises `FileNotFoundError`; observed state must be recorded after inspecting the actual first handle, not inferred from the exception. Until the run takes place, the evidence class is `not run` and status is `not started`. A completed record with a planned expectation and no observation cannot pass.

### 8.2 Lesson and module tracker

For each row in §4, link the independent example, mechanism explanation, observed negative test, other required lesson evidence, source/version and prerequisite status. Include actual knowledge result and any failure/remediation in the record. The table intentionally contains no fabricated observations. Use the four statuses from the category roadmap: `not started`, `in progress`, `blocked`, `passed with observed evidence`. A failed attempt is retained in the record and the row remains `in progress` during active repair or `blocked` when a prerequisite, capability or unresolved critical failure prevents continuation. A row cannot be passed merely because it has a populated evidence link.

| Requirement | Scope | Initial status | Evidence IDs / gap / next action |
|---|---|---|---|
| L01 | datetime | not started | — |
| L02 | math/decimal/fractions | not started | — |
| L03 | time | not started | — |
| L04 | random/statistics | not started | — |
| L05 | collections | not started | — |
| L06 | functools | not started | — |
| L07 | bisect/heapq | not started | — |
| L08 | itertools | not started | — |
| L09 | operator | not started | — |
| L10 | shutil/tempfile/archives | not started | — |
| L11 | subprocess | not started | — |
| L12 | pathlib/os | not started | — |
| L13 | sqlite3 | not started | — |
| L14 | transaction lifecycle | not started | — |
| L15 | hashing/authentication/randomness/UUID | not started | — |
| L16 | configuration | not started | — |
| L17 | urllib/socket/HTTP server | not started | — |
| L18 | HTTPX/Requests | not started | — |
| L19 | weakref/contextvars/copy | not started | — |
| L20 | contextlib | not started | — |

Maintain the project G01–G10 register in §6 and a separate record for the nine independent defense prompts. Summarize them only after the individual evidence has been reviewed.

| Module checkpoint | Requirement | Initial status | Actual evidence / unresolved issue |
|---|---|---|---|
| SC01 | L01–L04 | not started | — |
| SC02 | L05–L09 | not started | — |
| SC03 | L10–L12 | not started | — |
| SC04 | L13–L14 | not started | — |
| SC05 | L15–L16 | not started | — |
| SC06 | L17–L18 | not started | — |
| SC07 | L19–L20 | not started | — |
| Quality | X01–X08 as applicable | not started | — |
| Project | G01–G10, T01–T30, 14 focused cases, I01–I04, E01–E12 | not started | — |
| Independent assessment | Required knowledge assessments, practice bank and V01–V09 | not started | — |
| Final review | All gaps resolved, approved progression requirements verified | not started | — |

### 8.3 Diagnostic rubric — not a compensatory pass rule

The category roadmap proposes the following five weights and suggests 80/100 with no critical failures. Preserve that recommendation without presenting it as an approved stage threshold. Use the rubric as feedback for remediation; it does not relax this module's requirement that every mandatory competency be satisfied with appropriate evidence. An approved stage rubric, if available, governs formal scoring.

| Dimension | Maximum points | What evidence to inspect |
|---|---:|---|
| Correctness and contracts | 30 | L01–L20, X01–X02, project exact outputs/invariants and boundary cases |
| Independent implementation and explanation | 20 | X07, lesson independent activities, I01–I04, V01–V09 and actual defense |
| Negative tests and debugging | 20 | X05, observed failure and regression records, G07 and mutation evidence |
| Resource/security controls | 15 | X03–X04, native and simulated failure evidence, safe limits, cleanup, G04/G05/G09 |
| Documentation and reproducibility | 15 | X06/X08, E01–E12, actual commands, independent expectations, resource measurements and limitations |
| **Total** | **100** | Recommended diagnostic threshold: 80, not a substitute for mandatory gates |

For an optional diagnostic self-score, rate each dimension as `0` (no adequate evidence), `1` (partial demonstrated ability with unresolved gaps), or `2` (complete demonstrated ability within scope). Multiply the dimension maximum by the rating divided by two, then add the five values. This simple local scoring method is a proposed feedback convention only; it does not replace a lesson's own scoring scheme, judge external professional certification or override stricter approved governance. Do not assign a score for work not reviewed. Record the evidence and explanation behind each rating.

Two hypothetical decision examples (not assessed learner outcomes):

- Ratings of 2, 2, 2, 1, 2 give 30 + 20 + 20 + 7.5 + 15 = 92.5. If the resource-control deficit is an unclosed database connection, completion is blocked regardless of 92.5.
- Ratings of 2 in every dimension give 100. If a required native test or independent defense is not actually evidenced, the underlying full rating is unjustified, and even a recorded 100 cannot authorize progression. Correct the record and resolve the missing evidence.

### 8.4 Mandatory and optional work

| Classification | Scope | Completion treatment |
|---|---|---|
| Mandatory | All 20 lesson checks, including existing required independent exercises, mini-projects, assessments and failure evidence; applicable X gates; full project requirements, all G gates, required test cases/tasks/sublabs and evidence; independent defense and applicable approved policy | Must pass; unresolved critical, mandatory or safety issues block completion. |
| Conditional evidence | Platform-dependent link/permission behavior and timezone/network capability; only claim observed native behavior on an appropriate host; follow the owning lesson/project's explicit policy | If a required native check is blocked, find a suitable authorized environment or resolve under approved rules. A simulation is sufficient only for a requirement that permits simulated policy evidence. |
| Optional extension | Additional benchmarking, extra safe fixtures or comparison variants, extra third-party client implementation, named-zone capability check for the fixed-offset **core project**, actual networking for the mock-only **project sublab** | Record not run or completed separately; does not replace any required lesson work or count as extra credit against failure. |
| Deferred depth | Hostile archive/file handling beyond this trusted scope, production cryptography, advanced SQL, DSA proofs, asynchronous/concurrent HTTP, hard cancellation, system profiling and production deployment | Outside the mandatory module scope. Explain boundaries and reuse later. |

Actual named-zone practice in L01 and actual loopback exercises in L17/L18 are not waived by optional corresponding project extensions. Cross-platform claims are limited to the environments actually tested; running every exercise on Windows, Linux and macOS is not automatically mandatory unless approved rules require it. Record unsupported platform cases and avoid unsafe attempts to satisfy them.

## 9. Learning gaps, targeted revision and reassessment

A gap is a missing or incorrect capability demonstrated by evidence, not a low confidence rating alone. Classify its root cause (prerequisite, semantic misconception, incorrect algorithm, missing boundary, environment, resource ownership, unsafe design, inadequate test oracle, or evidence/assistance issue). Identify the exact failing requirement and repair it in isolation before returning to the integrated application.

| Observed gap | Likely owner | Targeted revision task | Required retest |
|---|---|---|---|
| Offset ignored, naive time guessed, duration negative after clock step | L01/L03; Module 07 encoding or C01 arithmetic | Hand trace two offset-bearing events and simulated clock jumps; identify units and conversion boundary. | Fresh UTC crossing, equivalent instants, naive rejection and exact deadline. |
| Incorrect decimal tie, approximate exact invariant, wrong sample denominator | L02/L04 | Compare literal decimal/rational calculation and sample/population definitions. | Independent exact expected values, nonfinite/zero-denominator/insufficient cases. |
| Incorrect grouping, history eviction, stale cache, unstable priority | L05–L07 | Draw bucket identities, LRU/key state and heap/tie trace. | Fresh duplicate/tie cases, eviction and configuration-change regression. |
| Exhausted iterator reused, unbounded pulls, effects in a sorting key | L08/L09; C01 loops/12 | Trace pull counts and key evaluation; remove unintended effects. | Fresh finite/infinite bounded source, adjacent groups, stable sorting and non-mutation. |
| Wrong path, overwrite, resource left open, unsafe archive operation | L10/L12/L20; 06–07 | Recreate a two-file private fixture, diagram ownership, stage output and enforce limits. | Native preservation/closure, injected replacement failure and partial acquisition. |
| Child command unsafe, status ignored or timeout swallowed | L11; 06–07 | Rebuild fixed operation contract; separate launch/status/timeout handling. | Actual trusted exit 0/nonzero/timeout and pre-launch rejection. |
| Partial transaction committed, connection left open | L13/L14; 06.05 | Trace pending/committed rows and logical unit, separate `closing` and transaction scopes. | Reopen persisted state after failure and commit-time violation; verify recovery and closure. |
| Digest treated as authenticity, malformed override accepted or secret exposed | L15/L16; 07.09 | Compare integrity/authentication contracts and layer validation. | Tamper/wrong-key and invalid-layer tests; inspect sanitized logs and remove exposed synthetic material. |
| Unbounded body, blind retries, timeout confused with job budget | L03/L17/L18 | Draw request lifecycle, separate error classes, explicit eligibility and shared budget. | Authorized loopback response cap/closure and controlled retry/deadline decisions. |
| Unwanted aliasing, weakref owns object, context binding leaked | L19/L20; object/context prerequisites | Draw graph and strong-owner scope; trace token restoration and LIFO exit. | Fresh nested failure, independent copied values and actual cleanup. |
| Passing suite misses a real defect or relies on copied solution | Module 09; X05/X07/X08 | Isolate expected oracle, restore meaningful assertion, implement a fresh case unaided. | Observe meaningful failure, restored full test suite, independent defense and truthful record. |

Reassessment cycle:

1. Preserve the failed result, exact expected behavior and revision. Stop unsafe operations; protect any owned resources and verify cleanup.
2. Reduce to a reproducible synthetic case; determine the owner lesson or prerequisite and the missing invariant. Record what was observed versus simulated.
3. Revisit only the relevant theory and guided activity, then write a new solution or correction independently. If help is permitted, record it; do not count that attempt as unaided.
4. Before executing, predict the repaired output and one related boundary/negative result. Retain the original failing case as a regression.
5. Rerun the failed case and affected regression suite in all required modes; inspect actual data, state, closure and resource limits. Where a capability is missing, retest on a suitable authorized environment or record the unresolved blocker.
6. Explain why the defect occurred and why the repair works without AI. Repeat with a fresh unseen variation. Reassess downstream evidence affected by the change (for example, timezone repair invalidates prior UTC-day manifests).
7. Update the tracker and record an actual revisit date. A delayed check after a day and a week follows the roadmap's retrieval-practice guidance; do not backdate an unperformed retry. If a critical problem remains, keep the gate blocked.

Suggested gap record (do not pre-populate results): requirement ID; failing evidence; expected vs actual; root cause; owner lesson/prerequisite; repair revision; independent fresh task; retest commands/results; cleanup; reviewer; remaining issue; status; next revisit date. If the source contract itself is inconsistent, record a documentation issue and seek correction rather than silently changing the test or acceptance target.

## 10. Final module exit and progression record

Before requesting progression, perform the following mandatory final review. This is a decision checklist, not evidence in itself. Each box must be supported by reviewed records.

- [ ] Applicable prerequisite diagnostics are resolved; actual interpreter, dependencies and capability limitations documented.
- [ ] All 20 lesson rows L01–L20 pass with an independent example, mechanism explanation, observed negative test and all existing required lesson activities; every subcategory exit is satisfied.
- [ ] All applicable cross-cutting gates X01–X08 pass, including no unresolved unsafe behavior, data/secret disclosure or uncontrolled resource use.
- [ ] The independently written project meets the exact brief: all G01–G10, all 30 core and 14 focused case requirements, I01–I04 and E01–E12 are verified. Required native tests are actual, permitted mocks are correctly labeled, and no critical case is skipped.
- [ ] Project normal and optimized tests pass, independent model covers at least 12 configurations, at least four meaningful defects are detected and the original restored and retested, and at least three actual duration observations are recorded.
- [ ] Knowledge assessments, module practice and V01–V09 independent defense are complete; all critical misconceptions have been corrected, applicable local thresholds met and fresh unaided work verified.
- [ ] Shared evidence, test, code review, security and project documentation requirements are satisfied under applicable approved policies; actual source revision and limitations are recorded.
- [ ] All required blockers and affected regression checks are resolved, all listed lesson links and project evidence are organized, and progression authorization is recorded where required.

| Decision field | Actual learner/reviewer record |
|---|---|
| Assessment date, learner and reviewer (self-review if applicable) | — |
| Lessons passed with observed evidence (of 20) | Not assessed |
| Subcategories satisfied (of 7) | Not assessed |
| Cross-cutting gates satisfied (of 8) | Not assessed |
| Project acceptance (G01–G10) | Pending learner evidence |
| Independent defense and knowledge results | Pending learner evidence |
| Diagnostic score, if reviewed and applicable | Not scored |
| Unresolved mandatory / critical issues | Not assessed |
| Platform and scope limitations | — |
| Approved stage rule/version and authorization reference | Pending verification |
| Learner module status | not started |
| Progression decision | Not yet established |

**Decision rule:** Award `passed with observed evidence` only when every mandatory condition is satisfied, the actual evidence is reviewed and applicable approved progression requirements are fulfilled. If evidence is still being produced, record `in progress`; if a mandatory prerequisite, critical test or required authorization is unresolved, record `blocked`. Do not infer formal approval from a self-review or assume that an absent governance record waives its requirements. The completed gate can be used as an evidence package for the appropriate approval decision, but does not create formal curriculum freeze by itself.

### Next curriculum dependency

Once the learner's module completion has been established, continue to Module 15 — Bytes, Binary Data and Advanced Text Processing according to the approved roadmap. Transfer the bounded reads, timestamp/encoding distinction, incremental hashing, explicit byte limits, archive metadata and cleanup evidence. Later security, concurrency, profiling, DSA and Data Engineering modules build on the relevant mechanisms. Do not re-teach or prematurely implement their advanced depth here.

The next **document-design** position after this file is 57/88 (25/26), `practice-questions.md`; the final module supporting file is `roadmap-Standard-Library-Toolkit.md`, 58/88 (26/26). Their generation is a separate workflow from actual learner completion. No future document or learner result is implied by this gate.
