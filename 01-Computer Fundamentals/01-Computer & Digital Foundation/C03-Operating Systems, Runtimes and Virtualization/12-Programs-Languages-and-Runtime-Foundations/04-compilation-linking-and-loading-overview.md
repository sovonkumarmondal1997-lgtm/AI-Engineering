# 04 — Compilation, Linking and Loading Overview

**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**File:** `04-compilation-linking-and-loading-overview.md`  
**Level:** Foundational | **Version:** 1.0

## 1. Lesson identity, prerequisites and learning objectives

### 1.1 The central question

How can a computer execute a program when its source code is divided between several files, when those files refer to functions defined elsewhere, and when some of the required code is not present in the executable itself?

In lesson 03, you learned that a compiler translates representations, an assembler produces encoded instructions and related information, and an interpreter carries out language operations. This lesson connects the native translation stages to the work of a linker and the operating system's program-loading machinery.

We will follow a simple native C program. One file asks for two numbers to be added; another defines how to add them. The example is deliberately small. The same distinction between building artifacts, combining components and preparing a process matters in much larger software and AI systems.

### 1.2 Prerequisite knowledge

| Earlier topic | What to recall |
|---|---|
| Lessons 01–03 of this module | Program versus process; source, assembly and machine code; compiler versus assembler versus interpreter. |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, instructions, registers and program counter. |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent files are distinct from working memory. |
| `08-Operating-Systems-and-Process-Management/` | Process identity, program execution, scheduling and termination. |
| `09-Operating-System-Memory-Management/` | Virtual addresses, address spaces, mappings and memory permissions. |
| `10-Filesystems-Files-and-Data-Formats/` | File paths, permissions, file formats and metadata. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Working directory, command execution, output and exit status. |

Before studying, answer these questions: Is a source file a running process? Does assembly text itself constitute native machine instructions? Can an object stored on disk have a meaningful address without already occupying physical RAM? What does a nonzero exit status generally indicate for a build command? If any answer is unclear, revisit the relevant upstream lesson.

You are not expected to write C programs independently. Read the supplied examples as instructions and observe the artifacts they produce. All hands-on native toolchain activities are optional when an approved compiler is not available. Paper traces are sufficient for the conceptual objectives of this lesson; do not label them live evidence.

### 1.3 Learning objectives

By the end of this lesson, you should be able to:

- Explain preprocessing, compilation proper, assembly, linking and loading in the conventional native C build model.
- Identify the inputs and outputs of each build stage.
- Explain a translation unit, separate compilation, declaration, definition, symbol, unresolved reference and relocation at introductory depth.
- Trace a function reference across two object files and explain why successful compilation does not guarantee successful linking.
- Distinguish build-time linking, executable loading and dynamic linking, including startup-time and later resolution.
- Explain why a mapped executable image is not necessarily fully resident in RAM, and why the first instruction executed need not belong to `main`.
- Diagnose compiler errors, undefined references and missing shared-library errors using safe, phase-appropriate checks.
- Draw the entire path from source files to a running process and label which evidence is directly observable.

### 1.4 Scope

The core is the mental model, not compiler construction or advanced C programming. Symbol tables, relocation records and ELF program headers are introduced at recognition depth. Lesson 05 develops executable, object-file and library formats; lesson 06 develops bytecode and JIT; lesson 08 develops launch and process initialization; lesson 11 develops dependencies; lesson 14 develops API and ABI compatibility. We do not implement a linker, write linker scripts, inspect unrelated binaries, calculate real machine-specific relocation formulas or alter system library configuration.

## 2. Fundamental mental model — preparation, connection and execution

Imagine a team assembling a device from independently manufactured parts. Each part may be finished individually, but the device does not work until the parts are connected correctly. After assembly, a technician still needs to supply power and initialize it before it operates.

This analogy illustrates separate compilation, linking and loading. Its limitation is that software connections involve names, metadata, addresses and machine-specific conventions, not physical cables. Some software connections can remain deferred until execution.

### 2.1 Three different questions

| Activity | Question being answered | Typical outcome |
|---|---|---|
| Translation | How can this source be represented for the target system? | Assembly or object code, depending on the stage. |
| Linking | How do independently prepared components refer to one another in a combined artifact? | An executable or a library, with applicable references resolved and/or recorded for later resolution. |
| Loading | How do we prepare the executable image in a process so that execution can begin? | Mappings and initialization in an executing process context. |

A program can pass the first activity and fail the second. It can pass both and still fail to start. And a program that starts successfully can still calculate the wrong result.

### 2.2 The native build and execution boundary

```text
BUILD TIME                           EXECUTION TIME

Source files                         Launch request
    |                                      |
    v                                      v
Preprocess                          OS loading machinery
    |                                      |
    v                                      v
Compile proper                      Virtual address-space setup
    |                                      |
    v                                      v
Assemble                            Dynamic loader (if needed)
    |                                      |
    v                                      v
Object files                        Runtime initialization
    |                                      |
    v                                      v
Link ----> Executable on disk ----> Program execution
    ^                                      |
    |                                      v
Object files / libraries             Output and termination
```

**Diagram interpretation:** The build side produces artifacts. The execution side prepares and runs a program. In reality the two sides are themselves implemented by running software: a compiler or linker is a process when you invoke it. Nevertheless, executing the compiler is not the same as executing the target program. This diagram describes a conventional native workflow, not a universal language implementation pipeline.

### 2.3 Why this distinction matters

Suppose a model-serving service fails. If its native extension could not be compiled, changing the application's input data will not fix that build error. If a shared library is missing during startup, recompiling unrelated source may not fix the deployment environment. If the application starts but gives an incorrect prediction, a successful build is not proof of correct model behavior. Choosing the right diagnostic boundary saves effort and avoids unnecessary system changes.

## 3. The four conventional native C build stages

The word *compilation* can mean the entire build workflow in everyday conversation. In this lesson, *compilation proper* means the translation stage after preprocessing and before assembly. GCC is a compiler driver: depending on the input and flags, it coordinates the appropriate stages. Other toolchains may integrate stages or avoid writing intermediate files to disk.

### 3.1 Preprocessing

**What:** Preprocessing prepares C source for the compiler. It handles directives such as `#include`, macro substitution and conditional compilation. It is not the execution of your target program.

**Example:**

```c
#define FIRST 7
#define SECOND 5
int total = FIRST + SECOND;
```

For this small fragment, the relevant expanded declaration is:

```c
int total = 7 + 5;
```

The preprocessor replaces the macro tokens in this use. It does not need to calculate `7 + 5` for this example. A later compiler can evaluate a constant expression as part of translation, and a C program may use constant initialization. Do not infer a particular instruction sequence from this fragment.

`#include <stdio.h>` makes declarations and other header content available to the translation process. A header can also contain macros, types and inline definitions. Including a header does not by itself mean that the compiled implementation of every declared library function is embedded in the program.

### 3.2 Compilation proper

**What:** The compiler analyzes the prepared source, checks language requirements, performs applicable transformations and generates target-oriented output. In the GCC demonstration below we ask for assembly text.

At awareness depth:

```text
Prepared source
    |
    v
Recognize structure and meaning
    |
    v
Internal representation and transformations
    |
    v
Target assembly (when requested)
```

For example, a function performing integer addition can become a sequence of target instructions, but the exact instructions depend on the ISA, compiler version, optimization settings and context. You do not need to know those instructions to understand the role of compilation proper.

A syntax error or an incompatible expression can produce a compiler diagnostic before object creation. Not every diagnostic is fatal: a warning and an error are not interchangeable. A successful compiler status alone does not guarantee that the code is semantically correct.

### 3.3 Assembly

**What:** An assembler translates assembly text for a particular target into encoded instructions, data and associated object metadata.

For native C on a common GNU/Linux toolchain, its output is usually a relocatable object file such as `main.o`. This contains machine-oriented content, but it may also contain information that tells a linker how to connect a reference whose destination is not yet fully known.

An assembler can report an invalid mnemonic, operand or other assembly constraint. That is a different origin from a C parser's complaint about a missing semicolon, even if both appear in a build log from `gcc`.

### 3.4 Linking

**What:** Linking takes object files and suitable library inputs and produces another artifact, commonly an executable or shared library. It arranges the relevant content, matches references with applicable definitions and records or applies adjustments needed for correct addressing. In dynamic linking, some references are deliberately left for later processing.

A linker does not normally translate arbitrary C source text into native instructions. Compiler drivers may invoke the linker automatically, and advanced toolchains can perform link-time optimization; neither fact makes compiler and linker roles identical.

### 3.5 Inputs and outputs in the GCC example

| Stage | Example input | Example output | Example flag |
|---|---|---|---|
| Preprocessing | `main.c` | `main.i` | `-E` |
| Compilation proper (after preprocessing) | `main.i` | `main.s` | `-S` |
| Assembly | `main.s` | `main.o` | `-c` |
| Linking | `main.o`, `math.o` and toolchain-provided inputs | `runtime_demo` | No early-stop flag |

The suffixes are conventions used by this toolchain, not proof of the underlying file format. `-S` used with a `.c` file also performs preprocessing. `-c` used with a `.c` file runs the applicable stages up to object generation. `-o` specifies the output path. None of these early-stop flags runs the target program. An invocation such as `gcc main.c math.c -o runtime_demo` normally performs the applicable build stages and linking, but still does not launch `runtime_demo`.

## 4. Separate compilation and translation units

### 4.1 Why split a program into files?

A small script can fit in one file. A larger application benefits from separating concerns: one component handles inputs, another performs calculations, another communicates with a database. Native C projects can translate source files separately, then combine their object artifacts.

A translation unit is roughly a C source file together with the header material and macro expansion that its preprocessing makes available. Different source files can form different translation units, even when they include some of the same headers. Separate compilation means the compiler can translate one translation unit without having to translate every other source file at that moment.

### 4.2 Declaration versus definition

A declaration introduces a name and information needed to use it. A definition supplies the entity itself. A function definition includes the function body; it is also a declaration.

The following declaration describes a function called `add` that accepts two `int` values and returns an `int`:

```c
int add(int a, int b);
```

The following definition provides the body:

```c
int add(int a, int b) {
    return a + b;
}
```

At this depth, read `int` as the C integer type used here, `return` as returning a result to a caller, and the braces as enclosing a body. The numbers in this lesson are small enough to avoid signed integer overflow in the example.

A caller needs an appropriate declaration when compiling the function call. A matching definition may come from another translation unit or a library. The declaration is not the implementation. A mismatch between declarations and definitions can be a serious defect even if a linker finds a name; the linker is not a general verifier of C type correctness across all files. In production C projects a shared header normally supplies the declaration to both files. We use a repeated function signature here only to keep the example to two source files.

### 4.3 Complete two-file example

**`main.c`** — the caller:

```c
#include <stdio.h>

int add(int a, int b);

int main(void) {
    int total = add(7, 5);
    printf("total=%d\n", total);
    return 0;
}
```

**`math.c`** — the provider:

```c
int add(int a, int b) {
    return a + b;
}
```

Read `main` as the conventional entry function of this hosted C program, `add(7, 5)` as a request to perform addition, and `printf` as a standard library output function. The `%d` placeholder formats an `int`; `\n` terminates the line. `return 0` from `main` indicates successful termination in this example. The actual process begins with platform/runtime startup code before reaching `main`, as discussed later.

Predict the result: `7 + 5 = 12`, so the expected standard output is `total=12` followed by a newline. Expected successful exit status: `0`.

```text
main.c                          math.c
  declares add                  defines add
  calls add(7, 5)                   |
       |                             |
       v                             v
    main.o                         math.o
    needs add                     supplies add
       |                             |
       +-------------+---------------+
                     v
                   Linker
                     |
                     v
                 runtime_demo
```

There are other inputs, including startup objects and standard library linkage provided by the toolchain. The diagram deliberately emphasizes the relationship between the two learner-created components.

### 4.4 Engineering trade-off

Separate compilation can reduce rebuild work: if only the caller changes and the other object remains compatible, the build can reuse `math.o`. It also creates dependency-management obligations. Stale objects, mismatched declarations, wrong target architectures and missing libraries can break a build or produce incorrect behavior. Automated build systems track such dependencies and avoid reusing incompatible outputs. Those tools belong to later programming and DevOps work.

## 5. How the linker connects object files

### 5.1 Symbols and references

A symbol is a named entity represented in toolchain metadata, such as a function or a data object. At this introductory level, think of a symbol table as a directory of names and information about those names. Not all source-level identifiers survive as symbols; optimizations, scope, stripping and file format affect what is retained.

In the two-file example, the caller object has a reference to `add`, while the provider object has a definition of `add`.

| Simplified object | Symbol | Relationship |
|---|---|---|
| `main.o` | `main` | Definition |
| `main.o` | `add` | Reference not defined in this object |
| `main.o` | `printf` | Reference to a library function in this build |
| `math.o` | `add` | Definition |

This is a conceptual extract, not an exhaustive symbol table. Names and additional symbols depend on compiler settings and target. In the supplied unoptimized GNU/Linux example, the GNU `nm` utility can show `U add` for the undefined reference and `T add` for the global symbol in the text/code section. `U` does not mean the source is invalid: it means the symbol is not defined in that particular object.

### 5.2 Symbol resolution

Symbol resolution establishes which definition a reference is associated with according to the relevant linking rules. The linker examines its inputs to locate suitable definitions.

```text
Unresolved reference             Available definition
main.o: add  ------------------> math.o: add
                      match
```

If `math.o` is omitted and no other input provides a suitable `add`, the ordinary executable link fails. The fact that `main.o` already exists is entirely consistent with that failure. If multiple ordinary external definitions of the same strong symbol are supplied, a linker will generally reject the conflicting definitions. There are more complicated visibility, weak-symbol and interposition rules, which are outside this lesson.

For dynamically linked executables, the build-time linker may establish that a needed shared library provides a symbol and retain the information required to find or bind it at runtime. Thus a dynamic symbol can remain undefined within the executable's own symbol table without implying a failed build.

### 5.3 Layout and relocation

Resolution answers **which entity** a reference means. Relocation answers **how to adjust encoded content** so that a reference works with the chosen layout or runtime placement.

Object code can contain an instruction or data field whose final value is unknown at assembly time. The object file can carry a relocation entry describing where an adjustment is needed, the relevant kind of calculation and associated information. The build-time linker lays out output content and applies the relocations it can complete. Some relocations are left for the dynamic loader, for example where runtime placement or a shared object matters.

**Illustrative arithmetic — not a real ISA encoding:** Suppose a fictional object has a reference field intended to contain an absolute virtual address. The chosen output layout places a function at virtual address 8,000 and the fictional relocation requires the address plus an offset of 4. The field becomes `8,000 + 4 = 8,004`.

```text
Before adjustment                 After adjustment

Reference field: [ unknown ]      Reference field: [ 8004 ]
Metadata: target + 4              target address: 8000
                                  offset:             4
```

For a second fictional illustration, suppose a branch mechanism measures displacement relative to a specified base of 1,020, and the target is 1,100. The required displacement is `1,100 - 1,020 = 80`. Do not apply this equation directly to real machine instructions: the exact base, scaling, sign, allowed range, instruction encoding and relocation semantics depend on the ISA and binary format. These invented values are not observed addresses, and neither example refers to physical RAM addresses.

### 5.4 Why relocation is necessary

Each translation unit can be prepared without knowing the complete layout of a final program. A linker may combine pieces in a different order, place them at different virtual offsets or connect them to libraries. Runtime placement can also vary. Relocation information allows the system to handle references that cannot be finalized earlier. Position-independent code and some relative references avoid the need for certain adjustments; they do not eliminate every possible relocation.

### 5.5 The build-time link output is not necessarily self-contained

Even when `main.o` and `math.o` are combined into an executable, standard libraries and other components can remain dynamic dependencies. Do not call that executable fully statically linked merely because the learner's `add` implementation is incorporated from an object file. This distinction is particularly important when packaging software for another machine.

## 6. Loading — from a disk artifact to an executing program

### 6.1 What a loader does

Loading is the set of operations that prepare a program image for execution. On a modern general-purpose operating system, the loader uses the executable format's metadata to establish a valid virtual memory layout and an entry point. The executable must be appropriate for the target platform and pass applicable access and format checks.

Consider a Linux ELF executable. ELF stands for Executable and Linkable Format. A program header describes information used during execution setup, including loadable segments. A section is a logical organization of file contents useful to linking and other tools; a segment describes execution-oriented memory mapping. The two concepts are related but not identical. A loadable segment can contain multiple sections. Lesson 05 will revisit artifact formats.

### 6.2 Conceptual Linux launch sequence

```text
User requests ./runtime_demo
             |
             v
Launcher establishes execution request
             |
             v
Kernel processes executable and prepares image
             |
             +----> executable segments / virtual mappings
             +----> initial stack and process-start information
             +----> dynamic interpreter, when specified
             |
             v
Dynamic linker/loader, if required
             |
             v
Application entry and C runtime initialization
             |
             v
main() --> add(7, 5) --> output --> termination
```

The diagram is a typical dynamically linked ELF application route, not a trace of every kernel action. On Linux a launcher commonly arranges a child process and requests `execve`. A successful `execve` replaces the program image of the calling process; it does not by itself create a new PID. Some launchers use different creation or optimization strategies. Other OS families have different APIs and loader implementations.

The executable entry point is not necessarily `main`. Startup code prepares the C runtime and calls `main` according to the platform's conventions. In a dynamically linked ELF launch, control can first be given to the dynamic interpreter before the executable's own entry point. Initialization details vary by implementation. The OS does not need to translate the C source again.

### 6.3 Mapping is not copying the entire file into RAM

A virtual mapping establishes a relationship between part of a process's virtual address space and a backing resource or memory allocation, with specified permissions. For example, a program may have executable code, readable constant data and writable data mapped differently. Memory for a zero-initialized region may be established without corresponding initialized bytes in the executable file.

```text
Simplified process virtual address space
+------------------------------------------+
| Stack and initial process information    |
| ...                                      |
| Shared-library mappings (if present)      |
| ...                                      |
| Writable data / zero-initialized regions |
| Readable constants                       |
| Executable code                          |
+------------------------------------------+
```

This is not an address map of a real system. The order, permissions and placement depend on the OS, architecture, executable and configuration. Demand paging can defer bringing pages into physical memory until they are needed. Address-space randomization can change placement between runs. File size therefore does not reveal actual RAM consumption or the exact runtime addresses of functions. A virtual mapping is not necessarily resident in RAM at every moment.

### 6.4 When loading fails

An incompatible executable format, denied execution permission, unavailable interpreter or missing required library can prevent startup. Some failures occur in the kernel's executable setup; others occur in the dynamic loader or runtime initialization after image replacement. Do not collapse all these into a single syscall failure. A user may see a shell or loader diagnostic and a nonzero status rather than normal program output. The precise message and status depend on platform and failure mechanism.

## 7. Static and dynamic linking — when connections are completed

### 7.1 Static linking at introductory depth

A build-time linker can incorporate relevant object code from an input object or selected members of a static library archive into the output artifact. The resulting output may still depend on other components. A fully statically linked native executable is a more specific case in which the conventional dynamic linkage of its libraries is not needed at startup. Even then it needs a compatible OS/ISA and may depend on files, configuration or services, and some applications can explicitly load additional code later.

### 7.2 Dynamic linking

A dynamically linked application can retain library dependencies and metadata in its executable rather than incorporating all the corresponding implementation. On Linux a dynamic linker/loader locates needed shared objects, maps them into the process and handles required runtime relocation and symbol binding. Some binding may be deferred until a function is first used; policies, relocation types, security settings and the implementation affect this behavior. Applications may also explicitly request a library after startup, which is different from an implicit startup dependency.

```text
Build time                         Startup / runtime

main.o + shared library             runtime_shared
        |                               |
        v                               +--> dependency metadata
Build-time linker                       |       |
        |                               |       v
        v                               |   dynamic loader
runtime_shared                          |       |
(metadata referring to library)         +<------+
                                        mapped shared code
```

Windows DLL-based linking similarly permits external implementations to be found when a module loads or when a program explicitly loads one later. The Windows executable format, import libraries and loader conventions differ from Linux ELF. Do not expect Linux `.so` filenames, `$ORIGIN`, `readelf` or Linux error messages to apply on Windows.

### 7.3 Practical comparison

| Consideration | Incorporating library code at build time | Using a shared library dependency |
|---|---|---|
| Artifact | Selected implementation included in output | Dependency information retained; implementation can be separate |
| Deployment | Can reduce some external native-library requirements | Requires suitable runtime libraries and search configuration |
| Updates | Usually rebuild/relink to incorporate a changed implementation | A compatible library can sometimes be replaced without rebuilding the caller |
| Memory and storage | Code may be duplicated between distinct artifacts | Read-only file-backed pages can potentially be shared across processes |
| Risks | Stale embedded code, larger outputs in some cases | Missing library, incompatible ABI/version, untrusted search paths |

There is no universal faster or smaller choice. Actual performance and memory effects require measurement. Production systems must control dependency versions, provenance, search paths and compatible interfaces; copying a random library from the internet is not a safe remedy.

### 7.4 Build-time discovery versus runtime discovery

A library directory supplied to the build-time linker is not automatically a runtime library search directory. For example, `-L.` helps the GNU link stage find a library in the current directory. A distinct runtime mechanism may still be required for the dynamic loader to locate it later. A deployment can therefore succeed in CI and fail on its target host. In the controlled ELF activity below, a runtime search path relative to the executable is recorded deliberately. This is a laboratory example, not a universal deployment configuration or authorization to modify global paths.

## 8. Guided practical activity — trace a build and distinguish failures

**Purpose:** Observe the artifacts and failure boundaries of the model from sections 3–7. This is lesson-level practice, not the module's formal lab or project.

### 8.1 Admission, prerequisites and safety

Use an authorized local **GNU/Linux environment with an already-installed GCC toolchain** and a POSIX-compatible shell. An approved Linux virtual machine or WSL environment is acceptable when already configured. `nm` and `readelf` are optional observation tools; if absent, skip their observations and use paper illustrations. Do not install anything to complete this lesson. Commands here were designed for a GNU/Linux ELF target, not PowerShell, native macOS or a native Windows compiler.

Use a new, private, empty sandbox directory under your existing approved learning workspace. Verify the working directory with `pwd` and its contents with `ls -a`. The file names below must be reserved for this exercise; never overwrite unrelated files. No administrator privileges, network access, system library edits, persistent environment changes or executable downloads are required. Use only the supplied code. Run one command at a time and check the result before continuing. Do not run stale artifacts after a failed build. Stop on unexpected errors, and record the limitation. If no approved toolchain exists, complete the paper alternative in section 8.8.

Check `gcc --version` and optionally `nm --version` and `readelf --version`. Confirm that the toolchain is appropriate for the local environment. Record only version and OS/architecture, not sensitive filesystem details. The symbols and output messages may differ with versions and distribution defaults.

### 8.2 Create and predict

Save the complete `main.c` and `math.c` from section 4.3 using an existing text editor. Read both files before compiling. Predict which file supplies `add`, which requires it and the expected output. Do not use unrelated files with similar names.

### 8.3 Observe each build stage

```bash
gcc -E main.c -o main.i
```

Expected: `main.i` is produced. It will commonly contain much more material than `main.c` because of the standard header. Inspect a small portion with your existing editor if desired; it is text. Do not edit it.

```bash
gcc -S main.i -o main.s
```

Expected: `main.s` is assembly text. Find the name `add` if present. Do not attempt to understand every instruction or memorize register names. No particular assembly listing is required.

```bash
gcc -c main.s -o main.o
gcc -c math.c -o math.o
```

Expected: both object files are generated. `math.c` was processed in one invocation through its applicable stages. These files are not ordinary readable source documents. Use `ls -l main.i main.s main.o math.o` to confirm that the artifacts exist. Do not infer the contents from their sizes.

Optional read-only observation on the newly generated objects:

```bash
nm main.o math.o
readelf -r main.o
```

Find the reference and definition for `add`. Typical GNU `nm` output includes a line with `U add` under `main.o` and a line ending with `T add` under `math.o`. Addresses and extra entries vary. In the tested default build, relocation output includes `add`; actual relocation types are target-specific. If these observations differ, do not manufacture them. Record the actual output and revisit whether compiler transformations or platform differences explain it.

### 8.4 Deliberately omit the provider at link time

Use a new output name so the failure cannot be confused with an old successful executable:

```bash
gcc main.o -o missing_add
```

Immediately after the command, in the same POSIX shell:

```bash
echo $?
```

Prediction: nonzero build status and a diagnostic about an undefined reference to `add`. The source already compiled to `main.o`. The failure is at the linking phase. Do not execute `missing_add` regardless of whether any file with that name appears.

Correct the link input list, using a different output name:

```bash
gcc main.o math.o -o runtime_demo
```

Confirm successful status, then execute the trusted, newly built program:

```bash
./runtime_demo
```

Immediately capture status:

```bash
echo $?
```

Expected output: `total=12`; expected execution status: `0`. Notice the difference between a successful build status and a successful execution status. One does not replace the other.

Optional metadata inspection:

```bash
readelf -l runtime_demo
```

Locate loadable segments in the program header listing; observe the presence of an interpreter entry if this executable has one. This is static metadata evidence, not a capture of the actual process memory mappings or physical page residency.

### 8.5 Deliberate compiler diagnostic

Create a separate disposable `bad_syntax.c` containing exactly:

```c
int main(void) { return 0 }
```

The semicolon following `return 0` is intentionally missing. Run:

```bash
gcc -c bad_syntax.c -o bad_syntax.o
```

Capture the status immediately with `echo $?`. Expected: compiler diagnostic and nonzero status. There is no successful object-generation result to link from this invocation. Compare this error with the previous undefined-reference error. Do not modify the valid program. Explain why adding `math.o` would not repair invalid C syntax.

### 8.6 Optional controlled dynamic-loader experiment (GNU/Linux ELF only)

This activity deliberately makes **one learner-created library in the private sandbox** temporarily unavailable. Never rename or remove system libraries. If the sandbox is shared with others, if another process might use these artifacts, if the toolchain is not approved, or if you cannot restore the library safely, skip this activity and use the paper alternative.

Build the provider as a shared object using a distinctive local name:

```bash
gcc -fPIC -shared math.c -o libruntime_l04_add_9f4a.so
```

`-fPIC` requests position-independent code appropriate for the target's shared-library workflow. `-shared` requests a shared-library output. Detailed position-independent code generation is outside the scope.

Build a new executable against that library:

```bash
gcc main.o -L. -lruntime_l04_add_9f4a -Wl,-rpath,'$ORIGIN' -o runtime_shared
```

Interpret the command gradually: `-L.` adds the current directory to the build-time library search, `-lruntime_l04_add_9f4a` requests the library with the matching conventional name, and `-Wl,` passes the comma-separated linker options to the link stage. The quoted `$ORIGIN` is preserved literally by the shell so that the ELF dynamic loader can interpret it relative to the executable's directory. Do not remove the quotes, substitute a shell variable or change global library search configuration. This example assumes the ordinary GNU/Linux dynamic linker and linker support for this token. Only trusted local files belong in this directory.

If `readelf` is available:

```bash
readelf -d runtime_shared
```

Look for a `NEEDED` entry naming the learner library and a runtime path entry (`RUNPATH` or `RPATH`) containing `$ORIGIN`. Do not continue with the missing-library experiment unless you have confirmed the intended dependency and the valid baseline execution. If `readelf` is unavailable, treat this optional experiment as paper-only.

```bash
./runtime_shared
```

Capture status with `echo $?`. Expected baseline: `total=12`, status `0`.

Confirm that the file `libruntime_l04_add_9f4a.so.saved` does not exist, that the `.so` file is the one you just created, and that no instance of the demo is still running. Rename only that file:

```bash
mv -i libruntime_l04_add_9f4a.so libruntime_l04_add_9f4a.so.saved
```

If prompted about an existing destination, decline and stop; do not overwrite anything. Verify the rename succeeded before proceeding. Execute the same trusted binary again, without rebuilding:

```bash
./runtime_shared
```

Capture status immediately with `echo $?`. Predicted result in the controlled environment: nonzero status and a loader diagnostic mentioning the missing learner library; no normal `total=12` output. If it succeeds unexpectedly, the expected failure is not established. Do not search for or remove copies elsewhere; record the discrepancy and restore your local file.

**Restore immediately, even if the result differs:** check that the original `.so` path is still absent, then run:

```bash
mv -i libruntime_l04_add_9f4a.so.saved libruntime_l04_add_9f4a.so
```

If a destination unexpectedly exists, decline the overwrite, retain both artifacts and stop for safe assistance. Confirm the intended library is restored. After successful restoration, rerun `./runtime_shared`, capture status and verify the normal result. If interrupted after the rename, resume with restoration before other activity. Do not alter global environment variables, install replacements, run `sudo`, or try to bypass loading checks.

This experiment distinguishes a successful build from a subsequent runtime dependency failure. It does not demonstrate every possible loader error, dynamic symbol binding order or the contents of process memory. Actual error status is implementation-specific; record the number observed instead of requiring a particular failure number.

### 8.7 Evidence table and interpretation

Complete the actual-result column yourself. The following are predictions, not a record of your execution.

| Case | Expected observation | Actual result / status |
|---|---|---|
| Preprocess, compile, assemble | `.i`, `.s`, `.o` generated | |
| Symbol inspection, optional | `add` reference in caller; definition in provider | |
| Link without provider | Nonzero status; unresolved `add` diagnostic | |
| Complete link | New executable; successful build | |
| Launch complete executable | `total=12`, status 0 | |
| Invalid source | Nonzero status; compiler diagnostic | |
| Shared-library baseline, optional | `total=12`, status 0 | |
| Local library unavailable, optional | Loader diagnostic; nonzero status | |
| Library restored, optional | `total=12`, status 0 | |

Label evidence as **observed**, **inferred**, or **paper/simulated**. Generated file existence and captured statuses are observations if collected. The roles of symbol resolution and memory mappings are explanations informed by the model; do not claim to have traced every relocation or kernel operation. Record the command, toolchain, expected behavior, actual result, diagnosis, corrective action and retest. Retain only sanitized artifacts and notes in the sandbox. No deletion of unrelated files is needed.

### 8.8 Paper-based alternative

If no approved Linux toolchain is available, draw two columns for `main.c` and `math.c`. For each, write the preprocessed/assembly/object roles, draw the `add` reference-to-definition arrow, then show the combined executable. Cross out `math.o` and predict the link result. Restore it on paper; draw a second route where the provider is a shared library. Cross out the runtime library, leaving the previously successful executable unchanged. Predict a startup failure and explain the difference. Label all outcomes as predicted. No installation or simulated command output is necessary. An unavailable environment does not prevent conceptual learning; actual execution evidence remains pending.

## 9. Diagnose the correct failure boundary

A useful first question when debugging is **what action was being attempted when the failure occurred?** Read the earliest relevant diagnostic rather than treating every message as a generic compilation error. Preserve the actual command, input artifacts, platform and exit status.

| Symptom | Likely boundary | Safe first check | Avoid |
|---|---|---|---|
| Missing included header | Preprocessing | Read include name and approved toolchain/header configuration | Randomly downloading a header |
| Invalid C syntax | Compilation proper | Locate the reported source line; check the preceding syntax too | Adding unrelated link libraries |
| Invalid assembly operand | Assembly | Confirm target ISA, input assembly and toolchain | Assuming all assembly is interchangeable |
| Undefined reference to `add` | Build-time link | Confirm provider object is present in the actual link command and has a suitable definition | Treating it as a runtime import error |
| Multiple ordinary strong definitions | Build-time link | Check which inputs define the name | Deleting unrelated object files |
| Required `.so` missing at startup | Dynamic loading | Confirm expected dependency, authorized packaged files and runtime search configuration | Editing system library directories or using untrusted binaries |
| Wrong executable format or architecture | Executable admission/loading | Check target metadata and approved host architecture | Renaming the file extension |
| Correct startup but wrong total | Application logic | Compare actual output with intended behavior using known input | Declaring success solely from status 0 |

These are likely origins, not guaranteed diagnoses from a message alone. Build systems can wrap several tools; library-related errors can occur at both build time and runtime; an application can fail after loading. Use the command and evidence to identify the phase. A successful compiler invocation establishes only the relevant build result, not correctness, performance, compatibility with all machines or production readiness.

### 9.1 Industry applications

**Software delivery:** CI compiles and links a service, then separate tests execute it. Publishing a build artifact should depend on both required build and test gates.

**Data engineering:** A Python database driver may include native components. If a required shared library is absent, an import can fail even though the Python source is valid. Diagnose the native dependency boundary before rewriting data pipeline logic.

**Machine learning:** Numerical libraries and model inference engines can use compiled components and external runtime libraries. A successful build on a development machine does not establish compatibility with the deployment environment. A production release needs appropriate target architecture, dependency versions, runtime validation and reproducibility evidence.

**Cloud and container engineering:** A build stage may contain the compiler and headers; the final runtime image may omit the compiler but still require compatible runtime libraries. A smaller image is useful only if its required startup and operational behavior are preserved. Container image engineering and ABI constraints are developed later in the curriculum.

## 10. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| The compiler always creates an executable directly. | A driver can coordinate multiple stages; early-stop flags can produce intermediate artifacts. |
| `#include` necessarily copies a library's machine code into the program. | It makes header material available during preprocessing; implementation and linkage are separate concerns. |
| An object file containing native instructions must already be runnable. | Relocatable objects may need linking and lack the executable image metadata required for normal launch. |
| An undefined symbol in `main.o` proves compilation failed. | An external reference can be intentional and resolved by later linking. |
| A linker only concatenates files. | Layout, symbol matching and relocation processing matter. |
| Every relocation is a physical RAM address replacement. | Relocations can adjust different kinds of encoded values, including relative offsets, using platform-specific rules. |
| Once the linker succeeds, all runtime dependencies are available. | Dynamic dependencies and platform constraints still matter at startup or later. |
| Loading always copies the entire executable into physical RAM. | Loading establishes mappings; demand paging and other mechanisms affect residency. |
| The first instruction is always the first line of `main`. | A platform's loader and runtime startup code can execute before `main`. |
| Dynamic linking always happens only after `main` begins. | Startup preparation and later binding/loading are distinct possibilities. |
| A fully static executable works on every computer. | ISA, executable format, OS interfaces and other dependencies still constrain execution. |
| The native pipeline is how all languages must run. | Other implementations use bytecode, interpretation, JIT, AOT and combinations. |

## 11. Independent practice and mastery verification

Attempt the exercises before reading the checkpoints. Use paper if native tools are unavailable.

### Exercise 1 — Artifact sequence

Starting with `main.c`, list the four conventional build stages and an example artifact from each. Add the loading and execution phases. Explain which stage first produces the `.o` in the explicit GNU workflow and which stage creates the final executable. Draw the boundary between files and the running process.

### Exercise 2 — Missing provider

A file `report.c` declares and calls `calculate`; another file `calculate.c` defines it. Both compile to object files. Predict the outcome of linking `report.o` alone when no other input supplies `calculate`. Draw the smallest correct conceptual link input list. Explain why the presence of a declaration did not guarantee link success.

### Exercise 3 — Relocation arithmetic

In a fictional absolute-address model, the target virtual address is 4,200 and the addend is 12. Compute the adjusted field. In a fictional displacement model, the target is 900 and the specified base is 940. Compute the displacement and interpret its sign. Explain why neither result is a real machine relocation encoding.

### Exercise 4 — Rebuild only the changed caller

In the approved sandbox after the successful guided run, change `add(7, 5)` in the learner-created `main.c` to `add(13, -4)`. Predict the output before executing. Leave `math.c` unchanged. If the existing `math.o` is from the same compatible build context, use:

```bash
gcc -c main.c -o main.o
gcc main.o math.o -o runtime_demo
./runtime_demo
```

These commands intentionally replace your own prior build artifacts. Confirm successful status after each build before executing the new artifact. Record stdout and status. Explain why changing the caller did not require changing the provider's definition; in real projects dependencies determine whether object reuse is valid. If working on paper, write the predicted result instead of claiming an actual run.

### Exercise 5 — Failure investigation

For each scenario, classify the likely stage, name one item of evidence and identify one safe next action: (a) missing C semicolon, (b) `add` undefined at link time, (c) a required library unavailable at launch, (d) successful launch producing an incorrect total, (e) an executable for a different ISA fails to start directly. Explain why reinstalling the entire toolchain is not a justified first response.

### Checkpoints — open after attempting

1. Preprocessing → `main.i`; compilation proper → `main.s`; assembly → `main.o`; linking → executable. Loading prepares the process image, and execution produces behavior. Intermediate files may not be written in other workflows.
2. Ordinary link fails with the missing symbol; include the compatible `report.o` and `calculate.o` plus appropriate required library inputs. A declaration does not supply the implementation.
3. `4,200 + 12 = 4,212`; `900 - 940 = -40`, indicating the target is behind the specified base in this invented model. Actual relocation formulas and encoding rules depend on target and relocation type.
4. `13 + (-4) = 9`; expected output `total=9`, status 0 on normal completion. The function contract and provider have not changed. Successful reuse still assumes artifact compatibility.
5. Respectively compilation proper, build-time linking, dynamic loading, application logic, and executable format/ISA admission. Check source diagnostic, provider/link inputs, declared library dependency and packaging, actual input/output, and target metadata. Investigate the smallest relevant boundary first.

### Knowledge assessment

Answer without notes, using your own words.

| ID | Question |
|---|---|
| Q01 | What is the difference between compilation proper and the full conventional C build workflow? |
| Q02 | What does preprocessing do? Does including a header prove the linked implementation exists? |
| Q03 | Explain the difference between a translation unit, an assembly file and an object file. |
| Q04 | Why can `main.o` refer to `add` even though its implementation is in `math.o`? |
| Q05 | What is symbol resolution, and what does a relocation entry help a linker or loader do? |
| Q06 | Why can an undefined reference be acceptable in a relocatable object but fatal in an ordinary executable link? |
| Q07 | Draw an executable's path from disk to its process image and explain why loading is not compilation. |
| Q08 | Why is a virtual mapping different from having the whole executable resident in physical RAM? |
| Q09 | Why might a shared-library dependency be required even after the build succeeds? |
| Q10 | Is the first instruction necessarily part of `main`? Why? |
| Q11 | Given a compiler diagnostic, an undefined reference and a missing shared library, classify each failure and give one safe first check. |
| Q12 | If a build and launch both succeed, what remains to establish correctness? Give an example. |

**Self-check guide:** Q01–03: four stages, preprocessing and artifact roles; Q04–06: external declaration, definition, symbol matching, relocation and deferred references; Q07–10: process mappings, loader/runtime startup, residency and dynamic dependencies; Q11: correct phase and safe diagnostic; Q12: compare observed behavior with a specification or expected output, including relevant negative tests. Revisit sections 3–9 to repair weak answers. Explain the mechanisms rather than memorize these short cues.

### Lesson-level mastery checklist

- [ ] I can draw the native build sequence and label every artifact.
- [ ] I can explain separate compilation and why an object can contain an unresolved external reference.
- [ ] I can distinguish symbol resolution from relocation without claiming a universal machine encoding.
- [ ] I can distinguish build-time linking, loading and dynamic linking, including startup versus later binding.
- [ ] I can explain virtual mappings, entry point and runtime initialization at foundational depth.
- [ ] I can identify and safely investigate a compilation, link and missing-library failure.
- [ ] I completed the five independent exercises and corrected incorrect answers.
- [ ] I can state which evidence I observed, which is inferred and which is paper-only.

Suggested self-assessment: answer at least 10 of the 12 questions accurately and explain Q05, Q07, Q09 and Q11 correctly. This is a formative learning check, not a substitute for the module's final assessment. If a critical misconception remains, revisit the matching section, draw a different example, and attempt the question again without notes. If optional native observation is unavailable, record it separately; do not represent conceptual understanding as an actual execution test.

## 12. Learning notes, retention and next lesson

In `learning-notes.md`, record the lesson filename, your own definitions of translation unit, symbol, relocation, linking, loading and dynamic linking, and a diagram of both the complete build and the missing-library case. Write one initially incorrect belief, the corrected explanation, the evidence supporting your correction and any remaining questions. Keep your build commands and results only if you actually ran them. Use this model later when investigating build logs, native dependency failures or deployment differences.

**Key takeaway:** Building translates and connects components into an artifact. Loading prepares that artifact in a process, and dynamic linking can complete additional connections at startup or later. A successful outcome at one boundary does not prove success at the next.

The next scheduled lesson, `05-executables-object-files-and-shared-libraries.md`, will compare the roles and formats of native artifacts in more detail. Retain the distinction between an object file, an executable image and a library; do not start the next lesson until you can explain the current model independently.
