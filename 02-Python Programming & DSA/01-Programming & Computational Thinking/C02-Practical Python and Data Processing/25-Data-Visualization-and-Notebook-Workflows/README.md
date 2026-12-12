# Module 25 — Data Visualization and Notebook Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Document:** module-root `README.md` · category 85/88 · module 11/14  
**Scope:** reproducible technical reports and notebooks · 2 subcategories · 8 technical lessons · 1 integrated project · 14 Markdown files.  
**Learner status:** `not started` (initial tracking record, not an assessment).  
**Teaching baseline:** Python 3.13; use compatible, recorded dependency versions.

## 1. Start here — purpose and boundaries

A correct Python calculation is useful only if another person can understand the result, trace it to the input and reproduce it. This module connects two complementary competencies: visual communication and reproducible computational analysis. You will move from a labeled Matplotlib figure to an evidence-linked report, then from interactive notebook exploration to a parameterized, independently tested workflow.

The central engineering question is: **can the same validated input produce the same verified analytical result in a clean execution environment, regardless of whether a notebook or command-line program requests it?** A chart that looks right, a cell that runs once, or matching results from two consumers of the same erroneous function are not sufficient evidence.

This is the fifth and final module in the original C02 file-design sequence. It builds on validation and safe cleanup (Module 06), structured files and CLI programs (07), the standard-library toolkit (14), and encoding (15 where applicable). Environment/import knowledge (08) and testing (09) from the wider stage are prerequisites, not newly owned topics. The immediate outcome is a small local report, not a production BI service, a deployed dashboard, an ML model or a distributed analytics system.

**Exit outcome:** reproduce report metrics using tested Python modules and clean-kernel execution. Demonstrate readable charts, explicit input and dependency provenance, native notebook automation and source-output separation. A blocked requirement must be recorded and remediated before claiming completion.

### 1.1 Learning objectives

By the end of the module, demonstrate that you can:

- Construct and export labeled figures, manage plot resources, and distinguish Figure, Axes, Axis and Artist.
- Select a chart appropriate to the question, data type, units and statistical population; explain scale, bins, sample size, uncertainty and missing data.
- Use Matplotlib, Seaborn and Plotly appropriately; verify that multiple representations preserve the same underlying values.
- Communicate report metrics clearly with meaningful labels, comparison scales, readable annotations and source context.
- Explain notebook documents, cells, kernel memory, execution order and hidden dependencies; reproduce and repair an out-of-order failure.
- Verify the selected interpreter, kernelspec, package versions and import origins; document input hashes, working directory and deterministic inputs.
- Execute a source notebook natively with Papermill using two parameter sets; manage output notebooks and distinguish failure evidence from successful results.
- Use native nbstripout on a source copy, verify the cleaned document, review the Git diff and retain authorized evidence separately.
- Extract reusable validation and aggregation logic into Python modules with explicit interfaces and independent known-answer tests.
- Deliver an independently implemented quality report that reconciles CLI, notebook, chart and fixture expectations, including undefined rates and failure cases.

## 2. Original module tree and file navigation

Keep the canonical paths below unchanged. Non-consecutive filenames are intentional. The file-design order (75–88 in the category, 01–14 in the module) is not necessarily the dependency order in which you should study the material.

```text
25-Data-Visualization-and-Notebook-Workflows/
├── SC01-Visualization-Fundamentals-and-Chart-Libraries/
│   ├── 01-matplotlib-figure-and-axes-model.md
│   ├── 02-choosing-the-right-chart.md
│   ├── 03-seaborn-and-plotly.md
│   └── 06-figures-for-reports-and-dashboards.md
├── SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/
│   ├── 04-jupyter-notebook-workflows.md
│   ├── 05-reproducible-notebooks-with-papermill-and-nbstripout.md
│   ├── 07-notebook-kernel-environments-and-reproducible-execution.md
│   └── 08-moving-reusable-notebook-logic-into-tested-modules.md
├── Projects/
│   ├── 01-reproducible-data-quality-notebook.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Data-Visualization-and-Notebook-Workflows.md
```

### 2.1 SC01 — Visualization Fundamentals and Chart Libraries

SC01 owns the construction, selection, interpretation and export of trustworthy figures. The learning progression is mechanical plotting → analytical selection → statistical and interactive libraries → report-oriented design. All four lessons are required; advanced visualization or dashboard deployment is outside this module.

| Category / module position | Lesson | Purpose | Minimum practical evidence |
|---|---|---|---|
| 75/88 · 01/14 | [01-matplotlib-figure-and-axes-model.md](SC01-Visualization-Fundamentals-and-Chart-Libraries/01-matplotlib-figure-and-axes-model.md) | Figure/Axes/Axis/Artist ownership and explicit plotting; headless export and cleanup. | Create a labeled multi-Axes PNG from a small fixture, inspect it, and close the figure; demonstrate a controlled failure. |
| 76/88 · 02/14 | [02-choosing-the-right-chart.md](SC01-Visualization-Fundamentals-and-Chart-Libraries/02-choosing-the-right-chart.md) | Choose chart, encoding, scale, binning and aggregation from the analytical question. | Compare counts, trends, distributions and relationships using the same table; justify bins, denominator and missing-data policy. |
| 77/88 · 03/14 | [03-seaborn-and-plotly.md](SC01-Visualization-Fundamentals-and-Chart-Libraries/03-seaborn-and-plotly.md) | Statistical graphics versus interactive exploration; estimators, uncertainty and traces. | Plot the same numeric pairs in both libraries; inspect values, aggregation, static output and interactive HTML. |
| 78/88 · 04/14 | [06-figures-for-reports-and-dashboards.md](SC01-Visualization-Fundamentals-and-Chart-Libraries/06-figures-for-reports-and-dashboards.md) | Report-ready communication, accessible encoding and evidence-linked views. | Export PNG/SVG and create a comparable interactive view from the same tested aggregate; inspect labels and empty states. |

### 2.2 SC02 — Notebook Execution, Reproducibility and Code Reuse

SC02 owns the execution and verification discipline behind the report. It moves from interactive exploration to explicit environment identity, parameterized execution, clean source and shared tested logic. Notebook convenience does not replace software-engineering fundamentals.

| Category / module position | Lesson | Purpose | Minimum practical evidence |
|---|---|---|---|
| 79/88 · 05/14 | [04-jupyter-notebook-workflows.md](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md) | Notebook document, cells, kernel memory and execution order. | Reproduce hidden-state failure, repair ordering, restart/run all, and verify expected metrics and a plot. |
| 80/88 · 06/14 | [05-reproducible-notebooks-with-papermill-and-nbstripout.md](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/05-reproducible-notebooks-with-papermill-and-nbstripout.md) | Parameterized native execution, status records and clean source notebooks. | Run two input parameter sets with Papermill; preserve results separately, strip a copy with nbstripout, verify and inspect Git diff. |
| 81/88 · 07/14 | [07-notebook-kernel-environments-and-reproducible-execution.md](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) | Environment and kernelspec identity, paths, pinned dependencies, input hashes and random seeds. | Verify actual interpreter and imports; compare fresh kernels and attempt full environment recreation; record a blocker if necessary. |
| 82/88 · 08/14 | [08-moving-reusable-notebook-logic-into-tested-modules.md](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/08-moving-reusable-notebook-logic-into-tested-modules.md) | Refactor validation and aggregation into explicit reusable interfaces, separate I/O and plotting. | Run CLI and notebook against the same tested module; catch and restore an intentional shared defect with independent tests. |

### 2.3 Integrated project and supporting documents

| Category / module position | File | Role |
|---|---|---|
| 83/88 · 09/14 | [Projects/01-reproducible-data-quality-notebook.md](Projects/01-reproducible-data-quality-notebook.md) | Independent integrated project brief: contract, fixtures, implementation, test plan, rubric and acceptance. |
| 84/88 · 10/14 | [Projects/README.md](Projects/README.md) | Project orientation, milestones, setup, evidence and navigation; read before implementing. |
| 85/88 · 11/14 | `README.md` (current document) | This landing page: scope, prerequisites, dependency-aware study and progress checkpoint. |
| 86/88 · 12/14 | [completion-gate.md](completion-gate.md) | Module-level competency and evidence checks; required for completion, not merely a score. |
| 87/88 · 13/14 | [practice-questions.md](practice-questions.md) | Retrieval practice, code reading, debugging and independent exercises before mastery review. |
| 88/88 · 14/14 | [roadmap-Data-Visualization-and-Notebook-Workflows.md](roadmap-Data-Visualization-and-Notebook-Workflows.md) | Local study plan, dependencies, practice outcomes and evidence checkpoints; not the lessons themselves. |

The `Projects/` directory holds the project specification and its index, not the learner implementation. Create the project workspace separately. The module roadmap, practice questions and completion gate have their own scheduled file positions; if a linked document has not yet been delivered, treat it as a pending curriculum dependency, not evidence that it exists or has been approved. Place each downloaded file in its canonical relative location before checking links.

## 3. Prerequisite diagnostic

Complete these checks independently before advancing. The roadmap lists Modules 07, 08, 09, 14 and 15 where relevant, plus basic arithmetic and chart reading. Module 06 supports safe failure handling throughout. Revisit the relevant material if you cannot perform a check; do not treat this README as a substitute for prerequisite lessons.

| Knowledge | Diagnostic task (use synthetic data) | Ready when you can explain |
|---|---|---|
| Python expressions, collections and functions | Compute accepted/rejected counts from five explicit records in a function; return a result without reading globals. | Parameters, return value, scope, list/dictionary iteration and `None`. |
| Module 06 — exceptions, validation and cleanup | Reject a malformed input, close a file even when reading fails, and distinguish failure from a legitimate empty result. | Why exceptions, cleanup and explicit contracts matter; why `assert` is not untrusted-input validation. |
| Module 07 — CSV, JSON, files and CLI | Read a small UTF-8 CSV with explicit headers; serialize a missing rate as JSON `null`; pass a relative input path to a CLI. | Structured data, encoding, schema errors, standard streams and exit status. |
| Module 08 — environments and imports | Identify the intended Python executable and installed package version in an isolated environment; import your own module from the documented working directory. | How import resolution, interpreter selection, venv and package installation relate. |
| Module 09 — testing | Write known-answer, boundary and invalid-input tests; temporarily change a formula and observe a meaningful failure. | Test oracle, regression, setup/cleanup and failure interpretation. |
| Module 14 — mathematics, statistics and utilities | Compute a count, fraction, mean and median by hand; explain how missing latency affects the population; calculate a file hash. | Denominator, units, descriptive statistics, random seed and what a hash does and does not establish. |
| Module 15 — encoding where applicable | Read a UTF-8 fixture and identify a decoding failure rather than silently replacing invalid bytes. | Bytes versus text, explicit encoding and failure policy. |
| Git basics | In a disposable local repository, inspect working and staged changes and distinguish ignored from tracked files. | Why a clean diff or `.gitignore` alone does not prove that no secrets exist. |
| Basic arithmetic and chart reading | Explain 4 accepted out of 5 versus 1 rejected out of 5, and read a labeled axis. | Fraction versus displayed percentage, units, zero versus undefined. |

**Checkpoint:** for 5 candidates with 4 accepted and 1 rejected, the rejection fraction is `1 / 5 = 0.2` (20%). With zero candidates, the denominator is zero and the rate is undefined (`None`, JSON `null`). A malformed file is a failure, not a successful zero-candidate report. These are core invariants, not a complete implementation.

## 4. Recommended learning sequence

Use the subcategories in dependency order. Read the [module roadmap](roadmap-Data-Visualization-and-Notebook-Workflows.md) when available, then use this sequence as the practical navigation plan. The original roadmap estimates **20–32 hours**; the expanded individual lesson study budgets total 31–40 focused hours and the project adds 8–12 hours (39–52 hours before additional remediation, assessment or setup). Treat the former as the roadmap estimate and the latter as an instructional planning estimate for completing all expanded materials, not a mandatory time quota or a change to the roadmap. Progress depends on demonstrated mastery.

| Study step | Learning action | Readiness evidence |
|---|---|---|
| 0 | Complete the prerequisite diagnostic and prepare a private workspace. | Correct basic calculations, safe file read and known-answer test; intended Python identified. |
| 1 | SC01: 25.01 → 25.02 → 25.03 → 25.06. | Labeled plots, justified chart choices, explicit statistical settings, comparable static/interactive outputs. |
| 2 | SC02: 25.04. | Hidden-state experiment, corrected top-to-bottom notebook and clean-kernel output. |
| 3 | Read 25.05's parameterization concepts and setup bridge, then 25.07 for interpreter, kernel and dependency verification. | Actual kernel identity, input manifest, environment records and fresh-kernel checks. |
| 4 | Return to 25.05 and complete native Papermill and nbstripout exercises using the verified environment. | Two parameterized runs, observed failure and clean-source diff; record exact installation blocker if needed. |
| 5 | Complete 25.08. | Reusable module, independent tests, fresh notebook and CLI equivalence; shared-defect detection. |
| 6 | Read [Projects/README.md](Projects/README.md), then implement the [project specification](Projects/01-reproducible-data-quality-notebook.md). | All required deliverables and observed acceptance-gate evidence. |
| 7 | Work through [practice questions](practice-questions.md) and apply the [completion gate](completion-gate.md). | Independent explanations, coding and remediation; no unresolved critical checks. |

File 05 depends in practice on File 07, while File 07 builds on the notebook and automation concepts in Files 04 and 05. The concept-first/revisit sequence resolves the pedagogical dependency without renaming or reordering canonical files. A first pass through File 05 is not the same as completing its native execution checks.

### 4.1 Active learning protocol

For each lesson, first explain the problem in your own words, predict the example, reproduce it in a scratch script or notebook, modify one meaningful input, inspect output and run a negative case. Explain the mechanism, failure mode, trade-off and when not to use the tool. Record the test, evidence and unresolved limitations. Complete independent exercises without a supplied complete solution; revisit mistakes after a day and a week. If AI helps, inspect every generated change, run independent tests, and demonstrate the relevant coding and debugging without AI. A passing test generated from the same erroneous implementation is not independent evidence.

## 5. Computing environment and tools

Use a personal CPU-based computer with Python 3.13, a private local workspace, a text editor/terminal and browser for the interactive Jupyter exercises. No GPU, cloud account, paid API or production data is required. Module 08 owns general environment setup; File 07 owns detailed kernel/environment verification. The project brief gives resource budgets and exact setup instructions. Use a supported OS, record its version and interpreter, and account for storage when creating a second environment.

| Tool or dependency | Role / scope |
|---|---|
| Python standard library: `csv`, `io`, `pathlib`, `re`, `json`, `collections`, `statistics`, `math`, `random`, `hashlib` | Parsing, contracts, counting, descriptive statistics, deterministic examples, output and input identity. |
| `sys`, `platform`, `importlib.metadata`, `venv`, `argparse`, `unittest`, `tempfile`, `subprocess` where applicable | Identity checks, isolated setup, CLI, known-answer tests and disposable verification. |
| Matplotlib | Required main visualization and headless/static export. Selected lesson baseline 3.10.8. |
| Seaborn and Plotly | Both studied in File 03; project comparison requires one of them. Selected baselines 0.13.2 and 6.5.2. Plotly HTML may contain embedded data. |
| NumPy and pandas | Supporting dependencies/table examples for File 03; selected baselines 2.3.5 and 2.2.3. Not a replacement for later NumPy/pandas curriculum. |
| Pillow | Image verification in selected exercises; lesson baseline 12.3.0. Choose a compatible version for the isolated environment. |
| Jupyter Notebook, IPython, ipykernel | Notebook frontend and Python execution. Selected lesson baselines 7.5.3, 9.14.0 and 7.2.0. |
| jupyter-client, nbformat, nbclient | Kernel inspection and independent headless diagnostics; selected baselines 8.8.0, 5.10.4 and 0.10.4. Not native Papermill/nbstripout substitutes. |
| Papermill | Required parameterized notebook execution. Documented baseline 2.7.0. |
| nbstripout | Required source-copy cleanup and verification; select compatible release, record version and check installed help. |
| Git and pip | Local diff review, dependency installation, consistency check and resolved dependency record. |
| Optional Plotly static exporter | Only if needed in optional work, follow File 03 compatibility guidance. Main static report uses Matplotlib; no extra exporter is required. |

The listed versions are selected lesson baselines, not a universal compatible lockfile or a claim of the newest releases. Install only needed packages from approved sources in the intended virtual environment. Review direct and transitive requirements, inspect the actual interpreter and kernel, use `python -m pip check`, record the resolved environment, and recreate it for the project. A copied venv, a `pip freeze` list without a successful installation, or a fresh kernel borrowing outside packages does not establish a recreated environment. If required packages are missing or incompatible, mark affected checks blocked and record the exact diagnostic; do not silently downgrade requirements. Follow [File 07](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) and the project setup procedure rather than installing inside arbitrary notebook cells.

## 6. Theory and practical coding expectations

| Competency | Required demonstration |
|---|---|
| Visualization mechanics | Explain Figure/Axes/Axis ownership, choose a noninteractive backend for batch work, save and close a figure. |
| Analytical semantics | Select a chart by question; justify units, population, bins, sample size, uncertainty and scale; explain why correlation is not causation. |
| Static versus interactive | Compare equivalent values in both libraries, verify intentional estimators and hover data, inspect exports rather than merely checking that files exist. |
| Report integrity | Use one tested aggregate for comparable views, disclose missing observations and denominators, and check readable labels and non-color cues. |
| Notebook execution | Demonstrate out-of-order state and failure; correct the document and run all cells in a fresh kernel. |
| Environment reproducibility | Record intended and actual interpreter, packages and imports, paths, hashes and seed; distinguish repeatability in one runtime from dependency recreation. |
| Automated execution and hygiene | Use native parameterized execution and output stripping; retain sanitized evidence and review source differences. |
| Reusable code and testing | Separate domain logic from I/O, visualization and notebook orchestration; verify normal, empty, malformed and boundary cases independently. |

Apply the evidence contract in each lesson. For numerical comparisons, use exact equality for integer counts and justified tolerances for floating-point quantities where needed. Identical chart pixels or notebook bytes across all platforms are not required; compare semantic results and documented tolerances, inspect rendering, and preserve actual hashes for artifact identity. Do not infer the accuracy of a chart from appearance alone.

## 7. Integrated project — Reproducible Data Quality Notebook

Start with [Projects/README.md](Projects/README.md) and follow the complete [project specification](Projects/01-reproducible-data-quality-notebook.md). The project assesses independent development, not copying the example from File 08. Earlier lessons use recorded processing outcomes; here you classify raw candidate records according to the project's explicit validation contract, including its duplicate and missing-data rules. Do not substitute the earlier eight-attempt fixture for the project's required five-candidate mixed fixture.

The project requires a learner-created private repository with reusable modules, a CLI, a parameterized notebook, independent tests, a static Matplotlib PNG and a second-library comparison. Run the notebook from a fresh selected kernel; execute two input parameters natively with Papermill into separate run directories. Use native nbstripout on a source copy and inspect the diff. Recreate the isolated environment from the recorded dependency specification and repeat the required tests and runs. Preserve evidence of success and failure separately.

| Project fixture | Total | Accepted | Rejected | Rejection fraction |
|---|---:|---:|---:|---:|
| mixed.csv | 5 | 4 | 1 | 0.2 |
| comparison.csv | 4 | 2 | 2 | 0.5 |
| empty.csv | 0 | 0 | 0 | undefined |
| all-valid.csv | 2 | 2 | 0 | 0.0 |
| all-invalid.csv | 2 | 0 | 2 | 1.0 |
| multi-issue.csv | 4 | 1 | 3 | 0.75 |
| malformed.csv | — | — | — | file-level failure |

These are expected fixture results, not observed learner results. The detailed specification owns the exact input schema, reason codes, additional metrics, seven fixtures and 22 required test scenarios (scenario identifiers, not necessarily 22 test methods). It also owns the eight milestones M0–M7 and nine project acceptance gates G01–G09. Use its independent known answers rather than deriving expectations from the implementation. The project's proposed mastery review threshold is 85/100 **and all nine critical gates passed with observed evidence**, subject to actual stage policy.

### 7.1 Evidence and deliverables

Retain the reviewed source modules, tests, seven fixture files, clean parameterized notebook, reviewed dependency spec and resolved versions, environment and input hashes, verified JSON metrics, report PNG and comparison artifact/evidence. Include executed notebooks, run statuses, manifests, regression/failure records, native strip/verify results, sanitized Git diff and a learner-owned operational README. Keep them in the project workspace and reference actual paths. The curriculum project index is not the operational README or proof of implementation. Follow the brief's precise artifact and manifest contract.

## 8. Safety, privacy and resource management

- Use only synthetic, authorized inputs and a trusted private workspace. Review notebooks as executable code before opening/running unknown material. Do not execute unreviewed cells, shell commands, packages or extensions; never paste credentials into notebook cells.
- Saved outputs, metadata, source, attachments, HTML and Git history may contain sensitive information. Output stripping is not a complete sanitization mechanism. Preserve reviewed evidence privately; inspect all content before any intentional sharing. Avoid embedding private data in interactive HTML.
- Apply the project brief's input and output path policy, reject malformed structures and unsafe or unexpected paths, use new run directories, avoid clobbering files and never publish partial/failure results as successful. Local lab restrictions are not a general-purpose sandbox.
- For the project, enforce at most 65,536 input bytes, 1,000 candidates, 10 executable notebook cells, a 10×8-inch figure at nominal 150 dpi, one main and at most one comparison figure, and optional HTML no larger than 10 MiB. Initial startup and per-cell budgets are 60 seconds; supervise a separate 10-minute whole-run cap and stop unresponsive work. These are project-specific teaching limits; do not override narrower lesson limits. Record justified adjustments and optional-artifact limitations as specified by the brief.
- Close figures, release file handles, shut down kernels, and remove only verified temporary resources you own. Use context managers and bounded work. Do not modify global/system Python or unrelated kernelspecs or disable security policy. Preserve failure diagnostics; retry only after understanding the failure.
- Verify AI-assisted code, tests and dependency changes; do not weaken tests, bypass errors, silently change denominators or fabricate results. Do not mistake matching notebook and CLI outputs for independent correctness.

## 9. Assessment, completion and progress checkpoint

Read the [practice questions](practice-questions.md) when available and answer independently before checking cues. Then apply the [module completion gate](completion-gate.md) and approved stage standards. This README summarizes the roadmap's requirements; it does not replace the completion gate or declare an unapproved module threshold. Actual stage policy takes precedence over local recommendations.

| Evidence required by the roadmap | What to inspect |
|---|---|
| All eight lessons | Independent example, explanation of mechanism, observed negative test, and applicable exercises; actual code and output, not only reading. |
| Correct quality metrics | 4 accepted and 1 rejected → total 5 and fraction 0.2; undefined empty rate; chart values match tested aggregates. |
| Fresh execution | Clean kernel with explicit versions and hashes, two different parameter sets with correct outputs, no hidden state; native execution and recreation gates fulfilled. |
| Source hygiene and safety | Reviewed source, native strip/verify and diff, no leaked secret or real data, no uncontrolled resource use. |
| Project verification | All nine project gates, independent known-answer tests and deliberate defect detection, observed results and evidence, independent defense. |
| Mastery review | Explain decisions without AI, modify code independently, rerun relevant tests, remediate failed cases; apply approved evidence, test and code review templates. |

No blocked critical check can be averaged away. A native-tool installation blocker, incorrect result or failed environment recreation is not a pass even if a diagnostic notebook runs. A self-review is not independent peer approval. Separate technical document design/review status from learner mastery and from formal curriculum freeze.

### 9.1 Learner progress log (initial template)

Use only `not started`, `in progress`, `blocked` or `passed with observed evidence` for these checkpoints. Record actual evidence locations and dates; a failed attempt remains in the failure log and is remediated before passing. Nothing is marked passed initially.

| Checkpoint | Initial status | Evidence / next remediation |
|---|---|---|
| Prerequisite diagnostic | not started | — |
| 01-matplotlib-figure-and-axes-model.md | not started | — |
| 02-choosing-the-right-chart.md | not started | — |
| 03-seaborn-and-plotly.md | not started | — |
| 06-figures-for-reports-and-dashboards.md | not started | — |
| 04-jupyter-notebook-workflows.md | not started | — |
| 05-reproducible-notebooks-with-papermill-and-nbstripout.md | not started | — |
| 07-notebook-kernel-environments-and-reproducible-execution.md | not started | — |
| 08-moving-reusable-notebook-logic-into-tested-modules.md | not started | — |
| Integrated project G01–G09 | not started | — |
| Practice questions / independent coding | not started | — |
| Module completion gate | not started | — |
| Review of unresolved blockers | not started | — |

For each actual attempt, record the task identifier, input or source revision, interpreter and relevant dependency versions, execution command/method, expected and observed result, status, artifact/hash or failure diagnostic, and next action. Keep private paths and sensitive details out of shared records. On failure, isolate the condition, identify the prerequisite, fix it, rerun the failing and related regression cases, then explain the repair independently. Do not assign a score or claim mastery until observed evidence is available. At the end, check that all canonical lesson links resolve, that project evidence is recorded, and that all required supporting documents are available and reviewed.

## 10. Downstream integration and ownership boundaries

| Later learning/application | Reuse from Module 25 |
|---|---|
| Stage project `03-data-quality-and-transformation-pipeline/` | Validated quality metrics, reconciled counts and charts, explicit failure and provenance. |
| Stage project `10-production-python-application/` | Separate reusable logic, tests, CLI and orchestration; document the operating environment. |
| Data engineering with NumPy/pandas | Verified aggregations, explicit missing-data policy and reproducible analytical reporting. |
| ML mathematics and experiment workflows | Plot distributions, evaluation curves and experiment results with units, population, seeds and documented tolerances. |
| ML/AI evaluation and portfolio reporting | Reusable metric code, parameterized experiments, traceable figures and independently checked evidence. |

These are reuse opportunities, not additional project assignments or verified production deployments. Packaging and advanced test design remain owned by the corresponding environment/software engineering modules; deeper numerical computing, production monitoring, frontend engineering and ML model training remain outside the present scope. Review the actual downstream requirements when those materials are assigned. Your next action is to complete the diagnostic in §3 and begin 25.01, or resume the first incomplete checkpoint with actual evidence.
