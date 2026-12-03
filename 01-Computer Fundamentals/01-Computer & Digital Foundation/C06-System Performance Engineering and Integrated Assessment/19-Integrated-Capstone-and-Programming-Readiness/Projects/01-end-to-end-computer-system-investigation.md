# Project 1 — End-to-End Computer System Investigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**Original path:** `Projects/01-end-to-end-computer-system-investigation.md`

**Project type:** independent integrated foundational investigation.  
**Suggested effort:** 3–5 hours, excluding prerequisite remediation and reviewer availability. This is a planning estimate, not a timed pass criterion.  
**Assessment contract:** [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md).  
**Navigation:** [Projects README](README.md) · [Module README](../README.md).

## 1. Problem context, objective and learning outcomes

An authorized training workstation must run a supplied Python program, read a small local file, verify that the file can be recovered correctly, and serve a synthetic resource to a local client. A reviewer wants to know how these activities depend on the hardware, operating system, runtime and security boundary, what evidence supports the results, and what cannot be concluded from them.

Your role is the investigator, not the administrator of an enterprise system. Build a coherent model of the computer and demonstrate specific behavior without altering existing settings or risking data. Produce a reproducible report that another person can evaluate. You are not asked to improve the workstation's performance, install drivers, train a model, perform a security audit or certify production readiness.

The central question is: **Can the authorized environment execute a bounded workload correctly, and can you explain and verify that outcome across the relevant system layers?** A successful greeting, a matching hash or a local HTTP response answers only a narrower question. Integrate them rather than overstate them.

By the end, you should be able to:

- Define a system boundary, permission basis, workload, expected results and stop conditions.
- Identify CPU architecture and topology, memory, storage, GPU availability and OS/execution scope; reconcile units and explain unknowns.
- Apply binary and hexadecimal conversion, one-bit Boolean addition and a fresh abstract instruction trace.
- Explain how firmware, kernel, process, runtime, memory, storage and network interfaces relate, using two distinct architecture views.
- Verify actual file integrity, a deliberate mismatch in a disposable copy, restoration to a fresh path, and original preservation.
- Observe an owned process during its lifetime and verify its normal shutdown; distinguish HTTP status, native exit status and functional response.
- Interpret CPU, GPU, memory, storage and network metrics, compare plausible limiting resources and propose discriminating observations.
- Verify a trusted interpreter, fresh Python virtual environment, functional controls and independent reconstruction; inspect Git state where available.
- Produce an indexed, redacted evidence portfolio and defend both a supported conclusion and a claim that remains unverified.

Successful completion is foundational engineering capability, not proof of production infrastructure expertise or readiness to skip Stage 1. The next stage is `02-Linux_Fundamentals/`; formal Python programming follows later in the curriculum.

## 2. Prerequisites and independent learning contract

Complete capstone components 01–07 and 09 before independent execution. Use component 10 for the portfolio and review workflow. Component 08 supports diagnostic reporting but the complete incident simulation belongs to Project 2. Components 11–13 govern later stage assessments and handoff, not substitutes for this project's evidence.

| Upstream module | Knowledge to retrieve | Project application |
|---|---|---|
| 00 — Stage-0-Overview | Authorized lab, progression and safe command policy | Admission and charter |
| 01 — Computer-Systems-and-Digital-Literacy | Input/process/output, components, client/server | System boundary and inventory |
| 02 — Number-Systems-and-Digital-Data-Representation | Binary, hex, signed interpretation, bytes and units | Conversion and capacity reconciliation |
| 03 — Digital-Logic-and-Computer-Building-Blocks | XOR, AND, registers | Truth table and addition |
| 04 — CPU-Organization-and-Instruction-Execution | ISA, PC, load/add/store | Architectural state trace |
| 05 — Memory-Architecture-and-Hierarchy | Cache, registers, DRAM, locality | Resource diagram |
| 06 — Storage-Devices-and-Data-Persistence | Capacity, I/O, persistence, backups | Inventory and integrity |
| 07 — Motherboard-Buses-Devices-and-System-Boot | Firmware, bootloader, buses and devices | Architecture and compatibility |
| 08 — Operating-Systems-and-Process-Management | Processes, threads, scheduler, syscalls | Process and privilege evidence |
| 09 — Operating-System-Memory-Management | Virtual addressing, paging and pressure | Memory path and metrics |
| 10 — Filesystems-Files-and-Data-Formats | Paths, file bytes, hashes, restoration | Actual recovery |
| 11 — Terminal-Shell-and-Linux-Fundamentals | Commands, quoting, standard streams, exit codes | All practical tasks |
| 12 — Programs-Languages-and-Runtime-Foundations | Program vs process, interpreter and libraries | File-reading program and workspace |
| 13 — Computer-Networks-and-Internet-Fundamentals | IP, loopback, TCP, ports, DNS, HTTP, TLS | Local request and conceptual secure trace |
| 14 — Computer-Security-Privacy-and-Reliability | Authorization, integrity, least privilege, redaction | Every practical task |
| 15 — Virtualization-Containers-and-Cloud-Compute-Foundations | Host/guest/container, quotas, isolation | Inventory and metric scope |
| 16 — GPU-and-AI-Accelerator-Architecture | GPU, device/shared memory, transfers | Resource interpretation |
| 17 — System-Performance-Measurement-and-Troubleshooting | Rates, latency, hypotheses, baseline | Bottleneck reasoning |
| 18 — Developer-Workstation-and-Programming-Readiness | Interpreter selection, venv, Git, README | Workspace reconstruction |

### 2.1 Focused admission diagnostic (not scored)

Without notes, explain the difference between physical and logical CPUs, installed and available RAM, disk and filesystem space, virtual and physical addresses, a program and a process, a digest and a trusted reference, an HTTP response and a client exit status, and a virtual environment and a security sandbox. Identify an authorized directory, predict how to hash a synthetic file, and explain how you will stop only a process that you started. Explain what an unavailable measurement means.

If you cannot explain a distinction, revisit the corresponding module and complete a fresh small exercise. Do not use trial-and-error on real files, services or settings to compensate for a gap. Record the gap and resolution in the charter.

### 2.2 What independent work means

This brief defines the investigation sequence, supplies fixtures, explains the expected contracts and offers a reference toolbox. It does not provide a completed inventory, instruction-state table, digest list, diagnostic conclusion or report for your attempt. Predict outcomes first, choose the correct platform procedure yourself, execute it safely, then interpret the evidence. Use the previous lessons or local command help for syntax. If you need step-by-step coaching to complete a required task, record that as guided remediation and repeat it on a fresh fixture independently. Never copy an author test or worked example into the learner evidence register.

Use a different authorized machine or execution scope from your guided exercise if safely available. Otherwise use the new supplied profile in Section 5 for the conceptual portion, and collect only necessary live environment observations. Reuse of your existing safe workstation is permitted for actual execution; the inputs and results must be fresh. Do not provision a VM or buy equipment merely to create variety.

## 3. Environment, tools and non-negotiable safety

### 3.1 Resource requirements

| Item | Requirement or alternative |
|---|---|
| Computing environment | Existing authorized Linux, Windows or macOS machine, or approved guest/container with suitable local execution support. Record the boundary. |
| Permissions | Ordinary account with permission to create files in a new private directory and start a local process. No administrator or root privileges. |
| Terminal and editor | Existing shell and text editor; file manager acceptable for copy and navigation. |
| Interpreter | Existing trusted Python 3 with standard library and `venv` support, appropriate to the curriculum. Use its actual version. No third-party dependencies. |
| HTTP client | Existing curl (Windows: `curl.exe`) or an approved client with actual response and native outcome evidence. If unavailable, mark the required execution pending until an approved equivalent is available. |
| Inspection tools | OS built-in inventory/monitoring tools, SHA-256 and byte comparison tools; GPU utility only if already available. |
| Version control | Existing Git if installed. No remote or subscription required. |
| Space and time | A few tiny synthetic files plus two local virtual environments. Check free space before proceeding; the size of a venv depends on platform and installed Python. Do not stress resources. |
| GPU and internet | Neither dedicated GPU nor external network access is required for the core investigation. |

### 3.2 Admission and boundaries

Before execution, confirm permission for the specific environment, create a unique new project directory through the file manager, verify its location and ensure it contains no pre-existing files or symlinks. On a managed machine, obey the actual Stage 0 policy and owner restrictions. If Python, local binding, file creation or a monitoring tool is prohibited, use only the approved alternatives and mark missing critical evidence pending. No activity here grants permission to bypass controls.

- Do not inspect other users' files, processes, sessions or traffic. Avoid full system dumps and broad process/connection lists. Select relevant fields only.
- Do not change firmware, power plans, drivers, OS settings, firewall, routing, antivirus, quotas, global PATH or execution policy. No root, sudo or administrator escalation.
- Never run stress tools, fill disk or memory, clear caches, force paging, benchmark production systems or start GPU training. Only small ordinary activity is allowed.
- Use synthetic files only. Do not capture credentials, tokens, keys, personal logs, serial numbers, MAC addresses, public IPs, hostnames, account names, Wi-Fi identifiers or private absolute paths in shared evidence.
- Never serve the workspace root, a home directory, Git metadata, environments, private notes or symlinks. Serve a dedicated folder containing one harmless file, bind only to `127.0.0.1`, and make only the required requests. No scanning, public binding, firewall changes or TLS bypass.
- Do not overwrite original or backup files, use recursive deletion or stop unrelated processes. Stop your own server normally and confirm cleanup. If cleanup fails, stop further work and seek authorized help.
- Do not download unknown packages or drivers. Do not send logs, code or evidence to an external service. Keep local Git local.

Stop when permission is uncertain, a path resolves unexpectedly, a destination already exists, the port is occupied, a resource warning appears, a command fails unexpectedly or private information may be exposed. Document the actual problem and choose a safe route; never invent a pass.

### 3.3 Suggested private workspace (not a curriculum change)

Use a new folder with a unique name such as `p1-attempt-01` only if it does not already exist. A possible evidence organization is:

```text
p1-attempt-01/                  # learner workspace, not curriculum
  workspace/                    # supplied programs and fresh data
    .venv/                      # created locally
    .venv-check/                # independently created
  serve-only/                   # only one synthetic response file
  recovery/                     # original, backup, changed, restored
  evidence-private/             # restricted local records
  submission/                   # minimized report, diagrams and index
```

Create each needed directory using an approved editor/file manager or familiar safe commands, after checking its destination. Keep the server root separate from the Git repository and evidence. Use fresh names for a retest; do not delete previous evidence to make a new attempt appear clean. No requirement to use this exact evidence directory layout.

## 4. Milestone 1 — Scope charter and investigation design (P1-01)

Start with the question in Section 1, narrow it to the actual environment, and define what counts as success. A scope is the authorized boundary of the investigation, not a guarantee that all physical resources are visible. For instance, a Linux container can report host-level CPU counts while its process receives a smaller scheduled allocation. A guest's OS inventory is not a host inventory.

Complete the following charter before any practical activity. Do not fill it with fictional observations.

| Charter field | Learner entry |
|---|---|
| Attempt ID, time zone, start time | |
| Question and user workload | |
| Asset alias (no identifiable host name) | |
| OS, shell and host/guest/container scope | |
| Permission basis and owner restrictions | |
| Authorized folder, files and own processes | |
| Excluded assets and actions | |
| Expected program behavior, file integrity and loopback responses | |
| Conceptual profile and actual execution routes | |
| Tool availability, resource limits and known gaps | |
| Stop conditions, cleanup and escalation plan | |
| Evidence IDs planned; reviewer or provisional self-review | |

Write acceptance predictions in your own words: valid output and native status for the supplied programs; matching original/backup/restored bytes; a deliberate changed-copy mismatch; existing and absent local resources; server shutdown; two independent Python environments with equivalent behavior. Distinguish the negative controls from the positive functional requirement. If the learner observes something unexpected, the task remains under investigation, not an automatic failure of the whole computer.

**Checkpoint:** permission and boundaries are explicit; expected results can be tested; non-goals and unknowns are recorded. Review this before collecting inventory.

## 5. Milestone 2 — Minimized hardware and OS inventory (P1-02)

### 5.1 What to collect and why

A useful inventory identifies resources relevant to the bounded workload and their reporting scope. The OS learns about hardware from firmware, device interfaces, drivers and virtualization; a tool may report only what the OS can see. A filesystem is a logical allocation of storage, not the entire physical device. GPU shared memory may be drawn from system RAM rather than a separate device pool.

| Field | Interpretation to provide |
|---|---|
| CPU ISA/architecture, model if appropriate | Instruction compatibility; do not assume a model name proves every feature |
| Logical processors and physical cores if reliably reported | Hardware threads/vCPUs versus cores; distinguish visible topology from entitlement |
| Installed/usable RAM, available estimate | Capacity versus OS-estimated memory available now; units and scope |
| Storage type/capacity where available | Physical device vs virtual disk; nominal bytes vs usable capacity |
| Filesystem capacity and available space in the lab | Volume/mount scoped value; not all storage or I/O performance |
| GPU type, device/shared memory and availability | Integrated/discrete/virtual/not reported; no unsupported VRAM assumption |
| OS name/version, execution architecture and environment | Host/guest/container and shell; no private host name |
| Interpreter and relevant tool versions | Verify later in the actual workspace; record missing utilities |

### 5.2 Reference toolbox (select your platform)

These are syntax references, not mandatory scripts. Execute only the appropriate command after reading its local help and selecting relevant fields. An output that includes a private name stays private; redact before sharing. Do not substitute a whole system report for the table above.

| Purpose | Linux | Windows PowerShell | macOS |
|---|---|---|---|
| Current directory | `pwd` | `Get-Location` | `pwd` |
| CPU/OS | `lscpu`, `uname -m`, `cat /etc/os-release` | Settings → System → About; `Get-CimInstance -ClassName Win32_Processor \| Select-Object Name,NumberOfCores,NumberOfLogicalProcessors` | About This Mac, System Information (selected fields), `uname -m` |
| Memory | `free -h` | Task Manager → Performance → Memory | Activity Monitor → Memory; System Information |
| Lab filesystem | `df -h .` | Settings Storage or selected drive properties | `df -h .` |
| GPU | Existing vendor read-only utility if supported | Task Manager GPU or existing vendor tool | System Information, Activity Monitor if supported |
| Own process (replace PID) | `ps -p PID -o pid,comm` | `Get-Process -Id PID` | `ps -p PID -o pid,comm` |

`df -h` uses human-readable units on these Unix-like platforms; verify the local tool's definitions before interpreting them. On Linux, optional `df -B1 .` provides byte-scaled filesystem quantities; do not assume GNU options exist on macOS. For NVIDIA only, `nvidia-smi` may report supported devices and memory; if unavailable or unsupported, record not observed. No driver installation is required. In a guest/container, report guest-visible data and known limits separately. Do not infer the host OS solely from the guest kernel.

### 5.3 Fresh supplied profile S-P1 (conceptual alternate)

If a different authorized system is unavailable, use this **SUP** synthetic profile for the independent interpretation and diagrams. It is a teaching input, not a manufacturer product or an observation of your computer. Actual execution still takes place in the authorized live workspace; record at minimum its OS/shell, execution scope, interpreter and tool access. Never label this profile OBS.

| Field | Supplied value |
|---|---|
| CPU | x86-64 guest; 6 visible logical processors; physical host core count not supplied |
| RAM | 12 GiB usable in guest; 3.5 GiB available at snapshot |
| Virtual disk nominal capacity | 384 GB (decimal) |
| Filesystem capacity | 330 GiB |
| Filesystem available space | 125 GiB |
| GPU | No dedicated GPU exposed to guest; host GPU unknown |
| OS | Synthetic Linux guest; release unspecified |
| CPU entitlement | Not supplied |

Use the formulas `GiB = bytes / 2^30` and `GB = bytes / 10^9`. For a separate illustration, 128 GB is 128,000,000,000 bytes, which is approximately 119.21 GiB. This is a unit conversion, not a prediction of partition size. For S-P1 or your actual profile, calculate the nominal capacity in GiB, then compare with filesystem capacity and free space. Explain at least two reconciliations (e.g. device versus filesystem, installed versus usable/available, or visible CPU versus physical core count). Show formula, inputs, units, result and limitations. Do not claim a specific partition or reservation accounts for a difference unless evidenced.

### 5.4 Deliverable: inventory table

| Field | Value and unit | Scope | Source/tool and time | Type (OBS/SUP/REF/CALC) | Interpretation / limitation |
|---|---|---|---|---|---|
| CPU | | | | | |
| RAM | | | | | |
| Storage device | | | | | |
| Filesystem | | | | | |
| GPU | | | | | |
| OS and environment | | | | | |
| Tools | | | | | |

Document unknowns and two reconciliations. A missing GPU is not a failure. Missing actual execution capability for required later tasks is different. Inventory is not a benchmark, and a large memory capacity does not prove low latency.

## 6. Milestone 3 — Digital representation and instruction state (P1-03, P1-04)

These are paper/calculator tasks; no assembly execution, debugger or memory modification is required. Use a fresh variant of the guided lesson, selected by you or your reviewer. The following project packet is ready to attempt; if you already solved it, ask for new values before independent review.

### 6.1 Representation and Boolean reasoning

Convert decimal **109** to eight-bit unsigned binary and hexadecimal. Show place-value decomposition, verify by converting back, and explain why the same bits need a specified interpretation. Separately interpret hexadecimal `0xF2` as unsigned and signed eight-bit two's complement. State the valid signed range. The signed example is a reinforcement item within technical reasoning, not a new point-bearing criterion.

Construct the truth table for XOR and AND for inputs 00, 01, 10 and 11. Explain why XOR gives the sum bit and AND gives the carry bit for one-bit addition without carry-in. Do not confuse a half-adder with a full adder. Use this blank table:

| A | B | XOR (sum) | AND (carry) | Reason |
|---:|---:|---:|---:|---|
| 0 | 0 | | | |
| 0 | 1 | | | |
| 1 | 0 | | | |
| 1 | 1 | | | |

### 6.2 Fresh RV32I abstract trace

Assume the base RV32I instruction set, four-byte instructions, no compressed instructions, no exceptions and valid aligned addresses. `PC=32`, `x10=200`, `x5=x6=x7=0`. Abstract memory word at byte address 200 contains 13; word at 204 contains 6; word at 208 initially contains 0. All values are small enough that overflow is not an issue. The word-level model does not specify byte order and is not a real physical memory map. Do not execute assembly.

```asm
lw x5, 0(x10)
lw x6, 4(x10)
add x7, x5, x6
sw x7, 8(x10)
```

For each instruction, identify the source/destination register, effective address where applicable, PC before and after, register state before and after, and memory state before and after. `lw` reads a 32-bit word into its destination, `add` computes a register sum, `sw` writes the source word to the effective address. The PC advances by four in this straight-line example. Memory reads do not themselves change the word contents. Include unchanged state, not just the final sum.

| Step/instruction | PC before → after | x5 before → after | x6 before → after | x7 before → after | Effective address (if any) | word[200], word[204], word[208] before → after |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

Explain the difference between this ISA-level state and actual microarchitecture: fetch/decode/execute is a conceptual organization, while real processors may pipeline instructions or use different cache and execution mechanisms. Explain that a process generally uses virtual addresses translated and protected by the OS/hardware; these abstract addresses do not demonstrate physical locations. The supplied Python program below does not compile to exactly these four instructions.

**Deliverables:** conversion work, truth table, complete state table, assumptions and mechanism explanation. Label arithmetic CALC and the abstract trace SIM or CALC with rationale, not RUN. A correct final sum alone is insufficient.

## 7. Milestone 4 — Two architecture views and integrated data path (P1-05)

Draw two different diagrams based on your inventory or S-P1, not a copied diagram from a guided lesson. Each should have a title, scope, legend, arrow meaning and unknowns. Use paper or an existing editor; the drawings need no paid tool.

### 7.1 View A: boot, runtime and software privilege

Include firmware and boot chain (initialization before OS startup), OS kernel, process/user address space, runtime/libraries, supplied program, system-call boundary, filesystem and device drivers, memory management and scheduler, local client and server. Explain the role of the kernel in mediating file and network access. Firmware is not a step executed for every file read. A virtual guest may have virtual firmware/devices; do not invent exact platform boot details.

A conceptual relationship reference, **not the finished diagram**:

```text
Boot context: firmware -> loader (platform-dependent) -> kernel startup
Execution:    user program -> Python runtime / libraries
                              | system calls when needed
              OS kernel -> filesystem, memory, scheduler, sockets, drivers
```

Add your own labels, process boundaries and how the authorized local workload fits. Show where privilege checks occur; do not claim every Python function is a syscall.

### 7.2 View B: physical/logical resources and memory hierarchy

Include CPU registers/ALU, cache hierarchy, system DRAM, memory controller/interconnect as appropriate, storage device and I/O interface, NIC and optional GPU/device memory. Distinguish process virtual addresses and page-table/MMU translation from actual physical data paths. Note that cache sharing, device attachment and memory controllers are platform-specific. An integrated GPU may share system memory; a discrete GPU may have dedicated device memory and a host/device interconnect. A guest's virtual device need not match a host physical device.

Use distinct arrow types (e.g. solid for conceptual data movement, dashed for translation or dependency). Do not draw a direct electrical link from CPU cache to disk merely because file bytes move through both. Distinguish CPU caches from OS page cache in RAM. Do not represent the OS as physical wiring.

### 7.3 Trace the supplied workload

Annotate at least five relationships across the two diagrams. Your explanation must cover:

1. How the shell/editor selects a trusted Python interpreter and starts a process with runtime libraries.
2. How a file open/read can be mediated by the kernel and filesystem, and how the page cache may satisfy a read or storage I/O may be needed. Do not claim you observed a cache hit without appropriate evidence.
3. How virtual addresses and access permissions relate to CPU memory access. A page fault may be resolved without disk I/O.
4. How bytes can reach registers/caches for computation and how program output is returned to a stream.
5. How an owned local server handles a request through the loopback network stack and reads its synthetic resource; explain why this need not use an external NIC or DNS.
6. Where an optional GPU data path would differ. The fixture uses no GPU computation; do not claim one occurred.

At least one annotation should identify a platform-specific or unobserved detail. A diagram is a model (SIM or conceptual), not OBS of electrical connections. Link each factual device label to the inventory source and any assumptions to the legend. A reviewer should be able to follow a read from a filename to program output without guessing what an arrow means.

## 8. Milestone 5 — Actual file integrity, process and network investigation (P1-06–P1-08)

This milestone contains mandatory execution checks. A conceptual diagram or an expected output copied into a report does not satisfy it. Complete it only in the approved workspace. Keep the three investigations distinguishable in your evidence even if you reuse the server as the own-process lifecycle example.

### 8.1 Fresh recovery task (P1-06)

Use the `recovery/` directory. Create `p1-original.txt` containing only the following synthetic text (one line; record whether the editor appends a newline and whether the encoding includes a byte-order mark):

```text
record=17
```

The baseline is the actual bytes of your newly created file. Predict how the digest should behave when the bytes are unchanged and after a deliberate edit. Do not use the earlier `abc` exercise's digest. You must calculate the digest yourself.

1. Record the original filename, byte size, encoding/newline convention if known, and SHA-256 digest. If your editor adds a newline, record the actual baseline rather than forcing the file to match a presumed hash.
2. Verify that `p1-backup.txt`, `p1-work.txt` and `p1-restored.txt` do not exist. Create separate backup and working copies of the original. Check each copy against the baseline using actual digests and byte comparisons. Keep the original and backup untouched thereafter.
3. Edit only `p1-work.txt` so its visible text is `record=71`. Measure its actual size and digest, and demonstrate that it differs from the original. Explain why equal size would not prove equal bytes.
4. Restore the known-good backup to the **new** path `p1-restored.txt`. Compare its actual digest and bytes against the original and backup; verify expected content separately. Preserve the modified working copy as evidence of the mismatch.
5. Recheck the original and backup after the restoration. If any comparison fails, stop and investigate source/destination, encoding, newline, algorithm and tool errors. Never repair a mismatch by overwriting the only known-good file.

The local copy is a recovery teaching fixture, not an independent off-device backup. It cannot prove resilience to drive loss or power failure. A matching SHA-256 digest is strong evidence of byte identity relative to the reference; it does not establish authenticity or authorization without trusted provenance. A direct byte comparison additionally checks the actual bytes.

Reference commands (use your actual verified paths, one command at a time; ensure fresh destinations before copying):

| Purpose | Linux | Windows PowerShell | macOS |
|---|---|---|---|
| SHA-256 | `sha256sum p1-original.txt` | `Get-FileHash -Algorithm SHA256 -LiteralPath ./p1-original.txt` | `shasum -a 256 p1-original.txt` |
| Copy | `cp p1-original.txt p1-backup.txt` | `Copy-Item -LiteralPath ./p1-original.txt -Destination ./p1-backup.txt` | `cp p1-original.txt p1-backup.txt` |
| Byte comparison | `cmp p1-original.txt p1-restored.txt` | `fc.exe /b p1-original.txt p1-restored.txt` | `cmp p1-original.txt p1-restored.txt` |
| Native status immediately after comparison | `echo $?` | `$LASTEXITCODE` | `echo $?` |

Use PowerShell's `fc.exe`, not the `fc` alias; if the executable is not available, use an approved byte comparator. For `cmp`, status 0 means equal, 1 means different and greater than 1 indicates trouble; for Windows `fc.exe` status 0 means identical, 1 means different and 2 means comparison error. Do not interpret a tool failure as a detected content difference. For a PowerShell cmdlet such as `Get-FileHash`, inspect the result and error behavior rather than treating `$LASTEXITCODE` as its status (that variable tracks native program exits). Record algorithm and digest consistently; hexadecimal letter case is not a byte difference.

The table is a toolbox, not a script: select commands for all four files and both comparisons, predict the result and record the status. If using a file manager to copy, verify afterward using the hash and comparison tools. If the learner cannot inspect a file safely, stop and mark the corresponding live check pending.

| Artifact | Actual byte size | Actual SHA-256 | Compare against original (result/status) | Evidence ID |
|---|---:|---|---|---|
| Original before change | | | Baseline | |
| Backup before change | | | | |
| Working copy before change | | | | |
| Working copy after change | | | | |
| Restored copy | | | | |
| Original after restoration | | | | |
| Backup after restoration | | | | |

**Checkpoint:** actual RUN evidence for baseline, both unchanged copies, changed mismatch, fresh-path restore, byte comparison, original/backup preservation. A filled table without observed tool outputs is insufficient.

### 8.2 Own process and loopback investigation (P1-07, P1-08)

Use `serve-only/` containing exactly `p1-response.txt` with one synthetic line `capstone-local-response-17`. Record the bytes and expected response body. Do not serve the original recovery fixture, evidence, repository or Python environment. No symlinks, private files or unknown executable content. The server is a small demonstration, not production software or a security control.

Select port 8765 if authorized and available; if it is occupied, choose a different permitted unused port and document it. Do not stop existing services. A port availability check is not a reservation: startup can still fail. Start your own server only in the verified serving directory. The same local execution scope must be used for the client and server, since loopback inside a VM/container is not necessarily the host's loopback. Use the trusted interpreter verified during admission; if uncertain, complete interpreter selection in Section 10 first, then return here.

Reference syntax for terminal A (replace `python3` with your verified executable):

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

On PowerShell, use the verified `python` executable or the appropriate explicitly selected path. Record the server startup output; confirm it reports the intended loopback binding and port. Do not send a request until startup is confirmed. If binding differs, stop your own process immediately and investigate. If startup fails, do not assume a subsequent HTTP response came from your server.

Obtain own-process evidence while it is running. One option is to use the OS monitor to identify the process you just started and record a minimized PID, executable name and start time where available; only inspect the owned process. Use the PID-specific commands in Section 5.2, with the actual PID, not the placeholder. PID alone is not enduring identity; PIDs can be reused. In a managed system where process identity cannot be verified, mark the process check pending rather than examining unrelated processes. The same server can satisfy the process lifecycle objective when its identity and lifecycle are established.

In terminal B, predict results for the existing resource and a path `p1-absent.txt` that you have verified does not exist. Use the following syntax patterns, adapting the port if necessary:

```sh
curl --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/p1-response.txt
echo $?
```

PowerShell equivalent:

```powershell
curl.exe --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/p1-response.txt
$LASTEXITCODE
```

`--noproxy '*'` prevents proxy routing for this local request, not a bypass of administrative security policy; use it only where authorized for the local fixture. The bounded timeout avoids indefinite waiting. Use the existing-resource pattern to form your missing-resource request. Record HTTP response headers/status, body for the expected positive case, native client status immediately after each request and corresponding own-server log entries. Use a clean shell command invocation; if client configuration changes behavior (for example, a fail-on-HTTP-error setting), document it and consult the previous lesson. Do not weaken verification or security settings to force the expected result.

Expected contract: existing file returns HTTP 200 with the actual expected bytes; missing file returns HTTP 404, which means an application response arrived. In ordinary curl without `--fail`, both may yield exit status 0. HTTP status is not native status. You may optionally test `--fail` on the missing resource to observe exit code 22 if the previous expected case has been verified. It is not a new required weighted criterion.

Stop the server using Ctrl+C in terminal A, where you started it. Verify it has terminated and record the terminal outcome, not a presumed numeric interrupt status (shell/platform behavior varies). Recheck its identity/lifecycle with the same owned PID or relevant monitor, accounting for PID reuse. Then attempt the original request once with the bounded timeout. Under controlled conditions an ordinary connection refusal commonly produces curl status 7 and no HTTP response; a timeout is not equivalent to refusal. If any HTTP response arrives, do not declare cleanup success; stop further requests and investigate whether your process is still running or a different service owns the port. Do not terminate another service. Check original serving-file bytes after the test if you want to establish preservation.

| Case | Prediction | Actual HTTP status or no response | Actual native status | Body/other evidence | Own-server log / lifecycle evidence ID |
|---|---|---|---|---|---|
| Startup and own process | | Not a request | | | |
| Existing path | | | | | |
| Missing path | | | | | |
| Normal stop | | Not a request | | | |
| Post-stop request | | | | | |

**Conceptual secure request trace:** draw a separate ordinary HTTPS-over-TCP path from hostname through DNS (or cache), IP route, TCP connection, TLS verification, HTTP request and response. Include trust and permission boundaries; TLS protects transit but does not by itself authorize access. HTTP/3 uses QUIC over UDP, so the TCP path is one common case, not universal. Explain why the actual numeric loopback request uses neither external DNS nor TLS, and why a local HTTP success cannot prove remote HTTPS or firewall effectiveness. No public endpoint access is required.

A 404 is not a transport refusal. A 403 is an HTTP-level refusal, not proof of failed TCP. A certificate-verification error is a secure-transport issue; never disable verification to investigate. If an approved client is unavailable or local binding is blocked, the conceptual trace still demonstrates understanding; actual P1-07/P1-08 capability remains pending. Do not manufacture response records.

## 9. Milestone 6 — Five-resource interpretation and bottleneck reasoning (P1-09)

The workload is small; this is an observation and reasoning exercise, not a benchmark. A resource bottleneck is a limiting resource or constraint for a specified workload and objective. High busy time can indicate healthy work rather than a bottleneck; low average utilization can hide a saturated core or restricted quota. A capacity number does not measure achieved rate. Queuing, waiting, workload differences and measurement scope matter.

### 9.1 Select the resource evidence route

**Route A (authorized observation):** record a brief idle or ordinary-workload snapshot using tools already available. Record the time window, workload, OS/guest scope, metric definition and units. If supported, use two comparable brief snapshots without deliberately increasing load; a static inventory alone is not a performance time series. Do not time a tiny greeting and generalize to AI performance. If a metric is unavailable, label it `not observed` and use designated supplied data for the interpretation objective. Do not inspect unrelated workloads or change quotas, caches or hardware settings.

**Route B (supplied evidence):** interpret original profile S1 and Project 2's synthetic resource packet below. These are provided for reasoning; do not attribute them to the actual environment or combine them with S-P1 as if the same machine. Use this route if actual monitoring is unavailable or incomplete. It satisfies the interpretation objective but not actual GPU measurement, profiling or incident recovery. Project 2 will require a separate deeper investigation later.

S1 (SUP): 8 logical CPUs; 16 GiB usable RAM; nominal SSD 512 GB; volume capacity 450 GiB and available space 180 GiB; integrated GPU with no separately reported VRAM. Physical core count, OS, and metric time window are not supplied. Distinguish capacity from performance. This profile is separate from the following incident packet; the GPU types differ.

Original Project 2 resource packet (SUP, synthetic; identical 60-second windows and offered workload; separate training case):

| Metric (same 60 s window) | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Offered operations/s | 100 | 100 | 100 |
| Successful operations/s | 99 | 64 | 98 |
| Failed operations/s | 1 | 36 | 2 |
| p95 completed-operation latency (ms; same definition) | 95 | 420 | 110 |
| Host CPU busy (%) | 38 | 46 | 39 |
| Available RAM (GiB, OS estimate) | 6.0 | 0.5 | 5.8 |
| Swap-in rate (MiB/s) | 0 | 32 | 0 |
| Disk mean I/O latency (ms) | 3 | 48 | 4 |
| Disk throughput (MiB/s) | 40 | 90 | 42 |
| Network RTT (ms) | 18 | 19 | 18 |
| Network payload throughput (Mbit/s) | 12 | 11 | 12 |
| GPU memory (GiB used / 8 GiB total; synthetic discrete GPU) | 1/8 | 1/8 | 1/8 |
| GPU busy (%) | 4 | 4 | 4 |

Treat baseline/incident/recovery as observed *within a supplied educational case*, not live measurements. The resource table alone cannot prove a particular root cause, confirm recovery sustained beyond the given windows, or establish that the actual workstation has any of these performance characteristics. Do not copy the diagnosis from component 07 or 08. Apply the metrics to your own reasoning and defend a competing explanation.

### 9.2 Metric dictionary and calculations

| Resource | Capacity example | Performance/pressure examples | Important limitations |
|---|---|---|---|
| CPU | Cores, logical CPUs, quota | Busy time over a sampling interval; runnable work or throttling where known | Aggregate percent hides per-core effects; reported vCPUs do not guarantee allocation |
| GPU | Dedicated device memory or shared memory | GPU active time, memory occupancy, transfer rate when documented | Memory occupancy is not compute utilization; sampling and device support differ |
| Memory | Usable and available system RAM | Pressure/stalls, swap-in rate, page faults | Available is an estimate; not all page faults cause storage I/O |
| Storage | Nominal device bytes and filesystem free space | I/O latency, throughput, operations/s | Space is not speed; throughput may rise while waiting worsens |
| Network | Nominal link rate, known quota | Achieved payload throughput and RTT | RTT does not isolate server processing; link speed is not application throughput |

Use these formulas with explicit units, assumptions and source times. For example, an unrelated synthetic task completes 240 operations in 12 seconds: throughput is 240/12 = 20 operations/s. At 24 MB of payload in 4 seconds, achieved throughput is 6 MB/s or 48 Mbit/s (decimal units). These are not workstation measurements. A 2 GiB occupancy in an 8 GiB device is 25% memory occupancy, not 25% GPU active time.

| Quantity | Formula | Meaning and caveat |
|---|---|---|
| Throughput | completed count / elapsed seconds | Use successful count when measuring successful throughput; compare matched workload |
| Relative reduction (%) | (baseline - incident) / baseline × 100 | Requires nonzero baseline; not percentage-point change |
| Latency ratio | incident latency / baseline latency | Use the same definition (e.g. p95 of completed operations) and nonzero baseline |
| Error rate (%) | failed / (successful + failed) × 100 | Valid for a window where the denominator represents all relevant completed attempts |
| GPU memory occupancy (%) | used / total × 100 | Both use the same unit, device and scope; not GPU compute utilization |
| Decimal network conversion | MB/s × 8 = Mbit/s | 1 byte = 8 bits; MiB/s differs from MB/s |

For the supplied packet, calculate successful and failed counts per window, error rate, relative change in successful throughput, latency ratio, VRAM occupancy, and at least one storage or memory comparison. If using actual snapshots, calculate only quantities supported by matched evidence; use the packet for missing calculation objectives. Record arithmetic work and interpretation. For rates averaged over the supplied 60-second windows, multiplying by the window duration gives the corresponding implied totals. Do not invent a percentage change when baseline is zero (e.g. swap-in in the supplied case); report an absolute change instead.

### 9.3 Safe observation references

Use `free -h`, `df -h .`, an already available ordinary monitor or `vmstat 1 3` on Linux if appropriate; the first vmstat report may describe averages since boot, while later reports use sampling intervals, so do not combine them uncritically. `df` is a space observation, not an I/O latency test. Windows Task Manager and macOS Activity Monitor provide platform-specific views. Existing NVIDIA monitoring tools are optional where supported. No new packages, stress tests, forced cache changes or active network throughput tests. A missing tool or device is not evidence of zero usage. Where available, use a tool's help and known field definitions to interpret the result.

### 9.4 Five-resource analysis worksheet

| Resource/metric | Evidence type and scope | Definition/unit/window | Baseline or first observation | Comparison or incident | Recovery if available | Change and interpretation | Missing evidence |
|---|---|---|---|---|---|---|---|
| CPU | | | | | | | |
| GPU | | | | | | | |
| Memory | | | | | | | |
| Storage | | | | | | | |
| Network | | | | | | | |

Add rows if more metrics are needed. If one route mixes live observations and supplied data, label each separately and do not calculate changes between different machines or scopes. Record one evidence ID per source and link derived calculations to the source IDs.

### 9.5 Competing bottleneck hypotheses

Form at least two plausible candidate explanations for the same performance symptom. For each, state a mechanism, supporting and contradictory evidence, confidence (qualitative), a safe discriminating observation, and what result would weaken it. A hypothesis is not a confirmed cause. Consider CPU per-thread scheduling/quotas, memory pressure and paging, independent storage delay, external dependency timing, or a host pipeline starving a GPU, only when relevant to the evidence.

| Candidate | Mechanism | Supporting evidence IDs | Contradicting evidence or gap | Safe next observation | What would weaken it? | Confidence |
|---|---|---|---|---|---|---|
| H1 | | | | | | |
| H2 | | | | | | |

Do not force a resource bottleneck conclusion if the ordinary snapshots show no performance issue. In that case, explain why they are insufficient for attribution and use the supplied packet for candidate evaluation. More RAM may help pressure-limited work but not a purely CPU-limited task. A faster GPU may not improve an input pipeline that cannot supply data. High disk throughput alone does not prove healthy latency. State what you can conclude about the bounded teaching workload and what would require a separate controlled, authorized study.

## 10. Milestone 7 — Reproducible Python workspace (P1-10)

The workstation must actually run a supplied program in a clean, reconstructible environment. This is not independent application development. Use the instructions from component 09 to select the base interpreter and create environments. The supplied code is trusted only for this authorized exercise after you read its short behavior; never run unknown scripts. No external dependency downloads or global package changes.

### 10.1 Fresh fixture packet

In the new `workspace/` directory (not the served directory), create `workload.txt` containing exactly the ASCII text `capstone-input-17` with no newline or one trailing LF or CRLF. The positive program below accepts those three byte variants only. Record the actual bytes and newline choice, and do not edit the file after the baseline. If your editor introduces a byte-order mark or other bytes, record the mismatch and use a new approved text fixture with the stated contract; do not silently change the reference.

Create the following supplied programs with their exact contents. You are expected to understand and execute them, not develop your own application. Preserve the supplied source files and their input throughout the two required environment runs; compare their digests before and after.

`read-fixture.py`

```python
from pathlib import Path

try:
    data = Path(__file__).with_name("workload.txt").read_bytes()
except OSError:
    print("Fixture read failed")
    raise SystemExit(3)

expected = b"capstone-input-17"
if data not in (expected, expected + b"\n", expected + b"\r\n"):
    print("Fixture content mismatch")
    raise SystemExit(4)

print("Project 1 fixture OK")
```

`wrong.py`

```python
print("Unexpected project output")
```

`failure.py`

```python
import sys

print("Synthetic project failure", file=sys.stderr)
sys.exit(3)
```

The first script uses a path next to the program, reads raw bytes, checks a small approved set of exact byte sequences, and prints a success message only on the matching input. It reports a read failure or content mismatch with nonzero exit status. It reads no other data and performs no writes. In this supplied implementation the first script's error text goes to stdout, while the third program deliberately emits stderr; stream location and exit status are separate properties. The wrong-output program exits normally but fails the positive program's functional contract. The deliberate failure is a negative control, not evidence of a broken interpreter.

Before execution, predict all three cases (stdout, stderr, native exit status and whether the greeting/file-reading requirement is met). A reviewer may choose a new fixed literal and corresponding expected output for independent reassessment. Do not alter the negative controls to make them appear to succeed. Optional extra checks of missing or changed input must use a separate fresh disposable copy, never remove or overwrite the original.

### 10.2 Select the interpreter and create the first environment

Record the shell command resolution, exact version and private path of the intended trusted base Python. Verify `sys.executable`, `sys.version`, `sys.prefix`, and `sys.base_prefix` with the selected executable. A common reference expression is:

```sh
python3 -c "import sys; print(sys.executable); print(sys.version); print(sys.prefix); print(sys.base_prefix)"
```

On Windows use the verified `python` or explicit executable path (`&` in PowerShell for a quoted path). If the selected executable already belongs to a venv, identify an approved base interpreter from the environment information and verify it independently; do not guess a path or change the global PATH. The prefix equality check helps distinguish the normal base interpreter from a virtual environment, but is not a complete trust or compatibility audit. Keep full paths private and use aliases in the submission.

Confirm there is no `.venv` directory, then use the chosen base Python to create it (`python3 -m venv .venv` or the verified Windows equivalent). Use the explicit venv executable rather than requiring activation or changing execution policy. On Unix-like systems this is `.venv/bin/python`; on Windows PowerShell, `& .\.venv\Scripts\python.exe`. Test that the environment's `sys.prefix != sys.base_prefix` and its prefix corresponds to the newly created directory, and record the actual Python version. Inspect `pyvenv.cfg` if appropriate to confirm system-site-packages are not enabled; do not expose the private base path. No application packages are required. If pip is bundled, optional `-m pip check` can identify installed dependency conflicts; it does not prove program correctness or security. If pip is unavailable, record that fact; do not install from unknown sources. An approved pip-free `venv --without-pip` route can demonstrate this standard-library-only workload, with its limitation documented, if allowed by the curriculum. If venv itself cannot be created, the live gate remains pending.

### 10.3 Execute and verify the three fixtures

Choose the correct platform syntax and record outputs and immediate native exit status after each command. For example, a Unix reference invocation is `.venv/bin/python read-fixture.py` followed by `echo $?`; PowerShell uses the explicit executable and `$LASTEXITCODE`. Construct the two remaining invocations yourself. Record stdout and stderr separately using the safe methods from component 05 if needed; do not redirect to existing evidence filenames. Verify actual expected behavior rather than merely a successful exit.

| Environment | Program | Predicted stdout/stderr and status | Actual stdout | Actual stderr | Actual native status | Functional interpretation | Evidence ID |
|---|---|---|---|---|---:|---|---|
| First | read-fixture.py | | | | | | |
| First | wrong.py | | | | | | |
| First | failure.py | | | | | | |
| Reconstructed | read-fixture.py | | | | | | |
| Reconstructed | wrong.py | | | | | | |
| Reconstructed | failure.py | | | | | | |

A successful validation of the wrong-output control means the reviewer saw the expected wrong behavior and rejected it as a positive result; it does not turn that output into a correct program. If the positive fixture fails, inspect the actual error and file bytes before changing anything. Never change the expected result simply to match actual incorrect output.

### 10.4 Independently reconstruct the environment

Use the same verified base interpreter to create a new `.venv-check` at a previously unused path, not a copy or move of the first venv. Repeat identity/prefix checks, then run the three supplied fixtures using the second environment's explicit executable. Compare actual outcomes, base versions, source/input digests and dependency declaration. Record separate environment aliases and source evidence. At minimum the positive program must be reproduced, and this project asks you to repeat the negative controls as a verification aid. This is behavior-level reproducibility for a small standard-library workload, not proof of bit-identical environments across all platforms.

Write a short reproduction README in your learner workspace (not the module README) with prerequisites, OS/shell scope, base version, exact command choices, fixture names/byte policy, standard-library-only declaration, expected behavior and known limitations. Another learner should be able to recreate the environment rather than copying the generated venv. Dependency isolation is not a sandbox: Python code still runs with the user's permissions. No untrusted code or real data.

### 10.5 Local Git state where installed

If Git is already installed and authorized, initialize only the fresh `workspace/` directory after confirming it is not already inside a repository you must preserve. Check version and working-tree state, and inspect changes. A suitable new `.gitignore` for this teaching case is:

```gitignore
.venv/
.venv-check/
__pycache__/
.env
evidence-private/
```

Ignore rules only affect relevant untracked files; they do not remove a tracked secret or sanitize history. No real credential should be created for this exercise. If you choose to stage, stage only explicit reviewed source, fixture and documentation filenames (never blanket `git add .`); check `git diff --staged` and `git status --short`. If committing is permitted, use repo-local identity as necessary and no remote. No push or account is required. Report Git status and staged inspection if used; if Git is absent, mark that fact and explain working tree, staging and commit conceptually. This conditional tool does not waive actual Python execution. Keep raw evidence and environments out of Git; check that no remote is configured if you initialize a local repository. Do not modify an existing repository or global Git configuration.

### 10.6 Workspace verification record

| Requirement | Actual result / evidence ID | Limitation |
|---|---|---|
| Trusted base interpreter/version and scope | | |
| First environment distinct path and isolation | | |
| Source/input bytes and dependency declaration | | |
| Positive and negative program controls | | |
| Second environment independently created and checked | | |
| Repeated behavior comparison | | |
| Git state or conditional unavailability | | |
| Reproduction README and cleanup | | |

**Checkpoint:** actual execution evidence for first and reconstructed environment, correct positive behavior and expected negative controls, preserved source/input files, and conditional Git status. If a required tool is blocked, record the precise limitation and leave the corresponding live gate pending. Reproducing a printed example is not evidence.

## 11. Milestone 8 — Integrated report and technical defense (P1-11)

The report is not a command transcript. A transcript records what a tool said; a report connects the observation to a question, explains the mechanism, and states the limits. Use the portfolio methods in [component 10](../10-capstone-evidence-portfolio-and-technical-review.md). Maintain original private evidence and share only the minimized copies needed by an authorized reviewer.

### 11.1 Evidence vocabulary

Use the roadmap's exact classifications:

| Type | Meaning | Project example |
|---|---|---|
| OBS | Directly observed inventory/metric | Actual lab filesystem space with scope |
| RUN | Executed procedure with outcome | Own file comparison and actual status |
| SUP | Supplied diagnostic record | S-P1, S1 or P2 packet, explicitly synthetic |
| SYN | Authored artificial case | A new invented scenario, not measured |
| SIM | Controlled model/simulation | Abstract architectural state trace |
| CALC | Arithmetic result | Nominal GB to GiB conversion |
| EST | Estimate with assumptions | Approximate required storage headroom |
| EXP | Expected result | Predicted local HTTP result before execution |
| REF | Sourced specification | Hardware documentation for an actual model |
| REV | Reviewer-confirmed conclusion | Confirmed finding linked to original evidence |

A planned action is not RUN. An expected number is not OBS. Derived values must retain links to the evidence they use. A reviewer confirmation does not turn a synthetic observation into a physical measurement. Record unsuccessful tests honestly. If a raw output contains private identifiers, keep it in restricted storage, provide a sanitized excerpt and document the redaction; do not edit the technical meaning. A redacted copy has its own byte identity. For screenshots, crop or redact securely, export a flattened review copy where appropriate, inspect pixels and metadata, and do not share a version with hidden original data. No actual secrets should enter the exercise.

### 11.2 Evidence register and requirement matrix

Use stable IDs such as `P1-E001`. An ID identifies evidence, not a pass. Link the exact command/result or private artifact alias to the requirement. Record timezone, version and scope; store absolute paths privately and use consistent relative aliases in review copies.

| ID | Type | Time, scope and tool/version | Input or procedure | Result and unit / status | Interpretation | Limitation or redaction | Linked check |
|---|---|---|---|---|---|---|---|
| P1-E___ | | | | | | | |

| Requirement ID | Evidence IDs | Expected result | Actual result | Missing evidence | Learner status | Reviewer decision |
|---|---|---|---|---|---|---|
| P1-01 | | | | | Pending | |
| P1-02 | | | | | Pending | |
| P1-03 | | | | | Pending | |
| P1-04 | | | | | Pending | |
| P1-05 | | | | | Pending | |
| P1-06 | | | | | Pending | |
| P1-07 | | | | | Pending | |
| P1-08 | | | | | Pending | |
| P1-09 | | | | | Pending | |
| P1-10 | | | | | Pending | |
| P1-11 | | | | | Pending | |

Use `demonstrated`, `pending`, `failed` or a justified conditional not-applicable label where allowed (e.g. an unavailable optional Git tool). Do not use N/A for a mandatory file, process, localhost or Python execution gate. A supplied GPU profile is appropriate for the interpretation objective, not proof of live GPU execution. Preserve revisions and reviewer notes.

### 11.3 Report structure (learner deliverable)

Create a private report, for example `p1-report.md`, and a separate evidence index. These names are suggestions for learner artifacts, not additions to the original curriculum tree. Your report should contain:

1. **Executive technical summary:** question, scope, principal verified results, one key limitation and current acceptance status. Do not claim acceptance before review.
2. **Context and authorization:** charter, workload, boundaries, platform and tool access, excluded actions and stop conditions.
3. **Inventory:** minimized CPU, memory, storage, GPU and OS facts; source/time/unit and scope; two reconciliations and known unknowns.
4. **Digital reasoning:** independent conversion, truth table, trace table, assumptions and distinction from physical execution.
5. **Architecture:** two diagrams, legend, at least five annotated relationships, file-read path, process/privilege boundaries, optional GPU path and conceptual secure network trace.
6. **Practical method and findings:** original/backup/changed/restored hashes and byte comparisons; actual own process, local request statuses/body/native statuses and normal shutdown proof; expected-versus-actual workspace verification and reconstruction. Reference evidence IDs, not raw private logs.
7. **Resource interpretation:** five-resource metric dictionary/table, calculations, scope, at least two candidate mechanisms, discriminating evidence and unknowns. Explicitly separate live snapshots and supplied telemetry.
8. **Reproducibility and safety:** dependency policy, interpreter version/aliases, how to repeat the fixture, original preservation, server cleanup, Git state where installed and redaction decisions.
9. **Conclusions and limitations:** one supported claim, one unverifiable claim, residual uncertainty, next safe observation, and engineering trade-offs. No broad performance or security assurance from a tiny workload.
10. **Assessment and remediation:** evidence matrix, scorecard, reviewer notes, unresolved gates and fresh reassessment plan. Attach or reference supporting minimized artifacts.

Example of reasoning style (EXP, not learner evidence): “If the restored bytes and trusted baseline digest agree, this supports recovery of this synthetic file. It does not demonstrate recovery after physical storage failure.” Use your own actual evidence IDs to support the corresponding claim. Another example: “A successful loopback response demonstrates an application exchange inside this execution scope, not external network availability.” These are examples of claim limits, not recorded outcomes.

### 11.4 Independent technical defense

Arrange a reviewer where possible. A suggested five-minute presentation is a planning aid, not an additional pass threshold; a reproduction can take longer. Cover one architecture path, one numerical result, one diagnostic alternative, one safety choice, and one unresolved limitation. In particular defend a supported claim by tracing it to a concrete artifact and explain a claim that cannot be verified from the available evidence.

The reviewer selects fresh follow-ups without supplying solutions. Examples:

- Change the starting PC or one input word and ask for the complete changed architectural state.
- Ask why available memory is not installed capacity, or why guest-visible CPU count does not establish quota.
- Ask how a matching file digest differs from a trusted source and why same-disk backup cannot prove disaster recovery.
- Ask what you would conclude if curl exits zero but returns a 404, or if the post-stop request still receives a response.
- Ask which observation would weaken a proposed bottleneck hypothesis, rather than asking for a guess at a root cause.
- Ask why a venv must be recreated instead of copied, or why expected output and exit status both matter.

Reproduce one reviewer-selected safe task with a fresh input if needed to confirm independence. A guided re-demonstration supports learning but is not independent mastery. No reviewer available: document self-review explicitly as provisional; do not award independent acceptance to yourself.

## 12. Deliverable and acceptance contract

The following checks preserve the common rubric's Project 1 evidence matrix. Every required artifact must be present and valid, not merely named in the report. The check IDs organize evidence, not additional point-bearing rows. The suggested workspace filenames are not changes to curriculum policy.

| Check | Required outcome | Primary criteria |
|---|---|---|
| P1-01 Scope | Charter with question, asset alias, permission, workload, expected program/file/loopback behavior, constraints and stop conditions | Scope; safety |
| P1-02 Inventory | CPU ISA/logical processors, RAM, storage and filesystem free space, GPU availability, OS/execution scope; units, sources, reconciliations and unknowns | Technical; tasks; evidence |
| P1-03 Digital representation | Fresh decimal/binary/hex conversion with working, all four XOR/AND pairs and sum/carry interpretation | Technical; reasoning |
| P1-04 Instruction trace | Fresh four-instruction state table, PC/registers/memory before and after, aligned abstract model, logical/physical distinction | Technical; tasks |
| P1-05 Architecture | Two diagrams, at least five annotations, boot/privilege, memory/resources and file-read path; optional GPU path qualified | Technical; tasks; communication |
| P1-06 File integrity | Actual hashes, unchanged copies, changed mismatch, fresh-path restoration, byte comparison, original and backup preserved | Tasks; evidence; safety |
| P1-07 Process | Actual own-process startup, running observation, normal stop and post-stop identity/lifecycle evidence, status where applicable | Tasks; evidence; safety |
| P1-08 Local network | Actual loopback-only binding, success/missing requests, HTTP and client status, correct positive body, verified normal shutdown, conceptual HTTPS/security trace | Technical; tasks; evidence; safety |
| P1-09 Resource analysis | CPU/GPU/memory/storage/network interpretation, definitions, scope, units, authorized snapshots or S1/P2 supplied route; two candidates and discriminating observations | Technical; reasoning; evidence |
| P1-10 Workspace | Actual trusted interpreter/version, fresh venv, isolation, positive/negative controls, reconstruction in line with component 09, conditional Git state | Technical; tasks; evidence |
| P1-11 Integrated report | Objective, inventory, diagrams, trace, methods, evidence index, interpretations, limitations, safety and next steps; independent defense of supported and unverifiable claims | Communication; reasoning; tasks |

### 12.1 Apply the original seven weighted criteria

Use the full descriptors in [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md). Award full, half or zero credit to each entire row; do not assign arbitrary intermediate marks or treat each checklist item as a separate scored row.

| Criterion | Max | Allowed marks | Proposed numerical minimum |
|---|---:|---|---:|
| Scope and prerequisites | 10 | 0, 5, 10 | No separate minimum |
| Technical correctness | 20 | 0, 10, 20 | 16 |
| Completion of required tasks | 20 | 0, 10, 20 | 16 |
| Engineering reasoning | 20 | 0, 10, 20 | 16 |
| Evidence integrity and reproducibility | 15 | 0, 7.5, 15 | 12 |
| Safety and privacy | 10 | 0, 5, 10 | 10 |
| Communication | 5 | 0, 2.5, 5 | No separate minimum |
| Total | 100 | Sum of awarded marks | 80 |

All thresholds apply simultaneously. With this three-level scale, the five rows with criterion minima must obtain full credit; their sum is 85. This is an arithmetic implication of the scale, not a replacement of the roadmap’s stated overall threshold with a new rule. Even a high numerical score cannot waive an absent charter, report, defense or required evidence. The roadmap thresholds are proposed instructional criteria pending original policy verification. If an original curriculum policy differs, reconcile it explicitly before independent acceptance. Do not average Project 1 with Projects 2 or 3 to hide failure.

### 12.2 Critical execution and integrity gates

P1-06, P1-07, P1-08 and P1-10 require actual RUN/OBS evidence. All other active tasks require actual evidence where execution is called for. Missing GPU or unavailable optional Git is not itself a blocker if the permitted conceptual/conditional route is documented. Missing actual file restoration, owned process observation, localhost request lifecycle or Python workspace demonstration remains pending even if other work is strong. A paper-only attempt is partial.

Acceptance also requires no unresolved authorization, destructive-action, privacy, credential exposure, fabrication or cleanup blocker; original preservation; actual verified positive behavior; all required artifacts and independent review. A safety violation requires stop/escalation, not a score negotiation. Incomplete or unverifiable evidence must be recorded rather than invented.

| Reviewer record | Entry |
|---|---|
| Attempt and revision ID | |
| Evidence IDs per criterion | |
| Seven allowed marks and total | |
| All numerical thresholds satisfied? | |
| All eleven checks verified? | |
| Actual execution gates verified? | |
| Safety, privacy, integrity and cleanup verified? | |
| Independent defense and reviewer confirmation? | |
| Original policy confirmed or pending? | |
| Decision and rationale | |
| Revision/retest requirements | |

Use the common rubric's decision vocabulary: accepted when the applicable requirements and independent review are confirmed; provisional when substantive evidence meets the proposed criteria but official policy or independent confirmation is pending; not accepted/pending when mandatory evidence or a criterion is unmet. No status is pre-filled as successful.

## 13. Common mistakes, diagnostic checks and remediation

| Symptom or gap | Likely mistake or alternative explanation | Safe response and fresh verification |
|---|---|---|
| Two CPU counts disagree | Physical cores versus logical CPUs, host versus guest or quota | Check tool definition/scope and report unknowns; no firmware or quota changes |
| Disk nominal GB and free GiB differ | Unit conversion, volume allocation and available capacity are distinct | Convert exact units; compare like quantities; do not invent partition details |
| Same-size working file has different hash | Changed bytes or encoding/newline | Compare actual bytes and digests; keep both originals; restore to a new path |
| Comparison reports nonzero | Difference or command error | Inspect status and diagnostic text; distinguish mismatch from failure to compare |
| PID not found while observing | Process ended, PID wrong, wrong execution scope or permission | Confirm owned process and actual scope; never enumerate/terminate unrelated processes |
| Local connection refused at startup | Server not ready, failed bind or wrong port/scope | Inspect own startup log; confirm binding before one bounded retry; stop on occupied port |
| 404 with status 0 | HTTP result versus native client outcome | Verify path and status/body; do not claim success for the requested resource |
| Response received after stop | Own process not stopped or another listener | Stop requests, check own lifecycle; no unrelated process termination |
| venv prefix check false | Wrong executable selected | Verify trusted base and explicit environment path; recreate in fresh directory if needed |
| Greeting exits zero but output differs | Functional failure despite normal exit | Compare expected bytes/text and source version; keep negative control unchanged |
| Resource usage rises but latency improves | Busy work can be productive; workload scope changed | Compare matched windows and multiple metrics; avoid a single-metric causal claim |
| Report has screenshots but no commands or context | Evidence is not reproducible | Add source, time, scope, units, output, interpretation and limitations |
| Assessment includes fabricated or sensitive output | Integrity or privacy violation | Stop and escalate; do not publish; correct through approved process before reassessment |

Revisit only the failed knowledge or skill: 02/05/06/15 for inventory and units, 02–04 for state tracing, 05/08/09/10/12 for architecture, 10/11/14 for recovery, 08/11/13/14 for loopback and cleanup, 17 for diagnostic evidence, 11/12/18 for workspace, and component 10 for portfolio evidence. After focused revision, use a different file, input or authorized scope, collect fresh independent evidence and reapply the same rubric. Do not overwrite or erase the old attempt. A revised narrative alone cannot demonstrate a failed practical skill.

| Gap ID | Failed requirement/evidence | Upstream module/lesson | Revision and fresh task | New evidence needed | Same acceptance criterion | Status |
|---|---|---|---|---|---|---|
| | | | | | | |

## 14. Mastery verification and connection to remaining projects

Before submitting, independently verify each item:

- [ ] Authorized scope, permission, exclusions and stop conditions are explicit.
- [ ] Inventory is minimized, correctly scoped and has units, two reconciliations and known unknowns.
- [ ] Fresh conversion, full XOR/AND table and four-instruction before/after trace are correct and explained.
- [ ] Two architecture diagrams distinguish software, privilege, memory translation, physical resource relations and optional GPU paths; five or more annotations are meaningful.
- [ ] Actual original/backup/working/restored file evidence proves a mismatch and fresh-path restoration without original loss.
- [ ] Own server process was observed, loopback response success and failure were recorded, and normal shutdown verified.
- [ ] All five resource categories are interpreted; at least two plausible bottleneck candidates have supporting and discriminating evidence.
- [ ] Two fresh environments and program controls have actual evidence; dependencies and reconstruction are documented; Git status or conditional absence recorded.
- [ ] Report, evidence index and requirement matrix are complete and redacted; limitations are explicit.
- [ ] Independent defense and reviewer decision recorded or honestly pending.
- [ ] Mandatory gates and rubric thresholds are satisfied before claiming acceptance; remediation is documented where needed.

Retain the report and review record for component 10. Project 2 will deepen incident diagnosis and recovery using a controlled supplied scenario and actual synthetic restoration. Project 3 will apply the resource and architecture foundations to workload-based AI workstation capacity planning, without requiring model training or dedicated hardware. Do not substitute these projects for one another. After all three are independently accepted, complete the portfolio review and final knowledge/practical assessments, resolve readiness gaps and confirm the actual Stage 1 Linux entry policy. Development of a project brief, completion of an exercise, independent project acceptance and stage mastery are separate outcomes.
