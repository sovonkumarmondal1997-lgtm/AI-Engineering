# Lesson 11 — GPU Drivers, CUDA, ROCm and Compute Runtime Layers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `11-gpu-drivers-cuda-rocm-and-compute-runtime-layers.md`

---

## 1. Purpose, prerequisites and learning outcomes

In lessons 01–10, you learned what a GPU does, how logical work reaches execution units, how memory affects computation, and why specialized matrix hardware and numerical formats can accelerate AI operations. A GPU, however, does not understand a request such as “multiply these matrices” merely because it is connected to a computer. Software must express the work, prepare data, select an implementation, establish access to the device and arrange execution.

This lesson explains the software layers that connect an application to an accelerator. Its central engineering question is: **What must be true for a particular application to execute a particular operation on a particular GPU?**

Hardware presence, driver availability, compute capability, a development toolkit, an accessible runtime and a GPU-enabled framework are related but distinct conditions. A successful observation at one layer does not establish success at every other layer.

### 1.1 Prerequisite recall

| Prior knowledge | Why it matters here |
|---|---|
| Module 01: hardware, operating systems and applications | Distinguishes physical components from software |
| Module 07: devices, interfaces, firmware and system boot | Explains device discovery and initialization |
| Module 08: processes and OS resource management, if studied | Explains protected execution and resource ownership |
| Module 12: program and runtime foundations, if studied | Helps distinguish building a program from running one |
| Lesson 02: integrated and discrete GPUs | Explains memory placement and device differences |
| Lessons 04–07: execution resources, memory and transfers | Explains what runtime requests ultimately accomplish |
| Lessons 08–10: matrix work, specialized units and precision | Explains why operators need compatible implementations |

No programming, GPU ownership, software installation or cloud account is required. If terminal practices from module 11 are unfamiliar, choose the paper-only route. Refresh earlier concepts instead of using privileged commands.

### 1.2 Learning objectives

By the end, you should be able to:

1. Draw and explain the hardware-to-application compute stack.
2. Distinguish device firmware, kernel-mode and user-mode drivers, APIs, runtimes, SDKs, compilers, libraries and frameworks.
3. Describe CUDA and ROCm/HIP without treating their terminology or binaries as interchangeable.
4. Trace a matrix multiplication request from an application to GPU execution and back.
5. Explain build-time versus runtime dependencies and architecture-specific compiled code.
6. Interpret a driver-reported CUDA version without inferring toolkit installation or framework compatibility.
7. Build a version-specific compatibility record and distinguish supported, unsupported and unknown conditions.
8. Diagnose synthetic device-visibility, library-loading, architecture-target and framework-build problems using safe observations.
9. Explain compatibility, reproducibility, security, maintenance and cost trade-offs.

### 1.3 Scope and evidence boundaries

This is a foundational architecture lesson, not an installation tutorial. We will not write kernels, compile GPU programs, configure containers, change drivers, alter security settings or execute GPU workloads. The next lesson introduces logical kernels, threads, blocks and grids. Later disciplines teach development and production deployment.

Use the module's evidence labels: **SPEC** for published specifications or documented support statements, **EST** for derived estimates with assumptions, **SIM** for synthetic records and their calculated consequences, **OBS** for direct authorized observations, and **UNKNOWN** for missing evidence. All invented configurations, timings, error descriptions and exercises in this lesson are SIM. They are not diagnostic outputs from a real computer.

---

## 2. Why a GPU needs a software stack

### 2.1 From a mathematical intention to a hardware operation

Suppose you want to compute the first output cell of the matrix product introduced in lesson 08:

\[
C_{11}=(1\times5)+(2\times7)=19.
\]

You understand the arithmetic, but the computer must also know where the operands are stored, what numerical representation they use, which instruction implementation is available, where the output should be written, and when the result is safe to read.

A software stack is a collection of cooperating layers, each responsible for part of this transformation. A layer provides a higher-level interface to the layer above it and uses lower-level facilities to perform its responsibilities. This separation is an engineering abstraction, not a promise that every implementation has exactly one component at each level.

Consider a library desk. A reader requests a book by title, the catalogue identifies the book and its location, an authorized worker retrieves it, and the reader receives it. The reader does not need to know the shelf's construction. Similarly, a framework user can request matrix multiplication without directly describing GPU register allocation. Unlike the analogy, a real GPU system uses precise binary instructions, memory addresses, permissions, scheduling and synchronization.

### 2.2 The conceptual stack

```text
USER SPACE — ordinary application environment
+----------------------------------------------------------+
| Application / model logic                                |
| Example intention: calculate a matrix product             |
+-----------------------------+----------------------------+
                              |
+-----------------------------v----------------------------+
| Framework and backend selection                          |
| Tensor operations, device selection, dispatch policy      |
+-----------------------------+----------------------------+
                              |
+-----------------------------v----------------------------+
| Operator implementations / compute libraries             |
| Matrix multiplication, numerical routines, custom kernels |
+-----------------------------+----------------------------+
                              |
+-----------------------------v----------------------------+
| Compute API, runtime and user-mode driver components      |
| Allocation, code loading, submission, completion tracking  |
+-----------------------------+----------------------------+
                              | protected OS interfaces
==============================|=============================
KERNEL SPACE / PRIVILEGED SYSTEM SERVICES
+-----------------------------v----------------------------+
| OS kernel and kernel-mode driver components              |
| Device access, mappings, resource management, isolation   |
+-----------------------------+----------------------------+
                              | device-specific interfaces
+-----------------------------v----------------------------+
| GPU hardware and device firmware                         |
| Command processors, execution units, caches, memory       |
+----------------------------------------------------------+
```

**Reading the diagram:** The arrows represent logical requests and dependencies, not the physical path followed by every byte. Responses, status and completion information travel back through relevant interfaces. User-mode software may submit work through previously established mapped queues; it need not enter the OS kernel for every arithmetic operation. Some applications directly use a compute API without a framework or a separate mathematics library. Some frameworks generate their own device code.

The toolkit and compiler are intentionally not drawn as mandatory steps between each layer. They are development facilities that can produce code used later, and in some implementations participate in compilation while a program runs.

### 2.3 What each layer contributes

| Component | Responsibility | What its existence alone does not establish |
|---|---|---|
| Hardware | Executes supported instructions and moves data | Appropriate software is installed |
| Firmware | Low-level device control and initialization | The OS driver is working |
| OS/kernel driver | Manages access and device-related resources | A compute framework can use the GPU |
| User-mode driver | Supplies device-facing interfaces in application space | Every runtime version or operator is supported |
| Compute API/runtime | Expresses memory and execution requests | A particular model or shape is supported |
| Toolkit/SDK | Supplies development facilities | The application loaded those facilities |
| Library | Implements reusable numerical operations | Its fastest implementation was selected |
| Framework | Provides higher-level tensor/model abstractions | All operations run on GPU |
| Application | Defines workload and consumes results | Results are correct, fast or affordable |

---

## 3. Hardware, firmware and operating-system device drivers

### 3.1 Hardware and firmware

Hardware is the physical accelerator. Its execution units, memory interfaces and command processors have a specific architecture. Firmware is software associated with the device that helps initialize or control certain low-level functions. Depending on the product, firmware may reside in device storage, be provided by the system, or be loaded by a driver. Firmware and a device driver are not the same component.

For a conventional discrete GPU, the system can discover a PCIe device and identify its vendor and device characteristics. Discovery is not proof that all functions are usable. A graphics driver might support displaying a desktop but the compute stack needed for an ML application may be missing or unsupported. On an integrated accelerator, the enumeration and access paths can differ from the conventional add-in PCIe GPU.

### 3.2 What the OS contributes

The operating system manages processes, resource ownership, protection, memory and device access. It mediates interactions among applications that may share the same accelerator. The OS and driver can arrange mappings for CPU and device memory, manage context-related resources, receive completion notifications or errors, and enforce access rules. The exact division of work between firmware, hardware, kernel and user-mode software varies.

A process should not have unrestricted access to another process's device allocations. A virtual address used by one process cannot be assumed to refer to memory owned by another. The isolation facilities available depend on the platform, driver and device. Physical proximity or shared physical RAM does not remove permission or synchronization requirements.

### 3.3 Kernel-mode versus user-mode driver components

A **kernel-mode driver** (KMD) operates with OS-level privileges and provides protected device access. A **user-mode driver** (UMD) provides facilities in an application's environment, often including interfaces for preparing and submitting work. A driver can consist of more than one component; a displayed version may describe only one part of it.

```text
Application process A                  Application process B
       |                                        |
       v                                        v
User-mode compute components           User-mode compute components
       |                                        |
       +--------------- OS interfaces ----------+
                              |
                    Kernel-mode services
                    permissions / mappings
                              |
                    Device execution contexts
                         A            B
                              |
                        Physical GPU
```

This is a conceptual isolation model. Contexts are logical execution and resource-management constructs; the diagram is not a guarantee of physical partitioning or complete security isolation on every accelerator. An authorized scheduler or administrator controls access on managed equipment.

**Platform distinctions:** Linux GPU drivers may use kernel facilities such as DRM (Direct Rendering Manager), with driver-specific compute interfaces. Windows WDDM (Windows Display Driver Model) is an example of a system architecture with user-mode and kernel-mode graphics driver components. Compute-specific driver models also exist. macOS provides its own system-integrated graphics and compute facilities, such as Metal. Do not assume Linux device nodes, Windows drivers or a CUDA runtime are universally applicable.

### 3.4 What happens when a driver is absent or incompatible?

Possible observations include an enumerated device with no usable compute interface, an initialization failure, a missing library, a device excluded from the application's view, or an error while submitting work. None automatically proves hardware damage. Conversely, a functioning driver does not establish an application's entire dependency chain.

Do not treat driver reinstallation as a default diagnostic. Changing a driver may affect desktop graphics, other applications, managed workloads, security qualification and the ability to boot or recover. Record the symptom and establish the failing layer first; any actual changes belong to a later authorized maintenance procedure.

---

## 4. APIs, runtimes, libraries and frameworks

### 4.1 API: the contract

An API (application programming interface) describes how software requests a service: available functions, accepted arguments, result types, error conditions and other semantics. An API is a contract, not the hardware itself. For a compute API, example responsibilities include discovering devices, requesting memory allocations, scheduling copies, submitting device code and waiting for completion.

An ABI (application binary interface) is a related but different concept: it concerns how compiled software communicates at binary level, including calling conventions, symbol names and data representation. Two software versions can expose similar source-level APIs yet differ in their binary compatibility. A library-loading failure can occur before any GPU computation begins.

### 4.2 Runtime: the executing support layer

A compute runtime implements or coordinates services that a running application needs. It may select a device, create or use an execution context, allocate memory, load device code, arrange execution, and report errors. It works with lower-level components and the OS to do this. A runtime is not simply a compiler, and neither is a substitute for the physical accelerator.

A CPU application can submit a request and continue other work while a GPU processes it. This is asynchronous execution awareness from lesson 07. The application must establish completion and the correct ordering before consuming results. Submission success alone does not prove the operation completed correctly; some errors are reported only when completion is checked.

### 4.3 Library: reusable implementation

A numerical library provides tested implementations of common operations. For example, matrix multiplication can be implemented by many different algorithms. An optimized library may choose an implementation based on input sizes, layouts, numerical formats, workspace limits and GPU architecture.

A library can include already-compiled device code. It may also use a runtime compiler, directly dispatch through a driver interface, or delegate to other libraries. It does not have to be a single file. Library support for a device does not mean every operation has an implementation for every combination of shape, format and layout.

### 4.4 Framework: a higher abstraction

A framework such as PyTorch offers higher-level objects and operations for numerical computing and AI. A tensor is an array-like collection of values with a shape and data type (lesson 08). A framework backend is the part responsible for implementing operations for a particular execution environment, such as CPU or a supported accelerator stack.

When a framework receives a matrix multiplication request, it can choose an operator implementation, call a library, launch its own precompiled device code, or generate code. The exact path is workload- and build-dependent. Some software explicitly falls back to CPU for certain operations; other software raises an error. Never assume that fallback occurs silently or that every tensor resides on GPU.

### 4.5 Application: defines the problem

The application determines the workload, inputs, expected output, required quality, latency target and resource budget. A framework may be fully usable for one operation but an application's model still fails because of unsupported operators, insufficient memory, incompatible input shapes, or application logic.

| Question | Most relevant layer to investigate first |
|---|---|
| Which device is enumerated? | OS/device inventory |
| Is a compatible compute driver present? | Driver and platform |
| Can the application load its runtime library? | Application environment and runtime |
| Does the package include GPU support? | Framework build |
| Can the matrix operation use a specialized unit? | Operator/library, architecture and format |
| Is the result correct for the intended use? | Application quality verification |

These are starting points, not exclusive root causes. Evidence may require moving between layers.

---

## 5. CUDA: NVIDIA's computing ecosystem

### 5.1 What CUDA means

CUDA is NVIDIA's platform and programming model for parallel computation on supported NVIDIA GPUs. In ordinary conversation, “CUDA” may refer to the platform, a programming interface, the CUDA Toolkit, a runtime version, or a framework built for CUDA. Those meanings are not interchangeable.

| CUDA-related component | Role |
|---|---|
| NVIDIA GPU | Hardware executing supported device instructions |
| NVIDIA driver components | Device access and lower-level CUDA interfaces |
| CUDA Driver API | Lower-level interface for device/context/module and execution facilities |
| CUDA Runtime API | Higher-level convenience interface for common CUDA programming operations |
| CUDA Toolkit | Development tools, headers, runtime and library components for building CUDA software |
| `nvcc` | Compiler driver for building CUDA C/C++ and associated device code |
| cuBLAS | Numerical linear algebra library, including matrix operations |
| cuDNN | Deep-learning operation library, subject to its own support and release requirements |
| Framework CUDA build | Framework binaries and dependencies prepared to use CUDA |
| NVIDIA SMI | Monitoring and management utility; not a compiler or framework |

The CUDA Runtime API is built on lower-level CUDA Driver API facilities. Some applications use the Driver API directly or combine both. The Toolkit is a distribution of development components; packaging and installation boundaries can vary. A driver installation and a Toolkit installation are different facts, even when an installer offers both.

### 5.2 Conceptual CUDA execution path

```text
Model/application
       |
Framework with CUDA backend (if used)
       |
cuBLAS / other implementation / generated device code
       |
CUDA Runtime API and/or Driver API
       |
NVIDIA user-mode and kernel-mode driver facilities
       |
Supported NVIDIA GPU
       |
SM execution units, memory and completion status
```

A supported operation may use general arithmetic or Tensor Cores as discussed in lesson 09. Merely selecting a CUDA device does not force the use of Tensor Cores, establish a particular precision, or guarantee the fastest execution path.

### 5.3 Compute capability: architecture, not a software release

NVIDIA uses **compute capability** to classify GPU architectural features and instruction support. It has major and minor components, such as 7.5 for a Tesla T4. It is not the Toolkit version, not the driver version and not a measure of TFLOP/s. An application may need device code compiled for an appropriate target architecture or a compatible intermediate-code path.

A compiler target such as `sm_75` names a device-code target. A version such as CUDA 12.x describes a software release family. The two numbers do not need to match, and the fact that one number is larger than another does not establish compatibility.

### 5.4 The meaning of NVIDIA SMI CUDA reporting

NVIDIA SMI can report the installed kernel-mode driver version and a CUDA user-mode driver version, reflecting the CUDA version supported by the driver. Older output commonly uses the labels `Driver Version` and `CUDA Version`. Newer documented reporting also uses `KMD Version` and `CUDA UMD Version`; older field names have been marked deprecated in newer documentation. Interpret the labels for the installed utility version, rather than assuming one permanent output layout.

**The displayed CUDA interface version is not a direct inventory of the separately installed CUDA Toolkit, compiler or application-loaded runtime.** A computer can report CUDA support while lacking `nvcc`. A prebuilt GPU application can also run using compatible bundled runtime libraries without a separately installed full development toolkit.

Do not infer that a framework compiled with an older runtime is broken merely because a driver reports a newer supported interface. Compatibility has documented rules and exceptions, discussed in section 8.

---

## 6. ROCm and HIP: AMD's computing ecosystem

### 6.1 What ROCm means

ROCm is AMD's software platform for supported accelerated computing environments. It includes development facilities, runtimes, numerical libraries, debugging and profiling components, and integration with supported AI frameworks. Its available components and supported device/OS combinations depend on the release and distribution.

HIP (Heterogeneous-computing Interface for Portability) is a programming interface and kernel language used within this ecosystem. It supports writing heterogeneous applications with portable source-code concepts across supported AMD and NVIDIA targets. Portability is not automatic compatibility for every application. Code, build configuration, dependencies and target-specific behavior may require changes and validation.

| ROCm-related component | Role |
|---|---|
| Supported AMD accelerator | Executes supported device instructions |
| AMD driver components | Hardware access, resource management and OS integration |
| HIP runtime and API | Device discovery, memory and execution facilities |
| Lower-level ROCm runtime services | Platform-specific execution and queue facilities, for example on supported Linux stacks |
| ROCm SDK / compiler toolchain | Development headers, tools, code compilation and libraries |
| `hipcc` | Compiler-driver utility in supported HIP toolchains |
| rocBLAS / hipBLAS | Linear algebra implementations or interfaces |
| MIOpen | Deep-learning operation library |
| Framework ROCm build | Framework prepared with compatible AMD compute dependencies |
| AMD SMI | Device management and monitoring utility on supported environments |

### 6.2 Conceptual ROCm execution path

```text
Model/application
       |
Framework with ROCm/HIP backend (if used)
       |
rocBLAS / hipBLAS / other implementation / device code
       |
HIP and relevant lower-level runtime facilities
       |
AMD user-mode / kernel-mode device services
       |
Supported AMD GPU
       |
CU execution units, memory and completion status
```

The diagram is a logical abstraction for an AMD-targeted workload. A particular platform may use a different internal decomposition, and some libraries take alternative paths. AMD ROCm support must be checked for the exact product family, hardware architecture, OS and software release. A graphics-capable AMD product is not automatically an eligible ROCm compute device for all releases.

### 6.3 Architecture targets and source portability

AMD toolchains use architecture-target identifiers, often of the form `gfx...`. For example, `gfx942` identifies an architecture target associated with CDNA 3 MI300-series devices. This is not a ROCm release number, and target support must be checked for the exact product and package.

HIP can expose similar source-level abstractions to CUDA, including device memory, work submission and groups of logical threads. This does not make compiled NVIDIA device binaries executable on an AMD GPU. A portable source program needs an appropriate target build and compatible libraries. Architecture-specific operations and performance expectations must be revalidated.

### 6.4 CUDA versus ROCm

| Dimension | CUDA ecosystem | ROCm/HIP ecosystem |
|---|---|---|
| Principal vendor stack | NVIDIA | AMD |
| Example compute interface | CUDA Runtime API / Driver API | HIP runtime API and associated lower-level services |
| Example developer compiler driver | `nvcc` | `hipcc` |
| Example matrix library | cuBLAS | rocBLAS / hipBLAS |
| Example deep-learning library | cuDNN | MIOpen |
| Target naming example | `sm_75` | `gfx942` |
| Example inventory utility | NVIDIA SMI | AMD SMI |
| Compatibility assessment | GPU, OS, driver, runtime, target, package and operation | GPU, OS, driver/firmware, runtime, target, package and operation |

This is a functional comparison, not a statement that each component has an exact counterpart, identical API, identical version scheme or equal performance. Other ecosystems exist, including Apple's Metal and Intel compute stacks. Their availability depends on their own product and framework support.

---

## 7. Build time, runtime and device code

### 7.1 Building software versus using it

A **compiler** translates source code into an executable representation. A **toolkit** or **SDK (software development kit)** supplies tools and resources for developing applications. Building a program can require compiler tools, development headers, compatible target options and libraries. Running the resulting program may require only a subset of those development components, provided its actual runtime dependencies and driver support are satisfied.

```text
BUILD TIME (developer or package producer)
Source code + headers + target architecture + compiler
                       |
                       v
        Host executable / libraries + device code
                       |
                       v
              Packaged application

RUNTIME (target machine)
Packaged application + required runtime libraries
                       |
              Compatible device driver
                       |
              Supported GPU architecture
                       |
              Execution and result validation
```

An application can ship with compiled implementations. Some frameworks distribute binaries with runtime libraries included in the package or supplied by dependent packages. Therefore a full system-wide toolkit may not be needed merely to use a prebuilt package. Developing custom extensions, compiling device code or using a specific runtime-compilation path can impose additional requirements. Always check the actual distribution and workload rather than assume one packaging model.

### 7.2 Native binary and intermediate code

A native device binary encodes instructions suitable for a particular hardware target or a documented compatible target family. Intermediate code describes computation in a representation intended for further translation. In CUDA, PTX (Parallel Thread Execution) is a virtual instruction-set representation, while cubin is a GPU binary format. A package can contain code for multiple targets and intermediate representations. Depending on the package and driver, compatible PTX may be compiled into native code when the application runs (just-in-time compilation, or JIT).

JIT is not a universal fallback: the package must include appropriate code, the driver must understand its representation, and the target must be supported. The runtime may fail if a suitable device image cannot be loaded. AMD-targeted programs likewise need suitable target code or a supported compilation path, but do not assume CUDA's PTX rules apply to AMD's code objects.

### 7.3 Worked scenario — a prebuilt framework

**SIM:** An authorized workstation has a supported GPU and compatible driver. A prebuilt framework package provides its required runtime dependencies and appropriate GPU code. No separately installed full Toolkit is observed, and `nvcc` is unavailable in the current environment.

Reasoning:

1. Lack of an accessible compiler is evidence about that compiler invocation, not proof of the absence of every compute library.
2. The framework may still be able to load its prebuilt operators, if all required dependencies and device support are satisfied.
3. A custom extension requiring compilation may fail until the development environment is properly provisioned.
4. Actual execution and correctness remain unverified unless there is suitable authorized evidence. No such test is required in this lesson.

The correct engineering conclusion is conditional, not “CUDA is absent” or “everything works.”

### 7.4 Dependency loading and process environments

A program can load shared libraries at startup or when a feature is first used. It may use a different environment from another program on the same machine. Two framework packages can depend on different runtime versions. A terminal may select a compiler from one installation while a framework loads libraries from another environment. This is why version records should refer to a specific process, package, executable or observation context.

If a required library fails to load, possible causes include an absent dependency, an incompatible binary interface, a package/environment selection error or a platform mismatch. Installing a random similarly named library is not a safe or evidence-based response. Preserve the approved environment and consult the responsible owner or official package requirements.

---

## 8. Compatibility reasoning: a chain of conditions

### 8.1 Compatibility is relational

Compatibility is not a single version number. A support decision is about a particular combination of components and an intended operation. A driver that supports a particular compute API version may not support every newer feature. A toolkit that can build for an architecture does not prove that a particular distributed framework package includes that target. An OS support statement for one GPU family cannot be transferred to another without evidence.

| Check | What to record | Typical question |
|---|---|---|
| H: hardware | Exact GPU model, architecture/target, physical or virtual device | Is this device within the documented scope? |
| O: OS | OS release, CPU architecture, kernel/guest boundary where relevant | Is this platform supported for the chosen release? |
| D: driver/firmware | Relevant versions and support relationships | Can required interfaces be provided? |
| R: runtime/libraries | Actual required or loaded versions, dependency source | Are required interfaces and binary dependencies compatible? |
| B: build | Framework/package version, backend and device-code targets | Does the package provide an implementation for this device? |
| V: visibility/access | Process-visible device, policy and authorization | Can this process access the intended device? |
| W: workload | Operator, shape, format and memory/resource requirements | Is this particular work supported within its constraints? |

Use **SUPPORTED**, **UNSUPPORTED**, **UNKNOWN** or **N/A** for each applicable row. SUPPORTED means an exact documented condition is established for the defined scope, not that the program has run. UNSUPPORTED means a documented exclusion or a clear failure of a defined requirement. UNKNOWN means the information is missing, ambiguous, or the support evidence is insufficient. N/A applies only to requirements that genuinely do not apply, such as a development compiler for an entirely prebuilt execution route.

For a necessary condition that is UNSUPPORTED, reject the proposed execution route. When no necessary condition is known to fail but one is UNKNOWN, withhold approval pending evidence. If all applicable documented conditions are SUPPORTED, the route is a **documented candidate**, not a verified working deployment. Actual execution, output correctness and performance are separate evidence levels.

### 8.2 CUDA compatibility models

- **Backward compatibility:** a newer suitable driver can generally support applications built with older CUDA releases, within documented GPU and software support boundaries.
- **Minor-version compatibility:** supported CUDA release families allow certain newer minor-release applications to run with an adequately new driver from the same major family. Minimum driver requirements, feature limitations, target-code requirements and JIT restrictions still apply.
- **Forward compatibility:** selected configurations can use a documented compatibility package and supported GPU/platform combinations to enable newer CUDA user-space software on an older base driver. This is not general permission to mix arbitrary versions, and not an instruction to install anything here.

For example, an application requesting a newer driver-dependent feature may fail even when a minor-version compatibility rule permits other applications in that release family to execute. A PTX JIT path can impose a newer driver requirement than a prebuilt native-code path. Consult the applicable release guidance rather than comparing version strings as decimal numbers.

### 8.3 ROCm compatibility models

ROCm release-specific support information connects exact devices and targets with supported operating systems, driver/firmware combinations, runtime components and libraries. Framework distribution requirements add further constraints. Support may differ across Linux, native Windows and WSL2 (a Linux environment on Windows). Support for one HIP SDK component does not automatically establish support for an entire ROCm framework stack on that platform.

A missing GPU in a selected support table has two possible interpretations: if the table explicitly defines a complete supported set and excludes the exact GPU, treat the proposed configuration as unsupported within that scope; if the table is incomplete, intended for another product family, or the GPU identity is uncertain, classify support as unknown and find the relevant documentation. Neither conclusion implies hardware damage.

### 8.4 A paper-only compatibility matrix

The following table is wholly synthetic. Labels D-A, R-B and Build-C stand for hypothetical versions, not real vendor version numbers or recommendations.

| Condition | Case A | Case B | Case C |
|---|---|---|---|
| H: exact architecture documented | SUPPORTED | SUPPORTED | SUPPORTED |
| O: exact OS documented | SUPPORTED | SUPPORTED | SUPPORTED |
| D: driver meets requirements | SUPPORTED | SUPPORTED | UNKNOWN |
| R: required runtime libraries | UNKNOWN | SUPPORTED | SUPPORTED |
| B: appropriate framework backend | UNKNOWN | UNSUPPORTED (CPU-only) | SUPPORTED |
| V: authorized visibility | SUPPORTED | SUPPORTED | SUPPORTED |
| W: requested operator and resource budget | UNKNOWN | UNKNOWN | SUPPORTED |
| Decision | Pending evidence | Reject GPU route | Pending driver evidence |

Case A resembles the roadmap's visible device/driver scenario; framework support and toolkit availability must be recorded separately. Case B does not become viable just by having a working GPU driver. Case C needs a driver check, not immediate driver replacement. In all three, actual GPU execution is unverified.

### 8.5 Record version identity correctly

| Version or identity | Example of meaning | Not interchangeable with |
|---|---|---|
| GPU architecture target | Compute capability or `gfx...` target | Driver or Toolkit release |
| Kernel driver version | Installed kernel-side component | Framework version |
| CUDA UMD / interface version | Driver's CUDA support indicator | Installed compiler version |
| Toolkit version | Development distribution or compiler release | Runtime actually loaded by a process |
| Runtime/library version | Component needed or loaded by an application | Driver version string |
| Framework version and build | Package release plus backend/target properties | Hardware presence |
| OS release and environment | Native OS, guest, container or virtual environment | Host machine configuration alone |

When a version is written as `12.10` or `12.9`, those are release identifiers, not decimal quantities. In a conventional major/minor numbering scheme, minor release 10 follows minor release 9; that ordering alone gives no compatibility result. Use the vendor's versioning semantics and support matrix.

---

## 9. Trace a GPU matrix multiplication request

### 9.1 End-to-end conceptual trace

Use the matrices from lesson 08:

\[
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad
B=\begin{bmatrix}5&6\\7&8\end{bmatrix}.
\]

The mathematically expected output is:

\[
C=\begin{bmatrix}19&22\\43&50\end{bmatrix}.
\]

A possible discrete-GPU execution flow (not a required implementation) is:

1. The application defines matrices and the desired operation.
2. The framework checks shapes, types, selected backend and device placement.
3. A suitable library or generated implementation is selected.
4. Runtime and driver facilities establish allocations and access to operands. Copies may be needed if data is not already accessible in the correct memory domain.
5. Compatible device code is loaded or prepared, and work is submitted with relevant dependencies.
6. The GPU executes supported instructions using its arithmetic or specialized matrix resources; results are written to accessible storage.
7. Completion and errors are checked before dependent consumers read the result. A return copy may be needed for CPU consumption.
8. The application checks the result against its required numerical and task-quality criteria.

```text
Application        Framework        Runtime/driver          GPU
    |                  |                   |                 |
    | matrix request   |                   |                 |
    |----------------->|                   |                 |
    |                  | select operator   |                 |
    |                  |------------------>| allocate/map    |
    |                  |                   |---------------> |
    |                  |                   | submit work     |
    |                  |                   |---------------> |
    |                  |                   |   computation   |
    |                  |                   |<--------------- |
    |                  |<------------------| completion/error|
    |<-----------------| result available  |                 |
    | check correctness and quality                          |
```

The diagram collapses library selection, memory movement and asynchronous queues into a simple trace. Actual submission and return ordering can vary. The CPU does not issue each individual GPU multiply instruction through a separate API call.

### 9.2 Mathematical and memory demonstration

Assume four-byte FP32 values in each input and output. These are arithmetic payload calculations, not a memory-allocation test.

- A contains 4 values: 4 × 4 = 16 bytes.
- B contains 4 values: 16 bytes.
- C contains 4 values: 16 bytes.
- Ideal combined payload: 16 + 16 + 16 = 48 bytes.
- If both inputs are copied once to a separate device pool and output copied once back, the logical host-to-device payload is 32 bytes and device-to-host payload is 16 bytes.

The classical product has 8 multiplications and 4 textbook additions, or 12 arithmetic operations. Under the common dense matrix-workload convention it is counted as 16 FLOPs (2 × 2 × 2 × 2). For such a tiny matrix, allocating resources, selecting implementations, and submitting work may dominate the arithmetic. The 48-byte payload does not include driver contexts, allocation rounding, temporary buffers, framework state or library workspace. Do not attempt to create an actual 48-byte GPU memory test to verify this model.

### 9.3 Synthetic overhead example

Suppose an already initialized GPU route has these sequential phases for a hypothetical larger workload:

| Phase | Time (SIM) |
|---|---:|
| Framework selection and submission | 2 ms |
| Input preparation and copies | 6 ms |
| GPU computation | 8 ms |
| Completion handling and result copy | 4 ms |
| Total | 20 ms |

A matched CPU-only route takes 30 ms. End-to-end speedup = 30/20 = 1.5×. If a more suitable library halves only the GPU computation time, the new total is 2 + 6 + 4 + 4 = 16 ms. Improvement over the original GPU route is 20/16 = 1.25×, while speedup relative to CPU is 30/16 = 1.875×. These are different denominators. A driver, library or backend change can affect other phases too, so this fixed-overhead model is only an illustration.

If first-use initialization adds an assumed 40 ms only to the first request, that request takes 60 ms instead of 20 ms. For five sequential requests with one initialization and no other variation, total = 40 + 5 × 20 = 140 ms; average = 28 ms/request. This average is not the first-request latency, tail latency or a measured performance figure. Initialization, compilation and caching effects should be separated from steady-state behavior when benchmarking later.

---

## 10. Safe inventory and evidence-based troubleshooting

### 10.1 Two equally valid learning routes

**Path B (default):** use the synthetic records in this lesson. No GPU, terminal or ML framework is required. You can complete every conceptual objective and the full assessment with paper and a calculator.

**Path A (optional):** inspect an existing authorized machine using an already available tool, only if you understand its operation and the environment owner permits it. Do not launch compute jobs. Do not install anything, use elevated privileges, change environment variables or permissions, change drivers, configure devices or reset hardware. If ownership, permissions, commands or output are unclear, stop and use Path B.

Inventory utilities may initialize management interfaces or wake a device; read-only means no intended configuration change, not a guarantee of zero activity. Do not run them on a restricted shared system without permission. Do not copy full logs, serial numbers, UUIDs, hostnames, usernames, account identifiers, unrelated process lists, or private paths. Retain only minimal relevant fields in your private learning journal.

### 10.2 Existing-tool orientation (optional)

| Existing environment | Optional observation | What is established / what is not |
|---|---|---|
| NVIDIA, supported SMI already available | `nvidia-smi --help` and inspect local output of `nvidia-smi` if authorized | Visible inventory and reported driver fields; not Toolkit installation, correct framework build or benchmark |
| CUDA development tools already available | `nvcc --version` | Version of compiler reached in this environment; not the runtime loaded by a framework |
| AMD, supported AMD SMI already available | `amd-smi --help`, then `amd-smi list` only if documented by installed tool | Enumerated devices in tool scope; not an end-to-end ROCm compute test |
| Linux with existing pciutils | `lspci` | Locally enumerated PCI devices, not proof of driver health; retain only relevant model line |
| Windows | Device Manager → Display adapters; Task Manager → Performance → GPU if shown | OS-reported device and available GPU views; not compute-runtime compatibility |
| macOS | Existing System Information graphics/hardware report | Local hardware and OS-reported graphics information; not evidence of CUDA or ROCm support |
| No accessible tool/device | Use synthetic fixture below | Direct observations UNKNOWN; paper assessment remains valid |

Check installed-tool help before using any optional command. If a tool cannot be found, that means it is not accessible through the current invocation; it does not prove the package is absent everywhere. Stop on access-denied, tool errors, instability or policy concerns. Do not use other commands to bypass access controls. Output formats and available fields vary by version. The command examples are inspection orientation, not a claim of actual execution in this learning document.

Do not run framework imports, allocate tensors, compile examples, start containers or trigger workloads for this lesson. If existing approved framework documentation or prior sanitized evidence is available, use it to record the build and supported backend. Otherwise record UNKNOWN.

### 10.3 Framework API naming pitfall

Some framework APIs preserve familiar naming across backends. PyTorch's ROCm builds reuse the `torch.cuda` API namespace for many GPU facilities, including the availability check. The namespace alone does not prove an NVIDIA CUDA backend. Build information such as the relevant CUDA/HIP version metadata is needed for interpretation. In a later authorized programming environment, a backend-availability API can be useful, but it is not a full model correctness or performance test and can involve runtime initialization. This lesson does not require running any such API.

### 10.4 Host, guest and container boundaries

A container is an isolated software environment commonly sharing the host kernel; a virtual machine has a guest OS and a virtualized hardware view. Accelerator access depends on the supported device mapping, driver architecture, runtime libraries and policy. A GPU visible on the host may be unavailable in a guest or container. An environment might see a partition or assigned subset rather than the full physical device. Do not assume that container packages can replace all host driver requirements.

```text
Host device inventory: GPU present
         |
 Host driver and authorized device allocation
         |
 Guest/container boundary and mapping policy
         |
 Process-visible GPU and runtime libraries
         |
 Framework build and requested operator
```

The diagram describes a dependency boundary, not instructions to provision a container or VM. If a managed environment has no assigned GPU, request information from its owner rather than attempting to expose the device yourself.

### 10.5 Diagnostic workflow

1. **Define scope:** identify the intended device, application, operation, OS/environment and permission. Record the first observed symptom precisely.
2. **Establish inventory:** distinguish enumerated hardware, driver reporting and process-visible devices.
3. **Check support:** compare the exact hardware, OS, driver and runtime/library combination against the applicable release-specific requirements.
4. **Check the package:** establish framework backend/build, required libraries and target-code support from approved evidence.
5. **Check workload:** identify data type, operator, shape, resource requirement and expected result. A compatible environment can still fail a particular workload.
6. **Form hypotheses:** state at least two plausible explanations when the evidence is ambiguous, and a safe observation that would distinguish them.
7. **Conclude at the correct level:** supported, unsupported or unknown; record whether any execution/correctness evidence exists. Escalate changes instead of making them.

### 10.6 Synthetic diagnostic cases

The records below are deliberately invented, simplified summaries, not literal command output or universal error strings.

| Case (SIM) | Evidence | Plausible interpretation | Safe next check / boundary |
|---|---|---|---|
| 1 | GPU visible, driver version reported, Toolkit not observed, framework build unknown | Inventory established in tool scope; runtime/toolkit and framework readiness unknown | Check approved package record and required dependencies; no installation |
| 2 | NVIDIA device listed by SMI; selected framework explicitly CPU-only | GPU route cannot use that build | Confirm backend metadata; document rejected configuration |
| 3 | Driver reports CUDA interface X; `nvcc` reports compiler Y | Versions describe distinct layers; may coexist legitimately | Check actual required runtime and support rules; no version-match assumption |
| 4 | Loader reports missing compute library | Dependency absent, inaccessible or wrong environment | Inspect approved package manifest and environment identity |
| 5 | Device-code image cannot be loaded for selected target | Target code missing or incompatible; compilation path may be unavailable | Compare exact target and supported package targets |
| 6 | AMD product is not listed in a table for a different device family | Table may not apply; support unknown | Identify correct product-specific release matrix |
| 7 | Host sees GPU; guest does not | Assignment, mapping or policy might differ | Check authorized environment record; ask owner |
| 8 | GPU is visible to framework but an operator fails | Unsupported type/shape/implementation, capacity or another error | Inspect approved operator requirements and sanitized symptom |
| 9 | Model runs but results differ after precision change | Rounding or format effects, implementation differences or application bug | Revisit lesson 10 and plan quality-matched validation later |
| 10 | Tool is unavailable in current terminal | Executable not reachable or not installed in this environment | Record UNKNOWN; use paper route |

A symptom is evidence of what occurred at a boundary, not necessarily its root cause. Do not make a hardware purchase or reinstall drivers merely because of any one of these records.

---

## 11. Engineering applications, compatibility trade-offs and cost awareness

### 11.1 Industry applications

**ML engineering:** a team distributes a prebuilt framework and validates device support, operator coverage, expected output and memory budget on its target environment. The model's code can remain unchanged while its runtime dependencies differ.

**AI infrastructure:** a platform team maintains approved host driver versions and supported application environments. A release may be blocked because one required library or architecture target is missing even though every device is physically present. Documented compatibility is a release gate; authorized tests later establish operational evidence.

**Inference systems:** a serving application can use specialized matrix hardware only through an appropriate implementation. Model numerical quality and complete request latency must be assessed, not inferred from installed drivers or peak compute specifications.

**Data pipelines:** input preparation and device transfers may dominate processing. Correct framework/runtime placement is only the first condition for acceleration. Lessons 06–07 provide the bandwidth and overhead reasoning needed to interpret the pipeline.

### 11.2 Reproducibility and maintenance

A reproducible environment records exact component identities, supported combinations, package provenance, relevant configuration and test scope. It does not mean permanently ignoring security updates. Pinning a supported stack can reduce surprise changes, but older versions may lose support, security fixes or functionality. A controlled upgrade process later needs compatibility verification, test evidence, rollback planning and authorization.

Treat drivers and runtimes as trusted infrastructure. Obtain software only through approved vendor or organizational distribution channels in later authorized modules. Do not follow arbitrary scripts, copy random binary libraries, disable signature or access checks, or alter system configuration to make a lesson exercise succeed.

### 11.3 Engineering trade-offs

| Decision | Benefit | Constraint / risk |
|---|---|---|
| Use an approved prebuilt package | Less development setup | Target support and bundled dependencies may be limited |
| Build for a specific architecture later | Access to target-specific features | Toolchain dependencies and maintenance burden |
| Use a documented portable API | Potential source reuse | Porting and performance/quality verification still required |
| Keep a qualified driver/runtime combination | Reproducible deployments | Security, lifecycle and feature support must be monitored |
| Upgrade to a newer supported combination | Potential support for newer features and fixes | Integration and regression risk |
| Select a CPU route for unsupported GPU workload | Simpler conditional alternative | May fail throughput/latency/cost objectives; not guaranteed |
| Use a managed accelerator environment | May reduce provisioning effort | Policy, device assignment and billing constraints remain |

### 11.4 Cost and resource awareness (SIM)

Suppose two hypothetical deployment routes are being evaluated on paper. The accelerator route has a conditional device-hour price of ₹120 and is allocated for 2 hours; the CPU route has an assumed compute-hour price of ₹40 and is allocated for 5 hours. Compute-only arithmetic gives ₹240 and ₹200 respectively. Neither is an actual quote. The accelerator route is not automatically cheaper because it is faster; the routes also need matched work completed, output quality, latency, availability, memory fit and other costs.

If a 30-minute compatibility failure occurs within the 2-hour accelerator allocation and the entire allocation is billed, the 0.5 hours corresponds to ₹60 of the already estimated ₹240, not an extra ₹60 unless the allocation extends. This makes compatibility verification valuable before allocating paid resources. The authorized learning budget for this module is zero incremental expenditure, so both paid execution routes are rejected for this activity.

---

## 12. Guided practical activity — Build a compatibility record without installing software

**Purpose:** connect the software stack to device identity, application dependencies and evidence. This is a lesson-level activity, not the module's later guided lab or assessed project.

**Tools:** paper or an existing trusted text editor, and calculator if desired. Use only your private authorized workspace. Choose Path B unless existing device inventory is authorized and understood. No GPU, internet account, downloads or cloud compute needed for the core exercise.

### 12.1 Step 1 — Read the supplied fixture

All values below are SIM, not actual machine observations. The case uses fictional version symbols to avoid an accidental real support recommendation.

```text
Fixture L11-G01
Device family: NVIDIA GPU (exact model supplied in a hypothetical inventory)
OS: OS-A, exact release recorded in hypothetical inventory
Inventory utility: device visible; driver D-A reported
CUDA driver-interface indicator: I-A
Development toolkit: not observed
Compiler: not observed
Framework release: F-A
Framework backend: UNKNOWN
Application runtime dependencies: UNKNOWN
Architecture-target coverage: UNKNOWN
Requested work: matrix multiplication, four-byte values
Actual execution: not performed
```

**Task:** draw eight layers from hardware/firmware to application. Add the compiler as a build-time branch. Annotate each with available evidence and unknowns. Record that inventory visibility is simulated in this fixture; it is not an OBS entry.

### 12.2 Step 2 — Complete the worksheet

| Item | Fixture information | Evidence | What still needs checking |
|---|---|---|---|
| Device | Identified in simulated inventory | SIM | Exact real architecture if later investigating a real device |
| Driver | D-A reported | SIM | Compatibility with required runtime |
| CUDA interface | I-A | SIM | Not evidence of Toolkit installation |
| Toolkit/compiler | Not observed | UNKNOWN | Only relevant if development requires it |
| Framework | F-A | SIM | Backend, package and target support |
| Runtime | Unknown | UNKNOWN | Required/loaded libraries and driver compatibility |
| Workload | Matrix multiply | SIM | Operator/type/shape support and resource budget |
| Execution | Not performed | UNKNOWN | No actual execution or quality conclusion |

**Expected decision:** insufficient evidence for GPU compute readiness. It is neither a successful GPU demonstration nor evidence of hardware failure. If later evidence establishes a CPU-only framework build, mark that route unsupported for GPU use. A different supported framework package may be a possible future route, but do not change anything here.

### 12.3 Step 3 — Explain a matrix request

Draw A and B from section 9, calculate C, and trace their progress through the application, framework, implementation, runtime, driver and device layers. Mark where memory movement may be required and where completion must be known. Calculate the 48-byte combined logical payload. Explain why the number cannot prove actual GPU memory use.

### 12.4 Step 4 — Compare two hypothetical stack candidates

Candidate P has documented hardware, OS, driver and runtime support, but its framework lacks the required backend. Candidate Q has documented hardware, OS, driver, runtime and framework support, plus authorized process visibility, but the requested operator's format support is unknown.

- P: reject the proposed GPU route because one necessary condition fails.
- Q: withhold workload approval pending format/implementation evidence; the underlying stack may be a documented candidate.
- Neither has been executed, so do not mark OBS or claim deployment readiness.

Create a new candidate with every required support condition known and satisfied. Explain why its execution and numerical correctness are still not verified.

### 12.5 Step 5 — Optional existing-device inventory

Only use an already available route from section 10. If it is unavailable or unauthorized, skip this step. Record just the exact GPU model, OS/environment class, reported driver field and version if safely obtainable. Note the observation date and scope. Keep other fields UNKNOWN rather than guessing. Never substitute a driver-interface indicator for an installed Toolkit version. Do not try to correct an unavailable command or an unsupported configuration during this lesson.

### 12.6 Step 6 — Learning journal entry

In `learning-notes.md`, complete lesson 11's journal record. Include the diagram, first independent attempt, evidence class, applicable fixture or learner source identifier and date/version, corrected misconception, and next revisit. A suggested evidence ID is `L11-E01`. Keep any source provenance in your own approved evidence record; do not paste sensitive machine output. Write the distinction between a visible device, a documented candidate, an operational execution and a quality-verified workload in your own words.

**Exit check:** explain why a GPU can be visible while the framework cannot use it; distinguish Toolkit from runtime; interpret an unknown support row; and identify a safe next check. If you cannot explain these without notes, revisit sections 4–8.

---

## 13. Independent practice, detailed solutions and reference sheet

Attempt these 20 questions without reading the solutions first. Use only arithmetic and the information given; no software execution is necessary. Mark any result derived from synthetic inputs SIM.

### 13.1 Independent questions

1. A device is enumerated by the OS. Name three additional conditions necessary before a particular framework operation can execute on that device.
2. Explain firmware versus a kernel-mode driver versus a user-mode driver.
3. Put application, framework, compute library, runtime, OS/device driver and hardware into a plausible execution order. Where does the compiler belong?
4. Distinguish a compute API from its runtime implementation and from a binary interface.
5. What are CUDA and ROCm? Why is HIP not a guarantee of binary portability?
6. Explain why compute capability 7.5 is not CUDA Toolkit version 7.5.
7. NVIDIA SMI displays a CUDA interface version. Which separate versions remain unknown without further evidence?
8. A command for `nvcc --version` cannot be found. Give two plausible explanations, and a conclusion that does not overstate the observation.
9. An existing GPU application is prebuilt with compatible runtime dependencies, but no standalone development Toolkit is observed. Is GPU execution logically impossible? Explain.
10. A CUDA application is built for a newer minor release than the driver-interface label. Does that automatically mean it fails? Name two conditions that matter.
11. Explain the difference between native device code and intermediate device code, and why JIT is not a universal rescue mechanism.
12. A selected ROCm support table for a different product family omits the learner's GPU. What is the correct classification and next action?
13. A host inventory sees an accelerator but the guest does not. State two hypotheses and one authorized evidence check.
14. PyTorch code uses a `torch.cuda` namespace. Why does the namespace not establish the underlying vendor backend?
15. A hypothetical 2 × 3 input A and 3 × 4 input B produce C. Calculate the output shape, combined four-byte payload and conventional dense FLOP count.
16. A synthetic operation spends 3 ms preparing work, 8 ms transferring inputs, 12 ms computing and 2 ms returning results. Calculate total time and speedup if compute time is halved, with everything else unchanged.
17. A first-use initialization costs an assumed 50 ms, and subsequent work costs 10 ms/request. For four sequential requests with one initialization, compute first-request latency, total and average.
18. In a seven-row compatibility checklist, five necessary rows are supported and two are unknown. Can the configuration be approved because five of seven passed? What changes if one unknown becomes explicitly unsupported?
19. A GPU job costs an assumed ₹90 per allocated device-hour for 3 hours. A dependency failure consumes 1 hour within that allocation. Calculate total compute-only expense and the portion associated with the failed hour. Can you run this paid job under the lesson's budget?
20. A device is reported, the driver is visible, and the framework is explicitly CPU-only. Write a four-sentence diagnosis including evidence, decision, unknowns and a safe next step.

### 13.2 Solutions and reasoning

1. Examples include documented compatible OS/driver/runtime, a GPU-capable framework package with suitable target code, permission/process visibility, and operator/format/resource support. Three examples suffice, but all applicable requirements must ultimately hold.
2. Firmware helps control/initialize device hardware; kernel-mode driver facilities manage privileged device access and resources; user-mode driver facilities provide device-facing services within an application environment. Division of responsibilities varies.
3. A plausible path is application → framework → compute library → runtime/user-mode driver → OS/kernel-mode driver → hardware/firmware. The compiler may produce code at build time or participate in supported runtime compilation; it need not process every call.
4. An API defines source-level service semantics; runtime components implement or coordinate the services during execution; an ABI concerns compiled-software interaction. A familiar API name is not proof of binary compatibility.
5. CUDA is NVIDIA's compute platform; ROCm is AMD's compute platform, including HIP and other components. HIP can enable source portability under supported targets; target-specific compiled code, libraries and behavior still need validation.
6. Compute capability describes architecture features. Toolkit release numbers describe software. Compare the architecture target against supported code and software requirements, not against a release number as if they measured the same thing.
7. The installed Toolkit/compiler, application-loaded runtime and library versions, and framework version/build are separate unknowns unless independently recorded.
8. The compiler may not be installed, or it may be inaccessible from the current environment. The observation establishes only that the selected invocation did not locate it; use prior approved package information or record unknown. Do not change environment settings.
9. No. A prebuilt application can run with appropriate runtime dependencies and compatible driver/target support without a full separate development Toolkit. Actual operation remains unverified until tested in a suitable authorized setting.
10. No. Documented minor-version compatibility can allow this in a supported release family if driver minimums and device/target requirements hold. New features or unsupported JIT code can still require a newer driver. Consult exact release conditions.
11. Native code targets actual supported GPU instructions; intermediate code requires further translation. JIT requires suitable included code, driver/compiler support and a compatible target. It cannot translate arbitrary incompatible binaries automatically.
12. UNKNOWN for the proposed configuration because the table may not apply. Identify the precise GPU, OS and ROCm release and check the corresponding support information. If an applicable complete support list excludes that exact configuration, mark UNSUPPORTED in its defined scope.
13. Device assignment or guest exposure may be absent, or policy/runtime integration may restrict access. Check the owner-approved environment allocation record. Do not modify mappings or permissions.
14. PyTorch ROCm builds reuse CUDA-named interfaces for HIP-based devices. Check backend-specific package metadata and documentation; API namespace alone is not vendor identification.
15. Output shape = 2 × 4. A = 6 values, B = 12, C = 8; combined payload = (6 + 12 + 8) × 4 = 104 bytes. Conventional FLOPs = 2 × 2 × 3 × 4 = 48; exact classical counts are 24 products and 16 textbook additions. No runtime overhead is included.
16. Total = 3 + 8 + 12 + 2 = 25 ms. Halving compute gives 3 + 8 + 6 + 2 = 19 ms. Speedup = 25/19 ≈ 1.316×. This is a synthetic model, not a measured improvement.
17. First request = 50 + 10 = 60 ms. Total = 50 + 4 × 10 = 90 ms. Average = 90/4 = 22.5 ms/request. Later individual requests in the model each take 10 ms; no real timing claim follows.
18. No; necessary conditions are conjunctive, not a majority vote. Unknowns prevent a supported conclusion. If an applicable necessary condition is explicitly unsupported, reject the route even if remaining rows pass. All supported rows would establish only a documented candidate, not real execution.
19. Total = ₹90 × 3 = ₹270. Failed hour's portion = ₹90, already included in the total. No: the zero-incremental-spend learning budget rejects the paid route.
20. Example: “The supplied inventory and driver report establish only device/driver visibility within their simulated scope. The explicitly CPU-only package does not support the proposed GPU execution route. Toolkit installation, an alternative GPU build and actual workload execution remain unknown. Check approved package metadata and the exact compatibility requirements without installing or changing software.”

### 13.3 Common misconceptions

| Misconception | Correction |
|---|---|
| GPU detected means AI-ready | Detection is only one condition in a larger dependency chain |
| CUDA means only a driver | CUDA can refer to a platform, API, Toolkit, runtime or build; specify the meaning |
| NVIDIA SMI shows the installed Toolkit version | Driver-supported interface reporting does not prove separate Toolkit installation |
| Missing `nvcc` proves GPU computing is impossible | Prebuilt applications may not require a development compiler |
| All software version numbers must match exactly | Supported compatibility rules differ by component, release and platform |
| HIP means all CUDA binaries work on AMD | Source portability and native binary compatibility are distinct |
| Any AMD GPU supports every ROCm release | Exact product/OS/driver/release support must be established |
| Framework installed means every operator works on GPU | Backend, target, operator, precision and resource conditions matter |
| A container provides unrestricted access to host GPUs | Device exposure and access depend on host integration and policy |
| A successful availability check is a benchmark | Availability does not establish workload correctness or performance |
| A GPU runtime failure proves faulty hardware | Many software, visibility, compatibility and resource causes are possible |
| Newer always means better or compatible | Verify support, security and workload requirements before changes |

### 13.4 Quick-reference formulas and decision rules

For a conventional dense product A(M × K) times B(K × N):

- Output shape: M × N.
- Combined logical payload for equally sized element representations: (MK + KN + MN) × bytes per value.
- Conventional dense floating-point operation estimate: 2MKN.
- Sequential modeled time: preparation + transfer + compute + completion/return + other explicitly counted overheads.
- Speedup: matched baseline elapsed time / new elapsed time.
- One-time overhead model: total = initialization + number of requests × per-request time (only under stated sequential, fixed-time assumptions).
- Compute-only cost estimate = allocated device-hours × assumed price per device-hour.
- Compatibility admission: reject known failed necessary conditions; defer when any necessary evidence is unknown; distinguish documented support from observed operational validation.

---

## 14. Mastery verification, remediation and curriculum progression

### 14.1 Closed-book mastery check (new scenario)

This is a proposed lesson-level learning check, not a replacement for the module-level project rubric or mastery gate. Complete it independently before viewing the answer key. Use the synthetic case:

- A discrete AMD accelerator is identified in an authorized inventory record supplied as a fixture.
- The relevant OS/device support row is established for a hypothetical ROCm release R-2.
- Driver/firmware compatibility is UNKNOWN.
- Framework package F-2 explicitly supports the HIP backend, but target-code coverage and actual loaded library versions are UNKNOWN.
- The process-visible device has not been established.
- The workload is a matrix product with 2 × 4 and 4 × 3 FP32 inputs. No GPU execution has occurred.
- Synthetic sequential timing assumptions for a potential compatible route: preparation 2 ms, input transfer 7 ms, computation 6 ms and return 1 ms.

| Task | Points |
|---|---:|
| A. Draw the hardware-to-application stack and identify the build-time branch | 4 |
| B. Explain HIP/ROCm versus CUDA and target code versus software version | 4 |
| C. Build a necessary-condition compatibility table and state the correct decision | 4 |
| D. Calculate output shape, combined logical payload and conventional FLOP count | 4 |
| E. Calculate original time and speedup if computation becomes three times faster | 2 |
| F. Describe safe next observations and distinguish simulated support information from actual evidence | 2 |
| Total | 20 |

### 14.2 Answer key and proposed lesson gate

A: hardware/firmware → OS and kernel driver → user-mode driver/runtime/API → operator/library → framework/backend → application. Reverse arrows describe requests downward and results upward. Build tools produce suitable host/device code separately or compile on demand in supported paths. Award points for responsibilities, boundary, direction and build/runtime distinction.

B: ROCm is AMD's ecosystem, HIP is a programming API/language within it, CUDA is NVIDIA's ecosystem. Portable source concepts do not guarantee executable binary portability. A target describes device architecture, not runtime release. Award one point per distinction.

C: Hardware and OS support are supplied as SIM; driver/firmware, actual runtime libraries, target coverage, visibility and workload implementation eligibility are unknown. Framework HIP backend presence is stated, but does not establish target coverage. Decision: withhold approval pending required evidence. No hardware-failure conclusion. Award points for knowns, unknowns, scope and decision.

D: Output = 2 × 3. Input A = 8 values, B = 12, output = 6. Combined payload = (8 + 12 + 6) × 4 = 104 bytes. FLOPs = 2 × 2 × 4 × 3 = 48. Award one point for shape, element counts, payload and FLOP convention.

E: Baseline = 2 + 7 + 6 + 1 = 16 ms. New = 2 + 7 + 2 + 1 = 12 ms; speedup = 16/12 = 1.333…×. Award one point for times and one for correct ratio/interpretation.

F: Check exact approved driver/firmware/runtime/target support and process allocation records without configuration changes. All fixture evidence and derived arithmetic are SIM, actual execution and quality remain UNKNOWN. Award one point for safe check and one for evidence integrity.

Suggested lesson readiness: at least 16/20, with correct distinctions in C and F and no unsafe action or fabricated observation. Correct every failed concept and retry with new values. A missed safety or evidence distinction requires remediation regardless of score. This is an instructional checkpoint; the roadmap's module-level project, formative and mastery assessments remain separate.

### 14.3 Remediation plan

| If you struggle with… | Revisit | Independent correction |
|---|---|---|
| Hardware and driver responsibilities | Sections 2–3 | Draw two process/device access paths |
| API versus runtime versus framework | Section 4 | Explain who selects and executes a matrix implementation |
| CUDA/ROCm terminology | Sections 5–6 | Write a functional comparison without claiming exact equivalence |
| Toolkit versus runtime or target code | Section 7 | Draw separate build-time and runtime diagrams |
| Version interpretation or support status | Section 8 | Build a new case with one failed and one unknown requirement |
| Performance estimates | Section 9 | Recalculate an example with different overheads |
| Diagnostics, authorization or evidence | Sections 10–12 | Rewrite a diagnosis with two hypotheses and a safe check |

### 14.4 Final learner checklist

- [ ] I can distinguish every layer and describe its responsibility without notes.
- [ ] I can explain CUDA and ROCm/HIP without confusing their version numbers or binary formats.
- [ ] I can explain why an SMI report is not Toolkit or framework evidence.
- [ ] I can reason about build-time versus runtime dependencies and target compatibility.
- [ ] I can trace a matrix request and explain synchronization and memory transfer awareness.
- [ ] I can build a compatibility matrix and correctly classify unsupported and unknown conditions.
- [ ] I can propose a safe diagnostic check without installing software or changing permissions.
- [ ] I have completed and corrected the independent exercises and mastery check.
- [ ] I have recorded the evidence classes and learning gaps in `learning-notes.md`.

Do not mark actual GPU execution, numerical correctness or professional GPU administration ability as demonstrated unless corresponding evidence exists. Paper-only mastery is sufficient for this foundational lesson.

### 14.5 Curriculum handoff

You now have the software-layer vocabulary needed to understand how a GPU computation is described and submitted. The next theoretical lesson is `12-gpu-kernels-threads-blocks-and-grids-conceptual.md`. It will develop logical kernel execution, thread indexing, block/workgroup and grid/dispatch structure, scheduling and bounds checks. Detailed CUDA/HIP programming, toolchain installation, debugging, container provisioning and distributed AI infrastructure remain later learning objectives.

Complete the current lesson and its learning journal before advancing.
