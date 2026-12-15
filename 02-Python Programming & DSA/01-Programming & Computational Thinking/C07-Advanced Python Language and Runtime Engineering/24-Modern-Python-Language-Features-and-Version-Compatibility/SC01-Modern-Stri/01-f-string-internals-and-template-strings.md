# 01 — F-string Internals and Template Strings

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC01-Modern-String-Features-and-Deprecation-Awareness  
**Lesson:** 24.01 | Core + Python 3.14 template-string extension

## 1. Purpose and learning contract

A model evaluation service has a numeric accuracy of `0.875`, a model name, and a latency measurement. It must produce a readable summary, preserve numeric data for monitoring, and display potentially untrusted labels in a web page. These are different requirements. Turning every value into a string immediately can lose information needed by downstream consumers. Rendering directly into an interpreted output context can also create security problems.

This lesson teaches how to select a string construction mechanism, reason about when expressions run, inspect the language representation of formatted strings, and design a narrowly scoped renderer. It establishes the feature-availability reasoning needed for Module 24's migration project. It is not a lesson on building an unrestricted templating engine, SQL parser, web framework, or CPython compiler.

By the end, you should independently be able to:

- Explain ordinary strings, `%` formatting, `str.format()`, `format()`, `string.Template`, f-strings and t-strings.
- Predict expression evaluation, conversions, nested format fields, formatting errors and output.
- Explain the object formatting protocol and inspect the AST of a small f-string without executing arbitrary source.
- Distinguish PEP 498, PEP 701 and PEP 750 and their minimum language versions.
- Inspect template segments and interpolation metadata and implement a restricted renderer with meaningful tests.
- Separate human-readable presentation from structured data, validate inputs, choose destination-specific encoding or parameterization, and document compatibility evidence.

### 1.1 Prerequisites and remediation

| Prior curriculum | Required capability | Check before proceeding |
|---|---|---|
| Module 02 — core language and data types | Strings, immutable values, numeric precision | Explain why formatting `0.875` as a percentage does not change the number. |
| Module 04 — functions and scope | Expressions, name resolution, call order, side effects | Predict two consecutive calls to a counter function. |
| Modules 10, 12, 13 — object behavior and callables | Methods, return values, representation protocols | Distinguish `str(obj)` from `repr(obj)`. |
| Modules 06, 09 — exceptions and tests | Error classes, negative tests | Write a test expecting a `ValueError`. |
| Modules 07, 15, 17 — encoding and security | Unicode vs bytes, trust boundaries | Explain why HTML escaping and UTF-8 encoding solve different problems. |
| Modules 08, 11, 16 — environment, contracts, API design | Select a runtime, explain input and output types | Identify the active interpreter and define a function contract. |
| Module 21 — performance | Measurement versus assumption | Explain why one timing run is not a reliable comparison. |

If you cannot answer a check, revise its owning module and repeat the task without AI. Module 24 can be studied before final Module 22 publishing work; storage numbering is not a prerequisite guarantee.

### 1.2 Environment and study sequence

Use a local disposable folder outside the curriculum tree, a terminal, and a trusted Python installation. Common examples target CPython 3.13; t-string examples require a separate Python 3.14 or later environment. Use maintained patch releases for real work. No third-party libraries, credentials, GPU, network access or paid services are required. Linux, macOS and Windows can run the standard-library exercises when their required interpreter and optional standard-library modules are available. The SQLite demonstration requires `sqlite3` support.

Run `python --version` and the following command in each environment (replace `python` with the chosen interpreter executable; on Windows `py -3.13` or `py -3.14` may be available):

```bash
python -c "import sys, platform; print(sys.version); print(sys.implementation.name, platform.system(), platform.machine())"
```

Every runnable Python block is independent unless expressly given a filename and dependency. Copy into a fresh `.py` file and run it with the intended interpreter, without `-O` for demonstrations using assertions. Output comments and stated expected results are prediction targets, not claims of execution on your machine. Never put 3.14-only syntax in a common 3.13 source file. Keep a separate scratch folder for the 3.14 extension. If you cannot obtain 3.14 from an approved distribution, mark that activity blocked rather than substituting a simulated result.

Study in order: representation → formatting → evaluation and parser → structured templates → safe rendering → guided lab → independent exercises → mastery check. Predict before execution, type the example yourself, change one input, test a failure, and record evidence.

## 2. Terminology and mental model

| Term | Meaning |
|---|---|
| Literal | Source notation that constructs a value, such as `"ready"`. An f-string is an expression despite its literal syntax. |
| Expression | Code that evaluates to a value, such as `correct / total`. |
| Interpolation | Inserting or capturing values at designated positions. |
| Replacement field | The brace-delimited portion of an f-string or t-string. |
| Conversion | Selection of a representation, such as `repr(value)`. |
| Format specification | Instructions for presenting a value, such as `.2f`. |
| Rendering | Producing final text (or another output representation) from values and presentation rules. |
| Eager evaluation | Computing an expression when the containing expression is evaluated, not at later rendering time. |
| AST | A tree describing the syntactic structure of source code. |
| Trust boundary | A point at which data from an untrusted source enters a controlled component. |
| Output encoding | In security, representation appropriate to a destination grammar; separately, character encoding converts Unicode text to bytes. |

Consider three representations of the same fact:

```python
accuracy = 0.875
record = {"accuracy": accuracy}  # machine-readable value
message = f"Accuracy: {accuracy:.1%}"  # human-readable value
assert record["accuracy"] == 0.875
assert message == "Accuracy: 87.5%"
```

The display is rounded and includes a percent sign; the original number stays unchanged. Do not parse a display string to recover the original metric. Preserve the numeric value for thresholds, aggregation and serialization.

## 3. Python's string construction mechanisms

### 3.1 One problem, several approaches

```python
from string import Template as DollarTemplate

name = "encoder-v1"
score = 0.875
plain = "Evaluation complete"
concat = "Model: " + name
percent = "Model: %s; score: %.1f%%" % (name, score * 100)
method = "Model: {model}; score: {score:.1%}".format(model=name, score=score)
fstring = f"Model: {name}; score: {score:.1%}"
dollar = DollarTemplate("Model: $model; score: $score").substitute(
    model=name, score=format(score, ".1%")
)
assert percent == method == fstring == dollar == "Model: encoder-v1; score: 87.5%"
assert concat == "Model: encoder-v1"
assert type(plain) is str
```

| Mechanism | Result | When useful | Trade-off |
|---|---|---|---|
| Ordinary literal / concatenation | `str` | Static text, simple combination | Concatenating non-strings needs conversion. |
| `%` operator | `str` | Existing code, logging message arguments | Positional placeholders and tuple/mapping rules can be awkward. |
| `str.format()` | `str` | Reusable trusted format patterns | Field lookup is not arbitrary expression evaluation; dynamic patterns still require trust. |
| `format(value, spec)` | `str` | Format a single value with a separately chosen spec | Spec is interpreted by the value's type. |
| `f"..."` | `str` | Readable developer-authored expressions | Immediate rendering loses original object metadata. |
| `string.Template` | Template object, then `str` on substitution | Simple named placeholders in runtime text | No built-in numeric format mini-language; missing keys require policy. |
| `t"..."` | `string.templatelib.Template` | Structured custom processing | Python 3.14+ and explicit rendering contract needed. |

The two Template classes are unrelated APIs; use explicit aliases when both are imported. A runtime string containing braces is data, not a new Python f-string. Do not build Python code with user input and run it to obtain interpolation.

## 4. F-string syntax from first principles

Introduced in Python 3.6 (PEP 498), f-strings use `f` or `F` before the quote. Single, double, and triple-quoted forms are available; `rf`/`fr` affect literal escape processing, not the semantics of the embedded Python expression.

```text
f"Model={name!r:>14}"
  literal: Model=
  replacement field: {name!r:>14}

{name!r:>14}
  name   -> expression
  !r     -> conversion to repr
  :>14   -> right alignment, minimum width 14
```

Conceptual field form: `{expression[=][!conversion][:format_spec]}`. Square brackets in this notation mean optional, not literal Python characters. A field requires an expression; an empty `{}` is not valid f-string syntax.

```python
name = "small"
values = [2, 4, 6]
assert f"{name.upper()}" == "SMALL"
assert f"{values[1] + 3}" == "7"
assert f"{'high' if values[0] > 3 else 'low'}" == "low"
assert f"{{model}} = {name}" == "{model} = small"
assert rf"logs\{name}" == "logs\\small"
assert f"{(lambda n: n + 1)(2)}" == "3"
assert f"{(n := 8)}" == "8"
assert n == 8
```

Double braces `{{` and `}}` outside replacement expressions produce literal braces. A dictionary inside a field is an expression, not brace escaping. Parenthesize lambdas and assignment expressions in fields so their colon does not conflict with formatting syntax. Backslashes do not replace doubled braces. F-strings cannot be combined with the `b` or `u` prefix. An f-string is not a docstring, even when it has no fields.

### 4.1 Debug expression syntax (Python 3.8+)

```python
count = 12
assert f"{count=}" == "count=12"
assert f"{count = }" == "count = 12"
assert f"{count=:.2f}" == "count=12.00"
name = "Ada"
assert f"{name=}" == "name='Ada'"
assert f"{name=!s}" == "name=Ada"
```

The debug form adds expression text and the equals sign to the output; without a format spec or explicit conversion it uses `repr`. It preserves relevant whitespace. Never apply it indiscriminately to credentials, request headers, prompts, or private records.

## 5. Conversion and the object formatting protocol

### 5.1 Conversion flags

| Flag | Operation | Purpose |
|---|---|---|
| none | Format the original value | Respect type-specific formatting. |
| `!s` | `str(value)` then format the resulting string | Human-readable representation. |
| `!r` | `repr(value)` then format the resulting string | Diagnostic representation. |
| `!a` | `ascii(value)` then format the resulting string | Diagnostic representation with non-ASCII characters escaped. |

```python
name = "café"
assert f"{name!s}" == "café"
assert f"{name!r}" == "'café'"
assert f"{name!a}" == "'caf\\xe9'"
assert f"{name!r:>8}" == "  'café'"
```

`repr` is not necessarily valid reconstructible Python source. None of these conversions provides contextual HTML, SQL, shell or JSON security. A conversion may change the type that receives the format specification; `f"{3.14!s:.2f}"` is invalid at runtime because the converted value is a string, not a float.

### 5.2 `__format__` dispatch

`format(value, spec)` dispatches through the value's type's `__format__` special method. The method must return `str`. The empty spec is often equivalent to `str(value)`, but custom types can choose behavior. `object.__format__` rejects nonempty specifications unless the type provides an appropriate override.

```python
class Latency:
    def __init__(self, ms):
        self.ms = ms

    def __str__(self):
        return f"{self.ms} ms"

    def __repr__(self):
        return f"Latency({self.ms!r})"

    def __format__(self, spec):
        if spec == "":
            return str(self)
        if spec == "seconds":
            return f"{self.ms / 1000:.3f} s"
        raise ValueError("unsupported latency format")

latency = Latency(125)
assert f"{latency}" == "125 ms"
assert f"{latency!r}" == "Latency(125)"
assert f"{latency:seconds}" == format(latency, "seconds") == "0.125 s"
try:
    format(latency, "unknown")
except ValueError:
    pass
else:
    raise AssertionError("unknown spec accepted")
```

Walkthrough: the object stores milliseconds; the custom protocol chooses a presentation unit; division converts 125 ms to 0.125 seconds; the inner float formatter produces three decimal places. The object's state has not changed. `!s` or `!r` would bypass the original object's custom formatting by first producing a string.

Custom representation methods, properties and formatting hooks can execute Python code and raise exceptions. A renderer accepting arbitrary objects cannot assume these operations are pure or harmless. Restrict types at sensitive boundaries.

## 6. Format-specification mini-language

Built-in types use a conventional specification language. The common 3.13 subset is:

```text
[[fill]align][sign][z][#][0][width][grouping][.precision][type]
```

This is an instructional subset, not a universal grammar for custom objects or newer releases. `z` was added in 3.11 for supported floating-point presentation, `#` requests alternate form, and zero padding has type-specific behavior. Width is a minimum, not a maximum. String precision limits displayed code points, not terminal display columns or grapheme clusters. For floats, `.2f` means two digits after the decimal point, whereas `.2g` uses significant digits. Grouping and valid presentation types depend on the receiving type.

```python
assert f"{'AI':<5}" == "AI   "
assert f"{'AI':>5}" == "   AI"
assert f"{'AI':*^6}" == "**AI**"
assert f"{42:05d}" == "00042"
assert f"{-42:06d}" == "-00042"
assert f"{42:+d}" == "+42"
assert f"{1234567:,d}" == "1,234,567"
assert f"{255:#06x}" == "0x00ff"
assert f"{10:b}" == "1010"
assert f"{3.14159:.2f}" == "3.14"
assert f"{0.875:.1%}" == "87.5%"
assert f"{1200.0:.1e}" == "1.2e+03"
assert f"{1234.0:.2g}" == "1.2e+03"
assert f"{'encoder':.3s}" == "enc"
assert f"{-0.001:z.2f}" == "0.00"
assert f"{'long':2}" == "long"
```

| Spec | Interpretation |
|---|---|
| `<`, `>`, `^`, `=` | Align left, right, center, or after numeric sign (numeric `=` alignment). |
| `+`, `-`, space | Numeric sign policy. |
| `,`, `_` | Supported digit-grouping styles. |
| `d`, `b`, `o`, `x`, `X` | Decimal, binary, octal, lowercase/uppercase hexadecimal integers. |
| `f`, `e`, `g`, `%` | Fixed-point, exponential, general, percentage presentation. |
| `s` | String presentation. |
| `n` | Locale-aware numeric presentation; avoid for stable machine protocols. |

For a percentage, the conceptual computation is 0.875 × 100 = 87.5, followed by formatting and appending `%`. Formatting is not a change to numeric storage. Binary floating-point can lead to surprising rounding, e.g. `format(2.675, '.2f')` gives `2.67` on the usual binary64 float representation. Use `Decimal` with an explicit rounding policy when exact decimal business rules matter; Module 02 owns numeric precision in detail.

### 6.1 Nested replacement fields

```python
value, width, precision = 12.3456, 8, 2
assert f"{value:{width}.{precision}f}" == "   12.35"
assert format(value, f"{width}.{precision}f") == "   12.35"
```

Trace: `value` is evaluated, `width` and `precision` supply the nested values, the resolved specification is `8.2f`, and formatting yields a minimum-width eight-character string. Nested fields inside a format specification may themselves contain conversion and a spec, but not deeper nested replacement fields. Keep specifications simple. Validate any configurable width and precision before formatting to prevent enormous allocations.

```python
def bounded_number(value, width, precision):
    if type(width) is not int or not 1 <= width <= 40:
        raise ValueError("width must be 1..40")
    if type(precision) is not int or not 0 <= precision <= 6:
        raise ValueError("precision must be 0..6")
    if type(value) not in (int, float) or not -1_000_000 <= value <= 1_000_000:
        raise ValueError("value outside display contract")
    return f"{value:{width}.{precision}f}"

assert bounded_number(12.3456, 8, 2) == "   12.35"
```

## 7. Evaluation behavior and internals

### 7.1 Runtime scope and order

An f-string evaluates in the surrounding lexical context. It is not a format engine that searches a supplied dictionary for arbitrary names. Repeated expressions run repeatedly; storing a rendered string does not defer or repeat evaluation.

```python
calls = []

def take(label, value):
    calls.append(label)
    return value

message = f"{take('value', 3.5):.{take('precision', 1)}f}|{take('tail', 9)}"
assert message == "3.5|9"
assert calls == ["value", "precision", "tail"]
name = "first"
old = f"{name}"
name = "second"
assert old == "first"
assert f"{name}" == "second"
```

A replacement expression raising an exception interrupts normal evaluation; later fields do not run. Earlier side effects are not rolled back. Keep expensive or side-effecting work outside presentation expressions when possible.

```python
calls = []

def fail():
    calls.append("fail")
    raise ValueError("synthetic failure")

def later():
    calls.append("later")
    return 1

try:
    f"{fail()} {later()}"
except ValueError:
    pass
else:
    raise AssertionError("expected failure")
assert calls == ["fail"]
```

### 7.2 Parsing, AST and compilation awareness

```text
Source text containing f"score={score:.1%}"
    -> tokenizer + parser (version-dependent grammar)
    -> AST (literal text + expression + format spec)
    -> compiled executable representation (CPython code object)
    -> runtime expression evaluation and nested-spec resolution
    -> conversion, if specified, and formatting protocol
    -> final str
```

The diagram is conceptual; it is not a claim about a fixed opcode sequence or object allocation count. CPython's public `ast` representation lets you inspect syntax separately from execution. The `JoinedStr` node represents joined components, `Constant` represents literal text, and `FormattedValue` represents the embedded expression and formatting metadata.

```python
import ast

source = 'f"score={score:.1%}"'
tree = ast.parse(source, mode="eval")
assert isinstance(tree.body, ast.JoinedStr)
literal, field = tree.body.values
assert isinstance(literal, ast.Constant) and literal.value == "score="
assert isinstance(field, ast.FormattedValue)
assert isinstance(field.value, ast.Name) and field.value.id == "score"
assert field.conversion == -1  # no explicit conversion
assert isinstance(field.format_spec, ast.JoinedStr)
assert field.format_spec.values[0].value == ".1%"
print(ast.dump(tree, indent=2))
code = compile(source, "<lesson>", "eval")
assert code.co_name == "<module>"
```

`ast.parse` accepts source and returns a tree or raises syntax-related errors. `compile` produces a code object here; neither call evaluates the expression in this example. The public AST schema can change across releases; the assertions are scoped to the baseline. Do not execute arbitrary source merely because parsing succeeds. Module 26 covers AST manipulation; Module 27 covers bytecode and interpreter dispatch.

### 7.3 PEP 701 and version-specific grammar

PEP 498 introduced f-strings in 3.6. PEP 701 formalized their grammar in 3.12, integrating the feature more directly into parsing and removing earlier restrictions on matching quote styles, backslashes and comments inside replacement expressions. It does not make previously invalid arbitrary expressions valid.

```python
# Python 3.12+; run as its own file.
record = {"score": 7}
assert f"{record["score"]}" == "7"
assert f"{'\n'.join(['a', 'b'])}" == "a\nb"
assert f"""{record['score']  # an embedded comment
}""" == "7"
```

An older-compatible rewrite of quote reuse and embedded backslash:

```python
record = {"score": 7}
joined = "\n".join(["a", "b"])
assert f"{record['score']}" == "7"
assert f"{joined}" == "a\nb"
```

### 7.4 Feature introduction versus tested compatibility

| Feature | Minimum release | Reasoning |
|---|---|---|
| f-string expressions | 3.6 | PEP 498 |
| f-string debug `=` | 3.8 | Added in that release |
| `string.Template.is_valid()` and `.get_identifiers()` | 3.11 | Standard-library APIs |
| Same-quote reuse, embedded backslashes and comments in f-strings | 3.12 | PEP 701 |
| t-string literals and `string.templatelib` | 3.14 | PEP 750 |

These are feature-introduction facts, not a list of upstream-supported releases or verified application configurations. A runtime `if` cannot protect syntax that the parser rejects before the branch runs. Do not claim compatibility with an older version merely because a modern interpreter accepts a rewrite. The full release and testing matrices belong to 24.03–24.05.

## 8. Runtime substitution with `string.Template`

This earlier standard-library mechanism (introduced in Python 2.4, PEP 292) receives a normal string and uses `$identifier` or `${identifier}` placeholders. `$$` produces a literal dollar. It accepts a mapping or keyword values; keywords take precedence on duplicates. Unlike f-strings, placeholders do not evaluate Python expressions.

```python
from string import Template as DollarTemplate

template = DollarTemplate("$model: ${score}% — $$ report")
assert template.is_valid()
assert template.get_identifiers() == ["model", "score"]
assert template.substitute({"model": "v1", "score": 80}, score=90) == "v1: 90% — $ report"
assert template.safe_substitute(model="v1") == "v1: ${score}% — $ report"
assert not DollarTemplate("broken $").is_valid()
for pattern, values, error in [
    ("$missing", {}, KeyError),
    ("broken $", {}, ValueError),
]:
    try:
        DollarTemplate(pattern).substitute(values)
    except error:
        pass
    else:
        raise AssertionError("expected substitution failure")
```

`substitute()` returns a string and reports missing keys or malformed placeholders. `safe_substitute()` can leave missing or invalid placeholders in the result; its name does not imply security. `is_valid()` and `get_identifiers()` are available from 3.11. For configurable patterns, bound the pattern length, allow only required identifiers, use a plain mapping with approved data and decide whether missing fields are errors. Do not pass secrets, arbitrary objects, or a broad application namespace to a user-controlled template. `str.format` allows field attribute/index traversal; do not accept arbitrary format patterns over privileged objects.

## 9. Modern template-string literals (Python 3.14+)

### 9.1 Why a second literal mechanism?

PEP 750 introduces t-strings with a `t` or `T` prefix, including raw `rt`/`tr` variants. Their result is a `string.templatelib.Template`, not `str`. The expressions run at construction time; the resulting template retains literal text and interpolated values plus metadata for a separate processor. This is useful when a renderer must distinguish developer-authored text from data, or preserve structured values alongside presentation.

```text
f-string:  literal text + expression -> evaluated value -> format -> str

t-string:  literal text + expression -> evaluated value -> Template
                                                          |
                                         explicit renderer or transformer
                                                          |
                                           output (str or other contract)
```

**All Python blocks in Sections 9–10 that use `t` literals or `string.templatelib` require Python 3.14+.** Keep them out of the common source and run them only in that environment.

```python
from string.templatelib import Template, Interpolation

model = "encoder-v1"
score = 0.875
template = t"Model={model!r}; score={score:.1%}"
assert type(template) is Template
assert template.strings == ("Model=", "; score=", "")
assert template.values == ("encoder-v1", 0.875)
first, second = template.interpolations
assert isinstance(first, Interpolation)
assert (first.value, first.expression, first.conversion, first.format_spec) == (
    "encoder-v1", "model", "r", ""
)
assert (second.value, second.expression, second.conversion, second.format_spec) == (
    0.875, "score", None, ".1%"
)
```

| API | Meaning |
|---|---|
| `template.strings` | Tuple of literal segments, including empty segments. |
| `template.interpolations` | Tuple of interpolation objects, in source order. |
| `template.values` | Tuple of evaluated values, aligned with interpolations. |
| `item.value` | Evaluated object, not necessarily a string. |
| `item.expression` | Source expression text for literal-created objects; manually constructed metadata may be arbitrary. |
| `item.conversion` | `None`, `'s'`, `'r'` or `'a'`; a rendering instruction, not applied automatically. |
| `item.format_spec` | Resolved specification string; may be interpreted by a custom renderer. |

Invariant: `len(strings) == len(interpolations) + 1`; `len(values) == len(interpolations)`. An empty template still has a single empty string. Iterating a template yields nonempty literal strings interleaved with interpolation objects; it skips empty literal segments. Use the tuple attributes when positions matter.

```python
from string.templatelib import Template, Interpolation

x, y = "A", "B"
template = t"{x}{y}"
assert template.strings == ("", "", "")
assert all(isinstance(part, Interpolation) for part in template)
assert t"".strings == ("",)
assert t"".values == ()
manual = Template("label=", Interpolation("A", "label"))
assert manual.values == ("A",)
combined = t"left " + t"{x}"
assert combined.strings == ("left ", "")
```

`Template(*parts)` accepts strings and `Interpolation` objects and normalizes adjacent text; `Interpolation(value, expression, conversion=None, format_spec='')` constructs a record. Template and interpolation attributes are read-only, but referenced values may be mutable. Do not infer deep immutability. Templates can concatenate with other templates, not ordinary `str` via `+`. There is no automatic rendering to the desired text via `str(template)`; representation is not a rendering contract. Compare relevant attributes rather than assuming structural equality.

### 9.2 Evaluation, nested formatting and debug fields

```python
calls = []

def capture():
    calls.append("called")
    return 12.345

precision = 2
template = t"{capture():.{precision}f}"
assert calls == ["called"]
assert template.values == (12.345,)
assert template.interpolations[0].format_spec == ".2f"
precision = 4
assert template.interpolations[0].format_spec == ".2f"
name = "Ada"
debug = t"{name=}"
assert debug.strings == ("name=", "")
assert debug.interpolations[0].conversion == "r"
assert debug.values == ("Ada",)
items = [1]
saved = t"{items}"
items.append(2)
assert saved.values[0] == [1, 2]
```

Nested format fields are evaluated when the t-string is built. The resolved spec is retained, but the outer interpolation's conversion and formatting are left to the processor. Expressions are not reevaluated from `item.expression`; metadata can help diagnostics, not grant authority. The mutable-list example shows why a captured reference is not a frozen snapshot. For background logging or cross-request processing, convert to approved immutable data if snapshot semantics are required.

## 10. Restricted custom rendering (3.14+)

### 10.1 Design before implementation

Build a narrow plain-text processor for a trusted template authored by application code, with primitive values only. Allow bounded text, finite numeric values, selected conversions and fixed format specs. Reject all other instructions. This is deliberately not a general f-string emulator and does not make output safe for HTML or SQL.

```text
trusted template + validated primitive values
    -> check structure, allowed spec and conversion
    -> convert selected value
    -> format value according to contract
    -> join text segments -> plain text
```

Save as `render314.py` in the separate 3.14 scratch directory:

```python
from math import isfinite
from string.templatelib import Template, convert


def render(template: Template) -> str:
    if type(template) is not Template:
        raise TypeError("expected Template")
    if len(template.interpolations) > 16 or sum(map(len, template.strings)) > 1024:
        raise ValueError("template exceeds limits")
    parts = [template.strings[0]]
    for item, tail in zip(template.interpolations, template.strings[1:]):
        value, conversion, spec = item.value, item.conversion, item.format_spec
        if type(value) is str:
            if len(value) > 120 or (value != "" and not value.isprintable()):
                raise ValueError("invalid display text")
            if conversion not in (None, "s", "r") or spec not in ("", ">12"):
                raise ValueError("unsupported text rendering")
        elif type(value) in (int, float):
            if not -1_000_000 <= value <= 1_000_000 or not isfinite(value):
                raise ValueError("invalid numeric value")
            if conversion is not None or spec not in ("", ".2f", ".1%"):
                raise ValueError("unsupported numeric rendering")
        else:
            raise TypeError("unsupported value type")
        converted = convert(value, conversion)
        parts.extend((format(converted, spec), tail))
    return "".join(parts)


if __name__ == "__main__":
    model, accuracy = "encoder-v1", 0.875
    assert render(t"{model}: {accuracy:.1%}") == f"{model}: {accuracy:.1%}"
    print(render(t"{model}: {accuracy:.1%}"))
```

`convert(value, conversion)` implements the standard conversion flags (and returns the original object when conversion is `None`). Here the allowlist intentionally excludes `!a` and arbitrary numeric conversion. Reject unsupported features before invoking conversion or formatting. Exact built-in type checks avoid custom representation hooks on interpolated objects. The literal text is assumed trusted, not sanitized. Printable strings may contain markup or visually misleading text; this display policy is not a comprehensive Unicode or security policy. Formatting is bounded by limited specs, values, text length and field count. Validation cannot undo expression side effects already performed during template construction. Do not construct a template from hostile Python source.

Save as `test_render314.py` alongside the implementation:

```python
import unittest
from render314 import render


class RendererTests(unittest.TestCase):
    def test_equivalence(self):
        model, score = "encoder", 0.875
        self.assertEqual(render(t"{model}: {score:.1%}"), f"{model}: {score:.1%}")

    def test_empty_and_adjacent(self):
        self.assertEqual(render(t""), "")
        self.assertEqual(render(t"{'A'}{'B'}"), "AB")
        self.assertEqual(render(t"{''}"), "")

    def test_reject_spec_and_conversion(self):
        for value in (t"{3:1000000d}", t"{3!r}", t"{'A'!a}"):
            with self.subTest(value=value), self.assertRaises(ValueError):
                render(value)

    def test_reject_invalid_values(self):
        for value in (t"{True}", t"{object()}"):
            with self.assertRaises(TypeError):
                render(value)
        for value in (t"{float('nan')}", t"{float('inf')}", t"{'a' * 121}", t"{'a\nb'}"):
            with self.assertRaises(ValueError):
                render(value)

    def test_limits_and_literal_data(self):
        self.assertEqual(render(t"{'<' + 'tag>'}"), "<tag>")  # plain text only
        self.assertEqual(render(t"{1}"), "1")
        large = t"{1}"
        for _ in range(16):
            large += t"{1}"
        with self.assertRaises(ValueError):
            render(large)
        with self.assertRaises(TypeError):
            render("not a template")


if __name__ == "__main__":
    unittest.main()
```

Run `python render314.py` then `python -m unittest -v test_render314`. Expected: all five test methods pass. If your interpreter is 3.13, these files will not parse; do not move them into a supported 3.13 package or run its `compileall` over this folder. Do not replace a t-string with a mock and report that the language feature passed.

## 11. Security: choose the destination before choosing the renderer

Input validation answers whether a value is permitted by the application contract. Contextual escaping or parameterization prevents data from being interpreted as part of a destination's syntax. Character encoding, such as UTF-8, converts text to bytes. These are distinct steps; do not substitute one for another.

| Destination | Correct approach | Avoid |
|---|---|---|
| Plain display | Bound lengths, validate business constraints and control characters | Treating `repr` as sanitization |
| HTML text node | Escape dynamic text with `html.escape`; keep markup developer-authored | Treating a generic renderer as an HTML security policy |
| SQL values | Driver parameter binding; allowlist identifiers if dynamic identifiers are necessary | Interpolation into SQL source |
| Process arguments | Trusted executable and argument list with `shell=False`; validate arguments and option semantics | Building shell programs from data |
| JSON | `json.dumps` on validated structured values | Hand-building JSON with braces and quotes |
| Logs | Structured fields, redaction, length and record-boundary controls | Logging secrets or arbitrary newlines |
| LLM prompts | Keep roles, tools and trust boundaries explicit; validate tool requests independently | Assuming string escaping prevents prompt injection |

### 11.1 HTML and bytes

```python
from html import escape

label = '<tag>&"'
html = f"<p>{escape(label, quote=True)}</p>"
assert html == "<p>&lt;tag&gt;&amp;&quot;</p>"
wire = html.encode("utf-8")
assert wire.decode("utf-8") == html
```

This example is restricted to a known HTML text-node position. It does not implement an HTML sanitizer, JavaScript escaping, CSS escaping or URL validation. Use a vetted context-aware templating system for arbitrary markup and complex contexts. Escaping both literal markup and dynamic content indiscriminately would destroy the intended markup; escaping only dynamic values is safe only when the surrounding context is understood and controlled.

An equivalent narrow 3.14 exercise can require exactly the developer-authored literal segments `('<p>', '</p>')`, one exact `str` value, no conversion and empty spec, and then escape the value. Such a processor is a fixed text-node renderer, not a general HTML template parser. The t-string itself supplies no automatic escaping.

### 11.2 SQL parameterization and JSON serialization

```python
import json
import sqlite3
from contextlib import closing

label = "O'Reilly"
with closing(sqlite3.connect(":memory:")) as conn:
    conn.execute("CREATE TABLE models (name TEXT)")
    conn.execute("INSERT INTO models VALUES (?)", (label,))
    result = conn.execute("SELECT name FROM models WHERE name = ?", (label,)).fetchone()
    assert result == (label,)
record = {"model": label, "accuracy": 0.875}
assert json.loads(json.dumps(record, ensure_ascii=False, allow_nan=False)) == record
```

The SQL text is fixed and the driver receives values separately. The tuple `(label,)` has one element; `(label)` is just a string. SQL placeholders bind values, not arbitrary table or column syntax. The in-memory connection is closed; no external database is accessed. JSON is serialized with an appropriate library rather than manually assembled. Real database and serialization contracts are taught in Modules 07 and 14.

### 11.3 Error diagnosis and defensive decisions

| Symptom | Investigation | Corrective action |
|---|---|---|
| `SyntaxError` before execution | Check Python version, quote style, braces, unsupported syntax | Rewrite common source or isolate new syntax. |
| `NameError` | Check lexical scope and name binding | Supply the intended variable before rendering. |
| `ValueError` for formatting | Inspect type and spec; conversion may have changed type | Choose a valid spec or reject unsupported input. |
| `TypeError` | Check object protocol and expected return type | Validate supported types; fix custom formatting contract. |
| `KeyError` in dollar substitution | Check required identifiers and mapping | Fail clearly or intentionally define missing-key behavior. |
| Unexpanded `$name` | Inspect `safe_substitute` policy | Do not silently accept incomplete mandatory output. |
| Template printed as representation | Check `type()` and explicit renderer | Choose and invoke a renderer. |
| Wrong formatted number | Check stored value, rounding, locale and precision | Keep raw numeric data; apply explicit presentation policy. |
| Unsafe markup or broken log records | Inspect destination grammar and trust boundary | Escape at the correct boundary or use structured output. |
| Memory pressure | Check field count, string length, format width and precision | Enforce limits before rendering; reject rather than truncate silently. |

## 12. Performance, memory and maintainability

F-strings are often a good default for short developer-authored text. Do not claim they always outperform other mechanisms. A t-string keeps interpolation records and references alive until the template is released; a subsequent renderer may allocate additional strings. A f-string immediately produces the final text and normally does not retain the original values as interpolation metadata. Both may execute expensive expressions and custom formatting hooks. A string built inside a disabled logging call still incurs eager f-string work. Logging with a format pattern and separate arguments can defer message formatting when the log is disabled, but argument expressions themselves still execute.

Let `k` be the number of fields, `L` the final text length, and `C_i` the cost of computing and formatting field `i`. Under a straightforward bounded implementation using a list of parts followed by one join, the rendering work is approximately O(k + L + sum(C_i)), with O(k + L) extra space for parts and output (excluding object-specific intermediate allocations). This is an algorithmic model for the lesson renderer, not a universal CPython implementation guarantee. A template stores O(k) interpolation metadata plus literal text, expression/spec text and references; it may keep arbitrarily large referenced objects alive. Repeated concatenation in loops can cause repeated copying; use a list plus join or a suitable streaming writer for large bounded outputs. Do not infer exact memory bytes from this model.

### 12.1 Controlled benchmark

```python
from string import Template
from timeit import repeat
from statistics import median

name, score = "encoder", 0.875
pattern = "{}: {:.1%}"
dollar = Template("$name: $score")


def using_f():
    return f"{name}: {score:.1%}"


def using_format():
    return pattern.format(name, score)


def using_dollar():
    return dollar.substitute(name=name, score=format(score, ".1%"))


methods = [using_f, using_format, using_dollar]
assert all(fn() == "encoder: 87.5%" for fn in methods)
for fn in methods:
    samples = repeat(fn, number=10_000, repeat=5)
    print(fn.__name__, "median seconds per 10k:", median(samples), "samples:", samples)
```

Predict whether repeated runtime placeholder lookup adds work. Record all five measured samples, Python version, implementation, OS/architecture, and the median. The trusted format patterns are created outside the timed functions; all methods produce the same output and include numeric formatting. The benchmark compares these particular functions, not every possible formatting workload. Do not time a t-string's construction alone against a fully rendered f-string; compare construction plus rendering when you need final text. Stop if a run becomes unexpectedly slow; no increased allocation sizes are required. Module 21 owns detailed benchmarking and profiling methodology.

## 13. Guided practical lab — model evaluation summary (3.13 baseline)

**Difficulty:** Intermediate. **Purpose:** Implement a bounded display formatter with an explicit data contract and negative tests. **Requirements:** prior sections, standard library, fresh interpreter, synthetic data only. **Scope:** no ML training or real model data. Store two files in your scratch folder. This exercise transfers to the Module 24 migration project by establishing a common source baseline that a future renderer must preserve.

### 13.1 Contract and design

`summary(label, accuracy, latency_ms) -> str` accepts exact built-in strings and finite exact built-in ints/floats for metrics. Label: 1–40 printable characters (including literal braces and angle brackets); accuracy: [0, 1]; latency: [0, 60000] milliseconds. `bool` is rejected even though it is an int subclass. Reject type errors with `TypeError`, domain/length errors with `ValueError`. Output is a single plain-text line with percentage to one decimal and latency to two decimals. Data is not modified. Angle brackets are allowed in plain text; HTML is a separate destination. This is a narrow instructional contract, not a full internationalized display policy.

```text
synthetic record -> type/range/length validation
                 -> f-string formatting -> display string
                 -> original record remains numeric for analytics
```

Save as `model_summary.py`:

```python
from math import isfinite


def summary(label: str, accuracy: float, latency_ms: float) -> str:
    if type(label) is not str:
        raise TypeError("label must be str")
    if not 1 <= len(label) <= 40 or not label.isprintable():
        raise ValueError("invalid label")
    for name, value, maximum in (
        ("accuracy", accuracy, 1), ("latency_ms", latency_ms, 60_000)
    ):
        if type(value) not in (int, float):
            raise TypeError(f"{name} must be numeric")
        if not 0 <= value <= maximum or not isfinite(value):
            raise ValueError(f"{name} outside allowed range")
    return f"{label}: accuracy={accuracy:.1%}, latency={latency_ms:.2f} ms"


if __name__ == "__main__":
    print(summary("encoder-v1", 0.875, 12.345))
```

Walkthrough: validate exact types before calling numeric or text methods; bound numeric values before `isfinite` so an enormous integer cannot trigger an unnecessary float conversion; format only after all fields are accepted. The type annotations are documentation for static tools, not enforcement; runtime checks provide the boundary. No secrets are interpolated into errors. The given latency `12.345` is represented as a binary float and typically displays as `12.35` on the baseline; do not use that tie-like value as a portable decimal-policy assertion.

Save as `test_model_summary.py`:

```python
import unittest
from model_summary import summary


class SummaryTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(summary("v1", 0.875, 12.5), "v1: accuracy=87.5%, latency=12.50 ms")

    def test_boundaries(self):
        self.assertEqual(summary("x", 0, 0), "x: accuracy=0.0%, latency=0.00 ms")
        self.assertEqual(summary("x" * 40, 1, 60000), "x" * 40 + ": accuracy=100.0%, latency=60000.00 ms")

    def test_braces_and_markup_are_data(self):
        self.assertEqual(summary("{x}<tag>", 1, 1), "{x}<tag>: accuracy=100.0%, latency=1.00 ms")

    def test_invalid_labels(self):
        for label in ("", "x" * 41, "a\nb"):
            with self.subTest(label=label), self.assertRaises(ValueError):
                summary(label, 1, 1)
        with self.assertRaises(TypeError):
            summary(1, 1, 1)

    def test_invalid_metrics(self):
        for value in (-0.1, 1.1, float("nan"), float("inf"), 10**1000):
            with self.subTest(value_type=type(value)), self.assertRaises(ValueError):
                summary("x", value, 1)
        for value in (-1, 60001, float("-inf")):
            with self.assertRaises(ValueError):
                summary("x", 1, value)
        for value in (True, "1", None):
            with self.assertRaises(TypeError):
                summary("x", value, 1)
            with self.assertRaises(TypeError):
                summary("x", 1, value)

    def test_original_record(self):
        record = {"label": "x", "accuracy": 0.875, "latency_ms": 1.25}
        before = record.copy()
        summary(**record)
        self.assertEqual(record, before)
        self.assertIs(type(record["accuracy"]), float)


if __name__ == "__main__":
    unittest.main()
```

Run:

```bash
python model_summary.py
python -m unittest -v test_model_summary
```

Expected: six test methods pass. Predict each outcome first. The boundary values were chosen separately from the implementation. After the initial green run, deliberately change `.1%` to `.2%` in a disposable copy; the exact-output tests should fail. Restore the original and rerun. If they do not fail, investigate test discovery and interpreter path before changing expectations. Add a new test of your own for a Unicode label. Do not modify tests merely to accommodate a defect.

**Acceptance:** exact specified output, correct exception classes, preserved data, repeatable tests, observed red/green mutation check, explanation of why display is not safe HTML, and a recorded baseline version. Cleanup: remove only the scratch files you created when no longer needed.

## 14. Independent practical exercises

Do these without AI-generated solutions. Use the setup from Section 1.2; all common tasks require CPython 3.13 or a compatible actual interpreter, standard library only, and synthetic inputs. The 3.14 task is isolated. No task requires external data or credentials. For each, save code, independent tests, predicted and actual outputs, commands, environment, and a short design rationale. Use a fresh process, limit strings to 1024 characters except explicitly smaller limits, avoid unbounded width/precision, and stop on an unexpected resource spike. All sample outcomes below are requirements, not pre-executed learner results.

### Exercise A — Formatting and scope trace (foundation)

**Objective:** distinguish conversion from presentation and explain evaluation order. Prerequisites: Sections 4–7. Write `display_score(name, score, width, precision)` for exact printable nonempty string labels up to 40 characters, finite score in [0,1], exact integer width 1–30 and precision 0–4. Return label, colon, space and a right-aligned formatted percentage. Reject invalid types/ranges explicitly, including booleans and NaN. Use nested fields and no arbitrary format pattern. Separately trace three calls with an append-only synthetic list; show that a failing second expression prevents a third call. Hint 1: calculate the format specification first on paper. Hint 2: use `{score:{width}.{precision}%}`. Verify `display_score('v', .875, 8, 1)` returns `v:    87.5%` (three padding spaces plus the separator space). Test minimum/maximum valid width and precision, invalid width and repeated expression calls. Acceptance: all contracts and predicted trace match actual evidence; explain the effect of `!s` on numeric formatting.

### Exercise B — Configurable dollar templates (intermediate)

**Objective:** separate runtime configuration from source syntax. Prerequisites: Section 8. Implement `render_notice(pattern, model, status)` with pattern length 1–200, exact strings, values up to 40 printable characters, and exactly the allowed identifier set `{'model','status'}` (both required, no others). `$$` may be used. Reject malformed patterns and unknown/missing fields with `ValueError`, wrong types with `TypeError`. Do not use `eval`, `exec` or object traversal. Expected `'$model: $status ($$)'`, `'v1'`, `'ready'` → `v1: ready ($)`. Test escaped dollars, repeated fields, malformed `$`, missing required identifier, unexpected identifier, empty pattern and overlength data. Hint 1: validate the pattern before substitution. Hint 2: `is_valid()` and `get_identifiers()` can check the schema. Acceptance: strict substitution and negative tests; explain why `safe_substitute` is unsuitable for mandatory fields.

### Exercise C — Grammar compatibility lab (intermediate)

**Objective:** differentiate parser rejection from runtime errors. Prerequisites: Section 7. Use fixed source snippets only: a common f-string, same-quote f-string, a malformed replacement field, and a t-string. Write a small checker using `compile(source, '<lesson>', 'eval')` with `SyntaxError` capture; never execute the code objects. Record acceptance/rejection on actual available 3.13 and 3.14 interpreters; optionally include a 3.11 interpreter if independently available. Expected: 3.13 accepts common and same-quote cases, rejects malformed and t-string; 3.14 accepts t-string; 3.11 rejects same-quote reuse. Record unavailable environments as blocked. Hint: store the snippets as ordinary strings, not as incompatible source syntax. Acceptance: actual results and a table with separate documented expectations; explain why a same-file runtime guard cannot repair grammar rejection. Detailed syntax matrices are owned by 24.04.

### Exercise D — Restricted HTML text-node processor (advanced extension, 3.14+)

**Objective:** preserve structured values until a context-specific renderer processes them. Prerequisites: Sections 9–11. Implement `render_paragraph(template)` that accepts exactly `string.templatelib.Template`, exactly `('<p>', '</p>')` literal segments, one interpolation, an exact string value up to 120 characters, no conversion and empty format spec. Wrong template/value types raise `TypeError`; wrong structure, length or metadata raise `ValueError`. Return `<p>` plus `html.escape(value, quote=True)` plus `</p>`. Accept an empty string as a valid paragraph. Do not evaluate `expression` or accept arbitrary markup. For `label = '<tag>&'`, `t'<p>{label}</p>'` must render `<p>&lt;tag&gt;&amp;</p>`. Test empty, maximum length, length 121, two fields, missing field, unexpected literal segments, conversion, spec and custom object. Hint 1: check the tuple invariant and exact structure before extracting values. Hint 2: only dynamic text is escaped. Acceptance: independent normal/boundary/failure tests and explicit explanation of why the contract is not a general HTML renderer. If 3.14 is unavailable, document the blocker; don't replace the feature with a fake object.

### Exercise E — Compatibility handoff mini-project (advanced integration)

**Objective:** preserve output contracts during a renderer change. Use the guided lab's baseline data contract and write your own alternative dollar-template implementation that produces the same plain text. Keep numeric formatting explicit. Test the same fixture inputs against both implementations, including rejection of invalid values. If 3.14 is available, add an optional adapter in a separate scratch directory using the restricted renderer, extending its allowed specs only where needed and preserving the original validation contract. Do not ship incompatible syntax into common 3.13 source. Record a matrix of interpreter, feature, expected result, actual result and evidence. Hint: separate validation from rendering as a shared pure function; avoid duplicating validation rules. Deliver a brief design decision about whether a t-string is worth its version cost. Acceptance: equivalent visible output for accepted fixtures, same documented failure contract, no artificial test skips, actual runtime records or clearly blocked cells. Full migration/deprecation workflow belongs to 24.06 and the module project, not this mini-project.

## 15. Engineering applications and selection rules

- Backend engineering: use f-strings for bounded human-readable diagnostics, structured serializers for API payloads, parameter binding for databases. Never interpolate arbitrary request data into executable syntax.
- Data engineering: preserve numeric records for aggregation; use formatting for reports, not data contracts. Keep input/output character encodings explicit.
- ML and MLOps: report evaluation metrics with meaningful precision while storing raw scores, model versions and latency values as typed data. Ensure inference worker and training environments actually support the selected syntax.
- DevOps and AI infrastructure: separate log fields and deployment command arguments, avoid unnecessary rendering of large payloads, and test the minimum supported interpreter in CI.
- GenAI and Agent engineering: a structured template may help retain fields for inspection or redaction, but does not establish model-level instruction separation, authorization, or output safety. Use controlled schemas, tool policies and validation before side effects.
- Solution architecture: choose a processor only when the destination or metadata requirement justifies it. A simple `str` is often sufficient. A renderer introduces an additional API contract, tests and maintenance burden.

Decision rule: static text → ordinary literal; immediate trusted expression display → f-string; reusable trusted pattern → `str.format` or dollar template depending on placeholder needs; structured interpolation metadata → t-string on supported runtimes; structured destination → use the destination API. Maintain separate data and presentation boundaries regardless of syntax.

## 16. AI-assisted coding verification and evidence

Use AI only after your independent attempt. Ask it to review a small diff against your documented contract. Treat claims about laziness, SQL safety, version support, equality and performance as hypotheses. Inspect every new import, format spec, hook and test. Never execute a suggested command or install an unknown package without reviewing provenance and authorization. Reject proposals that use `eval` to interpolate arbitrary strings, bypass version tests, remove failures, or silence validation.

Independent defence task: explain the guided renderer's control flow and each rejection, then without AI change one allowed width or precision requirement, update a test based on the new contract, and demonstrate the old behavior fails that new test. Restore original lab contract afterwards unless the change is explicitly part of your own exercise. Hold back at least two edge cases from AI assistance, run them yourself, and record the outcome. Do not mistake copied code or a green test count for mastery.

Use this evidence record for each exercise (adapt the approved shared completion-evidence template when available):

| Field | Learner record |
|---|---|
| Lesson / exercise ID | 24.01 / ... |
| Date, interpreter executable, implementation, version | ... |
| OS / architecture / relevant build details | ... |
| Dependencies and commands | ... |
| Input fixture and prediction | ... |
| Actual stdout, exceptions, tests and exit code | ... |
| Negative test and mutation/restoration evidence | ... |
| Supported vs tested vs unavailable version | ... |
| Design decision, security boundary, resource limits | ... |
| AI assistance used and independent defence | ... |
| Known limitations / remediation | ... |

Never record real tokens, prompts containing private data, or full environment-variable dumps. Keep raw evidence and reproducible commands together in the scratch project or designated learning repository.

## 17. Knowledge assessment and mastery verification

Answer before consulting the checkpoint key. Explain reasoning, not just final text.

1. Why is `f'{x}'` an expression even though it uses literal notation?
2. What is the difference between `{value!r:>10}` and `{value:>10}`?
3. Predict `f'{{{7:03d}}}'` and explain each brace.
4. Why does a 3.13 parser reject a t-string even inside a branch that never runs?
5. What changed in PEP 701, and what did not change about evaluation?
6. Compare `string.Template('$x')` with `t'{x}'`: when is the value obtained and what does the object contain?
7. For `t'{a}{b}'`, how many static segments exist? How many are yielded during iteration?
8. Does mutating a list after template construction affect the referenced value? Why?
9. Does `!a`, `safe_substitute` or a t-string automatically prevent injection? Explain a correct SQL strategy.
10. Why is a t-string construction-only benchmark not equivalent to final f-string rendering?
11. What can an AST prove about syntax, and what can it not prove about runtime compatibility and safety?
12. Why should unsupported renderer specifications be rejected before invoking formatting hooks?

<details>
<summary>Concept checkpoint key (open only after your own attempt)</summary>

1. It computes embedded expressions at runtime and produces a string.
2. The first formats the string returned by `repr`; the second dispatches formatting on the original object.
3. `{007}`; outside pairs are literal braces, the middle field formats integer 7.
4. Parsing occurs before branch execution, so unsupported syntax prevents execution.
5. It formalized parsing and removed earlier expression restrictions; interpolation still evaluates eagerly.
6. Dollar template stores a runtime pattern, values are provided at substitution; t-string captures evaluated objects and metadata during construction.
7. Three empty static segments, zero literal strings yielded and two interpolation records yielded.
8. Yes, the reference is retained; it is not a deep copy.
9. No; bind SQL values through the driver separately from SQL text.
10. They do different work; include rendering in an equivalent-output comparison.
11. Current parser representation is observable; it does not prove successful execution, safety or another interpreter's compatibility.
12. Formatting hooks may execute code or allocate resources; validate the narrow contract first.

</details>

### 17.1 Proposed lesson completion gate

- [ ] Explain all four primary representations (ordinary `str`, f-string, dollar template, t-string), and choose among them from a real requirement.
- [ ] Predict conversion, nested format, debug syntax and evaluation order before running examples.
- [ ] Inspect a real f-string AST and explain the difference between parsing, compilation and execution.
- [ ] Complete the 3.13 guided lab with actual tests and red/green restoration evidence.
- [ ] Complete Exercises A–C and E baseline without AI-generated solutions.
- [ ] In a real 3.14 environment inspect template attributes, complete the restricted renderer tests and Exercise D, and record adapter evidence or mark it explicitly blocked.
- [ ] Explain destination-specific security and demonstrate SQL parameter binding and HTML text-node escaping.
- [ ] Record the benchmark methodology and actual samples without claiming a universal ranking.
- [ ] Complete the independent defence and record unresolved failures and remediation.

A proposed minimum is 10/12 correct conceptual answers with corrected explanations for missed items, plus every applicable practical gate. A high score cannot override an incorrect security boundary, missing mandatory runtime evidence, or failed behavior test. If 3.14 is unavailable, baseline work can be recorded as complete but the extension remains blocked. These checks support the later module completion gate; they do not replace the stage's approved standards or constitute automatic learner certification.

## 18. Curriculum handoff

Next lesson: [02 — The warnings module and deprecations](02-the-warnings-module-and-deprecations.md). Later files establish actual support policy, syntax checks, runtime/library matrices and migration tests. Carry the baseline formatter, its tests, expected fixtures, template-specific version restriction and security contract into the [Module 24 migration project](../Projects/01-python-version-migration-and-compatibility-check.md). These links refer to scheduled curriculum destinations, which may not yet have been generated. Do not advance the file-design sequence or assume learning completion from the existence of this lesson.
