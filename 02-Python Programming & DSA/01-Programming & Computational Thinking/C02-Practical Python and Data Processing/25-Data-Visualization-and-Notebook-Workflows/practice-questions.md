# Module 25 — Practice Questions: Data Visualization and Notebook Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**File:** `practice-questions.md` · **Category position:** 87/88 · **Module position:** 13/14

## 1. Purpose and how to use this question bank

This bank supplements, rather than replaces, the original eight lessons, their individual assessments, the [integrated project](Projects/01-reproducible-data-quality-notebook.md) and the [completion gate](completion-gate.md). Read the [module README](README.md) for prerequisites and the [project index](Projects/README.md) before project work. The goal is to retrieve, explain, implement, debug and verify independently. Questions progress from foundational (B) to intermediate (I) and advanced within this module (A); they do not require advanced BI, MLOps or frontend development. All questions are newly authored practice, not recovered original question-file text.

### 1.1 Attempt protocol

1. First attempt without notes, answer cues, AI or copied solutions. Give a short teach-back: what, how, why, trade-off, failure mode. For numerical questions show arithmetic and units. For code traces predict before executing. Mark uncertain answers rather than guessing silently.
2. Open the associated lesson only after recording the attempt. For code-reading traces, use a private disposable workspace; intentionally erroneous snippets are diagnostic, not production code. Run the exact trace, compare with prediction, explain discrepancy. For notebook traces create distinct cells, not one script, unless explicitly directed.
3. For each modification task P01–P08 produce an executable independent solution, normal/boundary/invalid/failure tests and observed results. Review traceback, isolate the cause, vary an input, and demonstrate a negative test that catches a meaningful defect. Restore and rerun. The provided contracts and hints are not full solutions.
4. Consult §11 answer cues only after your attempt. Cues are concise retrieval feedback, not complete independent implementations. Explain corrected answers without looking again. Return after one day and one week, using a changed fixture or reversed question where possible. Record dates, evidence and remediation.
5. Use the original lesson thresholds in §12 and all actual practical criteria from the owner lesson and completion gate. No new module-wide percentage or alternative pass criterion is introduced. A blocked native tool or environment check remains blocked, even if conceptual answers and diagnostic simulations are correct.

### 1.2 Common laboratory contract for every P-task

Use the stage's Python 3.13 baseline and an isolated, verified environment with compatible pinned package versions from the relevant lesson. Record `sys.executable`, `sys.prefix`, package versions and actual imports when applicable. Install only reviewed packages into an authorized environment using its interpreter; check package/CLI help. The native Papermill/nbstripout tasks require those actual tools. File 07's environment competency is needed before completing File 05's native work. Use Matplotlib Agg for noninteractive scripts, not as a claim of browser validation. Use `unittest` or the approved stage testing setup. For notebook tests use clean kernels, with optional nbclient diagnostic automation as introduced in File 04.

Create temporary scripts, fixtures and notebooks only in your private learner workspace, never by modifying the canonical curriculum tree. For each task the task-specific input and output contract below is authoritative; do not confuse the earlier recorded-attempt fixtures with the raw candidate validation contract of the project. Use small synthetic data only, at most 1,000 records and 1 MiB input per practice fixture; at most four figure panels, 200 DPI, finite dimensions no larger than 10 × 8 inches. Keep memory bounded, use context managers for file I/O, validate before use, avoid overwrites and uncontrolled retries. Do not run unknown notebooks, embed real/private data in HTML, copy tokens or secrets into code/output, change global Git filters or delete unrelated resources. Track timeouts for launched kernels and close only owned figures/kernels. Report invalid input explicitly; never turn failure into an empty successful report. Diagnostic artifacts are not acceptance evidence for native tools.

Each independent modification task has the following shared deliverables: small implementation, test source, observed test output including an intentionally failing case and restored pass, command/entry point, version/environment record, input bytes or hash, relevant chart or notebook inspection, short explanation and limitations. Where a failure creates partial artifacts, label the run failed and preserve only sanitized evidence. Complexity: explain time/space relative to input and figure size; a single scan is normally sufficient for small count/sum tasks, grouping may require additional storage; do not claim constant space for retained observations. For plots inspect actual data values and visual readability; screenshots alone are insufficient. For code review preserve the original and test a disposable mutation. Acceptance: all specified checks must pass with observed evidence, including safety and lifecycle requirements; record unresolved dependencies as blocked. Apply the shared exercise and evidence templates when available under stage policy.

**Notation:** percentages in narrative are multiplied by 100; fraction values in JSON remain 0–1 or null. `None` means undefined in Python; JSON uses `null`. A measured zero is not missing. Unless stated otherwise compare integers exactly, floats using a justified tolerance and source data pairs preserving multiplicity. Trace snippets are intentionally small, not independent solutions.

## 2. L01 — Matplotlib Figure and Axes model

**Owner:** [Matplotlib Figure and Axes model](SC01-Visualization-Fundamentals-and-Chart-Libraries/01-matplotlib-figure-and-axes-model.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L01-Q01 [B]** — Distinguish Figure, Axes, Axis and Artist. Where do a title, a line and a tick belong?

**L01-Q02 [B]** — Why prefer explicit `fig, ax = plt.subplots()` in a batch report over repeated implicit pyplot calls?

**L01-Q03 [B]** — A 6 × 4 inch Figure is saved at 150 DPI without cropping. Predict the raster dimensions. What changes with SVG?

**L01-Q04 [I]** — In `ax.text(0.5, 0.5, "note", transform=ax.transAxes)`, explain why the note stays in the same relative region after changing data limits.

**L01-Q05 [I]** — Two panels represent different units. Explain which labels and shared-axis choices would preserve meaning.

**L01-Q06 [I]** — In a loop, figures are created and saved but never closed. Explain resource ownership, a negative test and why closing every figure globally can be wrong.

**L01-Q07 [A]** — A headless job uses a GUI backend and fails to display. What should be configured before pyplot import, and what does successful PNG decoding actually prove?

### Trace T01 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

fig, axes = plt.subplots(1, 2, figsize=(6, 4))
axes[0].bar(["A", "B"], [3, 1])
axes[0].set_ylabel("Attempts")
axes[1].plot([1, 2, 3], [2, 4, 3])
axes[0].set_title("Daily trend")  # Review the target Axes.
plt.close(fig)
```

### P01 — Panel ownership and export (independent; intermediate to advanced within scope)

**Purpose and problem:** Extend the trace into a function that accepts two service counts and a three-day trend; render each on the correct Axes. Export PNG and SVG to fresh paths without modifying an existing artifact.

**Prerequisites and tools:** Matplotlib Figure and Axes model owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Counts `(3, 1)` and trend `[2, 4, 3]`; use the six-by-four-inch figure at 150 DPI; integer nonnegative counts, three finite nonnegative integers for trend.

**Output contract and representative expected behavior:** Two correctly titled and labeled panels; PNG 900×600 if uncropped; SVG parseable. A second case `(0, 0)` must show zero counts, not missing counts.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Inspect actual bar heights and line y-data before closing; reject negative counts; force export to a nonexistent parent and check that owned figure numbers return to the starting set. Preserve a preexisting figure and file.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Choose target Axes explicitly; validate before creating; set export DPI explicitly and disable tight cropping for the pixel-dimension test; put export/cleanup under an ownership policy. Do not repair by closing unrelated figures. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 3. L02 — Choosing the right chart

**Owner:** [Choosing the right chart](SC01-Visualization-Fundamentals-and-Chart-Libraries/02-choosing-the-right-chart.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L02-Q01 [B]** — Choose a chart for service totals, daily throughput, latency distribution, size–latency association and accepted/rejected composition. Justify each from the question.

**L02-Q02 [B]** — Why does a line connecting unordered service names suggest an unsupported relationship? Why is a zero baseline usually appropriate for bars?

**L02-Q03 [I]** — For `[1, 2, 2, 3, 9, 10]` with bins `[0, 3, 6, 10]`, compute counts using NumPy/Matplotlib histogram conventions.

**L02-Q04 [I]** — Two groups have 1 rejection out of 2 and 2 out of 8. Compute pooled rate and unweighted mean of group rates. Which answers overall rejection fraction?

**L02-Q05 [I]** — Explain how unequal-width histogram bins alter interpretation of frequency versus density. What quantity sums to one in a normalized density histogram?

**L02-Q06 [I]** — What can a box plot reveal about center, spread and points beyond whiskers? Why are those points not automatically invalid records?

**L02-Q07 [A]** — A scatter plot shows a positive association, but rows were independently sorted by x and y. Diagnose the error and explain why even correct pairing cannot prove causation.

### Trace T02 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
values = [1, 2, 2, 3, 9, 10]
bins = [0, 3, 6, 10]
from numpy import histogram
counts, edges = histogram(values, bins=bins)
print(counts.tolist())
```

### P02 — Missing day and pooled comparison (independent; intermediate to advanced within scope)

**Purpose and problem:** Build a report for day 1 (1 rejected of 2), day 2 (2 of 8), day 3 (no observations) and day 4 (0 of 1). Compare daily rates and pooled rate; produce a line with an explicit gap and count bars with denominator annotations.

**Prerequisites and tools:** Choosing the right chart owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Daily `(rejected,total)` pairs `[(1,2),(2,8),(0,0),(0,1)]`; require integers, 0 ≤ rejected ≤ total; no observations on day 3.

**Output contract and representative expected behavior:** Daily percentages `[50,25,None,0]`; pooled 3/11; histogram trace above retained as separate check. Use a missing value for day 3 and explicit zero for day 4. Add visible point markers so the isolated day-4 observation is not lost.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Assert pooled fraction close to 3/11 and gap representation; empty sequence gives undefined rate; invalid pair `(3,2)` rejects; deliberately average daily rates and show a known-answer test fails.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Sum counts before division; convert None to NaN only at the plotting boundary; keep chart labels and denominators aligned. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 4. L03 — Seaborn and Plotly

**Owner:** [Seaborn and Plotly](SC01-Visualization-Fundamentals-and-Chart-Libraries/03-seaborn-and-plotly.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L03-Q01 [B]** — Explain how Seaborn relates to Matplotlib and distinguish axes-level from figure-level functions.

**L03-Q02 [B]** — What are a Plotly figure, trace and layout? Which components hold actual x/y values and axes configuration?

**L03-Q03 [I]** — Group A measurements 10, 20, 30; B measurements 100, 100. Compute group means. What would a count plot communicate instead?

**L03-Q04 [I]** — Compare standard deviation, standard error and bootstrap confidence interval. Why does a tiny sample not justify strong population claims?

**L03-Q05 [I]** — Explain `estimator="mean"`, `errorbar=None` and `errorbar=("ci", 95)` with an explicit `seed` in Seaborn. When should intervals be disabled?

**L03-Q06 [I]** — A scatter plot has identical coordinates twice. How do you verify multiplicity across libraries even if points visually overlap?

**L03-Q07 [A]** — Does hiding a trace through the legend remove its data from an HTML export? What about filtering the input before figure construction?

### Trace T03 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import plotly.express as px

df = pd.DataFrame({"size": [1, 1, 2], "latency": [10, 10, 20]})
fig, ax = plt.subplots()
sns.scatterplot(data=df, x="size", y="latency", ax=ax, color="tab:blue")
interactive = px.scatter(df, x="size", y="latency")
print(len(ax.collections[0].get_offsets()), len(interactive.data[0].x))
plt.close(fig)
```

### P03 — Statistical and interactive equivalence (independent; intermediate to advanced within scope)

**Purpose and problem:** Extend the trace with service group and optional measured latency. Create a static scatter and interactive scatter using identical measured records, plus explicit mean bars from measured values. Export synthetic-only PNG and HTML.

**Prerequisites and tools:** Seaborn and Plotly owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Records A: `(1,10),(1,10),(2,20)`; B: `(3,100),(4,None)`; size KiB, latency ms; no missing size; finite nonnegative measurements.

**Output contract and representative expected behavior:** Four measured pairs including the duplicate; A mean 40/3, B mean 100; B measured count 1 of 2. Use explicit estimator and no errorbar for the descriptive chart; label measured counts.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Compare coordinate multisets (across traces if grouped), means and counts; add missing-only service with no mean; reject NaN/inf supplied as measured values; deliberately deduplicate and detect the lost observation. No HTML from real data.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Build one selected measurement list; do not use a set to compare multiplicity; inspect trace payload and specify colors if defaults fail. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 5. L06 — Figures for reports and dashboards

**Owner:** [Figures for reports and dashboards](SC01-Visualization-Fundamentals-and-Chart-Libraries/06-figures-for-reports-and-dashboards.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L06-Q01 [B]** — What is a visual hierarchy? Distinguish a question-driven title, axis unit and provenance caption.

**L06-Q02 [B]** — When choose PNG, SVG or interactive HTML? Explain why DPI alone cannot fix unreadable labels.

**L06-Q03 [I]** — Two count charts use different y-axis limits. Describe when this hides differences and how to make the comparison honest.

**L06-Q04 [I]** — A dashboard filter selects only A, but the caption and denominator describe A+B. Diagnose the consistency problem.

**L06-Q05 [I]** — Why annotate rates with sample counts and provide a text equivalent in addition to colors?

**L06-Q06 [I]** — What does a file SHA-256 establish? Does it establish correct semantics, source authenticity or a successful report?

**L06-Q07 [A]** — A report exports successfully but chart shows missing days at zero. What independent assertions and visual review would detect this?

### Trace T06 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
# Review this proposed dashboard contract (not a renderer).
full = {"accepted": 6, "rejected": 2}
filtered = {"accepted": 2, "rejected": 0}
caption = "Scope: A only; denominator: 8"
print(filtered["rejected"] / sum(full.values()))
```

### P06 — Two views, one reporting snapshot (independent; intermediate to advanced within scope)

**Purpose and problem:** Modify the trace into an explicit snapshot builder and two rendering functions using Matplotlib and Plotly. Use full, A-only and empty selections, unique output directories, a text equivalent and a small integrity manifest.

**Prerequisites and tools:** Figures for reports and dashboards owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Full counts 6/2; A counts 2/0; empty counts 0/0. Inputs are pre-aggregated synthetic counts, not raw project rows. Reject impossible counts and unsupported filters.

**Output contract and representative expected behavior:** Full rate 25%, A rate 0%, empty rate undefined. Static PNG/SVG and interactive HTML, scope/denominator annotations, integer count ticks, source statement and JSON/text summary.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Verify plotted counts in both views, file hashes, readable reduced-size rendering and empty caption. Introduce a false caption or rate and detect it (zero numerator alone cannot expose wrong denominator); refuse existing output directory and preserve caller artifacts.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Have caption and charts consume one report object; use a nonzero-rejection filtered test of your own to expose denominator bugs. No deployment or BI framework. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 6. L04 — Jupyter notebook workflows

**Owner:** [Jupyter notebook workflows](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L04-Q01 [B]** — Differentiate notebook document, frontend, server and kernel. What is saved to ipynb and what is not normally saved?

**L04-Q02 [B]** — What do execution counts tell you? Why are they not proof that source was run in document order from a fresh process?

**L04-Q03 [I]** — Trace the three cells below in A,C,B order versus fresh A,B,C. Predict the result and exception.

**L04-Q04 [I]** — After the successful run, execute `values = [6, 12]` and then B only. What happens? Why?

**L04-Q05 [I]** — A failed assignment occurs after a successful assignment to the same variable. Why can the old value still exist?

**L04-Q06 [I]** — Compare clearing outputs, restarting kernel and restart/run all. Which changes process state?

**L04-Q07 [A]** — What does a clean-kernel pass demonstrate and not demonstrate? How do you handle a malformed input or an untrusted notebook?

### Trace T04 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
# Copy into three distinct code cells in a private notebook.
# Cell A
values = [3, 9, 15]
# Cell B
print(total / len(values))
# Cell C
total = sum(values)
```

### P04 — Order-independent evidence, ordered notebook (independent; intermediate to advanced within scope)

**Purpose and problem:** Create a notebook from the trace, reproduce the failure and stale state, then reorder and modify it to read a local CSV and compute a mean and labeled figure. Keep a separate Markdown interpretation.

**Prerequisites and tools:** Jupyter notebook workflows owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** CSV text `value
3
9
15
`; variant `value
6
12
`; empty header-only file; bounded integer rows, exactly one column named value.

**Output contract and representative expected behavior:** Mean 9 in both nonempty variants but distinct counts 3 and 2; empty mean None. Plot measured values with units explicitly synthetic. Two independent fresh-kernel runs per chosen fixture with recorded counts.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Before repair observe NameError; stale state 13.5 after changed values; after repair change input and check both count and mean. Malformed token or wrong header must fail, not silently preserve previous output. Close figures and kernels you start.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Place setup, input, validation, derivation and reporting in that order. Restart before checking; keep old failed execution evidence separate. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 7. L05 — Papermill and nbstripout

**Owner:** [Papermill and nbstripout](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/05-reproducible-notebooks-with-papermill-and-nbstripout.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L05-Q01 [B]** — What is Papermill responsible for, and what is nbstripout responsible for? What does neither guarantee?

**L05-Q02 [B]** — Explain a `parameters` tag and an `injected-parameters` cell. Why should derivations live after the parameter defaults?

**L05-Q03 [I]** — If the defaults cell sets `batch=2; limit=batch*5`, and Papermill overrides only batch to 4 afterward, what is limit? What should it be if derived from effective input?

**L05-Q04 [I]** — Distinguish source notebook and executed notebook. What metadata and independently verified outputs should be inspected?

**L05-Q05 [I]** — Why is a nonempty executed notebook not evidence of a successful run?

**L05-Q06 [I]** — Explain native `nbstripout --verify` on a dirty disposable copy before and after cleaning. What must remain unchanged?

**L05-Q07 [A]** — A clean working copy still has a credential in source/history, and a Git filter is configured. Explain staged inspection, privacy review and why cleaning is insufficient.

### Trace T05 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
# Diagnostic simulation of parameter ordering, NOT Papermill execution.
batch = 2
limit = batch * 5
batch = 4  # Simulates an injected override after the defaults cell.
print(batch, limit)
```

### P05 — Native parameter and output hygiene check (independent; intermediate to advanced within scope)

**Purpose and problem:** Modify a reviewed notebook so a tagged defaults cell sets batch and input_path only. Derive limit in a later cell, read a small synthetic local fixture, and execute through actual Papermill twice. Clean a disposable executed copy with native nbstripout and inspect staged Git content in a scratch repository.

**Prerequisites and tools:** Papermill and nbstripout owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** batch 2 and 4; allowed paths `small.csv` and `large.csv` containing `value
1
2
` and `value
1
2
3
4
`. Require positive integer batch and authorized files; malformed token case.

**Output contract and representative expected behavior:** Separate executed notebooks; `(batch,limit,count)` equals `(2,10,2)` and `(4,20,4)`. Source remains unchanged; dirty verify nonzero due to output, clean verify zero, required tags/cell source/order unchanged.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Use native CLI or API with actual status; run malformed-input case; show a stale derivation test fails. Record effective parameters, sanitized metrics, hashes and Git staged diff. If package unavailable mark BLOCKED with exact error; simulations are diagnostic only.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Use File 07 environment first; check installed help; keep output directory private, never install global filters, do not publish outputs or secrets. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 8. L07 — Notebook kernel environments and reproducible execution

**Owner:** [Notebook kernel environments and reproducible execution](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L07-Q01 [B]** — Distinguish the server interpreter, shell interpreter and selected kernel interpreter. Which identity matters for notebook imports?

**L07-Q02 [B]** — What does a kernelspec contain, and why is its display name insufficient proof of identity?

**L07-Q03 [I]** — What is wrong with using only `pip --version` from the terminal when notebook import fails? What command pattern targets a known interpreter?

**L07-Q04 [I]** — A venv interpreter is a symlink to base Python. Why can resolving the executable alone be misleading?

**L07-Q05 [I]** — Why record package versions and actual import origins? Why does `pip freeze` not guarantee portable recreation?

**L07-Q06 [I]** — Two independent runs use the same seed but one makes an extra random draw. Explain why later draws need not match; why record input hashes and numerical tolerances?

**L07-Q07 [A]** — A fresh kernel in the old environment passes but package installation into a new venv fails. What evidence may be claimed, and what remains blocked?

### Trace T07 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
import random
rng1 = random.Random(42)
rng2 = random.Random(42)
a = [rng1.random() for _ in range(3)]
b = [rng2.random() for _ in range(3)]
print(a == b, rng1.random() == b[0])
```

### P07 — Interpreter and input identity audit (independent; intermediate to advanced within scope)

**Purpose and problem:** Extend the trace into a notebook that records actual sys.executable, sys.prefix, package version and imported file location, cwd, input SHA-256 and seeded values. Register a dedicated kernel, execute twice, then attempt recreation from reviewed pinned dependencies.

**Prerequisites and tools:** Notebook kernel environments and reproducible execution owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Private project root with UTF-8 `value
1
2
`; choose a unique kernelspec and documented Python 3.13 environment. Pin actual compatible installed packages, record OS and architecture.

**Output contract and representative expected behavior:** Two executions agree on input digest, count 2, mean 1.5 and seeded sequence in the tested environment; new isolated environment must independently pass import-origin and dependency checks.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Detect changed bytes, wrong prefix or outside package origin; reproduce install failure if unavailable without borrowing dependencies as a pass. Verify paths without changing global configuration; record `pip check` and failure statuses.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Use explicit working directory and actual process observations; compare float results using declared tolerances; dispose only your own temporary environments/specs. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 9. L08 — Moving reusable notebook logic into tested modules

**Owner:** [Moving reusable notebook logic into tested modules](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/08-moving-reusable-notebook-logic-into-tested-modules.md) · **Prerequisite:** owner lesson and its listed upstream skills. Work through B, then I, then A before attempting the practical modification.

**L08-Q01 [B]** — Where should business rules live and why? Identify the responsibilities of domain module, I/O, visualization, CLI and notebook.

**L08-Q02 [B]** — Why avoid reading a file or exporting plots at import time? What is the purpose of a main guard in a CLI?

**L08-Q03 [I]** — What is an explicit function contract? Distinguish missing data, invalid input and a valid empty summary.

**L08-Q04 [I]** — Two consumers call one function returning the same wrong rate. Why is parity not enough?

**L08-Q05 [I]** — Explain characterization tests before moving code. How is a new service filter different from refactoring?

**L08-Q06 [I]** — Which tests verify pure aggregation versus file failure versus chart correctness? Why avoid mocking the central function in a correctness test?

**L08-Q07 [A]** — A notebook imports a module, then the file is edited. Why might the running kernel still use old definitions? How do you prove a clean execution?

### Trace T08 — predict, execute, explain

**Guided code-reading activity.** Predict the printed values, plot state or diagnostic before executing. Identify any intentionally incorrect behavior. Explain how you would independently verify it; do not treat a successful execution as correctness.

```python
# Defective shared logic: inspect, do not reuse unchanged.
def fraction(accepted, rejected):
    return rejected / accepted if accepted else None

print(fraction(4, 1))
print(fraction(0, 2))
```

### P08 — Refactor a shared metric and detect shared defects (independent; intermediate to advanced within scope)

**Purpose and problem:** Extract the defective trace into a corrected reusable function with validation. Make a CLI and notebook use the same function, with separate I/O and plotting. Add independent unit tests before introducing a deliberate defect in a scratch copy.

**Prerequisites and tools:** Moving reusable notebook logic into tested modules owner lesson, Python functions, basic testing and common laboratory contract (§1.2); use the relevant library/API from the trace and owner lesson.

**Input contract:** Nonnegative integer accepted/rejected counts; no bool; synthetic cases `(4,1),(0,2),(2,0),(0,0)`. Input is already aggregated, not project raw rows.

**Output contract and representative expected behavior:** Fractions 0.2, 1.0, 0.0, None respectively; matching JSON and chart values from notebook and CLI. No output or data access on import.

**Functional requirements and decomposition:** First record a trace prediction and an independent expected result. Implement a small function or cell sequence with explicit configuration, isolate computation from output, then add verification. Use the output contract as the observable requirements, not hardcoded fixture answers. For a second run change one meaningful value, calculate its expected result independently, and explain the difference.

**Normal, boundary, invalid and failure checks:** Run unittest normal and optimized host Python; test invalid negative/noninteger counts, import safety, fresh-kernel CLI parity and actual known answers. Mutate denominator and show at least one test fails; restore and rerun.

**Graduated hints (read only after attempting):** First identify the state or data invariant. Next: Start with tests; avoid recomputation in adapters; separate result validation from parity; no sys.path hacks or hidden globals. Finally, inspect the owner lesson’s relevant API and negative-test example without copying its implementation.

**Debugging, resources and safety:** Follow §1.2; capture the exact first failing assertion or exception, check the input contract and actual runtime, and verify cleanup even on failure. Explain the dominant computation and storage cost for your implementation.

**Evidence and acceptance:** Supply all §1.2 deliverables, the original trace prediction, observed positive and negative cases and a brief independent defense. Accept only if the task-specific output and test contracts hold; document blocked checks separately.

## 10. Integrated engineering cases — independent assessment

These case studies connect the lesson competencies and project, without replacing T01–T22 or G01–G09 in the project. For each case first answer independently, then show a runnable small demonstration or an evidence-backed design review as directed. Do not build unrelated production systems. If using your learner project, work on a disposable revision and restore it after the failure experiment. Common practical contract (§1.2) applies to all executable work.

### C01 [I] — Candidate validation versus recorded attempts (L02, L08, G01)

Use the project's `mixed.csv`, `comparison.csv` and `multi-issue.csv` from §7 of the [project brief](Projects/01-reproducible-data-quality-notebook.md). Trace each candidate, list ordered reasons, then derive total/accepted/rejected, raw missing-latency count, accepted missing-latency count, measured count, mean and median. Explain why accepted-only latency excludes rejected rows and why a reason count can exceed rejected count. Compare the two equal means against differing rejection rates. Design a test for the first-observation duplicate policy on `all-invalid.csv`. **Evidence:** independent hand table and test design before consulting the project's oracles; execute against your own module when available. Add a boundary case measured zero and an invalid duplicate. Do not change the published contract. A malformed header/row is a file failure, not one more rejected candidate.

### C02 [A] — Audit a misleading technical report (L01–L03, L06, G03)

A synthetic report compares batches with 4 accepted/1 rejected and 2 accepted/2 rejected. Its chart uses truncated count bars, averages batch rates equally and labels the result as the total rejection rate; the HTML also contains raw rows hidden via a legend. Identify every issue and prioritize corrections. Compute the correct pooled rate; redesign the visual and a text equivalent. **Evidence:** implement a small replacement on the synthetic counts, consistent scales, correct labels and measured data scope; verify plotted values and explicit denominators; reject malformed counts; empty case remains undefined. Deliberately mismatch a caption and show how the test flags it. Output to a new private directory and close resources. This is not permission to export private data.

### C03 [A] — Forensic notebook review (L04, L05, L07, G04–G07)

An executed notebook shows a correct-looking chart, execution counts 8, 2, 9 and a `parameters` cell containing both the path and a derived filename. The run is reported as successful solely because a file exists. The terminal and kernel report different Python locations. Design an ordered investigation: source review, actual interpreter and import origins, effective parameters, observed status, fresh-kernel execution, independent known-answer test and clean source comparison. Identify which observations are suspicious but not proof. **Evidence:** run a disposable three-cell hidden-state reproduction and compare the repaired version; record the expected NameError and actual repair. For native automation use the P05 workflow, not a simulation. Record exact package or environment blocker if needed. No arbitrary notebook execution.

### C04 [A] — Shared dependency regression (L08, G02, G08)

The notebook and CLI use the same shared module and both show 25% for a dataset with four accepted and one rejected. A reviewer says parity proves correctness. Explain the independent expected value, distinguish fraction from percentage, and design a test that fails even when the two entry points agree. **Evidence:** use P08 or a disposable project copy, test the wrong denominator, restore, rerun normal and boundary cases including all-rejected and empty; compare actual chart count and JSON rate. Do not modify tests to accommodate the defect. Record the original failure, restored test run and source revision.

### C05 [A] — Reproduction versus artifact integrity (L06, L07, G07, G09)

Two analysts use the same source notebook hash but different input hashes and different installed NumPy versions. Their exported PNG hashes differ although count metrics match. Construct an evidence matrix of what agrees, what differs, and what cannot be inferred. Specify which metrics must match exactly, which floats may use a declared tolerance, and how to evaluate visual legibility. Explain why seeds, hashes and a pip freeze file are not a universal reproduction guarantee. **Evidence:** propose a minimal controlled rerun with pinned compatible dependencies, known inputs, interpreter/prefix check, status and artifact inspection. If implementing it, use P07's input and safety contract and explicitly record recreation failures. No claim of a fresh environment from a fresh kernel alone.

### C06 [A] — Release decision and independent defense (all lessons, G01–G09, A01–A02)

A learner scores 90/100 on the project rubric, passes the module and CLI tests, and exports a readable PNG. Papermill is unavailable, nbstripout verification is not run, the fresh dependency environment cannot be recreated, and the learner has not completed the independent defense. Determine the completion status under the [completion gate](completion-gate.md). Identify the missing evidence, describe remediation and propose a reassessment that exercises the actual tools, not merely an nbclient approximation. Explain the difference between curriculum design, project implementation, learner acceptance and formal freeze. **Evidence:** produce an explicit status matrix for G01–G09, marking unobserved items not started/in progress/blocked as appropriate, and rehearse the seven independent defense tasks in the project brief. Do not treat a high score, a self-review or an AI assertion as independent acceptance.

## 11. Retrieval answer cues — open after your first attempt

These cues are brief checks of conceptual understanding, not complete solutions to P-tasks or integrated cases. Explain the mechanism and correct your own answer before repeating. For traces, preserve your initial prediction and actual observed output. The independent tasks' output contracts are oracles, not code to hardcode.

### L01 — Matplotlib Figure and Axes model

- **L01-Q01:** Canvas, plotting region, scale/ticks, drawable object; title/line associated with Axes, ticks with Axis.
- **L01-Q02:** Explicit ownership and target; current-axes state can change.
- **L01-Q03:** 900 × 600 pixels; SVG can preserve vector paths, raster elements remain raster.
- **L01-Q04:** Axes-relative coordinates, not data coordinates.
- **L01-Q05:** Label each measure and unit; share only compatible scales.
- **L01-Q06:** Track owned figure IDs, release in finally, preserve caller-owned figures.
- **L01-Q07:** Noninteractive backend such as Agg; valid raster, not correct data or accessibility.
- **T01:** No printed output. Left panel title is incorrectly set to Daily trend, right panel lacks it; figure is closed. Inspect artists before closing.

### L02 — Choosing the right chart

- **L02-Q01:** Bar, line, histogram, scatter, meaningful part-to-whole chart; use comparable counts or proportions.
- **L02-Q02:** Order/interpolation implied; length encodes magnitude.
- **L02-Q03:** 3, 1, 2; last bin includes rightmost edge.
- **L02-Q04:** 3/10 = 30%; (50%+25%)/2 = 37.5%; pooled rate.
- **L02-Q05:** Density × bin width gives probability mass; total area 1.
- **L02-Q06:** Median, quartiles, IQR, rule-dependent whiskers; investigate rather than delete.
- **L02-Q07:** Pair identity broken; confounding, selection and other explanations remain.
- **T02:** [3, 1, 2]. Last bin includes 10.

### L03 — Seaborn and Plotly

- **L03-Q01:** Axes-level can receive ax; figure-level owns a grid/figure.
- **L03-Q02:** Traces hold data and marks; layout configures figure.
- **L03-Q03:** 20 and 100; counts 3 and 2.
- **L03-Q04:** Spread, estimator uncertainty, resampling estimate; assumptions and sample limitations.
- **L03-Q05:** Explicit mean; suppress intervals; approximate bootstrap uncertainty; no justified inference or already-aggregated values.
- **L03-Q06:** Compare multiset of coordinates, not distinct sets or visible glyph count.
- **L03-Q07:** No; actual input filtering and payload inspection are needed.
- **T03:** 3 3; repeated coordinates count as two observations.

### L06 — Figures for reports and dashboards

- **L06-Q01:** Communicate main claim first; measure units, source/scope and definitions remain explicit.
- **L06-Q02:** Raster portability, vector scaling, interaction; physical size/layout/font matter.
- **L06-Q03:** Common baseline/scale for comparable quantities, disclose exceptions.
- **L06-Q04:** Filters must apply to the same snapshot; caption and denominator must match.
- **L06-Q05:** Interpretability, non-color access and sample size.
- **L06-Q06:** Byte integrity relative to trusted reference, not correctness/authenticity alone.
- **L06-Q07:** Compare chart traces, denominator and missingness, gap and annotation checks.
- **T06:** 0.0; wrong denominator is masked by zero numerator. Caption is also inconsistent (2, not 8).

### L04 — Jupyter notebook workflows

- **L04-Q01:** Source, outputs, metadata versus live process memory.
- **L04-Q02:** Execution history hints only; outputs and cells can be stale or edited.
- **L04-Q03:** 9.0 in A,C,B; NameError in fresh A,B,C.
- **L04-Q04:** 13.5 because total remains 27; fresh derived total would be 18, mean 9.
- **L04-Q05:** Right-hand evaluation fails before rebinding; old state survives.
- **L04-Q06:** Clear output changes document display; restart resets process; run all tests ordered dependencies.
- **L04-Q07:** Ordered computation in that environment only; inspect code before execution; fail on malformed file, do not convert to empty.
- **T04:** Fresh A,B,C raises NameError in B; A,C,B prints 9.0. After replacing values with [6,12] and running B only, 13.5 is stale.

### L05 — Papermill and nbstripout

- **L05-Q01:** Parameterized execution vs output stripping; neither freezes inputs/dependencies or guarantees correctness/privacy.
- **L05-Q02:** Overrides inserted after tagged cell; derived values can otherwise remain stale.
- **L05-Q03:** 10, intended 20; compute after injection.
- **L05-Q04:** Effective params, execution status/times, errors, metrics and input evidence; do not replace source.
- **L05-Q05:** Failure artifacts can contain partial output; verify actual exit/status and oracle.
- **L05-Q06:** Nonzero if stripping would alter it, zero after clean; preserve cell code/order/required tags.
- **L05-Q07:** Inspect index diff, source/metadata/history; revoke exposed credentials, never rely on stripping alone.
- **T05:** 4 10; this only simulates ordering, not Papermill.

### L07 — Notebook kernel environments and reproducible execution

- **L07-Q01:** Actual kernel interpreter and import paths.
- **L07-Q02:** Launch argv, metadata/display name; verify actual process executable and prefix.
- **L07-Q03:** May target different environment; interpreter -m pip.
- **L07-Q04:** Base target can match multiple venvs; compare prefix and intended invocation, import origins.
- **L07-Q05:** Shadowing/external dependencies; OS, Python, resolver, distributions and availability differ.
- **L07-Q06:** PRNG state advances; bytes and numerical comparison contract independent.
- **L07-Q07:** Fresh-kernel success only; actual recreated environment remains blocked.
- **T07:** True False for the specified Python random sequence; equality depends on draw order and generator state.

### L08 — Moving reusable notebook logic into tested modules

- **L08-Q01:** Reusable tested computation; boundary adapters acquire, render and orchestrate.
- **L08-Q02:** Import should not trigger application side effects; main guard controls entry.
- **L08-Q03:** Inputs/outputs/invariants; None vs invalid error vs legitimate zero counts.
- **L08-Q04:** Shared bug; independent known-answer oracle required.
- **L08-Q05:** Capture prior behavior; filter changes functionality, not merely structure.
- **L08-Q06:** Unit, boundary integration, artist/trace comparison; exercise actual computation.
- **L08-Q07:** Import cache/bound references; restart and rerun with source provenance.
- **T08:** 0.25 and None; correct values 0.2 and 1.0. Incorrect denominator and empty check.

### Integrated case review cues (not implementation solutions)

- **C01:** distinguish raw missingness from accepted-only measures; inspect overlapping reasons and reserve first valid ID even on rejected row. Compare to the project fixture table only after deriving values.
- **C02:** pool the numerator and denominator; 3/9 = 1/3, not (20% + 50%)/2 = 35%. Same population, zero count baseline, aggregate-only HTML, truthful caption.
- **C03:** execution counts alone are not proof; inspect actual state, effective parameters and fresh process. Check status and known answers separately.
- **C04:** 1/5 = 20%; 1/4 = 25% is the shared defect. Independent known answers and restoration required.
- **C05:** same source bytes do not establish same inputs or environment. Different render hashes need investigation; do not infer numerical discrepancy from byte differences alone.
- **C06:** critical native-tool and recreation checks remain blocked; the defense is not assessed. No progression on score alone.

## 12. Assessment, spaced retrieval and remediation

The practice bank is formative. Do not grade its new question count using thresholds meant for the original lesson assessments. Use the established local thresholds and the exact original critical questions and practical requirements from the owner files:

| Lesson | Original retrieval threshold | Added practice | Required next action |
|---|---:|---|---|
| L01 | 10/12 | Q01–Q07, T01, P01 | Check artist data, export and cleanup |
| L02 | 12/14 | Q01–Q07, T02, P02 | Check missingness, pooled rate and chart choice |
| L03 | 13/16 | Q01–Q07, T03, P03 | Verify cross-library data and privacy |
| L06 | 13/16 | Q01–Q07, T06, P06 | Verify scope, formats and accessibility |
| L04 | 14/16 | Q01–Q07, T04, P04 | Observe failure then clean run |
| L05 | 13/16 | Q01–Q07, T05, P05 | Native automation and strip/verify after L07 |
| L07 | 13/16 | Q01–Q07, T07, P07 | Interpreter identity and recreated environment |
| L08 | 13/16 | Q01–Q07, T08, P08 | Reuse, parity and independent regression |

All critical misconceptions and required practical checks must be resolved; see owner files and [completion gate §3](completion-gate.md#3-eight-required-lesson-level-competency-gates). The project retains its proposed 85/100 threshold and all nine acceptance gates (G01–G09); stage policy takes precedence. The practice questions feed A01 in the competency register. A02 requires actual evidence and shared standards, not merely this document. The module roadmap is [here](roadmap-Data-Visualization-and-Notebook-Workflows.md) (scheduled supporting document; use when available).

### 12.1 Delayed retry schedule

| Attempt | What to do | Evidence |
|---|---|---|
| Day 0 (actual first attempt date) | Retrieval, prediction, code modification, tests and first independent defense | Initial answers, run status, actual outputs, errors |
| Day +1 | Without cues, restate every missed concept and redo one trace and changed-input negative test for each relevant lesson | New date, changed input, result and corrected explanation |
| Day +7 | Redo the weak tasks and one integrated case; defend the design without AI; rerun relevant regression cases | Independent outcome, remaining gaps, next action |

For every lesson, repeat its retrieval and code modification at the delayed checkpoints; if a full workflow is blocked, revisit the conceptual and executable diagnostic portion, keep the critical check blocked, and schedule the native rerun after remediation. Do not replace original failed evidence with a later pass. Record actual dates, not predicted outcomes.

### 12.2 Blank practice evidence record (copy for each attempt)

| Field | Learner entry |
|---|---|
| Question/task and linked competency ID | — |
| Attempt date (initial / +1 / +7) | — |
| First independent answer / predicted output | — |
| Known answer and reason (after attempt) | — |
| Input contract, fixture revision and digest | — |
| Environment/interpreter, versions and actual command | — |
| Observed output, status, error or failing test | — |
| Correction and restored regression result | — |
| Artifact reference and sanitization/cleanup evidence | — |
| Explanation without AI; AI assistance disclosed separately | — |
| Status and next action | not started |

Use `not started`, `in progress`, `blocked`, or `passed with observed evidence` for gates; record individual test failures explicitly. For a missed concept, return to the owner lesson; for a wrong calculation, derive an independent hand oracle; for a state defect, reproduce in a fresh kernel; for an environment issue, inspect actual interpreter and package origins; for a rendering issue, inspect both data and figure. Never mark a blocked dependency passed. Complete the project, consult the completion gate, and preserve the final assessment and independent defense records. No learner results are pre-filled.
