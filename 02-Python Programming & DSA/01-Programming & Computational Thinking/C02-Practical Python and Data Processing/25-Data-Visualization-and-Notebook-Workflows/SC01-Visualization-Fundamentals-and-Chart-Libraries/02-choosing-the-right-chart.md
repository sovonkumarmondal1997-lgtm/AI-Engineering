# 02 — Choosing the Right Chart

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**Subcategory:** `SC01-Visualization-Fundamentals-and-Chart-Libraries/`  
**File position:** 76/88 in category; 02/14 in module  
**Level:** Beginner → intermediate → advanced foundational practice  
**Teaching baseline:** CPython 3.13; Matplotlib 3.10.8 (same as File 01)  
**Suggested focused study time:** 3–4 hours, including independent practice; adjust to mastery.

## 1. Purpose, prerequisites and learning outcomes

In File 01 you learned how to construct a Figure, add Axes, plot data and export the resulting image. This lesson asks a different question: **what should we plot, and what can the resulting picture legitimately tell us?** A chart that renders perfectly can still mislead if its units, aggregation, scale, or relationship to the question is wrong. In engineering, visual correctness includes both the mechanics of drawing and the semantics of the measurement.

Imagine an API processing pipeline. Its logs contain one row per completed attempt. An engineer wants to understand which service handles more attempts, whether rejection rates are changing, how latency varies, whether request size is associated with latency, and how accepted and rejected attempts make up total volume. One chart cannot answer all five equally well. Selecting a chart is a design decision based on the measurement and the question, not a preference for attractive graphics.

### 1.1 Curriculum dependencies

| Required knowledge | Curriculum location | Use here |
|---|---|---|
| Lists, dictionaries, numeric types, loops, sorting and grouping | C01 modules 02–05 | Derive and verify chart inputs |
| Function contracts, pure transformations, basic tests | C01 04; bridge 09 | Separate analytics from rendering |
| Boundary validation, failure handling, cleanup | Module 06 | Reject invalid data; close figures on failure |
| CSV/JSON, paths, safe writes | Module 07 | Understand a row schema and safe outputs |
| Imports, virtual environments | Bridge Module 08 | Reproduce package environment |
| Mean, median, variance, sampling awareness | `14-Standard-Library-Toolkit/SC01-Time-Numeric-and-Statistical-Utilities/13-random-and-statistics.md` | Interpret distributions and samples |
| Timestamps and timezone awareness | Module 14 File 01 | Interpret time-series intervals |
| Figure/Axes/Axis, plot methods, explicit interface, export | [File 01](01-matplotlib-figure-and-axes-model.md) | Construct and inspect charts |

Do not infer prerequisite mastery from module numbering. Revise the exact prerequisite if the entry diagnostic fails. No Pandas, ML framework, Seaborn, Plotly, regression modelling or notebook automation is necessary here. The next lesson introduces Seaborn and Plotly; File 06 owns report/dashboard presentation and export integration; SC02 owns notebook state, environments and extraction. Statistical inference, experimental design, time-series forecasting, monitoring infrastructure and production BI architecture belong to later disciplines.

### 1.2 Entry diagnostic (without AI)

1. Calculate the mean and median of `[1, 2, 2, 3, 9]` manually. Expected: 3.4 and 2. Explain why the mean is larger.
2. Given 4 accepted and 1 rejected attempt, compute total and reject rate. Expected: 5 and 20%. Explain why zero total has an undefined rate.
3. Explain the difference between `fig`, `ax`, and `ax.xaxis`; create a two-bar chart and close the exact Figure.
4. Group the pairs `[('A', 2), ('B', 3), ('A', 4)]` by label and sum the values. Expected A=6, B=3.
5. Explain why `None` is not the number zero. Demonstrate that an explicitly invalid negative count is rejected even with `python -O`.

If you cannot complete a diagnostic, review the relevant dependency and retry independently before the associated practical exercise.

### 1.3 What you will be able to do

- Classify nominal, ordinal, discrete, continuous, temporal and paired observations.
- Translate an analytical question into a chart, visual encoding, data contract and transformation.
- Select and interpret bar, line, histogram, scatter, box, stacked bar, pie, dot, step and heatmap representations within their limitations.
- Explain axis baselines, logarithmic scaling, missingness, sampling, aggregation, bins, quartiles and denominator choices.
- Verify the actual plotted values, not merely that an image exists; identify misleading visualizations and repair them.
- Build an auditable, bounded local chart workflow and independently defend your choices.

Study sequence: theory → manual calculation → guided chart code → controlled change → negative test → independent implementation → mini-project → assessment. Predict each chart before running its code.

## 2. From an analytical question to a visual contract

A **dataset** is a collection of observations. A row records an observation at a defined grain (the unit represented by a row); a column describes a variable. A **metric** is a quantity defined by a calculation and its scope. A **visual encoding** maps data to a visible mark: for example, a bar's length encodes count or a dot's horizontal coordinate encodes request size. An **axis scale** maps numerical values to positions. An **aggregation** reduces multiple observations into a summary, such as a count per service. A **denominator** determines what a ratio represents.

Before opening Matplotlib, write this contract:

```text
Question → row grain and population → variable types → metric and units
         → validation and missing-value policy → transformation
         → visual encoding and scale → chart → interpretation → verification
```

Example: Which service rejected a greater proportion of attempted requests during days 1–5? The unit is an attempt, not a customer. Define numerator as rejected attempts and denominator as all attempts within the service and period. Preserve counts and report missing coverage. Group by service, compute ratios with an undefined result for zero denominator, then use a bar or dot chart with a common scale. Verify both numerator and denominator before drawing.

Do not start with `ax.plot()` and later invent what the line means. Do not infer a cause from the resulting picture. A chart is evidence for a limited question under stated assumptions.

### 2.1 Data types: what is meaningful to compare?

| Variable type | Example | Meaningful operations | Typical encoding |
|---|---|---|---|
| Nominal category | Service A/B, error code | Equality, grouping, frequency; no natural order | Separate bars or dot positions by category |
| Ordinal category | Low, medium, high severity | Order; distance between levels not necessarily equal | Bars in semantic order |
| Discrete numerical | Retry count, number of attempts | Counts, differences; sometimes ratios | Bars for small distinct counts, histogram for many values |
| Continuous numerical | Latency in ms, request size measurement | Magnitudes, distributions, differences | Position, histogram bins, box summaries |
| Temporal | UTC timestamp, elapsed second | Chronology and duration; intervals matter | Time-positioned points or line |
| Paired numerical | Request size and latency measured on same attempt | Association between paired values | Scatter position on x and y |
| Part-of-whole | Accepted/rejected within an exhaustive total | Shares with common denominator | Stacked bar, sometimes pie |

The last two describe relationships/structures, not additional primitive variable types. Python storage types are not statistical variable types: the integer `404` might be a nominal HTTP status code; computing an average status code is rarely meaningful. A decimal number stored as a string must be parsed before quantitative plotting. Day `1` and day `5` are ordered values with a four-day distance, not just labels.

A ratio scale has a meaningful zero (e.g., duration and count); interval measurements may not support ratio interpretation (20°C is not twice as hot as 10°C in an absolute-temperature sense). The chart and the verbal interpretation must respect these distinctions.

### 2.2 Chart selection decision table

| Question | First choice | Why | When to choose something else |
|---|---|---|---|
| Which category has more? | Bar / horizontal bar | Compare lengths from common baseline | Dot plot for narrowly separated estimates; table for exact lookup |
| How did a quantity change over ordered time? | Line with real time coordinates | Shows order, direction and change | Isolated points for sparse observations; bars for discrete period totals |
| How are numerical values distributed? | Histogram | Shows frequency across intervals | ECDF for cumulative fractions; dot/strip for tiny samples |
| How do groups differ in median and spread? | Box plot plus counts/raw points | Compact comparison of summaries | Histograms with common bins for shape; raw points for tiny samples |
| Are two numerical variables associated? | Scatter | Retains pairing, reveals patterns and outliers | Binned density/hexbin for very dense data |
| How does a total break into components? | Stacked bar or 100% stacked bar | Shows components within common total | Separate bars for precise comparison; pie only a few mutually exclusive exhaustive parts |
| How does an ordered stepwise state change? | Step chart | Makes constant-between-change assumption explicit | Points if state between observations unknown |
| Where are high/low values in a two-dimensional grid? | Heatmap | Encodes a value in each matrix cell | Table when precise values or missingness dominate |

A table may be the right answer. If the audience needs the exact identifier and count for five items, a readable table can outperform a chart. The choice also depends on intended reading task, audience and sample coverage.

### 2.3 Visual encodings and perceptual trade-offs

Position on a shared scale and length from a common baseline usually make comparisons easier than angle, area or color intensity. This is a useful design heuristic, not an absolute ranking for every task. Use position for precise values, color hue for categories, ordered lightness for sequential magnitude, marker shapes and line styles as redundant category cues. A divergent palette needs a meaningful center, such as zero change. Color is not itself a numeric axis unless the legend or colorbar defines its mapping.

A scatter marker's `s` parameter represents an area in points squared, not its radius. If marker area encodes volume, doubling the radius quadruples area; doubling area does not double the radius. Avoid decorative bubble sizing if precise comparison matters. Do not use three-dimensional perspective or visual effects that distort values.

## 3. One synthetic dataset, several valid questions

The dataset below contains eight fabricated attempts. It is a fixed teaching fixture, not a random sample of real API traffic. `day` is a day index in an observation window, not a timestamp; `size_kib` is payload size in KiB (1 KiB = 1024 bytes), `latency_ms` is elapsed time in milliseconds. `None` denotes a missing measurement; it does not invalidate the other fields. The eight attempts have recorded outcomes; there is no observation on day 3. The dataset does not prove that zero requests occurred that day.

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

### 3.1 Input and measurement contract

- Grain: one attempt per unique nonempty ID, not a unique user or successful response.
- Valid services A/B; outcomes accepted/rejected; day integer 1–5; size integer 0–1,000 KiB; latency integer 0–10,000 ms or `None`.
- The demonstration allows at most 1,000 already-materialized rows in a local list; this is a lab budget, not a production safety guarantee. Exact schema, bounds, uniqueness and allowed categories are validated before creating a figure. Reject an invalid record and stop; do not silently substitute values.
- Outcome charts include all eight attempts. Latency distributions and paired scatter plots use only the seven measured latencies and explicitly disclose the one missing observation. Missingness may be non-random, so do not generalize the measured sample to all attempts without justification.
- For a day with no observed attempts, the rejection rate is undefined. Represent it as a gap, not zero. A real monitoring system needs completeness/uptime metadata to distinguish no events from unobserved events.
- A complete empty input is valid for a summary (zero counts, undefined rates); the example explicitly refuses to draw a full multi-chart report with no rows rather than showing misleading empty shapes. A missing subgroup may be shown as zero count *in this observed fixture*, not as a measured rate of zero.

### 3.2 Calculate the answers before plotting

| Metric | Calculation | Expected |
|---|---|---|
| Total attempts | 4 + 4 | 8 |
| Accepted | 3 + 3 | 6 |
| Rejected | 1 + 1 | 2 |
| Overall rejection rate | 2 / 8 | 25% |
| A rejection rate | 1 / 4 | 25% |
| B rejection rate | 1 / 4 | 25% |
| Day 1, 2, 3, 4, 5 rates | 1/2, 0/2, undefined, 1/2, 0/2 | 50%, 0%, gap, 50%, 0% |
| Valid latency measurements | 100, 200, 200, 300, 400, 500, 900 | 7 |
| Mean measured latency | 2600 / 7 | approximately 371.43 ms |
| Median measured latency | fourth sorted value | 300 ms |
| Missing latency | 1 / 8 | 12.5% of attempts |

All numbers are expected answers for this fixture. A sample's mean and median describe that sample. They do not establish a service-level objective, a performance guarantee or statistical significance.

## 4. Comparisons: categorical bar charts and dot plots

A bar chart maps category to a discrete position and quantity to length. The space between bars separates categories; bars do not represent numerical intervals. For counts or magnitudes, use a zero baseline so the length ratio matches the value ratio. For signed differences, show a clear zero reference and extend bars in the appropriate direction. Do not truncate the baseline to exaggerate differences.

Example: A and B each have four attempts. Two bars of equal length communicate equality. If the question is rejection rate, use rates rather than counts and display `1/4` for each. If the category labels are long, `ax.barh(labels, values)` can improve legibility. Sort nominal categories for ranking when useful, but keep ordinal severity levels in their meaningful order. Use a consistent order across panels if that improves comparison.

A dot plot places each category's point on a common numeric scale; unlike a bar, its length does not encode magnitude. It can show narrow differences clearly without suggesting a false bar-length ratio. The scale still must be visible and contextualized.

**Misleading example:** compare 99 and 100 using bars whose visible lengths begin at 98. Visible lengths 1 and 2 imply a twofold difference, whereas actual ratio is 100/99 ≈ 1.0101. The difference is one unit. Restore zero baseline or use a dot plot with labeled, clearly bounded scale.

## 5. Trends: ordered time and line charts

A line connects observations in the given order. Matplotlib does not automatically sort times for you. Sort paired values together and preserve actual time spacing. The line between observed points is a visual connection, not proof of intermediate measurements. For a state known to persist between recorded transitions, `ax.step(..., where='post')` represents a value held until the next change; do not use it if the state is unknown between samples.

In our example, daily rejection rate is `50, 0, missing, 50, 0` percent. Using a NaN (not-a-number) placeholder in plotting data creates a visible break rather than inventing a measurement. Keep `None` in analytical results and convert to NaN only at the rendering boundary. If the third day were omitted entirely, connecting day 2 to day 4 might incorrectly suggest continuous evidence. Treat duplicate timestamps by a documented aggregation rule, or retain distinct observations where the question requires them.

```text
Observed days:   1      2      3      4      5
Rate (%):       50      0     --     50      0
Line meaning:   ●------●      gap    ●------●
```

The diagram shows connectivity only, not the actual vertical coordinates. With real timestamps, parse the correct timezone and use time values (Module 14.01); equal-width categorical timestamp strings can distort irregular intervals. A line connecting unordered service names A, B and C suggests an arbitrary progression. Use categorical bars instead. A line axis need not always begin at zero; explain a restricted range, show ticks, and preserve relevant context. For this percentage example, 0–100% provides meaningful context.

## 6. Distributions: histograms, bins, and density

A distribution describes where numerical observations lie and how they vary. A histogram splits a numerical axis into intervals called bins, counts observations in each, and draws adjacent rectangles. Different bins can expose or hide structure. A histogram is not a categorical bar chart: its x positions and widths represent intervals in the original units. Unlike a time series, a histogram ignores observation order.

### 6.1 Work a histogram manually

For the roadmap example `[1, 2, 2, 3, 9]` and edges `[0, 3, 6, 10]`, ordinary NumPy/Matplotlib histogram semantics include the left edge and exclude the right edge except in the final bin, which includes its right edge.

| Bin | Included values | Count | Width |
|---|---|---:|---:|
| [0, 3) | 1, 2, 2 | 3 | 3 |
| [3, 6) | 3 | 1 | 3 |
| [6, 10] | 9 | 1 | 4 |

Sum = 5. The value 3 goes in the second bin; 10, if present, would go in the final bin. Values outside all edges are not counted. Always disclose excluded values; a histogram can look valid while dropping data.

For our latency fixture, edges `[0, 300, 600, 900]` produce counts `[3, 3, 1]`. Finer equal-width edges `[0, 150, 300, 450, 600, 750, 900]` produce `[1, 2, 2, 1, 0, 1]`. Both contain all seven measured values. The finer chart reveals an empty interval, but with only seven values this is weak evidence of a population gap. Compare common bin boundaries and x ranges when comparing services. Binning different groups independently may distort apparent differences. Keep bins finite, strictly increasing, and cover the intended domain, or account for out-of-range observations.

### 6.2 Frequency, relative frequency and density

Frequency is the number of observations in a bin. Relative frequency is count / number of included observations. With unequal bin widths, raw bar heights do not correspond to probability density. To make the total rectangle area equal 1, use:

```text
width_i = upper_i - lower_i
relative_frequency_i = count_i / included_count
density_i = count_i / (included_count * width_i)
area_i = density_i * width_i = relative_frequency_i
```

For the five-value example above, densities are `3/(5*3)=0.2`, `1/(5*3)=0.066666...` and `1/(5*4)=0.05`. Their areas are `0.6, 0.2, 0.2`, summing to one. Density has inverse x units (e.g. per ms), not a percent or a probability at an exact continuous value. Density heights may exceed one for sufficiently narrow intervals. `ax.hist(..., density=True)` calculates this normalization from included counts; refuse a zero included denominator before plotting density. Use an explicit y label. Relative-frequency bars and density are not interchangeable when widths differ. Prefer equal-width count bins for introductory comparisons.

Too few bins mask shape; too many exaggerate sampling noise. Automatic bin heuristics are starting points, not universal truth. A histogram can suggest skewness, modes, tails or potential outliers, but its picture alone cannot prove a distributional model. Consider an empirical cumulative distribution (ECDF), which shows the observed fraction at or below each x value without choosing bins. At 300 ms, our ECDF is 4/7, approximately 57.14%. Small samples often benefit from raw observations in addition to any summary.

## 7. Relationships: scatter plots and correlation

A scatter plot maps one row to one pair `(x, y)`, here payload size and latency. Seven attempts provide both measurements. Keep the columns paired by ID: sorting the sizes and latencies independently manufactures relationships. Use common units, transparent or outlined markers for overlap, and different shapes for groups if grouping is relevant. Our observed pairs show a positive association; it is not evidence that increasing payload size *causes* higher latency. Service, workload, queueing, time and selection may confound the relationship.

Pearson correlation summarizes linear association from -1 to 1; a value near zero does not rule out a nonlinear relationship. It needs paired variation; constant input makes the coefficient undefined. A few outliers or mixed populations can dominate it. Use a scatter plot before summarizing correlation; no inference or regression is required in this lesson. A large point cloud may overplot; bounded sampling with documented selection, hexbin counts, or density summaries can help, but may hide rare events. Do not claim sample representativeness without a sampling design.

## 8. Comparing distributions: box-and-whisker plots

A box plot encodes a distribution's median, lower quartile Q1 (25th percentile), upper quartile Q3 (75th percentile), and spread. `IQR = Q3 - Q1`. For Matplotlib's usual `whis=1.5` rule, whiskers extend to the most extreme observed values within the fences `Q1 - 1.5*IQR` and `Q3 + 1.5*IQR`. Points beyond are plotted as fliers; these are not automatically erroneous data. Whiskers are not necessarily the minimum and maximum. Different implementations and quantile methods can differ, especially in small datasets.

Worked example (linear percentile interpolation as used by the chosen Matplotlib/NumPy baseline): sorted `[1, 2, 3, 4, 9]`. Use index `(n-1)*p` with p=0.25, 0.5, 0.75. The indices 1, 2, 3 give Q1=2, median=3, Q3=4. IQR=2, fences=-1 and 7. Actual whiskers end at 1 and 4; flier=9. The fence at 7 is not itself an observed whisker endpoint.

```text
1          2          3          4                   9
|----------[==========|==========]                   o
lower       Q1       median      Q3/upper           flier
```

Our service A measured latencies `[100, 200, 400, 900]` have median 300; B `[200, 300, 500]` has median 300. These equal medians do not mean identical spread. A has 4 measured observations, B 3. A box plot hides sample size unless labeled; include raw points for such tiny groups. Show empty groups as unavailable, not a zero-valued box. If Q1=Q3, IQR is zero and the default whisker rule may be surprising; do not silently change the rule to min/max. Notches, confidence intervals, violin smoothing and robust outlier modelling are later statistical topics.

## 9. Composition and other chart choices

Composition asks how mutually exclusive, exhaustive parts form a total. Accepted and rejected attempts partition our eight observed attempts, yielding 75% and 25%. A stacked bar for each service shows both components and total volume. A 100% stacked bar shows relative shares but obscures volume differences unless counts are labeled. Interior stacked segments do not share a baseline, so a separate bar chart is often better for precise comparisons of individual categories. A pie chart uses angle/area to show shares; use it sparingly for a few categories, positive total, no overlap, and explicit labels. Never make a pie of overlapping groups (one request can have multiple tags) or imply unknown categories are zero. Avoid exploding slices and 3D effects.

Other useful options:

- **Grouped bars:** compare a small number of metrics with identical units across categories; preserve grouping and common zero baseline. Too many groups become cluttered.
- **Heatmap:** show a matrix, e.g. counts by service and day. Label axes and colorbar; mask missing cells separately from observed zero. Do not use the same hue to mean both absence and low count.
- **Step chart:** show a known state or cumulative counter whose value changes at defined events. Counter resets must be identified before interpreting differences.
- **ECDF:** compare distributions using cumulative fractions; disclose group n and use comparable units. It does not directly show local density.
- **Error bars:** represent a clearly defined spread or uncertainty measure, not decorative whiskers. Standard deviation, standard error and confidence interval differ; do not compute or claim confidence intervals without justified assumptions.

A scatter, histogram and box plot may all use latency values, but a scatter preserves pairing, a histogram reveals binned shape, and a box plot summarizes selected quantiles. They are complementary rather than substitutes.

## 10. Axis scales, aggregation, and visual integrity

### 10.1 Linear and logarithmic scales

A linear axis gives equal distance to equal differences. A base-10 logarithmic axis gives equal distance to equal multiplicative factors: 1→10 and 10→100 each span one decade. A log axis is useful for positive values across orders of magnitude; zero and negative values have no ordinary real log coordinate. Validate before setting a log scale, and explicitly document any exclusions. Matplotlib may mask or clip nonpositive values depending on scale configuration, so never rely on implicit behavior to enforce your data contract. Do not add an arbitrary 1 to make zero values disappear without a justified transformation. Use linear axes for counts with zero baselines; avoid log-scaled ordinary bars because their zero baseline has no log position. A symmetric-log scale exists but its linear region and threshold require explanation, so defer it.

Restricting a line/dot axis may reveal small changes, but show limits and contextualize the magnitude. Use the same scale in side-by-side panels for comparison unless clearly marked otherwise. Never reverse axes accidentally. Avoid dual y-axes when their independent ranges can create apparent correlation; separate panels or a justified common normalized metric are safer. Never compare different units on a shared scale without conversion.

### 10.2 Aggregation: correct metric before chart

A mean of group means is not necessarily an overall mean. Suppose service X has 1 rejection in 2 attempts (50%), Y has 10 rejections in 100 (10%). Unweighted mean of service rates = 30%, but overall rejection rate = 11/102 ≈ 10.78%. Both answer different questions: average service rate with equal service weights versus overall attempt rate. Specify the intended estimand and weighting. Do not combine rates by averaging them unless the design calls for equal group weights. Similar issues occur with averaging per-batch latencies.

Confounding can reverse a comparison after aggregation. A synthetic example (success rates):

| Workload | A successes/attempts | B successes/attempts |
|---|---|---|
| Easy | 9/10 = 90% | 80/100 = 80% |
| Hard | 20/100 = 20% | 1/10 = 10% |
| Combined | 29/110 ≈ 26.36% | 81/110 ≈ 73.64% |

A is higher in each stratum but lower in the combined data because the workload mixtures differ. This is an example of Simpson's paradox, not proof that stratification establishes causation. Use grouped or small-multiple charts and report denominators; decide which comparison corresponds to the actual operational question. Do not hide a segment merely because it contradicts a headline.

### 10.3 Missing data and sample counts

Distinguish zero, missing, not applicable, invalid, and unobserved. Keep source row counts, included counts, invalid/rejected data-processing counts and exclusions separate from the business outcome named `rejected`. In this lesson `rejected` means a recorded processing outcome, not an invalid input record. Invalid fixture rows raise exceptions and no report is emitted. In real pipelines, choose a fail-fast or quarantine policy and show coverage (Module 06.07). For each group use the denominator appropriate to the plotted measure. A rate with zero denominator is missing; a zero numerator with positive denominator is 0%. Do not infer rates for days with no telemetry. Provide sample counts beside each distribution, and distinguish a complete population from a convenience sample.

### 10.4 Accessibility and interpretation checklist

Use readable titles answering the question, axis names and units, stable category order, legible tick density, and visible scale/baseline. Avoid using color alone; use direct labels, marker shape, line style or hatching. Use high-contrast marks and text, check grayscale/color-vision differences and review the image at intended viewing size. Provide a textual summary and underlying accessible table where practical; a PNG or SVG alone does not automatically provide accessible semantics. Show uncertainty when applicable with a defined interpretation, not fabricated precision. Avoid tiny text, excessive legend entries, unnecessary animation and decoration. Keep labels close to data without overlap. Full report formatting and formal accessibility evaluation belong to File 06; this lesson supplies the foundations.

## 11. Practical environment and workflow

Use an isolated environment with CPython 3.13 and Matplotlib 3.10.8, matching File 01. This is a teaching baseline rather than a latest-release claim. Use the already verified File 01 environment if available. Otherwise create a private scratch directory outside the canonical curriculum tree and run `python -m venv .venv`. On POSIX use `.venv/bin/python -m pip install matplotlib==3.10.8`; on Windows use `.venv\Scripts\python.exe -m pip install matplotlib==3.10.8`. Use an approved package index and avoid administrator privileges. After activation or using the explicit environment interpreter, record `python --version`, `python -m pip --version`, `python -m pip check`, `python -m pip freeze` and `python -c "import sys, matplotlib, numpy; print(sys.executable, matplotlib.__version__, numpy.__version__)"`. A freeze snapshot is not a portable lockfile. If installation is unavailable, mark execution blocked; do the manual reasoning first. No new canonical files or external dataset are required; create the scratch scripts below only for practice.

The examples select `Agg` before importing pyplot, so no graphical desktop is needed. Matplotlib is third-party; NumPy is its dependency, used for explicit numerical checks; Pillow is used to inspect the PNG. `math`, `io`, `pathlib`, `tempfile`, `unittest` and `unittest.mock` are standard library. Use Python's normal and optimized modes for the tests. Avoid running arbitrary notebooks or scripts from untrusted sources. Use only synthetic data. Keep plots within a fixed figure size, 120 DPI, at most 1,000 already-loaded rows and fixed bin lists; do not feed unbounded live logs. No network, APIs, GPU or paid services are required after environment setup.

### 11.1 Demonstration D1 — one table, five analytical questions

Save as `chart_selection.py` in your scratch directory. The code is complete. The analytics function is separate from plotting; it constructs immutable measurement tuples in local derived lists, not the input rows. The plotting function takes a Figure owned by the caller. This makes it possible to inspect returned artists in a test without relying on current pyplot state. The figure contains six panels; the histogram is shown twice to compare binning. For missing latency in an entire nonempty fixture, draw explanatory text instead of empty histograms/scatter. The fixed bins here cover all *baseline fixture* values; for valid values above 900, choose wider common equal-width edges spanning the intended domain or refuse the current plot. This example deliberately refuses values above the plot's displayed range to avoid silently dropping observations; it is a narrower plotting precondition than the validation contract.

```python
# chart_selection.py
import math
from pathlib import Path
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator

SERVICES = ('A', 'B')
DAYS = (1, 2, 3, 4, 5)
FIELDS = {'id', 'day', 'service', 'outcome', 'size_kib', 'latency_ms'}
COARSE = (0, 300, 600, 900)
FINE = (0, 150, 300, 450, 600, 750, 900)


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
    keys = ('id', 'day', 'service', 'outcome', 'size_kib', 'latency_ms')
    return [dict(zip(keys, row)) for row in values]


def bounded_int(value, low, high):
    return type(value) is int and low <= value <= high


def summarize(rows):
    """Validate bounded local records; keep missing latency separate."""
    if not isinstance(rows, list) or len(rows) > 1000:
        raise ValueError('expected a list of at most 1000 records')
    groups = {s: {'accepted': 0, 'rejected': 0} for s in SERVICES}
    days = {d: {'accepted': 0, 'rejected': 0} for d in DAYS}
    pairs = {s: [] for s in SERVICES}
    seen = set()
    missing = 0
    for row in rows:
        if not isinstance(row, dict) or row.keys() != FIELDS:
            raise ValueError('invalid record schema')
        ident = row['id']
        day, service = row['day'], row['service']
        outcome = row['outcome']
        size, latency = row['size_kib'], row['latency_ms']
        if (not isinstance(ident, str) or not ident.strip()
                or len(ident) > 64 or ident in seen):
            raise ValueError('invalid or duplicate record ID')
        if not bounded_int(day, 1, 5) or service not in SERVICES:
            raise ValueError('invalid day or service')
        if outcome not in ('accepted', 'rejected'):
            raise ValueError('invalid outcome')
        if not bounded_int(size, 0, 1000):
            raise ValueError('invalid payload size')
        if latency is not None and not bounded_int(latency, 0, 10000):
            raise ValueError('invalid latency')
        seen.add(ident)
        groups[service][outcome] += 1
        days[day][outcome] += 1
        if latency is None:
            missing += 1
        else:
            pairs[service].append((size, latency))
    return {'groups': groups, 'days': days, 'pairs': pairs,
            'total': len(rows), 'missing': missing}


def reject_rate(counts):
    total = counts['accepted'] + counts['rejected']
    return counts['rejected'] / total if total else None


def draw_report(fig, summary):
    """Draw into an empty caller-owned Figure using summarize output."""
    if fig.axes or not summary['total']:
        raise ValueError('need an empty figure and nonempty fixture')
    groups, days, pairs = (summary[k] for k in ('groups', 'days', 'pairs'))
    latencies = [y for s in SERVICES for _, y in pairs[s]]
    if any(y < COARSE[0] or y > COARSE[-1] for y in latencies):
        raise ValueError('latency outside chosen histogram range')
    axes = fig.subplots(2, 3)
    a, b, c, d, e, f = axes.flat
    totals = [sum(groups[s].values()) for s in SERVICES]
    bars = a.bar(SERVICES, totals)
    a.bar_label(bars)
    a.set(title='Observed attempts by service', ylabel='Attempts', ylim=(0, max(totals) + 1))
    a.yaxis.set_major_locator(MaxNLocator(integer=True))
    rates = [reject_rate(days[day]) for day in DAYS]
    line, = b.plot(DAYS, [100 * r if r is not None else math.nan for r in rates], marker='o')
    b.set(title='Daily rejection rate (gap = unavailable)', xlabel='Day', ylabel='Rejected (%)', ylim=(0, 100), xticks=DAYS)
    day_totals = [sum(days[day].values()) for day in DAYS]
    b.set_xticks(DAYS, [f'{day}\nn={n}' for day, n in zip(DAYS, day_totals)])
    missing_days = [str(day) for day, rate in zip(DAYS, rates) if rate is None]
    if missing_days:
        b.text(0.5, 0.65, 'Unobserved days: ' + ', '.join(missing_days),
               transform=b.transAxes, ha='center', fontsize=8)
    histograms = []
    for ax, edges, title in [(c, COARSE, 'Coarse bins'), (d, FINE, 'Finer bins')]:
        if latencies:
            counts, actual_edges, patches = ax.hist(latencies, bins=edges, edgecolor='black')
            histograms.append((counts, actual_edges, patches))
        else:
            ax.text(0.5, 0.5, 'No measured latency', transform=ax.transAxes, ha='center')
        ax.set(title=f'{title} (n={len(latencies)})', xlabel='Latency (ms)', ylabel='Frequency', xlim=(0, 900), xticks=edges)
        ax.yaxis.set_major_locator(MaxNLocator(integer=True))
    # Common count scale makes the two equal-width-bin panels comparable.
    upper = max((max(h[0]) for h in histograms), default=0) + 1
    c.set_ylim(0, upper)
    d.set_ylim(0, upper)
    scatters = {}
    for s, marker, color, area in zip(SERVICES, ('o', '^'), ('#174b76', '#9a4200'), (100, 38)):
        if pairs[s]:
            x, y = zip(*pairs[s])
            scatters[s] = e.scatter(x, y, marker=marker, s=area, facecolors='none',
                                    edgecolors=color, linewidths=1.5, label=f'{s} (n={len(x)})')
    if scatters:
        e.legend()
    else:
        e.text(0.5, 0.5, 'No measured latency', transform=e.transAxes, ha='center')
    e.set(title='Paired size and latency (overlap possible)', xlabel='Payload (KiB)', ylabel='Latency (ms)')
    accepted = [groups[s]['accepted'] for s in SERVICES]
    rejected = [groups[s]['rejected'] for s in SERVICES]
    base = f.bar(SERVICES, accepted, label='Accepted', color='#b5d6ec', edgecolor='black')
    top = f.bar(SERVICES, rejected, bottom=accepted, label='Rejected', color='#ffd19b', hatch='//', edgecolor='black')
    for ax_bars in (base, top):
        labels = [str(int(p.get_height())) if p.get_height() else '' for p in ax_bars]
        f.bar_label(ax_bars, labels=labels, label_type='center')
    f.set(title='Recorded outcome composition', ylabel='Attempts', ylim=(0, max(totals) + 1))
    f.legend(loc='upper right', fontsize=8)
    f.yaxis.set_major_locator(MaxNLocator(integer=True))
    fig.suptitle(f'Synthetic attempts: n={summary["total"]}; missing latency={summary["missing"]}')
    return {'bars': bars, 'line': line, 'histograms': histograms,
            'scatters': scatters, 'accepted': base, 'rejected': top}


def save_report(rows, output_dir):
    """Create a fresh private lab output directory; never overwrite a report."""
    summary = summarize(rows)
    fig = plt.figure(figsize=(13, 7), layout='constrained')
    try:
        draw_report(fig, summary)
        # Exclusive directory creation fails if it already exists.
        output_dir = Path(output_dir)
        output_dir.mkdir(mode=0o700, exist_ok=False)
        path = output_dir / 'selection.png'
        with path.open('xb') as stream:
            fig.savefig(stream, format='png', dpi=120)
        return path
    finally:
        plt.close(fig)


if __name__ == '__main__':
    path = save_report(fixture(), 'selection-output')
    print(f'Saved {path}')
```

Run `python chart_selection.py` once from the private scratch directory. Expected console output: `Saved selection-output/selection.png` (path separators may differ). The output is 1560×840 pixels on the fixed canvas (13×7 inches ×120 DPI). A second run refuses an existing directory rather than overwrite. Use a different fresh scratch directory for a rerun. An output write error can leave a partial file or directory; treat a failed run as unpublished and do not reuse its artifacts. This example does not guarantee atomic publication or crash durability. Inspect and remove only files that you own and intentionally created; never delete arbitrary paths. The caller must supply a trusted path in a private workspace, not a filename from untrusted input.

Walk through the code before running:

| Step | State/result | Why |
|---|---|---|
| `fixture()` | Eight dicts with exact keys | Fixed data oracle |
| `summarize()` | Counts per service/day; seven paired measurements; one missing | Preserve grain and pair alignment |
| `reject_rate()` | Fraction or `None` | Prevent fabricated zero denominator |
| `draw_report()` | Six Axes, explicit artists | Every plot answers a named question |
| `hist()` | Counts, edges, bar patches | Bin membership is inspectable |
| `bar(..., bottom=accepted)` | Stack starts at previous segment | Correct composition geometry |
| `save_report()` | New file in a new directory | Avoid accidental overwrite |
| `finally` | Figure closed on success or failure | Explicit lifecycle ownership |

Check: bars heights 4 and 4; missing day is a gap and tick labels show observed denominators; coarse and fine histogram counts each sum to 7; paired scatter has 4 A and 3 B observations; stack heights total 4 per service. The accepted and rejected parts are 3 and 1. The legend and hatch distinguish outcomes even without color. The two observations at (2 KiB, 200 ms) overlap; hollow markers of different shapes and areas make this overlap easier to see. Marker area here is only a visibility choice, not a quantitative encoding. The table and n labels retain the exact count. Describe these facts in words rather than relying only on the picture. Do not infer sample population trends from this tiny fixture.

### 11.2 Demonstration D2 — box plots, unequal bins, honest axes and log scale

Save as `chart_details.py`. This independent script adds chart types and compares representations. It uses a temporary directory: files exist while the context is active and are removed when it exits. The six-panel figure is for hands-on inspection; to retain a copy use a new trusted output directory and the exclusive export pattern in D1. The code exposes expected numerical values at the console. The upper-right panel is intentionally labeled as a misleading example; never publish it alone as a factual comparison.

```python
# chart_details.py
from pathlib import Path
from tempfile import TemporaryDirectory
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np


def draw_details(fig):
    box_ax, hist_ax, bad_ax, good_ax, log_ax, share_ax = fig.subplots(2, 3).flat
    box = box_ax.boxplot([1, 2, 3, 4, 9], whis=1.5, tick_labels=['Sample (n=5)'])
    box_ax.set(title='Box summary: flier may be valid', ylabel='Measured value')
    density, edges, _ = hist_ax.hist([1, 2, 2, 3, 9], bins=[0, 3, 6, 10], density=True, edgecolor='black')
    hist_ax.set(title='Unequal-width bins', xlabel='Measured value', ylabel='Density (per unit)')
    bad_ax.bar(['X', 'Y'], [99, 100])
    bad_ax.set(title='MISLEADING: cropped bar baseline', ylim=(98, 101), ylabel='Count')
    points = good_ax.scatter([99, 100], ['X', 'Y'], marker='D')
    good_ax.set(title='Dot alternative (restricted scale)', xlim=(98, 101), ylim=(-0.3, 1.3), xlabel='Count')
    for x, label in zip([99, 100], ['X', 'Y']):
        good_ax.annotate(str(x), (x, label), xytext=(0, 8), textcoords='offset points', ha='center')
    values = [1, 10, 100, 1000]
    if any(v <= 0 for v in values):
        raise ValueError('log scale requires positive data')
    log_ax.plot(range(1, 5), values, marker='o')
    log_ax.set_yscale('log', base=10)
    log_ax.set(title='Equal ratios on log scale', xlabel='Step', ylabel='Positive value (log10 scale)', xticks=range(1, 5))
    # Mutually exclusive outcomes from D1; fixed illustrative total.
    wedges, labels, pct = share_ax.pie([6, 2], labels=['Accepted', 'Rejected'], autopct='%1.0f%%', startangle=90,
                                         colors=['#b5d6ec', '#ffd19b'], wedgeprops={'edgecolor': 'black'})
    share_ax.set_title('Composition (n=8)')
    return box, density, edges, points, log_ax, wedges, pct


if __name__ == '__main__':
    fig = plt.figure(figsize=(14, 7), layout='constrained')
    try:
        box, density, edges, _, _, _, _ = draw_details(fig)
        print('Median:', float(box['medians'][0].get_ydata()[0]))
        print('Fliers:', box['fliers'][0].get_ydata().tolist())
        print('Density area:', round(float(np.sum(density * np.diff(edges))), 6))
        with TemporaryDirectory() as temp:
            path = Path(temp) / 'details.png'
            fig.savefig(path, dpi=120)
            print('Temporary PNG created:', path.is_file())
            # Inspect here with a local viewer if desired before context exits.
    finally:
        plt.close(fig)
```

Expected output:

```text
Median: 3.0
Fliers: [9]
Density area: 1.0
Temporary PNG created: True
```

`boxplot` returns a dictionary of artist lists; inspect the median, box, whiskers, caps and fliers. `tick_labels` is the supported name on our baseline (older Matplotlib code may use `labels`); the plot is vertical by default. `hist` returns arrays for density and edges, plus patches. NumPy's `diff` computes successive widths. Multiplying density by width and summing recovers unit area. `pie` with the provided positive total returns wedges, labels and percentage texts when `autopct` is set. Matplotlib can normalize input by default; our numbers really partition the observed total. The example does not generalize pie rendering to signed or empty values.

## 12. Testing and systematic debugging

Test the transformed values first, then artist values, then rendering. A chart that exists on disk may contain incorrect counts or mislabeled axes. Pixel-perfect image comparisons can be sensitive to fonts, renderer versions, antialiasing and platform differences. Use semantic artist tests plus targeted visual review; neither alone is complete. Numeric expected values must come from the manual table, not from the same function being tested. Keep independent test fixtures and do not weaken expected values to match a defect.

### 12.1 Demonstration D3 — executable verification

Save as `test_chart_selection.py` beside the two scripts. This is the guided test suite; the independent exercises later require additional tests you design yourself. The `with self.assertRaises(...)` construct is a test assertion; runtime validation still uses explicit exceptions. Tests create private temporary paths and close figures even if checks fail. Pillow (a Matplotlib dependency) decodes the PNG in the test. The mock is used only to inject export failure, not to replace the analytics or normal rendering path.

```python
# test_chart_selection.py
import math
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest
from unittest.mock import patch
import numpy as np
from chart_selection import (plt, fixture, summarize, reject_rate,
                             draw_report, save_report, COARSE, FINE)
from chart_details import draw_details
from matplotlib.figure import Figure
from PIL import Image


class ChartTests(unittest.TestCase):
    def test_summary(self):
        rows = fixture()
        original = [r.copy() for r in rows]
        summary = summarize(rows)
        self.assertEqual(rows, original)
        self.assertEqual(summary['total'], 8)
        self.assertEqual(summary['missing'], 1)
        self.assertEqual(summary['groups'], {
            'A': {'accepted': 3, 'rejected': 1},
            'B': {'accepted': 3, 'rejected': 1}})
        self.assertEqual([reject_rate(summary['days'][d]) for d in range(1, 6)],
                         [0.5, 0.0, None, 0.5, 0.0])
        self.assertEqual(summary['pairs'], {'A': [(1, 100), (2, 200), (4, 400), (6, 900)],
                                           'B': [(2, 200), (3, 300), (5, 500)]})

    def test_empty_and_boundary(self):
        self.assertEqual(summarize([])['total'], 0)
        self.assertIsNone(reject_rate({'accepted': 0, 'rejected': 0}))
        row = dict(fixture()[0], size_kib=0, latency_ms=0)
        self.assertEqual(summarize([row])['pairs']['A'], [(0, 0)])
        row = dict(row, size_kib=1000, latency_ms=10000)
        self.assertEqual(summarize([row])['pairs']['A'], [(1000, 10000)])

    def test_invalid_rows(self):
        first = fixture()[0]
        bad = [dict(first, latency_ms=-1), dict(first, latency_ms=math.nan),
               dict(first, day=True), dict(first, size_kib=1001),
               dict(first, service='C'), dict(first, outcome='unknown'),
               dict(first, id=''), dict(first, extra=1), dict(first, latency_ms=10001)]
        for row in bad:
            with self.subTest(row=row), self.assertRaises(ValueError):
                summarize([row])
        with self.assertRaises(ValueError):
            summarize([first, first.copy()])
        with self.assertRaises(ValueError):
            summarize([first] * 1001)

    def test_chart_artists(self):
        fig = plt.figure()
        try:
            artists = draw_report(fig, summarize(fixture()))
            self.assertEqual(len(fig.axes), 6)
            self.assertEqual([p.get_height() for p in artists['bars']], [4, 4])
            self.assertEqual(fig.axes[0].get_ylim()[0], 0)
            self.assertEqual(list(artists['line'].get_xdata()), [1, 2, 3, 4, 5])
            y = artists['line'].get_ydata()
            np.testing.assert_allclose(y, [50, 0, np.nan, 50, 0], equal_nan=True)
            for h, expected, edges in zip(artists['histograms'], ([3, 3, 1], [1, 2, 2, 1, 0, 1]), (COARSE, FINE)):
                np.testing.assert_array_equal(h[0], expected)
                np.testing.assert_array_equal(h[1], edges)
                self.assertEqual(sum(h[0]), 7)
                self.assertEqual([p.get_height() for p in h[2]], expected)
            self.assertEqual(len(artists['histograms']), 2)
            np.testing.assert_array_equal(artists['scatters']['A'].get_offsets(), [[1, 100], [2, 200], [4, 400], [6, 900]])
            np.testing.assert_array_equal(artists['scatters']['B'].get_offsets(), [[2, 200], [3, 300], [5, 500]])
            self.assertEqual([p.get_height() for p in artists['accepted']], [3, 3])
            self.assertEqual([p.get_height() for p in artists['rejected']], [1, 1])
            self.assertEqual([p.get_y() for p in artists['rejected']], [3, 3])
        finally:
            plt.close(fig)

    def test_missing_day_annotation(self):
        rows = fixture() + [dict(fixture()[0], id='r9', day=3)]
        fig = plt.figure()
        try:
            draw_report(fig, summarize(rows))
            self.assertFalse(any('Unobserved days' in t.get_text() for t in fig.axes[1].texts))
            self.assertEqual([t.get_text() for t in fig.axes[1].get_xticklabels()],
                             ['1\nn=2', '2\nn=2', '3\nn=1', '4\nn=2', '5\nn=2'])
        finally:
            plt.close(fig)

    def test_no_latency(self):
        rows = [dict(r, latency_ms=None) for r in fixture()]
        fig = plt.figure()
        try:
            summary = summarize(rows)
            self.assertEqual(summary['missing'], 8)
            artists = draw_report(fig, summary)
            self.assertEqual(artists['histograms'], [])
            self.assertEqual(artists['scatters'], {})
            self.assertEqual([p.get_height() for p in artists['bars']], [4, 4])
            self.assertTrue(any(t.get_text() == 'No measured latency' for t in fig.axes[2].texts))
        finally:
            plt.close(fig)

    def test_single_group(self):
        fig = plt.figure()
        try:
            artists = draw_report(fig, summarize([fixture()[0]]))
            self.assertEqual([p.get_height() for p in artists['bars']], [1, 0])
            self.assertNotIn('B', artists['scatters'])
            self.assertEqual(sum(artists['histograms'][0][0]), 1)
        finally:
            plt.close(fig)

    def test_empty_and_range_failure_cleanup(self):
        before = plt.get_fignums()
        with TemporaryDirectory() as temp:
            for rows in ([], [dict(fixture()[0], latency_ms=901)]):
                target = Path(temp) / 'not-published'
                with self.assertRaises(ValueError):
                    save_report(rows, target)
                self.assertFalse(target.exists())
        self.assertEqual(plt.get_fignums(), before)

    def test_export_and_no_clobber(self):
        before = plt.get_fignums()
        with TemporaryDirectory() as temp:
            target = Path(temp) / 'report'
            path = save_report(fixture(), target)
            initial = path.read_bytes()
            with Image.open(path) as image:
                self.assertEqual(image.size, (1560, 840))
                image.load()
            with self.assertRaises(FileExistsError):
                save_report(fixture(), target)
            self.assertEqual(path.read_bytes(), initial)
        self.assertEqual(plt.get_fignums(), before)

    def test_export_failure(self):
        before = plt.get_fignums()
        with TemporaryDirectory() as temp:
            target = Path(temp) / 'report'
            with patch.object(Figure, 'savefig', side_effect=OSError('synthetic export failure')):
                with self.assertRaises(OSError):
                    save_report(fixture(), target)
            # Incomplete output may remain; the temporary workspace owns it.
        self.assertEqual(plt.get_fignums(), before)

    def test_box_density_log_and_pie(self):
        fig = plt.figure()
        try:
            box, density, edges, points, log_ax, wedges, pct = draw_details(fig)
            self.assertEqual(box['medians'][0].get_ydata().tolist(), [3, 3])
            self.assertEqual(box['whiskers'][0].get_ydata().tolist(), [2, 1])
            self.assertEqual(box['whiskers'][1].get_ydata().tolist(), [4, 4])
            self.assertEqual(box['fliers'][0].get_ydata().tolist(), [9])
            np.testing.assert_allclose(density, [0.2, 1/15, 0.05])
            self.assertAlmostEqual(float(np.sum(density * np.diff(edges))), 1.0)
            np.testing.assert_array_equal(points.get_offsets(), [[99, 0], [100, 1]])
            self.assertEqual(log_ax.get_yscale(), 'log')
            self.assertAlmostEqual(wedges[0].theta2 - wedges[0].theta1, 270)
            self.assertEqual([t.get_text() for t in pct], ['75%', '25%'])
        finally:
            plt.close(fig)

    def test_histogram_endpoints(self):
        counts, _ = np.histogram([0, 3, 6, 10, 11], bins=[0, 3, 6, 10])
        np.testing.assert_array_equal(counts, [1, 1, 2])
        self.assertEqual(sum(counts), 4)  # one explicit exclusion (11)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run `python -m unittest -v test_chart_selection` and `python -O -m unittest -v test_chart_selection`. Expected: 12 tests pass in each mode. Record actual output, not the expected text. To show that tests detect an analytical defect, in a *scratch copy* change the `reject_rate` numerator to accepted. Predict which tests fail (the day-rate and line values). Run the unchanged test suite, record the failure, restore the correct implementation, and run both modes again. Do not change the expected answers. This is a controlled mutation test, not a license to corrupt existing project code.

### 12.2 Debugging matrix

| Symptom | Likely mechanism | Investigation and correction |
|---|---|---|
| Histogram totals differ from measured n | Edges exclude values, missingness, filters | Count included/excluded records; compare edges and manual counts |
| Rates differ from expected | Wrong denominator or averaging group percentages | Recalculate per-group numerator and denominator; compare pooled counts |
| Missing day appears at zero | Missing values filled with 0 | Keep `None` in summary, convert to NaN only for line display |
| Scatter appears implausibly strong | Independent sorting or wrong join | Match by ID; inspect actual offsets against original records |
| Bars appear dramatically different | Truncated baseline | Restore zero or choose a labeled dot plot |
| Box plot whiskers differ from expectations | Percentile or whisker policy | Calculate Q1/Q3, fences, observed endpoints; inspect artists |
| Log axis silently hides data | Nonpositive observations | Explicitly validate; use linear scale when required |
| Matplotlib import fails | Wrong interpreter or missing package | Inspect `sys.executable`, interpreter-specific pip and versions |
| Unexpected blank or repeated plots | Implicit pyplot state / closed figure | Use explicit figure references and correct owner lifecycle |
| File exists or export fails | No-clobber guard or I/O failure | Inspect owned scratch path and error; mark output incomplete |
| Text is clipped or too small | Figure size/layout/label density | Inspect actual render at intended size; simplify labels or adjust layout |

### 12.3 Resource and architecture trade-offs

For n bounded rows, this simple validation/aggregation pass is expected O(n) time for hash-based ID membership under typical hashing, and O(n) memory for IDs and measured pairs. Service and day cardinalities are fixed. A general dataset with arbitrary groups also needs state proportional to distinct groups. A histogram summarizes to b bins, but computing it may use temporary arrays and the original measured values; do not promise O(b) memory for the plotting library. Sorting for a box plot or ECDF can cost O(n log n) for comparison sorting; actual quantile implementations may use selection or other algorithms. A scatter generally retains O(n) points; rendering cost depends on number of marks, layout, backend and output resolution. A raw RGBA buffer at 1560×840 alone uses 1560×840×4 = 5,241,600 bytes (about 5 MiB), excluding artist structures, arrays and encoder memory. These are reasoning estimates, not measured benchmark results. Very large data requires a separate streaming aggregation or bounded sampling design with reproducibility, outlier protection and data coverage disclosure. Do not load all logs just because the output is a small image.

Keep measurement semantics separate from presentation:

```text
Validated records → pure summary / paired data → plotting function
                                             → semantic tests
Plotting function → caller-owned Figure → export → visual review
```

Prefer explicit inputs and clear ownership; do not make an analytics function depend on an open plot window or hidden notebook state. Do not optimize by dropping data without a documented policy. Module 21 owns performance profiling; File 08 later formalizes module extraction from notebooks.

## 13. Guided practice and independent engineering exercises

All exercises below belong to this lesson. Use the common environment, schema and safety limits in Sections 3 and 11; create only scratch scripts, no new canonical project files. For every exercise, record input, predicted result, actual result, commands, versions, tests, resource cleanup and interpretation. Use only synthetic data, fixed bounded inputs and private output paths. Each acceptance requirement must be checked; no actual learner results are assumed. No complete solutions to the independent tasks are supplied. Begin with the guided tasks and progressively remove reliance on examples.

### G1 — Bins and scale sensitivity (guided, beginner)

**Objective / prerequisite:** Section 6, D1, lists and basic division. Explain how the same values produce different histogram shapes without changing the data.

**Problem and contract:** Use the seven known latencies. Keep all data and units fixed. Compare the coarse and fine edges; then choose a third explicit set of finite, increasing edges spanning 0–900. Count must sum to seven. For a deliberate range failure use edges `[0, 300, 600]` and explicitly report the excluded 900 (do not publish the truncated plot as complete). Also compare count vs density for `[1, 2, 2, 3, 9]` with unequal edges.

**Guidance:** Calculate bin membership manually, run D1, inspect `histograms` counts/edges, duplicate the plotting block in a scratch copy with your third edge list, and label y appropriately. For density calculate width and area per bin. Trace values at edges and final edge. Use a zero-included case as a negative test for density (reject before rendering). Check the figure closes after any failed export. Hint: use `np.histogram` as a second implementation check, not as the sole oracle.

**Expected evidence / acceptance:** Two baseline arrays exactly match Section 6; third array matches independent manual calculation; excluded count reported as one; density area is approximately one; no misleading y label; failure handled explicitly. Explain why more bins do not mean more reliable inference.

### G2 — Missingness and paired values (guided, intermediate)

**Objective / prerequisite:** Sections 5 and 7, D1 and `unittest`. Preserve time and paired observations.

**Problem and contract:** Remove r5 from a fresh fixture copy, leaving day 4 with one accepted observation. Change r7 latency to `None`. Keep day 3 absent. Expected total=7, rejected=1, day 4 rate=0%, day 3 undefined, measured latency=5, missing=2. New scatter must omit r7 and r8, and r5 is absent altogether. Change the fixture only in a scratch copy.

**Guidance:** Predict each group/day count, run `summarize`, inspect the line y data and scatter offsets, compare each with the remaining row IDs. Write a negative test for a duplicate ID; it must fail validation before export. Test all-latency-missing input. Hint: separate outcome count from complete-pair count. Avoid independently sorting x and y.

**Expected evidence / acceptance:** Correct totals, day 3 gap, five measured pairs, missing count two, invalid ID rejected and no leaked figures. Provide a short caption that does not mistake missing latency for zero. Explain why the 0% on day 4 is a real observed rate while day 3 is not.

### I1 — Choose a chart from a contract (independent, beginner → intermediate)

**Objective:** Select appropriate representations without copying D1. Prerequisites: Sections 2, 4–5 and File 01.

**Input:** category counts `{'timeout': 12, 'bad_request': 6, 'unavailable': 2}`; separately three daily observations `(1, 6), (3, 10), (4, 2)` with day 2 unobserved. Use integer counts ≥0, unique category names, days 1–4, at most 20 observations. Missing day is not zero. Reject a negative count or duplicate day rather than guess. Use Matplotlib explicit Axes and the common environment.

**Tasks:** Write a small validated summary and two chart functions; select one for category comparison and one for temporal change. State why the rejected alternatives are misleading. Ensure zero baseline for bars, real temporal spacing, an explicit gap, and units. Draw a separate text/table representation. Test normal inputs, zero count, missing day, negative and duplicate-day failure. Inspect exact artist values, close on success/failure, avoid overwrite. Hint 1: categories are not a sequence. Hint 2: build the complete expected day domain before plotting. Expected output includes counts 12,6,2 and observed daily values 6,10,2 at their original times, not a filled zero on day 2.

**Acceptance:** correct encodings and independently verified values; at least one negative test catches wrong data. Submit two figures, a brief chart decision note, tests and commands. No AI solution before your first independent attempt.

### I2 — Weighted rate comparison (independent, intermediate)

**Objective:** Identify aggregation traps and defend denominator. Prerequisite: Sections 9–10, loops/functions.

**Input:** X: rejected=1, total=2; Y: rejected=10, total=100. Add group Z with total=0, rejected=0. Validate integer counts and `0 <= rejected <= total <= 1000`. No hidden dropped group. Output: service comparisons with actual numerators/denominators, overall observed attempt rate, equal-service mean only if explicitly labeling exclusion of Z (undefined service rate), and a textual explanation. For the baseline X/Y totals, hand-compute expected pooled rate 11/102. Z contributes no attempts; it cannot contribute a defined service rate.

**Tasks:** Design function(s) for group and pooled rates, select a bar/dot chart and a volume view if useful. Explain why a 100% stack alone hides sample size. Use labels or accompanying table with counts; preserve unavailable group separately. Test zero total, all valid, all rejected, invalid numerator above total, negative and boolean. Check group counts against hand arithmetic, use tolerance for floating point. Hint 1: sum numerators and denominators separately. Hint 2: a defined zero rate requires positive total. Resource: at most 20 groups and fixed figure. Close exact figure and use new private outputs.

**Acceptance:** no division by zero, no mislabeled means, chart matches group values and includes missingness; independent test fails if pooled rate is replaced with an unweighted mean. Deliver implementation, report and test evidence.

### I3 — Distribution summaries and relationship audit (independent, intermediate → advanced)

**Objective:** Compare two groups while preserving pair alignment and disclose sample sizes. Prerequisites: Sections 6–8, D2 and basic sorting.

**Input:** two synthetic groups with pairs `(size, latency)` in KiB/ms: A `[(1, 10), (2, 20), (3, 30), (4, 40), (5, 90)]`; B `[(1, 40), (2, 35), (3, None), (4, 25), (5, 20)]`. Bounds: 0–100 for both numeric fields; None allowed only for latency. At most 100 rows. Reject malformed or non-finite values. Output common-bin histograms or separate aligned panels, box summary with raw points, and paired scatter (shape-coded). Report group sample sizes and missing values. Expected measured n A=5 B=4; A median 30, B median 30; A's maximum 90 is not automatically invalid. Use explicit common bins covering all observed values.

**Tasks:** Decide whether to use frequency or density based on question; label the scale. Derive quartiles with the linear method and compare to the box artists. Test final edge inclusion, missing latency, invalid negative and all-missing group (no fabricated box). Design a test detecting independent sorting of paired columns. Hint: capture paired tuples before splitting coordinates; box whiskers are observed endpoints. Document why equal medians do not imply equal distributions. Verify actual offsets and bin totals and close figures. Deliver a clear textual interpretation without causal claims.

**Acceptance:** all counted values reconcile, correct n labels, honest scales, tested pairing, empty groups handled, independently explained trade-offs and no hidden exclusions.

### I4 — Debug a misleading chart (independent, advanced foundational)

**Objective:** Review a defective visual workflow as an engineer, rather than simply restyling it. Prerequisites: all sections and test design.

**Problem:** A colleague uses the following intentionally flawed pseudocode. It is not executable Python and is provided for review only.

```text
fill every missing measurement with zero
sort size values independently from latency values
average daily rejection percentages (including empty days as zero)
draw category counts as a connected line
restrict bar y axis to just below minimum count
choose a different histogram range for each service
label the result "larger payloads cause slow processing"
```

Use the Section 3 fixture. Identify each failure and construct a corrected report independently. Input contract and output limits are identical to D1. Tests must detect at least one numerical aggregation defect, one missingness defect and one pairing defect, plus an export failure or existing-output guard. Hint: start with measurement definitions, not plotting. Use a manual oracle; compare with source rows, including r8. Explicitly avoid changing tests to accommodate a defect. Document the before/after semantic differences. Do not make claims about real traffic.

**Acceptance:** all seven defects named and repaired, tests demonstrate meaningful failure before restoration, valid outputs and figure cleanup checked; concise code-review note explains decisions and limitations. Submit the independent implementation and observed evidence, not a restyled version of the broken report.

## 14. Integrated mini-project — analytical chart decision brief

This is a lesson exercise, not a new canonical project or a replacement for `Projects/01-reproducible-data-quality-notebook.md`. Work in a separate local scratch workspace. **Goal:** create a report from a small fabricated attempt dataset that answers four stakeholder questions: category volumes, daily rate, distribution comparison and payload/latency relationship. Include an explicit composition view or justify omitting it. Use the same schema and limits as D1; extend the dataset to at most 30 rows across days 1–5 with at least one missing latency and one unobserved day. Create your own fixture and manual truth table before writing code. The data is synthetic, and the result is not a production dashboard or a statistical model.

Plan: (1) define questions and grain; (2) write measurement, exclusion and denominator policies; (3) validate and summarize; (4) select charts and axes; (5) implement functions using explicit Axes and caller-owned Figure; (6) verify numeric results, artists and readable export; (7) write a text alternative and limitations; (8) deliberately introduce a single defect and prove the test detects it, then restore. No code solution is supplied. Use no network or paid services and no real logs. Limit output to at most six panels in a 14×8 inch figure at no more than 150 DPI. Use safe fresh output directories and close figures in `finally`. Avoid unbounded input, overwrite, and personal data in labels or metadata.

Deliverables within your scratch workspace: fixture, manual expected table, implementation, tests, chart file, readable caption/table, decision note and execution evidence. Acceptance: all counts reconcile, rate denominators correct, unknown day distinguished, missing values disclosed, no silent histogram exclusions, paired values preserved, appropriate scale and chart rationale, meaningful accessible labels and alternate text/table, negative and boundary tests pass, output failure does not leak figures, and learner can defend decisions independently. An unreadable chart or wrong denominator fails even if tests happen to pass. The full notebook workflow comes later.

## 15. Real-world applications and boundaries

| Engineering field | Example of this lesson's transfer | Limitation |
|---|---|---|
| Software/backend | Compare error categories and request latency | Instrumentation and request definitions must be correct |
| Data engineering | Compare rejected-row counts, schema changes and batch quality | Report coverage and do not mix processing errors with business outcomes |
| DevOps/SRE/platform | Time series of error rate and resource utilization | Missing telemetry is not healthy operation; dashboards/alerting later |
| ML engineering | Plot training/validation loss over steps, feature distributions and prediction errors | Compare same split, metric and scale; training curves are not proof of generalization |
| MLOps | Compare model versions on aligned evaluation cohorts | Preserve dataset/version, metric denominator and subgroup coverage |
| GenAI/LLM engineering | Compare token count, latency and cost distributions | Input/output token definitions and workload mix matter |
| Agentic AI | Compare tool-call outcomes and step durations | Agent traces may contain private data; use sanitized aggregates and separate retry definitions |
| AI infrastructure | Scatter throughput vs batch size and compare tail latencies | Hardware/workload/version confounding and benchmark methodology are later topics |

The stage-level data-quality-and-transformation-pipeline and production-python-application can reuse the separation between analytics and rendering. The log-investigation CLI and streaming log toolkit can reuse count and time-window reasoning. Actual project acceptance criteria are owned by their respective files; do not infer them from this lesson. No ML models, confidence intervals, forecasting or live dashboards are required.

## 16. Knowledge assessment and mastery verification

Answer without notes or AI before revisiting the lesson. For computation questions write the intermediate arithmetic. For coding questions produce an independent runnable demonstration. Full assessment solutions are intentionally withheld until you attempt them.

1. Explain why an integer HTTP status code is a category rather than a meaningful continuous measurement.
2. Choose and defend a chart for comparison, trend, distribution, relationship and composition. Give one unsuitable alternative for each.
3. For values `[0, 2, 3, 5, 6, 10, 11]` and edges `[0, 3, 6, 10]`, calculate counts and exclusion count. Explain the final-edge convention.
4. If two bins of widths 1 and 4 contain equal counts, compare their relative frequencies and densities. Explain why density heights are not probabilities.
5. For sorted `[1, 2, 3, 4, 12]`, derive Q1, Q3, median, IQR, fences, whisker endpoints and fliers under the lesson rule.
6. Explain why a rate with no observed attempts is undefined and demonstrate an explicit gap in a line chart.
7. Service X rejects 2/10 and Y rejects 1/100. Compute equal-service mean and pooled attempt rate. Which is suitable for overall observed attempts?
8. Explain why sorting x and y independently can create false association. Give a test that would detect it.
9. Explain how a bar baseline at 98 distorts 99 versus 100. Propose a valid alternative.
10. Describe what equal distances on a base-10 log scale mean. How would you handle a zero or negative measurement?
11. Explain why an outlier marker and an observed positive correlation are not evidence of error or causation.
12. Describe how to verify a chart without trusting image existence or using color alone.
13. Explain why group comparisons may reverse after aggregation, and why denominators and workload strata matter.
14. Describe the failure path when a plot cannot be saved; what is the evidence of cleanup, and what publication guarantee is absent?

### 16.1 Learner completion gate (proposed lesson-level criteria)

These criteria supplement rather than replace approved stage governance. Mark statuses `not started`, `in progress`, `blocked`, or `passed with observed evidence`.

- [ ] Pass the entry diagnostic and independently explain the chart-selection contract.
- [ ] Execute D1–D3; predict and verify actual artist values, bin counts, density area, box summary, gaps, composition and rendered chart labels.
- [ ] Complete G1–G2 and I1–I4 with independent tests and recorded decisions; submit the mini-project.
- [ ] Answer at least 12 of 14 assessment questions correctly, including all critical questions 2–10, 12 and 14. Resolve every critical miss; a numerical score cannot override a blocked check.
- [ ] Show a meaningful deliberate defect fails an unchanged test and the restored implementation passes; demonstrate cleanup and no-clobber behavior.
- [ ] Explain any AI-generated code line by line, reproduce a chart independently without AI and correct a flawed chart from its inputs.
- [ ] Repeat one chart-choice problem and one debugging problem after a day and after a week; record remediation.

### 16.2 Evidence record

| Field | Learner observation |
|---|---|
| Lesson version, date, OS, Python executable and version | |
| Matplotlib, NumPy, Pillow, dependency snapshot and backend | |
| Fixture/data grain, hash if saved, metric/units, sample coverage | |
| Chart choices, scale, bin edges, denominator and missing policy | |
| Manual oracle, command, expected versus observed results | |
| Artist checks, visual inspection and alternative text/table | |
| Normal/optimized tests, negative tests, defect and restored regression | |
| Resource bounds, cleanup, safe output and residual limitations | |
| Independent work, AI use disclosure, reviewer feedback | |
| Remediation and status | |

AI-assisted coding rules: first write the data contract, manual oracle and your own implementation attempt. If AI proposes a chart or code change, inspect whether it changes filters, bins, units, denominators, pairing, missing handling or expected values; reject any unexplained alteration. Never accept claims of tests passing without running them. Do not remove failing tests, mock away analytics or use AI to supply your assessment answers. Prove that an independently constructed test can catch a wrong calculation. Record changes and explain them without AI. Self-review is not independent peer approval.

## 17. Next learning dependency

After passing the learner gate, proceed to `03-seaborn-and-plotly.md` (same subcategory). The conceptual decisions from this lesson transfer to statistical and interactive chart libraries; changing libraries must not change the meaning of the metric. Later `06-figures-for-reports-and-dashboards.md` develops presentation and reporting, and SC02 develops notebook execution and reproducibility. Keep validated data, explicit figure ownership, accessible encoding, independent verification and honest interpretation as reusable engineering habits.
