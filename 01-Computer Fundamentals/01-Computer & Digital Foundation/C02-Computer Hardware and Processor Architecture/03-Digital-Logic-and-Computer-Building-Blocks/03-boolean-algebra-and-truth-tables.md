# 03 — Boolean Algebra and Truth Tables

**Version:** 1.0  
**Level:** Beginner — Stage 0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `03-boolean-algebra-and-truth-tables.md`

**Previous:** [02-transistors-as-switches-and-cmos-intuition.md](02-transistors-as-switches-and-cmos-intuition.md)  
**Next:** [04-and-or-not-xor-nand-and-nor-gates.md](04-and-or-not-xor-nand-and-nor-gates.md)

## 1. Introduction: turning a decision into a computation

Suppose a device should produce an output of 1 only when two conditions are satisfied. One condition describes whether permission has been granted; the other describes whether the device is ready. How can an engineer express that requirement precisely enough to design a circuit and test every possible input?

Boolean algebra provides a mathematical language for reasoning about such conditions. Instead of working with arbitrary numbers, this lesson uses two possible values: 0 and 1. A truth table makes the behavior of a logical rule explicit by listing every possible combination of its inputs and the corresponding result.

In topic 01, you learned that valid physical signal ranges can represent bits. In topic 02, you learned how complementary transistor networks can realize an inverter and a NAND function. Here we move up one abstraction layer: we specify *what logical result should be produced*, without yet deciding which physical circuit implements it.

```text
Physical signal levels (topic 01)
              |
              v
Transistor switch networks (topic 02)
              |
              v
Boolean function and truth table (this topic)
              |
              v
Interconnected logic gates (topic 04)
```

This is a conceptual learning progression, not a circuit schematic. The arrows indicate the relationship between layers of explanation.

Boolean reasoning matters because a circuit designer must know what an output is supposed to be before judging whether the circuit is correct. The same principle appears in software requirements, filtering rules and engineering tests: express the behavior, predict results independently, implement the rule, and compare implementation with specification.

## 2. Prerequisites, outcomes and learning depth

### 2.1 Entry check

You should have independently completed the preceding topics and the relevant readiness work described in the [module README](README.md). Before continuing, answer these questions without looking at the key.

1. What are the two possible values of one bit?
2. How many different patterns can two independent bits represent? List them.
3. How many patterns can three independent bits represent?
4. What does an inverter do to a valid logic input of 0 and of 1?
5. Is a logical 1 necessarily a voltage of exactly 1 volt?
6. What is the difference between a predicted output and an observed simulation result?

<details>
<summary>Entry-check answers — open after attempting</summary>

1. 0 and 1.
2. Four: `00`, `01`, `10`, `11`.
3. Eight.
4. 0 becomes 1; 1 becomes 0.
5. No. The physical interpretation depends on the logic-level contract.
6. A prediction is derived before observation; an observed result comes from an actual run under documented conditions.

</details>

If any answer is unclear, revisit Module 02 or topics 01–02 as appropriate. Use the established scale: 0 = cannot do/explain; 1 = with guidance; 2 = independently with explanation. Do not advance past an unmet dependency.

### 2.2 Learning objectives

By the end of this lesson you should be able to independently:

- Define Boolean variables, constants, expressions and functions.
- Distinguish NOT, AND, inclusive OR and two-input XOR, and interpret their symbols.
- Enumerate all input combinations of two or three independent binary variables.
- Evaluate nested expressions using intermediate values and explicit parentheses.
- Construct complete truth tables from expressions and plain-language specifications.
- Apply the required Boolean algebra identities and verify equivalent functions.
- Demonstrate both De Morgan identities with complete truth tables.
- Construct a sum-of-products expression from the true rows of a small truth table.
- Simplify a simple Boolean expression and justify every transformation.
- Prepare a gate-ready functional specification and independent test oracle for topic 04.

### 2.3 Depth and boundaries

| Depth | Study requirement |
|---|---|
| M — master | Two-valued reasoning, four operators, enumeration, all listed laws, equivalence, small sum-of-products derivations, simple simplification |
| I — introductory | Reading expressions from alternative notation, product terms, gate-ready mappings, complexity of exhaustive testing |
| D — deferred | Large minimization problems, Karnaugh maps beyond optional intuition, formal equivalence tools, HDL, physical timing and transistor-level optimization |

No programming language, calculus, electrical experiment, paid tool or hardware board is required. Perform the current lesson primarily by hand. Actual gate construction for the three-input rule follows in topic 04; do not mark that practical activity as completed merely because you derived the expected table here.

## 3. Boolean foundations (M)

### 3.1 Boolean values and variables

A Boolean value is either false or true. In this module we encode false as 0 and true as 1. A Boolean variable is a name for a value that can take either of those two states.

For example, `A` may represent whether a request is present. The statement `A = 1` means a request is present under that explicitly defined convention. It does not mean that A is a physical voltage of one volt or a count of one request.

A Boolean constant is a fixed 0 or 1. An input variable is provided to a function. An output variable names the function's result. An operand is a value on which an operation acts. A Boolean expression combines variables, constants and logical operations; a Boolean function assigns exactly one Boolean result to each allowed input combination.

An interface should define what each variable means, including whether a 1 indicates assertion or deassertion. This lesson assumes positive logic and valid binary inputs. If a real input is invalid, or a simulator displays an unresolved value, the ordinary two-valued truth table alone cannot tell you the physical behavior. Record that condition separately instead of silently interpreting it as 0.

### 3.2 Notation

| Symbol | Meaning | Example |
|---|---|---|
| `0`, `1` | Boolean false and true | `A=1` |
| `¬` | NOT; logical negation | `¬A` |
| `∧` | AND; conjunction | `A∧B` |
| `∨` | Inclusive OR; disjunction | `A∨B` |
| `⊕` | XOR; exclusive OR for two inputs | `A⊕B` |
| `( )` | Group an expression | `¬(A∧B)` |
| `=` | Defines a result or states equality, depending on context | `Y=A∧B` |
| `2^n` | Two raised to the power n | `2^3=8` |

Other books may represent NOT by an overbar or a prime, AND by a dot or juxtaposition, and OR by a plus sign. For example, a Boolean-algebra text may write `AB + A'B`. In that particular notation, it means `(A∧B)∨(¬A∧B)`, not ordinary addition or multiplication. In this module we use the explicit symbols above and reserve `+` for arithmetic. Do not mix conventions within an equation.

Use parentheses around compound operands, particularly when mixing XOR with other operations. For a negated group, evaluate the grouped expression first and then invert its result. There is no need to memorize a complete operator-precedence hierarchy if you state grouping clearly.

### 3.3 Logical versus arithmetic operations

The same digits can have different interpretations. Ordinary arithmetic gives `1+1=2`. In binary arithmetic this is written `1+1=10₂`. Logical OR gives `1∨1=1`, whereas two-input XOR gives `1⊕1=0`.

The operators specify the rule. Never replace a Boolean OR by ordinary addition simply because another book uses the same printed character for both. In topic 07 you will learn how logical operations can implement binary addition with separate sum and carry outputs.

## 4. The four fundamental operations (M)

### 4.1 NOT — negate one input

NOT reverses the truth value of its operand. It has one input, so it is called a unary operation.

| A | ¬A |
|---|---|
| 0 | 1 |
| 1 | 0 |

Example: if `A=1` means a request is present, `¬A=1` means a request is absent. This is an abstract rule, not a claim that an electrical signal is always valid.

### 4.2 AND — require both inputs

AND returns 1 only when both of its two operands are 1. For instance, if A means a file exists and B means a simulated read operation is enabled, `A∧B` is 1 only when both conditions hold. The example is a Boolean model, not a complete file-access security policy.

### 4.3 OR — require at least one input

Inclusive OR returns 1 when at least one of its operands is 1, including when both are 1. A notification rule may be true when either of two independent status conditions holds. If both hold, the result remains true.

### 4.4 XOR — require exactly one of two inputs

For two inputs, XOR returns 1 when the inputs differ. It returns 0 when both inputs are equal. It is useful for comparing two bits and will later form part of the binary-adder sum logic.

| A | B | A∧B | A∨B | A⊕B |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

The difference between OR and XOR is the `11` row. For two inputs, `A⊕B=1` if and only if exactly one is 1. Do not generalize this wording to chained XOR of three or more bits: repeated XOR returns 1 for an odd number of 1s. Multi-input parity is not required for this lesson.

### 4.5 Worked expression evaluation

Evaluate `Y=(¬A∧B)∨C` when A=1, B=1 and C=0.

1. `¬A=¬1=0`.
2. `¬A∧B=0∧1=0`.
3. `Y=0∨0=0`.

Now change only C to 1. The intermediate AND remains 0, but `Y=0∨1=1`. This exercise isolates the effect of a changed input.

## 5. Truth tables: enumerate, evaluate, verify (M)

### 5.1 Why a table is complete

Each of n independent binary inputs has two possible values. The number of assignments is the product of two possibilities for every input, giving `2^n`. This counts input assignments, not output values or clock cycles.

| Independent inputs (n) | Input assignments (2^n) |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |

For this lesson every combination is included. In later designs, input protocols may restrict which assignments are legal; explicitly state such a restriction rather than deleting inconvenient rows. If there are multiple outputs, the same set of input rows may have more than one output column.

### 5.2 Enumerating three independent inputs

Use ascending binary order with A as the leftmost column, B in the middle, C as the rightmost. A stays constant for four rows at a time, B for two, and C alternates every row. The order is a systematic writing convention, not an execution sequence.

| Row label ABC | A | B | C |
|---|---|---|---|
| 000 | 0 | 0 | 0 |
| 001 | 0 | 0 | 1 |
| 010 | 0 | 1 | 0 |
| 011 | 0 | 1 | 1 |
| 100 | 1 | 0 | 0 |
| 101 | 1 | 0 | 1 |
| 110 | 1 | 1 | 0 |
| 111 | 1 | 1 | 1 |

Always check the first and last combinations, row count, uniqueness and the declared input order. Row label `010` means A=0, B=1, C=0. It is not an output or a time instant.

### 5.3 Worked roadmap example: a three-condition decision

Define the variables:

- A = permission (1 means granted).
- B = ready (1 means ready).
- E = emergency stop (1 means asserted).
- F = the abstract decision (1 means the logical rule is satisfied).

The requirement is that permission and readiness must both be true and the emergency-stop condition must be false.

`F=(A ∧ B) ∧ ¬E`

**Safety boundary:** This is a classroom Boolean example, not an actual emergency-stop controller or a safety-rated design. No connection to real equipment is permitted. Real safety systems require additional engineering, fault handling and validation beyond this module.

Define intermediate results `T=A∧B` and `U=¬E`. Then `F=T∧U`. The names T and U are convenient labels for intermediate logical values, not storage registers.

```text
A -----> +--------+
         | AND1   |---- T ----> +--------+
B -----> |        |             | AND2   |---- F
         +--------+        +--> |        |
                           |    +--------+
E -----> [NOT1] ---- U ----+
```

Each input line terminates at a distinct input port. The first AND consumes A and B, the second consumes T and U. An explicit implementation-independent port list is:

| Block | Inputs | Output |
|---|---|---|
| AND1 | A, B | T |
| NOT1 | E | U |
| AND2 | T, U | F |

This is a functional mapping, not a standardized circuit schematic or a simulated result. Topic 04 will implement it using gates.

For A=1, B=1, E=0:

- T=1∧1=1.
- U=¬0=1.
- F=1∧1=1.

For A=1, B=1, E=1:

- T=1∧1=1.
- U=¬1=0.
- F=1∧0=0.

Complete truth table (same input order and expected values as the module roadmap):

| A | B | E | T | U | F |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |

An independent check uses the original English rule: the only true row is `110` in ABE order. This does not require reusing the intermediate column calculations. Both methods agree.

### 5.4 Why a truth table is not a timing diagram

A truth table describes the required logical output for each valid combination. It does not specify how long a physical circuit takes to settle, whether an output glitches during transitions, or what happens under a violated voltage or timing contract. Neither the row count nor the row order is a clock frequency. In topic 05 you will distinguish combinational functions from systems with stored state; in topic 10 you will study timing more explicitly.

## 6. Boolean algebra laws (M)

An identity is an equality that holds for all values of its variables within the stated domain. These laws allow an engineer to rewrite a function without changing its specified behavior. The table below uses the two-valued domain and the operators defined in Section 3.

| Law | AND-related or first form | OR-related or second form |
|---|---|---|
| Identity | `A∧1=A` | `A∨0=A` |
| Domination | `A∧0=0` | `A∨1=1` |
| Idempotence | `A∧A=A` | `A∨A=A` |
| Complement | `A∧¬A=0` | `A∨¬A=1` |
| Double negation | `¬(¬A)=A` | — |
| Commutative | `A∧B=B∧A` | `A∨B=B∨A` |
| Associative | `(A∧B)∧C=A∧(B∧C)` | `(A∨B)∨C=A∨(B∨C)` |
| Distributive | `A∧(B∨C)=(A∧B)∨(A∧C)` | `A∨(B∧C)=(A∨B)∧(A∨C)` |
| Absorption | `A∧(A∨B)=A` | `A∨(A∧B)=A` |
| De Morgan | `¬(A∧B)=¬A∨¬B` | `¬(A∨B)=¬A∧¬B` |

### 6.1 Understanding each law rather than memorizing it

**Identity:** AND with a true value adds no restriction. OR with a false value adds no alternative. If A=0, `0∧1=0` and `0∨0=0`; if A=1, both expressions are 1.

**Domination:** a required condition that is always false forces an AND to 0. An alternative that is always true forces an OR to 1. Do not confuse identity with domination.

**Idempotence:** repeating the same condition does not change an AND or OR decision. `1∨1` remains 1. This law does not apply to XOR: `A⊕A=0`.

**Complement:** a Boolean variable and its negation cannot both be true and cannot both be false. Thus their AND is always 0 and their OR always 1.

**Double negation:** reversing a truth value twice gives the original value. This can eliminate redundant inversions in a mathematical expression.

**Commutative:** swapping the two operands of an AND or OR does not change the logical result. It does not establish that two physical pins have identical timing or loading behavior.

**Associative:** changing the grouping of three operands of the same AND or OR operation does not change the Boolean result. This is not permission to regroup mixed AND/OR/XOR expressions arbitrarily.

**Distributive:** the first law expresses how a required condition can be combined with each alternative individually. The second is the dual Boolean law; unlike ordinary arithmetic, OR also distributes over AND in this domain. Example with A=0, B=1, C=0: `0∨(1∧0)=0` and `(0∨1)∧(0∨0)=1∧0=0`.

**Absorption:** if A alone makes an OR true, requiring A and B as an additional alternative cannot change the outcome. Conversely, when A is required in an AND, the expression A∨B is already true whenever A is true.

**De Morgan:** negation of a compound AND or OR can be moved to the individual operands by exchanging the operator. Section 7 derives and verifies both forms.

### 6.2 Checking unary identities exhaustively

| A | A∧1 | A∨0 | A∧0 | A∨1 | A∧A | A∨A | A∧¬A | A∨¬A | ¬(¬A) |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |

Each column can be compared directly with the corresponding expected A, 0 or 1. This is exhaustive because A has only two possible values.

### 6.3 Proving a three-variable identity with a truth table

Check `A∧(B∨C)=(A∧B)∨(A∧C)`.

| A | B | C | B∨C | A∧(B∨C) | A∧B | A∧C | (A∧B)∨(A∧C) |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Compare the fifth and eighth columns. They agree for all eight valid combinations, so the identity holds in the two-valued model. One matching row alone would not prove equivalence. Conversely, a single valid counterexample would disprove equivalence.

Practice: construct similar tables for the second distributive law and both associative laws, then compare the output columns. For the commutative and absorption laws, use four rows rather than eight.

## 7. De Morgan's laws (M)

### 7.1 NOT of AND

`¬(A∧B)=¬A∨¬B`

In words, it is not the case that both A and B are true if and only if at least one of them is false. The left side negates the result of an AND. The right side negates each operand and ORs the resulting values.

### 7.2 NOT of OR

`¬(A∨B)=¬A∧¬B`

It is not the case that at least one of A or B is true if and only if both are false. The left side negates the OR output; the right side requires both negated operands.

### 7.3 Complete verification of both identities

| A | B | ¬A | ¬B | ¬(A∧B) | ¬A∨¬B | ¬(A∨B) | ¬A∧¬B |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

The fifth and sixth columns match, as do the seventh and eighth. The table is a proof for two independent binary variables, not empirical measurement.

For example, let A=1 and B=0. On the first left-hand side, `A∧B=0`, so its negation is 1. On its right-hand side, `¬A=0` and `¬B=1`, so `0∨1=1`. Repeat for the second law: `A∨B=1`, so the left side is 0; `0∧1=0` on the right.

### 7.4 Nested example and common error

Simplify `¬(A∧(B∨C))`:

1. Apply the first law to the outer AND: `¬A∨¬(B∨C)`.
2. Apply the second law to the remaining negated OR: `¬A∨(¬B∧¬C)`.

Notice that negation must reach both operands at each step and the operator must change. An incorrect transformation is `¬(A∧B)=¬A∧¬B`. With A=1, B=0, the left side is 1 while the proposed right side is 0; one counterexample disproves it.

The NAND and NOR functions studied through CMOS intuition in topic 02 are precisely negated AND and OR functions. De Morgan identities therefore provide a bridge from mathematical rewriting to alternative gate arrangements. Topic 04 will explain those arrangements explicitly.

## 8. Deriving a function from a truth table (M)

### 8.1 From specification to sum-of-products

A product term is a group of Boolean conditions combined using AND. The sum-of-products (SOP) form combines one or more of those terms using OR. Here the words product and sum are conventional logical terminology; no arithmetic multiplication or addition is being performed.

A literal is a variable or its negation, such as A or ¬A. A full product term for a row includes every input variable exactly once, either negated or unnegated. It is true on exactly that row. Such a row-specific term is often called a minterm.

To derive an expression from a complete two-valued truth table:

1. Identify every row whose required output is 1.
2. For each such row, write one term containing all input variables. Use the variable itself when its row value is 1; use its negation when its row value is 0.
3. AND the literals inside each term.
4. OR the terms together.
5. Independently evaluate the resulting expression on *all* input rows, including the false rows.

Why does this work? A term can be true only when all its literals match the row that created it. OR then makes the result true for any of the selected rows and false everywhere else. If no row is true, the function is the constant 0. If every row is true, it is the constant 1 (the full SOP would also evaluate to 1 on every row).

### 8.2 Worked example: deriving XOR from its true rows

Suppose the desired output Y is 1 for AB=`01` and `10` only.

- Row `01`: A must be 0, so use ¬A; B must be 1, so use B. The term is `¬A∧B`.
- Row `10`: A must be 1, so use A; B must be 0, so use ¬B. The term is `A∧¬B`.
- Combine the alternatives: `Y=(¬A∧B)∨(A∧¬B)`.

| A | B | ¬A∧B | A∧¬B | SOP output | A⊕B |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |

The last two columns match for all four inputs, proving `Y=A⊕B`. This equivalence does not depend on a particular transistor arrangement or gate library.

### 8.3 Worked example: three-variable SOP

A requirement defines an output H that is true only for ABC=`001`, `010`, and `110`. Construct the three product terms:

- `001` → `¬A∧¬B∧C`.
- `010` → `¬A∧B∧¬C`.
- `110` → `A∧B∧¬C`.

Therefore `H=(¬A∧¬B∧C)∨(¬A∧B∧¬C)∨(A∧B∧¬C)`.

| ABC | ¬A∧¬B∧C | ¬A∧B∧¬C | A∧B∧¬C | H |
|---|---|---|---|---|
| 000 | 0 | 0 | 0 | 0 |
| 001 | 1 | 0 | 0 | 1 |
| 010 | 0 | 1 | 0 | 1 |
| 011 | 0 | 0 | 0 | 0 |
| 100 | 0 | 0 | 0 | 0 |
| 101 | 0 | 0 | 0 | 0 |
| 110 | 0 | 0 | 1 | 1 |
| 111 | 0 | 0 | 0 | 0 |

The two terms for `010` and `110` share B and ¬C. Factor them to obtain `H=(¬A∧¬B∧C)∨(B∧¬C)`. Re-evaluate this expression on all eight rows before trusting it.

### 8.4 Limits of the method

A full SOP is systematic and is useful for small functions, but it may be large. For 10 independent inputs, a complete table already contains 1,024 rows. The number doubles with every additional independent binary input. Learning more advanced ways to simplify or verify large functions is deferred. Do not infer that a shorter expression always gives a physically smaller, faster or lower-power circuit.

## 9. Simplifying Boolean expressions (M)

Simplification changes the representation of a function while preserving its behavior. It is not a change to the requirements. Always keep the original expression available for comparison.

### 9.1 Required roadmap example

Simplify `Y=(A∧B)∨(A∧¬B)`.

| Step | Expression | Justification |
|---|---|---|
| 1 | `(A∧B)∨(A∧¬B)` | Original expression |
| 2 | `A∧(B∨¬B)` | Distributive law, applied in reverse |
| 3 | `A∧1` | Complement law |
| 4 | `A` | Identity law |

Intuitively, when A is false neither term is true; when A is true, either B or ¬B is true. The result therefore depends only on A.

| A | B | A∧B | A∧¬B | Original Y | Simplified Y=A |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 | 1 |

### 9.2 Additional worked examples

**Example A:** simplify `A∨(A∧B)`.

The absorption law gives A. Derive it independently: `A∨(A∧B)=(A∧1)∨(A∧B)=A∧(1∨B)=A∧1=A`.

**Example B:** simplify `(A∨B)∧(A∨¬B)`.

Apply the dual distributive law in reverse to get `A∨(B∧¬B)=A∨0=A`.

**Example C:** simplify `¬(¬A∨B)`.

Apply De Morgan to obtain `¬(¬A)∧¬B=A∧¬B`. The only true row in AB order is `10`.

For each example, construct a four-row table with separate original and simplified output columns. Equality of the columns provides an independent check of the transformation.

### 9.3 Engineering trade-offs

Mathematical equivalence establishes the same specified result for every valid stable input. It does not establish equivalent physical delay, area, switching activity, fault tolerance or behavior during transitions. A design can share intermediate terms, use a different gate library, or use another functionally equivalent structure. Such choices require additional engineering evidence, not merely a smaller symbol count.

## 10. Practical activity: a test-first logical specification

### 10.1 Purpose and materials

Use paper, pencil and your [learning-notes.md](learning-notes.md). A local text editor is optional. Follow the safe environment and evidence rules in [Labs/README.md](Labs/README.md). This is a paper-first exercise, not the module's guided adder/register lab. No electrical probes or real control equipment are required.

### 10.2 Guided procedure

1. Write the meaning of A, B and E for the three-condition example in Section 5.3. Declare positive logic, one-bit inputs and valid binary values.
2. Write its English requirement without looking at the formula. Translate it to a Boolean expression.
3. Enumerate eight input rows in ascending ABE order. Evaluate T, U and F manually.
4. Independently determine the true rows from the English requirement. Compare this set with your F column.
5. Draw your own functional mapping. Label each block, signal and output. Keep the expected truth table separate from the mapping.
6. Change one requirement: E now represents a clearance condition, with 1 meaning clearance granted. Under this new contract F is true only when A, B and E are all true. Derive a new expression and table. Do not overwrite the original specification.
7. Compare the original and modified output columns. Identify all changed rows and explain why the change is correct.
8. After studying topic 04, build the *original* three-input rule using functional gates in the authorized simulator, then test all eight input combinations against the table you prepared here.

For the changed requirement, the expected expression is `F_new=(A∧B)∧E`; only `111` is true. The output changes on rows `110` and `111` relative to the original. All other rows remain 0. This is a supplied prediction, not an observed circuit result.

### 10.3 Evidence worksheet

Record your own derivation before checking supplied answers. Use a distinct evidence ID in the existing learning-notes record; the table below is a template, not completed evidence.

| Test | ABE | Expected F | Observed F (topic 04) | Evidence / discrepancy |
|---|---|---|---|---|
| F00 | 000 | 0 | Pending | |
| F01 | 001 | 0 | Pending | |
| F02 | 010 | 0 | Pending | |
| F03 | 011 | 0 | Pending | |
| F04 | 100 | 0 | Pending | |
| F05 | 101 | 0 | Pending | |
| F06 | 110 | 1 | Pending | |
| F07 | 111 | 0 | Pending | |

When performing the later simulation, record the simulator version, circuit revision, input settings, observed result and any unresolved condition. An unresolved value is not a successful result. Investigate mismatches by comparing inputs, intermediate nodes and output, then record the correction and retest without erasing the failed attempt. A paper calculation alone cannot establish that the simulated circuit was built or executed.

## 11. Engineering relevance and common mistakes

### 11.1 Where these ideas recur

| Discipline or context | Relevance of this lesson |
|---|---|
| Processor architecture | Specifies simple control decisions and bitwise functions; implementation and instruction decoding are later topics. |
| Software Engineering | Conditions and predicates express program decisions. Language-specific evaluation order, truthiness and side effects are outside the Boolean model. |
| Data Engineering | Filters and validation conditions often combine predicates. SQL NULL and three-valued logic require separate treatment. |
| DevOps and SRE | Deployment and health-check policies may combine conditions; a real policy also needs failure handling and authorization. |
| Machine Learning | Binary decisions and Boolean masks can select data; model scores and probabilities are not automatically Boolean values. |
| AI Infrastructure Engineering | Accelerator control logic and masking ultimately use digital functions; system performance cannot be inferred from a small truth table. |
| AI Engineering | Explicit rule conditions help define deterministic boundaries and test cases, but do not replace model evaluation, security or governance. |

These examples identify downstream connections, not additional mastery requirements. The current goal is accurate two-valued reasoning, not software implementation or production architecture.

### 11.2 Mistakes and troubleshooting

| Mistake | Correction and diagnostic |
|---|---|
| Treating `1∨1` as 2 | Check the operator; OR returns a Boolean value. |
| Confusing OR and XOR | Test the `11` input; OR=1, XOR=0. |
| Omitting a truth-table row | Count `2^n` rows and enumerate in binary order. |
| Changing variable order halfway through | Label every column and row string before evaluating. |
| Forgetting the scope of NOT | Add parentheses and evaluate the negated group explicitly. |
| Applying De Morgan without changing the operator | Verify `01` or `10`; the incorrect identity fails. |
| Negating the wrong literal when deriving a minterm | For a 0 input, use the negated variable; for a 1 input, use the variable. |
| Checking only true rows after constructing SOP | Also test every false row to detect unwanted output assertions. |
| Assuming a single matching example proves equivalence | Compare every valid assignment for these small functions. |
| Confusing a truth table with a clock sequence | Rows enumerate combinations; time and state need separate specifications. |
| Treating unknown or invalid as 0 | Record unresolved behavior and investigate; the binary model assumes valid inputs. |
| Claiming a paper result as live evidence | Label expected, observed and pending results separately. |

## 12. Practice, independent assessment and mastery

### 12.1 Formative exercises — attempt before checking answers

1. List all four AB rows and complete the NOT A, AND, OR and XOR columns.
2. Evaluate `(A∨B)∧¬C` for ABC=`010` and `111`. Show intermediate results.
3. Construct a full table for the roadmap's fresh problem `Y=A∨(B∧¬C)`. Identify the true rows in ABC order.
4. Derive a full SOP for an output that is 1 only on AB=`00` and `11`. Verify every row.
5. Use the complement and distributive laws to simplify `(A∧B)∨(¬A∧B)`.
6. Use all eight rows to verify `¬(A∧(B∨C))=¬A∨(¬B∧¬C)`.
7. Is `A∨(B∧C)` equivalent to `(A∨B)∧C`? Find a counterexample if not.
8. Explain why a correct Boolean truth table cannot establish a circuit's voltage compatibility or maximum operating frequency.
9. Derive a full SOP for an output that is true only on ABC=`000` and `100`, then simplify it.
10. Draw an original functional block/port mapping for `(A∨B)∧¬C`, and state how to test it in the next lesson.

<details>
<summary>Formative answer key — open only after completing the exercises</summary>

1. In AB order `00,01,10,11`: NOT A = `1,1,0,0`; AND = `0,0,0,1`; OR = `0,1,1,1`; XOR = `0,1,1,0`.
2. For `010`: A∨B=1, ¬C=1, output 1. For `111`: A∨B=1, ¬C=0, output 0.
3. Table below; true rows `010,100,101,110,111`, as in the roadmap.

| ABC | ¬C | B∧¬C | Y |
|---|---|---|---|
| 000 | 1 | 0 | 0 |
| 001 | 0 | 0 | 0 |
| 010 | 1 | 1 | 1 |
| 011 | 0 | 0 | 0 |
| 100 | 1 | 0 | 1 |
| 101 | 0 | 0 | 1 |
| 110 | 1 | 1 | 1 |
| 111 | 0 | 0 | 1 |

4. `Y=(¬A∧¬B)∨(A∧B)`, output column `1,0,0,1`. The function detects equal bits (two-input XNOR, introductory recognition only).
5. `(A∧B)∨(¬A∧B)=B∧(A∨¬A)=B∧1=B`.
6. Both output columns, in ABC order, must be `1,1,1,1,1,0,0,0`.
7. ABC=`100`: `A∨(B∧C)=1`; `(A∨B)∧C=0`. Not equivalent.
8. A truth table specifies logical values for valid input assignments. Physical voltage ranges, loading and delay need separate specifications and appropriate verification.
9. `(¬A∧¬B∧¬C)∨(A∧¬B∧¬C)=(¬A∨A)∧¬B∧¬C=¬B∧¬C`.
10. OR1 consumes A and B, produces T; NOT1 consumes C, produces U; AND1 consumes T and U, produces the output. Check all eight input rows, separately recording expected and later observed values. The true rows are `010,100,110`.

</details>

### 12.2 Independent mastery gate — fresh tasks

Complete these tasks closed-book. You may use blank paper. Do not treat the answer key as evidence of independent work. The assessment retains the roadmap's required four capabilities: eight-row evaluation, four-row expression derivation, both De Morgan identities and justified simplification.

| ID | Task | Independent acceptance |
|---|---|---|
| M03-1 | Enumerate ABC and evaluate `W=(A⊕B)∧¬C`, showing XOR and NOT intermediate columns. | All eight unique input rows and all intermediate/output values correct. |
| M03-2 | A specification has Y=1 only for AB=`00`, `01`, `11`. Derive a full SOP from the three true rows, and check all four outputs. | Every row-specific term and all four outputs correct; explain why false row `10` is excluded. |
| M03-3 | Demonstrate both De Morgan identities using newly written four-row truth tables. | Correct left and right output columns for both identities, with a verbal explanation and one worked row each. |
| M03-4 | Simplify `G=(B∨C)∧(B∨¬C)` and explain every equality; verify original and simplified expressions on all four BC rows. | Correct result, justified laws and matching outputs on all valid rows. |

Supporting conceptual check: explain the difference between a Boolean value and a physical voltage, OR and XOR, a truth table and a timing trace, and logical equivalence and physical implementation equivalence. Correct any misconception before proceeding.

<details>
<summary>Independent mastery key — open only after recording your complete attempt</summary>

M03-1:

| ABC | A⊕B | ¬C | W |
|---|---|---|---|
| 000 | 0 | 1 | 0 |
| 001 | 0 | 0 | 0 |
| 010 | 1 | 1 | 1 |
| 011 | 1 | 0 | 0 |
| 100 | 1 | 1 | 1 |
| 101 | 1 | 0 | 0 |
| 110 | 0 | 1 | 0 |
| 111 | 0 | 0 | 0 |

M03-2: `Y=(¬A∧¬B)∨(¬A∧B)∨(A∧B)`. The output column is `1,1,0,1` in AB order. No term is true for `10`; simplified expression `¬A∨B` is optional, not a replacement for the requested full derivation.

M03-3: in AB order `00,01,10,11`, both sides of NOT-of-AND give `1,1,1,0`, and both sides of NOT-of-OR give `1,0,0,0`. The explanations must state the changed operator and negation of both operands, and the learner must supply the worked rows.

M03-4: `(B∨C)∧(B∨¬C)=B∨(C∧¬C)=B∨0=B`. Apply dual distributivity, complement, then identity. Original and simplified output columns both equal `0,0,1,1` in BC order.

Supporting check: physical voltage represents a logical value through a stated contract; OR and XOR differ on the two-input `11` row; a truth table enumerates assignments rather than temporal behavior; mathematical equivalence does not guarantee equivalent physical timing, power or area.

</details>

### 12.3 Scoring and remediation

For each mastery task use 0 if unable to perform or explain it, 1 if completed with assistance, 2 if completed correctly and independently with explanation. All four tasks must reach 2; a high average does not compensate for an unmet competency. A wrong row, unjustified transformation or incomplete explanation requires remediation. The additional conceptual check and the separate module safety and evidence-integrity vetoes remain applicable. Do not infer lesson mastery from reading or copying an answer key.

| Task | Score (0/1/2) | Evidence reference | Correction and fresh retest |
|---|---|---|---|
| M03-1 | | | |
| M03-2 | | | |
| M03-3 | | | |
| M03-4 | | | |

If a task fails:

- M03-1: rewrite operator truth tables and enumerate binary rows before evaluating a different three-input expression.
- M03-2: translate each true row into one minterm and test the term against all four inputs. Use a new true-row set.
- M03-3: compare both sides of each identity column by column; use a nested expression to test correct negation scope.
- M03-4: name the law at every step and prove the new expression on all valid rows; choose a new simplification.

A fresh assessment should use different operands or functions requiring the same competency, without lowering the required coverage. Record original attempts, assistance, corrections and new evidence in [learning-notes.md](learning-notes.md).

### 12.4 Completion checklist

- [ ] Prerequisites satisfied with independent evidence.
- [ ] Four operator definitions and all required algebra laws understood.
- [ ] Two- and three-input truth tables constructed without missing or duplicate rows.
- [ ] Original three-condition decision evaluated and documented; independent variation completed.
- [ ] XOR derived from true rows and equivalence verified on all inputs.
- [ ] Both De Morgan laws independently demonstrated.
- [ ] All mastery tasks scored 2 independently; conceptual errors resolved.
- [ ] Learning-notes entry includes notation, assumptions, derivation, an original diagram, independent variation, evidence references and remediation status.
- [ ] Safety and evidence-integrity vetoes cleared.
- [ ] Gate construction and observed results for topic 04 remain marked pending until actually performed.

## 13. Summary and next topic

A Boolean function defines a precise mapping from valid binary inputs to an output. Truth tables enumerate that mapping; Boolean expressions describe it compactly. NOT reverses a value, AND requires both, inclusive OR requires at least one and two-input XOR detects differing inputs. Algebraic laws allow equivalent expressions to be derived and independently checked. Sum-of-products construction turns the true rows of a small truth table into a gate-ready rule. The engineering discipline is to specify the intended behavior before implementation, check both true and false cases, and separate functional reasoning from physical or simulated evidence.

Once the current gate is satisfied, proceed to `04-and-or-not-xor-nand-and-nor-gates.md`. There you will translate the mathematical rules into functional gate circuits, learn NAND/NOR constructions, and verify the expected three-input rule using actual simulation.
