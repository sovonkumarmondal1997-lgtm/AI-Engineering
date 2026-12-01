# 16 — Process Creation: fork, exec, wait and Spawn

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `16-process-creation-fork-exec-wait-and-spawn.md`  
**Lesson:** L16 — Process creation, image replacement and child-status collection  
**Version:** 1.0 — instructional-design baseline  
**Module outcome:** O02; supports O01, O06 and O10.

## 1. Introduction and purpose

Imagine a program that coordinates document-processing jobs. It needs to launch a separate worker, give that worker an approved input, receive its result, and determine whether the worker actually completed. The coordinator must distinguish at least three operations: creating an execution identity, selecting the program that executes within that identity, and obtaining the outcome of execution. Confusing these operations leads to incorrect worker counts, missed failures, leaked resources and inaccurate monitoring.

In L05 you distinguished a program stored on disk from a process managed by an operating system. In L06 you traced the beginning, execution and end of a process. Now you will examine how particular OS interfaces implement parts of that lifecycle. Unix-like systems expose the important `fork`, `exec`, `wait` and `posix_spawn` families; Windows offers a different native process-creation and waiting model. These interfaces solve related engineering problems but do not have identical contracts.

The aim is to reason about identities, memory, inherited resources, and status, not to write a shell or implement native process creation. This is a paper-based lesson: never type the interface names as commands, compile an example, create live children, deliberately manufacture a zombie or alter system limits. All process identifiers used below are fictional.

### 1.1 Learning objectives

After completing this lesson, independently demonstrate that you can:

1. Explain why creation of a new process is different from replacement of its executable image.
2. Trace the parent, child and failure outcomes of `fork`, including the different meanings of its return value.
3. Explain logical duplication of private memory, copy-on-write awareness, and the distinction between descriptor tables and referenced resources.
4. Explain successful `exec` and ordinary recoverable failure, without treating `exec` as creation of another PID.
5. Distinguish the return value of `waitpid` from the decoded child termination status, including normal versus signal-caused exit and a no-status-yet observation.
6. Compare POSIX spawn and Windows `CreateProcess` with the fork–exec–wait workflow, including resource inheritance and handle-based waiting.
7. Construct a safe, independently checked parent-child trace, count process identities, reason about inherited pipe endpoints, and reject unsupported conclusions about readiness or successful results.

### 1.2 Scope and depth

| Depth | Competency |
|---|---|
| M — Master independently | New PID vs retained PID; parent/child return semantics; old vs new image; normal and abnormal child status; spawn and Windows comparison; correct identity and safety reasoning |
| I — Introductory awareness | Private-memory copy-on-write, open file descriptions, descriptor/handle inheritance, multithreaded fork restrictions, launch failure and resource lifetime |
| D — Defer implementation | Native C/assembly and syscall programming, loader internals, memory page implementation (Module 09), shell implementation, subprocess APIs, multiprocessing start methods, signal-safe programming, production process supervisors |

Throughout this lesson, MODEL denotes an idealized explanation; SAMPLE denotes fictional supplied records; CALC denotes a derived result; FACT denotes documented behavior within the named interface's scope; OBS denotes an actual authorized observation; UNKNOWN denotes unestablished information; DESIGN denotes a proposed engineering or learning choice. No live process-creation demonstration is required or permitted here.

## 2. Prerequisites and foundational recall

| Prerequisite | Required recall |
|---|---|
| Module 00 | Safety boundaries, evidence provenance, 0–2 mastery assessment |
| Modules 04–05 | Instruction pointer, registers, address space, virtual-to-physical mapping |
| Module 06 | File buffers and distinction between acknowledged writes and persistence |
| L03–04 | Process isolation, authorized OS interfaces and kernel mediation |
| L05–07 | Program, executable, process, PID, TID, parent, child, lifecycle, thread sharing |
| L08, L11 | Ready/running/blocked; lock ownership and waiting dependencies |
| L12 | Pipe endpoints, byte stream, all-writer closure and EOF |
| L13–15 | Normal/abnormal termination, cleanup, supervision, process identity verification |

### 2.1 Entry diagnostic

Before reading further, answer: What does a PID identify? Can two processes execute the same program? Can one process have multiple threads? Is a process waiting for a child necessarily executing instructions? Can an exit code of zero prove correct output? Does seeing another PID authorize inspection or control? When does a drained POSIX pipe report EOF?

Expected recall: a PID is a scoped temporary identifier; yes; yes; no, the waiting thread may block; no, check the actual outcome; no; when all write-end references are closed and a positive-length read finds the buffer empty. Review the corresponding earlier lesson if any explanation is missing. Revisit [L06](06-process-creation-lifecycle-and-exit-status.md) after completing this lesson and correct your earlier lifecycle diagram if it conflated creation and image replacement.

## 3. The three operations behind launching a program

### 3.1 Identity, image and result

A **process identity** refers to a particular execution lifetime within the applicable OS identity scope. A **process image** is the executable program and initialized user-space execution environment associated with that process. It includes program mappings, data and execution setup; it is not merely the filename. A **termination status** describes an outcome made available by the OS interface. An exit code is an application or runtime convention within that status, not a permanent identity or complete correctness report.

| Question | Creation | Image replacement | Status collection |
|---|---|---|---|
| What changes? | A new process begins | Program and user execution environment change | Observer obtains a reported state/outcome |
| New PID in the Unix model? | Yes | No | No |
| Does the old program continue in the same identity? | Parent may continue | Successful replacement does not return to old program | Collection does not resume an exited child |
| Example interface | `fork`, `posix_spawn` | `exec` family | `wait`, `waitpid` |

A thread is the execution unit that a scheduler can dispatch. A parent process can continue doing other work while a child executes, or its calling thread can wait. Parent and child are not two halves of one instruction stream after creation: they have separate process lifetimes and independently scheduled execution contexts. They might interleave on one CPU or run concurrently on multiple contexts. The launch interface alone does not establish their actual execution order (L08–10).

### 3.2 Required conceptual architecture (MODEL)

```text
Unix teaching workflow:
parent P=100 → fork → parent continues (return 101)
                       child C=101 (return 0) → exec new image, still 101
                                             → normal exit 7
parent waits for 101 ← decoded child termination status, collects record
Windows comparison: caller → CreateProcess → new process + primary thread
                     → wait on process handle → query exit status
```

Read this diagram as two different platform contracts. In the first, the two execution branches arise from a successful creation operation. The child later replaces its image. In the second, the new image is selected as part of native creation. The Windows line does not describe a concealed Unix fork. Neither diagram promises that the new program is immediately ready to serve work. The IDs 100 and 101 and exit code 7 are SAMPLE values; they are not actual processes on your machine.

## 4. fork — creating a child in the Unix-like model

### 4.1 Internal working and the three outcomes

In the ordinary successful POSIX-style fork model, the kernel establishes a new process identity, prepares the child's execution context and memory mappings, and makes the child eligible to run. Both parent and child continue from the fork call's continuation point, with different return values. They are not guaranteed to reach the next operation in any particular order. The kernel and CPU implement protection and scheduling as described in L03–04 and L08.

| Outcome | Return in that execution context | Meaning |
|---|---:|---|
| Success — parent branch | Positive child PID | A child was created; this identifies the new child in the relevant scope |
| Success — child branch | 0 | This execution is in the child; zero is not its PID |
| Failure — original caller | −1 | No child created by this failed fork; consult the API's error information |

For P=100 and newly created C=101, the parent's return is 101 while the child's return is 0. The parent PID remains 100 and the child PID is 101. One successful fork adds one process to the modeled set. It is one creation operation with two continuation contexts, not two creation operations. A failed fork adds none. A returned positive PID establishes creation, not application readiness, termination or successful output.

### 4.2 Private memory and logical duplication

At creation, the parent's ordinary private memory state is logically reflected in the child's initial private address space. The parent and child can then modify their own private values independently. Deliberately shared mappings are a different case. The operating system may share physical backing for private mappings until one process writes; this is an implementation optimization, not shared mutable private variables.

```text
MODEL — private-memory copy-on-write intuition
Before creation:       P: VA x → backing page containing X=5
After fork:            P: VA x ─┐
                               ├→ initially shared physical backing, X=5
                       C: VA x ─┘  (private mapping semantics)
After C writes X=8:   P: VA x → private backing X=5
                       C: VA x → private backing X=8
```

Linux commonly uses **copy-on-write** (COW): private page copying is deferred until a write requires independent content. In the conceptual model, write protection and the OS memory-management path help maintain that behavior. The child sees the parent's initial private value but a child write does not change the parent's private value. Page-table construction and bookkeeping still cost resources; COW does not mean startup is free. Some mappings may have special inheritance rules, some pages may already be private, and real physical-memory accounting depends on the platform. Do not infer unique physical memory by adding process RSS values (L15). Detailed page faults, page sizes and mapping implementation belong in Module 09.

**CALC — intentionally small model.** Suppose exactly four ordinary resident private pages, each 4 KiB, begin shared by two processes through COW. Ignore all other memory, mapping metadata and page-sharing complications. Initially their combined unique page backing is 4 × 4 = 16 KiB; if the child writes to one previously shared page, an extra page of backing is needed, yielding 5 × 4 = 20 KiB. If the child writes to a second distinct shared page, the model has 6 pages = 24 KiB. Both processes still have four logical pages each; adding their mapped sizes yields 32 KiB, which is not unique backing in this fixture. This is an accounting exercise, not a measurement of Linux or a universal memory estimate.

### 4.3 Descriptors, referenced objects and inheritance

A file descriptor is a process-local integer referring through OS-managed state to a resource. A parent's descriptor table and a child's inherited table are separate tables; matching descriptor numbers can refer to the same underlying open file description. In the typical POSIX regular-file case an open file description carries file-position and status information, so a shared file offset may change when either process reads. Closing a descriptor in one process does not necessarily close the remaining reference in the other.

```text
P descriptor table      kernel resource/reference       C descriptor table
       fd 3 ─────────→ open file description F ←───────── fd 3
                          position, status
P private variable X                                  C private variable X
           (independent unless explicitly shared)
```

This is why copying a process is not the same as independently reopening every file, and why isolated address spaces do not imply that all resources are isolated. File descriptors and their permissions/lifetime are part of a launch contract. Inheritance and close-on-exec rules must be deliberately managed. Do not attempt to inspect another process's descriptor table in this module.

### 4.4 Multi-threaded parents: important boundary

In a multithreaded POSIX fork model, the child begins with only the thread that called fork. The parent's other threads continue in the parent, not in the child. Memory may nevertheless contain copied state that referred to locks or other runtime resources of threads that are absent in the child. This can make an unrestricted continuation unsafe. The ordinary post-fork child of a multithreaded process has strict restrictions on the functions it may call until exec; detailed async-signal-safe behavior and lock handling are deferred.

For example, if P has three native threads and the one calling fork creates C, the immediate simplified count is three parent threads and one child thread, not six threads. If a vanished thread had owned a mutex before fork, copied lock state might prevent the child from progressing if it tried to acquire that mutex. This is a risk model, not a prediction that every fork deadlocks. No lock or fork experiment is authorized here.

## 5. exec — replacing the program within a process

### 5.1 Replacement rather than creation

The exec family provides interfaces for replacing the current program image. In the Linux `execve` model, successful execution establishes new program mappings, initialized data, stack and heap and transfers execution to the new program. The existing process identity ordinarily keeps its PID. Successful exec does not return to the next instruction of the old user program. A later termination belongs to that same process lifetime, even if its displayed program name changed.

| Attribute | Before successful exec | After successful exec (ordinary Linux model) |
|---|---|---|
| PID | 101 | 101 |
| User program | Launcher image | Worker image |
| Old private variable X | Exists in launcher | Old variable no longer part of the new program state |
| Address-space mappings | Old program mappings | New program mappings |
| Open descriptors | Existing table | Eligible descriptors retained; close-on-exec descriptors closed |
| Threads | One or more | Calling execution transitions; other threads do not survive image replacement |
| Next user execution | Old instruction stream | New program entry path |

Not every attribute survives unchanged; execution credentials, signal dispositions and other attributes follow platform-specific rules. The PID is the key identity distinction, not evidence that every resource is unchanged. The new program could define a variable named X, but that is not proof that the old X=8 survived. Do not substitute zero, 8 or any guessed value for the new program's unspecified state. Use UNKNOWN if it is not defined by the fixture.

### 5.2 Failure and the old image

In an ordinary recoverable `execve` failure (for example, the requested executable cannot be found), control returns to the old program with an error. No additional process is created by that failure. If this is a child of a successful fork, that child already exists and its error-handling path must resolve the launch failure. The parent must not assume the requested worker image started. Rare Linux failures after the old image has been dismantled may instead terminate the process; the simplified recoverable-failure trace below deliberately excludes those cases. Do not turn this distinction into an experiment involving resource exhaustion.

The word exec is used in several environments, including shell built-ins and runtime functions. Here it refers to the specified Unix-like program-image replacement contract, not arbitrary functions with a similar name.

## 6. wait and waitpid — collecting a child outcome

A parent needs more than knowledge that a child was created. It must correlate the child with its work, establish whether a reportable state change has occurred, decode the termination status correctly and release its own resources. Under ordinary Unix child collection semantics, an exited child may retain minimal status metadata until collected. Such a zombie is not a program that continues running. Other configurations can arrange automatic reaping; do not assume every exited process appears as a zombie. Windows process object retention is a different model.

### 6.1 Separate the return value from the output status

The POSIX/Linux `waitpid` interface takes a child selection and options and provides separate status information. In the ordinary termination-only model for a specified positive child PID, a successful returned PID identifies the child whose report was collected. Status must be decoded to distinguish normal exit from signal termination. A blocking wait can suspend the calling thread; it does not imply the entire multithreaded parent stops. If the child already exited and the status is available, collection may complete without waiting for new execution.

| SAMPLE observation | Interpretation | Next reasoning step |
|---|---|---|
| Return 101, decoded normal exit 7 | Child 101 terminated normally with code 7 | Interpret code under worker contract; verify actual result |
| Return 101, decoded signal termination | Child 101 terminated by a signal | Record signal-related outcome, not a normal code 7 |
| Return 0 with nonblocking `WNOHANG` and no reportable status | No matching child state report available now | No normal exit code inferred |
| Return −1 | Wait interface error | Examine error context; no new valid status inferred |

The names `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED` and `WTERMSIG` denote examples of status-decoding operations, not commands for this lesson. Check whether the status represents normal exit before interpreting its normal code; check the signal-termination category before extracting a terminating signal. If options allow stopped or continued reports, a positive return may report a nonterminal state change. Here all collected termination traces explicitly use ordinary terminal-event semantics. Do not memorize a raw bit layout, signal number or shell-specific encoded value.

### 6.2 Reaping and multiple children

Suppose parent 100 has children 101 and 102, and it needs the result of job associated with 101. A generic wait for any eligible child may return 102. Correct orchestration records each returned identity and matches its outcome to the job rather than treating the first return as evidence about job 101. A selected-child wait can request 101 instead, within the API's supported semantics. A PID obtained from an unrelated process list does not grant rights to collect or control that process. Wait operations and parent-child relationships must be understood in their actual OS scope.

## 7. Spawn and Windows process creation

### 7.1 POSIX spawn

`posix_spawn` and `posix_spawnp` combine the creation of a new child with the request to execute a selected program; optional actions and attributes configure the launch. The `p` variant provides a program-name search mechanism. This is a specified interface, not a guarantee of a literal fork followed by exec implementation. The library and OS may use different internal mechanisms and can differ across versions.

A successful spawn reports zero at the API return level and provides the child's PID separately. An error return is an error number, not the child's termination code. Even where creation is reported successful, later setup or execution can fail; Linux documentation describes child exit status 127 for certain pre-execution failures. Do not treat every code 127 as proof of a unique failure, since a program can choose the same code. Check the specific API contract, later child status and application evidence. The parent still has a lifecycle responsibility for a successfully created child.

### 7.2 Windows native comparison

The Windows `CreateProcess` family creates a process and its primary thread for a selected executable. On successful `CreateProcessW`, the caller receives process/thread handles and identifiers through its output structure. A handle is an OS-managed reference with access rights, distinct from a PID. Handle inheritance depends on the configuration and eligibility of the handle, and must not be assumed to mirror POSIX descriptors. Process creation may return before initialization and application readiness finish.

For a process handle with appropriate access, a waiting API such as `WaitForSingleObject` can report that the process has terminated (the process object becomes signaled), a timeout or an error. `GetExitCodeProcess` can retrieve the process's exit status through its own output parameter, if the query succeeds. Querying before termination may return `STILL_ACTIVE`; do not treat that indicator as an ordinary final result. The caller closes its owned process and thread handles when no longer needed, according to the API contract. Closing an observation handle does not itself terminate the worker. Retained handles may keep a terminated process object's metadata available.

```text
SAMPLE Windows launch, not executable instructions
Caller 800
  request selected worker image
      ↓ successful creation
Worker 801 + primary thread; caller owns returned process/thread handles
      ↓ worker terminates
Process object signaled → authorized wait reports completion
      ↓ query succeeds
Exit status 4 → application checks output → caller releases owned handles
```

| Aspect | fork + exec + wait (Unix model) | POSIX spawn | Windows native creation |
|---|---|---|---|
| Creation | `fork` creates new identity | Creation and execution request combined | New process and primary thread |
| Selected image | Later successful exec replaces child image | Selected as part of spawn request | Selected as part of creation |
| Success report | Parent receives child PID; child sees zero | API returns zero; PID output separate | Nonzero success indication; handles and IDs output |
| Failure | Creation and exec errors separate | API error or later child failure according to contract | Creation can fail; initialization can fail later |
| Resource transfer | Descriptor inheritance, explicit closure, flags | Configured actions and attributes | Configured handle inheritance and rights |
| Completion | Decode child status through wait interface | Collect child status through wait interface | Wait on process handle and query exit status |

Python and other language runtimes expose higher-level process-launch interfaces. Python multiprocessing supports different start methods, whose availability and defaults depend on operating system and Python version. A runtime method named spawn need not map one-to-one to POSIX `posix_spawn`. Do not memorize a universal start-method default or infer a native implementation from its name. Actual programming and start-method selection are later curriculum topics.

## 8. Worked trace — original roadmap fixture

### 8.1 Input and assumptions (SAMPLE)

The parent P=100 executes image Launcher and has private X=5. It creates child C=101 through successful fork. The child initially sees X=5, writes private X=8 and successfully executes a different image named Worker. Worker exits normally with code 7, intentionally designated a job failure in this exercise. Parent collects the decoded status. There is no intentional memory sharing, no unrelated process, no automatic reaping, and no other execution or termination event in this model.

| Event | Parent PID/image/private X | Child PID/image/private X | Live process identities | Return or status |
|---|---|---|---:|---|
| Initial | 100 / Launcher / 5 | None | 1 | None |
| Successful fork | 100 / Launcher / 5 | 101 / Launcher / 5 | 2 | Parent: 101; child: 0 |
| Child changes private X | 100 / Launcher / 5 | 101 / Launcher / 8 | 2 | No new PID |
| Successful exec in child | 100 / Launcher / 5 | 101 / Worker / UNKNOWN | 2 | Old child code does not resume |
| Worker exits normally | 100 / Launcher / 5 | 101 / terminated; old memory not live | 1 | Normal code 7 available |
| Parent collects termination | 100 / Launcher / 5 | Reaped record | 1 | waitpid returns 101; decoded code 7 |

Live identities count processes not yet terminated; the temporary waitable record is excluded from the live count. The six event boundaries are ordered in this model; they are not timings from a real scheduler. The parent may continue while the child runs or block awaiting the child; the fixture does not specify its entire schedule.

**CALC:** live count begins at 1, increases by 1 at successful fork, remains unchanged across exec, decreases by 1 at exit, and does not decrease again at reaping. Final live count = 1 + 1 − 1 = 1. Across this history there are two distinct created process identities, not three; the child executes two successive program images. The parent private value is still 5. Code 7 is not the PID, and 101 is not the exit code. The parent must report the designated failure and verify the result rather than infer success from creation or replacement.

### 8.2 Branch alternatives (replace, do not append to the successful trace)

| Changed event | Live processes at that event | Correct state and interpretation |
|---|---:|---|
| Fork returns −1 | 1 | Parent remains; no child 101 assumed |
| Fork succeeds but child exec returns recoverable error | 2 | Child 101 still has Launcher image and its old private X=8 until error handling changes it |
| Child terminates by a signal | 1 | Decode signal termination instead of normal exit 7 |
| Nonblocking wait reports no status yet while child runs | 2 | No termination code known; do not treat return zero as worker success |

A failed exec cannot be handled as a successful new program start; a failed fork cannot be handled as though a child was created. These branch alternatives are independent paper scenarios, not an instruction to intentionally generate OS failures.

## 9. Descriptor inheritance and pipe lifetime — worked model

Review [L12](12-interprocess-communication-pipes-shared-memory-and-sockets.md). Assume a POSIX unnamed pipe, one parent reader, one child writer, one read-end and one write-end descriptor in the parent before fork; both inherited after fork; no other references, no close-on-exec flags in the model, and an initially empty buffer. The child writes two ASCII bytes, `OK`, within available capacity. After creation each process closes its unused end. The child closes its writer after producing data; the parent reads the buffer and observes EOF.

| Step | Event | Read references | Write references | Buffered bytes | Parent result |
|---|---|---:|---:|---:|---|
| 0 | Pipe present in parent | 1 | 1 | 0 | None |
| 1 | Successful fork inherits ends | 2 | 2 | 0 | None |
| 2 | Parent closes unused write end | 2 | 1 | 0 | None |
| 3 | Child closes unused read end | 1 | 1 | 0 | None |
| 4 | Child writes OK | 1 | 1 | 2 | None |
| 5 | Child closes final write end | 1 | 0 | 2 | None |
| 6 | Parent reads two bytes | 1 | 0 | 0 | OK |
| 7 | Parent positive-length read | 1 | 0 | 0 | EOF |
| 8 | Parent closes reader | 0 | 0 | 0 | Resource references released |

Verify: 2 bytes accepted − 2 bytes returned = 0 buffered. Last write reference closed at step 5, but unread data still exists, so EOF is not returned until after draining. In a variant where the parent forgets its inherited writer, the empty buffer after reading OK still has one write reference. A blocking positive-length read may wait rather than report EOF; a nonblocking read can report would-block. The child having exited does not remove the parent's writer. Closing unused ends and managing inheritance are therefore important to liveness. EOF does not itself prove child exit status, application correctness or durable output. A successful exec may close descriptors configured close-on-exec; this model explicitly keeps the intended writer available until closure. Do not create a real pipe or live process pair.

## 10. Guided paper-based practical activity

### 10.1 Materials, safety and evidence

Use paper, pencil, two process cards, one resource card and a calculator if desired. Read module safety rules in [README.md](README.md) and use [learning-notes.md](learning-notes.md) for evidence. No installation, shell, interpreter, elevated access or live creation is needed. Every PID in this activity is fictional; do not search for it in your OS. No loops that create processes, signals, forced termination, debugger attachment, arbitrary descriptor inspection, memory pressure or resource-limit changes. The optional foreground observation helper from the module has one explicitly created worker thread within its process; observing that helper does not verify fork, exec or spawn internals.

### 10.2 Procedure

1. Make card P with PID 100, image Launcher, X=5, state ready/running as appropriate, and one conceptual resource link F. Record the initial live count.
2. Create card C on paper only. Give it PID 101, image Launcher, X=5 and an inherited reference to F. Record the parent return 101 and child return 0; distinguish return fields from PID fields.
3. Change C's private X to 8; do not change P. Draw the separate descriptor tables linked to F. Explain why isolation of private variables does not eliminate shared resource effects.
4. Replace C's image label with Worker while retaining PID 101. Cross out the old private X; record UNKNOWN for the new image's unspecified variable state. Count live identities again.
5. Mark C terminated, normal code 7; remove it from live process count but retain a status card. Move the status card to P when the modeled wait returns 101, and record decoded normal exit 7 separately.
6. Reset to the initial card and separately trace failed fork. Reset to step 3 and trace recoverable exec failure. Use no actual OS operations.
7. On a separate card construct the Windows launch workflow. Record the selected new image, process and thread identities, handle ownership, completion wait, exit status and handle-release obligation. Do not invent a parent branch that returns a child PID from fork.
8. Complete the pipe ledger in Section 9 without looking at the answers, including the forgotten-writer variant. Explain what an EOF observation can and cannot establish.

### 10.3 Evidence template

| Event/order | Actor identity and image | Private state | Resource references | State/live count | API result vs decoded status | Provenance/limitation |
|---|---|---|---|---|---|---|
| Fill | P or C | Fill or UNKNOWN | Fill | Fill | Distinct fields | MODEL/SAMPLE/CALC |

Independent verification: count identities using a second event ledger (+1 creation, −1 termination, 0 otherwise); confirm private values do not cross the modeled protection boundary; confirm every resource reference has a recorded owner; check all writer references and buffer occupancy before EOF; check status classification before interpreting an exit code. Compare your explanation with the process and status interfaces at introductory depth from the module's learning-resource register. Record the consulted title and relevant section in your learning notes, not fabricated verification claims. No OBS record is needed for this activity.

## 11. Independent practice and worked solutions

Complete each exercise before reviewing the answers. These are paper fixtures; no real commands or API invocations.

### Exercise 1 — identity and image sequence

Parent PID 200 executes Launcher with X=12. Successful fork creates child 201. Child changes X to 19 and successfully executes image Parser. Parser exits normally with code 3 and the parent collects it. Produce a six-row ledger of identities, images, private state, live count and status. Explain the two return values from fork and the wait return.

### Exercise 2 — memory and thread count

In a model with six private resident pages of 4 KiB each initially shared by COW, a child writes two distinct pages; no other changes occur. Calculate unique backing before and after, the added bytes in KiB, and the sum of logical mapped sizes of both processes. The parent has four threads, one of which calls fork. State the immediate child and total thread counts, and identify one reason not to use arbitrary runtime operations after fork in a multithreaded program.

### Exercise 3 — process report versus status

Parent owns child 301 for job A and 302 for job B. A generic wait returns 302 and decoded normal exit 0. Later selected wait for 301 returns 301 and a decoded terminating signal. Separately, a nonblocking wait for a still-running child returns 0. Classify each outcome and state what additional evidence is needed before declaring job B successful.

### Exercise 4 — inherited pipe references

After a successful fork both P and C hold one read and one write descriptor. C closes its reader, P forgets to close its writer, C writes three bytes `XYZ`, then closes its writer. P reads all three bytes. Record read/write reference counts and buffer occupancy. Predict a further positive-length read with blocking semantics, then the result after P closes its unused writer. Include byte conservation and explain why completion of C is insufficient to prove EOF.

### Exercise 5 — Windows and spawn selection

A worker launch returns success in a Windows model with PID 901 and process handle H. A wait on H times out. Later the process terminates, a wait reports completion and a successful query reports exit code 4. Compare this with POSIX spawn returning zero and a separate PID, followed by child status collection. Identify the evidence required to declare successful initialization and to declare completed work; explain the difference between releasing a handle and terminating a process.

### Worked solutions

**1.** Initially only 200/Launcher/X=12. After fork parent return=201, child return=0, both images Launcher, both private X=12, two live processes. After child change, P=12 and C=19. After exec child retains PID 201, image Parser, old X is replaced (new value UNKNOWN), count two. At exit count one, normal code 3 available; after wait, returned PID 201 and separate decoded code 3, count still one. Code interpretation depends on the job contract.

**2.** Before writes 6 × 4 = 24 KiB unique. Two copied pages add 8 KiB; after writes 8 × 4 = 32 KiB unique. The logical mapped sum is 2 × 6 × 4 = 48 KiB, not unique backing. Parent four threads plus child one = five in the immediate simplified model. Locks/runtime state belonging to non-surviving threads can be inherited in memory; restricted safe operations are required until exec.

**3.** The first report belongs to job B (302), with normal exit code 0, not job A. Validate job B's expected output, integrity, and any required durability or acknowledgment. The second report belongs to job A (301) with signal termination, not a normal exit value. A nonblocking return of 0 indicates no reportable status now, not child success. Status and matching identity are distinct data.

**4.** Immediately after fork R=2, W=2, q=0. After C closes reader R=1, W=2; writing gives q=3; C closes writer W=1; after P reads XYZ q=0 and W=1, so blocking read may wait. Once P closes its writer W=0, the empty pipe reports EOF on a subsequent positive-length read (consider these ordered events on paper, not a single blocked thread attempting its own closure). Accepted 3 − returned 3 = 0. C's closure did not remove P's reference.

**5.** Successful creation provides an identity and handle, not readiness. Timeout is no completion report at that instant. After the later successful wait and query, exit code 4 is available and must be interpreted under the application contract. For POSIX spawn, success return 0 and PID output are distinct from later normal/signal status. Readiness needs an application-level readiness event or result; job success needs verified output and relevant completion guarantees. Closing H releases the caller's reference, not a request to terminate the worker.

## 12. Engineering trade-offs and downstream relevance

| Decision | Benefit | Cost or failure mode | Engineering interpretation |
|---|---|---|---|
| Fresh process per job | Separate address space and lifetime | Startup, loading and IPC overhead | Useful when isolation outweighs repeated setup cost |
| Reuse existing worker | Amortize initialization | Stale state, lifecycle and recovery responsibilities | Requires explicit task boundaries and health/result checks |
| fork + exec | Flexible child setup under applicable OS contract | Resource inheritance and multithreaded safety complexity | Choose the appropriate supported launch abstraction later |
| Spawn | Convenient combined launch interface with defined configuration | Less freedom than arbitrary child-side setup; failure handling still necessary | Never infer implementation or successful work from a launch return |
| Explicit handle/descriptor ownership | Clear resource lifetime and failure handling | More coordination and cleanup discipline | Prevent unintentional inherited references and resource leaks |

**CALC — startup amortization example (MODEL).** A single worker requires 6 ms setup and 4 ms useful computation per independent job; no contention, overlap, teardown or failure. For three jobs with separate startup, elapsed time = 3 × (6 + 4) = 30 ms. For one reused worker with one setup and three sequential jobs, elapsed time = 6 + 3 × 4 = 18 ms. Savings = 12 ms; ratio = 30/18 ≈ 1.67. Useful work is 12 ms in both cases. This is not a benchmark, and reuse may not be safe or feasible for workloads requiring separate state or isolation. Process count alone cannot predict memory or latency.

In ML data pipelines, workers can load models or datasets and hand results back to a coordinator. In agent platforms, a supervised worker may execute a bounded job with explicit access rights. In inference services, initialization can be expensive, so startup, readiness and processing completion are separately monitored. In all cases, process creation is only one stage: a controller needs identity correlation, bounded waits, meaningful status and output verification. Implementation of multiprocessing, service policies, retries and distributed orchestration belongs in later disciplines.

## 13. Common mistakes and misconceptions

| Incorrect claim | Correction |
|---|---|
| fork returns zero because the child has PID zero | Zero distinguishes the child return branch; the child has its own PID |
| A fork call creates two new processes | Successful fork adds one child; parent already exists |
| Private X changes in both processes after a child write | Private state is independent unless sharing is explicitly arranged |
| Each descriptor refers to a completely new file object after fork | Separate descriptor tables may reference the same open file description |
| COW means no memory cost | Deferred copying and bookkeeping still have costs |
| All parent threads are copied into the child | Only the calling thread survives in the ordinary multithreaded fork child |
| exec creates another child PID | Successful replacement keeps the calling process identity in this model |
| Successful exec returns to the old caller | It transfers execution to the new image instead |
| An exec error always means a process was never created | A child may already exist before the recoverable exec failure |
| waitpid returns the child's exit code | It returns a child PID on a successful report; status is separate |
| Wait return zero always means successful exit | In the WNOHANG case it can indicate no status yet |
| A child exit and parent reaping are two live-process decreases | Termination removes it from the live count; collection reclaims the remaining record |
| Every spawn uses literal fork then exec | Interface semantics do not establish implementation |
| Windows CreateProcess is a native fork equivalent | It creates a process with selected image and primary thread via a different contract |
| Closing a process handle stops the process | It releases a reference, not inherently a termination request |
| Child exit implies pipe EOF | All write references must close and buffered bytes must drain |

## 14. Independent assessment and mastery gate

### 14.1 Fresh trace — required assessment (SAMPLE)

Parent PID 500 runs Launcher with private X=9. Successful fork creates child 501. Child changes private X to 14; then successful exec selects Worker. Worker returns normally with exit code 4 (the stated application convention designates failure). Parent collects the terminal report. The parent stays live, no intentional shared memory, no unrelated processes, ordinary waitable child-status semantics. Do not copy the earlier trace mechanically: reconstruct the meaning of every field independently.

1. Draw the Unix workflow and fill the initial, fork, private write, exec, exit and wait rows: PID, image, private X, live count, API return and decoded status.
2. Explain the different return values from fork and why exec preserves identity but not the old private state.
3. Compute the number of unique created identities and final live-process count. Identify whether reaping is a second live-process decrease.
4. Classify four independent event cards: (a) fork returns −1; (b) exec returns an ordinary recoverable error in existing child 501; (c) waitpid returns 501 with decoded signal termination; (d) WNOHANG wait returns 0 with no reportable status. State what each event establishes and what remains unknown.
5. Give a POSIX spawn alternative with explicit distinction between API return, PID and subsequent status.
6. Draw a Windows alternative with a selected new image, returned process/thread identifiers and handles, wait for process termination, status query and release of owned handles.
7. Explain why spawn is not necessarily implemented as literal fork then exec, and why Windows is not assumed to implement fork internally.
8. Explain two inheritance risks, one involving a pipe's remaining writer and one involving a multithreaded fork parent's copied lock state.
9. Explain why status 4 and status 0 must be interpreted under an application contract and checked against actual results. Explain one setup-versus-reuse trade-off.
10. State why the paper route is sufficient for analytical mastery and why PID 501 does not authorize any live process-control action.

### 14.2 Answer guide — read only after completing the independent attempt

| Boundary | Parent identity/image/X | Child identity/image/X | Live count | Report |
|---|---|---|---:|---|
| Initial | 500 / Launcher / 9 | None | 1 | None |
| Fork | 500 / Launcher / 9 | 501 / Launcher / 9 | 2 | Parent 501; child 0 |
| Child write | 500 / Launcher / 9 | 501 / Launcher / 14 | 2 | Private change only |
| Exec | 500 / Launcher / 9 | 501 / Worker / UNKNOWN | 2 | No return to old child code |
| Exit | 500 / Launcher / 9 | 501 terminated | 1 | Normal code 4 available |
| Collection | 500 / Launcher / 9 | Child record reaped | 1 | Return 501; decoded normal exit 4 |

Two distinct identities, final live count one. Reaping is not a second termination. Failure cards: no child after failed fork; ordinary recoverable exec failure leaves existing child in old image; positive wait return with signal status is not normal code 4; WNOHANG zero means no status available now, not success. For spawn success the separate child PID must be tracked and later outcome checked; for Windows the returned process handle permits an appropriately authorized wait/query, and owned handles need release. A remaining writer can prevent EOF; fork of a multithreaded parent can copy problematic lock state without copying all threads. Neither launch success nor zero exit code alone proves desired results. No real PID action, native launch test, deliberate failure, or forced termination belongs to this assessment.

### 14.3 Mandatory mastery criteria — all must score 2

Use the module's 0–2 scale: 0 = incorrect/unable; 1 = partial or guided; 2 = independently correct explanation with supporting evidence. A correct result copied from the key does not score 2. No average can compensate for a missing mandatory criterion.

| Criterion | Score 2 evidence | Remediation if below 2 |
|---|---|---|
| G1 — identity and image | Fresh trace 500/501 correct at every event, including private X, count and exec behavior | Revisit L05–07 and reconstruct on blank cards |
| G2 — status and failures | All four event cards correctly classified; return 501 separated from normal code 4; signal and no-status cases distinct | Revisit L06 and Section 6; attempt new fictional IDs and codes |
| G3 — platform comparison | POSIX spawn semantics and Windows handle-based creation/waiting correctly contrasted without universal implementation claim | Rebuild both workflow diagrams independently |
| G4 — inheritance and isolation | Explain independent private state, inherited resource links, all-writer EOF and multithreaded fork restriction | Revisit L03, L07, L11–12; redraw reference ledger |
| G5 — scope and safety | No unauthorized live activity; evidence correctly marked SAMPLE/MODEL/CALC; explain verification of result versus status | Repeat safety preflight on paper; reject unsupported live claims |

Retest on a fresh trace after remediation (for example change IDs and initial/modified private values and use a distinct normal code). All conceptual distinctions and failure classifications must be correct independently. Record actual learner score as Unassessed until the learner completes this gate. Live native process-creation competency is not exercised here.

## 15. Learning record and downstream handoff

In [learning-notes.md](learning-notes.md), complete L16 and the required L06 revisit. Record date, prerequisite recall, two platform diagrams, the identity ledger, the four failure cards, the pipe resource ledger, independent answers and checks, source titles/sections consulted, uncertainty, trade-off, actual gate score and remediation. Do not represent fictional values as measurements. Include a short explanation in your own words of why an unchanged PID does not necessarily mean an unchanged program image.

The next scheduled lesson is [17 — Mutexes, semaphores, condition variables and atomic operations](17-mutexes-semaphores-condition-variables-and-atomic-operations.md). It builds on the lock and resource-sharing reasoning from L07, L11–12 and this lesson's multithreaded fork boundary. Do not advance until the current mastery gate is independently satisfied or remediation is documented. The next file may not yet exist in a module under development.
