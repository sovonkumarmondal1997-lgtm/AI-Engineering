# Configuration Precedence and Validated Startup

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC01-Configuration-Validation-and-Startup  
**Lesson:** 12 — third scheduled topic in Module 18  
**Python baseline:** CPython 3.13  
**Level:** Foundation to intermediate production-oriented Python  
**Study sequence:** theory → prediction → guided coding → tests → independent implementation → mastery evidence

## 1. Purpose and learning outcomes

In File 01 you externalized application settings, loaded configuration and converted raw values into typed settings. In File 03 you learned how a program communicates rejection and operational failure through exceptions, streams and exit status. This lesson combines those capabilities into a predictable startup boundary. The focus is not learning another file format: it is designing the rules that decide **which value wins, whether the resulting configuration is valid, and when the program is allowed to acquire resources**.

Imagine a batch job that has a default limit of 100 records. A deployment file specifies 200. An operator exports `APP_LIMIT=300`. For one controlled execution, the operator specifies `--limit 400`. Without an explicit rule, two programmers may implement different behaviors even though both implementations read all four sources. A scheduler might then launch unexpectedly expensive jobs or repeatedly fail with a confusing error. The engineering objective is to make these outcomes predictable and independently verifiable.

After this lesson you should be able to:

- Specify a precedence policy and explain why that policy suits an application's operators.
- Distinguish absent, empty, invalid and explicitly supplied settings, including CLI defaults that accidentally override a file.
- Merge known keys, retain per-field provenance and validate effective typed values and cross-field relationships.
- Explain the difference between validating source structure, effective values, required dependencies and actual resource initialization.
- Implement an explicit composition root (the function that wires together application dependencies), pass immutable settings to components and stop startup before operational effects on invalid configuration.
- Design safe diagnostic interfaces and verify process status, resource non-invocation and cleanup.
- Record reproducible configuration decisions without recording secrets, and defend a changed implementation without AI.

This lesson belongs to Python-level single-process startup design. Logging is File 02; correlation and metrics are File 10; idempotency, safe writes, retry and shutdown are Files 04, 05, 09 and 11. Distributed readiness, service discovery, orchestration, IAM, secret-manager integration and live reload architectures are later topics. A successful lab preflight is not proof that a whole production system is available, secure or correct.

## 2. Prerequisites and readiness diagnostic

| Earlier topic | What you need here | Check yourself |
|---|---|---|
| M02–04 | Dictionaries, strings, functions, conditions, missing vs empty | Predict what `d.get('x', 100)` returns when `x` exists with `''`. |
| M06 and M07 | Exceptions, `pathlib`, `argparse`, env variables, standard streams | Explain the difference between a parsing error and a file access error. |
| M08 and M10–11 | Isolated Python environment, dataclasses, annotations | Explain why `limit: int` does not check the incoming value. |
| M09 | Assertions, parametrization, `tmp_path`, monkeypatch, mocks | Write a test proving a collaborator was not invoked. |
| M14 and M16 | TOML, SQLite, explicit dependencies, separation of I/O | Explain which part of a loader should know about the environment. |
| M17.11 | Secrets and redaction | Explain why dumping `os.environ` is unsafe. |
| M18.01 and M18.03 | Configuration contract and 0/1/2 exit convention | Name all sources in File 01 and explain why a caller checks the exit status. |

Read the earlier lesson if you cannot explain its check. Use the first demonstration to refresh dictionary overwriting. Before starting the main lab, hand-write three expected winning values, an invalid winner example and a case where the initializer must not run. Complete the tests without changing expected outputs to match your implementation. The exercises later in this file are designed for independent work; copying the guided solution is only a starting point.

## 3. Establish a precise vocabulary

| Term | Meaning in this lesson |
|---|---|
| Source / layer | A mapping of setting names to supplied values, such as a TOML document or explicit CLI flags. |
| Default | An intentional fallback used only when no higher permitted layer supplies the key. |
| Override | A value supplied by a higher-priority source for the same canonical key. |
| Effective value | The selected raw value after resolution, or the corresponding validated value when explicitly qualified as typed. |
| Precedence | The ordering rule for competing sources. |
| Provenance | A controlled label describing the origin of a selected value; not the original raw text or the identity of its author. |
| Schema / contract | The permitted keys, types, ranges, sources and relationships among settings. |
| Fail-fast | Reject an invalid startup before beginning business work. It does not mean crashing without diagnostics or ignoring cleanup. |
| Dependency | A required capability or resource, such as an installed SQLite module or an input file. |
| Preflight | A bounded check of prerequisites before performing work. It is not a guarantee of future availability. |
| Initialization | Obtaining actual handles or resources and establishing their usable initial state. |
| Readiness | The state in which a defined set of prerequisites and checks has passed. The scope must be stated. |
| Composition root | A small top-level boundary that resolves configuration and wires components together. |

Configuration and code have different lifecycles. A change to the limit may not require a change to code, but it still changes behavior and deserves review. A trusted configuration operator is not necessarily infallible: mistakes, stale environment variables and unexpected defaults are common. Validate inputs even when only authorized operators are expected to provide them.

## 4. Design the precedence policy before coding

### 4.1 One explicit policy

For this exercise, later layers win for each permitted key:

```text
LOWEST PRIORITY                                       HIGHEST PRIORITY
built-in defaults -> explicit TOML -> process environment -> explicit CLI
       100                 200                "300"              "400"
                                                                  |
                                                        select and validate
                                                                  |
                                                             int 400
```

The diagram is an example for `limit`, not a global requirement. The order assumes the local operator is authorized to choose a run-specific override. A hosted service might forbid overriding safety settings using flags. Some systems deliberately make deployment policy the highest priority, or forbid the same key in two sources. Python does not impose this policy on applications; it must be documented, implemented and tested by the application team. A platform's authorization controls do not arise merely from precedence.

File 01 used an optional explicit development `.env` between TOML and the process environment. To focus on the four mandatory sources, this standalone preflight does not directly load dotenv. A `.env` file lying in the working directory has no effect. If you integrate the File 01 adapter later, insert its development-only nonsecret layer between TOML and the actual environment, preserving its no-interpolation, allowlist and production restrictions; do not silently treat dotenv as a stronger source. If an authorized launcher injects values into a process environment instead, the application observes only the resulting environment and cannot recover its original provenance unless the launcher supplies separate trustworthy metadata.

### 4.2 Per-key resolution, not a whole-document replacement

| Source | `mode` | `limit` | `input_path` | `output_path` |
|---|---|---:|---|---|
| Default | development | 100 | input.csv | report.csv |
| File | staging | 200 | absent | absent |
| Environment | absent | `300` | orders.csv | absent |
| CLI | absent | `400` | absent | summary.csv |
| Effective typed result | staging | 400 | orders.csv | summary.csv |
| Winning source | toml | cli | environment | cli |

The CLI did not specify `mode`; staging survives. The table distinguishes absent keys from actual string values. Never fill absent CLI options with built-in defaults at the parser boundary if those defaults will then be treated as supplied overrides.

### 4.3 First demonstration — dictionary merge and explicit presence

Save this as `merge_demo.py` in your disposable practice directory. It demonstrates only merge behavior; it deliberately does not claim to perform validation.

```python
# file: merge_demo.py
def main():
    defaults = {"mode": "development", "limit": 100}
    file_values = {"limit": 200, "mode": "staging"}
    env_values = {"limit": "300"}
    cli_values = {"limit": "400"}
    selected = {**defaults, **file_values, **env_values, **cli_values}
    print(selected)
    missing = {**defaults, **file_values, **env_values, **{}}
    print(missing)
    empty = {**defaults, **file_values, **env_values, **{"limit": ""}}
    print(empty)
    print(type(selected["limit"]).__name__)


if __name__ == "__main__":
    main()
```

Run `python merge_demo.py`. Expected output (predict before executing):

```text
{'mode': 'staging', 'limit': '400'}
{'mode': 'staging', 'limit': '300'}
{'mode': 'staging', 'limit': ''}
str
```

Python creates a new dictionary and processes these unpackings left to right. A later occurrence of a key replaces its earlier value. No source mapping is mutated by this expression. The string `"400"` remains a string: merging does not perform conversion, validation, deep copying or source authorization. The simple flat merge would also permit unsupported keys unless the application checks each source. In a nested configuration, overriding a submapping may replace that entire mapping rather than recursively merging it; define a separate nested-schema policy instead of assuming that dictionary unpacking implements a deep merge.

The main lab uses a loop instead of unpacking because it must update a second mapping of source labels at the same time. This makes it easy to trace each winner. The result is a snapshot, not a live view of the environment.

### 4.4 Missing, empty, invalid and false are not interchangeable

| Raw state | Interpretation for optional `limit` | Result when environment is the highest source |
|---|---|---|
| Key absent | No override | lower selected value, or 100 |
| `""` | Explicit empty text | reject |
| `"0"` | Explicit numeric-looking text | reject: outside 1–1000 |
| `"0007"` | Explicit valid text under this schema | integer 7 |
| `"false"` | Explicit non-integer text | reject |
| `"1000"` | Explicit valid upper boundary | integer 1000 |
| `"1001"` | Explicit out-of-range number | reject |

For another setting, such as a boolean `false` or an optional empty description, the contract could explicitly accept false or empty. Do not use `value or default` to select values unless the contract genuinely defines all false-like values as absence. Environment variables are strings, and `bool('false')` is `True` because the string is nonempty. Use explicit parsing; review File 01’s boolean parsing exercise if needed; it is not repeated in the guided lab.

A typed TOML integer is not the same representation as an environment string. In Python, `bool` is a subclass of `int`; using `type(value) is int` deliberately rejects a TOML boolean for the integer limit. CLI flags are raw strings here and are converted only after choosing the winning layer. That allows the same validation contract to apply to both CLI and environment text. No `assert` is used for runtime boundary validation; optimized Python can omit assertions.

### 4.5 Two different validation policies

**Source integrity:** Every supplied file must be parseable, bounded, and contain only recognized keys. Every recognized environment variable must be text; any unknown key in the application-owned `APP_` namespace is rejected. CLI option names must be permitted. Secret-bearing keys are not permitted in TOML or CLI. A malformed TOML document, an unknown key or a forbidden source is an error even when a higher layer could otherwise override its value.

**Effective schema:** After merging, only winners undergo semantic type, range and cross-field checks. Thus a parseable `limit = true` in TOML can be replaced by `APP_LIMIT=300`, while an invalid highest override `APP_LIMIT=bad` is rejected rather than falling back to the file. This is a deliberate effective-value validation policy, consistent with File 01. It does not certify every lower layer as individually valid. A release pipeline can additionally lint each file independently, or implement strict per-source schema validation if required. Compare these policies in an independent exercise.

Why avoid fallback after a rejected override? A silently ignored limit change could leave a large default in effect, increasing compute consumption. Rejection tells the operator to correct the intended configuration. Recovery for invalid configuration is normally correction and restart, not a loop that keeps retrying the same bad input.

## 5. Configuration design contract for the guided startup lab

The lab is a read-only batch preflight that reuses File 01's schema. Unlike File 03, it does not process CSV rows. It validates configuration, checks for a required local input and SQLite dependency, opens the input for a one-byte availability probe, initializes a disposable in-memory SQLite connection and verifies a small query. It then prints a safe settings report. It neither writes output files nor makes network requests. All data and token values must be synthetic.

| Key | Default | TOML type | Environment / CLI | Effective requirement |
|---|---|---|---|---|
| `mode` | development | string | `APP_MODE` / `--mode` | development, staging, production, exact case |
| `limit` | 100 | integer, not bool | `APP_LIMIT` / `--limit` | 1–1000; text must have 1–4 ASCII digits |
| `input_path` | input.csv | string | `APP_INPUT_PATH` / `--input-path` | input.csv or orders.csv, relative filename |
| `output_path` | report.csv | string | `APP_OUTPUT_PATH` / `--output-path` | report.csv or summary.csv, relative filename |
| `token` | absent | prohibited | `APP_TOKEN` / no CLI | required in production; otherwise optional; if present, 1–256 printable non-whitespace characters |

Other rules:

- `--config` selects a TOML file explicitly; absence means no file layer. An empty argument, unreadable or missing file is rejection. Relative config paths are interpreted against the provided lab root, absolute paths are permitted only when explicitly selected by the trusted operator. Use only private lab files; this is not an API accepting user-supplied filesystem paths.
- TOML input must be a regular file at the final path component, UTF-8, at most 8192 bytes, parseable and flat with known keys. Unknown or nested keys and token entries are rejected. This check does not defend against a hostile directory or concurrent replacement; see Module 17.
- The program ignores environment keys outside `APP_`. This namespace is assumed reserved for the lab, so an unrelated application using the same prefix may cause rejection. Production would use an application-specific prefix. Environment text is case-sensitive in this contract; Windows environment mappings may normalize key case at the OS/Python boundary.
- CLI abbreviation is disabled. Ordinary repeated scalar options select the last occurrence; this is a documented choice for this lab. `--help` or `-h` alone shows help without startup. Combining help with any other argument is rejected. Flags accept raw text; values supplied via `--limit=` are explicit empty text. No secret option exists.
- Input and output allowlists are disjoint; both names are validated before checking dependencies. `output_path` is a future job setting, not opened or verified writable in this read-only preflight. A later file-write lesson owns the actual write contract.
- The token format check does not authenticate a token, verify provider permissions or send it anywhere. Production mode is simulated locally. Environment injection is a transport mechanism; a real deployment needs protected provisioning, scope, rotation and revocation. Never pass genuine tokens via CLI, examples, shell history or logs.

### 5.1 Postconditions and failure contract

| Outcome | Status | stdout | stderr |
|---|---:|---|---|
| Successful startup | 0 | one JSON object, `status: startup_ok`, safe settings and source labels | empty |
| Help only | 0 | help text (not a startup report) | empty |
| Argument / configuration rejection | 2 | empty | one JSON diagnostic with fixed `code` and `message` |
| Required resource / initialization / unexpected failure | 1 | empty before publication | safe JSON diagnostic if possible |
| stdout publication failure | 1 requested | possibly partial output | best-effort safe diagnostic |

These are application-specific statuses inherited from File 03, not universal OS semantics. A caller must check status and expected output schema, not simply search for a string. The program suppresses raw diagnostic values. A broken stream or interpreter finalization can affect the actual observed status; the successful or rejected cases in this lesson assume ordinary writable streams. The program catches ordinary unexpected exceptions at the application boundary, not `BaseException` (which would also catch interrupts). Protected production diagnostics and shutdown handling are later lessons.

### 5.2 Required invariants

1. When resolve rejects configuration, dependency checking and initialization are never called. Limited reads of an explicitly requested config file are allowed: 'no resources touched' means no business-resource or initialization effects, not zero filesystem syscalls.
2. Dependency rejection prevents initialization.
3. The initializer receives only resolved typed settings and the dependency it needs; it never consults global environment state.
4. The source label for each effective field is determined by the same operation that overwrites its value.
5. A config secret is never part of the public report or intentionally included in exceptions. `repr=False` reduces one exposure path; it is not encryption or comprehensive redaction.
6. Only after the real initialization succeeds may the preflight publish a success report. Open resources are closed, and the input file is unchanged. The lab creates no report file and cannot establish the availability of future real business writes.

## 6. Validated startup architecture

### 6.1 Separate the phases

```text
process entry (argv + environment snapshot + private root)
   |
   +-- parse CLI / help only -----------------------> help and exit 0
   |
   v
load bounded operator config + canonicalize keys
   |
   v
merge raw layers + provenance -> convert -> check relationships
   |                                 |
   |                         invalid -> safe diagnostic, exit 2
   v
Settings + source labels (stable snapshot)
   |
   v
check local required input and import dependency
   |                         |
   |                   missing -> safe diagnostic, exit 1
   v
open input briefly; initialize SQLite in memory; close resources
   |                         |
   |                  failure -> safe diagnostic, exit 1
   v
publish safe startup result -> exit 0
```

The arrows show the successful phase ordering. There are two distinct categories of validation: pure-ish configuration validation (the resolver reads config but never accesses the business input) and operational dependency validation. A required dependency may be an installed package, filesystem permission, compatible model artifact, database endpoint, or credential with correct scope. The appropriate check depends on the actual application contract. For this lab, dependency checks are intentionally local and bounded. They test whether a regular input entry exists and SQLite can be imported. The subsequent open and query provide stronger evidence than existence or import alone. Neither establishes CSV integrity, future service health, write readiness or credential authorization.

### 6.2 Why the order matters

Suppose a model server allocates GPU memory before validating its model identifier or required memory budget. An invalid environment override may cause an unnecessary large allocation, a misleading resource failure or a slow restart loop. Resolve the settings first, then check cheap prerequisites, then acquire expensive resources. For dependencies that cannot be checked without initialization, scope the check to a controlled attempt with cleanup and appropriate timeout; do not promise that every check is side-effect-free. Retries and deadlines are covered later. In this lab, `import_module` can execute the installed module's initialization code; it is deliberately deferred until configuration succeeds and assumes trusted Python packages and import paths.

Do not conflate 'dependency looks present' with 'resource initialized'. A path can disappear between `lstat()` and `open()`, a database can become unavailable after a health check, or a GPU can run out of memory after an availability check. Treat actual acquisition as fallible and release any resources acquired before a later failure. The lab closes the file before opening SQLite, and uses `contextlib.closing` on the connection because SQLite's connection context manager primarily manages transaction behavior rather than automatically closing the connection. When a later application has several overlapping resources, explicit nested context managers or `ExitStack` can organize cleanup (review M12/M14). No distributed transaction or crash durability is claimed here.

### 6.3 Where settings should live

Avoid `SETTINGS = load_settings(os.environ)` at module scope. Importing the module in pytest, an interactive session or another tool could read a real environment or open a file before the application has established its boundary. Resolve once in `main()` through `startup()`; pass `Settings` or selected values explicitly. `@dataclass(frozen=True)` blocks ordinary field reassignment but is not deep immutability or a security boundary. The fields here are strings, integers, `Path`, and optional text; the provenance is a tuple of pairs of strings instead of a mutable dictionary. The raw mappings are not retained. Python annotations do not enforce runtime values; the resolver does. Direct construction of `Settings` is reserved for trusted code that already satisfies the contract; dataclass construction alone does not validate it. The object contains a secret in memory, so do not serialize it with `asdict`, dump it to a debugger or publish arbitrary object representations.

The chosen reload policy is restart-only. A changed file or environment is not automatically applied to a running job. A real hot-reload design would need to validate a complete candidate snapshot, atomically publish it to cooperating consumers, handle resources and retain rollback semantics; this is outside this lesson. If externalized configuration is intended to be a stable release artifact, store its schema revision, nonsecret configuration digest (only for approved nonsecret data) and version identity, and record secret references or rotation versions through approved mechanisms, not secret values or hashes of secret contents.

## 7. Guided implementation — startup preflight CLI

### 7.1 Setup and safety

Use a new private scratch directory, never the curriculum repository or a directory with personal files. You need Python 3.13, the standard library including SQLite, and pytest for verification. The application itself has no third-party dependency. `tomllib` entered the standard library in Python 3.11, so earlier interpreters need a different supported implementation. Verify the interpreter and SQLite version with `python --version` and `python -c "import sqlite3; print(sqlite3.sqlite_version)"`. The lesson is written for CPython 3.13; not all Python builds provide SQLite. Record the version of pytest and use your approved dependency lock or a reviewed installation in a venv as established in Module 08. Do not install unreviewed packages in the global interpreter. No external service is needed.

Create a new directory named `startup-lab` under a location you control, enter it, and create a virtual environment with `python -m venv .venv`. On POSIX shells activate with `source .venv/bin/activate`; in PowerShell use `.venv\Scripts\Activate.ps1` if execution policy permits, or invoke the interpreter directly rather than changing policy. Use a reviewed pytest dependency; for the baseline lab the version is 9.0.2. In an approved network-enabled environment, `python -m pip install pytest==9.0.2` installs that direct dependency; a version pin alone does not lock transitive dependencies or attest to safety. Use the course-approved lock for reproducible environments. Confirm with `python -m pytest --version`.

Learner-created scratch files (not new curriculum entries):

```text
startup-lab/
    merge_demo.py
    startup.py
    config.toml
    input.csv
    tests/
        test_startup.py
```

Save `config.toml`:

```toml
mode = "staging"
limit = 200
```

Save `input.csv` as UTF-8:

```csv
quantity
7
```

The data content is not validated in this preflight. Use only a regular file, no symlink, junction, special device, confidential record or other user's file. Do not use an externally controlled config path. Do not manipulate live environment settings. Test invocations later use a controlled subprocess environment; record only synthetic configuration values.

### 7.2 Complete implementation: `startup.py`

Read the schema first. Predict what `--limit 400` should produce when the TOML says 200 and environment says 300. Then trace how the parser supplies only explicit options. The program is standalone and deliberately implements the resolution boundary from File 01 in a refactored form; it does not import or modify earlier curriculum files.

```python
# file: startup.py
from collections.abc import Callable, Mapping, Sequence
from contextlib import closing
from dataclasses import dataclass, field
from pathlib import Path
from types import ModuleType
from typing import TextIO
import argparse
import importlib
import json
import os
import re
import stat
import sys
import tomllib


DEFAULTS = {
    "mode": "development",
    "limit": 100,
    "input_path": "input.csv",
    "output_path": "report.csv",
}
ENV_KEYS = {
    "APP_MODE": "mode",
    "APP_LIMIT": "limit",
    "APP_INPUT_PATH": "input_path",
    "APP_OUTPUT_PATH": "output_path",
    "APP_TOKEN": "token",
}
MAX_CONFIG_BYTES = 8192
MODES = ("development", "staging", "production")
INPUT_NAMES = ("input.csv", "orders.csv")
OUTPUT_NAMES = ("report.csv", "summary.csv")

# Status and message are controlled by the application, never raw input.
DIAGNOSTICS = {
    "ARGUMENT_INVALID": (2, "Check supported options with --help."),
    "CONFIG_FILE_INVALID": (2, "Check the selected TOML file, encoding and size."),
    "CONFIG_KEY_INVALID": (2, "Check supported configuration keys and sources."),
    "CONFIG_MODE_INVALID": (2, "Choose development, staging or production."),
    "CONFIG_LIMIT_INVALID": (2, "Set limit to an integer from 1 to 1000."),
    "CONFIG_PATH_INVALID": (2, "Choose an allowed input or output filename."),
    "CONFIG_TOKEN_INVALID": (2, "Check the protected APP_TOKEN setting."),
    "INPUT_UNAVAILABLE": (1, "Check the required local input file."),
    "SQLITE_UNAVAILABLE": (1, "Check the Python SQLite dependency."),
    "INITIALIZATION_FAILED": (1, "Local resource initialization failed."),
    "INTERNAL_ERROR": (1, "Unexpected startup failure; contact the maintainer."),
    "OUTPUT_FAILED": (1, "Result publication failed; discard incomplete output."),
}


class StartupError(Exception):
    def __init__(self, code: str):
        self.code = code
        super().__init__(code)


class ConfigError(StartupError):
    pass


class DependencyError(StartupError):
    pass


class InitializationError(StartupError):
    pass


@dataclass(frozen=True)
class Settings:
    mode: str
    limit: int
    input_path: Path
    output_path: Path
    token: str | None = field(default=None, repr=False)


@dataclass(frozen=True)
class Resolved:
    settings: Settings
    sources: tuple[tuple[str, str], ...]


def read_config(path: Path) -> dict[str, object]:
    # Only use operator-selected files in a private, stable lab directory.
    try:
        if not stat.S_ISREG(path.lstat().st_mode):
            raise ConfigError("CONFIG_FILE_INVALID")
        with path.open("rb") as stream:
            raw = stream.read(MAX_CONFIG_BYTES + 1)
        if len(raw) > MAX_CONFIG_BYTES:
            raise ConfigError("CONFIG_FILE_INVALID")
        values = tomllib.loads(raw.decode("utf-8"))
    except (OSError, ValueError, RecursionError):
        raise ConfigError("CONFIG_FILE_INVALID") from None
    if values.keys() - DEFAULTS.keys():
        raise ConfigError("CONFIG_KEY_INVALID")
    return values


def parse_limit(value: object, source: str) -> int:
    if source in ("environment", "cli"):
        if not isinstance(value, str) or re.fullmatch(r"[0-9]{1,4}", value) is None:
            raise ConfigError("CONFIG_LIMIT_INVALID")
        value = int(value)
    if type(value) is not int or not 1 <= value <= 1000:
        raise ConfigError("CONFIG_LIMIT_INVALID")
    return value


def choose(value: object, choices: tuple[str, ...], code: str) -> str:
    if not isinstance(value, str) or value not in choices:
        raise ConfigError(code)
    return value


def resolve(
    environ: Mapping[str, str],
    *,
    config_path: Path | None = None,
    cli: Mapping[str, str] | None = None,
) -> Resolved:
    values: dict[str, object] = dict(DEFAULTS)
    sources = {key: "default" for key in values}
    sources["token"] = "absent"

    def apply(layer: Mapping[str, object], source: str) -> None:
        for key, value in layer.items():
            values[key] = value
            sources[key] = source

    if config_path is not None:
        apply(read_config(config_path), "toml")

    env_layer: dict[str, str] = {}
    for key, value in environ.items():
        if not key.startswith("APP_"):
            continue
        if key not in ENV_KEYS or not isinstance(value, str):
            raise ConfigError("CONFIG_KEY_INVALID")
        env_layer[ENV_KEYS[key]] = value
    apply(env_layer, "environment")

    if cli is not None:
        if any(key not in DEFAULTS or not isinstance(value, str)
               for key, value in cli.items()):
            raise ConfigError("CONFIG_KEY_INVALID")
        apply(cli, "cli")

    # Validate winners, not every overridden lower-priority value.
    mode = choose(values["mode"], MODES, "CONFIG_MODE_INVALID")
    limit = parse_limit(values["limit"], sources["limit"])
    input_name = choose(values["input_path"], INPUT_NAMES, "CONFIG_PATH_INVALID")
    output_name = choose(values["output_path"], OUTPUT_NAMES, "CONFIG_PATH_INVALID")
    token = values.get("token")
    if token is None:
        if mode == "production":
            raise ConfigError("CONFIG_TOKEN_INVALID")
    elif (not isinstance(token, str) or not 1 <= len(token) <= 256
          or any(ch.isspace() or not ch.isprintable() for ch in token)):
        raise ConfigError("CONFIG_TOKEN_INVALID")

    settings = Settings(mode, limit, Path(input_name), Path(output_name), token)
    return Resolved(settings, tuple(sorted(sources.items())))


def safe_summary(resolved: Resolved) -> dict[str, object]:
    s = resolved.settings
    return {
        "mode": s.mode,
        "limit": s.limit,
        "input_path": str(s.input_path),
        "output_path": str(s.output_path),
        "sources": dict(resolved.sources),  # labels only, including token source
    }


class SafeParser(argparse.ArgumentParser):
    def error(self, message: str) -> None:
        # argparse's ordinary diagnostic can include raw argument text.
        raise ConfigError("ARGUMENT_INVALID")


def build_parser() -> SafeParser:
    parser = SafeParser(prog="startup.py", add_help=False,
                        allow_abbrev=False, argument_default=argparse.SUPPRESS)
    parser.add_argument("-h", "--help", action="store_true", help="show help only")
    parser.add_argument("--config", help="explicit local TOML file")
    parser.add_argument("--mode")
    parser.add_argument("--limit")
    parser.add_argument("--input-path")
    parser.add_argument("--output-path")
    return parser


def check_dependencies(settings: Settings, root: Path) -> ModuleType:
    # A preflight check is not a guarantee that later I/O will succeed.
    try:
        if not stat.S_ISREG((root / settings.input_path).lstat().st_mode):
            raise DependencyError("INPUT_UNAVAILABLE")
    except OSError:
        raise DependencyError("INPUT_UNAVAILABLE") from None
    try:
        return importlib.import_module("sqlite3")
    except ImportError:
        raise DependencyError("SQLITE_UNAVAILABLE") from None


def initialize(settings: Settings, root: Path, sqlite: ModuleType) -> None:
    # Real, disposable resource initialization; no output file or real service.
    try:
        with (root / settings.input_path).open("rb") as stream:
            stream.read(1)  # availability probe only, not CSV validation
        with closing(sqlite.connect(":memory:")) as conn:
            observed = conn.execute("SELECT ?", (settings.limit,)).fetchone()
            if observed != (settings.limit,):
                raise InitializationError("INITIALIZATION_FAILED")
    except (OSError, sqlite.Error):
        raise InitializationError("INITIALIZATION_FAILED") from None


def startup(
    environ: Mapping[str, str],
    *,
    root: Path,
    config_path: Path | None = None,
    cli: Mapping[str, str] | None = None,
    check: Callable[[Settings, Path], ModuleType] = check_dependencies,
    init: Callable[[Settings, Path, ModuleType], None] = initialize,
) -> Resolved:
    resolved = resolve(environ, config_path=config_path, cli=cli)
    dependency = check(resolved.settings, root)
    init(resolved.settings, root, dependency)
    return resolved


def report_error(code: str, stderr: TextIO) -> int:
    status, message = DIAGNOSTICS[code]
    try:
        print(json.dumps({"code": code, "message": message}), file=stderr, flush=True)
    except (OSError, ValueError):
        pass
    return status


def run(argv: Sequence[str], environ: Mapping[str, str], root: Path,
        stdout: TextIO, stderr: TextIO) -> int:
    try:
        parser = build_parser()
        opts = vars(parser.parse_args(list(argv)))
        if "help" in opts:
            if tuple(argv) not in (("--help",), ("-h",)):
                raise ConfigError("ARGUMENT_INVALID")
            result = parser.format_help().rstrip()
        else:
            path_text = opts.pop("config", None)
            if path_text == "":
                raise ConfigError("CONFIG_FILE_INVALID")
            path = Path(path_text) if path_text is not None else None
            if path is not None and not path.is_absolute():
                path = root / path
            resolved = startup(environ, root=root, config_path=path, cli=opts)
            result = json.dumps({"status": "startup_ok", **safe_summary(resolved)})
    except StartupError as exc:
        return report_error(exc.code, stderr)
    except Exception:
        # Only at the process boundary: do not expose arbitrary exception text.
        return report_error("INTERNAL_ERROR", stderr)
    try:
        print(result, file=stdout, flush=True)
    except (OSError, ValueError):
        return report_error("OUTPUT_FAILED", stderr)
    return 0


def main() -> int:
    return run(sys.argv[1:], dict(os.environ), Path.cwd(), sys.stdout, sys.stderr)


if __name__ == "__main__":
    raise SystemExit(main())
```

### 7.3 Walkthrough: from CLI tokens to resources

**Argument parsing.** `build_parser()` defines the options. `argument_default=argparse.SUPPRESS` means omitted optional arguments do not automatically appear as attributes on the parsed namespace (for these options, which do not specify their own defaults). `vars()` exposes its mapping, and `pop('config', None)` removes a selector that is not a business setting. `--help` is handled explicitly; ordinary parser error reporting is replaced with a controlled exception because a default error may include the original invalid argument. A selected path is not repeated in the public error. Raw tokens remain text so `--limit` conversion belongs to the common resolver. A missing required argument value is a syntactic invocation error, not a missing environment value.

**Loading and resolution.** `read_config()` checks the final path's file type and reads at most 8193 bytes to distinguish an 8192-byte file from an oversized one. UTF-8 decode and TOML parsing produce a dictionary. A `ValueError` from decode or parsing (including invalid numeric conversion) is classified as config rejection; a parser `RecursionError` is handled similarly. The allowlist restricts the top-level schema. The size check is a resource control, not proof of safety against malicious parser inputs or races. The default mapping is copied for each call. `apply()` updates both the values and source maps; `env_layer` translates environment names into canonical names; explicit CLI flags already have canonical names (`--input-path` maps to `input_path` in argparse). No whole environment dump is stored.

**Validation.** `choose()` implements exact allowlists. `parse_limit()` applies the source-specific representation rule, including rejection of booleans for TOML, then enforces the numeric range. `token` is checked after selecting the mode; changing `mode` to production via CLI can make an otherwise optional setting required. The source of the token is always either `absent` or `environment`. The frozen settings are constructed only after all checks pass. The sorted tuple gives deterministic label order; `safe_summary()` creates a new dictionary of known nonsecret fields rather than converting every field in the settings object.

**Dependency checks.** `check_dependencies()` checks for a regular local input entry and then imports SQLite. It does not create the output path. This does not prove read permissions or future file availability. `initialize()` actually opens the input, reads one byte, closes it, and then uses an in-memory SQLite connection. The parameterized SQL query returns the selected limit as a one-row tuple. This confirms that the local SQLite interface can open a connection and execute this small query; it does not check a real database schema or write permission. `closing()` invokes `close()` even when an exception occurs in the query block. Initialization is not a full batch operation.

**Composition and error boundary.** `startup()` orchestrates `resolve → check → init`. Its injected callables permit tests to verify the ordering without replacing the resolution logic. A failure from any phase prevents subsequent phases. `run()` is the process-facing boundary that translates controlled exception codes to fixed diagnostics; unexpected ordinary exceptions return a generic internal error. The main guard passes the integer status to `SystemExit` so the parent process can observe it. No library helper terminates the process. `dict(os.environ)` is a startup snapshot; changes later are not reread. The simple `main()` assumes the OS can supply its current working directory and process environment; errors before `run()` are outside the application-controlled reporting boundary.

### 7.4 Trace concrete scenarios before execution

For `--config config.toml --limit 400` with `APP_LIMIT=300`, the `limit` trace is:

| Phase | Raw value | Source | Type |
|---|---|---|---|
| Default copied | 100 | default | int |
| TOML applied | 200 | toml | int |
| Environment applied | `"300"` | environment | str |
| CLI applied | `"400"` | cli | str |
| Converted and range checked | 400 | cli | int |
| Passed to dependency check and initializer | 400 | cli | int |

`mode` remains staging. If you replace `--limit 400` with `--limit=` the final raw value is empty and the resolver raises `CONFIG_LIMIT_INVALID`; neither dependency check nor initialization runs. If instead you set `--mode production` without `APP_TOKEN`, the limit can be valid but the cross-field contract fails. If all settings are valid but the required input is missing, the dependency phase rejects with status 1. When help is requested alone, not even the resolution phase is needed. These are distinct causal paths and should receive distinct tests.

### 7.5 Run the program using a controlled environment

From the lab root, run `python startup.py --help`. If your shell already has `APP_` variables set, avoid running the default example directly; the inherited values could conflict. Use a disposable local shell or the supplied subprocess tests, which supply a minimal environment. The following commands are for a fresh lab with no unrelated `APP_` variables and no real tokens. `env` assignments below are POSIX examples; they affect the child process, not the parent shell. On PowerShell, use a disposable shell and set only the synthetic variables you need, or prefer the platform-neutral tests. Do not delete existing environment settings belonging to another application.

```bash
python startup.py
python startup.py --config config.toml
APP_LIMIT=300 python startup.py --config config.toml
APP_LIMIT=300 python startup.py --config config.toml --limit 400
APP_LIMIT=300 python startup.py --config config.toml --limit=
python startup.py --mode production
```

Expected results (JSON keys may be visually reformatted by a terminal, but values and status must match):

| Invocation | Expected status | Expected selected limit / outcome |
|---|---:|---|
| no options | 0 | 100, default |
| config only | 0 | 200, toml |
| config + environment | 0 | 300, environment |
| all four layers | 0 | 400, cli |
| explicit empty CLI | 2 | `CONFIG_LIMIT_INVALID` |
| production without token | 2 | `CONFIG_TOKEN_INVALID` |

Example expected success report for all four layers:

```json
{"status":"startup_ok","mode":"staging","limit":400,"input_path":"input.csv","output_path":"report.csv","sources":{"input_path":"default","limit":"cli","mode":"toml","output_path":"default","token":"absent"}}
```

Example expected error on stderr:

```json
{"code":"CONFIG_LIMIT_INVALID","message":"Set limit to an integer from 1 to 1000."}
```

After a command, inspect its actual status immediately (`echo $?` in POSIX shells, `$LASTEXITCODE` for external programs in PowerShell). Do not use a shell pipeline that masks failure. Check that no `report.csv` or `summary.csv` was created. In a disposable child environment only, exercise the simulated production case with a visibly fake token via the automated tests rather than typing credentials on a command line. Do not record a full environment snapshot. The reported token source is a label, not its value.

## 8. Verification — requirements before tests

### 8.1 Independent expected results and test levels

The following evidence plan is derived from the documented contract, not by reimplementing the merge algorithm in the tests. Hand-compute the precedence table first.

| Requirement ID | Evidence | What failure it detects |
|---|---|---|
| P12-01 | Table of defaults, file, env and CLI winners | Reversed precedence or parser defaults overriding lower layers |
| P12-02 | Empty/missing/invalid winners and bounds | Silent fallback, incorrect numeric representation or range |
| P12-03 | Invalid file, unknown keys and forbidden sources even with overrides | Unsafe source structure or source-policy bypass |
| P12-04 | Mode/credential cross-field and filename allowlists | Invalid effective combinations and paths |
| P12-05 | Frozen settings, independent field provenance and mapping mutation | Hidden mutable settings or incorrect origin |
| P12-06 | Spy on dependency and init functions | Operational work starts despite rejection |
| P12-07 | Real local input + SQLite, missing module simulation, connection close | Wiring, dependency rejection and resource lifecycle defects |
| P12-08 | Real CLI subprocess results and diagnostics | Status propagation, absent option behavior, unsafe raw output |
| P12-09 | Synthetic sentinels, optimized execution, no new data artifacts | Leak in tested public surfaces or validation dependent on assertions |
| P12-10 | Negative control: deliberately reverse precedence in a disposable implementation copy | Test suite cannot distinguish incorrect behavior |

Unit tests inject mappings and small temporary files; these are controlled boundary tests, not proofs of all filesystem security. The spy tests verify non-invocation and ordering only. The real local integration check uses SQLite and a real file to catch wiring errors a mock alone could miss. Subprocess tests invoke the script using `sys.executable`, a controlled `cwd`, an explicit child environment, bounded timeout and captured output. They inspect process status and parse JSON rather than only checking that a function returned a number. No third-party network or live credential is used. The tests expect the selected local configuration contract; more extensive CI matrices and CLI architecture belong to Module 20.

### 8.2 Complete test suite: `tests/test_startup.py`

Save the following code, run from the lab root using `python -m pytest`, and examine which cases were collected. Do not modify the assertions to obtain green results. All test data is synthetic.

```python
# file: tests/test_startup.py
from dataclasses import FrozenInstanceError
from io import StringIO
from pathlib import Path
from unittest.mock import Mock
import json
import os
import sqlite3
import subprocess
import sys

import pytest
import startup as app


@pytest.fixture
def lab(tmp_path):
    (tmp_path / "input.csv").write_text("quantity\n7\n", encoding="utf-8")
    return tmp_path


@pytest.fixture
def config(lab):
    path = lab / "config.toml"
    path.write_text('limit = 200\nmode = "staging"\n', encoding="utf-8")
    return path


@pytest.mark.parametrize("use_file,env,cli,want,source", [
    (False, {}, {}, 100, "default"),
    (True, {}, {}, 200, "toml"),
    (False, {"APP_LIMIT": "300"}, {}, 300, "environment"),
    (True, {"APP_LIMIT": "300"}, {}, 300, "environment"),
    (False, {}, {"limit": "400"}, 400, "cli"),
    (True, {}, {"limit": "400"}, 400, "cli"),
    (True, {"APP_LIMIT": "300"}, {"limit": "400"}, 400, "cli"),
    (False, {"APP_LIMIT": "bad"}, {"limit": "400"}, 400, "cli"),
])
def test_precedence(config, use_file, env, cli, want, source):
    result = app.resolve(env, config_path=config if use_file else None, cli=cli)
    assert result.settings.limit == want
    assert dict(result.sources)["limit"] == source
    assert result.settings.mode == ("staging" if use_file else "development")


@pytest.mark.parametrize("text", ["", "0", "1001", "-1", "+1", " 1", "1 ",
                                  "1.5", "true", "１２", "00001"])
@pytest.mark.parametrize("layer", ["environment", "cli"])
def test_invalid_winner(config, text, layer):
    env = {"APP_LIMIT": text} if layer == "environment" else {"APP_LIMIT": "300"}
    cli = {"limit": text} if layer == "cli" else {}
    with pytest.raises(app.ConfigError) as exc:
        app.resolve(env, config_path=config, cli=cli)
    assert exc.value.code == "CONFIG_LIMIT_INVALID"


@pytest.mark.parametrize("text,want", [("1", 1), ("1000", 1000), ("0007", 7)])
def test_limit_bounds(text, want):
    assert app.resolve({"APP_LIMIT": text}).settings.limit == want


@pytest.mark.parametrize("toml", ['limit = true', 'limit = "200"', 'limit = 1.5',
                                  'limit = 0', 'limit = 1001'])
def test_toml_type_range(config, toml):
    config.write_text(toml, encoding="utf-8")
    with pytest.raises(app.ConfigError) as exc:
        app.resolve({}, config_path=config)
    assert exc.value.code == "CONFIG_LIMIT_INVALID"


def test_wrong_type_lower_value_can_be_overridden(config):
    config.write_text('limit = true', encoding="utf-8")
    assert app.resolve({"APP_LIMIT": "17"}, config_path=config).settings.limit == 17


@pytest.mark.parametrize("raw,code", [
    (b'limit = [', "CONFIG_FILE_INVALID"),
    (b'\xff', "CONFIG_FILE_INVALID"),
    (b'limit = 1\nlimit = 2\n', "CONFIG_FILE_INVALID"),
    (b'limti = 1\n', "CONFIG_KEY_INVALID"),
    (b'token = "SYNTHETIC_FILE_TOKEN"\n', "CONFIG_KEY_INVALID"),
    (b'[extra]\nlimit = 1\n', "CONFIG_KEY_INVALID"),
    (b'#' * 8193, "CONFIG_FILE_INVALID"),
])
def test_bad_source_rejected_even_when_cli_wins(config, raw, code):
    config.write_bytes(raw)
    with pytest.raises(app.ConfigError) as exc:
        app.resolve({}, config_path=config, cli={"limit": "400"})
    assert exc.value.code == code
    assert "SYNTHETIC_FILE_TOKEN" not in str(exc.value)


def test_exact_size(config):
    config.write_bytes(b'#' * 8192)
    assert app.resolve({}, config_path=config).settings.limit == 100


@pytest.mark.parametrize("name", ["missing.toml", "."])
def test_explicit_file_missing_or_directory(lab, name):
    with pytest.raises(app.ConfigError) as exc:
        app.resolve({}, config_path=lab / name)
    assert exc.value.code == "CONFIG_FILE_INVALID"


@pytest.mark.parametrize("env,cli", [
    ({"APP_LIMTI": "1"}, {"limit": "2"}),
    ({}, {"limti": "1"}),
    ({}, {"token": "SYNTHETIC_CLI_TOKEN"}),
    ({"APP_LIMIT": 7}, {"limit": "2"}),
])
def test_unrecognized_or_wrong_source_keys(env, cli):
    with pytest.raises(app.ConfigError) as exc:
        app.resolve(env, cli=cli)
    assert exc.value.code == "CONFIG_KEY_INVALID"


@pytest.mark.parametrize("cli,code", [
    ({"mode": "PRODUCTION"}, "CONFIG_MODE_INVALID"),
    ({"mode": ""}, "CONFIG_MODE_INVALID"),
    ({"input_path": "../input.csv"}, "CONFIG_PATH_INVALID"),
    ({"output_path": "/report.csv"}, "CONFIG_PATH_INVALID"),
    ({"output_path": "input.csv"}, "CONFIG_PATH_INVALID"),
    ({"input_path": ""}, "CONFIG_PATH_INVALID"),
])
def test_invalid_mode_or_path(cli, code):
    with pytest.raises(app.ConfigError) as exc:
        app.resolve({}, cli=cli)
    assert exc.value.code == code


def test_independent_fields_and_immutable_snapshot(config):
    env = {"APP_LIMIT": "300", "APP_INPUT_PATH": "orders.csv", "UNRELATED": "x"}
    cli = {"output_path": "summary.csv"}
    result = app.resolve(env, config_path=config, cli=cli)
    env["APP_LIMIT"] = "999"
    cli["output_path"] = "report.csv"
    assert result.settings.limit == 300
    assert result.settings.input_path == Path("orders.csv")
    assert result.settings.output_path == Path("summary.csv")
    assert dict(result.sources) == {"mode": "toml", "limit": "environment",
        "input_path": "environment", "output_path": "cli", "token": "absent"}
    with pytest.raises(FrozenInstanceError):
        result.settings.limit = 99


@pytest.mark.parametrize("token", [None, "", " ", "fake token", "fake\nkey", "x" * 257])
def test_production_requires_valid_token(token):
    env = {} if token is None else {"APP_TOKEN": token}
    with pytest.raises(app.ConfigError) as exc:
        app.resolve(env, cli={"mode": "production"})
    assert exc.value.code == "CONFIG_TOKEN_INVALID"


def test_token_not_rendered():
    sentinel = "SYNTHETIC_ENV_TOKEN_746"
    result = app.resolve({"APP_TOKEN": sentinel}, cli={"mode": "production"})
    assert result.settings.token == sentinel
    assert sentinel not in repr(result)
    assert sentinel not in json.dumps(app.safe_summary(result))
    assert dict(result.sources)["token"] == "environment"


def test_dev_explicit_empty_token_not_absence():
    with pytest.raises(app.ConfigError) as exc:
        app.resolve({"APP_TOKEN": ""})
    assert exc.value.code == "CONFIG_TOKEN_INVALID"


@pytest.mark.parametrize("env,cli", [
    ({"APP_LIMIT": "0"}, {}), ({}, {"mode": "production"}),
    ({}, {"input_path": "../input.csv"}), ({"APP_TYPO": "x"}, {}),
])
def test_invalid_startup_has_no_dependency_or_init_calls(lab, env, cli):
    check, init = Mock(), Mock()
    with pytest.raises(app.ConfigError):
        app.startup(env, root=lab, cli=cli, check=check, init=init)
    check.assert_not_called()
    init.assert_not_called()
    assert sorted(p.name for p in lab.iterdir()) == ["input.csv"]


def test_dependency_failure_blocks_initialization(lab):
    check = Mock(side_effect=app.DependencyError("SQLITE_UNAVAILABLE"))
    init = Mock()
    with pytest.raises(app.DependencyError) as exc:
        app.startup({}, root=lab, check=check, init=init)
    assert exc.value.code == "SQLITE_UNAVAILABLE"
    check.assert_called_once()
    init.assert_not_called()


def test_phase_order_and_typed_settings(lab):
    events = []
    def check(settings, root):
        assert settings.limit == 25 and root == lab
        events.append("check")
        return sqlite3
    def init(settings, root, dependency):
        assert settings.limit == 25 and root == lab and dependency is sqlite3
        events.append("init")
    result = app.startup({}, root=lab, cli={"limit": "25"}, check=check, init=init)
    assert events == ["check", "init"]
    assert result.settings.limit == 25


def test_real_dependency_and_initialization(lab):
    before = (lab / "input.csv").read_bytes()
    result = app.startup({}, root=lab)
    assert result.settings.limit == 100
    assert (lab / "input.csv").read_bytes() == before
    assert sorted(p.name for p in lab.iterdir()) == ["input.csv"]


def test_missing_sqlite(lab, monkeypatch):
    def unavailable(name):
        assert name == "sqlite3"
        raise ImportError("SYNTHETIC_INTERNAL_DETAIL")
    monkeypatch.setattr(app.importlib, "import_module", unavailable)
    with pytest.raises(app.DependencyError) as exc:
        app.check_dependencies(app.resolve({}).settings, lab)
    assert exc.value.code == "SQLITE_UNAVAILABLE"
    assert "SYNTHETIC_INTERNAL_DETAIL" not in str(exc.value)


def test_connection_is_closed(lab, monkeypatch):
    conn = sqlite3.connect(":memory:")
    monkeypatch.setattr(sqlite3, "connect", lambda name: conn)
    try:
        app.initialize(app.resolve({}).settings, lab, sqlite3)
        with pytest.raises(sqlite3.ProgrammingError):
            conn.execute("SELECT 1")
    finally:
        conn.close()


def test_initialization_error_after_preflight(lab):
    settings = app.resolve({}).settings
    dependency = app.check_dependencies(settings, lab)
    (lab / "input.csv").unlink()
    with pytest.raises(app.InitializationError) as exc:
        app.initialize(settings, lab, dependency)
    assert exc.value.code == "INITIALIZATION_FAILED"


def child(root, args=(), env=None, optimized=False):
    # Avoid inherited APP_* values and unrelated credentials. Windows may need SystemRoot.
    clean_env = {k: os.environ[k] for k in ("SYSTEMROOT", "WINDIR") if k in os.environ}
    clean_env.update(env or {})
    return subprocess.run([sys.executable, *(["-O"] if optimized else []),
        str(Path(app.__file__).resolve()), *args], cwd=root, env=clean_env,
        capture_output=True, text=True, timeout=10, check=False)


def test_subprocess_no_cli_default_override(lab, config):
    p = child(lab, ["--config", "config.toml"], {"APP_LIMIT": "300"})
    assert p.returncode == 0 and p.stderr == ""
    report = json.loads(p.stdout)
    assert report["limit"] == 300 and report["sources"]["limit"] == "environment"
    assert report["mode"] == "staging"


def test_subprocess_cli_winner_and_secret(lab, config):
    secret = "SYNTHETIC_TOKEN_123"
    p = child(lab, ["--config", "config.toml", "--limit", "400", "--mode", "production"],
              {"APP_LIMIT": "300", "APP_TOKEN": secret})
    assert p.returncode == 0 and p.stderr == ""
    report = json.loads(p.stdout)
    assert report["status"] == "startup_ok" and report["limit"] == 400
    assert report["sources"]["limit"] == "cli"
    assert secret not in p.stdout + p.stderr
    assert sorted(f.name for f in lab.iterdir()) == ["config.toml", "input.csv"]


@pytest.mark.parametrize("args,env,code,status", [
    (["--limit", ""], {}, "CONFIG_LIMIT_INVALID", 2),
    (["--mode", "production"], {}, "CONFIG_TOKEN_INVALID", 2),
    (["--lim", "10"], {}, "ARGUMENT_INVALID", 2),
    (["--token", "SYNTHETIC_CLI_SECRET"], {}, "ARGUMENT_INVALID", 2),
    (["--limit"], {}, "ARGUMENT_INVALID", 2),
    (["--help", "--limit", "1"], {}, "ARGUMENT_INVALID", 2),
    (["--config", ""], {}, "CONFIG_FILE_INVALID", 2),
    (["--config", "not-there.toml"], {}, "CONFIG_FILE_INVALID", 2),
    ([], {"APP_LIMIT": "bad"}, "CONFIG_LIMIT_INVALID", 2),
    ([], {}, "INPUT_UNAVAILABLE", 1),
])
def test_subprocess_failure(tmp_path, args, env, code, status):
    p = child(tmp_path, args, env)
    assert p.returncode == status and p.stdout == ""
    assert json.loads(p.stderr)["code"] == code
    assert "SYNTHETIC_CLI_SECRET" not in p.stderr
    assert list(tmp_path.iterdir()) == []


def test_help_does_not_need_config_or_input(tmp_path):
    p = child(tmp_path, ["--help"], {"APP_LIMIT": "bad"})
    assert p.returncode == 0 and "--config" in p.stdout and p.stderr == ""


def test_optimized_execution_validates(tmp_path):
    p = child(tmp_path, ["--limit", "0"], optimized=True)
    assert p.returncode == 2 and json.loads(p.stderr)["code"] == "CONFIG_LIMIT_INVALID"


def test_run_reports_safe_unexpected_error(lab, monkeypatch):
    def broken(*args, **kwargs):
        raise RuntimeError("SYNTHETIC_INTERNAL_SECRET")
    monkeypatch.setattr(app, "startup", broken)
    out, err = StringIO(), StringIO()
    assert app.run([], {}, lab, out, err) == 1
    assert out.getvalue() == ""
    assert json.loads(err.getvalue())["code"] == "INTERNAL_ERROR"
    assert "SYNTHETIC_INTERNAL_SECRET" not in err.getvalue()


def test_dotenv_not_automatically_loaded(lab):
    (lab / ".env").write_text("APP_LIMIT=777\n", encoding="utf-8")
    p = child(lab)
    assert p.returncode == 0
    assert json.loads(p.stdout)["limit"] == 100


def test_duplicate_cli_option_last_wins(lab):
    p = child(lab, ["--limit", "200", "--limit", "400"])
    assert p.returncode == 0 and json.loads(p.stdout)["limit"] == 400


def test_bad_file_does_not_call_dependencies(config, lab):
    config.write_text("limti = 20", encoding="utf-8")
    check, init = Mock(), Mock()
    with pytest.raises(app.ConfigError):
        app.startup({}, root=lab, config_path=config, check=check, init=init)
    check.assert_not_called()
    init.assert_not_called()


def test_output_failure_is_not_success(lab):
    class BrokenSink(StringIO):
        def write(self, text):
            raise OSError("SYNTHETIC_OUTPUT_ERROR")
    err = StringIO()
    assert app.run([], {}, lab, BrokenSink(), err) == 1
    assert json.loads(err.getvalue())["code"] == "OUTPUT_FAILED"
```

### 8.3 Execute, inspect and challenge the tests

From the lab root run:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q tests/test_startup.py -k precedence
```

The complete listing defines 97 collected cases on the specified baseline with ordinary pytest discovery and no custom collection plugins. Your environment may differ; investigate differences instead of simply accepting a green summary. The expected result is that all cases pass with no skips. The review report records separate observed author-side results. Your own run is the evidence for your implementation. Tests intentionally include invalid config and simulated failures; a passing rejection test means the program rejected the expected input, not that every input passed validation.

The `lab` fixture uses a unique temporary directory and writes a known regular input. `config` depends on that fixture, giving each test an isolated file. The parametrized precedence tests use explicitly enumerated expected values, including an invalid lower layer overridden by a valid winner. `Mock.assert_not_called()` checks that neither dependency check nor initialization occurs on invalid configuration. This test is meaningful because the actual resolver is called. The `monkeypatch` tests simulate a missing SQLite module or spy on a real connection, and pytest restores the modifications. The connection test attempts a real query after initialization; `ProgrammingError` indicates the connection was closed in the tested environment. The subprocess helper does not inherit the parent's entire environment, preventing unrelated APP settings or credentials from contaminating results. Use the real process checks rather than mocking `run()` in these tests.

**Negative control.** In a separate disposable copy of `startup.py`, move the application of the environment layer to after the CLI layer; do not change the tests. Run the precedence selection using the modified copy. The case with a TOML limit of 200, an environment limit of 300 and CLI limit of 400 must fail (observed incorrect result 300 instead of expected 400). Record the failure and verify that it is specifically the precedence assertion, not a syntax or import failure. Restore the correct source and run all cases. This probes one particular defect; it is not an automated mutation score or a claim that the suite detects all defects.

Add an independent holdout test of your own before looking at any further solution. For example, place a valid `mode` in the file, a valid override in the environment and a different valid CLI override. Calculate the expected mode and source, and verify a second unchanged setting. Then test a malformed explicit file with a valid CLI override, proving that structural rejection cannot be bypassed by a winning value.

## 9. Systematic troubleshooting and failure analysis

Use a repeatable procedure: record the command and expected status, reproduce with only synthetic inputs, identify the last successful phase, form one hypothesis, inspect the safe evidence, change one factor and rerun the failing and relevant regression tests. Never begin by dumping the environment or printing the raw settings object.

| Symptom | Likely explanation | Safe investigation | Corrective action |
|---|---|---|---|
| Expected limit 300 but got 100 | Variable not in child environment or source misapplied | Run a synthetic subprocess with explicit `APP_LIMIT`, inspect only selected nonsecret field and source label | Correct the launcher or merge order |
| File value disappears when flag omitted | Parser introduced a default as an override | Inspect keys of `vars(parser.parse_args([]))` in a synthetic local case | Suppress absent arguments or track explicit presence |
| `CONFIG_FILE_INVALID` despite valid CLI limit | Bad source syntax, path, encoding or size | Check private file's structure and byte count; reproduce with minimal synthetic TOML | Correct file; don't bypass it silently |
| `CONFIG_KEY_INVALID` | Typo, unsupported prefix key, forbidden secret source | Compare approved key names, not values, with the contract | Correct names or remove unauthorized entries from the lab source |
| `CONFIG_TOKEN_INVALID` after switching mode | Production now requires token, or token malformed | Inspect approved secret reference/provisioning status, never the value | Use synthetic token in lab; use protected injection in deployment |
| `INPUT_UNAVAILABLE` | Missing/invalid local resource | Check that the approved input name corresponds to a regular file under the private lab root | Restore the authorized fixture or correct setting |
| `SQLITE_UNAVAILABLE` | Interpreter or installation missing SQLite support | Record interpreter path/version and import outcome in an approved environment | Use supported runtime; do not start expensive work |
| `INITIALIZATION_FAILED` | Resource changed after preflight, access or query failed | Reproduce with a disposable input and record which phase fails; no raw data dump | Fix dependency condition; rerun preflight |
| Status 1 but report appears partially written | stdout publication failed | Check parent-observed return code and schema; do not consume failed output | Repair output sink and rerun |

Worked debugging scenario: the operator expected the file limit of 200 but observed 100. Reproduce with only `config.toml` and `--config config.toml`. If source is default, verify that the explicit file selector reached the resolver. If source is CLI, inspect whether an omitted option was inserted as a default. Do not immediately change the default from 100 to 200: that would hide the underlying contract defect. Add a regression that verifies omitted CLI options preserve file and environment winners. Correct the parser or mapping boundary, then rerun the full suite.

A source label says where the effective value came from according to the application. It does not prove that the source was authorized or untampered, that a lower source is valid, or that the operator intended that value. Treat protected release metadata and authorization controls separately. For failures before full validation, the public report deliberately does not print partial settings or arbitrary raw input. A production application may add controlled per-key and source diagnostic metadata after review, with explicit allowlisting and tests. File 02 will address logging design.

## 10. Security, reliability and resource reasoning

### 10.1 Small threat model

| Asset / boundary | Risk | Control used here | Residual risk |
|---|---|---|---|
| Configuration source to resolver | Incorrect or expensive configuration | Known keys, bounded read, safe parsing, selected-value checks | File access trust, parser cost, race conditions and per-source schema policy |
| Environment to application | Unintended overrides, stale settings, secret exposure | Reserved prefix, fixed names, snapshot, no dumps | Process inspection, platform inheritance and secret provisioning are outside this lab |
| CLI to application | Typo, raw sensitive text in parser errors | Strict option names, absent suppression, fixed diagnostic messages, no secret flag | Arguments may still be visible in shell history/process inspection; never type secrets |
| Resolved settings to dependency layer | Unvalidated paths or missing token | Exact allowlists, cross-field checks, call-order tests | Direct construction bypass by trusted code, external races, genuine token auth unverified |
| Dependency layer to filesystem and SQLite | Unavailable resource or leaked handles | `lstat`, actual bounded read, in-memory connection, context-managed cleanup | Trusted private directory assumed; no hostile filesystem guarantees, no timeout against blocked OS I/O |
| Public report and diagnostics | Credential or raw input disclosure | Allowlisted fields, fixed messages, sentinel tests | Exception tooling, memory dumps, custom instrumentation and third-party sinks not tested |

Configuration is not code. Never use `eval`, `exec`, shell sourcing of an untrusted dotenv file or untrusted object deserialization to load settings. A file extension or a resolved path does not establish authorization. The lab's `lstat` check refuses final symlink entries as non-regular on ordinary POSIX filesystems, but cannot prevent symlinked ancestors, reparse-point differences or TOCTOU changes. Use a stable private directory, least privilege and suitable platform-specific controls for real hostile-path scenarios. No real secrets should be used in the lab. If a real secret was disclosed, follow the approved incident process and revoke/rotate it; simply removing it from output does not invalidate it.

### 10.2 Complexity and resource bounds

Let `E` be the number of environment keys inspected, `F` the number of allowed file entries and `C` the number of supplied canonical CLI options. The flat merge visits entries once, so typical dictionary-based work is proportional to `E + F + C` plus parsing and validation. The effective map has a fixed schema of five keys, so its storage is bounded by the schema and selected value sizes, not by the number of arbitrary incoming keys. The explicit `dict(os.environ)` snapshot in `main()` uses storage proportional to the inherited environment's entries and values. The TOML byte cap is 8192 and the read requests at most 8193 bytes; decoding/parsing allocates additional objects, so the byte limit is not a peak-memory guarantee. The text limit is at most four digits before conversion. Token text is limited to 256 characters (not bytes). The provenance sort has five items in this schema. These are theoretical bounds for selected operations, not performance measurements. No claim is made about OS scheduling, import time, query time or external resource availability. The local checks do not impose a complete startup deadline; the test subprocess timeout bounds only those test invocations. Learn deadlines and retry budgets in File 09.

### 10.3 Choose policy with trade-offs

| Design choice | Benefits | Costs / when to use an alternative |
|---|---|---|
| Explicit CLI highest | Easy one-off runs | May bypass deployment intent; restrict keys or disallow CLI in managed services |
| Validate winners | Overrides can repair lower value | Stale bad values can persist; lint all deployable source files separately or use strict schema-per-layer |
| Reject unknown APP keys | Detect typos quickly | Namespace collisions; choose an app-specific prefix and documented migration |
| Load once at startup | Stable reproducible job behavior | Needs restart for changes; live reload requires separate concurrency/rollback design |
| Frozen typed object | Clear interface, fewer hidden global reads | Does not enforce all invariants by itself; restrict construction or validate in a dedicated factory |
| Preflight before init | Clear earlier rejection, avoids many unnecessary acquisitions | Duplicate checks can race; actual acquisition remains fallible |
| Environment-injected token | Simple lab boundary, no secret in CLI or file | Not a secure vault; use protected secret systems and rotation for real deployments |
| Explicit diagnostics | Stable machine contract, safer public output | Less detail than raw traceback; maintain protected troubleshooting paths separately |

### 10.4 Configuration reproducibility and operational change

For each tested deployment or release, document schema version, recognized keys, allowed sources, order, required conditions, defaults, effective **nonsecret** values, sanitized provenance, dependency versions, and restart policy. Retain approved nonsecret input fixture and configuration files under version control. Use a safe `.env.example` only for the development adapter that supports it; do not store genuine values or assume `.gitignore` retroactively removes committed secrets. If an operator uses a new override, record the change reason, run preflight and acceptance tests, and preserve a known-good configuration reference for rollback. A rollback needs validation too; it may reference an unavailable credential or incompatible code version. For startup rejection, correct the offending source, rerun the preflight and only then permit business work. Do not weaken validation or repeatedly restart an unchanged invalid configuration.

## 11. Industry applications and engineering transfer

| Discipline | What is typically configurable | Startup validation and dependency reasoning |
|---|---|---|
| Software/backend engineering | Port, worker count, feature flags, database reference | Validate ranges and mutually exclusive flags; establish authorized DB connection after config checks |
| Data engineering | Dataset identifiers, batch limit, schema version, output destination | Validate allowed datasets and schema, check permissions, avoid creating a partial output before input validation |
| DevOps / SRE | Runtime flags, resource budget, deployment configuration version | Verify expected configuration and report rejection as failure; orchestration readiness is a separate layer |
| ML engineering | Model identifier, artifact version, batch size, dtype, device | Validate compatibility and limits; check approved artifact provenance and device support before large allocation |
| MLOps / ML platform | Registry reference, training configuration, checkpoint version | Resolve explicit version and metadata, validate dependency compatibility and then initialize resources |
| Generative AI / LLM engineering | Provider, model, maximum tokens, concurrency, credential reference | Validate approved model and positive bounded token budget, reject invalid provider/credential combination before network calls |
| Agentic AI | Approved tools, maximum steps, time budget, permission policy | Treat operator config as bounded data, not authorization from model-generated text; enforce security policy independently of override order |
| AI infrastructure | Device selection, memory budget, replicas, cache budget | Check limits and hardware capabilities; avoid allocating large resources on known-invalid config; measure actual startup separately |

Worked reasoning example: suppose an inference service chooses `max_output_tokens=256` by default, 512 from a deployment file, 1024 from an environment setting and 2048 from CLI. A deployment's separately enforced ceiling is 1024. Under a high-priority CLI policy, 2048 is the selected value but violates the ceiling and must be rejected. It is not silently clamped or overridden by 1024 unless the contract explicitly defines clamping and authorizes it. This is the same distinction between selection and validation you exercised with the batch limit. No model requests, actual GPU measurements or provider APIs are required for this example.

## 12. Independent programming exercises — do not copy the guided solution

Perform these after the guided tests pass. Write the behavioral contract and expected cases independently before implementing. Use a separate scratch copy of the application; do not change the provided baseline or weaken its test suite.

### Exercise A — add a typed boolean (foundation)

Add `dry_run`, default `True`, TOML boolean, `APP_DRY_RUN` and `--dry-run` accepting the exact lower-case strings `true` and `false`. The option is absent when not specified. No change to actual I/O: this remains read-only. Define the representation and check it after precedence. Required tests: omitted retains default, TOML false accepted, env overrides true to false, CLI false wins, empty and arbitrary strings rejected, wrong TOML type rejected when selected, origin correct. Explain why `bool('false')` is wrong. Keep explicit false distinct from absence.

### Exercise B — change the source-validation policy (intermediate)

Create a second resolver that validates semantic types in each supplied layer before merging, while validating cross-field conditions only against the final combined configuration. Document how it differs from the winner-only policy. Prepare a file with `limit = true` and a valid environment override. Original policy accepts the winning environment value; strict policy rejects the file. Prepare a production mode supplied by one layer and token supplied by environment: do not reject the file merely because it doesn't contain a forbidden secret. Test both policies independently. Decide when a deployment would require strictness, and record the decision and compatibility cost.

### Exercise C — integrate File 01's development dotenv layer (intermediate)

Reuse File 01’s development adapter in a separate scratch copy rather than writing an arbitrary shell parser. Use its approved version if available; do not treat an unapproved candidate as frozen. Insert an explicit optional `.env` layer between TOML and process environment. Only development mode may use the layer; token is environment-only, unknown keys and assignments without a value rejected, no auto-discovery or interpolation. If the effective mode becomes staging or production, reject use of a supplied dotenv layer even if it lost all its field overrides. Use the prior dependency version register and reviewed dependency installation. Test file vs dotenv, dotenv vs environment, environment vs CLI, empty vs missing, forbidden token and invalid mode. Ensure the original input mapping and process environment are not mutated. Investigate the loader's malformed-line handling and document limitations; do not assume a successful parse validates every source line. If tooling is unavailable, document the blocker rather than pretending the integration ran.

### Exercise D — no-AI independent diagnosis (intermediate)

Ask a peer or use your own prepared copy with one of these defects: CLI default overwrites an environment winner; unknown file key accepted; production token check omitted; dependency phase called before validation; exception status accidentally changed to zero. Reproduce a specific failure, write the independent expected result, inspect the phase boundary, make the smallest change and run the complete tests. Explain the defect and fix from memory without relying on generated explanations. Preserve red/green evidence and diff; do not delete tests, replace the resolver with a mock or catch a broad exception just to make tests pass.

## 13. Mini-project — reusable startup contract for a local batch job

**Goal:** Design the startup subsystem that will later support `Projects/01-idempotent-batch-job-with-runbook.md`. This mini-project is a learner exercise, not that module project itself. Do not implement persistence, real scheduling, network calls or retries yet.

**Requirements:**

- Provide a configuration specification with defaults, explicit file, environment and CLI sources. Preserve per-field provenance. Choose and defend the precedence order; use the guided policy as baseline or document a deliberate alternative and compatibility impact.
- Add one new nonsecret setting, such as `schema_version`, permitted values `v1` and `v2`. Define any cross-field constraint with a second setting. Use safe bounded parsing and error IDs.
- Expose a separate resolver, dependency-check function and initializer; use an explicit dependency factory and pass validated settings into it. Use only temporary local files and in-memory SQLite or a trusted local fake plus an actual local integration. No persistent effects in the preflight. Close all acquired handles on failure and success.
- Implement status 0/1/2 for the selected interface; help and invalid settings must not acquire business resources. Keep stdout machine-readable on normal success and stderr for fixed diagnostics. Never serialize raw secrets.
- Document the actual supported Python and dependency versions, synthetic setup, safe `.env.example` if you choose the optional adapter, source order, restart and correction procedure, and limitations. Use the shared templates if available; do not assume their contents if not supplied.

| Acceptance ID | Required evidence |
|---|---|
| MP12-01 | Explicit precedence table with at least four sources and one different key from each |
| MP12-02 | Cases for absent, empty, invalid winner, boundary, unknown source and cross-field rejection |
| MP12-03 | Spy proof of no dependency/init calls on invalid startup, plus actual local integration |
| MP12-04 | Three process status classes and safe stdout/stderr; synthetic token absent in tested sinks |
| MP12-05 | Inject dependency failure and initialization failure separately; prove no success result, no data artifact and cleanup |
| MP12-06 | Clean scratch reproduction and test collection, independent holdout and one intentional-defect red/green cycle |
| MP12-07 | Configuration contract, safe diagnostics, reproducibility record and independent design defense |

Begin by writing the requirements and test table. Then implement the resolver and tests before wiring dependencies. Add the subprocess checks last to verify the real interface. Stop if an acceptance check fails, investigate the cause and record remaining blockers. Store only synthetic fixtures and sanitized evidence. The module capstone will later use the validated configuration to run repeatable jobs and verify recovery; do not mark that capstone complete here.

## 14. Knowledge assessment and answer guidance

Answer independently in your own words before reading the reasoning cues.

1. Given default 100, file 200, environment 300 and CLI absent, what is selected? What if the CLI is an explicit empty string?
2. Why does using `argparse` with an integer default for `--limit` potentially break precedence?
3. Is `{**defaults, **file, **env, **cli}` sufficient for secure configuration? Identify at least four missing responsibilities.
4. Why can an invalid lower-priority value be tolerated while an unknown key or malformed TOML is rejected in this lab?
5. Why does `mode=production` selected from CLI affect whether an environment token is required?
6. What is the difference between an environment variable and a `.env` file? When is original dotenv provenance lost?
7. Why is an immutable settings snapshot useful? Why does `frozen=True` not prove runtime validation or secrecy?
8. Explain precisely which I/O can still occur during configuration rejection and which calls must not occur.
9. Why does an input existence check not establish successful initialization? How do you verify cleanup of a real SQLite connection?
10. Explain why an exit status of 0 from help must not be mistaken for a successful startup JSON report.
11. How can a test pass falsely if the resolver itself is mocked? How do the spies in this lesson avoid that weakness?
12. Describe a different precedence policy appropriate for a centrally controlled ML deployment, and explain how to test it.

Reasoning cues: (1) environment 300; explicit empty winner rejected. (2) Omitted option may become a present value; explicit presence must be tracked. (3) No known-key checks, source authorization, type/range checks, provenance, dependency sequencing or secret handling. (4) Structural integrity and winner semantics are separate layers; a valid higher value may repair a lower value, not an unreadable or unauthorized source. (5) Requiredness depends on final cross-field state. (6) Process environment is runtime string data; dotenv is a file requiring a loader/launcher; after injection the process may know only environment origin. (7) Snapshot enables stable dependency passing; dataclass annotations and frozen fields are not validation or encryption. (8) Config reads are allowed; operational checks/init are forbidden on invalid settings. (9) Time-of-check/time-of-use and permissions differ; actual open/query and attempted query after close establish tested behavior. (10) Help is a separate success contract. (11) A mock could return valid settings regardless of invalid input; inject only collaborators and run real resolution. (12) A deployment policy might restrict CLI to a few authorized keys; independently test attempted override of a protected key and allowed override of another.

For the oral defense, trace a fresh case with a valid TOML, an unknown environment setting and valid CLI limit. Explain why the unknown environment setting is rejected even though the CLI supplies the limit. Then design a new test proving a missing dependency prevents initialization and identify what the test does not prove. A reviewer should introduce an unseen change or fixture and require you to defend the result without AI assistance.

## 15. AI-assisted coding verification and independent engineering

An AI coding assistant can suggest a loader, but it may silently change precedence, choose an unsafe fallback, add import-time global configuration, log secret-containing exceptions, or weaken tests. Do not accept a generated implementation just because it runs. Work from your own schema and precedence table, inspect the proposed diff and confirm each source and key policy. Independently derive expected outputs for new cases; keep at least one holdout test separate from the generated changes. Check the actual collection and execute the full suite. If an agent deletes a regression, stubs the resolver, suppresses status codes or asserts only truthiness, reject the change. Never send real secrets, a full environment dump, production configurations or personal files to an AI tool. In the no-AI exercise, implement and debug the change yourself; only after recording evidence may you ask for an explanation or code review. Defend why the code works and what it does not prove.

## 16. Completion evidence and mastery gate

Create a learner-owned evidence note (not a new curriculum entry) using the approved completion-evidence template when available. Record:

| Evidence | What to capture |
|---|---|
| Environment | Python executable and version, SQLite version, pytest version, OS, environment setup and approved lock identity |
| Configuration contract | Source order, schema version, defaults, required/optional settings, source authorization, reload rule |
| Synthetic reproduction | Input/config fixtures, exact safe commands, selected nonsecret values and provenance |
| Actual test run | Collection count, pass/fail/skip count, exit status, relevant safe failure output |
| Negative control | Intended defect, red assertion, restored source, full green rerun and diff |
| Safety | Tested no-effect paths, no secret output in tested sinks, cleanup and residual risks |
| Independent work | Exercise requirements, holdout result, explanation of design alternatives, remaining blockers |

Do not record raw tokens, arbitrary environment dumps or confidential configuration. Where applicable, use only approved nonsecret file digests to identify fixtures. Separate expected results from observations. A missing tool or unavailable platform is an unverified requirement, not a pass. Review the previous lesson's exception contracts and revisit any prerequisite that you cannot explain.

Mastery criteria: independently design a four-layer precedence contract, explain absent versus empty and source integrity versus selected-value validation, implement typed settings and a stable snapshot, prove invalid startup does not touch business dependencies, demonstrate dependency and initialization failure handling and successful actual local preflight, test safe diagnostics and exit statuses, explain residual risks, and defend an unseen variation without AI. All critical mini-project acceptance checks must pass with actual evidence before claiming learner mastery. Reading this file or copying code is not completion.

After practice, remove only the disposable lab directory you created, after confirming its contents and path. Preserve sanitized evidence and your independent work separately if needed. Do not delete existing personal files or alter global settings. No real credential or external resource should need cleanup.

## 17. Key takeaways and next dependency

Configuration precedence is a documented application policy, not an automatic property of Python. Select recognized values in a deterministic order, preserve provenance, distinguish absence from explicit emptiness, validate the effective typed contract and cross-field requirements, then check and initialize actual dependencies. Fail before business effects when configuration is invalid. Keep secret handling separate from convenience mechanisms, use bounded local checks, and verify both positive and negative behavior independently.

The three SC01 lesson files in the scheduled order are: File 01 (configuration sources), File 03 (validation failures and exit codes) and File 12 (precedence and validated startup). The next scheduled topic, `02-safe-and-useful-logging.md`, builds on the same configuration and failure boundaries to design safe operational events. Do not proceed until you can explain and verify this lesson's startup contract.
