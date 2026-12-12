# Moving Reusable Notebook Logic into Tested Modules

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/`  
**Lesson:** 25.08 · Category position 82/88 · Module position 08/14  
**Study budget:** 5–6 focused hours, excluding environment remediation and independent mini-project completion.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a data analyst writes a notebook to calculate a rejection rate. The same calculation is needed in a nightly batch script. A teammate copies the cells into that script. A month later the analyst fixes the denominator in the notebook, but the copy is never updated. Both workflows still run. Their results disagree. Which report is correct? Merely making the notebook execute top to bottom does not solve the problem of multiple implementations.

The engineering solution is to establish one reviewed implementation of the calculation and expose it through an explicit function interface. Both the notebook and a command-line program import that implementation. Tests exercise its data contract without starting a notebook. Separate integration checks prove that both entry points actually use the module and produce the expected results. A presentation function consumes the calculated metrics instead of deriving another version of them.

This lesson is the final theoretical lesson in Module 25. It builds directly on File 04 (notebook state), File 07 (environment identity), and Files 01–06 (visualization and reporting). File 05's native automation and output-cleaning workflows can later consume the modular notebook. They are not prerequisites for running this specific lab. Do not confuse this lesson's temporary lab with the module's scheduled independent project.

**Prerequisites:** Module 07 file handling, CSV, JSON and paths; Module 08 Python modules/imports, virtual environments and installation; Module 09 basic testing; basic functions, parameters, return values, dictionaries, lists, conditionals and exceptions; Module 14 descriptive statistics; 25.04 and 25.07. If you cannot define a function, explain a relative path, or distinguish a kernel from the notebook file, remediate those prerequisites before continuing.

**Readiness check (without AI):** Explain why `return` is not the same as `print`; predict `2 / 8`; explain why an empty denominator must not silently become zero; identify how a function receives its inputs; explain why changing a `.py` file does not necessarily update the already imported objects in a live kernel. Run `python --version` and locate the intended interpreter. Identify a normal, boundary and malformed input for a CSV reader. If any of these are unclear, revisit the owning lesson.

By the end of this lesson you should be able to:

- Diagnose duplicated calculations, hidden globals, import-time side effects and tightly coupled notebook cells.
- Distinguish exploration, domain computation, input/output, presentation, configuration and orchestration.
- Define a stable input/output contract and isolate a pure function from notebook state.
- Refactor the previously developed quality calculations into an importable Python module without silently changing semantics.
- Import the same implementation from a notebook and a CLI using the documented project root and kernel environment.
- Develop independent unit tests, meaningful negative tests and known-answer regression tests before and after refactoring.
- Verify two entry points from separate processes, reconcile output values and catch a common-mode defect that affects both.
- Produce a reproducible notebook with a testable presentation function and inspectable execution evidence.
- Explain the maintainability, performance and security trade-offs of modularization and identify when not to extract code.

Progression: understand → characterize existing behavior → design interface → extract → test → integrate → mutate → restore → independently implement → defend the design.

## 2. Why notebooks become difficult to maintain

A notebook is excellent for investigation: inspect a few rows, try different filters, chart a pattern, explain an observation in Markdown, and adjust the next experiment. It supports fast feedback and narrative context. However, cells share a live kernel. A sequence of experiments is not automatically a reliable application.

Consider this illustrative sequence, using a list of already validated records named `rows`:

```text
Cell 1: load file into rows
Cell 2: calculate total and rejection rate
Cell 3: filter rows to service A and recalculate total only
Cell 4: create a chart using the original rejection rate and new total
Cell 5: copy calculation into a second notebook
```

The notebook may display a chart, yet its caption refers to the wrong population. Re-running Cell 2 later may overwrite the rate without making other outputs current. If the data-loading code is copied into multiple notebooks, different copies may validate different fields. If the validation, file reads, chart creation and network activity are in one function, a test of arithmetic can accidentally read or change external resources.

| Symptom | Engineering cause | Better boundary |
|---|---|---|
| A cell works only after another cell has been run manually | Hidden dependency on kernel globals | Function inputs and explicit orchestration |
| Copy-pasted cleaning logic in five notebooks | Multiple sources of truth | Shared validation module |
| Changing a filter changes the chart but not the denominator | Inconsistent data scope | One report object, computed after filtering |
| Tests must open a browser | Business logic is coupled to presentation | Test calculations independently |
| Importing a file prints a report or overwrites output | Application work at module scope | Entry-point guard and explicit function calls |
| A failed run still shows yesterday's chart | Retained output/state and incomplete failure policy | Fresh kernel, separate run directory, verified status |
| Different teammates obtain different results | Environment, input or code mismatch | Version and input provenance, known-answer tests |

### 2.1 What to keep inside a notebook

Keep the analytical question, assumptions, exploration, narrative, explicit configuration choices, calls to reusable functions, result displays and interpretation in the notebook. A short one-off exploration does not require a package architecture. Extract logic when it becomes stable, repeated, important to correctness, needed by another entry point, or difficult to test independently. Do not turn every three-line exploratory expression into a new module simply because modules are available.

The notebook should explain *why* a report exists and how to interpret it. A module should explain *what* an operation guarantees. Tests should establish whether that operation satisfies the guarantee. None of the three replaces the others.

### 2.2 Vocabulary and architectural responsibilities

- A **module** is an importable unit of Python code, often a `.py` file. The module has its own namespace. It can expose functions and constants.
- A **function interface** defines the accepted inputs, returned values, preconditions, exceptions and side effects. A function name and a type hint alone are not a full interface.
- **Pure computation**, in this lab, means producing a result from supplied data without reading a file, altering the supplied data, relying on a mutable external variable, or displaying a chart. Parsing bytes and aggregating a validated list can be tested in memory. Raising an explicit error for invalid input is compatible with this boundary.
- **I/O adapter** means a boundary that acquires input or sends output. Its responsibility is encoding, path selection, resource management and translation between external and internal formats.
- **Orchestration** means coordinating steps in the appropriate order: load, validate, filter, aggregate, render, verify. It is not another implementation of the calculation.
- **Regression** means previously correct behavior becomes incorrect after a change. A characterization test records established behavior; a known-answer test independently specifies a required result. Characterization is useful but may preserve an existing bug, so use both.
- **Configuration** means explicit run choices, such as input fixture and service scope. A domain invariant, such as accepted plus rejected equals total, is not a user-adjustable presentation preference.

### 2.3 Dependency direction

```text
                       reviewed input configuration
                            /                 \
                 notebook adapter           CLI adapter
                      |   |                      |
                      |   +------ read_report ---+
                      |                |
                      |          quality_io.py (read bytes, hash)
                      |                |
                      |           quality.py (pure domain)
                      |     parse -> select -> summarize -> daily metrics
                      |                |
                      +-- quality_plot.py <-- report object
                                      |
                                   figure

          test_quality.py -> core + I/O + CLI + plot
          notebook_workflow.py -> fresh kernel + CLI + independent oracle
```

The domain module imports only standard library utilities. It does not import Jupyter, Matplotlib, the notebook or the CLI. The direction matters: if importing `quality.py` starts Jupyter or imports the CLI, it is harder to use in a batch job or test. The visualization module consumes the report object; it knows the representation of the metrics, not how to count rejected input rows. Keeping the dependencies one-way also reduces the risk of circular imports.

There is a cost: additional files, interfaces and tests require coordination. A single small notebook may be cheaper to understand. The goal is not maximum fragmentation but boundaries with a clear reason to exist. For this lesson, separate four small responsibilities and two supporting scripts; use the owning Modules 08/09 for production package layout, build metadata, CI, mocking and advanced testing.

## 3. Define the data and behavior contract before refactoring

Start with the same synthetic data-quality domain used in File 04. Each row describes one attempted processing operation, not an independent user or real customer. The `outcome` field identifies whether the attempt was accepted or rejected. A rejected attempt is still a valid *record*. A malformed CSV row, by contrast, violates the data contract and fails the entire run. Do not confuse those two meanings of rejection.

### 3.1 Input schema

| Field | Representation | Rule |
|---|---|---|
| `id` | string | `r1`–`r1000`, unique across the entire fixture; no leading zero |
| `day` | integer | 1–5, inclusive; synthetic ordered day index |
| `service` | string | `A` or `B` |
| `outcome` | string | `accepted` or `rejected` |
| `size_kib` | integer | 0–10000, inclusive, in KiB |
| `latency_ms` | integer or `None` | 0–10000 ms, inclusive; blank token becomes `None` |

The CSV header and field count must match exactly. Numeric tokens use 1–5 ASCII decimal digits; signs, decimal fractions and whitespace are not accepted. Leading zeroes in numeric fields are allowed, except in the record identifier. Input is UTF-8 with no BOM under this particular contract. A header-only CSV is a valid empty dataset. An entirely empty file is invalid. Quoted CSV fields are processed by the standard parser; there is no manual comma splitting. The 64 KiB byte budget and 1,000-row maximum bound the teaching exercise. They are not production capacity targets.

The pure parser takes `bytes` and returns a list of dictionaries with typed values. It raises an error on invalid syntax, encoding, size or values. `summarize(validated)` accepts only the list returned by the parser or an unchanged subset of that list. It does **not** revalidate arbitrary dictionaries: this precondition is explicit and enables simple reuse without redundant validation. If external callers need to pass arbitrary mappings, create a separate validating public boundary; do not silently claim this function enforces that broader contract. The end-to-end entry point `build_report(blob, service)` performs validation itself and is the safer choice for raw input.

`read_report(root, input_name, service)` is the only file-acquisition boundary. It reads a bounded number of bytes from a named local synthetic fixture, passes the bytes to `build_report`, and hashes those very bytes. It accepts only four exact file names in a private working directory, refuses direct file symlinks and requires a regular file. This is not a secure filesystem sandbox: root must be trusted, parent symlinks and time-of-check/time-of-use races are not eliminated, and no untrusted concurrent writers are allowed in this lab. Production ingestion needs stronger storage, permissions and concurrency controls.

### 3.2 Output contract

Define six summary fields with units and meanings:

| Field | Meaning | Empty population |
|---|---|---|
| `total` | Number of observed valid attempt records in scope | 0 |
| `accepted` | Number with accepted outcome | 0 |
| `rejected` | Number with rejected outcome | 0 |
| `reject_rate` | `rejected / total` as fraction, not percent | `None` |
| `measured_count` | Number of nonmissing latency measurements in scope | 0 |
| `mean_latency_ms` | Arithmetic mean of measured latency in ms | `None` if no measurement |

A rate of `0.0` means there was a positive denominator and no rejected attempts. `None` means there is no denominator, and it becomes JSON `null`. Similarly, a measured latency of zero is not missing. The mean is over all measured attempts, both accepted and rejected, not over only accepted attempts. Counting rules and missing-value rules are separate.

Reconcile the invariants:

- `accepted + rejected == total`; `0 <= measured_count <= total`.
- For positive `total`, `0 <= reject_rate <= 1`; otherwise it is `None`.
- Daily counts sum to the overall counts for the same scope. A day with no records still has a row in `daily`, with zero counts and undefined rate.
- Do not average daily rates or daily means to obtain the overall metrics unless you weight each by its corresponding denominator. A mean of group means is generally a different statistic.

`build_report` returns a fresh dictionary with `service`, `summary` and ordered `daily` fields. Each daily entry contains `day` and the six summary fields. `read_report` adds `input` and `input_sha256`. The same raw bytes and service choice determine the same computational results in this controlled context. Dicts and lists are mutable: callers must treat the returned report as read-only for presentation or explicitly copy before altering. Fresh calls construct new result containers; there is no shared mutable default argument. The schema is part of the interface: changing key names or units requires coordinated updates to consumers and tests.

### 3.3 Configuration vs semantics

Default scope is `all`; valid alternatives are `A` and `B`. Validate the whole dataset *before* applying the filter. A malformed row from service B is not silently discarded by a service A filter. This is a fail-fast policy for a validated batch, chosen to maintain data integrity. If an application instead quarantines malformed rows, it needs explicit rejected-record evidence, completeness metrics and a revised denominator contract. This is outside this lab.

Both adapters explicitly provide the same input name and service. Configuration is not read from mutable globals or an undocumented environment variable. A generated notebook includes a configuration cell; the CLI uses named options. A change in selection is a new run, not an update to a retained report.

## 4. Refactoring systematically, with an independent oracle

Refactoring changes the internal design while preserving the required externally observable behavior. Adding a filter is a small separately specified feature, not merely moving code. Avoid changing validation, units, aggregation, presentation and storage at once; when a regression appears, you will not know which change caused it.

1. **Characterize existing behavior.** Use File 04's full and empty fixture, then the five-record fixture from File 05. Capture known metric values and exceptions. The previous notebook's calculation is useful as a comparison but not a substitute for an independent oracle.
2. **Specify the desired interface.** Separate `parse_attempts(blob)`, `summarize(validated)`, and `build_report(blob, service)`. Document which layer validates and which input is already trusted.
3. **Move the parser and calculation first.** Transfer the function bodies to `quality.py`, move required imports and constants, and remove notebook-only global dependencies. Do not change the formula yet.
4. **Test the module directly.** Use literal expected values and deliberately malformed fixtures. If behavior changes unexpectedly, stop and investigate before plotting.
5. **Separate I/O and presentation.** Have `quality_io.py` read bytes and return a report. Plotting uses the returned values. No file opens or chart displays at domain import time.
6. **Replace notebook calculations with imports and calls.** Delete duplicated computation cells from the *scratch copy*. Keep the original lesson and its code as historical reference. Recreate notebook outputs in a fresh kernel.
7. **Create an independent CLI adapter.** It accepts the same configuration, calls the same file adapter and serializes the report. Run it in a separate process.
8. **Compare known results across both adapters.** Check the exact parsed JSON objects, the hand-derived expectations and figure artist heights. A discrepancy can indicate environment, inputs, module origin, configuration or formula mismatch.
9. **Introduce a controlled defect on a copy.** Make the denominator wrong, show a meaningful test failure and verify that agreeing entry points are insufficient. Restore the original and rerun regression tests.

### 4.1 Extracting a function is more than moving lines

Suppose the old notebook assigns `rows` globally and has a cell equivalent to `rejected = sum(row['outcome'] == 'rejected' for row in rows)`. A function referring directly to the global `rows` still has a hidden dependency. Its callers must somehow establish that name first. Instead, pass `validated` into `summarize`, derive local variables inside the function and return a result. This lets a unit test pass a two-row example without knowing anything about the notebook.

A `print` produces a side effect, whereas `return` provides a value the caller can compare, combine or display. A function that returns a structured report allows the notebook to format it visually, the CLI to produce JSON, and a future batch job to persist it. None needs to parse a human-readable chart title to discover the metric.

### 4.2 What a test proves (and does not prove)

A test of a valid fixture verifies that the specified values are produced. A test of a bad fixture verifies the intended error, not just that something failed. A test of the all-rejected boundary catches division by the accepted count. A test of a zero-latency measurement catches a common truthiness bug (`if latency` would incorrectly exclude 0). An empty test catches dividing by zero or inventing a rate. A repeat/nonmutation test guards against retained state. A subprocess test checks exit status, standard output and standard error. A plot test inspects bar heights and labels without relying solely on a screenshot.

If the notebook and CLI both use a broken formula, they can agree perfectly. Therefore **equivalence is necessary but not sufficient**. Compare both with independent hand-calculated oracles and meaningful invariants. Conversely, tests can encode the wrong requirements; review the tests alongside implementation and data contract. A passing test suite is evidence for the cases covered, not a formal proof of correctness for all inputs.

## 5. Imports, module lifecycle and environment discipline

`from quality import summarize` loads or retrieves the module and binds its `summarize` function in the current namespace. A later call runs the function body with the provided arguments. Module-level statements execute when a module is first loaded in the normal import process. Imports are typically cached in `sys.modules`, so a repeated import in the same kernel does not automatically reload modified source. A restart starts a fresh process with a new module cache. Reloading is useful during exploration, but dependent names imported earlier can continue referencing older objects. For verification, restart and execute the whole notebook, rather than trying to reload a complicated dependency graph.

A module can be both importable and runnable by using `if __name__ == '__main__':`. When Python executes a module as the main program (`python -m report_cli` in this lab), the guarded block runs. Importing `report_cli` defines its functions without running argument parsing or reading a fixture. A module may still allocate constants or import dependencies at import time; the goal is no unintended application-level I/O or other work. This example uses standard-library imports and does not perform installation in code.

Use a private project root and a verified environment as in File 07. The lab intentionally uses flat local modules, not a distributable package. From the directory containing `quality.py`, `quality_io.py`, `report_cli.py` and `quality_plot.py`, Python can resolve those modules using its normal search path. Run the CLI with `python -m report_cli` from that root and configure the notebook working directory explicitly. Do not use arbitrary `sys.path.append(...)`, `chdir` in hidden cells, or copy modules into site-packages to hide a configuration error. For reusable code across repositories, use the packaging workflow from Module 08, an appropriate package name, a declared dependency specification and controlled installation (possibly editable installation for development). That is not required for this local lab.

Module names can collide with other files or installed packages (`csv.py`, `json.py`, `statistics.py` are particularly poor local names). Inspect `quality.__file__`, `sys.executable`, `sys.prefix` and the kernel's working directory. File 07 establishes the more complete dependency-origin and environment verification workflow. This lesson verifies the core module origin and checks the notebook interpreter against the CLI interpreter. That is not complete dependency attestation; different environment variables or imports may still matter.

## 6. Practical lab — one dataset, two entry points

### 6.1 Setup, safety and fixture creation

Use Python 3.13 in a new learner-owned working directory, not in the canonical curriculum directories. The core and CLI use the standard library. The visualization and notebook integration need Matplotlib, Jupyter Notebook (for optional frontend), IPython/ipykernel, nbformat and nbclient. Use the environment from File 07 if it is already verified, or create an isolated virtual environment using the procedure there. The direct versions below form a reference combination; resolve transitive dependencies, record the actual environment and verify `pip check` separately. Pinning direct requirements is not a portable complete lock.

```shell
python -m venv .venv
```

On POSIX use `. .venv/bin/activate`; on PowerShell use `.venv\Scripts\Activate.ps1` if local policy permits it (otherwise invoke `.venv\Scripts\python.exe` explicitly). Verify the interpreter before using pip. Use a trusted package source approved for your environment. If installation is blocked, record the exact error rather than changing global packages or disabling security checks.

```shell
python -m pip install matplotlib==3.10.8 notebook==7.5.3 ipykernel==7.2.0 nbformat==5.10.4 nbclient==0.10.4
python -m pip check
python -m ipykernel install --user --name c02-2508 --display-name "Python (C02 2508)"
python -m jupyter kernelspec list
```

If `c02-2508` already exists, choose a different unique name; do not replace another project's registered kernel. Inspect the kernelspec and interpreter as in File 07. The `--user` registration is intentional and local to your account. The examples below use `c02-2508`; replace it with the verified unique identifier if necessary. Do not treat installation commands as proof that they have executed successfully. You may use a pre-existing verified interpreter/kernelspec; distinguish this from rebuilding a clean environment.

Use this scratch layout (create the files from the contents below):

```text
lab-2508/
  .venv/                  # optional local environment
  attempts.csv            # synthetic full fixture
  small.csv               # five records
  empty.csv               # header only
  malformed.csv           # deliberate invalid outcome
  quality.py              # pure parser and business computation
  quality_io.py           # file and provenance boundary
  quality_plot.py         # visualization adapter
  report_cli.py           # command-line entry point
  notebook_workflow.py    # generate and independently verify notebook
  test_quality.py         # test suite
  run-full/               # generated on success; use new output directory each run
```

All fixtures are synthetic and intended for authorized local execution. Create them as UTF-8 text; preserve the exact header and row values. The examples below assume LF newlines for the illustrative hashes; Windows line endings can change byte hashes without changing parsed metrics. Do not include real credentials, user data, or sensitive logs. The generated notebooks contain output and local interpreter identity; keep them private and review before sharing. Do not commit `.venv/`, `__pycache__/` or generated run folders. Follow the File 05 output review and version-control policy.

**`attempts.csv`**

```csv
id,day,service,outcome,size_kib,latency_ms
r1,1,A,accepted,1,100
r2,1,B,rejected,2,200
r3,2,A,accepted,2,200
r4,2,B,accepted,3,300
r5,4,A,rejected,4,400
r6,4,B,accepted,5,500
r7,5,A,accepted,6,900
r8,5,B,accepted,7,
```

**`small.csv`**

```csv
id,day,service,outcome,size_kib,latency_ms
r1,1,A,accepted,1,100
r2,1,B,rejected,2,200
r3,2,A,accepted,2,200
r4,2,B,accepted,3,300
r6,4,B,accepted,5,500
```

**`empty.csv`**

```csv
id,day,service,outcome,size_kib,latency_ms
```

**`malformed.csv`**

```csv
id,day,service,outcome,size_kib,latency_ms
r1,1,A,unknown,1,100
```

Hand-check the following oracles before running any code. These are expected values, not claims about any learner's execution.

| Fixture and scope | Total | Accepted | Rejected | Rate | Measured count | Mean latency (ms) |
|---|---:|---:|---:|---:|---:|---:|
| Full, all | 8 | 6 | 2 | 0.25 | 7 | 2600/7 |
| Full, A | 4 | 3 | 1 | 0.25 | 4 | 400 |
| Full, B | 4 | 3 | 1 | 0.25 | 3 | 1000/3 |
| Small, all | 5 | 4 | 1 | 0.20 | 5 | 260 |
| Empty, all | 0 | 0 | 0 | undefined | 0 | undefined |
| Malformed | — | — | — | — | — | fail before reporting |

The full fixture has measured latency sum 100 + 200 + 200 + 300 + 400 + 500 + 900 = 2600 ms. The unmeasured eighth attempt still contributes to total. Day 3 has no observations. Day-level totals are 2, 2, 0, 2, 2 and rejected counts are 1, 0, 0, 1, 0. The day rates are 50%, 0%, undefined, 50%, 0%. The smaller fixture deliberately matches the File 05 4-accepted/1-rejected contract. The 25% vs 20% figures are descriptive of different selections, not evidence of causal improvement.

### 6.2 Domain module — `quality.py`

Save the following complete script. Read its function contracts before copying. This is a guided reference implementation; independent work begins later. The parser and summary preserve the earlier notebook's computation. `build_report` centralizes selection and the daily calculation. Constants are module-level policy values, not live notebook state. Treat them as read-only within the lab.

<!-- script: quality.py -->
```python
"""Pure parsing, validation and aggregation for the synthetic teaching fixture."""
import csv
import io
import re
from statistics import mean

MAX_BYTES = 64 * 1024
MAX_ROWS = 1000
FIELDS = ["id", "day", "service", "outcome", "size_kib", "latency_ms"]
DAYS = tuple(range(1, 6))
SERVICES = ("all", "A", "B")


def bounded_integer(text, low, high, field):
    if re.fullmatch(r"[0-9]{1,5}", text) is None:
        raise ValueError(f"invalid {field} format")
    value = int(text)
    if not low <= value <= high:
        raise ValueError(f"{field} outside allowed range")
    return value


def parse_attempts(blob: bytes) -> list[dict]:
    """Return validated rows, or raise; no partial results or filesystem I/O."""
    if len(blob) > MAX_BYTES:
        raise ValueError("fixture exceeds byte budget")
    text = blob.decode("utf-8", errors="strict")
    rows, seen = [], set()
    with io.StringIO(text, newline="") as stream:
        reader = csv.reader(stream, strict=True)
        if next(reader, None) != FIELDS:
            raise ValueError("unexpected CSV header")
        for row in reader:
            if len(rows) >= MAX_ROWS:
                raise ValueError("fixture exceeds row budget")
            if len(row) != len(FIELDS):
                raise ValueError(f"wrong field count at line {reader.line_num}")
            rid, day, service, outcome, size, latency = row
            if re.fullmatch(r"r[1-9][0-9]{0,3}", rid) is None or int(rid[1:]) > 1000:
                raise ValueError("invalid record id")
            if rid in seen:
                raise ValueError("duplicate record id")
            if service not in {"A", "B"} or outcome not in {"accepted", "rejected"}:
                raise ValueError("invalid service or outcome")
            rows.append({
                "id": rid,
                "day": bounded_integer(day, 1, 5, "day"),
                "service": service,
                "outcome": outcome,
                "size_kib": bounded_integer(size, 0, 10000, "size_kib"),
                "latency_ms": None if latency == "" else bounded_integer(latency, 0, 10000, "latency_ms"),
            })
            seen.add(rid)
    return rows


def summarize(validated: list[dict]) -> dict:
    """Precondition: rows returned by parse_attempts or an unchanged subset."""
    total = len(validated)
    rejected = sum(row["outcome"] == "rejected" for row in validated)
    measured = [row["latency_ms"] for row in validated if row["latency_ms"] is not None]
    return {
        "total": total,
        "accepted": total - rejected,
        "rejected": rejected,
        "reject_rate": rejected / total if total else None,
        "measured_count": len(measured),
        "mean_latency_ms": mean(measured) if measured else None,
    }


def build_report(blob: bytes, service: str = "all") -> dict:
    """Validate the entire input before applying the explicit service filter."""
    if service not in SERVICES:
        raise ValueError("invalid service selection")
    rows = parse_attempts(blob)
    selected = [r for r in rows if service == "all" or r["service"] == service]
    return {
        "service": service,
        "summary": summarize(selected),
        "daily": [
            {"day": day, **summarize([r for r in selected if r["day"] == day])}
            for day in DAYS
        ],
    }
```

Trace `r8,5,B,accepted,7,`: the final token is blank; the parser returns `latency_ms: None`. Its outcome remains accepted. `seen` protects record uniqueness before appending duplicates. The `with` block owns the temporary text stream. If conversion fails, no partial report is returned. A list of validated records is then filtered by service. `summarize` makes its calculations using only its argument; `mean()` is never called with an empty list. A Boolean in `sum` contributes 0 or 1. Returning a dictionary makes the six values available to different adapters. The five daily selections use the same `summarize`, which ensures the rate has one definition. Type hints document intent but do not enforce the contract at runtime.

### 6.3 File boundary — `quality_io.py`

Keep file reads and provenance outside the domain module. The path argument is the authorized project root, not an untrusted network location. This function reads at most 65,537 bytes; a file exceeding 65,536 bytes fails in the parser. The `with` statement closes the handle on normal and exceptional paths. The hash is calculated over the exact bytes used, not over a second read. Hashes identify content; they do not prove permission, authenticity, or code correctness.

<!-- script: quality_io.py -->
```python
"""Boundary for reading a named local fixture and recording the actual bytes."""
import hashlib
from pathlib import Path

from quality import MAX_BYTES, build_report

INPUTS = ("attempts.csv", "small.csv", "empty.csv", "malformed.csv")


def read_report(root: Path, input_name: str, service: str = "all") -> dict:
    if input_name not in INPUTS:
        raise ValueError("input name not allowed")
    path = root / input_name
    # Private teaching directory, no untrusted concurrent writers.
    if path.is_symlink() or not path.is_file():
        raise ValueError("input must be a regular local fixture")
    with path.open("rb") as handle:
        blob = handle.read(MAX_BYTES + 1)
    report = build_report(blob, service)
    return {"input": input_name, "input_sha256": hashlib.sha256(blob).hexdigest(), **report}
```

### 6.4 Command-line adapter — `report_cli.py`

The CLI adapter supplies explicit configuration and serializes the report as standard JSON. It neither calculates totals independently nor imports Matplotlib. Expected domain and file errors produce a sanitized diagnostic on standard error, nonzero exit status and no successful JSON output. Unexpected bugs are allowed to propagate instead of being hidden. A `main()` guard means importing the CLI does not actually run it. `allow_nan=False` prevents silent nonstandard JSON constants.

<!-- script: report_cli.py -->
```python
"""CLI adapter: configuration, error handling and serialization, not analytics."""
import argparse
import csv
import json
from pathlib import Path
import sys

from quality import SERVICES
from quality_io import INPUTS, read_report


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description="Summarize synthetic quality attempts")
    parser.add_argument("--input", choices=INPUTS, default="attempts.csv")
    parser.add_argument("--service", choices=SERVICES, default="all")
    args = parser.parse_args(argv)
    try:
        report = read_report(Path.cwd(), args.input, args.service)
        payload = json.dumps(report, sort_keys=True, allow_nan=False)
    except (OSError, ValueError, csv.Error) as exc:
        # Do not echo raw rows, private paths or exception values into shared logs.
        print(f"report failed ({type(exc).__name__})", file=sys.stderr)
        return 2
    print(payload)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 6.5 Presentation module — `quality_plot.py`

This function consumes the report object and returns a Matplotlib figure and axes. It does not read data, filter records, calculate a denominator or call `show()`. The caller owns a successfully returned figure and must close it. If an exception occurs during construction, the function closes the partly created figure and re-raises; the broad catch here exists only for cleanup, not suppression. Keep direct labels, zero baseline, integer count ticks and explicit sample size. For missing observations, zero counts and an undefined rate are displayed. File 06 owns multi-panel reporting and report export depth; here focus on reusing one figure function and inspecting its values.

<!-- script: quality_plot.py -->
```python
"""Presentation only: consume metrics, never recompute business logic."""
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator


def make_count_figure(report: dict):
    """Caller owns the returned figure; close it when finished."""
    summary = report["summary"]
    fig, ax = plt.subplots(figsize=(6.4, 3.8), layout="constrained")
    try:
        bars = ax.bar(["Accepted", "Rejected"], [summary["accepted"], summary["rejected"]],
                      color=["#326789", "#a54d28"], edgecolor="#202020")
        ax.bar_label(bars, padding=3)
        ax.set(title="Observed attempts by outcome", ylabel="Attempts (count)")
        ax.set_ylim(0, max(1, summary["accepted"], summary["rejected"]) * 1.25)
        ax.yaxis.set_major_locator(MaxNLocator(integer=True))
        rate = summary["reject_rate"]
        rate_text = "undefined" if rate is None else f"{rate:.1%}"
        ax.set_xlabel(f"Days 1–5 | service={report['service']} | n={summary['total']} | rejected={rate_text}")
        return fig, ax
    except BaseException:
        plt.close(fig)
        raise
```

### 6.6 Notebook adapter and independent verification — `notebook_workflow.py`

The following script builds a notebook from known local source strings, validates its document schema, writes a new source notebook, starts a fresh kernel with the documented working directory, then invokes the CLI in a separate process. It compares parsed JSON, checks the chosen scope, checks known-answer values and reconciliation, and requires inline PNG output. Only then does it write success evidence. It uses nbclient as an explicit execution driver, not Papermill or nbstripout. File 05 owns those integrations. The source template is simple enough to review directly. Do not alter it to execute an arbitrary downloaded notebook.

Inspect the four code-cell strings: (1) imports and identity, (2) configuration and call, (3) presentation, (4) JSON evidence. Notice that there is no definition of `summarize` inside any notebook cell. `read_report` uses the imported module internally. The `%matplotlib inline` instruction is an IPython magic, valid inside the Python IPython notebook, not general Python syntax in a `.py` script. The string is only sent to the kernel. Notebook metadata and cell identifiers may differ between generated source documents, so compare analytical evidence rather than requiring `.ipynb` byte equality.

The verifier intentionally restricts success to fixture/scope combinations with independent oracles. The CLI can process other allowed combinations, but the verifier rejects them until a known answer has been specified. The checked kernel interpreter and prefix must match the host interpreter. Unlike a symbolic-link-resolved executable path, the path comparison preserves the selected environment path. This is a scoped identity check, not a complete version/origin verification; supplement it with File 07's environment evidence. The `timeout` is per cell, not a global job deadline. Do not interpret it as a hard guarantee that all kernel operations finish within 60 seconds. The CLI subprocess has its own 30-second timeout. Both run in the lab root.

<!-- script: notebook_workflow.py -->
```python
"""Generate a reviewed notebook, execute it fresh, and compare with the CLI."""
import argparse
import hashlib
import json
import math
import os
from pathlib import Path
import subprocess
import sys

import nbformat
from nbclient import NotebookClient

from quality import SERVICES
from quality_io import INPUTS


def make_notebook(input_name: str, service: str):
    if input_name not in INPUTS or service not in SERVICES:
        raise ValueError("invalid notebook configuration")
    cell = nbformat.v4.new_code_cell
    return nbformat.v4.new_notebook(cells=[
        nbformat.v4.new_markdown_cell(
            "# Data-quality report\nSynthetic days 1–5. Validate all rows before filtering. "
            "An empty denominator is undefined; missing latency is excluded only from latency statistics."
        ),
        cell("""import json
import sys
from pathlib import Path
import quality
from quality_io import read_report
import matplotlib.pyplot as plt
from quality_plot import make_count_figure
%matplotlib inline
if Path(quality.__file__).resolve() != (Path.cwd() / 'quality.py').resolve():
    raise RuntimeError('unexpected quality module origin')
print('IDENTITY=' + json.dumps({'executable': sys.executable, 'prefix': sys.prefix}))"""),
        cell(f"input_name = {input_name!r}\nservice = {service!r}\n"
             "report = read_report(Path.cwd(), input_name, service)"),
        cell("""fig, ax = make_count_figure(report)
try:
    plt.show()
finally:
    plt.close(fig)"""),
        cell("""print('EVIDENCE=' + json.dumps(report, sort_keys=True, allow_nan=False))"""),
        nbformat.v4.new_markdown_cell(
            "Interpret the exact counts above before drawing conclusions. "
            "The report describes the synthetic fixture, not a live system."
        ),
    ])


def extract_record(notebook, prefix: str) -> dict:
    matches = []
    for cell in notebook.cells:
        for output in cell.get("outputs", []):
            if output.output_type == "stream" and output.name == "stdout":
                for line in output.text.splitlines():
                    if line.startswith(prefix):
                        matches.append(json.loads(line[len(prefix):]))
    if len(matches) != 1 or not isinstance(matches[0], dict):
        raise RuntimeError(f"expected exactly one {prefix} record")
    return matches[0]


def compare_known_answer(report: dict, input_name: str, service: str) -> None:
    # Independent hand-derived known answers for the lab fixtures.
    expected = {
        ("attempts.csv", "all"): (8, 6, 2, 0.25, 7, 2600 / 7),
        ("attempts.csv", "A"): (4, 3, 1, 0.25, 4, 400.0),
        ("attempts.csv", "B"): (4, 3, 1, 0.25, 3, 1000 / 3),
        ("small.csv", "all"): (5, 4, 1, 0.2, 5, 260.0),
        ("empty.csv", "all"): (0, 0, 0, None, 0, None),
    }
    key = (input_name, service)
    if key not in expected:
        raise ValueError("no independent oracle for this selection")
    fields = ("total", "accepted", "rejected", "reject_rate", "measured_count", "mean_latency_ms")
    for name, value in zip(fields, expected[key]):
        actual = report["summary"][name]
        if isinstance(value, float):
            ok = isinstance(actual, (int, float)) and math.isclose(actual, value, rel_tol=1e-12, abs_tol=1e-12)
        else:
            ok = actual == value
        if not ok:
            raise RuntimeError(f"known-answer mismatch: {name}")
    daily = report["daily"]
    if [item["day"] for item in daily] != [1, 2, 3, 4, 5]:
        raise RuntimeError("unexpected daily ordering")
    for name in ("total", "accepted", "rejected", "measured_count"):
        if sum(item[name] for item in daily) != report["summary"][name]:
            raise RuntimeError(f"daily reconciliation failed: {name}")
    for item in daily:
        expected_rate = item["rejected"] / item["total"] if item["total"] else None
        if item["reject_rate"] != expected_rate:
            raise RuntimeError("daily rate mismatch")


def verify(root: Path, input_name: str, service: str, kernel: str, output: Path) -> dict:
    # Only generated, locally reviewed synthetic notebook code is executed.
    if root.resolve() != Path(__file__).resolve().parent:
        raise ValueError("run from the documented project root")
    module_names = ("quality.py", "quality_io.py", "report_cli.py", "quality_plot.py", "notebook_workflow.py")
    hashes = {name: hashlib.sha256((root / name).read_bytes()).hexdigest() for name in module_names}
    source = make_notebook(input_name, service)
    nbformat.validate(source)
    output.mkdir(parents=False, exist_ok=False)
    with (output / "source.ipynb").open("x", encoding="utf-8") as handle:
        nbformat.write(source, handle)
    run = NotebookClient(source, kernel_name=kernel, timeout=60,
                         resources={"metadata": {"path": str(root)}}, allow_errors=False).execute()
    identity = extract_record(run, "IDENTITY=")
    normalized = lambda p: os.path.normcase(os.path.abspath(p))
    if normalized(identity["executable"]) != normalized(sys.executable) or normalized(identity["prefix"]) != normalized(sys.prefix):
        raise RuntimeError("kernel and CLI interpreter environment differ")
    notebook_report = extract_record(run, "EVIDENCE=")
    cli = subprocess.run([sys.executable, "-m", "report_cli", "--input", input_name,
                          "--service", service], cwd=root, capture_output=True, text=True,
                         timeout=30, check=True)
    cli_report = json.loads(cli.stdout)
    if cli_report != notebook_report:
        raise RuntimeError("notebook and CLI reports differ")
    if notebook_report["input"] != input_name or notebook_report["service"] != service:
        raise RuntimeError("configuration mismatch")
    compare_known_answer(notebook_report, input_name, service)
    if not any("image/png" in o.get("data", {}) for c in run.cells for o in c.get("outputs", [])):
        raise RuntimeError("expected an inline PNG")
    nbformat.validate(run)
    with (output / "executed.ipynb").open("x", encoding="utf-8") as handle:
        nbformat.write(run, handle)
    # Private local evidence; interpreter paths are not printed to shared logs.
    if hashes != {name: hashlib.sha256((root / name).read_bytes()).hexdigest() for name in module_names}:
        raise RuntimeError("source changed during execution")
    evidence = {"status": "passed", "report": notebook_report, "module_sha256": hashes,
                "source_sha256": hashlib.sha256((output / "source.ipynb").read_bytes()).hexdigest()}
    with (output / "evidence.json").open("x", encoding="utf-8") as handle:
        json.dump(evidence, handle, indent=2, sort_keys=True, allow_nan=False)
    return evidence


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", choices=INPUTS, default="attempts.csv")
    parser.add_argument("--service", choices=SERVICES, default="all")
    parser.add_argument("--kernel", required=True)
    parser.add_argument("--out", required=True, choices=("run-full", "run-small", "run-empty", "run-a", "run-b", "run-repeat", "run-failure"))
    args = parser.parse_args()
    result = verify(Path.cwd(), args.input, args.service, args.kernel, Path(args.out))
    print(json.dumps(result["report"], sort_keys=True, allow_nan=False))


if __name__ == "__main__":
    main()
```

The notebook generated by this script is an adapter, not the domain implementation. It contains Markdown narrative, four code cells, and final interpretation guidance. `NotebookClient.execute()` updates the in-memory notebook; the saved source remains clean because it was serialized before execution. The new output directory is exclusive. If execution, validation, or any write fails, the command fails rather than returning a pass. A failed run may leave a source or partial artifact behind; the absence of a complete successful manifest and successful exit status means it is not acceptable. The manifest is written last. This is not a transaction or tamper-proof log: verify contents and hashes, keep the workspace private, and do not treat an arbitrary `status` field as independent attestation. The code hashes before and after execution are a change-detection aid in this controlled workspace. The output notebook includes local absolute interpreter paths; treat it as private. Review and sanitize any shared evidence.

### 6.7 Regression suite — `test_quality.py`

Run the standard-library unit tests before executing the full notebook workflow. Most tests use bytes or tiny temporary directories; the two subprocess checks and chart check exercise integration boundaries. Fixture data is loaded from the lab directory in this test file. The import test checks that application output is not produced by imports; it does not establish the absence of every possible import-time side effect. The plot test selects the Agg backend before importing `pyplot`, then closes its figures. This lab assumes that the test process has not already initialized a conflicting interactive backend.

<!-- script: test_quality.py -->
```python
import copy
import hashlib
import json
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

from quality import FIELDS, MAX_BYTES, parse_attempts, summarize, build_report
from quality_io import read_report

HEADER = (",".join(FIELDS) + "\n").encode()
FULL = (Path(__file__).parent / "attempts.csv").read_bytes()


class QualityTests(unittest.TestCase):
    def test_full_known_answer(self):
        result = summarize(parse_attempts(FULL))
        self.assertEqual(result, {"total": 8, "accepted": 6, "rejected": 2,
                                  "reject_rate": 0.25, "measured_count": 7,
                                  "mean_latency_ms": 2600 / 7})

    def test_empty(self):
        self.assertEqual(summarize(parse_attempts(HEADER)),
                         {"total": 0, "accepted": 0, "rejected": 0, "reject_rate": None,
                          "measured_count": 0, "mean_latency_ms": None})

    def test_all_accepted_including_zero_latency(self):
        result = summarize(parse_attempts(HEADER + b"r1,1,A,accepted,0,0\n"))
        self.assertEqual((result["reject_rate"], result["measured_count"], result["mean_latency_ms"]), (0.0, 1, 0))

    def test_all_rejected_missing_latency(self):
        result = summarize(parse_attempts(HEADER + b"r1,5,B,rejected,10000,\n"))
        self.assertEqual((result["reject_rate"], result["measured_count"], result["mean_latency_ms"]), (1.0, 0, None))

    def test_bad_header_and_ragged(self):
        for blob in (b"", b"wrong\n", HEADER + b"r1,1,A,accepted,1\n", HEADER + b"r1,1,A,accepted,1,2,3\n"):
            with self.subTest(blob=blob), self.assertRaises(ValueError):
                parse_attempts(blob)

    def test_invalid_values(self):
        for row in (b"r0,1,A,accepted,1,1\n", b"r1001,1,A,accepted,1,1\n",
                    b"r1,0,A,accepted,1,1\n", b"r1,1,C,accepted,1,1\n",
                    b"r1,1,A,unknown,1,1\n", b"r1,1,A,accepted,-1,1\n",
                    b"r1,1,A,accepted,1,10001\n", b"r1,1,A,accepted,1,NaN\n"):
            with self.subTest(row=row), self.assertRaises(ValueError):
                parse_attempts(HEADER + row)

    def test_duplicate_and_encoding(self):
        row = b"r1,1,A,accepted,1,1\n"
        with self.assertRaisesRegex(ValueError, "duplicate"):
            parse_attempts(HEADER + row * 2)
        with self.assertRaises(UnicodeDecodeError):
            parse_attempts(HEADER + b"\xff")

    def test_byte_limit(self):
        with self.assertRaisesRegex(ValueError, "byte budget"):
            parse_attempts(b"x" * (MAX_BYTES + 1))

    def test_filter_and_daily(self):
        report = build_report(FULL, "A")
        self.assertEqual(report["summary"], {"total": 4, "accepted": 3, "rejected": 1,
                                            "reject_rate": 0.25, "measured_count": 4,
                                            "mean_latency_ms": 400})
        self.assertEqual([item["total"] for item in report["daily"]], [1, 1, 0, 1, 1])
        self.assertEqual([item["reject_rate"] for item in report["daily"]], [0.0, 0.0, None, 1.0, 0.0])
        with self.assertRaisesRegex(ValueError, "invalid service selection"):
            build_report(FULL, "C")
        with self.assertRaisesRegex(ValueError, "invalid service or outcome"):
            build_report(HEADER + b"r1,1,B,unknown,1,1\n", "A")

    def test_daily_known_answer(self):
        daily = build_report(FULL)["daily"]
        self.assertEqual([item["total"] for item in daily], [2, 2, 0, 2, 2])
        self.assertEqual([item["accepted"] for item in daily], [1, 2, 0, 1, 2])
        self.assertEqual([item["rejected"] for item in daily], [1, 0, 0, 1, 0])
        self.assertEqual([item["reject_rate"] for item in daily], [0.5, 0.0, None, 0.5, 0.0])
        self.assertEqual([item["measured_count"] for item in daily], [2, 2, 0, 2, 1])
        self.assertEqual([item["mean_latency_ms"] for item in daily], [150, 250, None, 450, 900])

    def test_row_limit(self):
        rows = b"".join(f"r{i},1,A,accepted,0,0\n".encode() for i in range(1, 1001))
        self.assertEqual(len(parse_attempts(HEADER + rows)), 1000)
        with self.assertRaisesRegex(ValueError, "row budget"):
            parse_attempts(HEADER + rows + b"r1,1,A,accepted,0,0\n")

    def test_nonmutation_and_repeat(self):
        rows = parse_attempts(FULL)
        original = copy.deepcopy(rows)
        first = summarize(rows)
        first["total"] = -1
        self.assertEqual(rows, original)
        self.assertEqual(summarize(rows)["total"], 8)

    def test_io_and_hash(self):
        with tempfile.TemporaryDirectory() as folder:
            root = Path(folder)
            (root / "attempts.csv").write_bytes(FULL)
            result = read_report(root, "attempts.csv")
            self.assertEqual(result["input_sha256"], hashlib.sha256(FULL).hexdigest())
            with self.assertRaisesRegex(ValueError, "input name not allowed"):
                read_report(root, "../attempts.csv")
            with self.assertRaisesRegex(ValueError, "regular local fixture"):
                read_report(root, "empty.csv")

    def test_cli_success_and_failure(self):
        root = Path(__file__).resolve().parent
        command = [sys.executable, "-m", "report_cli"]
        ok = subprocess.run(command, cwd=root, capture_output=True, text=True, timeout=30)
        self.assertEqual(ok.returncode, 0)
        self.assertEqual(json.loads(ok.stdout)["summary"]["reject_rate"], 0.25)
        bad = subprocess.run(command + ["--input", "malformed.csv"], cwd=root, capture_output=True, text=True, timeout=30)
        self.assertEqual(bad.returncode, 2)
        self.assertEqual(bad.stdout, "")
        self.assertIn("report failed", bad.stderr)

    def test_import_has_no_application_output(self):
        result = subprocess.run([sys.executable, "-c", "import quality, quality_io, report_cli"],
                                cwd=Path(__file__).resolve().parent, capture_output=True, text=True, timeout=30)
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "", ""))

    def test_chart_values_and_empty(self):
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        from quality_plot import make_count_figure
        for blob, expected in ((FULL, [6, 2]), (HEADER, [0, 0])):
            before = plt.get_fignums()
            fig, ax = make_count_figure(build_report(blob))
            try:
                self.assertEqual([bar.get_height() for bar in ax.patches], expected)
                self.assertEqual(ax.get_ylim()[0], 0)
                self.assertIn("undefined" if not sum(expected) else "25.0%", ax.get_xlabel())
            finally:
                plt.close(fig)
            self.assertEqual(plt.get_fignums(), before)


if __name__ == "__main__":
    unittest.main()
```

## 7. Execute the workflow and inspect the evidence

### 7.1 Run unit tests before opening the notebook

From the lab root with the intended interpreter active, run:

```shell
python -m unittest -v test_quality
python -O -m unittest -v test_quality
```

Expected: 16 tests, all passing in each invocation. The optimized command is a useful additional check that validation and unittest assertions do not rely on Python's removable `assert` statements. The second command does not prove that a child CLI process or notebook kernel is also optimized: those are separately launched processes. It is evidence about the test host and functions executed directly by it. Tests are executable specifications, not arbitrary print statements. Review failing tracebacks before re-running.

For a small demonstration, inspect the `test_all_rejected_missing_latency` test. It creates a one-record valid fixture. The rejected count is 1, total is 1, measured count is 0, and there is no measured mean. The expected rate of 1.0 is an independent result. If the implementation were dividing by accepted attempts, a denominator of zero would expose a problem. An empty-input test separately checks that a zero denominator is not treated as 0%.

### 7.2 Execute the CLI

```shell
python -m report_cli --input attempts.csv --service all
python -m report_cli --input small.csv --service all
python -m report_cli --input empty.csv --service all
python -m report_cli --input attempts.csv --service A
python -m report_cli --input malformed.csv --service all
```

The first four commands should exit successfully, printing one JSON object each. The final command should exit with status 2 and write `report failed (ValueError)` to standard error, with no JSON success output. A shell command returning failure is not an instruction to continue to the next production step. For exit status, use `echo $?` immediately after the command on POSIX or `$LASTEXITCODE` in PowerShell.

The expected summary inside the full CLI result (other fields intentionally omitted here) is:

```json
{
  "accepted": 6,
  "mean_latency_ms": 371.42857142857144,
  "measured_count": 7,
  "reject_rate": 0.25,
  "rejected": 2,
  "total": 8
}
```

The order of JSON object keys is not part of the analytical contract. A consumer should parse JSON rather than compare whitespace or rounded display strings. With exact integer inputs and this standard-library mean, the reference values are readily verified; use an explicitly justified tolerance when comparing floating-point calculations from other runtimes. Use full precision internally and round only for display.

### 7.3 Execute independent fresh notebooks

Use the kernel ID registered and checked during setup. The driver selects a fresh kernel and does not assume that the server process is running the same environment as the notebook kernel.

```shell
python notebook_workflow.py --kernel c02-2508 --input attempts.csv --out run-full
python notebook_workflow.py --kernel c02-2508 --input small.csv --out run-small
python notebook_workflow.py --kernel c02-2508 --input empty.csv --out run-empty
python notebook_workflow.py --kernel c02-2508 --input attempts.csv --service A --out run-a
python notebook_workflow.py --kernel c02-2508 --input attempts.csv --service B --out run-b
python notebook_workflow.py --kernel c02-2508 --input attempts.csv --out run-repeat
```

Each command creates a new directory and refuses to reuse an existing one. Each generates a notebook with four code cells and two narrative Markdown cells. Each should complete with the corresponding known-answer report. Do not edit a generated source notebook and assume that this verifier runs that edited file: this driver deliberately generates its own reviewed template. To experiment manually, open a source copy using Jupyter and run the cells in order, then use Restart Kernel and Run All (menu label depends on the frontend). If launching from the lab root, check the actual notebook kernel working directory before running; opening a notebook under a `run-full/` directory may start it in that directory. For manual exploration, make a reviewed copy of the source notebook at the lab root so its relative paths and module origin check are appropriate. The driver controls the kernel working directory explicitly. Do not modify `sys.path` to make a wrong location appear correct.

An execution result is considered successful only if:

- The CLI returns exit code 0, the notebook driver returns exit code 0, and the saved `evidence.json` is complete.
- Both entry points select the same input and service and their parsed reports match.
- The independent known-answer fields and daily reconciliation pass.
- Source notebook remains clean, executed notebook has outputs and at least one inline PNG, and the interpreter identity is the intended one.
- The recorded source/module hashes can be checked against the expected files; the input hash can be checked against the exact input fixture bytes used. The working directory is private and files remain unchanged throughout the experiment.

Run the failure case in a separate new directory:

```shell
python notebook_workflow.py --kernel c02-2508 --input malformed.csv --out run-failure
```

Expected: a nonzero exit and a notebook execution exception containing the underlying `ValueError` for the invalid outcome. The source may have been written, but no successful `evidence.json` should exist. Inspect the diagnostic privately. If the command fails because a kernel cannot start or a dependency is missing, that is a separate blocker, not proof of invalid-data detection. Do not mask it by catching every exception and returning success.

### 7.4 Interpret the run directory

| Artifact | Purpose | Verification |
|---|---|---|
| `source.ipynb` | Clean generated code and narrative | No outputs or execution counts in code cells before execution |
| `executed.ipynb` | Observed output and execution metadata | Correct code order, identity record, expected report, chart, no errors |
| `evidence.json` | Structured result and provenance | `status`, report, input hash, module hashes, source hash; inspect with actual exit status |

Do not share executed notebooks without reviewing code, output, metadata and local identity information. Do not assume that a hash or `status: passed` proves a file's correctness or provenance by itself. The manifest here is a teaching record, not a signed attestation. For a regulated or production environment, use trusted storage, authorization, complete dependency provenance, secure publication and independent review.

### 7.5 Walk through the computation and identify ownership

For the full scope, trace the following through the actual code, using a pencil or debugger rather than adding arbitrary print statements everywhere:

| Step | Function/module | Result or responsibility |
|---|---|---|
| 1 | CLI arguments / notebook configuration | `attempts.csv`, `all` |
| 2 | `read_report` | Read bounded bytes once |
| 3 | `parse_attempts` | Validate eight records; the measured count is not yet calculated |
| 4 | `build_report` | Select all eight; group over ordered days 1–5 |
| 5 | `summarize` | 8 total, 6 accepted, 2 rejected, 7 measured; rate 0.25 |
| 6 | `quality_io` | Associate input name and SHA-256 |
| 7 | CLI or notebook | Return JSON or render the same report |
| 8 | `make_count_figure` | Two bars of heights 6 and 2, count units and caption |
| 9 | Verification driver | Match JSON objects, independent oracle and daily reconciliation |

For service A, write the selected IDs yourself: r1, r3, r5, r7. There are four records; one rejected; four latency measurements; sum 1600 ms; mean 400 ms. Scope changes all related counts, not just the title. For service B, the missing measurement still contributes to total. In both filters the rate happens to equal the full rate. This equality is not a general rule: use the small fixture to verify a different rate. When plotting separate charts with different count maxima, they are independently valid; when placing them side by side, use a common scale as learned in File 06.

The figure is a count chart, not a trend, and uses labels in addition to color. It does not establish performance causality. The notebook emits structured text for exact reading. For empty input both bars are zero, the y-axis remains sensible and the caption is explicit that the rate is undefined. For comparison of multiple rates, consider a separately specified rate chart with sample sizes rather than replacing counts silently.

## 8. Deliberate regression experiment: shared defect, independent detection

This exercise is essential. Merely seeing matching JSON can create false confidence because both entry points share the same code.

1. First complete the passing tests in Section 7. Record the baseline exit status, test count and known answer. Do not change the canonical lesson or a frozen file.
2. Create a separate private scratch directory by copying only the six `.py` files and four CSV fixtures. Reuse the verified interpreter and kernel; do not copy the environment itself. Work from that new root. Ensure it contains no old bytecode or generated run directories.
3. In the scratch copy of `quality.py`, replace the `reject_rate` expression with the following deliberately wrong expression:

```python
"reject_rate": rejected / max(1, total - rejected) if total else None,
```

This is a fragment, not a standalone script. It divides by accepted attempts when positive and artificially substitutes 1 otherwise. For 6 accepted and 2 rejected, the incorrect answer is 2/6 ≈ 33.33%, whereas the contract requires 2/8 = 25%. The expression is syntactically valid. The problem is a semantic defect; the fallback can even make certain boundary cases look correct.

4. Run `python -m unittest -v test_quality` in the scratch directory. Expect nonzero exit with meaningful known-answer failures. Inspect the actual mismatches. Do not weaken the expectations to accommodate the mutant.
5. Run `python -m report_cli --input attempts.csv` and inspect the incorrect rate. Then run `python notebook_workflow.py --kernel c02-2508 --out run-failure` in that same scratch copy. The notebook and CLI should agree on the wrong result, but the independent oracle should reject it with `known-answer mismatch: reject_rate`. If execution fails before reaching this assertion, fix the infrastructure and retry in a fresh directory; it does not establish the target failure.
6. Restore the correct source from the original lab, not by guessing at the change. Either start with a fresh copy of the original files or remove only the scratch directory's own generated bytecode using your safe local cleanup procedure. Python may use stale bytecode in some rapid source edits, especially when file timestamps and sizes collide; restarting a kernel does not invalidate every cached `.pyc` under all circumstances. Never delete unrelated files. Re-run the tests and independent notebook verification with a new output path.
7. Compare expected and actual values, and record the mutation, meaningful failing assertions, correction, final passing test results and unchanged oracle. The failed run is not evidence of a completed project; it is evidence the verification can detect that defect.

The lesson is not to maximize the number of failures. One high-quality test that distinguishes intended from unintended behavior is more useful than dozens of shallow tests that only check whether the function returns a dictionary. Mutation testing here is a small manual exercise, not a comprehensive automated mutation-testing system.

## 9. Debugging, maintainability and resource trade-offs

| Symptom | First check | Remedy | Evidence to collect |
|---|---|---|---|
| `ModuleNotFoundError: quality` | Kernel cwd, `sys.executable`, local files | Start in correct lab root; select intended kernel | Interpreter and module origin |
| Unexpected module origin | `quality.__file__` | Resolve naming collision using supported imports | Expected path and restart |
| CLI JSON differs from notebook | Input hash, service, module code, interpreter | Correct configuration, restart, rerun both | Two complete reports and hashes |
| Chart looks correct but rate differs | Exact summary values and oracle | Fix computation, not axis/annotation | Known-answer test |
| `ValueError` for invalid outcome | Fixture schema and row construction | Repair or replace the malformed fixture; rerun clean | Intended exception and valid run |
| Source changed during execution | Module hashes, other editor or writer | Stop concurrent edits, rerun in a private stable workspace | Before/after hashes |
| Empty figure or no PNG output | Inline backend, display and cleanup | Use verified IPython kernel and Matplotlib; inspect saved output MIME data | Image and artist values |
| Tests say OK after a change but notebook seems stale | Source module cache and execution counts | Restart, use new run dir, check code/hash | Fresh execution and expected values |
| `CalledProcessError` or cell execution error | Inner CLI stderr or cell traceback | Resolve root cause rather than suppressing failure | Exit status and specific error |
| Output directory exists | Previous run artifacts | Choose a permitted unused run name or a new lab copy | Preserve old evidence |

If a new function fails, reproduce the smallest valid and invalid input in a plain Python process. Then inspect the parse output (without logging private data) before investigating the visualization or notebook. Work from the deepest failing layer outward: a failing unit test indicates the calculation or validation is not correct; a passing unit suite but failing integration can point to imports, adapter behavior, files or environment. A successful integration still requires the expected semantic result.

### 9.1 Complexity and resource use

Let `b` be input bytes, `n` validated rows and `d` the number of day buckets. File acquisition reads at most 65,537 bytes; decoding and CSV parsing process at most the bounded text, with `O(b)` memory for the bytes and decoded text plus row containers. The ID set uses `O(n)` additional memory, with average constant-time membership checks under normal hashing assumptions. The summary takes `O(n)` time and `O(n)` worst-case extra space for measured latency. Each day filters the selected records, so the simple daily loop is `O(d*n)` time and `O(n+d)` working/result space (temporary lists are not all retained simultaneously). Here `d=5` is fixed and the fixture is at most 1,000 rows. The implementation prioritizes clarity and preservation of behavior. At larger scale, group in a single pass or use streaming accumulators, tested for equivalent missing-data and denominator semantics. Do not claim this implementation is memory-constant or a large-data pipeline.

The notebook starts an IPython process and imports plotting dependencies; its startup and rendering can cost more than the small aggregation. The CLI avoids Jupyter and Matplotlib entirely, which is advantageous for automated batch use where a figure is not required. The driver intentionally runs the calculation twice for equivalence verification, so it is not the optimal design for production throughput. The notebook and CLI run with separate resource lifetimes; the figure is closed, files use context managers, and subprocess timeout is explicit. A full production job would additionally control overall resource limits, cancellation and artifact publication.

### 9.2 Configuration and extension decisions

Choose configuration fields based on real variability, not every literal in code. File names and service scope are runtime options; field definitions, limits, units and denominator semantics are part of the versioned domain contract. Avoid combining hidden environment variables, notebook globals and CLI defaults without a clear precedence rule. If adding a configuration file later, validate it at the adapter boundary, document precedence, record resolved settings and pass the same resolved configuration to both entry points. Keep secrets out of config files committed to source control. The lab does not require a new settings framework.

A function can be too small or too general: extracting every line can obscure the report's logic, whereas a monolithic `run_everything()` function prevents reuse. Prefer cohesive functions with a clear responsibility, explicit arguments and stable returns. Start with flat modules in one trusted lab root, then adopt package structure only when needed and consistent with Module 08. Do not prematurely design plugin systems, remote execution, cloud deployment, CI pipelines or a full reporting framework in this lesson.

## 10. Guided exercises

Use Python 3.13, the lab files and verified environment from Section 6 for all exercises. The standard library suffices for pure computation; use Matplotlib and the verified IPython/nbclient environment for integration. Keep each exercise in its own learner scratch workspace. Do not reuse completed run folders or use real data. Preserve source code and expected answers separately; do not commit private notebook outputs. The data contract, units, row and byte limits, and fail-fast policy in Section 3 remain in force unless a task explicitly asks you to revise the contract. A failed prerequisite must be recorded as blocked. The following guided tasks provide decomposition; independent tasks do not provide complete solutions.

### G1 — Characterize and extract a calculation

**Purpose / difficulty / prerequisite:** Beginner–intermediate refactoring; functions, dictionaries, lists, File 04. Learn to separate calculation from notebook state while preserving expected values.

**Problem:** A scratch notebook contains a global list of already validated records and computes a rejection count inside a display cell. Extract the computation into `quality.py` using the reference interface. Use the full fixture and compare to the earlier File 04 implementation, then use the header-only fixture. Do not alter the earlier canonical file.

**Inputs and output:** UTF-8 CSV bytes parsed under Section 3, or the corresponding unchanged validated rows; a dictionary of six summary values. For full fixture expect total 8, rejected 2, rate 0.25, measured count 7; for empty input expect zeros and undefined rate/mean. Missing latency is not zero.

**Guided steps:** First execute the original calculation from the scratch notebook; record its full result and hand-derived oracle. Identify the free variables in the calculation, transfer the function and needed imports to the module, replace the display cell with an import and function call, and compare outputs. Use a plain terminal to import the module and call the function with the parsed fixture. Restart the notebook kernel and repeat. Explain why the function takes `validated` rather than depending on the notebook's `rows` variable.

**Testing and failure cases:** Full and header-only inputs, one accepted record with 0 ms latency, malformed outcome passed through parser. Ensure the input list is unchanged. Confirm the module import does not produce a report. If the earlier notebook only works in an existing kernel, restart and establish the baseline before refactoring.

**Hints:** First list required inputs; then identify output fields; finally test the calculation independently of display. Do not call the old function from the new test to generate the expected answer.

**Resource/safety:** Use bounded fixtures in a private lab, context-managed reads, no hidden external state; close notebooks/kernels after use. **Deliverables and acceptance:** before/after summary table, source diff, four case results, clear explanation of preconditions and no changed contract. **Mastery:** reproduce a summary call in a plain Python process without copying a notebook cell.

### G2 — Prove that agreement is not enough

**Purpose / difficulty / prerequisite:** Intermediate regression testing; G1 and Sections 7–8. Learn common-mode defect detection and failure recovery.

**Problem:** Two entry points use the same module. Follow the controlled mutant experiment in Section 8 on a fresh private copy, and demonstrate why exact adapter agreement cannot establish correctness.

**Inputs/outputs:** The full and empty fixtures; baseline JSON result, mutation-induced nonzero test exit, verifier failure and restored success. The expected full rate is 0.25; mutant rate is about 0.333333. Empty should remain undefined; the mutation does not necessarily break every test.

**Requirements and guided steps:** Record baseline test status. Introduce only the specified denominator defect, run tests and CLI, and invoke the fresh notebook verifier. Explain which known-answer tests fail and why. Restore from original source, rerun and check that all results are correct. Review stderr and notebook exception; infrastructure failure is not a meaningful oracle failure.

**Hints:** Compare numerator and denominator rather than percentages as text. If a test still passes on an empty case, ask whether that behavior is correct. Inspect module origin and avoid cached code by using separate copies and fresh processes.

**Safety/cleanup:** No modification of the original lesson or test oracle, no broad deletion, no global environment changes, close kernels and figures, preserve only sanitized relevant evidence. **Deliverables and acceptance:** command transcript, observed failure message, correct expected value, minimal diff, restored passing tests and a successful independent notebook run. **Mastery:** explain why both adapters may have been wrong while producing equal JSON.

## 11. Independent programming exercises

Attempt without AI-generated solutions first. The reference lab is permitted as a concept reference, but implement the changes yourself and keep the test expectations independent. Each exercise inherits the environment, schemas, input constraints, safety, resource management and failure policy of Section 10. Use a separate copy per exercise, log failures accurately and restore the baseline if experimenting. Where a new contract is specified, document it explicitly before coding.

### I1 — Add a latency-threshold statistic

**Difficulty / prerequisites / goal:** Intermediate; parser and aggregation, missing values, functions and unittest. Extend a pure report without reintroducing duplicate computation.

**Problem:** Add a nonnegative integer configuration `threshold_ms` (0–10000 inclusive) and return `over_threshold_count` and `over_threshold_rate` for measured latencies strictly greater than the threshold. Define the rate denominator as measured latency count, not total attempts. `None` when no latency is measured. Preserve all existing summary fields. Pass explicit configuration through the CLI and notebook; do not recompute the new fields in plotting code.

**Input/output contract:** Same validated fixture; threshold 300 on full data yields over-threshold measurements 400, 500, 900, so count 3 and rate 3/7. A measurement exactly 300 is not over the threshold. Empty or all-missing input yields count 0 and rate `None`. Reject invalid threshold including Boolean values if exposing a direct Python API, negative, fractional or above bound.

**Functional and test requirements:** One shared calculation, consistent per-service selection, explicit threshold in report metadata, six pre-existing summary values unchanged, unit tests for normal, equality-at-threshold, zero, 10000, missing, invalid and repeated calls, CLI/notebook equivalence. Separate data selection from comparison; record configured units. **Graduated hints:** (1) identify measured values; (2) compare only those values; (3) compute the rate using the same count definition as the contract. If testing threshold 0, remember the distinction between zero and missing.

**Performance/safety:** Stay inside the original bounds, do not read new files inside the calculation, do not introduce a network dependency. **Deliverables / acceptance:** implementation diff, test output, independently computed known answers, two verified adapter outputs for distinct threshold values, no duplicated statistic. **Mastery:** justify threshold denominator and error policy without AI.

### I2 — Replace repeated grouping with a single-pass approach

**Difficulty / prerequisites / goal:** Intermediate–advanced; list/dictionary processing, loops and Big-O reasoning. Reduce repeated filtering without changing semantics.

**Problem:** Add a separate candidate function for day grouping that visits each selected record once to organize group inputs; keep `summarize` as the shared metric definition. Compare the candidate and original daily output before replacing anything. Preserve exactly days 1 through 5 including the missing day. Do not change the order of output entries.

**Input/output:** Full fixture yields ordered daily totals 2, 2, 0, 2, 2; empty yields five zero-total entries and undefined rates. Test service A (daily totals 1, 1, 0, 1, 1), service B, and a valid fixture with all rows on one day. Malformed input fails before grouping. **Functional requirements:** no hidden global data, deterministic output ordering, no mutation of validated inputs, full and filtered results equal to independent expected daily values. Explain the time and memory trade-offs of bucket lists vs one accumulator per group. Do not assert that the implementation is streaming merely because it uses one grouping pass.

**Hints:** Establish all day buckets before reading records; use the existing day field as key; reuse `summarize` after grouping. Measure only in a controlled lab; never infer production latency from a tiny sample. **Failure scenarios:** missing bucket, swapped day order, lost row, mutated input, invalid date index. **Deliverables / acceptance:** two implementation descriptions, known-answer and equivalence tests, complexity argument, clean-kernel proof. **Mastery:** distinguish `O(d*n)` from `O(n+d)` grouping while accounting for summary work and memory.

### I3 — Add strict configuration validation at the boundary

**Difficulty / prerequisites / goal:** Intermediate; dictionaries, JSON, exceptions and CLI options. Eliminate ambiguous configuration without coupling domain logic to JSON files.

**Problem:** Add support for one small local JSON configuration with exactly `input` and `service` keys. Define precedence as explicit CLI option > configuration value > documented default. Resolve and validate configuration once at the adapter boundary, then pass normal arguments to `read_report`. The notebook uses the same resolved-config helper; do not duplicate validation or change `summarize`.

**Inputs/outputs:** Example config `{"input":"small.csv","service":"all"}` yields 5 attempts and 20% rate; an explicit service override selects only that service. A missing key follows your stated contract (for this task, fail when a provided config omits either key); reject extra keys, wrong types, traversal file names, malformed JSON, and oversized config (choose at most 4 KiB). Duplicate JSON keys must be rejected or explicitly documented and tested under a deliberate alternative policy. Never put credentials in the file.

**Functional/test requirements:** one helper that resolves configuration; exact documented precedence; no reading configuration at module import; normal override, no config, missing/extra key, malformed file, disallowed name and boundary size tests; CLI nonzero exit and no success JSON for invalid input; fresh-kernel equivalence. **Hints:** distinguish absent flags from explicit default values in argument parsing; validate after merging authorized options; do not expand untrusted paths. **Resources and safety:** private fixed config path, bounded read, UTF-8, no `eval`, no global install. **Deliverables / acceptance:** documented schema and precedence, tests and executed CLI/notebook examples with independent oracles. **Mastery:** explain why configuration resolution is adapter work rather than aggregation work.

### I4 — Build an independent presentation and artifact test

**Difficulty / prerequisites / goal:** Intermediate–advanced; Files 01, 06 and 08, Matplotlib and tests. Ensure charts remain tied to shared computation and failure paths release resources.

**Problem:** Add a separate pure-presentation function consuming the daily report and plotting ordered daily rejection rates with an explicit gap on missing days. Export a PNG from a controlled CLI presentation adapter, leaving the existing metric CLI contract intact. Do not calculate rates inside the plot function. Require output creation in a new private directory; no silent overwrite.

**Inputs/outputs:** Full report daily rates `[0.5, 0.0, None, 0.5, 0.0]` on days 1–5; the plotted representation must show no observation on day 3 rather than zero. Empty input has five undefined rates. Display rate units (fraction or percent, consistently), sample counts, meaningful scale and labels. A static PNG plus exact-value text or JSON accompanies the chart.

**Tests:** Inspect artist data and labels, day order, fixed percent/fraction range, handling `None` as gap, all-empty behavior, figure cleanup on success and deliberately induced presentation error, existing output directory rejection. Verify the PNG decodes using an installed trusted image reader; inspect normal and empty chart at intended size. Use a separate temporary directory and explicitly close returned figures. **Hints:** reuse `daily` without modifying it; convert undefined to a plotting representation that does not draw a false zero; test coordinates rather than only pixels. **Deliverables / acceptance:** presentation function, tests, two images with accompanying metrics, explanation of ownership/cleanup and no rate recomputation. **Mastery:** trace a plotted point to its exact daily aggregate and explain how failure cleanup works.

## 12. Integrated mini-project — Modular quality report v2

**Project purpose:** Independently build a slightly extended report pipeline in a scratch repository, preparing for `Projects/01-reproducible-data-quality-notebook.md` without pre-solving that project. This is a lesson activity, not the scheduled project file, and it is not completed merely by copying the guided code.

**Prerequisites / difficulty:** Intermediate–advanced; Sections 2–11, CSV and JSON, functions/imports, unit tests, Matplotlib and clean kernels. If the kernel cannot be verified, finish the pure core and record integration as blocked. If File 05 tools are missing, do not claim automation or output stripping has been completed. **Environment:** Python 3.13, standard library plus verified notebook and plotting dependencies; no additional external services.

**Scenario:** Your team needs a reusable data-quality function consumed by both an exploratory notebook and a small batch command. A second batch contains four accepted and one rejected attempt. A third batch may be empty. Both entry points must return stable metrics, and a chart must be based on the same results. The report consumer needs a configurable measured-latency threshold (I1) and one other improvement chosen from I2–I4. Write the specification before implementation.

**Input contract:** Use the supplied fixtures or a new synthetic fixture with known counts and independently calculated latency values. Keep all original schema constraints and distinguish malformed records from valid rejected attempts. Include one header-only fixture, all-accepted fixture, all-rejected fixture and a malformed fixture. Document the selected threshold and filter. **Output contract:** unchanged six core summary fields plus the specified extension, daily grouping, input provenance, stable JSON structure and a readable count or daily figure. Document every new field, unit and missing-value rule. For the five-record fixture, acceptance requires total 5, rejected 1, rate 0.2. For zero records, the core rate is `None`.

**Implementation milestones:**

1. Write input/output and exception contracts, dependency direction and hand-derived oracles. Characterize original behavior on three supplied valid fixtures.
2. Extract or reuse the core computation as an importable module with no notebook state or presentation dependency. Add the extension and tests first or alongside implementation. Ensure core tests run without launching a notebook.
3. Implement one CLI and one notebook adapter with explicit configuration, not duplicated business logic. Use the documented root/import policy and verify the selected kernel identity. Keep exploratory narrative separate.
4. Generate a figure from one validated report, label units and sample sizes, test artist values and cleanup. Keep machine-readable metrics and chart evidence consistent.
5. Run normal, empty, all-valid, all-rejected and invalid-input cases. Verify two independent configuration choices from fresh kernels, compare CLI results and independent known answers. Show a meaningful failing test for a deliberate aggregation defect, restore source and rerun. Capture full precision rather than rounded percentages as the verification oracle.
6. Preserve source notebook separately from execution evidence, record interpreter, resolved direct and transitive dependencies, actual input and source hashes, commands, exit status and known limitations. No secrets or real data. Review outputs before sharing; do not fake successful output stripping if its tool is absent.

**Testing and acceptance matrix:**

| Gate | Required observed evidence |
|---|---|
| Domain contract | Independent normal, boundary and failure cases; Five-attempt, one-rejected fixture rate 0.2; empty undefined |
| Refactor parity | Core values preserved; test oracle not derived from the implementation under test |
| Integration | Two explicit configurations; fresh kernel and CLI outputs match independent expected metrics |
| Regression | Intentional defect triggers meaningful test failure; restored code passes |
| Visualization | Heights or coordinates match verified values; axes, labels and empty behavior inspected |
| Safety | Bounded reads, explicit validation, no unsafe path hacks, no clobbering, figure cleanup |
| Provenance | Source and input hashes, versions and actual exit statuses, reviewed sanitized evidence |
| Independence | Explain and modify the module and write a negative test without AI |

**Resource requirements:** Max 64 KiB and 1,000 attempts per fixture; use new authorized run directories and explicit timeouts; no network fetch of data, no production deployment, no global package changes. Keep the code and fixtures in a private workspace and terminate kernels/close figures when done. Review partial outputs after failure; never publish them as successful evidence. **Deliverables:** contract and dependency diagram, reusable modules, test suite, clean notebook, CLI entry point, verified metrics and images, evidence record and limitations. **Acceptance:** all applicable gates have observed evidence; a mandatory blocked gate cannot be averaged away. **Mastery:** defend the interface and test oracle and independently implement one small change without breaking the existing contract.

## 13. Real engineering applications and boundaries

The pattern generalizes across engineering roles without requiring the production technology stacks at this stage:

| Application | Shared computation | Notebook use | Other consumer | Typical risk |
|---|---|---|---|---|
| Data quality reporting | Validating and summarizing records | Investigate anomalous batches | Batch CLI | Changing denominator across reports |
| ML experiment analysis | Compute metrics from fixed predictions and labels | Compare experiments and inspect errors | Automated evaluation script | Label alignment or train/test leakage |
| AI evaluation | Aggregate measured outcomes and costs | Analyze failure examples | Regression evaluation job | Inconsistent treatment of missing scores |
| Platform engineering | Aggregate synthetic operational measurements | Investigate a suspected regression | Scheduled report | Missing observations interpreted as zero |
| ETL development | Reusable transformation and validation | Explore source schema | Pipeline task | Notebook-only hidden state and schema drift |

The design lesson is reusable: establish the contract, separate computation and adapters, validate before aggregation, use independent oracles and verify execution context. It does not mean the lab's simple dictionary schema or private-file safety is sufficient for enterprise production. Distributed data, time windows, concurrency, real security controls, release processes and monitoring are covered later in their owning disciplines. The notebook is an investigative and communication tool, not a substitute for a reliable service or automated production pipeline.

## 14. Evidence integrity and AI-assisted coding discipline

Before asking an AI assistant to implement a change, write the contract, expected numbers and failure examples yourself. A generated implementation may make both CLI and notebook agree on a wrong calculation. A generated test may accidentally assert against the same incorrect function, remove meaningful failure tests, over-mock the behavior or accept any output with a matching key. Review changes to tests with the same care as implementation. Never ask an agent to disable validation or change expected answers merely to turn a test green.

Use the following evidence template in your learner-owned lab. Fill with observed values; do not copy a claimed passing status from a lesson. If unavailable, write `blocked` and the specific reason.

```text
Lesson and exercise:
Contract version and selected input/service:
Manual expected counts, rate, measured count and mean:
Interpreter/version and verified kernel ID:
Dependencies, source hashes, input hash:
Actual commands and exit status:
Unit tests: number, failure cases, status:
Fresh notebook run IDs and actual reported values:
CLI result and comparison status:
Deliberate mutation and meaningful failure observed:
Restoration and passing regression evidence:
Chart values and visual inspection notes:
Resource cleanup and private-output review:
Known limitations or blockers:
Independent teach-back and modifications completed:
```

If using AI to review code, give it only synthetic or authorized data, request minimal diffs, inspect all imports and dependency changes, check proposed commands before execution and verify that no tests were weakened. Use local reviewed tooling, not arbitrary downloaded notebooks or unknown packages. Save a known-good baseline before modifications. Run the core tests and notebook integration yourself and explain the failures in your own words. Treat AI's statements about execution as unverified unless backed by actual output. An independent explanation and change demonstration are required for mastery.

## 15. Knowledge assessment and mastery verification

Answer without looking at the cues first. For coding questions use a tiny executable example and explain what fails under a deliberately wrong implementation. Answer cues guide self-review; they are not complete solutions to the independent exercises.

| Question | Answer cue |
|---|---|
| 1. Why can a clean-kernel notebook still be difficult to maintain? | Duplicated business logic, tight coupling and unstable interfaces are separate problems from hidden state. |
| 2. What belongs in a reusable module rather than an exploratory notebook? | Stable repeated logic with explicit contracts; narrative and investigation remain in notebook. |
| 3. Why is `summarize` not a general raw-record validator? | It expects validated rows or an unchanged subset; validation is the parser/boundary responsibility. |
| 4. How does a valid rejected attempt differ from malformed CSV? | The former is a counted observation; the latter violates the input contract and fails the batch. |
| 5. What is the difference between `None` and `0.0` in a rate? | No denominator versus a positive denominator with zero rejected attempts. |
| 6. Why exclude missing but retain zero latency? | Missing is absence of a measurement; zero is a valid value in the defined contract. |
| 7. Why return a dictionary instead of printing from the domain function? | Different consumers can use structured values without parsing display text. |
| 8. What does the `__main__` guard prevent? | Unintended execution of CLI orchestration on ordinary import. |
| 9. Why might editing `quality.py` not change a currently running notebook's calculation? | Imported module and names can be cached; restart and re-run. |
| 10. How would you investigate an import from an unexpected module path? | Check origin, working directory and interpreter; fix supported configuration, not ad hoc paths. |
| 11. If notebook and CLI match, why could both be wrong? | They share the same implementation; independent oracle is required. |
| 12. What would a 2-rejected, 6-accepted denominator defect produce? | Dividing by accepted gives 2/6 rather than 2/8. |
| 13. What is the role of an independent known-answer test? | Establish correct expected values without deriving them from the function under test. |
| 14. Why does the parser validate before applying the service filter? | A malformed row outside the selected scope still violates the declared batch contract. |
| 15. Which layer owns chart display and figure cleanup? | Presentation creates figure; successful caller owns display/close; construction failure cleans up locally. |
| 16. Why are hashes and a success manifest not a complete reproducibility guarantee? | They identify selected artifacts/status, not complete environment, correctness, permission or authenticity. |

### Mastery gate (learner verification)

- Explain the architecture and the responsibility of each module without AI assistance. Draw the dependency arrows and identify the one definition of rejection rate.
- Recreate the six scripts in a private lab, run the tests and explain the expected full, small, empty, all-accepted and all-rejected cases. Confirm that malformed input does not generate a success artifact.
- Demonstrate parity with the earlier notebook behavior and correct known answers, then execute two different configurations in fresh kernels and compare with the CLI.
- Demonstrate a deliberate defect causing a meaningful failing test and independent oracle rejection; restore and show the passing regression suite.
- Complete the independent exercises or equivalent approved tasks and the mini-project. Modify one computation and write a negative test without assistance.
- Explain the difference between verified execution in an existing environment and successful recreation of that environment. Document all blockers and unresolved checks.

Suggested self-assessment threshold: answer at least 13 of 16 questions correctly and explain all safety-, denominator-, failure- and evidence-related concepts correctly. Practical gates cannot be substituted by a high question score. Apply the stage's approved completion gate if it specifies stricter or different requirements. Do not claim mastery until your own evidence has been reviewed.

## 16. Downstream learning and next dependency

This completes the theoretical sequence of SC02; design completion is not learner completion. The next scheduled file is `../Projects/01-reproducible-data-quality-notebook.md`, the module's independent project brief. It integrates the preceding lessons into a verified report: a shared validated module, fixture with 4 accepted and 1 rejected, empty denominator handling, reproducible kernel execution, chart evidence, Papermill parameterization and nbstripout source-output hygiene. File 05's native-tool checks and File 07's environment-recreation checks remain separate gates; do not treat a successful File 08 lab as verification of them. Reuse the existing knowledge from Modules 07, 08, 09, 14 and 15 as appropriate. Complete the appropriate practical prerequisites before undertaking the project. The module's actual completion criteria will be defined in its scheduled completion-gate file and applicable shared standards.
