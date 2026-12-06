# 24 — cgroup Resource Limits, CPU, Memory, and OOM Events

**Discipline:** 01-Computer Fundamentals  
**Stage:** 02-Linux_Fundamentals  
**Module:** 05-Linux-Performance-Monitoring-and-Troubleshooting  
**Subcategory:** SC07-Resource-Limits-and-Pressure-Monitoring  
**Sequence:** 27/66 (original lesson number 24)

## 1. Purpose, prerequisites and learning outcomes

A training container can run slowly on an apparently idle machine. An inference worker can be killed while the system still reports available RAM. These observations are not contradictory: the workload can be subject to a resource budget smaller than the visible machine. This lesson teaches how to establish that budget and distinguish resource consumption, enforcement events and application failures.

Review the preceding system administration module's cgroup and resource-limit concepts (membership, controllers, hierarchy, per-process limits). This lesson does not repeat controller configuration, service setup or container orchestration. It uses them to investigate performance safely.

| Prerequisite | Knowledge to reuse |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Counters, gauges, time windows and evidence classes |
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | Visible versus eligible CPUs, affinity |
| [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | Process status and scope |
| [10 — Memory](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | Anonymous pages, cache, swap and reclaim |
| [11 — vmstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | Interval activity, runnable tasks and memory observations |
| [19 — Descriptor limits](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | Soft/hard process limits |
| [23 — NUMA locality](../SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md) | Allowed CPU IDs and memory nodes |

After studying and completing the exercises, you should be able to explain cgroup v1/v2 distinctions; map your own process to a verified v2 directory; read CPU and memory interfaces; calculate quota equivalents and event deltas; distinguish group-level OOM from global OOM; identify competing hypotheses and document evidence without changing resource policy.

Entry check: What does 50% CPU mean without a denominator? Is RSS equal to the entire memory charged to a group? Is a historical counter of 5 the same as five new events in the latest interval? If unsure, review the prerequisite lessons before the practical.

**Boundary:** read-only inspection of a specifically authorized disposable environment and its own workload group. No cgroup creation, migration, delegation, controller activation, limit writes, stress, deliberate OOM, process termination, privilege elevation, or host-wide workload inspection. No deployment of container or service policy is required. Lesson 25 owns detailed PSI analysis.

## 2. What cgroups are and how they work

A control group is a kernel-managed grouping of tasks. A controller implements accounting, distribution or restriction for a resource. The cgroup filesystem presents these kernel interfaces as files. Reading a file queries the kernel; the filename is not an ordinary saved performance report. A runtime or service manager may configure those interfaces on a workload's behalf.

Consider a model server with an HTTP process, tokenization workers and background tasks. Individually each can look harmless. As a group they compete for the same budget. Unlike a per-process address-space limit, a group constraint can apply to aggregate charges of a subtree.

```text
Conceptual v2 hierarchy (SIMULATED)
root (host hierarchy; not necessarily visible)
  └─ tenant.slice (shared upper bounds)
      ├─ inference.service (local budget)
      │    ├─ worker group / threads
      │    └─ helper processes
      └─ batch.service (competes within tenant budget)

scheduler / memory allocator → controller accounting → cgroupfs
application progress       → independent functional measurements
```

Membership is inherited at process creation; a manager may move tasks later. Normal domain groups organize processes; v2 also supports threaded subtrees with special membership and controller rules. A group is not a PID namespace, mount namespace, container or security sandbox by itself. Namespaces alter the view of resources; controllers govern resource accounting and limits. Isolation requires more mechanisms than cgroups alone.

At an upper level, an ancestor can constrain everything below it. Descendants cannot remove that restriction by setting a more generous local value. Siblings compete for the ancestor budget. Accounting can continue to include memory charges after a task changes membership; do not reconstruct charge ownership from the current PID list alone. A single process may also face separate OS resource limits, affinity, scheduling policy and device-specific constraints.

### 2.1 Version distinctions

| Topic | v1 examples | v2 examples |
|---|---|---|
| Hierarchy | Different controller mounts possible | Unified hierarchy for v2 controllers |
| Membership | ID, controller names, path | `0::/path` for unified hierarchy |
| CPU bandwidth | `cpu.cfs_quota_us`, `cpu.cfs_period_us`; -1 quota denotes unlimited | `cpu.max`: quota and period; `max` means no local quota |
| Relative CPU weight | `cpu.shares` (different scale) | `cpu.weight` |
| CPU accounting | `cpuacct.usage` in nanoseconds, `cpu.stat` v1 throttled time commonly ns | `cpu.stat` CPU and throttling times in microseconds |
| Memory use and ceiling | `memory.usage_in_bytes`, `memory.limit_in_bytes` | `memory.current`, `memory.max` (bytes) |
| Memory enforcement indicators | `memory.failcnt`, `memory.oom_control` | `memory.events`, `memory.events.local` |

Do not mechanically convert a v1 `failcnt` into a v2 OOM count. v1 memory usage may be approximate, unlimited limits can be represented differently, and controller interfaces vary by kernel. A hybrid system may have both versions. This practical supports only a single unified v2 membership and an unambiguous mapping. Unsupported environments take the offline path rather than substituting guessed metrics.

### 2.2 Controllers and visibility

`cgroup.controllers` lists controllers available for enabling at a group; `cgroup.subtree_control` describes what is enabled for its children. Neither listing alone establishes the effective limit. Some controller interfaces are absent at the true root or when a controller is not enabled. A namespace-visible `/` may be a non-root group in the underlying hierarchy. Missing fields, permission denial and literal `max` are distinct. Never write to these files in this lesson.

## 3. Establish the measurement scope before reading counters

A useful measurement answers **which group, which interface, which time and which workload?** A path from `/proc/self/cgroup` is relative to the cgroup namespace, not a universal host path. The mount namespace determines which filesystem tree is visible. Reading a hard-coded `/sys/fs/cgroup/cpu.max` may measure a different group or fail altogether.

In a private authorized lab, these commands are for initial scope discovery only:

```bash
cat /proc/self/cgroup
findmnt -t cgroup2 -o TARGET,FSROOT,FSTYPE,OPTIONS
```

For an exact process, the collector reads its own `/proc/self/cgroup` and `/proc/self/mountinfo` rather than assuming different shell children have identical membership. `mountinfo` contains the mount ID, root within the filesystem, mountpoint and filesystem type. Its optional fields end at ` - `. Paths may contain octal escapes; do not split arbitrary path strings naively. Namespace-relative `..` entries, stacked mounts, bind mounts, hybrid membership, threaded groups and inaccessible ancestors require care.

**SIMULATED mapping:** membership `0::/tenant/job`, cgroup2 mount root `/tenant`, mountpoint `/sys/fs/cgroup`. Under consistent namespace coordinates, strip the root prefix at a component boundary: relative suffix `job`; candidate directory `/sys/fs/cgroup/job`. With mount root `/`, suffix is `tenant/job`. If membership is `/tenant2/job`, `/tenant` is not its component prefix. If namespace coordinates differ or root contains `..`, do not guess.

Confirm the candidate: verify mount identity, confirm the collector's own PID is listed in that directory's `cgroup.procs`, and compare identity and membership again around collection. These checks are conservative, not a transactional guarantee against migration or mount changes. A threaded subgroup may require a different approach; use the fixture if verification fails. Do not publish other PIDs or full hierarchy names. The collector only inspects the group containing itself and does not walk the hierarchy; a successful mapping does not prove all ancestors are visible. Do not use it for a workload in a different group.

A platform owner must establish which group actually contains the target application and which ancestors contribute limits before conclusions about effective entitlement. A process and its helper may have different membership. Collect and correlate only explicitly authorized scopes. If shared group data is not approved, use the offline example.

## 4. CPU controller: accounting, weight, quota and throttling

| Interface | Unit / meaning | Important interpretation |
|---|---|---|
| `cpu.max` | quota and period in µs, or `max` and period | Local sustained bandwidth setting, not an affinity mask |
| `cpu.weight` | normally 1–10000; default 100 (idle groups may show 0) | Relative competition under the scheduler's applicable policy, not guaranteed percentage |
| `cpu.max.burst` | µs | Configured additional burst allowance where supported; read-only awareness |
| `cpu.stat: usage_usec` | cumulative CPU µs | CPU execution charged to the group/subtree |
| `user_usec`, `system_usec` | cumulative CPU µs | User and kernel execution accounting |
| `nr_periods` | counted enforcement periods | Do not substitute elapsed / nominal period |
| `nr_throttled` | counted throttled periods | Use delta relative to matching periods |
| `throttled_usec` | cumulative throttling time accounting, µs | Not a direct percentage of CPU lost or ordinary idle time |
| `cpu.stat.local` | optional local runqueue throttling accounting | Interpret according to kernel version; can reflect ancestor throttling |

The ordinary fair-class scheduler uses CPU time budgets over replenishment periods. With multiple runnable threads a group may consume its aggregate quota concurrently across eligible CPUs, and then be prevented from executing additional fair-class work until budget is available again. CPU bandwidth enforcement has scheduler-specific behavior; real-time and extensible scheduling policies need separate verification. A budget is not a reservation of physical cores. Brief observations can depart from the long-run quota ratio because of boundaries, concurrency, bursts and implementation details.

```text
SIMULATED: quota 50 ms / period 100 ms, one runnable worker
wall time       0       50       100      150      200 ms
budget use      [run-----][wait---][run-----][wait---]
                  consume   refill    consume   refill
```

This diagram assumes a continuously runnable worker and no other interference, aligned periods, no burst. Two workers could use the same 50 ms CPU budget in approximately 25 ms of simultaneous execution. It is not a scheduler trace.

### 4.1 Quantitative CPU examples (SIMULATED, then CALCULATED)

For finite local quota Q and period P in the same units, the configured long-run CPU equivalent is `Q / P`.

- `100000 100000` → 1 CPU equivalent. `50000 100000` → 0.5. `400000 100000` → 4. `max 100000` means no local bandwidth quota, not infinite CPUs.
- With five eligible logical CPUs, a finite quota of four, and a verified ancestor limit of two, the simple aggregate upper bound for ordinary CPU-bound fair tasks is `min(5, 4, 2) = 2 CPU equivalents` (assume the same eligibility for tasks and steady periods). Shared ancestor competition may reduce actual capacity. If ancestors are unknown, do not claim the actual effective bound is four. An affinity list for just one task is not necessarily the whole group's eligibility.
- Two equally eligible, continuously runnable sibling groups with weights 100 and 300 competing for one shared CPU equivalent might receive 100/(100+300) = 25% and 75%, respectively, in an ideal proportional model. Idle siblings, additional groups, policy and limits change that allocation. Do not interpret a weight of 100 as 100% entitlement.

Execution rate over comparable snapshots: `CPU equivalents = Δusage_usec / (elapsed_seconds × 1,000,000)`. If Δusage is 800,000 µs over 2 s, the group consumed 0.4 CPU equivalents, or 40% of one logical CPU. If a known stable 0.5 quota applies to all counted work, the illustrative quota-relative execution share is 0.4/0.5 × 100 = 80%. Do not normalize all-class CPU accounting to a fair-only budget without checking policy and scope. Do not clamp a surprising ratio silently; review time window, group identity, scheduling class, and burst conditions.

Throttled-period fraction: `100 × Δnr_throttled / Δnr_periods`. If 10 of 20 counted periods show throttling, result is 50%. It does not mean the group lost half its CPU capacity. A throttled group can incur different durations in different periods; per-runqueue accumulated time can be unlike elapsed time. A denominator of zero means the ratio is unavailable. Counter decreases invalidate the interval unless proven otherwise; do not use absolute differences to hide resets. Current kernel interfaces distinguish own quota enforcement from inherited throttling; older kernels may not expose the local file or the same detail. Parent scope and pressure/application evidence are needed even if this group's throttling counter remains unchanged.

## 5. Memory controller: charged memory, boundaries and enforcement

Memory charges include anonymous allocations, file cache and relevant kernel structures such as slab and socket buffers. `memory.current` measures the group/subtree charge, not process RSS summed across workers, physical RAM installed or necessarily the working set. Shared pages and accounting ownership, page reclaim, migration and kernel configuration change the relationship. Swap has separate accounting; GPU VRAM is not inferred from these counters.

| Interface | Type | Interpretation |
|---|---|---|
| `memory.current` | Gauge, bytes | Current memory charge including descendants |
| `memory.stat` | Key/value breakdown, mixed types | Read individual documented keys and units; not every field is a byte gauge |
| `memory.low`, `memory.min` | Byte boundaries | Best-effort and stronger reclaim protection, constrained by hierarchy |
| `memory.high` | Bytes or `max` | Reclaim/throttling boundary; breach alone does not invoke OOM killer |
| `memory.max` | Bytes or `max` | Local hard charge boundary, can be exceeded temporarily under some conditions |
| `memory.swap.current`, `memory.swap.max` | Bytes or applicable `max` | Swap-specific charge and ceiling, where available |
| `memory.events` | Cumulative event counts | Usually hierarchical; mount settings such as `memory_localevents` can alter scope |
| `memory.events.local` | Cumulative event counts | Local events rather than descendant aggregation |
| `memory.oom.group` | Policy flag | Group OOM behavior awareness only; never modify |

When allocation requires a new charge, reclaim can free eligible pages. Above the high boundary, work may spend time in reclaim and be throttled without a kill. If the hard boundary cannot be met after reclaim, eligible allocation paths may invoke an OOM killer; some allocations can fail or be handled differently. An ancestor's bound may be the limiting one. Lowering a limit can trigger reclaim or other consequences; this is not part of observation.

### 5.1 Arithmetic and limits

1 MiB = 1,048,576 bytes; 1 GiB = 1,073,741,824 bytes. With a 512 MiB local ceiling and 448 MiB charge, nominal margin = 64 MiB = 67,108,864 bytes. Charge/ceiling = 87.5%. Neither 64 MiB nor 12.5% proves new allocation can succeed: ancestors, competing tasks, allocation type, reclaim and timing matter. If current exceeds the configured ceiling, retain a negative margin and investigate (not a negative physical free memory value). With `memory.max=max`, the local ratio and margin are NA, not zero or infinite actual free memory. A zero limit likewise has an undefined percentage denominator.

Example: parent 1 GiB limit, 980 MiB charged; child 512 MiB limit, 448 MiB charged. The respective nominal margins are 44 MiB and 64 MiB. Both restrictions matter; these are point-in-time arithmetic margins, not an allocation guarantee. Reclaim may change them. Do not add parent and child current values: descendant charges are already included in the parent.

## 6. OOM events: what each counter can and cannot establish

| `memory.events` key | Event meaning | What a rise does not prove |
|---|---|---|
| `low` | Reclaim despite low protection | Exact physical free memory |
| `high` | High-boundary reclaim/throttling occurrence | Number of seconds stalled or OOM kills |
| `max` | Attempt to exceed max boundary | Every event killed a task |
| `oom` | Limit reached with impending allocation failure in OOM-eligible circumstances | Every allocation failure or number of killed processes |
| `oom_kill` | Processes belonging to the group killed by an OOM killer (including global OOM) | Cgroup-local origin of the kill or identity of victim |
| `oom_group_kill` | Group OOM occurrences when supported | Exact number of processes killed |

Counters reflect events over the group's lifetime or accounting generation. Compare the same group and event scope at two instants. An old `oom_kill=4` and new `oom_kill=4` give delta 0, not four new kills. A delta 1 with unchanged `oom` requires investigation, not dismissal: a global or ancestor OOM could kill a member. Hierarchical counters may reflect descendants. Conversely an OOM event may not result in a recorded kill of the selected group's task. Userspace OOM managers, explicit process termination, GPU allocator OOM and ordinary ENOMEM are different mechanisms; do not equate all of them with kernel memory-controller OOM.

**Diagnostic comparison:** system available RAM looks high but the group approaches its hard ceiling and `max` and `oom` increase: investigate local or ancestor limits. System pressure high with a victim in the group but local limits not approached: investigate global OOM and other constraints. Neither is conclusive without time-aligned evidence. A shell status of 137 commonly represents signal 9 via a shell convention; it can also arise otherwise and is not proof of OOM. Obtain authorized application exit/signal status, manager events, kernel incident records and group identity near the relevant time. Correlate with workload input and memory trajectory. Reuse the safe kernel log workflow in [lesson 26](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md); do not access unrelated logs.

### 6.1 Process limits versus group limits

`RLIMIT_AS` restricts a process's virtual address space. `RLIMIT_CPU` restricts CPU seconds of a process over its lifetime, not CPU bandwidth per period. `RLIMIT_NOFILE` constrains eligible descriptor numbers, not aggregate memory charge. A finite soft limit can cause failures even when the cgroup has nominal margin. A generous RLIMIT_AS does not bypass the group's charge limit. CPU affinity restricts where a task may execute; cpuset restricts allowed CPU and memory-node sets; quota restricts CPU time; weight influences competition. A container runtime's resource declaration and the enforced kernel configuration may not be identical. Compare them only in authorized scopes.

## 7. Laboratory admission and evidence contract

Use a disposable Linux VM or specifically authorized development container with ordinary-user access. Confirm the entire visible group and its descendant aggregate metrics are permitted for observation. If you cannot establish that permission, use Section 9. Do not test against a production service, multi-tenant host or unrelated process. The sample collects two snapshots with a requested one-second sleep and is externally bounded to eight seconds. It writes no cgroup/procfs files, allocates no benchmark fixture, generates no deliberate resource pressure and changes no process or group settings. Normal Python startup and collection consume some CPU and memory; this observation is not zero-overhead. No package installation is required if Python 3 and GNU `timeout` are available; otherwise use manual arithmetic with the fixture. Python is used as a small supplied measurement helper, not a new programming curriculum requirement.

Evidence vocabulary: OBSERVED = actually collected with scope, timestamp, command, status; DOCUMENTED = supported interface behavior; SIMULATED = teaching fixture; CALCULATED = reproducible arithmetic on labeled inputs; ESTIMATED = model or approximation with limitations; HYPOTHESIS = possible explanation; VERIFIED FINDING = supported within a stated scope; PENDING/BLOCKED = missing validation or access. Never substitute a zero for an inaccessible metric. Do not share group paths, PID lists, raw logs or sensitive deployment identifiers. Review results privately and publish only approved anonymized aggregates.

## 8. Guided practical — own-group read-only sampling

### 8.1 Setup and command

Use a trusted private working directory. Save the supplied script as `inspect_own_cgroup.py`; do not paste it into a privileged shell. The admission flag is your explicit assertion that all the checks in Section 7 are satisfied. Do not bypass refusal. This deliberately narrow helper supports single v2 membership, a single matching cgroup2 mount, canonical simple path characters, ordinary domain-group membership and readable files. It refuses unusual mount escapes and ambiguous mappings; that is a limitation of the teaching helper, not a claim that Linux does not support those names. It verifies membership using its own process ID without emitting other PID values and pins the opened directory descriptor. It never enumerates other groups or accepts arbitrary target paths.

```python
import os, sys, time, re, json
from pathlib import Path
from datetime import datetime, timezone

LIMIT = 65536
FILES = ('cpu.max', 'cpu.stat', 'cpu.weight', 'cpu.stat.local',
         'memory.current', 'memory.high', 'memory.max',
         'memory.events', 'memory.events.local')
REQUIRED = ('cpu.max', 'cpu.stat', 'memory.current', 'memory.high',
            'memory.max', 'memory.events')

def utc():
    return datetime.now(timezone.utc).isoformat()

def bounded(path, directory=None, limit=LIMIT):
    fd = os.open(path, os.O_RDONLY | os.O_CLOEXEC | os.O_NOFOLLOW,
                 dir_fd=directory)
    with os.fdopen(fd, 'rb') as stream:
        data = stream.read(limit + 1)
    if len(data) > limit:
        raise ValueError('read cap exceeded')
    return data.decode('utf-8')

def plain_path(s):
    # Deliberately reject unusual names, escapes and traversal.
    if not re.fullmatch(r'/[A-Za-z0-9_./:@-]*', s):
        raise ValueError('unsupported path encoding')
    if any(x in ('.', '..', '') for x in s[1:].split('/')) and s != '/':
        raise ValueError('noncanonical path')
    return s

def locate(membership, mounts):
    rows = [x[3:] for x in membership.splitlines() if x.startswith('0::')]
    if len(rows) != 1 or len(membership.splitlines()) != 1:
        raise ValueError('not a single unified v2 membership')
    member = plain_path(rows[0])
    candidates = []
    for line in mounts.splitlines():
        before, after = line.split(' - ', 1)
        a, b = before.split(), after.split()
        if b[0] != 'cgroup2':
            continue
        root, mount = plain_path(a[3]), plain_path(a[4])
        if root == '/':
            suffix = member.lstrip('/')
        elif member == root or member.startswith(root + '/'):
            suffix = member[len(root):].lstrip('/')
        else:
            continue
        candidates.append((a[0], str(Path(mount) / suffix), root, mount))
    if len(candidates) != 1:
        raise ValueError('missing or ambiguous mapping')
    return candidates[0]

def verify(fd, mapping):
    info = bounded(f'/proc/self/fdinfo/{fd}')
    if not re.search(r'^mnt_id:\s+' + re.escape(mapping[0]) + r'$', info, re.M):
        raise ValueError('mount identity mismatch')
    # Read bounded membership metadata but never publish other PID values.
    pids = bounded('cgroup.procs', fd).splitlines()
    if str(os.getpid()) not in pids:
        raise ValueError('own membership not confirmed')
    a, b = os.fstat(fd), os.stat(mapping[1], follow_symlinks=False)
    if (a.st_dev, a.st_ino) != (b.st_dev, b.st_ino):
        raise ValueError('directory identity mismatch')

def uint(s):
    if not re.fullmatch(r'[0-9]{1,20}', s) or int(s) >= 2**64:
        raise ValueError('invalid unsigned integer')
    return int(s)

def parse(name, data):
    if name in ('cpu.stat', 'cpu.stat.local', 'memory.events', 'memory.events.local'):
        out = {}
        for line in data.splitlines():
            key, value = line.split()
            if key in out or not re.fullmatch(r'[a-z0-9_]+', key):
                raise ValueError('invalid or duplicate key')
            out[key] = uint(value)
        mandatory = {'cpu.stat': ('usage_usec', 'user_usec', 'system_usec'),
                     'memory.events': ('high', 'max', 'oom', 'oom_kill')}
        if not out or any(k not in out for k in mandatory.get(name, ())):
            raise ValueError('missing required keys')
        return out
    if name == 'cpu.max':
        quota, period = data.split()
        p = uint(period)
        q = 'max' if quota == 'max' else uint(quota)
        if not p or q == 0:
            raise ValueError('invalid quota/period')
        return [q, p]
    s = data.strip()
    if name in ('memory.high', 'memory.max') and s == 'max':
        return s
    return uint(s)

def snapshot(fd, mapping):
    verify(fd, mapping)
    start = time.monotonic_ns()
    stamp = utc()
    values, unavailable = {}, {}
    for name in FILES:
        try:
            values[name] = parse(name, bounded(name, fd))
        except (OSError, ValueError) as exc:
            unavailable[name] = type(exc).__name__
    end = time.monotonic_ns()
    verify(fd, mapping)
    return {'utc': stamp, 'mid_ns': (start + end)//2,
            'read_span_ns': end-start, 'values': values,
            'unavailable': unavailable}

def main():
    if os.geteuid() == 0 or sys.argv[1:] != ['--admitted']:
        print('REFUSED: non-root authorized disposable group required')
        return 2
    try:
        membership = bounded('/proc/self/cgroup')
        mapping = locate(membership, bounded('/proc/self/mountinfo', limit=1048576))
        fd = os.open(mapping[1], os.O_RDONLY | os.O_DIRECTORY |
                     os.O_CLOEXEC | os.O_NOFOLLOW)
        try:
            a = snapshot(fd, mapping)
            time.sleep(1)
            b = snapshot(fd, mapping)
            if bounded('/proc/self/cgroup') != membership or locate(
                    membership, bounded('/proc/self/mountinfo', limit=1048576)) != mapping:
                raise ValueError('membership or mapping changed')
            verify(fd, mapping)
        finally:
            os.close(fd)
        # Publish only aggregate values, not paths or membership lists.
        print(json.dumps({'scope': 'verified own visible v2 group; aggregate',
                          'affinity_count': len(os.sched_getaffinity(0)),
                          'samples': [a, b], 'elapsed_s_approx':
                          (b['mid_ns']-a['mid_ns'])/1e9}, indent=2))
        return 3 if any(k not in s['values'] for s in (a,b) for k in REQUIRED) else 0
    except (OSError, ValueError, IndexError) as exc:
        print('BLOCKED: mapping or collection not established:', type(exc).__name__)
        return 3

if __name__ == '__main__':
    sys.exit(main())
```

Run only after admission:

```bash
python3 --version
command -v timeout
LC_ALL=C timeout -k 1s 8s python3 inspect_own_cgroup.py --admitted
```

Status 0 means all six required interfaces parsed at both endpoints in this supported mapping. Status 2 is refusal. Status 3 means blocked mapping or partial required data; optional file omissions appear under `unavailable` even when status is 0. A timeout or other unexpected status is incomplete evidence. Do not rerun with sudo. The output is anonymized group aggregates and the collector's own affinity count, not a report on a chosen process. Do not interpret all fields as belonging exclusively to the Python process. The script bounds reads, parses by keys and checks duplicates. Unknown optional keys may be present; the script does not define them or automatically compute derived rates.

### 8.2 Interpretation and evidence checks

1. Confirm two snapshot timestamps, approximate monotonic midpoint interval and read spans. UTC is for correlation; elapsed uses monotonic clock. Fields are read sequentially, not atomically. Reject ambiguous generation changes or mismatched windows. An endpoint check cannot detect every transient migration or limit change.
2. Confirm `cpu.max` and `memory.max` values are unchanged at endpoints. This does not prove no intervening change; use deployment/event context if available. Compute local quota ratio only for finite values. Note whether ancestor settings and application CPU eligibility are known. Do not infer them from `/`.
3. Record `usage_usec`, `nr_periods`, `nr_throttled`, `throttled_usec` from both samples if available. Check decreases and units before deriving deltas. Use the measured interval, not the requested sleep duration. If throttled periods are missing, no ratio is available. Treat a ratio outside [0,100%] as inconsistent for this simple comparison; review scope and sampling.
4. Compare current memory charge as gauges (it may fall legitimately), high/max values and event deltas as counters. Compare hierarchical and local event scope only when known. Do not treat `max` as a number.
5. Record workload progress and error evidence separately if a normal approved workload was already running; otherwise say workload correlation unavailable. This practical does not launch a workload to make limits bind.
6. If mapping failed or essential metrics are unavailable, mark the live exercise PENDING and use Section 9. Keep any authorized partial data labeled partial. Do not change host settings or search other groups. No temporary files are generated by the script; remove only your own saved script when no longer needed if you choose.

Illustrative output interpretation (not a prescribed live result): `cpu.max=[50000,100000]`, `memory.max=536870912`, `memory.current=469762048` gives local quota 0.5 and nominal memory margin 64 MiB. This does not prove an effective CPU cap of exactly 0.5 or that 64 MiB can be allocated. Live values may differ. A successful read is a verified observation of a field, not proof the workload is bottlenecked.

## 9. Guided offline practical — original Fixture B

Use the following exact simulated data from the module roadmap. It does not describe your computer. The PSI rows are retained for continuity but are analyzed in Lesson 25; do not reinterpret them as utilization here.

```text
# Same fictional cgroup v2, 10-second interval
cpu.max:          50000 100000
cpu.stat:         nr_periods 100 -> 120; nr_throttled 10 -> 20
memory.current:   402653184 -> 469762048 bytes
memory.max:       536870912 bytes
memory.events:    high 3 -> 8; max 1 -> 1; oom 0 -> 0; oom_kill 0 -> 0
memory PSI some:  total 1000000 -> 1300000 microseconds
memory PSI full:  total 100000 -> 120000 microseconds
```

### 9.1 Calculate manually first

| Derived metric | Calculation | Result |
|---|---|---|
| Configured local quota | 50000 / 100000 | 0.5 CPU equivalent |
| Counted periods | 120 − 100 | 20 |
| Throttled periods | 20 − 10 | 10 |
| Throttled-period share | 10 / 20 × 100 | 50% |
| Memory at A | 402653184 / 1048576 | 384 MiB |
| Memory at B | 469762048 / 1048576 | 448 MiB |
| Memory growth | 448 − 384 | 64 MiB |
| Memory ceiling | 536870912 / 1048576 | 512 MiB |
| Nominal margin B | 512 − 448 | 64 MiB |
| Memory charge / limit B | 448 / 512 × 100 | 87.5% |
| High-boundary events | 8 − 3 | 5 |
| Max, OOM, OOM-kill changes | 1−1, 0−0, 0−0 | 0, 0, 0 |

The nominal period is 0.1 s, so ten wall seconds contain approximately 100 nominal period lengths; this is NOT the counted-period denominator. Inactive periods need not be counted. There is evidence of CPU enforcement and high-boundary events in the fixture; they are separate diagnostic leads. `memory.high` value is not supplied; do not invent it or assume the events are exclusively local. CPU usage, throttled duration, ancestor limits, individual process identity, workload progress and actual memory allocation success are not supplied. No new `oom_kill` is recorded; no incident root cause or CPU utilization percentage can be established from these inputs alone.

### 9.2 Optional supplied calculator

Save as `fixture_b_cgroup.py` in your private workspace; it does not access the filesystem or hardware beyond normal Python execution. It consumes fixed simulated values and returns exact fractions. It deliberately requires stable same-scope comparable endpoints, integer seconds, nonnegative integer inputs and matching event counts. A live collector's fractional interval requires a separately appropriate rate calculation; do not silently round it to fit this fixture helper. Do not use this as a generic live telemetry parser. `None` is an unavailable ratio or local limit, printed as NA. Missing required keys are rejected by Python rather than filled with zeros.

```python
from fractions import Fraction

MIB = 1048576

def uint(n):
    if type(n) is not int or n < 0 or n >= 2**64:
        raise ValueError('expected nonnegative integer counter')
    return n

def delta(a, b):
    a, b = uint(a), uint(b)
    if b < a:
        raise ValueError('decreased counter: interval invalid')
    return b-a

def quota(q, p):
    p = uint(p)
    if p == 0:
        raise ValueError('zero period')
    if q == 'max':
        return None
    q = uint(q)
    if q == 0:
        raise ValueError('zero quota')
    return Fraction(q, p)

def compare(a, b, q, p, limit, seconds, same_scope):
    if same_scope is not True:
        raise ValueError('scope continuity not established')
    if uint(seconds) == 0:
        raise ValueError('zero interval')
    keys = ('nr_periods', 'nr_throttled', 'high', 'max', 'oom', 'oom_kill')
    d = {k: delta(a[k], b[k]) for k in keys}
    if d['nr_throttled'] > d['nr_periods']:
        raise ValueError('inconsistent period counts')
    before, after = uint(a['current']), uint(b['current'])
    cap = None if limit == 'max' else uint(limit)
    return {'quota_cpu_equiv': quota(q,p), 'event_delta': d,
            'throttled_period_pct': (Fraction(100*d['nr_throttled'], d['nr_periods'])
                                     if d['nr_periods'] else None),
            'current_before_mib': Fraction(before,MIB),
            'current_after_mib': Fraction(after,MIB),
            'current_change_mib': Fraction(after-before,MIB),
            'nominal_margin_mib': None if cap is None else Fraction(cap-after,MIB),
            'oom_kill_delta': d['oom_kill']}

if __name__ == '__main__':
    # Original Fixture B, SIMULATED; fixed comparable ten-second interval.
    a = dict(nr_periods=100, nr_throttled=10, current=402653184,
             high=3, max=1, oom=0, oom_kill=0)
    b = dict(nr_periods=120, nr_throttled=20, current=469762048,
             high=8, max=1, oom=0, oom_kill=0)
    for key, value in compare(a,b,50000,100000,536870912,10,True).items():
        print(key, '=', 'NA' if value is None else value)
```

```bash
python3 fixture_b_cgroup.py
```

Expected (CALCULATED from SIMULATED fixture): quota 1/2, event changes 20 periods, 10 throttled, 5 high, 0 max, 0 oom, 0 oom_kill; throttled-period percentage 50; 384 and 448 MiB, growth 64 MiB, margin 64 MiB. The script never claims those values were observed. Compare with your manual work. Change a copy of the second fixture `oom_kill` to 1 (do not change any real limit). The resulting delta is 1, not proof that this group initiated an OOM. Identify what time-aligned log, victim identity, ancestor and system evidence is needed. Test decreasing counters or zero period; a rejected interval is an appropriate result. Do not deliberately make any live resource limit fail.

## 10. Diagnostic case studies (all SIMULATED)

| Case | Supplied evidence | Investigation and competing explanation |
|---|---|---|
| A — slow tokenization | Eight visible CPUs, local quota 0.5; many workers; rising throttled periods; low host mean CPU | CPU quota is a plausible constraint. Verify actual group membership, class and ancestor limits, per-core usage and progress. Serial work or input starvation may coexist. More workers can increase contention. |
| B — memory-reclaim slowdown | Fixture B, high events +5, charge rises 64 MiB | Reclaim-related slowdown is plausible; compare pressure and `memory.stat`, known workload progress, actual high boundary, local versus descendant events. No new OOM-kill in the fixture. Do not claim CPU throttling causes the memory events. |
| C — training job terminated | `oom_kill` delta +1, `oom` delta 0, application stopped | Establish actual victim and timestamp; inspect authorized system, ancestor and local evidence. A kill in this group is not proof that its own max boundary caused it. Consider userspace actions or an unrelated victim for the reported application stop. |
| D — ancestor ceiling | Child `cpu.max=max`, parent 1 CPU equivalent with active sibling | No local quota does not mean unrestricted capacity. Read approved hierarchy and compare progress. Child own bandwidth counters may not reflect inherited throttling. Verify parent competition, affinity and scheduler. |
| E — allocation fails with low current | Process virtual address-space limit finite, group has nominal memory margin, ENOMEM | Check own process limits, virtual mappings, allocation size and error context. A process-specific limit or allocation constraint can cause failure without a cgroup OOM. GPU allocation is separately investigated. |
| F — apparent memory leak | Group current rises during model load, then plateaus; file cache accounts for part of growth | Compare repeated identical work and workload lifetime. Reuse memory and I/O lessons; a single charge increase is not proof of an unbounded leak. Check whether a changed cache/warm-up state explains it. |

For every case, write observations separately from hypotheses. State at least one competing explanation, one authorized discriminating measurement and the condition for changing your conclusion. A real diagnosis may have multiple bottlenecks.

## 11. Incident workflow, remediation and trade-offs

1. Define the affected service/job, input size, expected versus observed progress and incident window. Verify current task membership and whether historical data exists; current group configuration cannot reconstruct past limits.
2. Establish local versus ancestor scope, controller availability, scheduler class and affinity. Do not infer hidden hierarchy from an apparently idle host. For historical incidents, use retained approved telemetry and deployment records rather than pretending current data describes the past.
3. Measure comparable snapshots and calculate counter deltas with correct denominators. Check resets, policy changes, group recreation, sampling gaps and permission limits. Compare group CPU accounting with the application's own progress, earlier CPU lessons, memory gauges and process evidence. Use the next lesson for stall measurements.
4. Check memory events, pressure and workload symptoms. Correlate with application errors and authorized kernel/manager evidence. Separate OOM cause, victim, current charge and subsequent restart; a restarted group can have fresh counters. Preserve evidence before any intervention.
5. Propose an action to the owner: reduce approved worker concurrency or batch size, review unnecessary copies/cache behavior, evaluate capacity or request an approved budget change. Do not modify cgroups, disable limits, clear logs, restart, kill or change swap settings in the lesson. Actual remediation requires authorized change control, impact analysis on sibling workloads, a reversible plan, owner approval and independent functional validation.
6. After a separately authorized change, compare equivalent workload, latency/throughput, correctness, error rates, resource costs and group counters; confirm recovery and lack of regressions. Roll back through the authorized manager if recovery criteria fail. Do not claim a successful configuration change solely because one counter falls.

For AI engineering, CPU quotas may affect tokenization, dataset decoding and preprocessing, even if an accelerator is idle. Memory limits may affect model loading, DataLoader workers, temporary buffers and cache. Oversized requests waste resources or increase cost; undersized limits can cause throttling, failed jobs and retries. Neither changing a limit nor increasing worker count is always the right optimization. Evaluate throughput of correct work per unit of allocated resource and end-to-end latency under comparable inputs, rather than simply increasing provisioned capacity. Resource settings for GPU memory and orchestration are beyond this lesson.

### Evidence worksheet (complete during the exercise)

| Field | What to record |
|---|---|
| Identity | Anonymous scope and generation label; own group verified? target application same group? |
| Environment | Kernel/tool versions, v1/v2, mount mapping status, visibility limitations |
| Authorization | Private group approval, read-only plan, no configuration changes |
| Time | UTC endpoints, monotonic interval, read spans, workload interval |
| Raw values | Relevant key/value pairs, units, literal `max` preserved, missing keys/status |
| Configuration | Local ceilings and weights; ancestor/policy/affinity evidence or unknown |
| Derived values | Formula, inputs, denominator, units, assumptions and uncertainty |
| Functional evidence | Expected/actual progress or unavailable; error and incident time |
| Conclusion | Observation, hypothesis, corroboration, alternatives, unresolved checks |
| Recovery | Owner action proposal, rollback and independent success criteria; no performed remediation unless separately authorized |

### Compatibility and monitoring cost

Cgroups are Linux kernel facilities. Containers or VM guests may expose a limited namespace view. macOS and native Windows commands do not provide equivalent Linux cgroupfs; a Linux VM or WSL environment may expose some interfaces depending on configuration. Do not assume a particular orchestrator, kernel feature, mount option or field availability from a version string. A read-only mount can still expose useful metrics. Repeated inspection costs CPU time, memory and access to kernel metadata; use bounded sampling, record read spans and avoid continuous high-frequency polling. A short interval can miss brief enforcement or capture unrepresentative workload phases. Lack of events during one interval does not establish lifetime health. Use retained telemetry only when it actually exists; collection architecture and production alert tuning belong to later modules.

## 12. Common mistakes and corrections

| Mistake | Corrective principle |
|---|---|
| Assume `/sys/fs/cgroup` is the workload's group | Map membership and mount root, verify identity before collecting |
| Treat namespace `/` as physical root | Namespace-relative visibility can hide ancestors |
| Treat `max` as zero or infinite real capacity | No local bound, other limits still apply |
| Equate quota to a fixed number of physical cores | Aggregate CPU-time budget, independent of CPU IDs |
| Treat `cpu.weight` as a reserved CPU percentage | Relative competition, not a guarantee |
| Divide by nominal wall periods | Use observed `nr_periods` delta |
| Convert `throttled_usec` to CPU utilization | Different accounting and possible concurrency |
| Treat `memory.current` as sum of RSS | Charge scope includes more than private process RAM |
| Use nominal margin as guaranteed allocatable RAM | Ancestors, reclaim and competing tasks matter |
| Treat `high` events as OOM kills | Different enforcement mechanisms |
| Assume `oom_kill` proves local cause | Victim membership and cause are separate |
| Treat absent keys as zeros or repair counter resets by absolute value | Record unknown; invalidate incompatible intervals |
| Add a parent and child charge | Hierarchical accounting can double-count |
| Arbitrarily increase limits to resolve a symptom | Establish bottleneck, cost and owner-approved recovery |

## 13. Eight independent exercises

Attempt without running any configuration-changing command. All supplied numerical scenarios are SIMULATED.

1. Explain v1 versus v2 using membership and quota interfaces; explain why a v1 quota of -1 is not a valid v2 numeric quota.
2. Map membership `/team/job`, root `/team`, mount `/cg`; identify why `/team2/job` cannot be mapped via that same root. Describe the additional confirmation required before reading metrics.
3. A group has local `cpu.max=150000 100000`, task affinity permits four CPUs, and a verified ancestor cap is 1 CPU equivalent. Compute local quota and simple upper bound under the assumptions of Section 4. Explain why effective performance may be lower.
4. `usage_usec` changes from 2,000,000 to 3,500,000 over 3 s; `nr_periods` 50→70 and `nr_throttled` 4→9. Calculate CPU equivalents, one-CPU-relative utilization and throttled-period fraction; explain the distinct denominators.
5. A group with 1 GiB ceiling reports 768 MiB current; a parent has 32 MiB nominal margin. Calculate the child's nominal margin and charge fraction; explain why a new 128 MiB allocation is not guaranteed.
6. Compare Fixture B before and after. Compute all six event deltas and describe a CPU hypothesis and a memory hypothesis. Explain why neither proves a bottleneck without useful-work evidence.
7. A local `oom_kill` counter increases 2→3 while `oom` is unchanged; a job exits with status 137. Draft a safe investigation. Explain what would establish whether the victim is the job and whether the event was local, ancestor or global OOM.
8. Either complete Section 8 with approved own-group visibility or replay Section 9. Submit the evidence worksheet, including one missing or uncertain metric, a competing hypothesis, and a recovery proposal requiring owner approval. Explain why a short no-event window does not establish absence of historical problems.

### Answer guide

1. v1 may have several hierarchies and uses controller-specific files; v2 membership is `0::...` and finite quota/period or literal `max`. Do not import v1 sentinels into v2. 2. Candidate `/cg/job`, not a component-prefix match for `/team2/job`; mount identity and own membership must be confirmed, as must authorization. 3. 1.5 local CPU equivalents; simple aggregate bound 1 with the ancestor, assuming matching eligibility and policy; sibling competition and workload behavior may reduce useful capacity. 4. 1.5 million µs / 3 million µs = 0.5 CPU equivalents = 50% of one CPU; 5/20 = 25% counted throttled periods. 5. 256 MiB; 75%; parent margin smaller, reclaim and charges unknown; not guaranteed. 6. 20 periods, 10 throttled, 5 high, 0 max, 0 oom, 0 oom_kill. Correlate with progress, local/ancestor limits and pressure. 7. New kill count is 1, no local-cause proof; correlate victim identity/time, kernel and manager records and scope, application error, memory trajectory. 8. Review scope and permissions, show exact evidence with units and timestamps or explicitly label fixture as simulated. No unsafe changes; use the approved escalation path. Correct arithmetic alone is insufficient for mastery.

## 14. Mastery verification and downstream transition

Pass the design-independent learner gate when you can draw the hierarchy, explain the v1/v2 differences, map a group without guessing, distinguish quota and weight from affinity, interpret all six required v2 files, compute Fixture B manually, distinguish OOM event counts from victim counts and propose a safe investigation with corroborating evidence. All safety and evidence requirements are mandatory. Revisit the prerequisites if any scope or denominator is wrong. A correct fixture demonstration passes the analytical component but does not replace pending live inspection. Learner mastery is assessed only from actual learner submissions, not from the presence of this lesson.

Next: `25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md` (28/66) introduces stall-time interpretation and uses the PSI rows of Fixture B. Later memory/OOM, CPU-bottleneck and training diagnosis reuse the scope, counter and quota evidence from this lesson. Keep policy changes and full orchestration design outside the current scope.
