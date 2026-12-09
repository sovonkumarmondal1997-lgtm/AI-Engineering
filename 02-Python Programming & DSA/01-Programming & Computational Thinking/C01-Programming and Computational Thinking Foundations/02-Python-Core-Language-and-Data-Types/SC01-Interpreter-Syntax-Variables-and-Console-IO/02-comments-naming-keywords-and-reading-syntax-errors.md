# 02 — Comments, Naming, Keywords and Reading Syntax Errors

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC01-Interpreter-Syntax-Variables-and-Console-IO/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Purpose and learning objectives

A program must be understandable to both the interpreter and the people maintaining it. Python's grammar determines whether source code is valid. Names and comments help humans understand what that code means. A valid program may still be unreadable, produce an incorrect result, or fail when executed.

This lesson establishes the habits required to read, write, review and repair small Python scripts before studying the object model, data types, console input and larger software systems.

By the end, you should be able to:

- Explain how comments, identifiers, keywords, literals and syntax relate to source code.
- Write useful comments that explain decisions, assumptions and constraints.
- Classify names as invalid, reserved, context-sensitive, legal but poor style, or suitable for a particular purpose.
- Distinguish Python grammar from PEP 8 conventions and project-specific rules.
- Recognize built-in name shadowing and distinguish it from a keyword violation.
- Interpret a syntax diagnostic, identify its likely cause and make a minimal correction.
- Distinguish syntax failures, runtime exceptions and incorrect but executable behavior.
- Refactor names without changing behavior, using independently calculated expectations and boundary tests.
- Explain and repair a small program independently of AI assistance.

### 1.1 Prerequisites and preparation

From Module 01, recall input–process–output (IPO), expressions, statements, requirements, dry runs and expected versus actual results. From [the preceding lesson](01-python-files-interpreter-repl-and-indentation.md), recall Python source files, interpreter execution, REPL prompts, indentation and the difference between code and terminal commands.

Check yourself before proceeding: can you create a plain-text `.py` file, execute it, predict `2 + 3` and locate a line number in your editor? Can you explain why a missing indentation level can stop a script? If not, revisit the preceding lesson. We use simple assignments as a preview; the next lesson owns detailed name binding, objects and types.

Use Python 3.12 as the instructional reference for keyword semantics. Python 3.13 is also suitable for these examples; diagnostic wording can differ between releases. Record the interpreter actually used. Use a disposable local directory containing only synthetic examples. Do not edit production code, install packages or run untrusted scripts. Use a terminal in that directory:

```text
python --version
```

If your system exposes Python as `python3` or Windows `py`, substitute the verified launcher throughout. Do not type these commands at the `>>>` prompt. Save each example separately, replacing only your own disposable file after recording the result.

**Learning sequence:** Understand → predict → trace → execute → compare → correct → explain → independently reproduce.

## 2. Essential terminology and execution model

| Term | Meaning | Example |
|---|---|---|
| Source code | Text representing a program | `quantity = 3` |
| Token | A unit recognized during lexical analysis | `quantity`, `=`, `3` |
| Identifier | A name formed according to the language's identifier rules | `quantity` |
| Keyword | A reserved word with a grammatical role | `class`, `if` |
| Soft keyword | A word special only in a particular grammar context | `match` |
| Literal | Source notation for a value | `3`, `"ready"` |
| Comment | Explanatory source text beginning with `#` outside a string | `# Use test data only.` |
| Syntax | The rules for arranging source elements into valid code | A colon after an `if` condition |
| Semantics | The meaning and behavior of code | Addition produces a numeric result |
| Style | Conventions that make code easier to read and maintain | `unit_price` rather than `UnitPrice` for a variable |
| Diagnostic | A message describing a detected problem | `SyntaxError` |
| Refactoring | Improving code structure without changing intended observable behavior | Renaming `x` to `quantity` consistently |

### 2.1 What happens before execution?

```text
Source file (text)
        |
        v
Decode source into characters
        |
        v
Tokenize: names, literals, operators, line boundaries, indentation
        |
        v
Parse: recognize valid grammatical structure
        |
        v
Compile valid code (CPython creates code objects)
        |
        v
Execute -> output, state changes or runtime exception
```

This is a simplified model, not a universal implementation specification. A tokenizer recognizes a sequence like `quantity = 3` as a name, assignment symbol and numeric literal. The parser recognizes an assignment statement. The interpreter executes it by binding the name to a value. Detailed object semantics are deferred to File 03.

Ordinary comments are not executable instructions and are ignored by Python syntax. Some specially formatted comments affect source decoding or external tools, as explained below. Syntax-related errors can be detected at lexical analysis, parsing or compilation, before ordinary script execution. In an interactive REPL, a previously submitted successful statement may already have executed when a later submission fails.

## 3. Comments: explaining why code exists

### 3.1 Single-line and inline comments

A hash symbol outside a string starts a comment extending to the end of its physical line. A comment can occupy a line alone or follow code. Read this example and predict its output before running it.

**Example E01 — ordinary comments**

```python
# The quantity is fixed for this synthetic test case.
quantity = 3
unit_price = 20  # Amount in whole rupees for this exercise.
print(quantity * unit_price)
```

Expected stdout:

```text
60
```

The assignments prepare two values; multiplication computes 60; `print` displays it. Neither comment prints anything. The comments tell a reader why the values are fixed and what unit is used. An inline comment should be separated from the code by at least two spaces and have a space after `#` in ordinary PEP 8 style.

**Example E02 — hash character in text**

```python
print("Order #102")  # This is a comment.
print("# pending")
```

Expected stdout:

```text
Order #102
# pending
```

The quoted hashes are string content, not comments. The final hash outside the quotes in the first line starts a comment. Whether a character is special depends on the lexical context, not merely on the character itself.

### 3.2 Block comments and triple-quoted strings

Python has no general-purpose block-comment delimiter such as `/* ... */`. Write consecutive `#` lines when several lines of explanation are needed. Align comments with the code they describe.

**Example E03 — block comment**

```python
# The training example uses a flat rate.
# Taxes and discounts are deliberately outside its scope.
quantity = 2
unit_price = 40
print(quantity * unit_price)
```

Expected stdout: `80` followed by a newline.

Triple quotes create string literals, not comments. A string literal used as the first statement of a module, class or function can serve as its docstring (documentation associated with that object). Other standalone string expressions are still expressions; implementation optimizations may omit unused constants. Do not rely on triple quotes to disable arbitrary code: embedded quotes can break the string and a docstring has observable documentation behavior. Functions and classes are taught later.

**Example E04 — text, not a comment**

```python
"""A synthetic order example."""
print("Ready")
```

Expected stdout: `Ready`. The first statement supplies the module docstring; it does not print anything. In the REPL, a standalone string can be displayed as an expression result, unlike an ordinary comment.

### 3.3 What makes a useful comment?

| Weak comment | Better engineering practice |
|---|---|
| `# Multiply quantity by price` above `total = quantity * unit_price` | Usually omit it: the expression already communicates the operation. |
| `# Fix later` | State what is missing, why it matters and the specific follow-up, if known. |
| `# Price in dollars` when the price is in rupees | Correct the comment and verify the actual unit before changing code. |
| `# The sandbox uses whole rupees; discounts are excluded.` | Captures the simplifying assumption that a reader cannot infer from the expression alone. |

Names communicate what a value represents; comments communicate why the design is appropriate, which assumption is important or why an apparently unusual choice is intentional. A misleading comment can be worse than no comment because the interpreter does not check its truth. Update comments and code together when a requirement changes.

Prefer a short explanation immediately before the relevant code rather than repeating every statement. Do not keep large blocks of abandoned code as comments; later version-control lessons teach how to retain history. Do not put passwords, API keys, actual customer identifiers, access tokens or private information in comments. A comment remains present in source files and may be copied into logs, commits or shared review tools.

### 3.4 Special comments: awareness, not a new dependency

A valid encoding declaration at the start of a source file can control how Python decodes its text. Modern Python source defaults to UTF-8; use that default for these exercises. A Unix shebang can select an interpreter when the OS launches a suitably configured executable script. Tools also recognize some comment forms, such as type-checker directives. These conventions do not make every ordinary comment executable Python, and they are not needed for this lesson. Do not add suppression directives to silence warnings you have not investigated.

## 4. Identifiers and naming rules

### 4.1 Mandatory grammar rules

For the beginner-friendly ASCII subset, an identifier starts with an English letter or underscore; the rest can contain letters, digits and underscores. Names are case-sensitive. Spaces, hyphens and ordinary punctuation cannot be embedded in a single identifier. A reserved keyword cannot be used as an ordinary identifier.

```text
First character: A-Z, a-z or _
Following characters: A-Z, a-z, 0-9 or _
Then check: not a reserved keyword; valid for its grammatical context.
```

This is the ASCII teaching subset, not the complete Unicode rule. Python also accepts identifiers formed using permitted Unicode character categories (XID_Start and XID_Continue, with underscore allowed at the start). Python normalizes identifiers to NFKC during parsing; visually different spellings can therefore identify the same name. Avoid confusing lookalikes and mixed scripts in shared code; use clear ASCII names here. Unicode text in data remains useful and is distinct from choosing source-code identifiers.

| Candidate | Legal ordinary identifier? | Reason / recommendation |
|---|---|---|
| `quantity` | Yes | Descriptive name. |
| `item_count2` | Yes | Digit after a valid starting character. |
| `_temporary` | Yes | Underscore is allowed; leading underscore can signal internal use. |
| `2items` | No | Begins with a digit. |
| `unit-price` | No | The hyphen is a subtraction operator, not part of the name. |
| `unit price` | No | Whitespace separates tokens. |
| `class` | No | Reserved keyword. |
| `Class` | Yes | Case-sensitive; not a good quantity name. |
| `match` | Yes, outside its special grammar context | Soft keyword; use a clearer name when practical. |
| `print` | Yes | Built-in name; avoid rebinding it. |
| `café` | Yes | Permitted Unicode letters; prefer ASCII identifiers in this course. |
| `TotalPrice` | Yes | Legal, but not the usual variable naming style. |

**Example E05 — case sensitivity**

```python
quantity = 3
Quantity = 8
print(quantity)
print(Quantity)
```

Expected stdout:

```text
3
8
```

These are distinct names, not two spellings of the same name. The example is intentionally poor naming style because such similar names are easy to confuse.

### 4.2 Readability conventions (PEP 8)

| Kind of name | Common convention | Example |
|---|---|---|
| Variables and functions | Lowercase words separated by underscores (snake_case) | `total_price`, `calculate_total` |
| Constants | Uppercase words separated by underscores | `MAX_RETRIES` |
| Classes | Capitalized words (CapWords) | `OrderValidator` |
| Modules | Short lowercase names, underscores if useful | `order_summary.py` |
| Internal-use names | One leading underscore by convention | `_cached_total` |

These are conventions, not general restrictions imposed by the parser. `MAX_RETRIES` can still be rebound; uppercase does not enforce immutability. The leading underscore does not create an access-control boundary. Double leading or surrounding underscores have additional language conventions and mechanisms taught in later OOP and module lessons; avoid inventing special-looking names such as `__my_feature__`. A trailing underscore can avoid a keyword collision, e.g. `class_`, though a more specific name such as `class_name` is often clearer.

Do not use isolated `l`, `O` or `I` as names: they resemble digits in some fonts. Single-letter names may be appropriate in a short, conventional mathematical context, but meaningful business values deserve meaningful names. Choose units where they prevent ambiguity: `timeout_seconds`, `price_rupees`, `latency_ms`. Boolean names can read as a condition, e.g. `is_valid`; Boolean semantics come later. Name choices should reflect meaning rather than the current numeric value.

### 4.3 Distinguish a rule from a recommendation

`TotalPrice = 20` can execute even though the usual variable style is `total_price`. `class = 20` cannot be parsed as an ordinary assignment. A linter can flag style issues, but a style warning is not automatically a syntax error. A formatter can reorganize valid source; it cannot determine whether a business rule is correct. Project-level naming conventions may differ from PEP 8. Follow an approved project convention when applicable, while respecting Python grammar and compatibility.

## 5. Reserved keywords, soft keywords and built-ins

### 5.1 Hard keywords

A hard keyword has a fixed grammatical role and cannot be used as an ordinary identifier. You do not need to memorize the grammar of every keyword now. For Python 3.12 and 3.13, the reserved set is:

```text
False  None   True   and     as      assert  async
await  break  class  continue def    del     elif
else   except finally for    from    global  if
import in     is     lambda  nonlocal not    or
pass   raise  return try     while   with    yield
```

A conceptual grouping helps: `True`, `False`, `None` represent special values; `if`, `elif`, `else`, `for`, `while` control execution; `def`, `return`, `class` relate to definitions and functions; `try`, `except`, `finally`, `raise` relate to exceptions; others support imports, operators, binding, context managers, asynchronous work and generators. These roles are orientation only. Their complete syntax belongs to later lessons.

**Example E06 — intentionally invalid keyword assignment**

```python
class = 3
print(class)
```

Expected: `SyntaxError`, no stdout, nonzero process exit status. The parser does not accept `class` in this assignment context. Replace the name everywhere it represents this quantity.

**Example E07 — repaired assignment**

```python
class_size = 3
print(class_size)
```

Expected stdout: `3`. Renaming repairs the syntax without changing the intended value or output.

### 5.2 Soft keywords

Some words retain ordinary identifier behavior except where the grammar gives them a special meaning. In Python 3.12 and 3.13, `match`, `case`, `_` and `type` are soft keywords. `match` and `case` participate in pattern matching, `_` is a wildcard in the relevant pattern context, and `type` introduces a type alias in its special statement form (introduced in Python 3.12). Do not confuse the soft keyword `type` with the callable built-in `type()` available in normal contexts. The interactive interpreter also uses `_` for its last displayed expression; avoid assigning to `_` in the REPL.

**Example E08 — ordinary context**

```python
match = 5
case = 2
print(match + case)
```

Expected stdout: `7`. These assignments are legal; they are not pattern matching. This example exists to illustrate grammar, not to recommend these names for business variables. Full pattern matching and type-related features have later curriculum owners.

### 5.3 Inspect the installed interpreter

The standard library `keyword` module can report the active interpreter's keyword lists. Importing here means making an existing standard-library module available; detailed imports are deferred. The method `isidentifier()` checks whether a string satisfies identifier-form rules. It does not reject hard keywords by itself.

**Example E09 — inspect names**

```python
import keyword

print("class".isidentifier())
print(keyword.iskeyword("class"))
print(keyword.issoftkeyword("match"))
print("2items".isidentifier())
print(keyword.iskeyword("print"))
```

Expected stdout:

```text
True
True
True
False
False
```

The first two lines show why a valid identifier spelling is not sufficient to be an ordinary usable name. For a string candidate intended as an ordinary identifier, check identifier form and hard keyword membership; also inspect the grammatical context, possible name collisions, normalization and project style. Do not interpret the check as a guarantee that an arbitrary program is valid. `keyword.issoftkeyword()` and `keyword.softkwlist` are available starting with Python 3.9; the exact soft-keyword list depends on the version.

**Example E10 — version-aware inspection**

```python
import keyword

print(keyword.kwlist)
print(keyword.softkwlist)
```

Expected on Python 3.12/3.13: the first line contains the 35 hard keywords listed above, and the second line contains `_`, `case`, `match`, `type`. Compare membership rather than relying on formatting or order across versions. A list is a collection of values; detailed list operations come later.

### 5.4 Built-in names are not keywords

Python supplies names such as `print`, `len`, `sum`, `list`, `str`, `int` and `type` for common operations or types. These are not hard keywords. Binding one of these names in your own code may hide the built-in name in that context. This is called shadowing.

**Example E11 — intentionally failing at runtime**

```python
print = 3
print("Ready")
```

Expected: `TypeError`, no stdout, nonzero process exit status. The code is syntactically valid. The first line binds `print` to an integer; the second attempts to call that integer as if it were a function. It fails during execution, not parsing.

**Example E12 — repair the collision**

```python
item_count = 3
print(item_count)
```

Expected stdout: `3`. Use a fresh process to avoid carrying accidental shadowing into the corrected example. If you encounter this problem in a REPL, restart the session; do not change interpreter internals. Future scope lessons explain name lookup precisely.

## 6. Syntax errors and systematic diagnosis

### 6.1 Read a diagnostic from the bottom, then inspect context

**Example E13 — intentionally missing colon**

```python
print("Starting")
if True
    print("Inside")
```

A typical diagnostic has this shape (path, spacing and wording may differ):

```text
  File "missing_colon.py", line 2
    if True
           ^
SyntaxError: expected ':'
```

The final line names the exception and gives a clue. The file and line number locate where Python detected the issue. The source excerpt and caret mark the detected location or span. The actual defect can be earlier than the marker; inspect neighboring lines and unmatched delimiters. This simple script produces no `Starting` output because it fails before top-level execution. The conditional is a preview of selection, already studied conceptually in Module 01.

**Example E14 — repair the colon**

```python
print("Starting")
if True:
    print("Inside")
```

Expected stdout:

```text
Starting
Inside
```

The colon introduces the suite; indentation groups the body. The repair changes only the missing grammatical delimiter. It does not change the intended condition.

### 6.2 Common diagnostics and root causes

Run the following broken examples in separate files. Do not concatenate them. For each, predict the error class and whether any output can be produced; then read the actual diagnostic before attempting a correction.

**Example E15 — unclosed string (intentional)**

```python
print("Ready)
```

Expected: `SyntaxError`, no stdout. Check the matching quotation mark. In code, use straight ASCII quotation marks, not typographic quotation marks copied from formatted documents.

**Example E16 — unclosed parenthesis (intentional)**

```python
print(2 + 3
```

Expected: `SyntaxError`, no stdout. Check that the opening parenthesis has a matching closing parenthesis. The location may point at the opening delimiter or another detection point.

**Example E17 — invalid name (intentional)**

```python
2items = 4
```

Expected: `SyntaxError`, no stdout. The spelling is not a legal identifier. A name such as `item_count` describes the intended value.

**Example E18 — missing indentation (intentional)**

```python
if True:
print("Inside")
```

Expected: `IndentationError`, no stdout. This is a subclass of `SyntaxError`. `TabError` is a subclass of `IndentationError` for inconsistent use of tabs and spaces in indentation. Revisit File 01 for detailed indentation diagnostics; use four spaces per indentation level as the style convention.

**Example E19 — unfinished expression across lines (intentional)**

```python
quantity = (3 +
unit_price = 20
print(quantity)
```

Expected: `SyntaxError`, no stdout. The first line leaves an unfinished expression. The next line is not automatically a separate statement while the opening parenthesis remains unmatched. Check the preceding line and restore the intended expression before deciding whether another correction is necessary. A plausible intended requirement might be `quantity = 3 + 2`, but the code alone does not reveal which second operand was intended; consult the requirement rather than inventing a business value.

### 6.3 Syntax vs runtime vs logical errors

**Example E20 — undefined name (intentional)**

```python
quantity = 3
print("Starting")
print(Quantity)
```

Expected stdout: `Starting`. Then a `NameError` occurs because `Quantity` is not defined in a fresh process. A traceback may include additional context and suggestions; these are diagnostic aids, not proof of intent. Case sensitivity is a naming rule, but using an unbound legal name is a runtime failure in this example.

**Example E21 — executable but wrong**

```python
quantity = 3
unit_price = 20
print(quantity + unit_price)
```

Expected actual behavior: `23`. Intended business requirement: total is quantity multiplied by unit price, so the expected correct result is 60. This is a logic error. The interpreter cannot infer the business requirement from the source. A successful exit does not mean the program is correct.

| Error category | Detected by | Typical observable behavior |
|---|---|---|
| Syntax / indentation | Lexical analysis, parsing or compilation | Script fails before ordinary top-level statements execute. |
| Runtime exception | Execution | Earlier statements may have produced output or changed state. |
| Logic error | Comparison with a requirement, oracle or test | Program may finish normally but produce a wrong result. |
| Style issue | Human review or style tool | Program may execute and produce the correct result, but be harder to maintain. |

### 6.4 A disciplined debugging loop

```text
Reproduce in a fresh process
          |
Record command, version, file and actual diagnostic
          |
Classify: syntax / runtime / logic / style
          |
Inspect marked location and surrounding code
          |
Compare with intended requirement
          |
Form one hypothesis -> make one minimal change
          |
Rerun original case and an additional case
          |
Matches expected result? -- no --> revise hypothesis
          |
         yes
          |
Explain cause, change and evidence; stop
```

Do not blindly delete failing statements or replace calculations with hard-coded expected outputs. Do not repeatedly rerun unchanged code without a hypothesis. One correction can expose another issue; repeat the loop until the intended behavior is verified. For syntax-only checks, an optional local command is `python -m py_compile example.py`; it compiles a named source file without running its top-level application statements and may create a `__pycache__` directory on success. Use only your own scratch files, and remove generated cache files through your editor or file manager if desired. A successful compile is not a behavioral test.

## 7. Guided practical coding — rename without changing behavior

**Difficulty:** Beginner | **Prerequisite:** Sections 2–6 and Module 01 IPO.  
**Purpose:** Improve readability, test behavior preservation and explain a non-obvious assumption.

### 7.1 Problem and contract

A synthetic order has a quantity and a unit price expressed in whole rupees. Calculate its subtotal; tax, discount and input validation are explicitly excluded. The inputs are fixed integer values edited in source code; valid cases use nonnegative integers. The output is a single integer followed by a newline, with no extra labels. These constraints keep the task within current syntax knowledge. This is not financial software.

IPO: quantity and unit price → multiply → print subtotal. Before editing the code, calculate 3 × 20 = 60 by hand.

**Example E22 — original program**

```python
x = 3
y = 20
z = x * y
print(z)
```

Expected stdout: `60`.

| Step | Binding or action |
|---|---|
| 1 | `x` represents quantity 3. |
| 2 | `y` represents unit price 20. |
| 3 | `z` represents product 60. |
| 4 | Display 60. |

**Example E23 — refactored program**

```python
# The exercise uses whole rupees and excludes tax and discounts.
quantity = 3
unit_price = 20
subtotal = quantity * unit_price
print(subtotal)
```

Expected stdout: `60`.

The operator and values are unchanged. The names now describe roles. The comment explains the assumptions rather than narrating the multiplication. Search for all references to each renamed name, including output statements. In larger codebases renaming public interfaces can affect callers, configuration or reflection; here the names are local to a standalone script and the contract concerns stdout and exit status only.

### 7.2 Verification matrix

Manually calculate expected results before running both versions with each pair. Use a fresh process each time and record output and exit status.

| Case | Quantity | Unit price | Expected stdout | Purpose |
|---|---:|---:|---:|---|
| G1 | 3 | 20 | 60 | Normal |
| G2 | 0 | 20 | 0 | Zero quantity |
| G3 | 5 | 0 | 0 | Zero price |
| G4 | 1 | 7 | 7 | Single unit |

For the negative case, intentionally change one reference in a scratch copy to the old name `z` after renaming. In a fresh process the expected result is `NameError`, with no subtotal printed. Repair it, rerun G1–G4, and explain why the negative case tests completeness of the rename. A negative quantity is outside the declared input domain; this lesson does not claim the script validates it.

Acceptance: both valid versions satisfy all four outputs; the deliberately broken variant fails for the expected reason; repaired code restores the behavior. Record the exact before/after source, predictions, actual results, and explanation. No extra dependencies, files outside your sandbox or performance measurements are needed.

## 8. Independent exercises (complete without AI or copying solutions)

Do not consult a generated solution before making your own attempt. Use the debugging loop and record evidence. The expected outputs below are test oracles, not implementation solutions.

### Exercise A — name classification and correction

**Level:** Beginner | **Objective:** Separate identifier-form rules, keywords and style.  
**Input:** Candidate spellings `2records`, `record-count`, `record_count`, `return`, `Return`, `list`, `_buffer`, `case`, `totalPrice`, `record count`.  
**Output:** A table classifying each name and a corrected name where appropriate. No console input or dynamic evaluation is required.

First classify on paper, then use the inspection approach from Section 5 on quoted candidate strings. For legal names that are poor style, distinguish the reason from invalid syntax. Verify hard keywords with the module; consider soft keywords separately. Boundary examples: `_` is syntactically usable as a name in ordinary contexts; an empty string is not an identifier. Never execute untrusted text to check whether it is valid. Deliver the table, two self-chosen additional cases and the actual inspection results. Acceptance: correct classification and reasoning for all supplied and self-chosen cases, including the distinction between `list` and `return`.

Hint 1: check the first character and subsequent characters. Hint 2: a spelling may pass `isidentifier()` while still being reserved. Hint 3: legal is not the same as appropriate.

### Exercise B — repair and test a parcel calculation

**Level:** Beginner to intermediate | **Objective:** Diagnose multiple independent syntax and naming issues and preserve the requirement.  
**Problem:** A synthetic dispatch script multiplies the number of parcels by the whole-rupee charge per parcel. It prints `Dispatch` and then the subtotal on separate lines. Only nonnegative integer values are in scope; validation and console input are not required.

Intentionally broken starting file (do not run other code in the same process):

```text
class = 4
unit-charge = 15
print("Dispatch)
print(class * unit-charge)
```

Make a written IPO plan and identify each defect. Repair one issue at a time and record the next diagnostic, if any. Use meaningful names and an accurate assumption comment. Do not change the required output labels or replace multiplication with a hard-coded result.

| Input values | Required output lines | Scenario |
|---|---|---|
| 4, 15 | `Dispatch`, `60` | Normal |
| 0, 15 | `Dispatch`, `0` | Zero parcels |
| 2, 0 | `Dispatch`, `0` | Zero charge |
| 1, 9 | `Dispatch`, `9` | Single parcel |

Negative test: preserve one original syntax defect in a separate copy and check for a nonzero exit and no stdout. Then verify the corrected version against all four expected outputs. Hint 1: distinguish a hyphen from an underscore. Hint 2: reserve keywords for grammar. Hint 3: count matching delimiters. Deliver the original broken text, change log, final script, predictions and observed results. Acceptance: all valid cases match, the negative case fails as expected, and you can justify every repair without assistance.

### Exercise C — independent engineering mini-task

**Level:** Intermediate within this lesson | **Objective:** Transfer the naming and diagnostic workflow to a new domain.  
**Problem:** A synthetic data-quality job processes a fixed number of batches, each containing a fixed number of records. Print the total record count as an integer. Use fixed nonnegative integer values in source; all batches have equal size. Do not use loops, collections, imports or functions besides the familiar `print()`.

1. Specify inputs, output and assumptions before coding; sketch IPO and multiplication in pseudocode.
2. Choose two descriptive names and a meaningful result name; add a why-comment only where it communicates an assumption.
3. Predict and test these pairs: `(4, 25)` → `100`, `(0, 25)` → `0`, `(3, 1)` → `3`. Add a case where records per batch is zero.
4. Introduce a reserved keyword in a disposable copy; diagnose it and recover. Introduce an inconsistent name spelling in a separate copy; classify and correct the resulting runtime error.
5. Change one assumption independently: use a different uniform batch size. Record the hand-calculated result before executing. Explain why the multiplication model would no longer suffice if batch sizes differed (do not implement the later collection-processing solution now).

Deliver your plan, source, predicted and actual outputs, failure diagnostics, repairs and a brief explanation. Acceptance: all supplied and learner-designed valid cases match, failures are correctly classified and repaired, and the result is independently explainable. Hint: the underlying algorithm is simple; the challenge is reliable naming, evidence and correction, not adding features.

## 9. Industry application and engineering trade-offs

In a data pipeline, `row_count` and `rejected_row_count` communicate different meanings; a confusing rename may change which result is reported. In ML inference, `latency_ms` versus `timeout_seconds` prevents ambiguity about units. In a risk-review system, comments should explain why a synthetic threshold exists or which rule version is assumed, not expose real customer information. These names and comments improve reviewability but cannot guarantee correctness; requirements and tests are still necessary.

Comments are not a substitute for clear interfaces or names. Overly long names and redundant comments add reading effort; overly short names obscure domain meaning. Choose names proportional to the scope of use. Renaming an internal variable is often low risk when all references and behavior are verified; renaming a public interface requires compatibility analysis, covered later. For these fixed-size exercises the algorithm performs one multiplication and a fixed number of statements. With bounded small integer inputs and bounded output length, resource use is small; Python's arbitrary-size integer operations and output formatting can grow with operand size, so no universal constant-cost claim is made. No benchmark is needed.

## 10. Knowledge assessment and mastery gate

Answer without looking at the lesson or asking AI for solutions:

1. Why is `#` inside a quoted string not a comment? Give a new example.
2. Why is a triple-quoted string not equivalent to a block comment?
3. Explain the ASCII identifier rules and the Unicode qualification.
4. Explain why `class` passes the spelling test but cannot be assigned as a normal name.
5. Explain the difference between hard keywords, soft keywords and built-in names, using one example of each.
6. Is `TotalPrice` invalid Python? Explain the distinction between syntax and style.
7. Why does changing `print` to an integer cause a runtime error rather than a syntax error?
8. What do the file name, line number, caret and final error line tell you? Why might the actual defect be elsewhere?
9. Why can a syntax error stop an earlier print in a script, while a runtime exception might not?
10. How can a program complete successfully but still violate its requirements?
11. What evidence shows that a rename preserved the intended behavior?
12. Give an example of a helpful why-comment and explain how you would prevent it becoming stale.

**Mastery requirements:** Explain all core distinctions in your own words; correctly classify at least the ten required names in Exercise A; complete G1–G4 and the independent exercises with all required normal and boundary results; correctly diagnose and repair the required syntax and runtime failures; explain every line of your final program and reproduce one unseen variation without AI. If any required case fails, record the failure, revisit the owning section, correct the issue and rerun the original and new case. Completion of this file is not completion of the module or stage.

### Evidence record (copy into your personal learning notes)

| Field | Your record |
|---|---|
| Date, OS, launcher and interpreter version | |
| Exercise ID and source filename | |
| Input assumptions and expected output (written before execution) | |
| Actual stdout, diagnostic and exit status | |
| Hypothesis, minimal change and reason | |
| Retest and boundary case result | |
| Independent variation and explanation | |
| AI assistance, if any, and independent verification performed | |
| Remaining gaps / remediation | |

Record actual observations, not the sample expected outputs as if executed. Keep only synthetic evidence, redact private paths if sharing externally, and clean up disposable scratch files you created. If you used AI during guided practice, disclose it and independently perform the required assessment without it.

## 11. Summary and next lesson

Comments communicate intent and assumptions. Identifiers follow lexical and grammatical rules; keywords are reserved or context-sensitive; built-ins can be shadowed but should generally not be. Style makes valid code maintainable. A diagnostic describes a detected problem, while a requirement and meaningful tests establish whether the result is correct. Predict, execute, compare, correct and explain.

Continue with [03 — Variables, Basic Types and None](03-variables-basic-types-and-none.md) only after you have mastered this lesson and the curriculum progression is authorized. That lesson explains objects, name binding, reassignment and dynamic typing in detail. Later console I/O, numerical processing, functions and collections will extend these habits to the interactive expense and temperature calculator and stage-level project repositories.
