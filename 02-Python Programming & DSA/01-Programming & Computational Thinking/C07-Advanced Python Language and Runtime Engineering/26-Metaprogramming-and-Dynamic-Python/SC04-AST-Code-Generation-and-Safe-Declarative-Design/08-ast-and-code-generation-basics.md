# 08 — AST and Code Generation Basics

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC04-AST-Code-Generation-and-Safe-Declarative-Design/`  
**Lesson:** 26.08 — Specialist  
**Schedule:** Category 19/44; module 08/16  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 4–6 hours plus independent practice and remediation.

## 1. Purpose and learning outcomes

Suppose a data platform team is replacing an obsolete function named `old_normalize` with `normalize`. Hundreds of Python files may contain the old name. Searching text can help locate it, but a text match cannot tell whether the name appears in a comment, a string, a function declaration, or an actual call. Importing every file to inspect it would run module-level code, which is both unnecessary and unsafe. A better starting point for this problem is to inspect the syntactic structure of the source without executing it.

An **abstract syntax tree (AST)** is a structured representation of a program's syntax. It represents concepts such as assignments, calls, expressions and branches as Python objects connected by relationships. The `ast` standard-library module lets us examine that representation, build new trees and make controlled transformations. AST engineering is valuable when the requirement is to analyze or change *program structure*, not merely text.

By the end of this lesson you should be able to:

- Distinguish source text, tokens, concrete syntax and abstract syntax; draw a small AST and identify its nodes, fields, children and root.
- Parse small, trusted examples using `ast.parse()` in the appropriate mode and interpret `ast.dump()`.
- Inspect statements, expressions, variable contexts, functions and calls without importing or executing the inspected source.
- Choose between `ast.walk()`, direct child iteration, `ast.NodeVisitor` and `ast.NodeTransformer`.
- Construct valid AST nodes, transform a controlled integer constant, preserve location metadata, and verify both tree structure and regenerated source.
- Explain the separate steps of parsing, constructing, transforming, generating source, compiling and executing; compile fixed trusted trees without executing them.
- Build a bounded, report-only migration checker for obsolete call spellings, test its behavior and explain its analytical limitations.
- Investigate errors, compatibility and resource costs; distinguish successful compilation from semantic equivalence, application correctness and security.
- Defend an architectural decision to use an AST, token-aware editing, a conventional function or explicit configuration.

**Scope boundary:** Modules 02–04 own expressions, statements and functions; 07 owns text encoding; 09 and 20 own testing; 13 and 26.01 own the object model and introspection; 17 owns secure coding; 23 owns code review. This lesson introduces AST-based analysis and trusted transformations. Lesson 26.09 owns `eval()`/`exec()` risk analysis; 26.10–11 own safe declarative design and explicit registries; Module 27 owns compiler internals, bytecode and interpreter execution. We will not implement a general compiler, parser generator, optimization framework, Python sandbox or source-code execution service.

## 2. Prerequisites and entry diagnostic

Before proceeding, work through this diagnostic without AI assistance. If a task fails, revise the owner lesson rather than memorizing the AST API.

| Prior module | Skill | Diagnostic |
|---|---|---|
| 02–03 | Expressions, precedence, statements | Draw how `2 + 3 * 4` groups; distinguish `x = 2` from `x + 2`. |
| 04 | Functions and scope | Explain why `f` and `f(1)` mean different things; distinguish local and global name resolution. |
| 05 | Trees, recursion and complexity foundations | Sketch a nested structure; count its objects with a traversal. Formal tree algorithms remain Stage 2 material. |
| 06–07, 15 | Exceptions, files and encoding | Distinguish Unicode text from UTF-8 bytes; catch a specific `SyntaxError`. |
| 10, 13 | Classes and methods | Explain method overriding, inheritance and `super()`. |
| 09, 17, 20 | Tests, resource safety | Design normal, invalid and boundary cases; explain why parsing is not input authorization. |
| 23, 24 | Review and version compatibility | Explain why a syntax probe is not evidence of complete runtime compatibility. |
| 26.01 | Introspection | Distinguish inspecting a live object from inspecting source that has never been imported. |

The earlier lessons on dynamic class construction are useful context but not an excuse to dynamically generate a class for an ordinary migration checker. Here the tree itself is the data model.

## 3. Environment and learning workflow

Use a disposable local working directory, no network, no production repositories, no secrets, and only short developer-authored synthetic examples. The reference runtime is CPython 3.13, with ordinary GIL-enabled build; the examples require no native extensions, GPU or third-party dependencies. Use a maintained patch for your own environment. Linux, macOS and Windows learners can use the same source files; command names and shell syntax may differ. Do not install anything for this lesson.

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

Save each numbered Python demonstration in a separate file, for example `demo01.py`, and run `python -W error demo01.py` in a fresh process. The guided lab uses `migration_checker.py` and `test_migration_checker.py` in the same directory; run the specific commands in Section 11. Do not name files `ast.py`, `tokenize.py`, `inspect.py` or `unittest.py`: shadowing the standard library can produce misleading results. Use no `-O` flag because demonstration assertions are learning checks and may be disabled by optimization. Assertions are not production input validation.

Study sequence: predict the tree and outcomes on paper → type the example → compare actual output → change one input → add a negative test → implement the independent task without AI → review your evidence. All outputs described as expected or illustrative are predictions to verify on your own runtime; the separate technical review contains author-side actual results. Do not claim that a successful run on one interpreter proves cross-version support.

Stop a demonstration if it exceeds 10 seconds or displays unexpected resource usage. For the bounded benchmark use only its fixed workload. Do not deliberately create enormous expressions, deeply nested structures, cyclic ASTs or malicious source to test the parser. Parent-process supervision, OS-enforced limits, and process isolation for genuinely untrusted input are production design concerns, not implemented by this tutorial. Remove only your own scratch files after retaining sanitized evidence.

## 4. From source text to an abstract syntax tree

### 4.1 Representations and why they differ

Source code is text in an encoding. A token is a lexical unit (an identifier, operator, literal, newline or other recognized element). A parser uses grammar rules to understand how tokens relate. A concrete syntax representation may retain details of the original spelling, separators, parentheses and other syntax. An AST discards many of those presentation details and retains the structure required for further processing. Not all parsers expose a concrete syntax tree as a separate public artifact; the diagram is conceptual, not a claim about the CPython parser's internal data structures.

Consider `score = 2 + 3 * 4`. A token-based view separates the names, operators and numbers. A structure-based view distinguishes assignment from arithmetic and encodes the multiplication as the right operand of addition. The final numerical result is *not* the AST. Computing the result is a later operation.

```text
Source text:   score = 2 + 3 * 4
                    |
                    v
Tokenization: NAME = NUMBER + NUMBER * NUMBER
                    |
                    v
Parsing: grammar, precedence, structure
                    |
                    v
AST: Module -> Assign
                |-- targets[0]: Name('score', Store)
                `-- value: BinOp(Add)
                    |-- left: Constant(2)
                    `-- right: BinOp(Mult)
                        |-- left: Constant(3)
                        `-- right: Constant(4)
                    |
          optional analysis/transformation
                    |
             compile to code object
                    |
       separate execution decision (not taken here)
```

Reading the tree tells you why the multiplication is nested. Parentheses that only make grouping explicit may disappear from the abstract structure, but parentheses that change grouping change the tree. The AST also represents names, not necessarily the objects that those names will refer to later. In `a + b`, Python may ultimately dispatch to user-defined arithmetic behavior. Merely recognizing an `Add` node tells you nothing about the values or side effects of that operation.

### 4.2 D01 — compare token and AST views

```python
import ast
import io
import tokenize

source = "score = 2 + 3 * 4  # synthetic example\n"
tokens = list(tokenize.generate_tokens(io.StringIO(source).readline))
print([(tokenize.tok_name[t.type], t.string) for t in tokens])
tree = ast.parse(source, filename="<demo01>")
print(ast.dump(tree, indent=2))
assign = tree.body[0]
assert isinstance(assign, ast.Assign)
assert isinstance(assign.value.op, ast.Add)
assert isinstance(assign.value.right.op, ast.Mult)
assert any(t.type == tokenize.COMMENT for t in tokens)
assert "synthetic example" not in ast.dump(tree)
```

Trace: `StringIO` gives the token scanner a text stream. `generate_tokens()` reads strings; `tokenize.tokenize()` takes a bytes-producing reader and handles source encoding. The token list includes the comment. The parsed tree describes the assignment and nested binary operations but not the ordinary comment. The tool never assigns a real variable named `score` from the inspected source. The code being executed is the *analyzer*, not the analyzed program.

**When to use each representation:** use regular expressions for simple textual searches, tokens for lexical-aware edits and comments, ASTs for structural analysis, and a concrete-syntax-aware tool when preserving exact source trivia matters. If you only need to apply a constant numeric setting, ordinary configuration data is usually simpler than source transformation.

## 5. Parsing Python with `ast.parse()`

### 5.1 Public interface and modes

`ast.parse(source, filename='<unknown>', mode='exec', *, type_comments=False, feature_version=None, optimize=-1)` is the Python 3.13 teaching interface. Use a plain `str` for our examples. The filename is diagnostic context, not a file to open. `mode` selects the start rule; the names `exec` and `eval` in this argument describe syntax categories, not an instruction to run the program.

| Mode | Root | Typical source | Use |
|---|---|---|---|
| `exec` | `ast.Module` | `x = 1\nprint(x)` | A sequence of statements in a module. |
| `eval` | `ast.Expression` | `x + 2` | One expression. |
| `single` | `ast.Interactive` | `x = 1\n` | One interactive input unit. |
| `func_type` | `ast.FunctionType` | `(int, str) -> bool` | Legacy function-type-comment syntax; parse-only in this lesson. |

`type_comments=True` requests recognition of supported type comments and type-ignore metadata. It is not a type checker. `feature_version=(3, minor)` requests a best-effort grammar restriction, not an older interpreter. Python 3.13 adds `optimize` to `ast.parse`; use `optimize=0` for the structural examples when explicitly selecting optimization level. An optimized AST can be unsuitable for a syntactic source scanner because structure may change. The default invocation used elsewhere here produces the ordinary parse tree on the teaching runtime. Do not make blanket claims about AST shape under different flags and versions.

### 5.2 D02 — modes, parse failures and a compile-only failure

```python
import ast

for mode, source, expected in [
    ("exec", "a = 1", ast.Module),
    ("eval", "a + 2", ast.Expression),
    ("single", "a = 1\n", ast.Interactive),
    ("func_type", "(int, str) -> bool", ast.FunctionType),
]:
    tree = ast.parse(source, mode=mode)
    assert type(tree) is expected
    print(mode, type(tree).__name__)

try:
    ast.parse("a = 1", mode="eval")
except SyntaxError:
    print("assignment is not an eval-mode expression")
else:
    raise AssertionError("invalid expression accepted")

# An AST can describe a return that is not inside a function.
tree = ast.parse("return 1", mode="exec")
assert isinstance(tree.body[0], ast.Return)
try:
    compile(tree, "<demo02>", "exec")
except SyntaxError:
    print("parsed but compilation rejected return outside function")
else:
    raise AssertionError("expected compile-time rejection")
```

The first error occurs because the grammar for a single expression does not accept an assignment statement. The second occurs later: the syntactic representation can hold a `Return`, but the compiler rejects it in module scope. Scope and contextual checks are not all performed by the parse-to-AST step. The compiler's error message may vary by version. A missing name is different again: compiling `unknown + 1` may succeed without a corresponding binding; execution would need to resolve the name. We deliberately do not execute that expression.

## 6. Reading node types, fields and contexts

Each AST node is an object. A concrete node's class describes the kind of syntax; its fields store child nodes, lists or primitive metadata. `ast.AST` is the common base. `ast.expr` and `ast.stmt` are families, while `ast.BinOp`, `ast.Assign` and `ast.Call` are concrete node types. A `Name.id` is a string; `Name.ctx` describes how the occurrence is used. `ast.Load` represents reading, `ast.Store` assignment targets, and `ast.Del` deletion targets. The same variable can occur in several nodes with different contexts.

| Node | Important fields | Meaning |
|---|---|---|
| `Module` | `body`, `type_ignores` | File-level statements and type-ignore metadata |
| `Expression` | `body` | Root containing one expression |
| `Assign` | `targets`, `value` | Assignment statement |
| `Expr` | `value` | An expression used as a statement |
| `Name` | `id`, `ctx` | A syntactic identifier occurrence |
| `Constant` | `value`, `kind` | Literal representation |
| `BinOp` | `left`, `op`, `right` | Binary operation |
| `Call` | `func`, `args`, `keywords` | Call expression; target may be a name, attribute or another expression |
| `Attribute` | `value`, `attr`, `ctx` | Attribute access |
| `FunctionDef` | `name`, `args`, `body`, `decorator_list`, `returns`, `type_params`, `type_comment` | Synchronous function declaration in 3.13 |
| `If` | `test`, `body`, `orelse` | Conditional statement |
| `Return` | `value` | Return statement |

An `AsyncFunctionDef` represents an async function declaration. A function's `args` field is an `ast.arguments` object that contains parameter syntax, not runtime argument values. The `keyword` objects in a `Call` can represent named arguments or unpacking (`arg=None` for `**mapping`). `*args` in a call appears as a `Starred` expression. These forms matter if you later build call-site analysis; this lesson does not attempt full argument-binding analysis or type inference.

### 6.1 D03 — compare declaration, call and assignment

```python
import ast

source = """def adjust(value: int, *, offset: int = 2) -> int:
    return value + offset
result = adjust(10, offset=3)
del result
"""
tree = ast.parse(source)
fn, assignment, deletion = tree.body
assert isinstance(fn, ast.FunctionDef)
assert fn.name == "adjust"
assert fn.args.args[0].arg == "value"
assert fn.args.kwonlyargs[0].arg == "offset"
assert isinstance(fn.returns, ast.Name)
call = assignment.value
assert isinstance(call, ast.Call)
assert call.func.id == "adjust"
assert call.keywords[0].arg == "offset"
assert isinstance(call.func.ctx, ast.Load)
assert isinstance(assignment.targets[0].ctx, ast.Store)
assert isinstance(deletion.targets[0].ctx, ast.Del)
print(ast.dump(tree, indent=2))
print("Call fields:", call._fields)
print("Call field names:", [name for name, _ in ast.iter_fields(call)])
```

No `adjust` function has been created by parsing the source. No `result` variable is assigned. `FunctionDef.name` is a string; a `Call.func` is a node. This distinction lets a scanner report calls without reporting declarations. A function's return annotation here is represented by an AST `Name`, not a resolved `int` type object.

### 6.2 D04 — inspect structure without depending on formatting

```python
import ast

left = ast.parse("x+(2*3)", mode="eval")
right = ast.parse("x + 2 * 3", mode="eval")
changed = ast.parse("(x + 2) * 3", mode="eval")
shape = lambda tree: ast.dump(tree, include_attributes=False)
assert shape(left) == shape(right)
assert shape(left) != shape(changed)
print(shape(left))
print("Field types:", ast.Name._field_types)
```

`ast.dump()` returns a debugging representation, not a stable interchange format. `indent` makes nested fields easier to read; `include_attributes=True` adds source metadata. In 3.13 `show_empty` can be used to show omitted empty fields in dumps. `_fields` tells you the field names; `_field_types`, introduced in 3.13, exposes field-type metadata for concrete nodes. These are useful for inspection, not proof that all fields or contextual constraints are valid. Do not use dump string formatting as a cross-version snapshot contract. In same-version small tests, comparing structural dumps without locations is a useful technique; it does not establish runtime equivalence.

## 7. Traversal: from manual navigation to visitors

### 7.1 Choosing a traversal

Direct field access is appropriate when you know the exact shape. `ast.iter_fields()` yields field-name/value pairs. `ast.iter_child_nodes()` yields immediate AST children, expanding lists of nodes. `ast.walk()` yields the starting node and descendants without guaranteeing a traversal order. Use it for simple counts and searches where order does not matter. A visitor organizes processing by concrete node type and makes custom recursion policy explicit.

A traversal may encounter the same object identity more than once (some operator and context objects are shared in parsed trees). For this lesson a node budget counts occurrences reached through child relationships, not unique identities. Do not mutate shared operator/context instances. Treat trees as finite, acyclic data supplied by a trusted parser or constructed by your own code; arbitrary AST objects can violate that assumption.

### 7.2 D05 — walk and count call sites

```python
import ast
from collections import Counter

source = """def pipeline(record):
    return clean(normalize(record))
summary = len([1, 2])
"""
tree = ast.parse(source)
counts = Counter(type(node).__name__ for node in ast.walk(tree))
assert counts["Call"] == 3
calls = sorted(node.func.id for node in ast.walk(tree)
               if isinstance(node, ast.Call) and isinstance(node.func, ast.Name))
assert calls == ["clean", "len", "normalize"]
print(calls)
```

This counts three *syntactic call sites*, not three executed calls. The function might never run, or might run a million times. Nested calls count separately. A static source analyzer and a runtime profiler answer different questions. The count is useful when deciding which areas need review, not estimating real workload by itself.

### 7.3 D06 — `NodeVisitor` and the recursion trap

```python
import ast

class CallNames(ast.NodeVisitor):
    def __init__(self):
        self.names = []

    def visit_Call(self, node):
        if isinstance(node.func, ast.Name):
            self.names.append(node.func.id)
        self.generic_visit(node)

class ShallowCalls(CallNames):
    def visit_Call(self, node):
        if isinstance(node.func, ast.Name):
            self.names.append(node.func.id)
        # Deliberately omit generic_visit: nested calls are skipped.

tree = ast.parse("outer(inner(1))")
full = CallNames()
full.visit(tree)
shallow = ShallowCalls()
shallow.visit(tree)
assert full.names == ["outer", "inner"]
assert shallow.names == ["outer"]
print("full:", full.names, "shallow:", shallow.names)
```

`visit(node)` dispatches to a method named `visit_` plus the concrete node-class name, falling back to `generic_visit()` if no custom method exists. A custom `visit_Call()` must explicitly recurse if it wants the children visited. Here we record the outer call first, then visit its arguments. This order is our visitor's structural policy, not the runtime evaluation order. Use a new visitor per scan, or explicitly reset its state; otherwise results from unrelated files may leak into the current report. `NodeVisitor` is normally for reading or collecting information; use `NodeTransformer` for systematic replacement.

### 7.4 D07 — bounded iterative traversal

```python
import ast
from collections import deque

source = "x + 2"
tree = ast.parse(source, mode="eval")
queue = deque([(tree, 1)])
count = max_depth = 0
while queue:
    node, depth = queue.popleft()
    count += 1
    max_depth = max(max_depth, depth)
    if count > 64 or depth > 16:
        raise ValueError("synthetic tree exceeds budget")
    queue.extend((child, depth + 1) for child in ast.iter_child_nodes(node))
assert count == 6
assert max_depth == 4
print(count, max_depth)
```

Draw the six occurrences: `Expression`, `BinOp`, `Name`, `Load`, `Add`, `Constant`. Breadth-first traversal keeps pending work in a queue; a depth-first stack is another option. Bounds here are educational. This check occurs *after parsing*, so it cannot limit parser resource consumption. The guided lab also checks source size before parsing and uses a bounded pending stack after parsing. Neither is a complete adversarial resource-control mechanism.

## 8. Source locations and diagnostics

### 8.1 Metadata and coordinate systems

Many statement and expression nodes carry `lineno`, `col_offset`, `end_lineno` and `end_col_offset`. Lines start at 1. In CPython's AST API, columns are zero-based UTF-8 byte offsets within the line, not necessarily Python string indices or visible terminal columns. The end offset is exclusive. End metadata may be absent, particularly on manually constructed nodes. Helper nodes such as operators are not required to have source coordinates. Do not assume every node has a `.lineno` property.

For diagnostics, retain filename separately and use `ast.get_source_segment(source, node)` when you have matching original source and valid locations. It may return `None` if location data are missing. A transformed tree can retain old source spans: those are origin metadata, not automatically updated positions in the regenerated output. If you need fresh positions, parse the regenerated source again. Tabs and Unicode make visual caret placement a distinct presentation problem.

### 8.2 D08 — non-ASCII source and byte columns

```python
import ast

source = "é = old_normalize(1)\n"
call = next(n for n in ast.walk(ast.parse(source)) if isinstance(n, ast.Call))
assert call.lineno == 1
assert call.col_offset == len("é = ".encode("utf-8")) == 5
assert source.index("old_normalize") == 4
assert ast.get_source_segment(source, call) == "old_normalize(1)"
assert call.end_col_offset == len(source.rstrip("\n").encode("utf-8"))
print(call.lineno, call.col_offset, call.end_col_offset)
```

The name begins at character index 4 but byte offset 5. Slicing the source string at 5 would skip a character. Report the units explicitly, and avoid printing entire source snippets in routine reports, especially where they could contain confidential values.

### 8.3 D09 — `copy_location()`, `fix_missing_locations()` and `increment_lineno()`

```python
import ast

original = ast.parse("value + 2", mode="eval")
old = original.body.right
replacement = ast.copy_location(ast.Constant(value=3), old)
assert replacement.lineno == old.lineno
assert replacement.col_offset == old.col_offset
original.body.right = replacement
fixed = ast.fix_missing_locations(original)
assert ast.unparse(fixed) == "value + 3"
compile(fixed, "<demo09>", "eval")
shifted = ast.increment_lineno(ast.parse("x = 1"), 5)
assert shifted.body[0].lineno == 6
print("location copied; compiled only; line shift:", shifted.body[0].lineno)
```

`copy_location(new, old)` transfers available location metadata and returns the new node. `fix_missing_locations(tree)` fills missing positions recursively from surrounding nodes, returning the tree; it does not reconstruct precise original text positions or correct all invalid existing positions. `increment_lineno` offsets available line numbers, useful in selected generated-source workflows. These functions do not validate names, types, semantics or safety. Preserve genuine source spans for diagnostics and label synthesized positions honestly.

## 9. Constructing and transforming AST objects

### 9.1 Construction from first principles

A generated tree must respect the AST grammar: appropriate node types in the required fields, lists where sequences are expected, and valid context nodes. Explicitly supply all fields rather than relying on historically permissive constructor behavior. A syntactically well-formed tree is still subject to compiler validation. Avoid constructing a general Python program when the problem can be solved with ordinary data and functions.

### 9.2 D10 — build a fixed expression tree

```python
import ast
import types

# Fixed developer-authored structure: no user text, no execution.
tree = ast.Expression(body=ast.BinOp(
    left=ast.Name(id="x", ctx=ast.Load()),
    op=ast.Add(),
    right=ast.Constant(value=2, kind=None),
))
assert not hasattr(tree.body, "lineno")
try:
    compile(tree, "<demo10>", "eval")
except TypeError:
    print("missing source locations rejected")
else:
    raise AssertionError("expected location failure")
ast.fix_missing_locations(tree)
code = compile(tree, "<demo10>", "eval", dont_inherit=True, optimize=0)
assert isinstance(code, types.CodeType)
assert ast.unparse(tree) == "x + 2"
assert ast.dump(tree) == ast.dump(ast.parse("x + 2", mode="eval"))
print("constructed:", ast.unparse(tree), "artifact:", type(code).__name__)
```

The root type matches compilation mode. `x` is a `Name`, not a string constant. `Add` is an operator node. The new nodes initially lack locations. We deliberately demonstrate a compile-time rejection using a tiny trusted tree; after fixing locations, compilation returns a code object. The result is not a computed integer. The tree describes the expression, while the code object is a compiled artifact. Do not substitute arbitrary external text, names, nodes or values into this demonstration.

### 9.3 `NodeTransformer`: replacement rules

A transformer uses the same type-based visitor dispatch, but a custom visitor's return value controls what the parent receives. Returning the original node leaves that node in place; returning another node substitutes it; returning `None` removes the node. Returning a list is appropriate for statement sequences when replacing one statement with several. Do not return a list in a single-expression field. Capture the return of `.visit(root)`, because it may replace the root. Transformer traversal can mutate the original tree, so obtain a fresh parse or make an intentional copy if you need a before/after comparison.

Order matters: visiting children before replacing the parent gives bottom-up behavior; replacing first may skip children unless explicitly processed. A newly returned replacement is not automatically revisited by your custom visitor unless you deliberately do so. Avoid unconstrained repeated transformations; a rule that grows a tree or toggles states can fail to terminate.

### 9.4 D11 — roadmap specimen: replace only the exact integer `2`

```python
import ast

class ReplaceTwo(ast.NodeTransformer):
    def visit_Constant(self, node):
        if type(node.value) is int and node.value == 2:
            return ast.copy_location(ast.Constant(value=3, kind=None), node)
        return node

tree = ast.parse("x + 2", mode="eval")
new = ast.fix_missing_locations(ReplaceTwo().visit(tree))
assert ast.unparse(new) == "x + 3"
assert ast.dump(new) == ast.dump(ast.parse("x + 3", mode="eval"))
compile(new, "<trusted-demo>", "eval", dont_inherit=True, optimize=0)

# Distinguish exact integer literals from other equal or similar values.
fixture = ast.parse("(2, 2.0, True, '2', 12, -2, 2 + 2)", mode="eval")
changed = ast.fix_missing_locations(ReplaceTwo().visit(fixture))
expected = ast.parse("(3, 2.0, True, '2', 12, -3, 3 + 3)", mode="eval")
assert ast.dump(changed) == ast.dump(expected)
print(ast.unparse(changed))
```

This is intentionally a *behavior-changing* transformation. Do not claim the original and new source have equivalent meaning. The exact-type check avoids changing a float such as `2.0` merely because it compares equal to `2`. Negative numbers are commonly represented using a unary operator and a positive constant; consequently `-2` becomes `-3`. The rule does not touch strings or the characters within an identifier. Explain every expected change before running it.

If the actual requirement were to update just a particular configuration value, targeting all matching constants would be far too broad. Restrict the structural context or choose explicit configuration instead. This toy rule is never an automatic production codemod.

### 9.5 D12 — statement replacement and child traversal

```python
import ast

class AddAssignment(ast.NodeTransformer):
    def visit_Assign(self, node):
        self.generic_visit(node)
        if (len(node.targets) == 1
                and isinstance(node.targets[0], ast.Name)
                and node.targets[0].id == "score"):
            extra = ast.Assign(
                targets=[ast.Name(id="reviewed", ctx=ast.Store())],
                value=ast.Constant(value=True, kind=None),
                type_comment=None,
            )
            return [node, ast.copy_location(extra, node)]
        return node

tree = ast.parse("score = 1\nother = 2\n")
result = ast.fix_missing_locations(AddAssignment().visit(tree))
expected = ast.parse("score = 1\nreviewed = True\nother = 2\n")
assert ast.dump(result) == ast.dump(expected)
compile(result, "<demo12>", "exec", dont_inherit=True, optimize=0)
print(ast.unparse(result))

# A second fixed demonstration: remove an unnecessary Pass from a
# module whose remaining body is still valid. Never remove required bodies.
class DropPass(ast.NodeTransformer):
    def visit_Pass(self, node):
        return None

pruned = ast.fix_missing_locations(DropPass().visit(ast.parse("pass\nscore = 1")))
assert ast.dump(pruned) == ast.dump(ast.parse("score = 1"))
compile(pruned, "<demo12-pruned>", "exec", dont_inherit=True, optimize=0)
print("pruned:", ast.unparse(pruned))
```

Returning `None` removes the `Pass` in the second module specimen. Removing the sole statement in a required function or conditional body could instead produce an invalid tree. Review the parent field before deleting nodes.

The visitor returns a list only in the module's statement-list context for this controlled specimen. It would also affect assignments inside nested statement bodies if supplied with more complex source; that broader behavior is not required here. Introducing a new assignment could change scope, overwrite an existing name or change execution order. A production transformation would require context-aware collision checks and a documented semantic contract. We compile the fixed synthetic output only; we do not run it.

## 10. Source generation, compilation and validation

### 10.1 The six distinct operations

| Operation | Input | Output | Runs the inspected program? |
|---|---|---|---|
| Parse | Source text | AST | No |
| Construct | Trusted node definitions | AST | No |
| Transform | AST plus developer-written rules | Modified/replacement AST | No, but the transformation code itself runs |
| Generate source | AST | Python source string | No |
| Compile | Source or AST | Code object (ordinary compilation) | No |
| Execute | Code or source and runtime context | Effects/results/errors | Yes |

`compile(source, filename, mode, flags=0, dont_inherit=False, optimize=-1)` normally returns a code object for supported source or tree input. With AST-related flags it can instead return an AST. `dont_inherit=True` avoids inheriting relevant compiler flags from the surrounding context, and `optimize=0` selects the ordinary non-optimized level for our fixed examples. Compiler checks include node validity and contextual constraints. Errors can include `SyntaxError`, `TypeError`, `ValueError` or resource-related failures, depending on the input. A returned code object is not a safety certificate. In CPython, compilation involves additional processing after the AST, including scope/symbol analysis and instruction/control-flow work; Module 27 explores those passes, code objects and bytecode in depth.

`ast.unparse()` produces source corresponding to the tree. It need not preserve original formatting, redundant parentheses, quote choices or comments. It is not a source-preserving pretty printer. It may fail on sufficiently complex trees. Do not compare regenerated source with the original as an exact-text requirement unless preserving presentation is genuinely part of your contract and you have chosen appropriate tooling.

### 10.2 D13 — round trip and compile, without execution

```python
import ast
import types

source = "total=(2 + 3) # preserve me?\n"
original = ast.parse(source)
generated = ast.unparse(original)
reparsed = ast.parse(generated)
assert ast.dump(original) == ast.dump(reparsed)
assert "# preserve me?" not in generated
artifact = compile(reparsed, "<demo13>", "exec", dont_inherit=True, optimize=0)
assert isinstance(artifact, types.CodeType)
assert "total" in artifact.co_names
print(generated)
print("compiled artifact:", type(artifact).__name__)
```

The structural round trip is deliberately checked only on a fixed, ordinary parse tree. It does not prove equivalence for arbitrary manually generated or optimized trees, different compiler settings, source-dependent diagnostics or all runtime contexts. `co_names` is a code-object inspection attribute, not a list of all possible runtime dependencies. We do not execute the artifact. If your contract involves runtime behavior, use independently designed behavioral tests in an authorized, isolated trusted test workflow; never execute arbitrary inspected or generated code merely to determine whether it is safe.

### 10.3 Validation ladder for trusted transformations

```text
Define intended changes and non-changes
    -> check source bounds and provenance
    -> parse on the intended grammar/runtime
    -> check input tree and scope assumptions
    -> transform a copy or fresh tree
    -> verify required/forbidden changes structurally
    -> fix/check source locations
    -> regenerate and reparse when appropriate
    -> compile fixed trusted output
    -> review diff and semantic impact
    -> independently test authorized trusted behavior
    -> approve / reject / roll back
```

Every check has a different purpose. A structural assertion can detect that an unexpected call was inserted. A compilation check can detect a missing required node field. A behavioral test may detect changed evaluation order. None replaces the others. Avoid automatic changes to production files; generate a candidate in a separate working tree, inspect a diff, use version control, and preserve a reversible baseline. If formatting matters, choose a source-preserving representation rather than attempting to reconstruct comments from an AST that never retained them.

## 11. Guided engineering lab — report-only migration checker

### 11.1 Problem, design contract and boundaries

**Difficulty:** Intermediate to advanced. **Purpose:** Apply structural call-site analysis to a migration inventory, with explicit trust and resource boundaries. **Prerequisites:** Sections 4–10, exception handling, dataclasses, unit tests and secure coding. **Tools:** CPython 3.13 standard library, a local text editor and terminal; no external services. **Estimated lab time:** 60–90 minutes, excluding the independent exercises.

A synthetic legacy API has two known spellings: `old_normalize(...)` and `legacy.old_normalize(...)`. The team wants a report of those exact syntactic call spellings, even inside functions, nested calls and branches. Do not load the inspected module or execute anything from the supplied text. Do not modify source files. The report is a starting point for human migration review, not proof that an actual deprecated function was invoked.

| Input | Expected contract |
|---|---|
| Exact built-in `str`, UTF-8 encodable; at most 4096 UTF-8 bytes | Check before parsing; reject other types, invalid Unicode and oversize sources. |
| Parseable module text within 512 AST occurrences and depth 32 | Inspect using an ordinary parse tree and visitor. Reject over-budget trees. |
| A bare `old_normalize` call target | Report `old_normalize`, line, zero-based UTF-8 byte column. |
| An attribute call target whose receiver is a bare `legacy` name | Report `legacy.old_normalize` only for that exact attribute. |
| Strings, ordinary comments, non-call references and other spellings | No match for those alone. Expressions *inside* f-strings may contain real calls and are inspected. |
| Multiple findings | Return an immutable tuple of immutable records, sorted by line, byte column and spelling. |
| Invalid source or configured limit exceeded | Raise a stable, lesson-specific exception; no partial report or source text in the exception message. |

The implementation accepts short, trusted, locally authored source only. Limits are proposed teaching safeguards, not externally specified platform requirements. The maximum input-size check happens before parsing. A cheap character-length check avoids encoding an arbitrarily long string just to measure bytes. The post-parse traversal limits tree size and recursive visitor depth; it cannot constrain work already done by the parser. No assertion of complete adversarial safety is made. A production service receiving untrusted source needs separate threat modelling, resource quotas, supervised worker isolation, a maintained parser, and authorization; these are not provided here. Keep such inputs out of this lab.

**Important heuristic limits:** an alias such as `from legacy import old_normalize as alias; alias(1)` is missed. A locally defined function with the same name or an unrelated object named `legacy` can be flagged. Dead branches and function bodies are scanned because their calls exist syntactically. Binding, scope, dynamic dispatch, import resolution, alias tracking, re-exports and reachability are not implemented. The checker does not even promise full compiler validity: it performs parsing, not contextual compilation checks. For example, `return old_normalize(1)` at module level has an AST but cannot compile as a module. Do not classify the report as a migration-completion gate without further review.

### 11.2 Architecture and decomposition

```text
Trusted local source string
      |
      v
Boundary checks: exact type, chars, encoding, bytes
      |
      v
ast.parse(..., mode='exec', optimize=0)
      |
      v
Iterative tree budget check (occurrences and depth)
      |
      v
NodeVisitor: inspect only Call.func shapes
      |
      v
Sort immutable findings -> return report to developer

No import of inspected code; no compile of supplied source to executable
code; no eval/exec; no source rewrite; no automatic migration.
```

Keep policy separate from traversal: the policy maps an AST call target to a known spelling or no match. Keep the visitor's mutable list private to a scan. Keep errors stable and avoid revealing raw source in diagnostic logs. Reject invalid source before returning any findings; this is fail-fast behavior, not partial success. This decomposition also makes it possible to test each boundary independently.

### 11.3 Implementation — `migration_checker.py`

Type this file yourself. Predict which branches run for `outer(old_normalize(1))`, `legacy.old_normalize(1)` and `'old_normalize(1)'` before executing the tests.

```python
import ast
from dataclasses import dataclass

MAX_SOURCE_BYTES = 4096
MAX_NODES = 512
MAX_DEPTH = 32


class ScanError(ValueError):
    """A rejected source or exceeded teaching limit."""


@dataclass(frozen=True, order=True)
class Finding:
    line: int
    byte_column: int
    spelling: str


def check_source(source: str) -> None:
    if type(source) is not str:
        raise ScanError("source must be a plain string")
    if len(source) > MAX_SOURCE_BYTES:
        raise ScanError("source exceeds byte limit")
    try:
        byte_count = len(source.encode("utf-8"))
    except UnicodeEncodeError:
        raise ScanError("source is not UTF-8 encodable") from None
    if byte_count > MAX_SOURCE_BYTES:
        raise ScanError("source exceeds byte limit")


def check_tree_budget(tree: ast.AST) -> None:
    # Only parser-created trees from scan_source are supported.
    stack = [(tree, 1)]
    visited = 0
    while stack:
        node, depth = stack.pop()
        visited += 1
        if depth > MAX_DEPTH:
            raise ScanError("tree exceeds depth limit")
        for child in ast.iter_child_nodes(node):
            # Bound scheduled work as well as already visited work.
            if visited + len(stack) >= MAX_NODES:
                raise ScanError("tree exceeds node limit")
            stack.append((child, depth + 1))


def match_target(target: ast.expr) -> str | None:
    if isinstance(target, ast.Name) and target.id == "old_normalize":
        return "old_normalize"
    if (isinstance(target, ast.Attribute)
            and target.attr == "old_normalize"
            and isinstance(target.value, ast.Name)
            and target.value.id == "legacy"):
        return "legacy.old_normalize"
    return None


class ObsoleteCalls(ast.NodeVisitor):
    def __init__(self) -> None:
        self.findings: list[Finding] = []

    def visit_Call(self, node: ast.Call) -> None:
        spelling = match_target(node.func)
        if spelling is not None:
            self.findings.append(Finding(node.lineno, node.col_offset, spelling))
        self.generic_visit(node)


def scan_source(source: str) -> tuple[Finding, ...]:
    """Report fixed call spellings in small, trusted source; never run it."""
    check_source(source)
    try:
        tree = ast.parse(source, filename="<local-source>",
                         mode="exec", optimize=0)
    except (SyntaxError, ValueError):
        raise ScanError("source cannot be parsed") from None
    except RecursionError:
        raise ScanError("parser recursion limit reached") from None
    check_tree_budget(tree)
    visitor = ObsoleteCalls()
    visitor.visit(tree)
    return tuple(sorted(visitor.findings))


if __name__ == "__main__":
    sample = """def pipeline(record):
    return legacy.old_normalize(old_normalize(record))
message = 'old_normalize(record)'
"""
    for finding in scan_source(sample):
        print(f"{finding.line}:{finding.byte_column} {finding.spelling}")
```

**Expected output (verify locally):**

```text
2:11 legacy.old_normalize
2:32 old_normalize
```

### 11.4 Walkthrough and invariants

1. `check_source` requires an exact built-in string. An arbitrary object or subclass may implement custom behavior; there is no need to accept it for this narrow contract. The cheap character count is a sufficient rejection condition because UTF-8 encodes each valid Unicode character to at least one byte. The final byte count is the actual size rule. Surrogate-containing strings that fail UTF-8 encoding are rejected with a stable message.
2. `ast.parse` analyzes the source without performing its imports, calls or assignments. `optimize=0` requests the ordinary parse tree on the teaching runtime. The checker maps expected syntax/encoding failures to `ScanError` and handles parser recursion exhaustion as a failed scan. It does not try to recover from `MemoryError` or interpreter termination; an operational supervisor must handle severe resource failures. Suppressing displayed exception chaining is not a comprehensive log-redaction mechanism; avoid serializing exception internals in real tooling.
3. The iterative stack initially contains the root at depth 1. Each popped occurrence increments `visited`; each scheduled child occupies one pending slot. Invariant: `visited + len(stack)` is the count already visited or scheduled; it never exceeds the node budget. Before a child is added, equality with the budget means another child would exceed it. For `MAX_NODES=512`, exactly 512 occurrences are allowed. The root consumes one slot. Depth is checked on pop; no recursive visitor begins before the full tree has passed the budget. This is a traversal bound, not an allocation bound for the parser.
4. `match_target` examines only the immediate syntactic shape of the function expression. `legacy.old_normalize` is an `Attribute` over a `Name`; `pkg.legacy.old_normalize` has an attribute receiver rather than that bare name and is not recognized. `node.lineno`/`col_offset` locate the whole call expression, not necessarily the exact identifier token if source has unusual grouping.
5. The visitor records a finding before traversing the call's children. Without `generic_visit`, inner obsolete calls would disappear. The outer and inner call both occur on line 2 of the sample; `return ` and indentation place the outer call at byte column 11 and the nested call after `legacy.old_normalize(` at column 32. The final sort makes the public report deterministic regardless of collection order.
6. The tuple and frozen records prevent ordinary accidental modification of a returned report. They are not a security boundary against hostile Python objects. A fresh visitor is allocated per scan, so no stale finding is shared across scans. No inspected source text, source file path, live value or object identity is included in a finding.

### 11.5 Verification — `test_migration_checker.py`

The tests below use explicit expected outcomes, not an implementation-derived oracle. The limit constants are part of the current teaching contract; tests pin their intended values through boundary fixtures. Use `unittest` to avoid extra dependencies. Tests that pin exact AST shape are intended for the specified teaching interpreter.

```python
import ast
import unittest
from dataclasses import FrozenInstanceError
from unittest.mock import patch

from migration_checker import Finding, ScanError, scan_source


class MigrationCheckerTests(unittest.TestCase):
    def test_direct_call(self):
        self.assertEqual(scan_source("old_normalize(1)"),
                         (Finding(1, 0, "old_normalize"),))

    def test_qualified_call(self):
        self.assertEqual(scan_source("legacy.old_normalize(1)"),
                         (Finding(1, 0, "legacy.old_normalize"),))

    def test_nested_calls_and_sorting(self):
        text = "legacy.old_normalize(old_normalize(1))\nold_normalize(2)"
        self.assertEqual(scan_source(text), (
            Finding(1, 0, "legacy.old_normalize"),
            Finding(1, 21, "old_normalize"),
            Finding(2, 0, "old_normalize"),
        ))

    def test_non_calls_and_near_matches(self):
        text = """# old_normalize(1)
message = 'legacy.old_normalize(1)'
reference = old_normalize
def old_normalize(x):
    return x
other.old_normalize(1)
pkg.legacy.old_normalize(1)
new_old_normalize(1)
legacy.old_normalize_v2(1)
"""
        self.assertEqual(scan_source(text), ())

    def test_f_string_expression(self):
        self.assertEqual(scan_source('f"{old_normalize(1)}"'),
                         (Finding(1, 3, "old_normalize"),))

    def test_heuristic_alias_miss_and_shadow_match(self):
        text = """from legacy import old_normalize as alias
alias(1)
def old_normalize(x):
    return x
old_normalize(2)
"""
        self.assertEqual(scan_source(text), (Finding(5, 0, "old_normalize"),))

    def test_never_executes_source(self):
        # A fixed source that would fail immediately if executed.
        text = "raise RuntimeError('synthetic')\nold_normalize(1)"
        self.assertEqual(scan_source(text), (Finding(2, 0, "old_normalize"),))

    def test_parse_only_contract(self):
        self.assertEqual(scan_source("return old_normalize(1)"),
                         (Finding(1, 7, "old_normalize"),))

    def test_invalid_syntax(self):
        with self.assertRaisesRegex(ScanError, "cannot be parsed"):
            scan_source("old_normalize(1)\nx = (")

    def test_wrong_type_and_unicode(self):
        class Text(str):
            pass
        for bad in (b"x", 3, Text("x"), "\ud800"):
            with self.subTest(value_type=type(bad).__name__):
                with self.assertRaises(ScanError):
                    scan_source(bad)

    def test_source_size_boundary_and_preparse_rejection(self):
        self.assertEqual(scan_source("#" + "a" * 4095), ())
        self.assertEqual(scan_source("#" + "é" * 2047 + "a"), ())
        for bad in ("#" + "a" * 4096, "#" + "é" * 2048):
            with self.subTest(chars=len(bad)):
                with patch("migration_checker.ast.parse") as parser:
                    with self.assertRaisesRegex(ScanError, "byte limit"):
                        scan_source(bad)
                    parser.assert_not_called()

    def test_tree_node_budget(self):
        # Module + one Pass per statement.
        self.assertEqual(scan_source("pass\n" * 511), ())
        with self.assertRaisesRegex(ScanError, "node limit"):
            scan_source("pass\n" * 512)

    def test_tree_depth_budget(self):
        # Module -> Expr -> n UnaryOp -> Constant: depth n + 3.
        self.assertEqual(scan_source("-" * 29 + "1"), ())
        with self.assertRaisesRegex(ScanError, "depth limit"):
            scan_source("-" * 30 + "1")

    def test_unicode_byte_column(self):
        self.assertEqual(scan_source("é = old_normalize(1)"),
                         (Finding(1, 5, "old_normalize"),))

    def test_immutable_independent_reports(self):
        first = scan_source("old_normalize(1)")
        self.assertIsInstance(first, tuple)
        self.assertEqual(scan_source(""), ())
        self.assertEqual(first, (Finding(1, 0, "old_normalize"),))
        with self.assertRaises(FrozenInstanceError):
            first[0].line = 99


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

**Commands** (from the scratch directory, using the same Python interpreter):

```bash
python -W error migration_checker.py
python -W error -m unittest -v test_migration_checker
```

Expected: 15 test methods pass, including the subtests. The preparse test uses a narrowly scoped mock to verify *ordering* of rejection; valid input and all other behavioral checks use the real parser. Do not mock the visitor or parser in the normal detection tests. A passing test count is not a substitute for exercising failure cases or checking what the assertions actually prove.

### 11.6 Debug and improve independently

- First remove `self.generic_visit(node)` in a disposable copy of the implementation, keeping the test file unchanged. Predict the nested-call failure and run the tests. Restore the line and confirm the baseline. This is a small mutation-testing experiment, not a change to the desired contract.
- Change the UTF-8 byte-length guard to a character-only guard in a disposable copy. The multibyte boundary test must fail. Restore the implementation. Explain why the mock is appropriate for the preparse ordering test but not for general scan behavior.
- Remove the check of the qualified receiver name in a disposable copy. The near-match test must fail. Restore it. Do not change the expected outputs to make the mutant pass.
- Add a real test of a call in a branch known not to run. The report should still include its syntactic call site. Add a test of a nested call in a keyword argument. Verify that the result is a report, not an actual evaluation.
- Add a regression test that confirms a `ScanError` contains no raw supplied source in its displayed message. Discuss why exception context and diagnostic infrastructure still need privacy review.

**Acceptance criteria:** correct normal and nested findings; deterministic ordering; no matches for defined near-matches; documented heuristic false positives/negatives; all size/depth/encoding and syntax checks; no execution of inspected source; unchanged test expectations during mutation experiments; correct baseline restored; learner can explain the stack invariant, byte offsets and difference between syntax and runtime behavior. Save the two scratch files, test logs, a short limitations note, actual environment details, and a small ADR explaining why a report-only analyzer is preferred to automatic rewriting here. Do not add these scratch implementation files to the original curriculum tree unless authorized.

## 12. Independent programming exercises

All five tasks use the same local standard-library environment, trusted fixed synthetic source, no external modules selected by input, no live secrets, no execution of inspected or generated code, no writes outside your scratch directory, and the stopping rules from Section 3. Work without AI for the first attempt; keep expected results and test assertions independent of implementation. Use `python -W error <your_file>.py` and `python -W error -m unittest -v <your_test_module>` in fresh processes. Each exercise requires at least the cases specified below; extra independently designed cases are encouraged. No solutions are supplied here. Hints are progressively less direct than the guided lab.

### E01 — AST inventory and diagram (foundation–intermediate)

**Goal:** Explain structural differences between declarations, calls, assignments and literals. **Prerequisites:** Sections 4–6. **Problem:** Implement `inventory(source: str) -> dict[str, int]` for fixed local source; return exactly the keys `functions`, `assignments`, `calls` with counts of synchronous `FunctionDef`, ordinary `Assign` and `Call` occurrences. This is a syntactic count, not a runtime count; async definitions and annotated assignments do not count under this contract. Reuse `check_source` and the tree budget from the lab; parse only.

**Cases:** empty source returns three zeros; `x = 1` gives one assignment; `def f(x):\n    return g(h(x))` gives one function and two calls; string `'g(1)'` produces no call; malformed syntax produces a documented error; oversized text is rejected before parsing. Draw the AST for the nested call and annotate its immediate children. Trace why the function definition is not counted as a call. Include a fixture with an annotated assignment and an async function to establish the exclusions.

**Hints:** (1) Identify the required concrete node classes. (2) A single traversal with `isinstance` checks is enough. (3) Initialize all counters before traversal. Do not count occurrences by substring matching. **Deliverables and gate:** file, tests covering each case, one handwritten AST diagram, sanitized command results, and explanation of why an AST count is not an execution count. The implementation must not import or execute inspected source.

### E02 — Source-location diagnostics (intermediate)

**Goal:** Handle Unicode and multiline spans correctly. **Prerequisites:** Section 8 and text encoding. **Problem:** Build a helper `spans(source: str)` that returns a tuple of `(line, byte_column, segment)` for fixed local `Call` nodes sorted by their start coordinates. It is for developer-local synthetic fixtures only; do not use it to log arbitrary production source. Use the same boundaries and a documented policy for missing end metadata (reject or return a dedicated missing-segment indicator).

**Cases:** ASCII `f(1)`; `é = f(1)`; nested calls `f(g(1))`; a multiline call; an empty module; malformed source; a manually constructed call without positions passed directly to the segment helper. Ensure the returned start coordinate remains a byte offset rather than an index into the Unicode string. A test should prove that naive slicing differs for the non-ASCII fixture. Keep all reported strings synthetic and short.

**Hints:** (1) Find the node's start and end span. (2) Compare a byte-index calculation with a Unicode character index. (3) Let the standard-library source-segment helper handle multiline extraction. **Deliverables and gate:** tests, observed outputs, byte-count derivation, missing-metadata policy, and a note distinguishing original locations from regenerated source positions.

### E03 — Context-sensitive constant transformation (intermediate–advanced)

**Goal:** Avoid an overbroad constant rewrite. **Prerequisites:** Sections 8–10. **Problem:** In a fixed developer-authored module containing simple top-level assignments, replace exact integer `2` with `3` only when it is the direct value of a single-target assignment to `batch_size`. Reject unsupported source structures for this exercise rather than silently extending scope. Return a new source string and number of replacements; do not overwrite files or execute output. Define the accepted subset precisely (e.g. top-level simple `Name` assignments with literal `Constant` values, no duplicate names). Use a fresh tree, explicit constructor fields, location copy, round-trip shape comparison, and compile-only validation of the fixed trusted output.

**Cases:** `batch_size = 2` becomes `batch_size = 3`; `other = 2` unchanged; `batch_size = 2.0` unchanged; `batch_size = '2'` unchanged; `batch_size = True` unchanged; unsupported `batch_size = f(2)` rejected; duplicate assignments and nested statements rejected; a second transform produces zero changes. Independently assert the expected tree from hand-written source, not from the transformer's own result. Test both the change count and the unchanged fields.

**Hints:** Start by validating structure before changing it. Match an assignment's direct target and value, not all constants. Confirm the new tree corresponds to the intended source. **Deliverables and gate:** transformer, validation tests, structural diff, idempotence explanation, before/after evidence and compile-only check; explain why this is an intended behavior change, not a semantics-preserving refactor.

### E04 — Strengthen the migration checker without overclaiming (advanced)

**Goal:** Extend a heuristic while making its scope reviewable. **Prerequisites:** Section 11, modules/aliases basics and testing. **Problem:** For a restricted synthetic file subset, additionally recognize calls to an alias introduced by an explicit top-level `from legacy import old_normalize as alias` declaration. Accept only a documented subset where that alias is never rebound, e.g. reject unsupported assignment targets, function/class definitions, wildcard imports and other imports of that name. Do not claim a full Python name resolver. Return the syntactic spelling actually present and a separate reason code for direct, qualified or recognized alias. No source execution or imports. Keep size and depth checks.

**Cases:** supported alias import and call; unrelated import; direct and qualified calls; alias name redefinition rejected; nested function rejected under the restricted subset; near-match unchanged; invalid syntax; maliciously large input is not used — test the existing small boundary. Decide whether a call before the declaration is rejected or excluded and test it. Include a written example of a false positive or false negative outside the supported subset. **Hints:** Define your accepted grammar subset first. Track declarations in a deterministic order and fail closed on unsupported constructs. Avoid guessing dynamic binding behavior. **Deliverables and gate:** documented subset, tests, no-execution evidence, policy for ambiguous inputs, and an ADR comparing the original report-only scanner with this more complex approach.

### E05 — Controlled code-generation design review (advanced)

**Goal:** Decide whether code generation is needed at all. **Prerequisites:** Sections 9–10, design principles and testing. **Problem:** A team wants to generate a small arithmetic expression for each permitted constant offset (`1`, `2`, `3`) to describe a data transformation. Implement a function that constructs an AST for the fixed shape `value + <offset>` with a validated exact integer offset in the permitted set, fixes locations, returns regenerated text and a structural representation. For these three predetermined trusted configurations only, compile the tree without execution. Compare with an ordinary `add_offset(value, offset)` function and explicit data configuration; exercise only the ordinary function directly with synthetic numbers. No `eval`/`exec` or code returned to a runtime dispatcher.

**Cases:** each allowed offset; `True`, `2.0`, a string, `0`, `4`, and unexpected objects rejected before tree construction; each generated tree matches the hand-written expected expression shape; no unvalidated names, attributes or calls introduced; stable output across repeated invocation within the teaching interpreter. Test ordinary-function behavior independently on normal and boundary values. **Hints:** Keep the target name fixed, validate configuration at the boundary, and compare the two architectures rather than forcing the dynamic approach. **Deliverables and gate:** both designs, tests, compile-only evidence, a one-page ADR explaining why the ordinary function is preferred for runtime configuration, and an example of a legitimate code-generation requirement (such as producing inspectable source for review) where a generated artifact may be warranted.

## 13. Systematic debugging, verification and code review

A debugging session starts by identifying which stage failed. Do not use a generic exception handler that silently returns an empty report for invalid code. An empty report means no recognized call spellings in an accepted tree, not an error or proof that the source is migration-ready.

| Symptom | Likely stage | Investigation and corrective action |
|---|---|---|
| `SyntaxError` from parse | Grammar, source encoding, mode | Reproduce with a minimal fixture, verify mode and interpreter; do not report an empty scan. |
| Parse succeeds, compile rejects | Context/scope or invalid AST | Inspect the node's parent and required fields; compare with a trusted parsed reference. |
| Missing `lineno` or invalid context | Manual construction | Copy suitable location metadata, fill missing positions, confirm `Load`/`Store` and compile fixed trusted tree. |
| Nested calls disappear | Traversal policy | Check overridden visitor methods for missing recursion; add a regression fixture. |
| Transformer has no apparent effect | Wrong visitor method or ignored returned root | Check actual concrete node types, `visit_Constant`, the return value and the new tree. |
| Unexpected duplicate or missing changes | Overbroad rule, shared state or repeated traversal | Use fresh state, check structural matching, and assert exact counts and non-changes. |
| Unicode caret points at wrong character | Coordinate mismatch | Convert from UTF-8 byte offsets appropriately; use source-segment helpers. |
| Comments vanish after generation | Representation choice | AST was not designed to preserve source trivia; change tooling or requirements. |
| Report flags a locally defined function | Heuristic name match | Inspect bindings manually; label as a syntactic candidate, not confirmed deprecated API usage. |
| Resource or recursion failure | Input, parser, visitor or unparser | Stop and reduce fixture; keep limits and worker isolation decisions explicit; do not globally increase recursion limits. |

Review a generated transformation against its stated contract, not its apparent cleverness. Inspect all inserted and removed nodes, preserved locations, and the intended change count. Check whether a new statement affects scope, evaluation order, exception behavior or name collisions. Ensure tests contain independently defined expected structures and negative cases. Prefer a small diff and a single purpose. A successful compile or tidy `ast.dump` output can still conceal an unintended change.

**Review exercise:** Write a deliberately incorrect `visit_Call` in a scratch copy that returns without visiting children. Reproduce the failure with `outer(old_normalize(1))`. Explain why the input is valid and the parser is not responsible. Restore the correct implementation and document the regression test. Do not weaken tests. For a transformation, compare with a separately parsed expected tree and check unchanged node shapes, rather than merely checking that a new string is nonempty.

## 14. Performance, memory and architecture trade-offs

Let `B` be the source byte length, `N` the number of AST occurrences, `H` the maximum tree depth, `W` the maximum traversal frontier, and `K` the number of findings. Parsing generally requires reading source and allocating representation objects, but do not promise a universal linear bound for arbitrary Python grammar input. Once a finite acyclic tree exists, a single traversal with constant work per occurrence costs O(N) for these rules, plus O(K log K) comparison work to sort the report. Our matched spellings are fixed and short; if user-supplied long strings were compared, their comparison cost would also matter. A breadth-first walk may require O(W) pending references. A depth-first stack may also retain many siblings, so worst-case pending storage is O(N), not automatically O(H). Recursive visitors additionally use call-stack space related to depth and implementation overhead. The AST, input text and generated strings all consume memory. None of these costs is measured by a shallow `sys.getsizeof(tree)` call alone.

For the lab, `B <= 4096`, `N <= 512`, `H <= 32` and `K <= N` for accepted sources. The visitor runs only after the tree budget passes. As a worked estimate, sorting 128 findings has a comparison-scale term of `128 × log2(128) = 896`; this is an asymptotic illustration, not an exact comparison count or timing guarantee. Real sort behavior depends on order and implementation. Avoid storing all source files and their ASTs at once; scan one authorized file at a time, release references, and retain only necessary findings. Avoid retaining whole ASTs in long-lived caches for tiny reports.

### D14 — bounded measurement, not a performance guarantee

```python
import ast
from statistics import median
from timeit import repeat

small = "old_normalize(1)\n" * 8
larger = "old_normalize(1)\n" * 64


def count_calls(source):
    tree = ast.parse(source, optimize=0)
    return sum(isinstance(n, ast.Call) for n in ast.walk(tree))


assert count_calls(small) == 8
assert count_calls(larger) == 64
for label, source in [("8 calls", small), ("64 calls", larger)]:
    samples = repeat(lambda: count_calls(source), number=50, repeat=3)
    print(label, "seconds per 50 scans:", [round(s, 6) for s in samples],
          "median:", round(median(samples), 6))
```

The benchmark uses trusted fixed strings, three samples per case, 50 invocations per sample. It measures parse plus traversal, not file I/O, full lab validation or real codebase throughput. Record all samples and actual environment; do not expect an exact eightfold ratio. Python startup is outside these timed calls; allocator state, CPU load, timer noise and implementation affect the result. `timeit` normally disables garbage collection during its timed loop, so the measurement is not a full production-runtime simulation. The measurement is a learning observation, not a basis for claiming an AST approach is faster than a regular expression or a production scanner. For a real design, measure representative input, separate parsing from scanning, set acceptance thresholds from actual product requirements, and avoid benchmarking unbounded input.

| Requirement | Prefer | Why / trade-off |
|---|---|---|
| Locate a simple string | Plain text search | Cheap and simple, but can match comments, strings and unrelated identifiers. |
| Distinguish lexical tokens/comments | Token-aware approach | More source information, less structural understanding. |
| Find syntactic call patterns | AST visitor | Structured analysis without importing inspected code; incomplete semantic knowledge. |
| Preserve formatting during refactor | Concrete-syntax-aware tooling | Retains more source details; additional dependencies and complexity. |
| Change a runtime setting | Explicit data and ordinary functions | Simpler validation, typing and testing; no generated code needed. |
| Generate an inspectable trusted source artifact | Narrow AST construction | Useful for precise structural output; requires validation, review, version checks and lifecycle management. |

## 15. Compatibility, implementation distinctions and security

### 15.1 Version-aware AST engineering

The AST schema is versioned with the language. It is not a stable serialized interchange format. The following feature history is relevant to this lesson; it is not a statement of current upstream release support or a tested matrix across all releases.

| Feature | Availability / change | Lesson decision |
|---|---|---|
| `ast.Constant` unified literal representation | Introduced in 3.6; parser uses it for ordinary literals from 3.8 | Use `visit_Constant` rather than deprecated legacy literal visitor names. |
| `ast.parse(feature_version=...)` | Added in 3.8 | Best-effort grammar check only. |
| End-position metadata and `ast.get_source_segment` | Introduced in 3.8 | Treat missing spans explicitly. |
| `ast.unparse`, `ast.dump(indent=...)` | Added in 3.9 | Required for generation and readable examples. |
| `Match` syntax and associated nodes | Python 3.10 | Earlier parsers may reject; not a hard dependency of our checker. |
| `TypeAlias`, `type_params` on relevant declarations | Python 3.12 | Inspect fields rather than assuming a fixed pre-3.12 schema. |
| `_field_types`, `ast.parse(optimize=...)`, `ast.PyCF_OPTIMIZED_AST`, `dump(show_empty=...)` | Python 3.13 | Teaching baseline; the lab uses explicit `optimize=0`. |
| Missing required AST constructor fields / arbitrary constructor keyword attributes | Deprecated in 3.13, scheduled to become errors in 3.15 per 3.13 documentation | Provide every required field and use only defined fields. Verify actual target interpreter before claiming 3.15 behavior. |

### D15 — grammar probe, not a compatibility certification

```python
import ast
import inspect
import sys

assert sys.version_info[:2] == (3, 13), "run on the teaching interpreter"
source = "type Alias = int"
new_tree = ast.parse(source, feature_version=(3, 12), optimize=0)
assert isinstance(new_tree.body[0], ast.TypeAlias)
try:
    ast.parse(source, feature_version=(3, 11), optimize=0)
except SyntaxError:
    print("3.11 grammar probe rejected the type statement")
else:
    raise AssertionError("expected grammar rejection")
assert "optimize" in inspect.signature(ast.parse).parameters
assert hasattr(ast.Name, "_field_types")
print("3.13 capabilities available")
```

This is a probe executed by the current interpreter. It does not run Python 3.11 or 3.12, test their AST schema, compile with their compiler, or prove compatibility with their dependencies. A tool supporting multiple Python releases needs real interpreter rows in CI and version-specific structural fixtures. Keep new syntax inside a string for a grammar experiment rather than accidentally making a shared source file unparseable. `ast.parse` and compilation APIs are public Python interfaces; actual parser/compiler architecture, optimization details, code-object internals, memory costs and recursion behavior may differ between implementations and releases. CPython source-level evidence is useful for explaining its mechanism but not an alternative-interpreter guarantee.

### D16 — compiler flags and optimized versus ordinary trees

```python
import ast

# Only fixed developer-authored source is inspected and compiled here.
source = "1 + 2"
ordinary = ast.parse(source, mode="eval", optimize=0)
flag_tree = compile(source, "<demo16>", "eval",
                    flags=ast.PyCF_ONLY_AST, dont_inherit=True, optimize=0)
assert isinstance(flag_tree, ast.Expression)
assert ast.dump(ordinary) == ast.dump(flag_tree)
assert isinstance(ordinary.body, ast.BinOp)

optimized = ast.parse(source, mode="eval", optimize=1)
flag_optimized = compile(source, "<demo16-opt>", "eval",
                         flags=ast.PyCF_ONLY_AST | ast.PyCF_OPTIMIZED_AST,
                         dont_inherit=True, optimize=1)
# Specific CPython 3.13 teaching observation, not a universal optimizer rule.
assert isinstance(optimized.body, ast.Constant)
assert optimized.body.value == 3
assert ast.dump(optimized) == ast.dump(flag_optimized)
print("ordinary:", ast.dump(ordinary))
print("optimized:", ast.dump(optimized))

commented = ast.parse("x = 1 # type: int", type_comments=True, optimize=0)
assert commented.body[0].type_comment == "int"
print(ast.dump(commented, indent=2, show_empty=True))
```

The first `compile` call requests an AST rather than executable bytecode. This illustrates why the word compilation alone is not enough to infer the return type: flags matter. On the teaching CPython interpreter, the optimized tree replaces this fixed arithmetic expression with a constant. That is a compiler transformation, not evaluation of the inspected program as an application. Optimizer choices are implementation- and version-dependent; do not write general correctness rules assuming constant folding always happens. A syntax scanner should request an ordinary tree when it needs source-level structure. The final example preserves a specially recognized type comment only because the parser was asked to collect it; it does not preserve ordinary comments or enforce type annotations.

### 15.2 Security and operational boundaries

- **Analysis is not execution.** A parser can describe code that would perform unwanted actions if run. A compiled code object can still be dangerous. Do not execute untrusted source or generated artifacts to test whether they are safe.
- **Parsing is not harmless for arbitrary input.** Large or deeply nested structures can consume CPU, memory and stack. The lab's small input and traversal limits are not a sandbox. Even `ast.literal_eval()` is not a safe general parser for arbitrary unbounded data; its detailed limitations belong to Lesson 26.09.
- **AST filters are not authorization.** A list of permitted node types cannot by itself prove the behavior of names, attributes, operators, imported code or call targets. For data-driven behavior, prefer validated structured data, explicit operation contracts and trusted implementations. The next lessons develop those alternatives.
- **Treat inspected source as confidential.** Source may contain credentials, personal data or intellectual property. Use synthetic data here; do not upload or print private source, AST dumps or raw tracebacks from real code without authorization. Even literal values in a tree can be sensitive. Sanitize diagnostics and retain only necessary findings.
- **Production operational design is separate.** Require trusted input provenance, narrow source ownership, version-pinned tooling, least privilege, supervised worker/resource limits, bounded output, reviewed diffs and rollback. Do not import a file solely to discover its syntax. ASTs constructed by arbitrary Python objects or custom visitors are not automatically trustworthy data. Do not accept external serialized AST object graphs into this lab.

The appropriate conclusion is not “ASTs are unsafe, avoid them.” It is “use ASTs for a clearly defined structural task, while maintaining independent boundaries for data, code execution, resources and authority.”

## 16. Real-world engineering applications

| Domain | Concrete use | Boundary and trade-off |
|---|---|---|
| Software engineering | Identify obsolete API spellings, enforce a simple syntax convention, review generated diffs | Name matching is heuristic; combine with semantic tooling, code review and tests. |
| Data engineering | Inventory calls to deprecated pipeline helpers before a migration | Analyze source offline; preserve job behavior with regression fixtures; do not execute jobs to discover syntax. |
| ML engineering | Inspect preprocessing code for known legacy call sites or generate a trusted model-adapter source artifact | ASTs do not reveal tensor shapes or runtime numerical behavior; use model/data validation and tests separately. |
| MLOps / platform | Run a bounded structural check in CI on approved repositories | Pin Python versions, distinguish syntax and policy failures, avoid logging private source; establish quotas for scale. |
| Backend engineering | Identify specific syntactic calls in a compatibility review | Resolve aliases and dynamic dispatch through additional evidence; don't treat syntactic counts as actual traffic. |
| Generative AI engineering | Review proposed AI-generated Python edits for unexpected inserted constructs | Static analysis supplements but cannot replace authorization, provenance, human review and behavior tests; never run generated code blindly. |
| Agentic AI / AI infrastructure | Inspect generated tool adapters or configuration-driven templates before release | Prefer structured operation definitions and explicit dispatch; an AST is not an agent permission system. |

**Architecture case:** A model inference pipeline has 20 registered preprocessing operations, and a user chooses one by name. Building an AST to create a call for each request adds parsing, compilation and execution complexity to a problem that an explicit operation dictionary and validated input solve more directly. AST inspection is appropriate if engineers need a migration inventory of existing code. The requirement determines the mechanism; “dynamic” does not automatically mean “advanced” or “production-ready.”

## 17. Independent knowledge assessment and answer guide

Complete the questions closed-notes before checking answers. Draw or write your reasoning, then use the demonstrations to verify. For code-based questions, give the answer before running the code. The answers are not substitutes for completing the practical exercises.

1. What is the difference between a token stream, an AST, and a code object?
2. Draw the tree for `x + 2 * 3`. Which root appears under `mode='eval'`?
3. Why can `ast.parse('return 1')` succeed while ordinary module compilation fails?
4. What is the difference between `ast.Name(id='x', ctx=ast.Load())` and `ast.Constant(value='x')`?
5. How are function declarations and call expressions distinguished? Does parsing a function definition create a callable?
6. Why should a call-count report not be interpreted as a runtime profiling report?
7. What does `generic_visit` do in a custom `visit_Call`? What happens if it is omitted?
8. When is `ast.walk()` appropriate, and what should you not assume about its order?
9. Why can the character index and `col_offset` differ? Compute both for the `f` in `é = f(1)`.
10. What are the roles of `copy_location` and `fix_missing_locations`? Do they prove the new source span is precise?
11. What do a transformer's returns of the original node, a new node, `None`, and a list mean?
12. In D11, why does `-2` become `-3` but `2.0` remain unchanged?
13. Does `ast.unparse` preserve comments and original formatting? What alternative is appropriate if they must be preserved?
14. Does successful compile-only validation prove semantic equivalence or security?
15. Explain the false positive and false negative of the migration checker using a shadowed name and alias.
16. For a 512-node limit, explain why the lab checks pending plus visited work before scheduling a child. What resource is not bounded by that check?
17. Why does a `feature_version` probe not certify compatibility with an older Python interpreter?
18. When would explicit configuration and ordinary functions be preferable to constructing an AST? Give an example from AI engineering.

### Answer guide (open only after first attempt)

1. Tokens represent lexical units; an AST represents structured syntax; a code object is an artifact produced by ordinary compilation. None by itself is a runtime result.
2. `Expression -> BinOp(Add)` with `Name(x, Load)` left and `BinOp(Mult)` right containing `Constant(2)` and `Constant(3)`.
3. Parsing describes syntax; later compilation checks contextual restrictions, including whether `return` is inside a function.
4. A `Name` is a variable reference with access context. A `Constant` contains a literal string. They have different runtime meaning if executed.
5. `FunctionDef` is a statement with a name and body; `Call` is an expression with a function expression and arguments. Parsing does not execute the definition.
6. It counts syntactic occurrences; reachability, loops, repeated invocation and runtime dispatch are not observed.
7. It traverses child fields. Omitting it skips nested nodes unless the custom method explicitly visits them.
8. Use for whole-tree searches/counts without order dependence. No public ordering guarantee; explicitly sort findings where required.
9. AST columns count UTF-8 bytes. The character index is 4, the byte offset is 5.
10. Copy transfers existing origin coordinates; fix fills missing positions based on surrounding nodes. Neither reconstructs exact regenerated source coordinates.
11. Keep, replace, remove, or replace a statement with a sequence in an appropriate statement-list context. A list is not valid for a single-expression field.
12. The negative literal is represented as a unary minus applied to the exact integer constant; the float is excluded by the type check.
13. No. Use token-aware or concrete-syntax-aware editing with appropriate fidelity tests if preserving comments/formatting is essential.
14. No. Compilation checks a different stage; runtime semantics, effects, dependencies and authority still require independent validation.
15. A local same-name function can be flagged despite not being the legacy API. A call to an imported alias can be missed because the spelling differs.
16. Scheduling only when capacity remains bounds occurrences already discovered, including pending work; the parser may already have allocated a larger tree or consumed resources before this check.
17. It is a best-effort grammar request inside the current runtime, not an actual execution of the other release or its compiler/stdlib.
18. When selecting from known preprocessing operations or changing numeric parameters, validated data and explicit callable dispatch solve the requirement without generating or executing Python source.

## 18. Mastery verification, evidence and curriculum handoff

The lesson is mastered only when you can perform and defend the work independently. The following is a proposed lesson-level gate; apply any approved stage-level requirements in addition to it. Successful author-side example execution does not establish learner competence.

- [ ] Pass the entry diagnostic and explain the distinction between source text, tokens, AST, compilation and execution.
- [ ] Predict and run D01–D16; capture actual commands and outputs, with a version-specific explanation for any discrepancy.
- [ ] Complete the migration checker and pass all 15 tests; demonstrate all three controlled mutations fail the unchanged relevant tests and restore the baseline.
- [ ] Complete E01–E05, including negative and boundary cases, without AI assistance for the first implementation and debugging attempt.
- [ ] Explain why the checker cannot resolve arbitrary aliases, name binding, dynamic dispatch or actual execution; never interpret “no findings” as a security or migration certificate.
- [ ] Independently draw an unfamiliar small AST, repair a visitor that skips children, and fix a missing-location construction problem without AI.
- [ ] Answer at least 15/18 knowledge questions correctly as a proposed threshold; remediate every incorrect answer. Security boundaries and parse-versus-execute distinctions are mandatory regardless of score.
- [ ] Provide an ADR comparing AST analysis or generation against a simpler alternative; explain why generated code was not executed in this lesson.

### Evidence template for your own learning record

Record exact lesson and exercise ID, actual date, Python version and implementation, build indicator, OS/architecture, dependency list (standard library only), fixture and test commands, raw sanitized results, expected versus observed behavior, test counts, before/after regression evidence, benchmark samples, decisions, unresolved compatibility rows, and cleanup performed. Preserve test source and version-control diff when deliberately mutating code. Distinguish observed outcomes, expectations, documentation facts and design proposals. Never invent a missing runtime result. Store the evidence in your authorized learning workspace using the approved shared completion-evidence template if available.

### AI-assisted verification rules

Use AI only after the independent first attempt to review a small diff, clarify an error or propose additional test cases. Inspect every changed node and verify all claims against actual output and documented APIs. Reject advice that executes supplied source, assumes AST filtering is a sandbox, removes a failing test, replaces actual parser behavior with a mock, accepts unbounded inputs, or asserts cross-version behavior without running the target interpreter. Retain a short record of which suggestions were accepted/rejected and why. Independently explain the scanner, repair one defect and add a new negative test without AI. You should be able to reproduce your work in a clean local directory.

### Next scheduled lesson

`09-eval-exec-and-their-risks.md` explains dynamic execution, trust boundaries and defensive alternatives. The current lesson intentionally never executes inspected/generated source; understand the compilation boundary before progressing. Lessons 26.10–11 will use explicit validated declarative operations and registries, and the module project will integrate those choices. Module 27 will revisit source compilation, code objects, bytecode and interpreter mechanisms in greater depth.
