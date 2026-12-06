# GPU driver, runtime compatibility and device visibility

**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC08-GPU-Monitoring-and-Accelerator-Compatibility/` · **Lesson:** 33 (scheduled 33/66)

## 1. Purpose, prerequisites and outcomes

An AI service can see a GPU in a monitoring utility yet fail when it initializes its compute runtime. Another application can compute successfully without a compiler on its machine. This lesson teaches how to distinguish these situations before spending time or money replacing software or hardware. The objective is a defensible compatibility preflight, not GPU programming or driver installation.

| Prerequisite | Knowledge to reuse |
|---|---|
| [17 — Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | PCI functions, driver binding, guest visibility |
| [29 — NVIDIA inventory](29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | Management interface, device identifiers and version header |
| [30 — GPU process queries](30-nvidia-smi-processes-query-gpu-and-sampling.md) | Identity, process namespaces and scope |
| [31 — GPU topology](31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | Physical versus logical devices and locality |
| [32 — AMD management tools](32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md) | AMD SMI, ROCm SMI and vendor-dependent interfaces |
| [24 — Cgroup limits](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Hierarchical resource boundaries and authorization |

Reuse Module 02 device files, permissions, package review and system administration; Module 01 command status and environment variables; Stage 0 GPU architecture and virtual machines. No new GPU purchase, toolkit installation, container deployment, driver upgrade, framework import or compute test is required. Later programming and AI infrastructure curricula own actual GPU allocation, kernel execution and runtime deployment.

By the end, independently produce a four-row device/driver/runtime-or-toolkit/application inventory, explain at least three visibility boundaries, identify the appropriate exact-release compatibility matrix, classify unknowns and distinguish inventory success from compute success. Diagnose an initialization failure without making speculative changes. Use OBSERVED for actual authorized outputs, DOCUMENTED for vendor requirements, SIMULATED for fabricated scenarios, CALCULATED for derived values, HYPOTHESIS for possible explanations, VERIFIED FINDING only for independently supported claims, and BLOCKED/UNKNOWN for missing evidence. Never relabel a teaching fixture as recorded telemetry.

## 2. The layers of a GPU software stack

A GPU is a hardware execution device. A CPU process submits work through software interfaces. The operating system and vendor driver coordinate device access, memory mappings, command submission, interrupt handling and isolation. Some devices also depend on firmware. The exact implementation is platform-dependent. A kernel driver is privileged OS code; an application normally calls user-space libraries rather than writing to GPU registers itself. A user-mode driver exposes vendor compute interfaces and communicates with the kernel-side component. A runtime supplies higher-level APIs for device selection, allocation, dispatch and synchronization. A toolkit is the collection of development resources, such as headers, compiler, debugger and libraries. The application may bundle runtime libraries, depend on packages already installed or load a mixture of components under the platform's loader rules.

**ILLUSTRATIVE — logical paths, not a literal call stack for every platform**

```text
      AI application / framework / compiled extension
                        |
       Compute runtime (CUDA runtime / HIP runtime)
                        |
          User-space driver and vendor libraries
                        |                 Management CLI
                        |                 (nvidia-smi / amd-smi)
                        |                       |
                        |                 Management library
                        |                       |
               Kernel driver / OS interfaces <--+
                        |
          Assigned GPU / firmware / memory / engines

 Development path: toolkit compiler + headers + libraries
               -> application binary or extension
```

The management path and compute path share some dependencies but answer different questions. An inventory report proves that a particular management operation returned usable information at a particular scope. It does not exercise the same APIs, load all required compute libraries or prove a GPU kernel produces correct results. A compiler's version command does not require that a GPU is assigned to the machine. A development workstation may compile code for a separate deployment server; a runtime-only inference image can intentionally exclude compiler packages. The distinction matters when designing smaller images and reducing deployment dependencies.

| Layer | Examples | Question to answer |
|---|---|---|
| Hardware | Physical GPU, virtual function, partition | What exact device is assigned and supported? |
| Kernel/driver | NVIDIA kernel-mode component; Linux amdgpu | Is the expected device interface available and correctly bound? |
| User-space driver | NVIDIA CUDA driver library; AMD user-mode stack | Is the required driver ABI accessible to the process? |
| Runtime | CUDA runtime, HIP/ROCr stack | Which compute environment is actually used? |
| Toolkit | `nvcc`, `hipcc`, headers and development libraries | Are build tools needed and available? |
| Application | Framework wheel, executable, extension, container image | Which accelerator backend, architectures and dependencies does this build require? |

An ABI is a binary-level contract: how compiled software calls functions, interprets data structures and links symbols. Two components with similarly named versions can have incompatible ABIs. A compatible major-version label alone does not establish the entire stack. A module file on disk may not be the currently loaded module. A loaded module may not bind the intended device. A library package listed by a package manager may not be the file chosen by the application's loader. Each observation addresses only one layer.

## 3. NVIDIA CUDA compatibility and version evidence

CUDA denotes NVIDIA's compute platform, not one universal installed version. Read the name of the version field before interpreting its number. Older `nvidia-smi` headers use `Driver Version` and `CUDA Version`; newer documentation uses `KMD Version` and `CUDA UMD Version`. KMD refers to the kernel-mode driver; UMD refers to the user-mode driver. The CUDA compatibility label describes the CUDA level supported by the reporting driver, not the locally installed compiler or every runtime loaded by an application.

| Evidence | Meaning | Does not establish |
|---|---|---|
| `nvidia-smi` version header | Driver and supported CUDA level as reported | Toolkit installation, correct compute execution |
| `command -v nvcc` | Compiler command resolves in this shell | All toolkits installed, compiler health |
| `nvcc --version` | Selected compiler reports toolkit/build version | Runtime actually loaded by target process |
| Application build metadata | Intended backend and build/runtime requirements | Actual resolved libraries, successful initialization |
| Approved runtime discovery report | Runtime found device(s) | Correct computation or adequate performance |
| Correct completed compute smoke test | A bounded workload worked under stated conditions | Universal application compatibility or production capacity |

Three compatibility paths exist in NVIDIA's documentation. Backward compatibility allows many applications built for an older CUDA version to run with a newer supported driver, subject to hardware and application constraints. Minor-version compatibility allows supported applications within a CUDA major family to run on a sufficiently recent driver from that family's supported range, with restrictions. Forward compatibility uses a documented compatibility package and is restricted by driver, platform and GPU support; it is not a general permission to mix arbitrary versions. A feature may need a newer driver even when the family-level minimum is satisfied. PTX (intermediate device code) compiled just in time by an older driver can have different requirements from an application carrying compatible native GPU machine code. A package-specific minimum can be stricter than the general family minimum.

Study the [CUDA compatibility guide](https://docs.nvidia.com/deploy/cuda-compatibility/latest/index.html), its [minor-version compatibility table](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html), the exact toolkit release notes, and the framework/application's own release requirements. Use the installed OS and architecture, not a table from a different platform. For a fixed study example, the [CUDA 12.4 release notes](https://docs.nvidia.com/cuda/archive/12.4.0/cuda-toolkit-release-notes/index.html) distinguish the toolkit-associated driver from the minimum driver for minor-version compatibility. **DOCUMENTED historical example (Linux x86_64):** Table 2 lists CUDA 12.x minor-version compatibility minimum 525.60.13, while Table 3 lists CUDA 12.4 GA toolkit-associated driver 550.54.14 or later. A fictional observed driver 535.104.05 meets the first numeric minimum but is below the second number. This does not establish a supported application: evaluate the actual compatibility path, feature restrictions, GPU, OS and app requirements. Do not treat the toolkit-associated number as a universal minimum for running every 12.4 application. These archived values are not current installation advice. Numeric driver versions must be compared as ordered components when the documented requirement permits a minimum comparison. Never interpret a version as a decimal fraction or compare strings alphabetically. For example, 550.9.0 is less than 550.54.14 because the second components are 9 and 54. CUDA 12.10 is not decimal 12.1. Do not use this NVIDIA-style comparison across AMD versions, operating-system package suffixes, different vendor release branches or a matrix of discrete supported combinations.

### Roadmap example — hypothetical missing compiler

**SIMULATED:** Driver reports CUDA 12.x compatibility. `command -v nvcc` finds no command. The application manifest says that it ships CUDA runtime libraries, but its exact build and driver requirements have not yet been checked. This is not a demonstrated incompatibility. The correct findings are management discovery reported successful, compiler not found in this shell, toolkit installation unknown, application-loaded runtime unknown and computation unverified. Check the exact driver number, GPU model, runtime build and vendor requirements next. Installing a toolkit solely because the compiler is absent may waste time, disk space and maintenance effort. Installing a new kernel driver without a controlled plan can disrupt all GPU workloads.

## 4. AMD ROCm and framework compatibility

ROCm is AMD's compute software ecosystem. HIP provides a programming/runtime interface; ROCr supplies low-level runtime services on supported Linux AMD systems. The Linux amdgpu driver supplies device interfaces. AMD SMI and older ROCm SMI are management tools, not proof of HIP compute capability. `rocminfo` reports HSA system attributes and agents, including CPU agents; it is not by itself proof of GPU kernel execution. `hipcc` is a compiler driver; its report is build-tool evidence, not a runtime test.

ROCm support is a documented combination of accelerator model/architecture, OS and kernel, driver and ROCm release, platform type, and application/framework build. Check the matching [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html) and any separate Radeon, Ryzen, Instinct, virtualization or WSL guidance relevant to the actual device. Do not assume that every AMD display-capable GPU supports ROCm compute. A combination absent from the applicable support matrix has not been established as officially supported; this is not proof it physically cannot run. Match version-specific documents, record their exact titles and release identifiers, and obtain application-owner confirmation when a framework has separate dependencies.

Framework builds matter. A CPU-only build may import normally and still have no accelerator backend. PyTorch ROCm builds reuse much of the `torch.cuda` API; the name of that API alone does not prove NVIDIA is the backend. In an authorized existing application report, `torch.version.hip` and `torch.version.cuda` can distinguish build metadata, while an availability check is only a discovery/initialization indicator. Even a true availability result is not a correctness test. Importing a framework can initialize libraries or allocate resources; this lesson does not instruct you to import or call it on live hardware. Review the existing application's supplied manifest or sanitized logs instead. A framework may ship shared libraries in a wheel or image; custom extensions may need a locally installed toolkit even when ordinary inference does not.

**Version inventory worksheet:** record the package or image identifier (redact registry account details), Python/ABI if relevant, framework version, accelerator backend, required device architecture, exact driver requirement, runtime/library release, toolkit if compilation required, and supported platform. Separate intended dependencies from observed loaded dependencies. The dynamic loader may resolve libraries using embedded search paths, loader configuration, environment and package conventions; `PATH` selects executable lookup, not every shared library. `LD_LIBRARY_PATH` can influence shared-library lookup but is not a universal solution. Never copy an arbitrary library, replace a symlink, set a global search path or run untrusted binaries to force compatibility. Loader and binary inspection are covered in upstream/later lessons; a manifest alone does not show the actual loaded file.

## 5. Device visibility and operating-system access

A device node is a filesystem entry representing an interface to a kernel device, usually a character device for these GPU interfaces. Opening a node and issuing driver operations are distinct checks. Seeing the filename does not prove access, identity, compatible driver state or functioning compute. Inspect only the authorized scope. On native Linux, commonly encountered NVIDIA interfaces include `/dev/nvidiactl`, `/dev/nvidia0` and `/dev/nvidia-uvm`; AMD compute deployments commonly use `/dev/kfd` and individual `/dev/dri/renderD*` nodes. WSL GPU virtualization may expose `/dev/dxg`. Names are examples, not universal requirements or a complete inventory. Render nodes can belong to multiple vendors, and a particular index is not a stable hardware identity. Do not use a raw read, write or ioctl to test permissions. Do not create missing nodes.

The visibility chain may fail at different layers:

```text
Physical hardware -> firmware / hypervisor assignment
  -> guest or host kernel driver binding
  -> device nodes exposed to this namespace
  -> file permissions + ACL + device access policy + LSM
  -> user-mode driver and runtime libraries
  -> runtime device filtering and enumeration
  -> application device selection and initialization
```

A container can see a device filename and still receive an access-denied response because a policy restricts the device or operation. File ownership and group permissions, ACLs, cgroup device access controls (including v2 BPF-based controls), security modules, container policy and vendor/driver checks can all matter. Read/write mode bits alone do not establish effective driver access; `test -r` and `test -w` are screening hints, not a compute test. Do not use `chmod 666`, arbitrary group changes, privileged container mode, security-policy bypass, driver module unload/reload or permission elevation to obtain a reading. An authorized infrastructure owner must review any access changes against least privilege.

Compare evidence from the same scope: host and guest, container and host, or application and diagnostic shell are not interchangeable. Even two shells can have different environment, executable path, group credentials, library search rules, namespaces or runtime restrictions. Record scope and UTC observation time. A GPU visible on the host but not in a guest may simply not be assigned to that guest. A PCI function can be presented without the intended compute driver; a supported virtual GPU may be presented differently than a bare-metal device. A missing sysfs module directory is not a conclusive hardware test (built-in drivers, namespace filtering and platform-specific paths can differ).

## 6. Environment variables and device selection

Runtime environment variables are inherited from a parent process at launch and are read by relevant runtime components. They affect that component's enumeration; changing a shell after an application has started does not necessarily affect the existing process. Read the relevant configuration of your own approved workload, not other users' `/proc/PID/environ`, and never dump the complete environment (it may contain secrets).

| Variable | Relevant scope and interpretation |
|---|---|
| `CUDA_VISIBLE_DEVICES` | CUDA-visible ordered list; an empty value hides GPUs from CUDA. HIP also documents a compatibility alias on AMD. Unset and empty differ. |
| `CUDA_DEVICE_ORDER` | CUDA enumeration ordering; `PCI_BUS_ID` orders by PCI identity; default heuristic may differ from management indices. |
| `NVIDIA_VISIBLE_DEVICES` | NVIDIA container runtime's device exposure configuration, not a general CUDA environment filter. `none` and empty/void/unset have different documented behavior in the supported runtime. |
| `NVIDIA_DRIVER_CAPABILITIES` | Container runtime library/binary selection; `utility` supports management tools, `compute` supports compute APIs. Both may be needed for a diagnostic workload. |
| `ROCR_VISIBLE_DEVICES` | ROCm user-mode runtime visibility by supported IDs/UUIDs. |
| `HIP_VISIBLE_DEVICES` | HIP runtime-visible device list on AMD. |
| `GPU_DEVICE_ORDINAL` | Documented ROCclr/OpenCL/HIP selection scope. |
| `PATH`, `LD_LIBRARY_PATH` | Command and shared-library search influences; not device assignment mechanisms. |

Use the [CUDA environment-variable reference](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html), [NVIDIA Container Toolkit configuration](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/docker-specialized.html) and [ROCm isolation guidance](https://rocm.docs.amd.com/en/docs-7.2.2/conceptual/gpu-isolation.html) for applicable releases. Environment variables are not a security boundary against untrusted programs. Device filtering does not grant access to devices not assigned by the kernel/hypervisor/container policy. Do not change environment variables of a running service, unset a scheduler-provided mask, or try to expose a disallowed GPU.

**SIMULATED device-selection example:** before filtering, the authorized CUDA runtime sees devices A, B, C as ordinals 0, 1, 2. Its documented visibility configuration is `2,1`. After filtering, logical 0 corresponds to C, logical 1 to B, and A is hidden. The index is scoped to this process, not a universal physical GPU number. Selecting logical 2 would be outside this two-device list. No actual environment variable is modified in this example. A job's local rank must be mapped using its assigned runtime-visible ordinals, not a guessed host index. If only one device is assigned, logical 0 can correspond to a host device whose management index is 3. Verify identity privately and preserve a sanitized mapping with aliases.

## 7. Bare metal, VM, containers and WSL

| Platform | Dependency and diagnostic focus |
|---|---|
| Native Linux | PCI/device assignment, active driver binding, user-mode library, permissions, runtime and application build |
| Virtual machine | Hypervisor passthrough or supported virtual GPU, guest driver and licensing/support where applicable, guest device identity |
| Linux container | Host kernel and driver, runtime/device configuration, selected device nodes, injected libraries, image dependencies, application visibility filter |
| WSL 2 NVIDIA | Compatible Windows host GPU driver and WSL integration; mapped Linux user-mode driver, limited utility features, Linux user-space toolkit only if needed |
| WSL AMD | Exact AMD WSL device/Windows/driver/ROCm support matrix and documented platform limitations |

A normal Linux container shares the host kernel; installing a different kernel driver inside an image does not replace that running host kernel. NVIDIA Container Toolkit can arrange selected device and driver-library exposure. In supported configurations, exposing the `utility` capability without `compute` can permit management inventory but not the required compute interface. The container image may also have a mismatched runtime or backend. AMD's documented native Linux container path uses `/dev/kfd` plus the intended DRI render nodes; exposing all render nodes is not necessary for a single assigned GPU and may violate scope. These are deployment concepts, not commands to alter a running container. Do not launch a privileged container, expose all devices, disable security controls, pull images or invoke a container engine for this lesson.

WSL is not a generic Linux installation. NVIDIA's supported WSL path uses a Windows-side driver and mapped CUDA interfaces. Do not install a conventional NVIDIA Linux display/kernel driver inside WSL. The toolkit, if needed for development, must follow the exact vendor WSL guidance and packaging release. Some NVIDIA management features may be limited under WSL and `nvidia-smi` may be installed outside the default executable search path. Absence in `PATH` or absence of native Linux device names does not prove absence of WSL GPU support. Review the [CUDA on WSL guide](https://docs.nvidia.com/cuda/wsl-user-guide/index.html). AMD's WSL setup is a separate supported combination; use the applicable [versioned AMD WSL support matrix](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-7.2/docs/compatibility/compatibilityrad/wsl/wsl_compatibility.html) (ROCm 7.2 example) and do not transfer NVIDIA instructions to it. VM guests and containers can also have different clocks and identity namespaces. Record host/guest boundaries without disclosing raw serial numbers or global inventories.

## 8. Guided practical — four-layer compatibility inventory

**Tier C** for vendor hardware queries; Tier A for local command discovery. Work in an owner-approved private disposable Linux VM with an ordinary user, sufficient resources and recovery access. For GPU queries the owner must authorize the full visible device scope or a confirmed selected device. Prefer the CPU-only fallback if any authorization, hardware support, identity or privacy boundary is unclear. Use a trusted shell and PATH; verify the executable belongs to the approved vendor package before invoking it. Record OS/kernel/architecture and time without hostnames or account identifiers. No live compute or configuration changes are allowed. Do not install packages to complete this task. Stop on permission failure, unexpected output, identity mismatch, timeout, device warnings or loss of responsiveness. Escalate instead of retrying with privileges.

### Step A — discover only what is available

Use the existing private lab directory (Stage 00 and module roadmap admission); check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` before creating a script. Confirm at least 64 MiB writable space and sufficient inodes/headroom. Save the following as `gpu-preflight.sh` only in a fresh approved directory. The helper reads fixed-path metadata, not device contents, and does not invoke vendor tools. It prints names of known commands but not their executable paths. It only reports whether the selected environment-variable names are set/empty, never their values. These tests are intentionally conservative; the list is not a device discovery algorithm. `private-vm-approved` is an explicit acknowledgement of manual admission, not automatic authorization. The exit status describes discovery only.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ $# -ne 1 || ${1-} != private-vm-approved ]]; then
    printf '%s\n' 'REFUSED: ordinary user and approved private scope required' >&2
    exit 2
fi
export LC_ALL=C
printf 'OBSERVED: current shell scope; no GPU operation\n'
if ! date -u '+UTC=%Y-%m-%dT%H:%M:%SZ' || ! uname -sr; then
    printf 'BLOCKED: environment metadata unavailable\n' >&2
    exit 4
fi
management=0
for tool in nvidia-smi amd-smi rocm-smi nvcc hipcc rocminfo lspci modinfo; do
    if type -P "$tool" >/dev/null; then
        printf 'command %s: PATH candidate\n' "$tool"
        case "$tool" in nvidia-smi|amd-smi|rocm-smi) ((management+=1));; esac
    else
        printf 'command %s: not found on PATH\n' "$tool"
    fi
done
for path in /dev/nvidiactl /dev/nvidia0 /dev/nvidia-uvm /dev/kfd /dev/dri /dev/dri/renderD128 /dev/dxg /sys/module/nvidia /sys/module/amdgpu; do
    if [[ -c "$path" ]]; then
        printf 'path %s: visible character-device metadata\n' "$path"
    elif [[ -d "$path" ]]; then
        printf 'path %s: visible directory metadata\n' "$path"
    elif [[ -e "$path" ]]; then
        printf 'path %s: visible other metadata\n' "$path"
    else
        printf 'path %s: not established visible\n' "$path"
    fi
done
for key in CUDA_VISIBLE_DEVICES CUDA_DEVICE_ORDER NVIDIA_VISIBLE_DEVICES NVIDIA_DRIVER_CAPABILITIES ROCR_VISIBLE_DEVICES HIP_VISIBLE_DEVICES GPU_DEVICE_ORDINAL LD_LIBRARY_PATH; do
    if [[ ! -v "$key" ]]; then state=unset
    elif [[ -z "${!key}" ]]; then state=empty
    else state=set-nonempty
    fi
    printf 'env %s: %s (value withheld)\n' "$key" "$state"
done
printf 'device identity, driver version, runtime, application execution: UNKNOWN\n'
if (( management == 0 )); then
    printf 'BLOCKED: no vendor management command found; use offline route\n'
    exit 3
fi
printf 'DISCOVERY ONLY: verify package identity and admitted scope before manual queries\n'
exit 0
```

Run `bash -n gpu-preflight.sh` and inspect it. Then, from the admitted non-root shell, run:

```bash
# Requires GNU timeout; check command availability beforehand.
timeout -k 1s 5s bash gpu-preflight.sh private-vm-approved
rc=$?
printf 'discovery status=%s\n' "$rc"
```

Status 0 means one or more management executables were found on PATH; 2 means refusal, 3 no vendor management candidate, 4 metadata failure. GNU timeout may return 124 or 137 on a timeout/termination path; distinguish wrapper status from helper status and stop. A timeout cannot guarantee prompt termination of uninterruptible kernel work. Missing paths and tools are evidence about this environment, not hardware absence. The helper never prints raw environment values, UUIDs, PIDs or other users' logs. An executable candidate may be a wrapper or unsupported tool; inspect its path/package privately and establish trust first. Remove only the script you created, if no longer needed, and remove the private directory only if empty. No temporary outputs are generated by this helper. Keep sanitized evidence per course policy.

### Step B — manual, explicitly admitted read-only query choices

Do not run every command below as a batch. Read installed help, use one supported vendor path, restrict output to authorized devices and privately review results before sharing. Execute each selected command once, with a five-second timeout and one-second termination grace. Capture the exit status immediately; a zero status with missing fields is not successful identification. For version commands the output can contain build paths; sanitize them. For commands that enumerate multiple devices, the entire visible scope must be admitted. Never run bare `nvidia-smi` or bare `amd-smi` on a shared host: their summaries can include process information. Do not collect unrelated processes. No GPU workload is required.

| Command (after admission) | What to record | Limitation |
|---|---|---|
| `command -v nvidia-smi` | Present/absent in current shell | Not a driver probe |
| `timeout -k 1s 5s nvidia-smi -L` | Private device aliases, model, scope | May enumerate all visible GPUs/partitions |
| `timeout -k 1s 5s nvidia-smi --query-gpu=name,driver_version --format=csv` | Model and driver field per admitted device | Check installed field help and version; all visible devices unless selected |
| `timeout -k 1s 5s nvidia-smi --version` | Supported version labels if present; use only if installed help lists this option | Not a toolkit or runtime test |
| `command -v nvcc` then `timeout -k 1s 5s nvcc --version` | Compiler availability and reported version | Compiler can be absent from PATH; runtime still unknown |
| `timeout -k 1s 5s amd-smi list` | AMD device model/identity as available | Whole visible scope must be authorized |
| `timeout -k 1s 5s amd-smi version` | Driver, SMI and reported ROCm metadata | Actual application-loaded runtime unverified |
| `timeout -k 1s 5s rocm-smi --showdriverversion` | Legacy driver report if installed help supports it | Not proof of HIP support |
| `command -v hipcc` then `timeout -k 1s 5s hipcc --version` | Compiler candidate and reported build information | Toolchain/version report may involve child tools; no compile |
| `rocminfo` (awareness only) | HSA agents and system attributes | Can initialize runtime and list unrelated devices; not executed here |
| `lspci`, `modinfo` (reuse Lesson 17 concepts) | PCI inventory and module metadata | Not a guarantee of active binding or compute capability |

For a supported NVIDIA version header that does not appear in `--version`, obtain only the relevant driver compatibility fields from an owner-supplied sanitized inventory; never infer the CUDA level from a missing field. A complete GPU report may contain process information; do not collect it just to obtain a header. Check the [installed-version NVIDIA SMI documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html) or [AMD SMI documentation](https://rocm.docs.amd.com/projects/amdsmi/en/latest/how-to/amdsmi-cli-tool.html) to select the precise supported option. For optional device selection, use the locally confirmed device UUID or supported ID with the documented `-i`/`--id` or AMD `--gpu` option where applicable. Never reuse a physical host index in a guest without verifying its mapping. Do not run driver management subcommands. If a command is absent, record the absence and skip; do not install it. If authorization is limited to a single GPU and the available query is global, skip that query.

### Step C — check the application requirement against the exact release

Obtain an existing sanitized manifest from the application owner; do not run the app to inspect it. Fill the following four rows. When a row contains multiple fields, keep their statuses separate. Record source/time/scope for every known value. Save release-specific matrix title, URL and relevant row privately; cite the matrix in your learner evidence report. Record actual tool exit statuses separately from application status.

| Layer | Evidence to collect | Status when absent |
|---|---|---|
| Device | Exact assigned model/architecture, alias, platform and partition | UNKNOWN |
| Driver | Active driver report, supported CUDA level if applicable, OS/kernel | UNKNOWN |
| Runtime or toolkit | Application runtime requirement, known loaded runtime if independently supplied; compiler report if available | UNKNOWN or PATH NOT FOUND for compiler only |
| Application | Framework/backend/build, exact documented requirement, verified functional outcome if supplied | UNKNOWN; computation NOT TESTED |

Compare only the same platform and relevant release path. Establish device/OS support, driver criterion, application backend, required libraries/ABI and visibility separately. A failed necessary documented criterion supports a mismatch finding for that criterion; it does not prove the cause of every application error. A met necessary criterion means continue checking, not deploy. Record missing requirements as unknown. If no hardware is available, complete the four rows using the hypothetical example in Section 3 and the offline practical below. No use of paid cloud hardware is required.

**OBSERVED author-side scope (availability only):** In a Linux 6.18.64 sandbox, the selected NVIDIA/AMD management tools, compiler commands and `rocminfo` were not found. Fixed-path NVIDIA, AMD and WSL device metadata checks did not establish visibility. The exact private non-root helper returned 3 at 2026-12-05 21:48:25 UTC (author-side sandbox clock); no device access or compute test is implied. Your results may differ. Record the actual result rather than copying this example into your own observation worksheet.

## 9. Offline practical — compatibility decision and ordinal mapping

Use Python 3 only if already installed. Save the following as `offline_preflight.py` in the private lab directory. No device files, environment variables, package APIs, imports of accelerator frameworks or subprocesses are used. All inputs below are SIMULATED except the separately documented general compatibility methodology. The `minimum` field represents an independently supplied, hypothetical application-specific lower bound for a single NVIDIA Linux numeric driver policy. It is deliberately NOT a vendor-wide CUDA requirement. `rule_verified=True` is a fictional exercise assumption, never authorization to set it true without documentary evidence. Other requirements remain unknown. The program is not a compatibility oracle.

```python
import re


def driver_version(value):
    # Strict exercise schema, not a parser for arbitrary driver package strings.
    if type(value) is not str or not re.fullmatch(
        r"(?:0|[1-9][0-9]{0,5})(?:\.(?:0|[1-9][0-9]{0,5})){2}", value
    ):
        raise ValueError("expected three bounded numeric driver components")
    return tuple(map(int, value.split(".")))


def preflight(installed, minimum, rule_verified, compiler_on_path):
    if type(rule_verified) is not bool or (
        compiler_on_path is not None and type(compiler_on_path) is not bool
    ):
        raise ValueError("expected strict boolean flags or unknown compiler state")
    a = None if installed is None else driver_version(installed)
    b = None if minimum is None else driver_version(minimum)
    if not rule_verified or a is None or b is None:
        criterion = "UNKNOWN"
    else:
        criterion = "MET" if a >= b else "NOT MET"
    compiler = {True: "PATH CANDIDATE", False: "NOT FOUND ON PATH", None: "UNKNOWN"}[
        compiler_on_path
    ]
    return {
        "driver_criterion": criterion,
        "compiler": compiler,
        "toolkit_installation": "UNKNOWN",
        "application_loaded_runtime": "UNKNOWN",
        "compute": "NOT TESTED",
    }


def ordinal_map(authorized, selected):
    # Simplified model: exact aliases in an already authorized ordered set.
    # No real CUDA syntax parser, UUID handling, or device access.
    for seq in (authorized, selected):
        if type(seq) is not list or len(seq) > 64:
            raise ValueError("expected a bounded list of aliases")
        if any(type(x) is not str or not re.fullmatch(r"[A-Z][0-9]{0,2}", x)
               for x in seq):
            raise ValueError("invalid alias")
        if len(set(seq)) != len(seq):
            raise ValueError("duplicate alias")
    if not set(selected).issubset(authorized):
        raise ValueError("selection outside authorized model")
    return dict(enumerate(selected))


if __name__ == "__main__":
    print("SIMULATED — hypothetical application driver criterion only")
    cases = [
        ("roadmap", None, None, False, False),
        ("older", "550.9.0", "550.54.14", True, False),
        ("exact", "550.54.14", "550.54.14", True, False),
        ("newer", "550.100.0", "550.54.14", True, True),
        ("rule missing", "550.100.0", "550.54.14", False, None),
        ("driver unknown", None, "550.54.14", True, None),
    ]
    for name, *args in cases:
        result = preflight(*args)
        print(name, result)
    print("SIMULATED logical mapping:", ordinal_map(["A", "B", "C"], ["C", "B"]))
    print("SIMULATED empty selection:", ordinal_map(["A", "B", "C"], []))
```

Inspect the script, then use `timeout -k 1s 5s python3 -I offline_preflight.py` from the admitted ordinary-user shell. The expected output classifications are:

| Case | Driver criterion | Compiler | Toolkit installation | Compute |
|---|---|---|---|---|
| Roadmap: CUDA 12.x advertised, no nvcc | UNKNOWN | NOT FOUND ON PATH | UNKNOWN | NOT TESTED |
| 550.9.0 vs 550.54.14 | NOT MET | NOT FOUND ON PATH | UNKNOWN | NOT TESTED |
| 550.54.14 vs same minimum | MET | NOT FOUND ON PATH | UNKNOWN | NOT TESTED |
| 550.100.0 vs same minimum | MET | PATH CANDIDATE | UNKNOWN | NOT TESTED |
| Rule not verified | UNKNOWN | UNKNOWN | UNKNOWN | NOT TESTED |
| Driver not established | UNKNOWN | UNKNOWN | UNKNOWN | NOT TESTED |

The mapping is `{0: 'C', 1: 'B'}`; the empty selection is `{}`. Two visible logical IDs out of three authorized candidates is `2 / 3 × 100 = 66.67%` of IDs, not of VRAM, compute capacity or performance. Confirm independently by enumerating the list. The roadmap row deliberately lacks an exact installed numeric driver and exact requirement; the fact that CUDA 12.x was reported does not supply either. The installed runtime field always remains unknown because no loaded-library evidence is supplied. Compare the numeric tuples manually: `(550, 9, 0) < (550, 54, 14)`, equal versions match, and `(550, 100, 0) > (550, 54, 14)`. Comparing the strings would misorder 100 versus 54. Strictly distinguish this one hypothetical lower-bound test from a real support matrix with branches, feature restrictions and architecture constraints.

**Independent negative controls:** in a separate copy of the exercise, pass a malformed version `550.54`, a string containing a package suffix, a non-boolean rule flag, and a selection outside the authorized set. Each must raise `ValueError`; no real device is consulted. Try a missing driver (`None`), missing minimum and unverified rule: these yield UNKNOWN, not failure or success. Do not turn UNKNOWN into MET to make a report complete. Remove only your own exercise file when finished.

## 10. Six diagnostic cases — distinguish symptom from cause

All cases are SIMULATED and require only paper reasoning. For each, preserve the raw claim as an observation within the fictional scenario, identify the narrowest supported conclusion, list a competing hypothesis and choose a read-only discriminator. The actions are investigation choices, not production remediation instructions.

| Case and symptom | Supported finding / leading hypothesis | Competing explanation and next evidence |
|---|---|---|
| A. `nvidia-smi` reports a GPU and CUDA 12.x; no `nvcc` on PATH | Management discovery succeeded; compiler not found. Runtime-only deployment is plausible. | Toolkit may exist outside PATH; bundled runtime could still be incompatible. Obtain exact driver and manifest; consult matrix. |
| B. Driver 550.9.0, fictional validated application minimum 550.54.14, initialization fails | That documented lower-bound criterion is not met. Driver mismatch is a supported investigation lead. | The app could also have a wrong architecture or missing library. Verify exact error, loaded component provenance and requirement applicability. |
| C. Host inventory lists GPU; container has no corresponding device assignment in approved deployment manifest | Device exposure missing in that configuration, not proof of defective hardware. | A different container instance or a stale manifest could be examined. Verify identity, runtime config and selected nodes with owner. |
| D. Container inventory works, but its declared NVIDIA driver capabilities only include utility | Management library exposure can be distinct from compute exposure; check required compute capability. | CPU-only framework or incorrect libraries may produce a similar failure. Review approved manifest and runtime requirements. |
| E. AMD SMI detects a device; ROCm release/device/OS support row is not located | Management detection is established in the scenario; compute support unverified. | The matrix edition may be wrong or the model has a separate support table. Verify exact model, OS, kernel, driver and ROCm/framework release. |
| F. WSL NVIDIA utility is not on PATH; application error says no device | Missing command lookup alone does not locate the cause. | Host driver, WSL support, virtual assignment or application filter may differ. Ask owner for WSL version, host driver and approved device visibility. No Linux display-driver install. |

### Device and initialization error decision table

| Error family | Investigate first | Do not infer |
|---|---|---|
| Command not found | PATH, package identity, correct platform and selected shell | GPU absent |
| Management library/driver mismatch | Loaded driver versus user-space components; approved version records | Reinstall everything |
| Permission denied | Authorized assignment, file and device policy, LSM, correct user/scope | chmod or elevate as a diagnostic fix |
| No device / invalid ordinal | Assignment and runtime-visible mapping, backend build, process launch configuration | Hardware failure |
| Driver insufficient for runtime | Applicable release matrix and actual runtime dependency | Every newer driver will work |
| Missing symbol / shared object | Expected library ABI and loader resolution in the target environment | Installing any toolkit is sufficient |
| No compatible kernel image / invalid device function | Device architecture and compiled code targets, extension build requirements | Management utility is broken |
| OOM after successful initialization | Resource capacity, reservations, allocator and application memory; reuse Lesson 29 | Driver mismatch proven |

Error wording and numeric codes vary with versions and frameworks. Treat these as categories, not exact string-to-root-cause rules. A version requirement can be violated while another error is the immediate trigger. Keep evidence and hypotheses separate until a controlled discriminator verifies the cause. No actual errors are induced in this lesson.

## 11. Engineering workflow, remediation boundaries and cost awareness

A production preflight can prevent wasting accelerator hours on an incompatible image or misassigned device. First define the intended workload, backend, device model, deployment scope, correct-output criteria and exact release constraints. Obtain the four-layer inventory before allocating expensive resources. Compare against the vendor and application documentation for the exact build; preserve the source title/date, support row, expected requirement and evidence status. Check access separately from library compatibility. If a layer remains uncertain, ask the appropriate owner for the smallest authorized evidence item rather than broadening access.

Use a decision gate: (1) assignment and identity established? (2) active driver and required device access established? (3) relevant driver/runtime/architecture/framework criteria checked? (4) independent correct compute test available? Only a documented compatible stack with a later authorized functional test supports a narrow functional conclusion. A successful management query or a true framework availability flag is insufficient. In this lesson stage 4 stays NOT TESTED unless trustworthy recorded evidence was actually supplied. A performance benchmark is a separate experiment and needs its own resource envelope, baseline, repeated measurements and correctness verification; don't infer performance from version numbers, topology or inventory. Reuse Lesson 02 for measurement discipline, Lesson 21 for elapsed/CPU times, Lessons 29–32 for GPU resource observations and Lesson 31 for topology.

If a deployment requires a change, escalate to its owner. An authorized change plan should pin the qualified device/driver/runtime/application combination, review official package provenance and dependencies, preserve the existing image and configuration, include maintenance window and recovery console or known-good rollback, record before/after evidence, verify a minimal approved correct workload, then run functional regression and bounded performance checks. Driver changes can disrupt every workload on a host and may require reboot; rollback can also require maintenance. No such change is executed here. Do not turn off signature checking, weaken access policies, modify firmware, reset GPU devices, unload kernel modules, install drivers, reboot or kill jobs. If the environment is shared, production or lacks a recovery path, stop and hand off to the owner. No automatic recommendations for a specific driver upgrade are made by the offline calculator.

Trade-offs: a pinned runtime-only image reduces size and build dependencies but cannot compile unsupported extensions at runtime without additional tools. A development image includes more build tools at the expense of storage, transfer and maintenance. A newer qualified driver may support additional runtime features but still needs operational validation. Keeping a known-good driver may reduce change risk but constrain new features. Virtual GPU assignment can improve isolation and allocation flexibility but introduces supported-platform and visibility constraints. Resolve these through workload requirements and verified compatibility, not by assuming newest is always best. Do not rent or purchase an accelerator merely to finish the exercise. Offline evidence is sufficient for conceptual mastery.

**Evidence template** (complete for the actual or simulated route):

| Field | Record |
|---|---|
| Evidence class and time | OBSERVED or SIMULATED; UTC time/bounds or explicit fictional scope |
| Scope and authorization | Native/VM/container/WSL, approved device alias, ordinary user |
| Exact query and exit status | Tool version if known; separate timeout/failure/missing-command status |
| Four-layer inventory | Device, driver, runtime/toolkit, application; separate unknowns |
| Documentation | Vendor exact release, OS/architecture, relevant matrix row, access date |
| Criterion result | MET / NOT MET / UNKNOWN, reason and applicable exceptions |
| Functional verification | NOT TESTED unless separately approved, correct observed result exists |
| Diagnosis | Findings, competing hypotheses, next read-only discriminator |
| Stop and escalation | No configuration change; responsible owner and required evidence |

## 12. Common mistakes and corrections

| Mistake | Correct approach |
|---|---|
| Driver advertises CUDA 12.x, therefore toolkit 12.x is installed | Check selected compiler/package evidence; runtime may be bundled. |
| `nvcc` is absent, so CUDA applications cannot run | Distinguish development tools from compute runtime and its driver. |
| GPU management works, so all framework operations work | Require correct backend, library and later functional evidence. |
| The PCI device is visible, so the driver is bound | Obtain active binding evidence within the approved scope. |
| Node exists and mode bits permit access, so compute access is guaranteed | Check device policy and initialization with the appropriate owner. |
| Logical device 0 equals physical GPU 0 | Verify runtime-visible enumeration and private identity mapping. |
| Unset and empty visibility variable mean the same thing | Consult exact runtime semantics. |
| Environment mask is strong isolation | Use administrator-approved kernel/runtime device-access policy. |
| ROCm release number alone establishes supported device | Match GPU, OS/kernel, driver, release and framework matrix. |
| Install a conventional Linux GPU driver inside WSL | Follow supported host-driver integration instead. |
| Replace all libraries to resolve one error | First establish the failing layer and qualified rollback path. |
| Version strings are decimal numbers | Use documented component/branch rules; do not generalize the exercise comparator. |

## 13. Independent exercises (attempt before answers)

1. **Beginner:** Explain hardware, driver, runtime, toolkit and application to a colleague. Why are management and compute different paths?
2. **Beginner:** Fill the four-layer inventory for a fictional GPU found by SMI with advertised CUDA 12.x and no `nvcc` on PATH. What is known and what is not?
3. **Intermediate:** A validated fictional app policy requires a numeric driver at least 550.54.14. Classify 550.9.0, 550.54.14, 550.100.0 and a missing driver. Explain why this does not establish general CUDA compatibility.
4. **Intermediate:** Authorized runtime enumeration is A, B, C, D. The specified ordered subset is D, B. Derive the new logical ordinals and fraction of original authorized IDs visible. Is this a percentage of performance?
5. **Intermediate:** A container reports GPU inventory, but its manifest lists `utility` only and the framework build is unknown. Provide two hypotheses and the smallest evidence needed to distinguish them. Do not change container settings.
6. **Advanced within scope:** An AMD management tool detects a device, yet the application cannot initialize HIP. Create the compatibility-matrix checklist, including WSL versus native Linux scope. State what a missing matrix row establishes.
7. **Advanced within scope:** A guest sees a device node but fails access, while the host SMI report is healthy. List three plausible access layers and a read-only investigation plan. Why are permission changes not the first test?
8. **Integrated:** Complete the admitted inventory or offline preflight. Record exact inputs, exit status, unknowns and release reference. Reconcile the calculated cases manually, run two negative controls, verify no device operations were performed by the offline script, and write a safe escalation note and proposed future verification/rollback plan.

### Answer guide

1. Hardware is the execution resource; driver exposes OS and compute interfaces; runtime supplies execution APIs; toolkit provides development tooling; application uses these through its own build and ABI. Management reports are different calls from computation.
2. Device: fictional enumerated GPU, exact identity unknown. Driver: reported supported CUDA 12.x, exact driver unknown. Runtime/toolkit: `nvcc` not found in shell; installed toolkit and loaded runtime unknown. Application: backend/build/requirement unknown unless supplied; computation NOT TESTED. No installation conclusion.
3. Compare numeric tuples. 550.9.0 is below, 550.54.14 equal, 550.100.0 above; classifications NOT MET, MET, MET, UNKNOWN respectively. The exercise only compares a fictional confirmed minimum; real support additionally needs the exact vendor path, platform, architecture, features and dependencies.
4. Logical 0 maps to D; logical 1 to B. Two of four authorized IDs: `2/4 × 100 = 50%`. Capacity and performance unknown. Host indices and security policy are separate.
5. Leading hypotheses: missing compute capability exposure, and wrong application build or dependency. Obtain approved container configuration (including injected capabilities) and exact framework backend/runtime manifest, verify relevant support matrix. Neither a management report nor a single error proves cause.
6. Device model/architecture, OS/kernel, driver, ROCm version, exact framework build/runtime, WSL/VM versus bare metal support, device assignment and permissions. Missing applicable matrix evidence means official support not established, not physical impossibility. If WSL, use the relevant supported AMD host/guest release guidance.
7. Host/guest assignment, device node ownership/ACL, cgroup device control or LSM, and runtime filtering are distinct possibilities. Verify guest identity, authorized assignment and relevant fixed-node metadata; obtain the owner's policy and app configuration, not other users' data. Do not elevate or modify permissions; a mode change may not address policy or driver state.
8. A successful discovery can be partial; missing management tools should be marked BLOCKED. Offline status 0 means the educational program executed; compare all six criterion outcomes and both mappings, verify errors on invalid inputs, keep computed conclusions distinct from actual GPU operation. Escalate unknown requirements and any confirmed necessary mismatch to the owner, identify a qualified known-good configuration and future approved compute correctness/rollback checks; no live compute or modifications here.

## 14. Mastery verification and downstream dependencies

Proceed only when you can independently explain the layers, classify the four inventory rows, distinguish CUDA compatibility label/compiler/runtime, map visible ordinals without granting new access, locate the exact release matrix, and defend a diagnostic conclusion against a competing hypothesis. Show all six offline classifications, both mapping outputs, manually calculated ID fraction and at least two invalid-input refusals. If live inventory is blocked, demonstrate explicit unavailable statuses and explain why that does not imply no hardware. Verify admission and no state changes; maintain sanitized evidence. A learner must not claim real compute success based on any exercise here. Repeat the offline exercise or review the relevant prerequisite if any of these gates fail; conceptual mastery does not require physical hardware. Revisit Lesson 29/30 for GPU metrics and Lesson 32 for vendor differences. Later approved programming work verifies actual device computation, not this module. The next scheduled lesson is `34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md` in `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`, where compatibility preflight becomes an input to broader bottleneck investigation. Do not execute the next lesson until instructed.
