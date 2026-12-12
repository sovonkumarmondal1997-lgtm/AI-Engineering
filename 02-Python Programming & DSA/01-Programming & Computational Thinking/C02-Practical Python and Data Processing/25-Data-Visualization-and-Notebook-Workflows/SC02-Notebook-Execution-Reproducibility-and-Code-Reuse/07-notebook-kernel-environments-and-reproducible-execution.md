# Notebook Kernel Environments and Reproducible Execution

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/`  
**Lesson:** 25.07 · Category position 81/88 · Module position 07/14  
**Study budget:** 4–6 focused hours, excluding dependency installation and prerequisite remediation.

## 1. Purpose, prerequisites and learning outcomes

In File 04 you learned that a notebook document and its executing kernel are different things. File 05 introduced parameterized execution and clean source notebooks. Neither a restart nor a successful automated run proves that the analysis used the intended Python environment. A different interpreter can import a different library version, read a different local file, or calculate a different value while displaying an apparently successful report.

This lesson establishes the environment contract needed to make notebook execution inspectable and repeatable. You will register a named kernel, identify its interpreter, check imported package origins, control its working directory, record exact input bytes and independently verify an analytical result from a clean kernel. You will then attempt to reconstruct an environment from a dependency specification. A failure to install or reproduce is evidence to investigate, not permission to claim success.

**Prerequisites:** Module 07 CSV, file paths and encoding; Module 08 imports, `venv`, pip and dependency versioning; Module 09 basic testing; Module 14 random and statistics; Module 25 File 01 plotting, File 04 notebook state and relevant reporting lessons. File 05's automation uses these skills, but Papermill and nbstripout are not needed for this lab. File 08 owns extraction of reusable notebook business logic. Do not advance into full packaging, container orchestration, GPU determinism or ML experiment tracking here.

Before beginning, explain without AI what a process is, what a Python interpreter does, how a relative path is resolved, how to import a module, and why a restarted kernel can expose an undefined variable. Use a terminal to run `python --version` and `python -m pip --version`. If these commands refer to an unexpected installation, revisit Module 08 before proceeding. Calculate 2/8 and 2600/7 by hand or with a calculator. Identify the difference between a package version and a Python version.

By the end, you should be able to:

- Explain how Jupyter discovers a kernelspec and starts a separate Python process.
- Create a dedicated environment and register a uniquely identified kernel from its interpreter.
- Verify interpreter, prefix, dependency versions and imported package locations from inside that kernel.
- Avoid global or misdirected package installation and distinguish notebook-server and kernel environments.
- Specify a working directory, use portable relative paths, and fingerprint deterministic input bytes.
- Control local pseudorandom state, compare known answers with appropriate tolerances, and record environmental differences.
- Execute reviewed notebooks from fresh kernels with explicit failure semantics and verify artifacts independently.
- Recreate an environment from a reviewed dependency specification or document the exact blocker.
- Diagnose version, path, import, registration and stale-state problems without weakening tests.

Progression: theory → predict → inspect → register → execute → verify → recreate → diagnose → independently modify → assess.

## 2. Jupyter architecture and the environment contract

Consider an engineer whose notebook imports Matplotlib successfully, but a teammate opening the same `.ipynb` gets `ModuleNotFoundError`. The source file is the same, but the executable process and its available libraries differ.

| Term | Practical meaning |
|---|---|
| Interpreter | Executable implementing Python and running the source code. |
| Environment | Interpreter configuration, installed distributions, import search paths and other runtime dependencies. |
| Virtual environment | A Python environment with its own prefix and package installation locations, generally using a base Python installation. |
| Jupyter frontend | Browser or editor interface presenting the notebook and sending execution requests. |
| Jupyter server | Service managing documents, sessions and kernel communication in a typical Notebook setup. |
| Kernel | Separate process interpreting code; for this lesson it is an IPython kernel running Python. |
| Kernelspec | Named launch configuration, typically a directory containing `kernel.json` and optional resources. |
| Distribution | Installable package with metadata, e.g. the distribution `ipython`. |
| Import package/module | Code resolved by Python at import time, e.g. `IPython`. Distribution and import names need not match. |
| Working directory | Process-relative base for filesystem paths, not necessarily the notebook file's directory. |
| Dependency specification | Declared package requirements, versions and possibly markers/hashes; a resolved environment may contain many more packages. |
| Manifest | Recorded identifiers of inputs, configuration, versions, commands and outputs. |

```text
Browser / notebook frontend
      | execution request                    notebook document (.ipynb)
      v                                          ^       |
Jupyter server / execution driver --------------+-------+ saved cells/outputs
      | finds kernelspec by machine name
      v
kernel.json (argv, display_name, language, optional env, metadata)
      | launch executable with connection information
      v
Python process (selected environment)
      | imports and executes cells, retains objects and state
      | reads relative paths using process cwd
      v
results / errors / rich MIME outputs -> frontend or saved executed notebook
```

The frontend and kernel communicate through Jupyter messaging; the server coordinates connections in typical local notebook usage. The driver in our headless lab uses `nbclient` and `jupyter-client` rather than a browser. A connection file normally supplies endpoint and authentication-related information to a kernel. It is not a data file and should not be published. Do not confuse the saved notebook metadata with a live process or with a dependency lock.

### 2.1 The server and kernel can have different dependencies

Suppose environment S runs the Jupyter server and environment K has the numerical analysis packages. The server may not have Matplotlib installed, yet a selected kernel from K can plot successfully. Conversely, installing Matplotlib into S does not ensure K can import it. An editor's terminal, notebook frontend and Python extension may each choose an environment differently. The authoritative observation for executing cells is what the running kernel reports.

A virtual environment is a dependency isolation mechanism, not a security sandbox. Notebook code can still access files, network services and processes that the kernel's OS account is authorized to access. Never execute an unfamiliar notebook to discover what it does. Review all source cells, metadata, dependencies, commands and data paths first.

### 2.2 Anatomy of a kernelspec

Illustrative `kernel.json` (path and optional flags vary by platform and IPython version):

```json
{
  "argv": ["/private/lab/.venv/bin/python", "-m", "ipykernel_launcher", "-f", "{connection_file}"],
  "display_name": "Python (C02 2507)",
  "language": "python"
}
```

The directory name `c02-2507` is a machine identifier used by drivers. `display_name` is a human-facing menu label and is not unique. `argv` is a list of launch arguments, not a command to run through a shell. Jupyter substitutes the connection-file placeholder when launching. `language` describes the language. Actual specs may have extra flags, metadata or an `env` mapping for environment variables. Register using the intended interpreter instead of hand-editing a path copied from another computer. Do not place secrets in a spec. Its executable and environment can affect all cells and it must be treated as executable configuration.

Multiple discovery locations may contain the same machine name; which spec is selected depends on Jupyter's search order and configuration. Use `jupyter kernelspec list --json` (from the relevant server environment) and inspect the resolved `resource_dir`, not just a friendly label. Do not delete system or another user's kernels. A spec can remain after a virtual environment was removed; restarting will not repair a missing interpreter. Moving an environment can break absolute paths embedded in scripts and specs. Recreate rather than copy the `.venv` directory.

## 3. Identify the actual interpreter and imports

### 3.1 Terminal vs kernel

Run this terminal diagnostic using the interpreter you intend to install into:

```shell
python --version
python -m pip --version
python -c "import sys; print(sys.executable); print(sys.prefix); print(sys.base_prefix)"
```

Then inspect the same information in a notebook code cell. The lab's first cell (Section 7) implements this along with package metadata and imported locations. Compare all three fields:

- `sys.executable` is the running interpreter's executable path (normally available for CPython here).
- `sys.prefix` identifies the active installation prefix, typically the virtual environment root in a venv.
- `sys.base_prefix` identifies the base installation. For the venv workflow in this lesson, differing prefix and base prefix is evidence of a virtual environment. This is not a universal detector of every kind of environment manager.

Do not use `Path(sys.executable).resolve()` as the only identity test: on POSIX, two venv executables may be symbolic links to the same base executable. Resolving both links can conceal the mismatch. Compare the intended prefix and the lexical absolute interpreter path. On Windows, account for path case and separators; avoid ambiguous aliases and use the same invocation path when registering and verifying. A `VIRTUAL_ENV` variable, shell prompt or `which python` alone does not establish the notebook's actual interpreter. Activation changes shell environment (especially PATH); it is not required when calling a venv executable directly.

### 3.2 Metadata version vs imported module

`importlib.metadata.version("matplotlib")` looks up installed distribution metadata; `matplotlib.__file__` identifies the module loaded by Python. These answer different questions. Python searches locations in `sys.path`; a local file named `matplotlib.py` or a stray `PYTHONPATH` can change import resolution. Inspect the import origin as well as the distribution version. A namespace package may not have a normal `__file__`; our checker is intentionally for three ordinary packages. Editable installs and shared libraries may legitimately live outside a prefix, but then they require explicit provenance and a different policy. For our strict lab, external imports are rejected.

Do not indiscriminately print environment variables, full `sys.path`, credentials, private directories or pip configuration in a shareable notebook. Even interpreter paths and package lists can reveal user names, host layout or internal package names. Keep diagnostic artifacts private, sanitize a separate copy before sharing and document what was removed. Source review is still required after removing outputs.

### 3.3 Direct and transitive dependencies

A direct dependency is one you select, such as `ipykernel`, `nbclient` or `matplotlib`. A transitive dependency is required by another package, such as a messaging or numerical package. The resolver chooses compatible releases using version requirements, Python support, platform markers and available distributions. An installed distribution version is not necessarily the same as the package import name or the Python interpreter version.

A requirements file with `matplotlib==3.10.8` fixes one distribution release, not the Python executable, wheel hash, dependencies, operating-system libraries or fonts. `pip freeze --all` records what is installed (including tools normally excluded by default), not a solved portable lockfile. A lockfile or reviewed full pinned requirements can specify much more; even these may be platform-specific. Module 08 and Module 22 own detailed lock, wheel and release management. `pip check` checks installed distribution dependency metadata for compatibility; it does not prove imports, numerical behavior, security or source provenance.

## 4. Guided environment setup and kernel registration

Work in a new private learner-owned directory `lab-2507`, not the curriculum source tree or an existing repository. The commands below are intended to run locally with an approved package source and supported Python 3.13 installation. Network access is needed for package downloads unless you have an approved local wheelhouse. No paid service, real data, elevated privileges or remote server is needed. If an installation fails, record the exact reason and stop the affected gate; do not install globally, disable TLS verification or replace package names blindly.

### 4.1 Create a venv and select it explicitly

Linux/macOS (POSIX shell):

```shell
mkdir lab-2507
cd lab-2507
python3.13 -m venv .venv
.venv/bin/python --version
.venv/bin/python -m pip --version
```

Windows PowerShell (assuming the Windows Python launcher is installed):

```powershell
mkdir lab-2507
cd lab-2507
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
```

Create the environment only in the newly created private directory. Use the appropriate executable for the rest of the commands. In the POSIX examples below replace `.venv/bin/python` with `.\.venv\Scripts\python.exe` on PowerShell; no activation is needed. If using an already activated environment, `python` can be used after checking it is the intended interpreter. The version 3.13 is the course baseline, not a claim about the newest version.

Create `requirements.in` containing the following direct pins. These versions are a selected teaching configuration; verify support for your platform before installing. You may select another approved compatible version set if you record it and repeat verification. The optional browser frontend is deliberately not a requirement of the headless lab.

```text
ipykernel==7.2.0
ipython==9.14.0
jupyter-client==8.8.0
nbclient==0.10.4
nbformat==5.10.4
matplotlib==3.10.8
```

```shell
.venv/bin/python -m pip install -r requirements.in
.venv/bin/python -m pip check
.venv/bin/python -m pip freeze --all > requirements.snapshot.txt
```

Do not continue as if the environment is healthy when `pip check` reports a conflict. Resolve in a clean environment or record a blocker. Review `requirements.snapshot.txt` privately: editable installations, direct URLs, local paths and platform-specific packages may make it unsuitable for redistribution or recreation. The snapshot can reveal confidential locations or repository information. A full dependency specification used for recreation must be reviewed, approved and portable to the intended target or explicitly limited to a platform. Record the package source policy, Python patch version, OS/architecture and dependency tool version. For approved artifact hashes, use the package manager's hash-checking mode with a fully specified set and compatible wheels; do not invent hashes. Avoid unreviewed packages and instructions from random notebook cells.

### 4.2 Register a private kernelspec

Our lab uses a private prefix instead of modifying your user-wide Jupyter registry. The command installs the spec using the selected interpreter; it does **not** install `ipykernel` into another environment.

```shell
.venv/bin/python -m ipykernel install --prefix .kernel-registry --name c02-2507 --display-name "Python (C02 2507)"
```

The resulting directory is `.kernel-registry/share/jupyter/kernels/c02-2507/`. Inspect `kernel.json` in a text editor. A warning that a custom prefix is outside the normal discovery paths is possible; it is expected until you explicitly add this private directory to the search path. The headless verifier sets `JUPYTER_PATH` for its own process and children and validates the resolved spec location. It does not alter global configuration. Use only the spec you just registered and reviewed. Run the verifier from the same intended environment as the kernel for this exercise. In other architectures a driver may use a different interpreter; then compare kernel details against the intended kernel specification rather than assuming driver equality.

For optional browser-based practice, install a compatible approved Notebook 7 frontend in a dedicated environment (it may be the same environment for a beginner). If installing into the lab venv, take the reviewed snapshot **after** that change and rerun `pip check` and the lab. In the terminal that starts the server, make the private spec discoverable:

```shell
export JUPYTER_PATH="$PWD/.kernel-registry/share/jupyter"
.venv/bin/python -m notebook
```

PowerShell equivalent:

```powershell
$env:JUPYTER_PATH = (Join-Path (Get-Location).Path '.kernel-registry/share/jupyter')
.\.venv\Scripts\python.exe -m notebook
```

Use the local authenticated server only; do not expose it on a public interface, disable authentication or share a token-bearing URL. Choose the menu action to change/select the kernel, then select `Python (C02 2507)`. UI labels vary by version/editor. Restart and run all after inspecting the notebook. Stop your own server when finished. The headless workflow below requires no browser or server. An existing already-running server may not inherit new environment variables from a terminal; restart that server deliberately or configure its environment through the approved setup.

### 4.3 Installing into a notebook environment

Prefer explicit terminal installation using the intended interpreter and restart the kernel afterward. In an IPython kernel, `%pip` runs pip in the current kernel environment; this is an IPython magic, not Python syntax. `!pip` invokes a shell command and may resolve a different installation through PATH. Neither should be a hidden step buried inside analysis cells. A package install changes state and can leave imported modules from the prior version in memory; restarting is necessary to test the new state. Avoid `sys.path.append` workarounds that make source depend on an undocumented directory. If the chosen kernel is wrong, correct kernel selection, not the imports.

## 5. Working directory, deterministic inputs and output paths

A relative path such as `Path("data/full.csv")` is interpreted using `Path.cwd()` at the time of access. A notebook saved in `analysis/` might be executed from a project root, a notebook directory or an explicitly configured driver working directory. A different directory could contain another file of the same name, so a successful read is not proof of the correct input. Avoid hardcoding `/home/alice/...`, `C:\\Users\\...` or relying on `__file__` in a notebook (there is no general notebook `__file__` contract). Keep a documented project root and explicitly select it at execution. Relative data paths plus a manifest make the project more portable, not automatically safe.

```text
lab-2507/                    <-- required execution root
├── requirements.in
├── requirements.snapshot.txt
├── .venv/                   <-- generated locally, not copied or committed
├── .kernel-registry/        <-- generated machine-specific launch config
├── make_lab.py
├── verify_run.py
├── test_verifier.py
├── report.ipynb             <-- reviewed clean source
├── data/full.csv            <-- synthetic fixture
└── runs/                    <-- private evidence; unique directory per run
    ├── first/
    │   ├── executed.ipynb
    │   └── evidence.json
    └── second/
        ├── executed.ipynb
        └── evidence.json
```

This is a scratch lab layout, not an amendment to the original roadmap. In a real project use the approved repository policy and validated path contracts. The lab assumes a private directory with no concurrent malicious modifications and small trusted source/fixture files. It does not defend against adversarial symlink swaps or arbitrary notebook execution. Do not pass untrusted paths or notebook source to a kernel. A SHA-256 digest identifies bytes, not truth, authorization or safety; identical hashes for a controlled fixture establish that the expected bytes were processed, not that the source was trustworthy. Record and validate bytes before running, compare after running, and keep input immutable during the run. A concurrent change followed by restoration could defeat before/after checks; the lab is not a race-free filesystem security boundary.

The fixture is UTF-8 with LF line endings. The builder writes it explicitly without newline translation. Changing LF to CRLF changes the hash even when the CSV rows mean the same thing. Preserve the fixture bytes when comparing runs; decide deliberately whether your real contract is byte equality or semantic equality after canonicalization. A spreadsheet editor may reorder, reformat or recode data without you noticing.

### 5.1 Establish a known-answer oracle

The eight-attempt dataset from the preceding lessons is unchanged. It represents individual attempts, not unique customers or requests. Service A/B are synthetic labels. There are six accepted, two rejected, and seven measured latencies. One missing latency is not zero. The report's analytical contract is:

| Metric | Definition | Expected |
|---|---|---:|
| Total | Number of validated attempts | 8 |
| Accepted | Count of accepted outcomes | 6 |
| Rejected | Total minus accepted | 2 |
| Rejection rate | Rejected divided by total attempts | 0.25 |
| Measured latency count | Count of nonmissing latencies | 7 |
| Mean latency (ms) | Sum of measured latencies / their count | 2600/7 ≈ 371.4285714286 |

Compute the sum independently: 100 + 200 + 200 + 300 + 400 + 500 + 900 = 2600. If the total is zero, reject rate is undefined (`None`), not zero. In this lab the full fixture bytes are pinned; an empty or changed fixture deliberately fails the full-fixture acceptance test. Extending the checker to additional fixtures requires independent expected metrics and hashes, as in File 05. A rate of 2/6 = 0.333... is wrong for this denominator. The bar chart shows attempt counts, not rates; count axis begins at zero and values are directly labeled.

## 6. Reproducibility, randomness and numerical comparisons

Use these working definitions rather than treating all results as either reproducible or not:

| Property | Evidence required in this lesson |
|---|---|
| Clean-kernel execution | New kernel process, all reviewed cells execute in dependency order without errors. |
| Repeatability in the same environment | Two runs with same reviewed source/input and selected dependencies give the required same analytical results. |
| Environment recreation | New venv from approved dependency specification, correct kernel registration and independent execution. |
| Numerical reproducibility | Metrics match exact integer/count contracts and justified float tolerances across the declared environments. |
| Byte-identical artifacts | Exact bytes/hash match; stricter than equal numbers and not required for independently executed notebooks here. |
| Determinism | Under defined inputs and relevant state, the computation produces the defined same result. |

A fresh kernel does not recreate dependencies. A recreated environment does not guarantee same OS, fonts, locale, timezone or hardware. An exported PNG may change because of font rasterization or library implementation. A notebook can contain fresh execution timestamps, metadata, cell IDs or output serialization differences. Compare the declared scientific/engineering result; compare artifact hashes to detect tampering within a run, not demand equal hashes across runs unless byte-level determinism is specifically required. Record actual differences. Do not use tolerances for integer counts, status codes, IDs or hashes. Floating-point comparison should use explicit relative and absolute tolerances suited to the calculation. A loose tolerance chosen after seeing a discrepancy is not an independent test.

### 6.1 Pseudorandom state

A seed initializes a pseudorandom generator. The lab creates `rng = random.Random(42)` rather than modifying the global generator. Three calls to `rng.random()` using the compatible seeder produce the known values 0.6394267984578837, 0.025010755222666936 and 0.27502931836911926 on our selected Python baseline. Reexecuting only the draw cell with an existing generator advances its state; recreating the generator from the same seed resets it. These values are not cryptographically secure; do not use this generator for secrets. Python documents reproducibility conditions for `random()` with a compatible seeder, but not identical results for every method, library, implementation and platform forever.

A NumPy generator, a deep learning library, distributed workers and GPU kernels each have their own state or nondeterministic behavior. Setting Python's seed does not seed everything else. Later ML modules own framework-specific controls. Data order, parallel reduction order, floating-point representation, fused operations and hardware libraries can alter numeric results. A fixed seed also does not pin input data. Explicitly document seed, algorithm/library, sampling population/order, versions and tolerance. Use sorted inputs or stable ordering where required; do not rely on unordered collection iteration for a meaningful experimental order. Avoid claims of universal reproducibility.

### 6.2 Example reasoning about tolerance

`math.isclose(a, b, rel_tol=1e-12, abs_tol=1e-12)` accepts a difference no larger than the larger of the specified absolute tolerance and the relative tolerance multiplied by the larger absolute magnitude. For a mean near 371.43, a relative tolerance of 1e-12 allows about 3.7e-10 ms, appropriate for this small fixed integer-sum example. In a real experiment, tolerance must come from domain precision and numerical analysis, not copy-paste. Near zero the absolute tolerance matters. `NaN` is not close to anything; missing values should be explicit and handled separately. The seed check uses a stricter absolute tolerance for these specified draws. The checker also verifies exact metric types so Boolean values cannot pass as counts merely because Python treats booleans as integer-like.

## 7. Complete practical lab: inspect, run and verify

Save the next three code blocks as the named Python files in the new `lab-2507` directory. The builder writes a clean notebook and fixture; the verifier selects a trusted local registered kernel and creates a separate run directory; the tests inspect independent saved results and challenge the verifier. The scripts are scoped to this synthetic dataset, not a generic untrusted notebook service. Read the notebook source before execution. The builder refuses to overwrite an existing lab's data/source. For another attempt, use a new private directory or preserve the old output and choose a different unique run ID. If a setup fails halfway, inspect rather than delete unrelated files.

### 7.1 `make_lab.py` — create a reviewed source notebook

The notebook is generated with `nbformat` so it can be executed without a browser. `new_notebook` and `new_code_cell` construct an in-memory notebook; `validate` checks its format, not the code's correctness or safety. The strings below are code cell source. In the first cell we inspect interpreter and dependency identity before processing the fixture; in the second we validate bounded inputs. The fourth cell renders PNG via Agg to a buffer and closes the figure even on ordinary failure. Explicit display makes the output independent of implicit backend-specific notebook display. The fifth emits one structured marker that a verifier reads from the saved outputs.

```python
from pathlib import Path
import nbformat as nbf

FIXTURE = """id,day,service,outcome,size_kib,latency_ms
r1,1,A,accepted,1,100
r2,1,B,rejected,2,200
r3,2,A,accepted,2,200
r4,2,B,accepted,3,300
r5,4,A,rejected,4,400
r6,4,B,accepted,5,500
r7,5,A,accepted,6,900
r8,5,B,accepted,7,
"""
ENV = '''import sys, platform, json, hashlib, csv, io, re, random
from pathlib import Path
from importlib.metadata import version
from statistics import mean
import ipykernel, IPython, matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

modules = {"ipykernel": ipykernel, "ipython": IPython,
           "matplotlib": matplotlib}
environment = {
    "python": platform.python_version(),
    "implementation": platform.python_implementation(),
    "platform": platform.platform(),
    "machine": platform.machine(),
    "executable": sys.executable,
    "prefix": sys.prefix,
    "base_prefix": sys.base_prefix,
    "cwd": str(Path.cwd()),
    "packages": {name: version(name) for name in modules},
    "origins": {name: str(Path(mod.__file__).resolve())
                for name, mod in modules.items()},
}'''
LOAD = '''path = Path("data/full.csv")
with path.open("rb") as f:
    raw = f.read(65537)
if len(raw) > 65536:
    raise ValueError("fixture exceeds 64 KiB")
source_hash = hashlib.sha256(raw).hexdigest()
reader = csv.DictReader(io.StringIO(raw.decode("utf-8"), newline=""), strict=True)
if reader.fieldnames != ["id", "day", "service", "outcome", "size_kib", "latency_ms"]:
    raise ValueError("unexpected header")

def bounded_int(text, low, high):
    if not isinstance(text, str) or not re.fullmatch(r"[0-9]{1,5}", text):
        raise ValueError("invalid numeric field")
    value = int(text)
    if not low <= value <= high:
        raise ValueError("numeric field out of range")
    return value

rows, seen = [], set()
for row in reader:
    if len(rows) >= 1000 or None in row or None in row.values():
        raise ValueError("row limit or invalid field count")
    rid = row["id"]
    if not re.fullmatch(r"r[1-9][0-9]{0,3}", rid) or rid in seen:
        raise ValueError("invalid or duplicate id")
    if row["service"] not in {"A", "B"} or row["outcome"] not in {"accepted", "rejected"}:
        raise ValueError("unknown service or outcome")
    bounded_int(row["day"], 1, 5)
    bounded_int(row["size_kib"], 1, 10000)
    latency = None if row["latency_ms"] == "" else bounded_int(row["latency_ms"], 0, 10000)
    seen.add(rid)
    rows.append((row["outcome"], latency))'''
CALCULATE = '''total = len(rows)
accepted = sum(outcome == "accepted" for outcome, _ in rows)
rejected = total - accepted
latencies = [latency for _, latency in rows if latency is not None]
metrics = {"total": total, "accepted": accepted, "rejected": rejected,
           "reject_rate": rejected / total if total else None,
           "latency_count": len(latencies),
           "mean_latency_ms": mean(latencies) if latencies else None}
seed = 42
rng = random.Random(seed)
draws = [rng.random() for _ in range(3)]'''
PLOT = '''from IPython.display import display, Image
buffer = io.BytesIO()
fig, ax = plt.subplots(figsize=(5, 3), layout="constrained")
try:
    bars = ax.bar(["Accepted", "Rejected"], [accepted, rejected],
                  color=["#286F9E", "#AD5932"])
    ax.bar_label(bars, padding=3)
    ax.set(title="Synthetic processing outcomes", ylabel="Attempts",
           ylim=(0, max(1, accepted, rejected) + 1))
    from matplotlib.ticker import MaxNLocator
    ax.yaxis.set_major_locator(MaxNLocator(integer=True))
    fig.savefig(buffer, format="png", dpi=120)
    display(Image(data=buffer.getvalue()))
finally:
    plt.close(fig)
    buffer.close()'''
REPORT = '''print("EVIDENCE:" + json.dumps({"environment": environment,
      "input_sha256": source_hash, "metrics": metrics,
      "seed": seed, "draws": draws, "open_figures": plt.get_fignums()},
      sort_keys=True, allow_nan=False))'''

def main():
    Path("data").mkdir()  # new private lab only
    with Path("data/full.csv").open("x", encoding="utf-8", newline="") as f:
        f.write(FIXTURE)
    nb = nbf.v4.new_notebook(cells=[
        nbf.v4.new_markdown_cell("# Reproduce the synthetic quality report"),
        *[nbf.v4.new_code_cell(src) for src in (ENV, LOAD, CALCULATE, PLOT, REPORT)],
    ])
    nbf.validate(nb)
    with Path("report.ipynb").open("x", encoding="utf-8") as f:
        nbf.write(nb, f)

if __name__ == "__main__":
    main()
```

### 7.2 `verify_run.py` — independent headless execution and evidence

The driver uses `KernelSpecManager` to locate the machine name, then checks the expected private location and executable. `NotebookClient` runs code cells with `kernel_name`, `timeout`, `startup_timeout` and `resources.metadata.path` (the execution directory). The default code-error policy is reinforced by `allow_errors=False`; the clean-source check rejects code-cell tags for this particular lab, avoiding error-permitting or skip tags. The driver is executed from the intended venv, and this specific contract requires the driver and kernel to match. This is a deliberate teaching constraint, not a Jupyter architectural requirement.

The notebook reports environment information and analytical data. The verifier independently checks the expected fixture hash, output marker, execution counts, package versions, imported origins, working directory and known metrics. `require` raises explicit `ValueError`; unlike an `assert`, the check remains active in optimized host Python. We use `hashlib.file_digest` on small private inputs (Python 3.11+). The notebook limits raw fixture reading to 64 KiB and at most 1000 rows. The driver hashes the trusted local artifacts by streaming them; the lab is not a general file-size enforcing or adversarial input sandbox.

`--allow-external` is for a deliberately labeled diagnostic only, not an acceptance bypass. It lets a learner observe correct values from an environment borrowing packages while marking the run `diagnostic_external_imports`. A normal `verified_run` establishes the observed scoped checks, not complete environment cleanliness, fresh recreation or production suitability. A failed run may leave an incomplete directory. It is successful only when the command exits zero **and** the evidence has the expected status and validates. There is no crash-atomic publishing guarantee; do not interpret file existence alone as success. Paths and imported package details are private diagnostic output.

```python
import argparse
import hashlib
import json
import math
import os
import platform
import sys
from importlib.metadata import version
from pathlib import Path

import nbformat
from nbclient import NotebookClient
from jupyter_client.kernelspec import KernelSpecManager

EXPECTED = {"total": 8, "accepted": 6, "rejected": 2,
            "reject_rate": 0.25, "latency_count": 7,
            "mean_latency_ms": 2600 / 7}
EXPECTED_INPUT_SHA256 = "3068ee0e0554b6707fca402184e2ad5aa404caf2e02a80f411e8c57b28f4c53f"
DRAWS = [0.6394267984578837, 0.025010755222666936, 0.27502931836911926]
PACKAGES = ("ipykernel", "ipython", "matplotlib")

def require(condition, message):
    if not condition:
        raise ValueError(message)

def digest(path):
    with path.open("rb") as f:
        return hashlib.file_digest(f, "sha256").hexdigest()

def path_key(path):
    # Do not resolve executable symlinks: distinct venvs can target the same binary.
    return os.path.normcase(os.path.abspath(path))

def verify_evidence(result, prefix, executable, root, input_hash, *, allow_external=False):
    env = result["environment"]
    require(path_key(env["prefix"]) == path_key(prefix), "wrong kernel prefix")
    require(path_key(env["executable"]) == path_key(executable), "wrong kernel executable")
    require(path_key(env["cwd"]) == path_key(root), "wrong working directory")
    require(env["python"] == platform.python_version(), "wrong Python version")
    require(env["implementation"] == platform.python_implementation(), "wrong implementation")
    require(env["packages"] == {p: version(p) for p in PACKAGES}, "package version mismatch")
    require(set(env["origins"]) == set(PACKAGES), "missing package origins")
    external = sorted(p for p, origin in env["origins"].items()
                      if not Path(origin).resolve().is_relative_to(prefix.resolve()))
    require(allow_external or not external, "package imported outside intended prefix")
    require(result["input_sha256"] == input_hash, "input hash mismatch")
    require(set(result["metrics"]) == set(EXPECTED), "wrong metric fields")
    for key, expected in EXPECTED.items():
        actual = result["metrics"][key]
        require(type(actual) is type(expected), f"wrong metric type: {key}")
        matches = (actual == expected if type(expected) is int else
                   math.isclose(actual, expected, rel_tol=1e-12, abs_tol=1e-12))
        require(matches, f"incorrect metric: {key}")
    require(result["seed"] == 42 and len(result["draws"]) == 3, "seed or draw count mismatch")
    require(all(math.isclose(a, b, rel_tol=0, abs_tol=1e-15)
                for a, b in zip(result["draws"], DRAWS)), "random sequence mismatch")
    require(result["open_figures"] == [], "figure not closed")
    return external

def extract_evidence(nb):
    lines = []
    png_count = 0
    for cell in nb.cells:
        if cell.cell_type != "code":
            continue
        require(cell.execution_count is not None, "unexecuted code cell")
        for output in cell.outputs:
            require(output.output_type != "error", "notebook contains an error")
            if output.output_type == "stream" and output.name == "stdout":
                lines.extend(line[9:] for line in output.text.splitlines()
                             if line.startswith("EVIDENCE:"))
            if output.output_type in {"display_data", "execute_result"}:
                png_count += int("image/png" in output.data)
    require(len(lines) == 1 and png_count == 1, "missing or duplicate evidence/plot")
    return json.loads(lines[0])

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--prefix", required=True, type=Path)
    parser.add_argument("--registry", required=True, type=Path)
    parser.add_argument("--run", required=True)
    parser.add_argument("--allow-external", action="store_true",
                        help="diagnostic only: external imports mean isolation is unverified")
    args = parser.parse_args()
    prefix = args.prefix.absolute()
    root = Path.cwd()
    require(prefix.is_dir() and path_key(sys.prefix) == path_key(prefix), "driver is not intended venv")
    require(sys.prefix != sys.base_prefix, "driver is not a venv")
    require(args.run.isascii() and 1 <= len(args.run) <= 40 and
            all(c.isalnum() or c in "-_" for c in args.run), "invalid run ID")
    registry = args.registry.absolute() / "share" / "jupyter"
    os.environ["JUPYTER_PATH"] = str(registry)
    ksm = KernelSpecManager()
    spec = ksm.get_kernel_spec("c02-2507")
    require(Path(spec.resource_dir).resolve() == (registry / "kernels/c02-2507").resolve(),
            "unexpected kernelspec location")
    require(path_key(spec.argv[0]) == path_key(sys.executable), "wrong kernelspec interpreter")
    source = root / "report.ipynb"
    fixture = root / "data/full.csv"
    source_hash, input_hash = digest(source), digest(fixture)
    require(input_hash == EXPECTED_INPUT_SHA256, "unexpected fixture bytes")
    nb = nbformat.read(source, as_version=4)
    nbformat.validate(nb)
    require(all(not c.outputs and c.execution_count is None and
                not c.metadata.get("tags") for c in nb.cells if c.cell_type == "code"),
            "source must be clean and have no execution-control tags")
    run = root / "runs" / args.run
    run.mkdir(parents=True, exist_ok=False)
    # An incomplete directory is not success. Exceptions propagate to a nonzero exit.
    NotebookClient(nb, kernel_name="c02-2507", timeout=60, startup_timeout=60,
                   allow_errors=False, resources={"metadata": {"path": str(root)}}).execute()
    result = extract_evidence(nb)
    external = verify_evidence(result, prefix, sys.executable, root, input_hash,
                               allow_external=args.allow_external)
    require(digest(source) == source_hash and digest(fixture) == input_hash,
            "source or fixture changed during execution")
    with (run / "executed.ipynb").open("x", encoding="utf-8") as f:
        nbformat.write(nb, f)
    report = {"status": "diagnostic_external_imports" if external else "verified_run",
              "source_sha256": source_hash, "input_sha256": input_hash,
              "kernel_name": "c02-2507", "kernel_argv": spec.argv,
              "driver_python": platform.python_version(),
              "driver_executable": sys.executable,
              "driver_packages": {p: version(p) for p in ("nbclient", "nbformat", "jupyter-client")},
              "external_imports": external, "evidence": result,
              "executed_sha256": digest(run / "executed.ipynb")}
    with (run / "evidence.json").open("x", encoding="utf-8") as f:
        json.dump(report, f, indent=2, sort_keys=True, allow_nan=False)
        f.write("\n")
    print(report["status"], args.run)

if __name__ == "__main__":
    main()
```

### 7.3 `test_verifier.py` — regressions and negative checks

This test script runs after the two successful `first` and `second` runs. It checks the actual recorded artifacts and challenges selected verification logic by altering copies of evidence. Mutation of recorded evidence tests the checker; it is not a substitute for executing a broken notebook, which you will do in Section 9. The assertions in `unittest` are test methods, not security validation in application code. Keep the positive and negative cases. If a failure occurs, diagnose it; do not change the test oracle to make incorrect output pass.

```python
import copy
import json
import sys
import unittest
from pathlib import Path

import nbformat
from verify_run import (EXPECTED_INPUT_SHA256, digest, extract_evidence,
                        verify_evidence)

class VerificationTests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.root = Path.cwd()
        cls.first = json.loads(Path("runs/first/evidence.json").read_text(encoding="utf-8"))
        cls.second = json.loads(Path("runs/second/evidence.json").read_text(encoding="utf-8"))
        cls.result = cls.first["evidence"]
        cls.nb = nbformat.read("runs/first/executed.ipynb", as_version=4)

    def verify(self, result):
        return verify_evidence(result, Path(sys.prefix), sys.executable,
                               self.root, EXPECTED_INPUT_SHA256)

    def test_valid(self):
        self.assertEqual(self.verify(self.result), [])

    def test_repeat(self):
        for key in ("metrics", "seed", "draws", "input_sha256"):
            self.assertEqual(self.first["evidence"][key], self.second["evidence"][key])
        self.assertEqual(self.first["source_sha256"], self.second["source_sha256"])
        self.assertEqual(self.first["evidence"]["environment"]["packages"],
                         self.second["evidence"]["environment"]["packages"])
        for run, report in (("first", self.first), ("second", self.second)):
            self.assertEqual(report["status"], "verified_run")
            self.assertEqual(report["executed_sha256"], digest(Path(f"runs/{run}/executed.ipynb")))
        self.assertEqual(self.first["source_sha256"], digest(Path("report.ipynb")))
        self.assertEqual(digest(Path("data/full.csv")), EXPECTED_INPUT_SHA256)

    def test_wrong_prefix(self):
        result = copy.deepcopy(self.result)
        result["environment"]["prefix"] = str(self.root / "not-the-venv")
        with self.assertRaisesRegex(ValueError, "wrong kernel prefix"):
            self.verify(result)

    def test_wrong_executable(self):
        result = copy.deepcopy(self.result)
        result["environment"]["executable"] = str(self.root / "other-python")
        with self.assertRaisesRegex(ValueError, "wrong kernel executable"):
            self.verify(result)

    def test_wrong_cwd(self):
        result = copy.deepcopy(self.result)
        result["environment"]["cwd"] = str(self.root / "different")
        with self.assertRaisesRegex(ValueError, "wrong working directory"):
            self.verify(result)

    def test_version_drift(self):
        result = copy.deepcopy(self.result)
        result["environment"]["packages"]["matplotlib"] = "0.0.0"
        with self.assertRaisesRegex(ValueError, "package version mismatch"):
            self.verify(result)

    def test_external_import(self):
        result = copy.deepcopy(self.result)
        result["environment"]["origins"]["matplotlib"] = str(self.root / "foreign.py")
        with self.assertRaisesRegex(ValueError, "package imported outside intended prefix"):
            self.verify(result)
        self.assertEqual(verify_evidence(result, Path(sys.prefix), sys.executable,
                         self.root, EXPECTED_INPUT_SHA256, allow_external=True), ["matplotlib"])

    def test_input_drift(self):
        result = copy.deepcopy(self.result)
        result["input_sha256"] = "0" * 64
        with self.assertRaisesRegex(ValueError, "input hash mismatch"):
            self.verify(result)

    def test_wrong_rate(self):
        result = copy.deepcopy(self.result)
        result["metrics"]["reject_rate"] = 2 / 6
        with self.assertRaisesRegex(ValueError, "incorrect metric: reject_rate"):
            self.verify(result)

    def test_seed_drift(self):
        result = copy.deepcopy(self.result)
        result["draws"][0] = 0.1
        with self.assertRaisesRegex(ValueError, "random sequence mismatch"):
            self.verify(result)

    def test_unexecuted_cell(self):
        nb = copy.deepcopy(self.nb)
        next(c for c in nb.cells if c.cell_type == "code").execution_count = None
        with self.assertRaisesRegex(ValueError, "unexecuted code cell"):
            extract_evidence(nb)

    def test_saved_error(self):
        nb = copy.deepcopy(self.nb)
        cell = next(c for c in nb.cells if c.cell_type == "code")
        cell.outputs.append(nbformat.v4.new_output("error", ename="ValueError",
                                                  evalue="synthetic", traceback=[]))
        with self.assertRaisesRegex(ValueError, "notebook contains an error"):
            extract_evidence(nb)

    def test_figure_leak(self):
        result = copy.deepcopy(self.result)
        result["open_figures"] = [1]
        with self.assertRaisesRegex(ValueError, "figure not closed"):
            self.verify(result)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

## 8. Execute the lab and inspect evidence

### 8.1 Run the two fresh-kernel executions

From `lab-2507` after successful setup, save the scripts and run the following POSIX commands. On PowerShell use the equivalent venv executable from Section 4.1. The relative arguments are resolved against the lab root. Do not run the builder again in the same directory after it succeeds.

```shell
.venv/bin/python make_lab.py
.venv/bin/python verify_run.py --prefix .venv --registry .kernel-registry --run first
.venv/bin/python verify_run.py --prefix .venv --registry .kernel-registry --run second
.venv/bin/python test_verifier.py
.venv/bin/python -O test_verifier.py
```

Expected success messages: `verified_run first` and `verified_run second`, followed by thirteen passing tests in each host Python mode. Your actual execution is the evidence; if dependencies cannot be installed or kernel startup fails, record blocked rather than copying the expected transcript. The `-O` tests exercise host checker behavior, not optimized notebook kernels. If a kernel needs special flags, the kernelspec must explicitly configure them and the configuration must be verified; that is beyond this lab.

### 8.2 Trace execution

| Phase | What changes | Independent check |
|---|---|---|
| Build | Creates clean report and fixed fixture | Notebook format, no execution state, fixture hash |
| Resolve | Finds `c02-2507` spec and launch arguments | Correct resource directory, intended interpreter |
| Launch | New kernel executes cells | Prefix, executable, Python version, packages, origins |
| Read | Bytes are decoded and parsed | SHA-256, schema, range and row checks |
| Calculate | Counts, rate, latency mean and seeded draws | Known answers independent of calculation implementation |
| Render | PNG created, figure closed | One PNG MIME output, open figure list empty |
| Persist | Saves executed notebook and evidence JSON | Source and fixture unchanged; output hash |
| Compare | Reads two results, then injects bad evidence | Thirteen automated checks; wrong values rejected |

Open the executed notebook as a document without re-running it just to inspect results. Look at each cell's execution count and the final `EVIDENCE:` JSON. The counts should be sequential for this simple fresh execution; non-null counts alone are not conclusive proof of correct execution. The verifier also uses explicit driver execution, error checks and a known-answer oracle. Inspect the rendered chart: bars at 6 and 2, zero-based count axis with integer ticks and direct labels. Compare with the independent metrics. The seed draws should match the stated values. `evidence.json` contains driver and kernel identity, selected package versions/origins, source and fixture hashes, executed notebook hash, seed and metrics. Preserve the command, exit status and approved dependency snapshot separately. Verify `status` before interpreting a report. Do not share raw absolute paths or internal package URLs publicly.

Two runs should agree in metrics, seed draws, source hash and fixture hash. Execution metadata or artifact bytes can differ; no claim of byte-for-byte identity across environments is necessary. `test_repeat` checks that each run's recorded output digest matches its own file, and compares the semantic fields. A source hash identifies an exact notebook document, including its generated cell IDs. For recreation use the same reviewed source notebook and same input bytes; do not regenerate the notebook and expect identical document hashes because new cell IDs can differ.

## 9. Recreate the dependency environment and diagnose failure

### 9.1 Recreate from a reviewed specification

Do this after the previous environment is healthy and after recording its exact Python version and reviewing the snapshot. Keep the original environment; never replace it as part of the experiment. In a new sibling venv inside the private lab, install from the reviewed snapshot (or an approved platform-specific fully pinned dependency set). If resolution fails due to an unavailable package, incompatible wheel, private path or unsupported Python, stop and document it. Do not silently choose another version or borrow packages. A dependency snapshot may need changes for another platform; any changes are a new tested configuration.

```shell
python3.13 -m venv .venv-recreated
.venv-recreated/bin/python --version
.venv-recreated/bin/python -m pip install -r requirements.snapshot.txt
.venv-recreated/bin/python -m pip check
.venv-recreated/bin/python -m ipykernel install --prefix .kernel-registry-recreated --name c02-2507 --display-name "Python (C02 recreated)"
.venv-recreated/bin/python verify_run.py --prefix .venv-recreated --registry .kernel-registry-recreated --run recreated
```

For PowerShell use `py -3.13 -m venv .venv-recreated` and the corresponding `.venv-recreated\Scripts\python.exe` commands. Check that the Python patch version matches the original; `python3.13` only selects a major/minor installation, not necessarily the same patch release. The two private registries use the same machine name intentionally; the verifier explicitly selects and checks the directory, so the same name cannot silently redirect this lab. For a shared frontend registry prefer distinct machine names. Do not accidentally run the original `test_verifier.py` in the recreated environment against original-prefix evidence; the prefix mismatch is intentional. To test the new environment independently, run it twice in a separate copy of the private lab with the identical source and input, naming runs first and second. For cross-environment comparison, use the original and recreated manifests.

Compare `runs/first/evidence.json` with `runs/recreated/evidence.json` in a text editor or write a small comparison program. Require `status == "verified_run"` for each, compare the source and input SHA-256, Python version/implementation, selected package versions, exact counts, rate and mean with the specified tolerances, and seeded draws. The prefix, executable and module paths should point to different environments; that is expected. Review the actual dependency inventories and `pip check` results from both environments separately. A matching set of three observed package versions is not proof that every transitive package matches. Record OS/architecture and any differences; a run that fails to install does not produce a valid recreated manifest. If your snapshot contains pip itself, its installation may replace the pip release in the new venv; verify the recorded tool version after install.

A reproducibility claim is scoped: e.g. “same fixture and reviewed source produced the required metrics in two fresh kernels using the same installed dependency environment; fresh installation blocked by unavailable distributions.” This is much more useful than “100% reproducible”.

### 9.2 Controlled mismatch exercise

The two registries contain specs with the same machine name. Predict what happens if the recreated driver is asked to use the original registry:

```shell
.venv-recreated/bin/python verify_run.py --prefix .venv-recreated --registry .kernel-registry --run wrong-kernel
```

Provided the recreated dependencies were installed, the expected failure is `wrong kernelspec interpreter` before notebook execution. The command must exit nonzero. If instead a package import fails earlier, record that as a different blocker. If it succeeds, inspect the registry and check why the spec points to the recreated interpreter. The verifier must not publish a valid success manifest for the wrong kernel.

Do not make a clean environment look successful by adding another environment's site-packages directory to `PYTHONPATH`, enabling global packages without recording it, or modifying `sys.path`. The strict lab rejects imported modules whose locations are outside the intended prefix. Legitimate shared-dependency systems require a different explicit contract; `--allow-external` produces a diagnostic status only. No recreation credit is earned from that status. A newly created venv directory and different `sys.prefix` are insufficient by themselves.

### 9.3 Deliberate analytical defect in an independent copy

In another new private lab copy, keep the source and fixture and register or select the approved spec. Edit the calculation cell of the copy, replacing `rejected / total if total else None` with `rejected / accepted if accepted else None`. Save it with cleared outputs. Predict 2/6 rather than 2/8. Run the verifier with an unused run ID. Expected failure: `incorrect metric: reject_rate`, nonzero exit, and no verified evidence manifest. Restore the correct calculation in that copy and rerun under a new run ID. Never modify a frozen source lesson or the original successful evidence. This demonstrates that a fresh correctly configured kernel can still run logically wrong code, and the oracle must be separate from environment checks. Do not remove the rate test to obtain a pass.

## 10. Troubleshooting and engineering trade-offs

Diagnose in order: (1) determine the failing layer; (2) reproduce the smallest command; (3) capture interpreter, prefix and spec; (4) inspect installed distribution and imported origin; (5) inspect cwd, exact input and source; (6) compare expected and actual outputs; (7) make one correction and rerun from a fresh kernel. A traceback's final exception often identifies the symptom; earlier frames show where the wrong assumption entered.

| Symptom | Likely cause | Diagnostic and repair |
|---|---|---|
| Kernel menu has the right label but wrong versions | Duplicate display names or stale spec | Check machine name, `resource_dir`, `argv[0]`, live prefix and executable; register from intended interpreter. |
| Kernel immediately dies | Deleted interpreter, incompatible dependency, startup configuration | Inspect private server/driver error; run that executable directly; verify ipykernel imports and correct spec. |
| `ModuleNotFoundError` in cells but not terminal | Terminal and kernel differ | Compare `sys.executable`; install through intended environment; restart. |
| Distribution version is correct but behavior wrong | Shadowed module, stale import, incompatible binary | Inspect module origin and dependency metadata; rename accidental local module in private copy; restart. |
| Package installation failed | Network, index policy, Python version, platform wheels | Read exact pip error, check approved source and requirements, document failure; don't disable TLS. |
| `pip check` fails | Incompatible transitive requirements | Re-resolve in a new venv with reviewed versions; do not treat successful import as full compatibility. |
| File not found or different numbers | Wrong cwd, changed path or data bytes | Compare `Path.cwd()`, relative path and input hash. Correct run directory, not hardcoded absolute path. |
| Same notebook different random results | Global RNG state or unseeded library | Use local generator, record relevant seed/versions, restart; don't imply all libs are seeded. |
| Recreated result differs slightly | Floating-point or version/platform variation | Check dependency inventory, input and tolerance contract; investigate rather than arbitrarily widening tolerance. |
| Saved output exists but command failed | Partial execution or stale output | Check exit status and manifest status; reject incomplete runs; preserve failure evidence privately. |
| Kernel times out | Heavy cell, startup issue, deadlock, missing input | Inspect failing cell and process, bound work, isolate cause; do not retry indefinitely. |
| Notebook PNG hash changes | Render backend, font or metadata differences | Compare semantic values and inspect output at intended size; demand byte identity only if specified. |

A per-cell timeout and startup timeout are not an overall job deadline or OS CPU/memory quota. The driver normally shuts down its owned kernel on completion or exception; child processes launched by arbitrary user code can outlive it, and power loss or forced termination can interrupt cleanup. Avoid background subprocesses and unbounded data in this lab. Use the resource bounds documented in Sections 5 and 7; for production limits use approved execution isolation and supervisor policy in later engineering modules. Never run unreviewed notebooks just to test their behavior.

The loader reads at most 65,537 bytes and stores up to 1000 validated rows. With n rows and total input bytes B, parsing and summing require roughly O(B + n) work and O(B + n) memory for these fixed-field bounded records; figure rendering and package initialization add separate costs. SHA-256 over file bytes is linear in bytes; `file_digest` uses buffered I/O without retaining the whole file. The rendered raster is 600 × 360 pixels; raw RGBA pixel storage alone is about 864,000 bytes, not the process's total memory or PNG file size. Rich outputs enlarge executed notebooks (binary images typically represented in base64). Store only necessary evidence; separate output from source and avoid excessive per-row display. No benchmark is implied by these estimates. Measure actual resource costs later in Module 21 with explicit baselines.

| Choice | Benefit | Cost/limitation |
|---|---|---|
| One environment for driver and kernel | Simple for learning, explicit identity check | Couples UI/driver and analysis dependencies; not always best for teams |
| Separate server and kernel | Different dependency needs can be isolated | Requires correct discovery, installation and evidence |
| Fresh kernel each run | Exposes hidden-state errors | Startup time; does not install packages |
| Recreate from reviewed pins | Exposes dependency and availability assumptions | Installation cost; platform-specific wheels and resolver issues |
| Full byte hashes | Strong evidence of file identity | Does not validate meaning; artifacts can differ legitimately |
| Semantic comparisons | Directly tests analytical contract | Requires independent oracle and justified tolerance |
| Private registry | No user-wide modifications, predictable discovery | Must set discovery path in each appropriate process |

## 11. Guided coding exercises

### Exercise G1 — Interpreter and kernelspec audit

Goal: prove the selected kernel identity rather than infer it from a menu label. In a new private lab use Section 4, register the spec and inspect `kernel.json`. Before execution, write down the expected prefix, executable and package versions. Run one report and compare with actual `environment`. Show how the machine name differs from the display name, explain every argument in the spec and why symlink-resolving executables alone is insufficient. Evidence: reviewed spec (redacted paths for sharing), command, exit status, actual prefix, package origins and one incorrect-kernel case or exact blocker. If the dependency install is blocked, capture the failure; do not invent a successful registration.

### Exercise G2 — Fresh-kernel vs recreated-environment evidence

Execute the original fixture twice using `first` and `second`, run tests and inspect the chart. Record the hash and metrics. Attempt the recreated environment. Predict which manifest fields should match and which should differ before inspecting it. Check the dependency snapshot and `pip check` for both. Record either a verified cross-environment comparison or exact blocker and remediation. Explain why the two same-environment runs alone cannot establish fresh installation. Evidence: table of results, seed, environment details, source/input hashes, tests and cleanup notes.

## 12. Independent programming exercises

Attempt these without AI-generated solutions. Define acceptance conditions first, write a minimal implementation, run positive and negative cases, then explain the code line by line. Hints are not full solutions.

| Exercise | Task | Acceptance criteria and hints |
|---|---|---|
| I1 — Compare manifests | Implement a standalone checker taking two private evidence files. | Reject incomplete/diagnostic statuses, mismatched input/source hash, counts or selected package versions; compare floats using explicit tolerance. Distinguish expected differing prefixes. Test a modified mean, missing key and malformed JSON. Hint: compare explicit fields, not whole JSON. |
| I2 — Wrong cwd | In a new copy, create a controlled second directory containing a different synthetic `data/full.csv`, and compare reads from the two directories without touching the original. | Demonstrate same relative path resolves to different files; expected hash rejects the alternate bytes; restore intended cwd. Do not overwrite originals or use arbitrary paths. Hint: record `Path.cwd()` and digests. |
| I3 — Local RNG | Create a notebook comparing repeated draws from one generator with draws from a newly seeded generator. | Predict sequence; prove fresh local seed produces the same first three draws, and reused generator advances. Add negative test for different seed; avoid probabilistic flaky claims by comparing explicit known outputs or different state. |
| I4 — Detect environment mismatch | Extend the verifier to compare a reviewed expected Python patch and selected versions from a local manifest rather than trusting whatever the driver happens to have installed. | Reject a deliberately different expected version, maintain existing tests and demonstrate a valid run. No network calls in tests. Hint: keep driver checks and actual kernel checks distinct; validate the manifest schema. |

## 13. Integrated mini-project — Portable data-quality execution contract

**Problem:** A teammate receives an approved notebook and dependency specification and needs to reproduce a small report without guessing the active environment or accepting a stale chart. Build a minimal headless execution contract in your own scratch repository. This is preparation for the module's reproducible data-quality notebook project, not the complete project itself.

**Requirements:** use the same eight-attempt fixture and a second approved synthetic fixture with independently calculated counts and hash. Record source, dependency specification, interpreter and input identities; select a private kernel and working directory; execute each fixture from a fresh kernel; render a labeled count plot; publish independent verified metrics only on success. Report a missing or wrong environment as a non-success. Use unique output paths. Preserve source and fixture bytes. Include setup instructions for one primary OS and explain what remains unverified for other platforms. Attempt recreation using approved dependencies and record outcome. No real data, network-based data acquisition, credentials or public server. Do not duplicate the Papermill integration or advanced module extraction requirements here.

**Acceptance matrix:**

| Case | Expected behavior |
|---|---|
| Full fixture | 8 attempts, 6 accepted, 2 rejected, rate 0.25, mean 2600/7 with seven observations |
| Second fixture | Independently calculated expected values, exact hash; explicitly handle zero denominator if applicable |
| Wrong spec/prefix | Nonzero exit or explicit blocked status; no verified publication |
| Changed bytes | Input hash mismatch, no verified report |
| Wrong calculation | Known-answer test rejects incorrect metric |
| Missing dependency | Useful failure and documented remediation, no false success |
| Clean-kernel rerun | Correct metrics with same source/input and scoped environment |
| Recreated environment | Compatible dependency installation, independent kernel and correct verified metrics, or precise blocker |

Deliver a README, source notebook, private sanitized evidence summary, reviewed dependency specification and tests in the scratch workspace. An unsuccessful fresh installation must remain an unresolved critical check rather than averaging it away. Verify both positive and negative tests after corrections. Independently explain the architecture and demonstrate one new test without using AI. Do not claim completion until the applicable project acceptance policy is satisfied.

## 14. Industry applications and boundaries

- **Data engineering:** execute validated profiling reports against versioned input batches; record schema, input digest and package versions so a data quality regression can be investigated.
- **Software/backend engineering:** reproducible bug reports require executable version, package resolution, configuration, input and output contracts rather than screenshots alone.
- **DevOps/SRE:** a runbook and verified environment can help regenerate incident analyses; real monitoring systems need deployment, observability, access control and workload policies beyond this notebook lab.
- **Machine learning/MLOps:** training and evaluation depend on data versions, preprocessing code, library versions, hardware and random state; a correct environment manifest is foundational but not a complete experiment registry.
- **Generative AI and agent engineering:** evaluation reports must track model/API version, configuration, dataset, scoring code and external dependencies; Python seeds do not control remote model behavior. No remote calls or secrets are needed here.
- **AI infrastructure:** environment compatibility and artifact provenance help isolate regressions and resource differences; GPU driver/runtime compatibility and distributed reproducibility belong to later specializations.

The module project will integrate these principles with notebook automation and tested reusable logic. File 08 will show how to remove durable calculations from notebooks into normal modules, which makes independent tests easier. Do not over-engineer the current lesson into a full platform.

## 15. Evidence documentation and AI-assisted verification

For each run record the following in a private learner evidence log; sanitize before sharing. Distinguish predicted values from observed values. Retain failed attempts and correction evidence. A hash proves integrity of a particular byte stream, not correctness of the notebook or trust of its author.

| Evidence field | Your record |
|---|---|
| Source notebook revision and SHA-256 | |
| Dependency specification revision/hash; approved source policy | |
| Python patch version, implementation, OS, architecture | |
| Driver and kernel interpreter/prefix, selected spec location | |
| Selected package versions and import origins; full reviewed dependency inventory | |
| `pip check` exit status and relevant diagnostics | |
| Execution directory, fixture path/hash, input contract | |
| Seed, expected metrics and tolerance | |
| Actual command, exit code, observed metrics and test results | |
| Executed notebook hash and sanitized output inspection | |
| Recreated environment result or exact blocker | |
| Negative test, root cause, fix and regression result | |
| Known limitations and unresolved checks | |

When using AI, first implement or trace the key verification steps yourself. Ask it to review a small diff rather than regenerate your project. Independently verify that a suggested fix preserves the input hash policy, rejects wrong interpreters, does not import packages from arbitrary locations, and keeps all tests. Never accept advice to make `allow_errors=True`, add an error-permitting tag, weaken tolerances or use `--allow-external` as an acceptance shortcut. Inspect unknown dependency names and repository instructions before running anything. Do not paste connection files, tokens, real user data or unredacted package URLs into prompts. Reproduce one negative test without AI and explain why the actual output differs from the intended contract.

## 16. Knowledge assessment and mastery verification

Answer these before consulting the cues. For practical questions, demonstrate the behavior or explain the exact unavailable prerequisite. Suggested threshold: 13/16 correct plus all critical practical checks below, subject to approved stage policy. A high quiz score cannot compensate for failed execution or unsafe practices.

1. What is the difference between a notebook document, frontend, server and kernel?
2. Why can a terminal import succeed while the notebook import fails?
3. What do the machine name, display name, `argv` and connection-file placeholder in a kernelspec represent?
4. Why is comparing resolved executable symlink targets alone insufficient?
5. What do `sys.prefix` and `sys.base_prefix` indicate for a venv?
6. What is the difference between distribution metadata and import origin?
7. Why is `python -m pip` preferred to an ambiguous `pip` command? How does `%pip` differ from `!pip`?
8. What does a successful `pip check` establish, and what does it not establish?
9. Why is `pip freeze` not automatically a portable lockfile?
10. How can the same relative path identify different data? How can you verify the exact fixture?
11. What is the difference between a new kernel and a newly recreated environment?
12. Why does a fixed Python random seed not guarantee identical ML outputs across hardware and versions?
13. What is the correct rejection rate for the eight-attempt fixture, and why is the latency denominator seven?
14. When is it appropriate to compare exact hashes rather than numerical results with a tolerance?
15. Why is a successful diagnostic run with external imports not evidence of isolated recreation?
16. What do you record if a fresh dependency installation fails, and why is a partial output not success?

**Answer cues (use after attempting):**

1. File vs interaction vs session management vs executing process. 2. Different interpreter/package paths. 3. Discovery ID, UI label, launch argument list, runtime connection information. 4. Different venv links can target the same binary. 5. Active and base prefixes, usually different in a venv. 6. Installed metadata versus code actually loaded. 7. Explicit interpreter invokes its pip; IPython `%pip` targets the current kernel environment, shell `!pip` follows shell resolution. 8. Declared installed dependency compatibility, not execution, security or correctness. 9. Snapshot lacks complete resolution/artifact/platform guarantees. 10. Cwd differs; verify root and expected byte hash. 11. Reset runtime memory versus new installed dependencies. 12. Other RNGs, hardware, library versions, data order and parallel computation. 13. 2/8 = 0.25; one latency missing so 2600/7. 14. Hashes for file integrity; justified tolerances for floating values. 15. It borrows dependencies and violates the lab isolation contract. 16. Exact error, version/source/command, affected gate and planned remediation; output existence is not verified success.

Critical practical mastery checklist:

- [ ] Explain the architecture without notes and identify the actual active kernel and its spec.
- [ ] Create and register a dedicated environment from its interpreter; prove selected origins and dependency alignment.
- [ ] Run the reviewed notebook twice from fresh kernels and verify the actual analytical and chart results.
- [ ] Demonstrate a wrong interpreter, changed input or wrong metric rejected with meaningful evidence.
- [ ] Record source and input hashes, seed, versions, commands and exit statuses; keep sensitive paths private.
- [ ] Recreate a fresh dependency environment and independently verify its run; if blocked, record the exact blocker and mark the recreation gate blocked.
- [ ] Independently modify and test one new requirement without AI and defend the result.

If blocked, identify the prerequisite, isolate the failure, repair it, rerun the failed case plus positive regression tests, and re-explain the concept. Use the approved stage evidence and completion templates when available. Do not report learner mastery merely because the examples were read or the tests passed once.

## 17. Downstream learning and curriculum integration

Use this lesson to revisit File 05's Papermill kernel selection and dependency recreation checks. A verified kernel and reviewed dependency specification are practical prerequisites for its automation gate even though the file-design order places File 05 earlier. Do not retroactively mark native Papermill or nbstripout integration verified unless those tools have actually been executed. Next study `08-moving-reusable-notebook-logic-into-tested-modules.md`: move durable calculations and validation into explicit, independently tested functions and import them from both a notebook and a script. The module project combines the tested code, explicit inputs, clean execution, figures, version control and evidence. Preserve the original file sequence and follow the module completion gate before claiming readiness.
