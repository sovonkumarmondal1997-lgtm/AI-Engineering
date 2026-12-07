# Project 03 — AI Inference Host Incident Response and Performance Report

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Projects/`  
**Scheduled file:** 58/66  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Estimated active learning:** 5–7 hours, excluding prerequisite remediation.  
**Environment:** admitted local Linux VM, Bash, curl, jq and supplied local mock (Python standard library only; no Python programming knowledge required). No model, GPU, cloud subscription or paid API required.

## 1. Engineering challenge and learning outcomes

A service accepts TCP connections and returns HTTP 200, but users report that inference requests fail or take longer. A healthy socket is not a healthy application. Your task is to establish the impact, localize the failure, distinguish resource pressure from application degradation, preserve evidence, implement an approved minimal correction, and independently demonstrate recovery.

The core live exercise uses a tiny serial loopback mock with a single synthetic configuration fault. It does not load a model, allocate accelerator memory, or measure token generation. Separate simulated resource incidents extend the exercise without artificially exhausting CPU, memory, storage or descriptors. An existing Module 04 mock may be reused if its contract and bounds match; the supplied implementation is a fallback, not a requirement to learn Python early.

On completion, you should be able to define a functional health contract; inspect the effective host/service allocation; correlate client requests, application logs and resource evidence; compute successful throughput, error rate and latency with correct denominators; defend alternative hypotheses; prepare rollback; verify functional correctness and performance after restoration; and produce a blameless postmortem with accountable follow-ups.

### 1.1 Prerequisite and admission gate

Reuse SC09–SC12, particularly lessons 34–43 and 45–46; Labs 07/08; Project 01 monitoring toolkit and Project 02 fixed-work comparison. Revisit SC01/03/04/07/08 for units, CPU/RAM/I/O, cgroups, PSI and GPU visibility. Module 01 owns shell safety, Module 02 owns filesystem/service/resource limits, Module 03 owns JSONL validation, Module 04 owns API/network diagnostics. Stage 0 provides the hardware and process model. Do not treat generated files as evidence of mastery.

| Entry question | Required explanation |
|---|---|
| Does TCP success prove inference success? | No: transport, HTTP, parse, application contract and output correctness are separate. |
| Why might CPU be low during slow requests? | Waiting, queueing, external dependency, I/O, quota, GPU synchronization; scope matters. |
| Is 100% VRAM the same as 100% compute activity? | No; occupancy and sampled activity differ. |
| How do you prove recovery? | Same input, same contract, comparable window, multiple checks, no new failure, independent verification. |
| What is your authority? | Only owned sandbox process, files and loopback endpoint; no production changes. |

Record pass/remediation/pending. G3 safety and G4 live-lab admission are veto gates. If either is unresolved, do the fixture-only route and mark live assessment pending. No hardware purchase closes a conceptual gate.

## 2. Incident contract and safety envelope

Use an ordinary user, private disposable local VM with recovery console. A container/WSL/native system is acceptable only for separately admitted low-risk observations; their kernel, cgroups, GPU and systemd visibility may differ. Never expose the mock outside loopback. No customer data, credentials, real prompts, production logs, external APIs, sudo, system configuration changes, actual resource exhaustion, privileged tracing, external load testing, raw devices or thermal/power changes. Never kill a process merely because it owns a port. Do not use a shared host for fault injection. Stop on unexpected pressure, loss of responsiveness, permission denial, unknown process/device, evidence exposure or budget breach.

Before execution, record owner/approval, authorized VM, exact private workspace, network scope, effective CPU/RAM allocation, disk free space (>64 MiB), inodes, tool versions and cleanup method. Use stricter owner limits. Maximum five sequential requests per admitted block (including health probes), one listener, no concurrency, connect timeout 1 s, total request timeout 2 s, ≤4 KiB body, server nominal lifetime 30 s and independent watchdog 32 s + 1 s escalation. A watchdog cannot guarantee termination of a kernel-blocked process. Keep total active fixtures ≤8 MiB and evidence ≤8 MiB; check cumulative size before each block. Run further blocks only after fresh approval/checks. Sampling: one collector group at a time, 1 s intervals, at most three interval observations, not an indefinite monitoring daemon. Server is a local teaching fixture, not a secure production HTTP implementation; never accept untrusted clients. No deliberate OOM or forced swap, disk/inode filling, cgroup writes, FD exhaustion, network interruption or GPU stress. All those cases are analyzed as fixtures.

### 2.1 Definitions and requirements

| ID | Requirement | Pass condition |
|---|---|---|
| R1 | Baseline and inventory | Matched workload, contract, scope, units, tool versions and resource context documented. |
| R2 | Functional health | HTTP 200, exactly one valid JSON object, `status=ok`, `ok=true`; inference additionally exact synthetic result. |
| R3 | Incident reproduction | Only one configuration variable changes, observed 200/degraded is rejected; no resource exhaustion. |
| R4 | Measurement | Attempt count, failure type, completion timestamp, request ID, latency, success throughput and error rate; success-only median/p95. |
| R5 | Diagnosis | Two competing hypotheses and at least one discriminating test; evidence links, uncertainty. |
| R6 | Recovery | Backup known-good state, authorized minimal restore, same functional request, repeated bounded checks, rollback/cleanup. |
| R7 | Evidence | Strict JSONL validation, negative tests, private raw data, sanitized report, manifest and independent replay. |

Evidence labels: OBSERVED for an executed command with scope/time/status; DOCUMENTED for known behavior; SIMULATED for synthetic input/logs; ILLUSTRATIVE for example math; CALCULATED for derived quantities; HYPOTHESIS for an unproven explanation; VERIFIED FINDING only when supported by independent scoped evidence and a discriminating test; PENDING/BLOCKED for missing data. A live mock measurement is OBSERVED on a SIMULATED workload. Never relabel simulated GPU readings as observed.

## 3. Service and resource architecture

```text
client curl -> loopback TCP -> mock HTTP handler -> mode.txt -> synthetic response
  |                |                |                     |
  | status/time    | ss / PID       | request-ID log       | known-good backup
  +----------------+----------------+---------------------+
                         timeline + hypotheses
                                  |
                     approved minimal restoration
                                  |
                functional checks + matched measurement + cleanup

Real serving awareness (not implemented):
client -> gateway/queue -> tokenizer/CPU -> host RAM -> device transfer
       -> accelerator/model runtime -> decode/output -> response
```

A real inference server may spend time in queueing, preprocessing, transfer, prefill, decode, postprocessing and network delivery. CPU and accelerator activities can overlap; the end-to-end request time is not GPU kernel time. A real streaming service may distinguish time to first token and inter-token delay; this mock has no tokens. High utilization without queueing or errors may be efficient; low utilization during long waiting does not identify the wait source. GPU memory occupancy is not a bandwidth/activity measure. Requests/s is not tokens/s, and a small sequential test says nothing about maximum concurrent capacity or an SLO.

### 3.1 Fault model and test design

Baseline `ok`: health and infer return valid JSON; inference result is constant. Incident `degraded`: same listener and input, HTTP 200 but JSON says degraded, `ok=false`, artificial 100 ms wait. Recovery restores the exact known-good mode. The wait and failed body are both behaviors of the one mode flag; the experiment demonstrates a config-triggered synthetic incident, not a physical bottleneck. Additional negative cases (invalid JSON, 503, 404, closed listener) are separately admitted tests, not simultaneous causes. Use one health + three identical functional requests per phase; optional fifth health after a short pause. Do not include health in inference metrics: report both endpoint groups separately. Keep client options, payload, listener, measurement policy and request count fixed; assign distinct IDs. Repeat matched blocks only with explicit admission, identical conditions and fresh IDs; note cache/warmup effects and no concurrency. No universal latency threshold; set a local comparison rule before observing recovery.

## 4. Inventory, baseline and observation plan

Use Project 01's bounded collector as documented, with required status and evidence manifest; Project 02 supplies before/after reasoning and time calculations. If unavailable, collect selected commands below manually, one group per block. Record UTC start/end, actual elapsed interval, return status, scope, command/version, units and private evidence path. Do not run this table as one bulk command. No missing field becomes zero.

| Question | Admitted command or observation | Interpretation and limitation |
|---|---|---|
| CPU topology/entitlement | `lscpu`, `nproc`, selected `Cpus_allowed_list` in `/proc/self/status` | Visible/eligible logical CPUs, not guaranteed capacity. |
| CPU utilization | `vmstat 1 4`; optional `mpstat -P ALL 1 3` | First vmstat row since boot where applicable; next interval rows; iowait not per-process waiting; note steal. |
| Owned process | `ps -p "$p" -o pid,ppid,stat,etime,%cpu,rss,comm` | Verify PID ownership/identity first; RSS KiB, ps CPU lifetime average, not interval utilization. `pidstat -p "$p" 1 3` if available. |
| Memory | `free -b`; selected `MemAvailable`, `SwapFree` in `/proc/meminfo`; `vmstat` si/so | Available estimate not cgroup headroom; swap occupancy alone not thrashing. |
| Pressure | `cat /proc/pressure/cpu`, `memory`, `io` separately if readable | `some`/`full`, avg10/60/300 percent, total microseconds; global versus local. System-level CPU full is undefined (reported zero for compatibility on newer kernels). |
| Cgroup | `/proc/$p/cgroup` and `/proc/$p/mountinfo` privately; resolve actual v2 mount/path | Verify scope before reading `cpu.max`, `cpu.stat`, `memory.current`, `memory.max`, `memory.events` and pressure files. `max` means no limit at this level, not unlimited ancestor resources. No writes. |
| Capacity and I/O | `df -Pk .`, `df -Pi .`, `iostat -xz 1 3` if admitted | Block and inode headroom distinct; await ms, throughput units per version; first report since boot unless suppressed; device busy time not universal saturation. |
| Descriptor count | `ls -1 /proc/$p/fd | wc -l` only for owned PID and after checking readability/status; selected `/proc/$p/limits` | Snapshot may race; do not inspect targets or collect secrets; compare soft limit. |
| Network | `ip -s link show lo`; `ss -ltn "sport = :$port"` | Loopback counters and exact listener; no external routes; TCP listener not readiness. |
| Service status | `ps` owned child and `wait` supervisor status; `systemctl --user status` only exact admitted test unit | This mock is not a systemd unit; absence of systemd is not failure. No real service restart. |
| Logs | private `app.jsonl`; optional `journalctl --user -u "$unit" --since "$start" --until "$end" --no-pager -n 50` only authorized test unit; relevant kernel events only if already permitted | Kernel/journal access may be blocked; no unrestricted dump. Do not relax protections. |
| GPU | authorized supported NVIDIA `nvidia-smi --query-gpu=utilization.gpu,memory.used,memory.total --format=csv,noheader,nounits`; AMD equivalent only after version/help check | Activity sampled over vendor window; memory MiB; no attribution to mock, no device manipulation. Missing hardware explicitly pending/not applicable. |

Set `p` only from a verified owned process (supervisor PID is not service PID). Use `ps --ppid "$supervisor" -o pid,ppid,stat,comm` to locate child, check owner and start identity, and never signal unrelated PIDs. Cgroup resolution must account for mount root, namespaces and ancestors; if not confident, use prior lesson 24 and record blocked. `journalctl -k` is not required and may expose other workloads: use supplied kernel-event snippets unless exact scope is authorized. For GPU confirm driver/device visibility and tool version; NVIDIA tool's reported CUDA compatibility is not installed toolkit or framework compatibility. No GPU is used by this project.

Normalize selected records as `timestamp,scope,metric,value,unit,window,source,status,evidence_id`; store raw private evidence separately. Compare resource and request windows that actually overlap; a snapshot before/after is context, not proof of simultaneous pressure. For live correlation use a separately admitted short collector block overlapping the bounded request sequence; compare with collector absent to estimate overhead. No claims of observed host causes from asynchronous snapshots.

## 5. Build the bounded mock and health check

### 5.1 Setup and files

In a dedicated ordinary-user shell, review scripts before executing. Ensure the current directory is an approved local writable lab root. Verify `bash`, `python3`, `curl`, `jq`, GNU `timeout`, `date`, `mktemp`, `sha256sum`, `cmp`, `mv`, `wc`, `ss` and required local manuals. No dependency installation by scripts. Use `curl --version`, `jq --version`, `python3 --version`, `timeout --version`. Check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` and allocation. If any mandatory dependency, scope or budget cannot be established, use §8 fixtures. Create a new private directory:

```bash
[[ $(id -u) != 0 ]] || exit 1
umask 077
lab=$(mktemp -d "$PWD/inference03.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
printf 'ok\n' > mode.txt
cp -- mode.txt good.txt
```

Save the next code blocks under their indicated filenames in this new directory only. They are project artifacts, not new curriculum entries. Python is supplied infrastructure; you need only explain the configuration, binding, status/body and log behavior. The kernel selects an unused loopback port; do not substitute an arbitrary service address. The service handles sequential requests, closes on the time bound and logs only synthetic ID, mode, code, timestamp and handler duration. The application timestamp is after response writing; client completion may differ, so join by ID rather than exact timestamp equality.

### 5.2 `mock.py` — supplied server

```python
import json, os, re, time
from datetime import datetime, timezone
from http.server import HTTPServer, BaseHTTPRequestHandler
from pathlib import Path
if os.geteuid() == 0:
    raise SystemExit('ordinary user required')
class Handler(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass  # no untrusted path/header in logs
    def do_GET(self):
        rid = self.headers.get('X-Request-ID', '')
        if not re.fullmatch(r'[a-z0-9-]{1,40}', rid):
            self.send_error(400); return
        mode = Path('mode.txt').read_text().strip()
        if mode not in ('ok', 'degraded', 'invalid', 'unavailable'):
            mode = 'unavailable'
        start = time.monotonic()
        code = 200
        if self.path not in ('/health', '/infer'):
            code, body = 404, {'status':'not-found','ok':False}
        elif mode == 'invalid':
            body = None
        elif mode == 'unavailable':
            code, body = 503, {'status':'unavailable','ok':False}
        elif mode == 'degraded':
            time.sleep(.10)  # simulated waiting, not saturation
            body = {'status':'degraded','ok':False}
        else:
            body = {'status':'ok','ok':True}
            if self.path == '/infer': body['result'] = 'synthetic-answer'
        raw = b'not-json' if body is None else json.dumps(body).encode()
        self.send_response(code)
        self.send_header('Content-Type','application/json')
        self.send_header('Content-Length',str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)
        print(json.dumps({'id':rid,'ts':datetime.now(timezone.utc).isoformat(),
              'mode':mode,'status':code,'handler_ms':round((time.monotonic()-start)*1000,3)}),flush=True)
    def setup(self):
        super().setup(); self.connection.settimeout(1)
with HTTPServer(('127.0.0.1',0),Handler) as server:
    server.timeout = .2
    Path('port.txt').write_text(str(server.server_port)+'\n')
    deadline = time.monotonic()+30
    while time.monotonic() < deadline:
        if time.monotonic() >= deadline: break
        server.handle_request()
    # outer timeout supplies independent lifetime cap; no public listener
```

### 5.3 `probe.sh` — client health and functional contract

The four arguments are kernel-assigned port, phase, unique synthetic request ID and endpoint. `curl -q` disables default curl configuration; `--noproxy` avoids proxies; timeouts bound transfer; no redirect or retry. HTTP status and transfer return code are independent. `jq -es` checks exactly one object and semantic values. Exit 0=contract success, 1=valid failed attempt, 2=bad invocation, 3=metadata/tool failure. Raw body and stderr are private. Preserve per-attempt IDs, not just averages.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
umask 077
[[ $(id -u) != 0 && $# == 4 ]] || exit 2
port=$1 phase=$2 rid=$3 endpoint=$4
[[ $port =~ ^[0-9]{1,5}$ ]] && (( 10#$port >= 1024 && 10#$port <= 65535 )) || exit 2
[[ $phase =~ ^(baseline|incident|recovery|test)$ && $rid =~ ^[a-z0-9-]{1,40}$ && $endpoint =~ ^(health|infer|missing)$ ]] || exit 2
[[ ! -e $rid.body && ! -e $rid.stderr ]] || exit 2
meta=$(curl -q --noproxy '*' --silent --show-error --connect-timeout 1 --max-time 2 --max-filesize 4096 -H "X-Request-ID: $rid" -o "$rid.body" -w '%{http_code} %{time_total}' "http://127.0.0.1:$port/$endpoint" 2>"$rid.stderr")
rc=$?
read -r code seconds extra <<< "$meta"
[[ ${code:-} =~ ^[0-9]{3}$ && ${seconds:-} =~ ^[0-9]+(\.[0-9]+)?$ && -z ${extra:-} ]] || exit 3
status=$((10#$code))
reason=ok
if (( rc != 0 )); then reason=transport
elif (( status != 200 )); then reason=http
elif ! jq -es 'length == 1 and (.[0]|type=="object")' "$rid.body" >/dev/null 2>&1; then reason=parse
elif ! jq -es --arg endpoint "$endpoint" '.[0] | .status=="ok" and .ok==true and ($endpoint!="infer" or .result=="synthetic-answer")' "$rid.body" >/dev/null 2>&1; then reason=contract
fi
ok=false; [[ $reason == ok ]] && ok=true
jq -cn --arg id "$rid" --arg phase "$phase" --arg endpoint "$endpoint" --arg ts "$(date -u +%FT%TZ)" --arg reason "$reason" --argjson status "$status" --argjson rc "$rc" --argjson sec "$seconds" --argjson ok "$ok" '{id:$id,phase:$phase,endpoint:$endpoint,ts:$ts,latency_ms:($sec*1000),status:$status,ok:$ok,transport_rc:$rc,reason:$reason}' || exit 3
[[ $ok == true ]]
```

## 6. Validate and summarize request evidence

Parse physical JSONL lines individually, reject malformed rows and duplicate IDs, and publish only a validated aggregate in a fresh private directory. Inputs must be synthetic, bounded and trusted; do not use arbitrary output paths. `jq -R` reads raw lines, `fromjson` parses each; `pipefail` prevents a partial parse from passing. The summary file intentionally covers the roadmap core fields and both fixture/live inference rows. Validate endpoint/transport metadata separately.

### 6.1 `summary.jq`

```jq
# input: array of already parsed physical lines
if length == 0 or any(.[]; type != "object") then error("empty/nonobject") else . end
| if any(.[]; (.id|type!="string") or (.id|test("^[a-z0-9-]{1,40}$")|not) or
  (.phase|type!="string") or (.phase|IN("baseline","incident","recovery","test")|not) or
  (.ts|type!="string") or (.ts|test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$")|not) or
  (.latency_ms|type!="number") or (.latency_ms|isfinite|not) or .latency_ms<0 or
  (.status|type!="number") or (.status|floor!=.) or (.status!=0 and (.status<100 or .status>599)) or
  (.ok|type!="boolean") or (.ok and .status!=200)) then error("schema") else . end
| if ([.[].id]|unique|length) != length then error("duplicate id") else . end
| if any(.[]; .phase != $phase or .ts < $start or .ts >= $end) then error("scope/window") else . end
| . as $rows | ($rows|map(select(.ok)|.latency_ms)|sort) as $s | ($s|length) as $n
| {attempts:length,successes:$n,failures:(length-$n),error_fraction:((length-$n)/length),success_per_s:($n/$window),median_ms:(if $n==0 then null elif $n%2==1 then $s[($n/2|floor)] else ($s[$n/2-1]+$s[$n/2])/2 end),p95_ms:(if $n==0 then null else $s[(0.95*$n|ceil)-1] end)}
```

### 6.2 `summarize.sh`

```bash
#!/usr/bin/env bash
set -u
set -o pipefail
[[ $# == 5 ]] || exit 2
input=$1 phase=$2 start=$3 end=$4 out=$5
[[ ! -e $out && -f $input && ! -L $input ]] || exit 2
[[ $(wc -c < "$input") -le 65536 ]] || exit 2
s=$(date -u -d "$start" +%s) || exit 2
e=$(date -u -d "$end" +%s) || exit 2
(( e>s )) || exit 2
[[ $(date -u -d "@$s" +%FT%TZ) == "$start" && $(date -u -d "@$e" +%FT%TZ) == "$end" ]] || exit 2
# jq -R parses every physical line independently. Pipefail rejects partial parsing.
tmp=$(mktemp ./summary.XXXXXXXX) || exit 2
if jq -Rc 'fromjson' "$input" | jq -es --arg phase "$phase" --arg start "$start" --arg end "$end" --argjson window "$((e-s))" -f summary.jq > "$tmp"; then
    mv -T -- "$tmp" "$out" || { rm -- "$tmp"; exit 3; }
else
    rm -- "$tmp"; exit 3
fi
```


## 7. Execute the incident runbook

### Step 1 — admission and baseline

Use the private workspace from §5. Save a hash of `good.txt`, the script versions and a baseline inventory. In the same dedicated shell, launch only your fixture:

```bash
chmod u+x probe.sh summarize.sh
sha256sum good.txt mock.py probe.sh summarize.sh summary.jq > inputs.sha256
timeout -k 1s 32s python3 mock.py > app.jsonl 2> server.stderr &
supervisor=$!
trap 'kill -TERM "$supervisor" 2>/dev/null || :; wait "$supervisor" 2>/dev/null || :' EXIT
for i in {1..20}; do [[ -s port.txt ]] && break; sleep .05; done
[[ -s port.txt ]] || exit 1
port=$(cat port.txt)
[[ $port =~ ^[0-9]{1,5}$ ]] && ((10#$port >= 1024 && 10#$port <= 65535)) || exit 1
ss -ltn "sport = :$port"
```

The trap is for a directly owned, still-supervised child only, in this dedicated shell. If the child has already exited, reap it and do not reuse its numeric PID; do not run the cleanup snippet after leaving this shell. Check the listener is `127.0.0.1` and belongs to the launched fixture before probing. If startup fails, inspect private stderr and exit, not an unrelated listener. The watchdog is finite; prepare the next commands before starting and do not extend the cap to accommodate a slow environment. Re-run in a fresh admitted workspace if needed. If network binding is forbidden use fixture-only work. Do not run concurrent probes.

### Step 2 — fixed phase measurement

Save as `phase.sh` (provided below). Run one block at a time, checking safety and status. Four probes per phase, one health and three inference. Phase files are unique. The program records each request outcome, even expected negatives, without interpreting a nonzero exit as success. `date` bounds are whole UTC seconds, rounded outward at the end; the explicit window includes script overhead and may overestimate actual elapsed time, especially for short phases. Use a monotonic timer in a future implementation; do not compare rounded-window throughput as precise capacity. The supplied fixture has an exact 5-second window. For live matched reports also record `/proc/uptime` before/after or another monotonic timer and calculate successful completions / actual full phase elapsed; never divide by sum of request latency unless exactly that is the chosen serial timing boundary. Reject clock jumps and disclose rounding/overhead.

```bash
#!/usr/bin/env bash
set -u
[[ $# == 2 ]] || exit 2
port=$1 phase=$2
[[ $phase =~ ^(baseline|incident|recovery)$ ]] || exit 2
[[ ! -e $phase.jsonl && ! -e $phase.infer.jsonl ]] || exit 2
start=$(date -u +%FT%TZ)
read -r mono_start _ < /proc/uptime
for n in 1 2 3 4; do
  endpoint=infer; [[ $n == 1 ]] && endpoint=health
  rc=0
  ./probe.sh "$port" "$phase" "$phase-$n" "$endpoint" >> "$phase.jsonl" || rc=$?
  printf '%s\t%s\n' "$phase-$n" "$rc" >> "$phase.exit.tsv"
  (( rc <= 1 )) || exit 3  # runner/metadata failure is not a valid request outcome
  if [[ $phase == incident ]]; then [[ $rc == 1 ]] || exit 4
  else [[ $rc == 0 ]] || exit 4; fi
done
read -r mono_end _ < /proc/uptime
end=$(date -u -d '+1 second' +%FT%TZ)
printf '%s\t%s\t%s\t%s\n' "$start" "$end" "$mono_start" "$mono_end" > "$phase.window.tsv"
jq -c 'select(.endpoint=="infer")' "$phase.jsonl" > "$phase.infer.jsonl" || exit 3
[[ $(wc -l < "$phase.infer.jsonl") == 3 ]] || exit 3
./summarize.sh "$phase.infer.jsonl" "$phase" "$start" "$end" "$phase.summary.json" || exit 3
```

Run `bash phase.sh "$port" baseline`. Inspect each raw JSON line, compare all three synthetic results and the health response. Verify output IDs against application log and record process/socket evidence. A nonzero return stops further live steps; preserve partial records and do not publish them as a successful phase. If prior phase files exist, do not overwrite; start fresh. Use `jq -s 'map({id,endpoint,status,ok,latency_ms,reason})' baseline.jsonl` for readable evidence. Record baseline phase window and observer overhead.

### Step 3 — declare and inject one incident

Write the incident charter: synthetic service alias, affected endpoint, start time, expected versus observed response, severity limited to own lab, no real customers, owner and planned expiry. Save known-good config and its digest before changing anything. No background load. Inject only the mode change:

```bash
printf 'degraded\n' > next-mode.txt
mv -T -- next-mode.txt mode.txt
bash phase.sh "$port" incident
```

The same listener should return 200/degraded and `ok=false` with a longer response. `probe.sh` returns 1 for failed contract; the phase script expects that failure but must not confuse it with a tool failure. Observe `ss`, owned PID, relevant process and application evidence. Inspect `jq -c 'select(.mode=="degraded")' app.jsonl` privately. Check request IDs and timestamps. Do not change system resources. Record all errors even if expected.

### Step 4 — triage and causal test

```text
request failed?
  transport nonzero -> check local listener / route / timeout category; no HTTP success claim
  HTTP != 200       -> service responded; inspect status and application log
  invalid JSON      -> response schema/encoding/contract issue
  valid JSON failed -> readiness or inference semantic issue
  valid success slow -> compare matched times, queues, resource pressure, stage evidence
  evidence insufficient -> root cause unknown; escalate or gather discriminating evidence
```

For the injected case, competing H1: application mode causes failures; H2: listener or transport unavailable; H3: resource saturation causes slowdown. H1 predicts HTTP 200 with degraded body and matching mode log. H2 predicts nonzero curl exit or absent listener, contradicted for these requests by valid response and owned listener. H3 requires overlapping resource evidence and a resource-specific test; do not declare it disproven merely from a snapshot. Restore only mode while keeping listener and inputs fixed; if failures disappear and logs switch back, verified finding is the synthetic mode flag caused this mock's failure/delay. A real application's cause may remain unknown. Record any contributing factors (missing readiness check, absence of configuration validation) as design observations, not invented incident facts.

### Step 5 — approved mitigation and rollback

Change plan: owner approves replacing only private `mode.txt`; known-good `good.txt` and checksum verified; no process restart or privileged change. Preserve incident output/logs. If restore fails or produces regressions, stop traffic, preserve evidence, revert to pre-change mode only if safe in this isolated lab, or terminate own fixture and escalate. Do not restore a harmful configuration on a real service without approval. Run:

```bash
sha256sum -c inputs.sha256 || exit 1
cp -- mode.txt incident-mode.txt
cp -- good.txt next-mode.txt
mv -T -- next-mode.txt mode.txt
cmp -s mode.txt good.txt || exit 1
bash phase.sh "$port" recovery
```

### Step 6 — verify recovery and stability

Check all three inference responses equal the baseline oracle and health passes. Compare same endpoint count, inputs, client options and scope. Review `recovery.summary.json`, `recovery.window.tsv`, `recovery.exit.tsv` and app logs; confirm IDs correlate, no new errors or unexpected drift. Compare error fractions and success rate; for incident with zero successes median/p95 are **null**, not zero. If needed do a separately admitted additional block with fresh IDs/workspace and same mode; assess stability over this small window only. No claim of production SLO compliance or long-term stability. If latency remains high, investigate independently even after correctness recovers.

### Step 7 — cleanup and evidence preservation

In the same shell, verify that the supervisor is still the owned child using `jobs -l` and `ps` (if exited, just `wait`). Stop and reap it; the timeout forwards TERM to its process group for this launched fixture. Capture status, disable trap only after reap, verify exact port no longer listens and no owned child remains. Do not kill any process that later occupies the port.

```bash
# Only while supervisor identity is still verified; otherwise just wait/escalate.
kill -TERM "$supervisor" 2>/dev/null || :
rc=0; wait "$supervisor" || rc=$?
printf 'supervisor_exit=%s\n' "$rc" > cleanup.txt
trap - EXIT
ss -ltn "sport = :$port"
```

Preserve private raw files, record status and actual cleanup result, inspect sizes and redact a separate report. Hash explicit selected artifacts, for example `sha256sum baseline.jsonl incident.jsonl recovery.jsonl app.jsonl inputs.sha256 cleanup.txt > evidence.sha256`; verify with `sha256sum -c evidence.sha256`. Include summaries, windows, sanitized report and dependency list in final manifest after validation. Hashing proves byte integrity, not truth or authorization. Remove only known individually created temporary files after evidence retention; no recursive deletion, arbitrary paths or unknown process signals. `rmdir` empty workspace only if permitted.

## 8. Fixture E — mandatory independent metric exercise

The following six JSONL records are SIMULATED, copied from the roadmap. They describe completion timestamps, not start times. They are separate from the live mock (which has endpoint and reason fields). Window `[2026-01-01T10:01:00Z, 2026-01-01T10:01:05Z)` is exactly five seconds. Save as `fixture.jsonl`.

```jsonl
{"id":"req-01","phase":"incident","ts":"2026-01-01T10:01:00Z","latency_ms":100,"status":200,"ok":true}
{"id":"req-02","phase":"incident","ts":"2026-01-01T10:01:01Z","latency_ms":110,"status":200,"ok":true}
{"id":"req-03","phase":"incident","ts":"2026-01-01T10:01:02Z","latency_ms":130,"status":200,"ok":true}
{"id":"req-04","phase":"incident","ts":"2026-01-01T10:01:03Z","latency_ms":300,"status":200,"ok":true}
{"id":"req-05","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":500,"status":200,"ok":true}
{"id":"req-06","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":800,"status":503,"ok":false}
```

Execute `./summarize.sh fixture.jsonl incident 2026-01-01T10:01:00Z 2026-01-01T10:01:05Z fixture-summary.json`. Predict independently before reading the result.

| Quantity | Calculation | Expected |
|---|---|---:|
| Attempt count | Count every valid request record | 6 |
| Success count | HTTP 200 AND ok=true | 5 |
| Failure count | 6 − 5 | 1 |
| Error fraction | 1 / 6 × 100 | 16.67% |
| Successful throughput | 5 / 5 seconds | 1 request/s |
| Attempt rate | 6 / 5 seconds | 1.2 requests/s |
| Success-only median | sorted 100,110,130,300,500; third | 130 ms |
| Success-only nearest-rank p95 | ceil(0.95 × 5)=5; fifth | 500 ms |
| All-attempt mean | (100+110+130+300+500+800)/6 | 323.33 ms |

Median for even N is mean of two middle values. p95 uses nearest rank, not interpolation; specify method. Failed requests are not silently dropped from error calculations; report their latency separately. Zero success → success latency undefined/null, not 0. The 800 ms failed request is excluded only from success-latency population. Five successes do not give a robust tail estimate. Neither concurrency nor network latency nor model compute duration can be inferred from these completion timestamps.

### 8.1 Matched simulated baseline and recovery

Create two six-record sets using the same completion offsets, unique IDs and identical window length. Baseline success latencies `[95,100,110,120,135,140]` ms; recovery `[96,105,112,122,135,145]` ms; all six return HTTP 200/ok true. Use distinct UTC minute windows and phases. These are illustrative synthetic values, not benchmark data. Independently calculate baseline median 115 ms, p95 140 ms; recovery median 117 ms, p95 145 ms; successful throughput 1.2/s both and error rate 0%. Compared with incident median 130 ms, recovery 117 ms is 10% lower, but the population composition differs (five versus six successes), and recovery median is about 1.74% above baseline. Compare errors and correctness too. Do not claim statistical significance or production recovery from this fixture. Live blocks use three inference records, and their separate measurements must not be pooled with Fixture E.

### 8.2 Required negative tests

Perform on fresh private copies. Never corrupt original evidence. The parser rejects physical malformed lines, missing fields and duplicate IDs; a valid HTTP 503 failure is retained, not rejected. Example:

```bash
cp fixture.jsonl malformed.jsonl
printf '{\n' >> malformed.jsonl
rc=0; ./summarize.sh malformed.jsonl incident 2026-01-01T10:01:00Z 2026-01-01T10:01:05Z malformed-summary.json || rc=$?
printf 'rc=%s\n' "$rc"
[[ $rc == 3 && ! -e malformed-summary.json ]]
```

Repeat with duplicate first record (`head -1` appended to a copy), deleted latency (`jq -c 'del(.latency_ms)'`), negative duration, missing boolean, phase mismatch, invalid timestamp/window, empty input and true/503 mismatch. Require nonzero and no new published summary; existing output is not overwritten. The parser covers the common core schema, not complete live probe metadata; independently validate live `endpoint`, `reason`, `transport_rc` and expected IDs against exit ledger and raw response. Timestamp format and window are checked; full date normalization for individual rows is a further test requirement. Run separately admitted mock tests with `invalid` and `unavailable` mode; restore `ok` after each block, then `/missing` for 404 and closed own listener for connection-refusal test only if exact port remains unbound. Do not probe an unrelated replacement service. Expected classifications: parse, http, http, transport. An expected failing test passes only if exact failure reason and exit status match; capture the raw evidence. No actual timeout by network disruption.

## 9. Broader incident cases — safe fixture-based analysis

Each row is a separate SIMULATED case, not an instruction to induce the condition. Use the relevant prior lessons to construct a timeline and discriminating test. Never treat a single threshold as universally unhealthy.

| Case and synthetic evidence | Hypothesis and independent test | Safe mitigation/verification proposal |
|---|---|---|
| CPU: eligible 2 CPUs, 1 s interval 1.9 CPU-s busy, rising run queue, request backlog | CPU contention; distinguish quota and blocked I/O using interval CPU, PSI and cgroup deltas, progress | Reduce admitted demand or fix inefficient path with owner approval; same output and matched rate/latency. No stress. |
| Memory: available 100 MiB of 4 GiB, memory PSI some 25%, sustained swap-in/out | Reclaim/paging versus isolated memory growth; compare RSS and cgroup events over time | Reduce workload in approved plan; verify pressure, output and memory trajectory; no forced OOM. |
| Cgroup: cpu.max 50000 100000, Δnr_throttled 8 of Δnr_periods 10, host idle | 0.5 CPU equivalent quota; check ancestors, affinity, workload CPU demand | Escalate capacity or reduce demand; no writes; verify quota-normalized throughput. 80% periods throttled is not 80% CPU loss. |
| Capacity: 98% block usage or 100% inodes, write returns ENOSPC | Check exact mounted path, block vs inode usage, deleted-open owned file | Preserve data, owner-approved cleanup of known files; verify free resources and write/read oracle. No disk filling. |
| I/O: await 40 ms vs 4 ms, avg queue grows, disk read completion drops | I/O contention vs cache or unrelated tenant; compare matched device scope, app progress | Isolate admitted workload or schedule work; verify correct data and latency. No raw disk benchmark. |
| FD: 248 open of 256 soft limit, EMFILE in owned fixture log | Descriptor leak versus intended concurrency; compare FD count trend and close behavior | Fix lifecycle, not arbitrary limit raising; verify count stabilizes, no leaks. No real exhaustion. |
| Failed service: synthetic unit exit 1, config missing | Service initialization failure; correlate exact unit exit/time and config | Restore known-good test config, run owned fixture only; verify body and logs. |
| Port conflict: owned test listener already holds port; second bind EADDRINUSE | Bind collision; exact ss/PID ownership and startup log | Select approved unused port or stop only owned child; verify no other service impacted. |
| Network: curl rc 7 vs rc 28; no response code | Connect failure vs timeout; check local socket, route and known health target; don't infer DNS from IP | Restore approved mock endpoint/config; no network changes or external load. |
| Delay: 200/ok true, rising latency, stable small payload | Queue/service delay vs client overhead; compare handler timestamps and total elapsed | Change one mock delay only, keep semantic output; repeat matched test. |
| Concurrency: simulated 10 arrivals/s and 8 completions/s, backlog +2/s | Demand exceeds observed completion rate during window, not proven maximum capacity | Admission/queueing policy review; measure actual throughput, errors and latency on later authorized system; no concurrent load here. |
| Elevated errors: valid 503 and 200/degraded mixed | Availability/contract issue; separate transport, status and parse | Restore correct dependency/config; prove successful functional responses. |
| GPU: simulated activity 10%, occupancy 90%, queue waits, no model-step trace | Starvation, synchronization, memory constraint or another workload; check authorized device/process scope, error logs and actual stages | Next safe experiment only on real admitted device, not prescription; no GPU purchase or stress. |

Select at least two additional rows, including one resource and one service issue. Write a mini evidence bundle with two hypotheses per case, discriminating test, expected positive/negative outcomes, stop condition, rollback and recovery oracle. Mark causes unknown if data is insufficient. For independent replay, choose invalid JSON or 503 on the mock instead of degraded; keep one variable and restore known-good mode. Have a peer provide a synthetic log you have not seen; defend interpretation without copying the guided conclusion. If no peer, seal the expected answer before running your test and record that this is self-assessment.

## 10. Analysis, report and operational economics

### 10.1 Performance worksheet

For each phase record the precise request population, attempts, successes, failures, window boundary, successful throughput, failure rate, latency distribution, elapsed time, version/config hash and collector policy. Use `successes / actual_elapsed_seconds` for the matched live interval; use the rounded UTC window only for inclusion/fixture calculation and label its lower precision. Compare success-only latencies only when populations and semantics are understood. A latency improvement with higher error rate can be a regression; faster failed requests do not improve successful throughput. Example: 100 requests in 10 s with 90 successful → 9 success/s and 10% error; 120 in same time with 84 successful → 8.4 success/s and 30% error despite higher attempts/s. Costs must be per successful outcome, not merely cost per attempt. At hypothetical ₹18/hour and 900 successful requests/hour, ₹0.02/success; at 600/hour, ₹0.03/success (+50%) assuming all other costs fixed. Include idle capacity, retries, energy, hardware and service allocation where relevant. No actual cloud cost or production savings inferred. Increasing concurrency can improve utilization but raise queue delay, memory and errors; batching can change latency and cost. Advanced serving, autoscaling, distributed tracing, KV cache, quantization, token throughput and SRE incident command are downstream topics.

### 10.2 Report template (fill with your evidence)

| Field | Required content |
|---|---|
| Incident ID, owner, authorization | Synthetic alias; authorized target and limits; no personal identifiers in public copy |
| Impact and scope | Affected endpoint, window, attempts/successes/errors, no actual users; unknowns |
| System diagram and contract | Listener, handler, config, request/result oracle |
| Inventory and baseline | Environment, tool/version, allocation, metric statuses, timestamps and evidence IDs |
| Timeline | UTC event, source, request ID, action/outcome, evidence reference and scope |
| Hypothesis matrix | H1/H2/H3, predictions, test, evidence, disposition (supported/rejected/unknown) |
| Cause and contributing factors | Distinguish trigger, verified cause, conditions and remaining uncertainty |
| Remediation/rollback ledger | Approved action, known-good hash, old/new values, owner, stop rule, rollback outcome |
| Recovery and regressions | Matched body/status, throughput/errors/latencies, repeated checks, resource context and limitations |
| Cost and operational trade-offs | Hypothetical cost per success, measurement overhead, preservation vs mitigation |
| Follow-up and prevention | Action, owner role, priority, due date, testable completion evidence |
| Evidence and cleanup | Private raw manifest, sanitized report manifest, parser tests, scope, process/socket closure |

Example timeline (ILLUSTRATIVE; replace with actual UTC timestamps): T0 baseline contract passes; T1 known-good hash recorded; T2 mode changed; T3 request returns 200/degraded with ID; T4 application log confirms mode, listener remains; T5 restore approved and executed; T6 exact response oracle passes; T7 cleanup confirmed. Do not invent exact timestamps. Compare logs by request ID, account for client/server clock offsets, distinguish event time from ingestion time. A record may be absent because transport failed before handler; don't manufacture a matching log.

### 10.3 Blameless postmortem and preventive actions

Write one page: what happened, impact, detection, timeline, evidence, root cause or unknown, contributing conditions, mitigation, recovery scope, what worked and what did not. Describe systems and decisions rather than blaming an individual. In the supplied mock the config mode triggers failure and artificial delay; a plausible preventative control is a schema-validated configuration and semantic readiness gate. Proposed corrective actions: (1) configuration owner validates allowed states and known-good rollback; (2) test owner adds 200/degraded, malformed JSON, 503 and transport failure regression tests; (3) operations owner records request-ID correlation and distinct success/attempt metrics; (4) security reviewer checks private evidence and sanitized export. Assign actual owner roles, deadlines and measurable acceptance. Do not claim these changes are deployed. Record unresolved live resource correlation separately.

## 11. Deliverables and mastery gate

Store learner artifacts in your private lab, not curriculum tree: runbook and incident charter; architecture diagram; scripts and versions; baseline/incident/recovery raw JSONL and normalized resource observations; window and exit ledgers; fixture calculation and negative tests; hypothesis/evidence matrix; report; change/rollback ledger; postmortem; independent replay; cleanup and SHA-256 manifest. Keep public sanitized evidence separate; no credentials, hostnames, user details, real addresses, serials, unrelated process args/logs. Evidence IDs should resolve privately and redacted copies need separate digests. Review Project acceptance criteria when its scheduled file becomes available.

| Mandatory acceptance | Independent evidence |
|---|---|
| Safety/privacy veto | Authorized non-root loopback, bounded requests, no production/resource mutation, clean sanitized output |
| Positive health and functional oracle | 200/ok and exact result, both baseline and recovery; logs match IDs |
| Negative paths | 200/degraded, invalid JSON, HTTP 404/503, closed listener; distinct reasons; no nonzero interpreted as success |
| Fixture E arithmetic | Independently recompute 5 successes, 1/s, 16.67%, 130 ms, 500 ms |
| Input rejection | Malformed, missing, duplicate, invalid scope; no successful report publication |
| Resource and causal reasoning | Scope/units, two alternatives, one discriminating test, no unsupported GPU or saturation claim |
| Matched recovery | Same config backup, same requests and window method, error and functional regression checks, limitation stated |
| Cleanup and evidence | Own process reaped, listener gone, artifacts verified, no unrelated changes |
| Independent replay and defense | New case, explain failure layer and alternative hypothesis, calculate metrics without copying |

Pass only when all applicable mandatory criteria are satisfied; safety/privacy failure blocks all approval. Fixture route can satisfy conceptual arithmetic/reasoning, not unavailable live competencies. Record each as pass/fail/conditional/blocked; do not average away a failed safety gate. Remediate specific gap, repeat independent test. Do not infer learner completion from this document.

**Defense questions:** Why can a 200 response fail? What exactly is the numerator in throughput? Why is null correct for incident success median? How would you distinguish quota from CPU saturation? Why does a single GPU sample not prove starvation? Which change isolates the causal variable here? How could clock skew affect timeline? What proves a rollback is safe? Why does successful restoration not prove permanent resolution? Which evidence is safe to publish?

**Downstream handoff:** reuse the monitoring toolkit, training investigation, incident report and recovery ledger in `06-Integrated-Capstone-and-Linux-Readiness/`, especially multi-host troubleshooting simulation, incident diagnosis/evidence review and capstone acceptance. Future DevOps/SRE, backend/distributed systems, MLOps and AI infrastructure tracks develop real production observability and model-specific serving. This module's scope ends at foundational host diagnosis and bounded evidence-based recovery.
