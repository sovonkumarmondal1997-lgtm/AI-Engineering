# 01 — Source-to-Bytecode Pipeline

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C07-Advanced Python Language and Runtime Engineering/` |
| Module | `27-CPython-Internals-and-Runtime-Behaviour/` |
| Subcategory | `SC01-Compilation-Bytecode-and-Interpreter-Execution/` |
| Lesson | 27.01 — `01-source-to-bytecode-pipeline.md` |
| Scheduled position | Category 28/44; module 01/17 |
| Depth | Core conceptual; specialist introduction to compiler internals |
| Instructional runtime | CPython 3.13; demonstrations observed on 3.13.5 |
| Suggested study | 3–4 hours, including independent practice (adjust for remediation) |

## 1. Purpose and learning outcomes

You already know how to write Python programs. Now investigate what happens between saving a `.py` file and observing a result. When a service fails during startup, a module produces a `SyntaxError`, or an optimization seems to change performance, an engineer needs to determine which stage of the runtime is responsible. Understanding compilation makes that diagnosis systematic rather than speculative.

By the end, you should be able to:

- Draw and explain the path from encoded source to tokens, AST, scope analysis, compiler representations, code object and execution.
- Distinguish the Python language, CPython implementation, Python bytecode and native processor instructions.
- Inspect tokens, ASTs, symbol tables and code-object metadata without running application code.
- Use `compile()` with all three ordinary execution modes and explain its relevant options.
- Reproduce and distinguish decoding, parsing, contextual compilation, runtime and logic failures.
- Explain the creation, validation and limits of `.pyc` caches and `__pycache__`.
- Trace a version-pinned CPython compiler entry point and make evidence-based, portable engineering decisions.
- Implement and independently test a small static API-call checker, without importing or executing the inspected source.

### 1.1 Prerequisites and remediation

| Prior owner | Knowledge to bring | Quick diagnostic (without AI) |
|---|---|---|
| Computer Fundamentals | CPU instruction cycle, memory, process and operating system | Explain why a CPU cannot directly execute Python source text. |
| 02 and 04 | Expressions, statements, local/global names, closures | Predict `def f(x): return x + 2` when called with `5`. |
| 06, 07, 15 | Exceptions, file encoding and bytes | Explain the difference between `b"abc"` and `"abc"`; distinguish `SyntaxError` and `NameError`. |
| 08, 23 | Module execution; reading implementation source | Explain when top-level module statements run and how to choose a release tag. |
| 09, 17, 20 | Test contracts, secure input boundaries, regression tests | Write a negative test that fails if an expected exception is not raised. |
| 24.04, 26.08, 26.09 | Syntax compatibility, ASTs and dynamic execution risks | Parse `x + 2` without evaluating it; explain why `eval(user_input)` is unsafe. |
| 21 | Profiling and measurement | Explain why counting instructions is not a benchmark. |

If a diagnostic is difficult, revisit its owner before continuing. The lesson revises only the necessary compiler context; it does not replace the earlier material. Learn in this order: mental model → inspect representations → separate compilation and execution → cache experiments → static checker → independent assessment.

### 1.2 Scope and downstream dependencies

The next lesson, `02-reading-bytecode-with-dis.md`, owns detailed opcode reading, jumps and stack effects. File 03 owns frames, call stacks and evaluation-loop details; File 07 owns specialization and JIT. File 04 owns import machinery; Files 11–12 own portability and optional builds. Module 26 owns AST transformations and secure declarative API design. This lesson is not a compiler-construction course, nor an invitation to modify CPython internals.

## 2. Establish the correct mental model

| Term | Meaning |
|---|---|
| Python | Programming language: rules for syntax and observable program behavior. |
| CPython | A particular implementation of Python, predominantly implemented in C. |
| Source code | Human-readable program text, usually stored as encoded bytes. |
| Compiler | Translates a program into another representation. It need not produce native code. |
| Interpreter | Executes a program representation according to its semantics. |
| Lexer/tokenizer | Recognizes meaningful units of source, such as identifiers, operators and literals. |
| Parser | Applies grammar rules to determine syntactic structure. |
| AST | Abstract Syntax Tree: structured representation of constructs and their relationships. |
| Symbol table | Compiler's record of identifier binding and scope classifications. |
| Intermediate representation (IR) | Internal form used to generate, analyze or optimize instructions. |
| Code object | Python object describing executable compiled code and related metadata. |
| Bytecode | Instructions for CPython's virtual execution machinery. |
| Frame | Execution context for a code block, including active state and access to namespaces. |
| Machine code | Native instructions for a processor architecture, such as x86-64 or ARM64. |

Calling Python an interpreted language does not imply the absence of compilation. In ordinary CPython execution, a source code block is compiled before its statements run. A C or Rust application may be compiled ahead of time to native instructions; CPython normally translates Python source into its own bytecode and executes it using native interpreter machinery. These are different compilation targets, not mutually exclusive categories of languages.

### 2.1 End-to-end pipeline

```text
.py file (bytes) or in-memory text
        |
        v
source decoding (when bytes are supplied)
        |
        v
lexical analysis: tokens -----------------------> lexical/encoding errors
        |
        v
PEG parser + grammar: AST ----------------------> syntax errors
        |
        +----> ast.parse(): inspect tree, stop here by default
        |
        v
compiler preparation: future flags, AST optimization,
contextual checks and symbol-table/scope analysis --> compilation errors
        |
        v
intermediate instruction sequence
        |
        v
control-flow graph + compiler optimizations
        |
        v
assembly: final code object (bytecode + metadata)
        |                           |
        |                           +--> eligible module .pyc cache on disk
        |                                 (validated cache may bypass source compilation)
        v
execution context / interpreter frame
        |
        v
interpreter dispatch, Python object operations ---> runtime exceptions
        |
        v
observable results / state changes

Underlying hardware: CPU executes native interpreter / library machine code.
Optional execution path: some CPython builds may use JIT-generated native code.
```

This is a conceptual map for CPython 3.13, not a mandatory pipeline for every Python implementation. The compiler can combine or reorder internal checks; errors do not always map to one internal function. A `.pyc` stores compiled code, not the output of executing a module. A valid cache can skip source compilation but cannot skip the first normal execution of module code in a fresh process.

## 3. Environment and working method

Use a trusted installation of CPython 3.13 (a security-maintained patch for real work). The precise output samples in this lesson are observations on 3.13.5, not a recommendation to install that old patch. No packages, network access, compiler toolchain, elevated permissions or GPU are necessary. A normal Linux, macOS or Windows workstation with a compatible CPython installation should suffice; the observed environment is Linux only.

Run `python --version` and `python -c "import sys, platform; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"`. If your executable is named `python3` or you use `py -3.13`, consistently substitute that command. Record the actual version and build, e.g. `python -c "import sysconfig; print(sysconfig.get_config_var('Py_GIL_DISABLED'))"` (build configuration, not runtime lock state). Use fresh processes and ordinary optimization level (`python` without `-O` or `-OO`; ensure `PYTHONOPTIMIZE` is unset).

For each demonstration, predict the outcome, paste the entire Python block into a temporary script such as `demo.py` in a private scratch directory outside the curriculum tree, then run `python demo.py`. Each demonstration is standalone. For closer isolation use `python -I -S demo.py` (the verification command). Output blocks marked **Observed** are actual sample executions, not universal snapshots. Delete scratch files when finished. Do not name scripts `ast.py`, `dis.py`, `tokenize.py`, `symtable.py` or `types.py` because they may shadow standard-library modules.

Use only fixed, harmless, locally authored snippets. Keep snippets under 4 KiB, no generated deeply nested syntax, no loops with unbounded work, and stop an unexpected run after ten seconds. These are lab constraints, not security guarantees. Parsing/compilation can exhaust resources even without evaluating source; they are not a sandbox. Never execute arbitrary source supplied by users, model outputs, plugins or unknown files. Never load untrusted `.pyc` or `marshal` data. Do not use real credentials or proprietary code in diagnostics.

## 4. Stage 1 — Source encoding and lexical analysis

A source file is stored as bytes; parsing requires characters. Python source defaults to UTF-8, with an optional encoding declaration on the first or eligible second line. If the second line declares an encoding, the first must be comment-only. A UTF-8 BOM may also identify UTF-8. Source encoding is distinct from the encoding of data read later using `open()`.

After decoding, lexical analysis groups characters into tokens. A token has a kind, spelling and position. Indentation is meaningful: logical line boundaries and changes in indentation produce structural tokens. Spaces separating operators usually do not become distinct grammar tokens; comments are ignored by the parser but exposed by the public `tokenize` tool. Physical lines can be joined into one logical line, for example within parentheses.

Consider `total = price + 2`. Its significant units are identifier `total`, assignment `=`, identifier `price`, operator `+`, literal `2`, then the line ending. The tokenizer cannot decide whether `price` is bound to a value. That is a later semantic/runtime concern.

### Demonstration D1 — Inspect encoded text and tokens

```python
import io
import token
import tokenize

source = '# coding: latin-1\nlabel = "café"\n'.encode('latin-1')
encoding, _ = tokenize.detect_encoding(io.BytesIO(source).readline)
print('encoding:', encoding)
code = compile(source, '<encoding-demo>', 'exec', dont_inherit=True)
namespace = {}
exec(code, namespace)  # fixed local source only
assert namespace['label'] == 'café'
print('value:', namespace['label'])

source = b'if ready:\n    total = price + 2\n'
for item in tokenize.tokenize(io.BytesIO(source).readline):
    print(token.tok_name[item.type], repr(item.string))
```

**Observed (D1, CPython 3.13.5):**

```text
encoding: iso-8859-1
value: café
ENCODING 'utf-8'
NAME 'if'
NAME 'ready'
OP ':'
NEWLINE '\n'
INDENT '    '
NAME 'total'
OP '='
NAME 'price'
OP '+'
NUMBER '2'
NEWLINE '\n'
DEDENT ''
ENDMARKER ''
```

`detect_encoding(readline)` returns the detected codec and the byte lines already consumed. `tokenize.tokenize()` accepts a byte-line reader and yields `TokenInfo` records; `.type`, `.string`, `.start`, `.end` and `.line` are their fields. Operators share the public `OP` kind; `.exact_type` distinguishes them. Keywords may appear as `NAME` in the public scanner; the grammar recognizes their special roles. Use `generate_tokens()` for a text-line reader; it does not return an `ENCODING` token. The public tool is for valid Python source, not a reliable validator of malformed text or an exact dump of all internal parser tokens.

Notice that `INDENT` and `DEDENT` communicate block structure. No name `ready` or `price` needs to exist because the second snippet is only tokenized. As an experiment, add parentheses spanning two lines and predict which physical newline is not a logical statement terminator.

## 5. Stage 2 — Grammar, parsing and AST

Grammar describes legal arrangements of tokens. For example, an assignment has a permitted target and a value expression. Operator precedence determines that `x + 2 * 3` groups multiplication before addition. CPython adopted a PEG parser in Python 3.9 (PEP 617); the old parser is no longer used in 3.13. PEG stands for Parsing Expression Grammar: rules include ordered choices, sequences and repetition. You do not need to implement the parsing algorithm here.

An AST describes meaningful program structure rather than preserving every source character. Compare:

```text
x + 2 * 3                 Expression
                              |
                            BinOp (+)
                           /         \
                      Name(x)       BinOp (*)
                                     /      \
                               Constant(2) Constant(3)
```

The parser constructs a tree, not the value of `x`. Formatting and comments are generally not preserved as AST nodes; source locations and optional type-comment information are available. In CPython 3.13, `ast.parse()` defaults to `optimize=-1`, which selects the ordinary AST path (rather than the explicitly optimized AST path); requesting a positive optimization level can produce an optimized AST. Later compiler passes may simplify expressions even when `optimize=0`.

### Demonstration D2 — Inspect a tree and compare representations

```python
import ast

source = 'x + 2 * 3'
tree = ast.parse(source, filename='<ast-demo>', mode='eval')
print(ast.dump(tree, indent=2))
assert isinstance(tree.body.op, ast.Add)
assert isinstance(tree.body.right.op, ast.Mult)
code = compile(tree, '<ast-demo>', 'eval', dont_inherit=True, optimize=0)
assert eval(code, {'x': 4}) == 10  # trusted fixed expression only
print('value:', eval(code, {'x': 4}))
print('constants:', code.co_consts)
```

**Observed (D2, CPython 3.13.5):**

```text
Expression(
  body=BinOp(
    left=Name(id='x', ctx=Load()),
    op=Add(),
    right=BinOp(
      left=Constant(value=2),
      op=Mult(),
      right=Constant(value=3))))
value: 10
constants: (6,)
```

The `Expression` wrapper is used for `eval` mode. `BinOp` holds `left`, `op`, `right`; `Name` contains an identifier and a context (here `Load`); `Constant` contains a literal value. `ast.dump(..., indent=2)` exposes structure. `ast.parse()` returns an AST, while `compile(tree, ..., 'eval')` normally returns a code object. Observe the constant folding in this specimen; it is an optimization, not an instruction layout contract. The computation did not run until `eval`.

`ast.parse(source, feature_version=(3, 12))` can request best-effort older grammar behavior, not an actual older interpreter. Passing a compatible grammar probe says nothing about runtime API availability or library compatibility. Full compilation adds contextual checks that AST parsing can omit. Revisit 26.08 for AST transformations; this lesson needs only representation and inspection.

## 6. Stage 3 — Semantic analysis and symbol tables

Semantic analysis asks contextual questions beyond the arrangement of tokens. For example, `return 1` can be represented as a `Return` AST node, yet an ordinary module is not a function body. CPython rejects that use when compiling. It also determines which names belong to which scope. It does not generally prove that arbitrary expressions have correct types or that runtime names will exist.

A symbol table tracks identifier definitions, references, declarations and scope. Within ordinary functions, assignments generally classify a name as local throughout that block unless `global` or `nonlocal` changes that classification. Free variables refer to bindings from an enclosing function scope; cell variables are locals made accessible to nested functions. Global and built-in names are resolved in execution rather than captured as closure cells. This classification is distinct from the actual runtime values stored in namespaces.

### Demonstration D3 — Inspect static scope and runtime closure

```python
import symtable

source = '''rate = 3
def outer(base):
    offset = 2
    def inner(value):
        return base + offset + value + rate
    return inner
'''
root = symtable.symtable(source, '<scope-demo>', 'exec')
outer = root.get_children()[0]
inner = outer.get_children()[0]
for name in ('base', 'offset', 'value', 'rate'):
    symbol = inner.lookup(name)
    print(name, 'local=', symbol.is_local(),
          'free=', symbol.is_free(), 'global=', symbol.is_global())
assert inner.lookup('value').is_parameter()
assert inner.lookup('base').is_free()
assert inner.lookup('rate').is_global()
namespace = {}
exec(compile(source, '<scope-demo>', 'exec'), namespace)
fn = namespace['outer'](10)
print('outer cells:', namespace['outer'].__code__.co_cellvars)
print('inner free:', fn.__code__.co_freevars)
print('result:', fn(5))
assert fn(5) == 20
```

**Observed (D3, CPython 3.13.5):**

```text
base local= False free= True global= False
offset local= False free= True global= False
value local= True free= False global= False
rate local= False free= False global= True
outer cells: ('base', 'offset')
inner free: ('base', 'offset')
result: 20
```

`symtable.symtable(source, filename, compile_type)` returns a top-level `SymbolTable`. `get_children()` exposes nested blocks; `lookup(name)` returns a symbol (unknown names raise `KeyError`). `is_local()`, `is_global()`, `is_free()` and `is_parameter()` report compile-time classifications, not whether a value is available. The public `symtable` interface has version-specific additions; use the demonstrated methods rather than internal flags. On the runtime side, the function stores closure cells and a global namespace reference. The code object carries variable names, not those live values.

The following diagram explains why symbol-table information is useful before bytecode generation:

```text
module: rate -> global binding at execution
  outer: base, offset -> local bindings shared with inner
    inner: value -> parameter/local
           base, offset -> free variables (closure)
           rate -> global lookup
```

Predict what would change if `inner` assigned `offset = 7` before returning. Then verify using the same fixed snippet with that modification. Refer back to Module 04 for `nonlocal` and `UnboundLocalError`.

## 7. Stage 4 — Compilation, IR and assembly

The compiler uses the AST and scope information to generate executable instructions. The release-tagged CPython 3.13.5 compiler provides this conceptual sequence:

1. Prepare future-feature flags, optimize the AST and determine identifier scopes.
2. Translate constructs into an internal instruction sequence; branches initially refer to logical targets.
3. Form a control-flow graph (CFG) and optimize instruction flow.
4. Assemble the final instruction stream and metadata into code objects, including nested code objects for function bodies.

A **basic block** is a straight-line region of instructions with control entering at its beginning and normally leaving at its end; a CFG connects these regions by possible transfers of control. The diagram omits exception edges for clarity:

```text
if score >= 80:
    label = "pass"
else:
    label = "review"
print(label)

        [compare score >= 80]
             /          \
         true            false
          |                |
  [label = pass]     [label = review]
          \                /
              [print(label)]
```

An internal instruction sequence is not necessarily final bytecode. Optimization can fold constant expressions and simplify unreachable paths. Assembly resolves control-flow targets, creates the byte representation and records constants, names, source positions, stack requirements and other execution metadata. These mechanisms are implementation-specific; optimization is constrained by observable language behavior and documented options. `optimize=0` does not disable every optimization.

### 7.1 Guided source investigation

Use the exact [CPython v3.13.5 `Python/compile.c`](https://github.com/python/cpython/blob/v3.13.5/Python/compile.c) tag (the [raw view](https://raw.githubusercontent.com/python/cpython/v3.13.5/Python/compile.c) is a fallback). Locate its opening compiler-pass description, `_PyAST_Compile`, `compiler_setup`, `compiler_mod` and `optimize_and_assemble`. Trace their relationships on paper. `Python/symtable.c`, `Python/flowgraph.c`, `Python/assembler.c` and `Grammar/python.gram` are relevant adjacent components to investigate if needed. Do not compile or alter CPython for this exercise. Internal filenames, C functions and stages may change. Record tag, inspected region and what it establishes. If unavailable, mark that evidence blocked; do not substitute a guessed source reading.

## 8. Stage 5 — Code objects and Python bytecode

A code object is a reusable, compiled description of a code block. It is not a source file, function instance, execution frame or native executable. It does not carry a function's live globals, default arguments or closure cells. A function object combines a code object with execution context and other metadata; calling the function establishes active execution state.

| Attribute | What to inspect |
|---|---|
| `co_code` | Byte representation of CPython instructions; may not represent the currently specialized execution form. |
| `co_consts` | Tuple of constants, which can include other code objects and folded values. |
| `co_names` | Tuple of referenced names used by relevant instructions (not every identifier). |
| `co_varnames` | Local names, starting with parameters in function code. |
| `co_cellvars`, `co_freevars` | Closure-related local and free variable names. |
| `co_argcount`, `co_posonlyargcount`, `co_kwonlyargcount` | Parameter counts. |
| `co_nlocals`, `co_stacksize` | Local-variable count and evaluation-stack requirement, not native stack bytes. |
| `co_filename`, `co_firstlineno`, `co_name`, `co_qualname` | Diagnostic identity and source location metadata. |
| `co_flags` | Encoded compiler/interpreter properties; avoid hard-coding undocumented flags. |
| `co_lines()`, `co_positions()` | Mapping between compiled code and source locations, with missing or artificial locations possible. |

Code objects have immutable public state. Do not patch bytecode, construct arbitrary `CodeType` instances or infer executable semantics from raw bytes manually. The next lesson introduces `dis` in depth.

### Demonstration D4 — Trace the roadmap specimen

```python
import ast
import dis
import types

source = 'x + 2'
tree = ast.parse(source, mode='eval')
code = compile(tree, '<demo>', 'eval', dont_inherit=True, optimize=0)
assert isinstance(code, types.CodeType)
assert 'x' in code.co_names and 2 in code.co_consts
print('names:', code.co_names)
print('constants:', code.co_consts)
print('bytecode type:', type(code.co_code).__name__)
dis.dis(code)
print('with x=5:', eval(code, {'x': 5}))
print('with x=8:', eval(code, {'x': 8}))
```

**Observed (D4, CPython 3.13.5):**

```text
names: ('x',)
constants: (2,)
bytecode type: bytes
  0           RESUME                   0

  1           LOAD_NAME                0 (x)
              LOAD_CONST               0 (2)
              BINARY_OP                0 (+)
              RETURN_VALUE
with x=5: 7
with x=8: 10
```

Interpret the listing at a high level: an interpreter bookkeeping instruction may occur first; name lookup obtains `x`; constant loading obtains `2`; an addition operation computes the result; a return operation gives it to the caller. The evaluation stack temporarily holds operand references, not CPU register values. The actual opcode set and formatting are version-specific. The same compiled object can yield different values when the namespace changes. No claim is made that the listing equals native machine code or exactly reflects the specialized instruction stream after execution.

### Demonstration D5 — Code object versus function creation versus invocation

```python
import types

source = '''events.append("module")
def f(x=events.append("default")):
    events.append("body")
    return 7
'''
events = []
code = compile(source, '<function-demo>', 'exec')
body = next(c for c in code.co_consts if isinstance(c, types.CodeType))
assert events == []
print('after compile:', events, 'nested code:', body.co_name)
ns = {'events': events}
exec(code, ns)
assert events == ['module', 'default']
assert ns['f'].__code__ is body
print('after definition:', events, 'defaults:', ns['f'].__defaults__)
assert ns['f']() == 7
print('after call:', events)
```

**Observed (D5, CPython 3.13.5):**

```text
after compile: [] nested code: f
after definition: ['module', 'default'] defaults: (None,)
after call: ['module', 'default', 'body']
```

Compilation has created the function body's code object before the function exists. Executing the module reaches the `def` statement, evaluates the default expression and creates the function. Calling it executes the body. Default values may be mutable or calculated dynamically, so they live on the function, not necessarily among its code object's constants. This side-effect example is deliberately synthetic; production defaults should avoid surprising mutation.

## 9. Stage 6 — Executing bytecode and the CPU boundary

In ordinary CPython interpretation, an execution frame provides the code and the active context, including local/global name access, an instruction position and evaluation-stack state. The evaluation machinery dispatches bytecode operations. An addition can involve Python object-type checks and numeric protocols rather than a single hardware `ADD`. A single Python instruction can execute many native instructions or call a C extension; conversely, optimization can combine some operations. A function call or exception changes execution flow. File 03 explains the internal frame representation and loop in detail.

The OS schedules native threads of the interpreter process; the processor executes compiled native machine instructions from the interpreter or its libraries. A CPython bytecode operation is not an OS system call. CPython's adaptive execution can change its internal instruction strategy as it learns workload characteristics. Optional JIT paths may generate native code on suitable builds; their availability and activation are separate questions deferred to File 07. Do not assume they exist or are enabled.

## 10. The `compile()` API and compilation modes

```text
compile(source, filename, mode, flags=0, dont_inherit=False, optimize=-1)
```

| Parameter | Contract |
|---|---|
| `source` | `str`, source `bytes`, or a compatible AST object. |
| `filename` | Diagnostic label (e.g. `<demo>`); it is not a file read request. |
| `mode` | `exec` for statements; `eval` for a single expression; `single` for an interactive statement. |
| `flags` | Compiler options or future-feature bits; `ast.PyCF_ONLY_AST` requests an AST rather than a code object. |
| `dont_inherit` | True prevents inheriting the caller's compiler/future flags; explicit flags and source future statements still apply. |
| `optimize` | -1 uses interpreter setting; 0 retains assertions/docstrings; 1 omits assertions and sets `__debug__` false; 2 additionally strips docstrings. |

An AST may be returned instead of a code object when flags request it. Invalid grammar or contextual use can raise `SyntaxError` (including subclasses such as `IndentationError`), incorrect inputs may raise `TypeError` or `ValueError`, and resource exhaustion may cause other failures. Do not catch every exception and label it a syntax error. For `single` and `eval` modes, use a terminating newline for multiline input. Interactive non-`None` expression values are displayed through the display hook during execution, not at compilation.

### Demonstration D6 — All modes, flags and optimization

```python
import ast

ns = {}
exec(compile('x = 5\ny = x + 2\n', '<exec>', 'exec'), ns)
print('exec value:', ns['y'])
assert ns['y'] == 7
print('eval value:', eval(compile('x + 2', '<eval>', 'eval'), ns))
print('single display:')
exec(compile('x + 2\n', '<single>', 'single'), ns)
parsed = compile('x + 2', '<ast>', 'eval', flags=ast.PyCF_ONLY_AST)
assert isinstance(parsed, ast.Expression)
print('AST mode:', type(parsed).__name__)

source = 'def f():\n    "documentation"\n    assert False, "demo"\n    return __debug__\n'
for level in (0, 1, 2):
    env = {}
    exec(compile(source, '<opt>', 'exec', dont_inherit=True, optimize=level), env)
    try:
        result = env['f']()
    except AssertionError:
        result = 'AssertionError'
    print(level, repr(env['f'].__doc__), result)
    assert result == ('AssertionError' if level == 0 else False)
    assert env['f'].__doc__ == (None if level == 2 else 'documentation')
```

**Observed (D6, CPython 3.13.5):**

```text
exec value: 7
eval value: 7
single display:
7
AST mode: Expression
0 'documentation' AssertionError
1 'documentation' False
2 None False
```

Optimization level changes observable behavior for assertions, docstrings and `__debug__`. Never use `assert` as production validation for untrusted inputs. Use explicit conditionals with appropriate exceptions instead. The assertions in this lesson are lab checks executed in the ordinary non-optimized driver process. They are not security controls.

## 11. Failure stages: predict before executing

| Example | Stage | Reason |
|---|---|---|
| Source bytes inconsistent with encoding | Decoding/lexical processing | Characters cannot be interpreted correctly. |
| `x =` | Parsing | Required expression missing. |
| `return 1` at module scope | Contextual compilation | Tree shape may be valid, location is illegal. |
| `missing + 2` | Execution | Name lookup fails; compilation alone succeeds. |
| `1 / 0` | Execution | Division by zero is detected when evaluated. |
| `2 * 3` for a requirement of `2 + 3` | Logic/contract | Valid code produces wrong result. |

A `SyntaxError` can be raised during a later `compile()` call or import invoked from a running program. The error stage is relative to the specific code block, not necessarily the process's lifetime.

### Demonstration D7 — Distinguish parse, compile and run

```python
import ast

cases = (
    ('decode', b'x = "\xff"\n', 'exec', 'parse', SyntaxError),
    ('grammar', 'x =', 'exec', 'parse', SyntaxError),
    ('context', 'return 1', 'exec', 'compile', SyntaxError),
    ('unresolved', 'missing + 2', 'eval', 'run', NameError),
    ('division', '1 / 0', 'eval', 'run', ZeroDivisionError),
)
for label, source, mode, expected_stage, expected_error in cases:
    stage = 'parse'
    try:
        tree = ast.parse(source, mode=mode)
        stage = 'compile'
        code = compile(tree, '<failure>', mode)
        stage = 'run'
        if mode == 'eval':
            eval(code, {})  # fixed, synthetic examples only
        else:
            exec(code, {})
    except expected_error as error:
        print(label, stage, type(error).__name__)
        assert stage == expected_stage
    else:
        raise AssertionError(f'{label}: expected failure')
```

**Observed (D7, CPython 3.13.5):**

```text
decode parse SyntaxError
grammar parse SyntaxError
context compile SyntaxError
unresolved run NameError
division run ZeroDivisionError
```

Use exception type, filename, line/column and actual operation to locate the problem; do not rely on complete diagnostic wording across releases. In a service, if a syntax error appears while importing a module, inspect that module using the actual deployment interpreter. If compilation succeeds and the error occurs at import time, identify the top-level operation and its dependencies. Clearing caches cannot fix a missing name or incorrect formula. Logic failures need contract tests, not compiler flags.

## 12. Bytecode caching: `.pyc` and `__pycache__`

For ordinary source-backed imports, CPython can save compiled module code on disk and reuse it on a later import if the cache is suitable. `__pycache__/example.cpython-313.pyc` is a typical cache path on CPython 3.13. Optimization variants use tags such as `.opt-1.pyc`. The cache avoids repeated compilation work; it does not store a module's live variables, output or initialized objects. Running a source file directly as the main script normally does not write a `.pyc` for that main source, although its imports may create caches.

```text
request source-backed module (fresh process)
        |
        +-- suitable .pyc? -- yes --> load cached code object
        |                                  |
        no                                 |
        v                                  |
read/compile source --> try to save cache  |
        |                                  |
        +----------------------------------+
                        |
                execute module code
```

A CPython 3.13 cache has a header (16 bytes for the PEP 552 format), followed by a marshaled code-object payload. The header includes a magic value identifying compatible bytecode format, flags, and either source modification time plus size or source hash. Do not deserialize arbitrary cache files. Use supported APIs for writing/locating caches; do not implement a custom importer here.

| Invalidation mode | What the normal source loader checks |
|---|---|
| Timestamp | Source modification time and size. Same-size edits with unchanged recorded timestamp can be missed. |
| Checked hash | Source content hash is checked against the cache. |
| Unchecked hash | External deployment/build tooling is expected to keep the cache in sync; normal loader may trust it. |

Hash-check policy can be overridden by interpreter options such as `--check-hash-based-pycs`. A cache hash is for invalidation, not authentication or proof of trust. `py_compile` chooses checked hash by default when `SOURCE_DATE_EPOCH` is set, otherwise timestamp; specify mode for reproducible experiments. `-B` or `PYTHONDONTWRITEBYTECODE` prevents automatic import-cache writes but does not generally prevent reading existing caches. Explicit `py_compile` is a separate operation.

Three distinct concepts must not be confused:

- `.pyc` on disk: cached compiled code.
- `sys.modules` in a process: mapping of loaded module names to module objects. Normal repeated imports use that module object.
- `importlib.invalidate_caches()`: asks supported finders to invalidate discovery caches; does not recompile every module, clear `sys.modules` or repair application bugs.

### Demonstration D8 — Controlled cache creation, reuse and invalidation

This demonstration creates only an owned temporary directory with a synthetic module. `sys.executable` selects the same interpreter for child processes; use `-I` to reduce interference from user environment and explicitly insert the temporary directory. `-S` avoids site startup. Use the ordinary optimization level and default cache prefix (run the parent with `-I -S`, without `-X pycache_prefix`). Child processes have a five-second timeout; directory cleanup is automatic even on failure. Do not run against a production package.

```python
import importlib.util
from pathlib import Path
import py_compile
import subprocess
import sys
import tempfile

with tempfile.TemporaryDirectory(prefix='pipeline-') as directory:
    folder = Path(directory)
    source = folder / 'cache_demo_2701.py'
    source.write_text('print("module executed")\nvalue = 1\n', encoding='utf-8')
    cache = Path(importlib.util.cache_from_source(str(source)))
    result = py_compile.compile(str(source), doraise=True, optimize=0,
        invalidation_mode=py_compile.PycInvalidationMode.CHECKED_HASH)
    assert Path(result) == cache and cache.is_file()
    header = cache.read_bytes()[:16]
    assert header[:4] == importlib.util.MAGIC_NUMBER
    assert int.from_bytes(header[4:8], 'little') == 3
    print('cache:', cache.parent.name, cache.name)
    print('checked hash header:', True)
    command = ('import sys; sys.path.insert(0, sys.argv[1]); '
               'import cache_demo_2701 as m; print(m.value); '
               'import cache_demo_2701; print("second import done")')

    def run_import():
        completed = subprocess.run(
            [sys.executable, '-I', '-S', '-B', '--check-hash-based-pycs',
             'always', '-c', command, str(folder)],
            capture_output=True, text=True, check=True, timeout=5)
        return completed.stdout.strip().splitlines()

    old = cache.read_bytes()
    first = run_import()
    assert first == ['module executed', '1', 'second import done']
    print('first:', first)
    source.write_text('print("module executed")\nvalue = 2\n', encoding='utf-8')
    second = run_import()
    assert second == ['module executed', '2', 'second import done']
    assert cache.read_bytes() == old  # -B stopped replacement
    print('after edit:', second)
    print('cache unchanged on disk:', True)
```

**Observed (D8, CPython 3.13.5):**

```text
cache: __pycache__ cache_demo_2701.cpython-313.pyc
checked hash header: True
first: ['module executed', '1', 'second import done']
after edit: ['module executed', '2', 'second import done']
cache unchanged on disk: True
```

`py_compile.compile()` creates a file and returns its path; `doraise=True` reports compilation failure as `PyCompileError`. `cache_from_source()` computes a cache path, not proof it exists. `MAGIC_NUMBER` is the active interpreter's magic bytes. The checked-hash mode in this specimen has flags value 3; that is a CPython-format observation, not a cross-implementation contract. The first import produces the side effect once despite a valid cache being present; the second normal import in that child does not execute the module again. A changed source gives the new value in a fresh child even though the old cache was not overwritten (`-B`). These observations are consistent with documented cache reuse/invalidation; they do not independently instrument the loader to prove which internal branch executed. A loader trace belongs in File 04.

For production, treat source and cache artifacts as build outputs under a trusted deployment pipeline. Prefer reproducible, version-matched builds and a source-controlled source of truth. Do not share caches blindly between Python releases or use them as a source protection mechanism. Compilation is not encryption or obfuscation.

## 13. Engineering costs, portability and real-world decisions

Separate startup costs (reading, decoding, parsing, compilation, loading) from steady-state execution costs (calls, object operations, allocation and I/O). Caching helps avoid some startup work; it does not make a previously compiled loop run faster. A long-running service usually spends its time in execution, whereas a short-lived CLI or cold-start worker may be sensitive to import and compilation costs. Measure rather than assume.

For a source of N bytes with T tokens, A AST nodes and B bytes of emitted bytecode, holding all those representations at once consumes storage related to N, T, A and B, plus implementation overhead. This is a representation-size model, not a proof of O(N) compiler time: grammar complexity, nested constructs, symbol analysis, optimization and literal sizes affect actual costs. `len(code.co_code)` gives one byte count, not the total memory of the code object, constants, frames or interpreter. Reusing a code object for trusted fixed input can avoid repeated compilation, but unbounded caching consumes memory and complicates invalidation. Do not build a dynamic source cache for arbitrary user requests.

### Guided performance investigation — bounded micro-measurement

Predict which step is saved when reusing a compiled fixed expression. Then run D9 in a fresh process, repeat three times and preserve all samples. Inputs are deliberately small, repeat count bounded, and outputs have no universal performance expectation.

```python
import timeit

source = 'x + 2'
ns = {'x': 5}
code = compile(source, '<timing>', 'eval')
assert eval(code, ns) == 7
for label, action in (
    ('compile only', lambda: compile(source, '<timing>', 'eval')),
    ('compile + evaluate', lambda: eval(compile(source, '<timing>', 'eval'), ns)),
    ('evaluate existing code', lambda: eval(code, ns)),
):
    samples = timeit.repeat(action, number=1000, repeat=3)
    print(label, [round(t * 1_000_000 / 1000, 3) for t in samples], 'us/operation')
```

**Observed (D9, CPython 3.13.5):**

```text
compile only [4.97, 4.74, 4.634] us/operation
compile + evaluate [4.825, 4.631, 4.737] us/operation
evaluate existing code [0.103, 0.1, 0.1] us/operation
```

The conversion divides elapsed seconds by 1,000 operations and multiplies by 1,000,000 microseconds/second. The samples include callable/timer overhead and are from a tiny synthetic workload; compilation and evaluation are different operations. Do not extrapolate these timings to model inference, production startup or different hardware. Repeat with the same interpreter, optimization level and workload, report variability, and revisit Module 21 for rigorous benchmarking. Stop if resource use is unexpectedly high. No required speedup threshold applies. The displayed sample is one process with three repetitions; the requested three fresh-process repeats remain your learning activity.

### 13.1 Compatibility decision matrix

| Claim | Appropriate verification |
|---|---|
| Source encoding and name-binding rules | Language reference and controlled examples. |
| CPython compiler pass ordering | Exact release-tagged source. |
| Bytecode opcode layout and cache format | Release-specific docs and actual local inspection. |
| Program works on a different Python version | Execute syntax and contract tests under that actual interpreter. |
| `.pyc` created on one runtime works on another | Do not presume; regenerate in the target environment. |
| Optional JIT or alternative implementation behaves identically | Capability check and separate evidence, not inferred from version. |

CPython 3.11 introduced adaptive bytecode specialization; 3.13 added `ast.parse(..., optimize=...)` and changed disassembly presentation. Other releases may change the compiler and bytecode. Use the same source-level behavior tests across approved versions, not byte-for-byte bytecode comparisons. Python language semantics do not require other implementations to follow this pipeline. This lesson's recorded observations cover only the stated CPython environment. For 3.14, 3.15, alternative implementations or free-threaded builds, record an untested cell until actually verified.

### 13.2 Industry scenarios

| Engineering area | Application | Appropriate boundary |
|---|---|---|
| Software/backend | Separate deployment syntax failures from startup dependency errors. | Test source and run smoke tests with target interpreter; don't patch opcodes. |
| Data engineering | Detect unsupported pipeline syntax before scheduling workers. | Check actual worker image; parsing cannot validate data contracts. |
| DevOps/MLOps | Compile vetted application sources in CI and package caches if justified. | `python -m compileall -q src` in a disposable trusted checkout; follow with tests. |
| ML and inference | Distinguish Python wrapper overhead from native numerical kernels and GPU work. | Measure end-to-end and relevant native boundaries; Python opcode count is not GPU utilization. |
| Generative AI/agents | Inspect locally authored extension code for a known call pattern without importing it. | Prefer validated structured tool inputs and explicit registry; static detection is not a security sandbox. |
| AI infrastructure/distributed systems | Compare cold-start behavior across worker environments. | Record actual runtime, dependencies, deployment artifacts and workload; no cross-version cache assumptions. |

## 14. Guided lab — Build a representation report

**Objective:** Produce evidence at each boundary for a locally authored snippet, then explain which stages have not executed it. **Level:** Intermediate; prerequisites Sections 4–12. **Environment:** Same private scratch environment and limits as Section 3. No additional dependencies.

**Input:** Fixed expression `items + 2` and two synthetic namespace values, 3 and 8. **Output:** token kinds, AST node names, code-object names/constants, actual result per namespace. **Contract:** no evaluation until explicitly requested; do not assert exact opcode names. Use a single source string so every representation corresponds to the same specimen.

1. Combine the token reader from D1 with the AST and code-object pattern in D4. Use a byte reader over the UTF-8 encoded expression.
2. Predict names and constants. Display the AST, compile it in `eval` mode and inspect its code object. Record the actual output of `dis.dis()`.
3. Evaluate only this fixed expression with each synthetic value. Check results 5 and 10; verify a missing name raises `NameError` and a string operand raises `TypeError`. The same code object should be reused.
4. Replace `+` with `*` and repeat the prediction, update expected results to 6 and 16, and explain the different operation. Do not change tests until you have stated the new intended contract.
5. Save the commands, actual outputs and failure evidence; delete the scratch script when done.

**Acceptance:** Show all four representations, successful normal cases and both negative cases, with accurate explanations of compile-time versus runtime behavior. Stop on unexpected errors; inspect the actual interpreter and namespace before changing code. No profiling requirement for this lab.

## 15. Independent coding exercise — Static API-call checker (no AI)

**Difficulty:** Intermediate to advanced. **Purpose:** Apply the source-to-AST boundary without executing inspected code; prepares evidence for the Module 27 runtime profiling lab. **Prerequisites:** Sections 4–11, Module 26.08, negative testing from Module 09.

### Problem and requirements

A team wants to flag syntactic occurrences of a deprecated API in a trusted local codebase before migrating its Python runtime. Implement `find_legacy_calls(source: str) -> list[int]`, where the result is the sorted line numbers of calls whose callable is syntactically `legacy_api(...)` or `client.legacy_api(...)`. The exercise detects spelling and structure, not actual binding or reachability. Preserve duplicate occurrences on the same line. Reject non-string inputs with `TypeError`; reject strings exceeding 4,096 Unicode code points with `ValueError`; propagate `SyntaxError` from invalid source. Use `ast.parse(..., mode='exec')` and ordinary AST traversal. Do not import, compile to executable code, execute, transform or dynamically resolve any inspected function. The size limit alone does not ensure safe parsing of arbitrary hostile inputs; use only locally authored fixed examples, with the lab timeout and no deep nesting.

| Input (Python source) | Expected result |
|---|---|
| `legacy_api(1)` | `[1]` |
| `client.legacy_api(1)` | `[1]` |
| `other.legacy_api(1)` | `[]` |
| `legacy_api = 3` | `[]` |
| `# legacy_api(1)` | `[]` |
| `"legacy_api(1)"` | `[]` |
| `legacy_api(1); legacy_api(2)` | `[1, 1]` |
| `if False:\n    legacy_api(1)` (actual newline) | `[2]` — syntactic detection, not reachability |
| empty string | `[]` |
| `legacy_api(` | `SyntaxError` |
| `None` (not a string) | `TypeError` |
| `" " * 4097` (actual constructed string) | `ValueError` |
| `" " * 4096` (actual constructed string) | `[]` |

### Implementation guidance and hints

1. Design input validation before parsing; document the result contract and sorted order.
2. Hint 1: Inspect `ast.Call` nodes, not raw string occurrences.
3. Hint 2: `node.func` can be an `ast.Name` or `ast.Attribute`. An attribute's `value` may itself be a `Name`; compare the identifier and attribute separately.
4. Hint 3: collect `lineno` values; traversal order is not your sorted-output contract.
5. Write tests from the table before implementation, then add nested calls, aliasing (not detected), shadowing (syntactic match despite changed binding), and a two-line out-of-order traversal case. Use standard `unittest`; run `python -m unittest -v` from the private scratch directory with files named `checker.py` and `test_checker.py`.

Do not use an AI-generated solution until your independent attempt is saved. No complete solution is provided here. Test the boundary and invalid cases, including an independent holdout fixture created without consulting your implementation. Verify the tests catch a deliberate mutant that matches every attribute named `legacy_api`; restore correct logic and rerun. Do not weaken tests to make the code pass.

**Trade-offs:** A text search may match comments and strings; AST structure removes those false positives but does not resolve aliases, types, shadowing, dynamic calls or actual execution. For real static analysis, use maintained linting tools with appropriate semantic analysis. This checker is not a gate that establishes code security. Complexity: traversal visits AST nodes, plus sorting K detected occurrences (typically O(K log K) comparisons in the worst case); parsing itself has separate costs. Limit output to line numbers and do not dump source or private paths.

**Acceptance:** All specified tests pass with correct exception types; duplicate lines preserved; no execution of inspected code; tests detect the mutant; evidence includes environment, test commands, results, limitations and independent explanation. Keep scratch implementation and test evidence only in your authorized learning workspace; do not add curriculum files or folders. Stop at ten seconds or unexpected resource consumption; clean up temporary copies after recording sanitized evidence.

### 15.1 Independent extension — Compile failure triage

Write a small function that classifies these locally authored specimens as parse failure, contextual compilation failure or compiled successfully, without evaluating them: `x =`, `return 1`, `x + 2`, `raise ValueError('demo')`, and `break`. Use explicit stages and exception checks. Specify the mode for each. Add one malformed encoding specimen if you accept bytes; otherwise explicitly reject bytes. Test that valid source containing an exception-raising statement compiles successfully. Do not claim that success predicts runtime behavior. Deliver a test table, actual output and a short explanation of why the static checker and compilation checker answer different questions. No full solution until attempted.

## 16. Debugging playbook and common misconceptions

| Symptom or mistaken assumption | Investigation and correction |
|---|---|
| "Python reads and runs each source line independently" | Compile a complete source block with a later syntax error; earlier statements in that block do not run. The REPL works with separate submitted blocks. |
| "An AST means valid executable Python" | Test `return 1` with parse and compile separately. |
| "Compile checks my variable values and types" | Compile `missing + 2`, then distinguish the runtime lookup. |
| "The code object is the function" | Inspect nested code before module execution and compare default evaluation timing. |
| "The bytecode is the processor's instruction set" | Locate CPython dispatch and describe native execution separately. |
| "A shorter listing is faster" | Benchmark realistic workload; account for native calls and allocation. |
| "Deleting __pycache__ fixes every import" | Identify discovery cache, loaded module cache, source cache and actual error separately. |
| "The `.pyc` contains the final result or protects the source" | It holds compiled code and metadata, not application results or a confidentiality guarantee. |
| "Restricting built-ins makes eval safe" | Avoid executing untrusted code; use structured data and explicit operations. |
| "A syntax check on my laptop proves deployment support" | Test actual target interpreter and dependencies. |
| Unexpected imports of standard modules | Check the scratch filename and interpreter environment; avoid module shadowing. |
| No cache appears | Check script vs import, `-B`, cache prefix, permissions and existing valid cache. Never elevate privileges just to write a cache. |

Systematic workflow: reproduce in a clean interpreter → identify stage → reduce to a minimal trusted snippet → inspect the representation appropriate to that stage → consult matching documentation/source → write a meaningful regression test → correct the defect → rerun and document the scope of evidence.

## 17. Knowledge assessment and independent defence

Answer without AI or notes before looking back at the lesson. Then rerun a relevant experiment to confirm.

1. Draw the pipeline and explain each transition. Where does a valid cache enter?
2. Distinguish source bytes, tokens, AST, symbol table and code object using `x + 2`.
3. Why can an AST exist for `return 1` at module scope? Which operation rejects it?
4. Why is `missing + 2` compilable? What changes when you execute it?
5. Explain where a function's global namespace, default values and closure cells live.
6. Explain the difference between `exec`, `eval` and `single` compilation modes, and between compilation and execution APIs.
7. Explain why `optimize=0` does not mean no optimization and why assertions are not security controls.
8. Why might timestamp invalidation miss an edit? What does checked-hash invalidation address, and what does it not prove?
9. Explain why `-B` and `importlib.invalidate_caches()` cannot be used as a general bug fix.
10. What does the CPU execute? How does optional JIT differ conceptually?
11. How do you verify that a code snippet works on a different Python version? What is not established by a best-effort grammar check?
12. What does your static checker miss? Explain two false-positive/false-negative scenarios and why you intentionally did not execute source.

For independent defence, reconstruct D4 from memory with a different fixed expression. Predict metadata and result, intentionally introduce a syntax error, explain the actual diagnostic, repair it without AI, then write a negative test. Explain a compiler source passage in your own words and identify whether it is a language guarantee, CPython-specific detail or an observation.

## 18. Completion evidence and mastery gate

Use the stage-level progress tracker, completion-evidence and test-plan templates when available. Suggested record below is a working evidence format, not a replacement for the approved shared standards.

| Field | Record your own result |
|---|---|
| Runtime identity | Implementation, exact version, OS/architecture, build and optimization flags |
| Source evidence | Release tag, file/function, short paraphrase of finding |
| Demonstration evidence | Commands, predictions, actual outputs, failures and corrections |
| Independent checker | Source/test revision, test results, holdout and mutant outcome |
| Compatibility | Tested, untested, blocked rows; no inferred pass |
| Performance | Raw samples, units, workload, limitations, or reason blocked |
| Security | Fixed inputs, no arbitrary execution, local temporary cleanup |
| AI usage | Any assistance after independent attempt, changes independently reviewed and defended |
| Open issues | Missing evidence and remediation plan |

Completion checklist:

- [ ] I can explain every pipeline stage and classify language vs implementation behavior.
- [ ] I can inspect tokens, AST, symbol table, code objects and actual disassembly.
- [ ] I have reproduced normal and negative examples and explained the timing of failures.
- [ ] I understand all compile modes and the relevant compiler options.
- [ ] I can explain cache validity, execution and portability without confusing module and finder caches.
- [ ] I completed the static checker, independent triage exercise and mutation/holdout checks without copying a solution.
- [ ] I can defend my code and fix a defect independently; I have not weakened tests or fabricated results.
- [ ] I have recorded actual environment, source evidence, outputs, limitations and cleanup.

Do not advance on unresolved mandatory understanding or correctness failures. If another runtime or source reference is unavailable, record the blocker; do not pretend the check passed. This lesson-level gate does not certify completion of Module 27. Transfer the annotated source-to-code trace, failure-stage examples and cache observations to `../Projects/01-bytecode-and-runtime-profiling-lab.md` when that project is undertaken. The stage-level plugin task engine and production Python application benefit from the same evidence discipline, not from arbitrary dynamic code execution.

**Next scheduled lesson:** `02-reading-bytecode-with-dis.md` (27.02). Continue only after you can explain the current lesson independently.
