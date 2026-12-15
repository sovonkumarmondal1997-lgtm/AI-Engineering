# Version-Specific Runtime Features and Optional Builds

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC05-Implementation-Guarantees-and-Version-Specific-Builds/`  
**Lesson:** 27.12 · Category position 39/44 · Module position 12/17  
**Baseline:** conventional CPython 3.13.5; documentary comparisons with 3.12–3.15.  
**Depth:** Specialist runtime engineering.  
**Study plan:** 4–6 hours plus independent practice. Standard library only; no interpreter compilation required.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a batch inference service works in CI, but a different image of the same Python minor version cannot import its native preprocessing dependency. A developer observes that a free-threaded executable has the GIL enabled after a package import. Another developer enables development mode and calls it a debug build. All three are confusing different layers of runtime configuration. The remedy is not to guess from a version string: inspect the build, actual feature state, dependencies, and application behavior independently.

This lesson is the final technical topic in Module 27. It connects the preceding lessons to release engineering rather than repeating their internals. The next scheduled activity is the integrated bytecode and runtime profiling lab; this lesson prepares the compatibility and evidence discipline needed there.

| Prerequisite | Entry diagnostic | Remediation |
|---|---|---|
| Module 24 version compatibility | Explain parser compatibility vs a runtime feature check | Module 24 matrix and migration material |
| Module 19 concurrency | Explain when a Python thread may overlap I/O and why a lock protects a compound invariant | Module 19 and 27.06 |
| Allocation and runtime internals | Distinguish traced allocation from RSS and free-threaded build from GIL state | 27.05–06 |
| Specialization and introspection | Distinguish adaptive VM optimization from machine-code JIT and identify an executable | 27.07–08 |
| Debugging and monitoring | Explain tool ownership, callback cleanup and authorization | 27.09–10 |
| Portability | Identify a language contract vs a CPython observation | 27.11 |

If you cannot independently answer an entry diagnostic, revisit the owning lesson before the independent tasks. These prerequisite checks are not claims of learner completion.

By the end, you can identify interpreter configuration, distinguish support maturity and live activation, reason about standard/debug/free-threaded/JIT-enabled builds, explain compiler and ABI constraints, design optional feature fallbacks, construct a reproducible compatibility matrix, and defend a production adoption decision with actual evidence. You can also explicitly decline support for an unverified environment instead of silently treating it as compatible.

## 2. A runtime is a stack of contracts

A Python release defines language and library behavior. A CPython build is the executable and supporting artifacts produced from a particular source revision, toolchain, target architecture and configuration. A runtime configuration is the startup and live state of a particular process using that build. Application capability is the intersection of those layers and dependencies.

```text
Python source + declared language/library requirements
              |
              v
implementation + exact release + vendor patches
              |
              v
build configuration + compiler/linker + target platform
              |
              v
executable + stdlib + extension binaries + loader
              |
              v
startup flags/environment + imports + live runtime state
              |
              v
actual workload behavior + correctness + measurements
```

A version comparison answers only one part of that chain. Two CPython 3.13 installations may differ in free-threading capability, debug checks, allocator choice, linked libraries and supported extension binaries. A virtual environment usually reuses its base interpreter build; it changes the package environment, not the native executable's compiled capabilities. Recreating a virtual environment cannot turn a conventional interpreter into a free-threaded one.

Distinguish **API** (how source code calls an interface), **ABI** (binary-level calling conventions, data layout and symbol expectations), **build capability** (what machinery exists), **activation** (what is enabled now), **execution evidence** (what actually happened), and **support policy** (what the team commits to operate). A valid wheel tag is an installation compatibility signal, not evidence of algorithmic correctness or thread safety.

### Maturity and evidence are separate axes

| Term | Meaning | Example of acceptable evidence |
|---|---|---|
| Proposed | A design under consideration | Draft proposal, not a support promise |
| Accepted | Design accepted for a scope | PEP decision and target version |
| Implemented | Code exists in some revision | Tagged implementation or exact commit |
| Development availability | Accessible in a prerelease or development snapshot | Exact alpha/beta/RC or revision and tests |
| Stable-release availability | Shipped in a final release | Release-specific documentation |
| Optional build capability | Included only in eligible binaries or platforms | Build manifest and supported probe |
| Enabled | Active configuration in a process | Live state or startup verification |
| Independently verified | A specified test actually ran | Raw evidence, exact environment and result |

Do not turn these into one linear status. An experimental feature can ship in a stable release while its explanatory PEP remains draft (PEP 744 is an example). An accepted feature can be absent from an older binary. A build can contain machinery that is disabled at startup. A test may pass for an experimental feature without changing its support status. A development build is not a stable release; a release build is not necessarily a supported deployment target. For a production decision, keep each axis explicit.

## 3. Reproducible and safe laboratory setup

Run examples only using a trusted installed interpreter on your own development machine, disposable container or authorized CI runner. Use synthetic data; do not run privileged commands, download arbitrary binaries, change the system interpreter, attach to unrelated processes, alter OS protections or compile CPython as a requirement. Keep separate environments for each target build. Verify artifact provenance, checksums/signatures as applicable and dependency locks before adding a runtime. A container is a reproducibility aid, not proof of a secure sandbox.

Use `python -VV` locally to identify the selected interpreter. Use `python -I -S -B demo.py` for most standalone examples. `-I` ignores Python environment configuration and excludes unsafe search paths/user site; `-S` skips automatic site initialization; `-B` suppresses bytecode-cache writes (not reads). These switches are not a security sandbox. They can change behavior and installed dependency availability. `-I` must not be used for experiments intended to honor `PYTHONMALLOC` or `PYTHON_JIT`; use the restricted environment design in Demonstration 3 instead. In a real dependency test use the target environment's ordinary startup settings, not `-S` if site-packages are needed.

Each standalone demonstration is a separate file in an owned scratch directory, not an addition to the curriculum tree. Commands assume the chosen Python is available as `python`; on Windows use the actual launcher or executable appropriate to the environment. Bound every child to a timeout; limit workloads, avoid external services and remove scratch files. Record the exact command, Python patch, implementation, OS, architecture, build flags, CPU quota/affinity (if known), test input, dependency identities, timing protocol, output and limitations. Never share raw `sys.path`, argv, env, executable path, compiler command flags or full build configuration without review. They may disclose paths, tokens or internal infrastructure. Use a field allowlist, retain private detail only with authorization, and redact before sharing. Never print the full environment or inspect arbitrary imported plugins.

Use the following evidence labels in your notes: D = documented, E = actual execution in a named environment, I = illustrative/not executed, U = unavailable or unresolved. A missing probe is not a negative capability result. A skipped test is not a pass. If a required feature is missing, mark that target unsupported or blocked; if an optional feature is missing, use a tested fallback or clearly report degraded behavior.

## 4. Inspecting interpreter and build identity

`sys.implementation.name` identifies the runtime family, `sys.version_info` reports language version information, and `sys.implementation.version` refers to implementation version (which need not equal language version on other runtimes). `platform.python_compiler()` describes the compiler used for the executable. `sysconfig.get_config_var()` queries configuration metadata; missing variables return `None`. Variable availability and values depend on platform and implementation, and the metadata does not prove a feature was exercised. For CPython, `Py_DEBUG` and `Py_GIL_DISABLED` are especially useful build indicators; normalize recognized zero/one values rather than using `bool(value)` (the string `"0"` is truthy). Unknown values must stay unknown.

**Demonstration 1 — build identity (standalone).** Goal: produce a small diagnostic without full configuration dumps. Run on the baseline and any authorized target. The selected build flags are implementation-specific; do not make them universal assertions.

```python
import json
import platform
import sys
import sysconfig


def flag(name):
    value = sysconfig.get_config_var(name)
    if type(value) in (int, bool) and value in (0, 1):
        return bool(value)
    if type(value) is str and value in ("0", "1"):
        return value == "1"
    return None


report = {
    "implementation": sys.implementation.name,
    "version": platform.python_version(),
    "system": platform.system(),
    "architecture": platform.machine(),
    "debug": flag("Py_DEBUG"),
    "free_threaded_build": flag("Py_GIL_DISABLED"),
    "pymalloc_support": flag("WITH_PYMALLOC"),
    "mimalloc_support": flag("WITH_MIMALLOC"),
    "monitoring_api_present": hasattr(sys, "monitoring"),
}
assert report["implementation"] and report["version"]
assert all(report[k] in (True, False, None) for k in (
    "debug", "free_threaded_build", "pymalloc_support", "mimalloc_support"
))
print(json.dumps(report, sort_keys=True))
```

The compiler name, pointer width, ABI identifier and actual package versions can be useful in private engineering records; don't assume arbitrary string-valued metadata is safe to export. The demonstration does not require such strings beyond the selected implementation and platform identity. Review even this allowlist before external publication. Interpret `false` as a recognized disabled build flag, `null` as unknown, and `true` as the flag being set, not necessarily an active runtime behavior.

## 5. Standard builds, debug builds and development mode

A conventional release build is the ordinary CPython binary with the GIL and the standard runtime mechanisms; distributions may differ in optimization, linked libraries and optional modules. Debug builds (for example POSIX `--with-pydebug`) enable additional runtime checks and diagnostic interfaces such as `sys.gettotalrefcount()`. They are valuable when investigating C extension ownership bugs, interpreter assertions or memory corruption in controlled test environments. Checks cost resources and can change failure timing; do not use debug results as ordinary release performance evidence.

Since CPython 3.8, debug and release builds are ABI compatible in the documented sense, but a debug build can export additional symbols that a release build cannot satisfy. Do not assume a debug-targeted extension runs everywhere or that the wheel installer accepts every build tag. Reference tracing (`--with-trace-refs`) is separate from `Py_DEBUG`; in 3.13 its ABI compatibility changed. It may expose diagnostics containing object contents, so do not dump live application state. Python `assert` removal using `-O` is different from native C assertions and from compiler optimization.

Development mode (`-X dev`) enables extra runtime checks and warnings in an existing interpreter; it is not a new native build. `-X dev` can assist diagnosis even on an ordinary release build. It may increase overhead and affect warning behavior; explicit checks should still be used in production validation. `-O` changes `__debug__` and strips Python assertions; never use `assert` as an authorization or input validation check. Test invariants can use assertions in non-optimized test runs.

**Demonstration 2 — startup mode vs build.** Goal: compare normal, development and optimized process settings using the same executable. The child command is fixed and bounded; no user strings are executed. `sys.executable` must be a usable local executable. Run in a trusted environment.

```python
import json
import subprocess
import sys

CHILD = """import json, sys, sysconfig
print(json.dumps({'dev': sys.flags.dev_mode, 'optimize': sys.flags.optimize,
                  'debug_constant': __debug__,
                  'build_debug': sysconfig.get_config_var('Py_DEBUG')}))"""


def probe(*args):
    result = subprocess.run(
        [sys.executable, "-I", "-S", "-B", *args, "-c", CHILD],
        check=True, capture_output=True, text=True, timeout=10,
    )
    return json.loads(result.stdout)


normal, development, optimized = probe(), probe("-X", "dev"), probe("-O")
assert normal["dev"] is False and development["dev"] is True
assert optimized["optimize"] == 1 and optimized["debug_constant"] is False
assert normal["build_debug"] == development["build_debug"] == optimized["build_debug"]
print(json.dumps([normal, development, optimized], sort_keys=True))
```

The child processes are genuinely separate; no setting leaks back to the parent. If a target does not support a startup option, record a failure or unsupported row instead of replacing the command with one that passes. A `-d` parser debugging flag also does not compile a debug interpreter. For production, keep debug-only diagnostics out of required hot-path business logic.

## 6. Optional allocator and runtime configuration

Recall Module 27.05: allocation domains, cached objects and OS residency are different. CPython 3.13 conventional builds normally use pymalloc for eligible small allocations; a free-threaded build requires the appropriate allocator support (mimalloc in 3.13). The build may include multiple allocator implementations. Startup `PYTHONMALLOC` selects supported allocator configurations, e.g. `default`, `malloc`, `pymalloc`, `mimalloc` and debug-hook variants as documented for the release. A value of `WITH_PYMALLOC=1` means build support, not that pymalloc currently serves all requests. The raw domain differs from the memory/object domains; native libraries may allocate outside Python's allocator entirely. Do not assume a configuration legal on conventional CPython is legal on free-threaded CPython. `PYTHONMALLOC=debug` installs debug hooks; it does not set `Py_DEBUG`.

**Demonstration 3 — allocator configuration experiment.** Goal: compare two legal conventional CPython startup configurations with an identical computation and an independently checked result. This experiment intentionally does not use `-I` or `-E` in the child, because those ignore `PYTHON*` environment variables. It disables site initialization, uses safe-path mode and passes a minimal curated environment; on Windows preserve `SYSTEMROOT` if necessary. Run only on conventional CPython 3.13+; the allocator experiments on other builds must use that build's documentation. Do not accept arbitrary environment names, executable paths or commands. No memory-pressure workload or allocator corruption is attempted.

```python
import json
import os
import subprocess
import sys
import sysconfig

CHILD = """import json, os, sysconfig
values = [bytearray(32) for _ in range(400)]
print(json.dumps({'requested': os.environ['PYTHONMALLOC'],
                  'payload_bytes': sum(map(len, values)),
                  'pymalloc_build': sysconfig.get_config_var('WITH_PYMALLOC')}))"""

if sys.implementation.name != "cpython" or sysconfig.get_config_var("Py_GIL_DISABLED") != 0:
    print("SKIP: conventional CPython build not established")
else:
    for requested in ("default", "malloc"):
        env = {"PYTHONMALLOC": requested}
        if os.name == "nt" and "SYSTEMROOT" in os.environ:
            env["SYSTEMROOT"] = os.environ["SYSTEMROOT"]
        proc = subprocess.run([sys.executable, "-S", "-P", "-B", "-c", CHILD],
                              env=env, capture_output=True, text=True,
                              timeout=10, check=True)
        row = json.loads(proc.stdout)
        assert row["requested"] == requested and row["payload_bytes"] == 12800
        print(json.dumps(row, sort_keys=True))
```

Successful startup with a documented request and unchanged functional output is useful evidence about the configuration. The emitted `requested` field is not a direct measurement of allocator internals, nor does it prove native libraries used the requested allocator. See 27.05 for allocator-specific experiments. Do not measure memory with debug hooks and compare it as though identical to the release setup. A feature requiring build support cannot be enabled by merely setting an environment variable. To test unknown configuration values, use documented accepted values or a disposable failure case with a timeout; never try to deliberately crash a production process.

## 7. Free-threaded CPython: capability vs GIL state

Free-threading changes implementation-level synchronization, including reference management and container internals. It is not the same as per-interpreter GIL support (PEP 684) or as running separate processes. CPython 3.13 introduced optional experimental free-threaded builds through PEP 703; 3.14 gives those builds supported status (PEP 779), still optional, not a promise that all packages are safe. In a compatible build, `-X gil=0/1` or `PYTHON_GIL=0/1` can control GIL state at startup; disabling is not supported in a conventional build. An extension not declaring free-threading support can trigger GIL re-enablement in a free-threaded process when not overridden by startup policy. Never force a GIL-off configuration to bypass an extension's safety limitations. `Py_GIL_DISABLED` describes the build; `sys._is_gil_enabled()` is a documented CPython-specific private probe for the actual process. Neither proves a given function ran on multiple cores. A free-threaded build may still run with a GIL; lock correctness and data ownership remain application obligations.

**Demonstration 4 — live GIL probe.** Use a fresh process; do not import unknown packages to observe effects. The absence of a probe is explicit unknown, and a non-boolean response is unexpected, not false.

```python
import json
import sys
import sysconfig

probe = getattr(sys, "_is_gil_enabled", None)
state = probe() if callable(probe) else None
if state is not None and type(state) is not bool:
    raise RuntimeError("unexpected GIL probe result")
print(json.dumps({"free_threaded_build_flag": sysconfig.get_config_var("Py_GIL_DISABLED"),
                  "gil_enabled": state,
                  "switch_interval_positive": sys.getswitchinterval() > 0}))
```

On a conventional CPython 3.13.5 interpreter, a recognized zero build flag and true live GIL state are expected. For the optional target, run the identical test using a separately installed free-threaded interpreter, then a documented `-X gil=1` startup and compare. Record the state before and after authorized, known dependency imports in the actual dependency test, not merely the initial state. Compare correctness tests for compound operations under contention; do not assert a universal speedup. Where no suitable build exists, mark U and do not claim that the experiment was performed.

## 8. Optional JIT-enabled configurations

A JIT compiler translates selected runtime execution paths to native machine code. Adaptive bytecode specialization (27.07) is not proof of JIT execution. CPython 3.13 introduced an experimental JIT and a Tier 2 execution architecture. In documented 3.13–3.14 POSIX configure options, `--enable-experimental-jit` can select `no`, `yes`, `yes-off`, or `interpreter`; the last is a Tier 2 interpreter configuration rather than native JIT code. Consult the release-specific build instructions for platform/toolchain support; Windows uses different build commands. The 3.14 `sys._jit` namespace exposes `is_available()`, `is_enabled()` and `is_active()`. Availability concerns the binary, enablement concerns the process, and activation concerns a particular executing frame. For an eligible build `PYTHON_JIT=0/1` is a startup control, not a way to install a JIT into a missing build. 3.15 documents substantial experimental JIT changes; do not extrapolate its compiler/toolchain requirements or performance back to 3.13. PEP 744 is an informational proposal; its draft status does not erase the experimental implementations in released CPython.

**Demonstration 5 — optional JIT capability detection.** Do not call `is_active()` in an application control path or repeatedly branch on it; the probe itself can perturb the observed execution. This demonstration checks only availability and enablement, without assuming any hot code was compiled.

```python
import json
import sys

jit = getattr(sys, "_jit", None)


def read_bool(obj, name):
    method = getattr(obj, name, None)
    if not callable(method):
        return None
    result = method()
    if type(result) is not bool:
        raise RuntimeError("unexpected capability result")
    return result


available = read_bool(jit, "is_available")
enabled = read_bool(jit, "is_enabled")
if enabled is True and available is False:
    raise RuntimeError("inconsistent JIT probe results")
print(json.dumps({"jit_api_present": jit is not None,
                  "jit_available": available, "jit_enabled": enabled}))
```

An absent namespace on 3.13 yields unknown states, not a conclusion that no JIT machinery exists. On an authorized compatible 3.14+ JIT-enabled target, run the probe with the documented startup toggle in separately launched processes (without `-I` when testing environment variables). Record actual enablement and run the same correctness and performance suite. The experimental feature is not a production requirement. Do not report a JIT benchmark from the ordinary 3.13 runtime. For JIT internals research use the tagged source and toolchain notes for the particular release, not an unpinned development branch.

## 9. Build engineering and compiler awareness

Builds translate CPython's C implementation and generated sources into an executable, shared libraries and optional extension modules. A typical POSIX build selects the source revision, target, C compiler, dependencies, configure options, and linker settings. A C11-capable compiler is required for the documented 3.13 and 3.14 build families; Windows has its own Visual Studio tooling. Optional features may need extra libraries or tools. Examples: TLS through OpenSSL, database support through SQLite, Tk GUI support through Tcl/Tk, and JIT stencil generation through a release-specific LLVM toolchain. On 3.15 the documented JIT build uses LLVM 21; users of an already-built JIT binary do not need that build tool merely to run it. Do not treat these examples as an exhaustive build recipe or guarantee that all platforms support these features.

```text
trusted source/revision + generated files + dependency headers/libraries
        -> configure/target detection -> compilation to object files
        -> linking -> interpreter + extension modules -> install/package
        -> smoke tests + app correctness tests + artifact identity
```

`--enable-optimizations` selects profile-guided optimization (PGO), where compiler decisions use profiling data collected by a build workload. `--with-lto` enables link-time optimization (LTO), where optimizations cross translation-unit boundaries. These are build-time optimization choices; neither is a Python-level JIT nor equivalent to `-O`. The compiler vendor/version, target CPU features and distribution patches may affect outcomes. A binary built for a CPU instruction set unavailable on the deployment host may fail even if Python source is portable. A missing optional module can result from unavailable development headers at build time. A successful core interpreter build is not a successful full extension build.

Examples of POSIX build option names, for awareness only: `--with-pydebug`, `--disable-gil`, `--enable-experimental-jit=yes-off`, `--without-pymalloc`, `--with-lto`, `--enable-optimizations`; the available options, mutually compatible combinations and requirements depend on release/platform. Do not combine them blindly. Sanitizer builds can help find native memory or undefined-behavior defects but introduce overhead and require supported compiler tooling. No build command is required. If your organization needs a custom interpreter, maintain a reviewed build manifest, reproducible toolchain and patch provenance, release test suite, artifact signing, security update owner and rollback plan. Prefer a trustworthy existing binary for this lesson. Never replace the OS system Python for an experiment.

**Demonstration 6 — optional native standard-library components.** `find_spec()` can locate a module without proving its loader succeeds; a submodule lookup may execute its parent (27.04). Use only fixed standard-library names from the trusted runtime, no user-supplied names, no network or file-backed databases. Distinguish discovery, import and functional smoke test. Here import errors propagate to the test runner rather than being silently reported as an absent feature.

```python
import importlib.util
import json

result = {}
for name in ("ssl", "sqlite3"):
    if importlib.util.find_spec(name) is None:
        result[name] = "not discovered"
    elif name == "ssl":
        import ssl
        context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
        assert context.check_hostname
        result[name] = "client context created"
    else:
        import sqlite3
        connection = sqlite3.connect(":memory:")
        try:
            assert connection.execute("SELECT 2 + 3").fetchone() == (5,)
            result[name] = "in-memory query passed"
        finally:
            connection.close()
print(json.dumps(result, sort_keys=True))
```

This only tests local SSL context creation and a local SQL query, not a network handshake, full TLS configuration, database performance or downstream binary compatibility. A broken dependency is different from an absent module; keep traceback evidence private and share a redacted error class if necessary. Use the exact selected interpreter when installing authorized dependencies (`python -m pip` from that target, if pip is installed). No package installation is needed for this lesson.

## 10. Native extensions, ABI compatibility and packaging

A Python source module can be portable while a native extension is not. Extension binaries depend on the calling convention, interpreter ABI, OS loader, architecture and often other shared libraries. A native wheel can have a compatible tag and still fail to import because of a missing shared library, a driver mismatch or an unresolved symbol. A successfully imported extension may still be unsafe under concurrent access or fail for a particular workload. Treat these as distinct gates:

```text
source syntax and requires-python
       -> package resolution and wheel tag selection
       -> OS loader / linked library resolution
       -> Python extension initialization
       -> feature-specific correctness (including concurrency)
       -> operational workload and resource limits
```

A wheel filename ends in Python, ABI and platform tags. For example, `example-1.0-cp313-cp313-manylinux_2_28_x86_64.whl` is an illustrative CPython-specific wheel for a particular compatible Linux target. `example-1.0-cp313-cp313t-manylinux_2_28_x86_64.whl` is an illustrative free-threaded ABI variant. These are fictitious names, not available packages. The conventional `abi3` Stable ABI can allow one binary to work across multiple compatible CPython minor versions if it uses the appropriate Limited API and observes all constraints. It is not a cross-platform, cross-implementation, or cross-architecture guarantee. In 3.13 and 3.14 free-threaded extensions generally need a free-threaded-specific ABI build rather than relying on ordinary `abi3`. Python 3.15 introduces `abi3t` (PEP 803), a separate Stable ABI with restrictions enabling compatibility with both conventional and free-threaded builds from its supported version floor. Explicitly target and signal both ABIs (for example the combined wheel ABI tag `abi3.abi3t`) when supporting both; packaging and toolchain support still matter. It does not retroactively make a 3.13t or 3.14t binary compatible with `abi3t`, nor does it make all extensions automatically safe. If an extension cannot use the new ABI, use the appropriate version-specific binary variant and validate it.

Separate C API source compatibility from binary compatibility. A source-compatible extension may need recompilation. `sys.abiflags` may be absent on some platforms; `sysconfig` values such as `SOABI` and `EXT_SUFFIX` help diagnose local naming conventions but are not complete compatible-wheel tag lists. When available, the packaging toolchain can calculate the supported tags for the actual interpreter. Inspect its supported tags privately; do not invent a wheel name or rename a binary to force installation. The package manager's `Requires-Python` constraint describes allowed language versions, not tested runtime capabilities. Never relax it just to make installation succeed. A dependency with native code must also declare and implement appropriate free-threading and multi-interpreter support; these are different compatibility properties. Test the actual dependency import, its documented compatibility and relevant behavior under the intended workload.

**Demonstration 7 — local extension suffix and dependency metadata.** This exercise uses only the standard library and a deliberately fictitious distribution name; no package is installed, no network is used. Avoid sharing private build paths and raw errors. The suffix below is local metadata, not an inferred platform wheel tag. A missing metadata record is a different state from an import failure.

```python
import importlib.machinery
import importlib.metadata
import json
import sysconfig

suffix = sysconfig.get_config_var("EXT_SUFFIX")
record = {
    "extension_suffix_reported": isinstance(suffix, str) and bool(suffix),
    "suffix_recognized_by_loader": (
        suffix in importlib.machinery.EXTENSION_SUFFIXES
        if isinstance(suffix, str) and suffix else None
    ),
}
try:
    importlib.metadata.version("c07-synthetic-nonexistent-distribution-27-12")
except importlib.metadata.PackageNotFoundError:
    record["distribution_metadata"] = "missing"
else:
    record["distribution_metadata"] = "present"
print(json.dumps(record, sort_keys=True))
```

If the fictitious distribution name happens to exist in an environment, the program reports presence rather than failing. In real support reports allowlist the actual distribution names, record versions without exposing package repository credentials, and distinguish distribution names from import names. Never import unknown extensions solely to check whether a package exists. Before performance tests, record the lock/constraints and binary hashes, confirm package and OS compatibility, and test numerical accuracy as appropriate (exact integer invariants or domain-specific float tolerances), memory behavior, thread safety and teardown. GPU driver/runtime and model-operator compatibility require their own evidence; Python build compatibility cannot establish them.

## 11. Instrumentation, debugging and version-specific interfaces

The previous lessons showed why instrumentation affects execution and why a debugger is not a harmless read-only observer. `sys.monitoring` is a CPython interface introduced in 3.12; the API is a namespace on `sys`, not an importable `sys.monitoring` module. Event names and tool lifecycle differ across releases. In 3.13 use explicit cleanup: disable events, clear local masks and unregister callbacks before releasing a tool ID. Python 3.14 adds `clear_tool_id()` and changes `free_tool_id()` to clear the tool first; the combined `BRANCH` event is deprecated in favor of separate left/right branch events. Use documented behavior and do not assume the 3.14 cleanup semantics on 3.13. Traditional tracing and profiling interfaces have their own support constraints. A missing or malfunctioning callback is not proof that no code executed. The unresolved legacy opcode callback delivery from 27.10 remains a separate investigation; this lesson uses only a tested local start event.

Python 3.14 introduces a public cross-process debugger attachment facility (PEP 768) and CLI support in `pdb`. It can be omitted at build time (`--without-remote-debug` on the documented configure platform), disabled at runtime, or unavailable because of platform or authorization. `Py_REMOTE_DEBUG` and API presence alone do not establish successful, authorized attachment. Do not perform attachment in this lesson, change OS protections or expose debugger ports. Follow the controlled procedures in 27.09 if separately authorized. Subinterpreter capabilities also have build/version and platform constraints: per-interpreter GIL configuration exists at the 3.12 C API level, while the public `concurrent.interpreters` and `InterpreterPoolExecutor` are introduced in 3.14 on supported targets. These features do not make a process a security sandbox.

**Demonstration 8 — feature availability and actual local monitoring test.** Goal: record both API discovery and a bounded, genuine use of one supported event. Use an owned disposable single-threaded process. Use ID 3 only if free, avoid debuggers/profilers with conflicting ownership, do not change any other tool's state. Test exactly a known code object; do not collect frame locals, arguments or paths. If the capability is absent or the tool ID is occupied, record the reason rather than reporting success.

```python
import json
import sys


def target():
    return 2 + 3


m = getattr(sys, "monitoring", None)
report = {"monitoring_api_present": m is not None,
          "remote_exec_api_present": callable(getattr(sys, "remote_exec", None)),
          "observed_starts": None}
if m is None:
    report["status"] = "unavailable"
elif m.get_tool(3) is not None:
    report["status"] = "occupied"
else:
    starts = []

    def on_start(code, offset):
        if code is target.__code__:
            starts.append(offset)

    m.use_tool_id(3, "c07-demo")
    try:
        m.register_callback(3, m.events.PY_START, on_start)
        m.set_local_events(3, target.__code__, m.events.PY_START)
        assert target() == 5
        assert len(starts) == 1
        report["observed_starts"] = len(starts)
        report["status"] = "executed"
    finally:
        m.set_local_events(3, target.__code__, 0)
        m.set_events(3, 0)
        m.register_callback(3, m.events.PY_START, None)
        m.free_tool_id(3)
    target()
    assert len(starts) == 1 and m.get_tool(3) is None
print(json.dumps(report, sort_keys=True))
```

The callback count is evidence for this code object/event and process, not a complete monitoring capability audit. The event count can be collected by another architecture (e.g. a wrapper) if only application-level attempt counts are needed; that wrapper cannot substitute for arbitrary bytecode, generator or branch events. Handle missing capabilities explicitly. Never catch all exceptions and silently downgrade a broken instrumentation implementation; configuration failures need diagnosis. Concurrent tool acquisition is not handled by this demonstration; use external lifecycle coordination and isolation if multiple tools are managed in the same interpreter. Do not use this ID in a shared production process.

## 12. Compatibility matrices and release policy

Use the matrix as a documentary starting point, not an installed-runtime inventory. The release column describes documented family-level availability; check exact patch, implementation, platform, build and distribution for every real target. This lesson's evidence comes from CPython 3.13.5 conventional on Linux x86-64, not the current security-maintained deployment patch. Current upstream series status (as of 13 December 2026): 3.10 is end of life; 3.11–3.13 receive security fixes; 3.14 and 3.15 are in bugfix maintenance. Upstream status is not vendor package support, and security-only series may have different binary-release practices. The baseline is deliberately retained for curriculum continuity; use a supported, patched build for production and verify dependency support. Python 3.15 reached final release on 9 October 2026; do not confuse documentation of the final release with a development branch, and do not assume later feature proposals already shipped.

| Feature | 3.12 CPython | 3.13 CPython | 3.14 CPython | 3.15 CPython | Local evidence |
|---|---|---|---|---|---|
| Standard GIL-enabled build | Yes | Yes | Yes | Yes | E: 3.13.5 GIL on |
| `sys.monitoring` | Introduced | Yes | Yes; branch/cleanup changes | Yes; check release docs | E: local start event |
| Per-interpreter GIL C API | Introduced | Yes | Yes | Yes | D only here |
| Optional free-threading | No | Experimental | Supported, optional | Supported, optional | U: no compatible build |
| Live GIL probe | Not yet introduced | `sys._is_gil_enabled` | Yes | Check target | E: true |
| Experimental JIT | No CPython JIT | Optional | Optional; `_jit` observation API | Upgraded experimental JIT | U: no JIT execution |
| Public multiple-interpreter API | Not present | Not present | Introduced, platform-dependent | Available on supported targets | U |
| PID-based `pdb` attachment | Not present | Not present | Introduced, build/OS dependent | Check target and permissions | U |
| `abi3t` Stable ABI | No | No | No | Introduced | D only; no extension build |
| Debug build | Optional | Optional | Optional | Optional | U: conventional build only |

A proposed deployment matrix should list **rows that are targets**, not just a feature list. For each row track exact executable identity internally, patch, build flags, OS/architecture, dependency lock, install status, API checks, correctness tests, performance and support decision. Avoid using the word "supported" for a target the application has not tested and committed to maintaining.

| Target | Build and intended feature policy | Dependencies | Correctness / capability status | Adoption decision |
|---|---|---|---|---|
| 3.13.5 conventional Linux x86-64 (lab) | GIL enabled, optional monitoring used | Standard library only | E: see demonstrations/lab | Instructional evidence only |
| 3.13 maintained patch, conventional | Common baseline; optional monitoring | Lock TBD | Pending | Proposed, not approved |
| 3.14 conventional | Same public application contract | Lock TBD | Pending | Proposed |
| 3.14 free-threaded | Test default state and approved GIL policy | Native wheel matrix TBD | Pending | Evaluate separately |
| 3.15 conventional | Revalidate startup, API and dependency changes | Lock TBD | Pending | Proposed migration |
| Optional JIT-capable target | Exact release, platform and enabled/disabled pair | Lock TBD | Pending | Experimental evaluation |
| Optional debug target | Correctness and native checks, not production timing | Debug-compatible dependencies TBD | Pending | Diagnostic only |

Do not claim that an untested row passed simply because the 3.13.5 row passed. If one team owns Linux and another Windows/macOS, create rows per OS/architecture. Add debug/free-threaded/JIT combinations only if the release supports them and the product has a reason to test them. In CI, separate required jobs from experimental jobs and explicitly report failures/skips. Record why a skipped capability is acceptable, or block promotion if required. An unavailable optional optimization is not an application correctness failure when the fallback contract is tested; an unavailable required security feature is a blocker.

## 13. Controlled interpreter comparison and performance reasoning

Correctness precedes timing. Compare the same source, inputs, outputs and dependency version, then control hardware, CPU affinity/quota, workload, allocator, build configuration, background load, warm-up, startup cost and measurement protocol. Use fresh processes to compare interpreter startup or configuration. For steady-state measurements, warm the workload, use repeated trials, record distributions and outliers, and alternate/randomize run order to reduce drift. Include cold startup, throughput and tail latency separately if they matter. Collect memory and resource budgets using appropriate tools from 27.05; tracing changes the workload and may not observe native allocations. Do not use instrumented timing as uninstrumented evidence. Compare builds with identical compiler options when isolating one factor, and document unavoidable differences. An ordinary debug build, free-threaded build and JIT build may have different code paths; distinguish apples-to-apples controlled differences from practical end-to-end deployment comparisons. A synthetic benchmark does not predict model inference latency dominated by GPU kernels, network I/O or native libraries.

**Demonstration 9 — fresh process comparison with an exact oracle.** This compares startup settings of the same executable, not distinct compiled builds. Use the selected interpreter in a trusted environment with no third-party dependencies. The child performs 20 warm-up calls and five timed trials of a pure Python loop of 2,000 iterations. `sum(range(n)) = n(n-1)/2`; use this as an independently derived oracle for the loop, not the implementation itself. The timing covers only loop execution, not startup, and is illustrative of methodology. Run repeated parent invocations in the opposite order for stronger evidence; this small experiment is not a statistically controlled causal claim.

```python
import json
import subprocess
import sys

CHILD = """import json, statistics, sys, time

def work(n):
    total = 0
    for i in range(n):
        total += i
    return total

n = 2000
expected = n * (n - 1) // 2
for _ in range(20):
    assert work(n) == expected
samples = []
for _ in range(5):
    start = time.perf_counter_ns()
    observed = work(n)
    elapsed = time.perf_counter_ns() - start
    assert observed == expected
    samples.append(elapsed)
print(json.dumps({'dev': sys.flags.dev_mode, 'checksum': observed,
                  'samples_ns': samples, 'median_ns': statistics.median(samples)}))"""

for flags in ((), ("-X", "dev")):
    result = subprocess.run([sys.executable, "-I", "-S", "-B", *flags, "-c", CHILD],
                            capture_output=True, text=True, check=True, timeout=10)
    row = json.loads(result.stdout)
    assert row["checksum"] == 1999000 and len(row["samples_ns"]) == 5
    print(json.dumps(row, sort_keys=True))
```

A timing observation has units. Speedup = baseline time / candidate time; relative change = (candidate - baseline) / baseline × 100%. A candidate can be slower and still be appropriate for a diagnostic environment. For a hypothetical release build median of 20 ms and debug build median of 30 ms, the debug overhead is (30−20)/20 × 100% = 50%. That is a mathematical illustration, not a measured debug comparison. If a JIT incurs 200 ms setup but saves 0.5 ms per call after warm-up, the simple break-even is 400 calls; model the actual warm-up distribution, memory and deployment lifetime before using this estimate. For an inference worker with only 100 calls before restart, the startup cost may dominate. These calculations are deliberately simplified; real workload transitions and JIT behavior are not fixed constants.

A reproducible record for an actual comparison must include both raw samples and summary, the identity and flags of each build, compiler/toolchain provenance, package and data checksums, known CPU limits, warm-up and timing boundaries. If results fluctuate, increase trial count within safe bounds or mark inconclusive. Do not discard slow runs without a documented reason. A single local result does not certify another build or a future patch.

### Recorded baseline observations (E)

The following values were actually observed on conventional CPython 3.13.5, Linux x86-64, GCC 14.2.0, with reported CPU count and process CPU count both 5. CPU quota was not independently verified. Both parent configurations (`-I -B`, `-I -S -B`) produced the same non-timing observations below. Nested children deliberately used the flags printed in their demonstrations, not the parent flags.

| Demonstration | Selected observed result |
|---|---|
| Build identity | `Py_DEBUG=0`, `Py_GIL_DISABLED=0`, pymalloc/mimalloc support both true |
| Development mode vs build | `dev=False/True`, build debug flag unchanged at 0; `-O` set optimize=1 and `__debug__=False` |
| Allocator requests | Both `default` and `malloc` children completed with 12,800 payload bytes; build flag unchanged at 1 |
| Live GIL | true |
| JIT observation namespace | absent; availability and enablement unknown |
| Optional native components | TLS client context created; in-memory SQL query passed |
| Extension metadata | local suffix reported and recognized; synthetic distribution metadata absent |
| Monitoring | 1 target start; no additional event after cleanup; remote execution API absent |

Demonstration 9 measured the same checksum of 1,999,000 in all trials. Times are actual observations, not target requirements:

| Parent configuration | Child development mode | Median (ns) | Five samples (ns) |
|---|---|---:|---|
| site parent | False | 44,663 | 44223, 46859, 63399, 44663, 41820 |
| site parent | True | 100,776 | 96472, 100776, 108685, 133593, 97472 |
| nosite parent | False | 45,673 | 45673, 47925, 44761, 48077, 43162 |
| nosite parent | True | 123,718 | 99073, 115533, 123718, 143050, 216708 |

Both child modes ran with isolated, no-site startup; only `-X dev` differs inside each pair. The parent labels identify the separate experimental invocations, not a site initialization treatment inside the timed workload. The results do not establish general overhead, debug-build speed, JIT speed or the causal impact of site initialization. Reproduce locally and retain your own observations.

## 14. Guided laboratory — build-aware validation observer

**Difficulty:** Advanced guided; prerequisite lessons 27.08, 27.10 and 27.11. **Purpose:** design a portable validation contract with a narrowly scoped optional CPython monitoring backend and a wrapper fallback. **Tools:** standard library, `unittest`, `sys.monitoring` where available, one trusted Python 3.13+ process per run. No external services, native builds or extra packages. This lab targets ordinary single-threaded execution in an owned process, not simultaneous monitoring tools or arbitrary untrusted execution. A build without the optional API may still run the wrapper and domain tests. Use CPython 3.13 as the common grammar; do not introduce 3.14-only syntax into the baseline.

### 14.1 Problem and contracts

A synthetic inference preprocessing service accepts up to 16 batches of integer request sizes. It needs counts of attempted, accepted and rejected batches for a support report. It may use a local `PY_START` event for the specific validation function if the API and tool slot are available. The application does not require low-level monitoring for correct validation. A wrapper counter can provide equivalent **application-level attempt counts**, but must be labeled differently. An occupied tool ID is a configuration conflict, not absence of monitoring; do not silently downgrade it. No payload, exception message, frames or arbitrary paths are retained.

| Input / operation | Contract |
|---|---|
| `batches` | Exact tuple with 0–16 elements; invalid envelope raises `ValueError` before acquiring tools |
| Each batch | Exact tuple with 1–32 exact integers (no booleans), each from 1 to 1024 inclusive |
| Accepted batch | Count once, add sum of values to total |
| Rejected batch | Count once, no contribution to total; no payload in output |
| Backend `auto` | Monitoring if available; wrapper if API absent |
| Backend `wrapper` | Explicitly request portable attempt counting |
| Backend `monitoring` | Require the API; if absent raise `RuntimeError` |
| Tool ID 3 occupied | Raise `RuntimeError`, preserve existing owner |
| Unexpected backend or internal error | Propagate; no silent downgrade, release owned instrumentation |
| Output | Exact dictionary: `backend`, `attempted`, `accepted`, `rejected`, `total` |

Bounds ensure no unbounded allocation or iteration; maximum valid total = 16 × 32 × 1024 = 524,288. Only immutable tuples and exact integers are accepted (no callbacks or custom coercions), no input code executed. Reject invalid type and range explicitly rather than using `assert`. This is an educational domain contract, not a prescribed business standard. An empty envelope is valid with zero attempts; a malformed batch is rejected. Unexpected internal errors must not be mistaken for invalid input. A dedicated exception type makes the distinction explicit.

```text
validate envelope -> choose backend -> acquire only owned state
                     |                  |
                     |             monitor PY_START or wrapper count
                     v                  v
                for each batch -> validate fixed contract
                     |        accepted -> add total
                     |        rejected -> increment rejected
                     v
          release callbacks/masks/ID in finally -> check invariant -> report
```

### 14.2 Implement and trace

Save the following block as `validation_observer.py` in a scratch directory. It is not a scheduled curriculum file. The optional monitor argument is a controlled dependency-injection seam for tests; only pass the actual trusted `sys.monitoring` namespace or `None`, not arbitrary objects. Production code would isolate this seam and coordinate ownership. The wrapper counts before calling the validation function; `PY_START` counts when that function begins executing. They are equivalent for this bounded synchronous function, not interchangeable for all events. The local event mask is restricted to that function's code object; a single process is assumed to own all use of that target during the experiment.

```python
import json
import sys
from contextlib import contextmanager


class InvalidBatch(ValueError):
    pass


def validate_batch(batch):
    if type(batch) is not tuple or not 1 <= len(batch) <= 32:
        raise InvalidBatch("invalid batch shape")
    if any(type(value) is not int or not 1 <= value <= 1024 for value in batch):
        raise InvalidBatch("invalid batch value")
    return sum(batch)


@contextmanager
def start_counter(monitor, count):
    tool_id = 3
    if monitor.get_tool(tool_id) is not None:
        raise RuntimeError("monitoring tool occupied")
    code = validate_batch.__code__
    event = monitor.events.PY_START

    def on_start(observed_code, offset):
        if observed_code is code:
            count[0] += 1

    monitor.use_tool_id(tool_id, "c07-validation-observer")
    try:
        monitor.register_callback(tool_id, event, on_start)
        monitor.set_local_events(tool_id, code, event)
        yield
    finally:
        # Explicit cleanup also works on 3.13, where free_tool_id alone is insufficient.
        # Nested finally blocks attempt each step even if an earlier cleanup raises.
        try:
            monitor.set_local_events(tool_id, code, 0)
        finally:
            try:
                monitor.set_events(tool_id, 0)
            finally:
                try:
                    monitor.register_callback(tool_id, event, None)
                finally:
                    monitor.free_tool_id(tool_id)


def run_batches(batches, backend="auto", *, monitor=None):
    if type(batches) is not tuple or len(batches) > 16:
        raise ValueError("invalid envelope")
    if type(backend) is not str or backend not in ("auto", "wrapper", "monitoring"):
        raise ValueError("invalid backend")
    if backend == "auto":
        backend = "monitoring" if monitor is not None else "wrapper"
    if backend == "monitoring" and monitor is None:
        raise RuntimeError("monitoring unavailable")
    count = [0]
    accepted = rejected = total = 0

    def process():
        nonlocal accepted, rejected, total
        for batch in batches:
            if backend == "wrapper":
                count[0] += 1
            try:
                value = validate_batch(batch)
            except InvalidBatch:
                rejected += 1
            else:
                accepted += 1
                total += value

    if backend == "monitoring":
        with start_counter(monitor, count):
            process()
    else:
        process()
    if count[0] != accepted + rejected or count[0] != len(batches):
        raise RuntimeError("observer invariant violated")
    return {"backend": backend, "attempted": count[0], "accepted": accepted,
            "rejected": rejected, "total": total}


if __name__ == "__main__":
    batches = ((2, 3), (), (True,), (1024,), (1025,))
    result = run_batches(batches, monitor=getattr(sys, "monitoring", None))
    print(json.dumps(result, sort_keys=True))
```

**Walkthrough.** The envelope and backend are validated before instrumenting. In automatic mode the availability seam selects a backend. `start_counter` refuses an occupied slot; it registers only one local event and counts only the target code. The attempt count includes rejected inputs, because the validator began. `InvalidBatch` is caught narrowly and contributes no partial total. At the end the invariant detects missing or duplicate event delivery. Nested cleanup attempts all release steps even if an earlier step fails; a cleanup failure remains an error, and successful restoration is not guaranteed in that failure case. Do not keep using a compromised diagnostic process after a cleanup failure: terminate the disposable process and record the error. A cleanup exception may obscure an original error, so preserve bounded diagnostic evidence in a real supervisor. This implementation does not guarantee restoration after arbitrary native crashes or asynchronous termination. No exception or live frame object is returned.

For the given inputs, accepted batches `(2, 3)` and `(1024,)` yield total 1,029, accepted 2, rejected 3, attempted 5. An available monitor chooses `monitoring`; absent monitor selects `wrapper`. The actual output must match the counts in both modes. The baseline CLI returned `{"accepted": 2, "attempted": 5, "backend": "monitoring", "rejected": 3, "total": 1029}` in both tested configurations; wrapper equivalence was verified by the tests. Reproduce this yourself rather than copying the observed result. The code does not attempt to detect JIT activation or free-threaded capability from a monitoring event.

### 14.3 Automated regression tests

Save the next block as `test_validation_observer.py` beside the implementation. Run `python -B validation_observer.py` and `python -B -m unittest -v test_validation_observer` from your trusted scratch directory (ordinary startup permits the sibling module import). For site-disabled testing use `python -S -B -m unittest -v test_validation_observer`. Do not add arbitrary search paths or install third-party tooling. The reviewer can load the same two files using a trusted explicit scratch path under isolated startup. Bound the entire test command to a reasonable supervisor timeout (30 seconds for this small lab). All monitoring-only tests must explicitly skip when the API or a free slot is unavailable; wrapper tests still run. Never modify another tool's state merely to make tests pass.

```python
import sys
import unittest
from unittest.mock import patch

import validation_observer as lab


class ObserverTests(unittest.TestCase):
    def test_normal_mixed_inputs(self):
        observed = lab.run_batches(((2, 3), (), (True,), (1024,), (1025,)), "wrapper")
        self.assertEqual(observed, {"backend": "wrapper", "attempted": 5,
                                   "accepted": 2, "rejected": 3, "total": 1029})

    def test_empty_and_maximum(self):
        self.assertEqual(lab.run_batches((), "wrapper")["attempted"], 0)
        full = ((1024,) * 32,) * 16
        self.assertEqual(lab.run_batches(full, "wrapper")["total"], 524288)

    def test_invalid_envelopes_and_backend(self):
        for bad in ([], ((),) * 17, None):
            with self.subTest(bad_type=type(bad).__name__):
                with self.assertRaises(ValueError):
                    lab.run_batches(bad)
        with self.assertRaises(ValueError):
            lab.run_batches((), "bad")

    def test_invalid_batches_and_privacy(self):
        secret = "synthetic-secret-marker"
        result = lab.run_batches((secret, (secret,), (False,), (0,), (1,) * 33,
                                  [1], (1.0,), (1,)), "wrapper")
        self.assertEqual((result["attempted"], result["accepted"], result["rejected"],
                          result["total"]), (8, 1, 7, 1))
        self.assertNotIn(secret, repr(result))
        self.assertEqual(set(result), {"backend", "attempted", "accepted", "rejected", "total"})

    def test_absence_and_required_feature(self):
        self.assertEqual(lab.run_batches(((3,),), monitor=None)["backend"], "wrapper")
        with self.assertRaisesRegex(RuntimeError, "unavailable"):
            lab.run_batches((), "monitoring", monitor=None)

    def free_monitor(self):
        monitor = getattr(sys, "monitoring", None)
        if monitor is None or monitor.get_tool(3) is not None:
            self.skipTest("monitoring unavailable or slot occupied")
        return monitor

    def test_monitoring_equivalence_and_reacquire(self):
        monitor = self.free_monitor()
        data = ((1,), (), (1024,))
        expected = lab.run_batches(data, "wrapper")
        for _ in range(2):
            actual = lab.run_batches(data, monitor=monitor)
            self.assertEqual(actual.pop("backend"), "monitoring")
            self.assertEqual(actual, {k: v for k, v in expected.items() if k != "backend"})
            self.assertIsNone(monitor.get_tool(3))
            self.assertEqual(monitor.get_local_events(3, lab.validate_batch.__code__), 0)
            self.assertEqual(monitor.get_events(3), 0)

    def test_occupied_slot_preserved(self):
        monitor = self.free_monitor()
        monitor.use_tool_id(3, "unrelated-synthetic-owner")
        try:
            with self.assertRaisesRegex(RuntimeError, "occupied"):
                lab.run_batches((), monitor=monitor)
            self.assertEqual(monitor.get_tool(3), "unrelated-synthetic-owner")
        finally:
            monitor.free_tool_id(3)

    def test_exception_cleanup(self):
        monitor = self.free_monitor()
        count = [0]
        with self.assertRaisesRegex(RuntimeError, "synthetic failure"):
            with lab.start_counter(monitor, count):
                lab.validate_batch((2,))
                raise RuntimeError("synthetic failure")
        self.assertEqual(count, [1])
        self.assertIsNone(monitor.get_tool(3))
        lab.validate_batch((2,))
        self.assertEqual(count, [1])
        self.assertEqual(monitor.get_local_events(3, lab.validate_batch.__code__), 0)

    def test_unexpected_error_not_downgraded(self):
        with patch.object(lab, "validate_batch", side_effect=RuntimeError("synthetic bug")):
            with self.assertRaisesRegex(RuntimeError, "synthetic bug"):
                lab.run_batches(((1,),), "wrapper")


if __name__ == "__main__":
    unittest.main()
```

### 14.4 Investigate, test and defend

1. Predict the mixed-batch result without executing the program, run it, then explain any mismatch. Compare wrapper and monitoring outcomes; do not compare the backend label as if they were identical implementations.
2. Independently exercise the maximum input (calculate 524,288 first), an empty envelope and the smallest accepted value. Run tests and record actual counts; a skipped monitoring test leaves its evidence pending.
3. In a disposable copy only, temporarily change `1 <= value <= 1024` to `1 <= value < 1024`. Predict which tests fail, run them, record failures, restore the original, rerun all tests. Never weaken the tests to make the mutant pass. An author-provided test is not evidence that your own implementation is correct until you execute it. Add a new holdout boundary case before changing the code again.
4. Draw the monitor ownership lifecycle. Explain why `free_tool_id` alone is not safe on 3.13, and why `get_tool` plus acquisition is not an atomic multi-threaded ownership protocol. Explain why a wrapper cannot replace line-level monitoring. Simulate API absence with the injection seam, not by deleting `sys` attributes. Treat a runtime malfunction as failure, not absence.
5. Record the actual target configuration and one documentary target that remains untested. If an authorized optional target exists, run exactly the same tests and record executed/passed/skipped counts. If the target is free-threaded, the lab is still scoped to one thread; passing does not prove multi-threaded safety. For alternative implementations, record why tests are supported or unavailable rather than claim portability.
6. Keep only the synthetic report, redacted runtime identity, command, test results and your explanation. Delete scratch copies, do not change global settings, and stop if any debugger or monitoring owner is present. A cleanup failure requires terminating the owned process, not releasing other tools' state.

**Acceptance:** exact output schema and counts; valid boundaries; invalid envelope and values rejected; explicit absent/required/conflict paths; no payload leakage; repeated acquisition works; exception cleanup observed; independent test and restored mutation results recorded; no false optional-runtime claims. Use the mastery gate in Section 18. Performance testing of this lab is optional and must measure equivalent work; do not require a specific speed threshold. The environment must not depend on network services or a compiled optional runtime.

## 15. Independent practical exercises

Do not copy the guided implementation wholesale. Use the standard library, a trusted interpreter, synthetic data and an owned scratch directory. The following tasks define contracts and tests, not full solutions. Use the same evidence labels and safety boundaries as the guided lab. Cap each input collection and child process; test in a disposable environment and remove files after saving redacted evidence. Start with your own design and tests before seeking AI assistance.

### Exercise A — capability profile with explicit unknown states (intermediate)

**Objective:** distinguish build flags, runtime state and API discovery; apply Sections 4–8. **Prerequisites:** `sys`, `sysconfig`, pure functions, unit tests. **Problem:** a support team receives inconsistent build metadata and must avoid treating unknown values as disabled. Implement `normalize_flag(value) -> bool | None` and `make_profile(config, probes) -> dict`, using synthetic dictionaries (not arbitrary callables) as inputs. Input allowlist: `Py_DEBUG`, `Py_GIL_DISABLED`, `WITH_PYMALLOC`; probe keys `gil_enabled`, `jit_available`, `jit_enabled`, `monitoring_present`. Only accept exact booleans, integer 0/1, or string `"0"`/`"1"` for build flags; other values map to `None`. Probes accept exact booleans or missing/None; malformed values raise `ValueError`. Extra keys must not be returned, printed or copied. Output contains only the seven defined fields plus a `status` string: `inconsistent` if JIT enabled and unavailable, otherwise `partial` if any required observation is unknown, else `observed`. The inconsistency takes precedence over unknowns. A `Py_GIL_DISABLED` flag and true GIL state is not inconsistent. No I/O or mutation of inputs. Bound each dictionary to at most 16 entries, reject other container types or larger input. Do not conflate observed status with runtime support or use private probes to change runtime state.

**Cases:** `"0"` must produce false, `"false"` and `2` unknown, float `1.0` unknown, missing flags unknown, JIT available and disabled consistent, JIT unavailable and enabled inconsistent even with unknown fields, free-threaded true/GIL true consistent, synthetic extra secret omitted, invalid probe string rejected, empty dictionaries partial, oversized input rejected. **Hints:** first write a type-aware normalization table; then independently construct the allowlisted output; finally derive status using precedence. **Deliverables:** implementation, at least eight meaningful test cases, one mutated-normalizer test and restore, a small profile from your actual runtime using only selected fields and one simulated optional build clearly labeled I. **Acceptance:** exact schema, tri-state correctness, invalid input handling, no disclosure, independent explanation of why `bool("0")` is wrong, no invented execution evidence. Time bound: 10 seconds per test process.

### Exercise B — native dependency compatibility gate (advanced)

**Objective:** apply Section 10; design a policy for installation evidence rather than guessing from filenames. **Problem:** implement `decide_release(row) -> str` for a single synthetic candidate with exactly six fields: `version_allowed`, `wheel_tag_allowed`, `loader_ok`, `correctness_ok`, `thread_contract_ok`, `resource_budget_ok`. Each value is exact bool or None. Reject malformed or extra keys and non-dictionaries; no actual package installation or native library load. Decision `blocked` if any field is false, `pending` if none is false and at least one is None, `eligible` if all are true. Eligibility is local to the row, not global deployment approval. Explain why the thread contract matters on conventional and free-threaded runtimes. Include an illustrative candidate row for a conventional binary and one for a free-threaded ABI, using fictitious dependency names in your evidence notes only. Document the actual package-tool tag check as a future verification step, not a handwritten tag parser. No network or filesystem scanning.

**Cases:** all true, each individual false, false plus missing evidence, one None, all None, invalid integer `1`, extra key, missing key, wrong type. **Hints:** enforce exact schema before any decision, then evaluate negative evidence before unknown evidence. **Deliverables:** implementation, table-driven tests, two documentary rows with rationale, redacted diagnostic checklist for the actual native dependency installation and correctness gates. **Acceptance:** no promotion on partial or incompatible evidence, no false wheel guarantee, tests fail if false/unknown precedence is reversed. Bound to fixed six fields and a 10-second test limit.

### Exercise C — controlled cross-build benchmark plan and runner (advanced)

**Objective:** apply Sections 3, 9 and 13. Write a fixed-workload script and a parent runner that executes only your explicitly selected trusted installed interpreter (no downloaded binaries, shell interpolation, or untrusted paths). Compare two approved startup modes of one interpreter, then optionally two builds if both are actually available. For `n` in a fixed allowlist `(0, 1, 2000, 4000)`, compute the sum of integers from 0 through n−1 with a loop. Use the closed-form oracle. Warm up 20 calls; run 5 timed samples; report result, raw nanoseconds, median, flags and redacted identity. Each child receives only a fixed local script and allowlisted flags, with a 10-second timeout; no more than four child processes per attempt. If a child returns nonzero, times out, reports malformed output or gives wrong checksum, mark failure and do not include its timing in a performance comparison. Never retry unboundedly or print raw stderr containing paths. Use two alternate order runs if the environment permits. No requirement to use a JIT or compile anything.

**Cases:** n=0 and 1, checksum for n=2000 = 1,999,000; n=4000 = 7,998,000; invalid n, malformed sample list, nonzero exit, synthetic timeout via a mocked supervisor, wrong checksum, unavailable target. **Hints:** separate child workload from supervisor, validate schema before statistics, build the benchmark matrix with evidence status not just timing. **Deliverables:** code, tests of parser/timeout/failure branches, raw samples, summary and limitations; exact flags recorded in private notes. **Acceptance:** bounded execution, independent oracle, no failed row included in comparison, labels distinguish startup experiment from cross-build experiment. Do not claim timing proves causality or general superiority.

### Exercise D — production adoption ADR for a runtime feature (advanced design)

**Objective:** connect all sections with a concrete engineering decision. A hypothetical AI ingestion worker has latency target 30 ms median, p95 target 80 ms, 500 MiB RSS budget, an existing native parser and optional monitoring. The targets are fictional requirements, not measured system facts. Choose a conventional maintained CPython release as baseline, propose separate free-threaded and experimental JIT evaluation rows, plus debug-only diagnostic row. Include compiler/build provenance, version and platform, dependency constraints and lock, ABI, live-state probes, feature maturity, actual versus pending test evidence, thread-safety tests, observability/cleanup, startup and steady-state performance, memory, security support and rollback. Use only synthetic application data. No access to real production or remote attachment. Draft a one-page decision with a matrix; if any required test is pending, do not approve promotion. Specify how you would run an authorized canary and compare outputs before rollout; plan only, not a deployment.

**Cases:** missing wheel, loaded extension re-enables GIL, JIT available but disabled, debug build slower, monitoring missing with tested fallback, required cleanup test fails, untested OS. **Hints:** treat each as a separate evidence axis; define mandatory vs optional features; compare alternatives including unchanged runtime. **Deliverables:** ADR, test matrix with blocked/pending/eligible decisions, rollback triggers, evidence register with actual local observations only. **Acceptance:** no automatic adoption because of a newer version, no fabricated measurements, resource and correctness gates before performance, clear owner and stop criteria, explicit scope of proposed versus verified support.

## 16. Production adoption and troubleshooting

A production runtime is an operational dependency with a lifecycle. Do not treat a feature switch as a deployment strategy. Start with the smallest change that satisfies the requirement. Debug-only builds can be a separate diagnostic lane; a conventional build with a wrapper may be sufficient when monitoring is merely optional. Free-threaded builds need workload-specific concurrency and native library evidence, including the actual GIL state after dependency initialization. JIT-capable builds need supported compiler/platform combinations and latency, warm-up and memory testing, not a blanket assumption of acceleration.

| Symptom | First useful evidence | Next step / stop condition |
|---|---|---|
| Same version, unexpected import failure | Implementation, exact build, OS, ABI, package metadata, loader error class | Check trusted wheel and linked libraries; do not rename wheels or modify search paths blindly |
| Free-threaded executable has GIL on | Build flag, startup policy, live state before/after approved imports | Identify dependency compatibility; don't force GIL off to bypass it |
| JIT toggle has no effect | Release, compiled capability, startup flag/variable, live probe where supported | Check whether isolated mode ignored environment; mark unknown if probe unavailable |
| Debug process slower | `Py_DEBUG`, dev mode, optimizer flags, allocator hooks, test scope | Compare correct matched builds, keep debug as diagnostics |
| No monitoring events | API/event availability, ID ownership, local mask, target code identity, callback cleanup | Run minimal trusted reproduction; do not interpret missing events as zero calls |
| Optional module missing | Build optional dependencies, discovery, import, minimal function test | Use approved binary or rebuild through authorized release engineering; no arbitrary installation |
| Native code works on Linux only | OS, architecture, ABI, linked library versions, exact test | Add explicit OS rows; do not infer portability |
| Memory or latency worsens after runtime change | Matched correctness, cold/warm timings, memory layers, CPU limits | Isolate one factor, collect distribution, revert if budget violated |

Industry examples: a data ingestion team may choose a standard release for wide wheel support and isolate a debug interpreter for an ownership defect; an ML preprocessing team may evaluate a free-threaded build only after native kernels and thread contracts pass; an inference gateway may prefer a mature fallback instrumentation backend when its workload mostly waits on external APIs; a model-serving infrastructure team may benchmark an experimental JIT on long-lived pure Python scheduling paths, not presume it improves GPU kernels. An embedded runtime may lack optional modules or a standard executable path, so its capability contract needs direct target-specific tests. For all cases the application owner must specify support status, operational monitoring, patch cadence and rollback criteria.

A defensible adoption plan is: inventory current runtime; state problem and success metrics; document baseline and candidate maturity; get approved binaries/dependencies; run isolated correctness and safety tests; record live capability; measure performance only for eligible candidates; test deployment and rollback in authorized staging; review capacity and observability; use a bounded canary only with approval; preserve the old known-good image until acceptance. Required failures or missing evidence block promotion. For experimental features, use separate trial budgets and owner; do not make a feature mandatory because of a speculative throughput improvement. This is a general engineering workflow, not permission to deploy anywhere.

## 17. Knowledge assessment and AI-assisted verification

Answer these independently before checking your notes. Justify the scope of each answer with a documentary claim or experiment; if you lack a suitable runtime, label the required evidence U.

1. Distinguish language version, interpreter implementation, native build, startup settings and live state with one example each.
2. Explain why a feature in an accepted PEP may not be available in your executable. Can an experimental feature ship in a stable release?
3. Explain how a debug build differs from `-X dev`, `-O` and allocator debug hooks.
4. Why is `bool(sysconfig.get_config_var(name))` an unsafe normalization rule when a variable is missing or a string?
5. Explain why a virtual environment cannot generally make the GIL optional in a conventional binary.
6. Can a free-threaded build have a live GIL? Give two conditions that matter.
7. Distinguish per-interpreter GIL support and free threading. Does either eliminate application locks?
8. Distinguish JIT available, enabled and active. What does a missing `sys._jit` on 3.13 establish?
9. Explain why PGO/LTO, adaptive specialization and a JIT are distinct optimizations.
10. How can a build include multiple allocator choices? Why does a build flag not establish active allocator behavior for native code?
11. Explain API vs ABI and the limits of a compatible wheel tag.
12. Why is ordinary `abi3` not a sufficient claim of 3.13t compatibility? What changes in 3.15?
13. Why might a native standard-library module be absent even though the interpreter starts successfully?
14. Compare the monitoring lifecycle in 3.13 and 3.14. Why does a wrapper not provide arbitrary instruction events?
15. Why does the presence of a remote debugging interface not authorize or guarantee an attachment?
16. Given a baseline median of 8 ms and a candidate of 10 ms, calculate relative latency change and speedup. Describe the scope of those results.
17. Design a target matrix with one actually tested conventional row and two untested optional rows. Which evidence gates are mandatory for promotion?
18. Explain why a faster benchmark with an incorrect checksum or a skipped required test cannot justify adoption.

**AI-assisted coding discipline.** First design the profile or gate and its test oracle without AI. If an agent supplies a patch, examine the actual diff for hidden use of private APIs, unbounded subprocesses, incorrect `bool` coercion, swallowed import errors, weakened tests or logging of full environments. Verify any suggested build flags against the exact release. Do not run an agent's unreviewed shell or installation commands, allow it to access unrelated processes, or disclose real credentials. Require the same correctness tests on unchanged and revised code; add one independent holdout before the agent sees it. Compare source claims with actual outputs; test removal or fabricated logs invalidate the evidence. Explain the implementation and reproduce the key result without AI. Record which portions were assisted, which you wrote independently, and limitations. Do not use an AI-generated explanation as a substitute for a test result.

## 18. Completion evidence and mastery gate

Use this proposed lesson-specific gate. It is an educational rubric, not a replacement for shared module completion standards. Record evidence in your own notes with dates and exact target identity; never mark a competency passed merely because a file was delivered. Score each criterion 0 = missing/incorrect, 1 = guided or incomplete, 2 = independently reproduced and explained. Mandatory core criteria must individually reach 2; no averaging can compensate for a failed safety or evidence requirement. Optional targets unavailable locally remain U, not passed or failed; require actual execution if your deployment decision depends on them.

| Criterion | Required evidence | Learner status |
|---|---|---|
| Maturity and evidence classification | Correct classification of proposal, release, build, enabled and tested claims | Not assessed |
| Build profile | Actual allowlisted report, unknown handling and explanation | Not assessed |
| Runtime config | Compare same executable modes and distinguish build changes | Not assessed |
| ABI and dependency gates | Explain version/ABI/platform/load/functional checks | Not assessed |
| Capability fallback | Guided lab plus independent exercise A or equivalent; missing/conflict paths tested | Not assessed |
| Cleanup and privacy | Owned tool release, exception cleanup, bounded report, no leaked payload | Not assessed |
| Performance methodology | Independent oracle, raw sample record and scoped interpretation | Not assessed |
| Compatibility decision | Exercise B/C/D evidence with mandatory/pending gates and rollback | Not assessed |
| Independent defense | Answer 18 questions, reproduce key invariant and mutation without AI | Not assessed |

**Evidence packet:** (1) redacted build/profile report and version-specific matrix; (2) actual outputs from supported demonstrations and explicit skips; (3) guided lab code, test log and mutation restore result; (4) independent exercise implementations/tests and ADR; (5) raw benchmark samples and calculation; (6) safety and cleanup checklist; (7) limitations and remediation steps. For optional builds not available, explain the documentary support and the planned test without inventing results. Require a fresh independent retest after any failure. A mandatory security/evidence-integrity failure (e.g. reporting an unrun test as passed or exposing secrets) vetoes completion until corrected. Do not use unsupported optional features in required code without a tested fallback and an explicit unsupported path.

Before proceeding to the integrated project, defend the differences among release maturity, build support and runtime enablement, and show that your application produces correct outputs with its supported instrumentation and fallback. The next scheduled curriculum file is `Projects/01-bytecode-and-runtime-profiling-lab.md`; it is not part of this lesson and should not be started until the prerequisite learning checks are satisfied.
