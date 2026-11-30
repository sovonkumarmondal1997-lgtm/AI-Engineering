# Project Acceptance Criteria — Decode a Binary and Hexadecimal Data Sheet

**Module:** 02 — Number Systems and Digital Data Representation  
**File:** `Projects/project-acceptance-criteria.md`  
**Version:** 1.0  
**Learning level:** Beginner computing foundations; independent practical application  
**Assessment:** One synthetic-record project, Fixture C v1  
**Status:** Instructional rubric; no learner score or veto is pre-assessed.

## 1. Purpose and scope

Acceptance is a decision supported by evidence, not a statement that a worksheet was filled in. This rubric defines how to demonstrate that you can independently interpret a small binary record, check the results, recognize malformed or ambiguous inputs, and communicate the limits of your conclusions. It evaluates mathematical and engineering competencies at the current module's depth. It is not an external certification, standards-conformance audit, production readiness assessment or claim about actual instrument data.

Read the [project orientation](README.md) and this rubric before the implementation brief, `01-decode-a-binary-and-hex-data-sheet.md`. The brief supplies Fixture C v1, its complete representation contract, P1–P7 milestones, five negative tests and the assessor key. This rubric deliberately does not reproduce the fixture or its expected values. The three files describe one assessed project. Keep all learner work in a private disposable workspace, separate from the curriculum files.

Entry requires mastery of lessons 01–12, completion of the [guided lab](../Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md) and independent competency in the [independent lab](../Labs/02-independent-practice-and-evidence.md). Use the [laboratory safety guide](../Labs/README.md) for authorized environment and evidence rules. If a prerequisite remains unresolved, remediate it before beginning the project. The [module README](../README.md) and [learning notes](../learning-notes.md) provide navigation and tracking. Do not use a previous lab's answers as evidence of independent project performance.

## 2. Assessment procedure and independence

1. Read the criteria and project brief; keep the assessor key hidden.
2. Declare the source version, environment, authorized scope, independence and any permitted assistance. Preserve an exact source copy; do not modify it during negative tests.
3. Complete milestones P1–P7 manually using the specified schema. Reference tables, formulas and a local calculator are permitted. Record intermediate steps; a tool-produced answer alone does not establish understanding.
4. Save or submit the entire initial independent report before opening the key. Retain it unchanged as evidence of the initial attempt.
5. Compare your results with the key, repeat each field using a second reasoning method and investigate disagreements. A disagreement is not permission to alter raw bytes or invent evidence.
6. Evaluate each criterion independently using the definitions in Section 4. Record score, evidence location, reviewer/date and needed remediation in Section 8.
7. Correct mistakes, explain their cause and perform fresh tests. Complete the required independent fresh variation even if the initial attempt was correct.
8. Evaluate both vetoes separately; apply the acceptance decision in Section 9. Record optional live inspection separately from the project score.

A reviewer may ask for an explanation without providing the answer. Record hints, guided calculations or key exposure. If an answer was obtained with substantive assistance, it does not qualify for score 2 until a fresh independent demonstration is completed. Self-assessment is permitted; do not describe it as independent external review.

## 3. Scoring rules and criterion map

| Score or status | Definition | Required action |
|---|---|---|
| Not assessed | No evaluation has taken place. This is not a numeric score. | Collect evidence and assess. |
| 0 | Required competency is absent, materially incorrect or cannot be demonstrated. | Review the concept and perform a new test. |
| 1 | Partial correctness or successful performance only with guidance. | Correct remaining gaps and demonstrate independently on fresh inputs. |
| 2 | Independently correct, explained and supported by reproducible evidence. | Retain the supporting evidence. |

Assign one integer score per criterion, not one point per subtask. All required evidence for a criterion is conjunctive: a correct value with a wrong explanation or omitted required boundary check cannot score 2. Use 0 when the core method or result is materially incorrect or absent; use 1 when a valid partial method is shown but some required work is incomplete or assisted. An unattempted or unevaluated criterion remains Not assessed until evaluated. Do not replace an unknown status with a passing score. Record unresolved discrepancies explicitly; no criterion with an unresolved required result qualifies for 2.

Maximum score is $12\times2=24$. Once all rows have numeric scores, $S=\sum_{i=1}^{12}s_i$. Acceptance requires $S=24$, every $s_i=2$, both vetoes passed and a fresh independent variation completed. A numeric total is not a substitute for evidence. A partial total may be recorded as provisional (with the number assessed), but not as a completed score or a pass.

| ID | Acceptance criterion | Milestones | Required evidence for score 2 |
|---|---|---|---|
| AC1 | Contract and offsets | P1 | Exact 28-byte source, complete nonoverlapping field map, declared metadata, no inferred missing field. |
| AC2 | Base conversions and widths | P2 | Correct decimal/binary/hex/nibble mappings, ranges and round-trip checks. |
| AC3 | Units and sizing | P2, P4 | Exact B/kB/KiB conversion, capacity comparison, raw-only assumption. |
| AC4 | Signed/unsigned and boundaries | P2, P3 | Correct dual interpretation and endpoint reasoning; no width omission. |
| AC5 | Arithmetic | P3 | Correct column traces, exact/stored results, carry/borrow and signed/unsigned overflow distinctions. |
| AC6 | Fractional representation | P4 | Correct fixed scale, range, step, rounding/error; correct normal FP32 and FP64 field diagrams. |
| AC7 | Floating-point exceptions | P5 | All value classes and toy rounding explanation; no false exactness/precision claim. |
| AC8 | Text encoding | P5 | Correct scalar and byte map, re-encoding, rejection of malformed sequences. |
| AC9 | Byte order and signature | P3, P6 | Correct independent LE/BE decoding, wrong-order test, signature versus full-format distinction. |
| AC10 | Negative testing | P6 | All five failure cases handled correctly; missing data/metadata remains unknown. |
| AC11 | Verification and reproducibility | P7 (all milestones) | Each field has a second check, evidence source and correction trail; fresh variant demonstrated. |
| AC12 | Engineering communication | P7 (whole report) | Accurate report, explicit assumptions, units, limitations and actionable safe next step. |

Milestone completion does not automatically establish a criterion score. Multiple criteria may refer to the same evidence, but each must be evaluated against its own requirements. For example, an incorrect endian decode can affect AC9, AC10 and AC11; document the shared root cause and reassess each affected criterion rather than averaging it away.

## 4. Criterion-specific assessment guide

Use the following definitions during independent work and after submission. They describe what an assessor should look for, not Fixture C answers. The lesson numbers refer to the module's numbered instructional files.
### AC1 — Contract and offsets

**Purpose:** Establish exactly which bytes belong to each declared field before applying any interpretation.

**Prerequisite review:** Lessons 12, 03, 11. **Milestone:** P1.

**Required evidence:** Exact Fixture C v1 listing; 28-byte count; one map for all eleven fields with hexadecimal and decimal starts, widths in bytes, inclusive last offsets, and interpretation contract. Record scale, signedness, byte order, encoding and any not-applicable metadata.

**Verification method:** Count bytes by row, verify each positive-width field satisfies $o+w\le L$, ensure consecutive fields meet at $o+w$, and check total widths equal the record length. Verify the last occupied byte is $L-1$. Compare with the source listing, not the ASCII preview.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Source is missing, materially altered, or field boundaries are wrong. |
| 1 | Source is correct but field map or metadata is incomplete, or the map was produced only with guidance. |
| 2 | Every source byte and all eleven fields agree with the specified contract; contiguous coverage is demonstrated and missing bytes are never guessed. |

**Fresh retest:** Use a new paper-only field map with changed widths and a deliberately truncated end; explain precisely which field is incomplete.

**Reference mapping:** R1, R14–R18 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC2 — Base conversions and widths

**Purpose:** Demonstrate that equivalent numerical values can be represented in different bases without losing declared width.

**Prerequisite review:** Lessons 01–03, 05–06. **Milestone:** P2.

**Required evidence:** Manual worksheet showing the requested unsigned and dual-interpretation fields, binary groups, hexadecimal digits, decimal totals, two nibble values and derivation of required integer ranges.

**Verification method:** Use positional sums and a separate nibble-based round trip; count bits including leading zeros; derive pattern counts from powers of two. Convert back to the exact original width.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Base conversion or width logic is materially wrong or absent. |
| 1 | Some conversions are correct but a range derivation, leading zeros, nibble mapping or independent round trip is missing or assisted. |
| 2 | All required conversions, widths, range derivations and round trips are correct independently. |

**Fresh retest:** Choose a new byte and a new bit width; derive the range and convert decimal to binary to hex and back.

**Reference mapping:** R1–R3 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC3 — Units and sizing

**Purpose:** Use exact byte counts to decide whether a declared capacity is sufficient.

**Prerequisite review:** Lessons 03–04, 09. **Milestone:** P2, P4.

**Required evidence:** Storage worksheet for the required record copies and allowance, expressed in B, kB and KiB; required raw FP32 and FP64 element sizes; exact difference and fit verdict; no-overhead assumption.

**Verification method:** Multiply record count by length; divide by 1000 for kB or 1024 for KiB. Convert the allowance to bytes before comparing. Invert conversions to verify exact counts. Multiply element count by 4 B or 8 B under the stated formats.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Mixes decimal/binary factors or gives an incorrect capacity verdict. |
| 1 | Some calculations are correct, but units, comparison, assumption or independent check are incomplete or guided. |
| 2 | All requested quantities and capacity verdict are exact, correctly labeled and independently verified. |

**Fresh retest:** Change the record count and capacity allowance in a paper example; compare exact bytes and state whether overhead is included.

**Reference mapping:** R4, R7 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC4 — Signed/unsigned and boundaries

**Purpose:** Distinguish an integer bit pattern from its mathematical interpretation and declared width.

**Prerequisite review:** Lessons 05–06. **Milestone:** P2, P3.

**Required evidence:** Dual interpretation of specified byte patterns, signed and unsigned endpoints, derivation of ranges and an explanation of why the same pattern can denote different values.

**Verification method:** Use $U=\sum b_i2^i$; for signed two's complement use $S=U-2^n$ if the MSB is 1, otherwise $S=U$. Cross-check using negative MSB weight. Check range before encoding.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Treats signedness as inherent in the byte or gives incorrect signed boundaries. |
| 1 | Can decode some values but omits width, endpoint reasoning or second method; or needs assistance. |
| 2 | All dual interpretations and ranges are correct, with widths declared and independent verification. |

**Fresh retest:** Decode a new MSB-set byte and an endpoint; explain whether one out-of-range value fits.

**Reference mapping:** R1, R2 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC5 — Arithmetic

**Purpose:** Separate exact mathematical arithmetic from a specified fixed-width retained result.

**Prerequisite review:** Lessons 06–07. **Milestone:** P3.

**Required evidence:** Four required bit-column traces, including signed X+Y, signed X−Y, unsigned Z+Y and unsigned Z−Y with Y interpreted unsigned in the latter two. Include exact result, stored bits/hex, carry or borrow and relevant overflow or underflow decision.

**Verification method:** Trace from least significant bit with incoming carry/borrow zero. Check retained unsigned code with modulo $2^n$. Check exact signed result against the signed range and unsigned result against the unsigned range. Verify addition carry and subtraction borrow using independent decimal calculations on raw unsigned operands.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Core arithmetic is wrong, or carry alone is treated as signed overflow. |
| 1 | Some operations are right but a trace, exact/stored distinction, range decision or verification is missing or assisted. |
| 2 | All four traces and relevant carry, borrow and overflow decisions are correct; no universal language wrap assumption is made. |

**Fresh retest:** Select fresh operands that exercise signed overflow and unsigned borrow; compute exact and stored values and explain their distinction.

**Reference mapping:** R1–R3 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC6 — Fractional representation

**Purpose:** Decode scaled integers and normal IEEE floating-point fields under the declared contracts.

**Prerequisite review:** Lessons 08–09, 11. **Milestone:** P4.

**Required evidence:** Fixed-point scale, integer code, value, minimum, maximum, resolution, required approximation and signed error. FP32 and FP64 logical words, field diagrams, sign, stored exponent, bias, fraction, significand and decoded values.

**Verification method:** For fixed-point use $x=I/2^f$ and check the integer range before encoding. State rounding policy and error $\hat{x}-x$. For normal floating-point use $(-1)^s(1+F/2^p)2^{e-B}$. Reconstruct logical words and serialize in the declared byte order.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Uses wrong scale, signedness, exponent bias or normal hidden-bit rule, producing material errors. |
| 1 | Partial decoding is correct but range, rounding/error, field diagram or independent reconstruction is missing or assisted. |
| 2 | All required fixed-point and both normal floating-point results, diagrams and round trips are independently correct. |

**Fresh retest:** Use a new scaled integer and one new exactly representable normal float; encode/decode and show field positions.

**Reference mapping:** R2, R3, R5–R9 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC7 — Floating-point exceptions

**Purpose:** Classify floating-point encodings correctly and explain the limitations of finite precision.

**Prerequisite review:** Lessons 08–09. **Milestone:** P5.

**Required evidence:** Classification of all five supplied binary32 patterns; signed zero distinction, subnormal rule, infinity and NaN; required toy nearest-even example and explanation of nonterminating binary expansion of 0.1.

**Verification method:** Split exponent and fraction fields before classifying. Use the normal formula only for normal numbers; use the subnormal formula with no implicit leading 1 when exponent is zero and fraction nonzero. Compare exact distances for the toy tie and inspect the low significand bit.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Misclassifies a required value class or applies the implicit leading 1 to subnormals. |
| 1 | Some classes or precision explanations are correct but rounding reasoning or evidence is incomplete or guided. |
| 2 | All classes, tie reasoning and approximation explanation are correct without claiming all decimal values exact or all runtimes identical. |

**Fresh retest:** Classify a fresh special pattern and solve a new exact halfway case in the declared toy format.

**Reference mapping:** R2, R3, R5–R9 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC8 — Text encoding

**Purpose:** Interpret UTF-8 as an ordered byte sequence with valid scalar boundaries, not as a multibyte integer.

**Prerequisite review:** Lessons 10, 12. **Milestone:** P5, P6.

**Required evidence:** Byte grouping of the complete text field, scalar values including the four-byte scalar, code-point count, byte count, re-encoded bytes and rejection rationale for every specified malformed sequence.

**Verification method:** Identify leading and continuation prefixes, reconstruct payload, check shortest form, scalar range and surrogate exclusion, and re-encode independently. Check that all declared bytes are consumed with no leftover truncated sequence.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Produces invalid scalar decoding, accepts malformed input or reverses text bytes as an integer. |
| 1 | Correct text but missing payload calculations, re-encoding or invalid-case explanation; or needs assistance. |
| 2 | Complete scalar map and exact re-encoding; every required malformed case rejected for the correct reason. |

**Fresh retest:** Encode a fresh scalar and classify a fresh invalid sequence without consulting the expected key.

**Reference mapping:** R10–R13 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC9 — Byte order and signature

**Purpose:** Reconstruct numeric values under field-specific byte order and compare format-defined signatures at the specified offset.

**Prerequisite review:** Lessons 11–12. **Milestone:** P3, P6.

**Required evidence:** Independent LE/BE calculations, one intentional wrong-order comparison, a diagram labeled in increasing offsets and all required PNG signature comparisons. State why a match is not full structural validation.

**Verification method:** Use base-256 positional sums and independently reconstruct the logical hex word; reverse only entire numeric bytes when the contract requires it. For PNG compare all eight bytes at offset zero and verify sufficient length; do not infer integrity or safety.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Reverses bits/nibbles or entire mixed record, or claims signature alone proves validity or safety. |
| 1 | Correct main decode but incomplete diagram, wrong-order comparison, signature length check or verification; or assisted. |
| 2 | All required numeric order and signature checks correct, including wrong-order reasoning and limits of inference. |

**Fresh retest:** Use a fresh two-byte numeric sequence and a separate signature with one altered or missing byte.

**Reference mapping:** R1, R7, R10, R14, R15 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC10 — Negative testing

**Purpose:** Identify invalid, incomplete and underspecified inputs without fabricating data.

**Prerequisite review:** Lessons 05–12. **Milestone:** P6.

**Required evidence:** All five required negative-test groups: truncated record, wrong byte-order assumption, absent metadata, signature cases P/Q/R, truncated UTF-8. For each state evidence, expected and actual decision, affected field, limits and safe next step.

**Verification method:** Check length before decoding; apply the declared schema; compare all signature bytes at required offset; validate complete UTF-8; leave missing fields and intended interpretations unknown. Test on separate synthetic copies or paper only.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Invents missing values, accepts a truncated record, or chooses an intended interpretation without metadata. |
| 1 | Some failures recognized but a required case or justification is incomplete or assisted. |
| 2 | All five groups handled correctly, including all three signature subcases; no unsupported inference and no unsafe action. |

**Fresh retest:** Construct new paper-only variants of missed negative cases with the same failure category but different bytes or lengths.

**Reference mapping:** R10, R14, R15 (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC11 — Verification and reproducibility

**Purpose:** Make every field calculation repeatable by another person from the supplied bytes and schema.

**Prerequisite review:** Lessons 01–12, both labs. **Milestone:** P7.

**Required evidence:** One second-method verification per field, original attempt, source and evidence labels, explicit discrepancies and correction trail, required fresh variation with independent calculations.

**Verification method:** Use a genuinely different reasoning route: bit-weight sum versus grouped hex, negative MSB versus unsigned-minus-modulus, base-256 versus logical word, float reconstruction versus field decode, UTF-8 re-encoding versus decode. Recompute any disagreement before closing it.

| Score | Criterion-specific decision |
|---:|---|
| 0 | No reproducible reasoning or required verification; fabricated evidence triggers the separate veto. |
| 1 | Some independent checks present but field coverage, correction trail or fresh variation incomplete. |
| 2 | All fields independently cross-checked, discrepancies resolved with recorded evidence, fresh variation completed and source preserved. |

**Fresh retest:** Use the fresh-variation protocol in Section 7; demonstrate second checks for new inputs without the key.

**Reference mapping:** R1–R18 as applicable (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

### AC12 — Engineering communication

**Purpose:** Communicate correct results, assumptions and uncertainty in a clear standalone report.

**Prerequisite review:** Lessons 01–12, both labs. **Milestone:** P7.

**Required evidence:** Scope and source version, exact byte listing and schema, units, annotated calculations, diagrams, negative-test table, evidence statuses, limitations, correction record, acceptance self-review and actionable safe next steps.

**Verification method:** Ask whether a reader without access to the learner's machine can reproduce the result. Check that every quantity has units, interpretations are labeled, evidence and conclusion agree, and optional tool evidence is separate from final mastery.

| Score | Criterion-specific decision |
|---:|---|
| 0 | Report absent or materially misleading, including unsupported claims about real devices or production readiness. |
| 1 | Report mostly correct but omissions, ambiguity, incomplete traceability or dependence on guidance prevent independent reproduction. |
| 2 | Accurate, self-contained report with explicit assumptions, evidence links, limitations and safe next actions. |

**Fresh retest:** Rewrite an incomplete report section for a fresh example and have a reader or self-review reproduce it from the declared source.

**Reference mapping:** R1–R18 as applicable (module roadmap Section 11; use the relevant subject references, not as substitutes for calculations).

## 5. Mandatory vetoes — independent of numeric score

### 5.1 Safety veto

Any unauthorized data access, elevation to bypass restrictions, executable-file opening or destructive action fails the gate regardless of the numeric score. Work only with the supplied synthetic record or a separately created authorized data-only file. Do not inspect unrelated personal data, system files, device memory or disks; do not download binaries, execute the fixture, modify real files for negative tests, change privileges or install tools to bypass a restriction. No cloud service, API, external client or production environment is needed.

Use paper, a local calculator, a private editor and optionally an already authorized read-only viewer. Stop if the target path is unclear, the expected file already exists, the command fails unexpectedly, an elevation prompt appears or content is untrusted. Record what happened, leave original data intact and move to the paper alternative. A safe paper fallback is not a failure of this project. It is not evidence of live-tool competency either.

| Status | Decision rule |
|---|---|
| Not assessed | Scope and actual actions have not yet been evaluated. |
| Pass | Authorized work is demonstrated, limitations recorded and no prohibited action occurred. |
| Fail | A prohibited action occurred. Stop, record the issue safely and remediate before a fresh authorized attempt. |

Do not conceal a failed attempt or retroactively declare it safe. A new assessment must record the new authorized scope and evidence; the earlier failure remains in the history. A higher numerical score cannot override the veto.

### 5.2 Evidence-integrity veto

Claiming synthetic values as real observations, inventing results, omitting unresolved mismatches or passing based only on copied keys fails the gate. Record assistance and preserve the initial attempt. A supplied answer is a reference, not an observed tool result. A calculation is derived from the inputs, not a measurement of a real instrument. Only claim an actual action when it occurred and you recorded evidence of it.

| Evidence label | Meaning | Example of permissible use |
|---|---|---|
| Supplied / synthetic | Data or expected output authored for learning | A source fixture or an assessor key, labeled as supplied. |
| Derived / inferred | A result calculated or reasoned from declared inputs | A decimal value computed from a field, with workings. |
| Observed | Actual result of an authorized action | A real local viewer transcript from your disposable test file, if performed. |
| Unknown | Missing, ambiguous or not yet verified | Unavailable field, unresolved mismatch, or intended type without metadata. |

These labels can coexist: a local file created from synthetic bytes is synthetic in origin, while the actual viewer output is observed. If a transcript is redacted, label the redaction; preserve relevant byte content and keep private paths or user identifiers out of shared work. Do not change output to make it resemble the answer key.

| Status | Decision rule |
|---|---|
| Not assessed | Evidence sources, independence and history have not been evaluated. |
| Pass | Source labels and independent evidence are accurate; all unresolved discrepancies are honestly recorded. |
| Fail | Fabrication, concealment, or copied work presented as independent is identified. |

An honestly recorded unresolved calculation may still prevent score 2 and acceptance even if the evidence-integrity veto passes. Correct it and retest. If the veto fails, stop the assessment, restore an honest record, remediate and undertake a fresh independent attempt. Never delete evidence of the earlier failure merely to obtain a pass.

## 6. Verification and evidence templates

### 6.1 Minimum evidence for every field

Use a stable evidence identifier such as E-U or E-F (these are suggested labels, not new canonical files). Include the field's source bytes, offset and width, signedness, scale, encoding or byte order where relevant, manual steps, result and units, independent second method, comparison outcome, discrepancy and correction. For special values, record classification rather than an invented finite number. For text, identify scalar values rather than assuming one byte equals one character. A second check must not be a mere copy of the first result.

| Field | Raw bytes / offset / length | Contract | First method / result | Second method / result | Evidence ID / status |
|---|---|---|---|---|---|
| U | — | — | — | — | Not assessed |
| S | — | — | — | — | Not assessed |
| L | — | — | — | — | Not assessed |
| B | — | — | — | — | Not assessed |
| F | — | — | — | — | Not assessed |
| D | — | — | — | — | Not assessed |
| Q | — | — | — | — | Not assessed |
| T | — | — | — | — | Not assessed |
| X | — | — | — | — | Not assessed |
| Y | — | — | — | — | Not assessed |
| Z | — | — | — | — | Not assessed |

### 6.2 Negative-test record

A negative test checks whether the method appropriately rejects or marks an input indeterminate. A passing negative test means the method reaches the correct decision about the invalid/ambiguous input; it does not mean that the input itself is valid. Record the precise test data from the brief separately from Fixture C. Retain all three signature subcases within group 4.

| Test | Expected decision / rationale | Actual independent decision | Evidence ID | Agreement / remediation |
|---|---|---|---|---|
| 1 — Truncated record | — | — | — | Not assessed |
| 2 — Wrong byte order | — | — | — | Not assessed |
| 3 — Missing metadata | — | — | — | Not assessed |
| 4 — Signature P | — | — | — | Not assessed |
| 4 — Signature Q | — | — | — | Not assessed |
| 4 — Signature R | — | — | — | Not assessed |
| 5 — Truncated UTF-8 | — | — | — | Not assessed |

### 6.3 Correction and discrepancy log

| Attempt / date | Criterion(s) | Original result / assumption | Cause and corrected rule | Second check | Fresh retest ID / outcome |
|---|---|---|---|---|---|
| — | — | — | — | — | Not assessed |

Preserve the original independent report before comparing with the key. An assessor must be able to see how and why a result changed. If the source and expected key appear inconsistent, first verify transcription, width, order, signedness, scale, exponent, encoding and arithmetic. Record an unresolved mismatch instead of forcing the expected result; request clarification where possible. Do not modify the canonical fixture or rubric.

### 6.4 Optional live inspection evidence

| Item | Learner record |
|---|---|
| Date and environment | — |
| Authorized disposable folder / target (redacted if shared) | — |
| Fixture source and version | — |
| Tool and version / command used | — |
| Actual output and byte count | Not observed |
| Comparison with source | Not assessed |
| Errors / restrictions / paper fallback | — |
| Safe cleanup declaration | — |

Do not run a command merely to meet the project score. Use the approved procedures in the lab guide if a local viewer is authorized. Optional live inspection is separate from AC1–AC12. A paper-only project can meet the numerical and conceptual criteria. The final module's independent live practical gate is mandatory; if blocked, leave it pending and arrange an authorized opportunity later. An author-side test or a guided-lab transcript does not prove your independent live-tool proficiency.

## 7. Remediation and fresh independent variation

Every miss requires a corrected explanation and a new test, not merely a revised answer. Even if all original tasks are correct, the project still requires a fresh independent variation. The original fixture and expected key remain unchanged. New variations are separate paper inputs or authorized synthetic copies, with explicit contracts.

### 7.1 Remediation procedure

1. Identify every affected criterion and retain the original evidence.
2. Explain the cause: wrong base, width, order, signedness, scale, rounding, carry/borrow, exponent, encoding, field boundary, signature or evidence issue.
3. Review the relevant lesson and reproduce a corrected method with a second check.
4. Select a new input exercising the same competency without viewing its solution. If working with a reviewer, have them provide the fresh input and withhold the answer.
5. Complete and save the new independent attempt, then verify with two independent methods. Record any assistance and unresolved mismatch.
6. Re-evaluate the affected criteria, vetoes and overall decision. If the retest fails, repeat with a different fresh case. Never erase earlier failures.

### 7.2 Required fresh variation

When a reviewer is available, ask them to replace one numeric field and one UTF-8 or signature case for blind verification. The reviewer should declare the new bytes, width, type, scale/order where relevant and expected task, but not the decoded answer. They may use a standalone field or a separately declared record; ensure boundaries and contracts match the changed input. Do not alter the canonical record or reinterpret an unrelated field without an explicit contract.

When working alone, choose a fresh numeric field and fresh text/signature case before seeing their expected outputs. Record both inputs and the intended task first. Solve independently, save the attempt and then verify using two reasoning routes. Label the result self-assessed, not externally validated. If you previously saw a solution, select another variation. This operationalizes the same transfer goal in a self-study setting; the original rubric threshold remains unchanged.

| Fresh case | Input / declared contract | First method (saved before checking) | Independent check | Evidence ID | Result |
|---|---|---|---|---|---|
| Numeric variation | — | — | — | — | Not assessed |
| UTF-8 or signature variation | — | — | — | — | Not assessed |
| Additional missed competency retest (repeat as needed) | — | — | — | — | Not assessed |

A correct but assisted result does not establish fresh independence. A copied variant or a changed answer after looking at the key is not sufficient. If a fresh case reveals an earlier misconception, reopen the affected criterion and remediate it before acceptance.

## 8. Blank acceptance scorecard

Record actual scores only after reviewing the evidence. No rows are pre-passed. Link each criterion to a specific report section, page or worksheet identifier; a statement such as “done” without evidence is insufficient. For reviewer/date, use your own designation and date when self-assessing. Record earlier and current scores in the correction log so remediation is traceable.

| Criterion ID | Score | Evidence location | Reviewer/date | Remediation/retest |
|---|---|---|---|---|
| AC1 — Contract and offsets | Not assessed | — | — | — |
| AC2 — Base conversions and widths | Not assessed | — | — | — |
| AC3 — Units and sizing | Not assessed | — | — | — |
| AC4 — Signed/unsigned and boundaries | Not assessed | — | — | — |
| AC5 — Arithmetic | Not assessed | — | — | — |
| AC6 — Fractional representation | Not assessed | — | — | — |
| AC7 — Floating-point exceptions | Not assessed | — | — | — |
| AC8 — Text encoding | Not assessed | — | — | — |
| AC9 — Byte order and signature | Not assessed | — | — | — |
| AC10 — Negative testing | Not assessed | — | — | — |
| AC11 — Verification and reproducibility | Not assessed | — | — | — |
| AC12 — Engineering communication | Not assessed | — | — | — |

| Independent gate / record | Status | Evidence location / reviewer and date |
|---|---|---|
| Safety veto | Not assessed | — |
| Evidence-integrity veto | Not assessed | — |
| Required fresh variation | Not assessed | — |
| Optional live project inspection | Not observed | — |
| Final module live practical (separate gate) | Not assessed | — |
| Project acceptance | Pending | — |

**Score summary (fill only after assessment):**

- Number of assessed criteria: — / 12
- Sum of assessed scores: — (provisional if any row is Not assessed)
- Final total: — / 24 (only after all twelve rows are assessed)
- Criteria not yet at 2: —
- Veto decisions and evidence: —
- Fresh variation and remediation evidence: —
- Assessment type (self-assessed or externally reviewed): —
- Project decision, reviewer/date and next action: —

## 9. Final decision procedure

```text
Independent report saved or submitted
                |
                v
Evaluate AC1–AC12 and both vetoes
                |
                v
Any veto failed? -------- yes ----------> Failed attempt; stop and remediate
                | no
                v
Any required assessment missing? -- yes -> Pending; collect evidence
                | no
                v
All twelve score 2 AND fresh variation passed?
                | no -------------------> Not accepted; remediate and retest
                | yes
                v
Project accepted (24/24, both vetoes passed)
                |
                v
Practice and final module mastery (separate gate)

After any remediation, return to evaluation of affected requirements.
```

The return from remediation is a re-evaluation, not automatic acceptance. Use the following decision rules in order: if a veto fails, the current attempt fails regardless of any score. If no veto has failed but required assessments or evidence are absent, record Pending. If assessed criteria are below 2 or fresh tests fail, record Not accepted — remediation required. When every criterion is 2, both vetoes pass and the fresh variation is completed successfully, record Accepted, with the review type and evidence. Optional project inspection does not change this logical rule.

The examples below concern hypothetical assessment statuses only. They do not represent any learner or actual project result.

| Hypothetical status | Decision | Reason |
|---|---|---|
| 12 scores of 2, both vetoes pass, fresh variation complete | Accepted | All conditions satisfied. |
| 11 scores of 2 and one of 1; both vetoes pass | Not accepted — remediation required | 23/24; one criterion below 2. |
| 12 scores of 2, safety veto fails | Failed attempt | Safety cannot be offset by 24/24. |
| 12 scores of 2, evidence-integrity veto fails | Failed attempt | Numerical correctness does not establish honest evidence. |
| 12 scores of 2, one veto not assessed | Pending | Required decision missing. |
| All scores 2, vetoes pass, fresh variation not attempted | Pending | Fresh transfer not demonstrated. |
| 11 scores of 2, one row not assessed | Pending | No completed total; assess missing row. |
| All conditions satisfied on paper, optional live inspection unavailable | Accepted (project only) | Optional inspection is separate; final live-tool gate still pending if blocked. |

Project acceptance does not imply that the module, Stage 0 or any later engineering discipline is complete. The final module knowledge and practical mastery requirements must be assessed independently, including the mandatory authorized live practical. Do not lower a gate because tooling is unavailable or because a later lesson looks interesting.

## 10. Reference mapping and handoff

Use the relevant reference IDs indicated for each criterion from Section 11 of the supplied module roadmap and the resource map in the module README. R1–R3 support base and integer mathematics; R4 covers digital units; R2/R3/R5 cover fractional representation; R6–R9 cover floating-point formats and rounding; R10–R13 support ASCII, Unicode and UTF-8; R14 covers protocol byte-order conventions; R15 defines PNG structure; R16–R18 cover platform byte inspection. A source can support a mathematical or format rule, but only actual independent work establishes a learner's competency. Do not claim normative standards conformance based on a lesson or a rubric.

Before starting the implementation brief, explain the scoring definitions, all twelve criteria, both vetoes, fresh-variation requirement and difference between project acceptance and final module mastery in your own words. Read `01-decode-a-binary-and-hex-data-sheet.md` next, once it is available. Preserve this rubric as the assessment contract during project work. After acceptance, proceed to the module practice questions and final independent mastery assessment according to the module README. Do not open the assessor key until you save the independent project attempt.
