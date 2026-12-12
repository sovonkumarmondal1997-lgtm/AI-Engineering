# Project 01 — Reproducible Data Quality Notebook

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Directory:** `Projects/`  
**Inventory:** category 83/88 · module 09/14  
**Project level:** integrated foundational software engineering · intermediate within this module  
**Suggested effort:** 8–12 focused hours after prerequisites, plus dependency troubleshooting or remediation as needed.  
**Learner implementation status:** not started; all examples of results and acceptance checks below are specifications, not evidence of learner execution.

## 1. Project overview and engineering problem

You are responsible for inspecting small daily batches of synthetic processing records before they can be used by an analytics or machine learning team. Some records contain missing optional measurements, invalid fields or repeated identifiers. A colleague currently changes a file name in a notebook, reruns selected cells and sends a screenshot. Nobody can reliably determine which input was analyzed, which Python environment ran the calculation, whether invalid rows were counted correctly, or whether the screenshot represents the latest result.

Build a local, reproducible data-quality reporting workflow that accepts a documented CSV fixture, classifies each candidate row, calculates independently verified metrics, generates a clear report figure, and produces an executed notebook whose results can be regenerated. Another engineer should be able to read your documentation, create a compatible environment, run your tests, select the intended kernel and reproduce the expected analytical output without relying on your live notebook session.

The objective is not to make a dashboard application, a distributed data-quality platform, or a production observability service. The objective is to establish the engineering foundations on which those systems depend: contracts, validation, reusable functions, honest measurements, clear visualization and verifiable execution.

**Important domain distinction:** In the previous lessons, `outcome` was a pre-existing observation about a processing attempt. A malformed row in that schema was a contract violation. In this project, an input row is a candidate for admission into a quality-controlled dataset, and you must **derive** its accepted/rejected decision. A rejected row here means that the candidate violates this project's admission rules, not that an external operation reported failure. Do not reuse the previous `outcome` field or silently change the old module's meaning. Preserve the invariant `accepted + rejected = total` for every successfully parsed candidate batch and the previous convention that an empty denominator has an undefined rate. Mean latency here is over accepted candidates with a usable measurement, unlike the earlier reports over measured attempts of either outcome. This is a new, explicitly named measurement population.

### 1.1 Learning objectives

After independently completing and defending the project, you should be able to:

- Describe a structured input contract, distinguish missing values, invalid fields and duplicate records, and enforce a deliberate failure policy.
- Independently predict quality metrics and descriptive statistics before running an implementation.
- Separate pure computation from filesystem access, visualization, the notebook and the CLI.
- Use one tested `summarize()` implementation from both the notebook and a normal Python entry point.
- Produce a static Matplotlib chart and compare a second visual approach using Seaborn or Plotly without changing metric definitions.
- Parameterize a notebook, verify its active interpreter, restart its kernel and execute it from beginning to end.
- Run two different inputs through Papermill, strip outputs from a source copy using nbstripout, inspect the Git diff and retain authorized evidence separately.
- Recreate an isolated dependency environment and repeat the workflow, reporting actual blockers rather than inventing reproducibility.
- Detect a shared calculation defect using a test whose expected answer was obtained independently of the implementation.
- Explain resource bounds, failure cleanup, privacy constraints and the limits of the evidence produced.

### 1.2 Project status versus learning status

The project brief is not an implementation repository. You must create the working files yourself in a separate private directory. The fixtures and known answers are supplied as a specification and test oracle. They are not a complete solution, nor proof that your implementation works. The only guided code below is a small, unrelated calculation used to practice the verification method and a parameter-cell skeleton. All domain implementation, integration and tests remain your work. Do not count a generated notebook, a passing demonstration or a plausible screenshot as project acceptance.

## 2. Curriculum integration and prerequisites

| Dependency | What you must reuse in this project | Readiness check |
|---|---|---|
| C01 programming foundations; functions and collections | Iteration, conditionals, dictionaries, sets, explicit return values | Explain how to count occurrences without modifying input records. |
| Module 06 — Exceptions, Validation and Resource Management | Validation, specific exceptions, `with`, `finally`, cleanup | Show how a missing file differs from an invalid row. |
| Module 07 — Text Files, Structured Data and CLI Programs | CSV, JSON, encoding, paths, `argparse`, output and exit status | Read a small CSV using the standard library, not comma splitting. |
| Module 08 — environment/import/packaging foundations | venv, module imports, dependency records and entry points | Identify the Python executable and import a local module from the project root. |
| Module 09 — testing foundations | Independent known answers, unittest, failure tests | Write a test that fails when an implementation changes a denominator. |
| Module 14 — Standard Library Toolkit | `statistics`, `collections`, `hashlib`, time, paths | Calculate a median, a fraction, and a SHA-256 digest. |
| Module 15 — Bytes, Binary Data and Advanced Text Processing | UTF-8 decoding, byte limits and controlled parsing | Explain why a byte limit differs from a character limit. |
| [25.01 — Matplotlib figure and axes model](../SC01-Visualization-Fundamentals-and-Chart-Libraries/01-matplotlib-figure-and-axes-model.md) | Explicit Figure/Axes, save and close | Generate and close a labeled figure. |
| [25.02 — Choosing the right chart](../SC01-Visualization-Fundamentals-and-Chart-Libraries/02-choosing-the-right-chart.md) | Counts, missing values, axes, denominators | Defend a zero-based count chart. |
| [25.03 — Seaborn and Plotly](../SC01-Visualization-Fundamentals-and-Chart-Libraries/03-seaborn-and-plotly.md) | Statistical versus interactive plotting, privacy | Explain how automatic aggregation can change plotted values. |
| [25.06 — Figures for reports and dashboards](../SC01-Visualization-Fundamentals-and-Chart-Libraries/06-figures-for-reports-and-dashboards.md) | Report captions, consistent units, visual evidence | Trace each plotted value to an aggregate. |
| [25.04 — Jupyter notebook workflows](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md) | Cell state and clean-kernel execution | Reproduce a hidden dependency in a scratch notebook and repair it. |
| [25.05 — Papermill and nbstripout](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/05-reproducible-notebooks-with-papermill-and-nbstripout.md) | Parameters, executed outputs, Git diff | Explain why output stripping does not reproduce a run. |
| [25.07 — Kernel environments](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) | Environment identity, pinned dependencies, input manifests | Show the selected kernel uses the intended environment. |
| [25.08 — Reusable notebook logic](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/08-moving-reusable-notebook-logic-into-tested-modules.md) | Pure functions, shared logic, independent oracles | Explain why CLI/notebook agreement is necessary but not sufficient. |

If any prerequisite is unavailable, record it and remediate the dependency before claiming the associated gate. File design order is not evidence that you have already mastered the contents. Git basics are required for the source-cleaning activity. The eventual stage projects `Data-quality-and-transformation-pipeline` and `production-python-application` reuse these habits; later NumPy/Pandas, data engineering and ML experiment tracking extend them. No advanced packaging or deployment is required here.

## 3. Functional and non-functional requirements

| ID | Mandatory functional requirement |
|---|---|
| F01 | Inspect the bounded, local CSV bytes; verify the encoding, exact header, record shape and input identity. |
| F02 | Derive a quality decision for each candidate according to Section 5; detect missing fields, invalid values and duplicates, with distinct reason codes. |
| F03 | Report totals, rejection fraction, missing counts, reason counts, measured latency count, mean and median; preserve defined null behavior and reconcile counts. |
| F04 | Expose reusable computation in an importable module; invoke the same logic in CLI and notebook without copied rules. |
| F05 | Generate a labeled static PNG from the tested summary; make an additional Seaborn or Plotly comparison for the same aggregate. |
| F06 | Create a source notebook with one tagged parameter cell, provenance, active kernel check, summary table, visualization and written interpretation. |
| F07 | Demonstrate restart-and-run-all in the intended kernel and execute at least two different fixtures natively with Papermill, keeping separate outputs. |
| F08 | Use nbstripout on a source copy; verify stripping, inspect Git diff and preserve sanitized executed evidence. |
| F09 | Record exact environment, inputs, source hashes, execution status, test results and artifacts; recreate a fresh environment and rerun the core workflow and two parameter sets. |
| F10 | Test success, empty, all-valid, all-invalid, duplicate, missing, malformed and resource/failure cases, including a deliberately introduced and restored calculation defect. |

| ID | Non-functional requirement |
|---|---|
| N01 — Correctness | Known-answer checks independent of computed results; exact integer equality; documented floating tolerance. |
| N02 — Maintainability | Clear interfaces, single responsibility, import-safe modules, no notebook-only business-rule globals. |
| N03 — Reproducibility | Explicit input, parameters, kernel, resolved versions, environment and commands; no hidden state or implicit network data. |
| N04 — Safety | Synthetic data only, trusted private workspace, bounded reads, no arbitrary paths or overwrites, no private outputs or credentials. |
| N05 — Usability | Actionable concise errors and charts readable at intended size; JSON output machine readable. |
| N06 — Resource use | Small bounded fixture and figure sizes, bounded execution, cleanup on success/failure. No throughput or availability guarantee. |

Out of scope: web APIs, databases, dashboards served to users, authentication, distributed processing, automated retraining, advanced statistical inference, complex packaging, cloud compute and production deployment. Optional HTML is a local synthetic report only.

## 4. Tools, environment and workspace

### 4.1 Technology stack

| Component | Role |
|---|---|
| Python 3.13 | Standard library computation, validation and orchestration |
| `csv`, `io`, `pathlib`, `re` | Structured parsing, explicit paths and field rules |
| `collections`, `statistics`, `math`, `json`, `hashlib` | Counting, descriptive statistics, serialization and input identity |
| `argparse`, `unittest`, `tempfile`, `subprocess` (if needed) | CLI, independent verification, safe test workspace |
| Matplotlib | Mandatory report PNG; use explicit Figure/Axes |
| Seaborn or Plotly | Mandatory visual comparison in the learner workflow; choose one, optional HTML if Plotly |
| Jupyter Notebook, IPython and ipykernel | Interactive notebook and selected Python kernel |
| Papermill | Mandatory native parameterized execution |
| nbstripout | Mandatory native source-copy cleanup |
| Git | Local review of source changes; no remote required |
| nbformat/nbclient (optional diagnostic) | Inspect notebook structure or run an independent headless check; not a replacement for Papermill or nbstripout |

The teaching baseline is Python 3.13. Papermill 2.7.0 is the documented API/CLI target. Use a compatible approved release of nbstripout and other libraries; record exact resolved versions rather than assuming the newest release works. Reuse the dependency procedures from File 07. A `pip freeze` snapshot is evidence, not a universal lockfile. Direct and transitive dependencies must be resolvable for the target platform. Do not copy an environment directory between machines.

### 4.2 Computing environment and resource budget

A personal computer with a supported Python interpreter, sufficient space for packages and a browser (for the interactive notebook) is sufficient; GPU, paid API and cloud account are not needed. An illustrative planning allowance is 2 GiB free RAM beyond the operating system and 2 GiB free disk for a small plotting/notebook environment, not a measured minimum or guarantee. Check actual disk and memory before creating a second environment. If space is insufficient, recreate sequentially after preserving evidence instead of weakening the isolation check. Use approved package sources for installation only; all data processing and charts run locally without network access. Never install into a production or system Python.

Project limits: at most 64 KiB (65,536 bytes) per fixture, at most 1,000 candidates, at most 10×8-inch figure at 150 dpi, one main figure per run and at most one comparison figure. Optional self-contained HTML at most 10 MiB; a larger file must be rejected or omitted with a documented optional-artifact limitation. For automated notebook execution, 60 seconds kernel startup and 60 seconds per code cell are initial budgets; inspect tool help, record changes if a slower machine requires them, and stop/cancel unresponsive runs. Per-cell limits are not whole-run time limits. Use at most 10 executable notebook cells for the core; a driver may impose a separate 10-minute wall-time cap with proper subprocess/kernel cleanup, or supervise manually and interrupt at the cap. Do not imply a manual timer is a hard process sandbox. No unbounded retries or endless notebook loops.

### 4.3 Learner-owned workspace

The following is a suggested implementation structure, not an addition to the curriculum tree. Create it outside the curriculum directory, e.g. `quality-notebook-lab/`. Names used in later commands are the proposed interface; if you choose a different internal layout, document equivalent commands and keep the public contracts.

```text
quality-notebook-lab/
├── README.md                 # your runbook, not the curriculum Projects/README.md
├── .gitignore
├── requirements.in           # reviewed direct requirements
├── requirements-resolved.txt # complete recorded dependency snapshot
├── quality.py                # parsing, validation, classification, statistics
├── quality_io.py             # bounded input acquisition, provenance
├── quality_plot.py           # static plot and comparison adapter
├── report_cli.py             # command-line entry point
├── test_quality.py           # independent unit and integration tests
├── report.ipynb              # clean, parameterized source notebook
├── data/                     # synthetic files created from Section 7
│   ├── mixed.csv
│   ├── comparison.csv
│   ├── empty.csv
│   ├── all-valid.csv
│   ├── all-invalid.csv
│   ├── multi-issue.csv
│   └── malformed.csv
├── runs/                     # private, ignored, one new directory per execution
└── evidence/                 # sanitized, reviewed evidence; private by default
```

Use a local `.gitignore` for `.venv/`, `.venv-recreated/`, `__pycache__/`, `.ipynb_checkpoints/`, `runs/`, `evidence/` and temporary copies. If an ignored file is already tracked, ignoring it does not remove it from Git history. Never commit a full environment, raw private notebook outputs or absolute machine configuration paths. Publish no material by default. Only curated synthetic evidence may be intentionally shared after review.

### 4.4 Setup procedure

Create the private workspace, the `data`, `runs` and `evidence` directories, and the local Git repository before executing any project commands. From its root, use the designated Python 3.13 interpreter to create a fresh environment. Example commands for POSIX shells:

```shell
python3.13 -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
```

Windows PowerShell: use `py -3.13 -m venv .venv` if the launcher is available, then `.\.venv\Scripts\Activate.ps1`. If activation is restricted, invoke `.\.venv\Scripts\python.exe` explicitly rather than disabling security policy. All subsequent commands assume the intended environment is active or that equivalent explicit executable paths are used.

Write `requirements.in` with the packages you actually use, selecting compatible versions based on File 07, including `papermill==2.7.0` for the baseline, `nbstripout`, `notebook`, `ipykernel`, `matplotlib`, and either `seaborn` or `plotly`; include `nbformat`, `nbclient` or Pillow explicitly if your own code imports them. Direct requirements can start as reviewed version ranges or exact versions. From the isolated environment:

```shell
python -m pip install -r requirements.in
python -m pip check
python -m pip freeze > requirements-resolved.txt
jupyter kernelspec list
```

Create the snapshot only at a new path (the shell redirection overwrites existing files); retain earlier records instead of silently overwriting them. Check the list before registering a uniquely named kernel; the examples use `c02-quality`. If that name already exists, choose an unused name and consistently substitute it below. Do not replace someone else's kernelspec.

```shell
python -m ipykernel install --user --name c02-quality --display-name "Python (C02 quality lab)"
jupyter kernelspec list
papermill --version
papermill --help
nbstripout --version
nbstripout --help
```

Inspect `kernel.json` from the registered location, check the executable in `argv`, and compare with `sys.executable`, `sys.prefix` and imported package origins inside the actual notebook. A symlinked Python executable can resolve to the base binary; compare the environment prefix and package origins as well as the invocation path. A same-named kernelspec is not proof of alignment. Do not dump credentials or the entire environment. Preserve versions, the operating system and sanitized paths. Record the intended executable, prefix, kernel name, package origins/versions and root in a local private setup record before starting the notebook. N2 compares actual observations against that record; copying the observed values into the expected fields at run time is not verification. Use the matching setup record for the recreated environment. Do not commit private absolute paths. Stop if `pip check` fails or installation is unavailable; retain an exact blocker and use an explicitly labeled diagnostic run only. A diagnostic run in an existing environment does not pass F09.

## 5. Input contract and validation policy

### 5.1 File format

Use a CSV with exactly the following header, in this order:

```text
id,day,service,size_kib,latency_ms
```

All files are local synthetic UTF-8 without BOM, comma-delimited, with LF or CRLF line endings, optionally with a final newline. Use the standard CSV parser with explicit dialect, strict parsing and correct newline handling. Bare CR line endings are out of contract. Quoted single-line fields are supported; embedded newlines in fields, blank records, repeated/missing/wrong-order headers (an extra header with the exact header field values is a file error) and incorrect field counts are out of contract. Validate the parsed field count rather than assuming `DictReader` raises on extra/missing columns. No whitespace normalization: a quoted value is parsed as its contained string, and whitespace within it remains meaningful. Use explicit ASCII matching rather than relying on `isdigit()` for all Unicode characters. Reject NUL characters at file level. The row number in diagnostics is the 1-based candidate number excluding the header, not a user ID. The format restricts multiline fields, so a one-line candidate corresponds to one physical line after the header.

| Field | Required? | Type and admissible values | Missing policy |
|---|---|---|---|
| `id` | Yes | Exact `r1` through `r1000`, no leading zero, case sensitive | Empty string rejects with `missing_id`. |
| `day` | Yes | 1–5 inclusive, synthetic day index, 1–5 ASCII decimal digits | Empty rejects with `missing_day`. |
| `service` | Yes | Exactly `A` or `B` | Empty rejects with `missing_service`. |
| `size_kib` | Yes | 0–10,000 inclusive, 1–5 ASCII decimal digits | Empty rejects with `missing_size`. |
| `latency_ms` | No | 0–10,000 inclusive, 1–5 ASCII decimal digits, or empty | Empty becomes `None` for accepted rows. |

Leading zeros in numeric fields (other than `id`) are allowed. Negative signs, decimal points, whitespace, `NaN`, infinity and non-ASCII digits are not valid numeric tokens. A valid zero latency is a measured value. No real names, timestamps, identifiers or customer payloads appear in these files.

### 5.2 Two different failure levels

**File-level fatal error:** missing/unreadable input; path not in the authorized local allowlist; symlink at the file boundary; not a regular file; byte/row limit exceeded; empty physical file; bad header; BOM; invalid UTF-8; NUL; invalid CSV syntax according to the configured parser; bare CR line ending; embedded newline; blank record; exact repeated header; wrong field count. Abort the entire batch; do not publish a successful report or a partial denominator. A header-only file is valid and represents zero candidates. Do not catch unexpected programmer errors and report them as rejected rows.

**Row-level recoverable rejection:** once the complete file has passed structural checks, inspect every candidate. A required missing or invalid field, invalid nonblank latency, or duplicate valid identifier causes that candidate to be rejected. Process all structurally valid candidates even if all are rejected. A complete all-rejected report is a successful computation with a 100% rejection rate, not an execution failure. A valid file with rejected candidates is not an excuse to hide those candidates from the denominator.

### 5.3 Duplicate policy and reason codes

Maintain a set of identifiers seen so far. Only syntactically valid IDs can participate in duplicate detection. The first appearance of a syntactically valid ID in a structurally valid batch reserves that ID, **even when its other fields are invalid**. Every later appearance of that same valid ID is rejected as a duplicate. This strict first-observation policy avoids quietly substituting a later version of a candidate; a corrected-record workflow would require an explicitly different policy. Do not deduplicate before counting. Do not normalize case or leading zeros. The set is reset on each independent call. Invalid/missing identifiers do not reserve an ID and are not counted as duplicates.

Inspect all fields for each candidate, without stopping at the first reason. A row with two reasons contributes one rejected row and two reason occurrences. Record each applicable reason at most once per candidate. Use the following stable, ordered reason-code vocabulary:

| Field/check | Empty required token | Nonempty invalid token | Additional reason |
|---|---|---|---|
| ID | `missing_id` | `invalid_id` | `duplicate_id` when valid ID has already appeared |
| Day | `missing_day` | `invalid_day` | — |
| Service | `missing_service` | `invalid_service` | — |
| Size | `missing_size` | `invalid_size` | — |
| Latency | No rejection for empty | `invalid_latency` | — |

Order reasons by the field order in the table (ID, duplicate ID, day, service, size, latency); missing and invalid for the same field are mutually exclusive. An accepted row has no reasons. The raw inspection counts (`missing_required_rows`, `missing_latency_rows`, `duplicate_rows`) count candidates once per measure; their populations can overlap. `missing_required_rows` includes any row with one or more empty required fields, regardless of other reasons. `missing_latency_rows` includes every row with an empty latency, accepted or rejected. `duplicate_rows` counts later appearances, not distinct repeated IDs. Reasons can overlap, so a reason chart must not imply that its bars sum to the rejected row count. Retain only row indices and reason codes in diagnostics; do not echo whole raw rows or paths in logs.

## 6. Output contract and analytical correctness

### 6.1 Proposed function interfaces

Design explicit interfaces; a recommended contract is:

| Interface | Responsibility |
|---|---|
| `inspect_candidates(blob: bytes) -> list[dict]` | Parse structurally valid bounded bytes and classify candidates. Each record contains row index, `accepted` boolean, ordered reason list, missing-required flag, missing-latency flag and typed `latency_ms` for accepted candidates (otherwise `None`). Reject fatal structural errors; no I/O or plotting. |
| `summarize(candidates: list[dict]) -> dict` | Compute a fresh summary from classified candidates. Precondition: input is unmodified output of `inspect_candidates`. Do not pretend it validates arbitrary dictionaries. |
| `build_report(blob: bytes) -> dict` | Safe raw-data entry point; combine the two functions and return `summary` and `diagnostics`. |
| `read_report(root, input_path) -> dict` | Read and hash the same bounded bytes from an allowed path, call `build_report`, add input name/hash and contract version. |
| `make_quality_figure(report)` | Return a Matplotlib Figure from an already validated report; no recomputation of admission rules. Caller owns figure close after successful return; function closes any partially constructed figure on error. |
| `report_cli.main(argv=None)` | Parse arguments, call file boundary, print one JSON document to stdout on success, send diagnostic errors to stderr and exit nonzero on failure. |

These are implementation targets, not supplied solutions. You may use dataclasses or simple dictionaries as already learned, but maintain the serialized schema below. Every call produces fresh data; no global mutable `seen` set, shared result dictionary or stateful plotting dependency. Imports must not read fixtures, run tests, print a report or start a notebook. The pure domain module must not import plotting or Jupyter packages.

### 6.2 Summary schema

| Key | Definition |
|---|---|
| `total` | Number of all candidates in the structurally valid file, including row-level rejects. |
| `accepted` | Number admitted by all row rules. |
| `rejected` | Number with at least one reason. |
| `reject_rate` | `rejected / total` as a fraction for positive total, otherwise `None` (JSON `null`). |
| `missing_required_rows` | Candidates with any empty required field. |
| `missing_latency_rows` | Candidates with blank latency, regardless of quality outcome. |
| `accepted_missing_latency_count` | Accepted candidates with no measured latency. |
| `duplicate_rows` | Candidates with the `duplicate_id` reason. |
| `measured_count` | Accepted candidates with nonmissing latency, including measured zero. |
| `mean_latency_ms` | Arithmetic mean of those measured accepted latencies, or `None` if none. |
| `median_latency_ms` | Median of those measured accepted latencies, or `None` if none. |
| `reason_counts` | Dictionary containing all ten stable reason codes from Section 5.3, including zero for absent reasons. |

Use the ten-code vocabulary, with ordered diagnostics as specified; dictionary serialization order is not part of the analytical contract. Use Python `None` for missing values; serialize with `allow_nan=False`. Do not emit strings such as `"N/A"` in numeric fields, replace null with zero, or store percentages in the fraction field. Display `25%` only at presentation time if the stored value is `0.25`. Counts are nonnegative integers; boolean values are not acceptable counts even though Python has a relationship between `bool` and `int`.

`diagnostics` is an ordered list of objects `{ "row": <positive candidate index>, "reasons": [<reason codes>] }` for rejected candidates only. Every rejected candidate appears exactly once, and no accepted candidate appears. `input` is the approved relative fixture path, `input_sha256` is the lowercase hexadecimal digest of the raw bytes actually parsed, and `contract_version` is the string `quality-v1`. In this local teaching project the deterministic report JSON contains these three keys plus `summary` and `diagnostics`. Separate variable run metadata (timestamps, environment paths, run ID, notebook artifact hashes) into the manifest, so CLI and notebook can compare the entire analytical report.

### 6.3 Invariants and independent arithmetic

Before running an implementation, calculate the expected result on paper or in a separate scratch worksheet. For a positive denominator:

- `accepted + rejected == total` and `0 <= reject_rate <= 1`.
- `measured_count + accepted_missing_latency_count == accepted`.
- `accepted_missing_latency_count <= missing_latency_rows <= total`.
- `missing_required_rows <= rejected`, `duplicate_rows <= rejected` and `duplicate_rows == reason_counts["duplicate_id"]`.
- The number of diagnostics equals `rejected`; every reason count is at most `rejected`. The sum of reason counts equals the total number of diagnostic reasons, which may exceed `rejected`.
- If measured count is zero, mean and median are both `None`; otherwise both are within the minimum and maximum accepted measured latency.

For a batch with four accepted and one rejected candidate, total is five; the rejection fraction is `1 / 5 = 0.2`, displayed as 20%. Dividing by the accepted count would incorrectly yield 25%. For an empty file with the valid header, counts are zero but rate is `None`. The same convention applies to latency statistics when no usable measurements exist. A rate of 0% means positive total and no rejections, not no observations.

Compare integers, keys, reason membership/order and nulls exactly. Compare finite means/medians and rejection fractions using `math.isclose` with `rel_tol=1e-9`, `abs_tol=1e-12` when necessary; never round before computing or testing. A hash establishes the identity of bytes, not whether the implementation is correct. Do not compare notebooks or PNGs byte-for-byte as a substitute for analytical equivalence: metadata, fonts and rendering can differ even when the computed values agree.

## 7. Synthetic fixtures and independent test oracles

Create these seven text files in `data/` from the fenced CSV blocks. The header is part of each file. Save as UTF-8 without BOM, preferably LF with a trailing newline, and calculate the actual file hash after saving. These are designed inputs and expected results, not observed learner output.

### 7.1 `mixed.csv` — required acceptance fixture

```csv
id,day,service,size_kib,latency_ms
r1,1,A,1,100
r2,1,B,2,
r3,2,A,3,300
r4,4,B,4,200
r5,5,A,-1,400
```

Trace: the first four candidates are accepted; row 2 has optional latency missing. Row 5 is rejected for invalid size, even though its latency token is numeric. The accepted measured values are 100, 300 and 200 ms; their mean and median are both 200 ms. The rejection fraction is 0.2. The rejected row's 400 ms must not enter the accepted-only statistics.

### 7.2 `comparison.csv` — required second parameter set

```csv
id,day,service,size_kib,latency_ms
r1,1,A,0,0
r1,2,B,2,
r2,3,A,2,NaN
r3,5,B,4,400
```

Row 1 is accepted with a measured zero. Row 2 is rejected as a duplicate and has missing optional latency. Row 3 is rejected for nonblank invalid latency. Row 4 is accepted. Total four; two accepted, two rejected, rate 0.5. The accepted measurements 0 and 400 have mean and median 200 ms. The two main input batches deliberately have the same mean but different rejection fractions and measured counts; do not infer identical overall quality from equal means.

### 7.3 `empty.csv` — valid header-only fixture

```csv
id,day,service,size_kib,latency_ms
```

### 7.4 `all-valid.csv` — inclusive limits

```csv
id,day,service,size_kib,latency_ms
r1,1,A,0,0
r1000,5,B,10000,10000
```

### 7.5 `all-invalid.csv` — first observation reserves ID

```csv
id,day,service,size_kib,latency_ms
r1,1,A,-1,100
r1,1,A,1,100
```

Even though row 1 is invalid, its valid ID is reserved. Row 2 is rejected for duplication. This case detects a mistaken first-*accepted*-row rule.

### 7.6 `multi-issue.csv` — overlapping reasons

```csv
id,day,service,size_kib,latency_ms
r1,6,,-2,
r1,2,B,2,
,1,A,2,100
r2,3,B,3,
```

Row 1: invalid day, missing service and invalid size. Row 2: duplicate ID. Row 3: missing ID. Row 4: accepted with no measurement. There are three rejected rows but five reason occurrences. Three rows have blank latency, including the single accepted row. The accepted-only mean and median are undefined despite a positive accepted count.

### 7.7 `malformed.csv` — file failure, not a successful empty or partial report

```csv
id,day,service,size_kib,latency_ms
r1,1,A,1,100
r2,2,B,2
```

This second candidate has too few fields. The entire file fails; the valid prefix must not produce a successful report of one accepted row. Record nonzero status and absence of a valid success manifest.

### 7.8 Expected metrics and rejected-row diagnostics

| Fixture | Total | Accepted | Rejected | Fraction | Missing required rows | Missing latency rows | Accepted missing latency | Duplicate rows | Measured count | Mean ms | Median ms |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mixed | 5 | 4 | 1 | 0.2 | 0 | 1 | 1 | 0 | 3 | 200 | 200 |
| comparison | 4 | 2 | 2 | 0.5 | 0 | 1 | 0 | 1 | 2 | 200 | 200 |
| empty | 0 | 0 | 0 | null | 0 | 0 | 0 | 0 | 0 | null | null |
| all-valid | 2 | 2 | 0 | 0.0 | 0 | 0 | 0 | 0 | 2 | 5000 | 5000 |
| all-invalid | 2 | 0 | 2 | 1.0 | 0 | 0 | 0 | 1 | 0 | null | null |
| multi-issue | 4 | 1 | 3 | 0.75 | 2 | 3 | 1 | 1 | 0 | null | null |
| malformed | — | — | — | — | — | — | — | — | — | — | — |

| Fixture | Exact rejected-row diagnostics (row: ordered reasons) | Nonzero reason counts |
|---|---|---|
| mixed | 5: `invalid_size` | invalid_size: 1 |
| comparison | 2: `duplicate_id`; 3: `invalid_latency` | duplicate_id: 1; invalid_latency: 1 |
| empty / all-valid | Empty list | None (all ten counts zero) |
| all-invalid | 1: `invalid_size`; 2: `duplicate_id` | invalid_size: 1; duplicate_id: 1 |
| multi-issue | 1: `invalid_day`, `missing_service`, `invalid_size`; 2: `duplicate_id`; 3: `missing_id` | invalid_day: 1; missing_service: 1; invalid_size: 1; duplicate_id: 1; missing_id: 1 |
| malformed | No successful diagnostics document | Not applicable |

All unspecified reason counts are zero. Treat these oracles as independent inputs to your tests, not as values to hardcode in your application. Your code must handle changed and generated fixtures within the allowed contract. The two charts for the required native Papermill parameter sets should show `[4, 1]` and `[2, 2]` in Accepted, Rejected order. Their titles or captions must distinguish the selected fixtures. An empty input should show two zero counts and explicitly state `Rejection rate: undefined (no candidates)`.

## 8. Proposed architecture and algorithmic responsibilities

```text
                    trusted local data/ fixture
                              |
              quality_io: bounded read + input hash
                              |
                    quality: structural parser
                              |
                 classify each candidate in order
                              |
                    summarize + diagnostics
                              |
                      analytical report
                       /               \
         report_cli: JSON          notebook: narrative
                                       |
                                 quality_plot
                                       |
                             PNG + second view
                                       |
              independent tests and external run verification
                                       |
                  sanitized evidence + final run manifest
```

The notebook and CLI are peers: both call `read_report`, which calls the same domain implementation. The arrows describe data dependencies, not a requirement that the CLI invoke a notebook. The notebook displays a table and calls the presentation adapter; it must not calculate a competing denominator. Tests call domain functions with in-memory inputs and check file-boundary and entry-point behavior separately.

A straightforward algorithm has five phases:

1. Read a bounded byte sequence, hash it, decode strictly and check the complete structural contract. Decide whether there is a valid batch before publishing any summary.
2. Visit candidates in file order. Classify using field rules and a per-batch set for duplicate detection. Retain the minimal classification and diagnostic information needed to compute the report.
3. Count admission decisions, independent missing-value flags and reason occurrences. Collect only measured accepted latency values for descriptive statistics. Handle undefined quantities explicitly.
4. Render previously computed values without altering them. Use a single consistent schema in notebook and CLI; export machine-readable metrics and a human-readable figure.
5. Verify external execution status and known answers before marking the run successful; capture provenance and protect the clean source.

These phases are implementation guidance, not ready-made code. Decide how to handle typed representations, how to organize helper functions, and how to separate structural checks from classification. Write down your decisions and test them. Do not introduce a database, classes solely for abstraction, or a notebook server wrapper when plain functions are sufficient.

## 9. Implementation milestones and guided activities

Complete the milestones in order. Record evidence only after observing the result. Use the guided warm-up to practice the method; the core project is independent work. Estimated times are suggested study allocations, not completion guarantees.

| Milestone | Task | Exit condition before advancing |
|---|---|---|
| M0 — setup (60–90 min) | Read contract, create private workspace, fixtures, environment and source control | Actual fixture files exist; intended interpreter identified; dependencies resolved or blocker recorded. |
| M1 — known answers (30–45 min) | Manually classify rows, calculate metrics, sketch chart | Independent table and reasons agree with Section 7. |
| M2 — domain module (90–150 min) | Independently implement parser, classification, summary and diagnostics | Normal, empty, all-valid, all-invalid, duplicate and malformed tests pass. |
| M3 — adapters (60–90 min) | Implement file boundary, CLI and plotting | No duplicated business logic; CLI and figure values verified. |
| M4 — source notebook (60 min) | Parameter cell, kernel check, summary, chart, interpretation | Restart and run all on a new run directory; compare with CLI. |
| M5 — automated execution (60–90 min) | Native Papermill two inputs, native nbstripout, Git review | Separate executed notebooks, meaningful diff, sanitized evidence. |
| M6 — recreation and regression (60–90 min) | Fresh environment, reruns, deliberate mutation, cleanup | Equivalent results with recorded dependencies and independent oracles; failure observed and repaired. |
| M7 — handover (30–45 min) | Runbook, manifests, review and no-AI defense | Every critical gate supported by observed evidence or explicitly blocked. |

### G1 — Guided warm-up: test a denominator before integrating a report

**Purpose:** practice independent known-answer testing in a smaller, unrelated domain. **Prerequisites:** arithmetic, functions, unittest (Module 09 and 25.08). **Difficulty:** introductory. **Input:** an integer count of delayed deliveries and total deliveries, `0 <= delayed <= total`; the demo assumes prevalidated counts. **Output:** a fraction or `None` for zero total. **Resources:** standard library only; no I/O other than unittest output.

In a separate temporary directory, create `test_delivery_demo.py` with this deliberately small example. This is a guided reference, not the project's parser or summary implementation.

```python
import unittest


def delay_fraction(delayed, total):
    # Precondition: these counts have already been validated.
    return None if total == 0 else delayed / total


class DeliveryTests(unittest.TestCase):
    def test_known_answer(self):
        self.assertAlmostEqual(delay_fraction(2, 5), 0.4)

    def test_no_delays(self):
        self.assertEqual(delay_fraction(0, 3), 0.0)

    def test_empty(self):
        self.assertIsNone(delay_fraction(0, 0))


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_delivery_demo`. Expected: three tests pass. Change only the calculation `delayed / total` to `delayed / (total - delayed)` in the disposable demo. The known-answer test must fail (2/3 differs from 0.4); restore the correct expression and rerun. The demo does not validate negative or impossible counts; explain which caller would own that contract and add an independent test/design for invalid input if you broaden the function. The complete project requires actual raw-input validation, not the demo's precondition alone. Keep the scratch change out of the project repository. **Evidence:** observed failing and restored test output with commands. **Acceptance:** describe why comparing two consumers of the wrong formula would not detect it. **Hint:** write the expected number before changing the expression.

### G2 — Guided parameter and provenance planning (25.04, 25.05, 25.07)

**Purpose:** separate the source notebook's defaults from the actual execution parameters. **Prerequisites:** notebook cells, relative paths and kernel identity. **Difficulty:** intermediate. **Input:** two approved fixture paths and distinct run IDs. **Output:** a notebook plan, not a finished implementation. Use a Markdown scratchpad to predict how the parameter override will change the input and which output folder should receive artifacts.

Start the source notebook with a Markdown purpose cell, followed by a code cell with the `parameters` tag:

```python
input_path = "data/mixed.csv"
run_id = "manual-01"
```

Keep dependent variables, input loading, derived paths and all calculations in later cells. Inspect the cell metadata to verify the tag; the display title alone is insufficient. Later in a throwaway notebook, print the two parameters and observe the injected values using the native tool if installed. For an unavailable tool, record the blocker and inspect the planned ordering on paper. Do not generate or claim native metadata in a manual imitation. **Normal case:** two valid paths and unique run IDs. **Boundary/failure cases:** header-only fixture; unauthorized path or reused run ID must be rejected in your final application before publishing success. **Evidence:** actual parameter cell tag, predicted and observed strings, driver status. **Acceptance:** explain why a path computed in the defaults cell might not reflect the injected value. **Hints:** inspect File 05; use raw-string CLI parameters for path and run ID. Use no private file paths.

### Independent implementation tasks (M2–M7)

Use the contracts and tests in Sections 5–7 and 13 rather than copying a complete implementation from a previous lesson. Your code must support the changed project semantics, not merely read an outcome flag.

| Independent task | Difficulty / dependency | Deliverable and success condition | Graduated hints (stop at the first useful one) |
|---|---|---|---|
| I1 — classify raw candidates | Intermediate; 06, 07, 15, 25.08 | `quality.py`; exact diagnostics, one decision per row, fatal file errors; tests T01–T10 | Draw the structural/row boundary; keep a per-batch set; track reasons as a list. |
| I2 — derive independent metrics | Intermediate; 14, 25.02, 25.08 | `summarize`, tests using Section 7 literal answers and altered fixtures | Define the denominator in words; separate raw and accepted missing counts; handle empty measured list first. |
| I3 — integrate without copying rules | Intermediate; 07, 25.01, 25.06, 25.08 | I/O, CLI, plot and report JSON; tests T11–T16 | Identify one read boundary; pass the returned summary to chart; test actual bar heights rather than just file presence. |
| I4 — prove reproducible execution | Advanced within scope; 25.04/05/07 | Notebook, two native runs, restart evidence, strip/diff and recreated-environment results; tests T17–T22 | Verify the interpreter before import; inspect actual injected parameters; keep execution evidence separate from source. |
| I5 — defend and repair | Advanced within scope; all lessons | Failing test for intentional defect, restoration, cleanup evidence, independent teach-back | Choose a mutation that still executes; compute the expected result externally; compare full reports, not just equality. |

For each task the input/output schema, constraints, normal/boundary/failure scenarios, evidence and acceptance rules are defined in Sections 5–7, 10–14 and 17. Use bounded synthetic fixtures and private scratch directories. Do not ask AI to complete a whole task before attempting it; ask for one hint or a code review if necessary.

## 10. Visualization and communication requirements

### 10.1 Main report figure (required)

The analytical question is: **how many candidate rows were admitted or rejected by the quality contract?** Use a two-bar Matplotlib count chart in fixed order Accepted, Rejected. Pass `[accepted, rejected]` from the same summary used for JSON; no separate calculation from raw rows. Require:

- Zero-based linear vertical axis with integer count ticks; the empty case still has a readable axis and two zero-value labels.
- Descriptive title naming the selected synthetic fixture and quality admission decision; label the vertical axis `Candidate rows`.
- Direct count labels; distinguish categories through label/position, not color alone. Select readable contrast and use a non-red/green-only distinction (e.g. blue and orange plus labels).
- Caption or adjacent text with fixture name, contract version, total candidates, rejection rate or explicit undefined state, measured accepted latency count, and accepted-only mean/median with units when defined. State the synthetic day index is a fixture field, not a real timestamp. If a date range is not applicable, say so; never invent dates. Do not imply the quality rates of a real service or causal findings.
- Save `report.png` using `Figure.savefig` with a size no greater than 10×8 inches and nominal 150 dpi. Inspect the actual image at intended viewing size. Tight bounding boxes can change pixel dimensions; if choosing a strict pixel size, use an explicit layout and verify the file, rather than assuming inches × dpi after cropping.
- Close the figure on success and failure, without closing unrelated figures owned by other code. For headless batch scripts select Agg before importing pyplot; for a notebook use the appropriate inline renderer or display the saved PNG. Verify resources using figure numbers before and after controlled tests, not only presence of a file.

Make two variants from `mixed.csv` and `comparison.csv`. Their count vectors differ; their accepted measured mean is equal. Do not use a truncated count baseline or line connecting unordered categories. If comparing figures side by side, use a common count scale or explicitly disclose different scales. Do not interpret missing latency as zero. Use alt-text or a companion text/table containing the exact values for someone unable to see the chart; manual readability inspection is not formal accessibility certification.

### 10.2 Second view (required comparison, choose one library)

Option A — **Seaborn:** create a second static view from the same two counts. Use a one-row-per-category aggregate with an explicitly chosen estimator, `errorbar=None` and an explicit valid color (for example `color="#2563a4"`); this avoids relying on backend default-color inference; avoid a countplot of two already aggregated records (it would count rows rather than show their values). Do not infer significance, use unwarranted confidence intervals, or double-aggregate precomputed data. Export `comparison.png`. A latency-distribution extension would require an explicit validated measurement interface; the core report deliberately does not return raw measurements.

Option B — **Plotly:** create an interactive bar chart from the exact same Accepted/Rejected vector. Use meaningful hover fields (count and total only), readable labels and a zero-based count axis. Verify plotted trace values independently. Save `comparison.html` with local embedded JavaScript if within the resource cap; no network/CDN requirement or browser server deployment. If the HTML is too large or the browser is unavailable, retain sanitized `comparison-trace.json` with category names and actual trace values and mark the optional HTML/browser evidence as blocked. Use only synthetic aggregated values, not hidden raw rows, IDs, notebook metadata or private paths. An HTML file may contain embedded data even if it is not visibly displayed. Exporting optional HTML is not a requirement to install Kaleido.

Document why your second view helps or does not help. A Seaborn count comparison uses the same values as Matplotlib, not independent evidence of correctness. Test numerical equivalence first. No new uncertainty analysis is required for an exhaustive count of the supplied synthetic file.

## 11. Notebook organization and operation

### 11.1 Source notebook outline

Use `report.ipynb` in the project root, with Markdown sections and at most ten executable cells. The source notebook is the narrative and orchestration layer, not the home of the business rules.

| Section | Contents and required behavior |
|---|---|
| Markdown: context | Explain the question, dataset contract, definition of accepted/rejected, optional latency, and limits. |
| N1 — parameters | Only default literals from G2, one `parameters` tag. |
| N2 — environment and paths | Import standard library; compare `sys.executable`, `sys.prefix`, working directory and selected versions with the independently recorded intended run environment; check import origins before using the application modules for analysis. Validate allowed fixture paths and run ID. |
| N3 — acquire and analyze | Call `read_report` once; no separate parser or copied calculation. Record actual input hash. |
| N4 — summary table | Display exact summary fields, reason counts and minimal rejection diagnostics; use `None` meaningfully. |
| N5 — visual report | Call `make_quality_figure`; save PNG and comparison using the same report, close figures, display saved image or figure as appropriate. |
| N6 — analytical verification | Check invariants, compare expected results during fixture verification, write report JSON without allowing NaN. Do not swallow validation or unexpected execution errors. |
| Markdown: interpretation | Interpret the report; avoid static prose that claims a hardcoded rate for every parameter. Include a dynamic text explanation in N4 or N6 for current data. State assumptions and limitations. |

Use an allowlist of exact relative paths `data/mixed.csv`, `data/comparison.csv`, `data/empty.csv`, `data/all-valid.csv`, `data/all-invalid.csv`, `data/multi-issue.csv`, `data/malformed.csv`. The last is for testing failure. Keep the root trusted and explicitly selected; reject absolute paths, traversal, direct symlinks and nonregular files. Validate path strings against the allowlist before opening. `run_id` must be a string matching `[a-z0-9][a-z0-9_-]{0,39}`; use a full match. Require `runs/<run_id>/` to be a fresh precreated, non-symlink directory inside the trusted project root; keep the `data/` and `runs/` parents real private directories, not symlinks; reject an existing metrics/figure/evidence file or any unexpected file before writing. The execution driver may already be writing `executed.ipynb` in that directory; do not confuse that expected driver artifact with a stale report. The notebook may not open/write the driver's output notebook. Keep each run unique, and do not allow concurrent writers. Use `open(..., 'x')` for new text artifacts or a safe exclusive creation pattern for binary outputs. With a trusted private, single-writer workspace, directory reservation plus exclusive writes is sufficient for this exercise; it is not a general filesystem security sandbox.

### 11.2 Interactive execution check

From the project root, create a fresh run directory `runs/manual-01` and launch `jupyter notebook`. Select `Python (C02 quality lab)` or the unique name registered in Section 4. Do not execute an unknown notebook. Check `sys.executable`, `sys.prefix`, package versions and module locations in N2. Run all cells in document order after restarting the kernel. Record actual results and inspect the PNG. Save authorized output separately in the run directory, not as the canonical source. If rerunning interactively, choose a new run ID and directory, restart, and rerun; do not overwrite `manual-01`.

A successful manual run establishes that the notebook does not need retained Python memory in that selected environment; it does not establish fresh dependency recreation or native parameter injection. To test hidden-state detection, make a disposable copy of the notebook, move a dependency below its use, and run from a fresh kernel. Record the expected error, restore order, and repeat in a new run directory. Keep the correct source unchanged; do not run a modified copy that could overwrite real output.

### 11.3 Native Papermill execution (required)

Use the same reviewed source notebook, not an executed notebook as input. After unit tests pass, check `papermill --help` for installed flags. Create a fresh run directory for each command (`mkdir` must succeed, otherwise choose another unused ID). From the project root, with intended environment active:

```shell
mkdir runs/mixed-01
papermill report.ipynb runs/mixed-01/executed.ipynb -k c02-quality --cwd . --start_timeout 60 --execution_timeout 60 -r input_path data/mixed.csv -r run_id mixed-01
```

Stop if either command fails. Do not continue with the next command as though the first run passed. Inspect actual exit status and outputs. Then, using a separate directory:

```shell
mkdir runs/comparison-01
papermill report.ipynb runs/comparison-01/executed.ipynb -k c02-quality --cwd . --start_timeout 60 --execution_timeout 60 -r input_path data/comparison.csv -r run_id comparison-01
```

The underscore timeout flag spellings are those documented for the Papermill 2.7.0 baseline; verify actual installed help. `-r` preserves the two parameters as strings. `--cwd .` defines execution relative to the current root. Execute the commands individually and only proceed after each precondition; they are not an error-handling shell script. In Bash use `echo $?` immediately after the command, and in PowerShell inspect `$LASTEXITCODE`. For automated evidence, prefer a Python driver with an argument list, `cwd`, captured output, bounded timeout and `check=True` or explicit status checks. Do not use `shell=True` with parameter strings. Record timeout/cleanup limitations, especially child kernel processes.

Expected, not observed here: the output notebook contains an injected parameter cell, actual outputs and execution metadata. Inspect the actual notebook structure, cell error outputs, executed counts, injected values and available Papermill execution metadata; do not assume metadata field names are stable across versions without checking. Require successful driver status, no error output, expected metrics/diagnostics, valid artifacts, correct kernel identity and matching source/input hashes. An executed notebook can exist even if execution failed. Save an independent verification result after checking artifacts, not a success flag written by the analysis before it finishes.

Also attempt `malformed.csv` with a new run ID `malformed-01`. It must fail with nonzero driver status, a useful error and no accepted success manifest; any partial notebook or artifact remains classified as failure evidence. Do not skip error cells or use `allow_errors=True` to make a broken run look successful. If Papermill is unavailable, you may use File 04's nbclient approach to diagnose the notebook with explicit manually chosen parameters, but mark T18 and T19 blocked: this cannot demonstrate native injection, status metadata or CLI semantics.

## 12. Source control, nbstripout and environment recreation

### 12.1 Output-cleaning workflow (required)

Start with reviewed source cells, commit a clean baseline in a local learner-owned Git repository and keep `runs/` private and ignored. Ensure `report.ipynb` has no stale injected parameter cells. On a **source copy** (e.g. a temporary directory outside the tracked source), retain some deliberately harmless interactive output generated in a scratch run. Preserve the original notebook and its authorized evidence separately. Do not use the Papermill-executed notebook as the clean source because injected parameter cells and execution metadata may survive output stripping. Use a fresh copy name and record pre-strip and post-strip notebook source-cell contents.

The following commands assume `report-cleaning-copy.ipynb` is a disposable source copy with safe, synthetic output. Keep this copy outside source control or remove it deliberately after retaining evidence. Execute on the copy only:

```shell
nbstripout --verify report-cleaning-copy.ipynb
nbstripout report-cleaning-copy.ipynb
nbstripout --verify report-cleaning-copy.ipynb
```

Inspect exit status for each. The first verify should return nonzero if there are outputs or other fields the configured tool would strip; the last should return zero. A nonzero exit can also be a read/parse/configuration error, so inspect diagnostics and prove it was due to a would-strip change. Confirm code/Markdown source content, cell order and the `parameters` tag survive. Code-cell outputs must be empty, and execution counts must be `None` under the selected cleaning policy. Inspect actual metadata (including any keep-output policy) rather than assuming everything was removed. If the clean source differs only in transient representation, review that difference; do not overwrite the baseline without checking. If a source change is needed, make it intentionally and review it. Copy the verified cleaned notebook to the intended source path only after comparing against the canonical source and obtaining your own review approval.

Use `git status --short`, `git diff -- report.ipynb`, and `git diff --cached -- report.ipynb` to inspect working and staged changes relative to their respective baselines. Untracked files are not shown by ordinary `git diff`; inspect `git status` as well. A clean diff is expected only if source content and relevant metadata remain unchanged from the baseline. Use `git diff --no-index` on pre/post disposable copies if you need to observe removal; a nonzero diff status can simply mean differences. A local `nbstripout --install --attributes .gitattributes` filter is optional; if enabled, use the actual installed help and verify staged content, not just the working copy. Do not change global Git configuration, rewrite history or install filters in unrelated repositories.

Stripping is **not** sanitization or a guarantee of security: source cells, Markdown, attachments, metadata, Git history, output files and embedded Plotly data can still expose information. Inspect all these surfaces manually. Never commit real data, secrets or tokens; in case of accidental disclosure, stop and follow the credential-revocation and approved incident procedure rather than assuming deletion from the latest commit is sufficient. Store only sanitized metrics and execution evidence intentionally. Record a blocker if nbstripout cannot be installed; clearing outputs with nbformat or the Jupyter menu is a diagnostic/manual cleanup step, not native verification.

### 12.2 Fresh environment recreation (required)

A fresh kernel in the original environment is not a freshly recreated environment. Retain the resolved dependency specification and exact Python/OS details from the original run. Create a second environment from scratch, with no inherited site-packages and no copied environment directory. Prefer a separate learner-owned checkout/copy of reviewed source and fixtures or use the same source root with new run IDs and a separate environment, ensuring the source and input hashes match. Use an unused kernelspec name such as `c02-quality-recreated`.

```shell
python3.13 -m venv .venv-recreated
```

Activate the recreated environment as in Section 4 (or use its explicit executable), then:

```shell
python -m pip install -r requirements-resolved.txt
python -m pip check
python -m ipykernel install --user --name c02-quality-recreated --display-name "Python (C02 quality recreated)"
python -m unittest -v test_quality
```

Check the name is unused before registration. Verify executable, prefix, package origins and versions in actual kernel, not just terminal. Do not silently borrow dependencies using `--system-site-packages`, modify `sys.path`, or change the pinned list until it installs. If resolution is impossible, record the exact failed requirement and command status; a documented compatible alternative is a new environment specification requiring a separate comparison. Run both native Papermill commands again using the recreated kernel, new run IDs `mixed-02` and `comparison-02`, and matching new output paths. Compare the input and source hashes, complete report JSON, chart values, reason diagnostics, and recorded dependency differences; inspect actual images and executed notebook status. Re-run CLI/tests from the recreated environment, and record actual results. Compare floating values at the defined tolerances; identical PNG or notebook bytes across platforms are not required.

If the package source is unavailable, environment recreation is blocked. Do not call a successful existing-environment notebook proof of reproduction. Remove only kernelspecs and environment directories you created for this exercise after recording and preserving evidence; use the `jupyter kernelspec remove` command with the exact verified lab name and confirm ownership/location. No recursive deletion of arbitrary paths.

## 13. Test and verification plan

Write tests before or alongside implementation. Use `unittest`, fixed literal expectations, bounded in-memory bytes and `tempfile.TemporaryDirectory` for file/CLI tests. Use the full fixture table as an independent oracle, plus changed inputs to catch hardcoded answers. Test functions directly; include integration tests that execute real CLI subprocesses and inspect actual notebook artifacts. Do not mock the central calculation to obtain a passing end-to-end test. Expected outcomes below are specifications.

| ID | Scenario | Required expected behavior / evidence |
|---|---|---|
| T01 | Mixed fixture | All summary fields and diagnostic match Section 7; rate 0.2, accepted-only mean 200. |
| T02 | Comparison fixture | Full known answer; duplicate counted once; zero latency measured, nonblank NaN rejected. |
| T03 | Header only | Zero counts, rate/mean/median null, empty diagnostics, readable empty chart. |
| T04 | All valid | Positive denominator, rate 0.0; inclusive numeric and ID bounds accepted. |
| T05 | All invalid | Rate 1.0, no usable accepted measurements; first invalid row reserves its valid ID. |
| T06 | Multiple reasons | Three rejected rows, five reason occurrences, raw and accepted missing counts differ. |
| T07 | Field boundaries | New cases for invalid/empty ID, day, service, size, latency; `r0`, `r01`, `r1001`, whitespace, Unicode digits, negative, too-large, nonblank `NaN` rejected. Verify each intended reason, not just number of rejects. |
| T08 | Structural failures | Empty bytes, wrong/duplicate header, missing/extra field, blank record, invalid UTF-8, NUL, BOM, malformed quote, embedded newline; fatal, no successful partial report. |
| T09 | CSV format and limits | CRLF and quoted single-line fields accepted with equivalent metrics; raw-byte hash may differ. Valid 1,000-row fixture generated independently with unique IDs; 1,001 structurally correct rows fail row cap (even with duplicates). Above 65,536 bytes fails byte cap. Test exact limit acceptance at the byte-boundary reader separately from domain validity. |
| T10 | Fresh calls and changed input | No global duplicate state; classification/summarize do not mutate supplied data; change one valid latency from 100 to 160 in mixed, mean becomes 220, median remains 200, counts unchanged. |
| T11 | I/O and hash | Hash actual bytes parsed; missing/unreadable file, absolute/traversal/not-allowlisted path, symlink or nonregular file fails safely (if platform cannot create symlink, document blocker). No reading unbounded data. |
| T12 | CLI valid cases | Real exit 0, one valid JSON document on stdout; full report equals independent expected values and contains no NaN/Infinity. |
| T13 | CLI invalid cases | Real nonzero exit; useful sanitized stderr; no successful JSON on stdout. |
| T14 | Module import behavior | Import domain/adapters without reading a fixture, generating files or printing report. Test domain independence of plotting and notebook packages. |
| T15 | Plot data | Actual Matplotlib bar heights equal `[4,1]`, `[2,2]`, `[0,0]`; labels/units, zero baseline, integer count ticks and explicit undefined rate; actual PNG decodes. Verify second plot against the same summary. |
| T16 | Resource and write failure | Successful and induced failing plot/write closes owned figures and file handles; reused run ID or unexpected existing artifact refused, previous file hashes unchanged. Test controlled failures, not permissions on arbitrary system files. |
| T17 | Clean kernel | Fresh actual kernel uses intended interpreter; top-to-bottom run yields expected report, ordered cells and no errors; disposable out-of-order copy fails then restored source succeeds. |
| T18 | Two native Papermill runs | Actual driver success, correct injected parameters, separate executed notebooks, exact known answers, chart/CLI equivalence and no error cells. |
| T19 | Native failing run | Actual nonzero status for malformed input, expected structural error and no accepted success manifest. |
| T20 | Native nbstripout | Dirty disposable source copy fails verify for strip-related reason; strip succeeds; clean verify succeeds; source cells/order/tag preserved; reviewed Git diff. |
| T21 | Recreated environment | Fresh dependency installation and `pip check` pass; actual kernel identity confirmed; tests and both native parameter runs pass; same metrics within stated tolerance. |
| T22 | Deliberate shared defect | Temporarily change rejection denominator to accepted for positive accepted count in a scratch copy; independent mixed fixture test detects 0.25 vs 0.2; restore correct source, rerun relevant tests and clean-kernel workflow. |

For T09 generate row count cases in memory or in a private temporary file; do not add extra curriculum files. For malformed quotes use a definitely unterminated quoted field under strict parser mode (not merely an ambiguous CSV variant). On permissions-limited platforms use safe test doubles only for the narrow OS boundary, and label the difference between a simulated exception and observed operating-system failure. Never substitute simulated native tool results for mandatory actual T18–T21.

Suggested test commands:

```shell
python -m unittest -v test_quality
python -O -m unittest -v test_quality
python report_cli.py --input data/mixed.csv
python report_cli.py --input data/comparison.csv
python report_cli.py --input data/empty.csv
python report_cli.py --input data/malformed.csv
```

The test module and CLI are files you must implement. The commands are targets, not ready-to-run artifacts until you create those files. Optimized Python is a useful extra check that required validations use explicit exceptions and unittest assertions, not ordinary `assert` in application code (which can be removed by optimization). Optimizing the test runner does not automatically optimize every subprocess or notebook kernel; document what actually ran. A passing test count does not prove full coverage. Run the failure cases and inspect messages, not just status. A `try`/`except Exception: pass` that lets a malformed notebook continue is unacceptable.

## 14. Configuration, resources, privacy and failure recovery

| Concern | Engineering decision and rationale |
|---|---|
| Paths and configuration | Input path and run ID are parameters, not security permissions. Root is trusted, filenames allowlisted, exact path/ID validated; no arbitrary path traversal or implicit working directory. No config may alter the denominator or duplicate policy silently. |
| Resource ownership | Use bounded file reads and context managers. Function owns resources it acquires until transfer is explicit; plot creator closes partially constructed figures on failure and caller closes returned figures. Notebook driver/learner shuts down kernels after runs; browser tabs alone do not guarantee kernel shutdown. |
| Partial outputs | Write in a new reserved run directory. A metrics or PNG file can exist before the full run completes. Mark a run successful only after external verification; on any failure mark failed, quarantine partial files, preserve sanitized error evidence, retry with new ID. No automatic destructive cleanup of other files. |
| Exceptions | Distinguish expected contract or I/O failures from programming defects. CLI handles specific anticipated exceptions, returns e.g. status 2 for bad inputs (argparse also uses 2), status 1 for unexpected failures with safe diagnostics, 0 for complete valid report. Notebook must fail on fatal errors; preserve traceback in private evidence. A row rejection is not a process failure. |
| Privacy | No real or sensitive data, secret tokens, absolute private paths in shared evidence, uncontrolled stdout dumps, environment variable dumps, or raw records embedded in HTML. Use synthetic data only and inspect saved outputs, metadata and Git changes. |
| Safe execution | Review notebooks and code before running; trusted local fixture and package sources only. No shell interpolation of notebook inputs, external services, unknown code execution or dependency installation within notebook cells. |
| Time and memory | For `n <= 1000`, `b <= 65536` input bytes, `u <= n` unique IDs, parse/hash work is proportional to bytes plus row validation; a set provides expected/amortized fast membership, not a worst-case guarantee. Classification and counting typically O(n) after parsing under bounded field lengths; storing rows and IDs costs O(n + u) in addition to bytes and parser overhead. Median via sorting measured values costs O(m log m) time and O(m) additional storage for m measured accepted rows; mean can use sum/count. This design intentionally materializes bounded data and is not a streaming constant-memory solution. Figure rendering/HTML may dominate file size; use stated caps and inspect actual files. |
| Cost | Local CPU and disk only; no paid service or GPU required. Avoid repeated dependency downloads and excessive large charts; keep only required private runs and sanitized evidence. Exact disk/RAM/runtime are platform-dependent, not guaranteed. |

## 15. Deliverables, evidence and runbook

### 15.1 Required implementation and artifacts

Deliver the learner-owned source modules, tests, clean source notebook, seven synthetic fixture files, reviewed direct and resolved dependency specs, local Git change evidence and a concise operational README. For each mandatory successful run retain its authorized executed notebook (or a reviewed sanitized copy and hash of the original), `metrics.json`, `report.png`, selected comparison artifact/evidence, and a `run-manifest.json` produced only after the driver returns and independent checks finish. Keep raw executed notebooks privately if inspection reveals machine-specific paths; share only a reviewed sanitized copy. Preserve original hashes separately when redacting an artifact; a sanitized copy is not byte-identical evidence of the original. Keep failure evidence separately with failed status and no accepted success manifest. The malformed case must never be reclassified as successful simply because an output notebook exists.

For each successful run manifest require these fields (format example, not a generated result):

| Field | Required actual observation |
|---|---|
| `run_id`, `status` | Unique run ID; `passed` only after validation; otherwise record `failed` or `blocked` in a separate status record. |
| `started_utc`, `finished_utc`, `duration_seconds` | Actual timezone-aware UTC times; duration from a monotonic timer when automated, or note manual measurement. |
| `command`, `exit_code` | Sanitized actual invocation, observed process return code; interactive run records method and explicit no-error evidence, with null code if no process exit code is available. |
| `parameters` | Actual input path and run ID; check injected parameters for native runs. |
| `input_sha256`, `source_hashes` | Hash raw bytes parsed, clean source notebook, domain/I/O/plot/CLI modules; record before/after source and input identity. |
| `environment` | Python version, OS/architecture, environment identifier, sanitized interpreter/prefix and kernelspec identity, selected actual package versions and origin checks, resolved-spec hash, `pip check` status. |
| `verification` | Test commands/status, fixture oracle comparison, CLI equivalence, chart values, notebook no-error and kernel checks, defect detection link. |
| `artifacts` | Relative path, SHA-256 and size of each actual artifact; distinguish original and sanitized copy. Do not hash a manifest recursively into itself. |
| `limitations` | Actual unverified conditions, e.g. browser or platform not tested; critical blockers cannot coexist with an accepted project-level pass. |

A successful run does not automatically pass the project gate: other runs or dependency-recreation checks may still be blocked. A manifest is traceability evidence, not cryptographic attestation or proof of authenticity. Do not include placeholders as if measured. Hash the bytes actually used, not a later version of the file. Inspect before/after hashes, and disallow concurrent modifications in this lab. Use reproducible file names and immutable run IDs; separate variable run timestamps from deterministic metrics. If a required evidence item is unavailable, record why instead of fabricating it.

### 15.2 Learner README/runbook requirements

Explain purpose, scope, the admission policy and denominator, accepted-only latency, file-level versus row-level failures, fixture provenance, setup and kernel selection, how to run tests, CLI, notebook, Papermill and nbstripout, how to inspect and recreate results, output locations, known blockers and cleanup. Include the actual commands you used and selected dependency versions. Provide exact relative links to learner-owned source and evidence where appropriate. Do not write that the project has passed until acceptance is verified. This learner README is not the scheduled curriculum `Projects/README.md` (that separate curriculum index will be prepared separately).

### 15.3 Evidence log template

Copy this structure into your private evidence log; fill in observations, not predicted outcomes.

| Check ID | Expected | Observed / evidence path | Status | Remediation / rerun |
|---|---|---|---|---|
| T01 | Contract's mixed known answer | — | not started | — |
| T18 | Two native Papermill runs | — | not started | — |
| T20 | Native strip and verify plus diff | — | not started | — |
| T21 | Recreated environment | — | not started | — |
| T22 | Wrong denominator detected and restored | — | not started | — |

Extend the log to all tests and gates. Allowed project evidence statuses: `not started`, `in progress`, `blocked`, `passed with observed evidence`; for a failed attempt retain a separate failed run record and keep the gate in progress until corrected or blocked. Document the actual cause, including package availability, and re-run failed and regression scenarios. Never mark a diagnostic substitute as native-tool success.

## 16. Debugging playbook and engineering trade-offs

| Symptom | Likely cause / diagnostic | Corrective action |
|---|---|---|
| Rate 25% for mixed | Divided by accepted count | Inspect literal known answer; fix formula, rerun tests and both consumers. |
| Rate 0% for empty | `or 0` fallback, divide-by-zero masked | Represent `None`/null, show explicit undefined label. |
| Mean 250 for mixed | Included rejected row's 400 ms | Compare the accepted measured list (100, 300, 200); enforce population. |
| Comparison mean 400 instead of 200 | Zero latency mistaken for false/missing | Test `is None`, not truthiness. |
| All-invalid admits second row | ID set updated only after admission | Apply first syntactically valid observation policy. |
| Reason bars sum to more than rejected | Multiple independent field errors | Correct if overlapping reasons; label as occurrences, not rows. |
| Malformed batch produces partial metrics | Emitted report before structural validation completed | Fail whole file; no accepted manifest. |
| Notebook works after manual rerun only | Hidden state, stale imports or dependent defaults | Restart; check order, imports and actual parameter injection. |
| CLI and notebook agree but both wrong | Shared defective calculation | Independent known-answer tests and mutation experiment. |
| `ModuleNotFoundError` in notebook only | Different environment, cwd or import shadowing | Inspect kernelspec, interpreter/prefix, import origin and working directory; avoid sys.path hacks. |
| `pip check` nonzero or fresh install fails | Incompatible/unavailable packages | Record exact conflict, use reviewed new compatible spec if authorized; rerun all checks or mark blocked. |
| Papermill output exists with error | Partial notebook artifact | Inspect actual exit status, cell errors and metadata; do not certify success. |
| nbstripout verify fails unexpectedly | Outputs, metadata, wrong config or parsing failure | Inspect diagnostics, pre/post cells and actual help; do not strip evidence originals. |
| Existing chart changes after rerun | Shared output path | Reserve unique run ID, use exclusive writes, compare old hashes. |
| Chart totals disagree with JSON | Recomputed/filtered counts in chart adapter | Use validated summary; assert actual artist/trace values. |

**Trade-offs to defend:** strict file-level validation versus recovery from malformed CSV; strict first-observation duplicate policy versus latest-valid-wins; bounded in-memory clarity versus streaming scale; static PNG versus interactive exploration; one shared module versus independent test oracle; pinning versions versus portability; clean source control versus preserving evidence. Explain why this is a small local analytical application, not production-grade data validation or monitoring. If you extend the policy, create a new version of the contract and tests rather than silently changing expected answers.

## 17. Acceptance criteria and independent mastery gate

All gates below are critical. Numeric assessment cannot compensate for an unverified or failed critical check. Use the applicable stage governance and shared evidence/test/code-review standards when available; this project-specific rubric is a proposed local criterion, not a replacement for them.

| Gate | Measurable acceptance criteria | Required evidence |
|---|---|---|
| G01 — contract | All six structurally valid fixtures match every summary and diagnostic; malformed input fails entirely. Counts, denominator, missing values and reasons reconcile. | T01–T10 results, literal independent oracles, added changed-input tests. |
| G02 — reusable architecture | One shared validation/aggregation implementation, import safe; no copied business rules in CLI or notebook. | Code review, interfaces, T11–T14, CLI JSON and source hash. |
| G03 — correct visualization | Main PNG rendered and inspected, numeric bar heights tested, empty rate labeled undefined, second-library comparison justified and verified. | T15–T16, actual PNGs and comparison evidence; optional HTML/browser limitation separately documented. |
| G04 — clean kernel | Actual intended kernel verified and restart/run-all succeeds; hidden-state negative test and restored run observed. | T17, execution/identity records. |
| G05 — native automation | Two native Papermill runs yield specified different counts/rates and matching independent CLI results; native failure case nonzero with no success acceptance. | T18–T19, executed notebooks, statuses, metrics and source hashes. |
| G06 — clean source | Native nbstripout verify/strip/verify demonstrated on source copy; code/tag/order intact; diff reviewed and authorized evidence retained separately. | T20, actual command statuses, sanitized diff and review. |
| G07 — reproducibility | A newly created environment from recorded dependency spec installs successfully; `pip check` passes; new intended kernel and both native runs/tests verified. | T21, environment records, actual run manifests and equivalence checks. |
| G08 — regression and safety | Independent test catches shared defect; correct implementation restored; failures clean up, no overwrites or sensitive data, resource limits enforced. | T16/T22, before/failure/after evidence, negative tests, privacy review. |
| G09 — handover and defense | Complete runbook, all required sanitized evidence, documented decisions; independently explain and modify the solution. | Actual demonstration, evidence log, reviewer observations; no invented approval. |

### 17.1 Proposed assessment rubric (100 points)

| Criterion | Points | Full-credit requirement |
|---|---:|---|
| Input/quality contract and statistics | 25 | Complete rules, correct results, reason diagnostics and undefined policies. |
| Modular implementation and CLI | 15 | Explicit interfaces, shared logic, safe file boundary and verified output. |
| Visualization and interpretation | 10 | Accurate, legible static and comparison views, correct population. |
| Notebook and native execution | 15 | Clean kernel, two parameter sets, failure evidence. |
| Output hygiene and version control | 10 | Native stripping, verified clean source, evidence preserved. |
| Environment reproduction and provenance | 10 | Actual fresh setup, identity, versions, hashes and reruns. |
| Tests, regression and resource safety | 10 | Independent oracle, boundary/error cases, defect and cleanup tests. |
| Runbook and independent defense | 5 | Clear handover and learner can justify and modify implementation. |
| Total | 100 | — |

Proposed grading: award 0 for absent evidence, half credit for partial demonstrated completion, full credit for complete demonstrated criterion. A score of at least 85/100 **and all nine critical gates passed with observed evidence** is the local recommendation for mastery review; any mandatory blocked check prevents project acceptance regardless of score. The actual shared/stage policy takes precedence. Do not assign a score now: no learner implementation or defense has been assessed.

### 17.2 Independent defense (without AI)

Demonstrate these tasks live or in a recorded private assessment. Use your own code and explain each decision before running. Do not read a full generated solution.

1. Explain the meaning of total, rejected rows and reason occurrences with a multi-issue example. Predict the exact mixed and comparison results.
2. Add a new synthetic valid candidate with a missing latency to the mixed fixture in a temporary copy. Predict the change in total, accepted, rejected, fraction, missing counts and mean before running; construct a new test and verify it. Explain why this differs from adding a zero measurement. Do not add the changed file to the fixed input allowlist permanently unless you intentionally revise the project contract; use pure-function tests or an authorized temporary test configuration.
3. Introduce a deliberate denominator defect, demonstrate a failing independent test and restore the original implementation. Explain why CLI/notebook agreement alone is insufficient.
4. Identify the active kernel and demonstrate fresh execution. Explain how an incorrect interpreter could import a different package version, and how you detect it.
5. Explain what Papermill parameterization proves, what nbstripout proves, what neither proves, and why an output notebook is not necessarily a successful run.
6. Demonstrate one invalid input or write failure and the associated cleanup. Explain why your file boundary is not a hardened sandbox and what a production design would need.
7. Choose an additional quality rule (e.g. a different duplicate admission policy), describe its impact on the data contract, and implement/test it in an isolated variant without altering the original required oracle. No solution is supplied.

Review any AI-generated suggestions as untrusted code. Keep a brief log of which decisions and code were yours, what assistance was used, and what checks you performed; never paste credentials into AI tools. Inspect changes to tests as closely as changes to implementation. Do not delete difficult tests, replace independent values with actual outputs, mock central logic, or mark a blocked check as passed. A self-review is not independent peer approval. When a check fails, isolate the cause, return to the prerequisite, repair, rerun relevant and regression tests, and explain the repair without AI.

## 18. Handover and downstream integration

Once your work meets the local criteria and the applicable stage policy, retain the project evidence for the module completion gate. Use the scheduled `Projects/README.md` as the curriculum navigation/index; it is not an implementation, and its future creation does not prove project completion. The module [completion gate](../completion-gate.md) and [practice questions](../practice-questions.md) are subsequent supporting documents; consult them when available. Their planned links refer to the original curriculum tree, not newly created files in this turn.

This project develops the core habits reused in data engineering ingestion and quality reports, ML dataset checks, reproducible experiment notebooks and AI evaluation reports. It does not demonstrate production-scale reliability, cross-platform numerical identity, formal security or deployment readiness. Carry forward the separation between observations, analytical definitions, artifact integrity, actual execution results and independent acceptance.
