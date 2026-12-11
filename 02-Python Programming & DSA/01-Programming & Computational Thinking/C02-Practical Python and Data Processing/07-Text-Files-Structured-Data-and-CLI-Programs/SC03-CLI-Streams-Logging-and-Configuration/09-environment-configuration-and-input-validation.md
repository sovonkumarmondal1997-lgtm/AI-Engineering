# Environment Configuration and Input Validation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC03-CLI-Streams-Logging-and-Configuration/`  
**File:** `09-environment-configuration-and-input-validation.md`  
**Category position:** 26/88; **module position:** 12/18.  
**Level:** Beginner to intermediate practical engineering.  
**Baseline:** Python 3.13; standard library only.  
**Study time:** 4–6 focused hours (provisional; advance by demonstrated mastery).

## 1. Purpose and learning outcomes

Imagine that you have written the CSV converter taught in this module. On your laptop it should process 100 rows, while a test environment uses 10 and a batch operator requests 500. You could edit the source every time, but that changes the program rather than its deployment settings. It also makes it hard to prove that the code tested is the code actually run. Configuration separates decisions that vary between executions from the logic that must remain correct in all executions.

This file completes SC03: it combines argument parsing (File 06), process stream and status contracts (File 07), and diagnostic logging (File 08) into one predictable startup boundary. SC01 supplied safe filesystem access; SC02 supplied serialization, streaming and validation. You will apply these to an application configuration document, not yet build the entire CSV conversion project.

By the end, you should be able to:

- Distinguish source code, configuration, input data and secrets; explain where each belongs and how each changes.
- Describe the process environment and use `os.environ`, `os.getenv()` and membership tests without dumping sensitive variables.
- Distinguish missing, empty, invalid and explicit false/zero values; choose safe defaults and required settings deliberately.
- Convert environment and CLI strings into validated integers, Boolean values and enumerated settings. Reject inappropriate JSON types.
- Define and prove deterministic defaults → file → environment → CLI precedence, including source provenance and explicit overrides.
- Explain why Python does not automatically read `.env`, how explicit loaders differ, and how to create a secret-free `.env.example`.
- Validate settings before application side effects, preserve diagnostics on stderr, and keep non-secret effective settings machine-readable.
- Test normal, boundary, conflicting and malformed configuration; isolate test environments; explain limitations of environment-based secret storage.
- Implement and defend a configuration resolver independently, including its memory/resource limits and error contract.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Diagnostic | Remediation |
|---|---|---|
| C01 variables, strings, dictionaries, functions, conditions | Explain the difference between `None`, `""`, `False`, `0`, and a missing dictionary key. Write a function returning a dictionary. | Review C01 fundamentals and functions. |
| Module 06 exceptions, validation, resource lifetime | Explain why `int("bad")` raises and why a `with` block closes a file when validation fails. | Repeat 06.03–05 and 06.07–08. |
| SC01 paths, encoding and safe file access | Read a small trusted file with explicit UTF-8; explain why an existence check is not access authorization. | Repeat Files 01, 02, 05 and 12. |
| SC02 JSON and bounded processing | Distinguish JSON integer, Boolean, null and string; explain a `read(limit+1)` sentinel. | Repeat Files 04 and 10. |
| 07.06–08 CLI, standard streams, logging | Explain how an absent flag differs from an explicit override, and where results/errors go. | Repeat the plan CLI, summary CLI and logging exercise. |
| Basic terminal/process environment | Explain parent/child process relationships and how to launch Python with a temporary setting. | Revisit terminal and OS fundamentals; use the controlled demos below. |

Read Sections 4–9 → predict each example's output → run D1–D7 independently → trace D8 → run T1 → make the guided changes → complete independent tasks without AI → demonstrate the mini-project and mastery checks. Do not progress if you still conflate a missing value with a false value. The `unittest`, `mock.patch.dict`, custom exception and small parser subclass in this lesson are narrow previews: use the given examples and understand their contracts; class design and fuller testing are later modules. A subclass inherits existing behavior and can override a method; here that is used only to suppress unsafe parser error messages.

Scope: local, single-process CLI startup configuration, not a production configuration service, distributed feature flags, live reload, orchestration, secret rotation automation or centralized identity. Module 14 covers broader configuration tools (including TOML/INI and standard library utilities); Module 17 and later DevOps/security curricula cover hardened secret handling. This lesson does not teach shell execution of `.env` files or install a loader.

## 3. Environment, reproducibility and safety

Use Python 3.13 (`python --version`; if needed, `python3` or `py -3.13`), and record the executable path using `python -c "import sys; print(sys.executable)"`. Run in a fresh learner-owned scratch directory, not the canonical curriculum tree. All Python examples use the standard library. Save each standalone example as its own script; do not name one `os.py`, `json.py`, `logging.py`, or `argparse.py`. D8 must be saved as `config_plan.py`; T1 as `test_config_plan.py` beside it.

All fixtures must be synthetic. `SYNTHETIC_SECRET_42` is an invented marker, never a real token. Do not inspect, print, upload, commit, or include in screenshots your actual environment, credentials, shell history, `.env`, process list or configuration files. The controlled environment examples modify only invented names inside a short-lived context or child process and restore them afterwards. Do not use a system-wide environment editor, administrator/root privileges, production accounts or network calls. Never `source` a file received from an untrusted party: shell scripts can execute commands, not just assign data.

Use only trusted, stable, regular files in a private directory; file paths are not a sandbox. Create disposable files with exclusive mode where the exercise creates a new path, and deliberately replace only your own test fixtures. Do not test resource exhaustion with huge files; the boundary examples use 2 KiB. When running child processes, use an argument list and no shell; preserve necessary runtime environment variables, do not forward real credentials to untrusted children, and use a timeout in tests. The exercises launch only the same Python interpreter and the supplied trusted script. If an example needs to inspect a variable, inspect only the intended synthetic key, not the whole mapping.

Capture expected versus actual output, status and source bytes where applicable. Output examples are contracts to verify, not a claim that you have executed them. Cleanup the temporary files and reset synthetic shell variables at the end; do not delete unrelated files. Keep test fixtures separate from real application settings.

## 4. Mental model — Configuration as a startup boundary

**Configuration** is a set of values controlling how an application behaves: a maximum batch size, recovery mode, diagnostic verbosity, a permitted destination, a model identifier or a timeout. The algorithm remains the same while selected settings vary. A **default** is an intentional baseline chosen by the program; an **override** replaces a value from a lower-priority layer; a **required setting** has no valid fallback. **Provenance** records which layer supplied the selected setting, not its private content. **Validation** verifies a value's syntax, type and allowed meaning before use.

| Concern | Example | Where it belongs |
|---|---|---|
| Stable algorithm | Summing accepted quantities | Source code and tests |
| Safety invariant | A quantity must be a nonnegative integer within the domain limit | Code-level validation; cannot be disabled just by editing configuration |
| Operational setting | Requested row limit between 1 and 1,000 | Validated configuration |
| Data | Quantity records from a CSV file | Input file or stdin |
| Secret | API credential used to authenticate | Authorized secret delivery mechanism; never a committed default |

Hard-coding a protocol constant or absolute safety ceiling is appropriate. Hard-coding per-environment addresses or a real password is not. Conversely, making every invariant externally configurable increases the number of states to test and may permit unsafe operation. Choose a small documented schema of settings. A requested limit is not the same as the program's hard resource ceiling. An operator can lower the requested limit, but must not silently increase it beyond a safety limit.

Think of startup as a compiler for configuration:

```text
 defaults      JSON file      process environment       CLI tokens
     |             |                    |                    |
     +-------------+--------------------+--------------------+
                          read / normalize
                                  |
                      validate each supplied layer
                                  |
                   merge in increasing priority order
                                  |
                    typed values + provenance map
                                  |
                   application startup / safe diagnostics

 invalid configuration ----> fixed stderr reason + nonzero status
                              no application work starts
```

A setting arrives as raw data. It must be converted into an application type before it controls the algorithm. Once validated, pass the effective configuration to the worker function instead of repeatedly reading the process environment. This keeps behavior stable within an invocation, makes functions easy to test with dictionaries, and separates startup failure from processing failure. Changing a variable in a different shell will not magically reconfigure an already-running process. Reloading settings is a separate feature with its own consistency and failure policy.

A configuration file may be more convenient for grouped non-secret settings; environment variables suit per-process deployment overrides; CLI options suit deliberate per-run overrides. All are input boundaries, not automatic proof of authorization. High precedence means the application chose that value, not that it is inherently more trusted.

## 5. Process environment and Python APIs

A process environment is a collection of named string values available to a running program. On ordinary desktop/server operating systems, a new process is normally started with an environment derived from its parent or supplied explicitly by the launcher. A child changing its own environment does not update the parent's mapping. A shell local variable is not necessarily exported into the environment. Files in the current directory are not environment variables.

Python's `os.environ` is a mutable mapping of environment names to string values. `os.getenv(key, default=None)` reads from that mapping; `os.environ[key]` raises `KeyError` for a missing key. `os.environ.get(key, default)` is useful when the caller provides a mapping. Assignment and deletion through `os.environ` also update the Python process's underlying environment. Prefer this API over calling `os.putenv()` directly, because direct `putenv()` need not update the Python mapping. `os.environ` is captured when `os` is first imported (usually during interpreter startup); changes made outside the mapping are not a general live-refresh mechanism in Python 3.13. Windows normalizes keys in `os.environ` to uppercase; POSIX commonly distinguishes case. Use consistent uppercase portable names and do not rely on case collisions. POSIX environment text uses the filesystem encoding with `surrogateescape` for undecodable bytes; do not assume every environment value is valid Unicode for a later UTF-8 encoding operation. For the lesson's small allowlist, accepted values are ASCII. Environment strings cannot contain embedded NUL on usual supported OS interfaces. Platform limits on total argument/environment size vary.

| Expression | Key present with `""` | Key absent |
|---|---|---|
| `os.environ[key]` | `""` | `KeyError` |
| `os.getenv(key)` | `""` | `None` |
| `os.getenv(key, "100")` | `""` | `"100"` |
| `key in os.environ` | `True` | `False` |
| `os.environ.get(key, "100")` | `""` | `"100"` |

### D1 — Read, set, distinguish and restore a synthetic environment variable

```python
import os
from unittest.mock import patch

key = "DEMO_ROW_LIMIT"
# patch.dict restores the mapping on exit; avoid modifying a real setting.
with patch.dict(os.environ, {key: "250"}):
    print(os.environ[key], type(os.environ[key]).__name__)
    print(os.getenv(key, "100"))
    os.environ[key] = ""
    print(repr(os.getenv(key, "100")))
    del os.environ[key]
    print(os.getenv(key, "100"))
    try:
        os.environ[key]
    except KeyError:
        print("missing key")
```

Expected stdout:

```text
250 str
250
''
100
missing key
```

Trace: the temporary mapping starts with the synthetic name; its value is a string despite its numeric appearance. An empty string is still present, so `getenv` does not substitute `100`. After deletion the fallback applies. The context restores the environment afterwards. `patch.dict` is a test helper, not a production configuration manager; it modifies process-global state during the context and is unsuitable for overlapping concurrent tests. Do not take a snapshot of the entire environment for printing.

### Launching a process with temporary settings

Shell syntax differs. Bash examples for a private scratch session:

```bash
ROW_LIMIT=250 python config_plan.py
```

This supplies the value to that command. For multiple commands, `export ROW_LIMIT=250` changes the shell's exported environment until changed/unset; `unset ROW_LIMIT` removes it. PowerShell uses `$env:ROW_LIMIT = '250'` followed by `python config_plan.py`; in a disposable session use `Remove-Item Env:ROW_LIMIT` to clear it. Windows `cmd.exe` uses `set "ROW_LIMIT=250"` followed by `python config_plan.py`, and `set "ROW_LIMIT="` removes it. Do not run these persistent-in-session forms in a shell where an important setting already exists; start a disposable shell instead. No real token should appear on a command line, which may be saved to history. The portable Python tests later explicitly supply a child environment, avoiding dependence on shell syntax.

## 6. Required and optional settings, defaults and missing values

Design defaults based on impact. A safe row-limit fallback is small and documented; a permissive recovery policy that silently drops records may be inappropriate. A required target environment or region for a service may be necessary to prevent accidentally operating on the wrong resources. A credential for a truly authenticated operation must not default to an invented working secret. If a setting is not relevant to a mode, it may be intentionally optional in that mode; cross-field rules should be checked after merging.

A common bug is `raw = os.getenv("ROW_LIMIT") or "100"`: if the user explicitly supplied `""`, it hides the invalid value. Similarly, merging `candidate or previous` discards a valid Boolean `False` or integer zero. Presence should be tested independently of truthiness. Use a missing sentinel (`None` if it cannot be a valid value) or membership. If a schema accepts `None` as a real value, use membership or a unique sentinel rather than conflating it with absence.

### D2 — Required and optional settings without exposing raw values

```python
def select_region(environ):
    raw = environ.get("DEMO_REGION")
    if raw is None:
        raise ValueError("region is required")
    if raw not in ("local", "test"):
        raise ValueError("invalid region")
    return raw

for fixture in ({}, {"DEMO_REGION": ""}, {"DEMO_REGION": "test"}):
    try:
        print("region:", select_region(fixture))
    except ValueError as exc:
        print("error:", exc)

print("default limit:", {}.get("ROW_LIMIT", "100"))
```

Expected stdout:

```text
error: region is required
error: invalid region
region: test
default limit: 100
```

The function accepts a mapping instead of depending on global environment state. The synthetic region is required and enumerated; its error reports the field, not raw input. The optional limit is still a string at this point and must be converted/validated. In a real CLI errors go to stderr; this small demonstration prints a trace to stdout only. Required means absent is invalid, not that any nonempty string is acceptable. For a real token, presence checking is not authentication or authorization; the service must still validate it. Never output its value or its prefix as a validation report.

## 7. Type conversion and semantic validation

Environment and CLI values are strings until interpreted; JSON config files can already contain typed integers and Booleans. A reliable boundary has four stages: identify presence → lexical validation → conversion → semantic validation. For a limit, lexical rules answer whether `"010"`, `"+10"`, `"1_0"` or Unicode numerals are allowed; the semantic rule answers whether 10 is within the domain. A conversion function alone is not a domain policy. `int("0")` succeeds but a positive limit must reject zero. `int(" 12 ")` succeeds; Python also accepts various integer spellings including Unicode decimal digits and underscores in valid positions. Whether to accept them is an application decision, not an implicit property of a deployment convention.

`bool("false")` is True because the string is nonempty; `bool("")` is False. Do not use that conversion for textual Booleans. Map explicit tokens instead. A JSON Boolean is also an instance of `int` in Python because `bool` subclasses `int`; when a contract requires an actual integer, `type(value) is int` is a straightforward strict check. Type validation avoids coercing JSON strings, floats or Booleans accidentally. Do not compare unchecked types with numeric bounds first (e.g. a list compared with an int raises a TypeError). Apply an input length limit before converting untrusted long numeric strings. The chosen ASCII grammar is deliberately narrow, documented and portable.

### D3 — Explicit conversion and validation

```python
def parse_limit(raw):
    if not 1 <= len(raw) <= 4 or not raw.isascii() or not raw.isdecimal():
        raise ValueError("invalid limit syntax")
    limit = int(raw)
    if not 1 <= limit <= 1000:
        raise ValueError("limit out of range")
    return limit

for raw in ("1", "1000", "0", "1001", "1_0", "１２"):
    try:
        print("accepted", parse_limit(raw))
    except ValueError as exc:
        print("rejected", exc)

print("bool trap:", bool("false"))
print("explicit Boolean:", "false" == "true")
print("strict integer:", isinstance(True, int), type(True) is int)
```

Expected stdout:

```text
accepted 1
accepted 1000
rejected limit out of range
rejected limit out of range
rejected invalid limit syntax
rejected invalid limit syntax
bool trap: True
explicit Boolean: False
strict integer: True False
```

The roadmap's introductory `raw = os.getenv('ROW_LIMIT', '100'); limit = int(raw)` is useful for learning conversion but incomplete as a boundary: missing values get the default; malformed values fail; zero, negative and extremely large values need a policy. The demo accepts up to four ASCII decimal digits, including leading zeroes, provided the numeric value is 1–1,000. D8 adds a type check for injected mappings. The Boolean comparison in D3 illustrates the mapping for a known valid token; do not generalize it to arbitrary input without rejecting values outside `{"true", "false"}` first.

Enums (enumerated allowed values) are equally important. Mode `strict` versus `quarantine` changes error recovery, and an unknown mode must not accidentally select quarantine. A level such as `INFO` is an operational choice, not an application result. Validate via a small allowlist. For future settings involving timeouts or floats, specify units, precision, finite values, boundaries and rejection of NaN/infinity; do not blindly reuse an integer parser. An upper range limit does not guarantee memory use for all algorithms; the processing code must independently enforce byte and record budgets.

## 8. Configuration sources, precedence and provenance

For this curriculum, precedence is a deliberate project policy: default → config file → environment → CLI. It is **not** a rule imposed by Python, operating systems, JSON, or every framework. Different applications may choose different priority or loading policies; document yours. A lower layer fills values not supplied at higher layers. Merge per key, not by replacing the whole settings object when one CLI flag appears.

### D4 — Trace a merge without I/O

```python
layers = [
    ("default", {"row_limit": 100, "mode": "strict", "dry_run": True}),
    ("file", {"row_limit": 200, "mode": "quarantine"}),
    ("environment", {"row_limit": 300}),
    ("CLI", {"row_limit": 400, "dry_run": False}),
]
settings, sources = {}, {}
for label, layer in layers:
    for key, value in layer.items():
        settings[key] = value
        sources[key] = label
    print(label, settings["row_limit"], settings["mode"], settings["dry_run"])
print("sources:", sources["row_limit"], sources["mode"], sources["dry_run"])
```

Expected stdout:

```text
default 100 strict True
file 200 quarantine True
environment 300 quarantine True
CLI 400 quarantine False
sources: CLI file CLI
```

All values here are assumed already validated; the integrated implementation performs validation during traversal. A source map helps explain why changing a config file did not change the result: an environment or CLI override still won. Keep source labels fixed; do not expose private file paths or raw values.

| File supplies 200 | Environment supplies 300 | CLI supplies 400 | Effective limit | Source |
|---|---|---|---:|---|
| No | No | No | 100 | default |
| Yes | No | No | 200 | file |
| No | Yes | No | 300 | environment |
| Yes | Yes | No | 300 | environment |
| No | No | Yes | 400 | CLI |
| Yes | No | Yes | 400 | CLI |
| No | Yes | Yes | 400 | CLI |
| Yes | Yes | Yes | 400 | CLI |

This is all 2³ = 8 presence combinations for one key; add value boundaries separately. In the main implementation, every explicitly supplied recognized value must be valid, even a value that will be overridden. Example: file 200, environment `bad`, CLI 400 → failure, not 400. This fail-fast policy detects a bad deployment before processing. Some applications choose to validate only winning values; that is also possible if carefully specified, but can hide stale errors until an override disappears. Unknown file keys fail; unrelated environment keys are ignored because a process environment contains many settings owned by other components. A misspelled environment variable may therefore be ignored, and deployment tooling should check known names. Do not dump all keys to diagnose it.

`argparse` defaults deserve special care. If `--row-limit` defaults to `100`, then treating every parsed attribute as a CLI override incorrectly replaces all file/environment settings even when the operator omitted the flag. Use a sentinel such as `None` for omitted optional flags and set application defaults in the resolver. `BooleanOptionalAction` (available in the baseline) produces `--dry-run` and `--no-dry-run`; `default=None` distinguishes omission from explicit False. Test presence with `is not None`. Avoid parsing invalid secret-like CLI values into an error message: ordinary argparse diagnostics can include supplied tokens. D8 uses a fixed public usage error instead, trading detailed syntax diagnostics for omission of raw tokens.

## 9. Config files, `.env` and secret-management awareness

A JSON configuration file is data, not executable code. It can preserve native types and group settings. Explicitly select a file (rather than searching unpredictably through parent directories), decode UTF-8 strictly, read only a bounded number of bytes, reject duplicate and unknown keys, reject inappropriate types and nonstandard constants. File paths require separate trust and access checks; read errors should not silently trigger defaults when a file was explicitly requested. The JSON lessons provide the serialization details; this lesson uses a flat document, no nested settings. TOML/INI are alternatives with different syntax and type systems; later modules cover their APIs. No format automatically makes untrusted settings safe.

### D5 — Read a small explicit config file

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / "settings.json"
    with path.open("x", encoding="utf-8", newline="\n") as stream:
        json.dump({"row_limit": 200, "dry_run": False}, stream)
    with path.open("rb") as stream:
        raw = stream.read(2049)
    if len(raw) > 2048:
        raise ValueError("config too large")
    data = json.loads(raw.decode("utf-8"))
    print(data["row_limit"], type(data["row_limit"]).__name__)
    print(data["dry_run"], type(data["dry_run"]).__name__)
```

Expected stdout:

```text
200 int
False bool
```

The context managers own and close the file handles, and the temporary directory cleans its fixture. D5 reads a trusted known document and demonstrates types; do not use this abbreviated parser for arbitrary config files. D8 adds error translation, duplicate rejection and schema checks. The 2,049th byte is an overflow sentinel; bytes, not decoded characters, define the budget. A JSON file can be syntactically correct but contain invalid values. A fixed path in a controlled lab is not a hardened production filesystem interface.

### D6 — A `.env` file is not a process environment

```python
import os
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / ".env"
    with path.open("x", encoding="utf-8", newline="\n") as stream:
        stream.write("DEMO_LIMIT=250\n")
    child_env = os.environ.copy()
    child_env.pop("DEMO_LIMIT", None)
    result = subprocess.run(
        [sys.executable, "-I", "-c",
         "import os; print(os.getenv('DEMO_LIMIT', 'missing'))"],
        cwd=folder, env=child_env, capture_output=True, text=True,
        check=True, timeout=5,
    )
    print("file exists:", path.is_file())
    print("child sees:", result.stdout.strip())
```

Expected stdout:

```text
file exists: True
child sees: missing
```

A `.env` file is usually a text convention storing assignments such as `ROW_LIMIT=100`. Python's `os.getenv` does not open that file. A launcher, framework or explicitly called library can read it and set or merge values; that behavior belongs to the tool. For example, third-party `python-dotenv` offers `load_dotenv()` to populate the environment and `dotenv_values()` to return parsed values without modifying it. Its normal `load_dotenv` behavior does not override existing environment values unless configured to do so. If you adopt a loader later, pin and review its version, choose an explicit file path and override policy, consider expansion/quoting/multiline rules, and validate the resulting settings. There is no universal `.env` grammar, nor is it the same as JSON or a shell script. Do not implement a simplistic split-on-`=` parser and call it general dotenv support. No package installation is required here, and D8 intentionally does not load `.env`.

A safe documentation-only `.env.example` could contain:

```dotenv
# Non-secret example settings; copying this file does not activate it.
ROW_LIMIT=100
ORDER_MODE=strict
ORDER_LOG_LEVEL=INFO
ORDER_DRY_RUN=true
# Required for a future authenticated mode only; obtain through an approved channel.
DEMO_API_TOKEN=
```

The example file lists names and non-sensitive defaults, never real credentials or private endpoints. It is not consumed by D8 and `DEMO_API_TOKEN` is not a setting of that application. If a future project uses an actual `.env`, keep that private file out of version control and backups/sharing workflows as appropriate. A `.gitignore` policy for an application can ignore `.env` and local variants while allowing an audited `.env.example`; it does not untrack already committed files and is not access control or encryption. Restrict access to local files; do not share them. If a real credential has been exposed, revoke/rotate it through the authorized issuer, remove it from active settings and follow incident response procedures. Deleting a commit or local file alone does not invalidate a token.

### D7 — Parent and child environments, without real secrets

```python
import os
import subprocess
import sys
from unittest.mock import patch

command = [sys.executable, "-I", "-c",
           "import os; print(os.getenv('DEMO_CHILD_MODE', 'missing'))"]
with patch.dict(os.environ, {"DEMO_CHILD_MODE": "test"}):
    inherited = subprocess.run(command, capture_output=True, text=True,
                               check=True, timeout=5)
    custom = os.environ.copy()
    custom.pop("DEMO_CHILD_MODE", None)
    controlled = subprocess.run(command, env=custom, capture_output=True,
                                text=True, check=True, timeout=5)
    print("inherited:", inherited.stdout.strip())
    print("explicit mapping:", controlled.stdout.strip())
    print("parent still:", os.getenv("DEMO_CHILD_MODE"))
```

Expected stdout:

```text
inherited: test
explicit mapping: missing
parent still: test
```

`env=` supplies the child's environment instead of simply inheriting the default; it is a whole mapping, not a patch. D7 preserves unrelated runtime variables for this trusted interpreter, then removes only the synthetic key. That is not an environment sanitization solution for arbitrary children. For production children, design a minimal allowlist that retains only necessary OS/runtime variables (Windows requirements can differ). Avoid spawning untrusted processes; environment values may be accessible through inherited state, diagnostic reports, crash dumps, privileged process inspection and misconfigured CI. Never print `os.environ`, full configuration objects containing credentials, raw tokens, request headers or exception text that includes secrets. Prefer managed secret delivery and least privilege where available. Environment variables can be a delivery mechanism but are not a secret manager, not encrypted storage and not a guarantee against access by a compromised process. Avoid setting secrets in command-line options. Secret-free effective configuration reports should enumerate known non-sensitive fields and omit raw credentials entirely; redaction alone can miss unknown fields.

## 10. Guided implementation — Validated configuration plan CLI

**Problem:** The future CSV-to-JSON tool must accept non-secret execution settings from all four sources and validate them before it opens any application data. Implement a plan-only CLI that returns effective typed settings and their provenance. It never converts data, connects to services, writes a report file or authenticates. `dry_run` is a planned setting only; even when it is false, this example performs no work beyond producing the plan. A real runner must explicitly apply the policy at its own operation boundary.

**Contract and data schema:** a trusted private regular JSON file, explicitly supplied via `--config`, may contain any subset of the four keys. No unknown keys, duplicates or nonstandard constants. UTF-8 without BOM, single object, at most 2,048 raw bytes. No implicit file search, .env loading, environment expansion or JSON null-as-unset. Omitted file is allowed; explicitly selected missing/invalid file is fatal. Relative config paths resolve from the working directory. `Path` is not a permission or identity check. Only stable, trusted private files are in scope; symlink/TOCTOU hardening belongs to File 12 and later security.

| Key | Built-in default | JSON type and range | Environment name and lexical contract | CLI override |
|---|---|---|---|---|
| `row_limit` | `100` | Integer 1–1,000 (not Boolean) | `ROW_LIMIT`: 1–4 ASCII decimal digits, value 1–1,000 | `--row-limit` same lexical contract |
| `mode` | `strict` | String strict/quarantine | `ORDER_MODE`: exact lowercase value | `--mode` |
| `log_level` | `INFO` | String DEBUG/INFO/WARNING/ERROR/CRITICAL | `ORDER_LOG_LEVEL`: exact uppercase value | `--log-level` |
| `dry_run` | `true` | Boolean | `ORDER_DRY_RUN`: exact `true`/`false` | `--dry-run`/`--no-dry-run` |

Every supplied recognized layer must be valid, including losing values. CLI parsing accepts raw values then the resolver validates them; unknown options or missing option operands are usage failures. Repeated options use the last parsed occurrence by normal argparse behavior; validation applies to the resulting per-option value, not each repeated token. Avoid repeated flags in automation; conflicting repeats are not separately diagnosed in this example. `--help` is a standalone success path and does not load settings. Unrelated environment keys are not merged. Fixed source names are `default`, `file`, `environment`, `CLI`. Output is one JSON object (ASCII characters only for the allowed schema) with `action`, `settings`, `sources` and trailing newline, emitted on stdout; INFO completion logs on stderr when permitted by the level. Public config errors are fixed key/source reasons on stderr, never raw values or private paths. Parser errors omit raw arguments. Exit code 0 plan/help success, 1 configuration or ordinary output failure, 2 usage failure. No code 3 because no records are processed. Unexpected runtime/stream/shutdown failures may yield other statuses; stdout can be partial if writing fails and diagnostics can also fail. Logging is best effort, not an audit guarantee.

The code below separates `build_parser`, `read_config`, `validate`, `resolve_config`, and the CLI boundary. `ConfigError` inherits `ValueError`; catch it specifically to emit safe known messages. `SafeParser.error` overrides normal diagnostics with fixed public usage. Python's JSON `object_pairs_hook` receives ordered member pairs before dictionary construction; duplicate detection therefore still sees escaped equivalent keys. `parse_constant` rejects NaN/Infinity/-Infinity. File values are validated at merge time, not merely parsed. The JSON document size limit reduces risk, but does not promise bounded wall time or comprehensive protection against hostile parser inputs. `is_file` is not race-free and follows symlinks; this code assumes a stable trusted workspace.

### D8 — Save as `config_plan.py`


```python
import argparse
import json
import logging
import os
import sys
from pathlib import Path

MAX_CONFIG_BYTES = 2048
DEFAULTS = {"row_limit": 100, "mode": "strict", "log_level": "INFO",
            "dry_run": True}
ENV_KEYS = {"row_limit": "ROW_LIMIT", "mode": "ORDER_MODE",
            "log_level": "ORDER_LOG_LEVEL", "dry_run": "ORDER_DRY_RUN"}
MODES = ("strict", "quarantine")
LEVELS = ("DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL")


class ConfigError(ValueError):
    """A fixed, public diagnostic, never a raw configuration value."""


class SafeParser(argparse.ArgumentParser):
    def error(self, message):
        # argparse's default message may echo untrusted tokens.
        self.print_usage(sys.stderr)
        self.exit(2, "error: invalid arguments; use --help\n")


def build_parser():
    parser = SafeParser(prog="config_plan", allow_abbrev=False,
                        description="Show validated non-secret settings only.")
    parser.add_argument("--config", type=Path, help="trusted local JSON file")
    parser.add_argument("--row-limit", help="ASCII integer from 1 to 1000")
    parser.add_argument("--mode", help="strict or quarantine")
    parser.add_argument("--log-level", help="DEBUG, INFO, WARNING, ERROR or CRITICAL")
    parser.add_argument("--dry-run", action=argparse.BooleanOptionalAction,
                        default=None, help="planned execution policy")
    return parser


def validate(key, value, source):
    """Return a typed value; source is an internal, fixed label."""
    message = f"invalid {key} in {source}"
    if key == "row_limit":
        if source in ("environment", "CLI"):
            if (type(value) is not str or not 1 <= len(value) <= 4
                    or not value.isascii() or not value.isdecimal()):
                raise ConfigError(message)
            value = int(value)
        if type(value) is not int or not 1 <= value <= 1000:
            raise ConfigError(message)
    elif key == "mode":
        if type(value) is not str or value not in MODES:
            raise ConfigError(message)
    elif key == "log_level":
        if type(value) is not str or value not in LEVELS:
            raise ConfigError(message)
    elif key == "dry_run":
        if source == "environment":
            if type(value) is not str or value not in ("true", "false"):
                raise ConfigError(message)
            value = value == "true"
        if type(value) is not bool:
            raise ConfigError(message)
    else:
        raise ConfigError("unknown configuration key")
    return value


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ConfigError("duplicate configuration key")
        result[key] = value
    return result


def reject_constant(token):
    raise ConfigError("nonstandard JSON constant in configuration")


def read_config(path):
    # Only trusted, stable, regular files in a private lab workspace.
    # is_file is not an authorization or race-free security check.
    try:
        if not path.is_file():
            raise ConfigError("configuration must be a regular file")
        with path.open("rb") as stream:
            raw = stream.read(MAX_CONFIG_BYTES + 1)
    except OSError:
        raise ConfigError("cannot read configuration file") from None
    if len(raw) > MAX_CONFIG_BYTES:
        raise ConfigError("configuration exceeds byte limit")
    try:
        data = json.loads(raw.decode("utf-8"), object_pairs_hook=unique_object,
                          parse_constant=reject_constant)
    except ConfigError:
        raise
    except (ValueError, RecursionError):
        raise ConfigError("invalid configuration JSON") from None
    if type(data) is not dict:
        raise ConfigError("configuration must be a JSON object")
    if any(key not in DEFAULTS for key in data):
        raise ConfigError("unknown configuration key")
    return data


def resolve_config(file_values, environ, cli_values):
    # Validate every explicitly supplied layer, not just the winning values.
    effective = {}
    sources = {}
    env_values = {key: environ[name] for key, name in ENV_KEYS.items()
                  if name in environ}
    for source, layer in (("default", DEFAULTS), ("file", file_values),
                          ("environment", env_values), ("CLI", cli_values)):
        for key, raw in layer.items():
            effective[key] = validate(key, raw, source)
            sources[key] = source
    return effective, sources


def main(argv=None, environ=None):
    args = build_parser().parse_args(argv)
    if environ is None:
        environ = os.environ
    cli_values = {key: getattr(args, key) for key in DEFAULTS
                  if getattr(args, key) is not None}
    try:
        file_values = read_config(args.config) if args.config is not None else {}
        effective, sources = resolve_config(file_values, environ, cli_values)
    except ConfigError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 1

    # Configure one application-owned handler, only after validation.
    logger = logging.getLogger("config_plan")
    previous_level, previous_propagate = logger.level, logger.propagate
    handler = logging.StreamHandler(sys.stderr)
    handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
    logger.addHandler(handler)
    logger.setLevel(effective["log_level"])
    logger.propagate = False
    try:
        # All fields are allowlisted non-secret values. No paths or raw env dump.
        print(json.dumps({"action": "plan", "settings": effective,
                          "sources": sources}, sort_keys=True), flush=True)
        logger.info("configuration validated")
    except OSError:
        print("error: output failure", file=sys.stderr)
        return 1
    finally:
        logger.removeHandler(handler)
        handler.close()
        logger.setLevel(previous_level)
        logger.propagate = previous_propagate
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Running the CLI in a private workspace

Create a new `settings.json` (do not overwrite an existing file) containing:

```json
{"row_limit": 200, "mode": "quarantine", "dry_run": false}
```

In a disposable Bash session where the four documented environment variables are otherwise absent, run:

```bash
ROW_LIMIT=300 python config_plan.py --config settings.json --row-limit 400
```

Expected stdout (one line, sorted keys):

```json
{"action": "plan", "settings": {"dry_run": false, "log_level": "INFO", "mode": "quarantine", "row_limit": 400}, "sources": {"dry_run": "file", "log_level": "default", "mode": "file", "row_limit": "CLI"}}
```

Expected stderr: `INFO configuration validated` followed by a newline. Expected process status: 0. In Bash, check `$?` immediately after the command (`printf '%s\n' "$?"`). If you use PowerShell, inspect `$LASTEXITCODE` instead; `cmd.exe` exposes `%ERRORLEVEL%`. All manual runs assume the script, file and interpreter are available and the other recognized environment variables are absent unless specified. Use the portable tests below for fully controlled recognized values. If Bash commands are unavailable, use the controlled child-process technique from D6/D7 to run this script with the chosen overrides.

**Execution trace:**

| Step | `row_limit` | `mode` | `log_level` | `dry_run` |
|---|---|---|---|---|
| Defaults | 100 | strict | INFO | True |
| File | 200 | quarantine | INFO | False |
| Environment | 300 | quarantine | INFO | False |
| CLI | 400 | quarantine | INFO | False |
| Final source | CLI | file | default | file |

Observe that a CLI override does not erase the file's mode or Boolean. The parser initially produces a `Namespace`; the comprehension includes only non-None arguments for setting keys. It deliberately excludes `--config` from the effective settings (the file path is an instruction about where to read, not public output). `read_config` acquires and closes one binary handle; invalid JSON never reaches the merger. `resolve_config` selects only four recognized environment keys. Every selected layer is normalized to the same Python schema before updating the maps. If an error is raised, no plan is printed and no logging handler is configured. On success the named logger is set to the validated level and one owned handler sends a fixed completion event to stderr. The handler is detached and closed in `finally`; the previous logger level and propagation are restored. The script is intended for fresh processes; it does not guarantee unique logging if embedded in an application that already attaches handlers to that logger, or if concurrent code changes logging configuration.

Try a deliberately invalid lower layer: `ROW_LIMIT=bad python config_plan.py --row-limit 400` in the same clean disposable Bash session. Expect empty stdout, `error: invalid row_limit in environment` on stderr and status 1. Try `python config_plan.py --no-dry-run`: explicit False survives because `False is not None`. Try `python config_plan.py --help`: usage documentation goes to stdout, status 0, no JSON and no config access. Try `python config_plan.py --row-l 12`: abbreviations are disabled; usage and a fixed error go to stderr and status 2. Help is a special output path; do not pass it to an automatic JSON consumer. To inspect log filtering, set `--log-level WARNING`; the plan is still emitted, but the INFO message is suppressed. Never interpret empty stderr as evidence that processing succeeded: inspect status and parse stdout.

Invariants to defend: every successful `settings` key has exactly one corresponding `sources` entry; effective types and ranges match the schema; the highest supplied valid layer wins for each key; malformed recognized input cannot be hidden by a higher layer; no path, arbitrary environment key or raw invalid value is in the plan or ordinary fixed diagnostics. These are application contracts, not promises about Python runtime warnings, arbitrary plug-ins, interpreter crashes or hostile operating-system state.

## 11. Automated verification — T1

Save the next block as `test_config_plan.py`, alongside `config_plan.py`. Run `python -m unittest -v` and then `python -O -m unittest -v` in that scratch directory. `-O` removes normal `assert` statements, not `unittest` assertions; production validation must not depend on `assert`. The suite deliberately separates direct pure-function cases from actual subprocess status and channel checks. It clears the four application environment keys in a copied mapping before applying synthetic overrides, so your own settings cannot silently change expectations. It launches only the trusted current interpreter. The temporary directory is cleaned by `addCleanup` even if a test fails. All paths and data are synthetic; the tests may overwrite only their own disposable fixture in `setUp`'s unique directory. Each subprocess has a five-second timeout; a slow host may need a documented adjustment. Test failures should be investigated, not hidden by skipping tests.

```python
import itertools
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

import config_plan as app

SCRIPT = Path(app.__file__).resolve()


class ConfigTests(unittest.TestCase):
    def setUp(self):
        self.tmp = tempfile.TemporaryDirectory()
        self.addCleanup(self.tmp.cleanup)
        self.root = Path(self.tmp.name)
        self.path = self.root / "settings.json"

    def run_cli(self, *args, env=None):
        child_env = os.environ.copy()
        for name in app.ENV_KEYS.values():
            child_env.pop(name, None)
        child_env.update(env or {})
        return subprocess.run([sys.executable, str(SCRIPT), *args],
                              cwd=self.root, env=child_env, capture_output=True,
                              text=True, encoding="utf-8", timeout=5)

    def write(self, content):
        self.path.write_bytes(content)

    def result(self, proc):
        self.assertEqual(proc.returncode, 0, proc.stderr)
        return json.loads(proc.stdout)

    def failure(self, proc, status=1):
        self.assertEqual(proc.returncode, status)
        self.assertEqual(proc.stdout, "")
        self.assertIn("error:", proc.stderr)
        self.assertNotIn("Traceback", proc.stderr)

    def test_defaults(self):
        result = self.result(self.run_cli())
        self.assertEqual(result["settings"], app.DEFAULTS)
        self.assertEqual(set(result["sources"].values()), {"default"})
        self.assertFalse(self.path.exists())

    def test_file(self):
        self.write(b'{"row_limit":200,"dry_run":false}')
        result = self.result(self.run_cli("--config", str(self.path)))
        self.assertEqual(result["settings"]["row_limit"], 200)
        self.assertIs(result["settings"]["dry_run"], False)
        self.assertEqual(result["sources"]["dry_run"], "file")

    def test_environment(self):
        result = self.result(self.run_cli(env={"ROW_LIMIT":"300"}))
        self.assertEqual(result["settings"]["row_limit"], 300)
        self.assertEqual(result["sources"]["row_limit"], "environment")

    def test_cli(self):
        result = self.result(self.run_cli("--row-limit", "400"))
        self.assertEqual(result["settings"]["row_limit"], 400)
        self.assertEqual(result["sources"]["row_limit"], "CLI")

    def test_precedence_matrix(self):
        for file_on, env_on, cli_on in itertools.product((False, True), repeat=3):
            with self.subTest(file=file_on, env=env_on, cli=cli_on):
                result, sources = app.resolve_config(
                    {"row_limit": 200} if file_on else {},
                    {"ROW_LIMIT":"300"} if env_on else {},
                    {"row_limit":"400"} if cli_on else {})
                expected = ((400, "CLI") if cli_on else
                            (300, "environment") if env_on else
                            (200, "file") if file_on else (100, "default"))
                self.assertEqual((result["row_limit"], sources["row_limit"]), expected)

    def test_mixed_sources(self):
        self.write(b'{"row_limit":200,"mode":"quarantine"}')
        result = self.result(self.run_cli("--config", str(self.path), "--no-dry-run",
                                         env={"ORDER_LOG_LEVEL":"ERROR"}))
        self.assertEqual(result["sources"], {"row_limit":"file", "mode":"file",
                         "log_level":"environment", "dry_run":"CLI"})
        self.assertIs(result["settings"]["dry_run"], False)

    def test_explicit_false(self):
        result = self.result(self.run_cli("--no-dry-run"))
        self.assertIs(result["settings"]["dry_run"], False)
        self.assertEqual(result["sources"]["dry_run"], "CLI")

    def test_explicit_true(self):
        result = self.result(self.run_cli("--dry-run", env={"ORDER_DRY_RUN":"false"}))
        self.assertIs(result["settings"]["dry_run"], True)

    def test_empty_environment_is_invalid(self):
        self.failure(self.run_cli(env={"ROW_LIMIT":""}))

    def test_invalid_lower_environment_not_hidden(self):
        self.failure(self.run_cli("--row-limit", "400", env={"ROW_LIMIT":"bad"}))

    def test_invalid_lower_file_not_hidden(self):
        self.write(b'{"row_limit":false}')
        self.failure(self.run_cli("--config", str(self.path), "--row-limit", "400"))

    def test_integer_range(self):
        for raw in ("0", "1001", "-1", "1.0", " 1", "+1", "1_0", "１２", "00001"):
            with self.subTest(raw=raw):
                with self.assertRaises(app.ConfigError):
                    app.resolve_config({}, {"ROW_LIMIT":raw}, {})
        for raw, expected in (("1", 1), ("1000", 1000), ("0001", 1)):
            self.assertEqual(app.resolve_config({}, {"ROW_LIMIT":raw}, {})[0]["row_limit"], expected)

    def test_file_type(self):
        for value in (True, False, "12", 1.0, None, [], {}):
            with self.subTest(value=value):
                with self.assertRaises(app.ConfigError):
                    app.resolve_config({"row_limit":value}, {}, {})

    def test_invalid_mode(self):
        self.failure(self.run_cli("--mode", "fast"))

    def test_invalid_level(self):
        self.failure(self.run_cli(env={"ORDER_LOG_LEVEL":"info"}))

    def test_boolean_conversion(self):
        for raw in ("false", "true"):
            result, _ = app.resolve_config({}, {"ORDER_DRY_RUN":raw}, {})
            self.assertIs(result["dry_run"], raw == "true")
        for raw in ("False", "0", "", "yes"):
            with self.assertRaises(app.ConfigError):
                app.resolve_config({}, {"ORDER_DRY_RUN":raw}, {})

    def test_missing_file(self):
        self.failure(self.run_cli("--config", str(self.path)))

    def test_directory(self):
        self.failure(self.run_cli("--config", str(self.root)))

    def test_malformed_json(self):
        for raw in (b'{', b'{}{}', b'\xff', b'\xef\xbb\xbf{}', b'[]', b'{"row_limit":NaN}'):
            with self.subTest(raw=raw):
                self.write(raw)
                with self.assertRaises(app.ConfigError):
                    app.read_config(self.path)

    def test_duplicate_key(self):
        self.write(b'{"row_limit":1,"row_limit":2}')
        self.failure(self.run_cli("--config", str(self.path)))

    def test_escaped_duplicate_key(self):
        self.write(b'{"row_limit":1,"row_\\u006cimit":2}')
        with self.assertRaises(app.ConfigError):
            app.read_config(self.path)

    def test_unknown_key(self):
        self.write(b'{"SYNTHETIC_SECRET_42":"marker"}')
        p = self.run_cli("--config", str(self.path))
        self.failure(p)
        self.assertNotIn("SYNTHETIC_SECRET_42", p.stderr)

    def test_exact_byte_limit(self):
        self.write(b'{}' + b' ' * (app.MAX_CONFIG_BYTES - 2))
        self.assertEqual(app.read_config(self.path), {})
        self.write(b'{}' + b' ' * (app.MAX_CONFIG_BYTES - 1))
        with self.assertRaises(app.ConfigError):
            app.read_config(self.path)

    def test_secret_environment_not_printed(self):
        p = self.run_cli(env={"DEMO_API_TOKEN":"SYNTHETIC_SECRET_42"})
        self.result(p)
        self.assertNotIn("SYNTHETIC_SECRET_42", p.stdout + p.stderr)

    def test_invalid_value_not_printed(self):
        p = self.run_cli(env={"ROW_LIMIT":"SYNTHETIC_SECRET_42"})
        self.failure(p)
        self.assertNotIn("SYNTHETIC_SECRET_42", p.stdout + p.stderr)

    def test_invalid_argument_not_printed(self):
        p = self.run_cli("--unknown", "SYNTHETIC_SECRET_42")
        self.failure(p, 2)
        self.assertNotIn("SYNTHETIC_SECRET_42", p.stdout + p.stderr)

    def test_no_abbreviation(self):
        self.failure(self.run_cli("--row-l", "10"), 2)

    def test_help_bypasses_environment(self):
        p = self.run_cli("--help", env={"ROW_LIMIT":"bad"})
        self.assertEqual(p.returncode, 0)
        self.assertIn("--row-limit", p.stdout)
        self.assertEqual(p.stderr, "")

    def test_log_threshold(self):
        normal = self.run_cli()
        quiet = self.run_cli("--log-level", "WARNING")
        self.assertEqual(normal.stderr, "INFO configuration validated\n")
        self.assertEqual(quiet.stderr, "")
        self.assertEqual(self.result(normal)["action"], self.result(quiet)["action"])
        self.assertEqual(self.result(normal)["settings"]["row_limit"], self.result(quiet)["settings"]["row_limit"])

    def test_fatal_error_visible_at_critical(self):
        self.failure(self.run_cli("--log-level", "CRITICAL", env={"ROW_LIMIT":"bad"}))

    def test_config_unchanged(self):
        raw = b'{"row_limit":200}\n'
        self.write(raw)
        self.result(self.run_cli("--config", str(self.path)))
        self.assertEqual(self.path.read_bytes(), raw)
        self.assertEqual(set(self.root.iterdir()), {self.path})

    def test_import_has_no_output(self):
        p = subprocess.run([sys.executable, "-c", "import config_plan"],
                           cwd=SCRIPT.parent, capture_output=True, timeout=5)
        self.assertEqual((p.returncode, p.stdout, p.stderr), (0, b"", b""))


if __name__ == "__main__":
    unittest.main()
```

### How to reason about the tests

The 32 test methods include subtests, so the number of input cases is larger than the method count. The precedence matrix exhausts the presence combinations for a single setting, not all possible values or combinations across every field. The direct validator tests isolate lexical, type and range mistakes. Subprocess tests prove that Python actually exits with the advertised code, rather than just returning a value inside a function. A valid `json.loads(proc.stdout)` also detects ordinary text accidentally mixed into the data stream; the tests separately check known log messages on stderr. Byte-boundary tests construct syntactically valid `{}` with whitespace padding at exactly 2,048 and 2,049 bytes, distinguishing a size failure from a parse failure. The missing/invalid and secret-marker tests check known negative cases; they do not prove absence of all possible secret disclosures. `test_config_unchanged` establishes that a known private source survives an ordinary plan invocation and that no extra file is created there.

Expected test-run outcome: all 32 methods pass in both modes; timings and formatting depend on platform. Do not fabricate an OK transcript. If a test fails, preserve the fixture, actual status/stdout/stderr and traceback (synthetic inputs only), then isolate the responsible function and rerun. A passing suite is evidence of the tested contracts, not of all production safety. Native Windows/macOS, embedded logging, concurrent environment changes, failed diagnostic sinks, permission errors and crash recovery require their own integration tests. Use the independent tasks to add genuinely new tests, rather than rerunning the exact same examples and claiming coverage of all scenarios.

## 12. Correctness, complexity and engineering trade-offs

Let `B` be the raw bytes of the explicitly selected configuration file; `K` the number of recognized setting keys (4 here); `L` the number of layers (4); `V` the total length of selected raw setting values. A read uses at most 2,049 requested bytes, including overflow sentinel. The JSON parser materializes an object; expected work is proportional to a small ordinary document's size plus parser/type costs, with O(B) input/storage for the accepted flat schema and possible additional object/decoder overhead. Do not claim an exact upper bound on parser CPU or stack based only on byte length. In the example `B ≤ 2048` for accepted input; the file is buffered internally and memory is not exactly 2,049 bytes. Rejected nested JSON may be parsed before schema rejection. Size restriction and caught recursion errors mitigate but do not eliminate denial-of-service risks. For hostile arbitrary inputs use a purpose-built hardened contract and relevant later modules.

The merge walks at most K keys per layer: O(LK) dictionary operations on these small mappings under normal hashing assumptions, plus validation of selected strings. Environment lookup examines four names, not all process variables. In a generic schema, expected space for the effective values and sources is O(K) plus their representations; intermediate `env_values` adds up to K references. Values in `os.environ` already exist as Python/OS strings; short-circuit length checks prevent converting huge numeric values but do not remove memory already allocated to the environment or CLI tokens. `argparse` and the OS consume resources independently of the config file limit. The tests copy the environment for child launch, which has costs proportional to its contents; that is not what the resolver does. With the fixed schema and allowed ranges, the plan and diagnostic strings have bounded length; no input records or full environments accumulate. No wall-time or RSS benchmark is claimed.

Worked reasoning: four layers can supply up to 4 × 4 = 16 known entries (defaults always supply four). A single setting has eight presence combinations for the three optional layers; four settings are resolved independently, but full interaction coverage grows when adding cross-field rules and multiple allowed values. If row limit 400 means at most 400 input records in a later converter, a naïve list of 400 very large records could still use excessive memory. Keep a hard byte limit and record limit independent. If an operator asks for 1,001, reject rather than silently clamp to 1,000: clamping hides a mistaken request and changes provenance semantics.

| Design option | Advantage | Cost or failure mode | Recommendation in this lesson |
|---|---|---|---|
| Hard-code everything | Minimal plumbing | Rebuild/edit source for every environment | Reserve hard-coding for stable invariants and safe default definitions |
| Environment only | Easy deployment injection | Strings only, invisible conflicts, secret exposure risks | Use for explicit overrides; validate |
| Config file only | Grouped settings and typed JSON | Path/lifecycle, malformed data, possible accidental commits | Use explicit trusted non-secret file |
| CLI only | Visible per-invocation intent | Long commands, history exposure, absent/default ambiguity | Use explicit override flags; never secret options |
| Layered config | Flexible, provenance helps debugging | More contracts/tests and precedence complexity | Keep few layers, schema and explicit policy |
| Validate only winners | Tolerates overridden stale settings | Latent invalid values become active later | Not chosen; validate every supplied layer |
| Read configuration repeatedly | Can reflect local changes | Inconsistent behavior, global dependency, extra work | Resolve once at startup |
| Return full raw settings for debugging | Easy introspection | Secret and injection exposure | Report only allowlisted safe fields and source labels |

Do not use configuration precedence as an authorization system. A permitted value is not necessarily permitted for the caller: an operator may lack permission to increase limits or access a destination. Future services require authentication/authorization, quotas, policy and change management beyond this lesson. In a live reload design, construct and validate a new snapshot before atomically switching readers, define ownership, and decide whether failure retains the old snapshot; this is intentionally deferred.

## 13. Systematic debugging, security and failure policy

Start with a small controlled invocation. Verify the actual executable, working directory, exact requested config filename (privately), interpreter version, and exit status. Then isolate source presence and expected value type without printing secrets. Test with only defaults, add file, add environment, add CLI one layer at a time. Use `sources` to identify the winning layer and compare its contract to the intended settings. A malformed lower layer intentionally fails before provenance is returned. Inspect the fixed diagnostic to locate field/source; inspect the value privately at the authorized source, never in a shared log. If parsing fails, validate UTF-8 bytes and syntax in a private synthetic fixture and check duplicate keys/unknown keys. Test the same values through direct resolver calls before debugging shell quoting. If logging is missing, inspect the validated log level and the handler routing, not the JSON output. If a child behaves differently, verify whether the setting was exported or supplied to that child's mapping. Do not weaken a safety invariant to make a test green.

| Symptom | Probable cause | Investigation / repair |
|---|---|---|
| Default chosen despite `.env` existing | No loader was called | Confirm explicit source; use approved launcher/loader later, not automatic assumptions |
| Config file seems ignored | Environment/CLI value wins | Inspect safe source label; remove synthetic override and repeat |
| Empty string interpreted as default | Truthiness used for presence | Replace `or default` with membership or explicit sentinel |
| `false` turns into True | `bool(raw_string)` | Enforce exact token allowlist and map explicitly |
| JSON `true` accepted as integer | `isinstance(value, int)` without Boolean exclusion | Test exact integer type and range |
| CLI omitted but overrides file | Parser supplies non-None default | Keep parser omission sentinel; define default once in resolver |
| Valid number rejected | Lexical contract excludes sign, space, Unicode digits, underscores, long spelling | Compare policy, not just what `int()` accepts |
| Existing config not readable | Missing, wrong working directory, directory, permissions or I/O error | Verify intended private path; never elevate just to bypass permission failure |
| Duplicate fields unexpectedly win | Default JSON duplicate handling | Reject duplicate object members before conversion |
| Help displays on stdout | Help path bypasses data output | Check invocation and status; don't pipe help to JSON parser |
| Raw setting appears in diagnostics | Parser errors or exception logging echo tokens | Use fixed public errors, allowlist event metadata, marker tests |
| Nonzero status but partial stdout | Output sink failed after bytes were written | Treat result as uncommitted; consumer checks status and complete schema; no pipe rollback |

Security checklist for this lab: do not load untrusted `.env` as shell code; no arbitrary executable configuration; no secrets in defaults, examples, CLI or output; fail early on known invalid settings; reject unknown file keys; close owned handles; keep actual process environment private; only read authorized regular files in stable workspace; never conflate `is_file()` with authorization; preserve no-write behavior. Catch known configuration errors, not blanket `except Exception: pass`. Runtime warnings and infrastructure failures are not covered by safe error strings. A logger may fail internally; logging success is not guaranteed. Real services require controls for access, rotation, secret inventory, monitoring, deployment validation, and failure recovery. A `.gitignore` is an accident-prevention measure, not an access boundary. Never use an actual leaked token for a test.

## 14. Guided practical coding exercises

All activities in Sections 14–16 use Python 3.13, standard library, the private scratch environment in Section 3, synthetic values only, no network, and the contracts in Sections 6–10 unless explicitly changed. Each exercise must produce source, fixture definitions, expected-versus-actual observations, tests including normal/boundary/invalid/failure cases, cleanup confirmation and a brief defense of complexity and decisions. Use fixed names for synthetic keys; never dump real environment contents. Treat `stdout`, `stderr` and status separately for CLIs. Prefer a direct mapping for pure-function tests and child process isolation for shell/process checks. Record any platform limitation rather than inventing evidence.

### G1 — Diagnose presence and conversion (beginner, Sections 5–7)

Purpose: distinguish missing, empty and numeric text, and required versus optional settings. Prerequisites: dictionaries, `None`, conditions, `int`, `ValueError`; tools `python`, `unittest` optional. Problem: implement a function taking a synthetic mapping and returning a typed `row_limit` with default 100 only if `ROW_LIMIT` is absent. Use the 1–4 ASCII decimal digit contract, 1–1,000 range; no mutation of input mapping. For this guided function, return an integer; raise `ValueError` with fixed reason on invalid input, never the raw value. Also implement a required `DEMO_REGION` selector for `local` or `test`; missing region fails.

Decompose: (1) use `.get` with `None` for absence in a mapping whose values must be strings; (2) if absent choose the documented default; (3) validate type, length, ASCII/decimal tests before `int`; (4) check range; (5) for required region, distinguish missing and invalid; (6) call with controlled dictionaries. Trace `{"ROW_LIMIT":"0001"}`: present → string length 4 → ASCII digits → integer 1 → success. For `{"ROW_LIMIT":""}`: present → length 0 → reject; never default. Begin from D2/D3, but combine into your own functions. Hint ladder: use membership; use short-circuit conditions; compare exact boundary values. Do not access `os.environ` inside the pure function.

| Input | Expected |
|---|---|
| `{}` for optional limit | 100 |
| `{"ROW_LIMIT":"1"}` / `{"ROW_LIMIT":"1000"}` | 1 / 1000 |
| `{"ROW_LIMIT":"0"}`, `"1001"`, `""`, `" 2"`, `"1_0"` | Fixed `ValueError` |
| Missing `DEMO_REGION` | Required-setting error |
| `{"DEMO_REGION":"test"}` / `{"DEMO_REGION":"prod"}` | test / fixed invalid error |

Also test an injected non-string value and a secret-like invalid marker; no raw content in the exception. Debug by tracing presence before conversion; if `int` fails before your own syntax check, reorder validation. Work is O(length of checked raw string) with bounded conversion, O(1) setting count; input mapping remains unchanged. No files or resources acquired. Acceptance: all cases pass, no implicit truthiness, no raw secret in diagnostic, explain why `int` alone is insufficient. Deliver code, test table and your trace.

### G2 — Prove the complete precedence matrix (intermediate, Section 8 and D8)

Purpose: isolate per-field precedence and conflict validation. Prerequisites: G1 and dictionaries, loops; tools `unittest` and optional `itertools.product` (a helper producing Cartesian combinations). Problem: test `resolve_config` with each of the three optional sources present or absent for the row limit. File supplies integer 200, environment string `300`, CLI string `400`, default 100. Output typed value and exact provenance; for invalid recognized input raise `ConfigError`. Treat all provided lower layers as valid prerequisites, not merely winning values. Use direct mappings and no filesystem.

Guided steps: write expected outcomes manually from Section 8 before testing; iterate binary presence flags and construct three independent mappings; call resolver; compare both result and source. Next trace mixed sources: file `mode=quarantine`, environment `ORDER_DRY_RUN=false`, CLI `row_limit=400`; expected settings `{row_limit:400, mode:quarantine, dry_run:False, log_level:INFO}` with sources CLI/file/environment/default respectively. Finally pass environment `ROW_LIMIT=bad` with valid CLI override and ensure failure. Hints: use `for` over the eight combinations; avoid testing expected values by calling the same merge function; compare exact types when testing booleans. Test all eight presence states, lower-file invalid even with winning CLI, unknown file key, explicit false, and boundary 1/1,000. Debug source map independently from values; a correct value with wrong source is a failure. O(LK) map operations; no input mutation or file handle. Acceptance: eight matrix rows pass, two conflict failures pass, explicit false survives, source labels agree. Deliver table with observed results, code and evidence from both Python modes.

### G3 — Observe process configuration and `.env` separation (intermediate, Sections 5 and 9–11)

Purpose: verify an actual child process, help/diagnostic separation and file non-modification. Prerequisites: G1/G2, earlier CLI, JSON and context-managed files; tools `subprocess`, `tempfile`, `pathlib`, `os`, `json`. Problem: launch `config_plan.py` from a temporary directory with a copied child environment, remove the four recognized keys, create a new `.env` with `ROW_LIMIT=250` and `settings.json` with `{"row_limit":200}`. Do not load `.env`. Use absolute script path, `sys.executable`, argument list, `capture_output=True`, text decoding and a timeout. Output must be machine-readable settings on stdout, fixed diagnostics on stderr, and exact process status.

Guided steps: first run with no override: 100/default despite `.env`. Add `--config` pointing to the JSON: 200/file. Set child `ROW_LIMIT=300`: 300/environment. Add `--row-limit 400`: 400/CLI. Verify the bytes of both source files before/after. Add `--no-dry-run` and verify explicit false. Add malformed `ROW_LIMIT=""`, expect status 1 even with CLI, empty stdout and fixed diagnostic; missing config path is fatal. Test `--help` with invalid environment: status 0, human-readable help; `--unknown SYNTHETIC_SECRET_42`: status 2, marker absent in captured channels. Boundary tests use 1 and 1,000, and a private 2,048-byte valid JSON document versus 2,049 bytes. Hints: inspect `CompletedProcess.returncode` before parsing; never use `shell=True`; isolate environment and use `TemporaryDirectory`; preserve runtime variables needed by your interpreter. If status differs, distinguish parser usage error from config error; do not print the full `env`. Runtime is dominated by child startup, not just parsing. File input bounded; copied environment size depends on parent. Cleanup context closes fixture handles and removes private directory; child environment does not modify parent. Acceptance: all planned runs and negative cases match channels/status, source bytes unchanged, no real secret, independently explain why `.env` has no effect. Deliver commands, synthetic fixture bytes, status/channel evidence and test results.

## 15. Independent programming exercises — no complete solutions

Attempt these without AI or copying D8 wholesale. Use the common safety/evidence contract above. You may consult Python help and prior lessons, but write your own implementation and explain each choice. The hints are deliberately limited; ask for hints only after you have made a genuine attempt.

### I1 — Typed configuration for a local tokenizer batch (beginner to intermediate, Sections 6–7)

Problem: write a pure resolver for a synthetic mapping with `BATCH_SIZE` (default `16`, ASCII digits length 1–3, range 1–128) and required `TOKENIZER_MODE` (`word` or `character`). Return typed dictionary `batch_size:int, tokenizer_mode:str`; use only supplied mapping, do not mutate it; raise a fixed error on invalid settings. No actual tokenizer or model required. Prerequisites: G1, dictionary/function/exception basics; standard library only; no files or external services. Normal example: `{"TOKENIZER_MODE":"word"}` → batch size 16, mode word. Boundary: 1 and 128; explicit empty, 0, 129, `1.5`, whitespace, non-string and Unicode digits invalid; missing or unknown mode fatal. Failure test uses a synthetic secret marker as the invalid mode and verifies fixed error does not contain it. Hint progression: identify presence; normalize strings; enforce the allowed set/range. Debug by writing input and expected types first; no mutation of parent environment. Complexity: fixed key count with bounded conversion; no open resources. Deliver own code, tests (including normal, boundary, invalid and failure) and a short explanation of required/default design. Acceptance: exact contract, no real secret, no string/Boolean confusion, independent defense without AI.

### I2 — Layered settings for a local evaluation job (intermediate, Sections 8–10)

Problem: implement an independent resolver for `sample_limit` (default 50, 1–500) and `include_failed` (default false). Use native JSON-style integer/Boolean values in the file mapping, `SAMPLE_LIMIT` (1–3 ASCII digits) and `INCLUDE_FAILED` (exact `true`/`false`) in an injected environment mapping, and explicitly supplied CLI-style values (`sample_limit` string or absent; `include_failed` Boolean or absent). Reject unknown file keys; ignore unrelated environment keys; apply the same strict-all-supplied-layers policy and produce values plus provenance. No actual file or network read required in this exercise; mappings are the boundary. Prerequisites: G1/G2 and D8; standard library only. Example: file `{sample_limit:80, include_failed:true}`, env `SAMPLE_LIMIT=90`, CLI `include_failed:false` → limit 90/environment and false/CLI. Required tests: all eight presence combinations for the numeric field, explicit false against lower true, exact range limits, invalid losing layer, JSON-style Boolean as integer, unknown key, and secret-marker invalid values. Hints: treat omission separately; write your expected matrix before implementation; reject lower layer before updating; do not reuse function under test to compute oracle. Debug with source labels; assert input dictionaries unchanged. Explain O(LK) merge and limits; no resource acquisition. Acceptance: correct schema/provenance, no raw invalid values, independent tests in both interpreter modes, no hidden fallback. Deliver code/test files, matrix, failure evidence and complexity note.

### I3 — Safe effective-config CLI (intermediate, Sections 9–13)

Problem: wrap I2 in a new CLI (`evaluation_plan.py`) supporting `--config`, `--sample-limit`, `--include-failed`/`--no-include-failed` and `--help`. Explicit trusted JSON file cap 512 bytes; strict UTF-8, single object, duplicate and unknown keys rejected, native types preserved. Default → file → environment → CLI. Validate all explicit layers; display only the two effective non-secret settings and their sources as JSON on stdout; one fixed INFO diagnostic on stderr after success, no raw token/path values in config/usage diagnostics. Status 0 success/help, 1 config error, 2 usage error. No evaluation data processed, no file writes. Prerequisites: I2, `argparse`, logging, safe file I/O and D8/T1; standard library only. Example with no inputs → sample_limit 50/default, include_failed false/default. Test file limit 512 and 513 bytes with whitespace padding, lower-layer conflict, explicit false, missing file, malformed JSON, malformed UTF-8, duplicate escaped key, unknown field, help, invalid option and secret marker; compare actual child statuses, validate stdout JSON, preserve file bytes. Hints: separate parser, bounded reader, resolver and output function; use a fixed error contract; keep tests independent of actual environment. Use only temporary directory and trusted child interpreter; close handles even on failure; never use actual data or real credentials. Debug source selection separately from I/O. Bound reads to 513 bytes; explain why this does not bound process RSS or launch overhead. Acceptance: all specified cases pass, no side effects beyond plan, no secret-like marker in ordinary output/diagnostics, explain why a config file is not an authorization mechanism. Deliver implementation, test suite, commands, fixture data, actual evidence and limitations.

## 16. Integrated mini-project — Configuration gateway for a batch converter

**Purpose and outcome:** Design the startup boundary of a hypothetical local order converter. The next scheduled module project will implement actual CSV parsing and JSON publication; this mini-project is deliberately only configuration and planning, not a duplicate of that project. Demonstrate independent engineering decisions, reproducibility, and safe non-secret reporting. Difficulty: intermediate. Prerequisites: all SC01/SC02 files, Files 06–09, Module 06 and exercises G1–I3; Python 3.13 standard library (`os`, `argparse`, `json`, `pathlib`, `logging`, `sys`, `tempfile`, `subprocess`, `unittest`). Use a scratch workspace you create; no new canonical roadmap files are required. Estimated duration: 2–3 hours after the lesson, adjusted by mastery.

**Problem and design:** Build a separate `batch_settings.py` application with four public settings: `row_limit` default 100 (integer 1–1,000), `mode` default `strict` (strict/quarantine), `log_level` default INFO (five standard levels), `output_format` default `json` (json/jsonl). Add a required **non-secret** environment-only setting `BATCH_PROFILE` (local/test) with no default. No mode may select a production service. Additional cross-field rule: when `output_format=jsonl`, `mode=quarantine` is allowed, but `row_limit` must be at most 500; for json the full 1–1,000 range is allowed. This is a teaching constraint, not a property of JSONL. Explain why cross-field constraints apply to the final typed combination, while each explicit individual field in every layer must independently pass its domain rules. A required environment-only profile cannot be supplied by config or CLI; reject attempts in those sources. Reject unknown config fields. Environment names: `ROW_LIMIT`, `ORDER_MODE`, `ORDER_LOG_LEVEL`, `ORDER_OUTPUT_FORMAT`, `BATCH_PROFILE`. No real credentials accepted or used.

**Input/output contract:** explicit optional `--config` path to a trusted local JSON document, raw size ≤2,048 bytes, UTF-8, no BOM, one flat object; JSON integers not booleans, strings exact case. CLI options `--row-limit`, `--mode`, `--log-level`, `--output-format`; optional settings absence sentinel; CLI raw integer ASCII 1–4 digits; exact enum spellings. The project precedence is defaults → file → environment → CLI; profile comes only from environment. The CLI emits one JSON object containing public settings, profile and provenance; stderr is fixed safe diagnostics and severity-filtered completion event; status 0 success/help, 1 configuration/fatal ordinary I/O error, 2 usage. Do not start data processing or write a report file. Do not echo file paths or raw invalid values. Help must work without profile or config. Never print unrecognized environment variables. Use a secret-free documentation-only `.env.example` in the scratch workspace to illustrate settings, with `BATCH_PROFILE=local` as a clearly explicit example (not a code default). No automatic dotenv loading. No external dependencies or actual secrets.

Representative acceptance cases:

| Case | Expected outcome |
|---|---|
| `BATCH_PROFILE=test`, all other sources absent | default settings, profile test from environment |
| File row_limit 200, mode quarantine; environment ROW_LIMIT 300; CLI row_limit 400; BATCH_PROFILE local | row_limit 400/CLI, mode quarantine/file, default level/format, profile local |
| Missing profile or `BATCH_PROFILE=""` | Status 1, no plan |
| `output_format=jsonl`, final limit 501 | Status 1, cross-field rule |
| `output_format=jsonl`, final limit 500 | Success |
| JSON row_limit 1,000 | Success with profile |
| Environment invalid row_limit, CLI valid | Status 1 even if winning value would be valid |
| File attempts `BATCH_PROFILE` or contains unknown key, duplicate, malformed UTF-8, oversized JSON | Status 1 |
| Unrecognized CLI token containing synthetic secret | Status 2, marker absent |
| `--help` with missing profile | Status 0, help stdout, no settings access |

**Implementation milestones (do not treat as a solution):** (a) write schema, source policy and error table; (b) write independent pure validators and merge function; (c) enforce final cross-field and required profile rule; (d) read bounded config with context management; (e) build parser and separate main boundary; (f) implement safe output/logging; (g) create unit and subprocess tests from the acceptance table; (h) run fresh default and conflict cases, inspect bytes/status and perform an independent code review. Hints in increasing specificity: separate source selection from conversion; preserve absent versus explicit value; use a source map per key and an explicit required-profile branch; cross-field validate only after constructing the final map. Do not add unsupported arbitrary keys or expose secrets to simplify tests. Use deterministic synthetic fixtures and do not call an actual converter.

**Verification and deliverables:** Provide source and tests in your own scratch repository, an example JSON config and secret-free `.env.example`, a short README with usage/status/precedence and assumptions, and an evidence log including Python version, exact commands, fixture contents, expected versus actual outputs/status, test results in normal and optimized modes, and limitations. Include the eight-row presence matrix for one key, lower-layer invalid test, mixed-field source test, 1/500/501/1,000 boundaries, exact 2,048/2,049 byte cases, invalid JSON type/unknown/duplicate keys, empty versus absent profile, source file preservation, and marker absence from ordinary success/failure output. Simulate a read failure using a missing path and explain the limits of such simulation; actual disk failure is not needed. Keep all tests tiny; no resource exhaustion; close owned handles and remove only disposable fixtures after evidence. Do not replace source input. Document O(LK) merge, bounded read size, parser limitations, process startup costs and why configuration range alone is not a runtime memory guarantee. Acceptance: all required cases pass, help bypass verified, deterministic sources, no raw invalid values, no side effects, independent implementation defended from scratch. Record remaining platform and governance limits honestly. No full implementation is provided here; learner work is required.

## 17. Industry applications and downstream integration

In a batch ETL tool, deployment settings often select a file format, batch size and error policy. A configuration error should be detected before opening destination files or committing transactions; the same version of the program can be exercised with different synthetic configurations. In backend services, settings select network timeouts, service endpoints, allowed environments and feature policy; validated values are not a substitute for authorization or service identity. In DevOps, the launcher/orchestrator can inject per-deployment environment settings; explicitly documented precedence prevents unexpected behavior when a local file and deployment variable conflict. In MLOps, batch size, artifact location, model identifier and evaluation thresholds are configuration, whereas the rules that keep model artifacts safe and data within resource limits are invariants. In GenAI/agentic systems, model names, token limits, maximum steps, budget and tool enablement must be validated and constrained; never permit configuration alone to bypass trusted tool permission or policy. For example, a request for maximum agent steps must be bounded by an independent service-side limit. Sensitive API credentials are not ordinary reportable settings. In AI infrastructure, reproducibility requires knowing which non-secret effective settings and version drove the workload; provenance helps diagnose cost and performance changes. Production observability and secret delivery are broader subjects, deferred here.

Handoff to the module project: reuse the separation of CLI invocation, settings validation, bounded file access, parsing, transformation, publication, log and status contracts. A plan is not an executed conversion, and successful configuration is only a prerequisite for valid data processing. The project brief owns its precise required CLI and scope; don't assume every illustrative setting here is mandatory there. Later modules cover broader config formats/tools, test architecture, secure coding, observability, performance and deployment. Study only the next scheduled material after demonstrating the competencies required by the curriculum gate.

## 18. AI-assisted coding verification and reproducible evidence

You may ask an AI assistant to explain a failing synthetic test or review a function you already implemented, but do not delegate the independent tasks. First state the contract, write representative tests and solve without AI. Review any proposed code line by line. Look for falsey merging (`value or old`), automatic `.env` assumptions, integer conversion without range validation, `bool(raw)` for strings, broad exception handling, logging of raw `os.environ`, config keys accepted without allowlists, duplicate JSON keys silently overwritten, lower invalid settings hidden, output side effects before validation, and parser defaults mistakenly overriding lower layers. Reject suggestions to print actual environments or secrets to diagnose a bug. Do not install packages based solely on generated code, run downloaded scripts, or copy `.env` contents into a prompt.

Use an isolated copy for deliberate mutation tests: change the precedence order, remove a range check, replace explicit presence testing with truthiness, bypass lower-layer validation, disable duplicate-key rejection, or print a synthetic invalid value. Predict which test should fail before running. Restore or discard the modified copy and re-run the clean tests; preserve both failure and restoration evidence. If a test cannot distinguish the defect from the correct implementation, strengthen it instead of claiming success. Never deliberately mutate a real deployment. A reviewer or AI may assert “all tests passed” without executing them, or may delete assertions, mock the behavior being tested, or weaken the expected result; examine the test diff and actually run the tests. Keep at least three independent holdout cases not shared with an AI code generator, including a conflict, boundary and secret marker. Defend the code without AI: explain why one override wins, show how to add a new field, predict failure output and identify a leak path. You must be able to fix a deliberately broken resolver yourself.

Evidence template (fill with real observed results, not these labels as fake output):

```text
Exercise ID / source revision:
Python version, interpreter path, OS, shell:
Synthetic fixture identifiers and contents (no secrets):
Known setting names and presence by layer (no unrelated env dump):
Expected typed settings and provenance, or error contract:
Actual stdout / stderr / process status:
Test command and actual summary; normal / optimized:
Mutation introduced, intended failing test, observed result, restoration:
Resource cleanup and source byte check:
Assumptions, unresolved failures, platform limits:
Independent explanation of design decisions:
```

Record actual code revision or hash if available, plus exact command and time of execution. Do not include private paths that disclose identities in shared artifacts. A code change after testing invalidates its previous execution evidence until the relevant tests rerun. Use expected outputs in this lesson as a reference, not as evidence of your own execution. No learner mastery is inferred from reading a document or from a generated answer.

## 19. Knowledge assessment, mastery verification and handoff

Answer these without AI, then demonstrate them in code. Use Section 18 to record your evidence and distinguish what you observed from what you inferred. No answer key for independent assessment is supplied.

1. Why separate stable program logic from external configuration? Give an invariant that should not be adjustable by an untrusted operator.
2. What is a process environment? How does a child normally obtain it, and can its changes automatically update the parent?
3. Compare `os.environ[key]`, `.get(key)` and `os.getenv(key, default)` for missing versus empty keys.
4. Why does `os.getenv('ROW_LIMIT', '100')` return a string and why is `int()` alone insufficient?
5. Predict the outcome for `"0"`, `"0001"`, `"1000"`, `"1001"`, `"1_0"` and `"１２"` under the lesson grammar.
6. Explain why `bool('false')` is True and how to parse a textual Boolean correctly.
7. Why must a JSON integer validator reject `True` even though `isinstance(True, int)` is True?
8. How does a required region differ from an optional limit? Why is an empty credential not a meaningful fallback?
9. State the four-layer precedence policy and explain why it is an application decision rather than a Python rule.
10. File supplies limit 200, environment 300, CLI 400; which wins and which source is reported? What if the environment value is malformed?
11. Why does an absent CLI option need a sentinel, and how does explicit `--no-dry-run` survive?
12. Why is per-key merging preferable to replacing the entire configuration object when only one option changes?
13. Distinguish a `.env` text file, process environment and third-party loader; what happens if D8 finds `.env` in the working directory?
14. What belongs in `.env.example` and why does `.gitignore` not remove an already committed secret from history?
15. Describe two ways environment-delivered secrets can leak and a safer diagnostic strategy.
16. Why read at most 2,049 bytes when the accepted config file limit is 2,048? Does this guarantee bounded process RSS?
17. Explain how duplicate JSON member detection works and why syntax alone is not application validity.
18. Describe the status/stdout/stderr contract for successful config, malformed setting, unknown CLI option and help.
19. How would you detect an implementation that ignores a malformed lower layer or accidentally accepts a Boolean as an integer? Name independent tests.
20. Where should config resolution happen relative to data-file access and output creation? How would you test that no work has started on failure?

**Provisional mastery gate (use approved curriculum gates when available):** answer at least 16 of 20 accurately, including questions 3, 6, 9–11, 13–16, 18 and 20; review and correct any missed safety or correctness item. Complete all guided tasks, all independent implementations and mini-project acceptance cases, with reproducible evidence. Write a pure typed resolver from an empty file without AI, prove eight presence combinations and a losing-layer failure, demonstrate an actual process with clean stdout, fixed stderr and correct status, show secret marker absence in both channels and source-byte preservation. Explain the limits of file size, environment secrecy, precedence, and tests. No pass if input validation is based only on `assert`, if raw secrets are printed, if false values disappear, if a malformed explicit setting silently defaults, or if untrusted paths are described as secure merely by checking existence. These are proposed file-level checks; they are not a substitute for stage/module governance or an assessment actually performed by the learner.

**Handoff:** This completes the configuration lesson in SC03. The next scheduled file is `Projects/01-csv-to-json-cli-with-malformed-record-handling.md`. Before starting actual converter implementation, consolidate exception handling, safe paths, encodings, CSV/JSON, streaming, CLI arguments, standard streams, logging and configuration. Only proceed under the required curriculum approval and after the prerequisite checks. The next file is a project specification, not a new conventional theory lesson.
