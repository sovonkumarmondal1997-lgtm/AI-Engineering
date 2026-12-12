# Projects — Data Visualization and Notebook Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Directory:** `Projects/`  
**Inventory:** category 84/88 · module 10/14  
**Document role:** curriculum project index and practical orientation, not an implementation repository.  
**Learner project status:** `not started` (initial record; update only with observed evidence).

## 1. Start here

This directory contains one integrated project. Its purpose is to turn an exploratory analysis into a small, reproducible, locally executable engineering workflow. You will inspect synthetic candidate records, derive quality decisions, calculate verified metrics, create a readable report, and run the same analytical code from a notebook and the command line. You will then demonstrate that the analysis can be regenerated without hidden kernel state, using explicit inputs and a documented environment.

| Project | Level | Suggested effort | Required outcome |
|---|---|---|---|
| [01 — Reproducible Data Quality Notebook](01-reproducible-data-quality-notebook.md) | Integrated foundational engineering; intermediate within this module | 8–12 focused hours after prerequisites, plus remediation | A learner-owned modular, tested reporting workflow, clean source notebook, native parameterized executions, and reproducibility evidence. |

Read this index before beginning, then read the **entire project specification**, especially §§5–7 (contracts and test oracles), §9 (milestones), §§11–13 (execution and testing), §15 (evidence) and §17 (acceptance). The linked specification is the detailed source of truth for the project rules, numerical expectations, implementation boundaries and assessment; this index does not replace it or change its requirements. If a requirement appears inconsistent, stop and resolve it against the project brief and applicable stage policy rather than silently changing a test.

### 1.1 Directory boundaries

```text
25-Data-Visualization-and-Notebook-Workflows/
├── SC01-Visualization-Fundamentals-and-Chart-Libraries/
├── SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/
├── Projects/
│   ├── 01-reproducible-data-quality-notebook.md
│   └── README.md                     # this orientation and index
├── README.md                         # module landing page
├── completion-gate.md
├── practice-questions.md
└── roadmap-Data-Visualization-and-Notebook-Workflows.md
```

The project directory in the curriculum contains the two Markdown documents only. The source code, tests, fixtures, environment and executed notebooks belong in your own private working repository, not in this curriculum directory. There is no prebuilt implementation to download or run here. The [module landing page](../README.md), [completion gate](../completion-gate.md), [practice questions](../practice-questions.md) and [module roadmap](../roadmap-Data-Visualization-and-Notebook-Workflows.md) are the remaining scheduled supporting documents. Their links refer to the original curriculum tree; consult them when available. Do not confuse the module landing page, this project index and the learner repository's operational README.

## 2. Learning outcomes and prerequisite checkpoint

After independently building and verifying the project, you should be able to explain the data contract and predict quality metrics, design a safe file boundary, separate reusable computation from I/O and visualization, test independent known answers, render a correct report, and reproduce a parameterized notebook from a documented environment. You should be able to explain why each verification step is necessary, demonstrate a failing regression test, and restore the correct behavior without relying on AI to do the work for you.

Before starting, verify these foundation skills. Use the corresponding modules if a check fails; reading a lesson does not establish mastery.

| Prerequisite | Readiness evidence |
|---|---|
| Programming foundations, functions and collections | Count occurrences using a dictionary or set without mutating the input; explain return values and state. |
| 06 — Exceptions, Validation and Resource Management | Distinguish a recoverable row rejection from a fatal file error; demonstrate cleanup using a context manager. |
| 07 — Text Files, Structured Data and CLI Programs | Parse a small CSV, serialize JSON with a missing value, use relative paths and distinguish stdout, stderr and exit status. |
| 08 — environments, imports and packaging foundations | Identify the active Python executable, create an isolated environment and import a local module. |
| 09 — testing foundations | Write an independent literal expected result and make a negative test fail for the intended reason. |
| 14 — Standard Library Toolkit | Calculate counts, mean, median and a fraction, and hash input bytes; understand timestamps and duration where used. |
| 15 — Bytes, Binary Data and Advanced Text Processing | Explain UTF-8 decoding, byte limits and why Unicode digit predicates are not necessarily ASCII validation. |
| Git basics | Inspect tracked, untracked, working-tree and staged changes locally; do not publish a repository by default. |

### 2.1 Associated Module 25 lessons

| Lesson | Apply it in the project | Independent readiness check |
|---|---|---|
| [25.01 — Matplotlib figure and axes model](../SC01-Visualization-Fundamentals-and-Chart-Libraries/01-matplotlib-figure-and-axes-model.md) | Explicit Figure/Axes; save and close the chart. | Produce one labelled PNG and verify figure cleanup. |
| [25.02 — Choosing the right chart](../SC01-Visualization-Fundamentals-and-Chart-Libraries/02-choosing-the-right-chart.md) | Use a zero-based count chart, correct denominator and missing-value policy. | Explain why a line between unordered categories is misleading. |
| [25.03 — Seaborn and Plotly](../SC01-Visualization-Fundamentals-and-Chart-Libraries/03-seaborn-and-plotly.md) | Compare a second view with the same aggregate, not a new calculation. | Explain estimator, error-bar and hover-data choices. |
| [25.06 — Figures for reports and dashboards](../SC01-Visualization-Fundamentals-and-Chart-Libraries/06-figures-for-reports-and-dashboards.md) | Add labels, units, context and readable annotations. | Trace each plotted number to the tested aggregate. |
| [25.04 — Jupyter notebook workflows](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md) | Ordered cells and clean-kernel execution. | Reproduce and repair a hidden dependency. |
| [25.07 — Notebook kernel environments and reproducible execution](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) | Verify interpreter, imports, dependency versions and input hashes. | Compare actual kernel identity to an independently recorded intended environment. |
| [25.05 — Reproducible notebooks with Papermill and nbstripout](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/05-reproducible-notebooks-with-papermill-and-nbstripout.md) | Native parameterized execution, output cleanup and Git review. | Explain why a stripped notebook is not proof of reproducible execution. |
| [25.08 — Moving reusable notebook logic into tested modules](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/08-moving-reusable-notebook-logic-into-tested-modules.md) | Shared validation, aggregation and regression tests for CLI and notebook. | Show why two consumers of the same module can agree on an incorrect value. |

The learning order above places 25.07 before 25.05 because native notebook automation depends on kernel-environment knowledge. The original file-design order and filenames are unchanged. Revisit any missing prerequisite before attempting its corresponding milestone.

## 3. Environment, setup and implementation location

Use a private local computer with Python 3.13, a supported operating system, a terminal, Git and a browser for the notebook frontend. The project is CPU-only and requires no GPU, paid API, cloud service or remote Git repository. The brief suggests allowing about 2 GiB free RAM beyond the OS and 2 GiB disk for planning; these are not measured minimum requirements. Check available resources, particularly when recreating an environment.

| Tool | Role |
|---|---|
| Python 3.13, `venv`, pip | Isolated environment and recorded dependency resolution. |
| `csv`, `pathlib`, `io`, `collections`, `statistics`, `math`, `json`, `hashlib`, `argparse`, `unittest` | Standard-library processing, CLI, provenance and testing; see the brief for all utilities. |
| Matplotlib | Required static PNG report. |
| Seaborn **or** Plotly | Required second-library comparison; Plotly HTML is optional, with the trace-evidence fallback specified in §10.2. |
| Jupyter Notebook, IPython, ipykernel | Notebook document and selected Python execution kernel. |
| Papermill (documented baseline 2.7.0) | Required native parameterized runs and native failure verification. |
| nbstripout | Required native verify/strip/verify on a disposable source copy. |
| Git | Local baseline and change inspection. A clean filter is optional; the reviewed diff is required. |
| nbformat/nbclient | Optional diagnostic execution/inspection, not a substitute for either required native tool. |

Create your own workspace, for example `quality-notebook-lab/`, outside this curriculum. Follow [the project specification §4](01-reproducible-data-quality-notebook.md#4-tools-environment-and-workspace) for the proposed structure, `.gitignore`, dependency installation and kernelspec registration. Your repository should contain your operational `README.md`, `quality.py`, `quality_io.py`, `quality_plot.py`, `report_cli.py`, `test_quality.py`, `report.ipynb`, `requirements.in`, `requirements-resolved.txt`, the seven `data/` fixtures, and private `runs/` and `evidence/` directories. These are implementation targets, not existing files supplied by this index. If you choose a different internal organization, preserve the public analytical contracts and document equivalent commands.

### 3.1 Setup checklist

1. Create the private workspace and a local Git repository. Establish ignore rules before staging anything; retain source and synthetic fixtures only after review. Keep runs, evidence, environments and temporary copies private.
2. From that root create an isolated virtual environment (`python3.13 -m venv .venv` on POSIX, or `py -3.13 -m venv .venv` with the Windows launcher). Activate it or use its explicit interpreter path; do not disable execution-policy safeguards to activate it.
3. Write reviewed `requirements.in` with the chosen libraries, including Papermill and nbstripout; install using `python -m pip install -r requirements.in` from the intended environment. Run `python -m pip check`. Record actual Python, operating system, installed versions and a resolved dependency specification (`python -m pip freeze > requirements-resolved.txt` only at a new output path). A dependency snapshot is not a portable lock guarantee.
4. Check existing names with `jupyter kernelspec list`. Register an unused lab kernelspec from the same environment with `python -m ipykernel install --user --name c02-quality --display-name "Python (C02 quality lab)"` (substitute a unique name if already present). Inspect `kernel.json` and independently record expected interpreter, prefix, versions and import origins. Verify these against the actual kernel during execution, not only the terminal. Do not overwrite a different kernel's registration.
5. Create the seven exact fixtures from §7. Check the installed tools with `papermill --version`, `papermill --help`, `nbstripout --version`, and `nbstripout --help`. Stop on dependency or tooling failures and record the specific blocker. Follow §4.4 and §12.2 for environment details and recreation.

The command examples assume your intended environment and workspace root. They are individual steps, not a script that safely proceeds after failures. Verify each exit status and stop on unexpected errors. No actual installations, kernel registrations or execution have been performed on your computer by this curriculum index.

## 4. Data rules and expected outcomes

The project is about **admission of raw candidates**, not replaying earlier lessons' recorded `outcome` values. The input header is exactly `id,day,service,size_kib,latency_ms`. Use only the supplied synthetic fixtures, UTF-8 without BOM, and the complete validation rules of §5. Required fields must be valid; a blank optional latency is permitted. A valid zero latency is a measurement. The first syntactically valid ID reserves that ID even if other fields fail, and subsequent valid occurrences are duplicates. Reset duplicate state per independent call. A row can have multiple reasons but counts as one rejected candidate. Fatal file-level structural errors abort the entire report; they never create a successful partial denominator. Do not import a previous lesson's outcome-based schema as this project's contract.

For structurally valid inputs: `total = accepted + rejected`; `reject_rate = rejected / total` when total is positive, otherwise Python `None` / JSON `null`. Latency statistics include **only accepted candidates with a measured latency**; if none exist, mean and median are undefined. Do not replace missing values with zero. Use §6 for the complete `quality-v1` JSON schema, invariants, reason diagnostics and floating-point tolerances.

| Fixture in `data/` | Total | Accepted | Rejected | Rejection fraction | Measured accepted count | Mean / median (ms) |
|---|---:|---:|---:|---:|---:|---:|
| `mixed.csv` | 5 | 4 | 1 | 0.2 | 3 | 200 / 200 |
| `comparison.csv` | 4 | 2 | 2 | 0.5 | 2 | 200 / 200 |
| `empty.csv` | 0 | 0 | 0 | null | 0 | null / null |
| `all-valid.csv` | 2 | 2 | 0 | 0.0 | 2 | 5000 / 5000 |
| `all-invalid.csv` | 2 | 0 | 2 | 1.0 | 0 | null / null |
| `multi-issue.csv` | 4 | 1 | 3 | 0.75 | 0 | null / null |
| `malformed.csv` | — | — | — | — | — | File-level failure |

These are specified independent test oracles, **not observed learner results**. See [§7.8](01-reproducible-data-quality-notebook.md#78-expected-metrics-and-rejected-row-diagnostics) for every summary field and exact rejection diagnostics. Do not hardcode the table in application code. A changed-input test must compute a new correct result. The required charts display counts `[4, 1]` and `[2, 2]` respectively; the header-only case displays `[0, 0]` and explicitly states that the rate is undefined. A successful all-invalid batch is different from a malformed-file failure.

## 5. Recommended implementation sequence

Follow the existing milestones; use the guided warm-up and parameter planning from §9 before independent implementation. The architecture is intentionally small: bounded file acquisition and provenance → shared candidate validation/classification and summary → CLI and notebook adapters → figures and verified evidence. Keep the notebook as orchestration and explanation, not the owner of the business rules.

| Milestone | Work to complete | Evidence before advancing |
|---|---|---|
| M0 | Setup, environment, data fixtures, private source control | Intended Python and fixtures identified; dependencies resolved or precise blocker recorded. |
| M1 | Manually classify fixture rows, calculate expected summary, sketch report | Independent oracle and explanation agree with §7. |
| M2 | Implement domain logic independently in `quality.py` | Correct classifications, statistics, boundaries and fatal errors; T01–T10. |
| M3 | Add I/O, CLI, plotting and integration tests | Shared logic, real JSON/exit statuses, correct chart values and cleanup; T11–T16. |
| M4 | Create clean, parameterized `report.ipynb` | Kernel identity, restart/run-all, negative hidden-state case and restored result; T17. |
| M5 | Run native Papermill for two inputs and malformed case; native nbstripout on source copy | Actual executed outputs/statuses, strip verification and Git diff; T18–T20. |
| M6 | Recreate environment, repeat required runs, introduce and repair a deliberate defect | Fresh dependency installation, tested equivalence, failure and recovery evidence; T21–T22. |
| M7 | Review evidence, write runbook and defend decisions independently | All nine critical gates assessed; no unexplained failure or blocker reported as success. |

### 5.1 Entry points and command reference

Run from your own project root after writing the named files and completing setup. These are the command targets from the specification, not commands that can run in this curriculum folder. Preserve actual commands and statuses in your runbook.

```shell
python -m unittest -v test_quality
python -O -m unittest -v test_quality
python report_cli.py --input data/mixed.csv
python report_cli.py --input data/comparison.csv
python report_cli.py --input data/empty.csv
python report_cli.py --input data/malformed.csv
```

The malformed command is a required negative test: expect a nonzero exit and no successful JSON report. Do not mistake that intended failure for a failed positive test. Inspect diagnostics. The optimized test runner does not automatically optimize notebook kernels or subprocesses. For the interactive path, launch `jupyter notebook`, select the intended kernel and use a new run directory and run ID. Restart the kernel and run every cell in order; verify identity and metrics. Save authorized outputs separately from the clean source.

For the native workflow, follow [§11.3](01-reproducible-data-quality-notebook.md#113-native-papermill-execution-required) for the full commands (including working directory and timeout flags). For example, after exclusively reserving `runs/mixed-01/` and checking the installed help:

```shell
papermill report.ipynb runs/mixed-01/executed.ipynb -k c02-quality --cwd . --start_timeout 60 --execution_timeout 60 -r input_path data/mixed.csv -r run_id mixed-01
```

Use the same source for `comparison.csv` with `comparison-01` and a separate output directory; verify both actual native runs and the expected malformed-input failure in another directory. Do not reuse an executed notebook as the source. Check status, injected parameters, output errors, metrics, chart data and input/source hashes independently. An output notebook can exist for a failed run. Do not accept its mere existence as success.

Use the disposable, safely populated source copy described in [§12.1](01-reproducible-data-quality-notebook.md#121-output-cleaning-workflow-required), not your only notebook or an executed Papermill result:

```shell
nbstripout --verify report-cleaning-copy.ipynb
nbstripout report-cleaning-copy.ipynb
nbstripout --verify report-cleaning-copy.ipynb
```

First verify should fail for a demonstrated would-strip change, then strip and verify should succeed. Inspect source text, cell order, parameter tag and metadata policy before accepting the result. `git status --short`, `git diff -- report.ipynb` and `git diff --cached -- report.ipynb` provide complementary views of the local changes. Do not interpret a clean diff alone as proof that nothing sensitive exists. Keep evidence separately. Follow §12.2 to create `.venv-recreated` from scratch, install the recorded dependency specification, pass `pip check`, register a new unique kernel and repeat the tests and both parameterized runs with new IDs. A fresh kernel in the original environment is not this recreation step.

## 6. Safety and resource rules

- Use synthetic data only. No real customer data, secrets, credentials or production infrastructure. Inspect source, metadata, attachments, saved outputs, Git history and any HTML data before sharing; output stripping is not sanitization.
- Trust the private project root and use only the exact seven permitted input paths. Reject unsafe paths, symlinks, nonregular files, unexpected existing outputs and invalid run IDs as specified. Use unique reserved run directories and exclusive writes; no concurrent writers. These restrictions are a local lab boundary, not a general security sandbox.
- Respect the brief's limits: 65,536 bytes per fixture, 1,000 candidates, at most 10 executable notebook cells, figure size at most 10×8 inches at nominal 150 dpi, one main and at most one comparison figure, and optional HTML at most 10 MiB. Initial kernel startup and per-cell budgets are 60 seconds; supervise the separate 10-minute whole-run cap. Record justified changes and limitations rather than weakening tests silently. See §§4.2 and 14 for exact policies.
- Use context managers and explicit resource ownership. Close owned figures, release files and shut down kernels. On failure, preserve sanitized failure evidence separately, do not publish partial results as successful, and use a new run ID for retries. Remove only verified lab resources you created; do not change system Python, global Git settings or unrelated kernelspecs.
- Verify any AI-assisted code, including tests, before running. Do not install unreviewed dependencies or execute unknown notebooks. Work on copies for deliberate defects, never on an accepted source or valuable output.

## 7. Deliverables and evidence navigation

Use [§15](01-reproducible-data-quality-notebook.md#15-deliverables-evidence-and-runbook) for the complete artifact and manifest contract. The table below is a navigation checklist, not a generated implementation or evidence record.

| Deliverable | Intended location in your workspace | Evidence to inspect |
|---|---|---|
| Source modules and test suite | `quality.py`, `quality_io.py`, `quality_plot.py`, `report_cli.py`, `test_quality.py` | Interfaces, independent known-answer and negative tests, source hashes, import behavior. |
| Source notebook and seven fixtures | `report.ipynb`, `data/` | Clean reviewed cells, parameter tag, input contract and raw-byte hashes. |
| Direct and resolved dependencies | `requirements.in`, `requirements-resolved.txt` | Actual versions, environment and `pip check` results, recreated run records. |
| Successful run outputs | `runs/<run_id>/executed.ipynb` (native runs), `metrics.json`, `report.png`, comparison artifact/evidence | Actual execution status, complete JSON, bar values, legible figure, no sensitive output. |
| Successful run manifest | `runs/<run_id>/run-manifest.json` | Actual command, timestamps/duration, parameters, environment, verification, relative paths, sizes and hashes. Publish pass only after independent checks. |
| Failure and source hygiene evidence | private `evidence/` and separate failed-run records | Negative cases, mutation and restore, native strip/verify statuses, reviewed Git diff, source and authorized output separation. |
| Operational documentation | learner workspace `README.md` and private evidence log | Actual setup and run commands, known blockers, cleanup, test/gate results and defense notes. |

An interactive run may record its method and no-error evidence rather than a process exit code; the manifest uses `null` for unavailable interactive exit status as specified. A sanitized artifact has its own hash; retain original hashes and do not claim redacted bytes are identical. Keep raw and sanitized evidence private by default. A hash identifies bytes, not analytical correctness. Do not create a success manifest for a failed, incomplete or merely diagnostic run.

### 7.1 Learner-owned implementation reference (fill after creation)

- Workspace / local repository reference: **not created or linked in this curriculum index**. Add your actual private relative path or authorized repository link when the implementation exists.
- Operational README reference: not recorded yet.
- Reviewed source revision or hash: not recorded yet.
- Evidence log / run-manifest references: not recorded yet.

Update these fields only with actual links/paths that you can open and review. Never invent a repository URL or share a private machine path publicly. Do not add source files to the canonical curriculum tree.

## 8. Testing, acceptance and remediation

The full test plan is [§13](01-reproducible-data-quality-notebook.md#13-test-and-verification-plan): T01–T22 are required scenario identifiers, not necessarily a count of test methods. Check the six valid fixtures and malformed input, boundaries, changed inputs, reasons, safe I/O, CLI success/failure, plot data, cleanup, clean kernel, two native runs, native failure, stripping, recreation and shared-defect detection. Use actual test results and independent expected values. Do not generate test expectations by copying the implementation's result, mock the central logic, delete failing tests or accept identical but wrong notebook/CLI results.

The [project acceptance criteria](01-reproducible-data-quality-notebook.md#17-acceptance-criteria-and-independent-mastery-gate) define nine critical gates. Start with the following tracking table; fill evidence only after execution.

| Gate | Verification reference | Initial learner status | Evidence / remediation |
|---|---|---|---|
| G01 — contract | T01–T10; all independent summary/diagnostic oracles and malformed-file failure | not started | — |
| G02 — reusable architecture | T11–T14; shared implementation and CLI contract | not started | — |
| G03 — correct visualization | T15–T16; static PNG, second-library comparison, readability and values | not started | — |
| G04 — clean kernel | T17; actual intended kernel and hidden-state negative test | not started | — |
| G05 — native automation | T18–T19; two successful Papermill runs and malformed failure | not started | — |
| G06 — clean source | T20; native nbstripout verification, preserved source and diff | not started | — |
| G07 — reproducibility | T21; genuinely recreated isolated environment, tests and both native runs | not started | — |
| G08 — regression and safety | T16/T22; wrong denominator detected/restored, cleanup, bounds and privacy | not started | — |
| G09 — handover and defense | §15 and §17.2; actual evidence and independent explanation/modification | not started | — |

Use `not started`, `in progress`, `blocked`, or `passed with observed evidence` as gate statuses. Keep actual failed attempts in separate failure records and retain their sanitized diagnostics. No critical failure or blocker can be averaged away. The brief's proposed local assessment is 85/100 or higher **and all nine gates passed with observed evidence**, subject to actual stage policy. Do not award a score or claim mastery now.

If Papermill, nbstripout or dependency recreation is unavailable, mark the applicable gate blocked and record the actual missing requirement, attempted command, relevant diagnostic, platform and proposed remediation. A manually executed or nbclient-run notebook can help diagnose logic but cannot pass native automation; clearing outputs manually cannot pass native stripping; borrowed system packages cannot pass fresh environment recreation. A local diagnostic run is not permission to omit a critical gate. After remediation rerun the failed check and related regression checks, update evidence and explain the repair without AI.

## 9. Independent implementation and project status

Work through the guided examples in §9, then independently design the core functions, tests, integration and notebook. Use the seven no-AI defense tasks in §17.2 to explain overlapping reasons and known answers, predict a changed input, demonstrate a deliberate defect and recovery, verify the active kernel, distinguish strip/execute, demonstrate invalid-input or write-failure cleanup, and justify and test a safe rule modification. Review any AI contribution and its test changes; retain an honest assistance log. A self-review is not independent peer approval. Do not request or rely on a complete generated solution before the independent attempt.

| Status item | Initial record |
|---|---|
| Curriculum project brief and index | Documents for the learning task; not executable implementation evidence. |
| Learner readiness | Not assessed. |
| Learner implementation | not started |
| Tests, charts, native runs and recreation | not started |
| Project acceptance and mastery | Not assessed; no score assigned. |
| Next learner action | Read the full specification, verify prerequisites and begin M0 in a private workspace. |

After the lab, revisit this index. Record the actual workspace reference, gate statuses, test commands and artifact locations, unresolved blockers and next remediation action. Retain your detailed runbook and evidence separately. Apply the module completion gate and approved shared standards when available. The project integrates habits used later in data-quality and transformation pipelines, production Python applications, NumPy/Pandas workflows, data engineering and ML experiment tracking. It does not claim production readiness, deployment or cross-platform numerical identity.
