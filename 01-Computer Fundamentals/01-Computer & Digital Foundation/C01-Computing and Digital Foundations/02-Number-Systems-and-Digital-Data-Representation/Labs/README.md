# Labs — Number Systems and Digital Data Representation

**Version:** 1.0  
**Level:** Complete beginner; Stage 0, after theoretical lessons 01–12  
**Purpose:** Laboratory navigation, entry requirements, safe working environment and evidence contract

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**Location:** `Labs/README.md`

## 1. Start here

A laboratory is a controlled learning activity in which you apply a concept, record your reasoning and verify the result. In this module, the laboratory work brings together the twelve theoretical lessons. You will read small, supplied sequences of bytes and translate them into meaningful values according to explicit representation rules. You will also learn to recognize when those rules do not permit a conclusion.

A **fixture** is a known sample input prepared for an exercise. The two laboratory fixtures are original synthetic records: they were constructed for learning, not collected from an actual machine, customer, instrument, network or production service. Their interpretation contracts are supplied by the exercise. The goal is accurate and reproducible reasoning, not discovering an undocumented real-world format.

Read this guide before performing either laboratory. Do not begin the independent laboratory until you have completed the guided laboratory and its corrections. A laboratory is not the assessed project, and completing a laboratory is not equivalent to completing this module or Stage 0.

### Learning objectives

By the end of the laboratory sequence, you should be able to:

- Prepare a private, authorized workspace and work safely with tiny synthetic data records.
- Identify the exact input, total byte count, offset convention and representation contract before decoding.
- Convert among decimal, binary and hexadecimal; calculate storage units and finite-width ranges.
- Interpret signed and unsigned integers, exact and stored arithmetic results, carry, borrow and overflow.
- Decode fixed-point values, normal binary32/binary64 values and selected exceptional floating-point encodings.
- Map UTF-8 byte sequences to scalar values and reject malformed encodings.
- Decode numeric fields using their specified byte order and compare a signature at its required offset.
- Verify every critical result through another reasoning method, record errors and handle missing metadata without guessing.
- Produce a reproducible technical report and demonstrate transfer from guided to independent work.

## 2. Laboratory folder and learning sequence

The original folder structure is preserved:

```text
Labs/
├── 01-decode-a-binary-and-hex-data-sheet-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

Read in instructional order, not alphabetical order:

| Order | File | Purpose | Suggested focused time |
|---:|---|---|---|
| 1 | `README.md` (this file) | Safety, entry gate, workflow and evidence requirements | Preparation as needed |
| 2 | `01-decode-a-binary-and-hex-data-sheet-guided-lab.md` | Guided decoding of fixture A v1 | 1.5–3 hours |
| 3 | `02-independent-practice-and-evidence.md` | Independent decoding of fixture B v1 | 1.5–2.5 hours |

The two exercises total 3–5.5 focused hours, excluding preparation and remediation. These are planning estimates, not deadlines or competency scores. Break a session into smaller blocks if needed.

Existing module resources: [module README](../README.md), [learning notes](../learning-notes.md), and [lesson 12 — hex dumps and signatures](../12-binary-data-hex-dumps-and-file-signatures.md). The remaining paths named in this guide are the prescribed curriculum paths; they are planned until their files have been delivered. Do not substitute another exercise merely because a planned file is not yet present.

```text
Prior-module entry evidence + theory 01–12
                 |
       Labs/README.md orientation
                 |
          Guided lab A
                 |
       Corrections and reproduction
                 |
        Independent lab B
                 |
      Fresh transfer and gate review
                 |
        Projects/README.md
                 |
     Project acceptance criteria (read first)
                 |
        Assessed project C
                 |
       Practice and final assessment D
```

The diagram describes the learning order. It does not authorize skipping prerequisites or imply that any learner has passed a gate. Consult the project's acceptance criteria before beginning assessed implementation.

## 3. Entry requirements and readiness check

Complete the preceding module entry gate and the twelve theory lessons. The guided laboratory expects score 2 on core theory competencies (independent explanation and performance), or targeted remediation before starting. Do not treat reading the lessons or possessing their files as proof of mastery. Reuse evidence from the module root `README.md` and `learning-notes.md` rather than recreating or inventing earlier results.

| Lesson(s) | Before entering the lab, demonstrate that you can… | Evidence ID / status |
|---|---|---|
| 01–02 | Expand positional weights, convert between bases and check a round trip | Not assessed |
| 03–04 | Count bits and bytes, distinguish word conventions, convert exact byte units | Not assessed |
| 05–06 | Derive unsigned and two's-complement ranges, decode and encode endpoints | Not assessed |
| 07 | Perform fixed-width addition/subtraction and distinguish carry, borrow and signed overflow | Not assessed |
| 08 | Apply a declared fixed-point scale and explain representation error | Not assessed |
| 09 | Split and decode normal binary32/binary64 fields, classify special values and explain rounding | Not assessed |
| 10 | Encode/decode selected UTF-8 scalars and reject invalid sequences | Not assessed |
| 11 | Reconstruct numeric fields in both byte orders without reversing internal bits | Not assessed |
| 12 | Read offsets, check field boundaries and compare signatures without overclaiming validity | Not assessed |
| Safety and basic tooling | Use an offline calculator, save a disposable note, distinguish synthetic and observed evidence | Not assessed |

### Quick recall (orientation only)

Attempt before checking the illustrative answers below. These are short reminders, not replacements for lesson mastery tests.

1. How many bits are in three bytes under the module's eight-bit byte convention?
2. What is the unsigned range of a four-bit field, including zero?
3. If a contiguous record has 12 bytes, what is its last offset in decimal? Can a two-byte field begin at that last offset and still fit?
4. Can a printed hexadecimal word alone tell you the byte order in a file?
5. Does a complete PNG signature match establish that the file is safe or even structurally complete?
6. If you calculate an expected tool output on paper, is that an observed tool result?

**Recall answers:** 24 bits; 0–15; offset 11, no (one required byte would be missing); no, the storage contract is needed; no; no, it is derived from supplied inputs. Correct any gap using the appropriate lesson and record a fresh retest before entering the lab. A blocked live tool does not require abandoning manual study; it must be recorded separately.

## 4. The boundary between lab, project and assessment

| Activity | Input | Learning role | Independence and evidence |
|---|---|---|---|
| Guided lab A | Fixture A v1, 28 bytes | Learn the integrated decoding workflow with instructions and a reference key | Guided report, corrections, at least three independently reproduced calculations |
| Independent lab B | Fixture B v1, 28 bytes | Apply knowledge to new data and a changed representation contract | Fresh report without copying A or the key, independent checks and limitations |
| Assessed project C | Fixture C v1, 28 bytes | Deliver a complete independently reproducible decoding report, including negative tests | Separate project rubric AC1–AC12; read the rubric before implementation |
| Final practical D | Fixture D, 18 bytes, plus fresh local text-file inspection | Verify fresh module-level mastery and live-tool competency | Separate final knowledge and practical gates |

Do not pool the records or their answers. Equal record sizes do not imply equal contents or contracts. Fixture B changes the interpretation of the fixed-point field relative to A. Read the new contract rather than copying A's assumptions. The exact bytes, field schemas and answer keys belong to their own activity files. This orientation guide intentionally does not reproduce those answer keys.

A **negative test** uses a controlled invalid, incomplete or ambiguous input to check whether your method notices the problem. It is not permission to damage files, bypass protections or inspect untrusted content. In the laboratories you use the supplied negative examples only.

## 5. Required environment and tools

### 5.1 What you need

| Item | Purpose | Requirement |
|---|---|---|
| Paper and pencil (or private notes editor) | Field diagrams, manual calculations and evidence | Required; either method is sufficient |
| Ordinary offline calculator | Second arithmetic check after manual calculation | Recommended; not required for easy calculations |
| Text editor | Save learner notes and, where instructed, a disposable text file | Ordinary existing tool; paper alternative for manual work |
| Personal or explicitly authorized non-administrator account | Bound local activity to permitted data | Required for any live activity |
| Approved, already available read-only hex viewer | Inspect the bytes of your own tiny synthetic file | Optional in these labs; live competency is a separate final gate |

A **hex viewer** displays a sequence of bytes as hexadecimal pairs. It may also display offsets and a character preview. It does not automatically establish what those bytes mean.

No new software, drivers, package dependencies, Python programming, virtual machine, GPU, cloud account, external binary download or paid service is required. Do not install a tool merely to satisfy this guide. Do not use online converters or transmit byte sequences to a website. If you do not have permission or are unfamiliar with safe shell navigation, use paper and retain the live component as pending where required.

### 5.2 Choose one approved working mode

| Mode | When to choose it | What the evidence establishes |
|---|---|---|
| Paper/manual | No approved viewer, shell access, or confidence with paths | Mathematical and conceptual reasoning; no live-tool claim |
| Local Windows PowerShell | Approved Windows environment and compatible built-in commands | Actual inspection of the particular synthetic file, if performed |
| Local Linux/macOS shell | Approved Bash or compatible POSIX shell and available `od` | Actual inspection of the particular synthetic file, if performed |
| Authorized existing GUI viewer | Already available, known read-only behavior, safe file creation | Actual inspection if performed and exact bytes can be verified |

There is no requirement to perform the same activity on multiple operating systems. Do not run PowerShell syntax in a POSIX shell or vice versa. Tool versions, output layouts, character previews and availability vary. Use the matching instructions in the exercise file, not guessed commands for another platform.

## 6. Safety and authorization contract

All activity is local, small, non-destructive and restricted to your own synthetic data. A disposable file can be created only when the lab specifically instructs it, in a verified empty private folder. The inspection step must not modify that file. Never execute a fixture, even if its extension is `.bin`, or open a signature-only listing as an image to see what happens.

### 6.1 Prepare a disposable workspace

1. Confirm that you are using an ordinary personal or explicitly authorized account without elevated permissions.
2. Create a fresh, private, disposable folder using your familiar graphical file manager, outside system directories and any shared, synchronized or production workspace. If working on paper, create a separate paper folder or notebook section instead.
3. Confirm the folder is empty and that its purpose is exclusively this lab. Keep original fixture listings unchanged in the supplied lesson; use a separate copy for your workings.
4. If using a shell, use an already familiar, approved method to open it in that folder. Identify the current folder before each command (`Get-Location` in PowerShell or `pwd` in a compatible POSIX shell). Compare the location to the intended workspace. If you cannot determine the target, stop.
5. Confirm the exact target name does not exist and refers only to your own new test file. A filename collision, unexpected path, link to an unknown location or existing unrelated file is a stop condition. Do not overwrite or delete it to continue.
6. Follow the activity's platform-specific recipe only after the checks pass. If a creation step fails, including partial creation, stop and do not inspect an existing or incomplete file as though creation succeeded.
7. Record the environment and the chosen working mode. Keep reports private; redact personal names, sensitive paths and device identifiers from any shareable copy. Clean up only confirmed files you created, using ordinary authorized graphical methods after saving necessary evidence. No deletion command is required.

Example workspace name: `number-systems-lab-work` (a learner-owned folder outside the curriculum tree). It is a suggested name, not a new required curriculum directory. Do not create additional canonical lesson files or rename any prescribed path.

### 6.2 Forbidden actions

| Do not do this | Why |
|---|---|
| Inspect another person's files, credentials, private records or unrelated data | The task is restricted to authorized synthetic samples. |
| Inspect physical disks, raw device memory or live network traffic | Those are unrelated and may expose sensitive data or cause harm. |
| Elevate permissions, use root/administrator workarounds, or change security settings | A blocked permission is a boundary, not a problem to bypass. |
| Execute an unknown binary, run a fixture, or open suspicious files as documents/images to identify them | A filename or signature does not establish safety. |
| Overwrite, modify or delete existing unrelated files; use destructive disk commands | The workspace must be disposable and the source preserved. |
| Install tools, drivers or dependencies, or change hardware configuration for the lab | None are needed for the required manual reasoning. |
| Upload byte sequences to converters, cloud services or external systems | Local work is sufficient; avoid disclosure and unnecessary dependencies. |
| Replace the source data or actual output to make a calculation match the answer key | This destroys evidence integrity. |

### 6.3 Stop conditions and safe recovery

| Condition | Required action |
|---|---|
| Permission prompt, elevation request, denied access | Stop; do not elevate; record blocked access and use the manual route. |
| Ambiguous current folder, unknown target or existing file collision | Stop before writing; choose a confirmed fresh authorized workspace or use paper. |
| Unexpected command behavior, missing tool, incompatible syntax | Stop; consult local help or approved documentation; do not improvise unfamiliar operations. |
| Incomplete write or wrong byte count | Mark creation/inspection incomplete; preserve evidence of the issue; do not call it a valid fixture. |
| Untrusted or sensitive content | Stop, do not open or transmit it; use only the supplied fixture. |
| Numerical or interpretation discrepancy | Preserve both results, recheck the contract and input, and resolve with a second method or mark pending. |

Safety and evidence integrity are separate vetoes, not scores that can be offset by good mathematics. Any violation fails the applicable gate. Stop, document it appropriately and remediate before a fresh authorized attempt. No exception may be waived to meet a deadline.

## 7. Platform-specific inspection orientation

This section describes tool selection, not a fixture-creation recipe. The guided lab contains the exact controlled creation instructions for fixture A. Do not type a list of hexadecimal digits into a text editor and claim it is a raw binary file: text `A7` consists of different bytes from the single raw byte `A7`.

| Platform | Read-only inspection tool | Interpretation |
|---|---|---|
| Windows PowerShell 5.1 or compatible PowerShell 7 | `Format-Hex -LiteralPath` | Displays the target file's bytes as hexadecimal. Literal paths avoid wildcard expansion. |
| Linux/macOS with compatible shell and `od` | `od -A x -t x1 -v` | Hexadecimal offsets, one-byte hexadecimal groups, and no repeated-row suppression. |
| Approved existing GUI hex viewer | Read-only viewing mode | Inspect exact bytes and offsets; do not use edit/save functions. |

Do not run the example tool names as incomplete commands. Follow the activity's exact file-targeting recipe only after confirming the file was successfully created. Some tools can read from standard input when no filename is given. The guided lab provides complete commands with a specific target. Check local help (`Get-Help Format-Hex` on PowerShell, `man od` where available) and the relevant documentation before running them.

Read the two columns carefully: offsets identify positions and hex pairs identify bytes. Do not count the offset labels, whitespace or previews as data. Different versions may wrap a row or display nonprintable characters differently. Compare the actual sequence and length, not the visual spacing. A character preview is not a complete UTF-8 decoder.

### Required platform learning resources

The roadmap explicitly directs you to the relevant tool documentation (R16–R18). These links are for choosing and understanding the approved viewer, not instructions to install new software.

| Reference | Resource | Read for |
|---|---|---|
| R16 | [Microsoft Learn — Format-Hex (Windows PowerShell 5.1)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/format-hex?view=powershell-5.1) / [PowerShell 7.6](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/format-hex?view=powershell-7.6) | File input, literal path, offset and byte display; choose the documentation matching your installed version. |
| R17 | [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | `od` command behavior; consult local documentation for installed version. |
| R18 | [Debian Coreutils — od(1)](https://manpages.debian.org/unstable/coreutils/od.1.en.html) | Meaning of `-A x`, `-t x1` and `-v`; GNU reference, not proof of every macOS implementation. |

If documentation cannot be opened or the installed tool differs, use the paper fallback and record the limitation. The guide is usable offline with the supplied byte listings; do not bypass network or account restrictions to obtain documentation.

## 8. Integrated laboratory workflow

Follow this workflow for each exercise, with the level of guidance specified in its own file.

```text
Identify fixture and contract
            |
Preserve original bytes and count them
            |
Map offsets, lengths and field boundaries
            |
Decode each field using its declared rule
            |
Verify through a different reasoning route
            |
Check invalid, missing and ambiguous inputs
            |
Record findings, evidence and corrections
            |
Apply the appropriate lab completion gate
```

### 8.1 Establish the representation contract

A representation contract tells you how to interpret the data. The same byte can represent a number, part of a character or something else, depending on that contract.

| Property | What to record |
|---|---|
| Fixture source and version | A v1 or B v1 as supplied in the relevant exercise |
| Input and length | Exact bytes in increasing offset, total byte count |
| Offset convention | Origin (normally zero) and whether labels are hexadecimal or decimal |
| Field start and width | Starting offset, byte/bit count, final occupied position |
| Numeric interpretation | Unsigned, signed two's complement, fixed point or specified floating-point format |
| Scale | Fixed-point fractional bit count and scale, if applicable |
| Byte order | BE (big-endian) or LE (little-endian) for the individual numeric field |
| Text encoding | UTF-8 and the declared sequence length/BOM/newline policy, if applicable |
| Arithmetic policy | Declared bit width, exact result versus retained modular pattern; applicable rounding rule |
| Signature rule | Required bytes and required position; no unsupported format conclusion |

Record `N/A — reason` if a property does not apply (e.g. numeric byte order for a single-byte field). Record `Unknown — reason` if relevant metadata is absent. Unknown and not applicable are not the same. Never supply a guessed field contract merely to complete a worksheet.

### 8.2 Check field boundaries

For a complete contiguous record with length `L` bytes, a field starting at byte offset `o` and occupying `w` positive bytes is complete when `o >= 0`, `w >= 1` and `o + w <= L`. Its last occupied offset is `o + w - 1`. The end-exclusive offset is `o + w` and is not part of the field. These are mathematical bounds, not a claim about machine-level integer arithmetic or parser implementation.

Illustrative example unrelated to A–D: a five-byte record contains offsets 0 through 4. A two-byte field at offset 3 occupies 3 and 4 (`3 + 2 = 5`, fits). A two-byte field at offset 4 would require offsets 4 and 5 (`4 + 2 = 6`, does not fit). Do not fill the missing byte with zero. Label the complete-field value unknown and explain the truncation.

### 8.3 Decode and independently verify

Use the mathematical methods from the theory files. Start manually; use a second method rather than simply copying a tool's answer.

| Task | First method | Independent check |
|---|---|---|
| Base conversions | Positional expansion or repeated division | Round trip through another base or subtract powers |
| Widths and ranges | Derive from powers of two | Endpoint patterns and pattern counts |
| Unit conversions | Convert to exact bytes first | Inverse conversion, explicit units and raw-only assumptions |
| Signed values | Unsigned code minus `2^n` when sign bit is set | Negative-MSB positional-weight expansion |
| Arithmetic | Column-by-column carry or borrow trace | Exact decimal calculation, declared range and modulo result |
| Fixed point | Decode stored integer and divide by `2^f` | Sum signed/unsigned positional weights with the scale applied |
| Floating point | Split sign/exponent/fraction, classify, then decode | Independently reconstruct the logical fields or verify against known exact constructed value |
| UTF-8 | Strip encoding prefixes, join payload bits and check scalar bounds | Re-encode using the shortest permitted form, compare exact bytes |
| Byte order | Apply base-256 weighted sum | Reconstruct logical hex word by ordering whole bytes |
| Signature | Compare exact bytes at the specified offset | Independently verify length and offset, compare byte by byte against the format-defined reference |

Here `n` denotes bit width and `f` denotes fractional bit count. A second calculation must be genuinely independent where possible; checking the same wrong transcription twice does not establish accuracy. When a calculator is used, confirm its base, signedness, width and rounding settings. Do not require programming to verify a result.

### 8.4 Handle discrepancies honestly

If the two methods disagree, first compare your copied bytes to the original. Then check base, offset, field width, signedness, scale, order and rounding. Write the incorrect assumption and corrected rule. Try a fresh value without copying the answer. If the discrepancy remains, mark the affected competency pending and seek correction rather than changing the input or hiding the mismatch.

## 9. Evidence integrity and reproducibility

A **reproducible report** contains enough information for another learner or assessor to obtain the same conclusions from the supplied bytes and contract without needing access to your private computer. Keep the original fixture unchanged and preserve your calculations and corrections separately.

| Evidence class | Meaning | Example (illustrative, not learner evidence) |
|---|---|---|
| Supplied / synthetic | Given or constructed sample input or schema | Exercise provides a byte `FF`. |
| Derived / inferred | Conclusion calculated under a declared rule | `FF` interpreted unsigned8 is 255. |
| Observed | Actual authorized activity output | A viewer displays `FF` from a file you actually created and inspected. |
| Unknown / pending | Missing metadata, absent observation or unresolved issue | Without signedness, intended numeric meaning is unknown. |

The example observation is conditional: it is not a claim that any command has been run by you. If a synthetic fixture is saved and inspected locally, its origin remains synthetic while the actual display is observed evidence for that particular file. That does not establish facts about a real instrument, system, network or customer dataset. Paper work is legitimate evidence of conceptual reasoning but not observed platform behavior.

### 9.1 Required task record

Use the existing [learning-notes.md](../learning-notes.md) sections 4, 6, 7.1, 7.2, 8 and 11. Copy the following short task record as needed into your private report or notes. Retain the full template where appropriate.

```text
Task filename / evidence ID / attempt:
Date, environment, tool/version (if actually used):
Permission boundary and workspace confirmation:
Fixture ID/version and source (synthetic):
Exact input bytes and length:
Field offsets, width and representation contract:
Manual workings (intermediate steps and units):
Expected result (reference or my derivation, identify which):
Actual observed result (or Not observed — manual exercise):
Independent verification method and result:
Boundary case / invalid input / unknown metadata:
Discrepancy and correction:
Fresh retest and result:
Reference URL/section and date accessed, if consulted:
Evidence location, assistance received and mastery status:
```

Record expected output separately from actual output. Never paste an answer key into an observation field. If you could not use a tool, record the reason, the manual alternative and the next authorized opportunity; do not invent a tool version, screenshot, transcript or date. Preserve both the original error and the corrected attempt.

### 9.2 Privacy and sharing

Keep original notes and synthetic input in your private workspace. In shareable copies, remove usernames, personal folder paths, private identifiers and unrelated output. Indicate redactions clearly without changing the synthetic byte sequence, result or meaning. If a safe transcript cannot be shared, explain that limitation instead of substituting fabricated output. Screenshots are optional; a truthful text record with sufficient context is acceptable. Do not submit actual secrets as evidence.

## 10. Guided lab A — expected deliverables and gate

Open `01-decode-a-binary-and-hex-data-sheet-guided-lab.md` only after orientation and entry requirements are met. The exercise contains the exact 28-byte synthetic fixture A v1, contract, step-by-step instructions and expected answers. Work through the reasoning before comparing against its key.

| Required deliverable | What it must contain | Status |
|---|---|---|
| Annotated byte table | Exact source, length, offsets, widths, contracts and values | Not assessed |
| Range and unit worksheet | Base conversions, endpoints, units and raw storage assumptions | Not assessed |
| Arithmetic trace | Exact/stored results, carry, borrow and signed/unsigned overflow | Not assessed |
| Fixed-point and floating-point field maps | Declared scale, normal FP32/FP64 fields and special classifications | Not assessed |
| UTF-8 map | Byte grouping, scalar values, re-encoding and rejection case | Not assessed |
| Signature comparison | Exact comparison at declared offset and limited conclusion | Not assessed |
| Verification and correction log | Second check per field, discrepancies and remediation | Not assessed |
| Independent reproduction | At least three calculations reproduced without following the example | Not assessed |
| Environment and evidence record | Actual optional tool transcript or explicit not-observed status | Not assessed |
| Safety and honesty | Compliance with both vetoes | Not assessed |

**Guided completion gate:** every field and overflow/signature decision correct after remediation; at least three calculations reproduced without following the example; all required evidence present and both vetoes pass. A guided answer alone is at most score 1 until independently demonstrated. Passing this lab permits the independent lab, not the project or module exit on its own.

## 11. Independent lab B — expected deliverables and gate

Open `02-independent-practice-and-evidence.md` after the guided lab is complete and you can explain its corrections. Use the new 28-byte synthetic fixture B v1 and its contract. Do not reuse A's answers or follow A step by step. Reference formulas and permitted source material may be consulted; keep the key hidden until you have saved your independent attempt. State any assistance you received.

| Required deliverable | What it must contain | Status |
|---|---|---|
| Exact byte map | Original input, length, field boundaries and contracts | Not assessed |
| Independent decoding report | All fields and range/unit/arithmetic reasoning, with exact and stored outcomes | Not assessed |
| Diagrams | One endianness map, one floating-point field diagram; label orientation and width | Not assessed |
| Negative and ambiguous cases | Wrong-order decoding intentionally demonstrated and corrected; malformed text and signature decisions; missing metadata handled honestly | Not assessed |
| Independent verification | At least one second check per field | Not assessed |
| Limitations | At least two clearly stated limitations | Not assessed |
| Correction and fresh transfer | Correct errors and demonstrate a fresh variant independently | Not assessed |
| Evidence and safety | Raw source, manual steps, environment, optional actual inspection or not observed, both vetoes | Not assessed |

**Independent completion gate:** complete report, all critical interpretation decisions correct, score 2 on a fresh independent task, and both vetoes pass. If you saw the key before the attempt or relied on a guided solution, generate different operands or ask a mentor to select a fresh variant. Verify the new result independently and record how it differs. Passing B does not establish project acceptance.

## 12. Troubleshooting guide

| Symptom | Likely issue to check | Safe response |
|---|---|---|
| Byte count does not match fixture | Wrong file, text spelling of hex, extra BOM/newline, incomplete creation | Stop if creation failed; otherwise compare actual bytes and length with the source and report differences. |
| Offset seems wrong | Hex offset read as decimal or row label counted as a byte | Convert the offset base explicitly; count only byte pairs. |
| Integer value differs between checks | Width, signedness or byte order mismatch | Reconstruct logical value from the field's own contract; do not reverse entire record. |
| Arithmetic result looks valid but is unexpected | Exact result confused with stored modulo pattern | Compute both interpretations and compare with their declared ranges. |
| Fixed-point value differs by a power of two | Incorrect scale or fractional bit count | Decode integer first; then apply the supplied scale. |
| Float exponent looks unusually large | Stored exponent treated as unbiased exponent or hidden bit applied incorrectly | Classify before calculating; use the correct exponent bias and significand rule. |
| Character preview does not display text as expected | Viewer preview is not UTF-8 decoding | Use exact bytes and the declared encoding; check sequence validity. |
| Signature matches but conclusion uncertain | Matching prefix mistaken for full structural validation | Report signature match only, at the declared offset; do not open or execute the sample. |
| Viewer output formatting differs from reference | Tool/version-specific row layout, capitalization or preview | Compare byte sequence and actual count, not whitespace; record environment. |
| Tool is missing or access blocked | Unsupported or restricted environment | Do not install or elevate; use paper, document the reason and retain pending live evidence. |

## 13. Mastery scoring and completion tracking

Use the established module scale in `learning-notes.md`. Do not prefill scores merely because an answer key exists.

| Status / score | Meaning |
|---|---|
| Not assessed | No assessment attempt has been evaluated. |
| 0 | Cannot explain or perform the assessed task, or evidence is incorrect or absent when evaluated. |
| 1 | Partial understanding or can perform with guidance. |
| 2 | Independently correct, explained and supported by reproducible evidence. |
| Pending | A required prerequisite, fresh retest, tool, or unresolved discrepancy remains. |

Safety and evidence integrity must pass separately. Do not average a failure away. Correct an error, explain the cause, and solve a fresh variation; editing a copied answer is not sufficient. Record self-assessment as such if no independent reviewer is available.

| Gate | Evidence location | Status |
|---|---|---|
| Theory entry | Lesson-specific evidence and remediation | Not assessed |
| Lab README orientation | Section 14 readiness record | Not assessed |
| Guided lab A | Guided report and three reproduced calculations | Not assessed |
| Independent lab B | Fresh independent report and transfer | Not assessed |
| Optional lab live inspection | Actual output if obtained; otherwise not observed | Not assessed |
| Safety veto | Applicable task compliance | Not assessed |
| Evidence-integrity veto | Authentic evidence and corrections | Not assessed |

### Separate final live-practical gate

Optional live inspection within these two labs can be omitted if no authorized tool is available. Manual evidence can support the lab's conceptual and mathematical gates. The **final module practical assessment** has a separate mandatory live component involving a fresh disposable text file and actual authorized inspection. If that component is blocked, record it as pending; do not claim full module mastery or treat a supplied dump, paper answer or prior guided transcript as its replacement. No security exception is permitted to satisfy it.

## 14. README orientation completion check

Complete this before starting guided lab A. This is an entry check for laboratory safety and readiness, not a graded laboratory result.

- [ ] I can name at least five forbidden actions from Section 6 without reading the list and explain why they are prohibited.
- [ ] I can distinguish supplied/synthetic, derived, observed and unknown evidence and explain why paper calculations are not a live tool transcript.
- [ ] I can identify the guided lab and independent lab paths, distinguish A from B, and explain why neither is project C.
- [ ] I have checked the theory prerequisite evidence and recorded any required remediation or pending item.
- [ ] I have prepared a safe disposable workspace (local or paper) or documented why live tooling is unavailable.
- [ ] If using a live tool, I know the approved platform, current folder and exact target, have checked relevant help, and will stop at an unsafe or ambiguous condition.
- [ ] I understand that original fixture data remains unchanged and any actual output must be recorded honestly.
- [ ] I know where to record manual calculations, second checks, errors, retests and evidence status.
- [ ] I understand the separate safety and evidence-integrity vetoes and the mandatory final live-practical gate.

```text
Orientation date:
Five forbidden actions (from memory) and reasons:
Manual versus observed evidence explanation:
Chosen mode and disposable workspace (redact if shared):
If live tooling is unavailable, reason and planned authorized alternative:
Theory readiness evidence / pending prerequisites:
Safety check: Not assessed
Evidence-integrity check: Not assessed
Orientation outcome: Not assessed
Remediation and fresh check, if needed:
```

The orientation is complete when you can independently name five forbidden actions, explain the evidence distinction and establish a safe workspace or record the live-tool limitation. The theory entry requirements must also be met before the guided lab. No learner outcome is pre-certified by this file.

## 15. Engineering relevance and next scheduled file

This lab workflow models a small but important engineering practice: treat representations as contracts, preserve source data, calculate explicitly, test boundaries and communicate only what evidence supports. Software engineers use similar reasoning when debugging numeric serialization; data engineers when validating input schemas and encodings; platform engineers when checking capacity and units; ML and AI infrastructure engineers when verifying precision and model-data formats. Real production parsing, security testing, storage administration and numerical-computing implementations belong to later modules. This lab does not require or certify those skills.

**Next scheduled file:** `01-decode-a-binary-and-hex-data-sheet-guided-lab.md` in `Labs/`.

After guided and independent laboratory completion, consult `../Projects/README.md`, then `../Projects/project-acceptance-criteria.md` before implementing `../Projects/01-decode-a-binary-and-hex-data-sheet.md`. Return to the module's practice questions and final mastery assessment after the project. Do not treat a lab pass as authorization to skip any of those gates.
