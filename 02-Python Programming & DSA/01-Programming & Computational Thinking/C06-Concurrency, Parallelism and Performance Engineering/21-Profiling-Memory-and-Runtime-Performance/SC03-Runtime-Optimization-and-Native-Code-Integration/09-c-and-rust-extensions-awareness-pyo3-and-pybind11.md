# C and Rust Extensions Awareness — PyO3 and pybind11

**File:** `09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md`  
**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC03-Runtime-Optimization-and-Native-Code-Integration  
**Scheduled position:** 32/37 category; 11/16 module.  
**Teaching baseline:** conventional CPython 3.13; Linux x86-64 for the demonstrated builds.  
**Suggested learning effort:** 5–8 hours, plus optional Rust toolchain setup and independent work.

## 1. Purpose and learning path

Imagine your Python preprocessing pipeline reads a byte buffer and repeatedly performs a simple calculation on each byte. Profiling shows that most of the execution time is spent evaluating the loop rather than reading the file. You have already checked the algorithm, removed unnecessary allocations, and investigated existing libraries. If the measured bottleneck still matters to the application's performance budget, you might move that small computation into compiled code and keep the rest of your program in Python.

A native extension is one way to do this. This lesson teaches the architecture of extensions, not a new systems programming language from scratch. We will expose the same bounded byte-counting operation in C, C++ with pybind11, and Rust with PyO3. The first two are actual local builds; the Rust example is an optional, uncompiled exercise. Do not substitute a successful Python fallback for a successful Rust build.

### Prerequisite checkpoint

| Prior knowledge | Self-check | Remediation |
|---|---|---|
| Computer Fundamentals: process, memory, CPU and OS loader | Explain why native code executing in a Python process can corrupt its address space. | Revise CPU, virtual memory and process isolation. |
| C01 functions, collections, integer arithmetic | Predict `sum(b >= 128 for b in b'\x00\xff')`. | Revise Modules 04–05. |
| C02 bytes, encoding and file/resource handling | Why are byte counts different from Unicode character counts? | Revise Modules 06, 14, 15. |
| C03 object model, references and ownership | Explain why dropping a variable does not always destroy an object. | Revise Modules 12–13 and 21.06. |
| C04 package and API engineering | Distinguish import package, distribution, compiled library and wheel. | Revise Module 08 and preview Module 22 binary compatibility. |
| C05 testing, validation, security | Write boundary and invalid-type tests before writing an implementation. | Revise Modules 09, 17, 20. |
| Module 19 GIL and concurrency | Explain why releasing the GIL does not prevent races. | Revise 19.02, 19.05, 19.14. |
| Module 21 measurements and native FFI | Distinguish a conversion-inclusive measurement from a prepared buffer benchmark. | Revise 21.01–03, 21.10, 21.04–07, 21.08 and 21.11. |

Module 22 owns comprehensive build, release and distribution engineering; its relevant binary-compatibility concepts are a bridge here if not yet studied. Module 27 owns deep interpreter internals. Do not delay the conceptual lesson merely because Rust is unavailable, but record incomplete tool-specific practice honestly.

### Learning outcomes

You should be able to explain CPython extension initialization; identify C API reference ownership and error conventions; compare FFI with compiled extensions; trace pybind11 and PyO3 argument and result conversion; reason about GIL, thread attachment, safe buffer lifetimes and ABI boundaries; build a small extension where tools permit; design meaningful functional and performance tests; and defend whether the native rewrite should be adopted. The final parser project does not require native code: use a native optimization only when evidence justifies it.

Learning sequence: understand → predict → read an official example → build and trace → verify → measure → investigate → independently modify → defend.

## 2. Foundations — from Python call to machine code

### 2.1 Native library, FFI and extension module

A compiler translates source into machine instructions and associated metadata. A linker combines object files and resolves dependencies; a loader maps a suitable binary into a running process and resolves symbols as required. A shared library is a binary capable of being loaded into a process, but not every shared library is an importable Python module.

An API is the contract visible to a caller (names, parameter types, return values, errors and semantics). An ABI is a binary-level contract (machine architecture, calling convention, size and layout of types, symbol naming, and binary compatibility). Source code can compile on two machines yet produce incompatible binaries. A Python integer has arbitrary precision, while a C `int` has implementation-dependent width and a Rust `u8` holds 0–255. A boundary must define conversion and failure behavior rather than silently truncate.

| Mechanism | Entry path | Most useful when | Primary additional obligations |
|---|---|---|---|
| `ctypes` | Python wrapper dynamically calls C ABI symbols | Existing small C library, simple signatures | Exact signatures, ownership, loading and callback rules |
| CFFI ABI | Python declarations plus dynamic loader | Existing C ABI | Correct declarations and runtime library compatibility |
| CFFI API | Generated compiled wrapper plus C headers | Existing C library requiring compile-time checking | Build and binary packaging |
| CPython C API | Importable native module exposing Python functions | Small C implementation needing Python runtime access | Explicit Python reference/error handling |
| pybind11 | C++ binding layer over Python APIs | Existing C++ library, classes and templates | Conversion, RAII, C++ ABI and lifetime policy |
| PyO3 | Rust binding layer over Python APIs | Rust implementation or ecosystem integration | Cargo dependencies, ownership, Python thread attachment and wheel compatibility |

The distinctions are architectural, not mutually exclusive: CFFI API mode can itself create an extension, and an extension can call a third-party native library through its C ABI. A C++ library with mangled symbols is not automatically usable through `ctypes`; an explicit stable C wrapper is often required. PyO3 does not bind arbitrary C++ libraries for you. pybind11 is not a Rust framework. Neither automatically gives zero-copy conversion, releases the GIL, nor makes incorrect code safe.

```text
Python application (public contract and fallback)
   |
   +--> FFI adapter --> existing C ABI --> native function
   |
   +--> importable extension (Python-facing entry point)
          |-- C method table / CPython C API
          |-- pybind11-generated C++ binding
          `-- PyO3-generated Rust binding
                    |
                    v
            validate / borrow or convert / compute
                    |
                    v
            Python result or Python exception
```

### 2.2 Minimal language bridge

You only need these ideas for the lab: C uses declared types and pointer values; `T *p` holds an address to an object of type `T`; `&x` takes the address of a variable so an API can fill it. A C array is indexed from zero and raw pointer access is not automatically bounds-checked. C++ adds constructs such as references (`const T&` means read-only access through that reference), namespaces, templates and destructors. RAII (resource acquisition is initialization) ties resources to object lifetimes, making scope exit useful for cleanup. It is not a substitute for a correct ownership design. Rust distinguishes owned values from borrowed references such as `&[u8]` (a borrowed byte slice with a length); its compiler checks many lifetime and aliasing constraints in safe Rust. `Result<T,E>` expresses success or error explicitly. Traits provide behavior interfaces. You do not need to write unsafe Rust, custom allocators or a compiler in this module.

A byte buffer may contain zeros. Never use a C string length function to determine arbitrary binary input length. A Python `bytes` value stores immutable bytes and provides a length; the native view must use the actual length. A `bytearray` can be mutated, so accepting it would require a different synchronization, export and mutation contract. Do not widen the interface accidentally just to make conversion convenient.

### 2.3 How importing a native module works

For a local module named `c_native`, CPython finds a matching extension file through its import machinery. On the lab platform the file has a suffix such as `.cpython-313-x86_64-linux-gnu.so`. The OS loader loads the binary; CPython looks for the appropriate initialization entry point, `PyInit_c_native`. That function creates/returns a module (or participates in multi-phase initialization, depending on design). A method table or generated wrapper registers the exposed function. Subsequent calls to that function go through the binding to compiled code. The ordinary Python `import` statement is not recompiling the module each time.

```text
import c_native
  -> locate matching extension suffix on module search path
  -> load binary, resolve dependencies and PyInit_c_native
  -> initialize module, register count_high
  -> module available to caller

c_native.count_high(data)
  -> callable wrapper with Python arguments
  -> validate object, obtain pointer + length
  -> native bounded loop
  -> box integer as Python object (or raise)
```

On Windows a typical extension is a `.pyd`; on macOS and Linux a Python extension commonly has a `.so` suffix, while the general shared-library format on macOS often uses `.dylib`. Use the actual interpreter's extension suffix rather than renaming binaries to force compatibility. Naming the initialization symbol incorrectly causes import failure. A successfully loaded binary executes inside the same process as Python; a segmentation fault or invalid write can terminate or corrupt the whole process. A Python exception handler does not repair that.

## 3. Ownership, representation and errors

### 3.1 CPython reference management

A `PyObject *` is a pointer used to refer to a Python object. The C API provides functions for operations on objects; do not access undocumented layout fields directly. A borrowed reference is valid only while the relevant ownership guarantee holds. A new reference gives the recipient a responsibility to release it or transfer it to another documented owner. An API that steals a reference takes over a specified ownership responsibility; read its contract carefully, including failure paths. `Py_INCREF`/`Py_DECREF` manage strong references, not arbitrary C allocations. Decrementing a reference can trigger destruction and possibly Python code, so the order of cleanup matters. Do not decrement borrowed references you do not own.

In the example below `METH_O` supplies the argument object for a single positional argument. `PyBytes_AsStringAndSize` writes a pointer and length into local variables; the pointer refers to bytes storage owned by the original Python object. We do not modify, free or store it past the call. The returned `PyLong_FromSsize_t` value is a new reference handed to the caller; returning it directly is appropriate. If that allocation fails, the API returns `NULL` with an exception set. Returning `NULL` with no exception, or returning an object while an exception is pending, violates the Python-facing contract.

| Item | Owner | Lifetime and action |
|---|---|---|
| Input bytes | Python caller/runtime | Held alive through call; borrow read-only data only |
| Raw pointer or slice | Non-owning view | Do not persist it, mutate it or free it |
| Native count | Native stack/local value | Bounded by input length; no manual heap allocation |
| Python result | Returned reference | Transfer to caller; caller/runtime later manages it |
| Error state | Runtime thread state | Set or propagate and return correct error indicator |

Use allocator matching: memory allocated by a native allocator must be released with the matching contract; never call `free` on Python-owned bytes. If a real native result is heap-allocated, design an owning Python object or explicit close/release path and test error cleanup. Cycles in extension-defined types may require GC traversal/clear support; custom type implementation is beyond this lesson. Retaining a buffer in a global pointer without holding its owner is a use-after-free risk. Copying can be the safer choice when lifetime cannot be guaranteed.

### 3.2 C++ bindings and Rust wrappers

pybind11 exposes native C++ functions and classes using a C++ binding layer. `py::bytes` represents a Python bytes object; `m.def` registers a callable. Wrapper types can manage references through scope-bound ownership, but a C++ object returned by reference or pointer may outlive (or fail to outlive) a Python wrapper depending on the chosen return-value policy. Investigate `reference_internal`, `keep_alive` and smart pointers for real class bindings. They describe ownership relationships; they are not universal fixes. STL conversion through `pybind11/stl.h`, for example from Python list to `std::vector<int>`, can allocate and copy elements. Mutation of that vector does not automatically mutate the original list. For the example we deliberately borrow a bytes buffer rather than converting it to a vector or string. `.noconvert()` rejects implicit conversions on this argument; the Python public adapter enforces exact bytes separately.

PyO3 generates the Python binding using attributes. `#[pyfunction]` defines an exposed function; `#[pymodule]` constructs the module registration. `Bound<'py, T>` couples a Python object handle to an attached interpreter lifetime; `Py<T>` is an owned Python handle that can be held independently of a particular attached scope, subject to the API's attachment and thread rules. `&Bound<'_, PyBytes>` in the example borrows the handle for this call; `as_bytes()` exposes an immutable Rust slice. The iterator computes a count without retaining the slice. `PyResult<usize>` lets the wrapper convert `Ok(count)` to a Python integer or propagate `Err(PyErr)` as a Python exception. Safe Rust checks many memory rules, but unsafe blocks, FFI, dependencies, wrong resource contracts, deadlocks, panics and logical errors still matter. A panic is not an ordinary application error policy; some panic configurations may abort the process. Prefer explicit errors and inspect the boundary's actual behavior.

### 3.3 Error translation and isolation

| Failure | C API | pybind11 | PyO3 |
|---|---|---|---|
| Wrong object type | Existing `TypeError` from bytes API, return `NULL` | Binding rejects argument, or translate error | Type extraction rejects incompatible input |
| Oversized input | Set `ValueError`; return `NULL` | Throw `py::value_error` | Return `Err(PyValueError::new_err(...))` |
| Successful computation | Return new Python integer | Wrapper converts `size_t` | Wrapper converts `usize` |
| Native invalid pointer/write | Undefined behavior; may crash | Same fundamental risk | Unsafe/FFI can still violate safety |

C++ standard exceptions have defined translation rules in pybind11 (e.g. `std::invalid_argument` to `ValueError`); an exception from a Python C API call can be preserved through `py::error_already_set`. Do not let C++ exceptions escape through an arbitrary C ABI. Check allocation and conversion failures at each step. A wrong-type test is not proof that all native memory access is safe; add sanitizers and fuzzing for production work. Run experimental code in a disposable process with an outer timeout; for untrusted code, use real isolation and least privilege rather than assuming a subprocess alone is a security sandbox.

## 4. Runtime and build compatibility

### 4.1 GIL, threads and native execution

Our examples intentionally do not release the GIL on conventional CPython. This makes the lifetime and error path simpler and avoids introducing concurrency in a lesson about extension awareness. Native code may still accelerate a CPU loop by eliminating per-element Python interpreter operations. It does not become parallel simply because it is compiled. Long synchronous native calls can block an event-loop thread, even when they release the GIL. Do not call them directly on a latency-sensitive async loop without a justified scheduling strategy.

C code can detach the thread state around a computation that does not use Python APIs (e.g. `Py_BEGIN_ALLOW_THREADS` and `Py_END_ALLOW_THREADS`); reacquire/reattach before manipulating Python objects or reporting Python errors. pybind11 offers `py::gil_scoped_release` or `py::call_guard<py::gil_scoped_release>()`. PyO3 0.27.2 exposes `Python::detach`. These are awareness references, not drop-in modifications to our examples: a release must not cover the call to `PyBytes_AsStringAndSize` or the creation of a Python result. Prove buffer ownership, immutability, lock order, thread state, absence of unsynchronized shared mutable state and exception handling before adding a detached computation. Avoid holding a native lock while reentering Python in a way that can deadlock. An externally created native thread needs appropriate attachment before using Python APIs. A timeout on a future does not forcibly interrupt a native loop already executing.

| Runtime | Consequence |
|---|---|
| Conventional CPython 3.13 | GIL normally held for Python execution; our extensions keep it held. |
| Optional free-threaded CPython 3.13 | Experimental build; extension compatibility and actual GIL state must be checked. |
| Optional free-threaded CPython 3.14 | Supported build, not an assumption that all extensions work without a GIL. |
| Other interpreters | CPython-specific C API assumptions and binary artifacts may not transfer. |

An extension that has not declared free-threading support can cause the GIL to become enabled when imported in a free-threaded build (unless explicitly overridden by runtime configuration). For 3.13 C API use the documented module GIL declaration mechanism, pybind11 supports an explicit `py::mod_gil_not_used()` declaration, and PyO3 0.27 uses `gil_used = false` to opt in. PyO3 0.28 changed the default; this lesson pins 0.27.2 and explicitly uses `gil_used = true`. These declarations promise safety, not a way to obtain safety. None of the examples claims GIL-free compatibility. Check actual GIL state before and after imports, then test races, ownership and interpreter lifecycle on supported builds. Do not disable safety checks to force loading a binary.

### 4.2 Compiler, headers and packaging

The development headers must match the interpreter being targeted. CPython's full API and ABI are typically tied to a minor-version/build family. The Limited API restricts access to a subset intended to support the Stable ABI across compatible minor versions; an `abi3` distribution still has a minimum version, OS, architecture and dependency constraints. This lab does not target `abi3`, and does not claim it works on free-threaded CPython. Do not label a wheel `abi3` by editing its filename. The tool/framework must support the chosen ABI, and the package must actually obey it. PyO3 has documented `abi3` features for appropriate builds; pybind11 full-API bindings should not be assumed to support that option.

A wheel filename contains distribution, version and compatibility tags. For example, a hypothetical `native_demo-0.1.0-cp313-cp313-linux_x86_64.whl` names a CPython 3.13 ABI and Linux x86-64 platform build. It is not automatically suitable for all Linux distributions: shared-library dependencies and libc versions matter. Manylinux policies help distribute compatible Linux wheels, whereas musllinux targets a different libc family. Windows and macOS require their own builds; CPU instruction flags such as `-march=native` can inadvertently restrict portability. Build and test on intended targets, check dependency versions, licenses and supply-chain provenance, and run clean environment import tests. Module 22 owns wheel repair, release CI, signing and distribution details.

| Toolchain | Required for | Notes |
|---|---|---|
| CPython 3.13, matching headers | All examples | Separate virtual environment; verify version/build. |
| GCC or suitable C compiler | C extension | Linux command shown; adapt to actual platform rather than copying flags blindly. |
| C++17 compiler + pybind11 headers | C++ extension | Header-only binding library still requires compilation. |
| Rust toolchain (`rustc`, `cargo`) + maturin | Optional PyO3 | PyO3 0.27.2 guide specifies Rust 1.74 minimum; dependency graph may require newer. |
| Python build backend | Packaging | Local build/import is not a release-ready wheel pipeline. |

On an authorized local Linux machine, in a new disposable lab directory, check `python --version`, `gcc --version`, `g++ --version`, and (optional) `rustc --version`, `cargo --version`. Use a CPython 3.13 virtual environment: `python3.13 -m venv .venv`, then `source .venv/bin/activate`. Install only reviewed packages from a trusted configured repository, pinning the lesson release: `python -m pip install pybind11==3.0.1` if the C++ headers are not already provided. The local test used existing pybind11 3.0.1 headers supplied with an installed Torch distribution, not a fresh pybind11 pip install. For that reason the standalone package installation path is a learner setup step rather than an executed result. No Torch import is needed. If the optional Rust tools are absent, use the reference and C/C++ labs; do not download arbitrary binaries or use administrator privileges to force compilation. On Windows use an appropriate matching MSVC setup; on macOS use an appropriate SDK/Clang setup; follow framework documentation for the platform.

Inspect the running environment:

```bash
python -c 'import sys,sysconfig; print(sys.version); print(sysconfig.get_paths()["include"]); print(sysconfig.get_config_var("EXT_SUFFIX")); print(sysconfig.get_config_var("Py_GIL_DISABLED")); print(sys._is_gil_enabled())'
```

This command assumes CPython 3.13. Record values before and after imports. If required headers are missing, use an approved development environment or ask its administrator; do not fetch random headers. Do not point the compiler at headers for a different interpreter.

## 5. Guided lab — a bounded byte-counting extension

**Difficulty:** intermediate Python, foundational native awareness. **Objective:** implement one bounded CPU-oriented kernel in multiple bindings and verify equivalence before comparing speed. **Input:** exact immutable Python bytes, 0–1,048,576 bytes. **Output:** integer count of bytes with value at least 128. Zero bytes are ordinary data. **Errors:** public adapter rejects non-exact bytes with `TypeError`, oversized input with `ValueError`; raw native calls also reject ordinary incompatible types and oversized byte buffers, but exact subclass restrictions belong to the public adapter. **Nonfunctional contract:** no retained input, no external I/O inside the kernel, no global mutable state, no manual native heap allocation, no threads, no external service. Count cannot exceed input length. Algorithm is O(n) and constant auxiliary kernel storage; chunk slicing creates temporary bytes (O(chunk size) extra buffer, not O(n) retained output). Python itself may allocate temporary objects; the whole process is not constant memory. Data is generated before measurement. Limit all tests to the specified cap. Run only synthetic inputs. Prefer one compiler job and terminate a stalled build using your approved process tools; allow up to 2 minutes for the tiny local C/C++ build, up to 10 minutes for an optional dependency build before investigating. No production credentials. Disk use of Rust dependencies/build cache may be much larger than the source; check available space and use a quota-managed environment.

### 5.1 Practice workspace

Create these files in a separate lab folder (not additional curriculum files). Use the exact names to match extension initialization and test imports.

```text
extension-lab/
  reference.py
  c_native.c
  cpp_native.cpp
  test_native.py
  measure.py
  rust/                 # optional
    Cargo.toml
    pyproject.toml
    src/lib.rs
```

Start by predicting the result for `00 7f 80 ff` (hexadecimal bytes). Two values qualify. For empty input the result is zero; for all 256 byte values exactly 128 qualify. Test the behavior before examining a native implementation. The public wrapper is deliberately the same for all backends, and does not catch an unexpected native exception and silently return zero.

### 5.2 Python reference — `reference.py`


```python
MAX_BYTES = 1024 * 1024

def validate(data):
    if type(data) is not bytes:
        raise TypeError("expected exact bytes")
    if len(data) > MAX_BYTES:
        raise ValueError("input exceeds 1 MiB")

def python_kernel(data):
    return sum(b >= 128 for b in data)

def count(data, kernel=python_kernel):
    validate(data)
    return kernel(data)

def chunked(data, kernel, size=64):
    validate(data)
    if type(size) is not int or not 1 <= size <= MAX_BYTES:
        raise ValueError("invalid chunk size")
    return sum(kernel(data[i:i+size]) for i in range(0, len(data), size))
```

The reference is intentionally transparent, not the fastest possible Python implementation. `validate` rejects subclasses because a subclass could override Python-level behavior while a native view reads the underlying bytes. `count` validates once before calling the kernel. `chunked` checks the slice size and sums the per-chunk results; the final chunk may be shorter than requested. The default uses the pure Python kernel, so no extension is required for a baseline.

### 5.3 C API extension — `c_native.c`

```c
#include <Python.h>
#define MAX_BYTES (1024 * 1024)

static PyObject *count_high(PyObject *self, PyObject *arg) {
    (void)self;
    char *raw;
    Py_ssize_t size;
    if (PyBytes_AsStringAndSize(arg, &raw, &size) < 0)
        return NULL;
    if (size > MAX_BYTES) {
        PyErr_SetString(PyExc_ValueError, "input exceeds 1 MiB");
        return NULL;
    }
    const unsigned char *data = (const unsigned char *)raw;
    Py_ssize_t count = 0;
    for (Py_ssize_t i = 0; i < size; ++i)
        count += data[i] >= 128;
    return PyLong_FromSsize_t(count);
}

static PyMethodDef methods[] = {
    {"count_high", count_high, METH_O, "Count bytes >= 128."},
    {NULL, NULL, 0, NULL}
};
static struct PyModuleDef module = {
    PyModuleDef_HEAD_INIT, "c_native", NULL, -1, methods,
    NULL, NULL, NULL, NULL
};
PyMODINIT_FUNC PyInit_c_native(void) {
    return PyModule_Create(&module);
}
```

The method uses `METH_O` for one positional object argument. The API fills `raw` and `size`; if the return code is negative we immediately propagate the pending error. The limit is checked before reading the buffer. The unsigned cast makes high bytes compare as 128–255 regardless of default signedness of `char`. A `Py_ssize_t` index and count avoid narrowing the length. The final result is created with the Python integer API. The sentinel ends the method table. `PyModuleDef` describes this small single-phase module, and `PyInit_c_native` must agree with its import name. No reference decrement is owed for the borrowed argument or raw pointer. Single-phase initialization is used only for this simple awareness example; production extensions should consider per-module state, multi-phase initialization and subinterpreter support.

### 5.4 C++ binding — `cpp_native.cpp`

```cpp
#include <pybind11/pybind11.h>
#include <cstddef>
namespace py = pybind11;

std::size_t count_high(const py::bytes &input) {
    char *raw;
    Py_ssize_t size;
    if (PyBytes_AsStringAndSize(input.ptr(), &raw, &size) < 0)
        throw py::error_already_set();
    if (size > 1024 * 1024)
        throw py::value_error("input exceeds 1 MiB");
    const auto *data = reinterpret_cast<const unsigned char *>(raw);
    std::size_t count = 0;
    for (Py_ssize_t i = 0; i < size; ++i)
        count += data[i] >= 128;
    return count;
}

PYBIND11_MODULE(cpp_native, m) {
    m.def("count_high", &count_high, py::arg("data").noconvert(),
          "Count bytes >= 128.");
}
```

`namespace py` shortens the framework namespace. The bound parameter holds a Python bytes wrapper, not a copied vector. The same C API returns a length and pointer. `py::error_already_set` preserves the active Python error and `py::value_error` translates the size-limit failure. The wrapper generated by `PYBIND11_MODULE` registers `count_high` via `m.def` and translates the native count. The raw module is not the public API: `reference.count` applies a uniform type contract.

### 5.5 Optional Rust binding — `rust/Cargo.toml`

```toml
[package]
name = "rust_native"
version = "0.1.0"
edition = "2021"

[lib]
name = "rust_native"
crate-type = ["cdylib"]

[dependencies]
pyo3 = { version = "=0.27.2", features = ["extension-module"] }
```

The `cdylib` target produces a dynamic library for interoperability. Cargo pins the direct PyO3 release; a fully reproducible build additionally needs a reviewed `Cargo.lock`, compiler/toolchain record and transitive dependency provenance.

`rust/pyproject.toml`

```toml
[build-system]
requires = ["maturin==1.9.6"]
build-backend = "maturin"

[project]
name = "rust-native"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
```

maturin provides a Python build backend. The distribution name uses a hyphen while the import module has an underscore; the library name and module initializer agree.

`rust/src/lib.rs`

```rust
use pyo3::exceptions::PyValueError;
use pyo3::prelude::*;
use pyo3::types::{PyBytes, PyBytesMethods};

#[pyfunction]
fn count_high(data: &Bound<'_, PyBytes>) -> PyResult<usize> {
    let bytes = data.as_bytes();
    if bytes.len() > 1024 * 1024 {
        return Err(PyValueError::new_err("input exceeds 1 MiB"));
    }
    Ok(bytes.iter().filter(|&&b| b >= 128).count())
}

#[pymodule(gil_used = true)]
fn rust_native(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(count_high, m)?)?;
    Ok(())
}
```

The macro attaches the function to the module. The byte slice is borrowed, `iter()` walks it, and `filter(|&&b| ...)` receives a reference to an iterator item which is itself a reference to a byte; the pattern copies the byte value for comparison. `count()` returns `usize`. `?` propagates an error from function registration rather than ignoring it. This example is documentation-guided and has not been compiled in the local lesson environment; verify the exact API and compiler diagnostics before calling it a working build. No Rust measurements are supplied.

### 5.6 Compile and import (Linux teaching commands)

From the lab directory, using the chosen CPython interpreter:

```bash
SUFFIX=$(python -c 'import sysconfig; print(sysconfig.get_config_var("EXT_SUFFIX"))')
INC=$(python -c 'import sysconfig; print(sysconfig.get_paths()["include"])')
gcc -std=c11 -Wall -Wextra -Werror -O2 -fPIC -shared -I"$INC" c_native.c -o "c_native$SUFFIX"
```

The output is a shared object; `-fPIC` generates position-independent code and `-shared` selects a shared-library link. `-O2` requests compiler optimization; do not compare an unoptimized debug build with an optimized release build without saying so. In the standalone pybind11 installation path, use the official include query (shell word splitting is deliberate for the generated include flags on Linux; use a build system for paths with spaces):

```bash
g++ -std=c++17 -Wall -Wextra -O2 -fPIC -shared $(python -m pybind11 --includes) cpp_native.cpp -o "cpp_native$SUFFIX"
python -c 'import c_native, cpp_native; from reference import count; data=b"\x00\x7f\x80\xff"; print(count(data,c_native.count_high),count(data,cpp_native.count_high))'
```

Expected output: `2 2`. The C and C++ builds succeeded in the lesson verification environment. When using existing trusted pybind11 headers, substitute `-I"$INC" -I"$PYBIND11_INCLUDE"` for the generated include flags, where `PYBIND11_INCLUDE` points to the directory containing `pybind11/pybind11.h`. The verified environment used that alternative, with GCC/G++ 14.2.0. No build from a random path or third-party downloaded shared object is needed. The Linux commands do not cover Windows linking or macOS SDK flags; use documented build-system integration there.

Optional Rust path: from the active virtual environment, confirm `cargo` and `rustc` are available. Review the selected dependency and its license; `cargo generate-lockfile` resolves dependencies and may access the configured registry. Inspect the lock and use a trusted registry/cached dependency source. Run these commands only with authorized network access if dependencies are not already cached:

```bash
python -m pip install maturin==1.9.6
cd rust
cargo generate-lockfile
maturin develop --release --locked
cd ..
python -c 'import rust_native; from reference import count; print(count(b"\x00\x7f\x80\xff", rust_native.count_high))'
```

Expected output on successful build: `2`. Build and import have not been verified for the Rust path. A packaging-only awareness command is `maturin build --release --locked`; do not publish a wheel from this exercise. Record exact dependency resolution, warnings and binary tags, and run the same tests below. If build fails, collect diagnostics; use a supported version combination after recording the change. If the platform cannot compile, use reference-only testing and trace the native code on paper; record optional compilation pending. Do not infer native correctness from the fallback.

## 6. Verify correctness before optimization

### 6.1 Complete test script — `test_native.py`

```python
import importlib
import os
import random
import unittest
from reference import MAX_BYTES, count, chunked, python_kernel

# Require requested native modules; never skip a missing required backend.
NAMES = [name for name in os.environ.get("LAB_BACKENDS", "c_native,cpp_native").split(",") if name]
KERNELS = {"python": python_kernel}
for name in NAMES:
    KERNELS[name] = importlib.import_module(name).count_high

class Contracts(unittest.TestCase):
    def test_known(self):
        for name, fn in KERNELS.items():
            with self.subTest(name=name):
                self.assertEqual(count(b"\x00\x7f\x80\xff", fn), 2)
                self.assertEqual(count(b"\x00\x00\x80", fn), 1)

    def test_empty(self):
        for fn in KERNELS.values():
            self.assertEqual(count(b"", fn), 0)
            self.assertEqual(chunked(b"", fn), 0)

    def test_all_bytes(self):
        for fn in KERNELS.values():
            self.assertEqual(count(bytes(range(256)), fn), 128)

    def test_maximum(self):
        for fn in KERNELS.values():
            self.assertEqual(count(b"\xff" * MAX_BYTES, fn), MAX_BYTES)

    def test_invalid(self):
        class Sub(bytes):
            pass
        for fn in KERNELS.values():
            for bad in ("text", bytearray(b"x"), memoryview(b"x"), None, Sub(b"x")):
                with self.assertRaises(TypeError):
                    count(bad, fn)
            with self.assertRaises(ValueError):
                count(b"x" * (MAX_BYTES + 1), fn)

    def test_raw_boundary(self):
        for name, fn in KERNELS.items():
            if name == "python":
                continue
            with self.assertRaises(TypeError):
                fn("text")
            with self.assertRaises(ValueError):
                fn(b"x" * (MAX_BYTES + 1))
            self.assertEqual(fn(b"\x80"), 1)  # valid call after error

    def test_seeded_equivalence(self):
        rng = random.Random(93)
        for n in (1, 63, 64, 65, 1024, 8193):
            data = rng.randbytes(n)
            expected = count(data)
            for fn in KERNELS.values():
                self.assertEqual(count(data, fn), expected)
                for size in (1, 64, 257):
                    self.assertEqual(chunked(data, fn, size), expected)

    def test_chunk_limits(self):
        for size in (0, -1, True, 1.5, MAX_BYTES+1):
            with self.assertRaises(ValueError):
                chunked(b"abc", python_kernel, size)

if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v` from the lab directory. Default requires both built modules; missing imports fail visibly. To verify just the Python reference, use `LAB_BACKENDS= python -m unittest -v` on Linux (raw-native checks then have no native backend to exercise); to verify just C, use `LAB_BACKENDS=c_native python -m unittest -v`; with Rust built, use `LAB_BACKENDS=c_native,cpp_native,rust_native python -m unittest -v`. On Windows set the environment variable using the appropriate shell syntax. A reference-only pass is not a native pass.

The test suite checks known values, embedded nulls, all byte values, empty and maximum-sized data, invalid types and subclasses at the public boundary, oversized data at public and raw boundaries, a valid native call following a failed one, deterministic randomized cases and chunk sizes. The independent expected values (including all 256 byte values and maximum all-high input) avoid relying solely on agreement between possibly incorrect implementations. Eight test methods passed with C and C++ loaded. The fallback also ran, but Rust remains untested.

### 6.2 Dry run and failure trace

For `b'\x00\x7f\x80\xff'` the public validator accepts four bytes. The C binding sees size four; the loop adds 0, 0, 1, 1 and returns 2. In C++ the same calculation is reached through the generated function registration; in Rust the iterator would retain two elements in the counting operation without collecting them into a vector. No input mutation is allowed. For a 1 MiB plus one-byte buffer, the raw native size guard must fail before the loop; the public adapter also rejects it earlier. For a text string, the C bytes API reports TypeError rather than encoding it. This is intentional: text-to-bytes conversion is a distinct policy. The wrapper should not catch these errors and substitute an arbitrary number.

Debug with the smallest reproducer: check import path and suffix, verify the exact type/length, run just one test by name (e.g. `python -m unittest -v test_native.Contracts.test_raw_boundary`), then run the full suite. If a native process crashes, stop the test, keep diagnostic logs, and inspect code in a disposable environment. Native debugging or sanitizer tools may be appropriate with a compatible compiler and Python build; do not deliberately induce invalid pointer dereferences in this lesson. Running `python -X faulthandler -m unittest -v` can help capture Python stacks on certain fatal errors but cannot guarantee a diagnosis or repair memory corruption. Test import in a clean environment before deployment, add repeated-call/leak checks and sanitizer/fuzz tests to a production acceptance plan. No comprehensive memory leak or sanitizer test is claimed here.

## 7. Measure the boundary — one large call versus many small calls

### 7.1 Model and experimental design

Let N be the byte count, B the chunk size, k = ceil(N/B), h per-call boundary overhead, c per-byte compute time, and s the aggregate slicing/conversion and Python orchestration cost. As a simplified model, one native call costs approximately h + Nc; k native calls cost kh + Nc + s. Both are O(N), yet constant factors differ. For N=65,536 and B=64, k=1,024; 1,023 additional transitions are required compared with one call. Slicing costs and return aggregation also differ, so dividing the timing delta by 1,023 does not isolate binding overhead. The estimate is a workload model, not a profiler measurement. With smaller memory or latency budgets, bounded chunks may still be preferable to accumulating a whole buffer. File 11 owns full streaming design.

A conceptual break-even example: if validation plus binding adds 2 microseconds per call, Python computation costs 50 ns/byte and native computation 5 ns/byte, the native call could break even when N > 2,000/(50−5) ≈ 44.44 bytes. This is a hypothetical model, not measured input costs; cache, vectorization, conversion, allocation and CPU scheduling can change the result. Always measure real input sizes and a stronger existing Python/library baseline before deploying native code.

Our lab compares the complete in-memory public operation (validation, dispatch, native compute, result boxing; chunked paths also include slicing and reduction). It excludes input generation, file I/O, imports, compilation, and service request latency. Use the same seeded exact bytes for each implementation, check the expected result before measurement and after each timed batch, warm up three calls, shuffle order each repetition, run 20 iterations per batch for seven repetitions, retain all samples in microseconds/call and report median plus range. Do not enable profiling during primary timing. This experiment compares local function paths, not entire applications or language rankings.

### 7.2 Benchmark script — `measure.py`

```python
import json, random, statistics, sys, time
from reference import count, chunked
from test_native import KERNELS

def main():
    rng = random.Random(19)
    report = {}
    for n in (256, 65536):
        data = rng.randbytes(n)
        expected = count(data)
        paths = {name: (lambda fn=fn: count(data, fn)) for name, fn in KERNELS.items()}
        for name, fn in KERNELS.items():
            if name != "python":
                paths[name + "_chunk64"] = lambda fn=fn: chunked(data, fn, 64)
        for f in paths.values():
            if f() != expected:
                raise RuntimeError("wrong result")
            for _ in range(3):
                f()
        samples = {name: [] for name in paths}
        for r in range(7):
            order = list(paths)
            rng.shuffle(order)
            for name in order:
                f = paths[name]
                start = time.perf_counter_ns()
                for _ in range(20):
                    result = f()
                elapsed = time.perf_counter_ns() - start
                if result != expected:
                    raise RuntimeError("wrong result")
                samples[name].append(elapsed / 20 / 1000)
        report[str(n)] = {name: {"samples_us": vals, "median_us": statistics.median(vals)}
                          for name, vals in samples.items()}
    print(json.dumps({"python": sys.version, "measurements": report}, indent=2))

if __name__ == "__main__":
    main()
```

Run `python measure.py > results.json` in the same environment. The command uses the same backend selection as tests; the optional Rust path may extend the results but the local measurements contain no Rust row. Each reported sample is the duration of 20 calls divided by 20, converted from nanoseconds to microseconds by dividing by 1,000. Seven repetitions are not enough to claim a universal latency distribution. For example, use `records/s = N / seconds` only if you mean bytes/s here (N counts bytes, not records). Distinguish total workload time from per-call or per-byte cost. A median of batch means is not p99 request latency.

### 7.3 Observed local measurements

The following is actual local evidence from conventional CPython 3.13.5, Linux x86-64, GCC/G++ 14.2.0, pybind11 3.0.1 headers, `-O2`. The input sizes, seed and timing configuration are bounded teaching choices. CPU clock/thermal state and competing activity were not controlled. No Rust or other OS figures were measured.

**256 bytes — median and range (µs per operation)**

| Implementation | Median | Min | Max |
|---|---:|---:|---:|
| `python` | 5.936 | 5.811 | 7.105 |
| `c_native` | 0.242 | 0.232 | 0.258 |
| `cpp_native` | 0.324 | 0.315 | 0.333 |
| `c_native_chunk64` | 0.720 | 0.706 | 0.763 |
| `cpp_native_chunk64` | 1.142 | 1.117 | 1.220 |

**65,536 bytes — median and range (µs per operation)**

| Implementation | Median | Min | Max |
|---|---:|---:|---:|
| `python` | 1451.726 | 1320.493 | 1899.053 |
| `c_native` | 32.996 | 30.759 | 36.760 |
| `cpp_native` | 33.513 | 32.395 | 43.492 |
| `c_native_chunk64` | 104.589 | 102.942 | 128.484 |
| `cpp_native_chunk64` | 192.458 | 182.313 | 224.682 |

For 65,536 bytes, the C single-call path was 44.00× faster than this Python reference by median ratio; compared with the C chunked path the ratio was 3.17×. The C++ single-call and C single-call ranges overlap, so these measurements do not establish which binding framework is faster. These measurements do not compare equally optimized alternatives such as a mature vectorized implementation, nor do they prove a service-level speedup.

A separate diagnostic run, `python -m cProfile -o profile.prof measure.py`, followed by `python -m pstats profile.prof` (enter `sort cumulative`, `stats 12`, `quit`), showed substantial generator-expression activity in the Python baseline and many native calls in chunked paths. That run instruments the benchmark driver; its timing values must not replace the unprofiled results. cProfile cannot attribute arbitrary native instructions or establish detailed native allocation behavior. When native execution dominates, use an authorized native-aware profiling tool appropriate to the hypothesis, recording sampling mode and symbols. Do not compare a cProfile cumulative parent time with independent child times by summing both. A meaningful next experiment would profile an actual preprocessing workload, rather than this deliberately small kernel.

### 7.4 Choosing an extension or rejecting one

Suppose this kernel accounts for only 10% of application latency, and the remaining 90% is unchanged. Even if this kernel became infinitely fast, the whole application would be at most 1/0.9 ≈ 1.11× faster under those assumptions. If its speedup were 10×, the expected overall speedup would be 1/(0.9 + 0.1/10) ≈ 1.10×. This Amdahl-style calculation assumes a fixed workload and no new overhead; the actual application must still be measured. An extension that saves microseconds but doubles your deployment matrix may be a poor choice. Consider mature libraries, algorithm changes, vectorized operations, caching and batching first. File 07's membership and caching examples established this order of reasoning.

| Option | Potential benefit | Cost / reason to reject |
|---|---|---|
| Python only | Simple deployment, portable code, clear fallback | Interpreter overhead for tight loops; may already meet budget |
| Existing native library through FFI | Reuse proven implementation with a small adapter | ABI/lifetime checks, conversion overhead, library loading |
| C extension | Direct control over runtime integration | Manual reference/error handling, unsafe memory access risk |
| C++ with pybind11 | Reuse C++ abstractions, manageable binding declarations | Compiler and C++ ABI, copying and lifetime complexity |
| Rust with PyO3 | Reuse Rust libraries, safe-language constraints for many operations | Toolchain, dependency/build maintenance, Python boundary/unsafe risks |
| Separate native service/process | Failure isolation and different runtime policies | IPC, serialization, latency, operational overhead |

Choose the simplest implementation that meets the measured budget and correctness requirements. Preserve a tested reference implementation, compare performance at realistic sizes, document explicit ownership, and support a rollback route. Never change a release wheel's compatibility tags to make an incompatible machine install it. Retain both correctness and benchmark evidence in the same reviewable change.

## 8. Production engineering and troubleshooting

### 8.1 Real-world applications and boundaries

| Domain | Example opportunity | Validation requirement |
|---|---|---|
| Software/backend engineering | Binary encoding/decoding, checksum or transformation hot path | Exact encoding semantics, boundary sizes, invalid input behavior and service tail latency |
| Data engineering | Columnar buffer transformation or parser kernel | Streaming resource budgets, schema/null handling, ownership of memory-mapped data |
| ML engineering | CPU feature transformation before inference | Numerical accuracy, dtype/layout, batch/latency budget, native thread oversubscription |
| Generative AI/LLM engineering | Tokenizer or text normalization kernel | Unicode behavior, model vocabulary equivalence and end-to-end preprocessing latency |
| Agentic AI | Local document or binary extraction hot path | Untrusted input isolation, bounded work, failure recovery; do not run unknown native plugins |
| MLOps/AI infrastructure/SRE | Compatible optimized wheels for workers | Build provenance, canary tests, metrics, rollback, resource budget |

Examples are architectural scenarios, not claims that any named vendor uses these exact implementations. In many systems mature NumPy, tokenizer or other libraries already contain compiled kernels, so application engineers should profile and use them before writing their own. GPU kernel development, SIMD intrinsics, distributed inference and advanced ABI internals belong to later disciplines. Native CPU execution is not GPU acceleration. A native extension loaded into a Python web worker consumes that worker's memory and CPU quota; unmanaged native thread pools can oversubscribe cores. Build compatibility and resource policy are part of architecture, not afterthoughts.

### 8.2 Troubleshooting runbook

| Symptom | Diagnostic question | Safe action |
|---|---|---|
| `Python.h` missing | Is the development header set for this interpreter available? | Inspect include path and use matching approved dev package/environment. |
| `No module named pybind11` | Are package headers installed, or is a trusted vendor header directory present? | Use appropriate include query or approved header directory; do not fetch arbitrary files. |
| ImportError missing `PyInit_*` | Does the module name match source declaration and file suffix? | Rebuild with correct names; don't rename a different binary. |
| Undefined symbol / incompatible architecture | Is dependency ABI or architecture mismatched? | Inspect artifact metadata and dependencies in isolated environment; rebuild matching target. |
| Native TypeError | Did caller pass text rather than bytes? | Correct caller or specify explicit conversion outside kernel and measure it. |
| Wrong result for high bytes | Did signed `char` interpret 0xff as negative? | Use unsigned bytes and boundary tests. |
| Native crash | Was a stale pointer or bounds violation introduced? | Stop; reproduce safely, inspect ownership and use appropriate diagnostics. |
| Native code slower | Is per-call overhead or conversion dominant? | Compare whole call versus batches, include data preparation and use profiling. |
| Memory growth | Is input retained or ownership transfer mismatched? | Compare repeated bounded workloads with appropriate allocation/RSS tools; don't assume leak from RSS. |
| GIL re-enabled after import | Is the extension built and declared for free-threading? | Record actual runtime state, do not force disable; review compatibility. |
| Rust compilation failure | Are compiler version, crate lock and interpreter supported? | Review actual errors and supported dependency constraints, record changes; do not treat fallback as native success. |

### 8.3 Production review checklist

Before adopting a native implementation, define exact public semantics (input layout, accepted types, size limit, outputs, exceptions and thread policy), create a baseline and correctness oracle, document reference/allocator ownership, validate error paths, add independent randomized and boundary tests, verify dependency hashes/licenses, test supported platform/build combinations and clean-wheel imports, and compare unprofiled end-to-end performance and memory independently. Add sanitizer and fuzz checks where feasible; preserve logs and investigate unexpected errors. Review code for unsafe blocks and unchecked casts, unbounded allocations, integer overflow, use-after-free, reference-count mistakes, hidden implicit copies, and Python API access during detach. Inspect external dependencies for security and licensing risks; loading an extension executes arbitrary native instructions within the process. Use a least-privilege disposable environment, no production data, and avoid publishing experimental builds. A canary rollout should have explicit acceptance metrics and rollback; failures must not be hidden by silently choosing a fallback unless the fallback contract and observability are designed and tested.

## 9. Guided-to-independent practice

Complete these five activities in a separate local practice workspace. Common constraints: CPython 3.13 conventional; synthetic data capped at 1 MiB; one compilation job; no network or paid service required for the reference path; use approved tools and bounded execution; use the same tests for all claimed backends. For independent tasks, write your implementation before viewing AI suggestions. Record exact commands, expected and actual results, failures, version/build, input sizes, sample timings, resource limits and any untested steps. Use a timeout on the outer process; terminate only your own test process if necessary. Clean local build artifacts only after verifying the paths. No submission is accepted solely because code compiles.

| Activity | Difficulty / goal | Requirements and acceptance | Graduated hint |
|---|---|---|---|
| E1 — trace a native call | Beginner, ownership and error paths | Draw a flow from import to Python result for `00 7f 80 ff`; label owner of input, borrowed pointer and returned reference. Trace oversized and wrong-type input; explain why `free` is invalid on the borrowed buffer. Submit diagrams and a written dry run. | Start with what `PyBytes_AsStringAndSize` writes; follow return codes. |
| E2 — independent predicate | Intermediate, modify without AI | Define a public count for byte values in inclusive range 32–126. Write a Python oracle, tests including 31,32,126,127, null, empty, all values and oversized, then implement one native backend if available. Test reference and native; record skipped native execution separately. | Do not use signed `char`; use two comparisons and the actual length. |
| E3 — batch selection | Intermediate, compare performance | For the original operation measure 16, 64, 256, 4096-byte chunks and one-call mode on identical seeded input sizes; include validation and slicing. Preserve every repeat and calculate median/range. Verify outputs before/after. Reject speed claims if variation makes comparisons inconclusive. Record memory trade-off analytically or with a separate traced-memory run, labeling its scope. | `ceil(N/B)` predicts call count, not timing. |
| E4 — read an open-source binding | Intermediate, source comprehension | Read an official pybind11 first-steps example and PyO3 v0.27.2 Python-functions example (references below), identify module registration, parameter conversion, result/error and object ownership; pick one documented error/lifetime policy and describe a test. Submit source URL, version and an original diagram. No arbitrary binary loading. | Start with `m.def` or `#[pyfunction]` then trace into the callable; the public docs do not prove all implementation internals. |
| E5 — architecture decision | Advanced awareness, engineering judgment | Design a batch API for a hypothetical CPU-hot tokenizer preprocessing step. Define record and byte limits, reference implementation/test plan, encoding and invalid-input contract, ownership, build matrix, concurrency policy, benchmark budget, release/rollback. Compare Python, FFI, C++, Rust and an isolated process. Provide an ADR justifying one or rejecting all native rewrites; no fabricated measurements. | A faster kernel does not imply better request latency; include input conversion and downstream work. |

For E2, the required result is not a copied solution. Establish your own tests and implementation. For E3, an observed difference smaller than plausible noise is a valid inconclusive result. For E5, explain why a pure Python or existing library solution may be the best choice. If no compiler is available, submit the Python oracle, test design and native code walkthrough, mark native implementation/run pending and complete it in an approved environment before claiming tool mastery.

### AI-assisted coding verification drill

An AI assistant proposes a patch that replaces `PyBytes_AsStringAndSize` with `strlen`, uses signed `char`, disables the type guard, declares GIL-free support, and removes the oversized-input test to get green CI. Do not accept it. Explain each flaw independently. Write an additional holdout test for embedded zeros and all high bytes; add a separate maximum+1 test that cannot be bypassed by wrapper-only validation. Compare against an independently written reference, inspect the diff and the test inventory, execute tests outside the AI session, and keep failing evidence. Do not allow generated code to download or run unreviewed build scripts. Be able to modify and defend the smallest safe change without assistance. Do not test an intentionally unsafe native patch by running it in the interpreter; reason about it or use a safe mock contract instead.

## 10. Knowledge assessment and mastery gate

Answer without reading the earlier tables. Then check the corresponding sections and correct your own explanation. For open-ended questions, provide reasoning rather than memorized slogans.

1. What makes a native shared library an importable Python extension?
2. What is the difference between API and ABI? Give one example of a source-compatible but binary-incompatible change.
3. Which tool would you use to expose an existing C++ class and why? When would a C FFI wrapper be simpler?
4. Explain a borrowed versus new reference in the C example. Who owns the returned Python integer?
5. What error state must accompany a `NULL` return from a failing C API-backed function?
6. Why must the byte-counting kernel use length rather than a C string convention?
7. What does pybind11 do when converting a list to a vector, and why can that affect performance and mutation semantics?
8. How does a PyO3 `PyResult` differ from a raw C return-code interface?
9. Why are safe Rust and a safe extension not synonymous?
10. What does declaring GIL-free support promise, and how is that different from releasing the GIL during computation?
11. Why is `abi3` not a guarantee of universal binary compatibility?
12. For a 64 KiB buffer and 256-byte chunks, calculate the number of boundary calls and explain why the extra elapsed time cannot be attributed solely to the binding.
13. If a native candidate is 20× faster for 5% of service time, estimate maximum overall improvement under a fixed-workload model and state limitations.
14. Describe how to investigate a native crash without relying on Python exception handling or disabling security controls.
15. Design a test matrix for an extension intended to support conventional CPython, another OS and a free-threaded build. What evidence would justify release?

### Mastery evidence checklist

- [ ] Explain the differences between FFI, CPython C API, pybind11 and PyO3 and draw the call flow from memory.
- [ ] Identify all ownership and error boundaries in the three examples; explain why the input pointer cannot be retained.
- [ ] Independently implement/test the range predicate and preserve the original test suite.
- [ ] Run a supported native build where available; distinguish Rust untested from verified C/C++ and mark unresolved items.
- [ ] Produce a repeated comparable benchmark and a justified performance decision; distinguish call overhead, slicing and native compute.
- [ ] Write a compatibility, security and rollback plan, including actual GIL state and per-platform ABI constraints.
- [ ] Explain a failed or rejected optimization and retest a change without AI help.

Evidence record: lesson ID, environment and exact interpreter build, source revision or hash, compiler and dependency versions, build commands, expected/actual results, test inventory and failures, input distribution, unprofiled sample list and units, any separately collected profile, ownership diagram, limitations, ADR and independent modification. Learner mastery requires your own evidence. A passing reference-only test does not establish native implementation competence, and a native build does not establish production safety.

**Next scheduled item:** `Projects/01-profile-and-optimize-a-streaming-parser.md`. The project uses the measurement, profiling and memory techniques from all Module 21 lessons. Do not introduce a native dependency without measured need. No native rewrite is required merely to demonstrate this lesson.

### Further reading for the independent activities

- [Extending Python with C or C++ (Python 3.13)](https://docs.python.org/3.13/extending/extending.html)
- [CPython C API stability](https://docs.python.org/3.13/c-api/stable.html) and [bytes C API](https://docs.python.org/3.13/c-api/bytes.html)
- [pybind11 first steps](https://pybind11.readthedocs.io/en/stable/basics.html), [exception translation](https://pybind11.readthedocs.io/en/stable/advanced/exceptions.html) and [STL conversions](https://pybind11.readthedocs.io/en/stable/advanced/cast/stl.html)
- [PyO3 0.27.2 guide](https://pyo3.rs/v0.27.2/) and [function bindings](https://pyo3.rs/v0.27.2/function.html)
- [Free-threaded C extensions (3.13)](https://docs.python.org/3.13/howto/free-threading-extensions.html) and [PyO3 free threading](https://pyo3.rs/v0.27.2/free-threading.html)
- [Maturin guide](https://www.maturin.rs/tutorial) and [wheel compatibility tags](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
