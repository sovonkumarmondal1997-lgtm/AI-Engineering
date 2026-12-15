# Reading Bytecode with `dis`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC01-Compilation-Bytecode-and-Interpreter-Execution/`  
**Lesson:** 27.02 · Core investigative skill · Category position 29/44 · Module position 02/17  
**Instructional runtime:** CPython 3.13; captured demonstrations: CPython 3.13.5, Linux x86-64.  
**Suggested study time:** 4–5 hours including independent work. Standard library only.

## 1. Purpose, prerequisites and learning outcomes

In [27.01 — Source-to-Bytecode Pipeline](01-source-to-bytecode-pipeline.md), you learned how source becomes a code object. Now you will learn to read the instructions contained in that object, relate them to source-level behavior, and investigate problems without assuming that the instruction sequence is a language guarantee. This is a diagnostic skill, not an invitation to write bytecode manually or optimize every line of Python.

A compiler produces a representation of work; a runtime carries out that work. A disassembly reveals the first representation and, with adaptive inspection, a view of some runtime adjustments to it. It does not show the complete history of an execution. An engineer must distinguish **what could execute**, **what actually executed**, and **how expensive the execution was**.

### 1.1 Entry check (without AI)

| Prerequisite | Quick task | Remediation owner |
|---|---|---|
| 27.01 code objects | Compile `"x + 2"` in `eval` mode; inspect its constants and names without evaluating it. | 27.01 |
| Functions and scopes | Explain why a local assignment can make a previous read raise `UnboundLocalError`. | Module 04 |
| Control flow | Dry-run a conditional and a three-element loop, including a zero-iteration case. | Module 03 |
| Errors | Distinguish a syntax error from a `TypeError` raised during execution. | Module 06 |
| Objects and calls | Explain why a property access can execute a function. | Modules 10, 13 |
| Testing and performance | Explain why one elapsed-time observation is not a benchmark. | Modules 09, 21 |
| CPU and memory | Distinguish native CPU instructions from abstract VM operations. | Computer Fundamentals |

If an entry task is unclear, revisit its owner before moving forward. Do not assume that downloading an earlier lesson demonstrates mastery.

### 1.2 Outcomes

By the end you can independently:

1. Explain opcode, operand, offset, constant, jump target, evaluation stack, cache and specialization.
2. Inspect source strings, code objects, functions and methods with `dis.dis`, `dis.Bytecode` and `dis.get_instructions`.
3. Read local/global/attribute accesses, calls, returns, comparisons, branches and loops in actual output.
4. Trace a straight-line stack calculation and reason about separate branch/loop paths using `dis.stack_effect`.
5. Explain exception-handling metadata and identify the instruction associated with a controlled failure.
6. Compare ordinary and adaptive views, identify inline-cache information, and recognize runtime/version dependence.
7. Design a small source-to-disassembly report, validate its output, and distinguish static observations from execution tests and timings.
8. Defend a finding without AI and transfer the evidence into the module's bytecode and runtime profiling lab.

**Learning sequence:** predict → inspect → explain → execute controlled fixtures → modify → test → defend. Detailed frame lifecycle belongs to 27.03; specialization and JIT design to 27.07; monitoring to 27.10; cross-implementation guarantees and optional builds to 27.11–12.

## 2. What bytecode inspection reveals

```text
Python source (human-readable text)
        |
        | tokenizer / parser / compiler (27.01)
        v
code object: instruction bytes + names + constants + metadata
        |                                    |
        | disassembler                       | interpreter execution
        v                                    v
readable listing / Instruction records       frame state + evaluation stack
        |                                    |
        v                                    v
static reasoning, code review                returned objects / effects / errors
                                             |
                                             v
                                   optional adaptive instruction view
```

CPython is a stack-oriented virtual machine: many operations use a stack of temporary object references. Its native interpreter implements those operations. The CPU is not directly executing `LOAD_FAST` as a hardware opcode. Optional native-code generation is separate and covered in 27.07.

| Term | Meaning in this lesson |
|---|---|
| Opcode | Numeric identifier of a VM operation. |
| Mnemonic (`opname`) | Readable operation name, e.g. `LOAD_CONST`. |
| Operand / argument | Encoded parameter selecting a name, constant, count, operation or control-flow distance. |
| Offset | Byte position in the code stream, not a source line or native address. |
| Code object | Compiled program description, not an invocation or a snapshot of all live values. |
| Instruction record | Structured observation of one decoded operation and its metadata. |
| Evaluation stack | Working storage of temporary operands/results for executing a frame. |
| Stack effect | Net change in the count of stack entries for an operation/path. |
| Jump target | A location execution may transfer to rather than following the next operation. |
| Inline cache | Extra storage associated with an operation, used by the interpreter for adaptive execution. |
| Specialization | Selection of a more specific execution path for observed runtime conditions. |
| Disassembly | Readable decoding of instructions; not reconstructed original source. |

Python language semantics specify results such as evaluation order and exception behavior. The exact bytecode, numeric opcode values, cache layout, fused instructions and textual display are CPython implementation choices. Never make application correctness depend on a particular mnemonic or instruction offset. `dis` cannot reveal work happening inside a native library, a remote API, a GPU kernel or the operating system merely by inspecting the caller.

## 3. Environment, safe workflow and evidence

Use a local, owned scratch directory and fresh Python processes. Save each demonstration as its own UTF-8 `.py` file (e.g. `d01.py`); run with the intended interpreter, not a notebook containing hidden state. No dependencies or privileged operations are needed. Set a 10-second timeout in your existing test runner for each supplied small demonstration. If interrupted, stop the activity and investigate instead of raising limits blindly.

```sh
python --version
python -c "import sys, platform; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine()); print(sys.flags.optimize)"
python -I d01.py
```

On Windows use the selected interpreter explicitly (e.g. `py -3.13 -I d01.py` if that interpreter is installed). `-I` reduces interference from user configuration; it is **not a security sandbox**. Run only the trusted, locally authored fixed examples. Do not import unknown modules, pass arbitrary user code to `dis`, invoke unknown properties/callables, deserialize `.pyc` or `marshal` artifacts, or construct executable bytecode. Compilation itself can consume excessive memory/CPU or fail on pathological input. Avoid dumping live process locals, constants containing secrets or confidential source. Use synthetic fixtures; cap sample size and output volume. For a real tool, define trusted input provenance, bounded processing and appropriate isolation; this lesson does not implement a sandbox.

Each D01–D10 output below was captured from a separate CPython 3.13.5 process. Source lines correspond to copying the displayed block into its own file. Exact spacing, line numbers, offsets, specialization and timings can differ elsewhere. Interpret your own result using that interpreter's documentation. Do not replace observations with expected outputs when they disagree.

## 4. First disassembly: source, code object and function

### D01 — Inspect a two-argument function before calling it

Predict what the following code will do for `(2, 3)` and `("a", "b")`. Which instructions represent names, and which actually combine values?

```python
import dis
import types


def add(a, b):
    return a + b


print("Function:")
dis.dis(add, show_offsets=True)
print("Code object:", isinstance(add.__code__, types.CodeType))
print("Locals:", add.__code__.co_varnames)
print("Constants:", add.__code__.co_consts)
print("Same listing:", dis.Bytecode(add).dis() == dis.Bytecode(add.__code__).dis())
assert add(2, 3) == 5
assert add("a", "b") == "ab"
try:
    add(2, "3")
except TypeError:
    print("Mixed types: TypeError")
else:
    raise AssertionError("expected TypeError")
```

**Observed output (3.13.5):**

```text
Function:
  5          0       RESUME                   0

  6          2       LOAD_FAST_LOAD_FAST      1 (a, b)
             4       BINARY_OP                0 (+)
             8       RETURN_VALUE
Code object: True
Locals: ('a', 'b')
Constants: (None,)
Same listing: True
Mixed types: TypeError
```

The definition creates a function that holds a code object and associated runtime context. Inspecting the function does not call its body. The `RESUME` operation is runtime bookkeeping; it is not source-level business logic. A fused local-load operation may load both parameters in one VM operation on 3.13. The addition operation consumes two operands and supplies one result. The return operation transfers that result to the caller. The same compiled operation permits integer addition and string concatenation when the operand types support it; it does not promise that every pair of values can be added.

### 4.1 Reading a listing from left to right

A source-line column identifies a source location where available. With `show_offsets=True`, a separate numeric location column identifies the bytecode offset. The mnemonic is the operation; the number next to it is an encoded operand, often followed by a human-friendly explanation in parentheses. A blank operand means none is displayed. Control-flow labels such as `L1` are presentation names for targets, not Python variables or stable identifiers. Not all operations map neatly to a single source line.

The argument is **not always the actual value**. A constant load can refer to an index in `co_consts`; a name operation can encode an index plus flags. A fused local-load may encode two indices. On the instructional version, inspect the decoded representation rather than reverse-engineering integers by guesswork. An offset gap can reflect cache slots, not an omitted source statement. Do not divide offsets by two and assume you have instruction ordinals; the code stream can contain extra slots and argument prefixes.

### 4.2 Three inputs, different compilation contexts

| Input | What is being inspected | Example |
|---|---|---|
| Python function | Its already compiled function body | `dis.dis(add)` |
| Code object | Compiled code, without supplying live globals or arguments | `dis.dis(add.__code__)` |
| Source string | Newly compiled trusted snippet (expression or statement context chosen by `dis`) | `dis.dis("x + 2")` |

A module code object may contain nested function/class code objects. `dis.dis` can recursively display nested bodies; specify `depth=0` for only the outer code block. `get_instructions` iterates the selected code block, not every nested one. Module-body name lookup is not identical to optimized function-body lookup. A builtin implemented in C does not generally expose Python bytecode to inspect; do not treat missing disassembly as a runtime failure of that builtin.

## 5. The `dis` APIs and structured inspection

### 5.1 Which API to use

| API | Purpose and result | Important options |
|---|---|---|
| `dis.dis(x)` | Writes a human-readable listing; returns `None`. | `file` for output stream, `depth` for recursion, `show_caches`, `adaptive`, `show_offsets` (3.13+). |
| `dis.Bytecode(x)` | Wraps supported code; iterable instruction records; `.dis()` returns listing text. | `first_line` adjusts displayed source line origin; `current_offset` marks an instruction; cache/adaptive/offset options. |
| `dis.get_instructions(x)` | Returns an iterator of structured instruction records. | `first_line`, `adaptive`; on 3.13 `show_caches` is deprecated/no effect. |
| `dis.stack_effect(opcode, oparg=None, *, jump=None)` | Computes net evaluation-stack change for one operation. | Pass the actual operand; use `jump=True/False` for path-specific effects. |
| `dis.Bytecode.from_traceback(tb)` | Produces a view marked at the failure location for a traceback. | Use an owned local failure; avoid keeping frames unnecessarily. |

Choose a text listing for exploration; structured data for software. `file=io.StringIO()` can capture `dis.dis` text for a human report. Do not split formatted output to implement analysis. `first_line` and `current_offset` affect presentation, not code behavior. Unsupported objects may raise `TypeError`, and malformed source may raise `SyntaxError`. Invalid opcode/operand inputs to `stack_effect` can raise `ValueError`; use decoded base instructions. On 3.13 `get_instructions` exposes cache metadata on the operation record rather than yielding cache records. `show_caches=True` on `dis.dis` or `Bytecode.dis()` remains useful for textual inspection. A later patch or minor release may expose additional record properties; inspect capabilities rather than assuming every field exists on your patch.

### D02 — Compare expression and statement contexts; build a structured view

```python
import dis
import io

expression = compile("x + 2", "<expression>", "eval", dont_inherit=True)
statement = compile("total = x + 2", "<statement>", "exec", dont_inherit=True)
print("Expression:")
dis.dis(expression, show_offsets=True)
print("Statement:")
dis.dis(statement, show_offsets=True)
print("Records:")
for i in dis.get_instructions(expression):
    print(i.offset, i.opname, i.opcode, i.arg, i.argrepr)
records = list(dis.Bytecode(expression))
assert records == list(dis.get_instructions(expression))
assert any(i.argval == "x" for i in records)
assert any(i.argval == 2 for i in records)
buffer = io.StringIO()
assert dis.dis(expression, file=buffer) is None
assert buffer.getvalue() == dis.Bytecode(expression).dis()
assert eval(expression, {"x": 3}) == 5  # fixed trusted fixture only
namespace = {"x": 3}
exec(statement, namespace)
assert namespace["total"] == 5
print("Direct source string:")
dis.dis("x + 2", show_offsets=True)
```

**Observed output (3.13.5):**

```text
Expression:
  0          0       RESUME                   0

  1          2       LOAD_NAME                0 (x)
             4       LOAD_CONST               0 (2)
             6       BINARY_OP                0 (+)
            10       RETURN_VALUE
Statement:
  0          0       RESUME                   0

  1          2       LOAD_NAME                0 (x)
             4       LOAD_CONST               0 (2)
             6       BINARY_OP                0 (+)
            10       STORE_NAME               1 (total)
            12       RETURN_CONST             1 (None)
Records:
0 RESUME 149 0 
2 LOAD_NAME 92 0 x
4 LOAD_CONST 83 0 2
6 BINARY_OP 45 0 +
10 RETURN_VALUE 36 None 
Direct source string:
  0          0       RESUME                   0

  1          2       LOAD_NAME                0 (x)
             4       LOAD_CONST               0 (2)
             6       BINARY_OP                0 (+)
            10       RETURN_VALUE
```

The expression returns its result; the statement binds a name and the module-style block returns `None`. The code-object inputs make the mode explicit, so the comparison does not rely on `dis` choosing a compilation mode. `eval` and `exec` above execute only literal instructor-authored fixtures. Neither restricted globals nor successful inspection make arbitrary source safe.

### 5.2 Instruction record fields

| Field | Interpretation / caution |
|---|---|
| `opname`, `opcode` | Human name and numeric identifier; do not persist as cross-version protocol. |
| `arg` | Encoded numeric operand, or `None`. |
| `argval` | Resolved operand where available; can be a constant object, name or target. Not necessarily JSON-serializable. |
| `argrepr` | Diagnostic representation; not a stable machine interface. |
| `offset`, `start_offset` | Operation location and start including argument prefixes on versions exposing the latter. |
| `starts_line`, `line_number` | In 3.13, line-start indicator and associated line (may be unavailable). Earlier versions use a different `starts_line` convention. |
| `label`, `is_jump_target` | Target information where exposed; use `getattr` for optional fields. |
| `positions` | Source span (start/end lines and columns), potentially partial or absent. |
| `cache_info` | Cache metadata where present on 3.13; not a portable schema. |

`co_consts` may contain nested code objects; `co_names` stores names used by certain instructions; `co_varnames` contains local names (including parameters). None is a complete record of every runtime value. Source positions are useful for locating subexpressions; they can be absent and columns are UTF-8 byte offsets rather than necessarily visual display columns. In 3.13.5 optional properties such as `baseopname`, `jump_target` and `end_offset` may be accessed on `Instruction` objects; they are not necessarily entries in the named tuple’s `_fields`. Code objects alone do not retain a complete formatted source file. Do not reconstruct original source from disassembly as if comments, parentheses and formatting were preserved.

## 6. Variable access, attributes and calls

### D03 — Relate local, global, attribute and call operations to a feature transform

```python
import dis
from dataclasses import dataclass

SCALE = 2


@dataclass
class Record:
    value: int


def adjust(record):
    raw = record.value
    scaled = raw * SCALE
    return abs(scaled)


print("Names:", adjust.__code__.co_names)
print("Locals:", adjust.__code__.co_varnames)
dis.dis(adjust, show_offsets=True)
assert adjust(Record(-3)) == 6
assert adjust(Record(0)) == 0
try:
    adjust(object())
except AttributeError:
    print("Missing attribute: AttributeError")
else:
    raise AssertionError("expected AttributeError")
```

**Observed output (3.13.5):**

```text
Names: ('value', 'SCALE', 'abs')
Locals: ('record', 'raw', 'scaled')
 12          0       RESUME                   0

 13          2       LOAD_FAST                0 (record)
             4       LOAD_ATTR                0 (value)
            24       STORE_FAST               1 (raw)

 14         26       LOAD_FAST                1 (raw)
            28       LOAD_GLOBAL              2 (SCALE)
            38       BINARY_OP                5 (*)
            42       STORE_FAST               2 (scaled)

 15         44       LOAD_GLOBAL              5 (abs + NULL)
            54       LOAD_FAST                2 (scaled)
            56       CALL                     1
            64       RETURN_VALUE
Missing attribute: AttributeError
```

Trace `Record(-3)` as follows: read the `record` parameter, get its `value`, store the resulting object under `raw`, load `raw` and the global `SCALE`, multiply and store `scaled`, resolve `abs`, call with one argument, and return 6. Optimized local access typically uses indexed local slots; global lookup searches the function's globals and then builtins according to language rules. Changing `SCALE` later can change results without recompiling the function. Attribute resolution is governed by the object model, which can include descriptors, `__getattribute__` and fallback hooks. An attribute load is not inherently a cheap memory read.

`CALL` is one operation in a listing, but it may lead to many more operations in a callee, invoke native implementation code, allocate objects or raise. In the 3.13 call convention, callable/receiver or an internal NULL marker participate in call setup. NULL is a VM sentinel, not Python `None`. The encoded argument of `LOAD_GLOBAL` can incorporate a call-setup flag; read the decoded name and explanation, not just its number. Keyword calls, bound methods and newer runtime versions can have different call setup. The exact calling mechanism and frame behavior are deferred to 27.03.

### D04 — Diagnose an unbound local and a closure

```python
import dis

rate = 10


def broken():
    result = rate + 1
    rate = 20
    return result


def factory(rate):
    def apply(value):
        return value + rate
    return apply


print("Broken:")
dis.dis(broken, show_offsets=True)
try:
    broken()
except UnboundLocalError:
    print("Read before local binding")
else:
    raise AssertionError("expected UnboundLocalError")
apply = factory(10)
print("Closure free variables:", apply.__code__.co_freevars)
dis.dis(apply, show_offsets=True)
assert apply(2) == 12
```

**Observed output (3.13.5):**

```text
Broken:
  6          0       RESUME                   0

  7          2       LOAD_FAST_CHECK          0 (rate)
             4       LOAD_CONST               1 (1)
             6       BINARY_OP                0 (+)
            10       STORE_FAST               1 (result)

  8         12       LOAD_CONST               2 (20)
            14       STORE_FAST               0 (rate)

  9         16       LOAD_FAST                1 (result)
            18       RETURN_VALUE
Read before local binding
Closure free variables: ('rate',)
  --          0       COPY_FREE_VARS           1

  13          2       RESUME                   0

  14          4       LOAD_FAST                0 (value)
              6       LOAD_DEREF               1 (rate)
              8       BINARY_OP                0 (+)
             12       RETURN_VALUE
```

The compiler classified `rate` as local to `broken` because the body binds it. A read of that local before it is initialized fails, even though a global with that name exists. CPython 3.13 has a checked local-read operation for this situation. In the closure, `rate` comes from an enclosing function; a cell-based read retrieves the captured binding. Do not fix the first bug merely by adding `global` everywhere. Prefer an explicit parameter or a deliberately managed state contract. Bytecode provides evidence of scope classification; the source and tests establish correct design.

## 7. The evaluation stack and stack-effect analysis

A stack is a last-in-first-out working structure. It is distinct from the call stack of active invocations, from local-variable slots, and from the native C stack. CPython can store object references in the evaluation stack; the stack does not represent object sizes or total process memory. The diagram below is a **conceptual trace** of `a + b` on integer inputs, with the rightmost entry at the top.

```text
Before loads:          []
Load a and b:          [2, 3]
Apply addition:        [5]
Return:               []  -> caller receives 5
```

An operation that consumes two stack entries and produces one has net effect `1 - 2 = -1`. A net effect of zero does not mean no work: an operation can replace one item with another or swap entries. A positive effect is not the number of bytes allocated. For a linear path beginning at depth zero, after each instruction `depth_next = depth_current + effect`. Along that path, the maximum depth is the largest running total, but a whole function's bound requires analysis of all reachable paths, including exception edges. For a fused operation loading two locals at once, the effect is +2, even though the listing has one row.

### D05 — Compute and check a straight-line path

```python
import dis


def compute(a, b):
    return a + b


depth = peak = 0
for i in dis.get_instructions(compute, adaptive=False):
    effect = dis.stack_effect(i.opcode, i.arg)
    depth += effect
    peak = max(peak, depth)
    print(i.opname, f"effect={effect:+d}", f"depth={depth}")
    assert depth >= 0
print("Peak:", peak, "co_stacksize:", compute.__code__.co_stacksize)
assert depth == 0
assert peak <= compute.__code__.co_stacksize
assert compute(2, 3) == 5
```

**Observed output (3.13.5):**

```text
RESUME effect=+0 depth=0
LOAD_FAST_LOAD_FAST effect=+2 depth=2
BINARY_OP effect=-1 depth=1
RETURN_VALUE effect=-1 depth=0
Peak: 2 co_stacksize: 2
```

For this simple body, starting at zero and ending at zero gives a useful consistency check. The captured offsets 0, 2, 4 and 8 show four visible operations, but offset 6 is a cache slot. The local loads raise depth from 0 to 2; the addition lowers it to 1; return lowers it to 0. The observed peak of 2 matches the code-object requirement in this specimen. `co_stacksize` is the code object's stack capacity requirement, not a live measurement or a count of all references in memory. Do not require the simple path peak to equal it for arbitrary functions. A branch, loop, suspension, exception handler or variable stack behavior invalidates a naive linear summation. Use base disassembly rather than sending arbitrary specialized opcode numbers to `stack_effect`; a specialized representation is not a generic analysis contract. For jump operations the `jump=None` default gives the larger of the path-specific effects, not necessarily the effect of the path taken.

## 8. Branches, jumps and source-to-control-flow reasoning

### D06 — Read an `if` and validate both paths

```python
import dis


def label(score):
    if score >= 80:
        return "pass"
    return "review"


dis.dis(label, show_offsets=True)
print("Jump observations:")
for i in dis.get_instructions(label):
    if i.opcode in dis.hasjrel or i.opcode in dis.hasjabs:
        print(i.opname, "target:", i.argval,
              "taken:", dis.stack_effect(i.opcode, i.arg, jump=True),
              "fall-through:", dis.stack_effect(i.opcode, i.arg, jump=False))
assert label(80) == "pass"
assert label(79) == "review"
assert label(100) == "pass"
try:
    label("80")
except TypeError:
    print("Invalid score type: TypeError")
else:
    raise AssertionError("expected TypeError")
```

**Observed output (3.13.5):**

```text
  4          0       RESUME                   0

  5          2       LOAD_FAST                0 (score)
             4       LOAD_CONST               1 (80)
             6       COMPARE_OP             188 (bool(>=))
            10       POP_JUMP_IF_FALSE        1 (to L1)

  6         14       RETURN_CONST             2 ('pass')

  7   L1:   16       RETURN_CONST             3 ('review')
Jump observations:
POP_JUMP_IF_FALSE target: 16 taken: -1 fall-through: -1
Invalid score type: TypeError
```

```text
          score >= 80
            /     \
         true      false
          |          |
       'pass'     'review'
          |          |
       return      return
```

A comparison produces a condition (truth testing may involve user code). A conditional jump transfers control according to that condition; otherwise execution proceeds along the fall-through path. In D06, `COMPARE_OP` uses a boolean-producing comparison, followed by `POP_JUMP_IF_FALSE` at offset 10. The jump consumes the condition and either reaches offset 16 (review) or falls through to offset 14 (pass). On 3.13 the conditional pop-jump expects a boolean; the compiler arranges the necessary conversion. In the listing the false path reaches the review return. The compiler can combine loading a constant and returning it into a single instruction in this release. A return terminates the current path; the following displayed operation is not necessarily reached. The program is correct because the tests cover the threshold and invalid type, not because its listing contains a particular comparison or jump.

A **basic block** is a sequence with no entry into its interior or exit before its end under the modeled normal flow. For analysis, mark entry, targets and the operations following branches/terminators; connect blocks using taken/fall-through edges. Exception edges need separate modeling. Logical labels in 3.13 are human aids; numeric target values from records can identify actual offsets for these small fixtures. More complex code may use argument prefixes, caches and additional jump types; a robust CFG builder must account for those. Do not treat this introductory exercise as a general CFG implementation.

## 9. Loops, backward jumps and termination

### D07 — Inspect a bounded accumulator

```python
import dis


def total(values):
    acc = 0
    for value in values:
        acc += value
    return acc


dis.dis(total, show_offsets=True)
for i in dis.get_instructions(total):
    if i.opname == "FOR_ITER":
        print("FOR_ITER: next item effect",
              dis.stack_effect(i.opcode, i.arg, jump=False))
        print("FOR_ITER: exhaustion effect",
              dis.stack_effect(i.opcode, i.arg, jump=True))
assert total([]) == 0
assert total([1, 2, 3]) == 6
assert total([-2, 2]) == 0
assert total(iter([4, 5])) == 9
print("Loop behavior checks passed")
```

**Observed output (3.13.5):**

```text
  4          0       RESUME                   0

  5          2       LOAD_CONST               1 (0)
             4       STORE_FAST               1 (acc)

  6          6       LOAD_FAST                0 (values)
             8       GET_ITER
      L1:   10       FOR_ITER                 7 (to L2)
            14       STORE_FAST               2 (value)

  7         16       LOAD_FAST_LOAD_FAST     18 (acc, value)
            18       BINARY_OP               13 (+=)
            22       STORE_FAST               1 (acc)
            24       JUMP_BACKWARD            9 (to L1)

  6   L2:   28       END_FOR
            30       POP_TOP

  8         32       LOAD_FAST                1 (acc)
            34       RETURN_VALUE
FOR_ITER: next item effect 1
FOR_ITER: exhaustion effect 1
Loop behavior checks passed
```

| Source step | State for `[1, 2, 3]` |
|---|---|
| Initialize accumulator and iterator | `acc=0`; iterator has three items |
| Fetch first item, accumulate | `value=1`, `acc=1` |
| Jump back; fetch second item | `value=2`, `acc=3` |
| Jump back; fetch third item | `value=3`, `acc=6` |
| Exhaust iterator, perform loop cleanup | `acc=6`; no more items |
| Return | `6` |

`GET_ITER` obtains an iterator; `FOR_ITER` handles the next-item or exhaustion path. The body binds the item and updates the accumulator. A backward jump returns control to the iteration point. Cleanup operations at the exit remove loop-related stack state. Exact stack effects of iteration and cleanup changed between releases; use the captured effects for this version, not an older tutorial. In this captured 3.13.5 listing, both `FOR_ITER` effects are +1 in the compiler-level stack model. The displayed exhaustion target at offset 28 has two cleanup operations (`END_FOR` and `POP_TOP`), each removing one entry. The modeled exit therefore changes depth by +1 − 1 − 1 = −1 relative to the single iterator entry. On the successful-item path, `STORE_FAST` removes the new item and the body restores the iterator-only depth at the back edge. The tagged 3.13.5 generic interpreter handler actually removes the exhausted iterator and skips the two cleanup operations; the resulting net effect is the same. The abstract stack-effect model does not mean that an exhausted iterator produces a real extra value. This is why the listing and `stack_effect` are not an exact dynamic execution trace. The stack does not grow without bound simply because the loop executes repeatedly: the ordinary back edge restores the appropriate loop-entry depth. The zero-item case still initializes/obtains the iterator and takes the exhaustion path. A generator may produce values lazily or never terminate; the exercise uses only bounded inputs.

For a list of `n` small fixed-size integers, the function performs `n` additions, giving O(n) time under the unit-cost arithmetic model and O(1) additional working references apart from the input. Large Python integers have magnitude-dependent costs, and custom iterators or `__add__` can perform arbitrary amounts of work. Distinguish the count of static operations from the dynamic number of times a loop executes.

## 10. Exceptions and traceback-guided inspection

Since CPython 3.11, exception handling uses code-object metadata for protected regions and handler targets rather than relying on the older setup-block opcode pattern. A listing can show an exception table; it is not another sequence of opcodes to execute. Entries describe protected instruction ranges, destinations and stack-restoration metadata. A handler can run only when the matching runtime condition occurs; exceptions can also propagate to the caller. "Zero-cost exceptions" is a description of reducing normal-path setup overhead, not a promise that raising exceptions costs nothing.

### D08 — Protected ranges and a real failing instruction

```python
import dis


def divide(n):
    try:
        return 12 // n
    except ZeroDivisionError:
        return None


def fail():
    return 12 // 0


print("Handled exception:")
dis.dis(divide, show_offsets=True)
assert divide(3) == 4
assert divide(0) is None
try:
    divide("3")
except TypeError:
    print("Other exception propagates")
else:
    raise AssertionError("expected TypeError")
try:
    fail()
except ZeroDivisionError as exc:
    print("Traceback-selected code:")
    print(dis.Bytecode.from_traceback(exc.__traceback__).dis())
else:
    raise AssertionError("expected ZeroDivisionError")
```

**Observed output (3.13.5):**

```text
Handled exception:
   4          0       RESUME                   0

   5          2       NOP

   6   L1:    4       LOAD_CONST               1 (12)
              6       LOAD_FAST                0 (n)
              8       BINARY_OP                2 (//)
       L2:   12       RETURN_VALUE

  --   L3:   14       PUSH_EXC_INFO

   7         16       LOAD_GLOBAL              0 (ZeroDivisionError)
             26       CHECK_EXC_MATCH
             28       POP_JUMP_IF_FALSE        3 (to L5)
             32       POP_TOP

   8   L4:   34       POP_EXCEPT
             36       RETURN_CONST             0 (None)

   7   L5:   38       RERAISE                  0

  --   L6:   40       COPY                     3
             42       POP_EXCEPT
             44       RERAISE                  1
ExceptionTable:
  L1 to L2 -> L3 [0]
  L3 to L4 -> L6 [1] lasti
  L5 to L6 -> L6 [1] lasti
Other exception propagates
Traceback-selected code:
 11           RESUME                   0

 12           LOAD_CONST               1 (12)
              LOAD_CONST               2 (0)
          --> BINARY_OP                2 (//)
              RETURN_VALUE
```

In D08 the displayed `L1 to L2 -> L3 [0]` entry associates the protected division region with the handler at offset 14; `[0]` is the restoration depth. The additional entries with `lasti` preserve instruction-location information for cleanup/re-raising. These are implementation-specific metadata, not source-level exception objects. In `divide`, follow the successful division and return first. Then identify the handler target, exception matching and cleanup/re-raise paths. The exception table connects the protected range to the handler even though the ordinary listing falls through to a return. The source catches only `ZeroDivisionError`; invalid operand types propagate. In the failing function the traceback view marks the failing instruction; it does not display every preceding instruction executed or reveal the values on the live evaluation stack. Traceback objects can retain frame references. Keep them local, avoid retaining them in global diagnostic caches, and never expose sensitive locals. Detailed frame mechanics and post-mortem debugging are covered in 27.03 and 27.09.

## 11. Inline caches and the adaptive interpreter

### 11.1 Mental model

Dynamic dispatch handles multiple types. A runtime can observe recurring operand types or stable lookup patterns and use a faster guarded path. It may miss the guard and use more general behavior, and it may adapt later. Inline cache slots store supporting metadata associated with operations. A cache slot is not an independent business action; bytes containing cache data should not be interpreted as arbitrary opcodes. A cache here is distinct from `.pyc` caching, `functools.cache`, a CPU cache or an application key-value cache.

```text
baseline operation (supports general behavior)
            |
       repeated execution
            v
 specialized operation + guard / cache information
            |                     |
     guard succeeds          guard fails
            |                     |
      specific path          general/fallback path
            \____________________/
                     |
              same required semantics
```

This diagram is conceptual. Exact counters, thresholds, cache layouts, guard failures and state transitions depend on interpreter release/build and workload. Specialization is not JIT compilation: a specialized VM operation can still be interpreted. File 07 owns the deeper mechanism and JIT experiments.

### D09 — Inspect cold, warmed and mixed-type behavior

```python
import dis


def add(a, b):
    return a + b


print("Cold adaptive view:")
dis.dis(add, adaptive=True, show_caches=True, show_offsets=True)
for _ in range(2000):
    assert add(2, 3) == 5
print("Warm baseline view:")
dis.dis(add, adaptive=False, show_caches=True, show_offsets=True)
print("Warm adaptive view:")
dis.dis(add, adaptive=True, show_caches=True, show_offsets=True)
print("Operations with cache metadata:", [i.opname for i in
      dis.get_instructions(add) if i.cache_info is not None])
for _ in range(2000):
    assert add("a", "b") == "ab"
print("After string workload:")
dis.dis(add, adaptive=True, show_caches=True, show_offsets=True)
assert add(1, 2) == 3
```

**Observed output (3.13.5):**

```text
Cold adaptive view:
  4          0       RESUME                   0

  5          2       LOAD_FAST_LOAD_FAST      1 (a, b)
             4       BINARY_OP                0 (+)
             6       CACHE                    0 (counter: 17)
             8       RETURN_VALUE
Warm baseline view:
  4          0       RESUME                   0

  5          2       LOAD_FAST_LOAD_FAST      1 (a, b)
             4       BINARY_OP                0 (+)
             6       CACHE                    0 (counter: 0)
             8       RETURN_VALUE
Warm adaptive view:
  4          0       RESUME_CHECK             0

  5          2       LOAD_FAST_LOAD_FAST      1 (a, b)
             4       BINARY_OP_ADD_INT        0 (+)
             6       CACHE                    0 (counter: 832)
             8       RETURN_VALUE
Operations with cache metadata: ['BINARY_OP']
After string workload:
  4          0       RESUME_CHECK             0

  5          2       LOAD_FAST_LOAD_FAST      1 (a, b)
             4       BINARY_OP_ADD_UNICODE    0 (+)
             6       CACHE                    0 (counter: 832)
             8       RETURN_VALUE
```

In the captured experiment, the cold view showed `BINARY_OP`; after the integer workload the adaptive view showed `BINARY_OP_ADD_INT`, and after the string workload `BINARY_OP_ADD_UNICODE`. The baseline view continued to show `BINARY_OP`. This is evidence of a change in this run, not a promise of when or whether adaptation occurs. Compare your baseline, cold adaptive and warm adaptive views. The baseline is the non-adaptive inspection view, not a claim that the interpreter is currently executing exactly those operations. Record changes in the adaptive view and whether cache slots appear. Do not assert a fixed specialization threshold, require a particular specialized mnemonic or assume that warm-up on one type means every later call uses that same path. A different build, instrumentation setting or workload may show no visible change. The only mandatory behavioral assertions here concern results; any specialization finding needs its own observed evidence. The 3.13 structured iterator reports cache metadata without separate cache rows. Avoid raw bytecode manipulation or private quickened-bytecode attributes.

## 12. Cross-version reading and implementation source investigation

| Release | Relevant documented distinction (not a local execution claim) |
|---|---|
| CPython 3.10 | Jump-related argument units changed from byte offsets to instruction offsets. |
| CPython 3.11 | Adaptive inspection and visible cache option introduced; instruction vocabulary and exception handling changed substantially. |
| CPython 3.12 | Jump-distance reference includes the instruction's following cache area; backward jump reasoning requires care. |
| CPython 3.13 | Logical target labels in formatted listings, `show_offsets`, revised structured cache reporting and source-line metadata. |
| CPython 3.14 | Additional source-position and specialized-display CLI options; changes to opcode vocabulary. |

Use the documentation for the exact release series and verify patch-level features locally. Never feed a code object or raw instruction bytes from a different Python release into a decoder and assume correctness. There is no stable cross-implementation bytecode ABI for application code. PyPy and other implementations may use different internals even when source-level behavior agrees.

### 12.1 CLI inspection

For a trusted local file, `python -m dis d06.py` displays its compiled module and nested functions without running the module body. `python -m dis -C -O d06.py` requests cache display and offsets on 3.13. Use `python -m dis -h` to discover supported options before using flags on other versions. The CLI compiles source; it does not measure executed paths. It may print literal values and source identifiers, so do not send confidential files to a public disassembly service.

### 12.2 Guided source-reading task

Read the version-tagged CPython `Python/bytecodes.c` for v3.13.5, specifically the definitions of `LOAD_CONST`, `LOAD_FAST`, `LOAD_FAST_LOAD_FAST` and `_BINARY_OP` / `BINARY_OP`. The instruction definitions are inputs to code-generation tooling for interpreter cases, not the whole evaluation loop. Find the stack-effect notation, identify the inputs and outputs, and compare with D01 and D05. For `LOAD_FAST_LOAD_FAST`, the operand is split to retrieve two local references. For the generic binary operation, the operation selector indexes a runtime operation table; it consumes two operands and produces a result or an error. Do not generalize these definitions to every release or build. Use the tag matching your local runtime if different. You do not need to compile CPython or understand all the C macros; record a short paraphrase and the file/tag for each observed correspondence.

### 12.3 Real interpreter comparison protocol

1. Select two installed actual interpreters (e.g. CPython 3.13 and 3.14). Record full version, implementation, OS, architecture, optimization flags and relevant build choices; use only runtimes from trusted sources.
2. Run D01, D06 and a portable subset of D07 using each executable. For older runtimes remove unsupported display options using a separate, clearly recorded copy; keep source function bodies and semantic tests identical. If an API is not present, record that rather than silently substituting it.
3. Save raw output and errors; compare source behavior before examining instruction differences. Mark a missing runtime `not tested` or `blocked`.
4. Explain a changed mnemonic, offset or label using the documentation for that runtime. Do not expect matching bytecode, cache counters or text formatting.

## 13. Performance: why fewer instructions does not mean faster code

A static listing counts operations represented in a code block, not dynamic dispatches, callee work, object allocations, memory traffic or external latency. One operation can invoke an O(n) native routine; another can operate on a single object. A Python loop may list a fixed number of operations but repeat them thousands of times. Interpreter specialization changes dispatch costs; a different build or type mix can change timings. A smaller listing also need not mean smaller total memory use: code metadata, caches, temporary objects and native allocations matter.

### D10 — Count instructions and independently measure a bounded workload

```python
import dis
import statistics
import timeit


def explicit(values):
    acc = 0
    for value in values:
        acc += value
    return acc


def builtin(values):
    return sum(values)


values = tuple(range(100))
assert explicit(values) == builtin(values) == 4950
assert explicit(()) == builtin(()) == 0
for fn in (explicit, builtin):
    print(fn.__name__, "baseline operations:", len(list(dis.get_instructions(fn))))
    for _ in range(200):
        fn(values)
    samples = timeit.repeat(lambda: fn(values), number=1000, repeat=5)
    us = [seconds / 1000 * 1_000_000 for seconds in samples]
    print("microseconds/call:", [round(x, 3) for x in us])
    print("median:", round(statistics.median(us), 3))
```

**Observed output (3.13.5):**

```text
explicit baseline operations: 15
microseconds/call: [1.707, 1.964, 1.758, 1.639, 1.611]
median: 1.707
builtin baseline operations: 5
microseconds/call: [0.307, 0.312, 0.282, 0.282, 0.3]
median: 0.3
```

These are actual samples from one local process, not a universal benchmark result. Example arithmetic: a batch of 0.002 seconds for 1,000 calls gives `0.002 / 1000 * 1,000,000 = 2` microseconds per call. The two functions agree on the selected integer fixtures; do not claim interchangeability for arbitrary custom values, floating-point rounding or exceptions. `sum` is implemented largely in native code on CPython, so inspecting the wrapper cannot expose all its internal work. `timeit` by default disables cyclic GC during timed runs and includes the small callable wrapper overhead; note this when interpreting results. Warm-up, order effects, OS load and CPU frequency matter. For a production decision, repeat in fresh processes, vary realistic data sizes and types, alternate order, record raw samples and noise, establish semantic equivalence, profile actual hot paths and compare latency/throughput/memory against a predefined budget. Module 21 owns rigorous benchmarking.

### 13.1 Engineering decision guide

| Question | Best first evidence | Why disassembly alone is insufficient |
|---|---|---|
| Why is a name unbound? | Traceback, scope analysis, small `dis` example | Does not show all dynamic bindings. |
| Which code path is possible? | Source + branch targets + tests | Static view does not reveal the actual path frequency. |
| Which line fails? | Traceback and source positions | A code listing alone is not a failure record. |
| Is preprocessing slow? | Profiler and representative timing | Native kernels and I/O may dominate. |
| Is a version migration safe? | Actual target runtime tests | Different bytecode can preserve the contract. |
| Is a plugin safe? | Provenance, explicit registry, security review | Valid bytecode can still be harmful. |

## 14. Guided practical lab — inspect a feature validation function

**Goal:** Build a small developer-side report that correlates baseline instruction offsets and names with source and verifies behavior independently. Use a fixed function you own; no arbitrary input execution, imports or bytecode mutation. This report will be reused in the module project.

### 14.1 Requirements and design

Fixture: a synthetic model score, accepted only if its type is exactly `int` and it is in `[0, 100]`. Return `"accept"` for scores at least 80, otherwise `"review"`. Invalid type raises `TypeError`; out-of-range integer raises `ValueError`. Treat `bool` as invalid because it is not part of this domain's integer input contract. The inspector must return rows containing only offset, mnemonic, decoded argument description and line number. It must neither call the function nor claim to know which path executed. It must inspect only the baseline view. Restrict this classroom inspector to the known fixture; it is not a public API for untrusted functions.

```text
fixed trusted function -> get_instructions -> select fields -> report
          |
          +-> separate behavioral tests -> observed results
```

### 14.2 Guided implementation (save as `guided_report.py`)

```python
import dis
import json


def classify(score):
    if type(score) is not int:
        raise TypeError("integer required")
    if not 0 <= score <= 100:
        raise ValueError("outside score range")
    return "accept" if score >= 80 else "review"


def inspect_fixture():
    return [
        {"offset": i.offset, "opname": i.opname,
         "argrepr": i.argrepr, "line": i.line_number}
        for i in dis.get_instructions(classify, adaptive=False)
    ]


if __name__ == "__main__":
    rows = inspect_fixture()
    print(json.dumps(rows, indent=2))
```

The fixture's interface is separate from inspection. The inspector decodes the function's code; it does not run `classify`. The output includes a diagnostic argument string, not arbitrary live values. Even strings can contain confidential constants; in production apply a redaction policy or omit them. Here all data is synthetic. The script's main guard avoids printing when the test imports it.

### 14.3 Automated behavioral and report tests (save as `test_guided_report.py`)

```python
import dis
import json
import unittest
from unittest.mock import patch
import guided_report as lab


class ReportTests(unittest.TestCase):
    def test_boundaries(self):
        for score, expected in [(0, "review"), (79, "review"),
                                (80, "accept"), (100, "accept")]:
            with self.subTest(score=score):
                self.assertEqual(lab.classify(score), expected)

    def test_invalid_inputs(self):
        for value in (True, "80", 80.0, None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    lab.classify(value)
        for value in (-1, 101):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    lab.classify(value)

    def test_report_matches_actual_instruction_records(self):
        rows = lab.inspect_fixture()
        actual = list(dis.get_instructions(lab.classify, adaptive=False))
        self.assertTrue(rows)
        self.assertEqual(len(rows), len(actual))
        self.assertEqual([r["offset"] for r in rows], [i.offset for i in actual])
        self.assertEqual([r["opname"] for r in rows], [i.opname for i in actual])
        self.assertTrue(all(set(r) == {"offset", "opname", "argrepr", "line"}
                            for r in rows))
        self.assertEqual([r["argrepr"] for r in rows], [i.argrepr for i in actual])
        self.assertEqual([r["line"] for r in rows], [i.line_number for i in actual])
        self.assertEqual(json.loads(json.dumps(rows)), rows)

    def test_inspection_does_not_call_body(self):
        def must_not_run():
            raise AssertionError("fixture body must not run")
        with patch.object(lab, "classify", must_not_run):
            self.assertTrue(lab.inspect_fixture())


if __name__ == "__main__":
    unittest.main()
```

Run these commands from the owned lab directory (do not use isolated mode for local test discovery unless you configure the import path):

```sh
python guided_report.py
python -m unittest -v test_guided_report
```

**Observed test output (3.13.5):**

```text
test_boundaries (test_guided_report.ReportTests.test_boundaries) ... ok
test_inspection_does_not_call_body (test_guided_report.ReportTests.test_inspection_does_not_call_body) ... ok
test_invalid_inputs (test_guided_report.ReportTests.test_invalid_inputs) ... ok
test_report_matches_actual_instruction_records (test_guided_report.ReportTests.test_report_matches_actual_instruction_records) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

The first two test methods use an independent domain oracle, not inferred bytecode. The third checks the reporting adapter against the local standard-library records, not a hard-coded cross-version listing. The fourth uses a sentinel body that would fail if accidentally executed; it tests this specific implementation path, not the security of all possible inspectors. Together they establish intended behavior and report structure within scope. They do not certify a general bytecode analyzer.

### 14.4 Walkthrough and acceptance

- Predict the result of each fixture before running. Describe the type check, range check, threshold and exceptional paths in plain language.
- Run the report; annotate at least six operations with source meaning, including a jump and a call. Identify where short-circuiting can skip a comparison.
- Execute the tests. Temporarily mutate `>= 80` to `> 80` in a scratch copy; show the threshold test fails. Revert, rerun, and record both outcomes. Never weaken the test to accept the mutant.
- Save version/build information and raw output. Explain why the inspector does not need to execute the function, why it is not a sandbox, and why semantic tests are separate from disassembly checks.

## 15. Independent practice (no AI; do not inspect solution code first)

Complete each in a scratch workspace. Write your own implementation and tests. The specifications below intentionally provide contracts and independent expected outcomes, not finished solutions.

### Exercise A — Annotate a feature transform (foundational)

Implement `feature(value, offset)` as `(value + offset) * 2` for integer fixtures. Disassemble it before calling. Annotate loads, arithmetic and return, compute stack effects for the straight-line path, and test `(3, 1) -> 8`, `(0, 0) -> 0`, `(-3, 1) -> -4`. Test a mixed int/string pair raises `TypeError`. Explain why the function may accept other types unless explicitly validated. Verify that your stack trace ends at zero after return and that the peak is within `co_stacksize`; do not claim this for arbitrary functions. Submit annotated output and a dry-run table. Hint: start from the baseline instruction iterator.

### Exercise B — Build a normal-flow branch report (intermediate)

Implement `bucket(n)` returning `"negative"` when `n < 0`, `"zero"` when `n == 0`, otherwise `"positive"`, for integer inputs. Report each normal conditional jump in a **small fixed fixture** with offset, decoded target, taken and fall-through stack effects. Do not infer jump offsets from formatted text. Draw a normal-flow graph with entry, tests and returns. Test `-1`, `0`, `1`, `100`; use `True` only if you document whether it belongs to the contract. You need not build a general CFG tool. Report any instructions you do not support as unsupported. Acceptance: every reported target is an actual destination in the current fixture, branch outcomes match the independent oracle, and no claim about exception paths is made.

### Exercise C — Design a bounded inspection adapter (advanced within scope)

Write a developer-facing report function `inspect_named_fixture(name)` that takes only a string key selecting a trusted local function from an explicit registry you construct. Include exactly `add`, `bucket`, and `total` keys; their implementations are your own earlier exercises and a bounded sum loop. Reject non-string keys with `TypeError` and unknown keys with `KeyError`. Do not resolve names through `getattr` on arbitrary objects, import names, compile input or use `eval`/`exec`. Return a JSON-serializable dictionary with `implementation`, `version`, `fixture`, `instructions`, `count`; each instruction contains `offset` and `opname` only. Use baseline records, cap output at 256 instructions by rejecting oversized fixtures (test an injected trusted fixture in a separate private helper or test-only registry). The limit is on report size, not a guarantee of bounded runtime for arbitrary code. Do not report live operand values. Keep fixture objects fixed, no global mutation during inspection.

| Acceptance case | Expected outcome |
|---|---|
| `add`, `bucket`, `total` | Valid report, nonempty records, count agrees with record count and local iterator. |
| `""`, `"unknown"`, `"__class__"` | `KeyError`; no dynamic lookup. |
| `None`, `42`, `True` | `TypeError`. |
| Trusted synthetic fixture with >256 operations | Explicit documented limit error, no partial success. |
| Fixture with a body that raises if called | Inspection succeeds without executing body. |
| JSON serialization round trip | Same report data; no raw code or frame objects. |
| Mutant discards final instruction | Test catches mismatch with actual record count or sequence. |

For the oversized fixture, construct a local function using a bounded number of repeated simple assignment statements in a scratch source file you author; verify the actual instruction count exceeds the limit, since optimization can remove operations. Do not generate executable source from user input. Document the exception type for the size limit and test it. Do not pass a giant arbitrary program into the inspector. Complexity of a single code-block report is approximately O(m) record traversal and O(m) output storage for `m` decoded operations (excluding varying representation/metadata costs); enforce the selected limit during collection rather than after materializing arbitrarily large output. The trusted small registry is essential.

### Exercise D — Adaptation and compatibility investigation

Repeat D09 on a fresh process with an independently authored multiplication or addition fixture. Run bounded homogeneous and mixed-type sequences; verify correct results separately. Inspect baseline and adaptive representations before/after. If a second interpreter is installed, repeat the portable subset from §12.3. Submit a table of versions, inputs, actual output excerpts, observed changes and limitations. No mandatory specialization, second-runtime availability or speedup claim. If not available, record why. Compare two function bodies with the same intended integer-domain behavior using a small, repeatable timing plan and explain why a static instruction count is not a substitute. Do not benchmark using production inputs or an unbounded loop.

## 16. Troubleshooting and engineering applications

| Symptom | Likely explanation | First diagnostic action |
|---|---|---|
| Listing differs from a book | Different interpreter/version, optimizer or adaptive flags | Record runtime and inspect baseline first. |
| Offset numbers skip | Inline caches or extra operand prefixes | Show caches/offsets; use records. |
| No separate `CACHE` records in 3.13 iterator | Revised structured API | Inspect cache metadata or text view. |
| No visible specialized operations | Build, instrumentation, type patterns or insufficient warm-up | Check capabilities and report observation without forcing a claim. |
| `TypeError` from disassembling `len` | Native callable lacks Python code object | Inspect trusted Python caller; use documented native implementation/profiling. |
| `SyntaxError` from a source string | Input cannot compile in selected context/version | Inspect syntax and mode; do not run unknown code. |
| Incorrect branch target calculated manually | Wrong units, cache area, argument prefix or version | Compare actual resolved metadata, not hand-decoded integers. |
| Negative stack depth from summing listing | Linear analysis crossed incompatible paths | Split into paths; account for exception and loop edges. |
| Performance worsens with fewer rows | Callee work, type dispatch, allocation, I/O or noise | Run representative profile and controlled timings. |

### 16.1 Real-world transfer

- **Software/backend:** investigate an unbound local or unexpected descriptor call in a minimal reproduction; use traceback and contract tests for the fix.
- **Data engineering:** inspect a per-record validation loop to understand where Python-level work is repeated, then profile the actual pipeline before changing it.
- **ML engineering:** distinguish the Python preprocessing wrapper from NumPy/PyTorch native or accelerator work. Bytecode cannot quantify device compute, memory transfers or kernel launches.
- **MLOps/DevOps:** record interpreter and build versions when a deployment differs from CI, and test actual artifacts; do not require bytecode equality after migration.
- **AI agents and Generative AI:** investigate trusted tool-dispatch wrappers and explicit registry functions; use structured configuration, not generated executable bytecode from prompts. Latency and token cost of remote model calls require application/network measurements, not disassembly.
- **AI infrastructure:** correlate hot Python orchestration paths with workload profiles; preserve correctness and portability, and isolate any CPython-only diagnostic code from the domain API.

The practical outputs from this lesson feed `../Projects/01-bytecode-and-runtime-profiling-lab.md` (once generated), and can later support stage projects for log streaming, data quality, plugin-based task execution and production Python applications. Do not duplicate those project implementations here. Stage 2 DSA owns formal algorithmic reasoning: a better asymptotic algorithm often matters more than local instruction changes.

### 16.2 AI-assisted code review and evidence integrity

Ask an AI tool to explain a listing only after producing your own annotation. Provide synthetic output and exact runtime version, never secrets. Challenge claims such as "every instruction takes the same time", "one bytecode equals one CPU instruction", "this opcode always exists", or "no exception means safe". Independently compare its answer to actual `dis` output and release documentation. Reject generated code that parses text where structured APIs exist, executes input, assumes all callables expose code, suppresses exceptions indiscriminately, changes acceptance tests to pass or fabricates cross-version output. Write at least one holdout test before requesting AI feedback; keep its expected result independent of the suggested code. Modify and debug a small fixture without AI and explain every change. A green test run is evidence for its actual assertions only.

## 17. Knowledge assessment

Attempt closed-notes before consulting the short conceptual answer guide. Give a reason, not only a term. For practical tasks, predict before running and preserve raw output.

1. Why can `dis` inspect a function before it has been called?
2. Distinguish bytecode offsets, source lines and native addresses.
3. Why is an encoded operand not always its resolved value?
4. Explain the difference between `dis.dis`, `Bytecode.dis` and `get_instructions`.
5. Why can the same addition bytecode concatenate strings or add integers?
6. Explain the unbound-local failure in D04 and a design-level correction.
7. Explain the net stack effect of a two-input, one-output operation.
8. Why cannot you sum stack effects of all listed operations to get the maximum depth of a branching program?
9. Describe a loop's next-item and exhaustion paths.
10. What is an exception table, and what does a marked traceback listing prove?
11. Distinguish inline cache, `.pyc` cache and specialization.
12. Why might the adaptive listing change without source changes?
13. What changed about structured cache display in CPython 3.13?
14. Why is a smaller static instruction count not sufficient evidence of faster execution?
15. How would you verify a claim that a bytecode change broke an application after a Python upgrade?
16. Why is disassembling an unknown program not a security audit or sandbox?

### Conceptual answer guide (read after attempting)

1. The code object is already compiled; the disassembler decodes it without invoking the body of the trusted function.
2. Bytecode offsets locate operations in the compiled code stream; source lines locate text; native addresses refer to machine-code locations.
3. The operand can encode an index, flags, count or distance; resolved metadata interprets it for that operation.
4. `dis.dis` writes a listing; `Bytecode.dis` returns listing text; the iterator yields structured records.
5. Dynamic dispatch uses actual operand objects and applicable protocols; the compiled operation does not restrict values to integers.
6. The assignment classified the name as local; its earlier read occurs before binding. Prefer an explicit parameter or deliberate state contract.
7. `1 - 2 = -1` stack entries, not bytes.
8. Separate paths have different effects and reachability; exceptions and loops add edges and stack-state rules.
9. Fetch/bind/process and return to the loop head, or branch to cleanup on exhaustion.
10. Metadata associates protected ranges with handler targets and stack restoration. Traceback marks a failure location, not the full execution history.
11. Inline caches are per-operation runtime storage; `.pyc` stores compiled module code; specialization selects guarded execution paths.
12. Runtime observations and guard conditions can alter the adaptive representation.
13. Cache data is attached to instruction records; separate cache rows are no longer yielded by `get_instructions`.
14. Static counts ignore dynamic repetitions, native calls, operand complexity, allocations and external costs.
15. Reproduce the failing semantic contract on both actual interpreters, isolate changes, inspect relevant code, and document verified differences.
16. Compilation/inspection can consume resources and code may be dangerous if executed; safety needs independent provenance, isolation and security controls.

## 18. Completion gate and evidence

Record a local learning log with the exact lesson identifier, interpreter executable/version/implementation/build, OS/architecture, optimization flags, date, command, fixture identity, prediction, actual output, test result, source-reading note, unresolved limitations and any remediation. Remove private paths and secrets before sharing. Keep raw evidence separately from summaries. A missing interpreter row is not a passed compatibility test. The following is a lesson-level check; the module and stage gates remain separate.

| Mandatory criterion | Evidence to supply |
|---|---|
| Source-to-bytecode mental model | Draw and explain the pipeline without notes. |
| API proficiency | Demonstrate three inspection inputs and all three primary APIs. |
| Instruction reasoning | Annotate D01/D03 and independently trace D05. |
| Normal control flow | D06/D07 annotated actual output, zero/boundary cases and Exercise B graph. |
| Error investigation | Explain D04 and D08, demonstrate a negative test. |
| Runtime variation | Cold/warm/mixed observations with stated limits; no fabricated cross-version result. |
| Independent implementation | Exercises A–C, meaningful negative/holdout tests and mutant detection. |
| Engineering judgment | Exercise D plus explanation of performance and portability limitations. |
| Security and evidence integrity | No arbitrary execution, unsafe imports, secret dumps or unverifiable claims. |
| Independent defence | Explain decisions and correct one deliberately introduced bug without AI. |

Suggested rubric: score each criterion 0 (not demonstrated), 1 (with guidance), 2 (independently demonstrated with evidence). Aim for 2 on every mandatory criterion; a total score cannot compensate for a safety, correctness or evidence-integrity failure. Revisit the prerequisite or section, repair the failure, rerun in a fresh process and record the result. Mark learner mastery only after independent assessment, not after reading this file. An unavailable second runtime is an explicitly untested extension, not proof of portability; never waive a required project matrix row without recording the governing policy.

**Next learning file:** `03-frames-call-stack-and-the-evaluation-loop.md`. Carry forward your understanding of code objects, instruction offsets, local/global access, evaluation stack and exception paths. The next lesson will distinguish execution frames, call-stack structure, suspension and the evaluation loop. Do not proceed automatically until the current learning objectives and applicable curriculum gates have been addressed.
