# 14 — API, ABI and Binary Compatibility Fundamentals

**Version:** 1.0 | **Level:** Foundational — integrated systems understanding

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| File | `14-api-abi-and-binary-compatibility-fundamentals.md` |

**Central question:** If two software components implement the same function, why might an already compiled application still be unable to use one of them?

In lesson 13 you traced a program from source through runtime, operating system and processor to observable results. This final theory lesson examines the agreements that allow independently developed components to cooperate across those boundaries. It is not a lesson on designing a web API, writing assembly, reverse engineering binaries, building Python wheels or repairing production dependencies.

### 1.1 Prerequisite retrieval

| Prior learning | What you should recall |
|---|---|
| Module 04 — CPU Organization and Instruction Execution | An instruction set architecture (ISA) defines the machine instructions and architectural state visible to software. |
| Lesson 02 | Source representations, assembly and machine code are distinct. |
| Lessons 04–05 | Compilers produce artifacts; linkers resolve references; loaders prepare program images; shared libraries can be loaded at runtime. |
| Lesson 09 | Callers and callees agree on arguments, results, register preservation and continuation. |
| Lesson 11 | Dependencies include language runtimes and native libraries; a package version alone is insufficient. |
| Lesson 13 | The CPU executes native instructions, while OS services and runtime code cooperate to realize application behavior. |

Before continuing, answer: What is the difference between a `.c` source file, a compiled object, a shared library and a running process? Why can two CPUs that perform the same arithmetic require different instructions? Why might a program fail before its first application statement? If any answer is weak, revisit the indicated earlier lesson rather than memorize new vocabulary.

### 1.2 Learning objectives

By the end, you should independently be able to:

- Explain an application programming interface (API), application binary interface (ABI) and instruction set architecture (ISA), using one example of each.
- Separate source compatibility, binary compatibility and behavioral compatibility.
- Explain argument passing, return-value representation, data layout, alignment, symbol resolution and platform conventions as parts of an ABI.
- Trace a simplified structure layout and identify how a source-compatible change can break previously compiled consumers.
- Explain why processor compatibility, executable format, OS loader, runtime version and native dependencies must all be considered.
- Interpret `cp313-cp313-win_amd64`, `py3-none-any` and a simple `abi3` tag without installing anything.
- Distinguish CPython's Limited API and Stable ABI, including their constraints.
- Construct a safe compatibility inventory and propose a first diagnostic based on evidence rather than reinstalling software.

**Scope:** Core learning is the distinction between API, ABI and ISA and the compatibility checklist. Calling conventions, structure layouts, wheel tags and the Stable ABI are introduced at recognition and reasoning depth. Detailed compiler flags for ABI changes, cross-compilation, symbol-version scripts, dynamic-loader internals, extension-module construction, packaging workflows and GPU deployment are deferred.

## 2. Fundamental mental model — agreements at different boundaries

Imagine a company that makes a measuring instrument and a second company that builds a display. Both agree that the instrument should provide a temperature reading. This is the functional agreement. They must additionally agree on the connector, signal representation and how to interpret the transmitted value. A physically fitting connector alone does not guarantee the signal is compatible.

Software also needs agreements, but the analogy has limits: an API is not always a physical connection or network protocol, and an ABI concerns compiled software conventions rather than electrical wiring. A CPU's ISA describes the machine-level operations available to software.

```text
Application developer
        |
        | API: how to request a service and what it means
        v
Source-level caller and library interface
        |
        | translation into compiled artifacts (where applicable)
        v
Compiled caller <---- ABI ----> Compiled callee / runtime
        |
        | ISA: instructions understood by target processor
        v
Processor executing native instructions

OS loader, executable format and dependencies also matter.
```

This is a conceptual diagram, not a strict execution sequence. For example, an interpreted Python API call may stay inside the language runtime rather than create a distinct native library call. An OS also exposes interfaces to applications, and the CPU executes native instructions from both applications and the kernel. The three terms describe different contracts, not three mandatory programs arranged in a pipeline.

| Term | Main question | Example |
|---|---|---|
| API | How do I ask for this service and interpret its result? | `add(a, b)` accepts two numbers and returns their sum. |
| ABI | How do compiled participants exchange arguments, results and data? | Which registers hold the two C integer arguments and the returned integer? |
| ISA | What machine instructions and architectural operations are available? | x86-64 and AArch64 define different instruction encodings and registers. |

A compatibility claim must specify **what** is compatible, **with what**, and **under which assumptions**. A library advertised as compatible with Python 3 is not automatically compatible with every Python implementation, OS, processor and build configuration.

## 3. Application programming interfaces — contracts for callers

### 3.1 What an API is

An API describes how another piece of software can use a component. The description may include names, accepted inputs, return types, error behavior, side effects and requirements for use. The intended behavior matters as much as the spelling of the function name.

APIs exist inside a process (a function, class or library interface), at an operating-system boundary, and across networks (for example an HTTP service). Here the primary focus is the callable programming interface. Web protocols are not required for a function to have an API.

Consider the illustrative C declaration:

```c
int add(int a, int b);
```

This declaration tells C callers the function's name, the types of its two parameters and the result type. A full contract would additionally specify that it returns the sum when the result is representable in `int`, and what callers must do outside that domain. Signed integer overflow in C must not be assumed to wrap in a portable program. The declaration itself does not specify the calculation or the argument registers.

A function implementation may change internally while preserving the API. For example, a library developer may replace an inefficient search algorithm with a faster one without requiring callers to change their source. If the documented output ordering changes, the API's behavioral contract may nevertheless be broken, even if all calls still compile.

### 3.2 Source compatibility versus behavioral compatibility

Source compatibility concerns whether existing valid source can still be built or used against the new interface without changes, within the supported language and environment. For dynamically typed code, some interface errors are discovered only when a call executes. Behavioral compatibility concerns whether the promised outcomes still hold. A compatible signature is necessary in many contexts, but not a complete behavioral guarantee.

Consider this hypothetical evolution:

| Change | Likely consequence for existing callers |
|---|---|
| Improve implementation while keeping documented behavior | Source and behavioral compatibility can be preserved; binary compatibility still needs evaluation for native libraries. |
| Rename `add` to `sum_pair` and remove the old entry | Existing callers must change, unless an appropriate compatibility entry is provided. |
| Keep `add(a, b)` but return `a - b` | Signature is unchanged, but the addition contract is violated. |
| Add a new, independent function | Existing source can usually continue to work; verify published contracts and native interface details. |

Compatibility is directional. A new library that preserves old interfaces may support old clients, but an old library cannot necessarily satisfy a new client requiring newly introduced functionality. Always identify the old and new versions and which one is the consumer.

### 3.3 Small worked example

```python
def add(a, b):
    return a + b

print(add(7, 5))
```

Expected output: `12`. The function accepts the arguments used here, and the integer addition behaves as intended. A Python function with the same name could instead subtract and print `2`. A successful call would not prove behavioral compatibility. The demonstration concerns API behavior, not C binary conventions. The full Python function contract would need to define supported types; Python's `+` can also concatenate strings and may invoke custom behavior.

## 4. Application binary interfaces — contracts for compiled components

### 4.1 Why an ABI is needed

A compiler may translate a caller and a library separately. By the time the caller runs, its instructions already embody assumptions about the callee. The loader or linker can resolve a function symbol, but the name alone may not describe all assumptions encoded in those instructions.

An ABI is the collection of machine-facing conventions that allows compiled components to interact within a defined platform and interface. It typically includes function-call rules, binary data representation and layout, symbol/linkage conventions, and other platform-specific requirements. Different ABIs may use the same ISA.

```text
Build time:
 caller.c + declaration --> caller.o --> compiled caller
 library.c              --> library.o --> compiled library

Runtime (for a dynamically linked example):
 compiled caller -- argument representation --> library function
 compiled caller <-- result representation --- library function

Both must agree on the binary contract.
```

In a statically linked program, the applicable library code is incorporated during linking rather than found as that separate runtime dependency. It still must obey the conventions assumed by the calling code. A rebuild may adapt both sides to a revised contract; replacing only one precompiled component may not.

### 4.2 Components of an ABI

| Component | Agreement required | Failure if disagreement occurs (possible, not guaranteed) |
|---|---|---|
| Calling convention | Argument and result locations, stack rules, preserved registers | Wrong values, corrupted state or a crash |
| Type representation | Sizes and encodings of values, pointer representation | Truncation or misinterpreted data |
| Layout and alignment | Member offsets, padding, overall object size | A field is read at the wrong offset |
| Symbols and linkage | How external names are represented and resolved | Missing symbol at link or load time |
| Platform conventions | Executable format, loader/runtime interactions and related rules | Rejection at launch or incompatible runtime operation |

An ABI is not necessarily one globally standardized document; it may involve multiple platform specifications and library-specific binary interface guarantees. C++ name mangling, exception unwinding and virtual dispatch introduce additional considerations; their internals are beyond this lesson.

### 4.3 Calling convention example

Revisit `int add(int a, int b);`. Under selected conventional 64-bit ABIs with ordinary 32-bit C `int`, the two small integer arguments and result may use these register portions at a normal external function boundary:

| Selected ABI | First argument | Second argument | Integer result |
|---|---|---|---|
| Microsoft x64 (Windows) | ECX (low 32 bits of RCX) | EDX (low 32 bits of RDX) | EAX (low 32 bits of RAX) |
| Base AAPCS64 (AArch64) | W0 | W1 | W0 |

For `add(7, 5)`, a Windows x64 caller puts the values in the expected argument registers, and the callee returns 12 in the designated result register. Under AAPCS64 the selected register names differ. This is a schematic explanation, not captured register state or runnable assembly. The examples describe ordinary integer calls only; floating-point arguments, aggregates, variadic functions, stack alignment, saved registers and platform variants require additional rules. Windows x64 also requires caller-provided shadow space under its usual calling convention. Do not generalize the table to every x86-64 OS.

Even on the same x86-64 ISA, different platform calling conventions may require different argument registers, so an ISA match does not imply ABI agreement. A compiler might inline a function and avoid a physical call when it can preserve required behavior; an external ABI boundary remains relevant when separately compiled components interact.

The returned integer and the return address are different: 12 is the result of the operation, while the return address describes where execution should continue. The latter may be stored in stack memory or a link register according to the architecture and call mechanism.

## 5. Data representation, alignment and binary layout

### 5.1 Why bytes need an agreed interpretation

Memory stores bytes. Compiled code interprets them according to types and layouts. An offset is a byte distance from the start of a data object. Alignment is a restriction on valid placement of an object or field, often expressed as a multiple of a number of bytes. Padding is space inserted to satisfy layout constraints.

For this conceptual example assume 8-bit bytes, a one-byte unsigned tag aligned to 1 byte, and a four-byte unsigned count aligned to 4 bytes. Assume conventional C structure layout with the structure aligned to 4 bytes and no nondefault packing. These are explicit model assumptions, not universal C guarantees.

```c
struct RecordV1 {
    uint8_t tag;
    uint32_t count;
};
```

The definitions of `uint8_t` and `uint32_t` are supplied by `<stdint.h>` when these exact-width types are available. The declarations below are for reasoning; a complete optional C program appears in section 9.

```text
RecordV1 (illustrative layout)
Byte offset:   0       1       2       3       4       5       6       7
             +-------+-----------------------+-------------------------------+
             | tag   | padding (3 bytes)     | count (4 bytes)               |
             +-------+-----------------------+-------------------------------+

sizeof model = 8 bytes; count offset = 4 bytes.
```

The next permitted offset for `count` is 4, because 1, 2 and 3 are not multiples of 4. The first byte belongs to `tag`, offsets 1–3 are padding, and offsets 4–7 belong to `count`. Padding is not another field, and its contents must not be assumed to have a particular value.

### 5.2 A source-compatible change that can break old binaries

Imagine a library publishes a record type named `Record`. In its next version the developer inserts a new four-byte `flags` member before `count`, while keeping the original member names. The following two differently named teaching structures represent those versions safely side by side:

```c
struct RecordV2 {
    uint8_t tag;
    uint32_t flags;
    uint32_t count;
};
```

```text
RecordV2 (same assumptions)
Offsets 0    1..3      4..7      8..11
        tag  padding   flags     count

sizeof model = 12 bytes; count offset = 8 bytes.
```

A caller using named fields, such as `record.count`, may compile unchanged against the updated definition. Other source uses, such as positional aggregate initialization, may not retain their meaning; this is not a blanket claim that adding a field is source-compatible. An old compiled caller can still use the former offset 4. If it is incorrectly connected to a new library's record representation, it could read the wrong field or violate object boundaries. This is an incompatible binary interface, even though the source spelling of `count` still exists. Do not create such a mismatched program to test the idea.

| Property | V1 | V2 |
|---|---:|---:|
| `tag` offset | 0 | 0 |
| `flags` offset | — | 4 |
| `count` offset | 4 | 8 |
| Total size | 8 bytes | 12 bytes |
| Alignment in this model | 4 bytes | 4 bytes |

Difference in size = 12 − 8 = 4 bytes per record. For an array of 100 records with these sizes, the storage for elements alone changes from 800 to 1,200 bytes, an increase of 400 bytes or 50%. The array example excludes allocator overhead. It is an arithmetic illustration, not a measurement of a production application. Arrays also rely on the element stride, so a size change can affect access to later elements.

A common library design technique is to hide internal record definitions from consumers and expose operations through functions. This can reduce exposure of implementation layout, but it is not a guarantee: ownership, lifetime, function signatures, allocator boundaries and documented behavior still need to agree. Another approach is to retain the old interface while introducing an explicitly versioned new interface. These are design-awareness topics, not implementation tasks here.

### 5.3 Endianness and data contracts

Consider the 32-bit value `0x01020304`. A little-endian representation stores the least significant byte first (`04 03 02 01`); a big-endian representation stores the most significant byte first (`01 02 03 04`). The value is the same when interpreted using the corresponding convention. Interpreting the bytes using the wrong order yields a different value. Memory layout and endianness matter for compiled interoperability; an explicitly specified file or network serialization format is a separate data contract and should not be confused with a native structure's memory layout.

For instance, a portable file format might define a fixed field width and byte order independently of the host ABI. Simply dumping a native C structure to disk is not automatically portable. Padding, representation and layout can vary. Do not use raw memory layouts as an interchange format without a defined agreement.

## 6. ISA, executable format, loader and platform compatibility

### 6.1 ISA is the processor-facing contract

An ISA specifies the instruction repertoire, encoding and architectural rules visible to machine-level software. A microarchitecture is a particular implementation of that ISA. CPUs with different microarchitectures may execute the same supported instruction sequence differently in speed and resource use. Not every CPU implementing a broad ISA family supports every optional instruction extension.

A native binary intended for x86-64 cannot simply execute its x86-64 instructions directly on an AArch64 processor. A supported emulator or binary translator can sometimes bridge the difference, but that is a separate execution mechanism with limitations. Renaming a file or changing an environment variable cannot translate its native instructions. Rebuilding portable source for the target, or obtaining an appropriate trusted build, is often the correct engineering approach.

### 6.2 Format and loader are separate checks

| Platform example | Typical native executable/library format | Additional considerations |
|---|---|---|
| Linux x86-64 | ELF | Machine type, dynamic loader, library versions, OS interface |
| Windows x86-64 | PE images (COFF object files during building) | Windows loader, imports, platform ABI, runtime dependencies |
| macOS ARM64 | Mach-O | OS loader, architecture slice, target OS requirements |

ELF and PE describe the organization of a file, including metadata used by loaders or linkers. They are not instruction sets. Both ELF and PE can represent artifacts for more than one processor architecture. An ELF header may indicate x86-64 or AArch64; the format name by itself is not a complete target description. Similarly, the term Portable Executable does not imply that any PE file runs on any CPU or operating system. The suffix `.exe` or `.so` is only a naming convention in this context, not proof of valid contents.

An ordinary Linux x86-64 ELF program and a Windows x86-64 PE application may contain instructions for the same processor family but require different loaders, OS services and platform conventions. Compatibility layers can support some foreign applications, but native execution on the same CPU does not alone supply the required environment.

### 6.3 Compatibility as a set of gates

```text
Candidate artifact + intended runtime environment
         |
         +-- Supported instruction set and required CPU features?
         +-- Appropriate format and loader support?
         +-- Matching OS and platform interfaces?
         +-- Compatible language runtime and build variant?
         +-- Agreed binary interface, data layout and symbols?
         +-- Required native and other dependencies available?
         +-- Valid configuration and authorized, trusted origin?
         +-- Required behavior verified with appropriate tests?
```

These checks form a reasoning checklist, not an exact order in which every loader performs validation. Some failures are reported before startup, others during import, later dynamic symbol binding or actual use. Some can remain silent until incorrect data is processed. Passing one gate is not evidence that all remaining gates passed.

For a native application, matching required ISA features is necessary for direct execution of its instructions, but not sufficient for correct operation. For a pure Python source file, there may be no application-specific native binary to match; the interpreter itself and any native dependencies still have platform requirements.

## 7. Python runtime compatibility and wheel tags

### 7.1 A Python application may include native components

A library imported by Python can be implemented in Python, compiled native code, or a mixture. CPython's native extensions interact with the interpreter through its C interface and are loaded as native libraries on supported platforms. A Python API such as `library.add(7, 5)` can therefore succeed in one environment and fail in another before the function can be used.

```text
Python application
   | Python-level API
   v
Python library / wrapper
   | interpreter extension interface (where native code is used)
   v
Native extension module
   | platform ABI + dependent native libraries
   v
OS loader and native CPU execution
```

Not every package follows this exact structure. The diagram is a simplified model of a native-backed package. A correct Python version is only one condition in the dependency chain.

### 7.2 CPython's C API, Limited API and Stable ABI

The C API is the set of supported interfaces through which C code can interact with CPython. Ordinary CPython extension binaries generally need a compatible minor release and matching build/platform conditions; patch releases within the same minor series are intended to maintain ABI compatibility for equivalently compiled builds subject to the documented interface guarantees. Private or unstable interfaces do not provide the same promises.

The Limited API is a constrained subset of the C API designed to reduce reliance on internal implementation details. The Stable ABI is the corresponding binary compatibility mechanism supporting appropriately built extensions across a range of Python 3 minor versions on compatible platforms. The two terms are related but not synonyms: one restricts the source-level interfaces used during extension development; the other defines binary compatibility guarantees. The Stable ABI also includes symbols needed by older Limited API versions.

An extension that targets the Limited API introduced by Python 3.10 and is correctly built for the Stable ABI can be designed to load on compatible supported later CPython versions. This does not mean every extension is built this way, nor that a binary built for Windows runs on Linux, or that any compiler, ABI variant or dependent library can be mixed freely. Runtime behavior may change, and support for a minimum Python version must be considered. Free-threaded versus conventional CPython builds are an example of a build-configuration distinction; do not assume the same extension binary or Stable ABI tag is supported across these configurations. Actual support must be verified for the target release and build.

The trade-off is that restricting the available interfaces can prevent use of certain implementation-specific features or optimizations. In return it can reduce the number of Python-minor-version-specific builds needed for an appropriately designed extension. Release engineering still needs testing, compatible toolchains and dependency validation. No native extension will be built in this lesson.

### 7.3 Read wheel tags without installing packages

A wheel (`.whl`) is a Python distribution artifact with metadata and files used during installation. A wheel filename includes a distribution name, version and compatibility tags (an optional build tag may also be present). The three compatibility fields of interest are:

```text
python tag  -  ABI tag  -  platform tag
```

Example, using an entirely fictional distribution:

```text
example_math-1.0-cp313-cp313-win_amd64.whl
                 |     |         |
                 |     |         +-- Windows x86-64 platform
                 |     +------------ CPython 3.13 ABI tag
                 +------------------ CPython 3.13 implementation/version tag
```

| Example tag | Interpretation at recognition depth |
|---|---|
| `cp313-cp313-win_amd64` | Conventional CPython 3.13 ABI on Windows x86-64. |
| `py3-none-any` | Python 3 compatibility tag, no specific native Python ABI tag and no specific platform tag. Often used for pure Python wheels. |
| `cp310-abi3-win_amd64` | A CPython 3.10-tagged Windows x86-64 wheel using the Stable ABI tag; potentially usable on supported later compatible CPython builds. |
| `cp313-cp313-manylinux_2_17_x86_64` | Conventional CPython 3.13 ABI, x86-64 and the manylinux compatibility policy with a glibc 2.17 baseline. |

The table describes the declared tags, not proof that a real wheel exists or is correctly built. `py3-none-any` does not promise support for all Python 3 minor versions or every dependency and OS feature. Metadata such as `Requires-Python` may further restrict supported versions. `none` in the ABI field does not remove all runtime requirements. A wheel with a compatible tag can still be incorrectly built, unsafe, missing a dependency or inconsistent with its documented behavior. Installers use a set of supported tags and other metadata rather than this simplified table alone.

### 7.4 Worked compatibility comparison

Suppose three authorized systems are described as follows (hypothetical):

| Host | Environment |
|---|---|
| A | Conventional CPython 3.13, Windows x86-64 |
| B | Conventional CPython 3.13, Linux x86-64 with a suitable manylinux glibc baseline |
| C | Conventional CPython 3.12, Windows x86-64 |

| Declared wheel tag | A | B | C |
|---|---|---|---|
| `cp313-cp313-win_amd64` | Candidate | Platform mismatch | Python/ABI mismatch |
| `py3-none-any` | Candidate | Candidate | Candidate |
| `cp310-abi3-win_amd64` | Candidate | Platform mismatch | Candidate |
| `cp313-cp313-manylinux_2_17_x86_64` | Platform mismatch | Candidate | Platform and Python/ABI mismatch |

Here **candidate** means that the simplified tag comparison has not ruled the wheel out. It does not mean installation or execution is approved, verified or guaranteed. The manylinux example assumes policy compliance and compatible runtime libraries. Real supported-tag calculation and dependency resolution are later topics.

## 8. Engineering applications and safe compatibility diagnosis

### 8.1 Why this matters for production engineering

| Domain | Compatibility issue | Appropriate first engineering check |
|---|---|---|
| Backend service | A new shared library is missing a symbol needed by an old executable | Compare supported binary interfaces and trusted build metadata. |
| Data engineering | A native data-processing extension cannot import | Verify interpreter identity, native artifact target and dependent libraries. |
| ML engineering | Numerical package has architecture-specific compiled code | Confirm runtime version, architecture, CPU features and package support. |
| AI inference | A native engine has incompatible accelerator runtime dependencies | Compare the engine's documented support matrix with the deployment environment. |
| DevOps | A build artifact works in CI but not on the target host | Compare the build target, OS baseline and runtime dependency inventory. |

GPU accelerator execution has additional compatibility boundaries involving drivers, accelerator hardware, runtime libraries and compiled device code. A matching host CPU ISA does not establish GPU compatibility. Do not attempt to install drivers or change accelerator configuration in this module. Later AI infrastructure and DevOps studies will deepen these subjects.

An engineering trade-off arises between optimizing for a specific platform and supporting many platforms. Target-specific builds can use additional instructions or native interfaces, but require tighter deployment constraints and more build variants. A broader compatibility baseline can simplify distribution at a possible performance or feature cost. Neither is universally best. Testing should reflect the real deployment targets rather than merely assume that a successful local run establishes broad support.

### 8.2 A reproducible compatibility checklist

Use this checklist for one named artifact and one named target. Write `match`, `mismatch`, `unknown` or `not applicable` for each row. A `match` must be supported by the available evidence; do not infer unspecified details from a product name. Record only non-sensitive, relevant information.

| Check | Artifact requirement | Target capability / evidence | Result |
|---|---|---|---|
| Artifact identity and trusted origin | Version, provenance, documented support | Approved artifact, expected version | |
| Interpreter/runtime | Implementation and version | Verified interpreter identity | |
| Runtime build and ABI | Required binary interface and build variant | Runtime build information, vendor support | |
| OS family and baseline | Target OS and minimum supported release | Authorized platform inventory | |
| Architecture and instruction features | Target ISA, bitness, required extensions | Process architecture and supported features | |
| Format/loader | Required object/image format and loader | Platform support, trusted artifact metadata | |
| Native dependency chain | Required shared libraries, versions, interfaces | Documented and available dependencies | |
| Configuration | Required non-secret settings and paths | Relevant configuration only | |
| API/behavior | Inputs, outputs and supported use | Appropriate functional test evidence | |

Architecture reported by an OS identification function is not always the current process's exact architecture (for example under emulation). Pointer size is useful but does not identify ISA: both x86-64 and AArch64 can use 64-bit pointers. For a real deployment, confirm interpreter build and process architecture using supported metadata. A wheel filename is only declared metadata, not a substitute for integrity verification or runtime tests.

### 8.3 Diagnose by boundary, not by guesswork

If an existing application fails, first capture the exact error category and where the failure occurs. Next identify the intended runtime, artifact and platform. Compare the smallest relevant requirements and label missing evidence. A missing symbol message suggests a binary link or load boundary, but it does not uniquely identify the root cause; the wrong library version, search path or build might be involved. A `ModuleNotFoundError` suggests import resolution or a dependency's import, not automatically an ABI mismatch. An illegal-instruction failure can indicate a required instruction feature is unavailable, but other explanations may exist. A wrong answer with status 0 may instead be a logic or data-contract failure.

Prefer a read-only inventory or documented supported configuration comparison before modifying anything. Do not force an unsupported wheel to install, rename a binary to disguise its target, load a random library, copy files into system directories or deliberately run mismatched components. If no approved matching artifact exists, record the blocker and seek the correct build through authorized processes. Rebuilding from trusted source is a possible remedy in appropriate later contexts, not a mandatory procedure here.

## 9. Guided practical activity — inspect contracts without executing mismatched binaries

**Purpose:** Observe a real interpreter's configuration, reason about compatibility declarations, and optionally observe the layout of two correctly compiled data structures. This is a lesson-level activity, not the module's formal laboratory or project.

**Safety and prerequisites:** Use an authorized ordinary account and a new private lesson workspace. Use only the existing trusted Python interpreter, editor and, optionally, an already approved GCC toolchain. No network, installation, administrator privileges, system settings changes, package imports from untrusted locations or native-library replacement are required. Do not overwrite any existing files. Save the following learner-workspace examples only if their chosen filenames are available. If Python or GCC is unavailable, use the corresponding paper alternative; mark actual execution evidence pending rather than inventing output. GCC is optional throughout.

### 9.1 Verify runtime identity and build information

Use your verified launcher from lesson 07. Examples use `python3`; Windows learners may substitute the verified `py -3` or `python` command. Run the following script only after reading it. Save as `lesson14_inventory.py` in the private workspace:

```python
import platform
import struct
import sys
import sysconfig

print("implementation:", platform.python_implementation())
print("version:", platform.python_version())
print("os:", platform.system())
print("machine:", platform.machine() or "unknown")
print("pointer_bits:", struct.calcsize("P") * 8)
print("build_platform:", sysconfig.get_platform())
print("SOABI:", sysconfig.get_config_var("SOABI"))
print("free_threaded_build_flag:", sysconfig.get_config_var("Py_GIL_DISABLED"))
```

Run from the authorized workspace:

```bash
python3 lesson14_inventory.py
```

In a POSIX shell, capture the exit status immediately with `echo $?`; in PowerShell, use `$LASTEXITCODE` after the native Python invocation. Expect a normal run to print eight labeled lines and return status 0. The values depend on the interpreter and host; there is no required machine type or Python minor release. `SOABI` is a build-specific configuration value, not a full supported wheel-tag list. A configuration variable may be unavailable and print `None`; that means the lookup did not supply a value, not a proof of compatibility or incompatibility. The free-threaded flag describes build information when available, not whether a thread is currently running or the current GIL state. `struct.calcsize("P")` returns a native pointer size in bytes; multiplying by 8 expresses the size in bits for this ordinary 8-bit-byte environment. The reported machine and build platform are clues, not full validation of the current process architecture under every possible emulator.

Record only these fields and status. Do not dump `sysconfig.get_config_vars()`, environment variables, full filesystem paths or unrelated host identifiers. For a paper alternative, assume the hypothetical host A in section 7 and clearly label it simulated.

### 9.2 Predict wheel compatibility on paper

For the four fictional tags in section 7, fill a table for your target interpreter using the output from 9.1. Compare the Python tag, ABI tag and platform tag individually. If the platform baseline, build variant or ABI support is unknown, retain `unknown`. The goal is not to reproduce the installer's complete tag-selection algorithm. Do not download or install any wheel. Explain why a `py3-none-any` tag may still require a specific Python minor release through separate metadata, and why the Stable ABI tag cannot repair an OS mismatch.

### 9.3 Optional observation of native structure layout

If a trusted GCC toolchain is already available in an authorized Linux workspace, predict the output using section 5 and save this complete example as `lesson14_layout.c`. Both structures are valid and independently defined; no mismatched binary is linked or executed.

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

struct RecordV1 {
    uint8_t tag;
    uint32_t count;
};

struct RecordV2 {
    uint8_t tag;
    uint32_t flags;
    uint32_t count;
};

int main(void) {
    printf("V1 size=%zu align=%zu tag=%zu count=%zu\n",
           sizeof(struct RecordV1), _Alignof(struct RecordV1),
           offsetof(struct RecordV1, tag), offsetof(struct RecordV1, count));
    printf("V2 size=%zu align=%zu tag=%zu flags=%zu count=%zu\n",
           sizeof(struct RecordV2), _Alignof(struct RecordV2),
           offsetof(struct RecordV2, tag), offsetof(struct RecordV2, flags),
           offsetof(struct RecordV2, count));
    return 0;
}
```

Compile in the private workspace using the following commands, only if the output name is unused. Run the second command only after the first succeeds; do not run a stale artifact after a failed build.

```bash
gcc -std=c11 -Wall -Wextra lesson14_layout.c -o lesson14_layout
./lesson14_layout
```

Expected output under the conventional model from section 5 (not universal):

```text
V1 size=8 align=4 tag=0 count=4
V2 size=12 align=4 tag=0 flags=4 count=8
```

Capture status immediately after each relevant command. `sizeof` obtains the size of a type or object in C bytes. `_Alignof` reports its alignment requirement. `offsetof` reports the byte offset of a structure member. `%zu` prints the unsigned size-related type `size_t`. The code does not inspect uninitialized padding or read a record using the wrong type. If your toolchain produces a different layout, record its actual values and compare its data-layout conventions; do not try to change its packing or compiler ABI settings. Do not install GCC just for this exercise. Paper alternative: draw the two diagrams and calculate the offsets under the given assumptions. Label this simulated rather than observed.

### 9.4 Optional byte representation demonstration (Python standard library)

Save as `lesson14_bytes.py` if using the same private workspace:

```python
value = 0x01020304
little = value.to_bytes(4, "little")
big = value.to_bytes(4, "big")
print(little.hex())
print(big.hex())
print(int.from_bytes(little, "little"))
print(int.from_bytes(big, "big"))
```

Run `python3 lesson14_bytes.py` using the verified launcher. Expected output:

```text
04030201
01020304
16909060
16909060
```

The decimal value is 1 × 256³ + 2 × 256² + 3 × 256 + 4 = 16,909,060. The explicit byte-order conversions are portable for this value; they do not inspect actual native memory or reveal the host byte order. They illustrate why both sides must agree on how bytes represent a number. A paper version may calculate the hexadecimal sequences without running Python.

### 9.5 Evidence and conclusion

| Case | Predicted | Actual observation | Evidence class | Interpretation / discrepancy |
|---|---|---|---|---|
| Interpreter inventory | Eight labeled fields | | Observed or simulated | |
| Four tag comparisons | Candidate/mismatch/unknown | | Inferred from declarations | |
| V1/V2 layout | 8/12 bytes under assumptions | | Observed or simulated | |
| Explicit byte order | Four expected output lines | | Observed or simulated | |

Include the commands used, runtime version, statuses and any environment blockers. Conclude with two statements: what the tests establish (for example, layouts for this build) and what they cannot establish (for example, cross-platform compatibility or the behavior of an actually mismatched library). Keep sanitized notes; no package installation, global changes or destructive cleanup is necessary. The original shared `runtime_demo.py` from earlier lessons remains unchanged; it is not necessary to run it here.

## 10. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| An API is always a REST endpoint. | A local function or library interface is also an API. |
| An unchanged function name guarantees compatibility. | Its inputs, semantics, data representation and binary conventions may have changed. |
| A successful build proves the API behaves correctly. | Compilation validates certain language constraints, not all behavioral requirements. |
| Source-compatible means binary-compatible. | Recompilation can adapt source to a changed representation that older compiled code does not understand. |
| ABI is another name for ISA. | An ABI coordinates compiled components; an ISA defines machine operations. |
| All x86-64 systems have the same calling convention. | Platform conventions can differ even with the same ISA. |
| Arguments must always be on the stack. | They may be in registers or memory according to the applicable calling convention. |
| All 64-bit processors can directly execute one another's binaries. | Equal bitness does not imply equal instruction encoding or ISA. |
| A struct is always exactly the sum of the sizes of its members. | Layout can include alignment padding and trailing padding. |
| The linker always detects a changed binary layout. | Successful symbol resolution is not proof that the caller and callee agree on layout. |
| A matching CPU guarantees an executable launches. | Format, loader, OS interfaces, libraries and other requirements matter. |
| Renaming an ELF file to `.exe` converts it into a Windows executable. | A suffix cannot change the artifact's underlying representation or target. |
| All Python 3 installations support the same native extensions. | Implementation, minor version, build variant, OS, architecture and other requirements can differ. |
| CPython's Limited API and Stable ABI are identical. | The Limited API restricts source interfaces; the Stable ABI supplies binary guarantees under defined conditions. |
| `abi3` means one binary works on all platforms. | The Stable ABI does not eliminate platform, build and dependency constraints. |
| `py3-none-any` means every Python 3 environment is supported. | Other metadata, dependencies and behavior still constrain support. |
| A missing module always means a native ABI mismatch. | The failure may be a discovery or transitive import problem; collect evidence first. |
| Forcing installation or executing a mismatched binary is an appropriate diagnostic. | Compare trusted metadata and supported targets first; avoid unsafe changes or unverified execution. |

## 11. Independent practice, knowledge assessment and mastery verification

Attempt every question before reading the checkpoints. Use paper for hypothetical ABI mismatches, not actual mismatched binaries. The objective is to explain mechanisms and choose appropriate evidence.

### 11.1 Five independent exercises

**Exercise A — classify changed contracts.** For each of the following, identify the primary contract that changes, the likely affected consumer, and whether a source rebuild alone is necessarily sufficient:

1. A library removes `add` and provides only `sum_pair`.
2. A record gains a member before an existing member; a caller accesses the existing member by name.
3. An executable built for AArch64 is selected for direct native execution on x86-64.
4. A function retains its signature and returns subtraction instead of addition.
5. An x86-64 PE image is selected for an ordinary Linux environment without a suitable compatibility layer.

**Checkpoint:** 1 concerns the API and may also remove a required binary symbol; callers need a compatible interface. 2 concerns the ABI layout, even if particular named-field source remains compatible; a coordinated rebuild or supported compatible interface may be necessary. 3 is an ISA mismatch; use a supported target build or other authorized execution mechanism. 4 violates the behavioral API contract; a rebuild of the same defective implementation does not fix it. 5 concerns OS/format/loader and platform ABI; matching ISA is insufficient. These are hypothetical cases, not observed failures.

**Exercise B — calculate structure layouts.** Assume the same alignment rules as section 5. A hypothetical record contains a four-byte integer aligned to 4, then a one-byte tag aligned to 1. A revised version appends a four-byte integer aligned to 4. Draw both layouts, including trailing padding. Compute sizes, offsets and the array storage for 250 elements in each version. Explain how an old array consumer could use the wrong element stride.

**Checkpoint:** Original offsets: integer 0, tag 4; trailing padding at 5–7; size 8. Revised offsets: first integer 0, tag 4, new integer 8; padding at 5–7; size 12. Array element storage: 2,000 and 3,000 bytes; increase 1,000 bytes or 50%. Even if the first fields retain offsets, the array stride changes. These are model results, not a universal platform layout.

**Exercise C — reason about a call.** Suppose an external C function `int add(int,int)` is called with arguments 13 and −4 on the Windows x64 ABI, and then consider the base AAPCS64 case. Name the relevant register portions, calculate the result, and explain why it is not a return address. Do not write assembly or manipulate register contents.

**Checkpoint:** Windows x64 uses ECX and EDX for these two integer arguments, with the result in EAX. AAPCS64 uses W0 and W1, with the result in W0. The value is 9 in either case. A return address identifies the continuation of execution; the return value is data. This reasoning assumes ordinary 32-bit C integers and the specified calling conventions.

**Exercise D — choose candidate wheels.** Assume conventional CPython 3.13 on Windows ARM64, with no emulation. Examine these fictional tags: `cp313-cp313-win_amd64`, `cp313-cp313-win_arm64`, `cp312-cp312-win_arm64`, `py3-none-any`. Then change the hypothetical runtime to conventional CPython 3.12 on the same target. Fill the three tag fields and classify each as candidate or mismatch. List two additional facts required before approving installation.

**Checkpoint:** For 3.13, the second and fourth tags are candidates; the first mismatches architecture and the third mismatches Python/ABI. For 3.12, the third and fourth are candidates; the first mismatches architecture and version/ABI, and the second mismatches Python/ABI. Required evidence includes actual supported tags, package metadata, authorized provenance, dependencies and documented platform support. No package is installed.

**Exercise E — construct a new compatibility inventory.** A fictional model-serving application uses CPython 3.13 on Linux x86-64. Its desired native extension declares CPython 3.13, Linux x86-64 and a particular minimum glibc baseline. The host's actual glibc version, CPU extensions and accelerator libraries are unknown. A second candidate extension is built for Windows x86-64. Complete the checklist from section 8, label unknown facts explicitly, and choose a safe first action. If you have an approved local interpreter, rerun the inventory in section 9 and compare its fields to this hypothetical environment. If optional C tools are available, record the observed layout again; do not create an incompatible program.

**Checkpoint:** The first candidate appears to match the stated Python version and architecture, but build variant, glibc baseline, relevant CPU features, library chain, trust and behavior remain to be checked. The Windows candidate is ruled out for ordinary native Linux use. The first action is to obtain trusted target requirements and inspect the approved environment without changing it. A local inventory is evidence about the local runtime only, not about the fictional production host. If actual execution is unavailable, record pending evidence.

### 11.2 Twelve knowledge-assessment questions

Answer without notes, then compare with the checkpoints.

| ID | Question |
|---|---|
| Q01 | What does an API specify beyond a function name? |
| Q02 | Distinguish API, ABI and ISA with one example each. |
| Q03 | Why might a source-compatible library change break existing binaries? |
| Q04 | What does a calling convention establish about a function call? |
| Q05 | Under the lesson's model, why does a one-byte tag before a four-byte aligned integer lead to a count offset of 4 and a total size of 8? |
| Q06 | Why does matching x86-64 on Linux and Windows not guarantee binary compatibility? |
| Q07 | Is a 64-bit pointer enough to identify an ISA? Explain. |
| Q08 | Interpret `cp313-cp313-win_amd64`. |
| Q09 | Why is `py3-none-any` not a guarantee of support on every Python 3 installation? |
| Q10 | Distinguish the Limited API from the Stable ABI and state one important constraint. |
| Q11 | What information is required for a compatibility inventory? |
| Q12 | How should you respond if a trusted application reports a missing native symbol after a library upgrade? |

### 11.3 Self-check answers

| ID | Expected reasoning |
|---|---|
| Q01 | Accepted arguments, result, promised behavior, relevant error and side-effect rules, and requirements for use. |
| Q02 | API: callable contract; ABI: compiled interoperability convention such as argument registers; ISA: processor instruction repertoire and encodings. |
| Q03 | Old machine code may embody old offsets, sizes, symbols or calling conventions; unchanged source names do not update it. |
| Q04 | Argument/result representation and locations, stack rules and register preservation, among other platform-specific conventions. |
| Q05 | Padding occupies offsets 1–3, count occupies 4–7, and the model's total size is aligned to 4. |
| Q06 | Executable formats, OS loaders/services, calling conventions and dependency requirements can differ. |
| Q07 | No; multiple ISAs use 64-bit pointers. Confirm target architecture and relevant CPU features separately. |
| Q08 | CPython 3.13 implementation/version, corresponding conventional ABI, Windows x86-64 platform. |
| Q09 | Separate version requirements, dependencies, platform-specific behavior and correct build metadata still matter. |
| Q10 | Limited API is a constrained source interface; Stable ABI is a binary compatibility guarantee for appropriately built extensions under supported platform/build conditions. |
| Q11 | Artifact and version, interpreter/build, OS, architecture/required features, ABI, format/loader, dependency chain, configuration, trust and behavioral tests. |
| Q12 | Capture the error, verify selected library and expected interface/version and compatible target, consult documented support, avoid arbitrary replacement or forced installation, and label unresolved evidence. |

### 11.4 Mastery gate

Suggested lesson-level formative threshold: at least 10 of 12 questions correct, including Q02, Q03, Q06, Q08 and Q10. Correct every missed answer and repeat a different example. These are instructional study criteria, not an external certification or a substitute for the module's final assessment.

- [ ] I can explain API, ABI and ISA without conflating them.
- [ ] I can classify a renamed function, a changed structure layout and an architecture mismatch.
- [ ] I can draw and calculate the example layouts, including padding and array stride.
- [ ] I can explain why identical source and identical ISA do not guarantee native binary interoperability.
- [ ] I can read the required wheel tags and explain at least two limitations of tag-based reasoning.
- [ ] I can explain CPython's Limited API and Stable ABI with the platform and build qualifications.
- [ ] I can construct an interpreter and target inventory, with evidence labels and safe first diagnostic steps.
- [ ] I captured the required interpreter inventory or marked it pending, and clearly distinguished optional native observation from a paper model.

Mark `pass` only if the required conceptual and practical evidence is complete; otherwise record `needs remediation` or `pending environment`. Optional GCC and byte-order exercises are not prerequisites for passing if the associated conceptual exercises are correct. A paper-only inventory does not count as a real runtime observation. Revisit lessons 02, 04, 05, 09, 11 and 13 for any unresolved misconception.

## 12. Learning notes, retention and transition to the laboratory phase

In `learning-notes.md`, summarize the three contracts using an example from this lesson and a new example of your own. Include a structure-layout sketch, one wheel-tag interpretation, a compatibility inventory, the evidence class for each observation, and one misconception you corrected. Retain the difference between a compatible candidate and a verified working environment. Record any prerequisite gaps and remediation evidence.

This lesson completes the fourteen numbered theory lessons. It does not complete the module or establish practical mastery. Review all four integrated mental models: source to artifact; artifact to process; runtime to CPU and I/O; compatibility and failure boundaries. Preserve the original shared fixture and earlier evidence for the upcoming laboratory. The guided lab focuses on tracing a provided program from a file to a process, not on building a native extension or solving package dependencies.

Future programming, DevOps, backend, ML and AI infrastructure work will deepen dependency resolution, build reproducibility, deployment-target selection, native extension support and accelerator compatibility. The current lesson establishes the reasoning foundation rather than production qualification.

**Next scheduled file — Laboratory phase:** `Labs/README.md`. Read the lab orientation before the guided laboratory. Continue only after reviewing the theory mastery gate and receiving the next explicit instruction.
