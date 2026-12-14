# Secure Configuration and Secret-Redaction Tests

**Lesson:** 17.11 | **Module:** 17-Secure-Python-Coding | **Subcategory:** SC03-Secrets-Cryptography-and-Secure-Configuration  
**Curriculum:** 02-Python Programming & DSA / 01-Programming & Computational Thinking / C05-Software Quality, Security and Production Engineering  
**Sequence:** Category position 25/69; module position 09/18 (scheduled inventory).  
**Baseline:** Python 3.13 | **Study estimate:** 3–5 hours, plus independent implementation and remediation as necessary.  
**Scope:** Local application configuration and diagnostic confidentiality; not an enterprise secret-management deployment.

## 1. Purpose, prerequisites and learning outcomes

In the previous lesson you learned what secrets are, how tokens differ from passwords, and why secure randomness, cryptographic algorithms, expiration and revocation matter. A correctly generated token can still be stolen if your Python application prints its configuration at startup. A strong encryption algorithm cannot protect information that your own application has already placed in a plaintext log.

This lesson teaches the next layer: securely delivering configuration to a program, validating it before work begins, restricting where sensitive values may travel, and proving that ordinary and failure-path diagnostics do not reveal those values in the interfaces you test.

### 1.1 Entry requirements

| Knowledge | Required capability | Remediation |
|---|---|---|
| M06 exceptions and resource ownership | Raise a domain exception; handle expected errors; close a resource in `finally` or `with` | Review validation boundaries and exception chaining |
| M07 logging and environment configuration | Explain stdin/stdout/stderr and `os.environ`; distinguish logger from print | Write a small local CLI with a fixed diagnostic |
| M09 testing and debugging | Use `pytest.raises`, `monkeypatch`, `caplog`, `capsys` and a test double; understand regression-first correction | Write a test for missing configuration and capture one safe log |
| M10/11 data models and interfaces | Understand dataclasses, annotations and runtime type checks | Create a two-field dataclass and inspect its representation |
| M17.01, .08, .10 | Identify untrusted inputs, trust boundaries and resource limits | Draw a flow from environment to application to log sink |
| M17.05 | Explain credential exposure, token scope, expiry and revocation | Classify a dummy token, public setting and password |

Before continuing, answer three questions without AI: Does an environment variable necessarily contain a secret? Does `field(repr=False)` encrypt a field? What would a negative test asserting that a token is absent from an empty log prove? If any answer is unclear, revisit the prerequisites before writing the implementation.

### 1.2 Intended competencies

You should be able to:

- Design an explicit classification and configuration contract, distinguish sources from secret stores, and decide where defaults are permitted.
- Read an approved environment mapping, validate type, length, format and meaning, and reject incomplete configuration before acquiring sensitive resources.
- Design safe `.env.example` and ignore policies and explain why neither is access control.
- Keep raw secrets out of representations, formatted events, exception messages, stdout and stderr; explain the limitations of each mechanism.
- Use structured allowlisted events and handler filters as separate layers. Describe how logger propagation and exception formatting can defeat incomplete redaction.
- Prove positive evidence and negative confidentiality assertions with synthetic data and real local handlers; distinguish a unit, integration and CLI test.
- Plan credential rotation, revocation and recovery after a leak, and state the remaining risks before claiming readiness.

### 1.3 Study approach and safety boundary

Read sections 2–5, predict the examples, implement section 6 exactly once, trace the calls, run the tests, deliberately challenge a control in a disposable copy, then complete section 8 independently. All examples use explicitly fictional values. Never substitute a real token, API key, password, private key, confidential request, system environment dump, or personal configuration. Do not send anything to an external endpoint or operate a real secret manager for this exercise. Use a private, temporary workspace and a normal unprivileged account. No network, cloud, paid service or real database is required.

## 2. Configuration, secrets and application trust boundaries

### 2.1 What is configuration?

Configuration is information that changes how a program runs without requiring a change to its source code. A report worker might accept its operating mode, maximum batch size, upstream service location and timeout. The program also needs credentials to authenticate to an upstream service. Both can arrive through configuration, but the security requirements differ.

Think of a building: the opening hours are configuration, while the master key is a credential. Changing opening hours does not require treating them as a master key. You still protect their integrity so an unauthorized person cannot change when the building is open. Similarly, confidentiality and integrity are different properties of application configuration.

| Classification | Examples | Appropriate treatment |
|---|---|---|
| Public/non-sensitive | Approved mode, retry limit, feature identifier | Validate and disclose only where operationally useful |
| Internal | Internal topology, filesystem locations, unpublished model identifier | Restrict to authorized audiences; avoid unnecessary disclosure |
| Secret | API token, private key, password, database credential | Limit access and lifetime; never emit raw values |
| Sensitive personal/business data | Customer IDs, prompts, financial inputs, document text | Minimize, restrict, and apply domain-specific privacy rules |

A hostname or path is not inherently public just because it is not a password. A timeout is generally safe to expose in this lab, but a combination of supposedly safe fields might reveal sensitive operational information in another system. Classify in context. Integrity-protect the source of both secret and non-secret settings: changing a destination or enabling debug output could cause later disclosure even if an attacker cannot read the secret directly.

### 2.2 Configuration is a delivery channel, not a vault

A **secret manager** is a system that stores and controls access to protected values. It may supply authenticated retrieval, access auditing, versioning and lifecycle policies. A **configuration source** supplies settings to a program. A file, operating-system environment variable or command-line argument does not automatically acquire secret-management properties.

Typical production flow:

```text
Trusted deployment identity
      | requests least-privilege access
      v
Secret manager / issuer ---- access policy, expiration, rotation
      | approved delivery mechanism
      v
Process configuration boundary --> validated private Config
      |                               |
      | approved credential use       | public projection only
      v                               v
Service adapter                    Diagnostic event API --> log sinks
      |
      v
Authorized dependency (outside this local lab)
```

Threats include a compromised deployment identity, excessive permission, an untrusted override, a diagnostic that exposes data, a dependency that logs credentials, and an expired credential retained in a running process. The diagram does not imply any of these systems are implemented by the lab. It shows where responsibility changes. The issuer owns credential validity; deployment owns approved delivery; application code owns data minimization and safe consumption; the logging platform owns access, transport, retention and sink protection.

### 2.3 Environment variables: how they reach Python

On a conventional OS, a parent process starts a child with an environment: a set of string key-value entries. Python exposes a mapping through `os.environ`. `os.environ.get("LAB_MODE", "local")` returns a value or the supplied default when the key is absent. `os.getenv` provides an equivalent lookup interface. An empty string is present, not missing. This distinction is essential when a required secret is blank. On Windows, key names are normalized to uppercase by `os.environ`; choose consistent names on every platform.

The mapping is initialized by Python from the environment. Updating `os.environ` changes the process environment; it is not a live view of a vault or an arbitrary external process. Setting a value inside one process does not update its parent's environment. Child processes typically inherit the environment unless given an explicit one, so unrestricted subprocess inheritance can disclose unnecessary credentials. Revisit M17.04 for controlled executable and environment design.

An environment value can be read by code within the process. Depending on OS access controls and deployment settings, authorized debuggers, monitoring tools, child processes, crash reports or privileged users may see it. A variable does not become encrypted simply because its name contains `SECRET`. Avoid broad access to process inspection. Never display the whole environment, even while investigating a startup failure.

**Configuration lifecycle:** launch → read approved names → validate values → build application state → use only necessary fields → release resources on shutdown. The lab reads at call time rather than module import, which makes tests isolated and supports explicit configuration snapshots. A validated snapshot does not update by magic when the environment changes. Refresh or restart policies belong to the application and deployment architecture; do not promise immediate revocation of a cached credential.

| Source | Benefit | Risk and appropriate use |
|---|---|---|
| Hard-coded constant | Simple, reproducible | Fine for safe defaults; never for live credentials |
| Environment variable | Convenient injection at process startup | Inheritance, inspection, memory and accidental dumps; not encrypted storage |
| `.env` file | Convenient local development | Plaintext, backups, sync, accidental commits and ambiguous precedence |
| Command-line option | Explicit per invocation | May appear in process listings and shell history; prefer it for non-secret settings |
| Protected file / secret mount | Can use filesystem access controls | Permissions, symlinks, file lifetime, snapshots and stale contents require design |
| Secret manager | Central policy and lifecycle support | Identity, availability, bootstrap, caching, permissions and operational costs remain |

### 2.4 Threat register: local report worker

The worker in section 6 requires a synthetic upstream credential, a mode and a timeout configuration value. It calls a fake adapter, not a real service. The lab assumes trusted Python source, trusted interpreter, isolated workspace, known diagnostic handlers and no adversarial code in the process. Values from the environment are untrusted until checked. The adapter may return or raise an exception containing sensitive details. It is assumed not to write independently to arbitrary sinks; a real dependency requires a separate review.

| ID | Asset and failure scenario | Control | Verification and owner | Residual risk |
|---|---|---|---|---|
| T1 | Missing credential silently enables access | Required nonempty token, no fallback credential | Startup rejection/no adapter call; application | Shape check does not authenticate token |
| T2 | Wrong type, mode or timeout changes behavior | Bounded schema and explicit parsing | Parametrized boundary tests; application | A valid value may still be unauthorized |
| T3 | Configuration object leaks through repr | Exclude secret from generated repr; explicit public projection | Representation tests; application | Serialization, direct access and memory still contain it |
| T4 | Invalid input appears in diagnostic | Fixed error code, no raw value | Error and stream tests; application | Debuggers or crash reporters can inspect locals |
| T5 | Adapter exception exposes credential | Handle expected errors; fixed outer failure event | Fault injection; adapter owner/application | Independent adapter logging is outside this wrapper |
| T6 | Accidental raw logging reaches configured sink | Fixed event API, handler allowlist, no exception/stack payload | Real handler and file tests; application | Unconfigured handlers may receive raw records |
| T7 | Empty/missing logs make redaction test pass | Require known event sequence in each sink | Positive and negative assertions; reviewer | No guarantee of every possible path |
| T8 | Old value retained after rotation | Fresh snapshot on explicit reload; revoke at issuer | Snapshot demonstration and lifecycle plan; deployment/issuer | No distributed reload or revocation implementation |

Keep this threat register beside the test plan. If you add a telemetry exporter, exception reporter or worker child, add it to the diagram and register before deploying. Redaction tests do not replace identity, authorization, operating-system isolation or secret-manager policy.

## 3. Secure configuration design and validation

### 3.1 Classify before reading, validate before using

A safe configuration loader has a small, explicit input contract. It reads only required names; applies defaults only where explicitly approved; rejects missing required values; converts string types deliberately; validates the result; then constructs a typed object. The type annotation `timeout_seconds: int` documents a contract but cannot make an environment string into an integer. Neither annotations nor a frozen dataclass automatically validate values.

For this lesson use the following author-defined policy (not a real provider token format):

| Key | Contract | Default / error |
|---|---|---|
| `LAB_MODE` | exact `local` or `test` string | absent → `local`; invalid → `mode_invalid` |
| `LAB_TIMEOUT_SECONDS` | ASCII decimal spelling, 1–30 inclusive, no sign, whitespace or leading zero | absent → `5`; invalid → `timeout_invalid` |
| `LAB_API_TOKEN` | 16–128 ASCII letters, digits, underscore or hyphen; treated as opaque | absent/None/empty → `token_missing`; invalid → `token_invalid` |
| Everything else | not part of application contract | ignored, never copied to summary |

The accepted token shape is a narrow educational policy, not a cryptographic entropy test. A string of repeated letters can pass it; it still has weak unpredictability. A production application must use the actual issuer's format and authentication mechanisms. Treat secrets as opaque: do not lowercase, trim, Unicode-normalize, truncate or convert a secret just to make validation pass. This might alter the credential. For non-secret fields, normalization can be appropriate if the contract documents it. The lab deliberately rejects surrounding whitespace so deployment errors are visible.

Fail-fast means a missing or malformed setting stops the operation before the adapter is called. It does not mean the application must terminate the whole process for every bad user request. Here startup is a process-level operation and explicit exit codes are appropriate. For a request-time boundary, return a safe error through the relevant interface rather than killing the server.

### 3.2 A worked validation trace

Predict the results before looking at the right column:

| Input (fictional) | Interpretation | Outcome |
|---|---|---|
| `LAB_API_TOKEN` absent | missing required data | reject, no fake adapter |
| `LAB_API_TOKEN=` | present but empty | reject, no fake adapter |
| `LAB_API_TOKEN=LAB_ONLY_SENTINEL_42` | shape matches | continue |
| `LAB_TIMEOUT_SECONDS=30` | upper inclusive boundary | integer 30 |
| `LAB_TIMEOUT_SECONDS=31` | numeric value exceeds policy | reject |
| `LAB_TIMEOUT_SECONDS=５` | Unicode decimal digit, not approved ASCII spelling | reject |
| `LAB_MODE=LOCAL` | not exact approved enumeration | reject |

The order of checks also matters. For a timeout, first establish it is a string, then limit the length, then check a bounded pattern, then call `int`, then check numerical range. Converting first may accept undesirable spellings or incur unnecessary work. For a token, reject out-of-bound length before matching. Python short-circuit `or` stops at the first true condition, so `len` is not called on a non-string if the type check already rejected it.

Use explicit `raise ConfigError` at runtime rather than `assert` because optimized Python can remove assertion statements. Use `assert` in tests to compare observed behavior to independent expected results. This is a security boundary, not a development-only invariant.

### 3.3 Secure defaults, configuration precedence and change management

A default can be helpful for safe mode or bounded numeric settings. A default credential, unauthenticated bypass, public debug endpoint or automatic TLS disable is not a safe fallback. Do not implement `token = supplied or default_secret`. For a required secret an empty value is a configuration error, not permission to use another credential.

Precedence means which source wins when multiple sources set one key. Our core lab uses exactly two levels: environment value if present, otherwise an explicit non-secret default. A blank environment value wins as supplied and is then rejected. It does not silently fall back. In a development extension you may load a reviewed local `.env` below existing environment values, but only after explicitly choosing the file. Module 18.12 owns full precedence policy across files, environment and command-line options.

A setting such as mode must not implicitly authorize privileges. A local debug mode should not log secrets. In the lab both modes follow identical redaction and token requirements. Configuration-file access must be authorized; users should not be able to point a production worker to an arbitrary override file. Treat endpoint overrides as a separate security boundary (M17.06), not merely a string setting.

### 3.4 `.env`, `.env.example` and `.gitignore`

A `.env` file is ordinarily a text file holding name/value pairs. Python itself does not automatically parse it into the process environment. A tool such as `python-dotenv` can parse it. The grammar depends on the loader: quoting, comments, expansion and empty/bare values have tool-specific behavior. Do not `source` arbitrary `.env` files in a shell; a shell interprets code. Do not build a simplistic general-purpose parser that silently mishandles quoting or expansion. Prefer a maintained parser, an explicit path, a reviewed dependency and subsequent schema validation.

Create a `.env.example` file only in your disposable exercise folder:

```dotenv
# Document safe defaults and required keys; contains no credentials.
LAB_MODE=local
LAB_TIMEOUT_SECONDS=5
LAB_API_TOKEN=
```

This template is intentionally non-runnable until a synthetic credential is provided. Never include a realistic or live value. Developers copy it privately and supply their own approved test configuration. A suitable starter `.gitignore` for this layout is:

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
.pytest_cache/
*.log
*.jsonl
```

These rules apply to untracked files. They do not erase previously tracked content, history, already uploaded artifacts, forks or backups, nor do they prevent forced additions. Review tracked files and commit diffs before pushing. If you detect an actual leak, follow the incident process in section 5.3 instead of relying on a history rewrite. On POSIX a private development directory and file mode such as owner-only read/write are useful controls; Windows uses access control lists. Do not apply permission commands to real files for this lab. `.gitignore` is not filesystem permission or encryption.

For local development, `dotenv_values(path, interpolate=False)` returns a mapping without installing it into the process environment. Disabling variable expansion avoids unexpected substitution for this narrow example. `load_dotenv(dotenv_path=path, override=False)` instead mutates `os.environ` and preserves existing values by default. Neither verifies source provenance or applies your domain schema. The core implementation deliberately does not use auto-discovery or require a `.env` loader; production must explicitly decide delivery policy.

Optional demonstration: if approved `python-dotenv` 1.2.2 is already installed in your isolated environment, save the following as `dotenv_demo.py` in the lab directory. It creates a tiny fictional `.env`, parses it, checks a non-secret field, and removes the temporary directory. It does not import any real file or alter your environment. Do not install packages from arbitrary links or use the optional workflow when your environment is not approved.


```python
from pathlib import Path
from tempfile import TemporaryDirectory

from dotenv import dotenv_values


def main():
    with TemporaryDirectory() as directory:
        path = Path(directory) / ".env"
        path.write_text("LAB_MODE=test\nLAB_TIMEOUT_SECONDS=5\nLAB_API_TOKEN=\n", encoding="utf-8")
        values = dotenv_values(path, interpolate=False)
        print("Mode:", values["LAB_MODE"])
        print("Credential must be supplied:", values["LAB_API_TOKEN"] == "")


if __name__ == "__main__":
    main()
```

Expected output:

```text
Mode: test
Credential must be supplied: True
```

If you extend this exercise to merging mappings, define approved keys and precedence in advance, validate the merged values, and do not dump the resulting dictionary. A parser result is not a validated configuration. You may deliberately leave an unset key absent or mark it empty; choose one rule and test it. Real secret mounts and provider-specific SDKs are not required for this course lesson.

## 4. Secret flow, diagnostic redaction and safe events

### 4.1 Why confidentiality leaks occur without an attack on cryptography

A bearer credential grants authority to whoever can present it to the relevant service until the credential becomes invalid. If it appears in a diagnostic, every system that stores or transports that diagnostic may now be part of the credential's exposure surface. Logs are often retained longer and read by more identities than the application itself. This increases the number of copies and complicates incident cleanup.

```text
             private Config --> adapter (authorized credential consumer)
                 |   X
                 |   X  never send raw config/token/exception
                 v
          public projection --> event API (approved fields only)
                                    |
                                 LogRecord
                                    |
                      +-------------+-------------+
                      |                           |
                handler/filter A             handler/filter B
                      |                           |
                   stderr                    local file
```

The real architecture may add distributed traces, crash capture, analytics, support attachments, job queues, subprocess streams and metrics. A filter in handler A does not necessarily protect handler B. Avoid moving secrets into an event at all; use sink defenses as a second layer.

Distinguish four operations:

| Operation | Meaning | Example and limitation |
|---|---|---|
| Omission / minimization | Never include a private field in the diagnostic | Construct a new dictionary from explicitly permitted keys; preferred |
| Redaction | Remove or replace protected content before disclosure | Replace credential field with a fixed marker; identify all relevant fields |
| Masking | Retain a limited part of a value | Partial token display may still disclose information; use only when specifically justified |
| Encoding / encryption / hashing | Transform data for another property | JSON escaping is not confidentiality; encryption needs keys; a digest may permit correlation or guessing |

Use a public credential identifier supplied separately by an issuer, when available and safe, rather than deriving a diagnostic identifier from the credential itself. Avoid logging even hashes of secrets unless a reviewed security design requires it. Removing a secret from final text after it has entered a queue, raw record or telemetry exporter is too late for those earlier copies.

### 4.2 Object representation and serialization

When Python displays an object, `repr(obj)` aims to provide a developer-facing representation, while `str(obj)` aims at readable text. Dataclasses generate `__repr__` using their fields unless excluded. A naive configuration dataclass with a field called `api_token` may display the token during a debug print, exception formatting, collection representation or IDE inspection. The solution in this lab is `field(repr=False)` plus a deliberately small `public_summary()` method.

Important distinctions:

- `repr=False` excludes a field from the generated dataclass representation. It does not remove it from `asdict`, direct attribute access, object inspection, serialization or memory.
- `frozen=True` prevents ordinary attribute reassignment through the dataclass interface; it does not encrypt or sandbox attributes, and does not guarantee deep immutability of nested mutable fields.
- Do not pass an entire `Config` object to logging even with a safe current repr. A future change, JSON exporter or custom object encoder may expose new fields.
- Do not use ordinary string equality or configuration object equality as a credential verifier; credential authentication is a separate mechanism as discussed in M17.05.

A public projection uses *positive* selection. Start from an empty dictionary and select two known public values. Do not copy every attribute and remove a list of names like `password`, `token` and `key`. A future field called `provider_credential` would bypass the denylist. Explicit data classification plus projection is easier to audit than recursively walking every object.

### 4.3 Exceptions, chaining and diagnostics

A Python exception can retain its arguments and a traceback that refers to stack frames. Its string representation can include data supplied to the exception constructor. A library error might include a URL with credentials, request headers, configuration contents or a failed response body. Raw exception logging is therefore unsafe by default at a boundary handling secrets.

An illustrative anti-pattern (do not execute with real values):

```text
raise ValueError("Invalid token: " + raw_token)
logger.exception("Startup failed")
```

Even a constant message passed to `logger.exception` can include the active exception and traceback. `exc_info=True` behaves similarly when an exception is active. An outer exception raised from another can show the cause. Suppressing displayed context with `raise ... from None` is not secure erasure; the exception context and local data may still be inspectable. Likewise, returning a fixed safe error is not equivalent to removing the secret from memory.

Prefer a stable error code generated by validation itself (e.g. `token_invalid`). Do not put raw input into the error object. For expected adapter failures, report a fixed categorized event, not the exception object. At a top-level command boundary, an unexpected `Exception` may be mapped to a generic failure and nonzero status to prevent raw tracebacks from reaching user-visible output. Do not use broad catches everywhere: they obscure defects and can mask failures. Handle expected errors specifically, preserve failure status, and investigate in a controlled reproduction with synthetic data. `KeyboardInterrupt`, `SystemExit`, fatal signals and all infrastructure-level crash capture are not covered by an `except Exception` block.

### 4.4 How Python logging processes an event

For a normal logger call the important stages are:

1. Level check: a logger determines whether the call is eligible to produce a record.
2. Record construction: message template, arguments, severity, metadata and optional exception/stack information are captured in a `LogRecord`.
3. Originating logger filters may accept, reject or transform a record. It is then offered to the applicable handlers.
4. Each handler applies its own level and filters, then formats and emits the record to its stream, file or other sink.
5. Propagation may offer the same record to ancestor handlers. Ancestor logger levels and filters are not reapplied to a propagated record, although the handlers' own controls still operate.

`logger.info("mode=%s", mode)` delays interpolation until formatting. It is useful for efficiency but **not a confidentiality control**: the raw value remains in `record.args`, potentially before your formatter sees it. Structured `extra` attributes likewise become record data and may be inspected by serializers. Logging at DEBUG is not inherently safer than INFO; a deployment can change thresholds. Do not put secrets in lower-level log messages under the assumption they will never be enabled.

A formatter decides the rendered message, whereas a filter controls which records proceed (or how they are modified). A logger filter is attached to a particular logger; a handler filter is attached to a particular output path. Python 3.12 introduced support for returning replacement `LogRecord` objects from filters. Earlier versions require older filter semantics. Our lab uses a portable boolean filter, does not mutate records, and rejects unapproved messages before interpolation. This is safer for this very small fixed-schema worker than attempting to scrub arbitrary messages from every library.

Why not blindly attach a regular-expression redactor to the root logger? It may miss records from descendants, named loggers with propagation disabled, exception data, `extra` fields, nested objects, multiline values, encoded variants, raw stdout and independent telemetry. A handler filter that changes a record in place can also affect other handlers receiving the same object. A transformation-based filter must be carefully scoped and verified; it is not a universal solution.

### 4.5 Structured logs: useful evidence without secrets

Structured logging represents events using predictable fields rather than arbitrary concatenated text. In the lab use JSON Lines, one complete JSON object per line. The formatter outputs just the approved JSON message. `json.dumps` handles quoting and escaping, but it serializes whatever you supply; it is not a redactor. A structured event containing `{"token": "..."}` is just as sensitive as a text log with the same value.

Allowed event contract:

| Event | Additional public field | Severity | Meaning |
|---|---|---|---|
| `startup_ok` | `mode`: local/test | INFO | Configuration validated |
| `startup_rejected` | `code`: fixed error enumeration | WARNING | No adapter invocation |
| `report_ok` | none | INFO | Local fake returned normally |
| `adapter_failed` | none | ERROR | Expected adapter error |
| `internal_failed` | none | ERROR | Unexpected application failure at CLI boundary |

No raw requests, raw exceptions, environment dictionaries, config objects, tokens, headers, exception tracebacks, stack payloads, secret identifiers or arbitrary user-provided strings. JSON lines are generated only from a finite set of known events. `APPROVED` maps canonical JSON messages to exact severity; `ApprovedEventFilter` rejects records whose message is not in that mapping or whose argument/exception/stack fields are populated. It is not a general log sanitizer and it does not inspect every extra attribute. A serializer that outputs the entire record would require an independent schema and tests. The lab owns only the handler using the fixed `%(message)s` formatter.

If a logging record contains a forged but allowlisted message, it may pass this filter. The filter enforces the shape of emitted diagnostics, not the authenticity of an event or authorization of a caller. A trustworthy audit trail requires stronger integrity, identity, access and retention controls. Do not treat educational output as compliance-grade audit logging.

### 4.6 Testing the absence of a secret is not enough

Suppose your test captures an empty log and searches for a dummy secret. The search succeeds because the token is absent. But the logger might be disabled, the wrong logger captured, or the event dropped. To establish useful evidence you need both:

```text
Independent expected event sequence == observed event sequence
AND synthetic secret absent in each tested output path
AND private operation receives exactly the approved inputs (when valid)
AND invalid configuration produces no adapter call
```

Use a unique fictional sentinel such as `LAB_ONLY_SENTINEL_42` and another distinct value for an unrelated setting. Use `caplog.records` for raw `LogRecord` objects and `caplog.text` for pytest's rendered view; use `capsys.readouterr()` for Python-level stdout and stderr. Neither automatically proves what a separate handler, native library, child process or external exporter emitted. Use actual stream/file output and explicit child capture for those tested interfaces. `capfd` is useful when file-descriptor-level output matters. `caplog` normally adds a handler to the root logger; it will not observe a non-propagating private logger unless deliberately attached. Its records are phase-specific. If fixture setup or teardown emits events, explicitly inspect those phases as well. The lab fixtures do not emit diagnostic data during those phases.

Avoid tests that leak the very data they are detecting: failure reports from pytest may display actual values, `--showlocals` may expose local variables, parameter IDs can embed input data and live logging may display unredacted records. Use fake values, safe IDs, a fixed failure message for confidentiality assertions and an isolated test report. Never run a deliberate leak test on real secrets or shared CI logs. Raw test capture itself is a diagnostic sink; treat it as such.

## 5. Credential lifecycle and recovery awareness

### 5.1 Storage, retrieval and consumption

Credential handling is a lifecycle, not a single `getenv` call. Limit how many services receive each secret. If a report worker only reads one resource, it should not have an administrator credential. Prefer distinct service identities, limited scopes, short lifetimes where supported, secure transport and restricted access to secret storage. Avoid passing credentials through URLs or command arguments; these surfaces often appear in diagnostics. Transport security still does not protect values logged at the receiving process.

Do not derive encryption keys from arbitrary configuration strings. Do not invent custom encryption to hide secrets from logs. Reuse established cryptographic libraries and issuer policies from M17.05. Avoid unnecessary copies, release resources, and acknowledge that Python strings cannot be reliably scrubbed from memory through ordinary deletion. If secure memory management is a hard requirement, choose a design and runtime appropriate for that threat, with specialist review.

### 5.2 Rotation, revocation and stale snapshots

Rotation means replacing a credential with a new one and switching authorized consumers. Revocation means invalidating the old credential at its authority. Simply deleting an environment variable in a client process does not revoke a token elsewhere. A normal planned change may use a controlled overlap to avoid downtime, provided issuer policy supports it. For suspected compromise, containment and rapid invalidation take priority; overlap is a risk decision, not an automatic rule. For human passwords, do not conflate service-secret rotation with indiscriminate periodic password changes.

A planned service-token rotation design has a versioned credential reference, documented owner, authorized issuance, secure delivery, validation before activation, safe health checks and confirmation that old credentials are rejected. Failed new configuration should not activate a partially initialized worker. Rollback must not reintroduce a revoked or compromised credential. An immutable configuration snapshot may intentionally retain the old value until restart; the test in section 6 demonstrates this behavior. It is not a rotation engine.

### 5.3 If a real secret is accidentally disclosed (conceptual runbook)

| Step | Operator action | Evidence without secret disclosure |
|---|---|---|
| 1. Contain | Stop the leaking path; restrict access to affected logs; notify responsible security/operations owner | incident reference and affected component |
| 2. Revoke | Invalidate compromised credential through its authorized issuer promptly; account for downstream sessions if relevant | issuer confirmation and safe credential reference |
| 3. Replace | Issue new appropriately scoped credential and deliver through approved channel | version reference, rollout status |
| 4. Assess exposure | Determine time window, affected sinks, copies, backups, recipients and possible misuse; preserve necessary evidence under policy | access review and timeline, not raw values |
| 5. Fix and verify | Remove exposure at origin, add synthetic regression tests, confirm safe events and correct operation | test results and reviewed diff |
| 6. Recover | Resume operations after owner approval, verify old value rejected and new configuration valid; review retention/access policy | health evidence and follow-up owner |

Do not copy the leaked value into a ticket, chat, AI prompt or incident report. Do not destroy forensic evidence without authorization. Deletion and history cleanup may be necessary but cannot establish that nobody copied a credential. Revocation and incident response remain essential. If a secret manager is unavailable, the availability policy must be decided explicitly; do not fall back to a hard-coded privileged secret. No step above requires you to operate a real issuer in this lab. Practice the sequence using fictional identifiers on paper.

## 6. Guided practical implementation — local report worker with secure diagnostics

### 6.1 Project contract and environment

Build a small CLI-like report worker. It validates only three known environment values, passes the credential only to a fake local adapter, emits fixed JSON events, rejects unapproved logging records at its configured handler and never intentionally exposes a credential in success or error output. It performs no HTTP call, report storage, authentication, cryptography, or actual timeout enforcement. The adapter accepts a timeout setting solely to illustrate configuration delivery. The use of a synthetic sentinel is intentional; no real identity or service is required.

Create a new disposable directory containing:

```text
secure-config-lab/
├── .env.example
├── .gitignore
├── secure_config_lab.py
├── test_secure_config_lab.py
└── dotenv_demo.py          # optional
```

Use the reviewed environment management workflow of M08. For the core lab only the Python standard library and pytest are required. Baseline CPython 3.13; the test commands below target pytest 9.0.2. Optional `python-dotenv` 1.2.2 is separate. These are reproduction versions, not claims of latest or security clearance. If a vetted local environment is already available, use it. Otherwise provision a new isolated environment from approved packages through your established dependency workflow; never install unreviewed packages into the system interpreter.

```bash
python --version
python -m pytest --version
python -m pytest --collect-only -q
python -m pytest -q --tb=short
```

The last two commands apply after creating the two Python files. Do not enable live logging or local variable dumps during a confidentiality exercise. The POSIX subprocess test uses a minimal child environment; it is intentionally skipped on non-POSIX systems rather than claiming unsupported compatibility. Other tests use standard Python APIs. Use a normal account and clean up only your disposable directory after saving safe evidence.

| Requirement | Acceptance criterion |
|---|---|
| S11-01 Required secret | Missing, empty, malformed, too short or long → explicit error; no default credential |
| S11-02 Validated non-secret settings | Exact mode, timeout 1–30; boundary inputs and type mismatches tested |
| S11-03 Public projection | Token excluded from generated repr and summary; demonstrate why serialization still contains it |
| S11-04 Startup isolation | Any configuration rejection prevents fake adapter invocation; fixed warning only |
| S11-05 Legitimate use | Valid configuration supplies exact synthetic token and timeout to adapter; two approved events |
| S11-06 Error confidentiality | Expected adapter error and unexpected CLI error produce stable failure events; no raw exception text |
| S11-07 Sink policy | Real configured handler rejects raw, interpolated, exception-bearing, stack-bearing and unknown events; positive approved event remains |
| S11-08 CLI evidence | Success exit 0/stdout, startup rejection exit 2, failure exit 1; tested log outputs contain no sentinel; environment snapshot behavior and cleanup verified |

### 6.2 Step-by-step design before implementation

1. Write down the key schema in section 3.1 and the eight requirements. Predict the event sequences for success, invalid mode, missing token and adapter error.
2. Draw the boundary between `load_config` and `run`. Keep value validation separate from business behavior. Accept a mapping rather than reading global environment from every helper.
3. Implement a fixed public error contract and a data model. Use a `public_summary` projection, not a general serialization function.
4. Design a finite event vocabulary and a handler policy. Use an isolated logger rather than global root reconfiguration. Own the stream handler and detach/close it at the entry point. The caller owns the stream.
5. Use a callable adapter for controlled failure injection. Do not pass the entire configuration when only two fields are needed.
6. Implement the CLI boundary: success text on stdout, diagnostics on stderr, explicit status codes. Unexpected exceptions from the inner application become a fixed failure event; the implementation is not a universal crash sanitizer.
7. Write unit and integration tests from the contract, then challenge at least one control. Do not delete or relax tests to obtain green output.

### 6.3 Complete implementation: `secure_config_lab.py`


```python
"""Synthetic configuration and diagnostics lab; no network or real credentials."""
import json
import logging
import os
import re
import sys
from collections.abc import Callable, Mapping
from dataclasses import dataclass, field

MODES = frozenset({"local", "test"})
CONFIG_CODES = frozenset({"mode_invalid", "timeout_invalid", "token_missing", "token_invalid"})
TOKEN_PATTERN = re.compile(r"[A-Za-z0-9_-]{16,128}", re.ASCII)


class ConfigError(ValueError):
    """Only fixed, public error codes are permitted."""

    def __init__(self, code: str):
        super().__init__(code if type(code) is str and code in CONFIG_CODES else "configuration_invalid")


@dataclass(frozen=True)
class Config:
    mode: str
    timeout_seconds: int
    api_token: str = field(repr=False)

    def public_summary(self) -> dict[str, str | int]:
        return {"mode": self.mode, "timeout_seconds": self.timeout_seconds}


def load_config(env: Mapping[str, str]) -> Config:
    """Read only named keys from a trusted mapping of untrusted values."""
    mode = env.get("LAB_MODE", "local")
    if type(mode) is not str or len(mode) > 5 or mode not in MODES:
        raise ConfigError("mode_invalid")
    timeout = env.get("LAB_TIMEOUT_SECONDS", "5")
    if type(timeout) is not str or len(timeout) > 2 or not re.fullmatch(r"[1-9][0-9]?", timeout):
        raise ConfigError("timeout_invalid")
    seconds = int(timeout)
    if not 1 <= seconds <= 30:
        raise ConfigError("timeout_invalid")
    token = env.get("LAB_API_TOKEN")
    if token is None or (type(token) is str and token == ""):
        raise ConfigError("token_missing")
    if type(token) is not str or not 16 <= len(token) <= 128 or not TOKEN_PATTERN.fullmatch(token):
        raise ConfigError("token_invalid")
    return Config(mode, seconds, token)


def event_json(event: str, **fields: str) -> str:
    """Canonical serialization; not a redactor or validator by itself."""
    return json.dumps({"event": event, **fields}, sort_keys=True, separators=(",", ":"))


# Finite set of approved messages and their severities. No raw user fields.
APPROVED = {
    event_json("startup_ok", mode=mode): logging.INFO for mode in MODES
}
APPROVED.update({event_json("startup_rejected", code=code): logging.WARNING for code in CONFIG_CODES})
APPROVED.update({
    event_json("startup_rejected", code="configuration_invalid"): logging.WARNING,
    event_json("report_ok"): logging.INFO,
    event_json("adapter_failed"): logging.ERROR,
    event_json("internal_failed"): logging.ERROR,
})


class ApprovedEventFilter(logging.Filter):
    """Reject unapproved records without formatting their raw arguments."""

    def filter(self, record: logging.LogRecord) -> bool:
        return (
            type(record.msg) is str
            and len(record.msg) <= 128
            and record.args == ()
            and record.exc_info is None
            and record.exc_text is None
            and record.stack_info is None
            and APPROVED.get(record.msg) == record.levelno
        )


def make_handler(stream) -> logging.StreamHandler:
    handler = logging.StreamHandler(stream)
    handler.setLevel(logging.INFO)
    handler.addFilter(ApprovedEventFilter())
    handler.setFormatter(logging.Formatter("%(message)s"))
    return handler


def emit(logger: logging.Logger, event: str, **fields: str) -> None:
    """Internal event API. Call only with bounded, already classified fields."""
    message = event_json(event, **fields)
    level = APPROVED.get(message)
    if level is None:
        raise ValueError("event_not_approved")
    logger.log(level, message)


class AdapterError(RuntimeError):
    pass


def local_adapter(token: str, timeout_seconds: int) -> None:
    """A local fake; no authentication, I/O, or real timeout enforcement."""
    return None


def run(env: Mapping[str, str], logger: logging.Logger,
        adapter: Callable[[str, int], None] = local_adapter) -> int:
    try:
        config = load_config(env)
    except ConfigError as error:
        emit(logger, "startup_rejected", code=str(error))
        return 2
    emit(logger, "startup_ok", mode=config.mode)
    try:
        adapter(config.api_token, config.timeout_seconds)
    except AdapterError:
        emit(logger, "adapter_failed")
        return 1
    emit(logger, "report_ok")
    return 0


def main(env: Mapping[str, str] | None = None,
         adapter: Callable[[str, int], None] = local_adapter) -> int:
    # This entry point owns its logger and handler, not the root logger.
    logger = logging.Logger("secure_config.lab", level=logging.INFO)
    logger.propagate = False
    handler = make_handler(sys.stderr)
    logger.addHandler(handler)
    try:
        try:
            status = run(os.environ if env is None else env, logger, adapter)
        except Exception:
            # Outer application boundary: suppress raw exception details.
            # Do not reuse this blanket catch inside domain functions.
            emit(logger, "internal_failed")
            return 1
        if status == 0:
            print("report ready")
        return status
    finally:
        logger.removeHandler(handler)
        handler.close()


if __name__ == "__main__":
    raise SystemExit(main())
```

### 6.4 Walk through the implementation

Read the code in dependency order instead of beginning with `main`.

- `MODES` and `CONFIG_CODES` are immutable enumerations. `ConfigError` constrains its public message even if a caller accidentally passes an unknown string. It does not sanitize arbitrary exceptions elsewhere.
- `load_config` selects three keys, applies only non-secret defaults and validates values. The `Mapping` annotation is an interface contract; the caller supplies an ordinary trusted mapping. An arbitrary hostile Python object with custom methods is not a supported input. The values themselves are untrusted.
- `Config` stores three validated values. `field(repr=False)` excludes the credential from the generated repr, not from storage. `public_summary` constructs a separate dictionary of two public fields. No code path uses `asdict` for logging.
- `event_json` creates canonical JSON by sorting keys and eliminating optional whitespace; `APPROVED` enumerates the allowed messages and their levels. `emit` checks membership before sending a record to the logger. It is an internal API for bounded classified inputs, not a generic untrusted-event parser.
- `ApprovedEventFilter` checks the raw `msg` and arguments instead of invoking `getMessage` on an arbitrary record. The length check prevents hashing an unbounded message for membership. The policy also rejects cached exception text, which can otherwise be appended by a formatter even if `exc_info` is absent. It rejects stack information and wrong levels. `make_handler` restricts output to the approved message itself. Its caller owns the stream; closing the handler is not the same as closing that stream.
- `run` first validates, then emits startup evidence and calls the adapter. It catches only known configuration and expected adapter failures. It never intentionally places the adapter exception object into the event. The returned integer is a status, not a boolean. `main` is the outer application boundary and translates unexpected ordinary exceptions into a generic failure. It does not reconfigure other loggers. Its finally block detaches and closes the owned handler.

**Dry run A — valid input:** `env = {"LAB_API_TOKEN": "LAB_ONLY_SENTINEL_42"}`. The loader reads defaults `local` and `5`, validates the token shape, and returns a snapshot. The report worker emits `startup_ok`, supplies the exact token and integer 5 to its fake adapter, and emits `report_ok`. No event contains the token. Expected CLI stdout is `report ready` and expected stderr contains these two JSON lines in order:

```text
{"event":"startup_ok","mode":"local"}
{"event":"report_ok"}
```

Exit status: 0. The token is still present in the private object and the adapter's arguments; that is intentional credential consumption, not redaction of private state.

**Dry run B — invalid configuration:** missing token → `ConfigError("token_missing")` → startup warning → return 2 → no adapter invocation, no success text. Expected stderr:

```text
{"code":"token_missing","event":"startup_rejected"}
```

**Dry run C — upstream failure:** a test adapter raises `AdapterError` with a fictional sensitive string in its message. `run` catches that exception and emits `adapter_failed`; no raw exception is formatted. Expected status 1, no success stdout. A different exception propagates from `run` to `main`, which emits `internal_failed`. Do not mistake returning 1 for recovery or successful operation. The caller decides remediation. There is no partial report persistence to roll back in this lab.

To run the application without supplying any real environment value, invoke the entry point with an explicit synthetic mapping:

```bash
python -c "from secure_config_lab import main; raise SystemExit(main({'LAB_API_TOKEN': 'LAB_ONLY_SENTINEL_42'}))"
python -c "from secure_config_lab import main; raise SystemExit(main({}))"
```

The second command intentionally returns nonzero. These are **expected** outputs from the contract, not a substitute for your own observed execution. For a shell, stderr/stdout display order can vary because streams are independent. The tests inspect them separately. Do not insert real credentials into such commands; command histories and process arguments can be retained.

### 6.5 Automated verification: `test_secure_config_lab.py`

Implement the following tests in the same directory. They use ordinary pytest test discovery, function-scoped fixtures, explicit synthetic data and independently declared expectations. A mock verifies whether the local adapter is called, while actual handlers and a child process exercise real output behavior. We do not mock the configuration loader, filter, formatter, or event API.


```python
import io
import json
import logging
import os
import subprocess
import sys
from dataclasses import asdict
from pathlib import Path
from unittest.mock import Mock

import pytest

from secure_config_lab import (
    AdapterError, ApprovedEventFilter, ConfigError, emit, event_json,
    load_config, main, make_handler, run,
)

# These values are deliberately fake, never credentials for any system.
SENTINEL = "LAB_ONLY_SENTINEL_42"
OTHER = "LAB_OTHER_SENTINEL_43"


def no_secret(*texts):
    # Prevent assertion introspection from printing the leaked value itself.
    if any(s in text for text in texts for s in (SENTINEL, OTHER)):
        pytest.fail("synthetic secret reached diagnostic sink", pytrace=False)


@pytest.fixture
def env():
    return {"LAB_API_TOKEN": SENTINEL}


@pytest.fixture
def channels(caplog):
    # Attach raw capture and two real output handlers to a private logger.
    logger = logging.Logger("test.secure_config", level=logging.DEBUG)
    logger.propagate = False
    one, two = io.StringIO(), io.StringIO()
    handlers = [make_handler(one), make_handler(two), caplog.handler]
    caplog.set_level(logging.DEBUG)
    for handler in handlers:
        logger.addHandler(handler)
    try:
        yield logger, one, two
    finally:
        for handler in handlers:
            logger.removeHandler(handler)
        for handler in handlers[:2]:
            handler.close()
        one.close()
        two.close()


def check_channels(channels, caplog, expected):
    _, one, two = channels
    # Check absence before parsing or comparing, to avoid printing raw data.
    no_secret(one.getvalue(), two.getvalue(), caplog.text)
    for record in caplog.records:
        no_secret(repr(vars(record)))
        assert record.args == ()
        assert record.exc_info is None
    assert [json.loads(line) for line in one.getvalue().splitlines()] == expected
    assert [json.loads(line) for line in two.getvalue().splitlines()] == expected
    assert [json.loads(r.getMessage()) for r in caplog.records] == expected


def test_defaults_and_public_summary(env):
    config = load_config(env)
    assert config.public_summary() == {"mode": "local", "timeout_seconds": 5}
    no_secret(repr(config), str(config), repr(config.public_summary()))
    assert config.api_token == SENTINEL


def test_repr_is_not_serialization_protection(env):
    config = load_config(env)
    # Verify concept without dumping the dictionary to diagnostics.
    assert asdict(config)["api_token"] == SENTINEL
    assert "api_token" not in config.public_summary()


@pytest.mark.parametrize("mode", ["local", "test"])
@pytest.mark.parametrize("timeout", ["1", "5", "30"])
def test_valid_modes_and_timeouts(env, mode, timeout):
    env.update(LAB_MODE=mode, LAB_TIMEOUT_SECONDS=timeout)
    config = load_config(env)
    assert config.mode == mode
    assert config.timeout_seconds == int(timeout)


@pytest.mark.parametrize("length", [16, 128])
def test_token_length_boundaries(env, length):
    env["LAB_API_TOKEN"] = "A" * length
    assert len(load_config(env).api_token) == length


@pytest.mark.parametrize("mode", ["production", "LOCAL", " local", "", "local\n", None, True, [], SENTINEL],
                         ids=["production", "upper", "space", "empty", "newline", "none", "bool", "list", "sentinel"])
def test_invalid_mode(env, mode):
    env["LAB_MODE"] = mode
    with pytest.raises(ConfigError, match="^mode_invalid$") as caught:
        load_config(env)
    no_secret(str(caught.value), repr(caught.value))


@pytest.mark.parametrize("timeout", ["0", "31", "01", "-1", "1.0", "+1", " 5", "5\n", "５", "999", "", None, 5, True, SENTINEL],
                         ids=["zero", "above", "leading-zero", "negative", "float", "plus", "space", "newline", "unicode", "long", "empty", "none", "int", "bool", "sentinel"])
def test_invalid_timeout(env, timeout):
    env["LAB_TIMEOUT_SECONDS"] = timeout
    with pytest.raises(ConfigError, match="^timeout_invalid$") as caught:
        load_config(env)
    no_secret(str(caught.value), repr(caught.value))


@pytest.mark.parametrize("token,code", [
    (None, "token_missing"), ("", "token_missing"),
    ("A" * 15, "token_invalid"), ("A" * 129, "token_invalid"),
    (SENTINEL + "\n", "token_invalid"), (SENTINEL + " ", "token_invalid"),
    ("é" * 16, "token_invalid"), (123, "token_invalid"), (True, "token_invalid"),
    ([], "token_invalid"), ("A" * 15 + "!", "token_invalid"),
], ids=["none", "empty", "short", "long", "newline", "space", "unicode", "int", "bool", "list", "punctuation"])
def test_invalid_token(env, token, code):
    env["LAB_API_TOKEN"] = token
    with pytest.raises(ConfigError, match=f"^{code}$") as caught:
        load_config(env)
    no_secret(str(caught.value), repr(caught.value))


def test_missing_token():
    with pytest.raises(ConfigError, match="^token_missing$"):
        load_config({})


def test_unknown_environment_keys_not_exported(env):
    env["UNRELATED_SECRET"] = OTHER
    config = load_config(env)
    no_secret(repr(config), repr(config.public_summary()))
    assert "UNRELATED_SECRET" not in config.public_summary()


def test_environment_is_read_at_call_time(monkeypatch):
    monkeypatch.delenv("LAB_MODE", raising=False)
    monkeypatch.delenv("LAB_TIMEOUT_SECONDS", raising=False)
    monkeypatch.setenv("LAB_API_TOKEN", SENTINEL)
    first = load_config(os.environ)
    monkeypatch.setenv("LAB_API_TOKEN", OTHER)
    second = load_config(os.environ)
    assert first.api_token == SENTINEL
    assert second.api_token == OTHER
    # Frozen instances do not observe subsequent environment changes.
    assert first.api_token != second.api_token
    no_secret(repr(first), repr(second))


def test_success_has_positive_evidence(env, channels, caplog, capsys):
    adapter = Mock()
    assert run(env, channels[0], adapter) == 0
    adapter.assert_called_once_with(SENTINEL, 5)
    check_channels(channels, caplog, [
        {"event": "startup_ok", "mode": "local"}, {"event": "report_ok"},
    ])
    captured = capsys.readouterr()
    no_secret(captured.out, captured.err)
    assert captured.out == captured.err == ""


@pytest.mark.parametrize("bad,code", [
    ({}, "token_missing"),
    ({"LAB_API_TOKEN": SENTINEL + "\n"}, "token_invalid"),
    ({"LAB_API_TOKEN": SENTINEL, "LAB_MODE": OTHER}, "mode_invalid"),
    ({"LAB_API_TOKEN": SENTINEL, "LAB_TIMEOUT_SECONDS": OTHER}, "timeout_invalid"),
], ids=["missing", "token", "mode", "timeout"])
def test_startup_rejection_no_adapter(bad, code, channels, caplog, capsys):
    adapter = Mock()
    assert run(bad, channels[0], adapter) == 2
    adapter.assert_not_called()
    check_channels(channels, caplog, [{"event": "startup_rejected", "code": code}])
    captured = capsys.readouterr()
    no_secret(captured.out, captured.err)
    assert captured.out == captured.err == ""


def test_adapter_failure_does_not_log_exception(env, channels, caplog, capsys):
    def failing(token, seconds):
        raise AdapterError("synthetic upstream error: " + token)
    assert run(env, channels[0], failing) == 1
    check_channels(channels, caplog, [
        {"event": "startup_ok", "mode": "local"}, {"event": "adapter_failed"},
    ])
    captured = capsys.readouterr()
    no_secret(captured.out, captured.err)
    assert captured.out == captured.err == ""


def test_event_api_rejects_unapproved_fields(channels, caplog):
    with pytest.raises(ValueError, match="^event_not_approved$") as caught:
        emit(channels[0], "startup_ok", mode=SENTINEL)
    no_secret(str(caught.value))
    check_channels(channels, caplog, [])


def test_config_error_only_accepts_public_code():
    error = ConfigError(SENTINEL)
    no_secret(str(error), repr(error))
    assert str(error) == "configuration_invalid"


@pytest.mark.parametrize("variant", ["raw", "lazy", "exception", "stack", "cached_exception", "wrong_level", "extra_json"])
def test_handler_filter_rejects_bad_records(variant):
    # Do not attach caplog here: this is deliberately unsafe synthetic input
    # into the handler, not a test of the public event API.
    stream = io.StringIO()
    handler = make_handler(stream)
    logger = logging.Logger("filter.lab", level=logging.DEBUG)
    logger.propagate = False
    logger.addHandler(handler)
    try:
        if variant == "raw":
            logger.warning(SENTINEL)
        elif variant == "lazy":
            logger.warning("raw %s", SENTINEL)
        elif variant == "exception":
            try:
                raise AdapterError(SENTINEL)
            except AdapterError:
                logger.error(event_json("adapter_failed"), exc_info=True)
        elif variant == "stack":
            logger.info(event_json("report_ok"), stack_info=True)
        elif variant == "cached_exception":
            record = logging.LogRecord("filter.lab", logging.INFO, "lab", 1,
                                       event_json("report_ok"), (), None)
            record.exc_text = SENTINEL
            handler.handle(record)
        elif variant == "wrong_level":
            logger.warning(event_json("report_ok"))
        else:
            logger.info(event_json("report_ok", token=SENTINEL))
        logger.info(event_json("report_ok"))
        actual = stream.getvalue()
        no_secret(actual)
        assert actual.splitlines() == ['{"event":"report_ok"}']
    finally:
        logger.removeHandler(handler)
        handler.close()
        stream.close()


@pytest.mark.parametrize("status", [0, 1, 2])
def test_main_stream_contract(env, status, capsys):
    def unexpected(token, seconds):
        raise RuntimeError("synthetic internal error " + token)
    selected = unexpected if status == 1 else Mock()
    actual = main({} if status == 2 else env, selected)
    captured = capsys.readouterr()
    no_secret(captured.out, captured.err)
    assert actual == status
    events = [json.loads(line) for line in captured.err.splitlines()]
    if status == 0:
        assert captured.out == "report ready\n"
        assert events == [{"event": "startup_ok", "mode": "local"}, {"event": "report_ok"}]
    elif status == 1:
        assert captured.out == ""
        assert events == [{"event": "startup_ok", "mode": "local"}, {"event": "internal_failed"}]
    else:
        assert captured.out == ""
        assert events == [{"event": "startup_rejected", "code": "token_missing"}]
        selected.assert_not_called()


@pytest.mark.parametrize("optimized", [False, True])
@pytest.mark.parametrize("valid", [False, True])
def test_real_cli(optimized, valid, tmp_path):
    # Use only synthetic process configuration, not the parent's secrets.
    # Windows requires some OS environment variables; core tests portable,
    # this particular integration fixture is targeted at POSIX.
    if os.name != "posix":
        pytest.skip("POSIX-only minimal child environment fixture")
    env = {"LAB_API_TOKEN": SENTINEL} if valid else {"LAB_API_TOKEN": SENTINEL + "\n"}
    args = [sys.executable] + (["-O"] if optimized else []) + [str(Path(__file__).with_name("secure_config_lab.py").resolve())]
    child = subprocess.run(args, cwd=tmp_path, env=env, capture_output=True,
                           text=True, timeout=5, check=False, shell=False)
    no_secret(child.stdout, child.stderr)
    assert child.returncode == (0 if valid else 2)
    assert child.stdout == ("report ready\n" if valid else "")
    assert [json.loads(line) for line in child.stderr.splitlines()] == (
        [{"event": "startup_ok", "mode": "local"}, {"event": "report_ok"}]
        if valid else [{"event": "startup_rejected", "code": "token_invalid"}]
    )


def test_real_file_sink(env, tmp_path):
    path = tmp_path / "lab.jsonl"
    with path.open("w", encoding="utf-8") as stream:
        handler = make_handler(stream)
        logger = logging.Logger("file.lab", level=logging.INFO)
        logger.propagate = False
        logger.addHandler(handler)
        try:
            assert run(env, logger) == 0
            logger.warning("synthetic raw %s", SENTINEL)
        finally:
            logger.removeHandler(handler)
            handler.close()
    actual = path.read_text(encoding="utf-8")
    no_secret(actual)
    assert [json.loads(line) for line in actual.splitlines()] == [
        {"event": "startup_ok", "mode": "local"}, {"event": "report_ok"},
    ]


def test_main_expected_adapter_error(env, capsys):
    def failing(token, seconds):
        raise AdapterError(token)
    assert main(env, failing) == 1
    captured = capsys.readouterr()
    no_secret(captured.out, captured.err)
    assert captured.out == ""
    assert [json.loads(line) for line in captured.err.splitlines()] == [
        {"event": "startup_ok", "mode": "local"}, {"event": "adapter_failed"},
    ]
```

### 6.6 Execute, interpret and challenge the suite

Run the commands in section 6.1. Predict outcomes first, then inspect the collected inventory and actual result. The tests cover the following partitions:

| Requirement | Unit or integration evidence |
|---|---|
| S11-01 | Missing/blank token; exact length 16 and 128; 15 and 129; illegal characters/types |
| S11-02 | Two allowed modes, boundary times 1 and 30, invalid Unicode/whitespace/type/range inputs |
| S11-03 | Generated repr and public dictionary inspected; serialization risk demonstrated using dummy data |
| S11-04 | Spy confirms zero calls; exact warning captured; no stdout/stderr from inner function |
| S11-05 | Exact adapter arguments; matching approved events in two handlers and raw capture |
| S11-06 | Synthetic expected and unexpected exception messages suppressed at respective boundaries |
| S11-07 | Direct synthetic bad records rejected; one legitimate event still emitted; actual private file output checked |
| S11-08 | Python stream capture, POSIX child exit codes, optimization-mode invalid-input rejection, fresh snapshot and cleanup |

The `channels` fixture supplies an isolated logger with two real handlers and pytest's capture handler. Attaching the capture handler explicitly is required because propagation is disabled. Remove only handlers you own or temporarily attached; pytest owns the lifetime of `caplog.handler`. The fixture closes the two private streams after use. `check_channels` verifies that every expected event is present, the record message and arguments are safe, and the two sink outputs agree. These assertions test the producer as well as the sinks. The deliberate direct-handler probes use no raw capture handler: that raw path would see a record before handler filtering. This distinction is fundamental. The test for `asdict` reads a fictional value only; do not display the mapping.

For the real CLI integration test, `sys.executable` selects the current interpreter, the argument list contains a trusted script path, `shell=False` avoids shell interpretation, `cwd` is a pytest temporary directory, `env` contains only synthetic test data, and `timeout=5` bounds waiting for the direct child in normal operation (not necessarily initial process creation). Child output is small by construction; this is not a general bounded-output runner. The fixture intentionally skips Windows where a minimal child environment may require additional OS settings. The `-O` child cases show that the explicit validation is not removed by optimized mode.

**Regression-first exercise:** copy the application and tests into a separate private disposable directory. Keep the original tests unchanged. In the copied application change `api_token: str = field(repr=False)` to `api_token: str = field(repr=True)`. Run `python -m pytest -q --tb=short -k defaults_and_public_summary` there. The confidentiality test should fail with its fixed synthetic-secret diagnostic. Restore the original field and run the full suite. Record the failing test name, exit code, cause, correction and restored suite status; verify that the test source was not modified. If the controlled failure is not detected, investigate the test before trusting it. Do not run this mutation against a deployed service or a real credential.

A second learner-designed negative control can disable one handler filter in a disposable copy and show that the direct synthetic record test detects the change. Because a filter test injects raw fake data, keep reports private and do not enable `--showlocals`. Use a test-file SHA-256 digest or a reviewed diff to establish that tests were unchanged during the experiment. This is a controlled negative control, not an automated mutation score.

### 6.7 Systematic debugging checklist

When a test fails, identify whether the failure is a configuration contract problem, output capture problem, event schema defect, actual secret leak, or test-environment problem. Begin with a minimal synthetic mapping, one controlled event and one sink. Predict the expected record and then compare the observed event name and code without printing raw payloads. Inspect the logger's name, level, propagation and attached handler classes rather than dumping `vars(logger)` or the entire config. If the same event appears twice, check propagation and duplicate handlers; do not blindly remove pytest's handler. If a test sees no messages, check that the correct private logger was attached and that levels permit the event. If a malformed record reaches a sink, check both the event creation call and the specific handler filter/formatter. Fix the origin, add a regression and rerun both the targeted test and the full suite. A failure should not be converted into a successful exit status merely to quiet automation.

## 7. Engineering trade-offs, resource limits and industry applications

### 7.1 Complexity, memory and cost

Let n be the supplied token length and E the fixed set of allowed events. The loader reads three mapping entries. For normal dictionary-like mappings, lookups are expected constant time; the token pattern and validation scan at most 128 characters after length checking. For an existing string, length is available without a full scan in CPython. Mode length and timeout length are bounded before pattern/membership work. The token validation work is O(n) for accepted lengths and bounded by policy; the entire environment has already been allocated by the OS/interpreter, so this is not an input-allocation limit. Mapping implementations can have different costs.

The fixed event dictionary has 10 entries: 2 successful startup modes, 4 ordinary rejection codes, 1 generic rejection code, and 3 remaining event types. Its storage is O(E), constant for this lab. Each approved event contains only short enumerated fields. Expected hash-table membership is O(1) with message size bounded; JSON serialization is proportional to the serialized message size. For k handlers each approved event can be emitted k times. Handler I/O can dominate runtime; no timing benchmark or disk quota is implied. The fake worker emits at most two normal application events per invocation. If 2 events per invocation are each 80 bytes including newline (illustrative budget), 10,000 invocations would emit about 1.6 MB per sink before metadata or storage overhead; two sinks would emit 3.2 MB. These are arithmetic estimates, not measured log size or throughput.

A real service must bound diagnostic volumes, control retention and monitor exporter backpressure. It may need to choose between dropping events, blocking business processing or using durable queues when logging fails. These are availability and audit integrity trade-offs. A handler can fail while writing, and standard logging error handling may display diagnostic context; keeping secret-free records at origin helps, but this lab does not simulate all I/O failures. Reliable delivery, correlation, metrics and structured operational logging are owned by Module 18. Do not use an unbounded in-memory capture stream for a long-running service; our test streams are private and receive only tiny synthetic workloads.

### 7.2 Design alternatives

| Design | Advantages | Trade-offs |
|---|---|---|
| Read environment directly throughout application | Easy initially | Repeated implicit global state, difficult tests, unclear ownership and accidental dumps |
| Validated typed snapshot | Predictable behavior, centralized policy, isolated tests | Reload/rotation requires explicit policy; constructor alone is not an authorization boundary |
| Allowlists and public projections | Small disclosure surface, easy review | New event fields require intentional schema changes |
| Generic pattern-based redaction | Useful supplementary guard for known legacy patterns | Misses transformed/unknown values and other sinks; false positives; not complete confidentiality |
| Handler-level suppression | Protects known output path from accidental records | May hide useful evidence; must test positive events and monitor dropped-event counts safely in real systems |
| Central secret manager | Lifecycle and policy support | Operational complexity, bootstrap identity, availability and cost; no solution for raw application logs |

Choose controls based on the assets and boundaries, not on the number of libraries used. Avoid overengineering a small local tool with a full production secret-service deployment; conversely do not use this lab's private fake adapter as evidence that a real service is secure.

### 7.3 Common errors and corrective reasoning

| Mistake | Why it fails | Corrective action |
|---|---|---|
| `print(os.environ)` to debug | Unrelated secrets exposed | Log only fixed error codes and known safe fields |
| Defaulting to a hard-coded token | Bypasses fail-closed startup | Reject absent required secrets |
| Assuming `.env` is protected | Plaintext file and copy risks | Approved storage, restricted access and no real file in exercise |
| Removing only keys named `password` | New or nested fields may escape | Define positive schema |
| `repr=False` treated as encryption | Serialization/direct access still possible | Keep object private and export only a public projection |
| `logger.exception` in credential path | Raw exception and traceback can leak | Safe categorized event, controlled synthetic reproduction |
| Regex-only final text filtering | Earlier record arguments and other sinks remain | Minimize at origin; layer filters per sink |
| Test asserts sentinel absent from empty logs | Vacuous success | Assert exact approved events and actual capture |
| Inspecting a live credential in failure report | Test/debug tool becomes exposure path | Synthetic fixtures, fixed failure messages, no locals/live logs |
| Old process keeps credential after env update | Snapshot not updated or credential not revoked | Explicit reload/restart policy and issuer revocation |

### 7.4 Transfer to production engineering disciplines

| Discipline | Where this lesson applies |
|---|---|
| Software/backend engineering | Safe validated API configuration, DB credential delivery, diagnostic contracts, startup gates |
| Data engineering | Pipeline connection credentials and redacted malformed-record events; do not dump confidential rows |
| DevOps/SRE/platform | Secret injection, least-privilege runtime identities, safe incident runbooks, review log access and retention |
| ML/MLOps | Experiment tracking, artifact access, model registry credentials, training job configuration; keep tokens out of notebooks and tracking metadata |
| Generative AI | Provider API keys, user prompts, completion traces and cached metadata; separate usage metrics from protected content |
| AI agent engineering | Treat model-generated tool arguments as untrusted; tool gateway owns credential retrieval and authorization, never exposes raw secrets to model context |
| AI infrastructure | GPU job identity and workload configuration, secret scopes across inference workers, secure cost/usage telemetry |

For example, an AI tool gateway may expose the approved operation name and duration but never the upstream authorization header. If a tool call fails, return a stable machine-readable error to the model instead of provider response bodies. Tool outputs and model messages are different trust boundaries; do not give the model direct access to the secret store merely to make calls convenient. M17.06 teaches destination controls and M18 teaches operational telemetry. Production identities, distributed secret management and authorization remain later disciplines.

## 8. Independent practical engineering exercises

All exercises below use the same approved Python 3.13 and pytest environment, private synthetic fixtures, no external systems, no real credentials, bounded input sizes and no unauthorized access. Create a separate folder for each exercise with `app.py`, `test_app.py`, `.env.example` when relevant, and `notes.md` for requirements, assumptions, command evidence and residual risks. Run collection and the full test suite; optionally run previously approved lint/type tools if available and report unavailable tools honestly. Never install or execute arbitrary packages to complete an exercise. Use function-scoped fixtures or temporary directories, restore any patched environment/handlers, and remove only learner-owned disposable artifacts. The deliverable for each exercise is implementation, meaningful tests, a small threat register, a minimal failure reproduction, a safe execution transcript, and a short explanation of why the design satisfies its acceptance criteria. Test designs should precede code; no full independent solutions are provided.

### Exercise 1 — Secure configuration for a batch transformer (foundational)

**Objective:** Reuse §3 validation, §4 public projection and M09 test design. Design a loader for `BATCH_MODE` (dry_run/execute; default dry_run), `BATCH_LIMIT` (1–100, default 10), and required `BATCH_TOKEN` (fictional ASCII token 12–64 chars). Reject empty, malformed and wrong-type values without including them in errors. Keep token out of repr and public summary. Do not allow execute mode to bypass validation. No actual batch operations are needed.

**Inputs/outputs:** a mapping → typed validated snapshot or fixed `ConfigError`; `{BATCH_TOKEN: fictional-valid-value}` should use safe defaults. Decide and document spelling rules for numbers before writing tests. Values must not be normalized silently. Maximum token length and batch limit are exercise constraints, not real provider policy.

**Tasks:** Write the schema, implement the loader, build a public summary, add at least 12 meaningful normal/boundary/invalid cases, demonstrate a missing-token rejection, and demonstrate that changing the environment does not mutate an existing snapshot. Verify rejected input does not call a supplied spy. Use a separate synthetic invalid-value case to reproduce a regression in your disposable copy; restore implementation and test again.

**Hints:** Start with the public field dictionary; write the type check before length conversion. Distinguish missing from empty. Use an exact fixed error enumeration. If a test passes with no calls but also no expected error, improve its oracle.

**Acceptance:** correct defaults, boundaries 1 and 100, rejected 0 and 101, token length 12/64 accepted and 11/65 rejected, no sentinel in repr/public output, no call on invalid configuration; unchanged test suite detects one intentionally introduced validation defect. Explain why valid configuration does not prove authorization.

### Exercise 2 — Safe diagnostics across two handlers (intermediate)

**Objective:** Use §4 and M09 fixtures to design a report exporter with event types `export_started`, `export_completed`, `export_failed` and an explicitly approved status field. Use one private memory handler and one private temporary file. The report exporter performs only a local fake operation. The fake may raise an expected error whose message contains the synthetic sentinel. All event fields must be fixed enums. No generic raw request, exception, config or free-form message may be emitted.

**Tasks:** Draw the producer→record→two handlers flow; define JSON event schemas and allowed levels; implement origin validation plus sink guards; capture records and actual output. Verify success, expected failure, unknown event, wrong level, raw interpolated arguments, exception payload, and absent legitimate event. Add one test demonstrating why attaching a filter only to a single sink does not establish safety of a separate sink, using exclusively fictional data and private streams. Do not send intentionally bad records to external loggers.

**Hints:** Positive expected JSON object sequences are more informative than substring absence alone. Avoid inspecting the exception string for sanitization. Restore handler state and close streams. Separate deliberately unsafe synthetic probes from ordinary public-event tests.

**Acceptance:** both legitimate paths emit the expected event objects to both configured sinks; every intended bad record is rejected without a sentinel; failure is distinguishable from success; files and handlers are cleaned up; explanation states that records and other exporters are separate boundaries. Demonstrate a red/green negative control that detects a removed filter in one disposable sink.

### Exercise 3 — Local configuration reload and incident recovery (intermediate to advanced)

**Objective:** Build upon §5 and §6 snapshot behavior. Define a small local manager that accepts an injected mapping source and keeps the last validated snapshot until an explicit refresh succeeds. Its only purpose is to demonstrate atomic replacement of an in-memory reference in a single-threaded lab, not distributed revocation or thread safety. Use two distinct fictional version references and values; never log raw values.

**Requirements:** Provide `current()` for the authorized fake consumer and `refresh(mapping)` that validates a candidate before updating active state. On invalid refresh, preserve the original snapshot and emit a fixed rejection code. On valid refresh, switch to the new snapshot and log only the approved version label (e.g. `v1`/`v2`). Repeated refresh semantics must be specified. Simulate issuer revocation using an in-memory fake with approved version IDs; reject use after revocation. Do not claim that editing a mapping revokes a real token.

**Tasks:** Design state diagram and pre/postconditions; test initial load, valid refresh, invalid refresh, explicit old-version revocation and missing credential. Verify that an exception during validation leaves the current snapshot unchanged. Record a paper incident timeline for a leaked old credential and explain whether rollback is permitted after revocation. Model only two versions and small mappings. No threads or network.

**Hints:** Construct then replace; avoid mutating the active object before validation completes. Separate issuer policy from consumer state. Check object identity or explicit safe state reference, not raw secret comparisons in reports.

**Acceptance:** controlled failure preserves state; approved new version becomes active; old version fails at the simulated issuer after revocation; no sentinel in tested diagnostics; state and timeline are independently explainable. Report that crash consistency, multi-worker coordination and actual secret-store integration are outside scope.

### Exercise 4 — Security review of an AI tool gateway (advanced within lesson scope)

**Objective:** Transfer threat modelling, configuration and redaction to an AI gateway without building a live agent. Design a local fake provider adapter with two permitted operation IDs (`summarize` and `classify`). The caller supplies an operation ID, not a destination URL, raw command, secret or privileged identity. A trusted local policy chooses the allowed provider and a fake credential; authorization is a separate decision. Model input and tool output may contain sensitive synthetic data, so they must never be included in ordinary diagnostics.

**Requirements:** Configuration fields are validated before tool execution; rejected operations never call the adapter; diagnostics contain only fixed operation/status codes; fake provider failure never returns a raw exception to the caller or model. Use a maximum operation ID length of 16, an input fixture of at most 256 bytes, and a bounded local result. Include stdout, stderr, raw record and actual file sink tests. Do not make HTTP calls, accept arbitrary destinations or use real models. Draw data flow, identify at least five risks, and assign controls, tests and residual risks.

**Tasks:** Define contracts independently; implement validation, public event schema, fake authorization and adapter; verify invalid configuration, denied operation, valid request, expected failure, unexpected failure and unexpected extra field. Design a reviewer holdout test for a previously unseen synthetic sentinel. Provide a review of any AI-written code, test modifications and assumptions, and independently explain the boundary before showing the result.

**Hints:** Separate tool selection from credential use; keep private inputs out of error objects; use a small finite event vocabulary. Think about diagnostic and model-visible outputs separately. A legitimate event must be present, not merely a lack of leak.

**Acceptance:** all specified cases verified with actual local outputs and no protected input in the tested public paths; no adapter invocation for rejection; failure status preserved; holdout test detects a deliberately unsafe change; no real services or credentials. State that a full tool gateway would still require real identity, authorization, egress controls, rate limits, evaluation and operational review.

## 9. Knowledge assessment, independent defence and mastery

### 9.1 Answer before consulting the lesson

1. What distinguishes configuration, credential and sensitive business data? Give two examples of each.
2. Why is environment-variable delivery not automatically secure secret storage?
3. How does process environment inheritance affect a subprocess boundary?
4. Why is a blank setting different from a missing setting?
5. Which defaults are acceptable in the lab and why is a default credential forbidden?
6. How do `.env`, `.env.example`, `.gitignore` and filesystem permissions differ?
7. What is the difference between `dotenv_values` and `load_dotenv`? Why choose an explicit path?
8. Why is a dataclass type annotation not runtime validation?
9. Why do we check length and format before converting timeout input?
10. What does an accepted token shape prove, and what does it not prove?
11. Why is `repr=False` insufficient for safe serialization?
12. Explain the public projection pattern compared with removing known secret field names.
13. Explain how `logger.info` creates a record and how it reaches a sink.
14. Why does lazy string formatting not protect secrets?
15. When does an ancestor logger's filter fail to see a descendant record?
16. Why does JSON encoding not prevent confidential-data disclosure?
17. How can exception chaining, stack capture and cached exception text expose sensitive data?
18. Why do we inspect both raw records and actual sink output?
19. Why must absence tests also verify positive event evidence?
20. What does `capsys` capture, and when is a different capture approach necessary?
21. Why does the real CLI test use an explicit environment and timeout?
22. Explain rotation, revocation, expiry and snapshot refresh as different operations.
23. What should an operator do after a secret appears in a log?
24. Which threats remain outside the lab's security claim? Name at least five and propose an owner for each.

Review your answers using the corresponding sections only after completing an independent attempt. A strong answer includes mechanism, example, limitation and a verification strategy rather than a memorized definition. For questions 13–20, draw the record flow and show where each check runs. For question 23, demonstrate an incident sequence with fictional identifiers.

### 9.2 AI-assisted coding verification and independent programming

Before asking an AI assistant to implement anything, write the contract, threat register and test oracle yourself. If you use an assistant after your first attempt, provide only synthetic fixtures and a minimal relevant code fragment. Do not paste a real `.env`, environment dump, token, traceback containing confidential data, or internal provider response. Treat generated code, suggested commands, dependencies and proposed tests as untrusted until reviewed. Verify that it did not add credential fallbacks, `shell=True`, secret dumping, logging at DEBUG, broad ignored exceptions, uncontrolled dependencies, or silent changes to accepted behavior. Inspect the diff; do not let an assistant weaken tests, alter expected outcomes to match a bug, remove boundary cases, skip integration tests or over-mock the actual controls.

Independently implement one changed requirement (e.g. add a new permitted non-secret mode while retaining the exact safe event contract). Predict all tests that should change and those that should not. Run a negative control in a disposable copy with tests unchanged. Explain each validation predicate, the record routing, the filter and the difference between private state and public diagnostics without AI. Ask a reviewer to provide a new synthetic invalid case and a valid case; do not change the oracle after seeing results. If you cannot reproduce, debug and explain the behavior, revisit the guided code.

### 9.3 Completion evidence and mastery gate

Complete the lesson only when you can provide:

- A written configuration schema, threat-boundary diagram, and classification of assets with at least five controls and residual risks.
- Exact runtime and test versions, installation/provenance assumptions, commands, collected test inventory, exit statuses, and safe output excerpts. Explicitly state which environments were not tested.
- A working implementation with positive and negative tests at producer and sink boundaries. Demonstrate no adapter invocation after invalid configuration and no success status after simulated failure.
- A regression experiment with an expected failure and restored success, unchanged test source, and a root-cause explanation. Do not submit raw secrets or complete environment dumps as evidence.
- An independent exercise implementation with test plan and reviewed changes, correct answers to the assessment questions, and the ability to defend the design without AI.
- A fictional incident-response plan separating containment, revocation, replacement, exposure assessment and verification. State what requires authorized operational access.

The gate is blocked if a required test does not run, a secret reaches a tested sink, a valid event is missing, an invalid request invokes the adapter, evidence is incomplete, or the learner cannot independently explain a control. Return to the specific section, remediate, rerun and record new evidence. A green suite establishes only the exercised behavior, not universal confidentiality or production readiness.

## 10. Curriculum connections and next lesson

This file extends M17.05 credential lifecycle into application configuration and diagnostic confidentiality, using M06 error contracts, M07 environment/logging, M09 test isolation, M10 data modelling and earlier M17 validation and trust-boundary lessons. Reuse these controls in `../Projects/01-secure-file-and-command-validation-lab.md` when recording diagnostics from a protected file or command operation. Module 18 later owns operational configuration precedence, logging and observability, safe retries and recovery; Module 20 owns advanced test architecture. The module's next scheduled topic is `../SC04-Network-Request-Security/06-ssrf-and-safe-http-clients.md`, where the next trust boundary is an outbound network destination. Do not start that lesson until the applicable learning prerequisites and review gates are satisfied.
