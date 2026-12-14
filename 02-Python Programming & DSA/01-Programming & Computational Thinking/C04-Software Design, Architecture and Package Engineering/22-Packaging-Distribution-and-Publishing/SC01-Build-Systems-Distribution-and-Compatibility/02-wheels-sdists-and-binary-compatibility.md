# 02 — Wheels, Source Distributions and Binary Compatibility

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC01-Build-Systems-Distribution-and-Compatibility/`  
> **Lesson position:** 44/77 (category), 02/18 (module)  
> **Teaching baseline:** CPython 3.13, regular GIL-enabled build, pure-Python lab  
> **Suggested study:** 4–6 hours, including independent practice

## 1. Purpose, prerequisites and learning outcomes

You have learned how a frontend requests a build from a backend. Now learn how to reason about the actual files produced. The problem is not just “can I build this package?” It is “can someone else install this exact artifact in an intended environment, and can I prove that the installed code and resources meet the contract?” A library may pass every test in its source checkout and still fail after installation because a needed file is missing or the chosen binary is incompatible.

Consider a feature-transformation library shared by model training and inference. Both teams should receive the same versioned behavior. They may use different machines. A pure-Python feature function can often travel in one wheel; an inference library with compiled operators may need several different wheels. In both cases the distribution must carry correct metadata and sufficient contents. In this lesson, you will build and inspect a small transformation library, then run it outside its checkout.

### 1.1 Entry checks

| Prior lesson / capability | Check before proceeding | Revision if blocked |
|---|---|---|
| Module 22 File 01 — build backends and PEP 517 | Draw frontend → backend → sdist/wheel and explain isolation | Reproduce the local build and the controlled failure in `01-build-backends-and-pep-517.md` |
| Module 08 Files 04–06, 08, 13 — project layout and metadata | Explain the difference between a distribution name, an import name, a version range and a venv | Revisit metadata and interpreter selection |
| Module 16 Files 10, 11, 16 — public API contracts | Define valid inputs, outputs and error behavior for a small function | Write an explicit contract before building |
| Module 09 — testing and debugging | Write independent expected-value and error tests | Revise tests and failure traces |
| Module 14 — archives and hashing; Module 15 — bytes | Distinguish compressed file bytes from uncompressed member bytes | Revise `zipfile`, `tarfile`, SHA-256 and base64 basics |
| Computer Fundamentals; Module 17 security; Module 24 compatibility bridge | Distinguish OS, architecture, Python implementation and interpreter version; explain why executing untrusted code is risky | Revise the relevant concepts; no native toolchain needed |

### 1.2 Outcomes

After this lesson you should independently be able to:

- Distinguish a source tree, source distribution (sdist), wheel and installed distribution.
- Interpret wheel filename components, normalized names, compressed compatibility tag sets and the optional build tag.
- Explain `METADATA`, `WHEEL`, `RECORD`, `PKG-INFO` and the roles of metadata and package data.
- Explain Python, ABI and platform compatibility, including pure-Python and native-extension examples.
- Compare tags against a target interpreter, then separately check `Requires-Python`, dependencies and runtime conditions.
- Build both artifacts, inspect their inventories without extracting files and rebuild a wheel from the sdist.
- Install each wheel in a fresh consumer environment, prove the import origin and run actual behavioral checks.
- Diagnose a missing resource, inconsistent metadata, invalid tag selection and a corrupted artifact; justify a wheel versus sdist strategy.
- Record real evidence, limitations and supported targets without assuming that a local success proves broad production readiness.

### 1.3 Learning sequence and boundaries

Read Sections 2–7, predict the example in Section 8, build and inspect it, run the installed tests, investigate the negative case, then solve the independent tasks without AI. This is the distribution-artifact and binary-compatibility lesson. File 12 owns detailed supported-version and dependency policies; File 03 owns installed console scripts; File 04 owns installed plugin discovery; File 11 owns full release verification. Files 05–10 cover publishing and supply-chain topics. Here we use only a local module command (`python -m`), a simple digest check and an install smoke test. Native extension implementation, compiler configuration, GPU toolchain management and enterprise release matrices are downstream specializations, not prerequisites to the lab.

## 2. The distribution lifecycle

### 2.1 Vocabulary

| Term | Meaning | Example |
|---|---|---|
| Source tree | Working directory containing authored files and build configuration | `project/src/c04wheeldemo/` |
| Module | Importable unit of Python code | `c04wheeldemo.__main__` |
| Import package | Import namespace containing modules/resources | `c04wheeldemo` |
| Distribution project | Named unit released and installed through packaging tools | `c04-wheel-demo` |
| Distribution artifact | A file carrying a particular build/version for distribution | `.whl`, `.tar.gz` |
| Source distribution | Archive containing source and information needed to build | `c04_wheel_demo-0.1.0.tar.gz` |
| Wheel | ZIP-format installation artifact with compatibility and installation metadata | `c04_wheel_demo-0.1.0-py3-none-any.whl` |
| Installed distribution | Files and metadata placed in an environment by an installer | `site-packages/c04wheeldemo/` and `.dist-info/` |
| Native extension | Compiled library loaded by Python, often a `.so` or `.pyd` | An optimized numeric operator |
| ABI | Application Binary Interface: conventions needed for compiled components to interact | CPython extension binary contract |
| Compatibility tag | Triple describing a wheel's advertised interpreter, ABI and platform | `cp313-cp313-win_amd64` |

Names are not interchangeable. The project name may use hyphens; the import package in this example uses a valid Python identifier without hyphens. One distribution can provide several import packages; multiple distributions can contribute to a namespace. Never assume an unfamiliar import's install name simply by guessing. Inspect its trusted distribution metadata or documentation.

### 2.2 How the pieces interact

```text
reviewed source tree + pyproject.toml
                 |
           build frontend
                 | invokes backend hooks
            build backend
            /           \
           v             v
        sdist          wheel (direct build is possible)
           |
           | build from archived source
           v
         wheel
           |
           | choose compatible candidate; resolve deps; install
           v
       consumer environment
           |
           | import and execute installed files
           v
      behavioral verification
```

A package index is an optional distribution channel between build and install. You do not need one to install a local wheel. The backend builds artifacts; the installer interprets metadata, resolves dependencies when enabled and writes the package to the target environment. A wheel install does not normally invoke the target project's build backend, unlike a source install. Installation can still create launchers and bytecode; additional dependencies may need builds unless you constrain the installation workflow.

When a frontend builds from an sdist rather than directly from the working tree, it tests an important boundary: all required build inputs must actually be included in the archive. An untracked local data file may be invisible to consumers. The build pipeline therefore has two distinct questions: is the sdist complete enough to build, and is the wheel complete enough to run?

### 2.3 Source is not an installation artifact

A Git checkout may have tests, documentation, local configs, untracked files and development scripts. An sdist is a deliberately constructed source archive, not a promise to reproduce the entire repository. A wheel is an installation-oriented selection of code, resources and metadata; it is not necessarily a backup of the source repository. Some files in the sdist need not be in the wheel, and generated files in a wheel need not appear in source form in that wheel.

The usual modern source-install path constructs a wheel using a build backend, then installs it. Compiling Python source to `.pyc` bytecode is not the same as building a native machine-code extension. Pure Python wheels commonly contain ordinary `.py` files. The term “binary distribution” in Python packaging includes such wheels; it does not mean every file is machine code.

## 3. Source distributions in depth

### 3.1 Format and inventory

A modern standardized sdist uses a `.tar.gz` filename and a single top-level directory based on the normalized project name and version. A tar archive represents named filesystem members; gzip compresses the tar stream. The standard requires a `pyproject.toml` and `PKG-INFO` in the top-level directory, plus appropriate metadata (at least core metadata version 2.2 for the modern format). License files declared by applicable metadata rules must also be present. The backend chooses the remaining source files needed for the build. Older archives can follow legacy conventions, so do not generalize this lesson's fixture to every historical package.

```text
c04_wheel_demo-0.1.0.tar.gz
└── c04_wheel_demo-0.1.0/
    ├── PKG-INFO
    ├── pyproject.toml
    ├── README.md
    ├── src/
    │   └── c04wheeldemo/
    │       ├── __init__.py
    │       ├── __main__.py
    │       └── factor.txt
    └── ... additional backend-generated files
```

`PKG-INFO` describes the distribution, not the file inventory. It can contain information such as name, version, Python requirement and dependencies. The project configuration tells the frontend how to invoke the build system. A native sdist may also include C/C++/Rust sources, headers, build configuration and generated code. It does not automatically include the compiler, SDK, system headers, GPU drivers or every system library that the build will need.

### 3.2 Building from source: advantages and limitations

An sdist lets downstream engineers rebuild for a target not covered by published wheels, inspect source, or produce artifacts under their organization's build policy. It also gives the build backend and its dependencies an execution opportunity. Building requires a suitable interpreter, backend, toolchain where relevant, resource budget and a verified source. It may fail because an input was omitted, a dependency was unavailable, a compiler was missing or target ABI constraints could not be met. The ability to download an sdist does not mean every computer can build it.

In many cases an sdist is valuable alongside tested wheels. But decide based on your support policy and licensing obligations rather than assuming that every distribution must publish both. A project can be restricted to wheel-only delivery in a particular internal workflow; that choice limits source rebuilds. Source availability also does not by itself grant redistribution rights.

## 4. Wheels in depth

### 4.1 Inside the archive

A wheel is a ZIP archive using the `.whl` extension and standard installation layout. You can inspect the file names and metadata using `zipfile` without installing the package. Here is the expected core inventory for the lab:

```text
c04_wheel_demo-0.1.0-py3-none-any.whl
├── c04wheeldemo/
│   ├── __init__.py
│   ├── __main__.py
│   └── factor.txt
└── c04_wheel_demo-0.1.0.dist-info/
    ├── METADATA
    ├── WHEEL
    ├── RECORD
    └── top_level.txt (backend-generated, not universally required)
```

Some wheels have a `.data/` directory containing files destined for installation scheme locations such as scripts, headers or data. The installer places these at the appropriate destination; it does not simply leave the entire ZIP in `site-packages`. The `Root-Is-Purelib` field helps the installer select the purelib or platlib destination for files at the archive root. Those locations may coincide in some environments. It is not an independent audit of every file's portability.

| File | Purpose | Useful checks |
|---|---|---|
| `METADATA` | Distribution-level metadata | Name, version, `Requires-Python`, repeated `Requires-Dist` fields, applicable license metadata |
| `WHEEL` | Metadata about this wheel build | Wheel format version, generator where provided, root layout, declared tags |
| `RECORD` | CSV file inventory with digest and size information | All required entries present, member bytes match recorded digest and size |
| Package files | Code, resources, native binaries where applicable | Expected modules/data present; no secrets or unexpected binaries |
| `.data/` (optional) | Files destined for other installation scheme locations | Expected paths and contents |

`METADATA` and sdist `PKG-INFO` share the core metadata format. They are not generally byte-for-byte identical: fields marked dynamic in an sdist may change during build. In this static teaching project, require the selected identity, Python range and dependency fields to agree. In a real project, examine the applicable core-metadata rules before treating differences as errors.

### 4.2 Core metadata versus build metadata

Illustrative `METADATA` (the backend may reorder fields or include others):

```text
Metadata-Version: 2.4
Name: c04-wheel-demo
Version: 0.1.0
Summary: Local-only transformation library; do not publish
Requires-Python: <3.14,>=3.13
```

The absence of `Requires-Dist` here reflects the declared empty runtime dependency list. setuptools is a build requirement, not a consumer dependency. `Requires-Python` specifies a version range, not a specific interpreter implementation or hardware platform. The order of comma-separated constraints does not change their conjunctive meaning. A test comparing literal formatting may incorrectly reject an otherwise valid artifact. For arbitrary metadata, use a standards-aware parser; the lab uses a deliberately narrow comparison of two known clauses.

Illustrative `WHEEL`:

```text
Wheel-Version: 1.0
Generator: setuptools (82.0.1)
Root-Is-Purelib: true
Tag: py3-none-any
```

Wheel format version is not project version. A different generator string does not mean the project version changed. A wheel can list multiple `Tag` headers. Inspect the actual archive and check the advertised compatibility against its filename and the build target. The lab is deliberately limited to one tag triple.

### 4.3 What RECORD actually checks

Each CSV row describes a path, digest and size. The digest of an ordinary wheel file is a secure hash encoded in URL-safe base64 without trailing padding, with the algorithm name before `=`. The size is the number of bytes of the uncompressed member. The `RECORD` row itself has empty digest and size in the lab, because a file cannot practically include its own digest. Modern wheel rules require member hashes of SHA-256 or better (except the defined exclusions); older wheels can contain legacy signature sidecars with special inventory rules. Do not treat the lab verifier as a full implementation of all wheel rules.

For bytes `b"2\n"`, changing the content to `b"3\n"` preserves the length but changes the digest. This illustrates why a file size alone cannot detect all corruption. The verifier recomputes hashes from uncompressed archive members. A separate SHA-256 of the complete `.whl` file identifies those exact archive bytes, including metadata and compression. The two digest layers answer different questions.

Neither layer establishes authorship by itself. An attacker who replaces both files and `RECORD` can recompute all inner hashes; a digest downloaded from the same compromised location can be replaced too. An independently trusted digest or authenticated provenance helps establish a stronger trust relationship, but even correct provenance does not prove the code is safe. File 06 and File 09 revisit these security distinctions.

### 4.4 Installation mechanics and boundaries

For an ordinary wheel, the installer checks compatibility/metadata, installs files into the target environment, creates any required wrappers, may compile bytecode, and records installed files. Installed `.dist-info/RECORD` can be updated to reflect installation paths and generated files; it is not necessarily the original wheel CSV. `importlib.metadata` reads installed distribution metadata without importing the package's application module. `import c04wheeldemo` executes initialization code. Use these separately to verify identity and behavior.

A wheel can be valid but fail at runtime. A file may be missing, a resource may be read from the wrong path, a native library may be unavailable, a dependency may have an incompatible ABI, or the implementation may simply be incorrect. Do not equate “Successfully installed” with “all behavior works.”

## 5. Wheel filenames and compatibility

### 5.1 Read the filename as a contract declaration

The general shape is:

```text
{distribution}-{version}(-{build tag})?-{python tag}-{abi tag}-{platform tag}.whl
```

The parentheses/question mark in this notation mean an optional segment, not literal characters in a filename. Distribution names are normalized for filenames (runs of hyphen, underscore or dot map to a single underscore, with lowercase). Versions follow Python packaging's version normalization rules; do not manually split arbitrary filenames when a parser is available. The optional build tag starts with a digit and can distinguish builds of the same project version; it is not a replacement for a release version when the public contract changes.

```text
c04_wheel_demo-0.1.0-py3-none-any.whl
|             |     |   |    |
project       version   |    platform
                    Python ABI
```

| Component | Value | Meaning |
|---|---|---|
| Distribution | `c04_wheel_demo` | Filename spelling of `c04-wheel-demo` |
| Version | `0.1.0` | Project release version |
| Build tag | Absent | No optional wheel build discriminator |
| Python tag | `py3` | Generic Python 3 compatibility claim |
| ABI tag | `none` | No specific Python ABI requirement encoded |
| Platform tag | `any` | No platform restriction encoded |

For `example_native-1.0-2-cp313-cp313-win_amd64.whl`, version is `1.0`, optional build tag is `2`, Python tag is `cp313`, ABI tag is `cp313`, and platform is Windows x86-64. This is only an illustrative filename; do not search for or install it.

### 5.2 The Python tag

`cp313` denotes CPython 3.13; it is not a universal tag for every implementation of Python 3.13. `py3` is implementation-independent at the tag level. A project can still use CPython-specific features or conditional code, so the compatibility claim must reflect actual support. A wheel may express multiple tags using dot-separated components. For example, the illustrative `py2.py3-none-any` expands into two triples. That historical form does not say your current code supports Python 2. The compressed sets expand as the Cartesian product across the three components; tools parse the set rather than treating the dots as a version range.

A pure-Python distribution can be tagged more narrowly than `py3-none-any`. Pure Python is not synonymous with universal portability: the code may call OS-specific APIs or depend on a native package. Conversely, a wheel can include data that is platform-specific even if its Python code is pure.

### 5.3 ABI: what happens at the binary boundary?

An API is a source-level interface: for example, a function takes a count and returns an integer. An ABI governs how compiled code interacts: calling conventions, binary object layout, exported symbols and other binary assumptions. Source compatibility (code can be rebuilt against the API) does not guarantee binary compatibility (the already compiled artifact can load and operate correctly).

```text
Python code: import native_ops
                 |
       interpreter import machinery
                 |
       operating-system dynamic loader
                 |
       compiled .so / .pyd + dependent libraries
                 |
       compatible symbols, calling conventions,
       object layouts, architecture and runtime libraries
```

A native extension using CPython-specific interfaces is often built for a specific CPython minor version and configuration. The ordinary `cp313-cp313` combination is not a general CPython 3.12 wheel. Within a minor release, CPython aims to maintain ABI compatibility for equivalently configured builds, subject to the platform conditions. Major/minor transitions, build flags and interpreter implementations can matter. A matching minor version alone is insufficient.

The Limited API and Stable ABI allow appropriately implemented CPython extensions to target a compatible range of versions. A `cp39-abi3` wheel advertises a stable ABI associated with CPython 3.9 as its minimum ABI level; later regular CPython versions may accept it if the platform and remaining requirements match. The code and build must genuinely conform to the relevant limited/stable interface. Changing a filename to `abi3` does not convert a binary. In the Python 3.13 baseline, experimental free-threaded CPython has a distinct ABI (e.g. `cp313t`); do not assume ordinary CPython 3.13 ABI wheels or `abi3` wheels are interchangeable with it. Later Python and tool versions can extend support; consult the target version's actual supported tags. Building stable-ABI or free-threaded extensions is outside this lesson.

### 5.4 Platform and architecture

An operating system defines executable formats, system APIs and dynamic linking behavior. An architecture defines the processor instruction set and related binary conventions. Two machines can both run “Python 3.13” yet have different supported wheels.

| Illustrative platform tag | Interpretation | Typical mismatch |
|---|---|---|
| `any` | No platform restriction encoded | Actual code still calls a platform-only API |
| `win_amd64` | Windows x86-64 | Linux or Windows ARM64 interpreter |
| `win_arm64` | Windows ARM64 | Native x86-64 interpreter |
| `macosx_11_0_arm64` | macOS ARM64, deployment target 11.0 | Intel-only interpreter or older OS |
| `macosx_11_0_universal2` | Dual-architecture macOS binary claim, target encoded in tag | Incompatible OS or missing correct slice; actual tool tag set governs acceptance |
| `linux_x86_64` | Linux x86-64 platform tag | Different architecture or incompatible Linux userland |
| `manylinux_2_28_x86_64` | glibc-based Linux x86-64 policy, glibc 2.28 baseline | Older glibc, musl, or ARM64 |
| `musllinux_1_2_x86_64` | musl-based Linux x86-64 policy, musl 1.2 baseline | glibc-based environment |

A macOS deployment target is not the build host's OS version. On Linux, `manylinux` and `musllinux` are policy families designed to make binaries usable across suitable systems, not just a description of which system produced them. Older legacy `manylinux2014` tags are still encountered; modern perennial `manylinux_x_y_arch` tags encode a minimum glibc version. The architecture and policy must actually be satisfied by the binary and its dependencies. Merely copying an ELF `.so` into a wheel or renaming a tag cannot establish policy compliance. Tools such as auditwheel (Linux), delocate (macOS), delvewheel (Windows) and multi-platform build automation can assist native packaging later; none is required or executed here.

If an ARM64 machine runs an emulated x86-64 interpreter, the supported tags reflect that interpreter's execution environment, not necessarily the machine's marketing label. A modern installer needs a sufficiently current tag implementation to recognize new platform families.

### 5.5 Compatibility is a layered decision

Think about a wheel candidate as a sequence of gates:

```text
correct project/version candidate?
        ↓
wheel tag set intersects target's supported tags?
        ↓
Requires-Python permits the interpreter version?
        ↓
dependencies resolvable and compatible?
        ↓
artifact integrity / source policy accepted?
        ↓
installed files and resources complete?
        ↓
native loader and external runtime requirements satisfied?
        ↓
behavioral tests meet the contract?
```

This diagram is a conceptual checklist, not an exact installer internal execution order. A resolver may evaluate multiple gates while exploring candidate versions. The tag intersection can be computed without loading the package. It is necessary for a wheel's eligibility but not a proof of runtime correctness. The version requirement is independent: the lab's `py3-none-any` wheel advertises generic Python 3 at the tag level, but `<3.14,>=3.13` restricts installation to the 3.13 release series under ordinary version-selection rules. It does not assert that every Python 3.13 implementation or platform has been tested.

Consider an illustrative ordinary CPython 3.13 interpreter on Linux x86-64 with glibc 2.41, a current compatible tag implementation, and the lab's metadata. Predict:

| Candidate tag | Expected tag match | Reason |
|---|---|---|
| `py3-none-any` | Yes | Generic Python 3 and no encoded ABI/platform restriction |
| `cp313-cp313-win_amd64` | No | Wrong OS |
| `cp313-cp313-manylinux_2_28_x86_64` | Yes | Matching interpreter, ABI, architecture and sufficiently new glibc |
| `cp312-cp312-manylinux_2_28_x86_64` | No | Wrong CPython minor/ABI |
| `cp39-abi3-manylinux_2_28_x86_64` | Yes | Regular CPython can advertise compatibility with older stable ABI levels |
| `cp313-cp313t-manylinux_2_28_x86_64` | No | Free-threaded ABI differs from this baseline |

These predictions refer to the assumed target and names only. They are not claims that binaries with those names exist, were built correctly or will run. A standard tool may prefer one compatible tag over another according to its supported-tag ordering; do not implement a resolver by choosing the newest-looking filename.

## 6. Why pure-Python and native packages behave differently

A pure-Python wheel often has wide compatibility because the interpreter translates and executes Python code on each machine. A native extension already contains machine code for a particular binary environment. For an ML extension, compilation may also depend on numerical-library ABI, SIMD instruction availability, GPU runtime, drivers and vendor-specific library versions. Standard wheel tags do not encode every one of these constraints. A manylinux-compatible extension can still fail to load if an external runtime is missing. A CUDA-enabled package is not guaranteed to run just because the Python and architecture tags match.

Avoid using large ML packages in this lab. A pure-Python synthetic library suffices to demonstrate format, metadata, resource inclusion and installation. Later, when distributing actual inference extensions, record the target interpreter/configuration, OS image, CPU architecture, supported accelerators and actual load/execution tests. Depending on the project, CPU and GPU variants may have different package names, dependency selections or controlled distribution channels. There is no universal scheme imposed by the wheel format for GPU selection.

### 6.1 Wheel versus sdist engineering trade-offs

| Decision dimension | Compatible wheel | Source distribution |
|---|---|---|
| Consumer setup | Usually avoids building the target project | Needs a working build environment |
| Install time | Often less work | May compile or generate artifacts |
| Portability | Limited by declared tags and actual support | Can be rebuilt for additional targets if code/toolchain permit |
| Resource costs | Producer may build/test multiple variants; consumer saves time | Consumer or downstream builder bears build cost |
| Reproducibility | One verified wheel can be reused by digest | Rebuild can vary with toolchain, timestamp, environment and inputs |
| Security | Must trust artifact and dependencies | Also executes build hooks and build dependencies |
| Troubleshooting | Candidate selection or runtime loading failures | Additional build/configuration/compiler failure modes |

For a simple internal Python SDK with no native code, one portable wheel and a complete sdist are a reasonable default. For a native library supporting two Python minors, two CPU architectures and three OS families, even the naive cross product gives 12 combinations before excluding impossible targets or adding different ABI/runtime policies. That count is a planning example, not a mandated build matrix. Stable ABI may reduce the number of interpreter-specific builds; reducing advertised targets may be appropriate if you cannot verify them. A broader matrix increases engineering time and test cost.

### 6.2 Reproducibility, performance and resource reasoning

Exact artifact identity is the SHA-256 of the archive bytes. Equivalent behavior is a separate property. Rebuilding the same version twice may produce different digests due to archive timestamps, file ordering, backend version or build flags; do not assume bitwise equality unless measured under controlled inputs. Record hashes for each produced artifact. Do not silently replace a previously distributed artifact or publish this lab package.

For a trusted small archive with N members and B total uncompressed bytes, listing typically requires reading archive metadata (tar streams may have to decompress/skip content). Checking every member digest reads B bytes; the hashing work scales with B. Storing the names and rows takes space proportional to their number and lengths. The example reads one member into memory at a time, but also loads the ZIP directory and the bounded `RECORD`; it is not a general hostile-archive scanner. Large native packages may need streaming checks, quotas and external policy tooling. For this lab cap archives at 5 MB, uncompressed declared contents at 10 MB and members at 200. These are exercise limits, not format limits or a complete resource sandbox.

## 7. Inspect the target environment before building

Always select the interpreter that actually installs and runs the package. `python --version` alone is not enough. Use the approved build environment from Lesson 01 (or a fresh one prepared in Section 8):

```bash
python -c "import sys,platform,sysconfig; print(sys.executable); print(sys.implementation.name, platform.python_version()); print(platform.system(), platform.machine()); print(sysconfig.get_platform()); print(sysconfig.get_config_var('SOABI'))"
python -m pip --version
uv --version
```

`sysconfig.get_platform()` and `SOABI` give useful environment information, but they are not a complete supported-wheel tag set. For a target that actually has pip installed, `python -m pip debug --verbose` displays diagnostic information including compatible tags. Its output is provisional/debugging-oriented, not a stable parsing interface. Avoid sharing verbose diagnostics publicly if they expose private paths. The `packaging` library provides public APIs for programmatic tag comparison; the version of `packaging` used in the lab is distinct from any implementation vendored inside pip. The actual installer can differ in tag support. Do not infer another system's support solely from your current host.

## 8. Guided practical A — Build a versioned transformation library

**Difficulty:** beginner to intermediate. **Purpose:** create the exact local wheel/sdist pair to inspect. **Prerequisites:** successful Lesson 01 build or reviewed pre-provisioned backend; CPython 3.13; basic venv and terminal use. **Problem:** a training pipeline and an inference process both need a validated count transformation with an installed resource. **Contract:** `double_count(count)` accepts nonnegative built-in integers only, returns `2 * count`, raises `TypeError` for bool/float/string and `ValueError` for negatives. Packaged `factor.txt` must contain an integer equal to 2. Missing or invalid resource is a packaging/configuration failure and must not be silently ignored. A module command prints `14` and exits successfully. No network, model, secrets or native code is needed.

### 8.1 Environment and safe setup

Create a new directory named `c04-wheel-lab` in a disposable workspace, not the curriculum tree or an existing project. Run all commands from that root unless explicitly noted. The examples assume a POSIX shell and CPython 3.13 on PATH; on Windows use PowerShell, replace `.venv/bin/python` with `.venv\Scripts\python.exe` for each named venv, and use quoted paths where needed. If `python` does not select 3.13, choose the verified interpreter path (or `py -3.13` for Windows setup). Confirm tools and paths before installing. Do not use `sudo`, a system-wide package install or unreviewed indexes. Keep the parent workspace outside an unrelated project with auto-discovered configuration.

```bash
mkdir c04-wheel-lab
cd c04-wheel-lab
mkdir -p project/src/c04wheeldemo consumer wheelhouse
python -m venv .build-venv
```

On PowerShell use `New-Item -ItemType Directory -Path project/src/c04wheeldemo,consumer,wheelhouse` in place of `mkdir -p`. Create the files below with an editor, using UTF-8. The `wheelhouse` directory must be populated through an approved process with reviewed local wheels for setuptools 82.0.1 and packaging 25.0 (and any required dependencies of these tool versions). Verify the origin, filename and expected digests against the approved source record before installation; do not fabricate or reconstruct a third-party wheel from installed files. Both versions are chosen to match the teaching verification baseline, not universal security recommendations. If a reviewed build environment from the first lesson already provides the exact tools, use its absolute interpreter path instead of creating a new environment; packaging is only needed for the tag exercise. If no trusted source is available, complete the theory and filename exercises but mark build/installation practice blocked until the tools are provided.

```bash
.build-venv/bin/python -m pip --isolated install --no-index --find-links wheelhouse --only-binary=:all: "setuptools==82.0.1" "packaging==25.0"
.build-venv/bin/python -c "import setuptools,packaging; print(setuptools.__version__, packaging.__version__)"
```

This installs tools only into the build venv. `--no-index` avoids index search, and `--only-binary=:all:` limits this installation to wheels. It does not authenticate wheel contents. Keep the local wheelhouse free of unapproved files and direct URL requirements. `uv` must already be installed through an approved method. Check `uv build --help`; the following commands use uv 0.10.0-compatible options. Stop if flags are unsupported or the reported tool versions do not match the intended environment. Use a least-privilege disposable execution environment with network disabled where possible: venv and uv's offline setting are not OS security sandboxes. Build hooks can execute code. Budget about 200 MB free disk and at most two minutes per build or install for this tiny example; interrupt a runaway process and inspect logs rather than retrying indefinitely.

```text
c04-wheel-lab/
├── project/
│   ├── pyproject.toml
│   ├── README.md
│   └── src/c04wheeldemo/
│       ├── __init__.py
│       ├── __main__.py
│       └── factor.txt
├── consumer/
│   └── test_installed.py
├── inspect_artifacts.py
├── check_tags.py
├── wheelhouse/       # approved tool wheels only, if required
└── .build-venv/      # or the prior reviewed build interpreter
```

These are temporary practice files, not new curriculum paths. `dist/`, `rebuilt/`, `negative/` and consumer environments will be generated separately. The source identity is intentionally different from the first lesson's `c04-build-demo`, so the previous lesson's published-looking version is not silently reused for changed contents.

### `project/pyproject.toml`

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-wheel-demo"
version = "0.1.0"
description = "Local-only transformation library; do not publish"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]

[tool.setuptools.package-data]
c04wheeldemo = ["factor.txt"]
```

### `project/README.md`

```markdown
# C04 Wheel Demo

Local-only package for doubling nonnegative counts. Do not publish.
```

### `project/src/c04wheeldemo/__init__.py`

```python
from importlib.resources import files


def double_count(count: int) -> int:
    """Double a nonnegative built-in integer count."""
    if type(count) is not int:
        raise TypeError("count must be a built-in int")
    if count < 0:
        raise ValueError("count must be nonnegative")
    factor = int(files(__package__).joinpath("factor.txt").read_text(encoding="utf-8"))
    if factor != 2:
        raise ValueError("invalid packaged factor")
    return count * factor
```

### `project/src/c04wheeldemo/__main__.py`

```python
from . import double_count


def main() -> None:
    print(double_count(7))


if __name__ == "__main__":
    main()
```

### `project/src/c04wheeldemo/factor.txt`

```text
2
```

### 8.2 Walk through the implementation

`[build-system]` selects the known backend; `[project]` gives identity, a deliberately narrow Python range and no runtime dependencies. The two setuptools-specific tables discover the import package under `src/` and include the resource in distribution builds. The extra resource forces us to verify more than Python source files. `readme` contributes the project description. The metadata version may be selected by the backend. The Python range is a teaching constraint, not a claim of verified support across all 3.13 implementations.

When a caller invokes `double_count(7)`, the exact-type and range checks pass. `importlib.resources.files(__package__)` locates resources through the import package, not the process's current working directory; reading `factor.txt` returns the packaged value, and the validation rejects a value other than 2. The result is 14. `double_count(True)` raises before opening the resource, since `bool` is a subclass of `int` but not an exact `int`. An invalid integer representation in the resource raises rather than producing a silent incorrect answer. If the resource is missing, `FileNotFoundError` is expected. The resource read on every valid call is intentional for this packaging lesson, not a recommended high-throughput inference design; a reviewed immutable configuration may be loaded once in a real library. The arithmetic has size-dependent cost for arbitrary-precision integers; do not extrapolate from a tiny count example.

`__main__.py` lets an installed package be run with `python -m c04wheeldemo`; it is not an installed console-script wrapper. File 03 teaches that separately. Keeping the reusable public function apart from module startup allows us to verify the import independently of the command.

### 8.3 Build both distributions

From `c04-wheel-lab/` run:

```bash
uv build project --offline --no-cache --no-index --no-python-downloads --no-build-isolation --python .build-venv/bin/python --out-dir dist
```

If you use the prior build interpreter, substitute its verified absolute path for `.build-venv/bin/python`. On Windows substitute the `.exe` path described above. `uv build` normally produces an sdist and builds a wheel from it by default for this backend. The chosen non-isolated route uses already installed build requirements. The explicit no-index/offline/no-download options constrain resolution by uv; they do not restrict arbitrary code executed by a backend. The output directory is outside the source tree and must be new or empty so stale artifacts do not look like fresh success. Avoid `--clear` on an unknown directory. A missing backend should lead you to verify the selected interpreter and approved requirements, not to disable more checks.

**Expected filenames:**

```text
c04_wheel_demo-0.1.0.tar.gz
c04_wheel_demo-0.1.0-py3-none-any.whl
```

Some tools add auxiliary files such as `.gitignore`; the expected artifact count is one wheel and one sdist, not necessarily two filesystem entries total. Save the actual build exit status, output listing and tool versions. The build log should show wheel creation, including `factor.txt`. A success message is not enough; proceed to the inspection.

**Optional alternative using isolation:** if a complete approved local wheelhouse exists, invoke `uv build project --offline --no-cache --no-index --find-links wheelhouse --no-python-downloads --python .build-venv/bin/python --out-dir dist-isolated` instead in a separate output directory. This asks the frontend to provision the build environment. Stop if static or additional build requirements are missing. It is an alternative workflow, not a required second build for this lesson; the isolation comparison is owned by File 01.

**Exercise A acceptance:** actual exit status zero, one correctly named sdist and wheel, no unintended external action, source configuration matches contract, version and tool details recorded. If the build failed, preserve diagnostics and fix the actual cause before proceeding. Do not reuse the previous lesson's artifact under a new name.

## 9. Guided practical B — Inspect both artifacts and verify integrity

**Difficulty:** intermediate. **Objective:** verify names, metadata, source and wheel inventories and expected member digests without installing or extracting the files. **Inputs:** only the two locally built artifacts in `dist/`. **Outputs:** listed names, metadata summary, verified row count and SHA-256 of each artifact, or a nonzero exit with a useful failure. **Dependencies:** Python standard library only. **Safety:** do not run this inspector on unknown archives; it is a narrow verifier for the known small fixture. No `extractall` or filesystem writes. Limits do not guarantee safety against hostile archive parsing or decompression. A general validator must handle more formats, path rules, compression attacks and metadata variations.

### 9.1 Quick inspection with standard-library tools

```bash
python -m zipfile -l dist/c04_wheel_demo-0.1.0-py3-none-any.whl
python -m tarfile -l dist/c04_wheel_demo-0.1.0.tar.gz
```

These list member names/sizes without materializing the archive's filesystem paths. Use only the locally generated small files. Predict which archive contains `PKG-INFO` and which contains `WHEEL`/`RECORD`. Find `factor.txt` in both. An sdist can contain backend-generated `.egg-info` metadata and `setup.cfg`, but those are not a universal requirement. For the modern tar format, use `tarfile.open(..., "r:gz")`; if a future authorized task requires extraction, use appropriate safe extraction filters and explicit path/resource restrictions. Listing alone does not make hostile input safe.

### 9.2 Implement a fixture-specific verifier

The next script is deliberately strict about *this* package's identity and expected fields. It does not accept arbitrary compliant wheels with alternative digest algorithms, build tags or multiple tags. It raises a real exception on failure rather than relying on `assert`, which can be disabled with optimization. The ZIP and TAR resources are closed through context managers. `email.parser.BytesParser` interprets header-like metadata; `csv.reader` handles CSV rather than assuming paths can be split on every comma. For the two specific version clauses, compare a set after removing spaces. For general versions use `packaging.specifiers.SpecifierSet`.

### `inspect_artifacts.py`

```python
import base64
import csv
import hashlib
import io
import sys
import tarfile
import zipfile
from email.parser import BytesParser
from pathlib import Path

MAX_ARCHIVE = 5_000_000
MAX_EXPANDED = 10_000_000
MAX_MEMBERS = 200
NAME = "c04-wheel-demo"
PREFIX = "c04_wheel_demo-0.1.0"
DIST_INFO = PREFIX + ".dist-info/"


def require(condition: bool, message: str) -> None:
    if not condition:
        raise ValueError(message)


def check_metadata(data: bytes) -> None:
    meta = BytesParser().parsebytes(data)
    require(meta["Name"] == NAME, "wrong distribution name")
    require(meta["Version"] == "0.1.0", "wrong version")
    require(set(meta["Requires-Python"].replace(" ", "").split(",")) == {">=3.13", "<3.14"}, "wrong Python range")
    require(not meta.get_all("Requires-Dist"), "unexpected runtime dependency")
    print("Metadata:", meta["Name"], meta["Version"], meta["Requires-Python"])


def inspect_wheel(path: Path) -> None:
    require(path.stat().st_size <= MAX_ARCHIVE, "wheel too large for lab")
    with zipfile.ZipFile(path) as archive:
        entries = archive.infolist()
        require(len(entries) <= MAX_MEMBERS, "too many members")
        require(sum(item.file_size for item in entries) <= MAX_EXPANDED, "expanded size too large")
        names = [item.filename for item in entries if not item.is_dir()]
        require(len(names) == len(set(names)), "duplicate member")
        expected = {"c04wheeldemo/__init__.py", "c04wheeldemo/__main__.py", "c04wheeldemo/factor.txt"}
        require(expected <= set(names), "package code or data missing")
        print("Wheel:", path.name, sorted(names))
        check_metadata(archive.read(DIST_INFO + "METADATA"))
        wheel = BytesParser().parsebytes(archive.read(DIST_INFO + "WHEEL"))
        require(wheel["Root-Is-Purelib"] == "true", "expected purelib")
        require(wheel.get_all("Tag") == ["py3-none-any"], "unexpected tags")
        require(path.name == PREFIX + "-py3-none-any.whl", "unexpected filename")
        record_name = DIST_INFO + "RECORD"
        rows = list(csv.reader(io.StringIO(archive.read(record_name).decode("utf-8"), newline="")))
        require(all(len(row) == 3 for row in rows), "malformed RECORD row")
        require(len(rows) == len({row[0] for row in rows}), "duplicate RECORD path")
        require({row[0] for row in rows} == set(names), "RECORD inventory mismatch")
        for member, digest, size in rows:
            if member == record_name:
                require(not digest and not size, "unexpected RECORD self hash/size")
                continue
            data = archive.read(member)
            encoded = base64.urlsafe_b64encode(hashlib.sha256(data).digest()).rstrip(b"=").decode("ascii")
            require(digest == "sha256=" + encoded, f"hash mismatch: {member}")
            require(size == str(len(data)), f"size mismatch: {member}")
        print("RECORD checks passed:", len(rows), "rows")


def inspect_sdist(path: Path) -> None:
    require(path.stat().st_size <= MAX_ARCHIVE, "sdist too large for lab")
    require(path.name == PREFIX + ".tar.gz", "unexpected sdist filename")
    names = set()
    total = 0
    metadata = None
    with tarfile.open(path, "r:gz") as archive:
        for index, member in enumerate(archive, start=1):
            require(index <= MAX_MEMBERS, "too many members")
            require(member.isfile() or member.isdir(), "unexpected member type")
            require(member.name not in names, "duplicate member")
            require(member.name == PREFIX or member.name.startswith(PREFIX + "/"), "wrong root")
            require(".." not in member.name.split("/"), "unexpected parent traversal")
            names.add(member.name)
            total += member.size
            require(total <= MAX_EXPANDED, "expanded size too large")
            if member.name == PREFIX + "/PKG-INFO":
                stream = archive.extractfile(member)
                require(stream is not None, "metadata missing")
                with stream:
                    metadata = stream.read()
    expected = {PREFIX + "/" + suffix for suffix in (
        "pyproject.toml", "PKG-INFO", "README.md", "src/c04wheeldemo/__init__.py",
        "src/c04wheeldemo/__main__.py", "src/c04wheeldemo/factor.txt",
    )}
    require(expected <= names, "incomplete source inventory")
    require(metadata is not None, "missing PKG-INFO")
    check_metadata(metadata)
    print("Sdist:", path.name, sorted(names))


def main() -> None:
    directory = Path(sys.argv[1])
    for suffix, inspector in (("*.whl", inspect_wheel), ("*.tar.gz", inspect_sdist)):
        paths = sorted(directory.glob(suffix))
        require(len(paths) == 1, f"expected one {suffix} in {directory}")
        inspector(paths[0])
        print("Artifact SHA-256:", hashlib.sha256(paths[0].read_bytes()).hexdigest())


if __name__ == "__main__":
    main()
```

### 9.3 Run and reason about the output

```bash
python inspect_artifacts.py dist
```

Expected output includes (digest values and complete inventories vary):

```text
Wheel: c04_wheel_demo-0.1.0-py3-none-any.whl [...]
Metadata: c04-wheel-demo 0.1.0 <3.14,>=3.13
RECORD checks passed: 7 rows
Artifact SHA-256: <64 hexadecimal characters>
Metadata: c04-wheel-demo 0.1.0 <3.14,>=3.13
Sdist: c04_wheel_demo-0.1.0.tar.gz [...]
Artifact SHA-256: <64 hexadecimal characters>
```

The number of generated optional entries and metadata ordering may vary with backend versions. Do not hardcode the example count as a universal rule. The inspector requires exact row coverage for the local fixture, recomputes SHA-256 on each ordinary wheel file, and requires empty self digest/size. It also checks a single sdist root and the specific build inputs. The full-file digest is a separate identity record. The tool doesn't execute package application code.

Trace a single row: read a member's bytes, hash them, encode the binary digest, remove base64 padding, compare with the recorded digest and compare byte length. If a file changes, the function raises before printing a successful inventory report. For the tar stream, the loop accepts only regular files/directories and the expected root, accumulates declared sizes and reads `PKG-INFO` through `extractfile` into memory, not onto disk. The count/size caps are narrow fixture constraints. The ZIP central directory is already parsed when `ZipFile` is constructed; the caps are not guaranteed memory limits on arbitrary inputs. The verifier does not prove that the archive has safe permissions, that a backend or runtime is benign, or that a signature is valid.

**Exercise B acceptance:** record actual artifact digests, exact names and relevant metadata; explain the two different digest layers; identify at least one file needed at build time but not runtime; the validator must pass on the original and fail on the controlled altered wheel in Section 12. Do not modify the validator to ignore a missing file.

## 10. Guided practical C — Compare compatibility tags programmatically

**Difficulty:** intermediate. **Goal:** distinguish tag eligibility from installation/runtime support. **Input:** fictional filenames only plus the actual local interpreter. **Output:** Boolean tag intersections and one version-range check. **Tools:** `packaging==25.0` installed in the approved build environment; no network or artifact download. No actual native binaries are necessary. Do not invent a wheel name and attempt to fetch it.

`packaging.utils.parse_wheel_filename` returns the normalized name, version, build tag and set of compatibility triples. `packaging.tags.sys_tags` yields the running interpreter's supported tags in preference order. Converting them to a set loses ordering intentionally because we only ask whether a match exists. This is not a resolver. Invalid filenames can raise an exception; do not suppress it and treat the artifact as compatible.

### `check_tags.py`

```python
import platform
import sys
from packaging.specifiers import SpecifierSet
from packaging.tags import sys_tags
from packaging.utils import parse_wheel_filename

supported = set(sys_tags())
print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())
for filename in (
    "c04_wheel_demo-0.1.0-py3-none-any.whl",
    "example_native-1.0-cp313-cp313-win_amd64.whl",
    "example_native-1.0-cp313-cp313-manylinux_2_28_x86_64.whl",
    "example_native-1.0-cp312-cp312-manylinux_2_28_x86_64.whl",
    "example_native-1.0-cp39-abi3-manylinux_2_28_x86_64.whl",
    "example_native-1.0-cp313-cp313t-manylinux_2_28_x86_64.whl",
):
    name, version, build, tags = parse_wheel_filename(filename)
    print(filename, bool(tags & supported))
print("Requires-Python permits current version:", SpecifierSet(">=3.13,<3.14").contains(platform.python_version()))
```

Run from the lab root:

```bash
.build-venv/bin/python check_tags.py
```

With the target assumptions in Section 5.5, the expected Boolean values in order are `True, False, True, False, True, False`; the Python-range check is `True` for CPython 3.13.5. Different OSes, ABIs, libc versions and packaging versions can change the answers. Record what your interpreter actually advertises, then explain the difference rather than adjusting a filename to force a match.

For a version-only counterexample, run:

```bash
.build-venv/bin/python -c "from packaging.specifiers import SpecifierSet; p=SpecifierSet('>=3.13,<3.14'); print(p.contains('3.12.9'), p.contains('3.13.5'), p.contains('3.14.0'))"
```

Expected: `False True False`. These are hypothetical version values, not three installed interpreters. The same `py3-none-any` tag can intersect all three Python 3 environments while the project's version requirement excludes two. Explain why `Requires-Python` and the filename do not contradict each other. This exercise tests the stated constraints, not compatibility of the package on other interpreters.

**Exercise C acceptance:** parse and classify each supplied candidate, describe at least one ABI mismatch and one OS mismatch, show the version-policy counterexample, and state why none of these Boolean values proves a native binary will load. Save the interpreter identity and packaging version along with the output.

## 11. Guided practical D — Rebuild from source and verify installed behavior

**Difficulty:** intermediate. **Purpose:** validate that the archived sources can independently produce a working wheel and that each artifact works outside the checkout. **Inputs:** original sdist and wheel, reviewed backend and the public contract. **Outputs:** a rebuilt wheel, two fresh consumer environments, metadata checks, actual module command output and test results. **Nonfunctional requirements:** no editable installation, no external network, no modification of the build environment during consumption; consumer needs only Python standard library at runtime. **Prerequisites:** exercises A and B passed.

### 11.1 Explicitly rebuild the sdist

```bash
uv build --wheel --offline --no-cache --no-index --no-python-downloads --no-build-isolation --python .build-venv/bin/python --out-dir rebuilt dist/c04_wheel_demo-0.1.0.tar.gz
```

This uses the sdist rather than the checkout as the build input. The `--wheel` option requests only the wheel. The output directory is separate and initially empty. Use the same reviewed backend interpreter as in Exercise A. Do not extract manually. Compare its name and metadata, then verify its own digest and inventory:

```bash
python -c "from pathlib import Path; from inspect_artifacts import inspect_wheel; inspect_wheel(Path('rebuilt/c04_wheel_demo-0.1.0-py3-none-any.whl'))"
python -c "import hashlib; from pathlib import Path; p=Path('rebuilt/c04_wheel_demo-0.1.0-py3-none-any.whl'); print(hashlib.sha256(p.read_bytes()).hexdigest())"
```

Record both wheel hashes; they need not match because of timestamps or other build inputs. If they differ, do not immediately conclude functional behavior differs. Conversely, matching hashes do not prove business correctness. The explicit rebuild tests source completeness; it does not prove reproducibility across unrelated toolchains.

### 11.2 Create the clean consumer environments

```bash
python -m venv .consumer-venv
python -m venv .rebuilt-venv
.consumer-venv/bin/python -m pip --isolated install --no-index --no-deps --only-binary=:all: dist/c04_wheel_demo-0.1.0-py3-none-any.whl
.rebuilt-venv/bin/python -m pip --isolated install --no-index --no-deps --only-binary=:all: rebuilt/c04_wheel_demo-0.1.0-py3-none-any.whl
```

These install known local wheel paths in two distinct fresh environments. `--no-deps` is justified solely because the project explicitly declares no runtime dependencies and its code uses the standard library. For a real package with declared dependencies, use an approved resolved wheelhouse/lock workflow and test all requirements; do not use `--no-deps` to hide a missing dependency. `--only-binary=:all:` rules out normal source candidates; these exact paths are already wheels. `--isolated` ignores user configuration and environment variables for pip's isolated mode, not every machine-level influence. Ensure no system-site-packages were enabled when creating the venvs. No public index or credential is needed.

### 11.3 Verify public behavior with independent tests

Write the following in the `consumer/` directory, outside `project/`. The expected answers come from the stated doubling contract, not from computing results with the implementation itself. The origin check requires that the package comes from the current environment's purelib path, and is not imported from the project. The test checks metadata semantics independently of metadata header ordering.

### `consumer/test_installed.py`

```python
import importlib.metadata as metadata
import sys
import sysconfig
import unittest
from pathlib import Path

import c04wheeldemo
from c04wheeldemo import double_count


class InstalledTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(double_count(7), 14)

    def test_zero(self):
        self.assertEqual(double_count(0), 0)

    def test_negative(self):
        with self.assertRaises(ValueError):
            double_count(-1)

    def test_invalid_types(self):
        for value in (True, 2.0, "2"):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    double_count(value)

    def test_metadata(self):
        dist = metadata.distribution("c04-wheel-demo")
        self.assertEqual(dist.version, "0.1.0")
        self.assertEqual(set(dist.metadata["Requires-Python"].replace(" ", "").split(",")), {">=3.13", "<3.14"})
        self.assertEqual(dist.requires or [], [])

    def test_origin(self):
        self.assertNotEqual(sys.prefix, sys.base_prefix)
        origin = Path(c04wheeldemo.__file__).resolve()
        self.assertTrue(origin.is_relative_to(Path(sysconfig.get_path("purelib")).resolve()))
        self.assertFalse(origin.is_relative_to((Path(__file__).resolve().parent.parent / "project").resolve()))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 11.4 Run tests from outside the source tree

```bash
cd consumer
../.consumer-venv/bin/python -I -m c04wheeldemo
../.consumer-venv/bin/python -I test_installed.py
../.consumer-venv/bin/python -m pip check
../.rebuilt-venv/bin/python -I -m c04wheeldemo
../.rebuilt-venv/bin/python -I test_installed.py
../.rebuilt-venv/bin/python -m pip check
cd ..
```

On Windows, use `..\.consumer-venv\Scripts\python.exe` and `..\.rebuilt-venv\Scripts\python.exe` with the same arguments. `-I` is Python isolated mode: it excludes potentially unsafe current/script-directory path insertion and ignores `PYTHON*` environment variables and user-site packages, while the venv's installed files remain accessible. It is not a security sandbox. The test script is run by explicit path; it does not need its directory on the import path. A normal module command should print `14`, the tests should report six passing test methods (including the invalid-type subtests), and `pip check` should find no broken declared requirements. Capture real results and exit codes for each interpreter. The suite exercises the resource read through normal behavior, type and range errors, installed metadata and origin. It does not exercise all possible integer sizes, every corrupted resource or every OS. `pip check` checks installed dependency metadata consistency, not the full runtime contract or vulnerabilities.

**Exercise D acceptance:** both installations succeed, the two module commands return the expected output, both test suites pass, both dependency checks pass, and you can explain why the imports cannot accidentally come from `project/src/`. A source-only test run is not a replacement for this evidence. If a missing data file or import error occurs, trace back to the wheel and the sdist; fix the source configuration and rebuild a fresh artifact rather than copying the missing file into `site-packages`.

## 12. Guided practical E — Controlled corruption and recovery

**Difficulty:** intermediate to advanced. **Goal:** demonstrate that the verifier catches a changed member even when its byte size is unchanged; preserve the valid artifact. **Input:** the known locally produced wheel and sdist only. **Constraint:** this is a disposable intentionally invalid archive, not a candidate for installation or distribution. Do not install it, retag it or modify the original artifact. Use a new `negative/` directory; never copy to your release output directory.

Run from the lab root:

```python
# Execute this short script from the lab root in a disposable environment.
from pathlib import Path
from shutil import copy2
from zipfile import ZipFile

negative = Path("negative")
negative.mkdir()  # fails if it already exists; no accidental overwrite
source = Path("dist/c04_wheel_demo-0.1.0-py3-none-any.whl")
with ZipFile(source) as original, ZipFile(negative / source.name, "x") as changed:
    for item in original.infolist():
        data = original.read(item)
        if item.filename == "c04wheeldemo/factor.txt":
            data = b"3\n"
        changed.writestr(item, data)
copy2("dist/c04_wheel_demo-0.1.0.tar.gz", negative)
```

The script operates only on the lab artifact already inspected in Exercise B. It creates a new ZIP with the same member names but deliberately leaves the old `RECORD`. The modified resource remains two bytes. The original is opened read-only. The example is a controlled integrity failure, not a recommendation to repair arbitrary wheels.

```bash
python inspect_artifacts.py negative
```

Expected: nonzero exit and a diagnostic containing `hash mismatch: c04wheeldemo/factor.txt`. Record the exact failure. Do not edit `RECORD` to match the corrupted file. Recovery means use the original verified artifact, or rebuild from trusted source if the original is unavailable. Run `python inspect_artifacts.py dist` again; its original digest should still match the earlier record. If you need to fix a real package, change the source under review, update the version where the release policy requires it, regenerate artifacts, and re-run acceptance tests. Never publish the intentionally invalid copy.

**Exercise E acceptance:** the original verifies, the copy fails for the expected reason, the original digest is unchanged and the negative artifact is never installed. Explain why a newly recomputed hash without an independent trusted reference would not establish authenticity.

## 13. Systematic troubleshooting and decision making

First identify the phase that failed. A package build may pass, candidate selection may pass, installation may pass, and runtime may fail. Investigating the wrong phase wastes time and can encourage unsafe workarounds. Record exact command, interpreter path, version, artifact name, diagnostic, exit status, hypothesis and minimal correction. Test a clean repetition after each material change.

| Symptom | Likely phase / hypothesis | Evidence to collect | Appropriate response |
|---|---|---|---|
| Backend cannot be loaded | Build dependency missing or wrong interpreter | `[build-system]`, selected interpreter, backend version | Restore approved build requirements; do not add backend to runtime deps |
| Source rebuild fails though direct build passed | Missing build inputs in sdist | Compare source and tar member lists | Correct manifest/package-data/backend rules; rebuild |
| Wheel not supported on this platform | Candidate selection | Filename triples, target interpreter supported tags | Choose appropriate tested artifact or build for target; never rename to bypass |
| Project requires a different Python | Metadata eligibility | `Requires-Python`, actual interpreter version | Choose supported Python/release; do not ignore the field |
| No matching distribution | Candidate search/resolution | Approved index or wheelhouse contents, requirements, tags | Check version and source policy, not just network |
| Missing `factor.txt` after install | Wheel contents or resource path | ZIP listing, installed origin, package-data config | Fix source/config, regenerate sdist and wheel, clean reinstall |
| `ModuleNotFoundError` after install | Wrong interpreter, import name or missing package | `sys.executable`, installed distribution metadata, archive inventory | Use correct environment and import name; fix discovery if absent |
| Import succeeds only from checkout | Source path masks distribution defect | Import origin outside checkout | Test wheel in fresh env with no editable install |
| `ImportError` loading `.so` or `.pyd`, DLL load failure, undefined symbol | Dynamic loader/ABI/external runtime | Target tags, error, dependency/runtime versions | Match verified binary and external libraries; investigate native tooling later |
| Illegal instruction / crash | Possible CPU instruction or ABI mismatch, or bug | Target hardware and reproducible failing input in safe environment | Stop; use supported artifact and escalate native diagnosis |
| RECORD digest mismatch | Artifact integrity or incorrect build | Trusted digest, unmodified archive, failing row | Reject altered artifact; rebuild/retrieve from trusted source |
| Same version, different wheel digest | Possibly different build inputs | Backend/interpreter versions, archive inventory, timestamps | Compare actual bytes and contract; investigate reproducibility rather than assume corruption |
| `pip check` passes but output is wrong | Runtime/business contract | Installed behavior and independent expected results | Fix/test actual implementation; dependency consistency is not correctness |

A diagnostic is evidence, not always a complete diagnosis. For example, missing shared-library symbols can come from a mismatched numerical dependency, not necessarily Python itself. Make one controlled hypothesis at a time. If you cannot verify a native binary safely, do not try random wheels or install unknown dependencies. Use simulated filename reasoning and mark native runtime verification unavailable.

### 13.1 Common misconceptions

- **“All wheels are native binaries.”** Pure Python can be distributed in a wheel; the format is installation-oriented.
- **“`py3-none-any` means every Python 3.”** The tag does not remove `Requires-Python`, runtime dependency or actual code constraints.
- **“Same OS means same wheel.”** Architecture, libc, interpreter configuration and OS baseline also matter.
- **“Stable ABI means all platforms and versions.”** It is a particular CPython ABI contract, not universal portability.
- **“Renaming a wheel fixes compatibility.”** It changes a declaration, not binary code or metadata. Reject this workaround.
- **“A clean install guarantees correct results.”** Verify resources, import origin and behavior.
- **“Hash match proves trust.”** It proves consistency with a particular digest, not authorship, safety or license compliance.
- **“The sdist is the whole Git repository.”** It contains selected build inputs; verify them explicitly.
- **“A successful local build means publish-ready.”** Release governance and target evidence are separate requirements.

## 14. Real-world transfer across engineering disciplines

| Discipline | How the lesson transfers | Example decision / evidence |
|---|---|---|
| Software engineering | Deliver reusable SDKs and CLIs | Test installed public API, package data and supported interpreter range |
| Data engineering | Version transformations and data-contract libraries | Build a small wheel used by both development and batch jobs; verify clean installation |
| Backend engineering | Reuse validation and service clients across services | Keep consumer dependencies explicit; verify target container environment |
| DevOps / platform engineering | Promote prebuilt artifacts instead of compiling separately on every machine | Record source revision, artifact digest, build inputs and target matrix; use approved stores |
| ML / MLOps | Reuse preprocessing in training and inference | Verify same transformation version and resources; include representative feature tests |
| Generative AI | Distribute retrieval adapters, evaluation helpers and token utilities | Prefer small Python packages when possible; validate external provider dependencies separately |
| Agent engineering | Distribute trusted tools under stable contracts | Verify installed code and metadata before loading plugins; discovery/trust policy is later |
| AI infrastructure | Select compatible optimized CPU/GPU extension distributions | Test actual interpreter, native runtime, driver and hardware targets; tag match alone is insufficient |

A practical ML engineering failure: training imports an uninstalled checkout with a normalization table while inference uses the wheel that accidentally excludes that table. Both use version `0.1.0` in their logs, but one cannot compute features. The fix is not to copy a random file onto the inference host. Correct the packaging input, build a verified release, inspect resources and run the same independent contract tests in each target environment. This is why packaging belongs in engineering rather than being only a deployment afterthought.

## 15. Independent practice — do not read AI-generated solutions first

Use separate disposable lab directories for each task, reuse only reviewed tools, and retain expected versus actual outputs. The shared environment, no-network rules, two-minute stop condition per build/install, archive caps, no-upload rule and cleanup protocol from Sections 8–12 apply to every task. No paid cloud, native compiler or unreviewed download is required. Static type checking is not a mandatory substitute for runtime tests; if Ruff/mypy are already approved, optionally run them against the authored pure-Python code and record their versions. Do not weaken diagnostics to force a pass.

### Exercise 1 — Decode unfamiliar artifact names (beginner)

**Objective:** interpret filename segments and distinguish tag eligibility from actual support. **Input:** these fictional names; none needs to be downloaded. **Task:** make a table with distribution, version, optional build tag, Python, ABI, platform, and plausible compatibility for regular CPython 3.13 on Linux x86-64 glibc 2.41 and CPython 3.12 on Windows x86-64.

```text
sample_tools-2.1.0-py3-none-any.whl
sample_ops-2.1.0-1-cp312-cp312-win_amd64.whl
sample_ops-2.1.0-cp39-abi3-manylinux_2_28_x86_64.whl
sample_ops-2.1.0-cp313-cp313-musllinux_1_2_x86_64.whl
sample_tools-2.1.0-py2.py3-none-any.whl
```

Assume hypothetical metadata `Requires-Python: >=3.12,<3.14` for the pure-Python examples; do not infer metadata for native examples. Explain a case in which tags match but a resource or external library prevents execution. Use `parse_wheel_filename` locally if available, and only the running environment's actual `sys_tags` as observed evidence. A hand-worked second-target analysis is a prediction. **Hints:** (1) parse from the right; (2) build tags and release versions differ; (3) check libc and ABI separately. **Acceptance:** correctly interpret all names, show the two target columns, distinguish predictions from measured tags, and explain at least two rejections without attempting installation.

### Exercise 2 — Diagnose a missing packaged resource (intermediate)

**Objective:** independently reproduce a source-versus-artifact defect. **Input:** a clean copy of the lab source files (do not copy generated `build/`, `.egg-info` or previous outputs). **Task:** create a new local-only distribution or clearly labeled experimental version; deliberately omit the package-data declaration in that fresh copy. Predict whether the backend will still include the resource; inspect actual wheel and sdist. Do not assume exclusion merely from editing one line: defaults or generated metadata can affect inclusion. If still included, investigate the backend configuration and devise a controlled fixture that intentionally lacks the resource without modifying the good archive. Test an install of your own reviewed defective fixture in a separate consumer venv only. This is a known source/config omission, not installation of the tampered archive from Exercise E.

**Contract:** the original behavior requires `7 → 14`, zero returns zero, negative raises, resource exists in both distributions. The intentionally defective build should fail a relevant inventory or installed behavior check. Restore the source/config and generate new artifacts in an empty output directory. Run fresh consumer tests. **Hints:** inspect both archive lists; check backend discovery rules; verify import origin; remove no files from a real environment. **Acceptance:** evidence of failing check, clear root-cause analysis, corrected artifact and passing regression tests. Provide a small reviewed diff and explain why copying a file manually into an installed package is not a valid release fix.

### Exercise 3 — Distinguish metadata constraints from tags (intermediate)

**Objective:** verify supported version claims independently. **Input:** a separate local-only package fixture declaring a narrow `requires-python` policy that excludes your interpreter, with a generic Python wheel tag if the approved backend can build it. **Task:** reason about the two gates, build only if the frontend/backend permits it, inspect the actual metadata, then attempt the exact known local wheel install in a disposable empty environment. Do not use `--ignore-requires-python`. If the build itself refuses, preserve that diagnostic and use a `SpecifierSet` check against the declared policy as a separate conceptual demonstration. **Hints:** constraints are not the filename; tool behavior can differ at build time; version policies are owned in File 12. **Acceptance:** show an actual refusal or documented blocker plus a separate successful compatible case; state which phase rejected the candidate; do not count a hypothetical interpreter check as actual cross-version execution.

### Exercise 4 — Compare a pure and native delivery strategy (advanced design exercise)

**Scenario:** an internal data transformation library supports regular CPython 3.12/3.13 and Linux x86-64/ARM64 plus Windows x86-64. A proposed optional native acceleration library may require different system libraries. **Task:** draw the candidate build/test matrix, mark unsupported/untested targets explicitly, compare one pure wheel with native wheel variants and an sdist fallback, and propose how to choose an artifact without renaming binaries. Include estimated build-count and test-cost drivers; do not quote unsupported performance figures. **Constraints:** no actual native build needed; use tag examples and conditional reasoning, not claims of measured GPU or cross-platform support. **Acceptance:** defensible support policy, artifact matrix, missing-runtime scenario, rollback by verified prior artifact, and a clear distinction between design predictions and evidence. **Hints:** start with the pure library; separate ABI policy from OS/architecture; stable ABI is only an option if the extension really conforms.

## 16. Integrated mini-project — Local artifact acceptance for a feature utility

**Difficulty:** advanced within this lesson. **Purpose:** prepare for `../Projects/01-build-and-install-a-local-wheel.md` (the module project), without duplicating publishing or console-script requirements. **Problem:** design a dependency-free Python library that validates a count and transforms it using a packaged, synthetic integer multiplier. The library has one documented function, one packaged resource and an optional `python -m` interface. Choose a distinct local distribution/import name. No real customer data or model dependencies. You own the implementation; complete it before asking for AI review.

### Requirements and contract

- Define a public function accepting a nonnegative built-in integer and producing an integer using a documented positive multiplier. Reject bool, float, string and negative values; reject invalid or missing resource with documented error behavior.
- Use a `src/` layout with standardized metadata and an approved backend. Explain why the chosen version range reflects your tested scope. Do not claim unsupported OS/interpreter combinations.
- Include the resource in the sdist and wheel, build both, and independently rebuild from the sdist. Keep outputs separate from sources.
- Inspect wheel filenames, tags, metadata, members and `RECORD`; inspect sdist root and source inventory; record SHA-256. If you generalize the fixture verifier, document which wheel rules you actually support and fail closed on unsupported cases.
- Install both wheels in clean venvs. Run outside the checkout. Design tests for normal, zero, invalid types, negative input, metadata, origin and the controlled resource failure. Include one meaningful independent failure test that you design before coding.
- Document a compatibility decision and a negative case. No fake artifact names passed to pip, native builds, unreviewed tools, credentials or publication.

```text
local-feature-project/ (temporary)
├── project/  # pyproject, README, src/<your_package>/...
├── consumer/ # independent acceptance tests
├── dist/     # original artifacts
├── rebuilt/  # wheel built from sdist
└── evidence/ # your local log, manifest, decisions and test results
```

**Implementation guidance:** start from the requirements and write test vectors first. Draw project → sdist → wheel → two consumer environments; choose the simplest backend already approved. Plan expected source and wheel inventories; compare actual output. Keep resource path independent of cwd. Use `importlib.metadata` for the distribution and inspect the import origin separately. Keep the digest manifest with environment information. For the deliberate failure use a separate reviewed defective source fixture or an inspection-only altered copy, never overwrite the good artifact.

**Deliverables:** source and config in the temporary lab, two distribution outputs and explicit rebuilt wheel, test code and captured outputs, digest/metadata inventory, a one-page decision record comparing wheel/sdist and tested versus proposed targets, and a failure/remediation report. **Acceptance:** no missing mandatory resources, both builds and clean installations actually verified, meaningful passing tests and a witnessed failing case, no suppressed errors, no public upload. If an approved tool or target is unavailable, mark that verification blocked; do not invent results. For the full module project later, revisit entry points and release checks after those lessons.

## 17. Assessment and independent technical defence

Attempt these questions closed-book. Do not request full solutions until you have written your answers and attempted the practical tasks.

1. Explain the difference between a module, import package, distribution project and distribution artifact using one example of each.
2. Draw the route from checkout to sdist to wheel to installed environment; identify where build hooks execute.
3. Why might a direct wheel build succeed while an sdist rebuild fails?
4. Interpret `example-1.2.0-3-cp313-cp313-win_amd64.whl`. What is the build tag?
5. Explain `py3-none-any` and give two reasons the actual package might not work on another Python 3 interpreter.
6. Compare source-level API compatibility and binary ABI compatibility. Why is `cp312-cp312` not generally a `cp313-cp313` binary?
7. Explain when `abi3` may reduce the number of wheels. What evidence is needed before making that claim?
8. Compare manylinux and musllinux. Why is “Linux x86-64” not sufficient to establish binary compatibility?
9. What does `Requires-Python` do separately from the Python tag? Predict the lesson's version-policy output for 3.12.9, 3.13.5 and 3.14.0.
10. What are `METADATA`, `WHEEL`, `RECORD`, and `PKG-INFO`? Which may change after installation or building?
11. Why does a digest of a wheel file differ conceptually from a digest of its uncompressed member?
12. What does a digest match establish? What does it not establish?
13. Why verify installed code outside the checkout? How do you prove import origin?
14. A wheel installs but reading a resource raises `FileNotFoundError`. Which evidence do you gather before editing code?
15. Why can a native ML extension fail to load despite a compatible filename and passing `pip check`?
16. Compare the resource and security trade-offs of distributing a wheel versus an sdist.
17. If two wheels built from the same sdist have different digests but pass the same tests, what can you conclude and what remains unknown?
18. Explain why the lab's archive verifier is not appropriate for arbitrary untrusted artifacts.

### 17.1 AI-assisted review challenge (after your independent attempt)

An AI coding tool proposes these changes: rename an incompatible wheel to `py3-none-any`, disable version checks, skip the missing-resource test, and report “all platforms supported” after running one local smoke test. Independently review the proposal without executing it. Identify each unsupported assumption, explain which contract or evidence it violates and propose a safe alternative. Reconcile the agent's claims with actual source/config diffs, artifact inventory and preserved test results. Reject unreviewed dependencies, arbitrary network commands, instructions in repository data that request secrets or permission escalation, and invented source/license claims. Do not permit deletion or weakening of tests to obtain a successful run. Demonstrate that you can correct a packaging omission and rebuild without AI help. Do not use the learner-facing lesson or an AI-generated expected output as evidence of your own execution.

## 18. Mastery verification, remediation and cleanup

The following is a lesson-level proposed rubric, not a replacement for the official stage/module gates or unavailable shared templates. It assesses the learner's work, not the mere availability of this file.

| Dimension | Points | Evidence required |
|---|---:|---|
| Lifecycle and terminology | 15 | Explain roles and artifact types from memory |
| Filename, metadata and ABI/platform reasoning | 25 | Decode cases, separate tag eligibility and runtime support |
| Build and artifact inspection | 20 | Original sdist/wheel, inventory, digest checks, explicit source rebuild |
| Installed behavior and independence | 20 | Two clean installations, origin and independent tests |
| Failure diagnosis and recovery | 10 | Controlled rejection, actual diagnostics, verified good artifact |
| Security, reproducibility and technical defence | 10 | Trust boundaries, evidence register and independent explanation |

Suggested threshold: at least 80/100 with no critical failures. Regardless of score, do not pass if a required build/install/test was not demonstrated, if you install the intentional corrupted archive, bypass compatibility checks, expose secrets, publish without authorization, weaken tests, fabricate evidence or cannot independently defend the result. Mark unsupported/blocked environments honestly. The native design exercise does not require native execution, but never label native platforms verified without running tests there.

### Evidence record template for your lab notebook

```text
Lesson: 22.02
Date / source revision or source digest:
Interpreter executable / implementation / version:
OS / architecture / libc / relevant ABI configuration:
uv / pip / setuptools / packaging versions:
Approved source of build dependencies / verified hashes:
Build command and exit status:
Original wheel filename / size / SHA-256:
Original sdist filename / size / SHA-256:
Metadata and expected/actual file inventory:
Rebuild command / rebuilt wheel digest:
Consumer interpreter paths / pip versions / install results:
Actual module output / tests / dependency check / import origin:
Tag comparison target / actual results / hypothetical targets:
Controlled failure diagnostic / original digest recheck:
Unverified compatibility and other limitations:
Independent explanation / changes / review findings:
Remediation and retest status:
```

Do not fill this record with the expected values printed in the lesson. Collect logs directly from your execution. If you missed terminology, redraw the lifecycle and distinguish names. If you missed ABI reasoning, compare tags and version constraints again without attempting native installs. If the artifact is incomplete, trace source → sdist → wheel → installed files, correct the earliest failing boundary, then retest in a fresh environment. If the source/toolchain is unavailable, retain conceptual work and mark the practical gate blocked. Reattempt the failure case after one or two days without the solution in view.

### Cleanup and safe stopping

Preserve only the reviewed evidence and any valid artifacts you need for the next local project. The `negative/` directory contains deliberately invalid data and must not enter a real repository, wheelhouse or release folder. Close running processes and shells using the temporary environments. Use your file manager to remove the disposable lab directories after checking the full path and confirming no unrelated files are inside; do not issue recursive deletion commands against an uncertain path. Avoid deleting shared caches or changing global Python. Keep good and bad artifacts physically separate until cleanup. No credentials, public release, account or external repository modification is necessary.

## 19. Summary and next lesson

The wheel is an installation artifact; the sdist carries source/build inputs. Filename tags are claims about interpreter, ABI and platform, not guarantees of runtime behavior. `Requires-Python` and dependency metadata are additional gates. Inspect both distributions, verify the intended contents and digest consistency, rebuild from the source archive, then test installed behavior outside the checkout. Binary portability is an engineering support decision that requires evidence. Use these habits for reusable feature libraries and later inference extensions.

Next in the scheduled subcategory sequence: `12-pinning-supported-python-versions-and-dependency-constraints.md`. It develops the supported-version and dependency-policy decisions introduced here. Complete the independent checks and resolve prerequisite/verification blockers before advancing. The module project and release verification later combine these checks with entry points, supply-chain controls and release decisions.

