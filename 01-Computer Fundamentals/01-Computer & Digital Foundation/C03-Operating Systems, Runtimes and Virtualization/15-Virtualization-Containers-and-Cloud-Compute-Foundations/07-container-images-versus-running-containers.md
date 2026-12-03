# Lesson 07 — Container Images versus Running Containers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `07-container-images-versus-running-containers.md`

## 1. Introduction

In Lesson 05, you learned that an ordinary Linux container runs an application using the Linux kernel of its execution environment. Lesson 06 explained how namespaces provide selected resource views and how cgroups account for or constrain resource consumption. Neither mechanism, by itself, tells us where the application's files come from or what happens to the files when the application stops.

Imagine an engineering team that packages a Python-based prediction service. Its developers want to run the same application on their workstations and on an approved server without manually assembling the libraries on each machine. They need a distributable software artifact, a mechanism for starting the application, and a deliberate way to retain any important output.

These are three different responsibilities:

- **Image:** the packaged, content-addressable software artifact and its default execution metadata.
- **Container:** a particular configured execution environment derived from an image; it may be running, stopped or in another lifecycle state.
- **Persistent storage:** data storage whose intended lifetime is managed separately from an individual container.

A running container is not the image itself. An image is not a running process, and a container is not a backup. Keeping these concepts separate is essential for reproducible software delivery, debugging, data protection and trustworthy AI systems.

This lesson develops the underlying mental model. Building images, configuring mounts, administering registries, running untrusted applications and deploying containerized services belong to later authorized practical work.

## 2. Prerequisites and learning objectives

### 2.1 Prerequisite diagnostic

| Earlier topic | Knowledge to recall | Readiness question |
|---|---|---|
| Module 06 — Storage Devices and Data Persistence | Volatile RAM versus persistent storage | Why is a file on persistent storage different from a variable in a process's RAM? |
| Module 10 — Filesystems, Files and Data Formats | Paths, directory trees, filesystem permissions | Can two processes use the same path string but see different files? |
| Module 12 — Programs, Languages and Runtime Foundations | Programs, interpreters, libraries and binary compatibility | What must exist for a Python program to execute? |
| Lesson 05 — Containers versus Virtual Machines | Shared kernel, runtime and isolation boundaries | Does a normal Linux container boot its own kernel? |
| Lesson 06 — Namespaces, cgroups and Container Resource Isolation Intuition | Resource visibility, resource control and permissions | Does a memory limit determine which file a process can read? |
| Lesson 04 — Virtual Machines versus Emulation (supporting recall) | ISA and operating system compatibility | Can an Arm64 executable be assumed to run natively on x86-64? |

Expected answers: RAM state is generally lost when its process or machine ends, whereas durable storage has a separate persistence mechanism; paths are interpreted in filesystem contexts; a Python program needs a compatible interpreter and dependencies; ordinary Linux containers share their execution host kernel; resource limits do not grant file access; foreign-ISA binaries need a supported execution mechanism. Revisit the earlier lesson if you cannot explain an answer in your own words.

Before continuing, write two sentences in `learning-notes.md`: one defining an image and one defining a container. You will revise them after the exercises.

### 2.2 Learning objectives

By the end of this lesson, you should be able to:

1. Define image, registry, repository, tag, digest, manifest, image index and runtime configuration.
2. Trace an image's ordered filesystem changes and configuration into an application's execution environment.
3. Distinguish immutable content from mutable references, including the difference between a platform manifest and an image index.
4. Explain how common layered storage implementations provide a container-specific writable layer above reusable image content.
5. Explain the difference between creation, starting, stopping, restarting and removing a container, without conflating engine-specific behavior with the OCI runtime specification.
6. Predict where a file resides and whether it remains available after a lifecycle operation, given an explicit storage configuration.
7. Distinguish a managed volume, bind mount and temporary memory-backed mount at an awareness level.
8. Evaluate platform compatibility, artifact identity, provenance and reproducibility as separate questions.
9. Perform conservative storage calculations using supplied synthetic data and explain the limits of those estimates.
10. Apply safe diagnostic reasoning and record evidence without launching containers, changing configuration or accessing secrets.

## 3. Start with a program, its files and its process

### 3.1 A familiar example

Suppose an application consists of a Python file named `predict.py`, a Python interpreter, a numerical library and a default configuration file. These items are stored as files. When the operating system starts the interpreter with the appropriate arguments, it creates a process that reads and executes the program. That process uses RAM, opens files and interacts with the kernel.

The files alone do not consume application CPU time as a running prediction service. Conversely, the process's temporary variables do not automatically become files in the software package.

```text
Stored program and dependencies         Executing program

  predict.py                            Process ID (PID)
  interpreter       start program --->  Instructions being executed
  libraries                             Variables in RAM
  configuration                         Open files and connections
                                              |
                                              v
                                        Operating system kernel
```

Container technology applies this same distinction in an engineered, portable packaging and execution system. It provides an organized artifact from which a runtime environment can be prepared. It does not remove the need for an operating system kernel, physical CPU, memory, storage or permissions.

### 3.2 An analogy and its limits

Think of a standardized recipe kit containing the ingredients and the instructions for preparing a dish. Two cooks can use identical kits and produce two separate dishes. Changes made to one dish do not automatically change the other kit or dish.

The analogy explains the difference between a reusable artifact and an individual instance, but software images are more precise than recipes. An image contains packaged filesystem content and execution defaults, not merely instructions to download the dependencies. An image build recipe is a different artifact. The result can still depend on the machine, mounted data, runtime settings and other external conditions.

### 3.3 The three lifetimes

| Object | What it represents | Typical lifetime |
|---|---|---|
| Image | Stored software package and defaults | Until no longer retained in a registry or local store |
| Container | One configured instance of an image | From creation until removal, subject to engine behavior |
| Application process | The executing program | From execution until exit or termination |
| Durable data | Application records, datasets, reports or checkpoints | According to its separate ownership, retention and backup policy |

A process can exit while its container record remains. A container can be removed while its image remains. A correctly managed persistent volume can outlive both. Never infer one lifetime from another without examining the actual lifecycle policy.

## 4. Container images and the distribution system

### 4.1 What is a container image?

A container image is a distributable artifact describing a filesystem and default settings for preparing a container. It can contain application code, executable binaries, user-space libraries, language runtimes, configuration files and other necessary packaged data. Some images are very small and contain little more than a single executable; others contain substantial user-space software.

An ordinary Linux application image does not need to package a separately booted Linux kernel. It depends on the Linux kernel of the execution environment. A base image that contains files from a Linux distribution is not equivalent to a full bootable virtual machine disk.

The Open Container Initiative (OCI) defines interoperable formats and interfaces for images, distribution and container execution. OCI specifies structures and behavior; it is not itself a running container engine. Docker is an example of a system that works with container artifacts and runtimes. Other compatible implementations can use different internal storage and execution components.

### 4.2 Registry, repository and local store

A registry is a service that stores and distributes image-related content. It can be public or private and may enforce authentication, access control and retention rules. A repository is a named collection or scope within that registry in which image references and related content are organized. A local image store retains content available to an engine or other image-management tool; it is not necessarily a registry.

A common reference looks conceptually like this:

```text
registry.example.invalid/learning/predictor:1.0
|----------------------| |----------------| |--|
        registry            repository       tag
```

This is a fictional reference using a non-resolving example domain. It is not a registry to contact, an image to download or an instruction to execute anything.

| Term | Example label | Responsibility |
|---|---|---|
| Registry | `registry.example.invalid` | Distribute and control access to artifacts |
| Repository | `learning/predictor` | Organize content and named references |
| Tag | `1.0` | Human-readable reference to a manifest or index |
| Digest | `D-M1` (fictional shorthand) | Identify particular content bytes |
| Local image store | approved existing store | Retain available content and metadata for use |

A repository may have many tags. Different tags can point to the same content. A registry can also change which content a tag resolves to, subject to its policy. Some organizations enforce immutable release tags, but tag immutability is not an inherent property of all registries or all tags.

### 4.3 Image distribution is not process execution

Conceptually, the client or image-management component resolves a reference, obtains the necessary manifest or index, checks the relevant content identities and obtains missing blobs from the registry if needed and authorized. Available content can be reused rather than downloaded again. A separate execution step prepares and launches the application environment.

```text
Registry                    Local content store             Execution host

Named reference   ------->  Resolved manifest/config       Prepared root filesystem
       |                    and required layer blobs                |
       v                              |                             v
Manifest/index                        +--------------------> Runtime environment
       |                                                            |
       v                                                            v
Content blobs                                                  Application process
```

The arrow represents a conceptual dependency, not a command sequence. A real pull or execution may require networking, credentials, disk space and explicit authorization. The core route of this lesson performs none of those operations.

## 5. Tags, digests, manifests and image indexes

### 5.1 Tags versus digests

A tag is a readable label. A digest is a cryptographic content identifier formed using a hashing algorithm and a representation of its output. For example, a SHA-256 digest is commonly represented as `sha256:` followed by 64 hexadecimal characters. The 256-bit output corresponds to 32 bytes, or 64 hexadecimal digits because each hexadecimal digit represents four bits.

A digest identifies the exact bytes of the object hashed, whether that object is a manifest, index, configuration blob or layer blob. A hash is not an encryption mechanism, a signature or a safety verdict. If bytes change, their digest is expected to change; verification compares the computed digest with the expected digest. Secure operation also requires obtaining the expected identity from a trusted source.

This diagram uses fictional digest labels, not valid hashes:

```text
Time T1                              Time T2

predictor:1.0 --> D-M1               predictor:1.0 --> D-M1
predictor:latest --> D-M1            predictor:latest --> D-M2

D-M1 identifies manifest M1          D-M1 still identifies M1, if retained
D-M2 identifies different bytes      D-M2 identifies manifest M2
```

The tag `latest` is just a conventional tag. Its name does not guarantee the newest release, a secure build or a version that is appropriate for your system. An existing running container does not automatically switch to new image content merely because a registry tag changes. The engine's reference-resolution, local-cache and pull policies affect which artifact a new container uses.

A digest-qualified reference, conceptually `repository@sha256:<64 hex characters>`, identifies content more precisely than a movable tag. The angle-bracket expression is notation, not a usable reference. An image may be unavailable even when its digest is known, for example because the registry's retention policy removed the content or access is denied.

### 5.2 The image manifest

An OCI image manifest is a structured document describing a particular image. It contains descriptors for the configuration object and an ordered list of filesystem layers. A descriptor identifies an object with information such as its media type, digest and byte size. The manifest's own bytes also have a content digest.

A layer represents filesystem changes. The manifest specifies the order in which those changes are applied. The configuration describes image-level information including platform information and default execution settings, with additional metadata about its root filesystem. A manifest is not itself the executable and does not contain every layer's file content inline.

```text
Manifest M1 (one platform-specific image)
  |
  +-- configuration descriptor ---> configuration blob C1
  |                                   architecture: amd64
  |                                   os: linux
  |                                   default arguments, etc.
  |
  +-- layer descriptor 1 ---------> blob L1 (base changes)
  +-- layer descriptor 2 ---------> blob L2 (dependency changes)
  +-- layer descriptor 3 ---------> blob L3 (application changes)
```

The simplified diagram is not complete OCI JSON. Media types, byte lengths, actual digests and other required specification fields are omitted intentionally. It is an educational map of relationships, not a valid manifest file.

OCI image configuration also describes uncompressed layer identities, often called DiffIDs. The digest in a manifest descriptor may identify compressed blob bytes, so it must not be automatically equated with the corresponding DiffID. For this lesson, distinguish the referenced object and representation before comparing any two hashes. Detailed content-store implementation belongs later.

### 5.3 Multi-platform image indexes

A platform usually describes an operating system and processor architecture, and may include additional fields such as CPU variant or operating system version. OCI uses architecture names such as `amd64` and `arm64`. `amd64` is the commonly used platform label for the x86-64 ISA family; it does not mean only AMD processors can run it.

An OCI image index is a higher-level object that can refer to multiple manifests, commonly including platform-specific images. An index can have other entries as well; it is not restricted to exactly one image per architecture.

```text
predictor:1.0
      |
      v
Image index I1 (digest D-I1)
      |
      +-- linux/amd64 ---> Manifest M-A (digest D-MA)
      |                      +-- config C-A
      |                      +-- ordered layers L-A1, L-A2
      |
      +-- linux/arm64 ---> Manifest M-B (digest D-MB)
                             +-- config C-B
                             +-- ordered layers L-B1, L-B2
```

A typical client chooses a suitable manifest based on the requested or detected execution platform and available metadata. The two manifests can package different compiled binaries and dependencies. Some content blobs may be shared if their bytes are identical.

An index digest pins the index content, including its referenced descriptors. A selected manifest digest identifies a particular platform-specific artifact. When recording a deployment, identify which digest type you have, the selected platform, and the selected manifest digest when available. The same index on two different platforms need not lead to identical executable bytes.

### 5.4 Distinguish related identities

| Identifier | Identifies | Does not establish |
|---|---|---|
| Tag | Current or policy-controlled named reference | Exact content independent of time |
| Index digest | Exact index bytes and referenced descriptor set | Identical selected binary across platforms |
| Manifest digest | Exact manifest bytes and referenced objects | Publisher trust or runtime behavior |
| Config digest | Exact configuration blob | Identity of an entire runtime instance |
| Layer digest | Exact referenced layer blob bytes | Identity of the entire image |
| Container ID | A particular engine-managed instance within its scope | Identity of the image's distribution manifest |

Engine-displayed image IDs and distribution digests may refer to different objects. Do not compare them as though they must be identical. Record their meanings and scope rather than merely writing down a hash-looking string.

## 6. Filesystem layers: how an image provides a root filesystem

### 6.1 Ordered changes instead of unrelated disks

A filesystem gives applications paths through which to access files. An image can represent a root filesystem through ordered filesystem changes rather than as one monolithic disk image. These changes can add files, replace their contents or metadata, or represent removal of earlier entries. They are not individually bootable operating systems.

Consider three fictional layers applied from base to top. The values below are short file contents for reasoning, not actual files on your device.

| Path | Layer 1: base | Layer 2: dependencies | Layer 3: application | Final image view |
|---|---|---|---|---|
| `/usr/bin/python` | interpreter | unchanged | unchanged | interpreter |
| `/app/defaults.txt` | `mode=demo` | `mode=test` | unchanged | `mode=test` |
| `/app/predict.py` | absent | absent | added | application file |
| `/tmp/build-note.txt` | `draft` | removed | unchanged | absent |

```text
             Image root filesystem view
             /usr/bin/python
             /app/defaults.txt = mode=test
             /app/predict.py
             /tmp/build-note.txt absent
                         ^
                         |
             Layer 3: add application
             Layer 2: replace settings, hide build note
             Layer 1: base files
```

A removal in a later layer can be represented by a whiteout (a special marker interpreted when applying layer changes). That makes the earlier file absent in the merged view. It does not necessarily remove the earlier bytes from the original layer blob. As a result, removing a sensitive file in a subsequent image-build step is not a reliable way to erase it from an already-created lower layer. Do not put secrets in image layers or build metadata in the first place.

### 6.2 Reuse of immutable content

Common container systems retain image content by identity and can reuse identical layers across different images or containers. This helps reduce duplicate storage and transfers. Immutable means that changing the bytes produces a different content object; it does not mean the registry cannot delete an object or update a tag.

The exact physical layout depends on the storage backend. Some engines use union-style filesystems and copy-on-write layers, others use snapshotters or other mechanisms. The OCI distribution format does not require one particular local filesystem implementation. Do not assume that every engine exposes identical directories, disk-usage counters or storage overhead.

### 6.3 A container's writable layer

In a common Docker-style layered implementation, image-backed filesystem content is treated as read-only, and a particular container gets a private writable layer. The container sees a merged filesystem view. When it creates a file in an ordinary writable path, the new content belongs to the container's writable layer. When it changes an existing lower-layer file, a copy-on-write implementation may first copy the relevant file or data into the writable layer before changing it.

```text
Container A merged view                  Container B merged view
  /app/defaults.txt = mode=A              /app/defaults.txt = mode=test
  /app/predict.py                         /app/predict.py
  /work/report.txt = result-A             /work/report.txt absent
             |                                       |
             v                                       v
    Writable layer A                         Writable layer B
    - changed defaults                       - no report
    - new report                                     |
             |                                       |
             +-------------------+-------------------+
                                 |
                    Shared read-only image content
                    Layer 3: application
                    Layer 2: dependencies
                    Layer 1: base
```

Assume no mounted storage at these paths and no separate explicit sharing mechanism. Container A's modifications do not modify the original image and do not automatically become visible to B. If the applications are authorized to communicate or use shared storage, information can still pass through those channels. The writable-layer distinction is not a universal security guarantee.

If the container is configured with a read-only root filesystem, ordinary writes there may fail. Other separately configured writable mounts can still be available. Runtime permissions, filesystem flags, storage quotas and device capacity affect the result.

### 6.4 Copy-on-write intuition and storage impact

Suppose a 200 MiB file is present in a read-only image layer. A container changes one small record inside it. With a file-level copy-up implementation, the first modification may cause approximately the entire file to be copied into the writable layer. The exact overhead depends on filesystem and storage technology; block-level copying, compression, sparse allocation and other implementation details can alter the result.

This is why a write-intensive application should not assume that its small logical changes correspond to equally small physical writes. Use an explicitly designed and authorized storage arrangement for durable or write-intensive state. The actual performance must be measured under controlled conditions, not inferred from a diagram.

## 7. Image configuration, runtime configuration and process execution

### 7.1 What the image specifies

Image configuration can describe the target platform, default execution arguments, environment defaults, working directory and default user, among other metadata. These describe defaults for constructing an execution environment. They do not by themselves authorize the application, reserve physical resources, configure all networking or guarantee compatibility.

For example, consider this synthetic configuration card. It is not executable configuration and is not complete OCI JSON.

```text
Image: fictional predictor M-A
Platform: linux/amd64
Default entrypoint: /usr/bin/python
Default arguments: /app/predict.py
Working directory: /app
Default user: 10001
Default environment: APP_MODE=demo
```

An engine can combine those defaults with an authorized request: for example, a different allowed argument, a memory limit or a storage mapping. The effective process configuration must be examined rather than inferred solely from the image defaults. The default user field, in particular, does not guarantee safe permissions in all environments.

### 7.2 Responsibilities from image to process

A typical system separates the image format from the lower-level runtime environment. An engine or image manager resolves image references and prepares content. A lower-level OCI runtime can receive a prepared bundle containing a root filesystem and runtime configuration describing the actual process and execution environment. Different implementations divide responsibilities differently; some operations are delegated to other components.

```text
Image reference and selected platform
                 |
                 v
Image manager / container engine
  - resolve and obtain authorized content
  - assemble effective configuration
  - prepare root filesystem and storage mappings
                 |
                 v
Runtime bundle / equivalent environment
  - root filesystem
  - effective process arguments and working directory
  - namespace, resource and permission configuration
                 |
                 v
Container runtime and kernel cooperation
  - establish execution context
  - start the requested application
                 |
                 v
Application process (CPU instructions, RAM, files, system calls)
                 |
                 v
Execution host kernel -> physical or virtual hardware
```

The root filesystem supplies the visible software files. Namespaces and mounts help establish resource views. Cgroups provide resource accounting and controls where configured. Permissions and security policies remain distinct. The executing program issues system calls to the kernel; the packaged image does not execute instructions by itself.

On a Windows or macOS desktop running Linux containers through a managed Linux VM, the execution host kernel in this diagram is the Linux kernel inside that VM. On a native Linux engine it is the native host kernel. The next lesson develops those kernel relationships further.

### 7.3 Configuration versus actual behavior

| Question | Evidence needed |
|---|---|
| Which software was selected? | Resolved image identity and platform |
| What was requested to run? | Effective process arguments and working directory |
| Which files were visible? | Prepared root filesystem and mount configuration |
| What resource limits were applied? | Effective runtime configuration and relevant kernel evidence |
| Did the application actually run? | Authorized process/lifecycle evidence and relevant output |
| Did it produce the intended result? | Workload-specific result validation |

Image metadata is not evidence that the application ran successfully. A container state of running does not prove that a service is healthy or that its predictions are correct. An exited process does not necessarily indicate an error: a batch task may complete normally. Always interpret state and exit information in the context of the intended workload.

## 8. Container lifecycle: create, start, stop and remove

### 8.1 Common engine-level lifecycle

The following is a Docker-style conceptual lifecycle. It describes typical retained containers without automatic removal. Other engines may use different state names, storage policies or restart mechanisms.

```text
Image available locally
          |
          | create container record and writable storage
          v
       Created
          |
          | start application
          v
       Running  -------------------+
          |                         |
          | process exits or stops  |
          v                         |
       Stopped/Exited               |
          |                         |
          +-- start same container -+
          |
          | remove container
          v
       Removed
       (container-specific writable layer discarded)

Image content and separately managed named storage may remain.
```

The engine-level operation that creates and runs a new instance is not the same as starting an already existing stopped instance. In Docker, `run` generally creates a new container and starts it; `start` starts an existing container. These names are included for recognition only. Do not issue any lifecycle command in this lesson.

A stopped, retained Docker container normally keeps its configuration and writable layer. Starting it again creates a new execution of the application in that retained container environment; the process's previous RAM state is not automatically restored. Removing the container normally discards its writable layer. Automatic removal and other lifecycle policies can eliminate a container when its process exits, so first establish which policy applies.

### 8.2 OCI runtime states are a different level

At the lower OCI runtime interface, the specification defines creating, created, running and stopped states, and operations to prepare, start and delete an execution environment. The OCI start operation applies to a created runtime container. An engine may implement restarting a retained high-level container by creating another lower-level execution environment using retained state. Do not assume that the high-level engine state machine and low-level runtime state machine are identical.

### 8.3 Lifecycle operations and data

The table assumes ordinary Docker-style behavior, a retained image, a separately managed named volume that is not removed, no automatic removal and a writable root filesystem. A dash means the operation is not applicable to that item. These are expected effects under the given assumptions, not observed results.

| Operation | Image | Process RAM | Writable layer | Separate named volume |
|---|---|---|---|---|
| Create from image | Reused | No application execution yet | New empty changes | May be associated by configuration |
| Start created instance | Unchanged | New process state | Retained | Accessible if mounted |
| Stop or exit | Unchanged | Previous process state ends | Retained | Retained |
| Start same retained instance | Unchanged | New process state | Earlier changes available | Accessible if correctly mounted |
| Remove stopped instance | Normally remains | Already ended | Discarded | Retained under stated policy |
| Create replacement from same image | Reused | New process state | New layer | Available only if associated appropriately |

Removing image references or image content is a separate operation; it may be restricted by dependencies or retention rules. Removing volumes is another distinct operation. Do not infer that stopping an application frees every byte of storage or that removing an image deletes application databases.

### 8.4 Recognize failure and recovery boundaries

Consider a process that exits after writing a report. If the container is retained, the report might still exist in its writable layer. If the engine automatically removed the instance, that layer may be gone. If the report was stored in separately managed storage, it might remain there independently. A correct investigation starts with an authorized record of the instance identity, lifecycle policy, storage mapping and relevant evidence. It does not begin by deleting or recreating the container.

## 9. Persistent storage and data ownership

### 9.1 What does persistence mean here?

Persistence relative to a container means the data is intended to survive the end of that particular container's lifecycle. It does not mean permanent retention, disaster recovery, successful flushing of every buffered write or protection against physical failure.

A mount associates storage with a path in an execution environment. At that path, filesystem operations can be directed to the mounted storage rather than to the underlying image and writable-layer view. Mounts do not inherently copy all files or make all container data persistent.

```text
Container A's visible filesystem

 /app/predict.py ------> read-only image-backed files
 /work/tmp.txt --------> container A writable layer
 /results/report.csv --> mounted storage V1
                                  |
                                  v
                         separately managed storage
                         outside A's writable layer

If A is removed, the private writable layer is discarded.
V1 is retained only if its separate lifecycle and policy preserve it.
```

The mount target matters. If the intended durable output path is `/results` but the application actually writes to `/work`, the output may be stored in the writable layer rather than the volume. Verify the path and application behavior; naming a volume does not automatically protect every file.

### 9.2 Named volumes, bind mounts and tmpfs

| Storage option (common Docker terminology) | Storage relationship | Typical use | Main caution |
|---|---|---|---|
| Container writable layer | Owned by one container's retained filesystem state | Temporary intermediate files | Lost upon container removal |
| Named volume | Engine-managed storage with separate identity | Durable application output or database state | Lifecycle, backup, capacity, access and retention still need management |
| Bind mount | Existing file or directory on execution host mapped into container | Authorized access to specific existing data | Can expose host files and permit modification if writable |
| tmpfs mount (Linux awareness) | Temporary memory-backed filesystem | Short-lived data not intended for durable retention | Consumes memory; data is not durable, and swapping may occur depending on configuration |

A named volume usually survives the removal of a referencing container unless separately deleted or affected by storage policy. Anonymous volumes can have different cleanup behavior, including automatic removal in some situations. A bind mount refers to a path on the daemon's execution host; for a remote daemon, that is not necessarily the client workstation. In desktop VM backends, file-sharing components may mediate access to physical desktop paths. Do not assume an arbitrary host path is available or authorized.

Mounting over an existing container directory can obscure its original contents while the mount is active. Some engines may initialize an empty volume from existing directory contents under particular defaults; this is not a universal rule for mounts. An unexpectedly empty directory can therefore indicate a mount or initialization issue rather than deleted image data.

### 9.3 Worked example — two containers and a report

Assume containers A and B are created from the same image. Each has its own writable layer. They have no shared mounts initially. The base image does not contain the output file.

1. A writes `/work/report.txt` into its writable layer. B does not automatically see that file.
2. A stops but is retained. The report normally remains in A's layer.
3. A starts again. The report is still present if no other operation changed it.
4. A is removed. Its private writable layer, including that report, is discarded.
5. A replacement container C uses the same image. The image does not contain A's report; C starts with a new writable layer.

Now consider a separate, hypothetical configuration: A has named storage V mounted at `/results` and writes `/results/report.txt`. V is retained when A is removed. If a replacement C mounts the same V at the appropriate path and has permission, it can access the stored report. It must not assume that data written outside `/results` survived.

These are paper predictions under explicit assumptions. No image, container, file mount or storage resource is created during the exercise.

### 9.4 Shared storage and concurrent access

Suppose A and B are both authorized to access the same volume. They may see data written by each other. Sharing a filesystem does not automatically coordinate their writes. Two writers can overwrite data, observe incomplete updates, or conflict with application-specific locking requirements. Some databases require exclusive access or their own supported multi-process coordination mechanisms.

Design decisions must identify which application owns the data, whether readers or writers are allowed, how updates are coordinated, which permissions apply, and how recovery is performed. A durable data store still needs an appropriate backup and restoration strategy. Image rollback cannot by itself reverse incompatible changes to a shared database schema or recover missing user data.

## 10. Compatibility, reproducibility and image trust

### 10.1 Platform compatibility is necessary but not sufficient

Recall Lesson 04: software must execute instructions understood by the processor, and its operating system interface must be supported. Packaging an application in an image does not remove these requirements.

| Available execution environment | Selected image | Foundational decision |
|---|---|---|
| Linux on x86-64 | `linux/amd64` | Native candidate; verify additional requirements |
| Linux on Arm64 | `linux/amd64` only | Not a native ISA match; a supported translation mechanism or a different image may be required |
| Linux on Arm64 | `linux/arm64` | Native candidate; verify additional requirements |
| Windows desktop with an approved Linux VM backend | `linux/amd64` | Check the Linux execution environment's actual architecture and support, not merely the desktop OS label |
| Native Linux kernel | `windows/amd64` | Not an ordinary native Linux-container candidate; needs an appropriate Windows execution environment |

A matching OS and architecture label is only the first gate. The actual program may require particular CPU instruction extensions, kernel features, system calls, ABI-compatible libraries, device support, sufficient memory or authorized access to external services. A foreign-ISA execution path may use translation, but its availability, accuracy and performance must be verified in the specific environment. Do not enable emulation, modify firmware or change runtime configuration to make an exercise succeed.

For AI workloads, a packaged GPU library is not equivalent to an available GPU. The image may contain user-space acceleration software, but the actual hardware, device permissions, compatible drivers and execution backend remain separate requirements. A CPU-only workstation cannot acquire physical GPU capacity merely by selecting an image containing CUDA-related libraries. GPU internals and operational device configuration belong to later modules.

### 10.2 Reproducibility: what exactly should be recorded?

Imagine that an inference service works during development but produces different results when another engineer tests it. The two engineers both report using `predictor:latest`. That label alone does not demonstrate they selected the same artifact. Even if their selected manifest digests match, additional variables may explain a difference.

An image improves the ability to reproduce the software environment because the packaged content has a stable identity. However, distinguish three questions:

- **Artifact reproducibility:** did we select the exact same packaged content?
- **Execution-environment reproducibility:** did we use compatible hardware, kernel, runtime settings, resources and external dependencies?
- **Result reproducibility:** did the application produce equivalent results given the intended data, model, configuration and evaluation criteria?

For AI engineering, record a minimal run identity card, using non-sensitive identifiers in an authorized private workspace.

| Field | Example entry (fictional) | Why it matters |
|---|---|---|
| Image reference at selection | `predictor:1.0` | Human-readable release label |
| Index digest, if applicable | D-I1 | Identifies the multi-platform reference object |
| Selected manifest digest | D-MA | Identifies the selected image artifact |
| Execution platform | Linux / amd64 | Establishes the platform context |
| Application/model version | APP-1 / MODEL-3 | Distinguishes service code and model artifact |
| Dataset or input fixture version | SYNTH-DATA-2 | Establishes input identity |
| Relevant effective settings | CPU-only, demo mode | Establishes behavior-affecting context |
| Resource constraints | 1 GiB memory, 1 CPU-equivalent quota | Supports interpretation of resource failures |
| Storage ownership | Separate output store V1 | Identifies where results reside |
| Evidence status | Simulated; no run | Prevents a false execution claim |

The CPU quota is a resource allowance, not ownership of a dedicated processor. The digest labels and version labels here are fictional. Real records should distinguish image identity from model and dataset identity; a model obtained at runtime is not necessarily part of the image digest. Do not store raw tokens, environment dumps, credentials, sensitive dataset paths or identifying information in a learning record.

A reproducible execution environment does not guarantee deterministic numerical output. Parallel processing, random-number generation, accelerator libraries, hardware differences and mutable external services can affect results. Those mechanisms and ML-specific reproducibility controls are studied later. At this stage, identify the missing evidence instead of promising identical outputs.

### 10.3 Identity, integrity, authenticity and safety

These concepts answer different questions:

| Concept | Question answered | Example of a remaining limitation |
|---|---|---|
| Content identity | Which exact bytes were referenced? | A malicious artifact can have a valid digest |
| Integrity verification | Do the received bytes match the expected identity? | The expected digest could come from an untrusted source |
| Authenticity | Does verified evidence associate content with an expected signer or publisher? | A valid signature does not prove absence of vulnerabilities |
| Provenance | What is known about how and from what inputs the artifact was produced? | Evidence must be verified against a trust policy |
| Vulnerability assessment | Are relevant known weaknesses detected? | A scan cannot establish absence of all vulnerabilities |
| Authorization and execution safety | May this workload run in this environment with these privileges and resources? | Approval is contextual and may change |

A signature is a cryptographic mechanism for verifying an association between signed data and a signing identity under a defined trust model. An attestation is a statement about an artifact, such as how it was built. The existence of an attestation does not establish its truth or authenticity without verification. A software bill of materials (SBOM) is an inventory of software components; it can help evaluate dependencies but is not a security certification.

A digest alone cannot tell you whether the artifact was built by an approved organization, contains a secret, violates a license, or runs a harmful program. An engineering team needs a trusted source of expected identity, a suitable provenance and security policy, and a separately authorized execution environment. Detailed image signing, policy enforcement, dependency scanning and supply-chain automation belong to later DevOps and security modules.

### 10.4 Secrets and image contents

Do not place API keys, SSH private keys, access tokens, passwords or private datasets in image layers or image metadata. Do not assume that marking an image private eliminates the risk of accidental disclosure. People or services with authorized access to its content may still retrieve earlier layers, configuration or build-related records.

A build step that adds a secret and a later step that removes it can leave the secret in the earlier layer. Build arguments and image environment defaults are also inappropriate locations for secret material. In later authorized workflows, use an approved secret-management mechanism appropriate to build-time or runtime requirements. If an actual secret is suspected to have been exposed, stop and report it to the authorized owner; credential rotation and incident handling must follow approved procedures. Never inspect or reproduce the suspected secret for this exercise.

### 10.5 A decision sequence before using an artifact

```text
Identify the required application and allowed source
                         |
                         v
Resolve and record the expected artifact identity
                         |
                         v
Assess publisher/provenance and applicable security policy
                         |
                         v
Check OS, ISA, kernel, devices and runtime support
                         |
                         v
Check authorized resources, storage, permissions and cost
                         |
                         v
If a mandatory gate fails or is unknown: stop and revisit
If all gates pass: candidate for separately authorized execution
```

A candidate is not a proven successful deployment. This lesson does not authorize pulling, building or running any artifact, even when its metadata looks compatible.

## 11. Worked storage calculations and engineering trade-offs

### 11.1 Units and accounting boundaries

Use binary units consistently in the following examples: 1 MiB = 1,048,576 bytes and 1 GiB = 1,024 MiB. Decimal MB and GB are different units. A registry descriptor's size refers to bytes of a particular referenced object, not necessarily its expanded local storage requirement. A compressed layer may require more space when unpacked; a local engine may also retain compressed content, snapshots, metadata, cache and logs.

The calculations below are intentionally simplified, synthetic accounting models. They do not describe actual Docker disk usage, transfer rates or measured performance. Keep an explicit boundary around what is counted and what is omitted.

### 11.2 Worked example A — layer reuse

Suppose two platform-compatible images are present in one local content store. Assume a hypothetical accounting system stores each identical expanded layer once, with no compression, metadata, cache or backend overhead in this part of the model.

| Layer | Image A | Image B | Assumed storage |
|---|---|---|---:|
| L1 | Yes | Yes | 120 MiB |
| L2 | Yes | Yes | 80 MiB |
| L3-A | Yes | No | 30 MiB |
| L3-B | No | Yes | 50 MiB |

A naive sum of both logical image totals gives:

```text
Image A = 120 + 80 + 30 = 230 MiB
Image B = 120 + 80 + 50 = 250 MiB
Naive total = 230 + 250 = 480 MiB
```

Under the stated reuse assumption, the distinct layer content totals:

```text
Distinct content = 120 + 80 + 30 + 50 = 280 MiB
Difference = 480 - 280 = 200 MiB
```

The 200 MiB difference is the common content counted twice in the naive sum. It is not a guarantee of actual physical space saved; different storage stores, platforms, representations and implementation details can change what is reused.

Now add three container-specific writable layers: 12 MiB, 18 MiB and 20 MiB. A named volume uses 100 MiB, and logs are estimated at 30 MiB. Under the same simplified assumptions:

```text
Distinct image content       280 MiB
Writable layers               50 MiB
Named volume                 100 MiB
Logs                          30 MiB
Accounted total              460 MiB
```

Removing the first container discards its 12 MiB writable layer under ordinary lifecycle behavior. The model's accounted total falls to 448 MiB if every other counted component is unchanged. Real disk reclamation may differ because of retained references, metadata, filesystem behavior, logging policy and other factors. Do not delete actual resources to verify this model.

### 11.3 Worked example B — download versus unpacked storage

Suppose a fictional image has 180 MiB of compressed content required for a hypothetical transfer and 430 MiB of expanded filesystem content. If both representations are retained separately, the planning subtotal is 610 MiB, not 180 MiB. Add 90 MiB for separately assumed temporary space and metadata:

```text
180 + 430 + 90 = 700 MiB planned storage
```

This is a conditional estimate, not a universal pull-space formula. The actual engine may reuse content, retain different representations or use a different snapshotting mechanism. Network transfer can also include protocol overhead, configuration, manifests, retries or cached content. The important distinction is that transferred bytes, expanded content and local physical footprint are separate quantities.

### 11.4 Worked example C — conservative disk admission

An imaginary execution host has 2,048 MiB of free disk space. Its owner requires at least 1,024 MiB to remain free. A proposed additional workload has these incremental planning requirements, assuming no existing reusable content:

| Component | Planned addition |
|---|---:|
| New image content and expanded representation | 600 MiB |
| Writable-layer growth | 150 MiB |
| Persistent output | 200 MiB |
| Logs, metadata and temporary space | 150 MiB |
| Total | 1,100 MiB |

```text
Permitted incremental allocation = 2048 - 1024 = 1024 MiB
Proposed allocation = 1100 MiB
Excess = 1100 - 1024 = 76 MiB
Expected remaining headroom = 2048 - 1100 = 948 MiB
```

The proposed plan fails the conservative disk gate because 948 MiB is less than the required 1,024 MiB reserve. Do not remove images, change limits, install additional storage or run the workload to force a pass. Record the rejected candidate and the constraint that failed. A separate RAM, CPU, security and permission check would also be required even if the disk calculation passed.

When starting from a measured free-space value, count only incremental additions and expected growth; do not count bytes already reflected in that free-space value a second time. If any required estimate is unavailable, the planning result is incomplete rather than automatically safe.

### 11.5 Real engineering applications

| Application | Why image identity matters | Why runtime data must be treated separately |
|---|---|---|
| Backend API | Teams can test and promote a known software artifact | Requests, logs and customer records have separate retention requirements |
| Data engineering batch job | Processing code and dependencies can be versioned | Inputs, outputs and checkpoints must have explicit ownership |
| ML inference service | Model-serving code can be packaged consistently | External model files, evaluation datasets and runtime settings may vary |
| CI build worker | A known toolchain image helps reproduce builds | Build output and caches require separate lifecycle decisions |
| DevOps rollback | A previously retained image can be selected again | Old code may not be compatible with updated external state |

Containers can reduce packaging friction and duplicate content, but add image storage, artifact management, runtime and security responsibilities. Small images are not inherently secure; large images are not inherently slow. A separate writable layer can be convenient for temporary work but can create unexpected space growth. Persistent storage offers independent lifecycle management but introduces data access, retention, backup and concurrency requirements. Select a design from requirements and evidence, not from a universal preference for containers.

## 12. Common misconceptions and evidence-based troubleshooting

### 12.1 Correct the misconception

| Incorrect statement | Correct reasoning |
|---|---|
| An image is a running application. | An image is a stored artifact; execution requires a prepared environment and process. |
| A Linux image includes a separate booted kernel for every container. | Ordinary Linux containers use the execution host's Linux kernel. |
| `latest` proves which content ran. | A tag is a reference; resolve and record the actual digest and platform. |
| A tag always changes when a new image is released. | Tag behavior depends on repository policy and publisher actions. |
| All hashes shown by an engine identify the same thing. | Index, manifest, configuration and layer hashes identify different content objects. |
| An image digest proves the image is trustworthy. | Identity and provenance, vulnerability assessment and authorization are separate. |
| All container writes become part of the image. | Ordinary writes go to the private writable layer or a configured mount, not to the original image. |
| Stopping a container always deletes its files. | A retained Docker container normally keeps its writable layer; automatic removal or other policies may differ. |
| A new container from the same image recovers all old files. | It starts with a new layer; independently retained storage must be connected correctly. |
| Every file becomes persistent when one volume is mounted. | Only data at relevant mounted paths follows that storage lifecycle. |
| A volume is a backup. | Persistent storage still needs suitable backup and recovery. |
| A shared volume makes concurrent writes safe. | Coordination and application-specific guarantees are still necessary. |
| Image download size equals local disk use. | Representations, expansion, cache, logs and writable state differ. |
| A matching platform label guarantees execution. | Kernel features, binaries, libraries, resources and device support remain relevant. |
| Removing a file in a later image layer removes earlier bytes. | The lower-layer bytes may remain recoverable in retained content. |

### 12.2 A safe diagnostic methodology

Do not treat the first plausible explanation as the verified cause. For a symptom, identify the affected object, generate alternative hypotheses, request only authorized sanitized evidence, and decide what remains unknown.

| Synthetic symptom | Possible explanations | Evidence needed to distinguish them |
|---|---|---|
| Two engineers get different software despite using the same tag | Tag moved; cache policy differed; different platform selected | Resolved manifest digests, selected platforms, selection times and relevant policies |
| Application cannot start | Incompatible ISA, missing executable, wrong arguments, permissions or required kernel features | Sanitized platform metadata, effective command and authorized diagnostic record |
| Report disappears after replacement | Report was stored in discarded writable layer; wrong volume mounted; report never written | Old storage mapping, lifecycle record, output path and authorized evidence of successful write |
| A directory appears empty after mounting storage | Mount obscured lower files; wrong mount or initialization policy | Sanitized mount configuration and expected file layout |
| Host disk usage rises despite small application writes | Copy-up, logs, cache, volume growth or other workloads | Scoped storage accounting and relevant time-window evidence |
| Container state is running but prediction service fails | Initialization incomplete, application logic issue, dependency unavailable or model missing | Authorized health and application-specific result evidence |

Avoid commands that reveal all environment variables, enumerate unrelated containers, read arbitrary image history, access a remote daemon or expose secrets. The core exercise is based on supplied evidence. If an owner provides approved sanitized metadata, inspect only the permitted fields and avoid recording identifiable system details. A diagnosis remains a hypothesis until adequate evidence supports it.

## 13. Guided practical activity — trace an image and predict container state

**Purpose:** Practise the complete image-to-runtime-to-storage reasoning path. This is a lesson-level activity, not the module's later guided laboratory or assessed project.

**Tools:** Paper or an approved plain-text editor and a calculator. No Docker daemon, image pull, account, network access, software installation, elevated permission, actual mounts or cloud spend is required. Use the synthetic material below. Do not type any example reference into an image-management tool.

**Safety gate:** If someone suggests inspecting an existing image, the image must already belong to an explicitly authorized environment and the metadata must be supplied or viewed in a permitted read-only context. Do not start a stopped engine, query an unknown context or daemon, inspect private configuration, or access image content for secrets. Prefer a sanitized instructor-provided artifact. If that evidence is not available, use the complete paper route; no operational capability is claimed.

### 13.1 Part A — interpret the synthetic image record

```text
Evidence class: Simulated
Repository: learning/predictor
Reference: 1.0
Index: D-I1
  linux/amd64 -> manifest D-MA
  linux/arm64 -> manifest D-MB
Manifest D-MA:
  Config: C-A; os=linux; architecture=amd64
  Default program: /usr/bin/python /app/predict.py
  Ordered layers: L1 (base), L2 (dependencies), L3 (application)
Manifest D-MB:
  Config: C-B; os=linux; architecture=arm64
  Ordered layers: B1, B2, B3
```

All identity labels are placeholders, not actual SHA-256 values. This is a metadata diagram, not complete valid OCI JSON.

1. Draw the repository, tag, index, two manifests, configuration and layer links.
2. Choose the native candidate for a fictional `linux/amd64` execution host.
3. Record the index and selected manifest labels separately.
4. Explain why platform matching alone does not establish safety or execution success.

**Expected reasoning:** The selected candidate is D-MA under the stated platform assumption. D-I1 identifies the index, not the platform-specific executable content. Trust, kernel and dependency compatibility, resource allocation and authorization remain unverified. No image may be launched.

### 13.2 Part B — follow a mutable tag

A supplied synthetic event says the `latest` tag points to D-I1 at T1 and to D-I2 at T2. The existing container A was created from manifest D-MA at T1 and is retained.

Predict what happens to A's image identity after the tag changes. Then explain what evidence you need to identify the image selected by a hypothetical new container B.

**Expected reasoning:** Changing the registry tag does not change A's existing artifact identity. For B, obtain the actual resolved index/manifest, platform and selection policy. Do not assume B necessarily downloads or uses the newly referenced image because local resolution and pull policies can differ.

### 13.3 Part C — trace writes and lifecycle

Assume the image supplies `/app/predict.py` but not any report. Two retained containers A and B use the same D-MA image. They have private writable layers. A has a named volume V1 mounted at `/results`. B has no volume. Both have appropriate permissions for their specified synthetic writes.

| Event | Your prediction before checking |
|---|---|
| A writes `/work/temp.txt` | Where is the file stored? |
| A writes `/results/report.csv` | Which storage owns the report? |
| B reads `/work/temp.txt` | Can B see A's file automatically? |
| A stops normally and is retained | What survives? |
| A starts again | Does its previous RAM state return automatically? |
| A is removed; V1 is retained | Which files are lost or retained? |
| C is created from D-MA and correctly mounts V1 | Which old output can C access? |

**Expected reasoning:** The temp file is in A's writable layer, the report in V1. B cannot automatically read A's private file. Stopping retained A preserves both stored files under the assumptions, but previous process RAM does not automatically return. Removing A discards the temp file with the layer. V1 retains the report, and C can access it with a correct mount and permission. The original image has not changed.

### 13.4 Part D — compute a resource decision

Use the distinct layer content from worked example A (280 MiB), two hypothetical writable layers of 25 MiB each, a 160 MiB output volume and 40 MiB of logs. In this particular synthetic planning card, none of those bytes is already counted in the starting free space, and the categories do not overlap. Assume 1,000 MiB of starting free space and a protected reserve of 500 MiB.

```text
Accounted additions = 280 + 25 + 25 + 160 + 40 = 530 MiB
Available incremental budget = 1000 - 500 = 500 MiB
Excess = 30 MiB
```

Reject the plan: the projected remaining free space is 470 MiB, less than the required reserve. Explain why the correct result is not a recommendation to clean up the actual machine. Real usage and omitted overhead remain unknown.

### 13.5 Part E — evidence and exit record

In `learning-notes.md`, record your two original definitions, the corrected definitions, the image relationship diagram, the lifecycle table, the storage arithmetic and the trust decision. Label supplied data as Simulated and derived arithmetic as Calculated from simulated inputs. State whether any authorized local metadata was actually observed; do not convert an instructor-provided artifact into your own live execution result.

Suggested exit statement: “I compared the supplied synthetic image records and predicted lifecycle and storage behavior. No image was downloaded or executed, no mounts or cloud resources were created, and no actual performance, compatibility or security test was performed.” If your circumstances differ, record only what actually occurred. Correct any mistaken prediction before attempting independent practice.

## 14. Independent practice

Attempt these five exercises without looking at the answer guide. Draw diagrams and show your reasoning, assumptions and units. All fixtures are fictional. Do not execute an image or change an environment to obtain answers.

### Exercise 1 — index and tag resolution

A repository's `stable` tag points to index I5 with a Linux amd64 manifest M5-A and a Linux arm64 manifest M5-B. A later tag change points to index I6. A retained container was created from M5-A. Answer:

- What artifact is the existing container associated with?
- Which candidate would a native Arm64 environment select if it resolves I5?
- Why is knowing I5 insufficient to identify which platform binary executed?
- What additional identity and trust evidence is required before a new deployment?

### Exercise 2 — reconstruct a filesystem view

Layer L1 adds `/app/a.txt` with `one` and `/app/b.txt` with `base`. L2 changes `/app/a.txt` to `two` and removes `/app/b.txt`. L3 adds `/app/c.txt` with `three`. A container changes `/app/a.txt` to `four` in its private writable layer. No paths are mounted.

Draw the final image view and the container view. Explain what remains in the lower-layer content, what another container from the image sees, and what happens when the first container is removed.

### Exercise 3 — lifecycle and durable output

A container writes `/tmp/intermediate` and `/records/result.json`; `/records` maps to an explicitly managed retained named volume. A second container uses the same image but has no mount. The first container stops and is then removed. A replacement container mounts the same retained named volume at `/records`.

Predict the survival and visibility of both files at each step. Identify two reasons why the replacement might still fail to access the retained result, even if the volume exists. Explain why having the volume alone is not a backup.

### Exercise 4 — resource accounting

Images A and B share one 90 MiB layer and have distinct 110 MiB and 140 MiB layers. Assume distinct content is stored once in a single hypothetical store. There are two private writable layers of 35 MiB each, one separate 120 MiB volume, and 25 MiB of logs. All categories are incremental and non-overlapping in the supplied model. The host has 950 MiB free and requires 450 MiB reserve.

Calculate the naive image sum, distinct content sum, total accounted additions, available incremental budget and the pass/reject decision. Explain why the calculation does not establish measured disk consumption.

### Exercise 5 — trust, compatibility and troubleshooting

A team supplies a pinned manifest digest for a Linux amd64 image. Its publisher provenance is unavailable, the planned native Arm64 environment has no verified translation support, and a proposed writable bind mount exposes a host directory containing unrelated data. The team says it must run because the image was pinned.

Identify each separate failed or unresolved gate. Give the safe decision without running commands. Then explain what evidence would be necessary to reconsider the candidate under a separately authorized workflow.

### 14.1 Independent practice — answer guide

1. The retained container stays associated with M5-A; a native Arm64 selection from I5 would typically choose M5-B. I5 references multiple platforms, so record the selected manifest, actual execution platform and effective configuration. Verify approved source, expected content identity, applicable provenance, security policy and authorization before considering execution.
2. The final image contains `a.txt=two`, no `b.txt`, and `c.txt=three`. The container view has `a.txt=four`, no `b.txt`, and `c.txt=three`. Original lower-layer bytes may remain in retained blobs despite later removal or replacement. Another ordinary container from the original image sees `a.txt=two`. Removing the first container discards its private changes under ordinary retained Docker-style lifecycle rules.
3. The intermediate file is private writable state and the result is in separately retained storage. The second container does not see either file automatically. The stopped retained first container keeps its stored state; removal discards its private intermediate, while the result remains in the retained volume. The replacement can access it with the right mount and permission. Incorrect mapping, permission failure, unsuccessful writes or incompatible application expectations can prevent access. Backup and restoration are separate responsibilities.
4. Naive image sum: `(90+110)+(90+140)=430 MiB`. Distinct content: `90+110+140=340 MiB`. Accounted additions: `340+35+35+120+25=555 MiB`. Incremental budget: `950-450=500 MiB`. Reject because the planned additions exceed it by 55 MiB. Actual storage representation, reuse, logs, metadata and other overhead can differ from the synthetic model.
5. Digest identity is not publisher trust. The selected image is not a native ISA match, translation availability is unknown, and the proposed mount violates the data and least-privilege boundary. Deny execution. Reconsider only with independently verified approved provenance, compatible image or separately approved supported execution path, narrowly scoped safe storage, appropriate resources and explicit authorization. A tag or digest cannot override those requirements.

## 15. Knowledge assessment

Answer closed-book. The following twenty questions are a lesson-level formative assessment; they do not replace the module's later acceptance criteria. For each, give a conclusion and explain why it follows. Show arithmetic for numerical questions.

| No. | Question |
|---:|---|
| 1 | What distinguishes an image from a container and a process? |
| 2 | What are the responsibilities of a registry, repository and local image store? |
| 3 | Why is `latest` insufficient evidence that two executions used identical image content? |
| 4 | How many hexadecimal digits represent a 256-bit digest, and why? |
| 5 | What does an OCI image manifest reference? |
| 6 | What does a multi-platform index identify, and what additional identity should be recorded for a specific execution? |
| 7 | Why can a manifest layer digest differ from the layer's DiffID? |
| 8 | What is the purpose of ordered filesystem changes? |
| 9 | Why does removing a file in a later image layer not necessarily erase earlier bytes? |
| 10 | What happens when two containers share image content but one creates a file in its private writable layer? |
| 11 | Distinguish an image's default process settings from effective runtime configuration. |
| 12 | What happens to the private writable layer and process RAM when a retained Docker container stops and starts again? |
| 13 | What happens to the writable layer when the container is removed under ordinary lifecycle rules? |
| 14 | Distinguish a named volume from a bind mount. |
| 15 | Why can a mounted directory hide image-backed files, and why is a volume not a backup? |
| 16 | Can a Linux amd64 image be assumed to execute natively on a Linux Arm64 host? |
| 17 | Does a verified content digest prove authenticity, absence of vulnerabilities or authorization? |
| 18 | Two images share 60 MiB of content and have distinct 90 MiB and 40 MiB layers. What is their distinct content total assuming each layer is stored once? |
| 19 | Free disk is 800 MiB, reserve 350 MiB, and incremental storage demand 500 MiB. Is this plan admissible on the disk gate? |
| 20 | An old container was replaced and its report is missing. What evidence would distinguish writable-layer loss from a misconfigured persistent mount? |

### 15.1 Answer guide

| No. | Expected answer |
|---:|---|
| 1 | Image is a stored content artifact and defaults; container is a particular configured instance; process is the executing program. |
| 2 | Registry distributes content, repository scopes named references and content, local store retains available artifacts. |
| 3 | The tag can resolve differently over time or due to local selection policies and platform choices; record the selected digest and platform. |
| 4 | 64 hexadecimal digits because each represents four bits, and 256 ÷ 4 = 64. |
| 5 | Descriptors for a configuration object and ordered filesystem layers; descriptors include content identity information. |
| 6 | It identifies an exact index referring to manifests; record the selected platform and specific manifest digest. |
| 7 | A descriptor can identify compressed blob bytes; DiffID identifies uncompressed layer content in its tar representation. |
| 8 | They reconstruct the intended filesystem view by applying additions, modifications and removals in order. |
| 9 | Earlier layer blobs may retain the bytes; hiding or removing a path in the merged view is not erasing all stored content. |
| 10 | The new file belongs to the writing container's layer; the other does not automatically see it, and the original image remains unchanged. |
| 11 | Image settings are artifact defaults; the engine combines them with authorized launch-specific arguments, resources, mounts and security settings. |
| 12 | The retained layer ordinarily persists; the earlier process RAM does not automatically return when a fresh process starts. |
| 13 | The private writable layer is discarded, while the original image and separately retained resources have independent lifecycles. |
| 14 | A volume is engine-managed storage with independent identity; a bind mount maps an existing execution-host path. |
| 15 | Mounting storage changes the path's visible contents; a volume can be lost, corrupted or deleted and needs its own recovery strategy. |
| 16 | No; the ISA differs, and an appropriate native variant or verified supported translation path is required. |
| 17 | No; content identity, trust/provenance, vulnerability assessment and permission to execute are distinct. |
| 18 | 60 + 90 + 40 = 190 MiB under the stated model. |
| 19 | No: 800 − 350 = 450 MiB allowed; 500 MiB exceeds the budget by 50 MiB. |
| 20 | Obtain authorized sanitized lifecycle, actual output path, storage mapping, volume identity/retention and successful-write evidence; consider both hypotheses before concluding. |

Suggested self-check: award one point for the conclusion and one for the explanation per question (40 points total). A suggested readiness threshold is 34/40, with questions 9, 13, 16, 17 and 19 correct in full because they represent safety, compatibility, data-loss or resource-admission concepts. This is an instructional self-check, not an official replacement for the module-level assessment. If you miss a question, explain the error, correct it, and solve a changed example without notes.

## 16. Mastery verification and transition

Before completing this lesson, verify that you can do the following independently:

- [ ] Draw registry → tag/index → manifest → configuration/layers → prepared environment → runtime → process.
- [ ] Explain the difference between a tag, a manifest digest, an index digest and an engine-managed container ID.
- [ ] Draw two containers with shared image-backed content and separate writable layers.
- [ ] Trace a new file, a modified image-backed file and a file stored in a separate volume.
- [ ] Predict the effect of stopping, starting, removing and replacing a retained container under explicit assumptions.
- [ ] Identify an appropriate conceptual storage option for durable output without exposing unrelated host data.
- [ ] Distinguish native platform matching, translation support, content identity, provenance and execution authorization.
- [ ] Calculate a conservative incremental storage budget and reject a plan that exceeds the reserve.
- [ ] Explain the risk of placing secrets in layers and why later deletion does not guarantee erasure.
- [ ] Record which evidence was simulated, calculated, documented or observed, without claiming unperformed execution.

### Closed-book transfer challenge

A fictional team uses `service:latest` on an x86-64 development environment and an Arm64 test environment. Its report was written to the private writable layer of a container that was later removed. The new container is running but the report is missing. Give a short technical explanation covering the image reference, platform selection, storage lifecycle, and evidence needed to confirm what happened. Describe a safer future design using separately authorized durable storage and a recorded artifact identity. Do not recommend recovering data by inspecting unrelated host files or executing unknown images.

A satisfactory response identifies the tag's possible variability, distinguishes platform-specific manifest identities, explains that removal normally discards the private layer and does not establish whether a report was written successfully, and proposes independently managed storage with verified mount, permissions, retention and backup. It also states the evidence limitations and does not confuse conceptual reasoning with a live recovery test.

Update `learning-notes.md` with your corrected definitions, diagrams, calculations and remaining uncertainties. Complete the independent exercises and formative assessment before moving on. A missing optional local observation is not a failure of the paper-first conceptual route, but it must remain marked as unavailable or deferred; no practical operation can be declared demonstrated without corresponding evidence.

The next theoretical lesson is `08-host-kernel-guest-kernel-and-wsl-architecture-awareness.md`. It will develop the distinction between the physical desktop operating system, an execution host kernel, guest kernels, WSL 1 translation and WSL 2's managed Linux VM. For now, retain the central principle: an image packages user-space content and defaults, while an execution environment and its kernel actually run the application.
