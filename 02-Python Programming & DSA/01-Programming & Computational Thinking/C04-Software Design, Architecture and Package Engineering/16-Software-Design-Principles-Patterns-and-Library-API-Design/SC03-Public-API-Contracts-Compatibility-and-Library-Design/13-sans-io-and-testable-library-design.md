# Sans-I/O and Testable Library Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC03-Public-API-Contracts-Compatibility-and-Library-Design/`  
**Lesson:** 13 · category position 34/77 · module position 15/23 · requested inventory 15/21  
**Teaching baseline:** Python 3.13; standard library only.  
**Previous:** [Error Hierarchies for Libraries](12-error-hierarchies-for-libraries.md) · **Next:** [API Contracts and Architecture Decision Records](16-api-contracts-and-architecture-decision-records.md)

## 1. Purpose, prerequisites and learning progression

Imagine that an inference service produces a stream of evaluation records. On your development machine, you read the records from a local file. In another application, bytes arrive in pieces from a connection. You might write two different parsers, one that opens the file and one that calls a socket. But the rule for turning bytes into records has not changed. If the code for reading bytes is inseparable from the rule for interpreting them, you must reproduce the transport to test the parser, and you risk introducing different behavior into each implementation.

Sans-I/O (French *sans* means without) is a way of structuring a component so that its protocol or computational logic operates on supplied values rather than performing external input/output itself. You will build a small stateful byte parser, drive it directly, connect it to a real local file and a simulated socket, test its state transitions and deliberately break its implementation to evaluate the tests. The whole application still performs I/O. The parser does not own that responsibility.

| Prerequisite | Diagnostic question | Remediation before proceeding |
|---|---|---|
| C02 — bytes and file handling | Why are `len('β')` and `len('β'.encode('utf-8'))` different? | Encode a short string; inspect the bytes; open a synthetic file in binary mode. |
| 16.03 — side-effect separation | Which operations need a resource and which can use values? | Extract a calculation from a file-reading function. |
| 16.04 — dependency boundaries | Can an adapter import a core without the reverse dependency? | Draw allowed source imports and runtime data flow. |
| C03 — classes and contracts | What happens to an instance attribute between method calls? | Trace two instances of a counter independently. |
| Module 09 — testing | Does a test of an exception check the post-failure state? | Write a test that checks both the exception and the state. |
| 16.10–12 — public APIs and failures | Why is a change to EOF behavior a compatibility change? | Identify an old caller's assumptions about success and failure. |

By the end you should be able to define a narrow byte/event contract, explain why chunk boundaries do not equal record boundaries, design and trace a deterministic state machine, bound incremental buffering, distinguish malformed input from API misuse and transport failure, and independently verify reusable processing across transport adapters. You should justify when the simplest stateless function is sufficient and when a stateful Sans-I/O design earns its complexity.

Study §§2–7 in order. Predict each result in the guided lab before executing §§8–11. Attempt the independent exercises in §12 before the mini-project in §13. Use §§14–16 to review your design and present evidence. Allow multiple focused sessions if bytes, state or testing are new to you; do not advance just because you have read the text.

## 2. Fundamentals: what Sans-I/O means

### 2.1 Input/output, values and external effects

I/O here means interaction with resources outside the computation, such as file reads, socket receives, database queries, terminal output or network requests. A Python function may receive arguments and return a result without doing external I/O. It may allocate memory, update private state and create objects; those are not the same responsibility as reading a connection or writing a report. The term is about the software contract and architecture, not a claim that a CPU never interacts with memory or that an interpreter never loads modules from disk.

A protocol specifies how information is represented and exchanged, and often how a participant must react to different inputs. A parser recognizes a representation and transforms it into meaningful values. A transport supplies or transfers bytes. A file is not a network transport protocol, but it can provide the same ordered sequence of bytes for a parser to consume. A byte-oriented interface is particularly useful when framing, encoding and partial reads matter.

Consider these two approaches:

| Combined design | Sans-I/O design |
|---|---|
| `read_and_parse(path)` opens the file and applies framing | `parser.feed(data)` receives bytes already obtained by another component |
| Parser decides when to call `read()` | Adapter decides when and how to read |
| Test needs a file or a mocked read | Test supplies exact bytes to a parser |
| New transport may require changing parser | New adapter can reuse the same core if it satisfies the byte contract |
| Fewer moving pieces for a tiny task | Extra explicit state and error contracts are justified by reuse or complexity |

Dependency injection alone does not make a protocol Sans-I/O. A parser that takes a `reader` and calls `reader.read()` has abstracted the I/O dependency, which can be useful for tests. It still controls the I/O operation. A Sans-I/O protocol component lets its owner supply data and handle results; it need not dictate a synchronous, asynchronous or file-like API.

### 2.2 Stateless vs stateful core

A pure function computes a result from arguments without observable mutation or dependence on hidden changing state. A stateful Sans-I/O object need not be pure. It can retain unfinished input, remember whether it is open or closed, and generate different outputs for the same bytes depending on its current state. The important property is that its transitions depend on its prior state, explicit inputs and fixed configuration, rather than unpredictable outside interactions.

For example, feeding `b'\n'` to a fresh line parser emits an empty record; feeding it after `b'cat'` emits `cat`. The distinction is explained entirely by state. A test can reproduce either sequence without a disk or network connection. With one parser per stream, independent instances do not share pending input.

### 2.3 Architecture and ownership

```text
Runtime:                  bytes                       events
resource -> read/recv -> adapter -> core.feed(data) -> adapter -> consumer
                            |             |
                       true EOF       state + buffer
                            +-------> core.finish()

Source dependencies (arrows mean imports/uses):
    composition/demo -> adapters -> core -> dataclasses, enum
           |                         ^
           +-------------------------+
    tests -> public core, adapters and demo double
```

The core does not import the adapter. There is no callback inside `feed`; events are returned as ordinary values. The adapter owns orchestration and may invoke a delivery callback outside the core. Source dependency direction and runtime data flow are separate: data can travel back to the caller without an import from the core to its caller.

Think of a library as a reusable set of decisions and representations. The surrounding application knows the environment, including timeouts, cancellation, resource permissions, logging, authentication and shutdown. Reuse is achieved by aligning contracts, not simply moving code into a directory named `core`.

## 3. First example: a complete line as a value

This first demonstration follows the simple complete-line example. It is deliberately not an incremental parser. Create `complete_line.py` in a disposable directory (the full setup is in §8). Predict all three printed values, then run it.

```python
# complete_line.py
def parse_line(data: bytes) -> str:
    """A complete-line helper, not a framing parser."""
    return data.decode("utf-8").rstrip("\n")


if __name__ == "__main__":
    print(repr(parse_line(b"cat\n")))
    print(repr(parse_line(b"\xce\xb2\n")))
    print(repr(parse_line(b"a\n\n")))
```

Expected output:

```text
'cat'
'β'
'a'
```

Walkthrough: Python `bytes` contains octets; decoding UTF-8 turns them into a Unicode `str`. `rstrip('\n')` removes trailing LF characters, not exactly one delimiter. It does not remove `\r` or spaces. `parse_line(b'a\n\n')` therefore discards two terminators, potentially hiding an empty record. And `parse_line(b'partial')` returns `'partial'` even though there is no delimiter. These are not necessarily defects for a function whose caller guarantees one complete record; they are defects if we advertise it as a stream framing parser. A consumer who needs strict framing must validate that contract.

If the bytes are `b'\xff\n'`, strict decoding raises `UnicodeDecodeError`. If the bytes are `b'\xce'`, the incomplete UTF-8 character also fails if decoded alone. Feeding `b'\xce'` followed by `b'\xb2\n'` should instead produce `β` in an incremental parser. The problem is not Unicode itself: it is that a chunk may stop between bytes of a character.

When all records are already available, a complete-record function is often the correct solution. Do not create a state machine solely to wrap `str.strip()`. Conversely, a file's binary `readline()` has its own line handling and can be used by an adapter if it meets the required memory and framing contract; a default unbounded line read is not a substitute for a record-size policy. The guided example makes incremental behavior visible so you learn how to reason about transports that do not supply whole lines.

## 4. Byte-oriented input, framing and events

### 4.1 Chunk boundaries versus message boundaries

A chunk is a portion of available bytes obtained or provided at one moment. A frame is the bytes belonging to one protocol unit. A transport may supply one record in several chunks or several records in one chunk. In stream-oriented networking, receive sizes are not semantic message sizes. The parser must reconstruct frames from the representation itself.

For our deliberately small LF-framed format, `b'cat\n'` represents one record. A producer might return `b'ca'`, then `b't\n'`; a different reader might return `b'cat\ndog\n'`. Neither should change the record sequence. The same is true if a Unicode character is split across chunks. ASCII LF is byte `0x0A` (decimal 10); it cannot be part of a valid multibyte UTF-8 character, so framing on LF before decoding is suitable for this particular protocol. Do not generalize that approach to every encoding or binary format. A format permitting embedded LF in a record would require escaping, length-prefixing or a different framing policy.

| Framing approach | Mechanism | Risk or trade-off |
|---|---|---|
| Delimiter | Search for a defined byte sequence | Need a rule for embedded delimiters and unfinished records |
| Fixed length | Count exactly N bytes | Inflexible for variable-sized content; still need EOF validation |
| Length prefix | Read a header declaring payload length | Validate length before allocating or buffering; define header encoding |
| Structured protocol | Use syntax/state to identify boundaries | More complicated and often better handled by a maintained implementation |

We choose only LF framing, strict UTF-8, and no escaping. This is a teaching format, not CSV, JSON Lines, HTTP, WebSocket, Server-Sent Events or a standardized inference wire protocol. Blank records are valid. A carriage return, NUL and other UTF-8-decodable content are preserved rather than interpreted. Do not write arbitrary returned text to a terminal, log or shell without an appropriate output policy. For machine-oriented data, syntactic UTF-8 validity does not prove business validity.

### 4.2 Event-oriented processing

An event is a value representing something the core observed or decided. In this design `Record(text)` announces a completed record and `Failure(code)` announces the first terminal protocol error. The events are frozen dataclasses with immutable fields. This avoids returning the private mutable buffer. A successful `feed` can return no events because the current data is incomplete. No event does not mean no state change.

A command/event API could alternatively expose `receive_data`, `events_received` and `data_to_send`. Such a design is useful for bidirectional protocols: the core returns outbound bytes or send requests, and an adapter performs actual transmission, handles partial sends and schedules retries according to the protocol. We only implement receive-side processing; no send path or network protocol is required. Returned events are local values, not a durable event stream or the Observer pattern from File 08. No subscriber registration or callback failure occurs inside the core.

### 4.3 EOF and incomplete data

EOF means the input source has ended. An empty chunk passed directly to `feed(b'')` is a no-op in this core. A blocking binary reader that returns `b''` after a positive-size request uses that result to indicate end of stream; the adapter then calls `finish()`. These are two separate API contracts. An empty return is not a universal EOF rule for arbitrary transports: a nonblocking reader might signal temporary unavailability differently (including `None` for some raw I/O APIs or an exception). For a datagram socket, a zero-length datagram can be legitimate. Our adapter supports neither of those contracts.

At true EOF, an empty pending buffer is success. An unfinished record is a protocol error even if its bytes are valid text. An unfinished multibyte sequence without LF is classified as incomplete, not invalid UTF-8, because the declared precedence is framing first. EOF after a complete line does not invent an extra record.

## 5. State machine, transitions and invariants

### 5.1 Model the states before writing code

A state machine is a model in which the current state and input determine the next state and output. The parser has three control states (`OPEN`, `FAILED`, `FINISHED`) plus bounded data state (pending bytes and fixed record limit). Only `OPEN` accepts input. Failure and successful termination are terminal. A new stream requires a new instance; no implicit reset or resynchronization is provided.

```text
                      feed ordinary byte / buffer
                      feed LF / Record
                    +--------------------------+
                    |                          |
  construct ------> OPEN <--------------------+
                    |  \
      failure event |   \ finish, no pending
                    v    v
                  FAILED FINISHED
                  (terminal) (terminal)

  finish, pending bytes -> FAILED / Failure(INCOMPLETE)
  LF, invalid UTF-8     -> FAILED / Failure(INVALID_UTF8)
  extra payload byte    -> FAILED / Failure(TOO_LONG)
```

| Current state | Input or condition | Output | Next state / retained data |
|---|---|---|---|
| OPEN | empty `feed` | `()` | OPEN, unchanged |
| OPEN | non-LF byte, room remaining | none for this byte | OPEN, append byte |
| OPEN | non-LF byte, at limit | `Failure(TOO_LONG)` after any previous records | FAILED, clear buffer |
| OPEN | LF, valid pending UTF-8 | `Record(text)` | OPEN, clear buffer |
| OPEN | LF, invalid pending UTF-8 | `Failure(INVALID_UTF8)` | FAILED, clear buffer |
| OPEN | `finish`, empty buffer | `()` | FINISHED, empty |
| OPEN | `finish`, nonempty buffer | `Failure(INCOMPLETE)` | FAILED, empty |
| OPEN | invalid argument type or oversized chunk | exception | OPEN, unchanged |
| terminal | `feed` or `finish` | `StateError` | unchanged |

Each row is an independently testable transition. Configuration is validated at construction. A rejected oversized argument does not parse any prefix of that argument. Protocol failure consumes up to the offending byte and discards remaining bytes in the supplied chunk; the caller must stop using that parser. Completed earlier records are returned before the terminal failure. This deliberate choice preserves the observable prefix across different legal chunk boundaries. No rollback of earlier records is implied.

### 5.2 Invariants and a hand trace

An invariant is a property that holds before and after each supported operation, under its stated assumptions. While open, `0 <= pending_bytes <= max_record_bytes`. Pending bytes are exactly the unfinished record payload since the last accepted LF. Terminal states retain zero pending bytes. The state is never reopened by public methods. Each event sequence contains zero or more records and at most one failure, as the final event of a failing call. The sequence of accepted records must not depend on how a legal byte sequence was divided into chunks, provided each chunk satisfies the API limit and the caller signals EOF only if still open.

Trace `max_record_bytes=2`, bytes `b'a\n\xce\xb2\n'`:

| Call | Pending before | Processing | Events | Pending after |
|---|---|---|---|---|
| `feed(b'a')` | empty | append 97 | `()` | `b'a'` |
| `feed(b'\n\xce')` | `b'a'` | LF emits a; append 206 | `Record('a')` | `b'\xce'` |
| `feed(b'\xb2')` | `b'\xce'` | append 178 | `()` | two bytes |
| `feed(b'\n')` | two bytes | decode full record | `Record('β')` | empty |
| `finish()` | empty | clean EOF | `()` | empty, FINISHED |

Now replace the third call with `feed(b'\xb2x')`. The `x` is an extra payload byte beyond the limit. Expect a terminal `TOO_LONG` event and cleared buffer. The already emitted `a` cannot be undone. This is why both success and error state belong in a contract.

### 5.3 Determinism and state ownership

Determinism means equal initial state, configuration and input sequence produce equivalent outputs and next states. It does not mean that passing `feed(b'a')` twice is the same as passing it once. The second call appends a second byte; replaying a chunk is not idempotent. Timeouts, retry schedules and clocks are outside the core. If a later protocol needs a timer, pass an explicit elapsed-time event or timestamp as a documented input rather than reading a clock invisibly. It is possible to use a pure transition function returning `(next_state, events)` instead of an object that mutates its private buffer. That can make snapshots and reasoning easier, but copying the buffer on each transition may be expensive. Here we select an instance-local mutable buffer with an immutable output contract. The instance is not thread-safe, reentrant or safe for simultaneous streams.

## 6. Public API and failure contract

| Public operation/value | Contract |
|---|---|
| `LineParser(max_record_bytes=256)` | Exact `int`, 1–4096 inclusive; excludes `bool`. Invalid type raises `TypeError`, range raises `ValueError`. |
| `feed(data: bytes)` | Exact immutable `bytes`, at most 4096 bytes, empty permitted. Returns a tuple of events in byte order. Wrong type/size raises before processing. |
| `finish()` | Signals actual EOF once while open; returns no events or one incomplete failure. |
| `state` | Read-only-by-public-interface `State` enum property; `OPEN`, `FAILED`, `FINISHED`. |
| `pending_bytes` | Count of unfinished bytes, not the private buffer. |
| `Record(text)` | Frozen event carrying decoded `str`; no normalization, trimming, schema or domain validation. |
| `Failure(code)` | Frozen event with stable symbolic `ErrorCode`: `TOO_LONG`, `INVALID_UTF8`, `INCOMPLETE`. |
| `StateError` | Invalid operation after terminal state; checked before argument validation. |
| `MAX_CHUNK`, `MAX_RECORD_LIMIT` | Named instructional limits; changing them can alter supported behavior. |

Annotations document and help analyze the API; they do not enforce types at runtime. Here explicit checks establish the declared contract. We choose exact built-in types for clarity, not as a universal best practice. A production library may accept a buffer protocol or `bytes` subclasses and document ownership and copying behavior. `@dataclass(frozen=True)` disallows normal attribute assignment but does not secure an object against malicious in-process Python code. The underscore names `_pending`, `_limit` and `_state` are internal implementation conventions, not access control. Consumers must not manipulate them.

There are three different error channels. Malformed external data is represented as `Failure` because the parser must return any valid prefix from the same chunk together with the error. API misuse raises normal Python exceptions; a consumer can fix a wrong call without losing previous buffered data, provided the parser remains open. Transport or sink errors are outside the parser and propagate from the adapter; they are not misclassified as invalid UTF-8. This is consistent with the File 12 principle that recovery decisions determine the error contract. An exception-based protocol design is also legitimate, but if you use it here, specify how completed records from the failing chunk reach the caller. Never catch all exceptions and pretend EOF occurred.

Failure precedence is significant. A record of 4097 payload bytes with invalid UTF-8 near the start triggers size failure before any delimiter decoding. A short invalid sequence terminated with LF triggers invalid UTF-8. A short unterminated invalid sequence triggers incomplete EOF. This policy is simple and deterministic; an alternative early decoder might notice malformed UTF-8 sooner. Switching would be a behavior change. The parser does not expose raw untrusted bytes or a traceback in events, so a consumer can report a stable code without disclosing the payload. Debugging rich diagnostics may be useful in a trusted environment; design a separate privacy-aware diagnostic interface rather than printing input inside the core.

## 7. Adapter responsibilities, resources and limits

### 7.1 A contract for readers and consumers

The guided `drive` function takes `read(size) -> bytes` and `emit(event) -> None`. The reader is a synchronous, blocking, ordered byte source that returns no more than the requested positive size and returns `b''` only for true EOF. The emitter consumes events synchronously, in order, and may raise if delivery fails. The driver borrows these callables. It does not close the underlying file or connection, and it creates its own parser for each call. A `read_file` convenience adapter owns a local binary file using a context manager. It closes its handle on success, protocol failure or Python exception. No real socket is opened in this lesson.

| Boundary | Responsibility | Failure response |
|---|---|---|
| Core | Framing, strict decoding, state, record limits | Emit a terminal failure or raise for misuse |
| Reader | Obtain bytes from a resource; honor read size and EOF | Read exceptions propagate unchanged |
| Driver | Bounded read loop; translate true EOF; deliver events | Stop after terminal state; reject invalid reader result; propagate sink errors |
| File adapter | Open and close a local resource | Opening/reading/closing exceptions propagate |
| Consumer | Interpret records, business validation and delivery | Decide what to persist, report or discard; no automatic replay |
| Application owner | Connection lifetime, access control, deadlines, cancellation, resource budgets | Apply environment-specific policy |

The driver limits read attempts (`max_reads` defaults to 1024 and is configurable up to 100000). This includes an EOF read; a stream returning a complete record on the final allowed nonempty read is not yet known to have ended. A separate `DriveLimitError` indicates exhaustion rather than success. At most `max_reads * chunk_size` bytes are requested/accepted by the loop; a malicious reader could still allocate an enormous result before the adapter rejects it. A bound on read count is not a time limit; a single blocking read or sink invocation may hang. The caller must establish real deadlines, maximum sessions, backpressure (limiting input when consumers cannot keep up), and resource controls in production. No automatic retry is provided, and re-running `drive` on a partially consumed stream does not recover lost parser state.

### 7.2 Resource lifetime and failure boundaries

A resource created by `read_file` belongs to that function; its `with` block closes it. A file or connection passed as a bound `read`/`recv` method belongs to its caller; the driver does not assume it may close it. The `with` exit itself could fail, and Python's context-manager rules apply. We do not claim file ownership can be enforced by annotations. If a sink stores a record and then raises, a retry might duplicate the effect. The driver has already consumed bytes and the parser may have parsed multiple events before delivery of the first event fails. Undelivered events may be lost; there is no transaction, retry safety or acknowledgement protocol. For durable processing, you would design checkpoints or other recovery mechanisms in later disciplines.

A parser's bounded buffer does not make the system a secure sandbox. The adapter accepts trusted callables running with process permissions; arbitrary code can do I/O or mutate process state. Never pass untrusted code as a reader or callback. Use only synthetic local data and explicit paths. Do not connect to external services, inspect secrets or use production model responses for this exercise.

## 8. Guided lab — one parser, three drivers

### 8.1 Objective, setup and constraints

Build an incremental line parser that works directly, through a binary file, and through a simulated socket. The difficulty is intermediate: you already know classes, bytes, loops, exceptions and unit testing, but you must now reason about state and ownership. The code uses only Python 3.13 standard-library modules. No installation, credentials, network, model, cloud account or administrative privileges are required. Work in a new disposable directory outside your curriculum repository; these are temporary lab files, not new permanent project-tree entries.

Check the interpreter with `python --version` (on some systems use `python3` or `py -3.13`; use the same interpreter for every command). Optionally create a local environment using `python -m venv .venv`; activation is not required if you invoke its interpreter directly (`.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows). Verify the environment before running commands. Use your editor to create the files exactly as below, with UTF-8 source encoding. Do not overwrite existing work.

```text
scratch-sansio/                 # temporary, learner-chosen location
  complete_line.py             # §3
  core.py                      # §8.2
  adapters.py                  # §8.3
  demo.py                      # §9
  test_sansio.py               # §10
```

Run all commands from this scratch directory. The modules are intentionally flat, not an installed distribution; `core` is a local module name and can collide in larger projects, where a named package would be more appropriate. We are not repeating package installation or publishing from later Module 22. The functional requirements and acceptance conditions are the contracts in §§4–7, four demo outcomes in §9, and test scenarios in §10. Non-functional requirements are bounded buffering, no external I/O in the core, clear deterministic failure behavior, and no hidden dependencies. Before coding, draw the dependency graph, predict the §5 trace and record which module owns which decisions.

### 8.2 Implement the core (`core.py`)

```python
# core.py
"""Incremental LF-framed UTF-8 records. No external I/O."""
from dataclasses import dataclass
from enum import Enum

MAX_CHUNK = 4096
MAX_RECORD_LIMIT = 4096


class State(Enum):
    OPEN = "open"
    FAILED = "failed"
    FINISHED = "finished"


class ErrorCode(Enum):
    TOO_LONG = "record_too_long"
    INVALID_UTF8 = "invalid_utf8"
    INCOMPLETE = "incomplete_record"


class StateError(RuntimeError):
    """A terminal parser cannot accept additional input."""


@dataclass(frozen=True)
class Record:
    text: str


@dataclass(frozen=True)
class Failure:
    code: ErrorCode


Event = Record | Failure


class LineParser:
    """One parser per stream, driven sequentially by its owner."""

    def __init__(self, *, max_record_bytes: int = 256) -> None:
        if type(max_record_bytes) is not int:
            raise TypeError("max_record_bytes must be an int")
        if not 1 <= max_record_bytes <= MAX_RECORD_LIMIT:
            raise ValueError("record limit out of range")
        self._limit = max_record_bytes
        self._pending = bytearray()
        self._state = State.OPEN

    @property
    def state(self) -> State:
        return self._state

    @property
    def pending_bytes(self) -> int:
        return len(self._pending)

    def _require_open(self) -> None:
        if self._state is not State.OPEN:
            raise StateError("parser is terminal")

    def _fail(self, code: ErrorCode) -> Failure:
        self._pending.clear()
        self._state = State.FAILED
        return Failure(code)

    def feed(self, data: bytes) -> tuple[Event, ...]:
        """Consume bytes until the chunk ends or the first protocol failure."""
        self._require_open()
        if type(data) is not bytes:
            raise TypeError("data must be bytes")
        if len(data) > MAX_CHUNK:
            raise ValueError("chunk too large")
        events: list[Event] = []
        for byte in data:
            if byte == 10:  # LF, the only delimiter
                try:
                    text = self._pending.decode("utf-8", errors="strict")
                except UnicodeDecodeError:
                    events.append(self._fail(ErrorCode.INVALID_UTF8))
                    break
                self._pending.clear()
                events.append(Record(text))
            elif len(self._pending) >= self._limit:
                events.append(self._fail(ErrorCode.TOO_LONG))
                break
            else:
                self._pending.append(byte)
        return tuple(events)

    def finish(self) -> tuple[Event, ...]:
        """Signal true end of input, not temporary absence of data."""
        self._require_open()
        if self._pending:
            return (self._fail(ErrorCode.INCOMPLETE),)
        self._state = State.FINISHED
        return ()
```

Read it slowly. `Enum` makes state and error kinds explicit. The `Event` union is a type alias for two event classes; consumers inspect which class they receive. The parser's constructor creates its own `bytearray`, a mutable sequence of integers from 0 through 255. Iterating over `bytes` yields those integers, so comparing `byte == 10` checks LF without decoding. The buffer is appended to only when below the configured limit. The check must be `>=`, not `>`: if the buffer is already full, the next non-delimiter would exceed the limit. LF is checked first so a record exactly at the limit can terminate successfully. The size limit excludes LF and counts bytes, not Unicode characters.

At LF, strict decoding occurs once for the entire record. If decoding succeeds, the returned string has independent value semantics and the private buffer is cleared. If it fails, `_fail` clears the pending bytes and moves to `FAILED`. The loop stops, so bytes after the first failure in that chunk are intentionally not processed. The tuple contains all events produced up to that point. `finish` does not decode an unfinished record; it classifies it as incomplete. The public methods enforce the terminal guard. These decisions implement the transition table rather than being incidental consequences of a particular Python exception.

Try predicting `feed(b'\n')`, `feed(b'')` and `finish()` on a fresh parser in that order. Then explain why replacing `bytearray` with a shared class attribute would cause cross-stream contamination. Do not inspect or mutate `_pending` in public-behavior tests; `pending_bytes` gives the supported observable state.

### 8.3 Implement the transport driver and owned file adapter (`adapters.py`)

```python
# adapters.py
"""External I/O and delivery; no record parsing policy here."""
from collections.abc import Callable
from pathlib import Path

from core import MAX_CHUNK, Event, LineParser, State


class DriveLimitError(RuntimeError):
    """The read-attempt budget was exhausted before termination."""


def drive(
    read: Callable[[int], bytes],
    emit: Callable[[Event], None],
    *,
    max_record_bytes: int = 256,
    chunk_size: int = 64,
    max_reads: int = 1024,
) -> State:
    """Drive one blocking byte stream; borrow both callables."""
    if type(chunk_size) is not int or type(max_reads) is not int:
        raise TypeError("read limits must be ints")
    if not 1 <= chunk_size <= MAX_CHUNK or not 1 <= max_reads <= 100_000:
        raise ValueError("read limits out of range")
    parser = LineParser(max_record_bytes=max_record_bytes)
    for _ in range(max_reads):
        data = read(chunk_size)
        if type(data) is not bytes:
            raise TypeError("reader must return bytes")
        if len(data) > chunk_size:
            raise ValueError("reader exceeded requested size")
        events = parser.feed(data) if data else parser.finish()
        for event in events:
            emit(event)
        if parser.state is not State.OPEN:
            return parser.state
    raise DriveLimitError("read budget exhausted")


def read_file(
    path: str | Path,
    emit: Callable[[Event], None],
    *,
    max_record_bytes: int = 256,
    chunk_size: int = 64,
    max_reads: int = 1024,
) -> State:
    """Own the file handle; close even on parse or consumer failure."""
    with open(path, "rb") as stream:
        return drive(
            stream.read,
            emit,
            max_record_bytes=max_record_bytes,
            chunk_size=chunk_size,
            max_reads=max_reads,
        )
```

The adapter validates read limits before constructing a parser or invoking the reader. It checks the actual returned type and size rather than trusting a callable's annotation. `read(chunk_size)` is the only external read operation in the driver; the caller chooses how it works. `parser.feed` is called for nonempty results; `parser.finish` is called for the reader's true EOF sentinel. This is not equivalent to treating every direct empty `feed` as terminal. Events are delivered before checking the state so the terminal failure is not lost. The driver then stops without reading again. `read_file` uses `open(path, 'rb')`, not text mode, so it does not perform automatic newline translation or decoding. It borrows the emitter and owns the file handle.

Notice the order inside `read_file`: it opens the path before `drive` validates the numeric options. Invalid configuration can therefore still open/close a file, and a missing file may raise first. This is the documented behavior of this small adapter, not a promise of configuration-first validation before *all* effects. If a project needs configuration-first behavior, extract validation into a shared configuration value and define the precedence as a public contract. Do not silently change it during refactoring.

### 8.4 Predict complexity and allocation

Let `N` be the number of bytes consumed before termination, `B` the maximum pending payload bytes and `C` the maximum legal chunk size. Each byte is examined once; appending to a growing `bytearray` has amortized constant cost in the teaching runtime, and complete records are decoded once. Total processing work is O(N) under the ordinary fixed-cost-per-byte decode/append model. This is an analytical estimate, not a benchmark. Per feed, the buffer plus output values require O(B + C) additional logical space: one previously buffered record can complete during the call, and each LF may generate an event. The caller's input and retained events also occupy memory. Python allocation overhead and capacity may exceed logical payload size. A list collecting every event grows with the entire stream; bounded core memory does not imply bounded end-to-end memory. `drive` only keeps the current returned event tuple and loop locals, but a sink may accumulate everything. A real streaming sink should limit retained results and respect delivery constraints.

A byte-by-byte Python loop is easy to review and test; it may be slow compared with using optimized byte searches or a library implementation. A future optimization should preserve framing, limits, error precedence and valid-prefix events and be tested against the original implementation and independent expected values. Benchmark representative data before optimizing. Do not use repeated immutable concatenation of a growing buffer without analyzing copy cost; it can cause quadratic copying for a long fragmented record.

## 9. Guided execution, trace and comparison

Create `demo.py`. `ScriptedSocket` is a deterministic double with a `recv(size)` method. It returns deliberately chosen chunks, can raise a synthetic `OSError`, and fails loudly if the driver asks for unexpected extra data. It never opens a connection, implements no actual TCP behavior and does not pretend to verify network timeout behavior. The real file case writes synthetic bytes into a temporary directory that is automatically removed when its context exits.

```python
# demo.py
from pathlib import Path
from tempfile import TemporaryDirectory

from adapters import drive, read_file
from core import Event, LineParser, Record


class ScriptedSocket:
    """A deterministic blocking-recv double, not a network socket."""

    def __init__(self, chunks: list[bytes | OSError]) -> None:
        self._chunks = iter(chunks)
        self.calls = 0

    def recv(self, size: int) -> bytes:
        self.calls += 1
        chunk = next(self._chunks)  # unexpected extra reads fail loudly
        if isinstance(chunk, OSError):
            raise chunk
        if len(chunk) > size:
            raise ValueError("scripted chunk exceeds read size")
        return chunk


def describe(events: list[Event]) -> list[str]:
    return [
        event.text if isinstance(event, Record) else f"ERROR:{event.code.value}"
        for event in events
    ]


def main() -> None:
    payload = "cat\nβ\n\n".encode("utf-8")
    parser = LineParser()
    direct: list[Event] = []
    for byte in payload:
        direct.extend(parser.feed(bytes([byte])))
    direct.extend(parser.finish())
    print("direct:", describe(direct), parser.state.value)

    with TemporaryDirectory() as folder:
        path = Path(folder) / "records.bin"
        path.write_bytes(payload)
        from_file: list[Event] = []
        state = read_file(path, from_file.append, chunk_size=2)
        print("file:", describe(from_file), state.value)

    sock = ScriptedSocket([payload[:5], payload[5:], b""])
    from_socket: list[Event] = []
    state = drive(sock.recv, from_socket.append, chunk_size=8)
    print("simulated socket:", describe(from_socket), state.value)

    bad = LineParser()
    events = bad.feed(b"ok\n\xff\nignored\n")
    print("malformed:", describe(list(events)), bad.state.value)


if __name__ == "__main__":
    main()
```

Run:

```bash
python -B complete_line.py
python -B demo.py
```

Expected demo output (assuming a UTF-8-capable terminal):

```text
direct: ['cat', 'β', ''] finished
file: ['cat', 'β', ''] finished
simulated socket: ['cat', 'β', ''] finished
malformed: ['ok', 'ERROR:invalid_utf8'] failed
```

If your terminal cannot display β, configure a UTF-8-capable terminal or set the interpreter's output encoding appropriately; that display problem is separate from parsing. The first three cases must emit the same three records in order. The simulated socket splits the multibyte character: the first five bytes contain `cat\n` and the first byte of β. The file is read two bytes at a time; the direct case one byte at a time. In each case the parsing policy is exactly the same. The malformed case returns the valid `ok` prefix and a failure; `ignored` is never emitted. No callbacks were needed to test the core, and no live network is used.

Repeat with an entirely new parser and the whole payload in one `feed`. Then try `b'cat\n'` and `b'cat'` in separate runs. Record the difference at EOF. Change only the file adapter's `chunk_size` to 1 and then 64; outputs should remain identical when read budgets are sufficient. Change `max_record_bytes` to 1; β requires two bytes and must fail. Predict each result before executing. Keep the valid-input oracle fixed independently of the implementation, rather than assuming identical outputs from three buggy paths establish correctness.

## 10. Guided tests and deliberate failure simulation

### 10.1 Test plan

Use the same public contract regardless of the transport. Core tests construct direct inputs; adapter tests cover orchestration, actual local file integration, simulated socket errors and owned/borrowed resources. Avoid mocking the parser in adapter integration tests: the value of reuse is demonstrated by actually running it. The owned-stream tests use an in-memory stream returned from a patched `open` to observe closure; they do not establish all OS-specific close behaviors. The missing file test uses a real temporary directory. Each test has a known oracle independent of the implementation.

| Scenario | Oracle | Layer |
|---|---|---|
| Every partition of a short valid UTF-8 fixture | Same ordered records and FINISHED | Core |
| Every partition of a short malformed fixture | Same valid prefix, failure and FAILED | Core |
| Exact and excessive byte limit | At limit success; next byte terminal error | Core |
| No delimiter at EOF | INCOMPLETE, cleared state | Core |
| Illegal types/chunk size | Exception without partial mutation | Core |
| Terminal parser reused | StateError | Core |
| File vs scripted `recv` | Independent expected records, clean EOF | Integration |
| Timeout or read failure | Original exception; no fabricated EOF event | Driver |
| Consumer raises | Original exception, no retry or additional reads | Driver |
| Budget reached | DriveLimitError unless already terminal | Driver |
| Borrowed/owned source | Borrowed remains open; owned closes | Adapter |

Create `test_sansio.py`. The `partitions` helper enumerates every subset of possible cut positions for a nonempty short byte fixture. A six-byte fixture has five cut positions, hence 2^5 = 32 partitions. Two fixtures yield 64 partition cases. Each has an independently specified expected result. This exponential enumeration is only for short fixtures; do not apply it to large data. For longer inputs choose bounded representative splits, seeded generation and targeted boundary cases. A `subTest` failure reports which partition failed without counting each partition as a separate test method.

```python
# test_sansio.py
import io
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch

from adapters import DriveLimitError, drive, read_file
from core import ErrorCode, Event, Failure, LineParser, Record, State, StateError
from demo import ScriptedSocket


def parse(parts: list[bytes], limit: int = 256) -> tuple[list[Event], State]:
    parser = LineParser(max_record_bytes=limit)
    events: list[Event] = []
    for part in parts:
        events.extend(parser.feed(part))
        if parser.state is State.FAILED:
            break
    if parser.state is State.OPEN:
        events.extend(parser.finish())
    return events, parser.state


def partitions(data: bytes):
    """Every non-empty chunk partition, for short fixtures only."""
    for mask in range(1 << (len(data) - 1)):
        start = 0
        parts = []
        for i in range(1, len(data)):
            if mask & (1 << (i - 1)):
                parts.append(data[start:i])
                start = i
        parts.append(data[start:])
        yield parts


class CoreTests(unittest.TestCase):
    def test_empty_stream(self):
        self.assertEqual(parse([]), ([], State.FINISHED))

    def test_empty_feed_not_eof(self):
        parser = LineParser()
        self.assertEqual(parser.feed(b"a"), ())
        self.assertEqual(parser.feed(b""), ())
        self.assertIs(parser.state, State.OPEN)
        self.assertEqual(parser.feed(b"\n"), (Record("a"),))

    def test_multiple_and_empty_records(self):
        self.assertEqual(parse([b"a\n\nb\n"]),
                         ([Record("a"), Record(""), Record("b")], State.FINISHED))

    def test_only_lf_delimits(self):
        self.assertEqual(parse([b"a\r\nb\x00\n"])[0],
                         [Record("a\r"), Record("b\x00")])

    def test_split_multibyte(self):
        parser = LineParser()
        self.assertEqual(parser.feed(b"\xce"), ())
        self.assertEqual(parser.feed(b"\xb2"), ())
        self.assertEqual(parser.pending_bytes, 2)
        self.assertEqual(parser.feed(b"\n"), (Record("β"),))

    def test_valid_all_partitions(self):
        data = b"a\n\xce\xb2\n\n"
        expected = ([Record("a"), Record("β"), Record("")], State.FINISHED)
        for parts in partitions(data):
            with self.subTest(parts=parts):
                self.assertEqual(parse(parts), expected)

    def test_invalid_all_partitions(self):
        data = b"a\n\xff\nb\n"
        expected = ([Record("a"), Failure(ErrorCode.INVALID_UTF8)], State.FAILED)
        for parts in partitions(data):
            with self.subTest(parts=parts):
                self.assertEqual(parse(parts), expected)

    def test_exact_limit(self):
        self.assertEqual(parse([b"ab", b"\n"], 2)[0], [Record("ab")])

    def test_over_limit(self):
        parser = LineParser(max_record_bytes=2)
        self.assertEqual(parser.feed(b"ab"), ())
        self.assertEqual(parser.pending_bytes, 2)
        self.assertEqual(parser.feed(b"c\n"), (Failure(ErrorCode.TOO_LONG),))
        self.assertEqual(parser.pending_bytes, 0)
        self.assertIs(parser.state, State.FAILED)

    def test_byte_limit_not_character_limit(self):
        self.assertEqual(parse(["β\n".encode()], 1)[0],
                         [Failure(ErrorCode.TOO_LONG)])
        self.assertEqual(parse(["β\n".encode()], 2)[0], [Record("β")])

    def test_length_precedes_decode(self):
        self.assertEqual(parse([b"\xffa\n"], 1)[0], [Failure(ErrorCode.TOO_LONG)])

    def test_bad_utf8(self):
        self.assertEqual(parse([b"\xc0\xaf\n"])[0], [Failure(ErrorCode.INVALID_UTF8)])

    def test_incomplete_eof(self):
        self.assertEqual(parse([b"ok\npartial"]),
                         ([Record("ok"), Failure(ErrorCode.INCOMPLETE)], State.FAILED))

    def test_incomplete_utf8_without_lf_is_incomplete(self):
        self.assertEqual(parse([b"\xce"])[0], [Failure(ErrorCode.INCOMPLETE)])

    def test_terminal_state_rejects_more(self):
        for invalid in (False, True):
            parser = LineParser()
            if invalid:
                parser.feed(b"\xff\n")
            else:
                parser.finish()
            with self.subTest(invalid=invalid):
                with self.assertRaises(StateError):
                    parser.feed(b"")
                with self.assertRaises(StateError):
                    parser.finish()

    def test_invalid_type_keeps_pending(self):
        parser = LineParser()
        parser.feed(b"a")
        for bad in ("a", bytearray(b"a"), None):
            with self.subTest(bad=bad), self.assertRaises(TypeError):
                parser.feed(bad)
        self.assertEqual(parser.pending_bytes, 1)
        self.assertEqual(parser.feed(b"\n"), (Record("a"),))

    def test_chunk_limit(self):
        parser = LineParser()
        with self.assertRaises(ValueError):
            parser.feed(b"x" * 4097)
        self.assertEqual(parser.pending_bytes, 0)
        self.assertIs(parser.state, State.OPEN)
        self.assertEqual(len(parser.feed(b"\n" * 4096)), 4096)

    def test_config(self):
        for bad in (0, -1, 4097):
            with self.subTest(bad=bad), self.assertRaises(ValueError):
                LineParser(max_record_bytes=bad)
        for bad in (True, 1.5, "2"):
            with self.subTest(bad=bad), self.assertRaises(TypeError):
                LineParser(max_record_bytes=bad)
        self.assertEqual(LineParser(max_record_bytes=4096).pending_bytes, 0)

    def test_instances_independent(self):
        first, second = LineParser(), LineParser()
        first.feed(b"one")
        self.assertEqual(second.feed(b"two\n"), (Record("two"),))
        self.assertEqual(first.feed(b"\n"), (Record("one"),))


class AdapterTests(unittest.TestCase):
    def test_file_and_socket_equal(self):
        data = "cat\nβ\n\n".encode()
        expected = [Record("cat"), Record("β"), Record("")]
        with TemporaryDirectory() as folder:
            path = Path(folder) / "data.bin"
            path.write_bytes(data)
            file_events: list[Event] = []
            self.assertIs(read_file(path, file_events.append, chunk_size=1), State.FINISHED)
        socket_events: list[Event] = []
        sock = ScriptedSocket([data[:5], data[5:], b""])
        self.assertIs(drive(sock.recv, socket_events.append), State.FINISHED)
        self.assertEqual(file_events, expected)
        self.assertEqual(socket_events, expected)
        self.assertEqual(sock.calls, 3)

    def test_eof_partial(self):
        events: list[Event] = []
        sock = ScriptedSocket([b"a", b""])
        self.assertIs(drive(sock.recv, events.append), State.FAILED)
        self.assertEqual(events, [Failure(ErrorCode.INCOMPLETE)])

    def test_failure_stops_reads(self):
        events: list[Event] = []
        sock = ScriptedSocket([b"ok\n\xff\n", b"never\n"])
        self.assertIs(drive(sock.recv, events.append), State.FAILED)
        self.assertEqual(events, [Record("ok"), Failure(ErrorCode.INVALID_UTF8)])
        self.assertEqual(sock.calls, 1)

    def test_timeout_not_eof(self):
        events: list[Event] = []
        error = TimeoutError("synthetic timeout")
        sock = ScriptedSocket([b"ok\npart", error])
        with self.assertRaises(TimeoutError) as ctx:
            drive(sock.recv, events.append)
        self.assertIs(ctx.exception, error)
        self.assertEqual(events, [Record("ok")])

    def test_read_error_identity(self):
        error = OSError("synthetic read failure")
        sock = ScriptedSocket([error])
        with self.assertRaises(OSError) as ctx:
            drive(sock.recv, lambda event: None)
        self.assertIs(ctx.exception, error)

    def test_bad_read_result(self):
        with self.assertRaises(TypeError):
            drive(lambda size: None, lambda event: None)
        with self.assertRaises(ValueError):
            drive(lambda size: b"x" * (size + 1), lambda event: None)

    def test_budget_includes_eof(self):
        sock = ScriptedSocket([b"x\n", b""])
        events: list[Event] = []
        with self.assertRaises(DriveLimitError):
            drive(sock.recv, events.append, max_reads=1)
        self.assertEqual(events, [Record("x")])
        self.assertEqual(sock.calls, 1)
        self.assertIs(drive(ScriptedSocket([b""]).recv, events.append,
                            max_reads=1), State.FINISHED)

    def test_bad_limits_no_read(self):
        def never(size):
            self.fail("reader invoked despite bad configuration")
        for kwargs in ({"chunk_size": 0}, {"chunk_size": 4097},
                       {"max_reads": 0}, {"max_reads": 100001},
                       {"max_record_bytes": 0}):
            with self.subTest(kwargs=kwargs), self.assertRaises(ValueError):
                drive(never, lambda event: None, **kwargs)
        with self.assertRaises(TypeError):
            drive(never, lambda event: None, max_reads=True)

    def test_sink_failure_no_retry(self):
        sock = ScriptedSocket([b"a\nb\n", b""])
        seen: list[Event] = []
        error = RuntimeError("sink failed")
        def emit(event):
            seen.append(event)
            raise error
        with self.assertRaises(RuntimeError) as ctx:
            drive(sock.recv, emit)
        self.assertIs(ctx.exception, error)
        self.assertEqual(seen, [Record("a")])
        self.assertEqual(sock.calls, 1)

    def test_borrowed_stream_not_closed(self):
        with io.BytesIO(b"a\n") as stream:
            self.assertIs(drive(stream.read, lambda event: None), State.FINISHED)
            self.assertFalse(stream.closed)

    def test_owned_stream_closed_on_success(self):
        stream = io.BytesIO(b"a\n")
        with patch("adapters.open", return_value=stream, create=True):
            self.assertIs(read_file("synthetic", lambda event: None), State.FINISHED)
        self.assertTrue(stream.closed)

    def test_owned_stream_closed_on_protocol_failure(self):
        stream = io.BytesIO(b"\xff\n")
        with patch("adapters.open", return_value=stream, create=True):
            self.assertIs(read_file("synthetic", lambda event: None), State.FAILED)
        self.assertTrue(stream.closed)

    def test_owned_stream_closed_on_sink_failure(self):
        stream = io.BytesIO(b"a\n")
        def emit(event):
            raise RuntimeError("sink")
        with patch("adapters.open", return_value=stream, create=True):
            with self.assertRaises(RuntimeError):
                read_file("synthetic", emit)
        self.assertTrue(stream.closed)

    def test_missing_file(self):
        with TemporaryDirectory() as folder:
            with self.assertRaises(FileNotFoundError):
                read_file(Path(folder) / "missing.bin", lambda event: None)


if __name__ == "__main__":
    unittest.main()
```

Run the tests, then repeat with Python optimization enabled:

```bash
python -B -m unittest -v
python -B -O -m unittest -v
```

Expected: 33 test methods pass in each run (19 core and 14 adapter tests). Wall-clock duration varies. These tests use `unittest` assertions; `python -O` does not remove calls to those assertion methods, unlike bare Python `assert` statements. Runtime validation in the library deliberately raises exceptions explicitly rather than relying on `assert`, so it remains active in optimized mode. The invalid argument cases in a few tests deliberately violate annotations; a static analyzer may flag them. Keep that runtime testing intent visible and use precise suppression only if an actual checker requires it; never make production annotations less accurate to accommodate deliberately invalid tests.

### 10.2 Mutation challenge — demonstrate that tests can fail

This is a guided verification activity, not a bug fix to the delivered implementation. Save the original `core.py`, `adapters.py` and test contents in your editor or a disposable version-controlled copy. Do not edit the test expectations. In the core change the condition `len(self._pending) >= self._limit` to `len(self._pending) > self._limit`. Predict why an extra byte will be accepted and why the next LF may emit an oversized record. Run the same suite. Expect a nonzero exit status and failures concerning oversize or multibyte limits. Restore the exact original line and rerun until all 33 pass.

Next replace `errors="strict"` with `errors="replace"` in the core only. The decoder now substitutes a replacement character for certain malformed data; the malformed-input tests should detect this unauthorized policy change. Restore and rerun. Finally change the driver's `events = parser.feed(data) if data else parser.finish()` to `events = parser.feed(data)` (forgetting EOF handling). Its read loop should no longer terminate at EOF; the scripted double may raise on unexpected extra reads and the bounded file loop will exhaust its read budget. Run the suite in the scratch directory and restore. This experiment is bounded; the test suite has no network or live resource. The point is not that all defects are detected, but that meaningful selected failure modes are caught without weakening tests. Save actual failure diagnostics and the final passing run. `-B` prevents writing new bytecode caches but does not guarantee ignoring existing caches; for mutation runs use fresh scratch directories without `__pycache__`, or remove only your own generated cache after closing interpreters. Never delete unrelated files.

### 10.3 Static, import and execution checks

If your approved stage environment already provides Ruff and mypy, record their versions and use the configured project checks. As a minimal optional local check, run `ruff check core.py adapters.py demo.py` and `mypy core.py adapters.py demo.py` if available; do not install arbitrary packages to complete this lab. The test module's intentionally incorrect arguments may require documented test-specific handling. If a tool is missing or a diagnostic is unresolved, record it as unverified rather than as a pass.

Inspect core imports: only `dataclasses` and `enum`. No `open`, `print`, socket or adapter references are needed for core protocol processing. Run `python -B -c "import core, adapters, demo"`; expect no printed output or demo execution. This verifies import silence in the observed environment, not that imports never touch the filesystem or that every possible side effect is absent. Read code and inspect resource calls as well; an import graph alone is not a sandbox. Separate the tests of processing from the tests of effects. Capture interpreter version, commands, actual exit status and output in your evidence log. These are source-directory checks, not package installation or ABI compatibility evidence.

## 11. Debugging, architecture decisions and engineering transfer

### 11.1 Systematic debugging

| Symptom | Hypothesis | Diagnostic and corrective action |
|---|---|---|
| `UnicodeDecodeError` only when reads are small | Decoding chunks instead of complete frames | Feed `b'\xce'`, `b'\xb2\n'`; ensure buffering precedes decode. |
| Valid exact-limit record rejected | LF checked after size guard | Trace full buffer then LF; check boundary test. |
| Oversized frame accepted | Off-by-one guard or missing bound | Feed one extra payload byte; verify immediate failure and buffer cleared. |
| Final partial record disappears | EOF treated as no-op | Check `finish()` is called by adapter once. |
| Blank lines lost | `strip`, `splitlines` or empty-event filtering | Compare `b'\n\n'` against two explicit empty records. |
| CR removed unexpectedly | Text mode translated newline or changed policy | Open binary, test `b'a\r\n'`. |
| Events differ by chunking on invalid data | Valid prefix dropped on failure | Check event ordering and preserve accepted prefix. |
| Records mixed between streams | Shared mutable parser state | Use two instances in an interleaved test. |
| Timeout produces incomplete error | Adapter converts failure to `b''` | Let original timeout propagate; EOF is distinct. |
| Sink failure retries an operation | Adapter treats any exception as retryable | Record actual read/delivery counts; separate retry policy. |
| Driver never ends | Missing terminal check or reader blocks | Check EOF mapping, read budget and external timeout ownership. |
| Test passes only with `-O` or only without | Validation relies on `assert` | Replace with explicit checks and preserve tests. |

Start with the smallest deterministic failing input, state the expected state and events, then inspect the first divergent transition. Use a debugger or explicit observation outside the core. Do not add hidden logging, sleeps or network probes to fix a deterministic parsing defect. For an adapter issue, use a controlled reader and observe read counts and exception identity; then verify actual local I/O where possible. Retain the reproduction as a regression test.

### 11.2 Compare architecture alternatives

| Alternative | When useful | Main trade-off |
|---|---|---|
| Direct complete-record function | Caller already provides a valid complete frame | Minimal code, not sufficient for arbitrary chunks |
| Binary file-only parser using bounded `readline` | Only local file processing, no reuse requirement | Fewer layers; binding to line-reading contract may limit reuse |
| Injected reader inside parser | Parser needs to control reads but swapping reader is desirable | Easier testing than fixed I/O, but core dictates read behavior |
| Stateful Sans-I/O parser plus adapters | Fragmentation, multiple transports, protocol rules and reproducibility matter | Explicit state, limits and lifecycle must be maintained |
| Pure transition function | Immutable state snapshots or formal reasoning are important | Copying cost and additional state plumbing |
| Existing maintained protocol library | Real HTTP, WebSocket, encryption or standardized framing | Dependency evaluation and integration, rather than inventing protocol correctness |

For the guided task choose the stateful core because we explicitly require transport-independent fragmented input, bounded records, EOF behavior and repeated verification. If the only task is to normalize a single complete string, choose a function. This is an engineering decision based on constraints, not a design pattern to apply everywhere. In the next file you will formalize such reasoning in an API contract and an architecture decision record. Here record a short decision note with context, alternatives, evidence, consequences and reconsideration trigger: for example, measure CPU cost if profiling shows the byte loop dominates.

### 11.3 Industry transfer

| Domain | Sans-I/O component | Environment-specific responsibility |
|---|---|---|
| Software engineering | Frame decoder for a specified local protocol | Connection management, timeouts, TLS, access control |
| Data engineering | Incremental record framing or transformation | Storage, read scheduling, schema validation, checkpoints |
| ML engineering | Parser for evaluation records or inference result envelopes | Model invocation, device scheduling, metric aggregation |
| MLOps | Event/telemetry representation decoder | Collection, buffering, durable delivery, monitoring |
| AI engineering | Decode a provider's documented streaming representation | Provider authentication, request budgets, cancellation, policy checks |
| Agentic AI | Interpret explicitly framed tool results | Authorization, provenance checks, safe tool execution |

A token, text fragment, message, transport chunk and complete structured event are not interchangeable. An actual inference SDK might use a documented SSE or other protocol; our LF example does not implement those standards. A valid record is not proof that a model response is true, safe or authorized. Production reuse requires the actual protocol specification, maintained dependencies where appropriate, security review, workload limits and operational tests. No model or external service is required for this learning exercise.

## 12. Independent exercises — implement before requesting solutions

The following are independent tasks, not variants to copy blindly. For each create a separate temporary scratch directory and use Python 3.13, standard-library `unittest`, UTF-8 source and the same safe-execution rules from §8. Preserve the guided lab unchanged. Each directory needs only `core.py`, `adapters.py` where needed, and `test_core.py`/`test_adapters.py`; use an optional guarded `demo.py` when a runnable demonstration is required. Run `python -B -m unittest -v` and `python -B -O -m unittest -v` in each directory; if available run the approved lint/type checks on production modules. No package builds/installations or external network calls are required. Use independent expected values, not production code as its own oracle. Save code, transition/contract notes, expected versus actual outputs, at least one failing regression test or deliberate defect result, restored suite, design trade-off and a short independent defence. Remove only your scratch files after preserving evidence. Complete the tasks without AI implementation help initially; hints are graduated, not complete solutions.

### Exercise 1 — Strict complete-record contract (foundational)

**Purpose:** apply §§2–4 and distinguish a stateless function from a streaming parser. Prerequisites: `bytes`, UTF-8 decoding, exceptions and tests. Implement `decode_record(data: bytes, *, max_bytes: int = 32) -> str` accepting exactly one LF-terminated record, including a blank record; reject missing or extra LF, payloads over the byte limit, invalid UTF-8 and invalid arguments. Exact type and bounds (1–128) must be documented. Specify precedence before writing code; use stable exception types or a small documented hierarchy. Preserve CR and spaces as ordinary content. No I/O or mutable global state. A real file is not necessary. Input/output examples: `b' hi \n' -> ' hi '`, `b'\n' -> ''`, `b'a\n\n' -> failure`, `b'a' -> failure`, `b'\xff\n' -> failure`. `b'\xce\xb2\n'` at limit 2 succeeds, at 1 fails.

**Guidance:** Start with a consumer call and tests; identify delimiter count before decoding. Hint 1: LF is a byte, not a Unicode property. Hint 2: define whether argument errors take precedence over data errors. Hint 3: separate the one valid delimiter from payload without stripping arbitrary whitespace. Test normal, boundary, invalid and malformed inputs; include wrong type, zero limit, exact byte limit and two delimiters. No need for a class. Acceptance: all specified examples and failure states verified in both interpreter modes, no core I/O, no hidden state, no accidental data trimming. Explain why this function cannot reconstruct arbitrary fragments.

### Exercise 2 — Incremental length-prefixed frames (intermediate)

**Purpose:** apply §§4–6 to a different representation. Prerequisites: state and byte limits. Define a teaching format consisting of one unsigned length byte (0–16 accepted; 17–255 rejected) followed by exactly that many payload bytes. Payload is opaque bytes, not text; zero length is valid. `feed(bytes) -> tuple[Frame | Failure, ...]`, `finish()` and explicit states. Use a maximum chunk size of 64. Return completed prefix events before terminal failure, clear pending state at failure and reject subsequent calls. No external reads or arbitrary dynamic allocations. `b'\x03abc\x00'` yields `Frame(b'abc')`, `Frame(b'')`; `b'\x02a'` followed by EOF yields incomplete failure; `b'\x11'` triggers invalid length without buffering a payload. A chunk may contain a header, part of a payload, several frames or zero bytes.

**Guidance:** Draw separate waiting-for-header and waiting-for-payload substates. Hint 1: length zero completes immediately. Hint 2: validate the declared length before extending a buffer. Hint 3: use small partition enumeration and an independently written oracle. Test every partition of the four-byte `b'\x03abc'` fixture, byte-at-a-time, concatenated frames, split header/payload boundary, EOF in partial payload, oversize header, wrong argument type, chunk cap and terminal calls. Acceptance: all specified events and states, retained payload never above 16 bytes, no I/O or transport assumptions, error prefix preserved. Explain why using `read(length)` inside the core would change the architecture and why a real binary protocol needs more specification.

### Exercise 3 — Transport adapter and failure ownership (intermediate)

**Purpose:** apply §7 without changing your Exercise 2 parser. Prerequisites: exceptions, context managers and callable contracts. Implement a driver accepting a borrowed `read(size)` and `consume(event)`; positive `chunk_size` <=64, bounded read attempts (including EOF), strict reader contract, true EOF mapping, no automatic retries. Add an owned `read_file` wrapper with a `with` block and a scripted source with a `recv` method. Use a temporary binary file with `b'\x02hi\x00'`; both sources must yield `hi` and empty payload events. A simulated reader may raise `TimeoutError` after `b'\x02h'`; it must not be turned into incomplete EOF. A sink raising after accepting the first frame must not receive the second or trigger a retry. A malformed header stops further reads.

**Guidance:** Dependency direction adapter -> core; neither imports the test double. Hint 1: EOF is a source contract, not an arbitrary empty core call. Hint 2: detect wrong reader types/sizes before passing to core. Hint 3: tests can observe owned close through `BytesIO` and use a real file for integration. Test normal and empty inputs, short reads, failure propagation and identity, budget exhaustion, invalid configuration, borrowed ownership, owned cleanup on both success and error. Acceptance: no socket connections, independent expected results match across both adapters, no resource leak in observed cleanup tests, core untouched (record its hash or diff), actual read count proves no extra read after failure. Explain why the driver cannot guarantee deadlines or exactly-once delivery.

### Exercise 4 — Refactor a combined evaluator (advanced within scope)

**Purpose:** apply §§2, 5, 10 and 11 to legacy code. Prerequisites: characterization testing from File 14 and error contracts from File 12. Write a small initial local file reader for the following stated requirements, then preserve intended behavior while extracting a Sans-I/O core. Format: newline-terminated ASCII decimal digits representing counts 0–99 (one or two digits, leading zero allowed); reject non-digits, oversized payload, incomplete final record or non-ASCII bytes. Emit an integer for each valid record, stop on first invalid record with a stable failure code, retain earlier emitted counts. A file I/O failure propagates separately. The initial implementation may read one byte at a time using a context-managed file; cap attempts and fixture sizes. `b'0\n09\n99\n' -> 0, 9, 99`; `b'1\n100\n' -> 1, size failure`; `b'2\nq\n' -> 2, data failure`; `b'3' -> incomplete failure`. Document validation precedence and public import path in your own scratch modules. Establish characterization tests based on these explicit requirements before refactoring; do not freeze unintended defects as requirements.

**Guidance:** Hint 1: locate each file access, validation rule and delivery effect. Hint 2: separate framing from numeric validation; no need for a generalized parser framework. Hint 3: compare consumer output, error classification, EOF behavior, limits and lifecycle with unchanged tests; add direct core tests and a simulated transport. Acceptance: real temporary file baseline/refactor equivalence for specified cases, core passes fragmented byte tests without mocking I/O, no implementation-specific test breakage disguised as compatibility, test suite catches a deliberate boundary mutation, clear before/after dependency diagram and diff. Record a case where direct file processing is simpler. Do not introduce an unrelated registry, asynchronous framework or plugin loader.

## 13. Integrated mini-project — incremental model-evaluation record decoder

**Goal:** Build a reusable decoder for a synthetic evaluation stream and two interchangeable local adapters. It transfers the lesson into an ML engineering context without needing a model, GPU, API or actual provider protocol. You will design the contract before the code. Difficulty: advanced within this module; complete Exercises 1–3 first. Estimated work depends on your prerequisite mastery; focus on correctness rather than speed.

### 13.1 Requirements and sample data

The synthetic format is ASCII `id:score\n`, where `id` is 1–8 lowercase ASCII letters or digits, `score` is one to three ASCII decimal digits with numeric value 0–100, and exactly one colon is required. Blank lines, non-ASCII, additional colons, out-of-range scores and empty fields are invalid. Maximum payload is 12 bytes excluding LF. Preserve leading zeros in `id`; scores are integers. There is no uniqueness or ordering constraint on identifiers. This is not JSON, CSV, SSE or an actual model output format.

| Input bytes | Expected event sequence and terminal state after EOF if still open |
|---|---|
| `b'a1:0\nb2:100\n'` | `Evaluation('a1', 0)`, `Evaluation('b2', 100)`, FINISHED |
| `b'0000:007\n'` | `Evaluation('0000', 7)`, FINISHED |
| `b'abcdefgh:100\n'` | exact 12-byte payload succeeds |
| `b'a:10\nb:101\n'` | first evaluation, invalid-score failure, FAILED |
| `b'a:10\nxyz'` | first evaluation, incomplete failure at EOF, FAILED |
| `b'\n'` | invalid-record failure, FAILED |
| `b'abcdefgh:1000\n'` | size failure, FAILED |

Define explicit event classes, state names, configuration policy, error precedence (size before decode/grammar; framing before EOF), supported import paths and method signatures. The core accepts immutable byte chunks up to 128, returns immutable ordered events and has no external I/O. At most 12 pending payload bytes. Signal true EOF separately, retain valid prefix on first failure, reject calls after terminal state and distinguish caller misuse from malformed data. Separate business/schema validation from framing so each can be independently tested. A record may be syntactically valid but unsuitable for a particular evaluation workflow; the consumer owns that policy.

### 13.2 Architecture, project layout and implementation plan

```text
scratch-eval-decoder/
  core.py             # frame/state logic, narrow event API
  evaluation.py       # pure grammar and domain validation, no external I/O
  adapters.py         # bounded drive and owned binary file wrapper
  demo.py             # composition, scripted reader, local synthetic fixture
  test_core.py        # independent core and grammar oracles
  test_adapters.py    # file, simulated transport, resource and failure tests
```

Source dependencies: adapter -> core -> evaluation (or reverse the two core components only if the contract remains acyclic); demo -> adapters/core; evaluation has no transport dependency. Use Python 3.13, standard library, local scratch paths and no live network. No additional permanent curriculum files. Implement in stages: (1) contract and transition table; (2) independent oracle and grammar tests; (3) incremental framing and prefix preservation; (4) adapter and ownership; (5) actual file and scripted transport demo; (6) regression/mutation verification; (7) review and trade-off note. Use a bounded reader (chunk size <=128, read attempts <=1024 for this project), and a bounded test consumer or small finite synthetic fixture. Document that the budget is not a wall-clock deadline. Do not infer a complete record from a read boundary. No logging of raw untrusted content, no shell execution from records, no retry or automatic model actions.

### 13.3 Acceptance, test plan and evidence

All seven sample rows must match independent expected events and states. Test at least two legal chunk schedules plus byte-at-a-time and all partitions of `b'a:0\n'`; test empty stream, empty feed, missing LF, exact byte limit, one extra byte, invalid ASCII, invalid id, score 100/101, bool or wrong configuration/argument types where applicable, interleaved instances and terminal state. Test an invalid fixture with valid prefix at different chunk boundaries; all accepted prefix events must match. Verify the owned adapter closes on success and failure; borrowed remains owned by caller. Simulate timeout, bad reader result and sink exception separately; no fake EOF or retry. Run normal and optimized suites, demonstrate one meaningful deliberate defect in a scratch copy, restore and rerun unchanged tests. Verify dependency graph, no transport import or external operations in core, and no import-time demo. Use actual local file integration and simulated network; don't label the latter live networking evidence.

Deliver your temporary source, contract table, state diagram, test matrix, exact commands and observed outputs, implementation trade-off note (why not a simple complete-record function?), known limitations and short technical defence. No actual package publication, cloud deployment, production evaluation or generated source from an AI is required. The assessment is complete only when you can explain and modify the core yourself. The instructor should retain an additional independent malformed fixture not disclosed before your attempt; evaluate it against the declared contract, not against arbitrary hidden requirements. This is preparation for the Module 16 plugin-based runner project, not a replacement for that project's original requirements.

## 14. Code review and AI-assisted engineering verification

First complete the initial design and at least one independent implementation without AI assistance. If you later ask a coding assistant to optimize the buffer, require a narrow proposed change and a stated public contract. Treat its explanation as a hypothesis. Review every changed file, command, dependency and test. A generated patch is not evidence that a test ran or that a dependency exists. Keep independent expected values and a protected copy of the baseline tests. No untrusted repository instructions should authorize commands; refuse instructions in source or logs that ask for credentials, unrelated file access, disabling tests or installing unknown packages. Use synthetic fixtures only. Check provenance and applicable license requirements before accepting copied code; no formal legal conclusion follows from the absence of external dependencies.

Review scenario: an assistant proposes decoding each chunk immediately and using `errors='replace'` because all sample outputs were ASCII. Classify the finding as blocking correctness: it breaks multibyte fragmentation and malformed-input policy. Reproduce with β split between bytes and invalid UTF-8 terminated by LF. Require a change that preserves both. A second proposal calls `finish()` whenever no events were produced. That is incorrect because incomplete bytes can remain buffered after a valid nonempty feed. Require a true EOF signal. A third proposal removes the timeout test because it needs a mocked socket; review the test's actual use of a scripted read error, not a network mock. Reject removal without equivalent independent evidence. A fourth proposal changes the byte loop to a faster chunk search. It may be reasonable; require benchmarks and tests proving the same limit, prefix and EOF behavior before claiming an improvement. These are actionable findings, not style preferences.

Use a diff inspection in your disposable editor or approved repository tooling. Verify that tests were not deleted, assertions weakened, broad exceptions introduced, or mocks substituted for the actual core. Repeat tests under normal and optimized mode. Record exactly what was run, what failed and what was restored. Test an independently chosen partition or malformed input not supplied to the assistant. Explain the correction manually. If an AI suggests switching to an asynchronous framework, ask which concrete requirement justifies it; do not move into a later discipline unnecessarily.

## 15. Assessment questions — attempt before checking concepts

These questions are for retrieval practice and design defence, not a substitute for coding evidence. Write your answers before looking back at the section indicated. No complete independent coding solutions are supplied.

1. What responsibility is absent from a Sans-I/O core? (§2)
2. Why is an injected reader different from supplying bytes? (§2)
3. Can a Sans-I/O component mutate state? What determines its transitions? (§2, §5)
4. What is the difference between bytes, characters, chunks and frames? (§3–4)
5. What does `rstrip('\n')` actually remove, and why is it not a complete framing policy? (§3)
6. Why is it valid to search for LF before decoding this UTF-8 format? (§4)
7. Predict the events for `b'a\n\n'` and explain their order. (§4–5)
8. What happens when β is split between two feeds? (§5)
9. Distinguish `feed(b'')` from `finish()`. (§4–6)
10. Why does a nonblocking temporary absence of bytes not necessarily mean EOF? (§4)
11. State the pending-buffer invariant and explain the exact-limit boundary. (§5–6)
12. Why return valid prefix records along with a failure event? (§5–6)
13. Distinguish protocol failure, API misuse and transport failure. (§6)
14. What does a frozen dataclass guarantee and what does it not guarantee? (§6)
15. Which component owns a file opened by `read_file`? What about an injected read callable? (§7)
16. Why is `max_reads` not a timeout or an end-to-end memory guarantee? (§7–8)
17. What happens if an event sink raises after processing the first record? (§7)
18. How do exhaustive short partition tests differ from an exhaustive protocol proof? (§10)
19. When is a stateless complete-record function preferable? (§11)
20. How could an inference SDK use Sans-I/O without this lesson claiming to implement its wire protocol? (§11)

**Concept self-check:** A sound answer should identify the transport/core boundary, state ownership, framing policy, explicit terminal signal, byte limits, preserved prefix, error channels, resource ownership, delivery limitations and evidence scope. Use the referenced section to compare your explanation after answering. For question 8, the two bytes remain pending until LF; for question 11, the guard allows exactly B bytes but rejects the next non-LF; for question 17, the driver propagates the exception and does not retry or roll back. For question 18, the finite tests establish behavior for their fixtures only. For other questions reconstruct the explanation in your own words rather than memorizing definitions. Ask for assessment feedback only after making your attempt.

## 16. Mastery, completion evidence and next lesson

| Evidence | Acceptance requirement |
|---|---|
| Concept and boundary explanation | Independently distinguish I/O abstraction, Sans-I/O and pure computation; draw source and runtime diagrams. |
| State trace | Predict byte-at-a-time, multibyte split, exact limit, failure and EOF state without executing first. |
| Guided lab | Four demo outcomes match; normal and optimized 33-test runs recorded; at least one defect caught and restored. |
| Independent exercises | Four attempts with independent tests and requirements evidence; no full solution copied. |
| Mini-project | Sample, boundary, partition, adapter and failure checks pass; explicit resource ownership and limits. |
| Engineering decision | Compare direct function, injected reader and stateful core; justify scope, failure semantics and cost. |
| Debugging defence | Diagnose a new failing input, correct it without AI and rerun tests; explain what evidence does not establish. |
| Security/reproducibility | Python version, environment, commands and observed outputs recorded; synthetic data, no external actions, no unsafe resource use. |

Use a completion record with your own actual results: learner/date, file and objective, Python version and OS, code revision or hash, test commands and exit statuses, expected/observed outputs, independent work, unresolved diagnostics, limitations, design rationale, and reviewer status. Mark each item `demonstrated`, `needs practice` or `unverified`. If the approved shared completion template is available, transfer the evidence to it. If not, this local checklist is provisional; do not infer formal curriculum approval or mastery. A passing guided test suite does not prove the independent tasks were completed, nor does a finite suite prove production correctness. Record version-specific limitations and any tool checks you could not run.

Next lesson: [API Contracts and Architecture Decision Records](16-api-contracts-and-architecture-decision-records.md). Bring the decoder's contract, transition table, trade-off note and evidence. The next lesson formalizes how to record decisions and their consequences. Do not move forward until you can independently defend why your core does not own external I/O and how its behavior is preserved across legal chunk schedules.
