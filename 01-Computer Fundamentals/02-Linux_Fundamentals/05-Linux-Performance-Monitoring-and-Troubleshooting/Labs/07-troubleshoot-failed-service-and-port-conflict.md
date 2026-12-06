# Lab 07 — Troubleshoot Failed Service and Port Conflict

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/`  
**Schedule:** 53/66 (laboratory 7 of 8)

## 1. Overview, purpose and prerequisites

An inference API may be unavailable because its process failed during initialization, because a different process owns the required listening address, or because an apparently healthy listener returns an incorrect result. The same client symptom can arise from distinct mechanisms. This laboratory turns the prior theoretical lessons into an evidence-driven investigation: establish a known-good baseline; reproduce exactly one controlled failure; identify the failing layer; make the smallest authorized change; independently check the same functional contract; verify rollback and cleanup. Do not diagnose a service solely from its HTTP status, systemd state, or a screenshot of a port.

By the end, explain the difference between a service manager, an application process, a listening socket and a successful application request; distinguish a missing private input from an address conflict using positive evidence; collect scoped status, process, socket and log information; reconstruct the event sequence with clock and invocation context; select an authorized recovery and rollback; prove the original contract and document remaining uncertainty. The practical competency is conditional on admitted execution and independent replay; reading this file is not a pass.

| Prerequisite | Reuse rather than re-teach |
|---|---|
| Stage 0 process, storage, network, security and virtual machine fundamentals | PID and file identity, isolation, TCP and resource safety |
| Module 01 shell; Module 02 systemd, configuration backup and rollback | Existing approved `lab-perf.service` and authorized owner procedure |
| Module 03 jq and text processing; Module 04 local mock service and health checks | Parse JSON and exercise only local TCP endpoints |
| [Lesson 39](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md) | Execution and input-path failures |
| [Lesson 40](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md) | Address binding, refusal, timeouts and health checks |
| [Lesson 41](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) | Systemd status, invocation and journal evidence |
| [Lesson 45](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) and [Lesson 46](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | Hypotheses, causality, change authorization, rollback, regression checks |
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md), [Lab 03](03-process-tree-signals-and-graceful-job-cleanup.md), [Lab 04](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md), [Lab 05](05-trace-owned-process-and-correlate-log-events.md) | Baseline scope, ownership, file identity, log correlation and evidence |

Entry check (answer without AI): What does a listening TCP socket establish? Why might `systemctl status` return nonzero on the expected failed service? Why is a client connection refusal not evidence of a port conflict by itself? How can a path exist in your shell yet be inaccessible to a service account? What proves that a response is the expected synthetic result? Review the corresponding upstream lesson if unable to answer. The original tree is authoritative; a link indicates a curriculum dependency, not evidence that its underlying file has been approved.

## 2. Environment, resources, authorization and stop policy

### 2.1 Choose one primary learning path for a run

| Path | Scope | Completion boundary |
|---|---|---|
| B — owned loopback mock (Tier B) | Attempt a second bind to an already owned listener, then transfer the approved synthetic listener role; no service manager mutation | Actual local socket and HTTP competency if independently verified |
| D — disposable systemd VM (Tier D) | One missing-input-path failure in the precreated approved Module 02 `lab-perf.service` | Live service-manager competency only after owner-supervised recovery and independent proof |
| O — offline simulation | Original Fixture C and supplemental synthetic cases | Analytical competency only; both live gates remain pending if not executed |

Choose B or D separately; do not combine both failure injections in one run. All learners should reason through both using offline evidence if necessary. B does not require systemd and D does not require a custom Python helper. The supplied B helper is an alternative when the prior approved Module 04 mock is not available or does not meet the same contract. Do not install packages, change the network, or provision paid resources for this lab. No GPU, model, framework, real API, real dataset or public service needed. Ordinary laptop VM capacity is sufficient when the owner approves available CPU, memory, storage and inode headroom; there is no fixed universal safe RAM figure. Use existing trusted Bash, Python 3 (B only), iproute2 `ss`, curl, jq, coreutils and optionally systemd tools (D only). Use local versions/help to verify option support before running; unsupported tooling means offline alternative, not arbitrary substitution.

### 2.2 Mandatory admission and limits

- Use an authorized, disposable, private single-user local Linux VM, with local console, a dedicated ordinary-user shell, no unrelated workloads or external network access for B, no existing public listeners or other clients, and a known Linux-side writable workspace. Do not use root, a shared server, primary workstation, production system, or unknown container. D additionally requires PID 1 systemd, reviewed snapshot/backup with recovery console, the exact already approved synthetic unit and service owner. Ordinary-user observers must have existing permissions; owner executes only approved administrative operations in D. Never add permissions or weaken policy to make an exercise succeed.
- Workload fixture data ≤8 MiB, private evidence ≤8 MiB, more than 64 MiB available on the selected filesystem, at least 64 free inodes (conservative lab-specific requirement), adequate RAM and process entitlement. No deliberate CPU/memory/disk/inode/FD exhaustion. No GPU or thermal stress. B uses one active listener, one temporary second bind socket during the negative test, one short client at a time; no concurrent load. Five sequential requests maximum per run, 1 s connection timeout and 3 s total curl deadline. Synthetic bodies are under 128 bytes. No redirect, retries, external host, DNS query or proxy traversal. One-shot `ss` snapshots, not continuous collection. At most three approved short repetitions only when the first run is completed and cleanup verified; each repetition has fresh evidence and a fresh OS-assigned port. Reuse Lab 01 if additional baseline measurements are authorized (one collector, one-second cadence, three interval observations).
- B has a 30-second whole-fixture supervisory TERM deadline; this is a network coordination budget for five tiny bounded requests and inventory, not a compute stress duration. Each listener serves only scripted requests and the handler uses a one-second socket inactivity timeout. Short command timeouts and a 128 KiB child-local file-size cap bound expected outputs; a deadline does not guarantee termination, nor does a per-file cap guarantee aggregate usage. Check evidence size before and after a run. Do not repeat or signal unknown processes when timeouts occur. D uses only the owner-approved finite unit lifetime/stop budget and maximum five bounded requests; if the unit's limits are unknown do not start.
- Stop on identity/ownership uncertainty, unexpected binding, missing permission, conflicting external client, unapproved service dependency or trigger, high pressure, resource headroom loss, evidence budget exceedance, timeout, failed cleanup, incorrect baseline, or abnormal response. Preserve first failure and consult owner. Never kill by pattern or port number, use `fuser -k`, stop arbitrary services, force kill, change firewall/SSH/routing, disable security controls, change kernel settings, or reset an unrelated service. No restart loop. In D rollback only through the owner-approved procedure; no ad hoc privileged commands. If no admitted environment, use O.

### 2.3 Preparation (common to B and D observers)

In a new dedicated Bash shell in the approved directory, verify that its UID and path match the admission record. The following preflight checks are necessary but not sufficient: they cannot prove authorization, RAM/cgroup headroom, external isolation or quota. Review the outputs and sign the manual checklist before creating any lab artifact. If a command fails, stop.

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Refuse root lab\n' >&2; exit 1; fi
export LC_ALL=C
umask 077
set -o pipefail
for t in ss curl jq timeout mktemp mkdir df du free ps date sha256sum cmp awk head; do
    command -v "$t" >/dev/null || { printf 'Missing %s\n' "$t" >&2; exit 1; }
done
pwd -P || exit 1
df -Pk . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>65536)} END {exit !(NR==2 && ok)}' || exit 1
df -Pi . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>=64)} END {exit !(NR==2 && ok)}' || exit 1
free -h || exit 1
ps -p 1 -o comm= || exit 1
curl --version | head -n 1
jq --version
ss -V
```

Record: owner authorization reference (sanitized), path B/D, local console, VM snapshot if D, current namespace and approved fixture scope, no outside clients, headroom (RAM, cgroup CPU/memory where applicable, free blocks/inodes, quota), exact tool versions, stopping and rollback policy, initial unit state if D, explicit statement that no unapproved listeners or units will be contacted. Check each required local option. Do not continue merely because this block exits zero. `df` reports the selected filesystem; quota and namespace can change the usable scope. 64 MiB = 65,536 KiB. Avoid full host process or service dumps. In the same dedicated authorized shell after manual approval:

```bash
[ "$(id -u)" -ne 0 ] || exit 1
base=$(pwd -P) || exit 1
LAB=$(mktemp -d "$base/linux05-53.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir -m 700 evidence || exit 1
printf 'workspace=%s\n' "$(pwd -P)"
date -u +%FT%TZ > evidence/admission-time.txt || exit 1
# Write admission.txt manually in evidence/ before proceeding.
```

Use only fresh paths. Save the path securely so you can check cleanup. For offline analysis no live workspace or probes are required; use the included fixture and produce a written worksheet separately.

## 3. Technical model and diagnostic decision tree

```text
client -> numeric loopback IP + TCP port -> listener -> application route -> JSON contract
                         ^                     ^                 ^
                         |                     |                 |
                    address/namespace     service process     input/dependency
                                               ^
                                      manager + config + journal (D)
```

Binding reserves a local address/port according to socket options, address family and namespace. Listening accepts new TCP connections; it does not imply correct application logic. Linux typically rejects a second exclusive TCP bind to an already listening identical local endpoint with `EADDRINUSE`. A wildcard listener or IPv6 dual-stack configuration can affect conflicts, so compare exact family/address, port and namespace. Port 0 asks the OS to allocate an available ephemeral port, not to listen publicly. A prior check for a free port does not reserve it; the actual successful bind is the reservation. A service process may exit before binding when a required file is missing. A refusal may result from no listener or explicit rejection; a timeout has several possible causes. Neither proves the other process exists or identifies the root cause.

```text
Expected functional request fails
  |-- transport completed? no -> exact curl rc + time + listener snapshot
  |      |-- no listener -> manager exit/config/path/permission/dependency evidence
  |      |-- listener present -> check address/namespace/owner, actual bind error
  |      `-- ambiguous -> record uncertainty; no blind restart or port takeover
  `-- transport completed? yes -> HTTP status + exactly one expected JSON value
         |-- wrong status or body -> route/readiness/identity hypothesis
         `-- correct body -> current request succeeds; investigate original incident
```

`ss -ltn` lists listening TCP sockets with numeric addresses; `-p` adds process information if visible, `-H` suppresses header, `sport = :PORT` filters the local port. `ss` is a snapshot, not historical evidence. Absence of process metadata is not evidence that no owner exists. `systemctl status` is human-oriented, can report failure nonzero and include recent logs; `show` exposes selected manager properties, `cat` shows backing files (which may differ from the loaded manager state); `journalctl -u ... -b --since ... --until ... -n 30 --utc --no-pager` provides a bounded accessible current-boot slice, not complete evidence. Use invocation ID, PID start identity and actual time ranges. Missing journal access, no systemd bus, or unavailable fields stay PENDING, not zero. Do not clear failed states or discard earlier logs before capturing them.

`curl -q` as first option disables default config; `--noproxy '*'` bypasses proxies only for this explicitly local fixture; `--connect-timeout 1` limits connection phase, `--max-time 3` caps transfer time; `--max-filesize 65536` limits download on supported versions (older versions may not enforce for unknown sizes); `-o` captures body and `-w` reports status and time. No `--fail` here: HTTP 404 may have curl rc 0. HTTP code 000 is a curl placeholder for no status, not an HTTP response. Curl rc 7 is connection failure, rc 28 deadline exceeded, rc 6 host resolution failure (not expected for numeric loopback), rc 0 successful transfer under selected options. Preserve exit status and body independently. `jq -e -s` slurps the tiny file and returns success for a truthy final result; require exactly one JSON value matching the entire expected object. JSON syntax and shape do not prove correct identity or provenance, and jq's object parser can collapse duplicate keys; here the fixture generates known unique keys. For an unknown external producer stricter schema/duplicate-key validation may be required. No actual external response is part of this lab.

## 4. Guided path B — owned port conflict and recovery

### 4.1 Baseline and fixed-work contract

Use the already approved Module 04 mock only if its ownership, lifetime, local binding and response contract are verified. Otherwise use the supplied helper below. It is a teaching fixture, not a Python programming lesson or a production web server. It makes two sequential service instances within one owned helper process; the failed second instance is represented by an attempted second TCP bind. Both correct instances respond with HTTP 200 and `{"status":"ok","fixture":"lab-perf"}` on `/health`; `/wrong` returns HTTP 404 and `{"status":"not-found"}`. Do not change the contract to make an invalid body pass. No actual inference performed. The expected service replacement intentionally changes only which owned socket supplies the service on the same address, while path, body and client options stay fixed. Label A as incumbent and B as intended replacement. The incumbent remains healthy when the contender bind fails; that is precisely the distinction between a failed new service and total endpoint downtime.

Expected sequence: (1) incumbent binds 127.0.0.1:0, reads actual port, snapshot exact listener/PID and baseline response. (2) second owned socket attempts same address and fails with exact errno. (3) compare unchanged incumbent response and correlate with the failed contender. (4) close only the incumbent through its owned socket object; verify no listener; start replacement on the same port without taking over a new occupant. (5) verify replacement using same independent contract, test wrong route separately. (6) close replacement, verify no listener, make one negative connection check only if port is still unoccupied. Five requests in total, no automated retries. If a different listener appears at any checkpoint stop without connecting or attempting to remove it. There is an unavoidable check-to-use race; isolation is essential. The helper uses `SO_REUSEADDR` for server rebind after TCP close, not `SO_REUSEPORT`; it does not permit a simultaneous duplicate listening socket. If rebind fails (e.g. address became unavailable), do not search another port or change options to force it; escalate and preserve evidence. Rollback plan is verified closure of both owned instances and restoration of the original no-listener lab state; no persistent unit or service config modified. If the owner explicitly requires restoration of A rather than no-listener state, use a separately approved run after cleanup, not extra probes in this run.

### 4.2 Provided mock runner

Save exactly as `mock53.py` in the new private workspace. Confirm Python 3, `ss`, curl and jq installed. The helper is intentionally serial: start one bounded curl process, let the one owned server handle one request, then wait for that same child. No background thread or attach to other processes. Timeout applies to waiting for a request; socket timeout guards individual inactivity, not absolute request lifetime. The supervisory timeout is a TERM request, not an unconditional exit guarantee. All request paths and output filenames are fixed; never pass an arbitrary URL. Each event records UTC and relative monotonic milliseconds, own PID and event fields. The PID can stay the same for both mock instances; the distinct object and lifecycle events, not two fictitious PIDs, distinguish them.

```python
import datetime as dt
import errno
import json
import os
from pathlib import Path
import re
import socket
import subprocess
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

HOST = '127.0.0.1'
GOOD = {'status': 'ok', 'fixture': 'lab-perf'}
BAD = {'status': 'not-found'}
PRED = 'length == 1 and .[0] == {"status":"ok","fixture":"lab-perf"}'
PRED_BAD = 'length == 1 and .[0] == {"status":"not-found"}'
ROOT = Path('evidence')
T0 = time.monotonic_ns()


def require(ok, why):
    if not ok:
        raise RuntimeError(why)


def event(name, **fields):
    row = dict(utc=dt.datetime.now(dt.timezone.utc).isoformat(),
               mono_ms=(time.monotonic_ns() - T0) / 1e6,
               pid=os.getpid(), event=name, **fields)
    with (ROOT / 'mock-events.jsonl').open('a', encoding='utf-8') as f:
        f.write(json.dumps(row) + '\n')


def save(name, data):
    with (ROOT / name).open('xb') as f:
        f.write(data)


class Handler(BaseHTTPRequestHandler):
    protocol_version = 'HTTP/1.0'

    def setup(self):
        self.request.settimeout(1)
        super().setup()

    def log_message(self, *args):
        pass  # no request headers or arbitrary client text retained

    def do_GET(self):
        healthy = self.path == '/health'
        code, obj = (200, GOOD) if healthy else (404, BAD)
        data = json.dumps(obj).encode('ascii')
        self.send_response(code)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(data)))
        self.send_header('Connection', 'close')
        self.end_headers()
        self.wfile.write(data)
        event('response', instance=self.server.instance,
              route='health' if healthy else 'other', http=code)


class Server(HTTPServer):
    allow_reuse_address = True
    allow_reuse_port = False
    timeout = 2
    request_queue_size = 1


def inspect(tag, port, listening):
    cmd = ['ss', '-H', '-ltnp', f'sport = :{port}']
    out = subprocess.run(cmd, capture_output=True, timeout=3)
    save(tag + '.ss', out.stdout)
    save(tag + '.ss.err', out.stderr)
    event('socket-snapshot', tag=tag, port=port, rc=out.returncode)
    require(out.returncode == 0, 'ss failed; no ownership conclusion')
    rows = out.stdout.decode('utf-8', errors='strict').splitlines()
    if listening:
        require(len(rows) == 1, 'unexpected listener count')
        fields = rows[0].split()
        require(len(fields) >= 6 and fields[0] == 'LISTEN'
                and fields[3] == f'{HOST}:{port}', 'unexpected address/state')
        require(re.search(r'\bpid=' + str(os.getpid()) + r'[,)]', rows[0])
                is not None, 'owner not independently visible')
    else:
        require(not rows, 'new or remaining listener: do not contact it')


def probe(tag, port, server, path, expected_http):
    require(path in ('/health', '/wrong'), 'unexpected path')
    body = ROOT / (tag + '.body')
    require(not body.exists() and not body.is_symlink(), 'body already exists')
    cmd = ['curl', '-q', '--noproxy', '*', '--connect-timeout', '1',
           '--max-time', '3', '--max-filesize', '65536', '--silent',
           '--show-error', '--output', str(body), '--write-out',
           '%{http_code} %{time_total}\n', f'http://{HOST}:{port}{path}']
    event('client-start', tag=tag, port=port, path=path, argv=cmd)
    with (ROOT / (tag + '.meta')).open('xb') as meta, \
         (ROOT / (tag + '.err')).open('xb') as err:
        with subprocess.Popen(cmd, stdout=meta, stderr=err) as child:
            if server is not None:
                server.handle_request()  # one request, not serve_forever
            rc = child.wait(timeout=4)
    event('client-exit', tag=tag, rc=rc)
    parts = (ROOT / (tag + '.meta')).read_text(encoding='ascii').split()
    require(len(parts) == 2 and re.fullmatch(r'[0-9]{3}', parts[0])
            and re.fullmatch(r'[0-9]+(?:\.[0-9]+)?', parts[1]), 'invalid metadata')
    code, seconds = parts
    event('client-metric', tag=tag, http=code, total_s=float(seconds))
    if expected_http is None:
        require(rc == 7 and code == '000' and
                (not body.exists() or body.stat().st_size == 0),
                'post-close negative control differs; investigate, do not retry')
        event('negative-control-pass', tag=tag)
        return
    require(rc == 0 and code == str(expected_http), 'transport/HTTP mismatch')
    require(body.is_file() and body.stat().st_size <= 128, 'unexpected body size')
    predicate = PRED if expected_http == 200 else PRED_BAD
    result = subprocess.run(['jq', '-e', '-s', predicate, str(body)],
                            capture_output=True, timeout=3)
    save(tag + '.jq', result.stdout)
    save(tag + '.jq.err', result.stderr)
    event('json-check', tag=tag, rc=result.returncode)
    require(result.returncode == 0, 'JSON contract mismatch')


def run():
    require(os.getuid() != 0, 'refuse root lab')
    require(ROOT.is_dir() and not ROOT.is_symlink(), 'unsafe evidence path')
    require({p.name for p in ROOT.iterdir()} ==
            {'admission-time.txt', 'admission.txt'}, 'fresh workspace required')
    require((ROOT / 'admission.txt').is_file() and
            not (ROOT / 'admission.txt').is_symlink(), 'admission record missing')
    # /proc/self/stat field 22: split after the final ')' of comm.
    start_ticks = Path('/proc/self/stat').read_text().rsplit(')', 1)[1].split()[19]
    require(start_ticks.isdigit(), 'start identity unavailable')
    event('start', uid=os.getuid(), start_ticks=start_ticks)
    with Server((HOST, 0), Handler) as a:
        a.instance = 'A'
        port = a.server_address[1]
        require(a.server_address[0] == HOST and 1 <= port <= 65535, 'bad bind')
        event('bind-success', instance='A', port=port)
        inspect('01-baseline', port, True)
        probe('01-baseline', port, a, '/health', 200)
        # Actual second bind, not a guessed conflict from client output.
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as contender:
            try:
                contender.bind((HOST, port))
            except OSError as e:
                event('second-bind-error', port=port, errno=e.errno,
                      symbolic=errno.errorcode.get(e.errno, 'UNKNOWN'))
                require(e.errno == errno.EADDRINUSE, 'not the expected conflict')
            else:
                raise RuntimeError('unexpected second bind success; stop')
        inspect('02-conflict', port, True)
        probe('02-incumbent', port, a, '/health', 200)
    event('closed', instance='A', fd=a.socket.fileno())
    require(a.socket.fileno() == -1, 'A descriptor not closed')
    inspect('03-before-rebind', port, False)
    with Server((HOST, port), Handler) as b:
        b.instance = 'B'
        require(b.server_address == (HOST, port), 'replacement endpoint differs')
        event('bind-success', instance='B', port=port)
        inspect('04-recovery', port, True)
        probe('03-recovery', port, b, '/health', 200)
        probe('04-wrong-route', port, b, '/wrong', 404)
    event('closed', instance='B', fd=b.socket.fileno())
    require(b.socket.fileno() == -1, 'B descriptor not closed')
    inspect('05-before-negative', port, False)
    probe('05-closed', port, None, '/health', None)
    inspect('06-final', port, False)
    event('mock-complete', requests=5, port=port)


if __name__ == '__main__':
    run()
```

Read the helper before running: `with Server` closes the listening socket even when a normal Python exception occurs; `with socket.socket` closes the failed contender. A successful second bind is unexpected, immediately aborts, and does not call listen. No signal is sent to another PID. `subprocess.Popen` tracks and waits on the exact curl child; a timeout does not certify cleanup. The outer watchdog is an emergency bound; after abnormal termination require owner check of the recorded PID/start identity, only its known children and exact socket before any further action. `ss -p` may be unavailable or incomplete under local policy; in this case the helper fails closed and no live ownership claim is accepted. The Python event log records a same-process lifecycle; it is not a systemd journal. The `require` checks stay enabled even under Python optimization. No arbitrary URL, command interpolation or external server. This is not an HTTP security or protocol benchmark.

### 4.3 Execute once after approval

Check the admission record, exact workspace, file identity and version. The helper records procfs start ticks along with its PID; this reduces identity ambiguity during later owner review, not a guarantee against PID reuse. The helper expects only `admission-time.txt` and `admission.txt` inside `evidence/` before execution; wrapper files live in workspace root. A finite lower inherited file-size limit is never raised. `ulimit -f` in standard Bash mode uses 1024-byte blocks; do not run in POSIX mode (512-byte units). Record the version and inherited limit; the cap is conservative even when units differ, but do not silently interpret different units.

```bash
[ "$(id -u)" -ne 0 ] && [ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
du -sk -- . | awk 'NR==1 {ok=($1 ~ /^[0-9]+$/ && $1<=512)} END {exit !(NR==1 && ok)}' || exit 1
command -v python3 >/dev/null || exit 1
python3 --version
[ -f mock53.py ] && [ ! -L mock53.py ] && [ -d evidence ] && [ ! -L evidence ] || exit 1
[ ! -e runner.out ] && [ ! -L runner.out ] && [ ! -e runner.err ] && [ ! -L runner.err ] && [ ! -e runner.rc ] && [ ! -L runner.rc ] || exit 1
(
  limit=$(ulimit -f) || exit 1
  case "$limit" in
    unlimited) ulimit -f 128 || exit 1 ;;
    ''|*[!0-9]*) exit 1 ;;
    *) if [ "$limit" -gt 128 ]; then ulimit -f 128 || exit 1; fi ;;
  esac
  timeout 30s python3 -I mock53.py
) > runner.out 2> runner.err
rc=$?
printf '%s\n' "$rc" > runner.rc || exit 1
printf 'runner exit=%s\n' "$rc"
du -sk -- . || exit 1
```

If rc is not zero, record BLOCKED/FAIL according to evidence; do not run again until the owner verifies cleanup. Read `runner.err`, events and snapshots privately; do not paste raw machine identifiers or process information into public channels. Zero is not yet independent verification. Expected results are illustrative, not guaranteed:

| Request | Expected transfer rc | HTTP | JSON requirement | Interpretation |
|---|---:|---:|---|---|
| 01 baseline | 0 | 200 | exact GOOD | Incumbent works before incident |
| 02 incumbent | 0 | 200 | exact GOOD | Candidate failed while incumbent remains available |
| 03 recovery | 0 | 200 | exact GOOD | Replacement serves same contract |
| 04 wrong route | 0 | 404 | exact BAD | HTTP error differs from transport error |
| 05 closed | 7 | 000 | no body | Expected failure after verified closure |

The actual rc can differ on a different stack or during a race; a nonzero alone does not prove a refusal. Read stderr and socket snapshot. The helper intentionally treats alternate outcomes as requiring investigation. A negative control is a passing experimental outcome only when its expected failure is independently evidenced, not a production service error counted as success. The final intentional shutdown is restoration of the original lab state, not an incident recurrence. TCP TIME_WAIT may remain after orderly closure; it is not a listener. Do not attempt to remove it. The helper requires no additional probe beyond the five.

### 4.4 Independent analysis of the collected evidence

Before reading the runner's final assertion, independently compare the baseline and recovery HTTP metadata, re-run the jq predicate offline on their small saved bodies, and inspect the `ss` local address, PID and event chronology. This block reads only saved files, not another request. Confirm all three health outputs independently, then compare the negative response and wrong-route result; do not skip the failure record if the successful endpoint is available. Compare phase identity A/B, actual errno symbol, socket close events and final empty listener snapshot. Use `ss` output plus helper PID and actual socket events to prove scope. The independent check cannot prove that no other service anywhere was affected: confirm the owner-declared isolated VM and agreed unaffected-service boundary, otherwise document uncertainty.

```bash
for tag in 01-baseline 02-incumbent 03-recovery; do
    jq -e -s 'length == 1 and .[0] == {"status":"ok","fixture":"lab-perf"}' "evidence/$tag.body" || exit 1
done
jq -e -s 'length == 1 and .[0] == {"status":"not-found"}' evidence/04-wrong-route.body || exit 1
[ -f evidence/06-final.ss ] && [ ! -s evidence/06-final.ss ] || exit 1
[ -f evidence/05-closed.meta ] && cat evidence/05-closed.meta || exit 1
```

Read `mock-events.jsonl` with jq on the bounded local file; group by tag and instance, map UTC and monotonic interval; inspect the `second-bind-error` event and `mock-complete` only after independently confirming the raw data. The final snapshot and successful wrapper exit do not by themselves prove all process cleanup; verify no live owned helper/curl remains in the dedicated shell/owner ledger. If helper PID has been reused, do not signal it; use original start identity and owner inspection. Do not use `kill -0` alone as proof of identity. Compare total elapsed seconds from `*.meta`; multiply by 1000 for ms. A single short run cannot establish performance regression or p95. If actual baseline is not comparable or clock jumps, report it. Write at least two hypotheses: contender failed because of occupied exact endpoint versus missing input/execution path. Which observed syscall/errno and successful incumbent check support the first? What evidence would favor the second? Record a rejected alternative only within the evidence scope. Neither healthy incumbent nor recovered replacement proves a causal claim about a real deployment.

## 5. Guided path D — controlled missing-input-path service failure

### 5.1 Admission, exact existing fixture and backup

Requires the previously validated Module 02 `lab-perf.service`, owner procedure, disposable snapshot, local console, non-root observation, exact service account/config and private synthetic input. Do not invent a new system unit, install a service, edit `/etc` from this lesson, or substitute an arbitrary existing unit. The approved fixture must bind only an OS-assigned private IPv4 loopback port; record actual port from trusted service startup evidence and verify its exact ownership. If the prior fixture uses a different health contract, fixed public port, unrestricted restarts, unbounded request loop, or incompatible activation model, use Fixture C until the approved module owner has adapted and validated it. For this exercise select a fixture that retains the same private endpoint after restart by its approved configuration/port reservation mechanism; if port changes, document noncomparable endpoint and do not claim same-endpoint verification. No guessing a port. Stop if automatic socket/timer/path activation, restart policies, dependent services, privileged workloads, or external callers are not understood. Record original active/inactive state, approved startup/stop budget, known-good path and response contract (for the example `{"status":"ok"}`), exact config file identity, backup hash, file mode/ownership and expected dependencies. Ensure there is a known private missing path (do not delete the good input). Owner plans exact reversal before failure; if no approved procedure or safe owner, D is BLOCKED. Use B or O instead.

### 5.2 Bounded diagnostic capture (ordinary-user observer)

Run only in admitted D environment after owner verifies permissions, local manager, known unit, private path, and approved exact time window. Record baseline before the incident, then incident and recovered snapshots in separate fresh subdirectories. This is read-only observation, not a service mutation. Check local options, clock and unit-specific logs for privacy first; do not use sudo, broad journal or environment dumps. `status` nonzero can be an expected observation, other failures need interpretation. `MainPID=0` means no manager-reported main process at that snapshot, not proof all workers gone. Journal lines can be missing or truncated; retain raw stderr and rc and mark gaps. Set FROM and TO to actual UTC timestamps recorded by observer, not Fixture C times. `PORT` must come from trusted owner-confirmed actual port, and not be symbolic. The guard validates numeric range, not ownership. Before each phase owner confirms scope and no other service is involved. Use each phase tag once. Capture wrappers can report permission denied, command timeout, or nonzero status; stop on unexpected output. At most three snapshots: baseline, incident, recovered.

```bash
# Run from the fresh admitted workspace for path D only.
[ "$(id -u)" -ne 0 ] && [ "$(ps -p 1 -o comm=)" = systemd ] || exit 1
[ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
du -sk -- . | awk 'NR==1 {ok=($1 ~ /^[0-9]+$/ && $1<=5120)} END {exit !(NR==1 && ok)}' || exit 1
# Enter the actual phase, port and approved UTC time bounds interactively.
read -r -p 'Phase (baseline/incident/recovered): ' phase || exit 1
case "$phase" in baseline|incident|recovered) ;; *) exit 1 ;; esac
read -r -p 'Verified numeric private port: ' PORT || exit 1
[[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT <= 65535 )) || exit 1
read -r -p 'Actual UTC start (YYYY-MM-DD HH:MM:SS UTC): ' FROM || exit 1
read -r -p 'Actual UTC end (YYYY-MM-DD HH:MM:SS UTC): ' TO || exit 1
[[ $FROM =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\ [0-9]{2}:[0-9]{2}:[0-9]{2}\ UTC$ ]] || exit 1
[[ $TO =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\ [0-9]{2}:[0-9]{2}:[0-9]{2}\ UTC$ ]] || exit 1
from_epoch=$(date -d "$FROM" +%s) && to_epoch=$(date -d "$TO" +%s) || exit 1
(( to_epoch >= from_epoch && to_epoch - from_epoch <= 300 )) || exit 1
[ -d evidence ] && [ ! -L evidence ] || exit 1
mkdir -m 700 "evidence/$phase" || exit 1
E="evidence/$phase"
(
  lim=$(ulimit -f) || exit 1
  case "$lim" in unlimited) ulimit -f 128 || exit 1 ;; ''|*[!0-9]*) exit 1 ;; *) if [ "$lim" -gt 128 ]; then ulimit -f 128 || exit 1; fi ;; esac
  capture() {
    local tag=$1 rc; shift
    date -u +%FT%TZ > "$E/$tag.start" || return 1
    printf '%q ' "$@" > "$E/$tag.argv" || return 1
    printf '\n' >> "$E/$tag.argv" || return 1
    timeout 5s "$@" > "$E/$tag.out" 2> "$E/$tag.err"
    rc=$?
    printf '%s\n' "$rc" > "$E/$tag.rc" || return 1
    date -u +%FT%TZ > "$E/$tag.end" || return 1
    # status nonzero may be expected; every other error blocks this snapshot.
    if [ "$tag" = status ]; then [ "$rc" -eq 0 ] || [ "$rc" -eq 3 ]; else [ "$rc" -eq 0 ]; fi
  }
  capture status systemctl status lab-perf.service --no-pager --lines=5 || exit 1
  capture properties systemctl show lab-perf.service -p LoadState -p ActiveState -p SubState -p Result -p MainPID -p ExecMainCode -p ExecMainStatus -p InvocationID -p FragmentPath -p NeedDaemonReload || exit 1
  capture socket ss -H -ltnp "sport = :$PORT" || exit 1
  capture journal journalctl -u lab-perf.service -b --since "$FROM" --until "$TO" -n 30 --utc --no-pager || exit 1
) || { printf 'Incomplete snapshot; inspect existing evidence and stop\n' >&2; exit 1; }
du -sk -- . || exit 1
```

`date -d` here is GNU date; check installed syntax. A maximum 300 s log window and 30 entries are lab design choices; if evidence is truncated, owner may authorize a narrower window separately without violating total evidence limits. Nonzero status 3 is a common inactive/not-running state on systemctl; read its text and properties to distinguish inactive and failed, not a general pass. Other status values are captured but stop the snapshot. `--no-pager` avoids an interactive pager. The capture cannot tell whether a line contains secrets; use only preapproved synthetic service logs and sanitize before sharing. Do not collect `systemctl show` without filtering or blindly export environment values. `systemctl cat lab-perf.service --no-pager` may be inspected by owner privately only if backing files contain no secrets; compare relevant approved setting with loaded manager view and record sanitized exact diff. Never run `daemon-reload` as a diagnostic guess. A difference in backing and loaded configuration requires owner review, not proof of failure.

### 5.3 Controlled failure and recovery sequence (owner supervised)

| Step | Owner action and independent observer evidence |
|---|---|
| 1 baseline | Record original state and known-good backup; if originally inactive, owner starts the test unit once by the existing approved procedure for baseline. Record expected actual port, unit state and exact owned PID, existing synthetic input readable in service's context. Run one approved `/health` request and check complete contract. If baseline fails, do not inject failure. |
| 2 single failure | Owner uses the previously approved Module 02 configuration procedure to point only the known test input setting to the absent private path, leaving all other inputs and endpoint fixed. Do not delete any original file. Owner applies only the test unit activation procedure once (stop/start or restart as explicitly approved); if changing unit definition, validate the exact backing file first with `systemd-analyze verify` and review warnings, then owner reloads manager via approved `systemctl daemon-reload` and confirms the loaded definition. Daemon reload affects manager definitions, so isolated VM only. |
| 3 diagnose | Record actual UTC, invocation/PID, `Result`, `ExecMainStatus`, bounded journal and exact listener check. Run one negative `/health` request only on the approved private port after verifying no different owner. Expected path error, exit code 1 if fixture contract specifies it, no listener/refusal; observe actual. Check exact path via owner in service account/mount namespace context without changing permissions. Distinguish missing input after exec from 203/EXEC before application starts. |
| 4 hypotheses | H1 missing input; H2 port conflict; optionally H3 permission/mount mismatch. H1 predicts application-specific missing-path event and path absence; H2 predicts actual bind `EADDRINUSE` and existing owned listener; H3 predicts access/visibility mismatch even when shell path exists. Record evidence supporting and contradicting each. A client refusal cannot alone establish H1. |
| 5 restore | Owner restores the exact known-good config from backup with original permission/ownership and verifies content hash. Revalidate syntax and reload manager only if unit definition changed. Owner starts only `lab-perf.service` once (or approved restart if active), checking job completion and actual invocation. If start limit blocks, retain original failure and stop; owner may wait or explicitly approve targeted reset in separate procedure, not repeatedly restart. `systemctl start lab-perf.service` is illustrative of the exact authorized action, not a copy-and-run privileged instruction. No arbitrary start/reset, no enable/disable/mask. |
| 6 verify | Confirm restored path, exact listener and owner, manager properties and journal. Use the same client options, path, expected body, port and input twice for recovery (four total requests including baseline and incident). Verify no new relevant errors in the approved narrow window and owner-defined unaffected boundary. Rollback if incorrect output, unexpected state or regression; preserve failure evidence and use owner console/snapshot if needed. |
| 7 original state | If unit was originally inactive, owner stops only the approved unit via existing procedure; if originally active, restore its approved original running configuration/state. Verify actual listener/children/job state, backup hash, no unapproved changes and remaining budget. Reserve at most fifth request for intentional post-stop negative test if appropriate and if no different owner; otherwise don't probe. Never treat a deliberately stopped service as unexpectedly failed. |

The exact previous unit path, service account, approved backup commands and activation mechanism must come from the validated Module 02 fixture; absence blocks D, not an invitation to improvise root instructions. `systemd-analyze verify` validates unit structure and dependencies it can check, not application correctness. `systemctl daemon-reload` is needed for changed unit definitions, not necessarily app config file contents. A client timeout does not cancel a manager job. If restoration fails, stop and preserve evidence; use owner snapshot/console recovery plan. Do not restore a known bad configuration on a recovered production service. There is no production service in this lab.

### 5.4 Independent bounded HTTP/JSON test for D

Execute only after the owner confirms the exact IPv4 loopback endpoint belongs to the approved unit (or during the intended negative phase the endpoint is verified unoccupied and isolated). No external host, no proxy, no retry. The example contract is `{"status":"ok"}`; if the approved fixture has a different validated exact object, adapt the predicate before admission and record it, not after seeing the result. Count requests in `probe-ledger.txt` before launching, maximum five in this workspace. Manual ledger plus fresh tags are required; do not reset it to bypass budget. One-shot command below; repeat only with a fresh allowed tag and after owner review, not a loop. Negative expected outcome is recorded for analysis, not asserted by the positive predicate. Body/status/exit files are independent; on a failure do not delete them. Require local version's max-filesize support and the child cap. `PORT` must be freshly verified for each phase, not assumed from a stale shell variable.

```bash
# In D workspace, after owner confirms the actual endpoint for this phase.
[ "$(id -u)" -ne 0 ] && [ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
du -sk -- . | awk 'NR==1 {ok=($1 ~ /^[0-9]+$/ && $1<=5120)} END {exit !(NR==1 && ok)}' || exit 1
read -r -p 'Verified actual loopback port: ' PORT || exit 1
[[ $PORT =~ ^[1-9][0-9]{0,4}$ ]] && (( PORT <= 65535 )) || exit 1
read -r -p 'Tag (baseline/incident/recovered1/recovered2/closed): ' tag || exit 1
case "$tag" in baseline|incident|recovered1|recovered2|closed) ;; *) exit 1 ;; esac
[ -d evidence ] && [ ! -L evidence ] || exit 1
mkdir -m 700 "evidence/probe-$tag" || exit 1
D="evidence/probe-$tag"
# One unique allowed tag = one request attempt; retain even if it fails.
printf '%s %s\n' "$(date -u +%FT%TZ)" "$tag" >> evidence/probe-ledger.txt || exit 1
(
  lim=$(ulimit -f) || exit 1
  case "$lim" in unlimited) ulimit -f 128 || exit 1 ;; ''|*[!0-9]*) exit 1 ;; *) if [ "$lim" -gt 128 ]; then ulimit -f 128 || exit 1; fi ;; esac
  curl -q --noproxy '*' --connect-timeout 1 --max-time 3 --max-filesize 65536 \
    --silent --show-error --output "$D/body" --write-out '%{http_code} %{time_total}\n' \
    "http://127.0.0.1:$PORT/health" > "$D/meta" 2> "$D/err"
)
rc=$?
printf '%s\n' "$rc" > "$D/rc" || exit 1
cat "$D/meta"
if [ "$rc" -eq 0 ] && [ -f "$D/body" ]; then
    jq -e -s 'length == 1 and .[0] == {"status":"ok"}' "$D/body" > "$D/json.out" 2> "$D/json.err"
    jrc=$?
    printf '%s\n' "$jrc" > "$D/json.rc" || exit 1
else
    printf 'PENDING: transfer failed or body unavailable\n' > "$D/json.rc" || exit 1
fi
```

Independently check actual rc 0, HTTP 200 and jq rc 0 for each intended positive, not merely the final shell status. For negative phase record curl rc, HTTP placeholder, stderr, exact path error and independent service snapshot. If a different process owns port, no negative probe. Do not use `curl` against a real remote endpoint. JSON semantic equality is appropriate for this known synthetic contract; a real inference endpoint also needs approved functional output, schema, identity, latency and policy checks. Owner evidence verifies service account can read the input; an ordinary shell `test -r` in a different context is not sufficient. Distinguish request-level elapsed time from manager restart time. If no successful recovery or uncertain identity, no live pass; rollback or escalate.

## 6. Offline path O — original roadmap Fixture C

The following original simulated dataset is reproduced exactly. It is not an observed service journal, real clock, measured hardware or recorded incident. Its five simulated health checks are fixture data, not additional live requests. Use it when service evidence is unavailable.

```text
2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors
```

`P` is symbolic. These are invented observations; actual unit state, status and journal syntax must be checked. A competing branch: if a verified owned listener is already bound and a synthetic second service produces `EADDRINUSE`, investigate port conflict instead of assuming bad path. For hardware awareness, a different hypothetical kernel message reports an I/O timeout while a checkpoint stalls; SMART media error counters rise from 0 to 4. That supports escalation and backup verification, not a proven root cause or instruction to repair the drive. An illustrative thermal reading 75°C without model limit or throttle evidence is not proof of throttling. Trace fallback (invented): `openat(AT_FDCWD, "./absent-fixture.txt", O_RDONLY) = -1 ENOENT`. It is not an actual strace observation.

### 6.1 Worked timeline and hypotheses

| Evidence | Reasoning |
|---|---|
| 10:00:00 baseline good | Known prior success for symbolic endpoint P and contract |
| 10:00:05 configuration points to absent fixture | Candidate triggering change |
| 10:00:06 application exits 1 with missing-fixture message | Supports application input failure after launch; no bind evidence in this row |
| 10:00:07 client refusal | Availability symptom; no proof of mechanism by itself |
| 10:00:10 no listener, own path check fails | Independent supporting observations within same synthetic scope |
| 10:00:15 restore known-good path | Minimal intervention |
| 10:00:16 expected JSON | Functional recovery candidate |
| 10:00:20 five checks pass, no new lab errors | Independent simulated confirmation within specified window |

H1 missing required input is strongly supported by path observation, explicit application error, sequence and correction followed by success. H2 port conflict is not supported by this fixture's missing-path and no-listener observations; absence at a later snapshot does not logically exclude earlier contention. H3 permission/path visibility remains a possible alternative if path check was in wrong context; fixture identifies absent synthetic path, so do not invent a privilege change. To discriminate in a real experiment compare same invocation, path and access context and actual bind errno. Root cause claim must be bounded: the demonstrated mechanism is missing input, not necessarily why the configuration was introduced or why preventive validation failed. Separate trigger, mechanism, impact, recovery, residual uncertainty.

Worked arithmetic: change to application exit = 6−5 = 1 s; change to refusal = 7−5 = 2 s; refusal to path/socket inspection = 10−7 = 3 s; refusal to correction = 15−7 = 8 s; correction to first expected response = 16−15 = 1 s; refusal to first expected response = 16−7 = 9 s; refusal to independent verification = 20−7 = 13 s; baseline to independent verification = 20 s. Five successful checks / five attempted = 100% observed success in the simulated verification sample, not a production availability percentage. The incident start and continuous outage interval are unknown between checks; do not call 13 s exact downtime or MTTR. In a real run UTC clock may step and cross-source timestamps may differ; align boot/invocation and monotonic clock where available, preserve uncertainty.

### 6.2 Supplemental simulated cases (fresh, not actual recordings)

| Case | Supplied evidence | Competing hypotheses and discriminating test |
|---|---|---|
| A — correct path but port conflict | Existing private listener 127.0.0.1:P owner A; B logs bind EADDRINUSE; A returns expected JSON; B has no listening socket | H1 address conflict vs H2 failed input. Exact errno + A listener at same address/netns support H1. Check B's input separately; only close A if explicitly approved and A is synthetic. |
| B — active but unready | `ActiveState=active`, expected owned listener, curl rc 0 HTTP 200 body `{"status":"loading"}` | H1 not ready vs H2 wrong endpoint/instance. Confirm same instance/contract and startup log. Do not blindly restart or treat 200 as success. |
| C — timeout after accepted request | Curl rc 28, connect phase 0.02 s, total 3.00 s, application log waiting on dependency | H1 application wait vs H2 network/path failure after connect. Correlate same request, stage and dependency evidence; no automatic longer timeout or external traffic. |
| D — no visible PID | `ss` shows exact LISTEN but no process details; service manager inaccessible | H1 intended listener vs H2 another owner. Cannot establish ownership. Block mutations, ask authorized owner, use offline analysis. |
| E — unit fails before app start | Manager reports 203/EXEC and no startup marker; backing executable path present | H1 missing interpreter/loader vs H2 execute permission or mount restrictions. Check owner-approved execution context, not chmod 777 or dummy files. |
| F — apparent recovery, regression | Correct body returns; three comparable illustrative baseline durations 90,100,110 ms, recovery 105,130,145 ms; new error recorded | H1 persistent resource/dependency issue vs H2 sampling variability. Functional success alone insufficient; compare fixed workload and error evidence, owner reviews rollback trigger. |

Case F baseline median 100 ms; recovery median 130 ms; change +30 ms or +30%. Range 90–110 vs 105–145 ms. If illustrative approved median tolerance is +10%, upper bound = 110 ms, recovery breaches it. Three samples do not estimate stable tail percentiles. Error evidence is separate. Cost example (ILLUSTRATIVE, no cloud use): a service worker costing ₹120/hour for 2.0 hours of an incident investigation incurs ₹240 of allocated compute; 1.5 hours incurs ₹180; difference ₹60, or 25% of baseline allocated compute. This does not establish lost revenue, actual vendor charges or guaranteed savings; do not optimize by weakening readiness checks.

## 7. Offline contract validator and verification exercise

The independent analytical skill is checking three dimensions separately: transport, HTTP and body. Use only tiny supplied JSON files, not an arbitrary source. The jq predicate below is for the B contract. `-s` aggregates all input JSON values; exactly one value required. It rejects malformed JSON via parser nonzero, and multiple values via length, and requires exact expected object. As above, duplicate JSON object keys can collapse in jq; the known fixture has unique keys. The predicate is not proof of provenance or a general JSON security validator.

```jq
length == 1 and .[0] == {"status":"ok","fixture":"lab-perf"}
```

| Tiny input (SIMULATED) | Expected result |
|---|---|
| `{"status":"ok","fixture":"lab-perf"}` | true |
| `{"fixture":"lab-perf","status":"ok"}` | true (member order irrelevant) |
| `{"status":"loading","fixture":"lab-perf"}` | false |
| `{"status":"ok"}` | false |
| `{"status":"ok","fixture":"other"}` | false |
| `{"status":"ok","fixture":"lab-perf","extra":1}` | false |
| two separate correct JSON objects | false |
| empty input | false |
| malformed JSON | parser error, not a valid false measurement |

If jq is installed, evaluate with `printf '%s\n' '{"status":"loading","fixture":"lab-perf"}' | jq -e -s 'length == 1 and .[0] == {"status":"ok","fixture":"lab-perf"}'`; expect nonzero, record actual result, no network. A transport failure with stale previously valid body must fail overall. A 404 with successful transfer must fail the health contract; it may pass a deliberately specified negative route control. Develop a report with columns `run, phase, utc, relative_ms, unit_or_instance, endpoint, owner_evidence, curl_rc, http, json_check, evidence_label, result, limitation`. Never put N/A into a numeric computation. Missing or denied = unavailable, not zero. A live positive is only accepted if rc=0, HTTP=200, JSON pass and verified owner/endpoint. Live D additionally needs manager/log/config and original-state verification. Raw and derived evidence must be separable, not overwritten with fabricated expected values.

## 8. Common mistakes and troubleshooting

| Mistake / unexpected result | Correct response |
|---|---|
| Assuming a failed candidate means endpoint outage | Probe already verified incumbent within budget and compare actual bind error. |
| Assuming `EADDRINUSE` means a particular other service | Verify exact protocol/address/namespace/owner; do not kill by port. |
| Using public address or port scans to find a free port | Use OS-assigned 127.0.0.1:0 and actual bound endpoint. |
| Using `curl --fail` then discarding HTTP/body | Preserve transfer rc, HTTP code and raw body independently. |
| Treating 200 as healthy | Apply exact JSON predicate and verified owner, compare same contract. |
| Treating `status` nonzero as failed collection | Inspect actual state/rc and command stderr; expected failed unit may return 3. |
| `ss -p` missing owner | No ownership conclusion; stop mutation, use approved owner evidence. |
| Reloading daemon for any error | Only approved unit definition change needs reload; verify config vs manager. |
| Restarting to get fresh logs | Preserve existing invocation before correction; no repeated restart. |
| `journalctl` lacks lines | Check permissions, boot, window and limit; do not assert no errors. |
| Wrong PID or changed port between snapshots | Stop, establish identity, scope and comparable baseline. |
| Port rebind unexpectedly fails | No `SO_REUSEPORT`, no forced takeover. Retain evidence and escalate. |
| Timeout watchdog expires | Incomplete run; verify only known helper/service/child identity and sockets, owner cleanup. |
| Assuming rollback or stop successful from rc alone | Verify restored hash, original state, functional contract if originally active, and no unintended children/listeners. |
| Comparing three short samples as production p95 | Use explicit durations, sample count and limits, no production extrapolation. |

## 9. Independent exercises — no copied guided answers

Submit reasoning, supporting data, safety decision and a verification plan; do not generate additional failures outside an admitted run. The mentor should give new fixture inputs where needed. Do not copy the completed Fixture C timeline as your own observation.

1. New synthetic evidence: at 09:10:00 baseline works; 09:10:08 configuration validated; 09:10:09 new process logs EADDRINUSE; 09:10:11 incumbent returns correct body; 09:10:21 owner closes incumbent; 09:10:23 new owner responds correctly; 09:10:28 independent check passes. Calculate event intervals, distinguish contender failure from downtime and write two hypotheses with predicted evidence. Describe exact owner check before closure.
2. Without live changes, investigate a service showing `active (running)`, HTTP 200, body `{"status":"ok","fixture":"unexpected"}`. Develop an identity vs readiness hypothesis, select correct body predicate, and give acceptance/rollback criteria. Explain why rc=0 is insufficient.
3. A service exits with 203/EXEC; a later client rc 7 and no listener are observed. Present at least two execution-context alternatives, safe discriminating evidence, and the difference from missing-input-after-exec. No privileged command permitted.
4. A supplied `ss` row shows `[::]:P` without process info; the expected endpoint is 127.0.0.1:P. Explain dual-stack ambiguity and namespace scope; decide whether to probe or mutate and what evidence would unblock. Do not change sysctl or firewall.
5. Three fictional baseline health request times: 0.080,0.120,0.100 s. Recovery: 0.095,0.150,0.135 s. Calculate medians in ms, relative change and ranges; apply an approved +15% illustrative tolerance; explain sample limitations and why functional correctness still matters. Include a second candidate explanation for latency increase.
6. Independently create valid, wrong-field, missing-field, multiple-value and malformed synthetic JSON inputs offline. Predict and test the jq exit behavior, record actual results and explain why parser result does not verify the endpoint. Include a false health result with HTTP 200.
7. In a freshly admitted independent replay of B only, plan the experiment with a new OS-assigned port, preserve the baseline/incident/recovery contract, and explain each observation without the provided conclusion. Do not add more than five sequential bounded requests or repeat after failure. If no lab, use a new reviewer-provided simulated socket/event table and mark live competency pending. Include exact cleanup evidence and a decision for unexpected occupant.
8. For an approved D fixture (or a simulated reviewer-provided config diff if unavailable), write the owner change/backup/validation/rollback plan, capture scope and invocation, then a small incident report with impact, two hypotheses, discriminating evidence, functional verification, original-state check, remaining uncertainty and one preventive validation action with measurable completion criterion. No unit creation or unauthorized restart. Defend the plan without AI assistance.

## 10. Evidence, independent verification, stopping and restoration

### 10.1 Deliverables (learner-created, not curriculum additions)

| Artifact | Content / acceptance |
|---|---|
| `admission.txt` and context | Authorization, environment, isolation, exact tool versions and limits, original state, actual endpoint source |
| `diagnostic-tree.md` | Symptom-to-layer decision tree, two competing hypotheses and discriminating tests |
| raw socket/status/journal/client evidence | Separate stdout, stderr, rc, exact argv and timestamps; phase, PID/instance/boot where available |
| `timeline.md` | UTC and monotonic context, sequence, clock uncertainty, event intervals and explicit evidence labels |
| `contract-checks.tsv` | transport, HTTP, body result, owner proof and verdict, without treating unknown as zero |
| `change-and-rollback.md` | Exact authorized change, backup, restoration, stop criteria and scope; B socket lifecycle or D owner procedure |
| `verification.md` | Independent jq/identity check, matched before/after contract, latency/error interpretation and unaffected-boundary evidence |
| `cleanup.txt` | Original state and verified resource release, surviving uncertainty and owner escalation if necessary |
| `manifest.sha256` | Integrity for reviewed relative artifact files, not proof of authenticity or completeness |
| `independent.md` | Fresh reasoning/replay and limitations, mentor assessment |

Use OBSERVED only for actual admitted execution with scope, exact command/time and preserved result. DOCUMENTED means tool semantics; SIMULATED means supplied fictional dataset, RECORDED means real sanitized export with known source, time, permissions and provenance; none was supplied here. CALCULATED/ILLUSTRATIVE values are not measurements; HYPOTHESIS is untested; VERIFIED FINDING needs supporting independent evidence and discriminating test; PENDING/BLOCKED means unavailable/incomplete. Mark all missing data explicitly. Keep raw evidence private; redact identifiers, paths, addresses except symbolic loopback, invocation/host IDs, credentials, tokens, headers, unit environment and other people's processes from shared copy. Record how redaction changes evidence; hash retained original and sanitized export separately if retained. Do not share full logs. Review exact output size and avoid collecting unknown data.

### 10.2 Independent verification checklist

Read actual raw evidence, not only summary. Recalculate time intervals and latency units independently, confirm exact `EADDRINUSE` and same local endpoint for B, exact missing path in correct service context for D, same request contract before/after, matching identity and no new relevant errors in the measured window, and whether the original state is truly restored. Negative and positive controls are separate. Record the actual evidence for absence or presence of listeners (not just empty `ss` output when rc nonzero). Validate no surviving owned children, no extra probe attempts, and no unauthorized changes. For D compare backup/restored hash and owner-recorded mode/ownership and state; check owner-defined unaffected boundary without scanning unrelated services. If the prior state was active, a stopped unit is not restored. Use a small fresh independent analytical case and explain why the alternative explanation is less supported. Unknown means pending, not pass. Evidence hash detects later byte changes, not provenance. Compare all reported claims with raw artifacts; if conflict remains preserve both and escalate.

### 10.3 Evidence integrity and cleanup

After verification, make an explicit list of only reviewed regular files under the exact workspace, with safe relative names and no symlinks. Use `sha256sum --` on each known file to produce a manifest in a fresh file; verify with `sha256sum -c` only on your own reviewed manifest (not an untrusted file containing arbitrary paths). Example for B, after normal completion, while still in the confirmed workspace: `sha256sum -- mock53.py runner.rc evidence/mock-events.jsonl evidence/01-baseline.body evidence/03-recovery.body > manifest.sha256` and `sha256sum -c manifest.sha256`. This is a minimal example, not a complete evidence manifest: expand the explicit list to all retained reviewed artifacts and do not include the manifest itself. Do not overwrite an existing manifest; use a fresh name if necessary, record it. If a file is missing, do not regenerate raw evidence; record missing. Keep total evidence including report under 8 MiB; if unexpectedly large, halt further collection and consult owner. The 128 KiB per-file limit does not bound all files, and capture caps can cause incomplete results. For the expected B outputs (six ss snapshots with stdout/stderr, five curl pairs, four body/JSON validations, events, wrapper logs and small report) budget conservatively 40 files ×128 KiB = 5120 KiB = 5 MiB as a conservative approximate count before report and helper source, leaving roughly 3 MiB of the 8 MiB evidence envelope; count actual files and sizes rather than assuming. D's three captures × four commands × six small files may exceed 8 MiB if every file hits cap; check actual `du -sk` before every phase, and reserve a conservative margin of 3 MiB before another snapshot. Stop if remaining headroom less than expected worst case. Known synthetic logs should be tiny. Do not use filesystem exhaustion as an enforcement mechanism.

B: normal context closure and final empty listener snapshot plus exact child wait and wrapper status establish expected release in the isolated scope. If incomplete, ask owner to examine only known PID/start identity and port; do not kill by port or blindly repeat. D: owner restores original config and active/inactive state, verifies expected listener/children/job state and backup hash, checks no approved boundary changed. If restoration impossible, escalate using the previously validated console/snapshot procedure; do not attempt repair of unrelated units. Retain sanitized evidence per owner-approved retention. Individually remove only confirmed lab-created files after review, and `rmdir` verified empty directories. Never recursively remove a variable path, unrelated files, journal data or prior curriculum material. If retaining the workspace, note that data storage is deliberately retained rather than claiming full disk cleanup. No changes to firewall, routing, SSH, drivers, service enablement or security policy. No paid resource to release. Report STOPPED/PENDING if cleanup cannot be verified; do not start next exercise until owner resolves.

## 11. Acceptance criteria and mastery verification

| Gate | Required evidence |
|---|---|
| Safety veto | Approved scope, non-root observation, no unapproved actions, all bounded requests, headroom and rollback recorded; any safety breach blocks pass |
| Evidence veto | Raw vs derived separation, accurate labels, no invented observation, exact failure/response status, protected evidence |
| Analytical gate | At least two plausible hypotheses, discriminating test, correct timeline arithmetic and distinction between manager, listener, transport, status and body; independently solve fresh case |
| B live gate | Actual OS-assigned loopback port, exact owner/instance and EADDRINUSE, incumbent positive, replacement positive, wrong-route and shutdown negatives, exact JSON checks, no remaining owned listener/child, original no-listener state |
| D live gate | Existing approved unit, original state/backup, actual controlled path failure with correlated manager/journal and client evidence, minimal restoration, independent repeated successful contract, original state and unchanged owner-defined boundary, verified cleanup |
| Recovery and rollback | Actual restoration for live route, written owner escalation plan for unexpected outcomes, no unsupported recovery claim |
| Independent replay | Mentor reviews novel scenario, actual data and reasoning without copying guided answer; unavailable live gate stays pending |

Path O may satisfy analytical competency only after independently demonstrated reasoning; it cannot satisfy B or D live gates. B may satisfy local socket competency but not systemd operation. D may satisfy systemd path competency but not live second-bind competency unless B separately demonstrated. Roadmap G10 remains subject to path/permission correction, loopback health and service evidence; VM service live gate pending when unavailable. No automatic learner completion or module freeze. A failure can be a successful controlled negative test only when the predicted failure was independently verified within safety boundaries. If any gate fails, identify the exact missing observation, revise reasoning, use fresh authorized evidence and re-review; do not repeat harmful actions. Defend the change plan, failure mechanism and independent checks without AI. Hand off the sanitized timeline, decision tree, rollback and contract evidence for [Lab 08](08-build-incident-timeline-and-validate-remediation.md) and [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md). Consult the future [Labs index](README.md) and [module mastery assessment](../mastery-assessment.md) when available. Stop here; do not begin the next scheduled file automatically.
