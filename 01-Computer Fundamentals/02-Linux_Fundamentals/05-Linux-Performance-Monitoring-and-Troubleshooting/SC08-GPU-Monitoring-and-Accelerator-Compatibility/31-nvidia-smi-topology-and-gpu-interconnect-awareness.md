# 31 — nvidia-smi Topology and GPU Interconnect Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC08-GPU-Monitoring-and-Accelerator-Compatibility/`  
**Study sequence:** Filename 31; scheduled file 31 of 66.  
**Level:** Beginner to advanced foundational topology interpretation.

## 1. Purpose, prerequisites and outcomes

A machine presents three GPUs. Two appear close to each other in a topology report; another pair appears connected by NVLink. Does the report prove that a training job exchanges data at a particular rate? No. First identify the hardware relationships, then establish which links and access modes the installed software supports, and finally measure correct useful work in a separately authorized experiment. This lesson teaches the first two stages at awareness level and the reasoning needed for the third.

| Prerequisite | Reused knowledge |
|---|---|
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | CPU IDs, sockets, cores, online CPUs |
| [23 — NUMA locality](../SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md) | Locality, CPU eligibility, memory placement |
| [29 — GPU inventory](29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | Driver, device identity, telemetry |
| [30 — GPU sampling](30-nvidia-smi-processes-query-gpu-and-sampling.md) | Scope, identity, missing data, privacy |
| [17 — Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | PCI bus and device inventory |
| [02 — Measurement fundamentals](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Units, baseline, observation boundaries |

Reuse the upstream bus, GPU architecture and memory-system concepts instead of relearning circuitry or GPU programming. After this lesson you should be able to draw CPU-to-GPU and GPU-to-GPU paths; interpret topology categories and affinity columns; explain link capability versus negotiated state versus measured transfer; safely inspect an authorized host or use a synthetic alternative; and document what is known and unknown. You will not configure PCIe, enable peer access, tune NCCL, run a multi-GPU benchmark or design a distributed cluster here.

## 2. Topology: the arrangement of resources and paths

Topology is a description of how resources connect. An inventory tells you which resources are visible; topology tells you how they relate. A bandwidth measurement tells you how much data crossed a defined boundary per unit time. These are complementary, not interchangeable.

In a conventional discrete accelerator system, the CPU executes host code and controls devices, system RAM holds host data, and each GPU usually has its own device memory. The PCI Express (PCIe) root complex connects the processor/memory subsystem to the PCIe hierarchy. A root port leads to a device or switch. A switch has upstream and downstream ports and forwards transactions between appropriate ports. A PCIe endpoint is a device function such as a GPU. An intersocket or other host interconnect may carry traffic between NUMA domains. Not every platform follows this model: integrated and coherent CPU/GPU systems can have different primary data paths.

**ILLUSTRATIVE — not a detected machine**

```text
NUMA node 0                         NUMA node 1
CPU group A <--- host fabric -----> CPU group B
    |    |                              |    |
 RAM A   root complex A               RAM B  root complex B
             |                                |
          PCIe switch                     PCIe root port
           /      \                           |
      GPU0          GPU1 ================== GPU2
      VRAM0         VRAM1   NVLink example   VRAM2
```

GPU0 and GPU1 share a switch. GPU2 has a different host path. The illustrative GPU1–GPU2 NVLink provides a distinct possible GPU-to-GPU route. The diagram is a teaching construction, not a claim that a particular commercial system implements this combination. PCIe still supplies host connectivity for each device in this example. A GPU's identity is not the position of a box in a drawing. Record a stable private identity mapping from the authorized inventory, then use aliases in evidence.

Follow a CPU-to-GPU transfer conceptually: a host buffer is prepared in RAM; software requests data movement; the driver and hardware establish the transaction; a DMA-capable engine may move data over the host interconnect; the GPU consumes the destination buffer when synchronization permits. Host code need not copy every byte with CPU instructions. Pinning, mapping, coherency, copy engines and asynchronous transfers depend on the runtime and platform. Their implementation is reserved for later curricula.

GPU-to-GPU communication may follow a direct supported peer path, or a route mediated by host memory or software. The path category does not establish which route a specific application actually takes. A multi-GPU model might distribute independent work, exchange activations, or combine partial results; communication costs depend on payload size, transfer direction, synchronization and overlap with computation. A job with no peer traffic cannot benefit from a faster peer link merely because one exists.

## 3. PCIe foundations: lanes, links, negotiated state and units

PCIe is a packet-based, point-to-point serial interconnect. A lane supports signaling in both directions; links aggregate lanes. Width is conventionally expressed as x1, x4, x8, x16, etc. Link generation identifies a protocol generation; the current negotiated generation and width can be below what the system/device combination supports. Nominal card specification is not necessarily the configured system maximum. A physically x16 connector can have fewer electrically connected lanes. Power-management behavior can reduce link speed or width in idle states on supported platforms. Therefore a single idle report is not evidence of defective hardware.

| Quantity | Unit / example | Interpretation |
|---|---|---|
| Link generation | Gen 4 | Protocol generation, not actual payload rate |
| Link width | x8 | Number of negotiated lanes, not 8 GB/s |
| Signaling transfer rate | GT/s per lane | Transfers per second; not automatically GB/s |
| Payload throughput | bytes/s, GB/s, GiB/s | Amount of defined payload delivered per elapsed time |
| Latency | ns, µs, ms | Delay for a defined operation and endpoint boundary |
| Bidirectional aggregate | bytes/s across both directions | Different from one-direction rate; cannot silently substitute |

PCIe generation, width, encoding, protocol overhead, shared upstream links, other traffic, host memory bandwidth and software determine possible rates. The slowest relevant resource can constrain the path. Two downstream links sharing an upstream port do not each receive exclusive upstream bandwidth. A switch can also forward eligible peer traffic without sending it to host RAM; this depends on hardware and software routing support. Do not calculate application GB/s by counting switches or multiplying the matrix label by a constant.

For supported NVIDIA versions, selected PCIe fields may describe current and maximum generation/width. Inspect local `--help-query-gpu` first. The following is a syntax example only; substitute the approved management index after identity verification and do not execute on a shared unapproved host:

```bash
nvidia-smi --help-query-gpu
nvidia-smi -i 0 --query-gpu=pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv
```

These field names are candidate syntax to confirm against the installed help, not a portable query contract. The example assumes GPU index 0 is verified as authorized. If the installed release exposes different field names or refuses the query, mark unavailable. Current and maximum values can describe the device/system connection, not the complete end-to-end path. For an already approved PCI device, the earlier inventory lesson provides read-only sysfs mapping. Fields such as `current_link_speed`, `current_link_width`, `max_link_speed`, `max_link_width` and `numa_node` may be present in the device directory; do not assume all exist. A NUMA value of `-1` means locality is unknown. Do not write any sysfs attributes or inspect device configuration-space registers for this lesson.

## 4. NVLink and peer communication awareness

NVLink is NVIDIA's high-bandwidth interconnect family. Compatible systems can link GPUs or other supported endpoints; NVSwitch-based fabrics can connect multiple devices through a switching architecture. These products and topologies differ across generations. A matrix entry representing a bonded set of links is not a per-link data-rate specification. For some platforms, CPU-to-GPU communication can use a coherent interconnect rather than primarily PCIe. Do not infer link generation, supported memory semantics, topology of a fabric, or payload rates from a short label.

Distinguish three claims:

| Claim | Evidence required | What it does not establish |
|---|---|---|
| Topology category is NV2 or PIX | Current supported topology report and legend | Peer read/write permission or traffic rate |
| Peer access capability is supported | Version-specific capability query for exact pair/direction, compatible runtime and configuration | Actual application chose or used that path |
| Application transfer reached a stated rate | Authorized measured bytes, direction, completion boundary, actual time and correct output | All workloads or transfers attain the same rate |

Peer-to-peer (P2P) access allows a supported device to access or transfer to another device's memory under appropriate software and platform conditions. Hardware connectivity is necessary for a given physical route but does not by itself grant access. Driver/runtime compatibility, IOMMU, PCIe Access Control Services, virtualization, partitions, fabric initialization and permissions can affect availability or routing. Never disable IOMMU/ACS, change routing, enable peer access, or change fabric configuration to make a demonstration pass. A management capability report can itself have limitations (for example, theoretical capability reporting on some Windows versions). Software support for a particular operation can be asymmetric or different for read, write and atomic operations. Respect the installed documentation and preserve unknowns. In a restricted MPS device-enumeration view, physical topology queries may not be supported. MIG partition identity does not by itself establish a distinct physical interconnect. WSL exposes only a subset of management functionality, and containers may expose only assigned devices. A successful `nvidia-smi` report is not proof of CUDA application compatibility; Lesson 33 owns detailed compatibility diagnosis.

## 5. Reading `nvidia-smi topo` reports

`nvidia-smi` exposes driver management information via NVML for many functions. Its topology subcommand presents connectivity categories and locality metadata on supported platforms. Ordinary `topo -m` can include NICs as well as GPUs; some NIC entries may not be RDMA-capable. A topology query can enumerate the entire visible device scope even when you intend to study only one device. Some environments or versions need elevated access for complete PCI/NIC discovery; stop if denied, do not elevate. Read the installed `topo -h` and actual legend, because options, layout, missing fields and supported device types vary. Do not treat a version-dependent human-readable matrix as a stable CSV schema.

| Read-only command (syntax study) | Purpose |
|---|---|
| `nvidia-smi topo -h` | Local help and supported options |
| `nvidia-smi topo -m` | General connectivity matrix and affinities |
| `nvidia-smi topo -mp` | PCI-only view, excluding NVLink routes |
| `nvidia-smi topo -p -i 0,1` | Report PCIe traversal for the approved pair |
| `nvidia-smi topo -p2p r` | Report pairwise read-capability status, if supported |
| `nvidia-smi topo -p2p w` | Report pairwise write-capability status, if supported |
| `nvidia-smi topo -C -i 0` | NUMA ID of nearest CPU, where supported |
| `nvidia-smi topo -M -i 0` | NUMA ID of nearest memory, where supported |
| `nvidia-smi topo -gnid -i 0` | GPU's own NUMA ID, if applicable and supported |

Only the bounded help and `-m` commands in the practical are required. Other rows are documentation examples, not an instruction to run every query. The `-p2p` capability letters also include `n` for NVLink, `a` for atomics and `p` for PCIe on documented versions. Read the returned capability legend; do not interpret unknown strings as successful access. This is a report, not a peer-enable action. The numeric IDs above are placeholders for explicitly approved management indices, not universally safe targets.

### Matrix legend (typical, version-dependent)

| Label | Meaning |
|---|---|
| `X` | Same device on row and column; no peer comparison |
| `PIX` | PCIe path through at most one switch/bridge according to report variant |
| `PXB` | Multiple PCIe switches/bridges without the host bridge |
| `PHB` | PCIe path involving a host bridge |
| `NODE` | PCIe plus connectivity between host bridges in one NUMA node |
| `SYS` | PCIe plus host interconnect across NUMA nodes |
| `NV#` | Path using a bonded set of the indicated number of NVLinks |
| `N/A` / unsupported | Missing or inapplicable report value; consult legend and scope |

The exact general-matrix legend in some releases says one PCIe switch for `PIX`, while other topology views use at most one bridge. These are categorical descriptions; read the local legend rather than derive exact hop counts. `NV2` is two bonded links in this legend, not 2 GB/s, a second-generation NVLink or a latency measure. `SYS` does not identify a specific numerical bandwidth. Do not rank labels as a universal performance ladder.

**SIMULATED teaching matrix A** — corresponding to the conceptual diagram, with invented affinity hints:

| | GPU0 | GPU1 | GPU2 | CPU Affinity | NUMA Affinity |
|---|---|---|---|---|---|
| GPU0 | X | PIX | SYS | 0-3 | 0 |
| GPU1 | PIX | X | NV2 | 0-3 | 0 |
| GPU2 | SYS | NV2 | X | 4-7 | 1 |

Read row GPU0, column GPU1: a PCIe-local path category. Row GPU1, column GPU2: bonded NVLink path category. Row GPU0, column GPU2: cross-NUMA host path category. A corresponding PCI-only view might show SYS for GPU1–GPU2 instead of NV2. These are invented relationships, not actual report lines or physical compatibility assertions. The matrix describes three unordered peer pairs, not six separate independent links. A single-GPU report has no distinct GPU peer pair. A missing report does not establish that there are zero GPUs.

## 6. CPU and NUMA affinity: cross-checking the topology

CPU Affinity in the GPU report is a locality hint listing logical CPU IDs near the device, potentially filtered by the reporting environment. NUMA Affinity identifies a reported memory-locality node; GPU NUMA ID, when supplied, is a different field and can be unavailable. Neither is the actual CPU affinity of a particular workload, nor where its pages reside. `lscpu -p=CPU,NODE,SOCKET,CORE` gives OS-exposed CPU topology; column support depends on installed util-linux. The own-task allowed list or `os.sched_getaffinity(0)` reports scheduling eligibility for the calling task. An application can have narrower or different eligibility than a collector. Check own scope, not other processes. Compare same environment/time and CPU namespace; an absent or nonmatching ID can reflect visibility, hotplug or virtualization rather than physical failure. A CPU ID is an OS logical processor identifier, not a physical core count or a guarantee of sustained CPU quota.

For Matrix A assume a private job may run on CPU IDs 2–5. GPU0 and GPU1 hints intersect it in {2,3}; GPU2 intersects in {4,5}. All three have two eligible IDs in the example. That does not prove which CPU the workload runs on, whether its host buffers are local, or which GPU is best. If an affinity field is `N/A`, there is no valid intersection to calculate. An empty known intersection means no common IDs within the compared scopes, not no GPU access. If memory node information is missing, do not infer it from a CPU number. The previous NUMA lesson explains first-touch, memory policy and migration; do not modify those policies here.

Compare `lstopo --of console` only when available and the entire topology scope is approved. hwloc maps processor, memory and I/O locality, but may filter devices or lack optional discovery support. Its logical indices may differ from OS physical IDs. Virtual PCI topology may not equal physical topology. Reuse inventory evidence from lesson 17 (authorized PCI address mapping) and lesson 29 (authorized GPU identity mapping); private IDs must be redacted in shared artifacts. Do not run unrestricted `lspci -vv`, full hardware dumps or scan other jobs to fill a missing report.

## 7. Quantitative reasoning without inventing throughput

Count distinct unordered pairs in a fully identified set of n GPUs as n(n−1)/2, because each pair can occur in two directions in a matrix. With 3 GPUs: 3×2/2=3. With 1: 1×0/2=0. Directional capability can instead have n(n−1) entries; do not collapse directional capability to unordered connectivity. A matrix entry is not a count of physical cables or an independent bandwidth budget.

Known CPU hint overlap (matrix A): |{0,1,2,3} ∩ {2,3,4,5}| = 2. Relative to the four hint IDs, coverage is 2/4 = 50%; relative to four allowed IDs it is also 50% in this specific example. Denominators may differ. Neither fraction is utilization or latency improvement. For no known hint, report NA instead of 0%.

**CALCULATED illustrative units only.** 256 MiB = 256×1,048,576 = 268,435,456 B. Suppose a future independent, authorized measurement records exactly that successfully delivered payload, in one direction, over a verified completion interval of 0.040 s. Then useful payload rate = 268,435,456/0.040 = 6,710,886,400 B/s = 6.7108864 GB/s = 6.25 GiB/s. A separately hypothetical 0.020 s for the same verified payload yields 12.5 GiB/s and elapsed ratio 2. These are arithmetic examples with hypothetical measurement inputs, **not predictions or measured values for PIX or NV2**. If the time is zero, unknown or only enqueue duration, withhold the rate. If transferred bytes are missing, count the topology category only. The exercise performs no actual transfers or bandwidth tests.

Latency matters even when large transfers have good throughput. A small message can spend a large proportion of its time in launch, protocol and synchronization overhead; many small messages and one big message may have different elapsed time for the same total bytes. Overlapped transfer and computation do not generally permit adding their durations to derive wall time. Contention can make concurrently measured rates unlike isolated rates. Do not extrapolate a peak interface specification into training step speedup. Compare useful progress, correctness, message sizes, actual operation completion and independently known workload conditions before attributing delay to an interconnect.

## 8. Safe laboratory admission and stop conditions

Use only an isolated, authorized private GPU host or disposable VM with no unrelated device/workload disclosure. Entire visible topology must be approved, including CPU, NIC and other device entries that the command may expose. A device reservation alone is insufficient for a global topology matrix. If this is not known, use the offline route. No GPU purchase, cloud instance launch, install, root/sudo, permission escalation, device reset, link setting change, clock/power adjustment, benchmark, CUDA workload or memory-policy modification is needed. Use ordinary user, trusted installed binaries, trusted PATH, a private terminal and no shared logs or screenshots. Keep exact IDs and raw reports private; submit aliases, selected categories and known/unknown status. Stop immediately if unauthorized devices, permission errors, unexpected output, timeout, changing identity or excessive overhead occur. Do not try another more privileged command to bypass denial.

## 9. Guided practical A — bounded read-only collection

Save the following as `topology_inventory.py` in your private workspace. It first reports only counts of local CPU/NUMA rows and own CPU eligibility; it does not publish CPU topology IDs. Then it checks utility availability. When available, the whole approved report is shown **only in the private terminal** for manual interpretation. No raw output is persisted by the script. Do not pipe or tee it into shared logs. The script's successful query status only means the command returned output; you must still inspect the report and local legend manually. The flag is a human authorization assertion, not a proof of authorization. A noninteractive session is refused for GPU queries, not for CPU-only fallback. Python is used as a supplied helper, not a programming prerequisite; read the input, command, validation, output and stop boundaries.

```python
import csv
import os
import shutil
import subprocess
import sys
import time
from datetime import datetime, timezone


def query(args):
    try:
        result = subprocess.run(args, capture_output=True, text=True,
                                timeout=5, env={**os.environ, 'LC_ALL': 'C'})
    except (OSError, subprocess.TimeoutExpired, UnicodeError):
        return None, 'execution_unavailable'
    if result.returncode != 0 or result.stderr.strip():
        return None, f'query_failed_or_diagnostic (exit={result.returncode})'
    if not result.stdout.strip() or len(result.stdout) > 65536:
        return None, 'empty_or_oversized_report'
    return result.stdout, 'returned'


def cpu_counts(text):
    rows = {}
    for line in text.splitlines():
        if not line or line.startswith('#'):
            continue
        row = next(csv.reader([line]))
        if len(row) != 4 or not row[0].isascii() or not row[0].isdigit():
            raise ValueError('unexpected CPU row')
        cpu = int(row[0])
        if cpu in rows:
            raise ValueError('duplicate CPU')
        if any(v not in ('', '-') and not (v.isascii() and v.isdigit()) for v in row[1:]):
            raise ValueError('unexpected topology ID')
        rows[cpu] = row[1:]
    if not rows:
        raise ValueError('no CPU rows')
    nodes = {v[0] for v in rows.values() if v[0] not in ('', '-')}
    return len(rows), len(nodes), sum(v[0] in ('', '-') for v in rows.values())


def main():
    if os.geteuid() == 0 or sys.argv[1:] != ['private-topology-approved']:
        print('REFUSED: ordinary user and explicit private-scope admission required')
        return 2
    print('UTC start:', datetime.now(timezone.utc).isoformat(), flush=True)
    start = time.monotonic()
    try:
        print('Own-task eligible CPU IDs:', len(os.sched_getaffinity(0)))
        cpu = shutil.which('lscpu')
        if cpu:
            text, status = query([cpu, '-p=CPU,NODE,SOCKET,CORE'])
            if text is not None:
                try:
                    count, nodes, missing = cpu_counts(text)
                    print(f'CPU rows={count}; known nodes={nodes}; unknown node rows={missing}')
                except ValueError:
                    print('CPU topology: parse_unavailable')
            else:
                print('CPU topology:', status)
        else:
            print('CPU topology: tool_missing')
        smi = shutil.which('nvidia-smi')
        if not smi:
            print('GPU topology: tool_missing; physical GPU state unknown')
            return 3
        if not sys.stdin.isatty() or not sys.stdout.isatty():
            print('REFUSED: GPU report requires private interactive terminal')
            return 2
        if input('Entire visible GPU/CPU/NIC topology approved? Type APPROVED: ') != 'APPROVED':
            print('REFUSED: scope not confirmed')
            return 2
        for args in ([smi, 'topo', '-h'], [smi, 'topo', '-m']):
            text, status = query(args)
            if text is None:
                print('GPU topology:', status)
                return 4
            print('PRIVATE REPORT — do not publish raw data:')
            # Replace nonprinting control characters other than tabs/newlines.
            print(''.join(c if c.isprintable() or c in '\n\t' else '?' for c in text))
            if args[-1] == '-h' and input('Does local help support -m? Type YES: ') != 'YES':
                print('GPU topology: unsupported or unconfirmed')
                return 3
        print('GPU report returned; manual validation required, not a performance result')
        return 0
    except (KeyboardInterrupt, EOFError):
        print('Stopped; no further queries')
        return 130
    finally:
        print('Elapsed collector seconds:', round(time.monotonic()-start, 6))
        print('UTC end:', datetime.now(timezone.utc).isoformat())


if __name__ == '__main__':
    sys.exit(main())
```

Run only after the admission check:

```bash
python3 topology_inventory.py private-topology-approved
```

A query timeout is five seconds per invocation; the interactive confirmation time is not bounded. The helper captures output in memory, checks size after completion (not a streaming memory cap), and does not retain it on disk. A timeout cannot guarantee immediate termination of a kernel-blocked operation. Stop the lab rather than retry continuously. Exit 0 means a report was returned and needs human review; 2 means refusal; 3 means tool missing or unconfirmed support; 4 means failed query; 130 means interrupted or input closed. No raw identifiers should leave the private terminal. If the GPU tool is absent, submit CPU counts and an explicit unavailable GPU status. CPU collection may also be unavailable independently; do not promote a partial CPU fallback to a complete topology report.

**Interpretation worksheet** — after a successful authorized report, verify row/column labels and legend, count GPU pairs only (exclude NICs and diagonal), identify at least two different path categories when present, compare CPU/NUMA hints with same-scope `lscpu` and prior approved inventory, and state whether peer capability and actual throughput are known. If only one GPU is visible, report no visible peer pair. If a report is missing, do not invent GPU count. Record model, driver, tool release and platform from approved inventory; redact UUIDs, PCI addresses, serials and hostnames. A mismatch triggers rechecking identity and scope, not configuration changes. No settings changed means no device rollback is required. End collection and remove your private working script if no longer needed.

## 10. Guided practical B — offline topology interpretation

No GPU is required. Use Matrix A above, draw the two paths from GPU0 to GPU1 and GPU1 to GPU2, and label the path categories. Compare the fictional locality hints with allowed IDs 2–5. The supplied helper is a deliberately restricted normalized teaching schema, not a parser for NVIDIA's live text. It requires a symmetric categorical matrix, distinct aliases, no more than 16 GPUs and CPU IDs 0–4095 for bounded exercises. Live directional capability reports, larger systems, device partitions and unknown new labels are out of scope; do not silently transform them into this schema. A missing field is `None` or `N/A` as documented in the helper; an unsupported pair stays unknown. No actual GPU operation or transfer is attempted.

Save as `topology_fixture.py`:

```python
import re
import json
import sys
from fractions import Fraction
from itertools import combinations

FIXTURE = {
    'labels': ['GPU0', 'GPU1', 'GPU2'],
    'matrix': [['X','PIX','SYS'], ['PIX','X','NV2'], ['SYS','NV2','X']],
    'hints': ['0-3', '0-3', '4-7'],
    'nodes': [0,0,1],
    'allowed': '2-5',
}


def cpuset(text):
    if text is None or text == 'N/A':
        return None
    if not isinstance(text, str) or not re.fullmatch(r'[0-9]+(?:-[0-9]+)?(?:,[0-9]+(?:-[0-9]+)?)*', text):
        raise ValueError('invalid CPU list')
    out = set()
    for part in text.split(','):
        ends = list(map(int, part.split('-')))
        a,b = ends[0],ends[-1]
        if a > b or b > 4095:
            raise ValueError('unsupported CPU range')
        ids = set(range(a,b+1))
        if out & ids:
            raise ValueError('duplicate CPU ID')
        out |= ids
    return out


def analyze(d):
    if not isinstance(d,dict) or set(d) != set(FIXTURE):
        raise ValueError('unexpected schema')
    labels, matrix, hints, nodes = (d[k] for k in ('labels','matrix','hints','nodes'))
    if not all(isinstance(x,list) for x in (labels,matrix,hints,nodes)):
        raise ValueError('expected lists')
    n = len(labels)
    if not 1 <= n <= 16 or any(not isinstance(x,str) or not re.fullmatch(r'GPU[0-9]+',x) for x in labels) or len(set(labels)) != n:
        raise ValueError('invalid labels')
    if any(len(x)!=n for x in (matrix,hints,nodes)) or any(not isinstance(row,list) or len(row)!=n for row in matrix):
        raise ValueError('invalid matrix dimensions')
    if any(v is not None and (type(v) is not int or v < 0) for v in nodes):
        raise ValueError('invalid node')
    for i,row in enumerate(matrix):
        for j,v in enumerate(row):
            if not isinstance(v,str) or not re.fullmatch(r'X|PIX|PXB|PHB|NODE|SYS|NV[1-9][0-9]*|N/A',v):
                raise ValueError('unknown category')
            if (i==j) != (v=='X') or v != matrix[j][i]:
                raise ValueError('invalid symmetric teaching matrix')
    allowed = cpuset(d['allowed'])
    pairs = [(labels[i],labels[j],matrix[i][j]) for i,j in combinations(range(n),2)]
    overlaps = []
    for label,hint,node in zip(labels,hints,nodes):
        ids = cpuset(hint)
        count = None if ids is None or allowed is None else len(ids & allowed)
        overlaps.append({'gpu':label,'known_node':node,'common_ids':count,
                         'hint_coverage_pct':None if count is None else float(Fraction(100*count,len(ids)))})
    return {'distinct_pairs':len(pairs),'known_pairs':sum(v!='N/A' for _,_,v in pairs),
            'pairs':pairs,'affinity':overlaps,'actual_peer_access':None,'achieved_throughput':None}


if __name__ == '__main__':
    print('SIMULATED — no hardware queries')
    print(json.dumps(analyze(FIXTURE), indent=2))
```

Run `python3 topology_fixture.py`. Expected SIMULATED results: three distinct pairs, three known categories (PIX, SYS, NV2); each GPU has two common CPU IDs and 50% hint coverage. Actual peer access and achieved throughput are null. Change one symmetric pair to `N/A`: two known pairs remain. Change a hint to `None`: its coverage is null, not zero. A single-device fixture with only `X` has zero pairs. A mismatched matrix dimension or diagonal must raise `ValueError`. Independently compute each intersection using the written lists before comparing the helper's output. Do not fabricate a timing sample; the two hypothetical transfer rates in section 7 are independent arithmetic only.

### Evidence record template

| Field | Entry |
|---|---|
| Provenance | OBSERVED for live results; SIMULATED for Matrix A; CALCULATED for arithmetic |
| Scope and timestamp | Authorized device set and UTC observation window, aliases only |
| Tool and compatibility | Installed version, platform and supported report status; unknown if unavailable |
| Topology | Pair categories, legend and affinity hints, or unavailable |
| Peer capability | Exact operation and scope if separately verified; otherwise unknown |
| Useful work | Independent workload evidence if already authorized; otherwise not measured |
| Conclusion | One supported observation, one hypothesis, competing explanation, next safe check |

## 11. Engineering investigations (all SIMULATED)

1. **Different GPU paths.** GPU0–GPU1 is PIX, GPU1–GPU2 NV2. A future communication-heavy placement might prefer a supported peer path, but the matrix cannot rank actual rates. Check supported operation, runtime mapping and workload traffic in a later approved environment. A compute-only job may not benefit.
2. **Idle link width.** Current generation/width is lower than reported maximum while idle. Power management, platform lane allocation and negotiated state are alternatives. Preserve the snapshot and compare existing authorized activity observations; do not launch a benchmark or retrain a link. Escalate persistent discrepancies to the hardware owner.
3. **Host-to-device feeding.** A GPU's CPU hint is 4–7 but the loader's independently confirmed allowed list is 0–3. This is a known empty intersection, not proof of remote RAM placement. Check actual loader progress, CPU constraints, page placement evidence from approved reports and I/O stalls. A slow storage pipeline is a competing hypothesis.
4. **Container visibility.** The application sees one device while an authorized host report lists several. Device exposure, ordinal remapping and runtime/driver differences can explain the discrepancy. Compare the assigned device identity privately. Do not expose more devices or change security settings. Report compatibility as pending.
5. **P2P unavailable.** A topology report contains NV2, but an approved capability query reports a denied or unsupported operation. Report the two facts separately. Software policy or fabric/runtime configuration may constrain use; never bypass controls. Host-mediated data movement is a possible alternative, not a verified route.
6. **Distributed training planning.** Two jobs share a PCIe upstream connection, and step latency increased. Shared transfer resources are one hypothesis; communication frequency, host pressure, synchronization and model work differ. Compare fixed useful work and authorized telemetry before proposing placement review. Do not run NCCL tests, tune collectives or change production placement in this module.

## 12. Engineering workflow, trade-offs and common errors

Start with inventory and the intended workload. Confirm scope and permissions. Collect topology only if the entire visible topology is authorized. Match identities and time. Interpret each category using the installed legend. Check supported link state separately if approved. Identify the operation (host-to-device, device-to-host, peer transfer or synchronization); ask whether a valid completion-based measurement already exists. If it does not, classify the performance statement as a hypothesis. Escalate to the hardware or runtime owner for a later approved test plan. Changes to placement or configuration require a separate baseline, authorization, rollback plan, functional validation and regression check; this lesson performs none of those changes.

| Common error | Correct engineering response |
|---|---|
| NV2 means 2 GB/s | Bonded-link count/category, not measured rate |
| SYS always means slow | Path class, not universal performance ranking |
| Current generation lower than max means broken GPU | Check idle behavior and actual configuration; do not diagnose from one snapshot |
| GPU affinity equals process affinity | Compare locality hint with independently confirmed allowed IDs |
| Same CPU IDs guarantee local pages | Memory placement, migration and policies are separate |
| P2P status means application used direct path | Capability is not execution evidence |
| Matrix has six off-diagonal entries, so six independent links | Three unordered pairs for three devices; directional capabilities differ |
| No topology tool means no accelerator | Visibility unknown; use synthetic alternative |
| Peak bidirectional bandwidth predicts training speed | Verify direction, useful work, completion and overlap; do not infer |

Read-only collection has low intended operational impact but still exposes infrastructure details and can incur driver/CPU overhead. A simple local matrix is quick for planning, while robust production discovery requires supported APIs, versioned schemas, identity control and access governance. Optimizing communication can reduce idle time and infrastructure cost only if it improves verified useful throughput under comparable conditions. No cost reduction or performance target is established here.

## 13. Independent exercises

Attempt before reading the answers. All examples are synthetic; no live GPU or paid resources required.

1. Draw CPU→root complex→switch→GPU0 and GPU0→switch→GPU1. Explain the role of each component.
2. Interpret PIX, PHB, SYS, NV2 and X; explain why none gives application GB/s.
3. For a four-device symmetric matrix, count unordered distinct pairs and directional off-diagonal entries. Repeat for one device.
4. A GPU has hint IDs 0–7; a workload is allowed IDs 4–11. Calculate overlap count and percentage relative to each set. State two things the result cannot establish.
5. A fictional current link is Gen 3 x8 while maximum is Gen 4 x16. List three explanations and a safe next check. Do not predict transfer speed.
6. Independently hypothetical measured useful payload is 128 MiB delivered over 0.025 s. Calculate B, decimal GB/s and GiB/s. Explain why this cannot be assigned to NVLink from the matrix alone.
7. Modify both symmetric GPU0–GPU2 entries to N/A in a copy of Matrix A and GPU2's hint to None. Predict the helper's results. Then introduce an asymmetric category and verify rejection.
8. Write a five-line incident note: a GPU matrix shows NV2, a peer-read report is unavailable, and a training step is slow. Separate observation, unknowns, hypothesis, alternative and authorized next check.

### Answer guide

1. The root complex links host and PCIe hierarchy; the switch forwards transactions to the relevant port; endpoints are devices. Direct PCIe peer routing is conditional, not guaranteed by the drawing.
2. PIX: local PCIe switch/bridge path category; PHB: host bridge; SYS: cross-NUMA host interconnect; NV2: bonded pair of NVLinks in the applicable legend; X: self. Rate requires valid payload and completion-time evidence.
3. Four devices give 4×3/2=6 unordered pairs and 4×3=12 directional entries. One device gives zero of either. Entries are not cable counts.
4. Common IDs 4–7: four of eight in each set, 50%. This does not establish execution CPU, memory placement, available quota or actual latency.
5. Idle power management, physical/electrical lane allocation or platform negotiation/support are alternatives. Compare approved existing activity-state reports and vendor/owner documentation; no forced workload or setting change.
6. 128×1,048,576=134,217,728 B; /0.025=5,368,709,120 B/s=5.36870912 GB/s=5 GiB/s. The arithmetic is conditional on measured valid delivered payload and time; topology does not supply them.
7. Three distinct pairs, two known; GPU2 overlap and coverage null. A one-sided change violates the restricted symmetric schema and raises ValueError. Actual peer access and throughput stay null.
8. Example: OBSERVED in hypothetical scenario: report labels pair NV2. UNKNOWN: peer read and actual traffic/rate. HYPOTHESIS: communication may contribute to slow steps. ALTERNATIVE: input starvation or synchronization overhead. NEXT: owner-approved existing workload stage measurements and compatible capability evidence, without changing settings.

## 14. Mastery verification and downstream transition

Pass this lesson only when you can independently explain both topology paths, identify the difference between capability and achieved transfer, interpret matrix categories and affinities, calculate pair counts and CPU-set intersection, and label missing telemetry correctly. Submit a sanitized diagram, report legend, identity/scope record, calculation worksheet and two competing diagnostic hypotheses. Live practical is conditional on authorized compatible hardware; offline mastery is permitted, while live tool operation remains pending until separately demonstrated. A claim of real throughput from a label, unauthorized global inventory, or changing hardware configuration is a critical failure: revise the evidence and repeat the safe route. No learner mastery is implied by reading this file.

Next: `32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md` compares vendor-specific tools and measurement definitions; `33-gpu-driver-runtime-compatibility-and-device-visibility.md` addresses runtime and exposure diagnosis. Reuse topology evidence in the module's GPU training/inference investigations and compatibility lab. Detailed collectives, NCCL, CUDA programming, placement optimization, distributed training and accelerator-cluster engineering remain later topics.
