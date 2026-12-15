# ctypes and CFFI for Native Code

**File:** `08-ctypes-and-cffi-for-native-code.md`  
**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC03-Runtime-Optimization-and-Native-Code-Integration  
**Scheduled position:** 31/37 category; 10/16 module (filename 08 is intentional).  
**Teaching baseline:** conventional CPython 3.13; Linux x86-64, GCC and CFFI 2.0.0 for the full lab.  
**Suggested study time:** 6–9 hours, including independent implementation and review.

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference preprocessing service spending time computing a simple transformation for every integer in a batch. An existing, maintained C library implements a similar transformation. You could call that library from Python without rewriting the entire service. But the library speaks in fixed-width types, addresses and lengths, while Python speaks in objects. The boundary is both a potential optimization and a new correctness and security responsibility.

This lesson teaches you to integrate a trusted C library using Python's built-in `ctypes` and the third-party CFFI package. You will implement scalar calls, batch calls, structures, binary data processing, and explicit native allocation ownership; compare ABI and compiled API mode; and decide from evidence whether native integration helps. The examples are intentionally small rather than a general C programming course. File 09 owns PyO3, pybind11 and extension-module architecture awareness; Module 27 owns deeper interpreter internals. Files 01–07, 10 and 11 own detailed profiling, benchmark and memory methods.

| Prerequisite | Check yourself before starting | Remediation |
|---|---|---|
| Computer Fundamentals: CPU, RAM, address space, OS process | Why can code in one process corrupt other memory in that same process? | Revise virtual memory and process isolation. |
| C01: functions, integer arithmetic, collections | Predict `sum(x*2 for x in (1,-2,3))`. Explain input/output contracts. | Revise Modules 04–05. |
| C02: bytes, binary representations, files, resource scopes | Explain why `b'A\x00B'` has three bytes, and why an arbitrary byte sequence is not a C string. | Revise Modules 06, 14 and 15. |
| C03: references, object lifetime, context managers | Explain why a borrowed object must outlive its use. | Revise Modules 12–13. |
| C04: dependencies, packaging and binary compatibility | Distinguish a Python source package, a wheel, and a shared library. | Revise Modules 08 and 22 (binary compatibility awareness). |
| C05: validation, tests and security | Write tests for invalid values and error cleanup. | Revise Modules 09, 17, 20. |
| Module 19: GIL and worker lifecycle | Explain why native calls may run without the GIL but still need synchronization. | Revise 19.02, 19.14 and 19.05. |
| Module 21: profiling, baselines, memory and idioms | Distinguish a prepared-buffer microbenchmark from application-level latency. | Revise 21.01–03, 21.10, 21.04–06, 21.11 and 21.07. |

Previous third-party profiling tool availability does not imply mastery. This lab does not require py-spy or Memray. If a compiler or CFFI is unavailable, perform the `ctypes.c_int` demonstration, explain the contracts and design tests; mark compilation and native execution pending rather than substituting theoretical results for evidence.

After completing this file you should independently be able to:

- Explain native compilation, dynamic linking, FFI, API, ABI, symbols and calling conventions.
- Map C types and signatures correctly, including size, alignment, nullability and signedness.
- Bind a locally compiled C library with `ctypes`, CFFI ABI mode and CFFI API mode.
- Design bounded interfaces for arrays, binary data, output pointers and native-owned allocations.
- Explain ownership, lifetimes, failure handling, callbacks, GIL behavior and platform compatibility.
- Validate numerical equivalence, reject invalid inputs, test cleanup and interpret controlled performance comparisons.
- Reject a native optimization whose end-to-end cost or risk outweighs its benefits.

Study sequence: understand → predict → compile → bind → trace → test → measure → investigate → implement independently → defend.

## 2. Native code and the interoperability boundary

### 2.1 Terms and mental model

| Term | Meaning |
|---|---|
| Native code | Machine instructions for a target architecture, executed by the CPU. Here, code generated from C. |
| Compiler | Translates source into target code, checks language rules and may optimize. |
| Object file | Compiled code/data and relocation information, typically not a directly callable standalone program. |
| Linker | Combines objects and resolves or records references to symbols. |
| Shared library | Binary containing code/data that can be mapped into a process and linked dynamically. |
| Symbol | Named exported or internal function or object in a binary. |
| FFI | Interface allowing one language runtime to call functions using another language's binary interface. |
| API | Source-level interface: operations, declarations and behavioral contracts. |
| ABI | Binary-level agreement: data representations, layout, calling convention, symbol naming and related platform rules. |
| Binding | Code adapting a foreign interface to Python objects and idioms. |
| Marshalling | Preparing values for a boundary crossing and reconstructing results afterwards. |
| Pointer | A typed address used to refer to storage, or a null value where the contract allows it. |
| Ownership | Responsibility for keeping a resource alive and eventually releasing it with the correct mechanism. |

A C library is not automatically a Python extension. A plain shared library can expose `double_small` but lacks the Python module initialization interface expected by `import`. CFFI's compiled API mode generates an importable bridge; the C function remains an ordinary native function. A wheel can distribute compiled components if its compatibility tags and binary dependencies match the environment. Do not rename a `.so` to `.pyd` and expect it to work.

### 2.2 From source to call

```text
native.h (declarations)       native.c (implementation)
         \                         /
          +---- compiler / linker -+
                       |
                libnative.so
                       |
               OS dynamic loader
                       |
Python function -> binding -> C ABI call -> native instructions
      ^                |                       |
      +-- Python result / status / copied data-+
```

Compilation decides how to represent C values and emit instructions for the target machine. Linking creates the library and records dependencies. The dynamic loader maps it into the process and resolves needed symbols. A binding obtains the function address and arranges arguments according to its declaration and the platform ABI. Native code operates on those arguments, returns a value or writes to permitted output storage, and the binding converts the result into Python objects.

In `ctypes` and CFFI ABI mode, a general foreign-call mechanism (commonly libffi) arranges calls based on declared types. API mode generates and compiles a C wrapper that invokes the function against its header. The compiler can check or adapt some declarations and layout details; it cannot prove buffer ownership, valid input lengths or absence of C bugs. Compiled API mode in this lab builds the native source into the wrapper module itself rather than linking a second runtime copy of `libnative.so` as a dependency.

The native code executes in the same process as the interpreter. A separate library mapping is not an isolation boundary. If a C function writes outside a buffer, it can corrupt unrelated Python objects or crash the interpreter. Neither `try/except` nor a virtual environment can reliably contain memory corruption. A subprocess can limit a crash to that process but is not a security sandbox: it may still have the same filesystem and network permissions as its parent.

### 2.3 Calling conventions and platforms

A calling convention specifies how arguments and returns travel (registers, stack, alignment and other conventions). The exact rules depend on architecture and OS; do not infer them from a Python signature. A function compiled for a particular target may require a corresponding loader and dependencies.

| Platform family | Typical shared library | Python extension example | Important compatibility concern |
|---|---|---|---|
| Linux | `.so` (ELF) | `.cpython-313-x86_64-linux-gnu.so` | Architecture, libc and symbol versions, dynamic dependency search |
| macOS | `.dylib` (Mach-O) | `.so` with Python ABI tag | arm64/x86-64 target, deployment version, install names |
| Windows | `.dll` (PE) | `.pyd` | Architecture, runtime dependencies, exports and calling convention |

On Windows, some 32-bit interfaces distinguish `cdecl` and `stdcall`; use the documented convention, e.g. `ctypes.CDLL` or `ctypes.WinDLL`. Common 64-bit Windows functions share the platform calling convention; that does not make wrong declarations safe. CFFI can express supported calling-convention declarations where needed. This lesson uses ordinary C functions on Linux, not Windows-specific APIs. Build and test each supported target instead of assuming that source portability establishes ABI portability. C++ libraries generally need a stable C-compatible export wrapper (for example `extern "C"` plus C-compatible arguments); a C++ class or Rust struct is not automatically a stable C ABI.

### 2.4 Minimum C syntax for the lab

Read `int double_small(int n)` as: a function named `double_small` takes one C `int` by value and returns a C `int`. C statements end in semicolons; braces enclose blocks. `if` handles conditions; `for` runs a loop. `const int *values` describes a pointer to integers that the function must not modify through that pointer. `size_t n` gives the element count. `Result *out` gives an address where the function may write a result. A `typedef struct` names a group of fields with a compiler-defined layout. `out->total` accesses a field through a pointer. `NULL` is the null-pointer constant, not an empty list. `&` takes an address, `*` in an expression dereferences a pointer, and `sizeof` yields a storage size in bytes. `malloc(n)` requests native heap storage and may return `NULL`; `free(p)` releases storage from the matching allocator. `memcpy` copies exactly the number of bytes requested; it cannot discover the source or destination capacity.

The C header is the interface specification. It does not itself enforce a Python wrapper's type checking or memory ownership. The lab includes a C implementation and a deliberately small behavioral contract, not a comprehensive C tutorial.

## 3. Types, structures, strings and pointers

### 3.1 Mapping values without guessing

| C type | ctypes representation | CFFI declaration | Important boundary |
|---|---|---|---|
| `int` | `c_int` | `int` | Width depends on platform. Python integers do not share its fixed bounds. |
| `int64_t` | `c_int64` | `int64_t` | Signed 64-bit type when provided. |
| `uint64_t` | `c_uint64` | `uint64_t` | Unsigned, not suitable for negative values. |
| `size_t` | `c_size_t` | `size_t` | Unsigned type for sizes/counts; not a substitute for capacity validation. |
| `float`, `double` | `c_float`, `c_double` | `float`, `double` | Floating conversion, rounding and NaN semantics need explicit contracts. |
| `unsigned char` | `c_ubyte` | `unsigned char` | Byte value; our environment uses 8-bit bytes. |
| `int *` | `POINTER(c_int)` | `int *` | Address only; no automatic array length. |
| `void *` | `c_void_p` | `void *` | Opaque pointer; avoid arbitrary casts/dereference. |
| `void` (return) | `None` as `restype` | `void` | No result value. |

A Python integer has arbitrary precision subject to available memory. C types have finite representable ranges. `ctypes` conversions can narrow or wrap integer values; CFFI's conversions may raise errors for out-of-range values, while explicit casts can truncate. Do not rely on either behavior to enforce business input constraints. Reject booleans (a Python `bool` subclasses `int`), floats and overly large integers before conversion. An unchecked conversion of a negative Python length to an unsigned C type can produce a huge length. Validate the Python value and the actual owned buffer capacity before the call.

Try `python -c 'import ctypes as c; print(c.c_int(7).value, c.sizeof(c.c_int))'`. The measured environment printed `7 4`. Do not assume the size of `long` or a pointer from that output. The tested x86-64 Linux environment has 4-byte `int`, 8-byte `long`, 8-byte pointer and 8-byte `size_t`. Windows x64 commonly uses a 4-byte `long`, even though pointers are 8 bytes. Inspect `ctypes.sizeof`, `ctypes.alignment`, `ffi.sizeof` and `ffi.alignof`; match the header and build target rather than manually calculating arbitrary layouts.

### 3.2 Arrays and structures

An array of C `int` values is contiguous storage, not a Python list of boxed integers. For example, `(ct.c_int * 3)(1, -2, 3)` creates an owning ctypes array; `ffi.new("int[]", (1,-2,3))` creates owning CFFI data. A pointer can refer to its first element, but C does not carry Python's array-bound metadata.

```text
Illustrative addresses, not actual memory addresses:
C int array of 3 elements on the tested runtime
base -> [ 1 (4 B) ][ -2 (4 B) ][ 3 (4 B) ]
          index 0     index 1     index 2
          1000        1004        1008
length = 3 elements, storage = 12 bytes
```

Confusing element count and byte count can cause an out-of-bounds read. With `n=3`, `n*sizeof(int)=12` bytes; supplying `12` as the element count would permit the native loop to read 48 bytes. Never run that faulty call. Null checks and a maximum length check in C cannot prove that a non-null pointer has `n` valid elements. Only the caller's ownership and capacity contract supplies that information.

A `struct` can have alignment padding. Our `Result` contains `size_t count` followed by `int64_t total`. The observed size is 16 bytes, alignment 8 and `total` offset 8. Different ABI rules may produce different layouts. Compare the C-reported `sizeof`, `_Alignof` and `offsetof` to the binding's calculated values at load time. These checks catch some declaration mismatches; they are not a proof of every signature or library ABI. Do not use `_pack_ = 1` to force a guessed layout. Do not transmit native structure bytes as a portable network format; define explicit serialization, width and byte order instead.

### 3.3 Binary buffers versus strings

Python `str` is Unicode text. Encoding to UTF-8 creates bytes. A C string usually ends at the first zero byte, but arbitrary binary data can contain zero bytes. `b'A\x00B'` has length 3, and its byte sum is 65+0+66=131. A NUL-terminated C string operation would see only the prefix before the embedded zero. For binary APIs, pass explicit byte lengths and return byte data without assuming termination.

`ctypes.c_char_p` is convenient for suitable NUL-terminated strings, but its return conversion can obscure the original pointer needed for freeing native-owned storage. Use a typed pointer when ownership matters. `ctypes.create_string_buffer` can allocate writable character storage; ensure room for a terminator if the C function expects one. `ctypes.string_at(ptr, n)` copies exactly `n` bytes from a valid pointer; an omitted length uses NUL termination and is inappropriate for arbitrary binary data. CFFI `ffi.string(ptr)` uses string semantics while `ffi.buffer(ptr, n)` exposes a bounded view; convert to Python `bytes` while storage is still alive. `ffi.from_buffer` can borrow compatible Python buffer storage without copying. A C declaration with `const` is a behavioral promise for this library, not a general protection against writes through incorrectly used CFFI pointers. Do not write to immutable Python `bytes` storage from native code.

### 3.4 Ownership and lifetime model

| Storage | Owner | Validity | Release policy |
|---|---|---|---|
| ctypes array created by Python | Python ctypes object | Keep owning object alive until call completes | Python object lifecycle; never C `free` it |
| CFFI `ffi.new` allocation | Owning cdata object | Keep original owning cdata alive, not only a derived pointer | CFFI lifecycle or documented release API |
| Borrowed `ffi.from_buffer` view | Original buffer plus cdata borrow | Keep borrow active and original storage valid; no resize/mutation while used | Exit context, release view; no native free |
| Native `malloc` copy returned by library | Caller now owns allocated C storage under API contract | Until exactly one matched release | Call library `release_bytes` in `finally` |
| Stack-local C variable | C function | Only within its valid lifetime | Never return a pointer to it for later use |

Pointer values are not ownership certificates. Copying an address does not transfer lifetime. A use-after-free accesses invalid memory, a double-free releases the same allocation twice, a leak forgets to release an owned allocation, and a dangling pointer outlives storage. Never execute such unsafe demonstrations. A valid borrowed pointer for one call does not imply that the native library can retain it asynchronously. If the library retains storage, document lifetime transfer and completion explicitly. Keep library and callback references alive as long as foreign code can invoke them. CFFI `ffi.gc` can attach a destructor, but finalization timing is not a deterministic resource policy; use explicit ownership where necessary. Avoid calling a different allocator's `free` (especially across different runtime libraries); return native resources through the exact library-defined deallocator. Never use a raw pointer supplied by an external user.

## 4. Select and configure an authorized lab

Use a fresh local practice directory, not a production repository. All code below is synthetic and locally authored. No external library download except the approved CFFI package dependency, no secrets, no privileges, no network service. A trusted compiler and appropriate Python development headers are required for CFFI API mode. Linux/WSL with a matching x86-64 interpreter is the supported instructional path; WSL itself was not tested. Avoid attempting to fix incompatible binaries by copying libraries into system folders. On other platforms use an authorized Linux environment or follow platform-specific compiler documentation and mark compatibility unverified.

Create `ffi_lab/` and save the six code blocks in Sections 5–7 as the indicated files. These are temporary practice files, not new curriculum-tree entries. If CFFI is missing, in a disposable Python 3.13 virtual environment install the pinned teaching version from an approved package index; verify the official project identity, package hashes/lock where required, and transitive dependencies. This command is an installation instruction, not a claim that installation was executed in the lab environment:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install 'cffi==2.0.0' setuptools
python -V
python -c 'import cffi; print(cffi.__version__)'
gcc --version
```

If the wheel is unavailable, source installation may require a matching compiler, libffi development files and Python headers. Obtain them through your approved OS/package channels. Do not run unknown build scripts or install as administrator to bypass restrictions. The lab executed with already-installed CFFI 2.0.0, setuptools 82.0.1 and pycparser 3.0; the suggested installation command does not lock transitive packages and is not a production supply-chain lockfile. Record the actual installed versions. On conventional CPython 3.13 inspect `sys._is_gil_enabled()` and `sysconfig.get_config_var('Py_GIL_DISABLED')`; a supported Python version alone does not prove that the actual interpreter is free-threaded or that native dependencies support it.

## 5. Guided implementation: one C library, three binding paths

### 5.1 Contract before code

| Operation | Input contract | Output / failure contract |
|---|---|---|
| `double_small` | exact Python int in [-10,000, 10,000] | twice the value; native sentinel `INT_MIN` only for out-of-range C input, never in valid result domain |
| `sum_doubled` | immutable tuple, ≤65,536 integers within same range | count and signed 64-bit sum of doubled values; C status 0 success; 1 bad length/null; 2 invalid value |
| `byte_total` | immutable bytes, ≤4,096 bytes | unsigned 64-bit sum of byte values, including zero; empty is valid |
| `copy_bytes` | nonempty bytes, ≤4,096; caller-owned output pointer slot | status 0 and caller owns copy; status 1 invalid arguments; status 3 allocation failure; output slot null on failure when valid |
| `release_bytes` | matching library-owned allocation not yet released, or NULL | void; no use of pointer after release |

The public Python wrappers accept empty bytes and return `b''` directly for an empty copy. For batch aggregation, the largest absolute sum is `65,536 × 20,000 = 1,310,720,000`, safely inside signed 64-bit range. `int` multiplication for the scalar result is safe even with a conforming minimum 16-bit C int because 20,000 fits. The byte sum maximum is `4,096 × 255 = 1,044,480` on this 8-bit-byte environment. Batch storage on tested ABI is at most `65,536 × 4 = 262,144` bytes (256 KiB) for the native array alone; the Python tuple and integers, output structure and allocator overhead are extra. These are designed bounds, not observed RSS measurements. All functions are synchronous and do not retain borrowed input pointers after returning.

### 5.2 Save `native.h`

```c
#ifndef NATIVE_H
#define NATIVE_H
#include <stddef.h>
#include <stdint.h>
#define MAX_ITEMS 65536
#define MAX_BYTES 4096
#define LIMIT 10000
/* Status: 0 success, 1 invalid length/pointer, 2 value out of range,
   3 allocation failure. Output is unchanged on error unless noted. */
typedef struct { size_t count; int64_t total; } Result;
int abi_version(void);
int double_small(int n); /* INT_MIN on invalid input */
int sum_doubled(const int *values, size_t n, Result *out);
size_t result_size(void);
size_t result_align(void);
size_t result_total_offset(void);
int byte_total(const unsigned char *data, size_t n, uint64_t *out);
/* On success *out owns n bytes; on failure *out is NULL (if out valid). */
int copy_bytes(const unsigned char *data, size_t n, unsigned char **out);
void release_bytes(unsigned char *p);
#endif
```

Header guards prevent duplicate definitions during compilation. The fixed limits define the teaching API. The `Result` structure carries two values without returning a potentially platform-sensitive struct by value. The size, alignment and offset functions let the wrapper compare the expected layout with the compiled library. The `abi_version` function is a minimal compatibility check, not a security signature or general ABI negotiation protocol.

### 5.3 Save `native.c`

```c
#include "native.h"
#include <limits.h>
#include <stdlib.h>
#include <string.h>

int abi_version(void) { return 1; }
int double_small(int n) {
    if (n < -LIMIT || n > LIMIT) return INT_MIN;
    return 2 * n;
}
int sum_doubled(const int *values, size_t n, Result *out) {
    if (!out || n > MAX_ITEMS || (n && !values)) return 1;
    int64_t total = 0;
    for (size_t i = 0; i < n; ++i) {
        if (values[i] < -LIMIT || values[i] > LIMIT) return 2;
        total += (int64_t)values[i] * 2;
    }
    out->count = n;
    out->total = total;
    return 0;
}
size_t result_size(void) { return sizeof(Result); }
size_t result_align(void) { return _Alignof(Result); }
size_t result_total_offset(void) { return offsetof(Result, total); }
int byte_total(const unsigned char *data, size_t n, uint64_t *out) {
    if (!out || n > MAX_BYTES || (n && !data)) return 1;
    uint64_t total = 0;
    for (size_t i = 0; i < n; ++i) total += data[i];
    *out = total;
    return 0;
}
int copy_bytes(const unsigned char *data, size_t n, unsigned char **out) {
    if (!out) return 1;
    *out = NULL;
    if (!n || n > MAX_BYTES || !data) return 1;
    unsigned char *p = malloc(n);
    if (!p) return 3;
    memcpy(p, data, n);
    *out = p;
    return 0;
}
void release_bytes(unsigned char *p) { free(p); }
```

Walk the implementation:

1. `double_small` checks the C input range before multiplying. The wrapper checks the Python input before conversion, preventing a huge Python integer from narrowing into an apparently valid C integer.
2. `sum_doubled` rejects a missing output, oversized count, or null nonempty input before accessing the array. It validates each value and accumulates in `int64_t`. The result fields are written only after the loop succeeds. With zero elements, it produces count and total zero without accessing input memory.
3. `byte_total` treats each byte as unsigned and includes embedded zero bytes. Length is a count of bytes, not characters.
4. `copy_bytes` initializes a valid output slot to NULL, allocates only a bounded length, checks allocation success, copies exactly `n` bytes and transfers ownership. The C routine cannot know whether a non-null address is actually valid: that is the caller's precondition.
5. `release_bytes` invokes the same allocator family used by `copy_bytes`. The pointer must not be used again after release. The library contains no mutable global teaching state; this does not certify arbitrary concurrent usage or protect shared input/output buffers.

Build the library in your private practice directory:

```bash
gcc -std=c11 -Wall -Wextra -Werror -O2 -fPIC -shared native.c -o libnative.so
file libnative.so
```

`-std=c11` selects C11; `-Wall -Wextra -Werror` catches many mistakes and makes warnings errors; `-O2` enables compiler optimizations; `-fPIC` generates position-independent code; `-shared` links a shared object. Successful compilation does not prove memory safety. The tested build produced an ELF 64-bit x86-64 shared object. On macOS a typical compiler invocation uses `-dynamiclib` and `.dylib`; Windows requires suitable DLL exports and a compatible compiler/linker. Do not substitute guessed commands for a platform-specific build contract; this lab's scripts deliberately use Linux filenames and GCC flags.

### 5.4 First `ctypes` call and CFFI ABI equivalent

The minimal `ctypes` call requires only the standard library and the compiled trusted local library. In the practice directory, the command below binds an exact signature before executing a single bounded call:

```bash
python -c 'import ctypes as c; from pathlib import Path; l=c.CDLL(str(Path("libnative.so").resolve(strict=True))); f=l.double_small; f.argtypes=[c.c_int]; f.restype=c.c_int; print(f(7))'
```

Expected output: `14`. `CDLL` loads the specified binary; a missing or incompatible library can raise `OSError`. Attribute access resolves the exported function (missing symbol may raise `AttributeError`). `argtypes` specifies argument conversions; `restype` specifies the return conversion. By default ctypes assumes an integer return type, which is dangerous for pointer and other return types. Set both for every function including no-argument functions (`[]`) and void results (`None`). Do not use `ctypes.cast` to silence a mismatch without verifying the C header.

The corresponding CFFI ABI call declares the same signature and dynamically loads the same library:

```bash
python -c 'from cffi import FFI; from pathlib import Path; f=FFI(); f.cdef("int double_small(int n);"); l=f.dlopen(str(Path("libnative.so").resolve(strict=True))); print(l.double_small(7))'
```

Expected output: `14`. The `FFI` object manages type declarations; `cdef` describes C-level names and types (not arbitrary C implementation code); `dlopen` provides access to the existing binary. In ABI mode the declarations must accurately describe the compiled layout and symbols. A successful call for input 7 is not a substitute for validation. The full binding next enforces a narrow input contract and compares results across modes.

### 5.5 Save `build_api.py`

```python
from pathlib import Path
from cffi import FFI

ROOT = Path(__file__).resolve().parent
CDEF = """
typedef struct { size_t count; int64_t total; } Result;
int abi_version(void);
int double_small(int n);
int sum_doubled(const int *values, size_t n, Result *out);
size_t result_size(void);
size_t result_align(void);
size_t result_total_offset(void);
int byte_total(const unsigned char *data, size_t n, uint64_t *out);
int copy_bytes(const unsigned char *data, size_t n, unsigned char **out);
void release_bytes(unsigned char *p);
"""

if __name__ == "__main__":
    builder = FFI()
    builder.cdef(CDEF)
    builder.set_source("_native_api", '#include "native.h"',
                       include_dirs=[str(ROOT)], sources=[str(ROOT / "native.c")],
                       extra_compile_args=["-O2", "-std=c11"])
    builder.compile(tmpdir=str(ROOT), verbose=True)
```

CFFI API mode compiles a Python extension module with C declarations from the real header. `set_source` names the generated module, provides a C include and adds the trusted C source. `compile` runs the toolchain. The `if __name__ == '__main__'` guard means importing `CDEF` from the wrapper does not compile a module unexpectedly. In a larger project, manage this build through the packaging workflow and pin the toolchain rather than compiling on every request.

```bash
python build_api.py
```

Expected artifact: `_native_api` with an interpreter/platform-specific extension suffix. The test environment created `_native_api.cpython-313-x86_64-linux-gnu.so`. A binary built for one CPython ABI is not automatically compatible with another. API mode may reduce per-call overhead and helps match headers, but does not remove the need for C-level safety checks. CFFI supports other arrangements (including out-of-line ABI mode); inline/out-of-line describes where preparation occurs and is not the same distinction as ABI/API mode. This lesson uses inline ABI mode and out-of-line compiled API mode.

### 5.6 Save `bindings.py`

```python
from pathlib import Path
import ctypes as ct
from build_api import CDEF
from cffi import FFI

ROOT = Path(__file__).resolve().parent
MAX_ITEMS = 65536
MAX_BYTES = 4096
LIMIT = 10000


def validate_int(n):
    if type(n) is not int:
        raise TypeError("expected exact int")
    if not -LIMIT <= n <= LIMIT:
        raise ValueError("integer out of range")
    return n


def validate_values(values):
    if type(values) is not tuple:
        raise TypeError("expected immutable tuple of ints")
    if len(values) > MAX_ITEMS:
        raise ValueError("too many items")
    for n in values:
        validate_int(n)
    return values


def validate_bytes(data):
    if type(data) is not bytes:
        raise TypeError("expected bytes")
    if len(data) > MAX_BYTES:
        raise ValueError("too many bytes")
    return data


def check(status):
    if status == 0:
        return
    if status in (1, 2):
        raise ValueError(f"native status {status}")
    if status == 3:
        raise MemoryError("native allocation failed")
    raise RuntimeError(f"unknown native status {status}")


class Result(ct.Structure):
    _fields_ = [("count", ct.c_size_t), ("total", ct.c_int64)]


class CTypes:
    def __init__(self):
        self.lib = ct.CDLL(str(ROOT / "libnative.so"))
        pbyte = ct.POINTER(ct.c_ubyte)
        signatures = {
            "abi_version": ([], ct.c_int),
            "double_small": ([ct.c_int], ct.c_int),
            "sum_doubled": ([ct.POINTER(ct.c_int), ct.c_size_t,
                             ct.POINTER(Result)], ct.c_int),
            "result_size": ([], ct.c_size_t),
            "result_align": ([], ct.c_size_t),
            "result_total_offset": ([], ct.c_size_t),
            "byte_total": ([pbyte, ct.c_size_t, ct.POINTER(ct.c_uint64)], ct.c_int),
            "copy_bytes": ([pbyte, ct.c_size_t, ct.POINTER(pbyte)], ct.c_int),
            "release_bytes": ([pbyte], None),
        }
        for name, (args, result) in signatures.items():
            func = getattr(self.lib, name)
            func.argtypes = args
            func.restype = result
        if (self.lib.abi_version(), self.lib.result_size(),
            self.lib.result_align(), self.lib.result_total_offset()) != (
                1, ct.sizeof(Result), ct.alignment(Result), Result.total.offset):
            raise RuntimeError("incompatible teaching ABI")

    def double(self, n):
        return self.lib.double_small(validate_int(n))

    def scalar(self, values):
        values = validate_values(values)
        call = self.lib.double_small
        return sum(call(n) for n in values)

    def _prepare(self, values):
        return (ct.c_int * len(values))(*values)

    def _prepared(self, buffer, n):
        if type(n) is not int or not 0 <= n <= MAX_ITEMS or len(buffer) != n:
            raise ValueError("prepared buffer length mismatch")
        out = Result()
        check(self.lib.sum_doubled(buffer, n, ct.byref(out)))
        if out.count != n:
            raise RuntimeError("unexpected result count")
        return out.total

    def batch(self, values):
        values = validate_values(values)
        return self._prepared(self._prepare(values), len(values))

    def bytes_total(self, data):
        data = validate_bytes(data)
        buf = (ct.c_ubyte * len(data)).from_buffer_copy(data)
        out = ct.c_uint64()
        check(self.lib.byte_total(buf, len(data), ct.byref(out)))
        return out.value

    def owned_copy(self, data):
        data = validate_bytes(data)
        if not data:
            return b""
        buf = (ct.c_ubyte * len(data)).from_buffer_copy(data)
        out = ct.POINTER(ct.c_ubyte)()
        check(self.lib.copy_bytes(buf, len(data), ct.byref(out)))
        try:
            if not out:
                raise RuntimeError("unexpected NULL")
            return ct.string_at(out, len(data))
        finally:
            self.lib.release_bytes(out)


class CFFI:
    def __init__(self, api=False):
        if api:
            from _native_api import ffi, lib
            self.ffi, self.lib = ffi, lib
        else:
            self.ffi = FFI()
            self.ffi.cdef(CDEF)
            self.lib = self.ffi.dlopen(str(ROOT / "libnative.so"))
        f, l = self.ffi, self.lib
        if (l.abi_version(), l.result_size(), l.result_align(),
            l.result_total_offset()) != (1, f.sizeof("Result"),
            f.alignof("Result"), f.offsetof("Result", "total")):
            raise RuntimeError("incompatible teaching ABI")

    def double(self, n):
        return self.lib.double_small(validate_int(n))

    def scalar(self, values):
        values = validate_values(values)
        call = self.lib.double_small
        return sum(call(n) for n in values)

    def _prepare(self, values):
        return self.ffi.new("int[]", values)

    def _prepared(self, buffer, n):
        if type(n) is not int or not 0 <= n <= MAX_ITEMS or len(buffer) != n:
            raise ValueError("prepared buffer length mismatch")
        out = self.ffi.new("Result *")
        check(self.lib.sum_doubled(buffer, n, out))
        if out.count != n:
            raise RuntimeError("unexpected result count")
        return out.total

    def batch(self, values):
        values = validate_values(values)
        return self._prepared(self._prepare(values), len(values))

    def bytes_total(self, data):
        data = validate_bytes(data)
        out = self.ffi.new("uint64_t *")
        with self.ffi.from_buffer("const unsigned char[]", data) as buf:
            check(self.lib.byte_total(buf, len(data), out))
        return out[0]

    def owned_copy(self, data):
        data = validate_bytes(data)
        if not data:
            return b""
        out = self.ffi.new("unsigned char **")
        with self.ffi.from_buffer("const unsigned char[]", data) as buf:
            check(self.lib.copy_bytes(buf, len(data), out))
        try:
            if out[0] == self.ffi.NULL:
                raise RuntimeError("unexpected NULL")
            return bytes(self.ffi.buffer(out[0], len(data)))
        finally:
            self.lib.release_bytes(out[0])


def python_sum(values):
    return sum(n * 2 for n in validate_values(values))


if __name__ == "__main__":
    print("c_int:", ct.c_int(7).value, "bytes:", ct.sizeof(ct.c_int))
    for name, binding in [("ctypes", CTypes()), ("CFFI ABI", CFFI()),
                          ("CFFI API", CFFI(api=True))]:
        print(name, binding.double(7), binding.batch((1, -2, 3)),
              binding.bytes_total(b"A\x00B"), binding.owned_copy(b"A\x00B"))
```

The full demonstration requires CFFI installed because it compares all three paths. The earlier minimal ctypes command does not. Keep this wrapper in a controlled directory with the exact library it was built to load. An absolute path avoids accidentally resolving a same-named library from the current directory/search path, but dependency search and file integrity still matter; this is not proof against tampering. Ensure directory permissions and dependencies are trusted. Never accept a caller-provided library path or symbol name from untrusted input.

Run `python bindings.py`. Actual observed output:

```text
c_int: 7 bytes: 4
ctypes 14 4 131 b'A\x00B'
CFFI ABI 14 4 131 b'A\x00B'
CFFI API 14 4 131 b'A\x00B'
```

### 5.7 Walkthrough: from `(1,-2,3)` to result `4`

```text
Python tuple: (1, -2, 3)
   | strict validation, length 3
   v
Native array: [1][-2][3]    output storage: Result
   | pointer + count + output address
   v
C loop: total = 0 -> 2 -> -2 -> 4
   | count=3, total=4, status=0
   v
Binding: check status and count -> Python int 4
```

For ctypes, `ct.byref(out)` passes a lightweight reference to the output structure. `ct.pointer(out)` would create a pointer object; both require the referred storage to remain live. `ct.POINTER(Result)` declares the pointer type, not a newly allocated Result. In CFFI, `ffi.new('Result *')` owns one Result and `out.total` accesses its field. In each backend, `_prepare` and `_prepared` are private helpers for the benchmark; their precondition is a valid buffer created by the same backend from previously validated data. They are not a public safe interface for arbitrary cdata, pointer casts or raw addresses. The length check is additional protection, not proof of pointer provenance. Public `batch` owns validation and conversion. `scalar` validates the same tuple then makes a native crossing per item; it demonstrates overhead, not a preferred production implementation. `python_sum` uses identical validation.

For bytes, ctypes copies into an owning array with `from_buffer_copy`. CFFI borrows the compatible bytes buffer with a context-managed `from_buffer`, passing the length separately. This particular C function is read-only and does not retain the pointer. The output slot is initialized and owned by the wrapper. For `owned_copy`, C allocates its own storage, Python copies the returned bytes while the pointer is valid, and `finally` calls the matching native deallocator even if the Python conversion raises. Returning a view of freed storage would violate the contract; the implementation returns a separate immutable Python bytes object. `copy_bytes`'s failure contract ensures no outstanding native allocation on a nonzero status. `release_bytes` is not an idempotent free for the same nonnull address. The wrapper does not expose that address to consumers.

### 5.8 Errors, callbacks and GIL considerations

The lab uses explicit status codes instead of `errno`. Map known codes to Python exceptions and treat unknown ones as unexpected errors. In a real API that documents `errno`, use `ctypes.CDLL(..., use_errno=True)` and read `ctypes.get_errno()` immediately after a failure-indicating result; CFFI exposes `ffi.errno`. On Windows some APIs use a separate last-error mechanism. Do not assume every successful call clears stale errno or every failed call sets it. `ctypes.errcheck` is another way to centralize documented result checking. Here the explicit `check` function is simpler and shared across backends. It cannot recover from undefined behavior such as an out-of-bounds write; validate and isolate before execution.

A callback reverses the direction: C receives a function pointer and later invokes Python. `ctypes.CFUNCTYPE(return_type, argument_types...)` creates a C-callable callback for the appropriate calling convention; CFFI has `ffi.callback` in supported modes and compiled `extern "Python"` mechanisms in API mode. In either case keep the callback object and any context alive until native code is guaranteed to stop invoking it, define error handling inside the Python callback (translate exceptions into a documented status; do not propagate Python exceptions across a C ABI), and handle threads and reentrancy explicitly. Do not register a callback and immediately discard its owning Python reference. Native-created threads may enter Python differently from Python-created threads. A callback that acquires a lock already held by the calling code can deadlock. Callback implementation and multithreaded callback execution are awareness only here; no callback is registered in the lab.

On a conventional GIL-enabled CPython build, ordinary foreign calls through `ctypes.CDLL` release the GIL during native execution and reacquire it afterwards; `PyDLL` intentionally keeps it for Python C API calls. CFFI's ordinary calls into C also permit GIL release on GIL-enabled builds. Python argument conversion and Python result handling are not thereby free of interpreter overhead. Do not use `PyDLL` for ordinary C code simply to avoid a concurrency design problem. The GIL is not a lock for C global state or native buffers. If two threads call a non-reentrant library or share mutable buffers, follow the library's thread-safety contract, use exclusive ownership or a suitable lock and test in the supported runtime. Free-threaded CPython 3.13 is optional and experimental; check the actual build and GIL state, extension compatibility, and library-level synchronization. The tests here are sequential and do not establish thread safety, GIL release timing, parallel speedup or free-threaded compatibility. Calling native code synchronously on an asyncio loop still occupies the loop thread even if it releases the GIL; cancellation of an awaiting coroutine is not a native-function interrupt. Keep ownership until actual completion and use bounded worker isolation for long calls where appropriate.

## 6. Verify correctness, failure behavior and cleanup

Save `test_bindings.py`:

```python
import ctypes as ct
import unittest
from unittest.mock import patch, Mock
from bindings import CTypes, CFFI, Result, python_sum, check, MAX_ITEMS


class Tests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.backends = [CTypes(), CFFI(), CFFI(api=True)]

    def test_scalar(self):
        for b in self.backends:
            for n in (-10000, -1, 0, 1, 10000):
                self.assertEqual(b.double(n), 2 * n)

    def test_batch(self):
        for b in self.backends:
            for xs in ((), (0,), (1, -2, 3), (-10000, 10000),
                       (10000,) * MAX_ITEMS):
                expected = python_sum(xs)
                self.assertEqual(b.batch(xs), expected)
                self.assertEqual(b.scalar(xs), expected)

    def test_reject_input(self):
        for b in self.backends:
            for n in (True, 1.0, "1", None):
                with self.assertRaises(TypeError):
                    b.double(n)
            for n in (-10001, 10001, 2**100):
                with self.assertRaises(ValueError):
                    b.double(n)
            with self.assertRaises(TypeError):
                b.batch([1, 2])
            with self.assertRaises(TypeError):
                b.scalar((True,))
            with self.assertRaises(ValueError):
                b.batch((0,) * (MAX_ITEMS + 1))
            with self.assertRaises(ValueError):
                b.batch((10001,))

    def test_binary(self):
        for b in self.backends:
            for data in (b"", b"A\x00B", b"\xff" * 4096,
                         "বাংলা".encode("utf-8")):
                self.assertEqual(b.bytes_total(data), sum(data))
                self.assertEqual(b.owned_copy(data), data)
            with self.assertRaises(ValueError):
                b.owned_copy(b"x" * 4097)
            with self.assertRaises(TypeError):
                b.bytes_total(bytearray(b"x"))

    def test_prepared_length(self):
        for b in self.backends:
            buf = b._prepare((1, 2))
            with self.assertRaises(ValueError):
                b._prepared(buf, 3)
            self.assertEqual(b._prepared(buf, 2), 6)

    def test_native_safe_rejections(self):
        b = self.backends[0]
        out = Result(99, 123)
        # No invalid address is dereferenced: native checks NULL and length first.
        self.assertEqual(b.lib.sum_doubled(None, 1, ct.byref(out)), 1)
        self.assertEqual(b.lib.sum_doubled(None, MAX_ITEMS + 1, ct.byref(out)), 1)
        valid_buffer = (ct.c_int * 1)(10001)
        self.assertEqual(b.lib.sum_doubled(valid_buffer, 1, ct.byref(out)), 2)
        self.assertEqual((out.count, out.total), (99, 123))

    def test_status_mapping(self):
        self.assertIsNone(check(0))
        for status, error in [(1, ValueError), (2, ValueError),
                              (3, MemoryError), (99, RuntimeError)]:
            with self.assertRaises(error):
                check(status)

    def test_cleanup_on_copy_failure(self):
        b = self.backends[0]
        free = Mock(wraps=b.lib.release_bytes)
        with patch.object(b.lib, "release_bytes", free):
            with patch("bindings.ct.string_at", side_effect=RuntimeError("injected")):
                with self.assertRaisesRegex(RuntimeError, "injected"):
                    b.owned_copy(b"abc")
        free.assert_called_once()
        self.assertEqual(b.owned_copy(b"abc"), b"abc")

    def test_repeated_copy(self):
        for b in self.backends:
            for i in range(100):
                data = bytes([i]) * 64
                self.assertEqual(b.owned_copy(data), data)


if __name__ == "__main__":
    unittest.main()
```

Run the tests as a separate controlled process. On Linux the `timeout` command from GNU coreutils can set a wall-time boundary for this synthetic lab; do not treat termination as guaranteed graceful cleanup. The execution environment used an external 20-second tool limit for the combined tests/benchmark. On a learner machine use a reasonable bounded limit (for example 30 seconds for tests, 60 seconds for this benchmark); do not increase limits indefinitely if a process hangs.

```bash
python -m unittest -v
```

Expected successful result: nine test methods pass. Each normal input test runs across three backends where relevant. The tests cover exact integers and both endpoints, zero elements, maximum batch size, invalid types including bool, overflow-sized Python integers, oversized batches and byte buffers, embedded NUL and UTF-8, prepared length mismatch, C-side safe rejections, status conversion, repeated allocations and an injected failure in the ctypes copy path. Native failure tests only use null pointers or valid owned arrays; they never dereference an invalid address or intentionally overrun a buffer. The injected failure verifies that `release_bytes` is called once while propagating the original exception. It does not prove the absence of every leak or prove that malloc failure can be reproduced; the allocation-failure status mapping is tested without intentionally exhausting RAM. Repeated successful copying is a functional stress check, not a native heap-leak detector.

For additional confidence in production, run native memory-safety tools (e.g., AddressSanitizer/UndefinedBehaviorSanitizer in a dedicated C test build, or approved memory-analysis tools), compiler warnings, independent reference tests and ABI compatibility checks on every supported environment. A Python-only allocation trace cannot comprehensively detect native heap leaks. No sanitizer, native heap profiler, or malicious input fuzzing run is claimed here. Never induce a crash as a teaching requirement. If an unexpected segmentation fault occurs, stop using that binary, retain a sanitized error record, check the exact header, signatures, capacities, lifetimes and target ABI, and rebuild from reviewed source. Do not retry a corrupted process.

## 7. Performance experiment: scalar, batch and preconverted buffers

### 7.1 Why a native call is not automatically faster

Use an analytic cost model, not a universal timing formula:

```text
T_python(N)       = validation + Python compute(N)
T_scalar(N)       = validation + N * boundary_cost + native compute(N)
T_batch(N)        = validation + conversion(N) + boundary_cost + native compute(N)
T_prepared(N)     = one boundary + native compute(N) + small output handling
```

The simplified model hides Python iterator overhead, allocation, checks and other factors. All actual timings include the corresponding wrapper costs. With a prepared buffer, initial validation and materialization occurred before the clock; if each request starts with Python objects, this is not an equivalent end-to-end candidate. The compiled C loop and Python loop are both O(N); a native loop can have a smaller constant factor, but conversion is also O(N). The batch uses O(N) additional native array storage (bounded by the lab limit), while the scalar and Python reduction use constant extra working storage excluding input and transient Python objects (for these bounded values). The reusable buffer costs storage for its lifetime. A prepared buffer becomes inappropriate if it is mutated, resized, stale or shared without an ownership contract.

Suppose, hypothetically, each call costs 0.4 µs, conversion is 0.05 µs/item, and native computation costs 0.01 µs/item. For 1,000 items, a scalar approach would have 400 µs of boundary cost alone. The batch would have 50 µs conversion + 0.4 µs boundary + 10 µs compute = 60.4 µs excluding validation and other overhead. This is an illustrative model only. The actual implementation below measures both scopes. Reuse of a prepared buffer across K operations amortizes conversion to approximately conversion/K per operation; it does not eliminate its first-use cost or retention cost. Do not choose a batch size from one measurement; larger batches can increase time-to-first-result, peak memory, failure blast radius and queueing delay.

### 7.2 Experimental design

Two deterministic tuples of 16 and 8,192 integers use the same cyclic distribution. Compare the pure-Python reference and, for each of the three backends, scalar, batch including Python validation/conversion, and prepared-buffer paths. Library loading, compiler time, input tuple creation and prepared buffer setup are outside timed regions. Each implementation is warmed three times and checked against the same expected result. Seven repeated batches rotate and reverse ordering to reduce systematic order bias; 200 operations per repeat for small input and 15 for large input. Elapsed monotonic wall-clock time is measured using `perf_counter_ns`, divided by batch iterations, and converted to microseconds. No profiler is active. The last result of each timed batch is checked outside timing; automated tests establish independent boundary behavior. This is an in-memory compute benchmark, not an end-to-end service/load test. CPU frequency, thermal conditions and competing activity are not fully controlled. Keep all observations; do not select just the fastest run.

Save `measure.py`:

```python
import json
import platform
import statistics
import sys
import sysconfig
import time
import cffi
from bindings import CTypes, CFFI, python_sum, validate_values


def measure():
    backends = {"ctypes": CTypes(), "cffi_abi": CFFI(), "cffi_api": CFFI(api=True)}
    report = {"python": sys.version, "platform": platform.platform(),
              "machine": platform.machine(), "cffi": cffi.__version__,
              "gil_enabled": sys._is_gil_enabled(),
              "build_gil_disabled": sysconfig.get_config_var("Py_GIL_DISABLED"),
              "workloads": {}}
    for size, iterations in [(16, 200), (8192, 15)]:
        xs = tuple(i % 201 - 100 for i in range(size))
        validate_values(xs)
        expected = python_sum(xs)
        calls = {"python": lambda: python_sum(xs)}
        prepared = {name: b._prepare(xs) for name, b in backends.items()}
        for name, b in backends.items():
            calls[name + "_scalar"] = lambda b=b: b.scalar(xs)
            calls[name + "_batch"] = lambda b=b: b.batch(xs)
            calls[name + "_prepared"] = lambda b=b, name=name: b._prepared(prepared[name], len(xs))
        for call in calls.values():
            for _ in range(3):
                if call() != expected:
                    raise RuntimeError("incorrect result")
        observations = {name: [] for name in calls}
        names = list(calls)
        for repeat in range(7):
            order = names[repeat:] + names[:repeat]
            if repeat % 2:
                order.reverse()
            for name in order:
                call = calls[name]
                start = time.perf_counter_ns()
                for _ in range(iterations):
                    result = call()
                elapsed = time.perf_counter_ns() - start
                if result != expected:
                    raise RuntimeError("incorrect timed result")
                observations[name].append(elapsed / iterations / 1000)
        report["workloads"][str(size)] = {
            "iterations": iterations, "expected": expected,
            "samples_us": observations,
            "median_us": {k: statistics.median(v) for k, v in observations.items()},
        }
    return report


if __name__ == "__main__":
    print(json.dumps(measure(), indent=2))
```

Execute `python measure.py > results.json` in your practice directory; choose a fresh output filename for each new experiment rather than overwriting retained evidence. Inspect raw samples and median. The prepared data and library instances remain alive until measurement completes, and the benchmark does not mutate them. The script uses conventional CPython 3.13's GIL inspection API; use a version-aware check if adapting it for older runtimes. All implementation paths are executed in one benchmark process; order rotation is not complete environmental isolation. Run additional independent process repetitions before making a release decision.

### 7.3 Actual local observations

Measured on CPython 3.13.5, Linux x86-64, GCC 14.2.0, CFFI 2.0.0; GIL enabled. Times in µs per complete operation in the specified scope. Median and observed minimum–maximum are from seven samples. These ranges are descriptive, not confidence intervals.

| Path | 16 values median (range) µs | 8,192 values median (range) µs |
|---|---:|---:|
| python | 1.698 (1.673–2.028) | 710.094 (706.809–732.568) |
| ctypes scalar | 5.410 (5.266–5.648) | 2531.356 (2417.786–2661.928) |
| ctypes batch | 3.584 (3.525–3.691) | 1181.052 (1161.971–1767.328) |
| ctypes prepared | 0.952 (0.940–0.980) | 6.694 (5.880–7.668) |
| cffi abi scalar | 4.407 (4.344–4.601) | 1994.784 (1959.382–2353.418) |
| cffi abi batch | 2.673 (2.564–2.812) | 723.395 (706.657–761.700) |
| cffi abi prepared | 0.827 (0.754–0.946) | 6.575 (5.648–6.950) |
| cffi api scalar | 2.718 (2.672–2.908) | 1187.925 (1172.768–1233.168) |
| cffi api batch | 2.303 (2.212–2.393) | 724.814 (706.361–885.707) |
| cffi api prepared | 0.528 (0.509–0.579) | 5.852 (5.362–8.035) |

The checksums were -2960 and -7448 respectively. All 140 timing observations were recorded (2 workloads × 10 paths × 7 repeats).

For the larger workload, ctypes scalar-to-batch median ratio = 2531.356/1181.052 = 2.143×. The conversion-inclusive ctypes batch took 66.32% longer than pure Python. The two CFFI conversion-inclusive batch medians were 1.87% and 2.07% higher, respectively, with overlapping sample ranges.

The comparison has two different interpretations. For the public APIs, Python, ctypes scalar/batch and CFFI scalar/batch include validation on every call and consume the same input tuple. The prepared-buffer rows measure the reusable native representation instead; they do not include validation/conversion and must not be reported as end-to-end speedups. For 8,192 values the ctypes batch was faster than ctypes scalar, but still slower than pure Python. The CFFI batch medians were also slightly above Python, and their observed ranges overlap the Python range; the public CFFI-versus-Python timing comparison is inconclusive. For 16 items all public native candidates had higher observed median and nonoverlapping observed ranges against Python in this run. None demonstrates a conversion-inclusive improvement. The prepared paths clearly show the value of avoiding repeated conversion for already-owned native data in this particular workload. They do not prove that a service starting with fresh Python tuples becomes faster. CFFI API and ABI rows overlap at large prepared-batch scale; do not declare API universally faster on these results.

A worked calculation using the observed large-input medians: `ctypes_scalar / ctypes_batch` gives the local benefit of batching within the ctypes wrapper, while `python / ctypes_batch` is less than one and therefore not a speedup. Prepared measurements are not directly comparable with the public contract. Retain the raw evidence and investigate input representation before deciding whether to adopt native integration. No native heap peak, RSS, CPU-only time or service p95/p99 was measured. The previous memory lessons own those measurement approaches.

### 7.4 From measurement to an engineering decision

First profile a representative application using the earlier lessons. Establish a correct baseline and measure its hot path, not a made-up target. A pure-Python algorithm or existing optimized library may remove more work at lower risk. Only then design a native candidate with explicit ABI/ownership and failure policies. Compare public inputs end-to-end, and separately measure already-native buffers if the actual application has them. Measure native heap usage or RSS using appropriate tools in separate runs; Python-traced memory is not a total native allocation metric. Re-run correctness tests against unchanged contracts, review memory safety, packaging and maintenance, and document an operational rollback or disable path. Reject the candidate if the benefit does not justify the risk. For this particular lab, retain pure Python for fresh tuple inputs unless further representative evidence changes the decision; the native route is useful for learning or for a different application that already owns C-compatible buffers. A historical cross-revision performance gate requires the baseline artifact and controlled environment discussed in File 10; these measurements are same-checkout comparisons, not CI regression results.

## 8. Production architecture, troubleshooting and engineering trade-offs

### 8.1 Selecting an interface

| Option | When appropriate | Costs and limitations |
|---|---|---|
| Pure Python | Small operations, simple semantics, sufficient throughput | Interpreter overhead for suitable compute-heavy workloads; easiest review and portability |
| Existing maintained package | Mature numerical, compression or parsing functionality | Dependency lifecycle, licensing, ABI/wheel availability, input conversions |
| ctypes | Small, stable C ABI; avoid extra Python dependency | Manual signature/layout declarations and low-level ownership; runtime errors may be severe |
| CFFI ABI mode | Trusted existing C binary and declarations, no compilation of the bridge at use time | Extra dependency; precise ABI knowledge required; general call overhead |
| CFFI API mode | Header available, controlled build and distribution, complex stable interface | Build tooling and compatible extension artifact; generated glue does not guarantee memory safety |
| Custom native extension | Measured need for tight runtime integration | Deeper ownership, C API/ABI, packaging and concurrency responsibilities; File 09 awareness |
| Isolated native worker | Fault-containment or operational isolation matters | IPC, process startup, copies, timeouts, access controls and recovery cost |

A production wrapper should separate a validated Python-facing contract from internal ABI declarations, restrict trusted library locations, own buffer lifetimes, map errors, and keep native-specific concerns out of domain logic. For long-running or higher-risk native operations, a bounded worker process may isolate crashes; use OS sandboxing or least privilege where required, bounded IPC, monitoring, timeouts and restart policy. Do not serialize arbitrary pointers across processes: each has its own virtual address space. Native handles are process-local unless an explicit OS-level sharing mechanism says otherwise. Stop accepting work before closing native resources, wait for in-flight operations, and do not unload a library while callbacks or function pointers can still reference its code.

```text
Validated application interface
   -> bounded input conversion / buffer owner
   -> binding adapter (ctypes or CFFI)
   -> reviewed native function
   -> status + bounded result conversion
   -> explicit release of owned native resources
```

| Symptom | Diagnostic hypothesis | Safe corrective action |
|---|---|---|
| Cannot load shared library | Wrong target, absent file/dependency, unsupported runtime | Check build artifact, architecture, dependency graph and trusted paths; rebuild from source. |
| Symbol missing | Declaration/export/version mismatch | Compare the exact header with exported symbols and expected ABI version; do not guess a name. |
| Nonsensical or truncated return | Incorrect `restype`, signedness, width or declaration | Check function prototype and type sizes, retest boundary values. |
| Layout mismatch | Struct order, alignment, packing or compiler ABI mismatch | Compare C probes and wrapper field layout; do not force packing to hide mismatch. |
| Access violation or segfault | Invalid pointer, length, lifetime, calling convention, native defect | Stop process; isolate and inspect; never continue after corruption. |
| RSS grows despite Python cleanup | Native retention, allocator reuse, mappings or other memory | Inspect native ownership and allocation evidence separately; use approved tools. |
| Slower after native rewrite | Conversion, setup and many tiny calls dominate | Measure prepared versus conversion-inclusive scopes; batch or reject change. |
| Intermittent wrong results | Shared mutable data or non-reentrant library | Review concurrency contract, use exclusive ownership/locking; do not depend on GIL. |

Security review: use source and binaries from trusted build pipelines; pin versions, validate dependency integrity, audit transitive dependencies and licenses; do not accept library paths, callback addresses, arbitrary pointers or unsafe lengths from clients. A successful ABI probe is not authentication. Validate inputs before allocations and casts; keep resource caps on bytes and item counts; ensure output lifetimes do not escape; avoid leaking memory addresses, local paths or secrets in diagnostic logs. The demo uses no credentials and only small local synthetic data. Native code can execute arbitrary instructions and load additional dependencies, so even loading a library is a trust decision. Record compiler and dependency versions, artifact hashes, supported platforms, tests and a rollback policy. Check architecture, OS and C runtime compatibility independently of the Python interpreter ABI. For free-threaded builds, repeat the tests under the actual build and verify library thread-safety; do not infer that a wheel's existence proves correctness.

Industry connections: data engineering may wrap a mature binary parser and process bounded record batches; backend systems may call a C-compatible codec; ML engineering may call numerical kernels via existing native-backed libraries; AI infrastructure may tune host-side preprocessing or buffer conversions rather than blindly rewriting kernels; SRE may use isolated workers and crash monitoring for reliability. GPU memory and device kernels require separate measurement and specialist tooling; this CPU-only example is not a GPU benchmark or an inference performance claim. In every case measure the actual boundary, correctness and operational risk. A maintained package is often preferable to owning custom unsafe code.

## 9. Independent practice, mini-design and review

Attempt these without AI assistance first. Do not copy the supplied reference implementation as your independent answer. Each exercise requires prediction, implementation, tests, evidence and a short decision. Use only locally compiled reviewed C code in a bounded subprocess. Do not deliberately trigger memory corruption, test with invalid addresses or exhaust memory.

**Exercise A — Scalar contract (foundation).** Write your own minimal `ctypes` wrapper for `double_small`. Before conversion reject non-exact integers and out-of-range values. Test -10,000, 0, 10,000, True, an oversized Python integer and a float. Predict the results and explain why `argtypes`/`restype` alone are insufficient. Evidence: independent script, test output, exact header and explanation. Add a new valid value and invalid value without AI.

**Exercise B — Binary protocol (intermediate).** Wrap `byte_total` using CFFI ABI mode independently. Accept immutable bytes with a 4,096-byte cap. Compare with Python `sum(data)` for empty data, embedded zero, UTF-8 and maximum size. Record length and expected value before running. Demonstrate borrowed-buffer lifetime using a context manager; never use a freed pointer. Acceptance: equivalent values, type/length rejection and no mutation of input. Explain why using `ffi.string` is incorrect for binary data.

**Exercise C — ABI probe and ownership (intermediate).** Create a second local C header with a structure containing a byte and a 64-bit field. Predict that padding may exist; expose C size, alignment and field offset and compare both bindings. Never call a function with intentionally wrong structure declarations; compare only layout metadata and reject mismatches before data exchange. Independently implement a bounded allocation/copy/release wrapper and inject a safe Python conversion failure to verify one release. Evidence: C code, binding, tests, observed layout and failure result. Explain why release tests do not prove universal leak freedom.

**Exercise D — Boundary benchmark (advanced).** Choose two new bounded workload sizes and implement an equivalent transformation. Profile the baseline (separately), test a scalar and batched path, and include conversion-inclusive and prepared-buffer timing scopes. Use at least seven repeats in alternating or rotated order, record raw values, variability, input identity and environment. Add a batch-size sensitivity sweep with an explicit memory budget. Do not claim improvement if observed differences are inconclusive. Deliver a one-page benchmark decision with a retained Python baseline and a rollback criterion. Use a separate memory measurement if available; clearly identify the metric and scope.

**Exercise E — Integration ADR (advanced).** Design an adapter for a hypothetical existing trusted numerical library used by an ML feature pipeline. Define source/API/ABI compatibility, input/byte caps, ownership diagram, status mapping, concurrency/locking policy, supported platform matrix and worker failure strategy. Compare pure Python, existing package, FFI and process isolation. Define correctness tests and a representative end-to-end benchmark plan; implement one narrow safe operation with a local toy library and test failure cleanup. Do not deploy the lab library as a production service. Explain which measurements would change your decision.

For every exercise, retain the exact code, expected and actual outputs, build commands and test results, all benchmark observations where relevant, compiler and Python versions, tool/dependency versions, hardware/OS/ABI information, limits, known blockers and a short explanation of the failure path. A mini-ADR may use the shared template if available; otherwise record context, decision, alternatives, evidence, risks, acceptance and rollback without claiming a template match. The module's streaming-parser project remains a separate scheduled file; native rewriting is not required for that project unless justified by evidence.

AI-assisted verification: inspect every proposed signature against the C header, check numeric bounds independently, draw the lifetime diagram, reject uncontrolled pointers and missing `finally` cleanup, and test with independent expected values. Do not allow an agent to remove tests, change limits, hide warnings or declare performance from prepared-buffer timings alone. Review the exact diff; verify package identity and build scripts before execution. Independently modify one wrapper and one test, run the original tests unchanged, add a holdout case and explain why your modification preserves the contract. Record AI assistance honestly. If you cannot explain every address, allocation and release in your code, do not advance to unsupervised native integration.

## 10. Knowledge assessment and mastery gate

Answer these without consulting the lesson first. Explain reasoning, not just the term. No answer key is supplied before the independent attempt.

1. What is the difference between a C source API and a binary ABI? Give a failure example for each.
2. Trace the journey from `native.c` to a callable Python function. Which steps occur at build time versus runtime?
3. Why can importing a shared library fail even if its filename ends in `.so`?
4. Why must you define both `argtypes` and `restype` for ctypes? What is dangerous about a default int return for a pointer?
5. Explain how a huge Python integer could become a misleading C integer if conversion occurs before validation.
6. Why does a pointer not tell a C function the capacity of its underlying buffer? Distinguish element count and byte count.
7. Given 2,000 signed C integers of 4 bytes each, calculate array bytes and explain which allocations are excluded.
8. Explain struct alignment and padding. How do the layout probes protect the binding and what do they not prove?
9. Explain why `b'A\x00B'` must be passed with an explicit length. Compare string and binary APIs.
10. Draw the owner/lifetime relationships for ctypes arrays, CFFI borrowed buffers and a library-owned `malloc` result. Which deallocator applies?
11. How does the wrapper respond to a native error status, and why can't a Python `except` reliably recover from C memory corruption?
12. Compare CFFI ABI and API modes in setup, type checking, performance and packaging responsibility.
13. What is the GIL behavior of ordinary foreign calls on conventional CPython, and why is this not a thread-safety guarantee? What additional callback lifetime concerns arise?
14. If a scalar call takes 0.5 µs of boundary overhead for each of 1,000 items and one batch call costs 0.5 µs, calculate the difference in boundary overhead only. Why is this not the total application speedup?
15. If a prepared C buffer is fast but conversion-inclusive processing is slower than pure Python, how would you decide whether to deploy it? Specify the measurements and correctness tests needed.

### Completion evidence checklist

- [ ] I can explain native code, FFI, ABI and calling convention without notes.
- [ ] I compiled a trusted library in a disposable environment, or recorded an explicit build blocker.
- [ ] I bound all demonstrated signatures and verified ABI layout and numeric bounds.
- [ ] I tested scalar/batch parity, empty and maximum input, invalid types, binary data and cleanup.
- [ ] I can draw buffer ownership, distinguish borrowing/copying, and identify a matching release operation.
- [ ] I measured equivalent scalar, batch and Python operations and distinguished prepared-buffer scope.
- [ ] I retained all samples and explained noise and resource trade-offs without unsupported speed claims.
- [ ] I completed independent exercises, including safe failure tests and a no-AI change.
- [ ] I explained platform/build and GIL constraints without claiming untested compatibility or thread safety.
- [ ] I defended a native-adoption or rejection decision and recorded limitations.

A missing compiler/CFFI environment, blocked verification or unresolved conceptual gap means the relevant competency remains pending. Merely reading a lesson or executing its example does not establish mastery. Repeat prerequisite practice before advancing. File 09 builds on these skills to explain C-extension, C++ and Rust binding approaches; deeper compiler, native language and CPython internals remain outside this lesson.

### Further reading

- [Python 3.13 ctypes documentation](https://docs.python.org/3.13/library/ctypes.html)
- [CFFI overview](https://cffi.readthedocs.io/en/stable/overview.html), [runtime usage](https://cffi.readthedocs.io/en/stable/using.html), [reference](https://cffi.readthedocs.io/en/stable/ref.html)
- [CFFI 2.0.0 package metadata](https://pypi.org/project/cffi/2.0.0/)
- [GCC linking options](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)
- [Python 3.13 free threading](https://docs.python.org/3.13/howto/free-threading-python.html)
