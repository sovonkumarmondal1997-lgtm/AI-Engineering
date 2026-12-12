# 04 — Jupyter Notebook Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/`  
**File position:** 79/88 category; 05/14 module  
**Teaching baseline:** CPython 3.13; Notebook 7.5.3, IPython 9.14.0, ipykernel 7.2.0, Matplotlib 3.10.8. These are selected versions, not a claim of latest releases.  
**Suggested study time:** 4–5 hours, including independent work; extend until the mastery gate is satisfied.

## 1. Purpose, prerequisites and learning outcomes

A Python script is typically executed from beginning to end in a new process. A Jupyter notebook lets you execute small pieces of code independently and see their results near explanations and charts. This makes investigation convenient but creates a new correctness problem: the visible document does not necessarily describe the computation that produced the visible outputs.

This lesson moves from the static and interactive figures in Files 01–03 and 06 to a workflow that connects a local dataset, calculations, visualization and a readable explanation. The goal is not simply to operate the notebook editor: it is to establish a defensible relationship between the document, its running Python process, its input and its outputs.

Prerequisites:

| Earlier curriculum | Required ability |
|---|---|
| Computer Fundamentals | Processes, files, working directory, terminal, memory at a conceptual level |
| C01 Modules 02–05 | Variables, lists, dictionaries, loops, functions and basic aggregation |
| Module 06 | Explicit validation, useful exceptions and cleanup |
| Module 07 | CSV, UTF-8, pathlib, safe local file access |
| Module 08 bridge | Imports, virtual environments, installing dependencies |
| Module 09 bridge | Known-answer testing and debugging |
| Module 14 | Arithmetic, mean, missing-value policy |
| Module 25 Files 01–03, 06 | Figure/Axes model, chart selection, and data-to-figure integrity |

### Entry diagnostic (without AI)

1. What does `x = 4` change in a Python process? What happens to that name when the process exits?
2. Given `[100, 200, 300]`, compute the mean and explain the denominator.
3. Can a relative path resolve to different files when the working directory changes?
4. Explain why `plt.close(fig)` is useful after saving a plot.
5. How would you distinguish an import failure from a wrong calculated result?

If you cannot answer, revise the corresponding prerequisite before starting. No prior knowledge of Jupyter, pandas or JavaScript is assumed. Use Python lists and dictionaries in the main lab; dataframe workflows are not required.

### Outcomes

By the end, you can distinguish notebook files, the frontend, server, kernel, cell source and saved outputs; predict state after arbitrary cell execution; reproduce a hidden-state failure; organize an analysis as a dependency-ordered document; load a bounded CSV fixture; validate and calculate counts, rates and means; show a labelled chart; rerun in a fresh kernel and compare exact metrics; diagnose failures; and explain the limits of a reproducible notebook. The later Files 05, 07 and 08 own parameter automation, kernel environment reconstruction and durable module extraction respectively.

## 2. Jupyter from first principles

### 2.1 Terminology

| Term | Meaning |
|---|---|
| Notebook document | A saved `.ipynb` file containing ordered cells, source, metadata and optionally outputs |
| Frontend | User interface (e.g. Notebook 7 or JupyterLab) used to edit cells and request execution |
| Server | Process serving the interface, managing documents and coordinating kernel sessions |
| Kernel | Process or computational engine executing submitted code; here, IPython running Python |
| Namespace | Mapping of names such as `rows` to Python objects in the kernel |
| State | Current namespace, mutable objects, imported modules, configuration, current directory and other runtime conditions |
| Cell | Unit of document content, such as code or Markdown |
| Execution count | History indicator assigned to executed code requests, not the cell's physical position |
| Output | Captured text, result, rich display data or error associated with a code cell |
| Metadata | Structured information about document, cells, kernel preference or tooling |
| Reproducibility | Ability to regenerate specified results using documented inputs, execution and environment, within stated tolerances |

A notebook file is not the running Python process. Saving the file does not normally serialize all Python objects from memory into it. Conversely, an existing notebook can contain a saved chart even if there is no running kernel. The chart is historical evidence, not proof that the current code can reproduce it.

### 2.2 Architecture and execution flow

```text
Browser / notebook frontend
    | edit/save .ipynb                 | execute cell request
    v                                  v
Jupyter server / session manager ---- Python kernel (IPython)
    |                                  | names, imports, objects, open resources
    v                                  | executes code, sends results/status
Local notebook storage <--- save ------ frontend receives output
```

For a local installation, all components may be on your computer; a managed notebook service may place the kernel and data elsewhere. The browser is not itself the Python interpreter. Python file reads refer to the kernel's filesystem, not necessarily the device displaying the page.

A typical execution request supplies cell source to the kernel. The kernel interprets it in its current namespace, sends output messages and completion/error status, and the interface associates those messages with the requesting cell. Jupyter's messaging protocol has separate channels for requests/replies, asynchronous output/status, input and heartbeat/control traffic; detailed messaging and distributed execution are outside this lesson. Markdown rendering is ordinarily a frontend operation; it does not execute ordinary Python code placed in a fenced Markdown example.

### 2.3 Notebook versus script

| Dimension | Notebook | Script |
|---|---|---|
| Main use | Exploration, narrative, visual inspection | Repeatable jobs, CLI, stable automation |
| Execution | User-selected cells, shared state | Usually top-to-bottom entry point in a new process |
| Outputs | May be saved with source | Usually stdout, files, return status |
| Review | Source plus rich outputs and metadata | Primarily text source |
| Failure mode | Hidden state or stale output | Wrong inputs, logic, environment or side effects |

Neither format guarantees correctness. Scripts can have nondeterminism or stale files; notebooks can be designed for clean execution. Choose the format by the task, and keep durable business rules testable independently (File 08).

## 3. Environment setup and safe first session

Create a new private, empty directory, e.g. `notebook-lab-2504`, outside the canonical curriculum directory. Run commands from that directory in a terminal (not in a Python cell). Use a supported Python 3.13 patch version with compatible wheels.

```bash
python --version
python -m venv .venv
```

On Windows PowerShell, use the environment interpreter explicitly:

```powershell
.\.venv\Scripts\python.exe -m pip install notebook==7.5.3 ipykernel==7.2.0 matplotlib==3.10.8
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m notebook
```

On Linux/macOS:

```bash
.venv/bin/python -m pip install notebook==7.5.3 ipykernel==7.2.0 matplotlib==3.10.8
.venv/bin/python -m pip check
.venv/bin/python -m notebook
```

Installation requires access to an approved package index; the lab itself needs no external services. The pins specify direct teaching dependencies, not a full transitive lock. If an install fails, inspect the actual Python version, OS, package requirements and pip error; do not mix system packages into the environment or disable certificate checks. File 07 will teach environment recreation. Do not run the server as an administrator, disable authentication, expose it publicly, or share its token-bearing URL. Open the local URL in your browser if it does not open automatically. Select the Python kernel in the interface and verify its interpreter in a cell before continuing.

Create a Python notebook named `state-demo.ipynb`. Use the toolbar or `Shift+Enter` to execute the selected cell and advance. `Ctrl+Enter` generally runs without advancing; shortcut availability depends on frontend and keymap. Use the cell type menu to change between Code and Markdown. In Notebook 7 the command palette or Kernel/Run menus provide restart and run-all actions; labels vary with frontend. Save changes explicitly. If you close a browser tab, the kernel may remain active; shut it down using the running sessions interface, then stop your own server from its terminal when finished. Do not terminate another user's process.

## 4. Notebook document structure and output semantics

A notebook is JSON under the hood. This is an illustrative minimal shape (one code cell; not a file you must edit by hand):

```json
{
  "cells": [
    {"cell_type": "code", "id": "intro", "metadata": {},
     "source": ["2 + 3"], "execution_count": null, "outputs": []}
  ],
  "metadata": {}, "nbformat": 4, "nbformat_minor": 5
}
```

`source` can be stored as a string or a list of strings in serialized notebook fields. An unexecuted code cell has a null execution count; outputs can be empty. Cell IDs in modern format identify cells, not execution order. A kernel specification in metadata is a preference/configuration record, not proof that a particular interpreter actually ran the cell. The document format can also hold raw cells for conversion tools; these are not part of the core lab.

### 4.1 Code, Markdown and rich output

Make one Markdown cell with a heading, a sentence describing a dataset and a small table. Run the Markdown cell to render it. Then create a code cell:

<!-- demo: output -->
```python
from IPython.display import display
print("stream output")
display({"kind": "explicit display"})
2 + 3
```

Expected: text `stream output`, a displayed dictionary, and result `5`. The final expression is normally displayed by IPython's interactive display hook. Assignment alone does not produce that result. `print` writes text to a stream; `display` sends a rich representation; the final expression may produce an `execute_result` with an execution count. A traceback is also an output. A plot can be represented by an image MIME type such as `image/png`. A MIME bundle allows multiple representations of a result; the frontend decides what to display. Do not use a rich representation from untrusted objects without considering their code and data exposure.

A semicolon at the end of an IPython expression can suppress its automatic display; it does not reverse execution or erase state. Avoid printing large raw datasets: outputs can enlarge the notebook and leak data. Inspect a few safe rows, summaries and schema instead.

### 4.2 IPython-specific syntax

`%matplotlib inline` configures notebook-oriented Matplotlib display. It is an IPython magic, not ordinary Python grammar, and does not replace `import matplotlib.pyplot as plt`. `%pip` is an IPython magic that targets the current kernel environment, unlike an arbitrary shell `pip` command. This lesson installs dependencies before execution rather than altering them mid-analysis. Shell escapes such as `!command` invoke external commands; they are not needed here. Never execute shell escapes copied from unknown notebooks. A notebook containing magic syntax may need adaptation when moved into a `.py` script.

## 5. Execution order, retained state and hidden dependencies

A code cell reads and changes the same kernel namespace used by other cells in that session. A cell can run repeatedly; old objects may survive edits, deletions and output clearing. The source order is not an execution scheduler unless you choose an ordered run.

### 5.1 Guided hidden-state experiment

In a separate scratch notebook, create the following three code cells in this exact **document order**. These are deliberately broken as a workflow; do not put them in the clean report notebook.

**Cell H1**
<!-- state: H1 -->
```python
values = [10, 20, 30]
```

**Cell H2**
<!-- state: H2 -->
```python
print(total / len(values))
```

**Cell H3**
<!-- state: H3 -->
```python
total = sum(values)
```

Restart the kernel first. Run H1, H3, H2 manually (not Run All). Expected output: `20.0`. In an otherwise fresh ordinary IPython session, the displayed counts should be H1=1, H3=2, H2=3; extra requests can change counts. The calculation is correct for this data, yet the document's top-to-bottom order is wrong.

| Actual step | Cell | Namespace after execution | Output |
|---|---|---|---|
| 1 | H1 | values = [10, 20, 30] | none |
| 2 | H3 | values, total = 60 | none |
| 3 | H2 | unchanged | 20.0 |

Now restart the kernel and execute all cells from the top. H1 succeeds, H2 raises `NameError` for `total`, H3 may not execute depending on the run-all implementation/error handling. The failure is an unmet data dependency, not a fault in division or a missing library. An old visible result may persist in cells not rerun; judge the fresh execution and the error, not previous outputs.

Repair the source order to H1 → H3 → H2, restart, and run all again. Expected: `20.0` without manual pre-execution. If the list changes to `[10, 20, 60]`, the correct output becomes `30.0` only after the sum is recomputed.

### 5.2 Stale derived state: an output can be wrong without an exception

Continue the repaired scratch notebook by running a new cell:

<!-- state: H4 -->
```python
values.append(60)
print(total / len(values))
```

Expected: `15.0`, a wrong mean for `[10, 20, 30, 60]` because `total` still equals 60. The true total is 120, so the correct mean is 30.0. Rerun H3 then H2 to recover. Repeating H4 again appends another value; it is not idempotent. Idempotence here means repeating a particular operation does not keep changing its intended result. Prefer constructing a fresh list or deriving the metric from its inputs rather than mutating retained state.

A cleaner single cell is:

<!-- demo: derived -->
```python
values = [10, 20, 30, 60]
result = sum(values) / len(values)
print(result)
```

Expected: `30.0` each time. A real workflow must define how empty input is handled rather than dividing by zero. Avoid relying on `In`, `Out`, `_`, cached globals or variables from prior exploratory cells. These are convenient interactively but make hidden dependencies harder to detect.

### 5.3 State transitions and lifecycle

| Action | Kernel state | Notebook document/output |
|---|---|---|
| Edit cell | Usually unchanged until code runs | Source changes, old output can remain |
| Run cell | May create/mutate names and side effects | Output/count may update |
| Clear outputs | Unchanged | Removes selected stored/displayed outputs |
| Save notebook | Unchanged | Writes document, including outputs if retained |
| Interrupt | Attempts to stop computation; partial state may survive | Error or partial output possible |
| Restart kernel | New computational state; normal startup initialization still occurs | Existing outputs may remain until cleared/replaced |
| Shut down kernel | Stops that execution session | Saved notebook still exists |

A restart is not a filesystem rollback: files, database changes and other external effects may survive. An interrupt is not a transaction; a partially mutated list or file can be inconsistent. `del total` or `%reset` may remove some names but does not guarantee a clean process, undo side effects or restore imported-module state. Restart, run in order, verify outputs, and explicitly manage external effects.

## 6. Organizing a notebook as a reproducible analysis

Use a readable narrative with explicit stages:

```text
Question & scope (Markdown)
    -> imports and environment identity
    -> input location and fixture provenance
    -> bounded ingestion and validation
    -> calculation (known measurement contract)
    -> exact result table and checks
    -> visualization (same calculated values)
    -> interpretation, caveats and evidence
```

Keep cells cohesive and small enough to reason about. Each cell should depend only on definitions and inputs established earlier. Avoid duplicating the same calculation in chart code. Explicitly label units and distinguish zero, missing and undefined. State data source and scope before interpretation. Do not bury setup in a later cell or rely on a variable from a deleted scratch cell. Use deterministic fixtures; when randomness is needed record seeds and acknowledge other sources of variation. Use relative paths under a documented working directory; inspect `Path.cwd()` rather than silently changing it globally.

A clean kernel run establishes execution order for the current environment and input. It does not establish that every value is right, that packages can be recreated, or that another OS will produce identical bytes. Use independent known answers, semantic comparisons and recorded tolerances. A notebook is not a production service; use tested modules and scripts for repeated operational jobs.

## 7. Guided practical lab — a reproducible data-quality notebook

### 7.1 Scenario and contract

A fictional processing system records eight attempts, some rejected and one without a measured latency. Reuse the synthetic fixture from the preceding report lesson. This is an educational batch, not live telemetry. Each row represents one attempt; no inference about customer performance or causal relationships is intended. Days 1–5 are a declared observation window; day 3 has no supplied observations, not necessarily zero underlying activity.

Create this local structure in your private lab:

```text
notebook-lab-2504/
    .venv/                 # local environment, not committed
    attempts.csv           # synthetic fixture
    quality.ipynb          # learner-created notebook
    state-demo.ipynb        # separate scratch experiment
```

Create `attempts.csv` in UTF-8 with the exact text below. Do not put real records into this lab. The CSV header is strict, IDs `r1`–`r1000` are unique, day is 1–5, service A or B, outcome accepted or rejected, size is 0–10000 KiB, and latency is 0–10000 ms or blank for missing. Numeric tokens are ASCII digits, no signs or decimal fractions. Limits are intentionally narrow teaching policies (64 KiB, 1000 records), not universal service budgets.

<!-- fixture: attempts.csv -->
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

Hand-calculated oracles:

| Metric | Expected |
|---|---:|
| Attempts | 8 |
| Accepted | 6 |
| Rejected | 2 |
| Rejection rate | 2 / 8 = 0.25 (25%) |
| Measured latencies | 7 |
| Latency sum | 2600 ms |
| Mean measured latency | 2600 / 7 = 371.428571… ms |
| Day 1 rate | 1/2 = 50% |
| Day 2 rate | 0/2 = 0% |
| Day 3 rate | undefined (0 observed attempts) |
| Day 4 rate | 1/2 = 50% |
| Day 5 rate | 0/2 = 0% |

Never replace missing latency with zero; zero is a valid measured value. For an empty denominator, return `None` and display `undefined`. The overall rate divides all rejected attempts by all attempts, not by accepted records or mean of daily percentages.

### 7.2 Build the notebook in order

Create `quality.ipynb`, choose the intended Python kernel and copy each labelled code block into its own code cell. Add Markdown heading cells before the stages (do not paste fenced blocks into the code cell). The first Markdown heading should state the question: **How many attempts were rejected, what is the rejection rate, and what was the mean measured latency in the supplied synthetic batch?** Add the fixture name, units and window. The seven cells below constitute one complete notebook. Cell N1 includes IPython-specific syntax.

**N1 — Imports and execution context**
<!-- notebook: N1 -->
```python
%matplotlib inline
import csv
import hashlib
import io
import json
import math
import re
import sys
from pathlib import Path
from statistics import mean
import matplotlib
import matplotlib.pyplot as plt

print("Python:", sys.version.split()[0])
print("Interpreter:", sys.executable)
print("Working directory:", Path.cwd())
print("Matplotlib:", matplotlib.__version__)
```

The interpreter printed here is the actual kernel Python. Do not assume it matches the server or terminal. The absolute paths are useful private diagnostics; redact them when sharing. A different working directory can explain missing input. Confirm the path in the next cell resolves to the intended fixture. Do not add arbitrary `sys.path` entries to silence an import problem.

**N2 — Input and provenance**
<!-- notebook: N2 -->
```python
INPUT = Path("attempts.csv")
MAX_BYTES = 64 * 1024
MAX_ROWS = 1000
FIELDS = ["id", "day", "service", "outcome", "size_kib", "latency_ms"]
DAYS = tuple(range(1, 6))

with INPUT.open("rb") as handle:
    raw = handle.read(MAX_BYTES + 1)
if len(raw) > MAX_BYTES:
    raise ValueError("fixture exceeds byte budget")
input_sha256 = hashlib.sha256(raw).hexdigest()
print("Source:", INPUT.name, "bytes:", len(raw))
print("SHA-256:", input_sha256)
```

Read only from the fixed local path. The binary read limit bounds input allocation, and `with` closes the file on exit. A hash identifies the exact bytes read; it does not establish authenticity or permission. The next cell decodes those same bytes, avoiding inconsistent hashes caused by reopening a changing source. The input directory is assumed private, with no adversarial concurrent writers; production ingestion has stronger requirements.

**N3 — Parse and validate**
<!-- notebook: N3 -->
```python
def bounded_integer(text, low, high, field):
    if re.fullmatch(r"[0-9]{1,5}", text) is None:
        raise ValueError(f"invalid {field} format")
    value = int(text)
    if not low <= value <= high:
        raise ValueError(f"{field} outside allowed range")
    return value


def parse_attempts(blob):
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


rows = parse_attempts(raw)
print("Validated rows:", len(rows))
```

The CSV parser understands quoted fields; splitting on commas is not equivalent. The strict contract rejects invalid header, duplicates, ragged records, wrong types/values, malformed UTF-8 and oversized input rather than returning partial statistics. `seen` tracks IDs. Errors are allowed to propagate, because silently skipping a row would change the denominator. The function assumes already-loaded bytes; N2 owns bounded filesystem acquisition. Header-only input is valid and yields an empty list; a completely empty file is not valid because it has no header. No untrusted data validation uses `assert`. If N3 fails after an earlier successful interactive run, the failed assignment may leave the previous `rows` binding intact. Later cells could then consume old data if you execute them manually. Treat the whole run as failed, correct the input and restart; never interpret old outputs as the result of the failed run.

**N4 — Calculation (one source of truth)**
<!-- notebook: N4 -->
```python
def summarize(validated):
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


summary = summarize(rows)
daily = []
for day in DAYS:
    selected = [row for row in rows if row["day"] == day]
    daily.append({"day": day, **summarize(selected)})
print(json.dumps(summary, indent=2, allow_nan=False))
```

This pure calculation expects validated records. A Boolean contributes 1 or 0 when summed. The measured list deliberately excludes `None` but includes 0. The dictionary expansion copies calculated fields into each daily record. Re-execution recreates `daily` instead of appending to a retained list. `allow_nan=False` rejects nonstandard non-finite JSON constants; `None` is emitted as `null`. The five-day loop is simple for a bounded fixture; for many groups a single-pass accumulator is more scalable. Do not calculate the rate again in the plotting cell.

**N5 — Check analytical invariants**
<!-- notebook: N5 -->
```python
if summary["accepted"] + summary["rejected"] != summary["total"]:
    raise RuntimeError("counts do not reconcile")
for key in ("total", "accepted", "rejected", "measured_count"):
    if sum(item[key] for item in daily) != summary[key]:
        raise RuntimeError(f"daily {key} does not reconcile")
for item in daily + [summary]:
    rate = item["reject_rate"]
    if item["total"] == 0:
        if rate is not None:
            raise RuntimeError("empty denominator must be undefined")
    elif rate is None or not math.isclose(rate, item["rejected"] / item["total"], abs_tol=1e-12):
        raise RuntimeError("incorrect rate")
print("Reconciliation passed")
```

These checks do not assume the exact eight rows, so alternative valid fixtures work. They detect inconsistent totals and incorrect denominators. They are not a replacement for independent known-answer cases: a wrong parser might produce a self-consistent but incorrect summary. Compare the output with the hand-computed table. A failed check must stop the intended workflow; do not hide the exception.

**N6 — Visualization**
<!-- notebook: N6 -->
```python
from matplotlib.ticker import MaxNLocator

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
    ax.set_xlabel(f"Synthetic days 1–5 | n={summary['total']} | rejected={rate_text}")
    plt.show()
finally:
    plt.close(fig)
```

Expect a figure with two labelled bars of heights 6 and 2, zero baseline, count units and the caption `Synthetic days 1–5 | n=8 | rejected=25.0%`. The chart is a static image in the inline backend, not a live monitoring view. `show()` displays it in the configured frontend; `close()` deregisters the figure even if display raises an ordinary exception. The Python object may still exist while references remain; closing is not a guarantee that all memory is immediately returned. Repeated runs should not accumulate open figures. For an empty fixture, both bars are zero and rejection rate is explicitly undefined. For accessibility, supply the exact-value text in N7 as well as the image. Do not infer unseen events from these bars.

**N7 — Interpretation and evidence**
<!-- notebook: N7 -->
```python
rate = summary["reject_rate"]
latency = summary["mean_latency_ms"]
print("Rejected:", summary["rejected"], "of", summary["total"])
print("Rate:", "undefined" if rate is None else f"{rate:.1%}")
print("Mean latency:", "undefined" if latency is None else f"{latency:.2f} ms")
print("Measured count:", summary["measured_count"])
for item in daily:
    rate = item["reject_rate"]
    print(f"Day {item['day']}: n={item['total']}, rate=" +
          ("undefined" if rate is None else f"{rate:.1%}"))
evidence = {"input_sha256": input_sha256, "summary": summary, "daily": daily}
print("EVIDENCE=" + json.dumps(evidence, sort_keys=True, allow_nan=False))
```

Expected: `Rejected: 2 of 8`, `Rate: 25.0%`, `Mean latency: 371.43 ms`, `Measured count: 7`; daily rates 50%, 0%, undefined, 50%, 0%. The machine-readable evidence line preserves full numerical values rather than rounded display values. It has no absolute paths. The output also identifies the input bytes; compare this record across clean runs. The notebook file contains outputs if saved; review before sharing. Add a final Markdown cell interpreting these observations, explicitly noting day 3 coverage and the missing latency. When input changes, update narrative claims after checking the computed results, not before.

## 8. Walkthrough, state trace and known-answer verification

| Cell | Requires | Establishes | Observable result |
|---|---|---|---|
| N1 | compatible kernel and packages | imported names, display configuration | interpreter and cwd |
| N2 | N1, local CSV | raw bytes, hash, schema constants | source size/hash |
| N3 | N1–N2 | validated `rows` | 8 |
| N4 | N1–N3 | `summary`, `daily` | JSON counts/rate/mean |
| N5 | N4 | explicit invariant checks | reconciliation passed |
| N6 | N1, N4–N5 | chart built and closed | PNG-like inline display |
| N7 | N2, N4–N5 | `evidence` | exact and rounded results |

For example, `r2` is parsed into day 1, service B, rejected, size 2 and latency 200. It increments total, rejected, measured count and the day-1 group. `r8` increments total and accepted but not measured count. The full sum is 100+200+200+300+400+500+900 = 2600; dividing by 7 gives 371.428571… . The display rounds to 371.43 but the underlying value is not truncated. In the day-3 subgroup the selected list is empty, hence no measured mean and no defined rejection rate. This is different from day 2, where two observed attempts are accepted.

### 8.1 Clean-run procedure

1. Save the notebook source and keep the original CSV unchanged. Confirm the correct kernel and working directory. Read all cells for unintended writes or secrets.
2. Restart the kernel, clear old outputs if desired, and use the frontend's run-all command. Wait for the kernel to be idle and inspect every cell for errors. Do not repair a failed run by secretly executing a later cell first.
3. Compare the summary to the hand-calculated oracle; inspect the chart heights, units, count scale and caption. Confirm day 3 is undefined and the measured latency denominator is seven.
4. Save the executed notebook only in the private lab. Record the evidence line and environment identifiers. Restart a second time and rerun all; compare the evidence line semantically. For this fixed integer fixture the two JSON values should match exactly in the same environment. If comparing float values more generally, choose and document appropriate tolerances.
5. If a result differs, investigate the input hash, package versions, interpreter, startup state and code changes. Do not accept a run merely because no exception is visible. A notebook saved with output is not the same as a clean reproducible run.

### 8.2 Optional independent headless verification

This is a small bridge to automated execution, not the Papermill lesson. In the same virtual environment, install `nbclient==0.10.4` and `nbformat==5.10.4` if necessary. Save `quality.ipynb` before running the following script from the lab directory. The script uses the `python3` kernelspec explicitly; check that the selected spec resolves to the desired interpreter (`python -m jupyter kernelspec list`; the complete alignment procedure belongs to File 07). It executes a separately loaded notebook in a new kernel, with a per-cell 60-second timeout and errors disallowed. Only run the notebook you authored and reviewed. It does not modify the source notebook. Do not tag report cells to permit exceptions; the verifier assumes ordinary cells with no error-allowing tags.

<!-- script: verify_notebook.py -->
```python
import json
import math
from pathlib import Path
import nbformat
from nbclient import NotebookClient


def execute_once():
    path = Path("quality.ipynb")
    nb = nbformat.read(path, as_version=4)
    nbformat.validate(nb)
    executed = NotebookClient(nb, timeout=60, kernel_name="python3",
                              allow_errors=False,
                              resources={"metadata": {"path": str(path.parent.resolve())}}).execute()
    records = []
    for cell in executed.cells:
        if cell.cell_type != "code":
            continue
        for output in cell.outputs:
            if output.output_type == "stream":
                records.extend(line.removeprefix("EVIDENCE=") for line in output.text.splitlines()
                               if line.startswith("EVIDENCE="))
    if len(records) != 1:
        raise RuntimeError("expected exactly one evidence record")
    return json.loads(records[0])


if __name__ == "__main__":
    first, second = execute_once(), execute_once()
    if first != second:
        raise RuntimeError("clean runs disagree")
    expected = {"total": 8, "accepted": 6, "rejected": 2,
                "reject_rate": 0.25, "measured_count": 7}
    for key, value in expected.items():
        if first["summary"][key] != value:
            raise RuntimeError(f"wrong {key}")
    if not math.isclose(first["summary"]["mean_latency_ms"], 2600 / 7, abs_tol=1e-12):
        raise RuntimeError("wrong mean")
    if [item["reject_rate"] for item in first["daily"]] != [0.5, 0.0, None, 0.5, 0.0]:
        raise RuntimeError("wrong daily rates")
    print("Two clean runs agree with the known-answer fixture")
```

Run with the environment's interpreter: `python verify_notebook.py` (if activated) or `.venv/bin/python verify_notebook.py` / `.\.venv\Scripts\python.exe verify_notebook.py`. Expected success message is shown by the script; any exception means verification failed. This oracle is specifically for the original fixture. When using a different fixture, construct a new independent oracle instead of weakening or deleting the checks. The timeout is not a whole-notebook CPU/memory budget, and a fresh process is not a fresh environment. A timeout or kernel startup problem is a failed run, not a pass. `NotebookClient` owns kernel setup/teardown for this normal use; external effects are not undone on failure.

## 9. Failure modes and systematic debugging

Start by writing what should happen, what actually happened, the first failing cell and the input/env identity. Reproduce in a clean kernel with the smallest relevant fixture. Fix the root cause, rerun the failing case, then rerun the normal workflow and compare evidence. Do not keep clicking Run All until an intermittent error disappears.

| Symptom | Likely cause | Investigation / repair |
|---|---|---|
| `NameError: total` | hidden dependency or typo | identify defining cell, order it earlier, restart and rerun |
| `ModuleNotFoundError` | selected kernel lacks package | inspect `sys.executable`, check package in intended environment; restart after setup |
| `FileNotFoundError` | wrong cwd or missing fixture | inspect `Path.cwd()`, source path and authorized file location |
| `UnicodeDecodeError` | wrong encoding or invalid bytes | inspect trusted fixture format, regenerate UTF-8, do not ignore malformed bytes |
| `ValueError` from N3 | schema, duplicate, wrong value, size limit | use small synthetic reproduction and fix the input contract; no silent drop |
| `ZeroDivisionError` | missing empty policy | define empty denominator as undefined |
| Chart appears unchanged | old output or upstream cell not rerun | restart, run ordered, compare exact counts with bar heights |
| Duplicate plotted lines or growing memory | reused mutable state / unclosed figures | construct figure each time, close owned figure |
| Kernel busy or disconnected | long execution, memory pressure, kernel crash or connectivity | inspect status, interrupt own job, restart if safe, reduce bounded input; do not assume partial results are valid |
| Works manually, fails headless | hidden dependencies or frontend-only interactive feature | remove state dependencies; use inline/static outputs in automated core |
| Counts match, meaning wrong | changed denominator, unit or source | validate measurement contract and independent oracle |

### 9.1 Controlled negative cases

Use a new scratch copy of the fixture for each case, in separate private lab directories with the same filename. Never modify a real source. Restart before every run. Header-only CSV should run and report total 0, `None` rate and mean; a duplicate ID should raise `ValueError` in N3; replacing the first latency with `-1` should fail; missing CSV raises `FileNotFoundError` in N2; malformed UTF-8 fails decoding. Test a valid measured latency of 0 and check that it is included in the measured count. Do not run the fixed eight-row oracle for other fixtures unless you update the expected values independently. Restore the original fixture and repeat both clean runs afterwards.

### 9.2 Resources and complexity

For n bounded records and d=5 days, parse and summary are O(n) time and O(n) space (including raw bytes, decoded text, rows and ID set); daily selection is O(dn) time, O(n+d) working storage at this scale. These are algorithmic estimates, not measured runtime. Matplotlib rendering also uses memory proportional to figure dimensions and graphical complexity; notebook outputs store additional serialized representations. Avoid unbounded outputs, huge figures or repeated accumulation. A 64 KiB input limit does not bound the entire process, its imported packages or browser memory. Closing a figure and a file is necessary resource hygiene; kernel shutdown releases process-owned resources but cannot guarantee cleanup of all externally created resources. Production-sized data requires streaming or appropriate tools, not just more cells.

## 10. Reproducibility, security and review habits

Reproducibility has layers:

| Layer | Evidence |
|---|---|
| Document | saved ordered source, version/commit if available |
| Execution | fresh kernel run with no unexpected errors |
| Data | fixture origin, byte hash, schema, selection |
| Environment | actual interpreter, Python and dependency versions, OS |
| Semantics | expected counts/rates/units, independent tests, tolerances |
| Presentation | rendered chart inspected, text alternative, caption |

Saving output, restarting a kernel, setting a random seed and pinning one dependency each address different concerns. None alone guarantees reproducibility. Fresh-kernel runs on the same environment are the target here; fresh-environment reconstruction comes in File 07. Byte-identical `.ipynb` files are not required: cell IDs, execution timestamps, image metadata and execution counts may differ while semantics match. Record rather than erase verification evidence. Use a sanitized copy for sharing, review source, Markdown, attachments, outputs, metadata and version history. Clear outputs is not secret removal from source or Git history.

### Security boundaries

Treat unfamiliar notebooks as executable programs. Inspect imports, shell escapes, magics, paths, network calls, output HTML/JavaScript and dependency instructions before running; do not enable trust or execute unknown notebooks blindly. Jupyter's trust model governs rendering of certain saved outputs; trust is not a code sandbox, a malware scan or a guarantee of authorization. Code executes with kernel permissions. Do not store credentials, private records or access tokens in cells, URLs or outputs. Do not upload a notebook to an external service without authorization. Never disable TLS or authentication to solve a connectivity problem. The core uses only synthetic local data, no downloads except approved environment installation, no arbitrary shell commands, and no destructive operations. Handle local diagnostics as potentially sensitive. Use bounded examples and explicit cleanup.

### AI-assisted coding review

Ask an AI to explain a small cell or propose a test only after predicting expected behavior yourself. Inspect every suggested import, path and command; reject hardcoded absolute paths, hidden initialization, broad exception suppression and arbitrary network access. Do not accept a change that removes a failing cell, skips validation, substitutes fake output or alters the known-answer test to make it pass. Reproduce H1–H3 manually without AI, then repair the notebook independently. Deliberately change the denominator to `rejected / (total + 1)` in a scratch copy: N5 should fail for the original fixture; the independent oracle must also reject the incorrect rate if the invariant check were bypassed. Restore and rerun. Explain which code generated every plotted value. An AI assertion that the notebook ran is not evidence; preserve observed outputs and failures.

## 11. Guided exercises

### Guided exercise 1 — source order versus execution order

Use the H1–H3 experiment. Before running, write a table of predicted names after each step. Save after manual H1,H3,H2; then restart and run top-to-bottom. Record the actual error, which cell first failed, and how the execution counts differ from source order. Repair by moving H3 above H2 (not by executing hidden setup). Run twice clean. Explain why clearing outputs without restarting does not reproduce this test. Extension: run H4 once, predict 15.0 and explain why rerunning the calculation fixes it.

### Guided exercise 2 — input contract and chart consistency

In a fresh private lab copy, use a header-only CSV. Predict each summary field, run all cells, verify two zero bars and `undefined` rate/mean, then restore original data and rerun. Next replace r1 latency 100 with 0; expected total and measured count remain 8 and 7, sum becomes 2500, mean 2500/7 = 357.142857… ms. Record both observations. Finally add a duplicate row; N3 must fail rather than publish a new summary. Confirm original fixture remains unchanged.

## 12. Independent programming exercises (no AI first)

| Exercise | Contract and expected result | Required evidence |
|---|---|---|
| 1 — daily trend | Use `daily` from N4 to plot days 1–5 with percentage y-axis; missing day 3 is a gap, not zero. Expected points 50, 0, missing, 50, 0. | Chart plus exact values and source; two fresh runs; no recomputed rates in renderer. |
| 2 — service comparison | Extend calculation to compare A and B. Each has four attempts, one rejected, 25% rejection. A has four measured latencies (mean 400 ms); B has three (mean 1000/3 ms). | Known-answer table; chart; empty-group case; explain grouping. |
| 3 — detect stale state | Construct a notebook that manually works but fails on restart; create a second variant where wrong output occurs without exception. | Execution trace, exception or wrong result, corrected ordered notebook and independent explanation. |
| 4 — negative fixtures | Reject invalid header, malformed UTF-8, duplicate ID and negative latency. Accept a zero latency and header-only file. | Separate fixture copies, expected/observed outcomes, no modified original, regression on full input. |

Hints (only after trying): represent undefined plotted values by a gap (`math.nan` in the renderer only); preserve `None` in evidence JSON. Define one pure calculation per logical operation. In a fresh kernel, names defined later do not exist unless startup code or earlier requests supplied them. Use `math.isclose` for non-exact floating-point comparisons. Do not average percentages with differing denominators without a documented weighting choice.

## 13. Integrated mini-project — clean-kernel quality investigation

Build your own local `investigation.ipynb` for a small synthetic batch, based on but not merely copied from this lesson. Your audience is another engineer who must understand and reproduce your results without asking what you ran first. This is not the full Module 25 project (which later includes Papermill, output management and module extraction).

Requirements: write a Markdown question, data contract and expected outputs before implementation; create two fixtures (mixed and empty or all accepted); document environment and paths; validate input before processing; calculate total/accepted/rejected, rejection rate and mean measured latency with explicit missing policy; present an exact table and a correctly labelled chart; explain scope and missing observations; use fresh kernels for each fixture and compare to independent oracles; demonstrate at least one deliberately invalid input and one deliberate stale-state failure; restore and verify normal behavior. No confidential data or external calls. No package installation cells. No hidden state or arbitrary side effects. Keep the project in a learner-owned scratch directory, not extra canonical curriculum files.

Acceptance criteria:

| Gate | Pass evidence |
|---|---|
| Source order | two successful clean runs on mixed fixture, no manual setup |
| Metric correctness | exact counts, correct rate/mean, explicit empty policy |
| Chart integrity | correct heights/points, units, sample counts, readable labels |
| Failure detection | invalid input raises before new metrics; stale-state defect reproduced and corrected |
| Resource safety | bounded input, explicit cleanup, no external services |
| Reproducibility | input hashes, interpreter and dependency record, commands/actions, actual outputs |
| Independent defense | explain each cell's dependencies, why a saved output is not proof, and how to fix an injected defect |

If any critical gate is missing, mark blocked or in progress, not passed. Self-review is not independent peer approval. Revisit Module 06 for validation, Module 07 for paths/CSV, Module 08 for environments, Module 09 for tests or Files 01–06 for figures as needed.

## 14. Engineering applications and trade-offs

| Context | Appropriate notebook use | Boundary |
|---|---|---|
| Software/backend | investigate local log summaries and reproduce defects | stable CLI/services belong in tested modules |
| Data engineering | inspect schema, reject counts, data transformations | large ETL and scheduling require pipeline tools |
| DevOps/SRE | retrospective synthetic latency investigation | not a replacement for alerting/monitoring |
| ML engineering | exploratory dataset inspection, experiment explanation | model training, evaluation and serving need dedicated practices |
| MLOps | evidence of preprocessing checks or experiment results | notebooks do not replace versioned artifacts and CI |
| GenAI/agent engineering | inspect sanitized evaluation batches and cost/latency summaries | avoid secret prompts or private traces; no production agent runtime here |
| AI infrastructure | compare small known measurement sets and visualize results | no benchmark claim without controlled measurement |

Notebook advantages: rapid feedback, narrative alongside calculations, visual exploration. Costs: state management, dependency ambiguity, larger files, less straightforward review, potential privacy leakage. Choose notebooks for investigation and communication; choose scripts/modules for durable, tested and repeated computation. File 08 will bridge the two. Full BI systems, orchestration, frontend frameworks and ML frameworks remain out of scope.

## 15. Evidence record and mastery assessment

Keep a record in your learning workspace, not in the canonical lesson:

| Item | Learner record |
|---|---|
| Notebook source version / path | |
| Input filename, size, SHA-256, scope | |
| Python executable/version, OS, dependencies, kernel name | |
| Expected full/empty/invalid results | |
| Clean run 1 actual evidence and status | |
| Clean run 2 actual evidence and status | |
| Negative case and intentional defect evidence | |
| Chart inspection, accessibility text and limitations | |
| Commands / frontend actions and remediation | |
| Independent explanation, reviewer if any | |

### Knowledge questions (answer without AI or notes first)

1. What is stored in an `.ipynb` file, and what is not normally stored there?
2. Distinguish frontend, server and kernel.
3. Why does editing a cell not necessarily change the current Python value?
4. Why can execution counts differ from document order?
5. Trace H1,H3,H2; why does H1,H2,H3 fail in a fresh kernel?
6. Why is H4's 15.0 plausible but wrong?
7. What does clearing outputs do to the kernel namespace?
8. What does restart not undo?
9. How do you identify the actual interpreter and working directory?
10. Distinguish a stream, display data, execute result and error output.
11. Why use an explicit missing-value policy for latency?
12. What is the overall rate and mean for the original fixture, and their denominators?
13. Why is day 3 undefined rather than 0%?
14. Why do fresh-kernel runs not prove full environment reproducibility?
15. Why is trusting a notebook not equivalent to sandboxing its code?
16. Which calculations should eventually be moved into tested modules, and why?

### Answer cues (use after an independent attempt)

1. Cells/source/metadata/outputs; not full live memory. 2. UI, coordinator/document service, execution process. 3. Source edit is not execution. 4. Execution requests can be arbitrary and repeated. 5. Total defined before use only in manual order. 6. Old total 60 divided by new length 4; correct total 120. 7. Nothing ordinarily. 8. External side effects. 9. `sys.executable`, `Path.cwd()`. 10. Text stream, rich explicit display, expression result with count, failure information. 11. Missing is not zero. 12. 2/8 and 2600/7 ms. 13. No supplied observations. 14. Same installed dependencies and external state may remain. 15. Rendering trust is distinct from execution privileges. 16. Validation/aggregation and reusable plot builders; easier isolated testing and reuse.

### Mastery gate

Pass only after you can independently explain the architecture, reproduce and repair the two hidden-state defects, create the full notebook, show two clean runs matching the known answers, pass all negative and empty cases, inspect the chart, and complete the mini-project acceptance criteria. Proposed retrieval threshold: at least 14/16 correct with no errors on hidden state, denominator, security or clean-run semantics; this is a local instructional threshold, not stage policy. Critical practical failures cannot be averaged away. Record `not started`, `in progress`, `blocked`, or `passed with observed evidence`. Reattempt failed tasks after one day and one week. Do not equate reading or generating this lesson with mastering it.

## 16. Downstream learning

The next scheduled file is `05-reproducible-notebooks-with-papermill-and-nbstripout.md`. It automates parameterized executions and manages notebook outputs; its practical use depends on File 07's kernel-environment knowledge, so study the relevant environment prerequisites before automation even though the design inventory schedules File 05 first. File 07 establishes kernelspecs, interpreter identity and fresh-environment reconstruction. File 08 extracts reusable code into tested modules. The module project integrates all these capabilities. Keep the exact file numbering and do not move ahead until the necessary learner prerequisites are demonstrated.
