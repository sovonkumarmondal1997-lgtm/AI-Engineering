# Engineering Glossary and Architecture Diagram Index

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `engineering-glossary-and-architecture-diagram-index.md`  
**Version:** 1.0 · 2026-11-29  
**Learning depth:** Introductory awareness, with independently demonstrated glossary and diagram skills

## 1. Purpose, prerequisites and learning objectives

Engineering terminology is a shared vocabulary for describing systems accurately. An engineer who says that an application is slow because its “memory is full” may be referring to RAM, storage capacity, GPU memory or something else entirely. Each possibility leads to a different investigation. Learning to name the right component, describe its role and distinguish it from a related component is the first step toward diagnosing the system.

An architecture diagram is a simplified visual or textual representation of a system's components, boundaries and relationships. Diagrams help you reason about what happens, where information moves, what depends on what and what might fail. A diagram is not an implementation, a measurement, or proof that a system behaves as drawn.

This file has two complementary functions:

- A reusable glossary of foundational engineering vocabulary that you can consult throughout Stage 0 and later disciplines.
- A registry of 20 diagrams, D00–D19, to create progressively in their responsible modules. Only D00 is required now.

### 1.1 Prerequisites

You should be able to identify a file and a folder, read the Stage 0 orientation, and recognize the introductory input–processing–output–storage model. Review [README.md](README.md) and [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md) if necessary. Use the [mastery matrix](core-prerequisite-vs-deferred-depth-mastery-matrix.md) and [revisit guide](optional-depth-and-revisit-guide.md) to avoid expanding a glossary entry into a premature specialist lesson.

For any practical observation, follow [safe-lab-environment-and-tooling-guide.md](safe-lab-environment-and-tooling-guide.md). A paper diagram or a plain-text note is sufficient. No programming, drawing software, additional hardware, cloud account or elevated privileges are required.

### 1.2 Learning objectives

After working through this file, you should be able to:

1. Distinguish the closely related terms in the canonical glossary using concrete examples.
2. Explain at least eight introductory terms independently, including CPU, RAM, storage, OS, file and shell.
3. Interpret boxes, labeled arrows, boundaries and a legend in a conceptual architecture diagram.
4. Draw D00 and independently redraw it for a local file-saving scenario, using at least six glossary terms in the explanation.
5. Record a definition, example, counterexample and source for five individual words.
6. Identify the owner of every future diagram, D01–D19, and state when deeper study is needed.
7. Distinguish a conceptual model from actual observed or measured evidence.

Reading the glossary does not establish mastery of every topic. The overview's required depth is to recognize and explain these concepts; the later modules own their mechanisms, investigations and assessments.

## 2. How to learn and use the glossary

A definition answers **what something is**. A contrast helps you identify what it is not. A mechanism describes **how it works**, at a suitable level of detail. An example connects the idea to a real task. A counterexample shows why a seemingly similar situation does not establish the same concept.

For each term, follow this learning loop:

```text
Read the definition
        |
        v
Compare it with the related term
        |
        v
Identify a concrete example and counterexample
        |
        v
Use it to explain a simple system or diagram
        |
        v
Explain it again without notes
        |
        v
Record evidence, owner and any unresolved misconception
```

Suppose you read that RAM is working memory. Instead of memorizing the abbreviation, explain why a currently edited note can contain changes that are not yet saved to storage. Then explain why a large SSD does not necessarily provide a large amount of RAM. Finally, draw separate boxes for working memory and persistent storage. This sequence converts vocabulary into a useful mental model.

Use the glossary as a reference, not a checklist of advanced technologies to install. A term's owner identifies the Stage 0 module responsible for its depth. The overview still requires the specified introductory explanations and safe practical skills. When the owner is reached, revisit the term with the appropriate lab or project evidence.

## 3. Canonical engineering glossary

The following table preserves the original glossary groups, beginner definitions and module ownership. The expanded explanations in Section 4 refine the mental models without changing these ownership boundaries.

| Term | Beginner definition / contrast | Owner for depth |
|---|---|---|
| Hardware / software / firmware | Physical components / programs and related data / low-level software embedded in a device | 01, 07 |
| CPU / GPU | General-purpose instruction processing / processor suited to many parallel workloads | 04, 16 |
| RAM / storage | Working memory, typically volatile / retains saved data across ordinary power cycles | 05, 06 |
| Bit / byte | Binary digit / eight bits in modern usage | 02 |
| Operating system / application | System software managing resources / program serving a user task | 08 |
| Process / thread | Running program instance with resources / execution flow within a process | 08 |
| File / directory / path | Named data object / organizer / location reference | 10 |
| Terminal / shell | Interface for text interaction / command interpreter | 11 |
| Program / runtime | Instructions and associated data / environment and mechanisms enabling execution | 12 |
| Client / server | Requesting role / providing role | 13 |
| Authentication / authorization | Verify identity / determine permitted actions | 14 |
| Virtual machine / container | Virtualized computer environment / isolated process environment, typically sharing the host kernel | 15 |
| Latency / throughput | Time per operation / amount completed per time interval | 17 |
| Baseline / evidence | Reference measurement / inspectable support for a claim | 17, 19 |

The definitions are introductory. They do not express every possible implementation, industry-specific use of a term or hardware architecture. CPU and GPU capabilities overlap. Containers can run inside virtual machines. A file's path is not necessarily its unique identity. Treat the expanded contrasts as a guide to reasoning, not as rigid universal rules.

## 4. Expanded explanations, examples and counterexamples

### 4.1 Hardware, software and firmware — modules 01 and 07

**Hardware** is the physical equipment used to compute, store or communicate information: a processor, memory module, keyboard, screen or network adapter. **Software** consists of instructions and associated data that enable a computing system to perform tasks. **Firmware** is a form of software associated with low-level device operation, commonly stored in nonvolatile memory within a device. It can often be updated, subject to the device's design and authorization rules.

The three cooperate. For example, computer hardware supplies electrical and computational capabilities; boot firmware helps initialize the machine; an operating system and application provide the environment in which a user edits a document.

| Example | Counterexample or misconception |
|---|---|
| A physical SSD is hardware. | A file stored on the SSD is not itself a physical SSD. |
| A text editor is software. | The keyboard is not the editor simply because it controls input. |
| Device boot instructions are firmware. | Firmware is not automatically immutable; some devices support firmware updates. |

**Engineering relevance:** Correctly separating physical failures, software defects and firmware compatibility problems helps narrow a troubleshooting investigation. Do not open hardware or change firmware for this exercise. Boot mechanisms and device interfaces belong to module 07.

### 4.2 CPU and GPU — modules 04 and 16

A **CPU** (central processing unit) executes general-purpose machine instructions. It is designed to handle diverse workloads, control flow and computation, including parallel work across cores and other execution resources. A **GPU** (graphics processing unit) is designed to process many operations concurrently, making it well suited to graphics and certain numerical workloads.

Imagine adding corresponding entries of two long lists. Many of the additions can be performed independently. A suitable GPU implementation may exploit that independence. A short, branching task may instead run efficiently on a CPU. The best choice depends on the algorithm, data size, available hardware, software and overhead such as moving data between memories.

- Example: A CPU can execute a file-management application; a GPU can accelerate compatible matrix operations used in neural networks.
- Counterexample: A CPU is not restricted to one operation at a time, and a GPU is not automatically faster for every task. AI applications can run on CPUs or use remote model services without a local GPU.

**Engineering relevance:** CPU/GPU distinctions help later when choosing training and inference hardware, estimating memory constraints and interpreting bottlenecks. Detailed instruction execution belongs to 04; accelerator architecture and capability evidence belong to 16. Do not purchase an accelerator or run a training workload now.

### 4.3 RAM and storage — modules 05 and 06

**RAM** (random-access memory) provides working memory for active computation. Ordinary main memory in a typical computer is volatile: its contents are not retained when power is removed. **Storage** is used to retain data across ordinary power cycles, such as on an SSD or hard disk. Persistent does not mean indestructible; storage may fail, files may be deleted, and writes may not yet have reached durable media.

A text editor generally holds document data in memory while you edit. A save operation requests that the data be written through the operating system's file services. Depending on the system, caching and buffering may delay durable completion. Reopening a saved note demonstrates an ordinary file operation, not verified survival through a sudden power loss.

- Example: A laptop with 8 GB RAM and a 512 GB SSD has two different resource capacities.
- Counterexample: A large SSD is not the same as having more RAM; an unsaved edit is not guaranteed to exist in a persistent file. A second copy on the same device is not a complete backup strategy.

**Engineering relevance:** Data processing and ML workloads can run out of memory even when substantial disk space remains. Module 05 investigates memory hierarchy and module 06 investigates storage; modules 09 and 10 later connect these concepts to operating-system memory and filesystem behavior.

### 4.4 Bit and byte — module 02

A **bit** is a binary digit, usually written as 0 or 1. A **byte** is eight bits in modern computing usage. A sequence of bits can represent a number, character, instruction or other information according to an agreed representation. The bits alone do not tell you their intended meaning.

For example, `01000001` is an eight-bit pattern. Interpreted as an unsigned binary integer it represents 65; interpreted using ASCII it represents the character `A`. Both interpretations use the same bit pattern.

- Example: 3 bytes contain 24 bits. A 1 KiB quantity contains 1,024 bytes; 1 kB contains 1,000 bytes.
- Counterexample: A byte is not one bit, and a visible character is not guaranteed to occupy exactly one byte under every text encoding.

**Engineering relevance:** Storage, network rates, memory estimates and encoded data require correct unit interpretation. Transfer rates often use bits per second, whereas file sizes are often reported in bytes. Detailed number systems, encoding and numeric representation belong to module 02. Review the [arithmetic refresher](beginner-diagnostic-and-basic-arithmetic-refresher.md) for prerequisite unit practice.

### 4.5 Operating system and application — module 08

An **operating system (OS)** manages resources and provides services through which programs execute, access memory, interact with files and communicate with devices. An **application** is software that performs a task for a user or another system. A text editor, web browser and calculator are examples of applications.

When you open a saved note, the editor requests file access through OS facilities. The OS enforces applicable permissions and coordinates access to the underlying resources. The CPU runs instructions for both the application and OS; the OS is software, not an additional physical processor.

- Example: Windows, macOS and a Linux distribution provide operating-system environments in which applications run.
- Counterexample: A web browser is not the operating system. An application generally does not need to implement its own physical disk controller to read a file.

**Engineering relevance:** Separating application behavior from operating-system behavior helps investigate permission errors, process failures and resource constraints. Module 08 owns processes and scheduling; memory-management and file details follow in 09 and 10.

### 4.6 Process and thread — module 08

A **process** is an executing instance of a program, with an associated execution state and resources such as an address space. It may contain one or more **threads**, which are separate flows of execution within that process. Threads in a process typically share its address space and certain other resources, while each has its own execution state.

A saved application file can exist on disk without an associated running process. Opening the application causes executable work to be performed. A process might use one thread for a user interface and another for background work. Actual thread arrangements depend on the application.

- Example: Two separately launched program instances can be separate processes; a running process may use multiple threads.
- Counterexample: A process is not the executable file on disk, and a thread is not necessarily a separate process with fully independent memory. Multiple threads can make progress through scheduling even on a single core; simultaneous hardware execution is not guaranteed.

**Engineering relevance:** Process and thread reasoning supports later debugging, concurrent backend services, job orchestration and model-serving systems. Do not implement threading or scheduling now.

### 4.7 File, directory and path — module 10

A **file** is a named data object in a filesystem; ordinary files can contain text, images, executable code or other data. A **directory** organizes named entries, which may refer to files or other directories. A **path** expresses how a location is resolved in a filesystem namespace.

Consider a workspace containing a directory `notes` with a file `intro.txt`:

```text
workspace/
└── notes/
    └── intro.txt
```

From inside `workspace/`, a relative path to the file might be `notes/intro.txt` on a Unix-like system. An absolute path begins from a root rather than from the current working directory; syntax differs among operating systems. The same file can sometimes be reached through more than one path, for example through links, which are a later topic.

- Example: `intro.txt` is a filename; `notes` is a directory name; `notes/intro.txt` is a relative path from the workspace.
- Counterexample: The path is not the file's content. The same filename in two directories need not refer to the same file.

**Engineering relevance:** Dataset ingestion, configuration, source code and logs rely on correct path interpretation. Use the already completed command-equivalence guide for safe navigation practice. Module 10 owns deeper filesystem structures, formats, permissions and data-integrity investigations.

### 4.8 Terminal and shell — module 11

A **terminal**, in this introductory context, is a text-oriented interaction interface, often provided by a terminal emulator application. It displays output and accepts input for programs such as shells. A **shell** interprets commands and can invoke programs or perform built-in operations.

```text
User --types text--> Terminal --passes input--> Shell
                                                 |
                                       interprets command
                                                 v
                                      Built-in or program
                                                 |
                                          produces output
                                                 v
                                              Terminal
```

This is a logical interaction sketch, not a detailed model of terminal devices or OS scheduling. PowerShell, Bash and zsh are examples of shells. A terminal application can host different shells; opening the same terminal window does not guarantee the same command syntax.

- Example: In a Bash session, `pwd` reports the working directory; PowerShell offers `Get-Location` for the corresponding task.
- Counterexample: Windows Terminal is not synonymous with PowerShell. A command option used by a GNU utility is not guaranteed to work in every shell or on every operating system.

**Engineering relevance:** Developers use shells to inspect files, run tests and operate services. Module 11 and the later Linux stage teach deeper shell usage. Execute only familiar, authorized commands under the existing safety rules.

### 4.9 Program and runtime — module 12

A **program** contains instructions and associated information that specify computation. A **runtime**, as used here, comprises the execution environment and mechanisms needed for a program to run. In other contexts, the word runtime can mean the period during which a program is executing; clarify which sense is intended.

A Python source file may contain instructions to print text. Running it typically requires a compatible Python implementation and any necessary dependencies, in addition to the OS and hardware. The interpreter, supporting libraries and execution facilities are part of the relevant runtime environment. A saved source file is not automatically an executing process.

- Example: A Python script and a compatible Python interpreter are related but different things.
- Counterexample: Merely downloading source code does not ensure that it can run. A runtime is not synonymous with the programming language specification or a terminal window.

**Engineering relevance:** Runtime versions, dependencies and execution environments affect reproducibility and deployment. Module 12 owns source-to-execution mechanisms; module 18 owns practical workstation readiness. No software installation is required in this glossary exercise.

### 4.10 Client and server — module 13

A **client** is the role that requests a service. A **server** is the role that provides that service. A web browser requesting a page is a common client; a web service handling the request is a common server. A physical machine may run many such software components.

```text
Client --request--> Server
Client <--response-- Server
```

The roles refer to the interaction, not a permanent identity. A server handling one request may act as a client of another service. Clients and servers can run on the same computer or on different computers. The arrows above represent messages, not measured network traffic or a guarantee of success.

- Example: A browser requests a page and receives a response from a service.
- Counterexample: A server need not be a large physical machine in a remote data center. A service can be local; a remote request can fail or receive an error.

**Engineering relevance:** API services, data pipelines and AI applications often communicate through client–server interactions. Networking mechanisms, request tracing and protocol details belong to module 13. Do not expose a service or scan a network for this exercise.

### 4.11 Authentication and authorization — module 14

**Authentication** in the identity context establishes confidence that an entity is who it claims to be. **Authorization** determines which actions or resources an entity is permitted to access. They are related security decisions, not interchangeable words.

Suppose a learner signs in to a shared document service and can view, but not edit, a folder. Successful identity authentication does not grant editing rights; the service must enforce the relevant authorization policy. Some resources may be available anonymously, so authentication is not required for every access decision.

- Example: Verifying a sign-in and checking whether that account may edit a document are distinct operations.
- Counterexample: Knowing a valid username or possessing access to one file does not grant permission to inspect all files. Being denied access is not automatically a reason to elevate privileges.

**Engineering relevance:** Correct identity and permission boundaries protect data, APIs, administrative tools and AI agent actions. The formal security study occurs in module 14, but safe authorization rules apply from the first lab. Do not test real credentials, bypass permissions or change security settings now.

### 4.12 Virtual machine and container — module 15

A **virtual machine (VM)** is an environment that presents virtual computing hardware on which a guest operating system can run. A hypervisor or virtualization layer manages access to the underlying resources. A **container** packages and runs an application in an isolated execution environment; conventional OS-level containers share the kernel of the system on which they run. The kernel is the core part of an OS that manages low-level system resources.

```text
Illustrative VM                   Illustrative OS-level container
+---------------------+          +-----------------------------+
| Application         |          | Isolated application        |
| Guest OS + kernel   |          | and its user-space files    |
+---------------------+          +-----------------------------+
| Virtual hardware    |          | Shared kernel               |
| Virtualization      |          +-----------------------------+
+---------------------+          | Underlying resources        |
| Underlying resources|          +-----------------------------+
+---------------------+
```

This contrast omits detailed host configurations. Containers can run inside a VM, including some desktop container environments. Actual isolation depends on the implementation and configuration; neither term alone guarantees security. A normal practice folder is not a VM or a container.

- Example: A VM can run a guest operating system; conventional Linux containers on the same host share its Linux kernel.
- Counterexample: A container is not always a whole virtual computer with a separate guest kernel. A local folder with a few files does not enforce the isolation that either mechanism can provide.

**Engineering relevance:** Isolation, resource sharing and reproducibility are important in DevOps, data platforms and AI deployment. VMs and containers have different operational trade-offs. Module 15 owns the compute comparison; do not install virtualization tools or provision paid cloud resources now.

### 4.13 Latency and throughput — module 17

**Latency** is the elapsed time for a defined operation, such as the time from sending a request until receiving its response. Always state the start and end boundaries. **Throughput** is the amount of work completed per unit time, such as processed files per second or completed requests per second.

Consider a hypothetical experiment in which a system completes 20 files in a 4-second observation interval. Its average throughput for that interval is 5 files/s. If one specified file took 0.8 seconds from submission to completion, its observed latency would be 0.8 s. These measures answer different questions. They are not generally reciprocals when work overlaps or requests wait in queues.

- Example: An average throughput of 5 files/s does not state how long every individual file takes.
- Counterexample: Higher throughput does not guarantee lower latency. A single measurement also does not establish performance for every workload.

**Engineering relevance:** Later data engineering, backend, ML and infrastructure investigations compare response times and work rates under specified conditions. Module 17 teaches baseline measurement and bottleneck diagnosis. Do not invent benchmark results for this glossary.

### 4.14 Baseline and evidence — modules 17 and 19

A **baseline** is a reference measurement or documented reference state used for comparison. **Evidence** is inspectable support for a specific claim. A measurement, sanitized command transcript, observed output, experiment record or supplied scenario can constitute evidence within its stated scope.

For example, if you compare two file-processing implementations, first record the initial version, input data, environment, measurement procedure and results. A later measurement can then be compared with this baseline under comparable conditions. Changes in workload or measurement boundaries can make the comparison misleading.

Distinguish these evidence classes:

| Class | Meaning | Example |
|---|---|---|
| Expected | Predicted before execution | The copied test file should display the same text. |
| Observed | Actually inspected in an authorized environment | Both files displayed `Stage 0 practice` when opened. |
| Simulated or supplied | Based on an explicitly labeled example, model or supplied trace | A hypothetical GPU-memory report used in a classroom exercise. |
| Inferred | A conclusion reasoned from evidence, with assumptions | The path error may be caused by being in a different directory. |

Do not claim an expected outcome as an observed result. An inference needs supporting evidence and does not prove its cause merely because it is plausible. A conceptual diagram is evidence of your understanding, not of the performance or correctness of a deployed system.

- Example: A dated transcript showing a safe missing-file failure supports a claim about that observed operation.
- Counterexample: A diagram showing a fast service does not establish its latency; a copied screenshot without context does not establish repeatability.

**Engineering relevance:** Measurement and evidence help validate system changes, compare experiments and support honest project claims. Module 17 owns technical performance measurement; module 19 owns integrated assessment evidence.

## 5. Fundamentals of architecture diagrams

### 5.1 Diagram vocabulary

| Element | Meaning | Question to ask |
|---|---|---|
| Box or named node | A component, role, data object or logical step | What does this element represent? |
| Labeled arrow | A specified relationship between elements | Is this a request, response, dependency, data movement or control flow? |
| Boundary | A defined grouping or separation | Which components are inside or outside, and why? |
| Legend | Explanation of notation | What do arrows and box styles mean? |
| Annotation | Assumption, scope, measurement or exception | What is simplified, excluded or observed? |

An **abstraction** deliberately omits detail so you can concentrate on a question. At this stage, you can represent the OS as one logical box even though it has many components. That omission is useful as long as you do not mistake it for a complete account of the system.

Different diagrams answer different questions. A component diagram describes structure. A flow diagram describes relationships or steps for a scenario. A dependency diagram identifies required supporting elements. A boundary diagram highlights access or isolation. These are informal diagram styles here, not a requirement to adopt a specialized modeling notation.

### 5.2 Reading and drawing a diagram

1. State the question the diagram answers, such as “How does a user save a local note?”
2. Choose only the components necessary at the current level of abstraction.
3. Draw a labeled box for each component or role.
4. Label each arrow with its actual meaning. Avoid using one arrow style for different meanings without a legend.
5. Mark boundaries or assumptions, including what is omitted.
6. Trace one scenario in words and check that the relationships match the explanation.
7. If you record observations, clearly separate them from the diagram's conceptual model.

A useful diagram is neither the most detailed diagram nor the most visually complex. It is a readable representation that answers its intended question without misleading the reader. For instance, a local file-saving diagram does not need a remote server, GPU or cloud service unless the actual scenario uses one.

### 5.3 D00 — introductory computer-system model

**Purpose:** Understand the relationship among input, application, operating system, hardware and output or persistence. **Owner:** `00-Stage-0-Overview/`. **Evidence class:** Conceptual model, not a system trace.

```text
                       [User / input devices]
                                |
                           provides input
                                v
                           [Application]
                                |
                        requests OS services
                                v
                         [Operating system]
                                |
                        manages resource use
                                v
    [Hardware: CPU | RAM | storage | network interface | optional GPU]
                                |
                       supports results such as
                                v
             [Output / persisted information / communication]
```

**Legend:** Brackets represent logical components, roles or result categories. Labeled arrows describe simplified relationships relevant to the input–processing–output–storage model. The vertical arrangement is not a physical wiring diagram, measured data path, or universal execution sequence.

**Abstraction and limitations:** OS and application instructions both execute on hardware. Input and output devices are physical hardware too; the outer labels describe their roles rather than physically separate layers. Firmware, drivers, caches, buffers, scheduling and the exact OS/device interactions are omitted until their owner modules. Not every task needs networking, a GPU or persistence, and interactions can occur in both directions.

### 5.4 Guided interpretation: typing and viewing a note

Suppose you type `Stage 0 practice` into a text editor. The keyboard is hardware performing an input role. The editor is an application that uses OS services. CPU instructions and RAM support processing and active data. A screen displays output. A file can be saved using the filesystem and storage facilities; that is a separate action from simply typing and viewing the note.

Try explaining the scenario in your own words. Point to the components of D00 that support each part of the explanation. Ask whether a network interface or GPU is required by the stated scenario. They are not required for the ordinary local example, although a real desktop may use graphics hardware to render its interface. Avoid inferring that a particular GPU computation occurred without evidence.

## 6. Architecture diagram index — D00 to D19

The index below registers every diagram from the original roadmap. Create D00 now; create the later diagrams as part of their owner modules. Their descriptions and acceptance suggestions are planning guidance, not proof that a diagram has already been produced or that a future module's full assessment has been completed.

| Diagram ID | What to draw | Owner module | Intended evidence / revisit trigger |
|---|---|---:|---|
| D00 | Input, application, OS, hardware, output; label abstraction | 00 (now) | A labeled introductory model and independent redraw for saving a file. |
| D01 | Your computer's component and connection map | 01 | Identify components from authorized specifications or safe inspection; distinguish confirmed components from assumptions. |
| D02 | Bit/byte/number representation example | 02 | Show a bit pattern, its interpretation and units; state the representation used. |
| D03 | Logic gate/adder model | 03 | Show input/output relationships and truth-table or simulation evidence at the module's depth. |
| D04 | Fetch-decode-execute model | 04 | Trace a supplied instruction sequence; label the simplified processor model. |
| D05 | Memory hierarchy | 05 | Show levels and explain locality or the purpose of each level; do not invent measured timings. |
| D06 | Storage and persistence model | 06 | Represent data and storage relationships, distinguishing retained data from assumptions about durability. |
| D07 | Boot/device I/O sequence | 07 | Show the intended initialization or device path and identify the applicable platform. |
| D08 | Process/thread model | 08 | Distinguish process resources and thread execution flows using an appropriate observation or supplied case. |
| D09 | Virtual memory model | 09 | Show the address-space abstraction and relevant memory-management concepts; use module-level evidence. |
| D10 | Directory/file access model | 10 | Label filesystem paths and access relationships with a safe sample file investigation. |
| D11 | Shell command flow | 11 | Show input, shell interpretation, command execution and output or failure; record the chosen shell. |
| D12 | Source-to-runtime trace | 12 | Connect a supplied program to its execution environment and process; distinguish source from running state. |
| D13 | Client-server request | 13 | Label request and response in an authorized test or supplied trace; mark local/remote boundary. |
| D14 | Trust boundary | 14 | Mark relevant identity, permission and data-access decisions; identify allowed and disallowed actions. |
| D15 | Host/guest/container model | 15 | Compare virtualized and OS-level isolated environments, stating assumptions and limitations. |
| D16 | CPU/GPU data movement | 16 | Represent the relevant execution and memory relationships using available or supplied capability evidence. |
| D17 | Bottleneck model | 17 | Relate the workload to observed or supplied measurements and competing hypotheses. |
| D18 | Workstation dependency model | 18 | Identify environment and tooling dependencies relevant to the reproducible workspace. |
| D19 | Integrated system model | 19 | Connect earlier artifacts, boundaries and failure evidence to the integrated capstone scenario. |

### 6.1 Exact owner module register

Numbers in the preceding tables refer to the existing Stage 0 modules below. Folder placement and names are preserved; consult [module-dependency-and-study-order.md](module-dependency-and-study-order.md) for the recommended order. The diagram index does not create new module folders or projects.

| Number | Category | Exact module name |
|---|---|---|
| 00 | C01 | `00-Stage-0-Overview/` |
| 01 | C01 | `01-Computer-Systems-and-Digital-Literacy/` |
| 02 | C01 | `02-Number-Systems-and-Digital-Data-Representation/` |
| 03 | C02 | `03-Digital-Logic-and-Computer-Building-Blocks/` |
| 04 | C02 | `04-CPU-Organization-and-Instruction-Execution/` |
| 05 | C02 | `05-Memory-Architecture-and-Hierarchy/` |
| 06 | C02 | `06-Storage-Devices-and-Data-Persistence/` |
| 07 | C02 | `07-Motherboard-Buses-Devices-and-System-Boot/` |
| 08 | C03 | `08-Operating-Systems-and-Process-Management/` |
| 09 | C03 | `09-Operating-System-Memory-Management/` |
| 10 | C03 | `10-Filesystems-Files-and-Data-Formats/` |
| 11 | C05 | `11-Terminal-Shell-and-Linux-Fundamentals/` |
| 12 | C03 | `12-Programs-Languages-and-Runtime-Foundations/` |
| 13 | C04 | `13-Computer-Networks-and-Internet-Fundamentals/` |
| 14 | C04 | `14-Computer-Security-Privacy-and-Reliability/` |
| 15 | C03 | `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` |
| 16 | C02 | `16-GPU-and-AI-Accelerator-Architecture/` |
| 17 | C06 | `17-System-Performance-Measurement-and-Troubleshooting/` |
| 18 | C05 | `18-Developer-Workstation-and-Programming-Readiness/` |
| 19 | C06 | `19-Integrated-Capstone-and-Programming-Readiness/` |

### 6.2 Reusable diagram record

Complete the record in your existing learning notes or evidence tracker. A drawing on paper is acceptable; write its location or identifier. Keep future entries planned until the relevant owner module has been studied.

| Field | Learner record |
|---|---|
| Diagram ID and owner | |
| Title and question being answered | |
| Date and revision | |
| Scope and assumptions | |
| Components, relationships and boundary legend | |
| Abstractions and known omissions | |
| Evidence class (conceptual, observed, simulated, inferred) | |
| Supporting observation or artifact, if applicable | |
| Status (planned, drafted, needs remediation, verified at required depth) | |
| Revisit condition | |

A diagram may be revised as new information becomes available. Record the change and why it matters rather than silently replacing an earlier model. Never mark all diagrams completed solely because their IDs appear in the index.

## 7. Guided and independent practice

### 7.1 Guided practice — create your first D00

**Materials:** Paper or a plain-text editor, the glossary and the D00 example. If using a computer, work only in the authorized local workspace established previously.

**Steps:**

1. Write the title “D00 — Introductory computer-system model” and state that it is conceptual.
2. Draw the five conceptual groups: input, application, OS, hardware and output/persistence.
3. Inside the hardware group, label CPU, RAM and storage; label network interface and GPU as optional for a particular scenario, not universally required.
4. Connect the groups using meaningful relationship labels and add a legend. Include a note that the arrangement is not a literal execution trace.
5. Explain the role of at least six glossary terms while following the relationships. For example, hardware, application, OS, CPU, RAM and storage.
6. State at least two omitted details, such as firmware and device drivers, and one condition under which a network connection is irrelevant.

**Expected artifact:** One legible labeled conceptual diagram and explanation. Compare your work against the example only after trying to draw it. Record the actual result and any correction.

### 7.2 Independent practice — redraw D00 for saving a file

Close the example and draw D00 again using the following situation: a person types a new note in a local editor and saves it inside a private practice folder. Use a fresh sheet or a new section in your existing notes; do not copy the original diagram.

Your independent explanation must use at least six distinct glossary terms correctly. Include the file and its path in the scenario, and distinguish current working memory from persistent storage. Label arrows with the relationships you intend, identify omitted mechanisms, and do not depict a remote service as necessary unless you explicitly change the scenario.

If desired, safely create a disposable note using your already authorized practice environment, close the editor and reopen the file. This observation can support a limited claim that you reopened the note. It is not required to test power loss, inspect physical memory or obtain administrator privileges. Do not claim a durable-storage guarantee based on reopening a file.

**Review questions:** Which information exists in active computation? Which information is saved as a file? What role does the OS play? What does the diagram omit? Which statements are predictions rather than observations?

### 7.3 Independent glossary record — five words

Select five individual terms, preferably ones you previously confused. For each, write a one- or two-sentence definition in your own words, a concrete example, a counterexample or rejected misconception, and a source record identifying the actual material you consulted. Use your own language rather than copying published definitions.

| Term | Your definition | Example | Counterexample | Source ID or actual source details | Owner / revisit |
|---|---|---|---|---|---|
| 1. | | | | | |
| 2. | | | | | |
| 3. | | | | | |
| 4. | | | | | |
| 5. | | | | | |

**Worked reasoning example:** For the term “shell,” a correct definition describes a command interpreter; Bash is an example; the terminal window itself is a counterexample to the claim that all terminal applications are shells. Record the source you personally consulted and module 11 as owner. Do not mark the source field verified until you have consulted it.

The source register is maintained in `authoritative-learning-resources-and-reference-register.md`, the next instructional file in the sequence. You can prepare the five records now, but if the register is not yet available, keep actual source details and verification pending rather than inventing source IDs. Return to this exercise when that file is available to finish the required source records.

### 7.4 Connection to the optional-depth exercise

Select one unfamiliar term from this glossary for the earlier [optional-depth-and-revisit-guide.md](optional-depth-and-revisit-guide.md) exercise. Spend no more than 15 minutes on introductory reading. Record one concise explanation and a concrete revisit trigger. If the term blocks a required overview objective, address that prerequisite instead of classifying it as optional. No new project or category is required.

## 8. Common mistakes and engineering relevance

| Mistake | Why it is misleading | Better reasoning |
|---|---|---|
| Calling RAM a disk | Confuses working memory with persistent storage. | Name the resource and explain the capacity or observed behavior. |
| Treating terminal and shell as synonyms | Confuses the interaction interface with the command interpreter. | Identify both the terminal and the shell being used. |
| Calling a GPU mandatory for AI | Ignores CPU, remote and other accelerator options and workload differences. | Identify the workload, constraints and actual compute requirement. |
| Reading every arrow as measured data flow | A diagram may express a dependency, request, logical relationship or sequence. | Label the arrow and state the abstraction and evidence class. |
| Assuming authentication grants all access | Permission decisions are separate from identity verification. | Check the authorized action and resource. |
| Equating a container with a complete VM | Ignores kernel-sharing and deployment arrangements. | Identify the guest/host and isolation model. |
| Assuming high throughput implies low latency | Measures different aspects of performance. | Record both under defined workload and measurement boundaries. |
| Treating a conceptual model as a deployed system | Drawings do not demonstrate implementation or reliability. | Attach actual evidence only for claims it supports. |

In software engineering, vocabulary and diagrams make code reviews and system discussions more precise. In data engineering, they help distinguish files, memory, storage and data movement. In DevOps, they clarify execution environments and access boundaries. In ML engineering, they support later reasoning about runtime dependencies, compute choices and performance. In backend and distributed systems, they make request paths and failure boundaries explicit. In AI solution architecture, they help communicate what the system does, what is assumed and what has actually been validated.

These examples explain why the fundamentals matter. They are not extra advanced learning requirements for this overview.

## 9. Knowledge assessment and mastery verification

### 9.1 Self-check — answer without notes first

1. What is the difference between hardware, software and firmware? Give one example of each.
2. Why do CPU and GPU roles overlap, and why is a GPU not mandatory for every AI workload?
3. Explain RAM versus persistent storage using a text-editing example.
4. How many bits are in one byte in modern usage? Why is a character not always one byte?
5. What does an operating system provide to an application?
6. How does a thread differ from a process?
7. Distinguish a file, a directory and a path.
8. Why are a terminal and a shell not interchangeable terms?
9. Distinguish a program from its runtime environment.
10. Can a server also act as a client? Explain with a simple interaction.
11. Why can a successfully authenticated user still be denied an operation?
12. What is a key difference between a conventional container and a VM?
13. In a hypothetical interval, 12 requests complete in 3 seconds. What is the average throughput? Does that establish each request's latency?
14. What makes a baseline useful for comparing a later measurement? What makes an evidence claim credible?
15. Why must D00 state its abstractions and label its arrows? Which later diagram owns CPU/GPU data movement?

### 9.2 Answer guidance

Check the reasoning, not the precise phrasing. A correct explanation should name the relevant component or distinction and give a consistent example.

| Question | Expected reasoning |
|---:|---|
| 1 | Physical equipment versus executable instructions/data versus low-level device software. |
| 2 | Both perform computation; GPUs favor many suitable parallel workloads, while CPUs support diverse work. Choice depends on workload and environment. |
| 3 | Active changes may reside in working memory; saved information is retained using persistent storage, subject to write behavior and failure limits. |
| 4 | Eight bits; encoded characters can use different numbers of bytes. |
| 5 | Resource management and execution, file, device and other system services. |
| 6 | Process is an executing instance with resources; thread is an execution flow within a process. |
| 7 | A data object, an organizer of named entries, and a location reference. |
| 8 | Text interaction interface versus command interpreter. |
| 9 | Instructions/data versus mechanisms and environment that enable execution. |
| 10 | Yes; a component receiving one request may make another request to a different service. |
| 11 | Verified identity does not imply permission for all actions or resources. |
| 12 | VM can run a guest OS on virtual hardware; conventional OS-level containers share the underlying kernel. |
| 13 | 4 requests/s; no, individual latency requires operation-specific timing. |
| 14 | A documented reference and comparable conditions; inspectable support, context and claim scope. |
| 15 | Prevent confusion between logical representation and actual execution/measurement; D16 in module 16. |

These questions support the file's practice. They do not replace the existing overview arithmetic, knowledge or practical exit assessments.

### 9.3 Required mastery gate for this file

The following checklist retains the roadmap's completion requirements. Record the actual result after performing each task; do not pre-mark it passed.

- [ ] I independently explained at least eight distinct introductory glossary terms, including **CPU, RAM, storage, OS, file and shell**.
- [ ] I drew one labeled D00 conceptual diagram with meaningful relationships and a legend, explicitly stating its abstractions.
- [ ] I independently redrew D00 for a file-saving scenario and used at least six glossary terms correctly in my explanation.
- [ ] I recorded an example, counterexample and actual source for five individual words.
- [ ] I identified the owner and revisit condition of each future diagram, D01–D19, without claiming to have implemented them.
- [ ] I corrected any misconceptions and distinguished expected, observed, simulated and inferred results in my notes.
- [ ] I followed all applicable safety requirements for any practical observation.

Use the existing overview competency scale: 0 = cannot explain or perform; 1 = can follow guided steps; 2 = can explain or perform independently at the required depth. For awareness terms, independent explanation is sufficient at this gate; do not interpret score 2 as advanced implementation mastery. Safety remains a separate mandatory pass/fail criterion.

### 9.4 Learner evidence and remediation record

| Item | Actual result / evidence location | Score or status | Misconception / gap | Remediation and retest date |
|---|---|---|---|---|
| Eight or more terms, including six mandatory terms | | | | |
| D00 labeled model | | | | |
| Independent file-saving redraw and six-term explanation | | | | |
| Five glossary source records | | | | |
| D01–D19 owner and revisit register | | | | |
| Safety (if live practice) | | | | |

If you confuse two terms, explain them in contrast using a new example and counterexample. If your arrows are ambiguous, rewrite their labels and independently narrate the scenario. If your diagram includes unverified components or an assumed behavior, mark those explicitly as assumptions and seek evidence when the owner module is reached. If sources are incomplete, finish them with the upcoming reference register. Retest with a fresh example, not a memorized answer.

No learner performance is implied by completion of this instructional file. The overview gate still requires all 14 deliverables and the separate arithmetic, knowledge, practical and safety requirements.

## 10. Next learning action

The next file in the prescribed overview learning sequence is:

`authoritative-learning-resources-and-reference-register.md`

Use it to complete the learner-owned source records for five glossary words, revisit any unclear definitions and maintain traceable technical claims. Continue to refer to this glossary and diagram index as you study later modules. Create D01–D19 only when their respective owner modules are reached, and update their status using actual evidence.

The next full Stage 0 module is `01-Computer-Systems-and-Digital-Literacy/`, after the complete overview gate has been satisfied. Do not skip the remaining overview files.
