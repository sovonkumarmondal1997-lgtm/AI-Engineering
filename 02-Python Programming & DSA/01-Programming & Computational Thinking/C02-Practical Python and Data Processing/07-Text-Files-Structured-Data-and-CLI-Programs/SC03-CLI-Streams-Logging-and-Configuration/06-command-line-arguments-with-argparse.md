# Command-Line Arguments with argparse

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC03-CLI-Streams-Logging-and-Configuration/`  
**File:** `06-command-line-arguments-with-argparse.md`  
**Category position:** 23/88; **module position:** 09/18.  
**Level:** Beginner to intermediate practical engineering.  
**Baseline:** Python 3.13, standard library only.  
**Study time:** 3–5 focused hours (estimate; progress depends on mastery).

## 1. Purpose and learning outcomes

Imagine that your CSV-to-JSON program must process a different input file each day. A colleague should not have to edit Python source code to change the path, choose whether to reject a batch with bad records, or specify how many records the program may process. A command-line interface (CLI) provides a stable contract for controlling a program from a terminal, a script, a job scheduler or another program.

Until now, your data-processing examples have primarily used fixed synthetic fixtures or parameters passed to functions. This lesson introduces the **invocation boundary**: the point at which external command tokens enter Python and become structured application parameters. `argparse` is a standard-library tool for declaring, parsing and documenting that boundary.

After completing this lesson you should be able to:

- Explain how a terminal command reaches a Python script through `sys.argv`, including quoting and the distinction between interpreter options and script arguments.
- Design positionals, named options, flags, defaults, required options, types and permitted choices.
- Construct an `ArgumentParser`, declare arguments and interpret a `Namespace` returned by `parse_args`.
- Design useful help, usage and error messages; distinguish missing, malformed and semantically invalid arguments.
- Validate ranges and relationships before initiating expensive or irreversible work.
- Build a small command family using subparsers and function dispatch.
- Separate parser construction, validation, application logic and entry-point behavior; call `main` with an explicit list in tests.
- Explain why successful parsing is not authorization, file validation, configuration integrity or successful data processing.
- Independently design, implement, test and defend a CLI contract without relying on AI-generated code.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Entry diagnostic | Remediation |
|---|---|---|
| Computer Fundamentals: terminal and processes | Explain command, executable, argument, working directory and process status. | Repeat a local Python script invocation. |
| C01 strings, lists, dictionaries, functions | Write a function accepting a list of strings and returning a dictionary. | Review modules 02–05. |
| Module 06 exceptions and validation | Distinguish `ValueError` from `SystemExit`; explain why `assert` cannot validate external input reliably. | Review 06.03–08. |
| Module 07 Files 01, 02, 05, 12 | Explain `Path`, `x` versus `w`, explicit encoding and the difference between a path and an open file. | Reproduce the private-directory exercises. |
| Module 07 Files 03, 04, 10, 11 | Explain strict versus quarantine behavior, and why parsing a record is not the same as validating it. | Review the bounded CSV, JSON and JSONL examples. |

Quick diagnostic: What type is the argument `10` when delivered to a script? Does `--limit 0` represent a valid integer? Is it necessarily a valid processing limit? Does constructing `Path('missing.csv')` open the file? Answers: string; yes; not under a positive-limit contract; no. If any answer surprised you, revisit the relevant prerequisite.

Study sequence: read and predict → execute D1–D7 separately → trace D8 → run T1 → make one small change and retest → guided exercises → independent exercises → mini-project → assessment and teach-back.

This lesson owns CLI argument declaration, parsing and validation. It previews standard streams and process status only as necessary to understand parser behavior. File 07 owns redirection, pipelines and exit-code design; File 08 owns logging; File 09 owns environment configuration and precedence. The module project integrates actual CSV-to-JSON processing. Module 08 owns package entry points and environment tooling; Module 09 owns systematic testing; Module 14 owns subprocess management; Module 17 owns hardened security. Do not implement those whole topics here.

## 3. Environment and lab safety

Use a new private scratch directory outside the canonical curriculum tree. All examples use Python's standard library. No installations, network access, real datasets or paid services are required.

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(platform.platform())"
```

Use `python3` or `py -3.13` instead if that is the correct interpreter command on your machine. Commands below assume a terminal in the scratch directory. Quoting examples use simple double quotes compatible with common shells; shell expansion rules differ across POSIX shells, PowerShell and `cmd.exe`. The explicit Python argument-list demonstrations avoid shell-specific behavior.

Copy each demonstration into a separate scratch `.py` file and execute it. D8 should be saved as `order_plan.py` and T1 as `test_order_plan.py` in the same folder. The other names are suggestions, not additional curriculum files. Use synthetic filenames and values, never credentials, tokens, personal data or real customer paths. Arguments may be visible in process listings, shell history, job metadata and error output. Do not use this lesson to test actual secrets or unauthorized files.

D8 deliberately never opens input or output files. Its success means a plan was constructed, not that a conversion was performed. T1 creates only tiny temporary fixtures and cleans them up. Do not replace the plan with actual file writes until you have reviewed File 12 and the module project requirements. Do not create extremely large argument lists to test resource exhaustion; use small controlled examples.

## 4. Mental model: command, process, arguments and parser

A CLI is an interface expressed through command tokens. A shell is a separate program that interprets your command text and launches another program. The Python interpreter executes a script or module. `argparse` runs inside that script, not in the shell.

```text
Terminal command text
    |
    v
Shell / process launcher (quoting, expansion, process creation)
    |
    v
Python interpreter (interpreter switches, script selection)
    |
    v
sys.argv = [script_name, token1, token2, ...]
    |
    v
ArgumentParser: token recognition, arity, conversion, choices
    |
    v
Namespace -> cross-field checks -> validated application parameters
    |
    v
Application function -> result or failure
```

For a command such as `python order_plan.py "daily orders.csv" --output report.json --limit 10`, the shell typically supplies `daily orders.csv` as one token, without the enclosing quote characters. Python consumes its own executable invocation and script name; the script sees a list conceptually like `['order_plan.py', 'daily orders.csv', '--output', 'report.json', '--limit', '10']`. The exact spelling of the first item can depend on invocation and platform. A number-looking token is initially a string. Shell quoting does not turn it into an integer.

| Term | Meaning | Example |
|---|---|---|
| Invocation | One call to a program | `python order_plan.py orders.csv -o report.json` |
| Argument token | One element delivered to the script | `orders.csv`, `--limit`, `10` |
| Positional argument | Identified by placement | Input filename |
| Option | Identified by a name, typically prefixed with `-` or `--` | `--output report.json` |
| Flag | Option that usually needs no following value | `--pretty` |
| Arity | How many values an argument consumes | One for `--limit`; zero for a switch |
| Default | Value used when a non-required argument is absent | Limit 10 |
| Namespace | Object holding parsed attributes | `args.limit` |
| Usage | Compact invocation syntax | `INPUT -o OUTPUT [--limit LIMIT]` |
| Subcommand | Named operation selecting its own argument grammar | `inspect`, `convert` |

An API calling the program with a list of strings already has token boundaries. Do not convert that list into a string and split it again: `"daily orders.csv".split()` produces two tokens, losing the intended filename. Likewise, `shlex.split` is not a universal Windows shell parser. Use explicit lists when testing.

### D1 — Inspect argument tokens

Save as `show_args.py`. Run without script arguments, then with the example command below.

```python
import sys

print("tokens:", sys.argv[1:])
print("count:", len(sys.argv[1:]))
```

```bash
python show_args.py "daily orders.csv" --limit 10
```

Expected output:

```text
tokens: ['daily orders.csv', '--limit', '10']
count: 3
```

Without arguments, the slice is an empty list and count is zero. `sys.argv[0]` is intentionally excluded. Interpreter options belong before the script (`python -O show_args.py ...`); after the script, `-O` is a script token instead. Do not confuse the two.

## 5. The basic ArgumentParser workflow

Manually indexing `sys.argv[1]` is adequate for a tiny diagnostic, but leaves you responsible for missing arguments, conversion, help, unknown flags and consistent error handling. Declarative parsing removes duplicated control flow. The parser stores specifications; only parsing interprets the actual tokens.

### D2 — Your first positional argument and named option

```python
import argparse

parser = argparse.ArgumentParser(prog="preview")
parser.add_argument("source", help="Input filename")
parser.add_argument("--limit", type=int, default=10)
args = parser.parse_args(["orders.csv", "--limit", "3"])
print(args.source)
print(args.limit, type(args.limit).__name__)
print(vars(args))
```

Expected output:

```text
orders.csv
3 int
{'source': 'orders.csv', 'limit': 3}
```

Trace the execution: (1) create the parser; (2) register two specifications; (3) scan tokens, assign the positional and consume the value after `--limit`; (4) apply `int`; (5) return an object with attributes. `vars(args)` exposes the attribute dictionary; treat it as a view of parsed data, not as an immutable or independently validated contract. Changing an attribute later is possible. `parse_args()` with no explicit list reads the actual script arguments; `parse_args([])` deliberately parses an empty list. Do not use `argv or sys.argv[1:]`, which misinterprets a deliberately empty test list as a real invocation.

| API | Input | Result or behavior |
|---|---|---|
| `argparse.ArgumentParser(...)` | Parser-level settings | Parser object, no application file access by itself |
| `parser.add_argument(...)` | Argument name(s) and settings | Registers an action; usually no need to keep its return value |
| `parser.parse_args(args=None)` | List of string tokens or omitted | Namespace on success; default error/help behavior may terminate via `SystemExit` |
| `vars(namespace)` | Namespace | Dictionary of attributes |
| `parser.format_help()` | No arguments | Help text string, no exit |
| `parser.print_help()` | Optional file | Writes help, does not itself exit |
| `parser.error(message)` | Human-readable message | Usage diagnostic and `SystemExit(2)` under default behavior |

A declaration is not a run of your application's core function. Custom conversion functions or file-opening actions can introduce side effects during parsing, so keep them pure and simple.

## 6. Positionals, options, flags, defaults and cardinality

A positional expresses a central required operand, such as a source path. Named options are useful for modifiers and named operands whose ordering should not carry meaning. The term optional argument in argparse describes syntax, not necessarily whether the user may omit it: a named option can be required. A short alias and long name can represent the same destination. `--max-rows` normally maps to `args.max_rows`; use `dest=` only when you have a reason to choose a different attribute name.

### D3 — Flags, aliases, repeated options and optional positional

```python
import argparse

parser = argparse.ArgumentParser(prog="report")
parser.add_argument("source", nargs="?", default="orders.csv")
parser.add_argument("-o", "--output", required=True)
parser.add_argument("--pretty", action="store_true")
parser.add_argument("--tag", action="append", default=[])
parser.add_argument("-v", action="count", default=0)
for tokens in (["-o", "out.json"],
               ["data.csv", "-o", "out.json", "--pretty",
                "--tag", "nightly", "--tag", "qa", "-vv"]):
    args = parser.parse_args(tokens)
    print(args.source, args.output, args.pretty, args.tag, args.v)
```

Expected output:

```text
orders.csv out.json False [] 0
data.csv out.json True ['nightly', 'qa'] 2
```

A `store_true` flag is false when absent and true when supplied; it consumes no value. `--pretty false` is not a way of turning that flag off. `action='append'` collects repeated values; `count` increments for each occurrence. Ordinary store actions generally retain the last occurrence; choose and document whether repetition is permitted instead of assuming duplicates are errors. Defaults that are mutable deserve care: do not mutate a shared default list stored on a reused parser; here the lists are only read.

| `nargs` | Meaning | Usual returned shape |
|---|---|---|
| omitted | Exactly one value for ordinary store action | Single converted value |
| `?` | Zero or one | Single value or default/const |
| `2` | Exactly two | List of two values |
| `*` | Zero or more | List |
| `+` | One or more | Nonempty list |

For a named option with `nargs='?'`, absence of the option uses the default; presence without a value uses `const`. This distinction is useful but can make interfaces ambiguous. Prefer simple grammars for beginner projects. Avoid combining arbitrary positional lists with complex interspersed options unless the behavior is explicitly tested. In Python 3.13, `BooleanOptionalAction` can supply paired `--feature` and `--no-feature` forms; it is available from 3.9. It is not needed for D8. `type=bool` is usually wrong for textual true/false because `bool('False')` is true (nonempty string).

For a value that starts with a hyphen, use a documented convention: `--output=-draft.json` binds that option's value, and `--` can end option recognition before a positional such as `-orders.csv`. Put all options before `--` in that case. Shell quoting alone cannot make an option-looking token a positional; the parser sees the resulting string, not the quotes.

## 7. Type conversion, choices and validation

Conversion answers “can the token become a value of the requested type?” Validation answers “is that value allowed for this operation?” `int('0')` is successful, but a zero processing limit can violate the application policy. A path object may represent a nonexistent file. A choice such as `quarantine` is an allowed word, not a guarantee that the processing implementation actually isolates failures correctly.

### D4 — Range conversion and choices

```python
import argparse


def positive_limit(raw):
    try:
        number = int(raw)
    except ValueError:
        raise argparse.ArgumentTypeError("limit must be an integer") from None
    if not 1 <= number <= 1000:
        raise argparse.ArgumentTypeError("limit must be between 1 and 1000")
    return number


parser = argparse.ArgumentParser(prog="limits")
parser.add_argument("--limit", type=positive_limit, default=10)
parser.add_argument("--mode", choices=("strict", "quarantine"), default="strict")
args = parser.parse_args(["--limit", "1000", "--mode", "quarantine"])
print(args.limit, args.mode)
```

Expected output:

```text
1000 quarantine
```

The custom conversion function accepts a string, raises `ArgumentTypeError` with a relevant message for invalid values and returns an integer on success. `raise ... from None` keeps the chained conversion error from dominating a diagnostic if this converter is invoked directly. It is not a security mechanism. The built-in parser handles conversion errors, including `ArgumentTypeError`, `TypeError` and `ValueError`. Let unrelated implementation defects surface rather than catching every exception. This example deliberately accepts the integer spellings that Python's `int` accepts, including signed values, surrounding whitespace and underscores where valid. If a strict ASCII decimal syntax is required, add a separately documented lexical rule.

`choices` checks converted values, so choices must have the appropriate type. With `type=int, choices=(1, 2)`, integer 2 is valid and 3 is not. For defaults, a string default is subject to the type converter; non-string defaults are generally used as provided, not converted. Validate defaults when defining the contract, rather than relying on the parser to enforce every rule for default values. Do not use a range check in `assert`: optimized execution can omit it.

| Validation level | Question | Example |
|---|---|---|
| Syntax/arity | Are required tokens present and recognized? | `--limit` needs a value |
| Conversion | Can the value be interpreted? | `int('abc')` fails |
| Individual domain | Is the value allowed? | 1–1000 inclusive |
| Cross-field | Do values make sense together? | Input and output should be distinct |
| Resource/authorization | Can the operation safely access the resource? | Check private directory, file kind, permissions, overwrite policy |
| Record/business rules | Does the actual data satisfy its contract? | CSV header and quantity validation |

A CLI parser should perform the first four stages where appropriate, without performing the final two during parsing. Reusable core functions must also validate any parameters they receive from callers other than the CLI, or explicitly document that they require already validated parameters. `argparse` is not a sandbox.

## 8. Help, usage, error behavior and usability

Good CLI design makes the expected behavior discoverable. A help message should state what the program does, what the important arguments mean, the units and range of limits, default behavior and whether there are side effects. Avoid vague help such as “enter value”. Use meaningful `metavar` labels (`INPUT`, `COUNT`) and descriptions. A help screen is a user-facing contract: update it with the implementation.

Usage notation commonly places non-required parts in square brackets, lists choices in braces and uses an ellipsis for repetition. These symbols are documentation, not literal characters to type. Help grouping, line wrapping and localized wording can depend on parser version, terminal width and locale. Test semantic fragments, not exact whitespace of the entire help screen.

### D5 — Observe help and invalid-invocation behavior without terminating the lab

```python
import argparse
import contextlib
import io

parser = argparse.ArgumentParser(prog="demo", description="Preview a plan")
parser.add_argument("source", metavar="INPUT", help="Input name")
parser.add_argument("--mode", choices=("strict", "quarantine"), default="strict")
for tokens in (["--help"], [], ["orders.csv", "--mode", "guess"]):
    out, err = io.StringIO(), io.StringIO()
    try:
        with contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            parser.parse_args(tokens)
    except SystemExit as exc:
        print(exc.code, bool(out.getvalue()), bool(err.getvalue()))
```

Expected output:

```text
0 True False
2 False True
2 False True
```

`SystemExit` is a control-flow exception under `BaseException`, not `Exception`. When unhandled at a script boundary, it normally terminates the process with the provided status. Here it is intentionally captured for observation. The redirection helpers temporarily substitute the Python stream objects; this is a small single-threaded demonstration, not process-level shell redirection. `-h`/`--help` is automatically available by default. Help normally exits successfully and does not require the other mandatory arguments. Default parse errors produce a nonzero status (2), no normal application result, and a diagnostic. File 07 teaches streams and process statuses comprehensively.

`exit_on_error=False` (available since 3.9) can support handling parser errors in some application contexts. Do not assume it eliminates every `SystemExit` path: explicit help and `parser.error()` still exit, and version-specific error paths need verification. D8 uses the standard behavior rather than overriding parser internals. A library should not unexpectedly terminate its caller; keep the CLI parser at the outer boundary and keep core functions independent of it.

## 9. Subcommands and robust token contracts

A small CLI can have one operation with a few options. When operations have different required arguments, subcommands often produce a clearer grammar than one giant collection of mutually conditional flags. For example, a data tool may have `inspect` and `convert` commands. Each has a separate parser and help screen. Use `required=True` for mandatory subcommand selection. Set the `dest` if you need the command's name. `set_defaults` can bind a trusted local function to a subcommand; do not evaluate a function name taken from untrusted input.

### D6 — Two command grammars and explicit dispatch

```python
import argparse


def inspect(args):
    return f"inspect {args.source}"


def convert(args):
    return f"plan conversion to {args.output}"


parser = argparse.ArgumentParser(prog="data", allow_abbrev=False)
commands = parser.add_subparsers(dest="command", required=True)
inspect_parser = commands.add_parser("inspect", allow_abbrev=False)
inspect_parser.add_argument("source")
inspect_parser.set_defaults(handler=inspect)
convert_parser = commands.add_parser("convert", allow_abbrev=False)
convert_parser.add_argument("--output", required=True)
convert_parser.set_defaults(handler=convert)
for tokens in (["inspect", "orders.csv"], ["convert", "--output", "out.json"]):
    args = parser.parse_args(tokens)
    print(args.command, args.handler(args))
```

Expected output:

```text
inspect inspect orders.csv
convert plan conversion to out.json
```

Only the selected command's handler is invoked. No inspection or conversion actually takes place. A parser-level setting such as `allow_abbrev=False` should be specified on child parsers too when you want the same contract throughout the command family. A child parser's own arguments are not automatically visible in the top-level namespace if another child is selected. A `--help` following a valid subcommand displays its local usage. Keep the number of commands small and use stable names.

### D7 — Token boundaries, unknown options and abbreviations

```python
import argparse
import contextlib
import io

parser = argparse.ArgumentParser(prog="boundary", allow_abbrev=False)
parser.add_argument("--output", required=True)
parser.add_argument("source")
args = parser.parse_args(["--output=-draft.json", "--", "-orders.csv"])
print(args.source, args.output)
try:
    with contextlib.redirect_stderr(io.StringIO()):
        parser.parse_args(["orders.csv", "--out", "draft.json"])
except SystemExit as exc:
    print("abbreviation rejected:", exc.code)
```

Expected output:

```text
-orders.csv -draft.json
abbreviation rejected: 2
```

`allow_abbrev=False` disallows abbreviated long options. Short options can still have their own grouping conventions. In a scripted interface, accepting accidental prefixes may create incompatible behavior when new options appear. `parse_known_args()` returns a namespace plus leftover tokens rather than rejecting all unknowns; it is for intentional delegation, not a way to hide misspellings. Prefix matching can consume tokens unexpectedly when abbreviation is enabled. Prefer `parse_args()` for a closed grammar. `parse_intermixed_args()` supports some interspersed positional/option patterns but not all argparse features, including subparsers; do not use it by default. Keep argument-file expansion disabled (the default `fromfile_prefix_chars=None`) unless it is an explicit, bounded feature.

## 10. Guided engineering implementation — Order conversion plan CLI

### 10.1 Define the contract before coding

The module project will implement a CSV-to-JSON converter. This exercise creates the invocation boundary without executing any file transformation. A user supplies a source path, destination path, record policy and limit. The program emits a JSON plan so that later code can reuse the parsed values. A successful plan is not evidence of a successful conversion or an authorization decision.

| Parameter | CLI spelling | Type and contract |
|---|---|---|
| source | `INPUT` | Required positional, nonempty path token |
| output | `-o OUTPUT` / `--output OUTPUT` | Required named option, nonempty path token |
| mode | `--mode {strict,quarantine}` | Default `strict`; choices only |
| limit | `--limit COUNT` | Integer 1–1000, default 10; a proposed processing record budget |
| pretty | `--pretty` | False by default; true requests indented plan JSON |

Reject an empty path token, an embedded NUL (relevant to direct list-based calls), and direct equality of the two parsed `Path` objects. This catches simple accidental input/output aliases such as `./orders.csv` versus `orders.csv`, but not all equivalent filesystem names (symlinks, hard links, different relative/absolute spellings, case rules or paths containing `..`). It is **not** containment, permission, actual existence, suffix, identity or overwrite validation. Paths may be arbitrary lexical paths because this preview never opens them; use only synthetic paths in your lab. A future conversion must enforce the private-directory and output policies from File 12 at the point of actual access.

The plan has five keys: `action` always `plan`, `input`, `output`, `mode`, and `limit`. The formatting flag controls the representation, not the plan data. Default output is compact ASCII JSON with a trailing newline; `--pretty` uses indentation. ASCII escaping is intentional for console interoperability and avoids emitting literal control characters in paths in successful JSON output. The default error diagnostic may still echo untrusted tokens; do not pass secrets or terminal-control strings to the lab. Error handling for arbitrary hostile inputs needs additional diagnostic sanitization beyond this lesson.

### 10.2 Component design

```text
build_parser()               declares grammar (no data I/O)
      |
parse_plan(argv)             converts tokens and validates path equality
      |
build_plan(source, ...)      constructs a value-only dictionary
      |
main(argv)                   chooses formatting and writes one plan to stdout
      |
script guard                 raises SystemExit(main()) only when run as script
```

The core `build_plan` accepts parameters rather than reading `sys.argv` or opening files. It assumes the caller already validated the parameters; this is a deliberately small internal constructor, not a public API for arbitrary callers. `main(None)` consumes real command-line tokens; `main([...])` parses exactly that list. There is no `try/except Exception` that turns programming errors into apparent success. Importing the module does not invoke the program.

### D8 — Complete implementation

Save as `order_plan.py`.

```python
import argparse
import json
from pathlib import Path


MAX_LIMIT = 1000
DEFAULT_LIMIT = 10


def positive_limit(raw):
    try:
        number = int(raw)
    except ValueError:
        raise argparse.ArgumentTypeError("limit must be an integer") from None
    if not 1 <= number <= MAX_LIMIT:
        raise argparse.ArgumentTypeError("limit must be between 1 and 1000")
    return number


def nonempty_path(raw):
    if raw == "" or "\x00" in raw:
        raise argparse.ArgumentTypeError("path must be nonempty and contain no NUL")
    return Path(raw)


def build_parser():
    parser = argparse.ArgumentParser(
        prog="order_plan.py",
        description="Preview a CSV-to-JSON conversion; no data files are opened.",
        allow_abbrev=False,
    )
    parser.add_argument("source", type=nonempty_path, metavar="INPUT",
                        help="Requested input path (preview only)")
    parser.add_argument("-o", "--output", type=nonempty_path, required=True,
                        metavar="OUTPUT", help="Requested output path (not created)")
    parser.add_argument("--mode", choices=("strict", "quarantine"), default="strict",
                        help="Requested invalid-record policy (default: %(default)s)")
    parser.add_argument("--limit", type=positive_limit, default=DEFAULT_LIMIT,
                        metavar="COUNT", help="Record budget, 1–1000 (default: %(default)s)")
    parser.add_argument("--pretty", action="store_true", help="Indent the JSON plan")
    return parser


def parse_plan(argv=None):
    parser = build_parser()
    args = parser.parse_args(argv)
    if args.source == args.output:
        parser.error("input and output must be distinct paths")
    return args


def build_plan(source, output, mode, limit):
    """Construct a plan from already validated values; perform no file I/O."""
    return {"action": "plan", "input": str(source), "output": str(output),
            "mode": mode, "limit": limit}


def main(argv=None):
    args = parse_plan(argv)
    plan = build_plan(args.source, args.output, args.mode, args.limit)
    if args.pretty:
        print(json.dumps(plan, indent=2, ensure_ascii=True, allow_nan=False))
    else:
        print(json.dumps(plan, separators=(",", ":"), ensure_ascii=True, allow_nan=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run the following synthetic commands; no fixture files are required.

```bash
python order_plan.py orders.csv -o report.json
python order_plan.py "daily orders.csv" --output report.json --mode quarantine --limit 3 --pretty
python order_plan.py --help
python order_plan.py orders.csv
python order_plan.py orders.csv -o report.json --mode ignore
python order_plan.py orders.csv -o report.json --limit 0
```

Expected compact output for the first command:

```text
{"action":"plan","input":"orders.csv","output":"report.json","mode":"strict","limit":10}
```

Expected pretty output for the second command:

```json
{
  "action": "plan",
  "input": "daily orders.csv",
  "output": "report.json",
  "mode": "quarantine",
  "limit": 3
}
```

Help should mention `INPUT`, `-o`, `--output`, `strict`, `quarantine`, `--limit`, and the preview-only nature. The last three commands should report usage errors and produce no plan. Do not compare complete error text across platforms; check meaningful fragments and status. The next lesson explains how to inspect the process exit status in your shell.

### 10.3 Dry run of the parser and application boundary

| Step | Value / state for second command | Invariant |
|---|---|---|
| Tokenization | `['daily orders.csv', '--output', 'report.json', '--mode', 'quarantine', '--limit', '3', '--pretty']` | Eight tokens, no source name split |
| Required operands | `Path('daily orders.csv')`, `Path('report.json')` | Paths are representations, no opened handles |
| Mode | `'quarantine'` | Member of allowed choices |
| Limit | `3` (integer) | Within inclusive domain |
| Formatting | `True` | Boolean action |
| Cross-field check | Distinct Path values | Simple lexical safeguard only |
| Plan | Dictionary with five fields | No claim about file existence or actual conversion |
| Output | Pretty JSON + newline | One parseable plan, status 0 |

If `--limit 0` arrives, `positive_limit` rejects it before `build_plan` or stdout output. If output is missing, the parser rejects the invocation; even if a source was converted to `Path`, no file was opened. When help is requested, the parser prints help and raises `SystemExit(0)` before returning a namespace. A plan for a nonexistent file can succeed deliberately because the command promises only to preview parameters. This is not a bug; executing conversion would require a different contract.

## 11. Automated verification — T1

Use small tests as an executable specification. `unittest.TestCase` methods give named checks with useful diagnostics; a detailed testing curriculum follows in Module 09. Each test constructs a fresh parser through `parse_plan` or `main`; `StringIO` captures output only in the single-threaded test process. `subprocess.run` is used in a narrow integration test to check actual script status and streams; advanced subprocess engineering is deferred. The test commands are lists, with `shell=False` by default, and a timeout. They run only this known local script with tiny synthetic arguments.

Save as `test_order_plan.py` alongside D8.

```python
import contextlib
import io
import json
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

from order_plan import build_parser, main, parse_plan, build_plan


class OrderPlanTests(unittest.TestCase):
    def valid(self, *extra):
        return ["orders.csv", "-o", "report.json", *extra]

    def rejected(self, tokens, fragment):
        stdout, stderr = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(stdout), contextlib.redirect_stderr(stderr):
            with self.assertRaises(SystemExit) as caught:
                main(tokens)
        self.assertEqual(caught.exception.code, 2)
        self.assertEqual(stdout.getvalue(), "")
        self.assertIn(fragment, stderr.getvalue())

    def capture(self, tokens):
        stdout, stderr = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(stdout), contextlib.redirect_stderr(stderr):
            result = main(tokens)
        self.assertEqual(result, 0)
        self.assertEqual(stderr.getvalue(), "")
        return stdout.getvalue()

    def test_defaults(self):
        args = parse_plan(self.valid())
        self.assertEqual((args.source, args.output), (Path("orders.csv"), Path("report.json")))
        self.assertEqual((args.mode, args.limit, args.pretty), ("strict", 10, False))
        self.assertIs(type(args.limit), int)

    def test_explicit_options_and_alias(self):
        args = parse_plan(["daily orders.csv", "--output=report.json", "--mode",
                           "quarantine", "--limit", "3", "--pretty"])
        self.assertEqual(str(args.source), "daily orders.csv")
        self.assertEqual((args.mode, args.limit, args.pretty), ("quarantine", 3, True))

    def test_minimum(self):
        self.assertEqual(parse_plan(self.valid("--limit", "1")).limit, 1)

    def test_maximum(self):
        self.assertEqual(parse_plan(self.valid("--limit", "1000")).limit, 1000)

    def test_zero(self):
        self.rejected(self.valid("--limit", "0"), "between 1 and 1000")

    def test_negative(self):
        self.rejected(self.valid("--limit", "-1"), "between 1 and 1000")

    def test_above_maximum(self):
        self.rejected(self.valid("--limit", "1001"), "between 1 and 1000")

    def test_noninteger(self):
        self.rejected(self.valid("--limit", "3.5"), "must be an integer")

    def test_missing_value(self):
        self.rejected(self.valid("--limit"), "--limit")

    def test_missing_source(self):
        self.rejected(["-o", "report.json"], "INPUT")

    def test_missing_output(self):
        self.rejected(["orders.csv"], "--output")

    def test_explicit_empty_list(self):
        self.rejected([], "required")

    def test_invalid_mode(self):
        self.rejected(self.valid("--mode", "ignore"), "invalid choice")

    def test_unknown_option(self):
        self.rejected(self.valid("--force"), "--force")

    def test_abbreviation_rejected(self):
        self.rejected(["orders.csv", "--out", "report.json"], "required")

    def test_empty_path(self):
        self.rejected(["", "-o", "report.json"], "nonempty")

    def test_nul_token_direct_call(self):
        self.rejected(["bad\x00name", "-o", "report.json"], "NUL")

    def test_same_lexical_path(self):
        self.rejected(["./orders.csv", "-o", "orders.csv"], "distinct paths")

    def test_end_of_options(self):
        args = parse_plan(["--output=-report.json", "--", "-orders.csv"])
        self.assertEqual((str(args.source), str(args.output)), ("-orders.csv", "-report.json"))

    def test_repeated_store_last_wins(self):
        args = parse_plan(self.valid("--limit", "2", "--limit", "3"))
        self.assertEqual(args.limit, 3)

    def test_help(self):
        stdout, stderr = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(stdout), contextlib.redirect_stderr(stderr):
            with self.assertRaises(SystemExit) as caught:
                main(["--help"])
        self.assertEqual(caught.exception.code, 0)
        self.assertEqual(stderr.getvalue(), "")
        for text in ("INPUT", "--output", "--limit", "quarantine", "no data files"):
            self.assertIn(text, stdout.getvalue())

    def test_format_help_no_exit(self):
        self.assertIn("--pretty", build_parser().format_help())

    def test_compact_plan(self):
        raw = self.capture(self.valid())
        self.assertEqual(raw, '{"action":"plan","input":"orders.csv","output":"report.json",'
                              '"mode":"strict","limit":10}\n')
        self.assertEqual(json.loads(raw)["limit"], 10)

    def test_pretty_same_semantics(self):
        compact = self.capture(self.valid())
        pretty = self.capture(self.valid("--pretty"))
        self.assertEqual(json.loads(compact), json.loads(pretty))
        self.assertGreater(len(pretty.splitlines()), 1)

    def test_unicode_round_trip(self):
        raw = self.capture(["বাংলা.csv", "-o", "report.json"])
        self.assertTrue(raw.isascii())
        self.assertEqual(json.loads(raw)["input"], "বাংলা.csv")

    def test_core_constructor(self):
        plan = build_plan(Path("in.csv"), Path("out.json"), "strict", 1)
        self.assertEqual(plan, {"action": "plan", "input": "in.csv", "output": "out.json",
                                "mode": "strict", "limit": 1})

    def test_no_files_created_or_modified(self):
        with tempfile.TemporaryDirectory() as tmp:
            source = Path(tmp) / "orders.csv"
            output = Path(tmp) / "report.json"
            source.write_bytes(b"id,qty\na,3\n")
            output.write_bytes(b"existing output")
            self.capture([str(source), "-o", str(output)])
            self.rejected([str(source), "-o", str(output), "--limit", "0"], "between")
            self.assertEqual(source.read_bytes(), b"id,qty\na,3\n")
            self.assertEqual(output.read_bytes(), b"existing output")
            missing = Path(tmp) / "missing.json"
            self.capture([str(source), "-o", str(missing)])
            self.assertFalse(missing.exists())
            self.assertEqual({p.name for p in Path(tmp).iterdir()}, {"orders.csv", "report.json"})

    def test_process_success_and_failure(self):
        script = Path(__file__).with_name("order_plan.py").resolve()
        with tempfile.TemporaryDirectory() as tmp:
            for tokens, status in ((self.valid(), 0), (self.valid("--mode", "ignore"), 2),
                                   (["--help"], 0)):
                with self.subTest(tokens=tokens):
                    run = subprocess.run([sys.executable, str(script), *tokens], cwd=tmp,
                                         capture_output=True, text=True, encoding="utf-8", timeout=10)
                    self.assertEqual(run.returncode, status)
                    if status == 2:
                        self.assertEqual(run.stdout, "")
                        self.assertIn("invalid choice", run.stderr)
                    elif tokens == ["--help"]:
                        self.assertIn("--output", run.stdout)
                        self.assertEqual(run.stderr, "")
                    else:
                        self.assertEqual(json.loads(run.stdout)["action"], "plan")
                        self.assertEqual(run.stderr, "")
            self.assertEqual(list(Path(tmp).iterdir()), [])


if __name__ == "__main__":
    unittest.main()
```

Run:

```bash
python -m unittest -v test_order_plan
python -O -m unittest -v test_order_plan
```

Expected: 28 named test methods succeed in each mode (including three subcases in the last test). Timing and runner formatting vary. The second command runs the in-process tests under optimization; the child processes launched by the final test do not automatically inherit the `-O` command-line switch. These tests use `self.assertEqual` and related methods, not removable Python `assert` statements. The NUL case is a direct list-based test because ordinary operating-system process arguments cannot contain embedded NUL. Record actual results separately from expectations.

The tests check that valid arguments become the correct values, invalid arguments fail with no plan, help succeeds without required operands, and no data files are changed. The direct output test establishes exact compact output for the fixed fixture. The process-level test checks real process exit codes and stream placement without needing a shell. It does not establish that every platform, locale or all possible token sequences behave identically.

## 12. Complexity, resource awareness and engineering trade-offs

Let `T` be the number of tokens, `C` their total character length and `A` the number of declared actions. Argument parsing must inspect input tokens and store the necessary values. For a fixed small grammar and simple conversions, the practical work grows roughly with the token count and text length; this is a model, not a formal worst-case complexity guarantee for argparse's matching internals, custom conversions, variable arities or subparsers. The namespace and temporary token storage grow with the supplied input and selected options; repeated `append` values are not constant-space. Integer conversion has its own cost and may be subject to interpreter conversion limits. Do not assert an exact runtime or memory footprint without profiling.

For the eight-token invocation in §10, `--limit 3` does not allocate three records, and `--limit 1000` does not allocate 1,000 records. The argument is only a value in the namespace until core processing interprets it. The real converter must enforce its own input byte, per-record and record-count limits as covered in Files 10–11. The CLI limit alone is not a memory budget or a time limit. OS process-launch limits vary; do not treat them as sufficient resource controls when a library is called with arbitrary lists. If your app is exposed through a service, add limits at that interface as well.

| Design choice | Advantage | Limitation |
|---|---|---|
| Manual `sys.argv` indexing | Minimal code for tiny demonstration | Error handling and help quickly become duplicated |
| `argparse` | Standard library, no dependency, declarative grammar | Complex nested or specialized UX may need other libraries |
| `type=int` + post-check | Simple conversion, flexible cross-field rules | Must remember explicit range validation |
| Custom type converter | Reusable single-argument validation and messages | Not suited to multi-field policy or I/O |
| `choices` | Clear allowed values, useful help | Not a substitute for implementing domain behavior |
| `parse_args` | Rejects unexpected tokens | Not suitable when intentionally forwarding unknown arguments |
| Subcommands | Separate distinct operations | More grammar and help surfaces to maintain |
| Plan-only preview | No input/output modification | Does not prove permissions or conversion success |

Stable interfaces matter: changing an option's spelling, default, valid range or interpretation may break scheduled jobs. Prefer additive, documented changes and explicit version/compatibility decisions. Default strict mode is conservative for a data converter because a bad record should not silently alter an entire result. The eventual quarantine mode needs record accounting, not merely a flag.

## 13. Systematic debugging, security and reliability

When a CLI behaves unexpectedly, classify the failure before changing code. (1) Inspect the actual tokens using safe synthetic equivalents. (2) Compare with help/usage and expected grammar. (3) Run `parse_plan` with a minimal explicit list. (4) Check conversion and cross-field checks independently. (5) If parsing succeeds, investigate application logic and resources, not the parser. (6) Add a regression test reproducing the smallest failure. Avoid debugging with real credentials or raw customer records.

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Filename with spaces becomes two arguments | Shell quoting or manual string splitting | Quote in the shell; pass explicit token list in Python |
| `unrecognized arguments` | Typo, wrong subcommand, misplaced options | Check `--help`; use exact spelling |
| `required` diagnostic | Missing positional or required option | Supply the operand; do not hide the requirement with a meaningless default |
| `invalid choice` | Unsupported enum value | Choose documented policy; don't accept arbitrary fallbacks |
| `--limit 0` unexpectedly accepted | Type conversion without range rule | Explicit check or converter; test lower boundary |
| `--pretty false` fails | Zero-value flag mistaken for value option | Omit flag for false or define a paired flag explicitly |
| Path parses but file cannot be read | Parser has not opened file | Handle I/O failure at actual access boundary |
| File accidentally created on invalid invocation | Side-effecting conversion/action | Parse first, then acquire resource after full validation |
| Import prints usage or starts work | Parsing at module import time | Put entry point behind main guard |
| `except Exception` misses parser exit | `SystemExit` is not an Exception subclass | Test `SystemExit` deliberately; do not broadly catch `BaseException` |

Important security boundaries:

- `Path` construction is not permission, containment or file identity validation. Review File 12 for actual safe access; do not add a simplistic `exists()` check and call it security.
- Avoid `type=argparse.FileType('w')` for output in a parser when later arguments could fail: it can open/truncate files during parsing. Acquire resources only after all arguments are validated. Use `with` and explicit encoding, no-clobber output and staged publication appropriate to the real processing contract.
- Never use a user argument as Python code, a shell command string or a dynamically resolved arbitrary callable. Pass trusted action identifiers into known functions. Shell injection safety is separate from argument validation; process-launching details are taught in Module 14.
- Do not place secrets on command lines. `--help` should explain non-sensitive settings; parser errors can include tokens. A future service-facing CLI may require safe error rendering and a controlled argument size budget. Avoid storing raw command lines in logs or evidence.
- Do not implement a recovery policy that silently replaces invalid required values with defaults. A missing optional value and an explicitly invalid value are different. Fail before side effects and do not claim success on a failure path.
- Do not enable arbitrary argument-file reading or external configuration loading as a convenience without specifying trust, bounds and precedence. Those are later topics.

## 14. Guided practical coding exercises

All exercises in §§14–16 use Python 3.13, standard library, synthetic argument lists and the scratch workspace from §3. No real data files should be opened or modified. For each, record the input token list, expected outcome, observed output/status, failure diagnosis and final test result. If a case fails, reduce it to a minimal example and rerun related regression cases. Delete only learner-created scratch fixtures when finished.

### G1 — Add a bounded worker-count option (beginner)

Purpose: distinguish conversion, defaults and domain validation. Prerequisites: D2–D4 and Module 06. Problem: extend a copy of D4 with `--workers`, default 1, integer 1–8. This is only a plan value; no threads or subprocesses should be launched. Print `workers=<number>` on valid parsing. For `[]`, predict `workers=1`; for `['--workers','8']`, predict `workers=8`; reject 0, 9, `two`, and a missing value with status 2.

Guidance: first register `type=int`; observe that 0 passes conversion; implement a new converter following D4's structure; keep the error message about workers, not limits. Trace the token → int → range → namespace transitions. Hint 1: a default integer is already converted. Hint 2: check `1 <= number <= 8` explicitly. Do not use assert. Test both bounds and the absent case; check that invalid input produces no worker plan. Deliver the scratch script and a six-case evidence table. Pass when all cases match and you can explain why no worker is actually started. The extra state is one small integer; the exercise does not introduce concurrency or a runtime capacity claim.

### G2 — Design clear help and a required destination (beginner–intermediate)

Purpose: design a discoverable interface and detect grammar errors. Prerequisites: D3 and D5. Write a parser for `inspect INPUT --format {text,json} --report OUTPUT`. `--report` is mandatory; `--format` defaults to text. Only display a plan; do not write a report. For `['sample.csv','--report','out.txt']`, expect a namespace with format text. For `['sample.csv','--report','out.txt','--format','json']`, expect json. `--help` should show required destination, choices and the preview-only behavior. Missing report and invalid choice fail with status 2. Add one unknown option test.

Guidance: specify `description`, `metavar` and meaningful help for each field, disable abbreviation, and use `format_help()` to check key fragments. Hint: optional syntax can still be mandatory via `required=True`. Trace help separately from normal parsing. Deliver a short command contract, script and six observations. Pass when valid cases work, help is informative and invalid invocations have no normal plan or file changes. Do not compare complete wrapped usage strings. Resource cost is small; no report is opened.

### G3 — Separate a summary command from a conversion command (intermediate)

Purpose: practice subparser isolation and dispatch. Prerequisites: D6 and D8. Extend a copy of D6 with commands `summary INPUT --limit COUNT` and `convert INPUT --output OUTPUT`. Summary uses default 10 and bounds 1–1000; convert requires destination. Return a simple dictionary identifying the command and parameters, print it as JSON, and do not process files. For `['summary','orders.csv','--limit','2']`, expect command summary and limit 2. For `['convert','orders.csv','--output','report.json']`, expect command convert and output report.json.

Guidance: draw two separate grammars, bind known functions with `set_defaults`, call the selected handler only after parsing. Reject no command, unknown command, missing output and summary-only option on convert. Test subcommand help and top-level help; ensure both commands' parsers disallow abbreviated long options. Hint: `dest` stores the selected command, and the returned namespace contains attributes for the selected branch. Deliver a parser, two pure handlers and tests with output/status. Pass when all cases match and you can explain why a handler must not read global `sys.argv`. No file handles are acquired.

## 15. Independent programming exercises

Attempt these without AI-generated implementations or complete solutions. You may consult the API help and this lesson after your initial attempt. All examples are contracts, not starter implementations; use the same safety and evidence requirements as §14.

### I1 — Bounded log-inspection plan (intermediate)

Design `log_plan INPUT --level {INFO,WARNING,ERROR} --max-lines COUNT [--include-context]`. Level defaults to ERROR; maximum lines defaults to 100 and must be 1–1000. `--include-context` is false when absent. Emit JSON with fields `action` (always `plan`), `input`, `level`, `max_lines`, `include_context`. Do not read a log. For `['synthetic.log','--level','WARNING','--max-lines','1','--include-context']` the output data must contain WARNING, 1, true. Check defaults, both range boundaries, 0, 1001, invalid level, missing input, unknown option and help. Include a filename with a space as one token. Hints in order: declare grammar; distinguish `int` conversion and domain; separate pure plan constructor; test using `main(list)`. Deliver contract, implementation and tests; pass only if each expected status and semantic output matches and no log was opened. State the cost model in terms of arguments, not log size.

### I2 — Cross-field validation for batch partitioning (intermediate)

Design `partition_plan INPUT --start N --stop N [--chunk-size N]`. Required start and stop are integers; use half-open interval `[start, stop)`; `0 <= start < stop <= 1000`; chunk size defaults to 10 and must be 1–100. Also require `chunk_size <= stop - start`. Report `records=stop-start` and `chunks=(records+chunk_size-1)//chunk_size`. For start 3, stop 14, chunk-size 4, expect 11 records and 3 chunks (4 + 4 + 3). For start 0, stop 10 with omitted chunk size expect 10 records, 1 chunk. Reject reversed or equal endpoints, negative start, stop 1001, chunk size 0, chunk greater than interval, missing endpoint, nonnumeric value. Do not iterate through records or allocate a list of chunks. Hints: validate individual values first; check the interval before computing derived quantities; parser error can report a cross-field violation. Test arithmetic by hand and with independent expectations; provide a decision table and a short explanation of why a valid integer can still produce an invalid interval. Pass when all checks and calculations match; do not use assert for external validation.

### I3 — Refactor a fragile parser (intermediate–challenging)

Suppose a legacy script reads `sys.argv[1]` for input and `int(sys.argv[2])` for count, prints a result and uses a broad exception handler that prints `OK` even on error. Replace the design with a testable interface `preview INPUT --count COUNT`, count required, 1–100; no file I/O. `--help` must succeed; missing input/count, invalid integer, out-of-range values and unknown options must fail; valid input produces exactly one JSON plan. Preserve spaces in filename tokens. Do not implement the original unsafe failure suppression even for comparison; describe the defects on paper. Hint: choose explicit `main(argv=None)`, use a main guard and validate before constructing results. Write tests for direct calls and a real script invocation, including zero stdout on errors and absence of created files. Deliver a before/after design explanation, tests and code. Deliberately remove one range check in a disposable copy and prove a test catches it; restore and retest. Pass when you can defend each change and failure is not reported as success. Keep the mutation isolated from the original file.

## 16. Integrated mini-project — Data-tool invocation planner

### Purpose and boundaries

Create a small CLI for planning data-quality operations before the module's actual CSV-to-JSON project. This is a learner-created scratch implementation, not a new canonical repository or a replacement for `Projects/01-csv-to-json-cli-with-malformed-record-handling.md`. Use C01 functions, Module 06 validation, File 12 path safety and the SC02 format contracts. Difficulty: intermediate. Estimated effort: 60–120 minutes, depending on prior practice.

### Functional contract

| Operation | Invocation grammar | Plan behavior |
|---|---|---|
| inspect | `inspect INPUT --format {csv,json,jsonl} [--limit COUNT]` | Describe format and record budget |
| convert | `convert INPUT --output OUTPUT [--mode {strict,quarantine}] [--limit COUNT]` | Describe CSV-to-JSON conversion and policy |

Both limits are integer 1–1000, default 10. Inspect format is required. Convert output is required; mode defaults to strict. Each command has its own grammar, help and known handler. Disallow abbreviated long options. Reject empty path tokens and direct lexical path equality for convert. These are preview-only checks. Do not open, resolve, inspect, create, truncate or modify application data paths. No network, subprocesses (except your isolated integration tests), real inputs or secrets. The grammar should reject unexpected arguments rather than passing them silently.

Define an output dictionary containing `action: 'plan'`, `command`, `input`, `limit` and command-specific fields (`format` or `output` and `mode`). Print one JSON document on successful planning. Help exits normally without data output; usage errors produce a diagnostic and no plan. Example semantic outputs (whitespace may differ):

```json
{"action":"plan","command":"inspect","input":"data.jsonl","limit":2,"format":"jsonl"}
```

```json
{"action":"plan","command":"convert","input":"orders.csv","limit":10,"output":"out.json","mode":"strict"}
```

### Implementation process

1. Write acceptance cases before writing code; include at least one success and one failure per command.
2. Draw parser and handler boundaries. Design `build_parser`, command dispatch, shared range converter, cross-field validation and `main(argv=None)`.
3. Implement and test the simplest valid inspect command. Add convert only after inspect passes.
4. Test defaults, minimum and maximum, missing required fields, incorrect choices, malformed numbers, unknown command/option, abbreviated options, path equality and help at both levels.
5. Capture actual return status and parsed JSON for a real local invocation. Verify synthetic existing input/output bytes are unchanged and a missing output remains missing on both success and failure.
6. Review code for accidental side effects, secret exposure, repeated parsing, global mutable state and misleading success messages. Mutate one guard in a separate scratch copy; restore after observing a failure.

### Acceptance criteria and evidence

| Check | Acceptance |
|---|---|
| Grammar | Both valid operations accepted; unknown and missing commands fail |
| Conversion | Bounds 1/1000 accepted; 0/1001 and malformed values rejected |
| Policy | Strict default, explicit quarantine, invalid choice rejected |
| Help | Top and command-specific help describe required arguments and preview nature |
| Isolation | No plan printed on invalid invocation, no files touched on any path |
| Testability | `main(list)` works independently of global process args; import has no application side effects |
| Reproducibility | Record interpreter, commands, expected/observed status, test output and remaining limitations |
| Independence | Explain every branch and reproduce a changed command without AI |

Deliver a scratch script, test script, input/output contract, brief architecture note, test transcript and a short review. Do not submit a copied D8 as the mini-project; the subcommand design and separate operation schemas must be your own work. No exact memory or runtime claim is required. Explain how real conversion would inherit File 12's authorized path checks, File 03's CSV parsing, File 04's JSON serialization and Files 10–11's resource limits. Do not implement that real converter here.

## 17. Industry applications and downstream integration

The same invocation boundary occurs in software builds, data jobs, model workflows and infrastructure tooling. In software engineering, CLIs let developers specify targets and run test subsets. In data engineering, a job can specify source, sink, processing policy and limits. In ML engineering, an evaluation launcher might accept a checkpoint identifier, dataset split and seed. In MLOps, a batch scoring job may accept a model version and an approved input location. In DevOps, a deployment planner may accept environment and dry-run flags. In generative AI and agent engineering, offline evaluation tools can accept a model identifier, sample cap and evaluation profile. AI infrastructure tooling can accept non-sensitive benchmark settings and produce machine-readable plans.

In each case, parsing is the first boundary, not the whole system. A model name may be syntactically valid but unavailable or unauthorized; a positive batch size may exceed GPU capacity; a dataset path may exist but be disallowed; a cloud operation may be costly. Validate at the appropriate resource boundary, use explicit defaults and do not let a convenient interface imply permission to execute. Prefer a preview command before costly or irreversible operations, and document exactly what preview checks and what it cannot verify.

Stage-level connections: personal-expense-ledger-cli uses path and operation selection; log-investigation-and-reliability-cli uses filters and limits; data-quality-and-transformation-pipeline uses input/output and recovery policies; the streaming log toolkit uses processing budgets; reusable validation library exposes independent core functions rather than parsing CLI arguments internally. The module CSV-to-JSON project should reuse the design pattern, not blindly paste a plan-only function as a converter. Keep machine-readable output separate from diagnostics when File 07 introduces stream contracts.

## 18. AI-assisted coding verification and reproducible evidence

Before asking AI for help, write the intended grammar, defaults, boundaries and expected failures. Predict how `parse_args` will consume tokens. Ask for targeted explanations, not a full independent solution. If AI suggests a parser, check the version-specific API, then independently verify each argument and the actual error paths. An AI-generated parser can look plausible while silently accepting abbreviations, using `type=bool`, overriding defaults, or opening files prematurely. It may change tests to accept a defect instead of fixing code.

Use a review sequence: inspect the diff; explain each declaration; check that no custom type converter performs I/O; run original tests unchanged; add independent boundary cases; mutate a guard in a disposable copy; restore and rerun. Never remove tests or mock the entire parser merely to obtain a green result. For the plan-only contract, inspect data-file bytes before and after; do not trust the word “dry-run” in generated code. Reproduce one modified grammar without AI assistance and defend why it is safe within scope.

Evidence template (adapt to actual approved shared template when available):

| Field | Learner record |
|---|---|
| Lesson and exercise ID | |
| Interpreter version/executable and OS | |
| Dependencies | Standard library or actual deviations |
| Synthetic input token list | |
| Expected semantic result, status and stream | |
| Actual result/status and command | |
| Negative tests and boundary cases | |
| Source/output preservation check | |
| Mutation, observed failure, restoration/regression | |
| AI assistance used and independent defense | |
| Unverified platforms or behavior | |
| Status | not started / in progress / blocked / passed with evidence |

Record only sanitized synthetic arguments and outputs. Evidence of execution means observed commands and results, not the expected sample in this file. Running normal and optimized tests is useful for validating that external checks do not depend on assertions; it is not a security certification. A failing mandatory case must be repaired and rerun rather than averaged away.

## 19. Knowledge assessment, mastery verification and handoff

Answer without looking at the code first. Then use a small experiment to verify uncertain answers. These questions are retrieval practice; the independent exercises and mini-project should be completed without provided full solutions.

1. What is a CLI, and how is it different from a shell?
2. What is the meaning of `sys.argv[0]` and `sys.argv[1:]`?
3. Why is a quoted filename with spaces one token, and why does manually splitting a string break this?
4. What are interpreter switches versus script arguments?
5. What is the difference between a positional, option and flag?
6. Can a named option be required? Show a declaration.
7. What does `parse_args()` return? What happens when `parse_args([])` is used?
8. How do `default`, `type`, `choices` and `action` differ?
9. Why is `type=bool` inappropriate for a textual false token?
10. What is `nargs`, and how do `?`, `*` and `+` differ?
11. Why can `int('0')` succeed yet the CLI reject 0?
12. How should a parser report a relationship violation between two arguments?
13. What does `allow_abbrev=False` prevent? Why is it useful for automation?
14. How can you pass an option-looking filename safely as a positional?
15. What is the difference between `format_help` and parsing `--help`?
16. What are the usual status codes for help and invalid usage? Why should you not catch every `BaseException`?
17. What does a subparser do? Why might `set_defaults(handler=...)` help dispatch?
18. Why is successful `Path` conversion not file-access authorization?
19. Why can opening output files during argument parsing cause damage even if parsing subsequently fails?
20. How do you independently test a CLI without relying on global `sys.argv`, and how do you verify actual process behavior?

Answer cues, to read after attempting: (1–4) separate launch, interpreter and script boundaries; tokens are strings and quoting is interpreted by a shell. (5–10) grammar determines roles, actions and cardinality; required syntax differs from naming, defaults are not external validation, `bool` uses truthiness. (11–14) validate domain separately, report cross-field errors at the boundary, disable unintended prefixes, use `--` with options before it. (15–17) formatting does not terminate, help typically exits 0 and usage error 2, dispatch known local functions for the selected grammar. (18–20) no I/O authorization from parsing, avoid side-effecting converters, inject lists and use isolated subprocess tests for actual statuses.

Provisional mastery gate (subject to the actual stage governance):

- Explain the complete token-to-plan flow without notes, including the difference between syntactic and semantic validation.
- Independently build a parser with required input/output, a mode choice, a bounded integer and help; verify default and explicit values.
- Demonstrate at least two invalid invocations, help and a boundary case with no application file side effects; distinguish expected output from observed evidence.
- Pass the supplied T1 suite in normal and optimized mode; explain what its process tests do and do not verify.
- Complete G1–G3 and I1–I3; complete the mini-project acceptance table with independently written tests and a successful mutation/restoration check.
- Teach back how the real converter would validate file paths and enforce record budgets after parsing. If blocked, revisit the smallest prerequisite or lesson section, repair and rerun tests. Do not mark learner mastery based solely on reading.

Next scheduled lesson: [`07-standard-streams-and-exit-codes.md`](07-standard-streams-and-exit-codes.md) in the same subcategory. It will expand the preview of standard streams, shell redirection and explicit success/failure statuses. Then File 08 covers logging and File 09 covers configuration. Advance only after the relevant mastery and curriculum review requirements are satisfied.
