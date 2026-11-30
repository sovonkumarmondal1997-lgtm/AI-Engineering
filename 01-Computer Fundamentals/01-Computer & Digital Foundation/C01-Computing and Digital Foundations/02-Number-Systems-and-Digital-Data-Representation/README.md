# 02-Number-Systems-and-Digital-Data-Representation

**Module entry guide | Version 1.0 | Level: complete beginner**

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `02-Number-Systems-and-Digital-Data-Representation/` |

**Previous modules:** `00-Stage-0-Overview/` and `01-Computer-Systems-and-Digital-Literacy/`.

**Next module after mastery:** `03-Digital-Logic-and-Computer-Building-Blocks/`.

## 1. Start here

In the previous module you learned what computers do and which components process, store and communicate information. Now you will learn how that information is represented.

A **value** is what information means. A **representation** is the pattern used to express it. Computers store and process digital patterns; a particular interpretation rule tells us what those patterns mean. For example, the pattern `01000001` represents the number 65 when read as an unsigned eight-bit integer, or the letter `A` when read as an ASCII code in an eight-bit byte. The bits have not changed; the interpretation has.

```text
Information to represent
          |
          v
Encoding / representation rule
          |
          v
Finite bit pattern
          |
          v
Storage, processing or transmission
          |
          v
Decoding according to the agreed format
          |
          v
Interpreted information
```

This is a logical learning model, not a diagram of physical hardware. A format contract describes the applicable rules, such as bit width, signedness, scaling, text encoding and byte order. If a necessary rule is missing, you must report uncertainty rather than guess.

This module teaches manual mathematical reasoning and safe digital-data inspection before programming or detailed hardware design. You will progressively build the skills to decode a small synthetic binary record and explain each conclusion with reproducible evidence.

### How to use this README

1. Complete the entry check in Section 3 and record missing prerequisites.
2. Prepare a safe study workspace and your learning-notes record.
3. Follow the numbered learning route in Section 5.
4. Complete the guided lab, independent exercise and assessed project in that order, reading their folder guides and acceptance criteria before the respective work.
5. Complete the practice bank and fresh mastery assessment.
6. Record your exit decision. Advance only when the mastery requirements are met and the next module is explicitly started.

The tree is a navigation index, not evidence that all its files have already been developed. At this release, this README is the supplied instructional file; the remaining entries below are planned relative paths, not active links to verified existing documents. When those files are delivered, place them at their exact paths and open them from the module directory.

## 2. Learning outcomes

By the end of this module you should independently be able to:

- Explain positional notation and manually convert whole numbers between decimal (base 10), binary (base 2) and hexadecimal (base 16).
- Explain bits, nibbles, bytes and architecture-defined machine words; calculate storage and throughput using explicit decimal and binary units.
- Derive finite-width unsigned and two's-complement signed integer ranges; encode, decode and check boundaries.
- Perform binary addition and subtraction at a declared width; distinguish exact mathematical results, stored patterns, unsigned carry or borrow and signed overflow.
- Convert simple binary fractions, decode fixed-point representations, and explain floating-point normalization, scale, range and precision.
- Encode and decode simple IEEE 754 binary32 (FP32) and binary64 (FP64) values; classify zero, normal, subnormal, infinity and NaN; explain nearest-even rounding and approximation.
- Explain the relationship between ASCII, Unicode code points and UTF-8 bytes; encode/decode examples and reject malformed sequences.
- Interpret big-endian and little-endian numeric fields without confusing byte order with bit order.
- Read hexadecimal dumps, locate fields by byte offset, detect truncation and compare file signatures without claiming that a signature alone proves validity or safety.
- Produce a reproducible decoding report with declared assumptions, original bytes, manual calculations, independent checks, limitations and honest evidence.

You are not expected to design electronic circuits, implement a floating-point unit, build a parser or write production software in this module.

## 3. Entry prerequisites and readiness

### 3.1 Required background

Use the actual completion evidence from modules 00 and 01. Their roadmap or file existence alone does not establish mastery. Review the preceding modules' knowledge, practical and project gates, safety rules and evidence logs. If evidence is missing, record it as pending and remediate.

You need ordinary addition, subtraction, multiplication and division with remainder; positive integer powers; basic fractions, decimals and comparison; safe creation of a disposable file; basic CPU, RAM and persistent-storage concepts; and the ability to distinguish a provided example from an actual observation.

You do not need Python, calculus, electronics, terminal administration, cloud services or a GPU.

### 3.2 Readiness diagnostic

Attempt these without looking at the answers. Show calculations and explanations.

| ID | Task |
|---|---|
| 1 | Calculate 17 + 28. |
| 2 | Calculate 41 − 19. |
| 3 | Calculate 7 × 8. |
| 4 | Divide 29 by 4; report quotient and remainder. |
| 5 | Calculate 2^5. |
| 6 | Calculate 10^3. |
| 7 | Write 1/8 as a decimal. |
| 8 | Write 3/4 as a decimal. |
| 9 | Arrange 0.25, 0.5, 0.125 in ascending order. |
| 10 | How many bits are in 2 bytes? Use eight-bit bytes. |
| 11 | Explain the difference between ordinary RAM and persistent storage. |
| 12 | Explain why a supplied byte listing is not a measurement of your computer. |

<details>
<summary>Expected answers — open after attempting</summary>

1. 45.
2. 22.
3. 56.
4. Quotient 7, remainder 1, because 4 × 7 + 1 = 29.
5. 32.
6. 1000.
7. 0.125.
8. 0.75.
9. 0.125, 0.25, 0.5.
10. 16 bits.
11. Ordinary RAM holds active working data and is volatile; persistent storage retains data without ordinary operating power.
12. A supplied listing is example data; it does not establish that a device or file was inspected.

</details>

Award one point for each correct response. The suggested initial target is **10/12**. Questions 4–8 and 10–12 must be correct before the lessons that depend on them. Repeat missed skills using fresh numbers or examples. Do not treat the total alone as an entry pass. Use the Stage 0 arithmetic refresher for mathematical gaps and module 01 for computer-system or evidence gaps.

| Entry requirement | Evidence to record | Initial status |
|---|---|---|
| Module 00 readiness | Prior completion record | Not assessed |
| Module 01 knowledge, project and practical gates | Prior completion record | Not assessed |
| Diagnostic and remediation | Score, workings, fresh retest | Not assessed |
| Safe workspace | Authorized location or paper alternative | Not assessed |

## 4. Original module project tree

```text
02-Number-Systems-and-Digital-Data-Representation/
├── 01-decimal-binary-and-hexadecimal-place-value.md
├── 02-decimal-binary-and-hexadecimal-conversions.md
├── 03-bits-nibbles-bytes-and-machine-words.md
├── 04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md
├── 05-unsigned-integers-and-representable-ranges.md
├── 06-signed-integers-and-twos-complement.md
├── 07-binary-addition-subtraction-overflow-and-carry.md
├── 08-fixed-point-and-floating-point-representation.md
├── 09-ieee-754-fp32-fp64-rounding-and-special-values.md
├── 10-ascii-unicode-code-points-and-utf8.md
├── 11-endianness-byte-order-and-bit-order.md
├── 12-binary-data-hex-dumps-and-file-signatures.md
├── Labs/
│   ├── 01-decode-a-binary-and-hex-data-sheet-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-decode-a-binary-and-hex-data-sheet.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

There are 22 intended files, including the three distinct `README.md` paths. A `Labs/README.md` explains laboratory procedures; a `Projects/README.md` explains the single assessed project; this root README directs the entire module. They are not interchangeable.

## 5. Learning sequence and navigation

Read `learning-notes.md` immediately after this file, before beginning lesson 01. The numbered theory files are studied in ascending order. The order below is instructional, not alphabetical.

### 5.1 Theory and prerequisite route

| Order | Relative file path (planned) | Focus | Main prerequisite |
|---|---|---|---|
| 0 | `learning-notes.md` | Reproducible learning records | This README |
| 01 | `01-decimal-binary-and-hexadecimal-place-value.md` | Radix, digit sets, positional weights | Arithmetic, powers |
| 02 | `02-decimal-binary-and-hexadecimal-conversions.md` | Manual conversion and round trips | 01, division with remainder |
| 03 | `03-bits-nibbles-bytes-and-machine-words.md` | Width and bit grouping | 01–02, CPU/RAM basics |
| 04 | `04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md` | Exact capacity and rate calculations | 03, powers/division |
| 05 | `05-unsigned-integers-and-representable-ranges.md` | Unsigned ranges and boundaries | 01–03 |
| 06 | `06-signed-integers-and-twos-complement.md` | Signed decoding and encoding | 05 |
| 07 | `07-binary-addition-subtraction-overflow-and-carry.md` | Fixed-width arithmetic and overflow | 02, 05–06 |
| 08 | `08-fixed-point-and-floating-point-representation.md` | Binary fractions, scale, normalization | 01–06, fractions |
| 09 | `09-ieee-754-fp32-fp64-rounding-and-special-values.md` | Float fields, rounding, special encodings | 08, widths |
| 10 | `10-ascii-unicode-code-points-and-utf8.md` | Text and byte encodings | 02–03, hex |
| 11 | `11-endianness-byte-order-and-bit-order.md` | Ordering multibyte fields | 03, 05–06, 09 |
| 12 | `12-binary-data-hex-dumps-and-file-signatures.md` | Offset-based decoding and signatures | 01–11 |

```text
Entry readiness -> README -> learning notes
                     |
                     v
01 place value -> 02 conversion -> 03 width -> 04 units
                                     |
                                     +-> 05 unsigned -> 06 signed -> 07 arithmetic
                                     |
                                     +-> 08 fixed/float -> 09 IEEE 754
                                     |
                                     +-> 10 text encoding
                                     |
                          03, 05, 09 -> 11 byte order
                                     |
                          01–11 ----> 12 byte inspection
                                     |
                                     v
               Guided lab -> independent lab -> project
                                     |
                                     v
                  Practice -> fresh mastery -> exit
```

The arrows highlight dependencies, not permission to skip lessons. In particular, lesson 08 uses lessons 01–06 and binary fractions; lesson 11 also uses signed interpretation when decoding signed fields.

### 5.2 Practical and assessment route

| Order | Relative file path (planned) | Purpose |
|---|---|---|
| 13 | `Labs/README.md` | Review safety, environment and evidence requirements |
| 14 | `Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md` | Guided decoding of synthetic fixture A |
| 15 | `Labs/02-independent-practice-and-evidence.md` | Independent transfer using fixture B |
| 16 | `Projects/README.md` | Understand the assessed project and report |
| 17 | `Projects/project-acceptance-criteria.md` | Understand the rubric before implementation |
| 18 | `Projects/01-decode-a-binary-and-hex-data-sheet.md` | Independently decode fixture C and test failures |
| 19 | `practice-questions.md` | Consolidate all lessons with formative practice |
| 20 | `module-review-and-mastery-check.md` | Fresh knowledge and practical assessment, including fixture D |

Consult lab and project guides and acceptance requirements before beginning their practical tasks. Use applicable practice questions throughout theory, then revisit the whole bank before the final assessment. The project rubric is a reference during the project and is applied again during acceptance.

### 5.3 Suggested study sessions

| Block | Topics | Focused hours | Evidence |
|---|---|---:|---|
| A | Readiness, README, notes, 01–02 | 3–5 | Diagnostic and conversion worksheet |
| B | 03–04 | 2–3 | Width/unit comparison |
| C | 05–07 | 5–7 | Ranges, signed decoding, arithmetic trace |
| D | 08–09 | 5–8 | Fraction and float worksheet |
| E | 10–11 | 3–5 | Encoding and byte-order maps |
| F | 12 and guided lab | 2–4 | Annotated dumps and guided report |
| G | Independent lab and project | 4–6 | Independent report and verification |
| H | Practice and fresh assessment | 2–4 | Scored evidence and remediation |
| **Total** | | **26–42** | Before extra remediation |

These are planning estimates, not deadlines or proof of competence. Split sessions when needed. Keep learning notes throughout.

## 6. Study method and depth boundaries

For each lesson follow this cycle:

```text
Recall prerequisite -> Understand the rule -> Reproduce example manually
    -> Explain why -> Solve an unseen variation -> Verify independently
    -> Record error and correction -> Demonstrate mastery
```

A second check must use a different reasoning method when possible: for example, positional expansion versus repeated division, not the same calculator entry twice.

| Depth | Topics |
|---|---|
| M — master now | All core manual base conversions, width and units, integer ranges and signedness, carry/borrow/overflow, basic fixed and floating-point decoding and rounding, UTF-8 validity, byte order, offsets and signatures, safe evidence handling |
| I — introductory | Machine-word conventions, normalization beyond short examples, exact IEEE exception behavior, bit numbering/transmission, format validation internals |
| D — defer detailed implementation | Circuit design, actual instruction flags, language-specific numeric behavior, advanced numerical analysis, quantization implementation, cache organization, binary protocol parsing |

### Quick notation reference

| Notation | Meaning |
|---|---|
| `1011₂`, `(1011)_2`, `0b1011` | Binary numeral or conventional binary prefix |
| `11₁₀` | Decimal numeral |
| `B₁₆`, `0xB` | Hexadecimal numeral or conventional hex prefix |
| `n`, `i`, `b_i` | Declared bit width, position from right starting at 0, bit at position i (when used in integer lessons) |
| `^`, `×`, `Σ` | Exponentiation in these notes, multiplication, sum |
| `≈`, `[a,b]` | Approximate equality, inclusive interval |
| `B`, `bit` | Byte, bit; eight bits per byte in this module |
| `kB`, `MB`, `GB` | Decimal byte units |
| `KiB`, `MiB`, `GiB` | Binary byte units |
| `U+0041` | Unicode code point written in hexadecimal |
| `LE`, `BE` | Little-endian, big-endian |
| `MSB`, `LSB` | Most and least significant bit in a declared representation |

A prefix such as `0x` is notation, not part of the represented number. The caret `^` here denotes a mathematical power, not a programming operator. A lesson may explicitly redefine a variable (for example n as byte count), so read its contract.

### Three opening illustrations

These are orientation examples, not a replacement for the lessons.

**Same value, different notation:** `1011₂ = 8 + 0 + 2 + 1 = 11₁₀ = B₁₆`.

**Same pattern, different numeric interpretation:** `11111111` is 255 under unsigned8 (eight-bit unsigned) interpretation, but −1 under signed8 two's complement.

**Same number of raw bytes, different unit notation:** 1024 B = 1 KiB = 1.024 kB. Do not confuse 1 kB (1000 B) with 1 KiB (1024 B).

The numerical interpretation must be declared before computing. The exact value and what can be stored at a finite width are separate concepts.

## 7. Learning environment and safety

### Required tools

Use paper, pencil, an ordinary offline calculator and a text editor. If available, use a platform-native or already approved read-only hex viewer to inspect a tiny, known, disposable file. A hex viewer displays bytes in hexadecimal notation.

No installation, administrative access, cloud account, paid compute, programming dependency, VM, GPU or hardware modification is required.

### Workspace preparation

1. Use your own personal or explicitly authorized non-administrator account.
2. Choose a new private disposable folder, outside system directories, containing no existing important files. A paper folder is sufficient for manual tasks.
3. Keep supplied fixtures unchanged. A fixture is a known sample input used to test reasoning.
4. Before any optional command, check its target and confirm the path refers only to your own disposable test file. Follow the lab's platform-specific instructions and verify local tool availability.
5. Stop if a target already exists, permission elevation is requested, paths are ambiguous, or a tool behaves unexpectedly. Do not bypass restrictions. Record the issue and use the paper fallback if needed.
6. Keep evidence private; redact usernames, sensitive paths and identifiers before sharing. Clean up only your own confirmed disposable files using ordinary authorized methods.

Never inspect physical disks, raw device memory, unrelated files, secrets or real network traffic. Never open or execute untrusted binaries to test their format. Do not upload byte sequences to online converters. Do not change OS security settings or grant additional permissions.

For learning purposes, paper decoding supports conceptual evidence. Actual authorized local inspection is required for the separate live-tool competency. If blocked, mark that gate pending; do not fabricate a transcript or substitute synthetic evidence for observed evidence.

## 8. Laboratory and project expectations

| Activity | Input | What you produce | Independence |
|---|---|---|---|
| Guided lab | Fixture A, 28-byte synthetic record | Field map, arithmetic/range/unit worksheets, float and text maps, signature check, corrections | Guided; not proof of independent mastery |
| Independent lab | Fixture B, 28-byte synthetic record | New decoding report, second checks, wrong-order case, limitations, fresh transfer | Without copying fixture A or the answer key |
| Assessed project | Fixture C, 28-byte synthetic record | Full contract and decoding report, five negative tests, acceptance matrix | Independent; each criterion requires evidence |
| Final practical | Fresh fixture D, 18-byte synthetic record, plus authorized local text-file inspection | Fresh decoding, verification, actual live-tool evidence | Independent final gate |

A negative test checks that your method recognizes invalid or incomplete inputs rather than inventing a result. Expected results are provided as reference answers in the corresponding files, not as completed learner work.

The single assessed project is **Decode a binary and hexadecimal data sheet**. Its central deliverable is a report that another person could reproduce from the source bytes and format rules without accessing your computer. Include original data, metadata, offset/width map, calculations, error handling, second checks, limitations and self-review. Store learner evidence in your private workspace; do not add curriculum-tree entries.

### Evidence conventions

| Evidence class | Meaning |
|---|---|
| Supplied / synthetic | Given examples and constructed test records |
| Derived / inferred | Reasoned conclusions from declared input and rules |
| Observed | Output actually obtained through an authorized activity |
| Unknown / pending | Missing metadata, unavailable tools or unresolved results |

A live inspection of a synthetic file is observed tool evidence for that particular file; its contents remain synthetic in origin. Expected answers never become observed results simply by being copied.

For every lesson or practical task, record the exact filename, date, environment, source version, relevant contract (base, width, signedness, scale, encoding, byte order), original data, manual steps, expected and actual results as applicable, second check, discrepancy/correction, evidence location and mastery status. Use `learning-notes.md` for the reusable record.

## 9. Assessments and mastery gates

Use the inherited 0/1/2 competency scale:

| Score | Meaning |
|---|---|
| 0 | Cannot demonstrate, incorrect, or missing competency evidence |
| 1 | Partial understanding or can perform with guidance |
| 2 | Independently correct, explained and supported by reproducible evidence |

Unattempted tasks are **not assessed**, rather than pre-scored. Both safety and evidence integrity are separate pass/fail vetoes. Unauthorized access, destructive action, elevation to bypass restrictions, executing unknown files, fabricated results or copied answers presented as independent work fail the applicable gate. No average score can override a veto.

| Gate | Requirements |
|---|---|
| Entry | Prior-module evidence and diagnostic/remediation from Section 3 |
| Theory | Each lesson-specific mastery criterion met; all core competencies ultimately reach 2 |
| Guided lab | Correct field/overflow/signature decisions after remediation, independently reproduce at least three calculations; safety and honesty pass |
| Independent lab | Complete fresh fixture B report; critical interpretation decisions correct; score 2 on fresh transfer |
| Project | AC1–AC12 each score 2 (24/24), five negative tests, fresh variation, both vetoes pass |
| Formative practice | Suggested first-attempt target 34/40; every missed concept retested using a fresh example |
| Final knowledge | At least 16/18 correct; Q5–9, Q11–16 and Q18 all correct; any missed core competency remediated to 2 |
| Final practical | Independent accurate fixture D report, required checks and authorized live file inspection |
| Module exit | All core competencies score 2, project accepted, practice remediation complete, final knowledge and practical gates met, safety and integrity pass |

These are curriculum learning thresholds, not external certifications. Do not read assessment keys before making an independent attempt. A corrected copied answer is not a fresh demonstration. If a key has been seen, obtain or generate a fresh variation and verify it independently.

### Exit tracker

| Competency | Initial status |
|---|---|
| Bases and conversions | Not assessed |
| Widths and units | Not assessed |
| Integer ranges and signedness | Not assessed |
| Binary arithmetic | Not assessed |
| Fixed/floating point | Not assessed |
| Text encoding | Not assessed |
| Endianness and dumps | Not assessed |
| Guided lab | Not assessed |
| Independent practice | Not assessed |
| Project acceptance | Not assessed |
| Fresh knowledge and practical | Not assessed |
| Live inspection | Not assessed |
| Safety and evidence integrity | Not assessed |

**Exit decision:** pending until the required evidence is collected. If an authorized live tool is unavailable, separately record conceptual completion and live practical pending. Do not claim full module completion until the missing requirement is resolved.

## 10. Engineering relevance and next-module handoff

| Downstream area | Why this module matters | Detailed learning deferred |
|---|---|---|
| Digital logic | Bit patterns and binary arithmetic provide the input to logic functions | Gates, Boolean algebra and circuits |
| CPU organization | Width, words and finite arithmetic help explain operands and results | Registers, instruction execution and flags |
| Memory, storage and system architecture | Correct byte counts, ordering and capacity | Addresses, alignment, buses, cache hierarchy, persistent media |
| Software Engineering and Python | Numeric types, boundaries, bytes versus text | Language semantics and implementation |
| Data Engineering | Field schemas, text decoding, malformed data, storage estimates | Serialization, format parsing, pipelines |
| DevOps and SRE | Correct units and reproducible troubleshooting | Monitoring, workload measurement, infrastructure configuration |
| Backend and distributed systems | Interoperability across representations | Protocol design and distributed behavior |
| ML, Deep Learning and AI Infrastructure | Numeric range, precision, raw tensor storage estimates | Numerical stability, GPU architecture, reduced-precision formats and quantization |
| Generative AI | Multilingual text and model numeric data | Tokenization, embeddings, inference; UTF-8 bytes do not directly determine token counts |

Carry forward your base-conversion, width/range and arithmetic worksheets to the next module. Digital logic will explain how operations on binary inputs can be implemented using logic building blocks. It will not require relearning the same representation rules.

The Stage 0 exit is at `19-Integrated-Capstone-and-Programming-Readiness/`, not at this module. The later Linux stage applies these ideas to files, tools and operational tasks.

## 11. Authoritative learning resources

This entry guide includes a short resource map because the module roadmap explicitly requires navigation to references. Use only the relevant section after attempting the lesson; advanced material is optional unless the lesson requires it. The full source register R1–R18 is in Section 11 of the supplied module roadmap.

| Resource | Read for |
|---|---|
| [MIT OpenCourseWare — 6.004 Basics of Information](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/) | Lessons 01–07: fixed-length representations, hexadecimal, signed integers |
| [NIST — Binary prefixes](https://pml.nist.gov/cuu/Units/binary.html) | Lesson 04: decimal and binary byte units |
| [University of Illinois CS 357 — Floating Point Representation](https://cs357.cs.illinois.edu/notes/ref-4-fp.html) | Lessons 08–09: binary fractions, floating-point formats |
| [IEEE 754-2019 standard information](https://standards.ieee.org/ieee/754/6210/) and [Oracle — IEEE Formats](https://docs.oracle.com/cd/E77782_01/html/E77791/z4000ac019878.html) | Lesson 09: format identity and binary32/binary64 field interpretation; the Oracle guide is a historical format reference |
| [RFC 3629 — UTF-8](https://www.rfc-editor.org/rfc/rfc3629) and [Unicode Consortium — UTF/BOM FAQ](https://www.unicode.org/faq/utf_bom.html) | Lesson 10 and text-related byte-order concepts |
| [W3C — PNG Specification, Third Edition](https://www.w3.org/TR/png/) | Lesson 12: signature and datastream structure |

For platform tools, use the relevant operating-system documentation identified in the roadmap before running the lab instructions. Record source title, relevant section, access date and what you learned in your notes. Do not assume an archived technical reference is current installation guidance.

## 12. README orientation completion check

Before proceeding, answer in your own words:

1. What is the difference between information and its representation?
2. Where will you record prior-module evidence, calculations and corrections?
3. Which file comes next, and which file contains the first theoretical lesson?
4. Which lab is guided and which demonstrates independent transfer?
5. Where is the project rubric, and when must you consult it?
6. Name five prohibited actions and explain why a paper exercise cannot establish live-tool proficiency.
7. Name at least three deferred topics and explain why they belong later.
8. What must be true before starting module 03? What is the next module's exact name?

You should be able to identify the correct paths and explain the learning sequence, safety and mastery requirements independently. Revisit any unclear section before proceeding. This orientation check does not replace the entry diagnostic or final module assessment.

**Next scheduled file:** `learning-notes.md`.

**First theoretical lesson after the learning-notes setup:** `01-decimal-binary-and-hexadecimal-place-value.md`.
