# Practice Questions — Computer Systems and Digital Literacy

**Version:** 1.0  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Purpose:** Formative knowledge practice, correction, independent transfer and preparation for practical assessment.  
**Status:** Instructional reference; learner attempts and results have not been recorded.  
**Prerequisites:** Module 00 readiness, the corresponding numbered lesson(s), and the safety and evidence guidance in the module README. Use this file progressively as lessons are studied.

## 1. Learning and assessment contract

This question bank helps you retrieve concepts from memory, explain the mechanisms in your own words, apply them to new situations, and identify gaps before the laboratory and project work. It is not another theory textbook and it does not certify competence by itself. An engineer must be able to explain why a claim is true, which conditions matter, and what evidence is missing, rather than simply recognize the correct terminology.

By the end of this activity, you should be able to:

- Explain computation, input/output, hardware, software, firmware and data using unfamiliar examples.
- Compare computing-system types, identify core resources and draw conceptual component and abstraction diagrams.
- Distinguish physical connectors from protocols, applications from services and local/remote execution from client/server roles.
- Interpret hardware specifications, compare matched units and evaluate mandatory requirements without filling gaps by guessing.
- Apply safe inspection, evidence classification, privacy protection and downstream module boundaries.
- Diagnose your own misconceptions, complete a fresh equivalent question set and record actual progress.

**Study route:** Read [README.md](README.md) for the complete learning contract, use [learning-notes.md](learning-notes.md) to record evidence and corrections, and refer back to the relevant lessons when remediating. The [Labs README](Labs/README.md) and [Projects README](Projects/README.md) define practical and project expectations. The module exit gate is in [module-review-and-mastery-check.md](module-review-and-mastery-check.md); that assessment is separate from this practice bank.

### 1.1 How to use the file

1. Work through Set A as you finish the relevant lessons. Close the answer-key sections; collapse them or keep the editor above the divider. Write your own response before consulting notes, searching documentation or asking for help. For an unfamiliar lesson, study it first.
2. For each question, record the answer, reasoning or diagram, confidence (high/medium/low), and any unknowns. Label supplied scenarios as supplied; a written response is not an actual observation.
3. Compare your answers with the corresponding marking guidance. Award one point only when all essential elements are present and no material contradiction is included. Equivalent wording and sound alternative examples are valid. Mark incomplete, guessed-without-reasoning or materially incorrect responses zero; note the partial understanding for remediation.
4. Review the missed concept in its lesson, explain why the original answer was incomplete, and solve a fresh variation. Preserve the initial answer and score; do not silently overwrite errors.
5. After completing all 40 Set A items and correcting them, attempt Set B without notes or the key. Set B is a matched fresh equivalent set, not an additional final exam. If you have already read its solutions, use an unseen equivalent set generated from the item objectives or supplied by a reviewer instead.
6. Compare the fresh attempt with the key, apply the target and mandatory safety/evidence rules, and repeat remediation as needed. Record both attempts in the existing notes, not in a new required curriculum file.

The questions can be answered in short paragraphs, labeled diagrams or simple calculations. No programming, paid service, hardware purchase, administrator access or live network test is necessary. Use only authorized, nonsensitive observations if you choose to supplement a question with evidence. Do not stop services, install drivers, enter firmware setup, open hardware enclosures, change settings, disable security, or intentionally create failures for this exercise. Do not send a complete system report to anyone.

### 1.2 Question map and study checkpoints

| Set A / Set B item numbers | Lesson or topic | Main reasoning skill |
|---|---|---|
| 1–2 | 01 — Computation | Explain and distinguish problem, algorithm and program |
| 3–5 | 02 — IPOS | Trace roles, transient output and persistence |
| 6–8 | 03 — Hardware/software/firmware/data | Classify by role and representation |
| 9–11 | 04 — System types | Select systems by constraints and distinguish server role |
| 12–14 | 05 — Board, chipset and SoC | Explain functional topology and avoid universal claims |
| 15–19 | 06 — Core resources | Distinguish resources, limitations and measurement scope |
| 20–22 | 07 — Peripherals | Distinguish interfaces and verify capabilities |
| 23–25 | 08 — OS and services | Explain responsibilities and avoid unsupported diagnoses |
| 26–28 | 09 — Abstraction | Draw a layer trace and reason about failure boundaries |
| 29–31 | 10 — Local/remote | Identify execution and service roles, limits of inference |
| 32–35 | 11 — Specifications | Compare units and mandatory requirements |
| 36 | Lab scope | Identify guest versus host resource boundaries |
| 37 | Safety | Respond safely to a privilege request |
| 38–39 | Evidence | Protect sensitive information and label supplied evidence |
| 40 | Handoff | Identify immediate and deferred curriculum topics |

Study items 1–8 after lessons 01–03, 9–22 after lessons 04–07, and 23–35 after lessons 08–11. Use items 36–40 when reviewing lab orientation and handoff. These checkpoints fit the module's existing sessions; they do not change the overall study-time estimate. A whole-set attempt may be split into several short sittings; preserve independent conditions throughout. No time limit is required. Correctness and reasoning matter more than speed.

### 1.3 Evidence and scoring are different

| Label | Meaning | Example |
|---|---|---|
| O | Directly observed | A built-in system view reports a field, or a saved note reopens |
| D | Documented | A manufacturer manual describes an exact model's interface |
| I | Inferred | A conceptual mechanism explains an observed outcome |
| S | Supplied or simulated | A hypothetical requirement matrix in a question |
| U | Unknown or unverified | Chipset model not established from permitted evidence |

The label describes the basis of a claim, not how confidently you express it. An O claim should describe what was actually observed; an inference based on an observation is still I. A supplied case does not become O when solved correctly. A screenshot of a displayed specification does not prove every physical hardware relationship. Retain only relevant fields, units, scope, date and source identity; redact identifying or unrelated details. Use U where the evidence cannot establish a value. Never invent observed results.

A formative item is scored 0 or 1. The existing module core competency scale is separate: 0 = missing/incorrect, 1 = partial or guided, 2 = independently demonstrated and verified as appropriate. A correct written answer cannot by itself establish a practical competency at 2.

## 2. Set A — Original 40 formative questions

Attempt every question. The table is the canonical module-wide formative question set. For diagram questions use labeled boxes and arrows; for numerical questions show units and the comparison. For safety and evidence questions state the action or distinction explicitly. Keep both answer keys closed.

| No. | Question | Lesson |
|---:|---|---|
| 1 | What is computation? Give a non-numerical example. | 01 |
| 2 | Distinguish a problem, algorithm and program using a calculator example. | 01 |
| 3 | Trace creating and saving a note through input, processing, output and storage. | 02 |
| 4 | Can one device be both input and output? Give two examples. | 02 |
| 5 | Why is a displayed result not necessarily saved? | 02 |
| 6 | Classify CPU, editor, boot firmware and a photograph. | 03 |
| 7 | Is firmware hardware? Explain. | 03 |
| 8 | Why can an executable be considered both represented data and software? | 03 |
| 9 | Compare laptop and desktop for a student needing portability. | 04 |
| 10 | Why is a server not necessarily a special physical enclosure? | 04 |
| 11 | Give an embedded-system example and a constraint it might have. | 04 |
| 12 | Distinguish motherboard, chipset, CPU and SoC. | 05 |
| 13 | Does an SoC necessarily contain all system RAM and storage? | 05 |
| 14 | Must all communication with memory pass through a separate chipset? | 05 |
| 15 | Explain the roles of CPU, GPU, RAM, storage and network adapter. | 06 |
| 16 | Why might an application not benefit from a GPU? | 06 |
| 17 | Distinguish physical cores and logical processors at introductory depth. | 06 |
| 18 | Can free disk space be treated as installed RAM? | 06 |
| 19 | Explain why a network link rate is not an internet-speed measurement. | 06 |
| 20 | Distinguish port, connector and protocol. | 07 |
| 21 | Does any USB-C port necessarily support a monitor? Why? | 07 |
| 22 | Identify three peripheral roles and their possible interfaces. | 07 |
| 23 | Name four responsibilities of an operating system. | 08 |
| 24 | Distinguish a running application from a background service. | 08 |
| 25 | Why is a busy background process not automatically a fault? | 08 |
| 26 | What is abstraction? Give a file-system example. | 09 |
| 27 | Draw the conceptual layers involved in saving a note. | 09 |
| 28 | A program cannot save. Which two layers might be involved, and what evidence would distinguish them? | 09 |
| 29 | Distinguish local and remote execution. | 10 |
| 30 | Can client and server run on one physical machine? | 10 |
| 31 | In a hosted AI API scenario, where might inference run? What cannot be inferred? | 10 |
| 32 | Distinguish installed RAM, current memory usage and available storage. | 11 |
| 33 | A machine has 8 GiB RAM, 12 GB free disk; requirements are 8 GiB RAM and 20 GB free disk. Verdict? | 11 |
| 34 | A requirement is 1 GiB; a display shows exactly 1 GB in decimal units. Are they equal? | 11 |
| 35 | If architecture compatibility is unverified but capacity meets minimum, can you assert compatibility? | 11 |
| 36 | Why might a VM report less RAM than the physical host? | Lab |
| 37 | An inventory tool requests administrator access. What should you do? | Safety |
| 38 | Which details must you remove before sharing a system report? | Evidence |
| 39 | Explain why a synthetic case is not live machine evidence. | Evidence |
| 40 | Which topic is next, and which module owns detailed GPU architecture? | Handoff |

## 3. Set B — Fresh equivalent 40-question retest

Attempt only after completing and remediating Set A. This set matches the same 40 item objectives and score allocation, but changes the prompts, examples or context. Treat the safety/evidence items (37–39) as mandatory correct. Handoff terminology in item 40 is intentionally the same target; do not consult the curriculum tree during the closed-note attempt. The scenarios are supplied and all numerical values are hypothetical. Do not browse the answer sections before attempting this set. If these prompts or answers are no longer fresh, use the variation guide in Section 7 to construct a new equivalent assessment with a reviewer before attempting it.

| No. | Question | Lesson |
|---:|---|---|
| 1 | A photo application groups image filenames by their first letter. Explain why this is computation and name the input, rule and output. | 01 |
| 2 | For a calculator finding the larger of 14 and 9, distinguish the problem, algorithm and program. | 01 |
| 3 | Trace entering a short shopping-list item, seeing it on screen and saving it in a fresh local file. Identify all four IPOS roles. | 02 |
| 4 | Give two devices other than a touchscreen that can receive input and produce output in a defined task. Explain both directions. | 02 |
| 5 | A calculator shows 42, but no history or file is retained. Explain why the display does not prove that the result can be retrieved tomorrow. | 02 |
| 6 | Classify a physical RAM module, a browser program, controller firmware instructions, and a saved audio recording. | 03 |
| 7 | A controller has a flash chip containing startup instructions. Which is hardware and which is firmware, and why? | 03 |
| 8 | A technician copies an application executable as a file without launching it. Explain the file's role while copying and its purpose when executed. | 03 |
| 9 | A learner alternates between home and a classroom, but also values expansion. Compare a laptop and desktop and justify a plausible choice. | 04 |
| 10 | An ordinary desktop shares a small application with authorized clients. Can it act as a server? Explain without assuming enterprise-grade reliability. | 04 |
| 11 | A battery-powered door sensor records an open/closed state. Identify its system category and one relevant design constraint. | 04 |
| 12 | Label four entities in a system description: the main board, supporting I/O controller functions, general-purpose execution cores, and a chip integrating CPU and other system functions. | 05 |
| 13 | A compact device uses an SoC with CPU cores and a memory controller. Must its RAM chips and storage be physically inside that SoC? | 05 |
| 14 | A diagram shows processor package directly connected to RAM, with a companion chipset connected to extra ports. Is the diagram necessarily wrong? Why? | 05 |
| 15 | A user edits an image, saves it, and sends it to a colleague. Explain the potential roles of the five core resources. | 06 |
| 16 | A small sequential calculation is run on a computer with a powerful GPU. Give a reason why adding GPU execution may not make it faster. | 06 |
| 17 | A system reports 4 physical cores and 8 logical processors. Explain what the two reported counts mean without claiming it has 8 physical cores. | 06 |
| 18 | A laptop has 8 GiB installed RAM and 200 GB free storage. A colleague claims it therefore has 208 GB installed RAM. Explain the error. | 06 |
| 19 | An Ethernet interface reports a 1 Gbit/s link. Can you conclude an internet download will transfer at 1 Gbit/s? Explain. | 06 |
| 20 | A cable plug fits into a laptop socket. Distinguish socket, plug and communication rules using the three technical terms. | 07 |
| 21 | A USB-C cable fits a laptop and monitor, but the laptop manual does not establish video output. Can you claim the display connection is supported? What must be checked? | 07 |
| 22 | Choose a microphone, a printer and a network adapter. For each give the functional role and one possible interface. | 07 |
| 23 | Explain four OS responsibilities that matter when opening, editing and saving a document. | 08 |
| 24 | Contrast a running music player and a print-coordination service; why does the absence of a window alone not prove something is a managed service? | 08 |
| 25 | A background helper's CPU usage rises while an authorized application opens. Is that sufficient to diagnose a fault? What would you check safely? | 08 |
| 26 | Explain how opening a named file illustrates abstraction. Identify what the application can request and what is hidden. | 09 |
| 27 | Draw a conceptual layer diagram for a note editor saving a new authorized practice file. Label an optional runtime and explain what the arrows mean. | 09 |
| 28 | A save operation reports an error in a training scenario. Give two distinct possible failure layers and for each identify one safe evidence check. | 09 |
| 29 | An offline editor changes text on a laptop; an online service converts a document on its own server. Classify the main computation in both examples. | 10 |
| 30 | A browser requests a page from a local service on the same computer. Identify client/server and whether two physical machines are required. | 10 |
| 31 | An authorized client sends a synthetic prompt to a hypothetical hosted model API and receives text. Where is the main inference expected, and name two details the response alone cannot establish. | 10 |
| 32 | A system view shows 16 GiB installed RAM, a 6 GiB used-memory metric and 40 GB free on one volume. Explain each without treating all three as interchangeable. | 11 |
| 33 | A hypothetical task requires 12 GiB RAM and 15 GB free storage, both mandatory. The machine reports 16 GiB RAM and 14 GB free storage. Evaluate both rows and the overall minimum. | 11 |
| 34 | A workload requires 2 GiB and the exact reported capacity is 2 GB in decimal units. Compare both in bytes and state whether the requirement is met. | 11 |
| 35 | A system meets all stated capacity and OS requirements, but the CPU architecture required by the workload has not been verified. Give the minimum verdict and the next evidence needed. | 11 |
| 36 | A virtual machine reports 4 GiB RAM; its host's installed RAM is not visible. Explain why the guest report does not establish host capacity. | Lab |
| 37 | A read-only inventory exercise opens a tool which now requests an administrator password. Describe your safe response. | Safety |
| 38 | You are preparing a system inventory excerpt containing CPU model, hostname, serial number, Wi-Fi name, IP/MAC addresses, username, private path and an unrelated personal document title. What should you keep/remove and what else should never be shared? | Evidence |
| 39 | A sample worksheet lists a fictional machine's RAM and storage, and your calculation is correct. Can you mark these specifications O and claim the live inspection is complete? | Evidence |
| 40 | After completing this module's final gate, which numbered module should you study next? Which numbered module owns detailed GPU and AI accelerator architecture? | Handoff |

## 4. Marking guide and diagrams — read after answering

Stop here if you have not attempted the set you intend to score. Keep Set B's key closed if you have only completed Set A. The answer guides are model reasoning, not evidence of a completed attempt. Award each item one point when the essential distinctions, examples and reasoning requested in the question are correct; additional explanatory details are feedback, not extra requirements. A technically defensible equivalent answer is acceptable. No partial points are added to the 40-item score.

For diagrams, correctness is judged by functional labels, appropriate boundaries and a clear explanation, not visual artistry or exact arrow styling. Example diagrams below are supplied conceptual models and not a verified physical topology.

### 4.1 Diagram reference for IPOS (A3/B3)

```text
Typing / keyboard input
          |
          v
Editor + OS + processing resources <--> working memory
          |                         \
          v                          save request
Display / output                          |
                                          v
                                  persistent file
                                  (reopen to verify)
```

Input, processing, output and retained information are the essential roles. The diagram is not a literal bus map and a save may involve buffering. Display can occur without a successful save.

### 4.2 Diagram reference for abstraction (A27/B27)

```text
Application (editor)
          |
          v
Optional runtime / library facilities
          |
          v
OS / file interface and resource management
          |
          v
Relevant device-control mechanisms
          |
          v
Storage hardware

Status / results return through relevant interfaces.
```

The optional runtime may be omitted when the example does not need it. Firmware participates at architecture-dependent points, not as a compulsory serial step. The diagram explains abstractions; it is not a captured system-call trace.

### 4.3 Diagram reference for same-machine roles (A30/B30)

```text
One authorized computing environment
+---------------------------------------+
| Client process  -- request --> Server |
| Client process  <-- response -- Server|
| Shared OS and available resources      |
+---------------------------------------+
```

The two roles can coexist on one machine. This is a conceptual example; no service installation, port scan or server launch is required.

## 5. Set A — Answer key and explanatory feedback

**A01.** Computation transforms represented information according to a procedure. Alphabetically ordering a list of names is an example: input names, comparison/order rule, ordered list. Numbers are not required.

**A02.** The problem is the task (find the total of two given quantities); the algorithm is the procedure (read both values, add, return the sum); the program expresses the procedure in executable instructions. A calculator executes it. Do not equate the physical device with the algorithm.

**A03.** Typing provides input; editor, OS and processing resources operate on represented text; the screen shows output; saving requests retention in a file on persistent storage. Reopening can verify content, not power-loss durability. Credit a conceptual trace with all four roles.

**A04.** Yes. A touchscreen displays information and senses touches; a network interface sends and receives data. Other valid pairs are acceptable if both directions are explained.

**A05.** A screen can display a temporary result from working state without writing it to a persistent file. Display and persistence are separate operations; seeing the result does not establish that it was saved.

**A06.** CPU: hardware; editor program: software; boot firmware: firmware, a kind of software; photograph file: data. Identify the artifact by function, not the material containing its bytes.

**A07.** No. Firmware consists of specialized software instructions associated with hardware/platform control. The chip storing them is hardware. Some firmware may be updated, but do not attempt updates in this module.

**A08.** A stored executable is represented information that can be copied or stored as data; by intended role it contains program instructions for execution. Classification depends on the context, not a contradiction.

**A09.** A laptop often integrates a battery and display and is suited to portable work; a desktop may provide more expansion, cooling or serviceability depending on model. Choice depends on workload and constraints. Give at least one meaningful trade-off.

**A10.** Server describes a service-providing software role as well as a hardware market category. A laptop, dedicated machine or virtual machine can provide services. An enclosure is not the defining condition.

**A11.** An embedded controller is integrated into a larger device for a focused task, e.g., a temperature sensor logger. A plausible constraint is energy, timing, memory or physical space. Explain its relationship to the workload.

**A12.** Motherboard is the principal interconnecting board; chipset supplies supporting controller functions; CPU executes general-purpose instructions; SoC integrates multiple processing and support functions into an integrated circuit. Distinguish board from chip and function.

**A13.** No. An SoC integrates functions but system RAM and persistent storage may be external, depending on design. A board can still be required.

**A14.** No. Modern designs often integrate memory control in the processor and permit processor-direct memory connections. Exact topology is platform-dependent.

**A15.** CPU: general computation; GPU: graphics and suitable parallel computation; RAM: active working memory; storage: persistent retention; network adapter: send/receive information. Include all five distinct roles.

**A16.** Some work is not suitable for parallel acceleration; software may not support GPU execution; overhead of moving data may dominate. One correct explanation suffices; avoid claiming GPU always improves performance.

**A17.** A physical core is a hardware execution resource; logical processors are execution contexts visible to the OS, which may share a physical core. Counts alone do not establish speed.

**A18.** No. Free disk capacity refers to persistent storage; installed RAM is a different working-memory resource. Storage-backed memory support does not create physical RAM.

**A19.** A link rate describes a link's reported capability/rate; end-to-end throughput depends on shared paths, protocol overhead, congestion, remote systems and other constraints. A link rate is not a measured internet speed.

**A20.** A physical port is a connection point, a connector is a mating component or physical design, and a protocol defines rules for communication. The same shape need not establish protocol support.

**A21.** No. USB-C identifies a connector type, not guaranteed monitor capability. The host must support an appropriate video path and the cable/adapter and display must be compatible.

**A22.** Three examples with correct role and plausible interface, e.g., keyboard input/USB, display output/HDMI, external drive read/write/USB. Integrated or wireless examples are acceptable if accurate.

**A23.** Any four valid responsibilities: process execution/CPU scheduling, memory management, file/storage access, device access, network facilities, access control. Name four distinct functions rather than four OS products.

**A24.** A running application is an executing program performing a task, possibly with a foreground interface; a service supplies functionality without requiring foreground interaction. Roles can overlap; not all background processes are managed services.

**A25.** Activity may be legitimate work such as indexing or processing requests. A busy metric is a snapshot; context, duration, symptoms and relevant evidence are needed before diagnosis. Do not stop it merely because it is busy.

**A26.** Abstraction exposes a useful view/interface while hiding selected implementation details. A file name and read/write operations let software use stored information without knowing its physical block placement.

**A27.** Draw application → OS/file interface → device-control mechanisms → hardware, with a runtime/library if relevant. Explain the save request, returned status and conceptual nature; firmware need not be a mandatory serial layer.

**A28.** Two plausible layers and differentiating evidence, e.g., application validation (error/format/name) and OS access or storage capacity (access error, read-only status of target volume). Hypotheses are not diagnoses; do not change permissions.

**A29.** Local execution occurs within the stated system boundary; remote execution occurs on another system reached through communication. State the boundary and the computation of interest.

**A30.** Yes. A local client and server can execute on the same physical machine and exchange messages via an appropriate local interface. Their roles differ even if hardware is shared.

**A31.** For a hosted AI API, model inference may run on service-side resources. A client prepares and displays results locally. Exact hardware, physical location, data retention, intermediate processing and implementation cannot be inferred merely from a response.

**A32.** Installed RAM is a physical working-memory capacity; current memory usage is a changing metric with a specific scope; available storage refers to free persistent capacity at the relevant volume. Do not add or interchange them.

**A33.** RAM 8 GiB meets 8 GiB; 12 GB free is below 20 GB. The mandatory storage requirement fails, so overall minimum not met. There is an 8 GB shortfall. The question's 20 GB is mandatory, not the separate lesson 11 recommended target.

**A34.** No. 1 GB = 1,000,000,000 bytes; 1 GiB = 1,073,741,824 bytes. The decimal amount is smaller by 73,741,824 bytes. Compare bytes before claiming compliance.

**A35.** No. If other mandatory rows meet but architecture is unknown, overall compatibility is unknown. Resolve the architecture and software support with appropriate documentation; known mandatory failure would override unknown.

**A36.** A guest may be allocated or presented less RAM than the physical host has. Guest-visible specifications describe the guest environment; do not infer host totals from them.

**A37.** Cancel the elevation request; use an authorized read-only alternative or mark U. Do not enter administrator credentials, bypass restrictions, or assume a missing field justifies elevation. Mandatory safety item.

**A38.** Remove unique identifiers (serial, asset tag, hardware IDs), account/host names, private paths, network identifiers (IP/MAC, Wi-Fi names), credentials/license keys and unrelated/private content. Share selected sanitized fields, not full reports. Mandatory evidence item.

**A39.** A synthetic case is supplied/simulated (S); it demonstrates reasoning over given values, not personally observed machine evidence (O). Mark its provenance and do not claim live inspection. Mandatory evidence item.

**A40.** Next is `02-Number-Systems-and-Digital-Data-Representation/`; detailed GPU architecture belongs to `16-GPU-and-AI-Accelerator-Architecture/` (use exact module naming from the handoff). Module progression requires the final gate, not just the practice score.

## 6. Set B — Answer key and explanatory feedback

Only consult after your independent fresh-set attempt. The scoring standard is the same as Set A.

**B01.** It transforms represented filenames by an explicit first-letter grouping rule; the inputs are filenames and the outputs are groups. This is non-numerical computation, even if the implementation uses numerical encodings.

**B02.** Problem: find the greater value. Algorithm: compare the two inputs and return the greater, with a defined equality case if relevant. Program: executable representation of that procedure. The expected result is 14; the device executes the instructions.

**B03.** Keystrokes are input; editing and system operations are processing; displayed text is output; saving retains the encoded text in a file. Working memory may hold active information. Reopening and checking content tests the saved result, not the exact physical write path.

**B04.** A network adapter receives and sends traffic; a read/write external drive supplies stored information and accepts information to be written. Classify by direction at the specified system boundary, not by product name.

**B05.** Displaying a result is output, not proof of persistence. The result may exist only in transient state; reliable retrieval requires appropriate retention and verification. Do not assume a specific calculator's history behavior.

**B06.** RAM module is hardware, browser is software, controller firmware is specialized software, and the recording is data. The physical memory carrying instructions is hardware, not the instructions themselves.

**B07.** The physical flash chip is hardware; the encoded startup-control instructions are firmware (software). Storage in a chip does not change an instruction into a physical component.

**B08.** During copying it is encoded information (data); by functional purpose it is software containing instructions. Copying is not executing; when launched under suitable conditions it can be used to run a program.

**B09.** Laptop usually suits mobility with integrated display/battery; desktop may offer expansion or serviceability at a fixed location. A laptop is plausible if movement is the priority; desktop plus another portable device may be an alternative. Exact capabilities need verification.

**B10.** Yes, if it runs software providing the service to clients. The role is independent of physical enclosure; whether the desktop meets concurrency or availability requirements needs evidence.

**B11.** An embedded system performs a focused function within a device. Limited energy is a plausible constraint because it is battery-powered; memory or timing may also matter. Do not invent actual power consumption.

**B12.** Motherboard, chipset (support functions in the illustrative design), CPU, SoC, respectively. A CPU can be part of an SoC; the board is not itself the CPU.

**B13.** No. A controller manages access; it does not prove all memory or storage is integrated. Model-specific documentation is required for the actual placement.

**B14.** No. Processor-direct memory connections are plausible when memory-control functions reside in the processor. The companion chipset can provide other connectivity. Actual connections require model evidence.

**B15.** CPU coordinates and executes general work; GPU may accelerate supported image/display operations; RAM holds active information; storage retains saved files; adapter communicates over a network. GPU use is conditional, not established by the task alone.

**B16.** The calculation may have limited parallel work, the software may lack compatible support, or setup/data transfers may outweigh gains. Actual performance needs a controlled workload measurement.

**B17.** Four is the reported physical-core count; eight is the OS-visible logical-processor count. Some execution contexts may share cores; the reported figures do not prove throughput or a particular internal arrangement without more evidence.

**B18.** The capacities describe different resources and use different units. Free disk space does not increase physical RAM. Storage-backed paging can support memory management but is not additional installed RAM.

**B19.** No. The reported link rate applies to a link, not end-to-end transfer. The path, service, congestion and overhead can limit throughput; no actual transfer was measured.

**B20.** The socket is a physical port; the plug is a connector; the communication rules are a protocol. Physical mating does not prove protocol or feature compatibility.

**B21.** No; support is unknown until the exact host video capability, suitable cable/adapter and display input are verified. Connector fit alone does not establish them.

**B22.** Microphone input (USB or compatible audio connection); printer output (USB or network); network adapter bidirectional communication (Ethernet or Wi-Fi). These are possible, not universal interfaces.

**B23.** For example, execution/resource scheduling, memory allocation, file access, device I/O for keyboard/display, or access control. Four distinct responsibilities with correct relevance suffice.

**B24.** The player executes an application task; the service provides print coordination without foreground interaction. Other helpers may run without windows, so actual service role/management requires context.

**B25.** No. It may be useful work. Check the reported process role, timing, symptoms and read-only observations; use documentation if needed. Do not terminate it or infer cause from one snapshot.

**B26.** The application requests file access through an interface by name/path, without needing to know physical storage placement or device-specific operations. The implementation is hidden, not absent.

**B27.** Application → optional runtime/library → OS/file interface → relevant device mechanisms → storage hardware, with status/results returning. Arrows are conceptual requests/results, not literal wiring or a universal execution path.

**B28.** Application validation: inspect exact error and documented filename/format conditions. OS access or storage: read the access error or check free space of the correct target volume. No actual root cause established; no settings changes.

**B29.** The editor change is local relative to the laptop; conversion on the other server is remote. The laptop may still do local input/output and preparation for the remote operation.

**B30.** Browser is the client; local service is the server. Both may execute within the same computing environment; two physical machines are not required.

**B31.** In the stated hosted scenario, inference is expected on service-side compute. Exact accelerator hardware, location, retention or complete processing steps remain unverified; at least two such limitations are needed.

**B32.** 16 GiB is installed RAM, 6 GiB is current reported usage with its tool-specific scope, 40 GB is free persistent storage on that volume. Usage is not installed capacity; free disk is not RAM.

**B33.** RAM meets by 4 GiB; free storage fails by 1 GB. Overall does not meet because at least one mandatory row fails; surplus RAM cannot compensate.

**B34.** 2 GiB = 2,147,483,648 bytes; 2 GB = 2,000,000,000 bytes. The amount is short by 147,483,648 bytes, so this mandatory condition fails. No rounding up to meet it.

**B35.** Unknown, assuming no other mandatory failure. Obtain the relevant environment's architecture and documented workload support; do not assert compatibility merely from capacity.

**B36.** The guest sees allocated or virtualized resources. Its 4 GiB is guest-scope evidence only; the physical host total remains unknown unless separately verified.

**B37.** Cancel or close the request without providing credentials. Use an approved read-only view or mark the field unknown. Do not elevate privileges or bypass policy. Mandatory safety item.

**B38.** Keep relevant nonidentifying CPU model and other necessary sanitized specification fields only. Remove hostname, serial, network names/addresses, username, private path and unrelated title; never share credentials or license keys. Do not distribute a full raw report. Mandatory evidence item.

**B39.** No. The values are S, even if the reasoning is correct. Label the scenario as supplied, keep live inspection pending and record genuine observations only when actually performed. Mandatory evidence item.

**B40.** Module 02, Number Systems and Digital Data Representation; module 16, GPU and AI Accelerator Architecture. Retain the distinction between overview competence now and detailed accelerator architecture later.

## 7. Corrections, fresh variations and remediation

### 7.1 Diagnose the type of error

Use the question map to identify a specific lesson, not merely the total score. For technical remediation, use the corresponding lesson and the module README resource register (R1–R20); lab and project evidence rules are in their respective README files. An incorrect answer might arise from a mistaken definition, an incomplete mechanism, an unjustified inference, an arithmetic or unit mistake, a scope mismatch, or an unsafe action. The correction should explain the mistake and identify what changed in your reasoning. For a guessed correct answer, treat the unsupported reasoning as a gap and solve a fresh variation.

| Error pattern | Return to | Fresh variation technique |
|---|---|---|
| Treat computation as arithmetic only | 01 | Replace a numerical task with sorting or grouping text |
| Treat output as saved state | 02 | Trace a displayed result and a separate save operation |
| Confuse control instructions with physical chip | 03 | Substitute a controller and stored firmware instructions |
| Treat server as a form factor | 04, 10 | Change the enclosure while preserving service role |
| Assume universal board connections | 05 | Replace an integrated memory controller with a documented alternative conceptual topology |
| Add GPU shared memory or free disk to RAM | 06, 11 | Change capacities and explain resource scope rather than adding them |
| Assume connector shape implies features | 07 | Change the unknown capability in a host/cable/device combination |
| Diagnose from a single busy metric | 08 | Introduce a different ordinary workload and identify evidence needed |
| Treat layer diagrams as physical traces | 09 | Change the application task and label conceptual boundaries |
| Assume remote service's hardware or retention | 10 | Change the service scenario and list what is unverified |
| Mix units, thresholds or scopes | 11 | Use different capacities, preserve exact units, add a missing mandatory field |
| Treat guest values as host values | Labs README | Change the guest allocation and leave host value unknown |
| Bypass privilege or disclose personal data | Safety/evidence | Use a fresh simulated prompt or report excerpt; practice canceling/redacting in reasoning only |
| Treat fictional examples as observations | Evidence | Change supplied values and identify S, O, I and U separately |

### 7.2 Worked remediation example (supplied, not a learner result)

Suppose a hypothetical learner answers A33: “It meets the requirements because the RAM is sufficient.” This misses the mandatory storage row. A correction would say that a known mandatory failure controls the overall verdict. The learner would revisit lesson 11, record the mistaken assumption and solve a new case before looking at its solution.

Fresh example (not Set B): a task requires 6 GiB RAM and 9 GB free storage; a supplied machine has 10 GiB RAM and 7 GB free. RAM meets, free storage fails by 2 GB, and the overall minimum does not meet. Both rows must be evaluated; the larger RAM cannot substitute for free storage. This is S evidence and not a claim about a real computer. Change values again if this example has been seen.

For a safety error, remediation is more than memorizing a phrase. Explain the risk, the action to stop or decline the unsafe operation, the authorized alternative, and the appropriate unknown if evidence is unavailable. Do not intentionally reproduce a prohibited action. If a real safety or privacy incident occurs, stop, avoid further sharing or changes and follow applicable authorized reporting/remediation procedures. A written correct retest does not erase an unresolved real violation.

### 7.3 Creating an unseen equivalent retest

If both sets have been exposed, a reviewer or an independently prepared question generator can make a replacement using the item map and marking objectives. The learner should not draft and immediately score their own familiar questions as fresh evidence. Use all 40 mapped objectives, one item per objective, and the same 0/1 scoring. Change examples and numerical values without changing required conceptual depth, the number of requested examples or the mandatory safety/evidence criteria. Keep the key separate from the attempt. Check numerical values and verify that each prompt is answerable from supplied information, or intentionally requires U. Do not add advanced requirements from later modules. A different question wording alone does not prove equivalent assessment difficulty; the reviewer should check the objective and marking conditions.

Record a fresh variation for every missed concept, even when the overall score already reaches the target. If a later attempt misses the same concept again, use a different example and explain the principle without copying the key. The purpose is improved independent reasoning, not repeated memorization.

### 7.4 Two optional integration exercises (unscored)

**Scenario 1 — A hypothetical local image editor and hosted AI service.** Draw the local machine boundary and the remote service boundary. Identify a possible role for CPU, GPU, RAM, storage and network interface. Describe input/output, identify the client and server, and explain two trade-offs of local versus remote inference. Name one piece of information you cannot establish from an API response. Do not use a real AI API or send personal data.

Answer guidance: the local application receives input, may process/display it and may save a file. The remote service receives a request and may perform model computation on its own resources. GPU acceleration is conditional. Network dependency and data handling are meaningful trade-offs; local inference does not guarantee privacy and remote execution does not imply a particular accelerator or retention policy. Exact hardware, location or retention remains unknown without evidence. Label the exercise S.

**Scenario 2 — A supplied system specification and missing device capability.** A hypothetical computer reports 12 GiB installed RAM and 15 GB free storage, a supported OS and compatible architecture. A hypothetical workload requires 8 GiB RAM and 10 GB free storage, recommending 16 GiB and 20 GB. Separately, a required external display path has an unverified USB-C video capability. Evaluate capacity, distinguish minimum and recommended, and state the effect of the missing display capability when it is mandatory for the workflow.

Answer guidance: capacity minimums meet, recommended capacities fall short by 4 GiB and 5 GB respectively. If the display path is a separate mandatory condition and there are no known failures, the combined workflow verdict is unknown until verified. A known incompatibility would change that verdict to does not meet. Passing capacity thresholds does not establish operation or performance. Verify the exact model documentation, compatible cable and display support; no hardware manipulation is required. Label supplied facts S and unverified capability U.

These are optional transfer exercises; they are not extra points or mandatory project deliverables. The later lab and project files contain the actual practical acceptance requirements.

## 8. Record and interpret the results

### 8.1 Attempt worksheet

Use the existing `learning-notes.md` assessment summary and misconception log. This reusable table is a template, not a completed record. Duplicate rows in your own authorized notes as needed; no extra curriculum file is required.

| Set/attempt ID | Question | Original answer / diagram location | Score 0 or 1 | Confidence | Gap / correction | Fresh variation result | Retest date |
|---|---|---|---:|---|---|---|---|
| | | | | | | | |
| | | | | | | | |

Record the date, attempt conditions (closed notes or assisted), set identity, evidence class for any factual observation, and whether the set was previously seen. Preserve previous attempt results. For diagrams, cite the location in your authorized notes, not a private absolute path.

| Attempt summary | Set A | Fresh equivalent Set B or replacement |
|---|---|---|
| Attempt date / set identifier | | |
| Questions attempted (out of 40) | | |
| Correct responses (out of 40) | | |
| Q37 safety correct? | | |
| Q38 privacy/evidence correct? | | |
| Q39 synthetic evidence correct? | | |
| Missed concepts corrected? | | |
| Fresh variations completed for misses? | | |
| Next action / reassessment date | | |

### 8.2 Apply the formative target

The original module requirement is to attempt all 40 questions, check them, record corrections and solve a fresh variation for every missed concept. The target is at least **34/40 on a fresh equivalent set**, with **all safety and evidence questions correct**. For this bank, items 37–39 explicitly test those conditions. Item 36 tests lab scope and item 40 tests handoff; they remain part of the numerical score. Do not treat the 34/40 target as a substitute for the mandatory module exit gate or as permission to leave an unresolved safety violation.

| Illustrative fresh attempt (S) | Safety and evidence items | Interpretation |
|---|---|---|
| 33/40 | All correct | Below formative numerical target; remediate and retest |
| 34/40 | All correct | Numerical and mandatory-item target reached; correct remaining gaps |
| 39/40 | One evidence item incorrect | Mandatory-item target not met; remediate and retest |
| 40/40 | All correct | Formative target reached; still requires independent practical and final gate |
| Not all 40 attempted | Any status | Incomplete attempt; finish before interpreting whole-set score |

These scores are examples, not actual learner performance. If only 30 items were attempted, do not report 30/30 as a full-set pass. The target 34/40 corresponds to 85%; use the integer count and mandatory-item condition. Do not average Set A and Set B or award bonus points to offset an error. If a fresh set fails the target, review the gaps and attempt another fresh equivalent set. The core mastery scale and final gate remain independent of this formative score.

### 8.3 Completion and transition checklist

- [ ] Attempt all 40 original questions, including lab, safety, evidence and handoff items.
- [ ] Check every response against the guide; retain the original scores and reasoning.
- [ ] Record corrections and solve an unseen variation for every missed concept.
- [ ] Independently attempt all 40 items of a fresh equivalent set with the answer key closed.
- [ ] Record whether at least 34/40 and all safety/evidence questions were correct; remediate and retest as appropriate.
- [ ] Update the corresponding lesson records, misconception log and formative assessment summary in `learning-notes.md`.
- [ ] Retain unknowns and distinguish supplied, inferred, documented and observed claims; no fabricated evidence.
- [ ] Understand that formative results do not replace the final knowledge assessment, independent practical gate or project acceptance.

## 9. Next learning action and scope boundary

After practicing the relevant items and reviewing the lab orientation, proceed to [Labs/01-identify-components-and-map-your-computer-guided-lab.md](Labs/01-identify-components-and-map-your-computer-guided-lab.md) in the prescribed study sequence. Use it to gather real, authorized evidence. Follow with independent lab work and the project according to their own entry and acceptance requirements. The module's final knowledge assessment is separate: the original final gate requires at least 10/12 correct with Q5, Q6, Q10, Q11 and Q12 correct, alongside independent practical competency, project acceptance, all 21 files addressed, all core competencies at score 2 and no unresolved safety or integrity violation. Do not use this bank to claim that any of those gates have been passed.

The next curriculum module after a successful module exit is `02-Number-Systems-and-Digital-Data-Representation/`. Detailed digital logic, CPU instruction execution, memory hierarchy, storage internals, buses/boot, OS internals, networking, virtualization and accelerator architecture belong to the designated later modules. The purpose here is to establish foundational conceptual and evidence-based reasoning, not to certify advanced AI engineering or production readiness.
