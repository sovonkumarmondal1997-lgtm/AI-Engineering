# Lab 01 — Identify Components and Map Your Computer (Guided Lab)

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Location:** `Labs/01-identify-components-and-map-your-computer-guided-lab.md`  
**Instructional version:** 1.0 | Beginner | Guided practical investigation | 90–150 minutes

## 1. Objective, prerequisites and learning contract

An engineer cannot reliably explain or select a computing environment from its marketing name alone. The engineer needs to know what resources are present, what the operating system reports, what remains uncertain and how the resources cooperate during a task. This laboratory converts the functional mental models from lessons 01–11 into an evidence-backed investigation of one authorized environment. You will inspect existing resources, not assemble, repair, tune or benchmark a computer.

By the end of this guided lab you should be able, with procedural support, to:

1. Identify the environment being inspected and record its scope accurately.
2. Select a read-only inspection route appropriate for the available operating system.
3. Identify and classify CPU, GPU, RAM, persistent storage and network adapter, recording verified values or justified unknowns.
4. Identify three peripheral/interface roles and distinguish physical resources, software, firmware awareness and data.
5. Save, close and reopen a disposable note, observing ordinary application behavior and distinguishing observed results from conceptual mechanisms.
6. Draw a functional component map with a local/remote boundary, an OS abstraction boundary and qualified board/SoC information.
7. Cross-check at least one stable field, evaluate the hypothetical lesson 11 requirements, and explain what is known and unknown.

### 1.1 Entry readiness

Complete the preceding `00-Stage-0-Overview` readiness gate, [module README](../README.md), [lab orientation](README.md) and lessons 01–11 before executing the lab. Review [practice questions](../practice-questions.md) and correct relevant misconceptions. The formative target remains 34/40 on a fresh set with all safety and evidence questions correct; practice alone does not establish the final mastery gate.

| Prerequisite | What you need to recall |
|---|---|
| Lessons 01–03 | Computation, information flows, hardware/software/firmware/data |
| Lessons 04–05 | System categories, board, chipset, SoC and architecture variation |
| Lessons 06–07 | Five key resources; peripheral roles; interface versus connector |
| Lessons 08–10 | OS/application/process/service, abstraction, local/remote and client/server |
| Lesson 11 | Specifications, capacity and usage, matched units, minimum/recommended requirements |
| Module 00 and Labs README | Authorized workspace, safe tool use, privacy and honest evidence |

Before starting, explain why a saved file is not the same thing as RAM, why a GPU may be absent or unreported, and why a guest OS does not prove the host's physical resources. If any explanation is missing, revisit the corresponding lesson. Do not compensate for a conceptual gap by collecting more system data.

### 1.2 Time allocation and workflow

| Original step | Activity | Suggested minutes |
|---|---|---:|
| 1 | Establish context and safety | 10–15 |
| 2 | Choose and locate inspection tools | 15–25 |
| 3 | Build inventory and classify peripherals | 20–30 |
| 4 | Observe note save/reopen and application | 15–25 |
| 5 | Draw the component map | 15–25 |
| 6 | Cross-check, compare requirements, review | 15–30 |
| Total | Guided investigation | 90–150 |

Time estimates are planning guidance, not acceptance conditions. A missing menu or unresolved discrepancy may require additional time. Stop instead of forcing completion.

```text
Scope and permission -> select one read-only route -> collect evidence
                                                     |
                                                     v
Review and record <- cross-check and compare <- map <- observe safe task
```

Use this file as the procedural guide and record your own results in [learning notes, Section 5.1, 5.3 and 5.4](../learning-notes.md), or in the existing lab entry in your private study copy. You may keep a disposable practice note in the authorized workspace; this is an exercise artifact, not an additional curriculum file. Leave the instructional reference unchanged. The independent lab comes after guided completion; the assessed project comes after both labs. You are not required to perform the independent exercise or project here.

## 2. Environment, safety and evidence contract

### 2.1 Required setup

One authorized Windows, macOS or Linux environment, built-in settings/system information, a file manager, a plain-text editor and an authorized private local practice workspace are sufficient. Use an existing application/resource monitor if visible and available. No paid resource, GPU, second device, new OS, software installation or internet access is necessary. Existing documentation or supplied examples can support offline learning. Use an existing Linux terminal only if already authorized and comfortable with it; graphical tools are sufficient. On a managed device, owner policy takes precedence. Do not investigate customer, school or production machines merely because you can access them.

### 2.2 Safety check before touching the system

- [ ] I have permission to inspect this specific environment and write a disposable practice note in the authorized private workspace.
- [ ] I have identified a non-sensitive, non-shared, non-synchronized local location if available; if I cannot establish that location I will stop the live file exercise rather than upload or expose information.
- [ ] I will view settings only; I will not change settings, install tools or request elevated privileges.
- [ ] I will not open the case, remove components, connect unknown media, probe contacts, enter firmware setup or update BIOS/UEFI, firmware or drivers.
- [ ] I will not end processes, stop services, change startup entries, alter network settings, scan networks, test bandwidth, stress hardware, partition/erase disks or run repair tools.
- [ ] I will copy only selected non-sensitive fields, never full reports, diagnostic dumps or unredacted screenshots.

If a tool requests administrator credentials, elevation, unexpected consent or a configuration change, cancel. If an action is unclear, leave it untouched. Note the minimal sanitized issue, find a permitted read-only alternative, or mark the value U. If you accidentally change something, stop, record what occurred and obtain authorized assistance; do not conceal it or improvise a repair. A safety failure cannot be offset by a good inventory or test score.

### 2.3 Evidence types and privacy

| Class | Meaning | Example of a correctly labeled claim |
|---|---|---|
| O | Directly observed on an authorized system | The selected monitor displayed a named memory metric at the recorded time. |
| D | Documented by official manufacturer/OS source | A manual for the verified model describes a supported interface. |
| I | Inferred from observations | The editor likely used working memory during the task; exact allocations were not measured. |
| S | Supplied/simulated | A fictional device reports 12 GiB RAM in the teaching example. |
| U | Unknown | GPU type is not displayed and no suitable model documentation was available. |

The value displayed by a tool is an observation of that report, not an unconditional guarantee of physical reality. Preserve the label, unit, scope, tool, date/time and limitations. A documented capability is not proof of the installed configuration. Do not report S or I as O. A sentence about a missing field can itself be O (the field was not shown), while the component property remains U. Use separate rows or clearly separate clauses when evidence classes differ.

Before sharing any notes, remove usernames, hostnames, serial numbers, asset tags, hardware identifiers, MAC/IP addresses, Wi-Fi names, private paths, license keys, credentials, unrelated applications and personal files. Also omit account identifiers, notifications and other people's information. Do not export full system reports. Hand transcription of necessary fields is preferable to screenshots. Refer to a device as `Lab-A`, a volume as `Practice-volume`, and the workspace as `[private workspace]`. Record an actual consulted manual by title, exact applicable model/configuration, revision or date and relevant section in your private notebook; do not record unrelated identifiers. Redact any sensitive model designation if owner policy requires it; state the resulting limitation.

### 2.4 If you do not have a live device

Use the supplied fixture in Section 9 to understand the procedure and solve the comparison. Do not claim to have opened tools or saved a file based on a fixture. Record `simulation complete; live inspection pending` when appropriate. This is a learning pathway, not a substitute for the successful live file demonstration or stable-field cross-check needed for guided completion. A real authorized VM is an eligible environment for scoped live practice; simulated data are not equivalent to an actual VM session. Do not claim physical host inspection when only a guest is visible.

## 3. Step 1 — Establish context

### 3.1 What scope means

A specification only has meaning when you know which system it describes. A laptop running a Windows host may also run an existing Linux VM or WSL environment. These environments can present different memory quantities, storage volumes, processor counts and adapters. A guest's reported resource limits may not correspond to the entire host. WSL 2 uses a virtualized environment; WSL 1 uses a different mechanism. In either case, Linux-side information is not a complete Windows-host hardware inventory. Do not attempt to identify the WSL version by changing settings; if unavailable, mark the version unknown.

| Scope | Correct interpretation |
|---|---|
| Physical host | OS-visible resources of the inspected physical machine; even here some resources may be reserved or hidden |
| VM | Guest-visible or allocated resources, virtual devices and any documented exposed hardware |
| WSL | Linux-environment-visible resources; not the complete Windows host |
| Unknown | Record uncertainty about the inspection boundary; avoid physical-capacity claims |

### 3.2 Context procedure

1. Select the authorized environment you will use for every step. Do not switch from host to guest halfway through a comparison without labeling the new scope.
2. Assign `Lab-A` or another neutral label. Record the local date/time and time zone or UTC offset if available. Identify the OS family and environment scope using ordinary knowledge of how the session was opened; verify using authorized information where possible.
3. Open the existing authorized private workspace. Open a new blank note in your editor for the investigation record, without including personal information. Keep this distinct from the disposable task note created in Step 4.
4. Fill in the following record, without inventing results. Use U for an unverified value and record the reason.

| Context item | Learner record | Class / limitation |
|---|---|---|
| Neutral environment label | | |
| Date/time and zone | | |
| Permission confirmed | | |
| System type (desktop, laptop, server, mobile, embedded or uncertain) | | |
| OS family / version if known | | |
| Scope (physical host, VM, WSL, unknown) | | |
| Workspace boundary / target volume label | | |
| Chosen inspection path | | |
| Evidence mode (live or supplied) | | |
| Safety preflight | | |

**Check before proceeding:** Explain why a reported 4 GiB in a guest is not proof that a physical computer contains only 4 GiB. If the workspace is unavailable or unauthorized, stop. Do not inspect someone else's files to find a replacement.

## 4. Step 2 — Choose one read-only platform path

The following original comparison table is a navigation aid. Choose the column for the operating system actually being inspected. Menus vary by version, language, hardware, permissions and desktop environment. Do not assume a missing entry means the hardware does not exist.

| Field | Windows | macOS | Ubuntu desktop (other distributions differ) |
|---|---|---|---|
| OS, processor, architecture | Settings → System → About; optionally open System Information (`msinfo32`) by searching Start | Apple menu → System Settings → General → About; System Report if available | Settings → About (location depends on desktop); official About guide |
| CPU/RAM/GPU | Task Manager → Performance; System Information for selected details | About/System Report; Activity Monitor for live CPU/memory observations | About and System Monitor; hardware details if available |
| Storage capacity/free | Settings → System → Storage or File Explorer's This PC | System Settings → General → Storage or Finder drive info | Files drive properties or Disks information view (no changes) |
| Network adapter/type | Settings → Network & internet; Device Manager adapter list if authorized (view only) | System Report network information, selected non-sensitive fields | Settings → Network or Wi-Fi; inspect type/status only |
| Background/running app | Task Manager, read-only | Activity Monitor, read-only | System Monitor if present, read-only |

### 4.1 Windows route

1. Open Settings through the Start menu and select System, then About. Read the displayed OS edition/version and relevant Device specifications: processor, installed RAM and system type. If the exact architecture is not shown or the label combines OS and processor information, preserve the wording. Ignore device name, product ID and other identifiers. If needed and available, open System Information by searching for `msinfo32` in Start and opening normally; use System Summary for selected fields only. Do not choose Run as administrator, export or remote-computer actions.
2. Open Task Manager from Start or with `Ctrl+Shift+Esc`. Locate Performance. Select CPU for model, core/logical processor counts if displayed; select Memory for total/available or used fields, preserving the labels. A CPU utilization reading changes over time. Select a GPU entry if shown and copy only model and relevant memory labels. Do not assume shared GPU memory is an additional installed RAM resource; do not equate a GPU's memory limit with current usage.
3. In Settings, System, Storage, or File Explorer, This PC, inspect the volume containing your practice workspace. Capture total and free/available space with the displayed labels and units. This PC may show a volume rather than a whole physical disk. A drive letter may be replaced by a neutral volume label in shared notes. Do not select cleanup, format, disk management, or partition operations. Record drive type only if a read-only view or exact documentation supports it.
4. View Settings, Network & internet, and record only the type of relevant interface and displayed connection state. If needed, a permitted normal Device Manager view of Network adapters may help identify a type; do not change, disable, uninstall, update, scan for hardware changes, or copy hardware identifiers. A listed adapter can exist without an active network connection; connectivity is not proof of internet availability.
5. Return to Task Manager, Processes, for Step 4. Identify your own editor if shown, without expanding unrelated applications or ending any process. A grouped application can have several processes. Record one visible metric and its scope, not a guessed sum.

**Possible field mismatch:** About reports installed memory while a monitor reports a usable total or available memory. These are distinct properties. Preserve both labels rather than concluding one tool is defective. A standard user may see fewer details; do not elevate for a more complete report.

### 4.2 macOS route

1. Open Apple menu, System Settings, General, About (or the available About This Mac entry). Record macOS version and the displayed chip or processor and memory fields. Do not copy the serial number or other unique identifiers. Use System Report if available and authorized; inspect only relevant hardware, graphics/display or network categories. Do not save/export a system report.
2. Open Activity Monitor using the existing Applications/Utilities location or application search. Use CPU and Memory views for a time-stamped observation. Preserve the exact labels such as Physical Memory or Memory Used when shown. A memory pressure indicator is not a count of free bytes. CPU percentages and process memory semantics are tool-specific; do not directly compare them with another OS's differently defined metrics.
3. For storage, use System Settings, General, Storage, or an authorized Finder volume information view. Identify the volume that backs the selected practice workspace as far as the tools permit. Report free or available capacity using its original label; shared filesystem space or reclaimable data may affect what a displayed availability number represents. Do not delete or optimize anything. If only an ambiguous aggregate is visible, keep the target volume free-space verdict U.
4. For adapter type/status use relevant System Report fields or Network settings in view-only mode. Copy only the non-sensitive type and status. Do not expose Wi-Fi names, addresses or identifiers, and do not change network configuration.
5. Use Activity Monitor for your editor in Step 4. If it is not separately visible, record the attempted view and the limitation. Do not use Quit, Force Quit, sample or diagnostic export actions.

**Architecture caveat:** A chip name is not necessarily an explicit architecture label. A documented Apple silicon configuration may use shared memory; do not invent separate dedicated GPU memory when the tool does not establish it. Record processor/SoC and architecture separately if the latter is supported by documentation.

### 4.3 Ubuntu desktop route (representative Linux)

1. Open Settings and find About, commonly within System on some versions. Record distribution and version, processor description, memory and OS type if displayed. Use official documentation applicable to your installed desktop if the location differs. Avoid device name and unique IDs. Other Linux distributions and desktops use different layouts.
2. Open the installed System Monitor if available. View Resources for CPU and memory observations and Processes for Step 4. Use the labels actually shown. If there is no GPU model view, mark U or use authorized exact manufacturer documentation; do not install an inspection package. If a guest displays virtual CPU or GPU resources, label that scope.
3. Inspect the relevant workspace volume through Files properties or System Monitor's File Systems tab when available; a Disks information view may also display useful device facts, but only if accessible without changing anything. Record the relevant filesystem/volume scope, total and available/free labels. Avoid format, mount/unmount, erase, partition and repair controls.
4. In Settings, Network or Wi-Fi, view interface type and connection state. Do not disconnect, reconnect, scan, alter settings or record names/addresses. An environment may expose only virtual interfaces; do not infer a physical Ethernet or Wi-Fi card from guest interface naming.
5. In System Monitor, Processes, locate only your editor if it is visible. Record a time-stamped qualitative observation; leave other processes alone. Do not use End, Kill, Stop or priority controls.

### 4.4 Optional already-familiar Linux terminal route

Only use commands when the terminal is already available, authorized and familiar from prior study. These examples are read-only information queries, not mandatory exercises. Consult installed help/manuals before use. Never use `sudo`, redirect output into a full report or run the commands on a remote machine outside scope. Copy only needed fields and omit private paths or identifiers that may appear. If a command is missing or restricted, stop using that route; do not install or elevate.

| Optional command | Intended interpretation | Limitation |
|---|---|---|
| `uname -m` | Running kernel machine architecture | Not proof of all supported application ABIs or physical host architecture |
| `lscpu` | CPU architecture and topology reported in the environment | Virtual hardware can expose different counts/topology from the host |
| `free -h` | Human-readable memory and swap metrics | Total is environment-visible; available is a metric, not installed hardware |
| `lsblk` | Reported block devices and sizes | Device sizes are not free filesystem capacity; output may include private mount paths |

The installed help and displayed unit are authoritative for interpretation. Do not treat `free -h` as proof of physically installed RAM, or `lsblk` as evidence of free storage. Do not use the terminal merely to collect more data than the GUI provided. For this lab, the target free-space metric should come from a suitable authorized filesystem/volume view.

### 4.5 Checkpoint: choose the right evidence

For each field, identify the intended source before reading. Use one consistent environment and at most one appropriate second view for the initial cross-check. You need no screenshots and no complete logs. If two tools show different metrics, preserve each metric's name rather than merging them. The aim is accurate interpretation, not collecting every possible property.

## 5. Step 3 — Build the inventory

### 5.1 Original twelve-row inventory worksheet

Fill all rows with evidence or justified unknowns. Several rows contain multiple properties; separate these in the row or split it into clearly labeled subrecords when they have different evidence sources. The five resource categories must all be considered, even if a particular property is unavailable.

| Field | Recorded value / unit | Evidence class | Tool/source & date | Interpretation / limitation |
|---|---|---|---|---|
| OS and version | | | | |
| Environment scope | | | | |
| CPU model / architecture | | | | |
| Core/logical count if displayed | | | | |
| Installed/usable RAM | | | | |
| Current memory metric if available | | | | |
| Storage total / free / scope | | | | |
| Storage type if evidenced | | | | |
| GPU model/type/memory if evidenced | | | | |
| Network adapter type/status | | | | |
| Motherboard/SoC/chipset if documented | | | | |
| Three peripheral/interface roles | | | | |

### 5.2 How to interpret and record each field

| Inventory field | What to record and why | What not to infer |
|---|---|---|
| OS and version | OS name/edition/version as displayed; needed for software support | OS name alone proves compatibility with a specific workload |
| Environment scope | Host, VM, WSL or unknown; explains which resources are visible | Guest inventory describes whole host |
| CPU model / architecture | Model and separately evidenced architecture label | Clock speed or brand alone determines performance |
| Core/logical count | Preserve physical cores versus logical processors if reported | Every logical processor is a distinct physical core |
| Installed/usable RAM | Record the distinct values with original labels | Free storage or shared GPU memory increases installed RAM |
| Current memory metric | Time-stamped used/available/pressure label, as shown | One snapshot proves peak demand or a fault |
| Storage total/free/scope | Same target volume, exact total/free or available label | Volume equals physical disk; total equals free |
| Storage type | SSD/HDD/virtual/unknown if evidenced | Size or brand proves media type or throughput |
| GPU | Model and supported type/memory label, if evidenced | Absence of a monitor row proves no GPU; all compute is accelerated |
| Network adapter | Wired/wireless/virtual and displayed status | Link rate equals internet speed; connected proves remote reachability |
| Board/SoC/chipset | Selected documented property, or U with reason | Every platform has a separate chipset or uses the same wiring |
| Peripheral/interface roles | Three role/interface observations with unknowns stated | Connector shape guarantees a specific protocol capability |

Capacity, usage and capability are different concepts. Capacity describes a quantity the system has or exposes; usage describes consumption at a particular time; capability describes supported behavior. A capacity number is not a throughput measurement. A process metric is not necessarily a system-wide metric. The current memory metric is useful for reasoning about the session but is not a replacement for installed/allocated RAM in a capacity check. For shared-memory graphics, do not add a GPU-accessible system-memory amount to physical system RAM.

### 5.3 Classify physical and logical components

For each selected item identify whether the claim concerns a physical resource, a software role, firmware control instructions, data, or an environment-visible virtual resource. These are functional categories, not always exclusive labels for stored representations. For example, a GPU driver is software; the GPU device is hardware if physical, or an exposed virtual device if virtual; firmware is specialized software, not the physical chip. A document is represented data. An OS-reported logical processor count is a resource property, not a separate physical CPU count. Keep this vocabulary consistent with lessons 03, 05 and 06.

Observe three peripheral/interface roles using existing visible devices or safe documented examples for your environment. Do not disconnect cables or plug in anything. A built-in display and keyboard count as device roles; a touchscreen may perform both input and output. A network adapter has a bidirectional communication role and may be virtual. If a device is only documented or supplied, say so rather than claiming to have physically inspected it. Do not infer a connector protocol version from its shape. Record three distinct device/interface role explanations; if unavailable locally, document the limitation and identify conceptual roles separately from the observed inventory.

| Peripheral / neutral label | Task role | Interface if verified | Evidence class/source/date | Unknowns or limits |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

### 5.4 Worked interpretation (all S)

Suppose a teaching record displays `Installed RAM: 12 GiB` and another line displays `Usable memory: 11 GiB`. Both belong to the same fictional host. They describe different metrics and need not conflict. The 1 GiB numerical difference does not identify its cause. If that same record shows a GPU shared memory limit of 6 GiB, it does not imply 18 GiB installed RAM. Likewise, a fictional `Total: 100 GB` and `Free: 15 GB` for a practice volume mean the free-space requirement must be compared with 15 GB, not 100 GB. These are supplied examples, not observed system results.

### 5.5 Quality checkpoint

Review the inventory before continuing. Have you preserved exact units? Did you distinguish host from guest? Are unknowns justified by a specific safe attempt or unavailable relevant source? Did you record all five key resources and three roles? If not, review the appropriate step or state the blocker. Do not erase a previous entry merely because another view differs; record the discrepancy and address it in Step 6.

## 6. Step 4 — Observe ordinary application behavior

### 6.1 Predict before acting

The operation is intentionally small: create a new disposable note, type one short non-sensitive line, observe it, save locally, close the document normally, reopen the exact saved file and verify its contents. Expected result: the reopened content matches the line you typed. The application's CPU/memory readings may not change visibly; that is not a failure. No benchmark or crash test is required.

Use your existing plain-text editor, such as Notepad on Windows, TextEdit in plain-text mode on macOS, or the installed text editor on Linux. Do not change global application preferences. If a plain-text mode is not readily available, use an existing suitable editor or the application's ordinary native document format, accurately recording the actual extension. Avoid cloud collaboration, accounts and personal files. Never overwrite an existing note.

### 6.2 Guided actions

1. Confirm your authorized private workspace and choose an unused neutral filename, for example `guided-lab-a.txt`. If it exists, choose another fresh name. Verify the destination is not a remote or synchronized location; if uncertain, do not proceed with an upload or a live save there.
2. Open a blank practice document. Type `Lab-A: input, processing, output, storage.` (or another short non-sensitive line). Observe the displayed text. This line is expected content, not evidence until typed and observed.
3. If a monitor is available, find your own editor while it is open. Record the visible application or process name and one qualitative CPU or memory observation, with tool, timestamp and metric label. For example, record whether the displayed CPU field appears low or whether a memory field is displayed; use your actual observation, not an example number. If only a system-wide view is visible, label it system-wide and do not attribute it to the editor. If no monitor entry is visible, record U and the attempted view. Do not change refresh settings or run extra workloads to create a visible spike.
4. Use the editor's normal Save/Save As operation and choose the authorized workspace and fresh filename. Check the actual file format and extension; if the editor appends an extension, record that exact filename privately. If a prompt asks for elevation, an unexpected location or overwrite, cancel and choose a safe permitted path or stop.
5. Close the document normally, not by terminating the application process. Make sure the file is saved, and reopen that exact file through the authorized file manager or editor's Open action. Do not rely on a restored unsaved tab or a recent-file preview.
6. Compare the reopened text with the expected line. If the complete content matches, record the result as O, with time and scope. If not, record the actual difference and use the safe troubleshooting guidance; do not claim success. Leave the disposable note in the private workspace if needed for evidence.
7. Write one sentence describing input, processing, output and storage, and distinguish which parts you actually observed from the conceptual implementation you inferred. Stop the observation. No repeated stress, shutdown, abrupt interruption or network activity is required.

### 6.3 Observation worksheet

| Task | Expected result | Actual result / class | Tool / time / scope | Limitation |
|---|---|---|---|---|
| Enter practice text | Text appears in editor | | | |
| Identify editor and metric | Relevant view if available | | | |
| Save fresh file | File present in authorized destination | | | |
| Close document | Document closed normally | | | |
| Reopen exact saved file | Saved content is readable | | | |
| Compare full content | Matches original text | | | |

Record the exact metric label if visible, with the value and unit if relevant. Do not collect unrelated application names. If there are multiple processes, the displayed group or process is the observation; you have not measured total application memory by summing them. Shared resources can complicate such accounting.

### 6.4 What actually happened versus what the model explains

```text
Input device -> editor / OS -> displayed text (observed outcome)
                    |
                    v
              save request -> OS file facilities -> target storage
                    ^                                  |
                    +---------- reopen request --------+
```

The save/reopen outcome is observable at the application interface. The underlying use of CPU instructions, working memory, device controllers, file-system mechanisms and caching is a conceptual explanation, not an execution trace. A successful reopen supports ordinary file retention/retrieval during the session, not a guarantee of power-loss durability, a verified physical write sequence or a backup. A small file may produce little visible change because monitoring is sampled or rounded, other tasks run concurrently, file and memory allocations have granularity and caching may occur. No exact physical write count or CPU cost follows.

### 6.5 Safe recovery if the note does not reopen

Check the exact filename, extension and authorized destination. Look only inside the authorized workspace. If the editor restored a tab, use the ordinary Open action to select the saved file. If the selected filename already existed or you cannot verify the saved file, create a new disposable note with a fresh name and repeat the normal steps. If the error persists or permission is denied, stop and document the blocker; no scanning private folders, bypassing permissions or storage repair. Record each attempt honestly; a successful retry does not make an earlier failure disappear.

## 7. Step 5 — Create a component map

### 7.1 Original roadmap example

```text
Example map; substitute only verified facts
User -> keyboard/display -> editor
                              |
                     OS resource management
                              |
             CPU <-> RAM | storage | optional GPU
                              |
                      network interface
```

The above map is conceptual. Its arrows indicate information/control relationships at the functional level, not measured physical wires or the universal path of every transfer. A display is an output device; the shorthand keyboard/display groups interface roles, not a claim that the display sends the editor's user input unless it also has an input function. Draw these roles separately when explaining your own map.

### 7.2 Construct a map from your own record

1. Draw a boundary around the exact environment you inspected. Label the system type and host/guest/WSL/unknown scope.
2. Add the user, editor, OS resource-management facilities, CPU, RAM, persistent storage, GPU (optional or unknown), network interface, and three peripheral roles. Label physical or environment-visible virtual resources accurately. A missing or uncertain component should be labeled U or conceptual rather than silently omitted or asserted as present.
3. Add the board/SoC/chipset fact only if evidenced for your device. If none is confirmed, label the component connectivity as generic; do not infer a chipset or a specific physical topology. Firmware is a conceptual platform/device-control role unless a specific fact is documented. No firmware inspection is required.
4. Draw conceptual links that explain how input reaches the application, how the OS supports execution and file operations, how CPU/RAM/storage cooperate, how output is presented and how a network interface could support communication. Distinguish a conceptual remote capability from a remote service actually used. The local note exercise requires no new remote request.
5. Identify one abstraction boundary between application requests and OS/device facilities, and one local/remote boundary at the edge of the inspected environment. Label the arrows and scope. Use the evidence classes on claims; a generic relationship is a conceptual model (S if supplied), not an O wiring observation.
6. Explain the map aloud or in writing, checking it against the inventory. Your map should explain relationships even if exact component models remain U.

### 7.3 Supplemental drawing scaffold

```text
                 USER
             input | ^ output
                   v |
+-------------------------------------------------+
| Inspected environment: [type and scope]         |
| [Input device] -> [Editor] -> [Display device]  |
|                      |                          |
|       application / OS abstraction boundary     |
|                      v                          |
|                 OS facilities                   |
|            conceptual resource links            |
|       CPU <-> RAM      Storage (read/write)     |
|       GPU [if known / U]    Network adapter     |
|       Board/SoC: [D fact or U; generic links]   |
|       Firmware: [awareness / D fact / U]        |
+-----------------------------------|-------------+
                                    | local/remote boundary
                                    v possible exchange only
                           Other system [conceptual]
```

Add your third peripheral role at the appropriate point, such as an existing pointing device, microphone or documented interface. In a VM, the surrounding host is not part of the guest inventory; you may draw it as a conceptual external boundary without supplying its physical specifications. The diagram is a scaffold, not a proprietary board schematic. Replace placeholders with learner evidence or explicit unknowns. Do not copy this drawing as proof of independent competency in the next lab.

### 7.4 Explain the relationships

| Relationship | Explanation prompt | Evidence / scope limitation |
|---|---|---|
| Input device and editor | How does information enter the task? | |
| Editor and OS | What facility does the application request? | |
| CPU and RAM | How do working instructions/data support computation? | |
| OS and storage | How is saved information retained/retrieved conceptually? | |
| Graphics/display | How is the user-visible result presented? | |
| Network interface | What would enable an exchange with another system? Was it needed here? | |
| Board/SoC and firmware | Which platform-specific facts are documented versus generic? | |

The learner's own explanations must be understandable without access to a screenshot. Avoid claiming that every device follows the same driver arrangement, that every data movement goes through the chipset, or that a network adapter necessarily communicates over the public internet. No measured topology or causal diagnosis has been performed.

## 8. Step 6 — Cross-check and interpret

### 8.1 Select at least one stable field

A cross-check means examining a second view or relevant official documentation for the same property, scope and configuration. Good candidates are CPU model or installed RAM when both sources report that same property. Comparing instantaneous CPU usage at different times is not a stable-field check. Comparing installed RAM with available RAM is also not a direct check of agreement, though it can expose a useful semantic difference.

1. Select one relevant field already in your inventory. Record the first value, label, unit, source and scope.
2. Choose a second permitted source. On Windows, About and System Information may report a processor or installed memory field; on macOS, About and System Report may provide matching hardware facts; on Ubuntu, About and an already-authorized `lscpu` view may provide a processor identity. Availability varies. Manufacturer documentation is useful only for the exact applicable device/configuration and documented property. A family maximum or optional configuration does not verify your installed resource.
3. Record both values independently. Determine whether the property, unit, scope and relevant time/configuration match. If the second view lacks the field, record the attempt and choose another safe stable field if possible. Do not count a missing source as successful verification of agreement. If a completed comparison leaves a genuine discrepancy, preserve the uncertainty and explain it rather than forcing agreement.
4. Normalize units only where their meaning is established. Use exact comparisons before rounding. If labels are ambiguous, preserve them and seek clarification in the approved documentation, or mark the comparison unknown.
5. Classify the result as agreement, explained difference or unresolved discrepancy. Record the reasoning and next safe step. Agreement between two views may reflect the same underlying information source; it is corroboration, not independent physical measurement.

| Cross-check item | First view/source | Second view/source | Comparison / interpretation |
|---|---|---|---|
| Stable field and exact label | | | |
| Reported value and unit | | | |
| Scope and time/configuration | | | |
| Evidence class and limitation | | | |
| Normalized value if justified | | | |
| Result / unresolved issue | | | |
| Next evidence required | | | |

If no second source can be accessed, record the attempt and keep the required cross-check pending. Do not invent a second observation. A genuinely performed comparison can legitimately yield an unresolved result; a nonexistent comparison cannot establish the cross-check requirement.

### 8.2 Worked discrepancy reasoning (S)

A fictional About screen reports installed RAM of 12 GiB; a monitor reports 11 GiB usable. These labels differ, so neither contradicts the other merely because the numbers differ. A further fictional system-information field reports installed RAM of 12 GiB: the two installed-RAM fields agree. Record all three, identify the matching fields and avoid attributing the usable-memory difference to a particular hardware component without evidence. If only the first two fields are available, choose another stable field for the required direct comparison or record that the stable-field check remains pending.

A different supplied example: 16 GB decimal capacity is exactly 16,000,000,000 bytes, approximately 14.901 GiB. A verified 16 GiB is exactly 17,179,869,184 bytes. The numbers `16` match but the quantities do not. A tool displaying `16 GB` with undocumented convention must not be silently interpreted as 16 GiB. For comparison, 8 GiB equals 8,589,934,592 bytes and 10 GB equals 10,000,000,000 bytes. Consult lesson 11 for the full unit reasoning.

### 8.3 Compare with lesson 11's hypothetical workload

This is an invented local exercise contract, not an actual application specification or hardware recommendation. Its requirements are: supported OS, compatible CPU architecture, at least 8 GiB installed RAM (or clearly labeled allocated capacity when assessing a guest), and at least 10 GB free storage on the relevant volume. Recommended capacities are 16 GiB RAM and 20 GB free storage. No GPU is required. For a guest, state explicitly that the comparison concerns its allocated capacity, not the host's installed RAM. A guest's OS-visible memory metric is not automatically its allocation; if that distinction cannot be established, mark the capacity comparison U.

The workload has intentionally unspecified OS support and CPU compatibility predicates. A real OS name or architecture label alone cannot establish these predicates. For your actual environment, use `unknown` when the support criteria are unspecified. If you explicitly use a supplied hypothetical support assumption, label it S and report the conditional outcome separately. Do not pretend you verified an actual software product's requirements.

| Check | Minimum | Recommended | Actual recorded value / class / unit | Minimum status | Recommendation status / limitation |
|---|---|---|---|---|---|
| OS | Supported | — | | | |
| CPU architecture | Compatible | — | | | |
| Installed or allocated RAM (scope stated) | 8 GiB | 16 GiB | | | |
| Target-volume free storage | 10 GB | 20 GB | | | |
| GPU | Not required | — | | Not applicable | Not applicable |

Apply the four statuses `meets`, `does not meet`, `unknown`, `not applicable`. A mandatory known failure makes the overall minimum `does not meet`, even if another mandatory value is unknown or another resource exceeds the requirement. If none fails but any mandatory row is unknown, the overall minimum is `unknown`. Only when all applicable minimum rows meet can you conclude `meets` the listed minimum. Report the two recommended-capacity results separately; no recommendation is specified for OS, CPU architecture or GPU. Do not add a network requirement or treat the GPU as mandatory. Minimum compatibility is not successful installation, a performance guarantee or production readiness.

### 8.4 Write the three-sentence summary

Use actual learner evidence, with the evidence class where appropriate. These are sentence starters, not completed observations:

1. **Known:** In `[scope]` at `[time]`, I recorded `[resource facts, labels and units]`, and my safe file observation showed `[actual result]`.
2. **Unknown:** `[property or ambiguity]` remains unverified because `[reason]`; the cross-check `[actual outcome and limitation]` and the minimum verdict is `[status with reason]`.
3. **Next action:** To resolve `[specific gap]`, I would consult `[permitted source or safe method]`; the current evidence does not establish actual workload performance.

The summary should be concise, reproducible and defensible. If the note did not reopen or the cross-check could not be performed, say so and leave the relevant gate pending. Never replace missing observations with expected outcomes.

## 9. Expected outcomes, troubleshooting and supplied alternative

### 9.1 Expected versus actual

| Output | Expected | Acceptance limitation |
|---|---|---|
| Context | Identified and authorized environment | Scope must remain explicit even when unknown |
| Inventory | Selected fields from one platform | Exact values and availability vary; justified unknowns are valid |
| Note | Saved file reopens with matching content | Actual safe observation required; no durability guarantee |
| Monitor | Relevant app or resource information when visible | Missing entry or unchanged metric does not prove a fault |
| Map | Functional, labeled relationships | Not a physical wiring diagram |
| Cross-check | Two relevant views of a stable field | Agreement or discrepancy documented; no fabricated second reading |
| Requirements | Correct row verdicts and aggregate | Only listed hypothetical conditions; not a product test |

### 9.2 Troubleshooting decision guide

| Symptom | Safe response | Prohibited shortcut |
|---|---|---|
| Menu or tool absent | Try documented equivalent in the same scope or mark U | Install software or change OS |
| Access denied or elevation prompt | Cancel, record minimal symptom, use permitted alternate view | Enter credentials or bypass controls |
| GPU not displayed | Record U and documentation attempt | Conclude no GPU; install driver |
| Virtual adapter visible | Record virtual scope and status | Infer physical NIC or scan network |
| Two memory numbers differ | Check labels, units, scope and time | Average unrelated metrics or invent cause |
| Storage values appear inconsistent | Check target volume and free versus total metric | Format, repartition or delete files |
| Note missing or content mismatch | Check only authorized folder and actual extension; repeat with fresh file if safe | Search unrelated directories or overwrite files |
| Process not visible | Record U; if permitted use another read-only view | Kill/restart processes or install monitor |
| Metric unchanged during typing | Explain sampling, rounding and small workload | Stress CPU/RAM/storage |
| Unknown board/SoC | Record U; draw generic map | Open enclosure or firmware setup |

### 9.3 Supplied alternative fixture (S — not actual learner observations)

If live access is unavailable, use the following entirely fictional environment. It intentionally contains unknowns and distinct metric labels. No named real product is being described.

| Field | Supplied information (S unless explicitly U) |
|---|---|
| OS/version | Fictional supported teaching OS, version 1 |
| Environment | Fictional desktop host Lab-S |
| CPU/architecture | Teaching processor A, compatible architecture (stipulated) |
| Cores/logical processors | 4 physical cores, 8 logical processors |
| Installed/usable RAM | 12 GiB installed; 11 GiB usable |
| Current memory | U; no timed snapshot supplied |
| Storage | Practice-volume: 100 GB total, 15 GB free |
| Storage type | U |
| GPU | U; no confirmed type or memory |
| Adapter | Wired, displayed connected; internet status U |
| Board/SoC/chipset | U |
| Peripherals | Keyboard input, display output, pointing device input; connector details U |

Second supplied view: the same fictional host reports installed RAM 12 GiB and CPU model Teaching processor A. These are supplied values for demonstrating the comparison, not independent live verification. No actual timestamp, process observation or save/reopen result is supplied. Draw a conceptual map using the fixture, compare the first and second supplied installed RAM fields, and state which property remains unknown. Predict the note exercise outcome without claiming it was executed. Label the entire practice session S and individual absent facts U.

After attempting the comparison: the supplied support predicates meet, 12 GiB meets the 8 GiB minimum and falls short of the 16 GiB recommendation; 15 GB meets the 10 GB minimum and falls short of the 20 GB recommendation. GPU is not applicable, so overall listed minimum meets in this fictional case only. Performance is unverified. The supplied stable-field values agree but no live cross-check has occurred. Record `simulation complete; live inspection pending` only after completing the simulation; guided live completion remains pending. Use your actual authorized environment later to perform the file and verification steps.

## 10. Deliverables, guided completion and remediation

### 10.1 Seven required outputs

| Deliverable | What the record must contain | Completed by learner? |
|---|---|---|
| 1. Context record | Permission, neutral label, OS, scope, date/time, safety and workspace | |
| 2. Inventory table | Twelve original rows, all five key resources with evidence or justified unknowns, three peripheral/interface roles | |
| 3. Component map | System type, core resource roles, OS boundary, local/remote boundary, verified board/SoC fact or U, conceptual arrows | |
| 4. Sanitized save/reopen observation | Actual successful safe save, close, reopen and content verification; monitor observation or documented limitation | |
| 5. Cross-check | One performed stable-field comparison with second view or applicable official documentation, interpretation and uncertainty | |
| 6. Requirement matrix | Hypothetical lesson 11 minimum and recommended verdicts, matched units, unknown handling and limits | |
| 7. Three-sentence explanation | Known, unknown, next evidence/action | |

Use the existing lab/learning-notes records; do not introduce new mandatory curriculum files. The worksheets are templates. Blank fields are not evidence. Write explicit U with reasons for unavailable properties and leave unperformed activities pending.

### 10.2 Guided completion checklist

- [ ] All five key resources (CPU, GPU, RAM, storage and network adapter) are covered with appropriate evidence or justified unknowns.
- [ ] Three peripheral/interface roles are correctly explained.
- [ ] A valid conceptual component map includes system type, relevant boundaries and appropriately qualified board/firmware facts.
- [ ] I successfully saved and reopened a fresh disposable note in the authorized workspace, and verified its contents.
- [ ] I performed at least one stable-field cross-check using a second view or applicable official documentation and recorded both values or a genuine documented discrepancy.
- [ ] The context, inventory, map, note observation, cross-check, requirement matrix and three-sentence summary are all recorded.
- [ ] I can explain why a host/guest boundary, original units, evidence classes and unknown handling matter.
- [ ] No safety violation occurred; privacy and evidence integrity are satisfied.

Guided completion is **score 1 (with support)** until independently demonstrated. Use the module's 0/1/2 convention: 0 means missing or incorrect competency, 1 means correct with guidance, 2 means independently demonstrated on a fresh task. This lab does not award score 2 simply because the checklist is complete. Safety and evidence integrity are mandatory; no total score can compensate for a violation. If a live exercise or cross-check remains unperformed, mark guided completion pending even if the simulation was correct. A justified unknown for an optional component property is not by itself a failure. A genuine unresolved discrepancy can be a valid recorded result of a performed comparison; it must not be misrepresented as confirmed agreement.

### 10.3 Review questions — answer after execution

1. What is your exact inspection scope, and what resource claims would be invalid outside it?
2. How does installed RAM differ from available RAM? Which field did you use for the minimum requirement?
3. What is the difference between the network interface's connection state and measured internet throughput?
4. What did saving and reopening establish, and which underlying operations remain conceptual?
5. Why did you choose a stable field for a second view, and what did that comparison establish or leave unresolved?
6. If the storage requirement fails while RAM exceeds its recommendation and architecture is unknown, what is the overall minimum verdict?
7. Name three prohibited actions and explain why one should stop if a tool asks for elevated privileges.
8. What additional work will be required to establish independent competence?

**Answer guidance:** (1) name the real inspected boundary and do not generalize guest-visible metrics to a host; (2) installed is physical capacity in a host, available is a current OS metric; use an appropriate capacity field, or allocated guest capacity with explicit scope; (3) reported connection does not measure end-to-end performance; (4) ordinary file retrieval/content match is observable, physical write sequence/crash durability unverified; (5) a stable same-property comparison reduces time-related variation, but the result depends on labels and source scope; (6) does not meet because a mandatory failure is decisive; (7) examples include elevation, disassembly and terminating processes, with least necessary access and no configuration changes; (8) independently select tools, recreate the inventory and map, explain resource roles, cross-check and solve fresh tasks without copying this procedure. The learner-specific answers must use actual recorded evidence, not merely these model explanations.

### 10.4 Remediation plan

If classification is weak, return to lessons 03, 05–07. If you confused process and application, review lesson 08. If the map lacks boundaries, review lessons 09–10 and redraw it with explicit scope. If units or verdicts are wrong, review lesson 11 and solve a fresh comparison before reassessing. If a practical step is blocked, use only a permitted alternative or record it pending. If safety or evidence integrity failed, stop, address the issue with authorized support and repeat safely before claiming completion. Preserve the original attempt and subsequent correction in the notes.

### 10.5 Learner-owned completion record (leave blank until performed)

| Item | Actual record |
|---|---|
| Date/time, scope and evidence mode | |
| Seven deliverables recorded | |
| Guided status (complete / pending) | |
| Safety and evidence integrity (pass / not passed / pending) | |
| Five resources and three peripheral roles reviewed | |
| Note verification outcome | |
| Stable-field comparison outcome | |
| Minimum verdict / recommendations | |
| Known limitations / pending steps | |
| Score 0 or 1, with reason | |
| Remediation and retest record | |

## 11. Engineering relevance, scope and next action

The investigation mirrors the first step in many engineering workflows: establish the execution boundary, inventory available resources, compare specifications with requirements, and communicate uncertainty. Software engineers use this reasoning to establish reproducible environments; data engineers distinguish working memory from persistent dataset capacity; DevOps/SRE engineers inventory resources and separate observed symptoms from hypotheses; ML engineers distinguish CPU/GPU capability from measured model performance; AI infrastructure and solution architects compare resource and compatibility constraints before designing a workload. This lab establishes the vocabulary and safe evidence discipline, not production competence or performance qualification.

**M (master at this stage):** explain and apply the functional resource model and evidence rules independently by the end of the module; this guided lab prepares that transfer. **A (awareness):** recognize that monitoring, virtualization, caching, controller placement and shared resources can complicate readings. **D (deferred):** hardware disassembly, electrical signaling, advanced OS commands, scheduler internals, firmware configuration, network diagnostics, benchmarking, GPU VRAM sizing and production infrastructure design.

When the guided checklist is satisfied, update `learning-notes.md` with the actual evidence and score 1. Review errors before progressing. Read [the independent lab](02-independent-practice-and-evidence.md) only after guided completion and theory review. The next lab requires a fresh evidence session without copying this inventory; consulting appropriate documentation remains permissible. The future assessed project has a separate acceptance rubric and does not replace the module's final independent practical gate. If the next instructional file has not yet been delivered, leave that work pending. Do not advance automatically.
