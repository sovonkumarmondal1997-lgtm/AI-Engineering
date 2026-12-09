# 04 — Input, Print and Console Formatting

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC01-Interpreter-Syntax-Variables-and-Console-IO/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Learning objectives and prerequisites

A program becomes interactive when it can receive data from outside itself and report results to a consumer. A console calculator receives a quantity, calculates a result and displays a labelled value. A machine learning experiment might receive a synthetic run identifier and display a latency summary. Both follow an input–process–output (IPO) model, but neither can safely assume that incoming text already has the intended type or meaning.

By the end of this lesson, you should be able to:

- Explain the console, terminal, standard input, standard output and standard error at an introductory level.
- Use `input()` with a meaningful prompt and predict the returned value and type.
- Distinguish blank input, whitespace-only input, numeric-looking strings and end-of-file.
- Convert numeric text to an integer or float, predict conversion failures and identify where domain validation belongs.
- Use `print()` with multiple objects, separators, line endings and basic stream selection.
- Use f-strings, simple format specifications and `str.format()` to produce readable output.
- Explain why presentation rounding does not change a stored numeric value.
- Trace, test and debug an interactive script using normal, boundary and negative inputs.
- Apply elementary privacy and safety practices at an input/output boundary.

Recall Module 01 IPO, expressions, data contracts, predicted outputs and state tracing. Revisit [File 01](01-python-files-interpreter-repl-and-indentation.md) for script execution, [File 02](02-comments-naming-keywords-and-reading-syntax-errors.md) for naming and diagnostic reading, and [File 03](03-variables-basic-types-and-none.md) for types, binding and representation.

**Readiness check:** Explain why `7` and `"7"` have different types, predict `"2" + "3"`, and run a script that prints a value. If you cannot, review the preceding lesson before attempting the guided exercise.

### 1.1 Local practice setup

Use a disposable local practice directory and synthetic values only. Python 3.12 is the instructional baseline. Record your actual interpreter version and operating system. In a terminal, not inside the REPL, run:

```text
python --version
python e01.py
```

Use the already verified `python3` or `py` launcher where appropriate. Save each numbered Python example in its own UTF-8 `.py` file; run it separately. When a sample is interactive, type the supplied input and press Enter. Do not type the prompts or the shown output. All example transcripts and results are **expected** outcomes, not evidence that you have run them. In interactive transcripts, typed text normally appears because the terminal echoes it; that echo is not output produced by the Python script. No network, installation, privileged command or real personal data is required.

Study pattern: predict → trace → run → compare → diagnose → change one assumption → rerun.

## 2. The input–process–output boundary

A console is a text-oriented interface. A terminal application normally displays text and forwards keyboard input; a shell running inside it can launch Python. Python communicates through streams, which are sources or destinations of data. In a typical command-line process:

| Stream | Usual role | Typical destination/source |
|---|---|---|
| `stdin` | Data entering the program | Keyboard or redirected file/pipe |
| `stdout` | Ordinary results | Terminal or redirected output |
| `stderr` | Diagnostics | Terminal or separate error stream |

These streams are not necessarily connected to a physical keyboard or screen. An IDE, automated test, pipe or operating system redirection can provide alternative streams. Python's text I/O layer deals in strings and uses an encoding to communicate with byte-oriented systems underneath it. Encoding, newline translation and buffering can depend on the environment. This is not a description of every terminal implementation.

```text
             INPUT BOUNDARY           PROCESS              OUTPUT BOUNDARY
keyboard / stdin -> input() -> str -> convert -> validate -> calculate -> format -> stdout
                                      |           |
                                      +-----------+--> reject invalid data; report diagnostic
```

Conversion asks whether text can be represented as a particular type. Validation asks whether the resulting value satisfies the program's rules. Formatting asks how to present an accepted value. None of these is a substitute for the others.

## 3. Reading console input

`input()` is a built-in function. In an ordinary script, it optionally displays a prompt, reads one line of text, removes its terminating newline, and returns a string. It may wait while no complete line is available. If the input source is exhausted before a line is obtained, it raises `EOFError`. A final nonempty line does not need a terminating newline to be returned.

```text
raw_text = input("Prompt: ")
```

The prompt is displayed without an automatically appended newline. The return value is the entered line, not the prompt. It is not automatically parsed as Python code, an integer, a Boolean or `None`.

### E01 — Read one line and inspect its type

```python
run_id = input("Run ID: ")
print("Received:", run_id)
print(type(run_id))
```

Expected interactive transcript for input `007`:

```text
Run ID: 007
Received: 007
<class 'str'>
```

The leading zeros remain because the identifier is text. Converting it to an integer would discard potentially significant information.

### E02 — Input without a prompt

```python
label = input()
print(f"Label: {label}")
```

Input `baseline` produces `Label: baseline` (followed by a newline). A prompt is useful for a human-operated program but may be unwanted when another program supplies data.

### E03 — Read two successive lines

```python
model_name = input("Model: ")
run_name = input("Run: ")
print(model_name, run_name, sep=" / ")
```

For the two lines `demo-model` and `trial-01`, the result line is `demo-model / trial-01`. Each call consumes one line, not the whole input stream. Each returned object is bound to a different name.

### E04 — Inspect blank input and whitespace

```python
raw_text = input("Text: ")
print(repr(raw_text))
print(type(raw_text))
```

| Input action | Expected representation |
|---|---|
| Press Enter | `''` |
| Type three spaces then Enter | `'   '` |
| Type `  7  ` then Enter (two spaces on each side) | `'  7  '` |
| Type `None` then Enter | `'None'` |

All four are strings. `repr()` is a useful diagnostic representation for synthetic text because it can reveal quotes, spaces and escape sequences. It is not a sanitizer and must not be used to expose secrets.

### E05 — End-of-file (intentional failure under the stated condition)

```python
raw_text = input("Text: ")
print("Received:", raw_text)
```

With a genuinely empty input stream this raises `EOFError`; the result line is not printed. In a conventional interactive terminal, EOF may be signalled by Ctrl+D on Unix-like systems or Ctrl+Z followed by Enter on Windows, depending on the terminal and context. To avoid platform-specific key assumptions, this case can also be tested with a zero-byte local input file using a shell that supports `<` redirection. An empty line (a newline) is different from an empty stream. Ctrl+C is an interruption, commonly producing `KeyboardInterrupt`, not the same as either blank input or EOF. Handling exceptions and retries belongs to later lessons.

## 4. Converting text into meaningful data

Suppose a user types `12`. `input()` returns the string `"12"`. The program must choose how to interpret that value. Use `int()` for integer text and `float()` for floating-point text where appropriate. The conversion produces a new value; it does not change the original string.

### E06 — Observe text concatenation versus arithmetic

```python
first_text = input("First: ")
second_text = input("Second: ")
print("Text:", first_text + second_text)
print("Number:", int(first_text) + int(second_text))
```

For inputs `12` and `3`, expected result lines:

```text
Text: 123
Number: 15
```

The first result is a logical defect if the specification asks for a sum. It is legal Python syntax. The second expression uses integers and therefore adds them numerically.

### E07 — Keep raw and converted values separate

```python
quantity_text = input("Quantity: ")
quantity = int(quantity_text)
print(repr(quantity_text), type(quantity_text))
print(quantity, type(quantity))
```

For `004`, expected result lines:

```text
'004' <class 'str'>
4 <class 'int'>
```

Keeping descriptive names for the raw and parsed values helps you identify the boundary at which an incorrect type entered the program. Preserve raw input only as long as necessary, and do not log sensitive input.

### E08 — Convert a decimal-looking measurement

```python
reading_text = input("Reading (ms): ")
reading_ms = float(reading_text)
print(f"Reading: {reading_ms:.2f} ms")
```

Input `12.375` produces `Reading: 12.38 ms`. This value is a measurement, not an exact monetary amount. Numeric representation and rounding policy are covered in Files 05–08.

### E09 — Invalid integer conversion (intentional failure for some inputs)

```python
quantity = int(input("Quantity: "))
print("Quantity:", quantity)
```

| Supplied line | Expected outcome |
|---|---|
| `0` | `Quantity: 0` |
| `  12  ` | `Quantity: 12` |
| `-3` | `Quantity: -3` (conversion succeeds) |
| `2.5` | `ValueError` |
| `abc` | `ValueError` |
| blank line | `ValueError` |

`int()` accepts certain signed and whitespace-padded integer strings. It does not parse a decimal point in a string with the default base. A successfully parsed negative quantity might still be invalid for the application's domain. A blank line is not automatically zero. Never silently invent a replacement value for a missing or invalid measurement.

### E10 — Float conversion is not a complete measurement validator

```python
import math

reading = float(input("Reading: "))
print("Finite:", math.isfinite(reading))
```

`import math` makes the standard-library `math` module available. For now, treat `math.isfinite()` as a supplied Boolean test: it is true for finite numbers and false for infinities and NaN (not a number). Imports and Boolean logic are taught later in depth.

| Supplied line | Expected result |
|---|---|
| `0` | `Finite: True` |
| `-2.5` | `Finite: True` |
| `1e2` | `Finite: True` |
| `nan` | `Finite: False` |
| `inf` | `Finite: False` |
| `abc` or blank line | `ValueError` |

These special values are awareness topics here. A program that needs a finite, nonnegative measurement must check both finiteness and its allowed range after parsing. Do not mistake a successful conversion for business validity.

### 4.1 Where validation belongs

A contract for a sample count might require an integer from 0 to 1000 inclusive. A valid format and a valid count are separate questions:

```text
Read one line
If no line is available because of EOF: reject explicitly
Attempt to convert text to integer
If conversion fails: reject explicitly
If outside allowed range: reject explicitly
Otherwise: calculate and present result
```

This is pseudocode, not a Python program. In this lesson you can demonstrate invalid input with a deliberate failure and document the valid domain. Implement controlled rejection and retry with conditional logic and exception handling in the designated later lessons. Do not claim that a teaching script with only conversion enforces every business rule. Avoid `eval()` or `exec()` on external text; parsing a number does not require executing code.

## 5. Displaying output with print()

`print()` is a built-in function. It converts supplied objects to text for display, writes them to a text stream, inserts separators between objects, and writes a specified ending. It returns `None`; the visible output is a side effect rather than the returned value.

Conceptual call signature:

```text
print(*objects, sep=' ', end='\n', file=None, flush=False)
```

The `*objects` notation means that zero or more positional objects may be supplied; it is not a requirement to type an asterisk. The options after it are passed by name. `file=None` selects standard output; `sep` and `end` accept strings or `None` for default behavior. `flush=True` requests flushing the destination stream, not guaranteed physical disk durability or immediate visibility in every interface.

### E11 — Print multiple objects

```python
count = 3
print("Samples:", count, "items")
print("Ready:", True)
```

Expected:

```text
Samples: 3 items
Ready: True
```

Unlike concatenation with `+`, passing multiple objects to `print()` does not require converting every argument to a string yourself.

### E12 — Change the separator

```python
print("A", "B", "C")
print("A", "B", "C", sep=" | ")
print("A", "B", "C", sep="")
print("A", "B", "C", sep="\n")
```

Expected:

```text
A B C
A | B | C
ABC
A
B
C
```

A separator appears only between adjacent arguments, not before the first or after the last. It is not a robust CSV writer: fields containing delimiters, quotes and line breaks need a proper serialization format.

### E13 — Change the ending

```python
print("Stage 1", end=" -> ")
print("Stage 2", end=" -> ")
print("Done")
print()
print("Next run")
```

Expected:

```text
Stage 1 -> Stage 2 -> Done

Next run
```

`print()` with no objects writes just its ending. An empty `end=""` suppresses the default newline; it does not suppress the other text.

### E14 — Escape sequences in displayed strings

```python
print("A\nB")
print("A\tB")
print("A\\B")
```

The first call produces two lines. The second inserts a tab character (visual spacing depends on the terminal). The third prints `A\B`. `\n`, `\t` and `\\` in the source represent a newline, a tab and a backslash respectively. They are not always displayed as the two source characters.

### E15 — Separate display from returned value

```python
result = print("Report ready")
print(result)
print(type(result))
```

Expected:

```text
Report ready
None
<class 'NoneType'>
```

Assigning `print(...)` to a name does not capture the displayed text. Build a string first if it must be reused.

### E16 — Ordinary results and diagnostics

```python
import sys

print("result: 3")
print("diagnostic: synthetic notice", file=sys.stderr)
```

Expected stdout: `result: 3` followed by newline. Expected stderr: `diagnostic: synthetic notice` followed by newline. This script succeeds; a diagnostic message alone does not automatically make a process fail. The combined visible ordering can vary with buffering and stream capture; verify each stream separately. Detailed process exit status, logging and exception design are separate topics.

### E17 — Request a flush for a progress message

```python
print("Starting", end="...", flush=True)
print("Done")
```

Expected completed text: `Starting...Done` followed by newline. The example demonstrates the argument; a short completed script cannot prove a timing or buffering benefit. In a long-running console process, flushing can make progress messages available to a downstream reader sooner, subject to the environment. Excessive flushing may increase I/O overhead. No benchmark is implied.

## 6. Formatting text for humans

Formatting constructs a representation of data. It controls what is displayed, including precision, padding and alignment. It does not, by itself, validate or update the underlying data.

### E18 — F-string fundamentals

```python
model = "demo-model"
count = 4
print(f"Model {model}: {count} samples")
print(f"Next count: {count + 1}")
```

Expected:

```text
Model demo-model: 4 samples
Next count: 5
```

The `f` prefix allows expressions inside braces to be evaluated at runtime. Python formats the resulting values and combines them with literal text to produce a string. `print()` then displays that string. Do not assemble executable code from user input. Treat incoming values as data, not as dynamically constructed format templates.

### E19 — Fixed decimal precision without changing the stored value

```python
latency_ms = 12.375
formatted = f"{latency_ms:.2f}"
print(formatted)
print(latency_ms)
print(type(formatted))
print(type(latency_ms))
```

Expected:

```text
12.38
12.375
<class 'str'>
<class 'float'>
```

In `{latency_ms:.2f}`, the colon begins the format specification, `.2` requests two digits after the decimal point for fixed-point formatting, and `f` selects that presentation. The displayed text is rounded according to the formatting operation, while the original value remains unchanged. Formatting cannot recover precision already lost from numeric representation. Avoid relying on displayed decimals as an exact accounting rule.

### E20 — Alignment and minimum field width

```python
print(f"{'Metric':<12}|{'Value':>8}")
print(f"{'Samples':<12}|{42:>8d}")
print(f"{'Latency':<12}|{12.375:>8.2f}")
print(f"|{'OK':^6}|")
```

Expected (spaces are significant):

```text
Metric      |   Value
Samples     |      42
Latency     |   12.38
|  OK  |
```

`<` means left-align, `>` right-align and `^` center. Width is a minimum; a longer representation is not automatically truncated. Use visible delimiters in tests so padding is inspectable. Python's field width is not a guarantee of visual alignment for all Unicode characters or terminal display widths. The examples use ASCII labels deliberately.

### E21 — Grouping, zero padding, percentages and literal braces

```python
print(f"Count: {12000:,}")
print(f"Run: {7:04d}")
print(f"Rate: {0.875:.1%}")
print(f"{{status}} = OK")
```

Expected:

```text
Count: 12,000
Run: 0007
Rate: 87.5%
{status} = OK
```

The `%` format converts a fraction to a percentage display; it is not appropriate for an input already expressed in percentage points unless you convert it correctly first. `04d` pads a decimal integer representation to a minimum width of four, including any sign. Double braces outside a replacement field produce literal braces. Grouping is a display choice, not an input parsing rule or a locale-aware monetary policy.

### E22 — Alternative formatting methods

```python
value = 12.375
print("Value: {:.2f}".format(value))
print("Value: " + format(value, ".2f"))
print("Value:", f"{value:.2f}")
```

Expected: three identical lines `Value: 12.38`. The methods construct text with different syntax. Prefer readable f-strings for straightforward local expressions. `str.format()` is common in older code and fixed templates; the built-in `format()` is useful when only one value needs formatting. Older `%` formatting exists, but is not required for this lesson.

### E23 — Inspect representation and hidden whitespace

```python
label = "demo\nrun"
print(f"Display: {label}")
print(f"Debug: {label!r}")
```

Expected:

```text
Display: demo
run
Debug: 'demo\nrun'
```

`!r` requests a representation based on `repr()` before formatting. It can help diagnose hidden whitespace in a local synthetic test. It does not make text safe for every output target. Never print credentials, personal information or raw sensitive records simply because a debug representation is available.

### E24 — Invalid format specifier for the value (intentional failure)

```python
reading_text = "12.375"
print(f"{reading_text:.2f}")
```

Expected: `ValueError` and no result line. A fixed-point numeric specification is not valid for this string. The correct repair, when the contract requires a number, is to parse and validate the text first, then format the resulting number. This is a runtime formatting failure, not a Python syntax error.

## 7. Guided practical: latency summary CLI

**Goal:** accept two numeric measurements, compute their mean, and display both original readings and the mean with units. Use only synthetic local data. This is a sequential teaching script, not an operational monitoring service.

**Contract for accepted examples:** two finite, nonnegative latency measurements in milliseconds, at most 1000 each. The code below parses text and calculates a result but does not enforce finiteness or range. Those checks are explicitly deferred; do not run the calculation for unvalidated external data in a real system. Deliberate negative tests demonstrate the gap. Assume inputs are small and supplied one line at a time.

Before coding, write the formula: mean = (first + second) / 2. For 10.25 and 12.75 the sum is 23 and the mean is 11.5.

### E25 — Runnable worked example

```python
first_text = input("First latency (ms): ")
second_text = input("Second latency (ms): ")
first_ms = float(first_text)
second_ms = float(second_text)
mean_ms = (first_ms + second_ms) / 2
print("Latency summary")
print(f"First:  {first_ms:.2f} ms")
print(f"Second: {second_ms:.2f} ms")
print(f"Mean:   {mean_ms:.2f} ms")
```

Expected interactive transcript:

```text
First latency (ms): 10.25
Second latency (ms): 12.75
Latency summary
First:  10.25 ms
Second: 12.75 ms
Mean:   11.50 ms
```

Trace the state before execution:

| Step | Name | Type | Value |
|---|---|---|---|
| 1 | `first_text` | str | `"10.25"` |
| 2 | `second_text` | str | `"12.75"` |
| 3 | `first_ms` | float | `10.25` |
| 4 | `second_ms` | float | `12.75` |
| 5 | `mean_ms` | float | `11.5` |
| 6 | result expression | str | `"Mean:   11.50 ms"` |

### 7.1 Guided variations and failure drill

Write the expected behavior before running each case. Compare actual results with both the intended contract and the current implementation. These are separate comparisons.

| First line | Second line | Intended outcome | Current script's expected behavior |
|---|---|---|---|
| `0` | `0` | Valid | Mean `0.00 ms` |
| `10` | `20` | Valid | Mean `15.00 ms` |
| `1000` | `1000` | Valid boundary | Mean `1000.00 ms` |
| blank | `5` | Reject | `ValueError`, no summary |
| `bad` | `5` | Reject | `ValueError`, no summary |
| `-2` | `4` | Reject | Mean `1.00 ms`; known missing range check |
| `nan` | `4` | Reject | Mean `nan ms`; known missing finiteness check |
| `1001` | `0` | Reject | Mean `500.50 ms`; known missing upper bound check |
| `10` | EOF before second line | Reject incomplete input | `EOFError`, no summary |

A negative case that produces a result outside the intended contract is a demonstrated limitation, not an acceptance pass. Record the difference and design the validation steps in pseudocode. Later lessons will turn those steps into controlled rejection and tests. For an independent variation, use three readings instead of two and change the display precision to one decimal place; calculate the expected mean manually first.

## 8. Independent programming exercises (no complete solutions)

For each exercise, write your IPO contract and expected results before coding. Start without AI assistance. Use separate raw-text and parsed numeric names where useful. For now, implement the valid path and observe conversion errors; document domain checks in pseudocode rather than claiming complete validation. Use only the standard library.

### Exercise A — Interactive sample count

Read a synthetic run identifier as text (preserve leading zeros) and two integer sample counts. Display `Run: <identifier>` and `Total samples: <total>`. Accepted counts are 0–1000 each. Test:

| Input lines (in order) | Expected accepted result lines or failure |
|---|---|
| `007`, `12`, `3` | `Run: 007`; `Total samples: 15` |
| `000`, `0`, `0` | `Run: 000`; `Total samples: 0` |
| `A1`, `1000`, `1000` | `Run: A1`; `Total samples: 2000` |
| `A1`, blank, `2` | Conversion fails; no result summary |
| `A1`, `-1`, `2` | Contract rejects; document the missing check if your sequential script prints 1 |

Write pseudocode for rejecting an empty run identifier and out-of-range counts. Do not convert the identifier into a number.

### Exercise B — Temperature conversion preview

Read a Celsius measurement and convert it to Fahrenheit using F = C × 9 / 5 + 32. Print `Celsius: <value> C` and `Fahrenheit: <value> F`, both with two decimal places. For this lab use finite synthetic Celsius values in the range -50 to 100 inclusive. This is a simplified lab range, not a claim about physical limits. This formula is supplied to keep the focus on I/O.

| Input | Expected Celsius line | Expected Fahrenheit line |
|---|---|---|
| `0` | `Celsius: 0.00 C` | `Fahrenheit: 32.00 F` |
| `100` | `Celsius: 100.00 C` | `Fahrenheit: 212.00 F` |
| `-40` | `Celsius: -40.00 C` | `Fahrenheit: -40.00 F` |
| `12.5` | `Celsius: 12.50 C` | `Fahrenheit: 54.50 F` |
| `bad` | Conversion fails | No result summary |
| `inf` | Not accepted by contract | Document finiteness gap if unguarded |

Explain why a valid negative Celsius value is not an error while a negative latency is invalid. The application domain defines validity.

### Exercise C — Readable experiment report

Read an ASCII run label, an integer count and a fractional success rate. Print the label and a two-column report using the following exact format: left column minimum width 12, pipe delimiter, right column minimum width 8, counts grouped with commas and rate displayed with one decimal place as a percentage. Accepted counts are 0–10000 and rates are finite fractions 0–1 inclusive. Labels are 1–12 ASCII letters/digits or hyphens for the lab. No real model data is needed.

For `trial-01`, `1200`, `0.875`, expected result (including spaces):

```text
Run: trial-01
Metric      |   Value
Samples     |   1,200
Success     |   87.5%
```

Repeat for `zero`, `0`, `0` (count `0`, rate `0.0%`) and `full`, `10000`, `1` (count `10,000`, rate `100.0%`). Test a malformed count such as `two`; expect conversion failure. Try rate `1.2` and document why `120.0%` is invalid for this contract even though formatting works. Do not infer model quality from a fabricated success rate.

### Evidence to retain for each exercise

| Evidence | Record |
|---|---|
| Specification | Input types, accepted domain, units, exact output and invalid-input policy |
| Prediction | Test input, expected result/diagnostic, rationale calculated before running |
| Execution | Interpreter version, command, actual stdout/stderr or transcript, exit status if captured |
| Diagnosis | Difference between expectation, contract and implementation |
| Correction | Minimal justified change, rerun of normal and failing cases |
| Independent variation | One new input and one altered requirement, implemented without AI |

For an EOF test, do not confuse a blank line with no supplied line. If a test requires a literal whitespace character, make it explicit using synthetic `repr()` output. Stop a waiting script using the normal interrupt mechanism for your terminal. Delete only your own temporary practice files when finished; do not run broad deletion commands.

## 9. Systematic debugging and engineering practices

| Symptom | Likely cause | Diagnostic step |
|---|---|---|
| Program waits | An input call is waiting for a line | Count expected input lines and check the prompt |
| `12` + `3` gives `123` | Both values are strings | Inspect types; parse only numeric fields |
| `ValueError` during parsing | Text cannot be parsed as requested | Reproduce with a known synthetic input and inspect the conversion line |
| `EOFError` | Input ended before another line arrived | Check input source and number of lines |
| Numeric format fails | Text passed to numeric formatter | Check the value type before applying format spec |
| Output appears on same line | Custom `end` or prompt without newline | Check stream text and expected newline positions |
| Misaligned fields | Width, long labels, or display-width differences | Add visible delimiters; compare exact strings |
| Result looks plausible but invalid | Domain rules were not enforced | Compare with explicit validation contract |
| Result changes after rounding | Rounded display reused as data | Keep numeric state separate from presentation |

Use the previous lesson's diagnostic workflow: reproduce in a fresh process; identify the operation that failed; inspect the smallest relevant values and types; decide whether the problem is input, conversion, validation, calculation or formatting; make a minimal justified correction; rerun all relevant cases. A green exit status alone is not enough. Never weaken the expected result merely to make a test pass.

### Safety, reliability and trade-offs

- Input can be wrong, absent, extremely long or deliberately malformed. Do not execute input as code. A teaching call to `input()` is not a resource-bounded production ingestion mechanism.
- Do not enter passwords, access tokens, real customer records or secrets in these labs; ordinary terminal input can be echoed. Hidden-entry methods and secret storage are separate topics. Do not echo or retain sensitive raw data in debug output.
- Validate the domain independently of conversion and enforce resource limits before expensive processing in real systems. For untrusted text that may contain terminal control characters or newlines, choose appropriate output encoding/sanitization for the destination; plain formatting is not a security boundary.
- Human-facing reports can include prompts, headings and units; machine-facing output needs an explicit stable contract, usually a structured format rather than visual columns. Keep diagnostics separate from result data where practical.
- A few local prints are appropriate for these labs; production telemetry requires structured logging, privacy rules, severity, timestamps and operational context. A printed claim is not evidence of successful execution.
- If AI suggests code, first trace it yourself, check every unfamiliar API, reproduce valid and invalid cases, and independently repair any defect. Do not remove negative tests or fabricate evidence.

## 10. Real-world engineering applications

| Discipline | Example | Lesson-level takeaway |
|---|---|---|
| Software engineering | Interactive local calculator | Explicit data types, units and error behavior |
| Data engineering | Batch import preview | Distinguish identifiers from quantities; validate boundaries |
| DevOps/SRE | Diagnostic command summary | Separate results and diagnostics; avoid noisy or sensitive output |
| Machine learning | Experiment metric summary | Preserve full numeric state; format a separate display |
| AI engineering | Synthetic request-count report | Keep success-rate units and counts explicit; avoid leaking user data |

These are learning-scale analogies, not production service implementations. Later modules teach interfaces, structured serialization, validation, testing, logging and observability in greater depth.

## 11. Knowledge check and mastery gate

Answer without AI or copying the example outputs.

1. What type does `input()` return for `123`, `False`, `None` and a blank line?
2. How do a whitespace-only line and end-of-file differ?
3. Why does `int("2.5")` fail, while `float("2.5")` succeeds?
4. Why can `int("-3")` be a successful conversion but invalid input for a sample count?
5. What are the default `sep` and `end` of `print()`? What does `print()` return?
6. Predict `print("A", "B", sep="-", end="!")` exactly, including whether it writes a newline.
7. Explain why `f"{12.375:.2f}"` is text and why formatting does not rebind the original number.
8. What is the difference between `0.875` formatted as `.1%` and the number `87.5` formatted as `.1%`?
9. Why might `float("nan")` succeed but violate a latency contract?
10. What is the purpose of stdout versus stderr, and why is terminal echo not stdout?
11. Identify two risks of printing arbitrary incoming text or raw credentials.
12. Write a pseudocode validation policy for a nonnegative bounded integer and identify where conversion happens.

Self-check anchors (use only after attempting): Q1 strings; Q2 text versus no available line; Q3 integer-text syntax versus floating-point syntax; Q5 space, newline, `None`; Q6 `A-B!` without newline; Q8 `87.5%` versus `8750.0%`; Q9 conversion is not finiteness validation. For other questions, justify in your own words using the trace and contract, not memorized phrasing.

Proposed lesson-level readiness gate: correctly answer at least 10 of 12 questions, and independently complete all three exercises' valid paths and their documented negative cases. Additionally, explain a conversion failure, demonstrate exact output including whitespace, and identify the validation gap in the guided script. These practical gates are mandatory even if the quiz threshold is met. If you miss a gate, revisit the relevant section, implement a fresh variation and rerun tests. This is a lesson self-assessment, not the formal stage completion gate.

## 12. Summary and next learning boundary

- Console input is text; parse only where the data contract requires another type.
- A blank line is not EOF, zero or `None`.
- Successful parsing does not establish domain validity.
- `print()` writes a representation, supports separators/endings, and returns `None`.
- Formatting produces text without altering stored numeric values. Keep calculations and presentation separate.
- Test expected outputs and negative cases before declaring correctness.

This completes the introductory interpreter/syntax/variables/console I/O subcategory's lesson scope. Next: [File 05 — Integer, float, complex, bool and numeric representations](../SC02-Numeric-Types-Operators-and-Precision/05-integer-float-complex-bool-and-numeric-representations.md). The next file is a curriculum navigation target; it need not exist yet. Revisit numeric precision in Files 07–08, string formatting in File 09, conversion and truthiness in File 19, and controlled branching/error handling in the designated later modules. The interactive expense and temperature calculator project will integrate these skills after its prerequisites are satisfied.
