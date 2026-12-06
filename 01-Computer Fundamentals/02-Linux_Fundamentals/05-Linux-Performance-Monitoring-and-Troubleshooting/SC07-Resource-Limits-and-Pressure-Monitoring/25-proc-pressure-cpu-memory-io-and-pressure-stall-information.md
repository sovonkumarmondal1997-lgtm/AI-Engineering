# Linux Pressure Stall Information — CPU, Memory and I/O

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC07-Resource-Limits-and-Pressure-Monitoring/`  
**Lesson:** 25 · Scheduled position 28/66

## 1. Purpose, prerequisites and learning outcomes

A model-serving host can show moderate aggregate CPU usage while requests wait for a constrained worker pool. A training job can have abundant host memory but suffer reclaim within its own cgroup. A data-loader can repeatedly wait for storage even when the overall CPU utilization is low. Pressure Stall Information (PSI) gives us a way to observe resource-related delays rather than only measuring the amount of a resource occupied or used. The objective is to connect those delays to workload progress using evidence from the same scope and time window.

Reuse [03 — load average and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md), [11 — vmstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md), and [24 — cgroup limits](24-cgroup-resource-limits-cpu-memory-and-oom-events.md) before beginning. Also reference [02 — measurement](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [10 — memory](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md), [12 — pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md), and [13 — mpstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) as correlation tools. Reuse earlier command safety, shell and filesystem skills; don't repeat their labs here.

By the end you should be able to:

- Explain the difference between resource demand, utilization, occupancy, waiting and PSI.
- Identify the three system PSI files and their cgroup v2 counterparts; explain the scope and permission requirements.
- Interpret `some`, `full`, `avg10`, `avg60`, `avg300` and `total` in the correct units, including system CPU `full` limitations.
- Calculate interval stall percentages from two comparable readings without confusing them with rolling averages.
- Correlate PSI with workload progress, scheduler, reclaim and device-level evidence; separate observation, hypothesis and verified finding.
- Collect two bounded read-only snapshots or analyze the original offline fixture, preserving unknowns and avoiding changes to resource policies.

Entry check: Can you explain why a CPU quota of 0.5 is not half a physical CPU, why `memory.current` is not process RSS, and why an average of two cumulative counters is not an interval rate? If not, review the prerequisites.

## 2. Pressure versus utilization and occupancy

Imagine a worker that is ready to compute but cannot obtain CPU execution time. Its job has demand, but progress is delayed. Another worker might be actively executing while a third is waiting for reclaim or an I/O operation. Utilization alone does not describe either the queue or the loss of progress. PSI is Linux's aggregate accounting of resource-related stall conditions. It does not directly measure the amount of work completed, end-to-end request latency, or the physical resource's capacity.

| Observation | Typical unit | Question answered | Does not establish |
|---|---|---|---|
| CPU utilization | % of specified CPU-time denominator | How much CPU execution occurred? | Whether a runnable task waited |
| Memory occupancy | bytes, MiB, % of capacity | How much memory is charged or used? | Whether reclaim delayed execution |
| Device utilization | % of device busy-accounting interval | How often was the device accounted busy? | Whether all application work is stalled |
| Load average | averaged runnable/uninterruptible entities | How much runnable or uninterruptible demand exists? | Specific cause or percentage CPU use |
| PSI | normalized stall-time % or cumulative µs | How much potential execution is affected by resource waits? | Which PID, device, file or request caused delay |
| Progress | correct records/s, requests/s, steps/s | How much useful work finishes? | Which resource limits progress |

High utilization can be efficient: a CPU running one ready task continuously with no competing runnable work need not exhibit substantial CPU pressure. Low mean utilization can coexist with significant pressure in a quota-limited group, an affinity-limited thread pool or an I/O-bound stage. Do not seek a universal healthy pressure threshold. The appropriate alert level depends on the resource, scope, latency objective, workload phase and historical baseline.

## 3. Internal PSI architecture

```text
Conceptual observation path
 Application threads / processes
          |
 Scheduler and resource-related task-state transitions
          |
 Per-CPU PSI state accounting (CPU, memory, I/O)
          |
 Scope-specific aggregation and time normalization
          +-----------------------------+
          |                             |
 Cumulative stall accounting        Decaying trend averages
          |                             |
 /proc/pressure/{cpu,memory,io}  or  verified cgroup *.pressure
          |
 Read-only sampling + matched workload evidence
          |
 Diagnosis -> competing hypotheses -> authorized validation
```

Linux tracks task states and updates stall accounting in the scheduler and resource-management paths. For CPU, a runnable task denied execution is a useful intuition; for memory, reclaim-related stalls (including time in reclaim that may consume CPU) are relevant; for I/O, the kernel accounts qualifying I/O wait states. The implementation is not an application tracing system. Ordinary sleeps, waiting for an external service, application locks and GPU synchronization are not automatically classified as PSI stalls. They can still reduce application throughput. A syscall's elapsed duration is not necessarily pressure time.

### 3.1 `some` and `full`: conceptual meaning and multicore qualification

For a single execution context, `some` describes a resource stall affecting at least one task; other work may continue. `full` describes the condition where no non-idle task can make productive progress for that resource. Idle tasks and deliberately sleeping tasks are not counted as stalled simply because they are not executing. `full` is conceptually a subset of `some` for the same meaningful resource/scope and time basis.

**Multicore nuance:** the kernel aggregates per-CPU state accounting with weighting by non-idle time to approximate pressure relative to potential parallel execution. It does not merely time the union of all moments when any thread anywhere is waiting, nor literally require every task on the entire machine to stop before recording nonzero aggregate `full` memory or I/O pressure. Do not multiply the displayed PSI percentage by the number of tasks or CPUs to claim individual wait durations. A simplified example of one delayed task among four otherwise productive execution slots illustrates a 25% loss of potential execution, not a guarantee of a 25% report on real hardware. The upstream implementation uses per-runqueue accounting and approximations; task placement, state transitions and sampling influence the result.

System-level CPU `full` is not a meaningful metric: Linux reports zero for compatibility on versions that expose it (since Linux 5.13); earlier versions may omit the row. A zero there is **not** evidence that CPU contention never occurred. Within a cgroup, CPU `full` can have meaning when runnable group work cannot execute because outside work consumes CPU or the group is throttled. Even then, it does not independently identify the reason. The cgroup may have a CPU limit, an ancestor restriction, or competing demand; reuse lesson 24.

### 3.2 A simple timeline (SIMULATED, single-CPU teaching model)

```text
Window: 10 s
0          2          4          6          8         10
|----------|----------|----------|----------|----------|
                [ some: 0.30 s ]
                [full: 0.02 s] (within some)
```

This schematic illustrates nested stall conditions, not a measured trace or an exact multicore reconstruction. The accounted interval is 10 s; if cumulative `some` increases by 0.30 s and `full` by 0.02 s, the resulting fractions are 3% and 0.2%. They must not be added to obtain 3.2%: `full` is already included in the relevant `some` category. CPU, memory and I/O conditions may overlap too. Do not sum their percentages as if they were mutually exclusive categories of elapsed time.

## 4. Interfaces, reporting fields and version awareness

| Scope | CPU | Memory | I/O |
|---|---|---|---|
| Visible system | `/proc/pressure/cpu` | `/proc/pressure/memory` | `/proc/pressure/io` |
| Verified own cgroup v2 directory | `cpu.pressure` | `memory.pressure` | `io.pressure` |

These kernel interfaces are virtual files, not historical log archives. An interface may be missing, inaccessible, disabled or filtered by virtualization. PSI originated in Linux 4.20; configuration, boot-time enablement and vendor backports affect support. The `CONFIG_PSI` kernel option and PSI boot policy are relevant, but a version number alone does not establish availability. Some kernels provide `cgroup.pressure` to expose/control accounting for a particular cgroup; reading it is allowed here, writing it is not. Its setting is not inherited as an on/off state by descendants. A missing control file on an older kernel does not itself establish disabled PSI. Use version-specific documentation and positive evidence rather than guessing. Cgroup v1/hybrid layouts are outside this lesson's collection helper.

Read the system interfaces individually in an admitted private environment only. The following are inspection commands, not permission to run on production or shared hosts:

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

Record each command's status separately. If one fails, do not silently pipe its empty output into a program that manufactures zeros. The guided script below handles each file separately and checks authorization before collection. For the cgroup files, reuse the mapping procedure of lesson 24; never assume `/sys/fs/cgroup` is the workload's group. Namespace and mount roots can change the view. A cgroup aggregate may include descendants and unrelated work admitted into the same group, so it is not an individual PID report. The visible system may be wider than the group and not necessarily the physical host. Avoid publishing raw membership lists or machine identifiers.

**SIMULATED format example — memory, not an actual read:**

```text
some avg10=1.25 avg60=0.50 avg300=0.10 total=1000000
full avg10=0.25 avg60=0.10 avg300=0.00 total=100000
```

| Field | Unit | Interpretation |
|---|---|---|
| `some` | row category | partial-or-greater resource-stall accounting |
| `full` | row category | full-stall accounting where defined |
| `avg10` | % | short-horizon decaying average, nominal 10 s |
| `avg60` | % | medium-horizon decaying average, nominal 60 s |
| `avg300` | % | long-horizon decaying average, nominal 300 s |
| `total` | µs | cumulative normalized stall time for the row and scope |

`avg10=1.25` means a reported 1.25 percent short-horizon trend, not 1.25 seconds, 125% or 1.25 stalled processes. The averages use exponential decay in the kernel; they are not exact sliding arithmetic means of the previous 10, 60 or 300 seconds. Following a burst, the short trend usually reacts and recovers sooner than the long trend. They may differ even at the same endpoint. `avg300=0.00` can be a rounded small value. `total` is cumulative within the life of that accounting scope, not a percentage and not guaranteed to span a previous boot or deleted/recreated cgroup. It is not a sum of every task's individual stall time.

Advanced awareness: PSI supports threshold notifications through a trigger associated with an opened file descriptor. This involves writing a trigger specification and waiting for events. No triggers, kernel settings or cgroup settings may be written in this lesson. Polling is only conceptual here. Repeated reads also have overhead; use bounded sampling rather than tight loops.

## 5. Calculate interval pressure correctly

Choose two readings of the same resource, row, scope and accounting lifetime. Record the UTC timestamps for incident correlation and use a monotonic clock for the elapsed measurement interval. Let A and B be cumulative totals in microseconds and T be elapsed seconds.

```text
Delta_us = B - A
Delta_s  = Delta_us / 1,000,000
Interval pressure (%) = Delta_us / (T * 1,000,000) * 100
```

### 5.1 Original worked example

Memory `some` total increases from 1,000,000 to 1,300,000 µs over 10 seconds:

1. Difference: 1,300,000 − 1,000,000 = 300,000 µs.
2. Convert: 300,000 / 1,000,000 = 0.30 s.
3. Normalize: 0.30 / 10 × 100 = **3%**.

For `full`, 100,000 → 120,000 µs means 20,000 µs = 0.02 s; 0.02 / 10 × 100 = **0.2%**. The difference 3 − 0.2 = 2.8 percentage points describes the difference between the two comparable normalized fractions, not a reconstructed task timeline. The latest `avg10` need not equal 3% because it follows a different smoothing and sampling procedure.

A separate SIMULATED interval: 250,000 µs over 2 s = 12.5%. Another: 1,200,000 µs over 60 s = 2%. A 400,000 µs increase over 2 s = 20%; the absolute delta alone cannot determine pressure without a denominator. Never divide by CPU count again: PSI already normalizes the accounting.

### 5.2 Validation before publishing a rate

- Compare the same file identity, group, resource and row across endpoints. Check that the accounting has not reset, the workload was not moved and the environment did not reboot. A stable path string alone is insufficient.
- Measure a positive interval, not the nominal sleep duration. Reads occur sequentially; bracket each read with monotonic timestamps. Use the midpoint difference as an approximate interval and keep each read span. For very short intervals or slow reads, timing uncertainty may be material. Suspend or changes to time sources also require review. Do not present more digits than the evidence supports.
- A decreasing cumulative counter invalidates that comparison. Missing is unknown; zero is meaningful only when a valid supported measurement exists. System CPU full remains NA even if its raw compatibility row is zero.
- For this conservative teaching workflow, withhold ratios outside 0–100% and incompatible `full` versus `some` deltas. Sampling/accounting approximations can cause discrepancies; investigate rather than silently clamp or accuse the kernel of corruption. Independently inspect raw values and retry only in an authorized safe scope.
- The helper verifies identity at endpoints, not every possible intermediate change. A process could migrate out and back; a setting could change and return. Record any known transitions. If the scope or accounting lifetime is uncertain, withhold the rate even when the code prints one.

## 6. Diagnose CPU, memory and I/O pressure with independent evidence

| Resource | PSI lead | Useful independent observations | Competing explanations and checks |
|---|---|---|---|
| CPU | ready work delayed | `vmstat` r; per-CPU execution from mpstat; owned-task CPU and waits; `cpu.max`, `cpu.stat`, affinity; workload progress | quota/ancestor throttling, restricted CPUs, competing tasks, serial phase; match the time scope |
| Memory | qualifying reclaim or memory-related stalls | `memory.current`, `memory.events`, `memory.high`, `memory.max`; `vmstat` si/so; memory availability, process faults, workload progress | cgroup-specific reclaim, file cache, allocation bursts, swap, leaks; rising charges alone don't prove leaks |
| I/O | qualifying I/O waits | selected-device `iostat` await, queue depth, rates; owned `pidstat -d`; vmstat b and block rates; application stage timestamps | local storage, filesystem, remote backed I/O, writeback, mapping error; verify affected backing layer |

A low CPU `some` value is not proof of an efficient application: a serial loop, external network wait, locks, GPU compute or lack of incoming requests could produce low pressure and low progress. A high system PSI does not identify which workload suffers. A high cgroup PSI does not establish a particular task, file or device. Use owned-task evidence and scope-aware correlation.

For correlation in a permitted disposable environment, reuse bounded commands rather than collecting all PIDs or all devices: `vmstat 1 4` (ignore first since-boot rates when comparing intervals; process/memory gauges are snapshots); `mpstat -P ALL 1 3`; `pidstat -u -r -d -p "$owned_pid" 1 3` only after identity and ownership verification; `iostat -x -y "$device" 1 3` only for an independently mapped and authorized device. The variables denote validated targets from the prerequisite labs, not literal paths to guess. If utilities are absent, use the corresponding earlier fallback or label unavailable. These commands are sequential unless you explicitly establish aligned measurement windows; a later diagnostic observation does not prove what happened earlier. No arbitrary process search is required. `uptime` load averages have a different horizon and unit than PSI, and blocked/uninterruptible tasks are not exclusively disk I/O. `vmstat wa` is CPU accounting, not PSI I/O or request latency.

## 7. Laboratory admission and safety

Use an ordinary-user shell in an admitted disposable Linux VM or equivalent authorized sandbox. Both the visible system aggregates and the collector's own cgroup must be within the approved inspection scope. No production, shared tenant or third-party resource data. If only a group is authorized, do not run this combined collector; analyze supplied offline data instead or have the resource owner provide an approved scoped report. Do not install packages or enable PSI to force a result. Do not use sudo, modify sysfs/procfs, register pressure triggers, change cgroup limits or CPU affinity, create pressure, fill memory or storage, initiate swapping, kill jobs, or disable security controls. Do not inspect unrelated process arguments, file descriptors or logs. Stop if scope, ownership, permissions or system responsiveness are uncertain.

The following helper reuses the narrow mount and membership verification approach from lesson 24. It intentionally supports a single unified v2 mount with simple canonical paths, ordinary process membership and matching mount identity. It refuses ambiguous encodings and mappings rather than traversing arbitrary paths. Reads are bounded to 4 KiB per PSI file and limited for metadata. The only timed operation is a one-second ordinary sleep; it is a sampling delay, not simulated memory or disk pressure. No fixture files are created by the collector. The timeout supervises only the owned Python child; it is not a guarantee against uninterruptible kernel waits. A timeout or interruption yields incomplete evidence. No background collector remains after normal completion.

## 8. Guided practical — two read-only PSI snapshots

Save the following supplied helper as `inspect_psi.py` in a trusted private workspace. Python is supplied as a measurement aid; mastery of Python is not assumed at this stage. Read the comments and focus on input, validation, elapsed interval and output. The explicit `--admitted` argument asserts that you verified Section 7. The helper does not grant permission itself. It does not inspect arbitrary targets. A successful group mapping alone does not prove pressure accounting is enabled. To avoid misinterpreting a disabled group, this helper calculates group intervals only if `cgroup.pressure` reports `1` at both endpoints; a kernel without that optional control may still support PSI, but this conservative helper withholds the derived group rate until independently established. Raw readable rows are preserved.

```python
import os, sys, time, re, json
from pathlib import Path
from datetime import datetime, timezone
from fractions import Fraction

LIMIT = 65536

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

def parse_psi(text, system_cpu=False):
    rows = {}
    for line in text.splitlines():
        if not line.strip():
            raise ValueError("empty row")
        kind, *fields = line.split()
        if kind not in ('some', 'full') or kind in rows:
            raise ValueError('unknown or duplicate row')
        vals = {}
        for field in fields:
            key, value = field.split('=', 1)
            if key in vals or key not in ('avg10', 'avg60', 'avg300', 'total'):
                raise ValueError('unknown or duplicate field')
            if key == 'total':
                vals[key] = uint(value)
            else:
                if not re.fullmatch(r'[0-9]{1,3}\.[0-9]{2}', value) or Fraction(value) > 100:
                    raise ValueError('invalid percentage')
                vals[key] = value
        if set(vals) != {'avg10', 'avg60', 'avg300', 'total'}:
            raise ValueError('missing field')
        rows[kind] = vals
    if 'some' not in rows or (not system_cpu and 'full' not in rows):
        raise ValueError('missing required row')
    return rows

def interval_pct(a, b, elapsed_ns):
    if any(type(x) is not int for x in (a,b,elapsed_ns)) or not (0 <= a <= b < 2**64) or elapsed_ns <= 0:
        raise ValueError('invalid endpoints or interval')
    result = Fraction((b-a)*100000, elapsed_ns)
    if result > 100:
        raise ValueError('outside expected range; review timing/accounting')
    return result

def group_state(fd):
    try:
        state = bounded('cgroup.pressure', fd).strip()
        if state not in ('0','1'):
            raise ValueError('unrecognized state')
        return state
    except (OSError, ValueError):
        return 'unknown'

def read_sample(path, directory=None, system_cpu=False):
    start = time.monotonic_ns()
    utc = datetime.now(timezone.utc).isoformat()
    try:
        fd = os.open(path, os.O_RDONLY | os.O_CLOEXEC | os.O_NOFOLLOW,
                     dir_fd=directory)
        with os.fdopen(fd, 'rb') as stream:
            st = os.fstat(stream.fileno())
            data = stream.read(4097)
        if len(data) > 4096:
            raise ValueError('PSI read cap exceeded')
        rows = parse_psi(data.decode('ascii'), system_cpu)
        payload = {'rows': rows, 'identity': [st.st_dev, st.st_ino]}
    except (OSError, ValueError) as exc:
        payload = {'unavailable': type(exc).__name__}
    end = time.monotonic_ns()
    return dict(payload, utc=utc, mid_ns=(start+end)//2, span_ns=end-start)

def compare(a, b, system_cpu=False, enabled=True):
    if 'rows' not in a or 'rows' not in b:
        return {'status':'UNAVAILABLE'}
    if a['identity'] != b['identity'] or not enabled:
        return {'status':'WITHHELD: identity or accounting state'}
    elapsed = b['mid_ns']-a['mid_ns']
    if elapsed <= 0:
        return {'status':'WITHHELD: timing'}
    values = {}
    for kind in ('some','full'):
        if kind == 'full' and system_cpu:
            values[kind] = 'NA: system CPU full undefined'
            continue
        if kind not in a['rows'] or kind not in b['rows']:
            values[kind] = 'NA: missing row'
            continue
        try:
            values[kind] = interval_pct(a['rows'][kind]['total'], b['rows'][kind]['total'], elapsed)
        except ValueError:
            values[kind] = 'NA: review counter or interval'
    if isinstance(values['some'], Fraction) and isinstance(values['full'], Fraction) and values['full'] > values['some']:
        return {'status':'WITHHELD: full delta exceeds some delta'}
    return {'status':'CALCULATED' if all(isinstance(v,Fraction) or v == 'NA: system CPU full undefined' for v in values.values()) else 'PARTIAL',
            'elapsed_ns':elapsed, 'percent_approx':{k: f'{float(v):.6f}' if isinstance(v,Fraction) else v for k,v in values.items()}}

def main():
    if os.geteuid() == 0 or sys.argv[1:] != ['--admitted']:
        print('REFUSED: ordinary user, authorized system and own group required')
        return 2
    fd = None
    mapping = None
    group_error = None
    try:
        try:
            membership = bounded('/proc/self/cgroup')
            mapping = locate(membership, bounded('/proc/self/mountinfo', limit=1048576))
            fd = os.open(mapping[1], os.O_RDONLY | os.O_DIRECTORY | os.O_CLOEXEC | os.O_NOFOLLOW)
            verify(fd, mapping)
        except (OSError, ValueError, IndexError) as exc:
            group_error = type(exc).__name__
            if fd is not None:
                os.close(fd)
                fd = None
        def snapshot():
            if fd is not None:
                verify(fd, mapping)
            state = group_state(fd) if fd is not None else 'unknown'
            result = {}
            for r in ('cpu','memory','io'):
                result['system.'+r] = read_sample('/proc/pressure/'+r, system_cpu=(r=='cpu'))
                result['group.'+r] = (read_sample(r+'.pressure', fd) if fd is not None
                                       else {'unavailable':'mapping not confirmed'})
            if fd is not None:
                verify(fd, mapping)
            return result, state
        a, sa = snapshot()
        time.sleep(1)
        b, sb = snapshot()
        if fd is not None:
            verify(fd, mapping)
            if bounded('/proc/self/cgroup') != membership or locate(membership, bounded('/proc/self/mountinfo', limit=1048576)) != mapping:
                raise ValueError('membership changed')
        results = {k:compare(a[k],b[k], k=='system.cpu',
                            not k.startswith('group.') or (sa==sb=='1')) for k in a}
        # No mount paths, inode numbers or other PID values in report.
        for snap in (a,b):
            for row in snap.values():
                row.pop('identity',None)
        print(json.dumps({'scope':'visible system and verified own v2 group (if mapped)',
                          'group_mapping':'confirmed' if fd is not None else group_error,
                          'group_accounting':[sa,sb], 'A':a,'B':b,'intervals':results},indent=2))
        return 0 if all(v['status']=='CALCULATED' for v in results.values()) else 3
    except (OSError, ValueError, IndexError) as exc:
        print('BLOCKED: scope or collection failed:',type(exc).__name__)
        return 3
    finally:
        if fd is not None:
            os.close(fd)

if __name__ == '__main__':
    sys.exit(main())
```

Run from the private workspace after admission:

```bash
python3 --version
command -v timeout
LC_ALL=C timeout -k 1s 8s python3 inspect_psi.py --admitted
```

Exit 0 indicates all six comparable resource records produced the expected derived rows (system CPU full is intentionally NA). Exit 2 is refusal, 3 is partial or blocked collection, and any timeout/unexpected status is incomplete. If mapping fails, the authorized system-only observations can still be recorded; no group metric is then attributed. UTC and per-read monotonic midpoints/span are preserved, identifiers are not published. A missing file is not interpreted as zero pressure. The parser deliberately rejects unknown rows, fields and percentage formatting rather than automatically assigning new semantics; consult matching kernel documentation if the interface evolves. Do not remove these checks to force a passing result.

### 8.1 Interpret your own result

1. Record OS/kernel version (`uname -r`), environment category, Python version, command and authorization. Note whether group mapping and accounting state are confirmed.
2. Inspect both endpoint rows, their timestamps and availability. If a file is missing at either endpoint, write `UNAVAILABLE`. Do not fabricate a snapshot. If system CPU full appears, preserve its raw value and interpret as NA.
3. For a comparable pair, independently calculate the delta in microseconds, then elapsed seconds from the midpoint difference in nanoseconds (divide by 1e9). Apply the formula in Section 5. Compare rounded results to the script. Note timing uncertainty and sequential scope reads. `group_accounting=unknown` means the helper withholds group ratios; investigate documentation without modifying the system.
4. Compare `avg10`, `avg60`, `avg300` only as smoothed trends. Do not subtract two averages and call it stall time. A valid zero delta means no increase in that accounted total in this sample, not proof of a healthy application or every CPU being idle.
5. If you have an approved ordinary workload, record correct output count and elapsed interval independently using existing logs or application timing, not by creating a demanding workload. If no workload is running, progress is unknown/not applicable. Keep subsequent `vmstat`, `pidstat` or device data separate unless their windows align. State one plausible hypothesis and one competing explanation with the evidence needed to distinguish them.
6. Complete the evidence worksheet and end the collection. No resource settings should have changed; no generated fixture or background process needs removal. If live PSI is absent, complete the offline practical next; retain the live item as pending, not passed.

## 9. Guided offline practical — original Fixture B

The next block is the exact original roadmap Fixture B. It is SIMULATED, not observed. Reuse the quota and memory calculations from lesson 24; now focus on the PSI values.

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

### 9.1 Worked interpretation

| Metric | Calculation | CALCULATED (simulated inputs) |
|---|---|---|
| CPU equivalent ceiling | 50,000 / 100,000 | 0.5 CPU |
| Counted throttled periods | (20−10)/(120−100) × 100 | 50% |
| Memory charge | 402,653,184 / 1,048,576 → 469,762,048 / 1,048,576 | 384 → 448 MiB |
| Configured memory ceiling | 536,870,912 / 1,048,576 | 512 MiB |
| Nominal margin at B | 512 − 448 | 64 MiB |
| Charge relative to ceiling | 448 / 512 × 100 | 87.5% |
| New `high` events | 8 − 3 | 5 |
| New `max`, `oom`, `oom_kill` events | each endpoint difference | 0 each |
| Memory `some` | (1,300,000 − 1,000,000) / 10,000,000 × 100 | 3% |
| Memory `full` | (120,000 − 100,000) / 10,000,000 × 100 | 0.2% |

Interpretation: CPU quota enforcement and memory stalls are two separate leads. The memory high-event increase and pressure support a reclaim/limit-related hypothesis, but the specific `memory.high` value, actual workload progress, process behavior, reclaim source and affected request are not supplied. The 50% value refers to the 20 **counted** periods, not all nominal 100 periods in ten seconds, and not 50% CPU time or lost throughput. No new OOM kill is recorded. Do not infer a host-wide memory shortage, a leak or guaranteed allocatable memory. The original fixture provides no CPU or I/O PSI, no avg10/60/300 and no workload output count. Record these as unknown. A group may be delayed even if host averages are low. If `oom_kill` were increased by one in a separate hypothetical variation, obtain time-aligned authorized victim/process identity, group accounting and event/log evidence to distinguish local and global OOM; do not infer local-limit cause from the victim counter alone.

### 9.2 Optional supplied calculator

The calculator reproduces the original arithmetic using rational numbers, rejecting invalid counters or elapsed duration instead of returning a made-up ratio. It does not read the live system. Save as `fixture_b_psi.py`, then run `python3 fixture_b_psi.py` as an ordinary user. Compare its output with your manual calculations. This is actual execution of simulated inputs, not live observation.

```python
from fractions import Fraction

def pct(a, b, seconds):
    if type(a) is not int or type(b) is not int or not 0 <= a <= b < 2**64:
        raise ValueError('invalid counter endpoints')
    if not isinstance(seconds, Fraction) or seconds <= 0:
        raise ValueError('positive Fraction duration required')
    result = Fraction(b-a, 10000) / seconds
    if result > 100:
        raise ValueError('outside expected range')
    return result

def analyze(some, full, seconds):
    s = pct(*some, seconds)
    f = pct(*full, seconds)
    if f > s:
        raise ValueError('incompatible some/full deltas')
    return s, f

if __name__ == '__main__':
    s,f = analyze((1000000,1300000),(100000,120000),Fraction(10))
    print('SIMULATED Fixture B: CALCULATED')
    print(f'memory some={float(s):.2f}%; memory full={float(f):.2f}%')
    print('quota CPU equivalents:', Fraction(50000,100000))
    print('counted throttled periods:', Fraction(20-10,120-100)*100, '%')
    print('memory charge MiB:', 402653184//2**20, '->',469762048//2**20)
    print('nominal margin MiB:', (536870912-469762048)//2**20)
    print('new high events:',8-3,'; new oom_kill events:',0-0)
    print('actual application progress and root cause: UNKNOWN')
```

Expected output includes `memory some=3.00%; memory full=0.20%`, quota `1/2`, 50% counted throttled periods, memory 384 → 448 MiB, nominal margin 64 MiB, five new high events and zero new OOM kills. Application progress and root cause remain UNKNOWN. The code's conservative rejection criteria apply to this idealized fixture; in a live system, reject incompatible samples and investigate timing/accounting rather than silently clamping.

## 10. Six diagnostic case studies — SIMULATED

These independent teaching scenarios are not historical observations. Interpret each within its own matched measurement scope; none is a prescription for unsafe experimentation.

| Case | Evidence | Candidate hypothesis | Competing hypothesis and discriminating evidence |
|---|---|---|---|
| 1 — CPU-constrained inference | Host CPU 40%, group CPU `some` 20%, group `full` 5%; request throughput falls from 100 to 70/s | Group runnable work delayed by quota or competition | Confirm group/ancestor `cpu.max` and `cpu.stat` deltas, affinity and owned workers; request arrival patterns may have changed |
| 2 — memory reclaim in training | Fixture B memory `some` 3%, `full` 0.2%; five high events | Reclaim/limit-related delay | Check `memory.high`, group membership, memory composition, process faults and aligned step latency; data-loading phase may explain slowdown |
| 3 — I/O latency | Group I/O `some` 12.5%, `full` 4%; mapped device await rises, progress drops | Storage-related waiting | Validate device mapping and queue/rate; remote filesystem or writeback can be involved; inspect authorized task I/O counters |
| 4 — high productive CPU usage | CPU execution 95%; system CPU `some` 0.5%; fixed work completed correctly | Efficient CPU use for current demand | A small affinity-constrained subgroup may be delayed; check per-CPU and group evidence before declaring health |
| 5 — short burst | Same-scope memory total rises by 1.2 s across 60 s, interval 2%; avg10 at B is 0.20% | Earlier burst or brief delays are possible | Need higher-resolution, safely bounded observations and progress timestamps; averages cannot recover exact burst time |
| 6 — low pressure, slow accelerator pipeline | CPU/memory/I/O PSI all low in observed scope, training progress falls | Delay may be outside PSI's measured conditions | Compare data-loader, network, GPU runtime, synchronization and work correctness; verify scope and sampling gaps before excluding resource bottlenecks |

For Case 1 the drop is (100−70)/100 × 100 = 30%; the old/new throughput ratio is 100/70 ≈ 1.43. Neither follows from the PSI percentage. CPU throttling and external competition can coexist. For Case 3, a 250,000 µs delta over 2 s gives 12.5% (additional synthetic inputs). There is no direct formula to convert that percentage into mean disk service time or IOPS. For Case 4, 95% execution and 0.5% CPU pressure use different denominators and semantics. Do not subtract one from the other. In Case 5, the printed average can be low after the event has decayed; a cumulative delta can expose delay integrated over the longer chosen interval. A missing interval is not zero; the interval calculation is valid only for comparable endpoints.

## 11. Incident workflow, evidence documentation and engineering decisions

1. Define the incident: expected versus actual latency, throughput or training step progress, fixed input and correctness criteria. Record a UTC window and affected workload scope. Start with evidence, not a guess about CPU or disk.
2. Check metric availability and capture a baseline matched to workload phase. Compare same resource, group, accounting lifetime and duration. Never assume the visible system equals the physical host. Do not treat a missing kernel interface as a successful health check.
3. Observe PSI together with independent measurements. Use the cgroup quota/limit counters, `vmstat`, per-task or device metrics only within their approved scope. Identify whether the relevant workload's progress actually changed in the same interval. If a measurement is later or has a different averaging horizon, state that limitation.
4. Write a testable hypothesis and alternative. Example: the group cannot obtain enough CPU execution because a local quota is frequently exhausted; a competing hypothesis is shared ancestor or eligible CPU contention. Evidence required includes counted throttling deltas, workload CPU demand and task eligibility. These are not an instruction to change quota.
5. Choose a safe next diagnostic test, such as an owner-supplied aligned metric sample or comparison of equivalent known-good runs. For a production remedy (resource request adjustment, workload scheduling, batch-size reduction or storage escalation), obtain authorization, define rollback and verify workload correctness plus repeatable progress before/after. Avoid automatic scaling, forced OOM, cache drops, arbitrary service restarts or pressure thresholds that trigger destructive action. A single high PSI observation is not sufficient for those decisions.
6. Record outcome as VERIFIED FINDING only when scope, timing and independent evidence establish the specific claim; otherwise HYPOTHESIS, BLOCKED or PENDING. Keep simulated cases apart from observed environment data.

### Evidence worksheet (fill in, not a pre-completed result)

| Field | Required record |
|---|---|
| Evidence class | OBSERVED / SIMULATED / CALCULATED / HYPOTHESIS / PENDING / BLOCKED |
| Scope and admission | authorized environment category, system view or verified group, owner/task scope |
| Tool/kernel versions | kernel release, Python or other collector version |
| Timing | UTC A/B, monotonic endpoints or midpoint difference, per-read span, interval uncertainty |
| Metric | resource, some/full, exact field names, units, raw values or missing reason |
| Accounting continuity | identity, scope, enabled status, known migrations/reboots/resets |
| Derived result | formula, numerator, denominator, rounded value or NA; separate avg10/60/300 |
| Workload progress | correct count/hash or latency, matching window, independent source or unknown |
| Other evidence | cgroup, vmstat, device/task observations, time and scope caveats |
| Reasoning | candidate cause, competing hypothesis, discriminating next observation |
| Safety | no policy changes, no deliberate pressure, exit status, any unresolved cleanup |

### Engineering trade-offs and cost

PSI helps allocate capacity based on actual resource contention rather than overprovisioning based only on occupancy. However, CPU, memory and I/O pressure are not directly convertible to cloud cost, tokens/s or inference latency. A monitoring system has overhead: more scopes, shorter sampling intervals, frequent reads and deeper cgroup hierarchies can increase accounting and collection cost. Choose a frequency according to the diagnostic question, not a universal setting. Capture an incident's short-lived spikes with safe bounded measurements where justified; longer collection improves trend context but consumes retention space and may hide peaks. Do not implement an enterprise monitoring pipeline in this lesson. Later lessons reuse these measurements for ML performance diagnosis and resource management. The current exercises require no paid APIs, GPU, added hardware or deliberately generated load.

## 12. Common mistakes and corrections

| Mistake | Correct interpretation |
|---|---|
| `memory some=30%` means 30% of RAM used | It is a normalized memory stall fraction/trend, not occupancy |
| Sum `some` and `full` | Full is a subset in the conceptual model, not additional pressure |
| Sum all three resource percentages | Resource stall accounting can overlap |
| System CPU full is zero, so CPU is healthy | System CPU full is undefined and reported as compatibility zero or omitted |
| Multiply PSI by CPU or task count | PSI is already aggregated and normalized, not individual task delay |
| `avg10` is an exact last-ten-second arithmetic mean | It is a decaying trend; use total deltas for a custom interval |
| `total` is a percentage | It is cumulative microseconds |
| `total=0` for a missing interface | Record unavailable, not zero |
| Same directory string means same group lifetime | Verify mapping and identity, detect changes and resets |
| `sleep 1` gives exactly one second elapsed | Measure monotonic interval and account for read spans |
| `wa` and I/O pressure measure the same thing | CPU iowait and normalized task-stall accounting differ |
| Zero PSI implies no application problem | Locks, network, GPU or serial work can still limit progress |
| High memory PSI proves a leak or OOM | Reclaim and stalls are leads, not leak or OOM evidence |
| Clear security restrictions or write triggers to get metrics | Keep read-only scope and use offline data if unavailable |

## 13. Eight independent exercises

Attempt without the supplied answer guide first. Use only simulated data or your admitted read-only collector; no workload stress or host changes.

1. Explain CPU utilization, load average and CPU PSI to a new teammate. Give a case where CPU execution is high but pressure low, and a case where host execution is moderate but group pressure high.
2. Parse the simulated memory row in Section 4. State units for all fields and why `avg10` may not match the next ten-second calculation. Explain system CPU full on old/new kernels.
3. Calculate interval `some` from 1,000,000 → 1,250,000 µs over 2 s, and `full` from 50,000 → 70,000 µs over the same interval. Explain whether addition is appropriate.
4. Given 4,000 → 3,000 µs, a missing full row and a 0 s elapsed interval, describe separate validity failures. Do not publish a pressure rate. Also explain what a supported unchanged counter means.
5. Analyze exact Fixture B without the calculator. Reconstruct both PSI percentages, throttled-period ratio, nominal memory margin and new OOM-kill count. State two important unknowns.
6. A group reports CPU `some` 20%, CPU `full` 10%, host CPU execution 40%. Explain two competing causes and a scoped verification plan. Do not modify quota.
7. System I/O PSI rises while `iostat` for one device reports low latency. Explain why these are not necessarily contradictory; specify which identity and time-window checks are required before reaching a conclusion.
8. Run the admitted read-only practical or use the exact offline fixture. Produce the worksheet with one independently recalculated metric, one competing hypothesis, an explicit availability report and a safe next observation. Explain the multicore weighting caveat and why `full` need not represent a literal global stop of all tasks.

### Answer guide

1. Utilization measures execution relative to capacity, load counts demand in runnable/uninterruptible states, PSI measures normalized resource-related delay. One productive task per CPU may produce high utilization with little contention; a quota-limited cgroup may be delayed on otherwise idle host capacity.
2. avg values are percent trend estimates, total is µs. They decay rather than being exact arithmetic windows. System CPU full is meaningless; zero on supporting versions since 5.13 is compatibility, and older interfaces may omit it.
3. 250,000 / 2,000,000 × 100 = 12.5%; 20,000 / 2,000,000 × 100 = 1%. Do not add; the full subset is already covered by some. The 11.5 percentage-point difference is a difference of normalized fractions.
4. Decreasing total, missing required row and nonpositive denominator each invalidate the relevant comparison. A valid unchanged counter has zero accounted increase over that supported interval, not universal absence of contention.
5. 3% some, 0.2% full, 50% counted throttled periods, 64 MiB nominal margin, zero new recorded kills. Unknowns include workload progress, CPU/I/O pressure, the source of reclaim and specific request impact.
6. Quota/ancestor throttling or competition for eligible CPUs. Verify membership, CPU quota and throttling deltas, task CPU/affinity and workload progress, with equivalent intervals. No conclusion about CPU utilization or lost throughput from 20% alone.
7. The selected device may be unrelated to the affected work, or storage/remote filesystem behavior may lie outside its counters. Compare aligned intervals, resource scope, correct backing-device mapping and owned task/application observations.
8. Accept an honest blocked live outcome plus accurate simulated analysis; live mastery remains pending. Multicore accounting combines per-CPU states using weighting. It is not simply a global stopwatch, nor a sum of all per-task waits. The worksheet must not invent timestamps or metric values for missing interfaces.

## 14. Mastery verification and downstream transition

A learner passes the conceptual gate by accurately defining all fields and scopes, explaining CPU full and multicore normalization, identifying the three pressure resources, calculating at least two comparable intervals manually, and presenting a plausible alternative to a pressure-based diagnosis. For the practical gate, demonstrate an admitted live read of the supported interfaces, record missing/disabled fields, independently reconcile at least one valid interval and connect it to independent progress/resource evidence without inventing a cause. If the environment lacks PSI, pass the offline analytical gate separately but keep live demonstration PENDING. Never induce stalls just to satisfy an assessment. Revisit lessons 03, 11 and 24 if the scope, counter, quota or denominator explanations are weak. Complete all eight exercises and defend the interpretation without relying solely on the calculator. Design completion is not learner mastery.

Next scheduled lesson (29/66): `../SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`. Accelerator utilization introduces different denominators and visibility limits; PSI does not measure GPU stalls directly. The resource-bottleneck, OOM, high-load and training/inference diagnosis lessons later combine PSI with progress, cgroup, task and device evidence. Do not advance until instructed.
