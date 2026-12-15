# Runtime Environment Inspection with `sys`, `os`, `platform` and `sysconfig`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC02-Import-System-and-Runtime-Introspection/`  
**File:** `08-sys-os-and-runtime-introspection.md`  
**Schedule:** Category 33/44 · Module 06/17  
**Baseline:** CPython 3.13; standard library only; optional comparisons with other actual interpreters.  
**Depth:** Core runtime diagnostic skill, with selected implementation-aware extensions.  
**Study plan:** Approximately 4–6 hours including guided practice, plus independent exercises and prerequisite remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a model inference service starts successfully on your laptop but fails in a deployment container. Both engineers say they are using Python 3.13. One process has a different interpreter executable, another imports a different package, a third is constrained to fewer CPUs, and the deployment may have a different ABI. Merely knowing the Python version cannot identify these differences. Runtime introspection is the engineering practice of collecting evidence from the environment in which the software is actually running, then comparing that evidence with the application's requirements.

This lesson connects compilation, interpreter execution and the import system to the operating environment that hosts the interpreter. It provides the environment-recording method needed for the remaining allocator, GIL, monitoring and optional-build lessons and the module's runtime profiling project. You are not building a system inventory agent or a security scanner. You are learning to answer bounded questions about a running Python process.

### 1.1 Prerequisite check

| Prior knowledge | Quick diagnostic | Remediation owner |
|---|---|---|
| OS processes, threads, files and terminal | Explain why a shell and its Python child have different PIDs. | Computer Fundamentals, OS/process and Linux lessons |
| Functions, dictionaries, exceptions | Return a dictionary with `None` for unavailable data; handle a specific exception. | Modules 04 and 06 |
| Paths, text and CLI | Read a UTF-8 local file and distinguish stdout from stderr. | Module 07 |
| Imports and environments | Explain what `python -m pip` selects and what `sys.path` does. | Modules 08, 22 and 27.04 |
| Configuration and security | Explain why a support ticket should not contain a raw environment dump. | Modules 17–18 |
| Tests and compatibility matrices | Write a negative test and distinguish supported from tested. | Modules 09, 20 and 24.05 |
| Performance and interpreter mechanisms | Distinguish host CPU capacity, thread scheduling and Python instruction execution. | Modules 19, 21 and 27.01–03/07 |

If any answer is unclear, revisit the named lesson and perform its exercise before continuing. You do not need C programming or kernel development. You do need to be able to explain a small program without assistance.

### 1.2 Outcomes

After completing the lesson, you should independently be able to:

- Explain the boundaries among Python language, interpreter implementation, version, executable, installation, virtual environment, build configuration, OS and live capabilities.
- Use `sys` to inspect interpreter identity, arguments, flags, prefixes, search paths, recursion limits and streams without accidentally changing runtime state.
- Use `os` to inspect selected configuration, process identity, CPU observations and local filesystem metadata; handle unavailable APIs.
- Use `platform` and `sysconfig` to interpret architecture, installation schemes and selected build variables without treating them as compatibility proofs.
- Distinguish a feature that is missing, disabled, unknown, available or actually exercised. Explain why the GIL build flag differs from live GIL state.
- Construct a small JSON runtime support report with a stable schema, a narrow disclosure contract and meaningful negative tests.
- Diagnose a wrong interpreter, missing package, shadowed module, worker-count discrepancy or optional-build mismatch using evidence instead of random environment changes.

## 2. The layers of a running Python program

Think of a runtime as a collection of related but different facts. Python is the language and its observable semantics. CPython is one implementation. A release such as 3.13.5 identifies a release of the software, not the complete environment. A build is a compiled/configured executable plus its associated libraries. A process is a running instance of an executable with a current state. A virtual environment is an installation context that can select packages without changing the underlying language implementation.

```text
Application source and dependencies
    |
    v
Python language semantics
    |
    v
Interpreter family and release (e.g. CPython 3.13.x)
    |
    v
Specific binary/build (debug, ABI, optional GIL configuration, etc.)
    |
    v
Startup configuration (executable, CLI flags, prefixes, import paths)
    |
    v
Live process / interpreter (loaded modules, GIL state, streams, limits)
    |
    v
Operating system and execution environment (paths, affinity, container policy)
    |
    v
Hardware or virtual hardware (CPU architecture, logical processors, memory)
```

The arrows indicate dependencies and abstraction, not an immutable stack of one-to-one objects. One executable can be launched many times. One OS process can contain more than one interpreter on supported implementations; interpreter-specific facts are not always process-global. Processes may see virtualized hardware or namespaced resources. A virtual environment is not a virtual machine, security sandbox or container.

### 2.1 Which question belongs to which tool?

| Question | Primary API | What the answer does not establish |
|---|---|---|
| Which interpreter family and version is running? | `sys.implementation`, `sys.version_info` | Which dependencies are installed or tested |
| Which executable did the process report? | `sys.executable` | Cryptographic integrity or provenance |
| Which installation context is selected? | `sys.prefix`, `sys.base_prefix` | Complete dependency isolation or security |
| Which search paths are in effect? | `sys.path` | That a particular package is safe to import |
| Which OS interface is selected? | `os.name`, `sys.platform` | All available syscalls or permissions |
| Which machine type is reported? | `platform.machine()` | CPU instruction extensions, GPU compatibility or process bitness |
| Which build options were recorded? | `sysconfig.get_config_var()` | That a feature is enabled now |
| Is the GIL enabled now? | Guarded CPython `sys._is_gil_enabled()` | Thread safety or parallel speedup |
| Which processors can be used? | `os.process_cpu_count()` where supported | CPU-time quota, throughput or optimal worker count |
| Does a distribution have installed metadata? | `importlib.metadata.version()` | Successful import, native-library loading or behavioral compatibility |

### 2.2 Evidence states

Use a structured state instead of interpreting missing data as `False` or zero. A probe can be `observed` with a value, `unavailable` because an API is missing, `unknown` because the API cannot determine the answer, or `error` because an expected probe fails. An API returning `False` successfully is evidence, not a failed probe. For a JIT, availability, enablement and actual activation are separate questions. For a deployment policy, distinguish documented support, observed environment, test passed, test failed and not tested. An observed capability is not an execution test for the workload that depends on it.

Example: a CPython 3.13 build may support free threading while the running interpreter has the GIL enabled. A program must not infer runtime behavior from a version comparison or build flag alone. Conversely, the absence of `sys._jit` on 3.13 does not establish that the build lacks all JIT support.

## 3. Safe and reproducible laboratory setup

Use a fresh interpreter process in an empty, personally controlled folder with trusted files. Do not run examples in a service, notebook kernel with unknown state, or shared production terminal. No external packages, downloads, administrator privileges or network calls are required. All files used in the demonstrations are temporary or synthetic. Never name a local script `sys.py`, `os.py`, `platform.py`, `sysconfig.py`, `json.py` or `importlib.py`.

Select the interpreter explicitly. In the following commands `python` means the trusted interpreter you selected. On Windows, `py -3.13` may be used if the launcher is installed; on Linux/macOS an installed `python3.13` is another possibility. Do not assume any command exists just because it appears here. Use the local interpreter version that you can actually run. For production work, select a maintained patch release under the application's tested version policy, not the old patch used in this laboratory evidence.

```shell
python --version
python -I -B demo.py
python -I -S -B demo.py
```

`-I` isolates Python's startup from user site-packages, unsafe initial path insertion and `PYTHON*` environment configuration; it does not prevent the application from reading its environment or stop every system site customization. `-S` suppresses automatic `site` initialization (and may change installed-package visibility and, before 3.14, prefix behavior). `-B` prevents writing bytecode caches on import; it does not prohibit reading caches. Use flags intentionally and record them. They are diagnostic controls, not security boundaries. A local script that imports another lab file should be run normally from the trusted lab directory, or as a properly installed module; `-I` deliberately removes the script directory from ordinary import search.

### 3.1 Disclosure rules

There are two audiences: local private diagnosis and a report that can be shared after review. Local values may include executable paths, project directories, process identifiers, arguments, hostname, system build details, dependency versions, and environment entries. These are not automatically safe just because they are not passwords. Some identify a developer, customer, mount, internal network or software vulnerability. Do not paste raw `sys.argv`, `sys.orig_argv`, `sys.path`, `os.environ`, `platform.uname()`, `sysconfig.get_config_vars()` or tracebacks into a support ticket. A denylist of keys containing `TOKEN` or `PASSWORD` misses secrets under innocuous names. Prefer collecting a small fixed allowlist of necessary fields and deriving nonsecret categories or counts. Do not serialize arbitrary objects with `default=str` to bypass your schema.

For the examples below, each Python demonstration is standalone unless specifically described as the integrated lab. Predict the output, type the code in a separate file, run it, compare and record an actual observation. The shown evidence is from one CPython 3.13.5 Linux x86-64 environment; your own values can differ. The code blocks are small and do not collect real credentials. Do not replace the synthetic strings with real secrets. If an optional feature or platform cannot be tested, record it as unverified rather than pretending to reproduce it.

## 4. Interpreter identity and version reasoning (`sys`, `platform`)

`sys` exposes interpreter-managed state and operations. It is not the operating system itself. Many of its attributes are populated during initialization, before application code executes; some, such as search paths and streams, can subsequently be changed. The `platform` module offers a higher-level view of the runtime and environment, often combining OS and interpreter information.

| API | Return type / interpretation |
|---|---|
| `sys.version` | Human-oriented interpreter version/build string; do not parse it to compare releases. |
| `sys.version_info` | Tuple-like major, minor, micro, releaselevel, serial fields; prefer named fields or numeric slices. |
| `sys.implementation.name` | Implementation identifier, e.g. `cpython` or `pypy`. |
| `sys.implementation.version` | Implementation's own version; not necessarily the language version on every implementation. |
| `sys.implementation.cache_tag` | Import cache identifier or `None`; not a wheel compatibility tag. |
| `platform.python_version()` | Human-readable language version string. |
| `platform.python_implementation()` | Display name of implementation. |
| `sys.executable` | Usually interpreter path; can be empty or `None` in environments where it cannot be determined. |

A version string is for display. Lexicographic string comparison would place `"3.9"` above `"3.13"` because the character `9` comes after `1`. Compare integers instead: `(3, 9) < (3, 13)`. A minimum-release comparison alone does not exclude a prerelease, guarantee a dependency is compatible or guarantee a specific implementation. If stable releases are a policy requirement, check `releaselevel == "final"` explicitly.

### D01 — Observe interpreter identity

```python
import platform
import sys

v = sys.version_info
print("language:", (v.major, v.minor, v.micro), v.releaselevel)
print("implementation:", sys.implementation.name)
print("implementation display:", platform.python_implementation())
print("display version:", platform.python_version())
print("executable reported:", bool(sys.executable))
print("cache tag present:", sys.implementation.cache_tag is not None)
assert (3, 9) < (3, 13)
assert v[:2] == (v.major, v.minor)
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
language: (3, 13, 5) final
implementation: cpython
implementation display: CPython
display version: 3.13.5
executable reported: True
cache tag present: True
```

Walkthrough: the version tuple identifies the language compatibility level; the implementation name classifies the engine; the cache tag describes import-cache naming. The boolean avoids exposing an executable location. The final two checks are portable reasoning checks, not assertions that your computer uses the same version as the teaching environment. Do not compare the full `sys.version` string, which may include compiler and build-date data. If you need to diagnose the exact executable locally, inspect `sys.executable` in a private context and avoid publishing the path. A symlink may be intentionally used for a venv; resolving it to a base binary does not prove which environment its invocation selects.

## 5. Startup state, command-line arguments and flags

Before your program begins, CPython interprets launcher options and initializes its environment. `sys.argv` contains the program arguments (element zero describes how the program was invoked). `sys.orig_argv` on Python 3.10+ contains the interpreter's original argument list, including options that were consumed before execution. For a `-c` invocation, `sys.argv[0]` is `"-c"`; for a script it is typically its filename; interactive and embedded cases differ. The list may be modified by application code. Treat argument values as untrusted input at your application's boundary and avoid secrets on command lines: other OS facilities can expose them even if your report does not.

`sys.flags` provides read-only named startup attributes. Read them by name, because the set of fields evolves. `sys._xoptions` contains additional `-X` options (CPython-specific details; do not dump arbitrary values). Some runtime settings can be modified later, so a startup flag does not prove the current state. Examples:

| Attribute | Meaning in CPython 3.13 |
|---|---|
| `flags.optimize` | `0`, `1`, `2` correspond to usual execution, `-O`, `-OO`; assertions may be removed, and `-OO` additionally discards docstrings. |
| `flags.isolated` | Whether `-I` is in force. |
| `flags.ignore_environment` | Python-specific startup environment ignored (`-E`, implied by `-I`). |
| `flags.no_site` | Whether automatic `site` initialization is disabled. |
| `flags.no_user_site` | User site-packages not added. |
| `flags.safe_path` | Suppress potentially unsafe initial search-path entry (`-P`, implied by `-I`). |
| `flags.dont_write_bytecode` | Startup option for avoiding bytecode cache writes; live `sys.dont_write_bytecode` can change. |
| `flags.utf8_mode` | Interpreter UTF-8 mode, not a declaration that every file is UTF-8. |
| `flags.dev_mode` | Python development-mode checks (not the same as a debug build). |

A debug build (`Py_DEBUG`) is an interpreter build characteristic, whereas `-X dev` enables additional checks in a runtime. `-O` is not a native optimizing compiler flag or guarantee of performance improvement. Assertions are for internal invariants and tests, never your only runtime security or input-validation checks.

### D02 — Compare startup configurations with child processes

```python
import json
import subprocess
import sys

source = (
    "import json,sys; print(json.dumps({"
    "'args': len(sys.argv)-1, 'original_longer': "
    "len(sys.orig_argv)>len(sys.argv), 'opt': sys.flags.optimize, "
    "'isolated': sys.flags.isolated, 'no_site': sys.flags.no_site, "
    "'debug_constant': __debug__}))"
)
if not sys.executable:
    print("skipped: executable unavailable")
else:
    for options in ([], ["-I", "-S", "-O"]):
        command = [sys.executable, *options, "-B", "-c", source, "sample"]
        result = subprocess.run(command, capture_output=True, text=True,
                                timeout=10, check=True)
        row = json.loads(result.stdout)
        assert row["args"] == 1 and row["original_longer"]
        if "-O" in options:
            assert row["opt"] == 1 and not row["debug_constant"]
        print(row)
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
{'args': 1, 'original_longer': True, 'opt': 0, 'isolated': 0, 'no_site': 0, 'debug_constant': True}
{'args': 1, 'original_longer': True, 'opt': 1, 'isolated': 1, 'no_site': 1, 'debug_constant': False}
```

This launches only the same trusted interpreter with a fixed short program and dummy argument; no shell is involved. A timeout bounds each child. A child may inherit startup variables in the normal row, so run this in a known environment without custom Python startup hooks and inspect discrepancies rather than claiming the normal row must always be identical. In particular, `PYTHONOPTIMIZE` can change the normal row. `-I` ignores such Python-specific configuration but the child's OS environment still exists. `subprocess.run` waits, captures and reaps the child; timeout and nonzero exit are real failures. Never log `CalledProcessError.cmd`, captured output or exception details indiscriminately in a real service, because they can contain sensitive argument values.

## 6. Installation prefixes, virtual environments and search paths

`sys.prefix` identifies the active installation prefix for platform-independent components; `sys.exec_prefix` is the corresponding platform-dependent installation prefix. `sys.base_prefix` and `sys.base_exec_prefix` refer to the base interpreter installation. They frequently match each other on a simple installation, but this is not required. A normal `venv` changes the active prefixes relative to the base. Activation modifies shell state (usually PATH) to make the environment's interpreter convenient to launch; you can run its executable directly without activation. `VIRTUAL_ENV` is therefore not an authoritative test of the interpreter that is actually running.

```text
Shell command resolution -> selected executable -> Python path initialization
                                                   |
                                               base prefixes
                                                   |
                                      venv configuration / site setup
                                                   |
                                     active prefixes + module search paths
```

CPython version distinction: in 3.13 and earlier relevant releases, normal `venv` prefix adjustment occurs in `site` initialization; launching with `-S` may cause the active prefix to match the base prefix even though the executable belongs to the venv. In 3.14, this adjustment moved to path initialization, so those prefixes identify the venv even when site initialization is disabled. This does not mean site-packages are automatically added under `-S`. Label the result as a prefix-difference observation, not a universal `is_venv` detector for all environment managers, embeddings and startup modes.

`sys.path` is the current top-level module search path used by the path-based machinery introduced in 27.04. It can include script directory, current-directory entry (`""` in appropriate invocation modes), stdlib directories, site-packages, zip archives or configured custom paths. Other finders may participate ahead of path-based lookup. `PYTHONPATH` may contribute entries unless ignored by startup options. Do not blindly add directories to fix an import; first reproduce under the intended executable and inspect the resolved module origin. A count of paths in a shareable report is only a hint: two paths lists with equal length can be entirely different.

### D03 — Real disposable virtual-environment comparison

```python
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import venv

if not sys.executable:
    print("skipped: executable unavailable")
else:
    with tempfile.TemporaryDirectory() as root:
        target = Path(root) / "sandbox_env"
        venv.EnvBuilder(with_pip=False).create(target)
        exe = target / ("Scripts/python.exe" if os.name == "nt" else "bin/python")
        probe = ("import json,sys; print(json.dumps({"
                 "'prefix_differs':sys.prefix!=sys.base_prefix,"
                 "'exec_prefix_differs':sys.exec_prefix!=sys.base_exec_prefix,"
                 "'site_disabled':bool(sys.flags.no_site)}))")
        for args in (["-I"], ["-I", "-S"]):
            child = subprocess.run([str(exe), *args, "-B", "-c", probe],
                                   capture_output=True, text=True, check=True,
                                   timeout=15)
            row = json.loads(child.stdout)
            print(row)
            if "-S" not in args:
                assert row["prefix_differs"]
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
{'prefix_differs': True, 'exec_prefix_differs': True, 'site_disabled': False}
{'prefix_differs': False, 'exec_prefix_differs': False, 'site_disabled': True}
```

This exercise creates an actual local venv without installing pip or other packages. It uses an owned temporary directory, so no existing project environment is changed. The builder depends on the platform and installed Python; on unsupported or incomplete installations, record the failure and stop this exercise rather than installing unknown tools. The child invocations are bounded; environment creation itself performs local filesystem work and may take longer on a slow filesystem. Never reuse a production venv as the disposable target. On a normal 3.13 venv, the second row may show equal prefixes; on a normal 3.14 venv it should preserve the prefix distinction. Compare on actual interpreters instead of changing version fields to simulate the change.

### 6.1 Interpreter and package mismatch workflow

For local private diagnosis, first identify which command the shell resolves (`command -v python` on POSIX shells or `where.exe python` on Windows). Then inspect the running interpreter (`sys.executable`) in a trusted terminal. Shell aliases, wrappers and symlinks can make the shell result and interpreter path differ without an error. Next run `python -m pip --version` and, if necessary, `python -m pip show <known-distribution>` with the selected interpreter and review output locally; these commands require pip to be installed and may show paths. Never fix the mismatch by installing packages into a system Python indiscriminately. Select the proper venv or rebuild the declared environment from trusted dependencies. Finally, execute the relevant application tests with the same launcher as the failing process.

## 7. Environment variables and configuration boundaries (`os`)

The OS provides each process with environment entries as key/value strings (the precise model varies by OS). Child processes normally inherit a copy of their parent's environment unless given a different mapping. `os.environ` is a mapping of environment strings exposed to Python; in CPython it is captured when `os` is imported, usually during startup. Changes through the mapping update the process environment. External changes through C APIs do not necessarily update the Python mapping in 3.13. `os.getenv(key, default=None)` reads through this mapping; it returns a string for a present value or the default for an absent key. `os.environb` and `os.getenvb` are optional bytes interfaces where `os.supports_bytes_environ` is true. Windows normalizes environment keys to uppercase. Do not depend on case distinctions across platforms.

A variable that exists but contains an empty string is not the same as a missing variable. A config value of `"0"` is truthy as a string; parsing it as a boolean using `bool(value)` is incorrect. `-E` and `-I` only influence interpreter startup use of Python-specific environment entries, not ordinary calls to `os.getenv()`. Many Python settings are read once at startup, so changing `os.environ` does not retroactively set every runtime flag. To compare startup behavior, run a fresh process with explicit options.

### D04 — Validate a synthetic configuration without leaking it

```python
import os
from unittest.mock import patch


def parse_mode(value):
    if value is None:
        return "unset"
    if value not in {"test", "dev"}:
        return "invalid"
    return value


# Fixed synthetic key and values only. Restoration happens even on error.
with patch.dict(os.environ, {"RUNTIME_LAB_MODE": "test"}):
    assert parse_mode(os.getenv("RUNTIME_LAB_MODE")) == "test"
    print("recognized mode:", True)
with patch.dict(os.environ, {"RUNTIME_LAB_MODE": ""}):
    assert parse_mode(os.getenv("RUNTIME_LAB_MODE")) == "invalid"
    print("empty value rejected:", True)
assert parse_mode(None) == "unset"
assert parse_mode("private-example-value") == "invalid"
print("missing and invalid values distinguished:", True)
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
recognized mode: True
empty value rejected: True
missing and invalid values distinguished: True
```

`patch.dict` changes the process-global mapping temporarily and restores it; run this in a fresh single-threaded laboratory process. It is not a suitable way to isolate concurrent requests. The report prints only permitted derived facts, not the input strings. For real services prefer an explicit configuration object passed to functions, validate it at startup, and record its schema version instead of arbitrary values. Never use a complete environment dump as a debugging shortcut. Treat a URL, path or numeric-looking setting as potentially sensitive too; it may carry credentials or internal identifiers.

## 8. Standard streams and recursion limits (`sys`)

`sys.stdin`, `sys.stdout` and `sys.stderr` are Python-level stream objects, usually text streams connected to OS standard handles at startup. A text stream interprets bytes using an encoding and error policy. In a pipe or service, its buffering and terminal behavior may differ from an interactive terminal. A stream may be replaced with a file-like object (e.g. `io.StringIO`) or may even be `None` in some embedding/GUI contexts. Do not assume every stream exposes `.buffer`, `.fileno()`, `.encoding` or `.isatty()`. A redirected stream's encoding may be unavailable. `sys.__stdout__` and corresponding original streams are not guaranteed to be usable; do not bypass a caller's intentional redirection. For data-producing CLI tools, keep JSON on stdout and concise diagnostics on stderr; a log prefix on stdout can break a downstream JSON parser.

`sys.getrecursionlimit()` returns the interpreter's recursion-depth limit, not the measured native stack size, remaining depth or guarantee that exactly that many function calls can succeed. The limit protects the interpreter from excessive recursion; available headroom depends on current call context and implementation. `sys.setrecursionlimit(n)` changes the limit and can raise `RecursionError` when too low; raising it dangerously high may crash the process. Inspect the limit; don't change it as a response to arbitrary recursion failures. Fix missing base cases or use iterative traversal when appropriate. The frame and stack lesson (27.03) owns deeper execution details.

### D05 — Inspect a replaced stream and the current recursion limit

```python
import contextlib
import io
import sys


def stream_info(stream):
    if stream is None:
        return {"present": False, "encoding_known": False}
    return {"present": True,
            "encoding_known": getattr(stream, "encoding", None) is not None}


buffer = io.StringIO()
original = sys.stdout
with contextlib.redirect_stdout(buffer):
    assert sys.stdout is buffer
    info = stream_info(sys.stdout)
    print("local message")
assert sys.stdout is original
assert buffer.getvalue() == "local message\n"
assert stream_info(None)["present"] is False
print("replacement:", info)
print("restored:", sys.stdout is original)
print("recursion limit positive:", sys.getrecursionlimit() > 0)
buffer.close()
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
replacement: {'present': True, 'encoding_known': False}
restored: True
recursion limit positive: True
```

This deliberately redirects process-global stdout for a bounded operation in a single-threaded example. It neither reads stdin (which could block or consume data) nor changes recursion settings. `StringIO` has no underlying byte buffer or OS file descriptor; programs should accept text streams through explicit interfaces instead of assuming terminal handles. In concurrent application code, pass a stream explicitly rather than globally redirecting. If your diagnostic tool cannot write stdout, use a suitable application output interface or return a structured object to the caller; do not silently declare successful delivery.

## 9. Process identity, OS interfaces and CPU observations

`os` provides Python access to OS services. Many operations call native APIs or wrappers in the interpreter. `os.getpid()` returns the current process ID; `os.getppid()` returns a parent ID where supported. PIDs may be reused after process exit, differ between PID namespaces, and do not uniquely identify an interpreter inside a process. A parent can exit or change; don't rely on a parent ID as proof of authorization. Use only the PID of your own controlled process in this lesson; remote attachment belongs to 27.09. There is no reason to publish PID values in a general runtime report.

`os.name` identifies a broad OS interface (often `posix` or `nt`); `sys.platform` gives a more specific platform identifier (e.g. `linux`, `darwin`, `win32`; the Windows identifier does not imply 32-bit Python). `platform.system()` returns a display-oriented system name or an empty string when unavailable. `platform.release()` returns OS release information, not Python version or distribution release necessarily. `platform.node()` and `platform.uname()` may disclose host identifiers, so do not include them in a shareable report. On POSIX-like platforms, `os.uname()` exposes additional fields; guard it on other systems and don't dump it. On mobile or WebAssembly, process functions may be absent, emulated or restricted.

### 9.1 CPU capacity is not a worker policy

`os.cpu_count()` reports the number of logical CPUs in the system, or `None`. Logical processors are not necessarily physical cores. `os.process_cpu_count()` was introduced in 3.13; it reports logical CPUs usable by the calling thread of the current process, or `None`. On systems with affinity support, `os.sched_getaffinity(0)` reports the calling thread's allowed CPU set. Availability and permission vary; avoid exposing the actual CPU IDs. Python 3.13 added `-X cpu_count=N` and `PYTHON_CPU_COUNT` overrides that can make both count APIs return the configured number. Consequently, a returned count is an observation under the current configuration, not a proof of hardware capacity. The affinity API is a separate observation, not a CPU-time quota detector.

A Linux cgroup may allow affinity to 8 logical CPUs while limiting CPU time to the equivalent of 2 CPUs. That fractional/time-based capacity does not mean only two physical cores exist. Do not assume `os.process_cpu_count()` captures container CPU quotas. A worker-pool decision also depends on memory, latency SLOs, native library thread pools, task type, the interpreter's GIL state and workload measurements. Linux cgroup inspection, OS scheduling policy and orchestration resource management are later systems/DevOps topics, not requirements to read arbitrary host files here.

### D06 — CPU observations and a controlled override

```python
import json
import os
import subprocess
import sys


def positive_or_unknown(value):
    return value if type(value) is int and value > 0 else None


process_count = getattr(os, "process_cpu_count", None)
print("system count:", positive_or_unknown(os.cpu_count()))
print("process count:", positive_or_unknown(process_count())
      if callable(process_count) else None)
affinity = getattr(os, "sched_getaffinity", None)
try:
    count = len(affinity(0)) if callable(affinity) else None
except OSError:
    count = None
print("affinity count:", count)
print("local PID available:", callable(getattr(os, "getpid", None)))
if callable(getattr(os, "getpid", None)):
    assert type(os.getpid()) is int
if sys.executable and sys.implementation.name == "cpython" and sys.version_info[:2] == (3, 13):
    code = "import os,json; print(json.dumps([os.cpu_count(),os.process_cpu_count()]))"
    result = subprocess.run([sys.executable, "-I", "-S", "-B", "-X", "cpu_count=2",
                             "-c", code], capture_output=True, text=True,
                            timeout=10, check=True)
    overridden = json.loads(result.stdout)
    assert overridden == [2, 2]
    print("override:", overridden)
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
system count: 5
process count: 5
affinity count: 5
local PID available: True
override: [2, 2]
```

The child changes a Python startup setting, not OS CPU affinity or hardware. It does not change the parent process's configuration. Notice that even a count of 2 in the child is not an allocation guarantee. If the affinity probe is unsupported or raises `OSError`, keep the unknown result; do not substitute zero. A known nonzero CPU count does not identify the number of simultaneously runnable Python CPU-bound threads. Read the GIL lesson next when you need deeper interpretation.

## 10. Architecture, paths and filesystem observations

### 10.1 Machine identity versus process representation

`platform.machine()` provides a reported machine type, such as `x86_64`, `AMD64` or `arm64`. Values and casing depend on environment. Emulation, translated execution, universal binaries and containers can complicate interpretation. `struct.calcsize("P") * 8` reports the size in bits of a native pointer in the current interpreter process. `sys.maxsize` is the maximum value supported by the interpreter's `Py_ssize_t`-like size/index representation on CPython; it does not limit arbitrary Python integer values. `sys.byteorder` tells the native byte order. An architecture name alone does not prove pointer width, ABI, instruction extensions or accelerator availability.

The `platform.architecture()` helper inspects executable architecture and may invoke the platform's `file` command. It is not needed for the shareable report, especially when pointer width suffices. Its result can be affected by universal binaries and fallback heuristics. `platform.processor()` can be empty; don't treat it as a portable CPU-feature detector.

Worked example: if a pointer is 8 bytes, it is 64 bits (8 × 8). A typical signed 64-bit index has maximum `2**63 - 1 = 9223372036854775807`. That is not a guarantee of maximum allocatable memory. A program cannot infer how many 8-byte references fit in RAM from that maximum alone: object headers, allocator overhead, memory limits and physical availability matter.

### 10.2 Path APIs and failure semantics

`os.getcwd()` returns the current working directory as a string, while `Path.cwd()` produces a path object. Relative paths are interpreted with respect to the current working directory unless explicitly anchored. `os.path` dispatches platform-appropriate path behavior; prefer `pathlib.Path` for readable filesystem code. `os.sep`, `os.pathsep` and `os.linesep` reflect local conventions; do not hardcode separators or assume every file uses the OS default newline. `os.fspath(path)` converts a path-like object to its string or bytes representation. `sys.getfilesystemencoding()` and `sys.getfilesystemencodeerrors()` describe filesystem name conversion; these are not the file's content encoding. Use explicit `encoding="utf-8"` when reading a UTF-8 data contract.

`os.stat(path)` returns filesystem metadata (size, mode and timestamps among other fields). It normally follows symlinks; `os.lstat()` or supported `follow_symlinks=False` options can inspect the link itself. A result from `exists()` or `stat()` is only a snapshot: files and permissions can change before an actual open. `os.access()` is not an authorization guarantee; perform the intended operation and handle errors. Do not probe unrelated locations or check whole directory trees recursively as part of a runtime report. `Path.resolve()` resolves symlinks and normalizes paths; it is not alone a safe authorization check in an adversarial mutable filesystem.

### D07 — Inspect a controlled file and process representation

```python
import os
from pathlib import Path
import platform
import struct
import sys
import tempfile

print("system:", platform.system(), "machine:", platform.machine())
print("pointer bits:", struct.calcsize("P") * 8)
print("byte order:", sys.byteorder)
with tempfile.TemporaryDirectory() as folder:
    path = Path(folder) / "fixture.txt"
    text = "café\n"
    path.write_bytes(text.encode("utf-8"))
    assert path.read_text(encoding="utf-8") == text
    metadata = os.stat(os.fspath(path))
    print("characters:", len(text), "bytes:", metadata.st_size)
    assert metadata.st_size == len(text.encode("utf-8")) == 6
    try:
        (Path(folder) / "missing.txt").stat()
    except FileNotFoundError:
        print("missing file classified")
    else:
        raise AssertionError("missing fixture unexpectedly exists")
print("fixture cleaned:", not path.exists())
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
system: Linux machine: x86_64
pointer bits: 64
byte order: little
characters: 5 bytes: 6
missing file classified
fixture cleaned: True
```

The five characters (`c`, `a`, `f`, `é`, newline) encode to six UTF-8 bytes because `é` takes two bytes in UTF-8. The example writes bytes explicitly to keep newline and encoding behavior deterministic. It inspects only an owned fixture and omits directory names, usernames, timestamps and permission identities from its output. `stat` can raise `PermissionError`, `FileNotFoundError`, or another `OSError` depending on the failure; handle the expected failure precisely. Never change permissions merely to make a diagnostic pass.

## 11. Build configuration, ABI and dependency metadata

`sysconfig` reports installation and build configuration. A CPython installation includes configuration values generated during its build/install process; the exact keys and representation can differ by operating system, distribution, implementation and patch release. Use `get_config_var(name)` for a specific key; it returns the configured value or `None` if absent. `get_config_vars(*names)` retrieves selected values in order. Calling it without arguments gives the whole mapping, which can contain internal paths, compiler commands and other sensitive information. Do not publish it. `get_path(name, scheme=...)` selects a path in an installation scheme, while `get_paths()` gives multiple paths. Neither determines the entire live module search path or guarantees that a particular package is installed.

| Example key | Meaning when available | Important limit |
|---|---|---|
| `Py_DEBUG` | CPython debug-build configuration | Not `sys.flags.debug` or development mode |
| `Py_GIL_DISABLED` | Free-threaded build support if set to 1 | Not live GIL state |
| `WITH_PYMALLOC` | Pymalloc build configuration | Not proof of allocator active for every allocation |
| `SOABI` | Build's extension ABI identifier on relevant platforms | Not the full wheel tag matrix |
| `EXT_SUFFIX` | Extension-module filename suffix for the build | Does not certify that a native library loads |

ABI means application binary interface: the binary-level agreement between compiled components, such as compatible calling conventions, symbols and layouts. Native extension compatibility depends on implementation, ABI, OS, architecture and dependencies, among other constraints. A stable ABI extension may support more than one CPython version; don't reverse-engineer wheel support by matching a substring of `SOABI`. Module 22 owns wheel tags, packaging and build/distribution engineering; Module 24.05 owns the full compatibility matrix. Here we record limited evidence for those investigations.

### D08 — Inspect selected build metadata and installation categories

```python
import sysconfig

for name in ("Py_DEBUG", "Py_GIL_DISABLED", "WITH_PYMALLOC"):
    value = sysconfig.get_config_var(name)
    # Only simple binary flags are expected; preserve unrecognized as unknown.
    print(name, value if type(value) is int and value in (0, 1) else None)
print("ABI identifier present:", bool(sysconfig.get_config_var("SOABI")))
print("extension suffix present:", bool(sysconfig.get_config_var("EXT_SUFFIX")))
print("stdlib path configured:", bool(sysconfig.get_path("stdlib")))
print("purelib path configured:", bool(sysconfig.get_path("purelib")))
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
Py_DEBUG 0
Py_GIL_DISABLED 0
WITH_PYMALLOC 1
ABI identifier present: True
extension suffix present: True
stdlib path configured: True
purelib path configured: True
```

These are configuration observations. For example, `WITH_PYMALLOC=1` says something about the compiled build, not whether a startup allocator override changes active allocation behavior. A missing key may mean the platform uses a different configuration mechanism; don't label it false. Some distributors use string-valued flags; this deliberately conservative example treats any unfamiliar representation as unknown. Inspect the exact documented configuration privately before extending its normalization.

### 11.1 Dependency identity without executing the target module

Use `importlib.metadata.version(distribution_name)` to query installed distribution metadata. It returns a string or raises `PackageNotFoundError` when no such metadata is found. The import package name can differ from the distribution name, as you learned in Module 22. Metadata can exist even if the native library cannot load or import succeeds from a different path. `importlib.util.find_spec(name)` can provide a spec (or `None`) under current import machinery; for a dotted name it may execute the parent package, and custom finders may execute code. Never call it on arbitrary names received from an external request. If a known module has been imported, `module.__spec__.origin` may indicate its origin, but some modules have no file-backed origin. It is not a signature or integrity check.

### D09 — Metadata versus imported standard-library identity

```python
import importlib.metadata as md
import json
import sys

try:
    version = md.version("pip")
except md.PackageNotFoundError:
    print("pip metadata: absent")
else:
    # Presence is sufficient in this simple public demonstration.
    print("pip metadata present:", isinstance(version, str) and bool(version))
print("json module cached:", sys.modules.get("json") is json)
print("json spec present:", json.__spec__ is not None)
print("json has file-like origin:", bool(json.__spec__ and json.__spec__.has_location))
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
pip metadata present: True
json module cached: True
json spec present: True
json has file-like origin: True
```

**Observed with `-I -S -B`:**

```text
pip metadata: absent
json module cached: True
json spec present: True
json has file-like origin: True
```

No pip import or installation occurs. A minimal venv without pip or a no-site process may yield absent metadata; that is a legitimate observation, not a failing exercise. On the other hand, `json` was actually imported and cached. The existence of its spec does not validate package integrity. Keep full origins local unless a support audience is authorized to receive them. Use trusted dependency lock and artifacts and run smoke/contract tests before declaring a matrix row compatible.

## 12. Runtime capability detection and version-specific builds

A version check can identify the documented introduction of an API, but a capability check answers whether an API is available to the process now. Both are useful. First identify the implementation and expected release range. Then check the documented feature, handle missing/unknown cases explicitly, and finally execute a small controlled behavior test when necessary. Merely checking that a callable exists does not prove it is permitted, correctly configured or compatible with a particular workload.

| Mechanism | Release awareness | How to reason |
|---|---|---|
| `sys.monitoring` | CPython introduced 3.12 | Presence indicates interface, not that instrumentation is configured; see 27.10. |
| `os.process_cpu_count` | Introduced 3.13 | May return `None`; subject to startup override and platform behavior. |
| `sys._is_gil_enabled()` | CPython 3.13+ implementation detail | Snapshot of GIL state, not a language guarantee. |
| `Py_GIL_DISABLED` | CPython 3.13 free-threaded builds introduced experimentally | A value of 1 indicates support; optional builds and dependency support must be assessed separately. |
| `sys._jit` | CPython 3.14 introduced experimental observation API | Its absence on 3.13 does not imply no experimental JIT; separate `is_available()` and `is_enabled()` where supported. |
| venv prefix under `-S` | Changed in CPython 3.14 | Test a real venv under the actual target release. |

CPython 3.13 introduced experimental free threading; in 3.14 it is a supported optional build configuration (not the default for every binary). Even on a free-threaded build, runtime flags or an extension may enable the GIL. PEP 703 establishes the design background, but the released documentation and actual build establish the feature status. `sys._is_gil_enabled()` is a CPython-specific underscore-prefixed interface and must be guarded. Do not call a private function by a name derived from input, or use an internal configuration variable as a universal public compatibility contract. `sys._jit.is_active()` is for JIT debugging and can perturb hot paths; do not call it in a request health check. JIT details remain owned by 27.07; detailed allocator, GIL and optional-build mechanisms are covered by 27.05, 27.06 and 27.12.

### D10 — Guard capability probes without treating missing as false

```python
import sys
import sysconfig


def observe_bool(call):
    if not callable(call):
        return {"state": "unavailable", "value": None}
    try:
        result = call()
    except (OSError, RuntimeError, NotImplementedError):
        return {"state": "error", "value": None}
    if type(result) is not bool:
        return {"state": "unknown", "value": None}
    return {"state": "observed", "value": result}


raw = sysconfig.get_config_var("Py_GIL_DISABLED")
print("free-threaded build flag:", raw if type(raw) is int and raw in (0, 1) else None)
print("GIL state:", observe_bool(getattr(sys, "_is_gil_enabled", None)))
jit = getattr(sys, "_jit", None)
print("JIT availability:", observe_bool(getattr(jit, "is_available", None)))
print("JIT enablement:", observe_bool(getattr(jit, "is_enabled", None)))
print("monitoring interface present:", hasattr(sys, "monitoring"))
assert observe_bool(None) == {"state": "unavailable", "value": None}
assert observe_bool(lambda: False) == {"state": "observed", "value": False}
```

**Observed output — CPython 3.13.5, Linux x86-64 (`-I -B`):**

```text
free-threaded build flag: 0
GIL state: {'state': 'observed', 'value': True}
JIT availability: {'state': 'unavailable', 'value': None}
JIT enablement: {'state': 'unavailable', 'value': None}
monitoring interface present: True
```

The helper operates only on fixed trusted callables. It reports distinct outcomes and does not leak raw exception strings. It does not catch every possible programming defect; `TypeError` from an incorrectly designed probe should be fixed, not masked as success. Missing and false differ semantically. For an optional JIT-capable 3.14+ build, rerun this experiment in a fresh process with the documented startup settings and collect availability/enablement; do not assume a hot function was JIT-compiled. Avoid creating threads, changing GIL settings or importing native extensions just to probe a production process.

### 12.1 Read the relevant implementation at an appropriate depth

The goal is to recognize how a public API connects to interpreter state or OS APIs, not to learn C implementation details by heart. For CPython v3.13.5, inspect `Python/sysmodule.c` (search for `sys__is_gil_enabled_impl`) and `Modules/posixmodule.c` (search for `os_cpu_count_impl`). The first selects behavior according to whether free-threaded support was compiled in; in the conventional build the probe returns enabled, and the free-threaded path consults live interpreter state. The second checks interpreter CPU-count configuration before using platform-specific CPU queries; unavailable or invalid native count is reported as `None`. These branches explain why a build flag, a runtime setting and an OS query are different evidence sources. Internal function names and layout are not stable across releases. Use the tag that matches the interpreter you inspect. Do not copy private C functions into Python application code. Read the corresponding public interfaces in [the Python standard library documentation](https://docs.python.org/3.13/library/) to design your own code.

## 13. A systematic diagnostic method and cost model

Begin with the symptom and the expected policy, not with a full machine dump. For a production incident, use your team's approved authorization, data-handling and incident-response procedures. For this lesson use only local synthetic cases.

```text
Observed failure -> reproduce with trusted minimal input
   -> identify executable / release / implementation
   -> compare startup flags and active installation context
   -> inspect trusted import origin and declared dependency metadata
   -> check relevant OS / architecture / build / capability fields
   -> perform one focused behavior test
   -> change one variable -> retest -> record known limits
```

| Symptom | First targeted evidence | Next action | Avoid |
|---|---|---|---|
| `ModuleNotFoundError` after installing dependency | Actual interpreter and distribution metadata | Select same venv and test known import | Installing into every Python on the machine |
| Unexpected module implementation | Local spec origin, search path and flags | Fix project naming/packaging and reproduce | Global `sys.path.insert` with arbitrary paths |
| `AttributeError` on optional runtime API | Interpreter implementation, version, guarded feature presence | Use documented fallback and test target | Assuming all Python versions/builds expose the API |
| Native import fails after upgrade | Interpreter ABI, architecture and dependency artifact | Rebuild or obtain vetted compatible artifact | Renaming binary files to match suffix |
| Worker pool too large | CPU observations, actual quota and workload | Benchmark with bounded configured pool | Equating logical CPUs with guaranteed parallelism |
| CLI JSON parser fails | stdout/stderr separation and encoding contract | Move diagnostic output to stderr; test stream handling | Printing runtime info into data stream |
| Unexpected recursion error | Actual algorithm, current limit, traceback | Fix termination or use iteration | Unbounded recursion-limit increase |
| Missing path or permission failure | Anchored path, exact error category | Correct declared configuration/authorization | Broadly disabling OS security controls |

### 13.1 Performance, complexity and trade-offs

A fixed set of scalar observations has a bounded number of probes, but this does not establish constant wall-clock time. Some calls invoke native APIs; `platform` may consult OS files or other mechanisms, `sysconfig` may initialize configuration on first use, and distribution metadata lookup can inspect multiple search paths and filesystem entries. Let `p` be the number of search entries and `m` the number of entries examined during discovery. Traversing a snapshot of `sys.path` explicitly is O(p) in entries; metadata lookup cost is implementation- and filesystem-dependent, not guaranteed O(1). The guided report collects a fixed number of keys, so its own schema-size overhead is bounded for normal trusted environments; the optional metadata operations may have additional I/O and initialization costs. It deliberately does not walk directories, enumerate all packages, read all environment variables or serialize every object.

Worked example (illustration, not a measured benchmark): a diagnostic taking 15 ms executed on every request at 200 requests per second would account for 3 seconds of accumulated elapsed diagnostic work per second of traffic (`0.015 × 200 = 3`). That is not necessarily 3 CPU-seconds: some time may be blocked on I/O, and requests can overlap. If it executes once per worker startup instead, four workers incur roughly 60 ms of cumulative diagnostic work across their startups, assuming the same cost. The throughput benefit must still be measured. Collect stable metadata at startup or on explicitly authorized support requests; refresh live observations where meaningful, because affinity, streams, loaded modules and runtime capability may change. Keep report generation separate from readiness decisions. Never infer a safe worker count from one timing result.

### 13.2 Measurement experiment (independent extension)

Use `time.perf_counter_ns()` for elapsed time, with warm-up, repeated samples, same environment and fixed inputs. Compare the guided report with and without the single distribution metadata query, after validating both contracts. Record median and range, cold/warm distinction and whether filesystem caches may affect the result. Do not claim a cross-machine speedup or remove a security check merely because it costs time. If the report changes live state through imported modules, capture those side effects separately; a diagnostic is not guaranteed to be perfectly passive. Optional measurement is not part of the required guided implementation and no benchmark number is promised.

## 14. Guided practical laboratory — Privacy-conscious runtime support report

### 14.1 Scenario and requirements

Your data-processing pipeline is deployed as a Python CLI on different approved workstations and container images. A support engineer needs a small environment summary to triage compatibility problems. The default output must not include raw arguments, environment values, paths, host names, usernames, process IDs, compiler command lines, or raw exception messages. The report may still contain operationally sensitive metadata (versions and build capabilities); sharing requires authorization and human review. It is not an anonymization system, attestation service, security boundary or compatibility certification.

Build a deterministic schema with fixed keys. Use only trusted standard-library modules and a single explicitly approved distribution (`pip` in this teaching example). The report does not accept arbitrary field names, arbitrary distribution names or a user-supplied callback. Test the schema contract separately from machine-specific values. The default application policy is CPython 3.13 or newer, stable release; this is an illustrative local policy, not a general recommendation that every newer release is supported. No maximum version is certified by it.

```text
fixed collection policy
      |
      v
trusted sys / os / platform / sysconfig / metadata adapters
      |
      v
normalize bounded scalars and explicit observation states
      |
      v
assemble fixed schema -> evaluate example policy -> JSON
      |
      v
local output -> human review -> approved support channel
```

### 14.2 Contract

| Field | Type / allowed values | Interpretation |
|---|---|---|
| `schema_version` | integer 1 | Format version, unrelated to Python version |
| `python` | fixed mapping with numeric version triple, release category, implementation category | No raw build string |
| `startup` | fixed mapping of selected booleans/integers or null | Startup configuration; prefix inequality is an observation |
| `host` | fixed mapping with normalized system/machine categories, pointer bits, byte order, CPU observation | No host names or CPU identifiers |
| `build` | fixed map, each flag 0, 1 or null | Unknown does not mean disabled |
| `capabilities` | fixed map of state/value records | Optional feature availability/enablement independent of build |
| `dependencies` | one fixed distribution record | Metadata observation only, not importability |
| `minimum_policy` | `meets_minimum` or `does_not_meet_minimum` | Does not certify dependencies, OS, maximum version or actual application behavior |

Preconditions: execute in a trusted local interpreter; imported standard-library modules have expected provenance; only the fixed adapters are used; the caller is authorized to inspect this environment. Postconditions: a JSON-compatible dict with bounded fields and no raw sensitive values; no modification of environment, flags, search paths, recursion limit or streams by the collector itself. Importing the collector does import standard-library modules and may populate caches, so do not claim no interpreter state changes at all. Missing optional values are represented with an explicit state or null; mandatory collection failures should be surfaced to the caller. Invariant: no unexpected input value is stringified into the report. Numeric values are bounded conservatively for this teaching schema; unexpected values become unknown.

### 14.3 Implementation

Save the following as `runtime_report.py` in your own trusted lab directory. This is a complete guided implementation, not a pseudocode skeleton. The report only emits a normalized standard numeric release form for pip metadata (one to four numeric components; suffixes and local versions are deliberately not accepted by this narrow schema). That is not a general PEP 440 version parser. The policy function accepts a trusted internal version triple, not arbitrary JSON; independent exercise 4 extends the consumer boundary.

```python
# LAB: runtime_report.py
import importlib.metadata as metadata
import json
import os
import platform
import re
import struct
import sys
import sysconfig


def known_text(value, allowed):
    return value if type(value) is str and value in allowed else "other"


def small_int(value, low, high):
    if type(value) is int and low <= value <= high:
        return value
    return None


def result(state, value=None):
    return {"state": state, "value": value}


def observe(call, normalize):
    if not callable(call):
        return result("unavailable")
    try:
        raw = call()
    except (OSError, RuntimeError, NotImplementedError):
        return result("error")
    value = normalize(raw)
    return result("unknown") if value is None else result("observed", value)


def bool_value(value):
    return value if type(value) is bool else None


def count_value(value):
    return small_int(value, 1, 1_000_000)


def build_flag(name):
    # Called with a fixed known key only.
    return small_int(sysconfig.get_config_var(name), 0, 1)


def pip_metadata():
    try:
        value = metadata.version("pip")
    except metadata.PackageNotFoundError:
        return result("unavailable")
    except (OSError, RuntimeError):
        return result("error")
    if (type(value) is not str or len(value) > 32
            or re.fullmatch(r"[0-9]{1,7}(?:\.[0-9]{1,7}){0,3}", value) is None):
        return result("unknown")
    return result("observed", value)


def minimum_policy(implementation, version, releaselevel):
    if (implementation == "cpython" and version[:2] >= (3, 13)
            and releaselevel == "final"):
        return "meets_minimum"
    return "does_not_meet_minimum"


def collect():
    info = sys.version_info
    version = (info.major, info.minor, info.micro)
    implementation = known_text(sys.implementation.name, {"cpython", "pypy"})
    releaselevel = known_text(info.releaselevel, {"alpha", "beta", "candidate", "final"})
    system = known_text(platform.system(), {"Linux", "Windows", "Darwin", "FreeBSD", "Android", "iOS"})
    machine_raw = platform.machine()
    machine = {
        "x86_64": "x86_64", "amd64": "x86_64", "aarch64": "arm64", "arm64": "arm64",
        "i386": "x86", "i686": "x86", "x86": "x86", "riscv64": "riscv64",
    }.get(machine_raw.lower(), "other")
    jit = getattr(sys, "_jit", None) if implementation == "cpython" else None
    gil = getattr(sys, "_is_gil_enabled", None) if implementation == "cpython" else None
    return {
        "schema_version": 1,
        "python": {"implementation": implementation, "version": list(version),
                   "releaselevel": releaselevel},
        "startup": {
            "prefix_differs": sys.prefix != sys.base_prefix,
            "executable_reported": bool(sys.executable),
            "isolated": bool(sys.flags.isolated),
            "site_disabled": bool(sys.flags.no_site),
            "optimize": small_int(sys.flags.optimize, 0, 2),
            "safe_path": bool(sys.flags.safe_path),
            "utf8_mode": small_int(sys.flags.utf8_mode, 0, 1),
            "recursion_limit": small_int(sys.getrecursionlimit(), 1, 1_000_000),
            "search_path_count": small_int(len(sys.path), 0, 10_000),
        },
        "host": {
            "system": system,
            "machine": machine,
            "pointer_bits": small_int(struct.calcsize("P") * 8, 8, 128),
            "byteorder": known_text(sys.byteorder, {"little", "big"}),
            "system_cpu_count": observe(getattr(os, "cpu_count", None), count_value),
            "process_cpu_count": observe(getattr(os, "process_cpu_count", None), count_value),
        },
        "build": {
            "debug": build_flag("Py_DEBUG"),
            "free_threaded": build_flag("Py_GIL_DISABLED"),
            "pymalloc": build_flag("WITH_PYMALLOC"),
        },
        "capabilities": {
            "gil_enabled": observe(gil, bool_value),
            "jit_available": observe(getattr(jit, "is_available", None), bool_value),
            "jit_enabled": observe(getattr(jit, "is_enabled", None), bool_value),
            "monitoring_interface_present": hasattr(sys, "monitoring"),
        },
        "dependencies": {"pip": pip_metadata()},
        "minimum_policy": minimum_policy(implementation, version, releaselevel),
    }


def main():
    print(json.dumps(collect(), indent=2, sort_keys=True, allow_nan=False))


if __name__ == "__main__":
    main()
```

Run:

```shell
python -I -B runtime_report.py
python -I -S -B runtime_report.py
```

**Observed JSON — CPython 3.13.5, Linux x86-64, `-I -B`:**

```json
{
  "build": {
    "debug": 0,
    "free_threaded": 0,
    "pymalloc": 1
  },
  "capabilities": {
    "gil_enabled": {
      "state": "observed",
      "value": true
    },
    "jit_available": {
      "state": "unavailable",
      "value": null
    },
    "jit_enabled": {
      "state": "unavailable",
      "value": null
    },
    "monitoring_interface_present": true
  },
  "dependencies": {
    "pip": {
      "state": "observed",
      "value": "25.1.1"
    }
  },
  "host": {
    "byteorder": "little",
    "machine": "x86_64",
    "pointer_bits": 64,
    "process_cpu_count": {
      "state": "observed",
      "value": 5
    },
    "system": "Linux",
    "system_cpu_count": {
      "state": "observed",
      "value": 5
    }
  },
  "minimum_policy": "meets_minimum",
  "python": {
    "implementation": "cpython",
    "releaselevel": "final",
    "version": [
      3,
      13,
      5
    ]
  },
  "schema_version": 1,
  "startup": {
    "executable_reported": true,
    "isolated": true,
    "optimize": 0,
    "prefix_differs": true,
    "recursion_limit": 1000,
    "safe_path": true,
    "search_path_count": 7,
    "site_disabled": false,
    "utf8_mode": 0
  }
}
```

**Selected differences in the no-site run (actual observation):**

```json
{
  "dependencies": {
    "pip": {
      "state": "unavailable",
      "value": null
    }
  },
  "startup": {
    "executable_reported": true,
    "isolated": true,
    "optimize": 0,
    "prefix_differs": false,
    "recursion_limit": 1000,
    "safe_path": true,
    "search_path_count": 3,
    "site_disabled": true,
    "utf8_mode": 0
  }
}
```

Walkthrough:

1. The fixed imports define the trust boundary. `collect()` uses only known APIs; it does not inspect unknown objects, arbitrary package names or input-provided paths.
2. `known_text()` collapses unexpected descriptive strings to `other`; `small_int()` uses exact integer types, excluding `bool` (which is a subclass of `int`), then enforces bounds. An unknown platform is not falsely identified as Linux or Windows.
3. `observe()` accepts a known optional callable and a normalization function, distinguishing missing, expected error, unknown data and a successfully observed value. False and zero are not silently converted to null when valid. Unexpected programming exceptions propagate so errors do not become fake support successes.
4. `pip_metadata()` deliberately returns only a narrowly formatted numeric version. It does not import pip, install it, run an arbitrary subprocess or publish metadata paths. Missing metadata is not an error in the whole report. The version field can still disclose a vulnerable dependency version, so the resulting report needs authorized sharing.
5. `minimum_policy()` evaluates only the specified minimum and release family. This small policy must never be named `fully_compatible` or used as the sole readiness check. A passing result for 3.15, for example, says nothing about whether your model library supports 3.15.
6. `collect()` captures derived fields rather than dumping original values. The returned object contains no file-backed resources and no live frame references. `main()` serializes only that object, rejecting non-finite numbers. It prints one JSON object and no diagnostics to stdout. An unexpected fatal exception can still produce a traceback through the normal CLI handler; do not publish such output, and production wrappers should route failures through a reviewed error contract.

The schema intentionally assumes normal documented return types for mandatory interpreter metadata (`platform.machine()` returns a string, `sys.version_info` has named attributes, `sys.flags` includes the CPython 3.13 baseline fields). It is not hardened against arbitrary malicious monkeypatching of standard-library modules or interpreter state. If extending to another implementation, treat these assumptions as new compatibility test requirements; unsupported mandatory fields should not be silently invented. `sysconfig` initialization may fail on a broken installation; this is a mandatory failure, not a known build flag of zero. In a service, collect in a bounded authorized worker rather than promising a hard in-process timeout for arbitrary OS/metadata calls.

### 14.4 Automated tests

Save the following in the same directory as `test_runtime_report.py`. These tests are deliberately independent of a specific CPU count, pip version and optional build. A test should check meaning, not merely compare two outputs produced by the same implementation. Use synthetic values and restore every patched attribute.

```python
# LAB: test_runtime_report.py
import json
import os
import sys
import unittest
from unittest.mock import patch

import runtime_report as rr


class ReportTests(unittest.TestCase):
    def test_schema_and_json_roundtrip(self):
        report = rr.collect()
        self.assertEqual(set(report), {"schema_version", "python", "startup", "host",
                                      "build", "capabilities", "dependencies", "minimum_policy"})
        self.assertEqual(report["schema_version"], 1)
        self.assertEqual(set(report["python"]), {"implementation", "version", "releaselevel"})
        self.assertEqual(set(report["startup"]), {"prefix_differs", "executable_reported",
                         "isolated", "site_disabled", "optimize", "safe_path", "utf8_mode",
                         "recursion_limit", "search_path_count"})
        self.assertEqual(set(report["host"]), {"system", "machine", "pointer_bits", "byteorder",
                         "system_cpu_count", "process_cpu_count"})
        self.assertEqual(set(report["build"]), {"debug", "free_threaded", "pymalloc"})
        self.assertEqual(set(report["capabilities"]), {"gil_enabled", "jit_available", "jit_enabled",
                         "monitoring_interface_present"})
        self.assertEqual(set(report["dependencies"]), {"pip"})
        self.assertEqual(json.loads(json.dumps(report, allow_nan=False)), report)
        self.assertEqual(report["python"]["version"], list(sys.version_info[:3]))

    def test_minimum_policy(self):
        for impl, version, level, expected in [
            ("cpython", (3, 13, 0), "final", "meets_minimum"),
            ("cpython", (3, 12, 9), "final", "does_not_meet_minimum"),
            ("cpython", (3, 14, 0), "beta", "does_not_meet_minimum"),
            ("pypy", (3, 13, 0), "final", "does_not_meet_minimum"),
        ]:
            with self.subTest(impl=impl, version=version, level=level):
                self.assertEqual(rr.minimum_policy(impl, version, level), expected)

    def test_observation_states(self):
        self.assertEqual(rr.observe(None, rr.bool_value), {"state": "unavailable", "value": None})
        self.assertEqual(rr.observe(lambda: False, rr.bool_value), {"state": "observed", "value": False})
        self.assertEqual(rr.observe(lambda: None, rr.count_value), {"state": "unknown", "value": None})
        self.assertEqual(rr.observe(lambda: True, rr.count_value), {"state": "unknown", "value": None})
        def fails():
            raise OSError("SYNTHETIC_ERROR_DETAIL")
        self.assertEqual(rr.observe(fails, rr.bool_value), {"state": "error", "value": None})

    def test_build_and_cpu_bounds(self):
        self.assertEqual(rr.small_int(0, 0, 1), 0)
        self.assertIsNone(rr.small_int(False, 0, 1))
        self.assertIsNone(rr.count_value(0))
        self.assertIsNone(rr.count_value(1_000_001))
        with patch.object(rr.sysconfig, "get_config_var", return_value=None):
            self.assertIsNone(rr.build_flag("Py_DEBUG"))

    def test_metadata_missing_and_unknown(self):
        with patch.object(rr.metadata, "version", side_effect=rr.metadata.PackageNotFoundError("pip")):
            self.assertEqual(rr.pip_metadata(), {"state": "unavailable", "value": None})
        with patch.object(rr.metadata, "version", return_value="25.1.2"):
            self.assertEqual(rr.pip_metadata(), {"state": "observed", "value": "25.1.2"})
        with patch.object(rr.metadata, "version", return_value="1.0+PRIVATE_SENTINEL"):
            self.assertEqual(rr.pip_metadata(), {"state": "unknown", "value": None})

    def test_disclosure_boundary(self):
        marker = "SYNTHETIC_PRIVATE_SENTINEL"
        # Patch only within a disposable, single-threaded test process.
        with (patch.dict(os.environ, {"INNOCENT_KEY": marker}),
              patch.object(sys, "argv", ["fixture", marker]),
              patch.object(sys, "orig_argv", ["python", marker]),
              patch.object(sys, "executable", "/fake/" + marker),
              patch.object(sys, "path", list(sys.path) + ["/fake/" + marker]),
              patch.object(rr.platform, "machine", return_value=marker),
              patch.object(rr.metadata, "version", return_value="1+" + marker)):
            report = rr.collect()
            self.assertEqual(report["host"]["machine"], "other")
            self.assertNotIn(marker, json.dumps(report))

    def test_live_state_unchanged(self):
        original = (list(sys.path), list(sys.argv), sys.getrecursionlimit(), sys.stdout)
        with patch.dict(os.environ, {"LAB_TEST_SETTING": "dummy"}):
            rr.collect()
            self.assertEqual(os.getenv("LAB_TEST_SETTING"), "dummy")
        self.assertEqual((list(sys.path), list(sys.argv), sys.getrecursionlimit(), sys.stdout), original)

    def test_optional_missing_and_false(self):
        if sys.implementation.name != "cpython":
            self.skipTest("CPython-specific fixture")
        with patch.object(sys, "_is_gil_enabled", None, create=True):
            self.assertEqual(rr.collect()["capabilities"]["gil_enabled"],
                             {"state": "unavailable", "value": None})
        with patch.object(sys, "_is_gil_enabled", lambda: False, create=True):
            self.assertEqual(rr.collect()["capabilities"]["gil_enabled"],
                             {"state": "observed", "value": False})


if __name__ == "__main__":
    unittest.main()
```

Run the tests from the trusted lab directory (ordinary module search includes that directory):

```shell
python -B -m unittest -v test_runtime_report
```

**Observed test output (baseline):**

```text
test_build_and_cpu_bounds (test_runtime_report.ReportTests.test_build_and_cpu_bounds) ... ok
test_disclosure_boundary (test_runtime_report.ReportTests.test_disclosure_boundary) ... ok
test_live_state_unchanged (test_runtime_report.ReportTests.test_live_state_unchanged) ... ok
test_metadata_missing_and_unknown (test_runtime_report.ReportTests.test_metadata_missing_and_unknown) ... ok
test_minimum_policy (test_runtime_report.ReportTests.test_minimum_policy) ... ok
test_observation_states (test_runtime_report.ReportTests.test_observation_states) ... ok
test_optional_missing_and_false (test_runtime_report.ReportTests.test_optional_missing_and_false) ... ok
test_schema_and_json_roundtrip (test_runtime_report.ReportTests.test_schema_and_json_roundtrip) ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.006s

OK
```

All eight test methods must pass on the baseline; a skipped CPython-specific case on a different implementation remains an explicitly unverified case. These tests inspect behavior rather than hardcoding machine values. The test simulates absent or false capabilities by replacing known references; it does not create a real free-threaded or JIT build. Such tests validate the report's normalization contract, not the runtime implementation.

### 14.5 Mutation challenge, review and acceptance criteria

Make a temporary copy of the lab implementation. Intentionally replace `"executable_reported": bool(sys.executable)` with `"executable_reported": sys.executable` in that copy. Run the tests and verify `test_disclosure_boundary` fails because the synthetic sentinel is present. Do not use a real private path. Restore the original implementation and rerun the full suite. This is a mutation test: an intentionally introduced defect should be detected by the existing tests. A test suite that remains green after a relevant disclosure defect is not credible evidence of the stated security property. One detected mutation does not prove all disclosure paths are covered.

Acceptance criteria:

| ID | Required evidence |
|---|---|
| G1 | JSON produced on the baseline using the selected interpreter; exact fixed root and nested key sets. |
| G2 | Distinct unavailable, unknown, error and observed-false states verified; no fabricated capability values. |
| G3 | Synthetic secret/path/argv/metadata marker not present in output; mutation detected and restored. |
| G4 | Minimum policy tested below threshold, at threshold, on prerelease and other implementation. |
| G5 | No collector mutation of search paths, args, recursion limit, stdout or synthetic environment setting. |
| G6 | Compare normal and no-site runs; explain the metadata and prefix differences without attributing them to version alone. |
| G7 | Record actual version, implementation, flags and tested platform; separate observed values, mock-based tests and untested builds. |
| G8 | Explain three limitations of the report, including why it is not authorization, compatibility attestation or an anonymization proof. |

After running the tests, inspect the report in a private context. Never send a report solely because all tests passed. A JSON schema and known-value normalization help reduce leakage but do not prove that a particular metadata field is safe to publish in every organization. Clean up the copied mutation file and temporary outputs. Keep only reviewed evidence in your learner-owned notes.

## 15. Independent programming exercises

Complete the following without AI-generated solutions. Use standard library only. Write the contract, predict output and design tests before implementation. Keep inputs small, owned and synthetic. Do not copy the guided solution and relabel it as independent work. Solutions are intentionally omitted; the acceptance conditions serve as independently checkable oracles.

### E01 — Diagnose a launcher mismatch (foundation)

**Problem:** A trusted script must distinguish between the base interpreter and an explicitly selected disposable venv. Implement a collector returning only implementation, version, prefix inequality, whether executable was reported, `no_site` and a small reason code. Use two actual processes and a venv you create with `with_pip=False`. Do not expose paths or attempt to install dependencies. If venv creation is unavailable, mark the actual comparison blocked and still test the pure classification function using synthetic records.

**Requirements:** Define one classification function that takes only normalized records, and one adapter that executes fixed child commands with a timeout. Use `sys.executable` when known, not PATH-based guessing; accept a venv executable chosen by the learner in the owned lab, never an arbitrary remote input. Compare a normal run and a `-S` run, label the prefix result as an observation. No writes outside the temporary root. Child nonzero exit must not become a passing result.

**Required cases:** base-style record with matching prefixes; venv-style record with differing prefixes; missing executable; 3.13 `-S` ambiguity; 3.14 real comparison if available. Validate unknown and inconsistent records separately. Include one nonzero child exit using a fixed harmless failing command and one deterministic mock timeout test. Report actual runtime cells separately from simulated cases.

**Mastery:** Explain why the `VIRTUAL_ENV` environment variable, shell prompt, or resolved symlink alone cannot establish interpreter identity. Demonstrate the failure classification to another engineer.

### E02 — CPU-aware worker-policy advisor (intermediate)

**Problem:** A batch preprocessing service wants a conservative integer worker suggestion. Implement a pure function `suggest_workers(configured_max, process_cpu_count, memory_budget_mib, per_worker_mib)` using a positive configured ceiling, the known count if available and a memory ceiling. This is an illustrative policy, not a real scheduler or parallelism guarantee.

**Contract:** All required integers must be exact ints greater than zero; reject bool, floats, negative and zero with a documented exception. The CPU count may be `None` (use a conservative CPU ceiling of 1 and label the reason). Compute the memory ceiling as floor division; if the budget cannot fit even one worker, return a structured `insufficient_memory` result with worker count 0. Otherwise return the minimum of configured max, CPU ceiling and memory ceiling, with reason codes. Do not start any processes or read real cgroups. Treat CPU count as an input observation, not an entitlement. Keep the live observation adapter separate.

| Inputs (max, CPUs, budget MiB, MiB/worker) | Expected workers / outcome |
|---|---|
| `(16, 8, 1024, 256)` | 4 |
| `(16, 2, 1024, 128)` | 2 |
| `(3, 12, 1024, 128)` | 3 |
| `(8, None, 512, 128)` | 1, unknown-CPU fallback |
| `(8, 4, 127, 128)` | 0, insufficient memory |
| `(8, True, 512, 128)` | Rejected |
| `(0, 4, 512, 128)` | Rejected |

**Review:** Describe why the ceiling model ignores shared memory, peak allocations, native thread oversubscription, CPU quota and latency. Write a boundary test with budget exactly equal to one worker and one MiB below. Explain why a time quota cannot be inferred from the count API. Complexity for the pure function is a fixed number of integer operations (integer arithmetic cost still depends on operand size); no claim of measured throughput.

### E03 — Trusted package-origin comparison (advanced)

**Problem:** Build a local diagnostic for a synthetic package with an explicit expected root. Do not actually import untrusted plugins. Create two owned temporary directories, each with a known, small package name that is not a real dependency. Use a fresh process or an explicit `PathFinder.find_spec` with a fixed path list and inspect the spec without executing the package body. Explain the difference between this targeted path-based probe and the full import machinery. Do not mutate a real service's `sys.path` or `sys.modules`.

**Requirements:** Return a normalized result (`expected_origin`, `unexpected_origin`, `not_found`, `not_file_backed`, `error`) and no raw path in the shareable result. Use resolved paths under owned immutable fixtures for comparison; explicitly state that the check is not cryptographic integrity or a race-free authorization mechanism. For a normal expected result, the fixture must be a regular package with a known `__init__.py`; handle namespace-package or missing-origin specs as non-file-backed. Include a synthetic module whose body would raise if executed and verify discovery does not execute that body. Compare distribution metadata separately; a fixture can be importable without installed distribution metadata. Test swapped path order and absent package. Do not accept an arbitrary name from a CLI/network user.

**Mastery:** Defend why `find_spec` of a dotted name can import its parent under the full import system and why testing a top-level path finder in isolation is not sufficient to certify actual imports.

### E04 — Strict consumer validation and compatibility report diff (engineering challenge)

**Problem:** Two authorized workers generate the guided JSON schema. Build a separate consumer that compares their normalized environment records against a small explicit policy and reports differences without leaking arbitrary unexpected fields. A report may be maliciously malformed, so treat it as untrusted input. Keep the producer and consumer contracts separate.

**Requirements:** Read only a learner-owned fixture no larger than 16 KiB (read at most 16 KiB + 1 byte from the file; reject excess before parsing). Decode UTF-8 strictly. Use `json.loads` with duplicate-key rejection via `object_pairs_hook` and reject `NaN`/infinities via `parse_constant`; validate types, version triple, known keys, enum states, numeric bounds and state/value consistency, rejecting bool in integer fields. Cap depth through schema validation and handle parser `RecursionError` or malformed JSON as invalid (the small input cap is a risk reduction, not a general-purpose parser sandbox). Reject unknown schema versions and extra fields; never echo invalid input or raw exception strings. Compare only validated fields (e.g. implementation, version, build flag, observed GIL, machine category, minimum policy). Use deterministic sorted change names and distinguish unknown values from known false. A difference is not inherently a compatibility failure. Recompute the policy for valid data instead of trusting a producer's claimed status; authenticity and tamper resistance are separate concerns.

**Required tests:** valid equal records; valid single change; unavailable vs observed false; version length mismatch; unexpected key containing a synthetic credential; duplicate key; non-finite number; bool substituted for numeric field; oversized input; invalid UTF-8; unknown schema version; inconsistent state/value; forged policy result. Test that errors contain only fixed reason codes. Independently create at least two new malformed cases. Record that successful validation is not attestation of the remote machine, and do not use this exercise to accept arbitrary production input without further security review.

## 16. Real-world applications and architectural judgment

| Discipline | Application | Boundary / evidence required |
|---|---|---|
| Software engineering | Reproduce a CLI import or stdout behavior mismatch | Confirm launcher, environment, paths and actual contract tests. |
| Backend engineering | Compare service startup configuration across workers | Collect approved startup summary once; do not expose it on a public health endpoint. |
| Data engineering | Investigate a pipeline running against the wrong dependency version | Record actual distribution metadata and test data contract in the selected environment. |
| DevOps/SRE/platform | Triage container/base-image upgrade and resource mismatch | Pair interpreter report with deployment manifest, resource limits, logs and change history. |
| Machine learning | Diagnose native extension/ABI mismatch in preprocessing or inference | Check wheel/artifact support and run an actual model smoke test; CPU metadata is not GPU capability. |
| MLOps | Establish reproducibility for model evaluation | Record runtime and dependency versions alongside model/data identifiers through separate approved controls. |
| Generative AI and agent engineering | Compare tool-execution workers with different Python capabilities | Runtime report aids troubleshooting but is not a sandbox, policy enforcement or permission proof. |
| AI infrastructure | Compare conventional and optional builds before performance experiments | Measure workload latency, throughput, memory and correctness on each real build; no universal speedup claim. |

Consider a startup readiness check that currently returns full environment information as JSON to every caller. This combines diagnostics with authorization and leaks unnecessary details. A safer architecture separates an application readiness predicate from an authorized diagnostic collector: readiness returns a small status, and the diagnostic is produced only on a scoped support request, using a versioned schema, documented retention, approved access and a reviewable redaction policy. Report fields should be added only when tied to a concrete debugging question. If a support engineer needs paths or dependency identifiers not in the default report, use a separately authorized private workflow rather than making the shared schema unbounded.

A diagnostic report does not establish that a runtime is patched, artifact provenance is verified, an endpoint is secure, or software is compatible. The compatibility matrix must include actual interpreter version, implementation, OS/architecture, build, dependency artifacts and observed test results. Do not let a machine fact silently become a production decision. The next topics on allocator and concurrency require this discipline: a build flag such as `WITH_PYMALLOC` is only part of the memory story; a GIL-state observation is only part of the concurrency story.

## 17. Knowledge assessment and AI-assisted coding verification

First answer these closed-notes. Predict the behavior of examples before executing them. After attempting the questions, compare with the explanations in the earlier sections; use the evidence rather than memorizing outputs.

1. What is the difference between Python language version and interpreter implementation version?
2. Why is `sys.executable` more directly relevant than a shell prompt when debugging a dependency mismatch? What if it is missing?
3. Explain `sys.argv` versus `sys.orig_argv`. Why must neither be dumped to a support ticket?
4. Why is `(3, 9) < (3, 13)` correct while comparing the strings is misleading?
5. What does `sys.prefix != sys.base_prefix` indicate? Why does `-S` complicate the answer in CPython 3.13?
6. What is the difference between `sys.exec_prefix` and `sys.base_exec_prefix`?
7. Why is `VIRTUAL_ENV` not an authoritative venv detector?
8. Does `-I` prevent `os.getenv()` from reading environment variables? Does it create a sandbox?
9. Why is `bool(os.getenv("OPTION"))` unsuitable for parsing a setting where `"0"` means false?
10. Why can a `StringIO` replacement break code that assumes stdout has `.buffer`?
11. What does the recursion limit measure, and why is increasing it blindly dangerous?
12. Distinguish PID, interpreter and thread. Why should a general diagnostic report omit raw PID values?
13. Distinguish logical CPU count, affinity, CPU-time quota and configured worker limit. What effect can `-X cpu_count` have?
14. Why is `platform.machine()` not proof of process bitness or GPU capability?
15. Why can five text characters occupy six bytes on disk? Which encoding does `sys.getfilesystemencoding()` describe?
16. Explain the difference among `Py_DEBUG`, `sys.flags.optimize` and development mode.
17. Why does `Py_GIL_DISABLED=1` not prove the GIL is disabled at the moment of inspection? What does a missing `_jit` namespace on 3.13 establish?
18. Why does successful metadata lookup not prove importability, and why does a passed minimum-policy check not certify a deployment?

### 17.1 Short applied oral defence

Suppose Worker A reports CPython 3.13.5, a conventional build, GIL enabled, 8 logical CPUs and process count 4. Worker B reports the same language version but has `free_threaded=1`, GIL observed true, process count unknown and a different machine category. Both meet the example minimum policy. Explain at least four facts that differ or remain unknown; propose a next evidence-gathering step for each. Do not claim B is faster or more compatible without testing. Then explain why a missing metadata value is not a version string of `"0.0"` and why a version suffix should not be stripped silently to make a report pass.

### 17.2 Independent coding and AI-generated code review

Use AI only after making your own initial implementation and test plan. Review any generated suggestion for raw environment dumps, unsafe path access, implicit network calls, hidden subprocesses, unrestricted attribute probes, blanket `except Exception` that hides real failures, private API assumptions, unbounded data collection and fake test outputs. Ask whether an assertion is validating actual behavior or only repeating implementation logic. Require negative tests that fail when the implementation is deliberately broken. Do not weaken tests to match generated code.

For this lesson, perform an independent no-AI modification: add a new *derived* fixed field that is needed for a documented debugging question, or remove one unnecessary field. Write a schema-version decision, update independent tests, explain why the field does not expose raw private data, and reproduce results in a fresh process. Have another learner or reviewer challenge the change using a synthetic unexpected value. If they identify a leak or unsupported assumption, correct it and rerun the original and new tests. Do not ask an AI to mark your own mastery as passed based solely on its explanation.

## 18. Completion evidence and mastery gate

Record evidence in a private learner-owned log (use the approved shared completion template when available). The following local worksheet is a lesson-specific checklist, not a replacement for any approved stage template. Record only authorized, reviewed information. Do not record actual paths, argument values, secrets, hostnames or full exception traces in an externally shared log.

| Evidence | Required record |
|---|---|
| Environment | Actual interpreter implementation, version, OS/architecture, build observations, flags, relevant dependency metadata (reviewed). |
| D01–D10 | Prediction, actual result, explanation, one modification or negative case; label unavailable optional experiments. |
| Lab G1–G8 | JSON schema result, automated test log, mutation failure/restoration, privacy review and interpretation of no-site comparison. |
| E01–E04 | Independent code, contracts, tests and evidence; unresolved actual-runtime rows must be marked as such. |
| Knowledge assessment | Closed-notes answers and corrected mistakes; one independent oral/written defence. |
| Compatibility matrix | Separate real tested rows, documentation-only rows, simulated adapter tests and unavailable runtimes. |
| Review | Explain decisions, risks, trade-offs, remaining limitations; independently reproduce at least one negative test. |

Use an evidence score of 0 (not yet demonstrated), 1 (can do with guidance), 2 (can independently explain, implement and verify). This is a proposed lesson rubric; any mandatory shared or module-level gate takes precedence. Require 2 individually for interpreter identity, startup/venv reasoning, OS/resource reasoning, capability detection, privacy contract, testing and troubleshooting. No aggregate score can compensate for leaking secrets, inventing observations, or relying on AI without independent verification. If a mandatory baseline test is unavailable, record blocked and remediate; optional build and cross-platform experiments may remain explicitly untested, not passed. File generation is not evidence that you completed the lesson.

| Environment comparison | Record actual result, not an assumption |
|---|---|
| CPython 3.13 baseline | Demonstrations and guided-lab tests on your selected interpreter |
| Same interpreter with `-I -S -B` | Prefix and dependency visibility; any missing mandatory API |
| CPython 3.14+ conventional, if available | Actual venv `-S` behavior and guarded JIT API observations |
| Free-threaded or JIT build, if available | Build capability and live observations, not inferred execution speed |
| Another OS or implementation, if available | Run documented supported subset and report differences |

The next scheduled topic is [Memory Allocator and Small-Object Optimizations](../SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md). Carry forward the distinction among interpreter family, build configuration, environment overrides and live behavior. Later, use the same report discipline in the module's runtime profiling project. Do not progress merely because you have read the lesson: demonstrate the core outcomes and verify applicable governance requirements first.
