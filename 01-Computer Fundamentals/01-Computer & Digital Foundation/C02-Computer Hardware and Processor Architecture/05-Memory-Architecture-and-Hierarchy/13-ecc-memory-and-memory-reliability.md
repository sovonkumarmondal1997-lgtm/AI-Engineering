# 13 — ECC Memory and Memory Reliability

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core parity, error detection and correction, SECDED, protection coverage, check-bit overhead and evidence-aware reliability response; introductory syndrome interpretation.

Use the [module README](README.md), [learning-notes workbook](learning-notes.md), [lesson 03 — volatility](03-volatile-versus-nonvolatile-memory.md), [lesson 04 — SRAM and DRAM](04-sram-dram-and-memory-refresh.md), [lesson 05 — capacity and bandwidth](05-ram-capacity-memory-channels-and-bandwidth.md), and [lesson 12 — memory controllers and NUMA](12-memory-controllers-and-numa-awareness.md). The exercises use invented bit strings and synthetic reports only. No ECC-enabled computer, administrator access, programming or actual error injection is required.

## 1. Introduction — when a stored bit is not the bit you intended

Suppose a data-processing program writes the four bits `1011` into a memory location. The program expects to retrieve `1011`. If an unintended change turns that value into `0011`, the processor may receive a completely different number. As unsigned four-bit integers these represent eleven and three respectively. The instruction reading the location can execute normally even though the value is wrong. A result can therefore be computationally plausible but incorrect.

Ordinary memory operations depend on reliable physical circuitry. Physical disturbances, electrical faults, retention problems, defective components and problems in the transfer path can cause errors. Software can also write incorrect data. These are different causes: an error-correcting code can protect against particular changes to an encoded representation, but does not know whether the value the software originally requested was the right value.

**ECC (error-correcting code)** uses extra information associated with a data unit to detect and, for a specified class of errors, reconstruct the original information. Hardware ECC is particularly important in systems where a wrong value or interrupted operation has substantial consequences: database servers, long-running simulations, financial computation, machine-learning training and large inference services. It is part of reliability engineering, not a guarantee that a computer will never fail.

You will first learn a one-bit checking mechanism, then how several checks can provide more useful information. You will finally interpret protection scope and error reports as an engineer rather than assume that the label “ECC” resolves every reliability question.

## 2. Learning objectives and technical boundaries

After studying this lesson, independently:

- Explain the difference between a fault, a bit error, detection, correction and a failure visible to a workload.
- Calculate even parity with a count of ones and with XOR; show why a single flip is detected, why two can escape, and why parity alone cannot locate an error.
- Draw the data-to-codeword write path and the codeword-to-data read/check path; explain the purpose of redundant check information and a syndrome.
- Explain SECDED (single-error correction, double-error detection) within one protected codeword and its error model, including the limits for larger patterns.
- Calculate check/data overhead and check/total fraction with correctly labeled denominators; preserve the 64+8-bit example and relate payload width to lesson 05.
- Distinguish DDR5 on-die protection from host-visible system-level protection, capability from enablement, and enablement from reporting coverage.
- Interpret corrected, detected uncorrectable, zero-reported and unknown cases; choose a safe policy-based response without inferring a universal crash or a hardware diagnosis.
- Explain scrubbing, reliability trade-offs, validation and backups; complete the workbook reliability exercise and fresh assessment.

| Depth | Treatment |
|---|---|
| Core | Even parity, redundancy, detection/correction, syndrome meaning, SECDED guarantees and limits, overhead, protection scope, error-report interpretation |
| Introductory | Small extended-Hamming read/check illustration, scrubbing, error containment, system reliability and observability |
| Deferred | Formal coding theory, parity-check matrix design, production ECC circuits, stronger symbol/device-level codes, electrical fault characterization, error injection, firmware/OS recovery implementation, fleet-level statistical modeling |

The small code below is a separate paper model, not a modification of the canonical cache read model M or write model W. Cache lines, addresses and capacity assumptions in those lessons remain unchanged. No particular commercial ECC algorithm, codeword layout, memory-bus width, or error rate is inferred from the examples.

## 3. Prerequisite diagnostic and digital-logic refresher

Recall from the number-systems and combinational-logic modules that a bit has value 0 or 1. A string such as `1011` is a sequence of bits; it can also represent an integer under an agreed interpretation. In this lesson the leftmost bit of a displayed string is position 1 unless stated otherwise. Position labels are not CPU bit significance, physical addresses or DRAM chip numbers. A flip replaces 0 with 1 or 1 with 0.

XOR (exclusive OR, written `⊕`) is a two-input operation whose output is 1 when the inputs differ and 0 otherwise. Chaining XOR operations gives 1 if the count of ones is odd and 0 if it is even. The order of XOR operations does not change the result. Flipping one bit is equivalent to XOR with 1 at that position; flipping the same bit twice restores it. In the exercises, a two-bit error means two **distinct** positions differ from the valid codeword.

| A | B | A XOR B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Before proceeding, answer these without looking ahead:

1. How many ones are in `1101`? Is that count odd or even?
2. Evaluate `1 ⊕ 0 ⊕ 1 ⊕ 1`.
3. Flip positions 2 and 4 in `1011`. What is the new string?
4. What is the difference between a normal logical write and an unintended bit flip?
5. Why is refreshing a DRAM cell not equivalent to checking the correctness of its stored information?

**Diagnostic key:** 1: three, odd. 2: one. 3: `1110`. 4: a normal write deliberately establishes a new value; a flip unintentionally changes the intended representation. 5: refresh restores the sensed stored state; it does not independently establish that the state agrees with the original data. If an error is already present, restoring the sensed state is not necessarily correcting it. Revisit XOR or lessons 03–04 if the reasoning is not yet clear.

## 4. Faults, errors and reliability boundaries

A fault is a cause or defect that may lead to an erroneous state. A bit error is a difference between the intended bit representation and the representation actually present. A service failure is a deviation from its required behavior. These are connected but not identical: an internal error can be corrected before it reaches an application, or remain latent until an affected location is accessed. A memory-device fault may recur, whereas a transient disturbance may not persist. The symptom alone does not identify the underlying cause.

| Concept | Meaning | Example |
|---|---|---|
| Transient error | An erroneous state caused by a temporary disturbance | An isolated stored-bit change |
| Persistent fault | A recurring or lasting underlying defect | A cell or data path repeatedly misbehaves |
| Detection | Recognize that a check condition failed | Parity mismatch |
| Correction | Recover intended information within a defined error model | Recover a single flipped bit with an appropriate code |
| Latent error | Error present but not yet detected | Unread stored data contains an error |
| Silent data corruption | Incorrect information is consumed without a corresponding error indication | A corrupted buffer used in a calculation |
| Detected uncorrectable error | Detected error that the relevant correction mechanism cannot repair | Two distinct flipped bits in the illustrative SECDED codeword |

These are classifications, not frequencies. We make no assumption that a particular system experiences a particular number of errors per hour, or that every error is caused by a memory cell. A controller, link, command/address path or software component can also be involved. ECC protects the locations and paths included in its design. If a wrong address is selected and the retrieved data and check bits form a valid codeword for that other location, a data-only code need not detect the addressing mistake. Likewise, if an encoder receives already incorrect application data, it can generate a perfectly valid codeword for that wrong input.

Memory reliability is not the same as retention or crash durability. ECC in volatile RAM does not preserve data after power removal. An ECC-protected memory buffer is not a backup. A storage checksum can verify a stored representation against an expected value but does not by itself supply a good replacement copy. These distinctions build on lesson 03.

## 5. Even parity — one additional check bit

### 5.1 Encoding and checking

Parity is a property of the number of ones in a bit string. Even parity means that number is divisible by two. To encode `k` data bits, append one check bit `p` such that the entire `k+1` bit string has even parity. Here the appended position is a convention for the paper example, not a physical memory layout.

Let `u` be the number of ones in the original data. `mod` means the remainder after integer division. Then:

```text
p = u mod 2
p = d1 XOR d2 XOR ... XOR dk
encoded word = data followed by p
check = XOR of every received data bit and the received parity bit
```

If the count is even, append 0. If odd, append 1. In both cases the complete word has even parity. At the receiver, check = 0 means the parity condition passes, and check = 1 means the condition fails. A pass is not proof that the data is correct.

### 5.2 Original roadmap worked example

Data `1011` contains three ones. Therefore `p=3 mod 2=1`. The transmitted or stored example is `10111`, containing four ones. Verify the following three independent cases starting from the original encoded word each time:

| Case | Received word | Ones | Check | Conclusion |
|---|---|---:|---:|---|
| No flip | `10111` | 4 | 0 | Pass |
| Flip position 1 | `00111` | 3 | 1 | Detect mismatch, location unknown |
| Flip positions 1 and 2 | `01111` | 4 | 0 | Pass despite corrupt data |

```text
Position:         1 2 3 4 | 5
Original:         1 0 1 1 | 1
Flip first:       0 0 1 1 | 1  -> check fails
Flip first two:   0 1 1 1 | 1  -> check passes
```

The first four bits are the data and the fifth is the parity bit. A one-bit error in the parity bit itself is also detectable: `10110` contains three ones. The checker cannot distinguish that case from an error in a data bit using the single parity result alone. In general, every one of the `k+1` possible single-position flips yields the same mismatch. Guessing a position and changing it can make the parity check pass while leaving incorrect data.

### 5.3 Why odd errors are detected and even errors escape

Each distinct flipped position changes the parity of the ones count, whether the count goes up by one or down by one. Therefore an odd number of flips changes the overall parity, and an even number restores the original parity. If the encoded word was valid and the checker evaluates all protected bits correctly, all odd-weight error patterns are detected; every even-weight pattern passes this simple parity test. The error weight is the number of positions whose final values differ from the original word. This is a property of this binary code, not a statement about which faults actually occur.

For fresh data `1100`, the ones count is two and `p=0`, yielding `11000`. A flip at position 1 gives `01000` (one one, mismatch); flips at positions 1 and 2 give `00000` (zero ones, pass). A word of all zeros is not inherently invalid. This is the prescribed independent parity example; reproduce it by counting ones and by XOR.

**Checkpoint:** Can two valid even-parity words differ at two positions? Yes: `11000` and `00000` do. The receiver has no information from the parity bit alone to distinguish those two valid possibilities.

## 6. ECC architecture — data, check bits and syndrome

### 6.1 The protected unit

A codeword is the encoded unit to which the code's guarantee applies. It includes data bits and redundant check information. The encoder computes the check information from the data. The decoder receives a potentially changed codeword, calculates checks, interprets their results, and returns corrected data where supported or reports an error. A syndrome is the pattern of check results relative to the valid-codeword conditions. It may be expressed as several bits or as a numeric index in a particular code. A nonzero syndrome indicates a failed check condition for the codes discussed here; a zero syndrome alone is not proof that no corruption occurred. Some algorithms use an additional overall parity check as well.

```text
write: data --> encoder --> data + check information --> protected storage
read:  stored codeword --> decoder/check --> correct if supported / report error
```

The encoder and decoder are mathematical operations implemented with hardware logic in a memory system. Combinations of XOR gates can generate the check bits and check results. The implementation can use pipeline stages, multiplexers, storage, and controller state. Check bits may be stored beside data, in reserved regions, or inside a DRAM chip depending on the protection scheme. This diagram is functional, not a statement that all processors use exactly this pipeline.

### 6.2 Why more check information can locate errors

Imagine three independent check results, each either pass or fail. Their combined pattern can take eight possible values (000 through 111). If every single-bit error in a seven-position word causes a different nonzero pattern, one pattern can indicate no mismatch and seven can identify different single-error positions. This is the basic intuition behind Hamming-style coding. Merely adding arbitrary extra bits is not sufficient: the checks must have a structure appropriate to the required error guarantee.

A check result is about the protected representation, not a physical diagnosis. Even when a syndrome locates a bit within an illustrative word, it does not tell you the faulty physical chip, the cause of the error, or whether a component must be replaced. Actual hardware maps and logs require platform-specific interpretation.

### 6.3 SECDED guarantees and limitations

SECDED means single-error correction and double-error detection. Under the declared codeword and error model, one flipped bit can be corrected, and two distinct flipped bits in the same codeword can be detected as uncorrectable by that decoder. This applies to check-bit errors as well as data-bit errors for an appropriate full-codeword SECDED code.

| Number of distinct erroneous bits in one codeword | Guarantee of the illustrative SECDED decoder |
|---:|---|
| 0 | No error indication; correct data returned |
| 1 | Correct the erroneous position and recover data |
| 2 | Detect an error and withhold an assumption of corrected data |
| 3 or more | No general guarantee of correct classification or recovery; a decoder can miscorrect or an error can go undetected |

Two erroneous bits in two separate codewords are not the same as two erroneous bits in one codeword. If each affected codeword contains only one error and both are protected by the assumed SECDED code, both can be individually corrected. Conversely, one device fault can disturb multiple bits within a codeword; whether a particular stronger code can handle it depends on that design. Do not infer chip-failure tolerance from the word SECDED.

## 7. Optional explanatory model E — a small extended Hamming code

This section is a bounded illustration of the syndrome concept, not a requirement to design a production code. Learn the parity and SECDED meaning first. You can work through the following eight-position paper model without matrix algebra. Detailed code construction and proofs belong to a later mathematics or reliability topic.

### 7.1 Declared model and encoder

Use four data bits and four check bits, one of which is an overall parity bit. Number positions from 1 through 8, left to right. Positions 1, 2 and 4 are subset-parity bits (`p1`, `p2`, `p4`); positions 3, 5, 6 and 7 carry data (`d1` through `d4`); position 8 carries overall parity `p8`. Each subset check requires even parity. The overall check covers all eight positions. All bits are assumed to have been encoded correctly before errors are introduced. The checker itself is assumed correct.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Role | p1 | p2 | d1 | p4 | d2 | d3 | d4 | p8 |
| Check group 1 | yes | — | yes | — | yes | — | yes | — |
| Check group 2 | — | yes | yes | — | — | yes | yes | — |
| Check group 4 | — | — | — | yes | yes | yes | yes | — |
| Overall group | yes | yes | yes | yes | yes | yes | yes | yes |

For data `1011`, place the four bits at positions 3, 5, 6, 7. Compute the three subset parity bits so each listed group has even parity:

```text
p1 = d1 XOR d2 XOR d4 = 1 XOR 0 XOR 1 = 0
p2 = d1 XOR d3 XOR d4 = 1 XOR 1 XOR 1 = 1
p4 = d2 XOR d3 XOR d4 = 0 XOR 1 XOR 1 = 0
first seven bits = 0110011  (four ones)
p8 = XOR of first seven bits = 0
complete encoded word = 01100110
```

Check by counting ones in positions 1,3,5,7 (two), 2,3,6,7 (four), 4,5,6,7 (two), and the whole word (four). Each count is even.

### 7.2 Decoder and syndrome

Let `rj` be the received bit at position `j`. Recompute the three subset checks including the parity bits and also the overall check `q`.

```text
s1 = r1 XOR r3 XOR r5 XOR r7
s2 = r2 XOR r3 XOR r6 XOR r7
s4 = r4 XOR r5 XOR r6 XOR r7
s  = s1 + 2*s2 + 4*s4
q  = r1 XOR r2 XOR r3 XOR r4 XOR r5 XOR r6 XOR r7 XOR r8
```

The numeric syndrome `s` is between 0 and 7. Here it identifies positions 1–7 when exactly one of them is erroneous. For instance, a flip at position 6 fails groups 2 and 4, so the syndrome is `2+4=6`. Position 8 is outside all three subset groups, so a flip there fails only overall parity. The four-case decision table assumes no more than two distinct bit errors in the codeword.

| Subset syndrome s | Overall check q | Decoder action under the stated model |
|---:|---:|---|
| 0 | 0 | Accept without correction |
| 1–7 | 1 | Flip indicated position s; return corrected data |
| 0 | 1 | Flip overall parity position 8; return corrected data |
| 1–7 | 0 | Detect double error; do not guess a correction |

The overall check differentiates an odd error count from an even count. In the two-error case the syndrome is nonzero: two distinct positions among 1–7 have distinct nonzero check patterns whose XOR is nonzero, and a pair including position 8 still leaves the nonzero pattern of its other position. The decoder therefore detects every pair under its assumptions. It cannot identify every arbitrary larger pattern using the same table.

### 7.3 Four independently reset worked cases

Start each row from `01100110`, not from the previous corrupted row.

| Flipped positions | Received bits | s1 | s2 | s4 | s | q | Action |
|---|---|---:|---:|---:|---:|---:|---|
| None | `01100110` | 0 | 0 | 0 | 0 | 0 | Accept data 1011 |
| 6 | `01100010` | 0 | 1 | 1 | 6 | 1 | Correct position 6; data 1011 |
| 8 | `01100111` | 0 | 0 | 0 | 0 | 1 | Correct position 8; data 1011 |
| 3 and 6 | `01000010` | 1 | 0 | 1 | 5 | 0 | Detect uncorrectable; no data accepted |

In the last row, groups 1 and 4 fail and group 2 passes. Overall parity is even, so blindly flipping position 5 would be wrong. The extra check prevents that single-error correction decision for this pair.

**Outside the guarantee:** Flip positions 1, 2 and 3 from the original. The received word `10000110` has `s=0` and `q=1`. The same table attempts to correct position 8, producing `10000111`, which satisfies all checks but decodes to data `0011` rather than `1011`. This is a deliberate mathematical counterexample, not an actual hardware test. Even four flips (positions 1,2,3,8) lead directly to that different valid codeword. This demonstrates why a successful decode indication is not absolute proof of the originally intended data outside the declared error model.

Do not apply these particular bit positions to an actual memory controller, or infer that all SECDED implementations report a syndrome with these exact values. This miniature (8,4) model has four data bits and eight total bits for ease of study. The roadmap's 64+8 example is a separate overhead model.

## 8. Mathematical foundations — redundancy and useful capacity

### 8.1 Two different denominators

Let `d` be data bits per codeword, `c` be check bits and `n=d+c` be total encoded bits. Take `d>0`, `c>=0` as integers. A ratio comparing additional storage to useful data is different from the fraction of the total encoded representation occupied by checks.

```text
n = d + c                            bits per codeword
redundancy relative to data = c/d    dimensionless ratio
check fraction of total = c/n        dimensionless ratio
payload fraction of total = d/n      dimensionless ratio
percent = ratio * 100
```

Check fraction plus payload fraction is exactly one. Redundancy relative to data plus payload fraction is not generally one: they do not use the same denominator. With a payload of `K` whole codewords, total encoded storage is `K*n` bits, additional storage is `K*c` bits. If a hypothetical payload is not a whole number of data units, a separately defined packing scheme is needed; do not assume fractional codewords can be stored.

### 8.2 Original roadmap worked example — 64 data + 8 check bits

Under this conceptual example, `d=64`, `c=8`, and `n=64+8=72` physical bits per encoded word. Eight bits equal one byte, so the data corresponds to 8 B and the encoded representation to 9 B. The extra storage is 1 B per encoded word.

```text
check/data  = 8/64 = 1/8 = 0.125 = 12.5%
check/total = 8/72 = 1/9 ≈ 0.111111 = 11.11%
data/total  = 64/72 = 8/9 ≈ 0.888889 = 88.89%
```

The first percentage answers “How much larger is the representation than its payload?” The second answers “What fraction of encoded bits are checks?” Neither is a measured latency penalty. Under the stipulated SECDED guarantee, one bit can be corrected, two can be detected but not corrected, and larger patterns have no universal recovery guarantee. The numbers do not prove which code is used in a real system. An appropriate code and decoder must provide the stated property; check-bit count alone does not establish it.

This is a representative codeword arithmetic example, not a universal DIMM width or description of every DDR5 channel. Modern memory designs can organize check information differently. In lesson 05, bandwidth uses user-data payload width, not check bits. A 64-bit payload path in a model remains 8 payload bytes per transfer, not 9, even if a separate 8-bit check path is present. Whether check traffic shares resources or uses additional physical lanes affects actual implementation and cost.

### 8.3 Additional practice and capacity interpretation

Suppose an invented representation has 32 data bits and 7 check bits. Total is 39 bits. Check/data = `7/32*100=21.875%`; check/total = `7/39*100≈17.95%`; payload fraction is `32/39≈82.05%`. This arithmetic exercise makes no assertion about the code's correction strength. Model E's 4+4 representation has 100% redundancy relative to data, 50% check fraction and 50% payload fraction. A small educational word can have a very different overhead from an enterprise memory system.

For 1,024 complete 64+8 codewords, the payload is `1,024*8 B=8,192 B=8 KiB`; extra storage is `1,024*1 B=1,024 B=1 KiB`; total is 9,216 B = 9 KiB. For a conceptual 16 GiB of payload using the same exact 8:1 ratio with no other overhead, checks add 2 GiB-equivalent and total encoded storage is 18 GiB-equivalent. These are bit-count equivalents, not claims about a marketed DIMM's usable capacity or OS-reported memory. A side-band implementation may supply check storage separately; an inline implementation can reserve space in an addressable region. Firmware and OS reservations may further affect usable capacity. Distinguish installed, usable, available and encoded representation capacity.

## 9. System-level ECC versus DDR5 on-die ECC

### 9.1 Where the checks live matters

A DDR5 DRAM chip contains internal error correction for certain errors within its own array. The internal check information is generated and consumed inside the device. The device may make additional internal maintenance information available through platform-specific mechanisms, but ordinary host data transfers and host-visible reporting must not be assumed to expose all internal corrections. On-die ECC alone does not establish protection of data crossing the external controller-to-device interface.

A representative system-level design computes check information at a memory-controller boundary and checks it when data returns. In a side-band design additional check storage and transfer capacity are provided alongside data. Other implementations can reserve storage for checks without a separate physical check-bit lane (inline ECC). These are architecture concepts, not a list of supported features on your machine. The exact protected regions, transfer paths, check generation, reporting and recovery must be confirmed for the actual system.

```text
Representative controller-based protection (functional boundary)

  CPU / cache hierarchy
           |
  memory controller encoder / decoder <--> error reporting (if exposed)
           |   data + system check information (logical view)
  =========|================================== system memory path
           |
  DRAM device(s) and check storage
           |
           +-- inside a DDR5 DRAM die:
               internal encoder / array / internal decoder
               (its own internal protection boundary)

  Neither boundary alone implies protection of every other component.
```

The nested protection layers do not establish that every possible path is covered. A data path can be checked while another command, address, cache or interconnect path uses different protection. Separate link-level mechanisms such as error-detecting codes can supplement memory protection, but their capabilities must be evaluated separately. Do not use the phrase end-to-end as a blanket promise; name the actual endpoints and protected failure modes.

| Property | DDR5 on-die ECC alone | Controller/system-level ECC (representative) |
|---|---|---|
| Typical check boundary | Inside DRAM die | Controller-defined protected memory representation/path |
| Internal DRAM error protection | Certain internal errors | Depends on code and device organization; may coexist with on-die ECC |
| External data-transfer errors | Not established by on-die ECC alone | May be covered within the specified protected data path |
| Host-visible corrections | Not necessarily exposed to host | May be exposed by controller, firmware or OS instrumentation |
| Guarantee of all memory paths | No | No; verify the stated boundaries |
| Evidence needed | Device documentation | Controller, platform, memory, firmware, active configuration and reporting documentation |

### 9.2 Capability, configuration and reporting are separate facts

A supported processor or controller does not by itself prove the installed module and platform support a desired protection mode. A compatible module does not prove enabled protection. Enabled protection does not guarantee every error is counted in the same report. A guest VM may not expose host ECC information at all. A reported difference between total and data width may be an indication of check-bit organization, but is not conclusive evidence of enabled end-to-end protection. The proper response is to distinguish confirmed, reported, inferred and unknown statements.

A useful inventory record has four separate fields: capability supported, active protection mode and coverage, reporting availability and observation interval, and source/context. If one field is missing, mark it unknown. Do not change settings to discover an answer. Read-only inventory is optional in the module lab, and the supplied synthetic specification is a complete safe substitute.

## 10. Memory reliability operations and error reports

### 10.1 Corrected versus uncorrectable events

A corrected error (CE) report means a reporting mechanism indicates a detected error was corrected at its stated boundary. A detected uncorrectable error (UE) means the relevant mechanism could not correct the error. A system can have distinct event categories for recoverable, deferred and fatal conditions. Recovery may involve a retry, isolation of an affected region, workload restart, failover or shutdown under the platform's incident policy. An uncorrectable ECC event does not by itself determine which action is appropriate, and an application may be affected even if the whole system continues running.

Scrubbing is a reliability operation that reads protected data, checks it, corrects it if possible and rewrites the corrected representation when appropriate. Background patrol scrubbing can find latent errors before a normal workload reads the location. This can reduce the chance that another error accumulates in the same protected word before the first is repaired. It uses resources and is not the same as DRAM refresh, which maintains charge-based state, or disk flushing, which concerns persistence. Real scrub implementation and scheduling depend on the platform. Region retirement, page offlining or device repair may be supported by some systems; those features are outside the practical scope here.

### 10.2 Original roadmap synthetic logs

```text
Synthetic report A (not a real machine log)
protection: stipulated system SECDED for the modeled word
observation: defined sample interval
corrected=3
uncorrected=0
```

Three corrected and zero uncorrected events were reported in this example for the stated interval and reporting scope. It is reasonable to record the events and monitor for recurrence or changes. It is not justified to claim three faulty DIMMs, three distinct addresses, three bit flips across all memory, or fault-free operation. Counting semantics depend on the reporting facility. A rising corrected count may warrant investigation, but thresholds and incident severity depend on policy and the exposure population.

| Synthetic case | Correct interpretation | Safe response |
|---|---|---|
| One corrected single-bit error in a stipulated SECDED word | Corrected within the declared scope | Record event/context and monitor; follow incident policy for recurrence |
| Detected double-bit uncorrectable error in one stipulated word | Detected, not repaired by that code | Escalate according to incident policy; do not assume data safe or mandate a particular system action |
| ECC capability/status absent from report | Unknown | Record missing field and seek authorized documentation; do not infer non-ECC |
| Known reporting facility returns zero corrected and zero uncorrected for a defined interval | Zero events reported by that facility | Record interval and scope; not proof of fault-free memory |

For a worked counter calculation, assume a hypothetical monotonic CE counter in the same scope and with no reset or wrap: at hour 0 it is 3 and at hour 2 it is 7. The difference is `7-3=4` reported increments, or an interval-average of 2 increments/hour. If the counter reset, wrapped, changed scope, or was aggregated differently, subtraction would not have that interpretation. This is not a physical bit error rate, because the denominator is time rather than protected bits, requests, or bit-hours, and it is not necessarily a count of distinct faults. A missing counter is not a numeric zero. Avoid comparing counts with different uptime or reporting coverage.

## 11. Engineering trade-offs and applications

Hardware ECC can improve integrity and reduce interruptions caused by correctable errors. Stronger protection may cover additional fault classes, but cost depends on code structure, storage organization, transfer resources, implementation and workload. Do not turn the example's 12.5% extra bit storage into a universal cost or performance percentage. Additional logic may introduce latency, consume energy or require extra storage; dedicated paths can make some costs distinct from user-payload bandwidth. Scrubbing also consumes some resources. The decision is an engineering trade-off among integrity requirements, availability targets, performance, cost and operational visibility.

| Discipline | Concrete relevance | Limitation or complementary control |
|---|---|---|
| Software engineering | In-memory buffers and computations should receive reliable data | Type checks, testing and input validation still needed |
| Data engineering | Large ETL joins, aggregations and in-memory partitions can be corrupted by errors | Check dataset quality, validate outputs, preserve recoverable sources |
| Backend and distributed systems | Database caches and replicated services need error containment | A wrong value can be replicated; replication is not automatically integrity checking |
| DevOps and SRE | Interpret reliability telemetry with time windows and scope | Incident policies, alerting and approved maintenance are still needed |
| Machine learning and deep learning | Parameters, activations and optimizer state can be affected by corrupt values | Numerical checks, reproducible experiments, known-good checkpoints and evaluation |
| MLOps and AI infrastructure | Long-running jobs and model serving require trustworthy compute and recovery | Platform-specific host and accelerator protection, observability and checkpoint validation |

Example: a training worker holds optimizer state in memory. A correctable error may be corrected before the state is consumed, depending on coverage. A detected uncorrectable event could require the operator to quarantine the affected result and restart from a validated checkpoint under the established policy. An ECC feature in host RAM does not prove the GPU's local memory, the interconnect, the storage checkpoint or all tensors are protected. A checkpoint can itself contain bad data if no integrity or application-level validation was performed. Checkpoint frequency, retention and recovery cost are separate design decisions. This example is a reasoned scenario, not a reported incident or predicted error rate.

RAS stands for reliability, availability and serviceability. Reliability concerns correct operation over time, availability concerns whether required service is available, and serviceability concerns detecting and resolving problems. Error correction supports reliability; isolation and recovery may support availability; meaningful reporting and maintenance support serviceability. The three are related and can have competing costs. ECC is not a security mechanism against arbitrary malicious modification, not a replacement for authenticated integrity checks where needed, and not a substitute for backups or software correctness.

## 12. Guided practical activity — paper ECC ledger

**Purpose:** Independently execute a bounded bit-string model and produce reproducible evidence of parity checking, syndrome interpretation and error-report reasoning. This is a local paper exercise. It never changes computer memory settings or generates a physical fault. Use paper, a calculator or a plain-text worksheet; no macro, special hardware or code required. Work on strings of at most eight bits in this activity. If an unexpected real system error appears while studying, stop the activity and report it through the authorized support/incident route rather than investigate by altering hardware.

### 12.1 Prepare the ledger

1. Write the data `1100` and compute its even-parity bit. Create three separate copies of the five-position word, then leave one unchanged, flip position 1 in the second, and flip positions 1 and 2 in the third. Count ones and XOR each result.
2. Separately prepare the eight-position model E using data `0101`. Write the role row and encode it using Section 7. Compute the parity checks before simulating any changes.
3. Make four independent copies of that encoded word. On the paper copies only, apply no flip, a flip at position 5, a flip at position 8, and flips at positions 2 and 7. For each compute `s1`, `s2`, `s4`, `s`, and `q`. Record decoder decision, corrected word if appropriate, and returned data only if accepted. Do not attempt correction in the double-error case.
4. Fill a reliability worksheet with the four synthetic cases in Section 10.2. Include code/scope, observed (synthetic) field, interpretation, unknowns and safe response. Write a new hypothetical corrected and uncorrectable case as required by learning-notes Section 7.2. Explain why missing ECC status is unknown, not disabled.
5. Calculate both overhead fractions for the original 64+8 example and a fresh hypothetical 16+6 example. Use both fraction and percent forms and label the denominators.

| Case ID | Original word | Flipped positions | Received word | Checks / syndrome | Decision | Output or withheld |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 12.2 Reference results — compare after executing

For data `0101`, compute the check bits directly: `p1=0 XOR 1 XOR 1=0`; `p2=0 XOR 0 XOR 1=1`; `p4=1 XOR 0 XOR 1=0`. First seven bits `0100101` have three ones, so `p8=1`. Encoded word `01001011`.

| Flips | Received word | s1 | s2 | s4 | s | q | Expected result |
|---|---|---:|---:|---:|---:|---:|---|
| None | `01001011` | 0 | 0 | 0 | 0 | 0 | Accept `0101` |
| 5 | `01000011` | 1 | 0 | 1 | 5 | 1 | Correct 5, return `0101` |
| 8 | `01001010` | 0 | 0 | 0 | 0 | 1 | Correct 8, return `0101` |
| 2,7 | `00001001` | 1 | 0 | 1 | 5 | 0 | Detect uncorrectable |

The 16+6 overhead calculation gives total 22 bits, check/data `6/16=37.5%`, check/total `6/22≈27.27%`. Neither overhead implies a specific code. The simple parity reference is Section 5.3. These results are expected reference-model outputs, not evidence of your execution. Record your actual manual operations separately, even if an answer was incorrect on the first attempt.

### 12.3 Independent variation and evidence requirements

Choose another four-bit pattern not used above. Encode it once, predict the result of one data-bit error, one check-bit error and two distinct bit errors. Then independently execute each paper case and compare the check results with your prediction. For a correctable error, verify that the corrected word equals the original encoded word. For an uncorrectable case, verify that your ledger explicitly withheld correction. Explain why a larger error pattern need not be classified correctly. Create a different overhead example and verify it by converting check bits and data bits to the same units.

Save the original prediction, actual paper ledger, reference comparison, correction/retest if needed, date and model description in your own notes. Label invented reports as synthetic input, expected answers as reference-model output, and a genuinely completed paper run as simulator observation (paper model). A hypothesis about a physical host is not a hardware observation. Record consulted resource IDs and dates separately in the workbook's source register; the lesson itself is an instructional resource, not a claim that you have executed an activity or inspected a system. Never share full host identifiers, private logs or memory contents. No firmware changes, fault injection, ECC disabling, stress tests, memory dumps, privileged commands or actual system configuration changes are permitted.

## 13. Common mistakes and systematic troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Treating parity as correction | One mismatch cannot identify which position changed | Distinguish detection from reconstruction |
| Treating even parity pass as proof of integrity | Even-weight corruption can preserve parity | State the odd-error detection guarantee |
| Confusing syndrome with a physical address | A check pattern identifies a position only within a declared code | Specify the codeword and mapping; don't infer chip failure |
| Flipping the indicated syndrome bit on every nonzero syndrome | Double errors can produce a nonzero syndrome | In model E also check overall parity |
| Saying SECDED corrects two bits | The stated guarantee is correction of one, detection of two | Explain the protected unit and error count |
| Assuming every two-bit error means a fatal crash | System recovery and containment vary | Follow documented incident policy |
| Calling 8/72 the extra capacity relative to data | Wrong denominator | Use 8/64 for relative overhead and 8/72 for total fraction |
| Counting check lanes as user-data bandwidth | Check information isn't additional payload | Apply lesson 05 payload-width definition |
| Calling all DDR5 system ECC | On-die and controller protection cover different boundaries | Verify enabled system mode and reporting |
| Interpreting missing fields as zero or disabled | Absence of evidence is not a negative measurement | Record unknown and scope |
| Treating zero errors as proof of fault-free operation | Reporting can miss events or cover only certain components | Record the interval and instrumentation |
| Confusing scrubbing with refresh or backup | Different operations and failure models | Explain checking, retention and persistence independently |

If your computed syndrome is unexpected, first confirm that all cases start from the same original codeword. Verify the roles of positions 1–8, recount each parity group, and independently recompute XOR. If the overhead percentages differ, write the numerator and denominator in bits before converting to percent. If a hardware conclusion seems obvious from a synthetic report, rewrite it as a conditional statement with an explicit evidence class. Stop rather than make a physical change or bypass a permission restriction.

## 14. Independent practice questions

Complete these before reading the key. Explain your reasoning rather than give only a numerical result.

1. Define fault, bit error, detection and correction. Explain how a corrected error can avoid a workload-visible failure.
2. Encode data `1001` with even parity. Show count and XOR checks.
3. For your encoded word in Q2, flip the first position; then separately flip positions 1 and 4. Classify both cases.
4. Explain why a flip in the appended parity bit is detectable but not independently locatable by the parity check.
5. Explain what a codeword and syndrome are. Draw an encoder/storage/decoder path.
6. State the SECDED guarantees for 0, 1, 2 and at least 3 erroneous bits in a single word.
7. Compare two single-bit errors in separate protected words with two errors in one protected word.
8. In model E, encode data `0010`; verify each parity group and overall parity.
9. Starting with Q8's encoded word, flip position 4. Compute all checks, identify the decision and recover data.
10. Reset Q8 and flip positions 1 and 8. Compute all checks and explain why no correction is attempted.
11. In the original 64+8 example, compute total encoded bits and both overhead percentages. Explain why neither is a latency penalty.
12. A hypothetical representation has 48 data bits and 6 check bits. Compute total, redundancy relative to data and check fraction of total. Do not infer protection strength from the sizes.
13. For 2,048 whole 64+8 codewords, calculate payload, checks and total in bytes and KiB.
14. A 64-bit payload path with separate 8 check bits runs at 3,200 MT/s in the stipulated ideal model. Calculate the payload peak for one path; explain why check bits are not payload.
15. Explain on-die ECC versus controller-based ECC. What evidence would establish system-level protection capability, enablement and reporting?
16. A synthetic CE counter increases from 9 to 15 during a 3-hour interval without reset or scope change. Compute the reported increment rate; explain at least two limits of this figure.
17. Classify an unknown ECC field, a reported zero UE count, a CE report and a detected UE report. Provide a safe response for each.
18. Explain why scrubbing differs from refresh and why ECC cannot replace a validated training checkpoint, backup or software correctness checks.

## 15. Worked answers and independent verification

1. A fault is the underlying cause/defect, an error is incorrect state relative to the intended state, detection signals an inconsistency, correction reconstructs intended data under a code's guarantee. Correction before consumption can avoid incorrect computation; not all faults are recoverable.
2. `1001` has two ones; parity bit 0; word `10010`. `1 XOR 0 XOR 0 XOR 1 XOR 0=0`.
3. First flip gives `00010`, one one, mismatch. Positions 1 and 4 give `00000`, zero ones, parity passes despite two changed data bits. Both begin from `10010`.
4. Changing any one position changes odd/even parity. A parity bit error and a data bit error generate the same mismatch signal. The location is not determined.
5. A codeword is the protected encoded unit including check information. A syndrome is a pattern of checks evaluated on the received word. Draw `data -> encoder -> encoded storage -> decoder -> accepted/corrected data or error report`; identify the protection boundary.
6. For the declared SECDED model: no flip gives valid data; one erroneous position is corrected; two distinct erroneous positions are detected as uncorrectable by that decoder; no general guarantee of correct classification or recovery for three or more. The error model and codeword scope matter.
7. Under the assumed guarantee each single-error word can be corrected separately. The double-error word is detected but not corrected. A count of two across a machine doesn't specify their distribution among codewords.
8. Data positions 3,5,6,7 contain 0,0,1,0. `p1=0 XOR 0 XOR 0=0`, `p2=0 XOR 1 XOR 0=1`, `p4=0 XOR 1 XOR 0=1`. First seven `0101010` contain three ones; `p8=1`. Encoded `01010101`. Group 1 contains zero ones, group 2 contains two, group 4 contains two; overall four. All even.
9. Flip position 4 → `01000101`. Checks `s1=0`, `s2=0`, `s4=1`, `s=4`, `q=1`. Correct position 4, restore `01010101`, extract positions 3,5,6,7 → `0010`.
10. Flip positions 1 and 8 → `11010100`. Checks `s1=1`, `s2=0`, `s4=0`, `s=1`, `q=0`. Detect double error; do not correct or accept data. Syndrome is not zero even though overall parity passes.
11. `64+8=72` bits; `8/64=12.5%`; `8/72≈11.11%`. These are storage ratios, not timing measurements.
12. `48+6=54` bits; `6/48=12.5%`; `6/54≈11.11%`. Equal ratios to the 64+8 example do not establish an identical protection scheme.
13. `2,048*8=16,384 B=16 KiB` payload; `2,048*1=2,048 B=2 KiB` checks; sum `18,432 B=18 KiB`.
14. `3200*10^6*(64/8)=25,600,000,000 B/s=25.6 GB/s`. The separate check lane contributes no additional user payload; this is ideal capacity, not an observed rate.
15. On-die ECC protects certain internal array errors; by itself it doesn't establish external controller-path coverage. A controller-based scheme protects a declared representation across its own boundary. Verify controller/CPU, platform, compatible memory, firmware and active mode, documented coverage and reporting facility. Keep unsupported fields unknown.
16. `15-9=6` increments; `6/3=2` reported increments/hour. Not a physical bit-error rate; may not represent distinct faults; depends on reporting semantics and observation scope; cannot establish other components' health.
17. Unknown: record missing evidence; zero UE: zero events reported in defined coverage, not fault-free; CE: record and monitor according to policy; UE: escalate per incident policy and avoid assuming affected data is correct. No universal shutdown conclusion follows.
18. Refresh restores DRAM cell state, scrubbing checks protected content and rewrites corrected state where possible. ECC is bounded error protection; it does not make volatile data persistent, fix program bugs or guarantee checkpoint integrity. Use validation, recoverable copies and policy-based recovery as independent controls.

## 16. Fresh mastery assessment and remediation

Attempt independently before consulting the key. The required core tasks are parity/SECDED reasoning, two overhead calculations and four synthetic event classifications. The optional syndrome illustration can strengthen the explanation but must not displace those requirements.

**Task A — parity and correction limits.** Encode `1110` with even parity. Starting independently from that encoded word, flip position 2, then in a separate copy flip positions 2 and 5. Show parity checks and explain why neither a parity pass nor a mismatch identifies the correct original data in general. State the SECDED guarantees and explain how two errors split across two protected words differ from two errors in one word. Draw the write/read protection diagram.

**Task B — first overhead calculation.** For an invented 128 data + 16 check-bit representation, calculate total bits, extra storage relative to data and check fraction of total. Give exact fractions and percentages. Explain why those ratios do not establish a correction guarantee or achieved memory bandwidth.

**Task C — second overhead calculation.** For an invented 16 data + 5 check-bit representation, calculate total bits, check/data percentage, check/total percentage and payload fraction. Verify that the last two fractions sum to one. This is an arithmetic model only.

**Task D — four synthetic reliability cases.** For each classify the event/status, state what remains unknown and choose a safe response. (i) A protected codeword with declared SECDED reports a corrected one-bit error. (ii) A declared SECDED word reports a detected two-bit uncorrectable error. (iii) A guest VM exposes no ECC status or counters. (iv) A documented reporting facility shows `corrected=0`, `uncorrected=0` for a two-hour interval. Explain on-die ECC versus system-level ECC, and why neither CE nor UE determines the whole system's future behavior. Complete workbook Section 7.2 with your own fresh synthetic case and separate evidence labels.

### 16.1 Reference criteria and answer key (after attempting)

| Task | Required evidence | Reference result |
|---|---|---|
| A | Encoded word, both independent flip cases, explanation, diagram | `11101` (four ones); flip 2 → `10101` (three ones, fail); flip 2 and 5 → `10100` (two ones, pass); parity alone does not locate error; SECDED correct one, detect two per protected word, larger patterns not guaranteed; diagram identifies code boundary |
| B | Exact total, both denominators and limitation | 144 bits; `16/128=1/8=12.5%`; `16/144=1/9≈11.11%`; size doesn't prove code strength or throughput |
| C | Exact total, all three ratios and check | 21 bits; `5/16=31.25%`; `5/21≈23.81%`; `16/21≈76.19%`; check+payload fraction = `21/21=1` |
| D | Four correctly classified cases, unknowns, safe action and distinction | CE record/monitor; UE detected but uncorrectable by that mechanism, escalate per policy; missing guest fields unknown; zero reported events scoped to facility/interval, no fault-free claim; DDR5 on-die ECC alone insufficient proof of system-level coverage |

Use the existing 0/1/2 competency scale: 0 = incorrect or unsupported assessed attempt, 1 = partial or guided, 2 = independently correct, explained and reproducibly verified. Not assessed is separate. Preserve original scores and fresh retests; do not award 2 for copying the key. All required core tasks must be demonstrated independently and all missed concepts corrected. For a parity error, choose another data word and recalculate three cases. For overhead errors, choose new bit counts and label denominators before solving. For an incorrect reliability conclusion, write a fresh synthetic report with different values and separate observed fields, assumptions and unknowns. Reassess using fresh examples. No new module-level pass threshold is introduced here.

## 17. Summary, mastery checklist and laboratory handoff

Parity is a one-check-bit detection mechanism; an even-parity check detects odd-weight changes but cannot locate them or detect even-weight changes. ECC uses redundant information to protect a declared codeword. SECDED corrects one error and detects two within that unit under its stated model, but does not guarantee correction of two or correct classification of larger patterns. Check/data and check/total are different ratios. On-die protection inside DDR5 DRAM is distinct from host-visible system-level protection, and reporting is not identical to enabled capability. Scrubbing checks and repairs supported errors; refresh maintains the cell's stored state. Reliability requires architecture-aware evidence, safe incident response, backups and software correctness alongside error correction.

- [ ] I can explain parity, calculate its check bit and demonstrate single- and double-error cases.
- [ ] I can draw and explain the encoder, protected storage and decoder/check path.
- [ ] I can explain a syndrome and the SECDED guarantees and limitations per protected codeword.
- [ ] I can solve both fresh overhead problems with correctly labeled denominators.
- [ ] I can explain on-die versus system-level ECC, capability versus enablement versus reporting, and why unknown is not non-ECC.
- [ ] I can correctly classify all four fresh synthetic error/status cases and choose a safe response.
- [ ] I can distinguish scrubbing, refresh, backup, durability and software validation.
- [ ] I have executed the guided paper ledger and independent variation, recorded actual evidence and remediated errors.
- [ ] I have completed learning-notes Section 7.2 and recorded my independent mastery evidence.

This concludes the thirteen theoretical lessons of the module. Review phase 4 (lessons 10–13) and the prerequisite skills from earlier phases. The next scheduled file is `Labs/README.md`, the laboratory orientation and safe environment/evidence guide. The guided and independent cache labs, project and module-wide mastery assessment remain separate required deliverables. Completing this theoretical file is not equivalent to completing those gates. Continue to use synthetic specifications and paper-card models when authorized read-only host information is unavailable. Do not inject memory errors or change ECC, firmware or memory settings.
