# 05 — File Integrity, Terminal and Process Investigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `05-file-integrity-terminal-and-process-investigation.md`

## 1. Purpose and learning outcomes

In component 04, you drew the architecture through which a program reads a file and executes instructions. You will now investigate a small part of that architecture yourself. The central engineering question is: **How can you establish that the right file was read, a copy was preserved, a damaged working copy was identified, a restoration was correct, and a program actually performed its intended task?**

A system that reports success is not necessarily correct. A file that opens successfully is not necessarily intact. A program saved on disk is not necessarily running. This lesson joins file-level evidence and process-level evidence so that you can distinguish these situations.

By the end, you should independently be able to:

- Identify a file by its path, byte content, format and relevant metadata without confusing these properties.
- Explain how a filesystem, operating system, runtime and running process cooperate during file access.
- Compute a SHA-256 digest with an existing trusted tool and compare the complete result against a known-good reference.
- Explain how encoding, byte-order marks and line endings can change a digest without an obvious visual change in an editor.
- Create and verify a protected-by-procedure practice backup, change only a disposable working copy, detect a mismatch and restore to a fresh filename.
- Verify restored bytes directly as well as through a hash comparison, while distinguishing content integrity from authenticity, metadata preservation and recoverability.
- Observe the lifecycle of only your own bounded practice process; identify its PID, observation scope and termination evidence.
- Distinguish a terminal, shell, executable, source file, interpreter, process, thread, standard streams and exit status.
- Validate program behavior using expected output, error output and status, including an incorrect result that exits successfully.
- Produce a reproducible, appropriately redacted evidence record; diagnose uncertainty and stop or escalate when authorization or evidence is insufficient.

This is a lesson-level investigation, not completion of Project 1, Project 2 or the final practical assessment. No independent Python programming, administrator access, cloud account, GPU or new software installation is required. You will execute supplied programs, not design them from scratch. An unavailable execution environment leaves the corresponding practical skill pending.

## 2. Prerequisite review and cross-module integration

Review the relevant concepts, not every prior lesson. Use your earlier notes and evidence to identify specific gaps.

| Upstream module | Focused prerequisite | Application here |
|---|---|---|
| `00-Stage-0-Overview/` | Authorized practice environment and mastery tracking | Safety gate and evidence discipline |
| `01-Computer-Systems-and-Digital-Literacy/` | Input, processing, output, storage | File-to-process model |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, hexadecimal, encoding | Exact byte sequences and digest representation |
| `06-Storage-Devices-and-Data-Persistence/` | Persistence, storage failure, backup | Distinguish a copy from durable recovery |
| `08-Operating-Systems-and-Process-Management/` | Process identity, states, lifetime, threads | Inspect the supplied process |
| `09-Operating-System-Memory-Management/` | Address spaces, page cache awareness | Explain why reading a file need not access disk |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, metadata, formats, hashes | File inspection and byte comparison |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Working directory, quoting, streams, command status | Safe commands and output capture |
| `12-Programs-Languages-and-Runtime-Foundations/` | Interpreter, executable, process and errors | Execute provided programs and interpret results |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, integrity, authorization, recovery | Preserve originals, redact evidence and assess trust |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Evidence versus hypothesis | Diagnose a mismatch without guessing |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted interpreter selection and local workspace | Run bounded fixtures using existing tools |

Within Module 19, use component 01's charter and evidence labels, component 02's OS and environment inventory, component 03's byte representation, and component 04's software and resource diagrams. In the next component you will inspect your own loopback service; do not start a network service for this lesson.

### 2.1 Prerequisite diagnostic

Answer without looking at the worked examples later in this lesson:

1. If a file is renamed without changing its contents, must its content digest change?
2. Why can two editors display the same text but save different bytes?
3. What does the current working directory determine?
4. Can a program file exist without any running process associated with it?
5. Why is a PID not a permanent identity?
6. Does exit status zero prove that the expected calculation was correct?
7. Is a copy on the same storage device sufficient protection against failure of that device?
8. What should you do if the only way to inspect a file is to bypass permissions?

If unsure, revisit the corresponding upstream concept. Short answer guide: 1 no; 2 encoding/newlines or other hidden bytes; 3 resolution of relative paths (subject to platform rules); 4 yes; 5 identifiers are reused and may be namespace-specific; 6 no; 7 no; 8 stop and obtain approved access or use synthetic evidence. A conceptual answer is not yet a demonstration of safe execution.

## 3. File identity, organization and the terminal

### 3.1 What a file is

A regular file provides a sequence of bytes accessible through a filesystem. The filesystem associates names and directories with file objects and maintains information such as size, permissions or access-control information and timestamps. Device blocks and filesystem allocation are implementation details beneath that abstraction. Some filesystem objects are not regular files: directories, symbolic links, device objects and pipes behave differently. This lesson uses only ordinary small files in a private local directory.

| Property | Meaning | Example |
|---|---|---|
| Filename | Name within a directory | `sample.txt` |
| Path | Location used to resolve a name | `./sample.txt` |
| Content | Actual stored byte sequence | `61 62 63` (hexadecimal) |
| Format | Convention for interpreting the bytes | Plain ASCII-compatible text |
| Logical size | Length of the content in bytes | 3 bytes |
| Allocation | Storage used to represent the file | May differ from 3 bytes because of allocation units, metadata, compression or sparse files |
| Metadata | Additional properties managed by filesystem/OS | Modification time, permissions |

A filename extension is a hint, not proof of the format. A `.txt` file may contain bytes that do not decode as text. A file named `.csv` might contain malformed records. This matters in AI engineering: a dataset's checksum may match a reference while its schema or labels are unsuitable for the task. Integrity and suitability are separate checks.

### 3.2 Absolute and relative paths

An absolute path identifies a location starting from an OS-specific root or fully qualified volume. A relative path depends on context, normally the working directory. These examples are fictional path aliases, not instructions to enter an actual system folder:

```text
Unix-style example:  /home/learner/lab-05/sample.txt
Windows example:     C:\Lab\lab-05\sample.txt
Relative example:    ./sample.txt
```

`./` refers to the current directory. `../` refers to a parent directory; avoid it in this exercise so you do not accidentally leave the sandbox. Windows also has drive-relative paths such as `C:sample.txt`, which are not the same as `C:\sample.txt`. Case sensitivity and path resolution differ across filesystems and configuration; do not assume that a case difference always creates a distinct file. Quote a path with spaces. Use `-LiteralPath` with the PowerShell cmdlets shown to avoid interpreting wildcard characters. Do not follow links or junctions, or use wildcards, recursive commands, mounted remote drives or shared directories for this activity.

Two paths can resolve to the same file object, including hard links on supporting filesystems. A symbolic link may point outside your intended directory. A shortcut or link is not the independent ordinary copy required here. If you are unsure whether a source or destination is a regular file, stop and create a new simple sandbox using the approved file manager. Do not alter a link to test this concept.

### 3.3 Terminal, shell and execution path

A terminal presents input/output; a shell interprets commands and arranges their execution. Some commands are shell built-ins and others start executable programs. A GUI application may perform equivalent OS operations without a shell. A shell's working directory is process-specific, not a global setting for the whole computer.

```text
Learner enters a command
           |
           v
Terminal interface <------------------- displayed output
           |
           v
Shell: parses command, resolves executable/path, arranges streams
           |
           v
Command or launched process (using runtime if needed)
           |
           v
OS services: path resolution, permission checks, file access
           |
           v
Filesystem / page cache / storage device as needed
```

When a hash program reads `sample.txt`, the OS resolves the path and provides bytes through file operations. Some reads are served from the page cache, others require storage I/O. The hash algorithm runs in the executing process (possibly with optimized library implementations). It returns a digest, not the contents of the file. This is a logical sequence of responsibilities, not a guarantee of a physical disk operation or a particular number of system calls.

### 3.4 Metadata is useful but insufficient

A change in modification time can prompt investigation. An unchanged size cannot prove unchanged content. Copying a file may change timestamps or permissions even when bytes match; exact behavior depends on the copy tool, options and filesystem. A timestamp alone may reflect clock settings, metadata edits or a copy operation rather than when a person changed content. Never infer a precise causal timeline from one timestamp. Record observation time, scope and units separately from file metadata.

## 4. Byte representation and file integrity

### 4.1 Why byte-level comparison matters

A file's meaning and its byte encoding are different things. The same visible word can be saved with different line endings, encoding or trailing spaces. Conversely the same bytes can be interpreted incorrectly using the wrong format.

Consider these synthetic inputs (hexadecimal byte sequences):

| Visible text or description | Bytes | Byte count |
|---|---|---:|
| `abc` without newline | `61 62 63` | 3 |
| `abc` followed by LF | `61 62 63 0A` | 4 |
| `abc` followed by CRLF | `61 62 63 0D 0A` | 5 |
| `abc` with UTF-8 BOM, no newline | `EF BB BF 61 62 63` | 6 |
| `abd` without newline | `61 62 64` | 3 |

LF is line feed, CR is carriage return. Some text tools translate newlines or hide them on screen; a UTF-8 BOM is an optional byte signature. The hexadecimal values above describe actual bytes, not characters that should be typed into the file. For exact practice files, use the byte-preserving creation method in Section 8 or record the actual byte count and baseline if an editor adds a newline.

Worked calculation: 3 bytes × 8 bits/byte = 24 bits. Adding CRLF adds 2 bytes = 16 bits, so total size becomes 5 bytes = 40 bits. For 1,000 records each ending with LF, changing only each LF to CRLF adds 1,000 bytes (assuming every record has that line ending and there are no other changes). That can explain a size discrepancy, but a size difference alone does not prove newline conversion. Inspect bytes before concluding.

### 4.2 Integrity, authenticity, confidentiality and availability

| Concept | Question answered | Example |
|---|---|---|
| Integrity | Are the bytes unchanged relative to the trusted reference? | Compare the saved digest |
| Authenticity/provenance | Did the file originate from the claimed trusted source? | Verify a trusted publisher's authenticated signature or distribution mechanism |
| Confidentiality | Can unauthorized readers obtain the data? | Appropriate access controls and encryption |
| Availability | Can authorized users obtain the required file when needed? | Tested recovery from a suitably protected backup |
| Functional correctness | Does the file or program satisfy the intended requirement? | Parse the dataset and validate expected output |

A plain content digest does not encrypt the data or authenticate a publisher. If an attacker can replace both the file and its digest, matching values alone cannot establish trustworthy provenance. A digital signature can support origin and integrity when the verification key and trust relationship are valid; signature mechanisms are beyond this lesson. A matching hash does not establish that code is safe to execute. Do not download executables or test real credentials for this exercise.

### 4.3 What SHA-256 does

A cryptographic hash function maps an input byte sequence to a fixed-length digest. SHA-256 belongs to the SHA-2 family and produces a 256-bit digest. The same input bytes and same algorithm give the same digest, regardless of filename or location. Even a tiny change will ordinarily yield a very different digest. The digest is not a lossless encoding of the input, and cannot be used to reconstruct arbitrary files.

Conceptually, SHA-256 pads the message according to its algorithm, processes fixed-size blocks using an internal state and outputs the final state as a 256-bit result. You do not need to implement the compression function or memorize its rounds. Hashing large files involves processing all their bytes, so reading and hashing costs time and resources; a short output does not mean a large input was inspected at no cost.

```text
Input bytes --> deterministic SHA-256 computation --> 256-bit digest
                                                         |
                                                         v
                                               hexadecimal display
                                               (64 hex characters)
```

Calculations:

- Digest length in bytes = 256 bits ÷ 8 bits/byte = 32 bytes.
- One hexadecimal digit represents 4 bits; displayed length = 256 ÷ 4 = 64 hexadecimal digits (excluding filename, spaces or formatting).
- Number of possible 256-bit digest values = 2^256. The possible inputs are not limited to this many sequences, so collisions are mathematically possible. A secure hash makes finding useful collisions or preimages computationally difficult under current assumptions, not logically impossible.

Therefore matching SHA-256 values are strong practical evidence of identical bytes when the reference is trustworthy and the operation completed correctly; they are not a mathematical proof that arbitrary inputs must be equal. Direct comparison of two stable, accessible regular files establishes byte equality for the compared contents without relying on collision resistance. Neither method establishes unchanged metadata or future durability.

### 4.4 Worked digest example

The roadmap uses exactly three ASCII bytes, `abc`, with no newline:

```text
File content (hex): 61 62 63
Logical size:       3 bytes
SHA-256:
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

The following are deterministic expected values for the indicated exact bytes, not observations from your machine:

| Input bytes | SHA-256 digest |
|---|---|
| `61 62 63` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `61 62 63 0A` | `edeaaff3f1774ad2888673770c6d64097e391bc362d7d6fb34982ddf0efd18cb` |
| `61 62 64` | `a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9` |

Compare all 64 hexadecimal digits; uppercase and lowercase represent the same digits. The digest printed by PowerShell may be uppercase while Unix tools commonly print lowercase. Do not compare only the first few characters or the entire output line including its filename. Check algorithm, actual path and command success first. If your baseline is `abc` plus LF, your result should differ from the three-byte reference. Do not silently edit an original to force agreement; document the discrepancy, then create a new exact fixture in a new workspace if needed.

### 4.5 Direct comparison versus hash comparison

A direct byte comparison can locate a mismatch and works when both files are accessible. A digest comparison is convenient when the expected value was recorded earlier, or when only the reference digest is available. A full direct comparison and hash computation may each need to read all the data; some comparisons can stop at the first mismatch. A saved digest is compact, but not a backup. For this lesson use both methods to verify restoration, and retain the known-good reference separately in the evidence record.

## 5. Copy, backup and recovery

### 5.1 Purpose and limits of a practice backup

A copy creates another accessible representation of the content. The roadmap's local `sample-backup.txt` is a known-good *practice backup* used to learn the recovery procedure; it is not a disaster-recovery system. A real backup strategy must consider shared failure domains, version history, access controls, independently available recovery copies, and periodic restore tests. Two files on one disk may disappear together; cloud synchronization alone may propagate accidental changes. No external device, account or paid backup product is necessary here.

A known-good reference is an explicitly validated baseline. It does not mean the file is inherently safe or correct for every purpose. Establish why this particular baseline meets the task before making the copy. In our synthetic case, the exact expected bytes are known and the original remains unchanged after creation.

### 5.2 The four-file recovery model

```text
sample.txt (original; record baseline digest and bytes)
     |
     +---- copy ----> sample-backup.txt (preserve; do not edit)
     |
     +---- copy ----> sample-work.txt (only editable target)
                            |
                            +-- controlled edit --> mismatch detected

sample-backup.txt ---- copy ----> sample-restored.txt (fresh destination)
                                           |
                                           +-- compare with original bytes
                                           +-- compare with baseline digest
                                           +-- confirm expected text
```

Do not overwrite `sample.txt`, `sample-backup.txt` or the existing modified working copy when restoring. Keeping the changed copy preserves evidence of what happened. Restoration to a new path prevents an unverified replacement from destroying the last known-good version. This example verifies content recovery for a small stable file; it does not verify recovery of permissions, ownership, application state, encryption keys, database consistency or hardware failure.

### 5.3 Recovery decision workflow

1. Establish expected original bytes and SHA-256 baseline, including the observation scope.
2. Copy the original to the backup and working destinations after confirming that each is absent.
3. Verify both copies before making any change.
4. Edit only the working copy; confirm the intended mismatch with both hash and byte comparison.
5. Revalidate the original and backup against the saved baseline. Stop if either is unexpected.
6. Restore by copying the verified backup into a fresh destination.
7. Compare original and restored bytes and full SHA-256 values; inspect the expected content.
8. Document what is verified, what is not and what remains pending. If something differs, do not replace a real file; investigate using the table in Section 10.

### 5.4 Engineering trade-offs

A copy is easy to make but storage independence and version history require additional resources. Retaining every intermediate artifact can aid diagnosis, but private data and storage cost increase. Integrity checks add I/O and computation, so production systems choose verification frequency according to risk, workload and recovery objectives. In this exercise the files are tiny, and verifying each step is appropriate. Do not extrapolate the cost of hashing these three bytes to a large dataset or benchmark a real system.

## 6. Programs, processes and lifecycle evidence

### 6.1 Program versus process

A program is a set of instructions and associated data. A source file may contain high-level instructions; a runtime such as Python interprets or otherwise executes them. A running process is an OS-managed execution context with an identity, virtual address space, handles or descriptors to resources, and one or more threads during normal execution. A thread is an execution flow scheduled by the OS; threads in a process generally share its address space and many resources while maintaining their own execution state.

```text
hello.py (file) + Python executable (file)
                     |
                     v
          OS creates/starts a process
                     |
       +-------------+---------------+
       |             |               |
    PID / state   address space   standard streams
       |             |               |
       +------ thread(s) run or wait -+
                     |
                     v
          process exits; status available
          resources are released according to OS rules
```

A Python interpreter process running a supplied script is not the script file itself. Running the same script twice may create different processes with distinct PIDs. A shell may execute some commands internally without launching a separate external executable. Do not assume every shell command creates a separate process.

### 6.2 PID and scope

A process identifier (PID) is a number assigned by the OS to identify a process within the relevant process namespace or environment. It can be reused after a process exits. Containers may expose different PID values for the same underlying task, and a guest VM has its own process namespace. Use the same environment for the launch and inspection, and associate the PID with the process name, start time (if available), fixture output and observation time. A PID alone is not proof of identity or ownership.

A process listing is a snapshot. A short process may finish before you inspect it. Lack of a row may mean the process exited, the scope is different, the command failed or access is restricted. On Unix-like systems a terminated child can temporarily remain as a zombie until its parent collects the status. That state does not mean it is executing useful work. Wait for the original shell prompt and capture its result; check the identity and time of any subsequent row. Never terminate a process because a number resembles one seen earlier.

### 6.3 Process states at foundational depth

| State category | Meaning | Example |
|---|---|---|
| Running/runnable | Executing or ready for CPU time | A short calculation |
| Waiting/sleeping | Waiting for an event or timer | The bounded fixture awaiting its timer |
| Stopped | Execution paused by a relevant OS mechanism | A debugging stop, not used here |
| Terminated | Execution ended; status may still be collectable | Fixture finished normally |

State names and reporting vary by OS and tool. For example, common Linux `ps` state symbols include R for running/runnable, S for interruptible sleep and Z for zombie; extra letters are modifiers. A single state snapshot is not a performance benchmark. Windows process information does not need to expose the same state field; do not invent a mapping. CPU time is cumulative execution time, not automatically current CPU utilization.

### 6.4 Why this matters in later engineering

A data pipeline may leave a file on disk after its worker exits. The presence of that file cannot prove a worker is still active or that the file is complete. A backend server may have a live process but fail every request. A training job may exit after successfully writing a checkpoint that is incompatible with the next runtime. Combining process identity, timestamps, program outputs and file integrity provides better evidence than any one indicator.

## 7. Standard streams, exit status and verified behavior

### 7.1 Standard streams

Programs often receive data on standard input (stdin), emit normal output to standard output (stdout) and report diagnostics on standard error (stderr). On Unix-like systems the usual file descriptor numbers are 0, 1 and 2 respectively. Streams may be connected to a terminal, file or pipe; a program is not required to use all of them. The terminal may display stdout and stderr together, so appearance alone does not reliably identify which stream carried a message.

```text
               stdin (0)
Input source -------------> [ process ] -------------> stdout (1)
                                 |
                                 +--------------------> stderr (2)

After execution: parent/shell receives an exit status (separate from text)
```

PowerShell also has its own structured object pipeline and several named output streams for cmdlets. Its success and error stream redirection syntax resembles Unix shell syntax, but object formatting and native-program byte preservation vary by PowerShell version. Do not use redirected PowerShell text logs as byte-for-byte source fixtures. The exact-byte exercises use explicit ASCII file creation and direct binary comparisons instead.

### 7.2 Exit status

A process commonly returns 0 to report normal success, while nonzero codes indicate some other outcome according to the program's contract. A comparison utility may use code 1 for a normal detected difference, not necessarily a system failure. A shell may also provide its own status for command lookup, launch or interruption failures. Do not assign one universal meaning to every nonzero number.

| Environment | Read the result immediately after the intended command |
|---|---|
| Bash/zsh-compatible Unix shell | `echo $?` |
| PowerShell after native executable (e.g. Python, `fc.exe`) | `$LASTEXITCODE` |
| PowerShell after cmdlet | `$?` is Boolean success status; inspect the actual error/result too |

`$LASTEXITCODE` may retain an earlier native status after a PowerShell cmdlet. It is not a fresh numeric status for every command. Do not type a different command before capturing the desired status. In a Unix shell, `echo $?` displays the previous status, and then the echo command itself becomes the most recent command. For a PowerShell failure in the guided steps, stop and read the actual message; do not rely solely on a numeric native variable.

### 7.3 Functional requirements versus process outcome

Suppose a task requires exactly the line `Hello, Stage 0!` on stdout, no stderr and status 0. Use the supplied programs from the roadmap:

| Program | Expected stdout | Expected stderr | Expected status | Meets the stated task? |
|---|---|---|---:|---|
| `hello.py` | `Hello, Stage 0!` | Empty | 0 | Yes |
| `wrong.py` | `Unexpected` | Empty | 0 | No — incorrect content |
| `failure.py` | Empty | `Synthetic failure` | 3 | No — intentional failure |

The latter two are successful *negative tests* if they demonstrate the predicted failure behavior. That does not make the application task itself successful. A diagnostic message may be a warning in another program; stderr is not automatically proof of failure, and an empty stderr does not guarantee correctness. Define the expected output, status, and any side effects before the test.

## 8. Guided practical investigation — safe file integrity and recovery

### 8.1 Purpose, tools and admission gate

Use a new authorized local practice directory, created through your file manager under the approved private workspace from Module 00. Choose a unique name such as `module19-05-run-01` only if it does not already exist. Do not use a cloud-synced, shared, production or administrator-owned folder; avoid symlinks/junctions and hard links. Do not use any real data. Use an ordinary account and an existing plain-text editor, terminal and native file utilities. For process practice use an already verified Python interpreter from Module 18. No installation or networking is necessary.

Confirm permission, tool availability, environment scope and adequate space for a few small text files. A few kilobytes of fixture content are sufficient; no quota or load changes. If you cannot create or read the sandbox with normal permission, stop. Record what is blocked and use the supplied paper case. If another program or user may write to this folder, choose a different private workspace; the manual existence checks below are not atomic protections against concurrent modification.

Use the commands for your actual platform, not all platforms. Open the terminal at the new folder using the approved file manager or the previously learned safe `cd`/`Set-Location` procedure. Verify the location before each group of writes. Read commands individually, record results, stop on unexpected errors. Never paste an entire session blindly. Do not use recursive copies, forced overwrite, deletion commands, `sudo`, administrator elevation, or any real file as a fixture.

| Action | Linux (Bash-compatible shell) | macOS (zsh-compatible shell) | Windows PowerShell |
|---|---|---|---|
| Working directory | `pwd` | `pwd` | `Get-Location` |
| List sandbox only | `ls -la` | `ls -la` | `Get-ChildItem -Force` |
| Logical byte count | `wc -c < sample.txt` | same | `(Get-Item -LiteralPath ./sample.txt).Length` |
| SHA-256 | `sha256sum sample.txt` | `shasum -a 256 sample.txt` | `Get-FileHash -Algorithm SHA256 -LiteralPath ./sample.txt` |
| Compare exact bytes | `cmp sample.txt sample-restored.txt` | same | `fc.exe /b sample.txt sample-restored.txt` |
| Inspect own process | `ps -p` followed by actual PID | same | `Get-Process -Id` followed by actual PID |

Use local help and available tool versions when needed. In PowerShell use `fc.exe`, not `fc` (which can refer to a PowerShell alias). If Windows is hosting WSL, follow Linux syntax only inside the WSL shell and record that scope. Do not change system PATH, shell policy, permissions or application settings to make a tool work.

### 8.2 Create and establish the original baseline

Predict the three-byte content, size and digest from Section 4. First confirm the folder is new and empty (apart from normal directory entries on Unix). There must be no `sample.txt`, `sample-backup.txt`, `sample-work.txt` or `sample-restored.txt`. Create an exact file using one route:

Linux/macOS:

```sh
pwd
ls -la
```

Only after checking the location and absence of `sample.txt`, run:

```sh
(set -C; printf 'abc' > sample.txt)
echo $?
```

`printf` writes exactly the specified characters with no added newline. The subshell enables noclobber for this operation, reducing accidental overwrites of an existing regular file. It is not a substitute for the private-folder and no-link checks. If it fails, stop; do not remove an existing file.

Windows PowerShell:

```powershell
Get-Location
Get-ChildItem -Force
Test-Path -LiteralPath ./sample.txt
```

Only if the final result is `False` and the folder has been checked to contain no links or existing destination, run:

```powershell
Set-Content -LiteralPath ./sample.txt -Value 'abc' -Encoding ascii -NoNewline -ErrorAction Stop
$?
```

This creates ASCII bytes without the usual line terminator; it would replace an existing file if used carelessly, so the preceding check is mandatory. If the parameter is not available or the command fails, do not experiment with other existing paths. An editor is an alternative; disable automatic newline addition if the editor supports it for this new file, or retain its actual bytes as a separate recorded baseline. Do not change global editor settings. For the strict three-byte exercise, use the exact-byte route or a supplied exact fixture later.

Inspect size and bytes (only the synthetic file):

Linux/macOS:

```sh
wc -c < sample.txt
od -An -tx1 sample.txt
```

Windows PowerShell:

```powershell
(Get-Item -LiteralPath ./sample.txt -ErrorAction Stop).Length
Format-Hex -LiteralPath ./sample.txt
```

Expected size is 3; expected bytes are `61 62 63`. Output formatting may differ. If you see a BOM or newline, explain it and record the actual baseline; do not mislabel it as the exact three-byte fixture. Inspect using the hash tool for your platform:

```sh
# Linux only
sha256sum sample.txt
echo $?
```

```sh
# macOS only
shasum -a 256 sample.txt
echo $?
```

```powershell
# Windows PowerShell only
Get-FileHash -Algorithm SHA256 -LiteralPath ./sample.txt -ErrorAction Stop
$?
```

Record the complete digest, algorithm, file alias, size, status and observation time (including timezone). For the exact bytes it should equal the value in Section 4. If hashing fails, do not use a blank result as a digest. The baseline is now a trusted reference for this synthetic investigation because you know the intended bytes and created them under the defined scope. Keep the evidence record separately from the four files.

### 8.3 Create and verify the two copies

Before each copy, confirm the destination does not exist and the source is the correct ordinary file. On Linux/macOS `ls -la` in this small folder provides a check including hidden names; use `cp -i` only after confirming the destination is absent, and answer no if an unexpected overwrite prompt appears. If there is any ambiguity, stop instead of continuing. PowerShell `Copy-Item` can overwrite a destination, so check with `Test-Path -LiteralPath` before each operation and proceed only on `False`. Never use force options.

Linux/macOS (run separately, check each result):

```sh
cp -i sample.txt sample-backup.txt
echo $?
```

After checking `sample-work.txt` is absent:

```sh
cp -i sample.txt sample-work.txt
echo $?
```

Windows PowerShell (proceed only if each `Test-Path` returns `False`):

```powershell
Test-Path -LiteralPath ./sample-backup.txt
```

```powershell
Copy-Item -LiteralPath ./sample.txt -Destination ./sample-backup.txt -ErrorAction Stop
$?
Test-Path -LiteralPath ./sample-work.txt
```

```powershell
Copy-Item -LiteralPath ./sample.txt -Destination ./sample-work.txt -ErrorAction Stop
$?
```

Now hash each of the three files individually by substituting the exact file name in the platform's hash command. Verify each digest equals the baseline; record logical sizes too. Run direct comparisons:

```sh
# Linux/macOS
cmp sample.txt sample-backup.txt
echo $?
cmp sample.txt sample-work.txt
echo $?
```

```powershell
# Windows
fc.exe /b sample.txt sample-backup.txt
$LASTEXITCODE
fc.exe /b sample.txt sample-work.txt
$LASTEXITCODE
```

Expected: direct comparisons return 0 for identical bytes. `cmp` normally prints nothing on equality, whereas `fc.exe` displays a comparison result. `cmp` status 1 indicates difference and status 2 indicates trouble; `fc.exe` likewise uses 0 for identical, 1 for different and 2 for an error. If a copy failed, was skipped or differs, stop and investigate; a successful copy command is not itself evidence of equality. From this point on, leave the original and backup untouched. Their protection is procedural in this small lab, not a claim of immutable storage or access-control enforcement.

### 8.4 Controlled mismatch in the working copy

Predict what will happen if you change `abc` to `abd`: the size stays 3 bytes, but the content and digest differ. This is a synthetic change, not actual corruption of a real file. Verify the exact path `sample-work.txt` in the checked sandbox; ensure it is an independent ordinary copy, not a link. Edit only this file using the editor or the relevant command below. These commands intentionally overwrite this disposable file and are the only content replacement in the four-file exercise.

```sh
# Linux/macOS — only after checking the target
printf 'abd' > sample-work.txt
echo $?
```

```powershell
# Windows — only after checking the target
Set-Content -LiteralPath ./sample-work.txt -Value 'abd' -Encoding ascii -NoNewline -ErrorAction Stop
$?
```

Hash `sample-work.txt` and inspect its size/bytes with the same tools as before. Expected exact digest is the `abd` value in Section 4. Compare against the original using `cmp sample.txt sample-work.txt` or `fc.exe /b sample.txt sample-work.txt`; capture the respective status immediately. Expect a mismatch (status 1). If an editor saved different bytes, record the actual mismatch and explain the discrepancy; do not invent the expected digest as an observed result.

Re-hash `sample.txt` and `sample-backup.txt` and verify both still match the recorded baseline. If either changed, stop. Do not treat a suspect copy as a known-good recovery source. Record the incident as a practice failure and create a new safe fixture only after understanding the cause.

### 8.5 Restore to a fresh destination and verify

Check the backup against the baseline again immediately before copying. Verify the original/backup still match by direct comparison. Check the intended destination `sample-restored.txt` does not exist. Copy only from the verified practice backup:

```sh
# Linux/macOS — after destination check
cp -i sample-backup.txt sample-restored.txt
echo $?
```

```powershell
# Windows
Test-Path -LiteralPath ./sample-restored.txt
```

Only after `False`:

```powershell
Copy-Item -LiteralPath ./sample-backup.txt -Destination ./sample-restored.txt -ErrorAction Stop
$?
```

Inspect the restored file's logical size and exact bytes, using `wc -c`/`od` or `Get-Item`/`Format-Hex` as above, substituting `sample-restored.txt`. Hash it with SHA-256 and compare all 64 digits against the saved baseline and the reverified original. Then run:

```sh
# Linux/macOS
cmp sample.txt sample-restored.txt
echo $?
```

```powershell
# Windows
fc.exe /b sample.txt sample-restored.txt
$LASTEXITCODE
```

Expected status is 0. Also confirm expected content (exact `61 62 63` for this fixture). Recheck the original and backup again, and keep the changed working copy. Conclude only that the contents of this small file were successfully restored if every required check supports that claim. Do not declare production backup reliability or restoration of metadata. A mismatched restore is not acceptable, even if the copy command returned success.

### 8.6 Expected evidence map — not learner results

| File | Before edit | After controlled edit and restore | Expected logical size for exact fixture |
|---|---|---|---:|
| `sample.txt` | Baseline A | A, unchanged | 3 B |
| `sample-backup.txt` | A | A, unchanged | 3 B |
| `sample-work.txt` | A | B, different | 3 B |
| `sample-restored.txt` | Absent | A, matches original bytes | 3 B |

Here A and B stand for the full `abc` and `abd` digests, not literal digest values. In your real evidence table record the complete digest strings and command results for each relevant time. A check that was not performed is `not observed` or `pending`, never an invented result. Retain evidence in a separate private record; leave the four-file directory unmodified until review.

## 9. Guided practical investigation — process lifecycle and program behavior

### 9.1 Preparation

Create a separate new private subdirectory or sibling sandbox for supplied programs, using the same location and absence checks. Do not reuse a directory that will later be served by a local web server. Only a verified interpreter already available under Module 18's approved setup is needed. On Linux/macOS, `python3 --version` is an example; on Windows PowerShell, `python --version` is an example. Check command resolution (`command -v python3` in Bash/zsh or `Get-Command python` in PowerShell); use the actual trusted interpreter or explicit path established in Module 18. If Windows uses the approved `py` launcher or an existing verified venv, adapt the invocation accordingly. Do not follow an app-store prompt or install a package just to run this exercise. The supplied programs use only the standard library.

Create each named file in the sandbox with a trusted editor, checking that it is absent first and saving as plain text. The following source is supplied for execution and explanation, not an assignment to write Python independently.

`observe-process.py`:

```python
import os
import time

print(f"Fixture PID: {os.getpid()}", flush=True)
print("Fixture started; waiting for 30 seconds", flush=True)
time.sleep(30)
print("Fixture finished", flush=True)
```

The script reports its own PID, waits for 30 seconds and finishes normally. `flush=True` requests immediate output flushing so the PID is visible before the waiting period. `sleep` is a bounded wait, not a CPU stress test; scheduling can extend elapsed wall time. The script opens no network listener, performs no file modifications and does not spawn other processes. Its output demonstrates its own code path, not the OS scheduler internals.

### 9.2 Observe your own process

Prepare two terminals within the same authorized OS/guest/container environment. Use terminal A to launch the fixture in the foreground; terminal B will inspect only the PID printed by the fixture. Have terminal B ready before launch. Do not start an unrelated service or change security settings.

Terminal A:

```sh
# Linux/macOS; replace python3 if your verified executable differs
python3 observe-process.py
echo $?
```

```powershell
# Windows PowerShell; use the verified interpreter
python observe-process.py
$LASTEXITCODE
```

Enter the status command after the prompt returns. While the program is waiting, read its reported PID. In terminal B inspect that PID only. The following `12345` is an illustrative number; **replace it with the actual PID just printed by your own fixture**. Never run a query using the example number blindly.

```sh
# Linux/macOS
ps -p 12345 -o pid,comm,stat,lstart
echo $?
```

If a particular `ps` implementation does not support these fields, use the minimal `ps -p` query with `-o pid,comm` and record unavailable fields; do not install a tool. `comm` is the command name, not proof of the full script path. Compare the PID and time with terminal A. Record only needed fields, not the full command line, environment, other users' processes or machine names.

```powershell
# Windows — replace 12345 with your own fixture's PID
Get-Process -Id 12345 | Select-Object Id,ProcessName,StartTime
```

If `StartTime` cannot be accessed, record the limitation rather than elevating privilege. Do not use `$PID` as a variable to hold the fixture PID: it identifies the PowerShell host process. A process name such as `python` is not a unique identifier. GUI alternative on macOS: use Activity Monitor and locate only the known PID if available; on Windows, Task Manager Details can show PID. Avoid capturing full lists. Terminal execution is preferred for the command-evidence objective.

Expected: the fixture's process exists while waiting. A sleeping state in a Unix snapshot is plausible, not guaranteed. Wait for normal completion in terminal A; record `Fixture finished`, the prompt return and expected status 0. Query the same PID in terminal B once after completion. If there is no matching entry, record the actual response (some tools return an error or nonzero status); if a row appears, check whether it is a different process or a temporarily retained termination entry. Do not stop that process. No row alone is insufficient without the matching launch and exit evidence. If you miss the observation window, rerun the bounded fixture once after confirming the previous run ended. Do not launch many processes. If necessary, use Ctrl+C in the same foreground terminal to interrupt only your own fixture, record the interrupted result and repeat for normal completion when safe. Do not use process-killing commands or force-quit unrelated programs.

If Python or a second terminal is not available, reason from a supplied case in Section 11; mark live process evidence pending. Later component 06's own loopback server can provide an additional authorized lifecycle observation, but do not expose a network service merely to complete this exercise.

### 9.3 Verify stdout, stderr and status with supplied programs

In the checked program sandbox, create these three files, matching the roadmap's common fixture:

`hello.py`

```python
print("Hello, Stage 0!")
```

`wrong.py`

```python
print("Unexpected")
```

`failure.py`

```python
import sys
print("Synthetic failure", file=sys.stderr)
sys.exit(3)
```

The first writes the expected message to stdout and normally exits 0. The second reports normal process completion but gives the wrong message for the requirement. The third writes to stderr and explicitly requests exit code 3. None requires user input, Internet or packages. Interpret `import`, `print` and `sys.exit` at the level of the provided program's behavior; formal Python programming comes later.

Run each individually in the correct sandbox. Verify the location and trusted interpreter first. On Linux/macOS use:

```sh
python3 hello.py
echo $?
python3 wrong.py
echo $?
python3 failure.py
echo $?
```

On Windows PowerShell use:

```powershell
python hello.py
$LASTEXITCODE
python wrong.py
$LASTEXITCODE
python failure.py
$LASTEXITCODE
```

Capture the actual observed lines and statuses. Check them against Section 7.3. A successful negative test means the incorrect output or deliberate error was correctly detected; it is not an accepted application result.

### 9.4 Separate stdout and stderr (controlled output files)

To demonstrate that streams are distinct, redirect the failure fixture's stdout and stderr into two new files. Before doing this, check the program sandbox and confirm `stdout.txt` and `stderr.txt` are absent and not links. Redirection with `>` or `2>` can overwrite a file even before the program starts. Do not rerun using the same destination names; use a new sandbox if repeating.

Linux/macOS:

```sh
python3 failure.py > stdout.txt 2> stderr.txt
echo $?
```

Windows PowerShell:

```powershell
python failure.py > stdout.txt 2> stderr.txt
$LASTEXITCODE
```

Read only the two synthetic logs with an editor, or `cat stdout.txt` and `cat stderr.txt` on Unix, or `Get-Content -LiteralPath ./stdout.txt` and `Get-Content -LiteralPath ./stderr.txt` in PowerShell. Expect no application message on stdout, the diagnostic on stderr, and status 3. PowerShell versions may produce different encoding or diagnostic formatting, including an empty file with encoding metadata; do not equate absence of a visible message with zero bytes on all platforms. Record actual behavior and any shell-generated text. The requirement is to distinguish streams and the native exit status, not byte-for-byte identical logs across OS versions. If redirection is unsupported or denied, mark that check pending and keep the unredirected run evidence.

### 9.5 Completion and cleanup

Verify the bounded process ended and both terminals returned to normal. Close only the terminals opened for this exercise if no longer needed. Keep synthetic files and redacted evidence in your private workspace for review. No deletion is required. If later authorized to clean up, select only the exact disposable files you created using the file manager after evidence preservation; do not remove the workspace, backup, or other material indiscriminately. No settings should have changed and no process should remain running from this lesson.

## 10. Technical reasoning and troubleshooting

Do not immediately retry with higher privileges, force flags or a different file. Start with the expected behavior, actual observation, plausible explanations and a minimal safe check.

| Observation | Plausible explanation(s) | Safe discriminating check | What is not yet proven |
|---|---|---|---|
| File not found | Wrong working directory, typo, different scope | Check working directory and list only sandbox | File was deleted |
| File size is 4 B rather than 3 B | Trailing LF or another added byte | Inspect hexadecimal bytes | Newline is necessarily the cause |
| Same file size, different hash | Different bytes, wrong file or algorithm | Compare complete hashes and bytes of stable files; verify algorithm | Who changed it or why |
| Upper/lowercase digest differs visually | Display formatting | Compare hexadecimal digits case-insensitively | Content mismatch |
| Copy command returned success, digest differs | Wrong destination, skipped copy, change after copy, I/O problem | Confirm paths, inspect actual result and rehash stable files | Hardware failure |
| Original and backup both differ from recorded baseline | Wrong scope/reference, altered copy or other inconsistency | Stop; check identity and baseline without modifying files | A particular attack or root cause |
| Restored file matches hash but permissions differ | Copy behavior differs across OS/filesystems | Note metadata and original scope | Full application or security recovery |
| `ps`/`Get-Process` cannot find fixture | Finished already, different namespace, access issue or wrong PID | Check original terminal completion and scope | Process crash |
| Same PID appears later | PID reuse or retained exit entry | Check start time, state and fixture exit evidence | Same live process |
| Output `Unexpected`, status 0 | Functional requirement not met | Compare actual and expected output | Successful task completion |
| Failure diagnostic on stderr and status 3 | Supplied program's intentional negative test | Check fixture and status against expected result | Production incident |

### 10.1 Worked reasoning case: same bytes versus same meaning

A synthetic file has four bytes `61 62 63 0A`, while the reference has three `61 62 63`. The reference digest differs. Both editors show `abc`. The evidence supports a byte difference due to an LF at the end; it does not prove who inserted it or why. If the acceptance requirement is exact three bytes, the four-byte file fails. If another separately specified requirement accepts trailing newlines, a parser may treat both equivalently. Do not silently relax the exact-byte acceptance criterion. For this capstone preserve each file and report the difference.

### 10.2 Worked reasoning case: exit zero with wrong output

An application is expected to produce `Hello, Stage 0!` and exits 0. Its actual output is `Unexpected`. There are two results: normal completion as reported by the process, and failure of the functional check. Inspect the supplied program or the selected input, interpreter and working directory; do not claim a CPU or OS fault from this observation. Retest after correcting the *authorized fixture* or selecting the intended program, not by changing the system.

### 10.3 Stop conditions and escalation

Stop if you see unexpected existing files, links, denied permissions, real private information, unavailable approved tools, inconsistent baseline, unexpected active processes, or evidence of a real compromise or data loss. Preserve what can safely be preserved, report the observed problem and ask the system owner or responsible support team for authorization and next steps. Do not bypass permissions, edit security controls, kill processes by name, overwrite the last good copy, or use online hash-checking services for private files. In a real security incident do not improvise recovery that could destroy evidence. This lesson only authorizes small synthetic investigations.

### 10.4 Application to later AI engineering

In a data pipeline, validate file content and schema separately; use trusted manifests for expected artifacts and record which pipeline run created them. In model deployment, a verified checksum can help identify the intended artifact, but compatibility, provenance and inference tests still matter. In service operations, track the process identity and readiness through appropriate health checks instead of assuming that a PID or a zero exit code means the service works. In incident recovery, preserve trustworthy backup versions and verify restored data and workload behavior. These are foundational engineering distinctions, not instructions for production deployment or incident response.

## 11. Independent practice — attempt before reading the answer guide

Use a fresh sandbox and different inputs. Explain predictions before executing commands. The exercises are formative; they do not replace the independent capstone projects or final assessment. A paper-only answer may demonstrate reasoning but leaves required actual file and process execution pending.

### Exercise A — independent file recovery

Create a new exact ASCII fixture `sample.txt` containing `cat` with no newline in a fresh private directory. Record its actual size, bytes and SHA-256. Copy to the same four-file structure used earlier, ensuring destinations are absent. Verify both copies. Change only `sample-work.txt` to `car` with no newline. Predict whether size and digest change. Detect the mismatch through byte comparison and hash, verify the backup remains known-good, restore to `sample-restored.txt` and prove that its bytes and digest match the original. Document all results including negative comparison and stop criteria. Do not reuse the guided `abc` results.

### Exercise B — diagnose the newline difference

A supplied synthetic record states: file X contains `64 61 74 61`; file Y contains `64 61 74 61 0D 0A`. Both are displayed as `data` in a text editor. Calculate the byte and bit counts and the difference. Predict whether SHA-256 would generally match. Explain what the evidence does and does not establish. Explain which file meets an exact four-byte requirement. No file editing is necessary.

### Exercise C — evidence and provenance

A fictional vendor supplies an executable and a digest in an unauthenticated message. Your locally computed SHA-256 matches the supplied digest. List at least three claims you cannot establish from that match. Identify the trusted evidence needed before considering execution. No download or execution is required. Explain why a digest is not a recovery copy.

### Exercise D — fresh process observation

Run the provided bounded process again, only after the first has finished and normal execution is safe. Use the newly printed PID; do not assume it is the same or different as before. Capture launch identity, one active observation, normal completion and a post-completion observation. Compare the evidence with the earlier run. If the snapshot misses the active period, report it honestly. If live access is unavailable, use this supplied synthetic record instead:

| Time (illustrative) | Evidence |
|---|---|
| 10:00:00 | Fixture prints PID 8123, started |
| 10:00:05 | Same namespace snapshot: PID 8123, python, sleeping |
| 10:00:31 | Fixture prints finished, terminal returns status 0 |
| 10:00:33 | Process query reports no matching PID |
| 10:05:00 | A new process with PID 8123 and a different start time appears |

Explain what can be concluded and why the last row does not justify stopping anything. The supplied record is not your machine's process evidence.

### Exercise E — independently classify functional outcomes

The requirement is stdout `READY` followed by a newline, no application stderr and exit status 0. A supplied case gives four separate runs:

| Run | Stdout | Stderr | Exit status |
|---|---|---|---:|
| R1 | READY | Empty | 0 |
| R2 | WAIT | Empty | 0 |
| R3 | READY | Synthetic error | 3 |
| R4 | Empty | Empty | 0 |

Assume shown stdout values represent complete lines. Classify each against the requirement and explain which evidence is missing if the output came from a different interpreter or directory. Design one additional safe negative test on paper, without writing code or changing the system.

### Exercise F — recovery decision under uncertainty

The supplied baseline digest is A. A current original has digest B; a practice backup has digest A; a restored copy has digest C. The copy tool returned 0. All digests use SHA-256, but file paths and timestamps have not been recorded. List the minimum safe checks before drawing a conclusion. Explain whether restoration can be accepted. Identify which copy must remain untouched and why you must not guess a root cause.

## 12. Practice answer guide — use after attempting

**A.** Exact `cat` has hex bytes `63 61 74`; exact `car` has `63 61 72`. Both sizes are 3 B; one byte differs. Record the actual hashes generated by your tool. The full digest of the restored file should match the baseline of `cat`, and the direct comparison must return equality. Do not use a supplied answer as RUN evidence. To qualify, show the two verified copies before modification, the actual mismatch, unchanged baseline and backup, and the fresh-path restoration. If the editor changed encoding or line endings, record actual bytes and evaluate the exact fixture requirement.

**B.** X is 4 bytes = 32 bits. Y is 6 bytes = 48 bits. The difference is 2 bytes = 16 bits. The suffix `0D 0A` is CRLF, so Y contains two extra bytes; the digests will ordinarily differ. The byte sequence supports the observed newline difference, not who caused it. Only X meets the exact four-byte requirement. A visual match is insufficient.

**C.** Matching the unauthenticated digest alone cannot establish the publisher identity, freedom from malicious behavior, compatibility with your system, authorization to run it, or accuracy of the file's functional behavior. Use an authorized trusted distribution channel and independently authenticated publisher information, with appropriate signature verification and policy checks where available. A digest cannot recreate the arbitrary original bytes. No real execution is needed to demonstrate this reasoning.

**D.** The synthetic record supports a bounded process active at 10:00:05 and normal completion at 10:00:31, with no matching PID at 10:00:33 within the reported namespace. A later different start time indicates another process identity if the records are reliable. PIDs can be reused; the last row is not evidence that the original restarted or permission to terminate anything. For your own observation, distinguish `OBS`/`RUN` from `SUP` and record missing fields explicitly.

**E.** Only R1 meets all stated requirements. R2 and R4 fail the output criterion despite zero status; R3 fails the stderr and status requirements despite correct stdout. Even R1 would need evidence that the intended program, interpreter, environment and scope were used. A safe negative test could be a supplied fixture that prints a wrong value while returning zero; predict the functional failure separately from normal exit.

**F.** The original differs from the recorded baseline and the restored copy does not match the expected digest. Acceptance is blocked. Confirm paths, scope, algorithm, actual successful hash computation, stable file bytes and timestamps; verify the backup against a trusted saved reference without modifying it. Compare backup and restored bytes directly. Preserve all files and do not overwrite the original or backup. If the backup remains independently verified, a fresh-path restoration can be attempted in the authorized sandbox. The evidence does not prove whether a wrong path, copy mistake, changing file or other cause explains the discrepancy. Do not declare a storage fault or malicious activity without evidence.

## 13. Evidence documentation and technical review

### 13.1 Evidence record template

Reuse component 01's evidence classifications: `OBS` directly observed information; `RUN` actual command execution; `SUP` supplied record; `SYN` synthetic scenario; `SIM` simulation; `CALC` arithmetic; `EST` estimate; `EXP` expected result; `REF` specification; `REV` reviewer-supported conclusion. Record the time and timezone, OS/shell and tool versions, host/guest/container scope, command, actual result, units, interpretation and limitations. Redact absolute private paths to aliases while retaining unambiguous relative file names. Do not redact a digest of the synthetic fixture in a way that prevents comparison. Do not hash private files or publish real hashes merely as evidence.

| ID | Type | Time/scope/tool | Procedure and input alias | Actual result/unit/status | Interpretation/limitation | Requirement |
|---|---|---|---|---|---|---|
| E-05-___ | OBS/RUN/etc. | Fill in | Fill in | Fill in | Fill in | Fill in |

### 13.2 File integrity record

| Stage | File alias | Byte count | Full SHA-256 (actual) | Comparison command and status | Baseline relation | Evidence ID |
|---|---|---:|---|---|---|---|
| Baseline | sample.txt | — | — | — | — | — |
| Copy | sample-backup.txt | — | — | — | — | — |
| Copy | sample-work.txt | — | — | — | — | — |
| Modified | sample-work.txt | — | — | — | — | — |
| Recheck | sample.txt | — | — | — | — | — |
| Recheck | sample-backup.txt | — | — | — | — | — |
| Restore | sample-restored.txt | — | — | — | — | — |
| Final recheck | sample.txt / sample-backup.txt (separate entries) | — | — | — | — | — |

Dashes are blank fields to fill, not observations. Include the exact expected byte sequence and actual inspection output. Keep the four actual file names distinct. If using a new input with newline, state the exact baseline and do not falsely claim the three-byte reference matched. A trusted baseline and both direct comparison and digest evidence are required for the restoration claim.

### 13.3 Process and stream record

| Phase | Evidence required |
|---|---|
| Launch | Interpreter identity/version, supplied script name, PID, time, environment |
| Active | Targeted PID query, name, start time if available, state if reported, timestamp |
| Completion | Expected completion message, prompt return, actual exit status |
| After completion | Targeted query outcome and interpretation, including reuse or missing observation |
| Functional tests | Expected and actual stdout, stderr and exit statuses for hello/wrong/failure |
| Stream separation | Actual redirection command, new destination names, log interpretation and status |
| Cleanup | Own fixture no longer executing, no unrelated process touched, files retained safely |

Avoid screenshots of full terminals or task lists containing usernames, machine names, other processes, command arguments, secrets, or private paths. A small redacted text extract is often enough. Preserve raw synthetic records privately and provide minimized copies for review. If no evidence is available, leave the field pending. Distinguish tests performed by the lesson author or reviewer from your own execution.

### 13.4 Write a concise technical report

Use this structure (fill with actual evidence, not invented outcomes):

1. Objective, permission basis and sandbox scope.
2. Expected byte sequence, algorithm and known-good baseline.
3. Copy, mismatch, restore and direct-comparison method.
4. Evidence IDs for the original, backup, working copy and restored file.
5. Own-process launch, active observation and normal termination evidence.
6. Functional and negative-test results, distinguishing status from correctness.
7. Discrepancies, competing explanations, safe checks and conclusions.
8. Safety and cleanup, limitations, pending activities and next actions.

A justified conclusion might be: “Within the authorized synthetic sandbox, evidence E-05-___ supports equality of the restored and original bytes and matching SHA-256 values relative to the recorded baseline. This does not establish storage disaster recovery or metadata equivalence.” Replace the placeholder with real evidence IDs only after the checks. If a result fails, explicitly report the failure. Do not omit it to make the report look successful.

## 14. Mastery verification and remediation

### 14.1 Completion criteria

The following lesson-level checklist operationalizes the roadmap's required learning outcomes. It is formative and does not introduce new official stage scores or replace the proposed project rubric and final assessment gates.

| Capability | Required demonstration |
|---|---|
| Safe scope | Correct fresh directory, authorization, regular files, no links or real data, normal account |
| File identity | Explain relative/absolute paths, format, bytes, metadata and storage allocation distinctions |
| Baseline | Actual full SHA-256, size, exact byte evidence, algorithm and scope |
| Verified copy | Original, backup and working copy initially match; direct comparison and hash |
| Negative integrity check | Change only working copy and demonstrate actual mismatch |
| Recovery | Backup remains trusted; fresh restored file matches baseline and original bytes; original and backup preserved |
| Process lifecycle | Observe own process active and after normal termination with correct identity and scope |
| Program outcome | Explain and demonstrate why wrong output with status 0 fails; observe expected nonzero negative test |
| Streams | Explain stdin/stdout/stderr and actual status; distinguish PowerShell cmdlet versus native status |
| Evidence integrity | Complete records, limitations, private/redacted outputs and no fabricated observations |
| Independent reasoning | New fixture restore plus explanation of untrusted digest/provenance and safe troubleshooting |

Classify each item as demonstrated, pending, or needs revision using evidence IDs. Safety and evidence integrity are mandatory. If required live execution is unavailable, do the conceptual portion and keep execution-dependent items pending; never promote supplied data to actual proof. Independent review is preferable; self-review is provisional. A lesson completion checklist is not a learner score or stage certification.

### 14.2 Oral/closed-notes check

Explain without copying: (1) why `abc` with LF hashes differently, (2) why three local copies do not guarantee disaster recovery, (3) how a trusted reference and direct comparison complement each other, (4) why a PID can be reused, (5) how status and stdout differ, and (6) what to do if your backup no longer matches the baseline. Draw the four-file recovery model and process/stream diagram from memory, then compare with the lesson. Demonstrate the fresh exercise with different content and no step-by-step coaching; approved command help may be consulted for syntax.

### 14.3 Targeted remediation

| Identified gap | Revisit | Fresh evidence required |
|---|---|---|
| Cannot explain different digests for visually identical files | Modules 02, 10; Section 4 | Inspect a different synthetic newline case and explain byte count and result |
| Confuses copy, checksum and backup | Modules 06, 14; Section 5 | Draw a recovery path, then verify a new local restore and state failure-domain limits |
| Wrong path or unsafe command use | Modules 10, 11, 14 | Create a fresh authorized folder and explain location/destination checks before copying |
| Cannot identify process or interprets PID as permanent | Modules 08, 12; Section 6 | New bounded process with active and post-exit evidence |
| Confuses stderr, status and correctness | Modules 11, 12, 18; Section 7 | Repeat a fresh positive/negative fixture and classify all outcomes |
| Missing or unreliable evidence | Module 17 and component 01 | Recollect valid evidence in a fresh run; preserve old attempt and identify limitation |

If a live environment is not available, revisit the approved setup policies from Modules 00 and 18, or use an authorized alternate environment when accessible. Do not bypass controls or require paid hardware. Repeat the failed skill with fresh evidence, not just a corrected report. Do not declare mastery while required evidence remains missing.

## 15. Connection to the remaining capstone

- `06-network-request-and-security-boundary-trace.md` extends your process and file evidence to a bounded localhost request and the distinction between process availability, transport and application responses. Start a listener only under that lesson's safety policy.
- `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` interprets measurements separately from file existence and process state.
- `08-incident-diagnosis-and-recovery-report.md` reuses this safe known-good copy and recovery methodology with a supplied incident case. A successful file restore does not by itself verify performance recovery.
- `09-reproducible-python-workspace-verification.md` applies the same positive/negative program checks to isolated interpreter environments; dependency isolation and reproducibility are addressed there.
- `10-capstone-evidence-portfolio-and-technical-review.md` consolidates the evidence records, including unsuccessful or pending checks.
- `Projects/01-end-to-end-computer-system-investigation.md` and `Projects/02-workstation-incident-simulation-and-recovery.md` require independent application using fresh evidence. Do not count this guided exercise as independent project acceptance.
- Final Stage 0 knowledge and practical assessments require independent demonstration against their stated criteria. Stage 1 is `02-Linux_Fundamentals/`; this investigation prepares for that stage and later formal programming without bypassing prerequisites.

Your next step after reviewing this lesson is to complete its independent exercises and document the evidence. Proceed to the next scheduled file only when authorized and after addressing any prerequisite gap that would make the following network investigation unsafe or incomprehensible.
