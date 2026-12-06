# 17 — lsblk, lspci, lsusb, and Hardware Inventory

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/`  
**Study sequence:** Original lesson 17; scheduled file 19 of 66.  
**Level:** Beginner to advanced foundational Linux operations.

## 1. Purpose, prerequisites and learning outcomes

A model-training job is moved to a new Linux virtual machine. The machine description promises an accelerator and fast storage, but the application cannot use the accelerator and data loading is slow. Before changing settings, establish what hardware or virtual devices Linux actually sees. Then determine whether drivers are associated, usable interfaces exist, and the application has access. These are distinct checks. Hardware inventory is the starting point, not a performance benchmark or a health certificate.

Reuse Stage 0 `06-Storage-Devices-and-Data-Persistence/`, `07-Motherboard-Buses-Devices-and-System-Boot/`, and `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`; Module 02 owns storage administration, mounts, device permissions and package management. Do not repartition or mount a device to complete this lesson.

| Earlier lesson | Reuse |
|---|---|
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Device capacity versus demand and throughput |
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Units, timestamps, scope and evidence |
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | Exposed versus physical topology |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Device mapping and I/O accounting boundaries |
| [16 — iotop](../SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md) | Task versus device activity |

Before live work, explain a filesystem versus a block device, a bus versus a driver, host versus guest, and command exit status. Revisit upstream concepts if needed; prior file design is not learner mastery.

By the end, you should independently be able to:

- Explain how the kernel discovers and represents devices and associates drivers.
- Inspect block-device size, type, relationships, sector sizes and read-only status using `lsblk`.
- Interpret PCI/PCIe addresses, device classes and vendor/device identifiers from `lspci`.
- Interpret USB topology and vendor/product identifiers from `lsusb`.
- Distinguish storage controllers, network adapters, display controllers and accelerators.
- Produce a sanitized, timestamped inventory and classify unavailable fields without inventing data.
- Explain why enumeration, driver binding, device-node access, runtime readiness and workload performance require independent evidence.

## 2. Hardware discovery: what the kernel actually sees

A **bus** is an interconnection mechanism through which devices communicate. PCI Express connects many internal high-bandwidth controllers and accelerators. USB connects host controllers to hubs and peripherals. A **block device** is a logical interface that supports block-addressed storage, not necessarily a separate physical disk. A USB storage peripheral may expose one or more block devices. A GPU usually does not expose a block device for its computation.

A driver is software that operates a device interface. A kernel module is one packaging mechanism for kernel code; a driver can also be built into the kernel. Driver presence on disk is not equivalent to association with a particular device.

```text
Physical hardware OR hypervisor-provided virtual hardware
                      |
        Bus discovery / enumeration
             PCIe       USB       other buses
                      |
        Kernel device objects and attributes
                      |          sysfs (/sys)
       Match driver -> probe -> driver binding
                      |
       Subsystem registration / exposed interfaces
        block device    network interface    GPU interface
                      |
        User-space access / libraries / runtime
                      |
           Application correctness and performance
```

This is a simplified dependency chain, not a promise that every device has a device node or follows the same initialization sequence. For example, a network interface is managed through networking interfaces rather than an ordinary block device node. Some devices are managed through userspace drivers or assigned to guests. A PCI bridge can be useful without a conventional endpoint driver visible in the same way as a GPU.

Linux exports kernel objects and relationships through sysfs. Udev may maintain additional device metadata and stable naming links. The inventory utilities read these representations and, depending on the tool and options, use other OS or bus interfaces. They do not discover an invisible physical host merely because they execute successfully in a guest.

| Interface | Question answered | What it does not establish |
|---|---|---|
| `lsblk` | Which block devices and relationships are visible? | Disk speed, filesystem integrity, actual physical backing |
| `lspci` | Which PCI functions are enumerated? | Successful driver/runtime operation |
| `lsusb` | Which USB devices/buses are visible? | Functional endpoints, storage usability or transfer throughput |
| `findmnt -T` | Which filesystem covers a particular path? | Physical device health or unique backing disk |
| Driver-binding evidence | Which kernel driver is associated with a device? | Application access, correctness or performance |

Think of an inventory as a graph of objects and relationships. A single controller can expose many devices; a filesystem can span devices; a single disk can have partitions; a USB composite device can have multiple interfaces. Do not equate the row counts of different tools.

## 3. Block devices and `lsblk`

### 3.1 Device layers

```text
SIMULATED ordinary partitioned storage layout
PCI storage controller
  -> disk sda (128 GiB)
       -> sda1 (1 GiB)   -> filesystem -> boot mount
       -> sda2 (100 GiB) -> filesystem -> lab mount
       -> remaining address space / partition metadata
```

A disk row represents a whole block-address space. Partitions describe ranges within it. Device mapper, encryption, LVM, RAID, loop and multipath devices may add other relationships. The tree can repeat an object under different parents. A virtual disk might be backed by a host file, network storage or a storage array; the guest's disk name is insufficient to choose among these possibilities.

Examples of naming conventions (not universal): `sda` for a SCSI-style disk, `vda` for a virtio block disk, `nvme0n1` for an NVMe namespace, `nvme0n1p1` for a partition in that namespace, `dm-0` for device mapper, `loop0` for a loop device. A name is not a globally stable serial identity. Major:minor numbers identify device numbers in the current kernel view; they too can be reused.

### 3.2 Command and fields

The roadmap's minimal command is `lsblk -o NAME,TYPE,SIZE,RO`. The utility commonly obtains topology and device attributes from sysfs plus available udev data. Prefer explicit columns instead of assuming default output is stable. The filesystem-identification options can consult underlying devices when metadata is unavailable; the practical intentionally avoids requesting filesystem UUIDs, labels or raw-device probing.

| Column | Meaning and interpretation |
|---|---|
| NAME | Presented block-device name; tree indentation describes dependencies |
| MAJ:MIN | Kernel device-number pair, not a serial number |
| TYPE | Object type such as disk, part, loop, crypt or lvm; not physical media type |
| SIZE | Exposed block capacity, not free filesystem capacity |
| RO | Read-only indicator; `0` is not authorization to write |
| RM | Removable-device indication; not permission or proof of safe hot removal |
| TRAN | Reported transport if known; blank is unknown/not applicable |
| PKNAME | Parent kernel device name where available; not a complete many-to-many graph |
| LOG-SEC | Logical sector size in bytes |
| PHY-SEC | Reported physical sector size in bytes; may be virtualized |
| MOUNTPOINTS | Visible associated mountpoints; optional and sensitive, omit from shared inventory |

| Option | Purpose and safe scope |
|---|---|
| `-o LIST` | Explicit column selection; always check locally supported columns |
| `-b` | Size output in bytes for reproducible calculations |
| `-l` | Flat list; loses tree relationships, useful for row-by-row data inspection |
| `-J` | JSON format, still dependent on version and column selection |
| `-d` | Suppress dependencies; not suitable for explaining full topology |
| `-t` | Topology-related fields; inspect supported columns and avoid unnecessary details |
| `--version` | Identify installed implementation |
| `--help` | Check available options without probing more device details |

Do not use `-f` in the routine practical: it requests extra filesystem metadata, including identifiers and mount information. In an approved private lab, map only your workspace with `findmnt -n -o FSTYPE --target .`; if the owner permits revealing source, use `findmnt -n -o SOURCE,FSTYPE --target .` privately. `findmnt` consults mount information. An overlay, tmpfs, network filesystem or complex stacked mapping can prevent a direct match to an `lsblk` row. Do not guess which disk backs it.

### 3.3 Worked capacity examples

**CALCULATED from SIMULATED inputs:** A whole disk has 137,438,953,472 bytes. Divide by 1,073,741,824 bytes/GiB to obtain 128 GiB. Dividing by 1,000,000,000 yields 137.438953472 GB. These are the same byte count with different units. A human-readable `128G` in typical util-linux output refers to binary-scaled units, possibly rounded; `-b` supplies exact reported bytes.

If two disjoint partitions are 1 GiB and 100 GiB, their combined capacity is 101 GiB. The nominal remainder is 27 GiB, not necessarily 27 GiB allocatable because partition table metadata, alignment and other allocations matter. Summing disk and partition rows gives 229 GiB and double-counts the partition space. Report the intended layer instead.

A 512-byte logical sector and 4096-byte reported physical sector give a ratio of 8 logical sectors per physical sector. This is not eight independent writes or an application I/O benchmark. In a virtual device it may reflect the guest's presented geometry. A disk with 32 GiB capacity has 34,359,738,368 bytes and, assuming 512-byte logical sectors, 67,108,864 logical sectors. Filesystem blocks and the fixed 512-byte units of some kernel accounting counters are separate concepts.

## 4. PCI and PCI Express: `lspci`

### 4.1 Addresses, functions and classes

PCIe is a point-to-point interconnect organized into links and a hierarchy of root complexes, bridges and endpoints. Linux enumerates functions with a domain:bus:device.function address (BDF). A device may expose several functions; the same physical card may therefore have several rows. A virtual PCI function can represent emulated or paravirtual hardware, or an assigned physical function; an inventory alone does not establish the mapping.

**SIMULATED output fragment (identifiers intentionally illustrative):**

```text
03:00.0 Non-Volatile memory controller [0108]: Example Storage [1234:1001]
04:00.0 Ethernet controller [0200]: Example Network [1234:1002]
05:00.0 VGA compatible controller [0300]: Example Display [1234:1003]
05:00.1 Audio device [0403]: Example Audio [1234:1004]
```

The last two functions share the same device address portion. They are not necessarily two independent physical cards. `1234:1003` is a vendor/device type identifier pair in hexadecimal, not a unique device serial. In a full address `0000:05:00.1`, domain is 0000, bus 05, device 00 and function 1. The bus is expressed in hexadecimal: `0a` means decimal 10. Omitted domain commonly means domain zero on a system with one domain; `-D` displays domains explicitly. The slot/function address can change with firmware, hotplug, VM configuration or reboot; it is scoped to this inventory.

| Class/subclass example | Typical category | Diagnostic meaning |
|---|---|---|
| `0106` | SATA controller | Controller visible; not a count of disks |
| `0108` | Non-volatile memory controller | Potential NVMe-related storage path; confirm actual namespace |
| `0200` | Ethernet controller | Network device class; link/IP/service state unknown |
| `0300`, `0302` | VGA-compatible / 3D controller | Display or compute-capable candidate; actual compute support unknown |
| `0c03` | USB controller | Host controller candidate, not a list of connected USB peripherals |
| `0604` | PCI bridge | Connectivity relationship, not a workload endpoint |
| `1200` | Processing accelerator | Accelerator category; runtime and workload compatibility unknown |

Classes do not uniquely determine functionality. Accelerators can appear under different classes. A missing familiar name may be an ID database issue. A device name, class or vendor ID alone is not proof of model capabilities.

### 4.2 Command usage

`lspci -nn` shows both recognized names and numeric IDs. `lspci -n` shows numeric IDs; `lspci -t` depicts buses/bridges; `lspci -D` makes domains explicit. `lspci -nnk` adds the associated kernel driver and potential kernel modules. A modules list describes possible handlers, whereas a driver-in-use line identifies an association; absence of a line can mean unavailable evidence, a different device role or no binding. A loaded module can serve many devices. `lspci -s 0000:05:00.0 -nnk` restricts output to a previously verified address (example only; never copy the fixture address onto a real host). `lspci -mm` supports structured parsing; use a documented parser, not fixed whitespace columns. `lspci --version` reports version. Some configuration-space fields are restricted even for a readable device. Keep the basic inventory private. Avoid verbose configuration dumps, direct hardware access, external ID lookups and all configuration writes; the lesson does not require them.

### 4.3 Driver-binding cross-check

A PCI device has attributes exposed through sysfs, such as `class`, `vendor`, `device`, and potentially a `driver` symlink. A class attribute such as `0x020000` encodes class 02, subclass 00, programming interface 00. For a device whose ID was independently selected in the authorized inventory, a local read of its class attribute and an inspection of whether its `driver` symlink is present can provide corroboration. Never write to sysfs. Do not inspect configuration, resources, ROM, enable/remove controls or unapproved attributes. The exercise below deliberately emits only class values and binding-evidence states, not device addresses or identifying paths.

Binding evidence is not the same as correct firmware, successful initialization of every interface, permitted device-node access or working userspace runtime. A guest may bind a passthrough device to a driver unsuitable for the intended application; a device can be deliberately assigned elsewhere. Later lessons investigate driver/runtime compatibility and logs; do not try to bind/unbind a device in this lesson.

## 5. USB and `lsusb`

USB uses a host-controlled hierarchy: root hub, optionally more hubs, and peripherals. A USB device may present several interfaces handled by different drivers, such as a composite audio/control device. Interface class, device class, vendor ID and product ID describe different properties. Bus/device addresses are temporary enumeration identifiers; reconnecting can change them.

```text
SIMULATED topology (not an actual system)
PCI USB host controller
  -> root hub, bus 001
       -> hub
          -> USB mass-storage interface -> block-device subsystem -> disk
          -> USB network interface -> network subsystem
       -> HID interface -> input subsystem
```

**SIMULATED** basic output: `Bus 001 Device 004: ID 1234:2001 Example Storage Adapter`. Bus and device numbers are decimal here, and vendor/product numbers after `ID` are hexadecimal. Neither `004` nor `1234:2001` is a unique physical serial. The displayed name can depend on the local hardware ID database. Some USB storage devices use a bridge/controller that hides the actual storage media identity.

| Command | Purpose |
|---|---|
| `lsusb` | Basic bus and device inventory |
| `lsusb -t` | Topology view; may show interface classes, drivers and connection speeds |
| `lsusb -s 001:004` | Select previously observed decimal bus/device address (fixture only) |
| `lsusb -d 1234:2001` | Filter by hexadecimal vendor/product pair (fixture only) |
| `lsusb -V` | Installed version |

A reported link speed is a negotiated or presented connection characteristic, not measured file transfer throughput. **CALCULATED** example: 480 Mbit/s divided by 8 is 60 MB/s (decimal), about 57.22 MiB/s before overhead. Actual application throughput can be much lower due to protocol overhead, device behavior, other traffic and the storage path. Do not unplug/replug devices to prove identity, query serial numbers, use verbose descriptor dumps, open USB device nodes or access a peripheral belonging to someone else. If an interface is visible but the block device is absent, investigate class, driver, enumeration timing and access separately rather than modifying it.

## 6. Physical, virtual and container visibility

| Environment | What may be visible | What remains unknown |
|---|---|---|
| Authorized native Linux lab | Actual OS-enumerated devices and drivers | Device health, performance, hidden firmware or disconnected hardware |
| Private VM | Virtual controllers, virtual disks, possibly assigned devices | Host topology, underlying storage, actual sharing and resource guarantees |
| WSL 2 | Linux guest interfaces and supported projections | Full Windows hardware inventory or arbitrary physical USB/PCI visibility |
| Container | Partial or host-like sysfs, selected device nodes and mount namespaces | Actual entitlement, host privacy boundaries, permitted device operations |
| Restricted service environment | Minimal or masked interfaces | Whether unseen hardware exists outside the permitted scope |

Successful enumeration may coexist with an inaccessible `/dev` interface, missing userspace library, incompatible runtime, insufficient permissions or unavailable physical hardware. Never use a container's hardware view as authority to inspect other tenants. A blank field is UNKNOWN or NOT APPLICABLE, not zero. An empty list can be valid for the exposed scope, but cannot establish physical absence. A missing utility is BLOCKED, not an empty successful observation.

## 7. Admission and safety contract

Hardware queries are restricted observation (Tier C). Use only an explicitly authorized private disposable Linux VM, ordinary user, dedicated shell, private workspace, console recovery and approved resource envelope. Check user identity, workspace and free capacity under the shared module admission policy before execution. If the scope is uncertain, use Section 11 fixtures. No installation, privilege escalation, device pass-through changes, driver loading, sysfs writes, firmware updates, physical hotplug, mount changes, raw-device I/O, SMART self-tests or benchmarks. Do not use root or bypass restrictions. Stop and record any denied access. Do not change access policy. For trusted tool installation outside this lesson, reuse Module 02 package approval workflow; `lsblk` normally belongs to util-linux, `lspci` to pciutils, `lsusb` to usbutils. No download is necessary here.

Commands run within a short timeout, but a timeout cannot guarantee immediate removal of a kernel-blocked process. If a command hangs, stop the exercise and escalate to the lab owner. Never reset hardware to make it finish. The script's explicit argument is a manual confirmation of admission, not a proof that the VM is private. The caller must verify it independently. Keep output private; publish only sanitized class/type summaries, units and status. Do not share serial numbers, WWNs, UUIDs, exact topology/address maps, MAC addresses, raw mounts, usernames or host identifiers. Device model/class details are shared only if explicitly permitted. No files need to be created by the inventory commands themselves.

## 8. Guided practical A — bounded inventory

Save this complete script as `inventory.sh` in your approved workspace. Review before running. Execute `bash inventory.sh private-vm-approved` only when Section 7 is satisfied. It performs sequential observations, not one atomic snapshot. Optional fields that are unsupported must be reported separately; do not silently substitute guessed values. The `probe` helper preserves the individual exit status in the output and continues so one missing tool does not prevent other observations. The final script status is nonzero when a required tool or query is incomplete.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ ${1:-} != private-vm-approved ]]; then
    printf 'REFUSED: ordinary user and explicit private VM admission required\n' >&2
    exit 2
fi
export LC_ALL=C
for tool in timeout date uname; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s unavailable\n' "$tool"; exit 3; }
done
incomplete=0
probe() {
    local label=$1 rc
    shift
    printf '\n[%s] %s\n' "$label" "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
    if ! command -v "$1" >/dev/null; then
        printf 'BLOCKED: %s unavailable\n' "$1"
        incomplete=1
        return 0
    fi
    if timeout 5s "$@"; then rc=0; else rc=$?; fi
    printf 'command_exit=%s\n' "$rc"
    if (( rc != 0 )); then incomplete=1; fi
}
printf 'Kernel: '; uname -sr
probe lsblk-version lsblk --version
probe block-tree lsblk -o NAME,TYPE,SIZE,RO
probe block-list-bytes lsblk -b -l -o NAME,MAJ:MIN,TYPE,SIZE,RO
probe block-topology lsblk -b -o NAME,TYPE,LOG-SEC,PHY-SEC,TRAN,PKNAME
probe pci-version lspci --version
probe pci-inventory lspci -nn
probe usb-version lsusb -V
probe usb-inventory lsusb
if (( incomplete != 0 )); then
    printf '\nPARTIAL: inspect per-command status; missing is not zero\n'
    exit 4
fi
printf '\nCOLLECTED: inspect visibility, empty results and semantics before conclusions\n'
```

**Expected interpretation (not fabricated observed output):** a block tree may contain a disk and partitions, or only whole devices. Size and geometry may be absent for some rows. Compare tree with flat byte output: do not sum duplicated parent and child capacity. An installed tool may produce an empty list or a permission error; note the difference. Use status 124 as a possible timeout indication from GNU `timeout`; investigate the individual status, not only the wrapper. If a command is missing, record the corresponding live gate PENDING. Do not install or elevate to complete this lab. If an optional topology column is unsupported, retain the successful basic observations and use the local help for a compatible, smaller list in a separately recorded run.

Optional private drill, only when tools are present and authorized: run `timeout 5s lspci -nnk`, `timeout 5s lspci -t` and `timeout 5s lsusb -t` separately. Record status immediately after each. Identify a visible controller class and one associated driver if available. Do not copy a fixture BDF or USB address onto your environment. No connection to external devices or state changes are required.

## 9. Guided practical B — restricted sysfs fallback and mount scope

When PCI utilities are missing or unavailable, the following fallback examines a small, bounded set of PCI class attributes and whether a driver symlink is visible. It does not reproduce `lspci` output. If no directory is visible, report UNAVAILABLE, not zero. USB is treated as a separate visibility check; the script does not enumerate serials or USB descriptor contents. This path still requires Tier C authorization. `findmnt` covers the current lab path, not physical host storage. Save as `inventory-fallback.sh`, execute only in the approved workspace with `bash inventory-fallback.sh private-vm-approved`. No changes are made.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ ${1:-} != private-vm-approved ]]; then
    printf 'REFUSED: ordinary user and explicit private VM admission required\n' >&2
    exit 2
fi
export LC_ALL=C
shopt -s nullglob
for tool in date timeout cat; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s unavailable\n' "$tool"; exit 3; }
done
printf 'UTC=%s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
base=/sys/bus/pci/devices
if [[ ! -d $base || ! -r $base || ! -x $base ]]; then
    printf 'PCI_SCOPE=UNAVAILABLE\n'
else
    devices=("$base"/*)
    if (( ${#devices[@]} > 64 )); then
        printf 'PCI_SCOPE=PENDING exceeds 64-entry teaching cap\n'
    else
        printf 'PCI_VISIBLE_ENTRIES=%s\n' "${#devices[@]}"
        n=0
        for d in "${devices[@]}"; do
            n=$((n+1))
            if [[ ! -r $d/class ]] || ! value=$(timeout 2s cat -- "$d/class" 2>/dev/null); then
                printf 'PCI_%s CLASS=UNAVAILABLE BINDING=UNKNOWN\n' "$n"
                continue
            fi
            if [[ ! $value =~ ^0x[[:xdigit:]]{6}$ ]]; then
                printf 'PCI_%s CLASS=MALFORMED BINDING=UNKNOWN\n' "$n"
                continue
            fi
            if [[ -L $d/driver && -e $d/driver ]]; then
                binding=VISIBLE
            else
                binding=NOT_CONFIRMED
            fi
            printf 'PCI_%s CLASS=%s BINDING=%s\n' "$n" "$value" "$binding"
        done
    fi
fi
if [[ -d /sys/bus/usb/devices && -r /sys/bus/usb/devices && -x /sys/bus/usb/devices ]]; then
    printf 'USB_SYSFS=VISIBLE; USB enumeration not performed\n'
else
    printf 'USB_SYSFS=UNAVAILABLE; USB enumeration not performed\n'
fi
if command -v findmnt >/dev/null; then
    printf 'Workspace filesystem type (not backing device):\n'
    if timeout 5s findmnt -n -o FSTYPE --target .; then rc=0; else rc=$?; fi
    printf 'findmnt_exit=%s\n' "$rc"
else
    printf 'findmnt=BLOCKED\n'
fi
printf 'FALLBACK_COMPLETE: inspect individual statuses; live bus tools remain pending\n'
```

The anonymous PCI labels are sequential row labels for this run only. `BINDING=VISIBLE` confirms a visible resolved driver symlink, not runtime usability. `NOT_CONFIRMED` covers absent, masked, inaccessible and raced links. A disappearing class attribute is reported as unavailable; enumeration and reading occur at different times. A cap overflow prevents reading the PCI attributes. The total command duration depends on the number of readable attributes; do not rerun if restricted or if the environment is unstable. A successful fallback exit indicates it completed its own reporting workflow, not that all hardware was visible. A class code ending in `00` does not imply missing data; zero-valued class components may be valid. Compare against a real selected `lspci` row only when both tools are available and authorized in the same scope; the anonymized row labels are not join keys. Neither script writes device state or creates a workload.

## 10. Interpretation and practical inventory documentation

Use a repeatable sequence: **scope -> discovery -> identity -> relationship -> binding -> access -> runtime -> workload evidence**. Each step narrows the question; do not skip the distinction between device and application.

| Evidence field | Example entry (SIMULATED) |
|---|---|
| Environment / authorization | Private VM, ordinary user, approved lab |
| Time / tool version | UTC timestamp; local version or BLOCKED |
| Device family | Block / PCI / USB |
| Count / class / type | 2 visible block objects; storage class; sanitized label |
| Capacity | 128 GiB reported address space, not available disk space |
| Connection / parent | Virtual block interface; parent mapping unknown |
| Driver association | Visible driver link or NOT CONFIRMED |
| Access / runtime | NOT TESTED in this lesson |
| Evidence status | OBSERVED, CALCULATED, SIMULATED, PENDING/BLOCKED |
| Next verification | Map workspace; check authorized runtime later |

Collect actual commands, exit statuses, sampling start/end times and evidence scope privately. Inventory is not a time-series utilization measurement. Avoid publishing raw addresses or sensitive identifiers. Count only the stated object class and distinguish rows from unique devices. If you report a type summary, do not join by vendor/device pair alone: multiple devices can share that pair. If deduplicating in a single inventory use an appropriate scoped key; never assume it survives reboot. For diagnosis keep verified findings separate from hypotheses and report unknown layers. No meaningful benchmark or observer-overhead quantification is claimed by this exercise. A tool's version and output format belong with the record.

## 11. Six diagnostic case studies (all SIMULATED)

### A. GPU enumerated, application reports no accelerator

Observation: a PCI display/accelerator class appears; no authorized application-runtime check exists. Hypotheses: unsuitable driver, missing runtime, device access restricted, or the class is not supported by the workload. Next: confirm driver association and use the vendor-supported read-only inventory/runtime compatibility checks in SC08. Do not install a random driver or reset the GPU. Finding: enumeration only, application readiness pending.

### B. Large virtual disk, nearly full workspace

Observation: a 128 GiB virtual disk appears, but a path's filesystem has 2 GiB available. The disk capacity does not establish that the workspace has access to that capacity. Check `findmnt` for the authorized path and `df` for that same filesystem. Partitions, quotas, overlays or different backing storage may explain the discrepancy. Do not resize partitions. Correlate with Lesson 18 if deleted-open files are suspected.

### C. USB adapter visible, no corresponding storage

Observation: a USB storage-like adapter is listed but no additional block device appears. Hypotheses include absent medium, missing interface association, initialization failure, visibility restriction or timing. Compare authorized basic topology and later kernel-log evidence. Do not query serials or reconnect hardware. A USB controller listing alone does not establish a connected storage device.

### D. Network controller present, API requests time out

Observation: Ethernet class appears in PCI inventory. This confirms a visible function, not an active link or working network. Reuse Module 04 scoped network diagnostics for interface, route and DNS evidence. Link, network policy, name resolution and application service are separate checks. Do not change routing or driver settings.

### E. Same vendor/device ID appears twice

Observation: two PCI functions share a vendor/device pair. They could be distinct identical endpoints, virtual functions, or functions within a wider topology. Record their separate scoped addresses privately and inspect topology before inferring counts. No assumption about number of physical cards. An inventory row is not a unique serial identity.

### F. Storage latency increased despite an NVMe controller entry

Observation: an NVMe-class controller is visible; application records/s fell. Inventory does not quantify latency, queue depth or utilization. Establish that the affected path maps to the relevant namespace and compare authorized `iostat`/diskstats metrics from Lesson 15, workload progress, and later kernel health evidence. A controller may be visible but the workload may use network storage instead. Do not run a raw-device benchmark or conclude drive failure.

## 12. Engineering applications and trade-offs

- **Data engineering:** map ETL scratch storage and input paths before measuring throughput; verify that an apparent disk size actually relates to the filesystem used. Parallelism cannot compensate for a wrongly identified I/O path.
- **AI training:** establish accelerator exposure, driver association and runtime compatibility before assigning GPU workloads. Data loaders may be storage- or CPU-limited even with a usable GPU.
- **AI inference:** inventory the serving environment consistently across replicas. Differences can guide investigation but require measured latency/throughput and application correctness before capacity decisions.
- **Infrastructure operations:** preflight inventory after authorized configuration changes, correlate differences with change records, and preserve evidence before remediation. Collection scope and privacy cost increase with detailed hardware scans; use the smallest sufficient query.

Inventory tools are quick exploratory aids, but output is dynamic. Human-readable names can be stale, virtual topology may be misleading, and a new device may appear before additional metadata is ready. Repeating a small authorized query at a later time can distinguish a transient result; do not force a rescan or trigger hotplug. Avoid exposing topology in external support tickets; provide sanitized class, version, scope and error status instead. Defer temperature and thermal throttling to Lesson 27, health counters and SMART to Lesson 28, GPU runtime details to SC08, and NUMA to Lesson 23.

## 13. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Sum disk and partition capacities | Select one accounting layer; partitions are contained ranges |
| Treat `RO=0` as permission | Check authorization and OS access separately; no writes here |
| Treat `TRAN` or a device name as proof of physical backing | Report only exposed transport; map scope independently |
| Assume `lspci` row equals physical card | Distinguish functions, bridges and virtual devices |
| Treat vendor/device ID as serial | IDs identify types, not necessarily units |
| Assume driver candidate is bound | Distinguish possible modules and actual binding |
| Treat USB speed as measured throughput | Convert units and account for overhead and workload |
| Missing utility means no hardware | Report BLOCKED and use permitted fallback |
| `lsblk` shows disk, therefore filesystem usable | Check mount scope and authorized filesystem access |
| Hardware is visible, therefore model runtime works | Verify supported runtime and application correctness separately |
| Query all device attributes for completeness | Minimize scope and avoid sensitive identifiers |

## 14. Independent exercises and answer guide

Attempt independently before reading the answer guide. All supplied numbers and device rows below are SIMULATED. No extra live workloads are needed.

1. A disk reports 68,719,476,736 bytes. Convert to GiB and decimal GB. Is either a measurement of filesystem free space?
2. A 64 GiB disk has disjoint partitions of 8 GiB and 48 GiB. Calculate the nominal remainder and explain the error in reporting 120 GiB total storage.
3. Decode `0000:0a:03.1` and explain why `0000:0a:03.0` might belong to the same device, without claiming there are two physical cards.
4. Given a PCI sysfs class `0x020000` and a visible driver symlink, state exactly what is known and list two checks still needed before declaring a network application usable.
5. Convert a reported USB speed of 5 Gbit/s to decimal MB/s and binary MiB/s. Explain why this is not a file-copy prediction.
6. A container exposes two block objects, while its lab path is overlay. `lspci` is missing. Produce a three-row evidence table and say which layer cannot be mapped.
7. Two `lsblk` tree rows have the same scoped major:minor and size. Explain why naive summation is unsafe and identify what to verify before deduplication.
8. A GPU PCI entry exists but its runtime check is blocked. Draft a sanitized five-line inventory record and two competing hypotheses. State an authorized next check without altering hardware.

### Answer guide

1. 64 GiB; 68.719476736 GB. Both represent the same reported block capacity. Free space needs filesystem-specific evidence.
2. Partitions total 56 GiB; nominal remainder 8 GiB, not guaranteed allocatable. The 120 GiB sum double-counts partition ranges within the 64 GiB disk.
3. Domain 0, bus hexadecimal 0a (decimal 10), device 03, function 1. Function 0 shares the domain/bus/device portion. Physical card count remains unverified.
4. Class 02/subclass 00/interface 00 indicates an Ethernet-class function; a visible driver link establishes observed association evidence. Interface and link state, route/service reachability or application permissions remain to be checked through approved networking procedures.
5. 5,000,000,000 bits/s / 8 = 625,000,000 B/s = 625 MB/s = about 596.05 MiB/s, before protocol/device/workload constraints.
6. Block inventory: OBSERVED two objects; workspace: OBSERVED overlay filesystem; PCI: BLOCKED utility absent. The workspace's physical storage mapping and physical PCI inventory are unknown. A visible block object is not necessarily the backing device.
7. Same scoped identity may appear more than once because of relationships. Confirm device number, collection scope, timing and topology. Select the relevant accounting layer and avoid summing unrelated layers; do not infer global uniqueness or physical capacity.
8. Example: environment private VM; PCI accelerator candidate visible; numeric identity retained privately; driver/runtime readiness unverified; application access pending. Hypotheses include incompatible runtime or missing device access. Next: verify authorized driver association and later approved vendor utility; no driver or permission change.

## 15. Mastery verification and downstream dependencies

Submit a sanitized inventory of the admitted environment or the clearly labeled simulated alternative. Include UTC timestamp, kernel/tool version, scope, each command status, selected device class/type, byte units, one interpreted relationship, binding evidence (or unknown), and one explicit limitation. Calculate the capacity and sector-ratio examples unaided. Describe at least two reasons an enumerated device may not be usable. Explain why neither a PCI listing nor `lsblk` establishes latency or GPU readiness.

| Gate | Acceptance |
|---|---|
| Knowledge | Correctly distinguish buses, block objects, drivers, interfaces and runtime |
| Calculations | Correct units and no parent/child double counting |
| Practical | Bounded non-root execution of available inventory tools and exact status capture; missing tool gates marked pending |
| Evidence | Sanitized scope-aware records; no fabricated output or hardware claims |
| Safety | No unauthorized device access, privilege change, raw I/O or hardware mutation |
| Diagnostic reasoning | Two plausible causes and a discriminating next check for a visible but unusable device |

Safety is a veto gate. The simulated path supports analytical learning but cannot satisfy live `lspci` or `lsusb` execution if either tool is unavailable. No learner mastery is presumed from this file. Review local manual pages before each new environment. Next study: original lesson `26-dmesg-journalctl-kernel-and-hardware-errors.md`, which adds time-correlated kernel evidence without altering hardware. This lesson provides inventory context for Lessons 27–28 and SC08, not their health or accelerator-specific procedures.
