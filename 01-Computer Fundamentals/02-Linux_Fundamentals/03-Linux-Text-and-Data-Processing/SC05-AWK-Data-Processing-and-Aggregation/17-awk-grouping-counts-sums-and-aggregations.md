# 17 — AWK: Grouping, Counts, Sums, and Aggregations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC05-AWK-Data-Processing-and-Aggregation/`  
**Level:** foundational to applied Linux data processing  
**Suggested study time:** 5–7 hours including independent practice; a planning estimate, not a required completion speed.

## 1. Purpose, prerequisites, and learning outcomes

File 16 computes a value for each record independently. This lesson moves from record-local decisions to a stateful summary across records. A grouped report can turn thousands of application events into a count per service, total elapsed milliseconds per endpoint, a histogram of dataset labels, or a summary of transaction amounts by category. Aggregation reduces the number of output rows, but deliberately loses individual record details. It is essential to establish what each row represents, which rows belong together, what denominators mean, and whether all input was processed before trusting a smaller report.

| Prerequisite | Required skill |
|---|---|
| [File 15 — AWK execution model](15-awk-records-fields-and-pattern-action-model.md) | Trace record splitting, NR, NF, BEGIN, ordinary rules, next, END. |
| [File 16 — Filtering and computed columns](16-awk-filtering-computed-columns-and-formatting.md) | Validate before coercion; use conditional expressions and fixed printf formats; reason about precision and failed pipelines. |
| [File 10 — Sorting](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md) | Define C-locale key order and distinguish full-line and selected-key sorting. |
| [File 11 — Deduplication](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md) | Distinguish runs from global frequencies and repeated observations from accidental duplicate records. |
| [File 06 — Regex](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Read anchored ASCII ERE and quantifiers. |
| Earlier Linux stage modules | Safely quote commands, handle files and statuses, use redirection, pipes, private workspaces and comparisons. |

Entry diagnostic: predict the three output fields for `awk -F ':' '{print $1,$2+0,NF}'` given `a:001`. Explain why `x:bad` must be rejected before arithmetic, why an empty field differs from zero, and why `sort -u` can destroy meaningful repeated observations. Explain how a failed first pipeline command can be hidden by a successful last command. Review the linked material if any answer is unclear.

By the end, you should be able to choose an aggregation grain and key, trace associative arrays, count records and distinct groups, compute sums, extrema and means, implement conditional aggregation with the correct denominator, detect absent groups, avoid composite-key collisions, explicitly order output, bound memory growth and verify a report using independent arithmetic and negative tests. You should also be able to explain why a successful exit or a plausible total alone is insufficient evidence.

## 2. Aggregation contracts: grain, keys, and measures

A record is one input observation under the declared schema. A group is a set of records having the same key under a chosen equality rule. Aggregation combines the measures of those records into one summary for that group. Grouping is not sorting: input records can arrive interleaved and still belong to the same group. Nor is grouping deduplication: two identical valid rows each contribute unless the upstream contract explicitly establishes that one is an accidental duplicate.

Our first fixture `input/group.txt` contains `a:10`, `b:5`, `a:20` in that order. The key is the category (a or b). The measure is an integer value in arbitrary units. The output grain is one row per observed category. For the main applied report later in this lesson, each row has three fields: `region:state:cents`. One row represents one synthetic transaction, region is a lowercase ASCII category, state is `ok` or `hold`, and cents is a nonnegative integer amount of one invented currency. The group is region, not state. We count all transactions, sum all amounts, track extrema, and separately count and sum `ok` transactions. No tax, refunds, FX, transaction-ID deduplication or actual financial accounting is modeled.

| Measure | Definition | Important interpretation |
|---|---|---|
| Record count | Number of admitted observations in a group | Not number of unique customers or unique IDs. |
| Distinct group count | Number of different keys | Not the sum of record counts. |
| Sum | Add every admitted measure in a group | Units must agree; blank is not zero. |
| Minimum / maximum | Smallest / largest admitted value | Initialize from first observed value, not an arbitrary zero. |
| Arithmetic mean | Sum divided by count | Undefined when count is zero; not a percentile or median. |
| Conditional count | Number satisfying a predicate | Denominator depends on intended population. |
| Conditional sum | Sum only values satisfying a predicate | Zero amount does not imply no qualifying record. |

Trace the first fixture manually before executing anything:

| Step | Record | Count a | Sum a | Count b | Sum b |
|---:|---|---:|---:|---:|---:|
| 0 | Before input | absent | absent | absent | absent |
| 1 | a:10 | 1 | 10 | absent | absent |
| 2 | b:5 | 1 | 10 | 1 | 5 |
| 3 | a:20 | 2 | 30 | 1 | 5 |

The totals are 3 records and 35 units. The mean for a is 30/2 = 15.0, and for b is 5/1 = 5.0. The population mean is 35/3 ≈ 11.67. Averaging the two means gives 10, which is wrong for the population because the groups are unequal in size. This is the distinction between a macro-average (equal weight per group) and a record-weighted mean. Both may be useful, but never label one as the other.

## 3. Associative arrays and membership

An associative array is a mapping from a key to a value, rather than a fixed sequence of numbered slots. Conceptually it resembles a labeled drawer: the category name retrieves its own accumulator. In AWK, `n[k]` means the element whose subscript is k, converted to a string as required. Arrays begin empty and can expand dynamically. For example, `n["api"]++` increments the count for api, initially using zero in numeric context. `s["api"] += 12` accumulates its measure. These are independent arrays: a key in n is not automatically a key in s. Use one authoritative membership array (n here) and update all related arrays together.

Internally, many implementations including mawk use lookup structures with hash-based access to locate array entries efficiently. The implementation may optimize integer and string keys differently; neither memory footprint nor traversal sequence is an AWK-language guarantee. A lookup is conceptually key conversion, search for an existing entry, optional allocation of a new entry, then value access or update. Do not infer ordering from the internal hash table. Ordinary arrays retain state across record-processing cycles and are accessible in END.

The expression `k in n` tests membership without creating a missing element. In contrast, an ordinary access to `n[k]` can create an element initialized to an empty string/numeric zero. This matters when processing many unknown keys: checking `if (n[k] == 0)` is not a read-only membership test. It also confuses a legitimate zero stored value with absence. Use `if (!(k in n))` for first-observation logic and `if (k in n)` before looking up optional data. `delete n[k]` removes the element; it does not automatically remove associated entries in other arrays. A variable cannot simultaneously serve as both an array and scalar in the same scope.

Preserve textual identity: `001` and `1` are different labels in a schema that declares them different. Build the key as `"id:" $1` rather than `$1+0`. Explicitly specify whether case, whitespace, leading zeroes and Unicode normalization are part of equality; do not silently lowercase or strip characters. Our strict grammar admits only a small ASCII set and uses a constant prefix-free category spelling as the key. Numeric expressions are converted to strings for indexing; floating-point conversion formats can collapse distinct numbers into the same representation. Never rely on floating-point numbers as unique identifiers.

## 4. Initialization, accumulation, and finalization

The following is pseudocode, not a standalone shell command:

```text
for each admitted record:
    validate key and measure before arithmetic or array access
    if key not present:
        reserve one group within limit
        set min and max to this first measure
    increment count[key]
    add measure to sum[key]
    update min[key] and max[key]
    if condition true:
        increment qualifying count[key]
        add measure to qualifying sum[key]
after all input:
    reject report if any invalid input or incomplete scan
    for each observed key:
        check count[key] > 0
        derive mean from sum[key] / count[key]
        emit fixed schema
sort emitted rows, independently validate and publish only on success
```

`BEGIN` initializes explicit constants or an allowed category catalog once. Normal actions run for each record; validation and a `next` guard prevent later rules from consuming invalid rows. `END` executes after the usual input scan, or after a normal explicit exit from an ordinary rule; fatal errors may prevent it from running. A script can deliberately stop early and still execute END, so END is not proof of EOF. Maintain a separate abort flag, and never emit a successful report on an aborted scan. Set rejection policies explicitly. The shell must check the final process and pipeline statuses.

`n[k]++` counts every valid record; `s[k] += v` adds v. Initialize extrema only on first observation: `if (!(k in n)) { lo[k]=v; hi[k]=v }`. Update extrema only with validated measures. This avoids false minima when all observations are positive and false maxima when all are negative. Our main cents domain is nonnegative, but the general pattern works for validated negative values too. Use first observation, not the truth value of the previous minimum: zero is a valid minimum.

For a running mean you could maintain a running weighted state; here we keep exact bounded sums and counts and derive the mean once. Never add already-computed group averages to get a combined average without retaining their counts. Count observations and valid measures separately when the schema permits optional measures. If an optional amount is blank, the record may contribute to the row count but not to sum, min, max or the measured-value denominator. The main lesson uses strict rejection of missing amounts instead, so count equals number of valid measures. Do not mix these two contracts.

## 5. Conditional aggregation and empty groups

Filtering before aggregation changes the population. Conditional aggregation keeps the full admitted population while tracking a subset. For `north:ok:100`, `north:hold:300`, and `north:ok:0`, north has n=3, sum=400, ok_n=2 and ok_sum=100. The average for all rows is 400/3 ≈ 133.33 cents. The conditional mean among ok rows is 100/2 = 50 cents, not 100/3. If the question is the share of ok records, use ok_n/n = 2/3 ≈ 66.67%. This is not the share of money (100/400 = 25%). Declare each numerator and denominator, unit and population in the report contract.

An observed group with value zero still has a positive count, possibly sum=0, min=0 and max=0. A category with no observations is not present in a naturally grouped report. If a report must show a fixed catalog including absent categories, use a separate catalog array and iterate it, checking `k in n` before computing metrics. Define count=0 and additive sum=0 for an empty group if the business definition allows; extrema and mean are undefined and should use an explicit marker such as `NA`. `NA` is a text sentinel, not a number for subsequent arithmetic. Use a consistent machine-readable schema; `NA` must be accepted by the consumer explicitly. Do not use `0` to fill unknown values just because a numeric column is convenient.

If a conditional count is zero, its conditional sum can be zero but its conditional mean remains undefined. When reporting a ratio or error rate, distinguish no eligible requests from a real observed zero-error rate. No denominator means no rate, not 0%. Compute percentages only after guarding the denominator. A log summary with missing errors may indicate incomplete logging, not flawless service.

## 6. Multi-field keys and collision avoidance

A grouping dimension is an attribute used to partition observations. Two dimensions might be service and status. `n[service,state]++` is portable AWK syntax for a simulated multidimensional subscript: AWK joins the string representations using SUBSEP. It is equivalent to `n[service SUBSEP state]++`; membership is tested as `((service,state) in n)`. The default SUBSEP is normally the control byte represented by octal `\034`. This is not a true nested array in standard AWK. Some implementations, such as GNU AWK, have actual arrays of arrays and additional sorting facilities; do not assume these extensions exist in the installed command.

Naive concatenation without a delimiter collides: `(ab,c)` and `(a,bc)` both become `abc`. Even a delimiter is ambiguous if it can occur in a component: `(a|b,c)` and `(a,b|c)` both become `a|b|c`. The same issue applies to SUBSEP. Changing SUBSEP after keys have been created does not rewrite existing keys; subsequent lookups may miss. The safe choices are:

- Validate each component against a grammar excluding the separator, before constructing the key; keep the separator constant. Use this approach for the synthetic lowercase-region/enum-state domain, where neither component can contain SUBSEP or colon.
- For general strings, use an unambiguous serialization such as a length-prefixed encoding of both components with a specified length unit, e.g. `length(a) ":" a length(b) ":" b`. The decoder must read the exact specified lengths, not simply split on colon. Under C locale for admitted ASCII this is a byte-length convention. In a Unicode system agree on code points or bytes and use the appropriate implementation. Do not decode arbitrary bytes with a character-count convention.
- Use a proper structured grouping engine that supports tuples as first-class keys. Do not assume concatenating untrusted fields with punctuation provides uniqueness.

When serializing output, the same collision rules apply to delimiters in the output columns. We validate component characters before emitting colon-delimited fields. For general quoted CSV, JSON, or TSV with embedded escaping, use a format-aware parser and serializer, not `FS=":"` or `FS=","` as a universal solution. File 26 and later structured-data lessons will cover these formats in depth.

## 7. Precision, units, and mathematical validation

AWK's ordinary arithmetic often uses binary floating point (the tested mawk uses double precision). Many decimal fractions, such as 0.1, are not exactly representable. The ordinary binary64 significand can represent all integers through 2^53 exactly, but not all larger integers. This does not make all integer-looking operations safe: products, sums, counters, numeric-to-string formatting and implementation-specific integer printf behavior need their own bounds. Exact monetary accounting needs an approved currency/scale/rounding/overflow policy, often fixed-point decimal or integer minor units with appropriate checked arithmetic. AWK default floating point is not a universal financial arithmetic solution.

For this bounded synthetic exercise, each amount is a decimal ASCII integer in [0, 99,999], each input has at most 1,000 records, each has at most 32 distinct regions, and all totals are in cents. The largest possible sum is 1,000 × 99,999 = 99,999,000 cents. That is below both 2^31 − 1 and 2^53; the chosen range is conservative for both exact integer arithmetic on the tested runtime and integer output formatting. Count never exceeds 1,000. The same bound holds for a qualifying subset. The minimum and maximum remain in [0,99,999]. An average may be fractional; `%.2f` rounds its presentation, not the stored exact sum. Retain numerator and denominator for downstream calculations. Do not multiply rounded mean by count to recover an exact sum. In a separate latency example, keep units in ms, not mixed seconds and milliseconds. Do not interpret an arbitrary sum of overlapping request durations as elapsed wall time.

Validation identities for a complete successful report with group set G and record count N:

- Sum of group counts = N; sum of group sums = independent sum of input amounts.
- Distinct group count = number of report rows = number of distinct observed keys.
- For each group, count > 0 and min ≤ mean ≤ max before display rounding; min × count ≤ sum ≤ max × count. For exact nonnegative integer input, bounds on sums are useful but not sufficient proof of correct grouping.
- For each group, 0 ≤ qualifying_count ≤ count and 0 ≤ qualifying_sum ≤ sum. If qualifying_count=0, qualifying_sum=0; its mean is NA. If all values are zero and some qualify, the qualifying count must still be positive.
- Group membership, extrema and conditional counts must match a separate hand-calculated or independently implemented oracle. Two wrong groups can have compensating errors that preserve global totals. Counts and sums alone cannot prove correct grouping.

## 8. Deterministic ordering, state size, and implementation choices

`for (k in n)` scans keys in unspecified order; an apparently alphabetic or repeatable result in one environment is not a contract. Use `LC_ALL=C sort` on a report without a header, with a declared key order. Full-line sorting is deterministic but can differ from category-only ordering: `g10:` precedes `g1:` in C locale because `0` precedes `:`. For true category ordering use `sort -t ':' -k1,1`. One row per key eliminates tie ambiguity. If sorting by descending count, use `sort -t ':' -k2,2nr -k1,1` for a numeric primary and textual tie-break. Handle headers separately, and do not rely on implicit iteration order for tied values. GNU AWK provides `asort`, `asorti` and `PROCINFO["sorted_in"]` as extensions for in-process sorting; ordinary POSIX AWK code cannot rely on them. Consult your installed manual and version. GNU extensions are not required by this lesson.

A simple scalar sum can be computed with essentially constant accumulator state apart from the current record and interpreter buffers. A grouped sum retains keys and accumulators until the end. If N records have K distinct keys, state is proportional to K for a fixed set of measures, plus total key lengths, interpreter overhead and record buffers. With typical efficient hash lookup, processing has expected work roughly proportional to N (plus parsing/length costs); external sorting adds work for the K output rows, often on the order of K log K comparisons. These are conceptual estimates, not latency or memory guarantees. Worst-case key distributions, long fields, interpreter behavior, disk I/O and sorting may change them.

Illustrative sizing: assume 200 bytes of aggregate state per distinct group (a hypothetical planning allowance, not a measured mawk allocation). At 50,000 groups that is 10,000,000 bytes ≈ 9.54 MiB. At 1,000,000 groups it becomes 200,000,000 bytes ≈ 190.73 MiB before interpreter and sorting overhead. Real entries can occupy more; multiple arrays may duplicate key storage. A request identifier is often nearly unique per request, so grouping by it can consume memory proportional to N. Choose meaningful low-cardinality keys (service, status class, label), bound the input bytes, record size, values, rows and distinct groups, reject rather than silently truncate. Cap before inserting a new key, including membership tests that must not allocate new keys. A memory estimate is not a hard quota; a row cap cannot prevent a huge single record from being read first.

Alternatives: sort by a validated key then aggregate adjacent equal keys with constant-size per-group accumulator state; the sort may require temporary disk and sorted-input validation. `sort | uniq -c` is simpler for frequency of complete lines but cannot produce sums or extrema directly. A database or analytical engine is appropriate for very large or structured workloads, joins, complex SQL grouping, reliable decimal arithmetic or persisted reports. For repeated scans of enormous data use planned streaming/chunking or external grouping; do not attempt a large stress test here. File 38 will revisit sorting resources. The present private experiment uses tiny known input only.

## 9. Practical admission and setup

Run the following 12 blocks in order in the same Bash session, as an ordinary authorized account, starting from a private parent directory you own. Do not use sudo or real transaction, log or dataset exports. Inspect `df -Pk .`, `df -Pi .` and available memory before running. Allow at least 10 MiB free disk and roughly 50 free inodes for this tiny exercise; keep admitted input at most 1 MiB and each line at most 1 KiB. These are conservative planning limits, not enforced operating-system quotas. The main strict script has its own stricter 1,000-row and 32-group limits. Use only the generated fixtures and small independent variants. Stop on an unexpected error and retain diagnostics locally; do not publish partial reports. A timeout is not a memory/disk sandbox. Record the installed AWK implementation and version (`mawk -W version` or `gawk --version` as applicable) and Bash version, without assuming universal version options. This lab expects Bash, a POSIX-style AWK with ERE interval support and GNU core utilities. No installation is required; if capability checks fail, use an approved compatible environment. All file operands are explicit private paths, all scripts fixed and reviewed. Never run data as AWK code or feed unknown scripts to AWK; do not use system(), command pipes or data-derived filenames.

### Guided block 01 — Create and fingerprint synthetic fixtures

Predict the record counts and distinct group keys of `group.txt` and `transactions.txt`. Input files remain read-only by convention; all scripts and outputs go under work. The fixture contract is ASCII, LF-separated, final LF for nonempty files, no headers except the explicitly labeled CSV counterexample, no embedded delimiters or escaping. `mixed.txt` deliberately violates the field grammar. The script validates field shape and values, not an arbitrary byte stream; admission of real data would also require independent encoding, framing and size checks (Files 01, 22, 25, 34).

```bash
[ "$(id -u)" -ne 0 ] || { printf '%s\n' 'Use an ordinary account' >&2; exit 1; }
for tool in awk sort mktemp mkdir cp mv rm cmp cat sha256sum find wc id df; do
    command -v "$tool" >/dev/null || exit 1
done
export LC_ALL=C
set -o pipefail
umask 077
awk 'BEGIN { if ("123" !~ /^[0-9]{3}$/) exit 1 }' || exit 1
lab=$(mktemp -d ./awk17-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input work evidence || exit 1
printf '%s\n' 'a:10' 'b:5' 'a:20' > input/group.txt || exit 1
printf '%s\n' 'north:ok:100' 'south:hold:200' 'north:hold:300' 'zero:ok:0' 'north:ok:0' 'south:hold:50' > input/transactions.txt || exit 1
cp -- input/transactions.txt input/mixed.txt || exit 1
printf '%s\n' 'north:ok:' 'north:ok:12ms' 'bad-key:ok:2' 'south:other:3' >> input/mixed.txt || exit 1
printf '%s\n' 'api:ok:10' 'web:error:30' 'api:error:20' 'api:ok:5' > input/logs.txt || exit 1
printf '%s\n' '001:cat' '002:dog' '003:cat' '004:unknown' '005:cat' > input/labels.txt || exit 1
printf '%s\n' '001' '1' '001' > input/ids.txt || exit 1
printf '%s\n' 'id,region,cents' '001,"north, west",20' > input/quoted.csv || exit 1
printf '%s\n' 'east' 'north' 'south' 'zero' > input/catalog.txt || exit 1
: > input/empty.txt || exit 1
find input -type f -exec sha256sum -- {} + > evidence/input.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
[ "$(wc -l < evidence/input.sha256)" -eq 9 ] || exit 1
printf '%s\n' 'workspace ready' '9 input fixtures verified'
```

Expected stdout:

```text
workspace ready
9 input fixtures verified
```

Record the file hashes, locale, script bytes, program versions and parameters. Hash identity does not prove authenticity or semantic validity. The manifest covers all nine input files, not outputs or temporary scripts. `pipefail` affects every subsequent pipeline in this session; explicit checks still matter.

### Guided block 02 — Original roadmap demonstration

The supplied three small records fit the demonstration's simple assumptions: nonempty category, bounded integers and colon framing. The original validator checks field count and digits but does not enforce category grammar, nonempty input or cardinality. Use it only for this fixture; the strict script in G10 addresses these gaps. Notice that records for a are not adjacent.

```bash
LC_ALL=C awk -F ':' 'NF!=2 || $2 !~ /^[0-9]+$/ {bad=1;next} {n[$1]++;s[$1]+=$2} END{if(bad)exit 2;for(k in n)printf "%s:%d:%d:%.1f\n",k,n[k],s[k],s[k]/n[k]}' input/group.txt | LC_ALL=C sort || exit 1
```

Expected stdout:

```text
a:2:30:15.0
b:1:5:5.0
```

The `END` loop emits each observed key once. The count is strictly positive for every created group in this program. `sort` imposes deterministic line order. Change one value in a copy during independent practice and recompute both group and global totals before running.

### Guided block 03 — Membership, zero and deletion

Predict which array elements exist after each statement. The membership operator is not the same as a numerical comparison. Reading a missing index creates an element, so do not use this technique on uncontrolled keys. This isolated BEGIN exercise uses no external input.

```bash
awk 'BEGIN {
    v["zero"]=0
    print "zero present", ("zero" in v), v["zero"]+0
    print "absent before lookup", ("absent" in v)
    x=v["absent"]+0
    print "lookup value",x
    print "absent after lookup", ("absent" in v)
    delete v["absent"]
    print "after delete", ("absent" in v)
}' || exit 1
```

Expected stdout:

```text
zero present 1 0
absent before lookup 0
lookup value 0
absent after lookup 1
after delete 0
```

The stored zero value and automatically initialized missing value both evaluate to zero numerically. Membership reveals which state existed before access. A separate group count avoids confusing an observed zero with an empty group.

### Guided block 04 — Count global frequencies and preserve identifiers

For `ids.txt`, keep `001` distinct from `1`. For `labels.txt`, count each row by its second field; the literal category `unknown` is an explicitly observed category here, not an inferred missing label. These are known valid fixtures, not generic validators. Compare label totals with five physical LF-terminated records.

```bash
awk '{n["id:" $1]++} END {for(k in n) print k ":" n[k]}' input/ids.txt | sort || exit 1
awk -F ':' '{n[$2]++} END {for(k in n) print k ":" n[k]}' input/labels.txt | sort || exit 1
printf 'label records=%s\n' "$(wc -l < input/labels.txt)"
```

Expected stdout:

```text
id:001:2
id:1:1
cat:3
dog:1
unknown:1
label records=5
```

`cat` appears three times, dog once and unknown once. The sum is five. A 60% cat share is 3/5, not 3/3. For ML data, inspect label imbalance, missing-label policy, duplicates and dataset split leakage separately; these five rows are not a model-quality evaluation. Raw frequencies can be compared against an independently extracted and sorted column; adjacent `uniq` alone would miss separated duplicates.

### Guided block 05 — Sum, min, max, mean and correct initialization

Use the known transaction fixture, grouping by region. No validation is implied beyond the fixture contract. The first observation sets both extrema before incrementing the authoritative membership array.

```bash
awk -F ':' '{
    k=$1; v=$3+0
    if (!(k in n)) {lo[k]=v; hi[k]=v}
    n[k]++; s[k]+=v
    if(v<lo[k]) lo[k]=v
    if(v>hi[k]) hi[k]=v
} END {
    for(k in n) printf "%s:%d:%d:%d:%d:%.2f\n",k,n[k],s[k],lo[k],hi[k],s[k]/n[k]
}' input/transactions.txt | sort || exit 1
```

Expected stdout:

```text
north:3:400:0:300:133.33
south:2:250:50:200:125.00
zero:1:0:0:0:0.00
```

Read columns as region, count, sum_cents, min_cents, max_cents, mean_cents. The south minimum is 50, not zero. North has an observed zero, and zero is a real category with one observation. Sum of counts 3+2+1=6; sum of sums 400+250+0=650. Average for the whole population is 650/6≈108.33, not the average of displayed means. A zero-initialized min would give the wrong south result.

### Guided block 06 — Conditional counts and denominator policy

Maintain full group count and conditional count and sum. Explicitly choose `NA` when no ok records exist. Use a conditional expression only when its denominator is positive. Do not filter out hold records before counting the population.

```bash
awk -F ':' '{
    k=$1; n[k]++
    if($2=="ok") {okn[k]++; oks[k]+=$3+0}
} END {
    for(k in n) {
        c=okn[k]+0; t=oks[k]+0
        avg=(c>0 ? sprintf("%.2f",t/c) : "NA")
        printf "%s:%d:%d:%d:%s:%.2f%%\n",k,n[k],c,t,avg,100*c/n[k]
    }
}' input/transactions.txt | sort || exit 1
```

Expected stdout:

```text
north:3:2:100:50.00:66.67%
south:2:0:0:NA:0.00%
zero:1:1:0:0.00:100.00%
```

Columns: region, total_count, ok_count, ok_sum_cents, ok_mean_cents, percent_ok_records. South has observations, none ok; zero has one ok record worth zero. Both conditional sums are zero, but their conditional counts and means differ. Overall ok rate is 3/6 = 50%, not the unweighted average of displayed percentages.

### Guided block 07 — Catalog groups and empty input

The catalog is a separate list of expected category names. Use `FILENAME==ARGV[1]` to identify the first file in this controlled two-file invocation; unlike `NR==FNR`, this does not accidentally classify the first record of the second file as a first-file record when the first file is empty. The fixture catalog is nonempty and unique. An observed group not in the catalog would require a separate policy (reject or include in an unexpected-category audit); this example uses known matching keys.

```bash
awk -F ':' 'FILENAME==ARGV[1] {catalog[$1]=1;next}
    {k=$1; n[k]++; s[k]+=$3+0}
    END {for(k in catalog) {
        if(k in n) printf "%s:%d:%d:%.2f\n",k,n[k],s[k],s[k]/n[k]
        else printf "%s:0:0:NA\n",k
    }}' input/catalog.txt input/transactions.txt | sort || exit 1
awk '{n[$1]++} END {g=0;for(k in n)g++;print "observed groups",g}' input/empty.txt || exit 1
```

Expected stdout:

```text
east:0:0:NA
north:3:400:133.33
south:2:250:125.00
zero:1:0:0.00
observed groups 0
```

For a natural grouping of an empty file the result has no groups. For a catalog report, east is expected but unobserved. The strict report later rejects a completely empty input as a policy choice rather than pretending that a successful scan proves the input export is complete.

### Guided block 08 — Composite keys and collisions

First demonstrate the failure of naive concatenation and a delimiter admitted in components, then construct a length-prefixed key for two different pairs. Finally, use the fixed ASCII grammar of the log fixture and simulated multidimensional indices. `split(k,parts,SUBSEP)` works here because the components exclude that byte; it is not a generic tuple decoder.

```bash
awk 'BEGIN {
    x["ab" "c"]++; x["a" "bc"]++
    print "no separator collision",x["abc"]
    y["a|b" "|" "c"]++; y["a" "|" "b|c"]++
    print "separator collision",y["a|b|c"]
    a="ab"; b="c"; p=length(a) ":" a length(b) ":" b
    a="a"; b="bc"; q=length(a) ":" a length(b) ":" b
    print "length prefix distinct",(p!=q)
    SUBSEP="|"; z["a|b","c"]++; z["a","b|c"]++
    print "SUBSEP collision",z["a|b","c"]
}' || exit 1
awk -F ':' '{n[$1,$2]++;s[$1,$2]+=$3+0}
    END {for(k in n){split(k,p,SUBSEP); printf "%s:%s:%d:%d\n",p[1],p[2],n[k],s[k]}}' input/logs.txt | sort || exit 1
```

Expected stdout:

```text
no separator collision 2
separator collision 2
length prefix distinct 1
SUBSEP collision 2
api:error:1:20
api:ok:2:15
web:error:1:30
```

The composite report groups by service and status, not by service alone. The api error and ok group counts sum to 3. If the desired error rate is for api, use 1/3, not 1/4. For all services, 2/4=50%. The 65 ms sum across four records is sum of durations, not elapsed wall time. File 33 covers log parsing in depth. The collision demonstration intentionally changes SUBSEP in its own AWK process only; the second process starts with its own default.

### Guided block 09 — Stable report ordering and precision boundaries

Array traversal order is not asserted; sort both the key and count reports. Demonstrate that ordering by frequency is different from ordering by category, and show a bounded integer amount versus a display-rounded average. The independent total is 650, count 6; rounding mean to two decimals gives 108.33 and multiplying that presentation by six gives 649.98, not 650.

```bash
awk -F ':' '{n[$1]++} END{for(k in n)printf "%s:%d\n",k,n[k]}' input/transactions.txt | sort -t ':' -k2,2nr -k1,1 || exit 1
awk 'BEGIN {
    printf "maximum bounded sum=%d\n",1000*99999
    printf "population mean=%.2f\n",650/6
    rounded=sprintf("%.2f",650/6)+0
    printf "rounded mean times count=%.2f\n",rounded*6
}' || exit 1
```

Expected stdout:

```text
north:3
south:2
zero:1
maximum bounded sum=99999000
population mean=108.33
rounded mean times count=649.98
```

The primary key is numeric count descending; the second key specifies category order for ties. Retain the exact numerator and denominator in the report and use the formatted mean for display only. This example does not establish the exact precision or integer formatting range of all AWK implementations.

### Guided block 10 — Implement the strict bounded aggregation program

Define the complete contract. Each nonempty input line must have exactly three colon-separated fields. Region must consist of 1–12 lowercase ASCII letters or digits, beginning with a letter; state is exactly ok or hold; cents is 1–5 digits (leading zeroes accepted as numeric spelling). No header, missing amount, negative, decimal, whitespace, arbitrary escapes, CRLF or control bytes are admitted. Byte-level framing and file size are separate admission checks as described above. Every row is a transaction observation; duplicates are not removed. The maximum number of records is 1,000 and maximum distinct groups 32. For malformed records within the limits, count rejection and continue without accumulating; on the first capacity breach abort early and report failure, not a complete scan. Valid nonempty input, with no rejected rows, yields status 0. Invalid rows yield 7; empty input yields 8; capacity breach yields 9. These application-specific statuses are not universal AWK statuses. Interpreter, file and pipeline errors may return other nonzero statuses.

The output schema is `region:count:sum_cents:min_cents:max_cents:mean_cents:ok_count:ok_sum_cents:ok_mean_cents`, no header. The audit is a separate one-line file of counters. `seen` counts processed records (including the record that exceeded a cap); `valid` counts accumulated rows, `rejected` counts invalid rows, `limited` is 1 on capacity breach (that row was not accumulated), and `groups` counts allocated groups. In an aborted scan, `seen` is a prefix count, never the full file count; on a normal scan seen = valid + rejected. With a capacity breach seen = valid + rejected + 1 at the abort point. Only publish on all-success checks. The private script uses a fixed audit destination; close it explicitly. A failed audit write or missing audit prevents acceptance. Never accept a report only because the audit exists. Do not execute the following script on unknown files or use arbitrary input-controlled audit paths.

```bash
cat > work/aggregate.awk <<'AWK' || exit 1
BEGIN { FS=":"; cap=32; rowcap=1000 }
{
    seen++
    if(seen>rowcap) { limited=1; exit 9 }
    if(NF!=3 || $1 !~ /^[a-z][a-z0-9]{0,11}$/ ||
       ($2!="ok" && $2!="hold") || $3 !~ /^[0-9]{1,5}$/) {
        rejected++; next
    }
    k=$1; v=$3+0
    if(!(k in n)) {
        if(groups>=cap) {limited=1; exit 9}
        groups++; lo[k]=v; hi[k]=v; okn[k]=0; oks[k]=0
    }
    n[k]++; s[k]+=v; valid++
    if(v<lo[k]) lo[k]=v
    if(v>hi[k]) hi[k]=v
    if($2=="ok") {okn[k]++; oks[k]+=v}
}
END {
    printf "seen=%d valid=%d rejected=%d limited=%d groups=%d\n",seen,valid,rejected,limited,groups > "work/audit.txt"
    close("work/audit.txt")
    if(limited) exit 9
    if(seen==0) exit 8
    if(rejected) exit 7
    for(k in n) {
        om=(okn[k]>0 ? sprintf("%.2f",oks[k]/okn[k]) : "NA")
        printf "%s:%d:%d:%d:%d:%.2f:%d:%d:%s\n",k,n[k],s[k],lo[k],hi[k],s[k]/n[k],okn[k],oks[k],om
    }
}
AWK
awk -f work/aggregate.awk input/transactions.txt | sort -t ':' -k1,1 > work/candidate.txt || exit 1
cat work/candidate.txt work/audit.txt || exit 1
```

Expected stdout:

```text
north:3:400:0:300:133.33:2:100:50.00
south:2:250:50:200:125.00:0:0:NA
zero:1:0:0:0:0.00:1:0:0.00
seen=6 valid=6 rejected=0 limited=0 groups=3
```

Reason through every line of the program. `seen` increases before admission; a malformed row uses next, so it does not allocate any group. The cap test uses membership, which does not create a key. `n` is authoritative and all arrays share the same key set because the two conditional accumulators are initialized explicitly. A row-count cap protects the sum bound; the group cap limits retained state. The script itself does not catch every possible file I/O failure or prove byte framing. Fatal interpreter failures can prevent END; the outer shell checks status and a fresh audit. No report rows are emitted for the declared invalid, empty or capacity-breach cases.

### Guided block 11 — Negative tests and structured-data counterexample

Predict nonzero statuses and empty report outputs. Remove only the known audit path between invocations so a stale audit cannot be mistaken for a current one. The generated capacity fixture is 33 tiny records, not a stress test. For CSV, compare the two physical lines against expected CSV field semantics: the second logical row has three fields and a comma inside the quoted region field. AWK with a comma separator sees four fields in that row. This proves delimiter splitting is not general CSV parsing.

```bash
for name in mixed empty; do
    rm -f -- work/audit.txt || exit 1
    rc=0
    awk -f work/aggregate.awk "input/$name.txt" | sort -t ':' -k1,1 > work/rejected.txt || rc=$?
    [ ! -s work/rejected.txt ] || exit 1
    case "$name:$rc" in mixed:7|empty:8) ;; *) exit 1;; esac
    printf '%s status=%d\n' "$name" "$rc"
    cat work/audit.txt || exit 1
done
awk 'BEGIN{for(i=1;i<=33;i++)printf "g%d:ok:1\n",i}' > work/capacity.txt || exit 1
rm -f -- work/audit.txt || exit 1
rc=0
awk -f work/aggregate.awk work/capacity.txt | sort -t ':' -k1,1 > work/rejected.txt || rc=$?
[ "$rc" -eq 9 ] && [ ! -s work/rejected.txt ] || exit 1
printf 'capacity status=%d\n' "$rc"
cat work/audit.txt || exit 1
awk -F ',' 'NR==2{print "naive CSV fields=" NF}' input/quoted.csv || exit 1
```

Expected stdout:

```text
mixed status=7
seen=10 valid=6 rejected=4 limited=0 groups=3
empty status=8
seen=0 valid=0 rejected=0 limited=0 groups=0
capacity status=9
seen=33 valid=32 rejected=0 limited=1 groups=32
naive CSV fields=4
```

The four invalid records in mixed have missing amount, non-digit suffix, invalid region syntax and unrecognized state. No invalid key is added. Capacity aborts before the 33rd group is allocated; the audit describes a prefix, not necessarily an entire input. The empty result with a nonzero status cannot be interpreted as a valid zero-activity report. A production format-specific parser must handle quoted separators, escapes, embedded newlines and type rules explicitly. Avoid merging distinct keys through a normalization heuristic.

### Guided block 12 — Reconcile and publish only validated output

This exercise operates only on disposable paths under the private workspace, with no concurrent writers or symlinks. It does not implement a general transactional or crash-durable publishing protocol. G10's candidate exists but its audit was overwritten by G11, so create a fresh candidate and fresh audit. Write an independent oracle from the original six input lines by manual calculations (shown here for the guided task, not a solution to independent tasks). Compare exact output, audit, aggregate counts and sums, group number, and original hashes before accepting. Stage in the destination directory; preserve a previous accepted report on invalid retry and failed producer. `pipefail` prevents a successful sort from masking AWK or producer failure. A staging output may be partial even when it looks convincing. No `sed -i` or destructive source edits are used.

```bash
cat > work/oracle.txt <<'TEXT' || exit 1
north:3:400:0:300:133.33:2:100:50.00
south:2:250:50:200:125.00:0:0:NA
zero:1:0:0:0:0.00:1:0:0.00
TEXT
printf '%s\n' 'seen=6 valid=6 rejected=0 limited=0 groups=3' > work/oracle.audit || exit 1
(
    stage=$(mktemp work/.report.XXXXXX) || exit 1
    trap 'rm -f -- "$stage"' EXIT
    rm -f -- work/audit.txt || exit 1
    awk -f work/aggregate.awk input/transactions.txt | sort -t ':' -k1,1 > "$stage" || exit 1
    cmp -s -- "$stage" work/oracle.txt || exit 1
    cmp -s -- work/audit.txt work/oracle.audit || exit 1
    awk -F ':' '{n+=$2;s+=$3;ok+=$7;oks+=$8} END{if(NR!=3 || n!=6 || s!=650 || ok!=3 || oks!=100)exit 1}' "$stage" || exit 1
    sha256sum -c --status evidence/input.sha256 || exit 1
    mv -T -- "$stage" work/accepted.txt || exit 1
) || exit 1
cp -- work/audit.txt evidence/accepted.audit || exit 1
sha256sum work/accepted.txt evidence/accepted.audit > evidence/accepted.sha256 || exit 1
printf '%s\n' 'validated: 3 groups, 6 records, 650 cents, 3 ok records, 100 ok cents'
(
    stage=$(mktemp work/.retry.XXXXXX) || exit 1
    trap 'rm -f -- "$stage"' EXIT
    rm -f -- work/audit.txt || exit 1
    rc=0
    awk -f work/aggregate.awk input/mixed.txt | sort -t ':' -k1,1 > "$stage" || rc=$?
    [ "$rc" -eq 7 ] || exit 1
    printf 'invalid retry rejected: status=%d\n' "$rc"
    # No rename on failure.
) || exit 1
(
    stage=$(mktemp work/.retry.XXXXXX) || exit 1
    trap 'rm -f -- "$stage"' EXIT
    rm -f -- work/audit.txt || exit 1
    rc=0
    (printf '%s\n' 'north:ok:100'; exit 11) | awk -f work/aggregate.awk | sort -t ':' -k1,1 > "$stage" || rc=$?
    [ "$rc" -eq 11 ] && [ -s "$stage" ] || exit 1
    printf 'partial producer rejected: status=%d\n' "$rc"
    # AWK saw a valid prefix and may have emitted a plausible report.
) || exit 1
cmp -s -- work/accepted.txt work/oracle.txt || exit 1
sha256sum -c --status evidence/accepted.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf '%s\n' 'previous accepted report and 9 inputs unchanged'
```

Expected stdout:

```text
validated: 3 groups, 6 records, 650 cents, 3 ok records, 100 ok cents
invalid retry rejected: status=7
partial producer rejected: status=11
previous accepted report and 9 inputs unchanged
```

The accepted report is validated before same-directory rename. This uses GNU mv -T in a trusted private directory, not a general solution for shared directories, hostile path replacement, simultaneous writers, durability after power loss, file metadata or multi-file atomic publication. The audit file is overwritten by later diagnostic runs; it is not an atomic companion of the accepted report. The exercise retains the successful audit separately before retries and verifies its hash alongside the accepted report. This is not atomic multi-artifact publication; design that contract in File 37. A failed producer can leave syntactically valid rows, and AWK cannot know that more input was intended. The complete pipeline status plus independent reconciliation is necessary. Under Bash pipefail, pipeline status is the rightmost nonzero command status or zero when all succeed; capture it immediately. The injected upstream status 11 survives here because AWK and sort succeed. The accepted hash verifies bytes, not why the report is trustworthy.

## 10. Independent verification and mathematical reasoning

Hand-calculate the six-row fixture without using the aggregation script. Use the following table as the guided oracle; make a new table yourself for any changed fixture.

| Region | Values (cents) | Count | Sum | Minimum | Maximum | Ok count | Ok sum |
|---|---|---:|---:|---:|---:|---:|---:|
| north | 100, 300, 0 | 3 | 400 | 0 | 300 | 2 | 100 |
| south | 200, 50 | 2 | 250 | 50 | 200 | 0 | 0 |
| zero | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| Total | All six | 6 | 650 | 0 (global) | 300 (global) | 3 | 100 |

Check counts with LF count only after verifying the final-LF contract, and group identities using independent field extraction/sort/count from earlier lessons (not the same AWK program with renamed variables). Use manual sums, extrema and conditional membership for small corpora. Check every expected group, not only totals. Input length is 78 bytes: north rows 13+15+11=39 bytes, south 15+14=29 bytes, zero 10 bytes; 39+29+10=78; verify by enumerating ASCII characters and the terminating LF. A byte count is about physical representation, not the amount column. Measure locally with `wc -c`; record the actual value rather than treating an estimate as a measurement. The accepted output contains three LF-terminated lines totaling 97 bytes (37+33+27). Verify lengths independently with `wc -c` and character counting. A record reduction of (6−3)/6=50% is not a byte reduction guarantee: aggregate rows contain more columns, and here the byte volume increases by (97−78)/78 × 100 ≈ 24.36%.

Example of data-quality failure: if north's 300-cent hold row is wrongly assigned to south, the global sum remains 650 and count remains six. The report is still incorrect. Verify per-key membership and measures. If a source repeats events, every row is counted; resolve the business deduplication policy upstream. Reconcile valid/rejected/limited audit partitions, ensure `seen` represents the whole admitted source for successful runs, and distinguish a known empty report from a failed scan. Compare output hashes across two runs using identical input bytes, script, parameters, versions and locale. Any change should be investigated rather than normalized away. For a changed input, predict the change in specific groups before rerunning.

The strict script uses bounded, simple grammar. It cannot certify that a region exists in a business registry, that a row is genuinely a transaction, that duplicates are legitimate, or that an export is complete. Validate schema, provenance and semantics separately. For genuinely optional measures, add measured_count and missing_count with explicit denominator policy; do not apply the strict cents report unchanged. For external files, establish input type, encoding, record framing, size and safe paths before executing. If cardinality cap is reached, choose a revised grouping design or authorized scalable processing system rather than merely raising the limit.

## 11. Troubleshooting and diagnostic decision guide

| Symptom | Likely cause | Action and verification |
|---|---|---|
| Wrong group count | Key conversion, concatenation collision, or reading absent entries | Inspect exact key representations on synthetic rows; use membership and validated components; compare independent distinct keys. |
| Groups printed in different order | Unspecified array traversal | Apply explicit C-locale sort with a tie-break; compare sorted report bytes. |
| Minimum unexpectedly zero | Default numeric initialization | Initialize from first admitted value; test positive-only group and a zero-valued group. |
| Missing group displayed as zero | Lookup created empty element or catalog policy unspecified | Use membership and explicit empty-group representation; test absent east. |
| Average too low | Divide by all records when only some have measurements or qualify | Keep denominator counters; validate count=0 and conditional mean. |
| Global mean inconsistent | Mean of means used despite unequal counts | Combine sums and counts; do not aggregate rounded means. |
| Wrong label counts | Adjacent runs confused with global count; coercion changed IDs | Compare sorted independent frequency table; preserve original labels. |
| Unexpected sum of zero | Missing/malformed value coerced | Check exact anchored numeric grammar before arithmetic; reject invalid row, not silently convert. |
| Excess memory | Too many groups, long records, oversized data | Stop, inspect source size and cardinality under approved limits, bound before allocation; use appropriate external grouping. |
| Status 0 but incomplete output | Source delivered a valid prefix; downstream sort succeeded | Enable pipefail, verify upstream completeness and fresh evidence; do not publish. |
| Numeric formatting differences | Different locale, precision or AWK implementation | Fix C locale and exact format; record version and cross-test boundaries. |
| CSV group names split incorrectly | Delimiter splitting ignored quoting | Use proper CSV parser and serializer, validate field semantics before grouping. |

When debugging, keep raw data private and use minimal synthetic reproductions. Diagnose input shape before debugging arithmetic; diagnose array membership before examining output order. Check statuses before reading candidate outputs. Do not bypass a validator just to obtain a report. A small report with correct-looking numbers does not make an invalid transformation acceptable.

## 12. Compatibility, production considerations, and scope

| Capability | Baseline / caveat |
|---|---|
| `array[key]`, `in`, element `delete`, `for (k in array)` | Standard AWK concepts; traversal order unspecified. |
| `array[a,b]`, `(a,b) in array`, SUBSEP | Standard simulated composite index; collisions possible if delimiter admitted. |
| `asort`, `asorti`, `PROCINFO["sorted_in"]`, arrays of arrays | GNU AWK-specific conveniences, not prerequisites; check local implementation and version. |
| ERE interval quantifiers | Standard ERE; older AWK implementations may lack usable support; G01 checks locally. |
| Floating point, integer printf | Implementation and precision mode dependent; only bounded integer domain assumed for examples. |
| `set -o pipefail` | Bash lab harness, not assumed available in every shell; explicit pipeline supervision required. |
| GNU `mv -T`, `sha256sum`, `mktemp` | Linux lab environment; availability and options vary elsewhere. |
| `LC_ALL=C` | Fixed locale for this ASCII contract; multilingual normalization and collation need separate policy. |

A short AWK program is ideal for bounded trusted flat text, quick diagnostic summaries, and small ETL steps with a documented schema. It is not automatically a production data platform. A durable report service requires access control, input admission, audit provenance, retry semantics, capacity management, consistent time windows and complete data contracts. Streaming input does not mean constant memory for a grouping task; the retained state and downstream sort may dominate. Sorting preaggregated group rows can reduce disk work relative to sorting all records, but only if group state fits memory. Never claim a speedup without measuring an appropriate workload. The next subcategory teaches safe bulk execution; later lessons cover complex structured parsers, compressed streams, log processing, validation, resource budgets, atomic publication and reproducibility. Do not replace these future lessons with prematurely complex scripts.

## 13. Engineering applications

| Discipline | Bounded use case | Critical verification |
|---|---|---|
| Software / backend engineering | Count response classes and sum request durations by endpoint | Time window, record unit, missing requests, per-service denominator. |
| Data engineering | Count and sum validated export rows by category | Schema, explicit currency units, source completeness, per-group reconciliation. |
| DevOps / SRE | Aggregate observed successes and errors by service | No-data is not zero error rate; distinguish partial telemetry; do not aggregate overlapping durations as wall clock. |
| ML engineering | Profile label frequencies in a synthetic training manifest | Unknown vs missing labels, split membership, repeated rows and class balance. |
| AI / LLM engineering | Summarize synthetic inference metadata (e.g., token count by model and status) | Unit consistency, input vs output tokens, retries, failed requests and bounded cardinality. |
| AI infrastructure | Estimate group-state sizing from number of keys | Measured footprint in approved environment, hard resource controls, bounded input; no fabricated benchmark. |

These are foundational Linux data-processing tasks. Model training, inference billing, multi-agent orchestration, distributed aggregation and real financial reporting are beyond the lesson. Never use customer prompts, secrets, personal records, real transaction values or protected logs in this lab. Do not send fixtures to a remote service. Use a local approved shell only.

## 14. Independent practice — new fixtures, no copy-paste solution

Create new private files under `work/`, leaving input hashes unchanged. Do not use AI to generate the solutions during the assessment. For each task write a schema and expected result first, execute a reviewed command, capture stdout/stderr/status, compare with an independent calculation, and explain the result. Do not merely change a number in the guided script and declare success.

| Task | Requirements and evidence |
|---|---|
| I01 — Modify roadmap fixture | Create a copy of the a/b corpus, change a value, add a category with value zero and a malformed row in a separate variant. Calculate per-group counts, sums, means and global totals; show invalid-input rejection. |
| I02 — Membership and identity | Use at least three textual IDs, two with numeric-looking spellings and a repeated observation. Demonstrate a nonallocating membership test and distinguish zero from absence. |
| I03 — Extrema | Use two positive-only groups and a group containing zero. Predict min/max before running; explain why numeric-zero initialization fails. |
| I04 — Conditional aggregation | Create all-ok, no-ok and mixed groups including qualifying zero amounts. Reconcile full counts, qualifying counts/sums and undefined conditional means. |
| I05 — Catalog and optional measures | Design a fixed catalog with an absent group. In a separate variant allow missing measurements; report row count, measured count and missing count, with correct conditional mean. State explicit missing-value policy. |
| I06 — Composite grouping | Construct two pairs colliding under naive concatenation and two containing an admitted separator; design an injective key or restrict component grammar. Verify both unique groups remain. |
| I07 — Order and ties | Generate equal-frequency groups with different keys. Produce deterministic count-descending/key-ascending output and compare two input permutations. Explain why sorting is necessary. |
| I08 — Log or label profiling | Use 12 synthetic observations with at least three groups, valid zeros and a missing/invalid variant. Decide the grain, calculate independent group totals and shares and distinguish unknown from missing. |
| I09 — Capacity and precision | Calculate a worst-case integer bound and a hypothetical state estimate from declared limits. Generate only a tiny 33-group test and a small row-cap variant with a deliberately reduced test cap; verify no report on failure. No large resource stress. |
| I10 — Reliable report acceptance | Create a separate valid report and demonstrate preservation after an invalid input or failed producer. Capture status, fresh audit, independent per-key oracle, counts and input/output hashes. Explain remaining concurrent-publication limitations. |

Deliver an evidence bundle in your own private workspace: input contracts, synthetic fixtures, script, actual outputs, stderr and statuses (including expected failures), independent oracle and reconciliation, versions, locale, SHA-256 manifests, storage/memory estimates labeled hypothetical, troubleshooting notes and a short explanation of one design trade-off. Do not include confidential data or screenshots of unrelated files. Keep test artifacts separate from learning notes. If evidence is missing or a result disagrees, mark the task incomplete and investigate.

## 15. Technical reasoning questions and mastery gate

Answer without running commands first. Then verify any testable claim with small synthetic examples and explain why the result occurs. The questions are assessment prompts, not supplied solutions.

1. How does the output grain change between a record-level filter and a grouped report?
2. Trace n and s for four interleaved group observations; why is sorted input not needed for an array-based group?
3. What is the distinction between `k in n` and `n[k]==0`? Which can create a missing entry?
4. Why should an ID such as `001` remain textual in a grouping key?
5. Why is initializing the minimum to zero unsafe? What about maximum on a negative-only domain?
6. Why must invalid numeric text be rejected before `+=`?
7. When is a record count different from the count of measured values?
8. How do you distinguish an absent group, an observed zero and a group with no qualifying records?
9. What denominator is required for a conditional mean and for a rate? What does no denominator mean?
10. Why is the mean of group means generally not the population mean?
11. Construct a collision when grouping on two fields by concatenation and when using a separator contained in a component.
12. What is SUBSEP? Why is changing it mid-program unsafe for existing keys?
13. Why is `for (k in array)` not an output ordering guarantee? How do you handle ties deterministically?
14. Estimate the maximum sum and state size under a declared cardinality and row bound. What additional memory components are omitted?
15. Why is a formatted mean insufficient to reconstruct an exact monetary sum?
16. Explain why a successful AWK END and successful sort can coexist with an incomplete producer.
17. Describe an input with wrong per-group values but correct global sums and counts. How would you independently detect it?
18. What additional validation is needed before using the program on actual logs, CSV or a business export?

Suggested file-level readiness gate (not an institutional score): complete all ten independent tasks with reconciled evidence; answer at least 15 of 18 reasoning questions correctly, including mandatory questions 3, 6, 8, 9, 11, 14, 16 and 17; pass an unseen small fixture containing interleaved groups, zero, unequal counts and malformed input. Independently write a bounded grouping script from the schema without AI assistance, predict exact results, identify the root cause of one injected wrong report, and defend key and denominator choices. Mandatory safety/correctness gates: no unauthorized input, no silent invalid coercion, no unbounded group growth, no false zero for absence, no accepted partial output, exact count/sum reconciliation and source preservation. A high score cannot compensate for failing a mandatory gate. If a gate fails, revisit the relevant section, build a new small counterexample and repeat with a different unseen fixture. The module mastery assessment and project rubrics remain separate scheduled files.

## 16. Consolidation, cleanup, and next topic

Retain the original lesson, your script and evidence bundle. Record actual time spent, errors, unresolved portability questions and the distinction between implementation-specific behavior and the portable AWK language. Keep one short reusable note for each of membership, extrema, conditional means, composite keys, array order, resource bounds and publication checks. Before cleanup verify `pwd`, ownership and the exact private lab path. Do not run wildcard or recursive removal on an unknown directory. Leave the workspace in place if it holds required evidence; remove only explicitly identified disposable artifacts after saving evidence and confirming authorization. The supplied guided blocks automatically remove only their private stage files; they do not delete inputs.

The three AWK lessons now provide the transition from record splitting (File 15), to filtering/computation (File 16), to stateful grouping (File 17). The next scheduled lesson is [File 18 — Xargs batching, null delimiters and safe filename handling](../SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md) (planned). Advance only after the file-level mastery checks are satisfied. Do not assume grouping commands are safe to apply to many files without explicit filename and execution boundaries.
