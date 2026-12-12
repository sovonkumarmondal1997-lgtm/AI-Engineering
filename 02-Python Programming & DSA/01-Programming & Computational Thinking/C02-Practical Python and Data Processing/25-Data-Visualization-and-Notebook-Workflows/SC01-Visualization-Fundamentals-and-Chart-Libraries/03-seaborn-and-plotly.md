# 03 — Seaborn and Plotly

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC01-Visualization-Fundamentals-and-Chart-Libraries/`  
**File position:** 77/88 in category; 03/14 in module  
**Level:** Beginner → intermediate → advanced foundational practice  
**Teaching baseline:** CPython 3.13; Matplotlib 3.10.8; Seaborn 0.13.2; Plotly 6.5.2; pandas 2.2.3; NumPy 2.3.5.  
**Suggested study time:** 4–5 hours including independent practice; adjust according to mastery.

## 1. Purpose, prerequisites and learning outcomes

File 01 taught you to manage a Matplotlib Figure and its Axes. File 02 taught you to select an honest visual representation according to an analytical question. This lesson introduces two higher-level plotting libraries that reduce the work required to map a table into a chart. Higher-level does not mean more correct: a single function may group, count, average or estimate uncertainty without making those steps obvious. You must be able to explain and verify that transformation.

Imagine that a data engineer must produce a weekly report and an ML engineer needs to investigate individual slow requests. A static report must have fixed axes and a clear caption. An interactive explorer should let an engineer inspect an observation, isolate a service, and zoom into a region. Both should show the same underlying measurements. Seaborn helps create the static statistical view; Plotly Express helps create an interactive view. Neither validates business meaning for you.

| Prerequisite | Where it belongs | Why it matters |
|---|---|---|
| Lists, dictionaries, functions, loops, sorting | C01 modules 02–05 | Validate, group and transform rows |
| Exception handling, explicit validation, cleanup | Module 06 | Reject bad input and release figures |
| Structured data, paths, safe output | Module 07 | Preserve fixture and output contracts |
| Imports and isolated Python environment | Bridge 08 | Install and identify dependencies |
| Known-answer tests | Bridge 09 | Test values and error paths |
| Mean, median, sample variance, random seeds | Module 14.13 | Understand estimates, spread and bootstrap |
| Figure, Axes, Axis, Artist and saving | [File 01](01-matplotlib-figure-and-axes-model.md) | Understand Seaborn's returned Axes |
| Chart selection, missingness and denominators | [File 02](02-choosing-the-right-chart.md) | Preserve analytical semantics |

Pandas is introduced only as a table interface for these libraries. Full tabular manipulation, advanced statistical inference, regression modelling, experiment design, business intelligence architecture, dashboard application frameworks, notebook automation and distributed telemetry are outside this lesson. Do not require those skills to complete this file.

### 1.1 Entry diagnostic — work without AI

1. Explain the distinction between Figure and Axes. Create and close a figure using explicit object references.
2. Choose a chart for each question: mean latency per service, latency distribution, request-size/latency relationship, and rejection rate across days. Expected: bar/dot, histogram, scatter, and ordered line with gaps.
3. Compute mean and median for `[100, 200, 400, 900]`: 400 and 300. Explain why a mean is not a count.
4. Calculate `1 / 4 * 100`. Why is `0 / 0` not a rejection rate of zero?
5. Explain why an integer field must reject `True` when the contract requires an actual integer. Demonstrate a `ValueError` under normal and optimized Python.
6. Identify your current interpreter with `sys.executable`. Explain why installing into a different interpreter does not fix an import error here.

If you cannot answer, revise the relevant dependency before proceeding. Completion of a prior lesson's design is not evidence of your own mastery.

### 1.2 Outcomes and study sequence

By the end, you should be able to create grouped scatter, bar, count, histogram, box and line views with Seaborn; explain the returned objects; produce Plotly Express figures with discrete encodings, hover fields, traces, legends and correct ordering; export and inspect both; distinguish group summaries, data spread and estimation uncertainty; verify equivalent measurements across renderers; and independently defend dependency, privacy, accessibility and resource decisions.

Study in this order: terminology → environment → manual fixture calculations → Seaborn → uncertainty → Plotly → exports → executable lab → tests → independent variants → mini-project → assessment. Predict each output before executing it.

## 2. Mental model: the data-to-visual pipeline

A **statistical graphic** communicates observations or summaries of observations. A **semantic mapping** assigns variables to visual properties, such as service to color and marker shape. A **renderer** transforms a figure specification into visible pixels, vectors or browser graphics. A **trace** in Plotly represents one series of marks with associated data and display settings. A **facet** splits data into comparable panels. An **estimator** calculates a summary, such as the mean, from a group. An **interval** is a range whose interpretation depends on how it was computed.

```text
Synthetic records → validation → table / explicit summary
                                      |
                  +-------------------+--------------------+
                  |                                        |
           Seaborn mapping                        Plotly Express mapping
        group / estimate / draw                   data / trace / layout
                  |                                        |
          Matplotlib Axes + Artists                 Plotly Figure specification
                  |                                        |
             backend renderer                     renderer + Plotly.js in browser
                  |                                        |
             PNG / SVG                           HTML / optional image export
                  +-------------------+--------------------+
                                      |
                         verify against the same oracle
```

Matplotlib is a general-purpose drawing and plotting library. Seaborn uses Matplotlib underneath; most axes-level functions add Matplotlib artists to an Axes and return that Axes. Plotly uses a different representation: a Python Figure with data, layout and optionally frames; a compatible renderer displays the specification, often using JavaScript. A Plotly Figure is not a Matplotlib Figure. You cannot pass `ax=` to Plotly Express and expect it to draw on a Matplotlib canvas. Likewise, `plt.close()` manages Matplotlib figures, not Plotly's JavaScript renderer or browser tabs.

### 2.1 Choose by responsibility, not popularity

| Requirement | Matplotlib | Seaborn | Plotly Express |
|---|---|---|---|
| Fine control of individual static artists | Direct | Via Matplotlib | Different figure model |
| Convenient grouping of tabular observations | Manual | Built in for many plots | Built-in visual grouping; aggregation depends on function |
| Means and uncertainty intervals | Explicit calculation normally | Several functions estimate automatically | Supply explicit summary/error values for many charts |
| Hover and interactive legend | Backend-dependent, not the typical static output | Inherits Matplotlib environment | Typical browser interaction |
| Static PNG | Native savefig | Via Matplotlib | Additional image export environment |
| Standalone interactive browser output | Not ordinary PNG/SVG | Not ordinary PNG/SVG | HTML with embedded or referenced JS |

There is no universal winner. Choose a small dependency set and a single source of truth for business metrics. A notebook investigation may use Plotly; a scheduled data-quality job may use Seaborn plus PNG. A simple line may need only Matplotlib. Avoid using both libraries just because they are installed.

## 3. Environment and installation

Create a private scratch directory named `visual-lab` outside the canonical curriculum tree. All examples use invented data, no downloads of example datasets, no API keys and no real customer logs. These are external libraries, not part of Python's standard library. Seaborn depends on Matplotlib, NumPy and pandas; Plotly Express also uses a tabular-data interface. Additional features can require other packages (e.g. SciPy for selected statistical methods, Kaleido for Plotly images). The chosen teaching versions are not a claim about the latest releases.

Create an isolated environment using your chosen Python 3.13 interpreter. On Windows, the launcher command may be `py -3.13 -m venv .venv`; on Linux/macOS use the appropriate `python3.13` executable.

```bash
python -m venv .venv
```

Activate with `source .venv/bin/activate` on POSIX shells, or `.venv\Scripts\Activate.ps1` on PowerShell if permitted. Activation is a convenience, not a requirement. If PowerShell policy disallows activation, invoke `.venv\Scripts\python.exe` directly rather than changing system policy. On POSIX, direct interpreter is `.venv/bin/python`.

Run the following commands with the chosen environment's interpreter (the installation step needs an approved package index or local wheel source):

```bash
python -m pip install seaborn==0.13.2 plotly==6.5.2 matplotlib==3.10.8 pandas==2.2.3 numpy==2.3.5
python -m pip check
python -c "import sys, seaborn, plotly, matplotlib, pandas, numpy; print(sys.executable); print(sys.version); print(seaborn.__version__, plotly.__version__, matplotlib.__version__, pandas.__version__, numpy.__version__)"
python -m pip freeze
```

Record the resulting environment rather than assuming that these five pins fix all transitive dependencies. `pip freeze` is an environment snapshot, not proof of cross-platform installability. Package compatibility also depends on Python minor version, wheels, compiled libraries, operating system, browser and renderer. A missing wheel or incompatible package should trigger a documented environment decision, not ad hoc global installs. If network access is unavailable, use approved local wheels or report the setup blocker. No network is required for the core plotting runs after installation.

For new code, use Seaborn's `errorbar=` API (introduced in 0.12), rather than the older `ci=` style; the latter is deprecated in current teaching baseline. Do not assume that examples written for Seaborn 0.11 or Plotly 5 use identical APIs. Check `help(sns.barplot)` and `help(px.scatter)` against your actual version. Avoid copying old `distplot` examples; use `histplot` or other purpose-specific functions.

## 4. Shared synthetic data and data contract

We reuse File 02's fixture exactly. Each row represents one attempted request. No record identifies a person. The question is not which service is universally faster; it is what these measured attempts show.

| ID | Day | Service | Outcome | Size (KiB) | Latency (ms) |
|---|---:|---|---|---:|---:|
| r1 | 1 | A | accepted | 1 | 100 |
| r2 | 1 | B | rejected | 2 | 200 |
| r3 | 2 | A | accepted | 2 | 200 |
| r4 | 2 | B | accepted | 3 | 300 |
| r5 | 4 | A | rejected | 4 | 400 |
| r6 | 4 | B | accepted | 5 | 500 |
| r7 | 5 | A | accepted | 6 | 900 |
| r8 | 5 | B | accepted | 7 | missing |

A pandas **DataFrame** is a two-dimensional table with labeled columns and row indexes. A column is typically represented by a Series. Long-form data places each observation in a row and each variable in a column. It is suitable for `data=frame, x='size_kib', y='latency_ms', hue='service'` because the column names have explicit meanings. In wide-form data, different series might occupy separate columns; conversion between long and wide can change grouping and meaning if performed carelessly. We use long-form only for this lab.

The minimal table operations required here are `pd.DataFrame(rows)`, selection of a named column, Boolean masks, `dropna(subset=[...])`, `copy()`, `astype(...)`, `groupby(...)` and `to_csv(...)`. A mask such as `frame['service'] == 'A'` contains one Boolean per row; `frame[mask]` selects matching rows. `dropna` only removes missing values from the specified columns. `copy()` gives the subsequent conversion a separate table rather than depending on view/copy behavior. None may become NaN in a numeric pandas column. `NaN` is not equal to itself; use `isna()` or an appropriate missingness check. Do not use `fillna(0)` for unknown latency.

### 4.1 Contract and deliberate limits

- A private, already-loaded list of 1–1,000 records; exact required columns; unique short ASCII alphanumeric IDs; day 1–5; service A/B; outcome accepted/rejected; integer size 0–1,000 KiB; integer latency 0–10,000 ms or `None`. Booleans are not accepted as measurements. No unbounded ingestion is implemented here.
- Validate all rows first. Latency-related charts use only measured rows; outcome charts use all attempts. A missing service's count is zero in this fixture's observed data, its rate and mean are undefined. Refuse to generate the latency report if no measurements remain. A separate SD example requires at least two measurements per service. These are instructional policies; a real report might publish a conspicuous unavailable panel instead.
- Missing day 3 is represented as a gap, not zero. We cannot tell whether no traffic occurred or data was missing from the collector. Do not infer completeness without upstream coverage evidence.
- Outputs go only to a new directory inside your private scratch workspace. Existing output is not overwritten. Partial output is possible if writing fails; do not treat a partial set as a valid report. No path traversal protection against malicious concurrent filesystem actors is claimed.

### 4.2 Manual oracle (expected values)

| Metric | A | B | All |
|---|---:|---:|---:|
| Attempts | 4 | 4 | 8 |
| Measured latency | 4 | 3 | 7 |
| Missing latency | 0 | 1 | 1 |
| Rejected | 1 | 1 | 2 |
| Rejection rate | 25% | 25% | 25% |
| Mean latency (ms) | 400 | 333.333… | 371.428… |
| Median measured latency (ms) | 300 | 300 | 300 |
| Sample SD (ms, rounded) | 355.90 | 152.75 | not required |

The seven scatter pairs are `(1,100), (2,200), (2,200), (3,300), (4,400), (5,500), (6,900)`. Two observations share exactly the same coordinates; rendering six distinct positions does not mean only six records were plotted. Annotate the overlap or isolate the groups. For the histogram, 250 ms bins beginning at 0 yield counts 3, 2, 1, 1 up through 1000, then zero in remaining bins. Daily rates are 50%, 0%, undefined, 50%, 0%.

A mean of means is not generally an overall mean: `(400 + 333.333…)/2 = 366.666…`, but the measured-observation mean is `(4×400 + 3×333.333…)/7 = 2600/7`. If you average percentages, decide whether the target is an equally weighted group average or a population rate based on all denominators. This remains true regardless of plotting library.

## 5. Seaborn: statistical visualization on Matplotlib

### 5.1 First call and axes-level API

Read this call as a sentence: from a table of measured attempts, map request size to horizontal position, latency to vertical position, service to both color and marker shape, and draw onto an already-owned Axes. The Axes belongs to the Figure created earlier.

```text
fig, ax = plt.subplots()
returned_ax = sns.scatterplot(data=measured, x='size_kib', y='latency_ms',
                              hue='service', style='service', ax=ax)
returned_ax is ax     → True for this supplied Axes
fig.savefig(...)     → render/export the Figure
plt.close(fig)       → remove pyplot's registration for the Figure
```

The snippet illustrates the call sequence; `measured` and imports are supplied in the complete lab below. `hue` is a variable mapped to color, `style` maps to marker shapes or line styles, and `size` maps a variable to marker area (or line width for applicable plots). A numeric hue may produce continuous colors rather than distinct groups; in this lab service names are strings and explicitly ordered. `hue_order` and `style_order` establish a stable group order; the palette is a mapping from each category to its color. Using shape as well as color makes comparisons more accessible. Do not overload one visual with every column.

### 5.2 Core functions and return contracts

| API | Question / behavior | Useful options and cautions |
|---|---|---|
| `sns.scatterplot` | Where are individual paired observations? | `hue`, `style`, `size`, `ax`; overlap can hide points |
| `sns.lineplot` | What ordered relationship/trend exists? | `estimator`, `errorbar`, `sort`, `units`; repeated x can be aggregated; do not connect absent periods |
| `sns.barplot` | What is an estimate per category? | `estimator='mean'`, `errorbar=None` or explicit interval; baseline zero; not a count |
| `sns.countplot` | How many rows fall in each category? | `hue`, `order`; count the right row grain, not distinct users |
| `sns.histplot` | How are values distributed across bins? | `bins`, `stat`, `common_norm`, `multiple`; common bins needed for fair group comparison |
| `sns.boxplot` | Where are the median, quartiles and spread? | `order`, `whis`; whiskers usually 1.5 IQR rule, not confidence intervals |
| `sns.stripplot` | What individual values lie behind a categorical summary? | `jitter`, `hue`; jitter is only a display displacement, not changed observations |
| `sns.heatmap` | How do values vary across a matrix? | `annot`, `mask`, `cmap`; annotate units and distinguish missing from zero |

These axes-level functions typically return a Matplotlib Axes. Use `ax.set(...)`, `ax.legend(...)`, `ax.get_figure()` and other Matplotlib methods for customization. A KDE estimates a smooth density; bandwidth and support can distort a small or bounded sample. A violin plot encodes a density estimate, not raw counts. Regression plots and correlation heatmaps must not be mistaken for causal inference. The core exercise does not need KDE or regression.

### 5.3 Figure-level functions and facets

`relplot(kind='scatter' or 'line')`, `displot(kind='hist')` and `catplot(kind='box' or 'bar')` manage one or more Axes, returning a FacetGrid rather than an individual Axes. They create their own Figure; passing `ax=` is not how you place their panels into an existing subplot. Choose axes-level functions for controlled multi-panel composition; choose figure-level functions for repeated panels with common scales.

For example, a call shaped like `sns.relplot(data=measured, x='size_kib', y='latency_ms', col='service', col_order=['A','B'])` splits observations into panels. Shared x/y scales support visual comparisons; if scales differ, explicitly label them. `grid.set_axis_labels(...)` and `grid.figure` give access to configuration and the owned Figure; use `grid.savefig(...)` or `grid.figure.savefig(...)` for export and `plt.close(grid.figure)` after use. This optional API exploration is not needed for the core executable lab.

### 5.4 Grouping, counts and histograms

`barplot` defaults to calculating a group estimate, whereas `countplot` counts observations. For service A's four latency values, the bar height for mean is 400 ms. The count bar for A is 4 attempts. The measured-latency count for B is 3 but the total attempt count is 4. A label such as “performance” does not identify which of those quantities was calculated.

A histogram groups values by intervals; `stat='count'` gives counts. With group comparisons, `common_bins=True` and an explicitly chosen bin sequence make categories comparable. With normalized histograms, `common_norm=True` can normalize across all observations rather than separately within each group; inspect the desired denominator, especially for unequal group sizes. A probability histogram represents fraction of observations per bin; a density histogram has total area one, not necessarily heights summing to one. Prefer counts for this tiny fixture. The last interval includes the rightmost boundary in the ordinary histogram convention.

## 6. Statistical estimation and uncertainty — do not confuse the meanings

### 6.1 The estimator

For group A, mean = `(100 + 200 + 400 + 900)/4 = 400`. The median is the midpoint of the two middle sorted values, `(200+400)/2=300`. For B, mean is `1000/3`, median 300. A bar based on `estimator='median'` would give both groups 300 even though their means differ. State what question the estimator answers before choosing it. Median is more robust to large extreme values; mean relates to totals and arithmetic averages. Neither conveys tail latency or user experience by itself.

### 6.2 Spread versus uncertainty

Sample standard deviation estimates spread around the sample mean: take squared deviations from the mean, sum, divide by `n-1`, then square-root. For A, squared deviations are 90,000, 40,000, 0, 250,000. Sum 380,000; divide by 3 gives 126,666.666…; square-root gives 355.9026 ms. For B the sample SD is 152.7525 ms. A bar with `errorbar='sd'` displays mean ± SD, not the minimum and maximum, not measurement error, and not a 95% confidence interval. An SD interval can extend below zero even for nonnegative data; that reflects the chosen descriptive summary, not evidence of negative latency.

A standard error (SE) describes estimated variability of an estimator under assumptions. For a mean of independent identically distributed observations with finite variance, estimated SE = sample SD / sqrt(n). Here A ≈ 177.95 ms, B ≈ 88.19 ms. Repeated requests may share a host, customer or time window, so independence is not automatic. Do not treat each log row as an independent experimental unit merely because it has an ID.

| Seaborn errorbar setting | Meaning | Caution |
|---|---|---|
| `None` | No interval drawn | Does not imply zero uncertainty |
| `'sd'` | One sample standard deviation either side of estimate by default | Describes spread, not estimator precision |
| `'se'` | One estimated standard error either side by default | For means, needs valid sampling assumptions for interpretation |
| `('pi', 50)` | Central empirical 50% percentile interval | Describes distribution; not automatically a future prediction interval |
| `('ci', 95)` | Bootstrap percentile interval for the estimator | Approximate inference; sampling design, estimator, size and dependence matter |
| Callable | Explicit interval function returning lower and upper bounds | Validate endpoints and explain statistical meaning |

Several Seaborn functions, including `barplot` and `lineplot`, default to a mean and a bootstrap confidence interval for repeated observations. The defaults are useful for exploration but may be inappropriate for a complete finite census, tiny sample, dependent requests, weighted data or an already aggregated table. Always specify `estimator` and `errorbar` deliberately. For a summary table, do not bootstrap the already summarized group mean as if it were raw observations.

### 6.3 Bootstrap, step by step

The ordinary nonparametric bootstrap of a mean resamples observations with replacement within a group. If A's original observations are `[100, 200, 400, 900]`, one possible resample is `[100, 100, 400, 900]`, mean 375. Another `[200, 200, 200, 400]`, mean 250. A third `[900, 900, 400, 200]`, mean 600. Repeat many times, collect the means, then use approximately the 2.5th and 97.5th percentiles for a 95% percentile interval. These three resamples are illustrative, not the actual library's generated sequence.

Set `n_boot=1000` and `seed=42` for the demonstration. A seed controls pseudo-random sampling, not the validity of the sample or a guarantee of identical results across library versions. A nominal 95% confidence procedure aims at 95% long-run coverage under its assumptions; it is not a statement that a realized frequentist interval has a 95% probability of containing a fixed true parameter. With three or four data points, skew, dependent observations and missing latency, the resulting interval has no reliable population-level interpretation here. Do not use overlap or non-overlap of these bars as a significance test. For dependent data, a clustered or block resampling design may be needed; methods for choosing such designs belong to later statistics/ML disciplines. The lab uses these intervals only to understand API behavior.

### 6.4 Repeated x values and missing time periods

Seaborn `lineplot` may aggregate multiple y values at the same x within a semantic group. Setting `estimator=None` disables aggregation; if connecting individual observations, choose ordering and `units` intentionally. `sort=True` is the default. For repeated x=2 in our measured fixture, both observed y=200; a mean line produces one point at (2,200) even though two records exist. The other x values are not dates; connecting them is an ordered size summary, not evidence of measurements at intermediate sizes. A missing day can disappear during missing-value processing and cause a line to bridge an unknown period. Do not rely on Seaborn to preserve all gaps; use an explicit domain and a renderer that demonstrably keeps missing values as breaks (as in our Plotly rate figure or File 02's Matplotlib approach).

## 7. Plotly Express: interactive figure specifications

### 7.1 Figure structure

Plotly Express (`import plotly.express as px`) is the concise, data-oriented interface to Plotly. It constructs a `plotly.graph_objects.Figure`. It is not Seaborn with a different backend. A simplified figure has:

```text
Figure
  data[0]: trace for A (x, y, marker, name, customdata, hovertemplate)
  data[1]: trace for B (x, y, marker, name, customdata, hovertemplate)
  layout: title, axes, labels, legend, template, hover mode
  frames: optional animation frames (not used here)
```

A trace is a collection of points, bars or other marks, not necessarily one observation. `px.scatter` produces one mark per supplied row and may split rows into traces using discrete color/symbol mappings. Numeric color generally creates a continuous color scale. `category_orders` sets an explicit category order, while `color_discrete_map` stabilizes color assignment even after a group is filtered away. `symbol` offers a second visual channel beyond color. `labels` changes axis and hover display names without changing the underlying DataFrame.

`fig.update_layout(...)` modifies layout configuration; `fig.update_traces(...)` changes trace attributes, optionally selecting particular traces; `fig.update_xaxes(...)` and `fig.update_yaxes(...)` modify axes. `fig.data`, `fig.layout`, and `fig.to_plotly_json()` allow you to inspect the specification. The JSON-like Python object may include arrays that need Plotly's serialization machinery, not a naive standard-library `json.dumps`. Plotly validates many figure properties, but the validity of those properties does not prove that the business metric is correct.

### 7.2 Choose Plotly functions consciously

| API | Typical behavior | Engineering consideration |
|---|---|---|
| `px.scatter` | Draw a mark per observation | Verify coordinate pairs per trace; use hover to identify duplicates |
| `px.line` | Connect supplied points within traces | Sort by x and group before plotting; no automatic reorder; make missing domain explicit |
| `px.bar` | Draw a bar mark per row | Preaggregate for one bar per service; repeated rows may stack/overlap; not automatically a mean |
| `px.histogram` | Bin or aggregate values, often computed in the browser | Choose `histfunc` and normalization; browser bins may not appear as explicit counts in Python trace data |
| `px.box` | Distribution summaries | Expose sample sizes; quartile method can differ from other tools |
| `px.imshow` | Display a rectangular array | Specify units, aspect, missing-data behavior, meaningful color scale |

If you need Seaborn's mean bar to match Plotly's bar, calculate a single table of group means first. Use that table with `px.bar(..., x='service', y='mean_ms')` and label it as a mean. Do not pass raw latency rows to `px.bar` and claim it computes the same statistic as Seaborn. `error_y` on Plotly Express charts accepts error magnitudes (not endpoints); for asymmetric intervals derive plus = upper − estimate and minus = estimate − lower, and use `error_y_minus` for the latter. Check that the interval actually brackets the estimate; do not invent nonnegative magnitudes when it does not. Plotly does not automatically know your uncertainty model.

### 7.3 Hover, zoom and interactive filtering

`hover_name='id'` uses the synthetic identifier for the prominent hover label; `hover_data` adds columns such as day. Plotly Express generates `hovertemplate` strings; you may customize them using trace variables like `%{x}` and `%{y}` or customdata indexes, after checking their ordering. `hovermode='closest'` is suitable for individual scatter points, but exact overlap may make one of two records easier to select. Use the legend to isolate one service or use separate filtered views. Never jitter the underlying measurement just to make a tooltip reachable without disclosure.

In a compatible browser, drag the plot to zoom, use pan/reset axes controls, hover over a mark, click a legend item to toggle a trace, and double-click to isolate (depending on interaction settings). These are display-level interactions. They do not remove data from the HTML, recompute metrics, enforce access control, or change the population used in an earlier estimate. Our Python `interactive_scatter(rows, service='B')` performs a separate data selection before creating the Figure, changes the title and sample count, and yields only the B trace. It still requires authorization and export review for real data. A dynamic application with server-side filters, re-aggregation and access control belongs to later dashboard engineering.

### 7.4 Same coordinates, different rendering

For our data the static scatter and all-service Plotly scatter have seven observations, six unique coordinate pairs. The exact pair `(2, 200)` appears once in A and once in B. Matplotlib stores offsets in a collection; Plotly stores coordinate arrays within separate traces. To compare them, use a multiset of coordinate pairs (a `Counter`) rather than a set, which would lose duplicates. Test group membership as well as pair values; a wrong service label can leave overall coordinates unchanged.

## 8. Display, export and environment compatibility

Seaborn uses Matplotlib's renderer. In a script, a GUI backend may show a window using `plt.show()`. In a headless batch job without a display server, select `Agg` before importing `matplotlib.pyplot`, then save the Figure and close it. Do not globally force a backend in a reusable library or active notebook. The lab is a batch script, so it makes that choice at startup. PNG stores raster pixels; SVG stores vector drawing instructions where applicable. Specify size and DPI for PNG, and inspect the rendered figure rather than assuming larger resolution fixes unreadable text.

Plotly's `fig.show()` requests display through its selected renderer. It may open a browser, render an output in a notebook, or fail if no suitable frontend exists. Plotly's HTML export creates a file containing a figure specification and JavaScript loading code. `fig.write_html(...)` is convenient; `fig.to_html(full_html=True, include_plotlyjs=True)` returns a complete HTML string, allowing our code to use exclusive file creation. `include_plotlyjs=True` embeds the library for standalone use and is larger; `'cdn'` references an external resource and needs connectivity; `'directory'` with appropriate export setup reuses a local JavaScript bundle. Do not use a CDN when reproducible offline execution is required. Even embedded HTML needs a compatible browser and can be blocked by administrator or content-security policies.

For static Plotly export, install a compatible Kaleido version in the isolated environment and ensure a compatible Chrome/Chromium installation for Kaleido v1. The optional interface is `fig.write_image('scatter.png', width=900, height=600, scale=2)`; with those dimensions the raster output is normally 1800 × 1200 pixels. SVG/PDF are additional supported formats, with possible raster elements for WebGL traces. Test the actual renderer before promising image exports; the core lab requires neither Kaleido nor Chrome and uses Seaborn for static PNG. Do not install browsers automatically in a restricted environment. If export fails due to missing Kaleido or Chrome, preserve the successful HTML result and mark optional image export blocked. Use a new output name; the convenience export method can overwrite an existing file.

### 8.1 Notebook integration preview

In the selected Jupyter kernel, check `sys.executable` and package versions. A common mistake is installing a package using a shell's Python while the notebook runs a different interpreter. Do not repeatedly install packages inside analysis cells to hide an environment mismatch. A notebook cell can create a Matplotlib figure and show it, and a separate cell can create a Plotly figure and call `fig.show()`. Some frontends require a renderer such as `notebook`, `notebook_connected`, or `plotly_mimetype`; select one compatible with the actual frontend and connectivity policy. A saved HTML output and an interactive notebook display are different execution paths. Notebook outputs may contain the source data and JavaScript. Restart the kernel and run cells in order to test hidden-state independence; full clean-kernel, Papermill and environment-registration workflows are owned by Files 04, 05 and 07.

Use notebook display cells for exploration, not as the only location for durable business logic. The scripts below can be extracted into ordinary functions; later File 08 teaches tested module reuse. In a notebook, recreate the plotting calls without importing a module that forces the batch backend, and close Matplotlib figures after display/export. Avoid accumulating old figures on reruns. Plotly figures are Python objects; dropping references may allow garbage collection, but it does not automatically remove every rendered notebook output or browser object.

### 8.2 Security, accessibility and privacy

Interactive HTML can contain underlying x/y coordinates, IDs, labels, customdata, invisible traces and metadata. Hiding a field from a hover label or hiding a trace does not remove it from the saved artifact. Review the entire figure specification and output, not only the screenshot. Use synthetic fixtures here; in production, minimize columns before plotting, aggregate or redact appropriately, and publish through approved channels. HTML contains executable script, so do not open untrusted artifacts or bypass browser policy. Never put credentials, private user identifiers or internal URLs into hover fields or labels. Static images also expose plotted information; use an approved data policy for both formats.

Use explicit units, readable text, stable category ordering, accessible palettes, marker shapes and a summary table. A chart that relies entirely on mouse hover excludes some keyboard/touch/screen-reader users. Do not assume a library's default palette satisfies formal accessibility requirements. Provide an equivalent accessible table and a brief text interpretation. File 06 expands report and dashboard presentation design.

## 9. Complete practical lab — shared data, static report and interactive report

Create these four Python files in your private `visual-lab` workspace, not inside the canonical curriculum tree. Each complete code block has a filename; copy it unchanged for the first run. The files use local synthetic data, bounded input, explicit aggregation, deterministic interval seed and no external service. The only core artifact dependencies are the pinned plotting/table libraries. We will compare actual data and not just check that a picture exists.

### 9.1 `lesson_data.py` — input contract and metric computation

Predict the manual oracle before running. Notice that table construction occurs after validation, so invalid records are rejected instead of being silently coerced. The function returns two objects: measured rows and a summary table. Daily rates use the full attempt list and all five days.

```python
"""Synthetic attempt data shared by both renderers; no external I/O."""
from statistics import mean
import pandas as pd

SERVICES = ['A', 'B']
FIELDS = ['id', 'day', 'service', 'outcome', 'size_kib', 'latency_ms']


def fixture():
    rows = [
        ('r1', 1, 'A', 'accepted', 1, 100),
        ('r2', 1, 'B', 'rejected', 2, 200),
        ('r3', 2, 'A', 'accepted', 2, 200),
        ('r4', 2, 'B', 'accepted', 3, 300),
        ('r5', 4, 'A', 'rejected', 4, 400),
        ('r6', 4, 'B', 'accepted', 5, 500),
        ('r7', 5, 'A', 'accepted', 6, 900),
        ('r8', 5, 'B', 'accepted', 7, None),
    ]
    return [dict(zip(FIELDS, row, strict=True)) for row in rows]


def bounded_int(value, low, high):
    return type(value) is int and low <= value <= high


def prepare(rows):
    if type(rows) is not list or not 1 <= len(rows) <= 1000:
        raise ValueError('expected 1 to 1000 already-loaded rows')
    seen = set()
    for row in rows:
        if type(row) is not dict or set(row) != set(FIELDS):
            raise ValueError('invalid record schema')
        rid = row['id']
        if (type(rid) is not str or not 1 <= len(rid) <= 32
                or not rid.isascii() or not rid.isalnum() or rid in seen):
            raise ValueError('invalid or duplicate id')
        seen.add(rid)
        if row['service'] not in SERVICES or row['outcome'] not in ['accepted', 'rejected']:
            raise ValueError('invalid category')
        if not bounded_int(row['day'], 1, 5) or not bounded_int(row['size_kib'], 0, 1000):
            raise ValueError('invalid day or size')
        latency = row['latency_ms']
        if latency is not None and not bounded_int(latency, 0, 10000):
            raise ValueError('invalid latency')
    frame = pd.DataFrame(rows, columns=FIELDS)
    measured = frame.dropna(subset=['latency_ms']).copy()
    measured['latency_ms'] = measured['latency_ms'].astype('int64')
    summary = []
    for service in SERVICES:
        subset = frame[frame['service'] == service]
        values = measured.loc[measured['service'] == service, 'latency_ms'].tolist()
        n = len(subset)
        rejected = int((subset['outcome'] == 'rejected').sum())
        summary.append({'service': service, 'attempts': n, 'measured': len(values),
                        'missing': n - len(values), 'rejected': rejected,
                        'reject_pct': 100 * rejected / n if n else None,
                        'mean_ms': mean(values) if values else None})
    return measured, pd.DataFrame(summary)


def daily_rates(rows):
    # Validate even if invoked independently.
    prepare(rows)
    result = []
    for day in range(1, 6):
        subset = [row for row in rows if row['day'] == day]
        rejected = sum(row['outcome'] == 'rejected' for row in subset)
        result.append({'day': day, 'attempts': len(subset),
                       'reject_pct': 100 * rejected / len(subset) if subset else None})
    return pd.DataFrame(result)
```

### 9.2 `lesson_figures.py` — two renderers and export

This script selects Agg at the batch entry point. It constructs a static report with explicit ownership and a Plotly scatter plus a missingness-aware time series. The filter is applied before mapping. `to_html` returns text; exclusive file contexts enforce the private-workspace no-clobber policy. The `except BaseException` branch is cleanup only and immediately re-raises.

```python
"""Batch script: Seaborn PNG and self-contained Plotly HTML."""
import argparse
from pathlib import Path
import matplotlib
matplotlib.use('Agg')  # Script entry only; not a notebook setting.
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator
import seaborn as sns
import plotly.express as px
from lesson_data import SERVICES, fixture, prepare, daily_rates

PALETTE = {'A': '#225ea8', 'B': '#a64b00'}


def static_scatter(ax, measured):
    if measured.empty:
        raise ValueError('no measured latency')
    sns.scatterplot(data=measured, x='size_kib', y='latency_ms',
                    hue='service', style='service', hue_order=SERVICES,
                    style_order=SERVICES, palette=PALETTE,
                    markers={'A': 'o', 'B': 'X'}, s=90, ax=ax)
    ax.set(xlabel='Request size (KiB)', ylabel='Latency (ms)',
           title=f'Paired observations (n={len(measured)})')
    ax.grid(alpha=0.2)
    return ax


def static_report(rows):
    measured, summary = prepare(rows)
    if measured.empty:
        raise ValueError('no measured latency')
    with sns.axes_style('whitegrid'):
        fig, axes = plt.subplots(2, 2, figsize=(11, 8), layout='constrained')
        try:
            static_scatter(axes[0, 0], measured)
            # Make overlapping positions explicit without changing coordinates.
            duplicate_points = measured.groupby(['size_kib', 'latency_ms'])
            for (x, y), group in duplicate_points:
                if len(group) > 1:
                    labels = ', '.join(f'{s}:{n}' for s, n in
                                       group['service'].value_counts().sort_index().items())
                    axes[0, 0].annotate(f'{len(group)} observations ({labels})', (x, y),
                                        xytext=(8, -16), textcoords='offset points')
            sns.barplot(data=measured, x='service', y='latency_ms',
                        order=SERVICES, estimator='mean', errorbar=None,
                        color='#557da8', ax=axes[0, 1])
            axes[0, 1].set(title='Mean measured latency (no interval)',
                           xlabel='Service', ylabel='Mean latency (ms)')
            axes[0, 1].set_ylim(bottom=0)
            sns.histplot(data=measured, x='latency_ms',
                         bins=range(0, 10001, 250), stat='count',
                         color='#557da8', ax=axes[1, 0])
            axes[1, 0].set(title='Measured latency: 250 ms bins',
                           xlabel='Latency (ms)', ylabel='Observations',
                           xlim=(0, max(1000, 250 * (int(measured['latency_ms'].max()) // 250 + 1))))
            end = axes[1, 0].get_xlim()[1]
            axes[1, 0].set_xticks(range(0, int(end) + 1, 250 if end <= 2000 else 1000))
            axes[1, 0].yaxis.set_major_locator(MaxNLocator(integer=True))
            sns.boxplot(data=measured, x='service', y='latency_ms',
                        order=SERVICES, color='#b8cbe2', ax=axes[1, 1])
            axes[1, 1].set(title='Measured latency spread (small samples)',
                           xlabel='Service', ylabel='Latency (ms)')
            fig.suptitle(f'Synthetic attempts: {len(rows)} total; '
                         f'{len(measured)} measured; {len(rows)-len(measured)} missing')
            return fig
        except BaseException:  # Cleanup only; never suppress the failure.
            plt.close(fig)
            raise


def interactive_scatter(rows, service=None):
    measured, _ = prepare(rows)
    if service is not None:
        if service not in SERVICES:
            raise ValueError('invalid service filter')
        measured = measured[measured['service'] == service]
    if measured.empty:
        raise ValueError('no measured latency for selection')
    scope = 'all services' if service is None else service
    fig = px.scatter(measured, x='size_kib', y='latency_ms', color='service',
                     symbol='service', hover_name='id', hover_data={'day': True},
                     category_orders={'service': SERVICES}, color_discrete_map=PALETTE,
                     labels={'size_kib': 'Request size (KiB)', 'latency_ms': 'Latency (ms)',
                             'service': 'Service', 'day': 'Day'},
                     title=f'Synthetic measured attempts: {scope} (n={len(measured)})',
                     template='plotly_white', render_mode='svg')
    fig.update_traces(marker={'size': 11, 'opacity': 0.8})
    fig.update_layout(legend_title_text='Service', hovermode='closest')
    return fig


def interactive_rates(rows):
    rates = daily_rates(rows).sort_values('day')
    fig = px.line(rates, x='day', y='reject_pct', markers=True,
                  hover_data=['attempts'], labels={'day': 'Day', 'reject_pct': 'Rejected (%)'},
                  title='Daily rejection rate (missing day = gap)', template='plotly_white')
    fig.update_traces(connectgaps=False)
    fig.update_yaxes(range=[0, 100])
    fig.update_xaxes(dtick=1)
    return fig


def write_report(rows, destination):
    # destination must be a new directory inside a private, trusted workspace.
    destination = Path(destination)
    measured, summary = prepare(rows)
    fig = static_report(rows)
    try:
        scatter = interactive_scatter(rows)
        trend = interactive_rates(rows)
        destination.mkdir(exist_ok=False)
        # Exclusive creation, not crash-atomic publication of a report set.
        with (destination / 'static.png').open('xb') as stream:
            fig.savefig(stream, format='png', dpi=120)
        for name, item in [('scatter.html', scatter), ('rates.html', trend)]:
            with (destination / name).open('x', encoding='utf-8') as stream:
                stream.write(item.to_html(full_html=True, include_plotlyjs=True,
                                          auto_play=False))
        with (destination / 'summary.csv').open('x', encoding='utf-8', newline='') as stream:
            summary.to_csv(stream, index=False)
    finally:
        plt.close(fig)


if __name__ == '__main__':
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('destination', type=Path)
    args = parser.parse_args()
    write_report(fixture(), args.destination)
```

### 9.3 `lesson_statistics.py` — spread, estimation and grouping

Compare the two interval panels using an identical y scale. Both use the same group means, but the intervals have different meanings. The lower panels demonstrate a size-grouped mean and an all-attempt count. Read the statistical assumptions in Section 6 before running.

```python
"""Demonstrate statistical choices; intervals are illustrative, not inference."""
from pathlib import Path
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator
import seaborn as sns
from lesson_data import SERVICES, fixture, prepare


def statistics_report(rows):
    measured, _ = prepare(rows)
    # Require at least two measured values per service for this SD demonstration.
    if any((measured['service'] == s).sum() < 2 for s in SERVICES):
        raise ValueError('need two measured observations per service')
    fig, axes = plt.subplots(2, 2, figsize=(11, 8), layout='constrained')
    try:
        for ax, interval, title in [
            (axes[0, 0], 'sd', 'Mean ± sample SD (spread)'),
            (axes[0, 1], ('ci', 95), 'Mean + bootstrap 95% interval (illustrative)'),
        ]:
            sns.barplot(data=measured, x='service', y='latency_ms', order=SERVICES,
                        estimator='mean', errorbar=interval, n_boot=1000, seed=42,
                        color='#557da8', capsize=0.12, ax=ax)
            ax.set(title=title, xlabel='Service', ylabel='Latency (ms)')
            # SD endpoints can be below zero; preserve the computed interval.
            ax.axhline(0, color='0.35', linewidth=0.8)
        low = min(0, *(ax.get_ylim()[0] for ax in axes[0]))
        high = max(ax.get_ylim()[1] for ax in axes[0])
        for ax in axes[0]:
            ax.set_ylim(low, high)
        # Repeated request sizes are aggregated across services intentionally.
        # Not a time series; a line is an ordered size summary, not interpolation evidence.
        sns.lineplot(data=measured, x='size_kib', y='latency_ms', estimator='mean',
                     errorbar=None, sort=True, marker='o', ax=axes[1, 0])
        axes[1, 0].set(title='Mean measured latency by request size',
                       xlabel='Request size (KiB)', ylabel='Mean latency (ms)')
        # Use all attempts, not the latency-only subset, to count outcomes.
        import pandas as pd
        all_attempts = pd.DataFrame(rows)
        sns.countplot(data=all_attempts, x='service', hue='outcome', order=SERVICES,
                      hue_order=['accepted', 'rejected'], ax=axes[1, 1])
        axes[1, 1].set(title='All attempts by outcome', xlabel='Service', ylabel='Attempts')
        count_ax = axes[1, 1]
        count_ax.set_ylim(0, max(p.get_height() for p in count_ax.patches) * 1.4)
        count_ax.yaxis.set_major_locator(MaxNLocator(integer=True))
        count_ax.legend(loc='upper center', ncols=2)
        fig.suptitle('Statistical mapping demo — tiny synthetic sample, not an SLA estimate')
        return fig
    except BaseException:
        plt.close(fig)
        raise


if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('output', type=Path)
    args = parser.parse_args()
    fig = statistics_report(fixture())
    try:
        with args.output.open('xb') as stream:
            fig.savefig(stream, format='png', dpi=120)
    finally:
        plt.close(fig)
```

### 9.4 `test_lesson.py` — known-answer tests and failure injection

The tests verify actual artist heights and offsets, Plotly trace values, group counts, rate gaps, interval endpoints, export behavior and cleanup. The test oracle is independent of the plotting implementation. Save this as a separate file in the same scratch directory.

```python
import math
import tempfile
import unittest
from pathlib import Path
from unittest.mock import patch
from collections import Counter
from statistics import stdev
from lesson_statistics import statistics_report
import matplotlib.pyplot as plt
from lesson_data import fixture, prepare, daily_rates
from lesson_figures import static_report, interactive_scatter, interactive_rates, write_report


class LessonTests(unittest.TestCase):
    def test_summary(self):
        measured, summary = prepare(fixture())
        self.assertEqual(len(measured), 7)
        self.assertEqual(summary['attempts'].tolist(), [4, 4])
        self.assertEqual(summary['measured'].tolist(), [4, 3])
        self.assertEqual(summary['missing'].tolist(), [0, 1])
        self.assertEqual(summary['rejected'].tolist(), [1, 1])
        self.assertEqual(summary['reject_pct'].tolist(), [25, 25])
        self.assertAlmostEqual(summary.loc[0, 'mean_ms'], 400)
        self.assertAlmostEqual(summary.loc[1, 'mean_ms'], 1000 / 3)

    def test_reject_malformed(self):
        for field, value in [('day', True), ('latency_ms', float('nan')),
                             ('size_kib', -1), ('service', 'C'), ('id', 'r2')]:
            rows = fixture()
            rows[0][field] = value
            with self.subTest(field=field), self.assertRaises(ValueError):
                prepare(rows)
        for rows in ([], fixture() * 126, [{'day': 1}]):
            with self.assertRaises(ValueError):
                prepare(rows)

    def test_missing_service(self):
        rows = [r for r in fixture() if r['service'] == 'A']
        _, summary = prepare(rows)
        self.assertEqual(summary.loc[1, 'attempts'], 0)
        self.assertTrue(math.isnan(summary.loc[1, 'reject_pct']))
        self.assertTrue(math.isnan(summary.loc[1, 'mean_ms']))

    def test_all_missing(self):
        rows = fixture()
        for row in rows:
            row['latency_ms'] = None
        before = plt.get_fignums()
        measured, summary = prepare(rows)
        self.assertTrue(measured.empty)
        self.assertEqual(summary['missing'].tolist(), [4, 4])
        with self.assertRaises(ValueError):
            static_report(rows)
        with self.assertRaises(ValueError):
            interactive_scatter(rows)
        self.assertEqual(plt.get_fignums(), before)

    def test_daily(self):
        rates = daily_rates(fixture())
        self.assertEqual(rates['attempts'].tolist(), [2, 2, 0, 2, 2])
        self.assertEqual(rates['reject_pct'].dropna().tolist(), [50, 0, 50, 0])
        self.assertTrue(math.isnan(rates.loc[2, 'reject_pct']))

    def test_matplotlib_artists(self):
        fig = static_report(fixture())
        try:
            expected = Counter((r['size_kib'], r['latency_ms']) for r in fixture()
                               if r['latency_ms'] is not None)
            points = Counter(tuple(p) for p in fig.axes[0].collections[0].get_offsets())
            self.assertEqual(points, expected)
            self.assertEqual(len(fig.axes), 4)
            self.assertTrue(any(t.get_text() == '2 observations (A:1, B:1)' for t in fig.axes[0].texts))
            heights = [p.get_height() for p in fig.axes[1].patches]
            self.assertEqual(len(heights), 2)
            self.assertAlmostEqual(heights[0], 400)
            self.assertAlmostEqual(heights[1], 1000 / 3)
            counts = [p.get_height() for p in fig.axes[2].patches]
            self.assertEqual(counts[:4], [3, 2, 1, 1])
            self.assertEqual(sum(counts), 7)
        finally:
            plt.close(fig)

    def test_plotly_traces(self):
        fig = interactive_scatter(fixture())
        points = {t.name: Counter(zip(t.x, t.y)) for t in fig.data}
        self.assertEqual(points, {'A': Counter({(1, 100): 1, (2, 200): 1,
                                               (4, 400): 1, (6, 900): 1}),
                                  'B': Counter({(2, 200): 1, (3, 300): 1, (5, 500): 1})})
        self.assertIn('day', fig.data[0].hovertemplate.lower())
        self.assertEqual(len(fig.data[0].customdata), 4)

    def test_filter(self):
        fig = interactive_scatter(fixture(), 'B')
        self.assertEqual([t.name for t in fig.data], ['B'])
        self.assertEqual(len(fig.data[0].x), 3)
        with self.assertRaises(ValueError):
            interactive_scatter(fixture(), 'C')

    def test_gap(self):
        trace = interactive_rates(fixture()).data[0]
        self.assertEqual(list(trace.x), [1, 2, 3, 4, 5])
        self.assertTrue(math.isnan(trace.y[2]))
        self.assertFalse(trace.connectgaps)
        self.assertEqual(list(trace.y[:2]), [50, 0])

    def test_export_and_no_clobber(self):
        before = plt.get_fignums()
        with tempfile.TemporaryDirectory() as directory:
            target = Path(directory) / 'report'
            write_report(fixture(), target)
            self.assertEqual({p.name for p in target.iterdir()},
                             {'static.png', 'scatter.html', 'rates.html', 'summary.csv'})
            png = (target / 'static.png').read_bytes()
            self.assertTrue(png.startswith(b'\x89PNG\r\n\x1a\n'))
            html = (target / 'scatter.html').read_text(encoding='utf-8')
            self.assertIn('Plotly.newPlot', html)
            self.assertIn('Synthetic measured attempts', html)
            with self.assertRaises(FileExistsError):
                write_report(fixture(), target)
            self.assertEqual((target / 'static.png').read_bytes(), png)
        self.assertEqual(plt.get_fignums(), before)

    def test_statistics(self):
        first = statistics_report(fixture())
        second = statistics_report(fixture())
        try:
            for line, center, sd in zip(first.axes[0].lines[:2],
                                        [400, 1000 / 3],
                                        [stdev([100, 200, 400, 900]), stdev([200, 300, 500])],
                                        strict=True):
                ends = [float(y) for y in line.get_ydata() if not math.isnan(y)]
                lo, hi = min(ends), max(ends)
                self.assertAlmostEqual(lo, center - sd)
                self.assertAlmostEqual(hi, center + sd)
            for a, b in zip(first.axes[1].lines[:2], second.axes[1].lines[:2], strict=True):
                self.assertEqual([y for y in a.get_ydata() if not math.isnan(y)],
                                 [y for y in b.get_ydata() if not math.isnan(y)])
            line = first.axes[2].lines[0]
            self.assertEqual(list(line.get_xdata()), [1, 2, 3, 4, 5, 6])
            self.assertEqual(list(line.get_ydata()), [100, 200, 300, 400, 500, 900])
            self.assertEqual(sum(p.get_height() for p in first.axes[3].patches), 8)
        finally:
            plt.close(first)
            plt.close(second)

    def test_cleanup_on_failure(self):
        before = plt.get_fignums()
        with patch('lesson_figures.sns.barplot', side_effect=RuntimeError('injected')):
            with self.assertRaises(RuntimeError):
                static_report(fixture())
        self.assertEqual(plt.get_fignums(), before)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

## 10. Running the lab, tracing and verifying outputs

Run from the directory containing all four Python files, using the activated or explicitly selected interpreter. Use new output paths on each run; do not delete or overwrite unrelated files to make a command succeed.

```bash
python -m py_compile lesson_data.py lesson_figures.py lesson_statistics.py test_lesson.py
python lesson_figures.py report-01
python lesson_statistics.py statistics-01.png
python -m unittest -v test_lesson
python -O -m unittest -v test_lesson
```

Expected output directory: `static.png`, `scatter.html`, `rates.html`, `summary.csv`. The second script produces `statistics-01.png` outside the report folder. With 11 × 8 inches and 120 DPI the two PNGs are 1320 × 960 pixels. Output HTML size depends on Plotly.js version and figure complexity. Both include a full JS bundle by design; the tiny dataset does not imply a tiny HTML file. The tests use temporary directories and remove their own test artifacts. Your intentional report files remain for inspection.

### 10.1 Execution walkthrough

| Step | State change and return value | Verify |
|---|---|---|
| `fixture()` | List of eight dictionaries | IDs unique; first row has latency 100; last missing |
| `prepare(rows)` | Validates all rows, builds frame, removes only missing latency from measured copy | 7 measured; group counts reconcile; 400 and 333.333… |
| `daily_rates(rows)` | Creates five daily rows including missing denominator | Day 3 NaN after DataFrame conversion |
| `static_report(rows)` | Creates four Axes and adds Matplotlib artists using Seaborn | Scatter offsets, mean bar heights, bin counts, two box summaries |
| `interactive_scatter(rows)` | Builds two Plotly traces | Four A and three B points; hover metadata and symbols |
| `interactive_rates(rows)` | Sorts complete day domain and disables gap connection | Five x values, four finite y values, missing y for day 3 |
| `write_report(...)` | Opens fresh files exclusively and serializes figures | Readable PNG; complete HTML; CSV matches oracle; no clobber |
| `statistics_report(rows)` | Two interval variants, ordered mean line, counts using full fixture | SD endpoints match hand calculation; CI deterministic for same environment and seed |
| Test suite | Runs assertions with known expected data and injected errors | All tests expected to pass in both modes |

`static_report` owns the new Figure until it returns it to its caller. On any raised failure, it closes the Figure and re-raises; the broad cleanup handler does not swallow errors. The caller owns it after return. `write_report` uses `finally` to close its Figure even when file creation or serialization fails. Use of explicit file contexts closes file handles normally and during exceptions. Closing a figure is not a guarantee that every reference disappears immediately; Python objects may be retained elsewhere. The Plotly figures are not registered with pyplot.

`write_report` creates the directory only after the figures have been prepared. The `x`/`xb` modes prohibit overwrites of existing files, but the output set is not transactional: an interruption may leave partial artifacts. In this lesson treat any failed run as invalid and use a new private directory after diagnosing it. A production publishing protocol would stage and validate all outputs, then publish a manifest or use a deliberately designed atomic replacement mechanism. That is beyond this small lab.

### 10.2 Inspect the four static panels

- Scatter: six visible positions but seven observations. The overlap is annotated with both group counts. Service markers distinguish categories. There is no claim of causation.
- Mean bars: A 400 ms, B 333.333… ms, zero baseline, no interval. Both estimates use measured observations, not the eight-row denominator.
- Histogram: first four bins 3/2/1/1, zero remaining bins. Bins are 250 ms; the displayed x-domain covers the observed data, and integer y ticks communicate counts. The full fixed bin domain covers the permitted maximum; for very large allowed values, tick marks are less frequent.
- Box plots: both medians are 300 ms; A has a wider spread in this sample. A box plot does not show every point or demonstrate a significant service difference. Compare with the original table.

Inspect the statistics image: the first two panels share a y scale; the SD bars and bootstrap bars mean different things. The ordered size line has six points; the count bars contain three accepted and one rejected per service. The line groups across services and is not a time series.

### 10.3 Inspect the interactive artifacts

Open only your own trusted HTML files in an approved browser, with network disabled if practical. Verify scatter point count and group names, hover over a non-overlapping point, isolate A then B through the legend, zoom and reset. Confirm the hover values for r1 are size 1 KiB, latency 100 ms, day 1. Confirm the B-only view has three measured points. For `rates.html`, inspect the missing day 3 and hover over day 1 (2 attempts, 50%). Verify that lines do not join day 2 to day 4. If the browser blocks HTML, do not disable security policy. Record the limitation and verify the Python figure data and HTML structure instead; do not claim live interactions passed.

The summary CSV should contain these values (floating-point formatting may vary):

```text
service,attempts,measured,missing,rejected,reject_pct,mean_ms
A,4,4,0,1,25.0,400.0
B,4,3,1,1,25.0,333.3333333333333
```

This is a table of synthetic aggregates, not an observation of a real service. It is an accessible fallback for the bar and rate metrics. Daily rates and raw fixture can be recorded separately as sanitized evidence.

### 10.4 Understanding tests and negative cases

A test oracle is the expected value established independently of the implementation. The tests compare group counts, mean values, rate denominators, histogram bin counts and scatter pairs with manually computed values. An artifact being nonempty is a weak smoke test, not analytical verification. We additionally inspect Artist offsets and heights, Plotly trace arrays, duplicate annotations, missing gaps and generated file signatures. Some Artist-level assertions depend on library versions; a future release may change internal ordering without changing semantics. Investigate such a failure rather than weakening the test automatically.

The failure injection replaces `sns.barplot` temporarily with a callable that raises `RuntimeError`. This verifies that an unexpected drawing failure propagates and the Figure registry is restored. It is a narrow, targeted mock, not a substitute for executing the real plotting path; the other tests execute the real libraries. The no-clobber test compares PNG bytes before and after a denied repeated export. It does not claim that the report set is durable or race-free. The optimized run demonstrates explicit input validation is still enforced when Python removes ordinary `assert` statements.

| Case | Expected behavior |
|---|---|
| 8 original records | All plots and summary generated; known oracle matches |
| Duplicate ID | ValueError before figure creation |
| Boolean day, negative size, NaN latency, unknown service | ValueError, no silent coercion |
| Empty input | ValueError (lab report contract) |
| All latencies missing | Summary still reconciles; latency report refused |
| Service B absent | B attempts zero; undefined rate and mean |
| Day 3 absent | Rate NaN, gap in Plotly trace |
| Unknown filter | ValueError |
| Existing output directory | FileExistsError, previous file preserved |
| Injected plotting error | Error propagated; no extra registered Figure |

For a deliberate defect check, make a copy of the four scripts in a different scratch directory. Change the service rate formula from `100 * rejected / n` to `100 * rejected / (n + 1)` and execute the summary test only. Expect 20 rather than 25 and a failed test. Restore the code by using your original verified files; rerun the entire suite unchanged. Never delete tests, change their expected values to match a bug, or suppress a failure merely to obtain a pass.

## 11. Troubleshooting, complexity and engineering trade-offs

| Symptom | Likely cause | Investigation and fix |
|---|---|---|
| ImportError / ModuleNotFoundError | Wrong environment or missing package | Compare `sys.executable` with `python -m pip --version`; inspect package versions; recreate authorized environment |
| `errorbar` argument not recognized | Older Seaborn API | Check installed version and function signature; select supported API or compatible environment |
| AttributeError calling `.savefig` on Axes | Confused Axes and Figure | Use `ax.get_figure().savefig(...)` or existing Figure |
| Plot missing after export | Wrong renderer, wrong file path or display state | Check output size, backend, actual path, figure data; do not rely on implicit `show()` |
| `fig.show()` fails in headless script | Incompatible renderer/frontend | Export trusted HTML and open where allowed; no GUI required for export |
| Plotly PNG export unavailable | Kaleido/Chrome absent or incompatible | Consult installation requirements; retain HTML and report blocker |
| Unequal counts across charts | Different row grain or missing-value treatment | Reconcile full vs measured row counts, per-group denominator and duplicates |
| Bar values differ | Seaborn estimates, Plotly raw bars | Compute explicit summary and verify plotted y values |
| Unstable intervals | Unseeded bootstrap or changed dependency | Record seed, `n_boot`, data and library versions; don't assume statistical validity |
| Strange line zigzag | Unsorted x, group mixing, repeated x | Sort paired data by group/x; specify aggregation and missing policy |
| Missing data shown as zero | Inappropriate fill | Keep missing value and explicitly mark unavailable |
| Overlap hides observations | Identical/near-identical coordinates | Inspect multiset, use annotation, group isolation or facet |
| Growing memory in repeated plotting | Figure references retained or repeated HTML outputs | Close exact Matplotlib Figure; bound number of rows/traces and clear obsolete notebook outputs |
| Seaborn boxplot emits Matplotlib compatibility warning | Internal API deprecation | Record it, check release compatibility and retest a supported combination; do not ignore all warnings |

Let n be the number of already-materialized input rows, g the number of groups, b the number of bins, p the number of output pixels and B the bootstrap repetitions. Validation with a hash set of IDs takes expected O(n) time and O(n) additional memory under ordinary hash-table behavior. Our two fixed service scans and five fixed day scans are O(n) with constant factors; generalizing to g repeated full scans costs O(gn), so group once when there are many categories. DataFrame creation and the measured copy retain O(n) data. Scatter marks/trace arrays generally scale with n; sorting may cost O(n log n); a simple histogram holds b counts, but the library may still allocate working arrays proportional to input size. A naive bootstrap of the mean for each group does about B×n resampled-value work across groups, with implementation-dependent allocations. Figure rendering and browser interactivity also depend on number of artists, traces, pixels, layout and backend; there is no universal time complexity for the entire plotting library.

A 1320×960 raster with four 8-bit channels requires approximately 5,068,800 bytes (4.83 MiB) for one uncompressed pixel buffer, before additional renderer/font/figure memory. PNG file size is not process memory. Embedding Plotly.js adds a fixed library payload plus serialized data; the same points may be repeated in hover fields or traces. Large SVG-based interactive charts can strain browser DOM/rendering; Plotly supports WebGL for selected plots, but compatibility, rasterized exports and precision trade-offs must be evaluated. For big data, aggregate or sample deliberately, preserve denominators and extremes where relevant, and document what was omitted. Do not arbitrarily downsample rare failures. Module 21 owns measured profiling; do not treat these estimates as benchmark results.

## 12. Guided practical exercises

### G1 — Change the statistical question, not just the style

Work on a separate copy. Change the mean bar in the static figure to median, update the axis/title, and calculate both medians independently. Expected: both 300 ms. Keep the original mean function and its tests intact; add a test for the median version. Explain why a different estimator produces a different conclusion about group difference. Change one latency to 1000 and predict which means/medians move. Use measured-only sample counts and retain the missing count. Hint: `statistics.median` is an independent oracle.

### G2 — Compare a filtered view and a legend-hidden view

Create a B-only Plotly Figure from the provided filter function; inspect `fig.data` and title. Expected: exactly one B trace, three points, stable B color, B-only measured count 3. Export to a fresh trusted HTML file. In an approved browser hide the A trace of the all-service file and compare visually with the B-only figure. Then inspect the all-service Figure specification: A is still present. Record why a visibility toggle is not a data-minimization or authorization boundary. If browser access is blocked, test trace data and describe the expected behavior without claiming it was observed.

## 13. Independent coding exercises — first attempt without AI

### E1 — Explicit summary equivalence (beginner/intermediate)

Implement a separate function producing a Plotly bar chart from the validated per-service summary. Use one bar per service, explicit category order, a zero baseline, labels in ms and measured/missing counts in hover. Compare its y values with the Seaborn mean bars. For B-only input, do not show an undefined A mean as zero; display a missing-data notice or omit that bar with an explanation. Tests: A=400, B=1000/3; correct group labels; absent group not plotted as zero. Hint: filter the summary with `notna()` before creating marks.

### E2 — Repeated measurements and interval selection (intermediate)

Add two synthetic observations with new unique IDs: A latency 100 and B latency 700, with valid day, size and outcome. Compute new means, sample SD and estimated SE by hand or using `statistics` as an independent oracle. Produce one spread view and one mean uncertainty demonstration with documented assumptions. Test expected bar heights and SD endpoints. Demonstrate repeatability with a fixed seed, then change the seed. Do not require a changed seed to produce a different interval on every dataset. Expected means: A=340 and B=425. Explain why the apparent difference changed and why it does not prove one service is intrinsically faster.

### E3 — Missingness-aware time series (intermediate)

Implement an independent daily count/rate table, test all five days, then add a valid accepted record on day 3. Original day 3 rate must be undefined; after addition it must be 0%. Create a Plotly line with explicit domain and compare gap behavior. Negative case: unknown day 6 rejected. Also demonstrate why sorting the values without sorting their associated days corrupts the mapping. Keep a fixed y range of 0–100%. Do not interpret no observations as a confirmed outage.

### E4 — Privacy and resource review (advanced foundational)

Create a synthetic-only exploratory chart using the same fixture. Add a new invented internal label in a separate copy, then construct an approved export table that deliberately excludes it. Do not modify the original strict input contract just to accept extra fields. Inspect the serialized figure for the marker label and test that it is absent from the approved export. Contrast this with hiding a hover field while keeping a copy in `custom_data`. No real identifiers. Add a test rejecting a 1001-row list (using bounded synthetic construction) and record why this check does not limit upstream loading. Verify that repeated plotting and injected failures restore the Matplotlib registry. Test no-clobber without deleting existing data.

## 14. Integrated mini-project — dual-renderer quality explorer

**Problem:** A local data-quality review needs a static report for archival use and a separate interactive analysis of measured request latency. Both use the same validated input and metrics. This is a lesson mini-project, not the module's later `01-reproducible-data-quality-notebook.md` project.

**Input:** Two small synthetic fixtures conforming to the contract. Fixture X is the supplied dataset. Fixture Y adds one accepted attempt on day 3 with size 8 and latency missing. No real logs, remote API, dashboard server or notebook automation required.

**Requirements:** Before writing code, specify row grain, measured population, count/rate formulas, missingness and selection behavior. Separate `validate`, `summarize`, static renderer, interactive renderer and publication orchestration. Create a summary CSV, static PNG and interactive HTML, and explain the scope and counts in each. A report with an absent latency subgroup should not invent its mean. Select error intervals intentionally; the main report may omit them with explicit labeling. Use exclusive creation in a new directory for each fixture. If output fails, treat the report as incomplete. Provide an accessible summary table.

| Acceptance test | Expected |
|---|---|
| Fixture X counts | 8 attempts, 7 measured, 1 missing, 2 rejected, 25% |
| Fixture Y counts | 9 attempts, 7 measured, 2 missing, 2 rejected, 22.222…% |
| Latency coordinate equality | Same seven paired values across both fixtures and both renderers |
| Day 3 | Undefined for X, 0% with one attempt for Y |
| Filter B | Measured count 3, correct trace and hover mapping |
| Malformed fixture | Rejected before report creation |
| Output collision | Original artifact unchanged; explicit failure |
| No hidden personal data | Export specification reviewed; only authorized synthetic fields |
| Repeated execution | Separate output directories; equivalent numeric metrics and trace data |

Deliver your own implementation in a scratch repository, a README with exact interpreter/dependency versions and commands, expected versus actual results, test transcript, sample chart/HTML inspection, and a short design note. Choose Seaborn alone if the interactive requirement is absent; explain the trade-off rather than forcing an extra dependency. Do not require byte-identical images or HTML across platforms; fonts, renderers, metadata and generated IDs may differ. Use semantic equivalence and documented tolerances. An independently written variant and failing test are required; the guided solution is not the mini-project's submission.

## 15. Real engineering applications and scope boundaries

| Domain | Example question | Appropriate application and caveat |
|---|---|---|
| Software/backend engineering | Which endpoint has a wider latency distribution? | Histogram/box/scatter on validated measurements; define success and timing boundary |
| Data engineering | How many records are rejected by pipeline stage? | Countplot or explicit aggregates; reconcile counts and missing source partitions |
| DevOps/SRE | How does error rate change over observed windows? | Explicit sorted rate series with denominators and coverage; not a replacement for alerting or monitoring infrastructure |
| ML engineering | How do validation metric and epoch vary by run? | Line/facet plots with run identity; distinguish training from validation; no claim of generalization from a single curve |
| MLOps | Which model version has higher latency under comparable load? | Grouped measured samples and explicit uncertainty; match workloads, units and hardware |
| LLM/GenAI engineering | How do input token count and completion latency relate? | Scatter + hover on sanitized data; record model/version and measurement scope; correlation is not causation |
| Agent engineering | Which tool call categories fail more often? | Count/rate panels and interactive investigation on synthetic trace metadata; avoid private prompts and tool arguments |
| AI infrastructure | How do throughput, batch size and memory correlate? | Compare measured workload groups; track hardware, warmup and environment; no unmeasured performance claims |

The useful engineering habit is to define and verify the measurement before rendering it. These examples are transfer scenarios, not implemented production systems. Later disciplines own inference experimentation, production dashboard infrastructure and advanced statistical analysis.

## 16. AI-assisted coding verification and evidence

Use AI only after writing your analytical contract and calculating expected answers. Ask it to explain the returned object, hidden aggregations, missingness and optional dependencies. Inspect the actual generated code for implicit estimator, accidental double aggregation, silent missing-value fill, arbitrary filtering, raw-data export, unbounded plotting, global backend changes or test deletion. Read the installed API's signature when uncertain. Do not run arbitrary installation commands, open untrusted HTML, or expose credentials to an assistant. Treat the code as a proposal requiring review.

Independently implement one variant and one deliberately failing test. Check that test assertions reference known values rather than call the implementation twice and compare its result to itself. A mocked chart that never executes the renderer is not enough. Preserve test output including failures and repair notes. Explain your change without AI and reproduce it in a fresh scratch session.

Use the actual approved completion-evidence and test-plan templates when available. At minimum record:

| Evidence item | Your record |
|---|---|
| File and revision | 03-seaborn-and-plotly.md, identifier/hash if available |
| Interpreter and OS | actual Python version, `sys.executable`, OS |
| Dependencies | actual versions, environment snapshot, `pip check` |
| Input | fixture ID/hash, row grain, counts and missing policy |
| Execution | exact command, exit status, expected/actual outputs |
| Static evidence | file path, dimensions, readability and actual values |
| Interactive evidence | trace arrays, HTML check, browser interaction observations or blocker |
| Statistical evidence | chosen estimator, interval type, seed, assumptions |
| Tests | normal and optimized results, negative and mutation results |
| Privacy and resource limits | exported fields, bounded rows, output directory, residual risk |
| Independence | your unaided solution, teach-back, remediation |

Never claim that a browser test, optional exporter, clean kernel run or cross-platform install passed without performing it. Separate observed values from expected outputs and assumptions.

## 17. Knowledge assessment and mastery gate

Answer these without reading the cues first. Then reproduce the relevant code and evidence independently.

1. What does an axes-level Seaborn call return, and which object owns it?
2. How does `relplot` differ from `scatterplot` in figure management?
3. Why does `sns.barplot` not necessarily match `px.bar` given raw rows?
4. What is the difference between countplot and a mean bar plot?
5. Why do 8 attempts produce 7 measured latency values and only 6 unique scatter positions?
6. Compute A and B's means and the overall measured mean. Why is averaging the two means incorrect for the overall observation-weighted mean?
7. What does `errorbar='sd'` represent? How is it different from SE and bootstrap CI?
8. Describe sampling with replacement and the limitations of a nominal 95% interval on our tiny fixture.
9. What does setting `errorbar=None` prove about uncertainty?
10. Why must you sort x/y pairs before Plotly line rendering? How does day 3 appear?
11. What is a Plotly trace? What are data and layout?
12. What is the difference between a legend toggle and pre-filtering the dataset?
13. Why can an HTML export expose data that are not visible on hover?
14. What is the difference between Matplotlib's Agg backend and Plotly's renderer?
15. What extra dependency and environment does optional Plotly image export need?
16. Why can a valid image file still be an analytically invalid report?

<details>
<summary>Answer cues — read after independent attempt</summary>

1. Matplotlib Axes inside a Figure; close the owned Figure. 2. Figure-level creates/manages a FacetGrid; axes-level draws into existing Axes. 3. Seaborn barplot estimates a group value; Plotly bar represents input rows; preaggregate explicitly. 4. Observed row count vs central estimate in measurement units. 5. One missing latency and one duplicated coordinate pair. 6. 400, 333.333…, 371.428…; group sizes 4 and 3 differ. 7. Spread vs estimated estimator variability vs resampled estimator interval. 8. Resample within groups with replacement; dependence, skew, missingness and tiny n compromise inference. 9. Only that no interval is drawn. 10. Plotly follows input order; missing y at day 3 and `connectgaps=False` preserve a gap. 11. Series of marks and associated fields; layout describes presentation. 12. Visibility does not remove source data; a new filtered Figure uses the selected rows. 13. Figure JSON/customdata/invisible traces can contain them. 14. Raster rendering backend vs display system for a different Figure model. 15. Compatible Kaleido and, for v1, Chrome/Chromium; verify actual runtime. 16. Correct rendering can encode incorrect calculations, scope or labels.

</details>

**Proposed lesson-level exit gate** (approved stage governance takes precedence): answer at least 13 of 16 questions correctly, with no unresolved misconceptions on questions 3, 7, 8, 10, 12, 13 and 16. Run both suites or record an explicit environment blocker. Complete G1–G2, at least two independent exercises including E4, and the mini-project. Explain the mean/rate oracle, identify all seven scatter pairs including duplicate, and independently demonstrate a failing test and successful repair. Verify the exported charts and table; if live HTML or optional exporter is blocked, report that limitation separately, never as a pass. Do not claim module mastery based solely on this lesson. After a day and again after a week, repeat an unaided group/denominator exercise and a chart-selection teach-back. If a critical check fails, return to the specific section and retry with an independent fixture.

## 18. Handoff to subsequent files

The next scheduled design file is [06-figures-for-reports-and-dashboards.md](06-figures-for-reports-and-dashboards.md), which owns report-level captions, accessible presentation, consistent filters, comparative layouts and report export requirements. The notebook sequence then introduces `04-jupyter-notebook-workflows.md`, kernel environment in `07-notebook-kernel-environments-and-reproducible-execution.md` before parameter execution in `05-reproducible-notebooks-with-papermill-and-nbstripout.md`, and code extraction in `08-moving-reusable-notebook-logic-into-tested-modules.md`. File-design order follows the tree; study order may differ due to prerequisites. The module project will reuse these skills to generate a reproducible data-quality notebook from a tested summary. Do not build that entire project in this lesson.
