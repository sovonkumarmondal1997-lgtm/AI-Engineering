# 01 — What a Computer Is and What Computation Means

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `01-what-a-computer-is-and-what-computation-means.md`  
**Version:** 1.0 | Beginner | Session A | Core mastery (M)

## 1. Introduction and learning contract

Imagine that you buy two items costing 12 and 8 currency units. You want to know the combined price. You can calculate it yourself, ask another person to calculate it or enter the values into a calculator. In all three cases, the problem is the same and the arithmetic rule is the same. The system carrying out the rule may be different.

Now imagine arranging three names alphabetically, finding a word in a note or changing the brightness of a photograph. These are also tasks that can be expressed as computations. A computer is useful not merely because it performs arithmetic quickly, but because many kinds of information can be represented in forms on which precise operations can be performed.

This lesson establishes that idea before you study any programming language, circuit or AI model. The central question is: **How can a problem become a precisely described operation that a computing system can carry out and whose result you can check?**

### 1.1 Why this matters

Software engineers implement procedures; data engineers transform information; ML engineers build and execute learning and prediction procedures; infrastructure engineers provide resources for these operations. Across these roles, the same elementary distinctions matter: what problem is being solved, what information is supplied, what procedure operates on it, what system performs the work and what output counts as correct.

Confusing these distinctions can lead to wrong diagnoses. For example, an incorrect total is not necessarily a processor failure. The input may be wrong, the required rule may have been misunderstood or the application may implement a different operation.

### 1.2 Prerequisites and readiness

Complete the `00-Stage-0-Overview/` exit gate before beginning this module. Use its arithmetic refresher, safety guidance, glossary and lesson template. Read the module root `README.md`, `learning-notes.md`, `Labs/README.md` and `Projects/README.md` for orientation. No programming experience, hardware purchase, software installation, administrator access, internet service or GPU is required here. A sheet of paper and an ordinary calculator application on an authorized device suffice for the exercises; paper alone supports the conceptual exercises.

| Readiness question | What you should be able to do |
|---|---|
| What is 12 + 8? | Calculate 20 without copying an answer. |
| What is 7 × 3? | Calculate 21 and distinguish multiplication from addition. |
| What is an application? | Name a familiar program such as a calculator or note editor. |
| What is an observation? | Distinguish a result actually seen from a result predicted in advance. |
| Is the device authorized for practice? | Know the permitted workspace and stop if permission is unclear. |

If arithmetic is a blocker, revisit the overview diagnostic. If you cannot access a permitted calculator, complete paper exercises and record the access limitation. Do not claim an application result you did not observe. No system changes are needed.

### 1.3 Observable learning objectives

By the end, you should independently be able to:

1. Define computer, computation, algorithm and program in your own words.
2. Separate a problem, its inputs, the procedure, its output and the executing system.
3. Explain why computers need representations of information and why computation is not limited to visible numbers.
4. Describe at a conceptual level how instructions act on represented information.
5. Compare general-purpose and special-purpose computing systems without assuming that a device's appearance determines its capabilities.
6. Trace three everyday tasks, including a non-numerical task, and identify their inputs and outputs.
7. Predict and verify two changed-input results, explain discrepancies and record actual evidence honestly.

### 1.4 Depth boundary

**M — Master now:** the four definitions, simple task traces, representation intuition and independent predictions. **A — Awareness:** processing units, temporary working information, translation/interpretation of instructions and fixed versus programmable behavior. **D — Deferred:** binary and text encoding (module 02), digital logic (03), instruction execution (04), memory hierarchy (05), storage internals (06), program translation and runtimes (12), and algorithms and programming in the Python/DSA discipline. Do not study circuit design, complexity notation, ML mathematics or model training implementation to pass this lesson.

## 2. What a computer is

### 2.1 A functional definition

A **computer** is a physical or virtual computing system capable of performing computations. In the digital systems studied in this curriculum, information is represented in digital form and operations manipulate those representations according to defined rules.

A typical physical computer contains resources that carry out operations, hold information while work is in progress, retain information when needed and communicate with the outside world. A laptop includes many of these resources in a portable enclosure; a desktop may use separate devices. A virtual computer presents computing resources through software backed by physical hardware. The virtual system does not eliminate the need for actual physical resources.

The defining idea is the capability to compute, not the presence of a particular screen, case, keyboard, operating system or processor brand. An ordinary display can show a result without being the general-purpose computer that calculated it; a smart display may contain its own computing system. A small controller may compute with no conventional screen at all.

### 2.2 A first system model

```text
                       COMPUTER SYSTEM (conceptual boundary)
                 +-----------------------------------------------+
  information -->| input interface                               |
                 |      |                                        |
                 |      v                                        |
                 | processing resources <--> working information |
                 |      |                     |                  |
                 |      v                     v                  |
  result <-------| output interface       optional saved data   |
                 +-----------------------------------------------+
```

The arrows describe functional relationships, not a circuit diagram, timing trace or universal wiring pattern. Instructions and active information are made available to processing resources; the system can produce results and, where needed, retain information. Details of input/output and persistence belong to the next lesson. The above blocks may be implemented by multiple components or integrated in one device.

| Example | Why it counts as a computing system or not |
|---|---|
| Pocket calculator | Performs defined numerical operations on entered values. |
| Laptop | Runs many kinds of programs using shared computing resources. |
| Smartphone | Executes applications and processes sensor and user information. |
| Temperature controller | May compute a control decision from sensor readings and a configured rule. |
| Plain printed table of totals | Represents previously computed information; the paper alone does not execute the calculation. |
| Virtual machine | Provides a software-defined computing environment using underlying physical resources. |

A human can also carry out an algorithm using pencil and paper. In this lesson, distinguish that human performance of computation from the electronic or virtual computing device being studied. The algorithm is not the human, the paper or the device.

## 3. What computation means

### 3.1 A rule-governed transformation

**Computation** is the performance of operations according to rules on represented information to obtain a result or change a state. For many introductory problems, it is convenient to describe computation using an input, a procedure and an output.

```text
Represented input          Operation          Represented result
     12, 8        -------> addition ------->          20
```

A result does not have to be displayed. It could be an internal value, a changed record, an instruction for a device or information used by another computation. Some computations take their inputs from previously stored state rather than a person typing at the moment. For the examples in this lesson, the inputs are explicitly stated so you can reason about the expected result.

The word *processing* describes work performed on information. In a digital computer this work involves computations and may also include managing information movement or interactions with devices. Do not assume every physical action in a computer system is itself the arithmetic operation requested by a user.

### 3.2 Separate the problem from the computation

| Element | Question | Example |
|---|---|---|
| Problem | What do we want to determine? | The sum of two item prices. |
| Input | What information is available? | Two prices, 12 and 8, in the same currency unit. |
| Procedure | Which operations should be applied? | Add the two prices. |
| Output | What is produced? | 20 currency units. |
| Acceptance condition | How can we tell that it solves this problem? | The sum is correct for both prices and the stated no-extra-charge assumption. |

The problem is not the pair of numbers. A different question could use the same inputs: find the cheaper item, find the difference, or calculate the product. The required procedure depends on the question. If a user intends a price total including delivery charges, a procedure that adds only two prices may be mathematically correct and still fail to solve that user's problem.

### 3.3 State and transformation

A **state** is the information describing the relevant situation at a point in a task. You need not model everything happening in the device. For a running total, the relevant state is the total so far.

Worked trace for three prices:

| Step | Incoming value | Total before addition | Total after addition |
|---:|---:|---:|---:|
| 1 | 12 | 0 | 12 |
| 2 | 8 | 12 | 20 |
| 3 | 5 | 20 | 25 |

The rule is to add the next value to the current total. Each step changes the relevant state. The final total is 25. This is a paper model of a possible procedure, not an inspection of processor registers or application memory. Later modules will teach how such state is actually represented and maintained.

### 3.4 Computation does not require visible numbers

A computation may operate on words, images, sounds or records. Consider these original examples:

| Task | Input | Rule | Output |
|---|---|---|---|
| Alphabetical ordering | `Mira`, `Asha`, `Ravi` | Sort by ordinary English alphabetical order | `Asha`, `Mira`, `Ravi` |
| Search for a word | `cat dog bird`; query `dog` | Check whether the exact word is present | Found |
| Convert a simple label | `draft` | Replace lowercase English letters with uppercase equivalents | `DRAFT` |
| Count matching records | `open`, `closed`, `open` | Count entries equal to `open` | 2 |
| Modify a simple image | Digitally represented image and brightness setting | Apply a defined brightness adjustment | A modified image |

The examples use simplified rules. Real text comparison can depend on language and sorting conventions; image adjustment depends on its representation and the selected operation. Those details are not needed to understand that a rule can transform non-numerical information as perceived by a user.

## 4. Why representation is essential

### 4.1 Information versus the way it is represented

Before a procedure can act on information, that information must be expressible in a form the procedure understands. A **representation** is a chosen way of expressing a value, symbol or piece of information. A number may be written as `12` on paper, displayed as digits, or encoded inside a digital computing system. These forms are not the same physical object, but can refer to the same quantity when interpreted correctly.

Consider a simple agreed convention: a mark on paper stands for one item. Three marks `|||` represent three items. Someone who does not know the convention might mistake them for a decorative pattern. Meaning comes from the agreed interpretation, not simply from the physical marks.

Digital computers commonly use binary states, represented conceptually by 0 and 1. A **bit** is one binary digit. Groups of bits can represent numbers, characters, images, instructions and other information according to defined conventions. The physical realization and detailed numerical interpretation of these states are intentionally deferred.

### 4.2 Different representations, different operations

| Information | Human-readable example | Representation intuition |
|---|---|---|
| Quantity | Twelve items | A pattern representing a numerical value. |
| Text | `12` | A sequence of character representations for the symbols `1` and `2`. |
| Image | Small colored square | Values describing color at image positions. |
| Audio | A recorded voice | Values describing sampled sound information in a suitable encoding. |
| Instruction | Add two values | A program expression that is ultimately handled by executable instructions. |

The written digits `12` could be interpreted as a quantity or as part of an identifier, such as room number `12`. If we treat `12` and `8` as numbers, addition gives `20`; if we treat them as text and join the characters without a separator, the result is `128`. Neither operation is universally wrong. One is wrong **for a task that requires the other**.

```text
Same visible inputs:       "12" and "8"
                              |
             +----------------+----------------+
             |                                 |
      interpret as quantities            interpret as text
             |                                 |
            add                             join text
             |                                 |
            20                               "128"
```

Quotation marks in this teaching diagram distinguish text from quantities; they are not instructions to type into a calculator. The example introduces the importance of meaning and operation selection, not the syntax of a particular programming language.

### 4.3 Representation limitations and abstraction

A representation may omit aspects of reality that are irrelevant to a task or beyond its available precision. A list of item prices contains quantities but may not contain product condition, customer identity or delivery details. It is sufficient to calculate a simple subtotal, but not necessarily the final amount charged. A digital image represents visual information in a selected form; it is not the original physical object.

This purposeful simplification is a kind of **abstraction**: working with relevant information and leaving selected details out. Every useful abstraction has assumptions. An engineer must know which details are essential for the task. Detailed abstraction layers are studied in lesson 09; numerical representation, limits and encoding are studied in module 02.

## 5. Algorithm, program and executing system

### 5.1 Algorithm

An **algorithm** is a precisely defined procedure for solving a specified problem. It states what actions should be performed and, where necessary, how to decide which action comes next. For the finite tasks in this lesson, a satisfactory procedure must produce the required result and finish for the stated valid inputs.

The algorithm for the two-price subtotal is:

```text
1. Receive two numerical prices in the same currency unit.
2. Add the two numbers.
3. Return the sum in that unit.
```

Notice that this procedure does not specify a laptop model or programming language. It could be performed manually or implemented in many programs. It assumes two valid prices and does not decide what to do if one input is missing. A more complete specification would define what counts as a valid input and what happens otherwise.

### 5.2 Program

A **program** expresses instructions in a form a computing system can execute, possibly after translation or through an interpreter. A program can implement one or more algorithms and can include instructions for receiving input, presenting results, handling invalid information and interacting with other software. Real applications often continue waiting for further requests rather than finishing after one operation.

Below is **pseudocode**, a human-oriented notation for explaining an idea. It is not executable code for a particular language and requires no installation:

```text
RECEIVE first_price, second_price
SET total TO first_price + second_price
RETURN total
```

A programmer could implement this procedure in different languages. The calculator application already contains executable software for its operations; entering numbers uses that program rather than writing a new one. You are practicing problem formulation now, not learning to program the calculator.

### 5.3 The difference in one diagram

```text
Problem: determine a subtotal
    |
    | design a procedure
    v
Algorithm: obtain two numbers, add, return sum
    |
    | express as executable instructions
    v
Program: software implementing the procedure
    |
    | execute on a computing system with input 12, 8
    v
Computation: actual performance of the operations
    |
    v
Result: 20
    |
    | compare with independent expected result
    v
Verification: matches the specified subtotal
```

The vertical arrows denote a conceptual design and execution relationship, not a mandatory software development process. A program may already exist; an engineer can still identify the procedure it is expected to implement and test its results. A program stored on disk is not automatically a running computation. Execution is the act of carrying out instructions, not merely possessing a copy of those instructions.

### 5.4 Compare the four concepts

| Concept | What it describes | What it is not |
|---|---|---|
| Computer | System capable of carrying out computations | The abstract recipe for one task |
| Computation | Performance of rule-governed operations | The device itself |
| Algorithm | Defined procedure to solve a problem | One specific language or machine |
| Program | Instructions expressed for machine execution | The problem statement or the output alone |

Imagine two calculator applications that both produce a correct subtotal. Their programs may be different, and their underlying implementation algorithms may differ too. The functional requirement is still the same. Conversely, the same program running on two compatible devices can perform the same kind of computation using different hardware.

## 6. How a digital computer carries out computation — conceptual mechanism

At this stage, think in terms of responsibilities rather than electrical components.

1. **Accept information.** The application receives input from a user, stored information, a sensor or another system. The information has a representation the application can interpret.
2. **Make instructions and working data available.** The execution environment provides access to instructions and the information the computation needs. Working memory is used for active information; detailed memory mechanisms come later.
3. **Perform operations.** A processing unit such as a CPU (central processing unit) executes instructions supported by that system. A larger application may also use other processing units, including GPUs for suitable workloads. Here the only required intuition is that a precise operation changes or derives information.
4. **Maintain intermediate results when needed.** For example, a running total may be held while further additions are performed. Not every intermediate value is visible to the user.
5. **Present or use a result.** An application may show the result, transmit it, use it in another computation or save it. Showing a value and retaining a saved file are different operations.

```text
User enters 12 and 8
          |
          v
Calculator application interprets input and chosen operation
          |
          v
Execution environment and processing resources
          |  conceptual operation: add represented quantities
          v
Application receives/uses resulting value
          |
          v
Display presents 20
```

The diagram deliberately omits instruction translation, memory addresses, device drivers, circuits, operating-system calls and the exact arithmetic method used by the application. You cannot prove the application executed a particular machine instruction simply because you saw `20`. You observed a displayed result; the execution path is a conceptual explanation unless independently documented or measured. Learn to make this distinction early.

### 6.1 General-purpose versus special-purpose systems

A **general-purpose programmable system** can be used for many different tasks by running different programs within its supported capabilities. A laptop can calculate numbers, edit text and play audio without requiring a new physical computer for each task.

A **special-purpose system** is designed primarily for a narrower class of functions. A controller built into an appliance may focus on monitoring sensor information and controlling the appliance. Such a device can still contain programmable processing hardware. A specialized implementation can be programmable within limits; a general-purpose computer may also include specialized components. The distinction is about intended flexibility and function, not a universal division into two mutually exclusive physical designs.

| Design consideration | General-purpose approach | Narrower-purpose approach |
|---|---|---|
| Changing task requirements | Often possible through different software | May need different configuration, software or hardware |
| Resource efficiency | Shared resources support diverse tasks | May be optimized for a particular task |
| Development and maintenance | Broad tools and support may simplify changes | Specialized requirements may need dedicated expertise |
| Performance | Depends on workload and implementation | May perform its intended workload efficiently; no automatic guarantee |

A simple calculator is an example of a device with a relatively narrow intended task set; some calculators are programmable. A human following a written procedure can compute the same result but is not the electronic calculator. A laptop can execute calculator software as one of many tasks. In all three cases the same abstract addition rule can be applied. You do not need to identify the internal hardware design of a particular calculator to explain this comparison.

## 7. Engineering correctness, verification and trade-offs

### 7.1 Correctness is relative to a specification

A **specification** describes the expected behavior and relevant conditions. It may include valid inputs, required output and assumptions. At this lesson's level, a clear verbal specification is sufficient.

Specification: given two whole-number item prices in the same unit, produce their sum, without including tax, discounts or delivery. A test using 12 and 8 expects 20. But a different test using 9 and 4 expects 13. A procedure that always returns 20 would pass the first test and fail the second.

| Example problem | What might be wrong? | First safe check |
|---|---|---|
| Input 12 and 8 produces 128 | Values may be interpreted as text or the operation may be joining text. | Confirm task, input meaning and selected operation. |
| Total displayed is 21 instead of 20 | Input, procedure or implementation may differ from the specification. | Independently recompute and check entered values. |
| A valid subtotal excludes delivery | Required problem may have changed. | Confirm what the subtotal is supposed to include. |
| No output is displayed | Input or operation may be incomplete, or an app/display issue may exist. | Check ordinary app state; do not infer hardware failure. |
| One example matches | Only that example has been checked. | Test different valid inputs and explain the expected result. |

The examples describe possible explanations, not confirmed diagnoses. Incorrect output does not tell you by itself which layer is responsible. When evidence is missing, record uncertainty instead of choosing a cause without justification.

### 7.2 Repeatability, efficiency and limits

A procedure with defined rules is amenable to testing. A simple deterministic addition procedure with the same valid inputs and conditions should produce the same mathematical result. Other computing tasks can depend on time, external state or randomness, so repeated outputs are not always identical. Do not generalize the calculator example into a rule that all software produces exactly the same output every time.

Computational efficiency concerns resources required to perform work, including time and memory. Fast execution is valuable only when the required work is correct enough for its purpose. A faster incorrect subtotal is not an improvement over a correct subtotal. A compact representation can reduce some costs but may omit necessary detail. A specialized device may be more efficient for a task while being less flexible. A general-purpose implementation may be easier to adapt but not optimal for every workload.

These are engineering trade-offs, not benchmark claims. Actual performance depends on the workload, implementation and environment. Do not conduct stress tests or infer performance from the calculator's responsiveness. Formal algorithm analysis and performance measurement have dedicated downstream owners.

## 8. Guided practical activity — From problem to verified computation

**Purpose:** Practise separating the problem, algorithm, program, executing system and result. This is a lesson-level activity, not the later guided lab or assessed project.

**Tools:** Paper or an existing plain-text editor, an ordinary calculator application on one authorized device, and the private workspace established in module 00 if saving notes. Use synthetic values only. No shell, new application installation, administrator access or cloud service is required. Do not change settings or open unrelated files. If calculator access is unavailable, record paper results as paper results; the application demonstration remains pending until safe access is available.

### 8.1 Write three everyday task traces

Start with the following worked examples, then produce three examples of your own in the independent exercise.

| Activity | Problem | Input | Procedure | Expected output |
|---|---|---|---|---|
| Total two prices | Determine subtotal | 12, 8 | Add the two quantities | 20 |
| Count occupied seats | Count marked seats | occupied, empty, occupied | Count entries marked occupied | 2 |
| Alphabetical name order | Arrange names | Ravi, Asha, Mira | Compare and order according to the stated English alphabetical convention | Asha, Mira, Ravi |

For each trace, say which part is the problem, which part is the rule and which part is the output. For the seat example, the input is the set of recorded seat statuses, not necessarily the physical seats themselves. The representation may be incomplete or inaccurate; the count can only be checked against the supplied statuses here.

### 8.2 Compare a person, a calculator and a laptop

Use the same procedure, addition, in three contexts:

| Context | Performing system | Abstract procedure | How the rule is expressed |
|---|---|---|---|
| Person with paper | Person performing computation manually | Add 12 and 8 | Written arithmetic directions |
| Electronic calculator | Calculator hardware and its software or implemented logic | Add 12 and 8 | Built-in operation selected by the user |
| Laptop calculator application | Laptop executing the application | Add 12 and 8 | Program instructions and user-selected operation |

Explain aloud why the same algorithm can be carried out in different ways. The written directions alone do not execute themselves, and the monitor is not the whole computer. Do not claim to know the exact implementation inside a particular calculator without evidence.

### 8.3 Calculate on paper first

Assume the prices are 12 and 8 in the same unit, and there are no other charges.

- Write the problem: find the sum.
- Write the input values and selected operation.
- Calculate independently on paper: 12 + 8 = 20.
- Record the prediction before opening the calculator.

### 8.4 Verify using an ordinary calculator application

1. Open the existing calculator in your authorized environment. Use its ordinary arithmetic mode if available; no setting changes outside the task are needed.
2. Clear the previous calculation using the application's ordinary clear control, if needed. Do not access personal calculation history or share unrelated values.
3. Enter `12`, select addition, enter `8`, and request the result (typically the equals control).
4. Read the displayed result and compare it with your paper prediction.
5. Record the exact relevant value, your date and the application/environment used. If the display differs, check your input, operation and assumptions first. If unresolved, record the discrepancy and stop; do not reinstall or modify the device.

**Expected result:** 20. A calculator interface may format the value differently, for example `20.0`; interpret the numerical value rather than assuming every display looks the same. The expected value is not an actual observation of your device.

### 8.5 Change inputs and predict before observing

Now repeat the operation with two variations. Do not enter the values until you have made an independent prediction. The answer guidance is in Section 10; use it only after both attempts.

| Test | First input | Second input | Operation | Your prediction | Observed result | Match? |
|---|---:|---:|---|---|---|---|
| G1 | 12 | 8 | Addition | | | |
| G2 | 15 | 8 | Addition | | | |
| G3 | 12 | 3 | Addition | | | |

G2 changes only the first value; G3 changes only the second value relative to G1. This controlled variation helps you reason about what changed. You do not need performance measurements. If the calculator is unavailable, use an independent paper method as a reasoning check and mark the calculator verification pending.

### 8.6 Explain the task without the word “intelligence”

Write two or three sentences that identify what the computer receives, what procedure is applied and what result follows. Avoid saying that the computer somehow knows what you want. A possible explanatory structure is: the user provides two represented quantities, selects a supported operation, and the system performs the required computation. Rewrite this in your own words, explaining how the expected result is checked.

### 8.7 Record evidence accurately

The module evidence classifications apply here as well: `O` directly observed, `D` documented, `I` inferred, `S` supplied/simulated, and `U` unknown. A worked example in this lesson is S, not an observation from your computer. Your actual calculator display, if you personally see it, can be recorded as O. Your explanation of the underlying instruction execution is a conceptual interpretation, not direct evidence of internal machine behavior. A documented claim requires the appropriate source and scope.

Use this record in your existing `learning-notes.md` entry; no new curriculum file is required.

| Record field | Learner entry |
|---|---|
| Date and neutral environment label | |
| Problem, operation and inputs | |
| Paper prediction before execution | |
| Calculator result actually seen (or pending) | |
| Evidence classification and location | |
| Comparison and discrepancy, if any | |
| What the observation does not establish | |
| Correction or next action | |

Keep only the necessary values. Do not share screenshots with account names, private paths, notifications or unrelated calculation history. A sanitized transcription is sufficient. If you cannot verify an internal detail, leave it unknown rather than inventing it.

## 9. Independent practice — Demonstrate transfer

Complete the following after the guided activity, without copying the worked solutions. Use new inputs; consult the learning material only after recording an initial independent attempt. An answer copied from a worked example is not independent evidence.

### 9.1 Create three original tasks

Choose three daily activities different from the guided examples. Include at least one non-numerical input/output task. For each, state the problem, represented input, precise rule, expected output, and possible executing system. Then carry out the rule on paper or use an existing safe application if appropriate.

| Task | Problem | Input | Procedure | Output | System / verification |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 (at least one task non-numerical) | | | | | |

Check that the procedure is clear enough for another person to repeat and that the output actually solves the stated problem. For a non-numerical example, state the convention used (e.g., exact matching of lowercase English words). Do not use private contacts, documents or customer records as input.

### 9.2 Fresh changed-input verification

Choose two new pairs of small whole-number prices, different from Section 8, in the same unit. Hold the addition rule fixed. Make your prediction for each pair independently on paper before using the calculator, then compare the observed results. If you choose your own starting pair and change one input at a time, explicitly record the starting pair. Use a separate test record for each prediction so that a matching answer cannot be reconstructed after seeing the output.

| Fresh test | Inputs and rule | Prediction recorded first | Observed result and evidence class | Match / explanation |
|---|---|---|---|---|
| I1 | | | | |
| I2 | | | | |

Both predictions must be correct and verified independently. If one fails, retain the original attempt, correct the misconception and use two different inputs for the retest. Do not quietly replace the original prediction with the observed result.

### 9.3 Apply the reasoning to unfamiliar scenarios

For each scenario, explain the problem, input, procedure and expected output before reading the key.

1. Given the numbers 9 and 14, determine which is larger. How would changing 14 to 4 change the output?
2. Given the words `red`, `blue`, `green`, find whether `blue` occurs. Repeat with `yellow` as the query.
3. A service is supposed to add two numerical values, but it returns `74` when given 7 and 4. Give a plausible explanation and specify what evidence would help you verify it. Do not assert a cause as fact.
4. A procedure returns the constant number 20 for every input pair. It passes the original 12-and-8 test. Is the procedure correct for all valid pairs? Show a counterexample.
5. A laptop and a calculator both return the correct numerical sum. Are the algorithm, program and device necessarily identical? Explain the distinctions.

### 9.4 Small design exercise — Describe a new requirement

A fictional school wants to count labels marked `present` in a supplied list of four entries: `present`, `absent`, `present`, `present`. On paper, define a simple rule to count only matching entries. Trace its state from zero, predict the result and change one `present` entry to `absent` before repeating the trace. Explain why this model counts labels, not necessarily the actual people in a room. What would happen if the input contained `unknown`? State the handling assumption rather than inventing a real school policy. This exercise is a paper design activity; programming is not required.

## 10. Knowledge assessment and answer guidance

Answer in your own words without notes first. Use the guidance afterward for correction. These are lesson-level checks, not additional numeric thresholds for the module exit assessment.

### 10.1 Questions

1. What is a computer? Why is a screen not sufficient to define one?
2. Define computation using one numerical and one non-numerical example.
3. Define algorithm and explain why it does not depend on a particular programming language.
4. Define program and distinguish it from the algorithm it implements.
5. For the two-price example, identify the problem, inputs, procedure and output.
6. Why must information be represented before a digital computing system can operate on it?
7. Why might joining the text `12` and `8` produce a different result from adding the quantities 12 and 8?
8. Explain the difference between a general-purpose system and a narrower-purpose system. Can a specialized device be programmable?
9. At a conceptual level, explain what occurs between entering numbers into a calculator and seeing a result. Which part can you directly observe?
10. Why does passing a single test not establish correctness for all inputs?
11. Give two different reasons why a computation may produce a result that does not solve the intended problem.
12. Why is faster execution not sufficient evidence of correctness?
13. Can all computations be expected to return identical outputs every time? Explain the condition under which the addition example is repeatable.
14. How are computation, training and inference related at an introductory level?
15. Which module teaches digital representation in depth, and which later discipline teaches programming and algorithm design systematically?

### 10.2 Answer guidance

| Question | Key reasoning to include |
|---:|---|
| 1 | A physical or virtual computing system performs computations; a screen can merely present results. Some displays include computing systems, but display capability alone is not the defining property. |
| 2 | Rules operate on represented information to produce a result or change state; adding quantities and alphabetically ordering names are examples. |
| 3 | A defined procedure solves a specified problem; it can be described independently of a language or device. |
| 4 | A program expresses executable instructions, possibly through translation or interpretation; the algorithm is the underlying procedure. |
| 5 | Find subtotal; 12 and 8 in the same unit; add; 20. |
| 6 | Operations require a form that can be interpreted; digital encodings represent values, symbols and other information. |
| 7 | Numerical addition gives 20; joining text gives `128`. The interpretation and requested operation differ. |
| 8 | General-purpose systems support diverse tasks through programs; specialized systems focus on narrower functions and may still be programmable. |
| 9 | Input is interpreted; instructions and data are available for processing; operations produce a result used by the application. The displayed value is observable, not the exact internal instruction sequence. |
| 10 | A procedure returning 20 for all inputs passes one example but fails others. Testing different cases improves evidence without proving every possibility. |
| 11 | Wrong inputs, mismatched representation, incorrect procedure or implementation, or an incomplete requirement are valid examples. |
| 12 | Efficiency and correctness are different properties; a fast wrong result is still wrong for the stated specification. |
| 13 | Defined deterministic addition on the same valid quantities under the same conditions is repeatable; other computations can depend on changing state or randomness. |
| 14 | Both training and inference involve computations; training adjusts a model using data and a learning procedure, while inference uses a model to produce outputs. Detailed mechanisms belong later. |
| 15 | Module 02 owns digital representation; `02-Python Programming & DSA/` owns systematic programming and algorithm study. |

### 10.3 Practical answer checks

For Section 8, the expected G1, G2 and G3 sums are **20, 23 and 15**. The values are mathematical expectations, not observed device output. For Section 9.3, the larger value is initially 14 and then 9; the exact search query `blue` is found and `yellow` is not. For the `74` result, text joining is one plausible hypothesis, not a diagnosis. A test of 9 + 4, for which 13 is expected, refutes the constant-20 procedure. Two devices can implement the same abstract addition rule through different instructions or hardware. For Section 9.4, the running counts for the original four entries are 1, 1, 2, 3; replacing any one `present` entry with `absent` changes the final count to 2. A defined response to `unknown` is needed; if the rule is simply to count exact `present` labels, an `unknown` entry contributes zero, but that does not mean the person is absent.

For your original examples and changed inputs, there is no universal answer key. Verify the rule against the stated problem, independently recompute the expected output, and compare with actual results. If a task uses an ambiguous sorting or matching convention, specify the convention before grading the answer.

## 11. Real-world engineering applications and scope boundaries

The same conceptual framework scales to much larger tasks. The following are illustrative connections, not implementations or claims of measured production performance.

| Discipline | Example problem and computation | Why lesson 01 matters |
|---|---|---|
| Software Engineering | Calculate an invoice subtotal from item records. | Distinguish a requirement from an implementation and test changed inputs. |
| Data Engineering | Count records with a specified status or transform fields. | Clarify representation, rules, invalid values and expected output. |
| DevOps / Platform Engineering | Evaluate a documented health condition from service observations. | Separate supplied observations from the decision rule and report uncertainty. |
| Backend Engineering | Receive a request, apply application logic and return a result. | Reason about the procedure and the system performing it. |
| Machine Learning Engineering | Train a model from data; use the resulting model to produce predictions. | Understand both as computational tasks with represented inputs and outputs. |
| AI Infrastructure Engineering | Provide suitable computing resources to execute training or inference workloads. | Separate a workload's required operations from the physical or virtual resources performing them. |
| Generative AI / Agentic AI | Execute model inference or workflow steps with defined interfaces and constraints. | Verify inputs, actions and outputs; do not equate computation with guaranteed correct reasoning. |

### 11.1 An introductory AI example

A hypothetical image classification application receives an image represented digitally. A trained model, executed through software on computing resources, produces an output such as a predicted category. The prediction may be wrong. A person must define what successful behavior means and evaluate it using suitable evidence. This lesson does not teach the mathematical representation, learning algorithm, training data selection or model evaluation procedure.

```text
Training (conceptual):  data + learning procedure + compute -> model state
Inference (conceptual): new input + model + execution       -> prediction
```

This diagram leaves out many implementation details and is not a universal architecture. Training and inference have different goals, but both perform operations using information and computing resources. The fact that an application is described as AI does not change the need to distinguish inputs, procedures, outputs and verification. A GPU is not automatically necessary for every computation or AI application. Hardware selection and performance analysis are later learning topics.

### 11.2 Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| A computer is its monitor. | A monitor can be an output device; a computing system performs computations. |
| A computer must think like a human to compute. | The task can be described in terms of represented information and rule-governed operations without assuming human-like thought. |
| Computation is just arithmetic. | Text, image, audio and record operations also involve computation. |
| An algorithm is a programming language. | The procedure can be described separately from the language used to implement it. |
| A program and its output are the same thing. | Instructions specify work; execution produces results. |
| If a result is visible, it has been saved permanently. | Display and persistence are distinct; study this in lesson 02. |
| Every specialized device is nonprogrammable. | Many specialized systems contain programmable hardware or configurable software. |
| A faster result is more likely to be correct. | Correctness requires checking against the problem and evidence, not speed alone. |
| A failed test proves a hardware defect. | The issue may involve requirements, input, interpretation or software; evidence is needed. |
| A diagram proves which instructions were executed. | A conceptual diagram explains a model; it is not an execution trace. |

## 12. Mastery verification, notes and next learning action

The original roadmap classifies this lesson as M. Use the 0/1/2 rubric from the overview: 0 = cannot explain or do, 1 = guided, 2 = independent demonstration and explanation. Safety and evidence honesty are mandatory. A correct-looking result obtained by copying the key is not independent mastery.

### 12.1 Mandatory lesson mastery checklist

- [ ] Define computer, computation, algorithm and program correctly in my own words; all four definitions must be correct.
- [ ] Independently identify inputs and outputs for three task examples, including at least one non-numerical task.
- [ ] Correctly predict two changed-input results before verifying them; both predictions must be correct after any necessary remediation and fresh retesting.
- [ ] Complete the paper and calculator comparison and explain the same computation without anthropomorphizing the computer.
- [ ] Explain the computing device, abstract procedure and program separately.
- [ ] Record actual evidence honestly, including any unresolved access limitation; no unsafe operation or unsupported claim.

The last three items consolidate the roadmap's learning steps and evidence policy rather than introducing a separate numerical passing threshold. Guided work supports learning but does not establish score 2. If you lack an authorized device, retain the paper or supplied evidence with its true scope and complete the pending application demonstration when authorized access is available.

### 12.2 Learner assessment record

| Required evidence | Score / result | Evidence location | Remediation and retest date |
|---|---|---|---|
| Four definitions correct | Not assessed | | |
| Three input/output traces, including a non-numerical task | Not assessed | | |
| Changed-input prediction and verification 1 | Not assessed | | |
| Changed-input prediction and verification 2 | Not assessed | | |
| Paper/application demonstration and explanation | Not assessed | | |
| Safety and evidence honesty | Not assessed | | |

If any required item fails, revisit the relevant section, explain the specific mistake and repeat with fresh inputs. If evidence is inaccessible, record what is missing and the next safe action. Do not average scores or erase failed attempts. Transfer the date, environment, question, own explanation, key terms, conceptual diagram, expected versus actual results, uncertainty, correction, independent variation, deferred depth and score into the lesson 01 record in [`learning-notes.md`](learning-notes.md). Consult the module root README's resource register and document the exact source section you personally use for externally checkable claims. Leave the record unassessed until you actually perform the tasks.

### 12.3 Summary and handoff

A computer is the system capable of computation; computation is the performance of rule-governed operations on information; an algorithm is the defined procedure for solving a problem; and a program expresses instructions for execution. Information must have a representation appropriate to the operations. The output must be checked against the stated problem, inputs and assumptions. These distinctions allow engineers to reason about a simple calculator and later about much larger data or AI workloads without confusing a conceptual explanation with observed implementation.

**Next lesson:** [`02-input-processing-output-and-storage.md`](02-input-processing-output-and-storage.md). You will use the input/procedure/output traces produced here to distinguish temporary working state from persistent information and to trace how results move through a computer system. Study that lesson after the current mandatory mastery requirements are met. The next lesson link becomes usable when its instructional file is developed. Do not advance to digital logic, programming or AI model implementation from this introductory lesson alone.
