# Module 26 — Practice Questions: Metaprogramming and Dynamic Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**File:** `practice-questions.md` (module root)  
**Position:** Category 27/44 · Module 16/16  
**Baseline:** CPython 3.13, conventional build; standard-library examples; project uses pytest.  
**Purpose:** Closed-notes retrieval, prediction, independent implementation, security review and architectural defense. This is not a replacement for the eleven lesson gates or project acceptance.

## 1. How to use this practice bank

Start with the [module guide](README.md). Complete the numbered lessons in order and consult [the completion gate](completion-gate.md) for required evidence. Work first from memory: write predicted outputs and exception classes before running anything; draw lookup and lifecycle diagrams; record assumptions. Then execute only the fixed synthetic examples in a disposable local workspace with a non-optimized interpreter. Record actual results, explain discrepancies, and repeat failed items with a new fixture. No GPU, paid service, credentials or network access are needed for the examples. Do not inspect real accounts, run submitted source, import arbitrary plugins, or paste private data into an AI tool.

The practice bank is arranged by level, not by a new curriculum sequence. Every numbered lesson has three foundation questions, two intermediate trace exercises, one intermediate debugging exercise, and three advanced tasks (implementation, test design, architecture). Eight integrated tasks combine the competencies. Work through the foundation questions across all lessons, then intermediate, then advanced, returning to the owning lesson when blocked. Suggested additional practice time: 12–20 hours, depending on gaps; this is a planning estimate, not an approved requirement. Do not count the integrated project implementation twice in your study plan.

**Independent work protocol:** Save a first attempt before consulting the answer checkpoints or previous lesson solutions. No AI, copied code or answer guide for the first attempt, independent coding, defect repair or defense. After an attempt, consult the checkpoints at the end of this file, official documentation and your lesson notes for diagnosis. AI may explain a misconception or critique a diff afterwards; record the assistance, inspect the actual changes, and demonstrate a fresh variation unaided. Do not ask AI to implement or solve the assessment. The review report contains execution evidence and should also be held back until predictions are recorded.

### Evidence template (copy for each question)

| Field | Your record |
|---|---|
| Question ID / competency | |
| First attempt and date | |
| Expected output, exception or behavior | |
| Actual observation and exact command | |
| Interpreter / version / build / OS | |
| Reasoning: documented rule vs local observation | |
| Tests and independent expected values | |
| Failure, correction, rerun and limitations | |
| Assistance used after first attempt | |
| Status (Pending / Needs remediation / Evidenced / Blocked) | Pending |

Use `python --version` and the fingerprint diagnostic in the completion gate. For snippets, save each as a separate `.py` file and run `python -W error question.py` from your selected environment; record stdout, stderr and exit status. Some snippets deliberately catch a specific exception; that is an expected observation, not a test failure. Never run an entire Markdown file as Python. For independent implementation, write tests before the final implementation where possible; use `python -W error -m pytest -q` in the approved project environment, and follow the project README for isolation and evidence. Do not replace unavailable dependency or platform checks with invented output. Predictions must not rely on exact traceback wording, memory addresses or timings.

### Navigation and competency map

| Lesson | Original learning file | Competencies | Questions |
|---|---|---|---|
| 26.01 | [01-introspection-with-inspect-and-dir.md](SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) | C01 | Q01.01–Q01.09 |
| 26.02 | [02-getattr-setattr-and-dynamic-attribute-access.md](SC01-Introspection-and-Dynamic-Attributes/02-getattr-setattr-and-dynamic-attribute-access.md) | C02,C03 | Q02.01–Q02.09 |
| 26.03 | [03-parametrized-and-class-based-decorators.md](SC02-Decorators-Class-Factories-and-Registries/03-parametrized-and-class-based-decorators.md) | C04 | Q03.01–Q03.09 |
| 26.04 | [04-class-decorators-and-class-factories.md](SC02-Decorators-Class-Factories-and-Registries/04-class-decorators-and-class-factories.md) | C05 | Q04.01–Q04.09 |
| 26.05 | [05-init-subclass-and-subclass-registries.md](SC02-Decorators-Class-Factories-and-Registries/05-init-subclass-and-subclass-registries.md) | C06 | Q05.01–Q05.09 |
| 26.06 | [06-type-and-dynamic-class-creation.md](SC03-Dynamic-Class-Creation-and-Metaclasses/06-type-and-dynamic-class-creation.md) | C07 | Q06.01–Q06.09 |
| 26.07 | [07-metaclasses.md](SC03-Dynamic-Class-Creation-and-Metaclasses/07-metaclasses.md) | C08 | Q07.01–Q07.09 |
| 26.08 | [08-ast-and-code-generation-basics.md](SC04-AST-Code-Generation-and-Safe-Declarative-Design/08-ast-and-code-generation-basics.md) | C09,C10 | Q08.01–Q08.09 |
| 26.09 | [09-eval-exec-and-their-risks.md](SC04-AST-Code-Generation-and-Safe-Declarative-Design/09-eval-exec-and-their-risks.md) | C11 | Q09.01–Q09.09 |
| 26.10 | [10-designing-declarative-apis-and-mini-dsls.md](SC04-AST-Code-Generation-and-Safe-Declarative-Design/10-designing-declarative-apis-and-mini-dsls.md) | C12,C13 | Q10.01–Q10.09 |
| 26.11 | [11-prefer-explicit-registries-over-unnecessary-metaprogramming.md](SC04-AST-Code-Generation-and-Safe-Declarative-Design/11-prefer-explicit-registries-over-unnecessary-metaprogramming.md) | C14,C15,C17 | Q11.01–Q11.09 |
| Integrated | [Project specification](Projects/01-explicit-registry-and-declarative-api-lab.md) · [Project guide](Projects/README.md) | C01–C17 | I01–I08 |

## 2. Foundation — conceptual understanding and terminology

### 26.01 — Introspection with inspect and dir

**Q01.01 — Concept.** Can getattr or dir have side effects? Distinguish discovery, reading a value, static inspection and authorization; give one local example of each of the first three.

**Q01.02 — Concept.** Explain type, isinstance, issubclass, id, dir and vars. Which answer a type question, which inspect a namespace, and which cannot establish a complete public interface?

**Q01.03 — Concept.** Explain how inspect.signature, Signature.bind, getmembers_static, getsource and iscoroutinefunction answer different questions. What can fail or be misleading when wrappers, built-ins or dynamic definitions are involved?

### 26.02 — Dynamic attribute access

**Q02.01 — Concept.** Explain getattr, setattr, hasattr and delattr, including defaults, missing attributes and how AttributeError is interpreted. What differs from direct dot syntax?

**Q02.02 — Concept.** Draw ordinary instance lookup with data descriptors, instance dictionary, non-data descriptors/class attributes and __getattr__. Explain where __getattribute__ participates and why custom implementations can change the path.

**Q02.03 — Concept.** Explain why property setters may run during setattr, why a bound method is not just the function in a class namespace, and why unrestricted external names are dangerous.

### 26.03 — Parametrized and class-based decorators

**Q03.01 — Concept.** When would a closure decorator suffice instead of a decorator class? Describe configuration, decoration and invocation timing and what state each owns.

**Q03.02 — Concept.** Explain wraps, __wrapped__, reported signature, ParamSpec and TypeVar. Distinguish metadata, static typing and runtime forwarding; none proves the other two.

**Q03.03 — Concept.** Compare synchronous wrappers, async wrappers and generator wrappers. Explain when work actually happens, what happens on exceptions/cancellation, and how shared mutable counters can race.

### 26.04 — Class decorators and class factories

**Q04.01 — Concept.** How do class decorators differ from metaclasses? Explain the point at which a class decorator runs, and the difference between returning the same class and replacing it.

**Q04.02 — Concept.** Contrast a factory returning a class, a factory returning an instance, and a configured ordinary class. Explain identity, shared class state and memory lifetime.

**Q04.03 — Concept.** Explain descriptor __set_name__, metadata collisions, constructor introspection and importability for pickling generated classes. Why is same name not same class?

### 26.05 — Subclass hooks and subclass registries

**Q05.01 — Concept.** What can go wrong with automatic subclass registration? Discuss import order, duplicate identifiers, retained class references and hidden state.

**Q05.02 — Concept.** Explain when __init_subclass__ runs, which class receives cls, and why cooperative super and forwarding of unused keywords matter in multiple inheritance.

**Q05.03 — Concept.** Explain why a failed import or later class decorator can leave earlier registration side effects. Distinguish abstract/intermediate subclasses, explicit opt-in and registry ownership.

### 26.06 — type and dynamic class creation

**Q06.01 — Concept.** Explain one-argument and three-argument type, class objects, class namespaces, bases, MRO and the class/instance relationship.

**Q06.02 — Concept.** Compare class statement, type(name,bases,namespace) and types.new_class. Explain namespace preparation, base resolution, descriptor hooks and when each is appropriate.

**Q06.03 — Concept.** Explain why a function supplied in a namespace binds as a method, why closures can capture changing loop values, and why __module__/__qualname__ metadata alone does not guarantee portable serialization.

### 26.07 — Metaclasses

**Q07.01 — Concept.** Explain objects, classes, metaclasses and type. Distinguish calling a metaclass to construct a class from calling a class to construct an instance.

**Q07.02 — Concept.** Trace metaclass selection, __prepare__, class body, __new__, __set_name__, __init_subclass__, metaclass __init__ and class decorators for an ordinary type-based construction. Explain why __classcell__ must be preserved when present.

**Q07.03 — Concept.** Explain compatible most-derived metaclass selection, multiple inheritance, ABCMeta, metaclass conflicts and inconsistent class MRO. Why can resolving one conflict leave another?

### 26.08 — AST and code generation basics

**Q08.01 — Concept.** Explain tokens, concrete syntax, AST, expression and statement nodes. What information about comments and formatting is lost by AST representation?

**Q08.02 — Concept.** Compare ast.parse modes, ast.dump, ast.walk, NodeVisitor and NodeTransformer. Explain child traversal, replacement/return semantics, Load/Store contexts and source positions.

**Q08.03 — Concept.** Distinguish parsing, AST construction, transformation, unparse, compilation and execution. Explain why parsing can succeed when compilation fails and why neither establishes safety.

### 26.09 — eval, exec and their risks

**Q09.01 — Concept.** Explain eval versus exec, accepted source/code-object inputs, return values and compile modes. Describe namespaces and why expressions can have side effects.

**Q09.02 — Concept.** What changed in Python 3.13 default locals semantics? Explain why explicit dictionaries are preferable in controlled demonstrations; separate language behavior from patch-specific observations.

**Q09.03 — Concept.** Does an AST allowlist alone establish a sandbox? Explain the limitations of empty builtins, ast.literal_eval, JSON parsing and untrusted code isolation without demonstrating escape techniques.

### 26.10 — Declarative APIs and mini DSLs

**Q10.01 — Concept.** Contrast imperative and declarative approaches, internal and external DSLs, structured configuration, schema and operational semantics. When is a direct function call simpler?

**Q10.02 — Concept.** Distinguish syntax validation, semantic validation, authorization, normalization, execution planning and result checks. Which belong before handler invocation?

**Q10.03 — Concept.** Explain versioned grammar, bounded sequence semantics, stable error codes, deterministic operations, compatibility and rollback limitations. Why is a frozen plan not proof of provenance or authorization?

### 26.11 — Prefer explicit registries over unnecessary metaprogramming

**Q11.01 — Concept.** Design an extensible task runner without a metaclass. Describe an explicit composition root, handler contract, duplicate policy, injected snapshot and error behavior.

**Q11.02 — Concept.** Compare callable, class, factory and strategy registries, dependency injection and ownership. Explain lookup failures and why callable/signature checks are limited.

**Q11.03 — Concept.** Compare explicit registration, decorator registration, subclass hooks and metaclasses. Explain import side effects, hidden control flow, testing isolation, typing and security costs.

## 3. Intermediate — predict, trace and diagnose

For each trace: write the exact output and exception type, identify which user code executes, then run it in a fresh process. For the debugging question, produce a minimal reproduction, the root cause, a repair plan and a regression test; do not merely name the bug.

### 26.01 — Introspection with inspect and dir

**Q01.04 — Predict and trace.** Predict the two printed lines and the final counter. Identify which operation invokes user code.

```python
import inspect
class Probe:
    reads = 0
    @property
    def value(self):
        self.reads += 1
        return 7
p = Probe()
print(type(inspect.getattr_static(p, "value")).__name__, p.reads)
print(getattr(p, "value"), p.reads)
```

**Q01.05 — Predict and trace.** Predict the successful argument mapping and the exception type. Explain why binding does not invoke f.

```python
import inspect
def f(x, /, *, scale=2):
    raise AssertionError("must not run")
sig = inspect.signature(f)
bound = sig.bind(3, scale=4)
print(dict(bound.arguments))
try:
    sig.bind(x=3)
except TypeError as exc:
    print(type(exc).__name__)
```

**Q01.06 — Debug and repair.** A report uses inspect.getmembers(obj) and subsequently reads every reported name. A property increments a counter and another raises RuntimeError. Locate the two potential execution points; design a static-first report that records unsupported or unavailable members without silently suppressing internal failures.

### 26.02 — Dynamic attribute access

**Q02.04 — Predict and trace.** Predict all three values. Identify the data and non-data descriptors and the source of each result.

```python
class Item:
    @property
    def priority(self):
        return 4
    def label(self):
        return "method"
x = Item()
x.__dict__["priority"] = 99
x.__dict__["label"] = "instance"
print(x.priority, x.label, x.__dict__["priority"])
```

**Q02.05 — Predict and trace.** Predict the two printed results and explain whether they prove the property is absent.

```python
class Item:
    @property
    def size(self):
        raise AttributeError("internal failure")
x = Item()
print(hasattr(x, "size"))
print(getattr(x, "size", "fallback"))
```

**Q02.06 — Debug and repair.** A custom __getattribute__ reads self.cache inside itself for every lookup. Describe the recursion, select an appropriate base implementation, and preserve descriptor and missing-name behavior. A separate bug catches Exception around getattr; explain why that loses diagnostic information.

### 26.03 — Parametrized and class-based decorators

**Q03.04 — Predict and trace.** Predict the sequence of printed events. Explain which steps run at definition time and which run twice.

```python
from functools import wraps
def tag(prefix):
    print("configure", prefix)
    def decorate(fn):
        print("decorate", fn.__name__)
        @wraps(fn)
        def wrapper(*args, **kwargs):
            print("call", prefix)
            return fn(*args, **kwargs)
        return wrapper
    return decorate
@tag("A")
def scale(x, *, factor=2):
    return x * factor
print(scale(3, factor=4))
print(scale(2))
```

**Q03.05 — Predict and trace.** Predict the two output lines. Why can a callable object need a binding mechanism when stored on a class?

```python
class Wrap:
    def __init__(self, fn):
        self.fn = fn
    def __call__(self, *args, **kwargs):
        return self.fn(*args, **kwargs)
class Service:
    @Wrap
    def run(self, x):
        return x + 1
try:
    print(Service().run(4))
except TypeError as exc:
    print(type(exc).__name__)
print(Service.run(Service(), 4))
```

**Q03.06 — Debug and repair.** A wrapper calls fn(*args) and discards kwargs, catches all errors and returns None, but uses wraps. Diagnose all three defects and explain why inspect.signature alone can still look correct.

### 26.04 — Class decorators and class factories

**Q04.04 — Predict and trace.** Predict the identity and value results; explain why name equality is insufficient.

```python
def make(limit):
    class Validator:
        upper = limit
    return Validator
A = make(4)
B = make(4)
print(A.__name__ == B.__name__, A is B)
print(isinstance(A(), B), A.upper, B.upper)
```

**Q04.05 — Predict and trace.** Predict the event list before and after manual initialization. Why does late assignment differ from class-body declaration?

```python
events = []
class Field:
    def __set_name__(self, owner, name):
        events.append((owner.__name__, name))
class Model:
    first = Field()
late = Field()
Model.second = late
print(events)
late.__set_name__(Model, "second")
print(events)
```

**Q04.06 — Debug and repair.** A decorator silently replaces a class with an unrelated class of the same name; a previously saved reference and a subclass check now disagree. Explain the identity break and propose a decorator that either preserves identity or explicitly documents a replacement contract.

### 26.05 — Subclass hooks and subclass registries

**Q05.04 — Predict and trace.** Predict the event order, including the parent hook and class decorator.

```python
events = []
class Field:
    def __set_name__(self, owner, name):
        events.append("field:" + name)
class Base:
    def __init_subclass__(cls, **kw):
        super().__init_subclass__(**kw)
        events.append("hook:" + cls.__name__)
def decorate(cls):
    events.append("decorator:" + cls.__name__)
    return cls
@decorate
class Child(Base):
    x = Field()
print(events)
```

**Q05.05 — Predict and trace.** Predict the printed result and explain why registry membership does not prove a name was bound successfully.

```python
registry = []
class Base:
    def __init_subclass__(cls, **kw):
        super().__init_subclass__(**kw)
        registry.append(cls.__name__)
def broken(cls):
    raise ValueError("controlled failure")
try:
    @broken
    class Child(Base):
        pass
except ValueError:
    print(registry, "Child" in globals())
```

**Q05.06 — Debug and repair.** Two mixins consume distinct class-header keywords. One does not call super; another forwards its own consumed keyword. Diagnose missing hook execution and the unexpected keyword error; repair in a synthetic fixture and show the actual MRO.

### 26.06 — type and dynamic class creation

**Q06.04 — Predict and trace.** Predict the results and identify the method binding and class identity effects.

```python
def transform(self, value):
    return self.offset + value
A = type("Scaler", (), {"offset": 3, "run": transform})
B = type("Scaler", (), {"offset": 3, "run": transform})
print(A().run(5), A is B)
print(type(A) is type, isinstance(A(), B))
```

**Q06.05 — Predict and trace.** Predict which construction succeeds and the exception class of the other. Explain the role of __mro_entries__.

```python
import types
class Base:
    pass
class Alias:
    def __mro_entries__(self, bases):
        return (Base,)
alias = Alias()
try:
    type("A", (alias,), {})
except TypeError as exc:
    print(type(exc).__name__)
B = types.new_class("B", (alias,))
print(issubclass(B, Base))
```

**Q06.06 — Debug and repair.** A loop creates dynamic methods using a lambda capturing the loop variable; all generated classes return the last value. Diagnose late binding. Also review a namespace that shares one mutable list between instances. Explain ownership and repair both without adding a metaclass.

### 26.07 — Metaclasses

**Q07.04 — Predict and trace.** Predict the event list before and after constructing an instance. Distinguish the two call levels.

```python
events = []
class Meta(type):
    @classmethod
    def __prepare__(mcls, name, bases):
        events.append("prepare")
        return super().__prepare__(name, bases)
    def __new__(mcls, name, bases, ns):
        events.append("meta-new")
        return super().__new__(mcls, name, bases, ns)
    def __init__(cls, name, bases, ns):
        events.append("meta-init")
        super().__init__(name, bases, ns)
    def __call__(cls, *args, **kwargs):
        events.append("meta-call")
        return super().__call__(*args, **kwargs)
class Item(metaclass=Meta):
    events.append("body")
    def __init__(self):
        events.append("instance-init")
print(events)
Item()
print(events)
```

**Q07.05 — Predict and trace.** Predict the first exception type and the final three Boolean results. Explain why Combined works here, not universally.

```python
class M1(type):
    pass
class M2(type):
    pass
class A(metaclass=M1):
    pass
class B(metaclass=M2):
    pass
try:
    class Bad(A, B):
        pass
except TypeError as exc:
    print(type(exc).__name__)
class Combined(M1, M2):
    pass
class Good(A, B, metaclass=Combined):
    pass
print(type(Good) is Combined, issubclass(Good, A), issubclass(Good, B))
```

**Q07.06 — Debug and repair.** A metaclass builds a new namespace containing only public fields. A subclass using zero-argument super now fails during definition. Identify the namespace entry that may have been lost; preserve it and the necessary class metadata. Explain why filtering namespaces is a fragile policy.

### 26.08 — AST and code generation basics

**Q08.04 — Predict and trace.** Predict the node names, the source segment, and the UTF-8 byte offset. Explain why it differs from a character index.

```python
import ast
source = "é = old(2)"
tree = ast.parse(source)
call = tree.body[0].value
print(type(tree).__name__, type(tree.body[0]).__name__, type(call).__name__)
print(ast.get_source_segment(source, call), call.col_offset)
```

**Q08.05 — Predict and trace.** Predict the regenerated source and code object name. Explain location repair and why True should not be replaced.

```python
import ast
class Replace(ast.NodeTransformer):
    def visit_Constant(self, node):
        if type(node.value) is int and node.value == 2:
            return ast.copy_location(ast.Constant(3), node)
        return node
root = ast.parse("(2, True, 20)", mode="eval")
root = ast.fix_missing_locations(Replace().visit(root))
print(ast.unparse(root))
print(compile(root, "<practice>", "eval").co_name)
```

**Q08.06 — Debug and repair.** A visitor overrides visit_Call but never visits children; nested obsolete calls are missing. A transformer constructs fresh nodes without required context or positions. Diagnose each and explain why fix_missing_locations cannot infer every semantic field.

### 26.09 — eval, exec and their risks

**Q09.04 — Predict and trace.** Predict the return values, namespace value and builtins membership. These are fixed developer-authored constants only.

```python
ns = {}
print(eval("2 + 3", ns))
print(exec("value = 5", ns))
print(ns["value"], "__builtins__" in ns)
```

**Q09.05 — Predict and trace.** Predict the two observations on Python 3.13. Explain why code compiled from a fixed expression is not yet executed.

```python
ns = {"x": 6}
code = compile("x * 2", "<trusted>", "eval")
print("__builtins__" in ns)
print(eval(code, ns), "__builtins__" in ns)
```

**Q09.06 — Debug and repair.** A service accepts an expression string, deletes builtins and evaluates it. Review the trust boundary without running any submitted input or constructing escape payloads. Replace the interface design with a bounded operation vocabulary and explicit handler lookup.

### 26.10 — Declarative APIs and mini DSLs

**Q10.04 — Predict and trace.** Predict both results and explain which aspect of the declaration is order-sensitive.

```python
ops = {"double": lambda x: x * 2, "square": lambda x: x * x}
# Trusted fixed data; intentionally not a complete request boundary.
for steps in [("double", "square"), ("square", "double")]:
    result = 3
    for step in steps:
        result = ops[step](result)
    print(result)
```

**Q10.05 — Predict and trace.** Predict the two outputs, then explain why a production decoder must define its duplicate policy.

```python
import json
raw = '{"op":"double","op":"square","value":3}'
print(json.loads(raw)["op"])
print(json.loads(raw, object_pairs_hook=list))
```

**Q10.06 — Debug and repair.** A multi-step executor validates each step only immediately before invocation. A later unknown/unauthorized step arrives after the first handler runs. Diagnose preflight failure, explain why preflight is not rollback, and require result checks between operations.

### 26.11 — Prefer explicit registries over unnecessary metaprogramming

**Q11.04 — Predict and trace.** Predict both lines; distinguish a live mapping proxy from an independent read-only snapshot.

```python
from types import MappingProxyType
builder = {"double": lambda x: x * 2}
live = MappingProxyType(builder)
snapshot = MappingProxyType(dict(builder))
builder["square"] = lambda x: x * x
print(sorted(live), sorted(snapshot))
try:
    snapshot["bad"] = None
except TypeError as exc:
    print(type(exc).__name__)
```

**Q11.05 — Predict and trace.** Predict the outputs. Why does a read-only mapping not guarantee immutable callable state?

```python
from types import MappingProxyType
class Counter:
    def __init__(self):
        self.calls = 0
    def __call__(self, x):
        self.calls += 1
        return x
handler = Counter()
snapshot = MappingProxyType({"metric": handler})
print(snapshot["metric"](4), handler.calls)
print(snapshot["metric"](7), handler.calls)
```

**Q11.06 — Debug and repair.** A registry is a global dict populated by imports. A duplicate overwrites a previous handler; a consumer receives a live proxy and sees later mutations. Refactor the ownership and publication policy. Explain why concurrent registration would need explicit synchronization.

## 4. Advanced — independent coding, testing and architecture

All tasks here require your own code, tests or design artifacts. Each implementation must include a concise contract, assumptions, source layout, expected-value table, actual test logs and known limitations. Use synthetic fixtures only; no complete solutions are provided. A test-design answer must name the fixture, input, expected outcome and observation (state, call count, exception or result). An architecture answer must identify requirements, two or more alternatives, trade-offs, a decision and a reconsideration trigger.

### 26.01 — Introspection with inspect and dir

**Q01.07 — Implement.** Implement an interface reporter for a trusted object: classify declared methods, properties and instance fields; expose only selected names, optionally report signature shapes and record failures. Do not invoke properties in static mode. Use a separate explicitly requested dynamic mode; do not accept arbitrary remote attribute names.

**Q01.08 — Test and verify.** Use a counter property, a custom __dir__, a method with positional-only and keyword-only parameters, a slots-only object and a wrapper. Assert static mode does not increment the property counter, distinguish absent source from unavailable signatures, and verify the original object remains unchanged. Explain the limits of each assertion.

**Q01.09 — Architectural decision.** An ML preprocessing plugin must expose a callable transform. Compare inspect-based diagnostics with a documented protocol plus explicit registration and contract tests. Decide which evidence belongs at startup and which at runtime.

### 26.02 — Dynamic attribute access

**Q02.07 — Implement.** Implement a controlled update for batch_size only: exact int in 1–64, reject unknown/private names, bool, and out-of-range values. Demonstrate a property setter fixture and record pre/post state. Use explicit field selection rather than blindly forwarding supplied names.

**Q02.08 — Test and verify.** Construct tests for 1, 64, 0, 65, True, an int subclass, a non-string name, __class__, _hidden and a property raising AttributeError internally. Assert rejected updates do not change state and do not call a setter; distinguish validation errors from setter failures.

**Q02.09 — Architectural decision.** Compare a delegation wrapper using __getattr__ with explicit typed methods for a model client. Specify error behavior, introspection limitations, and which boundary enforces authorization. Prefer a minimal interface when the supported operations are fixed.

### 26.03 — Parametrized and class-based decorators

**Q03.07 — Implement.** Implement a configurable observation decorator and a callable-class alternative for a trusted pure preprocessing function. Preserve call contract, return value and exceptions; test exactly one invocation and bound methods. Add an async-specific version that awaits completion and propagates cancellation; keep state ownership explicit.

**Q03.08 — Test and verify.** Use positional-only and keyword-only arguments, invalid binding, exception and cancellation fixtures, repeated calls and a bounded thread workload. Compare counter totals to an independently computed oracle; synchronize shared state and avoid timing-only correctness assertions.

**Q03.09 — Architectural decision.** Write an ADR comparing closure, callable class and explicit instrumentation call for preprocessing latency. Address metadata, async semantics, lifetime, overhead and whether the instrumentation itself can mask a failure.

### 26.04 — Class decorators and class factories

**Q04.07 — Implement.** Create two bounded validator types from a trusted factory and a configurable ordinary validator. Both must accept exact integers within inclusive per-instance/type bounds, reject bool and leave configuration unchanged on failure. Add a class metadata decorator with a collision policy.

**Q04.08 — Test and verify.** Compare valid endpoints, reversed bounds, bool and int subclasses, class identity, distinct instance state, metadata collisions and descriptor initialization. Try a local trusted pickle round trip only for your own synthetic data; record failure type and explain process/import constraints without unpickling external input.

**Q04.09 — Architectural decision.** A model serving system generates one class per numeric threshold. Decide if type-level dispatch is necessary; compare a finite set of types with ordinary config, cache lifetime, serialization and worker consistency. State a reconsideration trigger.

### 26.05 — Subclass hooks and subclass registries

**Q05.07 — Implement.** Implement two cooperative hooks and two independently owned local registries. Register only explicitly named concrete extensions, reject duplicates without replacement, and publish a read-only independent snapshot. Compare with explicit startup construction.

**Q05.08 — Test and verify.** Check duplicate preservation, separate roots, omitted opt-in, valid multiple inheritance, unexpected keyword, late decorator failure and stable snapshot. Use a local temporary module if demonstrating partial import; remove only your own temporary state afterwards.

**Q05.09 — Architectural decision.** A service must load a known set of model evaluation plugins in deterministic order. Compare subclass discovery versus explicit composition; specify rollback limitations, import provenance and tests for a missing plugin.

### 26.06 — type and dynamic class creation

**Q06.07 — Implement.** Build a tiny trusted class from a fixed namespace with a bound method and descriptor; compare a static class and types.new_class. Show identities, MRO and hook events. Keep field names developer-controlled and compare against a plain dataclass representation.

**Q06.08 — Test and verify.** Check method result, identity, class versus instance state, descriptor naming, valid inheritance and conflicting MRO. Reject an invalid base in a controlled test. Verify no caller-provided code or import path can enter the factory.

**Q06.09 — Architectural decision.** Design schema descriptors for a small fixed set of ML feature schemas. Compare dynamic types with immutable config records; consider instance construction, memory, tooling, serialization and what warrants the complexity.

### 26.07 — Metaclasses

**Q07.07 — Implement.** Implement a small metaclass that requires concrete handler classes to declare a valid kind identifier. Compare the same declaration rule through __init_subclass__ and explicit registration. Trace the hooks; keep the metaclass outside the production path unless a real class-construction requirement justifies it.

**Q07.08 — Test and verify.** Use valid and missing kind, inherited versus declared kind according to your contract, malformed names, valid methods, descriptor hooks, compatible multiple inheritance and a controlled conflict. Check ABC instantiation separately; validate runtime output independently of declaration.

**Q07.09 — Architectural decision.** A framework needs a prepared namespace that catches duplicate declarations. Decide whether a metaclass is justified versus a factory, class decorator or explicit registry. Explain what each can observe and when; include conflict, typing and maintainability costs.

### 26.08 — AST and code generation basics

**Q08.07 — Implement.** Implement a report-only migration checker over small trusted local source. Detect only specified obsolete call spellings, record source locations, sort results, and document alias/shadowing limits. Separately transform one designated literal in a synthetic expression, compare trees and compile without executing inspected text.

**Q08.08 — Test and verify.** Use nested calls, Unicode, multiline input, non-target literals, bool, malformed source, byte size/node count/depth limits and a source that parses but fails compilation. State that post-parse limits do not bound parsing itself. Verify unchanged structure outside the targeted node.

**Q08.09 — Architectural decision.** A team wants automatic migration of a model API. Compare report-only AST scanning, AST-to-source rewriting and a formatting-preserving tool; define human diff review, scope-analysis limits and regression tests. No untrusted source execution.

### 26.09 — eval, exec and their risks

**Q09.07 — Implement.** Implement a strict decoder for a synthetic single-operation JSON specification with known fields, exact integer types, limits, duplicate-key rejection and explicit operation selection. Separate parser, semantic validation and execution; validate results and avoid raw input in errors.

**Q09.08 — Test and verify.** Use wrong encodings, malformed JSON, duplicate keys, missing/extra fields, bool, out-of-range integers, floats, NaN, unknown operation and size boundaries. A test double must prove no handler calls on invalid requests. Add a trusted handler returning a wrong type to test output validation.

**Q09.09 — Architectural decision.** An agent workflow proposes arbitrary Python expressions for feature computation. Specify a bounded data contract, authorization and trusted handler provenance. Explain what requires separate infrastructure isolation if actual untrusted code execution becomes a requirement.

### 26.10 — Declarative APIs and mini DSLs

**Q10.07 — Implement.** In a separate lesson workspace design a versioned integer feature-transform mini-DSL with at most four sequential operations, exact fields, explicit permission set and immutable normalized plan. Validate every step before execution, recheck at the execution boundary and specify intermediate result limits. Do not change the module project contract.

**Q10.08 — Test and verify.** Check unknown version, extra keys, duplicate keys, empty/oversized sequence, disallowed later step (zero calls), order, invalid intermediate result, handler failure (no further calls), and direct construction of invalid plan. Test a permission change between planning and execution.

**Q10.09 — Architectural decision.** Compare a versioned DSL with typed config and direct functions for a fixed feature pipeline. Define compatibility policy, error stability and extension costs. Explain why adding loops, arbitrary nesting or dynamic imports would exceed this scope.

### 26.11 — Prefer explicit registries over unnecessary metaprogramming

**Q11.07 — Implement.** Implement a small model-evaluation registry with two trusted metric functions and injected independent snapshot. Define label/input and finite result contracts, duplicate rejection, unknown name handling and permission boundary. Compare a subclass variant in a separate workspace with the same behavioral tests.

**Q11.08 — Test and verify.** Use independent builders, duplicate preservation, stable snapshots, write failure, wrong arity, wrong result type/range, unknown/unauthorized names, and spies verifying exactly one selected invocation. Introduce a deliberate duplicate defect in a copy, run unchanged tests and restore it.

**Q11.09 — Architectural decision.** Write an ADR for metric plugin registration in a production ML service. Compare explicit, decorator, subclass and metaclass variants against the same requirements; include import provenance, lifecycle, runtime support, debugging, cost, and reconsideration triggers.

## 5. Integrated practical problems

Complete these after the lesson-specific tasks. Reuse independently authored evidence only if it meets the current acceptance criterion; otherwise create a fresh variation. The original project remains mandatory.

### I01 — Independent inspection incident

**Competencies:** C01–C03. A trusted synthetic training configuration reports a missing attribute while its property actually fails internally. Design static and dynamic diagnostics, repair the cause and implement the exact batch_size update policy. Submit a before/after trace and tests proving rejection leaves state unchanged.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I02 — Lifecycle and interface review

**Competencies:** C04–C06. A decorator loses keyword arguments; a generated class is not identical to another same-named class; a subclass hook registers before a later decorator fails. Construct three separate local fixtures, predict events, repair each under its own contract and defend an explicit alternative. Include a no-AI repair and unchanged regression tests.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I03 — Class-construction policy

**Competencies:** C07–C08. Trace class and instance creation for a trusted class with a descriptor and metaclass. Include a controlled conflict and repair, MRO reasoning and classcell preservation. Compare static class, factory, hook and metaclass; document what requirement would justify a custom namespace.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I04 — Report-only migration and compatibility

**Competencies:** C09–C10. Design an AST migration report for a fixed local source set. Record nested/qualified calls, UTF-8 offsets, false positives and false negatives. Compile only a trusted synthetic transformed tree. Build a compatibility matrix for ast.unparse (3.9+), optimized AST flag (3.13+) and target-specific AST node fields; distinguish documented availability from execution evidence. Do not claim other runtime support without tests.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I05 — Agent tool boundary

**Competencies:** C11–C13. Review a fictional agent that passes raw generated code into eval. Do not execute or construct hostile code. Specify a bounded JSON grammar, permission policy, error contract, complete preflight and result checks. Demonstrate rejection of nonconforming synthetic requests with zero handler invocations; explain resource limits, data vs code and lack of rollback.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I06 — Original module project assessment

**Competencies:** C14–C16. Complete the independent single-operation project using Projects/01-explicit-registry-and-declarative-api-lab.md. Preserve 256 UTF-8 bytes, exactly op/value, double/square, exact int input −100..100 and exact int output −10000..10000. Provide the original M26-A1–A8 evidence, including 402 valid operation/value pairs (2 × 201), duplicate/unknown protection, independent snapshot and ADR. Do not substitute the sequence DSL or metric lab.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I07 — Runtime and performance evidence

**Competencies:** C15,C17. For a fixed trusted workload compare direct calls and explicit registry lookup using repeated timeit samples; specify interpreter, build, OS, workload, warm-up policy, units and all samples. Explain confounding variables, no speed threshold, and why results cannot be generalized. Build a supported-runtime/dependency matrix with documented, executed, not run and blocked labels; record warnings and any missing pytest provisioning, not a fabricated pass.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

### I08 — Independent defense and mutation review

**Competencies:** C16,C17. Select a duplicate-registration or boundary defect in a disposable copy of your independently authored project. Save baseline tests and hashes, introduce only the defect, run unchanged tests, record failure, restore and rerun. Independently extend one approved operation, add negative tests and defend your architecture without AI. Review diffs for test deletion, over-mocking, unsafe imports, dynamic execution and hidden state; submit evidence to completion-gate.md.

**Evidence:** saved first attempt; artifact or ADR; independently specified expected outcomes; actual verification; limitations and unaided explanation.

## 6. Independent assessment and remediation

Use the six dimensions and proposed 15/18 (each dimension at least 2) from the completion gate, not an invented percentage pass for the question bank. The project has its own proposed 85/100 rubric and all eight mandatory acceptance criteria. Neither score overrides security, correctness, compatibility, independent work or missing evidence. For quick formative tracking only, mark each question 0 (no evidence), 1 (guided/partial), 2 (independent normal case), or 3 (independent with edge cases and trade-offs). Do not use a question-bank average to certify readiness. For foundation and trace questions, a correct answer without reasoning is incomplete. For advanced and integrated tasks, require independently produced artifacts and negative tests, not only plausible prose.

| Section | Number | Completion evidence | Status |
|---|---:|---|---|
| Foundation | 33 | Written explanations and examples | Pending |
| Intermediate prediction | 22 | Predicted and actual observations, causal explanation | Pending |
| Intermediate debugging | 11 | Reproduction, diagnosis, correction and regression | Pending |
| Advanced implementation | 11 | Independent code and functional evidence | Pending |
| Advanced testing | 11 | Independent oracles, negative and boundary checks | Pending |
| Advanced architecture | 11 | Alternatives, ADR, trade-offs and trigger | Pending |
| Integrated | 8 | Cross-lesson evidence and project acceptance | Pending |
| **Total** | **107** | Evidence per item; not a certification score | Pending |

### Targeted revision

| Failure pattern | Return to | Reassessment variation |
|---|---|---|
| Incorrect static/dynamic inspection or lookup | 26.01–02 | Change a property to a data descriptor and add a shadowed instance field |
| Incorrect wrapper behavior or lifetime | 26.03 | Add keyword-only arg and a controlled exception or async cancellation |
| Identity, descriptor or subclass side-effect mistake | 26.04–05 | Add independent roots, collision and late decorator failure |
| Dynamic base/namespace or metaclass conflict | 26.06–07 | Change one base and explain revised MRO and hook sequence |
| AST traversal/location/compilation confusion | 26.08 | Add nested calls and Unicode; compare parse and compile outcomes |
| Security claim or input rejection defect | 26.09–10 | Use new malformed structured data; prove zero handler calls |
| Registry ownership, snapshot or result error | 26.11 | Register after publishing; inject wrong result and assert rejection |
| Missing independent or project evidence | Project and completion gate | Fresh bounded task, unchanged tests, actual failure and successful rerun |

Do not edit the original failed prediction to make it appear correct. Record the repair and actual rerun separately. Mark unavailable mandatory evidence Blocked. Review the eight original project acceptance conditions in the project specification, then transfer evidence to the C01–C17 matrix in completion-gate.md. Completion of this question bank is not equivalent to module mastery.

## 7. Answer checkpoints — open only after a saved first attempt

These are concise verification cues and output oracles, not complete solutions to implementation, debugging, testing or architecture tasks. Do not consult them during independent assessment. For trace questions, exact outputs below are for the fixed snippets on the teaching baseline; whitespace and error message text beyond the printed exception class are not assessment requirements. Explain the causal mechanism yourself. For the advanced tasks, the required observable evidence in the task is the acceptance guide; no reference implementation is supplied.

### 26.01 — Post-attempt checkpoints

**Concept cues (Q01.01–03):** Static lookup can avoid ordinary descriptor invocation, but it can return descriptor objects and miss dynamic names. Signature binding checks argument shape, not results, types or safety. Source availability is not universal.

**Q01.04 — Expected stdout**

```text
property 0
7 1
```

**Q01.05 — Expected stdout**

```text
{'x': 3, 'scale': 4}
TypeError
```

### 26.02 — Post-attempt checkpoints

**Concept cues (Q02.01–03):** Under ordinary lookup, a data descriptor wins over an instance dictionary entry; a non-data descriptor can be shadowed. hasattr and getattr defaults can hide internal AttributeError. Exact integer policy rejects bool.

**Q02.04 — Expected stdout**

```text
4 instance 99
```

**Q02.05 — Expected stdout**

```text
False
fallback
```

### 26.03 — Post-attempt checkpoints

**Concept cues (Q03.01–03):** Configuration and application happen at definition time for this pattern; wrapper execution occurs when called. wraps does not forward arguments or implement descriptor binding. An async call creates a coroutine; completion requires awaiting it.

**Q03.04 — Expected stdout**

```text
configure A
decorate scale
call A
12
call A
4
```

**Q03.05 — Expected stdout**

```text
TypeError
5
```

### 26.04 — Post-attempt checkpoints

**Concept cues (Q04.01–03):** Class decorators receive a constructed class. Replacing it can break identity contracts. Late descriptor assignment does not automatically invoke __set_name__; generated classes may not be importable by name.

**Q04.04 — Expected stdout**

```text
True False
False 4 4
```

**Q04.05 — Expected stdout**

```text
[('Model', 'first')]
[('Model', 'first'), ('Model', 'second')]
```

### 26.05 — Post-attempt checkpoints

**Concept cues (Q05.01–03):** Class creation can execute hooks before a decorator or module initialization fails. Cooperative hooks consume their own keywords and forward the others. Automatic registration is a lifecycle decision, not proof of readiness.

**Q05.04 — Expected stdout**

```text
['field:x', 'hook:Child', 'decorator:Child']
```

**Q05.05 — Expected stdout**

```text
['Child'] False
```

### 26.06 — Post-attempt checkpoints

**Concept cues (Q06.01–03):** Class statements and types.new_class resolve bases and prepare namespaces; direct type construction is not equivalent to every class-statement step. Class identity is independent of a repeated class name.

**Q06.04 — Expected stdout**

```text
8 False
True False
```

**Q06.05 — Expected stdout**

```text
TypeError
True
```

### 26.07 — Post-attempt checkpoints

**Concept cues (Q07.01–03):** Metaclass __new__/__init__ participate in class construction; metaclass __call__ normally handles calling the class. type.__new__ initializes descriptors and calls the parent hook before class decorators. A compatible metaclass does not guarantee a compatible MRO.

**Q07.04 — Expected stdout**

```text
['prepare', 'body', 'meta-new', 'meta-init']
['prepare', 'body', 'meta-new', 'meta-init', 'meta-call', 'instance-init']
```

**Q07.05 — Expected stdout**

```text
TypeError
True True True
```

### 26.08 — Post-attempt checkpoints

**Concept cues (Q08.01–03):** Visitors need explicit child traversal when overriding handlers; transformers return nodes/replacements. AST columns are UTF-8 byte offsets. unparse need not preserve formatting. A compiled code object is not an execution or safety certificate.

**Q08.04 — Expected stdout**

```text
Module Assign Call
old(2) 5
```

**Q08.05 — Expected stdout**

```text
(3, True, 20)
<module>
```

### 26.09 — Post-attempt checkpoints

**Concept cues (Q09.01–03):** eval and exec execute code; restricted dictionaries are not security sandboxes. literal_eval is not resource-safe for arbitrary input. Explicit namespaces avoid ambiguity; validate bounded data and use developer-approved handlers instead.

**Q09.04 — Expected stdout**

```text
5
None
5 True
```

**Q09.05 — Expected stdout**

```text
False
12 True
```

### 26.10 — Post-attempt checkpoints

**Concept cues (Q10.01–03):** A declarative specification describes permitted operations, not arbitrary executable instructions. Validate complete plan and authorization before running; intermediate failures stop later steps but do not undo earlier effects.

**Q10.04 — Expected stdout**

```text
36
18
```

**Q10.05 — Expected stdout**

```text
square
[('op', 'double'), ('op', 'square'), ('value', 3)]
```

### 26.11 — Post-attempt checkpoints

**Concept cues (Q11.01–03):** Explicit registration exposes ownership and timing; a copy plus mapping proxy stabilizes membership, not handler internals. Signature checks cannot establish types or results. Choose the least complex design meeting real requirements.

**Q11.04 — Expected stdout**

```text
['double', 'square'] ['double']
TypeError
```

**Q11.05 — Expected stdout**

```text
4 1
7 2
```

## 8. Handoff and next learning boundary

Finish the independent project, practice evidence, and completion gate before progressing as a learner. A documented unavailable mandatory check blocks progression; do not mark it passed just because a topic was read. The next category module is `27-CPython-Internals-and-Runtime-Behaviour/`, beginning with `SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md` in the selected schedule. This file introduces no new bytecode, frame, JIT, allocator, GIL, subinterpreter or monitoring implementation requirements; those belong to Module 27. Consult the parent roadmap for its prerequisites (including Modules 08, 09, 13, 19, 21, 24 and 26 and computer/OS foundations). Formal curriculum freeze and learner mastery are separate decisions.
