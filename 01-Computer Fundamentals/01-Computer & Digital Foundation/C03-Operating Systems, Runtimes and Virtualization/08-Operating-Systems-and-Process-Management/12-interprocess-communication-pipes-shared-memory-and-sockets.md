# 12 — Interprocess Communication: Pipes, Shared Memory, and Sockets

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `12-interprocess-communication-pipes-shared-memory-and-sockets.md`  
**Lesson:** L12 — Protected communication, data transfer and coordination  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O06; supports O05, O08 and O10.

## 1. Introduction and purpose

Imagine an application that accepts a document, a separate worker that extracts information from it, and a third process that displays the result. Each has its own execution environment. They must exchange the document or a reference to it, coordinate when the result is ready, and communicate whether the work succeeded. Giving every process unrestricted access to every other process's memory would undermine isolation. Instead, the operating system provides controlled communication mechanisms.

**Interprocess communication (IPC)** is the set of mechanisms through which separate processes exchange information or coordinate activities. A channel may transfer bytes, expose a deliberately shared region of memory, or offer communication endpoints. Permission to use a channel is not permission to access all the other process's private resources. Communication also does not automatically establish synchronization, correctness, durability or trust.

In L03 you learned why process protection exists. L07 showed which resources are shared by threads in a process, L08 showed how an execution unit waits for an event, and L11 showed how shared updates can go wrong. This lesson connects those ideas to cooperation across process boundaries. We focus on three fundamental mechanisms: pipes, shared memory and sockets.

### 1.1 Learning objectives

After completing the lesson, independently demonstrate that you can:

1. Explain why IPC is needed despite process isolation, and distinguish communication from synchronization.
2. Draw unnamed and named pipe workflows, label endpoints, and explain bounded buffering, byte-stream ordering, blocking, nonblocking behavior and end-of-file (EOF).
3. Track pipe occupancy and returned bytes step by step using a conservation equation; recognize when an operation cannot yet complete.
4. Draw shared memory mapped into separate address spaces, explain why different virtual addresses may refer to the same backing, and construct a synchronized data-publication sequence.
5. Explain local and network socket endpoints, distinguish streams from datagrams, and trace a request/response with explicit message framing and failure handling.
6. Select the appropriate IPC mechanism for three fresh scenarios, justifying data direction, access control, resource lifetime and a relevant trade-off for each.
7. Record reproducible paper-model evidence, distinguish it from actual system observations, and comply with the safety gate.

### 1.2 Depth and scope

| Depth | Required competency |
|---|---|
| M — Master independently | Purpose of IPC; data direction and channel selection; pipe occupancy, waiting and EOF; shared-memory mapping and synchronization; endpoint request/response; ownership and cleanup |
| I — Introductory awareness | Named pipes; stream versus datagram semantics; framing, short transfers, disconnects and bounded queues; platform-specific differences |
| D — Defer implementation | Actual IPC APIs and socket programming, shared-memory internals and page tables (09), files and descriptors in detail (10), shell pipelines (11), network protocols (13), synchronization primitives in detail (L17), native programming and distributed systems |

Paper, pencil and an optional calculator are sufficient. Do not create named pipes, shared-memory objects, sockets or network listeners, connect to services, inspect other processes, or run deliberate blocking/deadlock experiments. No shell commands, code, installation, elevated rights or network access are needed. All examples are educational MODEL; supplied inputs are SAMPLE and arithmetic is CALC. Nothing in this file represents a live measurement.

## 2. Prerequisites and foundational recall

| Prerequisite | Recall before studying |
|---|---|
| Module 00 | Safety gate, evidence integrity, 0–2 mastery scale and remediation |
| Module 02 | Bytes, integer addition/subtraction, units and ordered sequences |
| Module 04 | CPU instruction execution, registers and hardware contexts |
| Module 05 | Memory hierarchy, address interpretation and access latency |
| Module 06 | I/O, buffers, completion versus durability |
| L03–04 | Protected address spaces, permitted OS interfaces, short reads and error handling |
| L05–08 | Process identity, parent/child, threads, ready/running/blocked and event completion |
| L10–11 | Interleaving, shared mutable state, critical sections, lock ownership and deadlock |

**Recall questions (closed notes):** Why cannot process A normally read arbitrary memory in process B? Does a blocked thread consume a logical CPU continuously? Is a stack in a multithreaded process necessarily a separate protected address space? Does a successful write prove storage durability? Why is locking only the final write of a shared update insufficient? Does a PID alone grant permission to access a process?

**Recall key:** OS-configured memory protection separates ordinary address spaces; a blocked thread is not currently runnable while waiting for the event; thread stacks usually reside in the shared process address space; a write can acknowledge buffering rather than durable persistence; the complete read/modify/write invariant needs protection; and process identity does not establish access authority. Correct all six before continuing. Revisit [03-kernel-user-space-and-privilege-modes.md](03-kernel-user-space-and-privilege-modes.md), [04-system-calls-and-hardware-access.md](04-system-calls-and-hardware-access.md), [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md), [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md) and [11-race-conditions-locks-and-deadlock-intuition.md](11-race-conditions-locks-and-deadlock-intuition.md) as needed.

## 3. Why communication across processes needs a contract

### 3.1 From private resources to permitted channels

A process can contain private code, data and execution resources. Two processes may run the same program but still have different address spaces. Passing the numerical value of a private virtual address to another process does not normally allow the receiver to read the sender's memory. Both must agree on a supported IPC mechanism and have the required access rights. The kernel participates in establishing and protecting that mechanism; the details of data transfer depend on the mechanism.

```text
Private address space A                    Private address space B
 [application / private data]               [worker / private data]
            |                                         ^
            v                                         |
      authorized endpoint ---> IPC channel ---> authorized endpoint
                  OS-managed protection and lifetime
```

**MODEL:** arrows indicate logical data flow, not necessarily a physical copy on every operation. A shared mapping can permit later memory accesses without a kernel transition per load or store. An ordinary pipe or socket operation usually uses a kernel-mediated interface, although implementation optimizations vary.

### 3.2 Terms you must distinguish

| Term | Meaning in this lesson |
|---|---|
| Producer / sender | Actor that supplies data |
| Consumer / receiver | Actor that obtains data |
| Endpoint | A participant's access point to a communication channel |
| Buffer | Temporary storage holding data awaiting transfer or consumption |
| Capacity | Limit on data that can be held under the specified model |
| Byte stream | Ordered sequence of bytes, without automatic application-message boundaries |
| Datagram | Discrete message-like transport unit, with behavior determined by the protocol |
| File descriptor / handle | Process-accessible reference to an OS resource, platform-dependent |
| Blocking operation | Calling execution unit may have to wait until the operation can proceed |
| Nonblocking operation | Interface can return without waiting for the usual readiness condition; caller handles outcome |
| Synchronization | Rules and mechanisms for coordinating execution and safe access |
| Predicate | A condition such as `ready == true` that must hold before an operation proceeds |
| Lifetime | Interval during which a resource or reference remains valid |
| Backpressure | A slow downstream consumer limits or delays the upstream producer |

A mechanism can combine communication and some coordination. For example, a pipe reader can wait for data. This does not mean the pipe protects every application-level invariant. Similarly, shared memory makes data accessible but does not define when it is safe to use.

### 3.3 Three communication paths

The following is the roadmap's original simplified IPC diagram.

```text
PIPE:    producer → kernel buffer → consumer
          write end                read end
SHARED:  process A VA x → [authorized shared backing] ← VA y process B
          coordinate access with an agreed synchronization protocol
SOCKET:  endpoint A ↔ OS transport / local or network path ↔ endpoint B
```

VA means virtual address. The arrows in the pipe diagram are unidirectional. The arrows in the shared-memory diagram represent mapping relationships, not bytes necessarily flowing through a third process. The socket arrows depict a possible two-way request/response arrangement, not a universal property of every socket configuration.

## 4. Pipes: ordered data through a bounded buffer

### 4.1 Unnamed pipes and named pipes

In a POSIX-style unnamed pipe, two access references are provided: one for reading and one for writing. Cooperating processes can receive these references by supported inheritance or transfer. For example, a parent may establish the channel before launching a child. The actual creation and inheritance mechanisms are reserved for later programming and L16.

A POSIX named pipe, or FIFO (first in, first out), is identified by a filesystem name. Authorized processes may open it according to the interface and permission rules. The name provides a way to find the channel; it does not turn the stream into a permanent file containing all messages. Opening a FIFO can itself wait for a compatible peer under particular modes. A POSIX pipe normally transfers bytes in one direction; two pipes can be used for two independent directions, but each then requires its own lifetime and flow-control rules.

Windows also provides anonymous and named pipes. Windows named pipes can have byte or message transmission modes and can be configured for different access directions. Do not assume that the POSIX EOF, error codes, naming or opening behavior is identical on Windows. The mathematical pipe exercises below use a POSIX-style byte-stream model, not a Windows message-mode pipe.

### 4.2 What happens during transfer

```text
Producer process                 Kernel                    Consumer process
 private input -> write request -> [ A B C D ] -> read request -> private output
                  permitted ref     finite buffer              permitted ref
                                     head is A
```

1. The sender requests a write using an appropriate reference and source bytes.
2. The OS validates the operation and handles transfer into the channel. If space is insufficient, a blocking write may wait; a nonblocking one may report unavailability or a partial transfer according to its interface and size rules.
3. The consumer requests a read through its permitted reference. Available bytes are returned in stream order, and consumed bytes no longer occupy the queue.
4. A read may free capacity and enable a waiting producer to become runnable. A write can similarly enable a waiting consumer to become runnable. The scheduler still determines when an eligible thread executes.
5. Participants release their unused references. EOF and broken-channel behavior depend on the channel's remaining endpoints and data.

A successful write reports the transfer accepted by the interface, not that the receiver processed the data successfully. Likewise, successful reception does not establish correct application output or durable storage.

### 4.3 Blocking, nonblocking and EOF

The following table is for an ordinary established POSIX-style pipe with a positive requested byte count, valid endpoint rights, no unrelated error, and the stated conditions. Actual transfer lengths and wait/error semantics depend on the implementation and operation. EOF means end of the input stream, not a byte value inserted into the stream.

| Condition | Blocking mode | Nonblocking mode |
|---|---|---|
| Read; data available | Can return available bytes up to request length; may be short | Can return available bytes up to request length |
| Read; empty, at least one write-end reference remains | Can wait for data or end of stream | Reports temporary unavailability (Linux example: EAGAIN) |
| Read; empty, no write-end references remain | Returns 0 bytes (EOF) | Returns 0 bytes (EOF) |
| Write; insufficient space, reader references remain | Can wait for space; operation may have partial progress depending on rules | May report temporary unavailability or accept a partial write, depending on rules |
| Write; no read-end references remain | Broken-pipe behavior (POSIX/Linux example: SIGPIPE and EPIPE if execution continues appropriately) | Broken-pipe behavior; nonblocking is not a remedy for missing readers |

A request for zero bytes is excluded from the EOF test. A pipe may contain bytes even after the last writer closes: drain those bytes first. The next positive-length read at an empty pipe with no writer returns EOF under the stated model. One process closing its write reference is not sufficient if another duplicate reference remains. EOF can be delayed by forgotten write references. A named FIFO can be opened by a writer later; the EOF conclusion is about the specified reading situation, not a guarantee that the named object can never be used again.

### 4.4 Streams and message boundaries

If the producer writes `AB` and then `CD`, the receiver might receive `ABC` and later `D` rather than two corresponding two-byte results. The stream preserves byte order in this single-producer example. It does not preserve the sender's choice of write grouping as application messages. Multiple writers introduce further ordering/atomicity questions. POSIX has rules for certain bounded writes; the pipe's total capacity is not the same as its atomic-write limit. The implementation of those guarantees is deferred. For now, explicitly assume one writer and one reader in each arithmetic exercise.

A program must use an agreed message representation if it needs to reconstruct logical records. For example, a fixed-width record of two bytes can be reconstructed from `ABC` followed by `D`: first record `AB`, retain `C`, then append `D` to produce `CD`. Merely reading three bytes cannot establish three complete application messages.

## 5. Mathematical foundations and verification rules

### 5.1 Occupancy ledger

Use the following notation throughout all pipe models:

| Symbol | Definition | Unit |
|---|---|---|
| K | Toy buffer capacity | bytes |
| q | Current unread occupancy before an operation | bytes |
| q' | Occupancy after the operation | bytes |
| w | Number of bytes actually accepted by a write | bytes |
| r | Number of bytes actually returned by a read | bytes |
| W | Cumulative accepted bytes since the model start | bytes |
| R | Cumulative returned bytes since the model start | bytes |
| q0 | Initial buffer occupancy | bytes |
| H | Number of open write-end references in the model | count, not bytes |

For a write: `q' = q + w`. For a read: `q' = q − r`. The free space is `K − q`. With no data discarded, the conservation equation is:

$$q = q_0 + W - R$$

Every committed operation must preserve `0 ≤ q ≤ K`. For an initially empty pipe, `W = R + q`. When the final buffer is empty, accepted bytes equal returned bytes, provided no bytes were discarded and the ledger includes the entire stream. This is data conservation, not a performance formula.

For the teaching model, successful writes are complete and do not exceed free space. Positive read requests consume the smaller of the requested byte count and available bytes, when bytes are available. A pending operation does not change the ledger until its transfer is explicitly committed; this simplifies real partial progress. Closing a reference changes H, not q. For a positive-length read in the model, EOF holds when `q = 0` and `H = 0`. An empty buffer alone is not enough.

### 5.2 Units, rates and latency awareness

One byte is eight bits. In the paper exercises every ASCII letter is exactly one byte; do not assume one human-readable character always occupies one byte in real text. Keep capacity and occupancy in bytes, counts of references dimensionless, elapsed time in milliseconds or seconds. If a model transfers 6 bytes successfully in 3 ms, the average transfer rate over that declared window is `6 / 3 = 2 bytes/ms`, or `2,000 bytes/s` because 1 s is 1,000 ms. This is an arithmetic example, not a measured pipe speed. It is not the same as latency of a single record, CPU utilization, or total application throughput.

## 6. Worked pipe example — original roadmap trace

### 6.1 Input and assumptions (SAMPLE/MODEL)

K = 4 bytes; q0 = 0; one producer, one consumer; one write-end reference; blocking semantics; writes of two bytes; complete-operation teaching model; no data loss or other errors; consumer can read up to available data. Step labels are operation order, not elapsed milliseconds. Actual pipes have different capacities and may return short transfers. The original input sequence is `AB`, `CD`, read 3, `EF`, close last writer, drain and read again.

```text
Initial    [ . . . . ]
write AB   [ A B . . ]
write CD   [ A B C D ]
read 3     [ D . . . ]   -> ABC
write EF   [ D E F . ]
close      [ D E F . ]   last write reference closed
read 3     [ . . . . ]   -> DEF
read 1     [ . . . . ]   -> EOF (0 bytes)
```

Dots denote free slots in a logical queue drawing, not literal bytes in memory. The first letter shown is the next byte to return; the drawing does not prescribe a physical shifting algorithm.

### 6.2 Step-by-step ledger

| Step | Operation | Returned | Buffer after | q (bytes) | Free (bytes) | W (bytes) | R (bytes) | H |
|---:|---|---|---|---:|---:|---:|---:|---:|
| 0 | Initialize | — | empty | 0 | 4 | 0 | 0 | 1 |
| 1 | Write AB | — | AB | 2 | 2 | 2 | 0 | 1 |
| 2 | Write CD | — | ABCD | 4 | 0 | 4 | 0 | 1 |
| 3 | Read 3 | ABC | D | 1 | 3 | 4 | 3 | 1 |
| 4 | Write EF | — | DEF | 3 | 1 | 6 | 3 | 1 |
| 5 | Close last writer | — | DEF | 3 | 1 | 6 | 3 | 0 |
| 6 | Read 3 | DEF | empty | 0 | 4 | 6 | 6 | 0 |
| 7 | Read 1 | EOF | empty | 0 | 4 | 6 | 6 | 0 |

Check step 3: the pipe held 4 bytes. It returns 3, leaving `4 − 3 = 1`. Check step 4: `1 + 2 = 3`, which fits K=4. Step 5 leaves 3 buffered bytes, so EOF is not yet available as the next read result. Step 6 returns the last three bytes. Step 7 returns zero because both q and H are zero. Final check: `W − R = 6 − 6 = 0` and concatenated output is `ABCDEF` in order.

### 6.3 What if a writer attempts EF while the buffer is full?

At step 2, free space is `4 − 4 = 0` bytes. EF requires 2 bytes. Under blocking mode in this complete-operation model the producer waits rather than overwriting ABCD. When the consumer reads 3 bytes, free space becomes 3, allowing EF to be accepted; the buffer becomes DEF. A nonblocking attempt while full would instead report that it cannot currently accept data under the specified no-partial-progress condition. No bytes are silently dropped or overwritten. In a real program the exact result must be checked and remaining bytes handled correctly. A blocked thread waits for the event; once notified it may become ready, not necessarily immediately running.

### 6.4 Close-order variant

Suppose two write-end references exist, H=2, but only one active producer. One reference closes after the buffer drains, leaving H=1. A positive-length read on the empty buffer can still block or report temporary unavailability, depending on mode. Once the final reference closes, H=0; a subsequent read on the empty buffer returns EOF. Counting active writers is not a substitute for counting open references. Do not simulate this by leaving real processes blocked; two paper cards represent the references.

## 7. Shared memory: communicating through a common mapping

### 7.1 Mapping relationships and protection

Rather than send each byte through a pipe, two local processes may be granted access to a deliberately shared memory region. In a common shared-memory model, each process maps a view of the same backing into its own virtual address space. The numeric virtual addresses do not need to match, and each process retains its own private mappings and rights. A region may be read-only in one view and writable in another, depending on the access contract. Detailed page-table and memory-accounting behavior belongs to Module 09.

```text
Process A address space          Shared backing S           Process B address space
 [private A]                                                 [private B]
 [VA 1000 -> slot S] --------> [payload | ready] <-------- [VA 7000 -> slot S]
 [other private mappings]                                    [other private mappings]
               agreed publication/consumption protocol (control)
```

**MODEL:** addresses 1000 and 7000 are fictional labels, not instructions to dereference memory. The diagram does not imply shared pages occupy fixed physical locations, that the entire address spaces are shared, or that a raw pointer from A is meaningful in B. The offset within the agreed region is a useful conceptual reference; later programming will define a representation with validated bounds.

### 7.2 Internal mechanism at foundational depth

An authorized participant establishes or opens the shared resource and maps a region with appropriate permissions. Another authorized participant can map the same region. Once established, normal memory instructions may read or write the mapped region directly subject to protection. Kernel entry is not required for every ordinary memory access. The design still needs an agreed data layout, coordination, size limits, ownership and cleanup. Copy avoidance depends on the full data path; caches, memory bandwidth, setup and coordination all still cost resources.

POSIX shared-memory objects on Linux have an object name/lifetime that is distinct from an individual process's mapping and descriptor lifetime. Removing the name does not instantly invalidate existing mappings. Windows file-mapping objects likewise provide views in participating processes; handle/view lifetime and permissions follow Windows rules. Do not treat the two APIs as interchangeable. Nor does shared-memory persistence in the kernel mean durable storage across shutdown. Actual mappings and cleanup APIs are deferred.

### 7.3 Worked publication example: value 42

Assume two cooperating processes share one result slot. Initially payload=0 and the ready predicate is false. A is the producer, B the consumer. Use a one-shot publication model with an agreed synchronization protocol that provides mutual exclusion where required and visibility/ordering between the payload publication and consumption. No real language memory behavior is inferred from unsynchronized reads in this paper exercise.

| Step | Actor | Operation under the agreed protocol | Payload | Ready |
|---:|---|---|---:|---|
| 0 | — | Initialize | 0 | false |
| 1 | B | Checks predicate; must wait rather than consume | 0 | false |
| 2 | A | Gains permitted access to update slot | 0 | false |
| 3 | A | Writes result | 42 | false |
| 4 | A | Publishes ready state and completes synchronized release/notification | 42 | true |
| 5 | B | Resumes via protocol, checks predicate with proper synchronization | 42 | true |
| 6 | B | Reads published result and acknowledges completion | 42 | true |

The producer does not overwrite the slot during this one-shot exchange. If the slot is reused, the next write must wait for a valid consumption acknowledgement or another agreed ownership transfer. A boolean named `ready` without appropriate synchronization is not sufficient: readers may observe old values, mixed data or unsafe concurrent access under the applicable execution/memory model. A notification alone does not make the predicate true. Lesson 17 revisits mutexes and condition variables; any actual interprocess primitive must explicitly support process-shared usage and the required visibility semantics. An ordinary thread-only mutex must not be assumed to coordinate across processes.

### 7.4 Design trade-offs and failure cases

| Situation | Reasoning and design responsibility |
|---|---|
| Producer writes before consumer is ready | A one-shot slot can hold a result, but a repeated producer must not overwrite unconsumed data |
| Consumer reads before publication | Cannot rely on result being current or complete; enforce readiness under the protocol |
| A exits unexpectedly mid-update | Shared data may be incomplete; recovery must validate state, not blindly trust the flag |
| B has no permission to map region | Mapping must be denied under the configured policy; do not bypass it |
| Participants use different virtual addresses | Expected possibility; use an agreed region layout rather than the sender's raw address |
| Region no longer needed | Each participant releases its own mapping/reference; designated owner manages the object's lifetime |

Memory sharing can reduce data-copy overhead in suitable high-volume local workloads. It increases responsibility for coordination and error recovery, and weakens isolation for the deliberately shared bytes. Shared memory is not automatically faster or safer than any other option.

## 8. Sockets: endpoints for local and network communication

### 8.1 Endpoint concept

A socket is an OS-supported communication endpoint. Different socket families and types determine address conventions, data delivery behavior and whether a connection is involved. Unix-domain sockets are used for local IPC on a Unix-like system. Internet sockets may connect programs on one machine or across a network. Local communication need not use a network cable. Remote communication requires a suitable transport path and access policy, not shared physical RAM between the processes.

```text
Frontend process A        OS-managed local transport       Worker process B
 [request producer]  ->  [endpoint A -> endpoint B]   ->  [request handler]
 [response handler]   <-  [endpoint A <- endpoint B]   <-  [response producer]
               permissions, protocol, buffers and lifecycle
```

**MODEL:** a connected stream request/response arrangement. Both directions are permitted under the assumed socket configuration. Real endpoints may have additional authentication, permissions, framing, connection management and errors.

### 8.2 Stream versus datagram

| Property | Connected TCP stream (example) | UDP datagram (example) | Local Unix-domain socket (example) |
|---|---|---|---|
| Data model | Ordered byte stream | Discrete datagrams | Depends on selected type |
| Connection | Connection-oriented | Connectionless transport; interface may set a default peer | Stream or datagram behavior depends on type |
| Message boundaries | Application defines them | Datagram boundaries retained for reception subject to buffer/truncation rules | Streams require framing; datagram types preserve message boundaries |
| Delivery | Reliable ordered stream while operating; connection can fail | Loss, duplication and reordering are possible | Platform/type-specific; do not assume UDP behavior for local datagrams |
| Scope | Local or remote Internet-protocol endpoints | Local or remote Internet-protocol endpoints | Same-machine communication |

TCP means Transmission Control Protocol; UDP means User Datagram Protocol. These are introductory examples, not a networking tutorial. A transport's successful byte delivery is not proof of completed business work. Nor does every socket provide encryption, authorization, a bidirectional connection, or reliable delivery. Detailed addressing and protocol behavior belong to Module 13 and later backend/networking disciplines.

### 8.3 Worked stream framing example (SAMPLE/MODEL)

Suppose a local worker receives a request consisting of exactly four ASCII bytes `J123`. The frontend's application contract says the first byte is the operation code `J` and the remaining three identify a fictional job. The response is two bytes `OK` or `ER`. The receiver must accumulate enough bytes to interpret a complete request, not interpret each read as a full message.

| Receive step | Returned bytes | Accumulated pending bytes | Application action |
|---|---|---|---|
| 1 | J1 | J1 (2 bytes) | Wait for remaining request bytes |
| 2 | 23 | J123 (4 bytes) | Parse complete request, clear pending record |
| 3 | Worker sends OK | Response not yet read by frontend | Worker reports application-defined success |
| 4 | Frontend receives O | O (1 byte) | Wait for second response byte |
| 5 | Frontend receives K | OK (2 bytes) | Interpret full response under contract |

Total application payload in this toy round trip is 4 + 2 = 6 bytes. Real transport overhead, additional metadata and actual transfer counts are not specified; do not infer a packet count or network latency. If the worker disconnects after receiving `J123` but before the complete response arrives, the frontend has an ambiguous outcome: the work may have completed, failed, or not started. Retrying blindly could duplicate a side effect. A future system can use an appropriate request identifier and idempotency strategy; the implementation is deferred. An incomplete stream record at disconnect is not a complete success response.

### 8.4 Communication resource lifetime

A socket endpoint may be opened and associated with an agreed peer or local address, exchange bytes, and be closed. A server may keep a separate resource for accepting future connections; a connection's closure is not necessarily the end of the service process. In a connection-oriented protocol, one side may finish sending while retaining the receiving direction if the interface supports it. Distinguish stream end, an error, an application-level success response and process exit. Timeouts and bounds are useful production design tools, but a timeout alone cannot prove that the remote work failed or was never executed.

## 9. Compare and select an IPC mechanism

| Decision dimension | Pipe (POSIX-style) | Shared memory | Socket |
|---|---|---|---|
| Natural use | Simple ordered stream between cooperating processes | Common large local data region | Addressable local or remote communication |
| Data direction | One pipe: producer to consumer | Determined by layout and access protocol | Depends on family/type and configuration |
| Transfer path | OS-managed finite queue | Common mapped backing; direct permitted access | OS transport and endpoint buffers |
| Coordination | Stream order and wait behavior; framing and broader invariants still needed | Explicit synchronization, ownership and publication | Transport rules plus application-level protocol |
| Isolation | Separate private spaces, authorized endpoint access | Deliberate shared subset of address spaces | Separate private spaces, authorized endpoint access |
| Capacity | Finite pipe buffering | Chosen region size; reuse and access bounds | Buffers, protocol and application limits |
| Lifetime | Close unused read/write references; named-object rules where applicable | Release mappings/references and manage object removal | Close owned endpoints; handle disconnects and any listener lifetime |
| Principal trade-off | Straightforward but finite buffer can block | May reduce copying; greater correctness and cleanup burden | Flexible endpoints; protocol and failure handling add complexity |

**Three worked selection decisions:**

- A parent streams small chunks of text to a child, with no replies required. Choose a pipe; one direction is sufficient and FIFO ordering suits the task. Specify who holds each end, close unused duplicate references, and handle full buffers and EOF. A socket could also work but is unnecessary for this stated simple channel.
- Two authorized local data-processing workers exchange large reusable arrays under an agreed bounded-slot protocol. Consider shared memory to avoid some repeated transfers between process-private buffers. Require synchronized readiness, ownership and acknowledgement, and release mappings when done. Without these controls a simpler channel may be preferable.
- A frontend submits requests to a worker on another machine and receives results. Choose an appropriate network socket/protocol; local IPC through an ordinary shared-memory object cannot directly serve remote address spaces. Use framing and failure handling; choose transport and security in later modules. Do not equate a socket with a whole application protocol.

No mechanism is universally optimal. Choose according to locality, direction, data volume, concurrency, acceptable latency, security, implementation complexity and recovery needs. Data transfers are not the only costs: setup, buffering, kernel mediation, synchronization, memory traffic and failure handling affect performance and reliability.

## 10. Guided practical activity — paper IPC lab

### 10.1 Setup and safety

Use paper or an existing note editor, no extra files in the curriculum tree. Prepare six cards labelled A–F, four buffer slots, two writer-reference cards, a producer and consumer card, and one shared-slot card. Do not create real operating-system IPC objects. Before starting, identify your authorized learning workspace, permitted tools, absence of important data, normal cleanup, paper-only scope, bounds and redaction plan. No privileged actions or live experiments are permitted. Stop if asked to open a listener, attach to a process, modify shared memory in another process or run a blocking workload. All activity is finite: only the listed cards and operations.

### 10.2 Perform and verify

1. Draw the three channel types with protected process boundaries, arrows and ownership labels. State what is shared and what remains private.
2. Move the six byte cards through the four-slot queue exactly as in section 6. Record before/after state, accepted bytes, returned bytes, cumulative W/R and H. Verify occupancy after every step. The output is not merely a count; record the sequence.
3. Repeat step 2, but request EF before the consumer reads ABC. Mark the write pending without changing q. Allow the read to free space, then commit the write. Explain how the waiting thread can become runnable without guaranteeing immediate execution.
4. Repeat the final read using two writer-reference cards. Close one while the buffer is empty. Record why a positive read may still wait. Close the second and record EOF. This is a paper model only.
5. Draw two distinct virtual addresses for a common result slot. Use a paper lock/ownership card and ready-predicate card to publish 42 safely, then explain why merely sharing the memory is insufficient. State one required rule before reuse.
6. Draw the frontend and worker socket endpoints. Split `J123` into `J1` and `23`; explain the partial record. Split `OK` into `O` and `K`; then simulate disconnect after `O`. Explain why the outcome is unknown rather than successful or certainly failed.
7. Audit the three channels: identify permissions, data direction, lifetime, capacity or region bounds, and cleanup. No actual resources beyond your study cards were opened. Save your redacted notes as MODEL/CALC, not OBS. Return the cards to the initial state or put them away.

### 10.3 Evidence template

| Evidence ID | Input/assumptions | Prediction or diagram | Result and units | Verification | Provenance / limitation |
|---|---|---|---|---|---|
| L12-E01 | Fill | Fill | Fill | Check directions and protection | MODEL |
| L12-E02 | Fill | Fill | Fill | Count and order; conservation | SAMPLE input / CALC result |
| L12-E03 | Fill | Fill | Fill | q and H; positive request | MODEL/CALC |
| L12-E04 | Fill | Fill | Fill | Predicate, ownership and visibility | MODEL |
| L12-E05 | Fill | Fill | Fill | Record boundaries and failure | MODEL |

Use [learning-notes.md](learning-notes.md) to record actual work. Include date, path, assumptions, predicted results, independent check, errors/corrections, source/section record from the roadmap's reference register, and mastery status. The evidence IDs are suggested notebook labels, not new required curriculum files. Record live observation as **not exercised**. If you do not know a platform-specific behavior, label UNKNOWN and retain the stated educational assumptions. Do not present sample inputs as a measured result.

## 11. Independent practice — attempt before solutions

### Exercise 1 — Short reads and exact conservation

K=5, q0=0, H=1, same complete-operation assumptions. Write `abc` (3 bytes), read 2, write `de` (2 bytes), read 4, close the last writer, read 1. Trace the buffer and returned bytes. Explain why the read of 4 need not return 4 bytes. Derive W, R and final q.

### Exercise 2 — Backpressure, closure and pending operations

K=3, q0=0, H=2, a single active producer. Write `xyz` (3 bytes); attempt `u` (1 byte) while full. Under the model it waits. Read 2, commit `u`, close one writer reference, read 3, attempt a positive read in nonblocking mode, then close the final reference and read again. Calculate q at each step. Identify the distinction between temporary unavailability and EOF. Keep the reader end open throughout.

### Exercise 3 — Shared-memory publication

Two processes map a common region. The producer must publish two values, `a=8` and `b=12`, with an invariant `a + b = 20` at publication. The consumer sees only committed records. Draw the mapping and a safe write/publish/read/acknowledge sequence. Explain how reuse before acknowledgement could break the invariant at a consumer's observation boundary. Do not propose that a plain ready flag or locking only one field is sufficient.

### Exercise 4 — Stream framing and uncertain completion

A fictional worker expects two fixed-width, three-byte records `M01` and `N02`. Incoming read results are `M`, `01N`, and `02`. Show the pending bytes and extracted records after every read. Then suppose the connection ends after `01N`. Which records were complete at the receiver? What cannot be concluded about application work? Suggest a later protocol requirement without implementing it.

### Exercise 5 — Select a mechanism and reason about failure

Choose an IPC mechanism and draw arrows for each case: (a) a parent sends a one-way stream of small logs to a local child; (b) two authorized processes repeatedly exchange 8 MiB arrays on one machine with bounded reuse; (c) a local frontend must send a request and get a response from an independent local worker, with the option of moving it to another machine later. For each, identify one resource owner, permission requirement, lifetime rule and trade-off. Explain why high throughput cannot be concluded from the choice alone.

### Worked solutions — use only after independent attempt

**Exercise 1:** q sequence: 0 → 3 (`abc`) → 1 (`c`) → 3 (`cde`) → 0 → 0 (close) → 0 (EOF). Read 2 returns `ab`; read 4 returns only `cde` (3 available) under the model. W=3+2=5 bytes; R=2+3=5 bytes; final q=5−5=0. Output `abcde`. EOF is only the positive read after H=0 and q=0.

**Exercise 2:** after `xyz`, q=3. The pending `u` transfers zero bytes until space becomes available. Read 2 returns `xy`, q=1 (`z`). Commit `u`, q=2 (`zu`); H changes 2→1 at first close while q remains 2. Read 3 returns `zu`, q=0, H=1. Nonblocking positive read reports temporary unavailability, not EOF. Final close changes H=1→0; read returns EOF. W=4, R=4, q=0; output `xyzu`. No bytes are counted for the pending operation until committed.

**Exercise 3:** A and B each map the same backing, at potentially different virtual addresses. In a one-slot model, A has exclusive update ownership and writes both fields under the agreed synchronization protocol, checks `8+12=20`, then publishes readiness with the required release/visibility guarantees. B waits and rechecks with appropriate synchronization, obtains the committed pair, validates and acknowledges. A cannot reuse the slot until B completes. A concurrent overwrite could yield a pair from different record generations. An actual process-shared primitive and recovery contract are later topics.

**Exercise 4:** `M` is pending (1); append `01N`, forming `M01N`, extract `M01`, leave `N` (1); append `02`, form `N02`, extract it, leave empty. Total received payload 1+3+2=6 bytes. If the stream ends after `01N`, only `M01` is a complete parsed record; `N` is incomplete. Even a complete record does not prove the worker completed it successfully. A later application protocol needs unambiguous completion status and a strategy for duplicate requests or uncertain retries.

**Exercise 5:** (a) pipe, producer retains write access and child retains read access, release all unused ends; finite buffering can impose backpressure. (b) shared memory may be appropriate: designated owner establishes authorized region, peers map permitted views, enforce bounds, publication and consumption acknowledgement, then release references/mappings and clean up object; trade copying against synchronization and complexity. 8 MiB = 8 × 1,048,576 = 8,388,608 bytes, not a promise of a real allocation. (c) socket request/response, authorized endpoints, explicit framing and disconnect handling, close connection resources; flexibility costs protocol and failure-handling overhead. A future remote deployment may require a different socket family/transport plus security. Actual throughput requires measurement, not just a mechanism name.

## 12. Engineering relevance and downstream handoff map

| Discipline or context | How IPC foundations contribute | Defer until appropriate prerequisite |
|---|---|---|
| Software engineering | Separate worker execution, result exchange, ownership and failure paths | Native process and threading APIs, tested lifecycle code |
| Data engineering | Streaming producer/consumer pipelines, bounded queues, backpressure | Distributed streaming, checkpointing, delivery guarantees |
| Backend and distributed systems | Local request/response and remote endpoint protocols | Socket programming, service protocols, timeouts, retries and idempotency |
| DevOps / SRE / platform engineering | Diagnosing workers blocked on input or capacity, resource lifecycle and isolation | Production profiling, orchestration and service supervision |
| ML / deep learning / MLOps | Local data-loader workers, batch handoff and sharing selected tensors or arrays | Framework-specific worker implementations, memory management and accelerator transfers |
| GenAI / agentic AI / AI infrastructure | Model worker request/response, bounded queues, tool-worker coordination, shared-data access | Inference-serving transports, distributed execution, cost and reliability measurement |
| Full-stack AI and solution architecture | Frontend/backend boundaries, communication contracts and operational failure handling | End-to-end system security, API design and customer deployment |

In a model-serving system, an overloaded worker may make an upstream producer wait. A queue that grows without bounds can increase latency and memory consumption. A shared region may avoid one copy but increase synchronization overhead. A remote service may return a transport-level success while the actual result is incorrect. These are engineering hypotheses and design considerations, not diagnoses from one process snapshot. Later modules teach how to collect time-resolved evidence, measure capacity and enforce resource and failure contracts.

## 13. Common mistakes and misconceptions

| Misconception | Correct reasoning |
|---|---|
| Processes cannot communicate because they are isolated | OS-mediated channels and authorized mappings permit explicit cooperation |
| A named FIFO is a file permanently storing the messages | The name locates an IPC channel; FIFO data transfer is not ordinary file persistence |
| Every write is a distinct message at the reader | Byte streams do not preserve arbitrary write boundaries as messages |
| A buffer never becomes full if the producer is fast | A finite buffer fills when production exceeds consumption |
| A blocked thread is always consuming CPU | It waits for an event; scheduling can run another runnable thread |
| A successful write means the consumer completed its task | Acceptance and application completion are separate outcomes |
| An empty pipe always returns EOF | In the stated POSIX-style model, a positive-length read needs an empty buffer and no open writer references for EOF |
| Closing one writer reference always produces EOF | Duplicates and other open references matter; buffered bytes must still be drained |
| Buffer capacity equals atomic-write limit | These are separate properties governed by the interface |
| Shared memory means equal numerical virtual addresses | Different views can map common backing at different addresses |
| Shared memory automatically prevents races | Participants must coordinate accesses and publication according to a valid synchronization protocol |
| Setting a ready flag always makes the data safe | Correct visibility/ordering, predicate checks and ownership are required |
| Every socket is remote, reliable and encrypted | Family/type, protocol, path and security configuration matter |
| Each TCP receive returns one complete application message | A stream needs application framing and partial-read handling |
| Timeout or disconnect proves work did not execute | Completion may be ambiguous; evaluate application evidence and retry policy |
| Shared memory is always fastest | Actual costs depend on setup, copies, caches, contention and workload |

## 14. Independent assessment and mastery gate

### 14.1 Closed-notes assessment

Complete without looking at worked examples or the key. The fresh pipe fixture uses K=5 bytes, q0=0, H=1, one producer and one consumer, complete-operation rules and positive-length reads. It is independent of the roadmap's original six-byte fixture.

1. Explain why separate processes require explicit communication and distinguish IPC from synchronization.
2. Draw a POSIX unnamed pipe and named FIFO, including endpoints, data direction, OS access checks and lifetime. State one difference from Windows named pipe semantics.
3. Solve the fresh pipe ledger: write `JKL`, read 1, write `MN`, read 3, write `OPQ`, close the last writer, read 4, then read 1. Record buffer contents, q, free capacity, W, R, H and every returned byte sequence. Check conservation at every step.
4. In a variant, attempt `OPQ` immediately after writing `MN` instead. Explain the blocking and nonblocking possibilities under the stated model; then explain how the pending write can proceed after the read of 3. If an extra write reference remains after draining, explain why the next read is not EOF.
5. Draw shared memory with two different virtual addresses and private regions. Explain access permission, shared-data lifetime and why a synchronized ready predicate is needed.
6. Show a one-shot publication of result 73 and an acknowledgement before reuse. Explain why notification alone and unsynchronized reads are unsafe.
7. Draw local socket request/response endpoints. A fixed-width 4-byte message `ABCD` arrives as `A`, `BC`, `D`. Explain framing and distinguish TCP stream from UDP datagram behavior. Explain what disconnect before a complete response does and does not establish.
8. Select one mechanism for each fresh case: an ordered one-way stream of diagnostic bytes from a local manager to a worker; two authorized local processes repeatedly exchanging a large frame; a requester communicating with a service across two machines. Give one trade-off and one cleanup/access rule for each.
9. Explain backpressure, why shared memory cannot guarantee the fastest solution, and why successful transport does not establish durable storage or application success.
10. Produce an evidence entry with the complete ledger, three diagrams, assumptions, limitations, verification and correction log, source/section record and safety status. Mark live IPC observation not exercised.

### 14.2 Assessment key — use only after independent completion

| Step | Operation | Returned | Buffer | q | Free | W | R | H |
|---:|---|---|---|---:|---:|---:|---:|---:|
| 0 | Initialize | — | empty | 0 | 5 | 0 | 0 | 1 |
| 1 | Write JKL | — | JKL | 3 | 2 | 3 | 0 | 1 |
| 2 | Read 1 | J | KL | 2 | 3 | 3 | 1 | 1 |
| 3 | Write MN | — | KLMN | 4 | 1 | 5 | 1 | 1 |
| 4 | Read 3 | KLM | N | 1 | 4 | 5 | 4 | 1 |
| 5 | Write OPQ | — | NOPQ | 4 | 1 | 8 | 4 | 1 |
| 6 | Close writer | — | NOPQ | 4 | 1 | 8 | 4 | 0 |
| 7 | Read 4 | NOPQ | empty | 0 | 5 | 8 | 8 | 0 |
| 8 | Read 1 | EOF | empty | 0 | 5 | 8 | 8 | 0 |

Output: `J` + `KLM` + `NOPQ` = `JKLMNOPQ` (8 bytes). At step 3, only one free slot is available, so the complete 3-byte OPQ write cannot commit; the blocking model waits, the nonblocking all-or-none model reports unavailability (real interfaces may allow partial progress depending on rules). Step 4 frees 3 bytes, leaving 4 free. The pending write fits. With another open writer reference, the empty pipe can still wait or report temporary unavailability, not EOF in this model.

For the other tasks: (1) isolation protects private resources; IPC allows permitted data exchange; synchronization constrains access/order. (2) label write/read ends, FIFO name and permission; Windows named pipes can have message mode, so byte-stream assumptions are not universal. (5–6) map common backing at separate virtual addresses, keep private data private, publish 73 through agreed process-shared synchronization, check predicate, consume and acknowledge before reuse; release owned views/references. (7) `A` then `ABC` are incomplete, `ABCD` completes the fixed record; TCP provides stream semantics, UDP datagrams have separate units and possible loss/reorder/duplication; disconnect does not prove application failure. (8) pipe, shared memory with synchronization, network socket; justify selection and ownership rather than rank speed universally. (9) capacity limits can delay producer, synchronization and memory traffic can offset copy savings, and accepted bytes do not prove correct or durable output. (10) no fabricated observations or unsafe operations. All required diagrams label data direction or mapping relationships, permission and resource lifetime.

### 14.3 Mandatory mastery criteria

Use the module's 0–2 scale: 0 = unable/incorrect; 1 = partial or guided; 2 = independently correct with reproducible evidence. Do not average away missing core competencies.

| Gate | Score 2 requires | Remediation if not met |
|---|---|---|
| L12-M1 — Communication foundations | Explain IPC vs synchronization and correctly draw all three channel types with boundaries/direction/access/lifetime | Review sections 3–4, redraw with different participants |
| L12-M2 — Pipe mechanics and mathematics | Correct fresh ledger, exact returned sequence, every occupancy bound/conservation check, correct block/nonblock/EOF distinction | Review sections 4–6; repeat with a fresh input sequence |
| L12-M3 — Shared-memory reasoning | Draw different virtual addresses to common backing; explain synchronized publication, predicate recheck and reuse acknowledgement | Review sections 7 and L11; use a different result value |
| L12-M4 — Socket and design reasoning | Correct stream/datagram/framing distinctions, disconnect reasoning and three fresh IPC choices with trade-offs and cleanup | Review sections 8–9; construct new case choices |
| L12-M5 — Evidence and safety | Independent calculations/diagrams and source record; no misleading observations, no unauthorized access or real IPC experiment | Redo evidence audit; paper route only |

All five gates must score 2 and the safety/evidence vetoes must be clear. If the key was read first, do not claim a fresh test: change capacity and write/read lengths, ensure operations fit or explicitly model pending transfers, and use a new input string with independently checked output. Change shared-memory result and framing sizes as well. Do not bypass the gate by performing a live experiment.

## 15. Learning records and downstream handoff

In [learning-notes.md](learning-notes.md), record your own definition of IPC, one labelled diagram, one ledger/calculation, one misconception corrected, one relevant source section and evidence ID, one engineering trade-off, uncertainties, deferred topics, self-score and remediation. Keep SAMPLE, MODEL, CALC and UNKNOWN distinct; record OBS only for genuine permitted observations. For this lesson no live IPC observation is required or performed by the paper activities. Do not copy the lesson as personal evidence. Retain the baseline inputs and your corrections separately. Review the formative questions in [practice-questions.md](practice-questions.md) when available in the prescribed sequence and later integrate with the labs and project; the learning-notes record is not proof of overall project acceptance.

**Next lesson:** [13-signals-and-graceful-termination.md](13-signals-and-graceful-termination.md). Communication endpoints, incomplete work, ownership and cleanup form prerequisites for cooperative shutdown. Revisit shared-memory publication in [17-mutexes-semaphores-condition-variables-and-atomic-operations.md](17-mutexes-semaphores-condition-variables-and-atomic-operations.md). Do not advance until the independent L12 gate is complete and the next lesson is explicitly authorized. Module entry and navigation remain in [README.md](README.md).
