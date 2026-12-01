# 13 — Signals and Graceful Termination

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `13-signals-and-graceful-termination.md`  
**Lesson:** L13 — Event notification, cooperative shutdown and verified outcomes  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O06; supports O02, O05 and O10.

## 1. Introduction and purpose

Imagine a worker processing two documents. You want it to stop. One document is nearly complete; the other has not been safely committed. If the worker disappears immediately, an incomplete result might look like a valid result to another application. If it never stops accepting work, it might never finish shutting down. A reliable system needs a way to request termination, coordinate outstanding work, release resources and determine what actually happened.

A **signal**, in a Unix-like operating system context, is a notification of an event delivered to a process or thread under OS rules. Some signals are used to request termination; others report events or change execution state. **Graceful termination** is a cooperative shutdown process in which software has an opportunity to bring work and resources to a consistent state before exiting. Receiving a signal does not by itself make termination graceful.

This lesson builds on process identity and lifecycle (L05–06), thread resource ownership (L07), blocked versus runnable execution (L08), synchronization (L11), and IPC endpoint lifetime (L12). It connects those concepts to application reliability. We study process-control mechanisms conceptually, not system administration.

### 1.1 Learning objectives

By the end of this lesson, independently demonstrate that you can:

1. Explain event notification, signal generation, pending state, delivery, disposition and the role of a handler in the Linux/POSIX-like model.
2. Distinguish SIGINT, SIGTERM and SIGKILL, including why a request does not guarantee immediate termination or cleanup; recognize SIGSTOP as a stop rather than an exit.
3. Compare a cooperative shutdown request, normal completion, abnormal termination and forced termination without equating Unix signals with Windows controls.
4. Construct a shutdown sequence covering admission, completion or cancellation, cleanup and independently checked outcome.
5. Calculate request-to-exit latency, stage durations and status-collection lag using explicitly specified event timestamps.
6. Explain why exit status, resource reclamation, result correctness and durable storage are separate forms of evidence.
7. Complete the paper model or optional approved observation with safe identification, bounded activity, honest evidence and independent verification.

### 1.2 Depth and boundaries

| Depth | Required competence |
|---|---|
| M — Master independently | Cooperative versus forced termination, cleanup sequence, identity and authorization, exit/status/result distinctions, latency calculations and safe evidence |
| I — Introductory awareness | Unix-like signal names, masks and dispositions, process/thread delivery, Windows console/window/service alternatives, bounded drain and recovery |
| D — Defer implementation | Native signal handlers and async-signal-safe operations, signal masks/APIs in code, service manager configuration, production termination policies, Kubernetes lifecycle and distributed recovery |

Paper and a calculator are sufficient. No signal-sending commands, new interpreter installation, debugging, process suspension, arbitrary PID control, service manipulation, or forced termination is required or permitted as a learning activity. Optional live observation follows only the exact approved helper or own empty GUI application route in section 9. All diagrams below are simplified MODEL representations. Fictional input records are SAMPLE; derived values are CALC; only your own permitted dated observations are OBS. Missing information is UNKNOWN, not zero or success.

## 2. Prerequisites and recall

| Prerequisite | Recall |
|---|---|
| Module 00 | Safe lab, evidence labels, mastery scale, permission and stop rules |
| Module 04 | CPU execution context and exceptions/interrupts at introductory depth |
| Module 06 | Buffered I/O, completion versus durable persistence |
| L03–04 | Kernel protection, OS authorization, system calls and return values |
| L05–06 | PID reuse, parent-child lifecycle, normal and abnormal exit status |
| L07–08 | Thread resources, scheduling, runnable and blocked states |
| L11–12 | Critical sections, lock ownership, pipes, shared memory and socket lifetime |

Before reading further, answer: (1) Does knowing a PID grant control? (2) Does a waiting thread necessarily execute on a CPU? (3) Does normal exit code zero prove a correct output? (4) Does a successful buffered write guarantee persistence? (5) When can a POSIX-style pipe return EOF? (6) Why can closing a GUI window differ from process exit?

**Recall key:** No; a blocked thread waits for an event; zero is a convention, not an output validation; buffering can precede durability; a positive-length pipe read returns EOF after all write references close and the buffer drains; and a process may manage several windows, remain in the background, or share a pre-existing instance. Review [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md), [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md), [11-race-conditions-locks-and-deadlock-intuition.md](11-race-conditions-locks-and-deadlock-intuition.md) and [12-interprocess-communication-pipes-shared-memory-and-sockets.md](12-interprocess-communication-pipes-shared-memory-and-sockets.md) if any answer is unclear.

## 3. From events to signals

### 3.1 Notification is not completion

A process normally executes instructions while its threads are scheduled, waits when events are unavailable, and eventually exits. The OS needs to notify programs of certain events without requiring every program to continually ask whether they have occurred. A signal is one such notification mechanism in Unix-like systems. Signals can arise from terminal actions, hardware-related faults mediated by the OS, timer or child-state events, and authorized requests by other processes. The source, target and meaning depend on the signal and environment. A hardware interrupt and a process signal are not interchangeable: an interrupt is a hardware/processor event mechanism, while a signal is an OS-level notification abstraction.

| Term | Meaning at this level |
|---|---|
| Generation | An event or request causes the OS to record a signal for an appropriate target |
| Pending | A generated signal has not yet been delivered or otherwise dealt with |
| Delivery | The OS makes the signal take effect according to the target and applicable rules |
| Disposition | The configured action for a signal: default, ignore, or catch where allowed |
| Handler | Application-defined action associated with a catchable signal; runtime and native restrictions apply |
| Mask | Per-thread set of signals currently blocked from delivery to that thread, where blocking is supported |
| Exit status | Termination information interpreted under the relevant process API or shell convention |

A process-directed signal and a thread-directed signal are distinct. In a typical Linux native-thread process, dispositions are process-wide, while masks are per-thread. A process-directed signal may be delivered to an eligible thread; a thread-directed signal targets a particular thread. Do not assume a specific receiving thread just from the PID. A runtime may impose a different handler-execution abstraction above the OS. For example, Python handles its Python-level signal callbacks in the main thread of the main interpreter.

### 3.2 Simplified delivery and action model

```text
 event or authorized request
             |
             v
      OS signal mechanism
      target / access rules
             |
             v
       generated signal
             |
      pending if applicable
             |
      eligible delivery
             |
             v
        disposition
       /      |       \
  default    ignore    handler (if allowed)
       |                |
  action defined       app may request cooperative work stop
  by signal            (not proof of cleanup or exit)
```

The diagram is a teaching model, not an implementation of a kernel signal queue. A blocked signal can remain pending until eligible; an ignored signal need not follow a pending-then-delivery sequence. Some signal actions are not configurable. Delivery need not occur at the same instant as generation, and thread scheduling, target state and masks can affect behavior. Standard Linux signals do not generally queue multiple pending instances of the same signal as independent messages. Real-time signal behavior is different; detailed queuing is deferred. Use an explicit IPC or application protocol for reliable payloads and acknowledgments, rather than treating standard signals as a message stream.

### 3.3 The named signals you must recognize

The following table describes common Linux/POSIX-like semantics; it is not a universal Windows table. Do not memorize numeric signal values or use these names as terminal commands in this module.

| Signal | Typical meaning | Linux default action | Can be caught, blocked or ignored? |
|---|---|---|---|
| SIGINT | Interrupt request, commonly associated with terminal interrupt action | Terminate | Yes, subject to normal rules |
| SIGTERM | Termination request commonly used for cooperative shutdown | Terminate | Yes, subject to normal rules |
| SIGKILL | Uncatchable forced termination | Terminate | No |
| SIGSTOP | Uncatchable stop of execution | Stop, not exit | No |

SIGINT and SIGTERM are catchable, but the default terminating action does not promise application-defined cleanup. A program may establish a suitable handler and arrange for ordinary application code to stop admission, finish or cancel work, and clean up. A program may also ignore or temporarily block a catchable signal, or encounter a condition that delays response. SIGKILL removes the opportunity to catch that signal for cooperative cleanup. It does not promise that every kernel operation completes instantly. SIGSTOP suspends execution under the stated Linux model; a stopped process is not necessarily terminated. Do not attempt either operation to learn the distinction.

### 3.4 Identity, rights and result are distinct

Suppose your notebook contains a PID from yesterday. It could now identify a different process, or the process could be absent. Even if the PID remains valid, authority to control a process is governed by OS access rules and the environment's policy. Even an authorized request is not proof that a stop was recognized or completed. The following questions belong to separate stages of evidence:

| Question | Evidence needed |
|---|---|
| Is this the intended process? | Current scope, ownership, start identity and approved context |
| Am I allowed to act? | Explicit authorization and permitted procedure |
| Was a request made? | Actual request record, if available |
| Was it recognized? | Application acknowledgment or equivalent evidence |
| Did cleanup happen? | Relevant application cleanup records and resource-specific checks |
| Did it exit? | Confirmed termination through the applicable mechanism |
| Was its work successful? | Decoded status plus result verification under the application contract |

A request accepted by an OS interface proves only what that interface promises. It is not a blanket guarantee about application behavior. In this module a PID is recorded privately for identity, never used as a target for a stop command.

## 4. Platform distinctions

| Environment | Notification/control examples | Interpretation |
|---|---|---|
| Linux and other POSIX-like systems | Named process/thread signals, terminal interrupt | Dispositions, masks, delivery and wait status depend on API and OS |
| Windows console programs | Console control events such as Ctrl+C | Windows console dispatch and program/runtime handling, not a universal POSIX signal model |
| Windows GUI programs | Normal window-close or application Quit request | May close a window without ending the entire process |
| Windows services | Service control requests through the service management mechanism | Service-specific accepted controls and status; not a request to experiment on services |
| Windows forced process termination | TerminateProcess API (awareness only) | Unconditional process termination request, no ordinary cooperative cleanup guarantee; completion may be asynchronous |
| macOS desktop applications | Normal Quit; Unix-like signal facilities where applicable | GUI action and native signal semantics are different interfaces |

On a typical Unix-like terminal configured for interrupt processing, Ctrl+C can cause SIGINT to be generated for the foreground process group. That scope matters: even a foreground terminal may contain more than one participating process. Only use the approved single foreground helper route with no pipeline or extra learner-launched child processes, and only when its ownership and terminal context are clear. In Windows a console control event can be processed by Windows/runtime-specific handlers. Python's usual SIGINT translation to `KeyboardInterrupt` is a runtime behavior; do not assume every application responds the same way. Never use an unrelated terminal or a global process list as a target.

Do not confuse normal GUI closing with a verified signal, or a returned shell prompt with verification of persistent application results. Do not interpret a Windows exit value as a Unix raw wait status. Revisit L06 for status-decoding rules.

## 5. Graceful termination: what actually needs to happen

### 5.1 Original module shutdown model

```text
request stop → application recognizes request → stops accepting new work
              → completes/cancels bounded work → releases owned resources
              → reports exit → supervisor/parent checks exit and actual result
if no response: stop experiment, document and seek authorized help
```

The arrows are conceptual dependencies. The exact order of individual cleanup operations depends on the application's protocol and resource ownership. A shutdown request can be sent through an application interface as well as a suitable signal. Application code must actually cooperate for the modeled cleanup to happen.

### 5.2 Four core shutdown steps

1. **Stop admitting new work.** Establish the point after which new requests are rejected, deferred or assigned elsewhere. Otherwise work may arrive faster than it can finish.
2. **Resolve outstanding work.** Finish what can be completed within the contract, or cancel it at a safe boundary and record what remains incomplete. A cancellation request alone is not a cancellation confirmation.
3. **Release owned resources.** Coordinate threads, finish required output handling, close owned communication endpoints, and release resources in a safe dependency order. Respect shared ownership; closing one reference may not close all references.
4. **Report and verify the outcome.** Record a meaningful status, confirm exit and verify output or cancellation evidence. A parent or supervisor can collect status, but the application result must be checked separately.

A handler is not a license to perform all of these operations directly inside a native signal handler. Native handlers have restrictions on permitted operations and reentrancy; unsafe handler code can introduce deadlock or corrupted state. At this stage, treat notification as triggering an application-controlled shutdown path. Implementation of signal-safe handlers is deferred.

### 5.3 Lifecycle versus work status

```text
Process lifecycle: running/waiting ---> termination ---> exit recorded
Work lifecycle:    admitted ---> pending ---> completed OR safely cancelled
Resource state:    owned ---> release requested ---> release verified (where observable)
Result state:      unverified ---> checked correct / invalid / unknown
```

The tracks are related but not interchangeable. For example, a process may exit while a remote request remains in an unknown state. The OS reclaims process-owned resources according to its rules, but that does not mean every business-level operation was finalized, every shared resource was deleted, or every buffered result was durable. From L12, a pipe reader may still drain buffered data after the final writer closes. A different process might retain a write-end reference. From module 06, completing a write can mean buffering rather than persistent storage. A lock or resource that other participants depend on requires appropriate recovery semantics; do not assume forced exit repairs every invariant.

| Evidence | What it supports | What it does not prove alone |
|---|---|---|
| Stop acknowledgment | Application recognized the request | Work resolved or process exited |
| Cleanup message | Reported completion of a named cleanup step | Every resource was safely released |
| Child termination record | Child ended, with decoded status if available | Correct business output or durable storage |
| Verified output/checkpoint | Specific result or checkpoint meets its checks | Unrelated requests completed |
| No row in a refreshed monitor | Target no longer visible in that view | Exact exit status, cause or successful cleanup |

### 5.4 Cooperative and forced termination compared

| Aspect | Cooperative shutdown | Forced termination |
|---|---|---|
| Control | Application recognizes stop or finishes normally | OS forces execution to end under applicable rules |
| Outstanding work | May drain or safely cancel according to protocol | May be interrupted in an inconsistent state |
| Cleanup | Opportunity to execute intended cleanup | Ordinary application cleanup may be skipped |
| Latency | Depends on workload, waits and cooperation | May be quicker, but not a guaranteed fixed duration |
| Evidence | Check acknowledgment, cleanup, exit and result | Check termination and separately assess/recover state |
| Learning scope | Paper or approved bounded helper/normal GUI close | Conceptual only; no actual forced stop |

In production, administrators sometimes use forced termination under a separately authorized runbook. That is outside this lesson. If a learning activity fails to respond, stop sampling, use the supplied trace and seek authorized support; do not escalate.

## 6. Mathematical foundations: measuring shutdown latency

Use elapsed timestamps on the same time basis and the same process identity. For a model, seconds (s) and milliseconds (ms) are explicit; 1 s = 1000 ms. For live timing, use a known elapsed-time clock or an accurately identified timestamp interval; do not mix unrelated clocks, calendar timestamps and CPU-time counters.

| Symbol | Meaning |
|---|---|
| t_req | Time the stop request is made |
| t_ack | Time the application recognizes the request, if known |
| t_res | Time outstanding work is resolved, if known |
| t_clean | Time the required cleanup finishes, if known |
| t_exit | Time termination completes |
| t_collect | Time the parent/supervisor collects termination status, if known |

For the sequential successful teaching model:

```text
L_stop = t_exit - t_req                 request-to-exit latency
L_ack = t_ack - t_req                   recognition delay
L_collect = t_collect - t_exit          collection lag
L_report = t_collect - t_req           request-to-collection interval
```

If all six events are known and ordered, the stop latency is the sum of consecutive stage durations between request and exit:

```text
L_stop = (t_ack - t_req) + (t_res - t_ack)
       + (t_clean - t_res) + (t_exit - t_clean)
```

These differences telescope to `t_exit - t_req`. For overlapping cleanup work, do not add all component durations as if they were sequential; elapsed latency still uses the two endpoints. If recognition, exit or collection is missing, mark the corresponding interval UNKNOWN. A last-seen-running timestamp and first-seen-absent timestamp can at best bound an exit under reliable identity/visibility assumptions; monitor absence alone is not precise termination time. CPU time is not shutdown elapsed time: waiting for an I/O event may increase elapsed time without consuming CPU continuously.

### 6.1 Work conservation model

For a fixed set of admitted jobs with no new admission after the stop boundary, use a disjoint ledger:

```text
N = completed + safely_cancelled + unresolved
```

All counts are nonnegative integers. The categories refer to verified job state in the model, not guesses from a process disappearing. A job with cancellation requested but no confirmation belongs to unresolved until the cancellation contract is verified. A successful process exit need not mean all admitted work completed: a protocol may treat safe cancellation as a valid stop outcome.

## 7. Worked examples — original roadmap scenario and G fixture

### 7.1 Two pending tasks: cooperative stop (MODEL)

The original scenario has two pending tasks. At 4 s the worker recognizes a cooperative request and stops admitting new work; it completes one task at 5 s, safely cancels the other at 6 s, closes its resources and reports exit at 7 s. For this illustrative calculation the reported exit and cleanup endpoint coincide. No collection time or numeric exit code is specified; neither should be invented.

| Time (s) | Event | Completed | Safely cancelled | Unresolved |
|---:|---|---:|---:|---:|
| 4 | Stop request; admission closed | 0 | 0 | 2 |
| 5 | First task completed | 1 | 0 | 1 |
| 6 | Second task safely cancelled | 1 | 1 | 0 |
| 7 | Resources closed; exit reported | 1 | 1 | 0 |

```text
4 s          5 s            6 s            7 s
|------------|--------------|--------------|
stop         complete       safe cancel    cleanup + exit
             task 1         task 2
```

Calculate: `L_stop = 7 - 4 = 3 s = 3000 ms`. The three consecutive stage durations are 1 s, 1 s and 1 s, whose sum is 3 s. Each ledger row satisfies `2 = completed + safely_cancelled + unresolved`. At 6 s no work remains unresolved in this model; the process has not yet completed cleanup and exit. At 7 s the resource-closure event is given by the scenario, not inferred from the exit code. Status-collection lag is UNKNOWN. A forced stop at 4 s could interrupt both tasks and lose buffered output; no actual experiment is required or allowed.

### 7.2 Guided case G — original lifecycle subset (SAMPLE)

The following preserves the source roadmap's G lifecycle event values. The fictional Linux-style process `G-worker`, PID 4100, PPID 4000, start identity `G0`, is launched by its parent in the scenario. The raw IDs below are fictional. These are not actual host records.

| Event | Timestamp (s) | Status or meaning |
|---|---:|---|
| Launch | -2 | Original sample identity starts |
| First snapshot | 0 | Selected process observed |
| Second snapshot | 3 | Selected process observed |
| Third snapshot | 6 | Selected process observed |
| Stop requested | 7 | Request made, mechanism not specified |
| Cleanup complete and normal exit | 8 | Normal exit code 0 in this scenario |
| Parent collects status | 8.1 | Collection of normal child status |

Step 1: lifetime from launch to exit = `8 - (-2) = 10 s`. Step 2: request-to-exit = `8 - 7 = 1 s`. Step 3: exit-to-collection lag = `8.1 - 8 = 0.1 s = 100 ms`. Step 4: request-to-collection = `8.1 - 7 = 1.1 s`; independently check `1 + 0.1 = 1.1`. Step 5: distinguish the normal-exit indication from code 0. The sample explicitly states cleanup completed, but gives no business-result or durability proof, and does not identify SIGINT or SIGTERM as the actual request.

**Known fixture boundary:** L06 identified that G's first cumulative CPU counter of 10 CPU-s at t=0 cannot fit its specified two-second lifetime and four logical contexts if the counter starts at launch (upper bound 8 CPU-s). Preserve that original discrepancy; this lesson uses only the lifecycle timestamps/status and does not infer lifetime CPU utilization or change the source values.

### 7.3 Exit cause and application outcome (SAMPLE)

| Scenario | Recorded termination | Application interpretation |
|---|---|---|
| Child exits normally with code 7 | Normal exit; code 7 | Failure if contract defines 7 as failure; not a signal number |
| Child exits normally with code 0; output invalid | Normal exit; code 0 | Application outcome failed the output check |
| Child terminated by SIGTERM default action | Signal-caused termination in Unix wait semantics | No cooperative cleanup evidence from termination alone |
| Approved helper catches interruption and exits via code 2 | Normal exit with helper-defined code 2 if cleanup path completed | Interruption handled; check worker cleanup message; not proof of signal-caused termination |
| GUI window disappears | Window no longer visible | Process exit/status/cleanup may be UNKNOWN |

In a Unix-like parent wait interface, decode the termination category before interpreting the exit code. A shell may encode signal-caused termination differently from the underlying wait record. Windows exit-value conventions are application/API specific. Do not infer a signal name by reading a numeric code without the documented context.

## 8. Guided paper-based practical activity

### 8.1 Tools and safety

Use paper or a local note, pencil and optional calculator. No commands or signals are needed. Create six cards labelled Request, Recognition, Admission closed, Work resolved, Cleanup, Exit, plus a separate Collection card if the scenario specifies it. Recognition and admission can share a timestamp; do not assume they always do. Draw a resource card for an owned endpoint and one for a shared resource with another reference.

### 8.2 Steps

1. Reconstruct the 4–7 s original scenario without looking at the worked ledger. Put the two task cards in the unresolved column at t=4. Move each only when its outcome is supplied.
2. At t=6 verify completed + cancelled = 2; distinguish that from the t=7 resource cleanup. Add the exit card only at t=7. Do not invent collection or exit code.
3. Draw a hypothetical forced-stop branch at t=4 using an UNKNOWN outcome label for incomplete work. Do not represent immediate cancellation confirmation, flushed storage or cleanup by default.
4. Change the cancellation completion to 6.5 s and final exit to 8 s, holding request at 4 s. Calculate new latency and compare it with the original.
5. Construct G's lifecycle event line; calculate lifetime, stop latency, collection lag and request-to-collection interval. Explain why the earlier CPU-counter inconsistency does not invalidate these specific timestamp differences.
6. On a separate sheet, draw the Linux signal disposition choices and the Windows console/GUI/service alternatives. State why pressing Ctrl+C in an unrelated terminal is not an approved action. Explain why SIGSTOP is not exit.

**Check after your attempt:** variant latency = 8 - 4 = 4 s; increase = 4 - 3 = 1 s. Completion and safe cancellation must still be separately evidenced. G values are 10 s, 1 s, 0.1 s and 1.1 s. A forced stop has no automatic verified work outcome. No live observations are implied by these results.

## 9. Optional safe observation — no live test required

Choose one route: SAMPLE (mandatory analytical work; sufficient for the lesson), normal closure of a disposable own GUI application, or the exact prewritten bounded helper in the supplied module roadmap §5.3. The helper and optional execution conditions are also explained in [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md). No new required curriculum file is introduced. If you lack the approved source, trusted interpreter or familiarity with the terminal, select SAMPLE; do not write replacement code or install tools.

### 9.1 Preflight (all seven required before live work)

| Check | Requirement |
|---|---|
| Authorization | Existing approved device/VM and permitted learner activity |
| Environment | Know native/guest OS, tool/version and trusted existing interpreter if used |
| Data | Only new disposable learner-owned sample; no important unsaved work or unrelated applications |
| Identity and cleanup | Know the sample's current identity and normal closure/auto-exit route |
| Operation | Read-only monitor or explicitly approved helper, not arbitrary control |
| Bounds | Understand fixed workload, one foreground helper, observation limits and stop conditions |
| Evidence | Plan redaction; no usernames, full paths, credentials, unrelated process rows or full desktop capture |

If any check fails, use SAMPLE. If the system is unusually loaded, restricted, overheating, unfamiliar or unresponsive, do not begin a live run. No administrator access, no service changes, no priority changes, no tracing, no new packages, no broad process groups and no forced termination.

### 9.2 Normal completion and optional interruption

The approved `os08_observe.py` helper uses one explicitly created worker thread, no child-process launches, no external network or file data I/O beyond interpreter loading, one fixed sum of 20,000 integers, and five samples nominally 3 s apart. The worker has an 18-second wait timeout; the final join has a one-second timeout. The ordinary duration is about 12 s, but OS scheduling and runtime initialization may vary. These are procedural bounds, not enforced OS quotas. Use the original source unchanged.

If already comfortable with the approved terminal and file location, use only the one command appropriate to your trusted local interpreter and OS:

| Platform | Optional command |
|---|---|
| Windows with trusted Python launcher | `py -3 -I -S os08_observe.py` |
| Windows with known local Python | `python -I -S os08_observe.py` |
| Linux/macOS with trusted Python | `python3 -I -S os08_observe.py` |

These commands start the single reviewed local helper in the foreground. `-I` enables interpreter isolated mode, `-S` skips site initialization; neither gives complete OS sandboxing. Do not use an unknown executable alias or modify the helper. This is not a shell/programming prerequisite. No pipeline, additional launched child process or unrelated foreground work. Keep the terminal focused on the sample; confirm the printed PID and its start identity. Do not type a signal-sending command or target the PID through a monitor.

First run: let the helper finish normally. Record actual messages, timestamps if available, and exit status if you can obtain it correctly. On an optional second run only, after cool-down and a new identity check, a single Ctrl+C in the sample's own foreground terminal after the first sample line and before normal auto-exit is permitted by the roadmap. Do not do this merely to manufacture a nonzero exit code. If interruption occurs inside the protected loop and the runtime translates it to `KeyboardInterrupt`, the supplied helper requests worker stop, joins it with a timeout and reports cleanup. It normally exits with 0; a caught interruption sets code 2; a still-alive worker after the join sets code 3. An interruption outside the protected loop or differing console semantics can yield another outcome. Never infer code 2 just because Ctrl+C was pressed.

If using an appropriate POSIX shell, `echo $?` immediately after the foreground command returns displays the shell's status for that command. In PowerShell, `$LASTEXITCODE` immediately after the native command returns provides its exit value. They read existing shell information; do not run them in the wrong shell, after intervening commands, or if unfamiliar. A normal GUI close does not provide these statuses. Use UNKNOWN if unavailable. The optional helper code itself is supplied in the roadmap; this lesson does not add or alter it.

Observe at most three to five snapshots, nominally 3 s apart, at most 30 s per run and at most two live runs per activity. Do not repeatedly rerun to make output match the example. No actual latency estimate from the sample-loop timestamps unless request and exit times were measured on a compatible time basis. The helper's wall samples are not exact exit timestamps. `worker_alive=False` confirms that particular worker is no longer alive at that check, not every external resource or business result. The helper is not a production shutdown implementation.

### 9.3 GUI-only alternative and stop rules

If you prefer a GUI, open a new empty disposable application window with no existing important data and use its ordinary Close or Quit action. If the application reuses an existing important process, avoid interacting with it beyond your disposable window; choose SAMPLE if identity is uncertain. Use only a permitted read-only monitoring view for your sample if available. A window disappearance is not proof of a delivered signal, numeric status or process termination. Record exactly what was visible, and do not use Task Manager End task, Force Quit, service controls or any arbitrary PID operation.

Stop sampling on unexpected process/thread growth, identity change, sustained unusual resource use, missing exit, unrelated window, unresponsive environment or elapsed 30 s. Allow the approved helper to auto-exit, or use only the one permitted interruption if the conditions above are satisfied. If the helper or app is unresponsive, do not escalate, repeat interruption, elevate privileges or reboot critical systems. Close the monitor normally if possible, document the problem and seek authorized support. Remove only your known disposable files through ordinary file-manager actions if desired. Retain redacted evidence. Use SAMPLE for the assessment.

### 9.4 Evidence template

| Field | Learner entry |
|---|---|
| Date / run ID / route | Fill in; SAMPLE or OBS separate |
| Platform, tool and version, host/guest context | Fill or UNKNOWN |
| Authorization and sample identity | Own current sample alias, start identity if available; redact PID outside private notes |
| Preflight, limits and normal cleanup route | Record pass/fail; choose SAMPLE if fail |
| Predicted behavior | MODEL, explicitly conditional |
| Raw request/ack/cleanup/exit/collection observations | Actual timestamps/labels and provenance, or UNKNOWN |
| Decoded status / actual cleanup message | Actual recorded value or UNKNOWN; no guessed outcome |
| Calculation | CALC, inputs from same identity/time basis, units and independent check |
| Result/cancellation and durability evidence | Verified specific result, not implied by exit; UNKNOWN as appropriate |
| Limitations / cleanup / safety | What ended, what remains unknown, any stop condition; no escalation |
| Self-score and remediation | Unassessed until independently demonstrated |

Keep model and observed data separate. For paper-only work, record live competency as not exercised. A source register entry records the documentation section used to interpret the relevant platform semantics. Do not copy expected helper output into an OBS record. No screenshots of unrelated process lists are needed.

## 10. Independent practice and worked solutions

Complete the following without the solutions. These are additional MODEL/SAMPLE exercises, not observed process data.

### Exercise 1 — Signal classification

For each event, state whether it is a catchable interrupt request, catchable termination request, uncatchable forced termination, or uncatchable suspension in the Linux model: SIGINT, SIGTERM, SIGKILL, SIGSTOP. Explain which can lead to cooperative cleanup and why none by itself proves cleanup. Compare a Windows GUI Quit request with those names.

### Exercise 2 — Sequential shutdown ledger

A sample has 4 admitted jobs. Stop requested at 10.0 s; acknowledged and admission closed at 10.2 s; two jobs completed at 11.0 s; one safely cancelled at 12.0 s; remaining job safely cancelled at 12.5 s; cleanup completed at 13.0 s; exit at 13.2 s; status collected at 13.5 s. No new admission. Compute recognition delay, stop latency, collection lag, request-to-collection interval and the job ledger at each outcome event. Confirm that sequential stage durations sum to stop latency.

### Exercise 3 — Incomplete evidence

A monitor shows a sample at 20 s and does not show it at 23 s. The learner reports a request at 19 s but has no acknowledgment, verified exit event, cleanup or status. What can be concluded? Under what additional identity and visibility assumptions could a bound be stated? Should the learner repeat a stop request to obtain certainty?

### Exercise 4 — Endpoint and persistence

A worker sends two result bytes into a POSIX-style pipe, closes one write reference and exits normally with code 0. Another process retains a write reference. The consumer has read one byte. Explain whether EOF is established, whether the remaining byte can still be read, and whether correct/durable application output is established. State which evidence is needed next; do not interact with live processes.

### Exercise 5 — Application design reasoning

A hypothetical inference worker has two requests in progress and a queue of pending work. One request is safe to finish; the other cannot be verified after a disconnect. Sketch a four-stage graceful shutdown. Explain why a retry could duplicate work, why a deadline is useful but not a success guarantee, and why the worker must report unresolved rather than successful completion if the protocol lacks verification. Distinguish operating-system cleanup from application recovery.

### Solutions — consult only after attempting

**1.** SIGINT interrupt; SIGTERM termination request; both catchable under normal Linux rules. SIGKILL is forced termination and SIGSTOP is suspension; neither is catchable, blockable or ignorable. Cooperative handling of catchable requests can lead to cleanup; the signal alone does not establish it. Windows GUI Quit is an application/window mechanism, not proof of a Unix signal.

**2.** Recognition = 10.2 - 10.0 = 0.2 s. Stop latency = 13.2 - 10.0 = 3.2 s. Collection lag = 13.5 - 13.2 = 0.3 s. Request-to-collection = 3.5 s = 3.2 + 0.3. Stage sum: 0.2 + (12.5 - 10.2) + (13.0 - 12.5) + (13.2 - 13.0) = 0.2 + 2.3 + 0.5 + 0.2 = 3.2 s. Work ledger:

| Time (s) | Completed | Safely cancelled | Unresolved | Total |
|---:|---:|---:|---:|---:|
| 10.2 | 0 | 0 | 4 | 4 |
| 11.0 | 2 | 0 | 2 | 4 |
| 12.0 | 2 | 1 | 1 | 4 |
| 12.5 | 2 | 2 | 0 | 4 |

**3.** Only the request report and view snapshots are established; exact exit, cleanup and status remain UNKNOWN. If same target was certainly running/retained at the first instant, the view was reliable and disappearance can be verified to imply termination rather than filtering/identity loss, the exit can be bounded by the observation interval (20,23] s if it was known alive at 20; request-to-exit would then be in (1,4] s. Without those assumptions, no valid bound follows. Do not repeat or escalate; use the sample route.

**4.** One byte remains buffered, and may be drained. EOF is not established after draining as long as another write reference is open; a subsequent positive-length read may block or report temporary unavailability according to interface mode. The worker's status does not prove complete application output or persistence. Verify framing, output correctness, required durable commit and the agreed endpoint lifetime.

**5.** Stop new admission; complete safe work and cancel or explicitly mark unresolved others; release owned resources in protocol order; report/verify result and exit. Retry may duplicate an operation if remote completion is ambiguous. A deadline bounds the intended protocol's waiting policy, not correctness or actual OS latency. Recovery requires separately checked state and potentially idempotent operation design; implementation is deferred.

## 11. Engineering applications, trade-offs and downstream relevance

A server may need to stop accepting requests while allowing in-flight requests to finish. A data pipeline may checkpoint a verified offset before exiting. An ML training job may need to write and verify a checkpoint, while an inference worker may need to distinguish completed responses from partially streamed responses. An agent may need to record which external actions committed and which remain uncertain, rather than repeat a side effect automatically. The OS provides mechanisms for notification, execution and resource lifetime; these application invariants require a protocol above the OS.

| Trade-off | Benefit | Limitation or risk |
|---|---|---|
| Drain outstanding work | Reduces incomplete results | Longer shutdown and resource holding |
| Safe cancellation | Can limit wait and free capacity | Needs explicit cancellation semantics and consistency checks |
| Deadline policy | Provides predictable operational intent | Actual response depends on cooperation and external dependencies |
| Checkpoint/result validation | Enables trustworthy restart and outcome | Adds storage, time and verification overhead |
| Recovery/idempotency | Reduces duplicate external effects | Requires application-specific design; not supplied by a signal |
| Forced termination (awareness) | May resolve an unresponsive process under authorized runbook | Can skip cleanup, lose work, require recovery; outside lab scope |

Cost is also affected: a slow drain can keep compute resources allocated longer, while premature shutdown can waste previously completed work or trigger repeated inference calls. Optimize only after correctness, security and evidence requirements are satisfied. Do not measure or tune such systems in this module. L14 introduces supervised services and background jobs; actual service policies, orchestration and Kubernetes shutdown are deferred to later disciplines. L16 revisits creation and wait mechanisms; L17 develops synchronization primitives. Module 09 develops memory management; module 10 files and durability-related interfaces; module 11 shell usage; module 13 network fundamentals; module 17 performance measurement. Python programming and later Backend, DevOps, MLOps, Generative AI and Agentic AI engineering develop implementation and production recovery.

## 12. Common mistakes and misconceptions

| Incorrect assumption | Correct interpretation |
|---|---|
| A signal is an arbitrary data message | Standard signal notification does not provide a reliable application payload queue |
| SIGTERM guarantees graceful termination | Application cooperation and verified cleanup are required |
| SIGINT always kills the process | Catchable signal or runtime-specific interrupt handling may follow another path |
| SIGKILL can be caught to save files | It cannot be caught, blocked or ignored in Linux |
| SIGSTOP means process exited | It stops execution; exit is a separate state |
| Signal delivery is instantaneous | Pending state, masks, scheduling and target behavior matter |
| Signal accepted means target exited | Request acceptance, delivery, acknowledgment and completion differ |
| PID or parent ID gives permission | Identity and authority must both be established |
| Ctrl+C is universally safe | Terminal scope and runtime behavior vary; only the approved own helper is allowed |
| Window disappearance proves code 0 | Window visibility, process exit and status are different evidence |
| OS resource reclamation proves data committed | Application result, shared resources and durability require separate checks |
| Code 0 means all business work completed | Code interpretation is application-specific; validate the result |
| Every shutdown duration is CPU time | Elapsed time includes waits and may differ from CPU time |
| More signals fix a failed learning experiment | Stop sampling, document uncertainty and seek authorized support; never escalate |

## 13. Independent assessment and mastery gate

### 13.1 Fresh closed-notes assessment

Use this independent SAMPLE fixture: worker alias F is an authorized fictional process. It has three admitted jobs; no additional admissions after recognition. Request t=2.4 s; recognition/admission closure t=2.6 s; job A completed t=3.1 s; job B safely cancelled t=4.0 s; job C completed t=4.4 s; cleanup t=4.8 s; normal exit t=5.0 s, code 0; parent collects t=5.2 s. Application output validation and persistence evidence are not given.

1. Explain generation, pending state, delivery, disposition and handler. Explain why an accepted request is not a completion record.
2. Distinguish SIGINT, SIGTERM and SIGKILL, including default Linux behavior and catchability; explain SIGSTOP separately. Do not provide executable signal commands.
3. Compare Linux terminal interrupt, Windows console control and normal GUI close. Explain why a Windows service control request is a different interface and is not an approved lab action.
4. Draw a labelled four-step graceful shutdown with process and work state, direction of control and status verification; explain what can go wrong under forced termination.
5. Build the F job-state ledger and verify conservation at each change. Identify when work becomes fully resolved versus when the process exits.
6. Calculate recognition delay, stop latency, collection lag, request-to-collection interval and sum of sequential stage durations. State all units and assumptions.
7. Decode the F status category and code; explain why code 0 and reported cleanup do not establish durable output or verified business results.
8. An old PID happens to match a current process with a different start identity. Explain whether it identifies F and whether a PID alone authorizes action. State what to do when the approved helper is unresponsive.
9. Explain one case where an IPC resource remains usable after one process exits and one situation where a stop deadline is useful but not a guarantee.
10. Submit the SAMPLE ledger and calculation, or the SAMPLE ledger plus a separate approved normal-completion observation. Include source/section record, date, evidence ID, identity, cleanup, limitation and remediation. Record live observation as not exercised if using only SAMPLE. No interruption is required.

### 13.2 Assessment key — consult after independent attempt

1. Generation records an event/request; pending means not yet delivered/dealt with; delivery applies OS rules; disposition specifies default/ignore/catch when supported; handler is an application action subject to restrictions. Acceptance is not exit evidence. 2. SIGINT interrupt and SIGTERM termination request, both catchable, default termination; SIGKILL uncatchable forced termination; SIGSTOP uncatchable suspension not exit. 3. The terminal/OS and runtime affect notification; Windows console events, GUI close and service controls have distinct contracts; do not control services. 4. Stop admission; resolve work; release owned resources; report and verify exit/result. Forced termination can skip ordinary cleanup. 5. Correct F ledger:

| Time (s) | Completed | Safely cancelled | Unresolved | Total |
|---:|---:|---:|---:|---:|
| 2.6 | 0 | 0 | 3 | 3 |
| 3.1 | 1 | 0 | 2 | 3 |
| 4.0 | 1 | 1 | 1 | 3 |
| 4.4 | 2 | 1 | 0 | 3 |

Work is resolved at 4.4 s; cleanup is at 4.8 s and exit at 5.0 s. 6. Recognition 2.6 - 2.4 = 0.2 s; stop latency 5.0 - 2.4 = 2.6 s; collection lag 5.2 - 5.0 = 0.2 s; request-to-collection 5.2 - 2.4 = 2.8 s. Stage sum = 0.2 + (4.4 - 2.6) + (4.8 - 4.4) + (5.0 - 4.8) = 0.2 + 1.8 + 0.4 + 0.2 = 2.6 s. 7. Normal exit, code 0; reported cleanup given; output and durability UNKNOWN. 8. Different start identity invalidates stale identification; authorization separate; stop observing and seek authorized support, no escalation. 9. Pipe buffered bytes may remain or other endpoints can still be open; a deadline constrains policy but cannot guarantee actual completion. 10. Evidence must be reproducible, labeled, redacted and honest; no simulated data in OBS.

### 13.3 Mandatory mastery criteria

Score 0 = unable/incorrect; 1 = guided/partial; 2 = independently correct with evidence. All five gates must score 2; no averaging. Safety and evidence integrity are vetoes.

| Gate | Score 2 requires | Remediation |
|---|---|---|
| L13-M1 — Notification and platforms | Correctly distinguish SIGINT/SIGTERM/SIGKILL, default versus handler, pending versus delivery and SIGSTOP; correctly qualify Windows alternatives | Review sections 3–4; classify fresh examples |
| L13-M2 — Shutdown protocol | Independently draw and explain the four cleanup stages, compare normal/cooperative/forced stop and separate application result and persistence | Review section 5, redraw with a new worker |
| L13-M3 — Quantitative reasoning | Correct F event sequence, conservation ledger, stop/recognition/collection calculations and independent stage-sum check | Review sections 6–8; retest with new timestamps |
| L13-M4 — Status and ownership | Distinguish normal/abnormal status, no code-0 guarantee, no stale-PID control, no inference from window visibility or request acceptance | Review L05–06 and sections 3, 7, 9 |
| L13-M5 — Safe evidence | Complete independent SAMPLE interpretation or approved normal completion plus SAMPLE; preflight/limits and cleanup if live; honest evidence and uncertainty; no escalation | Redo evidence audit on paper; no unauthorized action |

If you saw the key before solving, use different ordered timestamps and job counts, check conservation and stage sum independently, and retest. If live observation is unavailable, analytical mastery remains possible through SAMPLE; record the live skill as not exercised. Never perform a forced stop to pass the gate. Safety/evidence violations require remediation before another permitted activity. Do not claim learner mastery from reading the lesson or receiving a model answer.

## 14. Learning records and downstream handoff

In [learning-notes.md](learning-notes.md), enter the date and L13 path, prerequisite recall, your own definitions, a labelled shutdown diagram, one independently checked calculation, evidence label and ID, source/section used, platform assumptions, misconception, trade-off, limitation, score and remediation. Record actual learner evidence only when collected. Keep the model inputs, computations, corrections and optional observations distinct. The module's original G fixture limitation remains unchanged; do not correct the source roadmap or previous files without authorization. Later use [practice-questions.md](practice-questions.md), the lab and project to integrate the evidence; this individual lesson is not proof of project or module acceptance.

**Next scheduled lesson:** [14-services-daemons-and-background-jobs.md](14-services-daemons-and-background-jobs.md). The stop request, process exit and outcome distinctions become prerequisites for service supervision. Module navigation remains in [README.md](README.md). Do not advance without the independent L13 mastery gate and explicit instruction for the next file.
