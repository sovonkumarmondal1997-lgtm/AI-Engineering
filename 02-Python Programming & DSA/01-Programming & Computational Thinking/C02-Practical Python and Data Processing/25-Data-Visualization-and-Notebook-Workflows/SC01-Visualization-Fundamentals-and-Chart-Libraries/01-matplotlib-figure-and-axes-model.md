# 01 — Matplotlib: Figure and Axes Model

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC01-Visualization-Fundamentals-and-Chart-Libraries/`  
**Level:** Beginner → intermediate → advanced practice within foundational plotting  
**File position:** 75/88 in category; 01/14 in module  
**Teaching baseline:** CPython 3.13; Matplotlib 3.10.8  
**Suggested study time:** 3–4 hours, including exercises and review; mastery, not elapsed time, determines readiness.

## 1. Purpose and learning outcomes

A data-processing program can produce correct numerical results and still fail to communicate them. Visualization encodes values into positions, lengths, markers and other visible properties so a reader can examine a question without scanning every record. Matplotlib is a third-party Python plotting library for constructing and rendering figures. It is not a data validator or a statistical inference engine.

This first lesson establishes the object model underlying later chart libraries, technical reports and notebook outputs. By the end, you should be able to:

- Explain the distinction between Figure, Axes, Axis, Artist, canvas, renderer and backend.
- Construct single- and multi-panel figures using explicit Axes references and explain implicit `pyplot` state.
- Draw line, bar, scatter and histogram plots from small validated lists; inspect the objects returned by each method.
- Configure units, titles, legends, ticks, scales, limits, grids, styles and layouts intentionally.
- Explain data coordinates versus normalized Axes/Figure coordinates and display coordinates.
- Export labelled static PNG and SVG figures at an appropriate physical size and resolution in a headless script, without relying on notebook state.
- Detect inaccurate visualizations, invalid data, state leakage and output failures; verify plotted values and cleanup using tests.
- Independently design a small quality-report figure that can later be used in the module notebook project.

### 1.1 Position in the curriculum

| Prerequisite | What you must recall | Remediation if missing |
|---|---|---|
| Computer Fundamentals | Terminal commands, processes, paths, basic pixel representation | Run a local Python script and explain where its output is stored. |
| C01 Modules 02–05 | Lists, numeric types, tuple unpacking, loops, functions, basic aggregation | Calculate a count and build paired x/y lists manually. |
| Module 06 | Explicit validation, `try/finally`, exception propagation | Raise `ValueError` for a negative count and show cleanup on failure. |
| Module 07 | Portable paths, safe file creation, CLI execution | Create a file in a private scratch directory using exclusive mode. |
| Module 08 bridge | Imports, virtual environments, dependencies | Identify the interpreter used by `python -m pip`. |
| Module 09 bridge | Known-answer tests and debugging | Write a `unittest` equality check; use `assertRaises`. |
| Module 14.13 | Descriptive statistics and finite numeric values | Count observations in intervals by hand. |
| Module 15 | Text/binary boundary awareness when exporting files | Explain why a PNG must be opened in binary mode. |

The dependency bridges for Modules 08 and 09 may precede completion of those categories. Do not treat module numbering as proof of completed prerequisites. No Pandas, NumPy programming, class implementation, machine learning, GUI programming or Jupyter installation is required. Matplotlib depends on NumPy internally; this lesson uses ordinary Python lists as inputs.

**Scope boundary:** Learn the mechanics of the four basic charts here. Formal chart-selection reasoning belongs to `02-choosing-the-right-chart.md`; statistical and interactive library interfaces belong to `03-seaborn-and-plotly.md`; publication and dashboard design belongs to `06-figures-for-reports-and-dashboards.md`; notebook state, kernel isolation, automation and reusable module extraction belong to SC02. Advanced statistical modelling, full visual regression infrastructure, dashboard services and MLOps platforms are deferred.

### 1.2 Entry diagnostic (without AI)

1. What does `x, y = [1, 2], [10, 20]` bind to each variable? How many pairs exist?
2. How would you reject a negative count without `assert`?
3. Why should an output file be opened with `xb` when replacing an existing file is not authorized?
4. What happens to `finally` when ordinary Python execution raises an exception in a `try` block?
5. What is the difference between a package and a Python interpreter?

Check: two corresponding pairs; explicit conditional plus `ValueError`; `xb` creates a binary file exclusively; `finally` normally executes as control exits the block; an interpreter executes Python while a package provides importable code. If unable to explain these, revise the related prerequisites before the lab.

### 1.3 Study sequence

Predict the data and expected picture → read the object model → type and run demonstrations independently → change one variable at a time → inspect returned artists → induce and diagnose a failure → complete the independent exercises → run tests → explain the design without AI → record evidence. Read the assessment only after attempting the exercises.

## 2. Local environment and safety contract

Use an authorized, private scratch directory outside the curriculum tree. All code and temporary files below are learning artifacts, not additional canonical curriculum files. Use a fresh directory for each manual run that produces output. Do not run as administrator or use actual customer records, API credentials or production logs.

Check that the interpreter is Python 3.13 (a supported patch version). The commands below create an isolated environment; if `python` is not Python 3.13, use your platform's installed 3.13 interpreter instead, e.g. `python3.13` or `py -3.13`.

```bash
python --version
python -m venv .venv
```

On Windows PowerShell, use the environment interpreter directly (no activation or execution-policy change required):

```powershell
.\.venv\Scripts\python.exe -m pip install "matplotlib==3.10.8"
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import sys, matplotlib; print(sys.executable); print(sys.version); print(matplotlib.__version__)"
.\.venv\Scripts\python.exe -m pip freeze
```

On Linux/macOS:

```bash
.venv/bin/python -m pip install "matplotlib==3.10.8"
.venv/bin/python -m pip check
.venv/bin/python -c "import sys, matplotlib; print(sys.executable); print(sys.version); print(matplotlib.__version__)"
.venv/bin/python -m pip freeze
```

Use an approved package index and verified package name. Installation needs an available approved source (or previously approved local wheels); once installed, examples require no network. Record the resolved dependency snapshot and platform. A direct package pin and `pip freeze` are not a universal lock file or proof of cross-platform bitwise reproducibility. If installation fails, do not use random unofficial binaries or disable TLS. Resolve compatibility using the Module 08 workflow. See the functional [installation instructions](https://matplotlib.org/stable/install/index.html) if needed.

In subsequent commands, `python` means the chosen virtual environment interpreter (substitute its full path). Save each named script as UTF-8 and execute it in the private workspace. For repeatable headless scripts, select `Agg` before importing `matplotlib.pyplot`. Do not force a backend inside reusable plotting functions or switch a running notebook's backend casually.

Local teaching limits: up to 1,000 observations per exercise input, at most four plot panels per demonstration, at most 200 DPI and small figures (up to 10 × 8 inches). These are design budgets, not Matplotlib limits. Avoid unbounded generators, huge DPI, arbitrary file names, untrusted styles and writing outside the private directory. Never use `plt.close('all')` in code that does not own all figures.

## 3. From data to a figure: the mental model

### 3.1 Why plot data?

Suppose a pipeline records accepted orders:

| Processing step | Accepted records |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 3 |

A table preserves exact numbers. A line plot makes the rise and fall visible. Neither proves why the count changed. A visualization supplements, not replaces, the numeric data and its definition. Decide the question, units, population and time window before plotting. Here the question is simply how the number of accepted records changes across ordered steps. These counts are synthetic and not cumulative.

### 3.2 Figure, Axes, Axis and Artist

Imagine a sheet of paper containing two charts. The sheet is the **Figure**. Each chart region is an **Axes** object (plural word used as a singular object). In a standard Cartesian 2D Axes, `xaxis` and `yaxis` are separate **Axis** objects that manage scales, ticks, tick labels and axis labels. The visual objects drawn or organized in the figure are **Artists**: a line, rectangle, text label, collection of markers, the Axes and even the Figure itself.

```text
Figure (entire composition; figure title and margins)
├── Axes 0 (plot region; title, legend, data limits)
│   ├── XAxis  (horizontal coordinate scale, ticks, label)
│   ├── YAxis  (vertical coordinate scale, ticks, label)
│   ├── Line2D artist (data line and markers)
│   └── Other artists (text, gridlines, spines, etc.)
└── Axes 1 (another plot region)
    ├── XAxis and YAxis
    └── Rectangle artists (bars)
```

This is a conceptual containment diagram, not the exact Python inheritance or internal child list. The Figure owns the overall composition, whereas the Axes provides a plotting coordinate system. A single Figure can be empty or have several Axes. An Axes is not a single axis; it also is not equivalent to the figure canvas. A subplot is an Axes positioned in a subplot arrangement; not all Axes are created through subplot grids.

| Object | Responsibility | Typical API |
|---|---|---|
| `Figure` | Overall size, layout and export | `fig.suptitle()`, `fig.savefig()` |
| `Axes` | Plot data and annotate a panel | `ax.plot()`, `ax.set_xlabel()` |
| `Axis` | Scale, tick locating/formatting, axis labels | `ax.xaxis`, `ax.yaxis` |
| `Artist` | Drawable or organizing object with properties | `line.set_color()`, `line.set_label()` |
| Canvas | Connect Figure with the backend drawing surface | `fig.canvas.draw()` |
| Renderer | Draw text, paths, markers and other primitives | Backend implementation; normally not called directly |
| Backend | Rendering/output and possibly GUI integration | `matplotlib.use('Agg')` |

A `Line2D` returned by a plot is an object you can inspect or modify. This is a practical introduction to object-oriented API usage: `ax.plot(...)` invokes a method on a specific object. You do not need to define classes to use it.

### 3.3 Coordinates and transformations

- **Data coordinates:** actual values, e.g. `(2, 4)` means step 2, count 4. Limits and scale determine its position.
- **Axes coordinates:** `(0, 0)` at the bottom-left of the Axes rectangle and `(1, 1)` at its top-right. Useful for panel-relative annotations. Use `transform=ax.transAxes`.
- **Figure coordinates:** normalized positions across the whole Figure. Use `fig.transFigure` for figure-relative positioning.
- **Display coordinates:** backend-dependent display units, commonly pixels for raster rendering and points for vector rendering. The transforms convert from logical coordinates to display coordinates.

Example: for a linear x scale from 0 to 10, value 5 is at the middle of the Axes width. With limits 0 to 20, the same 5 is at one quarter of that width. Data has not changed. With a logarithmic scale the mapping is nonlinear; on a positive base-10 log axis, 10, 100 and 1000 are equally spaced because their logarithms are 1, 2 and 3. Nonpositive values are unsuitable for this logarithmic representation; validate them rather than silently relying on clipping or masking behavior. Use linear scales throughout the required exercises.

```text
Data values → unit/scale transformation → Axes position
            → Figure/display transformation → rendered pixels or vector primitives
```

A point outside the view limits may be clipped, but remains part of the underlying plotted data. `set_xlim`/`set_ylim` change the visible range, not the source list. `set_xticks` sets tick positions and can expand view limits; apply final explicit limits afterwards when both are required. Automatic scaling is convenient for exploration, but compare panels with deliberate comparable limits.

### 3.4 How rendering works

1. Your Python script imports Matplotlib and creates Figure and Axes objects.
2. Plot methods interpret data, convert units as needed and create artists. Data and formatting properties live in memory.
3. Autoscaling, tick placement and layout prepare the view. Some layout calculations happen during a draw.
4. The canvas asks its renderer to draw the figure. A backend supplies rendering and output integration; interactive backends also handle GUI events.
5. `fig.savefig(...)` renders a file; `plt.show()` requests display through the active backend. Notebook frontends may display at the end of a cell. Neither validates analytical correctness.
6. Close the figure when its owner is done; release other Python references when no longer needed.

This is a conceptual execution sequence, not a guarantee of private implementation call ordering. A file existing on disk does not prove the values, units or axis limits are correct.

## 4. Demonstration D1 — Build your first explicit figure

Create `first_figure.py`. This is a complete headless script. The fresh temporary directory makes the demonstration safe to repeat; the script checks the file before it is automatically removed. The PNG signature is a basic format sanity check, not a complete decode test.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

steps = [1, 2, 3]
counts = [2, 4, 3]
fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
try:
    line, = ax.plot(steps, counts, marker="o", label="Accepted")
    ax.set(title="Accepted records by step", xlabel="Processing step",
           ylabel="Records (count)")
    ax.set_xticks(steps)
    ax.set_xlim(0.5, 3.5)
    ax.set_ylim(0, 5)
    ax.grid(True, axis="y", alpha=0.3)
    ax.legend()
    ax.text(0.03, 0.95, "Synthetic data", transform=ax.transAxes, va="top")
    fig.canvas.draw()
    print("Panels:", len(fig.axes))
    print("Values:", list(line.get_ydata()))
    with TemporaryDirectory() as folder:
        output = Path(folder) / "plot.png"
        with output.open("xb") as file:
            fig.savefig(file, format="png", dpi=150)
        with output.open("rb") as file:
            print("PNG signature:", file.read(8) == b"\x89PNG\r\n\x1a\n")
finally:
    plt.close(fig)
print("Registered figures:", len(plt.get_fignums()))
```

Run: `python first_figure.py`.

Expected stdout in a fresh process (NumPy scalar representations may vary):

```text
Panels: 1
Values: [np.int64(2), np.int64(4), np.int64(3)]
PNG signature: True
Registered figures: 0
```

The intended numeric values are `[2, 4, 3]` regardless of representation. Expected picture: three circular markers at `(1,2)`, `(2,4)`, `(3,3)`, joined by straight segments, y scale 0–5, descriptive labels and legend. No persistent output from D1; D3 creates files you can open after the script exits.

### 4.1 Code walkthrough

| Statement | Effect / result |
|---|---|
| `matplotlib.use("Agg")` | Chooses a noninteractive raster backend before pyplot is imported. |
| `plt.subplots(...)` | Returns a Figure and one Axes in this single-panel case. |
| `line, = ax.plot(...)` | Unpacks the one-element list of line artists. The trailing comma matters. |
| `ax.set(...)` | Sets several named Axes properties at once. |
| `set_xticks`, `set_xlim`, `set_ylim` | Controls the displayed domain and ticks; source counts stay unchanged. |
| `ax.grid` and `ax.legend` | Adds reference gridlines and a series key. `label` identifies the series, not individual values. |
| `ax.text(... transform=ax.transAxes)` | Places text relative to the panel, independent of the numeric limits. |
| `fig.canvas.draw()` | Performs a draw, including layout calculations where needed. |
| `fig.savefig` | Writes rendered output to the opened binary file. Explicit `format` is needed because a stream need not convey a usable extension. |
| `finally: plt.close(fig)` | Deregisters this figure even if plotting or saving raises an ordinary exception. |

Trace the rise: `4 - 2 = 2` more accepted records between steps 1 and 2. The fall: `3 - 4 = -1`. The line segments connect observations; values between integer steps were not observed. Do not describe them as measured interpolated records.

## 5. Demonstration D2 — Implicit pyplot versus explicit object-oriented interface

`pyplot` provides a convenient stateful interface. It remembers a current figure and current Axes. `plt.plot` adds to the current Axes (creating one if needed). `plt.title` and `plt.xlabel` similarly act on the current plot. This is useful for short exploratory work but can lead to surprising effects in long scripts or notebooks. Explicit plotting targets named objects and is easier to compose, test and review.

Create `interfaces.py`:

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

# Implicit state: current panel changes with subplot selection.
fig = plt.figure(figsize=(7, 3), layout="constrained")
try:
    left = plt.subplot(1, 2, 1)
    plt.plot([1, 2], [2, 4])
    right = plt.subplot(1, 2, 2)
    plt.bar(["OK", "Bad"], [4, 1])
    plt.title("Current panel")
    print(left.get_title() == "", right.get_title())
    # Explicit targeting: this title goes to the left regardless of current state.
    left.set_title("Explicit left")
    print(left.get_title(), right.get_title())
finally:
    plt.close(fig)

fig, axes = plt.subplots(2, 2, squeeze=False)
try:
    print("Grid shape:", axes.shape)
    print("Same parent:", axes[1, 0].figure is fig)
finally:
    plt.close(fig)
```

Expected stdout:

```text
True Current panel
Explicit left Current panel
Grid shape: (2, 2)
Same parent: True
```

In the second figure, the return value `axes` is a NumPy array of Axes objects. You only need indexing here. `squeeze=False` always gives a 2D array for `plt.subplots`, including a 1×1 grid. With default `squeeze=True`, 1×1 returns a single Axes, 1×N or N×1 (N > 1) returns a 1D array, and a grid with both dimensions > 1 returns a 2D array. Index accordingly. `fig = plt.figure()` followed by `fig.add_subplot(1, 2, 1)` is another explicit creation option; the arguments are rows, columns and a **one-based** subplot position. Array indexing is zero-based.

Use `ax.clear()` to remove content from a panel for deliberate reuse; `fig.clear()` removes figure contents; neither is a substitute for closing a pyplot-managed figure. `plt.gca()` may create an Axes when none exists, so it is not a side-effect-free inspection. Prefer references from creation.

## 6. Four essential plot methods

The following methods share the same pattern: supply data, receive artists, configure the Axes, render. The values in this lesson are deliberately small and synthetic.

| Method | Input | Return value | What to inspect |
|---|---|---|---|
| `ax.plot(x, y, ...)` | Ordered paired sequences | List of `Line2D` | `line.get_xdata()`, `line.get_ydata()` |
| `ax.bar(labels, heights, ...)` | Categories or numeric positions and heights | `BarContainer` | `bars.patches`, each rectangle's `get_height()` |
| `ax.scatter(x, y, ...)` | Paired coordinates | `PathCollection` | `points.get_offsets()` |
| `ax.hist(values, bins=..., density=False)` | Numeric observations and bin definition | `(counts, edges, patches)` for one dataset with ordinary bar histogram | Counts and edges; bar heights |

Parameters shown are representative, not exhaustive. Read the function's local `help()` for the installed version. `plot` with mismatched one-dimensional x and y lengths raises `ValueError`; `scatter` also requires matching sizes. Some APIs broadcast inputs or support multidimensional arrays, so the plotting library is not a substitute for your narrower application contract.

### 6.1 Line — ordered trend

Use ordered steps or times on x. A line connects points in input order; it does not automatically sort them. For a time series, sort complete records by time before separating coordinates; never independently sort one column. `marker="o"` marks measured points, `linestyle="--"` changes the connecting line, and `linewidth` is measured in points. Do not connect unordered categories just because they are easy to plot.

### 6.2 Bar — categorical counts

A bar's height represents a count in this lesson. A zero baseline preserves meaningful length comparisons for nonnegative counts; a cropped baseline can exaggerate differences. Category labels should be unique for separate bars: repeated categorical x labels can map to the same x coordinate and overlap. Use explicit zero counts rather than silently dropping a category. `ax.bar_label(bars)` can annotate each bar directly; set enough vertical room.

### 6.3 Scatter — paired observations

A scatter plot places one marker per x/y observation. For example, token count versus latency can help inspect a relationship, but no causal conclusion follows from the plot alone. `s` is marker area in typographic points squared (not a radius), `alpha` controls opacity, and repeated points may overlap. Preserve pairing between x and y. If input is missing, use a documented reject/skip policy and report the number excluded; do not turn unknown latency into zero.

### 6.4 Histogram — numerical distribution

A histogram groups observations into numerical intervals, not named categories. With `density=False` and no weights, heights count observations per bin. For values `[1, 2, 2, 3, 9, 10]` and edges `[0, 3, 6, 10]`:

| Interval | Values | Count |
|---|---|---:|
| `[0, 3)` | 1, 2, 2 | 3 |
| `[3, 6)` | 3 | 1 |
| `[6, 10]` | 9, 10 | 2 |
| Total | Six values | 6 |

All but the final bin include the left boundary and exclude the right; the final bin includes its right endpoint. Values outside explicit edges are not counted. A frequency histogram with unequal-width bins can be visually misleading because width changes the area; here we use it only to demonstrate explicit edges and label counts. Use equal-width bins for simple comparison, or understand density normalization and unequal widths in the next lesson. With `density=True`, the total area is normalized to one for a valid nonempty distribution, not necessarily the sum of heights. Do not label a density axis as count. Empty datasets require a clear missing-data policy, not invented observations.

## 7. Styling, layout, size and display

### 7.1 Controls at the correct level

| Control | Example | Purpose / caution |
|---|---|---|
| Figure title | `fig.suptitle("Quality overview")` | Overall context; separate from panel titles. |
| Panel title | `ax.set_title("Accepted records")` | Identify metric and group. |
| Axis labels | `ax.set_xlabel("Step")`, `ax.set_ylabel("Latency (ms)")` | Units and meaning; a tick is not a label. |
| Legend | `ax.legend()` after labelled artists | Identifies series; avoid unnecessary repetition. |
| Grid | `ax.grid(True, axis="y", alpha=0.25)` | Helps read values; do not obscure data. |
| Limits | `ax.set_ylim(0, 10)` | Intentional view; never silently hide anomalous data. |
| Scale | `ax.set_yscale("linear")` | Use log only with suitable data and disclosed meaning. |
| Line styling | `color`, `marker`, `linestyle`, `linewidth` | Redundant encodings reduce dependence on color. |
| Layout | `layout="constrained"` at figure creation | Allows layout engine to adjust panels, labels and legends. |
| Shared axis | `plt.subplots(2, 1, sharex=True)` | Useful only when coordinates have comparable meaning. |

`layout="constrained"` is a useful default for multi-panel charts; do not combine it casually with `fig.tight_layout()` (calling tight layout turns off constrained layout). Layout engines cannot guarantee readability for arbitrarily small figures. Inspect the output at intended display size. `matplotlib.rc_context({...})` temporarily scopes most rcParams changes, e.g. font size; avoid mutating global style inside a library function. Backend selection is not restored by `rc_context`. `plt.style.use` changes session defaults; prefer local settings or a style context for isolated reports. Use accessible contrasts and symbols/hatching/direct labels in addition to color. Keep exact values available in a table or text description when possible.

### 7.2 Physical size and resolution

`figsize=(6, 4)` means six inches by four inches, not pixels. `dpi=150` means 150 dots per inch for raster export. Without a tight bounding box or other cropping, the intended pixel dimensions are:

- Width = 6 × 150 = 900 pixels.
- Height = 4 × 150 = 600 pixels.
- Pixels = 540,000. One hypothetical RGBA buffer at four bytes per pixel requires 2,160,000 bytes (~2.06 MiB). This is only a buffer estimate, not a total memory measurement or compressed PNG file size.

Doubling DPI doubles each dimension and quadruples the pixel count at the same size. Larger figures/DPI increase render cost. Use a suitable size first, then suitable DPI. `bbox_inches="tight"` can change actual exported pixel dimensions. Font sizes are usually in points (1/72 inch). Increasing DPI improves sampling but does not make poorly sized text larger relative to a figure.

| Output | Characteristics | Typical use |
|---|---|---|
| PNG | Raster, fixed resolution, widely supported | Notebook snapshots, reports, CI artifacts |
| SVG | Vector primitives scale well; may contain rasterized artists or embedded images | Scalable diagrams/reports |
| PDF | Can contain vector and raster content | Print/publishing workflows (awareness only) |

Use matching extensions and `format`; supported formats depend on backend/output support. `fig.savefig` with a filename can overwrite an existing file; use a private new directory or exclusive binary stream. Do not treat SVG as a sanitized format for untrusted viewers, and do not assume removing visible labels removes all sensitive content. Plot only approved aggregates and review exported metadata and data exposure.

### 7.3 Display behavior and resource lifecycle

Interactive desktop backend + `plt.show()` can display a window and block until it closes (depending on interactive mode and `block`). With `Agg`, use saving rather than `show()`. Notebook inline rendering typically creates a static display at cell end; display is not persistent artifact storage or proof of clean execution. Save before a blocking `plt.show()` if you also need a file; blocking show ordinarily closes and unregisters pyplot figures. To save a retained explicit Figure reference, the object may still exist after unregistering, but saving first is simpler. `plt.show()` applies to open pyplot-managed figures, not just one Axes.

```text
create figure → populate artists → draw/save/display → close owned figure
                      │                  │
                      └── ordinary error ┴── finally: close → propagate error
```

`plt.close(fig)` removes pyplot's registry reference and closes the associated window if any. Other references (e.g. `fig`, `ax`, returned artists) may still keep objects alive; closing does not guarantee immediate release of all memory or reduced process RSS. Use a fresh figure for independent batch reports, or deliberately clear and reuse a small fixed figure. Clean up even when file writing fails. No Python cleanup guarantees execution after abrupt termination or power loss.

## 8. Demonstration D3 — Multi-panel chart gallery and safe export

Create `gallery.py` in a new private scratch directory. It builds all four types, inspects artist data, and creates a dedicated new `gallery-output` directory. Run once; if you repeat it in the same directory, it deliberately raises `FileExistsError` rather than overwrite. Keep the files for visual inspection, then remove only your authorized scratch directory when finished. Partial output after an ordinary failure is not a successful report; the script propagates exceptions. It is not a transactional report publisher.

```python
from pathlib import Path
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

with matplotlib.rc_context({"font.size": 10, "savefig.bbox": None}):
    fig, axs = plt.subplots(2, 2, figsize=(9, 7), layout="constrained")
    try:
        trend, = axs[0, 0].plot([1, 2, 3], [2, 4, 3], marker="o",
                                linestyle="-", label="Accepted")
        axs[0, 0].set(title="By processing step", xlabel="Step",
                      ylabel="Records (count)")
        axs[0, 0].set_xticks([1, 2, 3])
        axs[0, 0].set_ylim(0, 5)
        axs[0, 0].legend()

        bars = axs[0, 1].bar(["Accepted", "Rejected"], [4, 1],
                             color=["#3274a1", "#e1812c"], edgecolor="black")
        bars.patches[1].set_hatch("//")
        axs[0, 1].set(title="Batch outcomes", ylabel="Records (count)")
        axs[0, 1].set_ylim(0, 5)
        axs[0, 1].bar_label(bars)

        points = axs[1, 0].scatter([100, 200, 300, 400], [20, 32, 27, 45],
                                   s=40, marker="D", alpha=0.8)
        axs[1, 0].set(title="Request measurements", xlabel="Input tokens (count)",
                      ylabel="Latency (ms)")

        counts, edges, patches = axs[1, 1].hist([1, 2, 2, 3, 9, 10],
                                                bins=[0, 3, 6, 10], density=False,
                                                edgecolor="black")
        axs[1, 1].set(title="Latency frequency (n=6)", xlabel="Latency (ms)",
                      ylabel="Observations (count)")
        axs[1, 1].set_xticks(edges)
        axs[1, 1].set_ylim(0, 4)

        for ax in axs.flat:
            ax.set_axisbelow(True)
            ax.grid(True, axis="y", alpha=0.25)
        fig.suptitle("Four synthetic examples — separate fixtures")
        print("Line:", trend.get_ydata().tolist())
        print("Bars:", [int(p.get_height()) for p in bars.patches])
        print("Scatter:", points.get_offsets().tolist())
        print("Histogram:", counts.tolist(), "edges:", edges.tolist())
        print("Histogram bar heights:", [p.get_height() for p in patches])
        output = Path("gallery-output")
        output.mkdir(exist_ok=False)
        for fmt in ("png", "svg"):
            with (output / f"gallery.{fmt}").open("xb") as file:
                fig.savefig(file, format=fmt, dpi=150, bbox_inches=None)
        print("Saved PNG and SVG")
    finally:
        plt.close(fig)
print("Registered figures:", len(plt.get_fignums()))
```

Run `python gallery.py`. Expected values (numeric representations may differ):

```text
Line: [2, 4, 3]
Bars: [4, 1]
Scatter: [[100.0, 20.0], [200.0, 32.0], [300.0, 27.0], [400.0, 45.0]]
Histogram: [3.0, 1.0, 2.0] edges: [0.0, 3.0, 6.0, 10.0]
Histogram bar heights: [3.0, 1.0, 2.0]
Saved PNG and SVG
Registered figures: 0
```

The PNG is expected to be 1350 × 1050 pixels under the specified size and DPI. The SVG uses scalable drawing primitives. Open both with a trusted local viewer. Confirm the histogram bins are visibly different widths and read their heights as counts; the four panels are separate illustrative datasets, not a single joined population. Reject unreadable text or a misplaced label. Do not rely on appearance alone: compare every series with the printed values and the fixture.

**Guided variation:** change the figure size to `(8, 6)` and DPI to 100 in a fresh run. Predict 800 × 600 pixels. Change one histogram bin edge and manually compute new counts before running. Change the line marker to a square. Record which modifications affect data representation and which only change presentation.

## 9. Demonstration D4 — A bounded, testable plotting component

Real reports should have explicit contracts. Do not call plotting functions directly on arbitrary raw data. Separate summary calculation from visual representation and export. This narrow teaching component models the later reproducible data-quality notebook project, without implementing its CSV ingestion, notebook automation or full project architecture.

### 9.1 Requirements and data contract

| Field | Contract |
|---|---|
| `accepted`, `rejected` | Exact built-in integers (not bool), each 0–1000, total ≤1000; synthetic counts only |
| `total` | Sum of accepted and rejected |
| `reject_rate` | Rejected/total for total > 0; `None` for empty batch |
| Chart | Two bars labelled Accepted and Rejected; exact heights; y baseline zero; title, units and rate context |
| Output | PNG written exclusively to a path chosen by the caller in a new private directory |
| Failures | Invalid type/range → `ValueError`; existing file → `FileExistsError`; other I/O/render failures propagate |
| Ownership | Builder owns a newly created figure until successful return; caller then owns it and must close it |

Example: accepted=4, rejected=1 → total=5, rate=1/5=0.2=20.0%. For 0 and 0, the rate is undefined, not 0%. For 0 and 5 it is 100%; for 5 and 0 it is 0%. A zero-height bar is a valid zero count; missing data is a different condition.

```text
validated count inputs → summarize (pure calculation) → build_quality_figure
                       → explicit Figure/Axes/Artists → save_new_png
                       → caller closes figure
```

### 9.2 Implementation

Save as `quality_figure.py`. This is a runnable guided implementation, not an independent assessment solution. The module does not select a backend; the script/test entry point does that. `try/finally` protects ownership transfer on ordinary failures after `plt.subplots` has returned successfully. The file output helper assumes a private controlled destination; it does not claim protection against adversarial filesystem races or atomic publication.

```python
from pathlib import Path
import matplotlib.pyplot as plt


def summarize(accepted, rejected):
    """Return validated metrics for a small synthetic batch."""
    for value in (accepted, rejected):
        if type(value) is not int or not 0 <= value <= 1000:
            raise ValueError("counts must be integers from 0 to 1000")
    total = accepted + rejected
    if total > 1000:
        raise ValueError("total exceeds lab limit of 1000")
    return {"accepted": accepted, "rejected": rejected, "total": total,
            "reject_rate": rejected / total if total else None}


def build_quality_figure(accepted, rejected):
    """Return (fig, ax, bars); caller owns figure on success."""
    metrics = summarize(accepted, rejected)
    fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
    transferred = False
    try:
        bars = ax.bar(["Accepted", "Rejected"], [accepted, rejected],
                      color=["#3274a1", "#e1812c"], edgecolor="black")
        bars.patches[1].set_hatch("//")
        rate = metrics["reject_rate"]
        rate_text = "undefined (empty batch)" if rate is None else f"{rate:.1%}"
        ax.set_title(f"Batch quality (n={metrics['total']})\nReject rate: {rate_text}")
        ax.set_ylabel("Records (count)")
        ax.set_ylim(0, max(1, accepted, rejected) * 1.25)
        ax.set_axisbelow(True)
        ax.grid(True, axis="y", alpha=0.25)
        ax.bar_label(bars, fmt="%d", padding=3)
        transferred = True
        return fig, ax, bars
    finally:
        if not transferred:
            plt.close(fig)


def save_new_png(fig, path):
    """Write to a new authorized PNG path; never overwrite an existing file."""
    path = Path(path)
    if path.suffix.lower() != ".png":
        raise ValueError("expected a .png output path")
    with path.open("xb") as file:
        fig.savefig(file, format="png", dpi=150, bbox_inches=None)
```

The `type(value) is not int` check deliberately excludes `True` and `False`, which are subclasses of `int`. This lab contract is narrower than the range of numeric types Matplotlib supports. Validation is before allocating the figure. If a render fails after exclusive creation, a partial file may remain; treat that run as failed and use a new directory after diagnosis. Do not automatically delete or overwrite arbitrary paths. A production publisher would stage and validate outputs, then publish under a documented no-clobber or replacement policy; see Module 07 and later production modules.

Save as `run_quality.py`:

```python
from pathlib import Path
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from quality_figure import build_quality_figure, save_new_png, summarize

print(summarize(4, 1))
output = Path("quality-output")
output.mkdir(exist_ok=False)
fig, ax, bars = build_quality_figure(4, 1)
try:
    save_new_png(fig, output / "quality.png")
    print("Saved quality-output/quality.png")
finally:
    plt.close(fig)
print("Registered figures:", len(plt.get_fignums()))
```

Expected: `{'accepted': 4, 'rejected': 1, 'total': 5, 'reject_rate': 0.2}`, a saved image with bar heights 4 and 1 and title `Batch quality (n=5)` / `Reject rate: 20.0%`, then zero registered figures. Run in a fresh scratch directory with `python run_quality.py`. With a default non-tight export bounding box the image is 900 × 600 pixels. The plotting function can later be called by a notebook or a batch report. Avoid global backend changes in the reusable module.

## 10. Demonstration D5 — Verification and failure injection

A visually attractive chart can encode wrong data. Test metric calculations first, then inspect artist properties and decode exports. These tests use Python's `unittest`, which does not disappear under `python -O`. They also use Pillow (a dependency of Matplotlib in the selected environment) to decode PNG output. The `mock` usage below is a small preview of Module 09: `patch.object` temporarily replaces the named method with a controlled exception to verify the cleanup path. It does not replace actual rendering in the positive tests.

Save as `test_quality_figure.py` beside `quality_figure.py`:

```python
import math
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest
from unittest.mock import patch

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.axes import Axes
from PIL import Image
from quality_figure import build_quality_figure, save_new_png, summarize


class QualityFigureTests(unittest.TestCase):
    def test_mixed_metrics(self):
        self.assertEqual(summarize(4, 1), {"accepted": 4, "rejected": 1,
                         "total": 5, "reject_rate": 0.2})

    def test_boundary_metrics(self):
        self.assertIsNone(summarize(0, 0)["reject_rate"])
        self.assertEqual(summarize(1000, 0)["reject_rate"], 0.0)
        self.assertEqual(summarize(0, 1000)["reject_rate"], 1.0)
        self.assertTrue(math.isclose(summarize(2, 1)["reject_rate"], 1 / 3))

    def test_bad_input_no_figure(self):
        before = plt.get_fignums()
        for values in [(-1, 1), (1, -1), (True, 0), (0, False), (1.0, 2),
                       ("4", 1), (None, 1), (1001, 0), (600, 401),
                       (float("nan"), 0), (0, float("inf"))]:
            with self.subTest(values=values):
                with self.assertRaises(ValueError):
                    build_quality_figure(*values)
                self.assertEqual(plt.get_fignums(), before)

    def test_artist_data_and_units(self):
        fig, ax, bars = build_quality_figure(4, 1)
        try:
            fig.canvas.draw()
            self.assertIs(ax.figure, fig)
            self.assertEqual(len(fig.axes), 1)
            self.assertEqual([p.get_height() for p in bars.patches], [4, 1])
            self.assertEqual([t.get_text() for t in ax.get_xticklabels()],
                             ["Accepted", "Rejected"])
            self.assertEqual(ax.get_ylabel(), "Records (count)")
            self.assertIn("20.0%", ax.get_title())
            self.assertEqual(ax.get_ylim()[0], 0)
        finally:
            plt.close(fig)

    def test_empty_chart(self):
        fig, ax, bars = build_quality_figure(0, 0)
        try:
            self.assertEqual([p.get_height() for p in bars.patches], [0, 0])
            self.assertIn("undefined (empty batch)", ax.get_title())
            self.assertGreater(ax.get_ylim()[1], 0)
        finally:
            plt.close(fig)

    def test_png_and_no_overwrite(self):
        fig, ax, bars = build_quality_figure(4, 1)
        try:
            with TemporaryDirectory() as folder:
                path = Path(folder) / "quality.png"
                with matplotlib.rc_context({"savefig.bbox": None}):
                    save_new_png(fig, path)
                with Image.open(path) as image:
                    image.load()  # Decode pixels, not only the file header.
                    self.assertEqual(image.format, "PNG")
                    self.assertEqual(image.size, (900, 600))
                before = path.read_bytes()
                with self.assertRaises(FileExistsError):
                    save_new_png(fig, path)
                self.assertEqual(path.read_bytes(), before)
        finally:
            plt.close(fig)

    def test_invalid_suffix_and_missing_directory(self):
        fig, ax, bars = build_quality_figure(4, 1)
        try:
            with TemporaryDirectory() as folder:
                with self.assertRaises(ValueError):
                    save_new_png(fig, Path(folder) / "quality.txt")
                with self.assertRaises(FileNotFoundError):
                    save_new_png(fig, Path(folder) / "missing" / "quality.png")
        finally:
            plt.close(fig)

    def test_construction_failure_closes_owned_figure(self):
        unrelated = plt.figure()
        try:
            before = plt.get_fignums()
            with patch.object(Axes, "bar", side_effect=RuntimeError("synthetic")):
                with self.assertRaisesRegex(RuntimeError, "synthetic"):
                    build_quality_figure(4, 1)
            self.assertEqual(plt.get_fignums(), before)
        finally:
            plt.close(unrelated)

    def test_caller_cleanup_on_save_failure(self):
        before = plt.get_fignums()
        with TemporaryDirectory() as folder:
            with self.assertRaises(FileNotFoundError):
                fig, ax, bars = build_quality_figure(4, 1)
                try:
                    save_new_png(fig, Path(folder) / "missing" / "quality.png")
                finally:
                    plt.close(fig)
        self.assertEqual(plt.get_fignums(), before)

    def test_repeated_build_and_close(self):
        before = plt.get_fignums()
        for _ in range(5):
            fig, ax, bars = build_quality_figure(4, 1)
            plt.close(fig)
        self.assertEqual(plt.get_fignums(), before)


if __name__ == "__main__":
    unittest.main()
```

Commands: `python -m unittest -v test_quality_figure` and `python -O -m unittest -v test_quality_figure`. Expected: 10 named tests complete with `OK` in each mode. Exact timing depends on the environment. An unexpected failure must remain visible. The PNG dimensions assume a default non-tight export bounding box; the test explicitly scopes this setting. Exact pixel equality is not a portable promise because versions, fonts, styles, renderers and metadata can differ. Test semantic content and explicit dimensions first; visual review checks legibility. If a test fails, reproduce just that test, inspect input and object state, repair and rerun the entire suite. Do not weaken or delete tests to get a pass.

### 10.1 Test strategy

| Layer | Positive check | Negative/boundary check |
|---|---|---|
| Data contract | 4/1 gives total 5 and 20% | Reject boolean, strings, nonfinite values, over-budget total; empty rate undefined |
| Artists | Exact labels, two heights, parent figure | Incorrect values/labels must fail even if rendering succeeds |
| File | Decode PNG and check dimensions | Existing file stays unchanged; missing directory and suffix fail |
| Lifecycle | Repeated creation leaves registry unchanged | Inject construction error and save failure; unrelated figure remains open |
| Visual | Inspect title, scale, contrast and tick labels | Check clipping, ambiguous legends and unreadable text |
| Reproducibility | Fresh process, fixed fixture and recorded dependencies | Do not assume equal file hashes between different environments |

To verify test effectiveness, in a **copy** of the scratch code, reverse only the two bar heights passed to `ax.bar`. Predict which test fails. Run the suite and record the actual failure, then restore the copy and verify all tests pass. This is a deliberate logic defect, not a change to the canonical lesson. Do not alter the tests or expected values.

## 11. Engineering considerations and debugging

### 11.1 Performance and memory

For n one-dimensional paired observations, validation and preparation require a pass over n values (O(n) time). Arrays and artist data may retain O(n) values and allocate copies; do not assume zero-copy. A scatter collection can group many markers into one artist, while a bar plot typically creates one rectangle per category. Artist count, layout, text and rendering complexity affect cost; no universal end-to-end runtime bound is promised. A histogram's cost depends on binning algorithm, edges, weights and data representation; the simple manual fixed-bin exercise can scan n values with b bins in O(n·b), O(b) counters, while library implementations may be more efficient. Rendering also needs buffers based on pixel dimensions, roughly O(width × height) for a raster surface; vector output can grow with drawable element count. These are models, not measured peak memory. Do not plot millions of records blindly. Aggregate or sample under a documented analytical policy, cap points and panels, and measure in Module 21 before performance claims.

### 11.2 Troubleshooting table

| Symptom | Investigate | Correct and verify |
|---|---|---|
| `ModuleNotFoundError` | Compare `sys.executable`, `python -m pip show matplotlib` | Install only in the intended isolated environment. |
| Blank figure or no window | Backend, figure ownership, `show` order, save destination | Use headless `Agg` plus `fig.savefig`; inspect the explicit figure. |
| Chart on wrong panel | Implicit current Axes or stale notebook state | Use `ax` references; test parent and series values. |
| `ValueError` for x/y shape | Compare lengths and record pairing | Validate before plotting; never silently truncate with `zip`. |
| Duplicate bars overlap | Repeated categorical x names | Reject duplicates or explicitly aggregate by contract. |
| Incorrect histogram count | Check edges, excluded observations, weights/density | Recalculate manually; account for out-of-range and invalid data. |
| Misleading scale | Check `get_xlim`, `get_ylim`, axis labels and log domain | Restore appropriate scale and disclose range. |
| Clipped/overlapping labels | Check figure size, layout, font sizes | Increase size, shorten labels without losing meaning, redraw and inspect. |
| Empty or overwritten file | Verify destination, export order, exception status | Exclusive output, explicit format, decode output; never mistake partial output for success. |
| Many-open-figures warning | Check `plt.get_fignums()` before/after batch | Close each owned figure in `finally`; check references. |
| Different outputs across systems | Compare versions, fonts, backend, styles, input, figure size | Record differences and test semantics; do not assume byte-identical output. |

## 12. Practice: guided and independent work

All exercises use the same local environment, synthetic fixtures and resource budget in Section 2. Do not create additional curriculum-tree entries. Use temporary scratch scripts and private new output directories. For every exercise, document requirements, predicted values, actual commands/results, and cleanup. No independent implementation solutions are supplied; use hints only after attempting.

### G1 — Trace and modify the first figure (guided, beginner)

**Purpose/prerequisites:** Figure/Axes/Axis, lists, tuple unpacking, basic arithmetic (Sections 3–5). **Input:** x `[1,2,3,4]`, y `[2,4,3,5]` (ordered nonnegative counts, equal lengths, max 1000). **Output:** one labelled line with four markers, limits showing all values, PNG in a private new directory. **Tasks:** type D1 from memory, add the fourth observation, predict the line values and count, set the final y limit to greater than 5 with headroom, and compare a data-coordinate annotation with `ax.transAxes`. Inspect the line artist. In a separate temporary test intentionally mismatch x/y lengths, catch only the expected `ValueError` in the test and ensure `finally` runs. **Hint:** use `len`, `get_ydata`, `get_fignums`. **Acceptance:** exact four points, labels, no cropped values, valid PNG if exported, no registered figure growth, negative case visibly fails. Explain how bounds alter position without changing values. Budget O(n) input storage plus one raster surface; close owned figure on all ordinary failure paths.

### G2 — Verify bin boundaries (guided, intermediate)

**Purpose/prerequisites:** histogram mechanics and manual counting (Section 6.4). **Input:** `[0, 2, 3, 5, 6, 9, 10]`, edges `[0, 3, 6, 10]`. **Output:** count list, edge list and one labelled histogram. **Predict:** 2, 2, 3 counts; total 7. **Tasks:** reproduce the histogram portion of D3, check counts and patch heights; then add -1 and 11 as out-of-range examples. Predict that seven values are counted and two excluded; write that reconciliation rather than treating the histogram as all nine. Try an empty fixture and explain why zero counts are not evidence of a valid distribution; reject an empty dataset if the analysis contract requires observations. **Hint:** manually use half-open ranges except the last. **Acceptance:** exact counts, accounted exclusions, axis units, separate invalid/empty policy, cleanup. Limit to ten observations here; no large-data benchmarking.

### I1 — Two explicit panels (independent, beginner/intermediate)

**Purpose/prerequisites:** Sections 4–7, functions and collections. **Problem:** build a side-by-side report of ordered processed-record counts and batch outcomes, using explicit Axes only after creation. **Input schema:** four ordered integer steps `[1,2,3,4]`, nonnegative integer processed counts `[6,8,7,9]`, unique categories `Accepted`, `Rejected` with counts `[8,1]`. The first series is a separate example, not a cumulative series; the category counts represent the final step only. **Output:** a 1×2 figure, shared overall title, correct independent labels, zero baseline for bars, PNG and SVG in a newly created private directory. **Requirements:** validate lengths, ordered steps, duplicate labels and count range (0–1000); reject bool; final-step category total must equal final processed count; no reliance on pyplot current Axes. **Decompose:** define validation, build panels, configure and export, close. **Hints (graduated):** (1) draw the object tree; (2) consider `plt.subplots(1,2)` and two references; (3) inspect `line.get_ydata()` and rectangle heights. **Tests:** expected `[6,8,7,9]`, `[8,1]`; all-zero valid fixture; mismatched lengths, duplicate labels, incorrect final reconciliation, negative count, over-budget input; attempted overwrite leaves old file unchanged; save failure leaves registry unchanged. **Evidence:** input, both exports, value comparisons, negative-test results, explanation of ownership. **Acceptance:** every check passes and you can explain why the line and bars use different semantics. Resource limits: two panels and no more than 1,000 total observations; do not silently recover invalid input.

### I2 — Latency inspection (independent, intermediate)

**Purpose/prerequisites:** scatter pairing, histogram edges, finite-number validation, arithmetic and tests. **Input:** requests with `(tokens, latency_ms)` pairs `(100,10)`, `(200,20)`, `(200,30)`, `(400,50)`, `(500,60)`. Each tokens value is an exact nonnegative int ≤1000, each latency an int or float (not bool), finite, in [0,60]. Max 1000 pairs, reject empty input. **Question:** inspect latency distribution and token/latency relationship without claiming causality. **Output:** two panels, scatter with five coordinates; histogram edges `[0,20,40,60]`, counts `[1,2,2]`; total 5. Include units, sample size and text stating that the dataset is synthetic. **Requirements:** preserve order/pairing, reject malformed pairs, `NaN`, infinity, negative latency or outside-range observations rather than silently drop. **Decompose:** validate pairs, extract paired lists, manually compute expected bins, plot, inspect artists, save, close. **Hints:** (1) `math.isfinite` for bounded numeric inputs; (2) remember the final bin includes 60; (3) compare offsets with the original pairs. **Tests:** valid five pairs, single pair at 60, duplicate token count preserved, empty/malformed input, mismatched pair length, out-of-range input, save failure. **Acceptance:** all five values accounted for, no unexplained excluded data or mistaken causal interpretation, source data unchanged, PNG decodes, cleanup verified. Write a short complexity model in n and bin count; no performance claims without measurement.

### I3 — Debug misleading code (independent, intermediate)

**Problem:** review this deliberately flawed fragment (not a complete runnable program). It is meant to describe the same 4 accepted/1 rejected batch as D4:

```text
plt.bar(["Accepted", "Rejected"], [1, 4])
plt.ylim(1, 5)
plt.title("Quality: 0% rejected")
plt.show()
plt.savefig("quality.png")
```

**Requirements:** identify at least five independent problems involving source values, axis baseline, metric, implicit state, save order, output overwrite or cleanup. Implement a corrected standalone script using the same data contract and prove it with numeric checks. **Inputs/outputs:** fixture `(4,1)` and zero batch `(0,0)`; correct labels, rate 20% and undefined respectively; safe PNG. **Hint:** compare each line with Sections 5, 7 and 9; do not copy D4 verbatim. **Tests:** known-answer values, invalid inputs, duplicate destination, injected failure or missing directory; inspect rendered result. **Acceptance:** numeric and visual checks agree; no figure leak; explain why a plot can be technically renderable and analytically false. Same bounded workspace and cleanup rules apply.

### I4 — Mini-project: reusable data-quality plot (independent, advanced within scope)

**Purpose:** transfer the lesson to the later module project without completing the notebook. **Prerequisites:** all prior sections, Modules 06, 07 and 08/09 bridges. **Problem:** create a pure summary function from a list of synthetic status strings, a plotting function accepting explicit summary data, and a separate entry point that renders a two-panel figure: outcome counts and per-batch reject rates. **Contract:** input list of 1–5 batches, each a list of at most 200 exact strings, only `accepted` or `rejected`, no hidden default; batch size zero allowed. Reject invalid tokens; aggregate totals must reconcile. Undefined rate in an empty batch must be visibly annotated as missing and not represented as zero. Rates use a consistent 0–100% scale; counts use counts. **Example:** batches `[ ["accepted","accepted","accepted","accepted","rejected"], [], ["rejected","rejected"] ]` → per-batch accepted/rejected `(4,1),(0,0),(0,2)` and rates `20%, undefined, 100%`; total accepted=4, rejected=3, records=7; aggregate rate=3/7 (~42.86%), not the unweighted mean of the two defined batch rates. **Output:** labelled static PNG, summary table printed or separately recorded, tests and a short note on missing-rate policy. **Requirements:** no extra framework, no globals for data, no mutation of input; a caller owns the returned figure; export no-clobber; no unsupported claim of production readiness. **Hints:** (1) define the summary contract before plotting; (2) separate count aggregation from figure construction; (3) explicitly represent an empty batch with missing rate and labelled position rather than an invented zero. **Tests:** mixed fixture, all valid, all rejected, empty batch, all-empty batches, invalid token, too many batches/records, no figure leak on bad input and export failure, artist data matches table, visual inspection. **Acceptance:** all exact totals reconcile, rates are correct to documented tolerance, missingness is visible, output is readable, independent rerun in fresh process works. **Resource model:** O(records) summary computation and O(batches) summary state; plotting at most two panels within pixel budget. **Deliverables:** scratch scripts, test output, PNG, evidence record and a two-minute independent explanation; no extra canonical files. Do not proceed to full notebook integration here.

## 13. Industry applications and trade-offs

| Area | Example reuse of this model | Engineering caution |
|---|---|---|
| Data engineering | Data-quality counts and reject-rate report | Reconcile accepted/rejected totals; define denominators and missingness. |
| Backend / SRE | Visualize synthetic latency and request/error counts | Record units, aggregation windows and measurement definitions; don't infer outages from a toy fixture. |
| ML engineering | Training/validation curves on explicit panels | Record model run, split, step and metric definition; curves alone do not prove generalization. |
| MLOps | Export an evaluation report from a batch job | Headless rendering, clean environment, deterministic inputs, controlled artifact paths. |
| GenAI / agent engineering | Plot token usage, evaluation pass counts and latency | Token units, model/run identity, denominators; do not expose prompts or private traces. |
| AI infrastructure | Compare memory/throughput measurements | Equal scales and comparable conditions; performance evidence belongs to later modules. |

Matplotlib is well suited to precise static figures and script-based reports. Interactive dashboards need different interaction and serving requirements; do not use a plotting script as an enterprise monitoring system. Choose simple functions and explicit objects rather than premature framework complexity. This lesson contributes directly to stage-level `03-data-quality-and-transformation-pipeline/` and `10-production-python-application/` as proposed roadmap reuse points. Other stage projects can use reports where applicable, but their actual acceptance contracts are not defined by this lesson.

## 14. Independent assessment and mastery gate

Answer without AI or documentation first. For implementation tasks, open docs only after an initial attempt. These questions do not replace the module practice-question file.

1. Draw a Figure containing two Axes and label both Axis objects on each Axes. Where does a line artist belong?
2. What does `plt.subplots(2, 1)` return by default? What changes with `squeeze=False`?
3. Why can `plt.title()` affect the wrong chart? How do you avoid that?
4. What is the difference between data coordinates and Axes coordinates? Explain why changing limits moves a data point but not an Axes-relative label.
5. Predict histogram counts for `[0, 1, 2, 4, 5]` with edges `[0, 2, 4, 5]`. Which bin contains 5?
6. Calculate pixel dimensions for 8 × 5 inches at 120 DPI. What happens to pixel count if DPI doubles? Why might actual export differ?
7. Explain the difference between renderer, canvas and backend. Why select `Agg` before importing pyplot in batch scripts?
8. Why is `close(fig)` not the same as deleting all objects or proving memory was freed immediately?
9. Why is a PNG that decodes successfully insufficient evidence that a report is correct?
10. Why must an empty batch's rejection rate not be reported as zero by default?
11. How can an exception during export leave a partial file? Who owns figure cleanup?
12. Review a chart that has no units, cropped bars and unverified data; propose a test strategy independent of its appearance.

**Assessment checks:** 1–4: accurate object model and state/coordinate reasoning; 5: exact bins and endpoint reasoning; 6: dimensional arithmetic and bounding-box awareness; 7–8: backend/lifecycle explanation; 9–12: data contract, resource ownership and evidence reasoning. For question 5 and 6 compute answers manually and then independently verify with a small script; do not treat this document as your completed assessment.

### 14.1 Completion criteria (learner-owned evidence)

These proposed lesson-level criteria supplement the stage's approved completion standards; they do not override them.

- [ ] Pass the entry diagnostic and explain Figure/Axes/Axis without notes.
- [ ] Run D1–D5 in the intended environment and record observed results; verify PNG and SVG readability, four chart values and histogram edges.
- [ ] Complete G1 and G2 and independently implement I1–I4 (no copying full solutions).
- [ ] Pass known-answer, invalid/boundary and lifecycle tests; show the deliberate bar-height defect fails a meaningful test and restored code passes.
- [ ] Demonstrate no-clobber file output and no leaked pyplot registry entries after ordinary failure.
- [ ] Answer at least 10 of 12 assessment questions correctly, including questions 1, 3, 5, 6, 8, 9 and 10 (all critical); remediate every missed critical question.
- [ ] Repeat one plotting task and one debugging task without AI after a day and after a week; record any failed checks and retry.

### 14.2 Evidence record (copy to your private learning notes)

| Field | Your observation |
|---|---|
| Lesson / version | |
| Date, OS, Python executable and version | |
| Matplotlib, NumPy, Pillow and resolved dependency snapshot | |
| Backend, relevant styles, figure size/DPI | |
| Synthetic fixture and expected counts/rates; file hash if applicable | |
| Command, expected output and actual output | |
| Test counts, failure details, corrected regression result | |
| Artist-value checks and image decode/visual review | |
| Figure registry before and after failure, safe output evidence | |
| Independent tasks completed; AI assistance disclosed | |
| Remaining gaps / remediation / status | |

Use statuses `not started`, `in progress`, `blocked`, or `passed with observed evidence`. Do not mark tests passed until run. A blocked critical check cannot be averaged away. If an AI tool generated or changed code, explain every change, verify the source data and write an independent known-answer test. Reject AI suggestions that merely remove failing tests, swallow exceptions, alter expected values, hide rejected rows or set the rate to zero for an empty batch. Reproduce failures without AI and defend the solution independently. Do not confuse completion of this document with your completion of its activities.

## 15. Next learning dependency

After meeting the lesson gate, proceed to `02-choosing-the-right-chart.md` (same subcategory) for the analytical reasoning behind selecting visual encodings. Later SC02 will connect plotting with notebook kernels, repeatable execution and tested modules. Keep this lesson's object ownership, validated data, explicit output and verification habits as reusable foundations.
