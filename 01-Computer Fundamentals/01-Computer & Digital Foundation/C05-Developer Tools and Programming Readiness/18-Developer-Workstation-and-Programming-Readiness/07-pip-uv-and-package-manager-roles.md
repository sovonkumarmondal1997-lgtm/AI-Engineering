# Module 18 — Lesson 07: pip, uv and Package Manager Roles

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `18-Developer-Workstation-and-Programming-Readiness/`  
**File:** `07-pip-uv-and-package-manager-roles.md`

## 1. Lesson orientation, objectives and prerequisites

### 1.1 The engineering problem

In Lessons 04 and 05, you verified which Python interpreter actually executes a program. In Lesson 06, you created a project-specific virtual environment and learned that dependency isolation does not establish a security boundary. The next question is: how does a project obtain the additional software it needs, and how do we know that software belongs to the correct environment?

Imagine a future data engineering pipeline that requires a library for reading tabular data. The library might require additional libraries that you did not select directly. A second application might require a different version of one of those libraries. Installing unrelated packages into one shared environment makes it difficult to understand compatibility, recover from errors, and reproduce results. Downloading an unknown package merely because its name resembles an import statement adds a security risk.

This lesson introduces package management as an engineering responsibility: describe the required software, identify an authorized source, resolve compatible versions, install only when justified, and verify the actual environment. You will inspect a minimal Python environment with `pip`, compare its responsibilities with `uv`, and reason about synthetic dependency conflicts. You do not need to install any third-party dependency or write your own application.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish a Python module, import package, distribution package, library, dependency, package index and installed distribution metadata.
- Explain why the name used for installation can differ from the name used for import.
- Distinguish direct and transitive dependencies, version constraints, Python-version restrictions, environment markers and compatible distribution artifacts.
- Read a small dependency graph, determine whether requirements can be satisfied together, and explain why a resolver may need to reconsider earlier decisions.
- Explain the respective responsibilities of an interpreter, environment manager, dependency resolver, installer, package repository and project manager.
- Explain why `pip` must be associated with the intended interpreter, and inspect installed distributions using `python -m pip --version`, `list` and `check`.
- Explain the purpose of `uv`, distinguish its pip-style interface from its project-management workflow, and inspect an existing approved uv installation if available.
- Recognize the differences between a wheel and a source distribution, including platform compatibility and build-time risk.
- Evaluate package provenance and installation risks without treating a known repository, matching hash, successful installation or passing dependency check as proof of safety.
- Investigate a fictional dependency conflict using evidence, without bypassing dependency constraints or protections for system-managed Python.
- Record actual observations separately from expected or synthetic results and prepare for Lesson 08 on reproducibility and lockfiles.

### 1.3 Prerequisite checkpoint

| Previous topic | Required recall | Diagnostic question |
|---|---|---|
| Module 11 — terminal and shell | Working directory, command lookup, arguments, exit status | Can two terminals resolve the same command differently? |
| Module 12 — programs and runtimes | Interpreter, program, standard library, external libraries | Is installing a library the same as running your program? |
| Module 13 — networks and internet | Host names, DNS, network connectivity, TLS | Does a successful encrypted connection prove the downloaded program is trustworthy? |
| Module 14 — security, privacy and reliability | Provenance, least privilege, authorization, credentials | Why should you not run an unknown package installation command? |
| Lesson 03 — trusted editor configuration | Editor extension vs external software, publisher trust | Does a Python editor extension install every Python library you need? |
| Lessons 04–05 — interpreter and PATH | Approved interpreter, version, executable identity | Can two Python environments with the same version contain different packages? |
| Lesson 06 — virtual environments | Prefixes, direct invocation, activation, package isolation | Does `venv` prevent a package from accessing files available to the OS user? |

Expected reasoning: command resolution and interpreter selection are context-dependent; a package installer changes environment state, whereas the interpreter runs code; TLS protects communication and helps authenticate the server but does not certify a package's behavior; dependency isolation is not security isolation. If these distinctions are unclear, revisit the relevant lesson before proceeding.

### 1.4 Learning progression and boundaries

Study Sections 2–5 first to understand the terminology, dependency graph, internal mechanisms, and security model. Section 6 provides command syntax and operating-system distinctions. Perform Section 7 only in a new authorized workspace. Then complete the engineering scenarios, troubleshooting, independent practice and assessment in Sections 8–12.

Suggested duration: 2–3 hours for the main learning activity, adjustable to your prior knowledge and tool access. No time limit is used as a mastery criterion.

This lesson introduces dependency declarations and locks at awareness level only. Detailed reconstruction, lock checking and uv project synchronization are reserved for Lesson 08 and the later integrated lab. Building or publishing packages, maintaining private indexes, native extension compilation, packaging backend implementation, complex dependency governance, GPU package installation, advanced resolver algorithms and production deployment are outside this lesson's scope.

Throughout the lesson, fictional package names and version relationships are reasoning fixtures. Do not search for, download or install a distribution simply because the same name happens to exist in a public repository.

## 2. Fundamental concepts: software packages and dependencies

### 2.1 Where does Python functionality come from?

Python provides a runtime and a standard library. A Python program can use functionality already supplied with that runtime or additional software installed separately. For example, `json` is a standard-library module that supports reading and writing JSON data. In a normal supported CPython installation, you do not install a third-party package named `json` to use the standard library.

```text
A Python program's possible sources of functionality

  Provided project source files
              |
              v
        Python interpreter
           /      |       \
          /       |        \
 standard     project      installed third-party
 library      modules      distributions (importable code)
```

The diagram is conceptual: Python's import machinery consults its configured search mechanisms and paths, not necessarily these three sources in that order. The essential point is that Python executes and imports code; a package installer obtains and installs software. An interpreter can run useful programs without external dependencies.

### 2.2 Module, import package, distribution package and library

| Term | Meaning | Example or illustration |
|---|---|---|
| Module | A unit of importable Python code or other importable implementation | `json` is a standard-library module/package name used in imports |
| Import package | An importable namespace that can contain submodules or subpackages | A fictional `acme_tools` package containing `acme_tools.reader` |
| Distribution package | A separately distributable unit of Python software, generally identified by distribution name and release version | A hypothetical archive named `lesson07_tools-1.0-py3-none-any.whl` |
| Library | A reusable collection of functionality; a general software-engineering term, not one specific packaging format | A numerical or document-processing library |
| Dependency | Software required by a project or another software component | A fictional reporting tool requiring a parser |
| Installed distribution metadata | Information about an installed distribution, such as its name, release and declared requirements | A `.dist-info` directory accompanying a modern installation |

The word *package* is ambiguous. When talking to a teammate, clarify whether you mean something installed by a package installer or something imported by Python. A distribution can provide multiple import packages, a command-line tool, shared namespace components, data files or no import package of its own. A package does not need to be written entirely in Python.

A real example for name distinction, not an installation recommendation: the distribution commonly called `Pillow` exposes the `PIL` import namespace. The installer name and import name differ. You cannot determine a trustworthy installation command from an unfamiliar import alone.

```text
ILLUSTRATIVE mapping (not a real distribution to install)

 Distribution: lesson07-tools, version 1.0
       |
       +-- acme_tools/       import namespace
       |   +-- reader.py     importable submodule
       +-- ...dist-info/     installed distribution metadata
```

A directory containing Python code is not automatically an installed distribution. Conversely, the presence of distribution metadata is not proof that its modules import successfully. A local file with the same name as a library can even take precedence in an import search. These facts help you understand why package inspection and program execution are distinct checks.

### 2.3 Direct and transitive dependencies

A **direct dependency** is a requirement your project explicitly declares. A **transitive dependency** is needed through one or more of those direct dependencies. A dependency can also be conditional, for example required only on a specific operating system or for an optional feature.

```text
ILLUSTRATIVE dependency graph

 Project ReportDemo
      | requires A >=1,<3          | requires B >=1
      v                           v
 Distribution A 2.0          Distribution B 1.1
      | requires C >=1,<2          | requires D >=3
      v                           v
 Distribution C 1.5          Distribution D 3.2
```

The arrows mean "requires", not that one component executes before another. A and B are direct requirements; C and D are transitive for this project. The chosen version numbers are hypothetical. They would be resolved against real package metadata and artifact availability in an actual workflow.

If the project also explicitly declares C, C becomes a direct dependency as well as being required transitively through A. A package may be used by several parents in the graph. Choosing its version must satisfy all applicable requirements, not merely the first dependency encountered.

### 2.4 Declared requirement versus installed state

A declaration describes what a project requests or permits. An installed environment describes what is presently available to a particular interpreter. These two states can differ.

Consider a project declaration written as an illustrative `pyproject.toml` excerpt:

```toml
[project]
name = "report-demo"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "lesson07-a>=1,<3",
    "lesson07-b>=1",
]
```

This is a reading example, not a file to create or synchronize in the guided activity. The dependency identifiers are synthetic. The strings describe acceptable releases; they do not install anything by themselves. The version of `report-demo` is the project's own release, whereas `requires-python` restricts compatible Python versions. Neither is a dependency lock.

| Evidence | What it can establish | What it cannot establish alone |
|---|---|---|
| Project declaration | The intended requirements and constraints recorded in that file | Which packages are presently installed |
| Package inventory | Distribution names and versions visible to an inspection tool | Whether the project declares, uses or trusts all of them |
| Resolver result | A selected set of candidates for the given inputs and resolution conditions | Whether the installation actually completed |
| Lockfile | Recorded resolution and related information according to the tool's format | Guaranteed portability, security or successful runtime behavior |
| Program test | Behavior of a tested scenario on an identified environment | Correctness of every possible execution |

Lesson 08 develops this distinction into a reproducibility workflow. For now, remember that `pip list` is an inventory, not a complete dependency declaration or portable lockfile.

### 2.5 Reading simple version constraints

Python packaging has rules for comparing versions. For ordinary numeric stable versions, use the following intuition. The complete rules also handle epochs, pre-releases, post-releases, local versions and other forms; do not treat this introductory table as a complete version parser.

| Fictional requirement | Meaning | Example satisfying stable releases |
|---|---|---|
| `A==1.2` | Require a matching version under the packaging version rules | 1.2 |
| `A>=1.0` | Version at least 1.0 | 1.0, 1.5, 2.0 |
| `A<2` | Version below the upper boundary 2 | 1.0, 1.9 |
| `A>=1,<2` | Both lower and upper constraints must hold | 1.0, 1.5, 1.9 |
| `A!=1.4` | Exclude the specified version | 1.3, 1.5 |

A comma joins constraints as a logical AND. A candidate for `>=1,<2` must be at least 1 and below 2 simultaneously. Do not read it as "at least 1 or below 2". Exact version constraints reduce one source of variability but do not alone guarantee the same artifacts, transitive dependencies, interpreter or behavior.

**Compatibility is more than a number.** A distribution can state `Requires-Python` restrictions; dependency requirements may include conditions called *environment markers*. For example, a hypothetical requirement can apply only when `sys_platform == 'win32'`. A release may also lack a wheel compatible with the actual runtime. Consequently, a numerically eligible version may be unusable on your platform.

### 2.6 Worked example: a solvable graph

Suppose A and B are fixed synthetic distributions with the following requirements and C has these available stable candidates: 1.0, 1.5, 1.8 and 2.0. Assume all candidates meet Python and platform conditions, no additional dependencies apply, and all artifacts are available from an approved source in this paper example.

- A requires C `>=1,<2`.
- B requires C `>=1.5`.

| C candidate | A permits it? | B permits it? | Satisfies both? |
|---|---|---|---|
| 1.0 | Yes | No | No |
| 1.5 | Yes | Yes | Yes |
| 1.8 | Yes | Yes | Yes |
| 2.0 | No | Yes | No |

The intersection is the interval from 1.5 inclusive to 2 exclusive; the supplied available candidates satisfying it are 1.5 and 1.8. There are two valid possibilities. An actual resolver's choice depends on its strategy, existing installation or lock state, configuration and other requirements. Do not assume all tools always choose exactly the same result.

### 2.7 Worked example: an unsatisfiable graph

Now use the exact conflict specified for this lesson:

```text
            Project requires both A and B
                 /                   \
                v                     v
                A                     B
                |                     |
       C >=1 and C <2             C >=2
                \                     /
                 v                   v
                   One installed C
                   No shared version
```

For A, C must be less than 2. For B, C must be at least 2. The intersection is empty. Even if millions of versions existed, no ordinary single version could satisfy these two simultaneous constraints.

| Candidate | A: >=1,<2 | B: >=2 | Joint result |
|---|---|---|---|
| 1.5 | Yes | No | Rejected |
| 1.9 | Yes | No | Rejected |
| 2.0 | No | Yes | Rejected |
| 2.5 | No | Yes | Rejected |

Do not force C 2.0 and hope that A works. Do not weaken the environment's protections. Investigate whether another release of A or B has compatible declared constraints, whether one is unnecessary, or whether A and B belong to separate applications that can run in separate environments. Separate environments do not solve the problem if a single application must import both incompatible libraries in the same normal runtime.

### 2.8 Awareness exercise: reason before using tools

A future analytics project requires two fictional components. X requires Y `>=2,<4`, while Z requires Y `>=3,<5`. Available Y releases are 2.5, 3.0, 3.7 and 4.2. First derive the intersection yourself. Then compare: 3.0 and 3.7 satisfy both, subject to the assumptions of this paper exercise. If Z instead requires Y `>=4`, the intersection becomes empty.

This exercise is about constraint reasoning. It is not an instruction to install X, Y or Z.

## 3. Internal working mechanisms: indexes, artifacts, resolution and installation

### 3.1 Separate the engineering responsibilities

A Python package installation may involve several distinct mechanisms. A single tool can implement multiple responsibilities, but understanding the boundaries makes troubleshooting easier.

| Component | Responsibility |
|---|---|
| Python interpreter | Executes programs and imports modules using its runtime configuration |
| Environment manager | Creates/selects environments and may manage interpreter versions |
| Package installer | Places distribution contents and metadata into a target environment |
| Dependency resolver | Determines a compatible set of distribution candidates from requirements and constraints |
| Package index | Makes distribution information and artifact locations discoverable |
| Build backend | Produces a distributable artifact from a source project when needed; may execute code |
| Project manager | Coordinates project declarations, resolution, lock state and environment synchronization |
| OS package manager | Manages OS-level software according to the distribution/platform's rules |

These roles are not universal separate executables. For example, pip includes resolution and installation responsibilities. uv provides multiple interfaces, including environment and project management. Python's `venv` creates a virtual environment; it is not a complete dependency resolver or general package manager.

### 3.2 Package index, distribution artifact and local environment

PyPI (Python Package Index) is a widely used public repository for Python distributions. Organizations may use an approved repository or artifact mirror instead. A repository provides package metadata and access to files; it is not your local `site-packages` directory. Recognized hosting does not guarantee that every listed distribution is safe, compatible or appropriate.

```text
Conceptual dependency acquisition and installation

 Project requirements + target Python/platform + allowed configuration
                              |
                              v
                        resolver logic
                         /         \
                        v           v
              approved index     already installed state
              or approved files  / cached information
                         \         /
                          v       v
                   candidate selection
                              |
                 +------------+-------------+
                 |                          |
          compatible wheel          source distribution
                 |                          |
                 |                    build wheel (if supported)
                 |                          |
                 +------------+-------------+
                              v
                        installer logic
                              |
                              v
            target environment's libraries and metadata
                              |
                              v
            inspect dependencies, then verify program behavior
```

This is a conceptual pipeline; real tools can interleave metadata retrieval, resolution and build preparation, use caches and installed candidates, or follow different strategies. A build can execute before final candidate selection when metadata is needed. Network access is not required when all needed inputs are already available through authorized local sources.

### 3.3 Wheel and source distribution

| Aspect | Wheel (`.whl`) | Source distribution (commonly `.tar.gz`) |
|---|---|---|
| Nature | Built distribution format designed for installation | Source release intended to be built into an installable distribution |
| Usual work during installation | Install the compatible artifact's files and metadata, generate applicable entry points | Obtain build requirements, prepare metadata/build a wheel as needed, then install |
| Compatibility | Tags express supported Python/ABI/platform combinations | Build support and the underlying source's compatibility determine usable artifacts |
| Resources | Often avoids local compilation, but may be large | May need compilers, libraries, build tools, time and disk space |
| Security | Can contain executable code or native binaries; not automatically safe | Build steps may execute project or build-backend code, in addition to risks of later execution |

ABI means application binary interface: a compatibility boundary affecting compiled components. You only need the awareness-level concept here, not the underlying machine-code calling conventions. Pure-Python distributions often offer broadly compatible wheels, but not every wheel or source release supports every interpreter or platform.

Consider two fictional filenames:

```text
lesson07_tools-1.0-py3-none-any.whl
lesson07_tools-1.0.tar.gz
```

In the first, `py3`, `none`, and `any` are wheel compatibility tags suggesting a broadly usable Python 3 wheel without a platform-specific ABI requirement. The distribution can still impose a `Requires-Python` restriction or have dependencies with their own restrictions. The second is a source distribution; it is not necessarily ready to copy directly into the environment. Neither filename proves provenance or safety. Native GPU and numerical-library wheels are covered in later specialization work, not installed here.

### 3.4 What dependency resolution does

A resolver solves a constrained candidate-selection problem. It may consider:

1. Requested package names, direct requirements and version constraints.
2. Candidate releases visible through the allowed sources and relevant local state.
3. Each candidate's own dependency metadata, including conditions and compatible Python versions.
4. Relevant platform, artifact compatibility, configured policies and applicable extras.
5. Interactions between the chosen candidates and the rest of the dependency graph.

A simplified reasoning trace for the earlier solvable example is:

```text
Requested: A and B
Candidate C = 2.0 -> violates A -> reject
Candidate C = 1.8 -> satisfies A and B -> valid under given assumptions
```

This trace is an illustration, not an actual resolver log or a claim about its order of selection. pip can backtrack: if a later dependency invalidates earlier choices, it may reconsider candidate releases. Other tools can use different search techniques. Backtracking is not inherently a failure; it is a mechanism for finding a consistent selection. A resolution failure does not automatically establish an Internet problem or a broken Python installation.

A candidate satisfying all declared constraints does not prove that every library behaves correctly. Metadata can be incomplete or inaccurate; an external shared library may be missing, or two packages can have behavioral incompatibilities not described in their requirements. Testing remains necessary.

### 3.5 What installation changes

A normal modern installation may create importable files, `.dist-info` metadata, generated console commands, and other distribution resources. The precise location and layout depend on the installation scheme, interpreter, OS, tool and package type.

Illustrative POSIX layout:

```text
lesson07-practice/
├── hello_inventory.py
└── .venv/
    ├── pyvenv.cfg
    ├── bin/
    │   ├── python
    │   └── pip                 # may exist, depending on setup
    └── lib/pythonX.Y/site-packages/
        ├── pip/                # if pip is installed
        ├── pip-VERSION.dist-info/
        └── ...                 # other installed resources, if any
```

Illustrative Windows layout:

```text
lesson07-practice/
├── hello_inventory.py
└── .venv/
    ├── pyvenv.cfg
    ├── Scripts/
    │   ├── python.exe
    │   └── pip.exe             # may exist
    └── Lib/site-packages/
        ├── pip/
        └── pip-VERSION.dist-info/
```

`X.Y` and `VERSION` are explanatory placeholders in a directory diagram, not paths to type. Do not alter generated metadata or files manually to make a dependency check appear successful. This can misrepresent the environment and cause future failures. Use approved package tooling and reconstruct the environment when necessary.

Modern installed metadata includes declared requirements. Inspection tools can use this data without deliberately importing each distribution's application code, although starting Python itself can execute startup hooks in an untrusted environment. Use only a newly created or otherwise trusted environment. The installer may write outside the expected package directory if you intentionally configure other installation targets; the guided activity does not use such configurations.

### 3.6 Inspection versus resolution versus installation

| Operation | Typical effect | Example |
|---|---|---|
| Inspect | Read metadata from the selected environment | `python -m pip list` |
| Check | Evaluate installed distribution requirements | `python -m pip check` |
| Resolve | Compute a candidate selection; may fetch information or prepare builds | A requested installation's dependency-resolution phase |
| Install | Change environment files and metadata | A deliberately authorized package installation |
| Synchronize | Adjust an environment toward selected declared/locked state, possibly removing extras | `uv sync` in a managed project |
| Verify behavior | Execute a known program and check its output | Run the supplied standard-library fixture |

Do not assume a tool is read-only just because its command name contains `run`, `lock`, or `dry-run`. For example, resolving without installing may still access the network or invoke metadata/build mechanisms. Use the inspection commands specified in this lesson, not arbitrary commands found online.

## 4. pip and uv: responsibilities, workflows and boundaries

### 4.1 What is pip?

`pip` is a Python package installation tool. It can discover and select distribution candidates, resolve dependencies for requested operations, obtain artifacts, install or uninstall distributions, and inspect installed package state. It is not the Python interpreter, an operating-system package manager or a complete workstation security system.

The normal Python installation may include pip or provide a supported way to obtain it. A virtual environment commonly includes pip through the `venv` bootstrapping process, but installation choices and platform distribution policies vary. The absence of pip does not prove that Python is absent or cannot run programs.

### 4.2 Why `python -m pip` matters

A shell may locate a command named `pip` from a different environment than the Python executable you intend to use. The `-m` option tells the selected Python interpreter to locate and execute a named module/package as a script. With a verified, normal venv and no import-path interference, this ties pip execution to that interpreter's runtime context. It does not grant safety to a malicious module named `pip`, and unusual installation configuration can still affect the target of a mutating operation.

```text
Potential mismatch (ILLUSTRATIVE)

 shell command "python" ---> Project A interpreter
 shell command "pip" ------> Project B pip launcher

 Explicit invocation

 Project A's .venv Python -- -m pip --> pip in A's runtime context
```

Even `python -m pip` can be wrong if the command `python` itself resolves to an unintended interpreter. Therefore, use the verified direct environment executable in this lesson, or verify the activated terminal first. Check the interpreter path, prefixes and pip location together. Do not compare version numbers alone.

### 4.3 What does `pip list` tell you?

It reports installed distributions visible to pip's environment inspection, normally showing names and versions. It is not a list of all standard-library modules or all possible import names. A dependency-free project can still show pip and other environment bootstrapping distributions. "Dependency-free" here means the supplied project has no third-party runtime requirements, not that its environment must contain zero distribution records.

`pip list` has options for additional queries. In particular, options such as `--outdated` can contact configured indexes. The plain listing used here does not request remote version comparisons. The guide also disables pip's version check and sets a temporary no-index policy for the inspection exercise. Neither option is a security sandbox.

### 4.4 What does `pip check` tell you?

`pip check` inspects declared requirements of installed distributions and reports missing or incompatible dependencies. In ordinary use, a successful check exits with status 0; a broken requirement produces a nonzero status. An invocation failure (for example, missing pip) is not the same as a detected dependency conflict, so examine the diagnostic and status together.

Expected healthy result, illustrative wording:

```text
No broken requirements found.
```

Expected status: `0` for the ordinary successful check.

Synthetic failure report (not actual output from your environment):

```text
lesson07-b 1.0 requires lesson07-c>=2, but C is installed at 1.5.
```

This indicates an unsatisfied declared requirement in the fictional environment. The exact error wording depends on tool version. The safe next action is to identify the environment, inspect requirements, and reason about compatible candidates before changing anything.

`pip check` does **not** install or repair packages, scan for all known vulnerabilities, establish package authenticity, check every binary or GPU runtime dependency, prove all imports work, validate an entire project declaration, or verify program correctness. An environment with no third-party runtime requirements can pass the check even if the actual application output is wrong. A project may have a missing direct requirement not represented by any installed distribution's dependency metadata, and `pip check` may not detect that omission.

### 4.5 What is uv?

`uv` is a Python package and project-management tool developed by Astral. Its interfaces include operations for package installation and resolution, Python version management, virtual environment creation, project dependency declarations, lockfiles, synchronization, and running commands in managed project environments. It is a separate executable/tool implementation; it does not require invoking pip to perform its pip-style operations.

Two families of workflows are particularly important:

```text
uv
├── pip-style interface (environment-oriented)
│   ├── uv pip list     inspect an environment
│   ├── uv pip check    inspect dependency consistency
│   └── uv pip install  modify a selected environment
└── project interface (declaration-oriented)
    ├── uv add          change project requirements (normally lock and sync)
    ├── uv lock         resolve and write/update lock information
    ├── uv sync         bring project environment toward selected lock state
    └── uv run          normally ensures project state is ready before running
```

This diagram is a conceptual capability map, not a sequence of commands to execute. The mutating commands are deferred to a later lesson. Options and defaults can vary between installed releases, so check the installed tool and documentation appropriate to it.

The `uv pip` interface is designed to support common pip-style operations, but it is not an exact implementation of every pip option or behavior. Tool-specific target discovery, resolver decisions, configuration and output can differ. Never replace the words `python -m pip` mechanically with `uv pip` in an arbitrary command.

### 4.6 Environment-oriented workflow versus project-oriented workflow

In a basic pip-based learning project, you may create an environment with `venv`, inspect it using interpreter-bound pip, and later manage a dependency declaration and installation separately. pip also supports modern declaration/locking-related operations in applicable versions, but an individual `pip install` does not automatically establish an entire uv-style managed project workflow.

In a uv-managed project, declarations such as `pyproject.toml`, uv's resolution record (`uv.lock`) and the selected project environment are coordinated through project commands. A synchronization can remove packages that are not selected in the target state by default. A normal project run can perform preparatory locking or synchronization before executing your program. Depending on settings and availability, uv can also obtain Python interpreters automatically. This is useful automation when deliberately authorized, not a reason to assume every uv command is read-only.

```text
Environment-oriented inspection:
    verified .venv Python --> pip list / pip check --> report

Project-oriented management (awareness only):
    pyproject.toml --> resolver --> uv.lock --> synchronization --> project .venv
                                           |                      |
                                           +------ verification --+
```

Use separate disposable projects for learning these workflows. Do not manually install packages with pip into a uv-managed project and then assume the lock reflects those changes. The next synchronization may remove unrecorded packages or restore selected versions. Likewise, do not use uv project commands inside an unrelated or shared project just to inspect the tool.

### 4.7 Comparison of tools

| Capability | `venv` | pip | uv |
|---|---|---|---|
| Create virtual environments | Yes, from an installed Python | Not its primary responsibility | Yes, via environment/project commands |
| Obtain Python interpreters | No general interpreter download manager | No general interpreter download manager | Supported through Python management commands/settings |
| Install Python distributions | May bootstrap pip, not a general installer | Yes | Yes |
| Resolve requested dependencies | Not its role | Yes | Yes |
| Inspect installed distributions | Not its role | Yes | Yes, through `uv pip` inspection |
| Manage uv project declarations and uv lock state | No | Not the uv project workflow | Yes |
| Enforce a complete security sandbox | No | No | No |

Other tools can provide overlapping capabilities. For example, Conda can manage environments and non-Python dependencies through its ecosystem; Linux distribution package managers manage OS-distributed software. These are awareness-level comparisons only. Do not install another manager or combine ecosystems for this introductory activity. Neither pip nor uv is universally the best choice for every project: team standards, compatibility, security policy, reproducibility requirements and operating context matter.

### 4.8 How to choose an appropriate workflow

Use the following decision process:

1. Identify the project's current environment and dependency management convention.
2. If the project already uses an approved tool and its declared/locked workflow, follow that workflow rather than introducing another tool.
3. For this lesson, use Python's built-in `venv` and existing pip for the core inspection.
4. If uv is already available and approved, inspect its version and help. Optionally inspect the same trusted environment with an explicit target and offline controls; do not synchronize it.
5. If the tool is unavailable, record the capability as pending and study the role comparison. Do not install uv to satisfy a conceptual objective.
6. Reserve actual dependency declaration and reconstruction operations for Lesson 08 and later practical work.

The engineering goal is to understand which state is being managed, who owns it, and how the result is verified. The tool name is secondary to those facts.

## 5. Package provenance, compatibility and practical safety

### 5.1 Supply-chain trust boundary

Software that a project imports may execute with the same rights as its Python process. A package can also provide startup hooks, executable entry points or compiled code. A source build can run code before the final package is installed. An isolated dependency directory is not an isolated operating-system identity, network or filesystem permission boundary.

```text
Authorized developer account
        |
        +-- editor and shell
        +-- project Python process
        |       +-- local project code
        |       +-- installed external code
        |       +-- access allowed by OS permissions
        +-- files and other resources permitted to that account

 .venv is an environment boundary, NOT a security sandbox.
```

Use trusted tools and sources, and minimize the number of dependencies. A familiar package repository, attractive project page, high download count or publisher name is not sufficient to establish trust. The same risk applies to dependency packages selected transitively.

### 5.2 Before authorizing a package installation

Use this checklist as a reasoning exercise; no real package installation is required in this lesson.

| Question | Required reasoning |
|---|---|
| Is this package necessary? | Identify the problem and whether the standard library or an existing approved dependency suffices. |
| Is its identity correct? | Verify the exact distribution identifier against the project's official documentation and trusted repository metadata. Do not infer the name from a random import or search result. |
| Is the source approved? | Use the repository or artifact location approved for the environment; do not add unknown indexes or bypass TLS. |
| Is the maintainer/provenance plausible? | Review project ownership, release history, documented source, integrity/provenance information where available, and relevant security advisories. |
| Is the release compatible? | Check Python requirements, platform/architecture support, wheel availability and declared dependencies. |
| What will change? | Verify the target interpreter and environment. Identify potential downloads, build work, dependency changes, caches and disk usage. |
| Is there permission? | Use an authorized disposable or project-owned environment, without unnecessary admin/root privileges. |
| What evidence is required? | Record the intended release, source, applicable integrity checks, actual installed state, dependency check and behavior test. |
| What if something looks wrong? | Stop, preserve redacted diagnostics, ask the environment owner; do not force installation. |

Software integrity and authenticity are distinct. A hash comparison can show that an artifact matches an expected byte sequence, provided the expected digest was obtained through a trusted process. It cannot independently prove that the expected artifact contains no malicious code or vulnerable components. Provenance describes the origin and production history of an artifact; it is another evidence input, not a universal guarantee.

### 5.3 Common package acquisition risks

| Risk | Beginner-level explanation | Safe response |
|---|---|---|
| Typosquatting | An attacker publishes a misleadingly similar distribution name | Verify the exact identity before downloading or installing |
| Dependency confusion | A distribution selected from an unintended repository may masquerade as an internal dependency | Follow the approved index policy; do not add arbitrary fallback indexes |
| Compromised release | A genuine project's account or release process may be abused | Review version-specific provenance, advisories and approved release policy |
| Vulnerable dependency | A package contains a known or unknown weakness | Use approved security review and update processes; don't treat a passing dependency check as a vulnerability scan |
| Untrusted build | Preparing metadata or building from source may execute code | Do not build unfamiliar software in a personal or organizational workstation |
| Wrong environment | Installation changes a different interpreter's environment | Verify executable, prefixes and package-tool association before any change |
| Leaked credentials | URLs or configuration can embed access tokens or internal names | Do not display full configuration or environment dumps; redact diagnostics |

The details of private index routing, trusted publishing, artifact signing, security scanning and enterprise policy automation belong to later engineering/security modules. Here the responsibility is to recognize the risk and stop before making unauthorized changes.

### 5.4 System-managed Python protection

Some Python installations are marked as externally managed, indicating that another system (often an OS package manager) owns their default package environment. Modern installers may refuse operations outside a virtual environment in these cases. This is a protection against conflicting package ownership, not evidence that the OS interpreter is broken.

If you receive an externally managed environment error, inspect the actual interpreter and create or use an authorized project virtual environment. If `venv` support is missing, consult the environment owner and the distribution's approved installation procedure from Lesson 04. Do not override the externally-managed protection, remove marker files, use `sudo pip`, change file permissions broadly, or replace the OS interpreter to make an exercise succeed.

### 5.5 Safe exercise constraints

The mandatory activity is designed to require only an approved Python interpreter with `venv` and pip support, an authorized directory, and a shell. It uses a newly created venv with no third-party application dependency. No package index connection, package search, paid service, GPU, administrative access or installer download is required.

An existing uv tool is optional. It may use caches and read local configuration, so the optional inspection explicitly selects the verified environment, disables network access and Python downloads, and uses a temporary cache. Check help for support in the installed uv version. Do not run optional inspection in a shared or untrusted environment. If your organization requires specific configuration, follow its policy or mark the optional activity pending instead of bypassing it.

Do not share raw package inventories from an employer's workstation. They may reveal internal package identifiers, paths, versions and tooling choices. Redact personal paths, private distribution names, index URLs and any credentials before sharing evidence. For this lesson the new synthetic workspace minimizes these risks.

## 6. Tools, commands and platform-specific procedures

### 6.1 Select the applicable shell and interpreter

These examples use PowerShell on Windows and Bash or zsh on Linux/macOS. Command Prompt syntax is given separately for common read-only operations. Do not paste PowerShell invocation syntax into Bash or vice versa. If using WSL, follow the Linux commands inside the WSL environment; do not point a Linux command at a Windows virtual environment.

Use the approved Python selected in Lessons 04–06. On Windows, `py` can refer to different launcher/manager implementations and may trigger runtime acquisition when the necessary runtime is absent. For an offline activity, prefer a verified full path to an installed runtime rather than blindly invoking a launcher. On Unix-like systems, `python3` is common but must be verified. Do not assume that the shell's default Python is the same as the selected VS Code interpreter.

All `.venv` commands below assume the shell's current directory is the fresh authorized project root and the environment has already been created successfully. Inspect the root first. If a path or command is unavailable, stop and diagnose rather than substituting an unrelated interpreter.

### 6.2 Verify the environment before inspecting packages

**PowerShell:**

```powershell
Get-Location
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

**Bash/zsh:**

```bash
pwd
./.venv/bin/python --version
./.venv/bin/python -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

**Windows Command Prompt (cmd.exe):**

```bat
cd
.venv\Scripts\python.exe --version
.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
```

| Syntax | Explanation |
|---|---|
| `Get-Location`, `pwd`, `cd` without an argument in cmd.exe | Report the current directory in the stated shell; `cd` without an argument in Bash is different and must not be used for this purpose there. |
| `&` in PowerShell | Invocation operator used to execute the specified program/path. It is not part of the Python command. |
| `./.venv/bin/python` | Relative POSIX path to the environment interpreter under the current project root. |
| `--version` | Reports Python's version; it does not identify all environment state. |
| `-c` | Runs the following supplied Python statements as a short command. |
| `sys.executable` | Python's reported executable path; inspect it before proceeding. |
| `sys.prefix != sys.base_prefix` | Expected to evaluate to `True` for the ordinary venv created in the exercise. |

Expected: the runtime reports the intended environment path and a true prefix distinction. A venv executable can be a link to base Python on some platforms; its reported invocation path and prefix matter. Do not replace the venv path with the fully resolved symlink target because that may select the base environment instead. This check does not establish that all package imports work or that the environment is trusted.

### 6.3 Inspect pip association, installed distributions and requirements

Before the following blocks, use a fresh disposable terminal with no unknown Python/pip configuration. Do not paste a complete environment dump. For the guided activity, the temporary environment variables prevent pip index use and its own version check. They are limited to this terminal and its child processes; closing the terminal restores the prior external context. These controls are not universal network restrictions and do not make untrusted code safe. If organizational policy prevents changing even temporary shell variables, use approved equivalent controls or mark the practical check pending.

**PowerShell:**

```powershell
$env:PIP_NO_INDEX = "1"
$env:PIP_DISABLE_PIP_VERSION_CHECK = "1"
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip list
& .\.venv\Scripts\python.exe -m pip check
$LASTEXITCODE
```

**Bash/zsh:**

```bash
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
./.venv/bin/python -m pip --version
./.venv/bin/python -m pip list
./.venv/bin/python -m pip check
echo $?
```

**Windows Command Prompt:**

```bat
set "PIP_NO_INDEX=1"
set "PIP_DISABLE_PIP_VERSION_CHECK=1"
.venv\Scripts\python.exe -m pip --version
.venv\Scripts\python.exe -m pip list
.venv\Scripts\python.exe -m pip check
echo %ERRORLEVEL%
```

Run commands one at a time and inspect the result before continuing. Capture the status immediately after the `pip check` command. In PowerShell `$LASTEXITCODE` records the exit code of a native executable; in Bash/zsh `$?` reports the status of the most recent command or pipeline; in an interactive cmd.exe session `%ERRORLEVEL%` normally expands to the prior command's error level, assuming it has not been shadowed by a user-defined variable. Do not wrap these examples into a compound shell expression that changes when variables are expanded. The commands inspect environment metadata; they are not installation, update or repair commands.

| Command element | Purpose and expected result |
|---|---|
| `PIP_NO_INDEX=1` | Asks pip not to use package indexes in this shell context. The activity does not request any installation. |
| `PIP_DISABLE_PIP_VERSION_CHECK=1` | Disables the pip version-check behavior for this process context. |
| `-m pip --version` | Reports pip version, location and Python version information, allowing target association to be inspected. |
| `-m pip list` | Lists installed distribution metadata; a fresh environment may show pip and other bootstrap tools. |
| `-m pip check` | Checks for missing or incompatible declared requirements of installed distributions. |
| Immediate exit capture | Distinguishes normal success, reported inconsistency or invocation failure when interpreted with the diagnostic. |

Alternative explicit command-line control if the environment variable is unavailable and the installed pip supports it: `python -m pip --disable-pip-version-check list`, with `python` replaced by the verified venv executable. Do not use `--outdated` or request online version comparisons for this activity.

Expected inventory example (ILLUSTRATIVE; actual versions vary):

```text
Package    Version
---------- -------
pip        X.Y
```

`X.Y` is a placeholder in expected evidence, not an observed release. Additional distributions can exist. If the environment is intended to be fresh and contains unexplained packages, check the selected runtime, environment settings, base exposure, and authorized bootstrap tools rather than deleting them.

Expected dependency check: no broken requirements reported, status 0. If pip cannot be invoked, capture that failure as a tool-availability issue, not a successful dependency check.

### 6.4 Optional detailed inspection of an existing distribution

If the previous inventory confirms that pip itself is installed, inspect its distribution metadata. This is optional and read-only in the trusted environment.

PowerShell:

```powershell
& .\.venv\Scripts\python.exe -m pip show pip
```

Bash/zsh:

```bash
./.venv/bin/python -m pip show pip
```

Command Prompt:

```bat
.venv\Scripts\python.exe -m pip show pip
```

`show` accepts a distribution name. The second `pip` here is the name of the installed distribution being inspected. The first `pip` is the Python module being executed as the inspection tool. Expected fields may include name, version, location and dependency information. Their presence or absence varies. Check that the installation location is consistent with the expected venv. Do not copy unrelated metadata or private URLs into shareable notes.

### 6.5 Understand installation syntax without running it

The roadmap introduces a package installation form for awareness:

```text
python -m pip install <approved-distribution>
```

**Explanatory notation only. Do not run this line.** The text in angle brackets is a placeholder for an exact approved distribution identifier, not shell syntax. Shells may interpret angle brackets as redirection. A genuine authorized operation would use a verified venv interpreter, the precise approved requirement, the organization's source policy, and applicable integrity/compatibility checks. It could download packages, execute build steps, install new distributions or change existing versions.

Example reading exercise (not a runnable command): a requirement string such as `lesson07-a>=1,<3` requests a version within a range. In real shell commands such strings normally need appropriate quoting so comparison operators are not interpreted as redirection. Never use these fictional names as installation targets. The optional hands-on installation described in Section 7.7 requires separate approval and known artifacts; the guided core needs none.

### 6.6 Inspect an existing approved uv installation

First determine whether uv is available in your environment. This discovers a command, not proof of its publisher or integrity. Verify that it points to the approved installation before executing it.

| Shell | Discovery command |
|---|---|
| PowerShell | `Get-Command uv -All` |
| Bash/zsh | `command -v uv` |
| Command Prompt | `where uv` |

A missing result is an availability limitation, not a reason to install uv or change global PATH. `where uv` lists matching files and is not a full statement of all possible shell resolution mechanisms. If PowerShell finds a function, alias or unexpected application, investigate before running it.

If an approved uv executable is confirmed, inspect:

```text
uv --version
uv help
uv pip list --help
uv pip check --help
```

These are ordinary inspection/help commands for the installed tool. They do not request a project synchronization or third-party installation. Read the actual version and help. Do not assume availability of a feature merely because it appears in this lesson. In the guide below, the optional explicit-target inspection uses flags supported by many recent releases; if your tool does not list the required flags, mark the activity pending. Do not upgrade it just for this lesson.

### 6.7 Optional uv package inspection with explicit target

This optional comparison uses the same clean pip-inspected venv, not a uv-managed project. It does not initialize a uv project or invoke package installation. Begin in a fresh shell, with a known approved tool and no unexpected `UV_*` environment settings. If the machine is centrally configured, do not disable mandatory organization settings; skip this optional comparison. Verify the venv target again and inspect help before proceeding.

**Bash/zsh:**

```bash
uv pip list --offline --no-python-downloads --no-config --no-cache --python ./.venv/bin/python
uv pip check --offline --no-python-downloads --no-config --no-cache --python ./.venv/bin/python
echo $?
```

**PowerShell:**

```powershell
uv pip list --offline --no-python-downloads --no-config --no-cache --python .\.venv\Scripts\python.exe
uv pip check --offline --no-python-downloads --no-config --no-cache --python .\.venv\Scripts\python.exe
$LASTEXITCODE
```

**Command Prompt:**

```bat
uv pip list --offline --no-python-downloads --no-config --no-cache --python .venv\Scripts\python.exe
uv pip check --offline --no-python-downloads --no-config --no-cache --python .venv\Scripts\python.exe
echo %ERRORLEVEL%
```

| Option | Purpose and limitation |
|---|---|
| `pip list` / `pip check` | uv's own environment inspection interfaces; do not assume identical output or diagnostics to pip. |
| `--python` | Explicitly identifies the intended interpreter rather than relying on environment discovery. Verify the path exists and points to the venv. |
| `--offline` | Disables uv network access for the operation. It does not change the OS's network permission model. |
| `--no-python-downloads` | Prevents automatic acquisition of Python runtimes. |
| `--no-config` | Avoids discovering uv persistent configuration files for this isolated personal demo; not a way to bypass required policy, and not a guarantee that all environment variables are ignored. |
| `--no-cache` | Uses a temporary cache rather than the normal persistent cache. Temporary files and ordinary process activity may still occur. |

Expected: the list reflects the distributions visible to uv in the supplied environment, and a healthy check succeeds. Exact display and supported checks can differ from pip. Capture the status immediately. If the command fails because a flag is unsupported, the interpreter is unavailable or configuration is unexpected, do not retry by removing safety flags or specifying `--system`. Stop and mark optional inspection pending. This is not a project synchronization or proof that all pip/uv workflows produce identical dependency resolutions.

### 6.8 Commands intentionally not executed in this lesson

| Operation | Why deferred or avoided |
|---|---|
| pip installation, uninstallation and upgrades | Not required to learn inspection; can alter dependencies and execute code |
| `uv add`, `uv lock`, `uv sync`, `uv run` in a project | Can change project or environment state, use network resources, or obtain Python; covered later |
| `uv pip install`, `uv pip sync` | Mutating environment operations, not inspection |
| Force installation, externally-managed overrides or administrator/root execution | Bypass safety or ownership boundaries and may damage system or project software |
| Arbitrary alternate indexes or disabling TLS checks | Introduces unapproved source and identity risks |
| Copying site-packages or editing metadata manually | Produces an unreliable environment state and can falsify evidence |

Recognizing these command names is not authorization to run them. Use only the appropriate guided operations.

## 7. Guided practical activity — inspect a minimal Python package environment

### 7.1 Goal, prerequisites and resource contract

Goal: create or use a newly created dependency-free practice environment, identify its actual Python and pip, inspect installed distributions, check declared dependency consistency, compare the inspection with a supplied program's behavior, and reason about a dependency conflict on paper.

Required: an authorized computer, a supported approved Python with `venv` and pip support, a file manager or trusted editor, a terminal, and space for one small venv. Optional: an approved installed uv. No third-party packages, Internet connection, paid accounts, GPU, public repository or administrator access are required. If the approved Python or venv support is unavailable, revisit Lesson 04/06 or use the conceptual alternative below. Do not change system settings or install software without permission.

Create a new private folder named `lesson07-practice` in the authorized learning workspace using your file manager. If that name already exists, choose another clearly labeled unused folder. Verify that it is not an existing project or shared location. Do not reuse the integrated Module 18 lab's directory. The practice tree is separate from the curriculum tree and is not a request to add files to that tree.

### 7.2 Step 1 — establish the directory and create a clean environment

Open the new folder using your trusted editor or file manager, and open a terminal there. Verify the current directory using the shell-specific command in Section 6.2. Confirm `.venv` does not exist. Use the same approved installed Python as Lesson 06, identified by its verified path. Do not execute commands that unexpectedly start a download or select a different interpreter.

For Linux/macOS, if `python3` has been verified to identify the approved installed base, the following are suitable:

```bash
command -v python3
python3 --version
python3 -c "import sys; print(sys.executable)"
python3 -m venv .venv
```

On Windows, only if `python` is already verified to resolve to the approved installed interpreter and not an unconfigured launcher or Store alias:

```powershell
Get-Command python -All
python --version
python -c "import sys; print(sys.executable)"
python -m venv .venv
```

In cmd.exe, use `where python` for discovery and the same `python` arguments after verification. If command resolution is ambiguous, use the verified installed executable's full path instead. In PowerShell a quoted full path is invoked using `&`; in Bash or cmd.exe the quoted executable path is followed by the arguments. See Lesson 05 for the explicit-path procedure. Do not copy a placeholder path literally or let a launcher silently acquire software. Use the already verified full installed runtime path when offline behavior is uncertain.

`-m venv` creates the project-local environment; `venv` normally bootstraps pip using bundled components without downloading dependencies, unless packaging support is missing or configuration differs. Do not use upgrade options. If the command fails, stop and record the diagnostic. Do not overwrite an existing `.venv` or download an unknown bootstrap script.

Expected generated structure: a `.venv` directory with its configuration and interpreter. No application dependency is requested. Actual disk usage and bundled distributions vary; record observed information, not fixed assumptions.

### 7.3 Step 2 — verify Python and pip

Run Section 6.2's identity checks using the appropriate shell. Confirm the expected prefix result and project-local environment path. Then run the inspection block in Section 6.3 one command at a time, keeping the temporary variables in this disposable shell only.

Make predictions first:

| Check | Prediction before execution |
|---|---|
| Python executable | Reported path associated with the new `.venv` |
| Virtual environment identity | Prefix comparison is `True` |
| pip version/location | pip reports a location consistent with that `.venv` if installed |
| Installed distributions | Bootstrapping distributions may be listed; no application dependency was requested |
| Dependency check | Expected to succeed in an ordinary healthy fresh environment |

Record actual results in your own private evidence table. Do not copy the predicted table as observations. If an expected value differs, apply Section 9 before moving to optional commands. A successful check in this exercise does not establish arbitrary dependency compatibility.

### 7.4 Step 3 — run a supplied standard-library-only program

Create the following new file using the editor inside the practice root. You are copying a supplied program, not writing independent Python logic. Inspect its contents before execution. Do not paste any other code or data into it.

`hello_inventory.py`:

```python
import json

print(json.dumps({"workspace": "module18", "ready": True}, sort_keys=True))
```

Beginner explanation: `json` is supplied by the standard library; `import` makes its functionality available to the program. The `dumps` function creates a JSON representation of the small supplied data object. `print` writes the result to standard output. `sort_keys=True` requests a consistent key order for this demonstration. JSON uses the literal `true` where Python's supplied value is `True`. The script is intentionally small and dependency-free; no knowledge of implementing serialization, dictionaries or algorithms is required yet.

Expected stdout (not an actual observation):

```json
{"ready": true, "workspace": "module18"}
```

Expected status: `0`; no expected stderr output. Run only the supplied inspected file through the verified venv interpreter.

PowerShell:

```powershell
& .\.venv\Scripts\python.exe hello_inventory.py
$LASTEXITCODE
```

Bash/zsh:

```bash
./.venv/bin/python hello_inventory.py
echo $?
```

Command Prompt:

```bat
.venv\Scripts\python.exe hello_inventory.py
echo %ERRORLEVEL%
```

Capture the immediate exit status. Compare the actual output with the specified contract. A successful `pip check` establishes only the applicable dependency consistency checks, and this supplied program establishes only its tested behavior. Neither result proves the other. Do not attempt to install `json` from a package repository if the standard-library import fails; first inspect the Python identity, local filenames and runtime installation.

The expected exercise tree now is:

```text
lesson07-practice/
├── hello_inventory.py
└── .venv/                 # generated environment, not curriculum/source files
```

Keep learning evidence outside the generated `.venv`. Do not initialize a Git repository here or commit the environment; local version-control skills are covered later. Preserve any notes that contain private raw output separately from the shareable summary.

### 7.5 Step 4 — reason about the synthetic dependency graph

On paper, use only the fictional constraints given below. Do not create a real dependency declaration with these names, search for them, or install them.

| Requirement origin | Constraint on C |
|---|---|
| A | `>=1,<2` |
| B | `>=2` |

Available hypothetical releases of C: 1.0, 1.7, 2.0, 2.5.

1. Mark the candidates that satisfy A.
2. Mark the candidates that satisfy B.
3. Determine the intersection.
4. Explain why downloading additional candidates cannot solve the contradiction between C below 2 and C at least 2 under the same requirements.
5. Propose a safe investigation: check whether a different compatible release of A or B exists, whether both are needed, or whether they belong to truly separate workloads.

Expected reasoning: A accepts 1.0 and 1.7; B accepts 2.0 and 2.5; none satisfy both. These are synthetic conclusions, not an executed resolver result. Keep the paper result labeled ILLUSTRATIVE or SUPPLIED. Do not label the fictional conflict as a problem in your actual venv.

### 7.6 Step 5 — optionally compare uv inspection

If the approved uv executable is present, run the discovery and help commands in Section 6.6. Record the version. If all required inspection options are supported and the environment owner permits the temporary isolation controls, perform Section 6.7 against the verified venv path. Compare the observed inventory and dependency check with pip's observations. Do not expect identical formatting or assume identical semantics across tool versions.

If uv is unavailable, record: `PENDING — uv live inspection unavailable; conceptual roles compared`. This does not prevent completion of the mandatory pip activity. It does not certify that you have practically demonstrated uv. No online installation is needed.

### 7.7 Optional extension — authorized local artifact installation (not core)

This extension is permitted only after explicit authorization, a trusted known distribution artifact, and a separate disposable environment are available. It is not necessary for lesson completion, and it is deliberately not a universal copy-paste installation recipe. The guided core must be completed without changing its dependency state.

Use a locally available approved wheel and all approved required dependency artifacts, verified for the exact target Python/platform. Obtain the expected artifact digests through an authorized process; review provenance, relevant advisories, license and declared dependencies. Ask the environment owner for the applicable installation procedure, including offline source restrictions and required integrity verification. Do not substitute a public package with a similar name or resolve missing artifacts over the network. Do not execute a source build merely because no compatible wheel is available. If the exact artifacts, authorization or verification procedure are missing, leave this optional activity pending.

If performed under those conditions, record the new environment identity, before/after installed inventory, `pip check` result, the actual artifact identity and applicable integrity verification, and a safe supplied behavior test. Observe whether transitive dependencies were selected as expected. Do not infer safety from a successful installation or run unfamiliar code. Keep the environment separate from any uv-managed project and do not copy it into the guided workspace.

### 7.8 Step 6 — record and interpret evidence

Use the following evidence classification consistently with the module roadmap:

- **OBSERVED:** personally executed or inspected in the authorized workspace; include date, tool version, scope and actual result.
- **EXPECTED:** predicted result before execution; not proof of completion.
- **ILLUSTRATIVE:** invented teaching example, including fictional packages and outputs.
- **SUPPLIED:** fixture or scenario provided for reasoning; execution remains unverified until actually performed.
- **PENDING:** practical evidence missing due to tool availability, access, permissions or an unresolved problem.

| Evidence item | Record | Interpretation requirement |
|---|---|---|
| Workspace scope | Approved root, redacted location, date | Why it is separate and authorized |
| Python identity | Version, path, prefix comparison | Why the target is the expected venv |
| pip identity | Version and redacted location | Why it is associated with the selected runtime |
| Inventory | Sanitized distribution names/versions | Difference from project requirements and standard library |
| Dependency check | Actual output and immediate status | What it detects and does not detect |
| Supplied program | Actual output/status | Compare with expected JSON, not just success status |
| Conflict reasoning | Candidate table and intersection | Fictional analysis, not live resolver evidence |
| uv comparison | Version, optional observed inspection or pending | Distinguish live check from conceptual comparison |
| Limitations | Unknowns, missing tools, next safe action | Never declare an unobserved capability complete |

If sharing evidence, redact personal or internal paths, distribution identifiers from private environments, credentials and URLs. A screenshot is optional and should be cropped to the relevant synthetic outputs. Do not provide a full dump of environment variables or pip/uv configuration.

### 7.9 Cleanup and stop conditions

Close the disposable shell to end the temporary pip environment settings. Preserve the learning notes. There is no need to remove the venv immediately; keeping an authorized practice folder for study is acceptable. If you later decide to clean it up, confirm the exact directory, inspect its contents and preserve unique work first. Use an authorized file manager operation only on the known disposable folder after confirmation, not a recursive deletion command copied from the Internet. If the directory contains unrelated files or a shared repository, stop.

If you encounter an unexpected interpreter, unsupported runtime, unknown repository setting, request for credentials, attempted download, security warning, low disk space, permission error, or files outside the intended project, stop and document the minimum relevant evidence. Ask the environment owner for help rather than elevating privileges or weakening policies.

### 7.10 Restricted-device alternative

If no approved Python/pip environment is available, use the tables and supplied fixture text as paper exercises. Draw the installation workflow, label the target interpreter, classify the outputs, solve the fictional dependency graph, and explain what actual checks would be required. Record `PENDING` for environment creation, pip execution and program behavior. This alternative supports conceptual learning but cannot certify practical package inspection. If uv alone is unavailable, the core pip activity can still be completed.

## 8. Engineering applications, best practices and trade-offs

### 8.1 Applications across the AI engineering curriculum

| Future discipline | Why dependency management matters | Foundation established here |
|---|---|---|
| Software engineering | Applications must use known, compatible dependencies | Identify requirements, environment and inspection state |
| Data engineering | Pipeline connectors, file readers and transformation libraries can have interacting versions | Analyze transitive dependencies and target runtime before changing tools |
| Backend engineering | Web servers, clients and database libraries must operate consistently | Separate project environments and verify package association |
| DevOps/SRE | Build and deployment environments need predictable dependency inputs | Distinguish declaration, resolved selection, installed state and behavior evidence |
| Machine learning | Frameworks, numerical libraries and hardware-compatible binaries can have strict requirements | Recognize platform and Python compatibility; no GPU installation here |
| MLOps | Training, evaluation and serving may need different compatible dependency sets | Separate workload environments and preserve version/provenance evidence |
| Generative AI and agent engineering | SDKs, evaluation tools and service clients introduce dependency and supply-chain risk | Minimize dependencies and verify before installing or upgrading |

For example, imagine a later ML training environment that uses a computational framework and a serving environment that needs only a smaller inference client. Installing all dependencies in one environment can increase disk use, attack surface and compatibility conflicts. Separating the workloads where architecture permits is often cleaner. Whether they should share an environment is a system design decision made against functional and operational requirements, not a universal rule. Do not attempt the ML installation in this introductory module.

### 8.2 Trade-offs in tool and dependency selection

| Decision | Potential advantage | Limitation / trade-off | Recommended approach for this lesson |
|---|---|---|---|
| Standard library vs third-party dependency | Fewer added dependencies and acquisition risks | Standard library may not support a specialized task adequately | Use standard library for the supplied simple fixture |
| Flexible ranges vs exact constraints | Ranges allow compatible updates; exact constraints stabilize a chosen release | Ranges can resolve differently over time; exact pins need maintenance and still don't lock everything | Learn constraint meaning and defer locking to Lesson 08 |
| Wheel vs source build | Wheels often avoid local compilation | Wheels may not support the platform; sources can involve build dependencies and risk | No external artifact needed for core |
| pip workflow vs uv project workflow | Existing pip may be simple and broadly familiar; uv coordinates more project state | Different options, policies, compatibility, tooling adoption and synchronization effects | Inspect existing pip; optional uv comparison, no migration |
| Shared vs per-project environment | Shared environment reduces some duplication | Shared packages can introduce conflicts and ownership uncertainty | Use a fresh project-local venv |
| Automatic downloads vs explicit approved acquisition | Automation can reduce setup friction | Can unexpectedly use network, storage and unapproved sources | Disable optional uv downloads and avoid unneeded acquisitions |
| More dependencies vs minimal necessary set | Reuse existing functionality rather than reimplementing it | Adds maintenance, security and compatibility obligations | Install nothing unnecessary |
| Passing metadata checks vs behavior verification | Fast detection of declared inconsistencies | Does not verify actual behavior or security | Combine inspection with known program output |

Do not make speed claims about pip versus uv from an unmeasured anecdote. Actual performance depends on package sources, cache state, dependency graph, build work, hardware, tool version and network. Later benchmarking topics will teach a controlled comparison. No benchmarking is required here.

### 8.3 Practical engineering rules

1. Establish the environment and project owner before any change.
2. Prefer a verified, explicit interpreter path or verified activation.
3. Treat package metadata and program behavior as different forms of evidence.
4. Require exact, approved distribution identity and source, including transitive dependencies.
5. Do not use global package installations to fix a project import.
6. Do not silently mix package-management workflows inside a managed project.
7. Keep dependency sets minimal and document why changes are needed.
8. Preserve uncertainty and distinguish a solvable version constraint from a guaranteed working implementation.
9. Use local, offline, dependency-free activities where they meet learning goals.
10. Revisit the official procedures appropriate to your installed tool version before any actual installation or synchronization.

## 9. Evidence-based troubleshooting

### 9.1 A systematic diagnostic sequence

When something fails, do not start by installing or upgrading packages. Determine which layer failed.

```text
Unexpected package-related result
             |
             v
 Confirm authorization and intended project root
             |
             v
 Confirm interpreter path, version and environment prefixes
             |
             v
 Confirm package tool identity and location
             |
             v
 Inspect distribution inventory and declared requirements
             |
             v
 Compare constraints, platform conditions, configuration and evidence
             |
             v
 Select smallest authorized corrective action, if needed
             |
             v
 Repeat relevant checks and known program test
             |
             v
 Document actual result, remaining uncertainty and next step
```

Stop before a mutation if you cannot explain which environment it affects. A single error message is evidence of a symptom, not necessarily the root cause. Reproduce only a known, safe operation; do not repeat unknown commands or reattempt a download from an unverified source.

### 9.2 Common mistakes, likely causes and safe actions

| Symptom | Possible explanations | Safe first actions | Do not do |
|---|---|---|---|
| `pip` command not found | No launcher, PATH mismatch, pip absent | Identify intended Python; inspect `-m pip --version` using direct venv path | Install a random pip replacement or modify global PATH blindly |
| `No module named pip` | pip missing from selected runtime, incomplete environment or wrong target | Verify prefixes; revisit approved venv support/bootstrap guidance | Download an unknown script or change system Python |
| `pip --version` points elsewhere | Shell resolved another launcher | Use explicit venv executable with `-m pip` | Uninstall all other Python environments |
| Inventory looks unexpectedly large | Wrong environment, base exposure, prior modifications or managed bootstrap tools | Verify root, prefix, `pyvenv.cfg`, metadata | Delete unknown packages or edit metadata by hand |
| `pip check` detects missing/incompatible requirement | Installed metadata describes an unsatisfied dependency | Record the relevant constraints; investigate intended project declaration | Force installation, ignore constraints or claim success |
| Package resolver cannot find a solution | Conflicting requirements, Python/platform restrictions, unavailable artifacts, source policy | Inspect relevant requirements and compatibility; review only authorized sources | Add random indexes, disable TLS or assume all failures are network errors |
| Package installer cannot find matching distribution | Wrong name, unsupported Python, missing wheel/source, offline restrictions, index policy | Verify exact identity and compatibility with approved documentation | Download lookalike packages or bypass policy |
| Externally managed environment | Selected a system-owned runtime for a mutating operation | Select/create authorized venv; follow OS support instructions | Override OS ownership safeguards |
| Source build fails | Missing compiler/build dependencies, incompatible native components, untrusted source | Stop; check whether approved compatible artifact exists; record pending | Install arbitrary compilers or run build commands as administrator |
| Import fails despite installed distribution | Different import name, wrong runtime, local shadowing, missing native dependency, corrupt install | Check program file, runtime, known import mapping and documented requirements | Assume import name is a safe distribution name |
| uv tool missing | Not installed, not on PATH, restricted environment | Record optional capability pending | Install or upgrade uv without permission |
| uv target unexpected | Discovery/configuration differs from intended interpreter | Verify explicit `--python` path and applicable help; stop on unexpected behavior | Use `--system` or remove safety controls to force success |
| uv sync removed unrecorded packages in a later managed project | Synchronization selected only declared/locked requirements | Review declaration, lock and project ownership with responsible person | Repeated manual pip mutations to fight project synchronization |
| Dependency check passes but program fails | Metadata consistency is not program correctness; code or external resource issue | Compare expected output and actual status/error; inspect known fixture | Declare environment fully ready from `pip check` alone |

### 9.3 Diagnostic case A — same version, different package context

**SUPPLIED evidence, not actual outputs:**

```text
Editor-selected interpreter: <project A>/.venv/bin/python
Terminal Python:            <project B>/.venv/bin/python
Both Python versions:       3.x.y (same release)
Terminal pip location:      <project B>/.venv/.../site-packages/pip
```

What does this establish? The supplied information identifies different runtime contexts, despite matching version strings. It does not prove which is appropriate for the actual project until you verify the intended root and requirements.

Safe response: identify the intended project and run its verified direct interpreter with `-m pip --version` and `list`; reconcile VS Code's selected interpreter separately. Do not install a package into B to satisfy A's editor warning. Do not change global PATH. Repeat the known program test using the intended environment when available.

### 9.4 Diagnostic case B — an apparent dependency conflict

**ILLUSTRATIVE scenario:** a colleague reports A 1.0 requires C `>=1,<2`, B 1.0 requires C `>=2`, and C 1.7 is installed. The colleague proposes installing C 2.1 and ignoring all warnings.

First verify the relevant requirements and the actual environment; the scenario alone is not live evidence. Under the supplied assumptions, C 1.7 satisfies A but not B. C 2.1 would satisfy B but not A. A normal single candidate cannot meet both. Investigate compatible releases of A/B or the architecture of the workload, and follow the project's approved dependency management procedure. A passing import of one component after a forced install would not repair the declared inconsistency.

### 9.5 Diagnostic case C — healthy package metadata but wrong output

**SUPPLIED results:** `pip check` reports success with status 0. The supplied program instead prints `{"ready": false, "workspace": "module18"}` and exits 0.

The dependency check and process status do not establish the expected behavior. The output contract requires `ready` to be true. Inspect the exact saved source and interpreter identity. If the supplied fixture was modified, preserve the differing evidence, compare against the provided text and correct only the known disposable copy. Do not reinstall packages as the first response. Repeat the fixture and report the observed output honestly.

### 9.6 Diagnostic case D — source and security warning

A package installation guide suggests a familiar library name on an unknown repository, requests disabled certificate checks, and recommends administrator access. No approved artifact or provenance is available.

Do not run the command. The learning objective requires no external package. In an authorized future project, verify the exact distribution identifier and approved source, establish the reason for the dependency, and ask the environment owner for the approved procedure. A security warning or missing authorization is a stop condition, not an obstacle to overcome through trial and error.

### 9.7 How to document a failed check

Use a small record rather than a full machine dump:

| Field | Illustrative entry |
|---|---|
| Intended operation | Inspect dependency consistency of the approved `.venv` |
| Expected result | Successful package metadata check |
| Actual result | PENDING until personally observed |
| Evidence | Relevant sanitized diagnostic and exit status, tool version and runtime identity |
| Hypotheses | Wrong target, missing pip, conflicting requirement |
| Safe next step | Inspect runtime identity first; no package changes yet |
| Verification | Repeat the read-only check after an authorized correction |

Do not edit or omit an actual failed result merely to make a report appear successful. Evidence-based debugging is a core engineering skill.

## 10. Independent practice and evidence collection

### 10.1 Independent task A — environment identity and package inspection

Create a second new authorized directory `lesson07-independent` (or another unused clearly labeled name). Do not copy the earlier `.venv`. Reconstruct a fresh environment using the approved installed interpreter and your Lesson 06 knowledge. Before consulting Section 6, write down the sequence of checks you need and why. Then carry out only the safe inspection operations, using the offline controls from the guided activity.

Required evidence: actual interpreter path/prefix distinction; pip version and location; installed distribution inventory; dependency check output and immediate exit status. Explain what an unexpectedly empty or nonempty list would and would not establish. Do not assume that every environment includes pip or that any observed bootstrap distribution is a direct project dependency.

Copy the supplied `hello_inventory.py` text, not the previously generated environment. Run it using the new environment and compare with the specified contract. Record whether the behavior is reproduced on this machine, without claiming universal reproducibility. A missing mandatory practical check remains pending.

### 10.2 Independent task B — solve a fresh graph

Assume all candidates are available, Python/platform compatibility holds, and no other constraints apply. The following names and versions are fictional.

- P version 1.0 requires R `>=1,<4`.
- Q version 2.0 requires R `>=2,<3`.
- R candidates: 1.5, 2.0, 2.8, 3.2.

Answer:

1. Which dependencies are direct if the project declares only P and Q?
2. Which R candidates satisfy both requirements?
3. What happens if Q's requirement changes to R `>=4` while P stays fixed?
4. What additional evidence is necessary to select a real distribution candidate beyond these version numbers?
5. When might using separate environments help, and when would it not?

Do not run installation commands. Write a candidate matrix and explanation before reading the review below.

Review: P and Q are direct; R is transitive for this declaration. R 2.0 and 2.8 satisfy both in the initial scenario. With the changed Q constraint the intersection is empty. Actual selection also requires compatible Python/platform, artifact availability, provenance, other dependency requirements and relevant project constraints. Separate environments may help independent workloads but do not fix a simultaneous requirement in one ordinary runtime.

### 10.3 Independent task C — choose the correct workflow

A team uses uv project declarations and a lockfile. Another learner uses a standalone venv for package inspection. Write a two-column comparison showing which tool operations are inspection-only and which could modify project or environment state. Explain why `uv run` cannot be universally treated as just a read-only execution wrapper, and why manually mutating a managed project with pip can produce drift from its declared state.

If approved uv is available, show its version/help and optionally repeat the explicit-target inspection. If it is not, record the actual availability check and mark live uv demonstration pending. Do not initialize a project or generate a lockfile yet.

### 10.4 Independent task D — evaluate a fictional proposed installation

A supplied message claims that a library is required because an import failed. It provides a lookalike distribution name, no compatible artifact information, and an unknown source. Form a safe investigation plan that includes:

- Identifying the intended interpreter and actual import name.
- Checking the project's declaration and official library documentation.
- Verifying distribution identity, source and compatibility.
- Deciding whether any installation is necessary.
- Obtaining authorization and preserving a separate environment for any approved operation.
- Verifying dependency metadata and behavior without treating successful installation as proof of security.

No actual installation is requested. The objective is to demonstrate judgment, not memorize a command.

### 10.5 Independent practice evidence template

| Task | Prediction | Actual observed result / pending | Interpretation | Result / next action |
|---|---|---|---|---|
| A: runtime identity | | | | |
| A: pip association | | | | |
| A: installed inventory | | | | |
| A: dependency check/status | | | | |
| A: supplied program output/status | | | | |
| B: synthetic constraint solution | | | | |
| C: pip vs uv workflow comparison | | | | |
| C: optional uv live inspection | | | | |
| D: package trust decision | | | | |

Label each result with the appropriate evidence class. The fictional exercises are conceptual, even when their reasoning is correct. Do not copy expected outputs as observed evidence. Do not proceed to actual installation if a safety gate is unmet.

## 11. Knowledge assessment — 24 questions

Attempt the questions without looking at the answer key. Explain the reasons behind each answer. This is a lesson-level formative assessment; it does not replace the later module-wide rubric or project acceptance criteria.

| No. | Question |
|---:|---|
| 1 | What is the difference between an import package and a distribution package? Can their names differ? |
| 2 | Is a library, a Python interpreter and a package installer the same kind of software? Explain. |
| 3 | Why does a standard-library-only program not need an external distribution named after every import? |
| 4 | Define a direct dependency and a transitive dependency using a three-node graph. |
| 5 | What does the requirement `C>=1,<2` mean for a normal stable version? |
| 6 | A needs C `>=1,<2` and B needs C `>=2`. Can a single C candidate satisfy both? Why? |
| 7 | If A requires C `>=1,<3` and B requires C `>=2,<4`, which of 1.5, 2.0, 2.7 and 3.2 satisfy both? |
| 8 | Why might a release satisfying a numeric version range still be unusable on your computer? |
| 9 | What does a package index provide, and what does its reputation not prove? |
| 10 | Distinguish a wheel and a source distribution. Which extra execution risk may arise from source builds? |
| 11 | What is dependency resolution, and why might a resolver reconsider an earlier version choice? |
| 12 | Why is a distribution inventory not equivalent to a project declaration or a lockfile? |
| 13 | Why use the verified venv interpreter with `-m pip` instead of assuming a bare `pip` command is correct? |
| 14 | What evidence should you inspect before deciding that pip belongs to the intended environment? |
| 15 | What does `pip list` report? Does it list the entire standard library? |
| 16 | What does `pip check` verify? Name at least three things it cannot prove. |
| 17 | If a dependency-free project's environment lists pip, does this contradict the description of the project? |
| 18 | Does `uv pip` execute pip internally? Why is it not guaranteed to be an exact drop-in replacement for every pip command? |
| 19 | How does uv's project interface differ from its environment-oriented pip interface? |
| 20 | Why can manual pip installations conflict with a uv-managed project? |
| 21 | If an installer reports an externally managed environment, what is a safe next action? |
| 22 | Does a matching artifact hash, a reputable index or a virtual environment guarantee that executing the package is safe? Explain. |
| 23 | A dependency check returns 0, but the supplied program returns the wrong output. What can you conclude, and what should you investigate? |
| 24 | uv is not installed and pip inspection is blocked by permissions. What can you complete conceptually, and how should the missing practical evidence be recorded? |

### 11.1 Answer key — read after attempting

1. An import package is a namespace Python can import; a distribution is a unit installed/distributed as software. Names can differ and one distribution can provide multiple import namespaces.
2. No. A library provides reusable functionality; the interpreter executes programs; an installer manages distribution files in an environment.
3. The standard library is provided with Python. External distribution names are not inferred from arbitrary import names; installing a matching name could be unnecessary or unsafe.
4. If project P declares A and A requires B, A is direct for P and B is transitive, unless P also declares B.
5. Both conditions must hold: C is at least 1 and below 2, under the applicable packaging version rules.
6. No. A requires C below 2 while B requires C at least 2. The intersection is empty under the given assumptions.
7. C 2.0 and 2.7; both are at least 2 and below 3.
8. Python-version metadata, OS/architecture/ABI compatibility, artifact availability, conditional requirements, other dependency constraints and source policy can exclude it.
9. It makes distributions and metadata discoverable. Its reputation does not prove that every package, publisher or release is benign, appropriate or compatible.
10. A wheel is a built installation format; a source distribution generally needs building into an installable artifact. A build can execute backend/project code and need extra resources. Wheels can also contain unsafe executable code.
11. Resolution selects candidates satisfying applicable requirements and compatibility conditions. A later requirement may contradict an earlier choice, so a resolver may backtrack or otherwise reconsider decisions.
12. Inventory records installed distributions; a declaration records intended constraints; a lock records selected resolution with tool-specific metadata. These can differ.
13. The shell can locate an unrelated pip launcher. Executing pip through the verified venv Python associates it with the intended runtime in the normal configuration.
14. Confirm project root, runtime executable/version, prefixes and pip's reported location. Consider unusual configuration and trust boundaries; a version number alone is insufficient.
15. Installed distribution names and versions visible to the tool. It is not a listing of the standard library or all import names.
16. Installed distributions' declared dependency consistency, including missing/incompatible requirements. It does not establish security, vulnerability freedom, runtime import success, program correctness, all external/native compatibility or completeness of the project's declared dependencies.
17. No. A dependency-free program has no external runtime requirement; the environment may contain bootstrapping/inspection tools such as pip.
18. No. uv implements its own pip-style interface. Compatibility and defaults differ, and not every pip option or behavior is reproduced exactly.
19. The pip-style interface operates on selected environments; project commands coordinate declarations, resolution/lock information and synchronization, and may change project files or packages.
20. Manual changes may not match the project's declared/locked state. A later synchronization can remove or replace unrecorded packages. Use the project's approved workflow.
21. Verify the target interpreter and use an authorized project-local venv or ask the environment owner for supported setup. Do not bypass the ownership protection.
22. No. A hash supports integrity relative to an expected digest, index reputation is only one provenance signal, and venv provides dependency isolation rather than security isolation. Evaluate provenance, compatibility, security and authorization separately.
23. The tested dependency metadata check reported success; the tested behavior failed its output contract. Inspect the saved source, exact interpreter, expected result and relevant diagnostics before changing dependencies.
24. Complete conceptual terminology, graph and trust/workflow exercises using supplied evidence. Record the actual availability/permission limitation and practical checks as PENDING; do not claim they were executed. Seek approved access rather than escalating privileges.

### 11.2 Formative scoring and remediation

Suggested target: at least 20 of 24 answers correct, including correct reasoning for safety and foundational questions 6, 9, 10, 13, 16, 20, 21, 22 and 24. This is a proposed lesson-level target, not an official module acceptance threshold. Judge an answer by its reasoning, not its exact wording.

If a question is missed, identify the concept category, revisit the corresponding section, and attempt an equivalent example with changed values. A wrong safety answer requires revision even if the overall score meets the target. A conceptual score does not certify actual hands-on capability. Do not move forward on an unresolved critical prerequisite without documenting and addressing the gap.

## 12. Mastery verification and curriculum transition

### 12.1 Teach-back exercise

Without reading the lesson, explain the following architecture using your own words:

```text
Project requirements ---> resolver <--- approved source and compatibility evidence
                             |
                             v
                      selected distributions
                             |
                             v
                         installer
                             |
                 verified target environment
                    /                   \
                   v                     v
            package metadata         Python executes
            list / check            supplied program
                   |                     |
                   +---- evidence -------+
                              |
                  security/behavior/limits considered separately
```

Identify where pip operates, where uv's pip-style interface can operate, and where its project-management workflow adds declarations, locks and synchronization. Explain why a known venv is not a sandbox and why the synthetic conflicting graph cannot be resolved by a single C candidate.

### 12.2 Measurable mastery gates

| Gate | Required demonstration | Completion evidence |
|---|---|---|
| G1: concepts | Explain modules, import packages, distributions, dependencies, artifacts and indexes | Correct teach-back and examples |
| G2: constraint reasoning | Solve both compatible and conflicting synthetic graphs without installing packages | Candidate matrix and reasoning |
| G3: target environment | Identify actual approved project venv executable and prefixes | OBSERVED runtime identity or PENDING |
| G4: pip association | Verify pip is associated with the intended venv | OBSERVED pip path/version or PENDING |
| G5: package inspection | List distributions and interpret `pip check` output and exit status | OBSERVED results or PENDING |
| G6: behavior check | Execute supplied fixture and compare JSON output/status | OBSERVED result or PENDING |
| G7: uv understanding | Distinguish uv pip-style commands from managed project commands | Correct conceptual explanation; optional live demonstration recorded separately |
| G8: safe judgment | Evaluate provenance and system ownership, reject unsafe installation | Correct response to safety cases |
| G9: evidence integrity | Classify observed, expected, illustrative, supplied and pending results honestly | Sanitized notes and next action |

Pass the conceptual gates and complete the mandatory practical gates in an authorized environment before declaring this lesson's practical skills demonstrated. Optional uv live inspection is not a mandatory local gate. If a practical capability cannot be demonstrated, record it pending and identify the minimum authorized next action. If a security incident or unauthorized modification occurs, stop and follow appropriate remediation rather than completing the checklist.

### 12.3 What you should now be able to do

You should be able to distinguish package distribution from import semantics, explain the resolver and installer pipeline, reason about dependency constraints, identify the intended runtime and inspect its package state. You should understand why the pip and uv workflows are not interchangeable in every situation, and why software supply-chain security and behavior verification remain separate responsibilities.

The next lesson introduces reproducible environment declarations, version pinning, resolution records and lockfile awareness in more depth. It will build on your understanding of the difference between intended requirements and installed distributions, and use safe reconstruction and optional uv project workflows only within the specified isolated practice environment.

### 12.4 Next scheduled file

`08-reproducible-environment-and-lockfile-awareness.md`

Before proceeding, retain your sanitized notes and prerequisite/mastery status. Do not copy the generated environment as a substitute for reproducibility. No independent programming application, package publishing, GPU framework installation or production dependency management is required at this stage.
