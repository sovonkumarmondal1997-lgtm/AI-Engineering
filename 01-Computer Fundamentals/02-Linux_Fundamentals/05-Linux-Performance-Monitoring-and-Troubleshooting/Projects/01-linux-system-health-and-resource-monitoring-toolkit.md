# Project 01 — Linux System Health and Resource Monitoring Toolkit

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Projects/`  
**Scheduled file:** 56/66  
**Version:** 1.0 — review candidate; freeze withheld.  
**Estimated active work:** 4–6 hours, excluding admission, remediation and optional equipment checks.  
**Required equipment:** an admitted ordinary-user Linux lab, Bash, standard utilities; no paid services or GPU required.

## 1. Engineering problem and learning objectives

An engineer receives a report that a Linux workload seems slow. A single screenshot of `top` cannot establish why. Build a small, reproducible collector that captures bounded resource observations, distinguishes scopes, flags unavailable measurements, and creates evidence that another engineer can inspect. The toolkit is a **point-in-time diagnostic aid**, not an always-running monitoring service, universal health score, production readiness certificate, or autonomous remediator.

You will learn to translate a diagnostic question into a measurement contract, select read-only data sources, compose Bash adapters, validate counters and structured output, create an immutable-by-convention run bundle, compare baselines, and defend a finding using independent evidence. Success means that a failure is explicit and that a previous valid report survives an unsuccessful collection. A green process exit alone is not evidence that a host is healthy.

### Prerequisite admission

Reuse SC01–SC08 for measurements, process state, CPU and memory, I/O, hardware, tracing awareness, cgroups, PSI and GPU. Reuse Labs 01, 03, 04 and 06 for baseline, owned process lifecycle, file descriptors/capacity and optional accelerators; SC09–SC12 support interpretation and incident reasoning. From module 01 reuse quoting, exit status, redirection and traps; module 02 permissions, filesystems, procfs and limits; module 03 structured processing and staging; module 04 scoped interface counters. Revisit the specific preceding lesson if you cannot explain the items below.

| Admission question | Required answer or demonstration |
|---|---|
| Why do two CPU counters require two samples? | Counters accumulate since boot; subtract comparable snapshots. |
| Why can a container report more CPUs than its entitlement? | Visible procfs, affinity and quota can differ. |
| What does `MemAvailable` measure? | A kernel estimate of memory available for starting new applications without swapping, not a guarantee or cgroup headroom. |
| What happens to a deleted open file? | Space can remain allocated until the last reference closes. |
| What does an unavailable metric mean? | Unknown, not zero or healthy. |
| Can you use `kill` on an arbitrary PID? | No; only verified owned child under admission and cleanup contract. |
| What does a valid report prove? | Schema/evidence contract satisfied; not service health or causal attribution. |

Record pass, remediation or pending for each. Prior files being designed does not demonstrate learner mastery. The stage G3 safety and G4 live-lab veto gates remain binding. Conceptual and fixture work can proceed while live admission is pending; live mastery cannot.

## 2. Safety and workload budget (mandatory)

Use a disposable local Ubuntu LTS VM under ordinary user with approved private Linux-side storage and recovery console. Native Linux/WSL2/container may support read-only checks, but scope must be recorded. Do not use a shared host simply because it is reachable. Confirm explicit authorization for the workspace, proc view, loopback and any optional device/process. No root/sudo, package installation by script, network outside loopback, real service changes, writes to proc/sysfs/cgroup, raw-device access, hardware control or deliberately induced exhaustion. Do not read full process command lines, other users' logs or descriptors, environment variables, identifiers or secrets.

Preflight in the approved local directory: `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`. Verify owner approval, CPU/memory/cgroup headroom, >64 MiB free, >100 available inodes, and a responsive console. If any resource view is unknown, stop live execution. Use the tighter owner limits: 1-second nominal sampling interval, 1–3 interval pairs, one collector group at a time, ≤3 repeated trials; each synthetic worker (optional) ≤3 s nominal, watchdog ≤5 s, ≤8 MiB active input and ≤8 MiB total evidence. No sustained workload, GPU benchmark or stress tool. The example collector uses 3-second per-adapter timeout plus 1-second escalation and per-output file-size cap; these are not hard guarantees against uninterruptible I/O. The overall manual admission cap is 60 seconds per invocation; abort if exceeded. Stop on unexpected resource pressure, thermal warning, permission denial, identity change, exposure of unrelated data, errors or loss of responsiveness. Record stop reason. Never bypass controls to complete an optional adapter.

Private evidence is not a public artifact: redact manually before sharing; hashes detect changes, not truth or confidentiality. Keep a separate disclosure-safe copy with a separate manifest. Any path, device or interface shown as a placeholder must be verified first.

## 3. Requirements and architecture

| ID | Requirement | Acceptance |
|---|---|---|
| F01 | fixed scoped inputs, no arbitrary shell commands | only `--count 1`, `2`, `3`; loopback, current filesystem, proc view |
| F02 | CPU, memory, filesystem blocks/inodes and network metrics | required fields present for each requested window and snapshot |
| F03 | optional topology, load, paging, PSI, process, disk, cgroup, GPU and health diagnostics | supported values or explicit gap; no fictitious zeros |
| F04 | bounded command composition and status logging | stdout/stderr separated, UTC times and exit codes, finite sample count |
| F05 | normalized records and trustworthy calculation | explicit units/scopes, reset/malformed rejection, evidence IDs |
| F06 | transactional publication | staged validation, checksum, unique report, previous valid pointer preserved on required failure |
| F07 | meaningful interpretation | repeated comparable baseline; configurable workload-specific diagnostic rules and evidence |
| N01 | security and resource safety | no privilege escalation, no unrelated data, finite evidence and commands |
| N02 | maintainability and portability | small adapter functions, dependency matrix and documented unsupported features |
| N03 | reproducibility | recorded versions, configuration, inputs, command status, actual times and independent tests |

```text
Approved local workspace + explicit scope + finite count
                     |
              Input/admission checks
                     |
     +---------------+------------------+
     | kernel proc/sysfs | GNU tools    | optional adapters
     +---------------+------------------+
                     |
     private stdout/stderr + status/time ledger
                     |
          paired counter calculation / gauge parsing
                     |
       metric records + missing/unsupported statuses
                     |
       schema/required-ID checks + digest + report
                     |
         unique run directory (same filesystem rename)
                     |
     required success? -- yes --> replace latest-valid pointer
          | no
     partial run retained privately; previous pointer unchanged
```

An adapter translates one bounded source into a small known shape. The data source, parser and report are separate so that a missing tool or a counter reset cannot silently become a measurement. This is deliberately not a daemon, time-series database, alerting platform, Kubernetes operator or exporter.

### Metric contract

Each CSV row has exactly nine fields: `timestamp,scope,metric,value,unit,window,source,status,evidence_id`. No embedded commas or free-form user input in normalized records. Timestamp is row emission time in UTC, not the precise sampling instant; use raw snapshot uptime and command start/end times to correlate. `ok` means usable within its stated scope, not healthy. Non-success rows have empty value. A partial report is not promoted. Evidence IDs unique within a run; `delta1-cpu`, `delta1-rx` and `delta1-tx` refer to raw `delta1` output and `a1`/`b1`; `mem-*` refers to `mem`, `fs-*` to its filesystem adapter. `optional-*` records a gap, not a raw capture. `commands.csv` records command IDs, start/end UTC, exit, classification. Keep the reviewed command definition in the toolkit source; archive its checksum with each learner run.

| Metric | Scope and unit | Interpretation and limits |
|---|---|---|
| CPU execution share | aggregate visible `/proc/stat`, % of accounted tick delta | user+nice+system+irq+softirq; idle, iowait and steal excluded from numerator; guest fields already included in user/nice. Not throughput or guaranteed allocated capacity. |
| Receive/transmit rate | visible `lo` interface, decimal Mbit/s | cumulative bytes difference ×8 / elapsed / 1e6; each direction separate, not external traffic, link speed or goodput. |
| MemTotal / MemAvailable | proc view, KiB (kernel kB fields) | capacity and availability estimate; may be host/VM rather than cgroup. |
| SwapTotal / SwapFree | proc view, KiB | allocation = total − free; allocated swap does not imply active swapping. |
| pswpin / pswpout | proc view, pages since boot | subtract aligned pairs for pages/s; page size may vary; no rate from one snapshot. |
| blocks / inodes total, used, available | workspace filesystem, KiB / count | block reserve means used + available need not equal total; inode reporting may be unsupported. |
| load1 | proc view, tasks (smoothed 1-min load) | runnable and uninterruptible tasks; not CPU percent. |
| psi_*_some | visible PSI, % over avg10 | share of time at least some tasks stalled for that resource; not utilization. |
| available_cpu_count | collector process view, count | `nproc` semantics version/environment dependent; not physical cores. |

The snapshot uses `/proc/uptime` (boot-relative seconds, includes suspend on Linux) near the beginning of each short paired capture; per-field reads are sequential, not simultaneous. It is an approximation to elapsed sampling time on a non-suspending lab. Record capture duration and reject long/misaligned intervals; do not use on suspended VM or changing interface identity. Time stamps are rounded to seconds and cannot order subsecond events. A production collector would use per-source monotonic timestamps and stronger identity tracking. Precision of printed decimals is not accuracy.

### Worked examples (CALCULATED from illustrative inputs)

CPU counters: first user=100, system=100, idle=100; second user=150, system=125, idle=125, all other fields unchanged. Total delta=50+25+25=100 ticks. Execution share=(50+25)/100×100=75%. If steal increases, it contributes to denominator but not execution numerator. Reject any negative component delta (including the sometimes-decreasing iowait field) conservatively rather than hiding reset/ambiguity.

Loopback receive increases from 1,000 to 6,251,000 bytes over 1.00 s. Difference=6,250,000 B, 50,000,000 bit/s =50 Mbit/s. This does not require generating actual traffic. Swap example: 2,097,152 KiB total minus 1,572,864 KiB free =524,288 KiB used =512 MiB. If pswpout does not increase during an aligned window, these samples do not show new swap-outs; they do not prove absence of pressure. An illustrative disk interval with 100 completed reads and 500 ms summed read time gives 5 ms per read, not application p95. See SC04/SC07 before interpreting these metrics.

## 4. Build the toolkit (guided implementation)

Create a unique private workspace under the admitted local root. In a dedicated ordinary-user Bash shell:

```bash
umask 077
LAB=$(mktemp -d "$PWD/linux05-project01.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
chmod 700 .
```

Use your editor to create exactly these two files from the following code blocks. Review every line before executing. Do not paste arbitrary commands into an adapter. This small baseline implementation uses Linux procfs/sysfs and GNU `df`, `timeout`, `mv`, `stat`, Bash and AWK. Other implementations require a compatibility check. Optional diagnostics in §6 are deliberately isolated so unsupported hardware cannot block the core path.

### 4.1 Counter parser: `derive.awk`


```awk
# Input: two rows, each: uptime user nice system idle iowait irq softirq steal rx tx
function num(x) { return x ~ /^[0-9]+$/ && length(x)<=15 }
NF != 11 { bad=1; next }
{ if ($1 !~ /^[0-9]+([.][0-9]+)?$/ || length($1)>16) bad=1
  for(i=2;i<=11;i++) { if(!num($i)) bad=1; a[NR,i]=$i+0 }
  t[NR]=$1+0 }
END {
 if(NR!=2 || bad || t[2]<=t[1]) exit 2
 for(i=2;i<=11;i++) { d[i]=a[2,i]-a[1,i]; if(d[i]<0) exit 3 }
 for(i=2;i<=9;i++) total+=d[i]
 if(total<=0) exit 2
 dt=t[2]-t[1]; if(dt<0.9 || dt>2.0) exit 4
 busy=d[2]+d[3]+d[4]+d[7]+d[8]
 printf "%.6f %.6f %.6f %.6f\n",100*busy/total,8*d[10]/dt/1000000,8*d[11]/dt/1000000,dt
}
```

### 4.2 Collector: `collect.sh`

```bash
#!/usr/bin/env bash
# GNU/Linux, Bash >=4; run only inside an admitted private local workspace.
set -u
set -o pipefail
export LC_ALL=C TZ=UTC
umask 077
die() { printf '%s\n' "$*" >&2; exit 2; }
[[ $# == 2 && $1 == --count && $2 =~ ^[1-3]$ ]] || die 'usage: bash collect.sh --count 1|2|3'
count=$2
[[ $(id -u) != 0 ]] || die 'root refused'
for c in awk timeout df date sleep mktemp mv sha256sum stat mkdir id bash; do
  command -v "$c" >/dev/null || die "missing required tool: $c"
done
[[ -O . && $(stat -c %a -- .) == 700 ]] || die 'workspace must be owned mode 700'
[[ -f derive.awk && ! -L derive.awk ]] || die 'missing local reviewed derive.awk'
[[ ! -L latest-valid.txt && ( ! -e latest-valid.txt || -f latest-valid.txt ) ]] || die 'unsafe pointer'
space=$(df -Pk -- . | awk 'NR==2 {print $4}') || die 'df failed'
inodes=$(df -Pi -- . | awk 'NR==2 {print $4}') || die 'df failed'
[[ $space =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || die 'capacity unknown'
((space>65536 && inodes>100)) || die 'insufficient lab capacity'
stage=$(mktemp -d ./staging.XXXXXXXX) || die 'staging failed'
# Keep failed staging evidence private; never recursively delete it.
trap 'printf "interrupted; private staging retained: %s\n" "$stage" >&2; exit 130' INT
trap 'printf "terminated; private staging retained: %s\n" "$stage" >&2; exit 143' TERM
mkdir -- "$stage/raw" || die 'mkdir failed'
printf 'timestamp,scope,metric,value,unit,window,source,status,evidence_id\n' > "$stage/metrics.csv"
printf 'id,start_utc,end_utc,exit,classification\n' > "$stage/commands.csv"
partial=0
row() { printf '%s,%s,%s,%s,%s,%s,%s,%s,%s\n' "$(date -u +%FT%TZ)" "$@" >> "$stage/metrics.csv" || die 'write failed'; }
# Bounded foreground commands only. Limit each output file to ~64 KiB.
capture() {
  local key=$1 rc=0 start end class
  shift
  start=$(date -u +%FT%TZ)
  if ! command -v "$1" >/dev/null; then rc=127; : > "$stage/raw/$key.out"; : > "$stage/raw/$key.err"
  else (ulimit -f 64; timeout -k 1s 3s "$@") > "$stage/raw/$key.out" 2> "$stage/raw/$key.err" || rc=$?; fi
  end=$(date -u +%FT%TZ)
  case $rc in 0) class=ok;; 124|137) class=timeout_or_kill;; 127) class=missing;; 126) class=not_executable;; *) class=command_error;; esac
  printf '%s,%s,%s,%s,%s\n' "$key" "$start" "$end" "$rc" "$class" >> "$stage/commands.csv" || die 'ledger write failed'
  return "$rc"
}
# The live snapshot selects aggregate CPU and loopback only, and never collects names/addresses.
snapshot() {
  local key=$1
  capture "$key" bash -c 'set -o pipefail; read -r t rest </proc/uptime || exit 1
  read -r tag u n s i w q z st extra </proc/stat || exit 1
  [[ $tag == cpu ]] || exit 1
  read -r rx </sys/class/net/lo/statistics/rx_bytes || exit 1
  read -r tx </sys/class/net/lo/statistics/tx_bytes || exit 1
  printf "%s %s %s %s %s %s %s %s %s %s %s\n" "$t" "$u" "$n" "$s" "$i" "$w" "$q" "$z" "$st" "$rx" "$tx"'
}
missing() { row "$1" "$2" '' "$3" "$4" "$5" "$6" "$7"; }
# Gauge parsers are checked for expected shapes and units.
for ((j=1;j<=count;j++)); do
  a=a$j; b=b$j; d=delta$j
  if snapshot "$a" && sleep 1 && snapshot "$b" && capture "$d" awk -f derive.awk "$stage/raw/$a.out" "$stage/raw/$b.out" && read -r cpu rx tx dt < "$stage/raw/$d.out"; then
    row proc_view cpu_execution_share "$cpu" percent "$dt" proc_stat ok "$d-cpu"
    row netns_lo rx_rate "$rx" Mbit_per_s "$dt" sysfs ok "$d-rx"
    row netns_lo tx_rate "$tx" Mbit_per_s "$dt" sysfs ok "$d-tx"
  else
    partial=1
    missing proc_view cpu_execution_share percent interval proc_stat unavailable "$d-cpu"
    missing netns_lo rx_rate Mbit_per_s interval sysfs unavailable "$d-rx"
    missing netns_lo tx_rate Mbit_per_s interval sysfs unavailable "$d-tx"
  fi
done
if capture mem awk '/^(MemTotal|MemAvailable|SwapTotal|SwapFree):/ {if($2 !~ /^[0-9]+$/ || $3!="kB") exit 2; print $1,$2}' /proc/meminfo; then
  for name in MemTotal MemAvailable SwapTotal SwapFree; do
    val=$(awk -v k="$name:" '$1==k {v=$2;n++} END{if(n!=1)exit 2;print v}' "$stage/raw/mem.out") || val=''
    if [[ $val =~ ^[0-9]+$ ]]; then row proc_view "$name" "$val" KiB snapshot meminfo ok "mem-$name"; else partial=1; missing proc_view "$name" KiB snapshot meminfo parse_failure "mem-$name"; fi
  done
else
  partial=1; for name in MemTotal MemAvailable SwapTotal SwapFree; do missing proc_view "$name" KiB snapshot meminfo unavailable "mem-$name"; done
fi
for mode in blocks inodes; do
  if [[ $mode == blocks ]]; then opt=-Pk; unit=KiB; else opt=-Pi; unit=count; fi
  if capture "fs-$mode" bash -c 'set -o pipefail; df "$1" -- . | awk '\''NR==2 {if($2 !~ /^[0-9]+$/ || $3 !~ /^[0-9]+$/ || $4 !~ /^[0-9]+$/) exit 2; print $2,$3,$4;n++} END{if(n!=1)exit 2}'\''' _ "$opt" && read -r total used avail < "$stage/raw/fs-$mode.out"; then
    row workspace_fs "${mode}_total" "$total" "$unit" snapshot df ok "fs-$mode-total"
    row workspace_fs "${mode}_available" "$avail" "$unit" snapshot df ok "fs-$mode-avail"
    row workspace_fs "${mode}_used" "$used" "$unit" snapshot df ok "fs-$mode-used"
  else partial=1; missing workspace_fs "${mode}_total" "$unit" snapshot df unavailable "fs-$mode-total"; missing workspace_fs "${mode}_available" "$unit" snapshot df unavailable "fs-$mode-avail"; missing workspace_fs "${mode}_used" "$unit" snapshot df unavailable "fs-$mode-used"; fi
done
if capture load awk 'NR==1 && $1 ~ /^[0-9]+([.][0-9]+)?$/ {print $1; n++} END{if(n!=1)exit 2}' /proc/loadavg && read -r v < "$stage/raw/load.out"; then row proc_view load1 "$v" tasks avg1m loadavg ok load-1; else missing proc_view load1 tasks avg1m loadavg unavailable load-1; fi
for resource in cpu memory io; do
  if capture "psi-$resource" awk '$1=="some" && $2 ~ /^avg10=[0-9]+([.][0-9]+)?$/ {sub(/^avg10=/,"",$2);print $2;n++} END{if(n!=1)exit 2}' "/proc/pressure/$resource" && read -r v < "$stage/raw/psi-$resource.out"; then row proc_view "psi_${resource}_some" "$v" percent avg10s psi ok "psi-$resource"; else missing proc_view "psi_${resource}_some" percent avg10s psi unavailable "psi-$resource"; fi
done
if capture topology nproc && read -r v < "$stage/raw/topology.out" && [[ $v =~ ^[1-9][0-9]*$ ]]; then row process_view available_cpu_count "$v" count snapshot nproc ok topology-count; else missing process_view available_cpu_count count snapshot nproc unavailable topology-count; fi
if capture paging awk '/^(pswpin|pswpout) / {if($2 !~ /^[0-9]+$/)exit 2;print $1,$2}' /proc/vmstat; then
  for name in pswpin pswpout; do
    v=$(awk -v k="$name" '$1==k {v=$2;n++} END{if(n!=1)exit 2;print v}' "$stage/raw/paging.out") || v=''
    if [[ $v =~ ^[0-9]+$ ]]; then row proc_view "$name" "$v" pages cumulative vmstat ok "paging-$name"; else missing proc_view "$name" pages cumulative vmstat parse_failure "paging-$name"; fi
  done
else for name in pswpin pswpout; do missing proc_view "$name" pages cumulative vmstat unavailable "paging-$name"; done; fi
# Optional restricted observations are explicitly deferred to individually admitted adapters.
for m in disk_io gpu cgroup own_process hardware_health kernel_errors connectivity; do missing optional "$m" unknown none manual not_collected "optional-$m"; done
# Validate schema, finite decimal fields, status/value coupling and unique row IDs.
awk -F, 'NR==1 {if($0!="timestamp,scope,metric,value,unit,window,source,status,evidence_id") exit 2;next}
 NF!=9 || $9=="" || seen[$9]++ {bad=1}
 $8=="ok" {if($4 !~ /^[0-9]+([.][0-9]+)?$/ || length($4)>24)bad=1; if($5=="percent" && $4+0>100)bad=1}
 $8!="ok" {if($4!="" || $8!~/^(unavailable|parse_failure|not_collected)$/)bad=1}
 END{if(bad || NR<2)exit 2}' "$stage/metrics.csv" || die 'schema failure; previous report untouched'
# All required IDs must occur, and required non-success prevents latest-valid promotion.
awk -F, -v n="$count" 'NR>1 {s[$9]=$8} END{for(i=1;i<=n;i++)for(j=1;j<=3;j++){split("cpu rx tx",a," "); if(s["delta" i "-" a[j]]!="ok")bad=1} split("MemTotal MemAvailable SwapTotal SwapFree",b," ");for(i in b)if(s["mem-" b[i]]!="ok")bad=1;split("blocks inodes",c," ");for(i in c)if(s["fs-" c[i] "-total"]!="ok" || s["fs-" c[i] "-avail"]!="ok" || s["fs-" c[i] "-used"]!="ok")bad=1;exit bad?1:0}' "$stage/metrics.csv" || partial=1
# Reject impossible required gauge relationships before promotion; retain partial evidence.
awk -F, 'NR>1 && $8=="ok" {v[$9]=$4+0} END{if(("mem-MemAvailable" in v)&&("mem-MemTotal" in v)&&v["mem-MemAvailable"]>v["mem-MemTotal"])exit 1;if(("mem-SwapFree" in v)&&("mem-SwapTotal" in v)&&v["mem-SwapFree"]>v["mem-SwapTotal"])exit 1;split("blocks inodes",a," ");for(i in a){k="fs-" a[i];if(((k "-total") in v)&&(((k "-used") in v&&v[k "-used"]>v[k "-total"])||((k "-avail") in v&&v[k "-avail"]>v[k "-total"])))exit 1}}' "$stage/metrics.csv" || partial=1
printf 'scope: visible proc view, loopback network namespace, workspace filesystem\nrequired_partial: %s\noptional gaps: see metrics.csv\nnot a host health verdict\n' "$partial" > "$stage/report.txt" || die 'report write failed'
(cd "$stage" && sha256sum metrics.csv commands.csv report.txt raw/*.out raw/*.err > SHA256SUMS && sha256sum -c SHA256SUMS >/dev/null) || die 'manifest failure'
run=run.${stage#./staging.}
[[ ! -e $run && ! -L $run ]] || die 'run collision'
mv -T -- "$stage" "$run" || die 'publish failed'
if ((partial)); then printf 'Partial report: %s\n' "$run"; exit 3; fi
ptr=$(mktemp ./pointer.XXXXXXXX) || die 'pointer staging failed'
printf '%s\n' "$run" > "$ptr" && mv -T -- "$ptr" latest-valid.txt || die 'pointer update failed'
printf 'Published: %s\n' "$run"
```

### 4.3 Explain the implementation before running it

- `set -u` catches unset variables; `pipefail` makes a failed upstream command visible. There is intentionally no global `set -e`: negative outcomes must be logged explicitly. `capture` records the status of the bounded command before doing other work. It does not classify every nonzero exit as permission denied; inspect the private stderr and installed manual to distinguish permission, unsupported capability, parse error and other failures. A missing executable is 127; 126 usually means cannot execute; 124 is normally GNU timeout expiration, 137 may indicate forced kill or another SIGKILL. Neither proves why a target stopped. Never retry with sudo. A nonzero parse result is recorded as a gap.
- `ulimit -f` bounds each raw output file (Bash normally uses 1024-byte units; POSIX mode may differ). Do not raise this limit. Snapshot count limits record growth. Inputs are fixed and numeric; there is no `eval`, arbitrary shell string from arguments, or write into kernel controls.
- The AWK parser accepts at most 15-digit counters to avoid silently losing integer precision in typical double-based AWK. Larger valid counters become unavailable in this teaching implementation. It rejects missing, malformed, reset, zero-total and out-of-window data; the nominal interval tolerance is 0.9–2 seconds and is a project sampling policy, not a health threshold. If paired captures are slow or a VM suspends, discard the interval.
- `df` is parsed under C locale and restricted to the workspace path; validate the installed GNU version and expected column layout. It measures filesystem capacity, not a specific physical disk. `nproc` is optional. PSI may be absent or masked, and `MemAvailable` may be absent on older kernels. Required failures produce status 3 after retaining a validated partial bundle; malformed schema or infrastructure failures stop with status 2. Valid required bundle returns 0 even with optional gaps. Ctrl-C/TERM preserve staged evidence; foreground `timeout` normally reaps its command, but a stuck kernel task may require operator escalation. No cleanup by broad PID matching.
- The directory rename publishes a complete bundle under a unique name; the pointer changes only after required success and manifest verification. Both moves are in the same private filesystem. This is not a durability guarantee under power loss, a multiwriter lock, or protection against a malicious workspace owner. Only one invocation at a time. Inspect abandoned `staging.*`/`pointer.*` entries privately; never treat them as valid reports.

### 4.4 Dependency and version worksheet

Check `command -v` for each required utility from the script plus optional `nproc`. Record `bash --version`, `awk -W version` (implementation dependent; use its documented equivalent), `df --version`, `timeout --version`, `mv --version`, `stat --version`, `sha256sum --version`, `uname -sr`, and `lscpu --version` if present. Inspect only `ID` and `VERSION_ID` in `/etc/os-release` without sourcing arbitrary content. Do not copy hostnames, UUIDs, serials, raw inventory or environment variables to the report. For proc/sysfs interfaces record kernel version and visibility. Check local manual/help for exact flags. Keep version notes private and share only sanitized version fields. Missing required tools block live execution; missing optional tools are documented with alternative fixtures. No automatic installation; use stage 00 and module 02 approved package workflow if needed.

## 5. Verification before live execution

### 5.1 Deterministic positive and negative tests (SIMULATED)

Create `pair.txt` in the private workspace:

```text
100 100 0 100 100 0 0 0 0 1000 1000
101 150 0 125 125 0 0 0 0 6251000 1000
```

```bash
bash -n collect.sh || exit 1
awk -f derive.awk pair.txt > fixture-result.txt
rc=$?
printf 'parser exit: %s\n' "$rc"
cat fixture-result.txt
```

Expected (ILLUSTRATIVE): `75.000000 50.000000 0.000000 1.000000`; exit 0. Independently compute both values by hand. The fourth column is elapsed seconds. The counter data is invented, not a real network measurement. Verify that the result matches exactly using `printf` and `cmp`, then generate separate fixtures in your editor; never overwrite the original input.

| Test | Change in independent fixture | Expected |
|---|---|---|
| T01 | unchanged positive | exit 0, 75%, 50 Mbit/s, 0 transmit, 1 s |
| T02 | second RX=999 | exit 3, no numeric result |
| T03 | second RX=NaN | exit 2, no numeric result |
| T04 | omit second line | exit 2 |
| T05 | second uptime=100 | exit 2 |
| T06 | second uptime=104 | exit 4 |
| T07 | all CPU counters unchanged, second uptime=101 | exit 2 |
| T08 | second RX=1000, other values unchanged from positive | exit 0, RX 0 is genuinely measured from equal fixture counters |
| T09 | introduce a negative CPU delta in one field | exit 3 even if aggregate remains positive |
| T10 | introduce a 16-digit counter | exit 2, unsupported precision |

Capture exact exit status immediately (`rc=$?`), stdout and stderr, expected vs actual and fixture digest. Do not assume every test passed. Test `bash collect.sh --count 4` and `bash collect.sh --count '1; echo unsafe'`; both must reject before creating a run. Do not execute as root merely to test root refusal.

### 5.2 Run in an admitted lab

```bash
# Run only after safety/admission, with the two reviewed files in mode-700 workspace.
bash collect.sh --count 3
rc=$?
printf 'collector status: %s\n' "$rc"
```

If exit is 0, read `latest-valid.txt`, manually verify it names the newly created `run.*` directory, then enter that exact directory and run `sha256sum -c SHA256SUMS`. Never source the pointer or use it unvalidated as a deletion target. Review `metrics.csv`, `commands.csv`, `report.txt` and selected raw files. If status 3, inspect the new partial run, not the older pointer, and document why fields failed. If status 2 or interrupted, inspect the retained private staging path. Do not blindly rerun failing restricted commands. Ensure no child collector remains; if identity cannot be established, escalate rather than signal.

Check independent arithmetic from raw `a1.out` and `b1.out`; compare `free -k`, `df -Pk .` and `df -Pi .` in separate, bounded observations. Values can vary; compare semantics and rough contemporaneous agreement, not exact equality for dynamic gauges. Read both output and status; a checksum only proves that files match the manifest. Record how UTC row times relate to the actual counter window.

### 5.3 Failure preservation, optional gap and interrupt tests

Use a **separate private copy** of the toolkit and a copied valid bundle/pointer (or a simulated sentinel pointer clearly marked SIMULATED). Save pointer contents and digest. Never edit your original working collector or real evidence. In this test copy only, change the `snapshot` function body to return 1; run one interval, expect required partial status 3 and unchanged pointer digest. Restore test copy from reviewed script and compare checksum. Independently exercise malformed parse by replacing `derive.awk` in the copy with an AWK program `BEGIN {exit 2}`; expect partial and unchanged pointer. Test absent optional command by substituting a deliberately nonexistent fixed command name for the optional topology adapter; expect 127 in command ledger and blank unavailable row, with required success still possible. Use `timeout 1s sleep 2` in the approved lab for the documented timeout case (expected 124); for collector interruption press Ctrl-C during a three-pair run in test copy, inspect status/staging and verify no live child and no partial promotion. Signal only a verified owned process if necessary; use the prior process cleanup lab. These tests require real execution for an OBSERVED label; otherwise leave pending. Do not simulate failure by changing actual kernel counters, system permissions, GPU settings or filesystem capacity.

### 5.4 Validate the report independently

Use AWK or an editor to check nine columns, one header, no duplicate IDs, allowed scopes/units, empty value for non-ok status and numeric finite values for ok status. Verify each required ID exactly once for requested sample count, compare raw output to parsed result and check capacity consistency (`MemAvailable ≤ MemTotal`, `SwapFree ≤ SwapTotal`; if violated, record invalid or uncertain and do not use the report). Verify `blocks_used` and `blocks_available` independently against `df`; reserved blocks may cause a gap. Check output budget and time, no raw unrelated identifiers, no live subprocess. The baseline script checks structure, required IDs and basic capacity relationships, not every cross-field physical invariant; these independent checks are mandatory before accepting a report for the project. Record all discrepancies. Do not promote a partial or invalid run manually.

## 6. Extend with optional diagnostic adapters

The baseline deliberately exposes `not_collected` rows for restricted domains. Complete the following worksheet with admitted observations or labeled simulated fixtures. For each, write an adapter in a *copy* of the toolkit only when capability and scope are verified. A separate bounded manual adapter is acceptable at this level: save stdout/stderr/exit/time privately, parse only needed fields, assign unique evidence IDs, add corresponding normalized rows before schema/manifest validation, or include a separately hashed optional evidence supplement. Preserve missing values and original run bundle. No unrestricted global process or device scan. Do not run the entire table as a script.

| Domain | Selected read-only source / command | Data to retain and interpretation |
|---|---|---|
| OS / hardware / topology | `uname -sr`, `lscpu` (inspect locally, keep Architecture, CPU(s), cores/socket, threads/core, sockets only), `nproc` | visible hardware/virtual topology, not entitlement; omit identifiable model/host details if sensitive |
| Owned process | `ps -p "$p" -o pid=,ppid=,stat=,pcpu=,rss=,nlwp=` after verifying owned child PID/start identity and owner | process alias in shared report; `%CPU` lifetime ratio, RSS KiB, threads, state; not interval CPU unless separately sampled; process may exit |
| File descriptors | count entries under `/proc/$p/fd` only for verified owned child, no symlink targets | FD count snapshot, compare with child's `Max open files` from `/proc/$p/limits`; permissions/races produce gaps |
| CPU/per-core | `mpstat -P ALL 1 3` only when admitted full visible topology, otherwise selected CPU | interval utilization and imbalance; review sysstat version/columns; no core saturation claim alone |
| Memory/paging | `vmstat 1 4` (first report typically since boot; next three interval), `free -k` | compare si/so and available memory; confirm unit flags; avoid conflating allocated swap with thrashing |
| Disk I/O | `iostat -dx -y 1 3 DEVICE` only after replacing DEVICE with one admitted block-device name and confirming installed syntax | read/write requests/s, throughput and await (ms), queue/util; device busy% not universal saturation, especially parallel SSDs. If no admitted disk use fixture below |
| Network | `ip -s link show lo` and up to one authorized localhost health check from module 04 | byte/error counters or functional contract result; loopback is not external connectivity; no arbitrary external probe |
| Cgroup | inspect only `/proc/self/cgroup` and `/proc/self/mountinfo` locally; map verified cgroup-v2 path to actual mount root | only read that admitted group's `cpu.max`, `cpu.stat`, `memory.current`, `memory.max`, `memory.events`, optional pressure; never assume `/sys/fs/cgroup` is current group; `max` is not zero; v1 differs; don't disclose raw paths |
| Kernel errors | authorized filtered lab-unit or fixture log, timestamp and error class | no full journal or kernel dump; denied access = gap; a warning is not hardware failure |
| Temperature / disk health | selected authorized sensor or known-device read-only SMART/NVMe log from SC05 | temperature with vendor limit/context, health indicators not guarantees; no self-test or config changes; no serial/UUID; if authorization absent use fixture |
| NVIDIA GPU | `nvidia-smi --query-gpu=index,name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader,nounits` only if admitted visible devices; select one approved index using supported `-i` if required | alias, compute activity %, MiB used/total and °C; vendor window; N/A is unavailable; no process query or device control |
| AMD GPU | installed `amd-smi`/`rocm-smi` documented read-only query for selected admitted GPU, verify local version and output shape | distinguish vendor metric semantics; unavailable means gap, not NVIDIA-equivalent zero |

For an optional adapter, first use `command -v` and installed help/man; use the fixed `capture` wrapper and validate field count/units/status before adding rows. Avoid parsing unversioned human output blindly. A successful command with missing or unsupported field remains unavailable. Capture nonzero status and separate stderr; if permission is denied record `permission_denied` in supplemental ledger and stop; do not weaken kernel restrictions. For GPU output `N/A` is not zero; multiple devices need unique aliases and rows. If hardware is absent, use synthetic values below; do not purchase hardware. For cgroup `cpu.max` example `50000 100000` means nominal 0.5 CPU equivalent, subject to ancestry and affinity; `memory.max=max` means no limit at that level, not unlimited physical memory. A one-time `memory.events` count does not date an OOM. Compare scoped deltas. Connectivity requires a verified functional endpoint contract, not merely a listening port. No endpoint is required for the baseline project.

**SIMULATED optional fixture worksheet** (copy into a separate file, never blend with real capture):

| Source | Input | Expected inference |
|---|---|---|
| disk | 100 reads over 1 s; cumulative read ms increases by 500; sectors +800 at 512 B | 100 reads/s, 5 ms mean read time, 409600 B/s (0.390625 MiB/s); not app latency |
| GPU | 4096/8192 MiB, compute activity 12% | 50% memory occupancy and low sampled compute activity; no verified starvation |
| cgroup | cpu.max 50000 100000, throttled count increases 8 | nominal 0.5 CPU equivalent; throttling observed in fixture, not necessarily root cause |
| owned process | RSS 20000 KiB, FD count 16, soft limit 1024 | low FD usage relative to limit in this fixture; no leak inference |
| kernel | synthetic timestamped warning | hypothesis only until correlated with scoped workload evidence |
| hardware | temperature 60°C, limit unknown | no health classification; verify vendor/device context |

## 7. Baseline, configurable diagnostic rules and independent investigation

Collect three short comparable runs sequentially only if admission remains valid. Choose same VM, scope, workload, input, interval count and relevant tool versions; record time, kernel/boot context privately, cgroup/affinity conditions and observer overhead. Start with idle/ordinary baseline; active measurement is optional on disposable VM with pre-approved bounded owned fixture from Lab 02, not a load test. Do not intentionally generate pressure or consume GPU. If conditions change, label the comparison non-equivalent. For each comparable metric compute median and range from three observations, not production p95. The collector adds CPU and I/O overhead; compare equivalent bounded task timing with and without collector only when both fits the budget, and record uncertainty. Example illustrative elapsed medians 0.200 s versus 0.210 s imply (0.210−0.200)/0.200×100=5% increase; noise may account for it. Avoid interpreting tiny sample differences as causal.

Create `baseline-notes.md` and a **local diagnostic rule worksheet**: metric, scope, workload, baseline median/range, owner-approved threshold, duration/window, minimum evidence, response, limitations. Thresholds are configurable in the worksheet, not automatic remediation. For example, a synthetic training loader baseline of 30–40 records/s under fixed input permits an owner to investigate sustained departures from that range across all three comparable samples, with correctness and I/O/CPU corroboration; that is not a universal health threshold. Leave thresholds unset when evidence is insufficient. Never mark healthy because no thresholds triggered. Compare actual progress and error evidence before conclusions.

| Observation | Hypothesis | Discriminating evidence |
|---|---|---|
| CPU execution share rises while task progress falls | CPU contention or extra work | per-process interval data, workload inputs, cgroup throttle delta, correctness |
| Low MemAvailable and increasing pswpout | pressure may impair workload | aligned PSI, swap activity and cgroup events; no deliberate OOM |
| High load with low CPU execution share | blocked I/O or other waiting | owned process state, device latency/queue and scoped I/O PSI |
| Filesystem capacity stable, open FD grows | descriptor lifecycle issue | repeat owned process FD count, soft limit, workload stage; no exhaustion test |
| GPU activity low | feeder idle, CPU/I/O constraint or workload phase | CPU/data loading, job progress, device visibility, matched samples |
| Loopback RX rises | local transfer activity | request counts and functional mock check; no evidence about external network |

Record observed facts separately from HYPOTHESIS, test, result, alternatives and VERIFIED FINDING (only if independently supported). No real remediation needed: if a synthetic issue exists, stop the owned fixture and verify return to known baseline and correct output. Do not change actual services, kernel settings, quotas or drivers. For real incident escalate to authorized operator; preserve private evidence. This project hands the toolkit and methodology to Projects 02 and 03 and later module 06; it does not perform their training/inference investigations.

## 8. Deliverables and reproducibility

Create your own local project working tree (not additions to the curriculum tree):

```text
linux05-project01.<unique>/
├── collect.sh
├── derive.awk
├── pair.txt
├── fixture-result.txt
├── tests/                  # individual test fixtures, expected/actual status, digest
├── run.<unique>/           # each accepted or partial bundle
│   ├── raw/                # private *.out and *.err, no public upload
│   ├── metrics.csv
│   ├── commands.csv
│   ├── report.txt
│   └── SHA256SUMS
├── latest-valid.txt        # pointer, not necessarily latest attempted run
├── README.md               # usage, limits, requirements, exit/status meanings
├── dependency-matrix.md
├── admission-and-cleanup-ledger.md
├── baseline-notes.md
├── optional-evidence.md
└── independent-verification.md
```

Record input fixture checksums, code checksums, exact command and version, sample counts/times, scope, status, output and limitations. Use `sha256sum collect.sh derive.awk pair.txt` and validate recorded digests after changes; include optional evidence hashes. The evidence manifest from the collector covers raw command records and output, not source code or learner notes: hash the complete submission separately. Record an evidence label for each claim: OBSERVED, DOCUMENTED, ILLUSTRATIVE, SIMULATED, RECORDED (with provenance), CALCULATED, ESTIMATED, HYPOTHESIS, VERIFIED FINDING, PENDING/BLOCKED. An executed synthetic workload is observed execution but still synthetic. No real GPU recording is supplied here.

README: purpose, quick start, admission, scope, fixed one-second interval and adjustable count, dependency versions, outputs, status codes, optional paths, troubleshooting and limitations. Cleanup ledger: time, created files, any owned PID, termination/wait status, open descriptors/sockets closed, retained evidence location, remaining concerns. No recursive deletion. Inspect each created artifact, remove only individually known files if desired, `rmdir` only empty verified private directories. Keep valid evidence until assessment. A partial bundle is not a valid baseline.

## 9. Acceptance and mastery gate

Every mandatory item must pass; do not average away safety or evidence failures. Use PASS / FAIL / PENDING / CONCEPTUAL-ONLY; latter two are not live mastery. Optional unsupported hardware can be assessed through correctly labeled fixtures, but real hardware competence remains unverified. The future `project-acceptance-criteria.md` governs module-wide acceptance once reviewed; do not claim it already passed.

| Gate | Evidence / pass condition |
|---|---|
| A01 safety/privacy (veto) | admission, least privilege, resource caps, no unrelated data, cleanup verified |
| A02 input contract | invalid count/string rejected before collection; no arbitrary paths/commands |
| A03 core metrics | CPU, memory/swap, filesystem blocks/inodes and loopback; count/scope/unit correct |
| A04 arithmetic | T01–T10 pass, 75% and 50 Mbit/s independently calculated; zero distinguished from unknown |
| A05 status semantics | required missing/parse error yields partial; optional missing explicit; timeouts recorded, not ignored |
| A06 output contract | schema, unique evidence IDs, required counts, cross-field checks, raw-to-row reconciliation and digest |
| A07 publication | prior valid pointer and report unchanged after required failure; no partial promoted |
| A08 repeatability | three comparable baseline runs or live pending, scope, versions, timing, overhead and uncertainty recorded |
| A09 optional breadth | topology, process, FD, paging, disk, connectivity, PSI/cgroup, kernel/device and GPU evidence or reason/fixture |
| A10 interpretation | configurable context-specific rules, no unsupported universal thresholds, two competing hypotheses and test |
| A11 recovery | interruption/timeout and owned-process cleanup verified; no system mutation; known-good check if applicable |
| A12 documentation | README, dependency matrix, manifest, baseline, privacy review and independent evidence dossier |
| A13 independent defense | explain code without AI, repair deliberately malformed fixture, reproduce from clean approved workspace |

**Independent exercise:** after guided build, write a small additional parser for a chosen optional source using only Bash/AWK. Supply positive, missing and malformed fixtures; verify source version and bounds; compare with an independent manual calculation. Explain why the result is not sufficient for a health verdict. In a different approved workspace repeat the baseline and reproduce the report from raw evidence without copying normalized outputs. If you cannot explain a calculation, status, data source or safety boundary, return to the relevant SC lesson and lab and retest.

**Technical defense questions:** Why is 75% CPU execution share not proof of a CPU bottleneck? Why are receive and transmit not combined into application goodput? Why is a valid report pointer separate from the latest attempt? What happens if a counter resets, an optional GPU query fails or a required memory field disappears? How would cgroups change interpretation? How would you detect collector overhead? What is the minimum evidence required to call a cause verified? Answer with your own run records and limitations.

## 10. Role applications and handoff

Software/backend engineering: correlate task progress with CPU and memory without premature optimization. Data engineering: observe capacity and I/O for batch jobs. DevOps/SRE/platform: document scoped host evidence before escalation. ML/MLOps: reuse the same sampling contract for loader/training investigation. Generative AI/agent engineering and AI infrastructure: distinguish service latency, accelerator activity, entitlement and cost without assuming model-level causality. Solution engineering: communicate evidence and limitations clearly. No enterprise telemetry stack or production incident authority is established here.

The next project will use this toolkit's verified baseline, evidence manifest and dependency/limitations matrix to investigate an ML training workload. Do not advance until required evidence passes or pending gates are recorded under the curriculum's freeze rules.
