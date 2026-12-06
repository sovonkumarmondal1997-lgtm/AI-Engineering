# 23 — numactl, lstopo, and NUMA Locality Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC06-System-Call-Tracing-Profiling-and-NUMA/`  
**Study sequence:** Original lesson 23; scheduled file 26 of 66.  
**Level:** Beginner to advanced foundational Linux performance engineering.

## 1. Purpose, prerequisites and learning outcomes

A training pipeline runs on a server with several CPU packages. Adding preprocessing workers does not improve the rate at which batches reach the accelerator. The CPUs and memory are not necessarily equally close to one another, and the application may be restricted to only some of the advertised resources. Before proposing placement tuning, establish the topology, the allowed resources, the current policy and the workload's evidence of actual demand. This lesson teaches those distinctions; it does not tune a production host.

Reuse Stage 0 memory hierarchy, memory management, CPU architecture, motherboard and virtualization lessons. Reuse Module 01 shell and exit-status skills, Module 02 permissions and resource limits, and Module 03 field selection. The relevant existing lessons are:

| Lesson | Knowledge reused |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Scope, units, comparable measurements |
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | CPU/core/socket distinctions and effective availability |
| [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | Own-process status and memory accounting |
| [13 — mpstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | CPU activity versus placement |
| [17 — Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Device discovery versus readiness |
| [21 — Timing](21-time-real-user-system-and-repeatable-measurements.md) | Equivalent workloads and verified outputs |
| [22 — perf stat](22-perf-stat-and-hardware-counter-awareness.md) | Counter scope and availability |

Before starting, explain what a logical CPU and a socket are, why a page of virtual memory may not yet have physical backing, and why a VM's CPU count may differ from the physical host. If any answer is unclear, revisit the corresponding prerequisite.

By completion you should independently draw UMA and NUMA models, interpret the `numactl` inventory and current-policy reports, read hwloc logical and OS indices, reconcile topology with allowed CPU and memory lists, explain first-touch allocation with its exceptions, calculate illustrative capacity and placement quantities, and formulate a locality hypothesis without turning a topology hint into a measured performance claim. All executable work is read-only. No binding, page migration, huge-page adjustment, allocation stress, privilege escalation or host configuration changes are permitted. Detailed affinity tuning, NUMA benchmarks and accelerator performance tuning belong to later specialized work.

## 2. From UMA to NUMA

Uniform memory access (UMA) describes a hardware abstraction in which processors have broadly uniform access to shared main memory. This does not mean every load takes the same time: cache hits, cache coherence, memory-bank activity and queueing still change observed latency. Non-uniform memory access (NUMA) describes a topology where access characteristics can depend on the location of the requesting processor and the memory serving its request.

Modern multi-socket systems commonly have memory controllers near groups of cores. A core may access memory attached to its own group or reach memory near another group through an interconnect. The latter can consume additional interconnect and controller resources. Cache-coherent NUMA systems allow cores to share an address space while hardware maintains coherence. Coherence does not make access costs uniform. A remote cache hit, remote DRAM access, cache-line transfer and local DRAM access are different transactions.

```text
ILLUSTRATIVE — simplified UMA
CPU A ----+
          +---- shared memory controller ---- RAM
CPU B ----+

ILLUSTRATIVE — roadmap two-node NUMA model
       Node A                                  Node B
  CPU group A -- controller A -- RAM A   RAM B -- controller B -- CPU group B
          |                         coherent interconnect              |
          +-------------------------------+-----------------------------+

  CPU group A -> RAM A : local memory access
  CPU group A -> RAM B : remote memory access (conceptual path via fabric)
```

A Linux NUMA node is an OS representation of locality, not a synonym for socket. Firmware can describe multiple nodes per package; memory-only nodes may exist, and CPU-only nodes are possible. Memory tiers, heterogeneous memory and device locality can make the real graph more complex. Node IDs need not be contiguous. Conversely, a guest may expose only one node even when the physical machine has several. A node with no CPUs is not necessarily faulty. Memory capacity, memory bandwidth, memory latency and the number of executable CPU contexts are separate properties.

| Term | Meaning | Not equivalent to |
|---|---|---|
| CPU package/socket | Physical or presented processor package | Exactly one NUMA node |
| Logical CPU / PU | OS scheduling context / hwloc processing unit | Independent full physical core |
| NUMA node | OS memory-locality domain | Container or process |
| Memory controller | Hardware that services memory traffic | Linux scheduler |
| Interconnect | Communication path between components | A measured fixed latency |
| Local memory | Memory associated with the requester's locality domain | All pages allocated by a local process |
| Remote memory | Memory associated with another locality domain | A failed access |
| Memory-only node | A presented memory domain with no attached CPUs | A missing processor |

## 3. How Linux exposes topology and placement

The platform describes processors, memory ranges, distances and possibly device locality through firmware and architecture-specific mechanisms. Linux turns these descriptions into CPU and memory node representations. Its scheduler selects eligible CPUs for runnable threads. Its memory allocator selects physical pages subject to allocation policy, availability and administrative constraints. These decisions occur at different times; a thread can migrate after a page is allocated.

```text
Platform / guest topology
          |
          v
Linux topology + scheduler + page allocator
  |                 |                |
  |                 |                +--> page placement (actual allocation)
  |                 +--> eligible CPUs and scheduled CPU
  +--> sysfs nodes, CPU lists, relative distances
          |
          +--> lscpu / numactl / hwloc topology view

Administrative allowed sets --> constrain CPU and memory choices
Task/VMA memory policy      --> guide allocations within permitted scope
```

An application can reserve virtual address space without immediately obtaining all physical pages. When an anonymous private page is first written, a fault commonly allocates physical memory. Under ordinary local-allocation policy the allocating thread's current CPU node is preferred when feasible. This is the first-touch intuition, not an unconditional rule. An initial read of an untouched anonymous mapping may use a shared zero page; existing shared/file-backed pages may already have placement; allocation fallback, memory policy, cpuset constraints, huge pages, pre-population, allocator reuse and automatic balancing can all change outcomes. Some mappings have region-specific policies. A later thread accessing the same data does not automatically move it to that thread's node.

Example (ILLUSTRATIVE): an initializer on node 0 writes all pages of an array. Workers subsequently execute on node 1. If the pages remain on node 0, cache misses requiring those pages can involve remote memory. But not every access goes to DRAM; cache reuse, shared memory, later migration and allocation policy matter. The initializer's CPU is not proof of current page placement.

Keep four questions separate:

1. Which CPUs and nodes are presented by the OS?
2. Which CPUs and memory nodes may this thread use, under its current affinity and administrative restrictions?
3. Which allocation policy applies to the selected task or mapping, and where are the pages actually resident?
4. Which CPUs access those pages, how often, and what is the measured impact on correct workload progress?

A topology listing answers primarily question 1. Allowed lists help answer question 2. Policy inspection answers only part of question 3. Actual access patterns require appropriately scoped workload evidence. Do not conflate page residency with access counts.

## 4. `numactl`: topology and policy inspection

`numactl` is a Linux utility that can inspect NUMA topology and current memory policy and can also launch programs with placement policies. Only the inspection forms are used here. The local manual (`man numactl`) and installed version determine exact support. The following are read-only commands for an admitted environment; the guarded script in section 9 adds timeouts and status recording.

| Command | Purpose | Interpretation boundary |
|---|---|---|
| `numactl --hardware` | Display available node inventory, CPUs, memory and distance table | Presented topology; not necessarily permitted or physically installed resources |
| `numactl --show` | Display policy and binding information for the invoking numactl process | Inherited/current process context, not policy of arbitrary running service or all its mappings |
| `numactl --version` | Identify package version where supported | Availability varies; failure is not evidence of no NUMA |
| `lscpu -e=CPU,NODE,SOCKET,CORE,ONLINE` | Explicit CPU-to-node columns | Unknown and offline fields must remain distinct |
| `grep -E '^(Cpus_allowed_list|Mems_allowed_list):' /proc/$$/status` | Read the current Bash process's allowed lists | Only that task; other threads may differ |

Illustrative report (not copied from a live utility):

```text
available: 2 nodes (0-1)
node 0 cpus: 0 1 2 3
node 0 size: 32768 MB
node 0 free: 12000 MB
node 1 cpus: 4 5 6 7
node 1 size: 32768 MB
node 1 free: 20000 MB
node distances:
node   0   1
  0:  10  20
  1:  20  10
```

`available` names nodes discovered by the utility. `cpus` lists processor identifiers, not a worker entitlement. `size` and `free` are reported node memory quantities; consult the installed format and unit convention before conversion. Do not equate free node memory with allocatable memory for a process: reclaim, reserves, memory policy, cgroup charges and shared allocations matter. The distance table represents relative locality; the numbers are dimensionless topology values, not timing measurements. In this illustration local is 10, remote is 20. The ratio 20/10 is 2 in the distance metric. It does NOT establish that actual latency is twice as high or that throughput is half. Do not assume symmetry, identical local diagonals across all APIs, or dense node numbering for other systems. Match table row/column labels before comparing entries. An unknown row is not a row of zeros.

`--show` commonly reports `policy`, `preferred node`, `physcpubind`, `cpubind`, `nodebind`, and `membind` (field names and values depend on release). Read each using the installed manual: physical CPU IDs identify OS processors, CPU-node binding describes associated node sets, and memory-related output describes allocation eligibility or policy. A list of memory nodes is not a page-residency distribution. A failed policy syscall or incomplete report may occur in restricted containers even when hardware inventory succeeds. Inspect errors and exit status; never escalate to bypass them. The process that runs `numactl --show` is not your deployed workload; inheritance may make it relevant to a shell-launched workload but not sufficient to characterize all application threads and mappings.

### 4.1 Policy and binding awareness (conceptual only)

| Concept | Effect / trade-off |
|---|---|
| Default / local allocation | Ordinarily starts near the CPU making an allocation; fallback can occur |
| Preferred node (`--preferred`) | Prefer a node, permit fallback; locality not guaranteed |
| Multiple preferred nodes (version dependent) | Prefer a set with fallback, subject to eligible memory |
| Memory binding (`--membind`) | Constrains allocation to specified permitted nodes; pressure can cause allocation failure |
| Interleave (`--interleave`) | Spread allocation across selected nodes by kernel policy; may distribute bandwidth demand but increase remote accesses |
| CPU-node binding (`--cpunodebind`) | Limit execution to CPUs associated with selected nodes; does not itself relocate existing pages |
| Physical CPU binding (`--physcpubind`) | Specify OS CPU identifiers; must respect allowed CPU resources |
| Automatic NUMA balancing | Kernel may use sampling faults and migration to improve placement on supported systems; incurs work and is policy-dependent |

These names are not executable instructions for this lesson. Never run a policy-setting command, change cpuset configuration, call memory-migration utilities or alter automatic balancing. A configuration proposal needs a verified requirement, owner approval, a baseline, reversible staged change, resource headroom, functional checks and a rollback plan. A restrictive policy can worsen latency, memory pressure or scheduler balance. Removing an apparently remote path can create a new bottleneck.

## 5. `lstopo`, hwloc and topology reading

Portable Hardware Locality (hwloc) provides a topology model of processors, caches, memory domains and (where discovered) I/O devices. `lstopo` displays the model, rather than measuring workload traffic. Use console format on a headless VM: `lstopo --of console`. Some distributions provide `lstopo-no-graphics --of console`. Inspect the installed version with its version option. Do not start a graphical display or export a host XML inventory for this exercise. Avoid imported/synthetic input options for live observations, and do not use options that deliberately expand beyond authorized visibility.

```text
ILLUSTRATIVE — simplified hwloc-style tree, not exact output
Machine
  Package L#0
    NUMANode L#0 (P#0)
    L3 cache
      Core L#0
        PU L#0 (P#0)
        PU L#1 (P#4)
  Package L#1
    NUMANode L#1 (P#2)
    L3 cache
      Core L#1
        PU L#2 (P#2)
        PU L#3 (P#6)
```

The logical index (`L#`) is assigned by hwloc within its topology/object type; it is not automatically the Linux CPU number. `P#` is the physical/OS index where available, not necessarily a literal socket label or a globally unique hardware serial. In the illustration PU L#1 has OS CPU number 4, and NUMANode L#1 has OS node ID 2. The indentation is simplified: real hwloc memory nodes are memory children of locality objects and the hierarchy can differ by version, hardware and discovery scope. Cache objects describe sharing, not measured cache misses. I/O objects such as PCI devices may be associated with topology objects; their presence is not proof of operational runtime or access. GPU host-side locality is distinct from GPU memory and GPU-to-GPU fabric topology.

When comparing hwloc and `lscpu`, use OS IDs and common scope; logical indices can be renumbered when filtering or rebuilding a topology. Treat allowed versus discovered sets separately. Some versions omit disallowed objects by default; some flags show them. Do not assume that a full tree represents a workload's exact affinity, memory policy or physical-host layout.

## 6. Read-only Linux cross-checks

Sysfs exposes node metadata under `/sys/devices/system/node/`. It may be masked or absent in a container. Read only the selected attributes below; never write to a sysfs attribute.

| Path | Meaning | Limitations |
|---|---|---|
| `online` | Online node ID list | Not physical host inventory |
| `possible` | Node IDs possible within the kernel's representation | May include unavailable nodes |
| `node0/cpulist` | CPU list associated with example node 0 | Could be empty for memory-only node; replace ID with verified node |
| `node0/distance` | Relative distances to online nodes, in kernel node order | Map against matching online list; no latency units; topology may change |
| `node0/meminfo` | Node-level memory statistics | Not process-level allocations or cgroup memory entitlement |
| `/proc/PID/status` | Allowed CPU and memory lists for selected task | Use own process only; per-thread scope; may change |
| `/proc/PID/numa_maps` | Mapping policy and allocated-page distribution | Sensitive addresses and mapped paths; not access frequency or complete hardware traffic |

For learning, use only a known owned shell. `$$` is the shell's PID; in Bash subshells it can refer to the parent, so the script uses `BASHPID`. `/proc/self` resolves to the process accessing the path, which may be an external command rather than the shell. Do not dump another user's maps, command line, environment or topology. `numa_maps` is conceptual here; if authorized later, inspect selected fields locally and redact addresses and pathnames. A mapping row may include `N0=...`, `N1=...`, `kernelpagesize_kB=...`. Node counts describe mapped pages represented by that row; units and page-size field depend on mapping and kernel. Do not sum rows as unique physical memory: shared mappings and huge-page reporting complicate totals. A missing N1 field is not evidence of zero remote memory accesses. No map collection is needed to pass this lesson.

## 7. Worked quantitative examples

All examples in this section are SIMULATED/CALCULATED, not live measurements.

### 7.1 CPU eligibility and memory capacity

Node 0 has CPU IDs 0–3 and node 1 has IDs 4–7. The selected task allows CPUs 2–5 and memory nodes 0–1. Intersect the sets: node 0 contributes {2,3}, node 1 contributes {4,5}. Four eligible logical CPUs out of eight discovered = 4/8 × 100 = 50%. This is the fraction of exposed CPU identifiers eligible, not measured CPU utilization or guaranteed entitlement. A quota may be lower. Memory nodes {0,1} only specify eligibility; no memory amount is guaranteed. If both nodes report 32 GiB installed in the presented topology, their total is 64 GiB, not automatically the application's allocation limit. A 12 GiB memory limit would be a separate constraint and must be verified at the appropriate cgroup and ancestor scope.

### 7.2 Original distance example

| Requester node → target memory | 0 | 1 |
|---|---:|---:|
| 0 | 10 | 20 |
| 1 | 20 | 10 |

Local distance 10; remote distance 20. Remote/local relative distance = 20 ÷ 10 = 2. No conversion to ns is defined by these numbers. Do not claim remote latency = 20 ns, local latency = 10 ns or a 100% slowdown. A single-node report `0: 10` describes only a local relative entry for that scope.

### 7.3 Page residency is not traffic

Assume a single mapping with verified ordinary 4 KiB pages, with 3,072 pages on node 0 and 1,024 on node 1. Assume these are disjoint page counts for the teaching calculation. Total = 4,096 pages × 4 KiB = 16,384 KiB = 16 MiB. Node 0 = 12 MiB, node 1 = 4 MiB. If a thread is executing on node 0 throughout the hypothetical observation, 25% of the mapping's counted pages reside on the other node. That is a residency fraction, not 25% remote loads. If a hot loop accesses only the 4 MiB on node 1, the access distribution may be very different. If a thread migrates, the interpretation of local versus remote also changes. Do not apply this conversion to unknown page sizes.

### 7.4 Independent latency illustration (not derived from topology)

Assume a separate hypothetical experiment measures 80 ns local and 120 ns remote latency for matched accesses. If 75% of accesses are local and 25% remote, a simple arithmetic mixture is 0.75 × 80 + 0.25 × 120 = 90 ns. This assumes a simple mean of comparable samples and ignores cache, overlap, queueing and bandwidth. The access fraction is a separately assumed input, not the residency fraction in section 7.3. The 120/80 = 1.5 latency ratio differs from the relative distance ratio 2. Actual latency must be measured separately. The laboratory does not run a latency benchmark.

### 7.5 Workload-level evidence

Equivalent correct data preparation runs process 600 records. Baseline takes 12 s (50 records/s); candidate takes 10 s (60 records/s). Elapsed reduction = (12−10)/12 × 100 = 16.67%; throughput gain = (60−50)/50 × 100 = 20%. These simulated numbers do not establish that locality caused the improvement. An actual experiment must control inputs, software, batch size, workers, cache/warm-up, memory limits and other resource changes; record repeated results and correctness. A placement proposal needs meaningful improvement at acceptable cost, not merely a changed distance table.

## 8. Laboratory admission and safety

Use a disposable authorized Linux VM with a normal user and a trusted PATH. Confirm read-only inventory is authorized, including CPU topology and node IDs. Do not collect in a shared/production environment without approval. Stop if scope is unclear or output contains private identifiers. Do not retry a denied or timed-out query, add sudo, or bypass restrictions. The script records an affected query as incomplete and may continue with other independent admitted read-only checks. `numactl` and hwloc are optional packages; installation is not required. No command should bind CPUs, set memory policy, migrate pages, trigger NUMA faults deliberately, alter huge pages or write to `/proc` or `/sys`. The only resource costs intended are bounded metadata reads and short tool invocations. On very large systems or sensitive environments skip broad topology output and use the offline exercise. A five-second timeout plus a one-second termination grace applies to utility invocations. This is not a sandbox and cannot guarantee immediate interruption of uninterruptible kernel operations. The 64-node cap bounds fallback iteration, not all output size from a topology utility. Run only in the stated small private lab. Review output locally; share redacted node/CPU mapping only, not serial numbers, names, PCI identities, paths or host-specific exports.

## 9. Guided practical — read-only topology inspection

Save the following script in a private lab directory as `numa-readonly.sh`. Run `bash -n numa-readonly.sh` to check syntax, then `bash numa-readonly.sh --admitted` only after admission. Use a fresh Bash invocation. Status 2 means admission refused; 3 means incomplete collection; 0 means the requested script queries returned successfully, not that topology is complete or hardware is healthy. An absent optional tool produces a partial report, not a failed machine. The script performs no allocations intended to test memory locality and creates no fixture files.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
if [[ $# -ne 1 || ${1-} != --admitted || $EUID -eq 0 ]]; then
    printf 'REFUSED: normal user and explicit lab admission required\n' >&2
    exit 2
fi
for c in timeout date grep; do
    command -v "$c" >/dev/null 2>&1 || { printf 'BLOCKED: %s missing\n' "$c"; exit 3; }
done
partial=0
query() {
    printf '\nQUERY:'; printf ' %q' "$@"; printf '\n'
    local rc=0
    timeout -k 1s 5s "$@" || rc=$?
    printf 'QUERY_STATUS=%s\n' "$rc"
    if (( rc != 0 )); then partial=1; fi
}
missing() { printf 'UNAVAILABLE: %s\n' "$1"; partial=1; }
attr() {
    local file=$1 value
    if [[ -r $file ]] && IFS= read -r value < "$file"; then
        printf '%s=%s\n' "${file##*/}" "${value:-EMPTY}"
    else
        missing "$file"
    fi
}
printf 'START_UTC='; date -u +%FT%TZ || exit 3
pid=$BASHPID
if command -v lscpu >/dev/null 2>&1; then
    query lscpu --version
    query lscpu -e=CPU,NODE,SOCKET,CORE,ONLINE
else missing lscpu; fi
if command -v numactl >/dev/null 2>&1; then
    query numactl --version
    query numactl --hardware
    query numactl --show
else missing numactl; fi
if command -v lstopo >/dev/null 2>&1; then
    query lstopo --version
    query lstopo --of console
elif command -v lstopo-no-graphics >/dev/null 2>&1; then
    query lstopo-no-graphics --version
    query lstopo-no-graphics --of console
else missing 'lstopo/lstopo-no-graphics'; fi
printf '\nOWN_TASK_STATUS\n'
query grep -E '^(Cpus_allowed_list|Mems_allowed_list):' "/proc/$pid/status"
root=/sys/devices/system/node
printf '\nNODE_METADATA\n'
attr "$root/online"
attr "$root/possible"
shopt -s nullglob
nodes=("$root"/node[0-9]*)
if (( ${#nodes[@]} == 0 )); then missing 'node directories'; fi
if (( ${#nodes[@]} > 64 )); then
    missing 'node iteration skipped: more than 64 entries'
else
    for n in "${nodes[@]}"; do
        [[ -d $n && ${n##*/} =~ ^node[0-9]+$ ]] || { missing 'unexpected node entry'; continue; }
        printf 'NODE=%s\n' "${n##*/}"
        attr "$n/cpulist"
        attr "$n/distance"
    done
fi
printf 'END_UTC='; date -u +%FT%TZ || exit 3
if (( partial )); then printf 'RESULT=PARTIAL\n'; exit 3; fi
printf 'RESULT=COLLECTED_REVIEW_REQUIRED\n'
```

Read `QUERY_STATUS` for each command. A successful grep can match just one of the two requested lines; manually verify both are present, and mark the absent field unknown. `EMPTY` in a readable cpulist may be a memory-only node; do not convert unavailable to empty. The sysfs glob may include entries outside the online set, so compare IDs with the online list before building a distance matrix. If metadata changes mid-collection or lists disagree, repeat once only under the same admission conditions, or report unresolved. The script intentionally does not automate physical topology reconstruction. Timeouts cover external utility calls, not each individual sysfs read. Start/end are wall-clock timestamps for provenance, not latency measurements. No file output is retained by default. Record the final exit code immediately (`rc=$?; printf '%s\n' "$rc"`).

Expected interpretation: if two nodes exist, map CPUs by node and compare eligible IDs. If a single node appears, draw only the one observed node and label physical topology unknown. If no node is visible, use the illustrative diagram in section 2; do not claim UMA. If `--show` fails, policy is unavailable, even if the node inventory succeeded. Never infer page residency from the report. Avoid comparing lists obtained in different guests or at different times as if they were identical.

## 10. Offline practical — validate locality reasoning

Use this alternative if either utility is unavailable. Python 3 is optional for the analytical check only; the required reasoning can be done manually from the tables. Save as `numa-fixture.py` in your private lab. The fixed fixture has no host reads or policy changes. It verifies set intersection, the roadmap distance ratio and independently assumed page counts, not hardware behavior. CPU sets are small, nonnegative integer identifiers, with deliberate rejection of duplicates and overlapping node membership in this teaching model. Real topology may need a richer parser.

```python
from fractions import Fraction


def analyze(nodes, allowed_cpus, allowed_nodes, distances, pages, page_kib):
    def checked_ids(values):
        if not isinstance(values, (list, tuple)):
            raise ValueError('expected ID sequence')
        if len(values) > 64 or any(type(x) is not int or x < 0 for x in values):
            raise ValueError('invalid IDs')
        if len(set(values)) != len(values):
            raise ValueError('duplicate IDs')
        return set(values)

    if not isinstance(nodes, dict) or not 1 <= len(nodes) <= 64:
        raise ValueError('invalid nodes')
    ids = checked_ids(list(nodes))
    seen = set()
    per_node = {}
    for node, cpus in nodes.items():
        members = checked_ids(cpus)
        if seen & members:
            raise ValueError('overlapping CPU membership')
        seen |= members
        per_node[node] = members
    eligible = checked_ids(allowed_cpus)
    memory = checked_ids(allowed_nodes)
    if not eligible <= seen or not memory <= ids:
        raise ValueError('allowed IDs outside fixture topology')
    if not isinstance(distances, dict) or checked_ids(list(distances)) != ids:
        raise ValueError('distance row mismatch')
    for row in distances.values():
        if not isinstance(row, dict) or checked_ids(list(row)) != ids:
            raise ValueError('distance column mismatch')
        if any(type(v) is not int or v <= 0 for v in row.values()):
            raise ValueError('invalid distance')
    if not isinstance(pages, dict) or checked_ids(list(pages)) != ids:
        raise ValueError('page scope mismatch')
    if any(type(v) is not int or v < 0 for v in pages.values()):
        raise ValueError('invalid page counts')
    if type(page_kib) is not int or page_kib <= 0:
        raise ValueError('invalid page size')
    total = sum(pages.values())
    return {
        'eligible_by_node': {n: sorted(c & eligible) for n, c in per_node.items()},
        'eligible_fraction': Fraction(len(eligible), len(seen)) if seen else None,
        'memory_nodes': sorted(memory),
        'mapping_kib': total * page_kib,
        'residency_fractions': {n: Fraction(p, total) if total else None
                                for n, p in pages.items()},
        'distance_ratios': {(a, b): Fraction(row[b], row[a])
                            for a, row in distances.items() for b in ids},
    }


if __name__ == '__main__':
    result = analyze({0: [0, 1, 2, 3], 1: [4, 5, 6, 7]},
                     [2, 3, 4, 5], [0, 1],
                     {0: {0: 10, 1: 20}, 1: {0: 20, 1: 10}},
                     {0: 3072, 1: 1024}, 4)
    for key, value in result.items():
        print(f'SIMULATED {key}: {value}')
    print('MEASURED_LATENCY=UNKNOWN; REMOTE_ACCESS_FRACTION=UNKNOWN')
```

Run `python3 numa-fixture.py`. Expected: node 0 eligible [2,3], node 1 [4,5]; eligible fraction 1/2; memory nodes [0,1]; mapping 16,384 KiB; residency fractions 3/4 and 1/4; local distance ratios 1 and cross-node ratios 2. `None` in the calculator means no valid denominator, not zero. The function permits a memory-only node (empty CPU list) and sparse node IDs. It accepts an empty allowed list as an analytical set, not as proof that a Linux runnable task can have no allowed CPUs. Distances and page counts must share the explicit fixture scope; rejection does not imply a real machine is broken. Real policies and mapping details remain unknown.

## 11. Six diagnostic case studies

All cases are SIMULATED. Each describes a candidate investigation, not an instruction to change placement.

| Case | Evidence / candidate hypothesis | Competing explanation / next evidence |
|---|---|---|
| Serial preprocessing | Initializer runs on node 0; workers later seen on node 1; batch rate falls. Remote access is possible. | Serial parsing or a CPU quota could dominate. Verify worker CPU activity, allowed sets, workload progress and authorized placement evidence. |
| Memory-only node | Node 2 has memory but an empty CPU list. | This may be an exposed memory tier rather than failed hardware. Verify platform docs and node eligibility; do not attach invented cores. |
| Virtual single-node topology | Guest shows node 0 only; slow memory-related workload. | Host may have other domains, or cache/bandwidth limits may dominate. Record guest scope, ask provider for approved topology context, measure equivalent useful work. |
| Restricted container | Eight CPUs visible; allowed CPU list 2–5, memory list 0. | Four eligible CPUs does not establish four CPU equivalents; quota may restrict further. Map correct cgroup next; do not change limits or assume local-only access. |
| Accelerator feeder | PCI topology suggests accelerator near one CPU package; data loader reports slow batches. | Storage I/O, decoding, transfer queues, synchronization or accelerator runtime may dominate. Verify driver/runtime, application progress and aligned host/accelerator measurements later. |
| Interleaving proposal | Memory traffic appears concentrated near one node; team proposes interleave. | Working set/cache behavior, memory bandwidth and shared tenants may differ. Need repeated controlled tests, functional correctness and rollback before any authorized placement experiment. |

A hypothesis of remote memory contention is not established by a high cache-miss count, low IPC, elevated CPU use or a topology distance. Those indicators can be caused by many mechanisms. Use triangulation rather than treating any one tool as an oracle.

## 12. Evidence and engineering workflow

1. Define a specific symptom: e.g., records/s falls for the same dataset and valid outputs. Record timestamps, worker count, software configuration and resource scope. Establish the baseline with Lesson 21 methodology.
2. Collect permitted topology once. Record each command, version if available, exit status, timezone and missing fields. Label data OBSERVED only if actually collected; label example rows SIMULATED or ILLUSTRATIVE. Calculations from known inputs are CALCULATED; hypothesized causes are HYPOTHESIS. Record a failure as BLOCKED or UNKNOWN, not zero.
3. Draw the CPU/node mapping and allowed-set intersections. Mark each object source. Distinguish topology, policy, residency and traffic. Record partial visibility and differences between OS and hwloc indexes. Preserve provenance, not private identifiers.
4. Cross-check actual workload progress with CPU activity (Lesson 13), timing (21), scoped hardware counters (22 where supported) and relevant storage or memory observations. A topology is relatively static, whereas CPU placement and page residency can change. Align measurements by workload phase, not merely by clock time.
5. Investigate alternative causes: CPU quota, serialization, memory pressure, I/O and cache behavior, accelerator readiness. Verify effective constraints in Lesson 24. If information is missing, report the exact blocked measurement.
6. Present an evidence-based proposal only if needed. Owner approval, capacity/risk review, reversible test environment, known-good configuration, recovery plan, repeatable workload and correctness checks precede any future modification. After an approved change, compare latency, throughput, memory pressure, errors and cost per correct work unit; roll back if regression or adverse effect occurs. No such change is performed here.

Example evidence record (template, not actual data):

| Field | Entry |
|---|---|
| Environment / authorization | Private disposable VM, confirmed |
| Tool/version, exact command | Fill from local execution |
| Start/end UTC and exit status | Fill; metadata timestamps not a benchmark |
| Exposed nodes and CPU list | Fill or unavailable |
| Own task allowed CPUs / memory nodes | Fill or unavailable |
| Current policy | Fill or unavailable; only collector scope |
| Node distances | Label rows/columns and relative units |
| Placement/access evidence | Unknown unless independently collected |
| Workload and comparable baseline | Fill or not measured |
| Competing explanations | At least two |
| Recovery and scope | No changes made; redact before sharing |

NUMA-aware host planning can reduce expensive data movement when evidence supports it. Data loaders, memory-intensive ETL, vector search and accelerator host staging may benefit from good locality; extra workers, strict pinning or interleave can also create imbalance or capacity constraints. Monitor cost per correct result rather than hardware metrics in isolation. Inventory overhead is usually modest but unmeasured here; repeated full scans and detailed topology exports cost time and may disclose infrastructure details. Advanced binding, policy tuning, bandwidth/latency benchmarks and cross-device affinity are deferred. Neither hardware purchase nor tuning is justified by relative distance alone.

## 13. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| One socket always equals one node | Verify topology; nodes can be memory-only, subdivided or virtual |
| Distance 20 means 20 ns | Distance is a relative topology hint |
| One visible node proves UMA host | Report only the exposed guest/container view |
| All listed CPUs are usable | Intersect with task affinity and verify quota separately |
| `membind` output proves memory residence | Policy/eligibility differs from allocation |
| First touch always fixes placement permanently | Consider allocator fallback, mapping type and migration |
| `L#4` means Linux CPU 4 | Map logical hwloc index to OS identifier |
| 25% remote pages means 25% remote accesses | Residency is not access frequency |
| Low IPC proves NUMA problem | Test competing hypotheses and measure correct workload progress |
| Bind everything to one node for speed | Do not change policy without verified requirements and recovery |
| No utility output means zero nodes | Missing and denied queries are unknown, not zero |

## 14. Independent exercises and answer guide

Try without AI before reading the guide. Use only the provided fixtures or admitted read-only inspection. Do not generate large allocations or intentionally stress memory.

1. Draw UMA and two-node NUMA. Mark CPU A → RAM A and CPU A → RAM B. Explain why cache hits complicate the distinction.
2. With sparse IDs, node 0 has CPUs 0,2,4,6; node 2 has 1,3,5,7. The task permits 2,3,6. Compute eligible CPUs per node and fraction of all exposed CPUs.
3. Interpret a distance matrix with row/column IDs 0,2: rows [10,30] and [20,10]. Calculate each directional relative distance ratio. Explain why asymmetry is not a measured latency.
4. A mapping has 2,048 verified 4 KiB pages on node 0 and 512 on node 2. Compute total MiB and node 2 residency fraction. Can you calculate remote traffic from this?
5. Explain the likely first-touch effect if initialization occurs on node 0 and a worker runs on node 2; give three exceptions or alternative mechanisms.
6. A topology lists `PU L#1 (P#7)` and `NUMANode L#1 (P#2)`. Which identifiers should you compare with Linux CPU and node lists? Can a logical index survive topology filtering unchanged?
7. A VM reports `numactl --hardware` success, `--show` permission denied and `lstopo` absent. Write a truthful three-line evidence summary, then identify what remains unknown.
8. A correct workload processes 1,000 records in 25 s before a hypothetical change and 20 s after. Calculate both rates, elapsed reduction and throughput gain. Provide two competing hypotheses, an approval/rollback requirement and the additional evidence needed before attributing the change to NUMA locality.

### Answer guide

1. UMA shares the main-memory access abstraction; NUMA exposes locality groups. Local/remote paths are conceptual; caches may satisfy accesses before DRAM and coherence can transfer lines across nodes.
2. Node 0: {2,6}; node 2: {3}; 3/8 = 37.5% eligible exposed IDs, not a CPU entitlement or execution percentage.
3. 0→2 ratio 30/10 = 3; 2→0 ratio 20/10 = 2. These are relative directional distances; no measured ns or throughput ratio follows.
4. 2,560 × 4 KiB = 10,240 KiB = 10 MiB; node 2 fraction 512/2,560 = 20%. No traffic fraction follows without accesses and requester placement.
5. The initializer may allocate private anonymous pages near node 0; worker accesses may be remote if pages remain there. Exceptions include existing shared/file-backed pages, constrained/fallback allocation, policy, automatic migration, cache hits or a shared zero page.
6. Compare OS CPU 7 and OS node 2 (different ID spaces). Logical indices are topology-local and can change.
7. Inventory OBSERVED within the VM; current policy BLOCKED/unknown; hwloc BLOCKED/unavailable. Actual physical host, application-specific policy, placement and latency remain unknown.
8. 40 and 50 records/s; (25−20)/25 = 20% time reduction; (50−40)/40 = 25% throughput increase. Alternative causes include cache warm-up or different quota/worker distribution. Require comparable correct workloads and independently verified placement/access and restrictions, approval and rollback before a change.

## 15. Mastery verification and downstream dependencies

Pass only when you can independently draw and label an observed or illustrative topology, reconcile the allowed CPU list and node list without inventing unavailable data, explain the distinction between current policy and physical placement, reproduce the distance and page-residency calculations, and present at least two alternative explanations for a locality symptom. For the practical, submit commands, statuses, redacted topology, evidence classification and a no-change statement. If both tools are unavailable, complete the fallback and mark live utility competence pending; do not represent simulated practice as execution. A correct explanation must explicitly reject interpreting relative distances as latency, and must not recommend arbitrary placement changes. Revisit prerequisites when an explanation fails. This lesson's completion does not certify hardware health, production tuning or learner mastery by itself.

Next scheduled file: `../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md` (Lesson 24, scheduled 27/66) will investigate effective resource constraints. Lesson 25 covers pressure; Lesson 31 covers accelerator topology; Lessons 34 and 42 reuse locality evidence for bottleneck and training diagnosis. Do not preempt those lessons with configuration changes.
