# 01 — Configuration and Environment Files

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `18-Production-Habits-for-Python-Programs/`  
**Subcategory:** `SC01-Configuration-Validation-and-Startup/`  
**Design sequence:** File 01 of 18 in Module 18; position 35 in the category schedule.  
**Level:** Foundation → intermediate production-oriented Python  
**Runtime baseline:** CPython 3.13; guided environment: Python 3.13, pytest 9.0.2, python-dotenv 1.2.2.  
**Suggested study time:** 2–3 hours plus independent practice (adjust according to readiness).

---

## 1. Purpose and learning outcomes

A program that works on your laptop can fail on another computer even when its Python code is identical. It may read the wrong file, process too many records, use the wrong credentials or select a development endpoint in production. Configuration is the interface between the program and the conditions under which it runs.

This lesson establishes a configuration contract for a local batch application. You will separate runtime settings from business logic, read operating-system environment variables and TOML, explicitly load a development `.env` file, convert and validate data, represent settings in a typed object, and test both successful and rejected configurations. You will also document where settings originate without exposing protected values.

By the end, you should independently be able to:

- Explain configuration externalization, hard-coded values, defaults and required settings.
- Distinguish an environment variable, an environment file, a configuration file and a Python virtual environment.
- Demonstrate how a parent process supplies settings to Python, and why creating `.env` alone changes nothing.
- Read TOML and explicitly load dotenv settings; explain their data types and loader behavior.
- Define a schema with mode, limit, input/output paths and an optional or conditionally required secret.
- Reject missing required values, empty strings, wrong types, unknown keys and invalid paths rather than silently substituting defaults.
- Design a typed, testable configuration object and a safe, nonsecret diagnostic projection.
- Document configuration and demonstrate reproducible behavior in isolated tests.
- Explain residual risks, including process environment exposure, filesystem trust assumptions and accidental secret disclosure.

This lesson is not a full enterprise secrets platform, deployment architecture or generic configuration framework. Error categories and exit-status contracts are developed in File 03; full precedence, CLI overrides, dependency checks and resource-acquisition gates are developed in File 12. The module project, `01-idempotent-batch-job-with-runbook.md`, will consume these foundations later.

## 2. Prerequisites and study method

| Prior learning | Knowledge needed here |
|---|---|
| Computer Fundamentals / Linux | Processes, working directory, shell variables, file permissions and child processes |
| M04 — Functions | Parameters, return values, pure transformations |
| M06 — Exceptions | `raise`, specific exceptions, `with`, boundary validation |
| M07 — Files and CLI | `pathlib`, environment configuration, structured file formats |
| M08 — Modules and packages | Main guard, virtual environments, installing reviewed dependencies |
| M09 — Testing | AAA, boundary tests, `pytest.raises`, `tmp_path`, `monkeypatch` |
| M10/M11 — Data modelling and typing | Dataclasses and annotations; types are not runtime validators |
| M14 — Standard library | `tomllib` and basic filesystem APIs |
| M16 — Software design | Keep side effects outside domain logic; dependency injection |
| M17.11 — Secure configuration | Secret sources, restricted diagnostics, no real tokens in tests |

**Readiness check (do before continuing):** Write a function receiving a string and returning an integer in the range 1–100. Specify the result for `"1"`, `"100"`, `"0"`, `""` and `"bad"`. Write one positive and one rejection test. Explain how a Python subprocess receives environment variables and what `with open(...)` does on exception. If you cannot do these unaided, revise M06, M07 or M09 as appropriate. If dataclasses are new, review M10.08 first.

Study in this order: theory → predict examples → run controlled demonstration → implement guided loader → inspect the tests → make an independent change → complete the mini-project → answer the assessment and retain evidence. Do not use AI to complete the independent work before you attempt it.

## 3. What is application configuration?

**Configuration** is the collection of values that govern how software operates without changing its implementation. A **setting** is one named value. A **configuration source** provides such values. A **configuration schema** defines allowed names, types, requirements, ranges and constraints. **Externalization** moves values expected to vary across deployments out of executable business logic. A **default** is an intentional fallback for an absent optional setting. A **secret** grants access or protects confidential data and requires stronger handling.

Imagine a CSV processing application. Its algorithm counts records. The data source, maximum permitted records and target environment are runtime settings, while the actual record-counting algorithm belongs in source code. Different operational contexts may need different settings.

| Environment | Input | Limit | Mode |
|---|---|---:|---|
| Local development | `orders.csv` (synthetic) | 25 | development |
| Staging | Approved test dataset | 100 | staging |
| Production | Authorized workload | 500 | production |

These values are illustrative choices, not industry defaults. The same tested program can operate under different authorized settings; the program must still enforce allowed resource limits and access policies.

### 3.1 Hard-coded versus externalized values

A hard-coded runtime choice embeds a particular deployment's settings directly into the implementation. For example, a function that always reads `orders.csv` and processes 100 rows forces a source change to adjust its workload. Externalizing `input_path` and `limit` lets the same implementation receive validated values as arguments.

Do not externalize everything. Stable invariants, algorithms and security bounds may be code-owned. An externally configurable maximum that permits arbitrary values defeats its own safety purpose. A carefully chosen source-code default is not itself a design mistake; uncontrolled deployment-specific constants and embedded credentials are.

| Decision | Appropriate ownership |
|---|---|
| Record processing algorithm | Application code |
| Maximum allowed configurable limit (1,000 in this lab) | Code-owned safety policy |
| Actual selected limit (e.g. 100) | Runtime configuration |
| Credentials | Approved secret-delivery mechanism, outside source code |
| Packaging and test-tool settings | Tool configuration, e.g. `pyproject.toml` |

### 3.2 Configuration is input, not executable code

Settings cross a trust boundary, even when supplied by an administrator. Treat them as data: parse structured formats and check their meaning. Never pass raw configuration strings to `eval`, `exec` or a shell; do not execute an unreviewed `.env` as a shell script. Restrict who may modify deployment configuration. An authorized operator can still make a mistake.

## 4. Operating-system environment variables

An environment variable is a named string value made available to a process. A shell or launcher constructs the environment used when starting Python. A child usually receives an inherited environment unless the launcher provides a different one. The environment is not a live global database shared by all running programs.

```text
Parent shell / launcher
    sets APP_LIMIT=25
         |
         | starts Python with an environment
         v
Python process: os.environ["APP_LIMIT"] == "25"
         |
         | explicit conversion and validation
         v
Python integer 25 -> Settings.limit -> application function
```

In Python, `os.environ` is a mapping-like view of the process environment. Its Python representation is initialized when `os` is imported; modifying that mapping updates the process environment, but external changes are not automatically synchronized into the mapping in the Python 3.13 baseline. `os.getenv(name, default)` reads from it. On Windows, keys are normalized to uppercase by `os.environ`; typical POSIX systems distinguish key case. Use consistent uppercase application-prefixed names. Treat startup configuration as a snapshot, not something to reread opportunistically during every operation.

| API | Behavior |
|---|---|
| `os.environ["APP_LIMIT"]` | String value; `KeyError` if absent |
| `os.environ.get("APP_LIMIT", "100")` | String default if key is absent |
| `os.getenv("APP_LIMIT")` | String if present, otherwise `None` |
| `"APP_LIMIT" in os.environ` | Distinguish absence from an explicitly empty value |
| `dict(os.environ)` | Snapshot mapping; do not print, serialize or include the full mapping in evidence |

### 4.1 First demonstration — inheritance and types

In a dedicated disposable terminal session using Python 3.13, enter the commands for your OS. Only nonsecret values are used.

Linux/macOS (Bash-compatible shell):

```bash
APP_LIMIT=25 python -c 'import os; print(repr(os.getenv("APP_LIMIT")))'
```

PowerShell (save/restore any pre-existing value by using a fresh disposable session):

```powershell
$env:APP_LIMIT = '25'
python -c 'import os; print(repr(os.getenv("APP_LIMIT")))'
Remove-Item Env:APP_LIMIT
```

Expected output for both: `'25'`. Quoting behavior depends on the shell/version; the portable Python-only equivalent below avoids that issue. Bash's command-scoped assignment is for that invocation; PowerShell's environment assignment affects the current session and its children until removed. The child's changes do not update its parent's environment. Do not use persistent system-wide environment changes for this exercise.

Create `env_demo.py` in your scratch folder:

```python
# file: env_demo.py
import os
import subprocess
import sys


def main() -> None:
    child_env = os.environ.copy()
    child_env["APP_LIMIT"] = "25"
    result = subprocess.run(
        [sys.executable, "-c", "import os; print(repr(os.getenv('APP_LIMIT')))"],
        env=child_env,
        capture_output=True,
        text=True,
        check=True,
        timeout=5,
    )
    print(result.stdout.strip())


if __name__ == "__main__":
    main()
```

Run `python env_demo.py`. Expected: `'25'`. The child executes a fixed local command with a five-second timeout and small known output; it does not access the network. In production, avoid forwarding unnecessary environment values to children; this demonstration copies the environment to preserve platform-required variables and must be run in an isolated synthetic environment without credentials. Do not use `capture_output` on unbounded arbitrary child processes.

### 4.2 Missing is not empty; strings are not booleans or integers

The string `"false"` is nonempty and therefore truthy in Python. `bool("false")` is `True`. Likewise `"25" + "5"` yields `"255"`, not 30. Convert to the intended type explicitly, then validate. For integer text, `int` permits more forms than a strict ASCII decimal contract (e.g. surrounding whitespace and signs); a program must decide which forms it accepts.

| Raw value | Meaning in this lesson |
|---|---|
| Missing `APP_LIMIT` | Apply optional default or file setting |
| `""` | Explicit invalid value; not a request for fallback |
| `"0"` | Valid decimal syntax, invalid limit range |
| `"25"` | Convert to integer 25, then accept |
| `"false"` | Invalid as a limit; for a boolean setting map approved textual forms explicitly |

Defaults must be documented. Required values do not receive arbitrary fallback values. Use `is None` or key membership when distinguishing absence; avoid `value or default` where empty and missing mean different things.

## 5. Configuration files and formats

A configuration file persists settings in a readable format. Python does not automatically interpret arbitrary configuration files just because they appear in a directory. An application must select a file, parse it, and validate it.

| Format | Appropriate use | Trade-off |
|---|---|---|
| TOML | Typed, human-editable application settings | Requires schema checks; `tomllib` reads but does not write |
| JSON | Machine-oriented interchange | No standard comments; valid JSON may still violate schema |
| INI | Simple section/key settings | Values typically read as strings unless explicitly converted |
| `.env` | Local environment-style key/value settings | Loader-specific syntax and string values; not encrypted |
| YAML | Rich configuration in existing ecosystems | Needs a reviewed parser, safe loading and bounded input; not used in this lab |

TOML supports strings, numbers, booleans, arrays and tables. For example, create `config.toml`:

```toml
mode = "development"
limit = 40
input_path = "orders.csv"
output_path = "summary.csv"
```

`tomllib` (available in Python 3.11 and later) parses TOML into a dictionary. `tomllib.load` expects a binary file object, while `tomllib.loads` accepts a string. A syntactically valid document can still contain unsupported values such as a boolean for a count. Python's `bool` is a subclass of `int`, so `isinstance(True, int)` is not a sufficient exact-integer check. The guided lab enforces `type(value) is int` for typed file integers and explicitly validates environment strings. A TOML parser error must not be swallowed or converted into a successful default configuration.

## 6. `.env` files and loading tools

A `.env` file is text on disk. It is neither the actual operating-system environment nor the virtual environment created by `venv`. A `.venv/` directory isolates Python packages; a `.env` file conventionally stores environment-style settings. Python itself does not automatically load `.env`.

A dotenv library, a reviewed launcher or an application framework can load `.env` explicitly. Different loaders have different parsing and override rules; never assume universal dotenv syntax or identical precedence.

### 6.1 Local development files

Create the following safe template named `.env.example` in the lab folder:

```dotenv
APP_MODE=development
APP_LIMIT=25
APP_INPUT_PATH=orders.csv
APP_OUTPUT_PATH=summary.csv
# APP_TOKEN is delivered separately via an approved secret source when needed.
```

The example is tracked documentation, not a store of real secrets. An actual `.env` file is typically untracked, kept in an authorized directory with restricted access, and contains only local nonsecret settings in this lab. Even an ignored `.env` is plaintext. In a production deployment, prefer an approved secrets manager or protected mounted secret/injection mechanism, according to the environment's threat model. Do not copy production secrets into local files or expose them in terminal history or screenshots.

Create `.gitignore` in the scratch project:

```gitignore
.venv/
.env
.env.*
!.env.example
__pycache__/
.pytest_cache/
```

The exception allows the sample file to be tracked. Ignore rules do not remove files already tracked by Git or erase their history. If a real credential was committed, treat it as exposed; notify the owner, revoke or rotate it and follow the authorized incident process rather than relying on deletion alone.

### 6.2 Loading versus parsing

`python-dotenv` provides `load_dotenv`, which can populate `os.environ`, and `dotenv_values`, which returns a mapping instead. By default `load_dotenv` does not replace an already-present environment value. `override=True` changes that behavior; do not turn it on casually. Automatic discovery may search parent directories; pass an explicit trusted path instead. `dotenv_values` may return `None` for a bare key with no assignment; an empty assignment is an empty string. Variable expansion is loader-specific. We disable interpolation in the guided example so settings are literal strings and do not depend on hidden environment substitutions.

The development adapter uses `dotenv_values`, not `load_dotenv`, to avoid mutating process-global state. Parsing success is not a schema or security guarantee. `python-dotenv` can skip malformed lines with a warning rather than reject a whole document. Use a controlled, reviewed `.env` file for local development only, inspect parsing warnings and never treat it as a strict parser for untrusted or required production policy. The lab rejects unknown parsed keys and bare keys, but does not claim to detect every malformed or repeated dotenv assignment. Use TOML and the explicit environment contract for strict operational inputs.

## 7. Design the configuration contract before code

### 7.1 Lab schema

All names and limits here are chosen for a small local exercise. They are not universal production standards. The same contract governs TOML, dotenv and environment values except that the token is environment-only.

| Setting | TOML key | Environment key | Type / allowed values | Default / requirement |
|---|---|---|---|---|
| Mode | `mode` | `APP_MODE` | development, staging, production | development |
| Limit | `limit` | `APP_LIMIT` | int 1–1000; environment text 1–4 ASCII digits | 100 |
| Input | `input_path` | `APP_INPUT_PATH` | `input.csv` or `orders.csv` | input.csv |
| Output | `output_path` | `APP_OUTPUT_PATH` | `report.csv` or `summary.csv` | report.csv |
| Token | Not accepted | `APP_TOKEN` | nonempty string, max 256 characters, no whitespace | absent except required for production |

A token is classified as sensitive regardless of mode. Its format check here does not authenticate or authorize anything. No token is transmitted or used by a real service. Use only invented test sentinels. Explicit empty token values are invalid in every mode; absence is permitted for development and staging. No default is provided for a required production credential.

Input and output names are fixed allowlists of relative filenames. This is a deliberately simple path policy for a lab owned by you. No arbitrary absolute paths, directory traversal or output destinations are accepted. `Path` does not establish safe file access by itself. The names refer to the private working directory when later used; this lesson does not open the business input, create output or establish symlink/race protection. Later M17 and M18 file-handling lessons govern actual resource access; validate and enforce the trusted root when implementing real I/O.

### 7.2 Source policy (introductory)

The selected rule for this lab is **defaults → optional explicit TOML → optional development dotenv → provided process environment**. Later sources replace earlier values with the same key. No automatic discovery or CLI overrides are used here. This policy is specific to the exercise; File 12 extends it to a full precedence and startup model. Use an explicit file when requested: a missing specified file is an error, whereas absence of an optional source is intentional. Never silently recover from an invalid selected override.

There are two different validation layers: each supplied file must be readable, parseable and have recognized keys; selected effective values must satisfy the final schema. A valid higher-priority value can replace a wrong-type lower-priority value under this chosen policy; the lower value is not independently declared valid. If your deployment needs every source individually schema-valid, choose that stronger rule explicitly. Secrets in file sources are prohibited even if overridden.

### 7.3 Data flow and responsibilities

```text
Trusted, explicit config path      Explicit local dotenv path
          | parse TOML                     | parse without mutation
          v                                v
     recognized keys                   recognized keys
          \                                /
           +-- defaults -> merge sources --+ <- supplied env mapping
                           |
                           v
                 convert selected values
                 check range / enum / names
                 check required token
                           |
                 error ----+---- typed Settings
                  |                    |
             stop this lab      safe summary + source names
             no job I/O         (no credential values)
```

Configuration reading performs limited I/O at the boundary. Validation and construction are separate from any actual batch processing. Business functions should receive a `Settings` object or the small subset they require, rather than repeatedly consult global environment variables. This prevents hidden dependencies and makes deterministic tests easier.

## 8. Guided lab — implement a typed batch configuration

### 8.1 Setup, objectives and safety

**Difficulty:** intermediate, guided. **Purpose:** build the contract in Section 7, test it and prove it never opens job files. Prerequisites: Section 2. Work in a new private `config-lab/` directory, owned by you, containing only synthetic data. Do not execute inside a production repository or a terminal containing credentials. Use explicit paths to regular files in this trusted directory; do not pass attacker-controlled paths or symbolic links to the configuration reader. Keep each config file at most 8 KiB; no external network calls, real credentials, database access or workload processing. An authorized package installation may require network access. Run unprivileged; no administrator/root access.

Create the following learner-owned scratch files (not additions to the curriculum tree):

```text
config-lab/
├── .env.example
├── .gitignore
├── config.toml
├── env_demo.py
├── settings.py
├── demo.py
└── tests/
    └── test_settings.py
```

Use the three file examples in Sections 5 and 6 and the Python files below. Create an isolated environment:

```bash
python -m venv .venv
```

Activate with `source .venv/bin/activate` on Bash or `.\.venv\Scripts\Activate.ps1` in PowerShell (if local policy permits). Alternatively call `.venv/bin/python` on POSIX or `.\.venv\Scripts\python.exe` on Windows directly; no need to weaken execution policy. Check `python --version`. Use the project-approved package source and reviewed versions; the lab baseline is:

```bash
python -m pip install pytest==9.0.2 python-dotenv==1.2.2
python -m pip --version
python -m pytest --version
python -m pip show python-dotenv
```

This is a small direct-dependency pin, not a complete hashed lockfile or a security certification. Review package names, versions, provenance and relevant advisories using the M08/M17 process before installing. If you cannot install third-party packages, the TOML/environment-only loader works without python-dotenv; the dotenv exercises and pytest verification remain pending until an approved environment is available.

### 8.2 Implementation: `settings.py`

Read the code in stages. First understand the default schema, then file parsing, then the effective-value conversion. The standard-library loader has no import-time environment reads and the optional dotenv dependency is imported only when needed.

```python
# file: settings.py
from collections.abc import Mapping
from dataclasses import dataclass, field
from io import StringIO
from pathlib import Path
import re
import tomllib


class ConfigError(ValueError):
    """A rejected application configuration; messages never include raw values."""


DEFAULTS: dict[str, object] = {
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


@dataclass(frozen=True)
class Settings:
    mode: str
    limit: int
    input_path: Path
    output_path: Path
    token: str | None = field(default=None, repr=False)


def read_small_text(path: Path) -> str:
    try:
        with path.open("rb") as stream:
            raw = stream.read(MAX_CONFIG_BYTES + 1)
    except OSError:
        raise ConfigError("cannot read configuration file") from None
    if len(raw) > MAX_CONFIG_BYTES:
        raise ConfigError("configuration file exceeds 8192 bytes")
    try:
        return raw.decode("utf-8")
    except UnicodeError:
        raise ConfigError("configuration file must be UTF-8") from None


def read_toml(path: Path) -> dict[str, object]:
    text = read_small_text(path)
    try:
        values = tomllib.loads(text)
    except (tomllib.TOMLDecodeError, RecursionError):
        raise ConfigError("invalid TOML configuration") from None
    if values.keys() - DEFAULTS.keys():
        raise ConfigError("unsupported TOML setting")
    return values


def read_dev_env(path: Path) -> dict[str, str]:
    from dotenv import dotenv_values

    parsed = dotenv_values(stream=StringIO(read_small_text(path)), interpolate=False)
    result: dict[str, str] = {}
    for key, value in parsed.items():
        if key not in ENV_KEYS or key == "APP_TOKEN":
            raise ConfigError("unsupported development dotenv setting")
        if value is None:
            raise ConfigError("dotenv setting requires an assignment")
        result[key] = value
    return result


def select_text(value: object, choices: tuple[str, ...], name: str) -> str:
    if not isinstance(value, str) or value not in choices:
        raise ConfigError(f"invalid {name}")
    return value


def parse_limit(value: object, source: str) -> int:
    if source in ("environment", "dotenv"):
        if not isinstance(value, str) or re.fullmatch(r"[0-9]{1,4}", value) is None:
            raise ConfigError("limit must be 1 to 4 ASCII digits in environment text")
        result = int(value)
    elif type(value) is int:
        result = value
    else:
        raise ConfigError("limit must be a TOML integer")
    if not 1 <= result <= 1000:
        raise ConfigError("limit must be between 1 and 1000")
    return result


def load_settings(
    *,
    environ: Mapping[str, str],
    config_path: Path | None = None,
    dotenv_path: Path | None = None,
) -> tuple[Settings, dict[str, str]]:
    values = dict(DEFAULTS)
    sources = {key: "default" for key in values}
    if config_path is not None:
        for key, value in read_toml(config_path).items():
            values[key] = value
            sources[key] = "toml"
    if dotenv_path is not None:
        for key, value in read_dev_env(dotenv_path).items():
            name = ENV_KEYS[key]
            values[name] = value
            sources[name] = "dotenv"
    for key, value in environ.items():
        if not key.startswith("APP_"):
            continue
        if key not in ENV_KEYS:
            raise ConfigError("unsupported APP_ environment setting")
        if not isinstance(value, str):
            raise ConfigError("environment setting must be text")
        name = ENV_KEYS[key]
        values[name] = value
        sources[name] = "environment"

    mode = select_text(values["mode"], MODES, "mode")
    limit = parse_limit(values["limit"], sources["limit"])
    input_name = select_text(values["input_path"], INPUT_NAMES, "input_path")
    output_name = select_text(values["output_path"], OUTPUT_NAMES, "output_path")
    if dotenv_path is not None and mode != "development":
        raise ConfigError("dotenv is allowed only in development")

    token = values.get("token")
    if token is None:
        if mode == "production":
            raise ConfigError("APP_TOKEN is required in production")
    elif (
        not isinstance(token, str)
        or not 1 <= len(token) <= 256
        or any(ch.isspace() or not ch.isprintable() for ch in token)
    ):
        raise ConfigError("APP_TOKEN has invalid format")

    settings = Settings(mode, limit, Path(input_name), Path(output_name), token)
    sources.setdefault("token", "absent")
    return settings, sources


def safe_summary(settings: Settings) -> dict[str, object]:
    return {
        "mode": settings.mode,
        "limit": settings.limit,
        "input_path": str(settings.input_path),
        "output_path": str(settings.output_path),
    }
```

### 8.3 Walkthrough of how the implementation works

1. `DEFAULTS` holds intentional nonsecret choices. Copying it prevents a normal load from mutating subsequent default loads. It is a module-level policy constant by convention, not an immutable mapping.
2. `read_small_text` reads at most 8,193 bytes from a trusted regular file. A file of exactly 8,192 bytes may be parsed; one extra byte proves the configured limit was exceeded. `with` closes the file on success and failure. UTF-8 decoding is explicit. This bound does not turn a parser into a complete denial-of-service defense; nested structures, special files and concurrent changes require additional controls outside the lab.
3. `tomllib.loads` parses text into typed Python data. Unknown keys, including a token key in TOML, are rejected even if an environment override exists. The helper returns a dictionary, not a ready-to-use configuration object.
4. `read_dev_env` reads a specified small development file, parses it with expansion disabled and maps allowed string settings. It rejects a token key and bare assignments. The parser limitations in Section 6 still apply. Do not use `.env` files for staging or production under this lab policy.
5. `load_settings` accepts a mapping rather than reading global environment state itself. The keyword-only marker `*` makes the call site explicit. Unknown `APP_` keys are rejected to catch typos; other environment namespaces are ignored. `sources` records the winning source for each setting, not the raw setting values.
6. `select_text` restricts text to finite values. `parse_limit` distinguishes a typed source from a text source and rejects booleans, bad formats and out-of-range values. A selected invalid value cannot silently become the default.
7. The token is required only for production. An absent token remains `None`; explicitly empty or whitespace/control-containing tokens fail. The contract is only a local format check.
8. The frozen dataclass groups validated typed values. Frozen prevents ordinary field assignment; it does not encrypt data, enforce type annotations, or guarantee deep immutability. Direct construction bypasses the loader's schema, so the application should construct settings through `load_settings`. `repr=False` hides the token in the generated representation, not in every introspection or serialization path. Never dump `settings.__dict__`, call `asdict` for diagnostics, or assume an exception traceback cannot include sensitive locals.
9. `safe_summary` deliberately exposes only nonsecret values. Paths are safe to display here because they are allowlisted filenames; real deployment paths or other nonsecret identifiers may still need classification before logging.

Exceptions use fixed messages and avoid embedding raw input. `from None` suppresses normal chained traceback display, not the existence of exception context or all debugger/telemetry access. This is one layer of defense, not comprehensive redaction. This lesson does not provide a polished process-level failure handler; that belongs to File 03.

### 8.4 Run the demo

Create `demo.py` in the same folder. This small teaching CLI accepts only a fixed selection of scenario names; it does not read the actual process environment, mutate it, or acquire workload resources. In a real entry point, pass `os.environ` (or a deliberately filtered snapshot) into `load_settings` at startup. `env_demo.py` and the environment-integration test below demonstrate that path.

```python
# file: demo.py
import argparse
from pathlib import Path

from settings import load_settings, safe_summary


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("scenario", choices=("defaults", "file", "environment", "dotenv"))
    args = parser.parse_args()
    root = Path(__file__).resolve().parent
    config = None if args.scenario == "defaults" else root / "config.toml"
    env = {"APP_LIMIT": "60"} if args.scenario == "environment" else {}
    dotenv = root / ".env.example" if args.scenario == "dotenv" else None
    settings, sources = load_settings(environ=env, config_path=config, dotenv_path=dotenv)
    print(safe_summary(settings))
    print(sources)


if __name__ == "__main__":
    main()
```

Run from the scratch folder:

```bash
python demo.py defaults
python demo.py file
python demo.py environment
python demo.py dotenv
```

Expected values (the displayed dictionary includes the path names as strings and all five source labels):

| Scenario | Mode | Limit | Input | Output | Limit source |
|---|---|---:|---|---|---|
| defaults | development | 100 | input.csv | report.csv | default |
| file | development | 40 | orders.csv | summary.csv | toml |
| environment | development | 60 | orders.csv | summary.csv | environment |
| dotenv | development | 25 | orders.csv | summary.csv | dotenv |

For `defaults`, the expected exact output is:

```text
{'mode': 'development', 'limit': 100, 'input_path': 'input.csv', 'output_path': 'report.csv'}
{'mode': 'default', 'limit': 'default', 'input_path': 'default', 'output_path': 'default', 'token': 'absent'}
```

All four cases must create no input/output data files. For an invalid case, temporarily change the scratch `config.toml` limit to `0`, run `python demo.py file`, expect a `ConfigError` containing the fixed range message and no settings summary, then restore `40`. The demo intentionally permits the default Python exception behavior; never use raw tracebacks as a production user-facing error policy. Avoid creating actual secrets for this exercise.

### 8.5 Trace a selected override

Take the environment scenario. Defaults set `limit=100` (integer). TOML gives `40` (integer) and wins over default. Environment supplies `"60"` (string) and wins over TOML. The selected source is `environment`, so the parser checks ASCII digit form and converts it to integer 60. `1 <= 60 <= 1000` holds. The constructed object contains 60; the source report says `environment`, not the raw string. With `APP_LIMIT=""`, the selected source is still environment but parsing fails. The program must not resurrect 40 silently.

## 9. Automated verification — test requirements, not the implementation's formula

Write expected values from the contract before running the tests. Use `tmp_path` for controlled temporary files; `monkeypatch` isolates process environment changes in a single test. Keep independent positive and negative cases. These checks establish selected behaviors only; they are not proof of general security or production readiness.

Create `tests/test_settings.py`:

```python
# file: tests/test_settings.py
import os
from pathlib import Path

import pytest

from settings import ConfigError, load_settings, safe_summary


def test_defaults():
    cfg, sources = load_settings(environ={})
    assert (cfg.mode, cfg.limit) == ("development", 100)
    assert (cfg.input_path, cfg.output_path) == (Path("input.csv"), Path("report.csv"))
    assert cfg.token is None
    assert sources == {
        "mode": "default", "limit": "default", "input_path": "default",
        "output_path": "default", "token": "absent",
    }


def test_toml_and_environment(tmp_path):
    file = tmp_path / "config.toml"
    file.write_text('limit = 40\ninput_path = "orders.csv"\n', encoding="utf-8")
    cfg, sources = load_settings(environ={}, config_path=file)
    assert (cfg.limit, sources["limit"]) == (40, "toml")
    cfg, sources = load_settings(environ={"APP_LIMIT": "60"}, config_path=file)
    assert (cfg.limit, sources["limit"]) == (60, "environment")
    assert cfg.input_path == Path("orders.csv")
    assert sources["input_path"] == "toml"
    assert list(tmp_path.iterdir()) == [file]


@pytest.mark.parametrize("raw,expected", [("1", 1), ("1000", 1000), ("0025", 25)])
def test_limit_accepted(raw, expected):
    cfg, _ = load_settings(environ={"APP_LIMIT": raw})
    assert cfg.limit == expected and type(cfg.limit) is int


@pytest.mark.parametrize("raw", ["", "0", "1001", "-1", "abc", "1.5", " 25", "١", "00001"])
def test_limit_rejected(raw):
    with pytest.raises(ConfigError, match="limit"):
        load_settings(environ={"APP_LIMIT": raw})


@pytest.mark.parametrize("body", ["limit = true", 'limit = "25"', "limit = 1.5", "limit = 0"])
def test_wrong_toml_value(tmp_path, body):
    file = tmp_path / "config.toml"
    file.write_text(body, encoding="utf-8")
    with pytest.raises(ConfigError, match="limit"):
        load_settings(environ={}, config_path=file)


@pytest.mark.parametrize("body", ["limit = [", "limit = 1\nlimit = 2", "typo = 1", 'token = "fake"'])
def test_bad_toml(tmp_path, body):
    file = tmp_path / "config.toml"
    file.write_text(body, encoding="utf-8")
    with pytest.raises(ConfigError):
        load_settings(environ={}, config_path=file)


@pytest.mark.parametrize("raw", ["../orders.csv", "/orders.csv", "other.csv", ""])
def test_reject_input_names(raw):
    with pytest.raises(ConfigError, match="input_path"):
        load_settings(environ={"APP_INPUT_PATH": raw})


def test_invalid_override_never_falls_back(tmp_path):
    file = tmp_path / "config.toml"
    file.write_text("limit = 40", encoding="utf-8")
    with pytest.raises(ConfigError, match="limit"):
        load_settings(environ={"APP_LIMIT": ""}, config_path=file)
    assert file.read_text(encoding="utf-8") == "limit = 40"
    assert list(tmp_path.iterdir()) == [file]


def test_unknown_app_key_and_unrelated_key():
    with pytest.raises(ConfigError, match="unsupported APP_"):
        load_settings(environ={"APP_LIMT": "20"})
    cfg, _ = load_settings(environ={"UNRELATED_LAB_SETTING": "x"})
    assert cfg.limit == 100


def test_explicit_missing_and_invalid_encoding(tmp_path):
    file = tmp_path / "config.toml"
    with pytest.raises(ConfigError, match="cannot read"):
        load_settings(environ={}, config_path=file)
    file.write_bytes(b"\xff")
    with pytest.raises(ConfigError, match="UTF-8"):
        load_settings(environ={}, config_path=file)


def test_config_size_boundary(tmp_path):
    file = tmp_path / "config.toml"
    content = b"#" + b"x" * 8191
    file.write_bytes(content)
    cfg, _ = load_settings(environ={}, config_path=file)
    assert cfg.limit == 100
    file.write_bytes(content + b"x")
    with pytest.raises(ConfigError, match="8192 bytes"):
        load_settings(environ={}, config_path=file)


def test_production_secret_contract():
    with pytest.raises(ConfigError, match="required"):
        load_settings(environ={"APP_MODE": "production"})
    sentinel = "FAKE_TEST_ONLY_42"
    cfg, sources = load_settings(environ={"APP_MODE": "production", "APP_TOKEN": sentinel})
    assert cfg.token == sentinel
    assert sources["token"] == "environment"
    assert sentinel not in repr(cfg)
    assert "token" not in safe_summary(cfg)
    assert sentinel not in repr(sources)


@pytest.mark.parametrize("raw", ["", " ", "FAKE secret", "x" * 257, "x\x00"])
def test_invalid_secret_not_disclosed(raw):
    with pytest.raises(ConfigError) as caught:
        load_settings(environ={"APP_TOKEN": raw})
    assert str(caught.value) == "APP_TOKEN has invalid format"


def test_dotenv_does_not_mutate_environment(tmp_path, monkeypatch):
    file = tmp_path / ".env"
    file.write_text("APP_LIMIT=25\n", encoding="utf-8")
    monkeypatch.setenv("APP_LIMIT", "60")
    cfg, sources = load_settings(environ={}, dotenv_path=file)
    assert (cfg.limit, sources["limit"]) == (25, "dotenv")
    assert os.environ["APP_LIMIT"] == "60"
    cfg, sources = load_settings(environ={"APP_LIMIT": "60"}, dotenv_path=file)
    assert (cfg.limit, sources["limit"]) == (60, "environment")


@pytest.mark.parametrize("body", ["APP_LIMIT", "APP_LIMT=25", "APP_TOKEN=FAKE_ONLY", "APP_LIMIT=${OTHER}"])
def test_dotenv_rejections(tmp_path, body):
    file = tmp_path / ".env"
    file.write_text(body, encoding="utf-8")
    with pytest.raises(ConfigError):
        load_settings(environ={}, dotenv_path=file)


def test_dotenv_disallowed_outside_development(tmp_path):
    file = tmp_path / ".env"
    file.write_text("APP_LIMIT=25\n", encoding="utf-8")
    with pytest.raises(ConfigError, match="only in development"):
        load_settings(environ={"APP_MODE": "staging"}, dotenv_path=file)


def test_real_environment_adapter(monkeypatch):
    for key in list(os.environ):
        if key.startswith("APP_"):
            monkeypatch.delenv(key, raising=False)
    monkeypatch.setenv("APP_LIMIT", "12")
    cfg, sources = load_settings(environ=os.environ)
    assert cfg.limit == 12 and sources["limit"] == "environment"
    monkeypatch.setenv("APP_LIMIT", "13")
    assert cfg.limit == 12
    assert load_settings(environ=os.environ)[0].limit == 13


def test_default_mapping_not_contaminated():
    load_settings(environ={"APP_LIMIT": "88"})
    assert load_settings(environ={})[0].limit == 100
```

Run from the scratch directory:

```bash
python -m compileall -q settings.py demo.py env_demo.py tests
python -m pytest --collect-only -q
python -m pytest -q
```

Expected: all collected tests pass on the pinned baseline, including the parametrized cases. Record the actual number collected and passed; do not treat skipped tests or collection errors as success. `compileall` checks syntax, not type correctness or program behavior. If your M08 environment includes approved linting/type-checking tools, run them with its established settings and record any findings separately. Do not invent a successful tool run.

### 9.1 Test design and safety reasoning

| Requirement | Evidence |
|---|---|
| Defaults and typed data | Assert exact values and integer type |
| Source selection | Independent expected 40 then 60; dotenv 25 then environment 60 |
| Boundary correctness | 1, 1000 accepted; 0, 1001, invalid formats rejected |
| File parser and resource limits | Bad TOML, duplicate keys, missing file, invalid UTF-8, 8192 vs 8193 bytes |
| Secret contract | Missing production token rejected; synthetic token absent from approved summary and repr |
| Safe names and no job writes | Rejected paths; compare temporary directory entries and file content |
| Isolation | Controlled mapping and `monkeypatch`; default settings unchanged after override |

The environment test modifies process-global state within one isolated test; do not run it concurrently in the same process with other environment-mutating code. `monkeypatch` restores changes after the test. The file tests use real parser and file access in temporary directories rather than mocks. The tests do not check every OS, every parser construct, malicious files, a live secret manager, every diagnostic sink or complete startup behavior. Do not infer these guarantees.

## 10. Troubleshooting systematically

| Symptom | Hypothesis | Evidence to collect safely | Correction |
|---|---|---|---|
| `.env` exists but setting not applied | Nothing loaded it, or wrong path selected | Check explicit path and source label (not file contents containing secrets) | Call the reviewed loader at the boundary |
| Wrong limit | Shell override or unexpected source | Compare effective nonsecret limit with source label | Correct the intended source; restart and recheck |
| Limit rejected as type error | TOML value quoted or boolean | Compare synthetic example with schema | Use an unquoted TOML integer |
| An empty environment value causes failure | Explicit empty string, not absence | Reproduce with mapping `{"APP_LIMIT": ""}` | Remove the key or supply valid text |
| Unknown setting error | Typo in `APP_` name | Compare approved key inventory using synthetic input | Correct the name; do not silently ignore app typos |
| Missing production token | Secret-delivery mechanism not configured | Check authorized injection status without exposing value | Restore authorized secret delivery; do not invent a fallback |
| `.env` warning | Malformed local file | Reproduce with nonsecret fixture and inspect line numbers | Correct the source; do not trust partially parsed config |
| Works in one terminal only | Parent environment or current directory differs | Compare Python version, explicit config path and approved source labels | Use documented launcher and absolute trusted config path |
| Module import error | Wrong interpreter or missing approved dependency | `python --version`, `python -m pip show python-dotenv` | Use correct isolated environment |

**Guided defect investigation:** In a disposable copy only, modify the range condition to accept 0. Predict which tests must fail. Run the relevant tests, inspect the failing assertion and confirm the defect is acceptance of 0 rather than a fixture error. Restore the original condition and rerun the entire suite. Do not change the test expectation or delete any test. Record the red/green evidence. This establishes a narrow negative control for the range contract, not a complete mutation-testing score.

## 11. Security, reliability and engineering trade-offs

### 11.1 Threat boundary for the local lab

| Asset / risk | Defensive design | Remaining risk |
|---|---|---|
| Credential disclosure | Token not in file sources; no raw value in error, repr or safe summary | Environment, memory, exception context, debug dumps and child inheritance may reveal secrets |
| Incorrect operational mode | Finite accepted modes and explicit local-only dotenv | Mode text does not authorize a deployment or prove identity |
| Excessive batch size | Code-owned range 1–1000 | Later job still needs actual processing budgets; a valid limit is not resource enforcement |
| Accidental data overwrite | Separate allowlisted names; no job output opened here | Actual path resolution, symlinks, permissions and concurrent writers require later controls |
| Bad configuration file | Explicit path, bounded read, parse and key checks | Trusted regular-file assumption; no hostile filesystem or exhaustive parser defense |
| Secret stored in version control | `.env.example` has no secret; `.gitignore` supports safe workflow | Already-tracked files/history, backups and unreviewed changes still matter |

Environment variables and dotenv files are delivery mechanisms, not encrypted vaults. A secret manager can support access controls, rotation, auditing and scoped delivery, but applications still need to protect the secret after retrieval. Use least privilege, restricted file permissions/ACLs and approved deployment mechanisms. Avoid dumping full config or env in incident reports, AI prompts, screenshots, CI artifacts or support messages. If an exposure occurs, follow the authorized rotation/revocation process; redaction after the fact is not enough.

### 11.2 Design alternatives

| Approach | Benefits | Costs / limits |
|---|---|---|
| Environment only | Simple deployment injection, no app config file required | String conversion, awkward nested data, inherited/global process state |
| TOML plus environment | Clear structured nonsecret defaults and targeted overrides | Need file lifecycle, schema and documented source rules |
| Local dotenv adapter | Convenient local reproduction | Plaintext, parser differences, accidental secret commits; never auto-discover in this lab |
| Typed standard-library object | Small dependency footprint, explicit behavior, straightforward testing | Manual schema and conversion logic |
| Dedicated settings framework | Useful for larger schemas, nested sources, integrations | Dependency, framework-specific semantics, upgrade and review overhead |

For a fixed number of settings, copying defaults and merging accepted entries is small and predictable. If there are E environment entries and B bytes of file contents, iterating the mapping costs O(E) visits (plus key/value processing); bounded file reads use O(B) input storage with a maximum of 8193 bytes per read. Dictionary lookup is normally constant-time on average, not a universal worst-case guarantee. A copied environment snapshot costs space proportional to the copied entries and should never be indiscriminately serialized. The parsers allocate their own structures, and the byte bound does not imply a strict CPU or memory bound on parsing. There is no benchmark claim; performance measurement belongs to File 06.

### 11.3 Startup and change management

Prefer loading once at the entry point, validating before creating expensive resources, then passing the result to components. Import-time environment reads can capture stale settings, break test isolation and make importing a library unexpectedly fail. A configuration change normally needs a controlled restart or an explicitly designed reload protocol; this lesson implements neither live reload nor distributed coordination. Document what is restart-required, and retain the previously approved nonsecret configuration version for recovery. Do not roll back to revoked credentials.

## 12. Independent practice (no complete solutions)

All exercises use the scratch project and synthetic fixtures, Python 3.13, the same approved environment, and the input/file bounds from Section 7. No network, real credentials, actual job writes, privileged commands or personal files. Begin with your own acceptance table. Use `python -m pytest -q` and review collection after each change. Save the original working copy before editing. Revert failed experiments and remove only learner-created scratch resources after verification. Each exercise is independent; start from the guided baseline unless stated otherwise.

### Exercise A — Boolean setting (beginner → intermediate)

**Goal:** Add an optional `dry_run` / `APP_DRY_RUN` setting, default true, to the lab schema, typed object and safe summary. TOML accepts only native bool values; environment and dotenv accept exactly lowercase `true`/`false`. Missing uses the default; empty, `0`, `1`, `yes`, `False` and TOML quoted `"false"` fail. A disabled dry run must not actually trigger any job I/O in this lesson.

**Contract and examples:** Default → `True`; `APP_DRY_RUN=false` → `False` with environment source. TOML `dry_run = false` → `False` with TOML source. Preserve all original behavior. Modify the schema, conversion and documentation; do not simply use `bool(raw)`. Test the two accepted strings, native bool, missing, quoted TOML bool, invalid values and precedence over a TOML choice. Check error contains the key label but not raw value.

**Hints:** First list expected results. Then consider source type and an exact mapping for text; finally construct the typed object. **Acceptance:** all new cases plus original behavior pass; explain why `bool("false")` is wrong, and why no job is run. Deliver changed `settings.py`, new test cases, schema update and actual test output.

### Exercise B — Strengthen configuration diagnostics (intermediate)

**Goal:** Create a small safe configuration report function that returns the approved nonsecret values and their source labels as nested dictionaries, omitting the token field altogether. Do not change the loader's effective settings or add dependencies. No raw environment, repr, arbitrary paths or serialization of the dataclass. Input: validated `Settings` plus its source mapping; output: one safe mapping with exactly four allowed setting keys. For `limit=40` from TOML, the limit entry must contain integer 40 and label `toml`.

Test defaults, file/environment override, production with a synthetic token and a mapping containing an unexpected extra key; the extra key must never be emitted. Decide and document behavior for a missing source label (explicit failure or a clearly defined safe marker) before coding. Verify the sentinel is absent from both successful projection and error message. **Hints:** build the output by explicit allowlist rather than filtering secret-looking names. **Acceptance:** exact key set and independent expected values, no token or arbitrary field in output, all baseline tests still pass. Deliver a function, tests and a short design rationale.

### Exercise C — Diagnose a changed contract (intermediate, no AI)

A reviewer now requires `APP_LIMIT` to be at least 10 and at most 250. It must remain configurable and selected invalid values must never fall back. Keep the default 100, accepted text grammar and other contracts unchanged. Before changing code, create a table for 9, 10, 250 and 251 plus missing and malformed values. Write focused tests that fail against the old contract for 9 and 251; identify existing boundary tests that legitimately change because of the new requirement. Preserve evidence of the original test suite, update only affected expectations with the documented requirement and do not weaken unrelated tests. Revise the range and its diagnostic, run the focused and full suite, and explain the diff without AI. **Acceptance:** new boundaries verified, selected invalid override rejected, no job files created, original unrelated test behaviors retained. Deliver the requirement note, red/green record, minimal diff and explanation.

## 13. Mini-project — Configuration subsystem for a local batch job

**Difficulty:** intermediate independent integration. **Objective:** build a new `batch_config.py` for a synthetic order-summary job. Reuse concepts, not a copied final solution. The eventual M18 project will add idempotency and safe output writing; this mini-project does not process any data.

**Functional requirements:** expose a typed immutable-by-convention settings object through a function that accepts an injected environment mapping and optional trusted TOML path. Include mode, record limit (1–500, default 50), approved input name `orders.csv`, approved output name `summary.csv`, and required production token. Allow explicit development dotenv loading via an optional adapter, no interpolation or hidden auto-discovery. Define and document source selection, validation, required/optional behavior and safe summary. If a selected value is invalid, reject it; do not touch job input/output. The sample `.env.example` must be nonsecret; document secret-delivery boundaries. No real authentication or actual batch execution.

**Suggested scratch layout:** `batch_config.py`, `demo.py`, `config.toml`, `.env.example`, `.gitignore`, `tests/test_batch_config.py`, `README.md`, `evidence.md`. Do not place these files inside the official curriculum tree. **Inputs:** only controlled UTF-8 fixtures up to 8192 bytes and named environment keys; no attacker-owned files. **Outputs:** typed configuration and a safe settings/source summary, or an explicit configuration exception. The error code mapping is not required until File 03.

**Implementation path:** write a schema table → draw data-flow boundaries → design function signature and independent expected values → implement minimal loader → validate and test → add safe documentation → run in clean environment. If stuck, return to Sections 7–9; use graduated hints: first inspect source types, then distinguish absent vs empty, then isolate parser and validation responsibilities. Do not ask AI to generate the complete solution.

| Acceptance ID | Required behavior / evidence |
|---|---|
| CFG-01 | With no sources, mode and limit equal documented defaults; no job files exist |
| CFG-02 | TOML selects 30 and explicit environment selects 70; typed integers and correct source labels |
| CFG-03 | Limits 1/500 accepted; 0/501, bool TOML, missing explicit file and malformed selected text rejected |
| CFG-04 | Explicit local dotenv nonsecret value loads; no environment mutation; rejected outside development |
| CFG-05 | Production missing token rejects; synthetic token not emitted in safe output or expected error message |
| CFG-06 | Unknown app key, unapproved path, over-size config and malformed TOML rejected; job I/O never reached |
| CFG-07 | Clean documented setup, reviewed dependencies, actual collected/passed/failed counts and independent changed requirement |

**Operational documentation:** explain exact setup, configuration keys, allowed values, default/source policy, examples, how to check a source safely, how to repair bad settings, how to restart a local run, and whom to notify if a secret leaks. Never include the actual secret or full environment. A README is not proof the program works.

**Deliverables:** source, test plan mapping all IDs to cases, actual test logs, sanitized input fixtures, config schema and a short decision record (context, alternatives, chosen policy, consequences, limitations, revisit trigger). Keep code and evidence separate from the lesson. Submit the project only after all critical acceptance cases pass; if blocked, record the reason and do not mark completed.

## 14. Industry applications and downstream learning

| Discipline | Practical transfer |
|---|---|
| Software/backend engineering | Bind permitted service modes and ports to validated settings at startup; inject dependencies rather than embed endpoints |
| Data engineering | Select approved dataset locations and batch sizes, enforce environment-specific resource budgets, document reproducible job configuration |
| DevOps/SRE/platform | Deliver deployment configuration and secret references through controlled mechanisms, diagnose misconfiguration without leaking credentials |
| ML engineering | Select approved model artifact identity, inference batch size and feature schema version; configuration alone does not validate artifact trust or model behavior |
| MLOps | Record nonsecret run configuration, model/version references and dataset identifiers for reproducibility |
| Generative AI/LLM engineering | Configure provider, token budget and timeout policy through validated contracts; no plaintext API keys in code or examples |
| AI agents | Restrict tool allowlists, operation budgets and environment-dependent policies; configuration is not a substitute for authorization or sandboxing |
| AI infrastructure | Specify bounded concurrency, resource profiles and routing choices; actual allocation, cost control and distributed guarantees belong to later disciplines |

The upcoming validation/error lesson uses `ConfigError` as an input boundary. File 12 adds explicit CLI merging, source policies and a fail-fast resource construction contract. Later logging, idempotency, safe writes and recovery build on trusted settings; they cannot repair an undefined configuration contract. M20 expands CLI and contract testing; later deployment and secret-management architecture are outside this lesson.

## 15. Knowledge assessment and independent defence

Answer in your own words before checking the lesson. Include a counterexample or an implementation detail for each answer.

1. Why is an operating-system environment variable not the same as a `.env` file? What causes Python to see its value?
2. Which choices should remain code-owned, and which should be externalized? Why?
3. Explain why `os.getenv("APP_LIMIT", "100")` does not replace an explicitly empty value.
4. What is the difference between TOML `limit = 25` and `limit = "25"`?
5. Why is `isinstance(True, int)` problematic for this contract?
6. Describe a scenario in which a higher-priority invalid value must cause failure instead of fallback.
7. Compare `load_dotenv` and `dotenv_values`. What does disabling interpolation change?
8. Why are environment variables and ignored dotenv files not automatically secure secret storage?
9. Does `@dataclass(frozen=True)` enforce annotations? Does `repr=False` hide a secret from all serialization?
10. Why does `Path("orders.csv")` not prove safe access to the intended file?
11. Why is the loader's injected mapping easier to test than configuration read at import time?
12. Name three risks that the existing tests do not establish protection against.

**No-AI defence:** from a blank file, implement a small required/optional setting parser with a boundary check and three tests. Explain every branch. Then have a reviewer supply a previously unseen invalid case (e.g. an unexpected type, boundary or missing-value combination) and demonstrate diagnosis and correction without changing the requirement. Do not use the guided solution as a substitute for the independent attempt.

## 16. Evidence and mastery gate

When AI is permitted for review after your independent attempt, ask it to identify contract mismatches, possible leaks, missing cases and uncertain API claims. Verify each claim using documentation or a focused test. Inspect the diff, including any test changes; reject deleted tests, broadened exception assertions that hide defects, mocks replacing actual parsing, secret-bearing output, fabricated package names and unsupported execution claims. Retain independently chosen holdout cases.

Use a private evidence record with these fields:

| Field | Record |
|---|---|
| Lesson / attempt | 18.01, date, learner, revision |
| Environment | OS, Python/interpreter version, pytest, python-dotenv, package provenance and relevant lint/type checker versions |
| Contract | Schema revision, allowed source rule, resource limit, trust assumptions |
| Test plan | IDs, independent expected results, actual results, rejected inputs and failure scenarios |
| Commands | Exact commands, collection count, pass/fail/skip count, sanitized outputs |
| Defect experiment | Failing test reason, change, restoration and full rerun |
| Independent work | Exercise deliverables, reviewer holdout outcome, own explanation |
| Safety | No real secrets, no unauthorized I/O, cleanup, no unintended artifacts |
| Open items | Unverified OS/tool behavior, known parser and filesystem limits, unresolved defects |
| Disposition | PASS / NEEDS REWORK / BLOCKED (learner evidence, not document status) |

**Mastery criteria (proposed lesson gate):** demonstrate all four configuration scenarios, rejection of malformed settings and missing required secret, safe nonsecret source report, no workload effects on rejection, all applicable guided and independent tests passing without weakened assertions, completed mini-project acceptance IDs, and independent defence of the schema, conversion and secret-handling limitations. If any critical case fails, reproduce it, revisit the relevant concept, fix and retest. If a required tool, prerequisite or reviewer is unavailable, record BLOCKED rather than assuming mastery. Follow the approved stage/module completion policy when available.

Clean up the temporary test fixtures via their fixtures and remove the scratch environment/files only when you no longer need them, after confirming the directory is yours. Retain sanitized evidence; do not delete unrelated files or system settings. Close disposable shell sessions to discard temporary environment modifications.

## 17. Key takeaways

Configuration is an operational contract. Environment values are text; dotenv files require an explicit loader; TOML values are typed but still require validation. Separate configuration acquisition from business logic. Choose meaningful defaults, make required values explicit, reject invalid overrides, keep secrets out of routine output, and demonstrate behavior using independent tests. The same source code should run predictably under different approved configurations without changing its safety invariants.

**Next scheduled lesson:** `03-validation-errors-and-exit-codes.md`. Do not advance until prerequisite gaps and the relevant mastery requirements have been addressed.
