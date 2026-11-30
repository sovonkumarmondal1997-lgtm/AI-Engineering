# Assessed Project — Number Systems and Digital Data Representation

**Module:** 02 — Number Systems and Digital Data Representation  
**File:** `Projects/README.md`  
**Version:** 1.0  
**Learning level:** Beginner computing foundations; independent practical application  
**Project:** Decode a binary and hexadecimal data sheet  
**Estimated implementation time:** 3–4 hours, plus any remediation  
**Status:** Orientation and entry contract; no learner result is pre-assessed.

## 1. Purpose and learning outcomes

This folder contains **one assessed project**, organized into three instructional files. It is not a collection of three separate projects. The project integrates the twelve theoretical lessons and both laboratories into an independently reproducible engineering report. You will interpret a fictional fixed-length binary instrument record according to a supplied representation contract, demonstrate your mathematical reasoning, identify invalid interpretations and document your verification.

A binary record is an ordered collection of bytes. The bytes alone do not identify their types, scale, signedness, field widths or byte order. A representation contract specifies these properties. Your task is to turn the declared fields into meaningful values without inventing information when data or metadata is absent. An independently reproducible report allows another person to repeat your calculations from the supplied fixture and schema, without needing access to your personal computer.

By the end of the assessed work, you should be able to:

- Establish an exact source record, byte count and nonoverlapping field map before decoding.
- Convert decimal, binary and hexadecimal representations and derive integer ranges.
- Apply fixed-width arithmetic and distinguish the exact result from the retained pattern, carry, borrow and overflow.
- Interpret fixed-point and IEEE binary32/binary64 representations, including their precision limitations and special values.
- Decode and re-encode UTF-8 and reject malformed sequences without guessing missing bytes.
- Apply numeric byte order field by field and evaluate file signatures at the specified offset.
- Calculate raw capacity with exact decimal and binary units and state assumptions about overhead.
- Independently verify conclusions, preserve source evidence, document discrepancies and make justified pass, fail or indeterminate decisions.

This is foundational engineering practice, not a production deployment, professional certification or actual customer engagement. There is no real instrument, packet capture or operational telemetry involved.

## 2. Folder navigation and study sequence

```text
Projects/
├── README.md
├── project-acceptance-criteria.md
└── 01-decode-a-binary-and-hex-data-sheet.md
```

The names above preserve the canonical curriculum. The listing is arranged in **reading order**, not alphabetical order. At curriculum development time, a scheduled file may not yet exist; do not create a substitute or begin assessed implementation until the official rubric and brief are available.

| Order | File | Purpose |
|---:|---|---|
| 1 | `README.md` (this file) | Establish project scope, entry rules, workflow, report and evidence requirements. |
| 2 | `project-acceptance-criteria.md` | Read the complete AC1–AC12 rubric, scoring rules, fresh variation and vetoes before implementation. |
| 3 | `01-decode-a-binary-and-hex-data-sheet.md` | Independently perform the actual project with Fixture C, its declared contract and required negative tests. |

Use the [module README](../README.md) for the wider learning sequence, [learning notes](../learning-notes.md) for competency and evidence records, and [laboratory orientation](../Labs/README.md) for safety and local tooling. The project report is your own work product, stored outside the canonical instructional folder.

```text
12 theoretical lessons + prerequisite evidence
                    |
             Guided laboratory A
                    |
         Independent laboratory B (score 2)
                    |
         Project orientation (this README)
                    |
          Read full acceptance criteria
                    |
     Independent project C: save attempt first
                    |
    Verify -> compare key -> remediate -> fresh test
                    |
      AC1–AC12 all 2 + both vetoes + fresh variation
                    |
        Practice remediation and final module gate
```

Do not interpret a completed reading step as a passed assessment. The later project brief provides the specific data, mathematical tasks and reference key; this guide intentionally does not disclose their solutions.

## 3. Prerequisites and readiness gate

Before starting the project, confirm independent competency in all core theory topics (score 2), completion of guided lab A and successful independent lab B. If any prerequisite is missing, review the appropriate lesson and demonstrate a fresh task before proceeding. Guided performance alone is at most score 1. Do not substitute a copied solution for independent transfer.

| Required foundation | Revisit if needed | Readiness evidence |
|---|---|---|
| Place value and base conversion | Lessons 01–02 | Explain conversion using weights and reverse the conversion. |
| Bits, nibbles, bytes and machine words | Lesson 03 | Distinguish a declared width from the number's minimal representation. |
| Decimal and binary units | Lesson 04 | Convert through exact byte counts, with correct unit symbols. |
| Unsigned and signed integer ranges | Lessons 05–06 | Derive endpoints and decode a pattern under both interpretations. |
| Binary arithmetic | Lesson 07 | Trace columns and distinguish carry/borrow from signed overflow. |
| Fractions and fixed-point | Lesson 08 | Calculate scale, range, step and representation error. |
| IEEE floating-point | Lesson 09 | Decode fields and classify all five value classes. |
| Character encoding | Lesson 10 | Encode/decode a multibyte scalar and reject malformed bytes. |
| Endianness and bit order | Lesson 11 | Apply base-256 weights in both orders without reversing bits. |
| Hex dumps and signatures | Lesson 12 | Locate offsets, reject truncation and compare a signature exactly. |
| Integrated guided workflow | [Guided lab A](../Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md) | Completed workings, checks and documented corrections. |
| Independent transfer | [Independent lab B](../Labs/02-independent-practice-and-evidence.md) | Fresh independent report, score 2 on assessed competencies and both vetoes passed. |

Record prerequisite status in your learning notes. If the preceding module evidence is missing, follow the module README's prerequisite process rather than asserting it has been completed. Know how to use an offline calculator, save a private note and distinguish supplied data from actual tool output. Shell navigation is required only if you choose authorized local inspection.

### Readiness declaration (learner fills in)

| Entry item | Status | Evidence or remediation needed |
|---|---|---|
| Core theory competencies independently demonstrated | Not assessed | — |
| Guided lab A complete, corrections understood | Not assessed | — |
| Independent lab B gate passed | Not assessed | — |
| Project rubric read and understood | Not assessed | — |
| Authorized private workspace or paper alternative ready | Not assessed | — |
| Safety and evidence rules understood | Not assessed | — |

Do not begin the assessed attempt until all applicable entry requirements are demonstrated. If a tool is unavailable, a paper workflow is permitted for the project; record the limitation honestly.

## 4. Project scope and boundaries

Fixture C, version 1, is a **28-byte original synthetic record** with 11 fields. It is supplied in the implementation brief with a complete schema and separate malformed cases. Use that exact fixture and its versioned contract, not a reconstruction from memory, Fixture A, Fixture B or the later final assessment. The earlier labs taught methods; their answers are not project evidence.

| Activity | Role | Independence requirement |
|---|---|---|
| Guided lab A | Learn a worked decoding process | Assistance allowed; not independent mastery by itself. |
| Independent lab B | Transfer to new data and a changed contract | Fresh task, score 2 and both vetoes. |
| Assessed project C | Produce a complete technical report and negative-test analysis | Independent attempt, all 12 criteria score 2, both vetoes and fresh variation. |
| Final module practical D | Fresh module-level assessment and authorized live inspection | Separate assessment; project success does not substitute for it. |

The project is deliberately manual and small. You are not expected to implement a binary parser, write software, train a model, use APIs, develop a network protocol, parse actual images, acquire cloud services or perform production security testing. No real client or production data is required. Do not infer real-world format compatibility or certification from this exercise.

### Independence rules

Use reference tables, formulas, earlier notes and your own calculator. Do not follow a guided answer line by line or consult the project's assessor key until you have saved or submitted the entire independent attempt. Record any assistance and the affected competency. If you have already seen the key, a corrected copy is not an independent demonstration: arrange a fresh variation and recompute without seeing its result. Do not ask an automated tool or another person to complete the report in your place.

## 5. Tools, safety and authorization contract

| Resource | Role | Required? |
|---|---|---|
| Supplied Fixture C and its schema | Immutable source of bytes and interpretation rules | Yes |
| Paper or private Markdown document | Workings, diagrams, report and evidence | Yes, either medium |
| Offline calculator | Check arithmetic and conversions | Optional support |
| Existing text editor | Prepare a private report | Optional if working on paper |
| Already authorized local byte viewer | Inspect a fresh data-only copy | Optional for this project |

Use a non-administrator personal or approved account, and a fresh disposable private folder or paper workspace. No software installations, programming dependencies, compilation, GPU, API access, online converter, cloud expense or external binary download is required. Never upload private byte sequences, logs or file paths to online converters. No internet access is needed to perform the project itself; previously saved reference notes suffice.

Before any local operation, identify your current directory, verify the target is your own newly created synthetic file, check for an existing name or ambiguous path and choose the correct shell. Stop on permission prompts, unexpected output, existing file collision, untrusted data or uncertainty about the target. Do not elevate privileges, bypass restrictions, inspect a disk or live memory, access another person's files, open or execute binary files as programs or images, or perform destructive actions. A file extension is not authorization. Do not use real telemetry, production records or captured network data as a substitute for the fixture.

If you opt into local inspection, use the exact project fixture and the authorized creation method in the guided laboratory as a reference, adapting the byte literals only to the official Fixture C under the brief's instructions. Check the byte list and length first. Never reuse an existing A or B file as C. If unable to safely create the file, use the paper listing instead. Inspect only the known synthetic data copy with the platform-native read-only method already introduced in the labs. Windows uses PowerShell `Format-Hex` with a literal path; Linux/macOS use `od -A x -t x1 -v` in the supported shell. Read the relevant local help and the lab orientation's platform references before running anything. These are inspection tools, not file validators.

The canonical fixture remains unchanged even during negative tests. Truncation and wrong metadata are investigated using supplied separate cases or paper copies, never by damaging a real file. Keep the working materials private. No deletion command is required; if cleaning up, use the GUI after confirming ownership, or retain the disposable workspace privately.

**If blocked:** record the reason, choose the manual alternative and mark optional project tool evidence `Not observed / pending`. Seek authorized access later if needed for the mandatory final module live practical. Never sacrifice safety for a score.

## 6. Implementation milestone map

The official implementation brief contains seven milestones. The following map tells you what work products to prepare; it does not replace the precise questions, data or acceptance rubric.

| Milestone | Objective | Required work product |
|---|---|---|
| P1 — Establish contract | Confirm source, length, offset coverage, widths, interpretation metadata | Scope declaration, immutable listing and field map |
| P2 — Number systems and capacity | Base conversion, nibbles, ranges, exact size and capacity verdict | Manual conversion and unit worksheet |
| P3 — Ordering and integer arithmetic | Decode both byte orders, demonstrate wrong order, compute four operations | Endianness diagram, bit-column traces and exact/stored comparisons |
| P4 — Fractional values | Fixed scale, range, resolution, rounding error, FP32/64 decoding and memory | Fixed-point worksheet and float field maps |
| P5 — Special encodings and text | Classify floats, explain rounding and approximation, decode/re-encode UTF-8 | Classification table, rounding explanation and Unicode payload map |
| P6 — Negative tests | Evaluate five required failure/uncertainty cases | Decision table with raw evidence and rationale |
| P7 — Reproduce and review | Verify all fields, compare after submission, record errors and self-review | Independent checks, correction log, acceptance matrix and safe cleanup declaration |

Start with the contract. Do not compute a value until you can identify the source bytes, required width and relevant metadata. Keep exact values throughout calculations; round only where a specified representation or display requires it. In P3 distinguish interpretation of an operand as signed from any explicitly requested reuse of its raw byte as unsigned. In P4 and P5 use the declared floating-point format and rounding policy; do not assume every software environment behaves identically. In P6, negative tests are intentional, synthetic variations: an invalid record is not evidence of real data corruption.

Suggested pacing: spend the first portion establishing the field map, the middle portion on numerical and text tasks, and reserve the final portion for negative tests, independent checks and report review. The 3–4 hour estimate is a planning guideline, not a deadline or pass criterion. Remediation may take longer.

## 7. Verification methodology and reasoning patterns

Verification is a second reasoning route, not merely reading the same calculation twice. Perform the first calculation manually, show the intermediate steps and then check with a method appropriate to the field. A calculator can support checking but does not replace the workings. A matching final number without a correct interpretation is insufficient.

| Topic | Primary method | Independent check |
|---|---|---|
| Base conversion | Sum positional weights | Convert back and compare exact bits/hex nibbles |
| Signed integers | Unsigned code minus modulus if sign bit is set | Negative most-significant-bit weight |
| Endianness | Base-256 weighted sum | Reconstruct the logical hexadecimal word in the declared order |
| Binary arithmetic | Bit-column carry or borrow trace | Exact decimal result, range test and nonnegative modulo residue |
| Fixed-point | Decode integer then apply scale | Fractional weights or inverse scale and range check |
| Normal binary32/64 | Extract sign, biased exponent and fraction; evaluate formula | Reconstruct fields and compare original logical bits |
| Special floating-point values | Exponent/fraction classification | Check the field boundaries independently |
| UTF-8 | Strip prefixes and combine payload bits | Re-encode the scalar values and compare exact bytes |
| Digital units | Convert through exact bytes | Inverse conversion and comparison in common units |
| Signature | Compare at the declared offset, byte by byte | Check required length and each expected byte |

### 7.1 Essential boundary checks (reference, not project solutions)

For an ordinary n-bit unsigned value, the representable interval is $0$ through $2^n-1$. For n-bit two's complement, it is $-2^{n-1}$ through $2^{n-1}-1$. The width must be declared. Under a specified modular arithmetic model, a retained unsigned code is $R=E\bmod 2^n$, where $E$ is the exact result. The mathematical overflow decision depends on the intended signed or unsigned range, not the stored pattern alone.

For a byte field starting at offset $o$ with positive width $w$ in a contiguous record of length $L$, require $o\ge 0$ and $w\le L-o$ (with $o\le L$). Equivalently $o+w\le L$. The last occupied offset is $o+w-1$. Check completeness before attempting interpretation. Across the whole field map, compare every start with the preceding end plus one; do not simply sum widths and assume no overlaps.

The numeric unit reference is $1\text{ kB}=1000\text{ B}$ and $1\text{ KiB}=1024\text{ B}$. Use the original exact bytes to compare capacity. Raw element storage excludes metadata, headers, padding or allocator overhead unless specified.

For binary fixed-point, $x=I/2^f$ and step $2^{-f}$, with integer $I$ interpreted as declared. A rounded value is not necessarily the exact target; report the rounding policy and signed error (stored minus exact). For IEEE normal finite values, $x=(-1)^s(1+F/2^p)2^{e-B}$; for nonzero subnormals use $F/2^p$ and exponent $1-B$. Zero and all-ones exponent encodings require classification before using a finite-value formula. Review lessons 08–09 for the exact definitions rather than treating these short reminders as the full procedure.

### 7.2 Miniature orientation example (not Fixture C)

Suppose a separate teaching listing contains four bytes, `19 02 41 00`, at offsets `00`–`03`. A schema declares a two-byte unsigned little-endian field at offset zero. Its bytes are `19 02`, which give $25+2\times256=537$. Independently reconstruct the logical word `0219`: $2\times256+1\times16+9=537$. The field occupies offsets 0 and 1, and the two checks agree. If the schema is absent, the same bytes might be big-endian, yielding $25\times256+2=6402$; the intended value is then unknown. These are derived results from a supplied synthetic example, not observed machine data.

A second field starting at offset 3 with length 2 would require five bytes from the record origin; only four are available. Reject the complete-field decode. Do not fill the missing byte with zero, even though the last available byte happens to be zero. This small example illustrates the standard of explanation, not an answer to any project field.

### 7.3 Handling discrepancies

1. Preserve the original attempt, source bytes, declared schema and any actual tool output.
2. Identify whether the discrepancy is in transcription, base, offset, field width, signedness, endianness, scale, rounding, encoding or an inappropriate comparison.
3. Recompute using an independent method. If the tool's representation or behavior is unclear, review its documented contract or mark the result unknown.
4. Record the initial result, corrected result, explanation and evidence. If unresolved, mark the criterion pending; do not force the answer to match the key.
5. After remediation, demonstrate a new variant rather than merely repeating the corrected solution.

## 8. Negative testing and uncertainty

A negative test checks that a method rejects or correctly qualifies invalid inputs. The implementation brief supplies five required cases; retain their exact definitions and report each separately. Treat an intentional wrong-order calculation as a metadata error, not proof of corrupt bytes. Do not assign meaning to data without an adequate schema. A truncated field remains unavailable; do not fabricate missing values.

| Decision | Meaning in this project |
|---|---|
| Pass | The specifically declared check succeeds for the supplied data. |
| Fail | The specifically declared requirement is not met, e.g. missing required bytes. |
| Indeterminate | Necessary metadata or evidence is missing; the claim cannot be established. |

These decisions are about the **check**, not a learner grade. A successful negative test may correctly report a failed input contract. Record both the input verdict and whether your method handled it correctly. An exact PNG signature match at the required offset does not establish complete PNG structure, authenticity, integrity or safety. A UTF-8 prefix may be incomplete or otherwise invalid; a byte value is not necessarily a complete character. Keep explanations limited to the supplied evidence and relevant rules.

## 9. Required report and work products

Prepare one Markdown report or one paper notebook with organized sections. If using photographs/scans of your own paper calculations, make them legible and identify the relevant pages; do not include private identifying details. These are learner-generated work products, **not new canonical curriculum files**. You may use a private name such as `fixture-c-project-report.md` in a separate working folder. Do not modify any instructional file or fixture.

| Report section | What to include |
|---|---|
| Scope and source version | Synthetic origin, fixture version, purpose, independent attempt date and environment |
| Exact fixture listing and contract | Immutable byte listing, all metadata, source location, expected record length |
| Offset/width table | All fields, hex/decimal offsets, widths, end offsets, exact bytes and boundaries |
| Numerical calculations | Base conversions, ranges, capacities, arithmetic traces, exact and stored results |
| Text and floating-point details | Sign/exponent/fraction diagrams, fixed-point scale, UTF-8 payloads, re-encoding |
| Negative tests and uncertainty | Five required cases, input check decisions, rationale, what remains unknown |
| Verification | A second reasoning route for every field and critical calculation |
| Actual evidence and corrections | Evidence labels, actual optional inspection output, discrepancies, revisions and retest |
| Acceptance self-review | AC1–AC12, evidence pointers, scores, both vetoes, fresh variation and status |

Use meaningful headings, units on quantities, explicit bases and leading zero padding where the width requires it. A report must stand on its own: another assessor should be able to reproduce the result from your exact source, field schema, formulas and workings without your private machine. A screenshot of a calculator result alone is not enough.

### 9.1 Blank field worksheet

Complete one row per field in the official schema. The empty row below is a template, not evidence of completed work.

| Field ID | Start offset (hex/dec) | Width (B) | End offset | Raw bytes | Contract | Decoded result and unit | Working / second-check location | Status |
|---|---|---:|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | Not assessed |

For a nonnumeric field, write `N/A — reason` for irrelevant properties, not an invented numeric interpretation. Label every required but unspecified property `Unknown — reason`. For arithmetic, additionally record the operation, operand interpretations, declared width, exact mathematical result, column trace, stored code, decoded stored result, carry or borrow and overflow verdict under the intended interpretation.

### 9.2 Blank negative-test worksheet

| Case ID | Supplied input and contract | Expected rule | Actual derived or observed result | Input decision | Rationale / unknowns | Method check |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Not assessed |

Expand to cover all five cases from the brief, including each signature sample where applicable. Before checking the assessor key, preserve your own result. Expected reference values remain supplied rather than observed.

## 10. Evidence integrity and reproducibility

Use the same evidence vocabulary as the labs. One report may contain all four categories; label each claim at the point where it is made.

| Label | Meaning | Example |
|---|---|---|
| Supplied / synthetic | Teaching input or stated expected answer | The official Fixture C byte listing and schema |
| Derived / inferred | Conclusion obtained by documented reasoning from the input | Manual numerical decode or calculated capacity |
| Observed | Actual output or behavior witnessed in an authorized environment | Your own read-only inspection output from a newly created synthetic file |
| Unknown | Missing, ambiguous or unverified information | Intended signedness when no interpretation contract is supplied |

A locally created fixture has synthetic origin even when you actually observe the viewer output. Paper calculations are valid derived evidence but are not live tool observations. Do not copy author-side tests, reference transcripts, earlier lab outputs or expected answers into an observed field. Mark `Not observed — manual exercise` when appropriate. If using a tool, record its actual version and environment, exact command or action, observed bytes and any discrepancy. Redact personal names, private paths and identifiers in shareable evidence, but retain original synthetic bytes and relevant technical information.

### 10.1 Evidence record template

```text
Evidence ID:
Date and environment (paper / authorized platform, tool version if used):
Source / fixture version:
Origin label (supplied/synthetic, derived, observed, unknown):
Field or test ID:
Exact bytes and offsets:
Width, signedness, scale, encoding, byte order (or N/A / unknown + reason):
Manual calculation and intermediate steps:
Independent verification method and result:
Expected reference (only after independent attempt):
Actual observation (or Not observed — reason):
Discrepancy, limitations and correction:
Assistance received (if any):
Fresh retest evidence location:
```

### 10.2 Correction log template

| Issue ID | Initial result and evidence | Root cause | Correction and independent check | Fresh variant / retest | Status |
|---|---|---|---|---|---|
| — | — | — | — | — | Not assessed |

Do not silently replace an incorrect attempt. Preserve a dated initial version in your private workspace and keep the correction trail. If no discrepancies are found, record the checks actually performed rather than inventing errors or asserting that no error is possible. State at least two meaningful limitations, such as the synthetic source, raw-only size assumptions, absent real-world metadata, or the absence of actual tool inspection when relevant.

## 11. Acceptance, fresh variation and remediation

Read `project-acceptance-criteria.md` before implementation. That file owns the complete rubric; the following summary does not replace the individual criterion definitions or evidence requirements.

| Score | Meaning |
|---:|---|
| 0 | Absent, incorrect or cannot demonstrate the required competency. |
| 1 | Partially correct or can perform only with guidance. |
| 2 | Independently correct, explained and supported by reproducible evidence. |

The project has 12 criteria (AC1–AC12). Maximum score is $12\times2=24$. Acceptance requires **24/24, each criterion at 2, both vetoes passed and a fresh variation completed**. A high total cannot compensate for a failed safety or evidence-integrity veto. No row is pre-passed. Unassessed or unresolved requirements remain pending rather than being counted as successful.

- **Safety veto:** unauthorized access, elevation to bypass restrictions, executable-file opening or destructive actions fail the gate regardless of the numerical score. Stop, remediate safely and attempt fresh work only within the authorized boundary.
- **Evidence-integrity veto:** fabricated observations, synthetic data represented as live, hidden unresolved discrepancies or copied answers presented as independent work fail the gate. Record the real evidence and re-demonstrate competency honestly.

After completing and saving the independent attempt, use the assessor key to compare results. Correct mistakes with an explanation and independent verification; demonstrate fresh variants of any missed competency. Arrange blind verification where possible: a reviewer can replace one numeric field and one UTF-8 or signature case. If working alone, prepare a fresh variant before seeing its expected result, use two independent methods and label the result self-assessed, not externally validated. Fresh variations use separate paper inputs or authorized synthetic copies, not modifications to the canonical fixture.

| Acceptance record | Status | Evidence location |
|---|---|---|
| AC1–AC12 (expand in rubric) | Not assessed | — |
| Safety veto | Not assessed | — |
| Evidence-integrity veto | Not assessed | — |
| Fresh variation | Not assessed | — |
| Optional project live inspection | Not observed | — |
| Project acceptance | Pending | — |

Optional live inspection is tracked separately and is not required to pass the conceptual and numerical project rubric. The final module practical has a mandatory authorized live-tool requirement. A paper-only project or an earlier laboratory transcript does not establish final live-tool mastery; if blocked, mark the final gate pending. A project pass also does not by itself establish Stage 0 completion.

## 12. Orientation checklist and next-file handoff

Before opening the implementation brief, demonstrate the following using your own explanation:

- [ ] I can explain why the folder contains one project and three instructional files.
- [ ] I can identify the prerequisite theory and lab evidence required for entry.
- [ ] I understand why Fixture C and its exact contract must be preserved separately from A and B.
- [ ] I know which activities require independent work and when the assessor key may be opened.
- [ ] I can describe the seven project milestones and required report sections.
- [ ] I can identify at least five prohibited actions and describe the safe paper fallback.
- [ ] I can distinguish supplied, derived, observed and unknown evidence with examples.
- [ ] I can explain a second verification method and why a corrected answer alone does not prove mastery.
- [ ] I understand 24/24, the two independent vetoes and the fresh-variation requirement.
- [ ] I can explain why optional project inspection differs from mandatory final live-tool assessment.
- [ ] I have read the full acceptance rubric before starting implementation (pending until that file is available and read).

This checklist is a readiness aid, not another project score. No boxes are preselected. Resolve gaps before beginning the independent project. The next scheduled file is `project-acceptance-criteria.md`; read it before `01-decode-a-binary-and-hex-data-sheet.md`. After project acceptance, complete the module's practice questions, remediate misses and attempt the independent final knowledge and practical mastery gates.

### Engineering relevance

The method used here is a miniature version of schema validation, binary-format debugging, data ingestion verification and representation-aware incident analysis. In later software, data and AI engineering, these skills help distinguish malformed inputs from incorrect schema assumptions, prevent signedness and precision errors, and make technical decisions reproducible. This project establishes the foundation; production parsers, security controls, model serialization and distributed systems are later learning topics.
