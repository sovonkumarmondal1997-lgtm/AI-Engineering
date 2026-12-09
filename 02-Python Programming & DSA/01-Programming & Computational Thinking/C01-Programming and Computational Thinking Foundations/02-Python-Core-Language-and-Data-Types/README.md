# Module 02 — Python Core Language and Data Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`

## 1. Module overview

This module converts the computational-thinking foundation from Module 01 into practical Python programming. You learn to express computations in runnable scripts, select suitable representations, manipulate text and collections, and reason about how values and object references affect correctness. These are prerequisites for reliable control flow, reusable functions, data processing and later AI engineering work.

**Intended exit:** Use objects, types and collections without aliasing or numeric confusion.

The module contains six subcategories, 23 technical lessons, one independent practical project specification and five supporting documents (29 original files including this README). Use this README before study to locate your starting point, during practice to identify the lesson that owns a gap, and after review to assemble completion evidence. The detailed lesson files own their explanations and exercises; this README is the navigation and learning contract summary.

### Learning objectives

By the end of the module, demonstrate that you can:

- Execute Python interactively and as a saved script, identify syntax errors, use meaningful names and collect and display console values.
- Choose between integer, float, complex, Boolean, Decimal and rational representations for appropriate tasks; predict precedence and reason about numerical precision and rounding.
- Manipulate Unicode text through indexing, slicing, formatting and common string methods without confusing presentation with stored values.
- Select lists, tuples, dictionaries and sets according to ordering, duplication, lookup, ownership and membership requirements.
- Predict the consequences of mutation, rebinding, aliasing and shallow versus deep copying; choose value equality or identity appropriately and explain hashability constraints.
- Convert representations deliberately, choose appropriate built-ins and preserve distinctions between missing, empty, zero, false and invalid data.
- Independently design a bounded console program, specify input/output contracts, derive expected values, test normal and boundary cases, diagnose defects and explain your decisions.

## 2. Prerequisites and readiness

The roadmap prerequisite is **M01 IPO and expressions**. Before implementing Module 02 exercises, be able to decompose a small problem, distinguish values from expressions and statements, write an input–process–output model, describe preconditions and postconditions, trace state on paper, and derive expected results before execution. Refer to the [Module 01 overview](../01-Computational-Thinking-and-Program-Design/README.md) and [Module 01 completion gate](../01-Computational-Thinking-and-Program-Design/completion-gate.md).

### Entry diagnostic

On paper, describe the input, process and output of a two-quantity total. Predict an arithmetic expression involving parentheses, explain how a name's value may change across two statements, and write one typical and one boundary test with expected results. Use the applicable Module 01 requirements to evaluate your evidence. If you cannot justify a prediction, revisit its owning lesson before moving on. This diagnostic is not a replacement for the prerequisite gate; time spent reading is not evidence of readiness.

## 3. Complete original module tree

The tree below preserves the original names, order, numbering and directory boundaries. The `Projects/README.md` is distinct from this module-root `README.md`. Learner scratch scripts and review reports are not additional entries in this curriculum tree.

```text
02-Python-Core-Language-and-Data-Types/
├── SC01-Interpreter-Syntax-Variables-and-Console-IO/
│   ├── 01-python-files-interpreter-repl-and-indentation.md
│   ├── 02-comments-naming-keywords-and-reading-syntax-errors.md
│   ├── 03-variables-basic-types-and-none.md
│   └── 04-input-print-and-console-formatting.md
├── SC02-Numeric-Types-Operators-and-Precision/
│   ├── 05-integer-float-complex-bool-and-numeric-representations.md
│   ├── 06-operators-and-precedence.md
│   ├── 07-floating-point-precision-rounding-and-isclose.md
│   └── 08-decimal-fractions-and-choosing-numeric-types.md
├── SC03-Strings-and-Text-Operations/
│   ├── 09-strings-indexing-slicing-and-formatting.md
│   └── 10-string-methods-split-join-strip-and-search.md
├── SC04-Lists-Tuples-and-Sequence-Operations/
│   ├── 11-lists-mutation-copying-and-aliasing.md
│   ├── 12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md
│   ├── 13-tuples-and-unpacking.md
│   └── 14-tuple-methods-starred-unpacking-and-swap.md
├── SC05-Dictionaries-Sets-and-Membership/
│   ├── 15-dictionaries-and-lookups.md
│   ├── 16-dictionary-methods-iteration-get-update-and-missing-keys.md
│   ├── 17-sets-and-unique-values.md
│   └── 18-set-operations-frozenset-and-membership.md
├── SC06-Type-Conversion-Object-Semantics-and-Builtins/
│   ├── 19-type-conversion-and-truthiness.md
│   ├── 20-mutability-and-immutability.md
│   ├── 21-object-identity-is-equality-and-hashability.md
│   ├── 22-builtins-len-sum-min-max-abs-round-and-type.md
│   └── 23-none-sentinels-and-missing-vs-empty-values.md
├── Projects/
│   ├── 01-interactive-expense-and-temperature-calculator.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Python-Core-Language-and-Data-Types.md
```

## 4. Lesson navigation and subcategory purposes

Follow the displayed sequence. The outcome column identifies a capability to practice, not evidence that you have already achieved it. When a lesson previews a later mechanism, first trace the example conceptually and revisit it after the owning module.

### SC01 — Interpreter, Syntax, Variables and Console I/O

Establish a reproducible execution workflow and basic value handling.

| Lesson | Purpose / evidence focus |
|---|---|
| [01 — python files interpreter repl and indentation](SC01-Interpreter-Syntax-Variables-and-Console-IO/01-python-files-interpreter-repl-and-indentation.md) | Run a script and REPL, distinguish execution modes and diagnose indentation. |
| [02 — comments naming keywords and reading syntax errors](SC01-Interpreter-Syntax-Variables-and-Console-IO/02-comments-naming-keywords-and-reading-syntax-errors.md) | Use valid identifiers and intent-focused comments; read syntax diagnostics. |
| [03 — variables basic types and none](SC01-Interpreter-Syntax-Variables-and-Console-IO/03-variables-basic-types-and-none.md) | Bind names to typed objects and distinguish `None` from ordinary values. |
| [04 — input print and console formatting](SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md) | Collect text with `input()` and display labeled results using `print()` and formatting. |

### SC02 — Numeric Types, Operators and Precision

Select numerical representations and compute correctly within their limits.

| Lesson | Purpose / evidence focus |
|---|---|
| [05 — integer float complex bool and numeric representations](SC02-Numeric-Types-Operators-and-Precision/05-integer-float-complex-bool-and-numeric-representations.md) | Choose integer, float, complex and Boolean values; avoid treating Boolean quantities as ordinary numeric input without a policy. |
| [06 — operators and precedence](SC02-Numeric-Types-Operators-and-Precision/06-operators-and-precedence.md) | Predict arithmetic and other operator behavior, precedence and grouping. |
| [07 — floating point precision rounding and isclose](SC02-Numeric-Types-Operators-and-Precision/07-floating-point-precision-rounding-and-isclose.md) | Explain binary approximation; separate formatting from numerical comparison using justified tolerances. |
| [08 — decimal fractions and choosing numeric types](SC02-Numeric-Types-Operators-and-Precision/08-decimal-fractions-and-choosing-numeric-types.md) | Choose Decimal, Fraction or integer minor units when the problem demands a different representation. |

### SC03 — Strings and Text Operations

Represent, inspect, normalize and format text without mutating strings.

| Lesson | Purpose / evidence focus |
|---|---|
| [09 — strings indexing slicing and formatting](SC03-Strings-and-Text-Operations/09-strings-indexing-slicing-and-formatting.md) | Use indexing, slicing and formatting on Unicode strings. |
| [10 — string methods split join strip and search](SC03-Strings-and-Text-Operations/10-string-methods-split-join-strip-and-search.md) | Use split, join, strip and search operations according to their contracts. |

### SC04 — Lists, Tuples and Sequence Operations

Model ordered values and fixed-position records with explicit ownership.

| Lesson | Purpose / evidence focus |
|---|---|
| [11 — lists mutation copying and aliasing](SC04-Lists-Tuples-and-Sequence-Operations/11-lists-mutation-copying-and-aliasing.md) | Create and mutate lists; trace aliases and shallow copies. |
| [12 — list methods nested lists and shallow vs deep copy basics](SC04-Lists-Tuples-and-Sequence-Operations/12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md) | Use list methods, reason about nested lists and choose suitable copying. |
| [13 — tuples and unpacking](SC04-Lists-Tuples-and-Sequence-Operations/13-tuples-and-unpacking.md) | Create tuples, unpack records and recognize mutable members inside immutable containers. |
| [14 — tuple methods starred unpacking and swap](SC04-Lists-Tuples-and-Sequence-Operations/14-tuple-methods-starred-unpacking-and-swap.md) | Use tuple methods, starred unpacking and swapping without losing positional meaning. |

### SC05 — Dictionaries, Sets and Membership

Model key-value records, uniqueness and membership with appropriate data structures.

| Lesson | Purpose / evidence focus |
|---|---|
| [15 — dictionaries and lookups](SC05-Dictionaries-Sets-and-Membership/15-dictionaries-and-lookups.md) | Create and update dictionary records and choose valid keys. |
| [16 — dictionary methods iteration get update and missing keys](SC05-Dictionaries-Sets-and-Membership/16-dictionary-methods-iteration-get-update-and-missing-keys.md) | Use dictionary methods, views, iteration and missing-key policies. |
| [17 — sets and unique values](SC05-Dictionaries-Sets-and-Membership/17-sets-and-unique-values.md) | Create sets, eliminate duplicates intentionally, check membership and avoid order assumptions. |
| [18 — set operations frozenset and membership](SC05-Dictionaries-Sets-and-Membership/18-set-operations-frozenset-and-membership.md) | Apply set algebra, relationship checks and immutable `frozenset` keys. |

### SC06 — Type Conversion, Object Semantics and Built-ins

Combine representation conversion with reference semantics, validation and absence-aware computation.

| Lesson | Purpose / evidence focus |
|---|---|
| [19 — type conversion and truthiness](SC06-Type-Conversion-Object-Semantics-and-Builtins/19-type-conversion-and-truthiness.md) | Convert numeric, string, collection and Boolean representations; distinguish parsing from truth testing. |
| [20 — mutability and immutability](SC06-Type-Conversion-Object-Semantics-and-Builtins/20-mutability-and-immutability.md) | Trace mutation, rebinding, shared references and nested copying. |
| [21 — object identity is equality and hashability](SC06-Type-Conversion-Object-Semantics-and-Builtins/21-object-identity-is-equality-and-hashability.md) | Distinguish `is`, equality, object lifetime, hashing and business identity. |
| [22 — builtins len sum min max abs round and type](SC06-Type-Conversion-Object-Semantics-and-Builtins/22-builtins-len-sum-min-max-abs-round-and-type.md) | Use len, sum, min, max, abs, round and type with empty-input and precision policies. |
| [23 — none sentinels and missing vs empty values](SC06-Type-Conversion-Object-Semantics-and-Builtins/23-none-sentinels-and-missing-vs-empty-values.md) | Use `None` and sentinels to distinguish missing, empty, zero and false values. |

## 5. Required tools and working environment

- Python 3.12 is the instructional baseline. Record the interpreter version you actually use; a compatible newer runtime may support practice but is not evidence of execution under 3.12.
- Use a local terminal, a plain-text editor or IDE, and a learner-owned scratch folder. A REPL is useful for short predictions; save and run `.py` files for reproducible exercises.
- The standard library is sufficient for this module. `decimal`, `fractions`, `math` and `copy` support relevant lessons. External libraries, GPUs, network services, databases and deployment infrastructure are not required.
- Keep the curriculum Markdown files separate from your scripts, test inputs and evidence. Do not overwrite the original learning materials when experimenting.

In the terminal, choose one interpreter command that is available on your system. For example:

```text
python --version
python lesson_experiment.py
```

The second command assumes you have independently created the named script in your current working directory. `python3` or an installed Windows launcher (`py -3.12`) may be appropriate instead; check the actual version using that same command. If no suitable interpreter is available, record execution as blocked and complete the paper predictions first. A Markdown file is not an executable Python script.

Use synthetic bounded inputs. Inspect code before execution, avoid `eval` or `exec` on untrusted text, do not include secrets or real personal records, and use reversible scratch copies for deliberate faults. If a process waits unexpectedly, interrupt only your own run. Do not install unnecessary tools to satisfy this module.

## 6. Recommended learning sequence and evidence

The [module learning roadmap](roadmap-Python-Core-Language-and-Data-Types.md) is the scheduled detailed sequencing resource. Follow M01 IPO and expressions → SC01–SC06 in order → guided examples → independent variations → project → mastery gate. Practice within each lesson before advancing; do not save all practical work for the end.

| Step | Theory requirement | Practical requirement / evidence |
|---|---|---|
| 1. Understand | Explain what the concept is, when to use it, why it matters and its relevant limitations. | Identify an example and a counterexample from the lesson. |
| 2. Predict | Describe the relevant state, type, operation and expected result or failure. | Write a trace and expected outcomes before running the example. |
| 3. Execute | Connect actual behavior to the explanation; identify assumptions. | Run the guided code, including relevant normal and boundary/negative cases. Record environment and observed results. |
| 4. Debug | Locate the first divergence between expected and observed state. | Correct the cause, rerun affected checks, and preserve the original evidence. |
| 5. Transfer | Explain which assumptions change in a new problem. | Complete an independent variation without copying the worked implementation. Record observations and justify mismatches. |
| 6. Review | Defend the selected types, operations, ownership and error/precision policy. | Submit evidence and remediate any unresolved critical gap before claiming completion. |

For every lesson, use its own exercises, input/output contract, acceptance criteria and relevant practical safety limits. Not every lesson requires a full application. An isolated expression, object-reference trace or small script is sufficient when it demonstrates the intended mechanism. Record expected and observed results separately; a known unsupported input is not a successful validation case.

### Evidence organization

Use the approved shared exercise, test, review and evidence templates when available. The following fields are a minimal organizational aid, not a substitute for those templates: lesson or exercise ID, requirement, preconditions, predicted result, actual command and environment, observed result or exception, status, explanation, correction, rerun result and independent variation. Record `not run`, `pass`, `fail`, `unsupported` or `blocked` honestly. Preserve the original expected results unless a documented independent requirement review establishes that the expectation itself was wrong.

Complete your own initial design, implementation, predicted results and independent tasks without generated solutions. After a genuine attempt, use AI only as allowed by the shared learning rules, for example to understand a defect or suggest additional tests. Verify suggestions yourself. Never let AI fabricate evidence, delete failing tests, loosen tolerances to conceal errors or substitute an answer for your independent defense.

## 7. Module-level independent project

Start after completing the 23 technical lessons and the readiness requirements in the brief. The [project index](Projects/README.md) explains navigation, setup, evidence and execution. The [Interactive Expense and Temperature Calculator specification](Projects/01-interactive-expense-and-temperature-calculator.md) controls the implementation and testing requirements. This is a module-level project brief, not a supplied executable repository or completed solution.

| Requirement area | Project summary |
|---|---|
| Core behavior | One bounded console session; two INR expense inputs and two independent temperature inputs (Celsius and Fahrenheit); three labeled results. |
| Money | Exact total using Decimal from text or integer paise, retaining zeros and repeated amounts. |
| Temperature | Both conversion directions, finite raw values within the brief's tolerance, two-place display checked separately. |
| Baseline | Supported-input-only contract with explicitly documented unsupported cases; guarded rejection is optional and must actually satisfy its stated contract. Comprehensive exception handling is deferred. |
| Acceptance | All V01–V15 supported fixtures pass; all N01–N20 unsupported scenarios observed or explicitly blocked with reasons; metamorphic checks and at least two reversible fault experiments with restoration and rerun. |
| Independent transfer | Three-expense variation with at least four valid tests and one documented unsupported case; all four collection/object-semantics investigations in §13.2 of the brief. |
| Evidence | Own script, run guide, design worksheet, trace, test results, restoration evidence, independent variation, technical defense and A01–A10 review. |

For the representative V01 inputs `125`, `250`, `0`, `212`, the expected result lines are:

```text
Total expense (INR): 375.00
Celsius to Fahrenheit (F): 32.00
Fahrenheit to Celsius (C): 100.00
```

This example is an expected output, not a claimed learner execution. Follow the precise input grammar, ranges, output labels, raw-value tolerances and V13/V14 display allowances in the brief. Do not use a set to deduplicate expenses before summation. Collection and object-semantics requirements are assessed through transfer activities rather than forcing them into a simple sequential script. Do not require loops, functions, classes, pytest, CI or infrastructure for the baseline calculator.

## 8. Assessment and completion requirements

Use the [practice questions](practice-questions.md) for mechanism explanations, trace predictions and independently implemented or repaired variations. Construct counterexamples and explain wrong predictions. Derive expected results before running code and do not consult solutions before your own attempt.

The [module completion gate](completion-gate.md) is the intended formal exit mechanism. The category roadmap establishes the following minimum evidence categories; this overview does not invent a competing gate or scoring threshold:

- Correct use of objects, types and collections without aliasing or numeric confusion, demonstrated through independent explanation and execution traces.
- Independently completed project with exact monetary arithmetic, correct temperature conversions and the documented supported/unsupported input policy. Include A01–A10 and all mandatory evidence from the project brief.
- An independent exercise and a fresh changed assumption, supported by expected and observed results and a technical explanation.
- Honest review and remediation: incorrect contracts, untested critical cases or inability to explain behavior prevent exit; revisit the owning lesson and rerun the relevant checks without hiding defects.

Record your actual status rather than marking the module complete because the documents exist. Project acceptance is necessary evidence, not certification of the entire module. The later gate governs the formal decision; if its text is not yet available, record that dependency as pending and do not substitute this README for it.

## 9. Relationships with subsequent modules

| Destination | What Module 02 enables | Boundary |
|---|---|---|
| [M03 — Control Flow and Iteration](../03-Control-Flow-and-Iteration/README.md) | Values, comparisons, truthiness, membership and collection state support conditional logic and bounded loops. | Detailed control flow, iteration tools and loop correctness belong to M03. |
| M04 — Functions, Scope and Functional Programming | Object references, value transformations and mutation awareness support argument contracts and side-effect reasoning. | Function design, scope and functional patterns belong to M04. |
| M05 — Problem Solving, Collections and Algorithmic Habits | Collection selection, lookup behavior and numerical representations support later algorithmic reasoning. | Larger problem-solving patterns and complexity analysis develop there. |
| C02 M06 — Exceptions, Validation and Resource Management | Type-conversion failure and missing-data awareness prepare you for explicit failure-handling contracts. | Robust exception recovery and resource-management patterns are deferred to their owning module. |

In later engineering work these foundations help prevent numeric misrepresentation in metrics and costs, incorrect preprocessing, accidental mutation of data and configuration, and loss of valid zero-valued observations. The module does not certify readiness for production AI systems by itself.

## 10. Supporting document navigation

| Original file | Purpose |
|---|---|
| `README.md` (this file) | Module entry point, prerequisites, original tree, lesson navigation and evidence overview. |
| `completion-gate.md` (linked in §8) | Evidence-based module exit decision and remediation. |
| `practice-questions.md` (linked in §8) | Mechanism, trace and independent variation assessment. |
| `roadmap-Python-Core-Language-and-Data-Types.md` (linked in §6) | Detailed module-specific study sequence and ownership boundaries. |
| `Projects/README.md` (linked in §7) | Project prerequisites, setup, run instructions and evidence navigation. |
| `Projects/01-interactive-expense-and-temperature-calculator.md` (linked in §7) | Controlling independent calculator project specification. |

Place this README at the original module root; all links are relative to that location. Some linked documents may still be scheduled or unavailable in a partial checkout. Do not invent their contents or treat a link in the inventory as proof of a completed artifact. Follow the current approved sequence, verify the actual completion requirements when available and proceed to the next curriculum module only after the applicable gate is satisfied.
