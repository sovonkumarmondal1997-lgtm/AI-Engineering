# 09 — `eval()`, `exec()` and Their Risks

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC04-AST-Code-Generation-and-Safe-Declarative-Design/`  
**Lesson:** 26.09 — Core security  
**Schedule:** Category 20/44; module 09/16  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 4–6 hours, plus independent practice and remediation.

## 1. Purpose and learning outcomes

Imagine a machine learning platform that allows operators to choose a transformation for a numeric feature. One operator wants to double a value; another wants to increment it. An engineer might be tempted to accept Python expressions as configuration and evaluate them at runtime. This looks flexible, but it changes the platform from a service that accepts **data** into a service that accepts **programs**. The second service grants the caller a very different kind of capability.

Dynamic code execution means compiling and/or running code selected during program execution rather than expressing every operation directly in the application source. Python offers built-in functions for doing this. They are useful to understand, especially when reviewing frameworks, debugging tools and generated code. They are not appropriate general-purpose input validators, configuration parsers or authorization mechanisms.

This lesson teaches how execution works, why it is dangerous at a trust boundary, and how to preserve useful flexibility without allowing arbitrary code execution. The recommended design for the feature transformation service is a small operation vocabulary, validated arguments and trusted functions wired together explicitly. That architectural judgment is more important than memorizing the two built-ins.

After completing this lesson, you should be able to:

- Explain expression evaluation versus statement execution, including code-object inputs, result values and exceptions.
- Separate parsing, compilation, execution and result validation; explain why compilation is not a security check.
- Trace global, local and built-in namespace selection, shared object references, separate mappings and Python 3.13 default-locals changes.
- Explain code injection, trust boundaries, side effects, resource exhaustion and the limitations of restricted namespaces and simplistic AST filters without constructing bypasses.
- Distinguish `ast.literal_eval()` from arbitrary execution and structured-data parsing; explain why neither literal parsing nor JSON automatically guarantees safety or valid business data.
- Implement and test a bounded operation protocol that rejects invalid input before invoking any handler, uses only trusted registered functions, and checks its output contract.
- Independently review an AI-generated implementation, defend its architecture and document compatibility and remaining security risks.

**Scope boundary:** Lesson 26.08 owns AST traversal and transformations. Module 17 owns secure programming foundations; Modules 06, 09 and 20 own exceptions, validation and testing. This lesson uses those skills to understand dynamic execution and its alternatives. Lesson 26.10 will develop declarative API design and mini-DSLs; 26.11 will compare registry mechanisms in detail. Module 27 owns bytecode, frames and CPython internals. We will not build a Python sandbox, run attacker-supplied code, demonstrate sandbox escapes or implement a general-purpose expression interpreter.

## 2. Prerequisites and entry diagnostic

Perform the following without AI. If you cannot explain the answer, revise the owner module before continuing.

| Owner | Required skill | Diagnostic |
|---|---|---|
| 02–03 | Expressions, statements, types | Distinguish `3 + 2`, `x = 3 + 2`, and `True`; predict each relevant value. |
| 04 | Functions, scope, namespaces, closures | Explain why a function can read a global but an assignment can create a local. Explain aliasing. |
| 06 | Exceptions, boundary validation, cleanup | Catch a specific exception and prove that invalid input produces no business side effect. |
| 07, 15 | JSON, UTF-8, serialization | Explain why bytes, Unicode text and decoded objects are different; reject invalid UTF-8. |
| 09, 20 | Testing, negative cases | Write a test that proves a callback was not invoked. |
| 11, 13 | Contracts, object model | Explain why an annotation does not validate values and why attribute access can invoke a property. |
| 16, 17 | Explicit registry, secure design | Draw a trust boundary; distinguish input validation from authorization. |
| 24 | Runtime/version verification | Explain why one interpreter run does not establish compatibility with another. |
| 26.01–02, 26.08 | Introspection, dynamic attributes, AST | Distinguish inspecting source, compiling it, executing it and looking up a live attribute. |

Revision exercise: design a function `double(value)` with a contract accepting only exact integers from -1000 through 1000. Predict whether `True`, `3.0` and `"3"` satisfy that contract. They do not: a boundary can intentionally be stricter than Python's arithmetic rules. This distinction will matter in the lab.

## 3. Environment and learning workflow

Use a disposable local directory and a normal, maintained CPython 3.13 installation. No third-party packages, accounts, network calls, sensitive data, production files or elevated privileges are needed. Run only the fixed examples printed here, in separate processes. Never substitute request text, file contents, agent output, or clipboard content into an execution call. The local process is a teaching environment, not an isolation guarantee.

```bash
python --version
python -c "import sys, platform; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"
```

On a system with multiple Python installations, select the intended interpreter first. Use `python3` or the Windows launcher (for example `py -3.13`) as appropriate, consistently for running and testing. Use UTF-8 files. Record the version and platform; do not dump all environment variables or global dictionaries.

Study sequence: predict the result; type each complete example into its own `.py` file; run with `python -W error example.py`; explain the result and failure cases; then complete the lab and independent exercises. Assertions in demonstrations are learning checks, not production input validation. Do not run the demonstrations with `-O`, which removes ordinary assert statements. The lab uses explicit checks and `unittest`, not assertions for input validation.

Recommended reading: [Python 3.13 built-ins](https://docs.python.org/3.13/library/functions.html), [execution model](https://docs.python.org/3.13/reference/executionmodel.html), [PEP 667](https://peps.python.org/pep-0667/), [AST utilities](https://docs.python.org/3.13/library/ast.html), [JSON](https://docs.python.org/3.13/library/json.html), [CWE-95: eval injection](https://cwe.mitre.org/data/definitions/95.html). These are technical references for the APIs; the bounds and business schema below are lesson-specific design choices.

## 4. Expressions, statements and dynamic execution

### 4.1 What actually changes when code becomes data?

An expression computes a value, such as `2 + 3`, a name lookup, a function call or a conditional expression. A statement performs a language-level action, such as an assignment, a function definition or a loop. An expression can itself perform a side effect: calling a function can mutate a list or send a request. The distinction is grammatical, not a distinction between harmless and dangerous behavior.

Normally, the developer writes the program and inputs are passed to its functions as data. In dynamic execution, text or a previously compiled code object can become executable instructions at runtime. An input boundary that formerly accepted a value now potentially accepts behavior.

```text
Ordinary application
  developer-owned function + validated data -> known operation -> result

Dynamic Python execution
  source text -> parser -> AST -> compiler -> code object
                                               |
                        globals, locals ------> execution -> result / effects / error
```

The upper flow is the design we want for ordinary service requests. The lower flow is useful to understand the interpreter, not an appropriate way to expose a public transform API. A code object is the result of compilation; it is not the result of running the program, and it is not a sanitized version of the source. Module 27 will study how CPython executes it.

### 4.2 `eval()` — expression evaluation

In 3.13 the call form is `eval(source, /, globals=None, locals=None)`. A string input is parsed as an expression list, then evaluated. The result can be any Python object. A compiled code object may also be accepted, so the expression-only statement applies to the string input form, not all possible calls. `source` is positional-only; the namespace arguments may be passed by keyword in 3.13. Use positional dictionaries for broad compatibility in ordinary examples.

**Demo D01 — fixed expressions and return values.**

```python
# Developer-authored constants only. Never replace them with external input.
assert eval("2 + 3", {}) == 5
assert eval("1, 2", {}) == (1, 2)
assert eval("'python'.upper()", {}) == "PYTHON"
assert eval("  3 * 4\t", {}) == 12
try:
    eval("total = 5", {})
except SyntaxError:
    print("assignment statement rejected in expression mode")
else:
    raise AssertionError("expected SyntaxError")
```

The string is not treated as plain text: operators, attribute access and calls execute according to the language. The expression list `1, 2` yields a tuple. Leading/trailing spaces and tabs in string-form `eval` are stripped. The assignment statement is rejected at parsing/compilation, but that does not mean every accepted expression is safe. Assignment expressions, function calls, comprehensions and custom object protocols can have effects.

**Demo D02 — an expression can change state.**

```python
calls = []

def record(value):
    calls.append(value)
    return value * 2

scope = {"record": record}
result = eval("record(3)", scope)
assert result == 6 and calls == [3]
print(result, len(calls))
```

The caller controls only a fixed local expression in this demonstration. `record` is a developer-owned function. Looking up the name in the supplied namespace yields a reference to it; the call executes its body. A separate dictionary does not copy the function, its globals or the list it can reach. This is an ordinary example of aliasing, not an attack technique. It demonstrates why expression-only execution cannot imply purity.

### 4.3 `exec()` — executing statements

In 3.13 the form is `exec(source, /, globals=None, locals=None, *, closure=None)`. A string is treated as a sequence of statements in file-input mode. `exec()` accepts code objects too. When execution finishes normally it returns `None`; any result must be represented through program effects such as explicit assignment into a supplied namespace. `return` outside a function is invalid even in a string passed to `exec()`.

**Demo D03 — fixed statement suite.**

```python
namespace = {"value": 5}
result = exec("total = value * 2\nlabel = 'demo'", namespace)
assert result is None
assert namespace["total"] == 10
assert namespace["label"] == "demo"
print(namespace["total"], namespace["label"])
```

The assignment binds names in the chosen namespace. The return value is not the calculated total. `exec()` is not transactional; an exception does not automatically roll back previous effects. We will demonstrate this using a synthetic integer later.

| Dimension | String `eval()` | String `exec()` |
|---|---|---|
| Grammar | Expression list | File-input statements |
| Normal result | Expression value | `None` |
| Typical effect | Evaluate an expression, potentially calling code | Execute a suite, potentially creating bindings |
| Can raise | Parse, compile and runtime errors | Parse, compile and runtime errors |
| Trust policy | Only fixed, reviewed, authorized developer code | Same policy |
| Ordinary alternative | Direct function or lookup | Ordinary functions, explicit workflows or configuration |

Do not choose `eval()` because it sounds more limited than `exec()`. Both execute Python code. If you need arithmetic on a number, pass the number to a function rather than passing an expression string.

## 5. `compile()`, code objects and execution phases

From Lesson 26.08, recall that `ast.parse()` returns a tree, not a running program. `compile(source, filename, mode, flags=0, dont_inherit=False, optimize=-1)` usually returns a code object (AST-only flags are an exception). The input can be source text, bytes, or a suitable AST. `filename` labels diagnostics and does not by itself read the file. `mode` chooses the grammar: `eval` for expression input, `exec` for a suite, `single` for a single interactive statement. Interactive expression results may be displayed through the display hook in `single` mode. Compiler flags and optimization affect compilation; they are not privilege restrictions. `dont_inherit=True` prevents inheritance of applicable compiler flags from the caller.

**Demo D04 — compile once, execute trusted fixed code twice.**

```python
from types import CodeType

expression = compile("value * 2", "<fixed-expression>", "eval", dont_inherit=True)
statements = compile("result = value + 1", "<fixed-suite>", "exec", dont_inherit=True)
assert isinstance(expression, CodeType)
assert isinstance(statements, CodeType)
assert eval(expression, {"value": 3}) == 6
assert eval(expression, {"value": 8}) == 16
context = {"value": 9}
assert exec(statements, context) is None
assert context["result"] == 10
# A code object compiled in exec mode can also be passed to eval.
other = {"value": 1}
assert eval(statements, other) is None and other["result"] == 2
print(expression.co_filename, expression.co_names)
```

Compilation does not resolve every runtime name or run the operations. The same code object can resolve `value` differently on each execution. Code objects carry executable structure and metadata, including names and constants; they do not generally contain a complete live global namespace. Do not trust a code object merely because it has no source string attached. Never load executable objects from an untrusted serialized artifact. See the serialization risks in Module 15.

**Demo D05 — a parse tree can still fail compilation.**

```python
import ast

parsed = ast.parse("return 1", mode="exec")
assert isinstance(parsed.body[0], ast.Return)
try:
    compile(parsed, "<fixed-invalid-suite>", "exec")
except SyntaxError:
    print("parsed, but cannot compile return outside a function")
else:
    raise AssertionError("expected compilation failure")

compiled = compile("missing_name + 1", "<fixed-name>", "eval")
try:
    eval(compiled, {})
except NameError:
    print("compiled, but name missing during execution")
else:
    raise AssertionError("expected runtime failure")
```

| Phase | Checks or work | Does not establish |
|---|---|---|
| Decode | Encoding validity | Input authorization |
| Parse | Recognizable syntax | All context-dependent rules |
| Compile | Code generation and compilation constraints | Runtime name availability, bounded cost, intent |
| Execute | Actual language operations | Correct domain result or absence of external effects |
| Validate result | Domain postconditions | That earlier effects did not occur |

Do not conflate static validation with runtime behavior. A syntactically valid expression may run arbitrary code. Even a compiler error can occur after parser resources have been consumed. A source length check reduces some costs but is not a universal bound on program behavior.

## 6. Namespaces and built-in name behavior

### 6.1 Globals and locals are mappings, not process isolation

A namespace maps names to objects. The global namespace supplies global name lookup; the local namespace supplies bindings in the execution context. Globals must be a dictionary, and the separate locals argument may be a mapping. When only an explicit globals dictionary is supplied, it serves as both namespaces. Omitting both makes the calling environment relevant, including the version-dependent behavior discussed below. For a plain top-level name read with explicit mappings, resolution is local then global then built-in, subject to the usual scope rules for nested code.

**Demo D06 — local precedence and assignment destination.**

```python
global_space = {"rate": 10, "offset": 2}
local_space = {"rate": 3}
assert eval("rate + offset", global_space, local_space) == 5
exec("total = rate + offset", global_space, local_space)
assert local_space["total"] == 5 and "total" not in global_space
exec("global offset\noffset = 4", global_space, local_space)
assert global_space["offset"] == 4
print(local_space["total"], global_space["offset"])
```

Trace: read `rate` from local_space, find `offset` in global_space, compute 5 and bind `total` locally. In the next suite the `global` declaration directs assignment to global_space. These dictionaries are caller-owned mutable objects. Passing an empty dictionary is not equivalent to running in another OS process.

### 6.2 Separate mappings and nested function scope

When `exec()` receives distinct globals and locals, its top-level namespace behavior resembles a class body. Functions defined there do not automatically close over names assigned at that top level. Their global namespace is the supplied globals mapping. This is a common source of confusing `NameError`s when using separate mappings for a dynamic definition.

**Demo D07 — scope is not inherited just because names appear together.**

```python
g = {}
l = {}
exec("scale = 2\ndef transform(value):\n    return value * scale", g, l)
assert l["scale"] == 2
try:
    l["transform"](3)
except NameError:
    print("nested function cannot see that local mapping binding")
else:
    raise AssertionError("expected NameError")

shared = {}
exec("scale = 2\ndef transform(value):\n    return value * scale", shared)
assert shared["transform"](3) == 6
```

The ordinary alternative is to define `transform` directly and pass the scale as a parameter or configure it with a closure. This expresses its dependencies clearly. Do not add more namespace tricks to an application just to make dynamic code work. Free variables in enclosing function scopes are not automatically exposed by string-form dynamic execution: the caller's scope must already reference them for relevant default scope access. Prefer explicit mappings for deterministic trusted demonstrations.

### 6.3 Built-ins are supplied even with an empty globals dictionary

If the supplied globals dictionary has no `__builtins__` key, Python inserts a reference to built-ins before execution. This is why built-in names like `len` are normally available even when the caller passes `{}`. The caller's dictionary can therefore change even if the expression has no assignments.

**Demo D08 — observe a namespace property, not a security control.**

```python
scope = {}
assert "__builtins__" not in scope
assert eval("len((1, 2, 3))", scope) == 3
assert "__builtins__" in scope
print("built-ins inserted:", "__builtins__" in scope)
```

The example deliberately does not print the entire built-ins dictionary. Providing a custom built-ins mapping can change which direct name lookups succeed; this is **not** a reliable sandbox. It changes one namespace, not the Python object model, the reachable objects, application authority or resource accounting. Do not treat a failed lookup as proof that other behavior is impossible. Do not mutate the real built-ins module or shared built-ins dictionary in a running service. We do not demonstrate bypasses; a production review should remove the untrusted execution path rather than attempt to improve a blacklist.

### 6.4 Default locals and Python 3.13

PEP 667 makes `locals()` in optimized scopes (functions, generators, coroutines) return independent snapshots in 3.13. Default dynamic execution follows the revised locals semantics. Assigning a local name through an implicit `exec()` within such a function does not establish a new ordinary function local binding. Do not rely on historical behavior in 3.12 or earlier. Explicit dictionaries are the correct tool when a trusted execution example needs observable state after the call.

**Demo D09 — explicit state, predictable result.**

```python
import sys

assert sys.version_info[:2] >= (3, 13), "this demonstration targets 3.13+"

def demonstrate():
    value = 1
    exec("value = 2")  # fixed code; observe default optimized scope only
    assert value == 1
    first = locals()
    second = locals()
    assert first is not second
    state = {"value": value}
    exec("value = 2", state)
    assert state["value"] == 2
    assert eval("value + 1", globals=state, locals=state) == 3
    return value, state["value"]

assert demonstrate() == (1, 2)
print(demonstrate())
```

At module scope, the normal local namespace is the global namespace; class namespaces have their own behavior. Do not generalize this function-scope result to all scopes. 3.13 also allows `globals=` and `locals=` keywords in both built-ins. Code objects with free variables are not accepted by `eval()` on the teaching CPython build. The keyword-only `closure` argument to `exec` was added in 3.11; it applies to code objects with free variables, and the tuple of cells must match the code object's `co_freevars` count. This is advanced code-object execution, not a safety mechanism. We leave closure-cell construction and frame internals to later runtime study. For our application there is no reason to use it.

## 7. Runtime errors, side effects and systematic debugging

Compilation-time errors include syntax and certain context-dependent language errors. Runtime errors depend on actual execution: e.g. `NameError`, `TypeError`, `ZeroDivisionError`, `ValueError`, or exceptions from called functions. `compile()` can also fail for invalid mode, malformed AST or invalid source. Do not catch all exceptions and continue as if the work succeeded. Distinguish bad input, a programmer defect, and an environment/resource failure. Do not log arbitrary executable text or mapping contents when reporting errors.

**Demo D10 — previous effects survive a later runtime failure.**

```python
state = {"count": 0}
try:
    exec("count = 1\nanswer = 1 / 0", state)
except ZeroDivisionError:
    assert state["count"] == 1
    assert "answer" not in state
    print("failure occurred after count was assigned")
else:
    raise AssertionError("expected ZeroDivisionError")
```

The first line runs and binds `count`. The next line fails while evaluating its right-hand side, before assigning `answer`. There is no automatic rollback. A try/except block handles control flow; it cannot undo file writes, network calls, account changes or arbitrary Python side effects. Our lab has no such effects. In a real system, transaction and idempotency design belongs to the operation itself, and privileged actions require authorization before execution.

Debugging protocol for trusted internal code: reproduce with a small owned specimen; identify whether error occurred at parsing, compilation or invocation; inspect only approved namespace keys and expected types; compare a normal function alternative; capture a redacted traceback; add a regression test. Never rerun suspicious text to discover what it does. If external text has already reached dynamic execution, treat that as a security incident; stop the path, preserve authorized evidence, follow incident-response policy, and have responsible personnel assess exposure. Replacing a string after the incident does not reverse prior effects.

## 8. Security model: code injection and trust boundaries

### 8.1 Define the assets and authority

Code injection is a failure to keep untrusted data separate from instructions: an attacker-controlled value is interpreted as executable code. The risky path can be direct (a request body passed to an execution built-in) or indirect (text constructed from configuration, model output, a database, uploaded file, template, or plugin metadata). The fact that text came from another internal service or an LLM does not establish its trustworthiness.

A **trust boundary** is where data crosses from a different authority or validation domain into an application. A source is trusted for a particular purpose only when provenance, integrity, review and authorization meet the relevant policy. Authentication answers who sent a request; authorization answers whether they may perform the operation; validation answers whether the request fits a contract. None is a substitute for another.

```text
External data (not executable authority)
  request / uploaded config / agent output / queue message
                  |
                  v
  transport limits -> decode -> validate -> authorize
                  |
                  v
          fixed operation identifier
                  |
                  v
  developer-controlled registry -> trusted bounded handler
                  |
                  v
          validated result / redacted error
```

In the lab, all accepted operations are intentionally permitted for its local synthetic caller. Real authenticated multi-tenant services must add a per-principal/per-resource authorization check after validation and before invoking the handler. Do not claim that an allowlist of operation names implements tenant authorization.

| Asset or requirement | Potential consequence of untrusted execution | Appropriate control |
|---|---|---|
| Confidential configuration and credentials | Unintended access or disclosure | Eliminate untrusted execution, minimize privileges and secret exposure |
| Data integrity | Modification of business state | Typed data contracts, explicit operations, authorization, transactions |
| Availability | CPU, stack, memory or output exhaustion | Input and workload limits, deadlines, admission control, isolation where required |
| Auditability | Hidden dynamic control flow | Named handlers, reviewed code, redacted structured events |
| Supply chain | Unreviewed code treated as a plugin | Trusted provenance, pinning/review, controlled startup composition |

### 8.2 Why namespace restrictions do not establish a sandbox

A namespace is a name-to-reference mapping. It does not isolate memory, restrict all callable behavior, bound execution time, or establish a security boundary between objects. References supplied to code can encapsulate behavior and state. Expressions can invoke language protocols such as method binding, property access, indexing or arithmetic dispatch; these are more than mathematical operators on primitives. The interpreter is designed to execute Python, not to implement a policy that permits only safe expressions. A custom globals dictionary, empty built-ins mapping or a list of blocked names is therefore not a reliable containment mechanism.

Distinguish *capability design* from a *sandbox*: a fixed operation interface can deliberately expose only a small set of prewritten operations. This avoids general-purpose evaluation in the first place. A true untrusted-code execution environment is a specialist infrastructure problem involving isolation, permissions, resource quotas, network and filesystem controls, identity, monitoring and adversarial review. A subprocess by itself is not a sandbox: it may inherit privileges, environment and access. This course does not implement such infrastructure here. Timeouts used to verify local exercises are test-runner protection, not a security product.

### 8.3 Why simple AST allowlists are not sufficient

AST inspection is a useful static analysis tool. A check that permits a few node types or rejects explicit `Call` nodes may be useful for diagnostics or a tightly specified language representation, but it does not automatically establish safe evaluation of Python. Name resolution, actual operand types, operator behavior, nested structures, resource limits, version-specific node schemas, and the downstream evaluator all matter. An AST filter can also accidentally fail to recurse into children, fail open for an unfamiliar node or allow a construct with unintended semantics. Checking syntax is not the same as proving a program's behavior.

A restricted arithmetic language can be engineered as a separate, explicitly specified evaluator with primitive value constraints and bounded operations. Its security contract belongs to that evaluator, not to `compile()` or Python's full expression semantics. That is unnecessary for the two-operation feature request in this lesson. Do not build a general evaluator or use `eval()` after AST filtering. Lesson 26.10 covers a narrowly scoped declarative design. Keep this lesson focused on removing arbitrary execution.

### 8.4 Resource exhaustion is independent of code injection

Even operations that cannot access a file or network can consume excessive resources. Examples of risk categories: deeply nested structures (stack usage), huge strings (memory), integer arithmetic with very large operands (time and memory), unlimited result generation, repeated requests (aggregate pressure). Do not run stress payloads against a real interpreter or production service to learn this. Use tiny boundary fixtures and reason about worst cases. Controls must exist at multiple layers: cap bytes before reading/allocating an entire request where possible, cap parser workload, restrict value domains, cap results, enforce request-level and system-level limits, and measure actual resource usage. No single bound proves security.

## 9. Literal parsing and structured data

### 9.1 `ast.literal_eval()`

`ast.literal_eval(node_or_string)` interprets a restricted set of Python literal structures, including strings, bytes, numbers, tuples, lists, dictionaries, sets, booleans, `None` and `Ellipsis`, with some specially supported literal forms. It does not evaluate arbitrary name lookups, general calls or general arithmetic. It is useful for controlled, small, trusted legacy literal representations, not for evaluating formulas or arbitrary configuration.

**Demo D11 — compare literal data with an expression.**

```python
import ast

value = ast.literal_eval("{'batch': 16, 'enabled': True, 'tags': ('a', 'b')}")
assert value == {"batch": 16, "enabled": True, "tags": ("a", "b")}
assert ast.literal_eval("-3") == -3
assert ast.literal_eval("set()") == set()  # specifically supported form in 3.9+
try:
    ast.literal_eval("2 + 3")
except ValueError:
    print("general addition is not a literal")
else:
    raise AssertionError("expected ValueError")
```

Do not infer an exhaustive grammar from these examples: signed numbers and some complex-number literal forms are supported; arbitrary calls and arithmetic are not. Invalid syntax may raise `SyntaxError`; nonliteral structures can raise `ValueError` or `TypeError`; resource problems can raise `MemoryError` or `RecursionError` or even terminate a process. The official documentation explicitly cautions against calling it on untrusted data. Its limited grammar removes general code execution but not parser and allocation risks. A depth check on a tree after parsing cannot retroactively limit the resources used to construct the tree. Never use a failed literal parse as a reason to fall back to `eval()`.

### 9.2 Prefer a defined data format and a schema

JSON represents data using objects, arrays, strings, numbers, booleans and null. `json.loads()` decodes the representation; it does not evaluate the input as a Python program. The default decoder nevertheless accepts some nonstandard numeric constants and repeated object names (last value wins). Applications can use trusted decoder hooks to impose stricter policy. Hooks themselves are developer code; do not allow clients to select hooks, custom decoders or classes. Python annotations alone do not validate the decoded result.

**Demo D12 — data syntax is different from business validity.**

```python
import json

request = json.loads('{"op":"double","value":3}')
assert request == {"op": "double", "value": 3}
assert json.loads('{"op":"double","value":true}')["value"] is True
assert json.loads('{"value":1,"value":2}') == {"value": 2}
# This example documents default decoder behavior, not the desired protocol.
print(type(request).__name__, request["op"])
```

The boolean and repeated-name documents are decodable but are not valid requests for our transformation contract. JSON `true` is a Python `bool`, a subclass of `int`; `isinstance(True, int)` is true. Use an exact-type check when the contract is an integer only. If your protocol allows numeric strings or fractional values, define that separately rather than silently coercing. JSON decoding is also resource-consuming; size limits and constrained ingress matter even when no Python code is executed.

| Choice | Suitable for | Key limitation |
|---|---|---|
| Direct function call | Stable known behavior | Caller must select a supported function through the application interface |
| Explicit operation registry | A finite set of selectable operations | Requires a maintained schema, trusted handlers, and authorization policy |
| JSON / TOML data | Configuration or wire format | Parsing does not validate semantics; size and nesting matter |
| `ast.literal_eval()` | Small, trusted Python literal representations | Not a universal safe parser for untrusted input |
| `compile()` / `eval()` / `exec()` | Authorized developer-controlled code tooling | Executable code is a different trust model |

## 10. Designing an explicit alternative

### 10.1 Start from the requirement, not the mechanism

Requirement: a feature-transform service accepts an integer and selects one of two developer-owned transforms. It does not need loops, function definitions, arbitrary arithmetic expressions, imports, attribute names, plugins from request text or access to environment variables. The complete business vocabulary is `double` and `increment`. All operations are pure integer calculations. Use this finite set to design the smallest interface.

**Demo D13 — ordinary dispatch, fixed names.**

```python
from types import MappingProxyType


def double(value):
    return value * 2


def increment(value):
    return value + 1


operations = MappingProxyType({"double": double, "increment": increment})
assert operations["double"](3) == 6
assert operations["increment"](-2) == -1
try:
    operations["unknown"]
except KeyError:
    print("unknown operation has no handler")
else:
    raise AssertionError("expected KeyError")
```

This minimal example uses fixed trusted values and is not a complete public boundary. A mapping proxy prevents ordinary changes through the exposed mapping; it is not a security sandbox and does not make handlers pure. If someone retains the underlying mutable dictionary, the proxy can reflect changes. Here the underlying dictionary is constructed at startup with no separate public reference. No caller-provided module path, attribute name, class name or callable is resolved. A real registry with mutable registration lifecycle is a separate design addressed in Lessons 26.05 and 26.11.

### 10.2 Separate the phases and contracts

| Phase | Input | Output | Failure policy |
|---|---|---|---|
| Ingress | Exact UTF-8 bytes, bounded size | Small Unicode text | Reject invalid size/encoding |
| Parse | JSON text | Plain decoded value | Reject invalid grammar, duplicate keys, unsupported numbers |
| Validate | Decoded data | Immutable normalized operation | Reject non-object, missing/extra fields, wrong type/range/name |
| Authorize | Valid operation and caller context | Permission decision | In real services deny if not permitted; lab has no caller privileges |
| Dispatch | Approved operation and trusted handler | Raw integer result | Never fall back to executing text |
| Result check | Handler result | Contract-valid integer | Internal error if handler violates postcondition |

The request is not a general-purpose programming language. It is a small declarative message describing which operation to perform. The actual action is implemented in Python by the developer. That is the bridge to 26.10. Validate before choosing or invoking business behavior; return controlled errors. A malformed request must produce zero handler invocations. A valid request invokes exactly one chosen handler exactly once. Output validation detects a broken handler contract but cannot undo side effects; therefore the lab handlers are pure, bounded functions.

## 11. Guided engineering lab — bounded feature-transform dispatch

### 11.1 Specification and acceptance criteria

Implement a local, standard-library-only request processor. Use the two fixed functions from the design above. No code from input is compiled, evaluated, executed, imported or used to select arbitrary attributes. The lab is a pure computation boundary; it is not a web service or hostile-code sandbox. It receives an already-buffered byte string. Production ingress must enforce its limit while reading, before allocating an arbitrarily large buffer. There is no file or network access in the implementation.

The request protocol (version 1, implicit in this small lab):

| Field | Contract |
|---|---|
| Wire type | Exact `bytes`, 1–256 bytes inclusive, strict UTF-8 |
| Document | Single JSON object; exactly two distinct keys `op` and `value` |
| `op` | Exact string, at most 16 characters, exactly `double` or `increment` |
| `value` | Exact integer, inclusive range -1000 to 1000 |
| Numeric tokens | At most 4 digits excluding a minus sign; floats and nonstandard constants rejected |
| Result | Exact integer, inclusive range -2000 to 2000; returned directly, not executable text |
| Failures | `RequestError` for rejected requests, `HandlerContractError` for output contract defects; unexpected handler exceptions propagate |

The upper output limit follows from `double(1000) = 2000`; the lower is `double(-1000) = -2000`; `increment` yields -999 through 1001. These bounds are not arbitrary security assurances; they are a domain contract that makes the handlers easy to reason about. An incorrect implementation could still return an in-range but wrong result, so exact behavioral tests are needed too.

**Acceptance criteria:** valid inputs invoke exactly one named trusted operation once, with the validated integer. Invalid inputs must invoke no handler. Duplicate names must be rejected before conversion to a dictionary discards their earlier values. Bounds are inclusive, booleans are not accepted as integers, and errors do not echo the request. No unknown operation fallback. No external resource is read or modified. A handler result outside the defined contract fails as an internal defect, not as an invalid client request.

### 11.2 Implement the processor

Create `operation_dispatch.py` in your disposable directory. This is a complete file. First read the code and predict the validation sequence, then type it yourself.

```python
# operation_dispatch.py
import json
from dataclasses import dataclass
from types import MappingProxyType
from typing import Callable, Mapping, NoReturn

MAX_BYTES = 256
MAX_OP_CHARS = 16
MAX_INTEGER_DIGITS = 4
MIN_VALUE, MAX_VALUE = -1000, 1000
MIN_RESULT, MAX_RESULT = -2000, 2000


class RequestError(ValueError):
    """The request does not satisfy the wire or operation contract."""


class HandlerContractError(RuntimeError):
    """Trusted handler returned a result outside the contract."""


@dataclass(frozen=True, slots=True)
class Operation:
    op: str
    value: int


def _double(value: int) -> int:
    return value * 2


def _increment(value: int) -> int:
    return value + 1


# Fixed developer-owned functions; no runtime plugin discovery.
_OPERATIONS: Mapping[str, Callable[[int], int]] = MappingProxyType(
    {"double": _double, "increment": _increment}
)


def _reject_duplicate_keys(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise RequestError("duplicate object key")
        result[key] = value
    return result


def _bounded_int(token: str) -> int:
    # JSON grammar is handled by the decoder; count digits before int conversion.
    digits = token[1:] if token.startswith("-") else token
    if len(digits) > MAX_INTEGER_DIGITS:
        raise RequestError("integer token too long")
    return int(token)


def _reject_number(_token: str) -> NoReturn:
    raise RequestError("only integer numbers are supported")


def parse_request(payload: bytes) -> Operation:
    if type(payload) is not bytes:
        raise RequestError("expected bytes")
    if not 1 <= len(payload) <= MAX_BYTES:
        raise RequestError("invalid request size")
    try:
        text = payload.decode("utf-8", errors="strict")
    except UnicodeDecodeError:
        raise RequestError("invalid UTF-8") from None
    try:
        data = json.loads(
            text,
            object_pairs_hook=_reject_duplicate_keys,
            parse_int=_bounded_int,
            parse_float=_reject_number,
            parse_constant=_reject_number,
        )
    except (json.JSONDecodeError, RecursionError):
        raise RequestError("invalid JSON document") from None

    if type(data) is not dict or set(data) != {"op", "value"}:
        raise RequestError("expected exactly op and value")
    op, value = data["op"], data["value"]
    if type(op) is not str or not 1 <= len(op) <= MAX_OP_CHARS:
        raise RequestError("invalid operation identifier")
    if op not in _OPERATIONS:
        raise RequestError("unsupported operation")
    if type(value) is not int or not MIN_VALUE <= value <= MAX_VALUE:
        raise RequestError("invalid integer value")
    return Operation(op, value)


def execute_request(payload: bytes) -> int:
    request = parse_request(payload)
    # All allowed operations are permitted for this local lab caller.
    # A service would enforce principal/resource authorization here.
    result = _OPERATIONS[request.op](request.value)
    if type(result) is not int or not MIN_RESULT <= result <= MAX_RESULT:
        raise HandlerContractError("handler returned an invalid result")
    return result


if __name__ == "__main__":
    print(execute_request(b'{"op":"double","value":3}'))
    print(execute_request(b'{"op":"increment","value":-2}'))
```

The `Operation` dataclass is immutable for ordinary field assignment, not an authorization token or security boundary. The public entry point takes bytes and always validates them. The registry is private by convention and read-only through its proxy; trusted in-process code can still replace a module global. The annotation is for maintainers, not runtime enforcement. Use of `NoReturn` documents that `_reject_number` always raises; the JSON decoder invokes only the predetermined hooks. We deliberately do not catch `MemoryError`, unexpected handler exceptions, or every `Exception` and classify them as client errors. Those failures need a different policy at the service boundary.

**Walkthrough:** for `b'{"op":"double","value":3}'`, the type and size checks pass; UTF-8 decoding produces text; the decoder calls `_bounded_int("3")` and later `_reject_duplicate_keys` with the object's pairs; validation verifies exactly two keys, a supported name and a bounded exact integer. The dataclass stores the normalized fields. The fixed mapping selects `_double`, which returns 6; result validation accepts it. For `value:true`, JSON decodes a boolean, but the explicit `type(value) is not int` check rejects it before dispatch. For two `op` keys, the pairs hook rejects even if both names and values would independently be valid.

**Why the limit is before decoding:** `len(payload)` reads byte count without scanning all bytes for an exact bytes object. A Unicode character can occupy multiple bytes; counting characters after decoding is not equivalent to limiting wire size. The small limit also restricts possible JSON nesting and token sizes, but is not a formal parser CPU/stack guarantee on every build. A valid but deeply nested document is not part of this schema. It may be parsed before being rejected; post-parse validation does not limit the earlier decoder work. A production adversarial-input parser may require a strict streaming parser with a pre-construction nesting limit and process quotas. Do not implement a fragile brace counter: quoted strings and escaping make naïve counting incorrect.

### 11.3 Independently specify and run tests

Create `test_operation_dispatch.py` in the same directory. The expected values below are specified from the contract, not derived by calling a second copy of the implementation. Test doubles only observe dispatch or simulate faulty trusted handlers; the positive arithmetic tests run real functions.

```python
# test_operation_dispatch.py
import unittest
from dataclasses import FrozenInstanceError
from types import MappingProxyType
from unittest.mock import Mock, patch

import operation_dispatch as app


class OperationTests(unittest.TestCase):
    def test_double_positive(self):
        self.assertEqual(app.execute_request(b'{"op":"double","value":3}'), 6)

    def test_increment_negative(self):
        self.assertEqual(app.execute_request(b'{"op":"increment","value":-2}'), -1)

    def test_inclusive_bounds(self):
        cases = [
            (b'{"op":"double","value":-1000}', -2000),
            (b'{"op":"double","value":1000}', 2000),
            (b'{"op":"increment","value":-1000}', -999),
            (b'{"op":"increment","value":1000}', 1001),
            (b'{"op":"double","value":0}', 0),
        ]
        for payload, expected in cases:
            with self.subTest(payload=payload):
                self.assertEqual(app.execute_request(payload), expected)

    def test_size_boundary(self):
        valid = b'{"op":"double","value":3}'
        limit = valid.ljust(app.MAX_BYTES, b" ")
        self.assertEqual(app.execute_request(limit), 6)
        with self.assertRaises(app.RequestError):
            app.execute_request(limit + b" ")

    def test_unicode_byte_size(self):
        payload = ('{"op":"' + 'é' * 130 + '","value":3}').encode("utf-8")
        self.assertGreater(len(payload), app.MAX_BYTES)
        with self.assertRaisesRegex(app.RequestError, "invalid request size"):
            app.execute_request(payload)

    def test_wrong_wire_type_and_encoding(self):
        for payload in ("{}", bytearray(b"{}"), b"", b"\xff", None):
            with self.subTest(payload=payload), self.assertRaises(app.RequestError):
                app.execute_request(payload)

    def test_invalid_json(self):
        for payload in (b'{"op":', b'{} {}', b'{"op":"double","value":03}'):
            with self.subTest(payload=payload), self.assertRaises(app.RequestError):
                app.execute_request(payload)

    def test_duplicate_keys(self):
        for payload in (
            b'{"op":"double","op":"increment","value":3}',
            b'{"op":"double","value":3,"value":4}',
            b'{"op":"double","value":3,"val\\u0075e":4}',
        ):
            with self.subTest(payload=payload), self.assertRaisesRegex(app.RequestError, "duplicate"):
                app.execute_request(payload)

    def test_wrong_shape(self):
        for payload in (
            b'[]', b'null', b'3', b'{}', b'{"op":"double"}',
            b'{"op":"double","value":3,"extra":0}',
            b'{"op":"double","value":{"n":3}}',
        ):
            with self.subTest(payload=payload), self.assertRaises(app.RequestError):
                app.execute_request(payload)

    def test_operation_allowlist(self):
        for payload in (
            b'{"op":"unknown","value":3}', b'{"op":"","value":3}',
            b'{"op":"DOUBLE","value":3}', b'{"op":3,"value":3}',
            b'{"op":"double ","value":3}',
        ):
            with self.subTest(payload=payload), self.assertRaises(app.RequestError):
                app.execute_request(payload)

    def test_invalid_numeric_values(self):
        for token in (b'true', b'false', b'null', b'"3"', b'3.0', b'3e0',
                      b'NaN', b'Infinity', b'-Infinity', b'1001', b'-1001', b'12345'):
            payload = b'{"op":"double","value":' + token + b'}'
            with self.subTest(token=token), self.assertRaises(app.RequestError):
                app.execute_request(payload)

    def test_invalid_input_never_invokes_handler(self):
        double = Mock(return_value=6)
        increment = Mock(return_value=4)
        with patch.object(app, "_OPERATIONS", MappingProxyType({"double": double, "increment": increment})):
            for payload in (b'{"op":"double","value":true}',
                            b'{"op":"double","value":1001}',
                            b'{"op":"double","value":3,"value":4}',
                            b'{"op":"unknown","value":3}',
                            b'{"op":"double","value":3,"extra":0}',
                            b'{"op":"double","value":3}'.ljust(257, b" ")):
                with self.subTest(payload=payload), self.assertRaises(app.RequestError):
                    app.execute_request(payload)
            double.assert_not_called()
            increment.assert_not_called()

    def test_valid_dispatch_exactly_once(self):
        double = Mock(return_value=6)
        increment = Mock(return_value=4)
        with patch.object(app, "_OPERATIONS", MappingProxyType({"double": double, "increment": increment})):
            self.assertEqual(app.execute_request(b'{"op":"double","value":3}'), 6)
            double.assert_called_once_with(3)
            increment.assert_not_called()

    def test_output_contract(self):
        for result in (True, 2001, -2001, "6", None):
            handler = Mock(return_value=result)
            with self.subTest(result=result), patch.object(app, "_OPERATIONS", {"double": handler}):
                with self.assertRaises(app.HandlerContractError):
                    app.execute_request(b'{"op":"double","value":3}')
                handler.assert_called_once_with(3)

    def test_unexpected_handler_error_propagates(self):
        handler = Mock(side_effect=RuntimeError("synthetic handler failure"))
        with patch.object(app, "_OPERATIONS", {"double": handler}):
            with self.assertRaisesRegex(RuntimeError, "synthetic handler failure"):
                app.execute_request(b'{"op":"double","value":3}')
            handler.assert_called_once_with(3)

    def test_normalized_value_and_registry(self):
        spec = app.parse_request(b'{"op":"increment","value":2}')
        self.assertEqual((spec.op, spec.value), ("increment", 2))
        with self.assertRaises(FrozenInstanceError):
            spec.value = 99
        with self.assertRaises(TypeError):
            app._OPERATIONS["other"] = lambda n: n


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run:

```bash
python -W error operation_dispatch.py
python -W error -m unittest -v test_operation_dispatch
```

Expected demonstration output is `6` and `-1` on separate lines. The suite defines 16 test methods (some use multiple subtests); expect all to pass. Record actual output, not this expectation. The `Mock` objects are controlled developer test doubles; requests cannot supply them. In particular, the no-dispatch test uses a valid return value for the mock, so an accidental invocation cannot be hidden behind a handler error. The handler failure test distinguishes unexpected implementation defects from rejected input. Output contract tests do not claim that wrong but in-range arithmetic is detected; the positive cases and boundary tests cover that behavior independently.

### 11.4 Verify the tests can fail

Keep a clean copy of `operation_dispatch.py` and unchanged tests. In a disposable copy only, remove the duplicate-key rejection, run the suite and verify a failure. Restore the code. Next, weaken the exact integer rule to allow a boolean or an out-of-range value, and verify the rejection test and no-dispatch test detect the regression. Restore. Finally remove the result-contract guard and verify the faulty-output test fails. Restore and rerun the baseline. Do not delete or weaken tests to make a mutation pass. This is controlled test sensitivity verification, not an exploit attempt. Record the actual results and hashes or diffs. If a mutation passes unexpectedly, improve the oracle, document the change and rerun the entire suite.

### 11.5 Architecture review and limits

Ask why the public API takes raw bytes instead of arbitrary Python objects. Bytes have a simple, bounded representation; accepting arbitrary object instances can allow custom protocols to execute during validation. Why reject duplicates rather than use the decoder's default? Because one request must have a single interpretation across components. Why not use `getattr(module, op)`? Because a protocol name should map to a deliberately exposed function, not arbitrary module attributes. Why reject nonstandard numbers? Because the operation is defined only for exact integers; rejecting them at decode time avoids silent coercion and floating-point corner cases.

A successful test run is not a security certification. The lab does not implement authentication, tenant authorization, request streaming, admission control, isolation, rate limiting, concurrent publication, audit storage or network transport. Its mapping is fixed, and the handlers have no shared mutable state. If you add side effects, the current correctness and resource argument no longer suffices. Keep the decoder and operation schema small. When an operation requires a privilege, authorize the validated request using a real caller identity and resource context before dispatch. Do not rely on a request field claiming a role. Log a bounded error category and request ID rather than raw submitted data; a production outer boundary should avoid exposing internal exception details.

## 12. Independent programming exercises

Complete these without AI first. They are separate exercises, not changes to the scheduled curriculum tree. Create local scratch files and tests. Hints are deliberately incomplete. Provide the requirements, test plan, code, actual results, and a short design rationale. Every exercise uses synthetic data and fixed developer code only. Do not create an endpoint that executes input text.

### E01 — Trace trusted execution phases (foundation–intermediate)

Build a short, fixed demonstration that compiles `value + 4`, then evaluates the same code object with `value=2` and `value=-1`. Add a fixed statement suite assigning `total`, and deliberately predict `SyntaxError` for a statement passed to string `eval`. Explain `None` returned by statement execution and distinguish compile-time error from runtime missing-name error. Do not accept text from input or read a file to execute.

Acceptance: results 6 and 3; independent namespace dictionaries; assignment observed only in the supplied state; syntax failure identified before evaluation; no dynamic external input. Hint: use three separate tests and `assertRaises` rather than catching every exception. Evidence: predicted values, actual output, explanation of each phase and at least one negative test.

### E02 — Namespace experiment and refactoring (intermediate)

Use a fixed developer-authored suite defining a function and a scale constant. Compare one namespace with two separate namespaces; predict the nested lookup failure. Replace dynamic definition with an ordinary function `scale_value(value, scale)` and compare the valid behavior. Explain how Python 3.13 default function locals differ from explicit dictionaries. Add an independent test of the refactored function with scale 0 and a negative number. Do not mutate shared built-ins or demonstrate bypasses.

Acceptance: correct explanation of the mapping difference, same valid behavior via direct function call, deterministic error in the separate-mapping case, and no dynamic execution in the refactored solution. Hint: inspect only the known keys, not the full globals. Evidence: before/after code and tests; short ADR selecting the simple function.

### E03 — Strict numeric configuration decoder (intermediate–advanced)

Design a decoder for a local request with exactly `batch_size` (1–64 exact integer) and `enabled` (exact boolean). Accept UTF-8 bytes up to 128 bytes; reject duplicates, wrong keys, malformed UTF-8 and nonstandard numeric values. Return an immutable configuration. Do not execute code or select arbitrary object attributes. Supply tests for valid 1 and 64, invalid 0 and 65, wrong boolean field type, duplicate escaped key spelling, extra key and 129 bytes. Hint: decoder hooks validate numeric tokens and object pairs; shape and business rules remain separate.

Acceptance: all required cases correctly accepted/rejected; no partial configuration exposed on rejection; no input coercion; documented bounds and remaining parser limitations. Evidence: test table with expected and observed results and redacted error categories.

### E04 — Dispatch with an explicit authorization decision (advanced)

Extend the *concept* of the lab in a new implementation, not the reference file. Add a trusted, locally constructed caller context with permission to `double` but not `increment`. Do not accept permissions from the request. Keep a separate validation phase and an authorization function. The unauthorized but structurally valid request must produce a distinct authorization error before any handler call. Use a test double to observe call counts; include invalid request, valid-but-denied request, valid authorized request and unexpected handler exception. Do not access real accounts or services.

Acceptance: zero invocations for invalid/denied requests; one invocation for approved operation; no identity derived from submitted JSON; authorization is separate from schema validation; test both positive and negative decisions. Hint: pass caller context from a trusted composition root and check permission after normalization. Evidence: trust-boundary diagram, tests and explanation of why the fixed registry alone does not authorize users.

### E05 — Security code review and migration design (advanced)

On paper, review the following pseudocode — it is **not** a runnable implementation:

```text
request text -> try literal parser -> on error execute as Python
request name -> look up arbitrary attribute on a service object
result -> log full request and runtime namespace
```

Identify at least five independent issues, including fallback execution, excessive authority, resource limits, lack of authorization and information exposure. Replace the design with explicit operation dispatch, validated schema, bounded data and redacted diagnostics. For a fixed synthetic sample, implement a pure handler and write an independent regression test that rejects unsupported operations. Add a code-review checklist for an AI-generated version. Do not implement or run the risky pseudocode.

Acceptance: diagram with all trust boundaries, reasoned rejection of namespace and AST-based containment claims, bounded parser contract, explicit permitted actions, no execution fallback and no logging of arbitrary payloads. Evidence: short ADR, corrected implementation, test results and oral defense explaining why each control exists.

## 13. Systematic debugging and code review

Use symptoms to localize a defect before changing the code. Record inputs only when they are synthetic and bounded. Production evidence requires authorization and redaction.

| Symptom | Likely layer | Investigate | Corrective action |
|---|---|---|---|
| `SyntaxError` with fixed expression | Parse or compile | Mode, expression vs statement, context | Use correct mode or ordinary function; never retry unknown text as statements |
| `NameError` in a dynamically defined function | Runtime scope | Explicit globals and locals, function globals | Replace with normal function and explicit dependency |
| Expected variable not visible after `exec` in a function | Namespace semantics | 3.13 default locals versus explicit mapping | Use explicit dictionary for trusted diagnostic or remove dynamic execution |
| `exec` returns `None` | API result | Expected side effect or assignment | Retrieve known result from explicit state, or call function directly |
| JSON accepts boolean | Schema | `bool` is subclass of `int` | Enforce exact type if required |
| Duplicate keys lost | Decode | Default last-wins behavior | Reject duplicates with pairs hook before dictionary conversion |
| Operation unexpectedly invoked on rejected request | Control flow | Validation order, fallback, mocked call count | Move all checks before dispatch; remove fallback |
| In-range but wrong result | Domain logic | Independent expected values | Test real handler results, not just output bounds |
| Long input rejected only after decoding | Resource boundary | Ingress allocation, byte length vs chars | Bound bytes before reading in production; check before decoding |
| Error exposes request contents | Error boundary | Logging, chained exceptions, traceback access | Use redacted structured errors and controlled logging |

A useful static review of this lab looks for execution built-ins, imports selected by request data, arbitrary attribute names, dynamic class creation, user-defined decoders and `pickle` usage. The absence of these constructs is necessary for this design, not sufficient for all security properties. Inspect validation order, registry ownership and handler implementation too. Review tests for meaningful independent expected behavior, not simply coverage numbers. Verify that invalid inputs never reach handler calls; do not accept a test that only checks the final exception if the handler could have run first.

## 14. Performance, memory and engineering trade-offs

### 14.1 Cost model

Let `B` be the number of request bytes, `K` the number of object key-value pairs decoded, and `D` the nesting depth. UTF-8 decoding generally scans the input and needs storage proportional to the decoded text. JSON processing and duplicate detection in a simple bounded document typically require work proportional to input and parsed objects; dictionary insertion and lookup are expected constant time per operation in ordinary conditions, not universal worst-case guarantees. Decoder allocation, recursion and numeric conversion are separate costs. We cap B at 256 for the lab, so K and D cannot grow without bound for this particular input grammar, but runtime implementation costs still matter. The parser can reject a document before schema validation, and validation cannot undo allocations already made. The normalized dataclass holds two fields. The two trusted arithmetic operations operate on small bounded integers, so work and result size are bounded under the specified value range. Do not generalize this to arbitrary-size Python integers, whose costs depend on operand size.

For ordinary calls, `double(n)` needs no parse/compile step. String-form dynamic evaluation adds parsing and compilation; precompiled code avoids repeated parsing/compilation for the same fixed program but still incurs execution and namespace handling. Neither optimization changes the trust requirement. Caching code objects from requests is not an acceptable optimization. Caching arbitrary request-derived keys can also grow memory without bound. Start by avoiding unnecessary dynamic execution; measure the actual application before optimizing.

**Demo D14 — measure only trusted fixed operations.**

```python
from statistics import median
from timeit import repeat


def double(n):
    return n * 2


scope = {"value": 3}
code = compile("value * 2", "<fixed-timing>", "eval")
# Warm up each callable with a known result, outside the measurement.
cases = {
    "direct": lambda: double(3),
    "compiled": lambda: eval(code, scope),
    "string": lambda: eval("value * 2", scope),
}
for name, operation in cases.items():
    assert operation() == 6
    samples = repeat(operation, number=2000, repeat=5)
    print(name, "seconds:", [round(s, 6) for s in samples],
          "median microseconds/call:", round(median(samples) / 2000 * 1e6, 3))
```

Run locally, record all five samples per case, exact runtime, workload and units. This compares three different invocation paths for fixed toy arithmetic; it includes lambda call overhead and the chosen namespace, and not request validation, I/O, ML inference or network cost. It is not a fair basis for universal speed ratios, and it intentionally does not time hostile input. `timeit` disables GC during timing by default; machine load and runtime specialization may affect observations. Use Module 21 for rigorous profiling and benchmarking. If the direct path is not fastest on another build, investigate rather than falsifying results; security and architectural simplicity remain independent of the timing.

### 14.2 Decision guide

| Design | Benefit | Cost/risk | Use when |
|---|---|---|---|
| Ordinary function | Clear contract, straightforward tests and typing | Less runtime variability | Behavior is known at design time |
| Explicit registry | Bounded selectable behaviors, reviewable dispatch | Must maintain keys and policy | A finite set of trusted operations is required |
| Structured declarative specification | Portable data, versionable schema | Parsing, validation and evolution effort | Users choose configurations, not programs |
| AST inspection | Analyze trusted source structure without running it | Incomplete semantic knowledge; parser cost | Migration diagnostics or controlled code transformations |
| Dynamic Python execution | Full language flexibility | Broad authority, hidden dependencies, runtime errors, resource risks | Authorized developer-owned tooling with a justified requirement; never arbitrary service input |

## 15. Compatibility, implementation boundaries and safe execution

| Feature | Documented availability / scope | Teaching decision |
|---|---|---|
| `eval`, `exec`, `compile` | Longstanding built-ins | Demonstrate fixed trusted inputs on 3.13 |
| `exec(..., closure=...)` | Added in 3.11 | Awareness only; no exercise requiring closure execution |
| `globals=` and `locals=` keywords in `eval`/`exec` | Added in 3.13 | Use positional mappings for examples |
| Default optimized-scope locals semantics | Changed in 3.13 (PEP 667) | Explicit demonstration targets 3.13+; do not assume older outcomes |
| `ast.literal_eval("set()")` | Supported from 3.9 | Trusted literal only |
| `dataclass(..., slots=True)` | Added in 3.10 | Lab uses immutable ordinary configuration record |
| JSON default integer conversion limit | Default `parse_int` uses `int` length protection from 3.11 | Lab adds its own smaller token bound; never rely on interpreter default for schema |

Treat these as documented feature boundaries, not a claim of compatibility across all patch releases, implementations, builds or operating systems. The instruction baseline is CPython 3.13; run each intended support row on a real interpreter, not merely a parser simulation. The standard-library APIs define language-level behavior; exact compiler internals, exception message wording, stack usage and timings can differ across implementations and releases. The lab intentionally does not depend on bytecode offsets, object addresses, CPython allocation constants, native extensions, JIT features, or private runtime APIs. Static annotations are not runtime checks; a static checker can strengthen maintainability but is not a security verifier.

Python's `eval`/`exec` can raise auditing events for execution and possibly compilation. Such events are useful for visibility in appropriate controlled tooling, but observing them does not make a request safe or give a general-purpose security sandbox. We defer interpreter instrumentation and audit architecture to the appropriate runtime/security modules. Never add audit hooks to a shared application as an experiment. The safe exercise policy remains fixed developer-authored examples only.

## 16. Real-world engineering applications

| Discipline | Example requirement | Engineering approach |
|---|---|---|
| Backend engineering | User-selectable report aggregation | Schema for operation and parameters; authorized handlers, no expression evaluation |
| Data engineering | Pipeline configuration for known transformations | Validated configuration, explicit transformation registry, bounded batch size |
| DevOps/platform | Deployment policy configuration | Versioned reviewed configuration, trusted controllers, no execution of arbitrary submitted text |
| ML engineering | Feature scaling or metric selection | Finite operation vocabulary, typed parameters and deterministic tests |
| MLOps | Select a model preprocessing version | Approved artifact IDs mapped to reviewed implementations; validate model/data contracts |
| Generative AI | LLM produces structured tool arguments | Parse, validate, authorize and constrain tool calls; generated text is not trusted Python |
| Agent engineering | Agent requests an action | Explicit tool schema, least privilege, human approval when required; no execution fallback |
| AI infrastructure | Cost-control or routing rule selection | Bounded policy data and reviewed strategy functions; measured resource budgets |

A model that produces valid JSON can still request an inappropriate or unauthorized operation. Schema validation cannot establish factual accuracy, user intent, or action authorization. Separate those responsibilities. For example, a cost-optimization service may allow a choice of reviewed routing strategies and budget limits; it should not accept arbitrary Python from a generated suggestion. This lesson covers the local programming boundary, not distributed access-control architecture or deployment certification.

## 17. Independent knowledge assessment

Answer closed-notes, then compare with the compact guide. For incorrect answers, reproduce a safe example or draw the relevant diagram. Do not use external Python payloads in experiments.

| # | Question |
|---|---|
| 1 | Why is the distinction between expressions and statements not a security distinction? |
| 2 | What does string-form `eval` return? What does `exec` return on success? |
| 3 | Can `eval` accept a code object compiled in `exec` mode? What is the result? |
| 4 | Why does successful `ast.parse` not establish successful compilation? |
| 5 | How can code compile successfully but raise `NameError` at runtime? |
| 6 | What happens to a supplied globals dictionary lacking `__builtins__`? |
| 7 | Why do two separate `exec` mappings produce a nested-function scope surprise? |
| 8 | What changed for default optimized-scope locals in 3.13? |
| 9 | Does a runtime exception undo earlier assignments or external side effects? |
| 10 | Why is restricting built-ins not a security sandbox? |
| 11 | Why is a simple AST node allowlist insufficient to certify arbitrary Python execution? |
| 12 | What is the difference between `ast.literal_eval` and `eval`? Why is the former not safe for arbitrary unbounded input? |
| 13 | Why must JSON parsing be followed by schema and value validation? |
| 14 | Why do we reject duplicate keys at the pairs-hook phase? |
| 15 | Why must the lab reject `True` even though it behaves like an integer in Python? |
| 16 | How do you prove that a rejected request did not invoke a handler? |
| 17 | What is the difference between validation, operation allowlisting and authorization? |
| 18 | When would you choose a registry over dynamic Python execution, and what limitations remain? |

### Answer guide

1. Expressions may invoke functions and object protocols, performing side effects; grammar does not constrain authority.
2. `eval` yields the expression value, `exec` yields `None` on normal completion.
3. Yes; the statement code executes and `eval` returns `None`.
4. Parsing can accept structures that fail later compilation constraints, such as a top-level return.
5. Compilation does not require every runtime name to exist; name resolution depends on the execution context.
6. Python inserts a built-ins reference; `{}` does not mean no built-in names.
7. The function uses the globals mapping, not the distinct top-level locals as its enclosing lexical scope.
8. `locals()` snapshots in optimized scopes no longer implicitly share one mutable namespace; use explicit mappings for observable dynamic state.
9. No; exception handling is not transaction rollback.
10. Name restrictions do not isolate resources, authority or all reachable object behavior.
11. Syntactic shape does not prove runtime semantics, operand behavior, resource costs or filter completeness.
12. Literal parsing accepts restricted data structures, not arbitrary expressions; parser stack, memory and CPU consumption remain possible.
13. Syntax allows values and structures outside the business contract; decoder defaults may also allow nonstandard numbers and repeated names.
14. Conversion to a dictionary would otherwise discard earlier values, destroying evidence of duplication.
15. The domain contract requires exact integers; `bool` is an `int` subclass but represents a different semantic value.
16. Use a controlled test double with a valid return value and `assert_not_called`, plus rejection assertions; exercise the real handlers on positive cases.
17. Validation verifies request structure/range, allowlisting selects known operations, authorization verifies the particular caller may perform the action.
18. Use a finite registry when the operation vocabulary is known; it still needs trusted handler provenance, validation, authorization where applicable, resource limits and tests.

## 18. Mastery verification, evidence and curriculum handoff

### 18.1 Completion evidence

Use the approved shared evidence and review templates when available. Until then, keep a local record with the following fields: lesson ID, exact interpreter version, implementation, platform, dependency list (none external), run commands, actual stdout/stderr, test names/counts and results, negative cases, mutation diffs and restoration, source references, observed limitations, and your own explanation. Record the source and version of documentation used; do not copy secrets, namespaces or raw production input. Mark unavailable runtimes as not tested. Never copy the expected output in place of execution evidence. A course file being generated is not evidence that you have completed the lab.

### 18.2 AI-assisted coding verification

Before using AI, independently implement at least E01 and E03 and write the test plan for E04. If AI proposes an implementation, read every execution path: look for `eval`/`exec`, execution fallback after literal parsing, broad exception handlers, unknown-operation default dispatch, duplicate-key loss, coercion of booleans, unbounded input, arbitrary attribute selection, swallowed handler exceptions and logs containing raw data. Do not run unexplained AI-generated code. Review source before execution and run only owned, controlled specimens. Keep independent tests unchanged while evaluating candidate code. Reject test deletion, mocking the entire implementation, or replacing meaningful assertions with trivial ones. Modify one requirement independently and explain why your new tests fail the old implementation and pass the corrected one. Defend the design without AI or notes.

### 18.3 Proposed lesson mastery gate

| Mandatory evidence | Pass condition |
|---|---|
| Prerequisites | All entry diagnostics explained or remediated |
| Core semantics | Trace string and code-object forms, namespace behavior and error phases correctly |
| Security reasoning | Explain why namespace and AST restrictions do not establish a sandbox; never execute untrusted text |
| Guided lab | All 16 baseline tests pass on intended interpreter with actual logs |
| Test sensitivity | Detect each controlled defect with unchanged tests, restore and rerun |
| Independent work | Complete all five exercises; E03 negative tests reject invalid configuration; E04 demonstrates no unauthorized dispatch |
| Assessment | At least 16 of 18 correct on first or remediated independent attempt; explain every missed question |
| Independent defense | Explain trust boundary, resource limits, handler policy, and one bug fix without assistance |

The threshold and time estimates are proposed lesson guidance, not a substitute for approved module/stage gates. All safety-critical criteria are mandatory regardless of score. If any request path still executes user-provided Python or invokes handlers before required checks, the exercise does not pass. If environment or governance evidence is missing, mark it unresolved rather than declaring mastery.

### 18.4 Handoff

Previous lesson: [08 — AST and code generation basics](08-ast-and-code-generation-basics.md). Use its structural analysis knowledge to review code without executing it. Next scheduled lesson: [10 — Designing declarative APIs and mini-DSLs](10-designing-declarative-apis-and-mini-dsls.md). It will extend this simple request schema into a deliberately scoped declarative interface with explicit planning and execution boundaries. Lesson 26.11 will consolidate the decision to prefer explicit registries, and the module project will combine bounded declarative requests with trusted dispatch. Do not start a new lesson until you can explain and demonstrate the current safety boundary; future file links refer to the original curriculum paths.
