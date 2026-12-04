# Linux `lsof`: Network Sockets and Process Ownership

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC02-Sockets-Ports-and-Connectivity-Testing/`  
**Original lesson number:** 09 · **Scheduled file:** 10/57  
**Status:** Review candidate; separate review report records unresolved checks.  
**Suggested study time:** 3–5 active hours, including practical work and revision (design estimate).

## 1. Purpose, prerequisites and learning outcomes

Imagine that you start a local model-serving demonstration, but it reports that its address is already in use. You can see a listening TCP socket with `ss`, but which program holds it? Is it the intended service, an earlier copy of your demonstration, a worker that inherited a listening socket, or an unrelated application? Should anything be stopped? The last question cannot be answered by the port number alone.

This lesson teaches a process-oriented view of network diagnostics using `lsof` (list open files). You will correlate a network endpoint with a process, its file descriptors and its execution context, then decide what evidence is still missing before proposing any action. The objective is not to memorize a command that finds a PID; it is to understand the relationship between an application and the resources it uses.

### 1.1 Prerequisite checkpoint

| Source | Knowledge to reuse |
|---|---|
| Stage 0 operating systems and process management | Processes, process identifiers, kernel/user space and file descriptors. |
| Linux module 00 | Authorization, tool provenance, bounded execution and evidence rules. |
| Linux module 01 | Quoting, shell variables, exit status, help, foreground processes and safe command execution. |
| Linux module 02 | UID, ownership, permissions, services, systemd and logs. |
| Linux module 03 | Structured evidence and sensitive-field redaction. |
| SC01 lessons 01–07 and 29 | Addresses, routing, namespaces, name resolution and configuration state. |
| [08 — `ss` and socket inspection](08-ss-listening-sockets-connections-and-port-inspection.md) | Local/peer endpoints, TCP/UDP state, listener versus accepted socket, and port filters. |

Before starting, explain the difference between a PID and a port, between a TCP listener and an established connection, and between a process running and a service being healthy. If these are unclear, revise the indicated prerequisites. Do not assume prior curriculum completion implies mastery.

### 1.2 Learning outcomes

By the end, you should be able to:

- Explain why network sockets appear in an open-file inspection utility.
- Select the appropriate `lsof` filter for protocol, address family, address, port, state and verified process identity.
- Explain the distinction between OR selection and AND selection, including its implications for diagnostic scope.
- Interpret process names, PIDs, users, descriptor numbers, socket types, endpoints and TCP states.
- Compare process-oriented `lsof` evidence with socket-oriented `ss` evidence and an independently known PID.
- Recognize permissions, namespaces, process sharing, descriptor reuse and sampling races as limits on ownership claims.
- Diagnose a controlled port conflict without terminating unrelated processes, changing permissions or weakening security.
- Produce a small, reproducible, privacy-aware ownership report and explain what is still unknown.

Learning rhythm: understand → predict → inspect → correlate → test a negative condition → verify cleanup → explain independently. The Python fixture below is supplied test infrastructure; Python programming is not a prerequisite. This lesson does not teach process-killing automation, advanced kernel tracing, container runtime internals or active port probing (Lesson 10 owns active connectivity testing).

## 2. Why network sockets are open files

Linux presents many resources through file descriptors. A file descriptor (FD) is a small integer in a process's descriptor table, used by the process to reference an open resource. Opening a regular file, creating a pipe and creating a socket can all yield descriptors, but the operations and semantics of these objects differ. A socket is not a regular file containing packets on disk.

```text
Process (PID 4200, UID 1000)            Kernel
+---------------------------+          +---------------------------+
| FD 0 -> terminal          | -------> | terminal object           |
| FD 3 -> listening socket  | -------> | TCP listener              |
| FD 4 -> accepted socket   | -------> | TCP connected endpoint    |
| FD 5 -> log file          | -------> | open regular file         |
+---------------------------+          +---------------------------+
```

The process's FD table points to kernel-managed open resources. When an application creates a socket, the kernel maintains its endpoint and transport state. `bind()` associates the socket with a local address; `listen()` enables incoming TCP connections; `accept()` yields another socket for an accepted connection. The listening socket remains available for later connections. UDP does not have the same listening/accept lifecycle. Reuse Lesson 08 for the full socket lifecycle.

Two processes can both have FD 3 while referencing completely different sockets. Conversely, duplicate descriptors or inherited/passed descriptors can reference the same underlying open socket. FD numbers may be reused after closure. The meaningful observation is the combination of process context, descriptor and resource identity at a particular time.

On Linux, `/proc/<pid>/fd/<fd>` is a symbolic link representing a descriptor. For a socket, reading the link commonly yields a value of the form `socket:[123456]`. The number is an inode identifier useful for correlation at the time of observation, not a globally permanent service identity. It may be reused; some environments restrict or omit the relevant information. Do not open or read the descriptor target just to inspect it. `readlink` returns link metadata without consuming data from the socket.

### 2.1 Sharing and identity

```text
PID 4200 FD 3 ----+
                  +----> socket:[123456] ---> 127.0.0.1:18080 LISTEN
PID 4200 FD 7 ----+
                  |
PID 4201 FD 3 ----+    (possible inherited/shared reference)
```

Duplicating one descriptor does not create an independent listening endpoint. A server may also distribute a listening socket across workers. A supervisor may hold it for socket activation. On the other hand, distinct sockets can share a local address/port in carefully configured cases (for example `SO_REUSEPORT`), with different resource identities. Therefore distinguish a row in a report, a file descriptor, an underlying socket, a process, a service and a logical application. These are not interchangeable counts.

Worked example: two processes each hold one FD to socket A; one of them has a duplicate FD to A and an FD to socket B. There are four FD references, two distinct socket objects and two processes. None of those counts tells you the number of end users. If one descriptor closes, the other references can keep socket A open. If every reference is closed, ordinary kernel connection teardown may still retain protocol state such as TCP TIME-WAIT; that state need not have a live user-space FD.

## 3. What `lsof` does and when to use it

`lsof` is an observational utility for listing open resources associated with processes. On Linux it obtains process and file/socket information from interfaces including procfs; the exact collection implementation depends on the build and OS. It collects a snapshot, not an atomic transaction over the entire machine. It does not connect to an application to discover its health. It is not a packet capture or a remote scanner.

| Question | Prefer | Reason |
|---|---|---|
| Is my approved TCP port listening locally? | `ss` | Direct socket-state view. |
| Which visible process and FD hold that listener? | `lsof` with scoped selection; `ss -p` as corroboration | File-reference and process association. |
| Does a known test PID hold any IP network descriptors? | `lsof -a -p ... -i` | Intersection of process and network selections. |
| Is the process alive and what UID owns it? | `ps` with exact PID and explicit fields | Process metadata. |
| Does a specific owned FD still refer to the same socket? | `readlink` on its exact procfs entry | Individual descriptor observation. |
| Is the application ready to serve an expected request? | Later application-protocol test | Neither a descriptor nor a listener proves readiness. |

A broad `lsof` listing can include files, directories, executable references, Unix-domain sockets, pipes and other objects. This lesson uses only selected network descriptors. `-i` refers to Internet-style networking, not every interprocess communication mechanism; a Unix-domain socket does not necessarily appear under `-i`. An application can communicate via a Unix-domain socket without any TCP or UDP port. Do not run a machine-wide inventory in a shared or sensitive environment just because a command is observational.

## 4. Command syntax, flags and selection logic

General shape: `lsof [options]`. Use `command -v lsof`, then inspect `lsof -v`, `lsof -h` and `man 8 lsof` if installed. Some help/version text appears on stderr. Confirm the local implementation; the examples target typical Linux lsof. In Debian/Ubuntu the usual package is `lsof`, separate from iproute2. Check the approved release package archive and stage installation policy if it is absent. Do not install packages in a shared or unauthorized environment merely to make this exercise pass.

| Option | Meaning / constraint |
|---|---|
| `-n` | Retain numerical network addresses instead of converting them to hostnames. |
| `-P` | Retain numerical port values instead of service labels. |
| `-l` | Retain numeric user identifiers instead of login-name conversion; lowercase L. |
| `-i` | Select IP network files; optional attached family/protocol/address/port expression. |
| `-i4`, `-i6` | Select IPv4 or IPv6 when supported. |
| `-iTCP`, `-iUDP` | Select the corresponding transport protocol. |
| `-p PID` | Select an identified process. A comma-separated list expresses alternatives. |
| `-a` | Intersect selection groups; place once for the command. |
| `-sTCP:LISTEN` | Include TCP listener state; pair with the Internet/protocol selector. |
| `-sTCP:ESTABLISHED` | Include established TCP state (different spelling from `ss` ESTAB output). |
| `-u UID` | Select process-user group; use only a specifically authorized account and combine with PID when appropriate. |
| `-d FD` | Select descriptor number or descriptor class; combine with verified PID and `-i` for this lesson. |
| `-F` | Structured field-oriented output, with field identifiers rather than display columns; consult local manual before parsing. |
| `-t` | PID-only output; loses resource context and implies warning suppression on common implementations. Not used for destructive pipelines. |

These are observational options for the documented commands, not blanket permission to enumerate processes. `-nP` is especially helpful because numeric ports and addresses can be compared directly with `ss` without service aliases. It is not a complete security or privacy boundary; UID/name conversion, implementation behavior and system policy may still matter. Use numeric `-l` for evidence where suitable. Use numerical filter values, not DNS names, in the lab.

### 4.1 Internet selector grammar

The attached argument to `-i` can specify a family, protocol, numerical address and port, in the order family → protocol → `@address` → `:port`. The family is `4` or `6`; protocol names include `TCP` and `UDP`; IPv6 literal addresses in address selectors need brackets. For example, the **illustrative**, not assigned, port 18080 can be written `-i4TCP@127.0.0.1:18080`; for IPv6 use `'-i6TCP@[::1]:18080'`. Quote the entire selector when substituting a variable, such as `"-i4TCP@127.0.0.1:$PORT"`, to prevent shell word splitting and globbing.

An Internet selector can match an address or port on either endpoint, not only the local one. To find a listener, include its TCP state. To determine direction in an established connection, inspect both endpoints and compare with the local/peer interpretation from `ss`. A wildcard listener may not match a specific local IP filter; investigate an explicitly authorized port without the address restriction only in an admitted private environment. IPv4-mapped IPv6 sockets may appear under the IPv6 family selector. A UDP endpoint is not a TCP listener even when a user colloquially calls it a listening port.

### 4.2 OR versus AND: a worked reasoning exercise

Assume the following synthetic inventory:

| Row | PID | FD | Type | Endpoint |
|---|---:|---:|---|---|
| A | 4200 | 3 | TCP LISTEN | 127.0.0.1:18080 |
| B | 4200 | 4 | UDP | 127.0.0.1:18081 |
| C | 4200 | 5 | REG | demo.log |
| D | 4300 | 3 | TCP LISTEN | 127.0.0.1:18082 |
| E | 4300 | 4 | TCP ESTABLISHED | 127.0.0.1:51000 → 127.0.0.1:18080 |

Let P be resources belonging to PID 4200 and I be IP network files. P = {A,B,C}; I = {A,B,D,E}. A union P ∪ I gives five rows; intersection P ∩ I gives two. With positive PID and Internet selection groups, lsof normally uses OR unless `-a` is specified. Thus `-p 4200 -i` could return all five synthetic rows, while `-a -p 4200 -i` selects A and B. **Do not run the unbounded OR form on your system.** It is a conceptual demonstration of why an apparently narrow command can reveal unrelated resources.

Multiple entries within one selection group are generally alternatives before that group is combined with others. Two `-i` selectors do not necessarily mean an intersection of two network conditions. Construct a single address/protocol/port expression when those constraints must hold together. Some negation and state-selection options have special rules; consult the installed manual instead of treating every option as a Boolean expression. In this lesson all live queries use positive, narrowly scoped selections.

## 5. Reading the output correctly

The following table is an **illustrative** lsof-style report, not actual executed output. PIDs, descriptor numbers, identifiers and ports are invented.

```text
COMMAND  PID  USER  FD  TYPE  DEVICE  SIZE/OFF  NODE  NAME
python3  4200 1000  3u  IPv4  12001       0t0   TCP   127.0.0.1:18080 (LISTEN)
python3  4200 1000  4u  IPv4  12002       0t0   TCP   127.0.0.1:18080->127.0.0.1:51000 (ESTABLISHED)
python3  4200 1000  5u  IPv4  12003       0t0   UDP   127.0.0.1:18081
```

| Column | How to interpret it |
|---|---|
| COMMAND | Reported process command name, possibly truncated; not a verified binary path, full command line, deployment identity or proof of benign intent. |
| PID | Process number in the observer's visible PID context. Can be reused. |
| USER | User associated with the process, displayed as a name or numeric identifier. Not the identity of the remote client or proof of ownership of the data. |
| FD | Descriptor number plus possible access-mode/lock notation. `3u` usually denotes descriptor 3 open for reading and writing. Other labels can be nonnumeric (cwd, txt, etc.). |
| TYPE | Resource type such as IPv4, IPv6 or REG. |
| DEVICE | Device or implementation-dependent identifying information; for Linux IP sockets an identifier may appear here. Do not universally assume this column is a device major/minor pair or an inode. |
| SIZE/OFF | Size or offset when applicable; a zero displayed for a socket is not proof of zero bytes transmitted. |
| NODE | File node/inode or protocol-related value depending on resource and implementation; may show TCP/UDP. |
| NAME | Endpoint description, possibly `local->peer`, with protocol state when supported. Wildcard `*` is not an external-reachability test. |

One row is a report of an open reference, not a one-to-one mapping to an application request. The illustrative first and second TCP rows use the same local port but represent distinct socket objects. The accepted socket has a peer; the listener does not have a single established peer. The third row is UDP and has different communication semantics.

Use a second source to validate a reported identifier. For example, given your own PID and descriptor, compare the corresponding `/proc` link with a scoped `ss -e` output if an inode is available. Do not claim a match based on identical-looking numbers without checking what each field means. Structured output with `-F` can avoid relying on column positions, but still requires a parser that respects record boundaries, missing values and dialect differences. Do not use whitespace splits of arbitrary filenames for a production inventory.

## 6. Ownership, permissions and namespace boundaries

The word ownership has several meanings. The UID on a process describes its execution identity. The holder of an FD is a process (or thread sharing a descriptor table) that has access to an open object. The user that launched a service, the supervisor responsible for it, the socket's reported UID and the team responsible for its operational health can be different entities. A process can change credentials or receive an already-open descriptor. A shared FD reference does not prove which process reads data or accepts connections.

### 6.1 Why process metadata can be absent

Both tools have visibility boundaries. An ordinary user may see a TCP socket in `ss` while its process annotation is unavailable. procfs permissions, `hidepid`, ptrace access checks, security policy, namespace placement and implementation-specific restrictions may limit `lsof` or `/proc` results. A process might also exit while the inspection occurs. Even same-UID access is not guaranteed. A lack of rows or a missing `users:` annotation is not a proof of no socket or no owner.

Never use `sudo`, change `/proc` mount options, disable security controls, join another namespace, or add capabilities simply to remove a diagnostic restriction. Request approved evidence from the system owner if you are not authorized to inspect it. A scoped tool may still internally inspect many kernel objects to find matches; that does not authorize unrestricted output collection.

### 6.2 Containers and network namespaces

A network namespace supplies a networking context including its own interfaces, routes and socket space. PID namespaces separately affect process numbering and visibility. A container can share the host network namespace but have a separate PID namespace. In that case a port may be visible from the host, while PID metadata differs inside the container. Another container can have its own loopback and use the same numerical port without sharing the same socket. A port published by a runtime might involve forwarding rules or a proxy; an application inside a container is not necessarily directly visible as the same process or listener on the host.

`/proc/<pid>/net` describes network information for the process's network namespace, not only sockets owned by that PID. `/proc/<pid>/fd` is the process-specific descriptor view. Confusing them leads to erroneous attribution. Also, inherited or passed sockets may belong to a network namespace different from the process's current namespace. Do not infer absence solely from one namespace listing.

### 6.3 Environment compatibility

Native Linux and ordinary VMs normally provide Linux procfs and iproute2, but package versions, privileges and security policy vary. WSL2 runs a Linux kernel in a managed environment; Windows-side listeners, forwarding and firewall controls are not comprehensively represented by a Linux guest's process inventory. Older or different WSL environments may expose different kernel behavior. A minimal container might omit both lsof and procps; a mounted procfs may show a restricted PID view, and the networking context can differ from the host. Do not mount the host procfs, enable privileged mode or install extra capabilities to obtain a more complete listing. Cloud security groups and remote service reachability are not established by local socket ownership. On non-Linux systems lsof may exist but use different collection mechanisms, output fields and supported options; ss and Linux-specific procfs assumptions are not portable. Record the actual environment, check installed documentation and use the authorized owner's evidence for resources outside your visibility. The fixture is intentionally Linux-specific.

### 6.4 Service activation and process supervision

In a systemd-managed environment a `.socket` unit can hold an endpoint and activate a corresponding service. A reverse proxy or a supervisor can be the observed listener rather than the intended worker. A service's main PID may differ from the worker that holds the FD. Use the authorized unit inventory, explicit unit identity, cgroup context and scoped logs to establish the relationship. Do not equate COMMAND with the unit name. If the systemd manager is not running (common in minimal containers), the presence of `systemctl` does not make service metadata available. No systemd changes are required here.

## 7. Comparing `lsof`, `ss` and `ps`

| Dimension | `lsof` | `ss` | `ps` |
|---|---|---|---|
| Primary perspective | Open resources held by visible processes | Socket state in queried network context | Process metadata |
| Scope selection | PID, UID, FD, endpoint, protocol, state | Family, protocol, address, port, state | PID and process selection |
| Listener without visible PID | Might be omitted | May still appear | Not a socket listing |
| Shared descriptors | May show multiple FD/process references | Socket row may contain multiple process/FD annotations | Shows processes, not their socket references |
| TIME-WAIT | May have no process FD to report | Can show retained transport state | Cannot infer TCP state |
| Health or accessibility proof | No | No | No |

A successful diagnostic normally triangulates at least two independent views. For an owned test process, the fixture itself supplies the PID, FD and assigned endpoint. `ss` then reports a socket independently. `ps` reports process identity, and lsof when available provides its resource mapping. A difference is a prompt to examine state, scope, timing and permission—not a reason to choose whichever output matches your expectation.

For `ps -p "$MOCK_PID" -o pid,uid,comm`, `-p` selects a known PID and `-o` selects minimal fields. The reported name is not the full argument list. Avoid `ps aux`, environment dumps, arbitrary `/proc` reads and command-line logging: inference/API services may carry confidential arguments or credentials. Do not use PID matches as input to `kill`, `pkill`, `fuser -k` or `ss -K`. Corrective actions require a separate approved service-level procedure.

## 8. Exit status and evidence reliability

`lsof` commonly returns zero for a successful matching query and a nonzero status (often 1) when no requested match is found or when a selection/error condition prevents success. A nonzero status alone is not enough to distinguish those cases. Some versions offer `-Q` to make missing search results nonfatal; do not use it for the negative test. Preserve stderr and the actual status, and consult the installed manual. `ss` can return zero while showing no matching rows. `ps` can fail if a PID is missing or inaccessible. None of these statuses is a service-health contract.

Use an outer execution cap as taught upstream: GNU `timeout -k 1s 5s` allows the command up to five seconds before the timeout signal, with a further one-second kill-after safeguard. Common GNU timeout results include 124 for a timed-out command, 125 for timeout's own error, 126/127 for invocation problems and 137 for SIGKILL; a command could itself return the same code, so use diagnostics too. The limit is a safeguard, not a real-time guarantee. Avoid repeat mode; network/process inventory can be expensive in a large environment. Do not suppress errors to produce a tidy report.

### 8.1 Diagnostic sequence for a port conflict

```text
Application reports EADDRINUSE
  |
  +-- Identify exact address, family, protocol, port and namespace
  |
  +-- Query the approved endpoint with ss (read-only)
  |     +-- No row? Check family, bound-inactive/closing state,
  |     |           visibility, race and the actual application error.
  |     +-- Row? Record state and binding; do not act yet.
  |
  +-- Correlate visible PID + FD using lsof, ps and owned evidence
  |     +-- Unverified/missing identity? Stop, escalate.
  |
  +-- Identify service purpose, ownership, dependencies and impact
  |
  +-- Choose approved resolution (e.g. different lab port)
        +-- Verify the new endpoint and intended application outcome.
```

EADDRINUSE can arise from overlapping wildcard/address-family binds, an already bound but not listening socket, a relevant closing state or reuse-option interactions. A TCP listener lookup alone does not cover all possible conflicts. Permission-denied errors differ from address-in-use failures. If the service is yours, prefer a newly allocated lab port instead of disturbing a working service. A real production conflict needs the responsible owner, change authorization, impact analysis, recovery plan and a post-change service check. This lesson never requires a process termination to resolve the conflict.

## 9. Environment, authorization and preparation

Follow module 00's actual lab admission and safe-command policy before any hands-on work. Use a dedicated disposable Linux VM or otherwise explicitly authorized private lab, ordinary UID, synthetic traffic, no confidential workloads, no public access and no changes to network configuration. Loopback is scoped to a network namespace, not restricted to a single user; other local processes could connect. Do not use a shared host where isolation cannot be established. Record scope and stop if unsure. No GPU or paid cloud resources are needed.

Required for full hands-on practice: Bash, GNU timeout, Linux `ss` (iproute2), `ps` (procps), readable own-process procfs, Python 3 standard library and `lsof`. If unavailable, use the authorized local fallback or paper exercises and mark missing practical evidence pending. Do not install packages, change privileges, start a daemon, or modify existing services without separate approval. Verify tool identity and installed documentation.

The fixture uses a process-local TCP listener and a UDP socket bound to `127.0.0.1` on kernel-assigned ports, one duplicate descriptor, one loopback TCP client and a single small UDP message. It closes its own resources with context managers. It has no public binding, no external queries, no network scans and no user-supplied targets. It does not expose a shell or read unrelated data. The fixture checks that its accepted peer is the expected client; if another process connects first, it stops. If your environment cannot guarantee private scope, do not run it. Use no more than two runs per session, with a 90-second outer bound per run; typical duration is much shorter. Tool subprocesses have individual five-second limits.

### Guided activity 1 — admission and tool detection

In a fresh approved Bash session as an ordinary user, run:

```bash
id -u
for tool in ss ps python3 timeout lsof; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable\n' "$tool"
    fi
done
ss -V
python3 -V
if command -v lsof >/dev/null 2>&1; then
    timeout -k 1s 5s lsof -v
fi
```

Confirm the UID is not zero and that the required local tools are present. If lsof is absent, continue only with the fallback fixture, not an unauthorized install. Tool availability alone is not permission to proceed. Record versions and any limitations in the lab evidence. Do not run broad process or socket inventories in this activity.

### Guided activity 2 — predict the resource graph

Draw a listener FD, duplicate FD, client FD, accepted FD and UDP FD for a single process. Before running the fixture predict which pairs share an inode, which sockets share a local TCP port and whether UDP can bind the same numerical port independently (the actual fixture uses separately allocated ports; equal-port sharing is only conceptual here). Predict what happens when just the duplicate FD closes. Revisit §2 if uncertain.

## 10. Guided activity 3 — controlled ownership fixture

In a new private workspace, save the supplied Python block as `socket_ownership_lab.py`. Create the directory with a restrictive umask in your approved lab; check the printed path, permissions and available resources. Use a fresh file, not an existing lesson or script.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/socket-owner-lab.XXXXXXXX") && cd "$LAB_DIR" && pwd
```

Read the script first. It launches only scoped read-only subprocesses, checks its effective UID, uses bounded execution, validates exact endpoints, compares the same socket's FD references, and performs an intentionally failed bind solely against its still-owned listener. The duplicate FD exercise does not create another socket. The optional lsof checks are conditional; a missing tool is explicitly pending. The fixture will fail rather than silently accept an unexpected `lsof` result. The Python source is supplied test infrastructure, not material you need to write from scratch at this stage.

```python
import errno
import os
import re
import shutil
import socket
import subprocess


def require(condition, label):
    if not condition:
        raise RuntimeError(label)
    print('PASS:', label, flush=True)


def run(args, allowed=(0,)):
    result = subprocess.run(args, text=True, capture_output=True, timeout=5)
    print('COMMAND:', ' '.join(args), 'status=', result.returncode, flush=True)
    if result.stdout:
        print(result.stdout.rstrip(), flush=True)
    if result.stderr:
        print('stderr:', result.stderr.rstrip(), flush=True)
    if result.returncode not in allowed:
        raise RuntimeError('Unexpected command exit status')
    return result


def fd_target(fd):
    return os.readlink(f'/proc/self/fd/{fd}')


def own_lsof(*args, allowed=(0,)):
    return run(['lsof', '-nPl', '-a', '-p', str(os.getpid()), *args], allowed)


if os.geteuid() == 0:
    raise SystemExit('Stop: ordinary authorized lab account required')
for tool in ('ss', 'ps'):
    if shutil.which(tool) is None:
        raise SystemExit(f'Pending: {tool} unavailable')

pid = os.getpid()
uid = os.geteuid()
print('Fixture PID=', pid, 'UID=', uid, flush=True)
has_lsof = shutil.which('lsof') is not None
if not has_lsof:
    print('PENDING: lsof unavailable; fallback only', flush=True)

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
    listener.settimeout(2)
    listener.bind(('127.0.0.1', 0))
    listener.listen(2)
    port = listener.getsockname()[1]
    fd = listener.fileno()
    target = fd_target(fd)
    print('Owned TCP port=', port, 'FD=', fd, 'target=', target, flush=True)
    require(re.fullmatch(r'socket:\[\d+\]', target) is not None,
            'listener FD refers to a socket')
    duplicate = os.dup(fd)
    try:
        require(duplicate != fd and fd_target(duplicate) == target,
                'duplicate descriptors reference the same socket')
        result = run(['ss', '-H', '-ltnpe', f'sport = :{port}'])
        require(f'127.0.0.1:{port}' in result.stdout, 'ss identifies owned listener')
        require(f'pid={pid},' in result.stdout, 'ss reports expected PID')
        observed_pairs = {(int(p), int(f)) for p, f in re.findall(r'pid=(\d+),fd=(\d+)', result.stdout)}
        require({(pid, fd), (pid, duplicate)}.issubset(observed_pairs),
                'ss reports both exact PID/FD associations')
        require(f'ino:{target[8:-1]}' in result.stdout.split(),
                'ss inode matches independently observed FD link')
        identity = run(['ps', '-p', str(pid), '-o', 'pid=,uid=,comm='])
        fields = identity.stdout.split(maxsplit=2)
        require(len(fields) == 3 and fields[:2] == [str(pid), str(uid)],
                'ps corroborates PID and UID')
        if has_lsof:
            match = own_lsof(f'-i4TCP@127.0.0.1:{port}', '-sTCP:LISTEN')
            require(f'127.0.0.1:{port}' in match.stdout and '(LISTEN)' in match.stdout,
                    'lsof reports expected listener')
            # Numeric FD field can have an access-mode suffix; compare row identifiers.
            rows = [line.split() for line in match.stdout.splitlines()[1:] if line.strip()]
            seen = {re.match(r'^\d+', row[3]).group() for row in rows
                    if len(row) >= 4 and row[1] == str(pid) and re.match(r'^\d+', row[3])}
            require({str(fd), str(duplicate)}.issubset(seen), 'lsof reports both FD references')
    finally:
        os.close(duplicate)
    require(fd_target(fd) == target, 'original descriptor survives duplicate close')

    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as conflict:
        try:
            conflict.bind(('127.0.0.1', port))
        except OSError as exc:
            require(exc.errno == errno.EADDRINUSE, 'expected owned-port bind conflict')
        else:
            raise RuntimeError('Unexpected duplicate bind success')

    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as client:
        client.settimeout(2)
        client.connect(('127.0.0.1', port))
        accepted, peer = listener.accept()
        with accepted:
            accepted.settimeout(2)
            require(peer == client.getsockname(), 'accepted peer is expected client')
            require(accepted.getsockname() == listener.getsockname(),
                    'accepted socket and listener share local endpoint')
            require(fd_target(accepted.fileno()) != target,
                    'accepted socket is a different resource')
            connected = run(['ss', '-H', '-tnp', 'state', 'established',
                             f'( sport = :{port} or dport = :{port} )'])
            pairs = {(int(p), int(f)) for p, f in re.findall(r'pid=(\d+),fd=(\d+)', connected.stdout)}
            require(len(connected.stdout.splitlines()) == 2 and
                    {(pid, client.fileno()), (pid, accepted.fileno())}.issubset(pairs),
                    'two owned loopback connected endpoints visible')
            if has_lsof:
                match = own_lsof(f'-i4TCP:{port}', '-sTCP:ESTABLISHED')
                require('(ESTABLISHED)' in match.stdout, 'lsof established selection returns a match')
            # Exact receive length, not a claim that a single TCP recv always returns all bytes.
            client.sendall(b'owner')
            received = bytearray()
            while len(received) < 5:
                part = accepted.recv(5 - len(received))
                if not part:
                    raise RuntimeError('Unexpected EOF')
                received.extend(part)
            require(bytes(received) == b'owner', 'exact synthetic TCP payload received')

    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as udp:
        udp.settimeout(2)
        udp.bind(('127.0.0.1', 0))
        udp_port = udp.getsockname()[1]
        result = run(['ss', '-H', '-lunp', f'sport = :{udp_port}'])
        require(f'127.0.0.1:{udp_port}' in result.stdout and f'pid={pid},' in result.stdout,
                'UDP socket and PID visible')
        if has_lsof:
            match = own_lsof(f'-i4UDP@127.0.0.1:{udp_port}')
            require(f'127.0.0.1:{udp_port}' in match.stdout, 'lsof UDP selection matches')
            all_ip = own_lsof('-i')
            require(f'127.0.0.1:{port}' in all_ip.stdout and f'127.0.0.1:{udp_port}' in all_ip.stdout,
                    'lsof PID AND IP selection includes both owned endpoints')
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sender:
            sender.bind(('127.0.0.1', 0))
            sender.sendto(b'lab', ('127.0.0.1', udp_port))
            data, source = udp.recvfrom(16)
            require(data == b'lab' and source == sender.getsockname(), 'UDP payload and sender verified')
    gone_udp = run(['ss', '-H', '-lun', f'sport = :{udp_port}'])
    require(not gone_udp.stdout.strip(), 'no matching UDP listener after closure')

# Socket closure via context manager is independent of the diagnostic tools.
gone_tcp = run(['ss', '-H', '-ltn', f'sport = :{port}'])
require(not gone_tcp.stdout.strip(), 'no matching TCP listener after closure')
if has_lsof:
    missing = own_lsof(f'-i4TCP@127.0.0.1:{port}', '-sTCP:LISTEN', allowed=(1,))
    require(not missing.stdout.strip(), 'negative lsof listener selection (inspect stderr separately)')
    print('lsof branch executed; inspect each diagnostic before accepting evidence', flush=True)
else:
    print('PENDING: lsof positive and negative tests not performed', flush=True)
print('Fixture finished; no persistent service was created', flush=True)
```

Run the file only from the authorized workspace in which you saved it. If any gate fails, stop; do not weaken permissions or retry repeatedly. The output includes process and endpoint identifiers of this fixture; keep it private and redact before sharing. The outer limit also bounds the cumulative runtime of subprocesses and socket operations.

```bash
timeout -k 1s 90s python3 socket_ownership_lab.py
rc=$?
printf 'Fixture exit status=%s\n' "$rc"
```

Check the status immediately. A zero fixture status means its implemented checks completed, not that missing-tool branches executed. A traceback or timeout invalidates unobserved later results. Context-managed sockets close even if ordinary exceptions occur; an external termination closes descriptors when the process exits, but confirm the actual listener no longer exists. If the final filtered query unexpectedly shows a row, it may be a reused port or an unrelated process. Do not stop that process; record the observation and escalate. TCP TIME-WAIT may remain, so the cleanup check asks specifically about listeners, not all TCP state. Do not run another fixture until the prior run has ended.

### What to observe and why

- The first `fd_target` result is the independently known FD-to-socket link. The duplicate FD should have the same link; it proves two references, not two listeners.
- `ss -H -ltnpe` provides a scoped socket snapshot, with process/extended metadata where visible. A PID and FD match is corroboration, not an assertion that this is the only holder on the system.
- `ps` provides a separate process identity view. It does not identify the application purpose; the fixture provenance establishes that purpose.
- The controlled duplicate bind tests a known occupied address without interacting with a production port.
- The accepted TCP socket has its own resource identity but shares the server local endpoint. The client has its own endpoint; both appear in the loopback namespace. Do not count the two rows as two distinct client sessions.
- UDP is checked separately: endpoint and process association do not prove delivery. The small verified datagram provides additional evidence within this fixture only.
- The final queries compare the post-closure state. They do not reserve the port or guarantee that it stays free.

## 11. Guided activities 4–7 — lsof inspection patterns

These are **conditional templates**, not automatically executable blocks. Use only an explicitly authorized running own service with verified PID, port and family, such as an instructor-provided foreground mock. The automated fixture in §10 already executes equivalent scoped patterns when lsof exists; do not retype its historical PID/port after it exits. If using the roadmap mock, its actual PID must be independently supplied or confirmed through the known launch context, not guessed from a name search. Verify effective UID, service provenance and namespace before substituting values. `MOCK_PID`, `PORT`, `UDP_PORT`, `OWN_FD` and `LAB_UNIT` are not preconfigured variables. Check that PIDs/FDs are positive numeric values (FD zero is possible, but this lab uses a known socket FD), ports are 1–65535 and the values correspond to your active fixture; unset or uncertain means stop. Do not apply to arbitrary systems.

### Activity 4 — find a listener and compare

| Command template | Interpretation |
|---|---|
| `timeout -k 1s 5s lsof -nPl -a -p "$MOCK_PID" "-i4TCP@127.0.0.1:$PORT" -sTCP:LISTEN` | Process AND scoped IPv4 endpoint AND TCP listener. |
| `timeout -k 1s 5s ss -H -ltnp "sport = :$PORT"` | Kernel TCP listener view scoped by local port; inspect family and local address as well. |
| `timeout -k 1s 5s ps -p "$MOCK_PID" -o pid,uid,comm` | Current visible process identity; command name only. |

Predict the local endpoint and whether it appears in each tool. Then compare PID, UID, FD and address. If PID visibility is absent, record the limitation rather than using elevated rights. In an entirely dedicated authorized VM, the roadmap's port-only template `lsof -nP -iTCP:"$PORT" -sTCP:LISTEN` can help when PID is not yet known; restrict it to the approved port, and inspect all matching local bindings. It is intentionally not used for unknown processes in a shared runner.

### Activity 5 — compare Internet and FD filters

| Command template | Interpretation |
|---|---|
| `timeout -k 1s 5s lsof -nPl -a -p "$MOCK_PID" -i` | Only IP resources held by that verified process. |
| `timeout -k 1s 5s lsof -nPl -a -p "$MOCK_PID" -i -d "$OWN_FD"` | Select a single known network descriptor. |
| `timeout -k 1s 5s readlink "/proc/$MOCK_PID/fd/$OWN_FD"` | Inspect the exact owned descriptor link, if permitted. |
| `timeout -k 1s 5s lsof -nPl -a -p "$MOCK_PID" "-i4UDP@127.0.0.1:$UDP_PORT"` | Scoped UDP endpoint, without TCP state selection. |

Explain why an FD-specific query has meaning only in a process context. If your fixture created a duplicate descriptor, compare two FD records with the same underlying socket identifier; do not infer two applications. For a verified IPv6-only mock, substitute the actual owned port and use `"-i6TCP@[::1]:$PORT" -sTCP:LISTEN`; the IPv6 filter is documentation-reviewed, not exercised by the supplied IPv4 fixture. Do not replace a numerical address with an arbitrary DNS name.

### Activity 6 — status and a negative condition

Use the negative test inside §10, which keeps the fixture process alive but closes its owned listener before querying the exact process/endpoint. Expected under the documented lsof behavior: no matching data row and nonzero status. Check stderr and ensure the correct selector was used. Do not use a stale PID or an arbitrary closed port. If lsof is missing, the `ss` post-close test provides a separate kernel-view observation, not an lsof negative result. A mismatch in status, warnings, or permissions must be investigated; do not turn it into a pass by ignoring stderr or adding `-Q`.

### Activity 7 — service context on paper or approved service

For an instructor-designated existing test service only, verify the unit name from its approved configuration. If systemd is active and access is authorized, a scoped read-only query such as `systemctl show --property=Id,MainPID,ActiveState,SubState -- "$LAB_UNIT"` can help compare the service manager's view with the socket holder. First confirm supported local syntax. No service is provisioned by this lesson and the fixture is not a systemd unit. A main PID of zero may mean no main process is assigned; it does not prove the socket unit is inactive. For the paper variant, draw a `.socket` unit holding a port while the corresponding service is idle, and explain which observer sees what. Real systemd evidence remains pending if no admitted unit is available. No restart, reload, enablement, or termination is required.

## 12. Troubleshooting, common mistakes and engineering applications

| Observation | Competing explanations | Safe next test |
|---|---|---|
| `lsof` absent | Minimal installation; different toolset | Check approved package reference; use `ss` plus own PID/FD, mark pending. |
| No rows, status 1 | No match, invalid scope, process exit, visibility restriction | Check stderr, PID provenance, exact selectors, same-time socket view. |
| More rows than expected | OR selection, matching peer port, shared FDs or multiple endpoints | Use `-a`, explicit protocol/state, inspect local versus peer and FD identity. |
| `ss` listener but no lsof PID | Namespace/permission difference, transient state, supervisor-held resource | Compare authorized process context; request owner evidence. |
| One PID appears on many rows | Multiple resources, duplicates, accepted connections | Correlate resource identifiers and endpoints, not just PID. |
| One port appears in multiple processes | Inherited socket, reuse options, wildcard/family distinction | Compare socket identifiers, family, protocol, namespace and supervisor. |
| PID name differs from expected application | Interpreter, wrapper, truncation, worker/supervisor | Compare verified launch record or unit metadata; do not assume malware or misconfiguration. |
| Bind error but no TCP listener | Bound non-listening socket, closing state, wildcard overlap, different namespace | Check exact application error and authorized broader state using Lesson 08. |
| `lsof` and `ss` disagree after a delay | Process or FD changed, reuse, snapshot race | Take a new bounded observation while fixture is stable. |
| Listener and PID confirmed but client fails | Filtering, routing, wrong family, service not reading requests, application/auth issues | Test appropriate layer only in authorized lab (Lessons 10–16 and 34–35). |

Do not interpret missing ownership information as an invitation to bypass permissions. Avoid piping `lsof -t` into a kill command: a PID can be reused, matches may be overly broad, and service dependencies may not be apparent. Avoid blindly treating every row with the same number after a colon as a local listener. Do not log complete process arguments, environment contents, private paths, or real API endpoints. Numeric output is useful for correlation but can still reveal internal infrastructure details.

### Engineering context

In AI infrastructure engineering, multiple local inference servers may request the same port. Correlating a listener with a deployment/worker identity avoids terminating a healthy inference process. In data engineering, a local database or metadata service may listen only on loopback; inspect the correct namespace before blaming the data pipeline. In MLOps, a notebook or training monitoring service can remain alive after a terminal disconnect; identify the approved process rather than stopping it simply because it holds a port. In backend engineering, many accepted sockets can share the same local port, so counts of open FDs cannot directly measure concurrent users or requests. In platform engineering, a proxy or socket-activated service can hold an endpoint on behalf of workers. In DevOps/SRE, service owner, business impact and rollback plan determine whether any remediation is justified. Future modules cover deployment, orchestration, monitoring and capacity analysis; this lesson contributes narrowly scoped ownership evidence.

Trade-offs: `ss` is usually a more direct first step for transport-state diagnosis; `lsof` provides process and descriptor context but may cost more when many descriptors must be examined. `ps` is inexpensive when selecting one PID but cannot prove ownership of a socket. Frequent repeated observations can consume resources, generate excessive records and increase privacy risk; prefer a small number of scoped samples. Do not invent timing or performance comparisons without controlled measurements.

## 13. Independent practice — attempt before seeking solutions

Use synthetic data and the supplied fixture or an admitted mock. Do not execute commands against illustrative PIDs/ports. Record your prediction before testing. If a required tool is absent, use paper output interpretation and mark hands-on evidence pending.

1. Draw the FD-to-socket relationship for a process that owns a listener and two accepted TCP sockets; include both remote endpoints.
2. Explain why two processes with FD 4 do not necessarily share a resource, and how a duplicate reference can be established.
3. Construct a narrowly scoped IPv4 TCP listener query using lsof for an instructor-provided PID and assigned port. Explain all options.
4. Construct a UDP-only query for your own test PID and endpoint. Explain why a TCP state filter is inappropriate.
5. Construct an IPv6 loopback listener query with a bracketed numeric address. Explain the compatibility check required before attempting it.
6. With hypothetical sets P={A,C,D}, I={A,B,D,E}, calculate union and intersection and explain how `-a` changes disclosure scope.
7. Interpret `python3 4200 1000 7u IPv4 12345 0t0 TCP 127.0.0.1:18080 (LISTEN)` field by field; state at least two things it cannot prove.
8. A query with `-iTCP:18080` shows one established peer using port 18080 remotely. Explain how to distinguish that from a local listener.
9. Given three FD rows sharing one verified socket inode and two different PIDs, explain three distinct counts you can report. What evidence is still needed to identify the responsible service?
10. Run the fixture, verify the original/duplicate FD identity and predict the effect of closing the duplicate. Compare observed result and prediction.
11. Explain why a nonzero lsof status cannot alone prove no socket exists. Identify the stderr, state and scope checks required.
12. A host has a listener but the container's `ss` does not show it. Draw two plausible namespace arrangements and a safe diagnosis plan without changing namespaces.
13. A TCP port conflict is reported for a model demo. The only visible PID belongs to an unrelated application. Write a remediation decision that preserves its operation.
14. A unit is reported active, while no expected listening socket appears. List competing explanations and a sequence of read-only verification steps.
15. Prepare a redacted before/during/after evidence record showing the exact owned port, process association, a controlled conflict and final cleanup; label lsof tests pending if absent.

Use these hints only after your first attempt: draw references before counting resources; read the installed selection rules; compare local and peer endpoints; check whether namespace and PID context are identical; prove actual cleanup with a fresh observation. No full answer key is supplied to protect independent practice.

## 14. Evidence contract and mastery gate

Record UTC time, scope/authorization, OS/kernel, command/tool versions, exact sanitized commands, prediction, actual exit status, relevant stdout/stderr excerpt, interpretation, independent corroboration, limitations, cleanup and status. Store only synthetic fixture metadata in a private workspace. Redact unrelated identifiers if any appear; stop and investigate if unexpected peers or rows are observed. Do not publish actual PIDs/addresses from a sensitive system. Do not use screenshots as the only verification. Keep raw outputs out of portfolio evidence unless explicitly approved and sanitized.

| Competency | Evidence required |
|---|---|
| Explain resource relationships | Correct diagram and explanation of process, FD, inode, socket, endpoint and service identity. |
| Select and interpret lsof filters | Independent positive and negative live queries for the admitted own process, correct `-a` semantics, accurate state and endpoint interpretation. Missing lsof = pending. |
| Cross-check ownership | Known fixture provenance plus scoped lsof, ss and ps evidence, or documented visibility restriction. Fallback is useful but not a full lsof pass. |
| Explain sharing and races | Duplicate descriptor evidence and explanation of process sharing, reuse and snapshots. |
| Investigate conflict safely | Expected owned bind failure, correct scope and no unrelated process termination. |
| Explain service context | Correct supervisor/socket-activation reasoning; live service check only if admitted. |
| Verify cleanup | Post-closure scoped listener observation and recorded limitations. |
| Protect privacy and resources | Bounded run, no unauthorized targets/privilege changes, evidence redacted, no real secrets. |

All applicable safety and integrity requirements are mandatory. Do not claim mastery from reading, guided exercises alone, or a fallback in an environment without lsof. Reassess the missing competency later in an admitted lab. If an unexpected behavior occurs, record it with the environment and actual evidence; do not replace it with an illustrative output. Revisit Lesson 08 if connection state or bind interpretation is incorrect. Revisit module 02 if permissions or process identity are unclear. Stop if environment admission or cleanup cannot be verified.

## 15. Consolidation and curriculum handoff

The key principle is that a network endpoint is a kernel communication resource, not an application identity. `lsof` provides the file-reference perspective, `ss` provides the transport-state perspective and `ps` provides the process perspective. Correct engineering diagnosis combines these with provenance, explicit scope and service requirements. A listening port alone cannot establish external reachability, correct authentication or application health.

Next: [10-netcat-nc-tcp-udp-and-local-port-testing.md](10-netcat-nc-tcp-udp-and-local-port-testing.md). That lesson develops bounded active connectivity testing, reusing the endpoint and ownership inventory from this lesson. Reuse this evidence in [Lab 02](../Labs/02-localhost-port-and-http-endpoint-testing.md), later SSH troubleshooting, remote service-health investigation (Lesson 35) and Project 03. These links identify original scheduled curriculum paths; later file bodies may not yet exist. Continue only when prerequisite gaps and outstanding practical evidence are addressed according to the stage's actual mastery policy.
