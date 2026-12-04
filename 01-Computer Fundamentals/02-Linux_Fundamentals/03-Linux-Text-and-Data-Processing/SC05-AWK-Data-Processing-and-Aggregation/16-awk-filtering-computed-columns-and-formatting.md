# 16 — AWK: Filtering, Computed Columns, and Formatting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC05-AWK-Data-Processing-and-Aggregation/`  
**Level:** foundational to applied Linux data processing  
**Suggested study time:** 5–7 hours (including practical work and independent verification; a planning estimate, not a mandatory speed target).

## 1. Purpose, prerequisites, and learning outcomes

In File 15 you learned how AWK reads records, splits fields, evaluates patterns and performs actions. Here you will use that machinery to make decisions about records, compute derived values, and produce a clearly defined output schema. The engineering objective is not just to obtain a plausible report: it is to demonstrate that the selected records and computed values satisfy a declared contract, including the behavior when the input is invalid.

| Prerequisite | Required ability |
|---|---|
| [File 15 — AWK records and fields](15-awk-records-fields-and-pattern-action-model.md) | Trace NR, NF, FS, OFS, RS, ORS, BEGIN, END, and next; distinguish `$0` from `$1`. |
| [File 06 — Regular expressions](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Construct anchored ERE patterns, reason about quantifiers and escape layers. |
| [File 08 — Field extraction](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md) | Distinguish empty fields, missing fields and quoted delimiters. |
| [File 02 — Counts](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Reconcile LF counts and byte volumes; know why final LF matters. |
| Earlier Linux command-line and filesystem modules | Quote arguments, use stdout/stderr and redirection, check statuses, create private workspaces and compare files. |

Entry diagnostic: for `001:2:125:ok`, identify `$1` through `$4`; predict `NF`; explain why `001` is an identifier rather than a number. For `a::20`, distinguish the empty second field from an absent fourth field. Explain why an unquoted `$3` in the shell might not reach AWK unchanged. If any answer is uncertain, revise the corresponding prerequisite before running the lab.

By the end you should be able to write and trace Boolean conditions, distinguish numeric and string comparisons, validate values before coercion, compute a per-record result, choose a safe numeric bound, use variables and if/else, pass a validated threshold with `-v`, define both human-readable and machine-readable formats, account for rejected and filtered records, and stage and independently validate outputs. Grouped sums and associative arrays belong to File 17. Do not require Python knowledge for the learner activities; independent hand calculations and core Linux tools suffice.

## 2. From a business question to a record contract

Consider an invented order-export file. Each line has four colon-separated fields: `id:quantity:unit_cents:state`. The request is to report the ID and extended price (quantity multiplied by unit price) for `ok` records worth at least 150 cents. A real invoice would require tax, discount, rounding, currency and legal rules beyond this exercise. Our dataset has exactly one synthetic currency, no taxes, no header, and no quoted or escaped fields.

| Field | Representation and permitted domain | Reason |
|---|---|---|
| ID | Exactly three ASCII digits, preserve all characters | `001` and `1` have different representations; numeric conversion loses spelling. Duplicate IDs are not prohibited by this exercise; each row is independent. |
| Quantity | One to three ASCII digits, value 1–999 | Reject zero, negatives, units, fractions and overlong tokens before multiplication. Leading zeroes are allowed in quantities. |
| Unit cents | One to five ASCII digits, value 0–99,999 | Zero is a legitimate free item; blank is not zero. Leading zeroes allowed. |
| State | Exactly `ok` or `hold` | Enumerated strings, case-sensitive. |
| Record framing | ASCII, LF-separated, final LF required, exactly four fields | No embedded delimiters, CR, BOM, NUL, quotes or whitespace within fields. Blank lines invalid. |

The supplied fixtures satisfy the framing admission requirements except where explicitly identified as negative tests. The AWK validator checks field structure and permitted field spellings; it is not a general byte-level framing validator. For external data, first establish encoding, LF boundaries, maximum record size and allowed bytes independently (Files 01, 22, 25, 34); do not silently normalize inputs to make invalid records pass.

There are three mutually exclusive outcomes for each admitted record:

1. **Rejected:** shape or value invalid. Must never be treated as a zero-priced item or simply reported as below threshold.
2. **Filtered:** shape and values valid, but the state is `hold` or extended price below the requested threshold.
3. **Selected:** shape and values valid and the business condition holds. Compute and emit the requested fields.

A strict publishing policy rejects the entire candidate report if any record is rejected. A diagnostic-only audit may count valid rows even if the report is incomplete; it is not authorization to publish them. This difference matters in ETL, monitoring and ML data preparation.

```text
admitted record -> split by FS -> shape and lexical validation
                                 | invalid -> rejected counter -> next
                                 v valid
                        convert bounded numeric values
                                 |
                          compute extended cents
                                 |
                  state and threshold predicate
                       | false             | true
                       v                   v
                  filtered counter     selected counter -> format row
                                 \        /
                               end-of-input audit
                                       |
                           validate status + oracle + counts
                                       |
                           publish only accepted candidate
```

## 3. Conditions, patterns, and Boolean expressions

AWK evaluates a normal pattern for every input record; if true, its associated action executes. A bare expression can be a pattern, e.g. `$2 == "ok" { print $1 }`. Inside an action, `if (condition) { ... } else { ... }` makes a branch. Both mechanisms use AWK expression semantics, not shell test syntax. The shell must preserve the AWK program as a single argument, normally with single quotes.

| Operator | Meaning | Example |
|---|---|---|
| `==`, `!=` | Equality, inequality | `$4 == "ok"` |
| `<`, `<=`, `>`, `>=` | Ordering | `qty >= 1` |
| `~`, `!~` | ERE match, nonmatch | `$1 ~ /^[0-9]{3}$/` |
| `&&` | Both conditions must be true | `NF == 4 && $4 == "ok"` |
| `\|\|` | At least one condition true | `$4 == "ok" \|\| $4 == "hold"` |
| `!` | Logical negation | `!(qty > 0)` |
| `=` | Assignment, not comparison | `qty = $2 + 0` |
| `condition ? a : b` | Choose one expression value | `qty > 0 ? "positive" : "other"` |

Use parentheses around mixed conjunctions and disjunctions, even when precedence would produce the desired result. `&&` binds more strongly than `||`; `!` is unary. For example, `valid && (state == "ok" || state == "hold")` requires validity for either state, whereas `valid && state == "ok" || state == "hold"` can admit invalid `hold` rows. `&&` and `||` short-circuit: the right operand need not be evaluated when the left determines the result. This makes `denominator > 0 && numerator / denominator > 2` a meaningful guard, provided the values already have valid numeric types. Do not hide important side effects in expressions whose execution may be skipped.

| A | B | A AND B | A OR B | NOT A |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

The result of comparison and logical operators is numeric 0 or 1. A numeric zero is false; a nonzero numeric value is true. A pure string is false when empty and true otherwise. Input fields that are numeric strings may be evaluated numerically, so do not use `if ($2)` as a test for field presence: a valid `0` can be false. Check `NF` for structural presence and `($2 "") == ""` for emptiness. Use explicit numeric comparisons for domain validity. Do not use `$4 = "ok"` inside a conditional as a substitute for equality: that writes to the field and evaluates the assigned value, potentially selecting unwanted rows and changing `$0`.

Multiple matching rules run in source order, so two separate print rules may emit one record twice. `next` after a rejection prevents later rules from computing or emitting an invalid row. An if/else chain makes choices mutually exclusive; separate independent if statements need not be exclusive. `BEGIN` establishes constants before the input loop; `END` can emit simple audit counters after normal input processing. A fatal error can prevent END and a deliberate `exit` can stop before EOF; the report must not be accepted only because a summary exists.

## 4. Numeric and string comparisons, conversion, and identity

AWK values can carry numeric and string representations. In comparisons, operand attributes matter. Two numeric operands, including suitable input numeric strings, are compared numerically. With a pure string operand and a numeric operand, the numeric value can be converted to text and the comparison performed lexically. Quoted numeric constants are strings, not numeric literals. Numeric-looking fields can have both representations. Avoid relying on an implicit type decision when the domain matters.

Under the C locale:

- Comparing numeric values 2 and 10 gives 2 < 10.
- Comparing strings `"2"` and `"10"` gives `"2" > "10"`, because `2` follows `1` at the first different character.
- Comparing an input numeric string `002` with numeric 2 may give equality. Comparing its forced string representation `($1 "")` with `"002"` preserves identifier spelling; with `"2"` it differs.
- `($2 + 0)` explicitly requests numeric conversion. It does **not** validate the source text. A malformed token such as `12ms` can convert to 12, `bad` to 0 and a blank to 0. Conversion success is not a parse-validation signal.

A useful type policy is to keep identifiers in string context (`%s` for output, concatenate `""` for explicit textual comparison) and perform arithmetic only on values whose lexical grammar and permitted range have already been established. Assigning a new variable `qty = $2 + 0` leaves the original field untouched. Reassigning `$2` changes the current field and may rebuild `$0` with OFS. Avoid accidental schema rewrites. Do not use numeric conversion to test identifiers, invoice references, account-like strings, version labels, or textual missing-value markers.

Consider `NF == 4 && $3 ~ /^[0-9]{1,5}$/`. Under `LC_ALL=C`, `[0-9]` matches the ASCII digit range, `{1,5}` specifies one through five repetitions, and `^` and `$` require the entire field to conform. The empty field, `-1`, `1.0`, `1e3`, `+7`, `12ms`, a space and an overlong six-digit number fail. This deliberately narrower contract is not a universal definition of numeric syntax. For other use cases, design a separate grammar and bounds; a scientific measurement may require exponent notation, a sign or a decimal point. Do not apply this integer grammar to arbitrary financial or scientific datasets.

`$3 ~ /[0-9]/` only requires one matching digit somewhere; it accepts `12ms`. A whole-record pattern `/ok/` may find a substring in the wrong field. For a finite enumerated state, `$4 == "ok"` is simpler and stricter than `$4 ~ /ok/`. Use a regex when there is a pattern language requirement; use literal comparisons for exact labels. AWK regex uses ERE syntax, not sed's default BRE or PCRE; test on the installed interpreter. Regex literals preserve the AWK parsing layer, while a dynamic regex in a string has extra string-escape interpretation. Avoid generating programs from untrusted text.

## 5. Arithmetic, variables, and derived columns

A derived column is a value computed from existing fields, not present verbatim in the original record. For example, `total = qty * unit` computes extended cents. AWK variables do not need a declaration; assignment creates or updates a value. Uninitialized variables behave as zero in numeric contexts and empty strings in textual contexts. This convenience can conceal typos: `totl = ...` followed by `print total` may output an empty or zero value rather than a compiler error. Initialize audit counters and use consistently named variables. A per-record variable persists between records; assign it on every relevant path or explicitly reset it. Do not reuse a previous record's value after a skipped assignment.

| Operator or function | Purpose | Example with small valid values |
|---|---|---|
| `+`, `-` | Addition, subtraction | `7+3` = 10; `7-3` = 4 |
| `*`, `/` | Multiplication, division | `7*3` = 21; `7/2` = 3.5 |
| `%` | Remainder | `7%3` = 1 (positive inputs) |
| `^` | Exponentiation | `2^3` = 8; not XOR |
| `int(x)` | Truncation toward zero | `int(-3.7)` = -3 |
| `+=`, `-=`, `*=`, `/=` | Update an existing value | `count += 1` |
| `++`, `--` | Increment or decrement | `count++` |
| Juxtaposition | String concatenation | `id ":" state` |

Multiplication and division take precedence over addition and subtraction. Parentheses express intended order: `2*(3+4)` is 14, not 10. Avoid clever assignments inside expressions. If denominator can be zero, validate or explicitly branch before division; never use an invented numeric fallback that changes the meaning. `int` is not a general currency rounding rule. Remainder and integer division in the example apply to validated nonnegative integer cents, not arbitrary negative financial balances.

Worked order trace:

```text
001:2:125:ok
id = "001" (retain exact spelling)
qty = 2, unit = 125 (validated then converted)
total = 2 * 125 = 250 cents
state == "ok" -> true
250 >= 150 -> true
report row: 001:250
```

For `002:3:40:ok`, total = 120 cents, valid but filtered. For `003:1:500:hold`, total = 500 cents, valid but filtered by state. For `005:2:12ms:ok`, lexical validation fails before multiplication. For `007:1:0:ok`, total = 0, valid, not selected at threshold 150. At threshold 0 it is selected. The business predicate and the validity predicate are separate.

The maximum product in our declared domain is 999 × 99,999 = 99,899,001 cents, well within signed 32-bit positive integer range (2,147,483,647) and the range of exact integer representation on ordinary IEEE binary64 implementations. The lexical length limits bound conversion before arithmetic; do not just convert an arbitrarily long digit string and compare it afterward. If adding tax, accumulating totals, multiplying by exchange rates or accepting larger values, recalculate intermediate bounds and choose a suitable arithmetic system. File 17 revisits total bounds for aggregation.

## 6. Floating-point representation and rounding

Typical AWK implementations use binary floating-point for arithmetic; some offer alternative precision modes. A binary64 value has 53 bits of significand precision including the implicit leading bit for normal values. Every integer with absolute value at most 2^53 can be represented exactly in binary64; beyond this boundary not every integer is representable. This does not guarantee every integer formatting conversion works at that magnitude on every AWK build. Formatting limits and intermediate operations must also be considered. POSIX specifies floating-point semantics rather than arbitrary precision decimal arithmetic. Test the installed implementation instead of relying on an assumed numeric type.

Decimal fractions such as 0.1 usually have no finite binary expansion. The nearest representation introduces a small rounding difference. Adding 0.1 and 0.2 may yield a binary approximation displayed as `0.30000000000000004` with sufficient output digits, while a short format displays `0.30`. That display is not proof of exact stored decimal arithmetic. Equality between computed approximate measurements may be unsuitable; a tolerance needs a documented unit and scale. A general test is `abs(a-b) <= abs_tol + rel_tol*max(abs(a),abs(b))`, with defined nonnegative tolerances, finite inputs and a domain-specific choice of thresholds. This is not a replacement for exact integer ID or money equality. AWK has no portable built-in `abs` or `max`; define explicit logic if needed, and do not adopt this formula without domain validation.

For this lesson use nonnegative integer cents. Display 250 cents as `2.50` using `int(total/100)` for whole units and `total % 100` for the remaining cents with `%02d`. The bounded integer values make the intended quotient and remainder safe on the tested runtime. Never interpret a formatted string such as `2.50` as proof of a reversible transformation to an arbitrary currency amount. Unit labels and currency metadata are part of a real data schema. Do not use this exercise as a financial calculation engine.

Division guard example: a synthetic service reports total elapsed milliseconds and request count. `elapsed / count` is meaningful only if both fields are valid and count > 0. A count of zero means the average is undefined, not zero milliseconds. Emit a documented textual `NA` or reject the record, depending on the consumer contract. Decide the policy before writing the calculation. If a real measurement includes missing values, negative sentinels or non-finite numbers, validate against the actual metric specification.

## 7. Print, printf, and output schema

`print x, y` inserts OFS between arguments and ORS after them. `print x y` concatenates expressions without OFS. `print $0` emits the whole current record plus ORS. OFS does not by itself change FS, and assigning OFS alone does not rebuild the current `$0` (see File 15). `printf` uses an explicit format string and inserts neither OFS nor ORS automatically; include delimiters and `\n` explicitly when generating LF records. `sprintf` returns a formatted string without printing it. Keep the format literal and pass data as arguments, not as a format string.

| Format | Interpretation | Example |
|---|---|---|
| `%s` | String representation | `001` stays `001` if source string is retained |
| `%d` | Decimal integer conversion | `250` |
| `%02d` | Minimum width 2, zero padded | `5` becomes `05`; `123` remains `123` |
| `%8d` | Minimum field width 8, right aligned | spaces before `250` |
| `%-8s` | Minimum width 8, left aligned | spaces after `ok` |
| `%.2f` | Floating-point decimal formatting with two fractional digits | `2.50` |
| `%.3s` | String precision limit; truncation | `abcdef` becomes `abc` in C locale |
| `%g` | Compact floating-point presentation | may use exponent notation |
| `%%` | Literal percent sign | `50%` |

Field width is a **minimum**, not a maximum or validation boundary. Precision on a string can discard data and is unsuitable for unique identifiers unless explicitly required. Text alignment depends on locale and implementation; terminal display width is not necessarily byte count or character count. For the machine-readable report, prefer fixed delimiters, explicit formats, and an explicit encoding policy, without decorative padding. For human-readable output, align headers and values, specify units, and explain whether precision is display-only. Do not mix an audit summary with a machine-readable stream unless the schema explicitly defines it.

AWK normally uses OFMT for numeric output conversions in `print` and CONVFMT for general number-to-string conversion; exact integer conversions have special handling. Default formats are commonly `%.6g`. Explicit `printf` avoids relying on default floating formatting. Locale may affect decimal parsing, formatting, character classes, and string ordering. This lab sets C locale for ASCII machine data, dot decimal separator and reproducible lexical comparisons. That is not a universal solution for localized input: use a parser that understands the intended locale and schema. GNU AWK options and arbitrary precision capabilities depend on version/build and are not required by this lesson.

Formatting is not escaping: `%s` does not quote a field containing commas, tabs, quotes or newlines. A colon output contract is safe here only because output fields cannot contain colons. For CSV, TSV with escaping, JSON, or YAML, use a format-aware parser/serializer (Files 26–31). A successful `printf` call says nothing about the correctness of a downstream file format. Avoid `printf $1` even for simple data: `%` in the input would be interpreted as format instructions, potentially causing errors or unintended output. Use a fixed literal format such as `printf "%s\n", $1`.

## 8. Parameterization and conditional program organization

Syntax: `awk -F ':' -v min=150 'program' input/file.txt` assigns `min` before BEGIN and ordinary processing. A shell variable can be passed as `-v min="$threshold"` without splicing it into the program. Quoting preserves it as one argument. AWK's assignment values can undergo escape interpretation, so `-v` is not a general byte-preserving transport for arbitrary user strings. Accept a validated ASCII integer threshold for this exercise. If the value is untrusted, check the raw lexical contract before passing it; the script also validates the value it receives. A filename operand looking like an assignment can be interpreted as such; use explicit trusted paths, e.g. `input/orders.txt`, not arbitrary unsanitized operands. `--` handling varies; do not assume it defeats AWK assignment-operand parsing.

A small program can be inline. For more than one predicate or output branch, place the program in a reviewed `.awk` file and run `awk -f script.awk input/file.txt`. Give constants explicit names, keep validation rules ahead of computation, and document exit policies. Do not use `system()`, command-pipe output, dynamic script assembly or input-controlled filenames in this lesson. Do not execute AWK scripts found in untrusted repositories or supplied by an unknown source. Reading data is not the same as executing code, but an unsafe AWK program can run external commands and write files with the caller's privileges.

A record-specific result can be written as a named variable and then emitted, e.g. `total=qty*unit; printf "%s:%d\n", id,total`. Adding a column via `$(NF+1)=total` changes the record and may normalize separators. This is appropriate only if the consumer wants the full reconstructed record with a documented schema. Prefer explicit projection for clarity. Keep invalid-row counters separate from eligible-row counters. In a strict report, the output may already contain valid rows before a later invalid row triggers a nonzero status in END. Therefore redirect to a private staging file and validate before publication rather than redirecting into an existing accepted report.

## 9. Practical admission and setup

Perform the guided blocks in order in the same Bash session, as an ordinary authorized user, in a disposable directory you own. Do not use sudo, production exports, secrets or shared writable directories. Start from a private parent directory with at least 10 MiB free disk space and enough free inodes for approximately 40 files; inspect `df -Pk .`, `df -Pi .`, and available memory before proceeding. These are conservative admission budgets for tiny fixtures, not enforced quotas. Keep the lab within 1 MiB input and 1 KiB per record; no stress benchmarks. If resource checks or permissions fail, stop. If a block fails unexpectedly, do not continue using partial artifacts; record the actual status and diagnostic and restart in a fresh workspace after correction. The commands assume Bash, a POSIX-style AWK supporting ERE interval quantifiers, and GNU core utilities. Use C locale. If your AWK fails the capability check, use a compatible authorized environment; do not install software from an unreviewed source. `timeout` is not a memory or storage sandbox; the bounded fixtures are the primary practical control.

### Guided block 01 — Create the fixture workspace

Before execution, predict the number of clean records and the expected malformed records in the mixed input. Read `man awk` (or your installed implementation manual) and record `command -v awk` plus the version from the appropriate local version option (`mawk -W version` or `gawk --version`). Do not assume `awk --version` works everywhere. Save actual version evidence in your learning notes. These checks are separate from the deterministic stdout oracle.

```bash
[ "$(id -u)" -ne 0 ] || { printf '%s\n' 'Use an ordinary account' >&2; exit 1; }
for tool in awk mktemp mkdir cp mv rm cat cmp sha256sum find wc id df; do
    command -v "$tool" >/dev/null || exit 1
done
export LC_ALL=C
set -o pipefail
umask 077
awk 'BEGIN { if ("123" !~ /^[0-9]{3}$/) exit 1 }' || exit 1
lab=$(mktemp -d ./awk16-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input evidence work || exit 1
printf '%s\n' 'a:x:10' 'b:y:20' 'c:z:bad' 'd:q:' > input/fields.txt || exit 1
printf '%s\n' '001:2:125:ok' '002:3:40:ok' '003:1:500:hold' '007:1:0:ok' > input/clean.txt || exit 1
cp -- input/clean.txt input/mixed.txt || exit 1
printf '%s\n' '004:0:10:ok' '005:2:12ms:ok' '006::25:ok' '008:1:20:unknown' '009:1:20' >> input/mixed.txt || exit 1
printf '%s\n' '002' '10' 'bad' '12ms' '0' > input/types.txt || exit 1
printf '%s\n' 'alpha:120:4' 'beta:100:0' 'gamma:25:2' > input/timing.txt || exit 1
printf '%s\n' 'id,name,cents' '001,"Doe, Jane",125' > input/quoted.csv || exit 1
printf '%s\r\n' '001:2:125:ok' > input/crlf.txt || exit 1
: > input/empty.txt || exit 1
find input -type f -exec sha256sum -- {} + > evidence/input.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
[ "$(wc -l < evidence/input.sha256)" -eq 8 ] || exit 1
printf '%s\n' 'workspace ready' '8 input fixtures verified'
```

Expected stdout:

```text
workspace ready
8 input fixtures verified
```

Here the manifest covers the eight immutable input files only. Scripts and outputs are separate. An input hash helps establish byte identity, not whether the data is valid, authentic, or authorized. For a reproducible exercise record tool versions, C locale, script bytes, parameters and expected output, and actual exit statuses. Do not include real confidential rows in evidence.

### Guided block 02 — Roadmap demonstration: validate then filter

Predict which rows satisfy the exact condition, and why c and d must not be treated as zero-valued observations. This is a selective inspection demonstration; invalid records are silently skipped here, not fully accounted for until G10–G12.

```bash
LC_ALL=C awk -F ':' 'NF==3 && $3 ~ /^[0-9]+$/ && $3+0>=15 {printf "%s:%d\n",$1,2*$3}' input/fields.txt || exit 1
```

Expected stdout:

```text
b:40
```

Trace: a has 10 (<15); b has 20 (>=15), doubles to 40; c fails the regex; d has an empty last field and fails the regex. The original roadmap demonstration is preserved exactly as the AWK invocation. Its digit grammar has no length bound, which is safe only on this admitted tiny fixture. Before using it on external data, add an explicit bound, e.g. one to five digits for this synthetic domain. Change only a separate disposable copy when experimenting. Note that the success status does not prove every input record was valid.

### Guided block 03 — Compare numeric strings, textual values and coercion

Predict the five values per row: original spelling, explicit numeric conversion, equality of numeric conversion to 2, equality of the original field to numeric 2, and equality of forced string to `"002"`. Then predict the two constant comparisons. These are deliberately diagnostic conversions on synthetic text, not a validation approach.

```bash
awk '{printf "%s:%d:%d:%d:%d\n", $1, $1+0, ($1+0==2), ($1==2), (($1 "")=="002")}' input/types.txt || exit 1
awk 'BEGIN {print (2<10), ("2"<"10")}' || exit 1
```

Expected stdout:

```text
002:2:1:1:1
10:10:0:0:0
bad:0:0:0:0
12ms:12:0:0:0
0:0:0:0:0
1 0
```

The field `002` retains spelling in `%s`; numeric conversion changes its presentation. `bad` and `0` both produce numeric zero even though only one is a valid integer token. Distinguish the type of each operand; `"10"` and `"2"` compare as strings, not numbers. A converted value is not evidence of valid syntax.

### Guided block 04 — Logical grouping, field-local regex and guard clauses

All four clean rows have four fields. Choose valid states and then apply a condition. Trace why the first predicate emits only two records and why the second recognizes a nonnumeric suffix. The parentheses are essential to making the intended condition clear.

```bash
awk -F ':' 'NF==4 && ($4=="ok" || $4=="hold") && $3 ~ /^[0-9]{1,5}$/ && $3+0>=100 {print $1}' input/clean.txt || exit 1
awk -F ':' 'NF==4 && $3 !~ /^[0-9]{1,5}$/ {print $1}' input/mixed.txt || exit 1
```

Expected stdout:

```text
001
003
005
```

First command selects unit price at least 100, not extended price. Row 003 qualifies under its explicitly included `hold` state. Second command examines only field 3; `005` has `12ms`. It does not detect invalid quantity, state or field count. Always state precisely what a predicate validates. This is why multiple checks are needed rather than a single broad pattern.

### Guided block 05 — Computed columns without losing original identity

Only clean admitted records enter this exercise. Trace quantities and products by hand. The first report projects two fields and the second explicitly appends a fifth field to the original four, reconstructing the record with colon separators. Compare the schemas.

```bash
awk -F ':' 'BEGIN{OFS=":"} {qty=$2+0; unit=$3+0; total=qty*unit; print $1,total}' input/clean.txt || exit 1
awk -F ':' 'BEGIN{OFS=":"} {$(NF+1)=($2+0)*($3+0); print $0}' input/clean.txt || exit 1
```

Expected stdout:

```text
001:250
002:120
003:500
007:0
001:2:125:ok:250
002:3:40:ok:120
003:1:500:hold:500
007:1:0:ok:0
```

Appending to fields changes NF and the reconstructed record; projection does not. Do not use these deliberately minimal calculations on unadmitted input. Explicit `qty` and `unit` make the computation auditable. No aggregation across records occurs here.

### Guided block 06 — Conditionals and denominator guards

The three synthetic timing rows contain service name, nonnegative total milliseconds and nonnegative count. Their values are admitted, bounded small integers. Zero count is valid but the per-request average is undefined. Use if/else rather than division by zero or misleading fallback values.

```bash
awk -F ':' '{if ($3+0==0) printf "%s:NA\n",$1; else printf "%s:%.2f\n",$1,($2+0)/($3+0)}' input/timing.txt || exit 1
awk 'BEGIN {print (2*(3+4)), (7%3), int(-3.7), 2^3}' || exit 1
```

Expected stdout:

```text
alpha:30.00
beta:NA
gamma:12.50
14 1 -3 8
```

The first result has units ms/request. Gamma's 25/2 is 12.5; two fractional places are presentation. A missing denominator must not be accepted as numeric zero via coercion; the full validator later illustrates lexical checking. This calculation is a per-record ratio, not a grouped mean across services.

### Guided block 07 — Controlled floating-point precision demonstration

These are small synthetic calculations; the large integer literals below are a representation demonstration only, never accepted order values. Predict whether a display with two fractional places reveals the difference between 0.1+0.2 and 0.3. The expected output is for the ordinary binary64 mawk build; an alternate precision implementation may differ and must be investigated rather than forced to agree.

```bash
awk 'BEGIN {printf "%.17g\n", 0.1+0.2; printf "%.2f\n", 0.1+0.2; print ((0.1+0.2)==0.3); a=9007199254740992; print (a+1==a); print (999*99999)}' || exit 1
```

Expected stdout (tested binary64 runtime):

```text
0.30000000000000004
0.30
0
1
99899001
```

The final product is 99,899,001, inside our bounded domain. The observed equality of a and a+1 at 2^53 is loss of unit resolution in the chosen representation, not a general theorem about every AWK implementation. Do not claim that rounding display values restores exact arithmetic. Use integer cents for the following report; arithmetic and formatting policies are distinct.

### Guided block 08 — Print, printf, separators and exact cent display

Predict the delimiter after each print, and why printf must include a newline explicitly. All order values below are already admitted. Format the ID as a string and split the product into whole units and remaining cents. The final row illustrates a literal percent and a fixed minimum width.

```bash
awk 'BEGIN {OFS="|"; ORS=";"; print "a","b"; print "c" "d"; printf "%s:%d\n","e",2}' || exit 1
awk -F ':' '{total=($2+0)*($3+0); printf "%s:%d.%02d\n",$1,int(total/100),total%100}' input/clean.txt || exit 1
awk 'BEGIN {printf "[%6s][%-5s][%03d][%.3s][%d%%]\n","id","ok",7,"abcdef",50}' || exit 1
```

Expected stdout:

```text
a|b;cd;e:2
001:2.50
002:1.20
003:5.00
007:0.00
[    id][ok   ][007][abc][50%]
```

`ORS` was a semicolon; two print statements and a printf formed one physical line. In the final format `%03d` pads the value 7 with zeroes, while `%.3s` removes trailing characters from `abcdef`. Never use truncation to make identifiers fit a display. The second command produces a textual price, not a floating-point currency calculation. Consumers must know the unit.

### Guided block 09 — Parameterized filtering and static programs

Demonstrate a known safe threshold and then alter only the value. The file is clean and the script uses no code generation. For a real parameter supplied externally, validate before calling AWK; here the controlled constants are independently checked by the script.

```bash
for threshold in 150 0; do
    awk -F ':' -v min="$threshold" '
        BEGIN {if ((min "") !~ /^[0-9]{1,8}$/) exit 8}
        {total=($2+0)*($3+0); if ($4=="ok" && total>=min+0) printf "%s:%d\n",$1,total}
    ' input/clean.txt || exit 1
    printf 'threshold=%s complete\n' "$threshold"
done
```

Expected stdout:

```text
001:250
threshold=150 complete
001:250
002:120
007:0
threshold=0 complete
```

The `hold` row remains excluded even at zero threshold. The validation of `min` permits 0–99,999,999 (one to eight digits); threshold values above the maximum possible total simply select no rows. For exact argument framing of untrusted strings, check the raw value in the shell before `-v` assignment. No parameters are interpolated into the AWK program. A strict parser may reject leading zeros if the domain demands canonical spelling; this one permits them.

### Guided block 10 — Complete field and numeric validation before arithmetic

Build a reviewed AWK script. The rejection path uses `next`, so malformed records cannot reach the computation. Audit metadata is written to a trusted private file path supplied by the controlled caller, not the data. It is separate from report stdout. Initialize counters, enforce the threshold grammar and report policy. `exit 7` is an exercise-specific invalid-record status and `exit 8` an invalid threshold or empty-input status; AWK's own error statuses are not standardized to those meanings. An END block may execute after an early `exit`, so carry explicit parameter validity state and avoid overwriting it with a success summary.

```bash
cat > work/report.awk <<'AWK'
BEGIN {
    FS=":"; OFS=":"; ORS="\n"
    selected=filtered=rejected=0
    if ((min "") !~ /^[0-9]{1,8}$/) { param_bad=1; exit 8 }
}
NF!=4 || $1 !~ /^[0-9]{3}$/ || $2 !~ /^[0-9]{1,3}$/ ||
$3 !~ /^[0-9]{1,5}$/ || ($4!="ok" && $4!="hold") {
    rejected++; next
}
{
    qty=$2+0; unit=$3+0
    if (qty<1) { rejected++; next }
    total=qty*unit
    if ($4!="ok" || total<min+0) { filtered++; next }
    selected++
    printf "%s:%d\n",$1,total
}
END {
    if (param_bad) exit 8
    printf "records=%d selected=%d filtered=%d rejected=%d\n", NR,selected,filtered,rejected > audit
    if (NR==0) exit 8
    if (rejected>0) exit 7
}
AWK
rc=0
awk -v min=150 -v audit=evidence/mixed.audit -f work/report.awk input/mixed.txt > work/mixed.preview || rc=$?
[ "$rc" -eq 7 ] || exit 1
cat work/mixed.preview evidence/mixed.audit || exit 1
printf 'status=%s (candidate rejected)\n' "$rc"
```

Expected stdout:

```text
001:250
records=9 selected=1 filtered=3 rejected=5
status=7 (candidate rejected)
```

The clean four rows include one selected and three filtered. Five extra rows are invalid: zero quantity, suffix on price, blank quantity, unsupported state, and missing field. Thus 9 = 1+3+5. The candidate contains a correct-looking row, but it must not be published under the strict contract. A shape test does not itself check source completeness, final LF, uniqueness of IDs or domain relationships beyond this explicitly stated contract. Only run the script with the known safe audit path. A file-write failure, fatal interpreter error or missing audit evidence is also a failed report, irrespective of any partial output. The single-record counter grows with processed records, so for a real large workload choose appropriate numeric limits for counters as well.

### Guided block 11 — Negative cases: malformed shape, CRLF, empty input, quoted CSV

Run separate strict validations for controlled CRLF and empty input. The ASCII LF contract requires no carriage returns. Ordinary AWK can read a final record lacking LF, so this validator alone cannot enforce final LF. A CR on the last field makes `ok\r` differ from `ok` in this environment. Quoted CSV uses its own grammar; the naive AWK output intentionally demonstrates the wrong field split. Do not treat that output as a parsed record.

```bash
for sample in crlf empty; do
    rc=0
    awk -v min=150 -v audit=evidence/"$sample".audit -f work/report.awk input/"$sample".txt > work/"$sample".preview || rc=$?
    case "$sample:$rc" in crlf:7|empty:8) ;; *) exit 1;; esac
    [ ! -s work/"$sample".preview ] || exit 1
    printf '%s status=%s\n' "$sample" "$rc"
    cat evidence/"$sample".audit || exit 1
done
awk -F ',' 'NR==2 {printf "NF=%d field2=<%s> field3=<%s>\n",NF,$2,$3}' input/quoted.csv || exit 1
```

Expected stdout:

```text
crlf status=7
records=1 selected=0 filtered=0 rejected=1
empty status=8
records=0 selected=0 filtered=0 rejected=0
NF=4 field2=<"Doe> field3=< Jane">
```

The CSV record is logically three fields: `001`, `Doe, Jane`, `125`. Naive splitting counts four. Even a check that NF equals an expected number is insufficient to validate arbitrary CSV grammar. A format-aware reader must parse quotes and logical records; newer GNU AWK has CSV-specific capabilities, but `awk -F ','` is not that mode. File 26 covers CSV/TSV semantics. Reject unknown encoding, arbitrary binary input, and unexpected delimiters instead of attempting numeric conversion on them. Do not print real malformed rows to logs; report counts and authorized non-sensitive identifiers or record positions.

### Guided block 12 — Verify and publish a strict report; preserve previous output on failure

Before executing, calculate the expected selected row and audit counts independently from the four clean records. The expected artifacts below are manually authored, not generated by the same AWK program. Compare exact bytes, not just row counts; check status and audit. Work only in this private lab, without concurrent writers, and with known regular files. This is a bounded example of same-filesystem replacement; full atomic publication, durability and idempotency are covered later. A failed pipeline can return nonzero after producing valid-looking bytes, so the failure test deliberately injects a nonzero producer status.

```bash
(
    stage=$(mktemp work/report.XXXXXX) || exit 1
    trap 'rm -f -- "$stage"' EXIT
    printf '001:250\n' > evidence/expected.txt || exit 1
    printf 'records=4 selected=1 filtered=3 rejected=0\n' > evidence/expected.audit || exit 1
    awk -v min=150 -v audit=evidence/clean.audit -f work/report.awk input/clean.txt > "$stage" || exit 1
    cmp -s -- "$stage" evidence/expected.txt || exit 1
    cmp -s -- evidence/clean.audit evidence/expected.audit || exit 1
    mv -T -- "$stage" work/accepted.txt || exit 1
) || exit 1
cat work/accepted.txt evidence/clean.audit || exit 1
(
    stage=$(mktemp work/reject.XXXXXX) || exit 1
    trap 'rm -f -- "$stage"' EXIT
    rc=0
    awk -v min=150 -v audit=evidence/retry.audit -f work/report.awk input/mixed.txt > "$stage" || rc=$?
    [ "$rc" -eq 7 ] || exit 1
    cmp -s -- work/accepted.txt evidence/expected.txt || exit 1
    printf 'invalid retry status=%s; previous output preserved\n' "$rc"
    rc=0
    (cat input/clean.txt || exit 1; exit 9) | awk -v min=150 -v audit=evidence/pipe.audit -f work/report.awk > "$stage" || rc=$?
    [ "$rc" -eq 9 ] || exit 1
    cmp -s -- work/accepted.txt evidence/expected.txt || exit 1
    printf 'producer failure status=%s; previous output preserved\n' "$rc"
) || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf 'input integrity verified\n'
```

Expected stdout:

```text
001:250
records=4 selected=1 filtered=3 rejected=0
invalid retry status=7; previous output preserved
producer failure status=9; previous output preserved
input integrity verified
```

`pipefail` in Bash makes the nonzero producer status visible even though AWK successfully consumes the available records. If several commands fail, Bash's pipeline status with pipefail is the rightmost nonzero command status; it is not a complete failure inventory. Capture individual pipeline statuses immediately if needed (File 36). `cmp -s` returns 0 for equal files, nonzero for differences or errors; the example rejects both. The `mv -T` is a GNU extension treating the destination as a path rather than directory; it is used only with known lab paths on the same filesystem. The private directory and trusted names are safety assumptions, not a race-proof general-purpose publisher. Same-filesystem rename provides namespace replacement semantics, not crash durability or an atomic transaction across the report and audit file. The exercise publishes just one verified report, with separate audit evidence; production multi-artifact publication needs a stronger design. Never redirect directly over input or accepted output. If a failure occurs, preserve the accepted report and retain non-sensitive diagnostics for analysis. Do not claim a partial audit is complete after a producer fails. Save the accepted report hash separately with its parameter and script hash so a later run can distinguish a new result from the previous valid result.

## 10. Independent verification and mathematical reasoning

A report can contain plausible-looking values while its selection, arithmetic or schema is wrong. Verify four distinct properties:

| Property | Independent evidence |
|---|---|
| Input identity and admission | Hash manifest, source authorization, expected encoding/record framing, size bounds and record count. |
| Selection completeness | Manually trace every input, compare selected identifiers and multiplicity, and account for rejected and valid filtered rows. |
| Arithmetic correctness | Calculate each selected total independently, using original validated quantity and unit cents. Compare integer cents, not rounded display strings. |
| Output integrity | Verify exact field ordering, delimiter, LF framing, count, byte comparison and pipeline status before publication. |

For the clean corpus, total records = 4, selected = 1, filtered = 3, rejected = 0. Selection fraction among all records = 1/4 = 25%. Among valid records it is also 25%. For the mixed corpus, valid records = 4, rejected = 5, selected = 1, filtered = 3. Rejection fraction among all rows = 5/9 ≈ 55.56%; selection fraction among valid rows = 1/4 = 25%. Denominators differ; state the denominator explicitly. Neither percentage is a production error rate. When denominator is zero, mark the rate undefined rather than inventing 0%. Do not publish mixed candidate as a valid report just because its selected row equals the clean output.

Byte arithmetic: the clean four lines including LF occupy 13 + 12 + 15 + 11 = 51 bytes. The selected `001:250` is 7 ASCII characters + LF = 8 bytes. Output is 8/51 ≈ 15.69% of input bytes; the other data was intentionally discarded or transformed, not losslessly compressed. Use `wc -c` to verify on the actual fixture and `wc -l` only under the known final-LF contract. Independently compare row multiplicity if a source can include duplicate IDs. For arbitrary external inputs, count logical records with a format-aware parser and validate framing before assuming LF count equals records.

Larger hypothetical workload: 100,000 ASCII records averaging 100 bytes each (including LF) → 10,000,000 B = 10 MB ≈ 9.54 MiB. If 20% selected and each output row averages 24 bytes including LF, output 20,000 × 24 = 480,000 B = 0.48 MB ≈ 0.458 MiB. A previous same-size output plus candidate requires at least 960,000 B for their contents alone. Add inputs, audit files, filesystem allocation/metadata, and safety headroom. This is arithmetic from assumptions, not a measured throughput, actual selectivity or storage reservation. Use actual byte counts and filesystem free space when planning a real job. A constant-size set of scalar counters and one-record working state means no intentional full-input buffering in this script; memory still depends on interpreter overhead, regex machinery, I/O buffers and maximum record length. A single huge record can require substantial memory. Do not infer a hard upper RAM limit from record count alone. Associative arrays and sorting can increase resource use, as later lessons explain.

## 11. Debugging and troubleshooting

| Symptom | Investigate | Corrective action |
|---|---|---|
| IDs lose leading zeros | Numeric conversion or `%d` used on ID | Keep original field, force string context for comparisons and use `%s`. |
| `bad` or empty values become zero | Arithmetic before lexical check | Check NF, anchored grammar and range before conversion. |
| `12ms` accepted as 12 | Numeric-prefix coercion or unanchored regex | Use explicit unit grammar or reject unsupported spelling. |
| Unexpected `hold` rows selected | Mixed OR and AND without intended grouping | Parenthesize, build truth table and test invalid hold rows. |
| Every row becomes `ok` | Assignment `=` used instead of equality `==` | Inspect program and output; use explicit comparison. |
| Wrong total for one row | Variable retains previous value, wrong field index or order | Trace one row with NR/NF and named variables; avoid shared-state mistakes. |
| Decimal amount seems exact but equality fails | Binary floating-point approximation | Use domain-appropriate numeric model and tolerance; for this task use bounded integer cents. |
| Output rows run together | printf omitted newline | Add explicit `\n`; verify byte framing. |
| Columns misaligned | Width is minimum, value exceeds width, locale/display width differs | Use machine schema for ingestion; adapt human report without truncating IDs. |
| Unexpected column count in CSV | Delimiter split ignored quoting | Switch to parser that understands the format. |
| Valid-looking result after failure | AWK emitted partial rows or upstream failed | Check status, pipefail and audit completeness; stage and reject. |
| Script works in one environment only | AWK implementation, locale or extension differences | Record actual version, reproduce minimal cases and use portable constructs. |
| Missing audit or output | Fatal error, permissions, disk or invalid path | Inspect safe diagnostic output and filesystem; never assume empty output means success. |

Debugging sequence: reduce to a small synthetic record; predict NF, field values, and condition results; print sanitized intermediate values in a disposable diagnostic copy; trace branches; compare expected and actual stdout and status; restore the strict validator; rerun the full corpus including negatives. Do not add an unconditional `exit 0` in END to suppress a failure. Do not treat a partial file as trusted just because its last line looks complete.

## 12. Compatibility and engineering trade-offs

The lesson uses conventional AWK syntax for conditions, arithmetic, `print`, `printf`, `-F`, `-v` and `-f`, with a local ERE interval-quantifier capability check. The exact numeric display in G07 is implementation-dependent. mawk and GNU AWK have different internal representations and extensions. GNU AWK can provide optional arbitrary-precision arithmetic when built with the required libraries, and versions supporting CSV-aware parsing have a separate CSV mode; neither is necessary here. Do not assume installation, invocation name or feature availability from the distribution name alone. Test on your actual environment and record version and locale. The shell orchestration uses Bash pipefail and GNU `mv -T`, not strictly POSIX shell syntax; BSD, BusyBox, WSL and container environments may require adapted commands and fresh tests. Avoid unsupported regular-expression constructs such as PCRE lookaround, and do not assume a multi-character FS is a literal string (it can be an ERE). C locale is the declared policy for this exercise, not a prescription for multilingual processing.

| Engineering choice | Benefit | Cost or risk |
|---|---|---|
| Single AWK program rather than separate grep/cut stages | Consistent field-local predicates and fewer intermediate streams | More logic to review; a wrong FS affects all operations. |
| Strict whole-candidate rejection | Prevents publishing reports silently missing invalid rows | Requires correction/retry; may be unsuitable for an approved partial-ingestion policy. |
| Bounded integer cents | Exact small-integer arithmetic in ordinary implementations | Cannot model arbitrary currencies, fractional cents or unbounded totals. |
| Explicit printf schema | Predictable formatting and framing | Needs explicit delimiter escaping policy; formatting is not validation. |
| Scalar record-by-record computation | Low intentional retained state | Maximum record size and tool buffers still matter; no claim of constant absolute memory. |
| Separate audit and staging | Stronger evidence and previous output preservation | Extra I/O and disk; multi-file transaction and concurrency not solved. |
| Format-aware parser for complex data | Correct grammar, robust quoting and typed values | Extra dependency and setup; still needs semantic checks. |

The simplest correct approach is preferred. Do not optimize throughput by dropping validation without measuring the effect and explicitly changing the data contract. Use deterministic parameters, stable input snapshots, script versioning, known encoding and explicit output columns. For deployment choose a maintained tool, review scripts, define authorization, disk/memory/time limits, capture diagnostics safely and test failure recovery. No external services, paid compute or network requests are needed for this lesson.

## 13. Industry applications within the current stage

**Software/backend engineering:** filter an invented request export by status and bounded latency; compute milliseconds per request only for valid positive counts. A real distributed trace has structured data, cross-service correlation and sampling semantics; do not treat a flat string filter as a distributed tracing system.

**Data engineering:** project validated columns and compute integer-based features in a small delimiter-controlled ETL step. Reject unknown schemas and quoted CSV; transfer complex or large transformations to a format-aware engine and test data contracts.

**DevOps/SRE/platform:** identify valid synthetic resource observations above a threshold, separate unavailable values from zeros, and generate a readable diagnostic table. Real alerts require calibrated thresholds, windows, aggregation, labels and observability infrastructure; not taught here.

**ML/MLOps:** check small feature-export records for valid numeric range before computing a derived feature, preserve sample IDs as text, and separately audit rejected records to avoid silent sampling bias. Do not fit models, process private training data or impute malformed values in this lab. Train/test split safety and feature pipelines belong to later roadmaps.

**Generative AI/agent engineering and AI infrastructure:** inspect a synthetic token-count export or per-request latency metadata; multiply a bounded count by an explicitly specified integer rate unit, then format a report. Actual vendor pricing, cached tokens, currencies, aggregation windows and governance require verified contracts. This lesson does not estimate real provider cost or execute models or agents. Treat AI-generated AWK as untrusted until reviewed and tested. No real prompts or logs are needed.

## 14. Independent practice — no copy-paste solution

Create new small fixtures under `work/` or a fresh private lab. For each task, write the expected selected rows, counts, and values by hand before executing; record the program, actual output/status and a comparison. Keep the original input hashes unchanged. Do not use a solution generated by an AI agent for the first attempt; defend each predicate and format choice independently.

| Task | Required outcome and negative test |
|---|---|
| I01 — Roadmap variation | Add malformed numeric and empty numeric values to a copy of the three-field fixture; count accepted, valid-but-filtered and rejected rows separately. Demonstrate that a nonnumeric prefix or suffix cannot pass. |
| I02 — Type-aware identity | Construct two numeric-looking IDs with different spelling. Preserve both in output, then explain why numerical equality alone is insufficient. Test a valid zero quantity under a policy that permits it, and contrast this lesson's policy. |
| I03 — Boolean precedence | Design a filter selecting two states only when a validity flag is true. Create all four logical combinations and at least one invalid record for the second state. Show expected versus actual counts. |
| I04 — Derived column | Use a new bounded nonnegative quantity/rate schema; compute one derived integer column. Prove the maximum product lies within your chosen numeric and formatting domain before testing boundary values. |
| I05 — Ratio with undefined case | Create total/count records including zero count, blank count, malformed count, and a fractional result. State the distinction between rejection and a legitimate undefined ratio. |
| I06 — Reporting formats | Generate separate human-readable and machine-readable representations. Include a long label that exceeds minimum width and a leading-zero ID. Verify record framing and field count without relying on visual alignment. |
| I07 — Parameterized threshold | Write a static program and pass a bounded threshold with `-v`. Try equality at the threshold, zero, just above the maximum, malformed text and empty parameter. No program interpolation. |
| I08 — Complete validity partition | Construct a corpus of at least 12 small records spanning valid zero price, missing fields, extra delimiters, invalid state, negative, decimal, overlong numeric, and valid filtered/selected cases. Hand-audit each row. Reconcile total = selected + filtered + rejected. |
| I09 — Parser selection | Create a quoted CSV fixture with embedded comma and one malformed record. Explain why FS cannot certify the format; specify a parser and tests for the later structured-data lessons. Do not present naive split output as parsed CSV. |
| I10 — Failure and independent publication | On a fresh disposable report, validate a successful candidate using independently authored exact expected bytes, then inject an invalid row and a failed producer. Confirm previous report hash and source hashes stay unchanged. Document statuses and cleanup. |

Do not attempt to recreate File 17 grouped aggregations yet. Simple total/partition counters in this lesson are for validation of the filtering workflow, not general aggregation across keys. Use manual reference calculations for new inputs, not another invocation of the identical program. If a case fails, minimize the input, explain the mechanism, correct the script and repeat all related cases.

## 15. Technical reasoning questions and mastery gate

Answer without execution first, then confirm with small tests where appropriate. These are formative questions, not the module-wide final assessment.

1. Why is `NF==4` necessary but insufficient for the order schema?
2. Why can `12ms+0` yield 12? How do you reject it before arithmetic?
3. Explain why comparing numeric 2 and 10 differs from comparing `"2"` and `"10"`.
4. Why is `if ($3)` an unreliable missing-value test for a zero-valued field?
5. Trace `valid && state=="ok" || state=="hold"`. Which unintended input may pass, and why?
6. Explain short-circuit evaluation and how it can protect a division after validation.
7. What happens if a record matches two independent print rules?
8. Why should a rejection action execute `next` before computation?
9. Calculate the maximum product for quantity 999 and unit cents 99,999. What must change if a multiplier of 100 is added?
10. Distinguish a string identifier from a numeric measurement; why is `%s` needed for `001`?
11. What is the difference between a binary floating-point representation and a formatted decimal value?
12. Why does `printf` require an explicit newline? How does `print` use OFS and ORS?
13. Is field width a maximum length? What could string precision do to identity?
14. How does `-v` help separate parameters from program text, and why does it not remove the need for validation?
15. Explain the three validity/selection outcomes for the mixed corpus, including denominator choice for rejection fraction.
16. Why is `awk -F ','` not a general CSV parser?
17. How can a failed producer yield a complete-looking AWK audit? Which evidence prevents publication?
18. Which measurements and assumptions would you need to estimate memory, disk and cost for a larger pipeline? Why are the provided hypothetical values not benchmarks?

Suggested independent readiness gate (file-level, not an institutional scoring rule): complete all ten tasks and provide evidence; answer at least 15 of 18 reasoning questions accurately; have no unresolved mistakes concerning invalid numeric coercion, zero division, identifier preservation, output schema, or pipeline failures. Demonstrate one new, unseen bounded input with an independently computed oracle and explain all record outcomes without AI assistance. A failed safety or correctness gate requires revision and re-test regardless of the question score. Learner mastery cannot be inferred from author-tested examples.

Evidence checklist: input and script hashes; tool versions and locale; contract and parameter; manual record-by-record expected results; exact actual stdout and stderr (synthetic only); status; selected/filtered/rejected counts; expected and actual byte counts; accepted-output hash before and after failure tests; independent comparison; explanations of discrepancies and correction. Store evidence in the private workspace. Do not publish real input data, credentials or user identifiers in a learning portfolio.

## 16. Consolidation, cleanup, and next topic

Summarize the mechanism from record splitting to validated computation and formatted output. Explain how `print` differs from `printf`, how coercion differs from validation, and how exact cents differ from display-rounded floating-point values. You should be able to choose AWK for simple bounded field-oriented calculations, and decline it when the input grammar or precision contract requires a different tool. Retain your synthetic evidence until the mastery check is complete. Exit the lab shell or return to its parent with `cd ..` only after confirming your location. Remove only the exact disposable lab directory you created, after inspecting its contents and checking the recorded path; no wildcard or recursive cleanup command is prescribed. Preserve accepted evidence you need for review. Do not delete unrelated files.

The next scheduled lesson is [17 — AWK grouping, counts, sums, and aggregations](17-awk-grouping-counts-sums-and-aggregations.md) (planned). It builds on validated per-record arithmetic to maintain per-key state, totals, minima, maxima and averages with deterministic output. Before moving on, resolve any uncertainty about numeric bounds, missing values and rejected-versus-filtered records. Later files cover structured-data parsing (26–31), input validation (34), streaming resource considerations (35), pipeline failures (36), safe publication (37), and reproducible manifests (39). Their detailed implementation requirements are not duplicated here.
