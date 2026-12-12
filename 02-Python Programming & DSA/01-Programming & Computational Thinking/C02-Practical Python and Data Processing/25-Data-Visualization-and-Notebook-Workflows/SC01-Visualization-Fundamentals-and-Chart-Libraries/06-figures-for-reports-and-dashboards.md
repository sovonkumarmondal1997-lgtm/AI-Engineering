# 06 — Figures for Reports and Dashboards

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC01-Visualization-Fundamentals-and-Chart-Libraries/`  
**File position:** 78/88 category; 04/14 module  
**Level:** Beginner → intermediate → advanced foundational engineering  
**Teaching baseline:** CPython 3.13; Matplotlib 3.10.8; Plotly 6.5.2; Pillow 12.3.0 (image verification).  
**Suggested study time:** 4–5 hours including independent implementation; extend as necessary for mastery.

## 1. Purpose, prerequisites and outcomes

A chart is not finished when the code runs or when it looks attractive. It is finished for a particular reporting task when a reader can recover the relevant fact, understand the limits of that fact, and trace the visual back to its data and calculation. A report is a record of an analysis at a defined point; a dashboard is a view designed for repeated inspection or exploration. Both require the same analytical integrity. The difference is how people consume the information and what state can change while they use it.

Consider a data engineer showing daily rejection rates to a reviewer. A report with a line dropping to zero during a collector outage might persuade a reader that no requests were rejected. An interactive dashboard that computes its top-level rate from all services but plots only the selected service will tell two different stories on the same screen. Neither defect is solved by changing a color or increasing the resolution. In this lesson you will build a tested reporting snapshot and render two views of it, not two independent calculations.

| Prerequisite | Curriculum owner | Application here |
|---|---|---|
| Lists, dictionaries, loops, functions and validation | C01 modules 02–05; 06 | Build a reliable metric contract |
| Paths, structured data, safe writes | 07 | Export and preserve reports |
| Imports, virtual environments and tests | Bridge 08 and 09 | Recreate environment and verify behavior |
| Hashes, means and date/time awareness | 14 | Evidence and correct metrics |
| Text/binary distinctions | 15 | PNG bytes, SVG and HTML text |
| [Matplotlib Figure and Axes](01-matplotlib-figure-and-axes-model.md) | 25.01 | Explicit figure ownership and export |
| [Choosing the Right Chart](02-choosing-the-right-chart.md) | 25.02 | Chart semantics, scales and missingness |
| [Seaborn and Plotly](03-seaborn-and-plotly.md) | 25.03 | Static and interactive rendering |

### 1.1 Entry diagnostic (without AI)

1. Create a Figure with two Axes and close it. Explain the difference between an Axes and an Axis.
2. Choose a chart for counts per service, a time-ordered rate, and a distribution of individual latencies.
3. Explain why one rejection out of two attempts is not interchangeable with one rejection out of one hundred.
4. Compute the size of an 8 × 6 inch image at 150 DPI; distinguish pixels from file bytes.
5. Explain why a Plotly HTML file can reveal data that is not visibly plotted.
6. Identify your interpreter with `sys.executable`; demonstrate a test that rejects invalid input under `python -O`.

If you cannot do an item, revisit its owner rather than memorizing the code below. The answers to the first five are implicit in this lesson and its prerequisites. The last requires independent execution. No earlier curriculum file is assumed to have been mastered merely because it exists.

### 1.2 What you will be able to do

- Translate a decision question into a metric, scope, visual encoding and delivery format.
- Design descriptive and message-oriented titles, annotations, readable scales, labels and a source caption.
- Compare populations fairly; preserve denominators, missingness, units, category ordering and filter state.
- Produce accessible alternatives, sensible contrast and redundant visual encodings without relying on color alone.
- Export PNG, SVG and offline interactive HTML; reason about dimensions, resolution, fonts, bytes, browser support and privacy.
- Build a deterministic aggregate, render it twice, test plotted values and generate an evidence manifest.
- Recognize empty, incomplete and misleading reports; independently review and debug a chart pipeline.

Study in this order: audience and requirements → metric contract → visual grammar → comparison and filter semantics → accessibility → output formats → guided implementation → verification → independent exercises → mastery. This file does not teach BI platform architecture, web frameworks, real-time telemetry, distributed monitoring, production dashboard deployment, advanced ML evaluation, or notebook automation. Those belong elsewhere. A local interactive HTML view is an analytical prototype, not a deployed application.

## 2. Communication requirements: start with the reader's question

A **metric** is a defined measurement or calculation, a **dimension** is a grouping variable, an **encoding** maps a value to a visual mark or property, and a **figure** is the visual composition. A **report** typically preserves a fixed analytical scope and a documented interpretation. A **dashboard** typically combines related views with visible scope, controls and context. A **KPI** is a metric selected to evaluate an objective; not every displayed number is a KPI. A **snapshot** is the particular input and configuration used for one calculation. The term *dashboard* does not automatically imply live data.

Design the requirement before choosing a library. Ask: Who uses the figure? What question should it answer? What action could the reader take? What information could change the interpretation? What must not be inferred? At what size and in what environment will it be viewed? Is exact retrieval needed, or is comparison the goal?

| Reader and task | Suitable view | Essential context |
|---|---|---|
| Engineer investigating failures | Daily rate and denominator, count comparison | Coverage, window, definition, missing periods |
| Technical reviewer reading a Markdown report | Two-panel static figure and data table | Source, sample size, fixed filters, units |
| Analyst exploring a synthetic snapshot | Interactive grouped bars and trend | Current filter, hover values, no-observation state |
| Manager comparing two releases | Side-by-side chart with comparable scales | Same workload, sampling, time span and metric definition |
| Reviewer needing exact numeric values | Labeled data table | Units and denominator, missing-value notation |

An effective design contract for this lesson is: display accepted and rejected observed attempts per service, and rejection rate per fixture day; use one fixed selection of records, annotate missing days, display the sample size, provide a table, and export both a static and interactive view. Do not claim to measure real production reliability. Do not mix different snapshots. Use synthetic data only.

### 2.1 One source of truth

```text
Authorized input fixture + explicit metric definition + filter
                         |
                         v
                  Validate all rows
                         |
                  Filter once, aggregate
                         |
                    Snapshot object
                  /        |        \
                 /         |         \
         Matplotlib     Plotly     Text + JSON
         PNG and SVG    HTML       exact values
                 \         |         /
                  \        |        /
              verify values / inspect output
                         |
               manifest + evidence record
```

Data validation belongs before visualization. Filtering and grouping should not depend on a plotting library unless that behavior is specifically documented and tested. File 03 showed that some Seaborn functions estimate group means automatically. Here we explicitly aggregate once and pass the results into both renderers. This avoids accidental re-aggregation, differences in missing-value behavior and uncertainty defaults. The output has no additional statistical inference. A bar height is a count, not an estimated mean.

## 3. Data and measurement contracts

We retain the same eight synthetic attempts from Files 02–03. The day numbers are ordinal identifiers, not calendar dates. We have no external coverage records. Each row represents one attempt, even if its latency is not measured. Request size is present for cross-file consistency, but it is not used in the report.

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

### 3.1 Calculate before drawing

Let N be observed attempts, R rejected attempts, A accepted attempts and M attempts with recorded latency. Accepted and rejected are exhaustive and exclusive in this fixture. Therefore N = A + R, and N − M is the count of missing latency measurements. The rejection percentage is 100 × R/N for N > 0. If N = 0, the rate is undefined. A mean latency is the sum of measured values divided by M, not by N. `None` represents undefined in Python, `null` in the JSON summary, and a gap in the trend. A missing observation is not an observed zero.

| Scope | N | A | R | R/N (%) | M | Missing latency | Mean latency (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 4 | 3 | 1 | 25 | 4 | 0 | 400 |
| B | 4 | 3 | 1 | 25 | 3 | 1 | 333.333… |
| All | 8 | 6 | 2 | 25 | 7 | 1 | 371.428… |

Check the total measured sum: 100 + 200 + 200 + 300 + 400 + 500 + 900 = 2,600 ms. The mean is 2,600/7. Do not call 371.4 ms a mean for all possible requests: it describes seven measured attempts only. The missing eighth latency may not be representative of the observed seven.

| Day | Observed attempts | Rejections | Rate (%) |
|---:|---:|---:|---:|
| 1 | 2 | 1 | 50 |
| 2 | 2 | 0 | 0 |
| 3 | 0 | 0 | undefined |
| 4 | 2 | 1 | 50 |
| 5 | 2 | 0 | 0 |

Day 3 has zero observed attempts in the fixture, but it is not known whether no traffic occurred or collection was missing. A dashboard must distinguish "no observed data" from "no traffic confirmed" and "collector failed" where coverage evidence exists. Our small fixture has only the first state. A point at zero on Day 2 means there were two observed attempts and neither was rejected.

### 3.2 Rate weighting and sample sizes

Suppose A rejects 1 of 4 and B rejects 1 of 3. Their rates are 25% and 33.333…%. Averaging the percentages gives 29.166…%; combining counts first gives 2/7 × 100 = 28.571…%. The latter is the overall attempt-weighted rate. The former answers a different question (equal weight per service). Similarly an overall mean of means is valid only when weighted by the count of measurements if the intention is the per-observation mean. A chart title such as "average rejection rate" must specify the weighting. The exercise removes r8 to demonstrate that a correct-looking renderer cannot repair a wrongly defined metric.

Small denominators matter. A change from 0/2 to 1/2 is +50 percentage points, but only one additional rejection. Percentage points are absolute differences between percentages; a relative percentage change from zero is undefined. Do not claim significant changes from these small descriptive samples. Do not attach a confidence interval unless its estimand and assumptions are established as in File 03. A label with `n=2` helps make that distinction visible.

### 3.3 Filter contract

The selected scope is `(service, start_day, end_day)`, with inclusive day endpoints. The service is `all`, `A` or `B`. The full report covers days 1–5, including unobserved day 3. A run for B, days 4–5 selects r6 and r8: two accepted, zero rejected, one measured (500 ms), one missing, rate 0%. Filtering to day 3 produces no observed attempts, so the rate and mean are undefined. Counts are zero in the selected observed input. The title, bar groups, trend points, table and manifest must all change together.

Validation precedes filtering. If r1 has malformed latency, selecting service B must not conceal that invalid input. This is a strict snapshot contract; a separate audited quarantine workflow could be appropriate in a larger data pipeline but is not implemented here. The lab accepts an already-loaded list of at most 1,000 records, including an empty list; exact fields, unique short ASCII alphanumeric IDs, bounded days, size and latency, valid categories, and integer measurements excluding bool. It does not parse arbitrary files or enforce a byte limit on prior ingestion. Use only local small fixtures. No personal data, secrets or real customer payloads.

## 4. Visual hierarchy, titles, labels and annotation

Visual hierarchy is how a reader prioritizes information. The main claim or question should be easiest to find, the plot should occupy most of the space, axes and legends should clarify marks, and secondary context should remain readable. A well-structured chart requires less effort to decode. Avoid background illustrations, decorative three-dimensional effects, busy grids, repeated labels and irrelevant badges.

A report-oriented title can convey the observed finding ("Both services recorded one rejected attempt in the fixture"), followed by a scope subtitle ("Eight observed attempts; days 1–5; synthetic data"). A dashboard-oriented panel title is often stable ("Outcome counts by service") because data and filters can change. An auto-generated narrative headline must be recalculated from the snapshot; otherwise a filter could make it false. We use descriptive, stable titles and a dynamic scope caption rather than hardcoded conclusions.

A practical figure checklist:

| Element | Question it answers | Example |
|---|---|---|
| Headline or title | What is this about? | Daily rejection rate |
| Subtitle | What is the scope? | Synthetic fixture v1, all services, days 1–5 |
| X-axis label | What do horizontal positions mean? | Fixture day (ordinal) |
| Y-axis label | What quantity and unit? | Rejected attempts (%) |
| Legend or direct labels | Which series is which? | Accepted solid; rejected hatched |
| Annotation | What requires special explanation? | No observations, n=2 |
| Caption | What calculation and context? | Rejected/attempts × 100; coverage unknown |
| Source and companion data | Can the result be checked? | Versioned summary and input hash |

Avoid vague titles such as "Performance", unlabeled percentages, and unlabeled time zones in real timestamps. An annotation must not cover a data point or misrepresent missingness. Use a coordinate system appropriate to its meaning: annotate at a data coordinate for an observation, and use an offset in display points to keep text separated from the mark. In Matplotlib `xy` is the observation and `xytext` plus `textcoords='offset points'` moves the text by a physical offset. An arrow is useful only if the connection is not clear. Inspect annotations after changing axes or filters. A note at the bottom of a missing day is not a zero-valued data point; our trend contains no marker at that day.

A legend may be preferable when many marks share semantics. Direct labels reduce eye movement for small numbers of marks. Use consistent names, order and patterns across panels. Keep only necessary labels; four bars can display four counts, whereas a 1,000-point scatter plot should not label every point. For report figures, inspect them at the size where the reader will actually see them (not only zoomed in on a developer monitor).

## 5. Comparisons, units and scale integrity

Two bars of heights 20 and 40 should have lengths in a 1:2 ratio on an ordinary linear bar chart with baseline zero. A baseline at 19 makes their visible lengths 1 and 21, suggesting a misleading 21-fold difference. Keep a meaningful zero baseline for counts and proportions shown as bars. A line chart or dot plot can use a narrower range where needed to resolve changes, but label the range and ensure the reader understands the comparison. Do not truncate in order to dramatize ordinary movement.

In this lesson, daily percentages are plotted on identical ticks 0, 25, 50, 75, 100. We allow a small amount of padding outside 0–100 so marks and labels are not clipped; the data contract still forbids rates outside that interval. The count panel begins at zero and uses integer ticks. It derives its upper limit from the selected counts. If two exports with different filters are juxtaposed to compare absolute heights, choose a common upper bound based on both datasets or use a table; do not infer relative count magnitude from differently scaled panels. For a pair of panels intended to be directly compared, use a shared scale (`sharey=True` in applicable Matplotlib subplots), consistent dimensions and identical units.

### 5.1 Units and scales

- 1,000 ms = 1 s. A chart containing values in milliseconds must not label them as seconds. Convert the values or keep the original label. A latency of 500 ms is 0.5 s, not 500 s.
- 1 KiB = 1,024 bytes, whereas 1 kB = 1,000 bytes under decimal units. Define the unit when it matters; do not label a binary count as a decimal one.
- A fraction of 0.25 is 25%, not 0.25%. Our summary stores a percentage already multiplied by 100. A formatting operation must not multiply it again.
- Log scales are useful for multiplicative changes over orders of magnitude. Ordinary logarithmic axes cannot represent zero or negative values. Do not add an arbitrary epsilon without documenting how it changes the data and interpretation. Prefer a linear scale for the count and rate views here.
- Avoid dual y-axes when they imply relationships through arbitrarily chosen scales. Separate aligned panels are often clearer. Different units need explicit labels, and the panels must share the same scope.

### 5.2 Common misleading designs and repair

| Defect | Consequence | Repair |
|---|---|---|
| Line between days 2 and 4 across missing day 3 | Implies measured transition across unobserved interval | Preserve day 3 as a gap; `connectgaps=False` |
| Rate calculated using only measured latencies | Excludes attempts without latency, changing denominator | Use all selected attempts |
| Unweighted mean of group rates | Changes population weighting | Combine counts, then divide |
| Different windows in cards and charts | Reader compares unlike populations | Use one snapshot/filter contract |
| Hardcoded headline | Becomes false after filter change | Stable title or recomputed message |
| A red/green-only outcome legend | Meaning disappears for some readers | Redundant labels, patterns and contrast |
| Hover-only context | Lost in printed report or keyboard/screen-reader use | Visible caption and text equivalent |
| Smoothing or interpolation without disclosure | Invents intermediate values or hides spikes | Show raw observations or document transformation |
| Mean only for skewed latency | Conceals tail behavior | Add distribution and sample size when needed (File 02) |
| No source, period or definition | Results cannot be independently reconstructed | Caption and evidence manifest |

Do not infer causation from trend alignment or treat a selected day as representative of all days. An observed 0% rejection rate for two attempts is not a claim of perfect reliability.

## 6. Dashboard-oriented views and state

Think of a dashboard as a set of coordinated analytical views. A **filter** restricts the records that contribute to a calculation; a **zoom** changes a viewport; a **legend toggle** changes visible traces. Zoom and legend toggles in a standalone Plotly chart do not automatically recalculate a KPI or select a new underlying dataset. This distinction is crucial. If the viewer hides the rejected bars, the report still has two observed rejected attempts. A change to the service selection must instead produce a new snapshot and recompute all dependent metrics. The CLI in the lab demonstrates this behavior by generating separate exports with explicit filters, not by implementing browser-side cross-filter callbacks.

A useful analytical dashboard order is context/filter → key measures → comparison → trend → explanatory table. Provide meaningful defaults, visible active filters, clear empty states, consistent metric definitions, and a way to access exact values. Do not have a "last updated now" stamp when the data is an older snapshot. In a real time-based report distinguish collection time, event time, report generation time and data freshness. A rendered figure is not proof of fresh collection. Our input has ordinal days and no actual timestamp, so we do not manufacture one.

A simple static and interactive design for this task:

```text
+----------------------------------------------------+
| Synthetic fixture | service | inclusive day window |
| Observed attempts | rejected | rate | coverage note|
+----------------------------------------------------+
| Grouped count bars (accepted and rejected)          |
+----------------------------------------------------+
| Daily rate, no-observation gap, denominators         |
+----------------------------------------------------+
| Companion exact-value table and data-source note     |
+----------------------------------------------------+
```

The static PNG and SVG fix the chart state at publication. The interactive HTML retains trace metadata, hover, pan and zoom capabilities in a compatible browser. It shows denominator details on hover. It contains no service selector; the explicit CLI generates a new view for a different filter. The separate Markdown description is accessible as text even if JavaScript is disabled. In a real product the description and figures must be presented together, not hidden in an unrelated download. Test the actual embedding environment.

A dashboard does not become production-ready just because it has interactive charts. Authentication, authorization, data refresh, cache invalidation, operational alerting, privacy review, accessible keyboard controls, versioned metric definitions and performance under concurrent users are separate concerns. Later disciplines own their implementation.

## 7. Color, readability and accessibility

Accessibility means more people can perceive, understand and use the information. Color is one encoding, not the only encoding. For categorical series select distinguishable colors, for ordered magnitude use an ordered sequential palette, and for deviations around a meaningful center use a diverging palette. Avoid rainbow palettes for ordered magnitude because perceived brightness and hue can create false boundaries. A red-versus-green distinction is not reliable for all viewers. Use patterns, markers, direct labels and position in addition to color. Our accepted bars are dark blue and solid; rejected bars use dark orange and hatching. Legends show these patterns. The daily trend uses one color with markers and explicit sample-size labels.

**Contrast** is the difference in relative luminance between foreground and background. For web-oriented work, WCAG AA generally requires 4.5:1 for ordinary text and 3:1 for large text (as defined by the standard), subject to exceptions, and 3:1 for non-text visual information required to identify graphical objects or controls against adjacent colors, where applicable. These are not universal print certification rules. Compliance requires evaluating the actual context, including interaction states, adjacent marks, text size and alternatives. The white-background figures use dark ink and dark fills, but the chosen palette alone does not prove conformance.

For intuition, relative luminance for sRGB is calculated by first converting each normalized channel to linear light: if c ≤ 0.04045, use c/12.92; otherwise use ((c+0.055)/1.055)^2.4. Then L = 0.2126 R + 0.7152 G + 0.0722 B using linear channels. The contrast ratio is (lighter L + 0.05)/(darker L + 0.05). White has L = 1, black has L = 0, so the ratio is 21:1. This is a way to reason about contrast, not a substitute for visual inspection. Test the hatching and adjacent bars in grayscale, and inspect text against the background. Large plot labels must remain readable when downscaled.

For a complex image, use a short alt description plus a nearby longer text equivalent or data table. Example Markdown embedding (after producing the file in the chosen workspace):

```markdown
![Observed outcome counts and daily rejection rates; day 3 has no observations.](full/quality.png)

Both services have three accepted and one rejected observed attempt. The overall rate is 2/8 = 25%. Day 3 has no observed records; coverage is unknown.

[Exact values, scope and definitions](full/description.md)
```

Do not use an alt description such as "graph.jpg" or make a screen reader read hundreds of raw points when a concise description plus table is more useful. Provide units and missing states in the text alternative. A chart can have accessible labels but still be inaccessible if the surrounding page hides the table or requires hover to understand the main finding. The lab exports the companion table, not an accessibility-certified application. Test actual assistive technologies, responsive layout, keyboard and contrast separately when publishing.

## 8. Formats, resolution, file size and export

A **raster** image is a grid of pixels (e.g., PNG). A **vector** format stores geometric descriptions such as paths and text (e.g., SVG). SVG may also embed raster images; not every artist in a vector file is necessarily vector. An interactive HTML file is a document containing data and JavaScript rendering instructions, not just a screenshot.

| Format | Typical use | Important trade-offs |
|---|---|---|
| PNG | Markdown, slide image, static report | Lossless compression; fixed pixels; widely supported |
| SVG | Scalable diagrams and technical figures | Paths/text; can become large with many marks; fonts and viewer compatibility matter; treat as active/untrusted content where appropriate |
| PDF figure | Print-oriented document workflow | Can include vectors and raster elements; font embedding/viewer behavior matter |
| JPEG | Photographs where lossy compression is acceptable | Artifacts around text and lines; generally not first choice for charts |
| Self-contained Plotly HTML | Offline interactive analytical view | Bundles JS and data; larger files; requires compatible browser and allowed scripting |
| JSON summary | Machine-readable exact values | No visual presentation; useful for audits and regeneration |

### 8.1 Size and DPI

The figure size is expressed in inches. DPI is dots per inch, which for the PNG output sets the relationship between figure size and pixel dimensions. If no bounding-box cropping or other adjustments occur, width in pixels = width in inches × DPI, and height in pixels = height in inches × DPI. For an 8 × 6.5 inch figure at 150 DPI, the raster is 1,200 × 975 pixels (1,170,000 pixels). At 300 DPI, it is 2,400 × 1,950 (4,680,000 pixels), four times as many pixels. An uncompressed 4-channel RGBA pixel buffer for the first is approximately 4,680,000 bytes (4.46 MiB); the actual PNG is compressed and may be far smaller, and total process memory includes more than the pixel buffer. This is not a peak-memory benchmark. DPI metadata alone does not create more detail; increasing the rendering pixel count changes raster resolution. A report viewed at small physical size needs appropriate fonts and layout, not just a larger raster.

`fig.savefig(handle, format='png', dpi=150, facecolor='white')` renders the explicit figure to an open binary stream. `format` is necessary because a file object has no reliable format inference from its name. If using a path, Matplotlib can infer format from a recognized suffix. `bbox_inches='tight'` may shrink or expand the exported bounding box around the artists; it is useful when cropping blank space but can change pixel dimensions. This lab uses constrained layout and no tight cropping so the nominal dimensions can be tested exactly with Pillow. If you need a precise publication dimension, verify the actual output rather than assuming. Use a figure-specific `rc_context` instead of modifying global style for unrelated plots.

SVG is scalable for vector elements. The DPI still affects any rasterized artists inside SVG or PDF. In this lab `svg.fonttype='none'` leaves text as text, which improves text retrieval in suitable viewers but may depend on installed fonts and does not guarantee accessible semantics. Converting text to paths can improve visual consistency but sacrifices text selection/search in many viewers. Test target platforms. Avoid opening unknown SVG or HTML as trusted content.

### 8.2 HTML trade-offs

`fig.to_html(full_html=True, include_plotlyjs=True, div_id='quality-report')` creates a complete HTML string with an embedded Plotly.js bundle. It supports offline use if the browser permits scripts. `include_plotlyjs='cdn'` reduces output size but adds a network dependency. `include_plotlyjs=False` assumes a host document supplies a compatible library; it is not a standalone offline file. The fixed `div_id` is suitable for one isolated chart per document; avoid duplicate IDs when embedding multiple charts. `config={'responsive': True, 'displaylogo': False}` requests responsive resizing and hides the Plotly logo in the modebar; fixed height and long text still need small-screen testing. Plotly static export via `write_image` depends on a compatible image-export setup (e.g., Kaleido and, for relevant versions, Chrome/Chromium). We use Matplotlib for the static output, so the core lab does not require that extra setup.

HTML may contain every data point, `customdata`, labels, metadata and JavaScript, even if a mark is invisible or filtered by the legend. Never treat client-side hiding as access control. Aggregate or redact before creating the figure, enforce authorized access outside the figure, and check the exported file and any companion JSON. Here the Plotly Figure receives only service aggregates, daily rates and count pairs, not record IDs or raw latencies. Small group aggregates can still be sensitive in real systems, so this teaching decision is not a general anonymization guarantee. Avoid third-party network resources for private charts unless expressly permitted.

### 8.3 Figure lifecycle and safe publication

Matplotlib retains references to pyplot-managed figures; close the Figure in a `finally` block after exporting. A reusable plotting function that returns a Figure transfers ownership to its caller on success, but should close it on a failure while constructing it. `plt.close(fig)` unregisters it from pyplot; references held elsewhere can still retain memory. Plotly figures are Python objects, not pyplot figures; let ordinary Python object lifetime manage them. Opening browser tabs is a separate concern.

Create a fresh output directory inside a private workspace. Use exclusive creation (`xb`) to avoid replacing an existing file. Do not accept arbitrary paths from untrusted parties; this lab is a local, trusted operator workflow. A manifest is written last and contains the expected names, hashes and byte counts. Absence of a manifest means incomplete output; a present manifest must be parsed and checked. This is not transactional or crash-atomic publication, does not guarantee fsync durability, and does not defeat concurrent malicious symlink manipulation. Production atomic release and path hardening are out of scope. On failure do not publish the partial output; inspect your private directory and retry with a new one. Never remove an unfamiliar directory automatically.

## 9. Reproducibility and evidence linkage

Reproducibility involves the inputs, metric definitions, configuration, code version, dependencies, and execution environment. A stable filename is useful only inside a scope-aware release directory. The lab uses `full/quality.png`, `filtered/quality.png`, etc., with explicit filters recorded in each `manifest.json`. In real reports use a versioned run identifier, sanitized scope and an authorized timestamp as appropriate. Do not rely on a timestamp alone to prove what was computed.

Two notions must be separated:

- **Semantic reproducibility:** same metric values and equivalent visual mappings for the same validated input and selection. Reversing the order of rows in this fixture should not alter the snapshot. Sorting by the unique ID and serializing with `sort_keys=True`, compact separators and `allow_nan=False` defines a repeatable canonicalization for this narrow input schema.
- **Byte-for-byte reproducibility:** exact identical bytes of PNG, SVG or HTML across runs. This can vary with fonts, backends, library versions, metadata, platform and randomly generated element IDs. We test file integrity per run and semantic equality, not cross-platform identical bytes. A hash of a different rendering can legitimately differ while the values remain identical.

The input SHA-256 hashes the entire validated input in canonical order (not the selected rows), while the filter differentiates reports. The output manifest hashes each artifact. Hashes help detect modification; they are not authentication, a digital signature or proof of original data truth. A malicious party can replace both file and manifest. Record your source revision or source-file hash, environment snapshot, fixture version, selected scope and actual command in the learner evidence record. Our generated manifest records the main package versions, Python, platform name and backend; use `pip freeze` as a supplemental environment snapshot. It is not a portable lockfile or proof of fresh environment reproduction.

## 10. Guided setup and practical implementation

### 10.1 Environment

Install from your approved package source in a fresh private workspace; this is the chosen teaching baseline, not a claim that these are the latest package versions. `python` below must refer to the intended Python 3.13 interpreter. If you use Windows and Python launcher, `py -3.13 -m venv .venv` is an alternative to the first command. Activate only if allowed by your local shell policy.

```bash
python --version
python -m venv .venv
```

POSIX shell: `source .venv/bin/activate`. Windows PowerShell: `.venv\Scripts\Activate.ps1` (if permitted). Alternatively use `.venv/bin/python` or `.venv\Scripts\python.exe` explicitly instead of `python` below.

```bash
python -m pip install matplotlib==3.10.8 plotly==6.5.2 Pillow==12.3.0
python -m pip check
python -m pip freeze
python -c "import sys, matplotlib, plotly, PIL; print(sys.executable, matplotlib.__version__, plotly.__version__, PIL.__version__)"
```

All these packages are third-party. Pillow reads the generated small PNG in the tests. The batch entry point selects the noninteractive Agg backend before pyplot. If installation fails, check the interpreter and package compatibility first; do not disable TLS verification, use unknown packages, or modify your system interpreter. If a package or version is unavailable, record the blocker or choose a compatible version with explicit reruns and documentation. No cloud, API key, browser automation or paid service is required.

Create these three Python files in your private lab folder, not in the canonical curriculum tree. Predict the oracle in Section 3 first. Copy exactly, then explain every function. The following complete scripts constitute a small report-generation lab, not the module's full reproducible notebook project.

### 10.2 `report_data.py` — validate, filter and aggregate

Pure calculation logic belongs outside the plotting functions. `fixture()` creates fresh dictionaries; `validate()` checks the contract; `metrics()` calculates counts, rates and means on already validated rows; `snapshot()` applies a single selection and constructs a schema-versioned dictionary. `metrics()` is a helper whose caller must provide validated rows. `canonical_bytes()` defines a simple stable JSON representation for these data types, not a universal canonical JSON standard. `sorted(..., key=...)` avoids mutating the caller's list. The explicit error checks remain active under optimized Python.

```python
"""Validated synthetic report snapshot. No external I/O."""
from hashlib import sha256
import json
from statistics import mean

FIELDS = ('id', 'day', 'service', 'outcome', 'size_kib', 'latency_ms')
SERVICES = ('A', 'B')
DAYS = tuple(range(1, 6))


def fixture():
    values = [
        ('r1', 1, 'A', 'accepted', 1, 100),
        ('r2', 1, 'B', 'rejected', 2, 200),
        ('r3', 2, 'A', 'accepted', 2, 200),
        ('r4', 2, 'B', 'accepted', 3, 300),
        ('r5', 4, 'A', 'rejected', 4, 400),
        ('r6', 4, 'B', 'accepted', 5, 500),
        ('r7', 5, 'A', 'accepted', 6, 900),
        ('r8', 5, 'B', 'accepted', 7, None),
    ]
    return [dict(zip(FIELDS, row, strict=True)) for row in values]


def bounded_int(value, low, high):
    return type(value) is int and low <= value <= high


def validate(rows):
    if type(rows) is not list or len(rows) > 1000:
        raise ValueError('expected an already-loaded list of at most 1000 rows')
    seen = set()
    for row in rows:
        if type(row) is not dict or set(row) != set(FIELDS):
            raise ValueError('invalid schema')
        key = row['id']
        if (type(key) is not str or not 1 <= len(key) <= 32
                or not key.isascii() or not key.isalnum() or key in seen):
            raise ValueError('invalid or duplicate id')
        seen.add(key)
        if row['service'] not in SERVICES or row['outcome'] not in ('accepted', 'rejected'):
            raise ValueError('invalid category')
        if not bounded_int(row['day'], 1, 5) or not bounded_int(row['size_kib'], 0, 1000):
            raise ValueError('invalid day or size')
        if row['latency_ms'] is not None and not bounded_int(row['latency_ms'], 0, 10000):
            raise ValueError('invalid latency')


def metrics(rows):
    n = len(rows)
    rejected = sum(row['outcome'] == 'rejected' for row in rows)
    latencies = [row['latency_ms'] for row in rows if row['latency_ms'] is not None]
    return dict(attempts=n, accepted=n-rejected, rejected=rejected,
                reject_pct=100*rejected/n if n else None,
                measured=len(latencies), missing=n-len(latencies),
                mean_ms=mean(latencies) if latencies else None)


def canonical_bytes(value):
    return json.dumps(value, sort_keys=True, separators=(',', ':'),
                      allow_nan=False).encode('utf-8')


def snapshot(rows, service='all', start=1, end=5):
    validate(rows)  # Validate before filtering; never hide invalid input.
    if service not in ('all', *SERVICES):
        raise ValueError('unknown service filter')
    if not bounded_int(start, 1, 5) or not bounded_int(end, start, 5):
        raise ValueError('invalid day window')
    selected = [r for r in rows if start <= r['day'] <= end
                and (service == 'all' or r['service'] == service)]
    groups = SERVICES if service == 'all' else (service,)
    return dict(schema='quality-report-v1', source='synthetic-fixture-v1',
                input_sha256=sha256(canonical_bytes(sorted(rows, key=lambda r: r['id']))).hexdigest(),
                filter=dict(service=service, start=start, end=end),
                total=metrics(selected),
                by_service=[dict(service=s, **metrics([r for r in selected if r['service']==s]))
                            for s in groups],
                by_day=[dict(day=d, **metrics([r for r in selected if r['day']==d]))
                        for d in range(start, end+1)])
```


### 10.3 `report_figures.py` — figure construction and export

This module takes the already validated snapshot and owns rendering and output. It deliberately uses Matplotlib and Plotly graph objects without a second aggregation or additional Pandas/Seaborn dependency. `static_figure` transfers ownership on success; `export_report` closes it in `finally`. `interactive_figure` uses the same data with explicit traces and hover metadata. All artifact paths are fixed inside a caller-owned new directory. The manifest is the last file written. Read through the code and trace the full and empty cases before running.

```python
"""Render one summary to static and interactive report artifacts."""
import argparse
from hashlib import sha256
from pathlib import Path
import platform
from xml.sax.saxutils import escape

import matplotlib
matplotlib.use('Agg')  # Batch entry point, before pyplot.
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator
import plotly
from plotly.subplots import make_subplots
import plotly.graph_objects as go

from report_data import canonical_bytes, fixture, snapshot

BLUE = '#174A73'
ORANGE = '#9A4600'
INK = '#202124'


def rate_text(value):
    return 'undefined' if value is None else f'{value:.1f}%'


def caption(s):
    f, t = s['filter'], s['total']
    return (f"Synthetic fixture v1 | service: {f['service']} | days {f['start']}–{f['end']} inclusive\n"
            f"Observed attempts: {t['attempts']}; rejected: {t['rejected']}; "
            f"rate: {rate_text(t['reject_pct'])}; measured latency: {t['measured']}/{t['attempts']}\n"
            'Rate = rejected / attempts × 100; gaps = no observed attempts (coverage unknown).')


def static_figure(s):
    with plt.rc_context({'font.size': 10, 'text.color': INK, 'axes.labelcolor': INK,
                         'xtick.color': INK, 'ytick.color': INK, 'svg.fonttype': 'none'}):
        fig, axes = plt.subplots(2, 1, figsize=(8, 6.5), layout='constrained')
        try:
            counts, rates = axes
            names = [g['service'] for g in s['by_service']]
            accepted = [g['accepted'] for g in s['by_service']]
            rejected = [g['rejected'] for g in s['by_service']]
            x = list(range(len(names)))
            b1 = counts.bar([i-.2 for i in x], accepted, .4, color=BLUE, label='Accepted')
            b2 = counts.bar([i+.2 for i in x], rejected, .4, color=ORANGE,
                            hatch='//', edgecolor=INK, label='Rejected')
            counts.bar_label(b1, padding=3)
            counts.bar_label(b2, padding=3)
            counts.set(xticks=x, xticklabels=names, ylabel='Attempts (count)',
                       ylim=(0, max(1, max(accepted+rejected))*1.5),
                       title='Outcome counts by service', xlabel='Service')
            counts.yaxis.set_major_locator(MaxNLocator(integer=True))
            counts.legend(loc='upper right', ncols=2)
            days = [g['day'] for g in s['by_day']]
            values = [g['reject_pct'] if g['reject_pct'] is not None else float('nan')
                      for g in s['by_day']]
            rates.plot(days, values, marker='o', color=BLUE, label='Observed rejection rate')
            rates.set(xticks=days, xlim=(days[0]-.3, days[-1]+.3), ylim=(-5,105),
                      yticks=[0,25,50,75,100], ylabel='Rejected attempts (%)',
                      xlabel='Fixture day (ordinal)', title='Daily rejection rate')
            for g in s['by_day']:
                if g['reject_pct'] is None:
                    rates.annotate('No observations', (g['day'], 0), xytext=(0, 9),
                                   textcoords='offset points', ha='center', fontsize=8, rotation=90)
                else:
                    rates.annotate(f"n={g['attempts']}", (g['day'], g['reject_pct']),
                                   xytext=(0, 8 if g['reject_pct'] <= 85 else -13),
                                   textcoords='offset points', ha='center', fontsize=8)
            for ax in axes:
                ax.set_axisbelow(True)
                ax.grid(axis='y', alpha=.25)
            fig.suptitle(caption(s), fontsize=10, ha='left', x=.03)
            return fig
        except BaseException:
            plt.close(fig)
            raise


def interactive_figure(s):
    groups, days = s['by_service'], s['by_day']
    fig = make_subplots(rows=2, cols=1, subplot_titles=('Outcome counts by service',
                                                       'Daily rejection rate'), vertical_spacing=.22)
    for field, name, color, pattern in [('accepted','Accepted',BLUE,''),
                                         ('rejected','Rejected',ORANGE,'/')]:
        fig.add_trace(go.Bar(x=[g['service'] for g in groups], y=[g[field] for g in groups],
                             name=name, marker=dict(color=color, pattern=dict(shape=pattern)),
                             text=[g[field] for g in groups], textposition='outside',
                             hovertemplate='Service %{x}: %{y} attempts<extra>%{fullData.name}</extra>'),
                      row=1, col=1)
    fig.add_trace(go.Scatter(x=[g['day'] for g in days], y=[g['reject_pct'] for g in days],
                             customdata=[[g['rejected'],g['attempts']] for g in days],
                             mode='lines+markers', connectgaps=False, name='Rejection rate',
                             line=dict(color=BLUE),
                             hovertemplate='Day %{x}: %{y:.1f}% (%{customdata[0]}/%{customdata[1]})<extra></extra>'),
                  row=2, col=1)
    for g in days:
        if g['reject_pct'] is None:
            fig.add_annotation(x=g['day'], y=0, text='No observations', showarrow=False,
                               yshift=15, textangle=-90, yanchor='bottom', row=2, col=1)
    upper = max(1, max(g[k] for g in groups for k in ('accepted','rejected')))*1.5
    fig.update_yaxes(title_text='Attempts (count)', range=[0,upper], dtick=max(1, (int(upper)+5)//6), row=1,col=1)
    fig.update_xaxes(title_text='Service', type='category', row=1,col=1)
    fig.update_yaxes(title_text='Rejected attempts (%)', range=[-5,105], tickvals=[0,25,50,75,100],row=2,col=1)
    fig.update_xaxes(title_text='Fixture day (ordinal)', tickmode='array',
                     tickvals=[g['day'] for g in days], range=[days[0]['day']-.3,days[-1]['day']+.3],row=2,col=1)
    fig.update_layout(template='plotly_white', barmode='group', height=720,
                      title=dict(text='<br>'.join(escape(line) for line in caption(s).splitlines()), font=dict(size=14)),
                      margin=dict(t=150,b=115,l=75,r=35), legend=dict(orientation='h',y=-.20,x=0),
                      font=dict(color=INK))
    return fig


def text_table(s):
    lines = ['# Data-quality figure: text equivalent', '', caption(s), '',
             'Counts and rates below describe observed records, not population estimates.', '',
             '| Service | Attempts | Accepted | Rejected | Rejection rate | Measured | Missing | Mean (ms) |',
             '|---|---:|---:|---:|---:|---:|---:|---:|']
    for g in s['by_service']:
        avg = 'undefined' if g['mean_ms'] is None else f"{g['mean_ms']:.1f}"
        lines.append(f"| {g['service']} | {g['attempts']} | {g['accepted']} | {g['rejected']} | {rate_text(g['reject_pct'])} | {g['measured']} | {g['missing']} | {avg} |")
    lines.extend(['', '| Day | Rejected | Attempts | Rejection rate |', '|---:|---:|---:|---:|'])
    for g in s['by_day']:
        lines.append(f"| {g['day']} | {g['rejected']} | {g['attempts']} | {rate_text(g['reject_pct'])} |")
    lines.extend(['', 'A day without observed records has an undefined rate, not a zero rate.'])
    return '\n'.join(lines)+'\n'


def write_bytes(path, data):
    with path.open('xb') as f:
        f.write(data)


def export_report(s, out):
    # Caller supplies a fresh directory within a private workspace.
    # A directory without manifest.json is incomplete, not a valid release.
    out = Path(out)
    out.mkdir(exist_ok=False)
    fig = static_figure(s)
    try:
        for fmt in ('png','svg'):
            with (out/f'quality.{fmt}').open('xb') as handle:
                with plt.rc_context({'svg.fonttype': 'none'}):
                    fig.savefig(handle, format=fmt, dpi=150, facecolor='white')
    finally:
        plt.close(fig)
    interactive = interactive_figure(s)
    html = interactive.to_html(full_html=True, include_plotlyjs=True,
                               div_id='quality-report', config={'responsive': True, 'displaylogo': False})
    write_bytes(out/'quality.html', html.encode('utf-8'))
    write_bytes(out/'summary.json', canonical_bytes(s)+b'\n')
    write_bytes(out/'description.md', text_table(s).encode('utf-8'))
    names = ('quality.png','quality.svg','quality.html','summary.json','description.md')
    manifest = {'schema':'report-manifest-v1', 'filter':s['filter'], 'source':s['source'],
                'input_sha256':s['input_sha256'], 'python':platform.python_version(),
                'matplotlib':matplotlib.__version__, 'plotly':plotly.__version__,
                'platform':platform.system(), 'backend':matplotlib.get_backend(),
                'artifacts':{n:{'sha256':sha256((out/n).read_bytes()).hexdigest(),
                                'bytes':(out/n).stat().st_size} for n in names}}
    # Manifest is last; exclusive creation, not crash-atomic publication.
    write_bytes(out/'manifest.json', canonical_bytes(manifest)+b'\n')
    return manifest


def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument('output', type=Path, help='new directory inside private scratch workspace')
    p.add_argument('--service', choices=['all','A','B'], default='all')
    p.add_argument('--start', type=int, default=1)
    p.add_argument('--end', type=int, default=5)
    args = p.parse_args()
    s = snapshot(fixture(), args.service, args.start, args.end)
    manifest = export_report(s, args.output)
    print(f"Exported {len(manifest['artifacts'])} artifacts and manifest")


if __name__ == '__main__':
    main()
```


### 10.4 `test_report.py` — verify semantics and artifacts

These tests calculate independent expected results rather than asking the renderer whether it succeeded. They also check a real PNG/SVG/HTML export, no-clobber behavior and a simulated save failure. `unittest.mock.patch` simulates only the failure path.

```python
import hashlib
import json
from pathlib import Path
import tempfile
import unittest
from unittest.mock import patch
import xml.etree.ElementTree as ET

from PIL import Image
from report_data import fixture, snapshot
from report_figures import static_figure, interactive_figure, export_report, text_table
import matplotlib.pyplot as plt


class ReportTests(unittest.TestCase):
    def test_oracle(self):
        s = snapshot(fixture())
        self.assertEqual(s['total']['attempts'], 8)
        self.assertEqual(s['total']['accepted'], 6)
        self.assertEqual(s['total']['rejected'], 2)
        self.assertEqual(s['total']['reject_pct'], 25)
        self.assertEqual(s['total']['measured'], 7)
        self.assertEqual(s['total']['missing'], 1)
        self.assertAlmostEqual(s['total']['mean_ms'], 2600/7)
        self.assertEqual([g['mean_ms'] for g in s['by_service']], [400, 1000/3])

    def test_daily_and_reconciliation(self):
        s = snapshot(fixture())
        self.assertEqual([g['reject_pct'] for g in s['by_day']], [50,0,None,50,0])
        for key in ('attempts','accepted','rejected','measured','missing'):
            self.assertEqual(sum(g[key] for g in s['by_day']), s['total'][key])
            self.assertEqual(sum(g[key] for g in s['by_service']), s['total'][key])

    def test_filter(self):
        s = snapshot(fixture(), 'B', 4, 5)
        self.assertEqual(s['total']['attempts'], 2)
        self.assertEqual(s['total']['reject_pct'], 0)
        self.assertEqual(s['total']['mean_ms'], 500)
        self.assertEqual(s['total']['missing'], 1)
        self.assertEqual([g['service'] for g in s['by_service']], ['B'])
        self.assertIn('service: B | days 4–5', text_table(s))

    def test_empty_and_unmeasured(self):
        s = snapshot(fixture(), start=3, end=3)
        self.assertEqual(s['total']['attempts'], 0)
        self.assertIsNone(s['total']['reject_pct'])
        self.assertIsNone(snapshot([])['total']['mean_ms'])
        s = snapshot(fixture(), 'B', 5, 5)
        self.assertEqual(s['total']['reject_pct'], 0)
        self.assertIsNone(s['total']['mean_ms'])

    def test_reject_bad_input_even_outside_filter(self):
        rows = fixture()
        rows[0]['latency_ms'] = True
        with self.assertRaises(ValueError):
            snapshot(rows, 'B')
        rows = fixture()
        rows.append(rows[0].copy())
        with self.assertRaises(ValueError):
            snapshot(rows)
        for args in [('Z',1,5),('all',4,2),('all',True,5)]:
            with self.assertRaises(ValueError):
                snapshot(fixture(), *args)

    def test_weighted_rate(self):
        rows = fixture()[:-1]
        s = snapshot(rows)
        self.assertAlmostEqual(s['total']['reject_pct'], 200/7)
        avg = sum(g['reject_pct'] for g in s['by_service'])/2
        self.assertNotAlmostEqual(avg, s['total']['reject_pct'])

    def test_semantic_reproducibility(self):
        rows = fixture()
        self.assertEqual(snapshot(rows), snapshot(list(reversed(rows))))
        rows[0]['latency_ms'] = 101
        self.assertNotEqual(snapshot(rows)['input_sha256'], snapshot(fixture())['input_sha256'])

    def test_static_values(self):
        fig = static_figure(snapshot(fixture()))
        try:
            counts, rates = fig.axes
            self.assertEqual([p.get_height() for p in counts.containers[0]], [3,3])
            self.assertEqual([p.get_height() for p in counts.containers[1]], [1,1])
            y = rates.lines[0].get_ydata()
            self.assertEqual([y[i] for i in (0,1,3,4)], [50,0,50,0])
            self.assertNotEqual(y[2], y[2])  # NaN: gap, not zero.
            self.assertEqual(counts.get_ylim()[0], 0)
            self.assertEqual(list(rates.get_yticks()), [0,25,50,75,100])
        finally:
            plt.close(fig)

    def test_empty_ticks_and_annotations(self):
        fig = static_figure(snapshot(fixture(), start=3, end=3))
        try:
            self.assertTrue(all(float(t).is_integer() for t in fig.axes[0].get_yticks()))
            self.assertEqual([t.get_text() for t in fig.axes[1].texts], ['No observations'])
        finally:
            plt.close(fig)
        fig = static_figure(snapshot(fixture(), 'B', 4, 5))
        try:
            self.assertEqual([t.get_text() for t in fig.axes[1].texts], ['n=1', 'n=1'])
        finally:
            plt.close(fig)

    def test_interactive_values_and_no_raw_ids(self):
        fig = interactive_figure(snapshot(fixture()))
        self.assertEqual(list(fig.data[0].y), [3,3])
        self.assertEqual(list(fig.data[1].y), [1,1])
        self.assertEqual(list(fig.data[2].y), [50,0,None,50,0])
        self.assertFalse(fig.data[2].connectgaps)
        self.assertEqual(list(fig.data[2].customdata[0]), [1,2])
        self.assertEqual(list(fig.layout.yaxis2.range), [-5,105])
        self.assertNotIn('"r1"', fig.to_json())

    def test_exports_manifest_and_no_overwrite(self):
        before = plt.get_fignums()
        with tempfile.TemporaryDirectory() as d:
            out = Path(d)/'run'
            m = export_report(snapshot(fixture()), out)
            self.assertEqual(json.loads((out/'manifest.json').read_text()), m)
            with Image.open(out/'quality.png') as im:
                self.assertEqual(im.size, (1200,975))
                im.verify()
            root = ET.parse(out/'quality.svg').getroot()
            self.assertTrue(root.tag.endswith('svg'))
            self.assertTrue(any(e.tag.endswith('}text') for e in root.iter()))
            self.assertIn('quality-report', (out/'quality.html').read_text(encoding='utf-8'))
            for name, meta in m['artifacts'].items():
                b = (out/name).read_bytes()
                self.assertEqual(hashlib.sha256(b).hexdigest(), meta['sha256'])
                self.assertEqual(len(b), meta['bytes'])
            with self.assertRaises(FileExistsError):
                export_report(snapshot(fixture()), out)
        self.assertEqual(plt.get_fignums(), before)

    def test_failure_cleanup(self):
        before = plt.get_fignums()
        with tempfile.TemporaryDirectory() as d:
            out = Path(d)/'run'
            with patch('matplotlib.figure.Figure.savefig', side_effect=OSError('simulated failure')):
                with self.assertRaises(OSError):
                    export_report(snapshot(fixture()), out)
            self.assertFalse((out/'manifest.json').exists())
        self.assertEqual(plt.get_fignums(), before)


if __name__ == '__main__':
    unittest.main()
```

## 11. Run and trace the report pipeline

Run from the private lab directory, using new output names every time. The following are independent commands and should succeed for the supplied fixture in a supported environment.

```bash
python -m unittest -v
python -O -m unittest -v
python report_figures.py full
python report_figures.py filtered --service B --start 4 --end 5
python report_figures.py empty --start 3 --end 3
```

Expected console message per successful export: `Exported 5 artifacts and manifest`. The actual test runner includes durations that vary. There are twelve test methods; do not mistake their number for proof of complete correctness. The test suite uses `unittest` assertions, not runtime validation with Python `assert`. The export commands should fail rather than overwrite when the same output directory exists. If you choose to run again, use new names such as `full-repeat`.

Expected structure for one successful local run:

```text
full/
├── quality.png
├── quality.svg
├── quality.html
├── summary.json
├── description.md
└── manifest.json
```

Open the PNG and SVG in a compatible trusted viewer. Open your own HTML in an allowed browser; the figure should support zoom and hover on observed points. Inspect the default layout at intended width and at a narrow width. Toggle a legend item and explain why the title's totals do not change. If scripting or browsing is blocked, do not circumvent administrative restrictions; inspect the trace configuration and record the live-interaction check as blocked. Read `description.md` alongside the plots. Confirm that no observed point exists for day 3. Ensure that the filtered and empty versions match the tables in Section 3. Do not interpret the empty 0/0 measurement count in the caption as a calculated percentage.

### 11.1 Execution trace

| Step | Function | Important state |
|---:|---|---|
| 1 | `fixture()` | 8 fresh records |
| 2 | `validate(rows)` | Invalid schema, ID, category or numeric field raises ValueError before filtering |
| 3 | `snapshot(rows, 'all', 1, 5)` | 8 selected; both services; all five day slots |
| 4 | `metrics(selected)` | N=8, A=6, R=2, R%=25, M=7 |
| 5 | `metrics` for each day | [50,0,None,50,0] in order |
| 6 | `static_figure(s)` | 2 Axes, grouped bar containers and line with NaN gap |
| 7 | `export_report` | 150-DPI PNG and SVG saved; figure closed even on saving exception |
| 8 | `interactive_figure(s)` | Three traces with same counts and rates; day 3 uses None |
| 9 | `text_table(s)` / `canonical_bytes(s)` | Human and machine-readable evidence |
| 10 | Manifest | Artifact hashes, sizes, environment and scope; written last |

`go.Bar` and `go.Scatter` are explicit Plotly graph-object constructors; unlike Plotly Express, they make a multi-panel figure with carefully specified traces straightforward. `make_subplots` assigns traces to row/column coordinates. `customdata` carries the numerator and denominator for hover. The `%{y:.1f}` expression in the hover template formats a number with one decimal digit; `%{customdata[0]}` and `[1]` retrieve the two additional fields. `connectgaps=False` explicitly prevents joining over missing observations. The title uses `<br>` only inside the Plotly HTML-like text configuration; the text is escaped, and inputs are tightly bounded. Plotly will not evaluate Python when the exported HTML is opened. The precomputed snapshot is serialized into the exported document.

In Matplotlib, `counts.bar` returns a BarContainer of Rectangle artists; their heights are the actual values tested. `MaxNLocator(integer=True)` requests integer ticks for the small count range. `bar_label` writes values on or near bars; add sufficient vertical space. The count axis upper limit is 1.5 times the maximum count (at least 1.5) for label headroom. The same maximum calculation feeds the Plotly panel. The rate axis displays 0–100 ticks with slight padding. A NaN breaks the line rather than inventing a connecting observation. `fig.suptitle` carries the common scope and denominator definition. `rc_context` applies styling while building the figure; SVG text mode is explicitly set again at export because the construction context has already exited.

### 11.2 Read the evidence manifest

For each report, compare `filter` with the scope displayed in the chart, and `input_sha256` with the same source snapshot. Each manifest entry contains a byte length and SHA-256. The verification test recomputes both using local files. Compare the two summaries semantically before comparing rendered bytes. The SVG backend may emit timestamps or generated identifiers; do not use differing hash values as evidence of analytical disagreement. The lab's evidence manifest is not a signed security guarantee.

The local figure exports include only the calculated summary and the synthetic source label. The `summary.json` contains the aggregate, filter and hash of the raw fixture; the hash is not an anonymization guarantee in general. No raw IDs are needed in the HTML traces. The separate human-readable file is intended to accompany the figure, not to be substituted for visual inspection.

## 12. Testing, debugging and engineering trade-offs

### 12.1 What each test proves

| Test | Oracle / purpose |
|---|---|
| `test_oracle` | Eight attempts, six accepted, two rejected, 25%, measured mean and per-service means |
| `test_daily_and_reconciliation` | Daily list has missing day and sums reconcile |
| `test_filter` | B days 4–5 has two attempts, zero rejection, one measured latency of 500 |
| `test_empty_and_unmeasured` | No denominator yields None; unmeasured latency not zero |
| `test_reject_bad_input_even_outside_filter` | Validation precedes selection; invalid field, duplicate and bad filters rejected |
| `test_weighted_rate` | Unequal denominators expose average-of-rates error |
| `test_semantic_reproducibility` | Row order does not change aggregate/hash; changed content changes hash |
| `test_static_values` | Actual bar heights, daily points, missing gap and scale are correct |
| `test_empty_ticks_and_annotations` | Empty count ticks are integers; annotation changes under filter |
| `test_interactive_values_and_no_raw_ids` | Trace values, gap configuration, denominator metadata and no exact r1 string |
| `test_exports_manifest_and_no_overwrite` | Expected image dimensions, valid SVG root, HTML marker, checksums and no overwrite |
| `test_failure_cleanup` | Injected export error propagates, no final manifest, no registered figure leak |

The `patch` in the failure test replaces `Figure.savefig` only to simulate an error without damaging a real filesystem. It is not used to fake successful image production; other tests export actual figures. `Image.verify()` checks image integrity but is not a readability check. SVG root parsing does not establish correct rendering in all viewers. Checking `r1` in a figure JSON is a narrow negative test, not a universal privacy scan. Checking HTML content is not equivalent to interacting with a browser. A good review combines numerical tests, visual inspection, semantic review and environment-specific checks.

### 12.2 Deliberate defect experiment (guided)

Copy the three scripts to a new private directory. Before changing code, predict which checks should fail if `100*rejected/n` becomes `100*rejected/(n+1)`. The full rate would become 2/9 × 100 = 22.222…% instead of 25%. Run the test suite on the copy. Expect failures in tests that compare actual rates with independent expected values, including both renderer tests. Do not change the tests to match the wrong calculation. Restore the correct expression and rerun normal and optimized tests. If no relevant tests fail, investigate the test oracle, not just the implementation. Do not run destructive filesystem tests or alter the original curriculum file.

### 12.3 Systematic troubleshooting

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `ModuleNotFoundError` | Wrong interpreter or dependency | Check `sys.executable`, `python -m pip --version`; use intended environment |
| Figure window does not open | Agg is noninteractive | Read saved image; use a supported interactive backend only for a separate display exercise |
| PNG dimensions unexpected | DPI, bbox, figure size or export defaults | Inspect `Image.size`, explicit `dpi`, `fig.get_size_inches()` |
| SVG text looks different | Font substitution/viewer behavior | Inspect viewer fonts and text mode; compare PNG; record platform |
| Chart shows zero on day 3 | Missingness coerced to zero | Inspect summary None and trace/line data; preserve gap |
| Cards and bars disagree | Re-aggregation or filter inconsistency | Compare snapshot and plotted artist/trace values |
| Legend overlaps data | Layout or scale too tight | Reserve space, adjust margins/limit, inspect all filters |
| HTML blank | JS blocked, renderer or dependency issue | Confirm file generated, try allowed compatible browser, inspect browser console if permitted |
| HTML too large | Embedded JS and many observations | Use aggregate data, quantify bytes; consider approved shared bundle only when justified |
| FileExistsError | Directory already used | Preserve previous run, choose a new private directory |
| Manifest absent | Export failed or was interrupted | Treat report as incomplete, inspect failure, retry fresh |
| All numeric tests pass but chart is unreadable | Tests omit visual usability | Inspect at target size, grayscale and screen-reader/text alternative |

Debug in order: reproduce the command, check input and filter, inspect independent expected metrics, inspect summary, inspect visual mappings, inspect export and rendering, repair, rerun tests and visual inspection. Avoid random style changes before diagnosing analytical correctness. Record the minimum reproduction and expected versus actual values.

### 12.4 Cost, resource efficiency and limitations

Let N be number of input rows, G the service groups and D the day slots. Validation scans N rows and stores up to N IDs. Sorting by ID for canonical hashing costs O(N log N) comparisons; metric aggregation scans the selected list for each group/day, so costs O(N(G+D)) time in the simple implementation, or O(N) for fixed G=2 and D≤5, excluding sorting and rendering. List construction, canonical JSON and temporary subsets require O(N) additional working space with bounded fields. The summary size is O(G+D). This is appropriate for at most 1,000 small rows, not a scalable arbitrary ingestion pipeline. A larger program would group once into accumulators, validate upstream, and bound input bytes, categories and output cardinality. Do not claim constant memory for a growing group count.

Raster rendering depends on pixel count and artist complexity. A doubling of DPI at fixed inch size quadruples pixel count; actual rendering time and process memory depend on the backend and data. SVG path complexity and HTML serialized data affect file size. Self-contained HTML includes a sizable JS bundle even for a few points. Hashing and `read_bytes()` read whole small artifacts into memory; for large authorized files use bounded chunked hashing. The lab is intentionally small, uses local outputs and no network requests during execution. Measure actual file sizes rather than assuming SVG is always smaller than PNG. Avoid loading a million observations into a browser when aggregates or a sampled, disclosed overview answer the question. Never silently sample rare errors out of a reliability report.

## 13. Guided and independent practice

### Guided exercise 1 — export size and visual comparison

Create a new private directory, generate the full report, then use a separate figure to export at 300 DPI. Predict dimensions (2,400 × 1,950), compare actual file bytes and inspect both versions at the same display width. Try `bbox_inches='tight'` on another new export and explain any dimension change. Keep the calculation and figure styling unchanged. Inspect SVG text at zoom and compare to PNG. Record the command, actual dimensions, file sizes, and reason for selecting a format for a printed report. Do not claim a universal file-size ratio from a single experiment.

### Guided exercise 2 — filter and empty state

Compute B, days 4–5 and day 3 manually. Generate separate reports, compare caption, bar heights, trend, summary, table and manifest. Explain why hiding a Plotly trace is not filtering. Verify the zero-rate points for B have `n=1` each, but day 3 has no points. Deliberately try `--start 4 --end 2`, confirm a nonzero exit and no new report. Repair the filter and rerun. Inspect at target display width and describe any remaining readability issue.

### Independent exercise 1 — comparison contract

Implement a separate report comparing service A and B mean measured latency with a bar or dot plot, counts of measured and missing latencies, and exact labels in ms. Use a common scale, and justify zero baseline for bars. Do not report missing latency as zero. Test expected means 400 and 1,000/3, measured counts 4 and 3, and an all-unmeasured variant. Provide an accessible text table. No solution is supplied; write it without AI first.

### Independent exercise 2 — weighting and precision

Remove r8 and add a separate synthetic case with many accepted attempts for A and one rejection for B. Define exact expected overall and per-group rates before coding. Test that the overall rate combines counts, not averages percentages. Display percentages to one decimal place but retain full numerical values in the summary. Write one test whose expected value is derived independently of implementation. Explain percentage points versus relative change, including the zero baseline case.

### Independent exercise 3 — accessible small-size report

Make a static image for a 400-pixel-wide embedding target and a larger print-oriented version. Preserve the same metrics and units. Test grayscale and inspect annotations, legends and text at intended scale. Provide short alt text and a complete table. Record what accessibility checks you actually performed and which require assistive technology or a formal evaluation. Do not assume that high DPI or a color palette establishes compliance.

### Independent exercise 4 — artifact evidence checker

Write `verify_report(directory)` in a separate scratch file. Use an allowlist of the five artifact names, require a valid schema and a complete manifest, compare sizes and hashes, reject missing or extra manifest entries, and report a clear failure when a copied file is altered. Do not follow untrusted arbitrary paths or symlinks; keep tests private and local. Demonstrate a passing run and a negative test against a copy with a changed summary byte. Explain why hashes are not signatures. A full secure file-publication mechanism is not required here.

## 14. Integrated mini-project — reproducible two-view data-quality report

This is a lesson-sized extension, not the official `Projects/01-reproducible-data-quality-notebook.md` implementation. The later notebook project will reuse your verified reporting functions. Build independently from requirements rather than copying the lab wholesale.

**Scenario:** A team receives a tiny synthetic quality dataset and needs a review package containing an interpretable static figure, an interactive analytical view and exact-value evidence. It must be regenerated from the same selection and must not conflate empty, missing and zero measurements.

**Requirements:** use two synthetic fixtures (one mixed and one empty or all accepted), define the unit of observation and coverage assumptions, validate the input contract, compute observed counts and rates once, select and justify charts, display denominator and scope in captions, show no-observation and no-measurement cases explicitly, provide PNG and SVG plus an optional or supported HTML interactive view, provide machine-readable summary and text equivalent, record environment and hashes. Use a new local directory per run. Do not incorporate confidential data, cloud costs or real monitoring endpoints.

Suggested work sequence: write an acceptance checklist and manual oracle; implement metric calculation and independent known-answer tests; implement both renderers; write export and verification code; produce full and filtered reports; inspect at intended width and in grayscale; perform a deliberate metric or missingness defect test; restore and rerun; write an architecture decision note comparing static and interactive delivery.

| Acceptance check | Evidence required |
|---|---|
| Metrics correct for mixed fixture | Independent known-answer tests for counts, denominators, measured mean |
| Empty and all-accepted fixtures distinct | Undefined rate vs observed 0%; inspect actual outputs |
| Equivalent views | Compare artist/trace values against one tested summary |
| Scope consistent | Same filter and source across figure, table and manifest |
| Exports valid | PNG dimensions, SVG view, HTML config and browser check if permitted |
| Privacy and resource policy | Synthetic data only, no hidden row identifiers, bounded input and output |
| Reproducibility | Environment, command, source revision, fixture hash, semantic comparison |
| Failure behavior | Invalid input and output write failure; cleanup; no incomplete report treated as valid |
| Accessibility | Text equivalent, contrast/readability review, documented remaining gaps |
| Independent ownership | Explain and modify every metric and plot function without AI |

If live browser verification is blocked, retain the generated trace/HTML evidence and mark that check blocked, not passed. If a critical requirement fails, fix it and rerun, rather than averaging the result with other successes. Use the stage's actual project acceptance and evidence templates when available.

## 15. Engineering applications and scope boundaries

| Discipline | Practical use | Required care |
|---|---|---|
| Software / backend engineering | Regression report on request outcomes | Stable definitions, sample counts, compare like workloads |
| Data engineering | Batch quality metrics and transformation reports | Reconcile records, distinguish invalid rows from missing coverage |
| DevOps / SRE | Local summary of synthetic failure or latency observations | Do not equate a static snapshot with live availability monitoring |
| ML engineering / MLOps | Training and evaluation curves, model comparison report | Identical split and metric definition, uncertainty and missingness policies |
| Generative AI engineering | Cost/latency/token-use experiment comparisons | Same workload and pricing snapshot, distinguish tokens from requests |
| Agent engineering | Tool-call outcome summaries | Define attempt vs successful run; avoid leaking trace payloads |
| AI infrastructure | GPU utilization or inference throughput reports | Units, sampling cadence, resource attribution and time window |
| AI solution architecture | Evidence-backed technical decision documents | Explicit trade-offs, reproducible evidence, audience-appropriate format |

The principles transfer; the example does not teach advanced experimental design, model monitoring, distributed tracing or dashboard deployment. A true SLO report requires a defined service-level indicator, coverage and time-window contract. A real token-cost report needs a cost definition and pricing evidence. Do not apply the toy rejection rate to those contexts without designing the appropriate contract.

## 16. AI-assisted coding verification and evidence record

Use AI only after writing an independent metric contract and expected values. Ask for a review of a specific defect or trade-off rather than an entire replacement solution. Treat all proposed code as untrusted until you understand it. Check imports, APIs, argument defaults, units, aggregation, missingness, dependency provenance, privacy, path safety and test integrity. Do not accept an assistant's claim that code ran without an observed result. Do not let an assistant delete tests, hardcode expected answers in the production function, mock all meaningful work, or suppress unexpected exceptions. Keep a holdout fixture that the code generator has not seen until verification. Run tests under normal and optimized execution. Independently modify the filter and add a negative test. Explain the difference between `None`, NaN, and zero before using the code in another lesson.

Use the approved completion evidence and code review templates when available. The following is a local worksheet, not a replacement for those standards:

| Evidence field | Learner entry |
|---|---|
| File revision / source hashes | |
| Interpreter, OS, package versions and backend | |
| Fixture version and SHA-256 | |
| Metric definitions and selected scope | |
| Commands and expected results | |
| Observed test results (normal and optimized) | |
| Output paths, dimensions, byte counts and hashes | |
| Visual/interaction inspection conditions and results | |
| Independent modification and defect detection | |
| Limitations, blocked checks and remediation | |
| Status (not started / in progress / blocked / passed with evidence) | |

Record only observed results. A screenshot is useful for visual review but does not prove numerical correctness. A passing test does not prove a chart is interpretable. Keep both. Never upload confidential report contents to an external service without authorization.

## 17. Knowledge assessment and mastery verification

Answer without AI or reading the lab. Then compare with the conceptual answer cues and execute the implementation checks. Do not assess mastery by reading alone.

1. What decision does a report-oriented figure support, and how does a dashboard differ?
2. Why should two renderers consume one aggregate rather than each reimplementing the denominator?
3. What is the correct overall rejection rate for the full fixture? What about day 3?
4. Why is B's latency mean divided by 3 rather than 4?
5. Why is the average of 25% and 33.333…% not 2/7?
6. What distinguishes a filter, a zoom and a legend toggle?
7. Which chart type fits category comparison and which fits ordered daily rates? Explain zero baseline and gap behavior.
8. How can a fixed conclusion in a dashboard title become misleading?
9. What do source, window, sample count and unit labels contribute to a report?
10. Why are color and hover alone inadequate to convey required information?
11. What dimensions does an 8 × 6.5 inch PNG have at 150 and 300 DPI? Why does byte size not necessarily scale exactly with pixels?
12. When is SVG preferable, and why might an SVG still contain rasterized content?
13. Why does a standalone Plotly HTML file need an approved browser, and what can it expose?
14. What is the difference between semantic reproduction and exact byte equality?
15. Why is a manifest last-written, and why is this not an atomic or authenticated release?
16. Which test would catch a wrong denominator even if the figure looks correct? Which verification catches overlapping labels?

### Conceptual answer cues (read only after answering)

A report records defined scope; a dashboard can provide coordinated exploration. One aggregate keeps definitions consistent. The full rate is 25%; day 3 is undefined. B has three measured latencies. Weight by attempts for an attempt-level rate. A filter changes contributing observations, a zoom changes viewport, a legend toggle changes visibility. Bars compare lengths from zero; ordered lines show trends with gaps for absent observations. Stable titles or recomputed claims prevent stale conclusions. Scope, provenance, units and denominators make results interpretable. Redundant encodings and a text equivalent support more readers. Dimensions are 1,200 × 975 and 2,400 × 1,950; compression and content affect bytes. SVG is scalable for vector artists, but may include raster content. HTML may embed source data and JS; compatible scripting is required. Semantic equivalence can hold with different bytes. A manifest enables per-run integrity checks but not atomicity or authenticity. Known-answer tests catch arithmetic defects; visual inspection catches layout defects.

### Mastery gate

Proposed lesson gate (actual stage standards take precedence): explain at least 13/16 questions accurately in your own words, and correct all errors before advancement. Independently implement and pass the mixed, filtered, empty and invalid-input cases; generate and inspect both static formats; compare plotted values with a manual oracle; produce interactive trace and HTML evidence and perform live checks when permitted; demonstrate a negative test that detects a wrong rate; write a clear caption and a text equivalent. Explain the privacy and resource limitations. Independently defend the design, then modify it without AI. Mark critical unresolved checks blocked, even if your score is high. Revisit the owner lesson for any weakness and retry the assessment after a day and a week.

## 18. Downstream learning and handoff

You have reached the end of SC01's scheduled content. File 01 established Matplotlib's object model; File 02 established analytical chart selection; File 03 introduced statistical and interactive libraries; File 06 integrates them into evidence-linked reporting. The next scheduled topic is [`04-jupyter-notebook-workflows.md`](../SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md). That topic introduces the document/kernel model and the dangers of hidden state. Later File 07 verifies kernel environments, File 05 automates notebook execution and output stripping, and File 08 moves reusable logic into tested modules. The original tree and scheduled file numbering are preserved; study prerequisites before dependent exercises.

Carry forward the pure snapshot function and a tested figure builder. In a notebook, call those functions on the same source and compare the outputs after restarting and running all cells. Do not merely paste a chart image into a notebook and claim it is reproducible. Full notebook execution and automated workflow verification belong to the following lessons. Wait for the module's project and completion gate before claiming module-level competency.
