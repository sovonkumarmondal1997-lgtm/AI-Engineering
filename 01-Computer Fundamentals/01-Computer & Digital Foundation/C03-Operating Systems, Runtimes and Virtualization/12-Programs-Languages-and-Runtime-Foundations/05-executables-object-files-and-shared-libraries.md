# 05 — Executables, Object Files and Shared Libraries

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**File:** `05-executables-object-files-and-shared-libraries.md`  
**Level:** Foundational | **Version:** 1.0

## 1. Lesson identity, prerequisites and learning objectives

### 1.1 The central question

When you install an application, build a program or use a Python library, you may encounter files such as `app.exe`, `add.o`, `libmath.a`, `libmath.so` and `math.dll`. They may all contain binary information, and several may contain machine instructions. Why can some be launched as programs while others normally serve only as inputs to a linker or as libraries loaded by another program?

Lesson 04 explained the stages of compilation, linking and loading. This lesson examines the **artifacts** that pass between those stages. An artifact is a file or other output produced or consumed by an engineering process. Our goal is to recognize what an artifact contains, what component consumes it, and what requirements must be satisfied before its code can execute.

You do not need to write C programs independently, implement a loader or memorize binary-format specifications. The native examples are supplied in full and can be studied on paper.

### 1.2 Prerequisites

| Earlier topic | Knowledge to retrieve |
|---|---|
| Lessons 01–03 of this module | Program versus process; high-level source, assembly and native instructions; compiler and assembler roles. |
| Lesson 04 | Translation units, symbol references, relocation, linking and loading; static versus dynamic linking. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, hexadecimal, machine words and file signatures. |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, CPU instruction execution and architecture compatibility. |
| `09-Operating-System-Memory-Management/` | Virtual addresses, mappings, memory protection and pages. |
| `10-Filesystems-Files-and-Data-Formats/` | File content, paths, extensions, metadata and permissions. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Command execution, current directory, exit status and safe inspection. |

Before continuing, explain why an assembler can produce a file containing instructions even though that file is not yet a complete runnable application. Recall why a linker may need to resolve a reference to a function defined elsewhere. If you cannot explain these ideas, revisit lesson 04. Recall also that the size of a file on disk is not the same as its memory consumption when running.

### 1.3 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish a relocatable object, an executable image, a static archive and a shared library by their roles.
- Explain the kinds of machine instructions, data and metadata that binary artifacts may contain.
- Describe how a linker consumes objects and archive members and how a loader uses executable-image metadata.
- Recognize typical filename conventions on Linux and Windows without treating extensions as proof of file type.
- Explain ELF headers, sections and segments at recognition depth; contrast ELF with Windows PE/COFF and recognize Mach-O as a separate format.
- Explain why a shared library may share read-only physical pages while maintaining process-specific writable state.
- Reason about dependency availability, architecture compatibility, deployment trade-offs and safe first diagnostics.
- Classify artifacts using a conceptual example and, where an approved local toolchain is available, inspect and compare artifacts built from trusted source.

### 1.4 Scope boundary

The core is artifact recognition and reasoning. Symbols and relocation are revisited only to explain file roles. Binary layout, import tables, position-independent code and address relocation are awareness topics here. Advanced object-format parsing, reverse engineering, disassembly, writing linkers, loader implementation, binary patching, package construction, ABI details and performance tuning belong to later learning. No production system, network service, GPU or paid tool is needed.

## 2. Fundamental mental model — a file has a role, not just a name

Imagine a workshop that manufactures a machine from several components. A design document describes a component. A fabricated component may fit into a larger machine but cannot operate alone. A box of spare components provides parts when required. A complete machine can be prepared for operation. A separate reusable attachment may be connected to several compatible machines.

The analogy helps distinguish the following roles:

| Workshop analogy | Software artifact | Typical consumer |
|---|---|---|
| Design document | Source file | Language translator or runtime |
| Manufactured component | Relocatable object file | Linker |
| Box of components | Static library archive | Linker |
| Complete machine | Executable image | OS program-loading machinery |
| Reusable attachment | Shared library | Linker and/or dynamic loader; calling program |

The analogy has limits. Software components are encoded information, not solid objects. Copying an instruction does not consume the original. Many programs can map the same library file, and an executable image can still need other files before starting.

### 2.1 Follow the artifacts

```text
                         BUILD TIME

  main.c ---- compiler/assembler ----> main.o
  add.c ----- compiler/assembler ----> add.o
  add.o ----- archiver --------------> libmath.a
  add.c ----- PIC build -------------> add_pic.o
  add_pic.o - shared-library link ---> libmath.so

  Alternative A: archive-based consumer
  main.o + libmath.a ---- linker ----> app_archive

  Alternative B: dynamic consumer
  main.o + libmath.so --- linker ----> app_shared

                         EXECUTION TIME

  app_archive --> OS/runtime preparation --> process A
                   (other libraries may still be required)

  app_shared ---> OS/dynamic loader -------> process B
                          ^                      |
                          |                      v
                    libmath.so            call library code
```

This diagram is a conceptual dependency graph, not a literal command sequence. In the archive-based build, the linker uses `main.o` and the archive, not both the archive and the same `add.o` as direct input. PIC means position-independent code, introduced in section 6. The names are illustrative: `app_archive` means that our example library was linked from an archive, not that the entire executable has no dynamic dependencies.

### 2.2 Four different questions

When examining an unfamiliar artifact, separate four questions:

1. **Role:** Is it meant for linking, direct program launch, library use or another purpose?
2. **Format:** What rules organize its bytes and metadata?
3. **Compatibility:** Can the intended consumer interpret and use it on this platform?
4. **Trust and authorization:** Is it safe and permitted to inspect or execute?

These are independent. A correctly formatted executable can be incompatible with your architecture. A compatible library may not have the required functions. A correctly functioning program may be unauthorized or malicious. Never use one answer as proof of the other three.

## 3. Relocatable object files — prepared components

### 3.1 What an object file is

In the conventional native build model, compilation and assembly can turn a translation unit into a relocatable object file. A translation unit is the source material processed together for compilation, including relevant preprocessed header contents in the C model. On Unix-like systems the conventional suffix is `.o`; Windows toolchains commonly use `.obj`.

Here, **object file** usually means a relocatable object consumed by a linker. In some specifications, the phrase is broader: ELF calls executables, shared objects and relocatable files different object-file types. Do not let this terminology hide the role distinction.

A typical relocatable object may contain machine instructions, initialized data, information about zero-initialized data, symbol information, relocation entries, alignment requirements and optional debugging information. Exact contents depend on the language, compiler, target, flags and format. Some toolchains also produce objects containing intermediate representation for link-time optimization. It is therefore incorrect to say every object file must contain only finished machine instructions.

### 3.2 Why code can be prepared but not yet ready to launch

Consider these conceptual symbols from the previous lesson:

```text
main.o                          add.o
+----------------------+        +----------------------+
| code for main        |        | code for add         |
| needs symbol add ----+------->| defines symbol add   |
| relocation records   |        | data / metadata      |
+----------------------+        +----------------------+
             \                    /
              +------ linker -----+
                         |
                   linked output
```

When `main.o` is made, the compiler may know that `main` calls a function named `add` without knowing where the linked definition will reside. A **symbol** identifies an entity such as a function or data object for linking or other tool operations. A **relocation entry** describes a location whose encoded value must be adjusted according to a specified rule when the relevant address or layout is known.

The linker uses this information to arrange input contents and establish applicable connections. Other references, such as calls into runtime libraries, may be handled through dynamic-linking mechanisms. A relocatable object is not normally prepared as a complete process image: it may have missing definitions, lacks the normal executable loading arrangement and is not a standalone launch target merely because it contains code.

A special-purpose loader or runtime may consume objects in other ways. This does not change the ordinary role of a relocatable object in our native build model.

### 3.3 Why engineers retain object files

Separate compilation allows a build system to reuse unchanged outputs instead of rebuilding everything after a small source change, subject to correct dependency tracking. An object can be inspected to diagnose missing definitions or reused as a linker input. It is still tied to applicable compiler settings, target architecture and binary conventions. An object compiled for one target is not necessarily usable in another target's build.

**Quick check:** An object contains the native instructions for `add(7, 5)`. Does that establish how to launch it as a complete application? No. Instructions are only one part of a runnable artifact; the build and loading contracts matter.

## 4. Executable images — artifacts prepared for launch

### 4.1 What an executable image is

A native executable image is a binary artifact arranged in a format understood by the target program-loading machinery. It contains code and/or other mapped contents plus information that helps establish a process's initial execution state. A compatible OS and architecture, required permissions, runtime dependencies and other platform conditions must still be satisfied.

An executable file on storage is not itself a process. Starting it creates or prepares a running execution context, as covered in lesson 04 and revisited in lesson 08. Multiple process instances may be prepared from the same image.

Not every executable file is a native executable image. A script may be launched through an interpreter according to the operating system's conventions. A Python source file passed as an argument to Python is program input to that interpreter. Bytecode is another representation and is not automatically a native executable image. In this lesson, **executable image** refers to the native binary case unless otherwise specified.

### 4.2 A binary is more than instructions

A native image may contain or describe the following:

| Component | Purpose |
|---|---|
| Format header | Identifies the format and records structural information. |
| Machine/architecture field | Identifies the target machine family; it does not by itself guarantee all instruction extensions are supported. |
| Entry-point information | Helps determine where execution of the image begins; this is not necessarily the high-level `main` function. |
| Code | Native instructions used during execution. |
| Data | Initial values and constant information used by the program. |
| Loading/mapping information | Tells the loading machinery how relevant file contents correspond to memory regions. |
| Dynamic dependency information | Describes needed shared components and other dynamic-linking metadata where applicable. |
| Optional symbols and debug data | Help tooling and debugging; some can be removed without preventing normal launch. |

This is a general mental model, not a universal binary header layout. Each format specifies its own representation. Some metadata is needed only by build or diagnostic tools; not every file byte is required in process memory.

### 4.3 From image to process memory

```text
Persistent file                      Virtual address space of a process
+------------------------+          +-------------------------------+
| header / metadata      | --+      | code mapping (e.g. read/exec) |
| native code            | --|----> |                               |
| read-only constants    | --|----> | read-only mapping             |
| initial data           | --|----> | writable data mapping         |
| zero-fill description  | --|----> | initially zero-filled storage |
| other tooling data     |   |      | stack / other regions         |
+------------------------+   |      +-------------------------------+
                             +--> loading instructions for mappings
```

This is conceptual, not a measurement of an actual process. The OS and runtime establish address mappings and protections. Physical pages may be populated when needed rather than immediately. The stack and other runtime regions are not simply copies of all bytes in the file. Mapping a region does not prove that every corresponding physical page is resident.

For example, an illustrative loadable region has 512 bytes of file-backed content and a memory size of 768 bytes. If the format specifies that the extra part is initially zero-filled, the difference is `768 - 512 = 256 bytes`. This is a logical region-size calculation, not a prediction of page allocation, file size or resident memory.

### 4.4 Why the entry point is not necessarily `main`

The OS and runtime may need to perform initialization before a C program's `main` begins. A dynamically linked ELF program may initially transfer control to its dynamic interpreter before control reaches the application's entry sequence. High-level startup code may then call `main`. Do not equate a header's entry-point address with the location of every source language's starting function. We will return to program startup in lesson 08.

## 5. Static libraries — archives used during linking

### 5.1 What a static archive contains

A typical native static library is an archive of relocatable object files. On GNU/Linux the conventional name is `libname.a`. Windows native toolchains often use `.lib` for static libraries. An archive may provide a symbol index to help the linker locate members containing needed definitions. An ordinary archive stores its members; special forms such as thin archives can reference external member files instead. We use ordinary archives in this lesson.

A static library is usually not directly launched or mapped as the application at runtime. It participates in building another artifact.

```text
libmath.a (illustrative ordinary archive)
+-----------------------------------+
| archive metadata / symbol index   |
| member: add.o  -> defines add     |
| member: sub.o  -> defines subtract|
+-----------------------------------+
                     |
                     v
main.o -> needs add -> linker -> app
```

For an ordinary archive link, the linker typically selects members needed to resolve references. Selection and retention can vary with linker options, ordering, optimization and dependency structure. It does not necessarily copy every archive member; nor does it always copy exactly one function in isolation. Object-member selection and section-level elimination are different mechanisms.

### 5.2 Static linking a library is not the same as a fully static executable

Suppose our executable incorporates the implementation of `add` from `libmath.a`. Once built, it does not require that archive as a runtime dependency merely to use the incorporated implementation. However, the executable may still need a dynamically linked C runtime or another shared library. A **fully static** link is a different build choice, and even a fully static executable can depend on compatible OS services, configuration, data files or components it deliberately loads later.

Do not assume a filename, a single archive input or the absence of one dependency proves the entire program is self-contained.

### 5.3 Benefits and trade-offs

A statically incorporated library can simplify distribution of that component and keep its selected code coupled to the application build. In exchange, updating a vulnerability or bug in that code generally requires rebuilding and redeploying affected outputs. Multiple executables may each contain their own copy of code. Build size and runtime behavior depend on actual optimization, library composition and workloads.

The word **static** refers here to how a dependency is incorporated; it does not mean that program data cannot change during execution.

## 6. Shared libraries — code available through dynamic linking

### 6.1 What a shared library is

A shared library is a binary component arranged to be loaded and used by compatible programs. It typically provides functions, data or other services through exported symbols and relevant metadata. On Linux, `.so` is the common shared-object suffix; versioned names such as `libexample.so.1` are common. Windows commonly uses `.dll` (dynamic-link library); macOS commonly uses `.dylib`, with other forms also possible.

A shared library may have its own dependencies. Its code generally runs in the calling process's context, not in an automatically created independent service process. A library function may itself create a thread or process, but that is an action of the code, not an inherent consequence of being a library.

### 6.2 How a consumer reaches shared code

In a conventional dynamically linked native build, the linker uses relevant library information to prepare a consumer that records required dependencies and references. At startup the OS and dynamic loader prepare necessary mappings and references. Some symbol resolution may be deferred until needed. Programs may also explicitly request a library later during execution. A plugin loaded after startup is one familiar example.

```text
                         startup or later
 app_shared -----> dynamic loader -----> library mapping
       |                                     |
       | calls exported add                  |
       +------------------------------------>+  add implementation
       <-------------------------------------+  return result
```

The exact sequence varies between platforms and binding policies. Not every library exposes a normal application entry sequence. A shared object may have initialization routines without being an ordinary standalone application. Do not attempt to run arbitrary libraries to discover their role.

Position-independent code is code generated to work at different mapping addresses according to its target conventions, often using relative addressing or indirection. It is commonly used for shared libraries. It does not imply that all relocations disappear, nor does it provide a security sandbox. Detailed mechanisms belong to later systems learning.

### 6.3 What is actually shared?

Consider two separate processes using the same compatible library file. Both have their own virtual address spaces. The OS may map identical read-only file-backed pages into both processes while using the same underlying physical pages when appropriate. Writable library state is ordinarily process-specific; explicitly shared memory is a separate mechanism. A process modifying its private data does not normally change another process's private data just because both loaded the same library.

```text
Process A virtual space       Physical pages       Process B virtual space

library code mapping -------> [code pages] <------- library code mapping
private writable data ------> [A's data pages]
                              [B's data pages] <--- private writable data
```

The same physical code page can appear at different virtual addresses. Physical sharing depends on the OS, page permissions, file identity, relocation behavior and other runtime conditions. It is not guaranteed for every page.

**Illustrative memory calculation:** assume two processes each map the same 4 MiB of resident read-only library code, and each has 1 MiB of distinct resident writable library state. If every code page is physically shared, the relevant unique physical memory is `4 + 1 + 1 = 6 MiB`. If nothing is shared, it is `2 × (4 + 1) = 10 MiB`. The difference is 4 MiB under these simplified assumptions. Real accounting includes additional regions, page sizes, actual residency and mapping details; summing per-process resident memory can double-count shared pages. Do not use this example as a benchmark.

### 6.4 Deployment trade-offs

| Dimension | Static incorporation of a library | Dynamic use of a library |
|---|---|---|
| Delivery | Selected code is built into the consumer. | Compatible library must be available when required. |
| Updates | Generally rebuild affected consumers. | Replacement may be possible without relinking if compatible, but must be tested and deployed safely. |
| Disk/memory | Copies may increase artifact storage; actual memory use varies. | Read-only file-backed pages may be shared; actual memory use varies. |
| Compatibility | Build-time matching matters; OS/runtime contracts remain. | Both build-time and runtime compatibility matter. |
| Failure modes | Missing link-time definition, stale incorporated code. | Missing library, missing symbol, wrong architecture or incompatible binary interface. |

Neither strategy is universally faster, smaller, safer or easier. Engineers decide based on supported deployment targets, update policies, compatibility, security and measured results.

## 7. File formats, headers, sections and segments

### 7.1 A file format is a structured agreement

A binary format tells tools how to interpret stored bytes. The same sequence of bytes can have very different meanings depending on its structure and the consumer. A header can contain a signature, version, offsets and information identifying the target. The reader uses these fields to locate the rest of the structure.

A **file offset** is a position measured in bytes from the start of a file. A **virtual address** is a location in a process's address space. A file offset is not automatically a virtual or physical address.

For example, a region starting at file offset 4096 and containing 256 bytes occupies offsets 4096 through 4351 inclusive (`4096 + 256 - 1`). A loader could map those contents according to a virtual address described elsewhere in the format. This example does not claim a particular actual ELF layout.

### 7.2 ELF on Linux and other Unix-like platforms

ELF stands for Executable and Linking Format. It is used for several binary roles, including relocatable objects, executable images and shared objects. The ELF signature starts with bytes `7F 45 4C 46` in hexadecimal. The first byte is 127 in decimal; the last three encode `ELF`. This is a useful identifying feature, not a comprehensive validity or safety test.

An ELF header describes properties such as 32/64-bit format class, byte order, file type, target machine and locations of other header tables. Common types include `ET_REL` (relocatable), `ET_EXEC` (executable) and `ET_DYN` (shared-object type). Modern position-independent executables (PIEs) can also use `ET_DYN`. Therefore a type value of `ET_DYN` is not sufficient to decide whether a file is a normal executable or a shared library. Use surrounding metadata and intended role.

ELF class is the format's width; machine type identifies architecture. Two ELF64 files can target different ISAs. A file with a matching ISA still may not satisfy the required OS, interpreter, instruction extensions and binary interface.

### 7.3 ELF sections — the linking and organization view

Sections organize content and metadata into logical units. Familiar names are:

| Section name | Typical purpose |
|---|---|
| `.text` | Executable instructions. |
| `.rodata` | Read-only constants. |
| `.data` | Initialized writable data. |
| `.bss` | Storage typically represented as initially zero-filled memory, without equivalent stored content bytes. |
| `.symtab` | Symbol information for tools; may be absent from a stripped image. |
| `.dynsym` | Symbols relevant to dynamic linking. |
| `.rel.*` / `.rela.*` | Relocation entries, with format-specific differences. |
| `.debug_*` | Optional debugging information. |

These names are common conventions, not a mandatory list for every artifact. The section table can identify section types, attributes, locations and sizes. A `.bss` section can have a nonzero logical size without containing that many data bytes in the file. Debug information can enlarge an artifact without representing an equal amount of mapped application memory.

### 7.4 ELF segments — the execution view

Program headers describe segments and other information relevant to execution. A loadable segment describes a region to be mapped with particular permissions and layout properties. Other program-header entries can supply information about an interpreter or dynamic linking. A loadable segment can include contents from several sections, and some sections are not included in loadable segments at all.

```text
Linking view (sections)            Execution view (segments)

.text ----------------------------> loadable code region
.rodata --------------------------> loadable read-only region
.data ----+                        (possible arrangement)
.bss -----+-----------------------> loadable writable region
.debug_info ----------------------> not necessarily mapped
```

This is one possible organization, not a rule that every section receives a separate segment or a claim that all program headers are loadable. Segment boundaries and file layout depend on the target and linker. Relocatable objects generally lack the executable-image program-header arrangement. In ordinary ELF loading, program headers provide the mapping description rather than relying on section names. An executable can lack ordinary section headers and still be usable if required loading information remains valid.

For inspection, remember two views: `readelf -S` for section headers; `readelf -l` (lowercase L) for program headers. We use both in the optional activity.

### 7.5 Windows PE/COFF

Windows native tooling uses COFF (Common Object File Format) for typical object files and PE (Portable Executable) for executable images, including DLLs. A PE image includes headers, sections and metadata such as imports, exports and relocation-related information where applicable. Imports describe dependencies or externally supplied functions; exports expose entities for other modules. Windows loading uses PE-specific rules; the ELF program-header model should not be imposed on PE.

The word *portable* in PE refers to a format design that accommodates different architectures, not a guarantee that one machine-code image runs on every architecture. Typical Windows PE images begin with an `MZ` DOS header and have a PE signature at a location specified by that header. `MZ` alone is not sufficient to establish a valid PE image.

A `.lib` file can be a static library or an import library. In the latter case it provides link-time information that helps a consumer use a DLL, rather than necessarily containing the DLL's implementation. The DLL may still be required when the consumer runs. This distinction prevents a common Windows deployment mistake.

### 7.6 macOS recognition and comparison

macOS commonly uses Mach-O for native executable images, object files and dynamic libraries. We mention it only to recognize that another format exists. No Mach-O parsing or macOS build procedure is required.

| Role | Typical GNU/Linux naming | Typical Windows naming | macOS awareness |
|---|---|---|---|
| Relocatable object | `add.o` (ELF) | `add.obj` (COFF) | `add.o` (Mach-O) |
| Executable image | `app` (ELF, often no suffix) | `app.exe` (PE) | `app` (Mach-O) |
| Static archive | `libmath.a` | `math.lib` (static form) | `libmath.a` |
| Shared library | `libmath.so` | `math.dll` (PE) | `libmath.dylib` |

These examples assume conventional native toolchains on each platform. They are naming conventions and typical formats, not guaranteed classifications of arbitrary files. The archive container itself is not equivalent to the object format of each member. File suffixes overlap across ecosystems. Renaming `add.o` to `app.exe` does not transform the bytes into a PE image or complete linking. Renaming a shared library does not repair its missing dependencies or incompatible architecture.

## 8. Engineering applications, compatibility and safe diagnostics

### 8.1 Real-world examples

**Backend deployment:** A native service image can pass CI builds but fail to start on a target host when a required shared component is absent or incompatible. Inspect the architecture, dependency information and deployment contract before changing anything.

**Python and numerical computing:** A CPython native extension can be a shared library with a language-specific initialization interface, often using `.so` on Linux or `.pyd` on Windows. A Python import can therefore encounter native library failures even when the Python interpreter itself starts normally. Not every Python module is native, and not every shared library can be imported as a Python extension.

**AI inference:** A model-serving application may depend on compiled numerical or accelerator libraries, in addition to model weights and application code. Model weights are not automatically executable images; an inference runtime interprets their format and uses them to perform computations. Matching library names do not establish supported accelerator or host compatibility. Detailed GPU, package and ABI decisions are deferred.

**DevOps and supply chains:** A build pipeline produces, versions and checks artifacts before promoting them into deployment environments. Keeping the exact build target and dependency inventory helps diagnose regressions. Trust, provenance, integrity and compatibility need separate evidence. A container image packages an environment but does not magically make native machine instructions compatible with every CPU.

### 8.2 Diagnose the correct boundary

| Symptom | Likely question | Safe first diagnostic |
|---|---|---|
| Linker reports undefined reference | Is the needed definition included in the link inputs? | Review build log, intended object/archive inputs and symbol names. |
| Executable will not launch | Is the file a compatible image, and is launch permitted? | Review format, machine type, permissions and platform requirements using trusted metadata. |
| Loader reports missing shared library | Is the named dependency available through approved deployment configuration? | Inspect declared dependencies and the environment's authorized inventory. |
| Missing symbol despite library present | Is the required interface available in the selected version? | Compare documented versions and expected exports; do not blindly substitute another file. |
| Program runs but result is wrong | Is the computation correct? | Compare expected and actual inputs, outputs and test results. |

This table proposes first checks, not guaranteed diagnoses. One error can have multiple causes, and the wording varies by tool and OS. A filename and a zero exit status are insufficient evidence of semantic correctness.

Never copy an unknown DLL into system folders, modify global library search paths, download arbitrary replacements, grant elevated permissions or disable security controls to make an artifact run. Use authorized artifacts and deployment procedures. Binary-inspection tools themselves parse input; use trusted, learner-created artifacts in this lesson, not suspicious downloads. Format recognition is not malware scanning or signature verification.

## 9. Guided practical activity — compare four native artifacts

**Purpose:** observe the role of each artifact from one small computation and distinguish static incorporation of a custom library from dynamic use of that library. This is a lesson-level activity, not the module's later guided lab or assessed project.

### 9.1 Required environment and safe alternatives

The executable procedure is intentionally limited to an authorized GNU/Linux shell with existing GCC, GNU `ar`, `readelf`, `nm`, `file` and ordinary C development files. It uses the private sandbox established earlier, synthetic data, and a fresh empty lesson-specific directory. Check that you have permission to create files there. Use your existing editor. Do not install software, run as administrator, alter system configuration, use network access or run unknown binaries. The commands assume a conventional ELF GNU/Linux environment and a normal dynamic-loader configuration. They are not PowerShell or macOS instructions.

If you have Windows, macOS, a missing toolchain or an unsuitable workspace, complete the paper alternative in section 9.7. Do not change your machine just to complete an optional native demonstration. Record the live observation as pending, not as a failure of conceptual understanding.

Run these availability checks separately:

```bash
command -v gcc ar readelf nm file
gcc --version
```

Verify all five tool names resolve before proceeding. A tool path is evidence of command resolution, not proof of a complete compiler installation. Stop on any unexpected failure. Create a new empty directory inside your private workspace with the editor or file manager, enter it using the shell skills learned previously, and check `pwd` and `ls -a`. Ensure the directory is the intended sandbox and contains no prior exercise files. All output names below must be unused. Do not run a build in a system directory or overwrite an earlier exercise.

### 9.2 Supplied source files

Create `main.c` with the following exact content:

```c
#include <stdio.h>

int lesson05_add(int a, int b);

int main(void) {
    printf("total=%d\n", lesson05_add(7, 5));
    return 0;
}
```

Create `add.c` with the following content:

```c
int lesson05_add(int a, int b) {
    return a + b;
}
```

The declaration in `main.c` tells the compiler the function's interface. `add.c` supplies its implementation. The main program displays the sum of 7 and 5, so the expected output is `total=12` followed by a newline. Returning zero from `main` indicates successful normal completion for this example. These small C snippets are provided for observation, not as a requirement to master C.

### 9.3 Build objects and an ordinary archive

Run each command separately, stopping if it fails:

```bash
gcc -c main.c -o main.o
gcc -c add.c -o add.o
ar rcs liblesson05.a add.o
```

`-c` stops before linking. `ar rcs` creates or updates an ordinary archive, replacing or adding named members (`r`), creating it without the usual creation warning (`c`) and writing an index (`s`). Here the archive name must be fresh. The expected outputs are `main.o`, `add.o` and `liblesson05.a`.

Inspect the files:

```bash
file main.o add.o liblesson05.a
ar t liblesson05.a
nm main.o
nm add.o
readelf -h add.o
readelf -S add.o
```

Predict first: `ar t` should list `add.o`; `nm main.o` should normally show `lesson05_add` as undefined (`U`), and `nm add.o` should show the defined function in code (`T` in this conventional build). The `readelf` header should describe a relocatable ELF file; the section listing should include code and relevant metadata. Exact addresses, section order, architecture wording and additional symbols vary. Observe the actual results; do not copy an expected pattern into the evidence column.

### 9.4 Build an archive-based consumer

```bash
gcc main.o liblesson05.a -o app_archive
./app_archive
echo $?
```

The expected program output is `total=12`; the status command, run immediately after the program, should show `0`. Inspect the resulting image:

```bash
file app_archive
readelf -h app_archive
readelf -l app_archive
readelf -d app_archive
```

Find the architecture and file type, at least one loadable segment, and any dynamic dependencies. The output should not list `liblesson05.a` as a required runtime shared object. You may see other dependencies, such as a C runtime. This is direct evidence that linking our custom archive is not equivalent to fully static linking. On many systems the executable will be a PIE with ELF type `DYN`; that is not evidence it is a DLL or an ordinary shared library. Do not infer the whole memory layout from the file header alone.

### 9.5 Build a shared library and dynamic consumer

```bash
gcc -fPIC -c add.c -o add_pic.o
gcc -shared add_pic.o -o liblesson05_runtime.so
gcc main.o -L. -llesson05_runtime -Wl,-rpath,'$ORIGIN' -o app_shared
./app_shared
echo $?
```

`-fPIC` requests position-independent code on supported targets. `-shared` requests a shared-library output. `-L.` adds the exercise directory to the link-time search, `-llesson05_runtime` selects the correspondingly named library, and `-Wl,` forwards options to the linker. The quoted `$ORIGIN` is passed literally so a compatible ELF loader can use the consumer's directory as a runtime search location. This setting is limited to our exercise binary and should not be copied uncritically to production deployments. Keep the sandbox private and never set a global environment variable or change the system loader configuration.

Expected output: `total=12`; expected status: `0`. Inspect the artifacts:

```bash
file liblesson05_runtime.so app_shared
readelf -h liblesson05_runtime.so
readelf -d app_shared
nm -D liblesson05_runtime.so
```

Look for a required dependency (`NEEDED`) naming `liblesson05_runtime.so` and a runtime search path containing `$ORIGIN` (usually `RUNPATH`, sometimes `RPATH` depending on toolchain). In the dynamic symbol output, look for the exported `lesson05_add`. These observations demonstrate the existence of dependency and export metadata. They do not prove which physical pages are shared or which exact CPU instructions executed. A successful run demonstrates this particular consumer worked in this particular environment.

### 9.6 Compare your observations

| Artifact | Predicted role | Actual format/type | Actual evidence of role |
|---|---|---|---|
| `main.o` | Relocatable object | Record observed | Undefined reference; object metadata. |
| `add.o` | Relocatable object | Record observed | Defined function; object metadata. |
| `liblesson05.a` | Ordinary archive | Record observed | Member listing. |
| `app_archive` | Executable image | Record observed | Program output, status, loadable segments and dependency listing. |
| `liblesson05_runtime.so` | Shared library | Record observed | Header and exported function. |
| `app_shared` | Executable image | Record observed | Program output, status and custom shared dependency. |

Record each command, tool version where relevant, predicted result, actual observation, and any limitation. Record success only after actual execution. If a tool or build fails, stop the dependent steps and explain the first failing boundary. Do not invent a diagnosis or attempt system-wide fixes. Keep only sanitized evidence in the private workspace; do not share private paths, credentials or unrelated files. Close the exercise session when finished. No deletion is required. Retain the artifacts or use the previously established safe workspace cleanup procedure for files you created.

### 9.7 Paper alternative (no native toolchain required)

Draw the four roles using `main.o`, `add.o`, `liblesson05.a`, `liblesson05_runtime.so`, `app_archive` and `app_shared`. Show which objects contribute to each executable and draw the extra runtime dependency of `app_shared`. Predict the result of the two executions and explain why both may still need other libraries. Classify the ELF section and segment views and write the reason that an `ET_DYN` header alone is ambiguous.

Label all answers **predicted / conceptual**. If you later obtain authorized access to a toolchain, perform the observations separately. This alternative is sufficient for the lesson's core mental model but is not live execution evidence.

## 10. Common misconceptions and corrections

| Misconception | Correct understanding |
|---|---|
| An object file contains instructions, so it is a runnable application. | A relocatable object ordinarily requires linking and lacks the normal completed launch contract. |
| Every object file contains only machine code. | It may contain data, metadata, debug information or intermediate code. |
| All binaries with `.exe` are valid Windows programs. | Suffixes are conventions; inspect format, compatibility and trust. |
| ELF64 means x86-64. | Format width and machine architecture are separate fields. |
| `ET_DYN` always means an ordinary library. | A position-independent executable can also use that ELF type. |
| Each ELF section is exactly one mapped segment. | Sections organize contents; segments describe loading information and may combine sections. |
| All bytes in an executable are loaded into RAM at startup. | Some contents need not be mapped, mappings may be populated on demand, and memory state includes additional regions. |
| Static library linking means no other dependencies. | Incorporation of one library does not establish fully static linking or independence from OS and data requirements. |
| All `.lib` files contain a static implementation. | Windows import libraries may supply information for dynamic linkage to DLLs. |
| A shared library always runs in a separate process. | Its functions generally run in the consumer's process. |
| Shared libraries share all their mutable state among users. | Writable state is normally private; some read-only pages may be physically shared. |
| Replacing a library with a file of the same name guarantees compatibility. | Architecture, symbols, binary interfaces, versions and other conditions must match. |
| `file` or a header signature proves a file is safe. | Identification is not proof of integrity, authorization or safe behavior. |

## 11. Independent practice and mastery verification

### 11.1 Independent exercises

Attempt all paper questions before looking at the answer checkpoints. If doing additional live work, use a fresh private directory and the same safety rules as section 9.

**Exercise A — artifact classification.** For the names `add.o`, `libmath.a`, `libmath.so`, `app.exe` and `math.dll`, write the typical role, likely consumer and one reason the filename is insufficient. Include a Windows `.lib` and explain its two common roles.

**Exercise B — linking graph.** A program calls `add` and `subtract`. `math.a` holds `add.o` and `sub.o`. Draw the dependency graph. If a different program needs only `add`, explain why the archive may not contribute `sub.o`. Explain why exact retention is a linker-dependent question, not a guaranteed per-function rule.

**Exercise C — file versus memory.** A hypothetical loadable segment contains 1000 bytes in the file and occupies 1400 bytes in its logical initial memory representation, with the additional portion specified as zero-filled. Calculate the extra initially zero-filled bytes. A file region starts at byte offset 8192 and is 64 bytes long. Find its last byte offset. Explain why neither calculation determines physical RAM consumption.

**Exercise D — sharing and compatibility.** Three processes each use the same 8 MiB of resident read-only library code, and each has 2 MiB of separate resident writable library state. Calculate the relevant unique physical memory assuming perfect code-page sharing, then assuming none. Explain why the actual measured result might differ. Next, explain why an ELF64 ARM64 library cannot be assumed to work with a native x86-64 application.

**Exercise E — diagnostic scenarios.** Classify these failures and suggest a safe first check: (1) linker reports an undefined reference to `lesson05_add`; (2) application starts loading but its required `.so` is not found; (3) DLL exists but a required exported function is missing; (4) program runs and prints 13 for an intended sum of 7 and 5. Do not propose changing global environment or replacing system libraries.

**Optional transfer activity:** Repeat the trusted build in a fresh sandbox with `lesson05_add(13, -4)` substituted in `main.c`. Predict both consumer outputs and statuses before running. Compare the dependency metadata again. Never change the previously retained evidence or claim this demonstrates general cross-platform behavior.

### 11.2 Answer checkpoints

- A: typical relocatable object, static archive, shared object, executable image and DLL; linkers consume objects/archives, loaders prepare executable images/shared libraries, and `.lib` can be static or import information. Names alone do not establish content or compatibility.
- B: the program's references guide ordinary archive-member selection; if only `add` is needed and no other dependency requires `sub.o`, that member may remain unused. Options, dependencies and optimizations affect the final result.
- C: `1400 - 1000 = 400 bytes`; last offset `8192 + 64 - 1 = 8255`. These values concern logical layout, not actual resident pages.
- D: `8 + 3 × 2 = 14 MiB` with perfect sharing; `3 × (8 + 2) = 30 MiB` without sharing; difference `16 MiB`. Page residency, private modifications, alignment and other regions affect actual memory. ELF64 is not an ISA; ARM64 and x86-64 are distinct native instruction sets.
- E: link-time reference resolution; dynamic dependency discovery; binary-interface/version or export mismatch; application logic error. Check the relevant build log, authorized dependency inventory, expected exports and tests respectively. Optional transfer output: `total=9`, normal status 0 for both successfully run consumers.

### 11.3 Knowledge assessment

Answer in your own words; draw a diagram for questions 2 and 6.

| ID | Question | Self-check after attempting |
|---|---|---|
| Q01 | What are the four principal artifact roles? | Relocatable object, executable image, static archive, shared library. |
| Q02 | Why is `add.o` usually not directly launchable? | Linker input, potentially unresolved references and missing normal executable preparation. |
| Q03 | What does a static archive normally contain? | Object members and often indexing metadata; special archive forms exist. |
| Q04 | Does static incorporation of one library eliminate every dynamic dependency? | No; other shared dependencies can remain. |
| Q05 | What is the difference between a filename convention and a binary format? | Naming versus structured byte representation. Renaming does not convert content. |
| Q06 | Distinguish ELF sections and segments. | Linking/organization view versus execution/mapping view; not one-to-one. |
| Q07 | Can both a shared library and a PIE have ELF type `ET_DYN`? | Yes; inspect more metadata and intended role. |
| Q08 | What is different about Windows COFF and PE? | Typical object input format versus executable-image format including DLLs. |
| Q09 | Why might a Windows `.lib` still require a DLL at runtime? | It can be an import library rather than the static implementation. |
| Q10 | Does loading the same library make writable data shared by default? | No; some read-only code pages may be shared, while writable state is ordinarily private. |
| Q11 | Why is a matching format insufficient for native compatibility? | Architecture, ISA features, OS, dependencies and binary interface must also match. |
| Q12 | Can an inspector's identification establish executable safety or exact RAM use? | No; those require separate evidence. |

### 11.4 Mastery checklist and remediation

- [ ] I can classify the example files and explain their consumers without relying exclusively on suffixes.
- [ ] I can draw an object-to-archive-to-executable path and a dynamic-library path.
- [ ] I can explain what metadata does without confusing file offsets with virtual addresses.
- [ ] I can distinguish sections from program-header-described regions and ELF from PE/COFF.
- [ ] I can explain the ambiguity of `ET_DYN` and `.lib`.
- [ ] I can explain private writable state and possible physical sharing, including the example calculations.
- [ ] I can identify a sensible first diagnostic without unauthorized changes.
- [ ] I completed the independent paper exercises and labeled optional live evidence accurately.

Suggested formative threshold: answer at least 10 of 12 assessment questions correctly, including Q02, Q04, Q06, Q07, Q09, Q10 and Q11, and correct any remaining misunderstandings before moving on. This is a local learning aid rather than the official module acceptance rubric. If you struggle, revisit the corresponding section, explain a different example aloud, and redo the relevant question without notes. If an optional native activity was blocked, retain its pending status rather than claiming it ran. No particular OS or compiler installation is required for conceptual mastery at this stage.

## 12. Learning notes, retention and next lesson

In `learning-notes.md`, record this lesson's filename, your own definitions of object, executable image, archive, shared library, section, segment and dependency, a diagram of the static-archive and dynamic-library paths, one misconception you corrected, and one deployment example. Retain your observed evidence or mark the activity paper-only. Write a question you still need to resolve.

**Key takeaway:** The role of a binary artifact is determined by its contents, metadata and intended consumer, not by its filename or the mere presence of instructions. Linkers connect build inputs; loading machinery prepares compatible images and shared components; actual execution and correctness require separate evidence.

The next scheduled lesson is `06-runtime-virtual-machines-bytecode-and-jit-intuition.md`. It extends the native artifact model to runtime-managed instruction representations, virtual machines and execution strategies. Retain the distinction between native code and runtime-managed code. Do not begin the next lesson until you can explain the four artifact roles independently.
