# TOML, tomllib and configparser

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC05-Security-Identifiers-and-Configuration  
> **File:** 14-tomllib-and-configparser.md  
> **Sequence:** 48/88 in category; 16/26 in module  
> **Teaching baseline:** Python 3.13; standard library only  
> **Suggested study time:** 4–6 hours, plus independent project practice.

## 1. Purpose, scope and readiness

A dataset-validation program can run against a sample dataset with a limit of 100 records during development, then use a different batch size or timeout in another environment. You should not need to edit its algorithms to change these settings. Instead, the application reads configuration, checks that the settings are valid, and gives its computation a consistent set of typed values. That separation makes a program easier to deploy, test, reproduce and debug.

This lesson extends Module 07's environment and CLI configuration foundations with two file formats: TOML and INI. You will learn their parsing models, type differences and error behavior, then design a loader whose result is independent of the file format. The lesson also connects Module 06 boundary validation and resource cleanup, Module 14 numeric types, portable paths and secure identifiers. It prepares you for configuration-driven HTTP clients and the standard-library toolkit project. Enterprise secret stores, configuration-distribution services, schema migrations at scale, package publishing and dynamic service discovery belong to later coverage.

### Prerequisite diagnostic

Perform these tasks without copying a solution. If a task fails, revise its prerequisite before beginning the lab.

| Task | Required competency | Revision |
|---|---|---|
| Merge two dictionaries that share a key; explain which value survives. | Mapping operations | C01 dictionaries |
| Predict `bool('false')`, `int('10')` and `isinstance(True, int)`. | Types and conversion | C01 numeric/string types |
| Read UTF-8 text with a context manager and explain what closes. | File ownership | 06.05, 07.01, 07.05 |
| Distinguish invalid input from a missing file. | Exceptions | 06.01–08 |
| Explain why a missing environment variable differs from an empty string. | Environment configuration | 07.09 |
| Parse an optional CLI argument without overwriting a default when absent. | argparse | 07.06 |
| Create a private temporary directory and a child `Path`. | Local filesystem | 14.09, 14.17 |
| Explain why a secret key must not appear in a configuration example or log. | Secret handling | 14.12 |

### Learning outcomes

After practice you should be able to choose a format based on its data model and consumers; read TOML using `load` or `loads`; read and write INI using `ConfigParser`; interpret tables, sections and typed getters; diagnose interpolation and duplicate-key problems; design a deterministic precedence policy with provenance; distinguish parse success from schema validity; reject unsafe, excessive and conflicting settings; and test a configuration component independently. Demonstrate these skills rather than merely recognizing the API names.

### Environment and safety

Use `python --version` and a maintained Python 3.13 patch release. On Windows use the intended interpreter (for example `py -3.13` when installed). All examples use synthetic data and need no network, package installation, admin privileges or real credentials. Save scratch scripts in a private practice directory outside the curriculum. Avoid names such as `tomllib.py`, `configparser.py`, `argparse.py` and `dataclasses.py` that shadow imports. Every standalone Python block runs independently. For the lab, save the three named scripts in the same scratch directory. Output blocks are predictions, not a record of your execution. Never point these exercises at a real application config, commit a real token or print your full environment. Temporary directories created by the examples own their files and clean them up on normal exit or ordinary exceptions.

## 2. Configuration as an engineering boundary

Configuration is data that selects application behavior without changing program source. A configuration file stores settings in a durable textual representation. A parser converts that representation into Python objects. A schema defines which objects are acceptable: field names, types, ranges, relationships and defaults. An effective configuration is the validated result after all authorized sources have been combined. Provenance records where each chosen value originated, without necessarily recording the raw input.

A useful model is a restaurant recipe: code defines the procedure; configuration selects the number of servings and approved ingredients. The recipe still needs to reject impossible quantities. A syntactically correct value can be operationally dangerous. For instance `workers = 1000000` might be a valid integer but an unreasonable process count. An API timeout of zero might be legal syntax but invalid for a particular client. The configuration layer is not a substitute for authentication or authorization.

```text
trusted defaults      file bytes          environment       CLI arguments
      |                   |                    |                  |
      |              decode + parse       text values       text values
      |                   |                    |                  |
      +-------------------+--------------------+------------------+
                          |
               validate each supplied value
                          |
                merge by documented policy
                          |
          check required keys + cross-field invariants
                          |
            typed settings + source labels (snapshot)
                          |
             compute / process / connect / report
```

Configuration failures belong before resource acquisition or side effects whenever possible. A program that discovers an invalid batch size after writing half a dataset has a harder recovery problem. Load once at startup; pass the typed settings into functions; do not scatter file reads throughout inner loops. A reload is a separate design: build and validate a candidate, then publish it as a coherent snapshot. Do not mutate live settings field by field while another operation uses them.

| Term | Example | Why it matters |
|---|---|---|
| Default | `limit=100` | Deliberate behavior when no override exists |
| Required field | `dataset` | Cannot run without an effective value |
| Optional field | `mode` with default `validate` | Absence has defined meaning |
| Syntax error | Missing closing bracket | Parser cannot construct the intended representation |
| Semantic error | `batch_size > limit` | Parsed values violate application rules |
| Override | CLI supplies a different limit | Needs deterministic precedence |
| Secret | Access token or shared key | Different confidentiality and lifecycle requirements |

Formats are not interchangeable merely because they all contain keys and values. TOML 1.0 has a defined typed data model. INI describes a family of section-based text formats; `configparser` supplies one configurable dialect. JSON is useful for structured machine exchange but standard JSON lacks comments; CSV is useful for tabular records, not nested application policies. Environment variables and CLI flags can complement files, but complex nested structures are awkward to represent there. Avoid inventing custom parsing rules with `split('=')`: delimiters, escaping, comments, whitespace and repeated keys create subtle bugs.

## 3. TOML structure and types

TOML stands for Tom's Obvious, Minimal Language. It represents structured data through keys, values, tables and arrays. In Python 3.13 the supported specification is TOML 1.0.0. It is case-sensitive and uses UTF-8. Keys on the left identify fields; values on the right carry data. A `#` outside a string introduces a comment. A table header changes the current table for following assignments. Dotted keys create nested structures. Arrays of tables represent sequences of record-like structures.

Consider this synthetic configuration:

```toml
# Local dataset job, not an actual deployment
schema_version = 1
[app]
dataset = "sample"
limit = 25
batch_size = 5
enabled = true
ratio = 0.125
labels = ["train", "validation"]
[app.output]
format = "json"
options = { indent = 2, sort_keys = true }
[[checks]]
name = "schema"
required = true
[[checks]]
name = "duplicates"
required = false
```

Read this top to bottom. The top-level `schema_version` is separate from `app`. The nested table `app.output` becomes a dictionary under `app`. Each `[[checks]]` appends another table to a list. The outer table does not automatically apply to `checks`. The guided lab later defines a deliberately smaller schema; it would reject this broader example, even though it is valid TOML.

| TOML value | Python type (default parser) | Example |
|---|---|---|
| String | `str` | `"demo"`, `'demo'` |
| Integer | `int` | `42`, `0xFF`, `1_000` |
| Float | `float` | `0.25`, `1e3`, `inf`, `nan` |
| Boolean | `bool` | `true`, `false` (lowercase) |
| Array | `list` | `[1, "a", false]` |
| Table or inline table | `dict` | `[app]`, `{ x = 1 }` |
| Array of tables | `list` of `dict` | `[[checks]]` |
| Offset date-time | `datetime.datetime` with tzinfo | `2026-12-11T10:00:00Z` |
| Local date-time | naive `datetime.datetime` | `2026-12-11T10:00:00` |
| Local date | `datetime.date` | `2026-12-11` |
| Local time | `datetime.time` | `10:00:00` |

There is no TOML null literal. Missing, empty string, false and zero are distinct states. TOML arrays can contain different value types; a schema may still demand a homogeneous list. Date-time parsing does not imply timezone conversion to your local time. A local date-time is not an unambiguous instant; apply the earlier datetime lesson's rules before using it for scheduling. TOML allows non-finite floats; a timeout, threshold or percentage normally requires a finite-number check. TOML integers and floats have format-level constraints; applications must additionally enforce their own numeric bounds, including database integer limits if relevant.

Strings with double quotes interpret TOML escape sequences, while single-quoted literal strings do not. For a Windows-looking path represented as TOML data, `path = 'C:\demo\input'` avoids treating backslashes as escapes. That is still just a string: do not assume it exists or is a native path on the current host. Triple-quoted strings support multiline content; avoid treating arbitrary configuration text as executable code. Dotted bare keys (`app.limit`) nest mappings; quoted keys containing a period can instead be literal names. Redefinition of a key or a table in a way forbidden by the grammar is invalid, not a precedence feature. Override across separately parsed layers, not by duplicating a key in a TOML document.

### Demonstration 1 — Typed parsing and nested lookup

```python
import tomllib

text = '''schema_version = 1
[app]
dataset = "sample"
limit = 25
enabled = false
labels = ["train", "validation"]
[app.output]
format = "json"
[[checks]]
name = "schema"
[[checks]]
name = "duplicates"
'''
config = tomllib.loads(text)
print(config['app']['limit'], type(config['app']['limit']).__name__)
print(config['app']['enabled'], type(config['app']['enabled']).__name__)
print(config['app']['output']['format'])
print([check['name'] for check in config['checks']])
```

Expected:

```text
25 int
False bool
json
['schema', 'duplicates']
```

Trace: `loads` reads the string, tracks the active table, constructs dictionaries and lists, and converts literals according to the grammar. The result is an ordinary mutable Python mapping. `config['app']` selects the nested dictionary; the second subscript retrieves its field. No automatic application schema or immutability is provided. A misspelled subscript raises `KeyError`, not a TOML parse exception.

### Demonstration 2 — Exact decimals and date-time types

```python
import tomllib
from decimal import Decimal

config = tomllib.loads('''rate = 0.10
when = 2026-12-11T10:00:00Z
local = 2026-12-11T10:00:00
 day = 2026-12-11
clock = 10:00:00
''', parse_float=Decimal)
print(config['rate'], type(config['rate']).__name__)
print(config['when'].utcoffset().total_seconds() == 0)
print(config['local'].tzinfo is None)
print(type(config['day']).__name__, type(config['clock']).__name__)
```

Expected:

```text
0.10 Decimal
True
True
date time
```

The `parse_float` callback receives the textual float token. Passing `Decimal` retains decimal representation rather than using binary floating point. It is not a general callback for integers or strings. It must not return a list or dictionary. You still need scale, range and finiteness checks and explicit rounding policy. A decimal parser may also accept non-finite inputs; type alone is not a constraint.

## 4. The tomllib API and its limitations

`tomllib` ships with Python 3.11 and later. It is a reader, not a writer. There is no `tomllib.dump()` or `tomllib.dumps()`. The API deliberately produces ordinary Python objects rather than a lossless editable syntax tree containing comments and whitespace.

| API | Input and important parameters | Return / failure |
|---|---|---|
| `tomllib.load(fp, /, *, parse_float=float)` | Readable **binary** file object; optional float conversion callback | `dict`; invalid grammar raises `TOMLDecodeError`; reading/decoding can raise other exceptions |
| `tomllib.loads(s, /, *, parse_float=float)` | Python `str` containing TOML | `dict`; invalid grammar raises `TOMLDecodeError` |
| `tomllib.TOMLDecodeError` | Exception class derived from `ValueError` | Catch expected grammar errors; don't depend on exact message text |

The slash in the signature marks positional-only input, and `*` makes following arguments keyword-only. `load` does not close your file; the owning `with` statement does. Internally the parser consumes text, recognizes tokens and nested structures and returns a new object graph. Its input is read into memory; it is not a streaming record-processing API. Conversion callbacks run as part of parsing, so only supply trusted functions with a known cost. Syntax validity does not provide schema validity, authorization or safety of the values.

### Demonstration 3 — Read a file using the correct mode

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import tomllib

with TemporaryDirectory() as directory:
    path = Path(directory) / 'sample.toml'
    path.write_text('limit = 10\n', encoding='utf-8')
    with path.open('rb') as stream:
        config = tomllib.load(stream)
    print(config['limit'], stream.closed)
    print(hasattr(tomllib, 'dump'))
```

Expected:

```text
10 True
False
```

In contrast, `loads` consumes decoded text already in memory. For a bounded loader, read at most `max_bytes + 1` using binary mode, reject oversize data, decode strictly, then call `loads`. Checking file size only through metadata is not sufficient if the file changes during the read. This is a byte limit, not an exact memory or execution-time limit. For untrusted hostile data use suitable isolation and resource quotas in addition to input size bounds; this course uses small trusted files. Ordinary path selection and byte limits do not defend against hostile symlinks, special files or a concurrently modified filesystem.

### Demonstration 4 — Syntax and schema errors differ

```python
import math
import tomllib

for text in ['limit = 10\nlimit = 20', 'enabled = True', 'limit = "10"']:
    try:
        result = tomllib.loads(text)
    except tomllib.TOMLDecodeError:
        print('syntax rejected')
    else:
        print('valid syntax:', type(result['limit']).__name__)
print(math.isfinite(tomllib.loads('ratio = nan')['ratio']))
```

Expected:

```text
syntax rejected
syntax rejected
valid syntax: str
False
```

A quoted number is valid TOML but a schema requiring an integer must reject it. An absent key can be tested with `key in mapping` before lookup. Do not automatically cast all TOML values using `int` or `bool`: that erases useful evidence of a type mismatch. When writing TOML is required, use a vetted TOML-writing library or maintain a trusted static template; style-preserving editors are a separate capability. Evaluate dependency provenance, supported TOML versions and round-trip requirements before adoption. No third-party writer is installed here. Writing a known constant demonstration string is not a general-purpose TOML serializer. Never interpolate arbitrary user input into TOML syntax without a correct serializer.

## 5. INI configuration with ConfigParser

INI-style configuration stores named sections and options, normally as strings. The format is familiar from legacy tools and simple application settings. It lacks a single universal grammar; a different program might interpret the same characters differently. Python's `ConfigParser` accepts explicit configuration of delimiters, comments, default values, interpolation and duplicate handling.

```ini
# Synthetic example
[DEFAULT]
limit = 100
[app]
dataset = sample
enabled = false
batch_size = 10
ratio = 0.25
```

Unlike TOML, `limit` and `enabled` are still strings in the parser's normal mapping interface. A typed getter converts a string at retrieval time. Section names are case-sensitive by default, while option names are normally normalized to lowercase; setting `parser.optionxform = str` before reading preserves case. Leading/trailing whitespace in option names and values is treated according to the parser's grammar. Quotes in INI values are ordinarily characters, not TOML-style string delimiters. A literal `dataset = "sample"` returns a string including the quote characters. `:` and `=` are default delimiters; comment prefixes normally include `#` and `;` for whole lines. Inline comments are disabled by default. Indented continuation lines can create multiline values; `empty_lines_in_values=False` changes treatment of blank lines, not all continuations. Validate the resulting strings when single-line scalar values are required.

### Demonstration 5 — Typed getters and Boolean conversion

```python
import configparser

parser = configparser.ConfigParser(interpolation=None)
parser.read_string('[app]\nLimit=10\nenabled=off\nratio=0.25\n')
print(parser['app']['limit'], type(parser['app']['limit']).__name__)
print(parser.getint('app', 'LIMIT'), parser.getboolean('app', 'enabled'))
print(parser.getfloat('app', 'ratio'))
print(bool(parser['app']['enabled']))
```

Expected:

```text
10 str
10 False
0.25
True
```

`bool('off')` is true because a nonempty string is truthy. The Boolean getter recognizes `1`, `yes`, `true`, `on` and `0`, `no`, `false`, `off` without regard to case. Other values raise `ValueError`. `getint` and `getfloat` perform Python numeric conversion, not application range validation. Depending on the converter, accepted syntax may include signs, whitespace, underscores or non-finite floats. Specify a narrower grammar if operators need consistent behavior across sources.

### API reference and lifecycle

| API | Important arguments | Return / behavior |
|---|---|---|
| `ConfigParser(...)` | `strict=True`, `interpolation=...`, `allow_no_value=False`, `empty_lines_in_values=True`, `defaults=None`, `converters={}` among options | Parser instance with mutable state |
| `read(filenames, encoding=None)` | Path or iterable of paths | List of successfully read filenames; missing/unopenable files can be ignored; parse errors can propagate |
| `read_file(f, source=None)` | Iterable yielding text lines | Populates parser; caller owns file; failures propagate |
| `read_string(string, source='<string>')` | Text document | Populates parser; not a new dict return value |
| `read_dict(dictionary, source='<dict>')` | Nested mapping | Populates parser; values converted to strings |
| `sections()`, `defaults()` | None | Section names excluding DEFAULT; default mapping respectively |
| `get(section, option, *, raw=False, vars=None, fallback=...)` | Optional raw mode, override variables, missing-value fallback | Text normally; missing section/option error unless fallback applies |
| `getint`, `getfloat`, `getboolean` | Same retrieval options | Converted present value; invalid conversion raises `ValueError`; fallback returned as supplied |
| `set(section, option, value)` | String values and existing section | Mutates parser |
| `write(fileobject, space_around_delimiters=True)` | Text stream | Writes generated INI; not a style-preserving editor |

`parser['app']` is a live section proxy, not an independent copy. Updating it changes parser state. Calling `dict(parser['app'])` produces a new dictionary of effective string values (potentially inherited or interpolated). If the original source must be audited, retain a suitable source label or approved copy separately. Do not assume failed parsing leaves parser unchanged. Use a fresh parser for every candidate load and discard it if parsing fails. Parser state is not a transaction.

### Demonstration 6 — Defaults, fallback and mutable proxies

```python
import configparser

p = configparser.ConfigParser(interpolation=None)
p.read_string('[DEFAULT]\nlimit=12\n[app]\ndataset=demo\n')
print(p.sections(), p.getint('app', 'limit', fallback=100))
print(p.getint('app', 'missing', fallback='20'), type(p.getint('app', 'missing', fallback='20')).__name__)
section = p['app']
section['limit'] = '25'
copy = dict(section)
copy['limit'] = '50'
print(p.getint('app', 'limit'))
del section['limit']
print(p.getint('app', 'limit'))
```

Expected:

```text
['app'] 12
20 str
25
12
```

The section's explicit option overrides the inherited value. Deletion exposes the inherited default again. `fallback` is used only when the requested value is unavailable, so it cannot override an existing inherited default. In the typed getter example the fallback string is not converted. Supply typed defaults deliberately, and do not expect a fallback to repair malformed present input. Retrieval `vars` can override section/default lookups; it is another potential precedence source. Keep it out of the main application policy unless explicitly needed.

### Demonstration 7 — Required file versus optional overlays

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import configparser

with TemporaryDirectory() as directory:
    root = Path(directory)
    base = root / 'base.ini'
    site = root / 'site.ini'
    base.write_text('[app]\nlimit=10\nmode=validate\n', encoding='utf-8')
    site.write_text('[app]\nlimit=20\n', encoding='utf-8')
    p = configparser.ConfigParser(interpolation=None, strict=True)
    with base.open(encoding='utf-8') as stream:
        p.read_file(stream)
    loaded = p.read([root / 'absent.ini', site], encoding='utf-8')
    print([Path(name).name for name in loaded])
    print(p.getint('app', 'limit'), p.get('app', 'mode'))
```

Expected:

```text
['site.ini']
20 validate
```

The required file is opened explicitly; absence raises an I/O exception. The optional file list permits missing files, so `read` returns the successful paths. Later sources replace overlapping options and retain earlier non-overlapping ones. `strict=True` detects duplicates inside a single source; it does not ban overriding across multiple sources. For an important optional file, inspect the returned list and distinguish intended absence from a read failure using a separately defined policy. Our lab uses exactly one required file and explicit in-memory layers instead of relying on these merge semantics, because it needs provenance and validation of every supplied layer.

## 6. Interpolation: convenience and hidden dependencies

Interpolation substitutes references to other options when values are retrieved. It is not environment expansion or arbitrary Python execution. Default `BasicInterpolation` supports `%(name)s` references and `%%` for a literal percent. `ExtendedInterpolation` supports `${option}` and `${section:option}` references, with `$$` for a literal dollar. References can be inherited, chained or unresolved; cycles and excessive expansion depth are errors. A successfully parsed document can fail later when an interpolated value is accessed. Interpolation also introduces dependencies across settings that may change the effective value unexpectedly.

### Demonstration 8 — Basic, raw and disabled interpolation

```python
import configparser

text = '[app]\nroot=demo\noutput=%(root)s/results\npercent=50%%\n'
basic = configparser.ConfigParser()
basic.read_string(text)
plain = configparser.ConfigParser(interpolation=None)
plain.read_string(text)
print(basic.get('app', 'output'), basic.get('app', 'percent'))
print(basic.get('app', 'output', raw=True))
print(plain.get('app', 'percent'))
```

Expected:

```text
demo/results 50%
%(root)s/results
50%%
```

### Demonstration 9 — Extended interpolation and missing references

```python
import configparser

p = configparser.ConfigParser(interpolation=configparser.ExtendedInterpolation())
p.read_string('[paths]\nroot=demo\n[app]\noutput=${paths:root}/results\nbroken=${missing}\n')
print(p.get('app', 'output'))
try:
    p.get('app', 'broken')
except configparser.InterpolationMissingOptionError:
    print('missing reference rejected')
```

Expected:

```text
demo/results
missing reference rejected
```

A path string constructed through interpolation is still not a validated path. It can contain an absolute path or traversal segment. Perform authorization and path checks separately. For configs shared across tools, disable interpolation unless required by an explicit dialect. If enabled, inspect effective values, document reference scope, bound resource use and validate resolved values; do not expand a secret into a diagnostic string. TOML has no corresponding standard automatic interpolation syntax. For example a TOML string `"${HOME}"` remains a literal string unless your application implements an expansion policy. The guided loader disables INI interpolation, rejects nonempty inherited defaults, and accepts only an allowlist of scalar fields.

### Demonstration 10 — Write generated INI and read it back

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import configparser

with TemporaryDirectory() as directory:
    path = Path(directory) / 'generated.ini'
    p = configparser.ConfigParser(interpolation=None)
    p.read_dict({'app': {'limit': '15', 'enabled': 'true'}})
    with path.open('x', encoding='utf-8') as stream:
        p.write(stream)
    restored = configparser.ConfigParser(interpolation=None)
    with path.open(encoding='utf-8') as stream:
        restored.read_file(stream)
    print(restored.getint('app', 'limit'), restored.getboolean('app', 'enabled'))
```

Expected:

```text
15 True
```

Exclusive creation (`x`) prevents accidental replacement. This example writes only generated, known-safe data to a fresh private directory. It does not preserve original comments or formatting. A generated INI needs compatible reader settings; not every possible parser state is a valid interoperable INI document. Python 3.14 adds `InvalidWriteError` for certain writes that cannot be parsed back correctly. For actual controlled updates, design a separate write operation, validate serialized output, use same-directory temporary replacement where appropriate, and handle failures and concurrent writers. File replacement is not automatically crash durable. Do not store secrets in generated configs.

### Demonstration 11 — Failure taxonomy

```python
import configparser

for text in ['limit=2', '[app]\nlimit=2\nlimit=3', '[app]\nlimit=abc']:
    p = configparser.ConfigParser(interpolation=None)
    try:
        p.read_string(text)
        p.getint('app', 'limit')
    except (configparser.Error, ValueError) as exc:
        print(type(exc).__name__)
```

Expected:

```text
MissingSectionHeaderError
DuplicateOptionError
ValueError
```

Parse errors, retrieval errors and conversion errors differ. `NoSectionError`, `NoOptionError` and interpolation errors derive from `configparser.Error`; conversion can raise `ValueError`. A mapping lookup can also raise `KeyError`. I/O failures and invalid encodings belong to the input boundary. Do not wrap the entire application in `except Exception: use_defaults()`: that hides operational errors and changes behavior without authorization. Catch expected errors at a clear boundary, present safe messages, and preserve diagnostic evidence only in approved channels. Never log raw config values or parser exception details indiscriminately because they may include input text.

## 7. Precedence, validation and configuration architecture

The precedence used in this course is a project policy, not a feature of TOML or INI:

```text
lowest priority                                      highest priority
built-in defaults  -->  one configuration file  -->  environment  -->  CLI
```

For each field, the highest-priority **present** setting wins. Absence must not be confused with falseness. If a CLI parser creates `limit=None` when no flag was supplied, that accidental value can overwrite a perfectly good file value. `argument_default=argparse.SUPPRESS` lets us distinguish omission from presence. Likewise, `os.getenv('DATAJOB_LIMIT')` returns `None` when absent, whereas a deliberately empty environment variable produces `''`. A conventional environment key can be mapped to an application field; Python does not infer that `DATAJOB_LIMIT` means `app.limit`.

### Demonstration 12 — Explicit override and absence semantics

```python
import argparse

p = argparse.ArgumentParser(argument_default=argparse.SUPPRESS, allow_abbrev=False)
p.add_argument('--limit', type=int)
p.add_argument('--enabled', choices=['true', 'false'])
base = {'limit': 100, 'enabled': True}
file_layer = {'limit': 20}
env_layer = {'limit': 30}
for argv in [[], ['--limit', '40', '--enabled', 'false']]:
    args = vars(p.parse_args(argv))
    if 'enabled' in args:
        args['enabled'] = args['enabled'] == 'true'
    effective = base | file_layer | env_layer | args
    print(effective)
print(base)
```

Expected:

```text
{'limit': 30, 'enabled': True}
{'limit': 40, 'enabled': False}
{'limit': 100, 'enabled': True}
```

The dictionary union creates a new mapping; the operands are not modified. This is a shallow operation, so nested mutable values can remain shared. Do not silently deep-merge tables unless a contract defines whether each subtree is replaced, merged or appended. For example an array of approved destinations must not automatically append unapproved destinations just because a source has higher precedence. Our guided schema is flat inside `[app]` to keep merge semantics unambiguous.

### Choose a conflict policy deliberately

There are two reasonable validation strategies. One checks only the final winning value, permitting a higher layer to fix an invalid lower layer. Another validates every supplied scalar before merging, catching latent errors even when they are temporarily masked. Both require a final consistency check. The second strategy is more conservative and is our lab policy. It means a malformed file must be corrected rather than hidden by a CLI override. Cross-field constraints are applied **after** merging, because individual layers may be incomplete and their combinations intentionally alter relationships. A pair of valid field values can be invalid together.

| Defaults | File | Environment | CLI | Effective value | Source |
|---|---|---|---|---|---|
| 100 | absent | absent | absent | 100 | default |
| 100 | 20 | absent | absent | 20 | file |
| 100 | 20 | 30 | absent | 30 | environment |
| 100 | 20 | 30 | 40 | 40 | cli |
| 100 | 0 | 30 | 40 | rejected | invalid file scalar |
| 100 | 20 | empty string | 40 | rejected | invalid environment scalar |

For the last two rows, `100`, `20`, `30` and `40` refer to normalized limits, not raw environment or CLI integers. The textual sources represent them as strings. The final settings must also meet `batch_size <= limit`. If defaults specify `batch_size=10` and the effective limit is 5, the candidate is rejected unless a valid batch size of 5 or less is supplied. A nonempty string containing `false` must be parsed as a Boolean explicitly. Never write `if raw: ...` to decide whether a value was supplied; a legitimate false or zero could disappear.

### Validation stages

1. Acquire only an authorized, bounded input file. Report inability to read it rather than silently proceeding with defaults.
2. Decode strict UTF-8 and parse the declared format. Do not switch format automatically after a failure.
3. Check container shape: top-level mapping, expected table or section, no unwanted inherited values or unexpected fields.
4. Normalize each known field with source-aware type checks. TOML uses native types; environment, CLI and INI supply strings in this design.
5. Validate ranges, enumerations and string grammar. Distinguish `bool` from `int`; `isinstance(True, int)` is true in Python, but a Boolean is not a valid job limit.
6. Merge normalized values, track provenance, check missing required fields and relationships.
7. Construct a new typed settings object. Only after this returns may the consumer acquire additional resources.

### Demonstration 13 — Schema, not coercion

```python
import tomllib

for text in ['limit=10', 'limit=true', 'limit="10"', 'limit=10.0', 'limit=0']:
    value = tomllib.loads(text)['limit']
    valid = type(value) is int and 1 <= value <= 1000
    print(type(value).__name__, valid)
```

Expected:

```text
int True
bool False
str False
float False
int False
```

The short-circuit `and` is useful: the numeric comparison happens only after confirming an exact integer. For textual input, `int()` should follow a bounded grammar check when exact accepted syntax matters. Do not use `eval()` to turn a string into a number or collection. Parsing is not execution. A config field containing a command, expression, SQL statement, import target, URL or path can become dangerous when passed to an interpreter, database or filesystem; validate the specific downstream operation separately. Use an operation allowlist rather than arbitrary execution.

## 8. Secure configuration management and portability

A configuration loader is an important boundary but not a complete security system. Use a trusted configuration source, minimal access permissions, approved deployment provenance and a change-control policy. A syntactically valid TOML file can still request an unauthorized operation. Hashing a file can detect changes against a trusted digest, but it does not prove origin if an attacker can replace both file and digest. The previous lesson's HMAC concept helps explain integrity versus authenticity, but do not invent a production configuration signing protocol for this exercise.

Separate public configuration from secret material. Model secret *references* or approved credential-provider identities where applicable, not credential values in a version-controlled config. A placeholder such as `credential_ref = "demo-reference"` can be useful in documentation, but is not a live token. The guided schema intentionally has no secret fields. In real systems use an approved secret store, narrowly scoped identities, rotation and audit policies. Environment variables can expose values through child-process inheritance, diagnostic dumps and logs; command-line arguments can be visible in shell history or process listings. Avoid supplying secrets on CLI flags. A `.env` file is not automatically loaded by Python or `tomllib`. File permissions are platform-dependent, and removing a file from version control does not erase previously committed secrets. If a real credential leaks, revoke or rotate it through the authorized owner and follow the incident process; editing an example is not sufficient.

### Diagnostic and redaction contract

Report a trusted field name, source category and error class or fixed reason, not the rejected raw value. Avoid printing `os.environ`, arbitrary parser objects, full settings with sensitive fields, tracebacks with locals or raw secret-bearing documents. Suppressing displayed exception chaining with `raise ... from None` does not delete the original exception's context or clear process memory. Debug with small synthetic reproductions and a protected evidence channel. Even nonsecret metadata such as an actual dataset name can be sensitive. The lab uses synthetic labels only.

### Portable source policies

- Use UTF-8 explicitly; TOML requires UTF-8, while INI encoding is application-selected. The lab rejects malformed UTF-8 and does not strip a UTF-8 BOM as a convenience. Use plain UTF-8 files without BOM.
- Build native paths with `Path`; resolve relative configuration paths against an explicit trusted base, not an accidental working directory. The lab receives an authorized `Path` and does not accept arbitrary path strings from configuration.
- Environment names are conventionally uppercase; on Windows `os.environ` normalizes keys to uppercase. POSIX environment names are case-sensitive. Use documented uppercase names; the lab's injected mapping uses exact strings and does not emulate platform normalization.
- Use known line endings. TOML accepts LF and CRLF. INI behavior depends on the parser and input stream; the lab's small scalar files support both. Avoid relying on literal Windows backslashes or operating-system-specific filename rules in logical dataset IDs.
- Avoid reading config continuously or from special files. The lab trusts the private directory and its ordinary files. An adversarial filesystem, FIFOs, concurrent replacements, configuration supply-chain compromise and runtime resource isolation require more than a byte limit and a suffix check.

### Version compatibility

| Feature | Version / boundary |
|---|---|
| `tomllib` | Added in Python 3.11; Python 3.13 reads TOML 1.0, not general TOML writing |
| Dictionary union | Python 3.9 and later |
| `ConfigParser` modern mapping/getter interface | Supported in 3.13; avoid removed legacy aliases such as `readfp()` |
| `allow_unnamed_section` and `MultilineContinuationError` | Introduced in 3.13; lab keeps ordinary named sections and `allow_no_value=False` |
| Structured `TOMLDecodeError` attributes (`lineno`, `colno`, etc.) | Documented starting in 3.14; lab does not rely on them |
| `InvalidWriteError` | Added to ConfigParser in 3.14; baseline generated INI round-trip is explicitly checked |

The implementation is designed against the 3.13 baseline, not a guarantee that every earlier interpreter or later version has identical behavior. For pre-3.11 Python, `tomllib` is not available in the standard library. If a project deliberately supports such a version, an explicitly approved dependency such as Tomli can provide a reader, but installing a fallback silently is not a safe configuration policy. Python 3.14 documentation still describes TOML 1.0 support; do not assume a parser accepts every new language-spec feature just because a newer specification exists. Verify compatibility in the actual runtime matrix.

## 9. Guided practical lab — Typed Dataset Job Configuration

**Difficulty:** intermediate. **Goal:** build and defend a deterministic, reusable loader for small trusted configuration files. **Prerequisites:** all diagnostics in §1, basic exceptions and imports, private scratch directory, and basic `unittest` (use the provided pattern and revisit Module 09 for deeper testing). **Tools:** Python 3.13, `tomllib`, `configparser`, `argparse`, `dataclasses`, `re`, `pathlib`, `tempfile` and `unittest`. No external packages or real datasets.

### Functional requirements and data contract

The input is exactly one required `.toml` or `.ini` path to an ordinary file in an authorized private directory, plus an injected environment mapping and CLI override mapping. The path is not obtained from the configuration. Both file types contain one `app` table/section. TOML requires that `app` be the only top-level key and that it be a dictionary. INI rejects additional named sections and nonempty DEFAULT mappings. An empty DEFAULT header has no effective values and is tolerated; this contract is about effective defaults, not an exact textual grammar. The parser uses `strict=True`, case-preserving option names and disabled interpolation. INI parsing may strip whitespace; the schema validates **parsed** values, not the original formatting. Repeated CLI flags follow argparse's last occurrence behavior; within one TOML or INI source, duplicate definitions forbidden by that parser fail. Use known flags only.

| Field | Type in final object | Default | Valid domain |
|---|---|---|---|
| `dataset` | `str` | required (any layer) | 1–32 ASCII characters; starts lowercase letter; remainder lowercase letters, ASCII digits, `_` or `-` |
| `limit` | `int` | 100 | 1–1000 inclusive |
| `batch_size` | `int` | 10 | 1–100 inclusive; not greater than effective limit |
| `enabled` | `bool` | true | native TOML Boolean or exact textual `true` / `false` |
| `timeout_ms` | `int` | 2000 | 1–60000 inclusive |
| `mode` | `str` | validate | exactly `validate` or `report` |

A dataset ID is a logical identifier, not an authorized filesystem path. Environment keys are `DATAJOB_` followed by the uppercase field name, e.g. `DATAJOB_BATCH_SIZE`. Unknown prefixed variables fail, unrelated ones are ignored. CLI options are `--dataset`, `--limit`, `--batch-size`, `--enabled`, `--timeout-ms`, `--mode`. Only present options are returned. Textual numbers contain one to five ASCII digits, with leading zeroes allowed; TOML numeric literals follow TOML syntax, but the parsed object must be an exact integer in range. Boolean text deliberately accepts fewer forms than `getboolean`. TOML strings like `limit="20"` are invalid for this schema. The file limit is 8192 bytes inclusive. Byte count, grammar and field validation are separate checks.

Return a frozen `Settings` dataclass with primitive field values and a tuple of `(field, source)` pairs in fixed order. It is an application snapshot, not a security barrier against hostile Python code. `dataclass(frozen=True)` prevents ordinary field assignment; it does not recursively freeze arbitrary nested objects, which is why the schema uses primitive values and tuples. Type annotations document intent but do not enforce types on construction. Only use `load_settings` to create validated settings in this application. Treat module-level defaults and policy dictionaries as trusted program constants; callers must not mutate them. Inputs are trusted Python mapping objects containing untrusted *data*, not hostile executable objects with arbitrary methods. `ConfigError` signals expected configuration rejection. CLI syntax errors are handled by argparse (`SystemExit` with status 2); the loader itself does not parse CLI flags or change global process state.

No file is modified by the loader. A read or parse failure prevents merging and publication. Every supplied scalar in each resulting layer must validate before merging. Repeated CLI flags are collapsed by argparse before this check, so an earlier occurrence replaced within the CLI itself is not separately validated. Cross-field checks apply to the merged candidate. No partial result is returned. Output contains only these six synthetic fields and provenance; there are no credentials. Do not run actual jobs or network calls in the lab. `enabled=False` is a valid setting, not a signal to ignore invalid settings; a future caller decides how to honor it.

### Worked example and trace

```toml
[app]
dataset = "sample"
limit = 25
batch_size = 5
mode = "report"
```

Injected environment `{'DATAJOB_LIMIT': '30', 'DATAJOB_ENABLED': 'false'}` and CLI arguments `['--limit', '40']` yield:

| Field | Default | File | Environment | CLI | Final | Origin |
|---|---|---|---|---|---|---|
| dataset | — | sample | — | — | sample | file |
| limit | 100 | 25 | 30 | 40 | 40 | cli |
| batch_size | 10 | 5 | — | — | 5 | file |
| enabled | true | — | false | — | false | environment |
| timeout_ms | 2000 | — | — | — | 2000 | default |
| mode | validate | report | — | — | report | file |

Compute 40 / 5 = 8 full batches if a future consumer has exactly 40 records. With 37 records there would be seven full batches and one batch of two records if partial final batches are allowed. The loader does not execute batching or enforce a deadline itself; it only supplies parameters. A downstream caller must enforce the actual limits and choose its timing policy using earlier lessons.

### Step 1 — Implement the loader

Save this as `config_lesson.py` in your private scratch directory. This is the reference for guided practice. Before running, explain why `read_layer` returns both the raw mapping and a `textual` flag. The type flag preserves the distinction between a string from INI and a quoted number from TOML.

```python
import argparse
import configparser
import re
import tomllib
from dataclasses import dataclass
from pathlib import Path

MAX_BYTES = 8192
FIELDS = ('dataset', 'limit', 'batch_size', 'enabled', 'timeout_ms', 'mode')
DEFAULTS = {'limit': 100, 'batch_size': 10, 'enabled': True,
            'timeout_ms': 2000, 'mode': 'validate'}
BOUNDS = {'limit': (1, 1000), 'batch_size': (1, 100),
          'timeout_ms': (1, 60000)}
ENV_NAMES = {'DATAJOB_' + key.upper(): key for key in FIELDS}


class ConfigError(ValueError):
    """A rejected application configuration, with a safe public message."""


@dataclass(frozen=True)
class Settings:
    dataset: str
    limit: int
    batch_size: int
    enabled: bool
    timeout_ms: int
    mode: str
    sources: tuple[tuple[str, str], ...]


def read_layer(path: Path) -> tuple[dict, bool]:
    # The caller selects an ordinary file in a trusted private directory.
    suffix = path.suffix.lower()
    if suffix not in {'.toml', '.ini'}:
        raise ConfigError('unsupported configuration format')
    try:
        with path.open('rb') as stream:
            raw = stream.read(MAX_BYTES + 1)
    except OSError:
        raise ConfigError('cannot read configuration file') from None
    if len(raw) > MAX_BYTES:
        raise ConfigError('configuration file too large')
    try:
        text = raw.decode('utf-8')
    except UnicodeDecodeError:
        raise ConfigError('configuration must be UTF-8') from None
    if suffix == '.toml':
        try:
            document = tomllib.loads(text)
        except (ValueError, RecursionError):
            raise ConfigError('invalid TOML configuration') from None
        if set(document) != {'app'} or type(document['app']) is not dict:
            raise ConfigError('expected only an app table')
        return document['app'], False
    parser = configparser.ConfigParser(interpolation=None, strict=True,
                                       empty_lines_in_values=False)
    parser.optionxform = str
    try:
        parser.read_string(text, source='configuration')
    except configparser.Error:
        raise ConfigError('invalid INI configuration') from None
    if parser.defaults() or parser.sections() != ['app']:
        raise ConfigError('expected only an app section without defaults')
    return dict(parser['app']), True


def normalize(layer: dict, *, textual: bool, source: str) -> dict:
    result = {}
    for key, raw in layer.items():
        if key not in FIELDS:
            raise ConfigError(f'{source}: unknown setting')
        if key in BOUNDS:
            if textual:
                # Bounded ASCII decimal grammar; not arbitrary int() syntax.
                if type(raw) is not str or re.fullmatch(r'[0-9]{1,5}', raw) is None:
                    raise ConfigError(f'{source}: invalid {key}')
                value = int(raw)
            else:
                value = raw
            low, high = BOUNDS[key]
            if type(value) is not int or not low <= value <= high:
                raise ConfigError(f'{source}: invalid {key}')
        elif key == 'enabled':
            if textual:
                if type(raw) is not str or raw not in {'true', 'false'}:
                    raise ConfigError(f'{source}: invalid enabled')
                value = raw == 'true'
            else:
                if type(raw) is not bool:
                    raise ConfigError(f'{source}: invalid enabled')
                value = raw
        elif key == 'dataset':
            if type(raw) is not str or re.fullmatch(r'[a-z][a-z0-9_-]{0,31}', raw) is None:
                raise ConfigError(f'{source}: invalid dataset')
            value = raw
        else:  # mode
            if type(raw) is not str or raw not in {'validate', 'report'}:
                raise ConfigError(f'{source}: invalid mode')
            value = raw
        result[key] = value
    return result


def environment_layer(environment) -> dict:
    result = {}
    for name, value in environment.items():
        if name.startswith('DATAJOB_'):
            if name not in ENV_NAMES:
                raise ConfigError('environment: unknown setting')
            result[ENV_NAMES[name]] = value
    return result


def cli_layer(argv: list[str]) -> dict:
    parser = argparse.ArgumentParser(allow_abbrev=False,
                                     argument_default=argparse.SUPPRESS)
    for key in FIELDS:
        parser.add_argument('--' + key.replace('_', '-'), dest=key)
    return vars(parser.parse_args(argv))


def load_settings(path: Path, environment, cli: dict) -> Settings:
    raw_file, textual = read_layer(path)
    layers = (
        ('file', normalize(raw_file, textual=textual, source='file')),
        ('environment', normalize(environment_layer(environment), textual=True,
                                  source='environment')),
        ('cli', normalize(cli, textual=True, source='cli')),
    )
    merged = DEFAULTS.copy()
    provenance = dict.fromkeys(DEFAULTS, 'default')
    for source, layer in layers:
        merged.update(layer)
        provenance.update(dict.fromkeys(layer, source))
    if 'dataset' not in merged:
        raise ConfigError('missing required dataset')
    if merged['batch_size'] > merged['limit']:
        raise ConfigError('batch_size must not exceed limit')
    return Settings(**merged, sources=tuple((key, provenance[key]) for key in FIELDS))
```

### Step 2 — Trace the code and contracts

`read_layer` dispatches on the suffix, acquires a binary stream and consumes at most one byte beyond the accepted limit. The context closes the stream before decoding. TOML parses a complete string; INI builds a fresh parser with explicit behavior. Both paths return a single mapping. On decoding or parsing errors the public message is fixed, and the partially constructed candidate is not published. A deep malformed document may exceed recursion limits; the TOML branch also reports `RecursionError`. The code does not catch `MemoryError` or pretend to sandbox hostile parsers. `normalize` walks only supplied fields and rejects unknown ones without echoing them. For numeric fields it tests the textual grammar before conversion, then checks exact type and inclusive bounds. The Boolean and string branches reject unexpected values. A return from `normalize` means the layer's individual values are valid, not that its missing required fields or relationships have been resolved.

`environment_layer` collects only the application prefix. A typo inside that namespace is rejected rather than silently ignored. `cli_layer` returns a plain dictionary of supplied text arguments, not a full settings object. Passing a dictionary into the loader is useful for tests; at an actual CLI boundary call `cli_layer(sys.argv[1:])` and supply a selected environment mapping (e.g. a snapshot from `os.environ` for authorized real nonsecret settings). Do not mutate the actual process environment just to test overrides. On ordinary valid inputs `load_settings` constructs new dictionaries, applies layers in a fixed order, then checks the two final invariants. `provenance.update` records exactly the same overrides as `merged.update`. Since all values are immutable primitives and sources a tuple, later changes to the original environment/CLI mapping cannot mutate the resulting snapshot.

Trace a failure with file `limit=0`, environment `DATAJOB_LIMIT=30` and CLI `--limit 40`. The tuple of normalized layers is evaluated left to right, so the invalid file fails before higher layers are applied. Contrast with file `limit=5`, default `batch_size=10` and CLI `--limit 10`: all scalars are legal and the final relation is satisfied. If the CLI is absent, the relationship fails. Explain why those are not inconsistent policies: scalar validity is a per-source contract, while cross-field consistency applies to the resulting configuration.

### Step 3 — Run a smoke driver

Save as `demo_config_lesson.py` next to the loader. Predict the output and inspect the file after loading. The synthetic environment mapping isolates the exercise from real machine settings.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from config_lesson import load_settings, cli_layer

with TemporaryDirectory() as directory:
    root = Path(directory)
    toml = root / 'job.toml'
    ini = root / 'job.ini'
    toml.write_text('[app]\ndataset="sample"\nlimit=25\nbatch_size=5\nmode="report"\n', encoding='utf-8')
    ini.write_text('[app]\ndataset=sample\nlimit=25\nbatch_size=5\nmode=report\n', encoding='utf-8')
    env = {'DATAJOB_LIMIT': '30', 'DATAJOB_ENABLED': 'false'}
    cli = cli_layer(['--limit', '40'])
    before = toml.read_bytes()
    result = load_settings(toml, env, cli)
    print(result.dataset, result.limit, result.batch_size, result.enabled, result.timeout_ms, result.mode)
    print(dict(result.sources))
    print(result == load_settings(ini, env, cli), before == toml.read_bytes())
```

Expected:

```text
sample 40 5 False 2000 report
{'dataset': 'file', 'limit': 'cli', 'batch_size': 'file', 'enabled': 'environment', 'timeout_ms': 'default', 'mode': 'file'}
True True
```

Run `python demo_config_lesson.py`. Then change only one synthetic layer at a time. Observe what remains constant and what changes. Record actual output separately. Remove the CLI `--limit` flag and predict `30` with environment provenance. Remove `DATAJOB_LIMIT` and predict `25` with file provenance. Set `DATAJOB_ENABLED` to an empty string and predict rejection rather than fallback. Restore the driver before running the tests.

## 10. Automated verification and test design

The tests below deliberately use real temporary files and actual parsers. They do not mock the `tomllib` or `configparser` result. Test methods cover successful parsing, errors, precedence, source labels, resource limits and immutable result construction. Each test obtains an isolated directory; `addCleanup` registers cleanup even when a test fails. The helper writes known fixtures; it is not an arbitrary configuration writer. `assertRaises` checks the expected exception rather than accepting any failure, and `assertEqual` compares output independently of the implementation's claimed result. Test assertions in `unittest` remain active under `python -O`; ordinary `assert` statements may be removed. In production validation use explicit branches and exceptions, as in the loader.

Save the following as `test_config_lesson.py` in the same scratch directory.

```python
import contextlib
import io
import tempfile
import unittest
from dataclasses import FrozenInstanceError
from pathlib import Path

from config_lesson import ConfigError, Settings, cli_layer, load_settings, MAX_BYTES


class ConfigTests(unittest.TestCase):
    def setUp(self):
        workspace = tempfile.TemporaryDirectory()
        self.addCleanup(workspace.cleanup)
        self.root = Path(workspace.name)

    def file(self, content, suffix='.toml'):
        path = self.root / ('settings' + suffix)
        path.write_bytes(content.encode('utf-8') if isinstance(content, str) else content)
        return path

    def test_equivalent_formats(self):
        a = self.file('[app]\ndataset="demo"\nlimit=25\nenabled=false\n')
        b = self.file('[app]\ndataset=demo\nlimit=25\nenabled=false\n', '.ini')
        self.assertEqual(load_settings(a, {}, {}), load_settings(b, {}, {}))

    def test_precedence_and_provenance(self):
        path = self.file('[app]\ndataset="demo"\nlimit=20\nmode="report"\n')
        env = {'DATAJOB_LIMIT': '30', 'DATAJOB_ENABLED': 'false', 'UNRELATED': 'ignore'}
        cli = cli_layer(['--limit', '40'])
        result = load_settings(path, env, cli)
        self.assertEqual(result.limit, 40)
        self.assertFalse(result.enabled)
        self.assertEqual(dict(result.sources), {'dataset':'file', 'limit':'cli',
            'batch_size':'default', 'enabled':'environment', 'timeout_ms':'default', 'mode':'file'})
        self.assertEqual(env['DATAJOB_LIMIT'], '30')
        self.assertEqual(cli, {'limit':'40'})

    def test_cli_absence_and_explicit_false(self):
        self.assertEqual(cli_layer([]), {})
        self.assertEqual(cli_layer(['--enabled','false']), {'enabled':'false'})
        with contextlib.redirect_stderr(io.StringIO()), self.assertRaises(SystemExit) as e:
            cli_layer(['--lim','5'])
        self.assertEqual(e.exception.code, 2)

    def test_required_and_optional(self):
        path = self.file('[app]\n')
        with self.assertRaisesRegex(ConfigError, 'missing required dataset'):
            load_settings(path, {}, {})
        result = load_settings(path, {'DATAJOB_DATASET':'demo'}, {})
        self.assertEqual((result.limit, result.batch_size, result.timeout_ms, result.mode),
                         (100, 10, 2000, 'validate'))

    def test_boundaries(self):
        for limit, batch, timeout in [(1,1,1), (1000,100,60000), (10,10,2000)]:
            path = self.file(f'[app]\ndataset="demo"\nlimit={limit}\nbatch_size={batch}\ntimeout_ms={timeout}\n')
            result = load_settings(path, {}, {})
            self.assertEqual((result.limit, result.batch_size, result.timeout_ms), (limit,batch,timeout))
        for value in ['0','1001','-1','true','1.0','"10"']:
            path = self.file(f'[app]\ndataset="demo"\nlimit={value}\nbatch_size=1\n')
            with self.subTest(value=value), self.assertRaises(ConfigError):
                load_settings(path, {}, {})

    def test_textual_grammar(self):
        path = self.file('[app]\ndataset="demo"\n')
        for raw in ['','+20','2_0','２０',' 20','20\n','100000','0','1001']:
            with self.subTest(raw=raw), self.assertRaises(ConfigError):
                load_settings(path, {'DATAJOB_LIMIT':raw}, {})
        for raw in ['yes','False','0','']:
            with self.subTest(raw=raw), self.assertRaises(ConfigError):
                load_settings(path, {}, {'enabled':raw})

    def test_invalid_overridden_layer(self):
        path = self.file('[app]\ndataset="demo"\nlimit=0\n')
        with self.assertRaisesRegex(ConfigError, 'file: invalid limit'):
            load_settings(path, {}, {'limit':'100'})
        path = self.file('[app]\ndataset="demo"\n')
        with self.assertRaisesRegex(ConfigError, 'environment: invalid limit'):
            load_settings(path, {'DATAJOB_LIMIT':'bad'}, {'limit':'100'})

    def test_cross_field_after_merge(self):
        path = self.file('[app]\ndataset="demo"\nlimit=5\nbatch_size=10\n')
        with self.assertRaisesRegex(ConfigError, 'batch_size must not exceed limit'):
            load_settings(path, {}, {})
        self.assertEqual(load_settings(path, {}, {'limit':'10'}).limit, 10)
        path = self.file('[app]\ndataset="demo"\nlimit=100\n')
        with self.assertRaises(ConfigError):
            load_settings(path, {}, {'limit':'5'})

    def test_unknown_fields_and_sections(self):
        for text, suffix in [('[app]\ndataset="demo"\nextra=1','.toml'),
            ('[app]\ndataset="demo"\n[extra]\n','.toml'),
            ('[app]\nDataset=demo\n','.ini'),
            ('[DEFAULT]\nlimit=20\n[app]\ndataset=demo','.ini'),
            ('[app]\ndataset=demo\n[extra]\n','.ini')]:
            with self.subTest(text=text), self.assertRaises(ConfigError):
                load_settings(self.file(text,suffix), {}, {})
        path = self.file('[app]\ndataset="demo"\n')
        with self.assertRaises(ConfigError):
            load_settings(path, {'DATAJOB_LIMT':'30'}, {})
        with self.assertRaises(ConfigError):
            load_settings(path, {}, {'unknown':'30'})

    def test_syntax_and_interpolation(self):
        for text, suffix in [('[app]\ndataset="demo"\nlimit=20\nlimit=30','.toml'),
            ('[app]\ndataset=demo\nlimit=20\nlimit=30','.ini'),
            ('[app]\ndataset=demo\nlimit=%(batch_size)s\nbatch_size=10','.ini'),
            ('[app\n','.toml'), ('dataset=demo','.ini')]:
            with self.subTest(text=text), self.assertRaises(ConfigError):
                load_settings(self.file(text,suffix), {}, {})

    def test_file_limits_encoding_and_missing(self):
        base = b'[app]\ndataset="demo"\n#'
        exact = base + b'x' * (MAX_BYTES - len(base))
        self.assertEqual(load_settings(self.file(exact), {}, {}).dataset, 'demo')
        with self.assertRaisesRegex(ConfigError, 'too large'):
            load_settings(self.file(exact + b'x'), {}, {})
        with self.assertRaisesRegex(ConfigError, 'UTF-8'):
            load_settings(self.file(b'\xff'), {}, {})
        with self.assertRaisesRegex(ConfigError, 'cannot read'):
            load_settings(self.root / 'missing.toml', {}, {})
        with self.assertRaisesRegex(ConfigError, 'unsupported'):
            load_settings(self.file('', '.json'), {}, {})

    def test_safe_error_and_immutable_result(self):
        path = self.file('[app]\ndataset="demo"\nlimit="SYNTHETIC_MARKER"\n')
        with self.assertRaises(ConfigError) as err:
            load_settings(path, {}, {})
        self.assertNotIn('SYNTHETIC_MARKER', str(err.exception))
        path = self.file('[app]\ndataset="demo"\n')
        result = load_settings(path, {}, {})
        self.assertIsInstance(result, Settings)
        with self.assertRaises(FrozenInstanceError):
            result.limit = 99

    def test_dataset_mode_and_boolean_types(self):
        for text in ['dataset="../demo"', 'dataset="A"', 'dataset=""',
                     'dataset="' + 'a'*33 + '"', 'dataset=3',
                     'dataset="demo"\nmode=["report"]',
                     'dataset="demo"\nenabled=1', 'dataset="demo"\nenabled="false"']:
            with self.subTest(text=text), self.assertRaises(ConfigError):
                load_settings(self.file('[app]\n'+text), {}, {})


if __name__ == '__main__':
    unittest.main()
```

Run both:

```bash
python -m unittest -v test_config_lesson
python -O -m unittest -v test_config_lesson
```

Expected: 13 test methods run in each mode, with all passing. The elapsed time varies. A method containing several subtests is still one test method in the runner's summary. If a case fails, inspect the exact test and traceback using the synthetic fixture. Do not alter tests just to hide a regression. `redirect_stderr` in the CLI test suppresses expected parser diagnostics to keep the test output clear; it does not mock parser behavior or change exit status. `FrozenInstanceError` verifies ordinary assignment is blocked, not protection against arbitrary code that deliberately bypasses Python conventions.

### Independent test-design tasks inside the guided lab

Extend the suite without copying the implementation's validation expressions. Add an exact expected `Settings` value for an INI document using CRLF, a test for two differently cased options, a test for a valid five-digit timeout, a duplicate CLI option case, and a case where the environment dictionary is mutated **after** a successful load. Include valid leading zeroes for textual numbers, reject a multiline INI scalar, and test malformed nested TOML. For failure-path cleanup, inspect the scratch directory after using a local `TemporaryDirectory`; on Windows, test reopening/removing the file after a rejected configuration to reveal forgotten handles. A passing Linux unlink test alone does not prove a file handle was closed, because POSIX can unlink open files. Record whether the behavior was actual, simulated, or not tested.

### Debugging workflow

1. Verify the intended interpreter, import locations and scratch directory. If a module import resolves to your own file, rename it.
2. Reduce to the smallest relevant synthetic document. Keep the original unchanged.
3. Verify extension, bytes, encoding and input length. Reproduce decoding separately if needed.
4. Parse only. Inspect types and keys of the synthetic object, not secret-bearing data. Distinguish syntax from missing fields.
5. Normalize one layer at a time. Check exact types before numeric comparisons. Inspect presence rather than truthiness.
6. Write out the precedence table by hand and compare with source labels.
7. Check final invariants and consumer assumptions, e.g. a timeout value must be converted to seconds when passed to APIs that expect seconds.
8. Add a minimal regression test for the problem and run the full suite in both modes. Restore the test fixture after deliberate changes.

## 11. Complexity, performance and engineering trade-offs

Let B be the number of file bytes read, E the number of environment entries inspected, F the number of recognized settings, and L the number of override layers. The bounded read uses at most B = 8193 bytes before the oversize test. Decoding and storing the decoded text use O(B) space for these small inputs, plus parser objects. Parsing produces data structures and depends on the input grammar, nesting, conversion costs and implementation; do not claim a universal linear-time or exact memory bound for hostile inputs. Scanning the environment costs O(E) iterations plus string checks. Dictionary lookup and update are usually expected constant time per key with ordinary hashing; total merging and provenance work for valid bounded layers is O(LF) expected, plus normalization costs. The schema fixes F at six, so the resulting snapshot is bounded; the file byte cap does not bound the entire Python process's memory. External input mapping size and CLI argument count also affect total work. Real deployments need budgets for those boundaries as well.

`ConfigParser` interpolation can introduce reference-resolution work on retrieval, and an interpolated value can become much larger than a raw fragment. TOML materializes nested dictionaries and lists. Re-reading a static file for every row repeats I/O, parsing and validation, can observe partial configuration updates and makes reproducibility harder. Reuse a validated snapshot until a deliberate reload; a cached snapshot trades immediate freshness for consistency and lower repeated overhead. Measure the cost of loading separately from actual job execution. Never claim that a tiny microbenchmark proves one format always faster.

### Demonstration 14 — Controlled parsing measurement

```python
import configparser
import timeit
import tomllib

TOML = '[app]\nlimit=25\nenabled=true\n'
INI = '[app]\nlimit=25\nenabled=true\n'

def parse_toml():
    a = tomllib.loads(TOML)['app']
    return a['limit'], a['enabled']

def parse_ini():
    p = configparser.ConfigParser(interpolation=None)
    p.read_string(INI)
    return p.getint('app', 'limit'), p.getboolean('app', 'enabled')

print(parse_toml() == parse_ini() == (25, True))
for fn in (parse_toml, parse_ini):
    best = min(timeit.repeat(fn, repeat=3, number=100))
    print(fn.__name__, best >= 0)
```

Expected (the program checks durations rather than claiming a fixed time):

```text
True
parse_toml True
parse_ini True
```

For your own evidence, record `best * 1000` in milliseconds per batch of 100 calls. Report Python version, input size, repeat count and the fact that this includes constructing a new INI parser and converting two options. Both functions return the same small tuple. No filesystem access, environment merging or schema validation is included. Compare the observation with a different document shape if you have time, and explain why one benchmark cannot determine the best format for an enterprise system. Format compatibility and correctness usually matter more than parsing a small startup configuration a little faster.

## 12. Independent coding exercises

Complete these without copying the guided implementation. Use only the stated standard-library dependencies, synthetic fixtures, Python 3.13 and a private scratch directory. No full solution is provided. For each exercise, write a contract, implement, test, show an execution trace, record expected and actual outputs separately, clean up temporary files and explain complexity. Each graduated hint should be used only after an attempt. No exercises require real credentials or external I/O.

### Exercise A — Typed evaluation configuration (foundation)

**Purpose:** practice native TOML types, Decimal conversion, and required/optional fields. **Prerequisite:** §§3–4, Decimal and date-time lessons. **Problem:** parse a trusted UTF-8 TOML document of at most 2048 bytes with one `[evaluation]` table. Required `name` is an ASCII lowercase identifier of 1–24 letters, `threshold` is a TOML float parsed with `Decimal`, finite and between 0 and 1 inclusive, optional `enabled` is a native Boolean defaulting to true. Reject unknown fields and missing required values. Require exact Decimal type for the threshold; integer literal `1` is not a float token. Return a tuple `(name, threshold, enabled)`. Do not read any dataset. Example `name="demo"`, `threshold=0.80` returns `('demo', Decimal('0.80'), True)`; `threshold=nan`, `threshold="0.80"`, `threshold=1`, `enabled="false"`, and duplicate names reject. Boundary cases: `0.0`, `1.0`, byte length exactly 2048 with comment padding. Invalid UTF-8, missing file, 2049 bytes and unknown table are failures. Trace a valid decimal from token to object. Hint 1: inspect types after parsing. Hint 2: use `parse_float` and check finiteness before comparing. Hint 3: validate shape separately from values. Acceptance: all normal and boundary cases pass, no mutation, rejected input cannot produce a result, no floats silently converted from quoted strings. Explain why Decimal still needs a finite-value check.

### Exercise B — INI compatibility and interpolation audit (foundation/intermediate)

**Purpose:** identify effective values and hidden dependencies. **Prerequisite:** §§5–6. **Problem:** accept a small fixed synthetic INI document with `[paths]` containing `root=sample`, and `[app]` containing `output=${paths:root}/results`, `enabled=off`, `limit=15`. Read it using ExtendedInterpolation and separately with interpolation disabled. Return `(resolved_output, literal_output, enabled, limit)` for the valid case: `('sample/results', '${paths:root}/results', False, 15)`. Validate the effective limit in 1–100 and require the resolved output to equal `sample/results` or `test/results` (approved logical labels, not real paths). The fixture may choose root `test` too. Reject missing references, cycles, non-Boolean text, limit 0 or 101, duplicate options, unknown sections and missing fields. Use a fresh parser for each mode, byte cap 2048, explicit UTF-8. Trace raw and effective values. Hint 1: resolution occurs at retrieval. Hint 2: compare against a small allowlist, not a prefix. Hint 3: use parser-specific exception classes and `ValueError`. Acceptance: no file writes except fixtures; return no partial tuple on failure; explain why interpolation is not filesystem authorization. Include a test where syntax parses but resolution fails. Explain possible expansion costs.

### Exercise C — Precedence and field provenance (intermediate)

**Purpose:** implement a separate normalized merge policy with source tracking and no globals. **Prerequisite:** §7 and CLI module. **Problem:** accept three trusted dict-like sources: typed file mapping, textual environment mapping, textual CLI mapping; defaults are `workers=2`, `dry_run=True`. File `workers` is native exact integer 1–8 and `dry_run` native bool. Environment fields `JOB_WORKERS`, `JOB_DRY_RUN`, CLI `--workers`, `--dry-run` use exact textual integer digits 1–8 and `true/false`. Reject unknown `JOB_` variables and unknown fields, ignore unrelated environment keys. Every supplied field validates even if shadowed. Return `(workers, dry_run, worker_source, dry_run_source)`. Example file `{'workers':4}`, env `{'JOB_WORKERS':'6','JOB_DRY_RUN':'false'}`, CLI `['--workers','8']` yields `(8, False, 'cli', 'environment')`. All absent yields `(2, True, 'default', 'default')`. Test absent vs explicit false, invalid lower-priority value with valid override, boundaries 1 and 8, 0 and 9 rejection, native Boolean as integer rejection, unknown CLI option status 2 and nonmutation. Hint 1: build a precedence matrix before coding. Hint 2: use a source-specific converter and `SUPPRESS`. Hint 3: build an oracle that selects each winning value separately from your merge algorithm. Acceptance: test all four provenance possibilities for each field, and explain why truthiness does not identify presence. Complexity should scale with number of sources and keys, not job records.

### Exercise D — Transactional configuration reload candidate (advanced within lesson)

**Purpose:** transfer the guided pattern to safe reload without publishing partial state. **Prerequisite:** §9, previous transaction and resource lessons. **Problem:** maintain a currently accepted nonsecret `Settings` snapshot and implement `try_reload(current, path, environment, cli)` returning `(effective, changed, status)`; `status` is `accepted`, `unchanged` or `rejected`. Reuse the guided loader as a dependency, not a rewrite. Only a valid complete candidate can replace `current`. Define equality by the entire Settings value including source labels, not just numeric limits. For a current valid sample limit 40 and a valid candidate with limit 50, return the new candidate, `True`, `accepted`. If the exact same Settings value is loaded, return current, `False`, `unchanged`. If malformed TOML, file absence or a schema error occurs, return the same current object, `False`, `rejected`. Propagate unexpected programming errors; do not silently swallow all exceptions. Do not mutate the caller's mappings, current object or config file. This is a single-threaded in-memory exercise, not atomic concurrent publication. Hint 1: acquire candidate in a local variable. Hint 2: catch only `ConfigError`. Hint 3: use identity checks for rejected/unchanged scenarios and equality for accepted cases. Acceptance: test valid, unchanged, rejected and unexpected-failure paths; confirm exact prior snapshot preserved on rejection, include a boundary case where only provenance changes. Describe how real concurrent reload would need synchronization and resource-lifecycle design. Cleanup private files after testing.

## 13. Integrated mini-project — Local Batch Validator Configuration CLI

**Difficulty:** intermediate/advanced integration. **Objective:** build an offline, reproducible config-driven CLI component for a future data-validation workflow. This is a specification for independent implementation, not the module's separate scheduled project file. You may reuse the guided parsing pattern, but design the new schema, CLI and tests yourself. Use `tomllib`, `configparser`, `argparse`, `pathlib`, `tempfile`, `json` and `unittest`; no real dataset, network, credentials, installation or repository changes. Limit practice to a private scratch directory. Write temporary source and fixture files there; do not add a curriculum directory.

### Contract

The caller chooses a trusted local config file with extension `.toml` or `.ini`, at most 4096 bytes, UTF-8. Require one `[job]` table/section, no nonempty INI defaults, no unknown fields, no interpolation, no duplicate parser-defined fields. Use fields `profile` (required, one of `sample`, `audit`), `row_limit` (1–500, default 100), `chunk_size` (1–50, default 10), `stop_on_error` (native TOML bool or exact textual `true/false`, default true). Exact integer type for TOML; one to three ASCII digits in text. Unknown `VALIDATOR_` prefix variables reject; unrelated variables ignored. CLI flags `--profile`, `--row-limit`, `--chunk-size`, `--stop-on-error` are optional, with absent fields suppressed. Document whether duplicate CLI flags reject or last value wins. File mandatory; scalar validation in all supplied layers; effective `chunk_size <= row_limit`. Required profile may be supplied by any layer. Built-in default → file → environment → CLI. Use source labels for every field. No interpolation, implicit environment expansion, path fields or credentials. The CLI's configuration path argument must select a trusted ordinary local file in the scratch workspace; don't advertise it as protection against filesystem races or hostile paths. Validate before any job processing; this project prints configuration only.

Example TOML fixture:

```toml
[job]
profile = "sample"
row_limit = 30
chunk_size = 5
```

With `VALIDATOR_ROW_LIMIT=40` and `--row-limit 50 --stop-on-error false`, expected successful standard output is one JSON object (whitespace and key order may vary unless you choose canonical output):

```json
{"profile":"sample","row_limit":50,"chunk_size":5,"stop_on_error":false,"sources":{"profile":"file","row_limit":"cli","chunk_size":"file","stop_on_error":"cli"}}
```

On success exit 0 and emit only approved fields. On config rejection exit 2, produce no success output and emit a fixed safe diagnostic to stderr. argparse usage errors may use its normal error behavior; never pass secrets to it. Unexpected errors must not be mislabeled as successful; document separate failure handling. Provide a single callable that accepts a path, environment mapping and argv so tests do not rely on machine environment. A thin CLI boundary uses real arguments/environment only for your own authorized synthetic run. Do not dump the entire environment or raw file on errors. A fixture with `row_limit=0` must fail even if CLI overrides it. `row_limit=5`, default `chunk_size=10` fails unless the final chunk size is reduced. Verify equivalent TOML and INI produce equivalent JSON including provenance. Unknown prefix `VALIDATOR_ROW_LIMT` must fail. For exact size boundaries add a comment without changing meaningful fields.

### Milestones, evidence and acceptance

1. Write the schema, the source map and a precedence table; decide error categories and record why.
2. Implement bounded read + parser dispatch, then separate normalization. Unit-test them before merging.
3. Construct an effective candidate and validate its relationship. Add provenance and choose a deterministic JSON output policy.
4. Implement the CLI boundary and correct stdout/stderr/exit behavior. Test against the same fixtures through both the callable and actual local CLI. Use `sys.executable` and an argument list for a subprocess-based smoke test if needed; never use a shell string.
5. Verify source files remain unchanged, failed configurations never produce success output, cleanup occurs, and no secret-like data is logged. Test input limits, bad encoding, missing files, invalid booleans, duplicate keys, unknown sections, valid zero-padded text, 1 and 500 limits, 1 and 50 chunk sizes, invalid 0, 501, 51, equality boundaries, and conflicting layers. Test explicit false and absence independently. Write at least 15 meaningful test methods and include a reference calculation independent of your merging implementation. Run both normal and optimized modes. A test that catches any exception indiscriminately is not sufficient.
6. Deliver your local scripts, a small contract/decision record, test transcript, three successful reports, six rejected fixture outcomes and a short reflection. Record environment and versions, actual versus expected results, unresolved portability checks and any AI assistance. Delete disposable fixtures or allow context managers to remove them.

Acceptance requires correct precedence/provenance, exact validation, failure isolation, no mutation of inputs, complete safe diagnostics, executable tests, and a defensible explanation of why a config parser is not a schema validator. You should be able to modify the chunk-size policy and update the tests without AI. Do not claim real application deployment or production approval.

## 14. Common mistakes and remediation

| Symptom or incorrect assumption | Diagnosis | Correction |
|---|---|---|
| `tomllib.load(open(...))` fails with text stream | API expects binary input | use `with path.open('rb')` or decoded `loads` |
| `tomllib.dumps` does not exist | reader mistaken for serializer | use approved writer or static known template |
| Valid TOML but `KeyError` | wrong table/key or missing required field | inspect synthetic parsed shape; validate required fields |
| `bool('false')` gives True | truthiness is not Boolean parsing | explicit conversion or typed getter |
| `True` accepted as integer | `bool` is a subclass of `int` | exact type check for schema |
| `getint(..., fallback='10')` yields a string | fallback isn't converted | choose a typed fallback |
| `getint(..., fallback=10)` raises | present value invalid | reject or follow documented recovery, not fallback |
| INI `Limit` and `limit` collide | default option normalization | document case policy before parsing |
| Duplicate in later INI file overrides earlier | strict applies per source | explicit independent layers if validation/provenance required |
| Deleting a section value reveals prior value | inherited DEFAULT | inspect defaults, separate schema defaults |
| Error only on `get()` | interpolation deferred | validate effective values or disable interpolation |
| `read` silently returns empty list | file missing/unopenable | required file via explicit open and read_file |
| CLI omitted but overwrites file | parser inserted default | suppress absent flags |
| False disappears in merge | filtering by truthiness | check key presence |
| Config saved without comments | INI writer regenerates representation | don't promise style-preserving editing |
| Valid file rejected with override | per-layer validation policy | correct invalid lower layer or change documented policy deliberately |
| Incorrect timeout | unit mismatch | name field with units, convert at consumer boundary |
| Different behavior across working directories | implicit relative path | explicit authorized base |
| Secret appears in diagnostic | raw config/environment logged | emit safe error category and approved fields only; follow incident handling |
| Reload changes half the job | mutating shared settings in place | validate candidate first; publish coherent snapshot |

## 15. Engineering applications and architecture decisions

In backend services, configuration often selects approved endpoints, timeouts, connection pool budgets and logging levels. The loader must validate ranges and route choices before opening clients. A request timeout expressed in milliseconds might be converted to seconds; it is not by itself an overall deadline. Treat URL policy and TLS verification as separate security checks. In data engineering, job configuration selects schema version, input record limit and validation severity. Rejecting unknown keys prevents silent misspellings that would otherwise alter ETL behavior. A job run can store a nonsecret effective snapshot and provenance alongside its UUID and data digest to aid diagnosis. Reproducibility also requires input identity, code/dependency version, random seeds and relevant platform information; a config file alone does not guarantee reproducibility.

In ML engineering, a configuration may specify training/validation split, feature set, batch size, evaluation threshold or checkpoint selection. Validate relationships across hyperparameters, such as positive batch size and allowable data ranges, before allocating GPU resources. A floating-point hyperparameter may use native TOML floats, but a strict schema should reject NaN and Infinity for ordinary bounded quantities. In MLOps, distinguish deploy-time configuration, run-time overrides, versioned model metadata and secret injection. A controlled rollout uses a validated candidate and an approval policy; arbitrary config-controlled import paths or executable expressions are unsafe. In AI/agent engineering, tool allowlists, model identifiers, token budgets and retry budgets are configuration policies. Config cannot grant authorization merely by naming a privileged tool. In infrastructure optimization, recording a validated budget and units helps prevent runaway requests, but enforcement, monitoring and accounting live in the consumer. Separate the loader from the budget enforcement mechanism so each can be tested independently.

### Format selection exercise

For a simple legacy tool consumed by other INI readers, choose the documented INI dialect and explicitly decide case and interpolation behavior. For nested typed app settings, TOML may reduce conversion code and make types clearer. For generated machine-to-machine exchange, JSON may be appropriate if comments are not required and the schema is well defined. For deployment overrides, environment variables and CLI flags are useful for small scalars; avoid encoding a whole complex configuration into a single variable without a robust format and resource policy. Document the decision: consumers, data model, compatibility, write/edit requirements, allowed sources, secret handling, invalid-input policy, resource limits, reload strategy and testing scope. No single format is best for every system.

## 16. Knowledge and practical assessment

Answer the following without reading the worked examples. Then verify through small local experiments. Do not confuse remembering method names with explaining behavior. Full independent solutions are intentionally withheld.

1. Define configuration, parser, schema and effective configuration. Distinguish their responsibilities.
2. Explain why the same algorithm should not require source edits for each deployment.
3. Identify four TOML scalar types and the Python types returned by `loads`.
4. Explain the structural difference between `[app.output]` and `[[checks]]`.
5. Predict the type of TOML `limit="10"` and why a strict numeric field rejects it.
6. Compare `load` and `loads`, including mode, ownership and exceptions.
7. Can `tomllib` write TOML? Explain the consequences for editable round-trip configuration.
8. Explain `parse_float=Decimal` and why a finite-value check remains necessary.
9. Contrast native TOML Boolean syntax with an INI Boolean getter.
10. Why is `bool('false')` not a valid parser for Boolean text?
11. Explain option case normalization versus section case behavior in ConfigParser.
12. What happens when a required INI file is missing and `read` is used? How should the required file be loaded?
13. Compare default, fallback, missing value and malformed present value.
14. Explain why a typed fallback can still have the wrong type.
15. Explain `strict=True` inside one source versus across multiple sources.
16. Explain the lifetime of a section proxy and what copying it does.
17. Compare BasicInterpolation, ExtendedInterpolation, raw retrieval and disabled interpolation.
18. Why may `read_string` succeed but `get` fail later?
19. Can interpolation safely authorize a filesystem destination? Explain.
20. Trace a default of 100, file 20, environment 30 and CLI 40; list each source transition.
21. Explain why absent CLI options should not be included as `None` or ordinary defaults in the override layer.
22. Given a valid lower scalar and invalid higher scalar, explain the lab's policy; then reverse them.
23. Given effective limit 10 and batch size 10, then limit 9 and batch size 10, predict validity.
24. Explain why exact integer type checking excludes `True`.
25. Design a bounded reader without trusting file-size metadata alone. Explain what it does not protect against.
26. Why does an 8192-byte cap not imply a universal parser memory or timing bound?
27. What is unsafe about placing real secrets in CLI args, ordinary config files or environment dumps?
28. Explain why a frozen dataclass is not a security boundary and why annotations alone do not validate input.
29. Explain why reloading configuration on every record hurts consistency; outline a candidate-based reload strategy.
30. Design one normal, one boundary, one malformed and one conflict test that independently validates both value and provenance. Explain how a deliberate precedence defect would be detected.

### Practical mastery challenge without AI

Start with a blank script, not the reference. Implement a new two-field schema with one required identifier and one bounded integer, one TOML file and one environment override, including a safe diagnostic and at least five tests. Explain type handling, path assumptions, precedence and cleanup aloud. Change the integer maximum and update only the required contract and tests, then deliberately reverse the precedence in a disposable copy and confirm the tests fail. Restore the implementation and rerun. Do not treat a test suite that passes a known defective implementation as evidence of correctness.

## 17. Completion evidence, AI-assisted review and next step

AI may help explain a traceback or suggest tests after your own attempt, but do not paste actual configuration, environment dumps, tokens, private data or credentials. Review generated code for accidental `eval`, arbitrary file access, broad exception suppression, silent defaults, hidden interpolation, unsupported API versions, tests deleted or mocked away, and omitted failure cases. Verify proposed package names and APIs rather than installing them blindly. If an assistant claims a test passed, demand the exact command, actual output and relevant environment. Run the tests yourself. A response that merely says a file is secure is not security evidence.

Use this completion record locally. Mark results only after you have evidence:

| Evidence | Acceptance criterion |
|---|---|
| Prerequisite diagnostic | All tasks explained and reproduced |
| Demonstrations | Predicted outputs match observations or differences explained |
| Guided lab | Both formats load consistently; precedence and safe failures defended |
| Automated tests | 13 provided methods and independent additions pass in normal and optimized modes |
| Independent exercises | Four completed, including their specified invalid and boundary cases |
| Mini-project | All contract and acceptance requirements evidenced |
| Knowledge assessment | At least 24 of 30 correct on independent attempt; all security, validation and precedence questions correct after remediation |
| No-AI challenge | New implementation and modified policy defended without copying |
| Cleanup and safety | Private fixtures only, no leaked data, cleanup verified |
| Portability | Tested interpreter/platform recorded; untested environments explicitly marked |

The 24/30 threshold is a learning target, not an industry certification. For missed syntax questions, redo demonstrations 1–4; for INI semantics, redo 5–11 with new synthetic data; for precedence and validation, manually trace every source combination before coding; for safety gaps, re-read §8 and inspect the loader's public errors; for weak tests, introduce an authorized temporary defect and confirm detection without modifying the test expectations. Repeat a fresh independent task after remediation. Record review and assessment separately from authoring status. Completing this file means you can explain and implement a small reliable configuration boundary. It does not establish mastery of enterprise configuration services or production secrets infrastructure.

The next scheduled lesson is `15-urllib-sockets-and-http-server-basics.md` in SC06. It will consume validated configuration values such as timeouts and approved request settings. Do not advance automatically: complete the required mastery checks and follow the curriculum's approval sequence.
