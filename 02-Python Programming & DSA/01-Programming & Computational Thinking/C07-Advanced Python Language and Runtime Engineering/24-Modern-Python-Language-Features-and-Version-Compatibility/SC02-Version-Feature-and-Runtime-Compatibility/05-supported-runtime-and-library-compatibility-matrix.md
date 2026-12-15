# 05 — Supported Runtime and Library Compatibility Matrix

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC02-Version-Feature-and-Runtime-Compatibility  
**Lesson:** 24.05 | Core

## 1. Purpose, prerequisites and learning contract

An ML team has written a preprocessing library. Its source compiles on Python 3.13 and 3.14, and its tests pass on one Linux machine. A customer uses Windows on ARM64; another uses a free-threaded CPython build; a third installs a new version of a numerical library. Will all three work? Not necessarily. Even identical Python source and language versions can load different compiled extensions, resolve different dependencies, use different operating-system libraries and exhibit different runtime behavior.

The objective of compatibility engineering is not to make every imaginable combination work. It is to identify which combinations are required, determine what they need, explicitly support a bounded set, and provide reproducible evidence of behavior on each promised configuration. Lesson 24.03 defined an upstream release and application eligibility policy; 24.04 separated parser, compilation, import and runtime checks. This lesson adds the distribution, dependency graph, ABI, platform and build dimensions. Lesson 24.06 uses the resulting evidence as the migration baseline.

### 1.1 Learning outcomes

You should independently be able to:

- Describe runtime, language, interpreter, package, operating-system, architecture, ABI, build-flavor and behavioral compatibility as distinct layers.
- Inspect actual interpreter identity, full release, platform, pointer width, selected build configuration and GIL state without exposing unrelated environment information.
- Read installed distribution metadata and interpret `Requires-Python`, `Requires-Dist`, extras, version constraints and environment markers.
- Reason about direct and transitive requirements, candidate selection, conflicting constraints, artifact availability and resolver backtracking.
- Explain why a lockfile and a pinned, hash-verified artifact set improve reproducibility without proving correctness or security.
- Interpret wheel compatibility tags and distinguish native extension compatibility, stable ABI claims and conventional versus free-threaded builds.
- Construct supported-runtime, supported-library and actual test-evidence matrices. Distinguish documented, eligible, verified, failed, blocked, unverified and unsupported rows.
- Perform a clean offline installation of a small synthetic ML preprocessing package, verify its dependency graph, import it and execute regression tests. Separately inspect an optional native backend.
- Identify dependency-upgrade risks and produce a scoped compatibility decision suitable for a migration review.

### 1.2 Entry diagnostic

| Curriculum owner | Required capability | Independent entry check |
|---|---|---|
| Modules 02, 04, 06 | Types, function contracts, exceptions | Explain why `bool` is not acceptable for a strictly integer-valued domain even though it subclasses `int`. |
| Module 08 | Environments, package layout, dependencies | Identify the exact interpreter used by `python -m pip`; distinguish a requirement from a resolved version. |
| Modules 09, 20 | Regression tests, CI and failure reporting | Write one positive and one negative test for a clipping function; explain a skipped test. |
| Modules 16, 22 | API contracts, distribution formats, release metadata | Explain why a wheel and an import package are not the same concept. |
| Modules 19, 21 | GIL, native libraries, profiling | Distinguish a conventional CPython process from a free-threaded build; explain why speed is a separate measurement. |
| 24.01–04 | Warning policy, release eligibility, syntax checking | Explain why `Requires-Python` or successful compilation is not a behavioral compatibility test. |

If an entry check fails, revise the owning lesson. Do not repeat the entire packaging, concurrency or testing curriculum. This lesson assumes familiarity with a terminal, functions, exceptions, basic TOML and virtual environments. It does not require writing C extensions or building CPython.

### 1.3 Setup and safety contract

Plan about 3–5 hours including the practical exercises (an instructional estimate). Use a disposable scratch directory and a trusted CPython 3.13 or 3.14 interpreter; 3.15 is an evaluation target. Use a maintained patch for actual deployment. A learning interpreter's exact patch and build must be recorded. The examples require only the standard library except explicitly labeled `packaging`, setuptools/pip build steps and the optional NumPy exercise. Do not install software into the system environment. The offline build exercise uses two tiny, locally authored pure-Python packages, not names to search for on a public index. An already-vetted build environment with pip and setuptools supporting `build_meta` and wheel building is required. If unavailable, use the metadata and matrix exercises and record the installation steps as blocked. No paid service, GPU, compiler toolchain, arbitrary internet package or privileged command is required.

Run standalone snippets separately, not by concatenating them. The shell commands use POSIX-style syntax; Windows learners may use PowerShell with the equivalent virtual-environment executable paths given in the lab. Use normal optimization settings so assertions in experiments execute. All fixtures are synthetic. Use an owned local machine, no secrets, no production systems, no arbitrary input-controlled imports, no untrusted wheel or source distribution. Treat imports and build backends as executable code. A virtual environment isolates package installation paths; it is not a security sandbox. Stop a local build/install step if it exceeds two minutes or unexpectedly tries network access; stop a test run after 30 seconds; investigate rather than retrying indefinitely. Allow roughly 150 MB for two small venvs and artifacts (native libraries already installed may need more); if unavailable, mark the step blocked. Clean up only your own lab directories after retaining non-sensitive evidence.

## 2. A layered compatibility model

### 2.1 Terminology

A **runtime** is the executable environment that runs code, including interpreter and available services. An **implementation** is a realization of the language (CPython, PyPy, etc.); the same language specification can be realized by different internal machinery. A **build** is a compiled interpreter configuration, such as conventional CPython, a free-threaded build or a debug build. A **distribution** is an installable package project/release with metadata; an **import package** is the namespace used in Python source. A **dependency** is a component required to build, install or run a particular application configuration. A **native extension** contains compiled machine code loaded into the interpreter. An **ABI** (application binary interface) governs binary-level interaction between compiled components, including callable conventions, layouts and exported symbols. A **wheel** is a built distribution archive with compatibility metadata. A **matrix** lists distinct target configurations and evidence for each; a row is not just a Python minor version.

### 2.2 Nine layers of compatibility

| Layer | Question | Typical failure | Evidence |
|---|---|---|---|
| Language grammar | Can required source be parsed? | 3.14 t-string in 3.13 file | actual interpreter compilation |
| Language/API behavior | Are calls and semantic contracts valid? | removed API, changed default | versioned docs and contract tests |
| Interpreter implementation | Does code assume CPython internals? | implementation-specific attribute missing | actual implementation and portable tests |
| Dependency versions | Can all active constraints be satisfied? | one library requires X<2, another X>=2 | resolver report and selected metadata |
| Artifact / ABI | Is an appropriate binary or pure wheel available? | unsupported wheel tag | actual supported tags and candidate artifact |
| OS / architecture | Is the artifact runnable in this host and process? | wrong ISA, missing DLL, incompatible libc | OS/arch records, loader/import and smoke checks |
| Build configuration | Does required GIL or optional capability exist? | free-threaded wheel unavailable | build and runtime probes, native tests |
| Behavioral contract | Does application produce correct results? | clipping/precision mismatch | independent golden and negative tests |
| Operational contract | Does the system satisfy resource/reliability needs? | memory regression, thread races | bounded representative workload and risk review |

The earliest failed layer is useful diagnostic information, not an excuse to skip the remaining checks after fixing it. Some checks overlap: a resolver considers metadata and artifact availability; an import exercises loader behavior and module initialization. Treat each as a separate evidence milestone even when one command implements several.

```text
                    product support policy
                             |
  interpreter + OS + CPU + build + dependency inputs + source revision
                             |
                       resolution / lock
                             |
                   compatible artifact selection
                             |
                    clean install + pip check
                             |
                compile required source / import
                             |
                    small representative smoke
                             |
           independent contract / regression / warning tests
                             |
               operational checks when contract requires
                             |
                     reviewed evidence row
```

Example: a pure-Python wheel can install on both CPython and PyPy while its code accesses a private CPython attribute; import or execution may still fail on PyPy. A numerical wheel may load successfully but a dtype change might silently alter model input. A dependency graph can resolve without any GPU driver being present. A runtime may be officially supported upstream but outside your application's contractual target set.

### 2.3 Distinguish six evidence milestones

| Statement | Meaning | What it does not prove |
|---|---|---|
| Documented support | Maintainer declares a configuration, release range or policy | Your application works there |
| Resolution succeeded | Installer found a consistent candidate set for inputs and environment | Installation or import succeeds |
| Installation succeeded | Selected distributions were installed in that environment | All required native symbols or correct APIs exist |
| Import succeeded | Required module initialization completed in that process | An operation on actual data behaves correctly |
| Application smoke succeeded | At least one representative operation works | Boundary conditions and regressions are covered |
| Compatibility verified | Defined tests and required checks passed on exact identified configuration and artifact | All other environments, inputs or future versions work |

An installer accepting a dependency is not a statement about a project's support policy. Conversely, a maintainer may support a target while your application is blocked because its pinned dependency has no suitable artifact. Store policy and results in distinct columns. You must not convert unknown to verified.

## 3. Inspecting actual runtime identity

### 3.1 Which version are we inspecting?

`sys.version_info` describes the Python language release; `sys.implementation.name` and `.version` identify the implementation and its own version. They happen to align for CPython, but need not for other interpreters. `platform.python_version()` gives a display string; avoid lexical comparison. `platform.system()` identifies the OS family and `platform.release()` the system release; the latter can be a kernel version rather than a distribution release. `platform.machine()` is the reported machine type, which varies in spelling across platforms and can be insufficient to identify the actual process under emulation. `struct.calcsize('P') * 8` gives process pointer width, not instruction-set identification by itself. `sysconfig.get_platform()` is a build/platform identifier, not a guarantee of wheel acceptance. Use OS release, runtime process architecture, libc/vendor version and actual installer tags as appropriate. A container shares aspects of its host kernel; its user-space libc and image may differ from the host. Record the deployment image digest rather than only a kernel string for containerized services.

`sys.executable` helps distinguish two interpreters with the same version. Keep the path locally for diagnosis; redact usernames and local filesystem structure before sharing. `sys.prefix != sys.base_prefix` is a common venv indicator; it is not proof of dependency isolation (a venv may inherit system packages). Check its configuration and installation process. The exact version, executable, environment creation method and artifact identity matter more than an environment's name.

### 3.2 Standalone environment specimen

Save as `runtime_probe.py` in a scratch directory. This reports a small allowlisted set rather than dumping the environment or all of `sysconfig`.

```python
import json
import platform
import struct
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version


def installed_version(name):
    try:
        return version(name)
    except PackageNotFoundError:
        return None


def gil_state():
    probe = getattr(sys, "_is_gil_enabled", None)
    if sys.implementation.name == "cpython" and callable(probe):
        return probe()
    return None


build_flag = sysconfig.get_config_var("Py_GIL_DISABLED")
row = {
    "implementation": sys.implementation.name,
    "implementation_version": list(sys.implementation.version),
    "python": platform.python_version(),
    "release_level": sys.version_info.releaselevel,
    "os": platform.system(),
    "machine_reported": platform.machine(),
    "pointer_bits": struct.calcsize("P") * 8,
    "libc_reported": list(platform.libc_ver()),
    "build_platform": sysconfig.get_platform(),
    "soabi": sysconfig.get_config_var("SOABI"),
    "free_threaded_build": (
        build_flag == 1
        if sys.implementation.name == "cpython" and build_flag in (0, 1)
        else None
    ),
    "gil_enabled": gil_state(),
    "venv": sys.prefix != sys.base_prefix,
    "pytest": installed_version("pytest"),
    "numpy": installed_version("numpy"),
}
print(json.dumps(row, indent=2, sort_keys=True))
```

Expected form: a JSON object with the actual interpreter and library version values, or JSON `null` where no evidence is available. On a conventional CPython 3.13 build with the relevant flags exposed, expect `free_threaded_build: false` and `gil_enabled: true`; do not assume this for every runtime. A missing flag is not automatically false. An empty libc result is not evidence of compatibility with glibc or musl. `SOABI` can be unavailable, especially on platforms or implementations where it is not the relevant mechanism. The package metadata calls do not import NumPy or pytest. If both are absent the script still runs. Compare two interpreter executables and record their differences. If the interpreter lacks a probe, record unknown rather than making a claim from version alone.

### 3.3 Interpretation worked example

Suppose two services both say Python 3.13. One is conventional CPython x86-64 on a glibc Linux container; the other is a free-threaded CPython ARM64 process. The syntax floor may be the same. Native wheels selected for the two may be different, and one may not be available at all. The latter may require synchronization changes even if import succeeds. A version-only matrix would incorrectly merge these environments. Add a build and platform field and keep them as separate rows.

## 4. Package metadata and version constraints

### 4.1 Distribution versus import namespace

A distribution can provide multiple imports; a namespace package may be provided by multiple distributions. Import names do not have to match distribution names (`Pillow` and `PIL` are a familiar example). Some installed metadata may be stale or incomplete; editable installs may not report top-level mapping reliably. Use the distribution name for `importlib.metadata.version()` and `metadata()`. An import validates a different aspect of the environment. Avoid reading private or sensitive package configuration just to discover a version.

Common metadata fields:

| Field | Meaning | Usage |
|---|---|---|
| Name, Version | Distribution identity | evidence and resolver candidates |
| Requires-Python | Language-version constraint for this release | installer eligibility, no environment marker appended |
| Requires-Dist | Requirement entries for other distributions | dependencies and markers; multiple entries possible |
| Provides-Extra | Names of optional dependency feature sets | explicitly request optional sets when needed |
| Classifier | Descriptive classification | informational, not sufficient enforcement |
| Requires-External | External dependency hint | investigate OS or vendor libraries; not a complete solver |

In a `pyproject.toml`, project `requires-python`, `dependencies` and `optional-dependencies` become metadata through the build backend. Example (fictional dependency identifiers, for reading only, do not install):

```toml
[project]
name = "example-inference-report"
version = "1.0.0"
requires-python = ">=3.13,<3.15"
dependencies = ["example-metrics>=1.4,<2"]

[project.optional-dependencies]
fast = ["example-native>=2,<3"]
```

The upper bound here expresses a proposed lab release policy, not a general rule that every library should cap Python versions. A library may deliberately advertise an open-ended floor if it has a sensible compatibility policy; an application deployment lock is often narrower. `Requires-Python` communicates version eligibility to installers; it does not inspect the executing application's semantics. It cannot express conventional/free-threaded ABI or the complete OS matrix by itself. Do not use installer flags to bypass it in production. If an unsupported configuration is desired, select another release or evaluate a justified migration.

### 4.2 Inspect actual installed metadata

Standalone, standard library only:

```python
from importlib.metadata import PackageNotFoundError, distribution

for name in ("packaging", "numpy", "pytest", "c07-compat-not-installed-demo"):
    try:
        dist = distribution(name)
    except PackageNotFoundError:
        print(name, "not installed (or metadata not discoverable)")
        continue
    print(name, dist.version, "Requires-Python:", dist.metadata.get("Requires-Python"))
    requirements = dist.requires or []
    print("Declared requirement entries:", len(requirements))
    wheel = dist.read_text("WHEEL")
    if wheel is not None:
        print("Recorded wheel tags:", [line[5:] for line in wheel.splitlines()
                                      if line.startswith("Tag: ")][:8])
```

A `None` `Requires-Python` is unspecified, not a promise of every version. `dist.requires` returns declaration strings, not necessarily active or resolved dependencies (markers and extras matter). `WHEEL` records artifact metadata if present, not proof of which artifact was approved, cryptographic integrity, loader safety or full compatibility. Installed metadata is an observation of the current environment; consult release-specific published policy for external support. Do not print arbitrary metadata URLs or direct installation locations without checking for sensitive information.

### 4.3 Version specifiers (PEP 440 family)

| Specifier | Typical meaning for final releases |
|---|---|
| `>=1.4,<2` | lower bound inclusive, upper exclusive |
| `==1.4.2` | exact public release version match (with PEP 440 local-version rules) |
| `==1.4.*` | prefix match within a release series |
| `!=1.4.3` | exclude a particular release |
| `~=1.4.2` | compatible release range: >=1.4.2 and matching 1.4.* |
| `~=1.4` | >=1.4 and matching 1.* |

PEP 440 includes epochs, prereleases, postreleases, dev releases and local versions; do not implement a home-grown parser. Pre-release filtering can depend on the installer, specifier and explicit policy. A numeric constraint does not imply semantic versioning promises by a project; the library's actual release policy and tests matter. Pin exact versions for a reproducible application, but a reusable library usually declares a justified range so its consumers can resolve a shared graph. A pin without hashes can select different artifacts for the same version on different platforms. A matching version is necessary for many dependency decisions but never sufficient evidence of correctness.

If the trusted `packaging` library is already available, save this standalone example. Otherwise record it blocked; do not install it into a system interpreter merely to run this lesson.

```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version

policy = SpecifierSet(">=3.13,<3.15")
assert policy.contains("3.13.5")
assert policy.contains("3.14.0")
assert not policy.contains("3.15.0")
assert Version("3.9") < Version("3.13")
assert Version("2.0rc1") < Version("2.0")
assert SpecifierSet("~=1.4.2").contains("1.4.9")
assert not SpecifierSet("~=1.4.2").contains("1.5.0")
assert not SpecifierSet(">=3.13,<3.15").contains("3.14.0rc1", prereleases=False)
print("specifier checks passed")
```

The result verifies these specific specifier operations, not the existence of actual 3.14 interpreters. For release eligibility, Lesson 24.03 additionally checks release level and implementation; a specifier alone is not that policy. For example, a prerelease may be permitted by some resolver policies but excluded by a product policy.

## 5. Environment markers, extras and dependency graphs

### 5.1 Markers select conditional requirements

An environment marker is a packaging expression evaluated against environment data, not arbitrary Python code. It lets a declared requirement apply only to a relevant target. For example (fictional names):

```toml
[project]
name = "example-portable-client"
version = "1.0.0"
requires-python = ">=3.13"
dependencies = [
    "example-windows-helper>=2; sys_platform == 'win32'",
    "example-backport>=1; python_version < '3.14'",
]

[project.optional-dependencies]
fast = ["example-native>=2; implementation_name == 'cpython'"]
```

Here the Windows dependency is active only for the matching platform, and the backport only for a matching language series. The extra is requested explicitly, e.g. `example-portable-client[fast]`. This does not mean the optional dependency is required for the base package. `python_version` is major.minor; use `python_full_version` when a patch-specific condition really matters. `sys_platform` commonly reports `linux`, `win32` or `darwin`; `platform_system` commonly returns `Linux`, `Windows`, `Darwin`. `platform_machine` spellings differ; `AMD64` and `x86_64` may refer to equivalent processor families. `implementation_name` and `platform_python_implementation` use different naming conventions. Do not treat the general marker vocabulary as a comprehensive ABI/GPU/driver detector. Wheel tags and actual runtime probes are separate.

Standalone experiment (requires already installed `packaging`):

```python
from packaging.markers import default_environment
from packaging.requirements import Requirement

req = Requirement("example-helper>=2; sys_platform == 'win32' and python_version < '3.14'")
base = default_environment()
windows_313 = {**base, "sys_platform": "win32", "platform_system": "Windows",
               "python_version": "3.13", "python_full_version": "3.13.5"}
linux_313 = {**windows_313, "sys_platform": "linux", "platform_system": "Linux"}
windows_314 = {**windows_313, "python_version": "3.14", "python_full_version": "3.14.0"}
assert req.marker.evaluate(environment=windows_313)
assert not req.marker.evaluate(environment=linux_313)
assert not req.marker.evaluate(environment=windows_314)
assert req.specifier.contains("2.1")
print(req.name, req.specifier)
```

These are synthetic marker evaluations, not actual installations or complete emulations of the platforms. They change only fields relevant to this expression. A false marker is not a test failure; the dependency is inactive for that evaluated condition. Never evaluate markers with `eval()`. Use the packaging parser. In an actual resolved graph the chosen extras, marker context and target must be recorded. Do not assume a cross-platform download command automatically evaluates every marker as if running on the remote target; verify with the real interpreter and installer there.

### 5.2 Direct and transitive dependencies

```text
  report-app 1.0
     |-- metrics >= 1.4, < 2       (direct)
     |       `-- common >= 2, < 4  (transitive)
     `-- exporter >= 3, < 4       (direct)
             `-- common >= 3, < 5  (transitive)
```

In the example, for these selected versions and active edges, `common` must satisfy `>=2,<4` AND `>=3,<5`, i.e. `>=3,<4`. If available final releases are 2.9, 3.2 and 4.0, only 3.2 satisfies both. That does not prove its artifact supports the target. If exporter instead requires `common>=4`, the intersection with `common<4` is empty. A resolver may try alternative versions of exporter or metrics whose metadata changes the constraint graph. If none exist, resolution fails. It is not valid to ignore a requirement or install incompatible releases simply to make the command return zero.

The following exercise models one fixed set of constraints, not a resolver (requires `packaging`):

```python
from packaging.specifiers import SpecifierSet

versions = ["2.9", "3.2", "4.0"]
left = SpecifierSet(">=2,<4")
right = SpecifierSet(">=3,<5")
assert [v for v in versions if v in left and v in right] == ["3.2"]
conflict = SpecifierSet(">=4")
assert [v for v in versions if v in left and v in conflict] == []
print("fixed graph intersections checked")
```

### 5.3 Resolution mechanics and failure diagnosis

At an appropriate level, an installer obtains candidate distributions from configured sources, filters version constraints and Python requirements, checks artifact compatibility, reads dependency metadata, evaluates applicable markers, and selects a consistent set. When a later edge conflicts, a backtracking resolver may reconsider earlier choices. Resolution can be expensive: with k independent candidate choices and m versions each, there can be as many as m^k candidate combinations in a naive search. Actual algorithms prune invalid candidates, cache metadata and use heuristics; that expression is an illustrative upper-count for a simplified finite search, not a measured complexity claim for pip. A network failure, unavailable wheel, invalid metadata or genuine constraint conflict can each prevent resolution.

A constraints file narrows candidates of packages that are being installed; it does not request installation by itself. For example, `common==3.2` in constraints does not create a dependency edge. A requirements file can specify roots and constraints. A resolver may produce different solutions on different dates as available releases change. Resolve in a clean environment with declared sources and recorded tool version; avoid incidental installed packages influencing the result. A `--dry-run` installation report is a plan; it can still perform metadata preparation or downloads and may run build backend code for source candidates. Prefer approved wheels and `--only-binary=:all:` when you want to avoid source builds. In the lab we use local-only wheels and `--no-index`.

After installation, `python -m pip check` tests installed dependency requirements for consistency. It is a useful gate but not a wheel integrity verifier, OS library checker, full support-policy evaluator, test suite or proof of requested extras. Inspect exact installed versions and run imports and contracts after it. A nonzero result must be investigated, not hidden. For deeper diagnostics, `pip inspect` produces environment/distribution information; installation reports and direct URLs may contain private locations. Keep raw logs private and publish redacted summaries.

## 6. Reproducibility: requirements, constraints, locks and artifacts

### 6.1 Separate four records

| Record | Question answered | Example |
|---|---|---|
| Project requirements | What does the project need? | `numpy>=2,<3` when a fast extra is requested |
| Constraints | Which candidate versions may resolution select? | `numpy==2.3.5` for a particular release |
| Resolved lock / artifact plan | Which complete dependency set and artifacts are selected? | versions, environment conditions, file identities, digests |
| Installed inventory | What is actually present in the interpreter? | `importlib.metadata`, `pip freeze`, `pip inspect` |

An application should capture its complete transitive dependency graph, not just top-level pins. A lock can encode alternative platform-specific selections; an individual environment's realized set is normally a subset appropriate to that environment. `pip freeze` is an installed-environment snapshot, not a computed resolver lock. It can include unrelated packages, omit some tools by default, and may lack hashes or target conditions. `pip freeze --all` includes normally excluded bootstrap tools, but still does not become an independently verified lockfile.

The standardized `pylock.toml` format (PEP 751) is a lock representation with versioned structure, environment constraints and package artifact information. A tool-specific lock such as `uv.lock` has different semantics; do not rename one format into another. Use a tool version that supports the chosen format and its intended synchronization workflow. A multi-environment lock describes candidate choices across supported targets; it still needs actual per-target installs and tests. For example, a uv project can check its lock and sync with `uv sync --locked` (fail when the lock needs updating); run only in a trusted scratch project with an approved dependency source. Do not allow an implicit lock refresh during a release verification job. This is a workflow example, not a guarantee that every resolver can lock all target combinations. Detailed lock tooling belongs to Module 08.

### 6.2 Why hashes matter

Version equality alone does not uniquely identify a distribution file. A Linux wheel and a Windows wheel for the same release contain different bytes. An approved SHA-256 digest allows checking that the downloaded or selected file matches the reviewed artifact. It does not establish that the approved bytes are safe. Trust requires provenance, package-name and publisher verification, vulnerability review, release approvals and controlled sources. An attacker who can modify both a lock and an artifact can defeat a naive hash check. Keep the reviewed lock under version control and restrict who may modify it. Do not regenerate hashes to silence an unexplained mismatch.

A hash-pinned requirements file is a useful small-scope lock equivalent for a single artifact set, but lacks the full semantics of a multi-environment lock format. Every required package, including transitive dependencies, must be explicitly pinned and hash-approved for pip hash-checking mode. `--require-hashes` checks archives against the specified hashes, not runtime safety. `--no-index` disables index searching, not all possible network activity in arbitrary requirement files or builds: avoid direct remote URLs, use local wheels and trusted inputs, and enforce network restrictions where required. `--only-binary=:all:` avoids ordinary source-distribution selection. Build dependencies, toolchains, base image, OS libraries and interpreter versions may also need pinning for reproducible release artifacts.

### 6.3 Reproduce, do not just resolve again

```text
 approved input + resolver/tool version -> reviewed lock + wheelhouse
                                          |
                      fresh target environment + locked install
                                          |
                      compare installed set / run test commands
                                          |
                                  evidence for that row
```

Rebuilding the same source may create different archive bytes (timestamps, build versions, platform). A new digest is a new artifact identity even when the release number is unchanged. Reuse the reviewed wheels for a verification rerun, rather than replacing them silently. To demonstrate reproducible *installation*, you need identical approved input artifacts, compatible environment identity and a checked installed set. This is not a claim of reproducible binary builds or bit-for-bit identical environment directories.

## 7. Native extensions, ABI and wheel compatibility tags

### 7.1 Why binary compatibility exists

A Python function calls other Python code through language-level protocols. A native extension (e.g., a C/C++ or Rust component compiled into a `.so` or `.pyd`) must also interact with the loader, machine architecture, runtime libraries and the interpreter's binary interfaces. A binary compiled for a particular ABI cannot necessarily be loaded by another interpreter build. An import may fail even though the package's Python wrapper is syntactically valid. It may also succeed while a later native operation fails, produces incorrect results, or encounters a driver/runtime mismatch.

The API is the source-level contract; the ABI is the compiled interface contract. CPython's ordinary public ABI is generally compatible across a minor-release series when compiled compatibly; extensions using private internals or unstable interfaces cannot assume that guarantee. The CPython Limited API is a designated subset of C interfaces; extensions built against the corresponding Stable ABI may target multiple supported minor releases, subject to the chosen minimum version and platform/build constraints. A tag is a declaration, not an audit of whether the binary actually obeys that ABI. Do not assume conventional `abi3` wheels can be loaded by a free-threaded 3.13/3.14 interpreter. Support may evolve in later releases; verify the target toolchain and release. Module 22 owns wheel building in depth; Module 27 owns allocator/interpreter internals.

### 7.2 Read a wheel filename

General pattern: `distribution-version(-build)?-python_tag-abi_tag-platform_tag.whl` (the optional build tag is distinct from the interpreter build). The last three fields are a compatibility triple. Dots may compress multiple tags into one field. Filenames encode normalized distribution/version forms; use a packaging parser rather than manually splitting arbitrary filenames.

| Illustrative filename (not a real published artifact) | Interpretation |
|---|---|
| `example_demo-1.0-py3-none-any.whl` | Python 3; no specific Python ABI or platform claimed; still check metadata/source/behavior |
| `example_demo-1.0-cp313-cp313-win_amd64.whl` | conventional CPython 3.13 ABI; Windows x86-64 |
| `example_demo-1.0-cp313-cp313t-manylinux_2_28_x86_64.whl` | CPython 3.13 free-threaded ABI; Linux glibc-compatible platform floor and x86-64 |
| `example_demo-1.0-cp310-abi3-manylinux_2_17_aarch64.whl` | stable ABI targeting CPython 3.10 and compatible later conventional releases; Linux glibc platform floor and ARM64 |
| `example_demo-1.0-cp314-cp314-macosx_11_0_arm64.whl` | conventional CPython 3.14; macOS deployment floor and ARM64 |
| `example_demo-1.0-cp313-cp313-musllinux_1_2_x86_64.whl` | CPython 3.13; Linux musl 1.2 platform family and x86-64 |

A manylinux tag of `manylinux_2_28_x86_64` expresses a minimum compatible glibc version plus platform-policy constraints, not simply “runs on any Linux.” A musllinux wheel targets the corresponding musl family; it is not interchangeable merely because the OS name is Linux. A `linux_x86_64` tag alone does not make a manylinux portability promise. macOS deployment-target versions, universal binaries, Windows architecture and runtime DLLs, container base images, process architecture and CPU instruction features all matter. Native components may depend on SIMD instructions, BLAS implementations, OpenMP libraries, GPU driver/compute runtime and accelerator model. Wheel tags do not encode every such dimension. Do not guess CPU feature support from `x86_64`; consult release docs and execute a bounded representative workload on the actual deployment class. Avoid direct loading of arbitrary libraries for a compatibility exercise.

### 7.3 Inspect the current environment's accepted tags

If trusted `packaging` is available, run this standalone experiment. It parses fixed hypothetical filenames without downloading or importing any of them.

```python
from itertools import islice
from packaging.tags import sys_tags
from packaging.utils import parse_wheel_filename

ordered_tags = list(sys_tags())
accepted = set(ordered_tags)
print("First five current tags:", [str(tag) for tag in islice(ordered_tags, 5)])
examples = [
    "example_demo-1.0-py3-none-any.whl",
    "example_demo-1.0-cp313-cp313-win_amd64.whl",
    "example_demo-1.0-cp313-cp313t-manylinux_2_28_x86_64.whl",
    "example_demo-1.0-cp310-abi3-manylinux_2_17_aarch64.whl",
]
for filename in examples:
    name, release, build, wheel_tags = parse_wheel_filename(filename)
    matches = accepted & wheel_tags
    print(filename, "tag match:", bool(matches))
```

`sys_tags()` yields the tag preferences understood by the installed `packaging` implementation for the running environment. `parse_wheel_filename()` returns normalized name, version, optional build tuple and a set of parsed tags. `accepted & wheel_tags` checks whether any declared combination matches. The name `build` here is the optional wheel build tag, not a CPython free-threading flag. The actual installer's vendored tag implementation may differ; record installer version and compare with its candidate selection. `python -m pip debug --verbose` can show supported tags but its diagnostic format is not a stable automation API. Use the real installer for final acceptance. `parse_wheel_filename` can raise `InvalidWheelFilename`; handle invalid input explicitly in a real inspection tool. Do not infer that a missing file exists from a matching synthetic filename.

With T supported tags and W wheel tags, a hash-set intersection is typically proportional to the smaller set for membership probing, after building the sets in O(T+W) expected time and space. Real tag calculation and Python hashing introduce additional costs. For a few hundred or thousand local tags, this is a lightweight check; do not enumerate unbounded artifact catalogs or download files just to check names. Tag matching is a filter, not a benchmark or an installation test.

### 7.4 When no appropriate wheel is available

First establish whether the requested release exists for the target Python version and whether an approved artifact has matching tags. Check index access, project metadata, environment markers and source policy. Choose one of the following explicit decisions:

- Select a documented, maintained dependency version that has a suitable approved wheel and passes tests.
- Disable a truly optional backend and preserve a tested pure-Python contract.
- Narrow the platform/build support policy and communicate it clearly.
- If business requirements justify it, plan a trusted native build using a vetted toolchain, audited source and separate artifact qualification (Module 22). Do not do this automatically during learner verification.

A source distribution is not a fallback to execute indiscriminately. Build hooks run code and can require additional dependencies; toolchain, system headers, compiler and native libraries can make the result environment-specific. Do not use `--no-deps`, `--ignore-requires-python`, editing wheel tags, or forcing an incompatible shared library to claim support. An intentional no-dependency build of known local source for the lab is different from bypassing application dependency verification.

## 8. Conventional, free-threaded and optional interpreter builds

Python 3.13 introduced an experimental free-threaded CPython build (PEP 703); 3.14 advances it to supported optional status (PEP 779). This does not mean all 3.14 interpreters are free-threaded or that a package supports free threading because it advertises Python 3.14. Conventional CPython remains a distinct build. Build configuration and current runtime GIL state are separate facts. Some extensions may enable the GIL at import when used with a free-threaded interpreter under default behavior. A free-threaded build can also run with the GIL enabled under supported runtime controls. Forcing it disabled does not establish thread safety; never force a setting merely to make a compatibility row green.

`sysconfig.get_config_var('Py_GIL_DISABLED') == 1` identifies the CPython build configuration on relevant versions; `sys._is_gil_enabled()` is a CPython-specific runtime probe in supported versions. Both should be interpreted within their documented implementation/version scope, and unknown values must remain unknown. Optional debug/JIT builds may impose additional constraints; record capability and build identity separately from Python version. Do not assume optional JIT presence implies enabled execution or portable ABI. See Module 27 for runtime internals and optional-build investigation.

```text
 free-threaded build? ---- no ----> conventional or other configuration
          |
         yes
          |
 initial GIL state -> import trusted required extensions -> GIL state again
          |                                               |
          +--------------- actual workload tests ---------+
```

| Observed build/state | Interpretation |
|---|---|
| conventional flag false; GIL true | conventional CPython on this inspected build |
| free-threaded flag true; GIL false before and after required imports | observed disabled state at these points, not proof of thread safety |
| free-threaded flag true; GIL true after import | runtime may be GIL-enabled; inspect settings and import warning; do not mark a required GIL-disabled row passed |
| absent flag or probe | evidence unknown; do not promote to a known build state |

For a supported free-threaded workload, test required libraries on the exact build, record GIL state after imports and meaningful workload, inspect warnings and explicitly test thread safety of shared mutable state with bounded deterministic synchronization. A conventional test suite is not enough. NumPy has build- and version-dependent threading support; even when many native operations release the GIL, shared mutation needs application-level synchronization. Never present disabling the GIL as a universal speed improvement. Compare equivalent workloads with representative data and a defined metric only after correctness is established. Do not run concurrency stress experiments against production data; the guided lab is single-threaded and does not certify a free-threaded row.

## 9. Designing a supported-runtime and supported-library matrix

### 9.1 Define identity before statuses

A useful row key includes at least: application release or source commit, interpreter implementation/version/patch, build flavor, OS/version or image digest, process architecture, selected dependency set (including extra/backend), artifact identity and test suite revision. A native service may add libc version, vendor libraries, CPU feature class, GPU driver/runtime and device family. A version series is a *policy target*, not a substitute for the observed exact patch. Two runs of the same row can strengthen repeatability but do not create two distinct platforms. A test suite change or artifact change invalidates the previous proof for the new row, even if the display version is unchanged.

For planning, write a compact policy table first. The following is a proposed example consistent with 24.03, not actual support declarations for a real project. Each target below expands into exact execution rows after interpreters, artifacts and dependencies are chosen.

| Target | Implementation/build | OS/architecture | Backend | Policy intent | Initial evidence |
|---|---|---|---|---|---|
| A | CPython 3.13 conventional | Linux x86-64 | pure | required baseline | unverified |
| B | CPython 3.14 conventional | Linux x86-64 | pure | required migration target | unverified |
| C | CPython 3.13 conventional | Windows x86-64 | pure | required if serving Windows | unverified |
| D | CPython 3.14 conventional | Windows x86-64 | pure | required if serving Windows | unverified |
| E | CPython 3.15 conventional | Linux x86-64 | pure | evaluation only | unverified; not promised |
| F | CPython 3.15 conventional | Windows x86-64 | pure | evaluation only | unverified; not promised |
| G | CPython 3.13 conventional | Linux x86-64 | native NumPy | optional evaluation | unverified |
| H | CPython 3.14 free-threaded | Linux x86-64 | native NumPy | optional investigation | unverified; not promised |
| I | PyPy (appropriate language release) | platform to be selected | pure | outside current policy | unsupported by application policy |
| J | CPython 3.14 conventional | Linux ARM64 | native | potential future target | unsupported by current policy |

For E/F, the example package in this lab deliberately rejects 3.15 with `Requires-Python`. A 3.15 evaluation therefore requires a separate approved candidate with a revised metadata policy after review, not bypassing the installer gate. The policy is narrower than upstream Python maintenance. If the user base or package availability changes, review the policy with stakeholders; do not call a runtime “unsupported by Python” solely because it is outside your application's policy.

### 9.2 Library-specific matrix

For every direct dependency and material transitive/native dependency, record exact release, declared Python requirement, documented implementation/platform/build support (source and date), active marker/extra, approved artifact and test outcomes. Example plan (synthetic scale package; NumPy release chosen for the lab, not a statement about the latest available release):

| Component | Requested constraint | Selected release | Role | Target-specific evidence required |
|---|---|---|---|---|
| `c07-compat-preprocess` | `==1.0.0` | 1.0.0 | application fixture | metadata, local wheel hash, tests |
| `c07-compat-scale` | `>=1,<2` | 1.0.0 | runtime dependency | resolver and artifact evidence, clipping behavior |
| NumPy | `==2.3.5` with `fast` extra | 2.3.5 if eligible | optional native | release docs, wheel/tag, import, parity, GIL state |
| pip / build backend | recorded versions | exact observed | tooling | record but do not confuse with app requirements |

Use a separate library matrix per environment or join on a unique row ID. A single column “NumPy: yes” cannot tell you which release, wheel, platform, ABI or API was exercised. An extra declaration means the resolver can request that dependency set; it does not establish that the library's optional path was tested. For a missing package, mark missing or blocked rather than interpreting a skipped native test as a passing native backend. Documented support may be unknown even after a test passes: a locally working unsupported configuration is not a vendor guarantee.

### 9.3 Evidence statuses and acceptance rules

Use orthogonal policy and evidence columns. A possible evidence vocabulary:

- `verified`: all required stages were observed passing for the identified row, with actual logs and independently reviewed scope.
- `failed`: a required check ran and failed (record first failure and subsequent checks not run); not automatically an unsupported policy decision.
- `blocked`: a required check could not run, e.g. target interpreter or wheel unavailable; record the reason and owner.
- `unverified`: not yet run, insufficient evidence, stale evidence or skipped without coverage.
- `unsupported`: application policy excludes the configuration; not necessarily a technical failure. Retain any observed failure separately from the policy.

A known failing required check must not disappear when another step is blocked. An explicit unsupported policy row must not be promoted by a local smoke test. A documented support cell is separate from this classification. “Partially verified” may be a useful description of individual stages, but cannot stand for a final verified row. Evidence should include exact commands, return codes, actual log paths or IDs, test count and any skipped required tests, observed versions, artifact digests and known limitations. Use a trusted runner, record expected outputs before executing, and verify actual report claims against the logs; arbitrary user-entered text cannot certify tests.

### 9.4 Matrix size, coverage and risk-based selection

With 3 language series, 2 OSes, 2 processor architectures, 2 build flavors and 2 backend choices, a naive Cartesian matrix has `3 * 2 * 2 * 2 * 2 = 48` cells. Add 3 dependency-version scenarios and the count becomes 144. Some combinations are impossible or out of policy; remove them deliberately and retain the rationale. Each required full row must be tested. Pairwise or representative sampling may guide optional investigation, but cannot replace a promised full configuration. At a measured or estimated 2 minutes per row, 12 serial rows need about 24 minutes; 4 parallel workers could ideally reduce wall time to 6 minutes, ignoring setup, scheduling, resources and variation. This is arithmetic, not an actual performance measurement. Keep a bounded mandatory matrix and periodic expanded runs rather than unbounded jobs.

Track denominator explicitly: if 4 required rows exist, 2 verified, 1 failed and 1 blocked, the verified required-row coverage is 2/4 = 50%, not 2/2 = 100%. Do not use a high coverage percentage to override a missing or failing mandatory configuration. Evaluation-only and unsupported rows are reported separately. A test method repeated on the same host is not another required row.

### 9.5 CI verification design

Use a real runner or disposable machine for each promised OS/architecture/build/series. A matrix in YAML defines planned jobs, not proof of their execution. The runner must assert its actual environment identity before collecting evidence; a Linux x86-64 runner cannot become Windows ARM64 through a label. Use a pinned, reviewed interpreter provisioning mechanism, dependency-lock/artifact retrieval policy, and trusted tool versions. Store logs in access-controlled artifacts, redacting tokens, private indexes and filesystem information when sharing. Keep required and evaluation jobs distinct. Run all required rows even if one fails when practical (disable fail-fast for matrix jobs), but make any required row failure or blocked job stop release approval.

Illustrative runner-neutral matrix manifest (not a complete hosted CI workflow):

```yaml
required:
  - id: linux-py313-pure
    os: Linux
    arch: x86_64
    python_series: '3.13'
    build: conventional
    backend: pure
  - id: linux-py314-pure
    os: Linux
    arch: x86_64
    python_series: '3.14'
    build: conventional
    backend: pure
evaluation:
  - id: linux-py315-candidate
    os: Linux
    arch: x86_64
    python_series: '3.15'
    build: conventional
    backend: pure
```

Extend this manifest with Windows rows if required; supply exact patch/image and artifact set during provisioning. For each row execute: identity check, resolution/locked install, dependency consistency, compilation/import, smoke, warnings-as-errors or documented intentional warning checks, regression and required operational tests, evidence upload and result aggregation. If test collection skips a required path, fail or block the row. Cache approved wheels or downloads keyed by lock, interpreter/build and platform; never reuse an unverified virtual environment across different rows. Pin security-reviewed CI actions and restrict permissions. Hosted CI setup and release automation are owned by Modules 20 and 22; the lesson's manifest is a planning input, not an executed hosted pipeline.

## 10. Guided lab — offline ML preprocessing compatibility qualification

### 10.1 Problem, objectives and architecture

**Difficulty:** Intermediate to advanced compatibility engineering. **Prerequisites:** Sections 1–9 and the environment, packaging and testing lessons. **Purpose:** Demonstrate actual dependency resolution, clean installation and exact behavioral verification for a simple library with a pure path and an explicitly chosen native path. Separate source code, declared dependencies, wheel artifacts, runtime identity and test evidence. Do not confuse a successful fixture with a production support commitment.

Build a preprocessing function `preprocess(scores, *, backend='pure')` that clips integer model scores into `[0, 100]`, preserving order and length. Use a local runtime dependency for the pure path, and an optional NumPy backend that performs equivalent clipping. Both backends must obey the same input contract. Exact output equality is appropriate here because inputs are bounded integers; floating-point algorithms require different, domain-justified comparison tolerances. No actual model, personal data, GPU or external service is required.

| Contract item | Requirement |
|---|---|
| Input | exact built-in list; length 0–10,000; exact built-in integers in [-1,000,000, 1,000,000] |
| Output | fresh list of built-in ints; each in [0,100]; original unchanged |
| Backend | exact string `pure` or `numpy`; invalid choice raises `ValueError` |
| Invalid container / element | `TypeError`; reject bool, float, subclasses and arbitrary iterable |
| Invalid size / range | `ValueError`; validate before numerical conversion or backend import |
| Missing optional package | explicit import failure when requested; pure backend independent |
| Operational limits | at most 10,000 integers, no I/O in function, no untrusted dynamic imports |

This deliberately strict domain avoids overflow when converting to NumPy `int64` and avoids accidental user-defined code from custom iterables or integer subclasses. The exact input restrictions are an educational choice; production APIs should define appropriate types and validation according to consumers. No silent truncation or conversion of booleans is permitted. The pure dependency is purposefully tiny so packaging evidence is visible without teaching a full packaging project. `pure` is the default regardless of whether NumPy happens to be installed, preventing accidental backend drift. If native support is required in a row, an unavailable native dependency is a failure/blocker, not permission to silently fall back.

```text
       preprocess(scores, backend)
                   |
             validate input
                   |
     +-------------+-------------+
     |                           |
  pure (default)             numpy (explicit)
     |                           |
 c07-compat-scale 1.0     trusted optional NumPy
     |                           |
     +---------- list[int] ------+
```

### 10.2 Scratch layout and source files

Create a new empty directory `compat-lab` outside the permanent curriculum tree; use it as working directory. Create `scale/` and `preprocess/` subdirectories. The following filenames refer to scratch implementation files only. The two local distribution names are synthetic; never search public indexes for them. Do not publish them. Save each complete code block into its named file exactly, using UTF-8.

```text
compat-lab/
├── scale/
│   ├── pyproject.toml
│   └── c07_compat_scale.py
├── preprocess/
│   ├── pyproject.toml
│   └── c07_compat_preprocess.py
├── test_core.py
├── test_native.py
├── lock_local.py
├── evidence_gate.py
├── test_evidence.py
└── runtime_probe.py             # copy Section 3.2
```

`scale/pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"

[project]
name = "c07-compat-scale"
version = "1.0.0"
requires-python = ">=3.13,<3.15"

[tool.setuptools]
py-modules = ["c07_compat_scale"]
```

`scale/c07_compat_scale.py` (domain helper; the caller guarantees validated integers):

```python
def clamp_score(value):
    return min(100, max(0, value))
```

`preprocess/pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"

[project]
name = "c07-compat-preprocess"
version = "1.0.0"
requires-python = ">=3.13,<3.15"
dependencies = ["c07-compat-scale>=1,<2"]

[project.optional-dependencies]
fast = ["numpy==2.3.5"]

[tool.setuptools]
py-modules = ["c07_compat_preprocess"]
```

The optional extra pin is intentional for this finite lab. A production reusable library would normally consider a tested compatible range instead of an unnecessary exact runtime dependency pin; deployment locks can pin the resolved version. The metadata admits 3.13 and 3.14 language series, not all implementation/build/platform combinations. The 3.15 evaluation target needs a separately reviewed metadata change. Local builder version must be recorded; `--no-build-isolation` later assumes build requirements already satisfied and does not itself install or validate them.

`preprocess/c07_compat_preprocess.py`:

```python
from c07_compat_scale import clamp_score

MAX_ITEMS = 10_000
MAX_ABS_SCORE = 1_000_000


def preprocess(scores, *, backend="pure"):
    if type(backend) is not str or backend not in ("pure", "numpy"):
        raise ValueError("unknown backend")
    if type(scores) is not list:
        raise TypeError("scores must be a list")
    if len(scores) > MAX_ITEMS:
        raise ValueError("too many scores")
    for value in scores:
        if type(value) is not int:
            raise TypeError("scores must contain exact integers")
        if not -MAX_ABS_SCORE <= value <= MAX_ABS_SCORE:
            raise ValueError("score outside accepted range")

    if backend == "pure":
        return [clamp_score(value) for value in scores]

    # Only this fixed, trusted optional import is permitted.
    # Preserve a missing/broken dependency failure; never silently change backend.
    import numpy as np
    array = np.asarray(scores, dtype=np.int64)
    return np.clip(array, 0, 100).tolist()
```

Walkthrough: reject an unknown backend first; validate container and maximum size; scan every value for exact type and range; then call the selected implementation. For `[-3, 20, 120]`, the pure path yields `[0, 20, 100]`. Native conversion produces a three-element array of signed 64-bit integers; clipping and `.tolist()` produce the same values as built-in Python integers. The original list is not mutated. Empty input yields an empty result on both paths. For n values, validation and clipping have O(n) time and O(n) output storage; the native path also creates array buffers, and may allocate additional temporary memory. The 10,000-element int64 data buffer alone is 80,000 bytes (not total process memory or total array memory). Native vectorization may help large numerical operations but this function includes conversion, Python validation and output allocation. There is no claim that NumPy is faster here. Do not pass a list being concurrently mutated by another thread; this API assumes stable caller-owned input during the call.

### 10.3 Baseline and independent test oracles

`test_core.py` (standard library; run in clean environment after installing wheels):

```python
import importlib.util
import unittest
from importlib.metadata import version
from c07_compat_preprocess import preprocess


class CoreTests(unittest.TestCase):
    def test_expected_distribution_versions(self):
        self.assertEqual(version("c07-compat-preprocess"), "1.0.0")
        self.assertEqual(version("c07-compat-scale"), "1.0.0")

    def test_clip_golden(self):
        self.assertEqual(preprocess([-1, 0, 1, 99, 100, 101]),
                         [0, 0, 1, 99, 100, 100])

    def test_order_and_repeated_values(self):
        self.assertEqual(preprocess([80, 10, 80]), [80, 10, 80])

    def test_empty_new_list(self):
        source = []
        result = preprocess(source)
        self.assertEqual(result, [])
        self.assertIsNot(result, source)

    def test_no_mutation(self):
        source = [-2, 3, 200]
        result = preprocess(source)
        self.assertEqual(source, [-2, 3, 200])
        self.assertEqual(result, [0, 3, 100])
        self.assertIsNot(result, source)
        self.assertTrue(all(type(x) is int for x in result))

    def test_exact_range_boundaries(self):
        self.assertEqual(preprocess([-1_000_000, 1_000_000]), [0, 100])

    def test_maximum_size(self):
        result = preprocess([101] * 10_000)
        self.assertTrue(result == [100] * 10_000, "large fixture values mismatch")

    def test_oversized(self):
        with self.assertRaises(ValueError):
            preprocess([1] * 10_001)

    def test_invalid_container(self):
        for value in ((1, 2), "123", None, {1: 2}):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    preprocess(value)

    def test_invalid_element(self):
        for value in (True, False, 1.0, "1", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    preprocess([value])

    def test_invalid_range(self):
        for value in (-1_000_001, 1_000_001):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    preprocess([value])

    def test_unknown_backend(self):
        for value in ("auto", "pandas", None, True):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    preprocess([1], backend=value)

    def test_native_absent_in_clean_pure_row(self):
        # This suite belongs to the deliberately NumPy-free environment.
        self.assertIsNone(importlib.util.find_spec("numpy"))
        with self.assertRaises(ModuleNotFoundError) as caught:
            preprocess([1], backend="numpy")
        self.assertEqual(caught.exception.name, "numpy")
        self.assertEqual(preprocess([1]), [1])

    def test_validate_before_import(self):
        with self.assertRaises(TypeError):
            preprocess([True], backend="numpy")


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

The final two tests deliberately require a NumPy-free environment: this is a baseline contract for the pure path, not a suite to run in a native-enabled row. The expected values are independently written, not calculated by calling the implementation under test. `assertRaises` checks meaningful failures, and the missing optional import test verifies the exact missing module name instead of swallowing unrelated `ImportError`. For the largest list fixture, use a strict Boolean equality assertion with a bounded diagnostic message instead of generating a full list diff on failure; this does not weaken the equality requirement. The tests are not exhaustive; add property-based or golden fixtures later where justified. Use test runners in normal optimization settings; tests should not rely on disabled production assertions.

### 10.4 Build the two local wheels without downloading anything

Preflight: choose a known trusted builder interpreter in which pip and a compatible setuptools are already installed, e.g. an existing disposable build environment. `python` below refers to this chosen executable; confirm it with `python -VV` and the local path. Verify the existing setuptools version using metadata or `python -m pip show setuptools`; if insufficient, do not install unreviewed tooling or fall back to internet resolution. Run all commands in the new `compat-lab` working directory, never from an existing project containing unrelated code. Keep build output private and check its return code. Do not proceed after any command fails except the explicitly expected negative experiments. Use `python -m pip --isolated --disable-pip-version-check` to reduce user configuration influence; check system config and network restrictions as needed. Only local project sources are passed; no remote references are used.

```bash
python -VV
python -m pip --version
python -m pip show setuptools
python -m compileall -q scale preprocess
python -m pip --isolated --disable-pip-version-check wheel --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./scale ./preprocess
```

`--no-deps` here is appropriate because the command builds each of the two explicitly named local projects rather than installing the application; the installer must resolve/check the graph later. `--no-build-isolation` uses the already-vetted build environment; it is not a way to avoid validating required build tooling. `--no-index` prevents selecting index candidates. The two expected filenames are `c07_compat_scale-1.0.0-py3-none-any.whl` and `c07_compat_preprocess-1.0.0-py3-none-any.whl`. If an unexpected artifact is produced, inspect the cause before updating any expected filename. Check `wheelhouse` contains only those two local outputs. A successful build does not certify installability or behavior.

### 10.5 Generate a small hash-approved lock

`lock_local.py` calculates hashes for the exact two locally built fixture artifacts. Review both files and the build output before generating this teaching lock. In production the approver is independent of an untrusted downloader; do not automatically bless unknown artifacts. The script requires a dedicated directory and limits each archive to 1 MiB before hashing.

```python
from hashlib import sha256
from pathlib import Path

wheelhouse = Path("wheelhouse")
artifacts = {
    "c07-compat-preprocess": "c07_compat_preprocess-1.0.0-py3-none-any.whl",
    "c07-compat-scale": "c07_compat_scale-1.0.0-py3-none-any.whl",
}
if not wheelhouse.is_dir():
    raise ValueError("missing wheelhouse")
if {p.name for p in wheelhouse.iterdir()} != set(artifacts.values()):
    raise ValueError("unexpected wheelhouse contents")
lines = []
for name, filename in sorted(artifacts.items()):
    path = wheelhouse / filename
    if path.is_symlink() or not path.is_file() or path.stat().st_size > 1_048_576:
        raise ValueError(f"unexpected artifact: {filename}")
    digest = sha256(path.read_bytes()).hexdigest()
    lines.append(f"{name}==1.0.0 --hash=sha256:{digest}")
Path("requirements.lock").write_text("\n".join(lines) + "\n", encoding="utf-8")
print("locked two local wheel identities")
```

Run `python lock_local.py`. Inspect the file; it contains two pinned entries and actual SHA-256 hashes. Do not use placeholder hashes. This lock intentionally covers only the pure row and the two project dependencies; builder and pip versions are tracked separately. It does not lock NumPy or an entire OS image. Preserve the same `wheelhouse` and `requirements.lock` for the reinstall experiment. Regenerating the lock on every run would defeat the verification exercise.

### 10.6 Resolve, install and verify in a fresh target environment

Use the actual target interpreter to create a fresh venv without inherited site packages. For POSIX, if the desired target is the chosen `python` command:

```bash
python -m venv .venv-pure
.venv-pure/bin/python -VV
.venv-pure/bin/python -m pip --version
.venv-pure/bin/python runtime_probe.py > runtime-before.json
.venv-pure/bin/python -m pip --isolated --disable-pip-version-check install --dry-run --ignore-installed --report resolve.json --no-index --only-binary=:all: --find-links wheelhouse "c07-compat-preprocess==1.0.0"
.venv-pure/bin/python -m pip --isolated --disable-pip-version-check install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r requirements.lock
.venv-pure/bin/python -m pip --disable-pip-version-check check
.venv-pure/bin/python -I -c "from c07_compat_preprocess import preprocess; print(preprocess([-3,20,120]))"
.venv-pure/bin/python -I -W error test_core.py
.venv-pure/bin/python runtime_probe.py > runtime-after.json
.venv-pure/bin/python -m pip freeze --all > installed.txt
```

On Windows PowerShell, replace `.venv-pure/bin/python` with `& .\.venv-pure\Scripts\python.exe` in each command, and use a trusted actual target executable (for example the installed Python 3.13 executable) to create the venv. Native PowerShell does not use POSIX path syntax; choose the correct executable and capture output with its own redirection. Check `$LASTEXITCODE` after each native command; in POSIX inspect `$?` immediately or use a controlled fail-fast script. If your OS's venv lacks pip bootstrapping, mark that row blocked and obtain a trusted provisioning path; do not modify system Python to repair it.

Predict outcomes before execution:

1. `resolve.json` should name both the root and its runtime dependency; the optional extra was not requested. The report is a resolution plan only.
2. Hash-checked installation must select both approved wheels. `pip check` should report no broken requirements for this deliberately minimal environment.
3. The smoke result should be `[0, 20, 100]`. `-I` helps prevent a working-directory source file or `PYTHONPATH` from masquerading as an installed distribution; it is not a sandbox. The test file imports the installed modules and verifies exact versions.
4. All 14 test methods should pass without skipped required tests, including the deliberate missing optional package. Capture actual exit codes and logs; don't label a row verified solely because the expected text is shown here.
5. Record `installed.txt`, the selected wheel hashes, test source/revision, exact interpreter and OS/build. The target's own tool version may differ from the builder's; both matter. Keep raw `resolve.json` local, as file URLs may disclose paths.

To reproduce installation, create another new venv `.venv-replay` using the same target interpreter. Repeat the hash-checked installation, `pip check`, isolated smoke and tests without rebuilding or regenerating the lock. Compare the two application package versions and the original artifact hashes. `pip freeze --all` can differ if bootstrap tool versions differ; investigate or record separately. A successful replay shows that this approved local artifact set can be installed twice on this runtime, not that other OSes or native wheels are compatible. Execute the same steps using an actual 3.14 runtime if available; otherwise mark that row blocked.

### 10.7 Negative dependency and integrity checks

Create `conflict.txt` containing exactly `c07-compat-scale>=2` (UTF-8). In the pure target, run a dry resolution with `--ignore-installed` to avoid interpreting the existing installed set as the new plan:

```bash
.venv-pure/bin/python -m pip --isolated --disable-pip-version-check install --dry-run --ignore-installed --no-index --only-binary=:all: --find-links wheelhouse -c conflict.txt "c07-compat-preprocess==1.0.0"
```

Expected **nonzero** exit because the root requires `scale>=1,<2` while the explicit constraint demands `>=2`. Record the actual resolver diagnostic; no compatible graph exists with those inputs. Do not “fix” it by disabling dependency installation.

Next use a deliberately incorrect hash in a separate copied lock, leaving the real lock intact. From the scratch directory run the following fixed script, saved as `make_bad_lock.py`:

```python
from pathlib import Path
import re

original = Path("requirements.lock").read_text(encoding="utf-8")
bad, count = re.subn(r"sha256:[0-9a-f]{64}", "sha256:" + "0" * 64,
                     original, count=1)
if count != 1 or bad == original:
    raise ValueError("expected one changed hash")
Path("bad.lock").write_text(bad, encoding="utf-8")
```

Create a new `.venv-negative` (or use a clean disposable environment with the same interpreter). Run the following, expecting nonzero due to the bad digest:

```bash
python make_bad_lock.py
python -m venv .venv-negative
.venv-negative/bin/python -m pip --isolated --disable-pip-version-check install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r bad.lock
```

If the failure is unrelated (e.g. venv creation failed), the negative control has not established hash enforcement. Read the diagnostic; verify it identifies the digest mismatch. Do not reuse the negative environment for release verification. Do not change real artifact bytes or regenerate approved hashes. Restore the workflow with the unchanged original lock. This is a controlled integrity check, not a simulated attack against a third party.

### 10.8 Optional native-backend evidence

Only attempt this part if you have a trusted NumPy 2.3.5 installation or approved compatible wheel and a separate authorized environment. The version is a lab fixture; it is not the latest-version recommendation. Never install NumPy by guessing a package source, running a random source build or modifying the system environment. Prefer a clean native venv created with the actual target interpreter, a reviewed lock for the full graph including the `fast` extra, approved NumPy artifact and hash, and `pip check`. If no approved native artifact exists, a disposable venv with `--system-site-packages` may inherit a known trusted existing installation to demonstrate parity, but that is an **inherited-environment experiment**, not clean native resolution/install evidence. Use a fresh inherited venv only with a vetted base interpreter installation; record all inherited-package limitations. A venv created from another venv does not necessarily inherit that outer venv's packages: inspect the actual new environment before assuming the desired NumPy release is present. Avoid running either native suite on a shared system interpreter directly.

Install the two local wheels with the original pure lock in the selected native venv. For a clean full native row, include the NumPy lock and explicitly resolve/install the `fast` extra with all pins and hashes; verify the chosen artifact/tag and actual installed set. For the inherited experiment do not pretend that installing the pure lock installs the native extra. The following optional commands assume the parent already has trusted NumPy 2.3.5:

```bash
python -m venv --system-site-packages .venv-native-observe
.venv-native-observe/bin/python -m pip --isolated --disable-pip-version-check install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r requirements.lock
.venv-native-observe/bin/python -m pip --disable-pip-version-check check
.venv-native-observe/bin/python -I -c "from importlib.metadata import version; print(version('numpy'))"
.venv-native-observe/bin/python -I -W error test_native.py
```

Do not ignore a `pip check` failure. If it fails, diagnose inherited conflicts and classify the native row as failed or incomplete; a separately authorized parity experiment can still be recorded as scoped evidence, but cannot override that failed gate. For Windows use the corresponding Scripts executable. Stop before the parity test if the preflight shows a different NumPy version. The native test code refuses to silently skip missing or wrong versions. `test_native.py`:

```python
import json
import sys
import unittest
from importlib.metadata import version


def gil_enabled():
    probe = getattr(sys, "_is_gil_enabled", None)
    return probe() if sys.implementation.name == "cpython" and callable(probe) else None


if version("numpy") != "2.3.5":
    raise RuntimeError("this optional experiment requires the recorded NumPy release")
before = gil_enabled()
import numpy as np
from c07_compat_preprocess import preprocess
print(json.dumps({"numpy": np.__version__, "gil_before_import": before,
                  "gil_after_import": gil_enabled()}), flush=True)


class NativeTests(unittest.TestCase):
    def test_version_identity(self):
        self.assertEqual(np.__version__, "2.3.5")
        self.assertEqual(version("c07-compat-preprocess"), "1.0.0")
        self.assertEqual(version("c07-compat-scale"), "1.0.0")

    def test_golden_values(self):
        self.assertEqual(preprocess([-1, 0, 50, 100, 101], backend="numpy"),
                         [0, 0, 50, 100, 100])

    def test_equivalence(self):
        for scores in ([], [0], [200, -5, 8], [-1_000_000, 1_000_000],
                       list(range(-100, 201)), [50] * 10_000):
            with self.subTest(size=len(scores)):
                self.assertTrue(preprocess(scores, backend="numpy") == preprocess(scores),
                                "backend outputs differ")

    def test_exact_output_type_and_no_mutation(self):
        original = [-2, 3, 101]
        output = preprocess(original, backend="numpy")
        self.assertIs(type(output), list)
        self.assertTrue(all(type(item) is int for item in output))
        self.assertEqual(original, [-2, 3, 101])
        self.assertIsNot(output, original)

    def test_invalid_input_matches_pure_contract(self):
        for scores, error in (([True], TypeError), ((1,), TypeError),
                              ([1_000_001], ValueError), ([0] * 10_001, ValueError)):
            with self.subTest(error=error):
                with self.assertRaises(error):
                    preprocess(scores, backend="numpy")


if __name__ == "__main__":
    result = unittest.TextTestRunner(verbosity=2).run(
        unittest.defaultTestLoader.loadTestsFromTestCase(NativeTests))
    print(json.dumps({"gil_after_workload": gil_enabled()}), flush=True)
    raise SystemExit(0 if result.wasSuccessful() and not result.skipped else 1)
```

If a trusted existing **disposable** virtual environment already has NumPy 2.3.5 but its base installation does not, an alternative scoped experiment can keep that environment unchanged. Install only the two reviewed local wheels into a new scratch target directory, not its site-packages. Use the existing trusted interpreter for a separate process and add that fixed, controlled directory to its import path. Do not point this at a directory supplied by a user or at an existing populated target. This deliberately tests a combination of existing native installation and local fixture artifacts; it is not a clean native lock/install row. Run from the scratch directory with the explicitly selected existing interpreter (not system Python):

```bash
python -I -c "from importlib.metadata import version; print(version('numpy'))"
python -m pip --isolated --disable-pip-version-check install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes --target native-target -r requirements.lock
python -I -W error -c "import runpy, sys; sys.path.insert(0, 'native-target'); runpy.run_path('test_native.py', run_name='__main__')"
```

The first command must identify exactly 2.3.5. The final process imports only the fixed authored fixture code from the newly installed target and the already-vetted NumPy from its ordinary environment. The import-path change is limited to that process; it does not alter interpreter configuration permanently. `-I` reduces ambient path injection but is not a sandbox. Keep the existing environment's dependency consistency result separate, and never call this a clean native install or hash-verified NumPy artifact. Delete the scratch target after capturing evidence. If the required package or trusted environment is missing, stop and mark native verification blocked.

Check metadata, `np.__version__`, GIL observations and actual test outcome. A GIL-enabled result is expected on a conventional CPython build. This test does not claim to detect GIL state transitions between probe points or prove concurrency safety; free-threaded rows require additional checks. The native path is exercised with bounded, synthetic integers and no shared mutable state. Do not treat parity alone as clean dependency resolution or vendor support. A new NumPy version or wheel requires a new row with evidence. Keep native outputs separate from the pure baseline and record which source/install method was used.

### 10.9 Evidence gate: classify a row without confusing it with policy

The following small pure function demonstrates classification of already-reviewed evidence. It never runs subprocesses or accepts self-attested results as proof. A caller must independently authenticate logs, the exact row identity and the required stages before passing the statuses. A production evidence service should join on immutable artifact and test revision IDs, validate runner identities and retain signed or otherwise controlled evidence; this lab does not implement that service. We deliberately keep the rule deterministic and testable.

`evidence_gate.py`:

```python
STAGES = ("identity", "resolution", "install", "dependency_check",
          "compile", "import", "smoke", "contracts")
ALLOWED = frozenset(("pass", "fail", "blocked", "unverified"))


def classify(policy, checks, *, evidence_reviewed=False):
    """Classify recorded evidence; do not authenticate or generate it."""
    if type(policy) is not str or policy not in ("required", "evaluation", "excluded"):
        raise ValueError("invalid policy")
    if type(checks) is not dict or type(evidence_reviewed) is not bool:
        raise TypeError("invalid evidence record")
    if set(checks) - set(STAGES):
        raise ValueError("unknown stage")
    if any(type(state) is not str or state not in ALLOWED for state in checks.values()):
        raise ValueError("invalid stage state")
    if policy == "excluded":
        return "unsupported"
    states = [checks.get(stage, "unverified") for stage in STAGES]
    if "fail" in states:
        return "failed"
    if "blocked" in states:
        return "blocked"
    if evidence_reviewed and all(state == "pass" for state in states):
        return "verified"
    return "unverified"
```

This fixture has eight required stages. The `contracts` stage includes the required warning and regression tests. The exact stage set is fixed; if operational tests or a required native/GIL contract apply, expand the schema and the corresponding checks before using the function. No partial pass or review flag alone is sufficient. An evaluation row may become `verified` for its experimental scope without becoming a supported policy target. `unsupported` is a policy label; preserve any underlying failed evidence in the raw check record even if the row is excluded. Failure takes precedence over blocked among included rows. Missing stages default to unverified. All recorded statuses are validated even for excluded rows. This is a bounded local data structure, not an API for arbitrary unbounded JSON supplied by external users. In a production aggregator add input size limits, explicit identity bindings and authorization before accepting evidence.

`test_evidence.py`:

```python
import unittest
from evidence_gate import STAGES, classify


class EvidenceTests(unittest.TestCase):
    def setUp(self):
        self.passed = dict.fromkeys(STAGES, "pass")

    def test_verified_required(self):
        self.assertEqual(classify("required", self.passed, evidence_reviewed=True), "verified")

    def test_evaluation_can_be_observed_not_promoted(self):
        self.assertEqual(classify("evaluation", self.passed, evidence_reviewed=True), "verified")

    def test_unreviewed_all_pass_not_verified(self):
        self.assertEqual(classify("required", self.passed), "unverified")

    def test_missing_stage(self):
        del self.passed["contracts"]
        self.assertEqual(classify("required", self.passed, evidence_reviewed=True), "unverified")

    def test_empty(self):
        self.assertEqual(classify("required", {}, evidence_reviewed=True), "unverified")

    def test_failure_beats_blocker(self):
        self.passed.update(install="fail", contracts="blocked")
        self.assertEqual(classify("required", self.passed), "failed")

    def test_blocker(self):
        self.passed["import"] = "blocked"
        self.assertEqual(classify("evaluation", self.passed, evidence_reviewed=True), "blocked")

    def test_excluded_never_promoted(self):
        self.assertEqual(classify("excluded", self.passed, evidence_reviewed=True), "unsupported")

    def test_unknown_stage_rejected(self):
        with self.assertRaises(ValueError):
            classify("required", {"other": "pass"})

    def test_unknown_status_rejected(self):
        for status in ("skipped", True, None, []):
            with self.subTest(status=status):
                with self.assertRaises(ValueError):
                    classify("required", {"identity": status})

    def test_policy_rejected(self):
        with self.assertRaises(ValueError):
            classify("maybe", {})

    def test_non_boolean_review_rejected(self):
        with self.assertRaises(TypeError):
            classify("required", self.passed, evidence_reviewed=1)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run `python -W error test_evidence.py` from the scratch directory (ordinary invocation intentionally makes the sibling module importable). Expect 12 tests. Do not apply `-I` here because the sibling evidence module is not installed. This suite uses synthetic check records; none of its test cases proves any environment passed. After running the actual lab, assemble a separate manual evidence record for the pure row and reference the real command outputs. Never set `evidence_reviewed=True` merely because the unit test passed.

### 10.10 Build your evidence package and review it

Example row record template (replace every placeholder with observed or explicitly unknown information; this is not a valid attestation):

```json
{
  "row_id": "linux-py313-pure-example",
  "policy": "required",
  "source_revision": "RECORD ACTUAL HASH OR COMMIT",
  "runtime": "REFERENCE runtime-before.json and runtime-after.json",
  "dependency_lock": "RECORD SHA256 OF REVIEWED LOCK",
  "artifact_identity": "REFERENCE APPROVED WHEEL HASHES",
  "test_revision": "RECORD ACTUAL TEST HASH OR COMMIT",
  "checks": {
    "identity": "unverified",
    "resolution": "unverified",
    "install": "unverified",
    "dependency_check": "unverified",
    "compile": "unverified",
    "import": "unverified",
    "smoke": "unverified",
    "contracts": "unverified"
  },
  "evidence_reviewed": false,
  "limitations": ["REPLACE WITH ACTUAL LIMITATIONS"]
}
```

Use the target interpreter to compile the required source (`python -m compileall -q scale preprocess` using the selected target executable before installing, or its equivalent in the target venv). When verifying the installed artifact, you can also use the installed module's source paths from a trusted import and compile that known source; do not compile an arbitrary file path supplied by an external user. Record the compile result separately. The source hash and wheel hash are different identifiers; both help link the evidence. A source and artifact may diverge if a stale build is selected. In the replay compare the actual approved file hashes, installed dependency versions and expected outputs; record the test revision and exact commands.

Your report must show each of the proposed rows A–J with policy, actual observed identities where available, dependency/extra selections, statuses for each required step, evidence reference, limitations and next action. It must contain a separate library matrix; document actual `Requires-Python` and wheel tags for the two locally installed distributions and for NumPy if observed. Distinguish the synthetic filename checks in Section 7 from the actual installed artifact metadata. For unavailable Windows, alternative interpreter, native clean environment or free-threaded rows, say precisely why they are blocked or unverified. Do not use the local row to fill them.

Example planning ledger, **before execution**:

| Target | Resolution | Install | Import | Smoke | Contracts | Final evidence | Next action |
|---|---|---|---|---|---|---|---|
| Linux 3.13 pure | pending | pending | pending | pending | pending | unverified | actual fresh venv |
| Linux 3.14 pure | pending | pending | pending | pending | pending | unverified | obtain interpreter or mark blocked |
| Linux native | pending | pending | pending | pending | pending | unverified | inspect native wheel and lock |
| 3.15 candidate | pending | pending | pending | pending | pending | unverified | separate metadata review |

Use the full eight-stage record for final evidence; this compact table is only an overview. Replace pending with the vocabulary used by the classifier or an explicit human-readable equivalent. A blocked stage must state its cause. If the pure row fails, isolate the layer and repeat after correcting the smallest relevant change. If a known dependency error persists, keep failed status even when native work is blocked. Your release decision should clearly state which rows are required, which are verified, and why release must wait when a required row is incomplete.

### 10.11 Acceptance, cleanup and troubleshooting

| Check | Observable acceptance criterion |
|---|---|
| Identity | exact interpreter/build/platform, pip and build versions recorded; no false claims about unavailable builds |
| Artifact plan | two reviewed local wheels, actual SHA-256 lock, `Requires-Python` and dependency metadata inspected |
| Resolution | report names both fixture distributions; extra inactive; conflict experiment rejected for correct reason |
| Reproducibility | two fresh pure venv installs with same approved hashes, correct installed versions, `pip check`, import, smoke |
| Correctness | all 14 core tests pass each run; independent tests for boundaries and invalid input; no skipped required tests |
| Negative integrity | deliberately altered lock rejected specifically for mismatch; approved lock unchanged |
| Evidence aggregation | all 12 evidence-classifier tests pass; missing/failed/blocked/excluded rows never falsely verified |
| Optional native | if available, 5 parity tests, exact release and GIL observations; clearly separate inherited vs clean install evidence |
| Matrix | full policy and evidence rows, library-specific entries, unresolved cells, next action; no compatibility claim beyond scope |
| Independent defence | explain one real failure, test its correction, and justify the backend and lock policy without AI |

Common pitfalls: running pip under the wrong interpreter; leaving the source tree on `PYTHONPATH` while claiming to test the installed wheel; rebuilding after hashing; forgetting `--ignore-installed` in the negative resolver experiment; invoking the native test in a NumPy-free environment and labeling it skipped; assuming an inherited environment is clean. Trace actual commands and exit codes, not just print statements. Clean up your own scratch directories and venvs after preserving the evidence. Remove only lab artifacts you own; no privileged cleanup or global package uninstall is needed. If an optional environment is unavailable, complete the policy and diagnostic exercises, record a concrete missing prerequisite and do not mark native or cross-version competency demonstrated.

## 11. Independent practical exercises

Complete these without AI-generated solutions first. Use the same safety limits and evidence terminology. You may inspect official API documentation and your previous code; write independent tests before implementation. These are specifications, not finished solutions.

### Exercise A — Environment and distribution inventory (foundation)

**Objective:** Build a bounded diagnostic that distinguishes distribution metadata from runtime capability. **Prerequisites:** Sections 2–4; standard library. **Input:** fixed allowlist of up to four named, known local distributions; no user-chosen imports. **Output:** JSON containing exact Python release, implementation, OS, reported architecture, pointer width, optional build flags, and each distribution's version, `Requires-Python` and declared dependency count. Missing data must be explicit `null` or a documented unknown state, not empty success. Use a fresh process; avoid environment variables, package URLs, usernames, arbitrary paths and secrets. Compare one installed and one absent distribution, record any platform-dependent gaps. Write tests using a controlled mock metadata provider (test logic only, not claims about installed software), plus one actual local run. **Cases:** missing metadata, absent field, valid result, missing GIL probe. **Hint:** separate pure record formatting from probe logic; catch only `PackageNotFoundError`. **Acceptance:** deterministic output shape, explicit unknowns, no imports of optional package during metadata inspection, and a written distinction between a unit-test fixture and observation. **Deliverable:** script, tests, redacted JSON and a one-paragraph explanation. Stop if a probe unexpectedly imports unknown code.

### Exercise B — Resolver and wheel-eligibility investigation (intermediate)

**Objective:** Explain a conflicting dependency graph and select a viable artifact policy. **Input:** synthetic graph with root A requiring B>=1,<3 and C>=2,<4, B 2.0 requiring D>=1,<2, C 3.0 requiring D>=2,<3. Candidate B 1.5 instead requires D>=2,<3. D 1.8 and 2.4 are available. Assume Python version metadata admits 3.13; create fixed illustrative wheel names for conventional Linux x86-64, Windows x86-64 and free-threaded Linux x86-64. **Tasks:** calculate intersections for each B choice; list a viable graph and a contradictory graph; use trusted `packaging` to parse fixed wheel filenames and record current tag intersection. Define why a matching filename is not proof the artifact exists or loads. If the tool is unavailable, do the manual reasoning and mark the executable probe blocked. **Constraints:** no actual download or public use of synthetic project names; no `eval()`. **Hint:** try B versions one at a time, do not solve by ignoring D. **Acceptance:** correct candidate reasoning, at least two negative tag/constraint tests, explicit actual-vs-synthetic distinction, and a recommended next action when a wheel is missing. **Deliverables:** graph diagram, table, small check script and decision record. Do not implement a full resolver.

### Exercise C — Library matrix and upgrade proposal (intermediate–advanced)

**Objective:** Design a realistic support policy for an ML preprocessing package. **Inputs:** your lab evidence, hypothetical consumers on Linux x86-64 and Windows x86-64, Python 3.13 and 3.14, optional NumPy backend, evaluation request for 3.15. **Tasks:** create a policy table and exact execution matrix, record release docs and versioned dependency metadata for the particular candidate, separate mandatory and evaluation rows, estimate matrix size, define an upgrade review (old/new artifact lock, expected regressions, rollback). Document the first missing prerequisite of each blocked cell. **Non-functional requirements:** do not pretend cross-platform or free-threaded support based on local tests; preserve artifact hashes and source identity. **Cases:** dependency installs but native import fails; required package has no wheel; test passes with a skipped native path; version allowed by metadata but unsupported by policy; clean replay works. **Hint:** keep the upstream support matrix from 24.03 separate from this artifact-level matrix. **Acceptance:** no unknown becomes verified, each required row has a falsifiable gate and exact next action, no automatic source build, and clear release/no-release rationale. **Deliverables:** runtime matrix, library matrix, ADR, evidence plan and short rollback note. If an actual target is available, perform a real bounded clean install; otherwise record blocked, not simulated execution.

### Exercise D — Independent regression and evidence integrity (advanced)

**Objective:** prove you can catch faulty preprocessing and compatibility claims without AI. **Tasks:** write your own held-out tests for input subclass rejection, unchanged source, length/order, exact output values and optional-backend failure. Add tests ensuring a missing or stale row identifier cannot reuse another row's evidence (extend the classification design with explicit row keys and test/artifact IDs). Introduce one harmless deliberate defect in a copy of the clipping implementation and one in a copy of the classifier. Demonstrate failure; restore original code and rerun. **Input/limits:** only synthetic lists <=10,001 entries, fixed local files, no network. **Cases:** lower bound, upper bound, bool, wrong backend, wrong row ID, blocked stage with other passes, incomplete native path. **Hint:** derive expected values from the contract, not from the implementation; separate policy state and test evidence. **Acceptance:** show actual failing assertions from each mutation and restored passing tests, never weaken or delete existing tests, explain both corrections without AI. **Deliverables:** diff, original/failing/restored outputs, independent explanation and revised evidence schema. Record any skipped experiment explicitly. Keep all modified fixtures in a disposable copy; do not edit a frozen curriculum file or approved wheel.

## 12. Systematic debugging and migration risks

Use a diagnostic order rather than changing many components simultaneously.

| Symptom | Likely layer | First check | Avoid |
|---|---|---|---|
| Interpreter shows wrong version | environment selection | actual executable and venv | assuming PATH / notebook kernel is correct |
| `Requires-Python` rejection | distribution eligibility | actual metadata and target release | ignoring requirement |
| `ResolutionImpossible` or unavailable candidate | dependency graph / artifact sources | intersect active constraints, check wheel availability | force conflicting version |
| unsupported wheel | ABI / platform | parsed wheel tags and actual installer tags | rename file to fool installer |
| missing library at import | loader / system dependency | trusted package release docs, OS/arch, dependency and loader diagnostic | copy random DLL or broad exception fallback |
| import succeeds, smoke fails | runtime/API contract | reproduce smallest known input | assume installation proves function behavior |
| smoke succeeds, golden test fails | semantic regression | compare exact fixture and expected output | weaken test oracle |
| free-threaded build reports GIL enabled | runtime state | before/after imports, settings, required extension support | force GIL disabled blindly |
| lock hash mismatch | artifact identity | original approved digest and source provenance | update hash without review |
| environment install works but pip check fails | installed dependency consistency | actual declared requirements | suppress output and claim success |

A native import error may reflect a missing transitive shared library, incompatible runtime or binary symbol mismatch, rather than Python syntax. Do not load untrusted binaries to diagnose. Consult appropriate platform tools and owner-approved workflows in later native/platform modules; this lesson only establishes the reasoning boundary.

### 12.1 Dependency upgrades as controlled changes

A new dependency version can change its Python floor, drop wheels, introduce a new build dependency, change transitive edges, change default behavior, remove APIs, alter numerical precision, modify resource consumption, or expose a security vulnerability. A major interpreter upgrade can also force a different graph because markers and artifact selection change. Compare the old locked environment to a proposed new one using the same fixtures and scope. Do not upgrade the interpreter, numerical library and application algorithm in one unreviewable change if isolation is practical. Capture warning and deprecation changes (24.02), compile checks (24.04), old/new metadata and artifact diffs, contract tests, and required performance/reliability checks. If native dependencies lack compatible wheels, choose a vetted alternative or keep the old supported row with an explicit expiry plan. An old unsupported interpreter should not be retained indefinitely solely because a dependency is convenient.

Keep the prior approved runtime image, lock, artifacts and application release available subject to security policy. If new tests fail, stop rollout, diagnose and revert to a previously approved compatible configuration when safe. Rollback is not automatically safe for data/schema or state changes; Lesson 24.06 covers a complete migration plan. An application that changes a public output format needs explicit compatibility tests and documented approval. Updating a lock without rerunning required rows does not preserve previous evidence.

## 13. Engineering applications, performance and maintainability

| Discipline | Practical application of this lesson |
|---|---|
| Software/backend engineering | prevent deployment of incompatible runtime/ORM/native client combinations; qualify artifact and API contracts |
| Data engineering | validate parser, serialization and native columnar dependency versions across pipeline workers |
| DevOps / SRE / platform engineering | pin base images and runtime builds, test deployment classes, enforce release gates and retain rollback artifacts |
| ML engineering | preserve preprocessing, dtype, numeric tolerances and inference outputs across numerical library/runtime upgrades |
| MLOps | track model artifact format, inference runtime dependencies, CPU/GPU image variants, reproducible evaluation and rollout |
| Generative AI / agent engineering | qualify client SDK and tool interfaces, streaming behavior, optional acceleration and runtime dependencies independently of model API changes |
| AI infrastructure | coordinate native kernels, driver/runtime versions, device architecture, wheel distribution and host configuration; test representative workloads separately |

Example: a token-cost monitoring service uses a pure-Python parser and an optional accelerated numerical aggregation path. Supporting every host/backend combination can increase operational cost and review burden. A clear pure fallback with one well-tested native path may be simpler than automatic imports and broad dynamic fallback. A GPU service needs extra device/driver/runtime checks; a wheel's Python tag cannot establish accelerator availability. Never equate a small synthetic CPU-only example with GPU compatibility. Use the simplest interface that meets requirements, and test both behavior and resource use when both are promised.

The preprocessing fixture does a validation pass and an output pass, O(n) time and O(n) output; the optional native implementation uses additional bounded array storage. If latency or memory is part of the contract, define a benchmark environment, repeat representative workload runs under comparable conditions, report distribution/statistical uncertainty and isolate setup/import cost from steady-state computation. Do not infer speed from native code or a wheel tag. Use Module 21 methods rather than re-teaching profilers. No numerical speed claim or measured memory/RSS claim is made in this lesson. Risk-based choices trade broader support against engineering time, resource cost, portability, reliability and maintenance. Record why a new environment is worth supporting and who owns it.

## 14. AI-assisted coding verification and evidence discipline

Use AI only after an independent first attempt. A generated matrix is often plausible but may conflate package metadata, wheel tags and actual evidence, invent a supported version, skip a failing native test or hide a broken dependency through a fallback. Treat its proposed claims as hypotheses.

1. Independently define row identity, required policy and expected behavior before requesting any suggestion.
2. Review generated dependency names and package sources; verify provenance. Never run commands that install untrusted names, disable dependency checks or expose environment variables just because an agent recommended them.
3. Review the complete diff; confirm version constraints and markers reflect the intended contract, not an attempt to force resolution. Check whether a lock change is legitimate.
4. Re-run on the actual target interpreter; capture stdout/stderr, exit code and exact artifact identities. Do not accept fake logs, simulated interpreter outputs or an agent's statement that CI passed.
5. Keep independent holdout tests, especially missing-native behavior, exact integer type, boundaries, row identity and failed/blocked classification. Reject test deletion, broad skipping, mocked imports masquerading as real native verification or assertions computed from the implementation.
6. Demonstrate a negative control and restored suite. Explain every change, diagnose one failure and perform a small modification without AI.

An evidence record is incomplete unless it identifies the environment, package versions, artifact and source/test revisions, commands, actual results, expected outcomes, blockers and limitations. Keep secrets out of reports. Use the shared completion evidence and code review templates where available; if the actual approved bodies are unavailable, use this lesson's proposed record without claiming formal compliance. No successful generator run demonstrates your own mastery.

## 15. Knowledge assessment and mastery verification

Attempt the following closed-notes. Write predictions before running code. Check them using documentation, your actual observations and the contracts in this lesson; independent exercises must remain your own work.

| Question | What a satisfactory explanation must address |
|---|---|
| Two systems both report 3.13. Why might only one load a wheel? | implementation, ABI/build, OS/arch, artifact, loader dependencies |
| What does `Requires-Python` establish? | distribution eligibility versus application tests; why it cannot encode every build |
| A dependency has a false marker. Is this a test failure? | active dependency graph, actual context, extra selection |
| When is `pip check` insufficient? | metadata consistency versus imports, numerical behavior, required extras and operational checks |
| Why can a lock include more than one artifact for a package? | target selection, hashes, environment scope |
| How does a version constraint differ from an artifact hash? | admissible release range versus exact approved bytes |
| Explain `cp313-cp313t-manylinux_2_28_x86_64`. | interpreter tag, ABI, platform; limitations and actual verification |
| Why isn't `abi3` universally portable? | minimum release and ABI subset, build/platform restrictions, native dependencies |
| What is the difference between `Py_GIL_DISABLED` and `_is_gil_enabled()`? | build versus observed runtime state; unknowns |
| A 3.14 row cannot run because the interpreter is missing. What do you report? | blocked evidence and next action, not failure of Python or proof of compatibility |
| Why might an evaluation row pass but still be excluded from release support? | evidence versus support commitment |
| A native test is skipped and all remaining tests pass. Can the native row be verified? | mandatory coverage and why skip is not pass |
| Why is a replay of two fresh 3.13 environments not cross-version testing? | same runtime class; repeatability versus target breadth |
| How do you avoid a misleading dependency-upgrade claim? | baseline, isolated change, reviewed lock, actual target tests, rollout/rollback |

### 15.1 Practical mastery checklist

- [ ] I can identify my actual interpreter and describe the limits of its runtime/build/platform probes.
- [ ] I can read distribution metadata and evaluate version/marker rules correctly, without treating a synthetic environment as a real one.
- [ ] I can reason about transitive constraints and diagnose a genuine resolver conflict.
- [ ] I can interpret wheel tags and explain native ABI/build constraints without forcing installation.
- [ ] I can reproduce a local installation using a reviewed hash-pinned wheel set, inspect installed requirements and run tests on the installed artifact.
- [ ] I can explain why optional native parity and an inherited environment are weaker evidence than a clean native lock/install/test row.
- [ ] I can construct policy and evidence matrices with exact identities, meaningful negative controls and explicit unresolved cells.
- [ ] I can independently modify and debug my implementation, defend the decision and produce honest execution records.

Proposed lesson assessment (not a substitute for approved stage standards): concept explanation 20%, dependency and artifact reasoning 20%, guided lab and independent tests 30%, matrix quality and evidence 20%, independent defence 10%. A suggested learning target is at least 80% plus all mandatory correctness/security/evidence checks; no aggregate score overrides a failed or fabricated required row. A blocked optional native/free-threaded exercise may be documented as a limitation, but must not be claimed as demonstrated skill. For a required actual target row, unavailable runtime means the compatibility gate remains open. Reattempt failed exercises after remediation. Learner completion is established by your evidence and explanation, not by the availability of this lesson file.

## 16. Curriculum integration and next step

This lesson extends [24.03 — Python Version Differences and Supported Release Matrix](03-python-version-differences-and-supported-release-matrix.md) and [24.04 — Feature Availability and Version-Specific Syntax Checks](04-feature-availability-and-version-specific-syntax-checks.md). The warning test policies from [24.02 — The Warnings Module and Deprecations](../SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) apply to each qualified runtime. Modules 08 and 22 own general dependency management, build and publishing workflows; Modules 19 and 21 own concurrency and profiling practice; Module 27 owns deeper runtime and native internals. This lesson does not attempt to build a native extension, fully implement a resolver or certify a production GPU stack.

Carry forward the environment inventory, support policy, baseline test outputs, approved artifact lock and unresolved rows to [24.06 — Migration with Deprecation Tests and Backward Compatibility](../SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md). Later apply them to the module's [Python version migration and compatibility check project](../Projects/01-python-version-migration-and-compatibility-check.md), and retain them for the stage-level reusable validation library and production Python application. These downstream paths are part of the original project tree and may not yet contain generated material. Do not proceed with a real migration merely because a local package installation worked. The next lesson establishes baseline characterization, controlled modifications, multi-version verification and release/rollback acceptance.
