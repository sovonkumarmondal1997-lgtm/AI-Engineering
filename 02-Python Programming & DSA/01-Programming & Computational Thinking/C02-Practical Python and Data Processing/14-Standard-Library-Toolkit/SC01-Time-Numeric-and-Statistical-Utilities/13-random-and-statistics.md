# 13 — Random and Statistics

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC01-Time-Numeric-and-Statistical-Utilities/`  
**Filename:** `13-random-and-statistics.md`  
**Design sequence:** Category 36/88 · Module 04/26 (not a learning-completion claim)  
**Teaching baseline:** Python 3.13; standard library only.  
**Suggested study budget:** 5–7 focused hours plus remediation; an estimate, not a deadline.

## 1. Purpose, prerequisites and outcomes

Suppose an AI service processes 10,000 requests. You want to examine 100 randomly selected requests, generate realistic-looking synthetic data for testing, and understand whether service latency is consistently low or occasionally very high. Three separate problems are involved: choosing records fairly, reproducing experiments, and summarizing measurements accurately. Python provides `random` for controlled pseudorandom generation and `statistics` for small-to-medium numerical summaries. Neither module can repair a poorly designed experiment or an unreliable dataset.

This lesson completes the time, numeric and statistical subcategory. It uses numerical representation and validation from [14.04](04-math-decimal-fractions-and-numerical-utilities.md), and uses milliseconds as a familiar measurement unit from [14.05](05-time-monotonic-perf-counter-and-duration-measurement.md). Later, the [module project](../Projects/01-standard-library-file-and-time-toolkit.md) may use the same summary principles for file sizes and elapsed durations. Module 25 uses descriptive summaries in reports and notebooks. Formal probability theory, inferential statistics, numerical arrays, ML evaluation and distributed sampling belong to later disciplines.

### 1.1 Entry diagnostic — attempt without AI

| Knowledge | Diagnostic | Remediation |
|---|---|---|
| Numbers and arithmetic | Compute the sum, average and square root of 9; explain integer vs float. | C01 Module 02 and 14.04 |
| Lists, tuples, ranges | Build `list(range(5))`; distinguish an index from its value. | C01 Module 02 |
| Functions, loops, conditions | Write a function that counts values above 10. | C01 Modules 03–04 |
| Sorting and grouping | Sort `[4, 1, 3, 1]` without changing the original. | C01 Module 05 |
| Exceptions and input validation | Reject `None`, `True` and negative measurements explicitly. | Module 06 |
| JSON and reproducibility | Serialize a small dictionary; explain why environment versions matter. | Modules 07–08 |
| Testing | Write an expected-value test and a test for a raised exception. | Module 09 bridge |

No calculus, linear algebra, NumPy, pandas, GPU, database or network is required. For the small test class later, `unittest.TestCase` is a base class that provides assertion methods; advanced OOP is not required.

### 1.2 Learning outcomes

After completing the activities, you should be able to:

- Explain pseudorandomness, seeds, mutable generator state and deterministic replay, including their limitations.
- Select `randrange`, `randint`, `random`, `uniform`, `choice`, `choices`, `sample` and `shuffle` appropriately; distinguish position-based sampling from unique values.
- Generate and interpret representative uniform, Bernoulli/binomial, normal and exponential examples with suitable parameters.
- Calculate and interpret arithmetic mean, median, variance and standard deviation manually and with `statistics`; distinguish sample and population questions and denominators.
- Handle empty, singleton, invalid, missing, non-finite and outlier-containing data according to an explicit policy.
- Use homogeneous numeric representations, choose defensible units and tolerances, and avoid silently hiding invalid observations.
- Build a bounded synthetic-data and sampling utility, verify it using deterministic tests and independently computed oracles, and document its assumptions and reproducibility limits.
- Explain why security tokens require cryptographically secure randomness, not a reproducible `Random` stream.

### 1.3 How to study

Read one concept at a time. Predict each output before running it. Trace seed state and record positions with pencil and paper. Calculate the small statistical examples manually. Execute, vary one input and explain what changed. Complete the guided lab, then put the reference code aside and implement the independent exercises. Finally complete the mini-project and the teach-back. Reading and copying code alone are not mastery.

## 2. Safe, reproducible learning environment

Use a private scratch directory, not the canonical curriculum folder or a production repository. Save the standalone Python blocks E01–E12 as individual scripts; the three guided blocks G01a–G01c belong to three files in the same scratch directory. Run them with Python 3.13 (`py -3.13` on Windows if the launcher is installed). Check your environment:

```bash
python --version
python -c "import sys, platform; print(sys.implementation.name); print(sys.executable); print(platform.platform())"
```

Use only standard-library imports. No external packages, network traffic, cloud services, real customer data or authentication credentials are necessary. Never seed or modify a production random generator for these exercises. Never paste genuine tokens, passwords or user data into examples. The secure-randomness example prints only harmless properties of a disposable locally generated value, not the value itself.

Lab resource budgets: at most 10,000 generated observations per run, at most 10,000 sampling trials in distribution demonstrations, at most 100 independent repeated runs in an exercise and bounded input lists/tuples. Guided latency values are limited to 0–1,000,000 milliseconds; seed values are integers from 0 to 2³²−1. These are instructional limits, not universal engineering thresholds. Do not increase limits to mask a bug. Stop with Ctrl+C if a simple demonstration unexpectedly takes more than ten seconds; inspect loop bounds. Scripts need no administrative permission. Remove only your own scratch files after collecting redacted evidence. The optional mini-project uses temporary files with a private directory and no overwrite of user data.

Examples marked **Expected output** describe the chosen teaching fixture or output properties; they do not claim execution on your machine. Version-sensitive exact random outputs are illustrative for the baseline runtime; correctness tests should usually test properties and replay under the same environment rather than assume all Python releases give identical higher-level draws.

## 3. First principles: randomness, sampling and statistics

### 3.1 What does random mean?

An outcome is uncertain before observing it. Toss a fair coin: there are two possible outcomes, each with probability 1/2. Roll a fair six-sided die: each face has probability 1/6. These are models of physical experiments. A computer program generally needs a practical way to generate sequences that behave like draws from a model.

Probability is a number from 0 to 1 describing a modeled chance. A probability of 0.2 means that an event is expected to occur in roughly one fifth of many comparable independent repetitions under the model. It does not promise that every set of five repetitions contains exactly one event. The observed frequency is `number_of_occurrences / number_of_trials`; it varies from experiment to experiment. For independent identically distributed trials, increasing the number of trials tends to stabilize observed proportions; it does not guarantee a better estimate on every successive run.

A **random variable** assigns numerical values to outcomes, for example the number of failed requests among ten simulated requests. A **distribution** describes how probability is allocated to possible values or ranges. For discrete quantities like request counts, individual values may have nonzero probability. For a continuous model like a normally distributed measurement, probability is assigned to intervals via a density, not to individual exact points. Actual computer-generated floats are discrete approximations to such models.

### 3.2 Data terminology

| Term | Meaning | Example |
|---|---|---|
| Observation | One recorded value or event | One request took 25 ms |
| Population | All units in a specified group of interest | All completed requests in a particular run |
| Sample | Selected subset or collection of draws | 100 selected request positions |
| Sample frame | Available list of eligible units | The 10,000 records retained for the run |
| Parameter | Numerical property of a population or model | True average latency for a defined population |
| Statistic | Numerical summary calculated from data | Average of the 100 selected requests |
| Bias | Systematic tendency to misrepresent a target | Logging only successful requests |
| Variability | Differences among observations | Some requests take 20 ms, others 200 ms |
| Outlier | Observation unusually distant from typical values in context | A timeout-like 900 ms response |

The same dataset can represent a complete population for one question and a sample for another. The ten requests in a test run are the population if the question is 'what was the spread in this run?' They are a sample if the question is 'what is the usual spread of future requests?' State the question first. A full log of successful requests is not a full population of all attempted requests if failures are absent.

### 3.3 Why random selection does not automatically ensure good evidence

Randomly drawing from an incomplete or biased frame cannot recover observations that were never recorded. Sampling independently by request may give frequent users more influence than infrequent users. Time-ordered requests may be correlated because of load, cache behavior and shared infrastructure. A reproducible seed cannot correct those issues. A sample of ten observations can miss a rare failure even if every position had an equal chance of selection. Stratified sampling (selecting within known groups) and cluster-aware/time-aware designs are later topics; here you should recognize when a simple uniform sample does not answer the real question.

```text
Define question → define population and units → build/validate frame
                   ↓
             choose sampling design → select observations
                   ↓
             select statistic → compute → interpret with limitations
```

## 4. Pseudorandom generation and state

### 4.1 How a pseudorandom generator works

A pseudorandom number generator (PRNG) is a deterministic algorithm. It maintains internal state, transforms that state on a draw, and exposes a value derived from it. A seed initializes the state. Conceptually:

```text
seed → initial state S0
           │ draw 1
           ├──→ value X1; next state S1
           │ draw 2
           └──→ value X2; next state S2 → ...
```

This is why the same algorithm, compatible seed and same order of operations can produce the same stream. A seed is not the next generated number and not necessarily a compressed description of arbitrary current state. After three draws, the generator has moved forward. Re-seeding every time restarts the stream and can accidentally produce the same first output repeatedly.

Python's default `Random` generator uses the Mersenne Twister, a deterministic algorithm with a very long period (2¹⁹⁹³⁷−1) and a core floating-point output with 53 bits of precision. The period concerns the underlying generator, not a promise of 2¹⁹⁹³⁷−1 distinct float outputs or permutations. This lesson uses its public API, not its internal state layout or bit-level recurrence. The generated sequence can be statistically useful without being unpredictable to an attacker.

Module-level calls such as `random.randint(...)` share a hidden generator. Imported modules using that generator can change its state. Create an explicit local instance instead:

### E01 — Repeat the same experiment with isolated state

```python
import random

first = random.Random(42)
second = random.Random(42)
a = [first.randint(1, 6) for _ in range(6)]
b = [second.randint(1, 6) for _ in range(6)]
print(a)
print(b)
print(a == b)
```

**Expected output (baseline):**

```text
[6, 1, 1, 6, 3, 2]
[6, 1, 1, 6, 3, 2]
True
```

Trace the first loop: one call per iteration, six calls total. The second generator starts from the same state and makes the same six calls. It reproduces the sequence, not six copies of the first number. A different seed may initialize a different state, but it is not guaranteed to change every output or to produce a different finite sequence. `rng.seed(42)` reinitializes an existing generator; prefer constructing a fresh local generator at the experiment boundary. In Python 3.13, supported seed types are `None`, `int`, `float`, `str`, `bytes` and `bytearray`; this lesson restricts its application seed to a bounded integer for a simple data contract. `Random(0)` is a valid seeded generator. `Random()` or `Random(None)` uses system-provided randomness if available, with a fallback as documented for the implementation; do not assume replay of an unrecorded initialization.

### E02 — Checkpoint and replay generator state

```python
from random import Random

rng = Random(17)
print(round(rng.random(), 6))
checkpoint = rng.getstate()
first = [rng.randrange(10) for _ in range(4)]
rng.setstate(checkpoint)
second = [rng.randrange(10) for _ in range(4)]
print(first)
print(first == second)
```

**Expected output (baseline):**

```text
0.521984
[4, 5, 4, 2]
True
```

`getstate()` returns an object representing current state; `setstate(state)` restores a compatible state. Treat this representation as opaque; do not construct fake state or deserialize untrusted pickle to restore it. Replay is useful for debugging simulations. Saving state is not a security feature and exposing state can undermine unpredictability. In this lab use seeds and generated fixtures rather than serializing arbitrary state.

### 4.2 Reproducibility contract

Record the seed, Python implementation and version, exact input data and order, sampling method, sample size, call order and code revision. `random()` has a documented sequence compatibility commitment with a compatible seeder; many higher-level methods do not promise exact output across versions. `choice` repeated five times and `choices(k=5)` may consume state differently even for equal weights. Different libraries can use different algorithms or initialization rules even with the same integer seed. Changing input ordering also changes which observation a position refers to. An unordered set or iteration over changing data is not a reproducible sample frame. Convert the frame into a stable sequence using a documented ordering rule, such as sorting by unique record ID if ordering is otherwise unspecified.

For concurrent applications, sharing a generator may produce nondeterministic call ordering even if individual draws are thread-safe. Use per-task generators with documented seed assignment; do not assume separate arbitrary seeds prove independent streams. Defer parallel RNG stream design and reproducible GPU training to later modules. Preserve an actual synthetic fixture when exact replay matters across environment changes. Seed once per intended experiment, not inside each iteration.

## 5. Random scalar and sequence APIs

### 5.1 Choose the right scalar function

| API on `rng` | Return value / domain | When to use | Important condition |
|---|---|---|---|
| `random()` | float in [0, 1) | Probability thresholds | Never returns 1.0 |
| `randrange(stop)` | integer in `range(stop)` | Choose an index | Nonempty integer range |
| `randrange(start, stop, step)` | integer from corresponding range | Even positions or bounded steps | Stop excluded; nonzero step |
| `randint(a, b)` | integer from a through b | Simulated die roll | Both endpoints included |
| `uniform(a, b)` | float between endpoints (rounding may include upper endpoint) | Continuous bounded model | Validate finite, reasonable bounds |
| `getrandbits(k)` | nonnegative integer with at most k bits | Non-security bit fixtures | k nonnegative; not cryptographic |

`randint(a, b)` is equivalent to `randrange(a, b+1)`. In Python 3.12 and later, non-integer arguments such as `10.0` are not accepted by `randrange`. Validate a user-entered size and convert only according to its declared schema. A naive `int(rng.random()*n)` is not a reliable general-purpose uniform index algorithm for arbitrary large integer ranges; use `randrange`. Similarly, reducing arbitrary random integers modulo n can introduce bias unless the source range is suitably divisible or a rejection method is used. Public integer APIs handle their selection algorithms for you.

### E03 — Endpoints, indices and bounded draws

```python
from random import Random

rng = Random(7)
print([rng.randint(1, 6) for _ in range(5)])
print([rng.randrange(0, 10, 2) for _ in range(5)])
print(rng.randrange(1))
print(rng.randint(9, 9))
print(0.0 <= rng.random() < 1.0)
print(10.0 <= rng.uniform(10.0, 20.0) <= 20.0)
print(rng.getrandbits(0))
```

**Expected output (baseline):**

```text
[3, 2, 4, 6, 1]
[0, 8, 0, 4, 8]
0
9
True
True
0
```

Try the same example with a different seed. All domain properties must still hold. The scalar endpoint examples `randrange(1)` and `randint(9,9)` have only one possible result; no statistical tolerance is needed. Do not infer from a few outputs that the generator is fair or independent.

### 5.2 Sequence selection: with and without replacement

Imagine five request IDs in a bag. If you draw one ID and return it before the next draw, the next draw can select the same ID. This is **with replacement**. If you remove it, the next draw cannot select that same occurrence. This is **without replacement**. In Python, `sample` works with occurrences/positions, so equal values at different positions can both appear.

| API | Returns | Mutates input? | Meaning |
|---|---|---|---|
| `choice(seq)` | one element | No | One draw from a nonempty sequence |
| `choices(population, weights=None, k=...)` | list | No | k draws with replacement; optional relative weights |
| `sample(population, k)` | list | No | k distinct occurrences without replacement |
| `shuffle(x)` | `None` | Yes | Rearrange mutable sequence in place |

These calls do not deep-copy objects inside a population. If the selected objects are dictionaries, mutating one may mutate the original dictionary referenced by the source list. Copy intentionally when the contract requires isolation; deeper object-copying belongs to 14.16.

For `sample` require 0 ≤ k ≤ population length (or total multiplicity when `counts` is used). For example, `rng.sample(["a", "b"], counts=[2, 1], k=3)` selects the three conceptual occurrences, so it contains two `a` values and one `b` in selection order. Treat counts as nonnegative integer multiplicities with a positive total for a nonempty draw. `choice([])` raises `IndexError`; oversized `sample` raises `ValueError`. On Python 3.11+, a sequence is required rather than a set. `range` is compact and useful for sampling positions without building a list of all integers. For `choices` require a nonempty population and a bounded nonnegative k under your application policy. The library may not reject all inappropriate k or weight values automatically. When IDs must be distinct and values may repeat, sample the indices, then look up the corresponding values.

### E04 — Demonstrate replacement and duplicate values

```python
from random import Random

rng = Random(42)
ids = ["r1", "r2", "r3", "r4"]
print(rng.choice(ids))
print(rng.choices(ids, k=6))
print(rng.sample(ids, 3))
print(ids)
print(rng.sample(["same", "same"], 2))
print(rng.sample(range(10), 0))
```

**Expected output (baseline):**

```text
r1
['r1', 'r2', 'r1', 'r3', 'r3', 'r4']
['r1', 'r3', 'r2']
['r1', 'r2', 'r3', 'r4']
['same', 'same']
[]
```

In the duplicate-value example there are two different positions even though their string values are equal. `len(set(result)) == k` is a sound property only when the input positions have unique values (such as unique indices). It is not an appropriate general test for arbitrary samples. The sample size zero returns an empty list; the later statistical summary cannot summarize it. Selection and summarization have distinct contracts.

### 5.3 Weighted selection

Relative weights are not required to add to one. For `[1, 3, 6]` the sum is 10, so the intended probabilities are 0.1, 0.3 and 0.6. With replacement, each draw uses the same weights. Sampling weighted categories is not the same as sampling weighted records without replacement. The latter is a different algorithm and out of scope.

A conceptual weighted draw partitions a cumulative interval: `[0,1)` for A, `[1,4)` for B, `[4,10)` for C. Draw a position in that interval and determine its segment. Python's `choices` uses floating-point-based selection with cumulative weights; it accepts either relative `weights` or `cum_weights` (not both). The numbers of weights and population entries must match. Weights should be nonnegative and finite with a positive finite total; validate these conditions explicitly. Decimal weights are not supported by the API; do not mix numeric models casually. With very extreme float weights, finite precision can prevent small weights from having the intended relative effect. Use simple bounded weights in this lesson.

### E05 — Weighted sampling and a deterministic boundary

```python
from random import Random

rng = Random(12)
labels = ["small", "medium", "large"]
weights = [1, 3, 6]
draws = rng.choices(labels, weights=weights, k=1000)
counts = {label: draws.count(label) for label in labels}
print(counts)
print(sum(counts.values()))
print(rng.choices(labels, weights=[0, 1, 0], k=4))
```

**Expected output (baseline):**

```text
{'small': 84, 'medium': 311, 'large': 605}
1000
['medium', 'medium', 'medium', 'medium']
```

The frequency is an observation of this seeded experiment, not a guarantee. The zero/one/zero boundary test is deterministic because exactly one outcome has positive weight. A good test checks the count sum and allowed labels. It should not fail merely because 1000 draws produce 93 rather than exactly 100 `small` outcomes. For many categories repeated `.count` scans the sequence; this tiny example has three labels. Later 14.02 introduces `Counter` for one-pass frequency counting.

### E06 — Shuffle safely without losing the original

```python
from random import Random

rng = Random(5)
source = [1, 2, 3, 4, 5]
working = source.copy()
returned = rng.shuffle(working)
print(source)
print(working)
print(returned)
print(sorted(working) == sorted(source))
print(rng.sample(tuple(source), k=len(source)))
```

**Expected output (baseline):**

```text
[1, 2, 3, 4, 5]
[1, 2, 4, 3, 5]
None
True
[5, 1, 2, 4, 3]
```

The shuffle changes positions rather than deleting or inserting elements. The typical in-place shuffle works by selecting and swapping positions as it traverses the sequence (a Fisher–Yates-style procedure); the learner should use the library rather than invent an algorithm. A shuffle can legally return the original order. Tests should verify preservation of length and multiplicity, not insist that order changes. `shuffle` returns `None`; `working = rng.shuffle(working)` would overwrite the reference. A tuple cannot be shuffled in place; `sample` of the full length makes a new list. Because the underlying generator has a finite state period, it cannot cover every possible permutation of arbitrarily long sequences.

## 6. Probability distributions and synthetic data

### 6.1 Common distributions and model choice

| Model | Concept | API | Example and caution |
|---|---|---|---|
| Discrete uniform | Equally likely finite outcomes | `randint(1,6)` | Die roll; no weighting |
| Continuous uniform | Constant density over a bounded interval | `uniform(a,b)` | Random bounded test input, not automatically realistic latency |
| Bernoulli | One success/failure trial with chance p | `rng.random() < p` | Simulated request failure; p must be in [0,1] |
| Binomial | Number of successes among n independent trials of constant p | `binomialvariate(n,p)` | Failed requests among 20 modeled attempts; Python 3.12+ |
| Normal | Symmetric distribution described by center μ and SD σ | `gauss(mu,sigma)` or `normalvariate(mu,sigma)` | Measurement error around a target; can generate negatives |
| Exponential | Nonnegative waiting times under a positive constant rate model | `expovariate(lambd)` | Illustrative interarrival times, mean 1/rate |

Additional distributions include triangular, lognormal, beta and gamma; choose them only when their modeling assumptions fit. Do not confuse a random distribution with a histogram of one finite sample. Avoid adding advanced formulas you cannot explain. Validate positive rate for this exponential use case and nonnegative finite standard deviation for a normal model (zero yields a degenerate constant rather than a nondegenerate continuous normal distribution); Python's API does not necessarily enforce all your domain assumptions. `gauss` has a cached value and a documented simultaneous-call caveat; use local instances and no threading in this lab. `normalvariate` is another normal generator, not a guarantee of identical draws.

A fair Bernoulli trial uses p=0.5. If `u` is uniform on [0,1), then `u < 0.5` is true for roughly half the interval. For p=0 the condition is always false; for p=1 it is always true. This is useful for deterministic edge-case tests. For arbitrary floating probabilities, the discrete precision of the generator limits how finely the thresholds can be represented.

A binomial model adds n such independent trials. Its theoretical expected count is n×p; variance is n×p×(1−p). For n=20 and p=0.1, the expected count is 2 and variance is 1.8. That is a model expectation, not a requirement that a particular run has two failures. Real service failures may be correlated, for example one outage affects many requests. A binomial approximation can then misrepresent risk.

For the exponential example, rate 0.5 per second implies mean interval 2 seconds. Units matter: passing 2 instead of 0.5 would imply a mean of 0.5 seconds, not 2 seconds. Do not use this as a model of actual production arrivals without testing assumptions. A normal distribution with mean 100 ms and standard deviation 30 ms has a nonzero probability of negative values. Clamping negatives to zero changes the distribution; document a truncation/rejection or a different positive-valued model if negative observations are invalid.

### E07 — Sample small distribution fixtures

```python
from random import Random
from statistics import mean

rng = Random(11)
print([rng.random() < 0.2 for _ in range(5)])
print(rng.binomialvariate(n=20, p=0.1))
print(rng.binomialvariate(n=20, p=0.0))
print(rng.binomialvariate(n=20, p=1.0))
normal_values = [rng.gauss(100.0, 30.0) for _ in range(5)]
waiting_times = [rng.expovariate(0.5) for _ in range(5)]
print([round(x, 2) for x in normal_values])
print(round(mean(waiting_times), 2))
print(all(x >= 0.0 for x in waiting_times))
```

**Expected output (baseline; rounded values may vary across environments):**

```text
[False, False, False, False, False]
1
0
20
[57.82, 96.84, 103.56, 87.14, 95.69]
4.1
True
```

Trace which operation consumes the generator state first. Change one parameter, recreate the generator, and compare results. The expected mean of an exponential model is not the observed average of five generated values. Do not make a test require exactly 2.0 for that sample. To compare distribution methods empirically, collect a bounded number of repeated observations, calculate descriptive summaries, and report the seed, size and model. A formal goodness-of-fit test is beyond this lesson.

### E08 — Simulate a probability using observed frequencies

```python
from random import Random
from fractions import Fraction

rng = Random(2025)
trials = 1000
successes = sum(rng.random() < 0.2 for _ in range(trials))
observed = Fraction(successes, trials)
print(successes)
print(f"observed={float(observed):.3f}, model=0.200")
print(0 <= successes <= trials)
```

**Expected output (baseline):**

```text
220
observed=0.220, model=0.200
True
```

A Boolean is usable in a sum because `True` contributes 1 and `False` contributes 0. A Boolean is still not a valid latency measurement in our later application contract. The generator expression does not hold all 1000 Boolean results; it is consumed by `sum`. For fixed count n this simulation takes O(n) draws and uses constant-count working state, ignoring the fixed generator's internal state. The exact `Fraction` represents the observed rate; the displayed decimal rounds for readability. Do not confuse representation accuracy with the reliability of the model.

## 7. Descriptive statistics from first principles

### 7.1 Mean: total divided by number of observations

Let values be x₁, x₂, ..., xₙ, all measuring the same quantity in the same unit. Arithmetic mean is

`mean = (x₁ + x₂ + ... + xₙ) / n`.

For latencies `[10, 20, 30]` ms, total is 60 ms and mean is 20 ms. If 100 requests run serially, total processing duration (ignoring additional overhead) is related to the mean; if requests overlap, mean request latency is not the wall time of the whole batch. For repeated groups of unequal sizes, an overall mean must weight each group by its count. A group of 2 observations with mean 10 and another group of 8 observations with mean 20 gives `(2×10 + 8×20)/10 = 18`, not `(10+20)/2 = 15`.

The mean is sensitive to extreme values. It answers a different question than median. When the question is average resource cost per request, mean is relevant; when the question is typical latency resistant to extreme tails, median may be more informative. Both should be reported with count and context where appropriate.

### 7.2 Median: center of the sorted order

Sort the values in ascending order. For odd n, choose the middle element (index `n//2`, zero-based). For even n, average the two middle elements (indices `n//2-1` and `n//2`). For `[8, 2, 100]`, sorted order is `[2, 8, 100]` and median is 8. For `[1, 2, 5, 9]`, median is `(2+5)/2 = 3.5`. The median may not be an observed value. It does not mean that exactly half the observations are strictly smaller and exactly half strictly larger when ties occur.

For `[1, 2, 3]`, mean=2 and median=2. Add 100: `[1,2,3,100]`; mean becomes 106/4=26.5, median becomes (2+3)/2=2.5. A major tail event changes the mean much more here. The small median does not show how bad the slow request was. A median alone can hide rare severe failures; pair it with range, counts above a threshold or a suitable percentile when the question involves tail performance.

### E09 — Compare mean and median before and after an outlier

```python
from statistics import mean, median, fmean, mode, multimode

base = [1, 2, 3]
with_outlier = base + [100]
for values in (base, with_outlier):
    print(f"n={len(values)} mean={mean(values):.2f} median={median(values):.2f}")
print(fmean([10, 20], weights=[2, 8]))
print(mode(["ok", "error", "ok"]))
print(multimode(["ok", "error", "ok", "error"]))
```

**Expected output:**

```text
n=3 mean=2.00 median=2.00
n=4 mean=26.50 median=2.50
18.0
ok
['ok', 'error']
```

`fmean` returns a float and supports optional weights from Python 3.11. Use bounded valid weights when calculating weighted means. `mode` returns a most frequent value (first encountered in a tie); `multimode` returns all most frequent values in encounter order. Frequency modes can be useful for categories but are not a substitute for the mean or median of latency. An empty `multimode` returns an empty list, whereas empty `mode` raises `StatisticsError`. Avoid assuming identical empty input behavior across all APIs.

### 7.3 Range and measures of spread

Range = maximum − minimum. It is easy to compute but uses only two values. Two datasets may have the same mean and different variability: `[20,20,20]` and `[10,20,30]` both have mean 20 ms; the first has no variability, the second does. Engineers need a measure of how values differ from a center, not only the center.

A deviation is `x - mean`. Summing signed deviations gives zero in exact arithmetic because positive and negative deviations cancel. Squaring them prevents cancellation and emphasizes large deviations. A variance is the sum of squared deviations divided by an appropriate denominator. Standard deviation is the square root of variance; it has the original units (ms), unlike variance (ms²).

### 7.4 Population variance and standard deviation

If the dataset is the full population being described, define population size N, mean μ and variance σ²:

```
μ = sum(x) / N
σ² = sum((x - μ)²) / N
σ = sqrt(σ²)
```

For `[10, 20, 30]`:

| Value (ms) | Deviation from 20 ms | Squared deviation (ms²) |
|---:|---:|---:|
| 10 | -10 | 100 |
| 20 | 0 | 0 |
| 30 | 10 | 100 |
| Total | 0 | 200 |

Population variance = 200/3 ≈ 66.6667 ms². Population SD = √(200/3) ≈ 8.1650 ms. If all values are equal, variance and standard deviation are zero. A one-element population has variance zero; an empty population has no mean or variance. Zero variability for a single observed point does not establish that future measurements will have no variability.

### 7.5 Sample variance and standard deviation

Suppose only those three observations were selected from a larger population whose true mean is unknown. Estimate the population variance using sample mean x̄ and sample size n:

```
x̄ = sum(x) / n
s² = sum((x - x̄)²) / (n - 1)
s = sqrt(s²)
```

For `[10,20,30]`: sample variance = 200/(3−1)=100 ms², sample SD=10 ms. Dividing by n−1 is Bessel's correction. Intuition: once the sample mean is estimated from the same n values, the n deviations must sum to zero. Only n−1 deviations can be freely specified; estimating the mean removes one degree of freedom. For independent identically distributed observations with finite variance, the corrected sample variance is an unbiased estimator of population variance. This statement is about the estimator's expectation over repeated samples, not an individual sample or every possible sampling design. The square root of the sample variance is not generally an unbiased estimator of population standard deviation. For simple random sampling without replacement from a finite population, the n−1 sample variance estimates the finite-population variance defined with denominator N−1; that is not exactly the descriptive N-denominator variance used by `pvariance` on the complete finite run. Do not silently treat the denominators as interchangeable.

If the true population mean were known, a different estimator can use it directly; the ordinary sample formula assumes the mean is estimated from the observations. A sample of size one cannot estimate variance using n−1 because that denominator is zero. Python rejects insufficient input rather than inventing a variance of zero.

### E10 — Verify the formulas, units and population/sample distinction

```python
from statistics import mean, median, variance, stdev, pvariance, pstdev
from fractions import Fraction
from math import sqrt

values = [10, 20, 30]
center = Fraction(sum(values), len(values))
squared = sum((x - center) ** 2 for x in values)
print(f"mean={mean(values)} median={median(values)} squared_sum={squared}")
print(f"population: {pvariance(values):.4f}, {pstdev(values):.4f}")
print(f"sample: {variance(values):.4f}, {stdev(values):.4f}")
print(f"manual: {squared / len(values)}, {sqrt(squared / (len(values)-1)):.4f}")
print(pvariance([7]), pstdev([7]))
```

**Expected output:**

```text
mean=20 median=20 squared_sum=200
population: 66.6667, 8.1650
sample: 100.0000, 10.0000
manual: 200/3, 10.0000
0 0.0
```

Using `Fraction` creates an independent exact arithmetic representation of the manual squared-deviation calculation. Comparing approximate square roots requires a suitable tolerance; compare exact fractions exactly where possible. Try a constant list `[7,7,7]` and then a second list `[5,7,9]` with the same mean. Explain the difference in spread. Do not confuse SD with uncertainty of the mean (standard error), range, or error from a known target.

## 8. The `statistics` API and numerical behavior

| Function | Accepted data / result | Minimum size / caveat |
|---|---|---|
| `mean(data)` | arithmetic average; preserves suitable numeric types | 1 |
| `fmean(data, weights=None)` | floating average; optional weighting | 1; valid weights and nonzero total |
| `median(data)` | middle value(s) of sorted data | 1; even count averages two values |
| `median_low(data)` / `median_high(data)` | select a middle observed value | 1 |
| `pvariance(data, mu=None)` | descriptive population variance | 1 |
| `pstdev(data, mu=None)` | population SD | 1 |
| `variance(data, xbar=None)` | sample variance | 2 |
| `stdev(data, xbar=None)` | sample SD | 2 |
| `mode(data)` | first most common value | 1; ties need policy |
| `multimode(data)` | all most common values | 0 allowed |
| `quantiles(data, n=4, method='exclusive')` | n−1 interpolated cut points | 1 on 3.13; use sufficiently many observations for meaningful interpretation |

`StatisticsError` is a subclass of `ValueError`. Input values to numeric summaries should have a consistent type and unit. The standard library supports typical integer, float, Decimal and Fraction data in many statistics functions; mixed-type behavior is not a general portability guarantee. `fmean` intentionally returns a float, not an exact Decimal. Functions requiring square roots may produce approximations even when inputs are exact. For monetary reporting, maintain the numeric contract from 14.04; do not convert money to float to make a statistics function convenient. In code handling integer/float measurements, explicitly convert to bounded floats where that is the chosen policy.

The optional `mu` and `xbar` parameters let callers provide an appropriate mean; they are not arbitrary tuning parameters. Passing the wrong mean can return a meaningless squared-deviation result. Prefer leaving them omitted unless you have a justified and verified calculation. The exact implementation can differ by Python version; the formulas are the conceptual definitions rather than claims that all library operations execute the simple textbook loops verbatim.

### 8.1 Numerical stability and precision

The algebraic identity `variance = mean(x²) - mean(x)²` holds for a population in exact arithmetic. With binary floats and values near a very large common offset, both terms may be huge and very close. Subtraction can lose most of the meaningful digits (catastrophic cancellation). A direct deviations-based calculation is easier to reason about, but even it requires care with rounding and extreme magnitudes. Prefer the standard-library implementations for bounded scalar data; use exact integer/Fraction arithmetic as an independent oracle on small fixtures. For high-volume numerical arrays and stable online/distributed algorithms, later modules cover appropriate tools and validation.

### E11 — Exact values, cancellation and missing-data handling

```python
from decimal import Decimal
from fractions import Fraction
from math import isfinite
from statistics import StatisticsError, mean, pvariance, stdev

print(mean([Decimal("0.1"), Decimal("0.2")]))
print(pvariance([Fraction(1, 3), Fraction(2, 3)]))
large = [1e12 + 1.0, 1e12 + 2.0, 1e12 + 3.0]
naive = sum(x * x for x in large) / len(large) - (sum(large) / len(large)) ** 2
print(f"naive variance={naive:.6f}")
print(f"library variance={pvariance(large):.6f}")
print([isfinite(x) for x in [0.0, float('nan'), float('inf')]])
for data in ([], [1]):
    try:
        print(stdev(data))
    except StatisticsError as exc:
        print(type(exc).__name__)
```

**Expected output (baseline; cancellation result is floating-point environment dependent):**

```text
0.15
1/36
naive variance=134217728.000000
library variance=0.666667
[True, False, False]
StatisticsError
StatisticsError
```

The first results use homogeneous Decimal and Fraction inputs. The correct population variance of three values separated by 1 is 2/3 regardless of their common offset (provided the differences are representable). The naive identity can yield zero, negative values or another inaccurate result in floats; it is not enough to clamp negative results to zero. Fix the calculation or use an appropriate library. Also note that values at still larger magnitudes may already be indistinguishable when represented as floats; no later algorithm can recover precision lost at input conversion. For fixed bounded fixtures, use `math.isclose` with justified absolute/relative tolerance for nonexact quantities, not `round` as a substitute for correctness testing.

### 8.2 Quantiles and interpretation (awareness)

The median is a central quantile. Other quantiles describe positions farther into the distribution, such as 95th percentile (p95). `statistics.quantiles` offers `inclusive` and `exclusive` conventions; results differ, and the standard library interpolates between order statistics according to its method. On a tiny sample a high percentile has little supporting information; an interpolated cut may not be an observed measurement. Under some methods, extrapolation can even produce cut points outside the observed min/max for small datasets. Report the method, count and unit. Do not use a tiny synthetic sample as a production p99 estimate. The project in this lesson deliberately uses count, mean, median, variance and SD rather than adding arbitrary tail quantiles. Later visualization and ML mathematics modules cover more detailed interpretation.

### 8.3 Missing, invalid, nonfinite and exceptional values

A data point can be missing (`None`, absent field), not a number (`NaN`), infinite, wrong type (`"12"` as text), outside a domain range, or a genuine but extreme measurement. These are different situations. NaN does not have normal comparison behavior; sorting data containing NaN can produce surprising medians. Do not silently pass missing and non-finite data into descriptive statistics. A valid large latency might be a real incident; treating it as invalid merely because it is large can bias the report.

Choose a boundary policy before computing anything:

- **Strict:** reject the batch if required values are malformed; do not produce a plausible-looking report from incomplete input.
- **Quarantine:** explicitly isolate invalid records, record reason counts and accepted/rejected totals; compute only from accepted records and disclose the resulting population. If no valid values remain, report unavailable rather than inventing zero.
- **Imputation:** replacing missing data with a modeled value changes the data and may change variance; this requires a separate justified statistical procedure and provenance. It is not the default in this lesson.

A string received from a CSV file can be explicitly parsed according to a field schema; `summarize_latencies` in this lesson accepts already parsed numerical measurements and does not parse text itself. Never accept Boolean values as latency merely because `bool` subclasses `int`. Finite checking alone does not enforce units, reasonable magnitude, or allowed types. Reject negative latency for the chosen nonnegative duration contract; a negative temperature may be perfectly valid for another contract. If latency includes censored timeouts, a service report needs a defined policy for timeout status and actual elapsed duration rather than silently dropping those records.

## 9. Security, sampling and reproducibility are different requirements

A seeded PRNG is excellent for repeatable test inputs but inappropriate for password reset tokens, session secrets, API keys, cryptographic nonces or unpredictable authentication challenges. An attacker must not be able to predict a security value from the seed, prior outputs or state. Python's `secrets` uses operating-system-provided secure randomness. `random.SystemRandom` also uses OS randomness; it is not intended to offer deterministic seed replay. For secret tokens use a security design that also covers sufficient entropy, secure storage, expiry, one-time use, rotation and comparison. Those topics belong primarily to 14.12 and the secure coding module.

### E12 — Security boundary, not a randomness-quality test

```python
from random import Random
import secrets

print(Random(5).randrange(100) == Random(5).randrange(100))
disposable = secrets.token_hex(16)
print(len(disposable) == 32)
print(all(c in "0123456789abcdef" for c in disposable))
print(0 <= secrets.randbelow(10) < 10)
```

**Expected output properties:**

```text
True
True
True
True
```

Hex uses two characters per byte; the example demonstrates representation only, not a recommendation that 16 bytes meets every token policy. It never prints the token. Length and character-set tests do not establish cryptographic security; rely on a suitable documented security API, not homemade statistical tests. Do not replace `secrets` with a fixed seed to make authentication tests predictable; inject a harmless test double at the appropriate boundary in a test environment. Do not reuse real authentication values as fixtures.

## 10. Guided practical coding — Synthetic latency sampling and descriptive summary toolkit

**Difficulty:** Intermediate. **Purpose:** Implement a reusable small utility that generates a bounded deterministic synthetic run, samples observation positions without replacement and produces an explicitly labeled population or sample summary. **Prerequisites:** Sections 3–9, C01 functions/loops/sequences, Module 06 validation, 07 JSON, 08 imports and 09 test basics. **Tools:** Python 3.13 and standard modules `random`, `math`, `statistics`, `json`, `sys`, `unittest`; no external data, services or installation. The scenario is an educational latency audit, not a measurement of an actual application.

### 10.1 Problem and contract before implementation

A service team wants a repeatable test fixture for reviewing a small reporting pipeline. Generate integer latencies in milliseconds, then compute a full-run descriptive summary and an audit sample. The two summaries must be visibly labeled so downstream users do not confuse the denominator. Never infer statistical significance from the report. The seeded data is a fixture and the generated distribution is a deliberately simple bounded uniform model, not a claim about actual inference latency.

| Interface | Input | Return / rules |
|---|---|---|
| `generate_latencies(seed, count)` | exact integer seed 0..2³²−1; count 1..10,000 | List of integers 10..100 inclusive, local RNG; no global RNG mutation |
| `summarize_latencies(values, *, kind)` | list/tuple of 1..10,000 built-in ints/floats, finite 0..1,000,000 ms; `kind` either `population` or `sample` | Dict with kind, count, unit, min, max, mean, median, variance, SD; sample requires at least 2 values |
| `build_report(seed, count, sample_size)` | valid seed/count; exact integer 2..count for sample | metadata, full-run summary, sample indices, sample summary; source and sampling seeds documented |

Type errors use `TypeError`; semantically invalid bounds, non-finite values, invalid kind strings and insufficient data use `ValueError`. Use `type(x) in (int,float)` intentionally to reject bool and arbitrary custom numeric subclasses. Validate the domain before converting to float so an enormous integer cannot cause overflow during conversion. Use a maximum list length to bound local processing; callers must enforce byte/record limits before constructing large input objects. Only the built-in list/tuple types are accepted; arbitrary potentially infinite iterables are not supported by this teaching implementation. All numbers in a summary are computed on normalized floats, not formatted strings. Mean, median and SD units are ms; variance is ms². JSON output must use `allow_nan=False`. Preserve the input object and order; never mutate caller data.

**Sampling policy:** use `Random(seed)` for fixture generation and `Random(seed + 1)` for index sampling. The second internal seed can be 2³² when the external seed is maximal; `Random` accepts it. This simple separation avoids one stage consuming the other stage's mutable generator state. It does not prove mathematical independence between random streams. Sample positions without replacement even if latency values repeat. Retain positions in draw order; do not pretend that positions are real user IDs. In real data, stable record identifiers and a deterministic frame order are required.

**Success invariants:** count matches input length; min ≤ median and mean ≤ max (also min ≤ mean and median ≤ max); variance and SD nonnegative; SD² agrees with variance within justified floating tolerance; population singleton produces zero dispersion; sample singleton is rejected; same inputs in the same environment reproduce the report; sample indices are unique and in range; reported sample summary matches the selected records. All failures are explicit; no partial success dictionary returned on validation errors.

### 10.2 Architecture and implementation plan

```text
validate configuration ──→ local fixture generator ──→ bounded values
                                          │                │
                                          │                ├─→ population summary
                                          │                │
                     separate local RNG ──┴─→ sample indices
                                                           │
                                                           └─→ selected values → sample summary
                                                                                    │
                                            metadata + summaries + indices ────────→ report
                                                                                     │
                                                                  presentation / JSON (separate)
```

Break the problem into pure computation and the boundary: integer validation, measurement validation, statistical summarization, fixture generation, sampling and reporting. A local seeded computation is deterministic for the same environment and inputs; it performs no external I/O. The CLI/demo handles printing. If validation fails, the caller decides whether to reject a run, not the statistical function. Explicit exceptions remain in optimized mode. The tests verify expected behavior independently of print formatting.

### G01a — Create `latency_toolkit.py` in your scratch workspace

```python
from math import isfinite
from random import Random
import statistics as stats
import sys

MAX_COUNT = 10_000
MAX_SEED = 2**32 - 1
MAX_LATENCY_MS = 1_000_000


def bounded_int(value, name, low, high):
    if type(value) is not int:
        raise TypeError(f"{name} must be an integer")
    if not low <= value <= high:
        raise ValueError(f"{name} outside permitted range")
    return value


def generate_latencies(seed, count):
    bounded_int(seed, "seed", 0, MAX_SEED)
    bounded_int(count, "count", 1, MAX_COUNT)
    rng = Random(seed)
    return [rng.randint(10, 100) for _ in range(count)]


def summarize_latencies(values, *, kind):
    if type(kind) is not str:
        raise TypeError("kind must be a string")
    if kind not in ("population", "sample"):
        raise ValueError("kind must be population or sample")
    if type(values) not in (list, tuple):
        raise TypeError("values must be a list or tuple")
    bounded_int(len(values), "observation count", 1, MAX_COUNT)
    if kind == "sample" and len(values) < 2:
        raise ValueError("sample dispersion requires at least two observations")

    clean = []
    for index, value in enumerate(values):
        if type(value) not in (int, float):
            raise TypeError(f"observation {index}: expected a number")
        if not 0 <= value <= MAX_LATENCY_MS:
            raise ValueError(f"observation {index}: outside permitted range")
        # The bounds already exclude NaN and infinities; explicit finite check
        # documents the measurement contract and protects future bound changes.
        if not isfinite(value):
            raise ValueError(f"observation {index}: nonfinite measurement")
        clean.append(float(value))

    if kind == "population":
        var = stats.pvariance(clean)
        sd = stats.pstdev(clean)
    else:
        var = stats.variance(clean)
        sd = stats.stdev(clean)
    return {
        "kind": kind,
        "count": len(clean),
        "unit": "ms",
        "variance_unit": "ms^2",
        "min": min(clean),
        "max": max(clean),
        "mean": stats.mean(clean),
        "median": stats.median(clean),
        "variance": var,
        "stdev": sd,
    }


def build_report(seed, count, sample_size):
    bounded_int(seed, "seed", 0, MAX_SEED)
    bounded_int(count, "count", 2, MAX_COUNT)
    bounded_int(sample_size, "sample_size", 2, count)
    values = generate_latencies(seed, count)
    indices = Random(seed + 1).sample(range(count), sample_size)
    selected = [values[index] for index in indices]
    return {
        "metadata": {
            "fixture": "uniform-integer-latency-v1",
            "fixture_seed": seed,
            "sample_seed": seed + 1,
            "population_size": count,
            "sample_size": sample_size,
            "sampling": "uniform-positions-without-replacement",
            "python": sys.version.split()[0],
            "implementation": sys.implementation.name,
        },
        "population": summarize_latencies(values, kind="population"),
        "sample_indices": indices,
        "sample": summarize_latencies(selected, kind="sample"),
    }
```

The order of range and finite checks is deliberate: `0 <= value <= MAX_LATENCY_MS` returns false for NaN/infinity, and rejects oversized integers before `isfinite` converts them. The finite check is redundant under the present finite bounds but clarifies the rule; it is not a claim of a different error message for NaN. `clean` is a bounded normalized copy so sorting or operations never alter the caller's object. We do not implement custom statistics algorithms for production use. The summary calls library functions separately, potentially repeating scans; this is acceptable for the small bound and readability. A high-volume implementation would need profiling, a stable numerical algorithm and explicit approximation policies, not blind optimization.

### G01b — Create `demo_latency.py`

```python
import json
from latency_toolkit import build_report, generate_latencies

values = generate_latencies(42, 5)
report = build_report(42, 5, 3)
print("fixture:", values)
print("sample indices:", report["sample_indices"])
print("population mean:", round(report["population"]["mean"], 2))
print("sample mean:", round(report["sample"]["mean"], 2))
print("population variance:", round(report["population"]["variance"], 4))
print("sample variance:", round(report["sample"]["variance"], 4))
print("JSON round-trip:", json.loads(json.dumps(report, allow_nan=False)) == report)
```

Run from the scratch workspace:

```bash
python demo_latency.py
```

**Expected output (baseline):**

```text
fixture: [91, 24, 13, 45, 41]
sample indices: [0, 2, 3]
population mean: 42.8
sample mean: 49.67
population variance: 714.56
sample variance: 1537.3333
JSON round-trip: True
```

Walkthrough: `generate_latencies(42, 5)` consumes five local draws. `build_report` recreates the same fixture, selects three indices from the range using seed 43 and indexes into the unchanged values list. The population summary uses denominator 5; the sample summary uses denominator 2. The sample mean need not equal the full-run mean. `round` only affects the printed display; raw report fields retain the computed float values. `json.dumps(..., allow_nan=False)` is the serialization boundary and prevents nonstandard NaN/Infinity output. Exact metadata includes your actual interpreter version and is expected to differ if your environment differs.

### G01c — Create `test_latency_toolkit.py`

```python
import json
import math
import random
import unittest
from fractions import Fraction
from latency_toolkit import (
    build_report, generate_latencies, summarize_latencies, MAX_SEED, MAX_COUNT
)


class LatencyTests(unittest.TestCase):
    def test_fixed_population(self):
        result = summarize_latencies([10, 20, 30], kind="population")
        self.assertEqual(result["count"], 3)
        self.assertEqual(result["mean"], 20)
        self.assertEqual(result["median"], 20)
        self.assertEqual(result["min"], 10)
        self.assertEqual(result["max"], 30)
        self.assertEqual(result["unit"], "ms")
        self.assertEqual(result["variance_unit"], "ms^2")
        self.assertTrue(math.isclose(result["variance"], 200/3, rel_tol=1e-12))
        self.assertTrue(math.isclose(result["stdev"], math.sqrt(200/3), rel_tol=1e-12))

    def test_fixed_sample(self):
        result = summarize_latencies([10, 20, 30], kind="sample")
        self.assertEqual(result["kind"], "sample")
        self.assertEqual(result["variance"], 100)
        self.assertEqual(result["stdev"], 10)

    def test_singleton_and_constant(self):
        result = summarize_latencies([7], kind="population")
        self.assertEqual(result["variance"], 0)
        self.assertEqual(result["stdev"], 0)
        self.assertEqual(summarize_latencies([7, 7], kind="sample")["stdev"], 0)
        with self.assertRaises(ValueError):
            summarize_latencies([7], kind="sample")

    def test_even_median_and_original(self):
        data = [8, 2, 10, 4]
        original = data.copy()
        result = summarize_latencies(data, kind="population")
        self.assertEqual(result["median"], 6)
        self.assertEqual(data, original)

    def test_invalid_types(self):
        for bad in (True, None, "12", 1+2j):
            with self.subTest(bad=bad), self.assertRaises(TypeError):
                summarize_latencies([bad], kind="population")
        with self.assertRaises(TypeError):
            summarize_latencies(iter([1, 2]), kind="population")
        with self.assertRaises(TypeError):
            summarize_latencies([1], kind=1)

    def test_invalid_values(self):
        for bad in (-1, 1_000_001, 10**400, float('nan'), float('inf'), -float('inf')):
            with self.subTest(bad=bad), self.assertRaises(ValueError):
                summarize_latencies([bad], kind="population")
        with self.assertRaises(ValueError):
            summarize_latencies([], kind="population")
        with self.assertRaises(ValueError):
            summarize_latencies([0], kind="unknown")
        with self.assertRaises(ValueError):
            summarize_latencies([0] * (MAX_COUNT + 1), kind="population")

    def test_numeric_boundaries(self):
        result = summarize_latencies((0, 1_000_000), kind="population")
        self.assertEqual(result["mean"], 500_000)
        self.assertEqual(result["variance"], 250_000_000_000)
        self.assertEqual(result["stdev"], 500_000)

    def test_seed_and_count_contract(self):
        for seed in (0, MAX_SEED):
            self.assertEqual(len(generate_latencies(seed, 1)), 1)
        for seed in (-1, MAX_SEED + 1):
            with self.assertRaises(ValueError):
                generate_latencies(seed, 1)
        for count in (0, MAX_COUNT + 1):
            with self.assertRaises(ValueError):
                generate_latencies(0, count)
        with self.assertRaises(TypeError):
            generate_latencies(True, 1)
        with self.assertRaises(TypeError):
            generate_latencies(1, 2.0)
        for k in (0, 1, 6):
            with self.assertRaises(ValueError):
                build_report(0, 5, k)
        with self.assertRaises(ValueError):
            build_report(0, 1, 1)
        with self.assertRaises(TypeError):
            build_report(0, 5, True)

    def test_replay_and_global_state(self):
        before = random.getstate()
        a = build_report(42, 20, 5)
        b = build_report(42, 20, 5)
        self.assertEqual(a, b)
        self.assertEqual(random.getstate(), before)
        self.assertEqual(a["metadata"]["sample_seed"], 43)
        self.assertEqual(len(a["sample_indices"]), 5)
        self.assertEqual(len(set(a["sample_indices"])), 5)
        self.assertTrue(all(0 <= i < 20 for i in a["sample_indices"]))
        self.assertEqual(a["population"]["count"], 20)
        self.assertEqual(a["sample"]["count"], 5)

    def test_report_matches_independent_oracle(self):
        data = generate_latencies(77, 10)
        report = build_report(77, 10, 4)
        selected = [data[i] for i in report["sample_indices"]]
        n = len(selected)
        center = Fraction(sum(selected), n)
        expected_var = sum((Fraction(x) - center)**2 for x in selected) / (n - 1)
        self.assertTrue(math.isclose(report["sample"]["mean"], float(center), rel_tol=1e-12))
        self.assertTrue(math.isclose(report["sample"]["variance"], float(expected_var), rel_tol=1e-12))
        self.assertTrue(math.isclose(report["sample"]["stdev"], math.sqrt(expected_var), rel_tol=1e-12))
        self.assertEqual(json.loads(json.dumps(report, allow_nan=False)), report)

    def test_full_size_and_generator_bounds(self):
        data = generate_latencies(MAX_SEED, MAX_COUNT)
        self.assertEqual(len(data), MAX_COUNT)
        self.assertTrue(all(type(x) is int and 10 <= x <= 100 for x in data))
        report = build_report(MAX_SEED, 5, 5)
        self.assertEqual(sorted(report["sample_indices"]), list(range(5)))
        self.assertEqual(report["population"]["mean"], report["sample"]["mean"])
        self.assertEqual(report["population"]["median"], report["sample"]["median"])


if __name__ == "__main__":
    unittest.main()
```

Run:

```bash
python -m unittest -v test_latency_toolkit
python -O -m unittest -v test_latency_toolkit
```

**Expected:** all 11 test methods pass in both runs. `-O` removes ordinary Python assert statements; `unittest` assertion methods still perform checks. Required input validation uses explicit exceptions and remains active in both modes. A subtest allows several bad inputs to be tested while still identifying which case failed. The exact `Fraction` oracle for sample variance is not simply a second call to `statistics.variance` and can expose denominator errors.

### 10.3 Guided activities, execution trace and test design

1. Before copying the code, write a contract table for seed, count, sample size and value bounds. Draw a list of five positions; choose three distinct positions manually and calculate the expected sample mean/variance.
2. Create the three files. Run the demo and tests; record your observed results. Inspect the code: identify where validation happens, where each RNG is constructed and where data is copied.
3. Change the seed from 42 to 43 in the demo consistently. Predict which properties will remain and which outputs may change; rerun twice.
4. Try `(0, 0)`, singleton population, sample `[0,0]`, duplicate values and maximum seed. Compare expected type, value and unit fields. Try `None`, `NaN`, negative and an oversized integer using the negative tests, not external data.
5. Add a new test with a known even-length sample; compute its expected variance by hand. Deliberately substitute `pvariance` for `variance` in a temporary copy, run tests and confirm a failure. Restore the original implementation and rerun both modes. Do not weaken tests to obtain a green result.
6. Independently implement a variant without the reference in view: the function takes a list of unique request IDs plus a requested sample size and returns indices and IDs without mutation. Define duplicate-ID handling and test it. Do not edit the canonical course file.

| Scenario | Expected result / test oracle |
|---|---|
| Full run `[10,20,30]` | mean 20, population variance 200/3, SD ≈ 8.165 |
| Sample `[10,20,30]` | mean 20, sample variance 100, SD 10 |
| Even `[8,2,10,4]` | median 6, source unchanged |
| Singleton population | zero spread, count 1 |
| Singleton sample or empty data | explicit error |
| Nonfinite, wrong type, negative, huge | rejection according to contract, no partial result |
| Full-size sampling with unique indices | permutation of indices, same mean and median as full run |
| Two identical runs | same report within the same environment |
| Original module-level RNG | state unchanged |
| Strict JSON | successful parse and exact field round-trip for these bounded values |

If tests fail, read the first assertion difference. Distinguish a formula bug from a unit error, version-sensitive random sequence, unsupported type or invalid fixture. Inspect the data/denominator rather than adding a broad `except Exception`. If the reference tests all pass, you must still be able to explain every function and add an independent test. Test success alone is not proof of completeness.

### 10.4 Resource and complexity review

Let n be full-run size and k sample size. Fixture generation takes n draws and holds O(n) list elements. Selection from `range(n)` avoids constructing the input frame list explicitly, but `sample` may allocate working storage depending on the algorithm and k/n; the returned k indices require O(k) storage. Lookup of k list positions is O(k). A summary makes a normalized list, scans it and sorts a copy for median; a conservative upper bound for ordinary bounded float data is O(n log n) time and O(n) extra storage, with additional numeric arithmetic costs depending on magnitude and implementation. For both summaries overall, this is O(n log n + k log k) time under the same assumptions and O(n+k) storage. Python's exact/intermediate arithmetic may have nonconstant bit costs; no universal timing guarantee is made. Do not claim constant memory or a measured runtime. The implementation retains all n observations and is intentionally bounded, not streaming. For an unbounded source choose an incremental algorithm and a defined sampling design; later modules cover those trade-offs.

No external resource is acquired beyond ordinary memory and scratch source files. No changes to global RNG state, no real credentials, no production records, no network and no paid dependencies. If a test fails, keep the original evidence, fix the isolated scratch copy and rerun; delete only the temporary copy afterward.

### 10.5 Deliverables and acceptance

Submit your three local scripts, a copy of your contract table, both test transcripts, the fixed seed and version record, at least one manually calculated oracle and your independent variant. All mandatory scenarios above must pass. Explain the distinction between the population/sample labels, why sample uses n−1, why index uniqueness matters when values duplicate, why the RNG is local and why a seed is not a cryptographic secret. No mandatory check may be averaged away by an overall score. Record any remaining gap before proceeding.

## 11. Independent exercises — solutions intentionally withheld

Complete these after the guided lab. Use the same scratch environment, bounds and no external data. Each exercise is an independent implementation: write your own test contract before coding. The common evidence package is code, command/version, input, expected and actual output, at least one normal, boundary and invalid-input test, a diagnosis of any failure, and a short explanation of complexity and trade-offs. No permanent file in the canonical curriculum tree is authorized. Do not use AI for the first attempt; use graduated hints only if blocked.

### Exercise I01 — Reproducible inspection sampler (beginner)

**Purpose / prerequisites:** sections 4–5; sequences, functions and validation. **Problem:** implement `choose_records(ids, k, seed)` returning a new list of selected unique IDs from a stable list. IDs must be distinct nonempty strings of at most 32 characters; list size 1..1000; k exact integer from 0..len(ids); seed 0..2³²−1. Reject invalid type, duplicate ID, invalid k and oversize list explicitly. Do not mutate IDs or global generator state. Sampling is uniform without replacement; return selection order. With k=0 output `[]`; with IDs `['a','b','c']` and k=3, output contains all three exactly once in some order. Repeat calls with the same seed/frame must agree in the same environment.

**Guidance:** first validate frame, then bounds, then select. Trace positions and distinguish membership from multiplicity. Hint 1: check that input values meet the schema before using them as set elements. Hint 2: use a local RNG and a sequence API that selects distinct positions. No full implementation provided. Test singleton, k=0, k=n, k>n, duplicate, Boolean k, malformed ID, no mutation and deterministic replay; also ensure the expected source ordering is documented. Discuss O(n) validation memory for uniqueness and bounded output storage. Deliver tests and a rationale for stable ordering. Acceptance: all specified cases pass; no unnecessary random resampling to force distinct output.

### Exercise I02 — Weighted synthetic request categories (intermediate)

**Purpose / prerequisites:** sections 5–6; numeric validation. **Problem:** implement `generate_categories(labels, weights, count, seed)` with replacement. Labels are 1..20 distinct nonempty strings; weights are equally sized list/tuple of built-in ints/floats, finite and between 0 and 1000, at least one positive. Count is an exact integer 0..10,000. Seed follows lab contract. Reject mismatched lengths, empty frame, all-zero/negative/non-finite weights, Boolean inputs and wrong types. Return a dictionary of counts for every label including zero. The sum must equal count. Example `['A','B'], [0,1], count=4` yields `{'A':0,'B':4}`; count=0 yields zero for both.

**Hints:** (1) validate weights before any random draw, (2) weighted choices returns a list, (3) initialize frequency counts once. Compare the observed proportions for `[1,3]` with theoretical 1/4 and 3/4 using two fixed seeds; explain why the exact frequencies need not match. Test zero/positive boundary, replay, invalid values and count reconciliation rather than hard-coding exact statistical frequencies. A list of count draws is bounded O(count); a frequency dictionary needs O(number of labels). Do not use real traffic or monetary weights. Acceptance: all tests pass, and your written interpretation does not claim empirical proof of distribution correctness from one run.

### Exercise I03 — Descriptive statistics without the library (intermediate)

**Purpose / prerequisites:** sections 7–8; fractions, loops, sorting. Implement `manual_summary(values, kind)` for a nonempty list of at most 100 exact integers between −1000 and 1000; reject bool, invalid kind and sample singleton. Return mean, median and variance as `Fraction` values and SD as a float. Do not use `statistics` in the implementation; it may be used in separate tests. For `[1,2,3]`: population mean and median 2, variance 2/3, SD √(2/3); sample variance 1, SD 1. For `[1,2,5,9]`, median 7/2. For `[9]` population variance zero and sample invalid.

**Hints:** sort a copy, derive odd/even indices, compute deviations from an exact mean, choose denominator from question, take square root only at the final step. Test negative values, repeated values, input mutation, invalid input and both modes. Verify that translating all values by a constant changes center but not variance while scaling by 2 scales variance by 4 (stay inside bounds). Use exact comparisons for Fraction and `isclose` for square roots. Discuss sorting complexity, memory and arbitrary-precision arithmetic costs. No complete solution supplied. Acceptance: manual oracles and independent library comparison agree within specified numeric contract; explain units and why n−1 is not used for the full population.

### Exercise I04 — Malformed-data accounting (advanced within scope)

**Purpose / prerequisites:** Module 06 boundary validation, 07 structured records, section 8. Implement `inspect_batch(records)` for a list of at most 1000 already-parsed raw values. Accept exact built-in int/float, finite 0..1000 ms; quarantine all other values. Return `total`, `accepted`, `rejected`, reason counts (`type`, `nonfinite`, `range`), and a population summary of accepted values, or `None` when none accepted. Reason policy: type check first, then finite for floats, then range; huge integers should be checked without float conversion. Keep no raw invalid values in diagnostics. Example `[10, None, float('nan'), -1, 30]` → total 5, accepted 2, rejected 3, one of each reason, mean and median 20, population variance 100. Empty input → all counts zero, summary unavailable. Reject an unsupported outer container or oversize list as a fatal boundary error.

**Hints:** separate validation from aggregation; initialize reason counters; compare accounting totals before returning; reuse library summaries on clean data. Test all-invalid, all-valid, mixed, Boolean, huge integer, infinity, boundary 0/1000, duplicate observations, oversize frame. Reorder input and compare summary numerically (count and reasons must remain exact). State that quarantine changes the population and may bias results. Avoid silent record loss, and never replace missing data by zero. Use bounded O(n) memory for accepted values; sorting median costs O(n log n) in the usual bounded model. Deliver a contract, reason reconciliation and tests. Acceptance: `total == accepted + rejected`, `rejected == sum(reason_counts.values())` and explicit unavailable summaries hold in every scenario.

## 12. Integrated mini-project — Reproducible synthetic service quality report

**Difficulty:** Advanced within this lesson; independent project, not the official Module 14 project. **Goal:** combine seeded fixtures, sampling, strict/quarantine data policy and descriptive reporting into a small reproducible utility. Work only in scratch files of your own choosing; no new official project directory. **Prerequisites:** complete all four independent exercises and the guided test walkthrough; JSON and temporary file usage from 07/06 (preview `TemporaryDirectory` if needed). **Tools:** Python 3.13 standard library `random`, `statistics`, `math`, `json`, `tempfile`, `pathlib`, `unittest`, optionally `time.perf_counter_ns` from 14.05 for an observed duration record. No external packages, production data, real inference calls or paid APIs.

### 12.1 Requirements and architecture

Simulate a bounded run of service requests containing unique stable IDs formed as `f"r{index:04d}"` for indices 0 through size−1 and synthetic integer latency ms. Start with an explicit design decision: uniform 10..100 ms baseline, with a specified small Bernoulli chance of generating a separate synthetic slow value 500..1000 ms. This is a hypothetical fixture, not a calibrated production distribution. Seed local generators; document exact seed assignment and draw order. Set the seed 0..2³²−1, size 2..1000, sample size 2..size, probability of slow event 0..1 finite and numeric (not bool). Do not infer real failure rates from this synthetic simulation.

Create a validated frame. You may introduce a separate hand-written malformed fixture to test strict rejection or quarantine; do not silently combine invalid rows with the simulated run. Each record has exactly an `id` and `latency_ms`; reject invalid identifiers, duplicate IDs and invalid latency measurements. Choose strict policy or quarantine with explicit counts and reasons. If fewer than two eligible rows remain, do not fabricate a sample variance. Report failure or unavailable according to the documented contract. Preserve input order or deliberately sort by ID before sampling and record the ordering policy.

```text
validated config → synthetic fixture → validate/reconcile frame
                                            ├─→ descriptive full-frame report
                                            └─→ sample indices/IDs → sample report
                  metadata + counts + policy + units + summaries → strict JSON
```

Separate generator, validator, sampler, summary and publisher responsibilities. Define the schema before writing code. Include metadata (schema revision, code revision identifier, seed(s), generator parameters, Python implementation/version, size, frame order, sample method), accepted/rejected counts, full-frame and sample labels, min/max/mean/median/variance/SD with units, sample IDs, and count of observations above a chosen threshold (e.g. 300 ms). Report the threshold and strict `>` vs `>=` rule. Use population statistics for the accepted full frame and sample statistics for sampled records. Label any sample inference limitation. Do not treat threshold exceedance as a real-world SLO guarantee.

### 12.2 Implementation sequence (no complete solution)

1. Write a small requirements table with type, format, range, sample count, failure policy and output fields. Calculate a manual fixture `[10,20,30,900]` with a sample containing positions 0 and 3. Expected full mean 240, median 25; sample mean/median 455, sample variance 396050, sample SD approximately 629.325. The full frame has one value strictly above 300. These are fixed oracle values independent of random draws.
2. Implement config validation and two reproducible local streams (data and sample), then generate stable IDs and bounded data. Test probability 0 and 1 deterministically. Do not rely on exact random fixtures across Python releases.
3. Implement the strict or quarantine validation policy. Test a malformed hand fixture with missing fields, duplicate IDs and non-finite values. Reconcile counts and define behavior if insufficient valid records remain.
4. Write a summary function, selection function and report assembly. Avoid raw diagnostic payloads. Verify population vs sample variance using your manual oracle and compare report results to source records.
5. Use `json.dumps(report, allow_nan=False)` and parse back for schema checks. If saving a report, create a `TemporaryDirectory` in a private workspace and open an output file in exclusive mode `'x'` with UTF-8. Do not overwrite a source or write outside the scratch directory. Check round-trip contents before the context exits. If you need evidence after cleanup, copy only the redacted report to a new authorized scratch location with exclusive creation. Never delete a user directory.
6. Write tests covering normal, boundary, malformed and failure cases. Execute normal and optimized modes. Optionally measure elapsed runtime for a fixed count using the performance counter lesson; record inputs, units and multiple trials, not a speedup claim. Never substitute a fake latency measurement for the real clock observation.
7. Modify one meaningful behavior without AI (change threshold policy or switch from strict to documented quarantine). Predict tests that must change, add an independent regression test and defend your code.

### 12.3 Acceptance, constraints and evidence

| Mandatory check | Expected evidence |
|---|---|
| Fixed hand fixture | Correct manually calculated metrics, sample IDs and threshold count |
| Reproducibility | Same configuration and environment → same data and report, excluding optional separately recorded runtime |
| Sampling correctness | Distinct eligible IDs and positions; invalid/oversized sample rejected |
| Data validity | Explicit policy and accounting, no NaN/Infinity JSON or fabricated zero summaries |
| Outlier interpretation | Compare mean and median before/after a slow event; explain why neither alone measures tail risk |
| Resource and file safety | Bounded counts, private temporary location, no clobber, context exits even on ordinary failure |
| Tests | All mandatory cases pass in normal and optimized runs; meaningful test detects an injected wrong denominator or sample policy |
| Independent defense | Explain each stage and implement a small variant without viewing generated code |

For n≤1000 the materialized approach is intentionally simple; median sorting and bounded copies are acceptable. If the size contract changes, revisit memory, performance and the sampling design. Do not claim a streaming report if lists materialize all data. Stop and investigate unexpected hangs or filesystem errors; ordinary temporary cleanup should occur on context exit but power loss and process kill are not guaranteed cleanup. Record code, version, fixture and commands, observed test results, redacted report, assumptions and known limitations. A failed critical check blocks the mini-project; remediate and rerun rather than averaging it away.

## 13. Systematic debugging and common misconceptions

| Symptom or mistake | Root cause to investigate | Corrective approach |
|---|---|---|
| Every draw seems identical | RNG recreated or re-seeded inside loop | Construct once per experiment; trace state advancement |
| Replayed fixture changes | Changed version, input order, method or draw order | Compare metadata and fixture hashes; reproduce exact environment |
| Sample contains duplicate values | Different occurrences contain equal values, or used `choices` | Sample unique indices; test the contract, not value uniqueness blindly |
| Variable is `None` after shuffle | In-place function return assigned back | Keep the original reference; copy before shuffle if necessary |
| Exception on empty choice/sample | Nonempty frame or k bounds missing | Explicit validation; zero sample has a separate contract |
| Weighted sampling error | Wrong length, invalid total or weight type | Validate before drawing; do not catch and default to uniform |
| Negative synthetic latency | Normal model unbounded | Choose suitable model or document truncation/rejection |
| Median unexpected with NaN | Invalid nonordered input | Enforce explicit missing/nonfinite policy before statistics |
| Different variance values from tools | Sample vs population convention or missing-data policy | Compare denominator, eligible count, unit and data representation |
| Sample SD of one record fails | n−1 is zero | Report insufficient observations, not 0 |
| Very small or negative computed variance | Float cancellation or wrong algorithm | Use documented library and exact small fixture oracle |
| Mean of group averages differs | Unequal group sizes | Weight by counts for an overall per-record mean |
| Tests occasionally fail | Tests demand exact random frequencies or timing | Test deterministic invariants; separate exploratory statistics |
| Seeded token appears safe | Confused statistical randomness with unpredictability | Use `secrets` and appropriate security policy |
| p95 changes between tools | Different quantile conventions or small data | Document method, data and count; avoid false precision |

Debug in this order: reproduce a small input; inspect input types, units and valid count; predict a mathematical result; inspect sample membership; trace the seed and draw sequence; compare output with independent oracle; fix the smallest defect; rerun positive/negative/regression tests. Unexpected implementation failures should propagate rather than be silently translated into successful output. Error messages should identify field/index and reason without echoing potentially private values.

## 14. Engineering applications and trade-offs

| Domain | Practical use | Limitation to communicate |
|---|---|---|
| Software/backend engineering | Deterministic fixtures, random inspection of request IDs | Synthetic fixtures do not prove behavior with real input distributions |
| Data engineering | Sample records for quality inspection, reconcile invalid counts | Sampling cannot replace full checks for mandatory uniqueness or critical defects |
| DevOps/SRE | Summarize latency or batch duration | Mean/median alone hide tails; define window, units and failures |
| ML engineering | Seed-controlled data shuffle, baseline distributions and summary checks | Avoid train/test leakage; random splits may be invalid for groups/time series |
| MLOps | Record dataset/experiment versions and compare descriptive metrics | A fixed seed does not guarantee identical GPU or multi-library training |
| Generative AI engineering | Sample evaluation prompts or synthetic test cases | Need representative coverage; temperature and model sampling have separate APIs |
| AI agent engineering | Reproducible simulation of failure cases and sampled trajectories | Agents may be nondeterministic externally; do not hide failures in averages |
| AI infrastructure | Audit resource-use samples and latency variability | Correlation, load and missing events matter; distributional assumptions need validation |

A small standard-library implementation avoids extra dependencies and is ideal for learning and bounded scalar utility work. For multidimensional arrays, large datasets, vectorized computation and inferential statistics, libraries such as NumPy and SciPy (third-party, not standard library) can provide appropriate capabilities. Choosing them introduces dependency, compatibility, reproducibility and numeric-policy decisions. Defer those libraries to their assigned curricula. For unbounded streams, mean can be maintained with a running count and total (with suitable numerical stability); variance needs stable accumulation/merge formulas, and exact median generally needs retaining/order information or an external strategy. Approximate quantile algorithms trade accuracy for storage and require an error contract. No unbounded algorithm is implemented here.

The basic architecture principle is to keep source generation, selection policy, validation, numerical computation and I/O separate. This enables a test to supply a fixed fixture rather than rely on actual hardware randomness or real-time service responses. Use explicit configuration rather than global generator mutation. A report should retain enough context to explain its numbers: population definition, unit, count, missing-data policy, sample design, random seed and software version. A mean without that context is not necessarily actionable evidence.

## 15. Version compatibility and operational boundaries

| Feature | Baseline considerations |
|---|---|
| `Random`, `seed`, `getstate` | Standard library; higher-level replay may change with version/call order; use compatible seed and recorded fixture |
| `choices` | Added 3.6; all-zero weights error from 3.9; validate explicitly |
| `sample(..., counts=...)` | Counts added 3.9; sequence requirement from 3.11 |
| `randrange` integer arguments | Automatic conversion of nonintegers removed in 3.12 |
| `binomialvariate` | Added in 3.12; use explicit Bernoulli loop on older supported versions if needed, not identical sequences |
| `statistics` | Added 3.4; `fmean` and `multimode` added 3.8; `fmean` weights added 3.11 |
| `quantiles` | Added 3.8; 3.13 supports one data point; meaningful percentiles still need adequate data |
| `secrets` | Added 3.6; security APIs do not depend on deterministic seeded replay |

No claim that Python 3.13 is the latest release. Check your patch version and supported runtime. `Random` and basic stats APIs are portable across usual Python implementations, but exact random sequences, floating arithmetic details and performance may depend on version and environment. Record those differences rather than changing tests to hide them. No external library installation or OS changes are required for these exercises. On systems with different shell launchers, invoke the intended interpreter directly.

## 16. Independent assessment and mastery verification

Answer without AI and without referring to the lesson initially. Then consult the relevant section to correct gaps. Do not accept answers copied from code; explain them in your own words. No complete independent assessment solutions are supplied before your attempt.

1. Explain deterministic pseudorandomness and the difference between seed and current state.
2. Why should two separate seeded `Random` instances be preferred to resetting the global generator in a library?
3. What can Python promise about a compatible seeded `random()` stream, and what does it not promise about higher-level methods?
4. Compare `randrange(1,6)` and `randint(1,6)` including endpoints.
5. Which API selects one record, a sample of distinct positions, and a sample that allows replacement?
6. Why can `sample(['a','a'], 2)` return equal values without violating the contract?
7. Explain the return and mutation behavior of `shuffle`.
8. Why can a shuffle legally leave the order unchanged?
9. Convert relative weights `[2,3,5]` to probabilities; describe invalid-weight cases.
10. Explain the difference between a Bernoulli and a binomial model. Identify its independence assumption.
11. Explain the units of an exponential rate parameter and how it relates to mean waiting time.
12. Why might a normal model be inappropriate for nonnegative latency?
13. Define population, sample, statistic and sampling frame using a service log scenario.
14. Calculate mean and median of `[4,9,11,20]` manually.
15. Recalculate both after adding 1000; explain how the answers change.
16. Calculate population and sample variance of `[2,4,6]`, then their standard deviations.
17. Explain the denominator n−1 without claiming that sample standard deviation itself is unbiased.
18. What is the difference between the units of variance and standard deviation?
19. Why does a singleton population have zero dispersion but a singleton sample cannot estimate variance using n−1?
20. Why should `NaN`, infinity, missing and wrong-type values be handled before computing a report?
21. Explain why an outlier is not automatically an invalid record.
22. Give an example where the average of group averages is incorrect.
23. Explain why the naive variance identity may fail with large float offsets.
24. Write tests that would catch an accidental `choices` instead of `sample` implementation without depending on run-to-run chance (use a controlled fixed fixture and seed, or a deliberately controlled test double at the selection boundary).
25. Explain why a fixed seed and plausible frequency distribution do not establish cryptographic security.
26. Design a test for an invalid sample size, a singleton sample and a fully valid constant population.
27. Describe how to make a report reproducible across runs and what evidence is needed if a different Python version produces a different sample.
28. Explain why a random subset of incomplete logs may not represent all attempted requests.

### 16.1 AI-assisted coding verification

First solve the exercises without AI. If you later use AI to review your code, ask it to identify specific contract violations, give a counterexample and explain why a proposed change helps. Independently check library APIs and manually calculate at least one result. Treat AI output as an unverified proposal. Do not accept tests that merely call the same implementation twice, delete failing cases, replace meaningful computation with mocks, round everything until results match, or demand exact random frequencies. Keep an original test transcript; verify that a deliberate mutation (wrong denominator, weakened validation or replacement policy) fails a targeted test; restore and rerun. Never give AI private real logs, secret tokens or generator state from security systems.

### 16.2 Evidence template for your learning record

| Field | Learner record (fill with actual observations) |
|---|---|
| Lesson / code revision | |
| Python version, implementation, OS | |
| Dependency list (standard library) | |
| Seed(s), method, input ordering and fixture | |
| Population / sample definition and units | |
| Missing/invalid policy and limits | |
| Execution command | |
| Expected results and independent oracle | |
| Actual output and test transcript | |
| Negative-case and mutation evidence | |
| Remaining limitations / remediation | |
| Independent variant and teach-back outcome | |

Use statuses `not started`, `in progress`, `blocked` or `passed with observed evidence`. The reference results in this lesson are not your execution record. No private data, paths or credentials should be published.

### 16.3 Mastery gate (proposed lesson-level criteria; stage policy takes precedence)

- [ ] Entry diagnostic resolved; explain probability, seed state, replacement and population/sample terms without notes.
- [ ] Predict, run and explain all twelve standalone demonstrations, including at least one controlled variation for each API family.
- [ ] Independently compute mean, median, population/sample variance and SD for two hand fixtures; compare using exact arithmetic or justified tolerance.
- [ ] Complete the guided lab; all mandatory tests pass in normal and optimized mode; add a test with an independent oracle and demonstrate one meaningful mutation failure and restoration.
- [ ] Complete all four independent exercises with the required negative and boundary cases, without initial AI assistance.
- [ ] Complete the mini-project and verify every mandatory acceptance criterion. Document sampling and missing-data limits.
- [ ] Answer the assessment and defend the security boundary; no critical misunderstanding about replacement, sample size, denominator, invalid data or cryptographic randomness.
- [ ] Produce the evidence record and explain a variant implementation without referring to generated code.

If a mandatory check fails, identify the exact gap: sampling/seed state → sections 4–5; distribution assumptions → 6; manual statistics → 7–8; validation → 8.3/06; security → 9; implementation/testing → 10–13. Reproduce the smallest failing example, correct it, add a regression test, rerun and explain again. Retake a small exercise after a day and after a week for retention. Do not treat time spent or reading completion as demonstrated competency. No test outcome or completion is pre-filled.

## 17. Curriculum handoff

This lesson combines earlier arithmetic and time-measurement concepts with reproducible sampling and descriptive statistics. Next in the prescribed module order is `../SC02-Collections-Iteration-and-Functional-Utilities/02-counter-defaultdict-and-deque.md`, which introduces frequency counting and other specialized collections useful for category summaries. Later lessons on configuration, file metadata, secure randomness, streaming, visualization and notebook workflows reuse the ideas here. Proceed only after completing the applicable learning gate; curriculum file-design status and learner mastery are separate.
