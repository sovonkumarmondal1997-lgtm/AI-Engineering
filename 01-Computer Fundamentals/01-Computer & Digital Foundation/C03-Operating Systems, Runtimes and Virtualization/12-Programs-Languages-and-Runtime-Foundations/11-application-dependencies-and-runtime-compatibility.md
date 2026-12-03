# 11 — Application dependencies and runtime compatibility

**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Level:** Foundational | **Version:** v1.0

## 1. Lesson identity, prerequisites and learning objectives

In lesson 05 you classified native artifacts, including shared libraries. Lesson 06 explained language runtimes; lesson 07 introduced interpreter identity; lesson 08 traced program startup; lesson 09 explained calls and frames; lesson 10 established the external execution contract of an application. These ideas explain why a program may be correctly written and correctly launched yet still fail to run.

**Central question:** Why can the same application work on one computer but fail on another, and how can an engineer identify the dependency or compatibility boundary responsible without making unnecessary changes?

### 1.1 Prerequisite check

Recall lessons 05–10 and modules `04-CPU-Organization-and-Instruction-Execution/`, `10-Filesystems-Files-and-Data-Formats/` and `11-Terminal-Shell-and-Linux-Fundamentals/`.

Before continuing, explain these questions in your own words:

- What is the difference between an executable, a shared library and a source file?
- Why are x86-64 and AArch64 native instruction encodings different?
- How can two Python launch commands select different interpreter installations?
- What is the difference between an absolute path and a relative path?
- How does an environment variable differ from a command-line argument?
- What does a nonzero exit status tell a caller, and what does it not tell the caller?

If necessary, revisit the corresponding lessons. You do not need package-management experience, compiler installation, GPU access, advanced Python programming or administrative permissions.

### 1.2 Learning objectives

By the end, you should be able to:

1. Explain what an application dependency is and why dependencies exist.
2. Distinguish the standard library, project-local modules, third-party distributions, native extensions, runtime libraries and environmental requirements.
3. Draw a simple dependency graph and distinguish direct and transitive dependencies.
4. Describe how Python finds and initializes an imported module, including the role of the module cache and import search path.
5. Separate interpreter identity, interpreter version, package version, operating system, CPU architecture and binary interoperability requirements.
6. Explain how a Python virtual environment isolates installed project packages by default and why it is not a virtual machine or security sandbox.
7. Recognize Python wheel compatibility tags and the limits of what they guarantee.
8. Build a minimal dependency inventory and use a non-destructive diagnostic procedure for missing-module or native-library failures.
9. Verify the expected success and deliberate failure of the shared program, distinguishing observed evidence from hypothetical diagnoses.

**Scope boundary:** learn recognition, reasoning and local inspection. Do not install, uninstall, upgrade or download packages; create dependency lockfiles; implement dependency resolution; change global import or loader paths; configure containers; compile extensions; or alter GPU drivers. Those skills belong to later programming, DevOps and AI systems modules. Lesson 14 will deepen API and ABI distinctions; here they are used only to explain compatibility.

## 2. Fundamental mental model — the application is not the whole system

Imagine a small office that prepares invoices. It has its own procedure for totaling purchases, but depends on a calculator, a printer, paper and a worker who understands the procedure. The procedure is valid even when the printer is unavailable; completing the particular printing task is not possible in that environment.

A software application also relies on capabilities outside its own source code. A dependency is a component or resource that another component requires for a specified operation. The dependency may be a function, module, library, runtime, configuration value, data file or external service. In this lesson, we concentrate on local code, runtime and platform dependencies. Whether something is required depends on the execution path and the intended behavior.

```text
Application code
    |
    +--> Runtime (interprets or otherwise executes the code)
    +--> Library modules (provide reusable operations)
    +--> Configuration and data (provide necessary inputs)
    |
    v
Operating-system services and compatible native libraries
    |
    v
CPU and other hardware
```

The arrows mean "requires or uses" at a conceptual level. They are not a measured sequence of system calls, and not every dependency is accessed on every run. For example, the shared fixture imports `time` at startup, but calls `time.sleep()` only in its `hold` mode. A dependency that is not needed by a selected operation may not be loaded until a later stage.

### 2.1 Why engineers reuse components

Suppose an AI inference service must parse input, perform matrix operations and produce JSON output. Writing each operation from scratch increases development time and creates new opportunities for defects. Instead, the service may reuse a Python module for JSON, an installed numerical distribution and a native numerical kernel. Reuse brings tested capabilities and a common interface. It also creates an obligation: the chosen versions, interfaces and environment must work together.

| Reuse benefit | Corresponding responsibility |
|---|---|
| Less duplicated implementation | Know which dependencies the application uses |
| Specialized, optimized functionality | Confirm hardware and binary compatibility |
| Maintenance provided by another team | Track supported versions and changes |
| Standardized interfaces | Verify that the required interface exists |
| Faster development | Reproduce the environment and test the actual workload |

A dependency is neither inherently bad nor free. Its value should be weighed against maintenance, reliability, security and operational costs. This lesson does not prescribe a universal dependency-count target.

### 2.2 Compatibility is relational

A component is compatible **with a particular environment and required use**, rather than simply compatible in isolation. A native library built for one architecture may be useful on that architecture and unusable natively on another. A Python library may support one interpreter version but rely on syntax or features absent in another. A compatible library may still receive invalid data or produce a logic error.

Distinguish three questions:

| Question | Meaning |
|---|---|
| Is it available? | Can the relevant mechanism locate the intended component? |
| Is it compatible? | Can the components interoperate under the relevant contracts? |
| Does it work correctly? | Does the selected workload meet its intended functional requirements? |

Availability is not compatibility, and compatibility is not correctness. A filename appearing on disk proves none of these by itself.

## 3. Types of application dependencies

### 3.1 Interpreter and runtime

A Python script normally needs a suitable Python implementation. In CPython, its native runtime executes the program's language operations and supplies core execution mechanisms. The interpreter executable, version and build are not the same thing as the application source. A Python 3.12 interpreter and a Python 3.13 interpreter may share the same major version while differing in features, implementation internals and supported binary extensions.

For a native application, there may be no Python interpreter requirement at all, but it still depends on the compatible processor, OS execution facilities and any relevant runtime support libraries. Do not equate the word runtime exclusively with Python.

### 3.2 Standard library

The standard library supplies modules included with or provided as part of the Python implementation's library. For example, `sys` exposes interpreter-related information, `time` provides time-related operations, and `pathlib` supports filesystem paths. Some standard library modules are implemented in Python; others use compiled code or built-in mechanisms. Availability of optional or platform-specific modules can vary with build and operating system. Standard does not mean every module is available in every Python environment.

The shared fixture uses `os`, `sys`, `time` and `pathlib` in this category. It does not require an ordinary third-party package for its normal arithmetic behavior.

### 3.3 Project-local modules

A team can split a program into files. A small module can provide a reusable calculation to another file. Consider `lesson11_helper.py`:

```python
def add(a, b):
    return a + b
```

A consumer, `lesson11_consumer.py`, in the same directory can contain:

```python
import lesson11_helper

print(lesson11_helper.add(7, 5))
```

In an ordinary trusted CPython script execution with standard path initialization, Python can locate the sibling module. The consumer accesses its function through the module name. The expected result is `12`. The lesson09 function-call mechanism is still present; importing simply makes the implementation available to the calling program.

### 3.4 Third-party distributions and import packages

Third-party software is supplied outside the application and its standard library. It may be maintained by a company, open-source community or internal platform team. A **distribution package** is an installable unit of software and metadata. An **import package** is a Python module that can contain submodules. A module need not be a package. The word package is often used loosely for both.

The names do not necessarily match: one installed distribution may expose one or several import names; multiple distributions can contribute to a namespace package. Consequently, a missing import name is not sufficient evidence of which distribution should be installed. Do not guess a package name and install it from the internet in response to an import error. Confirm the approved project requirements and trusted origin first.

A distribution's version describes its release. It is distinct from the interpreter's version and from the version of any native library it uses. Metadata can help identify declared requirements, but does not prove that every possible execution path is supported.

### 3.5 Native extensions and shared libraries

A Python module can be implemented partly or entirely in native code. In CPython, native extensions commonly appear as `.so` files on Linux or `.pyd` files on Windows. The latter is a DLL-based extension with an appropriate initialization interface. Some distributions include both Python modules and native extension files. A native extension may itself depend on other shared libraries, such as a numerical library or a platform runtime.

The import system must locate a suitable extension artifact; the operating system's native loading facilities must then be able to load it and its required libraries. The extension must also satisfy the interpreter's expected binary interface and initialization contract. Merely finding the file is not sufficient.

```text
Python application
    |
    | import a numerical module
    v
Python import machinery
    |
    +--> Python source / bytecode path (where applicable)
    |
    +--> native extension file
             |
             v
         OS native loader / dynamic linking
             |
             +--> required shared libraries
             +--> compatible architecture and binary interface
```

The diagram illustrates possible dependencies, not the internals of every numerical distribution. No particular numerical package or GPU runtime is required for this lesson.

### 3.6 Configuration, files and platform requirements

The application may require a particular configuration value, access to a model file, a readable directory or a local service. These are operational dependencies even when no import is involved. A model path might be configured by an environment variable, but that does not create or validate the model file.

Recall that lesson 10 separated arguments, environment, current directory and streams. Configuration might be valid while a library is missing, or a library might be valid while the configuration is wrong. The operating system and architecture form additional constraints; the CPU cannot directly execute arbitrary machine encodings from an incompatible ISA.

## 4. Direct and transitive dependencies

A direct dependency is one the chosen component itself requires. A transitive dependency is one reached indirectly through another dependency. The classification is relative to the component being examined.

Consider a hypothetical analysis application. All names in this diagram are invented instructional labels, not package installation suggestions.

```text
ReportApp
  |-- ParserLib
  |     `-- TextCodec
  `-- NumericLib
        |-- ArrayCore
        `-- TextCodec
```

From the perspective of `ReportApp`, `ParserLib` and `NumericLib` are direct dependencies; `TextCodec` and `ArrayCore` are transitive dependencies. From the perspective of `ParserLib`, `TextCodec` is direct. If two components share a dependency, the graph has two paths to that component. It does not automatically require two independently installed copies.

### 4.1 Counting and tracing the graph

The graph has two direct dependencies and two distinct additional transitive dependencies: four distinct dependency names excluding the application. There are five arrows: two from the application, one from ParserLib and two from NumericLib. Do not count the two occurrences of TextCodec as two distinct component names. Real graphs may include optional dependencies, version-qualified requirements, cycles or multiple variants; this is a small acyclic example only.

Imagine `TextCodec` is unavailable. The application's two direct libraries may both be present, yet the application can still fail when either library actually imports or invokes the missing component. Installing or reinstalling ReportApp alone does not establish that all its requirements are satisfied.

### 4.2 Version requirements can interact

Suppose ParserLib requires a TextCodec release in the hypothetical interval from 2.0 inclusive to 3.0 exclusive, while NumericLib requires 2.4 inclusive to 4.0 exclusive. For a simple ordered version model, the overlap is 2.4 inclusive to 3.0 exclusive. Version 2.5 meets both conditions; 3.1 does not meet the first. If another component instead requires 3.5 or later, there is no common version satisfying the first constraint. This is a paper illustration of constraint compatibility, not a complete model of Python version ordering, pre-releases or dependency resolution.

A version conflict is different from a missing dependency. A dependency may be present and even import successfully, while a needed function or behavior is incompatible. Do not force one version globally as a first response. Record the requirements and refer the conflict to the appropriate owner. Later modules teach tools and workflows for resolving and reproducing dependency sets.

## 5. How Python resolves imports

### 5.1 The import statement

An import requests access to a module. In an ordinary statement such as `import lesson11_helper`, Python finds or reuses the corresponding module object and binds a name in the importing scope. If the module has not already been loaded successfully, its initialization may execute top-level code. This is why importing untrusted code is not a harmless file inspection.

Conceptual CPython path for an ordinary top-level import:

```text
import lesson11_helper
       |
       v
Check previously loaded modules (sys.modules)
       |
       +-- available cached module --> reuse and bind name
       |
       v
Consult the import finders
       |
       +-- built-in / frozen module mechanisms
       +-- path-based search (common files and installed modules)
       +-- other configured mechanisms, where applicable
       |
       v
Module specification and loader, if found
       |
       +-- create / initialize module; execute code as needed
       +-- bind name for the importer when successful
       |
       `-- failure at discovery or initialization --> exception
```

This is a simplified diagram for ordinary successful imports and failures. Actual import machinery includes caching during initialization, package hierarchies, custom finders and additional rules; those details are deferred. `sys.modules` is a mapping of module names to loaded or loading module objects, not a directory of every installed distribution. It is process-local. It does not establish that the same module will be available to a fresh interpreter.

### 5.2 The import search path

`sys.path` is a list of locations used by the normal path-based import mechanism for top-level modules. In an ordinary CPython startup, its initial contents depend on invocation mode, interpreter installation and configuration. When running a saved script, the script directory is ordinarily an initial entry. With `-c` or interactive execution, the current directory is ordinarily represented in the search path. Built-in or frozen modules can be resolved without searching ordinary files. Special options or custom configurations can change the defaults.

Common sources of path entries include the script directory, configured Python path locations, standard library directories and the applicable `site-packages` directories for installed modules. The latter is a conventional installation location, not a guarantee that all code is located there. Package submodules use the parent package's search locations. Do not memorize one universal ordering for all Python implementations and all launch options.

Three distinct lookup mechanisms matter:

| Mechanism | Question it answers |
|---|---|
| Shell command resolution (often influenced by `PATH`) | Which executable will run when I type a launcher command? |
| Python import search (including `sys.path`) | Which module does this interpreter find for this import? |
| Native loader search | Which native libraries are loaded for an executable or extension? |

Changing one does not necessarily repair the others. `PYTHONPATH` can influence import search; it is not the same as the shell's `PATH`, and neither is a portable replacement for the native loader's rules. Avoid global changes to these variables.

### 5.3 Wrong module, missing module and initialization failure

A local file with a common module name may be selected instead of the intended module, depending on the search rules. This is called shadowing. For example, naming a project file `json.py` can interfere with ordinary imports of the standard library's `json` module. Do not create such a file for this activity. Use the uniquely named trusted fixtures supplied below.

`ModuleNotFoundError` is a subclass of `ImportError`; it commonly indicates that a requested module could not be found. A traceback may show that the missing module was imported by another module, not directly by the application. Other import failures can arise when the file is found but its initialization fails, when a requested symbol is missing, or when native loading fails. Initialization can raise exceptions other than `ImportError`. An exception class is a clue, not a complete root-cause analysis.

For a known, simple top-level trusted name, `importlib.util.find_spec(name)` can inspect whether the configured import machinery can find a module specification without ordinarily executing that module's body. This is not a general-purpose security checker: custom finders can run code, and checking a dotted name can import its parent package. Use this only with the supplied top-level names, within the trusted workspace. A specification does not prove that initialization will succeed or that the artifact is trustworthy.

## 6. Runtime versions, platform and binary compatibility

### 6.1 Identify the separate contracts

A successful application run requires the contracts relevant to its execution path to be satisfied together.

| Dimension | Example question | Typical evidence |
|---|---|---|
| Runtime implementation | Is this CPython or another implementation? | `sys.implementation.name` |
| Runtime version | Which Python release is running? | `sys.version_info` or version command |
| Distribution version | Which release of the required distribution is installed? | Approved inventory or distribution metadata |
| Source/API requirements | Does the library expose the needed operation? | Project requirements and a controlled test |
| OS and architecture | Is the artifact built for this environment? | OS family, architecture, artifact metadata |
| ABI/native dependencies | Can compiled components interoperate and load needed libraries? | Supported build target and documented native requirements |
| Configuration and resources | Are the necessary files and settings available? | Scoped checks for authorized resources |

An **API** is an interface available to software callers, such as a function name and its expected arguments and behavior. An **ABI** is a binary-level contract specifying aspects of how compiled components cooperate, such as argument passing and data representation. An ISA specifies instructions understood by a processor architecture. You will examine these three contracts more carefully in lesson 14.

Two binaries can target the same ISA and still be incompatible because their operating systems, executable formats, ABI expectations or required libraries differ. Likewise, software supporting a source-level interface may not be binary-compatible with a different runtime. Lesson 05's ELF and PE/COFF comparison and lesson 09's calling conventions explain why.

### 6.2 Platform examples

| Host or runtime condition | Artifact condition | Likely result or next question |
|---|---|---|
| Linux x86-64 | Linux x86-64 extension for the selected CPython version | Potential match; verify ABI and shared libraries too |
| Windows x86-64 | Linux ELF shared object | Not an ordinary native Windows extension |
| Linux AArch64 | x86-64-only native library | Not directly executable as native AArch64 code; specialized emulation is a separate environment |
| CPython 3.13 | Extension built only for CPython 3.12 ABI | May be incompatible; check declared ABI support and build target |
| Any suitable Python | Pure Python code requiring a newer language feature | Source/runtime mismatch possible |

These are hypothetical diagnoses under ordinary native execution, not experimentally produced failures. Some technologies can provide translation, emulation or a different runtime environment; their use does not make the original native interfaces identical.

### 6.3 Native library loading

The OS loader is concerned with native artifacts. On Linux, the dynamic loader resolves shared-object dependencies using rules that depend on the artifact metadata and execution context. On Windows, DLL resolution uses Windows-specific rules and loading options. These are not just Python `sys.path` lookups. When an extension is discovered but a dependent native library is missing, the import can fail even if the extension's file is present. A native application may instead fail at startup before any application-level error reporting is possible.

A file can have the expected suffix but wrong architecture or format. Do not rename a binary to make it compatible, copy arbitrary DLLs or `.so` files into system directories, or change global loader configuration. Use artifact metadata and the supported environment requirements; ask an authorized maintainer to resolve a mismatch.

### 6.4 Recognition of wheel compatibility tags

A wheel is a Python distribution archive intended for installation. Its filename contains compatibility tags near the end. For recognition purposes:

```text
<distribution>-<version>-<python tag>-<ABI tag>-<platform tag>.whl
```

Optional build tags and compressed tag sets exist; the simplified examples omit them. Read the following hypothetical filenames from the right. They are fabricated solely for teaching and are not verified artifacts or installation instructions.

| Example filename | Recognition |
|---|---|
| `lessonlib-1.0-py3-none-any.whl` | Python 3 tag, no specific ABI tag, any platform tag |
| `lessonlib-1.0-cp313-cp313-win_amd64.whl` | CPython 3.13, CPython 3.13 ABI tag, Windows x86-64 platform |
| `lessonlib-1.0-cp313-cp313-manylinux_2_17_x86_64.whl` | CPython 3.13, CPython 3.13 ABI tag, Linux x86-64 manylinux compatibility baseline involving glibc 2.17 |

The third example is not a guarantee for every Linux distribution: the platform tag has specific compatibility requirements. A package can contain platform-independent Python code yet depend on another distribution with native extensions. `py3-none-any` does not promise support for every Python 3 minor version, every dependency or every workload. A distribution can separately declare a supported Python-version range and requirements. A wheel filename is a declaration, not a proof that an artifact was built correctly or is safe.

Do not download or install these hypothetical files. In later modules you will learn how installers determine supported tags and resolve package requirements. For now, identify why a `win_amd64` wheel cannot be treated as an ordinary Linux build and why matching tags alone are insufficient.

## 7. Environment isolation and reproducibility

### 7.1 Why projects need separate environments

Imagine Project A requires version 1 of a hypothetical library while Project B requires version 2. If they use the same interpreter installation and shared package directory, updating that directory can break one project. An isolated project package environment can allow each application to select its own installed package set.

```text
Host operating system and compatible hardware (shared)
    |
    +-- Base Python installation
          |
          +-- Project A virtual environment
          |     +-- interpreter entry point
          |     `-- independent project package set (Library v1)
          |
          `-- Project B virtual environment
                +-- interpreter entry point
                `-- independent project package set (Library v2)
```

This is an isolation model, not a guarantee of complete process isolation. Python's `venv` builds an environment on an existing Python installation. By default, its package set is isolated from the base installation's installed site packages. An environment may use a copy or link to an interpreter and depend on the base installation, OS and native libraries. Configuration can permit access to system site packages. It is generally recreated for a new location or platform instead of assuming the directory is portable.

Activation is usually a shell convenience that changes command selection for subsequent invocations. It is not necessary to use a virtual environment if the correct interpreter is invoked directly. An environment indicator in the prompt is not proof that a particular running process uses that interpreter.

### 7.2 Identify the current environment without creating one

For CPython using conventional `venv`, comparing `sys.prefix` and `sys.base_prefix` in normal startup is a useful indication of whether it is using a virtual environment. They differ in a conventional active venv execution. Special startup modes, older versions and other environment managers can behave differently. Equal values are not proof that no other isolation mechanism exists. Do not print full absolute paths when sharing evidence.

```python
import sys

print("venv_indicator=" + str(sys.prefix != sys.base_prefix))
```

Possible output is `venv_indicator=True` or `venv_indicator=False`. The correct result depends on the actual interpreter. No environment is created or activated by this code.

### 7.3 A virtual environment is not a security boundary

A normal Python virtual environment does not create a guest operating system, a new CPU instruction set or a sandbox that prevents untrusted code from reading user-accessible files. It uses the host OS and the launching account's permissions. Its main purpose is project-level runtime and package management. A full-system virtual machine runs a guest OS using virtualized hardware; container isolation is another OS-level concept deferred to module 15. Do not rely on a virtual environment alone to safely execute unknown packages.

### 7.4 Reproducibility and trade-offs

An inventory should record the runtime, platform, expected versions, origin and relevant operational conditions. Reproducibility means another authorized environment can reconstruct the intended conditions and reproduce observed behavior within defined tolerances. Recording versions is useful but insufficient: platform-specific builds, data, configuration, native libraries and other factors can affect results.

Separate environments reduce accidental dependency interference, but can require additional storage and maintenance. Shared environments may reduce duplication but increase coupling. Pure Python code can be easier to distribute across architectures, while native code can offer performance or hardware access at the cost of additional compatibility constraints. These are engineering trade-offs, not universal rules. Do not create a virtual environment or install dependencies solely to complete this lesson.

## 8. Worked environment comparison and engineering applications

### 8.1 Compare three hypothetical hosts

Imagine `InferenceExample` requires Python 3.13, an approved `ExampleNumeric` distribution and its native Linux x86-64 extension. The approved build is assumed to have a matching ABI and to require a native library named `libexamplemath.so`. These component names are fictional. The comparison assumes ordinary native execution with no emulation.

| Condition | Host A | Host B | Host C |
|---|---|---|---|
| Python implementation/version | CPython 3.13 | CPython 3.13 | CPython 3.13 |
| OS and architecture | Linux x86-64 | Linux x86-64 | Linux AArch64 |
| Required distribution | Present, approved | Absent from selected environment | Present or manually supplied as x86-64-only artifact |
| Native dependency | Compatible and available | Not reached if module absent | Architecture mismatch in supplied native build |
| Likely boundary | Import and load can proceed; functional test still required | Import discovery for the required module | Installer compatibility rejection, or import/native load failure if the artifact is present |

Host A is a plausible working environment, not proof that the model predicts correctly. Host B lacks a requirement from the application's selected environment, which does not imply the library is absent from every installation on the machine. Host C has a mismatch; a correctly configured installer might reject the binary before it is installed, whereas manually supplied artifacts can fail at import or load. These predictions are inferred from the assumed conditions, not measured host results.

### 8.2 Follow a non-destructive diagnostic sequence

When a trusted application fails, use the smallest reproducible case and change only one controlled variable at a time.

1. Read the error type, message and relevant traceback lines. Record the exit status immediately if available.
2. Verify the selected interpreter's implementation and version, plus OS family and architecture. Compare with the approved project's supported environment.
3. Identify whether the failure refers to the application, a direct dependency, a transitive dependency, a native library, configuration or data. Do not infer a cause from the final exception name alone.
4. Check only the expected local files or approved metadata. If appropriate for a known trusted module, check its import specification. Compare intended origin with selected origin without exposing sensitive paths.
5. If a native extension is involved, check the expected platform, ABI and dependent library requirements from trusted artifact information. Do not load arbitrary binaries for diagnosis.
6. Record a safe next action or refer an unresolved environment mismatch to the maintainer. Do not install, upgrade or globally reconfigure anything in this lesson.
7. Re-run the smallest known-good case to verify that the unaffected baseline still works. Record observed facts and remaining uncertainties separately.

| Example diagnostic | Likely boundary | Safe first question |
|---|---|---|
| `ModuleNotFoundError` for a required top-level name | Import discovery or a nested import failure | Which module is missing according to the traceback and which interpreter is running? |
| `ImportError` during native extension loading | Native loading or initialization | Is the artifact approved for this runtime, platform and ABI, and are its libraries available? |
| `ImportError` for a missing named export | Interface mismatch or import-time behavior | Does the selected library expose the expected API? |
| `FileNotFoundError` for model data | File/resource dependency | Does the expected authorized file exist at the intended path? |
| Wrong numeric result with status 0 | Functional/logic failure | What was the intended result and how does it differ from actual output? |

The table describes likely diagnostic categories, not guaranteed mappings. Some failures have multiple contributing causes. A successful import is a useful smoke check, but may not exercise lazy imports, optional paths, actual device usage or the intended numerical result.

### 8.3 Applications in AI engineering

A training or inference system may combine Python application code, numerical extensions, CPU or GPU libraries, driver interfaces, model files and configuration. The supported versions and architectures of these components form a compatibility envelope. A GPU may be present but unavailable to a particular runtime because an appropriate driver or runtime combination is not available. Conversely, CPU-only execution may remain correct without GPU support if the application explicitly supports it. Do not assume that fallback exists or has the same performance.

A data pipeline may import a parser successfully at startup but encounter a missing optional compression library when a particular file format is processed. A backend service may initialize correctly but fail in a worker that uses a different interpreter environment. Good engineering records runtime identity and tests representative operations in the deployment target, rather than relying solely on the developer workstation. These examples are conceptual, not claims about a specific current ML library release.

## 9. Guided practical activity — inventory and diagnose a missing dependency

**Purpose:** observe the difference between successful local module resolution, a deliberately unavailable module, a failed transitive import and a successful baseline in an unchanged environment. Learn to collect minimal compatibility evidence. This is a lesson-level activity, not the later assessed lab or project.

**Safety and prerequisites:** use an authorized non-administrator account, an already-approved Python 3 installation, an existing text editor and a private sandbox. Use synthetic names and data only. Create fresh subdirectories with unused names using your existing editor or file manager. Do not overwrite unrelated files. No internet, package installation, new environment creation, driver changes or system settings are required. Verify the launcher as in lesson 07; substitute your actual launcher for `python3` (for example, `py -3` if that is the approved Windows command). Do not paste shell prompt markers. If access is unavailable, complete paper predictions and mark live observations pending.

### 9.1 Observe selected runtime and platform

Save `lesson11_inventory.py` in a fresh private folder:

```python
import platform
import struct
import sys

print("implementation=" + sys.implementation.name)
print("python=" + platform.python_version())
print("os=" + platform.system())
print("machine=" + platform.machine())
print("pointer_bits=" + str(struct.calcsize("P") * 8))
print("venv_indicator=" + str(sys.prefix != sys.base_prefix))
```

Run:

```bash
python3 lesson11_inventory.py
```

The program reports the current interpreter, Python version, OS family, machine label, native pointer size and conventional venv indicator. Multiplying pointer bytes by 8 converts to bits. For example, 8 bytes gives 64 bits and 4 bytes gives 32 bits. Pointer size alone does not identify the ISA. Machine labels may differ across platforms and emulated environments; `AMD64` and `x86_64` commonly name the same architecture family. The inventory is not an exhaustive compatibility test. Record your actual values; do not copy the illustrative ones. Do not capture hostnames, usernames, full paths or environment dumps.

### 9.2 Observe a trusted local import

In a new sandbox folder, create the exact two files `lesson11_helper.py` and `lesson11_consumer.py` from section 3.3. Read both first. From that folder run:

```bash
python3 lesson11_consumer.py
```

Expected stdout: `12`, stderr empty, exit status 0 on normal execution. Record the dependency arrow from consumer to helper. Then run the following inspection command in that same folder:

```bash
python3 -c "import importlib.util; print(importlib.util.find_spec('lesson11_helper') is not None)"
```

Expected output in an ordinary trusted environment: `True`. This indicates that the import system found a specification. The actual consumer execution is separate evidence that the import and operation worked. If the command returns `False` or fails, verify your location, exact filenames and interpreter rather than altering the search path. An optional inspection of the actual imported module's filename (only the basename) is:

```bash
python3 -c "import lesson11_helper; from pathlib import Path; print(Path(lesson11_helper.__file__).name)"
```

Expected output: `lesson11_helper.py` in this controlled source-file example. This is not a general requirement for modules to have `__file__`, nor does a matching basename establish trusted provenance. Keep these unique names within the isolated learner workspace.

### 9.3 Use the original shared roadmap fixture

Reuse the existing trusted `runtime_demo.py` from lesson 08 or 10 if it is unchanged. Otherwise save the following exact supplied program in a fresh sandbox folder. Do not overwrite a different script. The learner workspace file is not an addition to the curriculum project tree.

```python
import os
import sys
import time
from pathlib import Path

mode = sys.argv[1] if len(sys.argv) > 1 else "normal"
if mode == "zero":
    print(1 / 0)
elif mode == "missing":
    import runtime_demo_missing_module_9f4a
elif mode == "file":
    Path("runtime_demo_absent_9f4a.txt").read_text(encoding="utf-8")
elif mode == "hold":
    print(f"pid={os.getpid()}", flush=True)
    time.sleep(15)
    print("done")
elif mode in ("normal", "stdin", "wrong"):
    values = sys.stdin.readline().split() if mode == "stdin" else sys.argv[2:]
    if len(values) != 2:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    try:
        a, b = map(int, values)
    except ValueError:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    total = a - b if mode == "wrong" else a + b
    print(f"total={total}")
    print(f"trace: mode={mode}", file=sys.stderr)
elif mode == "env":
    print(os.environ.get("RUNTIME_DEMO_MODE", "unset"))
else:
    print("unknown mode", file=sys.stderr)
    sys.exit(2)
```

Before running the missing branch, check the deliberately synthetic top-level module name without importing its body:

```bash
python3 -c "import importlib.util; print(importlib.util.find_spec('runtime_demo_missing_module_9f4a') is None)"
```

The expected output is `True` when the name is absent from normal import discovery. If the result is `False`, or the check fails, do not import that unknown module, remove files, or alter configuration. Record the missing-case activity as pending and use the paper example. If the condition holds, proceed in the trusted environment.

### 9.4 Predict, run and compare success and failure

From the folder containing the shared script, first run:

```bash
python3 runtime_demo.py normal 7 5
```

Immediately capture the status using `echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell. Expected stdout is `total=12`; stderr is `trace: mode=normal`; status is 0. Stderr here is a trace channel, not proof of failure.

Now run the deliberate failure:

```bash
python3 runtime_demo.py missing
```

Immediately capture status again. Expected stdout is empty; stderr includes `ModuleNotFoundError` naming `runtime_demo_missing_module_9f4a`; status is nonzero. CPython commonly returns 1 for this unhandled exception, but record the actual status instead of assuming a universal value. The traceback may include local paths; sanitize them in shared evidence. The failure occurs inside the selected branch, after the interpreter has started, rather than before Python starts. The module's absence is intentionally constructed, not an actual dependency problem you need to repair.

Finally rerun `python3 runtime_demo.py normal 7 5` and capture status. Expected result: normal output and status 0 again. No installation or configuration change was made. The successful rerun demonstrates that the chosen normal branch did not require the absent module. It does not prove that every possible branch of every application is healthy.

### 9.5 Observe a missing transitive dependency in a controlled graph

Create another new sandbox folder. Recheck the absence of the synthetic name in this folder using the command in section 9.3. Do not continue if it is discoverable or the check fails. Create only these two trusted source files.

`lesson11_bridge.py`:

```python
import runtime_demo_missing_module_9f4a
```

`lesson11_chain.py`:

```python
import lesson11_bridge

print("chain loaded")
```

Predict the dependency graph before running:

```text
lesson11_chain -> lesson11_bridge -> runtime_demo_missing_module_9f4a
```

Run `python3 lesson11_chain.py` from this folder and capture status immediately. The expected result is no stdout, a traceback that includes the bridge's import statement and the missing name, and nonzero exit. The bridge is present, but its own dependency is missing. Identify the direct and transitive dependency from the chain's perspective. Do not create a module with the missing name or install any package to make the test pass. The failure is intentional and confined to the supplied synthetic program.

### 9.6 Build the dependency inventory

Use the following table as a starting point and replace predicted values with your actual observations only where a relevant check was performed.

| Component or requirement | Type | Required by | Expected origin or constraint | Evidence/status |
|---|---|---|---|---|
| Python interpreter | Runtime | Shared script | Authorized existing Python 3 | Record implementation/version |
| OS family and architecture | Platform | Runtime/native libraries | Compatible platform | Inventory output |
| `os`, `sys`, `time`, `pathlib` | Standard library | Shared script | Selected runtime's library | Normal run and source review; not separate exhaustive tests |
| `lesson11_helper` | Project-local | Consumer | Supplied file in own workspace | Discovery and successful output |
| `lesson11_bridge` | Project-local | Chain | Supplied file | Traceback shows its import attempted |
| `runtime_demo_missing_module_9f4a` | Synthetic absent import | Missing mode or bridge | Intentionally not present | Discovery prediction/check and expected failure |
| Native numerical libraries | Hypothetical only | Example inference workload | Matching target and trusted origin | Inferred; not tested |

Do not list an absent synthetic module as a real required package for the fixture's normal operation. Do not claim native dependencies were inspected just because the ordinary Python script worked. Record origin as standard library, supplied local source or approved distribution/build; keep sensitive path details private.

### 9.7 Evidence and cleanup

For every mandatory run, record: case ID, command, verified runtime identity, platform, predicted output/error/status, actual output/error/status, observed versus inferred statements, difference from prediction, and next action. Never record credentials or the entire environment. A small evidence table is sufficient:

| Case | Predicted result | Actual result | Status | Evidence type | Next action |
|---|---|---|---|---|---|
| Normal baseline | total=12 | Fill after run | Fill | Observed when run | Compare with contract |
| Deliberate absent module | Import exception | Fill after run | Fill | Observed when run | No repair required |
| Normal recovery | total=12 | Fill after run | Fill | Observed when run | Confirm unchanged baseline |
| Transitive missing import | Bridge traceback and absent name | Fill after run | Fill | Observed when run | Draw dependency graph |

Keep useful sanitized notes and your learner-created files in the private workspace. Close temporary sessions normally. No deletion of system files, native libraries or installed packages is needed. If a required execution is blocked, state the reason and mark that evidence pending. A paper prediction remains a prediction.

## 10. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| The source file alone contains everything needed to execute. | It may require a runtime, libraries, data and configuration. |
| Python 3 on both computers guarantees the same environment. | Implementation, minor version, build, package set and platform may differ. |
| All Python modules are `.py` files. | Modules can be built-in, frozen, source-based or native extensions, among other mechanisms. |
| All standard library modules work on every platform. | Some depend on platform and build support. |
| A distribution name is always its import name. | The relationship is not necessarily one-to-one. |
| Direct and transitive dependencies are fixed categories. | They are relative to the component under examination. |
| Installing the direct library always fixes every dependency. | Indirect, native or version-constrained requirements may remain. |
| An import is only a file read. | Module initialization can execute code. |
| `PATH`, `sys.path` and native loader search are the same. | They serve different lookup mechanisms. |
| A successful `find_spec` guarantees import success. | Discovery does not prove initialization or loading success. |
| A missing module means a new package must be installed. | It may be missing local code, a wrong environment or a transitive dependency. |
| A matching CPU architecture guarantees binary compatibility. | OS format, ABI and native dependencies matter too. |
| Changing an extension suffix converts a binary. | The file contents and interface remain unchanged. |
| A matching wheel tag proves all requirements are met. | Tags describe compatibility declarations, not complete correctness. |
| A virtual environment is a virtual machine or sandbox. | It provides project package isolation, not a guest OS or security containment. |
| A successful import means every feature is operational. | Optional or lazy dependencies and runtime behavior still need testing. |
| Reinstalling everything is the fastest safe diagnosis. | Isolate the failing boundary and preserve evidence before making authorized changes. |

## 11. Independent practice, knowledge assessment and mastery verification

### 11.1 Independent exercises

Attempt these without copying the guided answers. Use only the approved sandbox; no installation or configuration changes.

**Exercise 1 — classify the dependencies.** A hypothetical app imports `sys`, a sibling file `my_helpers.py`, and an approved third-party module `ExampleVision`. The latter uses a native shared library. The app reads a model file and a synthetic configuration setting. Draw the graph and label standard library, local module, third-party module, native dependency, runtime, resource and configuration. Explain which are direct or transitive from the app's perspective.

**Exercise 2 — count distinct dependencies and compare versions.** Draw `App -> A, B`; `A -> C`; `B -> C, D`; `D -> E`. Count direct dependencies, distinct additional transitive dependencies and arrows. In a simplified paper version model, A requires C at least 1.5 and below 3.0, B requires C at least 2.0 and below 4.0. Find their overlap; decide whether 1.8 and 2.5 meet both conditions.

**Exercise 3 — compare deployment targets.** A hypothetical artifact is tagged `cp313-cp313-win_amd64`. Compare CPython 3.13 on Windows x86-64, CPython 3.13 on Linux x86-64, and CPython 3.13 on Windows ARM64 under ordinary native execution. Which is the plausible match, and which additional requirements still need verification? Explain why a `py3-none-any` tag is not a promise that every runtime and dependency will work.

**Exercise 4 — changed-input local evidence.** In a fresh copy of the two trusted local-module examples (do not modify the original fixture), change the consumer's call to `lesson11_helper.add(13, -4)`. Predict the output before execution. Run the consumer, capture status and inspect the module specification. Record the interpreter identity. Explain what the successful check does and does not establish. Run the unmodified shared fixture with `normal 13 -4` and record both output channels and status. Do not change or install a package.

**Exercise 5 — diagnose without repairing.** Given a traceback where `report.py` imports `analysis`, and `analysis` imports an unavailable `array_core`, classify the dependency and likely failure boundary. Compare with a hypothetical message about an unavailable shared library during extension initialization. State two safe initial checks for each case. Explain whether a successful normal fixture rerun proves every branch works. If authorized, repeat the controlled transitive failure from section 9 and compare actual evidence with your paper diagnosis. Do not import a discovered unknown module.

### 11.2 Self-check guidance (open after attempting)

1. `sys` is standard library; `my_helpers.py` is local; `ExampleVision` is third-party; the native library is indirect through it (unless the app also requires it directly). The model and configuration are operational requirements. Runtime and OS are execution prerequisites, not necessarily Python package dependencies.
2. A and B are direct; C, D and E are additional transitive dependencies. Five distinct dependency names and six arrows. The overlap is [2.0, 3.0); 1.8 fails B's condition; 2.5 satisfies both.
3. Windows x86-64 with matching CPython and ABI is the plausible match. Linux has a different platform; Windows ARM64 is a different native target. Check the actual interpreter build, native libraries, declared version range and workload. The portable-looking tag does not guarantee these.
4. Both arithmetic cases should give 9. The local consumer prints `9`; the shared fixture prints `total=9` and `trace: mode=normal` on their respective streams. Normal status is 0. Successful discovery is distinct from import/execution success and neither proves other paths or platforms.
5. `array_core` is transitive relative to report; identify the actual missing name and selected interpreter and check intended source/approved requirements. For a native failure, check artifact target and required libraries/ABI. A successful normal branch verifies only the observed case.

### 11.3 Knowledge assessment

Answer before reading the checks. Explain mechanisms rather than memorizing terms.

| ID | Question | Expected reasoning after attempting |
|---|---|---|
| Q01 | What is a dependency, and why can correct source still fail? | A required component or resource may be missing or incompatible for the chosen operation. |
| Q02 | Distinguish standard library, local module and third-party distribution. | Different ownership/origin; distribution name need not equal import name. |
| Q03 | If A imports B and B imports C, how is C classified relative to A and B? | Transitive for A, direct for B. |
| Q04 | What is the role of `sys.modules` and `sys.path`? | Cache of modules versus locations for path-based search; neither is a complete inventory. |
| Q05 | Why is importing untrusted code unsafe? | Initialization can execute code with the process's permissions. |
| Q06 | Distinguish interpreter version, distribution version and architecture. | Separate release identifiers and platform/ISA constraints. |
| Q07 | Why can a discovered native extension still fail to import? | Native loader, ABI, missing library or initialization constraints. |
| Q08 | Does a Python virtual environment provide a security sandbox? | No; package isolation is different from OS-level containment. |
| Q09 | What do the three compatibility tags in `cp313-cp313-win_amd64` describe? | Python implementation/version, ABI and platform. |
| Q10 | Why is `py3-none-any` insufficient to prove a package will run? | Other version restrictions, dependencies, configuration and behavior still matter. |
| Q11 | Why can a program import successfully and fail later? | Lazy/conditional dependencies, different operations, resources or functional errors. |
| Q12 | A missing import is reported. What is your first diagnostic sequence? | Read traceback, verify selected interpreter/platform, identify intended origin and missing boundary; avoid speculative installation. |

### 11.4 Mastery checklist

Mark each item `pass`, `needs remediation` or `pending environment` separately for theory and practical evidence.

- I can explain the application dependency graph and classify direct and transitive dependencies.
- I can distinguish standard library, local, third-party and native components.
- I can explain the normal Python import path and distinguish module discovery from initialization.
- I can explain why version, OS, ISA, ABI and shared libraries are separate compatibility checks.
- I can recognize the meaning and limits of the example wheel tags.
- I can explain default package isolation and why a venv is not a security boundary.
- I can produce a sanitized inventory of my approved runtime, OS and machine architecture, plus the trusted origin of the supplied modules.
- I can show actual normal, missing-module and normal recovery results, with separate stream and exit-status evidence, or state the exact blocker.
- I can identify a missing transitive dependency from the controlled traceback without guessing an installation fix.
- I can choose a safe first diagnostic for an import or native-library failure and distinguish observed facts from hypothetical explanations.

Suggested formative gate: at least 10 of 12 assessment answers accurate, with Q03, Q04, Q07, Q08 and Q12 correct, all independent exercises attempted and critical misconceptions corrected. All mandatory practical observations must be evidenced to mark practical mastery as passed. A blocked environment is not failed theory, but it is not completed practical evidence. Revisit the weakest section and retry a changed example without copying the answer. Do not claim mastery based on reading alone.

## 12. Learning notes, retention and next lesson

Update `learning-notes.md` with a dependency graph of the supplied programs, a table distinguishing interpreter version from package version and architecture, your actual sanitized inventory, the prediction and observation for the missing branch, an explanation of the transitive failure, and one corrected misconception. Record any pending exercise and the safest next diagnostic. Do not write down credentials or complete environment dumps.

Retain these mental models:

```text
Application behavior = source + required runtime + dependencies + inputs
Import discovery    != module initialization success
Native compatibility != matching filename or package version
Package isolation   != security isolation
Verified operation  = intended behavior compared with actual evidence
```

These relationships are conceptual, not mathematical formulas. An engineer must consider all relevant layers rather than treat a successful import or version match as a complete validation. In later programming and DevOps modules, dependency declarations, lockfiles, installation and deployment workflows will expand this foundation. Lesson 14 will revisit ABI and binary compatibility. The immediate next lesson distinguishes syntax, runtime and system errors, building directly on the missing-module and native-loader boundaries studied here.

**Next scheduled lesson (do not begin until instructed):** `12-syntax-errors-runtime-errors-and-system-errors.md`.
